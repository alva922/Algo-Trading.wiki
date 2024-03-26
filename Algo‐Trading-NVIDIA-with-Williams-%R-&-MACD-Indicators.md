[Algo-Trading NVIDIA with Williams %R & MACD Indicators](https://medium.com/@alexzap922/algo-trading-nvidia-with-williams-r-macd-indicators-a85dcd70c8cb)

The focus of this article is still on the [NVIDIA](https://www.nvidia.com/en-us/) stock to ensure the most efficient execution of an algo-trading [strategy](https://github.com/Nikhil-Adithyan/Algorithmic-Trading-with-Python/blob/main/Advanced%20Strategies/Williams%25R_MACD.py) by examining the [Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) &[MACD](https://www.investopedia.com/terms/m/macd.asp) technical indicators.
[Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) moves between zero and -100. A reading above -20 is overbought. A reading below -80 is oversold.
When the [MACD](https://www.investopedia.com/terms/m/macd.asp) line crosses from below to above the signal line, the indicator is considered bullish (accompanied by positive histogram bars, indicating upward momentum). The further below the zero line the stronger the signal. When the MACD line crosses from above to below the signal line, the indicator is considered bearish (accompanied by negative histogram bars, suggesting downward momentum). The further above the zero line the stronger the signal.
Let’s delve into the specifics of the algo-trading [workflow](https://github.com/Nikhil-Adithyan/Algorithmic-Trading-with-Python/tree/main/Advanced%20Strategies) in Python:
* Creating the working directory YOURPATH and importing libraries
* Getting NVIDIA historical stock data during 01/2021–03/2024
* Calculating and plotting the [Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) indicator
* Calculating and plotting the [MACD](https://www.investopedia.com/terms/m/macd.asp) indicator
* Calculating the [Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) — [MACD](https://www.investopedia.com/terms/m/macd.asp) (WR-MACD) trading strategy, position, daily returns, and cumulative returns
* Backtesting: calculating the profit gained from the WR-MACD strategy by investing $10k in NVDA
* Comparing backtest results against the SPY benchmark
## Conclusions
* Considering the current trends, indicators, and patterns, the technical outlook for NVDA is bullish and overbought, with bearish momentum.
* The MACD study has been used to identify stock buy and sell signals. When the MACD crosses above the signal line, it may be time for the longs to enter the market, whereas when a cross below the signal line occurs, it may be time for the shorts to enter the market.
* As previously mentioned, the %R is used to measure momentum. %R oscillates within a fixed range between the values of 0 and -100. Williams himself set the parameters of overbought as any reading between 0 and -20.
* Disclaimer: Technical Analysis is blind to the fundamentals and looks only at the trading data for NVIDIA.
## References
[Nikhil-Adithyan](https://github.com/Nikhil-Adithyan)/[Algorithmic-Trading-with-Python](https://github.com/Nikhil-Adithyan/Algorithmic-Trading-with-Python)
[An Algo-Trading Sneak Peek at Top AI-Powered Growth Stocks — 1. NVIDIA](https://medium.com/@alexzap922/an-algo-trading-sneak-peek-at-top-ai-powered-growth-stocks-1-nvidia-8cbc06c0de5f)
[Useful FinTech SaaS Products, Guides & Blogs for Quant Trading](https://medium.com/@alexzap922/useful-fintech-saas-products-guides-blogs-for-quant-trading-b6e65b423b0b)
[Deploying Streamlit Stock Fundamental Analysis App — NVIDIA Example](https://medium.com/@alexzap922/deploying-streamlit-stock-fundamental-analysis-app-nvidia-example-0e881ef34865)
[Plotly Dash TA Stock Market App](https://medium.com/@alexzap922/plotly-dash-ta-stock-market-app-6cbcaa349cf3)
[NVIDIA Rolling Volatility: GARCH & XGBoost](https://wp.me/pdMwZd-7by)
[IQR-Based Log Price Volatility Ranking of Top 19 Blue Chips](https://wp.me/pdMwZd-71E)
[NVIDIA Returns-Drawdowns MVA & RNN Mean Reversal Trading](https://wp.me/pdMwZd-7dI)
