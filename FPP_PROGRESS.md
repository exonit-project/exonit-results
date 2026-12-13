# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 793,682 |
| planned total | 946,362 |
| computed share | 0.8387 |
| unstable | 461,269 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 604,360 | 143,091 |
| likely_fp | 188,867 | 188,867 |
| validated | 455 | 455 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 197,652 |
| gpu | 596,030 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5004

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
