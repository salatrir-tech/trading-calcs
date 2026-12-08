# Trading Calculators

BETA. Arithmetic only: position size from account risk, pip value, margin, risk/reward with break-even win rate, and P&L with fees. All prices and rates are your inputs. No market data, no signals, no advice. Spread, slippage and gaps are not included; lots are rounded down to your lot step.

## Endpoints
- `POST /v1/position-size`
- `POST /v1/pip-value`
- `POST /v1/margin`
- `POST /v1/risk-reward`
- `POST /v1/pnl`
- `GET /health`

Free web calculators exist for the same formulas; this service is for use inside your own app.

Hosted version on RapidAPI (free plan): https://rapidapi.com/salatrirtech/api/trading-calculators . The free host may sleep (about 1 min cold start).

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production. MIT license.
