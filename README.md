# Tarun Chaudhary

**Data Scientist · Machine Learning Engineer** · BS in Data Science, IIT Madras · Bengaluru, India

I build ML systems end to end: data ingestion, feature engineering, models evaluated on held-out data, and the API or dashboard that puts them in front of a user. My work is mostly applied NLP, biosignal classification, experimentation/causal analytics, and quantitative finance.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tarun-chaudhary-5812bb326)
[![Email](https://img.shields.io/badge/Email-tarunn1510%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:tarunn1510@gmail.com)

---

## Selected work

| Project | What it does | Stack | Evidence |
|---|---|---|---|
| [**SIF-Precursor-Intelligence**](https://github.com/Tarun-015/SIF-Precursor-Intelligence) | NLP engine that flags Serious-Injury-and-Fatality precursors in industrial safety reports, maps them to IOGP Life-Saving Rules, and correlates them with predictive-maintenance telemetry (AI4I 2020, MetroPT). Smart India Hackathon PS 26165. | FastAPI, scikit-learn (TF-IDF + LR), hybrid lexical/semantic/rule scoring, React | ~11.6k LOC, **540 automated checks** across data, NLP, API contract and integration |
| [**SleepSense**](https://github.com/Tarun-015/SleepSense) | Sleep-stage classification (W / N1 / N2 / N3 / REM) from raw Sleep-EDF EEG: 30-s epoching, Welch band powers, Hjorth parameters, subject-grouped CV. | MNE, SciPy, scikit-learn (SVM, RF), Streamlit | Held-out subject: **macro-F1 0.73, Cohen's κ 0.79** |
| [**BTC-ATM-Short-Straddle**](https://github.com/Tarun-015/BTC-ATM-Short-Straddle) | Automated BTC options short-straddle: ATM instrument selection, quote monitoring, position and risk management, paper/simulated execution. | NautilusTrader, Bybit Testnet, SQLite, Streamlit, Plotly, pytest | ~6.4k LOC, 14 test modules, testnet-only and dry-run by default |
| [**ABlytics**](https://github.com/Tarun-015/ABlytics) | Experiment-analytics platform: manual and GA4-sourced A/B tests, two-proportion z-tests, power analysis, funnel comparison, ship/no-ship verdicts. | Python, statsmodels, GA4 Data API, SQLAlchemy, Streamlit | ~3.9k LOC, modular engine (schema → validation → metrics → stats) |
| [**AI-Voice-Room**](https://github.com/Tarun-015/AI-Voice-Room) | Real-time multi-user voice room with two LLM agents: speaker-aware transcripts, shared memory, response routing, barge-in handling, Hindi/Hinglish output. | LiveKit, Deepgram STT, Gemini, ElevenLabs TTS | Streaming STT → router → LLM → TTS pipeline |
| [**NBFC monetary-policy transmission**](https://github.com/Tarun-015/monetary-policy-nbfc-transmission-india) | Econometric study of how RBI repo-rate changes pass through to NBFC lending, FY2019–24. | Python, statsmodels (lagged pooled OLS) | Strongest effect at a 2-quarter lag (Wald F = 7.76, p = 0.006); selected for publication, GAEE India 2026 |

<details>
<summary><b>More projects</b></summary>

- [OIL-Safety-Intelligence](https://github.com/Tarun-015/OIL-Safety-Intelligence): hazard, barrier and IOGP-rule extraction from safety narratives, plus asset and workforce readiness scoring (IIT Madras internal round).
- [ThinkX Data Science Hackathon (IIT Kharagpur)](https://github.com/Tarun-015/ThinkX_Kharagour_Data_Science_Hackathon_2026): embedding-based classifier that checks whether a character's action is consistent with the full novel.
- [EconVerse](https://github.com/Tarun-015/EconVerse): turn-based multiplayer macroeconomic simulation with a FastAPI backend.
- [Global E-Commerce Supply Chain Analysis](https://github.com/Tarun-015/Global-E-Commerce-Supply-Chain-Analysis), [EV Industry Analysis](https://github.com/Tarun-015/EV-Industry-Analysis), [India's Rice Economy](https://github.com/Tarun-015/India-s-rice-economy): analytics and BI case studies.

</details>

---

## Research

- **Impact of RBI policy-rate changes on NBFC lending behaviour, 2018–2024.** Selected for publication, *GAEE India Chapter Journal 2026*.
- **From prediction to prescription: an explainable-AI framework for retail demand forecasting and cost-aware inventory decisions.** Abstract accepted, *GLOGIFT 2027*.
- **Beyond compliance: corporate accountability and customer-data protection in third-party AI and fintech partnerships in Indian banking.** Abstract accepted, *GLOGIFT 2027*.
- Cybersecurity research abstract selected at *FINCON 2025*.

---

## Toolkit

**ML / DS:** Python · NumPy · pandas · scikit-learn · statsmodels · SciPy · MNE · NLP (TF-IDF, embeddings, rule-based extraction) · time-series and econometrics · A/B testing
**Engineering:** FastAPI · SQL (PostgreSQL, MySQL, SQLite) · SQLAlchemy · pytest · Git · Linux · GitHub Actions
**Apps and viz:** Streamlit · React · Plotly · Matplotlib · Power BI
**LLM / voice:** Gemini API · LiveKit · Deepgram · ElevenLabs

---

## Recognition

- Winner, Best Case Study, **International Case Conference 2026** (field included MBA and PhD entrants)
- Zonal Winner, **Code for Bharat** · National Finalist, **SHIELD 1.0** (2025)
- Top 10, Power BI datathon (South India) · Finalist, IIT Kharagpur GTM product case
- Winner, case competitions at IIT BHU and IIM Kashipur (5 national case wins in total)
