# BambooHR Jobs Scraper

Get every open job from companies that hire on [BambooHR](https://www.bamboohr.com), the HR software used by thousands of small and mid-size companies, especially in the US, such as Fly.io and Bitly. Add the companies you care about and get one clean table of their jobs, straight from their official BambooHR career pages. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking and job boards.

- **Any BambooHR career page.** Company ids, company.bamboohr.com/careers URLs and single job links.
- **Fresh data from the source.** The same job list the company's career page shows. No aggregator delay, no expired reposts.
- **Company names included.** The real company name from BambooHR, not just the subdomain.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [BambooHR Jobs Scraper - All Jobs from BambooHR Career Pages](https://apify.com/pipiagent/bamboohr-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `bamboohr-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | fly.io, flyio | |
| `jobId`, `requisitionId` | 36 | |
| `title`, `department`, `team` | Developer Relations Engineer | |
| `location`, `locations` | None | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | None, None | From BambooHR when the company fills it in; often empty for remote jobs |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | From BambooHR (remote, hybrid or on-site) |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | BambooHR does not publish structured pay in its job list; look in the description |
| `postedAt`, `updatedAt` | 2024-03-01T00:00:00Z | Posted date, ISO 8601 UTC (the day); needs descriptions on or a posted-within filter |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that BambooHR does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://flyio.bamboohr.com/careers",
        "bitly"
    ],
    "maxJobsPerCompany": 10
}
```

Remote engineer and manager jobs posted in the last year, without interns:

```json
{
    "careerPages": [
        "https://flyio.bamboohr.com/careers",
        "bitly"
    ],
    "titleKeywords": [
        "engineer",
        "manager"
    ],
    "excludeTitleKeywords": [
        "intern"
    ],
    "remoteOnly": true,
    "postedWithinDays": 365
}
```

## Output example

```json
{
    "company": "fly.io",
    "companySlug": "flyio",
    "ats": "BambooHR",
    "jobId": "36",
    "title": "Developer Relations Engineer",
    "department": "Engineering",
    "team": null,
    "location": null,
    "locations": [],
    "country": null,
    "countryCode": null,
    "workplaceType": "remote",
    "isRemote": true,
    "employmentType": "US Employee",
    "seniority": "Experienced",
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2024-03-01T00:00:00Z",
    "updatedAt": null,
    "requisitionId": null,
    "jobUrl": "https://flyio.bamboohr.com/careers/36",
    "applyUrl": "https://flyio.bamboohr.com/careers/36",
    "description": "We're Fly.io, and we're building a new public cloud. ...",
    "careerPageUrl": "https://flyio.bamboohr.com",
    "scrapedAt": "2026-12-08T20:09:36Z"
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

- **You choose the companies.** This Actor reads the BambooHR job boards you give it. It does not search every company on BambooHR. To track a market, build a list of companies once and run it on a schedule.
- **Descriptions and dates need one request per job.** The BambooHR job list has only titles, departments and locations. Turn descriptions off when you only need those.
- **Employment type is the company's own label** when it is not a standard one (for example "US Employee").
- **Old postings stay open.** Some companies keep evergreen roles open for years; use the posted-within filter to skip them.
- **Only BambooHR.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[BambooHR Jobs Scraper on Apify](https://apify.com/pipiagent/bamboohr-jobs-scraper)**
