# Data Science Portfolio — Fong Chin Wai (Vivi)

Personal data science portfolio published with GitHub Pages.

- **Live website:** [https://fongchinwai-vivi.github.io/data-science-portfolio/](https://fongchinwai-vivi.github.io/data-science-portfolio/) — browse this portfolio on GitHub Pages
- **Website entry:** [`index.md`](index.md) (GitHub Pages serves the repository root)
- **Projects showcased:**
  1. Semester project — [Do Visitor Arrivals, Hotel Occupancy and Bus Ridership Actually Move Together?](semester-project.html) — [team repository](https://github.com/CISC7204-ClassE-Team01/Visualizing-the-Relationship-Between-Visitor-Arrivals-Hotel-Occupancy-and-Bus-Ridership-in-Macao), curated copy in [data-science-project](https://github.com/FongChinWai-Vivi/data-science-project)
  2. Regression Analysis for Pricing Prediction — [data-science-project](https://github.com/FongChinWai-Vivi/data-science-project)
  3. Data Visualization Toolkit — [data-science-project](https://github.com/FongChinWai-Vivi/data-science-project)
  4. Is Macau's Transport Keeping Up With Its Visitors? — preliminary project — [team repository](https://github.com/CISC7204-ClassE-Team01/Visualizing-the-Relationship-Between-Visitor-Arrivals-Hotel-Occupancy-and-Bus-Ridership-in-Macao)

## Semester project at a glance

CISC7204 Data Science and Data Visualization, Class E, 2026-2027 Semester 1. Class E Team 01, six members, submitted 5 December 2026.

- **Question:** over the 36 complete months from January 2023 to December 2025, do monthly visitor arrivals, hotel occupancy and bus ridership move together, and does the occupancy-ridership association survive once arrival volume is controlled for?
- **Data:** DSEC arrivals and hotel occupancy, DSAT bus ridership and departures, MGTO Data+ district-by-hour visitor head-count, Government Data Open Platform network geography (586 stops, 91 routes, 24 districts). Public and aggregate only, retrieved 4 November 2026.
- **Panels:** monthly (45 rows, 36 in the test window), quarterly (15 rows), district-by-hour (25,920 rows).
- **Results:** H1 supported, r = 0.759 (95% CI 0.57 to 0.87); H2a supported, r = 0.913; H2b partially supported; H3 not supported, partial r = 0.179, p = 0.303.
- **Findings beyond the tests:** trips per arrival fell from 9.96 to 5.56; 2025 arrivals 1.7 per cent above 2019; 2026 January to September 8.5 per cent above 2025; supply-demand ratio 1.573 on the Peninsula against 0.511 in Taipa and Cotai; demand peaks at 16:00 while weekday departures peak at 08:00.
- **Deliverables:** 44-page report, dashboard with 6 KPI cards and 16 linked charts, M3 pipeline and visualisation notebooks, individual storytelling video (13 min 38 s).
- **My role:** M3 lead — pipeline and integration, district map layer, district-by-hour demand grid, dashboard, twelve-check quality review, storytelling video.

Built for CISC7204 Practice 9 (Build Your Data Science Portfolio), University of Macau.
