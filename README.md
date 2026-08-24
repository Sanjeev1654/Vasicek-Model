<div align="center">

# 🏦 Fixed-Income Portfolio Interest Rate Risk Dashboard

### Duration, convexity, scenario shocks & Monte Carlo VaR/ES under a Vasicek short-rate model

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-4CAF50?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)
![NumPy](https://img.shields.io/badge/NumPy-Vectorized-013243?style=for-the-badge&logo=numpy&logoColor=white)

</div>

---

## 🧭 Overview

This project prices a fixed-income bond portfolio off a live Treasury yield curve, quantifies its interest rate risk with duration/convexity/DV01, stress-tests it against deterministic parallel rate shocks, and estimates tail risk (VaR & Expected Shortfall) via Monte Carlo simulation of a **Vasicek mean-reverting short-rate process**. Results are summarized in a plain-English narrative and rendered into a single 4-panel risk dashboard.

---

## ✨ Key Features

| | |
|---|---|
| 📉 | **Yield curve construction** — linear interpolation across tenors, with parallel-shift support (`bumped()`) that preserves curve shape |
| 💵 | **Bond pricing engine** — cashflow generation, clean price, Macaulay/modified duration, convexity, and DV01 for coupon and zero-coupon bonds |
| 🌐 | **Live Treasury data via yfinance** — pulls ^IRX/^FVX/^TNX/^TYX, with automatic fallback to a fixed curve if unreachable |
| ⚡ | **Deterministic scenario analysis** — configurable parallel rate shocks (±50bp, ±100bp, etc.) with P&L in $ and % |
| 🎲 | **Vasicek Monte Carlo simulation** — 5,000+ vectorized short-rate paths feeding a full portfolio repricing distribution |
| 📐 | **95% VaR & Expected Shortfall** — tail-risk metrics that capture fat-tail behavior deterministic shocks miss |
| 🗣️ | **Auto-generated narrative summary** — plain-English interpretation of DV01, scenario outcomes, and tail risk |
| 📊 | **4-panel dashboard** — yield curve, scenario P&L, Monte Carlo P&L distribution, and per-bond DV01 contribution |

---

## ⚙️ How It Works

┌──────────────┐ ┌───────────────┐ ┌──────────────────┐ ┌─────────────────┐
│ Fetch Live │ → │ Price Bonds │ → │ Shock & Simulate │ → │ Report & Plot │
│ Yield Curve │ │ DV01/Duration│ │ (Vasicek MC) │ │ Dashboard │
└──────────────┘ └───────────────┘ └──────────────────┘ └─────────────────┘


1. **Curve construction** — fetch live Treasury yields (yfinance) or fall back to a fixed curve
2. **Portfolio pricing** — build sample bonds, compute market value, duration, convexity, DV01 per position
3. **Deterministic shocks** — reprice the portfolio under configurable parallel rate shifts
4. **Monte Carlo simulation** — simulate terminal short rates under Vasicek dynamics, reprice the portfolio on each path, and derive the P&L distribution
5. **Risk metrics** — compute 95% VaR and Expected Shortfall from the simulated P&L distribution
6. **Reporting** — print a narrative summary and render a 4-panel dashboard

---

## 🚀 Installation

```bash
pip install numpy pandas scipy matplotlib
```

Optional, for live Treasury yield data:

```bash
pip install yfinance
```

> If `yfinance` is not installed or the live fetch fails, the script automatically falls back to a fixed offline yield curve — no crash, no manual intervention required.

---

## 🧑‍💻 Usage

Run directly:

```bash
python rate_risk_dashboard.py
```

Or use the components in your own script:

```python
from rate_risk_dashboard import (
    CFG, YieldCurve, VasicekSimulator, build_sample_portfolio,
    fetch_treasury_curve, var_and_es,
)
from datetime import datetime

as_of = datetime.today()
curve_points, is_live = fetch_treasury_curve(CFG.fallback_curve)
curve = YieldCurve(points=curve_points)

portfolio = build_sample_portfolio(as_of, CFG.notionals)
print(portfolio.risk_summary(as_of, curve))
```

This generates:
- `scenario_results.csv` — deterministic shock P&L
- `mc_var_es_results.csv` — Monte Carlo VaR/ES results
- `risk_dashboard.png` — 4-panel visual dashboard

---

## 📊 Sample Output

<table>
<tr><th>Metric</th><th>Value</th></tr>
<tr><td>Base Market Value</td><td><b>$16,513,875.73</b></td></tr>
<tr><td>Portfolio DV01</td><td>-$7,807.70</td></tr>
<tr><td>95% VaR (Monte Carlo)</td><td><b>$589,348.88</b> (3.57%)</td></tr>
<tr><td>95% Expected Shortfall</td><td><b>$866,983.41</b> (5.25%)</td></tr>
</table>

**Position-level risk:**

| Bond | Notional | Market Value | Mod. Duration | Convexity | DV01 |
|---|---|---|---|---|---|
| UST_5Y | $10,000,000 | $9,543,893.02 | 4.408 | 26.994 | -$4,387.78 |
| CORP_7Y | $5,000,000 | $5,119,891.39 | 5.705 | 45.472 | -$3,049.94 |
| ZERO_2Y | $2,000,000 | $1,850,091.32 | 1.925 | 6.000 | -$369.98 |

**Deterministic scenario P&L:**

| Scenario | P&L | P&L % |
|---|---|---|
| +50 bp parallel shift | -$385,248.51 | -2.333% |
| -50 bp parallel shift | +$395,835.36 | +2.397% |
| +100 bp parallel shift | -$760,211.59 | -4.603% |
| -100 bp parallel shift | +$802,568.21 | +4.860% |

> The book is net **short duration** — value falls as rates rise, with the bulk of that sensitivity concentrated in `UST_5Y`. Positive convexity means the gain from a rally slightly outpaces the loss from an equal-sized selloff.

---

## 🗂️ Project Structure

├── rate_risk_dashboard.py # Core pipeline: curve, pricing, scenarios, Monte Carlo, dashboard
├── scenario_results.csv # Output: deterministic shock P&L (generated on run)
├── mc_var_es_results.csv # Output: Monte Carlo VaR/ES results (generated on run)
├── risk_dashboard.png # Output: 4-panel visual dashboard (generated on run)
└── README.md


---

## 🔧 Configuration Parameters

| Parameter | Description | Default |
|---|---|---|
| `notionals` | Bond name → notional exposure ($) | `UST_5Y: $10M, CORP_7Y: $5M, ZERO_2Y: $2M` |
| `n_paths` | Number of Monte Carlo simulation paths | `5,000` |
| `n_steps` | Time steps per path | `252` |
| `vasicek_kappa` | Mean-reversion speed | `0.15` |
| `vasicek_theta` | Long-run mean short rate | `0.035` |
| `vasicek_sigma` | Short-rate volatility | `0.01` |
| `confidence` | VaR/ES confidence level | `0.95` |
| `parallel_shocks_bp` | Deterministic parallel shift scenarios (bp) | `(50, -50, 100, -100)` |
| `fallback_curve` | Offline yield curve used if live fetch fails | 5-point Treasury curve |

---

## 🧠 Methodology Notes

- **ACT/365 day count** used for all year-fraction calculations
- **Continuous compounding** throughout the yield curve and discounting
- **Parallel shift reuse** — `YieldCurve.bumped()` shifts the same interpolation points rather than resampling, so shocks never distort the curve shape near existing tenors
- **Vasicek short-rate model** — mean-reverting stochastic process (`dr = κ(θ - r)dt + σdW`), simulated path-wise and vectorized across all Monte Carlo paths simultaneously
- **VaR vs. ES** — ES being noticeably larger than VaR signals a fat left tail in the loss distribution, a risk dimension VaR alone doesn't capture

---

## 🛣️ Future Work

- [ ] Add key-rate duration (non-parallel curve shocks)
- [ ] Support additional short-rate models (CIR, Hull-White)
- [ ] Historical (non-parametric) VaR as a cross-check against Vasicek Monte Carlo
- [ ] Credit spread risk overlay for corporate bond positions

---

<div align="center">
