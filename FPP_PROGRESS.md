# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 672,708 |
| planned total | 946,362 |
| computed share | 0.7108 |
| unstable | 426,640 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 536,112 | 109,472 |
| likely_fp | 136,248 | 136,248 |
| validated | 348 | 348 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 161,900 |
| gpu | 510,808 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5001

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
