# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 563,406 |
| planned total | 946,362 |
| computed share | 0.5953 |
| unstable | 384,696 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 466,338 | 81,642 |
| likely_fp | 96,811 | 96,811 |
| validated | 257 | 257 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 129,379 |
| gpu | 434,027 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5356

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
