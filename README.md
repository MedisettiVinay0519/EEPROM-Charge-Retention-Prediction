# Predictive Modelling of Long-Term Charge Retention Degradation in Floating-Gate EEPROM Using Machine Learning

## Overview

This project investigates the long-term charge retention degradation of floating-gate EEPROM devices and explores the use of machine learning to predict retention behaviour over extended program/erase cycles.

A 2D floating-gate EEPROM device model is developed using COMSOL Multiphysics and its Semiconductor interface to study electrical characteristics, charge behaviour, and Fowler–Nordheim tunnelling during programming and erasing operations.

Simulation results are combined with a power-law oxide charge-trapping model to generate a dataset for training machine learning regression models. The objective is to predict charge retention at \(10^7\) program/erase cycles using retention characteristics from earlier cycles.

The project evaluates multiple regression approaches and compares their predictions against a physics-based parameter-estimation method and digitized experimental reference data.

## Key Components

- **Device Simulation:** 2D floating-gate EEPROM modelling using COMSOL Multiphysics.
- **Electrical Characterisation:** Analysis of I–V characteristics, floating-gate charge shifts, and program/erase behaviour.
- **Degradation Modelling:** Power-law modelling of oxide charge trapping and retention degradation.
- **Dataset Preparation:** Generation of 1,500 training and 300 testing samples from simulation and degradation model outputs.
- **Machine Learning:** Evaluation of Ridge, SVR, Random Forest, Gradient Boosting, MLP, and XGBoost regression models.
- **Performance Evaluation:** Comparison using R², MAE, RMSE, residual analysis, and experimental reference benchmarking.

## Key Results

- SVR achieved the best machine learning validation performance with an R² score of **0.9946** and MAE of **0.0113**.
- The power-law baseline achieved an R² score of **0.9939**.
- MLP produced the closest prediction to the digitized experimental reference at \(10^7\) cycles, with a predicted retention of approximately **0.5925** against the reference value of **0.613**.
- Results demonstrate that strong validation performance does not necessarily guarantee the closest prediction against an external experimental reference.

## Technologies Used

- Python
- COMSOL Multiphysics
- Machine Learning
- Scikit-learn
- XGBoost
- Numerical Simulation
- Regression Analysis
- Data Visualisation

## Objective

The primary objective is to explore how simulation-driven machine learning can estimate long-term EEPROM charge retention from early-cycle characteristics, potentially reducing the computational effort associated with evaluating degradation over very large program/erase cycle counts.

## Research Context

This work was carried out as an undergraduate major project under the guidance of **Dr. Mandeep Singh**, National Institute of Technology Karnataka (NITK), Surathkal.
