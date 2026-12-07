# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 652,316 |
| planned total | 946,362 |
| computed share | 0.6893 |
| unstable | 419,656 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 523,752 | 104,096 |
| likely_fp | 128,239 | 128,239 |
| validated | 325 | 325 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 155,825 |
| gpu | 496,491 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5298

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
