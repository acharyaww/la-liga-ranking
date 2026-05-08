# La Liga Ranking

End-of-season team ranking for the **2020–21** La Liga based on 760 match records (38 matches × 20 teams). The dataset includes Huesca, Valladolid, and Eibar — all three relegated at the end of 2020–21 — confirming the season.

## Approach

For each match, results are encoded as:
- Win → 1
- Draw → 0.5
- Loss → 0

The match list is pivoted into a team-vs-team matrix (rows = team, columns = opponent), then the row mean gives each team's average per-opponent performance. Teams are ranked by that score.

## Result (top 5)

| Rank | Team        | Score    |
|-----:|-------------|---------:|
| 1    | Ath Madrid  | 1.579    |
| 2    | Real Madrid | 1.553    |
| 3    | Barcelona   | 1.447    |
| 4    | Sevilla     | 1.395    |
| 5    | Sociedad    | 1.184    |

Full ranking in the notebook.

## Files

- `la_liga_ranking.ipynb` — full analysis (notebook, runs top to bottom)
- `Laliga_2022_data.csv` — raw match results (Team, Opponent, Goals_For, Goals_against)

## How to run

```bash
pip install pandas numpy jupyter
jupyter notebook la_liga_ranking.ipynb
```

## Notes

Team project. The simple averaging method here is the baseline; the original project brief considered an eigenvector-based ranking (Perron–Frobenius / power-iteration on the win matrix) as a comparison, which would assign more weight to wins against strong opponents. This notebook contains the averaging baseline.
