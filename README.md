# Crypto Market Sentiment vs Trader Performance Analysis

## Project Overview

This project explores the relationship between cryptocurrency market sentiment and trader performance using two datasets:

1.Bitcoin Fear & Greed Index Dataset – Represents overall market sentiment (Fear, Extreme Fear, Neutral, Greed, Extreme Greed).
2. Hyperliquid Historical Trader Data– Contains trading activity, position sizes, fees, and realized profit/loss information.

The objective is to understand how market sentiment influences trading behavior and profitability, and to uncover actionable insights that can support smarter trading strategies.

---

## Objectives

 Analyze trader performance under different market sentiment conditions.
 Compare profitability across Fear, Neutral, and Greed periods.
 Measure win rates under varying sentiment levels.
 Examine changes in position sizing and trading activity.
 Identify high-performing traders and trading patterns.
 Generate business insights from trader behavior and sentiment data.

---

## Dataset Information

### 1. Bitcoin Fear & Greed Index Dataset

Columns:

 Date
 Classification

Sentiment Categories:

 Extreme Fear
 Fear
 Neutral
 Greed
 Extreme Greed

### 2. Hyperliquid Historical Trader Dataset

Relevant Columns Used:

Account
 Coin
 Execution Price
 Size Tokens
 Size USD
 Side
 Direction
 Closed PnL
 Fee
 Timestamp
---

## Data Processing Workflow

### Step 1: Data Loading

Imported both datasets using Pandas.

### Step 2: Data Cleaning

 Converted timestamp columns to datetime format.
 Extracted trade dates.
 Removed unnecessary identifier columns.
 Checked and handled missing values.

### Step 3: Data Integration

 Merged trader data with sentiment data using the trade date.

### Step 4: Feature Engineering

Created:

Profit_Trade (1 = profitable trade, 0 = losing trade)

### Step 5: Exploratory Data Analysis

Performed:
Profitability analysis
 Win rate analysis
 Position size analysis
 Trading activity analysis
 Direction (Long/Short) analysis
 Trader-level performance analysis

---

## Key Metrics

### Average Profit (Closed PnL)

Measures average profit generated under each sentiment category.

### Win Rate

Percentage of profitable trades under each sentiment category.

### Position Size

Average USD value traded under different market conditions.

### Trading Activity

Number of trades executed during each sentiment phase.

### Trader Performance

Identification of traders performing consistently across different sentiment conditions.

---

## Key Findings

### Profitability and Sentiment

 Trader profitability varies significantly across sentiment categories.
extreme Greed periods showed the strongest average profitability.
Fear periods also generated strong average returns.

### Win Rate Analysis

 Extreme Greed achieved the highest win rate among all sentiment categories.
 Extreme Fear showed the lowest win rate.

### Trading Behavior

 Trading activity changes with market sentiment.
 Position sizing patterns indicate varying levels of trader confidence.

### Trader Performance

 A small group of traders contributed a significant share of overall profits.
 Some traders remained profitable across multiple market conditions.

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook




The analysis demonstrates that market sentiment has a measurable impact on trader behavior and performance. By combining sentiment indicators with historical trading data, traders and analysts can better understand market dynamics, identify profitable conditions, and improve decision-making strategies.

This project highlights the importance of sentiment-driven analysis in cryptocurrency markets and provides a foundation for future predictive modeling and strategy development.
