# Institutional Portfolio Analytics

**A quantitative research project comparing a portfolio constructed from Berkshire Hathaway's publicly disclosed 13F equity holdings with a passive S&P 500 ETF.**

## Research Question

How does a portfolio replicating Berkshire Hathaway's publicly disclosed US equity holdings compare with a passive S&P 500 ETF over a five-year period in terms of returns, risk, diversification, and portfolio concentration?

## Project Overview

This project aims to build a reproducible quantitative framework to:

- Collect and process historical Berkshire Hathaway 13F filings.
- Construct a portfolio using publicly available holdings data.
- Compare its historical performance against the iShares Core S&P 500 ETF (IVV).
- Evaluate risk-adjusted returns, volatility, drawdowns, and diversification.
- Visualize findings through an interactive analytics dashboard.

## Portfolio Comparison

| Portfolio | Description |
|---|---|
| Portfolio A | Replication of Berkshire Hathaway's disclosed 13F equity holdings |
| Portfolio B | iShares Core S&P 500 ETF (IVV) |
| Benchmark | S&P 500 total-return index |

## Research Period

December 27, 2021 – December 24, 2026

## Methodology

The analysis will use point-in-time holdings data. Berkshire Hathaway's reported holdings will only enter the simulated portfolio once the corresponding 13F filing becomes publicly available.

Planned performance and risk metrics include:

- Cumulative return and CAGR
- Annualized volatility
- Sharpe ratio
- Maximum drawdown
- Beta and correlation
- Portfolio concentration
- Sector allocation

## Data Sources

- SEC EDGAR — Berkshire Hathaway 13F filings
- BlackRock — iShares Core S&P 500 ETF information and holdings
- Yahoo Finance — historical market price data
- S&P Dow Jones Indices — benchmark information

## Technology Stack

- Python
- Pandas and NumPy
- yfinance
- Matplotlib and Plotly
- Streamlit
- Git and GitHub

## Important Limitations

A 13F-based portfolio is not a complete representation of Berkshire Hathaway's investments. It excludes assets such as wholly owned businesses, cash, and other positions not required to be disclosed in 13F filings.

The replication also involves reporting delays, quarterly holdings snapshots, and assumptions about portfolio rebalancing. It should not be interpreted as an exact reconstruction of Berkshire Hathaway's actual trading activity.

## Project Status

**In development.**

Data collection, portfolio construction, performance analysis, and dashboard development are planned project stages.
