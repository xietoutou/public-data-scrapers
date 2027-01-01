# Public Data Scrapers

Ready-made scrapers for YouTube, app stores, news, newsletters, SEC filings, job boards, sports, e-commerce and Chinese platforms, with a Python example for each. Every scraper runs in the cloud on [Apify](https://apify.com/pipiagent): no proxies, no browser and no API keys of the scraped sites. Results come out as JSON, CSV or Excel.

## Quick start

1. Create a free [Apify account](https://console.apify.com/sign-up) and copy your API token from [Integrations](https://console.apify.com/settings/integrations).
2. `pip install apify-client` and set the `APIFY_TOKEN` environment variable.
3. Open the folder of the scraper you need, edit `input.json` and run `python example.py`.

Prefer clicking? Every scraper also runs from its Store page with a form, no code needed.

## YouTube and Telegram

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [YouTube Scraper](youtube-scraper/) | Video Details, Search, Channels & Comments | $1.00 | [Run on Apify](https://apify.com/pipiagent/youtube-scraper) |
| [YouTube Search Scraper](youtube-search-scraper/) | Video Search Results by Keyword | $1.00 | [Run on Apify](https://apify.com/pipiagent/youtube-search-scraper) |
| [YouTube Channel Videos Scraper](youtube-channel-videos-scraper/) | All Uploads with Stats | $1.00 | [Run on Apify](https://apify.com/pipiagent/youtube-channel-videos-scraper) |
| [YouTube Shorts Scraper](youtube-shorts-scraper/) | Views, Likes, Channels & Hashtags | $1.00 | [Run on Apify](https://apify.com/pipiagent/youtube-shorts-scraper) |
| [YouTube Playlist Scraper](youtube-playlist-scraper/) | Export Playlist Videos to CSV | $1.00 | [Run on Apify](https://apify.com/pipiagent/youtube-playlist-scraper) |
| [YouTube Comments Scraper](youtube-comments-scraper/) | Export Video Comments & Replies | $1.00 | [Run on Apify](https://apify.com/pipiagent/youtube-comments-scraper) |
| [Telegram Channel Scraper](telegram-channel-scraper/) | Export Posts, Views & Reactions | $1.00 | [Run on Apify](https://apify.com/pipiagent/telegram-channel-scraper) |

## App reviews

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Google Play Store Reviews Scraper](google-play-reviews-scraper/) | Export Android App Reviews | $0.20 | [Run on Apify](https://apify.com/pipiagent/google-play-reviews-scraper) |
| [App Store Reviews Scraper](app-store-reviews-scraper/) | iOS & Apple App Reviews by Country | $0.25 | [Run on Apify](https://apify.com/pipiagent/app-store-reviews-scraper) |

## News, newsletters and trends

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Google News Scraper](google-news-scraper/) | News Headlines, Topics, Dates & Links | $1.50 | [Run on Apify](https://apify.com/pipiagent/google-news-scraper) |
| [Google Trends Scraper](google-trends-scraper/) | Keyword Trends, Related & Trending | $1.50 | [Run on Apify](https://apify.com/pipiagent/google-trends-scraper) |
| [Substack Scraper](substack-scraper/) | Posts, Comments, Leaderboards & Subscribers | $1.00 | [Run on Apify](https://apify.com/pipiagent/substack-scraper) |

## Finance and prediction markets

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [SEC EDGAR Scraper](sec-edgar-scraper/) | Filings, Full-Text Search & XBRL Financials | $1.00 | [Run on Apify](https://apify.com/pipiagent/sec-edgar-scraper) |
| [ASX Announcements Scraper](asx-announcements-scraper/) | Company Announcements & PDFs | $3.00 | [Run on Apify](https://apify.com/pipiagent/asx-announcements-scraper) |
| [Kalshi Scraper](kalshi-markets-scraper/) | Prediction Market Odds, Order Books & Trades | $1.00 | [Run on Apify](https://apify.com/pipiagent/kalshi-markets-scraper) |

## Sports

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [ESPN Scraper](espn-scraper/) | NBA & NFL Box Scores, Player Stats & Standings | $1.00 | [Run on Apify](https://apify.com/pipiagent/espn-scraper) |
| [Sports Injury Reports](sports-injury-reports/) | NFL, NBA, MLB, NHL Injury Status | $0.50 | [Run on Apify](https://apify.com/pipiagent/sports-injury-reports) |

## Music

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Billboard Charts Scraper](billboard-charts-scraper/) | Hot 100, Billboard 200 & History | $0.50 | [Run on Apify](https://apify.com/pipiagent/billboard-charts-scraper) |

## Events and travel

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [AllEvents Scraper](allevents-scraper/) | City Events, Dates, Venues & Ticket Prices | $0.60 | [Run on Apify](https://apify.com/pipiagent/allevents-scraper) |
| [Hostelworld Scraper](hostelworld-scraper/) | Hostels, Prices, Ratings & Reviews Count | $1.50 | [Run on Apify](https://apify.com/pipiagent/hostelworld-scraper) |

## Jobs

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Career Site Jobs Scraper](career-site-jobs-scraper/) | ATS Job Postings: Greenhouse, Lever | $1.00 | [Run on Apify](https://apify.com/pipiagent/career-site-jobs-scraper) |
| [Greenhouse Jobs Scraper](greenhouse-jobs-scraper/) | All Jobs from Any Greenhouse Board | $1.00 | [Run on Apify](https://apify.com/pipiagent/greenhouse-jobs-scraper) |
| [Lever Jobs Scraper](lever-jobs-scraper/) | All Jobs from Any jobs.lever.co Board | $1.00 | [Run on Apify](https://apify.com/pipiagent/lever-jobs-scraper) |
| [Ashby Jobs Scraper](ashby-jobs-scraper/) | Startup & Tech Jobs from jobs.ashbyhq.com | $1.00 | [Run on Apify](https://apify.com/pipiagent/ashby-jobs-scraper) |
| [Workday Jobs Scraper](workday-jobs-scraper/) | Job Postings from Workday Career Sites | $1.00 | [Run on Apify](https://apify.com/pipiagent/workday-jobs-scraper) |
| [Remote Jobs Scraper](remote-jobs-scraper/) | Work From Home Jobs from Remote OK & More | $1.00 | [Run on Apify](https://apify.com/pipiagent/remote-jobs-scraper) |
| [Arbeitsagentur Jobs Scraper](arbeitsagentur-jobs-scraper/) | German Jobs from Bundesagentur | $1.00 | [Run on Apify](https://apify.com/pipiagent/arbeitsagentur-jobs-scraper) |
| [Work at a Startup Jobs Scraper](workatastartup-jobs-scraper/) | Y Combinator Startup Jobs | $0.60 | [Run on Apify](https://apify.com/pipiagent/workatastartup-jobs-scraper) |
| [Himalayas Jobs Scraper](himalayas-jobs-scraper/) | Remote Jobs with Salaries | $1.00 | [Run on Apify](https://apify.com/pipiagent/himalayas-jobs-scraper) |
| [Hirist Jobs Scraper](hirist-jobs-scraper/) | IT & Tech Jobs India (hirist.tech) | $1.80 | [Run on Apify](https://apify.com/pipiagent/hirist-jobs-scraper) |
| [IIMJobs Jobs Scraper](iimjobs-jobs-scraper/) | MBA, Finance & Management Jobs India | $1.20 | [Run on Apify](https://apify.com/pipiagent/iimjobs-jobs-scraper) |
| [Instahyre Jobs Scraper](instahyre-jobs-scraper/) | India Tech, Sales & Operations Jobs | $1.00 | [Run on Apify](https://apify.com/pipiagent/instahyre-jobs-scraper) |
| [Taleo Jobs Scraper](taleo-jobs-scraper/) | All Jobs from Any Oracle Taleo Career Site | $1.00 | [Run on Apify](https://apify.com/pipiagent/taleo-jobs-scraper) |
| [SuccessFactors Jobs Scraper](successfactors-jobs-scraper/) | All Jobs from SAP Career Sites | $1.00 | [Run on Apify](https://apify.com/pipiagent/successfactors-jobs-scraper) |
| [EURAXESS Jobs Scraper](euraxess-jobs-scraper/) | Research Jobs, PhD & Postdoc Positions | $0.80 | [Run on Apify](https://apify.com/pipiagent/euraxess-jobs-scraper) |
| [SmartRecruiters Jobs Scraper](smartrecruiters-jobs-scraper/) | All Jobs from Any Company | $1.00 | [Run on Apify](https://apify.com/pipiagent/smartrecruiters-jobs-scraper) |
| [Workable Jobs Scraper](workable-jobs-scraper/) | All Jobs from apply.workable.com | $1.00 | [Run on Apify](https://apify.com/pipiagent/workable-jobs-scraper) |
| [Personio Jobs Scraper](personio-jobs-scraper/) | All Jobs from jobs.personio.de | $1.00 | [Run on Apify](https://apify.com/pipiagent/personio-jobs-scraper) |
| [Teamtailor Jobs Scraper](teamtailor-jobs-scraper/) | All Jobs from Teamtailor Career Sites | $1.00 | [Run on Apify](https://apify.com/pipiagent/teamtailor-jobs-scraper) |
| [jobs.ac.uk Scraper](jobs-ac-uk-scraper/) | UK Academic, University & PhD Jobs | $0.50 | [Run on Apify](https://apify.com/pipiagent/jobs-ac-uk-scraper) |
| [Recruitee Jobs Scraper](recruitee-jobs-scraper/) | All Jobs from Recruitee Career Sites | $1.00 | [Run on Apify](https://apify.com/pipiagent/recruitee-jobs-scraper) |
| [BambooHR Jobs Scraper](bamboohr-jobs-scraper/) | All Jobs from BambooHR Career Pages | $1.00 | [Run on Apify](https://apify.com/pipiagent/bamboohr-jobs-scraper) |
| [Impactpool Jobs Scraper](impactpool-jobs-scraper/) | UN, NGO & Development Jobs | $0.80 | [Run on Apify](https://apify.com/pipiagent/impactpool-jobs-scraper) |
| [Talent.com Jobs Scraper](talent-com-jobs-scraper/) | Job Listings from 77 Countries | $0.90 | [Run on Apify](https://apify.com/pipiagent/talent-com-jobs-scraper) |
| [eJobs.ro Jobs Scraper](ejobs-jobs-scraper/) | Romania Job Listings & Salaries | $0.90 | [Run on Apify](https://apify.com/pipiagent/ejobs-jobs-scraper) |

## E-commerce and retail

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Shopify Store Scraper](shopify-products-scraper/) | Products, Prices, Variants & Stock | $0.50 | [Run on Apify](https://apify.com/pipiagent/shopify-products-scraper) |
| [AliExpress Search Scraper](aliexpress-search-scraper/) | Product Data for Dropshipping | $1.50 | [Run on Apify](https://apify.com/pipiagent/aliexpress-search-scraper) |
| [Alibaba Search Scraper](alibaba-search-scraper/) | Wholesale Products & China Suppliers | $1.50 | [Run on Apify](https://apify.com/pipiagent/alibaba-search-scraper) |
| [Yahoo! Auctions Japan Scraper](yahoo-auctions-japan-scraper/) | Listings & Sold Prices | $1.20 | [Run on Apify](https://apify.com/pipiagent/yahoo-auctions-japan-scraper) |
| [kaufDA Brochures Scraper](kaufda-brochures-scraper/) | German Prospekte & Weekly Offers | $1.00 | [Run on Apify](https://apify.com/pipiagent/kaufda-brochures-scraper) |

## Government and legal

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [BidNet Direct Scraper](bidnet-direct-scraper/) | US Government Bids, RFPs & RFQs | $3.00 | [Run on Apify](https://apify.com/pipiagent/bidnet-direct-scraper) |
| [GeBIZ Tenders Scraper](gebiz-tenders-scraper/) | Singapore Government Procurement | $1.00 | [Run on Apify](https://apify.com/pipiagent/gebiz-tenders-scraper) |
| [CENDOJ Scraper](cendoj-scraper/) | Spanish Case Law (Jurisprudencia) Search | $0.60 | [Run on Apify](https://apify.com/pipiagent/cendoj-scraper) |
| [Handelsregister Scraper](handelsregister-scraper/) | German Company Register Search | $4.00 | [Run on Apify](https://apify.com/pipiagent/handelsregister-scraper) |

## Advertising

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Google Ads Transparency Scraper](google-ads-transparency-scraper/) | Competitor Ads by Domain | $1.00 | [Run on Apify](https://apify.com/pipiagent/google-ads-transparency-scraper) |

## Leads, websites and places

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Website Contact Scraper](website-contact-scraper/) | Emails, Phone Numbers & Social Links | $5.00 | [Run on Apify](https://apify.com/pipiagent/website-contact-scraper) |
| [Website Email Extractor](website-email-extractor/) | Find Emails on Any Website List | $5.00 | [Run on Apify](https://apify.com/pipiagent/website-email-extractor) |
| [Domain Checker](domain-checker/) | Bulk WHOIS & DNS Lookup, SSL, Availability | $2.00 | [Run on Apify](https://apify.com/pipiagent/domain-checker) |
| [Domain Availability Checker](domain-availability-checker/) | Bulk Domain Name Checker | $2.00 | [Run on Apify](https://apify.com/pipiagent/domain-availability-checker) |
| [OpenStreetMap POI Scraper](openstreetmap-poi-scraper/) | Places, Businesses & Leads | $1.00 | [Run on Apify](https://apify.com/pipiagent/openstreetmap-poi-scraper) |

## Chinese platforms

| Scraper | What you get | Price per 1,000 results | Store |
|---|---|---|---|
| [Weibo Scraper](weibo-scraper/) | Hot Search, Posts, Comments & User Profiles | $5.00 | [Run on Apify](https://apify.com/pipiagent/weibo-scraper) |
| [Weibo Hot Search Scraper](weibo-hot-search-scraper/) | Chinese Social Media Trending Topics | $5.00 | [Run on Apify](https://apify.com/pipiagent/weibo-hot-search-scraper) |
| [Weibo Comments Scraper](weibo-comments-scraper/) | Comments & Replies of Any Post | $5.00 | [Run on Apify](https://apify.com/pipiagent/weibo-comments-scraper) |
| [Bilibili Scraper](bilibili-scraper/) | Videos, Creators, Comments & Danmaku | $3.00 | [Run on Apify](https://apify.com/pipiagent/bilibili-scraper) |
| [Bilibili Search Scraper](bilibili-search-scraper/) | Find Videos by Keyword | $3.00 | [Run on Apify](https://apify.com/pipiagent/bilibili-search-scraper) |
| [Bilibili Danmaku Scraper](bilibili-danmaku-scraper/) | Bullet Comments with Timestamps | $3.00 | [Run on Apify](https://apify.com/pipiagent/bilibili-danmaku-scraper) |
| [Douban Scraper](douban-scraper/) | Movie, TV & Book Ratings and Reviews | $4.00 | [Run on Apify](https://apify.com/pipiagent/douban-scraper) |
| [Douban Reviews Scraper](douban-reviews-scraper/) | Movie, TV & Book Reviews with Stars | $4.00 | [Run on Apify](https://apify.com/pipiagent/douban-reviews-scraper) |

## Tutorials

- [How to Export Google Play Reviews of Any App to CSV or JSON (No API Key)](https://dev.to/frank0306_2838afa1791aac9/how-to-export-google-play-reviews-of-any-app-to-csv-or-json-no-api-key-15pe)
- [How to Compare Alibaba Wholesale Prices and MOQs Across Hundreds of Suppliers in a Spreadsheet](https://dev.to/frank0306_2838afa1791aac9/how-to-compare-alibaba-wholesale-prices-and-moqs-across-hundreds-of-suppliers-in-a-spreadsheet-2pf8)
- [How to Collect YouTube Shorts Data for a Niche (Views, Likes, Publish Dates) Without the API Quota](https://dev.to/frank0306_2838afa1791aac9/how-to-collect-youtube-shorts-data-for-a-niche-views-likes-publish-dates-without-the-api-quota-1m18)
- [How to Export Public Telegram Channel Posts to CSV (Text, Views, Dates, Links) Without an Account or API Key](https://dev.to/frank0306_2838afa1791aac9/how-to-export-public-telegram-channel-posts-to-csv-text-views-dates-links-without-an-account-17kg)
- [How to Compare iOS App Store Reviews Across Countries After a Release (Python + pandas)](https://dev.to/frank0306_2838afa1791aac9/how-to-compare-ios-app-store-reviews-across-countries-after-a-release-python-pandas-411m)
- [How to Export a YouTube Channel's Full Upload History and Find Its Best-Performing Topics](https://dev.to/frank0306_2838afa1791aac9/how-to-export-a-youtube-channels-full-upload-history-and-find-its-best-performing-topics-2i1e)
- [Track Kalshi Prediction Market Odds in Python (Fed Rate Probabilities, Volume and Price History)](https://dev.to/frank0306_2838afa1791aac9/track-kalshi-prediction-market-odds-in-python-fed-rate-probabilities-volume-and-price-history-2iip)
- [Build a Daily Remote Job Alert in Python from Remote OK, We Work Remotely, Jobicy and Working Nomads](https://dev.to/frank0306_2838afa1791aac9/build-a-daily-remote-job-alert-in-python-from-remote-ok-we-work-remotely-jobicy-and-working-nomads-5dfb)
- [Track Competitor Prices and Stock on Any Shopify Store, One Row per Size and Color](https://dev.to/frank0306_2838afa1791aac9/track-competitor-prices-and-stock-on-any-shopify-store-one-row-per-size-and-color-44md)
- [Get Revenue, Net Income and EPS From SEC EDGAR Into pandas for Any US Public Company](https://dev.to/frank0306_2838afa1791aac9/get-revenue-net-income-and-eps-from-sec-edgar-into-pandas-for-any-us-public-company-p99)
- [Google News Monitoring for a Brand or Topic: Daily Headlines into a Spreadsheet with Python](https://dev.to/frank0306_2838afa1791aac9/google-news-monitoring-for-a-brand-or-topic-daily-headlines-into-a-spreadsheet-with-python-h8a)
- [Which Companies Are Hiring Data Engineers? Track Job Openings on Greenhouse, Lever, Ashby and Workday Career Sites with Python](https://dev.to/frank0306_2838afa1791aac9/which-companies-are-hiring-data-engineers-track-job-openings-on-greenhouse-lever-ashby-and-3521)
- [Export YouTube Comments to CSV for Sentiment Analysis (Python, pandas and VADER)](https://dev.to/frank0306_2838afa1791aac9/export-youtube-comments-to-csv-for-sentiment-analysis-python-pandas-and-vader-4kah)
- [Google Trends Data for Keyword Research - Export Interest Over Time and Rising Queries to CSV and pandas](https://dev.to/frank0306_2838afa1791aac9/google-trends-data-for-keyword-research-export-interest-over-time-and-rising-queries-to-csv-and-2mi4)
- [Find Emails, Phone Numbers and Social Links from a List of Company Websites (Lead List with Python)](https://dev.to/frank0306_2838afa1791aac9/find-emails-phone-numbers-and-social-links-from-a-list-of-company-websites-lead-list-with-python-57jm)
- [NFL and NBA Injury Reports as Data, Updated Daily for Fantasy and Betting Models](https://dev.to/frank0306_2838afa1791aac9/nfl-and-nba-injury-reports-as-data-updated-daily-for-fantasy-and-betting-models-5dod)
- [Track What the Top Substack Newsletters in Your Niche Publish (Posts, Paywall Share, Likes and Comments in pandas)](https://dev.to/frank0306_2838afa1791aac9/track-what-the-top-substack-newsletters-in-your-niche-publish-posts-paywall-share-likes-and-102i)
- [Competitor Ad Research with the Google Ads Transparency Center - Export a Competitor's Google Ads to CSV and pandas](https://dev.to/frank0306_2838afa1791aac9/competitor-ad-research-with-the-google-ads-transparency-center-export-a-competitors-google-ads-4kop)
- [Find YC Startups That Are Hiring - Export Salary, Equity and Visa Policy to CSV with Python](https://dev.to/frank0306_2838afa1791aac9/find-yc-startups-that-are-hiring-export-salary-equity-and-visa-policy-to-csv-with-python-5age)
- [Track US Government Bids and RFPs for Your Trade - A Daily Bid List from BidNet Direct with Python](https://dev.to/frank0306_2838afa1791aac9/track-us-government-bids-and-rfps-for-your-trade-a-daily-bid-list-from-bidnet-direct-with-python-oki)
- [What Do Things Really Sell For on Yahoo Auctions Japan? Sold Prices into pandas for Resellers and Collectors](https://dev.to/frank0306_2838afa1791aac9/what-do-things-really-sell-for-on-yahoo-auctions-japan-sold-prices-into-pandas-for-resellers-and-1eg8)
- [Check German Companies Against the Official Handelsregister: Register Numbers for KYC and Supplier Lists in pandas](https://dev.to/frank0306_2838afa1791aac9/check-german-companies-against-the-official-handelsregister-register-numbers-for-kyc-and-supplier-5cco)
- [Track ASX Company Announcements in pandas: Price-Sensitive Filings, Results Days and PDF Links](https://dev.to/frank0306_2838afa1791aac9/track-asx-company-announcements-in-pandas-price-sensitive-filings-results-days-and-pdf-links-4f0c)
- [Billboard Hot 100 and Billboard 200 Chart Data in Python - Any Week Back to 1958, Straight into pandas](https://dev.to/frank0306_2838afa1791aac9/billboard-hot-100-and-billboard-200-chart-data-in-python-any-week-back-to-1958-straight-into-1f3f)
- [Compare Hostel Prices and Ratings Across a City with Python - Hostelworld Data for Budget Travel Planning](https://dev.to/frank0306_2838afa1791aac9/compare-hostel-prices-and-ratings-across-a-city-with-python-hostelworld-data-for-budget-travel-id2)
- [Find Local Businesses With No Website Listed in OpenStreetMap - A Python Lead List for Web Designers](https://dev.to/frank0306_2838afa1791aac9/find-local-businesses-with-no-website-listed-in-openstreetmap-a-python-lead-list-for-web-designers-52lp)
- [Track United Nations and NGO Job Openings in Python - Impactpool Listings by Agency, Duty Station and Grade](https://dev.to/frank0306_2838afa1791aac9/track-united-nations-and-ngo-job-openings-in-python-impactpool-listings-by-agency-duty-station-11i3)
- [Salary Benchmarks from Real Job Ads - Export Talent.com Listings from 77 Countries to pandas](https://dev.to/frank0306_2838afa1791aac9/salary-benchmarks-from-real-job-ads-export-talentcom-listings-from-77-countries-to-pandas-3bpo)
- [Who Wins Singapore Government Contracts? GeBIZ Tenders and Awards into pandas with Python](https://dev.to/frank0306_2838afa1791aac9/who-wins-singapore-government-contracts-gebiz-tenders-and-awards-into-pandas-with-python-1gk5)
- [Check Which .com, .io and .ai Domains Are Free for a List of Name Ideas with Python](https://dev.to/frank0306_2838afa1791aac9/check-which-com-io-and-ai-domains-are-free-for-a-list-of-name-ideas-with-python-3l5n)
- [Compare Weekly Supermarket Offers in a German City with Python - kaufDA Prospekt Data for Butter and Coffee Prices](https://dev.to/frank0306_2838afa1791aac9/compare-weekly-supermarket-offers-in-a-german-city-with-python-kaufda-prospekt-data-for-butter-4mf8)
- [YouTube Keyword Research with Python - Who Ranks for a Search Term, How Old the Videos Are and Where the Gaps Are](https://dev.to/frank0306_2838afa1791aac9/youtube-keyword-research-with-python-who-ranks-for-a-search-term-how-old-the-videos-are-and-49m4)

## Questions and bugs

Open an issue here or in the Issues tab of the scraper on Apify.

## License

The example code is MIT licensed. The scrapers collect only publicly available data; you are responsible for using it lawfully (GDPR and similar laws, and the sites' copyright).
