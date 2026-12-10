# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 725,617 |
| planned total | 946,362 |
| computed share | 0.7667 |
| unstable | 443,028 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 566,929 | 123,901 |
| likely_fp | 158,291 | 158,291 |
| validated | 397 | 397 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 177,156 |
| gpu | 548,461 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5384

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
