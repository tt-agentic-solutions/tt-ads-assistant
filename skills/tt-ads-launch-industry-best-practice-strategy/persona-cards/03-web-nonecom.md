# Card 3 · Non-e-commerce website (subscription, SaaS, services, content, finance)

Advertisers driving registrations, trials, payments, or subscriptions on a website. No products and no shop. First launch ramps up on the registration event and switches to payment once there's enough payment volume; restricted industries such as finance and healthcare check qualifications and review first.

## Decision table (goal + account state → product)

| Goal | Account state | Product | Notes | What to tell the advertiser |
|---|---|---|---|---|
| Drive registrations or payments (if they only say "run ads", ask along this row) | Pixel has a registration or payment event | **Smart+ Website Conversions: optimize for registration first; switch to payment at ≥ 50 payments in 7 days** | Default; Smart+ is the creation route (strategies/smart-plus-shared.md, web-conversions.md; first-30-days.md's C&S rows are not applied on this card, see the stage-facts row); standard Website Conversions is the "also possible" for manual control | Automated Website Conversions ads (Smart+): start by optimizing for registrations to build up data, then switch to optimizing for payments once there are enough. |
| Drive registrations or payments | No events | Web Traffic to ramp up (Clicks for a first campaign; Landing Page Views when the page is reliable and arrivals are the KPI; strategies/web-traffic.md), while installing the Pixel and events | Don't build conversions. Say it as a choice: "define the events first, or run Traffic now while they go in"; the default row is Traffic | Optimizing for registrations needs your Pixel to record them, and it doesn't yet. Two ways forward: set up the events first, or run Traffic ads now to bring people to the site while the events go in, then switch. I'd start with Traffic; your call. |
| Drive payments, wants to control return | Payment event carries value, more than 50 a week, comparable returns, tool_vbo_status_check passes | VBO (strategies/web-conversions.md) | Don't switch if the screening threshold or eligibility isn't met | Value-Based Optimization (VBO): only worth switching once payments carry a value, there are more than 50 a week, and the account is eligible. |
| Drive registrations or payments, has a stable target cost | 7-day CPA for the same event available, or a clear CPA target | Cost Cap on the Smart+ route. The playbook's only Cost Cap row for this card is for website purchases (strategies/web-conversions.md); the C&S launch-window Cost Cap row is not available here (no first activation on this card, see the stage-facts row); for a registration or payment event there is no matching row, so size the budget from the advertiser's own target and label it "starter value", never Best Practice | Not for a first launch without history | Cost control (Cost Cap): you set a target cost per registration or payment and the system stays around it; needs your recent cost as the reference. |
| Sell flights, hotels | Travel industry, has a Catalog | Travel Ads (catalog_enabled) | Allowlisted; read the schema first | Travel catalog ads: automatically show your flights and hotels from the catalog. Needs to be enabled first. |
| Collect leads to follow up (a form, a call, a message) rather than a sign-up or payment completed on the site | Any | Go to Card 6 | Card 3 has no form row; lead collection lives on Card 6 (Instant Form, website form, messaging) with strategies/lead-gen.md | For collecting contacts you follow up yourself, that's Lead Generation ads. Let's settle the website conversions this time. |
| Acquire app users | app_list_get has an app | Go to Card 4 | Both cards apply; first ask whether the main battleground is the website or the app | For your app users, that's App Promotion. Let's settle the website this time. |
| Awareness | Any | Brand auction, see Card 7 | | If you just want awareness, that's brand ads. |

Event names: registration ON_WEB_REGISTER, subscription ON_WEB_SUBSCRIBE, payment SHOPPING (a custom conversion also works). If the advertiser reports ≥ 50 payments/week, optimize for payment directly.

Not recommended by default: building conversions before events are defined; optimizing for payment or VBO without enough payments; Cost Cap from day one without a baseline; giving restricted industries ways around review.

Strategy files for this card (Stage 4 and 7, see strategies/00-how-to-use.md): smart-plus-shared.md (creative count, automatic targeting, learning period, when to propose Cost Cap or value optimization); web-conversions.md (event, bidding, Cost Cap, VBO); first-30-days.md is not read for this card: its C&S rows need a first activation date, which exists only for App Promotion event optimization (strategies/00-how-to-use.md "Definitions"), so budget and creative count come from web-conversions.md and smart-plus-shared.md, labelled "starter value" where no row matches; web-traffic.md for the Traffic bridge; brand-and-web-traffic-newbie.md plus country-region.md when the Traffic bridge is for a verified account-level newbie. Read the row's own trigger before using its number; the card never restates the numbers.

## Asset checklist

Check before planning (Stage 3, the "What you have" step):

| Check | Tool | If missing |
|---|---|---|
| Account, currency, balance | advertiser_info_get | Balance 0: can still create; turn on after top-up |
| Pixel and events | pixel_list_get, custom_conversion_list_get | No registration or payment event: explain how to define events; custom_conversion_create when needed |
| Industry qualifications | bc_advertiser_qualification_get | Finance, healthcare, lending without qualifications: get them first, don't create, and add a compliance reminder |
| Catalog (travel industry only) | catalog_get | None: don't take Travel Ads |
| Running campaigns | campaign_get, filter objective_type for WEB_CONVERSIONS and TRAFFIC | Yes: go to the Operations branch (operate.md) |
| Stage facts for the strategy | campaign_get across all states and pages (it lists Smart+ campaigns too, smart_plus_campaign_get as a cross-check); report_integrated_get lifetime cost, 7-day CPA and count for the same event; the advertiser's industry (Lead & Service, App & Gaming, other) | Never created a campaign AND lifetime cost 0 → account-level newbie (only for the Traffic bridge's regional band); C&S launch window not applicable on this card (first activation is defined only for App Promotion event optimization, strategies/00-how-to-use.md), so first-30-days.md's C&S rows are not read: use this card's general rows and label "starter value" where no row matches; no comparable CPA → Maximum Delivery within their budget, no formula; unverifiable → pending |
| Parallel hit: any app object | app_list_get | Yes: parallel reminder for Card 4; ask whether the main battleground is the website or the app |

Check only before creating (Stage 7, before creating the draft):

| Check | Tool | If missing |
|---|---|---|
| Prohibited words in ad text | blockedword_check | Hits: fix first |
| Landing page reachable | tool_url_validate | Slow or too many redirects: fix first |
| Identity and creatives | identity_get, file_video_ad_search | No creatives: create campaign and adgroup first, add the ad later |

## First launch (no campaign of this type in the account yet)

1. Clarify: product type, target event (registration or payment), daily budget, target CPA, location. For restricted industries, lead with a one-line compliance reminder.
2. Don't proceed while any hard blocker found in Stage 3 is unresolved; before creating, run the "Check only before creating" items. Event definition and qualifications are hard blockers.
3. One-sentence plan: Smart+ Website Conversions, optimize for registration (or payment), Maximum Delivery (no bid cap), daily budget from their number as a starter value (the C&S launch-window budget row is not available on this card: no first activation here, see the stage-facts row), budget at ad group level, creatives per the smart-plus-shared.md row (there is no Lead & Service row for this card, so the Smart+ count is a starter value, not Best Practice).
4. Create after confirmation; parameters in ads-products/smart-plus.md (Smart+ Web) with ads-products/web-conversions.md path 1 for the shared fields and the event swapped to registration or payment, everything DISABLE. For restricted industries, run the ad text through blockedword_check first.
5. Read back; preview; check review; if rejected, give the reason and the fix.
6. Turn on after confirmation. Tell the advertiser: at 7 days check whether registrations reached 50, then create a new adgroup and switch to payment.

## Operations (a registration or payment campaign is already running; flow in operate.md)

Primary-cause order specific to this card; check these first, then follow the general order in operate.md:
1. Rejected in review: rejections are routine in restricted industries; read the reason with ad_review_info_get first, fix the ad text or landing page, adgroup_appeal when needed
2. Event postback broken: activity_status of the registration or payment event
3. Landing page conversion rate: many clicks, few registrations → look at the landing page before the creatives
4. Creative fatigue

Scaling: once registrations are stable, increase budget ≤ 30%; at ≥ 50 registrations in 7 days, create a new ad group and switch to payment; once payments carry value and eligibility passes, switch to VBO.

Don't: switch to payment or VBO without enough payments; scale while repeatedly rejected in review; give restricted industries edits that get around review.

## Next-step triggers

- ≥ 50 registrations in 7 days with stable CPA → create a new adgroup optimized for payment or subscription.
- More than 50 payments with value a week, comparable returns, and VBO eligibility passes → create a new VBO adgroup (roas_bid grounded in their comparable historical ROAS; the "no higher than 7-day BAU ROAS" ceiling is the launch-window row and applies only inside the first 30 days).
- Stable 7-day CPA or a clear target → propose a Cost Cap test in a new ad group (strategies/web-conversions.md, first-30-days.md inside the launch window).
- Small Traffic advertiser: Pixel has registration postback → follow First launch.
