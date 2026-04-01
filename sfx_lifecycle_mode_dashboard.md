# SFX Lifecycle Campaign Mode Dashboard — Context Document

## Overview

This dashboard tracks the performance and budget of **SFX Lifecycle Campaigns** — retailer-specific campaigns on the Instacart Whitelabel (WL/SFX) platform. It covers campaign catalog, on-platform performance, CRM-attributed performance, and spend.

### What is SFX Lifecycle Campaigns?
SFX Lifecycle Campaigns enables Enterprise retailers on Storefront Pro (SFX) to automatically send lifecycle-based marketing campaigns to users at key moments in their journey — at signup (D0), when they go stale (D14/D28), and when they deep-churn (D84/D98/D126). Campaigns are turnkey and evergreen, powered by the Instacart Growth Systems Treatment Serving pipeline. Retailers configure campaigns via IPP Tooling (Automated Campaigns page) with self-serve controls for offer type, CRM channels, and campaign toggling.

**Owned by:** Growth Systems → Lifecycle Incentive + Marketing Tooling and Platform
**Slack channel:** #prj-incentives-experience-sfx

### Campaign Types
SFX lifecycle campaigns fall into three types, identified by the `campaign_type` property in `rds.customers.campaign_property_configs`:

| campaign_type | Day Bucket | Trigger | Incentive Types | Flow | On-Platform Visibility |
|---|---|---|---|---|---|
| `sfx_activation` | D0 | Day 0 (signup) | N Free Deliveries or non-incentive | Online / Auto-redeem | Always visible |
| `sfx_stale_activation` | D14 | 14 days post-signup, 0 lifetime orders | $ off or non-incentive | Offline batch / CRM C2R | Visible only after redemption |
| `sfx_stale_activation` | D28 | 28 days post-signup, 0 lifetime orders | $ off or non-incentive (reissuable) | Offline batch / CRM C2R | Visible only after redemption |
| `sfx_deep_churn` | D84 | 84 days since last purchase | $ off or NFD | Offline batch / CRM C2R | Visible only after redemption |
| `sfx_deep_churn` | D98 | 98 days since last purchase | $ off or NFD | Offline batch / CRM C2R | Visible only after redemption |
| `sfx_deep_churn` | D126 | 126 days since last purchase | $ off or NFD (reissuable) | Offline batch / CRM C2R | Visible only after redemption |

### Day Bucket Logic
The day bucket is derived from `campaign_type` + `reissuable` property + campaign name:

| Day Bucket | campaign_type | reissuable | name pattern |
|---|---|---|---|
| D0 | sfx_activation | — | — |
| D14 | sfx_stale_activation | false | — |
| D28 | sfx_stale_activation | true | — |
| D84 | sfx_deep_churn | — | ILIKE '%Day 84%' |
| D98 | sfx_deep_churn | — | ILIKE '%Day 98%' |
| D126 | sfx_deep_churn | true | — |

### Reissue Rules
- **D28**: Offer reissues every 14 days if the user has not placed any order
- **D126**: Offer reissues every 28 days if the user still has not placed a new order (and still meets the 126-day deep churn rule)

### Full Suite
A retailer is considered **Full Suite** when they have campaigns configured across all 6 lifecycle stages: D0, D14, D28, D84, D98, D126.

### Offer Types
Offer type is derived from `rds.customers.discount_policies` via `retailer_campaigns.discount_policy_ids[0]::NUMBER`:
- `free_delivery` — `subtracts_from = 'delivery_fees'`
- `dollar_off` — `subtract_value_cents > 0`
- `non_incentive` — NULL discount policy and campaign name contains "non-incentive"
- `not_configured` — NULL discount policy, name does not match non-incentive

### On-Platform vs CRM
- **D0 campaigns** are on-platform: the offer is auto-applied when a user activates SFX. No CRM required. However, D0 *can* also have an associated CRM campaign (email/push) in the future — this will be a **separate named campaign**.
- **D14/D28/D84/D98/D126 campaigns** use CRM (Click-to-Redeem): a Braze email or push notification is sent to the user, who must click to redeem the offer. CRM is delivered via the offline batch flow through CRMS → Braze.
- **On-platform and CRM are always separate named campaigns** — they will never share the exact same campaign record.
- However, the same user journey (and order) can appear in both the on-platform table (Query 02a) and the CRM table (Query 02b). The two views are **NOT additive** — they are different lenses on campaign performance. Do not sum GMV/orders across both tables.

### How Campaigns Are Created
Campaigns are created via a backend rake task (`create_crm_whitelabel_campaigns.rake`) that reads YAML configuration files (`domains/campaigns_domain/lib/data/whitelabel_crm/shared/lifecycle/`). CSM team triggers onboarding via IPP professional page.

---

## Dashboard Queries

---

### Query 00 — Campaign Catalog

**Purpose:** Master list of all active/paused SFX lifecycle campaigns across all retailers. The source of truth for which campaigns exist, their type, day bucket, and dates.

**Chart:** None (raw table)

**Tables Used:**
| Table | Purpose |
|---|---|
| `rds.customers.retailer_campaigns` | Core campaign record — name, status, dates, store_configuration_id |
| `rds.customers.campaign_properties` | Key-value properties attached to each campaign |
| `rds.customers.campaign_property_configs` | Defines property keys (e.g. `campaign_type`, `reissuable`) |

**Key Logic:**
- Filters to `campaign_type IN ('sfx_activation', 'sfx_stale_activation', 'sfx_deep_churn')` and `status IN ('active', 'paused')`
- `retailer_name` is extracted from campaign name via `REGEXP_REPLACE` — strips everything from the lifecycle keyword onwards (e.g. "Signup", "Stale Activation", "Activation Day")
- `reissuable` property is fetched via a pre-filtered subquery (to avoid fan-out) and used to distinguish D14 vs D28, and D84/D98 vs D126
- `is_hidden` is NOT filtered — this is an internal dashboard

**Expected Output:** ~62 rows (one per campaign across all retailers and day buckets)

**SQL:**
```sql
-- QUERY 00: SFX LIFECYCLE CAMPAIGN CATALOG
SELECT
    rc.id                        AS campaign_id,
    rc.store_configuration_id,
    TRIM(
        REGEXP_REPLACE(
            rc.name,
            '\\s*(Signup|Stale Activation|Deep Churn|Activation Day).*',
            '',
            1, 1, 'i'
        )
    )                            AS retailer_name,
    rc.name                      AS campaign_name,
    rc.status,
    cp.value                     AS campaign_type,
    reis.value                   AS reissuable,
    CASE
        WHEN cp.value = 'sfx_activation'                                THEN 'D0'
        WHEN cp.value = 'sfx_stale_activation' AND reis.value = 'false' THEN 'D14'
        WHEN cp.value = 'sfx_stale_activation' AND reis.value = 'true'  THEN 'D28'
        WHEN cp.value = 'sfx_deep_churn'       AND reis.value = 'true'  THEN 'D126'
        WHEN cp.value = 'sfx_deep_churn'       AND rc.name ILIKE '%Day 84%' THEN 'D84'
        WHEN cp.value = 'sfx_deep_churn'       AND rc.name ILIKE '%Day 98%' THEN 'D98'
        ELSE 'unknown'
    END                          AS day_bucket,
    rc.starts_at::DATE           AS campaign_start_date,
    rc.ends_at::DATE             AS campaign_end_date,
    rc.created_at::DATE          AS campaign_created_date
FROM rds.customers.retailer_campaigns rc
JOIN rds.customers.campaign_properties cp
    ON cp.retailer_campaign_id = rc.id
JOIN rds.customers.campaign_property_configs cpc
    ON cp.campaign_property_config_id = cpc.id
   AND cpc.key = 'campaign_type'
LEFT JOIN (
    SELECT cp2.retailer_campaign_id, cp2.value
    FROM rds.customers.campaign_properties cp2
    JOIN rds.customers.campaign_property_configs cpc2
        ON cp2.campaign_property_config_id = cpc2.id
       AND cpc2.key = 'reissuable'
) reis ON reis.retailer_campaign_id = rc.id
WHERE cp.value IN ('sfx_activation', 'sfx_stale_activation', 'sfx_deep_churn')
  AND rc.status IN ('active', 'paused')
ORDER BY retailer_name, day_bucket;
```

---

### Query 01 — KPI Cards

**Purpose:** Single-row summary of campaign coverage across all retailers. Powers 6 metric cards at the top of the dashboard.

**Chart:** 6 metric cards (screenshot in dashboard)
- Total Retailers (active or paused)
- Total Full Suite Retailers (active or paused)
- Total Campaigns (active or paused)
- Total Active Retailers
- Total Active Full Suite Retailers
- Total Active Campaigns

**Tables Used:**
| Table | Purpose |
|---|---|
| `rds.customers.retailer_campaigns` | Campaign status and name |
| `rds.customers.campaign_properties` | campaign_type and reissuable properties |
| `rds.customers.campaign_property_configs` | Property key definitions |

**Key Logic:**
- Uses the same `sfx_campaigns` CTE as Query 00 to identify all 62 campaigns
- Intermediate CTE `by_retailer` aggregates per retailer: how many day buckets configured, how many active, how many paused
- Final SELECT rolls up to a single row of 7 KPIs
- **Full Suite** = retailer has all 6 distinct day buckets configured (`day_buckets_configured = 6`)
- **Full Suite Active** = retailer has exactly 6 active campaigns (`active_count = 6`)
- **Retailers with any active** = at least one campaign is active (`active_count > 0`)

**Expected Output:** 1 row, 7 columns

**Dashboard Section Heading:** *SFX Lifecycle Campaign Coverage — snapshot of how many retailers and campaigns are configured across all activation and re-engagement touchpoints, as of today.*

**Full Suite Definition (for dashboard):** *Retailers with campaigns configured across all 6 lifecycle stages (D0, D14, D28, D84, D98, D126).*

**SQL:**
```sql
WITH sfx_campaigns AS (
    SELECT
        rc.id                        AS campaign_id,
        rc.status,
        cp.value                     AS campaign_type,
        TRIM(REGEXP_REPLACE(rc.name,
            '\\s*(Signup|Stale Activation|Deep Churn|Activation Day).*',
            '', 1, 1, 'i'))          AS retailer_name,
        CASE
            WHEN cp.value = 'sfx_activation'                                THEN 'D0'
            WHEN cp.value = 'sfx_stale_activation' AND reis.value = 'false' THEN 'D14'
            WHEN cp.value = 'sfx_stale_activation' AND reis.value = 'true'  THEN 'D28'
            WHEN cp.value = 'sfx_deep_churn'       AND reis.value = 'true'  THEN 'D126'
            WHEN cp.value = 'sfx_deep_churn' AND rc.name ILIKE '%Day 84%'   THEN 'D84'
            WHEN cp.value = 'sfx_deep_churn' AND rc.name ILIKE '%Day 98%'   THEN 'D98'
        END                          AS day_bucket
    FROM rds.customers.retailer_campaigns rc
    JOIN rds.customers.campaign_properties cp
        ON cp.retailer_campaign_id = rc.id
    JOIN rds.customers.campaign_property_configs cpc
        ON cp.campaign_property_config_id = cpc.id
       AND cpc.key = 'campaign_type'
    LEFT JOIN (
        SELECT cp2.retailer_campaign_id, cp2.value
        FROM rds.customers.campaign_properties cp2
        JOIN rds.customers.campaign_property_configs cpc2
            ON cp2.campaign_property_config_id = cpc2.id
           AND cpc2.key = 'reissuable'
    ) reis ON reis.retailer_campaign_id = rc.id
    WHERE cp.value IN ('sfx_activation', 'sfx_stale_activation', 'sfx_deep_churn')
      AND rc.status IN ('active', 'paused')
),
by_retailer AS (
    SELECT
        retailer_name,
        COUNT(DISTINCT day_bucket)                         AS day_buckets_configured,
        COUNT(CASE WHEN status = 'active' THEN 1 END)      AS active_count,
        COUNT(CASE WHEN status = 'paused' THEN 1 END)      AS paused_count
    FROM sfx_campaigns
    GROUP BY retailer_name
)
SELECT
    COUNT(DISTINCT retailer_name)                                   AS total_retailers,
    SUM(active_count)                                               AS total_active_campaigns,
    SUM(paused_count)                                               AS total_paused_campaigns,
    SUM(active_count) + SUM(paused_count)                          AS total_campaigns,
    COUNT(CASE WHEN active_count > 0          THEN 1 END)          AS retailers_with_any_active,
    COUNT(CASE WHEN day_buckets_configured = 6 THEN 1 END)         AS full_suite_retailers,
    COUNT(CASE WHEN active_count = 6          THEN 1 END)          AS full_suite_active
FROM by_retailer;
```

---

### Query 02 — Campaign Coverage Matrix

**Purpose:** One row per retailer showing the status (active/paused/null) of each of the 6 lifecycle day buckets as columns. Acts as a coverage matrix — instantly shows which retailers have which stages configured and whether they are live.

**Chart:** Pivot table — RETAILER_NAME as rows, D0/D14/D28/D84/D98/D126 as columns, status as values. Filterable by RETAILER_NAME. Shows all 21 retailers by default, or a single retailer when filtered.

**Dashboard Section Heading:** *Campaign Coverage by Lifecycle Stage — status of each retailer's campaigns across all activation and re-engagement touchpoints.*

**Tables Used:**
| Table | Purpose |
|---|---|
| `rds.customers.retailer_campaigns` | Campaign status and name |
| `rds.customers.campaign_properties` | campaign_type and reissuable properties |
| `rds.customers.campaign_property_configs` | Property key definitions |

**Key Logic:**
- Same `sfx_campaigns` CTE as Queries 00 and 01
- Uses `MAX(CASE WHEN day_bucket = 'DX' THEN status END)` to pivot day buckets into columns — one row per retailer
- NULL in a day bucket column = that retailer has not configured that lifecycle stage
- `active` = campaign is live and serving
- `paused` = campaign exists but is not currently serving
- Grouped by `retailer_name`, ordered alphabetically
- A RETAILER_NAME filter is applied in Mode to allow single-retailer drill-down

**Reading the table:**
- Full Suite retailers (Cash Wise Foods, Cub, New Seasons Market per current data) show `active` across all 6 columns
- Retailers with only D0 active are early-stage — they have the activation campaign live but have not yet launched CRM lifecycle stages
- `paused` across D14–D126 (e.g. Metropolitan Market, The Fresh Grocery, Yoke's Fresh Market) indicates campaigns are configured but currently paused — often during IP warming or onboarding review
- Wave 1 retailer onboarding targets all Tier B and below retailers for Stale Activation and Deep Churn CRM campaigns (SFX R4 April '26)

**Expected Output:** ~21 rows (one per retailer), 9 columns (retailer_name, total_campaigns, active_campaigns, paused_campaigns, D0, D14, D28, D84, D98, D126)

**SQL:**
```sql
WITH sfx_campaigns AS (
    SELECT
        rc.id                        AS campaign_id,
        rc.status,
        cp.value                     AS campaign_type,
        TRIM(REGEXP_REPLACE(rc.name,
            '\\s*(Signup|Stale Activation|Deep Churn|Activation Day).*',
            '', 1, 1, 'i'))          AS retailer_name,
        CASE
            WHEN cp.value = 'sfx_activation'                                THEN 'D0'
            WHEN cp.value = 'sfx_stale_activation' AND reis.value = 'false' THEN 'D14'
            WHEN cp.value = 'sfx_stale_activation' AND reis.value = 'true'  THEN 'D28'
            WHEN cp.value = 'sfx_deep_churn'       AND reis.value = 'true'  THEN 'D126'
            WHEN cp.value = 'sfx_deep_churn' AND rc.name ILIKE '%Day 84%'   THEN 'D84'
            WHEN cp.value = 'sfx_deep_churn' AND rc.name ILIKE '%Day 98%'   THEN 'D98'
            ELSE 'unknown'
        END                          AS day_bucket
    FROM rds.customers.retailer_campaigns rc
    JOIN rds.customers.campaign_properties cp
        ON cp.retailer_campaign_id = rc.id
    JOIN rds.customers.campaign_property_configs cpc
        ON cp.campaign_property_config_id = cpc.id
       AND cpc.key = 'campaign_type'
    LEFT JOIN (
        SELECT cp2.retailer_campaign_id, cp2.value
        FROM rds.customers.campaign_properties cp2
        JOIN rds.customers.campaign_property_configs cpc2
            ON cp2.campaign_property_config_id = cpc2.id
           AND cpc2.key = 'reissuable'
    ) reis ON reis.retailer_campaign_id = rc.id
    WHERE cp.value IN ('sfx_activation', 'sfx_stale_activation', 'sfx_deep_churn')
      AND rc.status IN ('active', 'paused')
)
SELECT
    retailer_name,
    COUNT(*)                                              AS total_campaigns,
    COUNT(CASE WHEN status = 'active'      THEN 1 END)   AS active_campaigns,
    COUNT(CASE WHEN status = 'paused'      THEN 1 END)   AS paused_campaigns,
    MAX(CASE WHEN day_bucket = 'D0'   THEN status END)   AS "D0",
    MAX(CASE WHEN day_bucket = 'D14'  THEN status END)   AS "D14",
    MAX(CASE WHEN day_bucket = 'D28'  THEN status END)   AS "D28",
    MAX(CASE WHEN day_bucket = 'D84'  THEN status END)   AS "D84",
    MAX(CASE WHEN day_bucket = 'D98'  THEN status END)   AS "D98",
    MAX(CASE WHEN day_bucket = 'D126' THEN status END)   AS "D126"
FROM sfx_campaigns
GROUP BY retailer_name
ORDER BY retailer_name;
```

---

### Query 03 — Activation Campaign Performance (On-Platform, D0 only)

**Purpose:** Tracks offer redemptions and order outcomes for D0 (Activation) campaigns, sourced entirely from `fact_rfm_campaign_performance`. This is the on-platform view — it captures all outcomes regardless of whether a CRM send influenced the user. Filtered to `sfx_activation` campaigns only.

**Chart:** Pivot table — RETAILER_NAME + CAMPAIGN_NAME as rows, REDEEMED / ORDERS_APPLIED / CR_PCT / GMV / USERS_1FD / USERS_2FD / USERS_3FD as measures. Filtered to one retailer in dashboard view (see screenshot). Mode applies SUM aggregation in chart builder.

**Dashboard Section Heading:** *Activation Campaign Performance — offer redemptions and order outcomes for D0 Activation campaigns, measured from first offer apply to completed delivery.*

**Important caveat (shown in dashboard):** The campaign is always redeemed on-platform, but a user can also convert because of CRM (if there is a D0 Activation CRM campaign too). This table does NOT distinguish between on-platform vs CRM attribution. The next table (Query 04) counts only the CRM-attributed subset of the same orders.

**Tables Used:**
| Table | Purpose |
|---|---|
| `rds.customers.retailer_campaigns` | Campaign catalog — filtered to sfx_activation only |
| `rds.customers.campaign_properties` | campaign_type property filter |
| `rds.customers.campaign_property_configs` | Property key definitions |
| `instadata.etl.fact_rfm_campaign_performance` | Offer issuance, redemption, orders, GMV |

**Metric Definitions (sourced from Portal + Glean):**

| Metric | Definition | Source Column |
|---|---|---|
| REDEEMED | COUNT DISTINCT discount_id — total unique offer issuances (one per user, all workflow states) | `discount_id` |
| ORDERS_APPLIED | COUNT DISTINCT order_delivery_id for completed, finalized deliveries — total FD redemption events (a 3FD user who uses all 3 counts as 3) | `order_delivery_id` WHERE `delivery_state = 'delivered' AND delivery_finalized_ind = 'Y'` |
| CR_PCT | orders_applied / redeemed × 100 — avg FD redemptions per user issued; not a true activation rate for multi-use offers | derived |
| GMV | Sum of `offer_sales_amt_usd` for delivered, finalized orders — GMV of orders where discount was active | `offer_sales_amt_usd` |
| USERS_1FD | COUNT DISTINCT discount_id where user used exactly 1 free delivery | derived from `fds_per_user` subquery |
| USERS_2FD | COUNT DISTINCT discount_id where user used exactly 2 free deliveries | derived from `fds_per_user` subquery |
| USERS_3FD | COUNT DISTINCT discount_id where user used all 3 free deliveries | derived from `fds_per_user` subquery |

**Key Logic:**
- `sfx_campaigns` CTE filters to `cp.value = 'sfx_activation'` (D0 only) and `status IN ('active', 'paused')`
- `retailer_name` extracted via REGEXP_REPLACE stripping "Signup" and "Activation Day" suffixes
- `rfm` CTE aggregates at `campaign_id` level — one row per campaign, no channel dimension
- Final SELECT LEFT JOINs rfm onto campaign catalog — campaigns with no rfm data show NULL (e.g. Cash Wise Foods, The Fresh Grocery, Yoke's Non-Incentive in the screenshot)
- NULL rows = campaign is active/paused but has no offer activity yet (new campaigns, or non-incentive with no tracked discounts)
- CR_PCT is often shown as 0.0% because APPLIED counts all offer issuances (very large number) while ORDERS counts only completed deliveries — the ratio is small but real

**What REDEEMED actually counts:**
`COUNT(DISTINCT discount_id)` — every unique discount record created for this campaign, regardless of `discount_workflow_state`. One row per user who received the offer. Per Portal docs, a stricter definition uses `discount_workflow_state IN ('active', 'exhausted')`. Our version is slightly broader (includes any state) but directionally the same.

**What ORDERS_APPLIED actually counts:**
Total delivery events where the offer was used on a completed, finalized order. For a 3FD campaign, a user who used all 3 free deliveries contributes 3 to this count. `REDEEMED` does not double-count that user — they still appear as 1 in REDEEMED. This means `CR_PCT = ORDERS_APPLIED / REDEEMED` is more accurately read as "avg FDs used per user issued" rather than a traditional activation rate. For a true "% of users who used at least 1 FD", use `USERS_1FD + USERS_2FD + USERS_3FD / REDEEMED`.

**What USERS_1FD / USERS_2FD / USERS_3FD count:**
Per-user FD usage, derived by counting qualifying deliveries per `discount_id` in `fds_per_user`, then bucketing into exactly 1, 2, or 3 uses. Users who received the offer but placed 0 qualifying orders are counted in REDEEMED but not in any of these three columns. `USERS_1FD + USERS_2FD + USERS_3FD` = total users who used at least 1 FD.

**What GMV means here:**
`offer_sales_amt_usd` = order or order-item GMV associated with the discount redemption. For order-level discounts (typical for SFX), this is the full order GMV. Not to be confused with `offer_redeemed_amt_usd` which is the discount value (spend), tracked separately in Query 06.

**Why some rows are NULL:**
- Campaign was recently created and no offers have been issued yet
- Campaign is a non-incentive type with no discount_id tracked in rfm
- Campaign is paused and has never been active

**Expected Output:** ~21 rows (one per D0 campaign, one per retailer), with some NULL rows for new/non-incentive campaigns

**SQL:**
```sql
-- Query 03: D0 Campaign Performance (On-Platform)
WITH sfx_campaigns AS (
    SELECT
        rc.id AS campaign_id,
        TRIM(REGEXP_REPLACE(rc.name, '\\s*(Signup|Activation Day).*', '', 1, 1, 'i')) AS retailer_name,
        rc.name AS campaign_name
    FROM rds.customers.retailer_campaigns rc
    JOIN rds.customers.campaign_properties cp ON cp.retailer_campaign_id = rc.id
    JOIN rds.customers.campaign_property_configs cpc ON cp.campaign_property_config_id = cpc.id AND cpc.key = 'campaign_type'
    WHERE cp.value = 'sfx_activation'
      AND rc.status IN ('active', 'paused')
),
rfm AS (
    SELECT
        campaign_id,
        COUNT(DISTINCT discount_id)                                                              AS redeemed,
        COUNT(DISTINCT CASE WHEN delivery_state = 'delivered' AND delivery_finalized_ind = 'Y'
                            THEN order_delivery_id END)                                          AS orders_applied,
        ROUND(SUM(CASE WHEN delivery_state = 'delivered' AND delivery_finalized_ind = 'Y'
                       THEN offer_sales_amt_usd END), 2)                                         AS gmv
    FROM instadata.etl.fact_rfm_campaign_performance
    GROUP BY 1
),
fds_per_user AS (
    SELECT
        campaign_id,
        discount_id,
        COUNT(DISTINCT CASE WHEN delivery_state = 'delivered' AND delivery_finalized_ind = 'Y'
                            THEN order_delivery_id END) AS fds_used
    FROM instadata.etl.fact_rfm_campaign_performance
    GROUP BY 1, 2
),
fd_breakdown AS (
    SELECT
        campaign_id,
        COUNT(DISTINCT CASE WHEN fds_used = 1 THEN discount_id END) AS users_1fd,
        COUNT(DISTINCT CASE WHEN fds_used = 2 THEN discount_id END) AS users_2fd,
        COUNT(DISTINCT CASE WHEN fds_used = 3 THEN discount_id END) AS users_3fd
    FROM fds_per_user
    GROUP BY 1
)
SELECT
    c.retailer_name,
    c.campaign_name,
    r.redeemed,
    r.orders_applied,
    ROUND(100.0 * r.orders_applied / NULLIF(r.redeemed, 0), 1) AS cr_pct,
    r.gmv,
    fd.users_1fd,
    fd.users_2fd,
    fd.users_3fd
FROM sfx_campaigns c
LEFT JOIN rfm r ON r.campaign_id = c.campaign_id
LEFT JOIN fd_breakdown fd ON fd.campaign_id = c.campaign_id
ORDER BY c.retailer_name;
```

---

### Query 04 — CRM Campaign Performance (All Lifecycle Campaigns with CRM Sends)

**Purpose:** Channel-attributed CRM performance for all SFX lifecycle campaigns that have active Braze sends. Pulls directly from `instadata.etl.crm_campaign_performance_wl`, which is the pre-built, production-grade CRM attribution table used across WL reporting. Covers both D0 (if CRM send exists) and all CRM-based lifecycle stages (D14/D28/D84/D98/D126).

**Chart:** Pivot table — PARTNER_NAME + RETAILER_CAMPAIGN_NAME + MESSAGE_TYPE as rows, SUM of all metric columns as measures. Currently shows data only for retailers with active Braze sends (e.g. Publix). All other SFX retailers will populate as CRM sends begin.

**Dashboard Section Heading:** *CRM Campaign Performance — channel-attributed metrics (email & push) for all lifecycle campaigns with active CRM sends. Orders and GMV reflect last-touch attribution within a 24-hour click window.*

**Tables Used:**
| Table | Purpose |
|---|---|
| `instadata.etl.crm_campaign_performance_wl` | Pre-aggregated daily CRM performance — upper funnel + attributed orders/GMV |
| `rds.customers.retailer_campaigns` | Campaign catalog — used to filter to SFX lifecycle campaigns only |
| `rds.customers.campaign_properties` | campaign_type property filter |
| `rds.customers.campaign_property_configs` | Property key definitions |

**How `crm_campaign_performance_wl` is built (from source dbt SQL):**
- **Source**: `instadata.etl.fact_consumer_notification_wl` (Braze WL sends only)
- **Join path to retailer_campaigns**: `fcn.send_id = campaigns_crms_intention_configurations.crms_intention_configuration_id` → `retailer_campaigns.id`
- **`retailer_campaign_name`** = `COALESCE(rc.name, fcn.message_campaign)` — uses the actual campaign name from `retailer_campaigns` if the join succeeds, otherwise falls back to the Braze campaign name
- **Grain**: Daily — `processed_date` (date_trunc of `first_processed_date_time_utc`) + `message_type` + `message_campaign` + `retailer_campaign_name` + `partner_id`
- **Filters**: `message_tool = 'braze'`, excludes 'CRM Marketing Tool'
- **Incremental**: Runs daily, lookback window of 30 days on each run

**Attribution Logic (last-touch, 24-hour window):**
- An order is attributed to a CRM send if `first_attrib_delivery_created_date_time_utc BETWEEN first_clicked_date_time_utc AND dateadd(hours, 24, first_clicked_date_time_utc)`
- When a user receives multiple messages (e.g. both email and push) that could attribute to the same order, **last click wins**: `RANK() OVER (PARTITION BY user_id, first_attrib_delivery_created_date_time_utc ORDER BY first_clicked_date_time_utc DESC)`
- This ensures each order is counted in **exactly one channel** — no double counting across email and push

**Column Definitions:**

| Column | Definition |
|---|---|
| `processed_date` | Date the CRM message was first processed (daily grain) |
| `message_type` | `email` or `push` — channel |
| `message_campaign` | Braze campaign name |
| `retailer_campaign_name` | Retailer campaign name from `retailer_campaigns.name` (or Braze name if no match) |
| `partner_name` | Retailer name (e.g. "Publix") |
| `partner_id` | Retailer ID — used as join key to `retailer_campaigns.retailer_id` |
| `tot_message` | COUNT DISTINCT message_id — total messages sent |
| `tot_delivered` | COUNT DISTINCT user_id WHERE first_delivered_date_time_utc IS NOT NULL |
| `tot_opened` | COUNT DISTINCT user_id WHERE first_opened_date_time_utc IS NOT NULL |
| `tot_clicked` | COUNT DISTINCT user_id WHERE first_clicked_date_time_utc IS NOT NULL |
| `CTR` | tot_clicked / tot_message (computed in Mode chart builder) |
| `tot_orders` | COUNT DISTINCT order_id attributed within 24h of click (last touch, deduplicated) |
| `CVR` | tot_orders / tot_message (computed in Mode) |
| `tot_activations` | Attributed orders where it was the user's **first order with that retailer** |
| `tot_resurrections_28d` | Attributed orders where user had not ordered in 28+ days |
| `tot_resurrections_84d` | Attributed orders where user had not ordered in 84+ days |
| `gmv` | GMV of attributed delivered orders |
| `tot_unsubs` | Email unsubscribes attributed to this send |
| `tot_uninstalls` | Push app uninstalls attributed to this send (within click window) |

**Key Differences vs Query 03 (On-Platform):**
- Query 03 = ALL outcomes for D0 campaigns (rfm, no channel split, includes on-platform + any CRM)
- Query 04 = ONLY CRM-attributed outcomes (Braze sends only, split by email/push, 24h click window)
- The same order can appear in both — they are **not additive**
- Query 04 will be empty for a retailer until their first Braze send fires

**Why currently empty for most retailers:**
SFX lifecycle CRM campaigns are in Wave 1 rollout (R4 April '26). Only retailers who have completed IP warming and launched CRM sends will appear. Publix currently has data as they were an early pilot.

**Expected Output:** Rows for each retailer × campaign × message_type × date that has had CRM activity. Empty for retailers with no Braze sends yet.

**SQL:**
```sql
-- Query 04: CRM Campaign Performance (All lifecycle campaigns with CRM sends)
WITH lifecycle_campaigns AS (
    SELECT
        rc.id   AS retailer_campaign_id,
        rc.name AS retailer_campaign_name,
        rc.retailer_id,
        cp.value
    FROM rds.customers.retailer_campaigns rc
    JOIN rds.customers.campaign_properties cp
      ON cp.retailer_campaign_id = rc.id
    JOIN rds.customers.campaign_property_configs cpc
      ON cp.campaign_property_config_id = cpc.id
    WHERE cpc.key = 'campaign_type'
      AND cp.value IN (
        'sfx_activation',
        'sfx_stale_activation',
        'sfx_deep_churn'
      )
      AND rc.status IN ('active', 'paused')
)
SELECT c.*, lc.value
FROM instadata.etl.crm_campaign_performance_wl c
JOIN lifecycle_campaigns lc
  ON c.retailer_campaign_name = lc.retailer_campaign_name
 AND c.partner_id = lc.retailer_id;
```

---

### Query 05 — Spend Tracker

**Purpose:** Total promo spend (discount value paid out) per campaign across all lifecycle stages. Lets you monitor how much each retailer's campaigns are costing — the primary budget-burn view for this dashboard. Add a RETAILER_NAME filter in Mode to drill into a single retailer.

**Chart:** Table — RETAILER_NAME, CAMPAIGN_NAME, STATUS, SPEND (sortable; RETAILER_NAME filter recommended)

**Dashboard Section Heading:** *SFX Lifecycle Campaign Spend — total promo spend (offer discount value redeemed on completed deliveries) per campaign, all lifecycle stages.*

**Tables Used:**
| Table | Purpose |
|---|---|
| `rds.customers.retailer_campaigns` | Campaign name and status |
| `rds.customers.campaign_properties` | campaign_type property |
| `rds.customers.campaign_property_configs` | Property key definitions |
| `instadata.etl.fact_rfm_campaign_performance` | Offer redemption events — source of `offer_redeemed_amt_usd` |

**Spend Definition — `offer_redeemed_amt_usd`:**
`offer_redeemed_amt_usd` is the dollar value of the discount redeemed by the user on a completed, finalized delivery. This is the direct campaign cost — the amount the retailer pays out when a user successfully uses the offer. In the WL Incentives Measurement Framework (Kallie, Q4 2025), this corresponds to the **"Attributed Spend"** metric, dimensioned by funding source and applicable across CRM, direct link, and on-platform channels.

For SFX campaigns, spend is **retailer-funded** — the retailer bears the cost of each redeemed offer.

**Key Logic:**
- The `sfx_campaigns` CTE filters to all three campaign types (`sfx_activation`, `sfx_stale_activation`, `sfx_deep_churn`) and status `IN ('active', 'paused')` — covers all lifecycle stages D0 through D126
- Spend filter on `fact_rfm_campaign_performance`: `order_id IS NOT NULL AND delivery_state = 'delivered' AND delivery_finalized_ind = 'Y'` — only counts discount value on orders that actually completed and were finalized (not cancelled/pending)
- Uses `SUM(offer_redeemed_amt_usd)` with the delivery filter inside a `CASE WHEN` to safely handle rows that don't meet the spend criteria
- `is_hidden` is deliberately **not** filtered — ensures network-wide and multi-retailer offers are included
- `NULL` in the SPEND column = campaign exists but has had zero qualifying redemptions (e.g. newly launched CRM campaign with no sends fired yet, or a paused campaign with no historical activity)
- `retailer_name` is extracted from campaign name via `REGEXP_REPLACE` (same logic as Q00–Q04)

**Not just D0:** Unlike Query 03 (D0 on-platform only), this query covers all lifecycle stages. The total SPEND column aggregates all redemptions per campaign regardless of day bucket.

**Glean context:** The existing [multi retailer campaign spend v2](https://app.mode.com/instacart/spaces/retailer-marketing-analytics) Mode report also uses `fact_rfm_campaign_performance` for spend tracking across retailer campaigns, confirming this as the canonical spend source. The [WL Incentives Measurement Framework](https://docs.google.com/presentation/d/1CajhBbtjPqYBN1g7zcnb9QumKFVLC95uDIKlFvjUES8) lists "Attributed Spend" (funding source dimension) as a core business metric alongside GMV and orders.

**Expected Output:** ~62 rows (one per campaign). SPEND will be NULL for recently-launched CRM campaigns with no send history yet.

**SQL:**
```sql
-- Query 05: Spend Tracker (all SFX lifecycle campaigns, all stages)
WITH sfx_campaigns AS (
    SELECT
        rc.id AS campaign_id,
        TRIM(
            REGEXP_REPLACE(
                rc.name,
                '\\s*(Signup|Stale Activation|Deep Churn|Activation Day).*',
                '', 1, 1, 'i'
            )
        )     AS retailer_name,
        rc.name   AS campaign_name,
        rc.status
    FROM rds.customers.retailer_campaigns rc
    JOIN rds.customers.campaign_properties cp
        ON cp.retailer_campaign_id = rc.id
    JOIN rds.customers.campaign_property_configs cpc
        ON cp.campaign_property_config_id = cpc.id
       AND cpc.key = 'campaign_type'
    WHERE cp.value IN ('sfx_activation', 'sfx_stale_activation', 'sfx_deep_churn')
      AND rc.status IN ('active', 'paused')
)
SELECT
    c.retailer_name,
    c.campaign_name,
    c.status,
    ROUND(
        SUM(
            CASE
                WHEN frfm.order_id IS NOT NULL
                 AND frfm.delivery_state = 'delivered'
                 AND frfm.delivery_finalized_ind = 'Y'
                THEN frfm.offer_redeemed_amt_usd
            END
        ), 2
    ) AS spend
FROM sfx_campaigns c
LEFT JOIN instadata.etl.fact_rfm_campaign_performance frfm
    ON frfm.campaign_id = c.campaign_id
GROUP BY 1, 2, 3
ORDER BY c.retailer_name;
```

---

<!-- QUERY 06 TO BE ADDED -->
