# Personio Jobs Scraper

Get every open job from companies that hire on [Personio](https://www.personio.com), the HR and recruiting software used by many German and European small and mid-size companies. Add the companies you care about and get one clean table of their jobs, straight from their official jobs.personio.de career pages. Use it for recruiting and sourcing, sales prospecting in the DACH market (a company that hires is a company that buys), competitor tracking and job boards.

- **Any Personio career page.** Company ids, jobs.personio.de and jobs.personio.com URLs and single job links.
- **Fresh data from the source.** The same job feed the company's career page reads from. No aggregator delay, no expired reposts.
- **Fast.** One request per company, descriptions included.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [Personio Jobs Scraper - All Jobs from jobs.personio.de](https://apify.com/pipiagent/personio-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `personio-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | ottonova Technology Services GmbH, ottonova | |
| `jobId`, `requisitionId` | 2902591 | |
| `title`, `department`, `team` | (Senior) Application Engineer (m/w/d) - Versicherungssystem | |
| `location`, `locations` | München | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | Germany, DE | Worked out from the office name |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | Only from the words "remote" or "hybrid" in the office or title |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | Only when the company publishes a pay range, which some Personio companies do |
| `postedAt`, `updatedAt` | 2026-11-24T10:03:55Z | Created date, ISO 8601 UTC |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that Personio does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://ottonova.jobs.personio.de"
    ],
    "maxJobsPerCompany": 10
}
```

Engineer and manager jobs in Munich or Berlin, posted in the last 30 days, without working students and interns:

```json
{
    "careerPages": [
        "https://ottonova.jobs.personio.de"
    ],
    "titleKeywords": [
        "engineer",
        "manager"
    ],
    "excludeTitleKeywords": [
        "werkstudent",
        "intern"
    ],
    "locations": [
        "M\u00fcnchen",
        "Berlin"
    ],
    "postedWithinDays": 30
}
```

## Output example

```json
{
    "company": "ottonova Technology Services GmbH",
    "companySlug": "ottonova",
    "ats": "Personio",
    "jobId": "2902591",
    "title": "(Senior) Application Engineer (m/w/d) - Versicherungssystem",
    "department": "IT",
    "team": "Technology",
    "location": "München",
    "locations": [
        "München"
    ],
    "country": "Germany",
    "countryCode": "DE",
    "workplaceType": null,
    "isRemote": null,
    "employmentType": "Full-time",
    "seniority": "Experienced",
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2026-11-24T10:03:55Z",
    "updatedAt": null,
    "requisitionId": null,
    "jobUrl": "https://ottonova.jobs.personio.de/job/2902591",
    "applyUrl": "https://ottonova.jobs.personio.de/job/2902591#apply",
    "description": "DEIN TEAM\n\nottonova ist eine digitale private Krankenversicherung ...",
    "careerPageUrl": "https://ottonova.jobs.personio.de",
    "scrapedAt": "2026-12-05T05:36:47Z"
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

- **You choose the companies.** This Actor reads the Personio job boards you give it. It does not search every company on Personio. To track a market, build a list of companies once and run it on a schedule.
- **Job texts are in the language the company writes in**, often German. Location names stay as the company writes them (München, Köln).
- **Country comes from the office name.** Personio gives an office such as "Munich" or "Remote", not a country. The country is worked out from it, which is right in most cases.
- **Company name** comes from Personio and can include the legal form or an internal number, as the company set it up.
- **Boards without open jobs** return nothing for that company, with a warning.
- **Only Personio.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[Personio Jobs Scraper on Apify](https://apify.com/pipiagent/personio-jobs-scraper)**
