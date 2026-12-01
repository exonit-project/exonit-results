# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 526,775 |
| planned total | 946,362 |
| computed share | 0.5566 |
| unstable | 368,708 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 441,656 | 72,948 |
| likely_fp | 84,888 | 84,888 |
| validated | 231 | 231 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 118,218 |
| gpu | 408,557 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5271

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
