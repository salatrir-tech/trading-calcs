# Trading Calculators

BETA. Free host may sleep (about 1 min cold start). Position size, pip value, margin, risk/reward and P&L arithmetic. No market data, no signals, no advice. Form 4 and 13F are not included.

## Endpoints
- GET /health: Health check
- POST /v1/position-size: Position size from risk
- POST /v1/pip-value: Pip value
- POST /v1/margin: Margin required
- POST /v1/risk-reward: Risk/reward and expectancy
- POST /v1/pnl: Profit and loss

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production.

MIT license.
