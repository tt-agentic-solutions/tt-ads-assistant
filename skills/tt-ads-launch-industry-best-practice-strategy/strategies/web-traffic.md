# Traffic to a website

Source: TikTok Ads Manager campaign creation playbook, 2026-12-02 edition. The body below is verbatim from that source; do not edit numbers or conditions here. When a newer edition arrives, replace the whole file.

Applies to: Any card where the recommendation is Web Traffic (Clicks, LPV or Engaged Session).

Read at: Stage 4 (which Traffic goal) and Stage 7 (fields).

Precedence: trunk flow and judgment (SKILL.md, routing.md, build.md, guardrails.md) first; then the numbers and field settings in this file; then strategies/newbie-fallback.md. A number that appears in a persona card or ads-products file and also here: this file wins.

---

Use `campaign_create.objective_type="TRAFFIC"` and `adgroup_create.promotion_type="WEBSITE"`. Ad-level `creatives[].landing_page_url` uses the advertiser’s actual destination.

| Trigger | Action | Recommendation rationale |
|---|---|---|
| First campaign, small budget or unreliable event data. The advertiser needs to test selling points or has a short buying cycle | Use `optimization_goal="CLICK"` and `billing_event="CPC"`. If the page is reliable and the KPI is successful arrivals, the next row can be used from launch. Advertisers who meet the [newbie definition](brand-and-web-traffic-newbie.md) use the strategy table’s matching Web Traffic goal row for budget, creative and duration guidance; other advertisers do not inherit those values. | Click optimization has a low starting threshold and can quickly reveal which messages generate interest in visiting the site. |
| A DTC retailer, third-party retailer or local service with a reliable destination and a KPI of successful page loads | Use `optimization_goal="TRAFFIC_LANDING_PAGE_VIEW"` and `billing_event="OCPM"`. Leave Global App Bundle unselected. To compare clicks with landing page views (LPV), use separate groups with comparable assets, targeting and schedules. With CBO, use separate campaigns. | LPV counts a visit once the page loads, filtering out clicks that never arrive. For high-ticket products, education and B2B, LPV can serve as an interim goal when there is too little traffic or on-page engagement to support deeper optimization.  |
| A retailer has selected website Traffic and needs a destination | Set `ad_create.creatives[].landing_page_url` to the relevant product, category or offer page. | Match the ad message to the destination and reduce additional product-search steps. |
| A professional-services advertiser has selected website Traffic | Use the actual download or appointment page as `creatives[].landing_page_url`. | Give visitors a relevant next step to learn more or book an appointment. |
| A local business has selected website Traffic | Use the actual location, quote or directions page as `creatives[].landing_page_url`. | Help visitors find the local information relevant to their needs. |
