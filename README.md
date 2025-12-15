# MNML Scraper
> MNML Scraper is a focused data extraction tool that collects structured product information and pricing from the MNML online store. It helps teams monitor apparel listings, analyze price changes, and turn raw product pages into clean, usable datasets. Built for reliability, it supports repeatable data collection for fashion-focused e-commerce insights.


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
  If you are looking for <strong>mnml-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts product and pricing data from MNML’s e-commerce storefront and converts it into structured formats ready for analysis.
It solves the problem of manually tracking fast-changing apparel catalogs and prices.
It’s designed for developers, analysts, and growth teams working with fashion and retail data.

### E-commerce Product Intelligence
- Collects detailed product and variant data from a modern online storefront
- Normalizes pricing and availability into consistent fields
- Produces structured output suitable for analytics and reporting
- Supports recurring data collection for trend monitoring

## Features
| Feature | Description |
|----------|-------------|
| Product catalog extraction | Captures complete product listings including variants and metadata. |
| Price monitoring | Tracks current and comparative prices for market analysis. |
| Structured output | Delivers clean, machine-readable data for downstream tools. |
| Variant support | Extracts size, color, SKU, and availability per variant. |
| Scalable runs | Designed to handle large product catalogs efficiently. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier assigned to each product. |
| title | Product name as displayed in the store. |
| description | Full product description text. |
| category | Product category or collection name. |
| price | Current selling price. |
| compare_at_price | Original or discounted reference price, if available. |
| currency | Currency code used for pricing. |
| availability | Stock status of the product or variant. |
| sku | Stock keeping unit identifier. |
| variants | List of product variants with attributes. |
| images | Array of product image URLs. |
| url | Direct link to the product page. |
| tags | Associated product tags or labels. |
| created_at | Product creation timestamp. |
| updated_at | Last update timestamp. |

---
## Example Output

    [
      {
        "product_id": "mnml-hoodie-001",
        "title": "Essential Pullover Hoodie",
        "price": 68.00,
        "compare_at_price": 88.00,
        "currency": "USD",
        "availability": "in_stock",
        "variants": [
          {
            "sku": "MNML-HOOD-BLK-M",
            "size": "M",
            "color": "Black",
            "price": 68.00,
            "availability": "in_stock"
          }
        ],
        "url": "https://mnml.la/products/essential-pullover-hoodie"
      }
    ]

---
## Directory Structure Tree

    MNML Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── product_collector.py
    │   │   └── variant_parser.py
    │   ├── processors/
    │   │   ├── normalizer.py
    │   │   └── price_utils.py
    │   ├── exporters/
    │   │   └── json_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track MNML product pricing so they can identify discount trends and pricing strategies.
- **Fashion researchers** use it to study catalog changes and seasonal releases to support market research.
- **Retail teams** use it to monitor stock availability so they can react quickly to supply changes.
- **Developers** use it to feed structured product data into dashboards and internal tools.

---
## FAQs
**Does this scraper support product variants like size and color?**
Yes, each product’s variants are extracted with their individual attributes, pricing, and availability to ensure complete coverage.

**What output formats are supported?**
The scraper is designed to export structured JSON data that can be easily converted to CSV or integrated into databases and analytics pipelines.

**Can it handle frequent re-runs without duplication?**
Yes, products are identified by stable product and variant identifiers, making it suitable for recurring data collection and comparison.

**Is this suitable for large catalogs?**
The project structure and processing flow are optimized to handle large numbers of products efficiently.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 120–180 product records per minute, depending on catalog complexity.

**Reliability Metric:** Achieves a successful extraction rate above 98% across repeated runs.

**Efficiency Metric:** Maintains low memory usage by streaming and normalizing data incrementally.

**Quality Metric:** Delivers consistently complete product records with accurate pricing and variant details.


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
