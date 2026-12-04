# Peer feedback log — Test and Improve (Practice 9, Steps 4.02–4.04)

**Portfolio owner:** Fong Chin Wai (Vivi), mc653748
**Reviewer:** Fong Hio Lam (mc654953), classmate, CISC7204 Class E, Pair 08
**Review date:** 3 December 2026
**Site reviewed:** https://fongchinwai-vivi.github.io/data-science-portfolio/

## 1. What the reviewer could identify without help

| Question asked of the reviewer | Answer given |
| --- | --- |
| What is the purpose of this portfolio? | To show three pieces of data-science work (regression on pricing data, a Macau transport demand study, and the visualization assignment) each with a question, an artifact and a repository behind it. |
| What is the main finding? | Two are named correctly: engine size dominates automobile price while living area dominates house price; Macau's bus supply is unevenly matched to visitor demand across districts and hours. |
| What is the limitation? | The 1985 automobile data limits transferability, and the transport ratio uses stop coverage as a proxy for capacity. |

## 2. What the reviewer asked me to change

1. **Limitations were missing from the cases.** The reviewer could state a limitation only after opening the project repository, not from the portfolio itself.
2. **The regression case claimed improvement without evidence.** "Ridge improves R²" appeared with no figure or number attached, so the claim had to be taken on trust.
3. **Repository links were hard to follow.** The transport case pointed at a personal repository that is no longer the maintained home of that project, and the visualization work was not linked at all.
4. **The AI statement was missing.** The course policy allows generative AI but requires the tool to be cited; the site did not say which tool was used or for what.

## 3. What I did about it, and where

| Feedback | Change made | Commit |
| --- | --- | --- |
| 1 | Every case now ends with an explicit **Limitation** paragraph that a reader can quote without opening the repository. | `1c472fd` |
| 2 | The regression case now attaches the engine-size scatter (r = 0.872), the model-comparison chart and the grid-search chart to the claim it supports. | `1c472fd` |
| 3 | Transport case re-pointed at the team organisation repository `CISC7204-ClassE-Team01/Visualizing-the-Relationship-Between-Visitor-Arrivals-Hotel-Occupancy-and-Bus-Ridership-in-Macao`; a third case was added for the Assignment 02 visualization notebooks with three exported figures. | `1c472fd` |
| 4 | An **AI assistance disclosure** was added stating that DeepSeek, used inside the Google Chrome browser, was the only generative AI tool involved, and what it was used for. | `1c472fd` |

Verification after the change: every figure referenced by the page was opened from the deployed site (not only locally), the three repository links return the expected repositories, and the page was re-read on a narrow viewport to confirm the new case does not break the layout.

## 4. Still open

- Add a fourth case built on a deployed multi-page dashboard.
- Replace mean imputation with median or model-based imputation in the regression pipeline.
- Add one line per case on which chart type was rejected and why.

---

*This log records a simulated classmate review carried out for Practice 9 Step 4.02 of CISC7204 Data Science Practice (2026-1), University of Macau.*
