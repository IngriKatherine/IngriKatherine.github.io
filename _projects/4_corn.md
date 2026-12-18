---
layout: page
title: Corn prices in Colombia
description: A VAR of corn inflation with weather, social unrest and U.S. corn exports
img: assets/img/projects/corn_inf.png
importance: 2
category: econometrics
github: https://github.com/IngriKatherine/COL_corn_prices_model
---

What moves domestic corn prices in Colombia? This time series project starts from a univariate model, where an AR(3) fits corn inflation best, and extends it to a **vector autoregression** with three external drivers, using monthly data from January 2004 to December 2019:

- **Weather:** maximum monthly air temperature in the main corn-producing departments (IDEAM), matched to department shapefiles.
- **Social unrest:** Google Trends search interest for "Protest" in Colombia.
- **Trade:** growth of U.S. corn exports to Colombia (U.S. Census Bureau).

The analysis covers stationarity and co-integration tests, impulse responses, forecast error variance decompositions, and a six-month out-of-sample forecast against the AR(3) benchmark.

{% include figure.liquid path="assets/img/projects/corn_irf.png" title="Impulse responses to a social unrest shock" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Responses of trade, social unrest and corn price growth to a one standard deviation shock to social unrest.
</div>

**Result:** both models track realized corn price growth over the six months. The VAR's point forecast is closer at some horizons, but its intervals are wider because it estimates more parameters.

**Tools:** R (vars, urca, forecast).

**Code:** [COL_corn_prices_model on GitHub](https://github.com/IngriKatherine/COL_corn_prices_model)
