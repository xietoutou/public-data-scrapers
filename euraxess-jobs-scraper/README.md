# EURAXESS Jobs Scraper

Get research jobs, PhD positions, postdocs and fellowships from [EURAXESS](https://euraxess.ec.europa.eu), the European Commission's job portal for researchers with about 6,600 offers in its job search from universities, research institutes and companies in Europe and beyond. The Actor reads each offer page and gives you one clean table: title, institution, country, city, research fields, career stage (R1 to R4), contract, hours, funding programme, deadline, full description, requirements and the apply link.

Use it for job alerts for researchers and PhD students, academic job newsletters, research funding and labour market analysis, university recruiting benchmarks and lead lists of research institutions that are hiring.

- **Full offer details.** Description, skills, specific requirements, education level, languages, benefits, selection process and contact e-mail, not only the title.
- **Career stage codes.** Each job has `careerStages` such as `["R1"]` (PhD candidates) or `["R2", "R3"]` (postdocs and senior researchers), ready to filter in a spreadsheet.
- **Deadlines in UTC.** `applicationDeadline` is an ISO 8601 UTC time, and the original text with the local time zone is kept next to it.
- **Daily feed of new offers.** Turn on **Only new jobs** and schedule the Actor to get each new offer once.
- **No login, no proxy.** The Actor reads public pages only and follows the site's robots.txt.
- **Low price.** $0.80 per 1,000 jobs.

**Run it online, without code:** [EURAXESS Jobs Scraper - Research Jobs, PhD & Postdoc Positions](https://apify.com/pipiagent/euraxess-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `euraxess-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example | Notes |
|---|---|---|
| `jobId`, `jobUrl` | 485288, https://euraxess.ec.europa.eu/jobs/485288 | The offer on EURAXESS |
| `title` | Doctoral Researcher in Predictive Robotic Inspection for Undersea Cable Resilience | As written by the employer |
| `organisation`, `department` | Universitat Politècnica de Catalunya (UPC) | Department only when the employer gives one |
| `country`, `city`, `region`, `postalCode`, `street` | Spain, Barcelona | From the first work location, or from the contact address when the work location has no city. `locations` lists all work locations when there are several |
| `researchFields`, `mainResearchFields` | ["Engineering » Chemical engineering"], ["Engineering"] | EURAXESS research field tree |
| `researcherProfiles`, `careerStages` | ["First Stage Researcher (R1)"], ["R1"] | R1 up to PhD, R2 PhD holders, R3 established, R4 leading researchers |
| `positionTypes` | ["PhD Positions"] | PhD, Postdoc, Master and other position types, when the employer set them |
| `contractType`, `jobStatus`, `hoursPerWeek` | Temporary, Full-time, 35 | |
| `fundingProgramme`, `grantAgreementNumber` | Horizon Europe - MSCA, 101311731 | Other values: "Other EU programme", "Not funded by a EU programme" |
| `applicationDeadline`, `applicationDeadlineText` | 2026-12-16T22:59:59Z, 16 Dec 2026 - 23:59 (Europe/Madrid) | |
| `postedAt`, `offerStartingDate` | 2026-12-04 | `postedAt` is the date EURAXESS shows on the offer |
| `numberOfOffers`, `referenceNumber`, `researchInfrastructureJob` | 1, Ref.47/2026, false | |
| `description` | | Full offer text in its original language |
| `educationLevel`, `yearsOfResearchExperience`, `languages` | ["Master Degree or equivalent"], ["1 - 4"], ["ENGLISH: Good"] | |
| `skillsQualifications`, `specificRequirements` | | The requirements sections of the offer |
| `benefits`, `eligibilityCriteria`, `selectionProcess`, `additionalComments` | | When the employer filled them in |
| `applyUrl`, `applyEmail`, `additionalDetailsUrl` | https://ibsal.es/convocatorias-de-empleo/ | Where to apply |
| `contactEmail`, `contactWebsite` | | The contact block of the offer |
| `scrapedAt` | 2026-12-04T11:26:40Z | |

Fields that an offer does not have are `null` or an empty list, so every record has the same columns.

## Input examples

The 10 newest open offers:

```json
{
    "maxItems": 10
}
```

PhD positions (R1) in Germany or the Netherlands posted in the last 3 days:

```json
{
    "countries": ["Germany", "Netherlands"],
    "careerStages": ["R1"],
    "postedWithinDays": 3,
    "maxItems": 100
}
```

MSCA (Marie Skłodowska-Curie) funded offers from the last 3 days. This reads up to 700 pages, about 2 hours, so set **Timeout** in the run options to 3 hours:

```json
{
    "fundingProgramme": "MSCA",
    "postedWithinDays": 3,
    "maxItems": 50,
    "maxPages": 700
}
```

A daily feed of all new offers:

```json
{
    "onlyNew": true,
    "postedWithinDays": 2,
    "maxItems": 500
}
```

Specific offers:

```json
{
    "jobUrls": ["https://euraxess.ec.europa.eu/jobs/485288", "485000"]
}
```

## Output example

```json
{
    "jobId": 485264,
    "title": "Doctoral Researcher in Predictive Robotic Inspection for Undersea Cable Resilience (m/f) | RESILIOUS DC04",
    "organisation": "Centar izvrsnosti MARBLE drustvo s ogranicenom odgovornoscu za istrazivanje i razvoj",
    "department": "Research Department",
    "country": "Croatia",
    "city": "Zagreb",
    "region": null,
    "postalCode": "10000",
    "street": "Froudeova ul. 13",
    "locations": null,
    "researchFields": [
        "Engineering » Control engineering",
        "Engineering » Computer engineering",
        "Engineering » Maritime engineering"
    ],
    "mainResearchFields": [
        "Engineering"
    ],
    "researcherProfiles": [
        "First Stage Researcher (R1)"
    ],
    "careerStages": [
        "R1"
    ],
    "positionTypes": [
        "Master Positions"
    ],
    "contractType": "Temporary",
    "jobStatus": "Full-time",
    "hoursPerWeek": 40,
    "offerStartingDate": "2026-12-04T12:00:00Z",
    "fundingProgramme": "Horizon Europe - MSCA",
    "grantAgreementNumber": "101311731",
    "researchInfrastructureJob": false,
    "referenceNumber": null,
    "numberOfOffers": 1,
    "applicationDeadline": "2026-12-31T22:59:59Z",
    "applicationDeadlineText": "31 Dec 2026 - 23:59 (Europe/Zagreb)",
    "postedAt": "2026-12-04",
    "description": "About MARBLE\n\nCentre of Excellence MARBLE is a research organisation in Zagreb founded by the University of Zagreb Faculty of Electrical Engineering and...",
    "educationLevel": [
        "Master Degree or equivalent"
    ],
    "yearsOfResearchExperience": [],
    "languages": [
        "ENGLISH: Excellent"
    ],
    "skillsQualifications": "- A Master’s degree or equivalent in robotics, engineering, computer science or a related field that qualifies you for doctoral admission at the University of...",
    "specificRequirements": null,
    "benefits": "MARBLE offers a full-time, fixed-term employment contract for 36 months. The role includes doctoral training, collaboration across the network and research...",
    "eligibilityCriteria": "- Applicants must not hold a doctoral degree at the time of recruitment.\n\n- Under the MSCA mobility rule, applicants must not have resided or carried out their...",
    "selectionProcess": "Applications for DC04 are assessed through the RESILIOUS consortium selection process. Shortlisted applicants may be invited to interview. The employment...",
    "additionalComments": null,
    "applyUrl": "https://recruitment.resilious.eu/calls/res-2026",
    "applyEmail": null,
    "additionalDetailsUrl": null,
    "contactEmail": null,
    "contactWebsite": "https://www.marble.eu/",
    "jobUrl": "https://euraxess.ec.europa.eu/jobs/485264",
    "scrapedAt": "2026-12-04T11:27:26Z"
}
```

## How much does it cost?

You pay per saved job: **$0.80 per 1,000 jobs**. There is no start fee and no monthly rental. Filters are checked before saving, so you pay only for jobs that match.

| Run | Jobs | Cost |
|---|---|---|
| The 10 newest offers | 10 | $0.008 |
| One day of new offers | about 200 | about $0.16 |
| 1,000 offers | 1,000 | $0.80 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **Speed: about 5 offers per minute.** EURAXESS lets one visitor open only a few pages per minute. When it asks the Actor to slow down, the Actor waits as long as the site says and then keeps a distance of about 11 seconds between pages. In our tests from Apify's servers, the 10 newest offers took 21 to 94 seconds and 40 offers took about 8.5 minutes. Offers that many people opened recently can come faster because the site serves them from its cache. EURAXESS adds roughly 200 offers per working day (our estimate from the offer numbers), so a daily run of all new offers takes about 40 to 60 minutes.
- **No site search.** EURAXESS refuses automated visitors on any URL with a query string, including the search filters and the page numbers of the job search (it answers "403 - Disallowed by robots.txt"). The Actor respects that. It reads the job search page without parameters (the 10 newest offers) and then goes down the offer numbers one by one, reading each offer page. All filters are checked by the Actor after reading a page.
- **Filters do not make runs faster.** A filter that matches 1 offer in 20 needs about 20 pages per saved job, about 4 minutes per job. **Posted within (days)** is the exception: the Actor stops once it reaches offers older than that, so it also shortens runs. Searching all 6,600 open offers for a rare keyword would take many hours; use this Actor for recent offers, not as a full search engine. For scale: only 1 of the 40 newest offers in our test was MSCA funded.
- **Max offer pages to read.** Without filters the Actor reads at most 3 x Max results + 30 pages. With filters it reads at least 120 pages (about 25 minutes) and then stops, even if Max results is not reached. Raise **Max offer pages to read** for longer runs.
- **Runs longer than one hour.** Apify stops runs after the Timeout in the run options (one hour by default). The Actor ends cleanly shortly before the timeout and keeps everything saved so far. Raise the Timeout for big runs.
- **Newest first is approximate.** Offer numbers are given when an employer starts an offer. Many offers are published days later after a check by EURAXESS, so a job posted today can have an older number. About half of the newest numbers are not public yet (drafts or offers under review) and are skipped. They count toward **Max offer pages to read**.
- **Only new jobs** skips offers saved by earlier runs and stops at the newest offer number checked last time. An offer that was still under review during the last run and is published later with an older number can be missed.
- **Closed offers.** EURAXESS keeps closed offers online. **Open offers only** (on by default) skips offers whose deadline has passed, and the Actor stops after 100 closed offers in a row.
- **Many fields are optional for employers.** In our test of the 40 newest offers, every offer had title, organisation, country, research field, career stage, contract type, funding, deadline and description, but only 8 gave hours per week, 11 an education level, 10 languages, 9 a contact e-mail and 32 an apply link. The city came from the work location or the contact address; Italian offers often give only the country for the work location.
- **Hosting offers and funding calls** on EURAXESS are separate sections and are not included.

---

Full documentation, all input options and a free trial: **[EURAXESS Jobs Scraper on Apify](https://apify.com/pipiagent/euraxess-jobs-scraper)**
