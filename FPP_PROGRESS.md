# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 714,823 |
| planned total | 946,362 |
| computed share | 0.7553 |
| unstable | 439,869 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 560,793 | 120,924 |
| likely_fp | 153,645 | 153,645 |
| validated | 385 | 385 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 173,860 |
| gpu | 540,963 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5268

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
