# Prabhat M

Applied statistician, Math & Statistics @ Purdue (BSc, May 2027). I build probabilistic forecasts and grade them in public against live markets. Open to full-time quantitative research, forecasting and risk roles from mid-2027.

### Currently
- **QuantF1** - finishing the methodology paper for arXiv (stat.AP)
- **SIG Predictions Cup** - ran an automated trading system on 230 US midterm contracts (Oct 1 – Nov 4, 2026); finished 458th of 1,969 traders

### Featured

🏭 **Hexaware Technologies** - SLMs & Agentic AI Intern (May – Aug 2026). Shipped a multi-detector statistical anomaly ensemble (robust MAD z-scores, Mahalanobis distance on shrinkage covariance, trajectory deviation), then found the covariance-estimation bias that was mis-scaling the Mahalanobis statistic and halved the false-positive rate at constant recall. Validated on both sides: 12/12 caught at a 1.0% false-positive rate on the classes it was built for, 0/8 on classes held out entirely (it does not transfer to new failure modes), backed by a 688-test suite.

⚽ **[xResidual](https://github.com/Thesavagecoder7784/xResidual)** Pre-registered study of how Kalshi and Polymarket priced the 2026 World Cup, benchmarked against the bookmaker line. Built a 24/7 capture pipeline on both venues, committed eleven falsifiable predictions to a tagged commit before kickoff and graded them in public (5 pass / 2 fail / 4 inconclusive), and built the placebo tests that show a price-discovery estimate can be manufactured by feed-rate asymmetry alone. What held: the market was better calibrated than my pre-registered model on the 72 group games (Brier 0.487 vs 0.503, slope 1.07 vs 0.87; the gap itself is not significant); the visible cross-venue spread is mostly house margin (0.17pp de-vigged, against 5.6% and 2.1% overround); and both books empty at a goal, so only about 9% of goals were harvestable. Tick capture on both venues across 86 of 104 matches. 174 tests, content-hash provenance, every figure reproducible from a clean clone.

🏎️ **QuantF1** Hierarchical Bayesian analysis of driver vs. car in Formula 1 across 76,065 fuel-corrected race laps (2022–25), showing which driver comparisons the data can identify and which it cannot. A driver's absolute, cross-team speed is only weakly identified in this era (prior-dominated in practice): only 9 of 31 drivers changed constructors, leaving a teammate graph with zero independent cycles; leave-one-mover-out swings the driver share across [47.1, 71.0]% while deleting 970 random laps moves it by 0.2 pp. What survives: 14 of 28 teammate pairs credibly separable against a null calling 1.9, validated externally against qualifying gaps. Paper in revision for arXiv (stat.AP); [case study](https://thesavagecoder7784.github.io/projects/quantf1/). Repo opens on submission.

📈 **[TSA-Kalshi](https://github.com/ubean-nn/trading-on-Kalshi-w-ML) (ML@Purdue)** Forecasting for Kalshi's weekly TSA checkpoint contracts. Owned the ARIMA/SARIMAX baseline and walk-forward harness: R² 0.67, 95.9% out-of-sample interval coverage, quarter-Kelly sizing. Finding: retraining frequency matters more than model complexity for this series.

🗳️ **SIG Predictions Cup (Midterms 2026)** Automated trading system for Susquehanna's simulated prediction-market competition for university students: 230 binary House, Senate, governor and chamber-control contracts, priced in real time against Kalshi and Polymarket, run as five services on an Azure VM with a drawdown kill switch and an incident log. Strategy pre-registered before trading scaled; every later change is a dated amendment with a target metric, and two were withdrawn on their own data. Main finding: SIG priced longshots about 4c above the reference venues and favourites about 4c below, against under 1c between Kalshi and Polymarket themselves. Finished 458th of 1,969 traders.

📊 **[Quant-Finance](https://github.com/Thesavagecoder7784/Quant-Finance)** Implementation library: option pricing through exotics, credit risk, factor models, portfolio optimization, and time-series analytics.

🩺 **[Neurosymbolic-AI-Disease-Predictor](https://github.com/Thesavagecoder7784/Neurosymbolic-AI-Disease-Predictor)** Symptom-to-diagnosis inference combining neural pattern recognition with symbolic clinical reasoning. Containerized via Docker.

🎬 **[DeepLearningforMovieRecommendation](https://github.com/Thesavagecoder7784/DeepLearningforMovieRecommendation)** Hybrid recommender combining collaborative and content-based filtering, addressing cold-start and sparsity. Cited in Lavreniuk and Potapova (2025), Applied Information Technologies.

[Website](https://thesavagecoder7784.github.io/) · [LinkedIn](https://www.linkedin.com/in/prabhat-m-237719172/) · [Medium](https://prabhatm27.medium.com/)


## Recent

- **Akuna Capital Virtual Quant Trading Challenge 2026** - 18.00/20, zero bankruptcies across 20 sessions
- **Jump Trading Probability Cup** - better than 80% of forecasters (343 settled forecasts, +2.79 RBP vs. crowd)
- **Hotkeys Holding LLC** - SWE Intern (Feb – May 2025): low-latency RAG retrieval, WebSockets inference pipeline

## Writing

- **QuantF1 series:** [Sharpe](https://prabhatm27.medium.com/the-sharpe-ratio-of-a-driver-what-quant-finance-can-teach-us-about-formula-1-performance-3f99c1f32d8f) · [Sortino](https://prabhatm27.medium.com/the-sortino-ratio-of-a-driver-measuring-controlled-aggression-in-f1-b2ca4dd0029b) · [Execution Profile](https://prabhatm27.medium.com/the-execution-profile-of-a-driver-measuring-performance-beyond-the-results-table-aeda8202f423) · [Alpha](https://prabhatm27.medium.com/the-alpha-of-a-driver-separating-skill-from-machinery-in-formula-1-ebe0f9c099dd) · [Drawdown](https://prabhatm27.medium.com/the-physics-of-failure-measuring-drawdown-recovery-in-formula-1-02a67c73ff13)
- [Beyond Deep Learning: The Rise of Neurosymbolic AI](https://prabhatm27.medium.com/beyond-deep-learning-the-rise-of-neurosymbolic-ai-exploring-the-cutting-edge-hybrid-approach-to-c8e776132c42), Mar 2023

## Selected For

- **Emergent Ventures India** (Tyler Cowen, Mercatus Center): UltraRice, 501(c)(3), $20K+ non-dilutive funding
- **The Knowledge Society 2022**: globally selective youth innovation cohort

## Connect

[Personal site](https://thesavagecoder7784.github.io) · [Medium](https://prabhatm27.medium.com) · [LinkedIn](https://linkedin.com/in/prabhat-m-237719172/) · [X](https://x.com/PrabhatM27)
