# Architecture — CAPTURE.WebScraper

← [Wiki home](../README.md)

```
url --> plan (base, folder) --> robots + config --> URL queue --> page workers --+--> HTML + provenance
                                                                                +--> Markdown worker --> stitch --> INDEX.json
```

| File | What it is |
|---|---|
| `Scraper.py` | Shim over `apk_webscraper.cli.main`. |
| `apk_webscraper/engine.py` | `Fetcher`, `RateLimiter`, `Crawl`, `crawl`, stitch, index. |
| `apk_webscraper/provenance.py` | Manifest builder and validator. |
| `apk_webscraper/backfill.py` | Makes `reconstructed` records for old files. |
| `apk_webscraper/cli.py`, `cli_problems.py` | Start and error messages. |
| `apk_webscraper/config.ini` | Site rules. |
| `corpus-index.schema.json` | Schema of `INDEX.json`. |
| `scrapes/` | Tracked output of earlier runs. |
| `tests/` | `python3 -m pytest -q tests`, 22 tests, local server only. |
| `display.json` | Manifest, `entry: Scraper.py`. |
