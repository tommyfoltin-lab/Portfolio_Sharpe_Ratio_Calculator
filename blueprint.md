# Blueprint: Populating External Data Fields

## Fields to Fill

Per holding plus portfolio total:

1. Sharpe Ratio (column, varies by timeframe selector: 1M, 3M, 6M, 1Y, 3Y, 5Y)
2. Holding Period STDEV
3. RF (10Y Yield), current value
4. Beta vs SPX (5Y monthly)
5. R Squared vs SPX (5Y monthly)
6. CC vs SPX (5Y monthly)

## Data Sources

| Source | Use | Cost | Notes |
|---|---|---|---|
| Yahoo Finance (yfinance) | Daily and monthly OHLC for tickers and SPX | Free | No API key. Rate limited but workable. Use as primary. |
| Yahoo Finance `^TNX` | 10Y treasury yield proxy | Free | No API key. Yahoo usually reports this as 10x yield, so normalize before using. |
| FRED (Federal Reserve) | DGS10 series for 10Y treasury yield | Free | Optional future upgrade. May require an API key depending on access method. Skip for the free local prototype. |
| Alpha Vantage | Backup price data | Free 25 req/day | API key required. |
| Polygon.io | Optional upgrade for real-time quotes | Paid | Skip for prototype. |

Primary free local stack: Yahoo Finance only via `yfinance`. Use `^TNX` for the risk-free proxy so the prototype runs without paid APIs or API keys.

## Calculations

All return series use log or simple returns (decide once, stay consistent). Recommend simple returns for Sharpe convention.

### Beta (5Y Monthly)
```
returns_stock = monthly_close.pct_change().dropna()
returns_spx = spx_monthly_close.pct_change().dropna()
beta = cov(returns_stock, returns_spx) / var(returns_spx)
```
60 monthly observations. If listing history is shorter, use available months and flag.

### R Squared (5Y Monthly)
```
r = corr(returns_stock, returns_spx)
r_squared = r ** 2
```

### CC (5Y Monthly)
```
cc = corr(returns_stock, returns_spx)
```
Same Pearson correlation used for R squared, just unsquared.

### Holding Period STDEV
```
prices = daily_close from buy_date to today
returns = prices.pct_change().dropna()
stdev_annualized = returns.std() * sqrt(252)
```
Annualize with 252 trading days. Display as percent.

### RF (10Y Yield)
```
Fetch Yahoo `^TNX`, latest close.
If the value is above 20, divide by 10 because Yahoo commonly quotes `^TNX`
as 10x the actual percentage yield.
```
Single scalar, refresh daily. Display as percent.

### Sharpe Ratio
```
For timeframe T:
  prices = daily_close over last T
  returns = prices.pct_change().dropna()
  ann_return = (prices[-1]/prices[0]) ** (252/len(returns)) - 1
  ann_stdev = returns.std() * sqrt(252)
  rf_avg = mean of DGS10 over period (decimal)
  sharpe = (ann_return - rf_avg) / ann_stdev
```

### Portfolio Aggregation

Weights `w_i = value_i / total_value`.

- Portfolio return: weighted average of holding returns
- Portfolio beta: `sum(w_i * beta_i)`
- Portfolio STDEV: build portfolio return series first, then take stdev. Do not weight individual stdevs.
- Portfolio R Squared, CC: regress portfolio return series against SPX
- Portfolio Sharpe: same formula, applied to portfolio return series

Cash positions (SPAXX) treated as risk-free, return equals current 10Y yield prorated, beta zero, stdev zero.

## Architecture

Minimum viable shape:

```
[Browser frontend (current index.html)]
        |
        | POST /api/metrics
        | body: { symbols: [...], buy_dates: {...} }
        v
[Backend service]
        |
        +--> Yahoo Finance (price history plus ^TNX RF proxy)
        v
   compute metrics
        |
        v
   JSON response: { per_symbol: {...}, portfolio: {...} }
```

Backend stack recommendation: Python plus FastAPI plus pandas plus yfinance. Reasons: pandas handles all return math cleanly, yfinance is the best free Yahoo wrapper, and FastAPI is one file for an MVP.

Hosting for prototype: run locally on port 8000, frontend fetches from `http://localhost:8000`. Production path: deploy backend to Vercel, Render, or AWS Lambda.

## Caching

Critical for keeping it fast and within API rate limits.

- Cache price history per symbol per day in a local SQLite or JSON file
- Refetch only the delta (new bars since last fetch)
- RF rate cache: refresh once daily
- Computed metrics: optionally cache, but recompute on weight changes

## Implementation Phases

### Phase 1: Backend skeleton
- FastAPI app, one endpoint `/metrics`
- yfinance fetch for one ticker, return raw monthly prices as JSON
- Verify against frontend by hardcoding one symbol

### Phase 2: Per holding metrics
- Add beta, R squared, CC computation
- Add holding period STDEV using the buy date passed from frontend
- Return per symbol JSON

### Phase 3: RF integration
- Fetch Yahoo `^TNX`
- Normalize yield to percent
- Return as scalar in response

### Phase 4: Sharpe per timeframe
- Frontend sends selected timeframe with request
- Backend slices price history accordingly
- Compute and return Sharpe per symbol

### Phase 5: Portfolio rollup
- Backend accepts weights
- Constructs portfolio return series
- Returns portfolio level beta, R squared, CC, STDEV, Sharpe

### Phase 6: Frontend wiring
- Replace blank dashes with values from API
- Handle loading state (spinner or "..." while fetch pending)
- Handle errors (delisted symbol, no data, etc.)

### Phase 7: Caching
- Add SQLite for prices
- Add cache invalidation on schedule

### Phase 8: Polish
- Edge cases: cash positions, short listing history, missing buy dates
- Display formatting consistency
- Cross check a few values against Yahoo or Bloomberg manually

## Open Decisions

1. Return convention: simple returns vs log returns. Recommend simple.
2. Annualization factor: 252 (trading days) vs 12 (months). Use 252 for daily, 12 for monthly.
3. Sharpe RF treatment: average over period, vs current rate, vs T-bill matched to horizon. Recommend period average of DGS10 for consistency.
4. Treatment of partial buys: weighted average buy date, vs earliest buy. Currently using earliest. Decide if that should change.
5. Risk-free for cash: SPAXX yield is roughly 10Y. Acceptable approximation.

## Cross Check Plan

Before shipping:
- Pick three holdings with known beta values from public sources (Yahoo Finance shows beta on summary pages)
- Compute via backend, compare
- Tolerance: within 0.05 absolute given different data windows
