# Regime-Aware Volatility Modeling using Neural Representations

This project explores non-stationary financial time series by modeling market volatility
under different regimes.

Instead of predicting prices or building trading strategies, the focus is on:
- understanding volatility behavior
- identifying latent market regimes
- evaluating regime-aware machine learning models

## Approach
- Statistical analysis of returns and volatility
- Classical baselines (Naive, EWMA, Random Forest)
- LSTM-based neural representation learning
- Regime detection via clustering
- Regime-aware volatility forecasting

## Key Takeaways
- Volatility exhibits strong regime-dependent behavior
- Neural networks are effective for representation learning rather than direct prediction
- Regime-aware models show improved robustness during high-volatility periods

## Limitations
- Single asset analysis
- Simple clustering-based regime detection

## Future Work
- Multi-asset extensions
- Probabilistic volatility forecasting
- Online regime adaptation
