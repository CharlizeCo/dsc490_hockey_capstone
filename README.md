# DSC 490 Hockey Capstone
## PWHL vs NHL — What Predicts Winning in Women's Professional Hockey?

An independent study analyzing Professional Women's Hockey League (PWHL) game data,
with the National Hockey League (NHL) included as a reference benchmark. The project
asks whether the factors that predict winning in the PWHL match those in the NHL,
and whether publicly available hockey analytics — developed largely on men's
professional data — transfer to the women's game.

## Motivation

Women's hockey has grown rapidly, but it remains one of the least analyzed sports in
sports analytics. Most public hockey analytics research focuses on the NHL. This
project uses the `sportsdataverse` Python package to pull PWHL and NHL data into a
single environment and compare what drives success in each league.

## Data

- **Source:** [`sportsdataverse`](https://github.com/sportsdataverse/sportsdataverse-py),
  the Python library for the SportsDataverse project.
- **PWHL:** game info, team boxscores, scoring summaries, and schedules (2024–2026
  seasons), via the HockeyTech/LeagueStat feed.
- **NHL:** game info and team boxscores, loaded for comparison.
- **Schedules:** PWHL schedule parquet files from the
  `sportsdataverse-data` GitHub releases (the `load_pwhl_schedules` loader was
  bypassed due to an upstream error; see notebook for the direct URL approach).

## What the notebook does

1. Loads PWHL and NHL season tables and converts polars frames to pandas.
2. Cleans columns and parses game dates (PWHL seasons span October–June, so the
   parser assigns the correct calendar year to each date).
3. Builds a team-game table with pre-game features:
   - rolling 5-game goals and shots (shifted so the current game is excluded),
   - days of rest and a back-to-back indicator,
   - rolling count of distinct scorers,
   - home/away indicator.
4. Trains classification models (logistic regression, random forest, XGBoost) to
   predict whether a team wins a given game, and compares against a majority-class
   baseline.
5. Produces exploratory visualizations: goalie save percentage vs. goals against
   average, primary-assist leaders, win rate by rest days and home/away, and
   recent-form vs. win rate.

## Repository contents
- dsc490_hockey_capstone.ipynb # main analysis notebook
- requirements.txt # Python dependencies
- README.md
