# Hostelworld Scraper

Extract every hostel, hotel and guesthouse that [Hostelworld](https://www.hostelworld.com) lists for a city: name, rating, number of reviews, dorm and private room prices, distance to the city centre, badges, coordinates and photos. Type a city name such as "Berlin" or paste a city page link. Travel startups, hostel owners, tour operators, travel bloggers and market researchers use it to compare prices and ratings, track competitors and build destination guides.

- **Just type a city.** "Berlin", "Lisbon" or "Hoi An, Vietnam" is enough. You can also get every city of a whole country at once.
- **The numbers people book on.** Rating out of 10, seven sub-ratings (security, location, staff, atmosphere, cleanliness, value, facilities), review count and the lowest dorm and private price.
- **Optional details.** Turn on one switch to add the full address, description, facilities list, check-in and check-out times, cancellation policy, house rules and payment methods.
- **No login and no proxy needed.** Press Start and get data in seconds.
- **Low price.** $1.50 per 1,000 results.

**Run it online, without code:** [Hostelworld Scraper - Hostels, Prices, Ratings & Reviews Count](https://apify.com/pipiagent/hostelworld-scraper) on Apify (free plan available).

## Run it from Python

```bash
pip install apify-client
export APIFY_TOKEN=<your token>   # Windows: set APIFY_TOKEN=<your token>
python example.py
```

[example.py](example.py) runs the scraper with [input.json](input.json) and saves `hostelworld-scraper.csv`. Edit input.json, or pass another file: `python example.py my-input.json`. The API token is on the [Integrations page](https://console.apify.com/settings/integrations) of Apify Console.

## What data can you get?

| Field | Example |
|---|---|
| Name, type and link | Circus Hostel, HOSTEL, https://www.hostelworld.com/hostels/p/703/circus-hostel/ |
| City, country, address | Berlin, Germany, Weinbergsweg 1a |
| Rating and reviews | 9.14 out of 10 from 8,146 reviews |
| Sub-ratings | Security 9.68, location 9.53, staff 9.26, atmosphere 8.63, cleanliness 9.11, value 8.99, facilities 8.83 |
| Prices from | Dorm bed from 13.27 EUR, private room from 26.88 EUR |
| Location | 1.01 km from the city centre, latitude and longitude |
| Badges | Free WiFi, Hoscar awards, sustainability level |
| Photos | Main photo link plus up to 4 photo links and the total photo count |
| With details on | Full address, description, directions, facilities, check-in and check-out times, free cancellation days, policies, payment methods |

**Step-by-step tutorial:** [Compare Hostel Prices and Ratings Across a City with Python - Hostelworld Data for Budget Travel Planning](https://dev.to/frank0306_2838afa1791aac9/compare-hostel-prices-and-ratings-across-a-city-with-python-hostelworld-data-for-budget-travel-id2)

## Input examples

The first 50 properties in Berlin:

```json
{
    "cities": ["Berlin"],
    "maxItems": 50
}
```

The top 10 hostels in three cities, with full details:

```json
{
    "cities": ["Lisbon", "Hoi An, Vietnam", "https://www.hostelworld.com/hostels/south-america/peru/cusco/"],
    "maxItemsPerCity": 10,
    "propertyTypes": ["HOSTEL"],
    "includeDetails": true
}
```

Every property in Portugal:

```json
{
    "countries": ["Portugal"],
    "maxItems": 1000
}
```

## Output examples

```json
{
    "id": 703,
    "name": "Circus Hostel",
    "propertyType": "HOSTEL",
    "url": "https://www.hostelworld.com/hostels/p/703/circus-hostel/",
    "city": "Berlin",
    "country": "Germany",
    "continent": "Europe",
    "cityId": 26,
    "address": "Weinbergsweg 1a",
    "rating": 9.14,
    "reviewCount": 8146,
    "priceFrom": 13.27,
    "currency": "EUR",
    "dormPriceFrom": 13.27,
    "privatePriceFrom": 26.88,
    "distanceFromCentreKm": 1.01,
    "latitude": 52.530147,
    "longitude": 13.401918,
    "ratingSecurity": 9.68,
    "ratingLocation": 9.53,
    "ratingStaff": 9.26,
    "ratingAtmosphere": 8.63,
    "ratingCleanliness": 9.11,
    "ratingValueForMoney": 8.99,
    "ratingFacilities": 8.83,
    "badges": [
        "Free WiFi"
    ],
    "hoscarAwards": [
        "2025 HOSCARCOUNTRYWINNER Germany place 2"
    ],
    "sustainabilityLevel": null,
    "isNew": false,
    "hasAvailability": true,
    "intro": "Welcome to The Circus Hostel your perfect starting point to discover Berlin! With the Metro and Tram s",
    "imageUrl": "https://a.hwstatic.com/image/upload/f_auto,q_auto,t_40/propertyimages/7/703/hmncsutasctba9hnlaxx.jpg",
    "imageUrls": [
        "https://a.hwstatic.com/image/upload/f_auto,q_auto,t_40/propertyimages/7/703/hmncsutasctba9hnlaxx.jpg",
        "https://a.hwstatic.com/image/upload/f_auto,q_auto,t_40/propertyimages/7/703/z8rw5fxuhc3oaozdvsix.jpg"
    ],
    "totalImages": 30,
    "cityPageUrl": "https://www.hostelworld.com/hostels/europe/germany/berlin/",
    "positionOnCityPage": 1,
    "scrapedAt": "2026-12-08T21:33:27Z"
}
```

With **Include property details** turned on, these fields are added:

```json
{
    "name": "Wombat's City Hostel London",
    "fullAddress": "7 Dock Street",
    "postalCode": "E1 8LL",
    "description": "A safe haven in the middle of the metropolis: Wombat’s took a traditional brick building with roots dating back to the 1800s and set a new standard for hoste...",
    "directions": "From Heathrow Airport\nTake the Piccadilly line towards Oakwood.\nIn South Kensington change to District line towards Upminster.\nGet off at Aldgate East.\nWalki...",
    "facilities": [
        "Free City Maps",
        "Free WiFi",
        "Free Security Lockers",
        "Bicycle Parking",
        "Adaptors",
        "Luggage Storage",
        "Fax Service",
        "24 Hour Reception"
    ],
    "checkInFrom": "14:00",
    "checkInUntil": "00:00",
    "checkOutUntil": "10:00",
    "freeCancellation": true,
    "freeCancellationDaysBefore": 3,
    "policies": [
        "Taxes included"
    ],
    "ageRestriction": false,
    "curfew": false,
    "childrenAllowed": false,
    "petsAllowed": false,
    "paymentMethods": [
        "Visa",
        "Mastercard",
        "VisaDebit",
        "Electron",
        "Maestro",
        "JCB"
    ],
    "lowestPricePerNight": 26.03,
    "lowestPriceCurrency": "EUR",
    "detailsScraped": true
}
```

## How much does it cost?

You pay per saved result: **$1.50 per 1,000 results**. There is no start fee and no monthly rental. Turning on **Include property details** does not change the price.

| Run | Results | Cost |
|---|---|---|
| All properties in one big city (about 55 in Berlin) | 55 | $0.08 |
| Top 10 in 20 cities | 200 | $0.30 |
| A whole country | 1,000 | $1.50 |

Set a maximum charge per run in the run options and the Actor stops when it is reached.

## Limits you should know

- **Only what the city page lists.** Hostelworld city pages show the properties that can be booked now, usually 30 to 100 per big city (55 in Berlin and 92 in London when we tested). Properties without availability are not listed and so are not in the results.
- **Prices are "from" prices in euros.** The prices are the lowest dorm bed and private room prices the city page shows, without dates. Hostelworld showed them in EUR in every test, also from US servers. They are not prices for specific dates and do not include city taxes. Hostelworld works out each "from" price its own way, so a private room can show a lower "from" price than a dorm bed, and `lowestPricePerNight` from the property page can differ from `priceFrom`. When a room type has no price on sale the field is `null`.
- **Order can shift between pages.** Hostelworld sorts the city list itself. Now and then one property moves between page 1 and page 2 while the run reads them, so a full city run can return one property fewer than the total the site shows.
- **City names come from a built-in list.** The Actor knows about 2,800 Hostelworld cities. A city added to Hostelworld later may need its country ("Name, Country") or its page link. England, Scotland, Wales and Northern Ireland are separate countries on Hostelworld; "UK" means England.
- **The short intro is cut by Hostelworld.** The `intro` field is the teaser text from the city page and is often cut after about 100 characters. Turn on **Include property details** for the full description.
- **Details make runs slower.** Without details a city of 50 properties takes about 10 seconds. With details each property needs one more page, about 2 to 3 seconds each on Apify.
- **No reviews, no room lists.** The Actor does not collect review texts, room types or availability for dates.

---

Full documentation, all input options and a free trial: **[Hostelworld Scraper on Apify](https://apify.com/pipiagent/hostelworld-scraper)**
