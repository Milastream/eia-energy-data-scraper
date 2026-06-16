[Eia Energy Data Scraper](https://apify.com/parseforge/eia-energy-data-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/RHzPvdHJ2joNXJHSWjeziGDTOTaycOsfmbNq9q8ZVRM/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL21haW4vYmFubmVyLmpwZw.webp)

# ⚡ EIA Energy Data Scraper

🚀 Scrape US energy prices from the Energy Information Administration. Get weekly crude oil spot prices, gasoline prices by state, and diesel prices by region. Includes current, historical, and year-over-year price comparisons.

🕒 Last updated: 2026-04-23

Whether you're tracking fuel costs for a logistics fleet, monitoring crude oil trends for investment decisions, or analyzing regional energy prices for market research, this tool makes it easy to collect structured energy data from the U.S. Energy Information Administration.

The EIA Energy Data Scraper collects gas prices by state, diesel prices by region, and weekly crude oil prices. Get current prices, historical trends, and week-over-week changes in structured format ready for analysis.

|  |  |
| --- | --- |
| **Target Audience** | Logistics companies, investment firms, gas station operators, manufacturers, policy analysts |
| **Primary Use Cases** | Fuel price monitoring, commodity tracking, cost forecasting, market analysis |

---

## 📋 What Does It Do

This tool collects energy price data from the EIA, supporting three datasets. It delivers:

- ⛽ **Gas prices by state** - current regular gasoline prices for every U.S. state with weekly price comparisons
- 🚛 **Diesel prices by region** - diesel fuel prices across U.S. regions with historical price changes
- 🛢️ **Crude oil weekly prices** - WTI crude oil spot prices with full weekly historical data
- 📈 **Price change tracking** - changes from last week, one year ago, and two years ago
- 📊 **All regions covered** - data spans all U.S. states, PADD regions, and national averages

---

## 🎬 How to Use the EIA Energy Data Scraper - Full Demo

🚧 Demo video coming soon

---

## ⚙️ Input

To start collecting energy price data, simply fill in the input form:

| Field | Type | Description |
| --- | --- | --- |
| **Dataset** | Select | Choose: Gas Prices by State, Diesel Prices by Region, or Crude Oil Weekly Prices. |
| **Max Items** | Integer | Free users: Limited to 10 items (preview). Paid users: Optional, max 1,000,000. |

**Example 1: Get gas prices by state**

```
{
    "dataset": "gas-prices-by-state",
    "maxItems": 50
}
```

**Example 2: Get crude oil weekly prices**

```
{
    "dataset": "crude-oil-weekly",
    "maxItems": 200
}
```

> ⚠️ Free users are limited to 10 items per run. [Sign up for a paid plan](https://console.apify.com/sign-up?fpr=vmoqkp) to collect up to 1,000,000 items.

---

## 📊 Output

After the Actor finishes its run, you'll get a dataset with the output. You can download results as Excel, HTML, XML, JSON, or CSV.

### 🧾 Output Schema

| Field | Type | Description |
| --- | --- | --- |
| location | String | State or region name |
| currentPrice | String | Current price per gallon |
| priceNumeric | Number | Price as a number for calculations |
| previousWeekPrice | Number | Price from the previous week |
| twoWeeksAgoPrice | Number | Price from two weeks ago |
| changeFromYearAgo | Number | Price change compared to one year ago |
| changeFromTwoYearsAgo | Number | Price change compared to two years ago |
| changeFromLastWeek | Number | Week-over-week price change |
| date | String | Date of the price data |
| fuelType | String | Type of fuel (Regular Gasoline or Diesel) |
| scrapedAt | String | Timestamp of data collection |

### 📦 Sample Output

**Sample 1 (Gas Price):**

```
{
    "location": "California",
    "currentPrice": "4.589",
    "priceNumeric": 4.589,
    "previousWeekPrice": 4.601,
    "twoWeeksAgoPrice": 4.618,
    "changeFromTwoYearsAgo": -0.339,
    "changeFromYearAgo": -0.291,
    "changeFromLastWeek": -0.012,
    "date": "04/07/2026",
    "fuelType": "Regular Gasoline",
    "scrapedAt": "2026-04-09T12:00:00.000Z"
}
```

**Sample 2 (Diesel Price):**

```
{
    "location": "East Coast (PADD 1)",
    "currentPrice": "3.812",
    "priceNumeric": 3.812,
    "previousWeekPrice": 3.825,
    "changeFromYearAgo": -0.198,
    "changeFromLastWeek": -0.013,
    "date": "04/07/2026",
    "fuelType": "Diesel",
    "scrapedAt": "2026-04-09T12:00:00.000Z"
}
```

**Sample 3 (Crude Oil):**

```
{
    "date": "2026-04-04",
    "price": 67.45,
    "commodity": "WTI Crude Oil",
    "unit": "$/barrel",
    "scrapedAt": "2026-04-09T12:00:00.000Z"
}
```

---

## ✨ Why Choose the EIA Energy Data Scraper?

| Benefit | Description |
| --- | --- |
| ⚡ **Batch collection** | Get all state or regional prices in one run |
| 📊 **Three datasets** | Gas, diesel, and crude oil in a single tool |
| 📈 **Price change tracking** | Week, year, and 2-year comparisons included |
| 📁 **Structured output** | Export to JSON, CSV, or Excel |
| 🔄 **Automated scheduling** | Set up weekly monitoring |
| 🛢️ **Historical crude data** | Full weekly history available |
| 🎯 **No coding required** | Point-and-click interface |

---

## 📈 How Does It Compare?

| Feature | Our Tool | Manual EIA Website |
| --- | --- | --- |
| Batch collection | ✅ Up to 1M records | ❌ View one table at a time |
| Multiple datasets | ✅ Gas, diesel, crude oil | ❌ Navigate each separately |
| Price change tracking | ✅ Week, year, 2-year changes | ⚠️ Calculate manually |
| Structured output | ✅ JSON, CSV, Excel | ❌ HTML tables only |
| Automated scheduling | ✅ Weekly monitoring | ❌ Manual visits |

---

## 🚀 How to Use

1. **Sign Up** - [Create a free account w/ $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes)
2. **Find the Scraper** - Search for "EIA Energy Data Scraper" in the Apify Store
3. **Set Input** - Select the energy dataset you want to collect
4. **Run It** - Click "Start" and let it collect your data
5. **Download Data** - Get your results in the "Dataset" tab as CSV, Excel, or JSON

**Total Time:** Results in seconds
**No Technical Skills Required:** Everything is point-and-click

---

## 💼 Business Use Cases

**Logistics and Manufacturing:**

- Monitor fuel prices across states to optimize routing and forecast transportation costs
- Forecast energy input costs by tracking diesel and crude oil price movements
- Compare pricing against state and regional averages

**Investment and Policy:**

- Track crude oil price trends for commodity trading and energy sector analysis
- Analyze regional fuel price disparities and seasonal pricing patterns
- Study energy price trends for economic impact assessments

---

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20EIA%20Energy%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20EIA%20Energy%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20EIA%20Energy%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20EIA%20Energy%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

## ❓ Frequently Asked Questions

### 💳 Do I need a paid Apify plan to run this actor?

No. You can start right now on the free Apify plan, which includes **$5 in free monthly credit**. That is enough to run this actor several times and explore the output before committing to anything. Paid plans unlock higher limits, more concurrent runs, and larger datasets. [Create a free Apify account here](https://console.apify.com/sign-up?fpr=vmoqkp) to get started.

### 🚨 What happens if my run fails or returns no results?

Failed runs are not charged. If the source site changes, proxies get rate-limited, or a specific input matches nothing, re-run the actor or open our [contact form](https://tally.so/r/BzdKgA) and we will investigate. You can also check the run log in the Apify console to see why the run stopped.

### 📏 How many items can I scrape per run?

Free users are limited to **10 items per run** so you can preview the output and confirm the actor works for your use case. Paid users can raise `maxItems` up to **1,000,000** per run. [Upgrade here](https://console.apify.com/sign-up?fpr=vmoqkp) if you need full scale.

### 🕒 How fresh is the data?

Every run fetches live data at the moment of execution. There is no cache or delay: the records you get reflect what the source returned at that moment. Schedule the actor to maintain a rolling snapshot of the data you need.

### 🧑‍💻 Can I call this actor from my own code?

Yes. Apify exposes every actor as a REST endpoint and ships first-class SDKs for [Node.js](https://docs.apify.com/sdk/js) and [Python](https://docs.apify.com/sdk/python). You can start a run, read the dataset, and handle webhooks from your own app in a few lines. All you need is your Apify API token.

### 📤 How do I export the data?

Every Apify dataset can be downloaded in one click from the console as CSV, JSON, JSONL, Excel, HTML, XML, or RSS. You can also pull results programmatically via the [Apify API](https://docs.apify.com/api/v2) or stream them into BigQuery, S3, and other destinations through built-in integrations.

### 📅 Can I schedule the actor to run automatically?

Yes. Use the Apify scheduler to run the actor on any cadence, from hourly to monthly. Results are saved to your dataset and can be delivered to webhooks, email, Slack, cloud storage, or automation tools such as Zapier and Make.

---

## 🔌 Automating Your Workflows

For advanced users who want to automate this process, you can control the scraper programmatically with the Apify API.

- **Node.js**: Install the apify-client NPM package
- **Python**: Use the apify-client PyPI package
- See the [Apify API reference](https://docs.apify.com/api/v2) for full details

## 🔌 Integrate EIA Energy Data Scraper with any app

Last but not least, EIA Energy Data Scraper can be connected with almost any cloud service or web app thanks to [integrations](https://apify.com/integrations) on the Apify platform.

These include:

- [Make](https://docs.apify.com/platform/integrations/make) - Automate energy price monitoring workflows
- [Zapier](https://docs.apify.com/platform/integrations/zapier) - Get alerts when fuel prices change significantly
- [Slack](https://docs.apify.com/platform/integrations/slack) - Get notified in your team channel
- [Airbyte](https://docs.apify.com/platform/integrations/airbyte) - Build data pipelines
- [GitHub](https://docs.apify.com/platform/integrations/github) - Version control integration
- [Google Drive](https://docs.apify.com/platform/integrations/drive) - Export energy data to spreadsheets

Alternatively, you can use webhooks to carry out an action whenever an event occurs, e.g. get a notification whenever EIA Energy Data Scraper successfully finishes a run.

---

## 🔗 Recommended Actors

Looking for more data collection tools? Check out these related actors:

| Actor | Description | Link |
| --- | --- | --- |
| GSA eLibrary Scraper | Collect government contract data from GSA | [https://apify.com/parseforge/gsa-elibrary-scraper](https://apify.com/parseforge/gsa-elibrary-scraper) |
| FINRA BrokerCheck Scraper | Look up broker and advisor registration data | [https://apify.com/parseforge/finra-brokercheck-scraper](https://apify.com/parseforge/finra-brokercheck-scraper) |
| Machinery Trader Scraper | Collect heavy equipment listings and pricing | [https://apify.com/parseforge/machinerytrader-scraper](https://apify.com/parseforge/machinerytrader-scraper) |
| Iron Planet Scraper | Extract equipment auction data | [https://apify.com/parseforge/iron-planet-scraper](https://apify.com/parseforge/iron-planet-scraper) |
| Copart Public Search Scraper | Collect vehicle auction listings | [https://apify.com/parseforge/copart-public-search-scraper](https://apify.com/parseforge/copart-public-search-scraper) |

**Pro Tip:** 💡 Browse our complete collection of [data collection actors](https://apify.com/parseforge) to find the perfect tool for your business needs.

---

## 🆘 Need Help?

- Check the FAQ section above for common questions
- Visit the [Apify documentation](https://docs.apify.com) for platform guides
- Contact us at [Tally contact form](https://tally.so/r/BzdKgA)

---

> **⚠️ Disclaimer:** This Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by the U.S. Energy Information Administration (EIA), the U.S. Department of Energy, or any government agency. All trademarks mentioned are the property of their respective owners.