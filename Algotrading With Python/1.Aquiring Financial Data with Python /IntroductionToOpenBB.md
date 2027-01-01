# Introduction to OpenBB

You may remember the meme stock hysteria that sent GameStop's stock up 1,744% in January 2021. One of the good things that came from that episode was the GameStonk terminal, now rebranded as OpenBB. OpenBB is the most popular open-source finance projects on GitHub for good reason: it provides a single interface to access hundreds of data feeds from one place in a standard way. OpenBB has a command-line interface that is great for manual investment research. But when it's time to get data into Python, you want the OpenBB Platform. This recipe will guide you through the process of using the OpenBB Platform to fetch stock market data.

By now, you should have the OpenBB Platform installed in your virtual environment. If not, go back to the beginning of this section and get it set up. The OpenBB Platform is free to use and offers a web-based UI to manage your configuration files, store API keys, and get code walkthroughs and examples. Sign up for a [free Hub account] 
(https://my.openbb.co/login)
.The popular course, Getting Started with Python for Quant Finance, uses OpenBB exclusively for all the code. 

Using the OpenBB Platform involves one import:

- Import the OpenBB Platform:

```
from openbb import obb
obb.user.preferences.output_type = "dataframe"

```

- Use the historical method to download price data for the `SPY ETF`:
```
data = obb.equity.price.historical("SPY", provider="yfinance")
```

- Inspect the resulting DataFrame:
```
print(data)
```

Running the preceding code generates a pandas DataFrame.

- The OpenBB Platform follows an easy-to-understand namespace convention. All the methods for acquiring stock price data are methods on openbb.equity.

The historical method accepts a ticker symbol and returns the open, high, low, close, adjusted close, volume, dividend, and split adjustments in a pandas DataFrame. The additional parameters you can specify are as follows:

- `start_date:` Start date to get data from with

- `interval:` Interval (in minutes) to get data-that is, 1, 5, 15, 30, 60, or 1,440

- `end_date:` End date to get data from with

- `provider:` Source of data extracted

