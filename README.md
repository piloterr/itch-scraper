<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=itch-scraper"><img src="images/banner.png" alt="itch.io Scraper API by Piloterr – scrape itch.io data as JSON" width="100%"></a>
</p>

# itch.io Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=itch-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr itch.io Scraper API** lets you extract public data from itch.io as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **itch.io Game API** — Read one itch.io game page from its address: price, currency, description, creator, cover image, user rating and categories.
- **itch.io Search API** — Search itch.io, the indie game marketplace, by words: names, links, authors, prices, ratings and cover images of matching projects.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [itch.io Game API](#itchio-game-api) | `/v2/itch/game` | 100 | Read one itch.io game page from its address |
| [itch.io Search API](#itchio-search-api) | `/v2/itch/search` | 100 | Search itch.io, the indie game marketplace, by words |

## Table of contents

- [How it works](#how-it-works)
- [itch.io Game API](#itchio-game-api)
- [itch.io Search API](#itchio-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=itch-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## itch.io Game API

Read one itch.io game page from its address: price, currency, description, creator, cover image, user rating and categories.

`GET | POST https://api.piloterr.com/v2/itch/game` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full address of an itch.io project page, on the creator's itch.io subdomain. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/itch/game",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://maddymakesgamesinc.itch.io/celeste",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ItchIoGame = {
  id?: string;
  url?: string;
  name?: string;
  image?: string;
  price?: number;
  author?: string;
  genres?: string[];
  rating?: number;
  currency?: string;
  description?: string;
  price_display?: string;
  ratings_count?: number;
};

const params = new URLSearchParams({
  "query": "https://maddymakesgamesinc.itch.io/celeste",
});

const response = await fetch(`https://api.piloterr.com/v2/itch/game?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ItchIoGame;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/itch/game
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://maddymakesgamesinc.itch.io/celeste"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "216996",
  "url": "https://maddymakesgamesinc.itch.io/celeste",
  "name": "Celeste",
  "image": "https://img.itch.zone/aW1hZ2UvMjE2OTk2LzEwMjQyNTUucG5n/original/vMjV6T.png",
  "price": 19.99,
  "author": "example",
  "genres": [
    "Platformer"
  ],
  "rating": 4.9,
  "currency": "USD",
  "description": "Brave hundreds of hand-crafted challenges as you help Madeline survive her journey to the top of Celeste Mountain!",
  "price_display": "$19.99",
  "ratings_count": 2719
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | itch.io project id. |
| `url` | string | Address of the project page. |
| `name` | string | Project name. |
| `image` | string | Cover image URL. |
| `price` | number | Price in the given currency, or null when the page shows none. |
| `author` | string | Creator or studio selling the project, or null. |
| `genres` | string[] | Genres and tags the page shows as categories. |
| `rating` | number | Average user rating out of 5, or null. |
| `currency` | string | Currency code of the price, or null. |
| `description` | string | Short description of the project. |
| `price_display` | string | Price as text, for example $19.99, or null. |
| `ratings_count` | integer | Number of user ratings, or null. |

## itch.io Search API

Search itch.io, the indie game marketplace, by words: names, links, authors, prices, ratings and cover images of matching projects.

`GET | POST https://api.piloterr.com/v2/itch/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Words to search for, or an itch.io search URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/itch/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "celeste",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ItchIoSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: unknown;
    author?: string;
    rating?: number;
    summary?: string;
    price_display?: unknown;
    ratings_count?: number;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "celeste",
});

const response = await fetch(`https://api.piloterr.com/v2/itch/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ItchIoSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/itch/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "celeste"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "2492047",
      "url": "https://maddymakesgamesinc.itch.io/celeste64",
      "name": "Celeste 64: Fragments of the Mountain",
      "image": "https://img.itch.zone/aW1nLzE0ODYxNjEyLnBuZw==/315x250%23c/jiKCvS.png",
      "price": null,
      "author": "example",
      "rating": 4.73,
      "summary": "Gear up for the Celeste 6th Anniversary Challenge!",
      "price_display": null,
      "ratings_count": 738
    },
    {
      "id": "216996",
      "url": "https://maddymakesgamesinc.itch.io/celeste",
      "name": "Celeste",
      "image": "https://img.itch.zone/aW1hZ2UvMjE2OTk2LzEwMjQyNTUucG5n/315x250%23c/BFXDdz.png",
      "price": 19.99,
      "author": "example",
      "rating": 4.89,
      "summary": "Brave hundreds of hand-crafted challenges as you help Madeline survive her journey to the top of Celeste Mountain!",
      "price_display": "$19.99",
      "ratings_count": 2719
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 54,
    "total_pages": null,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Projects found: id, name, url, price, price_display, image, author, summary, rating out of 5 and ratings_count. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | null |  |
| `results[].author` | string |  |
| `results[].rating` | number |  |
| `results[].summary` | string |  |
| `results[].price_display` | null |  |
| `results[].ratings_count` | integer |  |
| `pagination` | object | page and per_page of this answer; total_results, total_pages and next are null when unknown. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | null |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Game | Search |
|---|---|---|
| cURL (Bash) | [`game`](examples/curl/game.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`game`](examples/php/game.php) | [`search`](examples/php/search.php) |
| C# | [`game`](examples/csharp/Game.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`game`](examples/go/game.go) | [`search`](examples/go/search.go) |
| Java | [`game`](examples/java/GameExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`game`](examples/ruby/game.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`game`](examples/nodejs/game.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — itch.io plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=itch-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape itch.io?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/itch/game` **100**, `/v2/itch/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=itch-scraper) for plans.

### What data does the itch.io API return?

Each endpoint returns structured JSON: **itch.io Game** — `id`, `url`, `name`, `image`, `price`, `author`; **itch.io Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=itch-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=itch-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=itch-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=itch-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>itch.io is a trademark of its respective owner. This repository is not affiliated with or endorsed by itch.io. Examples are released under the MIT license.</sub>
