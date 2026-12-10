# AllEvents Scraper

Extract public event listings from [AllEvents](https://allevents.in), an event discovery site that lists concerts, parties, comedy shows, workshops, festivals and more in thousands of cities worldwide. Use it to build local event calendars, find venues and organizers for outreach, track what is on in a market, or feed a travel or city guide app.

- **One row per event.** Name, start and end time, venue, full address, coordinates, category, ticket price, organizer, image and link.
- **Times in UTC and local time.** Every event has its start and end time in UTC and in the event's own local time, with the UTC offset.
- **Filter by category and date.** Today, tomorrow, this weekend or any date range, in any city.
- **No login and no proxy needed.** Press Start and get data.
- **Low price.** $0.60 per 1,000 results.

**Run it online, without code:** [AllEvents Scraper - City Events, Dates, Venues & Ticket Prices](https://apify.com/pipiagent/allevents-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `allevents-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example |
|---|---|
| Event name and link | "FAIRMONT HOTEL New Years Eve San Francisco 2027", https://allevents.in/san-francisco/... |
| Start and end time | `startDate` 2027-01-01T05:00:00Z, `startLocal` 2026-12-31T21:00:00-08:00 |
| Venue and address | Fairmont San Francisco, 950 Mason Street, San Francisco, United States |
| City, region, country | San Francisco, CA, United States, US |
| Coordinates | 37.792389, -122.410446 |
| Category and tags | new-year, parties, dance / salsa, hip hop |
| Ticket price | "USD 150 to 319", `priceMin` 150.04, `priceMax` 319.11, `currency` USD, `isFree` |
| Organizer | Aykut Events, organizer ID |
| Popularity | Number of people marked as interested, featured flag |
| Images | Full size image and thumbnail links |
| With **Add event page details** | Full description, performers, organizer link, event type, ticket availability |

## Input examples

The next 20 events in Berlin:

```json
{
    "cities": ["berlin"],
    "maxItems": 20
}
```

Comedy shows this weekend in New York and London, with full descriptions:

```json
{
    "cities": ["new-york", "london"],
    "category": "comedy",
    "when": "thisWeekend",
    "includeDetails": true,
    "maxItems": 200
}
```

Everything on New Year's Eve and New Year's Day in San Francisco:

```json
{
    "cities": ["san-francisco"],
    "dateFrom": "2026-12-31",
    "dateTo": "2027-01-01",
    "maxItems": 1000
}
```

Pasted links: a category page, a day page and a single event:

```json
{
    "startUrls": [
        "https://allevents.in/berlin/jazz",
        "https://allevents.in/mumbai/2026-12-24",
        "https://allevents.in/berlin/bln-reunion-indoor-festival-121226-berlin/200029983997151"
    ]
}
```

## Output examples

An event from a city list (real result from a test run):

```json
{
    "eventId": "100001996652226558",
    "name": "FAIRMONT HOTEL New Years Eve San Francisco 2027",
    "url": "https://allevents.in/san-francisco/fairmont-hotel-new-years-eve-san-francisco-2027/100001996652226558",
    "startDate": "2027-01-01T05:00:00Z",
    "endDate": "2027-01-01T09:30:00Z",
    "startLocal": "2026-12-31T21:00:00-08:00",
    "endLocal": "2027-01-01T01:30:00-08:00",
    "utcOffset": "-08:00",
    "dateText": "Thu Dec 31 2026 at 09:00 pm",
    "venueName": "Fairmont San Francisco",
    "address": "Fairmont San Francisco, 950 Mason Street, San Francisco, United States",
    "city": "San Francisco",
    "region": "CA",
    "country": "United States",
    "countryCode": "US",
    "latitude": 37.792389,
    "longitude": -122.410446,
    "category": "new-year",
    "categories": ["new-year", "entertainment", "parties", "dance", "festivals"],
    "tags": ["salsa", "hip hop", "festival"],
    "priceText": "USD 150 to 319",
    "priceMin": 150.04,
    "priceMax": 319.11,
    "currency": "USD",
    "isFree": false,
    "ticketUrl": null,
    "organizerName": "Aykut Events",
    "organizerId": "18607598",
    "organizerUrl": null,
    "interestedCount": 3,
    "featured": true,
    "eventStatus": "scheduled",
    "attendanceMode": "offline",
    "imageUrl": "https://cdn-az.allevents.in/events6/banners/b93730cd147064959e4a00c71d5898edfbe7d88c989fb21067a1f98dcbb62f07-rimg-w1200-h675-dc080808-gmir.jpg?v=1787167274",
    "thumbnailUrl": "https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F1190294239%2F20368589%2F1%2Foriginal.20260804-155641?auto=format%2Ccompress&q=75&sharp=10&s=8db9c8dc390afa0a3883e698f8f79abc",
    "shortUrl": "https://allevents.in/san-francisco/100001996652226558",
    "sourceUrl": "https://allevents.in/san-francisco/2026-12-31",
    "searchCity": "san-francisco",
    "scrapedAt": "2026-12-08T21:22:04Z"
}
```

The extra fields added by **Add event page details** (shortened):

```json
{
    "name": "A+ Asian Comedy. Asian Stand Up Comedy in NYC's Broadway Theater District.",
    "organizerName": "A+ Asian Comedy",
    "organizerUrl": "https://allevents.in/org/a-asian-comedy/24508861",
    "eventType": "Event",
    "description": "NYC's ultimate Asian stand up comedy show. Hilarious comedians as seen on Netflix, HBO, Hulu, and TikTok.\n\nAbout this Event\n\nA+ Asian Comedy is the ultimate Asian stand up comedy show...",
    "performers": [],
    "ticketAvailability": "InStock"
}
```

## How much does it cost?

You pay per saved event: **$0.60 per 1,000 results**. There is no start fee and no monthly rental. Turning on **Add event page details** does not change the price, it only makes the run slower.

| Run | Results | Cost |
|---|---|---|
| Next 100 events in one city | 100 | $0.06 |
| One weekend in 10 cities | 1,000 | $0.60 |
| A full month of a large city | 10,000 | $6.00 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **Only what allevents.in lists.** The Actor reads the public list pages of allevents.in. If an event is not on the site, it is not in the results.
- **A city list is long but not endless.** A city list page holds 45 events and a category page 15. **Max pages per list** (default 50) caps how deep each list is read. Large cities like Berlin have about 200 pages.
- **Unknown city names are skipped.** If a city name does not exist, allevents.in sends the visitor to a similar looking city. The Actor detects this, skips that city and writes a warning in the log, so you never get events from the wrong place.
- **Category plus date is filtered by the Actor.** allevents.in has no page for "a category on a certain day". The Actor reads the category list and keeps the events on your dates, and stops after 5 pages in a row without a match. A few matching events further down the list can be missed.
- **Some times are placeholders.** When `dateText` shows only a date and no time, the organizer did not give a start time and the time in `startDate` is a default from the site. For many events the end time is the same as the start time, which means no end time was given.
- **A few UTC offsets are wrong on the site.** We saw some New York events in December with offset -04:00 instead of -05:00. The local time is still right; the UTC time is then off by one hour.
- **Prices are not always shown.** In our tests 23% to 35% of events had a price. Ticket resellers often show none. **Add event page details** fills in prices for some more events.
- **Event page details are not available for every event.** Some event pages, mostly ticket reseller listings, have no description and no structured data. Those events keep the list data and the detail fields stay empty.
- **Detail mode is slower.** It opens one extra page per event, about one second each.
- **Proxies do not help here.** allevents.in refused requests sent through Apify's shared datacenter proxy in our tests, while direct requests from Apify's servers worked. The Actor therefore runs without a proxy. If the site refuses a request, the Actor waits 30 seconds, tries once more and then stops with the results saved so far.
- **Old date pages are not read.** allevents.in's robots.txt blocks date pages from 2013 to 2023, so the Actor does not open them.

---

Full documentation, all input options and a free trial: **[AllEvents Scraper on Apify](https://apify.com/pipiagent/allevents-scraper)**
