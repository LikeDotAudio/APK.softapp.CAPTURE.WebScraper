# Contracts — CAPTURE.WebScraper

← [Wiki home](../README.md)

## Command line
| Item | Value | Kept by |
|---|---|---|
| Entry | `Scraper.py`, or the script `apk-webscrape` | `Scraper.py`, `pyproject.toml` |
| Arguments | `url`, `--media`, `--no-media`, `--out`, `--config`, `--folder`, `--version` | `apk_webscraper/engine.py:671-701` |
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

`SiteRules` keeps these (`apk_webscraper/engine.py:74-122`).

## File formats
| Format | Contract | Kept by |
|---|---|---|
| `<file>.provenance.json` | required `schemaVersion` (1), `source_url`, `retrieved_at` (UTC), `fetcher`, `content_length`, `sha256`; optional `http_status`, `content_type`, `provenance` (`fetched` or `reconstructed`), `note`; no other keys | `apk_webscraper/harvest-manifest.schema.json`, `provenance.py:56-129` |
| `scrapes/INDEX.json` | `schemaVersion` 1 and `corpora` with `source_url`, `html`, `markdown`, `media`, `last_run`, `tool`, `pages`, `note` | `corpus-index.schema.json`, `engine.py:646` |
| File names | characters `<>:"\|?*`, a trailing dot or space and device names are percent-encoded | `engine.py:298-320` |

## External standards
| Standard | Use | Kept by |
|---|---|---|
| RFC 9309 (robots) | a 4xx answer allows; a 5xx or no answer forbids | `engine.py:228-250` |
| SHA-256 | digest of each fetched file | `provenance.py:94` |
| JSON Schema 2020-12 | manifest validation | `provenance.py:56` |

## Fetch behaviour

| Rule | Kept by |
|---|---|
| HTTP redirects are followed. The robots, `extra_disallow`, rate limit and `media_hosts` checks apply to the requested address, not to the redirect target. The manifest records the requested address. | `engine.py:261-276` |
| A declared or received body over the size limit raises `TooLarge` | `engine.py:135-154` |
| `robots.txt` `Crawl-delay` raises the delay | `engine.py:219-223` |
| A trailing version segment (`vN.N.N`) is dropped from the folder name | `engine.py:335-347` |
| Output folders: `<out>/<folder>`, `<folder>-MD`, `<folder>-MEDIA/<host>/`; a kept query adds `@<query>` to the file name | `engine.py:380-382`, `:429-434`, `:549-550` |
| `COMBINED_ARCHIVE_partN.md`: Markdown joined, a new part at the size limit | `engine.py:613-643` |

## Functions other code uses

| Function or class | Line |
|---|---|
| `crawl(start_url, out, media, config_path, folder, verbose, logger, on_file)` | `engine.py:662-668` |
| `plan(start_url)` returns `(base URL, folder)`; CAPTURE.crawler calls it | `engine.py:335` |
| `SiteRules`, `load_rules`, `read_capped`, `RateLimiter`, `Fetcher`, `Crawl` | `engine.py:74`, `:101`, `:135`, `:157`, `:197`, `:351` |
| `sanitize_folder_name`, `portable_segment`, `portable_path`, `concatenate_markdown_files`, `update_index` | `engine.py:289`, `:303`, `:318`, `:613`, `:646` |
| `validate`, `manifest_path`, `is_manifest`, `build`, `write`; suffix `.provenance.json` | `provenance.py:59`, `:66`, `:71`, `:75`, `:112`, `:37` |

## More command lines

| Command | Contract | Kept by |
|---|---|---|
| `python3 -m apk_webscraper.backfill <tree> <prefix>` | `--alias`, `--exclude`, `--note`, `--repo`, `--dry-run`; writes `reconstructed` manifests with fetcher `Scraper.py (before 2.0.0)` | `backfill.py:30`, `:98-107` |
| Errors | `guarded` returns 1 for a problem and 130 on Ctrl-C; passwords in URLs are removed from the message | `cli_problems.py:63-65`, `:124-137` |
| `config.ini` host sections | `recordinghacks.com` (`extra_disallow`), `specs.amwa.tv` | `apk_webscraper/config.ini` |
| Requirements | `requests` 2.33.1, `beautifulsoup4` 4.14.3, `markdownify` 1.2.2, `jsonschema` 4.10.3, `pytest` 9.0.2 | `requirements.txt` |

## Microphone data model (`scrapes/microphones/Datamodel/`)

| Item | Contract | Kept by |
|---|---|---|
| Record schema | JSON Schema 2020-12; required `source`, `identity`, `classification`, `pricing`, `specifications`; no other keys than those plus `frequency_graphs`, `related_microphones`, `content`, `links`, `media`, `set`, `extraction`; `set` is required when `product_type` is `set` | `microphone.schema.json` |
| `product_type` / `availability` | `microphone`, `set` / `current`, `discontinued`, `unknown` | `microphone.schema.json` |
| `transducer_type` | `condenser`, `dynamic`, `ribbon`, `boundary`, `carbon`, `combination`, `hybrid`, `unknown` | `microphone.schema.json` |
| `extract.py` | options `--validate`, `--limit N`, `--out FILE` (default `microphones.json`, an array of records); schema version `1.0.0` | `extract.py:30`, `:818-822` |
| `audit_pages.py` | no option; writes `audit_report.json` | `audit_pages.py:269` |
| Input layout | profile pages at `microphones/<Brand>/<Model>`; `index.html` is a brand listing; `tag/` is skipped | `extract.py:805-815` |

## Corpora in `scrapes/`

`INDEX.json` lists `microphones`, `specs-amwa-tv-is-07` and `specs-amwa-tv-is-12`. They are older than the current tool, and their manifests are `reconstructed` with no HTTP status and no content type.

## Audit coverage

Read in full: all files in `apk_webscraper/`, `Scraper.py`, `corpus-index.schema.json`, `display.json`, `pyproject.toml`, `requirements.txt`, `README.md`, `.gitignore`, the tests, `Datamodel/extract.py`, `audit_pages.py` and `microphone.schema.json`. Sampled only: `scrapes/` (about 13,000 files): `INDEX.json`, a few manifests, pages and Markdown files, a count of manifest kinds, and the top-level keys of `microphones.json` and `audit_report.json`. Not read: the rest of the scraped data, `AUDIT.md` beyond its start. No crawl and no test was run.
