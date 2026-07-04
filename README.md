# Hi, I'm Oleksandr (Alex) Nykonovych 👋

**Applied AI Engineer** building at the intersection of LLMs, crypto, and financial data.
Dublin, Ireland · BComm Finance + Data Analytics @ University College Dublin · CFA Level I candidate

I ship AI products end-to-end: from PRDs and database schemas to deployed, tested systems running in production. Most of my day-to-day work is under NDA (described below), so this profile shows the personal and research side of what I build.

---

## 🔒 What I build at work (private / NDA)

**Alpha Track** — Co-founder & Product Lead *(Dec 2024 – present)*
AI-powered crypto intelligence platform on Telegram. I designed and built a multi-LLM pipeline ingesting 1,000+ Telegram channels, media outlets, and on-chain sources through a chained architecture: spam/relevance filtering, categorization, summarization, and a custom sentiment / opinion-emotion classification system — cutting irrelevant content by 65% and manual research time by 90%. Full-stack ownership: model orchestration (direct API calls, no frameworks), latency optimization for near-real-time market signals, and production infrastructure (Python, PostgreSQL, Telethon/Pyrogram, self-managed VPS). Digests delivered in English, Russian, and Ukrainian.

**Fish Network (Iron Key Capital)** — Product Lead & AI Software Developer *(Sep 2025 – present)*
Tokenized on-chain neo-investment fund on Coinbase BASE (USDC/ETH smart contracts), structured around SEC-eligible crowdfunding frameworks (Reg CF, Reg D). I authored the full PRD and technical specification — roles/permissions, lifecycle state machines, Prisma/PostgreSQL schemas, API contracts — and personally shipped the AI layer: a Telegram agent and an ElevenLabs voice agent that handled 1,000+ calls and surfaced 50 qualified investor leads.

**PointPay CEX** — Business Development & Listing Manager *(2025 – 2026)*
Evaluated 200+ token projects for exchange listing: due diligence on fundamentals, liquidity depth, and tokenomics.

*Code for these is private under NDA — happy to walk through the architecture in an interview.*

---

## 🛠 Selected projects

| Project | What it is | Stack |
|---|---|---|
| **weather-arb** | Prediction-market arbitrage engine for Polymarket: weather/economics/sports oracles, CLOB client on Polygon, Kelly-criterion sizing, Telegram alerting | Python, Polygon, FRED API |
| **crypto-volatility-engine** | Realized-volatility + GARCH forecasting service for crypto with signal generation, dashboard, and scheduled briefings | Python, statsmodels, PostgreSQL |
| **btc-price-research** | BTC price-prediction research: OLS, Granger causality, multi-timeframe macro/forex correlation studies | Python, statsmodels, scikit-learn, ccxt |
| **quant-portfolio-toolkit** | Portfolio tracker with Monte Carlo simulation, efficient frontier, multi-factor models, and FinBERT news sentiment | Python, scipy, transformers |
| **football-analytics-bot** | Automated football statistics & prediction system with LLM-generated multi-language content and a Remotion/AWS Lambda video pipeline | Python (async), PostgreSQL, Anthropic/Gemini, AWS |
| **ton-gift-analytics** | Async data library for TON gift/NFT market data with Dune Analytics integration | Python, pydantic, Dune API |
| **llm-opinion-emotion-classifier** | Prompt-engineering spec for a FACT/OPINION/EMOTION classifier for crypto messages — 96.7% accuracy on a labeled validation set | LLM APIs, JSON schema |

Some projects are working prototypes rather than polished products — each README states its status honestly.

## 🎓 University research (UCD)

Collected in **ucd-quant-research**:
- **Econometrics of Financial Markets** — crypto returns & CAPM analysis, GARCH-family volatility forecasting
- **Machine Learning for Statistics** — supervised-learning comparison (logistic regression, SVM, random forests) with AU-ROC evaluation, in R
- **Investment & Portfolio Management** — covariance/correlation structure and investment-opportunity-set construction
- **Quantum computing** — density-operator simulation of a phase-flip repetition code in NumPy

## 📫 Contact

- Email: alexnykonovych@gmail.com
- LinkedIn: [linkedin.com/in/alex-nykonovych](https://linkedin.com/in/alex-nykonovych)
- Telegram: [@cheffalex](https://t.me/cheffalex)
