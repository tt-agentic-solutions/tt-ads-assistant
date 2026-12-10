# Card 6 · Lead generation (forms, messaging, calls, store visits)

Service advertisers collecting forms, inquiries, bookings, and store visits: education, local services, finance, healthcare, automotive. No products and no app. Without a landing page, use Instant Form; with a landing page plus Pixel, use Web Form. Car dealers with a vehicle catalog and Auto Ads enabled take inventory ads; otherwise go with forms or calls.

## Decision table (goal + account state → product)

| Goal | Account state | Product | Notes | What to tell the advertiser |
|---|---|---|---|---|
| Collect forms (if they only say "run ads", ask along this row) | No landing page of their own | **Smart+ Lead Generation · Instant Form** | Default; no Pixel needed; Smart+ is the creation route (strategies/smart-plus-shared.md, lead-gen.md; first-30-days.md's C&S rows are not applied on this card, see the stage-facts row); standard Lead Generation is the "also possible" for manual control | Instant Form ads with automated delivery (Smart+): people fill in the form without leaving TikTok, and you don't need a website. |
| Collect forms | Has a landing page and an installed Pixel that has a form event (FORM), or FORM can be added to that installed Pixel | Smart+ Lead Generation · Web Form | Better quality control | Web Form ads: send people to your website to fill in the form. Quality is easier to control, as long as your Pixel records form submissions. |
| Collect forms, has a stable cost per lead | 7-day CPL for comparable forms available, or a clear CPL target | Cost Cap on the Smart+ route (strategies/lead-gen.md rows "website form reliably reports submissions ... target CPL" and "Instant Form has a stable CPL baseline"; the C&S launch-window Cost Cap row is not available here, no first activation on this card, see the stage-facts row) | Not for a first launch without a baseline | Cost control (Cost Cap): you set a target cost per lead and the system stays around it; needs your recent cost per lead as the reference. |
| Collect forms | Has a landing page but no Pixel | Instant Form to ramp up, while installing the Pixel | Don't pick Web Form | You have a website but no Pixel installed, so we start with Instant Form to get volume while you install the code. |
| Collect messages, calls, store visits | Any; multi-store needs store assets | Lead Generation · Messaging / Click-to-call / Multi-store | Messaging has regional limits; multi-store still to be verified; see ads-products/lead-gen.md | Messaging or click-to-call ads: one tap to chat or call, good for businesses that need to talk right away. With several stores, we can target by the nearest store. |
| Sell cars, has inventory | Automotive industry, Catalog has vehicles | Auto Ads (automotive inventory ads) | Allowlisted feature, see ads-products/lead-gen.md; if not enabled, go with forms or calls | Automotive inventory ads: automatically show the models in your inventory to nearby people who intend to buy. Needs to be enabled and your vehicle catalog synced first. |
| Enough volume but poor quality | crm_list_get shows no CRM | Connect CRM postback first, then optimize for quality | Don't promise quality up front | Enough leads but poor quality: send your qualified leads from the CRM back to TikTok first, so the system can learn what a good lead looks like. |
| Awareness | Any | Brand auction, see Card 7 | | If you just want awareness, that's brand ads. |

Not recommended by default: Web Form with no Pixel; Cost Cap from day one; more than 5 form fields; promising quality optimization without CRM integration; skipping qualifications for finance and healthcare.

Strategy files for this card (Stage 4 and 7, see strategies/00-how-to-use.md): lead-gen.md (Instant Form and website form field combinations, the two Cost Cap rows, the Maximum Delivery row, messaging); smart-plus-shared.md (creative count, targeting, schedule); first-30-days.md is not read for this card: its C&S rows need a first activation date, which exists only for App Promotion event optimization (strategies/00-how-to-use.md "Definitions"), so budget and creative count come from lead-gen.md and smart-plus-shared.md, labelled "starter value" where no row matches. Read each row's own trigger before using its number; the card never restates the numbers.

## Asset checklist

Check before planning (Stage 3, the "What you have" step):

| Check | Tool | If missing |
|---|---|---|
| Account, currency, balance | advertiser_info_get | Balance 0: can still create; turn on after top-up |
| Lead Generation terms | term_check, term_get | Not accepted: tell the advertiser they must accept the terms; term_confirm requires their explicit consent |
| Instant Form | page_get (business_type LEAD_GEN, status PUBLISHED) | None: MCP can't create forms. Write the form copy for them (title, 3 to 5 questions, privacy policy link, thank-you message), have them build it in Ads Manager, then confirm with page_get |
| Landing page and form event | tool_url_validate, pixel_list_get | No FORM event: use Instant Form |
| Industry qualifications | bc_advertiser_qualification_get | Finance, healthcare without qualifications: get them first, don't create |
| Running campaigns | campaign_get, filter objective_type for LEAD_GENERATION | Yes: go to the Operations branch (operate.md) |
| Stage facts for the strategy | report_integrated_get: 7-day CPL / CPA and count for the same form or event; the advertiser's industry (Lead & Service or other) | C&S launch window not applicable on this card (first activation is defined only for App Promotion event optimization, strategies/00-how-to-use.md), so first-30-days.md's C&S rows are not read: use this card's general rows and label "starter value" where no row matches; no comparable CPL → Maximum Delivery within their budget, no formula; unverifiable → pending |

Check only before creating (Stage 7, before creating the draft):

| Check | Tool | If missing |
|---|---|---|
| Prohibited words in ad text | blockedword_check | Hits: fix first |
| CRM (for Operations) | crm_list_get | None: integrate with crm_create |
| Creatives and identity | file_video_ad_search, identity_get | No creatives: create down to the adgroup first |

## First launch (no campaign of this type in the account yet)

1. Clarify: industry, whether they have a landing page, which fields to collect, daily budget, target CPL, location. Trim the fields to 3 to 5.
2. Don't proceed while any hard blocker found in Stage 3 is unresolved; before creating, run the "Check only before creating" items. Terms and the form are hard blockers.
3. One-sentence plan: Smart+ Lead Generation, Instant Form or Web Form, Maximum Delivery (no bid cap), daily budget from their number as a starter value (the C&S launch-window budget row is not available on this card: no first activation here, see the stage-facts row), budget at ad group level, creatives per the smart-plus-shared.md row (there is no Lead & Service row for this card, so the Smart+ count is a starter value, not Best Practice).
4. Create after confirmation; parameters in ads-products/smart-plus.md (Smart+ Lead) with ads-products/lead-gen.md for the shared fields, everything DISABLE. If the Instant Form doesn't exist yet, create campaign and adgroup first, and the ad once the form is built.
5. Read back; preview; check review.
6. Turn on after confirmation. Tell the advertiser: check lead counts the next day; leads are exported per storage region (us / eu / other) following ads-products/lead-gen.md "Lead export".

## Operations (a lead campaign is already running; flow in operate.md)

Primary-cause order specific to this card; check these first, then follow the general order in operate.md:
1. Poor lead quality rather than low volume: read what the form asks with page_field_get, sample one lead with lead_get (with their OK); add qualifying fields or move to Web Form first; only discuss quality optimization after CRM postback is connected (crm_create)
2. Form issues: more than 5 fields (page_field_get), form not published (page_get status)
3. "Leads are missing" or an export with zero rows: the download task read the wrong storage region; ads-products/lead-gen.md "Lead export"
4. Terms or qualifications: term_check, bc_advertiser_qualification_get
5. Creative fatigue; CPL above the industry benchmark

Scaling: at ≥ 50 leads in 7 days with stable CPL, increase budget ≤ 30%; enough volume but poor quality → item 1; with a stable CPL, propose a Cost Cap test in a new ad group sized by strategies/lead-gen.md.

Don't: promise quality optimization without CRM integration; change form type during the learning phase; Cost Cap from day one.

## Next-step triggers

- ≥ 50 leads in 7 days with stable CPL → go to Operations.
- Enough volume but poor quality → add fields, move to Web Form, connect CRM.
