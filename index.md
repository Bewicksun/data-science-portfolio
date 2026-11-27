---
layout: default
title: Jiawei Sun — Data Science Portfolio
---

I’m Jiawei Sun (Bewick), a University of Macau student studying data science and visualization. My CISC7204 work uses official statistics to compare economic, environmental, and tourism trends.

**Technical skills**

Python, pandas, Matplotlib, Jupyter, data validation, time-series normalization, and reproducible analysis.

## Semester Project · GDP and CO₂ per person in East Asia

**Research question**

Did territorial CO₂ emissions per person rise or fall as real GDP per person grew in China, Japan, and South Korea between 2000 and 2022?

![Japan's cumulative GDP per person and CO₂ per person changes, shown for the full period and two subperiods](assets/semester-japan-period-growth.png)

Japan’s real GDP per person rose **17.8%** while its CO₂ emissions per person fell **17.0%**, showing absolute per-capita decoupling. In China and South Korea, both indicators rose, with income growing faster than emissions. South Korea showed absolute decoupling in 2010–2022.

We matched 69 country-year observations from World Bank and Global Carbon Project data, compared cumulative growth, and tested alternative endpoints. The analysis covers territorial fossil and industrial CO₂. It cannot determine the effects of individual policies or capture the emissions embodied in imports.

### My contribution

I processed the project data and shared the prepared data with teammates building the presentation. My assigned developer-support responsibilities covered data auditing, figure design, sensitivity outputs, and independent checks of the calculations and notebook execution. The research design, analysis notebook, and findings are Team 01 outputs.

**Status:** Completed analysis by CISC7204 Class B, Team 01.

[Semester Project notebook, figures, data sources and reproduction steps](https://github.com/Bewicksun/data-science-project/tree/main/semester-project)

## Assignment 01 · Macao recovery by year

**Research question**

How far did Macao visitor arrivals and gross gaming revenue recover from their 2019 levels?

![Annual visitor arrivals and gaming revenue relative to 2019](assets/assignment-01-annual-recovery.png)

I indexed the two annual series against their own 2019 totals. In 2025, arrivals reached **101.7%** of the baseline and nominal gaming revenue reached **84.6%**. Annual totals conceal differences across months.

**Status:** Completed preliminary analysis.

[Assignment 01 coursework and proposal](https://github.com/Bewicksun/CISC7204-MC64063-2026GitHub/tree/main/cisc7204-Assgn01-2026-MC64063) · [Annual analysis](https://github.com/Bewicksun/CISC7204-MC64063-2026GitHub/tree/main/cisc7204-Assgn01-2026-MC64063/proposal)

## Assignment 02 · Macao recovery by month

**Research question**

Did the recovery gap persist when arrivals and gaming revenue were compared with the corresponding month in 2019?

![Monthly visitor arrivals and gaming revenue relative to the same month in 2019](assets/02_monthly_recovery.png)

Visitor arrivals reached or exceeded their 2019 baseline in **six months of 2025**. Gaming revenue stayed below its same-month baseline throughout the **36 study months**. The average monthly gap grew from **9.3 percentage points in 2023** to **17.2 in 2025**.

Each series uses its own baseline. If the visitor index is 100 and the gaming index is 80, the difference is 20 percentage points. Aggregate arrivals count visits, and gaming revenue can include residents, so these measures cannot establish spending per visitor.

**Status:** Completed descriptive analysis by Assignment 02 Pair 01. Further work could test inflation adjustment and holiday timing.

[Assignment 02 analysis, charts and reproduction steps](https://github.com/Bewicksun/data-science-project) · [Assignment 02 coursework](https://github.com/Bewicksun/CISC7204-MC64063-2026GitHub/tree/main/cisc7204-Assgn02-2026-MC64063)

[GitHub profile](https://github.com/Bewicksun) · [Portfolio source](https://github.com/Bewicksun/data-science-portfolio)
