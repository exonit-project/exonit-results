# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 499,655 |
| planned total | 946,362 |
| computed share | 0.5280 |
| unstable | 356,579 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 423,031 | 66,452 |
| likely_fp | 76,407 | 76,407 |
| validated | 217 | 217 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 110,728 |
| gpu | 388,927 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5608

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
