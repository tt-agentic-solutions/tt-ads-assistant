# App Promotion (installs, in-app events, tROAS, retargeting, App Traffic)

Read pre-checks: advertiser_info_get for the currency; app_list_get for app_id, platform, skan_allowed, advanced_dedicated_campaign_allowed; app_optimization_event_get (objective APP_PROMOTION, app_promotion_type, optimization_goal) for the available event names; tool_targeting_search for location_ids; identity_get for identities; for retargeting, dmp_custom_audience_list_get for audiences.

Route: for a first launch the default route is Smart+ (ads-products/smart-plus.md, "Smart+ App"); the standard route below is the "also possible" for manual control and the only route for the iOS Advanced Dedicated campaign. Values (budget multiples by OS and bid strategy, creative counts, CBO requirement for value optimization) come from strategies/app-promotion.md and strategies/first-30-days.md; this file owns the field names.

## campaign_create

| Parameter | Value |
|---|---|
| objective_type | APP_PROMOTION |
| app_promotion_type | APP_INSTALL (acquisition); APP_RETARGETING (retargeting) |
| campaign_type | For iOS 14.5+ acquisition use IOS14_CAMPAIGN and pass app_id (at most 2 active adgroups per campaign); otherwise REGULAR_CAMPAIGN |
| budget_mode | BUDGET_MODE_INFINITE |
| operation_status | DISABLE |
| request_id | A new 64-bit integer as a string |

## adgroup_create, shared

promotion_type APP_ANDROID or APP_IOS; app_id; operating_systems with only one entry; billing_event OCPM; bid_type BID_TYPE_NO_BID + pacing PACING_MODE_SMOOTH (Maximum Delivery), or BID_TYPE_CUSTOM + conversion_bid_price when the strategy row says Cost Cap (the bid reference is in that row); budget_mode BUDGET_MODE_DYNAMIC_DAILY_BUDGET, platform minimum 20 USD, the amount from the strategy row (inside the launch window the strategies/first-30-days.md C&S app rows; otherwise the strategies/app-promotion.md install, event Cost Cap or value rows; no baseline: the user's number as a starter value); schedule SCHEDULE_FROM_NOW + current UTC; location_ids; placement_type PLACEMENT_TYPE_NORMAL + ["PLACEMENT_TIKTOK"] (native apps may use PLACEMENT_TYPE_AUTOMATIC on Smart+); operation_status DISABLE; request_id. iOS 14.5+: ios14_targeting IOS14_PLUS, min_ios_version "14.5". iOS Advanced Dedicated (≥3 daily conversions, SKAN delays, MMP/SAN configured, eligibility): campaign_type IOS14_CAMPAIGN + app_id + is_advanced_dedicated_campaign=true + disable_skan_campaign=false; ad group promotion_type APP_IOS, operating_systems ["IOS"], ios14_targeting IOS14_PLUS.

## The four paths change only these items

| Path | optimization_goal | Other |
|---|---|---|
| MAI (Mobile App Install) | INSTALL | Do not pass secondary_optimization_event (no longer supported on the TikTok placement) |
| AEO (App Event Optimization) | IN_APP_EVENT | optimization_event from app_optimization_event_get; deep_bid_type AEO |
| tROAS / HV | VALUE | optimization_event is a purchase-type event (ACTIVE_PAY); deep_bid_type VO_MIN_ROAS + roas_bid (no higher than comparable BAU ROAS over the same window; a 60% D0 ROAS is written as 0.6), or VO_HIGHEST_VALUE; vbo_window defaults to SEVEN_DAYS, ZERO_DAY for eligible D0 optimization; omit both price fields; a new value-optimized campaign under App Install requires CBO (campaign budget_optimize_on=true, budget_mode BUDGET_MODE_DYNAMIC_DAILY_BUDGET, budget at campaign level) since September 2026; IAA (ad revenue) uses optimization_event AD_REVENUE_VALUE only where the account qualifies; some scenarios are allowlist-only (whitelisted feature) |
| App Retargeting | IN_APP_EVENT or INSTALL | Campaign uses APP_RETARGETING; audience_type NEW_CUSTOM_AUDIENCE; audience_ids; events from app_optimization_event_retargeting_get; on iOS use ios14_targeting ALL + min_ios_version 14.5 |

App Traffic (driving traffic to the store page only): campaign objective_type TRAFFIC, adgroup promotion_type APP_ANDROID / APP_IOS + app_id, optimization_goal CLICK, billing_event CPC, bid_type BID_TYPE_NO_BID + pacing SMOOTH. Only when the user wants to control the bid use BID_TYPE_CUSTOM + bid_price, getting the value from tool_bid_recommend first; if unavailable, ask the user and never make one up.

## ad_create

creative_list with one creative per video: ad_format SINGLE_VIDEO, video_id, identity, ad_text, call_to_action; App promotion does not use landing_page_url, the system supplies the app's download link. Read the schema first, then fill in.

## Read-back and enabling

adgroup_get to verify app_id, event, bid and status; adgroup_review_info_get for review; after confirmation, adgroup_status_update ENABLE. Reports: report_integrated_get, broken down by platform.

## Known pitfalls

- iOS 14.5+ without the dedicated campaign gets no SKAN data; the dedicated campaign cannot use APP_RETARGETING.
- optimization_goal INSTALL with secondary_optimization_event only works on the Pangle or Global App Bundle placements.
- After a batch copy with campaign_copy_task_create, always run campaign_copy_task_check; no more than 20 objects per run.
