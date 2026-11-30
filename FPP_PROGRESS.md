# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 494,047 |
| planned total | 946,362 |
| computed share | 0.5220 |
| unstable | 353,801 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 419,063 | 65,262 |
| likely_fp | 74,771 | 74,771 |
| validated | 213 | 213 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 109,351 |
| gpu | 384,696 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5034

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
