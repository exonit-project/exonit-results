# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 455,288 |
| planned total | 946,362 |
| computed share | 0.4811 |
| unstable | 333,839 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 390,742 | 56,903 |
| likely_fp | 64,359 | 64,359 |
| validated | 187 | 187 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 97,717 |
| gpu | 357,571 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5949

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
