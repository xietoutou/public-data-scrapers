# Billboard Charts Scraper

Get the weekly [Billboard](https://www.billboard.com/charts/) music charts as clean data: the Billboard Hot 100, Billboard 200, Billboard Global 200, Artist 100 and about 240 genre, country and airplay charts. Pull this week's chart or any past week, back to the first Hot 100 in August 1958. Music marketers, labels, artist managers, journalists, data analysts and researchers use it to track hits over time, build dashboards and study music trends.

- **Every weekly chart on billboard.com.** Hot 100, Billboard 200, Global 200, Artist 100, Streaming Songs, Radio Songs, Country, Latin, R&B/Hip-Hop, Rock, Dance, K-pop, Hits of the World and more. Year-end chart pages work too.
- **Full chart history.** Choose a date range, a list of weeks or the latest N weeks. A date is moved to its chart week for you.
- **More than rank, title and artist.** Last week, position change, peak, weeks on chart, weeks at No. 1, debut position and date, peak date, new and re-entry flags, Billboard's weekly chart awards such as "Highest ranking debut" or "Biggest gain in streams", cover image and links.
- **No login and no proxy needed.** Press Start and get data.
- **Low price.** $0.50 per 1,000 results, no start fee.

**Run it online, without code:** [Billboard Charts Scraper - Hot 100, Billboard 200 & History](https://apify.com/pipiagent/billboard-charts-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `billboard-charts-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example | What it means |
|---|---|---|
| `chartName`, `chartSlug` | Billboard Hot 100, `hot-100` | Which chart |
| `chartDate` | 2026-12-05 | The chart week (the date Billboard gives the chart) |
| `rank` | 5 | Position this week |
| `title`, `artist` | Rockin' Around The Christmas Tree, Brenda Lee | Song or album title and the artist. Artist charts such as the Artist 100 have no title |
| `lastWeekRank`, `positionChange` | 14, 9 | Position last week and how many places it moved (positive means up) |
| `peakRank`, `peakDate` | 1, 2023-12-09 | Best position ever on this chart and the week it was reached |
| `weeksOnChart`, `weeksAtNumberOne` | 74, 3 | Total weeks on the chart and weeks spent at No. 1 |
| `isNew`, `isReEntry` | false, false | New on the chart this week, or back on it after dropping off |
| `debutRank`, `debutDate` | 64, 1960-12-12 | First position and first week on the chart |
| `awards` | Biggest gain in streams | Billboard's weekly awards, such as Highest ranking debut, Greatest gainer this week, Biggest gain in airplay, Gains In Performance |
| `imageUrl` | https://charts-static.billboard.com/... | Cover or artist image (180 x 180 pixels) |
| `artistUrl`, `chartHistoryUrl` | https://www.billboard.com/artist/... | The artist's Billboard page and chart history page, when Billboard links them |
| `chartUrl` | https://www.billboard.com/charts/hot-100/2026-12-05/ | Link to that exact chart week |

The **List all charts** mode returns every chart in the billboard.com chart menu with its name, slug, menu group (for example "Country" or "Hits of the World") and link.

**Step-by-step tutorial:** [Billboard Hot 100 and Billboard 200 Chart Data in Python - Any Week Back to 1958, Straight into pandas](https://dev.to/frank0306_2838afa1791aac9/billboard-hot-100-and-billboard-200-chart-data-in-python-any-week-back-to-1958-straight-into-1f3f)

## Input examples

This week's Billboard Hot 100 (the default):

```json
{
    "charts": ["hot-100"],
    "maxItems": 100
}
```

The top 10 of the Billboard 200 and the Global 200 for every week of 2025:

```json
{
    "charts": ["billboard-200", "billboard-global-200"],
    "startDate": "2025-01-01",
    "endDate": "2025-12-31",
    "maxItemsPerChart": 10,
    "maxItems": 2000
}
```

Specific weeks, for example birthdays or anniversaries:

```json
{
    "charts": ["hot-100", "country-songs"],
    "dates": ["1985-07-13", "1999-12-25"],
    "maxItems": 1000
}
```

The last 4 weeks of the Artist 100, and a chart week pasted as a URL:

```json
{
    "charts": ["artist-100", "https://www.billboard.com/charts/hot-100/1958-08-04/"],
    "latestWeeks": 4,
    "maxItems": 1000
}
```

List all charts:

```json
{
    "mode": "listCharts",
    "maxItems": 500
}
```

## Output examples

A song on the Hot 100:

```json
{
    "type": "entry",
    "chartSlug": "hot-100",
    "chartName": "Billboard Hot 100",
    "chartDate": "2026-12-05",
    "requestedDate": null,
    "rank": 2,
    "title": "All I Want For Christmas Is You",
    "artist": "Mariah Carey",
    "lastWeekRank": 4,
    "positionChange": 2,
    "peakRank": 1,
    "weeksOnChart": 83,
    "weeksAtNumberOne": 22,
    "isNew": false,
    "isReEntry": false,
    "debutRank": 83,
    "debutDate": "2000-01-08",
    "peakDate": "2019-12-21",
    "awards": ["Gains In Performance"],
    "imageUrl": "https://charts-static.billboard.com/img/1994/12/mariah-carey-qmg-alliwantforchristmasisyou-7ve-180x180.jpg",
    "artistUrl": "https://www.billboard.com/artist/mariah-carey/",
    "chartHistoryUrl": "https://www.billboard.com/artist/mariah-carey/chart-history/hsi/",
    "chartUrl": "https://www.billboard.com/charts/hot-100/2026-12-05/",
    "scrapedAt": "2026-12-05T06:29:26Z"
}
```

A past week, asked for with a date:

```json
{
    "type": "entry",
    "chartSlug": "hot-100",
    "chartName": "Billboard Hot 100",
    "chartDate": "1985-07-13",
    "requestedDate": "1985-07-13",
    "rank": 1,
    "title": "A View To A Kill",
    "artist": "Duran Duran",
    "lastWeekRank": 2,
    "positionChange": 1,
    "peakRank": 1,
    "weeksOnChart": 9,
    "weeksAtNumberOne": 1,
    "isNew": false,
    "isReEntry": false,
    "debutRank": 43,
    "debutDate": "1985-05-18",
    "peakDate": "1985-07-13",
    "awards": [],
    "imageUrl": "https://charts-static.billboard.com/img/1981/04/duran-duran-59l-180x180.jpg",
    "artistUrl": "https://www.billboard.com/artist/duran-duran/",
    "chartHistoryUrl": "https://www.billboard.com/artist/duran-duran/chart-history/hsi/",
    "chartUrl": "https://www.billboard.com/charts/hot-100/1985-07-13/",
    "scrapedAt": "2026-12-05T06:06:41Z"
}
```

A chart from the chart list:

```json
{
    "type": "chart",
    "chartSlug": "billboard-200",
    "chartName": "Billboard 200",
    "category": "Top Charts",
    "isAllTimeList": false,
    "chartUrl": "https://www.billboard.com/charts/billboard-200/",
    "scrapedAt": "2026-12-05T06:05:30Z"
}
```

## How much does it cost?

You pay per saved result: **$0.50 per 1,000 results** ($0.0005 per result). One result is one chart position in one week, or one chart in the chart list. There is no start fee and no monthly rental.

| Run | Results | Cost |
|---|---|---|
| This week's Hot 100 | 100 | $0.05 |
| Billboard 200, every week of one year | 10,400 | $5.20 |
| Hot 100 top 10, every week since 1958 (about 3,570 weeks) | about 35,700 | about $17.85 |
| List of all charts | about 245 | about $0.12 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **Some charts show only part of the list.** billboard.com shows visitors the top 25 or top 50 of many charts, for example Digital Song Sales (25), Streaming Songs (50), Radio Songs (50), Hot 100 Songwriters (25) and most Hits of the World charts (25). The Actor returns what the page shows.
- **No songwriter, producer, label or RIAA credits.** Billboard shows these only to logged-in Billboard Pro subscribers, so the Actor does not collect them.
- **History depends on the chart.** Measured start weeks: Hot 100 1958-08-04, Billboard 200 1963-08-17, Hot Country Songs and Hot R&B/Hip-Hop Songs 1958-10-20, Hot Latin Songs 1986-09-06, Hot Rap Songs 1989-03-11, Radio Songs 1990-11-03, Canadian Hot 100 2007-03-31, Official UK Songs 2011-01-29, Japan Hot 100 2011-04-09, Holiday 100 2011-12-10, Streaming Songs 2013-01-26, Artist 100 2014-07-19, Emerging Artists 2017-09-02, Billboard Global 200 and Global Excl. U.S. 2020-09-19. A date before a chart's first week starts at its first week.
- **Dates move to the chart week.** Billboard dates each chart by week. A date you enter gets the chart week on or after it, for example 2024-01-03 gives the chart dated 2024-01-06. `requestedDate` shows what you asked for. Seasonal charts such as the Holiday 100 only exist for part of the year, so a range skips the weeks without a chart.
- **About 1 to 2 seconds per chart week.** The Actor reads one chart page at a time, about one second apart, to be polite to billboard.com. 52 weeks take about 1 to 2 minutes, every Hot 100 week since 1958 takes about 1 to 2 hours.
- **Images are small and not always there.** Images are 180 x 180 pixel thumbnails. Older charts often have no image, and `artistUrl` is filled only when Billboard links the artist (about three in four entries on a recent Hot 100).
- **Year-end and all-time lists have fewer fields.** Pages such as `https://www.billboard.com/charts/year-end/2025/hot-100-songs/` or the Greatest of All Time lists give rank, title, artist and image, but no weekly numbers, and they have no past weeks.
- **Future weeks do not exist yet.** A date after the current chart week returns nothing for that week.

---

Full documentation, all input options and a free trial: **[Billboard Charts Scraper on Apify](https://apify.com/pipiagent/billboard-charts-scraper)**
