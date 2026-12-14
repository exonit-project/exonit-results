# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 809,067 |
| planned total | 946,362 |
| computed share | 0.8549 |
| unstable | 464,296 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 611,945 | 147,649 |
| likely_fp | 196,650 | 196,650 |
| validated | 472 | 472 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 201,730 |
| gpu | 607,337 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5134

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
