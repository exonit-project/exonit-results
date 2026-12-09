# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 709,555 |
| planned total | 946,362 |
| computed share | 0.7498 |
| unstable | 438,262 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 557,701 | 119,439 |
| likely_fp | 151,475 | 151,475 |
| validated | 379 | 379 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 172,248 |
| gpu | 537,307 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5235

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
