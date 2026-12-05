# SuccessFactors Jobs Scraper

Get every open job from company career sites built on [SAP SuccessFactors](https://www.sap.com/products/hcm/recruiting-software.html) Career Site Builder, used by many large employers such as ZF, EY, Scotiabank, Deloitte Canada, Vestas and Tetra Pak. These sites usually live on the company's own domain (jobs.company.com). Add the career sites you care about and get one clean table of their jobs. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking and labour market research.

- **Works on the company's own domain.** Paste jobs.company.com or careers.company.com; the Actor recognises SuccessFactors sites and reads their public job list.
- **Fresh data from the source.** The same jobs the company's career site shows. No aggregator delay, no expired reposts.
- **Respects robots.txt.** Paths a site disallows are never requested.
- **Filters before you pay.** Job title keywords, locations, remote only, department and posted within the last N days. You are charged only for jobs that match.
- **No login, no API key and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [SuccessFactors Jobs Scraper - All Jobs from SAP Career Sites](https://apify.com/pipiagent/successfactors-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `successfactors-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting, with the same fields for every company:

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug` | ZF Group, jobs.zf.com | |
| `jobId`, `requisitionId` | 1454524733 | |
| `title`, `department`, `team` | Sales Enablement Head, IMEA | |
| `location`, `locations` | Pune, MH, IN | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | India, IN | From the location ("Pune, MH, IN" is India) or the job page |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | Only from the words "remote" or "hybrid" in the location or title |
| `employmentType`, `seniority` | Full-time | Normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | | Rarely published; as text when the site shows it |
| `postedAt`, `updatedAt` | 2026-12-04T02:01:00Z | Posting date on most sites, ISO 8601 UTC. Empty on sites that publish only a job feed without dates |
| `jobUrl`, `applyUrl` | | |
| `description`, `descriptionHtml` | | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

Fields that SuccessFactors does not provide for a job are `null`, so every record has the same columns.

## Input examples

The 10 newest jobs at each company:

```json
{
    "careerPages": [
        "https://jobs.zf.com",
        "https://careers.deloitte.ca"
    ],
    "maxJobsPerCompany": 10
}
```

Engineer and analyst jobs in Germany or Canada, posted in the last 14 days, without interns:

```json
{
    "careerPages": [
        "https://jobs.zf.com",
        "https://jobs.scotiabank.com"
    ],
    "titleKeywords": [
        "engineer",
        "analyst"
    ],
    "excludeTitleKeywords": [
        "intern"
    ],
    "locations": [
        "Germany",
        "Canada"
    ],
    "postedWithinDays": 14
}
```

## Output example

```json
{
    "company": "ZF Group",
    "companySlug": "jobs.zf.com",
    "ats": "SuccessFactors",
    "jobId": "1454524733",
    "title": "Sales Enablement Head, IMEA",
    "department": "Sales & Market",
    "team": null,
    "location": "Pune, MH, IN",
    "locations": [
        "Pune, MH, IN"
    ],
    "country": "India",
    "countryCode": "IN",
    "workplaceType": null,
    "isRemote": null,
    "employmentType": null,
    "seniority": "Professionals | Experienced",
    "salaryMin": null,
    "salaryMax": null,
    "salaryCurrency": null,
    "salaryPeriod": null,
    "salaryText": null,
    "postedAt": "2026-12-04T02:01:00Z",
    "updatedAt": null,
    "requisitionId": null,
    "jobUrl": "https://jobs.zf.com/job/Pune-Sales-Enablement-Head%2C-IMEA-MH-410501/1454524733/",
    "applyUrl": "https://jobs.zf.com/job/Pune-Sales-Enablement-Head%2C-IMEA-MH-410501/1454524733/",
    "description": "Req ID 92426 | Pune, India, ZF India Pvt. Ltd.\n\nJob Description\n\nAbout the Team:\nWe are looking for a new candidate for the position of Sales Enablement Head IMEA ...",
    "careerPageUrl": "https://jobs.zf.com",
    "scrapedAt": "2026-12-04T11:57:31Z"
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

- **You choose the companies.** This Actor reads the SuccessFactors job boards you give it. It does not search every company on SuccessFactors. To track a market, build a list of companies once and run it on a schedule.
- **Career Site Builder sites only.** The Actor reads the public pages that SuccessFactors career sites show to visitors: the job search list, the site map and the job pages. The old portals on `careerN.successfactors.com/career?company=...` forbid automated access in their robots.txt, so they are skipped with a warning. Most companies with such a portal also have a Career Site Builder site.
- **robots.txt is respected.** Every site's robots.txt is checked first and paths it disallows are never requested. Sites that block all automated visitors are skipped. SAP's own site jobs.sap.com, for example, shows a bot check and cannot be read.
- **Three kinds of sites, slightly different data.** Most sites have a job search list with posting dates (for example ZF, EY, Scotiabank). Newer sites load their list with scripts; for those the Actor reads the site's public job feed, which has titles, locations, departments and descriptions but no posting dates (for example Deloitte Canada), or the site map plus each job page (for example Vestas). **Posted within (days)** skips jobs without a date, so it returns nothing on feed-only sites.
- **Descriptions need one request per job** on sites with a search list or a site map. The Actor waits about a third of a second between requests to the same site, so 500 jobs with descriptions take about 3 to 4 minutes. Feed sites deliver descriptions in one download.
- **Order.** On sites with a search list, the newest jobs come first. Feed and site map sites keep the order of the feed, so **Max jobs per company** gives you any N jobs there, not the newest N.
- **Company name** comes from the job page or feed when available (for example "ZF Group"), otherwise from the domain (for example "Scotiabank" from `jobs.scotiabank.com`).
- **Fields depend on the company.** Department, career level and job type are filled only when the site shows them.
- **Only SuccessFactors.** Job boards on other systems are skipped with a warning. Use [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) for a mixed list.

---

Full documentation, all input options and a free trial: **[SuccessFactors Jobs Scraper on Apify](https://apify.com/pipiagent/successfactors-jobs-scraper)**
