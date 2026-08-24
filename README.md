# Interest Rate Model Risk Analysis Engine
Fixed-Income Portfolio Risk Dashboard

A Python tool for analyzing interest rate risk in a fixed-income bond portfolio. It combines closed-form bond analytics (duration, convexity, DV01), deterministic rate-shock scenarios, and a Monte Carlo simulation (Vasicek short-rate model) to estimate Value at Risk (VaR) and Expected Shortfall (ES) — then renders everything into a single dashboard image with a plain-English writeup.

Features
Live yield curve — pulls current Treasury rates via yfinance (3M, 5Y, 10Y, 30Y, with 2Y interpolated), falling back to a fixed offline curve if data is unavailable.
Bond pricing & risk analytics — clean price, Macaulay duration, modified duration, convexity, and DV01 for each position, computed from actual cash flows discounted off the live curve.
Deterministic scenario analysis — portfolio P&L under configurable parallel rate shocks (default: ±50bp, ±100bp).
Monte Carlo VaR/ES — simulates the short rate under a mean-reverting Vasicek process across thousands of paths, then derives 95% VaR and Expected Shortfall from the simulated P&L distribution.
Narrative summary — auto-generated plain-English interpretation of the results, printed to console.
Dashboard — a single 2×2 chart (yield curve, scenario P&L, Monte Carlo distribution with VaR/ES markers, per-bond DV01) saved as a PNG.
Installation
bash
pip install numpy pandas scipy matplotlib yfinance

yfinance is optional — if it's not installed (or live data can't be fetched), the script automatically falls back to a hardcoded curve.

Usage
bash
python risk_dashboard.py

This will:

Print a portfolio summary (market value, DV01, per-bond risk table)
Run deterministic parallel-shift scenarios and save scenario_results.csv
Run a 5,000-path Vasicek Monte Carlo simulation and save mc_var_es_results.csv
Print a narrative interpretation of all results
Save a 4-panel dashboard to risk_dashboard.png
Configuration

All parameters live in the Config dataclass at the top of the script:

python
class Config:
    seed: int = 42
    notionals: Dict[str, float]        # bond name -> notional ($)
    n_paths: int = 5_000               # Monte Carlo paths
    n_steps: int = 252                 # simulation steps (daily, 1yr)
    vasicek_kappa: float = 0.15        # mean-reversion speed
    vasicek_theta: float = 0.035       # long-run mean rate
    vasicek_sigma: float = 0.01        # rate volatility
    confidence: float = 0.95           # VaR/ES confidence level
    parallel_shocks_bp: Tuple[int, ...] = (50, -50, 100, -100)
    fallback_curve: Dict[float, float] # used if live data fails

Edit these to change the portfolio composition, simulation size, or risk parameters.

Sample Portfolio

The default portfolio (build_sample_portfolio) holds three bonds:

Bond	Type	Notional	Coupon	Maturity
UST_5Y	Semi-annual coupon	$10,000,000	3.0%	5Y
CORP_7Y	Semi-annual coupon	$5,000,000	4.5%	7Y
ZERO_2Y	Zero-coupon	$2,000,000	—	2Y
Methodology
Pricing: Cash flows are discounted using continuous compounding off a linearly interpolated yield curve.
Duration/Convexity/DV01: Computed analytically from discounted cash flow weights; DV01 uses a 1bp curve bump.
Scenarios: The full curve is shifted in parallel and the portfolio is repriced.
Monte Carlo: The short rate follows dr = κ(θ - r)dt + σ√dt·Z (Vasicek). Only the terminal rate per path is simulated (vectorized), each terminal rate defines a flat repricing curve, and the portfolio is revalued under each — producing a P&L distribution from which VaR and ES are computed.
Output Files
risk_dashboard.png — 4-panel visual summary
scenario_results.csv — deterministic shock P&L
mc_var_es_results.csv — Monte Carlo VaR/ES summary
