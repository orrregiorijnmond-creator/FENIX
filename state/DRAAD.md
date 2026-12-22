# DRAAD.md — B·ORCA draad-bewaring (levend document)
_Bijgewerkt: 2026-12-22 · Actualisatie-plicht: assistant, bij ELKE batch-slag/deploy/besluit — geen uitzonderingen._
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
| F1 | Nullijn-verificatie + dode kaarten eruit + train-split-herkalibratie + snapshot | B1 | ACC1 (herdoen) | 1d+4h | **LÖPT** | — |
| F2 | Per-TF indicator-pools + cel-dekking/coverage uitbreiden (leading=trigger · lagging=filter · regime=gating) | B2 | ACC2 | alle 4 | open | — |
| F3 | Regime-shift: regime-voorwaardelijke gewichten (HMM4 × vol-kwartiel, purged CV) ⭐ | B3 | ACC3 | alle 4 | open | — |
| F4 | Daily-context filter voor intraday (EMA200+HMM4+vol) | B4 | ACC4 | 1h/15m | open | — |
| F5 | Order-flow-laag: taker-imbalance + CVD-divergentie + tcvd20-confidence-filter | B5 | ACC5 | 1h/15m/4h | open | — |
| F6 | Funding-dynamiek: momentum + event-triggers (naast z-score-contrarian) | B6 | ACC6 | 1d/4h | open | — |
| F7 | **Afwegingkader:** gekaleibreerd stacking per TF (log-odds + Brier i.p.v. stemming) + online weging-leren | B7 | ACC7 | alle 4 | open | — |
| F8 | Event-laag + bron-uitbreiding: DVOL/gamma (D1) + COT (D2) + F&G (D3) + liquidatie-proxy + short/long-clusters + golden-formules | B8+D1–3 | ACC8 | alle 4 | D1 gestart | — |
| F9 | **Fluisterlaag-koppeling:** indicatoren uit de grafiek → fluisterzinnen; hitrate+n per signaal vervlochten; red-team op claims | nieuw | — | backend/UI | open | — |
| F10 | Live kalibratielus + n_eff/triple-barrier + shadow 44×4h + eind-integratie F1–F9 | B9+B10 | ACC9+10 | alle 4 | open | — |

## Serie-geschiedenis (waarom de verwarring — mapping-tabel is de eenige waarheid)
`B1–B10` (BATCHES_10.md v2, pool- & regime-gedreven, 22-12) → `FB1–FB10` (FENIX eerste versie, +D-track) → `ACC1–ACC10` (Xi3.4-integratie) → **`F1–F10`** (Xi3.5, actueel, deze tabel). Oude namen alleen hierin als "oud-" kolom; communicatie en code gebruiken uitsluitend F-nummers.

## Open user-besluiten (spiegel FENIX §9)
- Shadow-promotie 44×4h-kampioenen: pas na 2 weken shadow-data (F10).
- Coinglass ($29/m liquidaties): nee/uitgesteld; herzien als F8 het echt vraagt.

## Laatste deploy
v0.106 / Xi3.3 (qa_nightly GREEN 2026-12-22 04:30 UTC-schema). Canonical: https://icy-queen-a1d7.borca.workers.dev/ — NOOIT een version-URL bookmarken.

## Belangrijkste paden
- FENIX: `SFtRHL4\FENIX_XI3.md` · State: `SFtRHL4\MASTER_STATE.md` · QA-vindingen: `47CWouz\_qa_findings.md` (+ SFtRHL4-kopie)
- Meten: `47CWouz\nulmeting_harness.py` · `production_baseline.py/json` · Data: `SFtRHL4\acc_research\`
- Draad: dit bestand + `47CWouz\lees_draad.py` (+ `PROMPTS_LOG.md` na `--log`)
- Transcript (volledig): `C:\Users\tayla\.unsloth\studio\sandbox\__LOCALID_AG7Yetn\transcript-__LOCALID_AG7Yetn.md`
- Deploy: ALLEEN via `47CWouz\_deploy.py` (md5-roundtrip + auto-rollback)

## Volgende actie
**F1:** (1) harness herhalen → nullijn-reproduceerbaarheid verifiëren; (2) dode kaarten (obv_divergence, e200_retest) uit ensemble + gewichten herkalibreren op train-split (val uit bij train-lo<0,50/n<30); (3) OOS-delta meten t.o.v. H10 56,4%; (4) resultaat in deze leger + FENIX §8. Eerlijke voorverwachting uit eerdere B1-poging: rekalibratie alleen ≈ +0,2pp (binnen ruis) — de winst zit in de kaart-set (F2/F3/F5); F1 levert dan een schone, geverifieerde basis + eventueel promotion-rijpe cel.
