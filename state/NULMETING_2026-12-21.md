# NULMETING B·ORCA · 2026-12-21 · bevroren protocol

**Doel:** ijkpunt vastleggen vóór elke Improve-stap. Elke "na"-meting draait
`47CWouz\nulmeting_harness.py` op DEZELFDE bevroren data → delta is meetbaar.

## Protocol (bevroren)
- Data: `acc_research/{1d,4h,1h,15m}_full.csv` + `funding_full.csv` — Binance futures BTCUSDT,
  2019-09-08 → 2026-12-20 (1d: 2661 · 4h: 15958 · 1h: 63829 · 15m: 255311 bars).
- OOS-split: laatste 30% (bevroren per TF, zie `oos_from` in nulmeting_results.json).
- Batterij: 8 symbolen (always_long, mom20, rsi2_trend, pullback, fundz, donchian, bb_rev, + horizons).
- Meting: directionele accuracy (teken van forward-return na H bars) + Wilson-lo (90%).
- Promotie-criterium: Wilson-lo > 0,50 AND n ≥ 30 AND 25/26-recent stabiel AND geen selectie-bias
  (FDR-correctie bij families).

## Baseline-resultaten (OOS = laatste 30%, tenzij "all")
| TF | beste cel | prec | n | lo | opmerking |
|---|---|---|---|---|---|
| 1d | rsi2_trend H3 | **0.771** | 35 | 0.638 | klein n; pullback H10 0.654 (n=107, lo 0.576) sterker bewezen |
| 1d | mom20 H10 | 0.532 | 789 | 0.503 | baseline-momentum, dik |
| 4h | fundz H30 | 0.533 | 1664 | 0.513 | funding-contrarian, dik maar dunne edge |
| 4h | pullback H30 | 0.703 | 91 | 0.620 | uit battery2 — diep-pullbackfamilie |
| 1h | bb_rev H6 | 0.541 | 242 | 0.488 | LO ONDER 0.50 → niet promotion-rijp |
| 15m | rsi2_trend H16 | 0.536 | 2891 | 0.520 | enige 15m-cel met lo>0.50 |

**Promotion-klaar (all-split, lo>0.50, n≥30):** 1d: 7 · 4h: 13 · 1h: 8 · 15m: 16 cellen —
maar van die 15m/1h-cellen maioria lo 0.50–0.52 = ruis-nabij.

## Eerlijke conclusie (de kern)
1. **1d/4h hebben een reële maar dunne edge** (pullback-familie 65–70%, funding 53%).
2. **1h/15m zijn met deze feature-set munt-ripple** (beste lo 0.49–0.52). Er is GEEN
   intraday-edge aangetoond — en het production-ensemble is dag-gebaseerd, dus zijn
   15m/1h-"accuratie" is structureel niet-gedefinieerd. Dit is het grootste gat.
3. **Sample-grootte is de vijand:** de sterke cellen (pullback 1d, rsi2_trend 1d H3) hebben
   n=35–107. Eén regime-verschuiving validates ze niet.

## Zelf-prompt (onderzoeksbrief, ≥1000 tekens)
"Je bent senior quant engineer + autonome research-agent voor B·ORCA. MISSIE: directionele
accuratie op 15m/1h/4h/1d (long+short) verhogen op een bias-vrije, reproduceerbare,
toekomstbestendige manier. Protocol:
1. EERST BEWIJS, DAM OPINIE — lees MASTER_STATE, ROADMAP, dit rapport, COMBO_RAPPORT,
   ACCURACY_65PCT vóórdat je werkt; verifieer in code/data, verzin niets.
2. BEVROREN DATA — alleen acc_research/*_full.csv + nulmeting_harness.py; OOS-split
   (laatste 30%) en purged CV zijn vast; geen cel mag geëvalueerd worden op selectie-data.
3. MULTIPLE-TESTING — elke kandidaten-familie krijgt BH-FDR (q=0.10) of Deflated Sharpe;
   een survivor zonder correctie is een hypothese, geen resultaat; rapporteer n, lo, 25/26.
4. REGIME-CONDITIONEEL — nooit globale acc zonder HMM4×vol-kwartiel-breekdown; promoteer
   alleen cellen met lo>0.50 + n≥30 + recente stabiliteit.
5. KALIBRATIE VOOR LABELS — overlevende signalen krijgen P(op) via logistisch op purged CV,
   geen STRONG/LONG-label; houd Brier + live acc per kaart in een ledger; UI toont eerlijke
   degradatie.
6. TF-EERLIJKHEID — een dagsignaal is nooit 15m-accuratie; intraday-claims vragen
   intraday-data + intraday-evaluatie; het dag-gebaseerde production-ensemble heeft geen
   gedefinieerde 15m/1h-acc — zeg dat expliciet.
7. GEEN INDICATOR-MIJNEN ZONDER HYPOTHESE — nieuwe families uit hypothese (microstructuur,
   order-flow, funding-dynamiek, vol-struktur), niet uit grid-search over 53 permutaties.
8. KILL-SWITCH + VERSIONERING — promotie loopt: harness baseline (voor) → wijziging →
   dezelfde harness (na) → delta met CI; geen promotie zonder meetbare delta op bevroren OOS.
9. COMPUTE-PLAATSING — zwaar rekwerk (GBM, combo-mining, kalibratie) alleen batch via
   GHA→KV/R2; CF-worker is stateless read-edge; nooit ML/D1-scans op het hot path.
10. RESULTAATFORMAT — elke ronde eindigt met: wat gemeten (cijfers), wat changed (delta vs
    baseline), wat het oplevert (productwaarde), wat beter kan (eerlijke gaten). Geen
    meezingers, geen ongeverifyde claims."

## De beste 3 opties (gerangschord, zie chat voor toelichting)
1. **Gekaleibreerd regime-conditioneel ensemble** (acc-lect priorities #1): vervang stemming
   (|acc−0.5|·√n, drempels 6/2.5) door log-odds-gewichten + regime-voorwaardelijke fitting +
   P(op)-output i.p.v. labels. GBM eindelijk in de redening. Levering: eerlijke kansen + Brier.
2. **Intraday-data + evaluatielaag** (structurele voorwaarde): 1h/4h/15m-features in store
   (R2-parquet batch of D1 paid $5/mnd), harness uitbreiden met intraday-cellen, alleen dan is
   15m/1h-accuratie gedefinieerd. Nu: munt-ripple → er is intraday-alpha te winnen.
3. **Live kalibratielus + model-registry** (toekomstbestendig): verdict→uitkomst-ledger,
   weeklijkse live Brier/acc per kaart, automatische degradeer-modus, versies + kill-switch.
   Maakt het systeem zelf-wetend over verval (2026 tcvd20 0.418 is nu onzichtbaar).
