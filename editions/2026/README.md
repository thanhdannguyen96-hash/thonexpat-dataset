# ThonExpat Cross-Border Corpus 2026

A sealed edition of the ThonExpat cross-border stay / earn / tax corpus.

**Landing page:** https://thonexpat.com/method
**Licence:** Creative Commons Attribution 4.0 International (CC-BY-4.0) — https://creativecommons.org/licenses/by/4.0/
**Released:** 2026-08-17 · **Data verified:** 2026-08 · **Version:** 0.16.19

## What this is

6 destinations, 82 fact pages, 1540 dated fact cells
(1450 with a live official URL), and 67 primary texts.
Every cell carries the month it was last opened against the issuing authority.

Two things follow from that:

1. A figure past twice its refresh interval is **withheld**, not shown stale. The
   `status` column says so out loud rather than leaving a silent blank.
2. `thonexpat-2026-facts.csv` is one row per fact, each with its own verification date,
   volatility class and a link to the primary source. That is the dataset; the pages
   and sources tables are convenience views.

## Files

| File | Rows | What it is |
| --- | --- | --- |
| `thonexpat-2026-facts.csv` | 1540 | One row per fact cell, with checked month, volatility, freshness status and primary URL. |
| `thonexpat-2026-pages.csv` | 82 | One row per fact page (stay / earn / tax / overlay). |
| `thonexpat-2026-sources.csv` | 67 | Primary texts registered on https://thonexpat.com/sources. |
| `thonexpat-2026.json` | — | Everything above in one file, licence embedded. |
| `edition-2026.json` | — | The sealed edition itself: counts, SLA, changelog and integrity hash. |
| `MANIFEST.sha256` | — | Checksums for everything above. |

## Verifying it

The edition file carries a sha256 over its own contents (excluding the
`integrity` field itself):

```
c39f70a4f9cb4f747e40c3301b841bce9b781ebe33e27d464ab778fb2396b43b
```

Check the package contents against `MANIFEST.sha256`:

```sh
sha256sum -c MANIFEST.sha256
```

## Citing it

```
Nguyễn Thành Dân (2026). ThonExpat Cross-Border Corpus 2026. Frozen 2026-08. https://thonexpat.com/method — CC-BY-4.0
```

BibTeX key: `thonexpat-corpus-2026`. It will not change. A later edition arrives as a
separate entry rather than overwriting this one.

## What it is not

Not legal, tax or immigration advice. Numbers are assembled by hand from the page each
government publishes. Always confirm against the cited official source before you act.
