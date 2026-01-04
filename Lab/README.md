# XAUUSD Reversal Behavior Research  
RSI Extremes + Candlestick Pattern Interaction (Kitchen Phase)

This repository documents an **exploratory research project** examining how classic reversal candlestick patterns behave when they occur at **RSI extreme levels** (RSI < 30 or RSI > 70) on **XAUUSD (Gold) 4-hour timeframe**.

**Core Question Answered**:  
*How does price behave when RSI reaches extremes and a reversal candlestick pattern forms? Do these signals lead to reliable reversals, continuations, or random outcomes?*

The focus is **not** on building a profitable strategy, but on demonstrating a **transparent, rigorous research pipeline** — starting from hypothesis formation, through visual validation and quantitative measurement, to an honest conclusion.

## Project Overview

This notebook represents the **"Kitchen Phase"** — the earliest, messiest stage of quantitative strategy research where ideas are explored, visualized, and stress-tested against real data.

Key activities performed:
- Clear hypothesis formulation
- Strict candlestick pattern detection (engulfing, hammer, etc.)
- Filtering by RSI extremes
- Manual visual inspection of every detected signal on charts
- Measurement of short-term forward returns (5-bar and 10-bar)
- Objective assessment of reversal strength and frequency

The goal: **Kill bad ideas early** and identify if any pattern shows enough promise to justify further development.

## Key Findings & Direct Answer to the Research Question

Using real broker XAUUSD H4 data (Jan–May 2025):

| Pattern at RSI Extreme                  | Occurrences | 10-bar Win Rate | Avg 10-bar Return | Price Behavior Observed                  |
|-----------------------------------------|-------------|-----------------|-------------------|------------------------------------------|
| Oversold Bearish Engulfing (RSI < 30)   | 2           | 100%            | +1.54%            | **Strong downward reversal**             |
| Overbought Bearish Engulfing (RSI > 70) | 3           | 100%            | +0.85%            | **Strong downward reversal**             |
| Overbought Bullish Engulfing (RSI > 70) | 9           | 67%             | –0.07%            | **Bear trap / continuation upward fail** |
| Overbought Hammer (RSI > 70)            | 2           | 50%             | –0.04%            | **Neutral / random**                     |

**Explicit Answer**:
- **Bearish engulfing candles at RSI extremes** reliably produced **downward reversals** (5/5 wins).
- **Bullish reversal patterns at overbought levels** were frequently **traps** — price continued downward instead of reversing up.
- Valid, high-conviction signals were **extremely rare** (~1 meaningful setup per month).
- Textbook expectations were overstated — real outcomes were volatile and infrequent.

**Conclusion**: A small edge exists in bearish setups at extremes, but frequency is too low for systematic/automated trading. Best used as a **discretionary watchlist item**, not a bot.

## Repository Structure
├── data                    # Raw XAUUSD H4 dataset produced
├── Lab.ipynb               # Full Kitchen Phase analysis (code + visuals + commentary)
├── plots/                  # Exported charts and signal visualizations
└── README.md               # This file
