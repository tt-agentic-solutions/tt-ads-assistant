# Examples for the campaign creation skill

Source: TikTok Ads Manager campaign creation playbook, 2026-12-02 edition. The body below is verbatim from that source; do not edit numbers or conditions here. When a newer edition arrives, replace the whole file.

Applies to: Illustrations of how a rule becomes a partial JSON override. The amounts are examples, never values to copy.

Read at: Stage 7 only, when unsure how a rule maps onto a request.

Precedence: trunk flow and judgment (SKILL.md, routing.md, build.md, guardrails.md) first; then the numbers and field settings in this file; then strategies/newbie-fallback.md. A number that appears in a persona card or ads-products file and also here: this file wins.

---

These **partial JSON overrides** merge into the request for the tool named above each example. The amounts illustrate the formulas. Replace them with the advertiser’s own figures. The main skill supplies IDs, required fields, account eligibility checks, authorization checks, and creative assets. When multiple campaigns are needed, approve each amount before calling its creation tool.

**Example 1 · New traffic advertiser measuring actual visits to a verified product landing page.** Merge into `adgroup_create`. This example demonstrates the LPV goal and billing; the parent workflow supplies authorized bidding settings.

```json
{
  "promotion_type": "WEBSITE",
  "optimization_goal": "TRAFFIC_LANDING_PAGE_VIEW",
  "billing_event": "OCPM"
}
```

**Example 2 · Established non-gaming Android app, optimizing installs with Cost Cap and an ad group budget.** The baseline CPI over the last 7 days is 4. The advertiser approves a target CPI of 4 and has 10 creatives. The matching strategy gives a starting average daily budget of 50 × 4 = 200. The parent campaign already uses `APP_PROMOTION`, `APP_INSTALL`, and `budget_optimize_on=false`. The advertiser accepts that a dynamic daily budget of 200 can spend up to 250 on an individual day. Merge the following into `smart_plus_adgroup_create` and supply the creatives through `smart_plus_ad_create`.

```json
{
  "promotion_type": "APP_ANDROID",
  "optimization_goal": "INSTALL",
  "billing_event": "OCPM",
  "bid_type": "BID_TYPE_CUSTOM",
  "conversion_bid_price": 4,
  "budget_mode": "BUDGET_MODE_DYNAMIC_DAILY_BUDGET",
  "budget": 200
}
```

**Example 3 · LIVE GMV Max.** The advertiser wants 5,000 in GMV from the day’s stream, targets an overall ROI of 5, and accepts the 1.2 budget multiplier from the matching LIVE strategy. The recommended daily budget is 1,200. A client-facing explanation could be “At your target return, the stream needs room to spend 1,000. The extra 200 gives the campaign room to keep bringing in orders during the strongest parts of the stream.” Merge into `campaign_gmv_max_create`. Use the LIVE identity and actual campaign start and end times from the main template.

```json
{
  "shopping_ads_type": "LIVE",
  "optimization_goal": "VALUE",
  "deep_bid_type": "VO_MIN_ROAS",
  "roas_bid": 5,
  "budget": 1200
}
```
