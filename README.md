# US Real Estate Risk Analysis with FHS: A Comparative Study

## Project Objective
This project demonstrates the limitations of standard VaR models (Parametric, Historical Simulation) and implements a robust **Filtered Historical Simulation (FHS)** framework to accurately model risk for the US Real Estate ETF (VNQ). 

The core of this analysis is a **2020 COVID-19 stress test**, which proves the superiority of the adaptive FHS model during extreme market volatility.

## Quick Access

For an interactive analysis or to view the fully rendered notebook, use the links below:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/manoelbarroso-python-finance/US-Real-Estate-Risk-Analysis-with-FHS/blob/main/real_estate_fhs_analysis.ipynb)
[![View with nbviewer](https://img.shields.io/badge/View%20with-nbviewer-orange?logo=jupyter)](https://nbviewer.jupyter.org/github/manoelbarroso-python-finance/US-Real-Estate-Risk-Analysis-with-FHS/blob/main/real_estate_fhs_analysis.ipynb)

## Key Questions Answered
1.  Are VNQ returns normal? (Spoiler: No)
2.  Can we detect volatility clustering (heteroscedasticity)? (Spoiler: Yes)
3.  How do FHS T+1 risk forecasts compare to static models in a calm regime?
4.  How did FHS perform vs. static models during the 2020 crash?
5.  Can we statistically validate this failure using the **Kupiec's POF Test**?
6.  How do these properties compare to an emerging market (Brazil's IFIX)?

## Key Findings
1.  **T+1 Forecast (Calm Regime):** FHS proved more capital-efficient, forecasting a realistic VaR of **-2.26%** while static models, still "haunted" by 2020, inefficiently overestimated risk (VaR > -3.29%).
2.  **2020 Stress Test (Crisis Regime):** The FHS model was the *only* one to adapt. Its VaR forecast plunged to -30% to meet the risk, while static models failed, leading to **12 exceptions** (for the Normal model) vs. only 4 for FHS.
3.  **Emerging Market (Bonus):** The Brazilian market (IFIX proxy) exhibits **4x the Kurtosis (fat tails)** of the US market, proving that adaptive models like FHS are an absolute necessity for complex markets.

## How to Run This Project
1.  Clone this repository.
2.  Create a virtual environment and install dependencies:
    ```sh
    pip install -r requirements.txt
    ```
3.  This project requires a Tiingo API key.
4.  Copy the environment template:
    ```sh
    cp .env.example .env
    ```
5.  Open the new `.env` file and add your personal Tiingo API key.
6.  Launch Jupyter Lab and open the `real_estate_fhs_analysis.ipynb` notebook.
