# EGX Swing Scan - session 2026-12-23

_Generated 2026-12-23 21:26 Cairo. Run status: **DEGRADED**._

> ⚠ Some data came from the fallback source or was dropped. See Data quality below.

**Regime: RISK-OFF** | EGX30 50,806 (+1.4% 1M) - EGX30 below 50 EMA with 20 < 50 - risk halved, breakouts suppressed

Scanned 259 stocks, 124 filtered out (currency/liquidity/volatility), **4 setups**. Sizing: 20,000 EGP capital, 1.0% risk/trade x 0.5 regime multiplier.

AI news & fundamentals review: skipped - ANTHROPIC_API_KEY not set.

| # | Ticker | Setup | Q | Close | Entry (buy-stop) | Stop | T1 | T2 | R:R T1 | Risk % | Shares | Position EGP |
|---|--------|-------|---|-------|------------------|------|----|----|--------|--------|--------|--------------|
| 1 | **COPR** | PULLBACK | 80 | 0.449 | 0.454 | 0.421 | 0.504 | 0.553 | 1.5R | 7.3% | 3,030 | 1,376 |
| 2 | **EFIH** | PULLBACK | 65 | 24.01 | 24.38 | 23.55 | 25.62 | 26.87 | 1.5R | 3.4% | 120 | 2,926 |
| 3 | **GPIM** | PULLBACK | 65 | 1.62 | 1.66 | 1.57 | 1.79 | 1.93 | 1.4R | 5.4% | 1,111 | 1,844 |
| 4 | **AIH** | PULLBACK | 60 | 0.797 | 0.813 | 0.768 | 0.880 | 0.948 | 1.5R | 5.5% | 2,222 | 1,806 |

### 1. COPR - Cooper for Commercial Investment & Real Estate Development (PULLBACK)
Finance | ATR 0.0262 (5.8%/day) | ADV 27.9M EGP | RSI 52.3 | EMA10 0.4447 | RS vs EGX30 +20.9pts

- Uptrend: EMA20 0.44 > EMA50 0.44 > SMA200 0.39
- Pulled back toward EMA20 0.44 (low 0.43)
- RSI 52 reset, Stoch %K 24 above %D 24 and rising

**Fundamentals:** P/E n/a | P/B n/a | EPS n/a | ROE n/a | Div yield 0.0% | D/E 0.00 | Net income n/a | Mkt cap 0.71B

### 2. EFIH - e-finance for Digital and Financial Investments S.A.E. (PULLBACK)
Technology Services | ATR 0.704 (2.9%/day) | ADV 13.9M EGP | RSI 50.2 | EMA10 23.957 | RS vs EGX30 -1.8pts

- Uptrend: EMA20 23.99 > EMA50 23.91 > SMA200 22.36
- Pulled back toward EMA20 23.99 (low 24.00)
- RSI 50 reset, Stoch %K 55 above %D 53 and rising
- ⚠ 1M high 25.4 sits below T1 - resistance

**Fundamentals:** P/E 34.79 | P/B 9.65 | EPS 0.69 | ROE 26.4% | Div yield 1.2% | D/E 0.04 | Net income 1.94B | Mkt cap 86.74B | Next earnings 2027-03-10

### 3. GPIM - GPI For Urban Growth (PULLBACK)
Finance | ATR 0.062 (3.8%/day) | ADV 7.7M EGP | RSI 49.8 | EMA10 1.612 | RS vs EGX30 +6.6pts

- Uptrend: EMA20 1.62 > EMA50 1.62 > SMA200 1.27
- Pulled back toward EMA20 1.62 (low 1.61)
- RSI 50 reset, Stoch %K 32 above %D 29 and rising
- ⚠ 1M high 1.75 sits below T1 - resistance

**Fundamentals:** P/E n/a | P/B n/a | EPS n/a | ROE n/a | Div yield 0.0% | D/E 0.00 | Net income n/a | Mkt cap 2.65B

### 4. AIH - Arabia Investments Holding SAE (PULLBACK)
Finance | ATR 0.0263 (3.3%/day) | ADV 19.8M EGP | RSI 51.4 | EMA10 0.7875 | RS vs EGX30 +1.1pts

- Uptrend: EMA20 0.79 > EMA50 0.78 > SMA200 0.56
- Pulled back toward EMA20 0.79 (low 0.79)
- RSI 51 reset, Stoch %K 52 above %D 46 and rising
- ⚠ 1M high 0.836 sits below T1 - resistance
- ⚠ Loss-making (negative EPS/ROE/net income)

**Fundamentals:** P/E n/a | P/B n/a | EPS -0.14 | ROE -74.5% | Div yield 0.0% | D/E 8.11 | Net income -0.21B | Mkt cap 1.24B

## Data quality

Universe 297 | screener OK 259 | recovered from fallback 0 | dropped 38

**Dropped** (no fresh, complete data from any source):

- ACFR: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ALXD: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ANCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- APPF: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- CID: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- DCCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback also stale (last bar 2026-12-22)
- EEP: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EFAC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGOTH: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS3E071C013-EGP: screener missing sma200; fallback history too short
- EGS65101C015: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65621C012: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65861C014: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS72L31C011: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGWA: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ELAB: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ENPI: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- GEOS: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- GROV: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- HALN: screener missing ema50, sma200; fallback fetch failed (HTTP Error 404: Not Found)
- HDST: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- KNGC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- KORA: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- MITR: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- MLIC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- MMHC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NAMI: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NBCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NFCI: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NMIN: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- OCAP: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- PMSC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- POCO: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- RMTV: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SIEG: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SINA: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SPRK: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- YAYT: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)

<details><summary>Run log</summary>

| Stage | Outcome | Detail |
|---|---|---|
| UNIVERSE | OK | 297 stocks from TradingView |
| INDEX | OK | EGX30 from TradingView |
| SESSION | OK | 2026-12-23 (newest trade in screener data) |
| VALIDATE | PARTIAL | 259 ready, 38 need recovery |
| RECOVER | PARTIAL | 0 recovered, 38 dropped |
| ENRICH | PARTIAL | previous-bar Stoch for 0/6 pullback candidates |
| SCAN | OK | 4 setups from 259 stocks |
| AI_REVIEW | SKIPPED | ANTHROPIC_API_KEY not set |

</details>

## How to use
- **Entry** is a buy-stop above the session's high: only trigger if price trades through it in the next session. Cancel if not filled within 2 sessions.
- **Stop** is hard. Sell half at **T1** (R:R column; 1.5R, or EMA20 for bounces), move stop to entry, trail the rest to **T2** (3R) or exit on a close below EMA10.
- Time stop: exit after ~10 sessions if neither target nor stop is hit.

_Analytical output only - not licensed financial advice._
