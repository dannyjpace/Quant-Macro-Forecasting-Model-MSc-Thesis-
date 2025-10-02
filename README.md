# Dynamic Macro-Informed Asset Allocation: Integrating Central Bank Sentiment and Time-Varying Correlations

MSc Thesis in Quantitative Finance  
Author: Daniel J. Pace  
Period: 2013-2024  

## Abstract

This repository contains the complete implementation of a dynamic asset allocation framework that integrates FOMC sentiment analysis, macroeconomic forecasting, and time-varying correlation modeling. The strategy achieved a Sharpe ratio of 1.113 with maximum drawdown of -4.97% over an 11.75-year backtest period, outperforming both static mean-variance (1.018) and equal-weight (0.484) benchmarks.

## Research Question

Can a systematic integration of Federal Reserve communication sentiment, geopolitical risk indicators, and dynamic correlation modeling improve risk-adjusted portfolio returns compared to traditional allocation methods?

## Methodology

The framework consists of four integrated layers:

### Layer 1: Macroeconomic Forecasting
- ARIMA models for GDP growth, inflation, and unemployment
- Exogenous variables: FOMC sentiment indices and geopolitical risk (GPR)
- Test period: 2020-2024
- Key finding: FOMC sentiment improved unemployment forecasts by 4.78% RMSE

### Layer 2: Asset Sensitivity Estimation
- Rolling 36-month regressions linking asset returns to macro variables
- Nine asset classes: US equity, developed ex-US equity, China equity, emerging markets, US Treasuries (20Y, 7-10Y), gold, commodities, USD
- Average R² of 25-30% demonstrates significant explanatory power of macro factors

### Layer 3: Risk Modeling (DCC-GARCH)
- Univariate GARCH(1,1) models for each asset's volatility
- Dynamic Conditional Correlation for time-varying correlation matrices
- 177 monthly covariance matrices (2010-2024)
- Crisis detection: 18 months identified with elevated correlation regimes

### Layer 4: Portfolio Optimization
- Monthly mean-variance optimization incorporating macro forecasts
- Constraints: long-only, maximum 40% allocation per asset
- Three strategies compared: equal-weight, static MV, dynamic macro-informed

## Key Results

| Strategy | Sharpe Ratio | Annual Return | Annual Vol | Max Drawdown |
|----------|--------------|---------------|------------|--------------|
| Equal Weight | 0.484 | 4.01% | 8.28% | -16.87% |
| Static MV | 1.018 | 2.90% | 2.85% | -3.88% |
| **Dynamic Full** | **1.113** | **3.66%** | **3.29%** | **-4.97%** |

The dynamic strategy delivered 9% higher risk-adjusted returns than static mean-variance while maintaining comparable volatility. Maximum drawdown was 71% lower than equal-weight allocation.

## Data Sources

- **FOMC Minutes**: 204 documents (2000-2025) from Federal Reserve website
- **Macroeconomic Data**: FRED (Federal Reserve Economic Data)
- **Geopolitical Risk**: Caldara-Iacoviello GPR Index
- **Asset Returns**: Monthly total returns for 9 asset class ETFs (2007-2024)
- **Sentiment Lexicon**: Loughran-McDonald Financial Dictionary (2020 edition)

## Repository Structure

├── data/
│   ├── processed/
│   │   ├── master_dataset_complete.csv      # Integrated macro + sentiment data
│   │   ├── forecasting/                     # ARIMA targets and exogenous vars
│   │   └── sentiment/                       # FOMC sentiment time series
│   └── lexicons/                            # Loughran-McDonald dictionaries
├── notebooks/
│   ├── Layer_1_Macro_Forecasting.ipynb
│   ├── Layer_2_GARCH.ipynb
│   ├── Layer_3_Portfolio_Optimization.ipynb
│   └── Visualisation.ipynb
└── results/
├── forecasts/                           # ARIMA model outputs
├── sensitivities/                       # Rolling regression betas
├── risk_models/                         # DCC-GARCH correlations
├── portfolio/                           # Strategy returns and weights
└── figures/                             # Publication-ready visualizations

## Replication Instructions

### Requirements
```bash
pandas>=1.5.0
numpy>=1.23.0
statsmodels>=0.13.0
arch>=5.3.0
scipy>=1.9.0
scikit-learn>=1.1.0
matplotlib>=3.5.0
seaborn>=0.11.0

## Execution Order

1. **Data Processing**: `data/processed/data_processing.ipynb`
2. **FOMC Sentiment Extraction**: `data/processed/FOMC_Extraction.ipynb`
3. **Layer 1 - Macro Forecasting**: `notebooks/Layer_1_Macro_Forecasting.ipynb`
4. **Layers 2-3 - Sensitivities & Risk Models**: `notebooks/Layer_2_GARCH.ipynb`
5. **Layer 4 - Portfolio Optimization**: `notebooks/Layer_3_Portfolio_Optimization.ipynb`
6. **Results Visualization**: `notebooks/Visualisation.ipynb`

---

## Key Findings

### FOMC Sentiment Analysis

- Processed 204 FOMC minutes using enhanced Loughran-McDonald lexicon
- Extracted seven sentiment dimensions: net sentiment, positive/negative percentages, uncertainty, dovish/hawkish tone
- Validation against known economic events (2001 recession, 2008 crisis, 2020 COVID, 2022 inflation) confirmed accuracy

### Asset Sensitivities

- Fed funds rate shows strongest negative relationship with equities (-0.066 to -0.142)
- Dovish FOMC tone positively impacts US equity (+0.230) but negatively affects bonds (-0.122)
- China equity demonstrates unique sensitivity profile, supporting diversification case
- Geopolitical risk (GPR) shows minimal direct return impact but influences through volatility channels

### Correlation Dynamics

- US equity correlates 0.85 with developed markets but only 0.51 with China
- Bonds maintain negative correlation (-0.21), providing reliable diversification
- Crisis periods show correlation increases, captured effectively by DCC model
- Gold exhibits near-zero correlation (0.06) but high variability (std=0.164)

---

## Limitations

This research acknowledges several constraints:

1. **Sample Period**: Backtest spans 2013-2024, excluding pre-GFC markets. Results may not generalize to different macroeconomic regimes.

2. **Forecast Performance**: ARIMA improvements from sentiment were modest for GDP and inflation. Main value derived from dynamic risk modeling rather than point forecasts.

3. **Transaction Costs**: Implementation assumes frictionless monthly rebalancing. Real-world costs would reduce absolute returns, though relative performance comparisons remain valid.

4. **Data Frequency**: Monthly rebalancing may miss intra-month regime shifts. Higher-frequency data could improve responsiveness.

5. **GPR Impact**: Geopolitical risk index showed limited direct predictive power for returns, though it may operate through alternative channels not captured in this framework.

---

## Theoretical Contributions

1. **Integration Framework**: Demonstrates that central bank communication sentiment and dynamic correlation modeling are complementary rather than substitutes.

2. **Sentiment Validation**: Provides robust methodology for extracting and validating policy sentiment from unstructured central bank communications.

3. **Crisis Management**: Shows that time-varying correlation models can identify regime shifts in real-time, enabling proactive risk management.

4. **Practical Implementation**: Offers complete, replicable quantitative framework suitable for institutional asset allocation.

---

## Future Research Directions

- Extension to higher-frequency data and intraday rebalancing
- Incorporation of additional central banks (ECB, BoJ, PBoC) for global portfolios
- Machine learning approaches to sentiment extraction and return prediction
- Transaction cost modeling and capacity constraints
- Out-of-sample validation on post-2024 data

---

## References

Key academic papers informing this research:

- Caldara, D., & Iacoviello, M. (2022). Measuring Geopolitical Risk. *American Economic Review*
- Loughran, T., & McDonald, B. (2011). When is a Liability not a Liability? *Journal of Finance*
- Engle, R. (2002). Dynamic Conditional Correlation. *Journal of Business & Economic Statistics*
- Chen, N.-F., Roll, R., & Ross, S. (1986). Economic Forces and the Stock Market. *Journal of Business*

---

## Citation

If you use this code or methodology in your research, please cite:
