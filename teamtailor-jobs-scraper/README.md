# Teamtailor Jobs Scraper

Get every open job from companies that hire on [Teamtailor](https://www.teamtailor.com), the recruiting system behind many careers sites in Sweden, the Nordics and the rest of Europe, such as Oatly. Add the companies you care about and get one clean table of their jobs. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking and job boards.

- **Any Teamtailor career site.** company.teamtailor.com addresses, careers sites on the company's own domain that are powered by Teamtailor, and single job links.
- **Fresh data from the source.** The same job feed the company's careers site uses. No aggregator delay, no expired reposts.
- **Fast.** One request per company, descriptions included.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [Teamtailor Jobs Scraper - All Jobs from Teamtailor Career Sites](https://apify.com/pipiagent/teamtailor-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `teamtailor-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | Oatly AB, oatly | |
| `jobId`, `requisitionId` | 8840800 | |
| `title`, `department`, `team` | Business Developer OOH at Oatly Czech Republic, Prauge | |
| `location`, `locations` | Prague, Czechia | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | Czechia, CZ | From Teamtailor |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | From Teamtailor (remote, hybrid or on-site) when the company sets it |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | Teamtailor does not publish structured pay in its job feed; look in the description |
| `postedAt`, `updatedAt` | 2026-12-04T08:34:26Z | Published date, ISO 8601 UTC |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that Teamtailor does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://oatly.teamtailor.com"
    ],
    "maxJobsPerCompany": 10
}
```

Sales and marketing jobs in Sweden or Czechia, posted in the last 30 days, without interns:

```json
{
    "careerPages": [
        "https://oatly.teamtailor.com"
    ],
    "titleKeywords": [
        "sales",
        "marketing"
    ],
    "excludeTitleKeywords": [
        "intern"
    ],
    "locations": [
        "Sweden",
        "Czechia"
    ],
    "postedWithinDays": 30
}
```

## Output example

```json
{
    "company": "Oatly AB",
    "companySlug": "oatly",
    "ats": "Teamtailor",
    "jobId": "8840800",
    "title": "Business Developer OOH at Oatly Czech Republic, Prauge",
    "department": "Sales & Commercial",
    "team": "OOH Business Development",
    "location": "Prague, Czechia",
    "locations": [
        "Prague, Czechia"
    ],
    "country": "Czechia",
    "countryCode": "CZ",
    "workplaceType": "onsite",
    "isRemote": false,
    "employmentType": null,
    "seniority": null,
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2026-12-04T08:34:26Z",
    "updatedAt": null,
    "requisitionId": null,
    "jobUrl": "https://careers.oatly.com/jobs/8840800-business-developer-ooh-at-oatly-czech-republic-prauge",
    "applyUrl": "https://careers.oatly.com/jobs/8840800-business-developer-ooh-at-oatly-czech-republic-prauge",
    "description": "Hello, potential future Oatly employee!\n\nIt's us. The original oat drink company. ...",
    "careerPageUrl": "https://oatly.teamtailor.com",
    "scrapedAt": "2026-12-05T05:36:00Z"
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

- **You choose the companies.** This Actor reads the Teamtailor job boards you give it. It does not search every company on Teamtailor. To track a market, build a list of companies once and run it on a schedule.
- **No employment type or salary fields** in Teamtailor's public job feed. Some companies write them in the description.
- **Job links point to the company's careers site** when it has its own domain (for example careers.oatly.com), as on the site itself.
- **Only Teamtailor.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[Teamtailor Jobs Scraper on Apify](https://apify.com/pipiagent/teamtailor-jobs-scraper)**
