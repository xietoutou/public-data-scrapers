# Career Site Jobs Scraper

Get every open job straight from a company's own career site. Paste the job page of the companies you care about and get one clean list of jobs, whether the company uses Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Workable, Recruitee, Personio, Teamtailor, BambooHR, Oracle Taleo, Oracle Recruiting Cloud, ADP Workforce Now or SAP SuccessFactors. Use it for recruiting and sourcing, sales prospecting (a company that hires is a company that buys), competitor tracking, salary research, job boards and labour market research.

- **14 applicant tracking systems in one Actor.** Mix Greenhouse, Lever, Workday, Taleo, SuccessFactors, Oracle Recruiting Cloud, ADP and the others in one run. The Actor recognises the system from the URL.
- **One format for all of them.** Title, department, location, country, remote or hybrid, employment type, salary range, posting date, apply link and description always have the same field names.
- **Fresh data from the source.** Jobs come from the official public job board of each company, the same place the company's careers page reads them from. No aggregator delay, no expired reposts.
- **Big employers work too.** Workday career sites show at most 2,000 jobs per search. The Actor splits large boards into smaller groups so you get all of them (tested with 2,683 NVIDIA jobs).
- **No login and no proxy needed.**
- **Low price.** $1.00 per 1,000 jobs.

**Run it online, without code:** [Career Site Jobs Scraper - ATS Job Postings: Greenhouse, Lever](https://apify.com/pipiagent/career-site-jobs-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `career-site-jobs-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

One result is one job posting.

| Field | Example | Notes |
|---|---|---|
| `company`, `companySlug`, `ats` | OpenAI, openai, Ashby | Company name as the job board shows it, or from the URL when the board has none |
| `jobId`, `requisitionId` | JR2028777 | The board's own job id and the internal requisition number when published |
| `title`, `department`, `team` | Research Engineer, Research | |
| `location`, `locations` | San Francisco | Primary location and the full list for multi-location jobs |
| `country`, `countryCode` | United States, US | From the job board, or worked out from the location text |
| `workplaceType`, `isRemote` | remote / hybrid / onsite | From the job board, or from the word "remote" or "hybrid" in the location or title |
| `employmentType`, `seniority` | Full-time, Mid-Senior level | Employment types are normalised to Full-time, Part-time, Contract, Temporary, Internship |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryText` | 212000, 295000, USD, year | Only when the company publishes pay |
| `postedAt`, `updatedAt` | 2026-10-28T04:39:11Z | ISO 8601, UTC |
| `jobUrl`, `applyUrl` | https://jobs.ashbyhq.com/openai/... | |
| `description`, `descriptionHtml` | About the Team... | Plain text by default, HTML optional |
| `careerPageUrl`, `scrapedAt` | | The input line the job came from, and when it was collected |

### Which fields does each system fill?

| System | Department | Country | Remote / hybrid | Salary | Posting date |
|---|---|---|---|---|---|
| Greenhouse | yes | from location text | sometimes | when published | yes |
| Lever | yes | yes | yes | when published | yes |
| Ashby | yes | yes | when set | when published | yes |
| Workday | no | yes | when set | no | yes (exact date with descriptions on, approximate without) |
| SmartRecruiters | yes | yes | yes | no | yes |
| Workable | yes | yes | remote only | no | yes |
| Recruitee | yes | yes | yes | when published | yes |
| Personio | yes | from location text | no | when published | yes |
| Teamtailor | yes | yes | yes | no | yes |
| BambooHR | yes | yes | yes | as text, when published | with descriptions on |
| Taleo | when shown, with descriptions on | from location text | from text only | when shown | yes, on most career sections |
| SuccessFactors | when shown | yes | from text only | rarely | yes, except on sites that publish only a job feed |
| Oracle Recruiting Cloud | yes (category with descriptions on) | yes | when set | when published, with descriptions on | yes |
| ADP Workforce Now | job class, when set | from location text | from text only | when published | yes |

**Step-by-step tutorial:** [Which Companies Are Hiring Data Engineers? Track Job Openings on Greenhouse, Lever, Ashby and Workday Career Sites with Python](https://dev.to/frank0306_2838afa1791aac9/which-companies-are-hiring-data-engineers-track-job-openings-on-greenhouse-lever-ashby-and-3521)

## Input examples

The 10 newest jobs at four companies on four different systems:

```json
{
    "careerPages": [
        "https://job-boards.greenhouse.io/airbnb",
        "https://jobs.lever.co/spotify",
        "https://jobs.ashbyhq.com/openai",
        "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
    ],
    "maxJobsPerCompany": 10
}
```

Engineering and product jobs in the US or remote, posted in the last 14 days, without interns:

```json
{
    "careerPages": [
        "https://boards.greenhouse.io/stripe",
        "https://jobs.ashbyhq.com/openai",
        "https://salesforce.wd12.myworkdayjobs.com/External_Career_Site"
    ],
    "titleKeywords": ["engineer", "product manager"],
    "excludeTitleKeywords": ["intern"],
    "locations": ["United States", "Remote"],
    "postedWithinDays": 14
}
```

Big employers on Taleo and SuccessFactors, 10 newest jobs each:

```json
{
    "careerPages": [
        "https://drhorton.taleo.net/careersection/2/jobsearch.ftl",
        "https://careers.who.int/careersection/ex/jobsearch.ftl",
        "https://jobs.zf.com",
        "https://jobs.scotiabank.com"
    ],
    "maxJobsPerCompany": 10
}
```

Companies on Oracle Recruiting Cloud and ADP Workforce Now, 10 newest jobs each:

```json
{
    "careerPages": [
        "https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/jobs",
        "https://eeho.fa.us2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_45001/requisitions",
        "https://workforcenow.adp.com/mascsr/default/mdf/recruitment/recruitment.html?cid=89da4960-4d45-4b46-b7aa-5959c5f71827&ccId=19000101_000001&lang=en_US"
    ],
    "maxJobsPerCompany": 10
}
```

Every remote sales job, without descriptions (fastest and smallest):

```json
{
    "careerPages": ["https://job-boards.greenhouse.io/gitlab", "https://jobs.lever.co/spotify"],
    "remoteOnly": true,
    "departments": ["sales"],
    "includeDescription": false
}
```

## Output example

A job from Ashby with a published salary:

```json
{
    "company": "OpenAI",
    "companySlug": "openai",
    "ats": "Ashby",
    "jobId": "9878a31f-423b-43cc-b169-8bb7e55b8fc7",
    "title": "Land and Data Center Development",
    "department": "Scaling",
    "team": "Compute",
    "location": "San Francisco",
    "locations": ["San Francisco"],
    "country": "United States",
    "countryCode": "US",
    "workplaceType": null,
    "isRemote": null,
    "employmentType": "Full-time",
    "seniority": null,
    "salaryMin": 212000,
    "salaryMax": 295000,
    "salaryCurrency": "USD",
    "salaryPeriod": "year",
    "salaryText": "$212K – $295K • Offers Equity",
    "postedAt": "2026-10-28T04:39:11Z",
    "updatedAt": null,
    "requisitionId": null,
    "jobUrl": "https://jobs.ashbyhq.com/openai/9878a31f-423b-43cc-b169-8bb7e55b8fc7",
    "applyUrl": "https://jobs.ashbyhq.com/openai/9878a31f-423b-43cc-b169-8bb7e55b8fc7/application",
    "description": "About the Team\n\nOpenAI’s Compute organization builds the infrastructure that powers frontier AI training and inference. ...",
    "careerPageUrl": "https://jobs.ashbyhq.com/openai",
    "scrapedAt": "2026-10-28T11:47:32Z"
}
```

A job from Workday:

```json
{
    "company": "Nvidia",
    "companySlug": "nvidia/NVIDIAExternalCareerSite",
    "ats": "Workday",
    "jobId": "JR2028777",
    "title": "Senior Firmware Engineer",
    "location": "Israel, Tel Aviv",
    "locations": ["Israel, Tel Aviv"],
    "country": "Israel",
    "countryCode": "IL",
    "employmentType": "Full-time",
    "postedAt": "2026-10-28T00:00:00Z",
    "requisitionId": "JR2028777",
    "jobUrl": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-Engineer_JR2028777",
    "applyUrl": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-Engineer_JR2028777/apply",
    "description": "We are looking for an excellent Senior Firmware Engineer to join the Firmware team. ..."
}
```

A job from Taleo:

```json
{
    "company": "D.R. Horton",
    "companySlug": "drhorton/2",
    "ats": "Taleo",
    "jobId": "2605619",
    "title": "Architecture CAD Operator-Bend Oregon",
    "department": "Operations",
    "team": "Home Builder",
    "location": "Oregon-Bend",
    "locations": ["Oregon-Bend"],
    "country": "United States",
    "countryCode": "US",
    "employmentType": "Full-time",
    "postedAt": "2026-12-03T00:00:00Z",
    "requisitionId": "2605619",
    "jobUrl": "https://drhorton.taleo.net/careersection/2/jobdetail.ftl?job=2605619&lang=en",
    "applyUrl": "https://drhorton.taleo.net/careersection/2/jobapply.ftl?job=2605619&lang=en",
    "description": "D.R. Horton, Inc., the largest homebuilder in the U.S., was founded in 1978 and is a publicly traded company on the New York Stock Exchange. ..."
}
```

Fields that a job board does not provide are `null`, so every record has the same columns.

## How much does it cost?

You pay per saved job: **$1.00 per 1,000 jobs**. There is no start fee and no monthly rental. Filters run before jobs are saved, so you only pay for jobs that match.

| Run | Jobs | Cost |
|---|---|---|
| 10 newest jobs at 4 companies | 40 | $0.04 |
| All jobs at a mid-size company | 300 | $0.30 |
| All 2,683 NVIDIA jobs | 2,683 | $2.68 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **You choose the companies.** This Actor reads the job boards you give it. It does not search all companies on the internet. To track a market, build a list of company job pages once and run it on a schedule.
- **Big boards take minutes, not seconds.** Small and mid-size boards finish in a few seconds. In our tests all 2,683 NVIDIA jobs on Workday took about 3 minutes without descriptions and about 11 minutes with descriptions, and a Lever board with 4,100 jobs took about 5 minutes, because these job boards answer slowly for large lists. Workday needs one extra request per job for the description, the exact posting date, the country and the workplace type, so turn off **Include job description** when you only need the list. Without descriptions, Workday jobs have only an approximate posting date ("posted 3 days ago"). SmartRecruiters, BambooHR, Taleo, Oracle Recruiting Cloud, ADP and most SuccessFactors sites also need one extra request per job for descriptions. Taleo and SuccessFactors sites are read more gently (about 3 to 4 requests per second per company), so 500 jobs with descriptions take about 3 to 4 minutes there.
- **Do not run many copies against the same Workday site at once.** Workday slows down when it gets many requests from parallel runs. One run per company is fastest.
- **Workday boards over 2,000 jobs.** Workday shows at most 2,000 jobs per search. The Actor splits the list by job category or location to get the rest. A job that has no category at all can be missed in that case.
- **Company name.** Lever, BambooHR and Workday do not publish a clean company name, so it is built from the URL (for example "Nvidia" from `nvidia.wd5.myworkdayjobs.com`). Personio shows the legal entity (for example "tado GmbH"). Taleo and SuccessFactors use the name on the page when there is one ("D.R. Horton", "ZF Group"), otherwise the host ("Chicago" from `chicago.taleo.net`, "Scotiabank" from `jobs.scotiabank.com`).
- **Taleo.** Taleo Enterprise career sections are supported (`company.taleo.net/careersection/...` and the same pages on a company domain). One line reads one career section; when the URL has no section, section `2` is used. Some older career sections publish only a site map with job numbers, so every job page has to be loaded (also with descriptions off), the order is by job number instead of posting date, and some of them show no location. Department, organization and schedule come from the job page, so on modern career sections they need descriptions on. Taleo Business Edition (`*.tbe.taleo.net`) is a different system and is not supported.
- **Oracle Recruiting Cloud.** Career sites on Oracle Fusion Cloud HCM (`company.fa.region.oraclecloud.com/hcmUI/CandidateExperience/...`) are supported, also on a company's own domain. One line reads one career site (the part after `/sites/`). The job list comes 100 jobs per request, so 6,000 jobs without descriptions take about 2 minutes; with descriptions it is about 4 jobs per second. Category, salary text and the exact posting time come with the descriptions. The company name is the career site name that the company set (for example "JPMC" or "Oracle"), which is sometimes not the full company name.
- **ADP Workforce Now.** Career centers on `workforcenow.adp.com/...recruitment.html?cid=...` are supported. ADP Recruiting Management (`recruiting.adp.com`) and `myjobs.adp.com` are different systems and are not supported. ADP does not publish the company name, so `company` is empty unless you pasted the company's own careers page that links to ADP; `companySlug` holds the ADP company id. Some companies leave the pay type on "Annually" for hourly rates, so ranges below 500 are marked as hourly. Copy the whole link with `ccId=`: some companies have several career centers, and without the right `ccId` ADP returns an empty list.
- **SuccessFactors.** Career Site Builder sites (usually `jobs.company.com` or `careers.company.com`) are supported. The robots.txt of each site is checked and disallowed paths are never requested. Sites with a job search list give the newest jobs first with posting dates. Newer sites that load the list with scripts are read from their public job feed, which has no posting dates (for example Deloitte Canada), or from their site map plus each job page (for example Vestas); there **Max jobs per company** returns jobs in feed order, not the newest. The old portals on `careerN.successfactors.com` forbid automated access in robots.txt and are skipped. Sites that show a bot check to every automated visitor (for example jobs.sap.com) cannot be read.
- **Country and remote flag are sometimes worked out from text.** When a job board gives only a location like "San Francisco, CA" or "Remote - Germany", the country and remote flag are derived from that text. This is right in most cases but not always, for example "Remote - EMEA" has no single country and stays empty.
- **Salary only when published.** Many companies do not publish pay. Greenhouse pay ranges do not say per year or per hour, so ranges below 500 are marked as hourly and the rest as yearly.
- **Posted within (days) skips jobs without a date.** BambooHR dates need descriptions turned on; the Actor loads them automatically when you use this filter.
- **Careers page detection is best effort.** It works when the company's page links to or embeds a supported job board in its HTML (Figma, Notion, Linear and Cursor worked in our tests). Pages that load jobs only with JavaScript, or that block automated visits, are not detected. Paste the job board URL in that case.
- **SmartRecruiters company ids.** SmartRecruiters returns an empty list instead of an error for a company id that does not exist, so a typo looks like "no open jobs". Check the id in the URL of the company's SmartRecruiters page.
- **Other systems.** iCIMS, Jobvite, Taleo Business Edition, ADP Recruiting Management and custom-built career sites are not supported.

---

Full documentation, all input options and a free trial: **[Career Site Jobs Scraper on Apify](https://apify.com/pipiagent/career-site-jobs-scraper)**
