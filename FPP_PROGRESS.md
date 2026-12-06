# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 631,505 |
| planned total | 946,362 |
| computed share | 0.6673 |
| unstable | 412,169 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 510,882 | 98,713 |
| likely_fp | 120,318 | 120,318 |
| validated | 305 | 305 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 149,461 |
| gpu | 482,044 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5274

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
