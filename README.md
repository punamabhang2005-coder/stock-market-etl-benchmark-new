# stock-market-etl-benchmark-new
# Stock Market ETL Framework, Data Marts, Clustering and ML vs. Deep Learning Benchmark

## Research Question
How can we build an automated Stock Market ETL and Data Mart framework
(comparing Dependent vs. Independent sector data marts), cluster stocks by
real market behaviour, and benchmark Traditional ML vs. Neural Networks vs.
Deep Learning to prove which model actually outperforms and why?

## Scope
1. ETL pipeline for Nifty 500 / S&P 500 (Python + PostgreSQL or DuckDB)
2. Dependent vs. Independent sector data mart comparison
3. Behaviour-based clustering (hierarchical correlation, DTW K-Means, HDBSCAN)
4. Benchmark: XGBoost/LightGBM vs. MLP vs. LSTM/GRU/Transformer
5. Walk-forward validation (no random splits)
6. Metrics: directional accuracy, RMSE/MAE, Sharpe ratio, max drawdown, compute cost

## Status
- [x] Research proposal (see docs/)
- [ ] ETL pipeline
- [ ] Data marts
- [ ] Clustering
- [ ] Model benchmark

## Setup
pip install -r requirements.txt

## Team
Add team member names here.
