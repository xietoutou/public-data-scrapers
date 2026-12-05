# Rozee.pk Jobs Scraper

Get job listings from [Rozee.pk](https://www.rozee.pk), Pakistan's largest job board. You get one clean table with the job title, company, city, salary in Pakistani rupees (PKR) when the ad shows it, experience, skills, gender requirement, posting and closing dates and the full job description.

Recruiters, staffing agencies, HR and salary analysts, job market researchers and job aggregators use it to see who is hiring in Pakistan, for which roles and skills, in which cities and at what pay.

- **Search like on the site, or take the whole board.** Keywords, cities, companies, remote or hybrid work, gender requirement, experience and posting date. With no keywords you get every open job (about 9,300).
- **Useful fields.** Salary in PKR, experience range, skills, education, gender requirement, city with coordinates, apply-before date, and where the job came from (Rozee copies many jobs from Indeed, BeBee and other sites).
- **Daily feed of new jobs.** Turn on **Only new jobs since the last run** and schedule the Actor; each run saves only jobs it has not saved before.
- **No login and no API key.** It runs through the standard Apify datacenter proxy, which is turned on by default.
- **Low price.** $0.60 per 1,000 jobs.

**Run it online, without code:** [Rozee.pk Jobs Scraper - Pakistan Job Listings](https://apify.com/pipiagent/rozee-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `rozee-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example | Notes |
|---|---|---|
| `jobId`, `title` | 1999776, Sales Executive | |
| `company`, `companyId`, `companyUrl`, `companyLogo` | Boost Lifestyle | Empty for confidential jobs. The company link and logo are only filled for jobs whose company has a real Rozee profile |
| `city`, `cities`, `province`, `country` | Karachi, [Karachi], Sindh, Pakistan | "All Cities" when the employer did not pick a city. `province` needs **Open each job page** |
| `latitude`, `longitude` | 24.888149, 67.130671 | The centre of the city, not the office address |
| `jobType`, `workMode` | First Shift (Day), Remote | `jobType` is the shift or contract type as Rozee shows it (full time, contract, internship, first shift and so on) |
| `experienceMin`, `experienceMax`, `experienceText` | 3, 5, "3 Years - 5 Years" | Years. "Fresh" is 0 |
| `salaryMin`, `salaryMax`, `salaryText`, `salaryCurrency`, `salaryDisclosed` | 50000, 50000, "PKR 50,000", PKR, true | Monthly salary as shown to visitors. Only when the ad shows it |
| `skills`, `education` | [Lead Generation, Negotiation Skills], bachelor degree | |
| `gender` | No Preference, Male, Female | The gender the employer asks for |
| `industry` | Information Technology | Only for jobs posted on Rozee itself, see the limits below |
| `minimumEducation`, `careerLevel`, `viewsCount` | Bachelors, Mid-Level, 195 | Need **Open each job page** |
| `postedAt`, `applyBefore` | 2026-11-29T01:45:01Z | ISO 8601 UTC |
| `listingType`, `source` | Copied from another site, Indeed | `listingType` is "Featured" or "Top" for paid ads and "Copied from another site" for jobs that Rozee copies from other job sites. `source` names that site |
| `description`, `descriptionHtml` | | Plain text. HTML optional with **Open each job page** |
| `searchKeyword`, `searchCity` | sales | The search that found the job |
| `jobUrl` | https://www.rozee.pk/sales-executive-karachi-jobs-1999776 | |

Fields that a job does not have are `null` or an empty list, so every record has the same columns.

## Input examples

Accountant jobs in Karachi and Lahore:

```json
{
    "keywords": ["accountant"],
    "cities": ["Karachi", "Lahore"],
    "maxItems": 200
}
```

Remote developer jobs that show a salary, with view counts and formatted descriptions:

```json
{
    "keywords": ["developer"],
    "workMode": "remote",
    "salaryOnly": true,
    "includeDetails": true,
    "maxItems": 100
}
```

Daily feed of new sales jobs for up to 2 years of experience:

```json
{
    "keywords": ["sales"],
    "experienceMax": 2,
    "postedWithinDays": 2,
    "onlyNew": true
}
```

The whole board (about 9,300 jobs). Always set **Max results** for this: an input with no search filters and no **Max results** is treated as a test run and saves only an example of 50 jobs.

```json
{
    "maxItems": 10000
}
```

## Output example

```json
{
    "jobId": 1999776,
    "title": "Sales Executive",
    "company": "Boost Lifestyle",
    "companyId": null,
    "companyUrl": null,
    "companyLogo": null,
    "city": "Karachi",
    "cities": ["Karachi"],
    "province": "Sindh",
    "country": "Pakistan",
    "latitude": 24.888149,
    "longitude": 67.130671,
    "jobType": "First Shift (Day)",
    "workMode": null,
    "experienceMin": 5,
    "experienceMax": 5,
    "experienceText": "5 Years",
    "salaryMin": 50000,
    "salaryMax": 50000,
    "salaryCurrency": "PKR",
    "salaryText": "PKR 50,000",
    "salaryDisclosed": true,
    "skills": ["Presentation Skills", "Negotiation Skills", "Customer Relationship Management", "Communication Skills", "Sales Experience", "Team Collaboration", "Product Demonstration", "Excel Proficiency", "Lead Generation", "Self-Motivation", "Sales forecasting and reporting"],
    "education": null,
    "minimumEducation": null,
    "careerLevel": "Mid-Level",
    "gender": "No Preference",
    "industry": null,
    "viewsCount": 195,
    "postedAt": "2026-11-29T01:45:01Z",
    "applyBefore": "2026-12-04T00:00:00Z",
    "listingType": "Copied from another site",
    "source": "Indeed",
    "description": "We are looking for a motivated Sales Executive to join our team and help drive business growth. The successful candidate will be responsible for identifying potential customers, generating qualified leads, and building a strong sales pipeline...",
    "searchKeyword": "sales",
    "searchCity": null,
    "jobUrl": "https://www.rozee.pk/sales-executive-karachi-jobs-1999776",
    "scrapedAt": "2026-12-04T11:28:05Z"
}
```

## How much does it cost?

You pay per saved job: **$0.60 per 1,000 jobs**. There is no start fee and no monthly rental. Filters are applied before saving, so you pay only for jobs that match. Descriptions and job page details are included at no extra charge.

| Run | Jobs | Cost |
|---|---|---|
| Daily feed of new jobs for one keyword | about 50 | $0.03 |
| One keyword, all matching jobs (for example "developer") | about 1,450 | $0.87 |
| The whole board | about 9,300 | $5.58 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **A proxy is needed.** Rozee.pk answers Apify's servers with a bot check unless the request goes through a proxy. The standard Apify datacenter proxy works and is turned on by default. Keep it on: without it, runs from Apify's servers are usually refused. Residential proxies are not supported and not needed.
- **A run stops when Rozee says stop.** Each run uses one proxy address. If Rozee.pk answers with its bot check, the Actor waits 30 seconds, tries once more, and then ends the run with the jobs saved so far instead of switching to other addresses. In our tests this did not happen in normal runs.
- **Speed.** Search pages hold 20 jobs and the Actor reads them one after another, about 2 to 3 seconds per page through the proxy. That is roughly 400 to 500 jobs per minute (in our test, 25 pages of a 1,447-job search were read in 60 seconds). **Open each job page** needs one more request per job, about 20 to 25 jobs per minute. The whole board (about 9,300 jobs) takes roughly 20 to 25 minutes without job pages; with job pages it would take 6 to 8 hours (raise the run timeout if you add job pages).
- **No date order.** Rozee sorts its search by relevance, not by date, and cannot sort by date. **Posted within (days)** and **Only new jobs** therefore still read the whole search, and you pay only for the jobs that are saved.
- **Most jobs are copied from other sites.** In our tests 89% of jobs on Rozee.pk were copied from sites such as Indeed, BeBee, BrightSpyre and Jobz.pk (`listingType` "Copied from another site", `source` names the site). The rest are paid "Featured" and "Top" ads, mostly through Rozee's RozeeGPT service. For copied jobs Rozee fills in "Business Development" as the industry and a placeholder company profile, so the Actor leaves `industry`, `companyId` and `companyUrl` empty for them.
- **Featured and Top jobs open on RozeeGPT.** Their `jobUrl` on Rozee.pk forwards to r.rozeegpt.ai, so **Open each job page** cannot add view counts or career level for them. In a "sales" test this was 20 of 50 jobs.
- **Salaries are shown for fewer than half of the jobs** (34% to 45% in our samples). When the ad hides the salary, the salary fields are empty. Salaries are monthly amounts as the ad states them.
- **Experience on copied jobs** is often a round default such as "5 Years". It is what Rozee shows, but treat it with care.
- **Cities are exact.** A city filter returns jobs filed under that city. Jobs listed as "All Cities" (about 1 in 10 on the board, and most remote jobs) only come back when **Cities** is empty. For example, remote "data scientist" jobs in Lahore returned 0 jobs because the remote ones are filed under "All Cities".
- **Max results counts all searches together.** Keywords and cities are read one after another, so with a low **Max results** the first keyword can fill the whole run.
- **Odd matches.** For a keyword with no real match, Rozee's search sometimes returns one unrelated job.
- **Applicant counts, recruiter names and contact details are not included.** Rozee shows them only to logged-in users, and the Actor does not log in.
- **This is unofficial.** The Actor is not made by, endorsed by or connected to Rozee.pk or RozeeGPT.

---

Full documentation, all input options and a free trial: **[Rozee.pk Jobs Scraper on Apify](https://apify.com/pipiagent/rozee-jobs-scraper)**
