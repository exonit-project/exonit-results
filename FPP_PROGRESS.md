# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 636,669 |
| planned total | 946,362 |
| computed share | 0.6728 |
| unstable | 414,151 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 514,096 | 99,945 |
| likely_fp | 122,265 | 122,265 |
| validated | 308 | 308 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 151,084 |
| gpu | 485,585 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5164

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
