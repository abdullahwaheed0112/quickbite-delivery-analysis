# QuickBite delivery analysis: three budget proposals tested against 192,608 orders

**None of the three proposals is supported by the data; two cheaper actions are.**

| | |
|---|---|
| **Problem** | Leadership wants to triple promo spending, hire 30% more riders in one city and declare an app release a success. |
| **Solution** | Fixed eight data-quality faults, compared like with like inside each city, traced failures to app builds and wrote a two-page board memo. |
| **Result** | **Promo orders rate lower within every city (a Simpson's paradox); Lahore's delays come from distance; one Android release raised cancellations from 3.4% to 9.5%.** Recommended fatigue-aware dispatch and staged releases. |
| **My role** | Individual course assignment (Data Analysis and Visualization); case-study company and course data. |

![Promo ratings reverse within every city](q1_figures/memo_1_promo_simpson.png)

## Problem

A leadership team wants to spend money on discounts and riders and to declare an app release successful. Before that, someone has to check whether the raw export supports those conclusions, after cleaning it.

## Data

| File | Rows | Columns | Content |
|---|---|---|---|
| `data/orders.csv` | 194,341 (192,608 after removing 1,733 exact duplicates) | 19 | one row per order, 1 Jul 2025 to 30 Jun 2026 |
| `data/restaurants.csv` | 920 | 5 | restaurant lookup |
| `data/riders.csv` | 1,205 | 5 | rider lookup |
| `data/weather_daily.csv` | 1,460 | 6 | daily weather per city |

Source: dataset supplied with the course assignment. No licence is stated for it.

Eight data-quality faults were found and fixed, each logged with the rule, the action and the rows affected in [`q1_cleaning_log.csv`](q1_cleaning_log.csv). Examples: 1,000 order values recorded in paisa instead of rupees, 8,358 Karachi timestamps exported in UTC, and 3,353 ratings stored as 0 meaning "no rating". The paisa error alone would have overstated the average basket value by 51%.

Part 2 uses **simulated** load-shedding data for nine grid areas, generated in the notebook with a fixed seed. No real figures are used.

## Method

- Audit and clean: key uniqueness, categorical spellings, sentinel values, unit and timezone errors, referential integrity.
- Distributions, time patterns and change points, including the app release.
- Confounding: compare promo and non-promo ratings within each city (Simpson's paradox).
- Operations: delivery time against distance, rider load, weather and fog, order position in a rider's day.
- Critique misleading charts, then write a two-page board memo ([`q1_memo.pdf`](q1_memo.pdf)).
- Part 2: choose chart types by attribute type, fix colour scales, test for colour-vision deficiency and contrast, and rebuild the dashboard.

## Results

| Proposal | Verdict | Evidence |
|---|---|---|
| "Discounts make customers happier" | Contradicted | Nationally promo orders rate higher (4.12 vs 3.95), but within each of the four cities they rate 0.10 to 0.13 stars lower; city-adjusted gap -0.11 (95% CI -0.12 to -0.10) |
| "Hire 30% more riders in Lahore" | Contradicted | Lahore's longer deliveries come from distance (5.7 km vs 4.0-4.8 km); it is 5.7 min early against promises, with a similar on-time rate (77.6%) and rider speed |
| "The v5.0 release was a success" | Contradicted | Android v5.0.0 cancelled 9.5% of orders against a 3.4% baseline from 10 April to 13 May, mostly failed payments; whether the new design is better cannot be answered from this data |

![Cancellation rate by app build](q1_figures/memo_6_app_release.png)

![Lateness by order position in a rider's day](q1_figures/memo_3_fatigue.png)

### Part 2: rebuilt dashboard (simulated data)

![Rebuilt load-shedding dashboard](q2_figures/F_dashboard.png)

## Recommendations

1. **Fatigue-aware dispatch.** Lateness is flat for a rider's first six orders of a day, then each further order adds 1.5 minutes (95% CI 1.48 to 1.52). After the sixth order, prefer a fresher rider nearby. Pilot it in one city first.
2. **Staged releases with daily alarms**, plus forecast-triggered rider standby on fog and heavy-rain days, which is cheaper than year-round hiring.
3. **Run a randomised promo test** before changing the promo budget, because observational data cannot show what discounts cause.

## Limitations

- Everything is observational; the fatigue effect survives time-of-day controls but still needs a pilot.
- No costs, margins or customer histories, so profit cannot be estimated.
- Ratings are self-selected: 76% of delivered orders are rated, and only 33% of very late ones.
- Some evidence is thin (only four city-days had more than 45 mm of rain), and iftar times were approximated.
- Possible next steps: the randomised promo test, and a model of lateness that accounts for batching and routes.

## Run it

Tested with Python 3.15 on Windows 11.

```powershell
git clone https://github.com/abdullahwaheed0112/quickbite-delivery-analysis.git
cd quickbite-delivery-analysis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace q1_analysis.ipynb q2_chart_clinic.ipynb
```

Run from the repository folder; all paths are relative. Running the notebooks rewrites the figures, `q1_cleaning_log.csv` and `q2_data/`. Both ran top to bottom in about 4 minutes on a laptop (161 s and 54 s).

## Project structure

```
q1_analysis.ipynb        audit, cleaning, analysis, chart critique, memo figures
q1_memo.pdf              two-page board memo
q1_cleaning_log.csv      every cleaning rule and the rows it changed
q1_figures/              figures used in the memo
q2_chart_clinic.ipynb    dashboard critique and rebuild
chart_clinic_helpers.py  helper module supplied with the assignment
q2_data/, q2_figures/    simulated data and the dashboards
data/                    the four input files
LICENSE                    MIT, code only
```

## Tech stack

Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, seaborn, Plotly, Jupyter.

## My role and contact

Individual assignment: the analysis, charts and memo are mine. The data for part 1 and `chart_clinic_helpers.py` were supplied with the course. My code is under the [MIT licence](LICENSE); it does not cover the course data or `chart_clinic_helpers.py`. Contact: [github.com/abdullahwaheed0112](https://github.com/abdullahwaheed0112).
