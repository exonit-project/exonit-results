# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 647,018 |
| planned total | 946,362 |
| computed share | 0.6837 |
| unstable | 417,811 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 520,434 | 102,623 |
| likely_fp | 126,267 | 126,267 |
| validated | 317 | 317 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 154,192 |
| gpu | 492,826 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5066

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
