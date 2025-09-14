# 📈 Market Making Simulator

This project demonstrates the design and simulation of **automated market makers (MMs)** in Python, progressing from basic mechanics to risk-aware, real-world implementations.  

The notebook provides a clear learning path:
1. **Simple Market Maker** → fixed spreads, no volatility.  
2. **Advanced Market Maker** → introduces stochastic price dynamics.  
3. **Realistic Market Maker** → trades against real market data with embedded risk management.  

---

## 🔹 1. 💰 Simple Market Maker

The **Simple Market Maker** is the most basic version, designed to introduce the mechanics of quoting and trade execution.  

### Features
- **Reference Price:** Fixed at an initial value (e.g. 100).  
- **Quote Generation:** Provides two-sided quotes using a fixed spread (e.g. 2%):
  - Bid = Price × (1 − 0.02)  
  - Ask = Price × (1 + 0.02)  
- **Trade Execution:** Executes trades at the quoted bid/ask, updating cash and inventory.  
- **Mark-to-Market PnL:** PnL = Cash + Inventory × Reference Price.  

### Limitations
- No market volatility → reference price never changes.  
- No transaction costs, skewing, or risk controls.  
- PnL tends to rise steadily because the MM always earns the spread.  

👉 This stage illustrates the *core logic of market making*: quoting both sides, executing trades, and tracking PnL.

---

## 🔹 2. ⚡ Advanced Market Maker

The **Advanced Market Maker** introduces market uncertainty by allowing the reference price to evolve. This creates realistic PnL fluctuations and highlights the role of inventory risk.  

### Features
- **Price Evolution:** Implements a *random walk* with optional drift and volatility.  
  - New Price = Old Price + Drift + Vol × ε, where ε ~ Normal(0,1).  
- **Dynamic Quotes:** Bid/ask are updated around the current reference price.  
- **Trade Simulation:** Randomly generated buy/sell orders drive changes in inventory and PnL.  
- **Visualisation:** Plots show how PnL and inventory evolve with price volatility.  

### Insights
- PnL is no longer guaranteed to rise; carrying inventory exposes the MM to market moves.  
- Even with a positive spread, adverse price moves can create drawdowns.  

👉 This stage demonstrates how *volatility introduces inventory risk* and forces market makers to think beyond simple spread capture.

---

## 🔹 3. 🛡️ Realistic Market Maker

The **Realistic Market Maker** brings in real-world constraints, using **Apple (AAPL)** daily close prices as the reference. It integrates advanced risk management techniques inspired by professional Sales & Trading desks.  

### Risk Controls & Enhancements
- **Inventory Limit:** Prevents runaway long/short positions by capping exposure.  
- **Transaction Costs:** Deducts per-share trading costs to mimic commissions/slippage.  
- **Max Drawdown Stop:** Halts trading if PnL falls too far below its peak.  
- **Value-at-Risk (VaR):**
  - Uses rolling historical volatility of AAPL returns.  
  - Computes 1-day VaR at 95% confidence.  
  - If breached, spreads are widened or trading halts (configurable).  
- **Spread Skewing:** Adjusts bid/ask dynamically based on current inventory:  
  - Long inventory → lower bid, reduce further buying pressure.  
  - Short inventory → higher bid, encourage client selling.  

### Outcomes
- Trading is no longer “risk-free”: poor inventory management or VaR breaches can trigger halts.  
- Quotes adapt to risk → showing how real market makers actively manage client flow.  
- Simulations highlight the trade-off between providing liquidity and controlling risk.

---

## 🔹 4. 🗄️ SQL Logging & Analysis

To add analytical depth, every executed trade is **logged to a SQLite database**. This enables SQL-style queries inside the notebook for reporting and diagnostics.  

### What gets logged
- Step, side (buy/sell), quantity, execution price  
- Trade cost, inventory, cash balance, PnL  
- Risk metrics: drawdown, VaR estimate, flags for VaR breach or trading halt  

### Example Queries
- **PnL summary:**
  ```sql
  SELECT MIN(pnl), MAX(pnl), AVG(pnl), SUM(trade_cost) FROM trades;
