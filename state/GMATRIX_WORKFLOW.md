# B·ORCA — GMATRIX WORKFLOW (G0–G6) · goedgekeurd door user 23-12-2026
> Doel: 10x grotere kandidaat-matrix (~150-200 cellen) via backend-only. UI/grafiek = ALLERLEEDTS (G5-ui + laatst).
> Bron van waarheid blijft MASTER_STATE.md; deze file = werkplan + poortregels.

## Spelregels (gelden voor elke G-batch)
1. BEWIJS VOOR OPINIE: candidate alleen met hypothese (familie+regime+TF). Dode families niet her-mijnen
   (breakout-only intraday, pure momentum intraday, kalender, candles-alleen, MR-extremen-1d, supertrend, GMM4, BOCPD-1u).
2. BEVROREN DATA: acc_research/{1d,4h,1h,15m}_full.csv; OOS = laatste 30% (oos_from 2024-10-13).
3. TEST NA ELKE BUILD: smoke-test (synthetische inputs, bekende uitkomst) vóór de volle run; run-fouten = 0 tolerance.
4. POORT: Wilson-lo>0,50 · n>=30 · 25/26-stabiel · BH-FDR q=0,10 per (TF,H)-familie · n_eff/NW-rapportage ·
   lookahead-check (1-bar vertraging, delta > -2pp).
5. NULLIJN: ensemble H5 54,1% / H10 56,4%. Elke batch rapporteert delta; live-ensemble blijft ongewijzigd (shadow-only).
6. GEEN PROMOTIE zonder expliciete user-go; promo-rijpe survivors -> G1_candidates.json -> (na go) shadow_ledger.
7. RAPPORTFORMAT: wat gemeten · wat changed · wat levert het op · logisch vervolg · verhouding t.o.v. project · wat kan beter.
   DRAAD.md + FENIX_XI3.md §8 + MASTER_STATE §3 updaten.
8. UI-VRIJE ZONE: tot G5-ui geen worker/UI-deploys.

## Batches
- G0 workflow+planning+memory — DONE 23-12.
- G1 DIVERENTIE-ENGINE: MACD/RSSI/Stoch/OBV/CMF/CVD-proxy divergenties (regular+hidden) x vol-kwartiel-gates
  x H(15m:16, 1h:6/24, 4h:12/30, 1d:5/10). Script: 47CWouz\g1_divergence.py.
- G2 POSITIONERING-MERGE: taker/dvol/fng/deribit-daily in de pools; 4h/1d bevestigingsrun op bewezen candidates.
- G3 ECHTE FLOW: aggTrades-CVD-backfill (GHA->R2) + OI-historie verlengen -> echte CVD/OI-divergentie-cellen.
- G4 1D-WEKELIJKSE-POOL: week-features (MINE10 had 0 kampioenen op 1d).
- G5 EVALUATIELAAG + UI-VOORBEREIDING (intraday-harness; daarna pas UI, aparte batch met qa_sim1.py).
- G6 META-LABELING: LightGBM op G1-G4-survivors, batch-only.

## Pre-gedoteerde success-criteria G1 (vastgelegd VÓÓR de meting)
- GESLAAGD: >=3 promo-rijpe cellen over >=2 TF's.  DEELS: 1-2 -> shadow-candidates.  NEGATIEF: 0 -> eerlijk rapport + les.


## G2-uitslag (23-12-2026)
63 cellen → 14 clusters (15m:6, 1h:3, 4h:5), alle 14 promo-rijp. 42 gate-survivors op taker/dvol/fng/funding-z. Les: 4h RSI+MACD-hist hidden-bull waren 1 edge (cluster k=2). Volgende: G3 = deribit/CVD-backfill + walk-forward op de 14 clusters.

## G4/G5-uitslag (23-12-2026)
- G4 walk-forward op 14 clusters: 8 STANDHOUDT, 6 MORSTIG (regime-instabiliteit; zie G4_SUMMARY_2026-12-23.md).
- G5 kosten-na-executie op 10 cellen: 1/10 winnaar na kosten — 15m reg_bear k16 + taker_lo (netto +22,0 bps taker, acc 75,0% n=168, breakeven 55,7%, stress +16,0). Ongegate clusters (acc 52-55%) netto -2,3 tot -19,8 bps → richting-signaal, geen business.
- Shadow-promotie uitgevoerd: shadow_ledger.json = 45 cellen (backup shadow_ledger_backup_20261223_pre_g4.json). Candidaat MON_G4_15m_takerLO; 2 weken live-settlement, kill-switch live-acc<0,45 bij n≥30.
- G3: script klaar (g3_backfill.py, smoke OK). Data-stand: funding_full GEEN interne gaps (alleen tail), dvol_daily 2.100 dagen (DVOL-gate-as leeft), Deribit-optiehistorie niet publiek beschikbaar (gedocumenteerd beperking).
- Les: promoteelbaarheid toetsen op NETTO-na-kosten, niet op ruwe acc. v0.110-UI (45 cellen) gebouwd; deploy+G3+sync in DNS-wachtrij.
