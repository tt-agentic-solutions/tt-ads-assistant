# TT Ads Assistant

A Claude plugin that helps advertisers launch and diagnose TikTok ads by chatting. It bundles two connectors (the TikTok Ads MCP server and the TikTok Ads leads MCP server) and one skill that orchestrates them, so you describe a goal in one sentence instead of picking from hundreds of tools.

## What it does

**Launch.** The skill walks through nine short stages: understand your business and goal, show a "your situation" card you can correct, read your ad account to list what you have and what is missing, recommend one ad product with alternatives and an upgrade path, present a plan sheet, find creatives, build the campaign as a paused draft, read it back, and turn it on only after you say so. It covers seven advertiser types: TikTok Shop sellers, DTC web stores, non-ecommerce websites, app growth, content apps, lead generation, and brand reach.

**Numbers from the playbook.** Every budget, creative count, duration, bid strategy and optimization setting it proposes comes from TikTok's campaign creation Best Practice playbook (2026-12-02 edition, kept verbatim inside the skill), matched to your objective, business line, stage and registered region. Each value says where it came from: TikTok Best Practice, a platform limit, your call, or a starter value when no rule fits. A brand-new account that can't say what it wants gets a low-risk Traffic start instead of a guess.

**Diagnose.** For ads that are already running (results dropped, no spend, want to scale, rejected), the skill reads reports, shows a diagnosis card with the most likely cause, proposes exactly one action, and applies it after you confirm. For standard auction campaigns it also hands the symptom to TikTok's own diagnosis agent (called AOS) and merges its root cause and recommendations into the same card; Smart+, GMV Max, TikTok Shop, Reach & Frequency and brand campaigns keep their own diagnosis order.

## What is inside

| Component | Name | Purpose |
| --- | --- | --- |
| Skill | `tt-ads-launch-industry-best-practice-strategy` (v3.6) | Conversation flow, seven advertiser cards, nine ad-product parameter sheets, the Best Practice strategy library, the TikTok diagnosis agent (AOS) module, guardrails |
| Connector | `tiktok-ads` | Remote MCP server at `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-flat`: accounts, campaigns, creatives, reports, diagnosis, UI cards |
| Connector | `tiktok-ads-leads` | Remote MCP server at `https://business-api.tiktok.com/open_mcp/tt-ads-lead-multi-regions-mcp`: Instant Form lead export by storage region (US, Europe, other), form fields, form libraries |

The skill instructions are written in English. The skill replies in the language you write in.

Where the host renders them, the skill also uses three UI cards from the connector: a Smart+ campaign review panel before anything is turned on, a payment card for setting up a payment method or adding balance, and a QR-code card for connecting a TikTok account. The cards open the relevant TikTok page; they don't execute payments or authorizations themselves, and the skill confirms the outcome by reading the account back. Without the cards, the skill falls back to text instructions.

## Install

Claude Code, from a terminal:

```
claude plugin install tt-ads-assistant --marketplace tt-agentic-solutions/tt-ads-assistant
```

Claude Code, inside a session (add the marketplace once, then install):

```
/plugin marketplace add tt-agentic-solutions/tt-ads-assistant
```

```
/plugin install tt-ads-assistant@tt-agentic-solutions
```

Cowork: Customize, then Plugins, then Add marketplace, enter `tt-agentic-solutions/tt-ads-assistant`, and install TT Ads Assistant.

claude.ai and other AI clients (anything that loads skills but not this plugin format): install from the GitHub link instead.

1. Download the skill on its own: `tt-ads-launch-industry-best-practice-strategy-v3.6.zip` under Assets (the file name carries the skill version) at https://github.com/tt-agentic-solutions/tt-ads-assistant/releases/latest (or the `skills/tt-ads-launch-industry-best-practice-strategy/` folder of this repository).
2. Load it where your client keeps skills (claude.ai: Settings, Skills, upload the zip), keeping the folder name.
3. Add the TikTok MCP servers as remote MCP servers or connectors by URL, and sign in with the TikTok for Business account that owns your ad accounts:
   - TikTok Ads MCP: `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-flat`
   - TikTok Ads leads MCP (only needed for exporting leads): `https://biz-api.tiktok.com/open_mcp/tt-ads-lead-multi-regions-mcp`

Then sign in to each connector once, with the TikTok for Business account that owns your ad accounts: in Claude Code, run `/mcp` and pick `tiktok-ads`, then `tiktok-ads-leads`; in Cowork, open Connectors. The leads connector is used only when you ask to export leads; everything else works with the first one. The skill starts on its own when you talk about TikTok ads; to call it by name, type `/tt-ads-assistant:tt-ads-launch-industry-best-practice-strategy`.

## Updates

Always use the latest version; each release is a git tag and a GitHub Release at https://github.com/tt-agentic-solutions/tt-ads-assistant/releases/latest.

- Check what you have: `claude plugin list` (shows the plugin version); the skill's own version is in its `VERSION` file.
- Update in Claude Code: `claude plugin update tt-ads-assistant@tt-agentic-solutions`, then `/reload-plugins` (or restart the session). In a session: `/plugin`, Installed tab, select TT Ads Assistant, Update now. Every release bumps the plugin version, so the update pulls it.
- Auto-update: off by default for marketplaces added from GitHub. Turn it on under `/plugin`, Marketplaces tab, select `tt-agentic-solutions`, or set `"autoUpdate": true` on this marketplace's `extraKnownMarketplaces` entry in your settings; Claude Code then refreshes it shortly after the first message of a session.
- Cowork: Customize, Plugins, open the marketplace and update from there.
- claude.ai and other clients: download the latest skill zip from the link above and replace the folder, and keep the two MCP server URLs as they are.
- The skill itself checks once per conversation whether a newer version is published and tells you in one line with the link; in Claude Code it offers to run the update command and does so only after you say yes.

## Try it

- "I just opened a TikTok Shop and want to run ads to sell. Where do I start?"
- "I have a Shopify store with the Pixel installed. Build me a conversion campaign at 50 dollars a day."
- "My ROAS dropped this week. What happened?"
- "This ad group is not spending. Can you check it?"
- "I'm new to TikTok ads and not sure what to run. My site is example.com."
- "How is my account doing overall?"
- "Download the leads from my inquiry form for the last campaign."

The skill's own README and CHANGELOG (inside `skills/tt-ads-launch-industry-best-practice-strategy/`) describe its stages, files and version history in detail.

## Architecture map

![Architecture map](docs/architecture.png)

[docs/architecture.png](docs/architecture.png) (image, for documents and sharing) and [docs/architecture.html](docs/architecture.html) (the same map as a web page) show the plugin on one sheet: the nine stages, the strategy library, the operations branch, the two connectors and the guardrails as rows, the seven advertiser types as columns, and in each cell the ad product, parameter file and strategy file that apply. Open it in a browser, or view it rendered at https://htmlpreview.github.io/?https://github.com/tt-agentic-solutions/tt-ads-assistant/blob/main/docs/architecture.html .

![Product routing map](docs/routing-map.png)

[docs/routing-map.png](docs/routing-map.png) and [docs/routing-map.html](docs/routing-map.html) show the product routing: for each of the seven advertiser types, which account conditions and goals lead to which ad product (the decision tables of `persona-cards/01` to `07`), including the bridges when events are missing and the hand-offs between cards.

## Data and safety

- The plugin connects to one destination only: TikTok's MCP servers at `business-api.tiktok.com` (two endpoints, one for ads and one for leads). It sends nothing to any other service.
- Sign-in uses OAuth in your Claude client. The plugin contains no credentials and never asks for passwords or tokens.
- Through the connector, Claude reads the ad account data needed for the task (account info, Business Centers, campaigns, ad groups, ads, creatives, pixels and events, catalogs, audiences, apps, reports) and, when you ask, writes to your account. Objects it can create or update: campaigns, ad groups and ads (standard, Smart+, GMV Max, Reach & Frequency), uploaded videos and images, pixels and custom conversions, catalogs and product feeds, lookalike audiences, app registrations, TikTok post authorizations, GMV Max store authorizations, and automated rules. Every write is announced before it happens, and anything that can spend money (turning on, budget, bid, top-up, an automated rule that can pause or change budget) waits for your explicit yes.
- If you have several ad accounts, the skill lists them by name and asks which one to use; it touches only that account. Creating a draft needs a payment method on the account; the skill says so before it tries.
- Exporting leads returns personal data (names, phone numbers, emails) into the conversation. The skill asks which storage region to read, shows counts and field names by default, and shows the rows only when you ask; it never sends them to another tool. Only ad account Admins can export leads.
- Diagnosis of a running campaign sends that campaign's or ad group's ID and your question to TikTok's diagnosis agent, which is part of the same TikTok Ads MCP server; nothing leaves TikTok's service.
- Everything the skill builds is created paused. Turning anything on, changing budgets or bids, and other spend-affecting changes each need your explicit confirmation. GMV Max campaigns have no paused state, so the skill tells you this and waits for your go-ahead before creating one.
- The payment and account-connection cards only open TikTok's own pages; the plugin never handles payment details or account credentials, and never reports a payment or authorization as complete without reading it back from the account.
- The plugin has no hooks, scripts, or local programs, and stores no data of its own.

## Privacy

Data handled through the connector is processed by TikTok under the TikTok Privacy Policy: https://www.tiktok.com/legal/page/global/privacy-policy/en

## License

MIT. See `LICENSE`.
