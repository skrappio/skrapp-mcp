# Changelog

All notable changes to the hosted Skrapp MCP server are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.17.7 - 2027-01-02

### Changed

- `search_leads` and `search_companies` return 25 results per page when `size` is omitted, formerly 20. The largest page is unchanged: 25 on free plans for both; on paid plans, 150 people or 100 companies. No change to MCP tool names, inputs or outputs.

## 1.17.6 - 2027-01-02

### Changed

- `search_companies` pages hold up to 25 companies on free plans, formerly 20, the same as `search_leads`. Paid plans keep 100, and the per-minute, per-day and first-rows limits are unchanged. No change to MCP tool names, inputs or outputs.

## 1.17.5 - 2026-12-31

### Changed

- `create_list` and `add_leads_to_list` save a lead without an email as given, free and with no confirmation, when the account already paid for the person's phone or for any category of their company. Pass the id from the result that was paid for: `personId` (`id` on `lookup_phone` and `search_leads`) or `companyInternalId` (`id` on `enrich_company`, `company_id` on `lookup_phone`, `position.company.internal_id` on `search_leads`). Both fields are optional. The server checks the purchase itself; any other lead without an email still gets the quoted email lookup, up to 1 credit. Leads with an email are saved free, as before.
- A lead saved this way that is already in the list keeps its row and gains the phones. One that shares its name with a different person in the list who has no email is not saved, and the result names it.

## 1.17.4 - 2026-12-30

### Changed

- Internal: the in-app assistant uses the `search_leads` funding filters added in 1.17.3, reads "with funding momentum" or a funding date as a search filter instead of an ask for company funding data, and knows today's date when it works out relative dates. No change to MCP tool names, inputs or outputs.

## 1.17.3 - 2026-12-30

### Added

- `search_leads` takes five filters on the funding of the matched position's company: `fundingMomentum` (`accelerating`, `decelerating`, `stable`; any listed value matches), `fundingLastEventDateFrom` and `fundingLastEventDateTo` (the date of the company's newest funding event, `YYYY-MM-DD`), `fundingEventsMin` and `fundingEventsMax` (its number of funding events). A funding event is any recorded funding announcement, not only a round. All five also go under `exclude` and are Premium: a paid plan, or a free plan during its 14-day trial. Results have no new fields. No other tool changes.

## 1.17.2 - 2026-12-29

### Changed

- Internal: `search_leads` and `search_companies` read the API's new answer to a search that does not finish in time (a 503 with `reason: SEARCH_TIMEOUT`, formerly a 504) the same way: one retry, then a refusal that says to narrow the filters. No change to MCP tool names, inputs or outputs.

## 1.17.1 - 2026-12-29

### Changed

- `start_task_run` quotes for `lead_list_enrichment` (and its deprecated `lead_enrichment` list alias) and for `lead_enrichment` (a file of leads) are at list price: every lead in scope counts for each contact path (`toFind`, `toVerify` and `toLookUp` equal the rows; their skip counts are 0) and every company for each category (`new` and `toEnrich` equal the companies; `recorded` and `owned` are 0), so `maxCredits` is rows × each path's price plus companies × each category's price. The quote text names what the task skips for free (leads that already have an email, verified or looked up within 30 days, or not searchable; categories recorded within 30 days or already owned) instead of counting it; the task still skips them, and its report shows the actual charge. `lead_search_enrichment` quotes are unchanged. No change to MCP tool names or inputs.
- Internal: in-app assistant replies no longer show the note the model writes before a tool call.

## 1.17.0 - 2026-12-29

### Changed

- BREAKING: `search_leads` runs on the People Search API (REST equivalent `POST /api/v3/people/search`, <https://skrapp.io/api#people-search>) and takes its filter names. Renamed filters: `companyFoundedYear` → `companyYear` (plus `companyYearMin` and `companyYearMax`); `companyLocations` → `geoCountries` (country names); `companyCities` → `geoCities`; `fundingYear`, `fundingMin` and `fundingMax` → `fundingStage`, `totalRaisedMin` and `totalRaisedMax`; `leadExcludeTitles`, `leadExcludeLocations`, `previousCompanyExcludeIds`, `previousCompanyExcludeNames`, `companyExcludeIds`, `companyExcludeIndustries`, `companyExcludeTypes`, `companyExcludeSpecialities`, `companyExcludeLocations` and `companyExcludeCities` → one `exclude` object with the same filter names as the search (e.g. `{"leadTitles": ["Intern"]}`). `companyNames` and `companyExcludeNames` stay. An unknown filter is refused.
- `search_leads` takes the API's other filters (seniorities, functions, buying roles, tenure, countries, states, cities, time zones, LinkedIn URLs, has email, has phone, company size, revenue, funding, job postings and more), `size` (rows per page) and `start`. Results carry display names, masked contact previews (`******@acme.com`, `+33 ********`) that only say an email or phone is on record (every tool refuses them as contacts; `find_email`, `lookup_phone` or `start_task_run` `lead_search_enrichment` get the values), `filterMatches` and `appliedFilters`. Still free (no credits); every page is one request: free plans 20 a minute, 40 a day, pages of at most 25, the first 100 rows; paid plans 120 a minute, 3,000 a day, pages of at most 150, the first 2,000 rows. A search may have no filter at all, on `search_leads` and `search_companies`.
- BREAKING: `start_task_run` lead kinds. New `lead_search_enrichment`: `search` (the `appliedFilters` of a `search_leads` result) and a `limit` (100 people on the free plan, 100,000 on paid plans) find emails, phones and the seven lead company categories into a leads list or a file; its quote opens with the matches and the people the task takes. `lead_list_enrichment` enriches a leads list in place (formerly `lead_enrichment` with a list input, still accepted as a deprecated alias). `lead_enrichment` now means a file of leads.
- BREAKING: `add_leads_to_list` saves specific leads only. Its `searchFilters` and `size` mode (save the leads of a whole search) is retired and refused: use `start_task_run` `lead_search_enrichment` with a list output.

## 1.16.2 - 2026-12-28

### Changed

- Internal: the daily search count sorts nested filters (`exclude`, `companyHeadCount`) the same way for every caller, so the same `search_leads` filters on the same UTC day count as one search wherever they run; in-app assistant replies no longer open with a narration of the request. No change to MCP tool names, inputs or outputs.

## 1.16.1 - 2026-12-27

### Changed

- Internal: dependency update. No change to MCP tool names, inputs or outputs.

## 1.16.0 - 2026-12-27

### Changed

- `enrich_company` maps users' plain words to its 13 categories, so a client never needs the category names: company data, company details → firmographics; employee growth, headcount growth → headcount; revenue, annual revenue → financials; investors, funding rounds → funding; job openings, open roles → hiring; similar companies, alternatives → competitors; technologies, tech stack → technographics; website traffic, site visits → traffic; growth signals, hiring signals → signals; companies they bought → acquisitions; social media, followers → social; company email, company phone number → contacts; latest news, press → news. "Find Stripe's detailed company data, growth signals and the technologies it uses" is one call with firmographics, signals and technographics. A vague "everything about X" is all 13, quoted by name, or a question.
- `enrich_companies` and `start_task_run` (`categories`, `company.categories`) map words the same way. `start_task_run` `paths` maps "email, work email" to `find_email`, "verify, validate" to `verify_email`, "phone, mobile" to `lookup_phone`, and "contact details" to `find_email` plus `lookup_phone`.
- `get_company` says it answers asks with no request for detail ("who is Stripe"). Detailed data asked in plain words is `enrich_company`, by name or domain.
- No change to MCP tool names, inputs, outputs or costs.
- (internal) in-app assistant: understands plain wording for every category and contact path, names the categories in its quotes, and keeps the free snapshot for "tell me about" asks.

## 1.15.1 - 2026-12-27

### Changed

- A `start_task_run` quote below the list price says why in its cost line: "up to 0 credits (list price 50, less what costs nothing: signals already owned for 10 companies), …". Company categories the account already owns, and companies without data, cost nothing; at the list price the cost line is unchanged.
- The `enrich_company` step of a `start_task_run` quote carries `checked` (the companies checked against what the account owns) and `categories`: per category, its list price and how many checked companies are already owned, have no data, or are charged. The step's note names them ("signals already owned for 10 (free)").
- (internal) in-app assistant: a request to find companies and enrich them into a list or a file runs the company search first; it relays a quote's credits as they are and says why a quote is free or lower.

## 1.15.0 - 2026-12-27

### Added

- `get_company` returns `linkedin_employees_count` and `linkedin_employees_range`: the members who list the company on LinkedIn, and their range. They show for the companies inside the account's daily company limit (500 a day on the free plan, 5,000 on paid plans, one budget shared with the company snapshot API); past it the two fields are left out, never an error. Companies with Firmographics or Headcount bought are always shown.

### Changed

- `get_list_leads` and `get_list_companies` carry the LinkedIn employee count and range within the same daily limit, and `get_list_leads` reads each lead's company from the same company data as the app's lists.
- Task files (`download_task_run`) of tasks started from the MCP fill the LinkedIn employee count and range columns within the same daily limit. When the limit left some blank, `get_task_run` says so (`report.notes`).

## 1.14.0 - 2026-12-27

### Added

- `start_task_run` takes `format: "csv"` for a file of leads: `lead_enrichment` with `output: "file"` (from a leads list or a file) and `people_enrichment` writing a file. The lead CSV holds the columns of the Excel export's Leads sheet, in the same order, in one UTF-8 file. Excel (`xlsx`) stays the default; leaving `format` out and sending `xlsx` confirm the same quote, and the quote names the file ("a CSV file" or "an Excel file").

### Changed

- A CSV asked for a `company_enrichment` file, or for a `lead_enrichment` file with company categories, is refused with `format_not_supported` and nothing is charged: those files are Excel workbooks with a sheet per category.
- A `company_enrichment` quote over a company search opens with the matches and how many the task takes ("543 matches; the task enriches the first 5."). Paging keys in `search` (`size`, `start`, `page`, `pageSize`, `offset`) are ignored instead of refused; `limit` caps the task.
- `get_task_run` and `list_task_runs` answer more accurate credits and row counts for email and phone tasks.
- (internal) in-app assistant: questions in bold, file formats as asked, no "couldn't read the file" opener.

## 1.13.1 - 2026-12-26

### Changed

- `start_task_run` `lead_enrichment` from a file with `output: "file"` and no `outputListId` now returns the Excel workbook only. No list is created: the rows go through a hidden working list, which is deleted once the file is written (or when the task fails or is cancelled). The quote and the started result say so, and the started result has no `listId`. To also keep the leads in a list, pass that list as `outputListId`. With `output: "list"` (the default), the rows still load into a new list named `name`, or after the file.

### Fixed

- `lead_enrichment` with `output: "file"` accepts `format: "xlsx"`, so a confirmed call that sends it launches. Before, it was refused as invalid input.

## 1.13.0 - 2026-12-26

### Added

- `start_task_run` `lead_enrichment` can start from a file: an uploaded CSV or XLSX (`fileKey`) or pasted `rows`. The detected columns come back first for the `mapping`, then the quote. The rows are loaded into an existing leads list (`outputListId`) or a new one named `name` (else after the file), then enriched there. A row that matches a lead already in that list replaces it, as a list import does. Phone columns in the file aren't loaded.
- `lead_enrichment` takes `output: "file"` for a leads Excel workbook besides the list, from a file or a leads list. It needs an email or phone step (`find_email`, `verify_email` or `lookup_phone`); without one the call is refused with `file_requires_contact_path` and nothing is charged. A list output needs no such step.
- `company_enrichment` over a companies list takes `output: "file"`: an Excel workbook of the list's companies. It needs at least one category, else `file_requires_category` (nothing charged).

### Changed

- (internal) in-app assistant routing for attached files and for company searches enriched into Excel or a list. No change to MCP tool names.

## 1.12.2 - 2026-12-26

### Changed

- The revenue bands `search_companies` results carry in `revenue_range` are now listed in full in the `skrapp://reference/search-filters` resource (`resultRevenueRanges`): the finer `1m_5m`, `5m_10m`, `10m_25m` and `25m_50m`, plus `1m_10m` and `10m_50m`, which still appear on companies known only from a wider range. `revenueMin` / `revenueMax` match both kinds.
- When a search uses `revenueCurrency` or `fundingCurrency`, the `search_companies` text starts with one line such as "Revenue filtered in EUR, converted at rates from 2026-03-25." and `structuredContent` carries `revenueCurrency`, `fundingCurrency` and `ratesDate`.
- When the company search refuses a currency, the error reads "Currency XYZ isn't supported. Supported: USD, EUR, …" and `structuredContent` names the `field`, the `invalid` codes and the `supported` ones. Nothing is charged.

### Fixed

- `get_account` on the free plan: one period after the trial message (it showed "to continue..").

## 1.12.1 - 2026-12-26

### Changed

- (internal) assistant routes Excel requests for leads to one enrichment run; lead files need an email or phone step.

## 1.12.0 - 2026-12-26

### Changed

- Company enrichment files are Excel workbooks: a Companies sheet plus one sheet per category. `start_task_run` `company_enrichment` with a file output needs at least one category; without one it is refused with `file_requires_category` (nothing charged), so save the companies to a list instead. CSV is no longer accepted for company files: `format` takes only `xlsx`, which is the default. A list output without a category is still allowed.

## 1.11.7 - 2026-12-24

### Changed

- (internal) shared package update. No change to MCP tools.

## 1.11.6 - 2026-12-21

### Changed

- (internal) assistant keeps company ids. No change to MCP tools.

## 1.11.5 - 2026-12-21

### Changed

- Competitors is allowed on leads lists and tasks on people: their company step now takes seven categories, `signals`, `firmographics`, `funding`, `hiring`, `headcount`, `financials` and `competitors` (1 credit), at most 18 credits per lead, each company charged once. This covers the company step of `find_email_bulk`, `email_verifier_verify_bulk` and the `start_task_run` kinds on people (`email_verification`, `email_finding`, `people_enrichment`, `lead_enrichment`). The other six categories are still refused with `category_not_allowed_for_leads`, nothing charged.

## 1.11.4 - 2026-12-21

### Changed

- (internal) assistant save behaviour. No change to MCP tools.

## 1.11.3 - 2026-12-21

### Changed

- (internal) shared package update. No change to MCP tools.

## 1.11.2 - 2026-12-20

### Added

- Daily task limits per plan, shared by the team over the UTC day: the free plan starts 5 tasks and 2,000 rows a day, paid plans 100 tasks and 500,000 rows a day. They reset at 00:00 UTC.
- `get_account` returns `dailyTaskQuota`: the plan, `launches` and `rows` (each with `limit`, `used` and `remaining`) and `resetAt`. Its text says what is left today.
- `start_task_run` quotes show what is left today and what the task uses (`dailyQuota`). A task with more rows than are left today is refused, not trimmed, and the quote offers to run the first rows that fit instead.

### Changed

- A task launch past a daily limit is refused with `rate_limited` and `reset_at`, the time the limit resets. Nothing is charged.

## 1.11.1 - 2026-12-20

### Changed

- `get_list` on a companies list returns `listId`, `name`, `type` (`companies`), `createdAt`, `totalCompanies` and `frozen`. A companies list holds no emails or phones, so `totalLeads`, `leadsWithEmail`, `emailStatus` and `phones` are left out (not `null`). Its text reads "N companies". Leads lists are unchanged.
- `find_lists`: a companies list entry carries `totalCompanies` only, without `totalLeads` or `leadsWithEmail`.
- `delete_list` on a companies list asks to delete "its N companies".

## 1.11.0 - 2026-12-20

### Added

- `get_list` returns `emailStatus.verifying` (leads with an email and no final status yet) and `emailStatus.noEmail` (leads without an email), next to the other email statuses. `emailStatus.pending` stays, as `verifying` + `noEmail`.
- `get_list` returns `phones: { numbers, personal, company }`, counts of phone numbers (not leads): `numbers` = `personal` (direct and mobile) + `company`. `phones` is `null` until the list's phone counts are ready.

### Changed

- `get_list`: a count the list cannot report (an older list without a stats summary, or a negative value) is now `null` instead of `0` or a negative number. This also applies to the existing counts `totalLeads`, `leadsWithEmail` and `emailStatus.valid`, `invalid`, `catchAll`, `unknown` and `pending`: read every count as a number or `null`.
- `delete_list` asks to delete "all its leads" when the list's lead count is unknown.

## 1.10.1 - 2026-12-19

### Changed

- Internal: shared package update. No change to MCP tools.

## 1.10.0 - 2026-12-18

### Added

- Enrich a leads list in place: `start_task_run` with kind `lead_enrichment` finds emails, verifies emails, finds phone numbers and adds company data for the leads already in a leads list. Pick the leads with `input.rowIds` (the `rowId` that `get_list_leads` now returns), the whole list with `input.all: true`, or the leads an earlier lead enrichment of the list did not complete with `input.notInTaskRun`. Choose the steps with `paths` (`find_email`, `verify_email`, `lookup_phone`) and company data with `company.categories`. A quote comes first: per step, the leads to process, the ones skipped for free and the most it can cost.
- Work already done is skipped for free: leads that already have an email, emails verified and phones looked up within the last 30 days, and emails still being verified. An email status older than 30 days is verified again and charged (1 credit at most). A phone lookup costs 5 credits per person number, 1 when only company numbers are found and nothing when nothing is found. Company categories are charged once per company.
- One task covers up to 50,000 leads (1,000 on the free plan). For a larger list, the next task picks up the leads the previous one left (`notInTaskRun`). One enrichment task runs on a list at a time.
- `get_task_run` and `list_task_runs` show where a leads list enrichment is (`currentPath`, `currentBatch`), the leads the plan cap left out (`capped`, `remainingRows`), the emails still being verified (`pending`), and the step a task stopped at when credits ran out.
- `get_list_leads` returns each lead's `rowId`.

### Changed

- `find_email_bulk`, `email_verifier_verify_bulk` and `lookup_phones` work as before; their descriptions now point to `lead_enrichment` for leads already in a list.
- The company step of `lead_enrichment` takes the six company categories of tasks on people (see 1.9.0). Past the free plan's 14-day trial, its company categories are skipped and the quote says so; the contact steps still run.

## 1.9.1 - 2026-12-18

### Changed

- Internal: rebuilt for a backend change (the leads list enrichment engine, used from 1.10.0). No change to MCP tools.

## 1.9.0 - 2026-12-18

### Added

- Enrich a companies list in place: `start_task_run` kind `company_enrichment` takes `input: { listId, rowIds | all }`, and `enrich_companies` takes `listId` with `rowIds` or `all: true` and no companies. The chosen rows (the `rowId` that `get_list_companies` returns) or the whole list are enriched in place as one background task, up to 10,000 rows (1,000 on the free plan). A quote comes first, then the task launches after confirmation.
- Free trial lock: once the free plan's 14-day trial has ended, company enrichment (`enrich_company`, `enrich_companies`, `start_task_run` kind `company_enrichment`) is refused with `trial_expired` and an `upgrade_url`; nothing is charged. Other task runs still start: their company categories are skipped, and the quote carries the note "company categories skipped: trial ended". `get_account` reports `enrichmentLocked`.

### Migration

- Tasks on people accept only six company categories: `signals`, `firmographics`, `funding`, `hiring`, `headcount` and `financials`. This covers the company step of `start_task_run` kinds `email_verification`, `email_finding`, `people_enrichment` (and `lead_enrichment` from 1.10.0). A request on people that names `technographics`, `traffic`, `competitors`, `acquisitions`, `news`, `contacts` or `social` is refused with `category_not_allowed_for_leads`; nothing is charged, and the error lists `notAllowed` and `allowed`. To get those categories, save the companies to a companies list (`add_companies_to_list`) and enrich it there (`enrich_companies`, or `start_task_run` kind `company_enrichment`), which keeps all 13.

### Changed

- Internal: the in-app assistant forwards its chat id to the backend. The chat id is internal and not part of the MCP interface. No change to MCP tool names, inputs or outputs from it.

## 1.8.1 - 2026-12-16

### Changed

- Internal: rebuilt for a backend change (companies list enrichment tasks). No change to MCP tool names, inputs or outputs.

## 1.8.0 - 2026-12-12

### Added

- Company News (1 credit): recent press articles about the company's key-employee moves (headline, date, source), returned as `key_employee_change_events`. Ask for it with the `news` category in `enrich_company`, `enrich_companies` and company enrichment runs started with `start_task_run`. A full enrichment now covers 13 categories and costs 26 credits.

### Changed

- `headcount` no longer includes these press articles; it keeps the key executives and their arrivals and departures. Its cost does not change.

## 1.7.24 - 2026-12-11

### Changed

- (internal) Lead fields in lists can be edited in the web app. No change to MCP tools.

## 1.7.23 - 2026-12-10

### Changed

- Shorter tool definitions. The `search` input of `start_task_run` now refers to the `search_companies` filters instead of repeating them; the server still checks every filter and names any wrong field in `invalid_input`. Other long descriptions are trimmed. No tool is renamed, no accepted input or output changes, and no cost changes.
- Company enrichment runs over a company search no longer write the two LinkedIn employee columns (count and range), which were always empty for search results. Runs over a file, pasted rows or a list keep them.
- The run report mentions the 1,000-row cap only when a run was actually capped.

## 1.7.22 - 2026-12-10

### Changed

- (internal) The in-app assistant uses Claude Sonnet 5.5 for paid accounts, with optional adaptive thinking; free accounts keep Claude Haiku 4.5. No change to MCP tools.

## 1.7.21 - 2026-12-10

### Added

- `start_task_run` accepts a company search as the input of a company enrichment: `search` takes the `search_companies` filters (same names and rules; resolve company names with `search_companies` first and pass its `companyIds`), and `limit` sets how many of its companies to read, in its order. Paid plans with at least one paid category reach up to 10,000 companies; free plans and snapshot-only runs keep the interactive reach. A quote comes first. The output is a CSV file by default, XLSX with `format: 'xlsx'`, or a companies list. Runs over a search are currently capped at 1,000 rows, and the run report says so.

## 1.7.20 - 2026-12-10

### Changed

- (internal) The in-app assistant keeps full search records only for the five latest searches of a chat. No change to MCP tools.

## 1.7.19 - 2026-12-10

### Changed

- (internal) The in-app assistant stores full search records for its results preview. No change to MCP tools.

## 1.7.18 - 2026-12-09

### Changed

- (internal) The in-app assistant uses the MCP tools as they are; chats are kept per plan (10 on free plans, 50 on paid plans). No change to MCP tools.

## 1.7.17 - 2026-12-09

### Added

- `get_list_companies`: reads a companies list's rows, paged, each with the enrichment categories already bought and the free company snapshot. Free.
- `add_companies_to_list`: saves companies into a companies list by domain, name, LinkedIn URL or id, creating the list when `listName` is given. Free; stores the snapshot only (enrich with `enrich_companies`).
- `create_list` accepts `type: 'leads' | 'companies'` (default `leads`); a companies list is created empty.
- `find_lists` and `get_list` report each list's `type`.
- `start_task_run` can run people at companies from a companies list (`listId`).

### Changed

- `get_list_leads` and `add_leads_to_list` refuse a companies list id with `list_type_mismatch`. They used to return an empty page or write leads into it.

## 1.7.16 - 2026-12-09

### Fixed

- The `enrich_company` quote counts only the requested categories the account does not already own. It used to sum every category the gateway prices.

## 1.7.15 - 2026-12-09

### Added

- `start_task_run`: starts a background task from an uploaded file (`fileKey`), pasted rows or a list. It suggests the column mapping, quotes the cost and launches after confirmation. Kinds: email verification, email search, people at companies, company enrichment, and people email and phone; optional company step and list or file output. Follow and download it with the existing task-run tools (`get_task_run`, `list_task_runs`, `cancel_task_run`, `download_task_run`).
- `background` on `lookup_phones`. With `background: true`, or above its synchronous cap (50 people) up to 1,000 people, it starts a people email-and-phone task with phones only and answers `{ status: "started", taskRunId }` instead of results.

### Changed

- `enrich_company` with no categories enriches firmographics only (1 credit) instead of all twelve.

## 1.7.14 - 2026-12-09

### Added

- `get_task_run`, `list_task_runs`, `cancel_task_run` (asks for confirmation) and `download_task_run`: follow, list, cancel and download the account's background tasks (task runs).
- `background` on `email_verifier_verify_bulk`, `find_email_bulk` and `enrich_companies`, and `listId` on the last two. With `background: true`, or above the synchronous caps (250, 250 and 20 items) up to 1,000 items, the tool starts a background task and answers `{ status: "started", taskRunId, kind, rows, name, listId? }` instead of results; the results are then read with `get_task_run` and `download_task_run` (or `get_list_leads` when a `listId` was given).

### Changed

- `enrich_companies` with no categories enriches firmographics only (1 credit per company) instead of all twelve.

## 1.7.12 - 2026-12-08

### Added

- `find_email` accepts `fullName` when the first and last names are not split; `firstName` and `lastName` remain preferred.
- `lookup_phone` and `lookup_phones` accept `id` (the person id from people search, enough on its own) and `companyId` (the company id from people search).
- `create_list` and `add_leads_to_list` accept phone fields on each lead: `mobilePhone`, `mobileCountryIso`, `directPhone`, `directCountryIso`, `companyPhone` and `companyCountryIso` (E.164 numbers, ISO 3166-1 alpha-2 countries).

## 1.7.11 - 2026-12-08

### Changed

- Internal: shared-package update. No change to MCP tool names, inputs or outputs.

## 1.7.10 - 2026-12-05

### Changed

- Internal: shared-package update. No change to MCP tool names, inputs or outputs.

## 1.7.9 - 2026-12-05

### Changed

- Internal: the assistant's daily model-cost cap is off unless configured. No change to MCP tool names, inputs or outputs.

## 1.7.8 - 2026-12-03

### Changed

- Internal: shared-package update. No change to MCP tool names, inputs or outputs.

## 1.7.7 - 2026-12-02

### Added

- `get_list_leads` returns `phones` (mobile, direct and company numbers with their country codes) for leads that have phone data.

## 1.7.6 - 2026-12-02

### Fixed

- `find_email_bulk` reports a lead the finder has no email for as `email: null`, not as an error.

## 1.7.5 - 2026-12-01

### Changed

- Internal: shared-package update. No change to MCP tool names, inputs or outputs.

## 1.7.4 - 2026-11-30

### Changed

- Internal: build dependency fix. No change to MCP tool names, inputs or outputs.

## 1.7.3 - 2026-11-30

### Changed

- `search_companies` maps an industry or region it does not list to the closest accepted value and returns the mapping in `filterMatches`, instead of rejecting an unknown industry.
- `skrapp://reference/search-filters` lists the live industries, specialities, technologies and regions from the Companies Search API.

## 1.7.2 - 2026-11-26

### Added

- `get_company`, `enrich_company` and `enrich_companies` accept `linkedinUrl`, the company's LinkedIn page URL or its slug, as the identifier.

## 1.7.1 - 2026-11-24

### Changed

- Internal: the Skrapp in-app assistant's list preview shows the list name. No change to MCP tool names, inputs or outputs.

## 1.7.0 - 2026-11-24

### Changed

- Internal: the Skrapp in-app assistant now uses every MCP tool through the same handlers, confirmation gate and errors. No change to MCP tool names, inputs or outputs.

## 1.6.0 - 2026-11-13

### Changed

- A credit-spending tool called with `confirm: true` but a missing or wrong `confirmationToken` returns the quote again with `reason: "mismatched"`, so the assistant knows its confirmation did not match and asks the user again.
- Internal: the server also hosts the Skrapp in-app assistant. Its routes are not reachable on `https://mcp.skrapp.io/`, and the MCP tools are unchanged.

## 1.5.4 - 2026-11-13

### Changed

- `search_companies`: an unknown industry is rejected with a 400 (`INVALID_FILTER_VALUE`) that names it, never dropped, and a legacy LinkedIn industry label spelled exactly (for example "Internet" or "Computer Software") is read as its current successor.

## 1.5.3 - 2026-11-13

### Changed

- Internal: data gateway calls record which MCP tool made each query. No change to tool inputs or outputs.

## 1.5.2 - 2026-11-12

### Changed

- Internal: data gateway calls are tagged for request analytics. No change to tool inputs or outputs.

## 1.5.1 - 2026-11-12

### Added

- `get_list_leads` returns `resolvedLinkedinUrl`, the public LinkedIn profile when known, next to `linkedinUrl` as saved.

## 1.5.0 - 2026-11-12

### Added

- Credit and rate-limit refusals end with a link to the Skrapp pricing page, in the text and as `structuredContent.upgrade_url`.

### Changed

- The daily search cap refusal is a structured `rate_limited` error with `limit`, `reset_at` (00:00 UTC) and `retryable: false`.
- The server instructions ask the assistant to give the user `upgrade_url` as is.

## 1.4.2 - 2026-11-10

### Fixed

- The per-client context is now carried into every tool handler, including bulk workers; before this, most upstream calls fell back to the plain `mcp` tag.

## 1.4.1 - 2026-11-10

### Fixed

- Codex requests are tagged `mcp-codex` instead of `mcp-chatgpt` (its User-Agent also contains `openai`).

## 1.4.0 - 2026-11-10

### Added

- Every upstream call carries the calling assistant (`mcp-claude`, `mcp-chatgpt`, `mcp-codex`, ...) so usage can be attributed per client.

### Changed

- OAuth refresh tokens now last 90 days.

## 1.3.0 - 2026-11-09

### Changed

- `search_companies` is aligned with the Companies Search API.

## 1.2.0 - 2026-11-09

### Changed

- Sign-in is now required on every request, including `initialize`.

## 1.1.0 - 2026-11-09

### Added

- Per-account rate limits: 250 read, 250 spend and 25 bulk calls per minute.

## 1.0.0 - 2026-11-09

### Added

- First major release: 21 tools, OAuth 2.1 (PKCE, dynamic client registration), prompts and resources.
