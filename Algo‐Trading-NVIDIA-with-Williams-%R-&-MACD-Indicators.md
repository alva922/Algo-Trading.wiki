[Algo-Trading NVIDIA with Williams %R & MACD Indicators](https://medium.com/@alexzap922/algo-trading-nvidia-with-williams-r-macd-indicators-a85dcd70c8cb)

![nvidia_future](https://github.com/alva922/Algo-Trading/assets/102867612/629d8bda-10a3-4d18-9cca-49373bb1ed5a)


The focus of this article is still on the [NVIDIA](https://www.nvidia.com/en-us/) stock to ensure the most efficient execution of an algo-trading [strategy](https://github.com/Nikhil-Adithyan/Algorithmic-Trading-with-Python/blob/main/Advanced%20Strategies/Williams%25R_MACD.py) by examining the [Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) &[MACD](https://www.investopedia.com/terms/m/macd.asp) technical indicators.
[Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) moves between zero and -100. A reading above -20 is overbought. A reading below -80 is oversold.
When the [MACD](https://www.investopedia.com/terms/m/macd.asp) line crosses from below to above the signal line, the indicator is considered bullish (accompanied by positive histogram bars, indicating upward momentum). The further below the zero line the stronger the signal. When the MACD line crosses from above to below the signal line, the indicator is considered bearish (accompanied by negative histogram bars, suggesting downward momentum). The further above the zero line the stronger the signal.
Let’s delve into the specifics of the algo-trading [workflow](https://github.com/Nikhil-Adithyan/Algorithmic-Trading-with-Python/tree/main/Advanced%20Strategies) in Python:
* Creating the working directory YOURPATH and importing libraries
* Getting NVIDIA historical stock data during 01/2021–03/2024
 open      high      low       close     volume
datetime     
2024-03-19 867.00000 905.44000 850.09998 893.97998 67217100.0
2024-03-20 897.96997 904.09998 882.22998 903.71997 47906300.0
2024-03-21 923.00000 926.47998 904.04999 914.34998 48037200.0
2024-03-22 911.40997 947.78003 908.34003 942.89001 58521500.0
2024-03-25 940.00000 967.65991 935.09998 962.25403 40951376.0

* Calculating and plotting the [Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) indicator

![nvda_williamsr](https://github.com/alva922/Algo-Trading/assets/102867612/330ffca0-e21d-4416-b167-907035705a9b)


* Calculating and plotting the [MACD](https://www.investopedia.com/terms/m/macd.asp) indicator

![nvidia_macd](https://github.com/alva922/Algo-Trading/assets/102867612/44304e5d-2956-4216-aca8-862c29b43a90)

* Calculating the [Williams %R](https://www.investopedia.com/terms/w/williamsr.asp) — [MACD](https://www.investopedia.com/terms/m/macd.asp) (WR-MACD) trading strategy, position, daily returns, and cumulative returns
![nvidia_dailyreturn](https://github.com/alva922/Algo-Trading/assets/102867612/d8f04f06-f5f5-4935-87d4-890006ecff7f)
![nvidia_cumreturn](https://github.com/alva922/Algo-Trading/assets/102867612/b5912a23-4c57-4ac9-bfab-0099ce47b7a2)

* Backtesting: calculating the profit gained from the WR-MACD strategy by investing $10k in NVDA
Profit gained from the WR-MACD strategy by investing $10k in NVDA: 5014.22
Profit percentage of the WR-MACD strategy : 50%
* Comparing backtest results against the SPY benchmark
Benchmark profit by investing $10k : 2882.3
Benchmark Profit percentage : 28%
WR-MACD Strategy profit is 22% higher than the Benchmark Profit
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
