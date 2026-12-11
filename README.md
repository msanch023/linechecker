# NBA Player Points Line Checker

A small Flask API that estimates how many points each player on an NBA team will score in the next game, using current team and player scoring stats scraped from TeamRankings.com.

## At a glance

- **Goal:** Give a quick, data-based estimate of player point totals to compare against posted lines.
- **Data:** Live team points per game, opponent points per game and player points tables from [TeamRankings.com](https://www.teamrankings.com/nba/), read with `pandas.read_html`.
- **Approach:** For each player, take their share of the team's scoring (season average, last 3 games and home or away average) and apply it to the matching points allowed figures.
- **Tools:** Python, pandas, requests, Flask.

## How it works

| File | What it does |
|---|---|
| `stats.py` | Scrapes the team and player scoring tables |
| `line.py` | `pred_line(team_name, location)` returns a projected points value for each player |
| `main.py` | Flask app with a `/predict` endpoint |

## Run it locally

```bash
pip install -r requirements.txt
python main.py
```

Then send a request:

```bash
curl -X POST http://localhost:8080/predict \
  -H "Content-Type: application/json" \
  -d '{"team_name": "san antonio", "location": "Away"}'
```

## Limitations and next steps

- The points allowed figures are looked up for the same team that is passed in, so the next opponent isn't taken into account yet. Adding an `opponent` input would make the estimate matchup specific.
- The numbers depend on the current layout of TeamRankings.com tables and the current season's column name.
