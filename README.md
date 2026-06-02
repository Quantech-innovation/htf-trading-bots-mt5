# 📦 Three Profitable HTF Trading Bots — MT5

<div align="center">

[![MQL5](https://img.shields.io/badge/MQL5-MT5-1A1A2E?style=flat-square)](https://www.mql5.com)
[![Bots](https://img.shields.io/badge/EAs-3%20Strategies-orange?style=flat-square)]()
[![Optimized](https://img.shields.io/badge/Backtested-Strategy%20Optimizer-brightgreen?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

**Three independent, fully-tested MetaTrader 5 Expert Advisors — RSI Engine v2.1, Bollinger Bands EA, and Donchian Channel EA — each with complete risk management, trailing stops, news filters, daily limits, and configurable trading hours. Includes optimization reports and strategy assessment documentation.**

</div>

---

> 🔒 **Source code is proprietary.** Contact us for licensing or custom development.
> [github.com/Quantech-innovation](https://github.com/Quantech-innovation)

---

## 🧭 Overview

This repository packages three distinct higher-timeframe trading EAs developed and optimized as a coherent suite. Each EA implements a different market concept (momentum oscillator, volatility band mean-reversion, range breakout) but shares a common architecture: full risk management, daily P&L limits, news filter, configurable trading sessions, and trailing stop functionality.

Strategy Assessment documentation and MT5 Strategy Optimizer reports are included.

---

## 🤖 The Three EAs

### 1. The RSI Engine v2.1

An RSI-based EA supporting three signal modes simultaneously:
- **RSI Divergence** — Hidden/regular divergence detection with configurable lookback
- **Overbought/Oversold Reversal** — Classic zone reversal entries
- **Centerline Confirmation** — Optional RSI 50 crossover filter for higher-conviction entries

**Highlights:** Dynamic lot sizing via risk %, trailing stop with activation trigger, daily profit/loss limits, per-day session time filter, news filter (configurable blackout window).

---

### 2. Bollinger Bands EA

A volatility-based mean-reversion EA using Bollinger Band outer band touches as entry signals with configurable band deviation and period settings.

**Highlights:** ATR-scaled SL/TP, breakout vs. mean-reversion mode toggle, full risk management suite.

---

### 3. Donchian Channel EA

A range breakout EA using Donchian Channel highs/lows as entry levels. Enters on confirmed breakouts beyond the configurable N-bar high/low channel.

**Highlights:** Channel period optimization, trend filter integration, configurable risk management, trailing stop.

---

## 🏗️ Architecture (RSI Engine — representative)

```mermaid
graph TD
    RSI_H[RSI Indicator\nHandle + Buffer] --> DIV[Divergence Detector\nLookback N bars]
    RSI_H --> OB[OB/OS Zone Monitor\nLevel 70 / 30]
    RSI_H --> CL[Centerline Filter\nRSI cross 50]

    DIV & OB --> CONF{Signal\nConfirmation}
    CL -->|Optional filter| CONF

    CONF --> PRE[Pre-Trade Checks\nNews Filter - Session - Daily Limits - Spread]
    PRE --> OM[Order Manager\nLot Size - SL - TP]
    OM --> TRL[Trailing Stop\nActivation trigger + step]
    OM --> LOG[Daily Limit Monitor\nProfit + Loss guard]
```

---

## 🗂️ Files

```
htf-trading-bots-mt5/
├── The_RSI_Engine_v2.1.mq5       # RSI Engine — source + compiled
├── The_RSI_Engine_v2.1.ex5       # RSI Engine — compiled binary
├── Bollinger_Bands_EA.mq5        # Bollinger Bands EA — source
├── Bollinger_Bands_EA.ex5        # Bollinger Bands EA — compiled
├── Donchian_Channel_EA.mq5       # Donchian Channel EA — source
├── Donchian_Channel_EA.ex5       # Donchian Channel EA — compiled
├── ReportOptimizer-261451531.xml  # MT5 Strategy Optimizer report
├── Strategy_Assesment_Doc.xlsx   # Strategy performance assessment
├── screenshots/
└── README.md
```

---

## ⚙️ Key Parameters — RSI Engine v2.1

| Group | Parameter | Default |
|-------|-----------|---------|
| Trade Management | Risk % | `1.0` |
| Trade Management | Trailing Stop Trigger | `3000 pts` |
| RSI | Period | `14` |
| RSI | Overbought | `70` |
| RSI | Oversold | `30` |
| Signals | Use Divergence | `true` |
| Signals | Use OB/OS Reversal | `true` |
| Signals | Use Centerline Confirm | `true` |
| Daily Limits | Daily Profit Target | `$10,000` |
| Daily Limits | Daily Loss Limit | `$5,000` |
| News Filter | Minutes Before News | `10` |
| News Filter | Minutes After News | `10` |

---

## 📸 Screenshots

<div align="center">

| RSI Engine | Bollinger Bands EA | Donchian Channel EA |
|:-:|:-:|:-:|
| ![RSI](screenshots/rsi_engine.png) | ![BB](screenshots/bollinger_bands.png) | ![DC](screenshots/donchian_channel.png) |

| Optimizer Report | Strategy Assessment | |
|:-:|:-:|:-:|
| ![Optimizer](screenshots/optimizer_report.png) | ![Assessment](screenshots/strategy_assessment.png) | |

*Screenshots coming soon.*

</div>

---

## 📄 License

MIT © 2024 [Quantech Innovation](https://github.com/Quantech-innovation)

---

<div align="center">
  <sub>Built with precision by <strong>Quantech Innovation</strong> — Trading Technology & AI Automation</sub>
</div>
