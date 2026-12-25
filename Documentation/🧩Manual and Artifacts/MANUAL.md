# Manual — CAPTURE.WebScraper

← [Wiki home](../README.md)

## Purpose
Capture Webscraper copies one website to your disk. It saves the HTML, makes Markdown from each page, and joins the Markdown into archive files. It writes a record for each file that it fetches.

## Before you start
1. Use Python 3.10 or newer.
2. Read the rules of the site that you want to copy. Copy only content that you have permission to copy.
3. Install the packages.

```bash
pip install --user -r requirements.txt
```

## Run a copy
1. Open a terminal in the repository folder.
2. Run the command with the start address.

```bash
python3 Scraper.py https://example.org/docs/
```

3. Wait for the line `Done:`.
4. Open the `scrapes/` folder.

CAUTION: `--media` can fetch many large files. Check the site size before you use it.

## Options
| Option | Meaning |
|---|---|
| `--media` | Also fetch pictures, video and audio. |
| `--no-media` | Pages only. This is the default. |
| `--out <folder>` | Output folder. |
| `--config <file>` | Another rules file. |
| `--folder <name>` | Name of the output folder. |
| `--version` | Show the version. |

## Set rules for a site
1. Open `apk_webscraper/config.ini`.
2. Add a section with the host name without `www.`.
3. Set the values, for example `request_delay` or `extra_disallow`.

## The screen
The program has no window. This picture shows real terminal output.

![Help text, a crawl of a local test site and the files it wrote](../%F0%9F%93%B8Shots/cli.png)

*Output of `python3 Scraper.py --help` and of a crawl of a two-page site on this computer.*

## Results
| Path | Content |
|---|---|
| `scrapes/<site>/` | HTML files and a `.provenance.json` beside each. |
| `scrapes/<site>-MD/` | Markdown files and `COMBINED_ARCHIVE_partN.md`. |
| `scrapes/<site>-MEDIA/` | Media, only with `--media`. |
| `scrapes/INDEX.json` | A list of the copies. |

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| Nothing is saved | The host is down, or `robots.txt` refuses. | Read the `[robots]` and `[Downloader]` lines. |
| A message names a missing module | A package is not installed. | Run the `pip install` command again. |
| A page is skipped | `robots.txt` or `extra_disallow` forbids it, or it is too large. | Obey the site rule. |
| You need the full error | The program shows a short message. | Set `APK_DEBUG=1` and run again. |

## Limits
- One run copies one site.
- A file larger than 2 MB is not saved, unless the config changes the limit.
- The scraper removes the query part of an address unless `keep_query` is `true`.
- The program does not run page scripts.
