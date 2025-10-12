# Predicting-Credit-Risk-Capital-using-the-Basel-IRB-Approach-in-Python
📘 Overview

This project implements the Basel II/III Internal Ratings-Based (IRB) Credit Risk Capital Model in Python.
It calculates capital requirements for corporate credit exposures using key parameters — Probability of Default (PD), Loss Given Default (LGD), and Exposure at Default (EAD) — and visualizes how capital behaves across different risk levels.

The model also includes an advanced simulation using a one-factor Gaussian copula to estimate the effect of correlated defaults on total portfolio capital.

🎯 Objectives

Implement the Basel IRB capital formula for corporate exposures.

Build a synthetic credit portfolio dataset.

Compute individual and portfolio-level capital requirements.

Visualize credit risk and capital distribution.

Simulate correlated defaults using a Gaussian copula.

Draw insights consistent with FRM Part II and real-world risk practices.

🧮 Basel IRB Formula
𝐾
=
𝐿
𝐺
𝐷
×
𝑁
(
𝑁
−
1
(
𝑃
𝐷
)
+
𝑅
×
𝑁
−
1
(
0.999
)
1
−
𝑅
)
−
𝑃
𝐷
×
𝐿
𝐺
𝐷


Where:


K = Capital requirement per unit exposure


R = Asset correlation (function of PD)


N = Standard normal cumulative distribution

🧠 Key Features

Basel IRB model implementation for corporate exposures

Portfolio-level capital aggregation

Visualization of capital requirements across PD and LGD levels

Gaussian copula simulation for correlated defaults

Fully documented code with clear explanations

📊 Key Findings

Capital rises nonlinearly with PD — higher-risk borrowers require disproportionately more capital.

Correlation between borrowers amplifies portfolio risk and capital needs.

Diversification across exposures reduces required capital.

Accurate estimation of LGD and EAD is critical for stable risk modeling.

⚙️ Tech Stack
Library	Purpose
pandas	Data handling and management
numpy	Numerical computation and random simulation
matplotlib / seaborn	Visualization and capital distribution plots
scipy.stats	Statistical functions and Gaussian copula simulation
🧩 How to Run the Project
1. Clone the Repository
git clone https://github.com/g4090/Predicting-Credit-Risk-Capital-using-the-Basel-IRB-Approach-in-Python.git
cd Predicting-Credit-Risk-Capital-using-the-Basel-IRB-Approach-in-Python

2. Install Dependencies
pip install -r requirements.txt


(If you don’t have a requirements.txt file, include the major dependencies manually: pandas, numpy, matplotlib, seaborn, scipy)

3. Open the Notebook
jupyter notebook Predicting_Credit_Risk_Capital_using_the_Basel_IRB_Approach_in_Python.ipynb

4. Run All Cells

Follow the cells sequentially to:

Generate synthetic data

Compute IRB capital

Visualize portfolio capital structure

Run the Gaussian copula simulation

🧾 Example Output

Capital requirement table for each exposure

Visual charts of PD vs Capital intensity

Portfolio capital aggregation results

Correlated loss distribution under Gaussian copula

🧩 Real-World Applications

Risk management teams: Estimating capital adequacy under Basel regulations

Quantitative analysts: Prototyping IRB and credit risk models

Academics / FRM candidates: Understanding capital dynamics under credit risk

Regulatory simulation: Studying the impact of correlation and diversification on capital

📚 Key Insights

The Basel IRB model rewards diversification and penalizes concentration.

Higher correlation and PD raise portfolio capital exponentially.

Quantitative modeling using Python brings transparency and auditability to risk analysis.
