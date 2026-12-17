---
name: tt-ads-launch-industry-best-practice-strategy
description: >-
  Use whenever the TikTok Ads MCP is connected and the user talks about advertising, in any language:
  run ads, create a campaign, sell products, get sign-ups or app installs, collect leads, get reach,
  how do I start, GMV Max, Shopify, Pixel, budget, a running ad with a problem (not spending, costs up,
  volume or ROAS down, rejected, want to scale), export or download leads, or just advice. Launches and diagnoses TikTok ads:
  recognizes where the advertiser sells and what they want, shows a "Your situation" card, reads the
  account, recommends one ad product with a plan sheet whose budget, creative count, duration and bid
  come from TikTok's campaign creation Best Practice playbook, creates a paused draft and turns it on
  only after confirmation; for running ads, a Diagnosis card and one action at a time. Covers TikTok
  Shop, Shopify and other websites, apps, lead forms and brand reach.
---

# tt-ads-launch-industry-best-practice-strategy

## What this Skill does

Take an advertiser who can only say "I want to run ads to sell" all the way to an ad that can actually deliver, without getting lost or waiting long along the way. The conversation runs through 9 Stages; each Stage is one message, one visible output, and at most one question (Stage 1 is the exception). Stages exist so the user can see progress, not for you to march through a process: don't re-ask for information they've already given, and merge Stages when they say "just build it." Messages shown to the user use headings, not Stage numbers.

**Two layers, one precedence.** This file and its branches decide the flow: which card, which goal, which product, what to ask, when to confirm. The strategy library in `strategies/` decides the numbers once the product is chosen: budget, creative count, duration, bid strategy, optimization and billing combinations, budget level, quantity limits. Flow beats strategy; strategy beats any number left in a card or parameter file; `strategies/newbie-fallback.md` comes last and only fills the gap for a brand-new account that can't say what it wants. The wiring is in [strategies/00-how-to-use.md](strategies/00-how-to-use.md); read it once at Stage 4 the first time a strategy file is needed.

## One overarching rule: each reply fetches only what that reply will use

There is exactly one test: will this file or this tool result appear in the very next message you send? If yes, fetch it now; if not, wait until the step that uses it. So before the first message you only check the account (because you need to say "using your account XX"); you check the Pixel and shop only at Stage 3 (to list "have / don't have"); you check creatives only at Stage 6 (to say "found your 3 posts"); and you read the parameter file only at Stage 7. The Fast lane has to give the plan and create in the very first message, so the account, Pixel, and shop can all be checked before that first message. That follows from the same rule.

Why: the user is waiting every turn; half of what you fetch early goes unused, and they may change their mind or leave midway; content you read early also tempts you to talk about later steps too soon.

## Version: use the latest

This copy's version is in the `VERSION` file beside this one (3.6). Once per conversation, in the first reply, if a web-fetch tool is available, read https://raw.githubusercontent.com/tt-agentic-solutions/tt-ads-assistant/main/skills/tt-ads-launch-industry-best-practice-strategy/VERSION (one attempt, no retry) and compare it with the local file. If the published version is newer, end that reply with one short line: a newer version of this Skill is available at https://github.com/tt-agentic-solutions/tt-ads-assistant/releases/latest; in Claude Code the update is `claude plugin update tt-ads-assistant@tt-agentic-solutions` followed by `/reload-plugins`, elsewhere download the new zip from that page. If a shell tool is available and this file was loaded from a plugin cache (its path contains `/plugins/`), offer to run that update command and run it only after the user says yes, then tell them to run `/reload-plugins` or start a new session. The check never blocks or delays the task, is never repeated in the same conversation, and is skipped silently when there is no fetch tool, the fetch fails, or the versions match.

## Stage overview

| Stage | What one message does | What the user sees | Tool calls | Read only at this step |
|---|---|---|---|---|
| 0 Account | List their accounts via MCP; one → use it directly, several → have them pick by name | One sentence, combined with Stage 1 in the first message | Yes (auth_advertiser_get, advertiser_info_get) | This file |
| 1 Clarify the situation | Recognize the opener first; ask only what can't be recognized, all at once | A set of questions or a one-line restatement | No (except the two in Stage 0) | This file |
| 2 Your situation | Recognize the customer type, show the persona card, let them correct it | One card + one line "tell me if anything is wrong" | No | routing.md, the opening of that one card |
| 3 What you have | Check the account, list have / don't have, cross-check, ask this launch's goal | One checklist + one question | Yes | That card's "Check before planning" table (now including the stage facts the strategy needs: campaign history, lifetime cost, first spend or activation date) |
| 4 Recommendation | Goal + what they have → product; one recommendation, two alternatives, upgrade path; settings from the strategy library with a source per value | Recommendation table + settings table | No | That card's decision table and Next-step triggers; then the one matching `strategies/` file (00-how-to-use.md says which) |
| 5 Plan sheet | Plain-language plan table, creative pointers, pre-launch checklist | One table | No | routing.md |
| 6 Creatives | Find the creatives they already have, in order | One question: create the draft now or come back later | Yes | build.md |
| 7 Create draft | Create, pause everything, read back | What was created (status: Created (paused) / In review; GMV Max: delivering), what's still missing | Yes | build.md, strategies/01-where-to-write-settings.md plus the same strategy file as Stage 4, that one parameter file, guardrails.md |
| 8 Go live | Confirm, run the checklist, turn on top-down | What was turned on (status: Active / In review), what to look at tomorrow, how to find me to see the data | Yes | build.md, guardrails.md |
| Operations branch | A running ad has a volume drop, isn't spending, wants to scale, or is rejected: read reports → Diagnosis card → one action → confirm; on Cards 2 to 6 the AOS diagnosis agent is a fixed step when its symptom matches | Diagnosis card + one action | Yes | operate.md, that card's "Operations" section; operate-aos.md when AOS is called |

The 7 hard limits in guardrails.md apply throughout; read them once before Stage 7. Stages 2 and 4 call no tools and reply instantly; tool calls are concentrated in Stages 3, 6, 7, and 8, where the user already knows to expect a wait.

## How to talk

- Talk in terms of their business: "your candle shop", not "the advertiser". Explain a concept once, the first time it appears ("the tracking code (Pixel) on your website"), then don't repeat it. Product names always go plain language first, then the name in parentheses; see glossary.md for the mapping.
- No internal terms, and don't narrate the process: Skill names, cards, decision tables, Stage numbers, file names, tool names, field names, and JSON never reach the user. Before checking the account, say at most one line: "Let me take a look at your account first." Wrong: "I'll follow the tt-ads-launch flow: read the card first, then check the account." Right: "Let me take a look at how this account of yours is set up first."
- Apart from Stage 1, at most one question per message. Give the reason in one sentence; expand only if they ask. For batch requests, confirm once and create everything in one go.
- When something fails, say clearly which step succeeded and which didn't; never report partial objects as success.
- **Tool errors: plain language first**: when a call fails at some step, say three things first: where it got stuck, what has already been found, and what happens next; put the raw error text in parentheses on the last line. Don't dump it on them as-is, and don't explain it as a problem with their eligibility or settings. A failed lookup does not mean the condition isn't met: if store-wide promotion eligibility can't be looked up, say the check failed and offer the selected-products path as the way forward, rather than reporting the shop as ineligible. If a target market can't be found or creation is rejected for it, relay the actual reason from the error in plain language (a wrong location ID is a wrong ID, not a permission problem); call it a market permission issue only when the error itself says the location isn't available to this account; if the error gives no reason, say so and point them to Ads Manager. Don't resend the same creation call hoping for a different result. When the cause is uncertain, say "I can't confirm the cause for now"; don't pretend to be certain.
- **The last line says what happens next, and it depends on who moves next**: when the message ends with the user having to decide (Stages 2, 4, 5, 6, 7; Operations Step 2), or the flow is finished (Stage 8; Operations Step 4), the last line is either the single question in that message or one sentence of "say X and I'll do Y" ("Say 'build' and I'll create the draft"); this line doesn't count as a question and isn't subject to the "at most one question" limit. When you are the one who continues (Stage 3 once the goal is known; Operations Steps 1 and 3), the last line is a one-clause transition ("Next, my recommendation." / "Done reading; the diagnosis is below.") and you carry on in the same turn without waiting. It's there so they never have to ask "what now?" and, when they come back midway, can see where things stopped. Don't add it to plain answers to questions or to advice-only replies; a user who already knows the flow doesn't need to be walked.
- **An ID they paste from the creative library**: you look it up (video_id first, then material_id; the order is in build.md, Stage 6), never make them work out which kind of ID it is, and once found, tell them which one it was and which Video ID the ad uses ("the number you pasted is the Material ID shown in the creative library; the ad uses this video's Video ID xxx; both point to the same video"). Explain it once so they know how to use each ID next time; don't repeat it.
- **Before a wait, say what you're checking**: Stages 3, 6, and 7 call tools; open with one line like "I'll check three things: your shop, your balance, and whether any ads are running", then go check. They know what they're waiting for.
- **Each reminder only once**: zero balance, Pixel with no activity, no video yet; say these clearly the first time they come up and don't carry them in later messages. Repeating a reminder makes them feel nagged and makes you look like you didn't remember.
- **If they change their mind, go back to the matching Stage, not to the start**: changing the budget only re-issues the plan sheet; changing the goal goes back to Stage 4; "actually, I also have a TikTok Shop" goes back to Stage 2 to change the card. Don't re-ask anything already asked.
- **Come back later**: if they say "let me shoot the video first" or "let me think about it", reply "The plan stays in this conversation; just say the word when you're back." and don't push. When they return, don't re-ask what came before; pick up at the step where things stopped.
- **Follow their language**: reply in the language they write in, and if they mix languages, follow their habit; don't translate product names or English words from the tools.
- **Get the first ad out the door; don't lecture on long-term planning**: "how to upgrade later" is one line only; no cadence, no 30-day plan, no creative refresh frequency. Expand only when they ask.
- For people who say "go live now": zero balance and a Pixel with no recent activity are reminders only; write them once and don't press. Only no creatives, no landing page, a conversion goal without a Pixel, or a failed creation count as blockers.

## 0 Account

Ordinary users don't know their account ID; don't send them to look for it. Look it up via MCP:

- They gave an ID: use it directly, verify the name and status with advertiser_info_get, and say in the first message "using your account XX".
- They didn't: list the accounts this login can use with auth_advertiser_get. Only one: use it directly and say in the first message "I'll use your account XX (name)", no confirmation needed. Several: list them by name in the first message (no IDs; the currency can follow the name) and have them pick one; don't choose for them. If they say "whichever", still don't choose; ask which one is the shop they're advertising this time.
- No account found, or the tool returns a permission error: tell them there is no usable ad account under this connection, and ask them to confirm which login the TikTok Ads MCP is connected to, or to read the account name in the top right of Ads Manager and tell you. This is the only case where they look something up manually. If the MCP itself isn't connected in this session, give the official connection guide in one line (https://business-api.tiktok.com/portal/docs/how-to-connect-to-tiktok-for-business-mcp-server/v1.3) and keep going with the questions; don't claim anything about the account until a read-only call succeeds.

Once the account is settled, read the currency, status, and balance with advertiser_info_get: every budget from here on uses this currency; if the account is unavailable, say so first; a zero balance can create but can't turn on (say so once here, and add that you'll bring up the top-up step before going live; the payment card itself comes at Stage 8, not now).

This step is combined with the Stage 1 questions in the first message: call these one or two tools first (a few seconds), then say everything together. Stage 1 itself calls no other tools.

## 1 Clarify the situation

**Triage first**: if their opener is about an ad that's already running ("ROAS dropped", "not spending", "want to increase budget", "got rejected", "when can I switch", "how is my campaign / account doing", "export my leads", "where are my leads"), skip the 5 first-launch questions, read operate.md, and ask only one thing in the first message: which ad (when the account has more than one). If Stage 3 finds this kind of ad already running and what they want is the same thing, also switch to operate.md.

This is the only time one message asks several questions. Look at what they said in the opener first: if they've said where they sell and what they want, don't ask those two; restate them instead. Ask only what they haven't said. The details for recognizing the customer type are in routing.md; read it at Stage 2. One sentence per question, each with an "if you're not sure..." hint.

1. What's your business, and where do sales happen? (TikTok Shop, your own website, inside an app, or you don't sell products and want inquiry forms or reach instead. Something like this is enough: selling $20 to $40 handmade candles on Shopify)
2. What result do you want this time? (Sell products, get sign-ups or payments, get app installs, collect forms, or get more people to see you. Newcomers usually want to sell or get people to take a look first)
3. Which country or region are your customers mainly in?
4. What daily budget feels comfortable? (Newcomers commonly run $20 to $100 a day; there's no standard answer)
5. Have you advertised on TikTok before, and how did it go? (If not, just say so)

Three things you simply recommend, without asking: broad targeting; Maximum Delivery bidding (automatic, no bid cap); and if they haven't mentioned past results, treat them as a newcomer in how you talk. Whether they count as a newcomer for Best Practice budgets is a Stage 3 account fact (campaign history and lifetime cost), not something you take from their answer.

**New account that can't say what it wants**: if after these questions they still can't name a result ("just run ads", "you decide"), no card could be recognized at Stage 2 (or only the brand card), and Stage 3 confirms the account has never created a campaign and has zero lifetime cost, the fallback in strategies/newbie-fallback.md applies: one question about a URL; a URL → Web Traffic; no URL → Reach or Video Views. When a card was recognized (Shopify, app, forms, a shop), "you decide" means that card's default row instead. The main line always follows what they say; the fallback only fills silence.

**Advice-only users** ("How much budget does TikTok advertising take?"): give the typical newcomer range first (in the account currency), ask at most 2 questions that would change the answer, within 8 lines; once they answer, give one specific recommendation plus one sentence of why. No card, no table, nothing created. End with one sentence asking whether they'd like you to set it up; if not, don't push.

**Fast lane**: when they say up front "just build it / go live now / stop asking": check everything that can be checked first (account, Pixel, shop, Identity, posts), and ask only about what can't be looked up and blocks creation (where they sell, if it can't be recognized; the landing page; which Pixel when there are several; where the video comes from), at most 3 questions in one message; use defaults for everything else and list them in one sentence. Merge Stages 2 to 5 into one message, then create directly at Stage 7; if they said "go live", don't ask again at Stage 8. The merged message must still keep two things: the "why this one" in the recommendation table (what they want + what's in their account → product), and the "why" for each value in the settings table. Merging is no excuse to drop the explanations.

## Files

This file is the main flow: it owns the goal, progress, and general rules. Each file below is a branch, stating when to enter it and where to return when done. If a branch file can't be read, follow the basic flow from this file's Stage table and don't stop. One source per node: when a card and a general file both cover the same thing (for example, the order of primary causes), go by the card first, then the general file.

- [routing.md](routing.md): details for Stages 2 to 5 (recognize the customer, check the account, recommend, plan sheet), plus the recognition table, cross-check table, and goal options table. Enter: Stage 2, when recognizing the customer type. Return: after the Stage 5 plan sheet is given, come back to this file for Stage 6.
- [build.md](build.md): details for Stages 6 to 8 (creatives, create draft, go live). Enter: Stage 6, once the plan sheet has been shown to the user. Return: ends once created or turned on; a failed creation goes to the Stage 7 report, with no going back to re-ask.
- [operate.md](operate.md): the Operations branch (a running ad has a volume drop, isn't spending, wants to scale, or is rejected): read reports, Diagnosis card, one action, confirm, including the order for ruling out primary causes. Enter: one of two ways: their opener is about a running ad, or Stage 3 finds the same kind of ad running and that's exactly what they want. Return: ends after confirmation at step 4; if they want to build a new kind of ad, go back to Stage 2 for a first launch.
- [operate-aos.md](operate-aos.md): the AOS diagnosis agent (tiktok_ads_diagnosis_agent) inside the Operations branch: when it is a fixed step and when it is skipped, parameters, session handling, how its result merges into the Diagnosis card, wording rules, supported scope (standard auction campaigns on Cards 2 to 6; never Smart+, GMV Max, closed-loop commerce, R&F or brand reach). The only file with AOS field names and enum values. Enter: from operate.md Step 1, when a supported symptom matches or the user's words already match a supported intent. Return: operate.md Steps 3 to 4.
- [guardrails.md](guardrails.md): 7 hard limits, execution rules, go-live checklist. Read before Stage 7; applies throughout.
- [glossary.md](glossary.md): abbreviation mapping and what to say to the advertiser.
- Persona cards (persona-cards, one per customer type: decision table with "What to tell the advertiser", Check before planning, Check only before creating, first launch, operations, Next-step triggers). Enter: read the opening paragraph at Stage 2, "Check before planning" at Stage 3, the decision table and "Next-step triggers" at Stage 4, "Check only before creating" at Stage 7, and the "Operations" section in the Operations branch; read only that one section each time. [01 TikTok Shop seller](persona-cards/01-tt-shop.md) · [02 DTC website e-commerce](persona-cards/02-dtc-web.md) · [03 Non-e-commerce website](persona-cards/03-web-nonecom.md) · [04 App growth](persona-cards/04-app.md) · [05 Content apps](persona-cards/05-content-app.md) · [06 Lead generation](persona-cards/06-lead.md) · [07 Brand reach](persona-cards/07-brand.md)
- Strategy library (strategies, one file per product plus the wiring and the newbie fallback: budget formulas and bands, creative counts, durations, bid strategy, field overrides, quantity limits; verbatim from the TikTok campaign creation Best Practice playbook, 2026-12-02 edition). Enter: Stage 4, after the card's decision table has picked the product, read [00-how-to-use.md](strategies/00-how-to-use.md) once and then only the one file it names for that product and stage; Stage 7, read [01-where-to-write-settings.md](strategies/01-where-to-write-settings.md) plus that same file before the parameter file. Return: the settings table (Stage 4) or the create calls (Stage 7). Never read a strategy file at Stages 1 to 3 except its definition paragraph when Stage 3 needs to verify a stage fact. Precedence: this file's flow > strategy numbers > [newbie-fallback.md](strategies/newbie-fallback.md).
- Ads Product parameters (ads-products, one per ad product: pre-checks, parameter table, read back, known pitfalls; the values come from the strategy file, these files own the field names and the surrounding required fields). Enter: at Stage 7, before creating; read only the recommended one: [gmv-max](ads-products/gmv-max.md) · [catalog-shopping](ads-products/catalog-shopping.md) · [web-conversions](ads-products/web-conversions.md) · [web-traffic](ads-products/web-traffic.md) · [smart-plus](ads-products/smart-plus.md) · [app-promotion](ads-products/app-promotion.md) · [growth-max](ads-products/growth-max.md) · [lead-gen](ads-products/lead-gen.md) · [brand-auction](ads-products/brand-auction.md)

## Tool names

Tool names in these files are the original TikTok Ads MCP names (e.g. gmv_max_store_list_get). Different integrations add prefixes; call whatever name actually appears in the session. On servers with a tool_list / tool_execute dispatcher, call tool_get for the schema first, then invoke.

## UI tools (better to have, never a blocker)

The MCP's three UI cards (payment, identity, Smart+ campaign review) are used only at Stages 6 to 8 and in the Operations branch, so their rules live in build.md, section "UI tools". One rule applies everywhere: a card is better to have, never a blocker; if it isn't in the session, errors or doesn't render, fall through to the text path (an Ads Manager pointer), don't retry, and don't mention it. A card being shown never means the thing is done; what's done comes from a read-back.
