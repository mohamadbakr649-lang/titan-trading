# TITAN TRADING — ZERO COST prototype

## What this is
A mobile-first web prototype for the TITAN Trading project. It includes:
- Arabic RTL dark/gold dashboard
- Simulated candlestick chart and synthetic price updates
- Preliminary demo signal scoring
- Risk/lot-size calculator
- Demo portfolio statistics and trade log
- PWA manifest and basic offline cache

## Important limitations
- All prices, candles, signals and market states in this prototype are synthetic.
- It is NOT connected to Vantage, MetaTrader 5, a broker, or a live market feed.
- The signal engine is illustrative and is not a validated trading strategy.
- The lot calculator requires the correct contract point value, tick size/value, and lot step from the broker; verify these before relying on any calculation.
- No live orders can be placed. Do not use this prototype to trade.

## Run
Open `index.html` in a browser for a basic preview. For installable PWA behavior, serve this folder over HTTPS (or localhost). On Android Chrome, open the hosted URL and choose **Install app** / **Add to Home screen**.

## Planned integration
A later MT5 bridge requires a continuously running Windows MT5 terminal or a supported broker data/API service. A phone-only MT5 app does not expose the desktop Python integration. Keep broker credentials out of the frontend and never commit them to source control.

## Next engineering milestones
1. Validate real Vantage symbol names and contract specifications.
2. Select a lawful, supported MT5/cloud bridge and secure deployment.
3. Replace synthetic candles with authenticated market data.
4. Implement and unit-test independent analysis engines.
5. Add historical replay/backtesting with spread, commission, slippage and realistic execution assumptions.
6. Only after validation, consider optional trade execution with explicit risk limits.
