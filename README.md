# RS Components UK Scraper

An asynchronous Python scraper that extracts product data from the sensors category on [RS Components UK](https://uk.rs-online.com) through its GraphQL endpoint, bypassing Akamai Bot Manager protection.

The scraper reverse-engineers the site's API to retrieve structured product information directly rather than scraping rendered HTML pages.

The Sensors category spans 2,273 pages with 20 listings per page, giving a theoretical total of 45,460 listings. After deduplicating by product ID, a full run returns 38,139 unique products.

Temporary 502 errors and empty responses are retried automatically, and every page eventually recovered. The difference comes from duplicate products appearing on more than one page.

It uses asynchronous HTTP requests, concurrent pagination, rate limiting, automatic retries, and product deduplication to handle large category datasets efficiently.

## Features

- GraphQL API reverse engineering.
- Asynchronous HTTP requests using `curl_cffi`.
- Chrome browser impersonation (TLS and HTTP/2 fingerprinting).
- Controlled concurrency, rate limiting and automatic retries for reliable collection.
- Structured product extraction.
- CSV data export using `pandas`.
- Logging to both terminal and file.

## How the scraper works

The scraper follows these steps:

- Initialises an asynchronous HTTP session.
- Retrieves pagination metadata from the API.
- Fetches product data across pages using controlled concurrency, rate limiting and automatic retries.
- Deduplicates products by `Product ID`.
- Exports the extracted dataset to CSV.
- Logs every page to the terminal and to `rs_scraper.log`

<img width="2736" height="1728" alt="Screenshot 2026-11-26 122440" src="https://github.com/user-attachments/assets/6db4192f-91b9-40fd-8c9c-0933d89bbe59" />


## Tech Stack

- Python
- curl_cffi
- asyncio
- aiolimiter
- pandas
- python-dotenv
- JSON


## Extracted Data

The scraper extracts the following product attributes:

| Field | Description |
|---|---|
| prod_id | Unique product identifier |
| title | Product title |
| price | Product price |
| pack_price | Pack price |
| unit_priced | Unit pricing information |
| pack_type | Packaging type |
| pack_size | Pack quantity |
| sales_unit_of_measure | Sales unit of measure |
| brand | Product brand |
| mpn | Manufacturer part number |
| leaf_category_name | Product leaf category |
| stock_status | Product stock availability |
| image | Product image URL |
| product_url | Product URL |

### Example

```json
{
    "prod_id": "7033739",
    "title": "SICK IME18-08BPSZC0S Threaded Barrel Inductive Proximity Sensor, M18 x 1 PNP IME 30V 8 mm 30 V dc 200mA",
    "price": 27.81,
    "pack_price": 27.81,
    "unit_priced": false,
    "pack_type": "FINISHED",
    "pack_size": 1,
    "sales_unit_of_measure": "EA",
    "brand": "SICK",
    "mpn": "IME18-08BPSZC0S",
    "leaf_category_name": "Proximity Sensors",
    "stock_status": "IN_STOCK",
    "image": "https://media.rs-online.com/t_large/F7033739-01.jpg",
    "product_url": "https://uk.rs-online.com/web/p/proximity-sensors/7033739"
}
```

The scraper saves these as rows in `sensors.csv`, one product per row.

## Project Structure

```text
RS-Components-Scraper/
│
├── rs.py
├── dumps.py
├── sensors.csv
├── rs_scraper.log
├── .gitignore
└── README.md
```

## Installation

Install the required dependencies:

```bash
pip install curl_cffi aiolimiter pandas python-dotenv
```

## Usage

Run the scraper:

```bash
python rs.py
```

Once scraping is complete, the extracted product dataset is saved as:

```text
sensors.csv
```

## Notes

- The scraper targets RS Components UK's GraphQL endpoint.
- The category being scraped is determined by the API.
- The scraper currently targets the Sensors category.
- HTTP failures, including intermittent 502 responses, are handled through automatic retries.
- The scraper uses concurrent requests to improve extraction efficiency while controlling request frequency.
- Check the site's terms before scraping at scale.
