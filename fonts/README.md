# Fonts for print exports (ADR 0029)

Static TrueType (.ttf) files, embedded into PDF and PNG exports by `pdf-lib` + `@pdf-lib/fontkit`. Both families are licensed under the SIL Open Font License 1.1 (full text next to the fonts).

| File | Family | Weight |
|---|---|---|
| `Fraunces-SemiBold.ttf` | Fraunces | 600 |
| `Fraunces-Bold.ttf` | Fraunces | 700 |
| `Inter-Regular.ttf` | Inter | 400 |
| `Inter-Medium.ttf` | Inter | 500 |
| `Inter-SemiBold.ttf` | Inter | 600 |

## Source

Static instances from the npm packages `@expo-google-fonts/fraunces@0.4.3` and `@expo-google-fonts/inter@0.4.3` (Google Fonts builds; used only to fetch the files, not a dependency).
Upstream projects: Inter https://github.com/rsms/inter, Fraunces https://github.com/undercasetype/Fraunces.

## Licenses

- `OFL-Inter.txt`: Copyright 2020 The Inter Project Authors (https://github.com/rsms/inter), SIL OFL 1.1.
- `OFL-Fraunces.txt`: Copyright 2018 The Fraunces Project Authors (https://github.com/undercasetype/Fraunces), SIL OFL 1.1.
