# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 521,504 |
| planned total | 946,362 |
| computed share | 0.5511 |
| unstable | 366,323 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 438,001 | 71,678 |
| likely_fp | 83,274 | 83,274 |
| validated | 229 | 229 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 116,765 |
| gpu | 404,739 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5090

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
