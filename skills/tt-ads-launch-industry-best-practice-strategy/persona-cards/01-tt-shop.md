# Card 1 · TikTok Shop seller

Sellers with a TikTok Shop who sell through GMV Max. New sellers build one campaign from scratch; established sellers scale or diagnose. Since July 2025, GMV Max is the only Shop Ads type: the manual Video, Product and LIVE Shopping Ads (VSA, PSA, LSA) can no longer be created, edited or copied, so nothing in this card builds them.

## Decision table (goal + account state → product)

| Goal | Account state | Product | Notes | What to tell the advertiser |
|---|---|---|---|---|
| Sell products (if they only say "run ads", ask along this row) | Shop authorized and is_gmv_max_available, products eligible | **GMV Max Product** | Default. Budget, ROI target and creative count come from strategies/gmv-max.md, by row: "new Product GMV Max advertiser wants enough budget to start generating orders" (budget from AOV and the recommended ROI, gmv_max_bid_recommend_get); "product has low 7-day GMV or the advertiser never ran Shop Ads, and selects Product Target ROI" (starting ROI, only where it clears their profitability floor); "cold-start daily budget below the row's threshold" (discuss headroom, never raise it yourself); "first-time Shop Ads advertiser needs creative" (videos per promoted product; an established shop is judged by the creative-pool rows instead) | Automated shopping ads for your shop (GMV Max): the system picks the products and videos itself and optimizes for shop orders. New shops can ramp up too. |
| Sell products | No shop, or the shop's is_gmv_max_available is false, or exclusive authorization was given to another account | First give the steps to authorize or switch accounts; if they're in a hurry, run Web Traffic to the shop (landing page is the shop's or product's TikTok Shop link; ask the advertiser for it; strategies/web-traffic.md, Clicks for a first campaign) | GMV Max cannot be created; don't try. Say the Traffic bridge as a choice ("authorize first, or run traffic now"), not as a silent switch. For a verified account-level newbie (never created a campaign, zero lifetime cost, checked at Stage 3), the bridge's budget, creatives and duration follow the newbie Traffic row (strategies/brand-and-web-traffic-newbie.md plus country-region.md), the same as Card 2's bridge | Your shop can't use automated shopping ads (GMV Max) yet. You first need to authorize ads for this account in your Shop backend. Two ways forward: do that first, or run traffic ads now to bring people into the shop in the meantime. |
| Asks by name for Video, Product or LIVE Shopping Ads (VSA, PSA, LSA), or to "control products and bids myself" | Shop authorized | **GMV Max Product** (or LIVE GMV Max for a livestream), with selected products and an ROI target | Say once that the manual types were retired in July 2025 and can't be created, edited or copied any more; don't try the old create calls | Those manual Shop Ads were retired in July 2025. GMV Max is what runs now: you still choose which products to promote and set the return target, and the system handles bids and videos. |
| LIVE shopping | gmv_max_identity_get returns an identity with live_gmv_max_available | Live GMV Max | Can run in parallel with Product | Automated LIVE shopping ads (Live GMV Max): brings people into your LIVE room while you're streaming, and can run alongside product ads. |
| LIVE shopping | No LIVE identity | GMV Max Product, and show the tiktok_identity_connect_ui card for the account that goes LIVE; after they scan it, check gmv_max_identity_get for live_gmv_max_available before offering Live GMV Max | | For LIVE ads you first need to connect the TikTok account that goes LIVE to your ad account; I can show you the QR code for that, and once it's connected we can set up the LIVE ad. |
| Sell products, but sales happen on their own website | pixel_list_get shows website events | Go to Card 2 | Both cards apply; first ask where the sale happens | For the part you sell on your own website, that's Website Conversions ads. We can set that up separately next time. |
| Awareness | Any | Brand auction Reach / Video Views, see Card 7 | | If you just want awareness, that's brand ads, measured by how many people see or finish watching. |

Not recommended by default: creating GMV Max when the shop is not authorized; using Promote (TikTok's in-app one-tap boost) instead of GMV Max.

Strategy files for this card (Stage 4 and 7, see strategies/00-how-to-use.md): gmv-max.md for every GMV Max number (Product budget from AOV and recommended ROI; LIVE budget from the daily LIVE GMV target; whole-shop vs selected products; auto-selection vs approved list; first-advertiser coverage and creative-pool rows by tier and region; Promotion Days rows for sale events); gmv-max-sea-beauty-fashion.md in addition when the shop sells beauty or fashion in Southeast Asia (rows: week-1 new product launch; hero product, which the row defines by a 30-day GMV or order threshold; LIVE scaling, beauty only; sale warm-up; Product Maximum Delivery sessions). Read the row's own trigger before using its number; the card never restates the numbers. Shop first-advertiser status (the shop_id never advertised through any ad account) is this card's own stage definition for GMV Max; the account-level newbie definition is used only for the Traffic bridge row, and the 30-day launch definition never applies here.

## Asset checklist

Check before planning (Stage 3, the "What you have" step):

| Check | Tool | If missing |
|---|---|---|
| Account, currency, balance | advertiser_info_get | Balance 0: can still create; tell the advertiser to top up before turning it on |
| Shop eligible for GMV Max, exclusive authorization | gmv_max_store_list_get | No shop or not eligible: give the authorization steps, don't create. Exclusive authorization empty: after the advertiser confirms, gmv_max_exclusive_authorization_create to authorize this account. Authorized to another account: don't touch it; tell the advertiser to change the authorization or switch accounts |
| Whether store-wide promotion is allowed | gmv_max_store_shop_ad_usage_check_check | Not allowed: switch to selected products |
| Eligible products | store_product_get (ad_creation_eligible=GMV_MAX) | No products that are AVAILABLE and UNOCCUPIED: prompt them to list products or check review |
| Recommended ROAS and budget | gmv_max_bid_recommend_get | Feeds the gmv-max.md budget row. Unavailable: ask the advertiser for their break-even point and start ROAS at 1.2x that; no AOV → ask for a typical order value, don't guess |
| Stage facts for the strategy | gmv_max_campaign_get and gmv_max_report_get on this account (any Shop Ads ever for this shop_id); the advertiser's word on other accounts; store_product_get and gmv_max_report_get for 7-day and 30-day product GMV; the advertiser's word for AOV, tier, margin, region and category | Shop never advertised through any account → first-advertiser (gmv-max.md rows for coverage and pool size); unknown → pending, not first-advertiser. SEA beauty or fashion → add gmv-max-sea-beauty-fashion.md. Tier unknown → no coverage calculation |
| Running GMV Max | gmv_max_campaign_get | Yes: go to the Operations branch (operate.md); campaigns with other objectives only don't count |
| LIVE identity (needed for the two "LIVE shopping" rows of the decision table) | gmv_max_identity_get (live_gmv_max_available), identity_live_get | None: for LIVE shopping, show the tiktok_identity_connect_ui card (advertiser_id + bc_id, build.md "UI tools") for the account that goes LIVE, then re-read gmv_max_identity_get; scanning alone doesn't make it LIVE-eligible. Not needed for product-only with auto-selected videos |
| Parallel hit: any website shopping events | pixel_list_get | Yes: cross-check per routing.md; may go to Card 2 or add a parallel reminder |

Check only before creating (Stage 7, before creating the draft):

| Check | Tool | If missing |
|---|---|---|
| Publishing identity | gmv_max_identity_get | None: auto-generate from product images, not a blocker; required for LIVE |

## First launch (no campaign of this type in the account yet)

1. Goal and scope: all products or selected products, daily budget, target ROAS or break-even point. Ask everything in one go; ask only for what's missing.
2. Don't proceed while any hard blocker found in Stage 3 is unresolved; before creating, run the "Check only before creating" items. Shop authorization and eligible products are hard blockers.
3. One-sentence plan: Product GMV Max, all products or N products, daily budget X and target ROI Y from the gmv-max.md rows the decision table names (take the lower end of the budget range as the starting proposal, in the account currency; tell them what that budget buys in orders, not the formula), the creative count from the first-time or established row, and state clearly that "it starts delivering and spending as soon as it's created; with a 0 balance it only spends after you top up." If their budget is below the row's lower end or the cold-start row's threshold, explain the headroom trade-off and let the advertiser decide; never raise it yourself.
4. Create only after the advertiser sees the line above and says to create ("just build it" doesn't count, because creating means spending). Parameters in ads-products/gmv-max.md. Naming: product or "All products" + date.
5. Read back with campaign_gmv_max_info_get to verify scope, budget, ROAS, and status; fix any mismatch.
6. Tell the advertiser: GMV Max enters delivery as soon as it's created (see the pause handling in gmv-max.md); check spend and ROAS the next day; don't change ROAS within the first 7 days.

## Operations (a GMV Max campaign is already running; flow in operate.md)

Primary-cause order specific to this card; check these first, then follow the general order in operate.md:
1. Products delisted or occupied by another GMV Max (store_product_get: status, gmv_max_ads_status)
2. ROAS target above the recommended value (compare gmv_max_bid_recommend_get against roas_bid)
3. LIVE ads: the stream isn't live or the identity has expired (identity_live_get)
4. Creative fatigue: product videos running for more than 2 weeks (gmv_max_video_get, gmv_max_report_get by product)

Reports use gmv_max_report_get, pulled once by campaign and once by product. Increase budget with campaign_gmv_max_update, ≤ 30% per change; add products or videos with gmv_max_creative_update; with a LIVE identity, a new Live GMV Max can be created in parallel.

Don't: lower the target as soon as ROAS dips (lower it only when confirmed too high); run only 1 to 2 products; change budget and ROAS at the same time.

## Next-step triggers

- 3 consecutive days of spend with ROAS within the target range → go to Operations.
- 7-day ROAS more than 20% below the 30-day average while spend holds → rotate creatives and products first.
- No spend for 3 days → check balance, review, whether ROAS is too high, whether products are delisted; change only one thing at a time.
