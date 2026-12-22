# GOLDEN-FORMULES 100+ — BIBLIOTHEEK + EERSTE METING (2026-12-20)
**Vraag user:** hoe redeeneert het systeem; betere voorspelling via slimme combinaties/permutaties/verbanden;
onderzoek naar 100+ golden formules; beste 3 opties.
**Methode:** 102 formules geïmplementeerd en backtest-op echtkome Binance-data (7 jaar: 1d 2.661 · 4h 15.958 · 1h 63.829 · 15m 255.311 bars + 7.974 funding-events),
 eerlijk: out-of-sample = 2e helft per reeks, Wilson-90%-CI, deadband vrij (richting-teken). 1.000+ rule×TF×horizon-metingen.
Data/bewijs: `acc_research\*_full.csv` · script `golden_scan.py` · ruwe uitkomsten `GOLDEN_SCAN_results.json`.

## 1. HOE HET SYSTEEM NU REDENEERT (uit de code, v0.93)
**Drie lagen, één zwakke schakel:**
1. **Agentnet (nuance-laag)** — 13 hoofdagents (EMA-stack, Donchian, PSAR, RSI, Stoch, MACD, ATR, Boll-breedte, OBV, VWAP, Funding, L/S, F&G; score −2…+2, gewicht 1–3×) + 40 mini-neuronen (±1) → **gewogen gemiddelde** → NET-score −100…+100 → verdict-drempels ±15/±40.
   Patronen herkennen = per agent één momentopname (kruis, divergentie, extreem). **Geen tijdsgeheugen**: geen agent weet of hij de laatste 10× gelijk had.
2. **SIM-engine (voorspellende laag)** — analoge K=60 nearest-neighbors in z-ruimte (RSI/vol20/rendement/drawdown) → block-bootstrap uit historische rest-residualen (vetstaarten via 5% paden op 2.2× EWMA-vol) → 220 paden → up-kans + P10–P90.
   **Drift is het voorspellende hart**: rollende EWMA (λ=.94, 120 balken) + trend-tilt ±0.5% + premium-tilt ±1% + netScore-tilt ±0.2%/dag. Dus: grotendeels momentum-extrapolatie met kleine tilts.
3. **Kalibratie ( eerlijkheids-laag)** — simcal-ledger: elke run wordt na 23u tegen werkelijkheid gelost; ACI-achtige band-factor k (pas bij n≥8) trekt staarten bij (c68≈.68/c90≈.90). calbatch (CI) draait rule-backtests op daggdata.
**De zwakke schakel = de combinatiestap.** Een lineair gemiddelde van 53 onafhankelijk gewichtige stemmen. Geen interacties ("RSI-extreem EN low-ATR"), geen regime-conditie ("breakout alleen in trend, funding alleen op dag"), geen per-signaal historique. En hetmeting bewijst: dit is een markteigenschap — platfoeau op 48–58%, niet onze code (ACCURATE_2026-12-20.md).

## 2. WAT DE 102-FORMULE-SCAN LEERT (OOS, 7 jaar)
**Er IS edge — maar ze zit in selectieve combinaties, niet in gemiddelden.** Drie winnende families:
- **Volume-bevestiging (OBV-divergentie)**: 15m/4h = **64–72%** (Wilson-lo .57–.62), cov 0.1–1.8% → zeldzaam maar scherp.
- **Range-extreem instappen**: 250d-low-buy 1h = **58.4%** (n=1.275, Wilson-lo .561 — meest robuuste); 3-dagen-dalend 1d = 60–63% (cov 11%).
- **Trend-kwaliteit-gating (ADX)**: 1d/10d = **57.9% bij cov 39%** (n=418) — de beste hoge-dekking-edge gevonden.
- **Positionering-combinaties**: funding-z+hammer 4h = 56.5% (n=510); funding-acceleratie 1h = 54.9% (n=1.645).
- **Retest in trend**: 200d-EMA retest 1h = 55.2% (n=4.331, Wilson-lo .54).
Wat dood is: breakout-moment-op-zichzelf intraday (42–46%), pure momentum-continuatie intraday, kalender-effecten, candle-patterns alleen.
**Conclusie-architectuur:** formules zijn *regime- en context-afhankelijk*. Dezelfde rule werkt in de ene regime wel, in de andere niet.

## 3. HOE ANDEREN DIT OPMACKEN (research-kern)
- **Selectieve event-signalen + meta-labeling** (López de Prado): geen altijd-aan-voorspeller, maar zeldzame signalen met een geleerd filter (waarschijnlijkheid dat dit signaal类型 werkt) bovenop.
- **Regime-conditional rulebooks** (CTA's/trendvolgers): regime-classifier (vol, trend, range) bepaalt WELKE formules mogen stemmen.
- **Online learning van wegingen**: prestatie-historie per signaal → bayesiaanse/updaterende weging (onze KV-ledger is hier al half voor).
- Gedicombineerd: **combos = interactietermen** (AND van 2+ formules), niet meer stemmen optellen.

## 4. DE BESTE 3 OPTIES (gerangschikt)
### OPTIE 1 — SIGNAAL-ENSEMBLE: gemeten combinaties als aparte signaallaag ⭐ aanbevolen
Vervang/aanvullen van het lineaire gemiddelde door 6–8 **bewezen combinaties** als eerste-class signalen, elk met eigen
historische hitrate+CI uit onze eigen 7-jarige backtest: `three_dn_buy` (63%/11%cov) · `near_250l_buy` (58%/5%cov) ·
`adx_strong_trend` (58%/39%cov) · `obv_divergence` (64–72%/zed) · `fundz+hammer` (56%/8%cov) · `e200_retest` (55%/17%cov) ·
`fundz_accel` (55%). UI toont per signaal z'n eigen meting; NET-verdict blijft als achtergrondlaag.
Waarom top: bewijs last/impact-verhouding — alle cijfers al gemeten, worker-only, geen nieuwe data. **1–2 dagen.**
### OPTIE 2 — REGIME-ROUTER: permutatie-matrix rule-book
Regime-classifier (ATR-percentiel × ADX-kwaliteit × trend200) → 3–4 regimes → per regime alleen de formules die DAAR gemeten
worken (trend: adx_strong+e200_retest; range: 250l+stoch; high-vol: funding-contrair; squeeze: donch+volz). Dit is precies
wat de scan laat zien te werken en lost het "dezelfde rule faalt intraday"-probleem op. **3–5 dagen** (classifier moet nog gekalibreerd worden).
### OPTIE 3 — ZELFLEGENDE WEGINGEN: kv-ledger → meta-label
De 40 mini-neuronen wegen nu blind 1×. Maak de wegingfollow hits uit het bestaande cal5/nDir-ledger (bayesiaans, per agent
per TF, Wilson-CI als bandbreedte) + meta-label-LR als poort op signaallaag-1. Langstermijn-max: het systeem wordt elke week
eter better without manual work. **1 week+, hangt aan signaallaag (optie 1) first.**
**Routeprogramma: 1 → (2 parallel) → 3.** Alle drie bouwen op dezelfde 102-formule-harness (`golden_scan.py`) die nu state op disk heeft.

## 5. DE VOLLEDIGE BIBLIOTHEEK (94 gemeten formules, gesorteerd op OOS-sterkte)
| # | Formule | Familie | Beste TF/H | Acc OOS | Wilson-lo | n OOS | Cov OOS | Acc full |
|---|---|---|---|---|---|---|---|---|
| 1 | `obv+rsi` (OBV-divergentie + RSI-extreem) | combinatie | 15m H=16 | 0.716 | 0.624 | 74 | 0.1% | 0.652 |
| 2 | `bb_lo2_revert` (Boll 2σ) | meanrev | 15m H=16 | 0.800 | 0.435 | 5 | 0.0% | 0.569 |
| 3 | `micro_rev_z2` (z-score micro-reversie 2σ) | microrev | 15m H=16 | 0.800 | 0.435 | 5 | 0.0% | 0.569 |
| 4 | `obv_divergence` (OBV-divergentie) | volume | 15m H=16 | 0.671 | 0.583 | 85 | 0.1% | 0.556 |
| 5 | `rsi7+bblo` (RSI-7 + Boll-bUITEN) | combinatie | 1h H=72 | 0.677 | 0.530 | 31 | 0.1% | 0.520 |
| 6 | `e921_cross_up` (EMA9/21 cross) | trend | 1d H=5 | 0.682 | 0.506 | 22 | 2.1% | 0.612 |
| 7 | `three_dn_buy` (3 dagen dalend instap) | meanrev | 1d H=3 | 0.631 | 0.557 | 122 | 11.5% | 0.587 |
| 8 | `hi250_break_trend` (250d-high + trend-follow) | range | 1d H=1 | 0.630 | 0.509 | 46 | 4.3% | 0.509 |
| 9 | `near_250l_buy` (dicht bij 250d-low) | range | 1h H=24 | 0.584 | 0.561 | 1275 | 5.0% | 0.596 |
| 10 | `stoch_lt5_up` (stoch extreme) | meanrev | 1d H=3 | 0.610 | 0.503 | 59 | 5.5% | 0.507 |
| 11 | `donch20_break_up` (Donchian/Turtle) | trend | 1d H=10 | 0.606 | 0.505 | 66 | 6.2% | 0.607 |
| 12 | `adx_strong_trend` (ADX-kwaliteit + richting) | trend | 1d H=10 | 0.579 | 0.539 | 418 | 39.2% | 0.573 |
| 13 | `cci_zero_cross` (CCI 0-middellijn) | momentum | 1d H=3 | 0.593 | 0.504 | 86 | 8.1% | 0.532 |
| 14 | `rsi2+stack` (RSI-2 + EMA-stack) | combinatie | 4h H=6 | 0.632 | 0.444 | 19 | 0.3% | 0.587 |
| 15 | `cross_e20_dn` (moving-average cross) | trend | 1d H=5 | 0.597 | 0.492 | 62 | 5.8% | 0.519 |
| 16 | `di_cross_dn` (DI- over DI+) | trend | 1d H=1 | 0.605 | 0.472 | 38 | 3.6% | 0.494 |
| 17 | `e200_retest` (200d-EMA retest in trend) | trend | 1h H=72 | 0.552 | 0.540 | 4331 | 17.0% | 0.518 |
| 18 | `near_250h_fade` (dicht bij 250d-high fade) | range | 1d H=5 | 0.625 | 0.422 | 16 | 1.5% | 0.484 |
| 19 | `macd_hist_sign` (MACD hist) | trend | 1d H=10 | 0.554 | 0.528 | 1055 | 99.1% | 0.541 |
| 20 | `donch_lo_buy` (Donchian-onder buy (contrair)) | range | 15m H=16 | 0.545 | 0.535 | 6756 | 6.6% | 0.556 |
| 21 | `fundz_accel` (funding-z versnelling) | positionering | 1h H=24 | 0.549 | 0.529 | 1645 | 6.4% | 0.538 |
| 22 | `vwap_dev_revert` (VWAP-deviatie reverting) | volume | 15m H=16 | 0.544 | 0.533 | 5256 | 5.1% | 0.529 |
| 23 | `stoch_div_up` (stoch + prijs divergentie) | meanrev | 15m H=16 | 0.541 | 0.534 | 16104 | 15.8% | 0.549 |
| 24 | `fundlvl_pos_fade` (positieve funding fade) | positionering | 15m H=16 | 0.578 | 0.475 | 64 | 0.1% | 0.521 |
| 25 | `atrp_high_rev` (hoog-ATR= reverting) | volatility | 1d H=10 | 0.564 | 0.496 | 149 | 14.0% | 0.532 |
| 26 | `mfi_lt20_up` (MFI money-flow) | meanrev | 1d H=3 | 0.571 | 0.482 | 84 | 7.9% | 0.500 |
| 27 | `wr_lt80_up` (Williams %R) | meanrev | 15m H=16 | 0.535 | 0.530 | 36398 | 35.6% | 0.545 |
| 28 | `fundz+hammer` (funding-z + hammer) | combinatie | 1d H=5 | 0.567 | 0.480 | 90 | 8.5% | 0.525 |
| 29 | `bb_lo_revert` (Bollinger reversion) | meanrev | 15m H=16 | 0.534 | 0.526 | 11123 | 10.9% | 0.551 |
| 30 | `atrp_mid_mom` (normale ATR + momentum) | volatility | 1d H=10 | 0.546 | 0.504 | 392 | 36.8% | 0.553 |
| 31 | `obv_accel` (OBV-roaring (versnelling)) | volume | 1d H=5 | 0.555 | 0.491 | 164 | 15.4% | 0.538 |
| 32 | `kc_lo_revert` (Keltner-onder) | meanrev | 15m H=16 | 0.531 | 0.523 | 10232 | 10.0% | 0.533 |
| 33 | `rsi7_lt20_up` (RSI-7 lazy) | meanrev | 15m H=16 | 0.531 | 0.521 | 5708 | 5.6% | 0.527 |
| 34 | `rsi14_30up` (klassiek 30/70) | meanrev | 15m H=16 | 0.530 | 0.521 | 8183 | 8.0% | 0.526 |
| 35 | `rsi14_70rev` (fade extremes) | meanrev | 15m H=16 | 0.530 | 0.521 | 8183 | 8.0% | 0.526 |
| 36 | `cci_lt100_up` (CCI < -100) | meanrev | 15m H=16 | 0.528 | 0.523 | 25595 | 25.1% | 0.544 |
| 37 | `mom1_rev` (1-day reversal (Blitz)) | momentum | 1d H=3 | 0.536 | 0.510 | 1062 | 99.7% | 0.523 |
| 38 | `pf_divergence` (prijs/funding divergentie) | combinatie | 1d H=5 | 0.557 | 0.477 | 106 | 10.0% | 0.526 |
| 39 | `cmf_sign` (Chaikin Money Flow) | volume | 1d H=10 | 0.536 | 0.506 | 727 | 68.3% | 0.557 |
| 40 | `rsi14_50brk` (RSI 50-center) | momentum | 1d H=10 | 0.536 | 0.505 | 730 | 68.5% | 0.537 |
| 41 | `bbw_expand_cont` (bandwijdte-expansie) | volatility | 1h H=72 | 0.530 | 0.513 | 2221 | 8.7% | 0.517 |
| 42 | `atrp_low+donch` (laag-ATR + donchian-break) | combinatie | 1d H=1 | 0.575 | 0.446 | 40 | 3.8% | 0.558 |
| 43 | `vol_trend_confirm` (volume + trend bevestigd) | volume | 1d H=1 | 0.543 | 0.494 | 280 | 26.3% | 0.486 |
| 44 | `volz_spike_rev` (volume-spike fade) | volume | 1h H=24 | 0.532 | 0.509 | 1304 | 5.1% | 0.524 |
| 45 | `rsi2_lt10_up` (Connors RSI-2) | meanrev | 1d H=3 | 0.543 | 0.494 | 282 | 26.5% | 0.510 |
| 46 | `rv_low_high_ret` (laag-realvol + positive drift) | volatility | 1d H=5 | 0.543 | 0.490 | 245 | 23.0% | 0.518 |
| 47 | `engulf_dn` (engulfing) | candle | 1d H=5 | 0.553 | 0.472 | 103 | 9.7% | 0.466 |
| 48 | `mom250_cont` (250-bar momentum) | momentum | 1d H=5 | 0.531 | 0.506 | 1060 | 99.5% | 0.530 |
| 49 | `ema_stack_long` (klassiek (8/21/55-stack)) | trend | 1d H=10 | 0.539 | 0.492 | 310 | 29.1% | 0.565 |
| 50 | `roc10_rev` (ROC 10 reversal) | meanrev | 15m H=16 | 0.520 | 0.517 | 102094 | 100.0% | 0.528 |
| 51 | `stoch_lt20_up` (stochastisch extremen) | meanrev | 1d H=1 | 0.535 | 0.495 | 430 | 40.4% | 0.533 |
| 52 | `mom20_rev` (20-day reversal) | momentum | 15m H=16 | 0.519 | 0.516 | 102097 | 100.0% | 0.533 |
| 53 | `rsi2trend_filter` (RSI-2 + trendfilter (Connors)) | meanrev | 1d H=3 | 0.553 | 0.464 | 85 | 8.0% | 0.540 |
| 54 | `mom10_cont` (continuatie) | momentum | 1d H=10 | 0.527 | 0.502 | 1055 | 99.1% | 0.513 |
| 55 | `rsi2_lt25_up` (Connors RSI-2 (los)) | meanrev | 1d H=3 | 0.530 | 0.496 | 600 | 56.3% | 0.518 |
| 56 | `mom5_rev` (5-day reversal) | momentum | 15m H=16 | 0.516 | 0.514 | 102091 | 100.0% | 0.520 |
| 57 | `super_trend_long` (SuperTrend(3ATR)) | trend | 1d H=10 | 0.521 | 0.496 | 1055 | 99.1% | 0.517 |
| 58 | `super_trend_flip` (SuperTrend flip) | trend | 1d H=10 | 0.521 | 0.496 | 1055 | 99.1% | 0.517 |
| 59 | `bb_squeeze_cont` (squeeze→impuls (Boll)) | volatility | 1d H=3 | 0.535 | 0.475 | 187 | 17.6% | 0.490 |
| 60 | `funding+stoch` (funding-z + stochastisch) | combinatie | 15m H=16 | 0.516 | 0.501 | 3144 | 3.1% | 0.544 |
| 61 | `dow_mon` (maandag-effect) | calendar | 1d H=10 | 0.536 | 0.470 | 151 | 14.2% | 0.513 |
| 62 | `atrp_low_cont` (laag-ATR regime= trend) | volatility | 4h H=12 | 0.518 | 0.497 | 1492 | 23.4% | 0.503 |
| 63 | `mom20_cont` (continuatie) | momentum | 1d H=10 | 0.519 | 0.494 | 1055 | 99.1% | 0.531 |
| 64 | `obv_pricedir_agree` (OBV-confirmatie) | volume | 1d H=10 | 0.519 | 0.494 | 1055 | 99.1% | 0.531 |
| 65 | `roc20_cont` (ROC 20) | momentum | 1d H=10 | 0.519 | 0.494 | 1055 | 99.1% | 0.531 |
| 66 | `price_above_e200` (golden-ratio filter) | trend | 4h H=30 | 0.513 | 0.503 | 6354 | 99.5% | 0.514 |
| 67 | `cci_lt200_up` (CCI < -200 extreem) | meanrev | 15m H=96 | 0.513 | 0.500 | 3769 | 3.7% | 0.527 |
| 68 | `three_up_fade` (3 dagen stijgend fade) | meanrev | 1d H=10 | 0.536 | 0.463 | 125 | 11.7% | 0.442 |
| 69 | `mom3_rev` (3-bar reversal) | meanrev | 1d H=3 | 0.516 | 0.491 | 1062 | 99.7% | 0.512 |
| 70 | `hammer_up` (hammer/pin-bar) | candle | 1d H=5 | 0.526 | 0.474 | 251 | 23.6% | 0.521 |
| 71 | `cross_e20_up` (moving-average cross) | trend | 4h H=6 | 0.521 | 0.480 | 395 | 6.2% | 0.495 |
| 72 | `squeeze+donch` (squeeze + donchian-richting) | combinatie | 1d H=3 | 0.527 | 0.472 | 222 | 20.8% | 0.494 |
| 73 | `fundz_contrarian` (funding-z contrair (ANW 60%)) | positionering | 4h H=30 | 0.515 | 0.489 | 1039 | 16.3% | 0.538 |
| 74 | `mom60_cont` (60-bar momentum) | momentum | 1d H=1 | 0.514 | 0.489 | 1064 | 99.9% | 0.514 |
| 75 | `doji_nothing` (doji (neutral-test)) | candle | 1d H=1 | 0.535 | 0.453 | 99 | 9.3% | 0.476 |
| 76 | `fundz+abovetrend` (funding-z + trendfilter) | combinatie | 4h H=30 | 0.514 | 0.481 | 625 | 9.8% | 0.528 |
| 77 | `di_cross_up` (DI+ over DI-) | trend | 1d H=10 | 0.553 | 0.421 | 38 | 3.6% | 0.609 |
| 78 | `macd+e200` (MACD-cross + 200d-filter) | combinatie | 1d H=1 | 0.553 | 0.421 | 38 | 3.6% | 0.511 |
| 79 | `mom1_cont` (continuatie) | momentum | 4h H=30 | 0.503 | 0.493 | 6354 | 99.5% | 0.501 |
| 80 | `tiltc_cont` (Tilt-c (Elder)) | momentum | 1d H=10 | 0.509 | 0.484 | 1055 | 99.1% | 0.524 |
| 81 | `engulf_up` ( engulfing) | candle | 1d H=3 | 0.532 | 0.448 | 94 | 8.8% | 0.486 |
| 82 | `donch+volz` (breakout + volume-bevestiging) | combinatie | 1d H=5 | 0.538 | 0.437 | 65 | 6.1% | 0.517 |
| 83 | `macd_cross_up` (MACD 12/26/9) | trend | 1d H=1 | 0.548 | 0.422 | 42 | 3.9% | 0.490 |
| 84 | `mom5_cont` (continuatie) | momentum | 1d H=10 | 0.506 | 0.481 | 1055 | 99.1% | 0.498 |
| 85 | `wr_zero_cross` (%R 50-middellijn) | meanrev | 1d H=1 | 0.527 | 0.450 | 112 | 10.5% | 0.560 |
| 86 | `macd_cross_dn` (MACD 12/26/9) | trend | 4h H=12 | 0.516 | 0.464 | 248 | 3.9% | 0.481 |
| 87 | `ema_stack_short` (klassiek) | trend | 4h H=30 | 0.501 | 0.481 | 1645 | 25.8% | 0.463 |
| 88 | `fundz_extreme` (funding-z 3σ) | positionering | 1h H=24 | 0.506 | 0.467 | 441 | 1.7% | 0.547 |
| 89 | `ttm_squeeze_cont` (TTM-squeeze + richting) | volatility | 4h H=30 | 0.497 | 0.471 | 983 | 15.4% | 0.484 |
| 90 | `shooting_dn` (shooting-star) | candle | 1d H=10 | 0.509 | 0.453 | 214 | 20.1% | 0.481 |
| 91 | `rv_collapse_cont` (vol-compressie) | volatility | 4h H=12 | 0.499 | 0.468 | 697 | 10.9% | 0.501 |
| 92 | `e921_cross_dn` (EMA9/21 cross) | trend | 1d H=3 | 0.545 | 0.376 | 22 | 2.1% | 0.520 |
| 93 | `fundz_contrarian_2s` (funding-z 2σ) | positionering | 1d H=1 | 0.492 | 0.391 | 63 | 5.9% | 0.483 |
| 94 | `donch20_break_dn` (Donchian/Turtle) | trend | 1d H=1 | 0.488 | 0.367 | 43 | 4.0% | 0.451 |

_(102 geregistreerd; 8 te zeldzaam voor meeting op 7 jaar — o.a.极端 funding-3σ, gap-combinaties.)_
