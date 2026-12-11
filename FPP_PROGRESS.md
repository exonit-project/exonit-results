# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 746,498 |
| planned total | 946,362 |
| computed share | 0.7888 |
| unstable | 449,046 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 578,745 | 129,699 |
| likely_fp | 167,337 | 167,337 |
| validated | 416 | 416 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 183,251 |
| gpu | 563,247 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5005

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
