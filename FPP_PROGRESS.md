# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 767,838 |
| planned total | 946,362 |
| computed share | 0.8114 |
| unstable | 454,697 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 590,540 | 135,843 |
| likely_fp | 176,865 | 176,865 |
| validated | 433 | 433 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 189,533 |
| gpu | 578,305 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5394

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
