<div align="center">

# MA TradeLab (v2.9.0)
### Professional Desktop Trading Workstation: Native DeepCharts Multi-Charting, AI Trading Specialist, Prop Firm Engine, Live Financial News & Trading Journal

**English** | [العربية](README.ar.md)

[![Release](https://img.shields.io/badge/Release-v2.9.0-gold?style=for-the-badge&logo=github&logoColor=white)](https://github.com/m4whw/MATradelab/releases/tag/v2.9.0)
[![Platform](https://img.shields.io/badge/Platform-Windows_10%2B_%7C_64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/m4whw/MATradelab/releases/tag/v2.9.0)
[![Framework](https://img.shields.io/badge/.NET-8.0_WPF-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Security](https://img.shields.io/badge/Privacy-100%25_Offline_Local_Storage-2ea44f?style=for-the-badge&logo=sqlite&logoColor=white)](#security--data-privacy)

</div>

---

## Table of Contents
- [Overview](#overview)
- [Core Capabilities](#core-capabilities)
  - [1. Smart Trading Journal & Statistical Analytics](#1-smart-trading-journal--statistical-analytics)
  - [2. Prop Firm Intelligence Engine (PFIE)](#2-prop-firm-intelligence-engine-pfie)
  - [3. Pre-Trade Decision Engine & Risk Management](#3-pre-trade-decision-engine--risk-management)
  - [4. Personal & Trading Financial Management](#4-personal--trading-financial-management)
  - [5. Economic Calendar & Studio Audio Alerts](#5-economic-calendar--studio-audio-alerts)
  - [6. Direct Platform Connectors (MT5, NinjaTrader 8, ATAS)](#6-direct-platform-connectors-mt5-ninjatrader-8-atas)
  - [7. DeepCharts & MenthorQ Gamma Converter](#7-deepcharts--menthorq-gamma-converter)
  - [8. Live Trading Radio & Ambient Focus Station](#8-live-trading-radio--ambient-focus-station)
- [Official Documentation](#official-documentation)
- [Download & Verification](#download--verification)
- [Technical Specifications](#technical-specifications)
- [Security & Data Privacy](#security--data-privacy)
- [Author & Official Channels](#author--official-channels)

---

## Overview

**MA TradeLab** is an ultra-high performance Windows desktop workstation engineered specifically for professional futures, forex, and equities traders, as well as proprietary firm (Prop Firm) traders (Topstep, Apex Trader Funding, Tradeify, MyFundedFutures, FTMO).

It unifies an **advanced trade journaling engine**, a **real-time prop compliance risk guardian**, a **pre-trade quantitative execution gatekeeper**, a **live economic calendar with studio human voice alerts**, a **comprehensive personal & trading financial ledger**, and **zero-latency local platform connectors**—all running 100% offline with zero external cloud dependencies.

---

## Core Capabilities

### 1. Smart Trading Journal & Statistical Analytics
- **Multi-Asset Trade Journaling**: Log trades across CME/NYMEX Futures (NQ, ES, YM, RTY, GC, CL), Spot Forex, and Equities with contract sizing, exact tick calculations, commissions, and gross/net realized P&L.
- **Advanced Mathematical Performance Metrics**:
  - **Expectancy & Expectancy Ratio**: Calculate the true statistical edge per dollar risked.
  - **Win Rate & Profit Factor**: Real-time evaluation of execution quality.
  - **Average Win / Loss and R-Multiple Tracking**: Normalize performance across different market regimes and capital sizes.
- **Visual Trade Archiving**: Attach multi-timeframe chart screenshots, entry trigger reasoning, trade behavioral ratings, and emotional discipline notes.

### 2. Prop Firm Intelligence Engine (PFIE)
- **Real-Time Trailing Drawdown Tracking**: Dynamic intraday and End-of-Day (EOD) threshold tracking with automated lock-in detection at funded milestones.
- **Daily Loss Limit (DLL) Protection**: Live calculation of remaining loss allowance with visual alerts to prevent rule breaches.
- **Consistency & Scaling Calculations**: Live validation of maximum daily profit percentage rules and contract scaling limits.
- **Buffer & Payout Planning**: Calculate exact risk runway and eligible payouts based on firm evaluation terms.

### 3. Pre-Trade Decision Engine & Risk Management
- **Pre-Flight Execution Checklist**: Cognitive gate requiring verification of market conditions, strategy confluence, and emotional discipline prior to execution.
- **Dynamic Position Sizing**: Accurate contract sizing based on stop-loss distance, tick values, and account dollar risk tolerance.
- **R:R Validation**: Enforces mandatory risk-to-reward ratios before clearance.
- **News Blackout Window Lock**: Visual alerts and checklist blocks around high-impact macro releases.

### 4. Personal & Trading Financial Management
- **Consolidated Net Worth Tracking**: Monitor trading balances, prop accounts, bank reserves, and investment assets in a single interface.
- **Monthly P&L Ledger**: Interactive calendar displaying daily trading results alongside personal income and living expenses.
- **Prop Firm Payout Ledger**: Track evaluation fees, reset costs, and gross/net payouts to calculate true Lifetime Prop ROI.
- **Tax Reserve Calculator**: Estimate recommended tax allocations from trading profits.

### 5. Economic Calendar, Yahoo Business Live News & Studio Audio Alerts (v2.9.0)
- **Upgraded Macroeconomic Radar**: Native C# FairEconomy primary engine with `Surprise %`, color-coded `Actual` results, Currency filter, active Impact highlights, and event-driven post-release `Actual` polling.
- **Yahoo Business Live News & Instant Arabic Translation**: Real-time financial headlines (`Yahoo Finance` JSON + MarketWatch/CNBC RSS failover), 3-minute auto-refresh, and single-batch AI Arabic translation & sentiment tagging with `<1ms` persistent cache.
- **Studio-Quality Voice Announcements**: Clear human-voice audio alerts 15 minutes, 5 minutes, and 1 minute prior to High-Impact releases with persisted audio preferences.

### 6. Native DeepCharts Interactive Multi-Charting Engine (v2.6.0 – v2.8.0)
- **Built-In 60 FPS WPF Multi-Charting**: 1 / 2-Split / 4-Grid independent panes with synchronized crosshair, DeepVision / Neptune / ClassicDark themes, and 50,000-bar GZip local cache.
- **Institutional Profiles & Indicators**: Daily/Weekly/Monthly Volume Profile (POC/VAH/VAL/nPOC/Delta/Fading), TPO Market Profile (IB/Single Prints/Poor High-Low), Multi-Period VWAP (`±1σ/2σ/3σ`), CVD Candlesticks + Automatic Divergences, `Skender.Stock.Indicators`, and sandboxed `TradeScript` custom indicators.
- **Interactive Drawings & Global Sync**: 10+ drawing tools (Trendline, Fib, FRVP, Parallel Channel, Long/Short R:R, AVWAP), `🌐 Global` per-symbol drawing sync, TradingView-style Indicator Legend, and Object Tree.

### 7. Internal AI Trading Specialist & Performance Coach (v2.8.0)
- **Multi-Provider AI Hub**: Isolated per-provider profiles for **Gemini 3.5+/3.8/4.x**, **Claude**, **LM Studio / OpenAI-Compatible**, and local **Ollama**, with automatic local runtime discovery.
- **6 Institutional Chart Analysis Schools**: Auction Market Theory (AMT), Volume Analysis (VSA), Smart Money Concepts (SMC/ICT), Wyckoff, Price Action, and Multi-School Confluence with direct AI chart drawing.
- **AI Performance Coach**: Analyzes journal expectancy, Sharpe/Sortino/Calmar ratios, and execution discipline directly in Analytics.

### 8. Direct Platform Connectors & Live 0ms Data (MT5, NinjaTrader 8, ATAS)
- **NinjaTrader 8 Native Add-On (`:18080`)**: Real exchange bars (`/api/bars`), live 0ms tick streaming (`/api/subscribe`), front-month futures resolution, and automatic execution sync.
- **1-Click Historical MT5 Report Import & Live EA (`:18082`)**: Offline HTML/CSV parsing + 250ms-throttled live tick/trade bridge.
- **ATAS Order Flow Connector (`:18081`)**: Direct local HTTP/WebSocket bridge for CME futures executions and live ticks.

### 9. DeepCharts & MenthorQ Gamma Converter, SQLite Backup & LibVLCSharp Radio
- **MenthorQ Gamma Converter**: Parse options gamma levels into DeepCharts JSON levels.
- **Online SQLite Backup & Restore**: Live WAL-safe database backup, `PRAGMA integrity_check`, and safety-snapshotted restore.
- **MA Radio (LibVLCSharp)**: Broadcast-grade audio streaming with 3s adaptive buffer and compact sidebar mini-player.

---

## Official Documentation

Comprehensive step-by-step guides are available in both English and Arabic:

| Guide | English | العربية |
| :--- | :--- | :--- |
| **Installation & Setup** | [View Guide](docs/en/installation.md) | [عرض الدليل](docs/ar/installation.md) |
| **Getting Started** | [View Guide](docs/en/getting-started.md) | [عرض الدليل](docs/ar/getting-started.md) |
| **Features & Architecture** | [View Guide](docs/en/features.md) | [عرض الدليل](docs/ar/features.md) |
| **Changelog & Releases** | [View Guide](docs/en/changelog.md) | [عرض الدليل](docs/ar/changelog.md) |

---

## Download & Verification

MA TradeLab v2.9.0 self-contained binaries are published as official GitHub Release assets:

| Package | Filename | Size | SHA-256 Checksum | Download |
| :--- | :--- | :--- | :--- | :--- |
| **Setup Installer** | `MATradeLab_Setup.exe` | 252.87 MB | `37f007f1cccd35d21f7c20e881e4e32df49a982e75ace7addde5e0e385275e7e` | [Download Installer](https://github.com/m4whw/MATradelab/releases/download/v2.9.0/MATradeLab_Setup.exe) |
| **Portable Edition** | `MA_TradeLab_v2.9.0_Portable.zip` | 182.24 MB | `0c1fa08b2075c57bf36c4c17b172c0fe0f3e74e84751ea785e1374c38eb7fdb3` | [Download Portable](https://github.com/m4whw/MATradelab/releases/download/v2.9.0/MA_TradeLab_v2.9.0_Portable.zip) |

All official checksums are listed in [SHA256SUMS.txt](https://github.com/m4whw/MATradelab/releases/download/v2.9.0/SHA256SUMS.txt).

### Verifying Hashes in Windows PowerShell:
```powershell
Get-FileHash -Algorithm SHA256 "MATradeLab_Setup.exe"
Get-FileHash -Algorithm SHA256 "MA_TradeLab_v2.9.0_Portable.zip"
```

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Current Version** | `v2.9.0` |
| **Release Date** | December 27, 2026 |
| **Target Framework** | Microsoft .NET 8.0 (WPF, x64) |
| **Supported OS** | Windows 10 (1903+) / Windows 11 (64-bit) |
| **Database Engine** | Embedded SQLite 3 (WAL mode enabled) |
| **Security Encryption** | Windows DPAPI (`CurrentUser` scope) |
| **Supported Platforms** | MetaTrader 5, NinjaTrader 8, ATAS |

---

## Security & Data Privacy

- **100% Offline Architecture**: MA TradeLab operates completely locally. It does not send telemetry, analytics, trade logs, or personal information to any external server.
- **Hardware-Level Encryption**: Sensitive configurations (such as local connector tokens) are encrypted on your physical machine via the Windows **Data Protection API (DPAPI)**.
- **Full Data Ownership**: Your trading journal and financial history remain entirely in your control in a standard SQLite database (`matradelab.db`).

---

## Author & Official Channels

Developed with precision by **Mohamed Abdelaziz**.

- **Official Product Page (English)**: [mohamed-abdelaziz.com/en/learning/tools/matradelab](https://mohamed-abdelaziz.com/en/learning/tools/matradelab)
- **Official Product Page (Arabic)**: [mohamed-abdelaziz.com/ar/learning/tools/matradelab](https://mohamed-abdelaziz.com/ar/learning/tools/matradelab)
- **GitHub Repository**: [github.com/m4whw/MATradelab](https://github.com/m4whw/MATradelab)
- **GitHub Releases**: [github.com/m4whw/MATradelab/releases](https://github.com/m4whw/MATradelab/releases)
- **Interactive Documentation**: [m4whw.github.io/MATradelab](https://m4whw.github.io/MATradelab/)

---

<div align="center">
<sub>© 2026 Mohamed Abdelaziz. All rights reserved. MA TradeLab is engineered for elite quantitative and discretionary traders worldwide.</sub>
</div>
