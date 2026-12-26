# GeBIZ Tenders Scraper

Extract Singapore Government procurement opportunities from [GeBIZ](https://www.gebiz.gov.sg), the official portal where Singapore ministries, statutory boards and schools publish their tenders, quotations and contract awards. Use it to find new business opportunities, watch competitors' wins, research public spending or feed a tender alert system.

This is an unofficial tool. It is not affiliated with, endorsed by or connected to GeBIZ, the Ministry of Finance or the Singapore Government.

- **Open, closed and awarded opportunities.** Open tenders you can still bid for, plus opportunities that are pending award, awarded, cancelled or closed without an award.
- **Award data included.** Awarded opportunities come with the supplier name, the award value and the award date.
- **Uses the site's own search and filters.** Keyword search, "published today / past 2 days / past 7 days" and sorting by closing date, plus filters for notice type, category and agency.
- **Optional details.** Procurement method, contract period, remarks, contact persons, site briefing, items to quote for and the names of the tender documents.
- **Clean output.** English field names, dates in ISO 8601 (UTC) next to the original Singapore time text, one row per opportunity.
- **No login and no proxy needed.** Press Start and get data.
- **Low price.** $1 per 1,000 results.

**Run it online, without code:** [GeBIZ Tenders Scraper - Singapore Government Procurement](https://apify.com/pipiagent/gebiz-tenders-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `gebiz-tenders-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example | Where it comes from |
|---|---|---|
| Document number, reference number | `PUB000ETT26000156`, `CW-RC/33260168` | Listing |
| Notice type | Tender, Tender Lite, Quotation, Request for Information, Qualification | Listing |
| Status | OPEN, PENDING AWARD, AWARDED, CANCELLED, NO AWARD, CLOSED | Listing |
| Title and agency | "Supply and Delivery of Biological Larvicide...", Public Utilities Board | Listing |
| Procurement category | Dental, Medical & Laboratory ⇒ Others | Listing |
| Published and closing date | `2026-12-10T16:05:00Z` plus the original text "11 Dec 2026 12:05 AM" | Listing |
| Submission method | Electronic Submission | Listing |
| Latest corrigendum | Date and text of the latest change notice | Listing |
| Award | Supplier, value, currency, award date | Listing (awarded only) |
| Description, remarks | Full description written by the agency | Details |
| Procurement type, method, nature | Goods, Open Tender, Period Contract | Details |
| Contract period, offer validity | `2027-07-01` to `2030-06-30`, 120 Days | Details |
| WTO-GPA/FTA coverage, two envelope bidding | Yes / No | Details |
| Contact persons | Role, name, email, phone, address | Details |
| Site briefing | Date, time, venue, whether attendance is compulsory | Details |
| Items to respond | Description, unit, quantity, delivery schedule | Details |
| Tender documents | File names (download needs a GeBIZ login) | Details |
| Corrigendum history | Every version with date and text | Details |

"Listing" fields come with every result. "Details" fields are added when **Include details from each opportunity page** is on.

**Step-by-step tutorial:** [Who Wins Singapore Government Contracts? GeBIZ Tenders and Awards into pandas with Python](https://dev.to/frank0306_2838afa1791aac9/who-wins-singapore-government-contracts-gebiz-tenders-and-awards-into-pandas-with-python-1gk5)

## Input examples

All open opportunities published in the last 7 days:

```json
{
    "listing": "open",
    "publishedWithin": "past7days",
    "maxItems": 500
}
```

Open IT and construction opportunities that close soonest, with full details:

```json
{
    "listing": "open",
    "sortBy": "closingDate",
    "categories": ["IT&Telecommunication", "Construction"],
    "includeDetails": true,
    "maxItems": 100
}
```

Recent contract awards that mention "cleaning":

```json
{
    "listing": "awarded",
    "keyword": "cleaning",
    "maxItems": 200
}
```

Everything one agency has open right now:

```json
{
    "listing": "open",
    "keyword": "Land Transport Authority",
    "maxItems": 100
}
```

## Output examples

An open tender:

```json
{
    "documentNumber": "PUB000ETT26000156",
    "referenceNumber": "CW-RC/33260168",
    "noticeType": "Tender",
    "status": "OPEN",
    "title": "Supply and Delivery of Biological Larvicide, BTI Water-Dispersible Granules",
    "agency": "Public Utilities Board",
    "procurementCategory": "Dental, Medical & Laboratory ⇒ Others",
    "categoryMain": "Dental, Medical & Laboratory",
    "categorySub": "Others",
    "publishedAt": "2026-12-10T16:05:00Z",
    "publishedText": "11 Dec 2026 12:05 AM",
    "closingAt": "2027-01-07T08:00:00Z",
    "closingText": "07 Jan 2027 04:00PM",
    "closingDateUpdated": false,
    "submissionMethod": "Electronic Submission",
    "awardedTo": null,
    "awardValue": null,
    "awardCurrency": null,
    "awardValueText": null,
    "awardedDate": null,
    "corrigendumDate": null,
    "corrigendumText": null,
    "otherNotes": null,
    "url": "https://www.gebiz.gov.sg/ptn/opportunity/directlink.xhtml?docCode=PUB000ETT26000156",
    "listing": "open",
    "scrapedAt": "2026-12-10T21:12:49Z"
}
```

An award:

```json
{
    "documentNumber": "ITA000ETT26000016",
    "referenceNumber": "ITT-2026-392",
    "noticeType": "Tender",
    "status": "AWARDED",
    "title": "Proposed Addition And Alteration Works For MDDI and NLB",
    "agency": "Ministry of Digital Development and Information",
    "procurementCategory": "Construction ⇒ Renovation Supplies & Services",
    "publishedAt": "2026-09-01T08:50:00Z",
    "publishedText": "01 Sep 2026 04:50 PM",
    "closingAt": "2026-10-14T08:00:00Z",
    "closingText": "14 Oct 2026 04:00PM",
    "closingDateUpdated": true,
    "submissionMethod": "Electronic Submission",
    "awardedTo": "KJS CONSTRUCTION PTE LTD",
    "awardValue": 2288800.0,
    "awardCurrency": "SGD",
    "awardValueText": "2,288,800.00 (SGD)",
    "awardedDate": "2026-12-10",
    "corrigendumDate": "2026-10-09",
    "corrigendumText": "Corrigendum Notice no 3 - Please refer to the attached documents for details.",
    "url": "https://www.gebiz.gov.sg/ptn/opportunity/directlink.xhtml?docCode=ITA000ETT26000016",
    "listing": "awarded"
}
```

Fields added by **Include details** (contact names, emails and phone numbers replaced with placeholders here):

```json
{
    "description": "Supply and Delivery of Biological Larvicide, BTI Water-Dispersible Granules",
    "remarks": null,
    "procurementType": "Goods",
    "tenderType": "Expenditure",
    "procurementNature": "Period Contract",
    "procurementMethod": "Open Tender",
    "periodContractStart": "2027-07-01",
    "periodContractEnd": "2030-06-30",
    "offerValidity": "120 Days",
    "coveredByWtoGpaFta": "Yes",
    "twoEnvelopeBidding": "No",
    "requestForProposal": "No",
    "awardingAgency": "Public Utilities Board",
    "siteBriefing": null,
    "contacts": [
        {
            "role": "Primary",
            "name": "OFFICER NAME",
            "email": "officer@example.gov.sg",
            "phone": "60000000",
            "address": "Catchment & Waterways Department, PUB Punggol Tidal Gates, Off Seletar North Link, Singapore 797614"
        }
    ],
    "items": [
        {
            "label": "Schedule of Rates No. 1",
            "mandatory": "Yes",
            "description": "Supply and Delivery of Biological Larvicide, BTI Water-Dispersible Granules",
            "lines": [
                {
                    "lineNo": "1",
                    "description": "Supply and Delivery of Biological Larvicide, BTI Water-Dispersible Granules",
                    "unitOfMeasurement": "LOT",
                    "quantity": "1.0000",
                    "unitPrice": "9,400,000.0000 (SGD)"
                }
            ]
        }
    ],
    "documents": null,
    "documentsOnMorePages": false,
    "corrigenda": null
}
```

An opportunity with documents and change notices adds for example `"documents": ["01 ITT-2026-392 Document.pdf", "02-2 Annex A2 Price Schedule (NLB).xlsx", ...]` and `"corrigenda": [{"version": "Version 3", "date": "2026-10-09", "text": "Corrigendum Notice no 3 - Please refer to the attached documents for details."}, ...]`.

## How much does it cost?

You pay per saved result: **$1.00 per 1,000 results**. There is no start fee and no monthly rental. Turning on **Include details** does not change the price.

| Run | Results | Cost |
|---|---|---|
| Today's new opportunities | about 5 to 100 | $0.01 to $0.10 |
| Every open opportunity on GeBIZ | about 600 | about $0.60 |
| 2,000 recent awards | 2,000 | $2.00 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **GeBIZ keeps closed opportunities for a limited time.** The closed lists hold opportunities that closed in the last 6 months or were awarded in the last month (about 7,500 in December 2026, of which about 4,800 awarded). Older awards are not on the public listing.
- **Speed.** The Actor reads GeBIZ politely, one page of 10 opportunities every 1 to 2 seconds. All open opportunities (about 600) take one to two minutes. With **Include details** each result needs two or three more page loads, so expect about 4 seconds per result (10 results with details took 40 seconds in our tests).
- **The keyword search is GeBIZ's own.** It looks in the title, document number and agency name, not in the category, and it is strict about word forms. If a word finds little, try variants ("clean", "cleaning", "cleaners") in separate runs, or use the category filter instead.
- **Published within, on the closed lists,** is applied to the results after reading them, because GeBIZ offers that filter on the Open list only. The Actor still reads the pages in between, so combine it with a keyword or **Max pages** on the large closed lists.
- **Category, agency and notice type filters** are applied after reading each page, so a narrow filter on a big list reads many pages to find matches. Category and agency filters match any part of the name, so "IT" also matches "Facilities". Use "IT&Telecommunication" for the IT category.
- **Tender documents cannot be downloaded.** GeBIZ shows only their names to visitors who are not logged in, and only the first 10. `documentsOnMorePages` is `true` when there are more.
- **Long item lists are cut.** Details keep up to 100 items per opportunity and up to 100 rows per table, as shown on the first page of each table.
- **Multiple suppliers.** When an award went to several suppliers, GeBIZ shows "Multiple Suppliers" in `awardedTo` and the total value.
- **Times are Singapore time on the site.** `publishedAt` and `closingAt` are converted to UTC (Singapore is UTC+8). `awardedDate`, `corrigendumDate` and contract dates are calendar dates without a time.

---

Full documentation, all input options and a free trial: **[GeBIZ Tenders Scraper on Apify](https://apify.com/pipiagent/gebiz-tenders-scraper)**
