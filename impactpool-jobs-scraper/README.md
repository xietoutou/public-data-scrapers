# Impactpool Jobs Scraper

Get job listings from [Impactpool](https://www.impactpool.org), a job board for careers with the United Nations, NGOs, development banks, EU agencies, foundations and other international organisations, with about 3,500 open jobs at any time. You get one clean table of UN jobs, NGO jobs, humanitarian jobs and international development jobs: title, organization, duty station, grade (P-3, NO-B, G-5, ICS-10 and so on), seniority, recruitment type, application deadline, languages, education level, the advert text and links.

Use it for UN and NGO job alerts and newsletters, career services at universities, recruitment market research in the aid and development sector, salary grade and duty station analysis, and lists of international organisations that are hiring.

This Actor is unofficial. It is not affiliated with, endorsed by or connected to Impactpool or any organisation whose jobs are listed there.

- **The site's own filters.** Keywords, organization, organization type (United Nations, NGO, development banks, EU and more), seniority (including consultancy, internship and volunteer), work location (country) and job function, applied by Impactpool itself.
- **Deadlines as dates.** Each job page is read for the application deadline (YYYY-MM-DD) and the days left, plus recruitment type, languages and education level.
- **Full advert text.** The description, the site's short summary and candidate requirements, and the links written in the advert.
- **Every open job in about a minute.** With job pages turned off, all 3,500 jobs are listed in about 65 seconds.
- **Paste links from the site.** Job links and search result links with filters both work.
- **No login, no proxy.** The Actor reads public pages only and identifies itself honestly.
- **Low price.** $0.80 per 1,000 jobs, job details included.

**Run it online, without code:** [Impactpool Jobs Scraper - UN, NGO & Development Jobs](https://apify.com/pipiagent/impactpool-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `impactpool-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example | Notes |
|---|---|---|
| `jobId`, `url` | 1248858, https://www.impactpool.org/jobs/1248858 | The job on Impactpool |
| `title` | Data Specialist | As written by the organization |
| `organization` | UN RCO - United Nations Resident Coordinator's Office | Short name and full name, as the site shows them |
| `organizationId`, `organizationUrl` | 69606, https://www.impactpool.org/organizations/69606 | From the job page |
| `organizationLogoUrl` | https://csassets.impactpool.org/... | Only for organizations that show a logo in search results (about half of all jobs) |
| `location`, `locations`, `isRemote` | Remote \| Brussels, ["Remote", "Brussels"], true | Duty station(s). `isRemote` is true when the location says Remote or Home Based |
| `grade`, `gradeText` | P-3, P-3, International Professional - Internationally recruited position - Mid level | `grade` is the short code before the first comma |
| `seniority` | Mid level | Internship, Consultancy, Administrative support, Junior level, Mid level, Mid/Senior level, Senior level, Senior Executive level or Volunteer, when the site shows it |
| `recruitmentType` | International | International, National, or Both national and international |
| `languages` | ["English", "French"] | Languages the job asks for |
| `educationLevel` | Advanced degree (Masters level) or higher | |
| `deadline`, `daysLeft`, `isExpired` | 2026-12-18, 8, false | Application deadline as YYYY-MM-DD |
| `isNew`, `badges` | false, ["Closing tomorrow"] | Labels the site puts on the job (New, Closing today, Closing tomorrow, Closing soon, Job is closed) |
| `summary`, `candidateRequirements` | | Impactpool's own short summary and requirement list for the job |
| `description` | | Full advert text |
| `descriptionLinks` | ["https://www.eurocontrol.int/about-us"] | Web links written in the advert |
| `searchLabel` | data | Which of your searches found the job |
| `detailsScraped`, `scrapedAt` | true, 2026-12-10T21:11:33Z | |

Fields that a job does not have are `null` or an empty list, so every record has the same columns.

**Step-by-step tutorial:** [Track United Nations and NGO Job Openings in Python - Impactpool Listings by Agency, Duty Station and Grade](https://dev.to/frank0306_2838afa1791aac9/track-united-nations-and-ngo-job-openings-in-python-impactpool-listings-by-agency-duty-station-11i3)

## Input examples

20 jobs that match "data", with deadlines and full adverts:

```json
{
    "keywords": ["data"],
    "maxItems": 20
}
```

UNICEF, UNDP and World Bank consultancies in Kenya or the USA:

```json
{
    "organizations": ["UNICEF", "UNDP", "World Bank"],
    "seniority": ["Consultancy"],
    "countries": ["Kenya", "USA"],
    "maxItems": 100
}
```

Monitoring and evaluation jobs at development banks and NGOs:

```json
{
    "organizationTypes": ["Development Banks", "Non-Governmental Organizations (NGO)"],
    "jobFunctions": ["Monitoring and Evaluation"],
    "maxItems": 200
}
```

Remote and home-based UN jobs:

```json
{
    "organizationTypes": ["United Nations"],
    "remoteOnly": true,
    "maxItems": 100
}
```

Every open job on Impactpool as a fast list, without opening job pages:

```json
{
    "includeDetails": false,
    "maxItems": 5000
}
```

Pasted links:

```json
{
    "startUrls": [
        "https://www.impactpool.org/jobs/1248858",
        "https://www.impactpool.org/search?q=nutrition&s[]=2"
    ],
    "maxItems": 50
}
```

## Output examples

A job with details (description shortened):

```json
{
    "jobId": "1248858",
    "title": "Data Specialist",
    "organization": "UN RCO - United Nations Resident Coordinator's Office",
    "organizationId": "69606",
    "organizationUrl": "https://www.impactpool.org/organizations/69606",
    "organizationLogoUrl": null,
    "location": "Pohnpei",
    "locations": ["Pohnpei"],
    "isRemote": false,
    "grade": "P-3",
    "gradeText": "P-3, International Professional - Internationally recruited position - Mid level",
    "seniority": "Mid level",
    "recruitmentType": "International",
    "languages": ["English", "French"],
    "educationLevel": "Advanced degree (Masters level) or higher",
    "deadline": "2026-12-18",
    "daysLeft": 8,
    "isExpired": false,
    "isNew": false,
    "badges": [],
    "url": "https://www.impactpool.org/jobs/1248858",
    "summary": "The Data Specialist position at the UN Resident Coordinator System in Pohnpei focuses on developing and implementing databases, data collection systems, and analytics to enhance statistical efficiency and quality...",
    "candidateRequirements": [
        "Advanced degree in computer science, data science, or related field",
        "Minimum five years of experience in data analysis or engineering",
        "Proficiency in SQL and programming languages (Python, R)",
        "Experience with data visualization tools (Tableau, Power BI)"
    ],
    "description": "Org. Setting and Reporting\nThe UN Secretary-General launched on 1 January 2019 a bold and new global reform which repositioned the UN Development System...",
    "descriptionLinks": [],
    "searchLabel": "data",
    "detailsScraped": true,
    "scrapedAt": "2026-12-10T21:11:33Z"
}
```

A search result with **Open each job page** turned off:

```json
{
    "jobId": "1251786",
    "title": "Manager, Data Solutions",
    "organization": "AIIB - Asian Infrastructure Investment Bank",
    "organizationId": null,
    "organizationUrl": null,
    "organizationLogoUrl": "https://csassets.impactpool.org/cdn-cgi/image/quality=75,height=48/partnerships/1314/logo/3def02ac-90e7-4954-bc8d-307425f3f989.png",
    "location": "Beijing",
    "locations": ["Beijing"],
    "isRemote": false,
    "grade": "Senior",
    "gradeText": "Senior - Senior level",
    "seniority": "Senior level",
    "recruitmentType": null,
    "languages": [],
    "educationLevel": null,
    "deadline": null,
    "daysLeft": null,
    "isExpired": null,
    "isNew": false,
    "badges": [],
    "url": "https://www.impactpool.org/jobs/1251786",
    "summary": null,
    "candidateRequirements": [],
    "description": null,
    "descriptionLinks": [],
    "searchLabel": "data",
    "detailsScraped": false,
    "scrapedAt": "2026-12-10T21:16:36Z"
}
```

## How much does it cost?

You pay per saved job: **$0.80 per 1,000 jobs**. There is no start fee and no monthly rental. Opening job pages for deadlines and full adverts does not change the price.

| Run | Jobs | Cost |
|---|---|---|
| The default example | 20 | $0.016 |
| One organization or one country | about 50 to 200 | $0.04 to $0.16 |
| Every open job on the site | about 3,500 | about $2.80 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **The deadline is only on the job page.** Search result cards show title, organization, location and grade, but no deadline. With **Open each job page** off, `deadline`, `recruitmentType`, `languages`, `educationLevel` and the advert text are empty.
- **Speed: about one page per 0.7 seconds.** The Actor reads one page at a time to be gentle with the site. A search page holds 40 jobs; with job pages on, every job is one more page. In our tests from Apify's servers, 20 jobs with details took about 27 seconds. Locally, 50 jobs with details took 38 seconds and all 3,550 open jobs without details 64 seconds. All jobs with details take roughly 45 minutes.
- **No posted date.** Impactpool does not show when a job was posted to visitors who are not signed in. Only the "New" label (`isNew`) is available.
- **No apply link.** The site's Apply button needs an Impactpool account, so the Actor does not follow it. Many adverts name the organization's own careers page in the text; those links are in `descriptionLinks`.
- **No contract type field.** The site has no separate contract field. `seniority` tells you about consultancies, internships and volunteer positions, and `gradeText` often names the contract (for example "Service Contract" or "Contract Agent").
- **Seniority is not always shown.** About 6 of 10 jobs have a seniority label in the search results. Jobs read from pasted job links show the grade but not the seniority label, because the job page leaves it out.
- **Keyword search is loose.** Impactpool matches keywords loosely, and a word it does not know can still return unrelated jobs. Use the filters to narrow results.
- **Filter names must match the site.** Organizations, countries and job functions are matched to the names in the site's filter lists. Short names work for organizations ("UNICEF", "UNDP", "IRC"), and "USA", "UK" and "Remote" work for countries. An unknown name stops the run with a message that suggests close names. Only organizations that the site lists in its Organization filter (about 240) can be used as a filter; for others, type the name as a keyword.
- **Remote filter.** The site's own "remote and home-based only" switch is for signed-in members, so **Only remote and home-based jobs** checks the location text of each result instead. About 1 in 8 jobs is remote or home based.
- **Logos.** Organization logos appear only for organizations that show one in search results, about half of all jobs.
- **Deadlines may be wrong.** Impactpool itself warns that closing dates can be inaccurate. A few old standing adverts have placeholder deadlines far in the future and no description.
- **Expired jobs.** Search results list open jobs. A pasted link to a closed job is still saved, with `isExpired` true.
- **Automatic check pages.** If Impactpool answers with an automatic check page or "403 Forbidden" instead of the content, the Actor waits 30 seconds and asks once more. If the check comes again, the run stops and keeps the jobs saved so far. In our tests this did not happen from Apify's servers.

---

Full documentation, all input options and a free trial: **[Impactpool Jobs Scraper on Apify](https://apify.com/pipiagent/impactpool-jobs-scraper)**
