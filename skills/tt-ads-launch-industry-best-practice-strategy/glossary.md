# Glossary: how it's written in the files, what to say to the advertiser

The left column is how it's written in the cards and parameter files; the right column is what to say to the advertiser. Use the right column the first time it comes up; afterwards you can add the abbreviation in parentheses.

| How it's written in the files | What to say to the advertiser |
|---|---|
| Pixel | The tracking code (Pixel) on your website, which tells us who bought and who added to cart |
| Events / optimization_event | The actions the tracking code records: view content, add to cart, purchase, registration |
| Pixel four states | No Pixel installed / Pixel installed but this action not recorded yet / recorded before but nothing new in the last 7 days / I can't see the details from here. Say whichever actually applies; never say "not configured" |
| Website Conversions | Ads optimized for purchases (or sign-ups) on your website |
| Web Traffic / LPV | Ads that bring people to your website first, used to build up data |
| Catalog | Your product catalog; platforms like Shopify can sync it automatically |
| GMV Max | Automated shopping ads for your TikTok Shop; the system picks the products and videos itself |
| VSA / PSA / LSA (Video, Product, LIVE Shopping Ads) | The manual TikTok Shop ad types, retired in July 2025: they can't be created, edited or copied any more. When an advertiser asks for them, the answer is GMV Max |
| Smart+ | Automated delivery mode; the system decides the audience and placements itself |
| MAI | Optimized for "installing the app" |
| AEO | Optimized for "actions inside the app", such as registration or payment |
| tROAS / VBO / HV | Optimized for how much you earn back per dollar spent; HV sets no target and simply earns as much as possible |
| MMP | The app's attribution tool, such as AppsFlyer or Adjust, which reports installs and payments back to TikTok |
| SKAN | Apple's privacy-preserving attribution method; required on iOS 14.5 and above |
| Instant Form | A form inside TikTok; no need to build your own web page |
| Web Form | A form on your own website |
| Lead region (us / eu / other) | Where TikTok stores the leads of a form: United States; EEA, Switzerland and the UK; everywhere else. An export reads one region at a time, so the region has to be confirmed before downloading |
| CPL / CPA / CPI | Cost per lead, per conversion, per install |
| ROAS | How much in sales each dollar spent brings in |
| Maximum Delivery (formerly Lowest Cost; bid_type BID_TYPE_NO_BID) | Automatic bidding: no bid set; the system spends the budget to get as many results as it can |
| Cost Cap (BID_TYPE_CUSTOM + conversion_bid_price) | You set a target cost per result; the system tries to stay around it, and may deliver less if the target is too tight |
| Best Practice (BP) | TikTok's published starting recommendation for a case like yours (budget, number of videos, duration); a starting point, not a rule or a guarantee |
| CBO / ABO (budget_optimize_on) | Budget at the campaign level, shared across ad groups (CBO), or at each ad group (ABO); we normally set it per ad group |
| Dynamic daily budget | Averaged across the week; a single day can spend somewhat more than the average (the exact factor is in the strategy library's "Budget period" row) |
| OLE / C&S | Two business lines TikTok uses for launch rules: open-loop e-commerce (selling on your own site) and Content & Services (apps, services, lead forms); "first 30 days" counts from first spend (OLE) or first activation (C&S); first activation is the first day the app's activation event, reported back by the MMP, shows an attributed count, and is defined only for App Promotion event optimization |
| NBA / High Value | A customer segment TikTok identifies from its own data for Content & Services; we never guess it from spend |
| AOV / CPP | Average order value / cost per purchase |
| ROI (GMV Max) | For TikTok Shop ads, the return target is an ROI multiple on shop revenue; the API field is called roas_bid but the business metric is ROI |
| Promotion Days | A GMV Max setting for sale events that lets the return target flex by 10 / 20 / 30% during the event window |
| Ad credit (incentive) | Advertising credit added to the account if a program's conditions are met; not cash, not an instant discount, never promised |
| AOS (tiktok_ads_diagnosis_agent) | TikTok's own diagnosis agent for running standard auction ads: it reads the account's recent trend and returns a root cause and suggested actions; it changes nothing itself. Not available for Smart+, GMV Max, TikTok Shop, R&F or brand reach ads |
| Learning phase | The first 7 days or first 50 results of a newly launched ad; the system is still finding its footing, so don't change settings |
| Reach / Video View | Brand ads optimized for "how many people see it" or "how many watch 6 seconds" |
| R&F / TopView / Pulse | Reservation-based brand ads; signed through a sales contract, not self-serve in Ads Manager |
| Create paused / DISABLE | Created but not delivering; you review it, then turn it on |
| video_id / material_id | The "video ID" in the creative library UI may be either one; ad creation uses video_id. You look up the mapping yourself, then tell the user which one they pasted and which Video ID the ad uses |
| Six statuses | Created (paused) / In review / Approved / Rejected / Active / Spending. Describe status with these words so they always know where things stand |
| Business Center (BC) / bc_id | The TikTok Business Center that holds the ad account; billing and TikTok-account authorizations are managed there. The one that pays and the one that authorizes a TikTok account may differ; ask which when unclear |
