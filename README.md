**[Product Hunt Scraper](https://apify.com/dz_omar/product-hunt-pro?fpr=smcx63)** turns **Product Hunt launches into clean, structured data**: **daily, weekly, monthly and yearly leaderboards**, upvotes and ranks, the **real company website**, **makers and hunters with their LinkedIn and X profiles**, full review text with star ratings, launch comments, media, topics and pricing.

Perfect for **founders**, **sales teams**, **VC analysts** and **newsletter writers** who need Product Hunt data without copying it by hand.

## What does Product Hunt Scraper do?

- **The real website, every time** — the product's own URL comes straight from Product Hunt, never guessed from a search engine.
- **Reviews done properly** — full review text, star rating, review date and the reviewer's profile.
- **Founder contact data built in** — every maker and hunter with headline, follower count, LinkedIn and X; optional email discovery reads the product's own site.
- **Fast** — no browser and no page rendering, so runs finish quickly.
- **Built not to break** — one stable data source and automatic retries; an input mistake never fails the run, it finishes and tells you what was missing.
- **Makers, not just products** — paste a `/@username` link to get everything a maker launched, plus their followers and the people they follow.
- **All four search tabs** — launches, products, people or discussions, like Product Hunt's own search page.

### What data can you extract from Product Hunt?

| Category | Fields |
|---|---|
| Identity | `id`, `name`, `tagline`, `description`, `slug`, `productHuntUrl`, `websiteUrl`, `pricingType`, `thumbnailUrl`, `logoUrl`, `productId`, `productSlug` |
| Ranking & engagement | `leaderboardRank`, `leaderboardPeriod`, `dailyRank`, `upvotes`, `commentsCount`, `reviewsCount`, `reviewsRating`, `followersCount`, `subscribersCount`, `launchesCount`, `totalVotesCount` |
| Dates | `launchDate`, `featuredAt`, `createdAt`, `updatedAt`, `scrapedAt` |
| Classification & media | `topics[]`, `platforms[]`, `imageUrls[]`, `videoUrls[]` |
| Links | `links[]` plus flat `githubUrl`, `twitterUrl`, `linkedinUrl`, `facebookUrl`, `instagramUrl`, `appStoreUrl`, `playStoreUrl` |
| People | `hunter` and `makers[]` — `name`, `username`, `headline`, `about`, `profileUrl`, `avatarUrl`, `followersCount`, `twitterUrl`, `linkedinUrl`, `websiteUrl`, `links[]` |
| Depth | `reviews[]`, `comments[]`, `launchHistory[]` |
| Enrichment | `emails[]` (when "Find company emails" is on) |

### Why scrape Product Hunt?

- **Lead generation** — outreach lists of newly launched startups with founder profiles and contact details.
- **Market and competitor research** — what launches in your category, how it ranks and how people rate it.
- **Launch monitoring** — schedule a daily run and get every new product the moment it goes live.
- **Review and sentiment analysis** — real user reviews with ratings and text.
- **Content and newsletters** — the top products of any day, week, month or year.
- **AI agents and RAG pipelines** — "Just the essentials" output gives compact, token-friendly records.

### Why use Product Hunt Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **proxy handling** without managing infrastructure. 400 products take about 25 seconds without reviews.

## How to scrape Product Hunt

1. Open [Product Hunt Scraper](https://apify.com/dz_omar/product-hunt-pro?fpr=smcx63) in Apify Console.
2. Pick **What do you want to scrape?** — today's launches, a leaderboard, a topic, a keyword search or specific links.
3. Fill in the matching settings section (anything for the other choices is ignored, and the log says so).
4. Set **How many products?** (start small: `50`) and choose what to include — reviews, comments, emails.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Product Hunt?

The Actor uses **pay-per-event** pricing: a small fee when a run starts, a fixed price for every row saved to your dataset, and an add-on for every company email it finds. Your Apify plan sets the price:

| Event | Free plan | Bronze | Silver | Gold and above |
|---|---|---|---|---|
| Actor start (once per run) | $0.002 | $0.0015 | $0.001 | $0.001 |
| Row saved (a product, search result, maker profile or follower) | $0.001 | $0.0008 | $0.0007 | $0.0006 |
| Company email found | $0.003 | $0.0025 | $0.002 | $0.002 |

That is $1.00 per 1,000 products on the Free plan, $0.80 on Bronze, $0.70 on Silver and $0.60 on Gold. Reviews, comments, makers, hunter and media come with each product at no extra cost. Emails are charged only when **Find company emails** is on and an email is actually found. Set a maximum cost per run and the Actor stops there: only what it charged for is delivered. Start with a small **How many products?** value to see the cost of a run in the Console before scaling up.

## Input and output examples

### Input

```json
{
  "mode": "leaderboard",
  "leaderboardPeriod": "monthly",
  "date": "2026-08",
  "maxItems": 200,
  "includeReviews": true,
  "includeComments": false
}
```

| Your choice | The section you fill in |
|---|---|
| 🔥 Today's launches | nothing — it just runs |
| 🏆 Leaderboard for a date | 🏆 Leaderboard settings |
| 🏷️ A topic | 🏷️ Topic settings |
| 🔍 Search by keyword | 🔎 Search settings |
| 🔗 Specific links | 🔗 Link settings |

**📦 What to include** applies to every mode.

| Field | What it does | Default |
|---|---|---|
| **What do you want to scrape?** | `Today's launches`, `Leaderboard for a date`, `A topic`, `Search by keyword`, or `Specific Product Hunt links` | Today's launches |
| **Leaderboard period** | Daily, weekly, monthly or yearly. Leaderboard mode only. | Daily |
| **Date** | `YYYY-MM-DD`. Follows the period: exact day / that Mon–Sun week / that month / that year. | Most recent |
| **Topic** | A dropdown of all 433 Product Hunt topics. Topic mode only. | Productivity |
| **Topic time range** | All-time, today, this week or this year. Topic mode only. | All-time |
| **Search keyword** | Any words, e.g. `AI writing`. Search mode only. | — |
| **Search in** | Launches, Products, People or Discussions. | Launches |
| **Product Hunt links** | Launch, product, topic, maker profile, search, or a daily/weekly/monthly/yearly leaderboard. Links from other sites are rejected before the run starts. | — |
| **For maker profile links, get** | Their own launches, or the products they upvoted. | Their launches |
| **Include followers / following** | A maker's network as one extra row per profile, with headline and social links. | Off |
| **How many followers / following** | Fetched 50 at a time. | 100 each |
| **How many products?** | Maximum products to save. In Links mode this is **per link**. | 50 |
| **Include reviews and ratings** | Reviews with star rating, full text and reviewer profile | On |
| **How many reviews per product?** | Fetched 20 at a time | 10 |
| **Include launch comments** | The launch discussion, with full text and authors | Off |
| **How many comments per product?** | Fetched 20 at a time | 10 |
| **Find company emails** | Reads each product's website for public contact emails | Off |
| **How much detail per product?** | `Everything` or `Just the essentials` | Everything |

### Output

One record per product. Fields are `null` when Product Hunt does not publish them.

```json
{
  "recordType": "product",
  "name": "Switch",
  "tagline": "Bring any AI agent into Slack, Teams & Discord",
  "websiteUrl": "https://www.flintai.dev/products/switch",
  "productHuntUrl": "https://www.producthunt.com/posts/switch-14",
  "pricingType": "free",
  "leaderboardRank": 1,
  "dailyRank": 1,
  "upvotes": 521,
  "commentsCount": 90,
  "reviewsCount": 3,
  "reviewsRating": 5,
  "followersCount": 1189,
  "launchDate": "2026-09-08",
  "topics": ["Open Source", "Developer Tools", "Artificial Intelligence"],
  "githubUrl": "https://github.com/sandbox-quantum/switch",
  "twitterUrl": "https://x.com/flint_ai_",
  "hunter": {
    "name": "fmerian",
    "username": "fmerian",
    "headline": "hunting devtools - kilo.ai, mastra.ai",
    "profileUrl": "https://www.producthunt.com/@fmerian"
  },
  "makers": [
    {
      "name": "Safi Amin",
      "username": "safi_amin",
      "headline": "PM at SandboxAQ, building Flint AI",
      "linkedinUrl": "https://www.linkedin.com/in/safiamin",
      "followersCount": 12
    }
  ],
  "reviews": [
    {
      "rating": 5,
      "text": "We run a pretty fast moving team and one thing that kept slowing us down…",
      "createdAt": "2026-09-09T04:11:00-07:00",
      "reviewer": { "username": "artstavenka1", "headline": "Founder" }
    }
  ],
  "comments": [
    { "text": "Hey Product Hunt! Safi here from the team…", "votesCount": 12, "author": { "username": "safi_amin" } }
  ],
  "emails": ["hello@flintai.dev"],
  "scrapedAt": "2026-09-13T11:20:00.000Z"
}
```

### Maker profile record

Produced by a `/@username` link when followers or following are switched on:

```json
{
  "recordType": "maker_profile",
  "name": "Eric Simons",
  "username": "ericsimons40",
  "headline": "CEO @StackBlitz",
  "profileUrl": "https://www.producthunt.com/@ericsimons40",
  "followersTotalOnProductHunt": 1906,
  "followingTotalOnProductHunt": 2,
  "launchesMade": 8,
  "productsUpvoted": 29,
  "karma": { "kind": "BRONZE", "score": 487 },
  "joinedAt": "2014-01-31T00:00:00-08:00",
  "followers": [
    { "name": "Julien", "username": "julien", "headline": "Serial Entrepreneur", "followersCount": 1592 }
  ],
  "following": [
    { "name": "Matt Green", "username": "mattgreen" }
  ]
}
```

### Record types

Every row carries `recordType`, so mixed results stay easy to filter:

| `recordType` | What it is | Produced by |
|---|---|---|
| `product` | A launch, with all the fields above | every mode |
| `product_hub` | A product page with its overall rating and subscriber count | Search → Products |
| `person` | A maker profile matching your keyword | Search → People |
| `discussion` | A forum thread with its category, upvotes and author | Search → Discussions |
| `maker_profile` | One `/@username` profile: totals, karma, streak, join date | a `/@username` link |
| `follower` / `following` | **One row per person** in that maker's network, with `ofUsername` pointing back at the maker | followers/following enabled |

Followers and following are separate rows rather than arrays: they stream into the dataset a page at a time while the run is going, and each person stays filterable and exports cleanly to CSV.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[California Business & UCC Lien Search](https://apify.com/dz_omar/california-bizfile-scraper?fpr=smcx63)** | California business entities & UCC liens: status, registered agent and filings |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |
| **[LinkedIn Jobs Scraper](https://apify.com/dz_omar/linkedin-jobs-scraper?fpr=smcx63)** | LinkedIn job postings with salary ranges, applicant counts & the recruiter who posted |
| **[AI Scraper](https://apify.com/dz_omar/ai-lead-extractor?fpr=smcx63)** | Emails, phones, job titles & social links from any website, plus custom AI data fields |
| **[Delaware Business Search](https://apify.com/dz_omar/delaware-corporations-scraper?fpr=smcx63)** | Registered Agents & Bulk Lookup |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Do I need a Product Hunt account or API key?

No. Just set the input and run.

### How fresh is the data?

It is read live from Product Hunt at the moment the run starts.

### Why is `websiteUrl` sometimes empty?

A few Product Hunt entries list no external website. The field is `null` rather than a guess.

### Why did I get fewer products than I asked for?

That period, topic or search simply has fewer published products. The run still finishes successfully.

### What happens if I leave a required field empty?

The run finishes successfully with zero results and explains what was missing, in the log and in the run's status message.

### Which links can I paste into Links mode?

Launches (`/posts/...`), products (`/products/...`), topics (`/topics/...`), maker profiles (`/@username`), searches (`/search?q=...`, `/search/users?q=...`) and any leaderboard (`/leaderboard/daily/2026/9/13`, `/weekly/2022/49`, `/monthly/2025/1`, `/yearly/2025`). Weekly links use Product Hunt's ISO week numbers: `/weekly/2022/49` is the week of 5 December 2022, and `/weekly/2022/1` is 3–9 January 2022.

### If I paste several links, do they share the limit?

No. **How many products?** applies to each link separately, so the first link cannot use up the others' allowance. Follower and following limits are separate from it too.

### How do I make runs faster?

Reviews and comments are fetched 20 at a time, so raising their limits is what slows a run down — leave them at 10 unless you need depth. Use **Just the essentials** when feeding results to an LLM or a spreadsheet.

### How do I build an outreach list?

Turn on **Find company emails** and use the **Leads** view in the dataset tab.

### What time zone do leaderboard dates use?

Product Hunt's own day, which runs on US Pacific time.

### Can I choose a proxy?

There is nothing to configure — the Actor handles it.

### Can I scrape a category page?

No. Categories are not exposed by the data source this Actor uses, so a `/categories/...` link is skipped with an explanation. Use a topic instead — topics cover the same ground.

### Can I get funding amounts or employee counts?

Not currently. They are not part of the data this Actor reads.

### Can I scrape private or logged-in content?

No. The Actor only reads content that is publicly visible on Product Hunt.

### Is it legal to scrape Product Hunt?

The Actor collects only publicly available information and does not bypass access controls. You are responsible for using the data in line with Product Hunt's terms and applicable laws, including GDPR and CCPA where personal data such as names, profiles or emails is involved — including a lawful basis for any outreach. This is not legal advice.

### Can I use Product Hunt Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

Found a bug or need a field that is not here? Open an issue on the **Issues** tab of this Actor.

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — content publicly visible on Product Hunt; no private or login-gated data, no bypassing of access controls.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Product Hunt is implied.

---

*Product Hunt Scraper — by FlowExtract API. Turn any website into structured data.*
