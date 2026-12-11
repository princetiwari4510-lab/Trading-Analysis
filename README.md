?? Trading Analysis Dashboard | Python & Power BI
?? Project Overview
The Trading Analysis Dashboard is an API-driven financial market analysis project developed using Python and Microsoft Power BI.
The project integrates the Yahoo Finance API to fetch market data for Stocks, Cryptocurrencies, and ETFs. Python and Pandas are used to collect, process, and prepare financial data, which is then analyzed and visualized through an interactive Power BI dashboard.
The dashboard helps monitor market movements, analyze price trends, compare financial assets, and understand daily trading performance using historical and latest available market data.
?? Project Objectives
* Fetch financial market data using the Yahoo Finance API.
* Automate market data collection using Python.
* Analyze Stocks, Cryptocurrencies, and ETFs.
* Monitor Open, High, Low, and Close (OHLC) prices.
* Analyze historical market trends starting from July 2023.
* Calculate daily price differences and percentage changes.
* Compare the performance of different financial assets.
* Build an interactive Power BI dashboard for market analysis.
* Display the latest available trading data through dashboard updates.
??? Tools & Technologies
TechnologyPurposePythonAPI integration and data collectionYahoo Finance APIFinancial market data retrievalPandasData cleaning and preprocessingPower BIInteractive dashboard developmentPower QueryData transformationDAXFinancial calculations and measuresCSVProcessed data storage?? Project Workflow
1. API Integration: Connect Python with Yahoo Finance to retrieve financial market data.
2. Data Collection: Fetch historical OHLC data for Stocks, Cryptocurrencies, and ETFs.
3. Data Processing: Use Pandas to clean, organize, and prepare the retrieved data.
4. Data Storage: Export the processed data into CSV format.
5. Data Transformation: Import the dataset into Power BI using Power Query.
6. DAX Calculations: Create analytical measures for price differences, percentages, and latest market values.
7. Visualization: Develop interactive dashboards to monitor market performance.
?? Financial Data Analysis
The project analyzes the following market data:
FieldDescriptionDateTrading or market data dateOpenOpening priceHighHighest priceLowLowest priceCloseClosing priceDifferenceDifference between closing and opening pricesPercentage ChangeDaily percentage price movement?? Dashboard Features
1. Market Overview
* Latest available market prices.
* Opening, highest, and lowest prices.
* Closing price analysis.
* Daily price difference.
* Percentage price movement.
2. Asset Analysis
* Stock market analysis.
* Cryptocurrency analysis.
* ETF performance analysis.
* Interactive financial asset selection.
3. Price Trend Analysis
* Historical price movement.
* OHLC-based market analysis.
* Trend comparison.
* Price movement visualization.
4. Market Performance
* Daily price difference analysis.
* Percentage change analysis.
* Historical performance comparison.
* Latest available trading date analysis.
?? Python & API Integration
Python is used to retrieve financial market data through Yahoo Finance.
Main libraries:
* yfinance – Yahoo Finance market data integration.
* pandas – Data manipulation and preprocessing.
Example of API integration:
import yfinance as yf
import pandas as pd

ticker = yf.Ticker("AAPL")

data = ticker.history(
    start="2023-07-01",
    interval="1d"
)

data = data.reset_index()

data.to_csv(
    "trackers.csv",
    index=False
)
Note: AAPL is an illustrative example of fetching stock data. The actual project supports the selected financial assets.
?? Power BI & DAX
Power BI is used to transform the collected financial data into interactive visualizations.
Key analytical calculations include:
* Latest Open Price.
* Latest High Price.
* Latest Low Price.
* Latest Close Price.
* Closing vs Opening Price Difference.
* Daily Percentage Change.
* Latest Available Trading Date.
??? Interactive Features
* Financial asset selection.
* Stocks, Crypto, and ETF analysis.
* Historical date-based analysis.
* Price trend visualization.
* Daily performance comparison.
* Dark and Light dashboard experience.
* Latest available market data analysis.
?? Business Value
This project demonstrates how API integration, Python, and Business Intelligence tools can work together to build a financial market analysis solution.
It helps users:
* Monitor financial market movements.
* Analyze historical price trends.
* Compare different financial assets.
* Understand daily price fluctuations.
* Track the latest available market information.
* Visualize financial data through interactive dashboards.
?? Skills Demonstrated
* Python Programming
* API Integration
* Yahoo Finance Data Extraction
* Pandas Data Analysis
* Data Cleaning & Transformation
* Power Query
* DAX Measures
* Financial Data Analysis
* Data Visualization
* Business Intelligence
????? Author
Prince Tiwari
Aspiring Data Analyst | BSc IT Graduate
Technical Skills: SQL | Python | Pandas | Excel | Power BI | API Integration | Data Analysis
* GitHub: Prince Tiwari
* LinkedIn: Prince Tiwari

? If you find this project useful, consider giving this repository a star!
Built with Python, Yahoo Finance API & Power BI.

