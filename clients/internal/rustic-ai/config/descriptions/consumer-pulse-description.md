# Consumer Pulse

Orchestrates consumer demand research from economic data. It answers whether the demand
is there, and where: consumer spending, income, housing, labor, prices, credit and
demographics, nationally, by state or across US regions. When the question asks how
economic conditions show up in the stock market, it adds stock and sector data as
supporting evidence. It turns the findings into one coherent report of tables, charts and
insights.

## What it does

- **Reads the question first.** An economic taxonomy agent maps the question to
  industries (furniture, apparel, electronics, auto, grocery, restaurants, general
  merchandise, health and personal care, sporting goods, online retail, markets, and the
  general economy) and to a place: national, a state, several states, or a comparison of
  the four US Census regions.
- **Pulls the right data for that question.** The economic data agent retrieves FRED
  series (spending, income, housing, employment, rates, sentiment, prices, credit) and
  Census demographics. For regional questions it returns precomputed regional averages
  and the strongest and weakest states.
- **Links the economy to the market when asked.** For questions such as how rates or
  spending are affecting stocks, the finance data agent adds sector ETF and company
  returns, so each sector's stock performance can be read against its own consumer
  spending.
- **Reports, never invents.** A synthesizer builds the report from the retrieved figures
  only: context, metric cards, spending and indicator tables with good/bad signals,
  regional and demographic tables, charts where they help, insight cards and suggested
  follow-ups.

## Data layers

| Layer               | Agent                               | What it covers                                                                                                           |
| ------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Economic            | Economic Taxonomy and Economic Data | FRED national and state series: retail spending by industry, PCE, income, housing, employment, prices, sentiment, credit |
| Regional            | Economic Data                       | Census region averages, strongest and weakest states                                                                     |
| Demographic         | Economic Data                       | Census ACS: population, age, household income, home values, ownership, education                                         |
| Market (when asked) | Finance Data                        | Sector ETF and company returns and valuation, read against spending                                                      |

## Best for

- Where demand is strongest or weakest, and where to expand or allocate inventory
- How consumer spending moves against income, housing, rates and sentiment
- Industry demand at national, state or regional level
- Demographics of a state or region
- Whether the stock market agrees with the demand picture

## Example prompts

**Regional demand**

- Which US regions have the strongest furniture demand right now?
- Compare furniture store sales growth across the Northeast, Midwest, South and West.
- Which states are weakest for home furnishings, and what is happening to housing there?

**Spending and economic conditions**

- How is consumer spending on furniture tracking against mortgage rates and consumer
  sentiment?
- Is rising unemployment showing up in retail sales and durable goods spending?
- How is consumer spending holding up overall?

**Market expansion**

- Where should a furniture retailer expand in the Southeast: Georgia, Florida or the
  Carolinas?
- How do income and house price growth compare across Texas, Arizona and Colorado?

**Industry demand**

- What is the demand picture for apparel retail?
- How are restaurant sales and consumer sentiment trending nationally?

**Demographics**

- What do Census figures say about household income and home ownership in the West?
- How do median household income and age differ across the Midwest states?

**Economy and the market**

- How are economic conditions affecting the stock market?
- Are rising mortgage rates hurting home furnishings stocks?
- Is consumer spending supporting retail stocks?

## Notes

- Data is state level at its finest; county, city and metro data are not part of this
  version.
- Regional figures are simple averages across states, not weighted by size.
- Economic data covers the last five years; market indicators from FRED are monthly
  averages.
- Stock analysis with no economic angle (company comparisons, technicals, valuation,
  analyst views, news sentiment) is covered by Market Pulse.
- Reviews, social buzz and news are not part of this version.
