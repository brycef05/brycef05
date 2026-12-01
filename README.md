# Hi, I'm Bryce 👋

I build **quantitative research and algorithmic trading systems**: backtesting engines,
market-data pipelines, and live execution infrastructure — plus AI systems and automation.
I care about getting the statistics right before risking capital.

My north star: serious systems in service of meaningful problems. I'd rather ship one
well-engineered tool a real organization can use than ten flashy demos.

---

### 📈 Quantitative research & trading

**[Algorithmic Trading Infrastructure](https://github.com/brycef05/algorithmic-trading-case-study)**
How I engineer reliable backtesting, data, and execution infrastructure for algorithmic
trading — the architecture and the hard parts, without the proprietary strategy.

**[Daily Equity-Screening Pipeline](https://github.com/brycef05/equity-screener-case-study)**
A scheduled pipeline that scans the US equity universe daily, scores it through a
multi-stage process, and produces a ranked shortlist — without the proprietary scoring logic.

**[Probability & Edge Simulations](https://github.com/brycef05/python-practice)**
Monte Carlo notebooks that model trading edges in games of chance: market-making against
mispriced dice quotes, trading card draws against the true remaining-deck expectation, and
Hi-Lo blackjack counting with a bet spread. Measured with profit factor, win rate,
regression alpha, and t-statistics.
`Python · NumPy · pandas · matplotlib · Jupyter`

**How I approach research**
- **Pre-register, then test.** Hypotheses, parameters, and pass/fail gates are fixed
  before results are seen; a final holdout stays sealed until the end.
- **Beat a control, not just zero.** Every candidate is compared against a random-entry
  baseline so noise doesn't pass for edge.
- **Costs are part of the strategy.** Commissions, fees, and slippage are modelled
  explicitly — most "edges" don't survive them.
- **Broker truth over backtest truth.** Live results are reconciled against the broker's
  own records.

---

### 🌲 AI & public-interest work

**[Community, Forestry & Conservation Intelligence Toolkit](https://github.com/brycef05/conservation-intelligence-toolkit)**
AI tools that turn dense reports, grants, meetings, and research into clear, actionable
summaries for under-resourced rural and conservation organizations — with human review
built in, an evaluation harness, `mypy --strict`, and CI. Runs offline with no API key.
`Python · Claude · Pydantic · responsible-AI · evaluation`

**[Rural Banking Transformation Network (RBTN)](https://github.com/brycef05/rural-banking-transformation-network)**
An open-source modernization framework helping community and agricultural banks and
credit unions adopt AI, cybersecurity, digital banking, and analytics affordably —
costed roadmaps, a maturity model, vendor scorecards, SOPs, and ROI calculators.
`strategy · banking · risk · ROI analysis · agriculture`

**[RACH — Rural America Community Health](https://github.com/brycef05/RACH)**
An open-source platform and operating toolkit for launching affordable,
volunteer-powered community fitness centers in small rural American towns.
`Next.js · TypeScript · Prisma · public-interest`

---

### 🛠️ What I'm working on

- **Systematic futures trading** — research, backtesting, and live execution
  infrastructure (private; see the
  [public case study](https://github.com/brycef05/algorithmic-trading-case-study)).
- **Quantitative research methods** — probability, simulation, and statistical testing
  of trading ideas.
- **AI applications with Claude** — agents, document workflows, and evaluation harnesses.

### 🧭 How I work

- **Evidence before conviction.** If it doesn't survive costs and a control, it isn't an edge.
- **Make the boundary testable.** External services (brokers, data vendors, models) sit
  behind interfaces so the system runs — and is tested — offline.
- **Responsible by default.** When software informs decisions about money, land, or
  safety, human review and honesty about limitations are features, not afterthoughts.
- **Typed, tested, documented.** `mypy --strict`, real coverage, docs for technical *and*
  non-technical readers.

### 🧰 Toolbox

**Quant:** NumPy · pandas · matplotlib · Jupyter · Monte Carlo simulation · backtesting · statistical testing
**Languages:** Python · TypeScript/JavaScript · SQL
**Engineering:** clean architecture · Pydantic · pytest · ruff · mypy · GitHub Actions (CI/CD)
**AI/LLM:** Claude / Anthropic API · structured outputs · evaluation & LLM-as-judge
**Domains:** quantitative finance · futures & equities · data pipelines · conservation tech

### 📫 Reach me

- 📧 brycefrenzel@icloud.com
- 💼 [LinkedIn](https://www.linkedin.com/in/bryce-frenzel-726520292/)
