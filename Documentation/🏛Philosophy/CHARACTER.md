# Character — CAPTURE.WebScraper

← [Wiki home](../README.md)

This crawler is polite and keeps receipts.

## It asks before it takes
> robots.txt or the site's extra_disallow forbids this URL.
> — `apk_webscraper/engine.py:132`

A server that does not answer for `robots.txt` counts as "no":

> `treating the site as disallowed`
> — `engine.py:239`

## It writes down what it did, and only that
The Markdown copy gets no manifest, on purpose:

> DELIBERATELY no provenance sidecar: a derivative, not a fetch.
> — `engine.py:576`

A record that a person made later says `reconstructed`, so it does not pass as a fetch record (`provenance.py:14`).

## The scars
Windows refuses some characters in file names. The code percent-encodes them, so that two different addresses stay two files (`engine.py:298-320`).

The robots paths of one site were once compiled into the program. They now sit in `config.ini`:

> These were the compiled-in DISALLOWED_PATHS until 2026-10-30
> — `apk_webscraper/config.ini`
