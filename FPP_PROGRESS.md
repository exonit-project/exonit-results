# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 574,001 |
| planned total | 946,362 |
| computed share | 0.6065 |
| unstable | 389,110 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 473,350 | 84,240 |
| likely_fp | 100,382 | 100,382 |
| validated | 269 | 269 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 132,599 |
| gpu | 441,402 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5055

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
