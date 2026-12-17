# Changelog

Detailed, maintainer-level record of every change to this Skill. The README tells the story from the advertiser's side; this file records what moved in which file and why. Newest first.

## v3.6 (2026-12-17): version check

- New `VERSION` file (plain `3.6`); the published copy lives at https://raw.githubusercontent.com/tt-agentic-solutions/tt-ads-assistant/main/skills/tt-ads-launch-industry-best-practice-strategy/VERSION.
- SKILL.md "Version: use the latest": once per conversation, in the first reply, if a web-fetch tool exists, read the published VERSION and compare; when newer, one closing line with https://github.com/tt-agentic-solutions/tt-ads-assistant/releases/latest and the update path (Claude Code: `claude plugin update tt-ads-assistant@tt-agentic-solutions` then `/reload-plugins`; elsewhere the new zip). With a shell tool and a plugin-cache path, offer to run the update and run it only on the user's yes. Never blocks, never repeats, silent on no fetch tool, fetch failure or equal versions.
- README: version line explains the check; new "Updates" section; Install lists both MCP server URLs (TikTok Ads MCP and TikTok Ads leads MCP) for clients that add servers by URL.
- build.md and README Install no longer name an AI client (moved here from the v3.5 note).

## v3.5 (2026-12-10): manual Shop Ads removed

Since July 2025, GMV Max is the only TikTok Shop ad type; Video, Product and LIVE Shopping Ads (VSA, PSA, LSA) can no longer be created, edited or copied. The Skill still carried them as a Card 1 route, so an advertiser asking for them would have been sent into create calls that no longer work. Scope of this change: closed-loop commerce (Card 1) only.

- Deleted `ads-products/shop-ads-manual.md` (campaign_create PRODUCT_SALES with campaign_product_source STORE and the three adgroup_create shapes). ads-products now has 9 files.
- `persona-cards/01-tt-shop.md`: header states the retirement; the "wants to control products and bids → Manual Shop Ads" row is now "asks for VSA / PSA / LSA by name → GMV Max Product (or LIVE) with selected products and an ROI target", with one sentence that the manual types were retired and no attempt at the old create calls; the two "manual Shop Ads" phrases in "Not recommended by default" and the operations "Don't" line are removed.
- SKILL.md ads-products list drops the file; operate-aos.md scope says "GMV Max is closed-loop commerce"; glossary gains a VSA / PSA / LSA row.
- Untouched on purpose: catalog Video Shopping Ads for websites (`ads-products/catalog-shopping.md` Path 2, `web-conversions.md`), which are open-loop catalog ads under Card 2, and every `shopping_ads_type PRODUCT / LIVE` in the GMV Max files, which are GMV Max's own parameters.

## v3.4 (2026-12-10): lead export by region

- `ads-products/lead-gen.md` "Lead export" is now a full procedure built on the TikTok Ads leads MCP (tt-ads-lead-multi-regions-mcp): find the form or ad, decide the storage region from adgroup_get location_ids translated with tool_region_get and confirm it with the user (never guess), page_lead_task_create with lead_region, poll with the same region, page_lead_task_download with the same region, ten-minute file expiry, zero rows in one region is not "no leads", one task per region when the ads target several, Admin-only permission. Tool choice when two connectors carry the same names: the version with a `lead_region` parameter for the two task tools (the TikTok Ads MCP's version returns only `other` leads), the TikTok Ads MCP's version for everything else. page_field_get (form definition), lead_field_get and lead_get placed as reads; page_library_transfer named as a permanent write needing explicit confirmation.
- operate.md Step 3 gains an "Export leads / leads missing / zero rows" row with region as the first check; SKILL.md triage adds "export my leads" and "where are my leads"; the frontmatter description adds "export or download leads".
- Card 6: operations order starts with page_field_get before lead_get, adds the missing-leads cause; first-launch step 6 points to the export procedure.
- guardrails.md: leads are personal data (counts and field names by default, rows only on request, never into another tool, region confirmed first); page_library_transfer treated like a spending action.
- glossary.md: "Lead region (us / eu / other)".

## v3.3 (2026-12-09): payment card, release cleanup

### payment_setup_ui and finance permission

- The card is called regardless of the operator's finance permission, with no role pre-check. A login that is not Finance Manager in the ad account's owner Business Center gets code 40002 with the sentence "You don't have finance permission. Please check your finance role.", and the host renders the card from that same result, so build.md treats it as the card's content, never as a failed or blocked call. The reply is the permission sentence (an Admin or Finance Manager of the Business Center has to set up payment or grant the role), one clause for clients that show no card (the same step is on the Ads Manager billing page and needs the same permission), then "say done and I'll continue". Only a result that is neither a card payload nor that message is the plain text fallback; the UI-tools shared rule names this one exception. Stage 8, operate.md's Top up row and guardrails point to that section instead of restating it.
- bc_id for the payment card must be the ad account's owner Business Center (bc_asset_get owner_bc_name matched against the bc_get list); a non-owner BC answers 40002 "do not belong to the BC"; when the owner BC isn't among the login's Business Centers, the Skill says so and goes to the permission reply without calling the card. The full card payload (code 0 with payment_url) comes only for a Finance Manager of the owner BC.

### Release cleanup for external use

- SKILL.md frontmatter: the description is now a folded YAML block (`>-`) of under 1024 characters, trigger phrases first; the previous one was 1850 characters, so the diagnosis triggers were cut off in the skill index, and it was not strict YAML (an unquoted ": " inside the value).
- The dated 2026 Q4 Traffic incentive file and every pointer to it (newbie-fallback.md, 00-how-to-use.md, build.md Stages 7 report and ad count, web-traffic.md, Card 7, README) are removed: third-party sourced program terms, expiring 2026-12-31.
- Internal notes removed from rule files: source lines name the diagnosis agent's integration notes, not a draft or a person; "confirmed by" attributions dropped; dated "verified on" asides moved out of build.md and operate-aos.md.
- README Install now points to the tt-ads-assistant plugin (namespaced command) with the standalone paths as alternatives.

## v3.2 (2026-12-07): AOS draft update, seven issue types

- Source: the AOS Skill section draft now names seven issue types: no_spending, low_spending, high_cpa, creative_fatigue, learning_phase_optimization, potential_ads, unclear_diagnosis. The learning-phase and scaling-readiness rows, which this file had as "omit; AOS recognizes it from the message", now carry LEARNING_PHASE_OPTIMIZATION and POTENTIAL_ADS; creative_fatigue gained a mapping condition (only when the primary cause points to the creatives or the user asks about creative fatigue outright, otherwise the cost or spend row).
- Live schema check on 2026-12-07: the tool's enum still lists five values. A real call with issue_type LEARNING_PHASE_OPTIMIZATION on a standard lead ad group returned status PARAMETER_INVALID "ctx.issue_type is invalid". So the two new values are written in operate-aos.md Section 1 and 3 as schema-gated: send a value only when the session's tool schema lists it, otherwise omit issue_type for those rows (the previous behaviour). Section 6 adds a second one-time retry (drop issue_type on that status); Section 7 records five-of-seven; the Precedence line states the gate. Nothing else in the Skill carried issue-type names, so no other file changed.
- Also from the draft: a custom time range is pending on the AOS side; a range in the user's words goes into the message text, not into ctx.issue_date (Section 3).

## v3.1 (2026-12-03): first activation defined, AOS diagnosis agent wired in

### First activation definition

- Confirmed definition, written once in strategies/00-how-to-use.md "Definitions": first activation exists only for App Promotion acquisition with event optimization (APP_INSTALL + IN_APP_EVENT). The activation event is identified with app_optimization_event_get (name need not say "activation"; the advertiser and their MMP decide what activation is); the first activation date is the first day report_integrated_get shows an attributed count above 0 for that event on the AEO ad groups, read per OS, with iOS 14.5+ SKAN campaigns kept apart from Android. No row in the report → "signal not visible / to verify", never "not activated". Volume thresholds stay out of the definition.
- Consequences applied: Card 4 (AEO path) and Card 5 (app bridge) now compute the C&S launch window; MAI, App Retargeting and App Traffic have no clock. Cards 3 and 6 are C&S without an activation event, so their stage-facts rows now say the C&S launch window is not applicable and first-30-days.md's Lead / Web launch rows are not read (general rows, "starter value" labels). A brand-new account at its first App launch has no activation yet, so Stage 4 uses app-promotion.md's general rows and the Operations branch re-checks the window later. first-30-days.md's header, glossary.md and routing.md Stage 3 point to the definition; the verbatim playbook tables are untouched.

### AOS diagnosis module (A2A diagnosis)

- New file `operate-aos.md`, the only place with AOS field names, enum values, scope and session rules; its seven sections mirror the agent's integration notes so an update maps onto one section. Hooks elsewhere are one line each: operate.md Step 1 row (fixed step on Cards 2 to 6, skipped on Cards 1 and 7), Step 2 merge sentence, Step 3 boundary sentence; SKILL.md stage table, triage examples and Files list; glossary row. No persona card, guardrails, strategies or ads-products file changed.
- Scope is decided by the object, not only by the card: standard objects (campaign_get, campaign_automation_type MANUAL) are in scope, gmv_max_campaign_get objects are not. Smart+ was first written as in scope by the tool's description; after the 2026-12-04 run (AOS answered for a Smart+ campaign with creative-level states the Smart+ get tools cannot show) it was marked pending, and on 2026-12-04 the AOS owner confirmed that AOS does not cover Smart+, so Smart+ objects are excluded for good; the conflict rule in Section 5 lost its Smart+ example and now says what to write when the get tools have no field for the state AOS names.
- Precedence change made on purpose: tiktok_ads_diagnosis_agent was "one piece of evidence, not the conclusion" in operate.md; it is now the primary conclusion for the symptoms it covers, per the draft. The Diagnosis card's Symptom field now takes the identified condition with its numbers, the user's words only as a quoted clause.
- Draft vs. live schema (file follows the schema; align the draft): no user_id parameter; ctx.adgroup_id, not ctx.ad_id; issue_type is uppercase with five values including CREATIVE_FATIGUE (the draft omitted creative fatigue and listed four lowercase values); messages carry content only, no role; issue_date absent means the latest available diagnostic day, not a 7-day window; session_id is optional in the schema, treated as required here.
- Left out of the Skill: the draft's user_id TODO (resolved by the schema).
- First real-account run (2026-12-04, Smart+ App campaign, NO_SPENDING, three turns, zero writes): AOS fired as the fixed step, merged into the card, and kept context on the follow-up. Two fixes from it: the message must carry the ID with its type label ("campaign id: {id}"), since the draft's "Diagnose the {id} for the {issue type}" sentence returns AUTH_FAILED "Please specify ID type" (Sections 1, 3, 6); and Section 5 gains a rule for AOS object states that conflict with the MCP read-back (show both, Ads Manager decides, no action on the conflicting item). Three smaller ones from the same run: Path B locates the object first when the user hasn't named one and the account runs more than 3 (account-wide questions still go straight to AOS); Section 6 says not to forward AOS's own closing question; operate.md Step 1 gains the 40100 rate-limit rule (wait 60 seconds, retry once, then diagnose from what was read).
- Second real-account run (2026-12-04, standard Lead Generation campaign, HIGH_CPA, three turns, zero writes) after the owner confirmed AOS does not cover Smart+: the corrected message format passed first time, the object test (campaign_automation_type MANUAL) and the merge rules held, and the follow-up kept its session. Applied from it (owner's decisions 2026-12-04): an "automated rule" row in operate.md Step 3 (optimizer_rule_create, confirm condition / threshold / window / action first, read back with optimizer_rule_get) and the same action added to guardrails red line 2; Section 6 now strips AOS's process sentences ("Now let me produce the final output", "The backend is temporarily unavailable …"); benchmark figures AOS writes itself are relayed as AOS gives them, labelled as TikTok's reference (Sections 5 and 6), the Skill adds none of its own.

## v3 (2026-12-02): Best Practice playbook wired in, routing audited, structure consolidated

### Sources merged in v3

| Source | Version | What was taken | Precedence |
|---|---|---|---|
| tt-ads-launch-diagnose (English, after dogfooding) | v2, 2026-11-23 | The whole trunk: stages, how to talk, routing, build, operate, guardrails, cards, parameter files | Flow and judgment: highest |
| TikTok Ads Manager campaign creation playbook | 2026-12-02 edition | Split verbatim into `strategies/` by section: numbers, formulas, field overrides, quantity limits, region mapping | Numbers and field settings: beats any number left in a card or parameter file |
| AOS Diagnosis: tiktok_ads_diagnosis_agent (Skill section draft) | read 2026-12-03 | `operate-aos.md`: when to call, exclusions, parameters, session rule, merge into the Diagnosis card, wording, scope; section numbers mirror the draft | Inside the Operations branch: primary conclusion for the symptoms it covers; the operate.md flow, guardrails and the live tool schema still win |
| brand-newbie-ads-planner (github.com/xuchuanpeng-lang/tiktok-ads-skills) | v1.0.2, commit dd8c3f2 | Only the new-customer fallback rule (merge decision of 2026-11-24: Traffic is the fallback for every new customer; the main flow follows what the customer says) and the dated 2026 Q4 Traffic incentive, in `strategies/newbie-fallback.md` | Lowest: fills silence only |

### Changes in v3 relative to v2

- Strategy library: `strategies/` holds the playbook verbatim, one file per product plus `00-how-to-use.md` (wiring and precedence), `01-where-to-write-settings.md` (which field, how to calculate, draft status, limits), `country-region.md`, `newbie-fallback.md` and the dated `program-2026q4-traffic-incentive.md`. Stage 4 reads the one matching file to fill the settings table; Stage 7 reads it again for field overrides before the parameter file.
- Settings table gains a Source column: Best Practice (playbook 2026-12-02) / platform limit / your call / starter value. Budgets are said as a number with the rule in plain words, never as a formula; non-USD accounts get the USD reference and the user's own figure, no invented exchange rate.
- Smart+ is the default creation route for a first launch on Cards 2, 3, 4 and 6 (standard route is the "also possible"); ad group budget (ABO) by default, CBO only to pool or when value optimization under App Install requires it.
- Stage facts verified at Stage 3, each with its own definition and never substituted: account-level newbie (no campaign ever + lifetime cost 0), business-line launch window (OLE 30 days from first spend; C&S 30 days from first activation), Shop first-advertiser (shop_id never advertised). "Pending" counts as none of them.
- Traffic: Clicks for a first campaign, small budget or unreliable data; Landing Page Views when the page is reliable and arrivals are the KPI. The "no purchase event" bridge is said as a choice (set up events first, or run Traffic now), never a silent switch.
- Creatives: the strategy row's count is the default (Reach ≥6, Video Views ≥4, Traffic ≥6 including 2 images, Smart+ ≥6, Lead & Service 3, Shop 5 per product, NBA / High Value 10); the user's own number wins; the only hard limits are the platform's per-call limits and the 20-object batch rule.
- VBO screening moves to more than 50 weekly conversions with value (plus eligibility); Cost Cap rows added to Cards 2, 3, 4 and 6 with the playbook's multiples.
- GMV Max budget from AOV and recommended ROI (20 to 30 × AOV ÷ ROI), LIVE budget from the daily GMV target, Promotion Days, SEA beauty and fashion stages.
- Card 7 gains a Traffic row; brand newbies get the regional daily budget band by registered country.
- New-customer fallback: a verified brand-new account that can't say what it wants → Traffic with a URL, Reach or Video Views without one; the 2026 Q4 Traffic incentive is mentioned at most twice, conditions only, and only until 2026-12-31.
- Guardrails: budgets counted once, no zero-denominator formulas, limits are not recommendations; partial failures keep what was created and leave the delete-or-continue decision to the user; incentives: conditions only, no promises.
- Terms: Lowest Cost is now Maximum Delivery throughout; glossary adds Cost Cap, Best Practice, CBO / ABO, dynamic daily budget, OLE / C&S, NBA / High Value, AOV / CPP, GMV Max ROI, Promotion Days, ad credit.

### Inspection fixes (2026-12-02, after the first real-account run and an independent review)

- Smart+ website ad groups run on TikTok only; the "automatic placements include Pangle" note now applies to App and lead-form ad groups only (smart-plus.md, web-conversions.md, catalog-shopping.md, routing.md Stage 4, Card 2).
- Catalog Smart+ budget level is ABO by default like every other Smart+ route (catalog-shopping.md).
- Card 2 first-launch steps 5 and 6 read back and enable with the Smart+ tools on the Smart+ route.
- Card 4 first-launch budget sentence applies the first-30-days launch rule before the general install multiples; Card 3 Cost Cap outside the launch window is a starter value, not a Best Practice row.
- New-customer fallback scoped: only when Stage 2 recognized no card or Card 7; a recognized card's default row comes first; Stage 3 then runs Card 7's table; always Card 7's Traffic row; one question per message (URL first, then exposure vs viewing), none in the Stage 4 message.
- Settings table Source column uses advertiser words ("TikTok Best Practice", "your call", "starter value", "default for your case"); no edition or table names.

### Routing audit fixes (2026-12-02, second review)

- Strategy numbers now stay inside their playbook triggers: Lead & Service 3 videos, brand creative counts and durations, the 7-day BAU ROAS ceiling, the 5 × CPP value budget, the OLE purchase multiples and the Shop 5-videos-per-product rule are each limited to the row's own conditions; outside them the same number is labelled "starter value".
- Card 3 vs Card 6 tie-break question added; Card 3 re-routes lead collection to Card 6; Card 4 gains the playbook's event Cost Cap row and its first-launch step follows the decision table; Card 5's bridge route matches its table; Card 1's Traffic bridge uses the newbie Traffic row like Card 2's; Card 1's SEA summary carries the hero-product threshold and the beauty-only LIVE multiplier.
- Traffic chosen by name takes the card's Traffic row even when events are fine. Deliberate narrowings are now stated: R&F stays reports-only, Engaged Session is absent from the MCP enum, Smart+ Minis and Growth Max have no playbook rows.
- Closed 2026-12-03 (see "First activation definition" below): the C&S "first activation" date now has a definition and a tool source.

### Structure pass (2026-12-02)

- One source for every strategy number: persona cards, ads-products, build.md and routing.md now name the strategies/ file and row (with its trigger) instead of restating the figure; the only numbers left outside strategies/ are the trunk's own (platform minimum 20 USD, 30% budget steps, the 50-result learning rule, the 20-object batch limit).
- SKILL.md keeps a two-line rule for the UI cards; the card details moved to build.md "UI tools" (SKILL.md is 4.6 KB lighter on every load).
- The three "new" definitions are written once in strategies/00-how-to-use.md "Definitions"; routing.md and the cards point there.
- The dated 2026 Q4 incentive moved to strategies/program-2026q4-traffic-incentive.md so it can be deleted after 2027-01-10 without touching newbie-fallback.md.

Not changed: everything v2 fixed from dogfooding (01 to 22) stays as is; operate.md's diagnosis order and thresholds are untouched (the strategy files are read in the Operations branch only to size a new ad group).

## v2 (2026-11-23): after dogfooding

The English trunk `tt-ads-launch-diagnose` after the dogfooding round: 22 fixes (numbered 01 to 22 in that version's own notes), all kept unchanged in v3. The Operations branch (operate.md: read reports, Diagnosis card, one action, confirm) is part of this trunk.

## v1: initial trunk (`tt-ads-launch`)

The 9-Stage launch conversation, 7 persona cards and the ad product parameter files. Date not recorded here.
