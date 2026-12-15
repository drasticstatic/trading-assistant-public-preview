---
marp: true
description: 'Fortuna, Wealth Warden: a slide deck on how a trading session is run, from pre-market to the weekly review.'
url: 'https://drasticstatic.github.io/trading-assistant-public-preview/setup/trading-palette-sample.marp.html'
image: 'https://drasticstatic.github.io/trading-assistant-public-preview/setup/assets/trading-palette-preview.png?v=20261214'
theme: default
paginate: true
backgroundColor: '#0c1218'
color: '#d8dee4'
footer: 'Prepared by Fortuna · ClaudeCodeCLI | *Trading Assistant — Session Overview*'
style: |
  h1 {
    background: linear-gradient(135deg, #3fb950 0%, #82d59a 18%, #7cc2ff 54%, #bc8cff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    border-bottom: 2px solid #7cc2ff;
    padding-bottom: 12px;
  }
  h2 { color: #7cc2ff; margin-bottom: 0.4em; }
  h3 { color: #bc8cff; }
  strong { color: #7cc2ff; }
  em { color: #bc8cff; font-style: normal; }
  code { background: #101821; color: #3fb950; padding: 2px 6px; border-radius: 3px; border: 1px solid rgba(63, 185, 80, 0.3); font-family: "SF Mono", "Fira Code", monospace; }
  pre { background: #101821; border: 1px solid rgba(124, 194, 255, 0.2); border-radius: 6px; padding: 1em; }
  table { border-collapse: collapse; width: 100%; font-size: 0.85em; }
  th { background: #101821; color: #7cc2ff; padding: 8px 14px; border: 1px solid rgba(124, 194, 255, 0.25); }
  td { border: 1px solid rgba(139, 148, 158, 0.2); padding: 6px 14px; background: #0c1218; color: #d8dee4; }
  tr:nth-child(even) td { background: #101821; }
  blockquote { border-left: 4px solid #bc8cff; padding: 0.8em 1em; color: #99a4af; font-style: italic; background: rgba(188, 140, 255, 0.06); border-radius: 0 4px 4px 0; }
  footer { text-align: center; font-size: 0.65em; color: #6b7580; }
  section { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif; }
  section::after { color: #6b7580; font-size: 0.75em; }
---

<!-- TITLE SLIDE -->

# Trading Assistant

**Fortuna — Wealth Warden · Prop Firm Account Management**

*Claude Code CLI · May 2026*

<br>

> Structured edge. Disciplined execution. Behavioral accountability.

---

<!-- MIDDLE SLIDE — Session Framework -->

## Session Framework

| Phase | Trigger | Output |
|-------|---------|--------|
| **Pre-Market** | Before open | Bias, levels, SMT scan, economic calendar |
| **Live Session** | FCR close | 5-layer check, entry confirmation, A+ only |
| **Trade Review** | Post-close | Fill data, behavioral notes, Zella score |
| **Daily Review** | EOD | SmartTraderAI export, pattern tracker update |
| **Weekly Review** | Sunday 18:00 ET | Arc analysis, equity curve, forward focus |

<br>

**Active evals:** Track balance · trailing floor · gap to target · deadline at all times.

---

<!-- CLOSING SLIDE -->

## Current Focus

- `NQ1!` · `ES1!` · `YM1!` · `RTY1!` — equity index futures (RTH primary)
- `CL1!` · `GC1!` — commodities (convergence context and ETH trading)
- `BTCUSD` · `ETHUSD` · `SOLUSDT` · `TON` — crypto futures (CEX & DEX)

<br>

> *"Scenario A or nothing. Partial confluence = B grade micro or skip. Scenario C = flat."*

<br>

**Skills in this repo:** `/premarket` · `/*trade*daily*weekly*-review` · `/monthly-audit` · `/pattern-review` · `/session-sync` · `/import-trades` · `/smt-scan` · `/marp-deck`
