---
layout: page
title: Female leadership and wage-productivity gaps
description: Master's paper on labor market power in Colombian manufacturing, 2000-2019
img: assets/img/projects/ecmic_femownshare.png
importance: 1
category: econometrics
github: https://github.com/IngriKatherine/01_ECMIC_paper
---

In labor markets with frictions, firms can pay workers less than the value they produce. **Does having more women in a firm's leadership shrink that gap?**

Using firm-level panel data from the Colombian Annual Manufacturing Survey (EAM) for 2000–2019, I estimate firm-specific productivity-wage gaps (labor markdowns) from production functions, following Yeh, Macaluso and Hershbein (2022). I then relate them to the female share of firm executives in a linear fixed-effects model, controlling for time-varying firm characteristics, geography and industry.

**Finding:** increases in the female leadership share are associated with reductions in the productivity-wage gap. Because wages below marginal product depress employment and distort resource allocation, more female leadership in emerging markets may bring both equity and efficiency gains.

{% include figure.liquid path="assets/img/projects/ecmic.png" title="Female ownership share and inverse markdown over time" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Average female ownership share and the median inverse markdown (dollars employees take home per $100 they contribute), 2001–2019.
</div>

{% include figure.liquid path="assets/img/projects/ecmic_femownshare.png" title="Mean markdown by industry and share of female ownership" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Industry-year mean labor markdown against the share of female ownership, 2013–2021, with a fitted line and confidence band.
</div>

**Tools:** R, Stata, LaTeX. All data are public.

**Code:** [01_ECMIC_paper on GitHub](https://github.com/IngriKatherine/01_ECMIC_paper)
