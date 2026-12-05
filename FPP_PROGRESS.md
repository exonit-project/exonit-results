# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 616,076 |
| planned total | 946,362 |
| computed share | 0.6510 |
| unstable | 406,179 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 500,907 | 94,728 |
| likely_fp | 114,871 | 114,871 |
| validated | 298 | 298 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 144,878 |
| gpu | 471,198 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5388

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
