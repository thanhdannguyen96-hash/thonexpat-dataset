# ThonExpat — sealed editions

Machine-readable mirror of the ThonExpat cross-border corpus, one folder per sealed
edition. Licensed CC-BY-4.0: use it anywhere, including commercially. The only
condition is that you credit ThonExpat and link back.

**Site:** https://thonexpat.com · **Method:** https://thonexpat.com/method · **Sources:** https://thonexpat.com/sources

## Editions

| Edition | Released | Destinations | Facts | Version | DOI |
| --- | --- | --- | --- | --- | --- |
| [2026](editions/2026/) | 2026-08-17 | 6 | 1540 | v0.16.19 | — |

## Why "sealed"

The site keeps moving — a figure re-checked today changes the live briefing today. That
is right for someone choosing where to move and wrong for someone citing us: a number
quoted in an article should still mean what it meant the day it was quoted.

So each edition is frozen to disk and carries a sha256 computed over its own contents.
Anyone can prove the numbers they cited are the numbers that were published.

## Verifying an edition

```sh
cd editions/2026 && sha256sum -c MANIFEST.sha256
```

## Citing

```
Nguyễn Thành Dân (2026). ThonExpat Cross-Border Corpus 2026. Frozen 2026-08. https://thonexpat.com/method — CC-BY-4.0
```

## Corrections

If a number is wrong, say so at https://thonexpat.com/sources — corrections land in the changelog
carried inside every edition file, with the date.
