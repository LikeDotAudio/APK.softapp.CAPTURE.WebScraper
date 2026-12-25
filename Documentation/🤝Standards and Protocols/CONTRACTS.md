# Contracts — CAPTURE.WebScraper

← [Wiki home](../README.md)

## Command line
| Item | Value | Kept by |
|---|---|---|
| Entry | `Scraper.py`, or the script `apk-webscrape` | `Scraper.py`, `pyproject.toml` |
| Arguments | `url`, `--media`, `--no-media`, `--out`, `--config`, `--folder`, `--version` | `apk_webscraper/engine.py:671-695` |
| Version | `2.0.0` | `apk_webscraper/__init__.py`, `pyproject.toml` |
| Debug | `APK_DEBUG=1` keeps the traceback | `apk_webscraper/cli_problems.py:135` |
| Problem codes | `config_invalid`, `file_unreadable`, `bad_json`, `bad_input`, `timeout`, `fetch_failed`, `script_error` | `apk_webscraper/cli_problems.py` |

## Library
| Item | Contract | Kept by |
|---|---|---|
| `apk_webscraper.crawl(start_url, out=..., media=...)` | runs one copy and returns counts | `apk_webscraper/engine.py:662` |
| `Fetcher` | robots, rate limit and size cap for every request | `apk_webscraper/engine.py:197-283` |
| Users | CAPTURE.crawler Web Crawler tab | `apk_webscraper/__init__.py` header |

## config.ini
| Key | Default | Meaning |
|---|---|---|
| `user_agent` | a `Mozilla/5.0` string that names `WebScraper/2.0 (personal archive)` | sent with each request |
| `request_delay` | 0.5 | seconds between requests to one host, all workers |
| `threads` | 4 | page workers |
| `max_file_size_mb` | 2 | size limit |
| `timeout` | 20 | seconds |
| `respect_robots` | `true` | obey `robots.txt` |
| `keep_query` | `false` | keep `?...` in addresses |
| `media_hosts` | empty | extra hosts for media |
| `extra_disallow` | empty | extra forbidden paths |

`SiteRules` keeps these (`apk_webscraper/engine.py:74-125`).

## File formats
| Format | Contract | Kept by |
|---|---|---|
| `<file>.provenance.json` | required `schemaVersion` (1), `source_url`, `retrieved_at` (UTC), `fetcher`, `content_length`, `sha256`; optional `http_status`, `content_type`, `provenance` (`fetched` or `reconstructed`), `note`; no other keys | `apk_webscraper/harvest-manifest.schema.json`, `provenance.py:56-127` |
| `scrapes/INDEX.json` | `schemaVersion` 1 and `corpora` with `source_url`, `html`, `markdown`, `media`, `last_run`, `tool`, `pages`, `note` | `corpus-index.schema.json`, `engine.py:646` |
| File names | characters `<>:"\|?*`, a trailing dot or space and device names are percent-encoded | `engine.py:298-320` |

## External standards
| Standard | Use | Kept by |
|---|---|---|
| RFC 9309 (robots) | a 4xx answer allows; a 5xx or no answer forbids | `engine.py:228-250` |
| SHA-256 | digest of each fetched file | `provenance.py:94` |
| JSON Schema 2020-12 | manifest validation | `provenance.py:56` |
