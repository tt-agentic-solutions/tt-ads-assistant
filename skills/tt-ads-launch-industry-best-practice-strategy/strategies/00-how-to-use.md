# strategies/: how the trunk uses the strategy library

Source: TikTok Ads Manager campaign creation playbook, 2026-12-02 edition. The quoted paragraphs and the objective table below are verbatim from that source. The "How the trunk reads this folder" section is this Skill's own wiring.

## Precedence (the one rule that resolves every conflict)

1. **Trunk flow and judgment win**: SKILL.md (stages, how to talk), routing.md (which card, which goal, which product), build.md (how to create), guardrails.md (hard limits). A strategy file never changes the order of the conversation, never adds a question, never skips a confirmation.
2. **Strategy numbers and field settings win over any number elsewhere**: budget, creative count, duration, bid strategy, optimization goal and billing combinations, budget level, quantity limits. If a persona card or an ads-products file still carries a number that differs from the matching strategy file, the strategy file wins and the other file is out of date.
3. **newbie-fallback.md comes last**: it only fills the gap when no card (or only Card 7) was recognized, the advertiser meets the account-level newbie definition and cannot say what they want; a recognized card's default row always comes first. The dated 2026 Q4 Traffic incentive sits beside it in program-2026q4-traffic-incentive.md. Where either overlaps a strategy file, the strategy file wins.

## Definitions: the three clocks (verified at Stage 3, never taken from what the advertiser says)

These three definitions are separate; never substitute one for another, and "pending" counts as none of them.

- **Account-level newbie** (brand-and-web-traffic-newbie.md): the ad account has never created a Campaign of any type (campaign_get across all states and pages, smart_plus_campaign_get as a cross-check) AND lifetime actual cost is 0 (report_integrated_get, lifetime). An empty current list is not "no history"; a zero balance is not "zero lifetime cost". Used by Card 7 and by the Web Traffic bridges on Cards 1, 2 and 3 to select the regional budget band and the newbie fallback.
- **Business-line launch window** (first-30-days.md): open-loop e-commerce (OLE, selling on your own site: Card 2) counts 30 days from the ad account's first spend; Content & Services (C&S) counts 30 days from its first activation. First spend is read from report_integrated_get by day. First activation is defined below (confirmed 2026-12-03); it exists only for App Promotion event optimization, so the C&S launch rows apply to Card 4's AEO path and Card 5's app bridge, and to no other card.
  - **Scope**: App Promotion acquisition with event optimization only (campaign `app_promotion_type=APP_INSTALL`, ad group `optimization_goal=IN_APP_EVENT`). MAI (optimizes INSTALL only; an install is not an activation), App Retargeting and App Traffic have no activation clock. Cards 3 and 6 (website registrations, forms) are C&S too but have no activation event, so their C&S launch rows are not applied: use the card's general rows and label "starter value" where no row matches.
  - **Which event is the activation**: call app_optimization_event_get (objective APP_PROMOTION, app_promotion_type APP_INSTALL, optimization_goal IN_APP_EVENT, the app's SKAN flag) and pick, among the available events, the one that maps to activation for this app. The returned name need not say "activation"; what counts as activation (first open, registration, finished onboarding) is agreed between the advertiser and their MMP, not defined by the platform. The tool only says whether the event is selectable; it has no history.
  - **First activation date**: the activation event is reported back by the MMP, already de-duplicated per user or device; the platform shows attributed counts per day, never individual first-activation records. Read report_integrated_get at ad group level with stat_time_day (30-day slices, starting from the account's first-spend date) for the AEO ad groups, metric `conversion` (the optimization event's count; never `activate`). The first day with an attributed count above 0 is the start of the 30-day window. Normal postback means the activation signal is reachable; any volume threshold (such as about 50 optimization events in 7 days) is internal experience kept as a decision-table condition, never part of this definition and never labelled Best Practice.
  - **Boundaries**: if the report has no row for that event, record "signal not visible / to verify" and do not apply the launch rows; never conclude "not activated". Judge per operating system: each ad group carries one OS, and iOS 14.5+ runs in its dedicated SKAN campaign, so iOS and Android are never read together. A brand-new account at its first App launch has no activation yet, so the clock has not started and Stage 4 uses app-promotion.md's general rows; the Operations branch re-checks the window once activations are reported.
- **Shop first-advertiser** (gmv-max.md): the shop_id has never been advertised through any ad account (gmv_max_campaign_get and gmv_max_report_get on this account, the advertiser's word on other accounts; unknown is pending). Used by Card 1 for GMV Max only.

## How the trunk reads this folder

- **Stage 3 (What you have)**: the card's "Check before planning" table now includes the stage facts a strategy file needs (account-level newbie: any campaign ever + lifetime cost; business line and the 30-day clock; Shop first-advertiser status). Read only the definition paragraph of the matching file, not its rule table.
- **Stage 4 (Recommendation)**: after the card's decision table has picked the product, read the matching strategy file (and country-region.md when the newbie regional band applies) to fill the settings table: what to optimize for, budget, duration, creative count, bid strategy. Every value in the settings table carries a **Source** label in the advertiser's words: "TikTok's 2026 Q4 Best Practice", "platform limit", "your call", or "starter value (no Best Practice rule matches your case)". The playbook edition and file names stay out of the table. Say the resulting number to the advertiser, not the formula; keep the formula and its inputs for the "why" sentence ("about 10 times your recent cost per purchase").
- **Stage 7 (Create draft)**: read 01-where-to-write-settings.md plus the same strategy file for the field overrides, then the ads-products parameter file for everything the strategy does not cover. The strategy decides the value; the ads-products file decides the field name and the surrounding required fields.
- **Operations branch**: operate.md stays the owner of diagnosis and the one-action rule; strategy files are read only when the action is "switch product" or "propose Cost Cap / value optimization", to size the new ad group.
- **Which file**: Card 1 → gmv-max.md (+ gmv-max-sea-beauty-fashion.md for SEA beauty/fashion). Card 2 → web-conversions.md, or web-traffic.md when the recommendation is Traffic; smart-plus-shared.md and first-30-days.md whenever the route is Smart+ and the account is in its first 30 days. Card 3 → web-conversions.md or web-traffic.md by goal, same Smart+ rule (a form or lead goal re-routes to Card 6 and lead-gen.md). Card 4 and 5 → app-promotion.md, smart-plus-shared.md, first-30-days.md. Card 6 → lead-gen.md, smart-plus-shared.md, first-30-days.md. Card 7 → brand-and-web-traffic-newbie.md + country-region.md (newbies), web-traffic.md for the Traffic row.
- **No rule matched**: say so in the settings table ("no Best Practice rule matches your case") and use routing.md's starter ranges, labelled "starter value". Never stretch a rule past its own conditions.

## The playbook's own instructions (verbatim)

**About this library.** This library provides advertising recommendations organized by advertiser scenario. Apply a recommendation only when its conditions and data definitions match the advertiser’s situation, and keep all settings within the authorized budget.

Use this playbook after the advertiser has selected an objective and before the campaign creation skill builds its MCP requests. Each rule identifies the advertiser it applies to, the field to set, and the reason to give the advertiser.

> Select the rules that match the advertiser’s conversion destination, primary KPI, market, industry, campaign stage, promotional dates and approved budget. For each proposed change, state the setting, the amount or quantity, its source and one sentence explaining the benefit to the advertiser. Merge accepted settings into the corresponding creation request. Use the existing workflow to supply the account, identities, assets, events and schedule. Calculate a recommendation only when the advertiser’s situation and measurement basis match the source. For fields outside the evidence, follow the existing workflow and identify the setting as an advertiser choice or a technical requirement.

**Choosing a rule.** Start with the objective in the table below. Match the product and optimization event, then verify customer stage using that rule’s own definition. Match the industry, market, promotional or business-as-usual period, bid strategy and historical measurement window. Assess Brand / Web Traffic newbies, OLE / C&S launch stages and Shop’s first-advertiser stage separately; do not substitute one definition for another. For Smart+ and Shop advertisers in their first 30 days, consult the matching launch section first. When several rules apply to one setting, select the most specific. Merge identical values for the same case and retain their sources. When values differ under identical conditions and definitions, use the creation guidance with the latest confirmed date. A library update date alone cannot establish which recommendation is newer. If dates or conditions cannot resolve the conflict, flag the uncertainty and skip that override. Combine common and segment-specific rules where appropriate. Count each budget allocation once.

**Translating a rule into a request.** These fields override part of the parent skill’s template. Scenario labels, conditions, formulas and ranges guide selection. Calculate the actual JSON number before writing a budget or bid. Send enums as strings, switches as booleans and real resource IDs using the corresponding field types. Intersect the recommended range with the advertiser’s authorized budget. If several values qualify, the lower end is a reasonable starting proposal. If none qualify, explain the shortfall and let the advertiser decide whether to change the budget or the objective. Historical results explain the rationale for a rule and do not guarantee an outcome. Technical maximums, account-opening minimums and historical outcomes are not recommended settings.

| TTAM objective | Creation route | Settings covered |
|---|---|---|
| Reach | Standard `REACH`; reservation buying uses `RF_REACH` | Newbie regional budgets, creative count, duration and targeting |
| Video views | Standard `VIDEO_VIEWS` | Newbie regional budgets, creative count, duration and targeting |
| Community interaction | Standard `ENGAGEMENT` | Newbie regional budgets, creative count, duration and targeting for the supported interaction type |
| Traffic | Standard `TRAFFIC`; the verified rules here cover website traffic | Clicks or landing page views, corresponding billing and destinations, plus newbie regional budgets, bids, creatives and duration |
| App promotion | Standard or Smart+ `APP_PROMOTION` | Installs, in-app events or value. Budget and creative count depend on the operating system, bid strategy and reporting basis |
| Lead generation | Standard or Smart+ `LEAD_GENERATION` | Form destination, cost target, budget and creative count |
| Sales | Website sales or TikTok Shop. Product and LIVE GMV Max have separate routes | Purchase event, budget, bidding, audience, SKU selection, GMV Max ROI, promotional periods and livestreams |

Search is a campaign type within supported objectives, Smart+ is a creation route, and Reach & Frequency (R&F) is a buying method. The index provided no verified, destination-specific figures for Traffic campaigns sending users to an app or for some Sales catalog destinations. Website and Shop budget multiples apply only to their documented destinations.

## Scope of use (verbatim)

- Match the conversion destination, objective, industry, stage and measurement basis. Use the regional definition specified by each source; Brand / Web Traffic newbie regional budgets use the advertiser’s registered region. Count each budget allocation once; total campaign and additional budgets must remain within authorization.
- The Brand and Web Traffic newbie strategies were developed in 2026 Q4. Registration region selects the budget band; delivery geography follows actual sales/service markets.
- Do not calculate a recommendation with insufficient history, a zero denominator or missing currency/exchange-rate information. The parent workflow obtains the inputs or uses the advertiser’s choice.
- The parent workflow supplies uncovered fields and labels them as advertiser choices or technical requirements.
- Budget and creative recommendations and historical observations do not guarantee performance.

## Files in this folder

| File | Read for |
|---|---|
| 01-where-to-write-settings.md | Which object and field each measure goes to, how to calculate budgets and count creatives, draft status, quantity limits |
| brand-and-web-traffic-newbie.md | Card 7 and Traffic newbies: regional budgets, creative counts, duration; the account-level newbie definition |
| country-region.md | Registered country → NA / EUI / METAP / LATAM / APAC for the newbie band |
| web-traffic.md | Clicks vs LPV vs Engaged Session, destinations |
| smart-plus-shared.md | Smart+ creatives, targeting, schedule, when to propose Cost Cap or value optimization |
| first-30-days.md | OLE / C&S launch budget formulas and creative counts |
| app-promotion.md | App installs, events, value optimization, iOS dedicated |
| lead-gen.md | Instant Form and website form budgets and bids |
| web-conversions.md | Website purchases: standard and Smart+, Cost Cap, value optimization |
| gmv-max.md | Product and LIVE GMV Max budgets, ROI targets, product selection, Promotion Days |
| gmv-max-sea-beauty-fashion.md | SEA beauty and fashion stages |
| examples.md | Three partial JSON overrides, illustration only |
| newbie-fallback.md | New-customer fallback (Traffic); lowest precedence |
| program-2026q4-traffic-incentive.md | The dated 2026 Q4 Traffic incentive, conditions only; delete after 2027-01-10 |
