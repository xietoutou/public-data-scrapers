# SmartRecruiters Jobs Scraper

Get every open job from companies that hire on [SmartRecruiters](https://www.smartrecruiters.com), the recruiting system used by many large employers such as Bosch, Ubisoft and Experian. Add the companies you care about and get one clean table of their jobs, straight from their official SmartRecruiters job lists. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking and labour market research.

- **Any SmartRecruiters company.** Company ids, careers.smartrecruiters.com and jobs.smartrecruiters.com URLs, single job links and careers pages that link to SmartRecruiters.
- **Fresh data from the source.** The same job list the company's careers page shows. No aggregator delay, no expired reposts.
- **Rich fields.** Department, career level, employment type, workplace type (remote, hybrid, on-site) and reference number for most jobs.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [SmartRecruiters Jobs Scraper - All Jobs from Any Company](https://apify.com/pipiagent/smartrecruiters-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `smartrecruiters-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | Bosch Group, BoschGroup | |
| `jobId`, `requisitionId` | 744000165343269 | |
| `title`, `department`, `team` | Mechanical Engineer (VS9) | |
| `location`, `locations` | Ciudad Juarez, CHIHUAHUA, Mexico | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | Mexico, MX | From SmartRecruiters |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | From SmartRecruiters (remote, hybrid or on-site) |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | SmartRecruiters does not publish structured pay; look in the description |
| `postedAt`, `updatedAt` | 2026-12-04T23:57:12Z | Release date, ISO 8601 UTC |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that SmartRecruiters does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://careers.smartrecruiters.com/BoschGroup",
        "Ubisoft2"
    ],
    "maxJobsPerCompany": 10
}
```

Engineer jobs in Germany or Mexico, posted in the last 14 days, without interns:

```json
{
    "careerPages": [
        "https://careers.smartrecruiters.com/BoschGroup"
    ],
    "titleKeywords": [
        "engineer"
    ],
    "excludeTitleKeywords": [
        "intern"
    ],
    "locations": [
        "Germany",
        "Mexico"
    ],
    "postedWithinDays": 14
}
```

## Output example

```json
{
    "company": "Bosch Group",
    "companySlug": "BoschGroup",
    "ats": "SmartRecruiters",
    "jobId": "744000165343269",
    "title": "Mechanical Engineer (VS9)",
    "department": "Education",
    "team": null,
    "location": "Ciudad Juarez, CHIHUAHUA, Mexico",
    "locations": [
        "Ciudad Juarez, CHIHUAHUA, Mexico"
    ],
    "country": "Mexico",
    "countryCode": "MX",
    "workplaceType": "onsite",
    "isRemote": false,
    "employmentType": "Full-time",
    "seniority": "Associate",
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2026-12-04T23:57:12Z",
    "updatedAt": null,
    "requisitionId": "REF302500A",
    "jobUrl": "https://jobs.smartrecruiters.com/BoschGroup/744000165343269-mechanical-engineer-vs9-",
    "applyUrl": "https://jobs.smartrecruiters.com/BoschGroup/744000165343269-mechanical-engineer-vs9-?oga=true",
    "description": "Company Description\n\nBosch fue fundada en Stuttgart en 1886 por Robert Bosch (1861-1942) ...",
    "careerPageUrl": "https://careers.smartrecruiters.com/BoschGroup",
    "scrapedAt": "2026-12-05T05:36:37Z"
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

- **You choose the companies.** This Actor reads the SmartRecruiters job boards you give it. It does not search every company on SmartRecruiters. To track a market, build a list of companies once and run it on a schedule.
- **Descriptions need one request per job.** The SmartRecruiters job list has no descriptions, so each job is loaded once more. Turn descriptions off when you only need titles, locations and links.
- **Company id is case sensitive.** Copy it from the URL as it is.
- **Descriptions are in the language the company wrote them in.** Large employers often post the same role in several languages.
- **Only SmartRecruiters.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[SmartRecruiters Jobs Scraper on Apify](https://apify.com/pipiagent/smartrecruiters-jobs-scraper)**
