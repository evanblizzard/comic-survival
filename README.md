# Comic Series Survival

How long do Marvel and DC ongoing series last, and what are the odds
a new one gets past issue #12? A survival analysis of series launched
since 2000.

**Site:** https://evanblizzard.github.io/comic-survival

**Result:** on series launched from 2018 to 2024, 67% of those rated "safer"
at launch got past #12, compared with 34% of those rated "riskier".

## Data
Data from the [Grand Comics Database](https://www.comics.org), licensed
under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
The database isn't included here. Download the SQLite version from
comics.org/download (free account) and put it in this folder.

## Method notes
- If a book is renamed but its numbering continues, it counts as one series.
- Series still running are treated as "not ended yet".
- Annuals, reprints and book-length volumes are removed.