# EGX Swing Scan - session 2026-12-03

_Generated 2026-12-03 17:34 Cairo. Run status: **DEGRADED**._

> ⚠ Some data came from the fallback source or was dropped. See Data quality below.

**Regime: RISK-OFF** | EGX30 50,910 (+5.3% 1M) - EGX30 below 50 EMA with 20 < 50 - risk halved, breakouts suppressed

Scanned 239 stocks, 86 filtered out (currency/liquidity/volatility), **2 setups**. Sizing: 20,000 EGP capital, 1.0% risk/trade x 0.5 regime multiplier.

AI news & fundamentals review: skipped - ANTHROPIC_API_KEY not set.

| # | Ticker | Setup | Q | Close | Entry (buy-stop) | Stop | T1 | T2 | R:R T1 | Risk % | Shares | Position EGP |
|---|--------|-------|---|-------|------------------|------|----|----|--------|--------|--------|--------------|
| 1 | **AIH** | PULLBACK | 65 | 0.804 | 0.814 | 0.761 | 0.893 | 0.973 | 1.5R | 6.5% | 1,886 | 1,535 |
| 2 | **SWDY** | PULLBACK | 55 | 116.00 | 119.84 | 113.67 | 129.10 | 138.35 | 1.5R | 5.1% | 16 | 1,917 |

### 1. AIH - Arabia Investments Holding SAE (PULLBACK)
Finance | ATR 0.0312 (3.9%/day) | ADV 24.4M EGP | RSI 50.7 | EMA10 0.8023 | RS vs EGX30 +1.8pts

- Uptrend: EMA20 0.80 > EMA50 0.78 > SMA200 0.53
- Pulled back toward EMA20 0.80 (low 0.79)
- RSI 51 reset, Stoch %K 25 above %D 23 and rising
- ⚠ Loss-making (negative EPS/ROE/net income)

**Fundamentals:** P/E n/a | P/B n/a | EPS -0.15 | ROE -40.4% | Div yield 0.0% | D/E 7.13 | Net income -0.21B | Mkt cap 1.25B

### 2. SWDY - El Sewedy Electric Company (PULLBACK)
Producer Manufacturing | ATR 3.856 (3.3%/day) | ADV 38.1M EGP | RSI 48.4 | EMA10 117.578 | RS vs EGX30 +1.7pts

- Uptrend: EMA20 117.12 > EMA50 115.82 > SMA200 98.91
- Pulled back toward EMA20 117.12 (low 115.60)
- RSI 48 reset, Stoch %K 57 above %D 57 and rising
- ⚠ 1M high 123.45 sits below T1 - resistance

**Fundamentals:** P/E 15.23 | P/B 3.71 | EPS 7.62 | ROE 25.1% | Div yield 1.6% | D/E 1.20 | Net income 15.26B | Mkt cap 248.17B | Next earnings 2027-03-17

## Data quality

Universe 296 | screener OK 239 | recovered from fallback 0 | dropped 57

**Dropped** (no fresh, complete data from any source):

- ACFR: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- ALEX: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- ALXD: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- ANCC: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- APPC: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- APPF: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- CID: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- CPME: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- DCCC: screener missing ema20, ema50, sma200, rsi ...; fallback also stale (last bar 2026-12-02)
- DCRC: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- EEP: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EFAC: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGOTH: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS30AJ1C016-EGP: stale bar 2026-12-02 (session 2026-12-03); fallback history too short
- EGS3E071C013-EGP: screener missing sma200; fallback history too short
- EGS48271C018-EGP: stale bar 2026-12-02 (session 2026-12-03); fallback history too short
- EGS65101C015: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65621C012: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS65861C014: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGS659O1C015: stale bar 2026-12-02 (session 2026-12-03); fallback history too short
- EGS72L31C011: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EGWA: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- EITP: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- ELAB: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- ENPI: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- GEOS: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- GOUR: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- GROV: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- GTHE: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- HDST: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- IRAX: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- KNGC: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- KORA: screener missing sma200; fallback fetch failed (HTTP Error 404: Not Found)
- LKGP: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- MITR: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- MLIC: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- MMHC: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- NAMI: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- NBCC: screener missing ema20, ema50, sma200, rsi_prev ...; fallback fetch failed (HTTP Error 404: Not Found)
- NBKE: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- NCGC: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- NFCI: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- NMIN: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- OCAP: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- PACH: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- PMSC: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- POCO: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- RMTV: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SIEG: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- SINA: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)
- SMPP: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- SNFI: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- SPRK: screener missing atr, vol_avg_10d, ema20, ema50 ...; fallback fetch failed (HTTP Error 404: Not Found)
- SUCE: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- TORA: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- WATP: stale bar 2026-12-02 (session 2026-12-03); fallback fetch failed (HTTP Error 404: Not Found)
- YAYT: screener missing ema20, ema50, sma200, rsi ...; fallback fetch failed (HTTP Error 404: Not Found)

<details><summary>Run log</summary>

| Stage | Outcome | Detail |
|---|---|---|
| UNIVERSE | OK | 296 stocks from TradingView |
| INDEX | OK | EGX30 from TradingView |
| SESSION | OK | 2026-12-03 (newest trade in screener data) |
| VALIDATE | PARTIAL | 239 ready, 57 need recovery |
| RECOVER | PARTIAL | 0 recovered, 57 dropped |
| ENRICH | PARTIAL | previous-bar Stoch for 0/5 pullback candidates |
| SCAN | OK | 2 setups from 239 stocks |
| AI_REVIEW | SKIPPED | ANTHROPIC_API_KEY not set |

</details>

## How to use
- **Entry** is a buy-stop above the session's high: only trigger if price trades through it in the next session. Cancel if not filled within 2 sessions.
- **Stop** is hard. Sell half at **T1** (R:R column; 1.5R, or EMA20 for bounces), move stop to entry, trail the rest to **T2** (3R) or exit on a close below EMA10.
- Time stop: exit after ~10 sessions if neither target nor stop is hit.

_Analytical output only - not licensed financial advice._
