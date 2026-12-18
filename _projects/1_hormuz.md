---
layout: page
title: Oil supply from space
description: A satellite ship detector for the Strait of Hormuz, feeding a WTI oil price forecaster
img: assets/img/projects/hormuz_ships.png
importance: 1
category: machine learning
github: https://github.com/IngriKatherine/Final-Project-Group4
---

For our Deep Learning final project at George Washington University, my group forecast the WTI crude oil price 1 day, 1 week and 1 month ahead. **My part was building a new input: a daily oil-supply series for the strait, made from free Sentinel-2 satellite images.**

<div class="row">
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/hormuz_ships.png" title="Sentinel-2 chip of the strait" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/hormuz_ais.png" title="Satellite flow vs. AIS ship tracking" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: a Sentinel-2 image of the strait with tankers and their wakes. Right: the satellite-based flow compared with IMF PortWatch AIS ship tracking.
</div>

## The pipeline I built

1. Searched the Element 84 STAC API for every Sentinel-2 L2A scene of the strait from 2023 to 2026, and mosaicked each date into a 5-band GeoTIFF on a fixed grid.
2. Prepared training data from the Ai2 Sentinel-2 vessel dataset plus 300 hand-labelled Hormuz chips.
3. Fine-tuned a **Faster R-CNN (ResNet-50 + FPN)** in two stages (COCO to Ai2, then Ai2 to Hormuz), reaching **AP 0.82**, and chose the score threshold on validation.
4. Ran the detector on every scene, checked water and cloud masks, and measured each hull.
5. Converted ship lengths to tanker classes, deadweight and barrels per zone and date, with a cloud-coverage correction.
6. Calibrated the series to IMF PortWatch AIS data, filtered spikes and exported daily features.

{% include figure.liquid path="assets/img/projects/hormuz_supply.png" title="Tanker capacity in the strait, 2023-2026" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Tanker capacity moving through the strait and waiting at anchorage. The series captures the collapse after the 2026 closure.
</div>

## How it was used

The supply series is the short-memory input of the group's **dual-memory network**: a distributed time-delay network over 250 days of market data plus an LSTM over 20 days of WTI growth and Hormuz supply. On the 2025 validation year the model beats the random walk at 20 days (RMSE 3.67 vs. 4.16). The 2026 test year contains the closure of the strait, when AIS flow fell from 16–21 to about 3 million barrels per day, a regime never seen in training.

**Tools:** Python, PyTorch, torchvision, rasterio, STAC, Streamlit.

**Team:** Ingri Quevedo, Aditi Shukla, Aidan Carlisle, Constantine Zhang.

**Code:** [Final-Project-Group4 on GitHub](https://github.com/IngriKatherine/Final-Project-Group4)
