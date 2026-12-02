# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 552,437 |
| planned total | 946,362 |
| computed share | 0.5837 |
| unstable | 379,914 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 459,131 | 79,217 |
| likely_fp | 93,056 | 93,056 |
| validated | 250 | 250 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 126,007 |
| gpu | 426,430 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5043

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
