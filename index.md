# Fong Chin Wai (Vivi)
MSc Data Science, University of Macau — Student ID: mc653748

Data science portfolio for **CISC7204 Data Science Practice (2026-1)**, Practice 9. Three projects, each with its own page on the site:

- [Regression Analysis for Pricing Prediction](assignment01.html) — six notebooks, individual work
- [Is Macau's Transport Keeping Up With Its Visitors?](macau-transport.html) — Class E Team 01
- [Data Visualization Toolkit](assignment02.html) — twelve notebooks, individual work submitted as Pair 08

Live site: https://fongchinwai-vivi.github.io/data-science-portfolio/

---

## About

I am **Fong Chin Wai (Vivi)**, a master's student in the **Master's Degree Programme in Data Science** at the **University of Macau**, based at the **Institute of Artificial Intelligence and Brain Sciences**, with a specialization in **Artificial Intelligence Applications** (Student ID mc653748). I live and study in Macau.

Before the master's programme I completed a **Bachelor of Science in Computer Science at the University of Macau**, within the **Honours College**. That background left me with two habits that show up in every project below: I read code and data formats before trusting a summary, and I am comfortable moving between a notebook cell, a version-controlled repository and a published web page. The data science programme added the statistics side — correlation and collinearity, train/test discipline, cross-validation, regularisation — which is where the modelling decisions in these projects come from.

**Technical skills**

- **Programming:** Python, SQL
- **Data manipulation:** pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Plotly, Dash, Folium
- **Machine learning:** scikit-learn (linear and Ridge regression, cross-validation, model evaluation, `GridSearchCV`)
- **Tools and workflow:** Jupyter Notebook, Git, GitHub, GitHub Pages

**My role in each project**

- **Assignment 01 — individual.** I wrote, ran and debugged all six module notebooks, produced every figure and wrote the interpretation: acquisition, wrangling with logged imputation, correlation-based EDA, three regression families, cross-validation, Ridge tuning, then the King County house-price project.
- **Assignment 02 — individual, submitted as Pair 08.** Twelve visualisation notebooks, from chart families on a 195-country immigration dataset to Plotly and Dash dashboards on airline, automobile and wildfire data. Submitted with Fong Hoi Lam (mc654953); the repository records that both members reproduced the full notebook set independently.
- **Macau transport — team member, Class E Team 01.** The study is hosted by the team organisation `CISC7204-ClassE-Team01`. My part was the data verification notebook, the zone-level and hour-level matching tables behind the supply-demand ratios, and the two submitted figures.

**How I work**

Acquire and profile before cleaning; log every imputation and dtype decision; evaluate only on held-out data; state the limitation next to the finding it limits; leave a reproduction path a reader can follow without asking me anything. When a flexible model loses to a simpler one, the flexible model goes.

---

## Projects at a glance

| # | Project | Question | Headline number | Detail page |
|---|---------|----------|-----------------|-------------|
| 1 | Regression Analysis for Pricing Prediction | How accurately can price be predicted from measurable features, and which features carry the weight? | engine size vs price r = 0.872 | [assignment01.html](assignment01.html) |
| 2 | Is Macau's Transport Keeping Up With Its Visitors? | Is bus capacity where visitor demand actually is, by district and by hour? | supply-demand ratio 0.507 in Taipa & Cotai vs 1.577 on the Peninsula | [macau-transport.html](macau-transport.html) |
| 3 | Data Visualization Toolkit | Which chart type answers which question, and what does interactivity add? | 178 of 195 countries below 3,413 arrivals in 2013 | [assignment02.html](assignment02.html) |

All three are **completed**.

---

## 1. Regression Analysis for Pricing Prediction — *completed*

**Detail page:** [assignment01.html](assignment01.html)
**Repository:** https://github.com/FongChinWai-Vivi/data-science-project
**Notebooks:** https://github.com/FongChinWai-Vivi/data-science-project/tree/main/notebooks/assignment01

**Research question.** How accurately can the market price of a product or property — used cars, laptops, houses — be predicted from its measurable features using linear regression, and which features carry the most explanatory weight?

**Datasets and permissions.** `data/auto.csv` (UCI Automobile Data Set, 1985 models, 205 rows × 26 attributes) and `data/housing.csv` (Kaggle, House Sales in King County, 21,613 rows, May 2014 to May 2015) are public datasets used under their own terms; `data/clean_df.csv`, `data/module_5_auto.csv`, `data/laptops.csv` and `data/usedcars.csv` are either derived inside the repository or course-provided teaching data. No credentials or personal records are included.

**Methods and tools.** Python in Jupyter with pandas, NumPy, Matplotlib, seaborn and scikit-learn. Wrangling: `?` placeholders converted to NaN, mean imputation, dtype correction, categorical encoding, horsepower binning. Modelling: simple, multiple and polynomial regression, `cross_val_score`, `Ridge` with `GridSearchCV`. Metrics: R² and MSE on held-out data.

**Key findings.**

1. Engine size is the strongest correlate of car price at **r = 0.872**, with horsepower close behind, so a two-variable model already captures most of the predictable variation.
2. In the 21,613-row King County data, living-area square footage is the strongest numeric correlate of sale price; location and condition add a smaller but real contribution.
3. Polynomial regression overfits the training split, while Ridge with a grid-searched alpha lifts test-set R² and reduces the spread of MSE across folds.
4. Mean imputation and dtype correction change the fitted coefficients, which is why those cleaning decisions are documented step by step.

**Figures.** `m03_scatter_engine_size_vs_price.png`, `m04_model_comparison_r2_mse.png`, `m05_gridsearch_alpha_tuning.png`, `m06_price_vs_sqft_correlations.png` (see `assets/regression/images/`).

**Limitation.** The automobile data describes 1985 models, and the housing data covers one county over roughly one year; the workflow transfers to other markets, the absolute price levels and feature effects do not. Mean imputation can bias coefficients when missingness is not random. The models are linear in their parameters, so they are a defensible analysis workflow rather than a market-ready pricing tool.

**Reproduction.** Clone the repository, create a virtual environment, `pip install -r requirements.txt`, then run from the repository root, in this order:

1. `A1_Module01_Lab01_DataAcquisition.ipynb`
2. `A1_Module02_Lab01_Wrangling.ipynb`
3. `A1_Module03_Lab01_EDA.ipynb`
4. `A1_Module04_Lab01_LinearRegression.ipynb`
5. `A1_Module05_Lab01_CrossValidation_Ridge.ipynb`
6. `A1_Module06_FinalProj_HousePrice.ipynb`

All six live in `notebooks/assignment01/` and read their inputs from the shared `data/` folder.

**My contribution.** Individual work: pipeline order, all cleaning decisions, the model comparison that rejected polynomial regression, the Ridge grid search, and the interpretation including the 1985 caveat.

**Status:** completed.

---

## 2. Is Macau's Transport Keeping Up With Its Visitors? — *completed*

**Detail page:** [macau-transport.html](macau-transport.html)
**Repository:** https://github.com/CISC7204-ClassE-Team01/Visualizing-the-Relationship-Between-Visitor-Arrivals-Hotel-Occupancy-and-Bus-Ridership-in-Macao

**Research question.** Does the supply of Macau's public transport network match the demand created by visitor arrivals, at the resolution that matters — district and hour of day?

**Datasets and permissions.** Two public Macau datasets joined on district and hour keys: visitor arrival and hotel occupancy statistics (aggregate tourism counts) and public bus route and stop data (infrastructure data used under its open-data terms). Neither contains personal records.

**Methods and tools.** Python with pandas for joining and aggregation, GeoPandas and Folium for the spatial layer, Matplotlib for the figures. Transport supply is measured as stop and route coverage per district; demand is derived from visitor volume and hourly arrival patterns with hotel occupancy as a second signal; the two are compared at district and hour-of-day resolution.

**Key findings.**

1. Supply-demand ratio **1.577** on the Peninsula but only **0.507** in Taipa & Cotai, the zone with the heaviest new resort demand.
2. **2.988** in Coloane, the highest of the three zones — a spread of roughly six times between the best- and worst-served zone.
3. Visitor demand peaks around **16:00** while bus departures peak around **08:00**, an eight-hour offset in which capacity is delivered before the demand it should serve.
4. The divergence clusters in specific districts and hours rather than being uniform, which makes re-timing departures in those districts cheaper than a network-wide increase.

**Figures.** `fig1_supply_demand_match.png`, `fig2_district_event_shuttle.png` (see `assets/project/images/`).

**Limitation.** The ratio uses observed stop and route coverage as a proxy for capacity; it does not model bus frequency, vehicle size, crowding or waiting time, and a well-supplied district can still be congested at peak hours. Demand covers visitor pressure only, not residents' trips. The study is a preliminary project on one city and one network.

**Reproduction.** Clone the team repository, install its dependencies (pandas, GeoPandas, Folium, Matplotlib), then run the notebooks from the repository root in the order listed in its README: data cleaning and verification, district-level aggregation, hourly demand pattern, ratio and figure export. Regenerated ratios should match 1.577 (Peninsula), 0.507 (Taipa & Cotai) and 2.988 (Coloane).

**My contribution.** Team member of Class E Team 01: the data verification notebook, the zone-level and hour-level matching tables behind the ratios, the two submitted figures, and the write-up of how the ratio should be interpreted.

**Status:** completed.

---

## 3. Data Visualization Toolkit — *completed*

**Detail page:** [assignment02.html](assignment02.html)
**Repository:** https://github.com/FongChinWai-Vivi/data-science-project
**Notebooks:** https://github.com/FongChinWai-Vivi/data-science-project/tree/main/notebooks/assignment02

**Research question.** Which chart type answers which question, and does adding interactivity change what a reader can ask of the same data?

**Datasets and permissions.** Course-provided teaching data: `Canada.csv` (immigration to Canada, 195 countries, annual columns 1980 to 2013), `airline_data.csv` (US domestic flights, 27,000 rows × 110 columns, sampled to 500 rows with `random_state=42` for the dashboard), `automobile-sales.csv` (2,112 rows × 15 columns) and the wildfire practice set. Aggregated or public records only, used for coursework.

**Methods and tools.** pandas for reshaping to a long format, Matplotlib and Seaborn for static chart families, Plotly for interactive figures, Dash for the callback dashboard, Folium for maps. Each lab matches a question to a chart: line for trend, area for cumulative composition, histogram and box for distribution, scatter for relationship, waffle for proportional composition, word cloud for frequency, choropleth for geography.

**Key findings.**

1. In 2013, **178 of 195** source countries sent fewer than **3,413** people to Canada — a distribution so skewed that a bare average hides almost all of it.
2. Total arrivals 1980–2013 are led by **India (691,904)**, **China (659,962)**, the **United Kingdom (551,500)**, the **Philippines (511,391)** and **Pakistan (241,600)**.
3. Mean annual arrivals are **120,571** from Northern America, **67,710** from Asia and **3,941** from Oceania, so continent comparisons must show spread as well as mean.
4. Total arrivals rise from **99,137** in 1980 to **257,537** in 2013; the linear fit captures direction, but the year-by-year line remains the better evidence.
5. Recession months are **22.4%** of the automobile series, mean monthly sales are **3,164.16** (peak **65,645**), and sales fall once unemployment moves above roughly 3%.

**Figures.** `a2_m02_top15_immigration_countries_1980_2013.png`, `a2_m02_total_immigration_trend_regression.png`, `a2_m05_automobile_sales_by_year.png` (see `assets/assignment2/images/`).

**Limitation.** The immigration data stops at 2013 and country totals say nothing about cohort composition. The recession analysis shows association, not an isolated causal effect. The Dash work runs on a 500-row sample to keep callbacks responsive, so it demonstrates the interaction pattern rather than production-scale performance. Word clouds and waffles trade precision for impression, so their numbers are also reported in precise charts. Module 04 Lab01 (roughly 94 MB) was too large for the repository, so the Plotly and Dash chain starts at Lab02; the complete course repository is linked in the project README.

**Reproduction.** Clone the repository, install `requirements.txt`, then run the twelve notebooks in order, each from **its own module directory**:

1. `module01_dataframes_and_line_plots/A2_Module01_Lab01_DataLoading.ipynb`
2. `module01_dataframes_and_line_plots/A2_Module01_Lab02_LineCharts.ipynb`
3. `module02_plot_types/A2_Module02_Lab01_PlotTypes.ipynb`
4. `module02_plot_types/A2_Module02_Lab02_Statistics.ipynb`
5. `module02_plot_types/A2_Module02_Lab03_TimeTrends.ipynb`
6. `module03_waffle_wordcloud_folium/A2_Module03_Lab01_WaffleWordcloud.ipynb`
7. `module03_waffle_wordcloud_folium/A2_Module03_Lab02_FoliumMaps.ipynb`
8. `module04_plotly_dash/A2_Module04_Lab02_PlotlySetup.ipynb`
9. `module04_plotly_dash/A2_Module04_Lab03_DashInteractivity.ipynb`
10. `module04_plotly_dash/A2_Module04_Lab04_DashDelayCharts.ipynb`
11. `module05_final_project/A2_Module05_Lab01_AutomobileSales.ipynb`
12. `module05_practice_wildfire/A2_Module05_Lab01_Wildfires.ipynb`

**My contribution.** Individual work submitted as Pair 08 with Fong Hoi Lam (mc654953): the reshape step every later notebook reuses, the chart-family labs and the chart choice behind each question, the Plotly to Dash progression including the year-driven callback validated at 2010 and 2019, and the Module 05 automobile-sales final project.

**Status:** completed.

---

## AI assistance disclosure

仅使用 Google Chrome 浏览器中的 DeepSeek，用于措辞润色、重构重复绘图代码与解释报错，所有数字、图表与结论均由本人运行本仓库 notebook 得到，未使用其他生成式 AI 工具。

Only DeepSeek inside the Google Chrome browser was used, for wording polish, refactoring repeated plotting code and explaining error messages. Every number, chart and conclusion on this site was produced by running these notebooks myself, and no other generative AI tool was used.

---

## Feedback and improvement

The earlier single-page version was reviewed by **Fong Hio Lam (mc654953)**, classmate in CISC7204 Class E and my Pair 08 partner. The review asked for four changes, all of which are now in place:

1. Every project states an explicit **Limitation** that can be quoted without opening the repository.
2. The regression case names the specific evidence behind its claims — the engine-size scatter at r = 0.872, the model comparison and the grid-search chart — instead of describing an improvement in general terms.
3. Links point at the maintained home of each project: the team organisation repository for the transport study, and the Assignment 01 and Assignment 02 folders of the project repository for the coursework.
4. The **AI assistance disclosure** above states which tool was used and for what, as the course policy requires.

The changes are in commit `1c472fd` (Present the portfolio as three cases and correct the semester project link). The full review log, including what the reviewer could and could not identify unaided, is in [FEEDBACK.md](./FEEDBACK.md).

Planned improvements: add a case built on one deployed multi-page dashboard instead of five separate scripts, replace mean imputation with median or model-based imputation in the regression pipeline, and add one line per project on which chart type was rejected and why.

---

## Contact

- Email: mc65374@um.edu.mo
- GitHub: https://github.com/FongChinWai-Vivi
- Portfolio: https://fongchinwai-vivi.github.io/data-science-portfolio/
- Project site: https://fongchinwai-vivi.github.io/data-science-project/
- Location: Macau SAR, China

*CISC7204 Data Science Practice (2026-1), Practice 9 — Build Your Data Science Portfolio. Hosted with GitHub Pages.*
