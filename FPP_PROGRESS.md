# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 704,320 |
| planned total | 946,362 |
| computed share | 0.7442 |
| unstable | 436,649 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 554,684 | 118,035 |
| likely_fp | 149,261 | 149,261 |
| validated | 375 | 375 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 170,705 |
| gpu | 533,615 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5179

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
