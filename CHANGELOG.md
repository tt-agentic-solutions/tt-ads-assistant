# Changelog

All notable changes to this plugin. Versions follow `plugin.json`; each version is a git tag (`v0.2.0`) and a GitHub Release.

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
