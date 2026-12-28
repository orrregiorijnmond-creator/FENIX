# DRAAD.md — B·ORCA draad-bewaring (levend document)
_Bijgewerkt: 2026-12-24 · Actualisatie-plicht: assistant, bij ELKE batch-slag/deploy/besluit — geen uitzonderingen._
**Doel:** één pagina = de actuele draad. Nieuwe chat of versmolten context → draai `python 47CWouz\lees_draad.py` (of lees dit bestand). Nooit de draad uit het hoofd redeneren.

## Missie
Directionele accuratie per TF (1d/4h/1h/15m, long+short), bias-vrij: PIT, purged splits, OOS laatste 30%, BH-FDR q=0,10.
**Poort per batch:** ≥ +1,5pp op ≥1 TF t.o.v. de bevroren nullijn ÓF ≥1 promotion-rijpe cel (lo>0,50 · n≥30 · 25/26-stabiel), geen regressie op andere TF's. Anders: eerlijk negatief rapport + les.

## Bevroren nullijn (2026-12-21 · enige comparator)
- Ensemble H5 **54,1%** · H10 **56,4%** (OOS vanaf 2024-10-13) — `nulmeting_harness.py` + `production_baseline.json`.
- Data bevroren: `SFtRHL4\acc_research\{1d,4h,1h,15m}_full.csv` + `funding_full.csv`.
- Bewezen defect (oud B1): obv_divergence 41% + e200_retest 42% ingestort maar wegen nog op verouderde hist.

## Actieve serie: F1–F10 (optie 2, beslist 2026-12-22) — batch-leger
| F | Inhoud | oud-B | oud-ACC | TF | Status | Meting t.o.v. nullijn |
|---|---|---|---|---|---|---|
| F1 | Nullijn-verificatie + dode kaarten eruit + train-split-herkalibratie + snapshot | B1 | ACC1 (herdoen) | 1d+4h | **DONE 22-12** | eerlijk negatief t.o.v. poort: harness identiek gereproduceerd; basis-replica exact 0,541/0,564; dode-kaarten-uit +0,4/+0,5pp (ruis); rekalibratie leaving 2/8 kaarten, geen winst → F1_rekalibratie_results.json |
| F2 | Per-TF indicator-pools + cel-dekking/coverage uitbreiden (leading=trigger · lagging=filter · regime=gating) | B2 | ACC2 | alle 4 | **DONE 22-12** | POORT GEHAAL: promotion-rijpe cellen 1h (meanrev_S 0,548 n=4435 lo=0,536) + 15m (meanrev_S 0,530 n=16749 lo=0,524), beide 25/26-stabiel; 1d gated H5 0,594 vs nullijn 0,541 maar vs eigen ongeate +1,8pp = ruis; 4h eerlijk negatief (F3-materiaal); inzicht: intraday-edge in lage-vol-half, daily in hoge-vol-half → F2_pool_results.json |
| F3 | Regime-shift: regime-voorwaardelijke gewichten (HMM4 × vol-kwartiel, purged CV) ⭐ | B3 | ACC3 | alle 4 | **DONE 22-12** | POORT GEHAAL via 11 promo-rijpe cellen (1h×5, 15m×5, 1d×1); purged-CV intraday stabiel (15m median 0,528 min 0,510 · 1h 0,534 min 0,506); 1d/4h ensemble eerlijk negatief, 4h blijft zonder edge → F4/F5/F6; les: regime-gewichten wonnen niet van globaal op ensemble-niveau, wel op individuele kaarten; `f3_regime.py` → F3_regime_results.json + shadow_ledger.json (15 cellen) |
| F4 | Daily-context filter intraday | B4 | ACC4 | 1h/15m | **DONE 22-12** | uitgevoerd; kaarten+cellen in shadow_ledger; F10-n_eff-oordeel = monitor, geen promo-cel |
| F5 | Order-flow-laag (taker-imbalance/CVD) | B5 | ACC5 | 1h/15m/4h | **DONE 22-12** | nominaal OOS 0,51–0,52; n_eff-correctie (conc tot 78×) → monitor; eerlijk negatief |
| F6 | Funding-dynamiek | B6 | ACC6 | 1d/4h | **DONE 22-12** | 4h z30_hi OOS 0,589 (n=163) maar n_eff=29 → monitor; eerlijk negatief na correctie |
| F7 | **Afwegingkader:** stacking per TF (log-odds+Brier) | B7 | ACC7 | alle 4 | **KADER DONE 22-12** | logistisch P(up)+Brier per TF gedraaid (F7_results); cells door F10 n_eff-getoetst; online weging-leren = uitbreiding |
| F8 | Event-laag + bron-uitbreiding | B8+D1–3 | ACC8 | alle 4 | **DEELS DONE** | F&G-condities geëvalueerd op 4h-cellen; DVOL-bewust → 2 EXCL; D2-COT open; deribit_daily.py ontbreekt op disk |
| F9 | **Fluisterlaag-koppeling** | nieuw | — | backend/UI | **DONE 22-12 (v0.107)** | SHADOW-scorebord 39 cellen live; zinnen-laag (fluister-feed-koppeling per signaal) = uitbreiding |
| F10 | Live kalibratielus + n_eff/TB + integratie | B9+B10 | ACC9+10 | alle 4 | **KERN DONE 23-12 (v0.108)** | TB 24/39 · n_eff-kill-switch (21/10/6/2) live in paneel · settle-log draait ( eerste venster op nieuwe bars) · 44×4h-shadow bewaakt via qa_nightly |

## Serie-geschiedenis (waarom de verwarring — mapping-tabel is de eenige waarheid)
`B1–B10` (BATCHES_10.md v2, pool- & regime-gedreven, 22-12) → `FB1–FB10` (FENIX eerste versie, +D-track) → `ACC1–ACC10` (Xi3.4-integratie) → **`F1–F10`** (Xi3.5, actueel, deze tabel). Oude namen alleen hierin als "oud-" kolom; communicatie en code gebruiken uitsluitend F-nummers.

## Open user-besluiten (spiegel FENIX §9)
- Shadow-promotie 44×4h-kampioenen: pas na 2 weken shadow-data (F10).
- Coinglass ($29/m liquidaties): nee/uitgesteld; herzien als F8 het echt vraagt.

## Laatste deploy
v0.137 / Xi3.137 (live, geverifieerd 2026-12-27) · gebouwd-wachtend: v0.137 / Xi3.137 — C-S4 sim-trade scoring live: px0/pc/pnl per arc, sim{ n,wins,loss,scratch,avg,tot } in /api/arcs + brain-snapshot; UI: paneel sim-rij, claim entry->sluit-badges, chip E%%, VRAAG sim-regel, eerlijke footer.
Daaronder: v0.108 / Xi3.10 (23-12: F10-kalibratie + paneel v2 + OG-meta) (qa_nightly GREEN 2026-12-22 04:30 UTC-schema). Canonical: https://icy-queen-a1d7.borca.workers.dev/ — NOOIT een version-URL bookmarken.

## Belangrijkste paden
- FENIX: `SFtRHL4\FENIX_XI3.md` · State: `SFtRHL4\MASTER_STATE.md` · QA-vindingen: `47CWouz\_qa_findings.md` (+ SFtRHL4-kopie)
- Meten: `47CWouz\nulmeting_harness.py` · `production_baseline.py/json` · Data: `SFtRHL4\acc_research\`
- Draad: dit bestand + `47CWouz\lees_draad.py` (+ `PROMPTS_LOG.md` na `--log`)
- Transcript (volledig): `C:\Users\tayla\.unsloth\studio\sandbox\__LOCALID_AG7Yetn\transcript-__LOCALID_AG7Yetn.md`
- Deploy: ALLEEN via `47CWouz\_deploy.py` (md5-roundtrip + auto-rollback)

## Volgende actie
**Wachtrij (23-12, DNS down):** (1) dns_watcher deployt bij DNS-herstel de nieuwste worker op disk = **v0.112** (dynamisch target; watcher herstarten als die vóór de bump draaide) → g3_backfill → geheugen_sync; (2) **1d-special research** op bevroren CSV's (week-features/langere horizons) of formeel negatief afsluiten; (3) **F10-rest shadow_score.py** (retro-verificatie shadow-ledger + n_eff/autocorrelatie-annotatie) vóór het promotie-besluit over de 44×4h-kampioenen na 2 weken shadow; (4) afgesloten in batch 5 (24-12): golden-formules-ensemble (#10) + tcvd20-confidence-filter (#12) formeel NEGATIEF (b23_batch5.py: OOS-inval resp. te dun; champion op alle TFs gehouden); Coinglass nee/uitgesteld. (5) afgesloten in batch 6 (24-12, b24_batch6.py): cross-TF regime-gating + regime-conditional GBM2 promotionaal NEGATIEF (geen +1pp boven champion op een TF; champion houdt alle 4), MAAR rgmc16@H48 15m = champion-niveau met 4x n (OOS 64,2% n=1406 lo .620, OOS>train) -> MONITOR-cel SLAAGB6_15m_rgmc16_H48, cells.json 50->51, v0.115 live (QA-GATE PASS). (6) afgesloten in batch 7 (24-12, b25_batch7.py): 1d-specialisatie (extended horizons) + XTF-proba-meta-stack promotioneel NEGATIEF (geen +1pp; champion houdt alle 4 TFs), MAAR er45L_x20@H30 1d (OOS 70,5% n=88 lo .619 — eerste 1d-cel met n>80, +5,2pp hogere lo dan champion) + xtfm30@H60 4h (66,1% n=186 lo .602, 2,4× champion-n) → 2 MONITOR-cellen, cells.json 51→53, v0.116 live (QA-GATE PASS + visueel 53 rijen/0 pageerrors). Poort 4/4 PASS. Historie: F1–F10 + G1–G5 + batches 1-8 allen DONE; de oude "volgende actie F2"-regel was verouderd (F2 done 22-12) — vervangen door deze wachtrij.

**Batch 8 (24-12, autonoom) — DONE:** (A) within-TF stacking: geen van de 16 stm-kandidaten (4 TF's × meta-GBM's op champion-OOF-probs) won de train-only selectie op een TF → CHAMP_HOUDT 15m/1h/4h; (B) 1d funding-confluence (|fz|≥1 × ER-band): alle 4 masks gedropt door de rev3-stabiliteitspoort (data-sparse: ≤28 train-events vs MIN_N=120) → onhaalbaar onder de bevroren gates. Enige winst: 1d er60_long@H30 (champion-mask op extended horizon): train 80,5% n=123 q=0 → OOS 85% n=20 lo .678 (+10pp) → PROMOTIE, ledger-cel #54, v0.118 live (QA-GATE PASS, visueel 54 rijen, stamp CLEAN). Poort 4/4 PASS. Orchesteregel (les batch 7+8): cells.json wijzigt → ALTijd build_views.py (--check) vóór build.py --ver (FLW_FEED-drift); EN var SH-blob in src/ui/index.html bijwerken + telling uit cellen herleiden.

**Batch B-S1/S2/S4 (26-12) — DONE:** fluisterlaag-diversiteit: front-feiten → worker-prompt (FRONT-feiten + filler-vangnet), feiten-quota met vermoeidheid (QA ving ontbrekende schrijf-kant: RSI 6/9→≤5/9), 7 nieuwe feitenfamilies + S2B-verbandenband + GJIJ jij-bank, worker arc/cone/facts-slices vergroot. v0.127 LIVE (QA-GATE PASS, _qa_v0127_visual LOCAL+LIVE, stamp CLEAN). Eerste deploy: vals-rollback op /health-cache-lag → re-deploy na 90s settle. Open polish: chip-ruimte om slots + echo-hoofdletter. Batch B rest: cyclustimer + VERVERS-knop + bron-markers + modelkeuze.

**Volgende (batch 9, indien go):** F10-settlement-watch op de 54 shadow-cellen (2wk); nieuw informatiedomein alleen (options/derivatives-data of 5m) — geen nieuwe combinaties van dezelfde feature-set (batches 5-8: 4× promotioneel-negatief op 15m/1h/4h; champions resistent).

**Geheugen (22-12):** `47CWouz\geheugen_sync.py` = off-machine backup van 11 state-dragers naar FENIX-repo (draaien na elke batch; alleen gewijzigde bestanden). Context-venster blijft Studio-instelling: 32768 → veilig 131072 (RAM-vrijheid checken vóór verhoging: llama-server ~17,5GB, ~7GB vrij).


## G-matrix · batch G1 (23-12-2026 · autonoom, tools weer werkend in Studio-chat)
**Wat gemeten:** divergentie-engine G1: 7 indicators (MACD/hist/RSI/Stoch/OBV/CMF/CVD-proxy) × 4 signaaltypes (reg_bull/bear, hid_bull/bear) × 3 vol-gates × H-per-TF = 588+ cellen over 15m/1h/4h/1d, pure OHLCV. Poort: Wilson-lo>0,50 · n≥30 · 25/26-stabiel · BH-FDR q=0,10 · NW-t · lookahead (1-bar lag Δ>-2pp).
**Uitslag:** 588 cellen → 114 BH → 96 promo-rijp → **63 geverifieerd na lookahead** (15m:43 · 1h:14 · 4h:6 · 1d:0). Pre-criteria 'GESLAAGD (≥3 over ≥2 TF)' ruimschoots gehaald.
**Sterkst (lo OOS):** 4h H30 RSI hid_bull highvol 78,4% (lag 84,3%, n=51, lo 0,677) · 4h H30 CMF reg_bull highvol 79,1% (n=43, lo 0,673) · 4h H30 hist hid_bull highvol 71,3% (n=115, lo 0,639) · 15m H16 hist reg_bull highvol 59,4% (n=421) · 15m cvd reg_bull 57,8% (n=982).
**Les 1:** 33/96 vielen af op lookahead — signal-acc was deels executiesnelheid; poort werpt uit, ensemble-baseline blijft H5 54,1%/H10 56,4% maar top-survivors individueel 57–79%.
**Les 2:** 1d-leverde 0 promo-rijpe cellen (3 BH) — divergentiefamilie is een intraday/swing-fenomeen, niet daily.
**Les 3:** smoke-test ving een eigen test-data-bug (OBV = price-sign, geen mfm) vóór de echte run — workflow-regel 3 werpt zijn salaris.
**Volgende:** G2 positionering-merge (taker/dvol/fng op 4h-survivors) · deduplicatie/correlatie-clustering van de 63 (macd/hist/stoch/rsi overlappen) · shadow-ledger alleen op user-go.
**Bestanden:** 47CWouz\{g1_divergence.py, G1_results.json, G1_candidates.json, G1_candidates_verified.json, G1_SUMMARY_2026-12-23.md} · SFtRHL4\GMATRIX_WORKFLOW.md.
