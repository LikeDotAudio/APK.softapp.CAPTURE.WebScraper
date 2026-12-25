# Development ideas — CAPTURE.WebScraper

← [Wiki home](../README.md)

These are directions that the code and history show, with their reasons. Roadmap items live only in the APK.audio root `roadmap.htm`.

## One polite crawler for the tree
The package header calls it the one polite crawler of the monorepo. Other tools import it, so robots and rate rules apply everywhere.

## Evidence with the data
The manifest makes a copy checkable later: where it came from, when, and its digest.

## Portable output
Percent-encoded names let the same tree check out on Windows, macOS and Linux.
