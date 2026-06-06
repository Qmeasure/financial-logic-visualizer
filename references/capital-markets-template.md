# Capital Markets Template

Use this template for equity-market transmission across U.S. stocks, Hong Kong
stocks, and A-shares. Keep the answer compact but decision-useful.

## Default Output

````md
# Financial Logic: <event and market scope>

## Key Takeaway
<One sentence: direction, key driver, and most affected market/style.>

## Key Facts
- Data cutoff: <absolute date; include time zone when relevant>
- <Verified data point or event fact>
- <Market reaction if available>
- Sources: <2-4 links, only for time-sensitive data>

## Transmission Steps
- <Event or surprise>
- <Policy/rates/FX/liquidity repricing>
- <Valuation/risk appetite/earnings channel>
- <Cross-market capital-flow channel>
- <Three-market equity impact>

## Diagram
```mermaid
graph TD
  A["Event / Surprise"] --> B["Rates or Policy Path"]
  B --> C["USD / CNH / Liquidity"]
  C --> D["Valuation and Risk Appetite"]
  D --> US["U.S. Stocks"]
  D --> HK["Hong Kong Stocks"]
  C --> CN["A-Shares"]
  A --> E["Earnings / Demand Channel"]
  E --> CN
```

## Three-Market Impact
| Market | Short-term read | Medium-term condition | Styles / sectors |
|---|---|---|---|
| U.S. stocks | <Index and valuation impact> | <Fed/rates/earnings condition> | <Growth/value/defensives/sectors> |
| Hong Kong stocks | <Liquidity and FX-sensitive read> | <USD rates, China policy, earnings> | <Internet, property, banks, high dividend, etc.> |
| A-shares | <Risk appetite, RMB, northbound, policy read> | <Domestic credit, policy, earnings> | <Growth, dividend, exporters, consumption, financials, etc.> |

## Short-Term vs Medium-Term
| Horizon | Main driver | What would confirm it | What would weaken it |
|---|---|---|---|
| Short term | <1-5 trading days> | <market price/flow signal> | <opposite price/flow signal> |
| Medium term | <weeks to months> | <macro/policy/earnings signal> | <macro/policy/earnings signal> |

## Watch List
- <Rates: U.S. 2Y/10Y, real yields, Fed pricing>
- <FX: DXY, USD/CNH, HKD liquidity>
- <Flows: northbound/southbound, ETF flows, turnover>
- <Equity internals: growth vs value, high dividend, sector breadth>

## Risks
- <Data revision, policy reaction, geopolitical risk, crowding, valuation, liquidity>
````

## Market Lens

- U.S. stocks: focus on Fed path, Treasury yields, real rates, earnings growth,
  valuation duration, and sector rotation.
- Hong Kong stocks: focus on USD rates, HKD liquidity, China growth expectations,
  southbound flows, internet/platform regulation, property credit, and high
  dividend defensives.
- A-shares: focus on domestic policy, credit impulse, RMB expectations,
  northbound risk appetite, internal liquidity, style rotation, and industry
  policy catalysts.

## Common Transmission Channels

- Hot U.S. macro data: stronger growth -> higher rates/USD -> valuation pressure
  on long-duration equities -> Hong Kong liquidity pressure -> A-share impact
  mainly through RMB, flows, and risk appetite.
- Soft U.S. macro data: lower rates/USD -> liquidity relief -> growth and EM
  assets improve, unless data implies recession and earnings risk.
- China easing: domestic liquidity and growth expectations improve -> A-shares
  and Hong Kong cyclicals/internet/property may benefit -> U.S. effect is
  indirect through global risk appetite and China-exposed revenue.
- Geopolitical shock: risk premium rises -> USD and safe assets may strengthen
  -> equity risk appetite falls -> market impact depends on energy, supply
  chains, and policy response.
