# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 605,459 |
| planned total | 946,362 |
| computed share | 0.6398 |
| unstable | 402,046 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 494,052 | 92,006 |
| likely_fp | 111,116 | 111,116 |
| validated | 291 | 291 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 141,822 |
| gpu | 463,637 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5421

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
