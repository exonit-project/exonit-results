# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 812,699 |
| planned total | 946,362 |
| computed share | 0.8588 |
| unstable | 464,831 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 613,714 | 148,883 |
| likely_fp | 198,505 | 198,505 |
| validated | 480 | 480 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 202,511 |
| gpu | 610,188 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +1

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
