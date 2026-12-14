# Empirical Modeling of Pristina Air Quality ($PM_{2.5}$) & Thermal Inversions

A quantitative environmental data science project investigating the meteorological drivers of severe winter $PM_{2.5}$ air pollution in Pristina, Kosovo, using 8,760 hourly observations and L2-regularized Ridge Regression.

![Pristina Air Quality Dashboard](results_dashboard.png)

## Key Empirical Findings
1. **Severe Winter Exceedances:** Between November 2025 and October 2026, daily $PM_{2.5}$ concentrations in Pristina repeatedly exceeded the WHO 24-hour safe guideline ($15\ \mu\text{g/m}^3$), peaking above $130\ \mu\text{g/m}^3$ during winter stagnation episodes.
2. **Evening Heating & Inversion Surge:** Winter $PM_{2.5}$ exhibits a sharp diurnal cycle—falling to a midday minimum ($\sim 15\ \mu\text{g/m}^3$ at 12:00) during solar convective mixing, then surging $4\times$ to $>60\ \mu\text{g/m}^3$ by 20:00 as residential heating ramps up and nocturnal cooling sets in.
3. **Boundary Layer Trapping Threshold:** Scatter analysis of Atmospheric Boundary Layer Height (`blh_m`) vs. $PM_{2.5}$ reveals a strict physical threshold: virtually all acute spikes ($>100\ \mu\text{g/m}^3$) occur when the mixing layer collapses below $250\text{ m}$, trapping emissions inside the Pristina basin.
4. **Regime Non-Linearity ($R^2 = 0.11$ Out-of-Sample):** A linear Ridge Regression trained chronologically on winter–summer data achieves limited $R^2$ when predicting autumn transitions, demonstrating that urban particulate accumulation is governed by non-linear regime shifts rather than stationary linear trends.

## Methodology & Reproducibility
* **Data Sources:** Open-Meteo Historical Weather & Air Quality APIs (`42.6629° N, 21.1655° E`, 8,760 hourly records).
* **Implementation:** Pure Python (`requests`, `pandas`, `numpy`, `matplotlib`) with closed-form Ridge Regression implemented from scratch via linear algebra (`np.linalg.solve`).
* **Run locally:** `pip install -r requirements.txt && python3 analyze.py`
