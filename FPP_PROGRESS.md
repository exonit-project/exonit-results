# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 798,914 |
| planned total | 946,362 |
| computed share | 0.8442 |
| unstable | 462,467 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 607,059 | 144,592 |
| likely_fp | 191,394 | 191,394 |
| validated | 461 | 461 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 199,078 |
| gpu | 599,836 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5232

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
