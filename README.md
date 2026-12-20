# What India Eats: Diet and Health Visual Analysis

A data visualisation and storytelling project about vegetarian and non-vegetarian diet patterns across India, with ten explanatory charts and an interactive HTML dashboard. Statistical tests check whether a visible difference is real before it is called a finding.

I built this project for the Data Visualisation and Communication module of my MSc in Data Science, AI & Digital Business at GISMA University of Applied Sciences, Germany.

Interactive dashboard: https://anandborkaraero20-cpu.github.io/India-diet-health-dashboard/

Full report with all charts: https://anandborkaraero20-cpu.github.io/India-diet-health-dashboard/india_diet_analysis.html

## Data

| File | What it holds | Size |
|---|---|---|
| `food_impact_India.csv` | Individual records: age, gender, region, diet type, BMI, calories, disease, exercise level, health score | 17,686 rows |
| `India_diet_statewise.csv` | State-level vegetarian and non-vegetarian share, gender split, average BMI, region, coastal flag | 30 states |

Both files appear to come from a public Kaggle dataset, but I did not record the exact link.

An important note on data quality. While checking the data (section 4.3 of the notebook), I found that the individual file behaves like synthetic, randomly generated data: BMI, calories, age and health score have correlations below 0.02, the health score averages about 50 in every group, and every region shows the same diet mix (about 54% vegetarian), while the state file ranges from 12% to 75%. So the health results here should not be read as real public health evidence. The value of this project is the visual design and the honest testing of claims.

## The ten charts

1. Dietary map of India (interactive bubble map and sorted state bars)
2. Gender gap in non-vegetarian eating by state (grouped and back-to-back bars)
3. Diet mix by region
4. Health score distributions by diet, exercise level and gender (interactive violins with a gender dropdown)
5. Disease burden by diet type, with a chi-square test
6. Health score and BMI by diet and exercise level (heatmaps on a fixed full scale)
7. Age distribution by diet (density curves and stacked bars)
8. Coastal vs inland states, with a Pearson correlation
9. Vegetarian share by region and coastal access
10. Health score by age group and diet, with 95% confidence bands

All charts use one colour code (green = vegetarian, orange = non-vegetarian, blue = vegan) and follow Gestalt principles: proximity, similarity, continuity, figure and ground, and no chart junk.

## What the data shows

- North and West states are mostly vegetarian, and the Northeast and coastal states mostly non-vegetarian (12% to 75% vegetarian by state).
- Men eat more non-vegetarian food than women in all 30 states. The gap is exactly 10 points in 28 states, which suggests rounded estimates.
- Health score barely differs by diet type (50.5 to 52.2, ANOVA p = 0.25) or by exercise level (ANOVA p = 0.53).
- Disease shares are almost the same for every diet (chi-square p = 0.43).
- Across states, non-vegetarian share and average BMI are negatively correlated (r = -0.69), but the BMI range is narrow (22 to 26) and this is a state-level pattern only.

## Dashboard

`index.html` is a standalone dashboard with KPI cards (30 states, 17,686 records, average health score 50.7) and four linked interactive Plotly views: state diet split, gender gap, health score by diet and exercise, and disease burden by diet.

## How to run

```bash
git clone https://github.com/anandborkaraero20-cpu/India-diet-health-dashboard.git
cd India-diet-health-dashboard
pip install -r requirements.txt
jupyter notebook india_diet_analysis.ipynb
```

## Files

- `india_diet_analysis.ipynb`: the notebook with outputs
- `india_diet_analysis.html`: the same report as a web page
- `index.html`: the interactive dashboard
- `food_impact_India.csv`, `India_diet_statewise.csv`: the data
- `requirements.txt`: Python packages

## What I would do next

Repeat the analysis with real survey data such as the National Family Health Survey (NFHS-5), add income and urban or rural status, and link individual records to their state. The charts and dashboard would work unchanged.

## Author

Anand Surendra Borkar, [GitHub](https://github.com/anandborkaraero20-cpu), [LinkedIn](https://www.linkedin.com/in/anand-borkar-19567472)
