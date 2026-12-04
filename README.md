# 🇬🇷 Greek Website Crawler

An asynchronous, multi-wave snowball crawler built in Python to discover and verify active Greek-language websites while strictly respecting polite crawling limits (1 request/second per domain).

## 📊 Final Results

| Metric | Value |
| :--- | :--- |
| **Random Seed** | `42` |
| **Total Greek Domains Found ($N$)** | `6,716` |
| **Random Sample Size ($n$)** | `300` |
| **Verified Greek Websites ($k$)** | `289` |
| **Sample Accuracy ($k / n$)** | `96.33%` |
| **Projected Greek Domains ($P$)** | `6,469.75` |
| **Final Score** | **`6,410.44`** |

##  How It Works

1. **Multi-Source Seed Discovery (`seeds.txt`):** Combines `.gr` and `.cy` domains from Tranco Top 1M, Majestic Million, and Cisco Umbrella Top 1M with external links from the Greek Wikipedia API (5,461 unique initial seeds).
2. **5-Wave Async Snowball Crawling (`greek_domains.txt`):** Uses `asyncio` + `aiohttp` (1 request per domain) to expand outbound links across 5 waves. Applies a 55% Greek-word safety buffer, a 20-word minimum filter, and bot-block filtering to maintain high precision.
3. **Reproducible Verification (`sample_homepages.json`):** Re-fetches a random sample of 300 domains (`SEED = 42`) under the exact ≥50% Greek-word Unicode rule and stores their homepage texts.

##  Repository Structure

* `greek_crawler.ipynb` — Complete Jupyter Notebook containing all 5 steps (discovery, crawling, verification, and plotting).
* `greek_domains.txt` — Final list of 6,716 verified Greek root domains (1 per line).
* `sample_homepages.json` — Verification results and extracted homepage texts for the 300-domain random sample.
* `seeds.txt` — Initial 5,461 seed domains.
* `crawl_metadata.json` — Greek word share and word count metadata for all crawled domains.
* `wave_stats.json` — Per-wave discovery statistics.
* `report.pdf` — Final project report with analysis and figures.
