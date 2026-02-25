# Epistemic Arbitrage — Computational Proof Notebook

## The Principle of Epistemic Arbitrage

This repository contains a complete computational reproduction and extension of all empirical claims, tables, and figures from the paper "The Principle of Epistemic Arbitrage".

The notebook systematically falsifies the four foundational axioms of classical finance and demonstrates how epistemic arbitrage—exploiting the gap between false paradigms and reality—generates persistent excess returns and survival advantages.

* * *

## Core Thesis

Classical finance rests on four axioms that are empirically false:

| Axiom | Statement | Status |
| --- | --- | --- |
| I | Returns are normally distributed | FALSIFIED |
| II | Volatility is constant | FALSIFIED |
| III | Prices follow a random walk | FALSIFIED |
| IV | Single-factor (CAPM) explains returns | FALSIFIED |

Each falsification creates an epistemic arbitrage opportunity—a persistent excess return available to those who adopt more accurate models.

* * *

## Repository Contents

| File | Description |
| --- | --- |
| epistemic_arbitrage_submission.ipynb | Main computational notebook |
| fig_axiom1_normality.png | Figure 1: Distribution falsification |
| fig_axiom2_volatility.png | Figure 2: Volatility clustering |
| fig_axiom3_hmm.png | Figure 3: HMM regime detection |
| fig_axiom4_factors.png | Figure 4: Factor model comparison |
| fig_bayesian_efficiency.png | Figure 5: Bayesian epistemic efficiency |
| fig_replicator_dynamics.png | Figure 6: Paradigm evolution |
| fig_ltcm_vs_renaissance.png | Figure 7: LTCM vs Renaissance simulation |
| fig_reflexivity.png | Figure 8: Reflexivity/performativity |
| fig_dashboard.png | Summary dashboard |

* * *

## Key Results

### Axiom I: Normality FALSIFIED

| Metric | Value | Implication |
| --- | --- | --- |
| Log-Likelihood Gain (Student-t vs Gaussian) | +1,034 | Student-t fits significantly better |
| EVT-GPD 99% VaR | 8.96% | True tail risk |
| Gaussian 99% VaR | 6.12% | Underestimates risk by 2.84 percentage points |
| Jarque-Bera p-value | ≈ 0 | Overwhelming rejection of normality |

### Axiom II: Constant Volatility FALSIFIED

| Metric | Value |
| --- | --- |
| GARCH(1,1) AIC | 36,404 |
| Constant Vol AIC | 38,737 |
| AIC Improvement | +2,332 |
| Leverage effect coefficient | 0.069 (p=0.014) |
| Hurst exponent | 0.123 (rough volatility) |

### Axiom III: Random Walk FALSIFIED

HMM-Detected Regimes:

| Regime | Frequency | Annualized Volatility |
| --- | --- | --- |
| Bull (Low Vol) | 70.1% | 25.2% |
| Bear (High Vol) | 29.9% | 67.5% |

Ljung-Box test: p < 0.001 indicating significant autocorrelation present

### Axiom IV: CAPM FALSIFIED

| Asset | CAPM R | FF6 R | Gain |
| --- | --- | --- | --- |
| AAPL | 0.089 | 0.089 | +0.0pp |
| MSFT | 0.173 | 0.174 | +0.1pp |
| JPM | 0.242 | 0.243 | +0.1pp |

### Bayesian Epistemic Efficiency

The KL-minimising model (Student-t with 4 degrees of freedom) achieves:

*   Posterior weight converging to 1.0
    
*   Wealth share converging to 1.0
    
*   Epistemic alpha of 0.2453
    

### Replicator Dynamics

Superior paradigm share converges to 1.0 as a theoretical limit.

Historical trajectory shows evolution from Gaussian dominance in the 1960s, to statistical models in the 1980s, to AI and machine learning paradigms emerging in the 2020s.

### LTCM vs Renaissance Simulation

| Metric | LTCM (Gaussian) | Renaissance (Student-t) |
| --- | --- | --- |
| Leverage | 0.34x | 0.21x |
| Ruin probability | 0.0% | 0.0% |
| Median final wealth | 0.998 | 0.999 |

Note: Simulation uses t-distribution with 4 degrees of freedom. Higher leverage differentials emerge with heavier tails.

### Cox PH Survival Analysis

| Variable | Hazard Ratio | Interpretation |
| --- | --- | --- |
| Tail-aware | 0.526 | 47.4 percent lower liquidation risk |
| Leverage | 1.374 | 37.4 percent higher risk per unit |
| Age (log) | 0.810 | Protective effect |

### Reflexivity

*   External paradigm share converges to 1.0
    
*   Data generating process shift converges to lambda times delta\_f, an endogenous fixed point
    

* * *

## Requirements

text

numpy
pandas
matplotlib
scipy
statsmodels
yfinance
arch
hmmlearn
scikit-learn
lifelines
pandas\_datareader

Install with:

text

pip install -r requirements.txt

* * *

## Usage

Run the entire notebook to reproduce all results:

text

jupyter notebook epistemic\_arbitrage\_submission.ipynb

Or execute specific sections:

| Section | Content |
| --- | --- |
| Section 2 | Axiom I — Normality falsification |
| Section 3 | Axiom II — Volatility clustering |
| Section 4 | Axiom III — HMM regime detection |
| Section 5 | Axiom IV — Factor models |
| Section 6 | Bayesian efficiency simulation |
| Section 7 | Replicator dynamics |
| Section 8 | LTCM vs Renaissance Monte Carlo |
| Section 9 | Cox PH survival analysis |
| Section 10 | Reflexivity simulation |
| Section 11 | Summary dashboard |

* * *

## Data Sources

| Data | Source |
| --- | --- |
| S&P 500, AAPL, MSFT, JPM | Yahoo Finance via yfinance |
| Fama-French factors | Ken French Data Library via pandas_datareader |

Date range: 1993-01-01 to 2024-12-31

* * *

## Output Files

All figures are saved as PNG files in the working directory:

text

fig\_axiom1\_normality.png
fig\_axiom2\_volatility.png
fig\_axiom3\_hmm.png
fig\_axiom4\_factors.png
fig\_bayesian\_efficiency.png
fig\_replicator\_dynamics.png
fig\_ltcm\_vs\_renaissance.png
fig\_reflexivity.png
fig\_dashboard.png

* * *

## License

This project is provided for academic research purposes. All code is open-source under the MIT License.

* * *

## Keywords

epistemic arbitrage, Bayesian model averaging, replicator dynamics, GARCH, HMM, Fama-French, Cox proportional hazards, LTCM, Renaissance Technologies, reflexivity, performativity

* * *

_Last updated: February 2025_
