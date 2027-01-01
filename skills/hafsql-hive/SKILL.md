---
name: hafsql-hive
description: >
  Build correct, performant queries against HafSQL — the PostgreSQL layer over
  HAF-indexed Hive blockchain data. Covers which tables to query for each
  operation type, the rshares/vote-value formula, VESTS-to-HP conversion
  (vests_per_hive is per-block and VESTS-per-HIVE), time-range filtering
  with id_from_timestamp, production pool setup with circuit breaker,
  operation timeline cursor pagination, haf_operations body wrapping, comment
  edit dedup, DHF proposal payouts, hivemind community joins, index-aware
  query patterns for dashboards, the social tables a front-end needs (follows,
  mutes, reblogs, communities and roles, post moderation flags, hot/trending,
  comment trees, microblog timelines, notifications), and Hive API response
  parsing patterns.
  Trigger whenever writing backend code that queries HafSQL or calls
  condenser_api / rc_api for a Hive application.
---

# HafSQL × Hive — Query & API Skill

## 0  Connecting to the public HafSQL instance

A read-only public instance is maintained by @mahdiyari. Use it to test queries
or as the data source for Hive applications without running your own HAF node.

```
Host:     hafsql-sql.mahdiyari.info
Port:     5432
Database: haf_block_log
User:     hafsql_public
Password: hafsql_public
SSL:      false (not required)
```

**psql one-liner:**
```bash
psql "host=hafsql-sql.mahdiyari.info port=5432 dbname=haf_block_log user=hafsql_public password=hafsql_public sslmode=disable"
```

**Node.js (pg):**
```js
const { Pool } = require('pg');
const pool = new Pool({
  host:     'hafsql-sql.mahdiyari.info',
  port:     5432,
  database: 'haf_block_log',
  user:     'hafsql_public',
  password: 'hafsql_public',
  ssl:      false,
});
```

**Environment variables (.env):**
```
HAFSQL_HOST=hafsql-sql.mahdiyari.info
HAFSQL_PORT=5432
HAFSQL_DB=haf_block_log
HAFSQL_USER=hafsql_public
HAFSQL_PASSWORD=hafsql_public
HAFSQL_SSL=false
```

> This is a shared public node — avoid full-table scans and always use
> `id_from_timestamp` / indexed filters (see §3). Cache results on your side.

> **Credentials in code.** `hafsql_public` / `hafsql_public` is a published,
> read-only login for this shared instance, so it is shown inline above for quick
> testing. In application code still read connection details from the environment
> (`process.env.HAFSQL_*`), never hard-code them: that lets you point at your own
> HAF node later, and keeps the habit right for credentials that *are* secret.
> Do not commit a `.env` file, even one holding only these public values.

### How the claims in this skill were checked

- **Schema, units and query shapes** (§1–§4, §11–§13, §16): run against the public
  instance above on 2026-11-26, reading the view definitions (`\d+ hafsql.<view>`)
  and comparing sample rows with the same data from a Hive API node.
- **Vote value** (§5): computed values compared with the vote value peakd displays
  for the same accounts, 2026-11.
- **Chain constants** (`vote_power_reserve_rate = 10`, asset precisions,
  `vests_per_hive` ≈ `total_vesting_shares / total_vesting_fund_hive`) and
  **community ids** (§18): checked with `database_api.get_dynamic_global_properties`,
  `bridge.get_community` and `bridge.get_ranked_posts` on `api.hive.blog`, 2026-12-09
  (head block 112 379 554).
- **Social and front-end tables** (§21–§27): view definitions, indexes (`pg_indexes`)
  and timed sample queries on the public instance, 2026-12-19. Timings are single runs
  on a shared node: read them as "fast" or "slow", not as benchmarks.

Every dated claim was true on that date. HafSQL views and Hive constants can change
with a new release or hardfork: re-check before relying on one for money.


## 1  Schema map — which table does what

HafSQL has three layers. Always prefer the **dedicated operation tables** (layer 2) over the generic views (layer 1) for any operation-specific work.

### Layer 0 — raw HAF tables (direct blockchain index)

| Table | Key columns | Use for |
|-------|------------|---------|
| `hafd.accounts` | `id` (int), `name` | Account id↔name mapping for joins |
| `hafd.account_operations` | `account_id`, `operation_id`, `account_op_seq_no` | Account operation index; use for custom_json timeline or cursor-paginated operation history |

**`hivemind_app.hive_accounts` has no `haf_id` column any more** (verified 2026-12-26). It used to map to `hafd.accounts.id`; queries that still join on it fail with `column ha.haf_id does not exist`. Join on `name`, which has a unique index:

```sql
SELECT a.name, ha.created_at
FROM hafd.accounts a
LEFT JOIN hivemind_app.hive_accounts ha ON ha.name = a.name   -- not ha.haf_id = a.id
WHERE a.name = $1
```

On the public instance `hive_accounts.id` now equals `hafd.accounts.id` (2000 of 2000 sampled accounts, 2026-12-26). That is an observation, not a documented guarantee, so prefer `name`.

### Layer 1 — generic views (slow, general)

| View | Use for |
|------|---------|
| `hafsql.haf_account_operations` | Account–op index with account_name (`account_id`, `account_name`, `operation_id`) |
| `hafsql.haf_operations` | All ops, **real and virtual** (`id`, `op_type_id`, `timestamp`, `body` JSONB as `{type, value}`) — a view over `hafd.operations` |
| `hafsql.haf_operation_types` | Op type registry (`id`, `name`, `is_virtual`) |

**`haf_operations` includes virtual operations** (author/curation/benefactor rewards, producer_reward, fill_vesting_withdraw, proposal_pay, …) — verified 2026-11: the same 76 `author_reward` ops in one hour as `operation_author_reward_table`. There is **no `hafsql.operations` view**. Still prefer the layer-2 tables below: they are indexed by account and have typed columns, while filtering `haf_operations` by JSONB body fields is slow.

**Op type name format:** `haf_operation_types.name` is prefixed with `hive::protocol::` (e.g. `hive::protocol::vote_operation`). Strip for display: `.replace(/^hive::protocol::/, '')`. Filter with the full prefixed name. Skip `hive::protocol::effective_comment_vote_operation` — it is noisy and fires on every vote.

**Op type registries:** use `hafsql.haf_operation_types` (or `hafd.operation_types`).
There is **no `hafsql.operation_types`** — a query against it errors, and if it is
wrapped in try/catch it fails silently.

### Layer 2 — dedicated operation tables (fast, correct)

Use these instead of JSONB body parsing via `haf_operations` (faster, typed, account-indexed):

| Table | Filter column | Key value columns |
|-------|--------------|-------------------|
| `hafsql.operation_author_reward_table` | `author` | `hive_payout`, `hbd_payout`, `vesting_payout` (all numeric) |
| `hafsql.operation_curation_reward_table` | `curator` | `reward` (numeric VESTS) |
| `hafsql.operation_comment_benefactor_reward_table` | `benefactor` | `hive_payout`, `hbd_payout`, `vesting_payout` (numeric) |
| `hafsql.operation_comment_reward_table` | `author` | `payout`, `author_rewards`, `total_payout_value`, … |
| `hafsql.operation_transfer_table` | `from_account`, `to_account` | `amount`, `symbol`, `memo` |
| `hafsql.operation_vote_view` | `voter` or `author` | `weight` (negative = downvote), `timestamp` |
| `hafsql.operation_comment_view` | `author` | `permlink`, `parent_author`, `body`, `timestamp` |
| `hafsql.operation_fill_vesting_withdraw_table` | `from_account` / `to_account` | `withdrawn`, `deposited` |
| `hafsql.operation_delegate_vesting_shares_table` | `delegator` / `delegatee` | `vesting_shares` |
| `hafsql.operation_transfer_to_vesting_table` | `from_account` / `to_account` | `amount` |
| `hafsql.operation_custom_json_view` | `custom_id`; per-account via `hafd.account_operations` (§12) | `json` (**text**, not `payload`) → `hafsql.to_json(json)`, `required_auths`, `required_posting_auths` (JSONB) |
| `hafsql.operation_proposal_pay_table` | `receiver`, `proposal_id` | `payment`, `symbol`, `payer` — DHF payouts, **virtual op** (§17) |
| `hafsql.operation_withdraw_vesting_table` | `account` | `vesting_shares` (VESTS), `symbol` — power-down *starts*; **no timestamp column** (use `get_timestamp(id)`); `vesting_shares = 0` rows are cancellations |
| `hafsql.operation_transfer_to_savings_table` | `from_account` / `to_account` | `amount`, `symbol`, `memo` |
| `hafsql.operation_effective_comment_vote_view` | `voter` / `author` | `rshares`, `vote_value`, `pending_payout` — virtual op fired per vote with the realised rshares |

> `operation_comment_view` has **one row per edit** — see §16 before counting or
> reading bodies from it.

### Rich account / global views

| View | Purpose |
|------|---------|
| `hafsql.accounts` | Per-account HP, delegation totals, reputation, last activity, keys (`creator`, `recovery`). VESTS columns are whole VESTS, `*_hp` columns are HP (§11). |
| `hafsql.balances` | Current HIVE / HBD / VESTS / hp_equivalent per account. `account_name` is the join key. `vests` is whole VESTS (§11). |
| `hafsql.dynamic_global_properties` | **One row per block** (view over `hafd.blocks`). Always `ORDER BY block_num DESC LIMIT 1`. `vests_per_hive` = VESTS per HIVE; `total_*` columns are raw integer units (§4) |
| `hafsql.reputations` | `rep` (**already display-scale** — no `rawRepToDisplay` needed), raw `reputation`, `account_name` |
| `hafsql.delegations` | Active delegations with HP equivalent |
| `hafsql.rc_delegations` | `delegator`, `delegatee`, `rc`, `hp_equivalent` |
| `hafsql.proposal_approvals` | `proposal_id`, `voter` — current DHF proposal votes |
| `hafsql.comments` | All authored content (root posts **and** replies). `parent_author = ''` → root posts only. Also `last_edited`, `deleted`, `beneficiaries`, `root_author`/`root_permlink`. Payout columns: see §14. |
| `hivemind_app.hive_accounts_info_view` | `followers`, `following`, `reputation`, `posting_json_metadata`, `post_count` (all authored content, not just root posts), `created_at` (filter for new accounts in a date range) |
| `hivemind_app.hive_votes_view` | Per-vote rshares: `voter`, `author`, `permlink`, `rshares`, `percent`, `weight`, `is_effective`, `num_changes` — use for vote-value computation from actual rshares |
| `hivemind_app.hive_posts` + `hive_permlink_data` + `hive_category_data` | Post → community/category resolution (§18); moderation flags, reply/vote counts, hot/trending scores (§23) |
| `hafsql.follows`, `hafsql.mutes`, `hafsql.blacklists`, `hafsql.reblogs` | Social graph with account names joined in (§21) |
| `hafsql.community_subs`, `hafsql.community_roles`, `hivemind_app.hive_communities` | Community subscriptions, roles/flair, details and ranking (§22) |
| `hivemind_app.hive_feed_cache` | Per-account blog feed: own posts + reblogs, time-ordered (§23) |
| `hivemind_app.hive_notification_cache`, `hivemind_app.hive_mentions` | Notifications (~90-day cache) and mentions (§25) |

### HafSQL utility functions

| Function | Returns | Use for |
|----------|---------|---------|
| `hafsql.id_from_timestamp(ts, round_up)` | operation id | time-range lower bound in WHERE (§3) |
| `hafsql.get_timestamp(id)` | timestamptz | recover a human timestamp from an op id |
| `hafsql.to_json(json)` | JSONB | parse the custom_json `json` text column to JSONB for field extraction |

```sql
-- get_timestamp: convert op id back to date for grouping
SELECT hafsql.get_timestamp(id)::date AS day, SUM(amount) AS volume
FROM hafsql.operation_transfer_table
WHERE ...
GROUP BY 1 ORDER BY 1;

-- to_json: extract fields from custom_json (the column is `json`, type text)
SELECT (hafsql.to_json(json))->>'subject' AS subject,
       (hafsql.to_json(json))->>'action'  AS action
FROM hafsql.operation_custom_json_view
WHERE custom_id = 'your-app-id'
  AND id > hafsql.id_from_timestamp(NOW() AT TIME ZONE 'utc' - INTERVAL '30 days', true)
  AND (hafsql.to_json(json))->>'action' IN ('create', 'edit');
-- ❌ to_json(payload) — there is no `payload` column on this view
```


## 2  Reward op timing trap — `operation_comment_reward_table`

`operation_comment_reward_table` rows fire at **post payout time (7 days after
creation)**, not at post creation. If you query it with a 7-day window you will
get payouts for posts that were created 14 days ago. Always use a window at least
**30 days** wide when correlating with posting activity in that period.

```sql
-- ✅ 30-day window captures payouts for posts from last ~23 days
WHERE id > hafsql.id_from_timestamp(NOW() AT TIME ZONE 'utc' - INTERVAL '30 days', true)

-- ❌ 7-day window misses payouts for posts from last week
WHERE id > hafsql.id_from_timestamp(NOW() AT TIME ZONE 'utc' - INTERVAL '7 days', true)
```


## 3  Time-range filtering — always use `id_from_timestamp`

All `operation_*` tables use an `id` that is the blockchain operation id.
Never filter by timestamp via a JOIN — use the built-in function instead:

```sql
-- Last 30 days
WHERE r.id > hafsql.id_from_timestamp(
  (NOW() AT TIME ZONE 'UTC') - INTERVAL '30 days', true
)
```

The second argument (`true`) means "round up to the next block", giving an
inclusive lower bound. Use `false` for an exclusive bound.

### Multi-window aggregation pattern (all-time / 30d / 7d in one query)

```sql
WITH t AS (
  SELECT
    hafsql.id_from_timestamp((NOW() AT TIME ZONE 'UTC') - INTERVAL '30 days', true) AS id_30d,
    hafsql.id_from_timestamp((NOW() AT TIME ZONE 'UTC') - INTERVAL '7 days',  true) AS id_7d
)
SELECT
  SUM(hive_payout)                                              AS hive_all,
  SUM(CASE WHEN r.id > t.id_30d THEN hive_payout ELSE 0 END)  AS hive_30d,
  SUM(CASE WHEN r.id > t.id_7d  THEN hive_payout ELSE 0 END)  AS hive_7d
FROM hafsql.operation_author_reward_table r, t
WHERE r.author = $1
```

The `FROM ..., t` is a cross-join; the single-row CTE makes `t.id_30d` /
`t.id_7d` available as constants in the CASE expressions.

### Per-voter parallel scan (downvotes / vote queries over many accounts)

A combined `WHERE voter = ANY($1::text[])` with many voters triggers a slow bitmap
scan. For downvote or vote intelligence queries, **run one query per voter in
parallel** so PostgreSQL uses the direct `(voter, id)` index on each:

```js
const rows = (await Promise.all(
  trackedVoters.map(voter =>
    query(
      `SELECT voter, author, permlink, weight, timestamp
       FROM hafsql.operation_vote_view
       WHERE voter = $1
         AND weight < 0
         AND id > hafsql.id_from_timestamp(NOW() AT TIME ZONE 'utc' - $2::interval, true)
       ORDER BY id DESC
       LIMIT $3`,
      [voter, interval, perVoterLimit],
      null, 0, 45000
    ).catch(() => [])
  )
)).flat();
```


## 4  VESTS → HP conversion

`hafsql.dynamic_global_properties` is a view over `hafd.blocks`: **one row per
block** (~100 M rows). Two traps:

```sql
-- ✅ Current ratio (fast — block_num is the primary key)
SELECT vests_per_hive FROM hafsql.dynamic_global_properties
ORDER BY block_num DESC LIMIT 1;

-- ❌ LIMIT 1 without ORDER BY returns an arbitrary, possibly years-old block
--    (observed 2026-11: a 2025-08 row, ratio ~4 % off)
-- ❌ Never join/cross-join this view without that ORDER BY … LIMIT 1 subquery —
--    it multiplies your result by every block in history
```

`vests_per_hive` is **VESTS per HIVE** (~1600), so **divide**:

```js
const hp = vests / vestsPerHive;   // ✅  e.g. 174 110 743 VESTS / 1601.33 = 108 728 HP
// ❌ vests * vestsPerHive — 2.5 million times too big
```

The raw `total_vesting_fund_hive` / `total_vesting_shares` columns are **integer
chain units**, with different scales:

| Column | Stored as | Example (2026-12-09) | Whole units |
|--------|-----------|----------------------|-------------|
| `total_vesting_fund_hive` | HIVE × 10³ (3 decimals) | `221098810164` | 221 098 810.164 HIVE |
| `total_vesting_shares` | VESTS × 10⁶ (6 decimals) | `353670023313251247` | 353 670 023 313.251247 VESTS |

Convert each to whole units **before** dividing. If you divide the raw integers,
the numerator carries 10³ and the denominator 10⁶, so the result is the true
HIVE-per-VEST ratio × 10³ / 10⁶, i.e. **divided by 1000**, and every HP figure
computed from it comes out 1000 times smaller than it should:

```js
// ✅ whole HIVE / whole VESTS
const hivePerVest = (row.total_vesting_fund_hive / 1e3) / (row.total_vesting_shares / 1e6);
//   = 221 098 810.164 / 353 670 023 313.25 ≈ 0.000625  (= 1 / 1599.6)
// ✅ same thing, simpler:
const hivePerVest2 = 1 / row.vests_per_hive;

// ❌ raw / raw = 221098810164 / 353670023313251247 ≈ 0.000000625 — 1000× too small
```

From the Hive API instead (`condenser_api.get_dynamic_global_properties`):
```js
const hivePerVest = parseAmt(g.total_vesting_fund_hive) / parseAmt(g.total_vesting_shares); // see §7
```

`hafsql.balances.hp_equivalent` and `hafsql.accounts.incoming_hp` / `outgoing_hp`
are already HP — HafSQL computes them with the latest block's ratio.


## 5  Vote value formula (rshares scale)

```js
// Value of one 100 % weight vote at 100 % voting power (verified against peakd, 2026-11)
const rshares100   = effectiveVests * 1_000_000 * 0.02;   // = effectiveVests * 20_000
const voteHive100  = rshares100 / recentClaims * rewardBalance;
const voteValue100Usd = voteHive100 * hivePrice;
```

- `effectiveVests` = `vesting_shares - delegated_vesting_shares + received_vesting_shares` (raw VESTS from `condenser_api`)
- `recentClaims` = `parseFloat(fund.recent_claims)` from `condenser_api.get_reward_fund`
- `rewardBalance` = `parseAmt(fund.reward_balance)` (see §7)
- `hivePrice` = median feed price (`get_current_median_history_price`: `base / quote`, HBD per HIVE)

**Why these constants:**
- `1_000_000`: rshares are computed from VESTS in their integer "satoshi" form.
  VESTS have 6 decimal places, so 1 VEST = 1 000 000 units.
- `0.02`: the fraction of **voting mana** (not of stake) a 100 % weight vote spends.
  It comes from the chain's vote code:
  `used_mana = current_mana × weight/10000 × 86 400 / (vote_power_reserve_rate × 432 000)`.
  With `vote_power_reserve_rate = 10` (current value, read it from
  `get_dynamic_global_properties` if you want to be safe) that is `86 400 / 4 320 000 = 1/50 = 0.02`.
  At 100 % voting power, `current_mana` equals `effectiveVests × 1e6`, and the vote's
  rshares are the mana it spent. This ignores the small vote dust threshold the chain
  subtracts, which only matters for tiny accounts.
- **Total, not author.** `voteHive100` is the vote's contribution to the **total** post
  payout (author + curators together). This is the number peakd shows as vote value.
  - Author side (incl. beneficiaries): `voteHive100 × 0.5`
  - Curation side (all curators of the post together): `voteHive100 × 0.5`
  The 50/50 split is the post-HF21 rule (`HIVE_CURATION_REWARD_PERCENT` = 50 %).
  Beneficiaries are paid out of the author's half, so the author's own share can be
  below 50 %. What the voter themselves gets back as curation is a separate,
  timing-dependent number and is not computed here.

> Older versions of this skill wrote this as `* 1_000_000 / 25 * 0.5` and called the `0.5` the "author share".
> `/25 × 0.5` is the same number as `× 0.02`, so the values were right but the explanation was wrong.
> If you want the author-side value specifically, multiply the result by `0.5`.

**Common wrong formulas and their symptoms:**

| Expression for `rshares100` | Symptom |
|-----------------------------|---------|
| `effectiveVests * 1e6 * 0.02` | ✅ correct, matches peakd |
| `effectiveVests * 1e6` (mana fraction omitted) | **50× too large** |
| `effectiveVests * 1e6 * 0.02 * 0.5` | ½ of the displayed value: this is the author-side share, not the total |
| `effectiveVests` (1e6 omitted) | 1 000 000× too small, rounds to `$0.0000` |

`voteValue100Usd` is the dollar value of one **100 % weight, 100 % VP** vote.
Scale linearly: `voteValue100Usd * (vpPercent / 100) * (weight / 10000)`.

> The ◆ symbol in peakd's vote value UI is **HBD** (≈ $1 each), not HIVE.
> 0.234 ◆ means $0.234, not $0.234 × hivePrice.

### Vote value from actual rshares (hivemind_app.hive_votes_view)

For a specific cast vote (not the full-weight estimate), look up its rshares
from `hivemind_app.hive_votes_view` and convert directly:

```js
// rs = row.rshares from hive_votes_view (BigInt from DB — coerce with Number())
// The rshares already include the 2 % mana fraction, so don't apply 0.02 again.
const vote_usd = Math.round(
  (Math.abs(rs) / recentClaims) * rewardBalance * hivePrice * 10000
) / 10000 * Math.sign(rs);
// Full vote value, consistent with voteValue100Usd above.
// Multiply by 0.5 for the author-side share only.
```

Batch lookup for a page of vote_operations:

```sql
SELECT v.voter, v.author, v.permlink, v.rshares
FROM hivemind_app.hive_votes_view v
JOIN (VALUES ($1,$2,$3), ($4,$5,$6), ...) AS w(voter,author,permlink)
  ON v.voter = w.voter AND v.author = w.author AND v.permlink = w.permlink
```


## 6  RC percentage

The `rc_manabar.current_mana` field is a **snapshot at `last_update_time`** — it
does not advance in real time. Regenerate forward the same way VP is regenerated:

```js
// rc_api.find_rc_accounts — params MUST be a plain object, NOT wrapped in an array
const rcData = await hiveAPI('rc_api.find_rc_accounts', { accounts: [username] });
// ❌ Wrong:  hiveAPI('rc_api.find_rc_accounts', [{ accounts: [username] }])
//            → "Bad Cast: Invalid cast from type 'array_type' to Object"

const rcAcc = rcData?.rc_accounts?.[0];
if (rcAcc) {
  const rcMax        = parseFloat(rcAcc.max_rc ?? 0);
  const rcStored     = parseFloat(rcAcc.rc_manabar?.current_mana ?? 0);
  const rcLastUpdate = rcAcc.rc_manabar?.last_update_time ?? 0;
  const rcElapsed    = Date.now() / 1000 - rcLastUpdate;
  const rcRegenRate  = rcMax / (5 * 24 * 3600);  // full regen in 5 days
  const rcCurrent    = Math.min(rcMax, rcStored + rcElapsed * rcRegenRate);
  const rcPercent    = rcMax > 0 ? Math.round((rcCurrent / rcMax) * 1000) / 10 : null;
  // null → show "—"
}
```

`max_rc` and `current_mana` are both large-integer strings — always wrap in `parseFloat`.
If `max_rc` is `"0"` or absent, `rcPercent` is null — show `—`.


## 7  Hive API response parsing (`parseAmt`)

`condenser_api` returns asset values in two formats depending on the node:

| Format | Example | `parseAmt` result |
|--------|---------|-------------------|
| Old string | `"227945.374 HIVE"` | `parseFloat(s)` → `227945.374` ✓ |
| New asset object | `{ amount: "227945374", precision: 3, nai: "@@000000021" }` | must divide: `parseFloat(s.amount) / 10 ** s.precision` |

**Always use a precision-aware parseAmt:**

```js
function parseAmt(s) {
  if (s == null) return 0;
  if (typeof s === 'object' && s.amount != null)
    return (parseFloat(s.amount) || 0) / Math.pow(10, s.precision ?? 3);
  return parseFloat(typeof s === 'string' ? s : String(s)) || 0;
}
```

> The bare `parseFloat(s.amount)` pattern (without dividing by precision) gives
> a value 1 000× too large for HIVE and HBD (precision 3) and 1 000 000× too
> large for VESTS (precision 6).
>
> Errors only cancel in a ratio of two values **with the same precision**, e.g.
> `vesting_shares / total_vesting_shares` (both VESTS, both ×10⁶): an account's
> share of total stake comes out right by accident. Any formula that mixes
> assets does not cancel. HP = `vesting_shares × total_vesting_fund_hive /
> total_vesting_shares` mixes VESTS and HIVE and ends up 1000× too large; the
> vote value formula mixes VESTS, HIVE and HBD and is wrong too. Do not rely on
> cancellation: always use the precision-aware `parseAmt`.


## 8  Common Hive API calls (backend / Node.js)

```js
async function hiveAPI(method, params) {
  const res = await fetch('https://api.hive.blog', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ jsonrpc: '2.0', method, params, id: 1 }),
    signal: AbortSignal.timeout(10000),
  });
  return (await res.json()).result;
}

// Account data
const [acc] = await hiveAPI('condenser_api.get_accounts', [[username]]);

// Reward fund (for vote-value formula)
const fund = await hiveAPI('condenser_api.get_reward_fund', ['post']);

// Chain globals (vesting ratio, supply)
const globals = await hiveAPI('condenser_api.get_dynamic_global_properties', []);

// RC mana
const rcData = await hiveAPI('rc_api.find_rc_accounts', { accounts: [username] });
```


## 9  Profile metadata — read from hivemind, not Hive API

`hivemind_app.hive_accounts_info_view.posting_json_metadata` is the most
efficient source for profile data (name, bio, location, website, profile_image).
Avoids a separate Hive API call per account:

```js
// In SQL: SELECT posting_json_metadata FROM hivemind_app.hive_accounts_info_view WHERE name = $1
// Then in JS:
function parseProfile(rawMeta) {
  try {
    const meta = typeof rawMeta === 'string' ? JSON.parse(rawMeta) : rawMeta;
    return meta?.profile ?? {};
  } catch { return {}; }
}
const profile = parseProfile(hmRow.posting_json_metadata);
const location = profile.location?.trim() || null;
const name     = profile.name?.trim()     || null;
const website  = profile.website?.trim()  || null;
```

> `json_metadata` (non-posting) is less reliable for recent accounts — always
> prefer `posting_json_metadata`.


## 10  HAFAH broken fields (confirmed 2026-11)

`condenser_api.get_accounts` on HAFAH nodes silently returns zeroed values for
some fields. Do not rely on them:

| Field | HAFAH returns | Correct source |
|-------|--------------|----------------|
| `reputation` | `0` always | `hivemind_app.hive_accounts_info_view.reputation` (primary) or `follow_api.get_account_reputations` (fallback) |
| `comment_count` | `0` always | `hafsql.comments WHERE author=$1` count |
| `post_count` | counts **all** authored content (posts + comments) | `hafsql.comments WHERE author=$1 AND parent_author=''` for root posts only |

### Reputation — correct fetch order

```js
// 1. Primary: hivemind view (fastest, same DB)
const hmRow = await query(
  `SELECT reputation FROM hivemind_app.hive_accounts_info_view WHERE name = $1`,
  [username]
);
const hmRawRep = hmRow[0]?.reputation ?? null;

// 2. Fallback: follow_api (Hive API call)
const repResult = await hiveAPI('follow_api.get_account_reputations',
  { account_lower_bound: username, limit: 1 }
).catch(() => null);
const apiRawRep = repResult?.reputations?.[0]?.name === username
  ? repResult.reputations[0].reputation : null;

const rawRep = hmRawRep ?? apiRawRep ?? acc.reputation; // acc.reputation is 0 on HAFAH
```

Convert raw reputation to the human score (25–80 range):
```js
function rawRepToDisplay(raw) {
  if (!raw || raw === '0') return 25;
  const r = typeof raw === 'string' ? parseFloat(raw) : raw;
  if (!r || r === 0) return 25;
  const neg = r < 0;
  const log = Math.log10(Math.abs(r));
  const score = Math.max(-9, log - 9) * 9 + 25;
  return Math.round((neg ? 50 - (score - 25) : score) * 10) / 10;
}
```

### Post count — root posts only

```sql
-- Counts only root posts (not comments/replies)
SELECT COUNT(*)::int AS root_post_count
FROM hafsql.comments
WHERE author = $1
  AND parent_author = ''
```

`hivemind_app.hive_accounts_info_view.post_count` includes replies — it will
overcount for accounts that comment frequently.


## 11  VESTS units in HafSQL views — all whole VESTS

Every VESTS column in the `hafsql` views and operation tables is in **whole VESTS**
(the views already divide the chain's micro-VESTS by 1 000 000). Verified 2026-11
against the view definitions and data:

| Column | Unit |
|--------|------|
| `hafsql.balances.vests` | VESTS |
| `hafsql.accounts.incoming_vests` / `outgoing_vests` / `vesting_withdraw_rate` | VESTS |
| `operation_*_reward_table.vesting_payout`, `operation_curation_reward_table.reward` | VESTS |
| `operation_withdraw_vesting_table.vesting_shares` | VESTS |
| `hafsql.dynamic_global_properties.total_vesting_shares` | **micro-VESTS (raw)** — the exception |

```js
const [{ vests_per_hive }] = await query(
  `SELECT vests_per_hive FROM hafsql.dynamic_global_properties ORDER BY block_num DESC LIMIT 1`);
const effectiveVests = +row.vests - +row.outgoing_vests + +row.incoming_vests;
const hp = effectiveVests / +vests_per_hive;
```

> Older versions of this skill said these columns were **milli-VESTS** and multiplied
> them by 1000. That only produced correct HP because the ratio was computed from the
> raw `total_*` columns, which is 1000× too small (§4) — the two errors cancelled.
> Fix both together if you are migrating code.


## 12  Operation timeline — cursor pagination on `account_op_seq_no`

Paginate by `account_op_seq_no` alone, picking the page in a `MATERIALIZED` CTE so
PostgreSQL walks the unique index `(account_id, account_op_seq_no)` backwards and
joins only the 51 rows it keeps:

```sql
WITH page AS MATERIALIZED (
  SELECT ao.account_op_seq_no, ao.operation_id
  FROM hafd.account_operations ao
  WHERE ao.account_id = (SELECT id FROM hafd.accounts WHERE name = $1)
    AND ao.op_type_id <> 72                 -- effective_comment_vote: noisy, fires on every vote
    AND ao.account_op_seq_no < $2           -- cursor: omit on first page
  ORDER BY ao.account_op_seq_no DESC
  LIMIT 51                                  -- hasMore = rows.length === 51; serve 50
)
SELECT p.account_op_seq_no AS seq_no, o.id, o.timestamp, ot.name AS op_type, ot.is_virtual, o.body
FROM page p
JOIN hafsql.haf_operations o       ON o.id  = p.operation_id
JOIN hafsql.haf_operation_types ot ON ot.id = o.op_type_id
ORDER BY p.account_op_seq_no DESC
```

```js
const hasMore    = rows.length === 51;
const ops        = rows.slice(0, 50);
const nextCursor = hasMore ? ops[ops.length - 1].seq_no : null;
// For a date range: keep paging until ops[ops.length-1].timestamp < rangeStart.
```

> ❌ Do **not** bound this query with `ao.operation_id >= id_from_timestamp(...)`.
> There is no index on `(account_id, operation_id)`, so it becomes a filter over the
> account's entire history — 20 s+ timeouts for active accounts (verified 2026-11 on
> an account with ~2 M ops). The seq_no version above runs in ~350 ms.

The `account_op_seq_no` cursor is stable even when new ops arrive during pagination.

### Reading custom_json via account operation index (hafd layer 0)

When you need custom_json ops for a specific account+custom_id from the full
history (not just recent), join through `hafd.accounts` → `hafd.account_operations`.
The `op_type_id = 18` filter matters: without it the join times out for active
accounts; with it, ~1.7 s on the public node.

> Built-in ids like `follow` and `reblog` carry a JSON **array**
> (`["follow", {...}]`), so read fields with `->1->>'following'`, not `->>'following'`.

```sql
WITH account_notes AS (
  SELECT
    v.id,
    v.json   AS payload,
    v.timestamp
  FROM hafd.accounts a
  JOIN hafd.account_operations ao ON ao.account_id = a.id
                                 AND ao.op_type_id = 18   -- custom_json: uses the (account_id, op_type_id) index
  JOIN hafsql.operation_custom_json_view v ON v.id = ao.operation_id
  WHERE a.name = 'your-account'
    AND v.custom_id = 'your-app-id'
)
SELECT
  (hafsql.to_json(payload))->>'subject' AS subject,
  (hafsql.to_json(payload))->>'action'  AS action
FROM account_notes
WHERE (hafsql.to_json(payload))->>'action' IN ('create', 'edit')
  AND (hafsql.to_json(payload))->>'subject' = ANY($1::text[])
```


## 13  `haf_operations.body` — always `{type, value}`

The `hafsql.haf_operations` view builds `body` as
`jsonb_build_object('type', <op name without prefix>, 'value', <op body>)`, so the
operation fields are **always** one level down:

```js
const op = row.body.value;      // ✅ op.voter, op.author, op.permlink
// ❌ row.body.voter — undefined
```

```sql
SELECT body->'value'->>'voter' FROM hafsql.haf_operations WHERE ...
```

(`row.body?.value ?? row.body` is a safe pattern if the same code also handles
op bodies from the Hive API, which are not wrapped this way.)


## 14  `hafsql.comments` payout columns

On the current public node the payout columns in `hafsql.comments` are `numeric`
(verified 2026-11). Older HafSQL versions returned `"N.NNN HBD"` strings, where a
direct `::float` cast fails. If your code must run against several nodes,
`SPLIT_PART(col::text, ' ', 1)::numeric` works for **both** forms:

```sql
-- In SQL: extract numeric value with SPLIT_PART
SELECT
  permlink,
  title,
  created,
  cashout_time,
  SPLIT_PART(pending_payout_value::text, ' ', 1)::numeric  AS pending_payout,
  SPLIT_PART(total_payout_value::text,   ' ', 1)::numeric  AS total_payout,
  SPLIT_PART(curator_payout_value::text, ' ', 1)::numeric  AS curator_payout
FROM hafsql.comments
WHERE author = $1
  AND parent_author = ''
  AND SPLIT_PART(pending_payout_value::text, ' ', 1)::numeric > 0.001
ORDER BY pending_payout DESC
LIMIT 100
```

```js
// In JS: simple string parse (HBD-string format)
const pendingPayout = parseFloat(row.pending_payout_value) || 0;
// parseFloat("1.234 HBD") === 1.234 ✓
```

**Active vs paid-out posts:** A post is active (within payout window) when
`created > NOW() - INTERVAL '7 days'` or `cashout_time > NOW()`. Use `pending_payout_value`
for active posts and `total_payout_value + curator_payout_value` for paid-out posts.

**Tags filtering:** `comments.tags` is a JSONB array. Filter with the containment
operator:
```sql
WHERE tags @> jsonb_build_array($1::text)   -- posts with a specific tag
-- or
WHERE category = $1                          -- posts in a community / main tag
```

**Sub-account query pattern:** To include dot-prefixed sub-accounts (e.g. `user.curation`):
```sql
WHERE (from_account = $1 OR from_account LIKE $1 || '.%')
```


## 15  Production pool setup (circuit breaker + retry)

For applications connecting to the public node or any HafSQL instance under load,
use a pool with connection limits, a per-query statement timeout, retry logic for
transient errors, and a circuit breaker to stop hammering during outages:

```js
const { Pool } = require('pg');
const NodeCache = require('node-cache');

const cache = new NodeCache({ stdTTL: 300, checkperiod: 60 });

const pool = new Pool({
  host:                   process.env.HAFSQL_HOST,
  port:                   parseInt(process.env.HAFSQL_PORT || '5432'),
  database:               process.env.HAFSQL_DB,
  user:                   process.env.HAFSQL_USER,
  password:               process.env.HAFSQL_PASSWORD,
  max:                    5,       // respect shared-node connection limit
  min:                    0,
  idleTimeoutMillis:      5000,
  connectionTimeoutMillis: 5000,   // fail fast so circuit trips quickly
  allowExitOnIdle:        true,
  ssl:                    process.env.HAFSQL_SSL === 'true'
                            ? { rejectUnauthorized: false } : false,
});

pool.on('error', err => console.error('[HafSQL] Pool error:', err.message));

// Circuit breaker — 5 consecutive failures → open for 60 s
const circuit = { failures: 0, openUntil: 0 };
function circuitOpen() {
  if (circuit.failures < 5) return false;
  if (Date.now() >= circuit.openUntil) { circuit.failures = 0; return false; }
  return true;
}

const RETRYABLE = err =>
  err.message?.includes('terminated')   ||
  err.message?.includes('Connection')   ||
  err.message?.includes('timeout exceeded') ||
  err.code === 'ECONNRESET'             ||
  err.code === 'ENOTFOUND'              ||
  err.code === 'ECONNREFUSED';

// max_client_conn = server is at capacity; don't retry, trip circuit immediately
const FAIL_FAST = err => err.message?.includes('max_client_conn');

async function query(sql, params = [], cacheKey = null, ttl = 300, timeout = 15000) {
  if (cacheKey) {
    const hit = cache.get(cacheKey);
    if (hit !== undefined) return hit;
  }
  if (circuitOpen()) throw new Error('HafSQL unavailable — retrying in a moment');

  let lastError;
  for (let attempt = 1; attempt <= 3; attempt++) {
    let client;
    let broken = false;
    try {
      client = await pool.connect();
      // The timeout must be SET LOCAL inside a transaction: see the note below.
      await client.query(`BEGIN READ ONLY; SET LOCAL statement_timeout = ${Number(timeout)}`);
      const result = await client.query(sql, params);
      await client.query('COMMIT');
      circuit.failures = 0;
      if (cacheKey) cache.set(cacheKey, result.rows, ttl);
      return result.rows;
    } catch (err) {
      lastError = err;
      // Never hand a client back to the pool inside an open or failed transaction.
      if (client) {
        try { await client.query('ROLLBACK'); } catch { broken = true; }
      }
      if (FAIL_FAST(err)) {
        circuit.failures++;
        circuit.openUntil = Date.now() + 60000;
        throw err;
      }
      if (RETRYABLE(err)) {
        circuit.failures++;
        circuit.openUntil = Date.now() + 60000;
        await new Promise(r => setTimeout(r, attempt * 1000));
        continue;
      }
      throw err;
    } finally {
      try { client?.release(broken); } catch {}   // true = discard the connection
    }
  }
  throw lastError;
}

module.exports = { query, cache };
```

> Keep `max: 5` when targeting the public node — it has limited connection slots.
> Use `statement_timeout` per query (not globally) so heavy queries time out
> without killing the connection for others.
>
> Set it with `SET LOCAL statement_timeout` inside a transaction, as above. Two other
> ways look right and do not work on the public instance, which sits behind a pooler in
> transaction mode:
>
> - **As a connection option:** `new Pool({ statement_timeout: 15000 })` fails with
>   `unsupported startup parameter: statement_timeout` (seen 2026-12-19).
> - **As a plain `SET` after connecting:** it is silently ignored. Consecutive statements
>   on one client can land on different backends (`pg_backend_pid()` changes between
>   queries), and `current_setting('statement_timeout')` stays at the server default of
>   45 s after the `SET` (seen 2026-12-19, reproduced 2026-12-26).
>
> `BEGIN READ ONLY; SET LOCAL statement_timeout = N` sent as one statement, then the
> query, then `COMMIT`, keeps all three on one backend: a limit set this way cancels a
> slow query with SQLSTATE `57014`. It costs three round trips per query instead of one.
> On any error send `ROLLBACK` before releasing the client, and discard the connection
> if the `ROLLBACK` itself fails.


## 16  Comment edits, stale bodies, and bounding `hafsql.comments` scans

**Every edit is a new op.** `hafsql.operation_comment_view` holds one row per
`comment_operation`, and editing a post or reply broadcasts another one with the
same `author` + `permlink`. Counting rows overcounts, and reading `body` may give
an old version. Deduplicate to the latest version with `DISTINCT ON`:

```sql
SELECT * FROM (
  SELECT DISTINCT ON (c.permlink)
    c.id, c.author, c.permlink, c.parent_author, c.parent_permlink, c.json_metadata,
    hafsql.get_timestamp(c.id) AS created_at      -- timestamp of the latest edit
  FROM hafsql.operation_comment_view c
  WHERE c.author = $1
    AND c.parent_author != ''                     -- replies only
    AND c.id > hafsql.id_from_timestamp(NOW() AT TIME ZONE 'utc' - INTERVAL '90 days', true)
  ORDER BY c.permlink, c.id DESC                  -- DESC → newest version of each permlink wins
) latest
ORDER BY latest.id DESC                           -- then rank the deduped rows by recency
LIMIT 15000
```

**Why the subquery.** `DISTINCT ON` needs its `ORDER BY` to start with the
`DISTINCT ON` column, and `LIMIT` is applied after that ordering. Writing
`… ORDER BY c.permlink, c.id DESC LIMIT 15000` in one level would keep the
first 15 000 permlinks **alphabetically**, not the 15 000 most recent ones.
Dedup in the inner query, then order by `id DESC` and limit in the outer one.
(If you need every row in the window, drop the `LIMIT` instead.)

Fetch bodies separately for only the subset you need (`LEFT(body, 500)` keeps rows small).

**`hafsql.comments.body` can be stale** for very recent content: it may still
hold the original body before the author edited it. When an edit matters (e.g.
detecting a mention added after posting), re-fetch the latest body from a Hive
API node (`condenser_api.get_content`) for recent posts with no match in HafSQL.

**Bound `hafsql.comments` by `created`.** `comments.id` is not an op id, so
`id_from_timestamp` does not apply. Filter on `created` (and `author`) instead,
and always add an upper age bound for multi-account lookups:

```sql
SELECT author, MAX(created) AS last_post
FROM hafsql.comments
WHERE author = ANY($1::text[])
  AND created > NOW() - INTERVAL '3 years'       -- avoids a full scan for inactive accounts
GROUP BY author
```


## 17  DHF payouts — `operation_proposal_pay_table`

Hive Decentralized Fund (DHF / proposal) payouts are **virtual ops**
(`proposal_pay_operation`), not transfers. They never appear in
`operation_transfer_table`; use the dedicated table:

```sql
SELECT
  payment::float                        AS amount,
  proposal_id,
  hafsql.get_timestamp(id)              AS ts,
  hafsql.get_timestamp(MIN(id) OVER())  AS first_inflow,
  COUNT(*) OVER()                       AS total_payment_count,
  SUM(payment) OVER()::float            AS total_received_all
FROM hafsql.operation_proposal_pay_table
WHERE payer = 'hive.fund'
  AND receiver = $1
  AND symbol = 'HBD'
  AND proposal_id != 0         -- proposal 0 is the Return Proposal (funds back to the DHF)
ORDER BY id DESC
LIMIT 200
```

- No timestamp column: use `hafsql.get_timestamp(id)`.
- Group by `proposal_id, receiver`, not just `receiver`: one account can run several proposals.
- Current proposal votes are in `hafsql.proposal_approvals`; live proposal state
  (daily_pay, funded vs. unfunded) comes from `condenser_api.list_proposals`. Proposals
  ranked below the Return Proposal's vote total receive nothing.


## 18  Community / category of a post — hivemind join

`hafsql.comments.category` gives the root post's main tag or community, but for
data from `operation_comment_view` (or to classify replies by the community of
their root post), join through hivemind:

```sql
SELECT b.*, hcd.category
FROM base b                                         -- e.g. the DISTINCT ON CTE from §16
JOIN hivemind_app.hive_accounts      ha  ON ha.name        = b.author
JOIN hivemind_app.hive_permlink_data hpd ON hpd.permlink   = b.permlink
JOIN hivemind_app.hive_posts         hp  ON hp.author_id   = ha.id
                                        AND hp.permlink_id = hpd.id
LEFT JOIN hivemind_app.hive_category_data hcd ON hcd.id    = hp.category_id
```

**Microblog / snap detection:** classify by community id, not by `parent_permlink`
patterns. Replies to another user's snap carry a random permlink with no marker.

| Community | On-chain title | Created | Platform | Evidence (2026-12-09) |
|-----------|----------------|---------|----------|------------------------|
| `hive-124838` | Snaps | 2024-10-04 | PeakSnaps / Snapie | latest 20 posts all by container `peak.snaps`, app `peakd` |
| `hive-125125` | Town Square | 2019-11-12 | Ecency Waves | container posts by `ecency`, mostly app `ecency` |
| `hive-115814` | Sportsblock | 2025-10-17 | Sportsbites | containers by `sportsblock` / `sportsbites`, app `sportsblock` |
| `hive-167922` | LeoFinance | 2019-11-26 | LeoFinance (mixed blog and threads, so detect LeoThreads by `json_metadata.app` starting with `leothreads` or by `parent_author`) | mixed apps, `leothreads` most common |

Source: `bridge.get_community` (title, created date) and `bridge.get_ranked_posts`
(`sort: "created"`, latest 20 posts: authors and `json_metadata.app`) on
`api.hive.blog`, 2026-12-09. The mapping from community to front-end is an
observation, not something the chain guarantees: apps can move to a new community.
Re-check with:

```bash
curl -s https://api.hive.blog -d '{"jsonrpc":"2.0","method":"bridge.get_community","params":{"name":"hive-124838"},"id":1}'
```


## 19  Index cheat-sheet — write queries that hit these

| Table | Useful indexes | Implication |
|-------|---------------|-------------|
| `operation_transfer_table` | `(from_account, id)`, `(to_account, id)`, `(memo, id)`, `(amount)` | Always filter on an account **or** memo, plus `id >` a bound. Memo lookups (deposit IDs) are indexed |
| `operation_vote_view` | `(voter, id)`, `(author, id)` | One voter per query (§3 parallel scan) |
| `operation_*_table` (most) | `(<account col>)`, unique `(id)` | Account filter first, `id_from_timestamp` for time |
| `operation_proposal_pay_table` | `(receiver)`, `(proposal_id)` | |
| `hafd.account_operations` | unique `(account_id, account_op_seq_no)`, `(account_id, op_type_id)` | Cursor pagination (§12); per-account op-type scans |
| `hafd.operations` | partial on `body_value->>'author'` (+ `permlink`) for `op_type_id IN (0, 1, 72)` | Author/permlink lookups on vote (0), comment (1), and effective_comment_vote (72) are indexed. Other body fields are not |
| `hafd.operation_types` | unique `(name)` | |

A filter on an unindexed column (e.g. `memo LIKE '%x%'`, `amount::text`, JSONB
fields other than the above) over a wide id range will time out on the public node.


## 20  Query patterns for multi-account and dashboard work

### Full-history totals + a limited page in one query

Window functions are evaluated **before** `LIMIT`, so `SUM(...) OVER()` returns the
total over all matching rows while only N rows are returned (see the §17 query).
That saves a separate `COUNT/SUM` query.

### Per-account time bounds with parallel `unnest`

When each account needs its own window (e.g. "first 90 days after account
creation"), pass parallel arrays and join on them:

```sql
SELECT c.author, LEFT(c.body, 20000) AS body, c.created AS ts
FROM (SELECT unnest($1::text[])        AS author,
             unnest($2::timestamptz[]) AS account_created) accs
JOIN hafsql.comments c ON c.author = accs.author
WHERE c.parent_author = ''
  AND c.created >= accs.account_created
  AND c.created <= accs.account_created + ($3 || ' days')::interval
ORDER BY c.author, c.created ASC
```

For thousands of accounts, run it in **chunks of ~1000**, drop row references after
each chunk (`rows = null`), and `await new Promise(r => setImmediate(r))` between
chunks so V8 can garbage-collect. Without this, long scans run out of memory.

### Sub-accounts and memo matching

Include dot sub-accounts with `(from_account = $1 OR from_account LIKE $1 || '.%')`.
When matching exchange deposit memos, drop memos that aren't deposit IDs:

```sql
AND (length(trim(memo)) >= 8 OR trim(memo) ~ '^[0-9]{5,}$')   -- long or numeric deposit IDs
AND trim(memo) NOT LIKE '#%'                                    -- encrypted memos
AND NOT (trim(memo) ~ '^[a-z][a-z0-9.-]{2,19}$')                -- username-like memos
```

### Finding new accounts in a period

```sql
SELECT name, created_at, post_count, reputation
FROM hivemind_app.hive_accounts_info_view
WHERE created_at >= $1::timestamp AND created_at < $2::timestamp
  AND post_count > 0
ORDER BY created_at DESC
```


## 21  Social graph — follows, mutes, blacklists, reblogs

The `hafsql` social relations are **views over hivemind tables** with the account
names already joined in (verified 2026-12-19 from the view definitions):

| View | Columns | Underlying table and indexes |
|------|---------|------------------------------|
| `hafsql.follows` | `follower_name`, `following_name`, `follower_id`, `following_id`, `block_num` | `hivemind_app.follows` — unique `(follower, following)`, `(following)` |
| `hafsql.mutes` | `muter_name`, `muted_name`, `block_num` | `hivemind_app.muted` |
| `hafsql.blacklists` | `blacklister_name`, `blacklisted_name`, `block_num` | `hivemind_app.blacklisted` |
| `hafsql.reblogs` | `account_name`, `author`, `permlink`, `post_id`, `created_at` | `hivemind_app.hive_reblogs` — unique `(blogger_id, post_id)`, `(post_id)` |

```sql
-- Who $1 follows (1 722 rows in ~360 ms)
SELECT following_name FROM hafsql.follows WHERE follower_name = $1;

-- Does $1 follow $2? (~170 ms)
SELECT 1 FROM hafsql.follows WHERE follower_name = $1 AND following_name = $2;

-- Followers of $1: paginate, do not count
SELECT follower_name FROM hafsql.follows WHERE following_name = $1 LIMIT 100;
```

- There is **no timestamp on follows or mutes**, only `block_num`.
- **Follower / following counts:** read `followers` and `following` from
  `hivemind_app.hive_accounts_info_view`. `COUNT(*)` on `hafsql.follows` took ~0.9 s for
  an account with 33 000 followers.
- **An account's reblogs, newest first:** `hafsql.reblogs WHERE account_name = $1 ORDER BY created_at DESC`
  took ~4 s (no index on blogger + time). Use `hivemind_app.hive_feed_cache` instead (§23).
- **Reblog count of a post:** `hivemind_app.hive_reblogs WHERE post_id = $1` uses the `(post_id)` index (~170 ms).
  `post_id` is the **hivemind** post id (§23), not `hafsql.comments.id`.


## 22  Communities — details, subscriptions, roles

| Need | Source | Notes |
|------|--------|-------|
| Community details | `hivemind_app.hive_communities WHERE name = $1` | `title`, `about`, `description`, `flag_text`, `subscribers`, `num_authors`, `num_pending`, `rank`, `lang`, `is_nsfw`, `settings` (JSONB). Unique index on `name`. |
| Directory | `… ORDER BY rank` | ~4 300 communities in total (4 270 on 2027-01-01), every one with `rank > 0`, so a `rank > 0` filter excludes nothing today; index `(rank, id)`. A GIN full-text index exists on `to_tsvector('english', title || ' ' || about)`. |
| An account's subscriptions | `hafsql.community_subs WHERE account_name = $1` | `community_name`, `created_at` |
| Roles and flair | `hafsql.community_roles WHERE community_name = $1` | `role` (text), `role_id`, `title` (the user's flair in that community) |

`hafsql.community_roles.role` is derived from `role_id` in the view:

| `role_id` | `role` |
|-----------|--------|
| 8 | `owner` |
| 6 | `admin` |
| 4 | `mod` |
| 2 | `member` |
| 0 | `guest` |
| -2 | `muted` |

```sql
-- Moderation team of a community (~170 ms)
SELECT account_name, role, title
FROM hafsql.community_roles
WHERE community_name = $1 AND role_id >= 4;
```

**Posts in a community, newest first** — two equivalent routes, both ~170–200 ms:

```sql
-- Simple: body and tags in one step, index (category, id)
SELECT author, permlink, title, created
FROM hafsql.comments
WHERE parent_author = '' AND category = $1 AND NOT deleted
ORDER BY id DESC LIMIT 20;

-- With moderation flags (§23): partial index (community_id, id DESC)
SELECT ha.name AS author, pd.permlink, hp.is_muted
FROM hivemind_app.hive_posts hp
JOIN hivemind_app.hive_accounts ha      ON ha.id = hp.author_id
JOIN hivemind_app.hive_permlink_data pd ON pd.id = hp.permlink_id
WHERE hp.community_id = (SELECT id FROM hivemind_app.hive_communities WHERE name = $1)
  AND NOT hp.is_pinned AND hp.depth = 0 AND hp.counter_deleted = 0
ORDER BY hp.id DESC LIMIT 20;
```

Pinned posts: same query with `hp.is_pinned` instead of `NOT hp.is_pinned` (there is a
partial index for it).


## 23  Post state, ranking and blog feeds — `hivemind_app.hive_posts`

`hafsql.comments` has the content; `hivemind_app.hive_posts` has the **state a
front-end needs to decide what to show**:

| Columns | Meaning |
|---------|---------|
| `is_muted`, `muted_reasons`, `is_hidden` | Muted by community moderators / hidden |
| `is_pinned`, `is_nsfw` | Pinned in its community; NSFW flag |
| `children`, `total_votes`, `net_votes` | Reply count and vote counts |
| `sc_hot`, `sc_trend` | The Hot and Trending scores used by `bridge.get_ranked_posts` |
| `depth`, `root_id`, `parent_id` | Position in the thread (hivemind ids) |

**The two id spaces are different.** `hivemind_app.hive_posts.id` is not
`hafsql.comments.id`. Join on author + permlink:

```sql
SELECT hp.id, hp.is_muted, hp.is_pinned, hp.is_nsfw, hp.children, hp.total_votes, hp.sc_hot, hp.sc_trend
FROM hivemind_app.hive_posts hp
JOIN hivemind_app.hive_accounts ha      ON ha.id = hp.author_id
JOIN hivemind_app.hive_permlink_data pd ON pd.id = hp.permlink_id
WHERE ha.name = $1 AND pd.permlink = $2
  AND hp.counter_deleted = 0;                  -- ~170 ms, unique (author_id, permlink_id, counter_deleted)
```

**Hot / Trending** (chain-wide, ~170 ms). The partial indexes on `sc_hot` and `sc_trend`
only cover unpaid root posts, so keep all three conditions:

```sql
SELECT ha.name AS author, pd.permlink, hp.sc_hot
FROM hivemind_app.hive_posts hp
JOIN hivemind_app.hive_accounts ha      ON ha.id = hp.author_id
JOIN hivemind_app.hive_permlink_data pd ON pd.id = hp.permlink_id
WHERE NOT hp.is_paidout AND hp.counter_deleted = 0 AND hp.depth = 0
ORDER BY hp.sc_hot DESC, hp.id DESC            -- or hp.sc_trend
LIMIT 20;
```

**Blog feed (own posts + reblogs).** `hivemind_app.hive_feed_cache` holds one row per
post an account wrote or reblogged, indexed `(account_id, created_at DESC, post_id DESC)`:

```sql
SELECT fc.post_id, fc.created_at
FROM hivemind_app.hive_feed_cache fc
WHERE fc.account_id = (SELECT id FROM hivemind_app.hive_accounts WHERE name = $1)
ORDER BY fc.created_at DESC, fc.post_id DESC
LIMIT 20;                                      -- ~170 ms
```

**Newest posts for a tag:** `hivemind_app.hive_post_tags` has a unique index
`(tag_id, post_id DESC)`; resolve the tag through `hivemind_app.hive_tag_data` (~190 ms).
`hafsql.comments WHERE tags @> jsonb_build_array($1::text)` (§14) also works and returns
the body in the same query.

> ⚠️ **Hivemind time columns are `timestamp` without time zone, holding UTC**
> (`hive_posts.created_at`, `payout_at`, `hive_feed_cache.created_at`,
> `hive_notification_cache.created_at`, …). `hafsql.comments.created` is `timestamptz`.
> A driver that reads a zone-less timestamp as **local time** shifts every hivemind
> time by the machine's UTC offset — node-postgres does this by default. Observed
> 2026-12-19: the same post read 18:46 UTC from `hafsql.comments` and 02:46 UTC the next
> day from `hive_posts` on a UTC-8 machine. Fix it once:
>
> ```sql
> SELECT hp.created_at AT TIME ZONE 'utc' AS created_at …   -- per query
> ```
> ```js
> // or for the whole process (node-postgres): parse OID 1114 as UTC
> require('pg').types.setTypeParser(1114, s => new Date(s.replace(' ', 'T') + 'Z'));
> ```


## 24  Comment trees and microblog timelines

**A whole thread in one query.** `hafsql.comments_table` (the table behind
`hafsql.comments`) has an index on `(root_author, root_permlink)`, so every reply at
every depth comes back at once. Build the tree in code from `parent_author` /
`parent_permlink`:

```sql
SELECT author, permlink, parent_author, parent_permlink, created, body
FROM hafsql.comments
WHERE root_author = $1 AND root_permlink = $2 AND NOT deleted
ORDER BY created;
```

Direct replies only: filter on `(parent_author, parent_permlink)`, also indexed. This
replaces one `condenser_api.get_content_replies` call per comment.

Other indexes on `hafsql.comments_table` worth knowing: unique `(author, permlink)`,
`(author, created)`, `(author, id DESC)`, `(category, id)`, GIN on `tags`, and a partial
index for root posts (`parent_author = ''`).

**Microblog timelines.** Short posts ("snaps", "waves", "threads") are **replies to
container posts** written by a per-app account. Filter on `parent_author`:

| Container account | App | Replies in 24 h (2026-12-19) |
|-------------------|-----|------------------------------|
| `ecency.waves` | Ecency Waves | 301 |
| `peak.snaps` | PeakD Snaps / Snapie | 258 |
| `sportsbites` | Sportsblock | 133 |
| `leothreads` | LeoThreads | 56 |

```sql
-- One timeline across all four apps (~170 ms)
SELECT author, permlink, parent_author, parent_permlink, created, body
FROM hafsql.comments
WHERE parent_author = ANY($1::text[])          -- the container accounts
  AND created > NOW() - INTERVAL '2 days'
  AND NOT deleted
ORDER BY created DESC LIMIT 50;

-- Only from accounts the user follows: add  AND author = ANY($2::text[])
-- (~215 ms with 20 authors over 7 days; not measured with 1 000+ authors)
```

A snap's root is the **container**, so the thread query above would return the whole
container. For replies to one snap, walk down with `(parent_author, parent_permlink)`.
The container accounts are an observation, not a chain rule (see §18): keep the list in
one constant and re-check it.


## 25  Notifications and mentions

`hivemind_app.hive_notification_cache` is what `bridge.account_notifications` reads:
`dst` (recipient, hivemind account id), `src`, `type_id`, `score`, `created_at`,
`payload`, `post_id`, `dst_post_id`, `community`, `community_title`. Index `(dst, score)`.

```sql
SELECT n.type_id, n.created_at AT TIME ZONE 'utc' AS created_at, n.score, n.payload, sa.name AS src
FROM hivemind_app.hive_notification_cache n
LEFT JOIN hivemind_app.hive_accounts sa ON sa.id = n.src
WHERE n.dst = (SELECT id FROM hivemind_app.hive_accounts WHERE name = $1)
ORDER BY n.id DESC LIMIT 30;                   -- ~270 ms
```

- **It is a rolling cache of about 90 days** (2026-12-19: oldest row 2026-09-20). Good for
  a notifications tab, not a history source.
- `type_id` values are hivemind's notification types. Observed: `17` rows carry a vote
  value in `payload` (e.g. `($0.08)`). Take the full mapping from the hivemind source
  rather than guessing.
- Mentions are also stored in `hivemind_app.hive_mentions (post_id, account_id, block_num)`.


## 26  Full-text search on the public instance (ParadeDB)

The public instance has ParadeDB `pg_search` (0.25.3 on 2026-12-19) with a BM25 index on
`hivemind_app.hive_post_data (id, title, body)`, restricted to root posts
(`WHERE hivemind_app.is_top_level_post(id)`).

```sql
-- Term search: works, ~730 ms
SELECT id FROM hivemind_app.hive_post_data WHERE body @@@ 'skateboarding' LIMIT 10;
```

`id` is the hivemind post id (§23). Ordering by relevance with
`ORDER BY paradedb.score(id) DESC` returned **"Unsupported query shape"** in the form
tried here, so treat ranked search as unverified. This index is a feature of this
instance, not of HafSQL itself: do not assume it exists on another node.

`pgvector` (0.8.6) is installed too, but the public role is read-only, so embeddings
have to live in your own database.


## 27  Following a `custom_id` incrementally (app indexers)

To index your own custom_json operations (or built-in ones such as `follow`), page by
operation id from a saved cursor instead of re-reading a time window:

```sql
SELECT id, required_posting_auths, required_auths, json
FROM hafsql.operation_custom_json_view
WHERE custom_id = $1
  AND id > $2            -- last id you stored; first run: hafsql.id_from_timestamp(<start>, true)
ORDER BY id
LIMIT 500;               -- ~290 ms for one hour of `follow` ops
```

- **`id` does not fit in a JavaScript number** (e.g. `483907067522842632`). node-postgres
  returns `bigint` as a string: keep the cursor as a string or `BigInt`, never `Number()`.
- The `follow` id carries **both** follows and reblogs: `["follow", {...}]` and
  `["reblog", {...}]`. Check element 0 before reading element 1.


## 28  Pitfalls checklist

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Filtering `haf_operations` by JSONB body fields | Slow scans / timeouts | Use the typed, account-indexed `operation_*` tables (§1) |
| Joining `hivemind_app.hive_accounts` on `haf_id` | `column ha.haf_id does not exist` | The column was removed: join on `name` (§1) |
| `dynamic_global_properties … LIMIT 1` without `ORDER BY block_num DESC` | Stale ratio from an arbitrary old block | `ORDER BY block_num DESC LIMIT 1` (§4) |
| Joining `dynamic_global_properties` without the LIMIT subquery | Result × 100 M rows; client OOM | Scalar subquery `(SELECT vests_per_hive … ORDER BY block_num DESC LIMIT 1)` (§4) |
| `vests * vests_per_hive` | HP millions of times too big | `vests / vests_per_hive` — it is VESTS per HIVE (§4) |
| Wrong rshares factor in vote value | Vote values 50× too large (no `0.02`) or `$0.00` (no `1e6`) | `rshares = effectiveVests * 1e6 * 0.02` (§5) |
| `parseAmt` without precision division | HIVE/HBD 1000× and VESTS 10⁶× too large; only same-asset ratios (e.g. stake share) come out right by accident | Use precision-aware parseAmt (§7) |
| `rc_api.find_rc_accounts` params wrapped in array | `"Bad Cast: Invalid cast from array_type to Object"` | Pass plain object: `{ accounts: [u] }`, not `[{ accounts: [u] }]` |
| RC/VP `current_mana` used raw | Shows stale low % that ignores time since last activity | Regenerate forward: `stored + elapsed * (max / regen_secs)` (§6) |
| `acc.reputation` from HAFAH `get_accounts` | Always `0` | Use hivemind view or `follow_api.get_account_reputations` (§10) |
| `hive_accounts_info_view.post_count` | Includes comments, overstates root-post count | Query `hafsql.comments WHERE parent_author=''` (§10) |
| `comments.id` used as op id | Wrong results on time-filter | `comments.id` is NOT an op id; filter by `created` timestamp |
| Time-filtering via JS after big fetch | Slow, hits LIMIT before covering full range | Use `id_from_timestamp` in SQL WHERE (§3) |
| `fmtUsd` (toFixed(2)) for vote values | Small values show as `$0.00` | Use `toFixed(4)` for vote table cells |
| Ratio from raw `total_vesting_fund_hive / total_vesting_shares` | HP 1000× too small | Raw columns are ×1e3 / ×1e6 — use `1 / vests_per_hive` (§4, §11) |
| `haf_operations.body.voter` (or any field) is undefined | The view wraps body as `{ type, value }` | Use `row.body.value` / `body->'value'` (§13) |
| History page bounded by `operation_id >= id_from_timestamp(...)` | Timeout for active accounts | Page by `account_op_seq_no` in a MATERIALIZED CTE (§12) |
| Account-index custom_json join without `op_type_id = 18` | Timeout | Add `ao.op_type_id = 18` (§12) |
| Op type name without `hive::protocol::` prefix | `WHERE ot.name = 'vote_operation'` matches nothing | Full name is `hive::protocol::vote_operation`; strip for display only (§1) |
| `pending_payout_value` / `total_payout_value` cast directly to float | Cast fails (string "1.234 HBD") | Use `SPLIT_PART(col::text, ' ', 1)::numeric` in SQL (§14) |
| Combined `WHERE voter = ANY($1)` over many voters | Slow bitmap scan; times out for wide windows | One query per voter in parallel (§3 — per-voter parallel scan) |
| Querying `operation_comment_reward_table` with a 7-day window | Returns payouts for posts from 2 weeks ago, misses this week's | Use 30-day window (§2) |
| `hafsql.to_json(payload)` on `operation_custom_json_view` | `column "payload" does not exist` | The column is `json` (text): `hafsql.to_json(json)` (§1) |
| Querying `hafsql.operation_types` | `relation does not exist` (silent if caught) | Use `hafsql.haf_operation_types` / `hafd.operation_types` with the `hive::protocol::` prefix (§1) |
| Counting rows in `operation_comment_view` | Edited posts counted 2+ times; old body text | `DISTINCT ON (permlink) … ORDER BY permlink, id DESC` in a subquery, then `ORDER BY id DESC LIMIT` outside (§16) |
| Trusting `hafsql.comments.body` for just-edited posts | Text added in an edit is missing | Re-fetch recent bodies from the Hive API (§16) |
| Looking for DHF payouts in transfers | 0 rows. Proposal pay is a virtual op | `operation_proposal_pay_table`, `payer='hive.fund'`, `proposal_id != 0` (§17) |
| Detecting snaps by `parent_permlink` pattern | Misses replies to other users' snaps | Classify by community id via the hivemind join (§18) |
| `hafsql.comments` lookup with no `created` bound | Full scan / timeout for inactive accounts | Add `created > NOW() - INTERVAL 'N'` (§16) |
| Applying `rawRepToDisplay` to `hafsql.reputations.rep` | Nonsense reputation | `rep` is already display-scale. Convert only the raw `reputation` (§1) |
| Big multi-account scan in a single query/array | Node heap OOM | Chunk ~1000 accounts, null rows, `setImmediate` between chunks (§20) |
| Hivemind `timestamp` columns read as local time | Every hivemind time is off by the machine's UTC offset | `AT TIME ZONE 'utc'`, or parse OID 1114 as UTC in the driver (§23) |
| `statement_timeout` passed as a connection option | `unsupported startup parameter: statement_timeout` | `SET LOCAL statement_timeout` inside a transaction (§15) |
| Plain `SET statement_timeout` after connecting | No error; the setting is ignored (pooler in transaction mode) and queries run to the server default of 45 s | `BEGIN READ ONLY; SET LOCAL statement_timeout = N`, the query, `COMMIT`; `ROLLBACK` on error (§15) |
| Joining `hafsql.comments.id` to `hivemind_app.hive_posts.id` | Wrong or no rows — different id spaces | Join on author + permlink (§23) |
| `COUNT(*)` on `hafsql.follows` for follower counts | ~1 s per popular account | `followers` / `following` from `hive_accounts_info_view` (§21) |
| `hafsql.reblogs … ORDER BY created_at DESC` for one account | ~4 s | `hivemind_app.hive_feed_cache` (§23) |
| One `get_content_replies` call per comment to build a thread | Hundreds of round-trips | One query on `root_author` + `root_permlink` (§24) |
| Thread query on a snap's `root_author` / `root_permlink` | Returns the whole container | Walk `(parent_author, parent_permlink)` from the snap (§24) |
| Treating `hive_notification_cache` as history | Nothing older than ~90 days | Use it for recent notifications only (§25) |
| `Number(id)` on a custom_json op id used as a cursor | Precision loss, skipped or repeated ops | Keep the id as a string or `BigInt` (§27) |
| Reading `follow` custom_json as follows only | Reblogs counted as follows | Check `json[0]`: `"follow"` or `"reblog"` (§27) |
