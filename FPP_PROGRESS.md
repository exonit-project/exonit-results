# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 699,141 |
| planned total | 946,362 |
| computed share | 0.7388 |
| unstable | 435,146 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 551,716 | 116,570 |
| likely_fp | 147,055 | 147,055 |
| validated | 370 | 370 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 169,290 |
| gpu | 529,851 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5117

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
