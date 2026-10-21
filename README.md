# Prabhat M

Math & Statistics @ Purdue (BSc, May 2027). Quantitative finance, prediction markets, sports analytics, and applied ML. Open to full-time quant trading and research roles, 2027.

### Currently
- **SIG Predictions Cup** - automated trading system on 230 US midterm contracts, live Oct 1 – Nov 4, 2026
- **QuantF1** - methodology paper in revision, targeting stat.AP (Fall 2026)

*Previously: SLMs & Agentic AI Intern, Hexaware Technologies (May – Aug 2026).*

### Featured

🗳️ **SIG Predictions Cup (Midterms 2026)** Automated trading system for Susquehanna's prediction-market tournament: 230 binary House, Senate, governor and chamber-control contracts, priced in real time against Kalshi and Polymarket. Four books with separate jobs (passive maker, threshold sniper with recycled exits, pair arbitrage, election-night caller), run as five services on an Azure VM with per-account rate-limit budgets, national-swing exposure floors, a drawdown kill switch and a phone-alert watchdog. Strategy pre-registered and locked before trading scaled; every later change is a dated amendment with a target metric and review date, and two were withdrawn on their own data. Main finding: SIG priced longshots about 4c above the reference venues and favourites about 4c below, against under 1c between Kalshi and Polymarket themselves. The gap mean-reverts around 4c (daily sd 1.1c), and it is also the system's main risk factor: it marks held favourites down until settlement. 81 tests and a 19-entry incident log. Final results after settlement (Nov 2026).

⚽ **[xResidual](https://github.com/Thesavagecoder7784/xResidual)** Pre-registered study of how Kalshi and Polymarket priced the 2026 World Cup, benchmarked against the bookmaker line. Eleven falsifiable predictions committed to a tagged commit before kickoff and graded in public: 5 pass / 2 fail / 4 inconclusive. The market was better calibrated than my pre-registered model (Brier 0.487 vs 0.503, calibration slope 1.07 vs 0.87; the gap itself is not significant). The visible cross-venue spread is mostly house margin (0.17pp de-vigged, against 5.6% and 2.1% overround), and the tournament's entire cross-venue arbitrage held about $38 of profit on $4,855 of capacity. At a goal the price moves a median 12.0¢, but both books empty, so only about 9% of goals were harvestable. Tick capture on both venues across 86 matches. A September audit withdrew one result, the cross-venue lead-lag finding, as a sampling artifact; the correction is in the repo. 142 tests, content-hash provenance, every figure reproducible from a clean clone.

🏎️ **QuantF1** Hierarchical Bayesian analysis of driver vs. car in Formula 1 across 76,065 fuel-corrected race laps (2022–25). Main result: cross-team driver skill is structurally non-identified in this era. Only 9 of 31 drivers changed constructors, leaving a teammate graph with zero independent cycles; leave-one-mover-out swings the driver share across [47.1, 71.0]% while deleting 970 random laps moves it by 0.2 pp. What survives: 14 of 28 teammate pairs credibly separable against a null calling 1.9, validated externally against qualifying gaps. States plainly what the data cannot support rather than forcing a point estimate. Paper in revision, targeting stat.AP (Fall 2026). Repo opens on submission.

📊 **[Quant-Finance](https://github.com/Thesavagecoder7784/Quant-Finance)** Implementation library: option pricing through exotics, credit risk, factor models, portfolio optimization, and time-series baselines benchmarked against Kalshi markets, with a paper-trading harness built on GitHub Actions.

📈 **[TSA-Kalshi](https://github.com/ubean-nn/trading-on-Kalshi-w-ML) (ML@Purdue)** Forecasting for Kalshi's weekly TSA checkpoint contracts. Owned the ARIMA/SARIMAX baseline and walk-forward harness: R² 0.67, 95.9% out-of-sample interval coverage, quarter-Kelly sizing. Finding: retraining frequency matters more than model complexity for this series.

🩺 **[Neurosymbolic-AI-Disease-Predictor](https://github.com/Thesavagecoder7784/Neurosymbolic-AI-Disease-Predictor)** Symptom-to-diagnosis inference combining neural pattern recognition with symbolic clinical reasoning. Containerized via Docker with CI/CD for reproducible deployment.

🎬 **[DeepLearningforMovieRecommendation](https://github.com/Thesavagecoder7784/DeepLearningforMovieRecommendation)** Hybrid recommender combining collaborative and content-based filtering, addressing cold-start and sparsity. Cited in Lavreniuk and Potapova (2025), Applied Information Technologies.

[Website](https://thesavagecoder7784.github.io/) · [LinkedIn](https://www.linkedin.com/in/prabhat-m-237719172/) · [Medium](https://prabhatm27.medium.com/)


## Recent

- **Jump Trading Probability Cup** - top 20% of forecasters (343 settled forecasts, +2.8 RBP vs. crowd)
- **Hotkeys Holding LLC** - SWE Intern (Feb – May 2025): low-latency RAG retrieval, WebSockets inference pipeline

## Writing

- **QuantF1 series:** [Sharpe](https://prabhatm27.medium.com/the-sharpe-ratio-of-a-driver-what-quant-finance-can-teach-us-about-formula-1-performance-3f99c1f32d8f) · [Sortino](https://prabhatm27.medium.com/the-sortino-ratio-of-a-driver-measuring-controlled-aggression-in-f1-b2ca4dd0029b) · [Execution Profile](https://prabhatm27.medium.com/the-execution-profile-of-a-driver-measuring-performance-beyond-the-results-table-aeda8202f423) · [Alpha](https://prabhatm27.medium.com/the-alpha-of-a-driver-separating-skill-from-machinery-in-formula-1-ebe0f9c099dd) · [Drawdown](https://prabhatm27.medium.com/the-physics-of-failure-measuring-drawdown-recovery-in-formula-1-02a67c73ff13)
- [Beyond Deep Learning: The Rise of Neurosymbolic AI](https://prabhatm27.medium.com/beyond-deep-learning-the-rise-of-neurosymbolic-ai-exploring-the-cutting-edge-hybrid-approach-to-c8e776132c42), Mar 2023

## Selected For

- **Emergent Ventures India** (Tyler Cowen, Mercatus Center): UltraRice, 501(c)(3), $20K+ non-dilutive funding
- **The Knowledge Society 2022**: globally selective youth innovation cohort

## Connect

[Personal site](https://thesavagecoder7784.github.io) · [Medium](https://prabhatm27.medium.com) · [LinkedIn](https://linkedin.com/in/prabhat-m-237719172/) · [X](https://x.com/PrabhatM27)
