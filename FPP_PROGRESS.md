# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 505,364 |
| planned total | 946,362 |
| computed share | 0.5340 |
| unstable | 359,220 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 426,972 | 67,752 |
| likely_fp | 78,172 | 78,172 |
| validated | 220 | 220 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 112,289 |
| gpu | 393,075 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5709

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
