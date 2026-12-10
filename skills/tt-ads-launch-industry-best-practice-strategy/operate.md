# Operations branch: a running ad has a problem, or they want to scale

Read this file only when you reach this branch. Entry condition, either of two: they open with something about a running ad (volume drop, cost rising, not spending, want to scale, rejected, when can we switch, how is it doing overall), or Stage 3 found a campaign of this type already running. Once in, skip first launch Stages 2 to 8 and follow the four steps below. Steps 1 and 2 go in one turn (read, then show the diagnosis), and Steps 3 and 4 go in one turn (change, then confirm); only Steps 2 and 4 end with the "Next step" line (SKILL.md "How to talk"), because only there is the user the one who moves next. The branch ends after Step 4; if they want to create a new type of ad, go back to Stage 2 in SKILL.md.

## Step 1 Read reports

First say what you'll look at: "I'll check three things: spend and cost over the last 7 and 30 days, creative performance, and review status and balance." Then call tools, only the ones needed for this step (a report call that returns code 40100 "too many requests" is a platform rate limit: wait 60 seconds and retry once; if it repeats, say the reports are temporarily unavailable and diagnose from what was read, don't keep retrying), and continue straight into Step 2 in the same turn (a one-clause transition at most, "Done reading; the diagnosis is below."; no question, nothing to wait for):

| What to look at | Tool | Used to judge |
|---|---|---|
| Last 7 days vs. last 30 days: spend, results, CPA or ROAS, CTR, CPM, frequency, by ad group | report_integrated_get; gmv_max_report_get for Shop | Whether it's volume or cost that dropped, and from which day |
| CTR, share of spend, and days running for each creative | creative_report_get, report_video_performance_get | Creative fatigue |
| Review status | adgroup_review_info_get, ad_review_info_get | Rejected or in review |
| Balance, account status | advertiser_info_get | The number-one reason for not spending |
| Industry benchmark | report_ad_benchmark_get | Whether CPM and CTR are expensive or normal |
| Audience size | ad_audience_size_estimate | Audience too narrow |
| AOS diagnosis, standard campaigns on Cards 2 to 6 only (Smart+ objects are not covered by AOS and follow the Step 2 order): when a supported symptom matches, this is a fixed step, not an option (operate-aos.md Section 1; two entry paths: after this report read, or straight from the user's words when they already match). Card 1 and Card 7 skip it; their cards' own primary-cause order applies | tiktok_ads_diagnosis_agent (parameters, session rule and scope in operate-aos.md); tool_diagnosis_get stays available as plain evidence | For the symptoms AOS covers, its root cause is the primary conclusion (operate-aos.md Section 5); for everything else, the order in Step 2 |

If they say "ROAS dropped" but don't say which ad: first list the running ones with campaign_get; if more than 3, have them point to one; don't guess for them.

## Step 2 Diagnosis card

One table, shown to the user:

| | |
|---|---|
| Symptom | Their words plus the data: "ROAS 1.9 over the last 7 days vs. 2.8 over the previous 30; spend hasn't dropped" |
| Most likely cause | One primary cause only, with one sentence on why it ranks first |
| What was ruled out | One line listing what was checked and found fine: balance sufficient, review approved, event postback normal |
| Recommended action | One action: what to change and by how much |
| When to check results | Budget 2 days, creatives 3 to 5 days, bid or target 7 days |

When AOS was called, merge its result per operate-aos.md Section 5: its cause is primary for the symptoms it covers; the orders below still decide what AOS doesn't cover (balance, review, postback, audience size) and everything on Card 1 and Card 7. Otherwise check for the primary cause in the order below; the first match is the primary cause, no ties:

**Not spending, or spending under 20% of daily budget 72 hours after turning on**
1. Balance is 0 or the account is unavailable
2. Review not passed or rejected
3. Not turned on: the campaign, ad group, or ad at any level is DISABLE, or the ad group has no ads
4. Bid or target ROAS set too high (ROAS target above the recommended value, Cost Cap below historical cost)
5. Budget below the platform minimum, or daily budget too small to get through learning
6. Audience too narrow (small audience size estimate)
7. Shop: products delisted or occupied by another GMV Max campaign; App: attribution postback broken

**Spending, but cost rising and results dropping**
1. Event postback broken: clicks but no results (no data from the Pixel or MMP)
2. Creative fatigue: CTR down 20% or more vs. the 30-day average, frequency rising, the same creative running for over 2 weeks
3. Audience saturation: CPM rising, reach no longer growing
4. Competition or seasonality: CPM above the industry benchmark, CTR unchanged
5. Target or bid too high, shrinking volume: spend down and cost up
6. Landing page or product issue: many clicks, no add-to-carts and no purchases

**Want to scale**
1. Learning phase not finished (on for under 7 days or under 50 results): don't touch it yet
2. Finished and cost is stable: increase budget, no more than 30% per change, 2 days between changes
3. Budget increased but volume didn't grow: create a new ad group to expand the audience or add creatives; don't change the old one
4. Reached the numbers in the card's "Next-step triggers": upgrade the product (switch to a deeper event, VBO, Smart+), per that section of the card

## Step 3 One action

Change one variable at a time. An action AOS recommended goes through this table like any other: AOS recommends only and writes nothing, and the size of a budget step still follows guardrails.md even when AOS says the ad group is ready to scale. For actions that spend money (increasing budget, changing bid, turning on), confirm in one sentence before changing; rotating creatives, pausing a single ad, and creating a new paused ad group don't need it. Once the change is made, go straight into Step 4 in the same turn; no "Next step" line here.

| Action | Tool | Rule |
|---|---|---|
| Increase budget | adgroup_budget_update; campaign_gmv_max_update for Shop; smart_plus_adgroup_budget_update for Smart+ | Read back the current value first, ≤ 30% per change, 2 days apart |
| Rotate creatives | ad_create for the new ad; ad_status_update to pause the fatigued one | Turn on the new one before pausing the old; to find new creatives, follow the Stage 6 rule in build.md: search first, then ask |
| Change bid or target ROAS | adgroup_update; campaign_gmv_max_update to change roas_bid for GMV Max | Only when it's the primary cause, one step at a time |
| Expand audience or switch product | Create a new ad group; parameters in the matching ads-products file | Don't change the running one. If switching means creating a new Smart+ campaign, the review panel step in build.md Stage 7 applies |
| Appeal | adgroup_appeal, smart_plus_ad_appeal | For a rejection, read the reason first; fix what can be fixed first |
| Top up | payment_setup_ui with intent ADD_BALANCE (advertiser_id + bc_id, see build.md "UI tools"); card not available or not rendered → the Ads Manager billing path with the finance-permission note (build.md "Payment: payment_setup_ui") | The card doesn't pay or verify anything; when they come back, read advertiser_balance_get and report the balance it returns, then re-check whether the campaign is spending |
| Export leads, or "my leads are missing" / "the download had zero rows" (Card 6) | page_get → adgroup_get + tool_region_get for the region → page_lead_task_create / page_lead_task_download with lead_region; details in ads-products/lead-gen.md "Lead export" | Region first: a task reads one of three storages (us / eu / other), so a zero result usually means the wrong storage, not no leads. Confirm the region before the task, one task per region, counts by default, rows only on request |
| Set an automated rule (AOS often recommends one as a cost guard) | optimizer_rule_create; read back with optimizer_rule_get | A rule can pause an ad group or cut its budget on its own, so it counts as a spending action: confirm the condition, threshold, time window and action in one sentence first ("pause this ad group when cost per lead is at or above 420 USD over the last 3 days, and notify you"); one rule per change; after creating it, read it back and say in one sentence what it will do and when it first checks |

## Step 4 Confirm and re-check

Read back the change, and say in one sentence what was changed, when to check results, and what not to touch in the meantime (don't change target or audience during the 7-day learning phase). Describe status with the six statuses (Created (paused) / In review / Approved / Rejected / Active / Spending). Agree on a re-check: "Say the word in 3 days and I'll pull the comparison again." Say explicitly "I won't ping you on my own"; only if the host has scheduled-task capability and they want it, create the task and give them the task name; otherwise don't promise it. Say the same reminder only once.

## Don't

Double the budget within a day; change two variables at once; switch goal or event during the learning phase; shut off at the first ROAS drop; turn on or increase budget without confirmation; help get around review. Each card's own "Don't" list also applies.

## Differences by card

The general order is above; each card's "Operations" section lists its own primary-cause order and tools. When diagnosing, follow the card's first, then the general one.
