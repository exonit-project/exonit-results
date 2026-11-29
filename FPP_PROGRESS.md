# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 466,225 |
| planned total | 946,362 |
| computed share | 0.4926 |
| unstable | 339,649 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 398,799 | 59,150 |
| likely_fp | 67,230 | 67,230 |
| validated | 196 | 196 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 100,934 |
| gpu | 365,291 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5711

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
