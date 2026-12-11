# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 751,875 |
| planned total | 946,362 |
| computed share | 0.7945 |
| unstable | 450,520 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 581,712 | 131,192 |
| likely_fp | 169,742 | 169,742 |
| validated | 421 | 421 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 184,929 |
| gpu | 566,946 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5377

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
