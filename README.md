# option-pricing-black-scholes-monte-carlo

# 📈 Option Pricing using Black-Scholes & Monte Carlo Simulation

## 📌 Overview
This project implements option pricing using real-world data for Apple Inc. (AAPL).

It compares:
- Black-Scholes analytical model
- Monte Carlo simulation using Geometric Brownian Motion (GBM)

The model is calibrated using historical data (2020–2024) to estimate volatility, making the analysis realistic and market-relevant.

---

## 📊 Dataset & Assumptions

- Underlying Asset: Apple Inc. (AAPL)
- Time Period: Jan 2020 – Dec 2024
- Volatility estimated using historical log returns
- Risk-free rate based on US Treasury yield
- Simulations: 10,000
- Option Type: European Call Option

---

## ⚙️ Features

- Simulated stock price paths using GBM
- Monte Carlo option pricing
- Black-Scholes analytical solution
- Option Greeks (Delta, Gamma, Vega, Theta)
- 95% Confidence Interval estimation
- Convergence analysis with visualization
- Simulation experiments with varying sample sizes

---

## 📈 Key Insights

- Monte Carlo prices converge to Black-Scholes values as simulations increase
- Confidence intervals capture uncertainty in pricing
- Larger simulations reduce variance and improve accuracy

---

## 🛠️ Tech Stack

- Python
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

---

## ▶️ How to Run

1. Clone the repository:
