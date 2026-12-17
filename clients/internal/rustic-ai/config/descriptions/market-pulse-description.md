# Market Pulse

Orchestrates stock market analysis with economic context. It answers questions about
companies, peer groups, sectors, ETFs and overall market conditions by coordinating
specialist agents: market data always, economic data whenever it helps explain how stocks
are moving. It turns their findings into one coherent report of tables, charts and
insights, shaped to the question asked.

## What it does

- **Finds the right securities.** The finance data agent resolves the companies, peers,
  sector ETFs and benchmarks the question is about, using screening and peer tools, then
  retrieves prices, period returns, valuation, growth, technical indicators, analyst
  consensus and targets, and scored news headlines.
- **Adds economic context where it matters.** For consumer-facing companies and sectors,
  housing-related stocks and market-condition questions, an economic taxonomy agent
  selects the relevant series and the economic data agent retrieves them from FRED:
  spending by industry, rates and the yield curve, volatility, credit spreads, housing,
  labor, inflation and sentiment. Pure company or technical comparisons skip this step.
- **Shapes the report to the question.** A comparison gets fundamentals, technicals and
  positioning profiles; a valuation question gets fundamentals and analyst targets; a
  technical question gets RSI, moving averages and MACD; a sector question gets returns
  set against that sector's consumer spending.
- **Reports, never invents.** A synthesizer builds the report from the retrieved figures
  only: context, metric cards, comparison tables with good/bad signals, a period-returns
  chart, economic tables where relevant, insight cards and suggested follow-ups.

## Data layers

| Layer             | Agent                               | What it covers                                                                                                                                  |
| ----------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Market            | Finance Data                        | Stock and ETF prices and returns (1M to 5Y), valuation, growth, beta, RSI, moving averages, MACD, analyst consensus and targets, news sentiment |
| Market conditions | Economic Taxonomy and Economic Data | 10-year yield, yield curve, federal funds rate, VIX, high-yield credit spreads, S&P 500                                                         |
| Economic context  | Economic Taxonomy and Economic Data | FRED national and state series: retail spending by industry, housing, employment, income, prices, sentiment, credit                             |

## Best for

- How a company performs against its peers on valuation, growth, returns and technicals
- Which sectors are leading or lagging, and whether consumer spending supports the move
- How rates, housing, spending and sentiment show up in stock performance
- Reading current market conditions: volatility, credit, yields and the yield curve
- Analyst views and news sentiment on a company or sector

## Example prompts

**Company and peers**

- Compare NVIDIA and AMD.
- How is Williams-Sonoma performing against its main peers?

**Valuation and analysts**

- Which home furnishings companies look cheapest on forward earnings?
- What are analysts' price targets for Target and Walmart?

**Technicals**

- Show RSI and MACD for AMD and Intel.
- Which consumer discretionary stocks are oversold?

**AI and tech**

- Compare CoreWeave and Nebius on returns, valuation and technicals.
- How are neocloud stocks performing against the hyperscalers: CoreWeave, Nebius,
  Microsoft, Amazon and Oracle?
- How have AI chip stocks performed against the semiconductor ETF this year?
- Compare NVIDIA, Broadcom and AMD on forward P/E and analyst price targets.
- Are AI infrastructure stocks oversold after the recent pullback?
- How are rising Treasury yields showing up in high-valuation AI stocks?
- What is the news sentiment on NVIDIA and CoreWeave?

**Sectors and the economy**

- Which consumer sectors are outperforming the S&P 500?
- How are interest rates affecting housing-related stocks?
- Are retail stocks moving with retail sales?

**Market conditions**

- Is the market risk-on or risk-off right now?
- What are volatility and credit spreads saying about the market?

**Sentiment**

- What is the news sentiment on Tesla?

## Notes

- Covers US-listed securities and US economic data.
- Reports valuation, analyst consensus and conditions; never gives buy, sell or hold
  recommendations.
- Economic data covers the last five years; market indicators from FRED are monthly
  averages.
- News sentiment covers scored headlines for the securities in the report; general news,
  social media and company filings are not part of this version.
