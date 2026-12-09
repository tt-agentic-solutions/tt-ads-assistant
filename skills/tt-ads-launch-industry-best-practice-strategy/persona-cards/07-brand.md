# Card 7 · Brand advertisers (reach, views)

Brands and agencies buying reach and views. On the auction side, create Reach (with frequency cap) or Video Views (6-second); Reservation (TopView, Top Feed, Pulse) is reports and schedule verification only: no creating, changing, or canceling. No asset threshold, no cold start.

## Decision table (goal + account state → product)

| Goal | Account state | Product | Notes | What to tell the advertiser |
|---|---|---|---|---|
| Reach (if they only say "run ads", ask along this row) | Self-serve account, rf_contract_query_get shows no orders | **Reach (with frequency cap)** | Default | Reach ads with a cap on how often each person sees them: get in front of as many people as possible without bombarding anyone. |
| Views | Same as above | Video Views (6-second) | Don't use 2-second | Video view ads optimized for 6-second views: find people who actually watch. |
| Reach, with a large budget or a schedule | rf_contract_query_get shows orders | TopView / Top Feed / Pulse (Reservation) | Reports only; changes go through sales | Reservation placements like the opening screen and first-in-feed are booked under contract through sales. I can help you read the data, but creating or changing them goes through your sales rep. |
| Engagement, followers | Any | Community Interaction (Engagement) | | Engagement ads: for followers or profile visits. |
| Consideration audience | Any | Consideration (finds "people who really watch" via 15-second views or engagement) | Parameters in ads-products/brand-auction.md | Consideration ads: find people who actually watch to the end and engage, to build an audience for conversions later. |
| Bring people to a page (website, product page, activity page); also the newbie fallback when a verified brand-new account can't say what it wants and has a URL (strategies/newbie-fallback.md) | Has a URL that opens | Web Traffic (Clicks for a first campaign; Landing Page Views when the page is reliable and arrivals are the KPI) | Parameters in ads-products/web-traffic.md; budget, creatives and duration from strategies/brand-and-web-traffic-newbie.md when the account is a verified newbie, otherwise strategies/web-traffic.md. While the 2026 Q4 Traffic incentive is valid, one sentence of its conditions in "Why this one", nothing more | Traffic ads: bring people to your page and learn which messages make them visit. The lowest-threshold start when you have somewhere to send people. |
| Sell products | Has a Shop or Pixel events | Go to Card 1 or Card 2 | Both cards apply; first ask which side is the focus this time | If you want to sell, that's shopping ads. Let's settle brand this time. |

Not recommended by default: switching a brand campaign to a conversion objective; 2-second views; changing or canceling R&F orders; pitching auction alternatives to Reservation clients; writing a daily budget reference as an R&F reservation total.

Strategy files for this card (Stage 4 and 7, see strategies/00-how-to-use.md): brand-and-web-traffic-newbie.md plus country-region.md when the account is a verified account-level newbie: one row per objective (Auction Reach, Focused View / Video View, Interaction, Web Traffic Clicks, LPV), each with its regional daily budget band by registered country, creative count and duration; web-traffic.md for the Traffic row's goal choice and destination; for a non-newbie brand account none of these rows apply: budget, creative count and duration are starter values (the same counts may be suggested, labelled "starter value", never Best Practice), say so. The playbook's R&F newbie row is deliberately not built here: Reservation stays reports-only (ads-products/brand-auction.md), creating or changing R&F goes through sales. Read the row's own trigger before using its number; the card never restates the numbers.

## Asset checklist

Check before planning (Stage 3, the "What you have" step):

| Check | Tool | If missing |
|---|---|---|
| Account, currency, balance | advertiser_info_get | Balance 0: can still create; turn on after top-up |
| Running brand adgroups and 7 / 30-day reach, frequency, CPM, completion rate (VTR) | report_integrated_get | Running: go to the Operations branch (operate.md) |
| Reservation orders, schedule, billing (for key accounts (KA)) | rf_contract_query_get, bc_invoice_get, bc_account_cost_get | Read-only |
| Stage facts for the strategy: account-level newbie and registered country | campaign_get across all states and pages (any campaign of any type ever; it lists Smart+ campaigns too, smart_plus_campaign_get as a cross-check); report_integrated_get lifetime cost; advertiser_info_get `country` for the account itself | Both "never created a campaign" and "lifetime cost 0" verified → newbie band from strategies/country-region.md (NA / EUI / METAP / LATAM / APAC; 83 countries unmapped → no band). Either fact unverifiable → "pending", no band, say "I can't confirm whether this account counts as new, so I'm using a starter figure". An empty current list is not "no history"; a zero balance is not "zero lifetime cost". Delivery countries still come from where they sell |
| Parallel hit: any conversion campaigns, Shop, or Pixel | campaign_get, gmv_max_store_list_get, pixel_list_get | Yes and they mentioned selling: ask whether this time is about awareness or sales |

Check only before creating (Stage 7, before creating the draft):

| Check | Tool | If missing |
|---|---|---|
| Audience size | ad_audience_size_estimate | Too small: target frequency won't hold; broaden targeting |
| Published TikTok posts and creative library | identity_get, identity_video_get, file_video_ad_search (search by brand name, product name) | Per build.md Stage 6, search first, then ask; don't open with "do you have any videos?"; if none, have them upload or share post links |
| Creative count and per-creative completion rate (VTR) | creative_report_get, report_video_performance_get (data only if something is running) | The strategy row's count (brand-and-web-traffic-newbie.md, the row for the chosen objective) is a recommendation, not a threshold: if short, create with what exists per the Stage 6 rules and say the shortfall once |
| Creative language and promotion dates | Check file names and ad text; note what isn't verified | Show the language clue next to the target location in the candidate list and leave the call to them (a location can have more than one language; the footage can't be seen); if they mention a dated promotion, check it against the schedule end date when there is one, and don't use expired ones |
| Industry benchmark | report_ad_benchmark_get | To judge whether CPM and completion rate (VTR) are expensive or cheap |
| Landing page (Traffic row only) | tool_url_validate | Doesn't open: fix first; the Traffic row needs a URL that opens |

## First launch (no campaign of this type in the account yet)

1. Clarify: goal (reach, views, engagement, or traffic to a page), budget and duration, frequency cap, location; for traffic, the URL. A verified brand-new account that can't name a goal: strategies/newbie-fallback.md (URL → Traffic; no URL → Reach or Video Views with the one question "more people seeing it, or more people watching it through?").
2. Don't proceed while any hard blocker found in Stage 3 is unresolved; before creating, run the "Check only before creating" items. Only balance and creatives are checked; there are no hard blockers.
3. One-sentence plan: Reach starting with a frequency cap (for example 2 times in 3 days), or Video Views starting at 6-second, or Traffic on Clicks; Maximum Delivery (no bid cap); lifetime budget with a fixed promotion window, otherwise daily budget; the daily figure, duration and creative count from the newbie row for that objective when the account is a verified newbie (strategies/brand-and-web-traffic-newbie.md), otherwise starter values, said with their source; create even if short, after first searching what's already in their account.
4. Create after confirmation; parameters in ads-products/brand-auction.md (Traffic: ads-products/web-traffic.md), everything DISABLE.
5. Read back; preview; check review.
6. Turn on after confirmation; check reach and frequency the next day.

## Operations (a reach or video view campaign is already running; flow in operate.md)

Primary-cause order specific to this card; check these first, then follow the general order in operate.md:
1. Frequency too high: frequency above the set cap or audience too small (ad_audience_size_estimate); tighten the cap or broaden targeting
2. Completion rate (VTR) falling: rotate creatives; creative_report_get, report_video_performance_get
3. CPM above benchmark: compare with report_ad_benchmark_get; broaden targeting or change the time slot
4. Reservation key accounts: only produce the booked-vs-delivered completion report (rf_contract_query_get); changes go through sales

Scaling: once Reach is stable, move from frequency cap to target frequency; once Video Views 6-second is stable, move to 15-second; budget ≤ 30% per change.

Don't: switch to a conversion objective; change or cancel R&F orders; use 2-second views.

## Next-step triggers

- Reach stable → move from frequency cap to target frequency.
- Video Views 6-second stable → move to 15-second views.
- Reservation key accounts (KA): produce the completion report of booked vs. delivered volume, reach, frequency, and completion rate (VTR); changes go through sales.
