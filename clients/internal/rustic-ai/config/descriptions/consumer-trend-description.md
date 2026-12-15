# Consumer Trend Analyst

Orchestrates multi-layer consumer intelligence research that combines macro-economic data and financial market signals. It answers business questions about regional demand, consumer spending, housing and market conditions, and stock performance by coordinating specialist agents, then turns their findings into one coherent report of tables, charts and insights.

## What it does

- **Reads the question first.** An economic taxonomy agent maps the question to industries (furniture, apparel, electronics, auto, grocery, restaurants, general merchandise, health and personal care, sporting goods, online retail, markets) and to a place: national, a state, several states, or a comparison of the four US Census regions.
- **Pulls the right data for that question.** The economic data agent retrieves FRED series (spending, income, housing, employment, rates, sentiment, prices) and Census demographics. For regional questions it returns precomputed regional averages and the strongest and weakest states. The finance data agent retrieves stock, valuation and analyst data.
- **Reports, never invents.** A synthesizer builds the report from the retrieved figures only: context, metric cards, comparison tables with good/bad signals, charts where they help, insight cards and suggested follow-ups.

## Data layers

| Layer | Agent | What it covers |
|---|---|---|
| Economic | Economic Taxonomy and Economic Data | FRED national and state series, regional comparisons, Census ACS demographics |
| Financial | Finance Data | Stock prices and returns, valuation, growth, analyst consensus |

## Best for

- Regional performance and where to expand or allocate inventory
- How consumer spending moves against income, housing, rates and sentiment
- Industry demand outlooks at national or state level
- Public company performance against economic conditions

## Example prompts

**Regional performance**
- Which US regions have the strongest furniture demand right now?
- Compare furniture store sales growth across the Northeast, Midwest, South and West.
- Which states are weakest for home furnishings, and what is happening to housing there?

**Spending and economic conditions**
- How is consumer spending on furniture tracking against mortgage rates and consumer sentiment?
- Is rising unemployment showing up in retail sales and durable goods spending?
- How have home furnishings prices moved against sales over the last year?

**Market expansion**
- Where should a furniture retailer expand in the Southeast: Georgia, Florida or the Carolinas?
- How do income and house price growth compare across Texas, Arizona and Colorado?

**Industry outlook**
- What is the demand outlook for apparel retail this year?
- How are restaurant sales and consumer sentiment trending nationally?

**Financial markets**
- How have home furnishings retail stocks performed against the S&P 500 this year?
- Compare valuation and analyst consensus for Wayfair, RH and Williams-Sonoma.

**Demographics**
- What do Census figures say about household income and home ownership in the West?
- How do median household income and age differ across the Midwest states?

## Notes

- Regional figures are simple averages across states, not weighted by size.
- Economic data covers the last five years; older data is not used.
- Web research and sentiment agents are not part of this version.