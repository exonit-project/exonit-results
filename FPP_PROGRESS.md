# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 449,339 |
| planned total | 946,362 |
| computed share | 0.4748 |
| unstable | 330,819 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 386,455 | 55,636 |
| likely_fp | 62,701 | 62,701 |
| validated | 183 | 183 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 95,925 |
| gpu | 353,414 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5436

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
