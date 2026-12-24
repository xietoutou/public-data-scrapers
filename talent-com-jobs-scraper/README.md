# Talent.com Jobs Scraper

Get job listings from [Talent.com](https://www.talent.com), a job search site that collects jobs from thousands of job boards and company career pages in 77 countries. You get one clean table with the job title, company, location, salary (with minimum, maximum, currency and period when the job shows it), job type, posting date, description, the site the job came from and the link to apply.

Recruiters, staffing agencies, HR and salary analysts, job market researchers and job board owners use it to see who is hiring, for which roles, where, and at what pay, in many countries at once.

- **77 countries, one Actor.** Pick the country site (for example the United States, the United Kingdom, Canada, Germany, France, India or Australia), then search by keyword and city, region or postcode.
- **The site's own filters.** Date posted, distance from the city, job type, remote jobs, Quick Apply jobs and company. You can also paste search links copied from Talent.com.
- **Salary split into numbers.** `salaryMin`, `salaryMax`, `salaryCurrency` and `salaryPeriod` (hour, day, week, month or year), next to the salary text.
- **Full descriptions when you want them.** Turn on **Open each job page** to get the full job description, as plain text and optionally as HTML.
- **No login, no API key and no proxy needed.**
- **Low price.** $0.90 per 1,000 jobs.

**Run it online, without code:** [Talent.com Jobs Scraper - Job Listings from 77 Countries](https://apify.com/pipiagent/talent-com-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `talent-com-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example | Notes |
|---|---|---|
| `jobId`, `title`, `normalizedTitle` | 649677877755314419, Python Backend Developer | `normalizedTitle` is Talent.com's cleaned-up title |
| `company` | Randstad Technologies Recruitment | |
| `location`, `city`, `region`, `country`, `countryCode` | London, London, UK / London / England / United Kingdom / GB | `location` is the text of the job ad, the others are Talent.com's map of it |
| `latitude`, `longitude` | 51.5072178, -0.1275862 | Often the centre of the city, not the office address |
| `workplace`, `isRemote` | remote, true | `workplace` is "remote" when Talent.com marks the job as remote |
| `salaryText`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | "£55,000 - £60,000 yearly", 55000, 60000, GBP, year | Only when the job shows a salary. When the job gives one number, it is in `salaryMax` and `salaryMin` is empty |
| `jobType`, `jobTypes` | "Permanent, Full-time", [Permanent, Full-time] | Empty when the job does not say |
| `postedAt` | 2026-12-10T11:14:10Z | The date Talent.com shows as "Last updated", ISO 8601 UTC |
| `descriptionSnippet` | "Python Backend Developer Position Overview..." | The short text from the search results (about 300 characters) |
| `description`, `descriptionHtml` | | Full description. Needs **Open each job page** (the first job of every results page has it anyway) |
| `source`, `sourceDomain` | Click To Hired, jobswipe.net | The partner that sent the job to Talent.com, and the website of the apply link |
| `applyType`, `applyUrl` | On the employer or job board site, https://www.jobswipe.net/exit/?jobHash=... | `applyType` is "Quick Apply on Talent.com" for jobs you can apply to on Talent.com |
| `isPromoted` | true | Jobs that Talent.com marks as promoted (paid placement) |
| `occupationCode`, `language` | 15-1252.00, en | `occupationCode` is the US O*NET occupation code that Talent.com gives the job |
| `jobUrl` | https://uk.talent.com/view?id=649677877755314419 | The job page on Talent.com |
| `searchKeyword`, `searchLocation`, `searchCountry`, `searchPage`, `position` | python, London, gb, 1, 8 | The search that found the job and its place in the results |
| `scrapedAt` | 2026-12-12T05:52:30Z | |

Fields that a job does not have are `null` or an empty list, so every record has the same columns. Text stays in the language of the job ad.

**Step-by-step tutorial:** [Salary Benchmarks from Real Job Ads - Export Talent.com Listings from 77 Countries to pandas](https://dev.to/frank0306_2838afa1791aac9/salary-benchmarks-from-real-job-ads-export-talentcom-listings-from-77-countries-to-pandas-3bpo)

## Input examples

Python jobs in London with full descriptions:

```json
{
    "keywords": ["python"],
    "country": "gb",
    "locations": ["London"],
    "includeDetails": true,
    "maxItems": 100
}
```

Part-time nurse jobs in Texas posted in the last 7 days:

```json
{
    "keywords": ["nurse", "medical assistant"],
    "country": "us",
    "locations": ["Texas"],
    "jobType": "part-time",
    "datePosted": "7"
}
```

Remote developer jobs in Germany that show a salary:

```json
{
    "keywords": ["developer"],
    "country": "de",
    "remoteOnly": true,
    "salaryOnly": true
}
```

Search links copied from Talent.com (the filters in the link are kept):

```json
{
    "searchUrls": [
        "https://www.talent.com/jobs?k=nurse&l=Texas&job_type=part-time",
        "https://ca.talent.com/jobs?k=developer&l=Toronto&radius=10"
    ]
}
```

An empty input runs an example search: 50 "software engineer" jobs in the United States.

## Output example

A job from the "python" search in London with **Open each job page** on (description shortened here):

```json
{
    "jobId": "649677877755314419",
    "title": "Python Backend Developer",
    "normalizedTitle": "Python Backend Developer",
    "company": "Randstad Technologies Recruitment",
    "location": "London, London, UK",
    "city": "London",
    "region": "England",
    "countryCode": "GB",
    "country": "United Kingdom",
    "latitude": 51.5072178,
    "longitude": -0.1275862,
    "workplace": null,
    "isRemote": false,
    "salaryText": "£55,000 - £60,000 yearly",
    "salaryMin": 55000,
    "salaryMax": 60000,
    "salaryCurrency": "GBP",
    "salaryPeriod": "year",
    "jobType": "Permanent, Full-time",
    "jobTypes": ["Permanent", "Full-time"],
    "postedAt": "2026-12-10T11:14:10Z",
    "descriptionSnippet": "Python Backend Developer Position Overview Location: United Kingdom Work Arrangement: Hybrid (3 days per week in London) Employment Type: Permanent / Full-Time Experience Required: 5 to 7 years Role Summary We are seeking a seasoned Python Backend Developer with extensive expertise in creating s...",
    "description": "Python Backend Developer Position Overview Location: United Kingdom Work Arrangement: Hybrid (3 days per week in London) Employment Type: Permanent / Full-Time Experience Required: 5 to 7 years Role Summary We are seeking a seasoned Python Backend Developer with extensive expertise in creating secur...",
    "occupationCode": "15-1252.00",
    "category": null,
    "language": "en",
    "source": "Click To Hired",
    "sourceDomain": "jobswipe.net",
    "applyType": "On the employer or job board site",
    "isPromoted": true,
    "jobUrl": "https://uk.talent.com/view?id=649677877755314419",
    "applyUrl": "https://www.jobswipe.net/exit/?jobHash=3F35DA308C3F093612B1369479473734&utm_medium=aggregator&source=CLICKTH-TA&utm_campaign=CLICKTH-TA",
    "searchKeyword": "python",
    "searchLocation": "London",
    "searchCountry": "gb",
    "searchPage": 1,
    "position": 8,
    "scrapedAt": "2026-12-12T05:52:30Z"
}
```

## How much does it cost?

You pay per saved job: **$0.90 per 1,000 jobs**. There is no start fee and no monthly rental. Filters are applied before saving, so you pay only for jobs that match. Full descriptions from **Open each job page** cost nothing extra; they only make the run slower.

| Run | Jobs | Cost |
|---|---|---|
| Example run (empty input) | 50 | $0.045 |
| One keyword in one country, every job Talent.com shows | about 170 | $0.15 |
| 10 keywords in 5 cities | about 5,000 | $4.50 |
| 10,000 jobs | 10,000 | $9.00 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **About 170 jobs per search.** Talent.com shows at most 9 result pages (about 165 to 175 jobs) for one keyword and one location, even when it has many more matching jobs. We saw this both from our own computer and from Apify's servers. To get more jobs, split the search: add more keywords (for example "registered nurse", "nurse practitioner") or more locations (states, regions or cities). Each keyword and location pair is searched separately and duplicate jobs are removed.
- **Each country is its own site.** A search on the US site returns US jobs only. To cover several countries, run the Actor once per country, or paste search links from several country sites into **Talent.com search URLs**.
- **Unknown locations fall back to the whole country.** If Talent.com does not recognise a location, it searches the whole country. The run log says so when this happens.
- **Some filters exist only in some countries.** Talent.com offers **Job type** only in the United States, Canada and the United Kingdom, and **Remote jobs only** and **Quick Apply jobs only** only in the US, Canada, the UK, India, Germany, France, Spain, Italy, the Netherlands and Switzerland. In other countries the Actor checks the job data itself, which can miss jobs that do not state their type.
- **Salaries are shown for a minority of jobs.** In our tests 10% to 20% of jobs had a salary. When a job gives only one number (for example "£80,000 yearly"), it is in `salaryMax` and `salaryMin` is empty. Talent.com's own salary estimates are not included.
- **Some descriptions are short even on the job page.** Some partner sites send Talent.com only the start of the description, ending with "...". In a London test this was 8 of 20 jobs. The full text is then on the apply link.
- **Speed.** Search pages hold 20 jobs and are read about one per second, so a run without job pages saves roughly 600 to 1,000 jobs per minute. **Open each job page** adds one request per job: about 35 to 45 jobs per minute.
- **The apply link may be a tracking link.** `applyUrl` is the link Talent.com sends you to. It often goes through a job board or ad network before reaching the employer.
- **The same job can appear twice** when two partners send it with slightly different company names. The Actor removes exact duplicates (same job ID) only.
- **Max results counts all searches together.** Search links run first, then keywords and locations one after another, so with a low **Max results** the first search can fill the whole run.
- **A run stops when Talent.com says stop.** The Actor uses one connection for the whole run and waits about one second between pages. If Talent.com answers with a block page, the run ends with the jobs saved so far instead of trying other addresses. This did not happen in our tests.
- **The company filter needs the full name.** **Company** uses Talent.com's own filter, which matches the whole company name as Talent.com shows it (capital letters do not matter). "Experian" works, "Exper" finds nothing. In a test, "Hays" for accountants in Sydney found no jobs.
- **No contact details.** Recruiter names, emails and phone numbers are not shown on Talent.com, so they are not included.

---

Full documentation, all input options and a free trial: **[Talent.com Jobs Scraper on Apify](https://apify.com/pipiagent/talent-com-jobs-scraper)**
