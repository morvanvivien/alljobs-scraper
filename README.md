# How to Scrape AllJobs: Israel Job Postings with Employer, Town, Hybrid or Remote, Job Types and Full Text (AllJobs API)

> **Run it now, no code: [alljobs-jobs-scraper on the Apify Store](https://apify.com/bibian/alljobs-jobs-scraper)** &nbsp;|&nbsp; $0.002 per job posting ($2.00 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

AllJobs scraper: jobs in Israel (משרות, דרושים) with company, town, remote or hybrid, job types, dates and full text, as JSON, CSV or Excel, by keyword, town or URL, with no login. [AllJobs](https://www.alljobs.co.il/) is Israel's largest job board: it listed about 35,600 postings on 11 December 2026. The site shows its postings as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with the employer and its AllJobs page, the towns, work from home, hybrid or on site, the contract types the employer ticked, the "also suitable for" tags (students, discharged soldiers, no experience, English speakers...), the field of activity, the exact publication and closing dates and the full text, in Hebrew or English as the employer wrote it. It filters by keyword (Hebrew or English), town, category, job type and work mode, or reads any search address copied from the site. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: AllJobs scraper, AllJobs API, alljobs.co.il scraper, Israel job postings dataset, Israeli jobs data, how to scrape AllJobs, משרות דרושים data, jobs in Tel Aviv data, jobs in Haifa data, jobs in Jerusalem data, remote jobs Israel, student jobs Israel, monitor new Israeli jobs daily.

## What you get from the AllJobs scraper

- **Filter like on the site, or paste a search.** Type keywords in Hebrew or English, a town (`תל אביב יפו` or `Tel Aviv`), pick job categories, a job type, "also suitable for" tags, a work mode and a renewal window, or paste the address of any AllJobs search (`SearchResultsGuest.aspx?...`). Several keywords and several towns in one run are read in turn and merged without duplicates. With nothing typed in, the run reads the newest postings of the whole site.
- **The full text on every row.** The text of each posting comes with the list, as plain text, in the language the employer used. Duties, requirements and benefits cost no extra request.
- **Exact publication and closing dates, or a much faster run.** By default the Actor opens the page of each posting to read `datePosted`, `validThrough` and the field of activity (`industry`). Turn `exactDates` off and a run reads 30 postings per request: those three fields stay empty, the rest is the same.
- **Work mode and contract as fields.** `remote` is `remote` (the site's "work from home" town), `hybrid`, `onsite` or `unknown`; `employmentType` is one value and `employmentTypes` keeps every contract the employer ticked; `isShiftWork`, `noCvRequired` and `isStaffingAgency` are separate flags.
- **A daily watch that charges only for what is new.** Tick `onlyNew`, set `updatedWithin` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered.
- **No contact data.** Phone numbers, e-mail addresses, personal links and the names of contact persons are removed from the texts, and an employer named like a private person is left out. The CV, candidate and employer-contact pages are never opened.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 15 December 2026, 01:03 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the AllJobs fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`alljobs.co.il:<number>`), the posting number, and `alljobs.co.il`; the same from one run to the next |
| `url`, `title` | The public page of the posting (the link to cite) and the title as the employer published it |
| `companyName`, `confidentialCompany`, `companyUrl`, `employerId` | The employer; `null` with `true` when the site hides it or when it is named like a private person; its AllJobs page and its number on the site |
| `locationLabel`, `city`, `towns`, `country` | The towns of the posting as the site writes them (several for a posting open in several towns), the first town, the list of them, and `IL` |
| `region`, `postalCode` | Part of the common schema; the site does not publish them, so they stay `null` |
| `remote` | `remote` (the site's "work from home" town), `hybrid` (the "hybrid work" tag), `onsite` (a real town and neither tag) or `unknown` (no town) |
| `employmentType`, `employmentTypes` | One of `full_time`, `part_time`, `temporary`, `freelance`, `internship`, `unknown`, and every contract type the employer ticked |
| `jobTypes`, `isShiftWork`, `noCvRequired`, `isStaffingAgency` | Every job-type label as the site writes it (contract, shifts, "suitable for" tags, hybrid, no CV...), the "shifts" tag, the "jobs without a CV" tag, and whether the site files the employer as a placement or manpower agency |
| `datePosted`, `validThrough`, `dateRenewed` | Publication and closing dates, ISO 8601 (read on the posting page, empty with `exactDates` off); and when the employer last renewed the posting, from the list (exact to the minute for recent ones, to the day for older ones) |
| `industry`, `experienceLevel` | The field of activity the site gives, in Hebrew (empty with `exactDates` off); the site's own experience tag when there is one (`ללא ניסיון` no experience, `בכירים` senior), else `null` |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `skills` | Part of the common schema; AllJobs has no salary or skills field, so they stay empty |
| `searchUrl`, `scrapedAt` | The address you pasted when the posting came from one, and the extraction time |
| `description` | The text of the posting as plain text, contact data removed (only with `includeDescriptions`, on by default) |

Five real rows from the pre-filled test run (the Tel Aviv search of the site; the Hebrew titles are glossed in English):

| Title | Employer | First town | `employmentType` / `remote` | Published |
|---|---|---|---|---|
| נציג /ת חדר הבקרה בביה"ח אסותא רמת החייל (control-room representative at a hospital) | קבוצת אלקטרה | ראשון לציון | full_time / onsite | 2026-10-04 |
| למוקד אבטחה מבצעי דרושים סיירים /ות באיזור מרכז (patrol officers for a security control centre) | קבוצת T&M ישראל-חטיבת המיגון והמוקד | תל אביב יפו | full_time / onsite | 2026-01-18 |
| לבית השקעות בת"א מנהל /ת חשבונות ספקים (accounts-payable bookkeeper, investment house) | מכון מומנט | תל אביב יפו | full_time / hybrid | 2026-12-14 |
| דרושים /ת לוחמים /ת לאלביט חולון (guards for the Elbit site in Holon) | קבוצת T&M ישראל סניף ת"א | ראשון לציון | full_time / onsite | 2025-08-12 |
| ליחידת האבטחה של רכבת ישראל דרושים לוחמים (guards for the Israel Railways security unit) | קבוצת T&M ישראל-מרכז גיוס | באר שבע | full_time / onsite | 2025-12-28 |

Four of these five postings are open in several towns (`towns` lists them all, `city` is the first), and the three security postings also ticked part-time and shifts: `employmentTypes` keeps both contracts, `isShiftWork` is `true`, and `employmentType` holds one value. The third employer is a placement agency (`isStaffingAgency` is `true`).

## Use cases

- **Watch the Israeli job market.** Who is hiring, in which town and field, how many postings a category holds, newest renewals first.
- **Feed a job alert or an aggregator.** A stable `id`, `datePosted`, `validThrough` and the posting's page (`url`) on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Follow remote and hybrid work.** `remote` says `remote`, `hybrid` or `onsite` for every posting, and the work mode filter keeps only the mode you want.
- **Find jobs for a profile.** Students, discharged soldiers, people with no experience, English, Russian or Arabic speakers, jobs that need no CV, night work, public-sector jobs: the **Also suitable for** filter and the `jobTypes` column.
- **Tell agencies from direct employers.** `isStaffingAgency` and `companyName` on every row.
- **Copy a search from the site.** Run a search on alljobs.co.il (keyword, town, category), copy the address bar into **Search URLs** and get exactly what the page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of AllJobs, for example `https://www.alljobs.co.il/SearchResultsGuest.aspx?page=1&position=235&type=&city=779&region=` (`position` is a category, `type` a job type, `freetxt` the words typed, `city` a town). The page number is ignored: the Actor reads every page itself, the most recently renewed postings first. A filter the Actor does not apply is named in the log. A posting page, an employer page or another site is refused with a clear message. |
| `keywords` | A job title or field in Hebrew or English: `מתכנת`, `אחראי משמרת`, `data analyst`, `python`. Several searches at once: separate them with a comma. |
| `location` | A town as AllJobs writes it (`תל אביב יפו`, `חיפה`, `באר שבע`) or in English for the big towns (`Tel Aviv`, `Jerusalem`, `Haifa`, `Eilat`). `Work from home` (or `עבודה מהבית`) finds the postings the site lists as remote. Several towns: separate them with a comma. Empty means all of Israel. |
| `categories` | The site's 58 parent categories, by number: `235` software, `357` computers and networks, `1998` AI, `493` sales, `692` customer service, `576` finance, `376` security... Any of the chosen ones matches. |
| `employmentTypes` | `full_time`, `part_time`, `freelance`, `shifts`, `temporary`, `internship`. Any of the chosen ones matches. |
| `suitableFor` | The "suitable for" tags: `students`, `discharged_soldiers`, `parents`, `pensioners`, `over_50`, `no_experience`, `graduates`, `youth`, `disabilities`, `english_speakers`, `russian_speakers`, `arabic_speakers`, `no_cv`, `haredi`, `religious`, `night_work`, `public_sector`. Any of the chosen ones matches. |
| `workMode` | `any`, `remote` (work from home), `hybrid`, `remote_or_hybrid` or `onsite`. |
| `updatedWithin` | `any`, `1`, `3`, `7`, `14` or `30` days: postings whose last renewal is within this time. Employers renew postings to bring them back to the top, so this is the freshness the site shows, not the first publication date. Applies to pasted addresses too. |
| `maxItems` | The run stops once this many postings are saved (default 50, at most 50,000; the whole site held about 35,600 postings on 11 December 2026, 30 per page). |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | On by default: add the text of each posting as plain text. It costs no extra request. |
| `exactDates` | On by default: open the page of each posting to read `datePosted`, `validThrough` and `industry`, one request per second. Off, a run reads 30 postings per request and those three fields stay empty. |

The fields make a search of their own when you fill them in next to a pasted address; they do not narrow it (except `workMode` and `updatedWithin`). Leave everything empty to read the newest postings of the whole site.

Ready-to-copy inputs. The four searches below were run on the Apify cloud on 15 December 2026 (01:03 to 01:18 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included).

A daily watch charged only for what is new: postings suitable for students, renewed in the last 3 days (set it on a daily schedule; 200 is a safety cap). The test returned 10 postings with full text in 15 seconds for $0.0225 at the free-plan price: all 10 carry the students tag, 9 `full_time` and 1 `temporary`, all `onsite`, 6 with the shifts tag and 5 with the no-CV tag, 6 in the security field, 3 in telecom and 1 in real estate, all with an employer name. They were all renewed on 14 December but first published between 28 July 2024 and 18 October 2026. A second run with the same input, started right after, returned 10 other postings, none of the first run's, in 15 seconds for $0.0225, 8 of them with the students tag and 5 of them without an employer name: `onlyNew` kept the first ten out.

```json
{
  "suitableFor": ["students"],
  "updatedWithin": "3",
  "onlyNew": true,
  "maxItems": 200
}
```

Python jobs in Tel Aviv. The test returned 10 postings with full text in 18 seconds for $0.0225, all open in Tel Aviv-Yafo (7 list it first), all `full_time`, 8 `onsite` and 2 `hybrid`, published between 10 September and 14 December. 8 of the 10 come from placement agencies (`isStaffingAgency`), 1 has no employer name, 5 are in the high-tech field and 4 in the placement field.

```json
{
  "keywords": "python",
  "location": "Tel Aviv",
  "maxItems": 50
}
```

A wider list-only export: three towns, renewed in the last week, without opening each posting (30 postings per request, no text). The test returned 10 postings in 11 seconds for $0.0225: each open in at least one of the three towns (`city` is the first town of the posting, so it can be another one), 9 `full_time` and 1 `part_time`, 7 `onsite` and 3 `hybrid`, all with an employer name. `datePosted`, `validThrough`, `industry` and `description` are empty on all 10, as they should be with `exactDates` and `includeDescriptions` off.

```json
{
  "location": "Tel Aviv, Haifa, Jerusalem",
  "updatedWithin": "7",
  "exactDates": false,
  "includeDescriptions": false,
  "maxItems": 1000
}
```

The Tel Aviv search of the site, pasted (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json)). The test returned 10 postings with full text in 15 seconds for $0.0225, from 3 employers (2 postings from one group, 5 from another, 3 from a placement agency), all `full_time` (4 of them also ticked part-time), 7 `onsite` and 3 `hybrid`, 5 with the shifts tag, all with an employer name, published between 12 August 2025 and 14 December 2026:

```json
{
  "searchUrls": [
    "https://www.alljobs.co.il/SearchResultsGuest.aspx?page=1&position=&type=&city=779&region="
  ],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/alljobs-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the Tel Aviv search of the site and 50 postings; type keywords and a town and the run searches that instead.
2. Add keywords, a town, categories, a job type or a work mode, or paste an AllJobs search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Renewed within** set to the last 24 hours or 3 days in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the alljobs-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~alljobs-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Python jobs in Tel Aviv. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: 'python',
    location: 'Tel Aviv',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        // More than half of the postings hide the employer (confidentialCompany): companyName is null then.
        const posted = (job.datePosted ?? '').slice(0, 10) || 'date not stated';
        console.log(`${job.title} | ${job.companyName ?? 'employer hidden'} | ${job.city ?? 'town not stated'} | ${job.employmentType} | ${job.remote} | posted ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the alljobs-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~alljobs-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Hebrew titles hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Python jobs in Tel Aviv. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "python",
    "location": "Tel Aviv",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    # More than half of the postings hide the employer (confidentialCompany): companyName is null then.
    posted = (job.get("datePosted") or "")[:10] or "date not stated"
    print(f"{job['title']} | {job.get('companyName') or 'employer hidden'} | {job.get('city') or 'town not stated'} | {job.get('employmentType')} | {job.get('remote')} | posted {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because Hebrew titles hold characters the default code page cannot print.

## Pricing

Pay per result: **$0.002 per job posting** ($2.00 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.0016 per posting, $1.60 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). A run that saves 100 postings costs about $0.20 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used less than 100 MB. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (15 December 2026); the [Store page](https://apify.com/bibian/alljobs-jobs-scraper) is the reference.

## Limits and honest notes

- **No salary field.** AllJobs does not publish a structured salary, so `salaryMin`, `salaryMax`, `salaryCurrency` and `salaryPeriod` are always empty. A few employers write the pay in the title or the text (`58 - 65 ש"ח`, `שכר עד 15K`), where you can read it in `title` and `description`; nothing is estimated.
- **Hebrew and English.** Titles, texts and fields such as `industry` come as the employer or the site wrote them; postings written in English use English town names (`Tel Aviv-Yafo`). The town filter understands both. The fields (`remote`, `employmentType`) are in English.
- **The list is sorted by renewal, not by first publication.** Employers renew postings to bring them back to the top, so `datePosted` can be far older than the window you asked for: the first daily-watch test returned postings first published between July 2024 and October 2026, all renewed on 14 December. `updatedWithin` uses the renewal date, and `dateRenewed` is the time the site gives for it.
- **Many postings are open in several towns.** `city` is the first town and `towns` lists them all, so a search for `Tel Aviv` can return rows whose `city` is another town.
- **One `employmentType`, several `employmentTypes`.** An employer can tick full-time and part-time together. `employmentType` then holds one value (`full_time` on the rows that ticked both), and `employmentTypes` keeps every box: filter on that column when part-time matters.
- **Combine the contract and "suitable for" filters with care.** Each is "any of the chosen ones matches" and the site reads them together, so `employmentTypes: ["part_time"]` next to `suitableFor: ["students"]` is not "part-time and for students": in my first test of that pair only 4 of the 10 rows, then none of the 10 of the second run, carried the students tag. Used alone, `suitableFor: ["students"]` returned 10 rows out of 10 with the tag in the first run and 8 out of 10 in the second.
- **Some employers hide their name.** In the five test runs 6 of the 50 rows have no `companyName` (5 of them in the second daily-watch run), with `confidentialCompany` `true`. An employer named like a private person is left out the same way. Placement agencies are common: 8 of the 10 Python rows.
- **A fast run is thin.** With `exactDates` off, `datePosted`, `validThrough` and `industry` are empty, and so is the text with `includeDescriptions` off.
- **Searching by words follows the site.** The site decides what a word matches (related titles included), so check a few results; the town, category and type filters are exact.
- **Contacts.** Phone numbers, e-mail addresses, personal links and contact names are removed on a best-effort basis: a name in a sentence with no contact word around it cannot be told from any other proper noun. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Credit.** AllJobs is a site of its own operator. The `url` field is the link to the posting on the site.
- **Polite by design.** At most one request per second, public search and posting pages only, the ones the site lists in its own sitemap. The Actor never opens the CV, candidate or employer-contact pages.
- This is an unofficial tool, not affiliated with AllJobs. Check the site's terms and the laws that apply to your use of the data.

## FAQ

**Do I need an account, a proxy or a browser?**
No. The Actor reads the public guest search and the public page of each posting, with no login.

**Can I scrape a single search I made on the site?**
Yes: paste the address of the results page (`SearchResultsGuest.aspx?...`) into `searchUrls`. The page number is ignored.

**Why is a field empty?**
`region`, `postalCode`, `salary*` and `skills` do not exist on AllJobs. `datePosted`, `validThrough` and `industry` are empty when `exactDates` is off, or when the page of a posting is gone.

**Why is `companyName` empty on some rows?**
The employer chose to stay confidential on the site, or it is named like a private person and the name is removed. The row stays, with `confidentialCompany: true`.

**Can I search in English?**
Yes: keywords in Hebrew or English, and the big towns in English (`Tel Aviv`, `Jerusalem`, `Haifa`, `Eilat`). The text of each posting stays in the language the employer used.

**How do I get only new postings every day?**
Set `updatedWithin` to `1` or `3`, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Does it return candidates or CVs?**
Never. Only the public job postings are read.

**Which formats can I export?**
JSON, CSV, Excel, XML, HTML table or RSS, from the dataset page or through the API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Tanqeeb Scraper · MENA Jobs, 18 Countries](https://apify.com/bibian/tanqeeb-jobs-scraper): the Tanqeeb job board for Saudi Arabia, the UAE, Egypt, Qatar, Morocco and 13 more countries, with employer, city, salary and description.
- [GCC Jobs Scraper · Dubai, UAE, Saudi, Qatar (Naukrigulf)](https://apify.com/bibian/naukrigulf-jobs-scraper): Naukrigulf job postings in the UAE, Saudi Arabia, Qatar, Kuwait, Oman and Bahrain.
- [Job Boards MCP Server · 32 Job Sites, 50+ Countries](https://apify.com/bibian/job-boards-mcp-server): an MCP server for Claude, ChatGPT and Cursor that searches several job boards in one call.

## Feedback

Need another site, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
