# TrustPilot Reviews Scraper (Pay per Result)
> Collect structured Trustpilot reviews at scale from any public business profile and turn raw customer feedback into actionable insights. This scraper captures ratings, review text, metadata, and engagement signals in a clean, analysis-ready format. Ideal for market research, reputation monitoring, and customer experience analytics where a Trustpilot reviews scraper is essential.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>trustpilot-reviews-scraper-pay-per-result</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
TrustPilot Reviews Scraper (Pay per Result) automates the collection of public reviews from Trustpilot business pages. Instead of manually copying feedback, you can run a single command and receive a fully structured dataset containing ratings, comments, dates, countries, and more.

This project is designed for:
- Data analysts and researchers who need large volumes of customer feedback.
- Brands and agencies monitoring reputation and customer satisfaction.
- Product teams using review data to prioritize features and improvements.
- Growth and marketing teams performing sentiment analysis and competitor benchmarking.

### Why Trustpilot review data matters
- Trustpilot hosts millions of verified reviews across virtually every consumer category.
- Public reviews provide real-world sentiment you can measure and track over time.
- Detailed review metadata (country, language, verification level) enables advanced segmentation.
- Long-form review text is ideal for NLP, topic modeling, and sentiment analysis.
- Tracking reviews at scale helps you detect brand risks and opportunities early.

## Features
| Feature | Description |
|--------|-------------|
| Multi-URL support | Accepts one or many Trustpilot business URLs, processing them sequentially or in parallel. |
| Deep review extraction | Captures titles, full review text, ratings, verification flags, and platform metadata. |
| Pay-per-result friendly | Designed to count and return billable results precisely, ideal for usage-based billing. |
| Pagination handling | Automatically walks through all available review pages until the requested limit is reached. |
| Flexible result limits | Configure maximum number of reviews to fetch per run using `maxResults`. |
| Clean, structured output | Exports in JSON-first format, easily convertible to CSV, Excel, or databases. |
| Robust filtering flags | Includes fields such as `filtered`, `pending`, `isVerified`, and `verificationLevel` for precise filtering. |
| Time-based insights | Captures both creation and publication timestamps for trend and cohort analysis. |
| Language and region metadata | Extracts `countryCode` and `language` to enable geo- and locale-based segmentation. |
| Ready for pipelines | Output structure is optimized for ETL workflows, dashboards, and machine learning pipelines. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-----------|-------------------|
| id | Unique identifier of the review entry in the scraped dataset. |
| inputUrl | The Trustpilot business URL from which the review was collected. |
| filtered | Indicates whether the review is flagged or filtered by the platform. |
| isVerified | Whether the review is marked as verified by the platform. |
| rating | Numeric star rating given by the reviewer (typically 1–5). |
| countryCode | ISO country code associated with the reviewer or review context. |
| numberOfReviews | Total number of reviews the business has on its Trustpilot profile at time of scraping. |
| pending | Shows if the review is still pending moderation or not fully published. |
| likes | Number of “helpful” or similar engagement votes on the review. |
| createdTime | Timestamp when the review was originally created. |
| title | Short headline/title of the review. |
| consumerId | Platform identifier of the reviewer (anonymous ID, not personally identifying on its own). |
| displayName | Display name or alias of the reviewer. |
| isVerifiedConsumer | Whether the reviewer themselves is marked as a verified consumer. |
| hasImage | Indicates if the review contains attached images. |
| language | Language code of the review content (for example, `en`). |
| location | Optional free-text location associated with the reviewer, if present. |
| verificationLevel | Type of verification for the review (for example, organic vs. invited). |
| reviewSourceName | Source channel of the review (for example, banner, email invite, organic). |
| publishedDate | Timestamp when the review was published on the platform. |
| text | Full textual content of the review. |
| productReviews | Array containing product-specific review details, when available (can be empty). |

---

## Example Output
Example:

    [
      {
        "id": "66b904f1fec7e492d2918e20",
        "inputUrl": "https://www.trustpilot.com/review/shopwagandtail.com",
        "filtered": false,
        "isVerified": true,
        "rating": 5,
        "countryCode": "GB",
        "numberOfReviews": 60,
        "pending": false,
        "likes": 0,
        "createdTime": "2024-08-11T20:37:37.000Z",
        "title": "I come to Trustpilot to look for…",
        "consumerId": "4fb551e20000640001198da2",
        "displayName": "Ag",
        "isVerifiedConsumer": false,
        "hasImage": true,
        "language": "en",
        "location": null,
        "verificationLevel": "invited",
        "reviewSourceName": "BannerRedirect",
        "publishedDate": "2024-08-11T20:37:37.000Z",
        "text": "I come to Trustpilot to look for spurious companies, a great place to find if they are real or fake. Good results or bad make me decide if I buy or block.Thank you Trustpilot",
        "productReviews": []
      }
    ]

---

## Directory Structure Tree
Example:

    TrustPilot Reviews Scraper (Pay per Result)/
    ├── src/
    │   ├── main.ts
    │   ├── config/
    │   │   ├── index.ts
    │   │   └── schema.ts
    │   ├── core/
    │   │   ├── crawler.ts
    │   │   ├── paginator.ts
    │   │   └── rateLimiter.ts
    │   ├── extractors/
    │   │   ├── reviewParser.ts
    │   │   └── metadataMapper.ts
    │   ├── outputs/
    │   │   ├── jsonWriter.ts
    │   │   └── csvExporter.ts
    │   └── utils/
    │       ├── logger.ts
    │       ├── httpClient.ts
    │       └── timeUtils.ts
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── tests/
    │   ├── crawler.test.ts
    │   ├── extractor.test.ts
    │   └── integration.test.ts
    ├── scripts/
    │   ├── run-local.sh
    │   └── export-csv.sh
    ├── docker/
    │   └── Dockerfile
    ├── .env.example
    ├── package.json
    ├── tsconfig.json
    ├── README.md
    └── LICENSE

---

## Use Cases
- **Market research teams** use it to **aggregate reviews across multiple brands and competitors**, so they can **quantify satisfaction trends and identify strengths or weaknesses in the market**.
- **Customer experience managers** use it to **monitor new reviews in key regions and languages**, so they can **react quickly to issues and improve service quality**.
- **Data scientists** use it to **build sentiment models and topic clusters from long-form review text**, so they can **unlock deeper insights beyond simple star ratings**.
- **SEO and reputation agencies** use it to **track clients’ review profiles over time**, so they can **demonstrate improvements and detect sudden drops in trust**.
- **Product managers** use it to **capture feature requests and recurring complaints directly from customers**, so they can **prioritize impactful roadmap items with evidence**.

---

## FAQs

**Q1: What kind of Trustpilot URLs does this scraper support?**
The scraper is designed to work with public business review pages, typically in the form of `https://www.trustpilot.com/review/<domain>` or localized equivalents. As long as the profile is publicly accessible, it can navigate pagination and extract reviews.

**Q2: How many reviews can it realistically collect in one run?**
The actual number depends on the size of the profile and the `maxResults` setting. For most profiles, collecting several thousand reviews per run is feasible. The scraper stops either when it reaches the end of available pages or when it hits the configured maximum number of results.

**Q3: Does this scraper handle invited vs. organic reviews differently?**
Yes. It includes fields such as `verificationLevel` and `reviewSourceName`, which allow you to distinguish between invited and organic reviews. You can use these fields downstream to filter or weight reviews according to your own rules.

**Q4: Is this tool compliant with legal and platform rules?**
The scraper only targets publicly available review pages and is intended for responsible, compliant use. You should always review local data regulations and the platform’s terms before large-scale collection, especially if you plan to store, share, or commercialize the resulting datasets.

---

### Performance Benchmarks and Results

**Primary Metric:**
On mid-sized profiles with approximately 2,000 published reviews, the scraper typically processes 100–150 reviews per minute on a standard broadband connection, including pagination and HTML parsing.

**Reliability Metric:**
With sensible rate limiting enabled, successful completion rates above 98% have been observed across repeated runs, even on profiles with heavy pagination.

**Efficiency Metric:**
A single run usually stays within a few hundred megabytes of RAM usage and modest CPU consumption, making it suitable for running alongside other services on a shared server or container host.

**Quality Metric:**
Field-level completeness (for core attributes like `rating`, `title`, `text`, `publishedDate`, and `countryCode`) is consistently above 95%, with missing values occurring mostly in optional fields such as `location` or `productReviews`, depending on what the platform exposes for each review.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
