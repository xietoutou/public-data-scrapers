# Taleo Jobs Scraper

Get every open job from career sites that run on [Oracle Taleo](https://www.oracle.com/human-capital-management/taleo/), the recruiting system used by many large employers, universities and public bodies (URLs like `company.taleo.net/careersection/...`). Add the career sites you care about and get one clean table of their jobs. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking and labour market research.

- **Any Taleo career section.** Job search URLs, single job links, hosts and careers pages that link to Taleo. Both the modern job search and the classic career sections work.
- **Fresh data from the source.** The same job list the company's career site shows. No aggregator delay, no expired reposts.
- **Clean fields.** Title, location, country, department, organization, schedule, posting date and job number in the same columns for every company.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [Taleo Jobs Scraper - All Jobs from Any Oracle Taleo Career Site](https://apify.com/pipiagent/taleo-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `taleo-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | D.R. Horton, drhorton/2 | |
| `jobId`, `requisitionId` | 2605619 | |
| `title`, `department`, `team` | Architecture CAD Operator-Bend Oregon | |
| `location`, `locations` | Oregon-Bend | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | United States, US | Worked out from the location text, for example "TX-Arlington" or "Italy-La Spezia" |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | Only from the words "remote" or "hybrid" in the location or title; Taleo has no remote field |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | As text, only when the career section shows a salary (for example NATO) |
| `postedAt`, `updatedAt` | 2026-12-03T00:00:00Z | Posting date, ISO 8601 UTC (the day, without the time) |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that Taleo does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://drhorton.taleo.net/careersection/2/jobsearch.ftl",
        "https://nato.taleo.net/careersection/2/jobsearch.ftl"
    ],
    "maxJobsPerCompany": 10
}
```

Sales and manager jobs in Texas posted in the last 14 days:

```json
{
    "careerPages": [
        "https://drhorton.taleo.net/careersection/2/jobsearch.ftl"
    ],
    "titleKeywords": [
        "sales",
        "manager"
    ],
    "locations": [
        "Texas",
        "TX"
    ],
    "postedWithinDays": 14
}
```

## Output example

```json
{
    "company": "D.R. Horton",
    "companySlug": "drhorton/2",
    "ats": "Taleo",
    "jobId": "2605619",
    "title": "Architecture CAD Operator-Bend Oregon",
    "department": "Operations",
    "team": "Home Builder",
    "location": "Oregon-Bend",
    "locations": [
        "Oregon-Bend"
    ],
    "country": "United States",
    "countryCode": "US",
    "workplaceType": null,
    "isRemote": null,
    "employmentType": "Full-time",
    "seniority": null,
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2026-12-03T00:00:00Z",
    "updatedAt": null,
    "requisitionId": "2605619",
    "jobUrl": "https://drhorton.taleo.net/careersection/2/jobdetail.ftl?job=2605619&lang=en",
    "applyUrl": "https://drhorton.taleo.net/careersection/2/jobapply.ftl?job=2605619&lang=en",
    "description": "D.R. Horton, Inc., the largest homebuilder in the U.S., was founded in 1978 and is a publicly traded company on the New York Stock Exchange. ...",
    "careerPageUrl": "https://drhorton.taleo.net/careersection/2/jobsearch.ftl",
    "scrapedAt": "2026-12-04T11:57:27Z"
}
```

## How much does it cost?

You pay per saved job: **$1.00 per 1,000 jobs**. There is no start fee and no monthly rental. Filters run before jobs are saved, so you only pay for jobs that match.

| Run | Jobs | Cost |
|---|---|---|
| 10 newest jobs at 5 companies | 50 | $0.05 |
| All jobs at a mid-size company | 300 | $0.30 |
| All jobs at 20 companies, about 150 each | 3,000 | $3.00 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **You choose the companies.** This Actor reads the Taleo job boards you give it. It does not search every company on Taleo. To track a market, build a list of companies once and run it on a schedule.
- **Taleo Enterprise only.** Career sites on `company.taleo.net/careersection/...` are supported, and the same pages on a company's own domain (for example `careers.who.int/careersection/ex/jobsearch.ftl`). Taleo Business Edition (`*.tbe.taleo.net`) is a different system and is not supported. Oracle Recruiting Cloud (`*.oraclecloud.com/hcmUI/CandidateExperience/...`) is also a different system: this Actor skips it, but [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) reads it.
- **One career section per line.** A company can have several sections (external, internal, students, one per country). The Actor reads the one in the URL, or section `2` when the URL has none.
- **Descriptions need one request per job.** Taleo has no bulk feed with descriptions, so each job page is loaded. The Actor waits about a quarter of a second between requests to the same company, so 500 jobs with descriptions take about 3 to 4 minutes. Turn descriptions off when you only need the list.
- **Classic career sections are slower.** Some sections (often older or public sector ones, such as City of Chicago and NATO) have no job list feed, only a site map with job numbers. Then the title, location and date also come from each job page, so these sections always need one request per job, and jobs come in job number order (newest numbers first) instead of by posting date.
- **Fields depend on the company.** Each company chooses which columns and fields its career section shows. Department, organization, schedule and salary are filled only when the company shows them. Some classic sections do not show a location at all. On sections with a job list, fields that are not list columns (often department, organization and schedule) come from the job page, so they are filled only with descriptions on.
- **Company name** comes from the page title when it has one (for example "D.R. Horton"), otherwise from the host (for example "Chicago" from `chicago.taleo.net`).
- **Unavailable sections.** When Taleo shows "Career Section Unavailable" for a URL, the line is skipped with a warning. Check the section name in the URL.
- **Only Taleo.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[Taleo Jobs Scraper on Apify](https://apify.com/pipiagent/taleo-jobs-scraper)**
