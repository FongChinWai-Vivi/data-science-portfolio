<!-- Data Science Portfolio — Fong Chin Wai (Vivi) -->

# Fong Chin Wai (Vivi)

MSc Data Science, University of Macau — Student ID: mc653748

Data science enthusiast working with Python to turn raw data into clean,
reproducible analyses and clear visualizations.

## Technical Skills

- **Programming:** Python, SQL
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Plotly, Dash, Folium
- **Machine Learning:** Scikit-learn (linear and Ridge regression, cross-validation, model evaluation)
- **Tools & Workflow:** Jupyter Notebook, Git, GitHub, GitHub Pages

## Projects

### 1. Regression Analysis for Pricing Prediction — *completed*

[data-science-project repository](https://github.com/FongChinWai-Vivi/data-science-project)

**Research question:** How accurately can the market price of a product or property
(used cars, laptops and houses) be predicted from its features using regression models?

**Methods:** Six module notebooks covering data acquisition, wrangling, exploratory
analysis, linear regression, cross-validation with Ridge regularization, and a final
house-price project. Cleaning used mean imputation and feature binning; modelling used
simple, multiple and polynomial regression, `cross_val_score` for stability, and
`Ridge` with `GridSearchCV` for the penalty term. All metrics (R², MSE) are reported on
held-out data.

![Engine size vs price](assets/regression/images/m03_scatter_engine_size_vs_price.png)

*Engine size is the strongest single predictor of automobile price in the 1985 data
(r = 0.872), with horsepower close behind.*

**Findings:** Engine size and horsepower dominate automobile price, while living-area
square footage dominates house price across the 21,613 King County sales. Ridge regression
with a grid-searched alpha lifts the test-set R² and stabilizes MSE compared with plain
polynomial regression, which overfits.

![Model comparison R2 and MSE](assets/regression/images/m04_model_comparison_r2_mse.png)

*Simple, multiple and polynomial regression compared on R² and MSE.*

![Grid search alpha tuning](assets/regression/images/m05_gridsearch_alpha_tuning.png)

*Grid search over alpha selects the Ridge penalty that performs best on held-out data.*

**Limitation:** The automobile data is from 1985 and the housing data covers one county
over roughly one year. The workflow transfers to other markets; the absolute price levels
and feature effects do not.

**Status:** completed

---

### 2. Is Macau's Transport Keeping Up With Its Visitors? — *completed*

[Macau transport and visitor arrivals repository](https://github.com/CISC7204-ClassE-Team01/Visualizing-the-Relationship-Between-Visitor-Arrivals-Hotel-Occupancy-and-Bus-Ridership-in-Macao)

**Research question:** Does Macau's public transport network supply match the demand
created by its visitor arrivals, both across districts and across the hours of the day?

**Methods:** Visitor arrival and bus route/stop datasets were cleaned and joined, transport
supply was measured as stop and route coverage per district, demand was derived from
visitor volume and hourly arrival patterns, and supply was compared against demand at both
district and hour-of-day resolution.

![Bus stop supply and demand](assets/project/images/fig1_supply_demand_match.png)

*586 bus stops mapped by service coverage: the Macau Peninsula carries the densest
network, followed by Cotai.*

![District demand vs supply](assets/project/images/fig2_district_event_shuttle.png)

*Supply–demand ratio by district.*

**Findings:** Supply and demand are unevenly matched. The Macau Peninsula shows a
supply–demand ratio of 1.577, Taipa and Cotai fall to 0.507, and Coloane reaches 2.988 —
the highest ratio in the territory. Visitor demand peaks around 16:00, while departures
peak at 08:00, so the pressure on the network is concentrated in specific districts at
specific hours rather than spread evenly.

**Limitation:** The ratio uses observed stop and route coverage as a proxy for capacity;
it does not model actual bus frequency, crowding or waiting time, so a district that looks
well supplied may still be congested at peak hours.

**Status:** completed

---

### 3. Data Visualization Toolkit — *completed*

[Assignment 02 notebooks](https://github.com/FongChinWai-Vivi/data-science-project/tree/main/notebooks/assignment02) · [original Assignment 02 repository](https://github.com/FongChinWai-Vivi/CISC7204-MC653748-2026GitHub)

**Research question:** Which chart type communicates which question, and how does
interactivity change what a reader can ask of the data?

**Methods:** Twelve notebooks built on a single immigration dataset (195 countries,
1980–2013) so each new chart family is compared on the same data: line and area charts,
histograms with explicit bins, horizontal and grouped bars, pie charts, box plots, scatter
and bubble plots, waffle charts, word clouds, Folium marker clusters and choropleths.
The work then moves to interactive Plotly and Dash dashboards on airline, automobile and
wildfire data. Media and interactive maps are exported as figures, since Folium maps and
Dash apps do not render to static images.

![Top 15 immigration source countries](assets/assignment2/images/a2_m02_top15_immigration_countries_1980_2013.png)

*Top 15 source countries by total intake, 1980–2013.*

![Total immigration trend with regression line](assets/assignment2/images/a2_m02_total_immigration_trend_regression.png)

*Annual total immigration with a fitted linear trend.*

![Automobile sales by year with recession windows](assets/assignment2/images/a2_m05_automobile_sales_by_year.png)

*Automobile sales by year, with recession windows marked.*

**Findings:** Long-run immigration is highly concentrated — India (691,904), China
(659,962), the United Kingdom (551,500), the Philippines (511,391) and Pakistan (241,600)
account for the top five totals, and 178 of 195 countries sent fewer than 3,413 people in
2013. Annual totals rose from 99,137 in 1980 to 257,537 in 2013 with substantial
year-to-year swings; a linear fit extrapolated 291,310 for 2015 against an actual 271,845,
an error of about 7%. In the automobile dashboard, recession periods make up 22.4% of
records and sales drop sharply once unemployment passes 3%. In the wildfire data,
vegetation-fire pixels concentrate in the Northern Territory (34.13%) and Western
Australia (32.37%), followed by Queensland (22.12%).

**Limitation:** The immigration series is a single receiving country, so the concentration
result is specific to Canada and is not a global migration statement. Linear extrapolation
fits the noisy annual series only approximately, as the 7% 2015 error shows, and Folium or
Dash output cannot be captured as a static figure inside a notebook.

**Status:** completed

---

## AI assistance disclosure

仅使用 Google Chrome 浏览器中的 DeepSeek，用于措辞润色、重构重复绘图代码与解释报错，所有数字、图表与结论均由本人运行本仓库 notebook 得到，未使用其他生成式 AI 工具

Only DeepSeek inside the Google Chrome browser was used, for wording polish, for
refactoring repeated plotting code and for explaining error messages. Every number, chart
and conclusion shown here was produced by running these notebooks myself, and no other
generative AI tool was used.

## Feedback and improvement

Review feedback on this portfolio asked for three changes, all of which are now in place:
every case states an explicit limitation, the regression case names the specific evidence
behind its claims rather than describing an improvement in general terms, and each case
links to the repository that contains its notebooks and figures.
The changes are in commit `1c472fd` (Present the portfolio as three cases and correct the semester project link). The full review log, including what the reviewer could and could not identify, is in [FEEDBACK.md](./FEEDBACK.md).

Planned improvements: add a fourth case built on a deployed multi-page dashboard, replace
mean imputation with median or model-based imputation in the regression pipeline, and add
a short note to each case explaining which chart type was rejected and why.

---

*Hosted with GitHub Pages. Built for CISC7204 Practice 9 (Build Your Data Science Portfolio).*
