# EGX Swing Scan - session 2026-12-16

_Generated 2026-12-16 23:29 Cairo. Run status: **DEGRADED**._

> ⚠ Some data came from the fallback source or was dropped. See Data quality below.

**Regime: RISK-OFF** | EGX30 49,006 (-6.1% 1M) - EGX30 below 50 EMA with 20 < 50 - risk halved, breakouts suppressed

Scanned 258 stocks, 123 filtered out (currency/liquidity/volatility), **5 setups**. Sizing: 20,000 EGP capital, 1.0% risk/trade x 0.5 regime multiplier.

AI news & fundamentals review: skipped - ANTHROPIC_API_KEY not set.

| # | Ticker | Setup | Q | Close | Entry (buy-stop) | Stop | T1 | T2 | R:R T1 | Risk % | Shares | Position EGP |
|---|--------|-------|---|-------|------------------|------|----|----|--------|--------|--------|--------------|
| 1 | **SCEM** | BOUNCE | 70 | 84.01 | 88.85 | 80.42 | 97.28 | 114.14 | 1.0R | 9.5% | 11 | 977 |
| 2 | **LCSW** | BOUNCE | 70 | 31.80 | 32.51 | 29.14 | 37.23 | 42.62 | 1.4R | 10.4% | 29 | 943 |
| 3 | **BQDC** | PULLBACK | 60 | 5.10 | 5.17 | 4.91 | 5.56 | 5.95 | 1.5R | 5.0% | 384 | 1,985 |
| 4 | **INFI** | PULLBACK | 60 | 138.55 | 141.94 | 126.94 | 164.44 | 186.94 | 1.5R | 10.6% | 6 | 852 |
| 5 | **AMOC** | BOUNCE | 50 | 10.51 | 10.90 | 10.17 | 11.69 | 13.09 | 1.1R | 6.7% | 136 | 1,482 |

### 1. SCEM - Sinai Cement Co. (BOUNCE)
Non-Energy Minerals | ATR 3.965 (4.7%/day) | ADV 34.8M EGP | RSI 32.9 | EMA10 89.835 | RS vs EGX30 -13.0pts

- Above SMA200 76.82 - long-term trend intact
- RSI 33 (prev 33) oversold and turning up
- Low 83.40 pierced lower Bollinger band 84.18

**Fundamentals:** P/E 7.10 | P/B 3.64 | EPS 11.84 | ROE 51.3% | Div yield 0.0% | D/E 0.02 | Net income 2.28B | Mkt cap 21.91B

### 2. LCSW - Lecico Egypt SAE (BOUNCE)
Producer Manufacturing | ATR 2.040 (6.4%/day) | ADV 17.8M EGP | RSI 29.5 | EMA10 35.596 | RS vs EGX30 -18.0pts

- Above SMA200 31.31 - long-term trend intact
- RSI 29 (prev 27) oversold and turning up
- Low 30.67 pierced lower Bollinger band 31.90

**Fundamentals:** P/E 31.76 | P/B 0.64 | EPS 1.00 | ROE 2.6% | Div yield 0.0% | D/E 0.81 | Net income 0.24B | Mkt cap 2.65B | Next earnings 2027-03-02

### 3. BQDC - Banque du Caire (PULLBACK)
Finance | ATR 0.106 (2.1%/day) | ADV 40.8M EGP | RSI 45.0 | EMA10 5.177 | RS vs EGX30 -3.9pts

- Uptrend: EMA20 5.20 > EMA50 4.97 > SMA200 4.23
- Pulled back toward EMA20 5.20 (low 5.04)
- RSI 45 reset, Stoch %K 25 above %D 20 and rising

**Fundamentals:** P/E n/a | P/B n/a | EPS n/a | ROE n/a | Div yield n/a | D/E n/a | Net income n/a | Mkt cap 77.77B

### 4. INFI - Ismailia National Food Industries (PULLBACK)
Consumer Non-Durables | ATR 9.311 (6.7%/day) | ADV 55.6M EGP | RSI 51.2 | EMA10 136.737 | RS vs EGX30 -4.5pts

- Uptrend: EMA20 137.54 > EMA50 134.85 > SMA200 114.77
- Pulled back toward EMA20 137.54 (low 131.60)
- RSI 51 reset, Stoch %K 35 above %D 32 and rising

**Fundamentals:** P/E n/a | P/B 11.71 | EPS n/a | ROE n/a | Div yield 0.0% | D/E 0.05 | Net income 0.07B | Mkt cap 2.82B

### 5. AMOC - Alexandria Mineral Oils Co. (BOUNCE)
Energy Minerals | ATR 0.438 (4.2%/day) | ADV 57.5M EGP | RSI 23.7 | EMA10 11.196 | RS vs EGX30 -17.0pts

- Above SMA200 10.27 - long-term trend intact
- RSI 24 (prev 26) oversold, still falling; Stoch %K 7 > %D 6
- Low 10.50 within 1% of lower Bollinger band 10.47

**Fundamentals:** P/E 3.94 | P/B 2.54 | EPS 2.67 | ROE 55.3% | Div yield 11.2% | D/E 0.00 | Net income 1.33B | Mkt cap 13.57B | Next earnings 2027-03-03

## Data quality

Universe 296 | screener OK 258 | recovered from fallback 0 | dropped 38

**Dropped** (no fresh, complete data from any source):

- ACFR: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ALXD: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ANCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- APPF: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- CID: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- CPME: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- DCCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback also stale (last bar 2026-12-15)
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
- HDST: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- KNGC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- KORA: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- MITR: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- MLIC: screener missing atr, ema20, ema50, sma200 ...; fallback fetch failed (HTTP Error 404: Not Found)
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
| UNIVERSE | OK | 296 stocks from TradingView |
| INDEX | OK | EGX30 from TradingView |
| SESSION | OK | 2026-12-16 (newest trade in screener data) |
| VALIDATE | PARTIAL | 258 ready, 38 need recovery |
| RECOVER | PARTIAL | 0 recovered, 38 dropped |
| ENRICH | PARTIAL | previous-bar Stoch for 0/3 pullback candidates |
| SCAN | OK | 5 setups from 258 stocks |
| AI_REVIEW | SKIPPED | ANTHROPIC_API_KEY not set |

</details>

## How to use
- **Entry** is a buy-stop above the session's high: only trigger if price trades through it in the next session. Cancel if not filled within 2 sessions.
- **Stop** is hard. Sell half at **T1** (R:R column; 1.5R, or EMA20 for bounces), move stop to entry, trail the rest to **T2** (3R) or exit on a close below EMA10.
- Time stop: exit after ~10 sessions if neither target nor stop is hit.

_Analytical output only - not licensed financial advice._
