# AOS diagnosis: tiktok_ads_diagnosis_agent

Source: "AOS Diagnosis: tiktok_ads_diagnosis_agent (Skill section draft)", by the AOS owner, read 2026-12-03, draft update of 2026-12-07 applied (seven issue types: a mapping condition on creative_fatigue, and learning_phase_optimization and potential_ads as named types), rewritten onto the field names of the tool schema in the session. Section numbers follow that draft so a draft update maps onto one section here. This is the only file that carries AOS field names, enum values, scope and session rules; other files point here by name.

Read this file only from the Operations branch (operate.md), when either entry path in Section 1 fires. Return: after the Diagnosis card and any follow-up action, continue operate.md Steps 3 to 4; if they want to create a new kind of ad, go back to Stage 2 in SKILL.md.

**Precedence**: the flow belongs to operate.md (four steps, one action, confirmation, read-back) and guardrails.md; a result from AOS never adds a step or skips a confirmation. For the symptoms AOS covers, its root cause and recommendation are the primary conclusion and the report-side checklist only corroborates; for everything else the operate.md order stands. Field names and enum values below follow the tool schema in the session; if the schema differs from this file, the schema wins. In particular, an issue_type value is sent only when the enum in the session's schema lists it (Section 3 says which rows this gates).

**Scope**: standard auction campaigns on Cards 2 to 6 (website sales, website registrations or payments, app, content app, leads). Not Card 1 (GMV Max and manual Shop Ads are closed-loop commerce) and not Card 7 (R&F and brand reach). **Smart+ objects are not covered** (confirmed by the AOS owner, 2026-12-04): AOS does answer for a Smart+ campaign, but the answer is not a supported diagnosis, and its creative-level findings cannot be checked through the Smart+ get tools; a Smart+ object follows operate.md's own order without AOS, and the Skill never sends one. Decide by the object, not only by the card: an object read back through campaign_get with campaign_automation_type MANUAL is in scope; UPGRADED_SMART_PLUS or SMART_PLUS (anything smart_plus_campaign_get returns) is out, like anything from gmv_max_campaign_get. Account-level summary only when the account runs standard auction campaigns. If AOS answers "outside supported scope", say so in plain words and continue the card's own Operations order; don't retry.

## 1. When to call AOS (fixed step, not optional)

Two entry paths; both use the same parameters (Section 3), exclusions (Section 2), merge rules (Section 5), Diagnosis card, action boundary and fallback. This file decides the call; don't leave it to the hosting agent's tool choice.

- **Path A, report-driven** (the usual one): after operate.md Step 1 has read the reports, when a supported symptom in the table matches, call AOS as the fixed next step, still inside the same turn as Steps 1 and 2. The message carries the object the report identified, the issue type, the report's symptom and the user's original words. No match → continue the operate.md checklist; no AOS call.
- **Path B, query-driven**: when the user's own words already match a supported intent (examples below), call AOS right away, before the report read, with the original query only and no report symptom. Path B needs a named object: if the user hasn't said which campaign or ad group and the account runs more than 3, locate it first with operate.md's rule (list, have them point to one) and then go in through Path A; the exception is a question about the account as a whole ("how is my account doing"), which goes to AOS at advertiser level at once. For items AOS doesn't cover (balance, review, postback, audience size), still pull the operate.md Step 1 checklist before concluding; never rely on AOS alone.

| Matched condition (from the Step 1 report or the user's words) | ctx.issue_type | Supported object |
|---|---|---|
| Not spending, no delivery, no impressions, hard blocker; active but spends nothing | NO_SPENDING | advertiser / campaign / ad group |
| Spending but low, low budget utilization, spending drop | LOW_SPENDING | advertiser / campaign / ad group |
| High CPA, CPA spike, cost per conversion rising, conversion efficiency dropping | HIGH_CPA | advertiser / campaign / ad group |
| Creative fatigue, declining creative performance, ad group creatives fading. Map here only when the primary cause points to the creatives (CTR falling while spend and audience are unchanged) or the user asks about creative fatigue outright; a cost or spend symptom with a creative guess attached stays on its HIGH_CPA or LOW_SPENDING row | CREATIVE_FATIGUE | ad group |
| Ad group still in the learning phase; explore-efficiency or delivery-stability concern; best practice such as adding new video creatives | LEARNING_PHASE_OPTIMIZATION, schema-gated (Section 3): omit issue_type while the session schema doesn't list it | ad group |
| Ad group stable with scaling potential; budget-increase readiness, blockers to fix first, suggested budget level | POTENTIAL_ADS, schema-gated (Section 3): omit issue_type while the session schema doesn't list it | ad group |
| Account summary: "how is my campaign / account doing overall"; AOS aggregates key issues and affected ad groups, then deep-dives on request | omit; AOS recognizes it from the message | advertiser only |
| Unclear: campaign or ad group located, symptom matches none of the rows above | UNCLEAR_DIAGNOSIS | campaign / ad group |

Supported intents overall: account-level summary before an ad-group deep dive; advertiser / campaign / ad group performance diagnosis; learning-phase best practice; budget-scaling readiness; explain a performance change; find the root cause; get optimization recommendations; multi-turn follow-ups (more explanation, another time range, another benchmark, a corrected object).

Trigger examples (meaning, not a keyword list; other languages by meaning too): "Why isn't this campaign spending?", "My ad group isn't delivering", "Why did my spend suddenly drop?", "CPA is above my target, how do I fix this?", "Is this ad group's creative fatiguing?", "What should this ad group do in the learning phase?", "Can this ad group take more budget?", "How's my campaign going overall?"

**Fixed invocation text**: once the object and issue type are known (Path A: from the report; Path B: from the query), compose the message as a plain question followed by the ID with its type label written out: "{question in the user's terms} campaign id: {id}" (or "adgroup id: {id}" for an ad group, "adv id: {id}" for an account-level summary), then append "Report symptom: …" when there is one (Path A) and "User's words: …" unparaphrased (both paths). The type label in the text is required: AOS reads the object from the message, not only from ctx, and without it answers status AUTH_FAILED with "Please specify ID type and ask again" (verified 2026-12-04; that status is a message-format error, not a permission error). If that answer comes back anyway, fix the label once and resend with the same session_id; that is the only retry (Section 6). Field rules are in Section 3.

## 2. When NOT to call AOS

- Pure data lookup, ranking or comparison (impressions only, "which creatives converted best", spend / CPM / CTR pulls) → the reporting tools in operate.md Step 1.
- Generic CTR / CVR process-metric questions that can't be turned into a supported outcome diagnosis.
- GMV Max campaigns, closed-loop commerce (Card 1), Reach & Frequency and brand reach (Card 7) → the card's own Operations order; skip AOS. Smart+ campaigns, ad groups and ads → the same; AOS does not cover Smart+ (see Scope).
- Creative generation, campaign editing, budget or bid execution, billing or top-up, tax, policy appeal, product introduction, any non-TikTok Ads question → the matching branch or tool; AOS does none of these.
- Anything that would expose internal attribution fields, internal system root causes, model or ranking details, or sensitive benchmark values.
- Routing is one-way: reporting and get tools may lead into AOS; AOS never routes back into data-pull tools.

## 3. Fill the parameters before the call

| Parameter | Rule | Where the value comes from |
|---|---|---|
| ctx.advertiser_id | Required on every call. With only this ID, AOS runs an account-level diagnosis | The account settled at Stage 0; don't ask again |
| ctx.campaign_id | Optional; send it when the question is about one campaign | The campaign the Step 1 report identified (Path A) or the user named (Path B) |
| ctx.adgroup_id | Optional; send it for an ad-group-level diagnosis | The ad group identified; an ID the user pasted is read back before use (SKILL.md ID rule) |
| ctx.issue_date | YYYY-MM-DD in the account time zone. Leave it out unless the user named a date; absent means the latest available diagnostic day. A custom time range is pending on the AOS side (draft, 2026-12-07): a range in the user's words goes into the message text, not into ctx | Only from the user's words |
| ctx.issue_type | Seven values in the draft (2026-12-07): NO_SPENDING, LOW_SPENDING, HIGH_CPA, CREATIVE_FATIGUE, LEARNING_PHASE_OPTIMIZATION, POTENTIAL_ADS, UNCLEAR_DIAGNOSIS, mapped from the Section 1 table (the draft writes them lowercase; the tool takes uppercase). Before the call, read the enum in the session's tool schema and send only a value it lists. LEARNING_PHASE_OPTIMIZATION and POTENTIAL_ADS were in the draft but not in the live schema on 2026-12-07, and sending one returned status PARAMETER_INVALID "ctx.issue_type is invalid" (verified on a real ad group), so for those two rows omit issue_type and let AOS recognize the intent from the message until the schema lists them. UNCLEAR_DIAGNOSIS only for a located campaign or ad group whose symptom matches none of the named rows; omit it for the account summary. Omitted means UNCLEAR_DIAGNOSIS on the tool side | Section 1 mapping, gated by the session schema |
| messages[].content | Only the latest turn, at most 2000 characters: the question, then "campaign id: {id}" / "adgroup id: {id}" / "adv id: {id}" (the type label must be in the text, see Section 1), then "Report symptom: …" when there is one, then "User's words: …" unparaphrased. The schema has no role field | Path A: report symptom plus the user's words; Path B: the user's words only |
| session_id | Always send one, at most 32 characters, generated and owned by this Skill (the schema marks it optional; this Skill treats it as required so follow-ups keep their context). Rules in Section 4 | Generated per Section 4 |

Object limit per call: fewer than 5 named advertiser / campaign / ad group objects in total, so the response stays within the tool's bound. More in scope → diagnose the one the user named first and list the rest only after that diagnosis closes (same spirit as operate.md: more than 3 running, have them point to one).

Not sent: there is no user_id, profile, model_name, source, extra_params, history_messages or logid in the session schema; don't invent them. Multi-turn context lives in session_id, not in re-pasted history.

## 4. Session and turn handling (the tool keeps no state for you)

- Stateless between calls: this Skill owns the session_id.
- First diagnosis in a conversation → generate a new session_id (any string up to 32 characters, for example the advertiser ID plus a short timestamp).
- Every follow-up on the same diagnosis (same advertiser, campaign or ad group, same issue: more suggestions, more explanation, another period, another benchmark, correcting a detail of the object) → reuse the same session_id.
- New session_id when the user switches advertiser or object, asks an unrelated question, or starts a fresh diagnosis after the previous one closed. Never reuse across those.

## 5. Merge the AOS result into the Diagnosis card

Keep the operate.md Step 2 card: Symptom, Most likely cause, What was ruled out, Recommended action, When to check results.

- **Symptom**: the condition identified from the Step 1 report and the AOS analysis, with the numbers; the user's own words may be quoted in one clause but don't replace the identified condition.
- **Most likely cause**: merge at the conclusion level. For items AOS covers, take its root cause with its evidence; for items it doesn't cover (balance, review status, postback, audience size), keep the report-side evidence from Step 1. Still one primary cause and one sentence on why it ranks first.
- **What AOS returns**: a Markdown final_output with object basics, Issue Type, explanation, diagnostic analysis, prioritized recommendations and structured suggestion fields (Suggestion Type, Rank, Parameters, CTA Name, CTA Flow, Effect Estimate); follow-up questions when intent, object or time range is insufficient. Map these onto the card; fields AOS doesn't cover stay with the report checklist.
- **Comparison basis**: AOS judges against this advertiser's own recent trend (CPA rise, spend drop, CTR decline, billing ratio). Relay the own-account figures it cites as the evidence. When AOS itself adds a benchmark ("below the industry benchmark", "BAU CPA for your segment is about …"), relay it as AOS states it, labelled as TikTok's reference; the Skill adds no benchmark of its own and never presents the account's own trend as a market figure (owner's decision 2026-12-04: AOS's benchmark figures may be shown).
- **Authority**: for covered issues, AOS's cause and recommendation are primary; the report-side checklist corroborates or records what was ruled out. Uncovered issues follow operate.md's order.
- **When AOS and the read-back disagree**: AOS may describe an object state (rejected, creative off, paused) that the MCP read-back (smart_plus_ad_get, smart_plus_adgroup_get, adgroup_get, ad_get) shows differently (in review, enabled). Put both in the card in one sentence each, say which tool said what, and let what the advertiser sees in Ads Manager decide; never pick one silently, and never execute an action on the conflicting item until the advertiser has confirmed the state. When the read-back has no field for the state AOS names (a creative-level state the get tools don't expose), write "the account tools can't see this item; check it in Ads Manager" rather than calling it a disagreement.
- **What was ruled out**: the report-side checklist items found clean in Step 1.
- **Recommended action**: hand AOS's suggestion to operate.md Step 3. AOS recommends only and writes nothing. One variable per change; spending actions (budget, bid, enabling, top-up) need explicit confirmation; read back after the change (guardrails.md). Scaling: AOS says whether the ad group is ready; the size of the step still follows guardrails.md (no more than 30% per change, 2 days apart). Creative fatigue: the action is to refresh or replace creatives through the Step 3 "Rotate creatives" row; this flow doesn't route into creative testing. An automated rule AOS recommends goes through the Step 3 "Set an automated rule" row: confirm condition, threshold, window and action first, since the rule can pause or cut budget by itself.

## 6. Output wording and evidence to keep

- Keep AOS's reasoning; its evidence is the advertiser's own-account trend (the cited CPA, spend or CTR change), not an industry benchmark. Say plainly what baseline changed and how the conclusion follows; never present an own-account comparison as a market benchmark.
- Keep it concise, control the wording. Never surface internal attribution fields, model or ranking details, or internal system causes. Benchmark figures AOS writes into its answer are not in that list: pass them on as AOS gives them (Section 5).
- Drop AOS's process sentences before relaying: lines about what it is doing or what it could not fetch ("Now let me produce the final output", "The backend is temporarily unavailable for fresh data, but …"). Start from the first substantive finding; nothing in those lines is a result.
- The first round gives the root cause directly; the advertiser never has to use a fixed sentence pattern to get depth.
- AOS often ends its answer with a question of its own ("want me to expand on the other suggestions?"). Don't forward it: the message keeps the trunk's one question and its own "Next step" line (SKILL.md "How to talk").
- State the diagnosis status in plain words, one of three: outside supported scope, recommendation available, no recommendation. Never claim a clean bill of health the data doesn't support.
- No usable result → continue with the report-side diagnosis and the existing flow; don't retry the call on your own. Two exceptions, each resent once with the same session_id: the ID-type message error in Section 1 (fix the label) and status PARAMETER_INVALID "ctx.issue_type is invalid" (drop issue_type; the schema has moved and Section 3 needs re-checking).

## 7. Current supported scope (frozen here until the draft changes)

- Products: non-GMV Max advertiser / campaign / ad group diagnosis only: performance issues, learning-phase best practice, budget-scaling readiness. Open-loop e-commerce (Card 2) is supported on its symptoms; GMV Max, closed-loop commerce, R&F and brand reach follow their own cards. Smart+ is not covered (AOS owner, 2026-12-04); this Skill calls AOS on standard campaigns only.
- Level: advertiser, campaign, ad group (ctx.adgroup_id). Single ad or creative level is not supported; creative fatigue is detected at the creative level and reported at the ad group level.
- Issue types: seven in the draft, five in the live schema as of 2026-12-07 (LEARNING_PHASE_OPTIMIZATION and POTENTIAL_ADS not yet accepted); the Section 3 gate decides per session. When the schema gains them, only the two "schema-gated" notes in Section 1 and the Section 3 row change.
- Time: the tool defaults to its latest available diagnostic day when no date is sent; the draft describes the analysis window as the latest 7 days.
- Turns: follow-ups in the same diagnosis share the session_id; a new diagnosis starts a new one.
- Tool name: the original TikTok Ads MCP name; integrations add prefixes, so call whatever name appears in the session (SKILL.md "Tool names").
