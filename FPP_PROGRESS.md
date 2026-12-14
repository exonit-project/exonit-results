# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 803,933 |
| planned total | 946,362 |
| computed share | 0.8495 |
| unstable | 463,709 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 609,661 | 145,952 |
| likely_fp | 193,808 | 193,808 |
| validated | 464 | 464 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 200,642 |
| gpu | 603,291 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5019

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
