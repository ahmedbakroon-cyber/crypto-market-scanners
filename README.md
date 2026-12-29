# Crypto Market Scanners

Two Python tools that scan cryptocurrency markets and send ranked charts to Telegram.

## 1. Bitcoin correlation scanner

Finds coins that have stopped following Bitcoin. It compares log returns over a rolling window and calculates correlation, beta and the remaining independent movement. Limits become stricter when Bitcoin moves sharply.

![Price and correlation chart](images/btc-correlation.png)

## 2. Range scanner

Finds coins moving inside a price channel. It fits a trend line, builds the channel from the residuals, then scores it by trend strength (ADX), width and confirmed touches.

![Detected price channel](images/range.png)

## Engineering highlights

- Reads several exchanges through one interface, with fallback between them
- Filters out stablecoins and markets with low volume
- Loads long price histories page by page

## Built with

Python · pandas · NumPy · Matplotlib · ccxt · Telegram Bot API

---
The source code is private. This page presents the project. It is for research and is not financial advice.
