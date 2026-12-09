# Web Traffic (the ramp-up path when there are no events; the Traffic row on Card 7; the newbie fallback)

Purpose: three entries. (1) The Pixel has no shopping or registration events, or the store is not yet authorized, and the advertiser chooses to ramp up with Traffic while events go in (said as a choice, never a silent switch); once a purchase fires within 7 days, go back to the conversion path and leave the running Traffic alone. (2) Card 7's "bring people to a page" goal. (3) The new-account fallback in strategies/newbie-fallback.md. Values come from strategies/web-traffic.md and, for a verified account-level newbie, strategies/brand-and-web-traffic-newbie.md (the Web Traffic newbie rows: regional daily budget band, creative count including images, duration, Maximum Delivery).

campaign_create: objective_type=TRAFFIC, budget_mode=BUDGET_MODE_INFINITE, operation_status=DISABLE, request_id.

adgroup_create:

| Parameter | Value |
|---|---|
| promotion_type | WEBSITE |
| optimization_goal / billing_event | Strategy (strategies/web-traffic.md): a first campaign, a small budget or unreliable event data, testing selling points or a short buying cycle → Clicks: CLICK + CPC. A reliable destination and a KPI of successful page loads (DTC retailer, third-party retailer, local service) → Landing Page View: TRAFFIC_LANDING_PAGE_VIEW + OCPM, Global App Bundle unselected. To compare the two, separate ad groups with comparable assets, targeting and schedule. The playbook's Engaged Session row is deliberately not offered: the MCP's optimization_goal enum has no Engaged Session value, so it can't be built here until the schema adds it. bid_type BID_TYPE_NO_BID (Maximum Delivery) with either; only when the user wants to control cost per click use BID_TYPE_CUSTOM + bid_price, getting the value from tool_bid_recommend first; if unavailable, ask the user and never make one up |
| bid_type / pacing | BID_TYPE_NO_BID + PACING_MODE_SMOOTH |
| budget_mode / budget | BUDGET_MODE_DYNAMIC_DAILY_BUDGET; platform minimum USD 20; the amount from the strategy row: a verified account-level newbie uses the regional band in the Web Traffic row of strategies/brand-and-web-traffic-newbie.md (registered country via strategies/country-region.md), anyone else their own number with routing.md's starter value as the reference |
| schedule | SCHEDULE_FROM_NOW + current UTC, or SCHEDULE_START_END with real dates; a newbie runs the duration in that row |
| landing_page_url (ad level) | The advertiser's actual destination: the relevant product, category or offer page for a retailer; the download or appointment page for professional services; the location, quote or directions page for a local business |
| location_ids | tool_targeting_search |
| placements | PLACEMENT_TYPE_NORMAL + ["PLACEMENT_TIKTOK"] |
| operation_status | DISABLE |

No pixel_id needed. ad_create is the same as web-conversions.md; the newbie row's image creatives go in as single-image ads only where the destination and placement support them, otherwise say what the Best Practice (and, while valid, the incentive) would still need.

Do at the same time: if there is no Pixel, pixel_create and give installation instructions; if there is a Pixel, have the user add ViewContent, AddToCart and CompletePayment. Agreement: once pixel_list_get shows the purchase event firing within 7 days, create a new conversion adgroup.
