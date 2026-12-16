<p align="center">
  <a href="https://goalprior.com">
    <img src="./assets/hero-banner.png" alt="GoalPrior — Pure 31-Year Historical Football Probability & IPF Team Power Rating Engine" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://goalprior.com"><img src="https://img.shields.io/badge/Live_Workbench-goalprior.com-0284c7?style=flat-square" alt="goalprior.com" /></a>
  <a href="https://doi.org/10.5281/zenodo.25238369"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25238369.svg" alt="DOI 10.5281/zenodo.25238369" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=goalprior"><img src="https://img.shields.io/badge/Official_MCP_Registry-com.goalprior%2Fmcp-10b981?style=flat-square" alt="Official MCP Registry" /></a>
  <a href="https://pypi.org/project/goalprior/"><img src="https://img.shields.io/pypi/v/goalprior?style=flat-square&color=3775a9&label=PyPI%20goalprior" alt="PyPI goalprior" /></a>
  <a href="https://jsr.io/@goalprior/math"><img src="https://jsr.io/badges/@goalprior/math?style=flat-square" alt="JSR @goalprior/math" /></a>
  <a href="https://www.npmjs.com/package/@goalprior/math"><img src="https://img.shields.io/npm/v/@goalprior/math?style=flat-square&color=cb3837&label=npm%20%40goalprior%2Fmath" alt="npm @goalprior/math" /></a>
  <a href="https://www.npmjs.com/package/goalprior-mcp"><img src="https://img.shields.io/npm/v/goalprior-mcp?style=flat-square&color=cb3837&label=npm%20goalprior-mcp" alt="npm goalprior-mcp" /></a>
  <a href="https://github.com/gmhdsj/goalprior-agent-starter/pkgs/container/goalprior-mcp"><img src="https://img.shields.io/badge/OCI_Container-ghcr.io%2Fgmhdsj%2Fgoalprior--mcp-2496ed?style=flat-square&logo=docker&logoColor=white" alt="GHCR goalprior-mcp" /></a>
  <a href="https://www.npmjs.com/package/dsh-goalprior"><img src="https://img.shields.io/npm/v/dsh-goalprior?style=flat-square&color=2563eb&label=npm%20dsh-goalprior" alt="npm dsh-goalprior" /></a>
  <a href="https://goalprior.com/methodology"><img src="https://img.shields.io/badge/93.5k_Blind_Log--Loss-1.02347-f59e0b?style=flat-square" alt="Out-of-sample Log-Loss 1.02347" /></a>
  <a href="https://x.com/GoalPrior_com"><img src="https://img.shields.io/badge/X-@GoalPrior__com-0f172a?style=flat-square" alt="X @GoalPrior_com" /></a>
</p>

**GoalPrior (球尺 · [goalprior.com](https://goalprior.com))** is an independent historical football statistical rating and objective probability engine built exclusively from **625,028 completed global matches (1995–2026)** across **13,762 canonical trilingual teams (`EN` / `zh-CN` / `zh-HK`)** and **853 competitions**.

- **100% Pure Score-Driven Prior**: Connected-Graph Time-Decayed IPF ($\alpha / \beta$, 255-day half-life) + Hierarchical Empirical Bayes competition-tier shrinkage + competition home advantage ($\gamma$) + $16\times 16$ Dixon-Coles low-score correlation matrix ($\rho = -0.11$). **Zero commercial price feeds are ever ingested.**
- **Cryptographically Auditable**: Strict 5-year out-of-sample blind verification across **93,577 league matches** (`Log-Loss 1.02347`, outperforming legacy baseline across `74.6%` of competitions) + daily pre-match `SHA-256` seals verifiable via browser `WebCrypto`.

---

### Connect GoalPrior to Any AI Agent in 30 Seconds (Zero API Keys)

```bash
# 1. Agent Skill (Claude Code / Cursor / Codex / Windsurf / Copilot / OpenClaw)
npx skills add gmhdsj/goalprior-agent-starter

# 2. Remote Streamable HTTP MCP (Claude Code CLI / Cursor / VS Code / LobeChat)
claude mcp add --transport http goalprior https://goalprior.com/mcp

# 3. Zero-Dependency Python & TypeScript Quant SDKs + stdio / OCI Container MCP (PyPI, JSR, npm & GHCR)
pip install goalprior
npx jsr add @goalprior/math
npm install @goalprior/math
uvx goalprior
npx -y goalprior-mcp
docker run -i --rm ghcr.io/gmhdsj/goalprior-mcp:latest

# 4. Google Gemini CLI Extension & DeepSeek Harness (dsh) Native Plugin
gemini extensions install https://github.com/gmhdsj/goalprior-agent-starter
dsh plugin --profile web add dsh-goalprior
```

---

### Interactive Quantitative Tools & Machine-Readable Specs

| Destination | Description |
| :--- | :--- |
| **[Live Fixture Workbench (`goalprior.com`)](https://goalprior.com)** | Daily `[-3d, +7d]` match probabilities, `6×6` Dixon-Coles scoreline heatmaps, FPL Clean Sheet % sorting & local `SHA-256` seal verification |
| **[Cross-League What-If Sandbox](https://goalprior.com/#tab=sandbox)** | Client-side $16\times 16$ Dixon-Coles matchup simulator across any two global clubs or national teams on home or neutral ground |
| **[Stateless Shin (1993) Solver](https://goalprior.com/shin-calculator)** | Zero-backend 5-method normalization & 2D Newton-Raphson implied-$(\hat{\lambda}_H, \hat{\lambda}_A)$ inversion calculator |
| **[Mathematical Whitepaper](https://goalprior.com/methodology)** | Full IPF + Empirical Bayes formulation and 93,577-match 10-bin calibration benchmark ([CERN Zenodo DOI `10.5281/zenodo.25238369`](https://doi.org/10.5281/zenodo.25238369)) |
| **[31-Year Empirical Research Hub](https://goalprior.com/research)** | Reproducible CC BY 4.0 data stories: [Global Home Advantage (γ) & Ghost-Stadium Atlas](https://goalprior.com/research/global-home-advantage-atlas) · [Dixon–Coles (ρ) Low-Score Excess Audit](https://goalprior.com/research/low-score-excess-dixon-coles) |
| **[LLM & Agent Discovery Feeds](https://goalprior.com/llms-full.txt)** | [`/llms-full.txt`](https://goalprior.com/llms-full.txt) · [`/llms.txt`](https://goalprior.com/llms.txt) · [`/openapi.json`](https://goalprior.com/openapi.json) · [`/.well-known/agent-card.json`](https://goalprior.com/.well-known/agent-card.json) |

---

### Open-Source Ecosystem Repositories

- **[`gmhdsj/goalprior-agent-starter`](https://github.com/gmhdsj/goalprior-agent-starter)** (`PyPI: goalprior` · `JSR & npm: @goalprior/math` · `npm: goalprior-mcp`) — Pure-stdlib Python & TypeScript football quant SDKs (`shin_devig` / `shinDevig`, `dixon_coles_matrix` / `dixonColesMatrix`, `invert_1x2_to_lambdas` / `invert1x2WithCleanSheets`), keyless MCP `stdio` bridge, `SKILL.md` Agent Skill, Claude Code Plugin, Gemini CLI Extension & Polymarket / Kalshi Independent Bayesian Prior starter kit.
- **[`gmhdsj/dsh-goalprior`](https://github.com/gmhdsj/dsh-goalprior)** (`npm: dsh-goalprior`) — Official zero-dependency DeepSeek Harness (`dsh`) plugin with 4 concurrent-safe tools (`PTC run_code` ready).
