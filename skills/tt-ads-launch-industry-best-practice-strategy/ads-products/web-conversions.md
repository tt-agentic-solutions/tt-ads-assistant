# Website Conversions (DTC website)

All three paths share one set of read pre-checks: advertiser_info_get for the currency; pixel_list_get for pixel_id and events; tool_targeting_search (FUZZY_SEARCH on the market name) for location_ids; identity_get for identities; catalog_get for catalog_id (Catalog path).

Route: for a first launch the default route is Smart+ (ads-products/smart-plus.md, "Smart+ Web"); Path 1 below is the standard route, the "also possible" for manual control or when Smart+ creation is blocked. Values (event choice, bid strategy, budget multiples, creative count) come from strategies/web-conversions.md, strategies/smart-plus-shared.md and, inside 30 days of first spend or activation, strategies/first-30-days.md; this file owns the field names.

## Path 1 - Regular Website Conversions (no Catalog, or few SKUs)

campaign_create:

| Parameter | Value |
|---|---|
| objective_type | WEB_CONVERSIONS |
| budget_mode | BUDGET_MODE_INFINITE (budget sits on the adgroup) |
| operation_status | DISABLE |
| campaign_name | Product or "Whole site" + event + date |
| request_id | A new 64-bit integer as a string |

adgroup_create:

| Parameter | Value |
|---|---|
| promotion_type | WEBSITE |
| optimization_goal | CONVERT |
| pixel_id / optimization_event | The events installed on the website are called CompletePayment, AddToCart, ViewContent; the matching optimization event names when creating the ad are SHOPPING, ON_WEB_CART, ON_WEB_DETAIL. For purchase always pass SHOPPING (PURCHASE and COMPLETE_PAYMENT are rejected) |
| billing_event | OCPM |
| bid_type / pacing | BID_TYPE_NO_BID + PACING_MODE_SMOOTH (Maximum Delivery; NO_BID must go with SMOOTH). Cost Cap only when the strategy row says so: BID_TYPE_CUSTOM + conversion_bid_price per the strategies/web-conversions.md Cost Cap row, price below the daily budget |
| budget_mode / budget | BUDGET_MODE_DYNAMIC_DAILY_BUDGET; platform minimum USD 20; the amount from the strategy row (inside the launch window the strategies/first-30-days.md OLE website purchases row, by bid strategy; established accounts the strategies/web-conversions.md Cost Cap row; no comparable history: the user's number as a starter value), in the account currency; the user decides |
| schedule_type / schedule_start_time | SCHEDULE_FROM_NOW + current UTC |
| location_ids | tool_targeting_search results |
| placement_type / placements | PLACEMENT_TYPE_NORMAL + ["PLACEMENT_TIKTOK"] (cannot be changed after creation) |
| age_groups / gender / interests | Leave empty for broad targeting; add 2 to 3 interests only for a genuinely niche category |
| operation_status | DISABLE |

ad_create: adgroup_id + creative_list, one creative per video (ad_format SINGLE_VIDEO, video_id from file_video_ad_search or file_video_ad_upload, identity_id / identity_type, landing_page_url, ad_text, call_to_action). Read the schema first, then fill in. With no creatives, skip the ad and tell the user it will be created once the creatives arrive.

## Path 2 - Catalog (many SKUs)

The parameters are in ads-products/catalog-shopping.md and are not repeated here. Summary: Smart+ with a catalog (campaign catalog_enabled=true + catalog_type ECOMMERCE, adgroup catalog_id + catalog_authorized_bc_id) has been checked against the schema; regular catalog Video Shopping Ads are allowlist-only (whitelisted feature).

### Legacy notes (kept for reference)

smart_plus_campaign_create: objective_type=WEB_CONVERSIONS, sales_destination=WEBSITE, request_id.
smart_plus_adgroup_create: campaign_id, promotion_type=WEBSITE, optimization_goal=CONVERT, pixel_id, optimization_event, bid_type=BID_TYPE_NO_BID, billing_event=OCPM, targeting_spec (market), schedule_type=SCHEDULE_FROM_NOW, schedule_start_time, budget_mode=BUDGET_MODE_DYNAMIC_DAILY_BUDGET, budget, request_id; the catalog binding parameters are unverified, read the schema first; if the schema has no parameter for binding a Catalog, or creation is rejected, fall back to Path 1 and build the non-Catalog version, and tell the user the Catalog version has to be added in Ads Manager.
smart_plus_ad_create: creative_list, each item with creative_info.ad_format.
Read-back: smart_plus_campaign_get, smart_plus_adgroup_get, smart_plus_ad_get (the regular adgroup_get and ad_get cannot read Smart+ objects). After a successful read-back, if review_smart_plus_campaign is available, render the review panel (build.md, Stage 7).

Before creating, tell the user one thing that is on by default: automated creative enhancements may alter the video (can be turned off). Smart+ website ad groups run on TikTok only (placement_type=PLACEMENT_TYPE_NORMAL + PLACEMENT_TIKTOK; the server rejects automatic placement for WEBSITE), so don't mention Pangle here.

Smart+ does not take automated rules (optimizer_rule returns 40002 for Smart+). Catalog Video Shopping Ads under the regular PRODUCT_SALES objective are allowlist-only (whitelisted feature) and are not the default path.

## Path 3 - VBO (switched onto Path 1 or 2)

Prerequisite: tool_vbo_status_check passes; screening condition from the strategy: more than 50 weekly conversions with value reporting and comparable returns (the count screens, it doesn't grant eligibility). optimization_goal=VALUE, optimization_event=SHOPPING, deep_bid_type=VO_HIGHEST_VALUE (no ROAS set) or VO_MIN_ROAS + roas_bid grounded in comparable historical ROAS, omitting both price fields; only inside the launch window (first 30 days of first spend) the strategies/first-30-days.md OLE row adds a ROAS ceiling and a budget multiple; outside it, budget is a starter value. Create a new adgroup; do not change the old one. Website campaigns support CBO or ABO. Some VBO scenarios are allowlist-only (whitelisted feature); if it errors, say so honestly.

## Travel Ads (travel industry, Card 3)

Two ways to build: Smart+ (smart_plus_campaign_create objective_type WEB_CONVERSIONS, sales_destination WEBSITE, catalog_enabled=true, catalog_type TRAVEL_ENTERTAINMENT; adgroup catalog_id + catalog_authorized_bc_id, catalog type HOTEL / FLIGHT / DESTINATION; targeting_spec must include location_ids or zipcode_ids), which has been checked against the schema; regular campaign_create with catalog_enabled=true is allowlist-only (whitelisted feature). With no travel catalog, go back to Path 1.

## Identity

When identity_get returns no identity: if there are published TikTok posts, ask for the post's video authorization code, run tt_video_authorize_apply then tt_video_info_get, and build a Spark Ad (tiktok_item_id + identity_type + identity_id); otherwise show the tiktok_identity_connect_ui card (advertiser_id + bc_id, build.md "UI tools") so they can connect a TikTok account, and when they come back confirm it with identity_get before creating the ad; if the card isn't available, have them link the account in Ads Manager. The campaign and adgroup do not wait for the identity.

## Read-back and enabling

adgroup_get to verify event, budget, bid and status; creative_ads_preview_create for a preview; adgroup_review_info_get for review; after confirmation, adgroup_status_update ENABLE. Reports: report_integrated_get.
