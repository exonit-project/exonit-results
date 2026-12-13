# FPP progress

FPP values computed with the current engine, one per candidate signal; a candidate signal is a periodic dip found by the search, most are not planets.

| item | value |
| --- | ---: |
| computed | 778,194 |
| planned total | 946,362 |
| computed share | 0.8223 |
| unstable | 457,384 |
| imported in force | 218,514 |
| imported synthetic aperture | 1 |
| invalid only | 0 |

## By verdict

| verdict | computed | stable |
| --- | ---: | ---: |
| candidate | 596,049 | 138,665 |
| likely_fp | 181,705 | 181,705 |
| validated | 440 | 440 |

## By device kind

| device kind | computed |
| --- | ---: |
| cpu | 192,786 |
| gpu | 585,408 |

**Unstable**: the Monte-Carlo estimate rests on too few effective samples of its dominant scenario: the value can change if recomputed, and such a result is never reported above 'candidate'.

since the previous publication: +5224

What is not being recomputed is listed in `FPP_NOT_RECOMPUTED.md`.

Detailed values are published for the strong candidates only (`candidates/strong_candidates.csv`).
