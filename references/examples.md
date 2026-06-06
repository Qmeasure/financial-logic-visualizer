# Examples

These examples show the expected depth and shape. Verify fresh facts before
using any live numbers.

## Example 1: U.S. Nonfarm Payrolls Above Expectations

````md
# Financial Logic: U.S. NFP Beat and Three-Market Equity Impact

## Key Takeaway
A strong payroll beat is usually "good economy, bad rates" for equities:
U.S. growth risk falls, but higher Treasury yields and a stronger dollar pressure
long-duration assets, with Hong Kong typically more rate-sensitive than A-shares.

## Transmission Steps
- Payrolls beat consensus and unemployment/wages confirm labor resilience.
- Fed cut expectations fall or hike-risk pricing rises.
- U.S. yields and the dollar rise; global liquidity tightens at the margin.
- Growth-stock valuation pressure increases.
- Hong Kong faces USD-rate and liquidity pressure; A-shares are affected more
  indirectly through RMB, flows, and risk appetite.

## Diagram
```mermaid
graph TD
  A["NFP Above Expectations"] --> B["Labor Market Resilience"]
  B --> C["Fed Easing Priced Lower"]
  C --> D["U.S. Yields and USD Rise"]
  D --> E["Valuation Pressure"]
  E --> US["U.S.: Growth / Tech Pressured"]
  D --> HK["HK: Liquidity-Sensitive Assets Pressured"]
  D --> CN["A-Shares: RMB / Flow Pressure"]
  B --> F["U.S. Demand Resilience"]
  F --> CN2["China Export Chain Support"]
```

## Three-Market Impact
| Market | Short-term read | Medium-term condition | Styles / sectors |
|---|---|---|---|
| U.S. stocks | Index pressure if yields jump; Nasdaq more sensitive | Depends on whether earnings offset higher discount rates | Growth/tech pressured; banks, energy, cyclicals may hold up |
| Hong Kong stocks | More vulnerable to USD rates and foreign risk appetite | Needs China policy or earnings support to offset rate drag | Internet/property pressured; high dividend and banks defensive |
| A-shares | Indirect pressure through RMB and flows | Domestic policy, credit, and earnings dominate | Exporters supported; high valuation growth pressured; dividend defensive |
````

## Example 2: U.S. CPI Below Expectations

````md
# Financial Logic: Softer U.S. CPI and Three-Market Equity Impact

## Key Takeaway
A softer CPI print usually improves liquidity conditions by pulling yields and
the dollar lower, helping growth and Hong Kong equities first; A-shares benefit
if RMB and foreign risk appetite improve.

## Transmission Steps
- CPI undershoots consensus.
- Fed easing expectations rise.
- U.S. yields and USD decline.
- Global liquidity and equity duration improve.
- Hong Kong growth/internet assets rebound; A-shares benefit through RMB,
  northbound sentiment, and growth-style re-rating.

## Diagram
```mermaid
graph TD
  A["CPI Below Expectations"] --> B["Inflation Pressure Eases"]
  B --> C["Fed Easing Priced Higher"]
  C --> D["Yields and USD Fall"]
  D --> E["Liquidity Relief"]
  E --> US["U.S.: Growth Stocks Supported"]
  E --> HK["HK: Internet / Property Relief"]
  D --> CN["A-Shares: RMB and Flow Support"]
```
````

## Example 3: China Policy Easing

````md
# Financial Logic: China Policy Easing and Three-Market Equity Impact

## Key Takeaway
China easing is most direct for A-shares and Hong Kong stocks; U.S. equities are
affected mainly through global risk appetite and China-exposed earnings.

## Transmission Steps
- Policy easing improves credit and growth expectations.
- Domestic liquidity and risk appetite strengthen.
- A-share cyclicals, financials, property-chain, and growth policy themes react.
- Hong Kong benefits through China beta, southbound flows, and valuation repair.
- U.S. effect is indirect unless the easing changes global demand expectations.

## Diagram
```mermaid
graph TD
  A["China Policy Easing"] --> B["Credit / Growth Expectations Improve"]
  B --> C["Domestic Liquidity Improves"]
  C --> CN["A-Shares: Policy Beta Rises"]
  B --> HK["HK: China Beta and Valuation Repair"]
  B --> D["Global Demand Expectations"]
  D --> US["U.S.: China-Exposed Revenue / Risk Appetite"]
```
````
