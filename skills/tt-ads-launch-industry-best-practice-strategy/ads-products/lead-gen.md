# Lead Generation (forms, messaging, click-to-call)

Read pre-checks: advertiser_info_get for the currency; term_check for the lead generation terms; page_get (business_type LEAD_GEN, status PUBLISHED) for page_id; pixel_list_get for the FORM event; tool_targeting_search for location_ids; identity_get for identities.

## campaign_create

objective_type LEAD_GENERATION; budget_mode BUDGET_MODE_INFINITE; operation_status DISABLE; request_id.

## adgroup_create

| Path | Parameters |
|---|---|
| Instant Form | promotion_type LEAD_GENERATION; promotion_target_type INSTANT_PAGE; optimization_goal LEAD_GENERATION; billing_event OCPM; do not pass pixel_id; page_id goes on the ad level |
| Web Form (Website form) | promotion_type LEAD_GENERATION; promotion_target_type EXTERNAL_WEBSITE; optimization_goal CONVERT + pixel_id + optimization_event FORM; billing_event OCPM. Without a FORM event the only option is optimization_goal CLICK (no pixel), in which case Instant Form is the better choice |
| TikTok Direct Messages (1P) | promotion_type LEAD_GEN_CLICK_TO_TT_DIRECT_MESSAGE; optimization_goal defaults to CLICK; uses the TikTok identity already linked to the account. Open only to advertisers registered in APAC and LATAM; other regions are allowlist-only (whitelisted feature) |
| Third-party messaging (3P: WhatsApp, Messenger, Zalo, LINE) | promotion_type LEAD_GEN_CLICK_TO_SOCIAL_MEDIA_APP_MESSAGE; optimization_goal CONVERSATION (optimizes for conversations started) or CLICK; messaging_app_type determines the account parameters: WHATSAPP passes phone_region_code + phone_region_calling_code + phone_number (get the region code from tool_phone_region_code_get; the number must match the one linked in MMT); MESSENGER passes messaging_app_account_id = Facebook Page ID; LINE passes the LINE Business ID; ZALO passes the Official Account ID or phone number. With CONVERSATION, LINE and IM_URL cannot be selected, and message_event_set_id may be required (look up matched_event_set with ctm_message_event_set_get). Open only to advertisers registered in APAC |
| Click-to-call | promotion_type LEAD_GEN_CLICK_TO_CALL; optimization_goal CLICK |

Shared: bid_type BID_TYPE_NO_BID + pacing PACING_MODE_SMOOTH (Maximum Delivery; standard ad groups require pacing SMOOTH), or BID_TYPE_CUSTOM + conversion_bid_price when the strategy row says Cost Cap (the bid reference is in that row, below the daily budget); budget_mode BUDGET_MODE_DYNAMIC_DAILY_BUDGET, platform minimum 20 USD, the amount from the strategy row (the strategies/lead-gen.md Cost Cap rows; inside the launch window the strategies/first-30-days.md C&S Lead rows, including the messaging variant; no history: the user's number as a starter value); schedule SCHEDULE_FROM_NOW + current UTC; location_ids; placement_type PLACEMENT_TYPE_NORMAL + ["PLACEMENT_TIKTOK"]; operation_status DISABLE; request_id. Creatives per the strategy row: the smart-plus-shared.md count as Best Practice; a Lead & Service advertiser inside the first 30 days of activation may use the launch row's lower minimum; outside the window the Smart+ count is a starter value, not Best Practice; Cost Cap rows carry their own count.

Route: for a first launch the default route is Smart+ (ads-products/smart-plus.md, "Smart+ Lead": page_list[].page_id plus the required CTA portfolio, placements automatic for eligible forms); the standard route above is the "also possible" for manual control. Values come from strategies/lead-gen.md, strategies/smart-plus-shared.md and strategies/first-30-days.md; this file owns the field names.

## Multi-store (Multiple Location, about 1% in the PRD)

The MCP has no separate multi-store tool. Approach: under one campaign, create one ad group per store, with location_ids set to the cities found via tool_targeting_search or zipcode_ids (ZIP codes are supported in the US); form or click-to-call per the paths above; put the store name in the name. Whether store assets (the store list in Business Center) can be referenced directly is unverified; if nothing is found, group manually as above.

## Auto Ads (automotive inventory ads, allowlist-only, whitelisted feature)

campaign_create objective_type LEAD_GENERATION or WEB_CONVERSIONS, catalog_enabled=true (the schema states this is only for Automotive Ads); requires a vehicle catalog (check with catalog_get whether there is an automotive catalog). For the vehicle parameters on the adgroup and ad levels, read the schema first; if creation is rejected (permission-type), stop, tell the user it has to be enabled first, and go with forms or click-to-call this time.

## When there is no Instant Form

The MCP has no tool for creating forms. Draft the form for the user: title, 3 to 5 questions (name, phone, one qualifying question), privacy policy link, thank-you message. Have the user build and publish it in the Instant Form editor in Ads Manager, then confirm with page_get that you have the page_id. The campaign and adgroup can be created first; the ad waits for the form.

## ad_create

Instant Form: creative_list carries page_id, video, identity, ad_text, call_to_action. Web Form: landing_page_url is the form page. Read the schema first, then fill in.

## Lead export

Leads are personal data (names, phone numbers, emails). Default output is counts, field names and where the file went; show lead rows only when the user asks for them, and never pass them into another tool.

**Which tools**: TikTok stores leads in three regional storages, `us` (ads targeting the United States), `eu` (EEA, Switzerland, United Kingdom) and `other` (every other country), and a download task reads only one of them. The session may have two connectors with the same tool names: the TikTok Ads MCP and the TikTok Ads leads MCP (tt-ads-lead-multi-regions-mcp). For page_lead_task_create and page_lead_task_download, use the version whose schema has a `lead_region` parameter; without it, the task only returns `other` leads, so if only that version is in the session and the ads target the US or Europe, say in one sentence that those leads can't be exported here and need the leads connector. For every tool both connectors have (page_get, lead_get, adgroup_get, ad_get, tool_region_get), use the TikTok Ads MCP's.

**Flow**, one form or one ad at a time:
1. Find the form: page_get (business_type LEAD_GEN) for the page_id, or the ad_id from ad_get. If the account's leads were migrated to a Business Center, page_library_get gives the library_id, which replaces advertiser_id in every call below.
2. Decide the region before creating anything. Never guess it: read the ad group's location_ids with adgroup_get, translate them with tool_region_get, map to us / eu / other, and confirm with the user in one sentence ("your ads target Germany and France, so I'll pull the EU storage"). If the ad groups target several storages, say so and run one task per region.
3. page_lead_task_create with lead_region and page_id or ad_id; keep calling it with the returned task_id and the same lead_region until status SUCCEED.
4. page_lead_task_download with the same task_id and lead_region. The result is CSV text up to 10 MB, a ZIP above that. The file expires 10 minutes after the task succeeded; "file not exist" means create a new task.
5. Zero leads in one region is not "no leads": ask whether the ads also target another region before concluding. With several regions, merge the results and name any region that didn't complete.

**Permissions**: only ad account Admins can create tasks or download (Business Center Admins when leads were migrated). A permission error is reported as that, with the role needed; don't retry.

**Related reads**: page_field_get shows what an Instant Form asks (fields and custom questions) without touching leads, for CRM mapping or a pre-export check; lead_field_get shows the field names in collected leads; lead_get reads one lead (for a quality spot-check, with the user's OK). page_library_transfer migrates an account's leads into a Business Center for good: a write that needs the user's explicit confirmation, never a step on the way to an export.

Connecting a CRM: crm_list_get to see whether one exists, crm_create to create the event set; only after that talk about optimizing for lead quality.

## Known pitfalls

- If the lead generation terms have not been accepted, create fails outright; term_confirm requires the user's explicit consent.
- More than 5 form fields and lead volume drops noticeably.
- Smart+ Lead (smart_plus_campaign_create objective LEAD_GENERATION) is the default first-launch route; when it is created, the review panel step in build.md Stage 7 applies (review_smart_plus_campaign, if available), and the creation calls fail without a valid payment method (build.md Stage 7).
