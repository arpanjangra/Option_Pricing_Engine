# Black-Scholes Option Pricing Engine

A quantitative finance project that implements and benchmarks two industry-standard option pricing methodologies — the analytical **Black-Scholes Model** and **Monte Carlo Simulation via Geometric Brownian Motion** — applied to real NSE-listed equities fetched live from Yahoo Finance.

> Built with a clean OOP architecture around a single `OptionPricingEngine` class, and validated through a 4-panel quantitative dashboard.

---

## Features

- **Analytical Black-Scholes Pricing** — Closed-form European call & put pricing using the exact BSM formula
- **Monte Carlo Simulation** — 50,000-path GBM simulation with **antithetic variate variance reduction**
- **Live Market Data** — Spot price and annualised historical volatility extracted in real time via `yfinance` for any NSE ticker
- **Quantitative Dashboard** — 4-panel `matplotlib` figure covering:
  - Simulated GBM price paths
  - Terminal price distribution ($S_T$)
  - Delta curve (option premium vs. spot)
  - Monte Carlo convergence to the Black-Scholes price (Law of Large Numbers)
- **Modular OOP Design** — All pricing logic is encapsulated in `OptionPricingEngine`, making it easy to extend

---

## Dashboard Preview

| Panel | Description |
|---|---|
| GBM Paths | 100 stochastic price trajectories over a 1-year horizon |
| Terminal Distribution | Histogram of 50,000 final simulated prices ($S_T$) vs. strike |
| Delta Curve | Black-Scholes call premium across a ±50% spot price range |
| MC Convergence | Monte Carlo price converging toward the analytical BS price |

> Dashboard is auto-saved as `Dash.png` on every run.

---

## Tech Stack

| Library | Purpose |
|---|---|
| `numpy` | Vectorised path simulation and payoff calculation |
| `scipy.stats` | Normal CDF for the Black-Scholes formula |
| `matplotlib` | Static 4-panel quantitative dashboard |
| `yfinance` | Live NSE/BSE market data |

---

## Installation

```bash
git clone https://github.com/your-username/black-scholes-pricing.git
cd black-scholes-pricing
pip install numpy scipy matplotlib yfinance
```

---

## Usage

Open `Black_Scholes.ipynb` in Jupyter and run all cells. The notebook has two sections:

**1. Core Engine** — The `OptionPricingEngine` class and `generate_quant_dashboard()` function

**2. Execution Pipeline** — Live data fetch, pricing, and dashboard generation

To change the target stock, edit:
```python
ticker_symbol = "LICI.NS"   # Any NSE ticker: "RELIANCE.NS", "TCS.NS", "HDFCBANK.NS"
```

The risk-free rate defaults to 7% (`r = 0.07`), reflecting the approximate Indian 10-year government bond yield. Adjust as needed.

---

## How It Works

### Black-Scholes Formula

Exact closed-form pricing of a European call option:

```
C = S₀ · N(d₁) − K · e^(−rT) · N(d₂)

d₁ = [ln(S₀/K) + (r + σ²/2) · T] / (σ · √T)
d₂ = d₁ − σ · √T
```

Put pricing uses put-call parity, implemented directly in the engine.

### Monte Carlo Engine

Stock paths are generated under risk-neutral GBM:

```
S(t+dt) = S(t) · exp[(r − σ²/2) · dt + σ · √dt · Z],  Z ~ N(0,1)
```

**Antithetic variates** are applied by stacking `Z` and `−Z` before simulation, which halves estimator variance with no additional compute cost.

### Volatility Estimation

Historical annualised volatility is computed from 1-year log returns:

```python
log_returns = np.log(Close / Close.shift(1))
sigma = log_returns.std() * np.sqrt(252)
```

---

## Sample Output

```
Fetching 1-year historical data for LICI.NS...

--- Running Pricing Models ---
Exact Black-Scholes Call Price: ₹111.66

Running Monte Carlo simulations for convergence plot...
Final Monte Carlo Call Price:   ₹111.92
```
![Quantitative Dashboard](Dash.png)
## Roadmap / Future Work

- [ ] Greeks: Delta, Gamma, Vega, Theta, Rho
- [ ] Implied Volatility solver (bisection / Brent's method)
- [ ] Asian option pricing (path-dependent, average-price payoff)
- [ ] Interactive widget with `ipywidgets` sliders for S₀, K, T, σ
- [ ] Volatility smile / skew visualisation
This project is open-source and available under the [MIT License](LICENSE).
