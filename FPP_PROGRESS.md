# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 510,742 |
| planned total | 946,362 |
| computed share | 0.5397 |
| unstable | 361,593 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 430,668 | 69,075 |
| likely_fp | 79,853 | 79,853 |
| validated | 221 | 221 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 113,800 |
| gpu | 396,942 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5378

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
