# ⚽ Decoding the Beautiful Game: Historical Trends of Europe's Football Leagues

![Python](https://img.shields.io/badge/python-pandas%20%7C%20scikit--learn-blue)
![Scraping](https://img.shields.io/badge/data-web%20scraping%20(BeautifulSoup)-orange)
![ML](https://img.shields.io/badge/ML-Regression%20%7C%20K--Means%20%7C%20Random%20Forest-green)

**[📝 Medium case study](https://medium.com/ai-in-plain-english/decoding-the-beautiful-game-a-deep-dive-into-the-historical-trends-of-europes-football-leagues-c59cc3274343)** · **[🌐 Portfolio](https://alijrizvi.github.io)**

All-time first-division tables for **six European leagues** (England, Spain, Italy, Germany, France, Portugal), scraped, cleaned and analyzed to answer an old pub argument with data: *who are really the greatest clubs, once you account for how long they've been in the top flight?*

---

## 1. The Business Problem

All-time tables reward **longevity**: a club with 100 seasons will out-point a stronger club with 40. Clubs, analysts and broadcasters comparing historical strength need:

1. A **fair, per-game measure** of performance across eras and leagues,
2. **Tiers** of clubs (elite, established, yo-yo) for benchmarking,
3. A way to **classify** a club into a tier from its numbers.

## 2. What It Does (30 seconds)

1. **Scrapes** all-time tables for six leagues from worldfootball.net.
2. **Engineers per-game features**: points (PPG), wins (WPG), draws (DPG), losses (LPG), goals scored (GSPG) and conceded (GCPG).
3. **Explores** with heatmaps, pair plots, regression plots and league comparisons.
4. **Models**: multiple regression, K-Means tiers, and a Random Forest that classifies clubs into tiers.

Think of it like **batting average vs total hits** in baseball: total hits favour long careers; the average tells you who was actually better at the plate.

---

## 3. Methodology: Toolkit

| Technique | Where it's used | Why it matters |
|---|---|---|
| **Web scraping (requests + BeautifulSoup)** | `prelim_data_collection_and_management.ipynb` | Builds the dataset from public all-time tables. |
| **Cleaning + per-game feature engineering** | both notebooks | Removes the longevity bias (PPG, WPG, DPG, LPG, GSPG, GCPG). |
| **EDA: heatmap, pair plot, regression plots** | `combined_project_final_notebook.ipynb` | Which features move together (`combined_features_corr_heatmap.png`). |
| **Pivot tables** | same | League-by-league comparisons (`ppg_by_country_bar_graph.png`). |
| **Multiple linear regression + cross-validation** | same | Relates PPG to the other per-game features. |
| **K-Means clustering** | same | Groups clubs into performance tiers (`kmeans_cluster_plot_ppg_position.png`). |
| **Random Forest classifier** | same | Predicts a club's tier and its probability of belonging to each tier (`random_forest_model_evaluation_results.png`). |

## 4. Key Findings

- **Per-game ranking reshuffles the all-time table.** Some clubs that top raw points totals drop once matches played are equalized, and the article walks through the English example.
- **Tiers make comparison easy.** K-Means groups clubs by PPG into tiers, and the Random Forest gives each club its probability of belonging to each tier.
- **Leagues can be compared directly** once everything is per game (see the PPG-by-country chart).

---

## 5. Workflow

```text
worldfootball.net all-time tables (6 leagues)
        │
        ▼  prelim_data_collection_and_management   scrape ▶ clean ▶ combine ▶ save
        ▼  combined_project_final_notebook        per-game features ▶ EDA ▶ pivots
        │                                          ▶ multiple regression ▶ K-Means tiers ▶ Random Forest
        ▼
charts (*.png) + tier classification per club
```

---

## 6. Repository Structure

```text
complete_football_leagues_analysis/
├── prelim_data_collection_and_management.ipynb   # 1. scraping, cleaning, first models
├── combined_project_final_notebook.ipynb         # 2. final analysis: EDA, regression, K-Means, RF
├── combined_features_corr_heatmap.png            # feature correlations
├── ppg_by_country_bar_graph.png                  # PPG by league
├── regplot_wpg_expmaxpoints.png                  # wins per game vs points
├── kmeans_cluster_plot_ppg_position.png          # tiers
└── random_forest_model_evaluation_results.png    # classifier results
```

**Study tip:** two notebooks, *collect* and *analyze*, is the simplest useful split. Re-running analysis never re-scrapes the web.

---

## 7. Quick Start

```bash
git clone https://github.com/alijrizvi/complete_football_leagues_analysis.git
cd complete_football_leagues_analysis
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn requests beautifulsoup4 jupyter
jupyter notebook
```

## 8. Limitations

- **The regression's R² of 99.5% is expected, not a discovery:** PPG is arithmetically 3 × WPG + DPG, so those features nearly define the target. The value of the project is in the per-game rankings and the tiers.
- All-time tables mix eras (2 vs 3 points for a win, league sizes), which per-game metrics only partly normalize.
- Scraped pages can change; save a dated copy of the raw tables for reproducibility.

---

*Built by [Ali Jazib Rizvi](https://alijrizvi.github.io) · [LinkedIn](https://www.linkedin.com/in/ali-jazib-rizvi) · [Medium](https://medium.com/@alijrizvi). Originally published May 29, 2025.*
