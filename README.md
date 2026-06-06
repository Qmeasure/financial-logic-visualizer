# Financial Logic Visualizer

Financial Logic Visualizer is a Codex skill for explaining capital-market events
with concise Markdown analysis and Mermaid transmission-chain diagrams.

It is designed for market narratives that need clear causal logic across U.S.
stocks, Hong Kong stocks, and A-shares, such as:

- U.S. nonfarm payrolls, CPI, FOMC decisions, Treasury yields, and USD moves
- China policy easing, liquidity changes, RMB moves, and credit-cycle shifts
- Earnings surprises, sector rotation, capital flows, and risk-off events
- Cross-market impact analysis across 美股, 港股, and A股

## What It Produces

By default, the skill creates a trading-brief style answer:

- Key takeaway
- Verified key facts and data cutoff for time-sensitive events
- Transmission steps
- Mermaid logic-chain diagram
- Three-market impact table for U.S. stocks, Hong Kong stocks, and A-shares
- Index, style, and sector-level impact
- Short-term vs medium-term read
- Watch list and risk notes

## Install In Codex

### Option 1: Ask Codex To Install It

In Codex, ask:

```text
Install the Codex skill from https://github.com/Qmeasure/financial-logic-visualizer
```

After installation, restart Codex so the new skill is loaded.

### Option 2: Manual Install

Clone this repository into your local Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/Qmeasure/financial-logic-visualizer.git ~/.codex/skills/financial-logic-visualizer
```

Then restart Codex.

## Usage

Invoke it explicitly:

```text
Use $financial-logic-visualizer to analyze how a U.S. nonfarm payrolls beat affects U.S. stocks, Hong Kong stocks, and A-shares.
```

Or ask in natural language:

```text
分析美国CPI低于预期对美股、港股、A股的传导链，用 Mermaid 图展示。
```

## Skill Contents

```text
financial-logic-visualizer/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── capital-markets-template.md
    └── examples.md
```

## Notes

- For recent or market-moving data, the skill instructs Codex to verify facts
  first and state the data cutoff date.
- It defaults to index, style, and sector analysis. It does not name individual
  stocks or ETFs unless requested.
- Mermaid diagrams are kept compact, usually 5-9 nodes, so the transmission
  chain remains readable.
