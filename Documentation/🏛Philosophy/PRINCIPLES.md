# Principles — CAPTURE.WebScraper

The principles this code keeps, each pointed at the line that keeps it. Ecosystem rules are cited, not copied: [Refusal over fabrication](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Doctrine/readme.Refusal%20over%20fabrication.md), [Timestamps are local time](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Doctrine/readme.Timestamps%20are%20local%20time.md).

← [Wiki home](../README.md)

| # | Principle | Kept by |
|---|---|---|
| 1 | **Every fetch leaves a manifest, and only a fetch does.** | `apk_webscraper/engine.py:278-283` (`save`), `:576` (Markdown has none) |
| 2 | **A manifest follows its file** when a page file must become a folder. | `engine.py:502-520` `prepare_path` |
| 3 | **No half-records.** A record that breaks the schema is not written. | `provenance.py:59`, `:112-127` |
| 4 | **The schema is the single source.** | `provenance.py:42-56` |
| 5 | **The site says what may be fetched.** | `engine.py:219-258`; `config.ini` |
| 6 | **Politeness is per host, not per thread.** | `engine.py:157-197` |
| 7 | **Machine timestamps are UTC** and say so. | `provenance.py` `retrieved_at` |
| 8 | **Keep going on errors.** One bad page does not stop the copy. | `engine.py:444-500` |

## Where the code falls short
- The repository tracks third-party site copies under `scrapes/`. Its size and the rights of that content are for the owner to decide.
