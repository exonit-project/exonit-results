# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 736,119 |
| planned total | 946,362 |
| computed share | 0.7778 |
| unstable | 446,066 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 572,868 | 126,802 |
| likely_fp | 162,845 | 162,845 |
| validated | 406 | 406 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 180,067 |
| gpu | 556,052 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5015

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
