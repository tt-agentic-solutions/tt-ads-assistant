# New-customer fallback

Source: brand-newbie-ads-planner v1.0.2 (github.com/xuchuanpeng-lang/tiktok-ads-skills, commit dd8c3f2) and the merge decisions confirmed by PSO on 2026-11-24 ("Traffic is the fallback for every new customer; the main flow follows what the customer says they want"). Lowest precedence in this folder: the trunk decides the flow, the strategy files decide the numbers, this file only fills the gap below.

Positioning: **new-customer fallback rule**. In a new-customer conversation the main line follows what the advertiser expresses; when they cannot say what they want, fall back to Traffic. Nothing in this file overrides a strategy file: budgets, creative counts and durations for Traffic, Reach and Video Views come from brand-and-web-traffic-newbie.md, not from here.

## 1. When the fallback applies

All three must hold:

1. **Stage 2 recognized no card, or only Card 7.** That is routing.md's "Not enough" row (they named no business), its "Has a business but none of the three" row (a physical store or social account only), or a brand advertiser on Card 7. If Stage 2 recognized Card 1 to 6 (they said Shopify, app, forms, a shop), the fallback is off: "you decide" then means that card's default row, the one marked "if they only say 'run ads', ask along this row". Cards 2 and 3 have their own Traffic rows; those are only for customers who want sales or registrations but lack the events, never a fallback.
2. The advertiser meets the account-level newbie definition in brand-and-web-traffic-newbie.md (no Campaign of any type ever created AND lifetime actual cost = 0, both verified at Stage 3 with Card 7's "Check before planning" table, which is the table Stage 3 runs in this case; "pending" does not count as newbie). A customer who isn't new and still can't name a goal: look at what the account already runs (routing.md cross-check, Operations branch), don't fall back.
3. Stage 3 asked the goal question (routing.md Section 3) and the advertiser still cannot say what result they want ("I just want to run ads", "whatever works", "you decide").

If any of the three fails, the fallback is off.

## 2. What the fallback does, one question per message

The fallback needs up to two more answers (a URL; exposure vs viewing). The trunk allows one question per message and no question in the Stage 4 message, so the order is fixed:

1. Stage 3's message asked the goal. They answered "you decide" and the account is a verified newbie.
2. Next message, one question only: "Which page should the ads send people to? A website, a product page, a booking page; if you don't have one, just say so." A non-answer is not "no URL"; ask this once and wait. If they already gave a URL earlier in the conversation, don't ask: skip straight to step 3 with that URL (SKILL.md: never re-ask what they've said).
3. **They give a URL**: go to Stage 4 with Card 7's Traffic row (ads-products/web-traffic.md, Clicks for a first campaign, Maximum Delivery). Budget, creatives and duration from brand-and-web-traffic-newbie.md (regional band, ≥6 creatives including ≥2 images, ≥14 days). "Why this one": "You're new, you have a page to send people to, and Traffic is the lowest-threshold way to learn what gets people to visit." Add the incentive sentence from strategies/program-2026q4-traffic-incentive.md only while it is valid. The Stage 4 message ends with its "Next step" line, no question.
4. **They have no URL**: one more message, one question: "Would you rather more people see it, or more people watch it through?" Then Stage 4: Reach (frequency cap) for "see it", Video Views for "watch it through", settings from brand-and-web-traffic-newbie.md. If they shrug again, take Reach and say why in one sentence.
5. Always Card 7's rows and wording, whatever the Stage 2 outcome was; never open with a three-objective menu; never put the incentive in the first message; never apply the Traffic incentive to Reach or Video Views; never promise sales.

## 3. 2026 Q4 Traffic incentive

Dated program, kept in its own file so it can be deleted after 2027-01-10 without touching this rule: strategies/program-2026q4-traffic-incentive.md. It is mentioned at most twice per conversation (Stage 4 "Why this one" for Traffic, Stage 7 report), conditions only, never in the first message, never for Reach or Video Views.

## 4. Not taken from brand-newbie-ads-planner

Its budgets, creative counts and durations (superseded by the playbook, which carries the same regional bands with later confirmation), its English-by-default rule (the trunk follows the advertiser's language), its own 8-step workflow and MCP connection guide (the trunk's Stage 0 covers it; the official connection guide link is in SKILL.md Stage 0), and the Codex metadata file.
