---
name: financial-logic-visualizer
description: Build concise, market-ready Markdown and Mermaid logic-chain diagrams for financial market events, macro data, policy changes, earnings, rates, FX, liquidity, capital flows, and cross-market transmission across U.S. stocks, Hong Kong stocks, and A-shares. Use when asked to explain market impact, causal paths, transmission chains, financial logic chains, or effects on A股, 港股, 美股, sectors, styles, or indexes.
metadata: {"marketbot":{"emoji":"🕸️","triggers":["financial logic","financial logic chain","market transmission","market logic chain","logic chain","transmission chain","mermaid diagram","market diagram","非农","CPI","FOMC","美联储","美债","美元","人民币","A股","港股","美股","三地股市","市场传导","金融逻辑链","传导链","逻辑链","因果链"],"output":"financial-logic-diagram","risk":"low","freshness":"analysis","tools":["financial_logic_visualizer","market_news","market_event_extract"],"required_tools":["financial_logic_visualizer"],"markets":["a-share","hong-kong","us","global","mixed"],"asset_classes":["equity","etf","commodity","crypto","macro","rates","fx"],"task_type":"visual-explanation","determinism":"tool-backed","priority":86}}
---

# Financial Logic Visualizer

Use this skill to turn a financial market event, macro catalyst, policy change,
earnings surprise, liquidity shift, or risk event into a concise market
transmission analysis with Markdown and Mermaid.

## Workflow

1. Identify the event, market scope, and whether facts are time-sensitive.
2. If the request mentions latest, today, just released, above expectations,
   below expectations, or a recent market move, verify the key facts first and
   state the data cutoff date.
3. Extract the core transmission path across rates, FX, liquidity, earnings,
   risk appetite, and capital flows.
4. Cover U.S. stocks, Hong Kong stocks, and A-shares by default. If one market
   is weakly affected, explain the indirect path and limiting conditions.
5. Produce a trading-brief style output: conclusion, steps, Mermaid diagram,
   three-market table, style/sector impact, short-term vs medium-term read,
   watch indicators, and risks.
6. For detailed formatting and examples, read:
   - `references/capital-markets-template.md`
   - `references/examples.md` when a concrete pattern is useful.

## Output Contract

Use this default structure unless the user asks for a different format:

````md
# Financial Logic: <TITLE>

## Key Takeaway
<One concise conclusion.>

## Key Facts
- Data cutoff: <DATE/TIME or "not time-sensitive">
- <Fact 1>
- <Fact 2>

## Transmission Steps
- Step 1
- Step 2
- Step 3

## Diagram
```mermaid
graph TD
  A["Event"] --> B["Rates / USD / Liquidity"]
  B --> C["Risk appetite / Valuation"]
  C --> D["U.S. stocks"]
  C --> E["Hong Kong stocks"]
  C --> F["A-shares"]
```

## Three-Market Impact
| Market | Short-term read | Medium-term condition | Styles / sectors |
|---|---|---|---|
| U.S. stocks |  |  |  |
| Hong Kong stocks |  |  |  |
| A-shares |  |  |  |

## Watch List
- <Indicator 1>
- <Indicator 2>

## Risks
- <Risk or uncertainty>
````

## Rules

- Keep Mermaid diagrams to 5-9 nodes. Use branches only when they clarify a
  real financial transmission path.
- Prefer node labels about rates, USD/CNH, liquidity, earnings, valuation, risk
  appetite, and capital flows over generic labels.
- Analyze indexes, styles, and sectors by default. Do not name individual stocks
  or ETFs unless the user asks for tradeable instruments.
- Keep source links brief: use 2-4 authoritative or mainstream links for
  time-sensitive data. Do not over-footnote every market judgment.
- Write the baseline case by default. Add bull/base/bear or
  base/stronger/reversal scenarios only when the user asks for scenario
  analysis.
- If the causal chain is speculative or depends on policy reaction, say so
  outside the diagram.
