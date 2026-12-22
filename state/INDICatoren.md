# B·ORCA INDICatoren-register (53) — gegenereerd uit orca_terminal_mock.html, 2026-12-14
{: dit bestand is disk-geheugen. Niet uit chat-herinnering. Refresh bij elke batch die DEFS/AGENTS/DRAWABLE raakt.}

## Leeswijze
- **Tekenbaar** = verschijnt als overlay of pane in de grafiek (aan/uit via rail-klik of toets).
- **Agent** = welke van de 13 agents deze indicator rekent (laag, gewicht). LEEG = nog geen agent.
- **Bron**: LIVE = externe API per refresh (60 s) · AFGELEID = uit Binance-klines gerekend ·
  PROXY = eerlijke benadering van wat niet gratis/exact te krijgen is · MODEL = simulatie/heuristiek, duidelijk gelabeld.

## het register
| Indicator | Groep | Tekenbaar in grafiek | Agent | Bron |
|---|---|---|---|---|
| SMA 50 | structuur | ja · toets M | — | AFGELEID (Binance-klines) |
| SMA 200 | structuur | nee | — | AFGELEID (Binance-klines) |
| EMA 9 | structuur | ja · toets E | EMA-trendstel (S,3×) | AFGELEID (Binance-klines) |
| EMA 21 | structuur | ja · toets A | EMA-trendstel (S,3×) | AFGELEID (Binance-klines) |
| EMA 55 | structuur | ja · toets W | EMA-trendstel (S,3×) | AFGELEID (Binance-klines) |
| Ichimoku (wolk) | structuur | ja · toets J | — | AFGELEID (Binance-klines) |
| ADX (14) | structuur | ja · toets x | — | AFGELEID (Binance-klines) |
| Supertrend (10,3) | structuur | ja · toets S | — | AFGELEID (Binance-klines) |
| Donchian 20 | structuur | ja · toets D | Donchian-20 (S,2×) | AFGELEID (Binance-klines) |
| Donchian 55 | structuur | nee | — | AFGELEID (Binance-klines) |
| HH–HL / LH–LL | structuur | ja · toets g | — | AFGELEID (Binance-klines) |
| Fibonacci-retracement | structuur | ja · toets F | — | AFGELEID (Binance-klines) |
| Parabolic SAR | structuur | ja · toets P | PSAR (S,2×) | AFGELEID (Binance-klines) |
| RSI (14) | momentum | ja · toets R | RSI-14 (M,2×) | AFGELEID (Binance-klines) |
| Stochastic (14,3,3) | momentum | ja · toets y | Stochastics (M,1×) | AFGELEID (Binance-klines) |
| CCI (20) | momentum | ja · toets C | — | AFGELEID (Binance-klines) |
| Williams %R (14) | momentum | nee | — | AFGELEID |
| ROC (12) | momentum | nee | — | AFGELEID |
| MFI (14) | momentum | nee | — | AFGELEID |
| Bollinger (20,2) | vol | ja · toets B | Boll-breedte/squeeze (V,1×) | AFGELEID (Binance-klines) |
| ATR (14) | vol | ja · toets t | ATR-regime (V,1×) | AFGELEID (Binance-klines) |
| Keltner (20,1.5) | vol | ja · toets z | — | AFGELEID (Binance-klines) |
| Gerealiseerde vol 30d | vol | nee | — | AFGELEID |
| Volatiliteitsregime | vol | nee | — | AFGELEID |
| CME-gaten | vol | nee | — | PROXY |
| OBV | flow | ja · toets O | OBV-volume (O,2×) | — |
| Cumulative Volume Delta | flow | nee | — | PROXY |
| Taker buy/sell-ratio | flow | nee | — | LIVE |
| VWAP (dag) | flow | ja · toets K | VWAP-regime (O,2×) | AFGELEID (Binance-klines) |
| VWAP (week) | flow | nee | — | AFGELEID |
| Volume Profile: POC + Value Area | flow | nee | — | AFGELEID |
| Boek-dikte ±1% | flow | nee | — | LIVE |
| Boek-dikte ±5% | flow | nee | — | LIVE |
| Spread (bps) | flow | nee | — | LIVE |
| Funding rate | pos | nee | Funding 8u (P,2×) | LIVE |
| Funding 7d-gemiddelde | pos | nee | — | LIVE |
| OI-gewogen funding | pos | nee | — | PROXY |
| Open interest (totaal) | pos | nee | — | LIVE |
| ΔOI t.o.v. prijs | pos | nee | — | AFGELEID |
| Basis perp-spot | pos | nee | — | LIVE |
| LIQ-Clusters | pos | ja · toets Q | — | MODEL |
| Dunne zones (air gaps) | pos | nee | — | MODEL |
| Gerealiseerde liquidaties 24u | pos | nee | — | PROXY |
| Long/short retail | pos | nee | Long/Short-ratio (P,1×) | LIVE |
| Long/short whales | pos | nee | — | LIVE |
| Top-trader ratio | pos | nee | — | LIVE |
| Put/call + skew | pos | nee | — | LIVE |
| ETF netflows 3d | macro | nee | — | LIVE (Farside via /api/etf, KV 20u + front-cache 1u) — sinds v0.93; daarvoor dode bron/501 |
| ETF netflows 5d | macro | nee | — | LIVE (Farside via /api/etf) — sinds v0.93 |
| ETF netflows 10d + streak | macro | nee | — | LIVE (Farside via /api/etf) — sinds v0.93 |
| Stablecoin-marketcap | macro | nee | — | LIVE |
| Mempool & fees | macro | nee | — | LIVE |
| Fear & Greed | macro | nee | Angst & Gier (P,1×) | — |

## Getallen (check, geen herinnering)
- DEFS-totaal: **53** · Tekenbaar (DRAWABLE/KEY): **20** · Agent-gedekt: **14 van 53** (13 agents; EMA-trendstel dekt 3)
- Pane-kind maar NIET tekenbaar: wr, roc, mfi, cvd, taker, funding, oi → popup-only (openInd)
- ov-kind maar NIET tekenbaar: **sma200, don55, vwapw** → lowest-hanging fruit
- MACD: bestaat als agent (M, 2×) + sublint, maar staat NIET in DEFS → rail-blinde vlek

## Verbanden (het "neuronet"-ontwerp, wat de 13 agents met elkaar delen)
- **Structuur-lagen** (EMA-trendstel, Donchian, PSAR) delen dezelfde candle-close: trend verdict = stem van 3.
- **Momentum** (RSI, Stoch, MACD) bevestigen of contradiceren structuur; RSI-extremen + funding = contrarian-haak.
- **Volatiliteit** (ATR, Boll-breedte) schaalt de SIM-kegel en bepaalt of een band-break impuls is of uitschot.
- **Orderflow** (OBV, VWAP) bevestigt prijsbeweging; OBV-divergentie t.o.v. prijs = zwakte-signaal.
- **Positionering** (Funding, L/S, F&G) is de vertraagde laag: extreme positionering = brandstof voor een flip.
- **SIM-drift** leunt expliciet op RSI + EMA55 + funding (transparant, in het SIM-paneel getoond).

## Bekende gaten (eerlijk, geauditeerd uit code)
1. MACD ontbreekt in DEFS/rail (wel agent + lint).
2. 39 van 53 indicatoren zijn popup-only — bewust voor macro/afgeleide registerset, maar de 3 ov-kandidaten (sma200, don55, vwapw) kunnen alsnog getekend.
3. refresh() ververst d/h/4h/w/24u/funding/OI/L-S/F&G elke 60 s; top-trader-ratio's, OI-historie en funding-historie worden **eenmalig per sessie** geladen (niet ververst).
4. 15m-klines: alleen via ensureTF bij timeframe-wissel, niet in de 60 s-poll → 15M is "live bij openen", niet "live per 60 s".
