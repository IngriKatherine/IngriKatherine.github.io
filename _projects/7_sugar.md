---
layout: page
title: Sugar intake and income in the U.S.
description: NHANES 2021-2023, 4,795 adults, survey-weighted nonparametric tests
img: assets/img/projects/sugar.png
importance: 3
category: econometrics
github: https://github.com/IngriKatherine/SugarIntakeDifferencesIncome
---

If high prices drive sugar consumption, higher-income households, who can afford healthier food, should eat less sugar. **Does sugar intake differ by income?**

Using the What We Eat in America survey (NHANES, August 2021 to August 2023), I study 4,795 U.S. adults aged 20 and over, with total daily sugar intake from 24-hour dietary recalls and the family income-to-poverty ratio. The analysis applies NHANES survey weights, a Kruskal–Wallis test across income groups, and bootstrap confidence intervals.

**Finding:** there are no statistically significant differences in sugar intake by income, which challenges the idea that price-driven substitution alone explains dietary patterns.

{% include figure.liquid path="assets/img/projects/sugar.png" title="Bootstrap mean sugar intake by income group" class="img-fluid rounded z-depth-1" %}

**Tools:** R, survey weights, bootstrap, LaTeX.

**Code:** [SugarIntakeDifferencesIncome on GitHub](https://github.com/IngriKatherine/SugarIntakeDifferencesIncome)
