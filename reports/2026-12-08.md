# EGX Swing Scan - session 2026-12-08

_Generated 2026-12-09 01:53 Cairo. Run status: **DEGRADED**._

> ⚠ Some data came from the fallback source or was dropped. See Data quality below.

**Regime: RISK-OFF** | EGX30 51,230 (+0.5% 1M) - EGX30 below 50 EMA with 20 < 50 - risk halved, breakouts suppressed

Scanned 240 stocks, 88 filtered out (currency/liquidity/volatility), **5 setups**. Sizing: 20,000 EGP capital, 1.0% risk/trade x 0.5 regime multiplier.

AI news & fundamentals review: skipped - ANTHROPIC_API_KEY not set.

| # | Ticker | Setup | Q | Close | Entry (buy-stop) | Stop | T1 | T2 | R:R T1 | Risk % | Shares | Position EGP |
|---|--------|-------|---|-------|------------------|------|----|----|--------|--------|--------|--------------|
| 1 | **ETEL** | PULLBACK | 80 | 134.75 | 135.21 | 129.70 | 143.48 | 151.74 | 1.5R | 4.1% | 18 | 2,434 |
| 2 | **INFI** | PULLBACK | 80 | 135.50 | 139.79 | 128.82 | 156.24 | 172.70 | 1.5R | 7.8% | 9 | 1,258 |
| 3 | **BQDC** | PULLBACK | 70 | 5.20 | 5.23 | 4.86 | 5.78 | 6.34 | 1.5R | 7.1% | 270 | 1,412 |
| 4 | **SCEM** | PULLBACK | 65 | 95.89 | 98.37 | 91.57 | 108.57 | 118.77 | 1.5R | 6.9% | 14 | 1,377 |
| 5 | **ETRS** | PULLBACK | 55 | 11.15 | 11.20 | 10.66 | 12.01 | 12.82 | 1.5R | 4.8% | 185 | 2,072 |

### 1. ETEL - Telecom Egypt (PULLBACK)
Communications | ATR 4.583 (3.4%/day) | ADV 666.3M EGP | RSI 50.9 | EMA10 133.696 | RS vs EGX30 +4.4pts

- Uptrend: EMA20 134.25 > EMA50 132.57 > SMA200 109.47
- Pulled back toward EMA20 134.25 (low 132.00)
- RSI 51 reset, Stoch %K 23 above %D 15 and rising

**Fundamentals:** P/E 7.68 | P/B 3.61 | EPS 17.56 | ROE 42.3% | Div yield 1.1% | D/E 0.70 | Net income 20.37B | Mkt cap 230.03B | Next earnings 2027-03-04

### 2. INFI - Ismailia National Food Industries (PULLBACK)
Consumer Non-Durables | ATR 9.858 (7.3%/day) | ADV 35.3M EGP | RSI 48.4 | EMA10 137.641 | RS vs EGX30 +12.9pts

- Uptrend: EMA20 138.14 > EMA50 134.22 > SMA200 113.42
- Pulled back toward EMA20 138.14 (low 133.75)
- RSI 48 reset, Stoch %K 22 above %D 19 and rising

**Fundamentals:** P/E n/a | P/B 11.45 | EPS n/a | ROE n/a | Div yield 0.0% | D/E 0.05 | Net income 0.07B | Mkt cap 2.76B

### 3. BQDC - Banque du Caire (PULLBACK)
Finance | ATR 0.115 (2.2%/day) | ADV 75.9M EGP | RSI 51.1 | EMA10 5.277 | RS vs EGX30 -7.3pts

- Uptrend: EMA20 5.26 > EMA50 4.92 > SMA200 4.19
- Pulled back toward EMA20 5.26 (low 5.12)
- RSI 51 reset, Stoch %K 8 above %D 7 and rising

**Fundamentals:** P/E n/a | P/B n/a | EPS n/a | ROE n/a | Div yield n/a | D/E n/a | Net income n/a | Mkt cap 79.30B

### 4. SCEM - Sinai Cement Co. (PULLBACK)
Non-Energy Minerals | ATR 3.601 (3.8%/day) | ADV 38.3M EGP | RSI 50.1 | EMA10 97.478 | RS vs EGX30 +1.0pts

- Uptrend: EMA20 96.69 > EMA50 93.37 > SMA200 76.06
- Pulled back toward EMA20 96.69 (low 95.05)
- RSI 50 reset, Stoch %K 54 above %D 50 and rising
- ⚠ 1M high 106.55 sits below T1 - resistance

**Fundamentals:** P/E 8.10 | P/B 4.15 | EPS 11.84 | ROE 51.3% | Div yield 0.0% | D/E 0.02 | Net income 2.28B | Mkt cap 25.01B

### 5. ETRS - Egyptian Transport And Commercial Services Co. (Egytrans Nosco) (PULLBACK)
Transportation | ATR 0.341 (3.1%/day) | ADV 13.9M EGP | RSI 56.6 | EMA10 11.015 | RS vs EGX30 +1.1pts

- Uptrend: EMA20 10.97 > EMA50 10.83 > SMA200 9.59
- Pulled back toward EMA20 10.97 (low 10.94)
- RSI 57 reset, Stoch %K 42 above %D 38 and rising
- ⚠ 1M high 11.58 sits below T1 - resistance

**Fundamentals:** P/E 13.79 | P/B 2.25 | EPS 0.81 | ROE 17.3% | Div yield 3.2% | D/E 0.20 | Net income 0.13B | Mkt cap 2.51B

## Data quality

Universe 296 | screener OK 240 | recovered from fallback 0 | dropped 56

**Dropped** (no fresh, complete data from any source):

- ACFR: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ALEX: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- ALXD: screener missing ema20, ema50, sma200, stoch_k ...; fallback fetch failed (HTTP Error 404: Not Found)
- ANCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- APPC: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- APPF: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- CID: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- CPME: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- DCCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback also stale (last bar 2026-12-07)
- DCRC: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- EEP: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EFAC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGOTH: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS30AJ1C016-EGP: stale bar 2026-12-07 (session 2026-12-08); fallback history too short
- EGS3E071C013-EGP: screener missing sma200; fallback history too short
- EGS48271C018-EGP: stale bar 2026-12-07 (session 2026-12-08); fallback history too short
- EGS65101C015: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65621C012: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65861C014: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS659O1C015: stale bar 2026-12-07 (session 2026-12-08); fallback history too short
- EGS72L31C011: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGWA: screener missing ema20, ema50, sma200, stoch_k ...; fallback fetch failed (HTTP Error 404: Not Found)
- EITP: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- ELAB: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- ENPI: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- GEOS: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- GROV: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- GTHE: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- HDST: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- IRAX: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- KNGC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- KORA: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- LKGP: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- MITR: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- MLIC: screener missing ema20, ema50, sma200, bb_lower ...; fallback fetch failed (HTTP Error 404: Not Found)
- MMHC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NAMI: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NBCC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NBKE: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- NCGC: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- NFCI: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- NMIN: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- OCAP: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- PACH: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- PMSC: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- POCO: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- RMTV: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SIEG: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SINA: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SMPP: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- SNFI: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- SPRK: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SUCE: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- TORA: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- WATP: stale bar 2026-12-07 (session 2026-12-08); fallback fetch failed (HTTP Error 404: Not Found)
- YAYT: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)

<details><summary>Run log</summary>

| Stage | Outcome | Detail |
|---|---|---|
| UNIVERSE | OK | 296 stocks from TradingView |
| INDEX | OK | EGX30 from TradingView |
| SESSION | OK | 2026-12-08 (newest trade in screener data) |
| VALIDATE | PARTIAL | 240 ready, 56 need recovery |
| RECOVER | PARTIAL | 0 recovered, 56 dropped |
| ENRICH | PARTIAL | previous-bar Stoch for 0/6 pullback candidates |
| SCAN | OK | 5 setups from 240 stocks |
| AI_REVIEW | SKIPPED | ANTHROPIC_API_KEY not set |

</details>

## How to use
- **Entry** is a buy-stop above the session's high: only trigger if price trades through it in the next session. Cancel if not filled within 2 sessions.
- **Stop** is hard. Sell half at **T1** (R:R column; 1.5R, or EMA20 for bounces), move stop to entry, trail the rest to **T2** (3R) or exit on a close below EMA10.
- Time stop: exit after ~10 sessions if neither target nor stop is hit.

_Analytical output only - not licensed financial advice._
