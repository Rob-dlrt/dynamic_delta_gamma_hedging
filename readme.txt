Project Title
Dynamic replication of a European call option on SPY using delta hedging, with an extension to gamma hedging.

Project Goal
Simulate the replication of a sold call option using:

Daily delta hedging (buy/sell underlying),

Gamma hedging extension (adding a second option),
using realized volatility (21-day rolling) and Black–Scholes Greeks.

Repository Structure
data/ cleaned SP500 price data
notebooks/ simulation notebooks
report/ final report printed notebook

Main Steps
- Load and clean SP500 data (FRED).
- Compute log returns and realized volatility (21-day annualized).
- Implement Black–Scholes formulas: price, delta, gamma.

Daily simulation:
- compute delta (and gamma for the extension),
- adjust hedge positions,
- update cash at the risk-free rate.
- Compute final payoff and hedging P&L.
- Plot portfolio value, theoretical option value, delta, gamma, tracking error.

Dependencies
Python 3.x with:
numpy
pandas
matplotlib
scipy
pandas_datareader
yfinance

Install:
pip install numpy pandas matplotlib scipy pandas_datareader yfinance

Key Results (example run)
Initial premium received: $1,017,664
Final portfolio value: $2,441,069
Option payoff: $2,401,312
Hedging P&L: + $39,756
Gamma hedging significantly reduces tracking error.

Limitations
No transaction costs, constant rate, daily rebalancing only.
Realized volatility used instead of implied volatility.
Gamma hedge quality depends on the strike and maturity of the secondary option.

Possible Extensions
Add transaction costs
Use implied volatility or stochastic vol models

Author

Robin du Luart — Master’s in Operations Research, Columbia University