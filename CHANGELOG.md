# Changelog

All notable changes to this plugin. Versions follow `plugin.json`; each version is a git tag (`v0.2.0`) and a GitHub Release.

## 0.4.2 - 2026-12-17

Bundled skill v3.6: a `VERSION` file and a once-per-conversation check against the published copy on GitHub; when a newer version exists the skill says so in one line with https://github.com/tt-agentic-solutions/tt-ads-assistant/releases/latest and, in Claude Code, offers to run `claude plugin update tt-ads-assistant@tt-agentic-solutions` after the user's yes. README gains an "Updates" section (update command, in-session path, auto-update toggle for this marketplace, other clients) and the skill README lists both MCP server URLs for clients that add servers by URL. Plugin README's install section now covers claude.ai and other AI clients through the GitHub link.

## 0.4.1 - 2026-12-10

Bundled skill v3.5: the manual TikTok Shop ad types (Video, Product and LIVE Shopping Ads) are removed from the TikTok Shop card, since GMV Max has been the only Shop Ads type since July 2025. An advertiser who asks for them by name is told so and taken to GMV Max with selected products and an ROI target. Open-loop catalog ads for websites are unchanged. No plugin or connector changes.

## 0.4.0 - 2026-12-10

Second connector: `tiktok-ads-leads`, the TikTok Ads leads MCP server (`tt-ads-lead-multi-regions-mcp`). It carries the lead download tools with a `lead_region` parameter (us / eu / other), so Instant Form leads from ads targeting the United States and Europe can be exported; the first connector's version of those tools returns only leads from other regions. The bundled skill is v3.4.

Skill changes (details in the skill's own CHANGELOG.md):

- Lead export rewritten as a procedure: region decided from the ad group's locations and confirmed with the user, one task per region, same region for create, poll and download, zero rows in one region is not "no leads", Admin-only.
- Operations row, triage phrases and description for "export my leads"; Card 6 hooks; guardrail that leads are personal data (counts by default, rows on request, never into another tool) and that migrating leads to a Business Center is a confirmed, permanent write.

Plugin changes:

- `.mcp.json` adds `tiktok-ads-leads`; README lists both connectors, the second sign-in, the claude.ai note, a lead-export prompt, and the lead-data paragraph under "Data and safety".

## 0.3.1 - 2026-12-09

Release-readiness pass for external advertisers; the bundled skill is now v3.3.

Skill changes (details in the skill's own CHANGELOG.md):

- SKILL.md frontmatter description rewritten as a folded YAML block under 1024 characters, trigger phrases first. The 0.3.0 description was 1850 characters, so the diagnosis triggers were cut off in the skill index, and it was not strict YAML.
- Payment card: called regardless of the operator's finance permission; the finance-permission result is handled as the card's content, never as a failed call; the ad account's owner Business Center is required for the card; the Ads Manager billing path stays as the fallback for clients that don't render cards.
- The dated 2026 Q4 Traffic incentive file and all pointers to it are removed (third-party sourced terms, expiring 2026-12-31).
- Internal notes removed from rule files (draft and person attributions, dated test asides); the skill README now points to this plugin for installation.

Plugin changes:

- README: in-session install is `/plugin marketplace add` then `/plugin install tt-ads-assistant@tt-agentic-solutions`; sign-in path for Claude Code (`/mcp`) and Cowork (Connectors); the namespaced slash command; "Data and safety" lists every object type the skill can create or update, the multi-account rule and the payment-method prerequisite, and that diagnosis sends campaign IDs to TikTok's diagnosis agent on the same server.
- The 0.3.0 release tag predates the removal of some internal notes from the skill files; 0.3.1 supersedes it.
- `.gitignore` added.
- The release carries the skill folder as a standalone zip (`tt-ads-launch-industry-best-practice-strategy-v3.3.zip`) for claude.ai users, who upload it under Settings, Skills; README says how.

## 0.3.0 - 2026-12-09

The bundled skill is now `tt-ads-launch-industry-best-practice-strategy` (skill version v3.2), which replaces `tt-ads-launch-diagnose`. It keeps the whole v2 trunk (nine stages, seven advertiser cards, ten ad-product sheets, Operations branch, guardrails) and adds three things. Install name and slash command change with it: `/tt-ads-assistant:tt-ads-launch-industry-best-practice-strategy`.

Skill changes (details in the skill's own CHANGELOG.md):

- Strategy library: TikTok's campaign creation Best Practice playbook (2026-12-02 edition) split verbatim into `strategies/`; every budget, creative count, duration, bid strategy and optimization setting comes from the matching row, with a source label (TikTok Best Practice / platform limit / your call / starter value). Three definitions of "new" (new account, business-line launch window, first shop advertiser) are checked separately from account data. "First activation" is defined for App Promotion event optimization.
- New-customer fallback: a verified brand-new account with no recognizable business and no goal gets a Traffic start with the regional newbie budget; the dated 2026 Q4 Traffic incentive sits beside it.
- AOS diagnosis module (`operate-aos.md`): TikTok's diagnosis agent (tiktok_ads_diagnosis_agent) is a fixed step for standard auction campaigns when a supported symptom matches; its result merges into the Diagnosis card; scope, parameters, session handling and wording rules in one file; seven issue types from the owner's draft, two of them gated on the live tool schema.
- Operations: an "automated rule" action row (counts as a spending action); 40100 rate-limit retry rule; AOS process sentences dropped from replies.
- Payment card: called regardless of the operator's finance permission; the finance-permission result is handled as the card's content, never as a failed call; bc_id must be the ad account's owner Business Center; Ads Manager billing path stays as the fallback for clients that don't render cards.

Plugin changes:

- `plugin.json` version 0.3.0, description and keywords updated; README updated for the new skill name, the playbook and the AOS diagnosis.
- The `tt-ads-launch-diagnose` skill directory is removed; v0.2.0 remains available as the tag `v0.2.0`.

## 0.2.0 - 2026-12-02

The `tt-ads-launch-diagnose` skill was rewritten in English and revised after the first internal dogfooding round across all seven advertiser types. This plugin ships one skill (launch and diagnose); nothing else is bundled.

Skill changes:

- Tool errors are explained in plain language: where it got stuck, what is known, what happens next; a failed lookup is never reported as "you're not eligible".
- Pixel state is described in four cases (no Pixel / installed but this event not recorded yet / event exists but no activity in 7 days / event details not visible), so "no purchase event yet" is no longer confused with "no Pixel".
- A creative ID pasted from the creative library is looked up as video_id first, then material_id, and the user is told which ID it was and which Video ID the ad uses.
- "Create another / recreate" of an existing campaign type lists what would be reused and asks what to change instead of copying silently.
- Messages that hand the decision to the user end with a clear next step; messages where the skill itself continues don't wait.
- Every recommended setting is labelled as a platform limit, the skill's suggestion, or the user's call, with the reason tied to account facts.
- Businesses with no website, no shop and no app are routed to brand or lead-gen options instead of defaulting to Traffic; Catalog creation uses the MCP catalog tools or the platform's TikTok app, as applicable.
- Creative count follows the plan sheet's recommendation with no hard cap or minimum; creatives are searched by product and brand name before the user is asked; language and dated offers are noted as unverified rather than guessed.
- Statuses are reported as Created (paused) / In review / Approved / Rejected / Active / Spending; the skill says explicitly that it does not send reminders on its own.
- Music is never picked on the advertiser's behalf; copyright status is not claimed as verified.
- Each branch file states when it is entered and where it returns.
- New UI cards, used only when the flow needs them and never as a blocker: Smart+ campaign review (review_smart_plus_campaign) after a Smart+ campaign is created paused; payment setup / add balance (payment_setup_ui) at go-live, before GMV Max creation, after a Smart+ creation fails on payment, and for top-ups; TikTok account connection (tiktok_identity_connect_ui) when an ad needs an identity that isn't there. Completion is always read back from the API, never assumed.

Plugin changes:

- README updated for the English skill and the UI cards.
- Version 0.1.0 is tagged `v0.1.0` for reference.

## 0.1.0 - 2026-11-17

- First release: TikTok Ads MCP connector plus the `tt-ads-launch-diagnose` skill (Chinese instructions).
