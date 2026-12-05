# Fong Chin Wai (Vivi) - MSc Data Science, U of Macau, ID: mc653748

## Portfolio overview
- Live site: https://fongchinwai-vivi.github.io/data-science-portfolio/
- Pages: 4 completed, three repositories:
  - [Do Visitor Arrivals, Hotel Occupancy and Bus Ridership Actually Move Together?](semester-project.html) — semester project, Class E Team 01
  - [Regression Analysis for Pricing Prediction](assignment01.html) — 6 notebooks
  - [Data Visualization Toolkit](assignment02.html) — Twelve notebooks (Pair 08)
  - [Is Macau's Transport Keeping Up With Its Visitors?](macau-transport.html) — preliminary project, Class E Team 01

## Projects at a glance
| # | Project | Question | Headline | Detail page |
|---|---------|----------|----------|-------------|
| 1 | Regression Analysis for Pricing Prediction | How accurately can price be predicted from features? | engine size vs price r = 0.872 | assignment01.html |
| 2 | Is Macau's Transport Keeping Up With Its Visitors? (preliminary) | Supply-demand ratio by district/hour | 1.577 Peninsula vs 0.507 Taipa & Cotai vs 2.988 Coloane | macau-transport.html |
| 3 | Data Visualization Toolkit | Which chart type answers which question? | 178/195 countries <3413 arrivals in 2013 | assignment02.html |
| 4 | Do Visitor Arrivals, Hotel Occupancy and Bus Ridership Actually Move Together? | Do the three series co-move, and does occupancy survive controlling for arrivals? | r = 0.759 arrivals vs ridership; H3 partial r = 0.179, p = 0.303 | semester-project.html |

## 1. Regression Analysis for Pricing Prediction — completed
- Repo: https://github.com/FongChinWai-Vivi/data-science-project
- Notebooks: https://github.com/FongChinWai-Vivi/data-science-project/tree/main/notebooks/assignment01
- Research: How accurately can market price (cars, laptops, houses) be predicted from features using linear regression? Datasets: data/auto.csv (UCI, 1985 models, 205 rows×26), data/housing.csv (Kaggle, King County, 21,613 rows, 2014-2015). Methods: Python/Jupyter, pandas/NumPy/SciPy, sklearn, Ridge with GridSearchCV. Metrics: R²/MSE. Limitation: 1985 models, one county, one year.
- Key findings: Engine size r=0.872; living-area sqft strongest numeric correlate; polynomial overfits, Ridge with GridSearchCV lifts R² and reduces MSE; mean imputation/dtype correction breaks coefficients.
- Figures: m03_scatter_engine_size_vs_price.png, m04_model_comparison_r2_mse.png, m05_gridsearch_alpha_tuning.png, m06_price_vs_sqft_correlations.png (assets/regression/)
- Reproduction: Clone repo → env → pip install -r requirements.txt → run from root: A1_Module01_Lab01_DataAcquisition.ipynb, A1_Module02_Wrangling.ipynb, A1_Module03_EDA.ipynb, A1_Module04_LinearRegression.ipynb, A1_Module05_LinearRegression_Ridge.ipynb, A1_Module06_FinalProj_HousePrice.ipynb. All in notebooks/assignment01/, inputs from data/.
- Contribution: Pipeline order, all cleaning decisions, model comparison that rejected polynomial, Ridge grid search, 1985 caveat.
- Status: completed.

## 2. Is Macau's Transport Keeping Up With Its Visitors? — completed (preliminary project)
- Repo: https://github.com/CISC7204-ClassE-Team01/Visualizing-the-Relationship-Between-Visitor-Arrivals-Hotel-Occupancy-and-Bus-Ridership-in-Macao
- Research: Does public transport supply match visitor demand (district/hour)? Datasets: visitor arrival (aggregate), hotel occupancy (tourism counts), public bus route/stop (infrastructure). Methods: pandas/GeoPandas/Folium/Matplotlib.
- Key findings: Supply-demand ratio 1.577 Peninsula vs 0.507 Taipa & Cotai vs 2.988 Coloane; peak demand ~16:00, departures ~08:00 (8h offset). Divergence clusters in districts/hours.
- Figures: fig1_supply_demand_match.png, fig2_district_event_shuttle.png (assets/project/)
- Limitation: proxy for capacity, not frequency/volume/crowding/waiting, only visitor demand.
- Reproduction: clone repo → deps → run from root in order listed in README.
- Contribution: Team member of Class E Team 01: data verification, zone/hour matching tables, two submitted figures, write-up.
- Note: this page is the preliminary study; the final semester project page is semester-project.html.
- Status: completed.

## 3. Data Visualization Toolkit — completed
- Repo: https://github.com/FongChinWai-Vivi/data-science-project
- Notebooks: https://github.com/FongChinWai-Vivi/data-science-project/tree/main/notebooks/assignment02
- Research: Which chart type answers which question? (line, area, histogram/box, scatter, waffle, wordcloud, choropleth) on Canada (195 countries, 1980-2013), airline (27k rows×110 cols, sampled 500 rows), automobile-sales (2112 rows×15), wildfire practice set.
- Datasets: Canada.csv (195 countries, 1980-2013), airline_data.csv (27k×110, sampled 500 rows, random_state=42), automobile-sales.csv (2112 rows×15), wildfire practice set. Methods: pandas/Seaborn/Plotly/Dash/Folium.
- Key findings: 178/195 countries <3413 arrivals in 2013; India (691,904), China (659,962), UK (551,500), Philippines (511,391), Pakistan (241,600); mean annual 120,571 (NA, Asia), 67,710 (Asia), 3,941 (Oceania); 99,137→257,537 arrivals; 22.4% recession, mean monthly sales 3,164.16 (peak 65,645), sales fall when unemployment >3%.
- Figures: a2_m02_top15_immigration_countries_1980_2013.png, a2_m02_total_immigration_trend_regression.png, a2_m05_automobile_sales_by_year.png (assets/assignment2/)
- Reproduction: Clone repo → install requirements.txt → run 12 notebooks in order from their module directories: module01_dataframes_and_line_plots (4), module02_plot_types (3), module03_waffle_wordcloud_folium (2), module04_plotly_dash (4), module05_final_project (1), module05_practice_wildfire (1).
- Contribution: Individual work (Pair 08) with Fong Hoi Lam (mc654953): reshape step, chart-family labs, Plotly→Dash progression (validated 2010 & 2019), final project.
- Status: completed.

## 4. Do Visitor Arrivals, Hotel Occupancy and Bus Ridership Actually Move Together? — semester project, submitted
- Detail page: https://fongchinwai-vivi.github.io/data-science-portfolio/semester-project.html
- Team repo: https://github.com/CISC7204-ClassE-Team01/Visualizing-the-Relationship-Between-Visitor-Arrivals-Hotel-Occupancy-and-Bus-Ridership-in-Macao
- Project repo (curated copy): https://github.com/FongChinWai-Vivi/data-science-project
- Course: CISC7204 Data Science and Data Visualization, Class E, 2026-2027 Semester 1. Team: Class E Team 01, six members. Submitted 5 December 2026.
- Research questions: RQ1 — over the 36 complete months January 2023 to December 2025, do monthly visitor arrivals, hotel occupancy and bus ridership move together, and does the occupancy-ridership association survive once arrival volume is controlled for? RQ2 — how does the intra-year pattern differ across the four seasons, and does the partial year 2026 follow the same shape?
- Datasets: visitor arrivals and hotel occupancy (DSEC), bus ridership and departures (DSAT), district-by-hour visitor head-count (MGTO Data+), 586 bus stops and 91 routes over 24 statistical districts (Government Data Open Platform). All public and aggregate, retrieved 4 November 2026; no personal records.
- Panels: monthly 45 rows (36 in the test window), quarterly 15 rows, district-by-hour 25,920 rows. Quality gate: 12 checks — 9 PASS, 3 INFO, 0 WARN, 0 FAIL.
- Methods: Python, pandas, SciPy (Pearson r with 95% CI, Fisher z, Williams test for dependent correlations), statsmodels (partial correlation), Plotly, Dash, Matplotlib. Build chain: 01_ingest.py → 02_clean_series.py → build_arrivals.py / build_hotel_tables.py → 03_panel_build.py → build_panels.py.
- Key findings: H1 supported, arrivals vs ridership r = 0.759, p < 0.001, 95% CI 0.57 to 0.87 (quarterly 0.917). H2a supported, arrivals vs occupancy r = 0.913, p < 0.001, 95% CI 0.84 to 0.95. H2b partially supported (occupancy rate 0.861 vs 0.891, p = 0.463; hotel guests 0.921 vs 0.694, p < 0.001). H3 not supported, partial r = 0.179, p = 0.303. 2025 arrivals 40,069,360, 1.7% above 2019; 2026 January to September 32,181,272, 8.5% above 2025; bus trips per arrival fell from 9.96 (2023Q1) to 5.56 (2025Q3); seasonal index peaks 128.97 in August and bottoms 88.41 in September, 2026 runs 27.84% above baseline with rank correlation 0.800; supply-demand ratio 1.573 Peninsula, 0.511 Taipa and Cotai, 2.940 Coloane; demand peaks 16:00, weekday departures peak 08:00; 00:00–05:59 carries 20.18% of head-count against 3.58% of departures; Cotai Reclamation Area takes 43.96% of district-hour observations.
- Figures: viz_fig02a_rq1_coupling.png, viz_fig_h1_correlation_matrix.png, fig2_zone_mismatch.png, fig3_hourly_profile.png, fig8_seasonality.png, viz_fig12_dashboard_preview.png (assets/semester-project/images/). 24 figures in the submitted report.
- Deliverables: 44-page report, 24 figures, 19 tables, 15 references; M3 pipeline notebook (83 cells, 40 code) and Visualisation notebook (38 cells, 21 code); dashboard with 6 KPI cards and 16 linked charts plus an offline HTML build and a 24-district interactive map; individual storytelling video, 13 min 38 s.
- Limitations: three different measurement systems; 36-month window; 2026 is a nine-month partial year used out of sample only; hourly departures estimated from schedules rather than observed; occupancy averaged across hotels without room weighting; linear-association assumption and dependence on published district boundaries.
- Reproduction: clone the team repo → pip install -r requirements.txt → python scripts/data_cleaning/run_all.py → python scripts/build_panels.py → run notebooks/cisc7204_pipeline_M3.ipynb, then notebooks/CISC7204_ClassE_Team01_Visualization.ipynb (order not interchangeable; headless via jupyter nbconvert). The three panels are also committed in data-science-project under data/semester_project/, so H1 and H2 can be recomputed with pandas alone.
- Contribution: M3 lead — pipeline and integration, 24-district map layer, district-by-hour demand grid, dashboard, twelve-check quality review, individual storytelling video.
- Status: submitted for grading, 5 December 2026.

## AI assistance disclosure
Only DeepSeek inside Google Chrome browser used for polishing/reformatting. All numbers/charts/conclusions from running these notebooks myself.

## Feedback
Earlier single-page version reviewed by Fong Hio Lam (mc654953), classmate in CISC7204 Class E and Pair 08 partner. 4 changes applied:
1. Every project states explicit limitation.
2. Regression case names specific evidence (engine-size scatter r=0.872, model comparison, grid-search chart).
3. Links point to maintained home of each project.
4. AI disclosure states tool used.
Changes commit 1c472fd. Full review log in FEEDBACK.md. Planned: add dashboard case, replace mean imputation with median/model-based, add 1 line per project on chart type rejected.

## Contact
Email: mc65374@um.edu.mo
GitHub: https://github.com/FongChinWai-Vivi
Portfolio: https://fongchinwai-vivi.github.io/data-science-portfolio/
Project site: https://fongchinwai-vivi.github.io/data-science-project/
Location: Macau SAR, China

*CISC7204 Data Science Practice (2026-1), Practice 9 — Build Your Data Science Portfolio. Hosted with GitHub Pages.*
