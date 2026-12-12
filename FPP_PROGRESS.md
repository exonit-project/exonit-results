# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 772,970 |
| planned total | 946,362 |
| computed share | 0.8168 |
| unstable | 456,110 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 593,316 | 137,206 |
| likely_fp | 179,217 | 179,217 |
| validated | 437 | 437 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 191,297 |
| gpu | 581,673 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5132

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
