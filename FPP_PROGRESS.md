# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 594,770 |
| planned total | 946,362 |
| computed share | 0.6285 |
| unstable | 397,742 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 487,099 | 89,357 |
| likely_fp | 107,387 | 107,387 |
| validated | 284 | 284 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 138,598 |
| gpu | 456,172 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5005

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
