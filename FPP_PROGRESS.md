# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 443,903 |
| planned total | 946,362 |
| computed share | 0.4691 |
| unstable | 327,927 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 382,451 | 54,524 |
| likely_fp | 61,273 | 61,273 |
| validated | 179 | 179 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 94,161 |
| gpu | 349,742 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5546

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
