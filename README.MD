# EV Charging Peak Optimization

---

## Problem Statement

This project focuses on minimizing peak demand in an electric vehicle (EV) charging system over a two-month period (November and December). Instead of only predicting demand, we formulate an optimization problem where charging can be deferred by up to one hour when a vehicle plugs in.

The objective is to reduce peak load on the charging infrastructure while balancing the cost associated with deferred charging.

---

## Relationship to EV Charging Demand Forecasting

In an earlier project, we focused on forecasting hourly EV charging demand using historical data. That work helped identify demand patterns and peak usage periods.

This project builds on that foundation and shifts the focus from prediction to decision-making. Instead of only estimating future demand, we actively modify charging behavior through optimization to reduce peak demand and overall system cost.

In short, forecasting answers _what the demand will be_, while this project focuses on _how to manage that demand efficiently_.

---

## Cost Function

The optimization objective is defined as:

C = P1 + P2 + α · Σ D(t)

Where:

- P1 is the maximum hourly demand in November
- P2 is the maximum hourly demand in December
- D(t) is the amount of energy deferred from hour t to t+1
- α is a penalty factor for deferred energy (default α = 0.1)

The adjusted hourly consumption is modeled as:

P(t) = P₀(t) − D(t) + D(t−1)

---

## Dataset

- **train.csv**  
  EV charging session data from January to November 2020  
  Key fields include:
  - connectionTime
  - disconnectTime
  - doneChargingTime
  - kWhDelivered

- **December.xlsx**  
  Actual charging data for December used for evaluation

---

## Data Preprocessing

- Missing values were converted to zero to avoid unnecessary data loss
- Session-level data was converted to hourly demand
- Energy was proportionally distributed across hours based on charging duration
- Missing hourly timestamps were filled with zero demand

This resulted in a clean hourly time series suitable for optimization.

---

## Pre-Optimization Analysis

Before optimization:

- Peak hourly demand for November (P1) and December (P2) was computed
- The baseline cost was calculated using original demand values
- This served as a reference for evaluating optimization performance

---

## Offline Optimization

An offline optimization approach was implemented using **CVXPY**.

### Key Characteristics

- Convex optimization formulation
- Full knowledge of demand for November and December
- Decision variables include peak demand values and deferred energy

### Results

- P1 reduced by approximately 41%
- P2 reduced by approximately 42%
- Total cost reduced by approximately 29%

This method achieved the lowest cost but assumes complete future information.

---

## Online Optimization

An online approach was explored using **XGBoost** for next-hour demand forecasting.

### Method 1

- Charging is deferred if predicted next-hour demand is lower than current demand
- Reduced November peak slightly, but overall cost remained high

### Method 2 (Improved)

- Identifies peaks as statistical outliers
- Uses recent demand trends to smooth extreme values
- Reduces unnecessary deferrals

This method improved peak reduction compared to Method 1, though it still underperformed the offline solution.

---

## Comparison of Methods

- Offline optimization produced the lowest overall cost
- Online methods offered adaptability but higher costs
- Results highlight the trade-off between efficiency and real-time decision-making

---

## Effect of Alpha (α)

Varying α illustrates the trade-off between peak reduction and deferred energy:

| α Value | Optimized Cost | Deferred Energy |
| ------- | -------------- | --------------- |
| 0.01    | 35             | High            |
| 0.1     | 57             | Moderate        |
| 0.5     | 72             | Low             |
| 2.0     | 81             | Near zero       |

---

## Conclusion

This project demonstrates how optimization techniques can significantly reduce peak EV charging demand. The offline method achieved the best performance, while online methods showed promise for real-time applications with further refinement. Together, these approaches highlight practical strategies for managing EV charging infrastructure efficiently.

---

## Note on Notebook Rendering

This repository contains Jupyter notebooks with plots and visualizations that may not render correctly on GitHub.

Please clone the repository and run the notebooks locally to view all outputs and figures.

---

## References

- Diamond & Boyd (2016), CVXPY
- Chen (2023), Online Peak-Demand Minimization
- Poghosyan et al. (2024), Peak Energy Optimization
