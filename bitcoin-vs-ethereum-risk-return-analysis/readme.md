# Bitcoin vs Ethereum — Risk & Return Analysis

## Project Overview

This project analyzes and compares the risk and return profiles of Bitcoin and Ethereum over a one-year period.

Using daily price data, the analysis focuses on:
- cumulative returns
- rolling volatility
- comparative performance dynamics

The goal is to assess the trade-off between risk and return across both assets using reproducible, API-based data extraction.

## Data Source

Price data is retrieved programmatically from the CoinGecko public API.

- Frequency: daily
- Currency: USD
- Time window: last 365 days

Data is accessed via HTTP requests, parsed from JSON responses, and transformed into structured pandas DataFrames.

## Methodology

The analysis follows these steps:

1. Extract daily price data via API requests
2. Convert timestamps and enforce chronological ordering
3. Remove incomplete or irregular observations
4. Compute daily returns
5. Calculate rolling metrics:
   - 7-day moving average
   - 7-day rolling volatility
6. Derive cumulative returns for cross-asset comparison

## Key Visualizations

The following visualizations are produced:

- Price evolution over time
- 7-day rolling volatility comparison
- Cumulative return comparison (base = 1)

All charts are aligned on a common time axis to enable direct comparison between assets.

## Key Insights

Based on the observed volatility and cumulative return patterns:

- Ethereum exhibits higher short-term volatility and more pronounced volatility spikes compared to Bitcoin.
- Despite higher volatility, Ethereum does not consistently outperform Bitcoin in cumulative returns.
- Bitcoin demonstrates a comparatively more stable risk profile with similar long-term performance.
- The results highlight that higher volatility does not necessarily translate into superior cumulative returns.

## Tools & Technologies

- Python
- pandas
- requests
- matplotlib
- Jupyter Notebook
- CoinGecko API