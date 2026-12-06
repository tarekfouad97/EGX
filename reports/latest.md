# EGX Swing Scan - session 2026-12-06

_Generated 2026-12-06 23:03 Cairo. Run status: **DEGRADED**._

> ⚠ Some data came from the fallback source or was dropped. See Data quality below.

**Regime: RISK-OFF** | EGX30 50,811 (-0.1% 1M) - EGX30 below 50 EMA with 20 < 50 - risk halved, breakouts suppressed

Scanned 239 stocks, 89 filtered out (currency/liquidity/volatility), **2 setups**. Sizing: 20,000 EGP capital, 1.0% risk/trade x 0.5 regime multiplier.

AI news & fundamentals review: skipped - ANTHROPIC_API_KEY not set.

| # | Ticker | Setup | Q | Close | Entry (buy-stop) | Stop | T1 | T2 | R:R T1 | Risk % | Shares | Position EGP |
|---|--------|-------|---|-------|------------------|------|----|----|--------|--------|--------|--------------|
| 1 | **SCEM** | PULLBACK | 75 | 98.90 | 99.38 | 91.21 | 111.63 | 123.89 | 1.5R | 8.2% | 12 | 1,193 |
| 2 | **AIH** | PULLBACK | 50 | 0.828 | 0.840 | 0.763 | 0.955 | 1.071 | 1.5R | 9.2% | 1,298 | 1,090 |

### 1. SCEM - Sinai Cement Co. (PULLBACK)
Non-Energy Minerals | ATR 3.748 (3.8%/day) | ADV 43.3M EGP | RSI 56.2 | EMA10 97.879 | RS vs EGX30 +7.6pts

- Uptrend: EMA20 96.68 > EMA50 93.09 > SMA200 75.72
- Pulled back toward EMA20 96.68 (low 96.71)
- RSI 56 reset, Stoch %K 44 above %D 40 and rising
- ⚠ 1M high 106.55 sits below T1 - resistance

**Fundamentals:** P/E 8.35 | P/B 4.28 | EPS 11.84 | ROE 51.3% | Div yield 0.0% | D/E 0.02 | Net income 2.28B | Mkt cap 25.79B

### 2. AIH - Arabia Investments Holding SAE (PULLBACK)
Finance | ATR 0.0314 (3.8%/day) | ADV 29.2M EGP | RSI 55.5 | EMA10 0.8070 | RS vs EGX30 +2.8pts

- Uptrend: EMA20 0.81 > EMA50 0.78 > SMA200 0.53
- Pulled back toward EMA20 0.81 (low 0.80)
- RSI 56 reset, Stoch %K 43 above %D 30 and rising
- ⚠ 1M high 0.91 sits below T1 - resistance
- ⚠ Loss-making (negative EPS/ROE/net income)

**Fundamentals:** P/E n/a | P/B n/a | EPS -0.14 | ROE -74.5% | Div yield 0.0% | D/E 8.11 | Net income -0.21B | Mkt cap 1.29B

## Data quality

Universe 297 | screener OK 239 | recovered from fallback 0 | dropped 58

**Dropped** (no fresh, complete data from any source):

- ACFR: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- ALEX: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- ALXD: screener missing ema20, ema50, sma200, stoch_k ...; fallback fetch failed (HTTP Error 404: Not Found)
- ANCC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- APPC: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- APPF: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- CID: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- CPME: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- DCCC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback also stale (last bar 2026-12-03)
- DCRC: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- EEP: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EFAC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGOTH: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS30AJ1C016-EGP: stale bar 2026-12-02 (session 2026-12-06); fallback history too short
- EGS3E071C013-EGP: screener missing sma200; fallback history too short
- EGS48271C018-EGP: stale bar 2026-12-02 (session 2026-12-06); fallback history too short
- EGS65101C015: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65621C012: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65861C014: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS659O1C015: stale bar 2026-12-02 (session 2026-12-06); fallback history too short
- EGS72L31C011: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS924Q1C012: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGWA: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- EITP: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- ELAB: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- ENPI: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- GEOS: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- GOUR: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- GROV: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- GTHE: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- HDST: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- IRAX: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- KNGC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- KORA: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- LKGP: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- MITR: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- MLIC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- MMHC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- NAMI: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- NBCC: screener missing ema20, ema50, sma200, stoch_k ...; fallback fetch failed (HTTP Error 404: Not Found)
- NBKE: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- NCGC: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- NFCI: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- NMIN: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- OCAP: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- PACH: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- PMSC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- POCO: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- RMTV: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SIEG: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- SINA: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- SMPP: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- SNFI: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- SPRK: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SUCE: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- TORA: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- WATP: stale bar 2026-12-02 (session 2026-12-06); fallback fetch failed (HTTP Error 404: Not Found)
- YAYT: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)

<details><summary>Run log</summary>

| Stage | Outcome | Detail |
|---|---|---|
| UNIVERSE | OK | 297 stocks from TradingView |
| INDEX | OK | EGX30 from TradingView |
| SESSION | OK | 2026-12-06 (newest trade in screener data) |
| VALIDATE | PARTIAL | 239 ready, 58 need recovery |
| RECOVER | PARTIAL | 0 recovered, 58 dropped |
| ENRICH | PARTIAL | previous-bar Stoch for 0/4 pullback candidates |
| SCAN | OK | 2 setups from 239 stocks |
| AI_REVIEW | SKIPPED | ANTHROPIC_API_KEY not set |

</details>

## How to use
- **Entry** is a buy-stop above the session's high: only trigger if price trades through it in the next session. Cancel if not filled within 2 sessions.
- **Stop** is hard. Sell half at **T1** (R:R column; 1.5R, or EMA20 for bounces), move stop to entry, trail the rest to **T2** (3R) or exit on a close below EMA10.
- Time stop: exit after ~10 sessions if neither target nor stop is hit.

_Analytical output only - not licensed financial advice._
