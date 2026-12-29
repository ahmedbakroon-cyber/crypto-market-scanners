<p align="center"><img src="images/cover.png" alt="Illustration of market data being scanned" width="720"></p>

<h1 align="center">Crypto Market Scanners</h1>

<p align="center">Two Python tools that search hundreds of markets and send the most interesting charts to Telegram.</p>

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img alt="pandas" src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white">
<img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white">
</p>

## Overview

Checking hundreds of charts by hand is slow. These tools download the price data, measure each market with clear rules, and send a ranked summary with charts.

| Tool | Question it answers |
|---|---|
| **Bitcoin correlation scanner** | Which coins have stopped following Bitcoin? |
| **Range scanner** | Which coins move inside a price channel and are now near its lower edge? |

## How it works

```mermaid
flowchart LR
    A[Exchange data] --> B[Remove known stablecoins and quiet markets]
    B --> C[Measure each market]
    C --> D[Rank the matches]
    D --> E[Draw charts]
    E --> F[Send to Telegram]
```

## 1. Bitcoin correlation scanner

The scanner compares each coin with Bitcoin over the last 20 candles, using log returns.

- **Correlation** shows how closely the two move together.
- **Beta** shows how strongly the coin reacts to Bitcoin.
- **Excess return** shows what the coin gained after removing Bitcoin's effect. Only coins with a positive value are kept.
- **Shock mode** uses stricter limits when Bitcoin moves 3% or more within four hours.

The lower panel shows how the correlation changed over time. The dashed line is the limit.

![EGLD price with its correlation to Bitcoin](images/correlation-egld.png)

![TRX price with its correlation to Bitcoin](images/correlation-trx.png)

## 2. Range scanner

The scanner looks for a price channel over the last 20 days of hourly candles.

1. Fit a trend line and reject markets that rise or fall too steeply.
2. Build the upper and lower edges from the distance to that line.
3. Check that the price stays inside and touches both edges more than once.
4. Score the channel by trend strength (ADX), width and number of touches.

| | |
|---|---|
| ![DOT channel](images/range.png) | ![NEAR channel](images/range-near.png) |
| ![ETC channel](images/range-etc.png) | ![XMR channel](images/range-xmr.png) |

*These charts were produced by the tools from real market data in 2026.*

## Engineering challenges

**Different exchanges, one format.** The ccxt library gives a common interface. The correlation scanner tries six exchanges in order until it finds the coin.

**Short price histories.** Some exchanges return only part of the requested data. The range scanner loads older candles page by page until it has enough.

**Knowing why a market was rejected.** The range scanner counts each rejection reason, such as "too steep" or "too few touches", which makes the rules easier to tune.

**Too few liquid markets.** If the volume filter leaves too few markets, it is lowered step by step to a fixed minimum.

## Technology

Python · pandas · NumPy · Matplotlib · ccxt · CoinMarketCap API · Telegram Bot API

---

<sub>For research only. This is not financial advice. The source code is private, and I can walk through it in an interview. © 2026 Ahmed Bakroon. All rights reserved.</sub>
