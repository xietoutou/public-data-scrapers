# eJobs.ro Jobs Scraper

Extract job listings from [eJobs.ro](https://www.ejobs.ro), Romania's largest job board with about 16,000 open jobs. Search by keyword, city or county, department, industry, career level, job type, remote work and salary. Recruiters, HR teams, salary researchers, job market analysts and lead generation teams use it to follow hiring in Romania without copying ads by hand.

- **All the filters of the eJobs search.** Keywords, cities and counties, departments, industries, career levels, job types, remote jobs and jobs with a published salary.
- **Salary as numbers.** When an ad shows its salary, you get the minimum, the maximum and the currency (RON, EUR or USD) as separate fields, ready for spreadsheets.
- **Full job details on request.** Turn on one switch to add the full description, benefits, skills, languages, education, work model (office, hybrid or remote), street address and map coordinates.
- **Clean English field names.** Ad text stays in its original language (mostly Romanian), while categories such as career level and department come in English.
- **No login and no proxy needed.** Press Start and get data.
- **Low price.** $0.90 per 1,000 jobs.

**Run it online, without code:** [eJobs.ro Jobs Scraper - Romania Job Listings & Salaries](https://apify.com/pipiagent/ejobs-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `ejobs-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field group | Fields |
|---|---|
| Job | `jobId`, `title`, `url`, `positions` (number of openings), `isNew` |
| Company | `company`, `companyId`, `companyUrl`, `companyLogo`, `companyVerified` |
| Place | `location`, `locations`, `counties`, `remote`; with job pages also `workModel`, `address`, `latitude`, `longitude` |
| Salary | `salaryText`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryType` |
| Categories | `jobTypes`, `careerLevels`, `departments`, `industries` |
| Dates | `postedAt` (last published or refreshed), `expiresAt`; with job pages also `firstPostedAt` and `republishedAt` |
| How to apply | `applyUrl` (the employer's own page, if the ad links there), `appliesOnEjobs` |
| Job page details | `description`, `descriptionImageUrl`, `benefits`, `skills`, `languages`, `educationLevels`, `experienceMonths`, `videoUrl`, `descriptionHtml` (optional) |
| Run info | `searchKeyword`, `searchLocation`, `scrapedAt` |

## Input examples

Python jobs in Cluj-Napoca and Ilfov county, mid-level, with full details:

```json
{
    "keywords": ["python"],
    "locations": ["Cluj-Napoca", "Ilfov"],
    "careerLevels": ["mid-level"],
    "includeDetails": true,
    "maxItems": 50
}
```

Full-time IT jobs in Bucharest that show a salary:

```json
{
    "locations": ["Bucuresti"],
    "departments": ["it-software"],
    "industries": ["it---telecom"],
    "jobTypes": ["full-time"],
    "salaryOnly": true,
    "maxItems": 100
}
```

All remote jobs with a published salary:

```json
{
    "remoteOnly": true,
    "salaryOnly": true
}
```

Locations accept city names with or without diacritics (`Iasi` or `Iași`), English names such as `Bucharest`, counties such as `Cluj County` or `Judetul Timis`, and the special places `Remote` and `Abroad`.

## Output examples

A job from the search (default settings):

```json
{
    "jobId": 99285608,
    "title": "Specialist Helpdesk - IT Administrator Entry Level - Level 1",
    "company": "COMPUTER SERVICE NET SRL",
    "companyId": 279928,
    "companyUrl": "https://www.ejobs.ro/company/computer-service-net/279928",
    "companyLogo": "https://content.ejobs.ro/companies/279928/logos/cc0f59ff-3611-4ed5-a2f3-bd49ad6d8ac2.png",
    "companyVerified": true,
    "location": "București",
    "locations": ["București"],
    "counties": ["Bucuresti"],
    "remote": null,
    "salaryText": "4700 - 6000 RON net / month",
    "salaryMin": 4700,
    "salaryMax": 6000,
    "salaryCurrency": "RON",
    "salaryPeriod": "month",
    "salaryType": "net",
    "jobTypes": ["Full time"],
    "careerLevels": ["Mid-Level (2-5 years)", "Entry-Level (< 2 years)"],
    "departments": ["Specialists / Technicians", "IT Hardware", "IT Software", "Telecommunications", "Internet / e-Commerce"],
    "industries": ["IT / Telecom", "Call-Center / BPO"],
    "positions": 1,
    "postedAt": "2026-12-12T03:00:00Z",
    "expiresAt": "2026-12-31",
    "isNew": true,
    "applyUrl": null,
    "appliesOnEjobs": true,
    "url": "https://www.ejobs.ro/user/locuri-de-munca/specialist-helpdesk-it-administrator-entry-level-level-1/99285608",
    "searchKeyword": null,
    "searchLocation": "Bucuresti",
    "scrapedAt": "2026-12-12T06:13:20Z"
}
```

A job with **Open each job page** turned on (description shortened):

```json
{
    "jobId": 99259172,
    "title": "Economist Senior",
    "company": "URBIO RO SRL",
    "companyId": 200495,
    "companyUrl": "https://www.ejobs.ro/company/urbio-romania/200495",
    "companyLogo": "https://content.ejobs.ro/img/logos/2/200495.png",
    "companyVerified": true,
    "location": "Iași",
    "locations": ["Iași"],
    "counties": ["Iași"],
    "address": "Strada Gavril Muzicescu, Centru, Iași, Iași Metropolitan Area, Iași, 700127, Romania",
    "latitude": 47.16156,
    "longitude": 27.583781,
    "remote": false,
    "workModel": "office",
    "salaryText": "6000 - 7000 RON net / month",
    "salaryMin": 6000,
    "salaryMax": 7000,
    "salaryCurrency": "RON",
    "salaryPeriod": "month",
    "salaryType": "net",
    "jobTypes": ["Full time"],
    "careerLevels": ["Senior-Level (> 5 years)"],
    "departments": ["Finance / Accounting", "Audit / Consulting"],
    "industries": ["Transport / Logistics / Import - Export", "Energy", "Manufacturing"],
    "positions": 1,
    "educationLevels": ["Graduate"],
    "languages": ["English"],
    "skills": ["competente excel", "Microsot excel", "nexus erp", "tabel excel"],
    "benefits": [
        "Asigurare medicală privată: Acces la clinici private (Regina Maria, Medlife etc.).",
        "Bonuri de masă: Tichet de masă"
    ],
    "experienceMonths": 60,
    "postedAt": "2026-12-11T03:00:01Z",
    "firstPostedAt": "2026-11-16T12:57:43Z",
    "republishedAt": "2026-12-11T03:00:01Z",
    "expiresAt": "2026-12-16",
    "isNew": true,
    "applyUrl": null,
    "appliesOnEjobs": true,
    "videoUrl": null,
    "description": "Scopul postului\nEconomistul Senior asigură înregistrarea corectă și completă a documentelor contabile, cu încadrarea pe venituri, cheltuieli și centre de cost/profit. Răspunde de corectitudinea soldurilor conturilor din balanța de verificare.\n\nResponsabilități principale\n...",
    "descriptionImageUrl": null,
    "url": "https://www.ejobs.ro/user/locuri-de-munca/economist-senior/99259172",
    "searchKeyword": "contabil",
    "searchLocation": "Iasi",
    "scrapedAt": "2026-12-12T06:18:48Z"
}
```

## How much does it cost?

You pay per saved job: **$0.90 per 1,000 jobs**. There is no start fee and no monthly rental. Opening the job pages does not change the price. Filters are applied before saving, so you pay only for jobs that match.

| Run | Jobs | Cost |
|---|---|---|
| One keyword, first page of results | 40 | $0.04 |
| One keyword in one city, all results | 400 | $0.36 |
| Ten cities for one keyword | 2,000 | $1.80 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **At most 400 jobs per search.** eJobs' robots.txt lets automated visitors read only the first 10 pages of a search, 40 jobs each. The Actor respects that. A search is one keyword in one location with the same filters, so to get more jobs, split a large search by location, department or career level. The run log tells you which searches had more than 400 jobs.
- **No newest-first order.** eJobs' robots.txt does not allow automated visitors to sort by date, so results come in eJobs' default order. **Posted within (days)** filters the jobs on the pages that are read.
- **Dates are refresh dates.** Many employers refresh their ads daily, and eJobs then shows the refresh date. `postedAt` and **Posted within (days)** use that date. With **Open each job page**, `firstPostedAt` gives the date the ad was first published.
- **Job pages are slow on purpose.** Search pages are read about every 2 seconds (40 jobs each). With **Open each job page** the Actor reads one page per job about every 4.5 seconds, roughly 13 jobs per minute, because eJobs answers faster series of job pages with its bot check. In our tests, 50 jobs with details took about 4 minutes.
- **A run stops when eJobs says stop.** If eJobs answers with its bot check or a block page, the Actor ends the run with the jobs saved so far. It does not retry from other addresses.
- **Salaries are shown for about one job in four** (4,155 of 16,162 jobs on 12 December 2026). eJobs shows salaries as net monthly pay. When the ad hides the salary, the salary fields are empty.
- **Remote work is known only for some jobs.** The search pages do not say whether a job is remote. `remote` is `true` for jobs found through **Remote jobs only** or the `Remote` location, and with **Open each job page** every job gets its `workModel`. Otherwise `remote` is empty. **Remote jobs only** together with locations opens every job page to check, so it is slow.
- **Some ads are a picture.** About 10% to 28% of the job pages in our tests had the ad as an image instead of text. For these, `description` holds the short summary eJobs shows and `descriptionImageUrl` links to the image.
- **Jobs without a location are skipped in location searches.** eJobs adds a few jobs without any location (mostly jobs abroad) to every city search. When you filter by location, the Actor leaves them out.
- **Keywords that match a place or filter name become that filter.** For example the keyword `sibiu` is read by eJobs as the city of Sibiu, not as a word in the ad.
- **Unknown places are skipped.** A location eJobs does not know is skipped with a warning in the log. If no location is known, the run fails with a clear message.
- **Contact details, applicant counts and recruiter names are not included.** The Actor does not log in and only reads what eJobs shows to every visitor.

---

Full documentation, all input options and a free trial: **[eJobs.ro Jobs Scraper on Apify](https://apify.com/pipiagent/ejobs-jobs-scraper)**
