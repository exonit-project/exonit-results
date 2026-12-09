# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 694,024 |
| planned total | 946,362 |
| computed share | 0.7334 |
| unstable | 433,442 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 548,732 | 115,290 |
| likely_fp | 144,927 | 144,927 |
| validated | 365 | 365 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 167,745 |
| gpu | 526,279 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5417

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
