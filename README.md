# Skrapp MCP

Skrapp MCP is the hosted [Model Context Protocol](https://modelcontextprotocol.io) server for [Skrapp](https://skrapp.io). It lets Claude, ChatGPT, Perplexity, Grok, Mistral, Microsoft Copilot, Codex, Cursor, VS Code and any other MCP client find and verify professional emails, look up phone numbers, search and enrich companies, and manage Skrapp lists, in plain language.

This repository is the public home of the service: documentation, registry manifest, examples, changelog and support. It does not contain the service source code.

## Server

| | |
| --- | --- |
| URL | `https://mcp.skrapp.io/` |
| Transport | Streamable HTTP, `POST` to the root |
| Sessions | Stateless, JSON responses |
| Authentication | OAuth 2.1 (default) or Skrapp API key |
| Tools | 28, plus 3 prompts and 4 resources |
| Cost | Same Skrapp credits and prices as the app, no extra fee |

Full guide: <https://skrapp.io/mcp>. Tool reference: <https://skrapp.io/api#mcp>. The same content as Markdown: <https://skrapp.io/mcp.md>.

## Quick start

You need a Skrapp account (any plan, including the free one) with an active Skrapp API key: OAuth sign-in only works for accounts that have one. Create or view your key at <https://app.skrapp.io/integrations>.

### Chat assistants

Add Skrapp as a custom connector, paste `https://mcp.skrapp.io/` as the server URL, keep OAuth as the authentication and sign in with your Skrapp account. No API key is pasted into the assistant. Custom connectors require a paid plan on Claude, ChatGPT (Plus, Pro, Business, Enterprise) and Perplexity (Pro, Max, Enterprise).

| Assistant | Where | Step-by-step |
| --- | --- | --- |
| Claude | Settings, Customize, Connectors, Add custom connector | <https://skrapp.io/mcp#connect-claude> |
| ChatGPT | Plugins, Add, Add custom MCP server | <https://skrapp.io/mcp#connect-chatgpt> |
| Perplexity | Settings, Connectors, Add custom, Remote | <https://skrapp.io/mcp#connect-perplexity> |
| Grok | Connectors, New Connector, Custom | <https://skrapp.io/mcp#connect-grok> |
| Mistral (Le Chat) | Connectors, Add Connector, Custom MCP Connector | <https://skrapp.io/mcp#connect-mistral> |
| Microsoft Copilot | Copilot Studio, Tools, Model Context Protocol, OAuth 2.0 with dynamic discovery | <https://skrapp.io/mcp#connect-copilot> |

### Code tools

| Client | Install |
| --- | --- |
| Claude Code | `claude mcp add --transport http skrapp https://mcp.skrapp.io/`, then `/mcp` inside Claude Code to sign in |
| Cursor | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=skrapp&config=eyJ1cmwiOiJodHRwczovL21jcC5za3JhcHAuaW8vIn0=), or [`examples/cursor.mcp.json`](examples/cursor.mcp.json) as `.cursor/mcp.json` |
| VS Code | [Add to VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=skrapp&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.skrapp.io%2F%22%7D), or [`examples/vscode.mcp.json`](examples/vscode.mcp.json) as `.vscode/mcp.json` |
| Codex | `codex mcp add skrapp --url https://mcp.skrapp.io/`, then `codex mcp login skrapp`; or [`examples/codex.config.toml`](examples/codex.config.toml) in `~/.codex/config.toml` |
| Claude Code (shared) | This repo ships a root [`.mcp.json`](.mcp.json): clone it, or copy the file to your project root, and Claude Code offers the server on open |

Cursor, VS Code and Codex sign you in when they first load the server.

## Authentication

Authentication is required on every request, `initialize` included; there is no anonymous mode. The registry manifest declares this under `_meta` in [`server.json`](server.json).

**OAuth 2.1 (default).** Give the client only the server URL. It discovers the authorization server from `/.well-known/oauth-protected-resource`, registers itself (dynamic client registration, public client), and opens the Skrapp consent page; you approve once. It then holds a one-hour access token and a rotating refresh token (valid 90 days) bound to your account, using Authorization Code with PKCE (`S256`). Revoke access at any time from your Skrapp account or at `/oauth/revoke`.

| Endpoint | URL |
| --- | --- |
| Protected resource metadata | `https://mcp.skrapp.io/.well-known/oauth-protected-resource` |
| Authorization server metadata | `https://mcp.skrapp.io/.well-known/oauth-authorization-server` |
| Authorization | `https://app.skrapp.io/oauth/authorize` |
| Token | `https://mcp.skrapp.io/oauth/token` |
| Client registration | `https://mcp.skrapp.io/oauth/clients/register` |
| Revocation | `https://mcp.skrapp.io/oauth/revoke` |

**API key.** For scripts, CI and in-house agents that cannot open a browser. Send the same key as the REST API in `X-Access-Key`; `X-Api-Key` and `Authorization: Bearer` are also accepted. Every request needs a credential, including `initialize`: an anonymous request gets `401` with a `WWW-Authenticate` header that points at the protected resource metadata.

Keep keys in the environment, never in committed files:

```bash
export SKRAPP_API_KEY="<your-skrapp-api-key>"
```

Ready-made API key configs live in [`examples/apikey/`](examples/apikey/), and a request example in [`examples/curl.sh`](examples/curl.sh).

## Tools

Costs are Skrapp credits and match the REST API. They can change: call `get_account` or read the `skrapp://pricing/tool-costs` resource for live pricing.

| Tool | Cost | Purpose |
| --- | --- | --- |
| `get_account` | Free | Plan, credit balance and cost summary. Call it first |
| `get_company` | Free | Company snapshot by domain, name, LinkedIn URL or id, with the LinkedIn employee count and range; for "who is" asks (detailed data is `enrich_company`) |
| `search_leads` | Free | Find people with the [People Search API](https://skrapp.io/api#people-search) filters (REST equivalent: `POST /api/v3/people/search`): title, seniority, company, location and more. Emails and phones come back as masked previews (`******@acme.com`) that say a contact is on record; every page is one request, rate limited per plan per minute and per day |
| `search_companies` | Free | Company search with the Companies Search API filters |
| `find_lists` | Free | Your lists, with id and size |
| `get_list` | Free | One list by id |
| `get_list_leads` | Free | Leads saved in a list, paged, each with its `rowId` (to enrich chosen leads with `start_task_run` `lead_list_enrichment`) |
| `get_list_companies` | Free | Companies saved in a companies list, paged, with the categories already bought and the free snapshot |
| `rename_list` | Free | Rename a list |
| `get_task_run` | Free | State, progress, credits and output of one background task; poll it while the task runs. A leads list enrichment also shows its current step and batch, the leads left out by the plan cap, the emails still being verified, and the step it stopped at when credits ran out |
| `list_task_runs` | Free | Your background tasks, newest first; filter by source, state and kind; kept 30 days |
| `cancel_task_run` | Free | Stop a queued or active background task; rows already processed stay charged; always asks for confirmation |
| `download_task_run` | Free | Signed URL, valid ten minutes, to the file a finished background task produced |
| `ping` | Free | Connectivity check |
| `find_email` | 1 per email found | Verified work email for a name and company |
| `find_email_bulk` | 1 per email found | Same, up to 250 people per call; `background: true`, or more than 250 (up to 1,000), starts a background task, with an optional `listId` to save the found leads to a list. For leads already in a list, use `start_task_run` `lead_list_enrichment` |
| `email_verifier_verify` | 1 per email | Valid, invalid, catch-all or unknown |
| `email_verifier_verify_bulk` | 1 per email | Same, up to 250 emails per call; `background: true`, or more than 250 (up to 1,000), starts a background task. For leads already in a list, use `start_task_run` `lead_list_enrichment` |
| `lookup_phone` | 5 per person phone found | Mobile, direct and company numbers; 1 when only company numbers, 0 when none |
| `lookup_phones` | 5 per person phone found | Same, up to 50 people per call; `background: true`, or more than 50 (up to 1,000), starts a background task (people email and phone, phones only). For leads already in a list, use `start_task_run` `lead_list_enrichment` |
| `enrich_company` | 1 to 5 per category | Deep company data in 13 categories, charged once per company and category; without categories, firmographics only (1 credit). Plain words map to categories ("company data" → firmographics, "growth signals" → signals, "tech stack" → technographics) |
| `enrich_companies` | 1 to 5 per category | Same, up to 20 companies, all or nothing; without categories, firmographics only (1 per company); `background: true`, or more than 20 (up to 1,000), starts a background task, with an optional `listId` to write the results to a companies list; `listId` with `rowIds` (from `get_list_companies`) or `all: true` and no companies enriches that list's rows in place as one background task (up to 10,000 rows, 1,000 on the free plan) |
| `start_task_run` | Per task: the quote shown before launch | Background task from an uploaded file (`fileKey`), pasted rows, a list, or a search: email verification, email search, people at companies, company enrichment, people email and phone, lead enrichment; suggests the column mapping, quotes the cost and launches after confirmation; optional company step and list or file output. `lead_search_enrichment` takes a people search (`search`, the `appliedFilters` of a `search_leads` result, and a `limit`: up to 100,000 people, 100 on the free plan) and finds emails, phones and the seven lead company categories into a leads list or a file; its quote says how many people match and how many the task takes. `lead_list_enrichment` enriches the leads of a leads list in place (chosen leads, the whole list, or the leads an earlier task did not complete): find emails, verify emails, find phones and the seven lead company categories, up to 50,000 leads per task (1,000 on the free plan); `lead_enrichment` with a list input still works as its deprecated alias. `lead_enrichment` enriches a file of leads. `company_enrichment` takes a company search (`search`, with the `search_companies` filters, and a `limit`) or, with `input: { listId, rowIds \| all }`, enriches a companies list's rows in place (up to 10,000 rows, 1,000 on the free plan). Files of leads are Excel by default or CSV with `format: "csv"`; a lead file with company categories and a company file are Excel only (`format_not_supported` for CSV, nothing charged). A company search's quote says how many companies match and how many the task takes |
| `create_list` | Free | Create an empty list, or one with leads; `type: "companies"` creates an empty companies list (default `leads`) |
| `add_leads_to_list` | Credits only for leads whose email has to be looked up | Save specific people to a list; to save the people of a search, use `start_task_run` `lead_search_enrichment` |
| `add_companies_to_list` | Free | Save up to 100 companies into a companies list by domain, name, LinkedIn URL or id, creating the list when `listName` is given; free snapshot only, enrich with `enrich_companies` |
| `delete_list` | Free | Delete a list and its leads; irreversible, always asks for confirmation |
| `delete_leads` | Free | Remove leads from a list; irreversible, always asks for confirmation |

Enrichment categories and cost (13 categories): firmographics 1, headcount 3, financials 3, hiring 3, funding 2, technographics 2, acquisitions 2, competitors 1, social 1, traffic 1, contacts 1, news 1, signals 5. All 13 categories together cost 26 credits. news (1 credit): recent press articles about the company's key-employee moves (headline, date, source); headcount keeps the key executive arrivals and departures themselves.

Past the free plan's 14-day trial, company enrichment (`enrich_company`, `enrich_companies`, `start_task_run` `company_enrichment`) is refused with `trial_expired` and an `upgrade_url`, nothing charged; other task runs still start with their company categories skipped (the quote says so), and `get_account` reports `enrichmentLocked`.

Tasks on people take seven company categories only: signals 5, firmographics 1, funding 2, hiring 3, headcount 3, financials 3, competitors 1 (at most 18 credits per lead, each company charged once). This covers the company step of `start_task_run` kinds `email_verification`, `email_finding`, `people_enrichment`, `lead_search_enrichment`, `lead_list_enrichment` and `lead_enrichment`. Any other category is refused with `category_not_allowed_for_leads`, nothing charged; all 13 categories enrich a companies list (`enrich_companies`, or `start_task_run` `company_enrichment`).

Lead enrichment tasks (`start_task_run` `lead_search_enrichment`, `lead_list_enrichment` and `lead_enrichment`) cost, per step: find email 1 per email found (leads that already have one are skipped); verify email 1 per email, an email status older than 30 days verified again and charged (statuses within 30 days and emails still being verified are skipped free, and an email the task found is verified at no extra cost); find phone 5 per person number, 1 when only company numbers, 0 when nothing (lookups within 30 days are skipped); company categories at their cost once per company, free when already on the list within 30 days or owned. The quote shows each step's maximum before anything runs.

### Prompts and resources

Prompts are ready-made workflows picked from the client menu: `find_decision_makers`, `enrich_and_save_list` and `verify_email_list`.

Resources are read-only documents a client can load into context: `skrapp://account/credits`, `skrapp://pricing/tool-costs`, `skrapp://reference/enrichment-categories` and `skrapp://reference/search-filters`.

Claude, Claude Code, Cursor and VS Code show prompts and resources; ChatGPT uses tools only.

## Safety model and limits

- **Quote before spend.** Company enrichment, phone lookups, list saves that trigger finder lookups and every delete first return `status: "confirmation_required"` with the exact cost and a `confirmationToken`. They run only when called again with `confirm: true` and that token. Nothing is charged for a quote. Single email finds and verifications (1 credit each) run directly.
- **Refusals are never charged.** Insufficient credits, rate limits, an expired trial or an unknown record come back as structured errors (`insufficient_credits`, `rate_limited` with `retry_after_seconds` or `reset_at`, `trial_expired`, `not_found`) that say the call was not charged. Credit and rate-limit refusals also carry `upgrade_url`, a link to the Skrapp pricing page.
- **Rate limits, per account.** 250 read calls per minute, 250 spend calls per minute (separate counter), 25 bulk calls per minute.
- **Search quotas, per plan.** `search_leads` and `search_companies` cost no credits; every page is one request. `search_leads`: free plans 20 a minute and 40 a day, pages of at most 25, the first 100 rows of a search; paid plans 120 a minute and 3,000 a day, pages of at most 150, the first 2,000 rows. To enrich or save more people than that, use `start_task_run` `lead_search_enrichment`.
- **Daily task limits, per team.** The free plan starts 5 tasks and 2,000 rows a day, paid plans 100 tasks and 500,000 rows a day; they reset at 00:00 UTC. `get_account` and every `start_task_run` quote show what is left today.
- **You stay in control.** Disconnect the connector in your assistant, or revoke access from your Skrapp account. Access tokens expire within an hour.

## Versioning

The server version is returned in the `initialize` response and shown on <https://skrapp.io/mcp>. Changes are recorded in [CHANGELOG.md](CHANGELOG.md), which follows [Keep a Changelog](https://keepachangelog.com) and [Semantic Versioning](https://semver.org). [`server.json`](server.json) is the [MCP Registry](https://registry.modelcontextprotocol.io) manifest and carries the same version.

## Support

- Help center: <https://support.skrapp.io/hc/en-us>
- Email: <support@skrapp.io>
- Bugs in the docs or examples: [open an issue](https://github.com/skrappio/skrapp-mcp/issues/new/choose)
- Security: see [SECURITY.md](SECURITY.md)

See also [SUPPORT.md](SUPPORT.md).

## Privacy and terms

- Privacy policy: <https://skrapp.io/privacy>
- Terms of service: <https://skrapp.io/terms>

## License

The documentation, examples and manifest in this repository are released under the [MIT License](LICENSE). The hosted Skrapp MCP service, the Skrapp name and logo, and the Skrapp data are proprietary and governed by the [terms of service](https://skrapp.io/terms).
