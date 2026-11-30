# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 489,013 |
| planned total | 946,362 |
| computed share | 0.5167 |
| unstable | 351,279 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 415,400 | 64,121 |
| likely_fp | 73,402 | 73,402 |
| validated | 211 | 211 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 107,926 |
| gpu | 381,087 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +22788

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
