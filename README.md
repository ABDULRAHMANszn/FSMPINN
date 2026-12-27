# FSMPINN

### Physics-Informed Learning of Quadrotor Dynamics under Wind Disturbances

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![AirSim](https://img.shields.io/badge/Simulation-AirSim-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Research](https://img.shields.io/badge/TÜBİTAK-2209--A-red)

## Overview

FSMPINN is an undergraduate research and graduation project investigating the integration of Physics-Informed Neural Networks (PINNs) with quadrotor dynamics modeling and trajectory tracking under wind disturbances.

The main objective is to evaluate whether incorporating physical knowledge into neural network training provides measurable improvements over conventional physics-based and data-driven approaches.

## Research Objectives

- Model quadrotor dynamics under wind disturbances.
- Investigate physics-informed acceleration prediction.
- Compare physics-informed and purely data-driven neural networks.
- Evaluate model accuracy and generalization under unseen wind and trajectory conditions.
- Investigate learning-based disturbance compensation in closed-loop control systems.

## Methodology

The research framework combines:

- Newton–Euler quadrotor dynamics
- Physics-Informed Neural Networks (PINNs)
- Temporal Convolutional Networks (TCNs)
- Model Predictive Control (MPC)
- AirSim-based flight simulation
- Physics-informed loss functions
- Wind disturbance modeling

## Dataset

A custom simulation dataset was generated using AirSim.

| Parameter | Value |
|---|---|
| Validated flight experiments | 21 |
| Total samples | 21,000 |
| Sampling frequency | 50 Hz |
| Flight duration | 20 seconds |
| Reference trajectories | 7 |
| Wind conditions | 3 |
| Prediction targets | Linear acceleration |

The dataset supports evaluation under different flight trajectories and wind conditions.

## Model Comparison

The following models were evaluated during the initial research phase:

| Model | Mean Acceleration RMSE (m/s²) |
|---|---:|
| Nominal Physics Model | 0.1277 |
| TCN | 0.1019 |
| PI-MLP | 0.1046 |
| PI-TCN | 0.1072 |
| PI-WAN Variant | 0.1001 |

The best-performing model achieved approximately **21.6% lower acceleration RMSE** compared with the nominal physics baseline.

These preliminary results concern prediction accuracy on held-out simulated flights and do not yet establish improved closed-loop flight performance.

## Project Progress

### Completed

- [x] Literature review
- [x] Preliminary PINN experiments
- [x] AirSim simulation environment
- [x] Custom flight dataset generation
- [x] Traditional MPC baseline
- [x] Wind disturbance experiments
- [x] Neural network training
- [x] Preliminary comparative evaluation

### Future Work

- [ ] Learned model integration with closed-loop controllers
- [ ] Offline residual correction
- [ ] Online residual adaptation
- [ ] SE(3) geometric controller integration
- [ ] Final comparative experiments
- [ ] Computational performance and statistical analysis

## Technologies

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- AirSim
- Model Predictive Control
- Physics-Informed Deep Learning

## Research Team

**Abdulrahman Zeineddin**

**Muhammed Ali İsaoğlu**

Supervisor: **Dr. Burcu Bektaş Demirci**

Department of Software Engineering  
Fatih Sultan Mehmet Vakıf University, Istanbul, Türkiye

## Research Support

TÜBİTAK 2209-A — University Students Research Projects Support Program.

Project No: `1919B012665268`

## Project Status

This research is currently under development. Experimental results and implementation details may be updated as the project progresses.

---

**FSMPINN © 2026 — Research Project**
