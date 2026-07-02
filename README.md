# Indian stock market analysis
## Project Overview
This project presents an end-to-end analysis of five major Indian large-cap companies—Bharti Airtel, HDFC Bank, Infosys, ITC, and Reliance Industries—using Python and financial data analysis techniques. The objective was to evaluate historical performance, compare risk and return characteristics, and explore how diversification influences portfolio construction.

The analysis combines exploratory data analysis with financial metrics such as annualized returns, annualized volatility, Sharpe Ratio, correlation analysis, and risk-return visualization to assess the performance of individual stocks and the portfolio as a whole. By comparing companies operating across different sectors, the project also examines how varying business fundamentals contribute to diversification benefits.

Beyond generating visualizations, the project interprets the results from an investment perspective, discussing portfolio efficiency, risk-adjusted performance, and the trade-offs involved in balancing stability with growth.

## Objectives

- Analyze the historical performance of selected Indian large-cap stocks.
- Compare annualized returns and volatility across different sectors.
- Evaluate risk-adjusted performance using the Sharpe Ratio.
- Study correlations between stocks to understand diversification benefits.
- Visualize portfolio risk and return characteristics using statistical and financial analysis techniques.

## Stock Selection

The portfolio consists of five established Indian companies representing different sectors of the economy:

| Company | Sector |
|---------|--------|
| Bharti Airtel | Telecommunications |
| HDFC Bank | Banking & Financial Services |
| Infosys | Information Technology |
| ITC | FMCG |
| Reliance Industries | Conglomerate / Energy / Retail |

These companies were selected because they are among the largest and most actively traded firms in the Indian equity market while representing diverse industries. This allows the analysis to explore sector-specific behaviour, compare risk-return profiles, and evaluate the impact of diversification within a realistic investment portfolio.

## Methodology

The project follows the workflow below:

1. Collect historical stock price data using Yahoo Finance.
2. Clean and preprocess the dataset.
3. Compute daily returns.
4. Calculate annualized return and annualized volatility.
5. Measure risk-adjusted performance using the Sharpe Ratio.
6. Generate correlation matrices and heatmaps.
7. Compare normalized stock performance.
8. Interpret results from a portfolio management perspective.

## Key Insights

- ITC demonstrated the lowest annualized volatility, making it the most stable stock in the selected portfolio.
- Bharti Airtel and Infosys exhibited stronger growth potential while experiencing higher price fluctuations.
- Sharpe Ratio analysis identified the stock delivering the strongest return per unit of risk.
- All five stocks displayed positive correlations, reflecting the influence of broader market movements on large-cap Indian equities.
- ITC and Infosys showed the lowest correlation within the portfolio, illustrating how companies with different business drivers can improve diversification.
- The risk-return analysis highlighted the importance of balancing defensive and growth-oriented assets when constructing an equity portfolio.

## Limitations

- The analysis is based solely on historical market data and does not predict future performance.
- Corporate actions, macroeconomic events, and company-specific news were not modelled separately.
- Only five large-cap companies were considered, limiting sectoral coverage.
- Transaction costs, taxes, and portfolio rebalancing were not incorporated into the analysis.

## Future Improvements

Future enhancements could include:

- Portfolio optimization using Modern Portfolio Theory.
- CAPM and Beta analysis.
- Monte Carlo portfolio simulations.
- Interactive dashboards using Power BI or Streamlit.
- Inclusion of additional sectors and benchmark indices.
- Time-series forecasting using machine learning models.
