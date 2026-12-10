# Recruitee Jobs Scraper

Get every open job from companies that hire on [Recruitee](https://recruitee.com), the recruiting system used by many European startups and scale-ups such as bunq and Channable. Add the companies you care about and get one clean table of their jobs, straight from their official Recruitee career sites. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking and job boards.

- **Any Recruitee career site.** company.recruitee.com addresses, careers sites on the company's own domain that are powered by Recruitee, and single job links.
- **Fresh data from the source.** The same job feed the company's careers site reads from. No aggregator delay, no expired reposts.
- **Fast.** One request per company, descriptions included.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [Recruitee Jobs Scraper - All Jobs from Recruitee Career Sites](https://apify.com/pipiagent/recruitee-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `recruitee-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | bunq, bunq | |
| `jobId`, `requisitionId` | 2759951 | |
| `title`, `department`, `team` | Branch Manager, Belgium & Ireland | |
| `location`, `locations` | Brussels, Brussels, Belgium | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | Belgium, BE | From Recruitee |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | From Recruitee (remote, hybrid or on-site) |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | Only when the company publishes a pay range in Recruitee |
| `postedAt`, `updatedAt` | 2026-10-30T15:07:00Z | Published date, ISO 8601 UTC |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that Recruitee does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://bunq.recruitee.com",
        "channable"
    ],
    "maxJobsPerCompany": 10
}
```

Manager and engineer jobs in the Netherlands or Belgium, posted in the last 30 days, without interns:

```json
{
    "careerPages": [
        "https://bunq.recruitee.com",
        "channable"
    ],
    "titleKeywords": [
        "manager",
        "engineer"
    ],
    "excludeTitleKeywords": [
        "intern"
    ],
    "locations": [
        "Netherlands",
        "Belgium"
    ],
    "postedWithinDays": 30
}
```

## Output example

```json
{
    "company": "bunq",
    "companySlug": "bunq",
    "ats": "Recruitee",
    "jobId": "2759951",
    "title": "Branch Manager, Belgium & Ireland",
    "department": "Support & Operations",
    "team": null,
    "location": "Brussels, Brussels, Belgium",
    "locations": [
        "Brussels, Brussels, Belgium"
    ],
    "country": "Belgium",
    "countryCode": "BE",
    "workplaceType": "hybrid",
    "isRemote": false,
    "employmentType": "Full-time",
    "seniority": "Experienced",
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2026-10-30T15:07:00Z",
    "updatedAt": "2026-10-30T15:07:00Z",
    "requisitionId": null,
    "jobUrl": "https://careers.bunq.com/o/branch-manager-belgium-ireland-1",
    "applyUrl": "https://careers.bunq.com/o/branch-manager-belgium-ireland-1/c/new",
    "description": "At bunq, we're on a mission to Make Life Easy for our users by creating the most user-centric banking experience ...",
    "careerPageUrl": "https://bunq.recruitee.com",
    "scrapedAt": "2026-12-08T20:09:42Z"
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

- **You choose the companies.** This Actor reads the Recruitee job boards you give it. It does not search every company on Recruitee. To track a market, build a list of companies once and run it on a schedule.
- **Salary only when published.** Many companies leave the Recruitee salary fields empty; some write pay in the description.
- **Job links point to the company's careers site** when it has its own domain (for example careers.bunq.com), as on the site itself.
- **Only Recruitee.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[Recruitee Jobs Scraper on Apify](https://apify.com/pipiagent/recruitee-jobs-scraper)**
