# Website sales

Source: TikTok Ads Manager campaign creation playbook, 2026-12-02 edition. The body below is verbatim from that source; do not edit numbers or conditions here. When a newer edition arrives, replace the whole file.

Applies to: Card 2 (and Card 3 when the goal is a website conversion), when purchase or conversion events are available.

Read at: Stage 4 (event choice, bidding, budget multiples) and Stage 7 (fields).

Precedence: trunk flow and judgment (SKILL.md, routing.md, build.md, guardrails.md) first; then the numbers and field settings in this file; then strategies/newbie-fallback.md. A number that appears in a persona card or ads-products file and also here: this file wins.

---

For OLE within 30 days of first spend, or C&S within 30 days of first activation, use the [corresponding business-line launch rules](first-30-days.md) first for budget, creative count and initial bid.

| Trigger | Action | Recommendation rationale |
|---|---|---|
| The advertiser wants purchases on its own website and can report actual purchases | For standard Sales, use `campaign_create.objective_type="WEB_CONVERSIONS"`, `virtual_objective_type="SALES"` and `sales_destination="WEBSITE"`. For Smart+, use `smart_plus_campaign_create.objective_type="WEB_CONVERSIONS"` and `sales_destination="WEBSITE"`. In the ad group, use `promotion_type="WEBSITE"`, `optimization_goal="CONVERT"`, `optimization_event="SHOPPING"`, `billing_event="OCPM"` and a valid `pixel_id`. If a purchase event is unavailable, explain that purchase-event reporting is missing. If purchases remain the objective, supply the reporting rather than silently switching to Traffic. Only after the advertiser explicitly chooses Traffic, configure the accepted clicks or landing-page-view objective; Traffic does not require a purchase or another conversion event. | Optimizing for purchases aligns learning with orders.  |
| Smart+ website purchases with reliable purchase CPA and a priority on stable cost | Set `bid_type="BID_TYPE_CUSTOM"` in the website purchase ad group above. Use ≥ the 7-day purchase CPA as the reference for `conversion_bid_price`. At the effective budget level, use `BUDGET_MODE_DYNAMIC_DAILY_BUDGET` and a daily budget reference of **≥30 × 7-day purchase CPA**. The price must be below budget. For lead forms, use the minimum and preferred levels in the Lead section above. | A bid that reflects recent market cost helps prevent low delivery caused by repeatedly losing auctions.  |
| The advertiser values order revenue, reports purchase amounts and qualifies for website value optimization | On the Smart+ parent campaign, use `WEB_CONVERSIONS` and `sales_destination="WEBSITE"`. In the ad group, use `promotion_type="WEBSITE"`, `optimization_goal="VALUE"`, `optimization_event="SHOPPING"`, the actual `pixel_id`, `billing_event="OCPM"` and `bid_type="BID_TYPE_NO_BID"`. For Highest Value, use `deep_bid_type="VO_HIGHEST_VALUE"` and omit the return target. For a ROAS floor, use `deep_bid_type="VO_MIN_ROAS"` with a numeric `roas_bid` and set `BUDGET_MODE_DYNAMIC_DAILY_BUDGET` at the effective budget level. Website campaigns support CBO or ABO. Omit both price fields for either strategy. Use the MCP-supported `PLACEMENT_TYPE_NORMAL` and `placements=["PLACEMENT_TIKTOK"]`. Use the first-30-days table’s ROAS baseline only when its business-line and stage conditions apply; do not extend those values to other scenarios. | When order sizes vary, purchase value lets the system distinguish higher-value orders. A return target grounded in comparable historical ROAS reduces the risk of choking off delivery with a target that is too tight.  |
