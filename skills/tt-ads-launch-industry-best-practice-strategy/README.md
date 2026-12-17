# tt-ads-launch-industry-best-practice-strategy

A Skill for the TikTok Ads MCP that takes an advertiser from one sentence ("I want to run ads") to a campaign draft they can review and turn on, and that diagnoses ads already running. Every budget, creative count, duration and bid it proposes comes from TikTok's campaign creation Best Practice playbook, matched to the advertiser's objective, business line, stage and registered region, and every value says where it came from. Nothing goes live without the advertiser saying so.

Current version: **v3.6 (2026-12-17)**, also in the `VERSION` file. On the first reply of a conversation the Skill compares that file with the published one on GitHub and, when a newer version exists, says so in one line with the link https://github.com/tt-agentic-solutions/tt-ads-assistant/releases/latest; it can run the plugin update itself in Claude Code after you say yes, and elsewhere you download the new zip from that page. Detailed change records are in [CHANGELOG.md](CHANGELOG.md).

## What the advertiser gets

One conversation, in their own words, in their own language. They don't need to know what a Pixel, an optimization event or a Cost Cap is; the Skill asks only what it can't read from the account, shows them a "Your situation" card to correct, and explains each recommendation in one sentence they can act on.

| They come in saying | What they leave with |
|---|---|
| "I just opened a TikTok Shop, where do I start?" | A GMV Max draft sized from their order value and the recommended return target |
| "Shopify store, Pixel installed, $50 a day" | A Smart+ Website Conversions draft optimized for purchases, with the Best Practice budget and creative count for a first launch |
| "We sell subscriptions on our site" | Registration or payment optimization, or a Traffic start if the events aren't firing yet, offered as a choice |
| "Our app just launched, $200 a day" | An App Promotion draft by operating system, installs first, events once the postback is proven |
| "Study-abroad consulting, no website" | A Lead Generation draft with an Instant Form, no website needed |
| "I'm new and not sure what to run; my site is example.com" | A Traffic campaign with the regional newbie budget, the lowest-risk way to learn what brings people in |
| "This campaign stopped spending" / "CPA went up" / "Can I add budget?" | A Diagnosis card with one cause, what was ruled out, one action, and when to check again |

## The five capabilities

**1. Routing: recognize who they are before advising.** From the opener the Skill works out where they sell (TikTok Shop, their own website, inside an app, nowhere yet) and what they want this time (sales, sign-ups, installs, forms, reach). Seven persona cards carry the judgment; when two fit, it asks one tie-break question, never a menu. A brand-new account that genuinely can't say what it wants gets a Traffic fallback instead of a guess. It then reads the account and cross-checks: what they said they have against what the tools return, with "pending" for anything it can't verify.

**2. Strategy: numbers from the playbook, not from the model.** Once the product is chosen, the matching row of the Best Practice playbook (2026-12-02 edition, kept verbatim in `strategies/`) fills the settings table: what to optimize for, bid strategy, budget, duration, how many creatives. Each value carries a source label in plain words: "TikTok Best Practice", "platform limit", "your call" or "starter value" when no rule matches their case. Budgets are said as a number with the reason in one sentence ("about 10 times your recent cost per purchase"), never as a formula; the advertiser's own number always wins where it's their call.

**3. Industry Best Practice: the rule that fits their case, not a generic one.** Website sellers in their first 30 days, TikTok Shop budgets from order value and return target, Southeast Asia beauty and fashion by stage, apps by operating system and bid strategy, Lead & Service creative counts, brand newbies by registered region. The three definitions of "new" (new account, launch window, first shop advertiser) are checked separately from account data and never swapped for one another, so a rule is applied only inside its own conditions.

**4. Diagnosis: one cause, one action, confirmed.** When an ad is already running and something is wrong (not spending, cost rising, volume dropping, rejected) or they want to scale, the Skill reads the reports and shows a Diagnosis card: the symptom with its numbers, the most likely cause and why it ranks first, what was checked and found fine, one recommended action, and when to look again. It changes one variable at a time, confirms before anything that spends money, and reads the change back.

**5. A2A diagnosis: TikTok's own diagnosis agent inside the same card.** For standard auction campaigns (website, app, lead; not Smart+), the Skill hands the symptom to TikTok's own diagnosis agent (AOS) and brings back a root cause and recommendations based on that account's own recent trend. The result merges into the same Diagnosis card: AOS leads on the symptoms it covers, the report checklist still rules out balance, review and postback issues. AOS recommends only; the Skill still confirms every spending action. Smart+, GMV Max, TikTok Shop, Reach & Frequency and brand campaigns keep their card's own diagnosis order.

## How precedence works

Three layers, one rule each. The trunk (SKILL.md, routing.md, build.md, operate.md, guardrails.md) owns the conversation and the judgment. The strategy library owns every number and field setting and beats any number left elsewhere. The new-customer fallback fills silence only. Inside the Operations branch, AOS leads on the symptoms it covers; the flow, the guardrails and the live tool schema still win.

## Version history

| Version | Date | What the advertiser notices | Under the hood |
|---|---|---|---|
| v3.6 | 2026-12-17 | A one-line notice when a newer version of the Skill is published, with the GitHub link; in Claude Code it offers to run the plugin update | `VERSION` file; SKILL.md "Version: use the latest" (one fetch of the published VERSION on the first reply, silent when unavailable); README Install carries both MCP server URLs; ships inside tt-ads-assistant 0.4.2; [CHANGELOG](CHANGELOG.md#v36-2026-12-17-version-check) |
| v3.5 | 2026-12-10 | TikTok Shop sellers who ask for Video, Product or LIVE Shopping Ads are told those were retired in July 2025 and are taken to GMV Max instead; nothing tries to build them | `ads-products/shop-ads-manual.md` deleted; Card 1 row replaced, header and don'ts updated; SKILL.md file list, operate-aos.md scope and glossary follow; open-loop catalog ads untouched; shipped inside tt-ads-assistant 0.4.1; [CHANGELOG](CHANGELOG.md#v35-2026-12-10-manual-shop-ads-removed) |
| v3.4 | 2026-12-10 | Lead-generation advertisers can export their leads from the US and Europe, with the storage region confirmed first and counts shown by default | Lead export rewritten in `ads-products/lead-gen.md` around the TikTok Ads leads MCP (lead_region on the download task, page_field_get, form libraries); Operations row, Card 6 hooks, guardrail on lead data; shipped inside tt-ads-assistant 0.4.0; [CHANGELOG](CHANGELOG.md#v34-2026-12-10-lead-export-by-region) |
| v3.3 | 2026-12-09 | The payment card appears even when the login lacks finance permission, with a plain sentence on who can set up payment; the expired Q4 Traffic incentive is gone; the Skill now triggers reliably on diagnosis phrases | Payment card rules rewritten from what the tool returns; owner Business Center required for the card; frontmatter description shortened under the 1024-character limit and made strict YAML; internal notes removed; shipped inside the tt-ads-assistant plugin 0.3.1; [CHANGELOG](CHANGELOG.md#v33-2026-12-09-payment-card-release-cleanup) |
| v3.2 | 2026-12-07 | Learning-phase and scaling questions reach AOS with their own issue types once TikTok's tool accepts them; nothing changes for the advertiser until then | AOS draft update applied in `operate-aos.md`: seven issue types, two of them gated on the session's tool schema (the live tool still takes five); [CHANGELOG](CHANGELOG.md#v32-2026-12-07-aos-draft-update-seven-issue-types) |
| v3.1 | 2026-12-03 | Running standard auction ads get TikTok's own diagnosis in the card; app launch rules now apply in the first 30 days | AOS diagnosis module in its own file (`operate-aos.md`); "first activation" defined for App Promotion event optimization; [CHANGELOG](CHANGELOG.md#v31-2026-12-03-first-activation-defined-aos-diagnosis-agent-wired-in) |
| v3 | 2026-12-02 | Every number has a source label; Smart+ is the default first-launch route; brand newbies get regional budgets; new accounts that can't choose get a Traffic start | Best Practice playbook split verbatim into `strategies/`; routing audited twice; one source per number; [CHANGELOG](CHANGELOG.md#v3-2026-12-02-best-practice-playbook-wired-in-routing-audited-structure-consolidated) |
| v2 | 2026-11-23 | Fewer re-asked questions, clearer status words, drafts always created paused | 22 fixes after dogfooding on real accounts; Operations branch (reports → Diagnosis card → one action → confirm) |
| v1 | not recorded | From one sentence to a paused draft in nine Stages | 9-Stage conversation, 7 persona cards, ad product parameter files |

## Install

Put this folder (or its zip) wherever your AI client loads skills, keeping the folder name `tt-ads-launch-industry-best-practice-strategy`; it takes effect in a new session. The same folder is also packaged as the `tt-ads-assistant` plugin (github.com/tt-agentic-solutions/tt-ads-assistant), whose README has the per-client install steps.

Connect the TikTok Ads MCP in the same client (add it as a remote MCP server or connector by URL, then sign in with the TikTok for Business account that owns the ad accounts):

- TikTok Ads MCP: `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-flat`
- TikTok Ads leads MCP (only for exporting leads): `https://biz-api.tiktok.com/open_mcp/tt-ads-lead-multi-regions-mcp`

Prerequisite: the session has the TikTok Ads MCP connected (`https://business-api.tiktok.com/open_mcp/tt-ads-mcp-flat`, as a connector or a local server, either works) with an authorized, usable ad account. Exporting leads from ads that target the United States or Europe also needs the TikTok Ads leads MCP (`https://biz-api.tiktok.com/open_mcp/tt-ads-lead-multi-regions-mcp`), which the plugin includes; without it the Skill says those leads can't be exported here. If it isn't connected, the Skill points to the official connection guide and keeps planning. Creating a draft needs a payment method on the account; the Skill says so before it tries.

## Updates

- Which version you have: the `VERSION` file, or the line at the top of this README.
- Latest version and downloads: https://github.com/tt-agentic-solutions/tt-ads-assistant/releases/latest (the skill zip under Assets carries the skill version in its name).
- Claude Code (installed as the plugin): `claude plugin update tt-ads-assistant@tt-agentic-solutions`, then `/reload-plugins`; or `/plugin`, Installed tab, Update now. Auto-update for this marketplace is off by default and can be turned on under `/plugin`, Marketplaces tab.
- Other clients: download the latest zip from the link above and replace the folder.
- The Skill checks once per conversation and tells you when a newer version exists; it never updates files without your yes.

## Try it

> I just opened a TikTok Shop and want to run ads to sell. Where do I start?
> I have a Shopify store with the Pixel installed. Set up a conversion campaign for me, $50 a day.
> Lots of clicks but nobody buys. What should I do?
> We do study-abroad consulting and don't have a website. Can we collect forms on TikTok?
> Our app just launched and we want new users, $200 a day.
> I'm new to TikTok ads and I'm not sure what to run. My site is example.com.
> Why isn't this campaign spending?
> How is my account doing overall?

## Structure

- SKILL.md: the overarching rule (each reply fetches only what that reply will use), precedence, the 9-Stage overview, how to talk, Stages 0 and 1, and each branch's entry and return
- routing.md: Stages 2 to 5 (recognize the customer, check the account including stage facts, recommend with the strategy row, plan sheet) plus the recognition, cross-check and goal tables
- build.md: Stages 6 to 8 (creatives with the three-tier count rule, create draft with budget level and limits, go live, the MCP's UI cards)
- operate.md: the Operations branch (reports, Diagnosis card, one action, confirm)
- operate-aos.md: the AOS diagnosis agent inside the Operations branch (when it's a fixed step, when it's skipped, parameters, session handling, merge rules, scope); the only file with AOS field names
- guardrails.md: hard limits and execution rules
- glossary.md: terms and what to say to the advertiser
- persona-cards/: one per customer type, 7 in all (decision table, asset checklist with stage facts, first-launch steps, operations, Next-step triggers, which strategy files apply)
- ads-products/: 9 ad product parameter files (pre-checks, field names, read back, known pitfalls; values come from strategies/)
- strategies/: the Best Practice playbook (2026-12-02) split by product, the wiring (00-how-to-use.md, with the three "new" definitions), where to write settings (01), the country-to-region table, and the new-customer fallback
- CHANGELOG.md: maintainer-level record of every change

## Maintenance

- A new playbook edition: re-split it into `strategies/` (every file carries the edition date in its header) and update the date here and in `strategies/00-how-to-use.md`; numbers are never edited by hand inside a strategy file.
- Diagnosis agent (AOS) updates: edit the matching numbered section of `operate-aos.md` only; re-check its Section 3 against the tool schema in the session first.
