# Workable Jobs Scraper

Get every open job from companies that hire on [Workable](https://www.workable.com), the recruiting system used by thousands of startups and mid-size companies such as Hugging Face. Add the companies you care about and get one clean table of their jobs, straight from their official apply.workable.com boards. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking and job boards.

- **Any Workable board.** Company ids, apply.workable.com URLs, old style company.workable.com boards, single job links and careers pages that link to Workable.
- **Fresh data from the source.** The same feed the company's careers page reads from. No aggregator delay, no expired reposts.
- **Fast.** One request per company, descriptions included. Most boards finish in a few seconds.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [Workable Jobs Scraper - All Jobs from apply.workable.com](https://apify.com/pipiagent/workable-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `workable-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | Hugging Face, huggingface | |
| `jobId`, `requisitionId` | 2F83B48969 | |
| `title`, `department`, `team` | Senior Software Engineer, Bot Detection (Client-Side & Signals) - EMEA Remote | |
| `location`, `locations` | France | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | France, FR | From Workable |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | From Workable (remote or not); hybrid is not a separate field |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | Workable does not publish structured pay in its job list; look in the description |
| `postedAt`, `updatedAt` | 2026-11-20T00:00:00Z | Published date, ISO 8601 UTC (the day) |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that Workable does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://apply.workable.com/huggingface",
        "skroutz"
    ],
    "maxJobsPerCompany": 10
}
```

Engineering and product jobs in the US or remote, posted in the last 14 days, without interns:

```json
{
    "careerPages": [
        "https://apply.workable.com/huggingface",
        "skroutz"
    ],
    "titleKeywords": [
        "engineer",
        "product manager"
    ],
    "excludeTitleKeywords": [
        "intern"
    ],
    "locations": [
        "United States",
        "Remote"
    ],
    "postedWithinDays": 14
}
```

## Output example

```json
{
    "company": "Hugging Face",
    "companySlug": "huggingface",
    "ats": "Workable",
    "jobId": "2F83B48969",
    "title": "Senior Software Engineer, Bot Detection (Client-Side & Signals) - EMEA Remote",
    "department": "Product",
    "team": null,
    "location": "France",
    "locations": [
        "France"
    ],
    "country": "France",
    "countryCode": "FR",
    "workplaceType": "remote",
    "isRemote": true,
    "employmentType": "Full-time",
    "seniority": "Mid-Senior level",
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2026-11-20T00:00:00Z",
    "updatedAt": null,
    "requisitionId": null,
    "jobUrl": "https://apply.workable.com/huggingface/j/2F83B48969/",
    "applyUrl": "https://apply.workable.com/j/2F83B48969/apply",
    "description": "At Hugging Face, we're on a journey to democratize good AI. ...",
    "careerPageUrl": "https://apply.workable.com/huggingface",
    "scrapedAt": "2026-12-05T05:35:53Z"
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

- **You choose the companies.** This Actor reads the Workable job boards you give it. It does not search every company on Workable. To track a market, build a list of companies once and run it on a schedule.
- **No salary fields.** Workable's public job list does not include pay ranges; some companies write them in the description.
- **Remote yes or no.** Workable marks remote jobs, but has no separate hybrid value. Hybrid is set only when the title or location says so.
- **Only Workable.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[Workable Jobs Scraper on Apify](https://apify.com/pipiagent/workable-jobs-scraper)**
