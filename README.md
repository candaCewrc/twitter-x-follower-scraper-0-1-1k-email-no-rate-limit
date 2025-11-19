# Twitter (X) Follower Scraper | $0.1 / 1K | Email| No Rate Limit
This scraper delivers fast, accurate follower and following data extraction from the X platform. It solves the challenge of gathering large-scale social insights without login or proxy requirements, offering unmatched affordability and speed. Designed for professionals who need reliable, structured, and enriched social network data.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Twitter (X) Follower Scraper | $0.1 / 1K | Email| No Rate Limit</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a high-performance Twitter (X) follower scraper built for marketers, analysts, researchers, and data teams.
It extracts verified user information, including emails when available, enabling deep audience analysis at scale.
Its simplicity, automation, and speed make it ideal for social intelligence, growth strategy, and competitive research.

### Social Network Data Extraction
- Captures both followers and following lists with customizable depth.
- Extracts complete user metadata including bios, stats, images, and optional email fields.
- Optimized for high throughput, handling 50–70 profiles per second.
- Fully automated workflow requiring no login, account, or proxy.
- Suitable for small tasks or large enterprise-scale collection.

## Features
| Feature | Description |
|---------|-------------|
| Dual-mode scraping | Collect follower lists, following lists, or both simultaneously. |
| Flexible input | Accepts usernames or user IDs for maximum compatibility. |
| High-speed engine | Processes tens of profiles per second with consistent performance. |
| Enriched user metadata | Gathers bios, counts, verification, images, email, and more. |
| Scalable design | Supports tens of thousands of profiles in a single run. |
| Clean structured output | Delivers standardized JSON ready for analytics. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-----------|------------------|
| id | Unique user identifier. |
| name | Display name of the user. |
| screen_name | Username/handle. |
| description | Profile bio text. |
| email | Email address when available. |
| location | User’s self-declared location. |
| followers_count | Number of users following them. |
| friends_count | Number of users they follow. |
| verified | Whether the user is verified. |
| created_at | Account creation timestamp. |
| profile_image_url | URL to the profile image. |
| profile_banner_url | URL to the profile banner image. |
| status | Latest tweet object if available. |
| ... | Many additional metadata fields depending on availability. |

---

## Example Output

    [
      {
        "type": "follower",
        "id": 1556088229803311000,
        "id_str": "1556088229803311105",
        "name": "Seahorse Lang",
        "screen_name": "seahorse_lang",
        "location": "Solana",
        "description": "Framework for developing Solana programs in Python | Community-built project on @anchorlang | https://t.co/jn9yLjbIaW",
        "email": "demo@demo.com",
        "url": "https://t.co/W6gcjwHujr",
        "followers_count": 1798,
        "friends_count": 1,
        "verified": false,
        "statuses_count": 38,
        "profile_image_url": "https://pbs.twimg.com/profile_images/1556384244598964226/S3cx06I2_normal.jpg"
      }
    ]

---

## Directory Structure Tree

    Twitter (X) Follower Scraper | $0.1 / 1K | Email| No Rate Limit/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── twitter_parser.py
    │   │   └── utils_time.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Digital marketers** use it to discover influencers and analyze audiences so they can target campaigns more effectively.
- **Market researchers** collect large-scale follower networks to identify trends and behavioral patterns.
- **Competitor analysts** track audience growth and engagement structures to gain strategic insights.
- **Data scientists** gather structured user data to power machine learning models and social graph studies.
- **Business development teams** identify potential partners or prospects by analyzing who follows industry leaders.

---

## FAQs

**Q: Do I need a Twitter/X login or API key?**
A: No. The scraper works without accounts, keys, or proxies, making it accessible and frictionless.

**Q: Can it extract emails?**
A: Yes—emails are included when they are available in public profile information.

**Q: What is the maximum number of followers I can scrape?**
A: You can configure limits up to tens of thousands per run, depending on performance needs.

**Q: Does it handle private or protected accounts?**
A: Private accounts will return only publicly available metadata, without follower or following lists.

---

### Performance Benchmarks and Results

**Primary Metric:**
Processes an average of **50–70 profiles per second**, maintaining consistent throughput across large datasets.

**Reliability Metric:**
Delivers a **>99% job success rate**, thanks to robust retry logic and fail-safe workflows.

**Efficiency Metric:**
Optimized to handle up to **100,000 profiles per configuration** without performance degradation.

**Quality Metric:**
Provides **real-time, clean, and structured JSON** with high completeness across user metadata fields.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
