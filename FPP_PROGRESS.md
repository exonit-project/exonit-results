# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 621,175 |
| planned total | 946,362 |
| computed share | 0.6564 |
| unstable | 408,171 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 504,233 | 96,062 |
| likely_fp | 116,644 | 116,644 |
| validated | 298 | 298 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 146,568 |
| gpu | 474,607 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5099

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
