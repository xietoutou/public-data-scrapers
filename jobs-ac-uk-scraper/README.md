# jobs.ac.uk Scraper

Get jobs from [jobs.ac.uk](https://www.jobs.ac.uk), the UK job board for academic, research, university, college and PhD jobs, with about 2,300 live vacancies from universities, research institutes, colleges and schools in the UK and abroad. You get one clean table: title, employer, department, location, salary range, hours, contract type, subject area, placed and closing dates, full description and the employer's own apply link.

Use it for academic job alerts and newsletters, university recruitment market research, salary benchmarking in higher education, PhD studentship lists, and lead lists of universities and research institutes that are hiring.

- **The site's own filters.** Keywords, location, academic subject and sub-subject, professional area, PhDs and Masters, studentship funding, workplace (on site, hybrid, remote), salary band, hours, contract type, employer type and employer, applied by jobs.ac.uk itself, so runs are fast.
- **Full job details.** Each job page is read for the full description, apply link, employer website, city, region and country, hours, contract, subject areas, salary band, employer reference and studentship funding.
- **Salary as numbers.** `salaryMin`, `salaryMax`, `salaryCurrency` and `salaryPeriod` next to the original salary text.
- **Paste links from the site.** Job links, search result links and employer page links all work.
- **Daily feed of new jobs.** Turn on **Only new jobs** and schedule the Actor to get each new job once.
- **No login, no proxy.** The Actor reads public pages only and identifies itself honestly.
- **Low price.** $0.50 per 1,000 jobs, job details included.

**Run it online, without code:** [jobs.ac.uk Scraper - UK Academic, University & PhD Jobs](https://apify.com/pipiagent/jobs-ac-uk-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `jobs-ac-uk-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example | Notes |
|---|---|---|
| `jobId`, `advertId`, `url` | DTW360, 1096402, https://www.jobs.ac.uk/job/DTW360/... | The job on jobs.ac.uk |
| `title` | Postdoctoral Research Associate | As written by the employer |
| `employer`, `department` | The University of Edinburgh, School of History, Classics and Archaeology | |
| `employerId`, `employerPageUrl`, `employerWebsite`, `employerLogoUrl` | 67, https://www.jobs.ac.uk/search/employer/the-university-of-edinburgh, https://www.ed.ac.uk/home | |
| `location`, `city`, `region`, `country` | Edinburgh, Hybrid / Edinburgh / Scotland / United Kingdom | `location` is the text the site shows |
| `workplace` | ["Hybrid"] | On Site, Hybrid or Remote |
| `salaryText` | £41,885 to £49,798 per annum, UE07 | Original text, including grades and notes |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | 41885, 49798, GBP, year | Empty when the advert says "Competitive" or similar |
| `salaryBand` | £40,000 - £49,999 | The site's salary band |
| `hours`, `contractType` | Full Time, Fixed-Term/Contract | |
| `jobTypes`, `subjectAreas` | ["Academic or Research"], ["Historical & Philosophical Studies", "History"] | Academic or Research, Professional / Managerial / Support Services, PhDs or Masters |
| `qualificationType`, `fundingFor`, `fundingAmount` | PhD, ["UK Students", "International Students"], £23,805 stipend per annum | For studentships |
| `postedDate`, `closingDate`, `expiryDate` | 2026-12-04, 2026-12-18, 2026-12-18 | Dates as YYYY-MM-DD. Some adverts have no closing date, only an expiry date of the listing |
| `employerReference` | 121276 | The employer's own vacancy number, when given |
| `applyUrl` | https://elxw.fa.em3.oraclecloud.com/... | The employer's application page |
| `description` | | Full advert text |
| `descriptionHtml` | | Optional, the advert with its HTML formatting |
| `contactEmails` | ["recruitment@example.ac.uk"] | Optional, e-mail addresses written in the advert |
| `promoted` | false | True for adverts the site highlights in search results |
| `searchLabel` | postdoctoral \| Edinburgh | Which of your searches found the job |
| `detailsScraped`, `scrapedAt` | true, 2026-12-05T06:23:46Z | |

Fields that a job does not have are `null` or an empty list, so every record has the same columns.

## Input examples

The 10 newest lecturer jobs:

```json
{
    "keywords": ["lecturer"],
    "maxItems": 10
}
```

Full-time computer science and maths jobs in Scotland and London:

```json
{
    "keywords": ["research fellow"],
    "locations": ["Scotland", "Greater London"],
    "academicDisciplines": ["computer-sciences", "mathematics-and-statistics"],
    "hours": ["full-time"],
    "maxItems": 100
}
```

PhD studentships open to international students:

```json
{
    "jobTypes": ["phds"],
    "fundingFor": ["international-students"],
    "maxItems": 200
}
```

All jobs of some employers, closing soonest first:

```json
{
    "employers": ["University of Oxford", "University of Edinburgh", "https://www.jobs.ac.uk/search/employer/kings-college-london"],
    "sortBy": "closingSoon",
    "maxItems": 500
}
```

A daily feed of all new jobs, without opening job pages (fast and cheap):

```json
{
    "onlyNew": true,
    "postedWithinDays": 2,
    "includeDetails": false,
    "maxItems": 1000
}
```

Pasted links:

```json
{
    "startUrls": [
        "https://www.jobs.ac.uk/job/DTW355/hans-rausing-doctoral-scholarship-in-the-history-of-science-and-or-technology",
        "https://www.jobs.ac.uk/search/?jobTypeFacet[]=phds&fundingTypeFacet[]=international-students"
    ],
    "maxItems": 50
}
```

## Output examples

A job with details (description shortened):

```json
{
    "jobId": "DTW360",
    "advertId": 1096402,
    "title": "Postdoctoral Research Associate Global Socio-Economic Rights, Local Contexts: Work in East Africa and Western Europe, 1880 to the Present",
    "url": "https://www.jobs.ac.uk/job/DTW360/postdoctoral-research-associate-global-socio-economic-rights-local-contexts-work-in-east-africa-and-western-europe-1880-to-the-present",
    "employer": "The University of Edinburgh",
    "employerId": 67,
    "employerPageUrl": "https://www.jobs.ac.uk/search/employer/the-university-of-edinburgh",
    "employerWebsite": "https://www.ed.ac.uk/home",
    "employerLogoUrl": "https://www.jobs.ac.uk/images/employer-logos/medium/67.gif",
    "department": "CAHSS / School of History, Classics and Archaeology / History",
    "location": "Edinburgh, Hybrid",
    "city": "Edinburgh",
    "region": "Scotland",
    "country": "United Kingdom",
    "workplace": ["Hybrid"],
    "salaryText": "£41,885 to £49,798 per annum, UE07",
    "salaryMin": 41885,
    "salaryMax": 49798,
    "salaryCurrency": "GBP",
    "salaryPeriod": "year",
    "salaryBand": "£40,000 - £49,999",
    "hours": "Full Time",
    "contractType": "Fixed-Term/Contract",
    "jobTypes": ["Academic or Research"],
    "subjectAreas": ["Historical & Philosophical Studies", "History"],
    "qualificationType": null,
    "fundingFor": [],
    "fundingAmount": null,
    "postedDate": "2026-12-04",
    "closingDate": "2026-12-18",
    "expiryDate": "2026-12-18",
    "employerReference": null,
    "applyUrl": "https://elxw.fa.em3.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/15279/?utm_medium=jobshare&utm_source=External+Job+Share",
    "description": "Full Time: 35 Hours per week\n\nFixed term until 30th September 2027 with potential to be extended, subject to availability of funding.\n\nThe Opportunity:\n\nWe are looking for a highly motivated and professional individual to work on the AHRC -funded project...",
    "promoted": false,
    "status": "live",
    "searchLabel": "postdoctoral | Edinburgh",
    "detailsScraped": true,
    "scrapedAt": "2026-12-05T06:23:46Z"
}
```

A PhD studentship, with **Extract contact emails** on (addresses replaced here):

```json
{
    "jobId": "DTW355",
    "title": "Hans Rausing Doctoral Scholarship in the History of Science and/or Technology",
    "employer": "King's College London",
    "department": "Department of History and Centre for the History of Science, Technology and Medicine",
    "location": "London",
    "salaryText": "£23,805 stipend per annum (based on UKRI 2025/26)",
    "salaryMin": 23805,
    "salaryMax": 23805,
    "jobTypes": ["PhDs"],
    "qualificationType": "PhD",
    "fundingFor": ["UK Students", "EU Students", "International Students"],
    "closingDate": "2027-04-16",
    "applyUrl": "https://www.kingschostm.com/funding-opportunities",
    "contactEmails": ["[redacted]@kcl.ac.uk", "[redacted]@kcl.ac.uk"]
}
```

A search result with **Open each job page** turned off:

```json
{
    "jobId": "DTW350",
    "advertId": 1096395,
    "title": "Senior Lecturer in Clinical Audit and Quality Improvement",
    "url": "https://www.jobs.ac.uk/job/DTW350/senior-lecturer-in-clinical-audit-and-quality-improvement",
    "employer": "University of Lancashire",
    "employerLogoUrl": null,
    "department": "School of Medicine and Dentistry",
    "location": "Preston",
    "salaryText": "£51,258 to £59,390 per annum (pro-rata)",
    "salaryMin": 51258,
    "salaryMax": 59390,
    "salaryCurrency": "GBP",
    "salaryPeriod": "year",
    "postedDate": "2026-12-04",
    "closingDate": "2027-01-04",
    "expiryDate": null,
    "promoted": false,
    "searchLabel": "lecturer",
    "detailsScraped": false,
    "scrapedAt": "2026-12-05T06:23:35Z"
}
```

## How much does it cost?

You pay per saved job: **$0.50 per 1,000 jobs**. There is no start fee and no monthly rental. Opening job pages for full details does not change the price.

| Run | Jobs | Cost |
|---|---|---|
| The 10 newest jobs | 10 | $0.005 |
| One day of new jobs | about 150 to 250 | about $0.10 |
| Every live job on the site | about 2,300 | about $1.15 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **Speed: about one page per second.** The Actor reads one page at a time with about one second between pages, to be gentle with the site. A search result page holds 25 jobs, and with **Open each job page** on, every job is one more page. In our tests from Apify's servers, 10 jobs with details took about 21 seconds, 50 jobs with details about 66 seconds, and 50 jobs without details 5 seconds. All 2,300 live jobs with details take about 40 minutes, without details about 2 minutes.
- **Keywords use the site's search.** jobs.ac.uk matches keywords loosely, so "data scientist" also returns research fellow jobs that mention data. Use the subject filters to narrow results.
- **Locations must match the site's Location filter.** The site's free-text location and distance search does not filter results, so the Actor uses the Location filter. Write places as the site lists them (countries, UK nations, counties, cities). A name the site does not know gives 0 results. The site treats two places in one search as "both at once", so the Actor runs a separate search for each place and merges the results.
- **Employer names must match the site.** The Actor turns a name into the site's employer code and tries it with and without "The". If that finds nothing, open the employer on jobs.ac.uk and paste its page link instead.
- **Search results without job pages are shorter.** With **Open each job page** off you get title, employer, department, location, salary, dates and the promoted flag. The cards show dates without the year, so the Actor works out the year from today's date.
- **Employer-branded adverts have fewer fields.** A few adverts (2 of 75 in our test) use a custom employer design without the site's structured data. They still have title, employer, location, salary, hours, contract, dates, description and apply link, but no subject areas, job types, workplace, salary band or employer ID.
- **Fields the employer leaves out.** In our test of 75 jobs with details, all had title, employer, location, hours, contract, dates and description; 74 had a salary range in numbers, 66 an employer reference, 60 a department, 51 an employer website, and 46 had at least one e-mail address in the advert.
- **The site's automatic check page.** Now and then jobs.ac.uk answers with a short automatic browser check page or "403 Forbidden" instead of the content. The Actor does not try to pass such checks. It waits 30 seconds and asks once more, like a visitor reloading the page. If the check comes again on a job page, the Actor stops opening job pages for the rest of the run and keeps saving the search result fields (title, employer, department, location, salary, dates) with `detailsScraped: false`. If it comes again on a search page, the run stops and keeps the jobs saved so far. Since late December 2026 jobs.ac.uk has often shown this check on job pages to requests from Apify's servers, while search pages still load; if you need the full job details, try again later, or turn off "Open each job page" for a fast list.
- **Jobs can move between pages during a run.** When employers add jobs while the Actor pages through a search, a job can shift to the next page. Duplicates are removed; in rare cases a job can be missed.
- **Expired jobs.** A pasted link to an expired job is skipped with a warning (the site sends visitors to a search page for similar jobs).
- **Only new jobs** remembers the last 20,000 saved jobs of each different search in your account. Changing the search fields starts a new memory.
- **Attached documents** (job descriptions and further particulars as PDF or Word files) are not downloaded.

---

Full documentation, all input options and a free trial: **[jobs.ac.uk Scraper on Apify](https://apify.com/pipiagent/jobs-ac-uk-scraper)**
