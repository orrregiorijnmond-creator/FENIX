# FENIX Xi3 — LEVEND DOCUMENT & WORKFLOW · B·ORCA
> **Nieuwe chat? Lees dit EERSTE, dan MASTER_STATE.md, dan ROADMAP.**
> Dit document is levend: elke afgeronde batch, deploy of build-aanpassing wordt hier bijgewerkt (§8 changelog).
> Laatste update: 2026-12-26 · cyclus: **FENIX Xi3** · live: **FENIX XI3 · v0.128** (Xi3.128) · gebouwd: **v0.128** (Xi3.128) — QA-GATE PASS (120 ankers, 0 pageerrors, indicatoren 35/35) · F1+F2 live geverifieerd · lint-caps + tien-daagse-cijfer front-fix. Stampt: stamp_version.py --sync-docs; live-truth: MASTER_STATE §2 via qa_state.py --sync.

---

## §0 · Waarom FENIX + naamgevingsregels
- **FENIX** = de naam per cyclus na elke schone doorstart: oude state opgeruimd, nieuwe cyclus start.
  - **Xi1** = v0.98/v0.99-deploys (regime-stack + P0-opruiming + qa_state-sync)
  - **Xi2** = v0.100→v0.104 (D1-quota-resilience, NO_RB-lus-bewaking, wrangler-timeout)
  - **Xi3** = deze cyclus: schone doorstart 2026-12-22 + executie-serie **F1–F10** (Xi3.5; oude B1–10/FB1–10/ACC1–10 gemapt in `DRAAD.md`)
- **Elke nieuwe deploy heet FENIX XiN** (Xi3.1, Xi3.2, …) — geen losse versienummers meer in communicatie.
  Intern blijft het worker-versienummer (v0.105 e.d.) bestaan; FENIX is de cycli-naam.
- Canonical URL: https://icy-queen-a1d7.borca.workers.dev/ — **nooit** een version-URL bookmarken.
- **Naamhiërarchie (les 23-12):** B·ORCA = productnaam (UI-titel, Cloudflare-worker `borca.workers.dev`, research-map);
  FENIX = cycli-naam (deze cyclus **Xi3**); XiN = deploy-nummer; v0.NNN = interne worker-versie.
  Communicatie en deploys heten FENIX XiN; "B·ORCA" blijft alleen op die drie infra-/branding-plekken staan.

## §1 · Context-overdracht protocol (chain of thought blijft leven)
Elke chat heeft een eindig contextvenster. Daarom leeft alle state op disk, niet in chat:
1. **Start van nieuwe chat:** lees in deze orde: `FENIX_XI3.md` (dit) → `DRAAD.md` (draad + batch-leger) → `MASTER_STATE.md` → `ROADMAP_2026-12-21.md` → `_qa_findings.md`. Versmolten context / "draad kwijt": draai `python 47CWouz\lees_draad.py` (print DRAAD + §5 + state + laatste 20 user-prompts; `--log` schrijft PROMPTS_LOG.md).
2. **Einde van elke batch/stap:** (a) §8 changelog bijwerken, (b) MASTER_STATE §2/§3 syncen (`python qa_state.py --sync`),
   (c) kort verslag in chat: wat gedaan / wat levert het op / logisch vervolg / verhouding t.o.v. project / wat kan beter,
   (d) **DRAAD.md-leger bijwerken** (F-regel: status + meting t.o.v. nullijn) — geen uitzonderingen.
3. **Besluiten van de user** komen DIRECT in §9 (beslist/wacht) — niet in chat-latency.
4. **Geheugen:** oudste project-geheugen weg als het vol raakt; FENIX-document is de waarheid, niet het geheugen.
5. **Handoff-prompt voor nieuwe chat:** "Lees FENIX_XI3.md + DRAAD.md. Batch F[N] uitvoeren. Begin met §5 van dit document + de DRAAD-leger."

## §2 · Live-status (checked 2026-12-23 via /api/health + losse fetch)
- **Live: FENIX XI3 · v0.109 / Xi3.11** (versie d7ae97e4, 23-12: SHADOW-chip-toggle-reparatie — ontbrekende `</script>` uit v0.108-patch + qa_gate cache-race-recheck; live geverifieerd: 39 rijen, 0 errs) · daarvóór v0.108 / Xi3.10 (F10-kalibratie + paneel v2 + OG-meta) · QA-GATE PASS (indicators 35/35 · 0 browser-errs).
  Titel/masthead: "B·ORCA TERMINAL — FENIX XI3 · v0.128" · marker ORCA-FLWEG-V128 · live draait v0.128 tot deploy.
- D1-bronnen: funding/klines/oi/depth alle ok (21-12). Let op: `cron-daily fail` in ingest-tail (bestaand issue, geen deploy-regressie).
- Rollback-keten op disk: `_v0102/_v0103/_v0104/_v0105_worker.js` in 47CWouz (oudere in `_archive/fenix_20261222/`).
  Rollback naar v0.104: `python _deploy.py --rollback`.
- Deploy: **alleen `47CWouz\_deploy.py`** is canoniek (`python _deploy.py 0.105` of `--rollback`).
  Oude `_deploy_vNNN.py` scripts = gearchiveerd 2026-12-22, niet meer gebruiken.
- Bewaking per deploy: node --check · 1 blob · marker+WVER · md5-roundtrip · live health+badge ·
  automatische `qa_state.py --sync` · auto-rollback bij falen · NO_RB-lus-bewaking.
- Data-pijplijn: Bybit primair + OKX rubik + Hyperliquid → extern ingest-script → POST /api/ingest (Bearer) → D1 → hoofd-worker.
  Binance geeft 403 op alle CF-Worker-egress — **nooit** meer als directe bron.

## §3 · Overdracht uit verleden (wisueel, detail in gearchiveerde rapporten)
**Waar we staan (accuratie, nulmeting 2026-12-21 bevroren protocol):**
- 1d/4h: reële maar dunne edge — pullback-familie 65–70% OOS, funding-contrarian 53%, rsi2_trend 1d 77% (klein n).
- 1h/15m: met huidige feature-set **geen aangetoonde intraday-edge** (beste lo 0,49–0,52 = ruis-nabij). Grootste gat.
- Regime-combo-mining: 44 4h-kampioenen BH-OOS-overleefd; strongest `wr_ext+above200` 79,7% (n=59, lo=0,698) regime 0;
  `r20_mom+atrp_high_rev` 65,4% regime 3; `macd_sign+fundz_rev+fundz_acc` 66,1% regime 2.
- Golden formules (102): obv_divergence 64–72%, three_dn_buy 60–63% (cov 11%), adx_strong_trend 58% (cov 39%).
- Walk-forward top-10 features: geen significante edge boven baseline; tcvd20 sterkste IC 0,138; p≥.60-subset 0,661 (n=62).
- Regime-stack live: 4 regimes (r0..r3), D1-blob 24u ververst, quota-resilient (KV-cache + last-good stale-vlag).
**Gouden regels (onveranderd):** PIT · causale features · chronologische splits+purge · OOS-poort · BH-FDR ·
shadow-only promotie · nulmeting-harness = enige eerlijke vergelijking · acc-delta ≥1% per batch of eerlijk negatief.
**Machine:** RTX 2000 Ada 8GB · ~56GB RAM · build/deploy 47CWouz · llama-server Qwen4-35B-A3B (losse draad, batch-only modellen).

## §4 · Data-pool inventory + gaten
**Hebben we (D1, vers 2026-12):** klines (15m/1h/4h/1d, 2547+ dagen) · funding (2019→) · OI (Bybit, naad 2026-11 documenteren) ·
taker buy/sell ratio (spot+fut backfill) · depth · venue_daily · regime-blob · signal_cards.
**Gaten die we wél dicht kunnen (gratis, bevestigd in research 22-12):**
| Bron | Wat | Hoe | Kosten |
|---|---|---|---|
| Deribit | DVOL (implied vol index) + strike-OI/gamma | REST api.deribit.com, geen key | gratis |
| CME/CFTC | COT large-trader positioning (weekly) | CFTC public xlsx, wekelijks pullen | gratis |
| Bybit/OKX | account-ratio long/short + taker-flow snapshots | bestaande exchange-keys, eigen cron | gratis |
| alternative.me | Fear & Greed index daily | REST, geen key | gratis |
| Coinglass | liquidaties + funding-arb + options | API | **BETAALD ($29+/m) — user-besluit** |
**Eerlijk:** liquidatie-data op granulaire TF is nergens gratis volledig; alternatief = afgeleide liquidatie-proxy uit OI+drying (reeds deels in features).

## §5 · EXECUTIE-SERIE F1–F10 (Xi3.5) — ruggraat + D/P-sporen
> **Hernoemd 22-12 (Xi3.5)** na keuze user voor optie 2: de executie-nummers zijn nu **F1–F10**.
> ACC1–10 (Xi3.4) is 1-op-1 gevouwen: F1↔ACC1 … F7↔ACC7 · F8 = ACC8 + D-track (D1–D3) ·
> **F9 = NIEUW** (fluisterlaag-koppeling: indicatoren uit grafiek → zinnen, hitrate per signaal) ·
> F10 = ACC9+ACC10. Eén waarheidsbron voor de mapping = `DRAAD.md`-leger (+ "serie-geschiedenis":
> B1–10 → FB1–10 → ACC1–10 → F1–F10). Geschiedenis uit `_archive/fenix_20261222/BATCHES_10.md` (v2).

### Bevroren nulijn (2026-12-21 · enige comparator = `47CWouz\nulmeting_harness.py`)
- Production-ensemble: H5 54,1% · H10 **56,4%** (OOS vanaf 2024-10-13). **Bewezen defect:**
  obv_divergence 41% + e200_retest 42% ingestort maar wegen nog op verouderde hist.
- Beste cellen per TF (OOS, laatste 30%): 1d rsi2_trend H3 **77,1%** (n=35) · pullback H10 65,4%
  (n=107) | 4h pullback H30 **70,3%** (n=91) · fundz H30 53,3% (n=1664) | 1h bb_rev H6 54,1%
  (lo<0,50 → NIET promotion-rijp) | 15m rsi2_trend H16 53,6% (lo 0,520).
- Regime-ensembles die de poort halen (lo≥0,52 · acc≥0,55 · n≥30): **1d-H3-r1 66,1%** (lo 0,555,
  n=59) · **4h-H12-r0 56,2%** (lo 0,526, n=514) · **15m-H16-r3 55,0%** (lo 0,541, n=7446).
- Eerlijke kern: 1d/4h = reële dunne edge · 1h/15m = munt-ripple met huidige feature-set (grootste gat).

### Acceptatie-poort per batch (golden: geen "geslaagd" zonder nullijn-delta)
**≥ +1,5pp** directionele acc op ≥1 TF-ensemble t.o.v. bevroren nulijn (OOS laatste 30%, purged CV,
BH-FDR q=0,10, long+short) **ÓF** ≥1 nieuwe promotion-rijpe cel (lo>0,50 · n≥30 · 25/26-stabiel).
Geen regressie op andere TF's. Anders: eerlijk negatief rapport + les. Interpretatie keur (22-12):
per batch op ≥1 TF óf ofwel TF-ensemble +1,5pp óf promotion-rijpe cel erbij; cumulatief doeleind
(F10) ≥ +1,5pp per TF waar edge bestaat — geforceerde cijfers boven het protocol = selection-bias.

### De 10 batches (F1–F10 · doel · TF · mechanisme · oude namen)
| F | Batch | TF | Ensemble/mecanisme | oud (B/ACC) | status |
|---|---|---|---|---|---|
| F1 | Nullijn-verificatie + dode kaarten eruit + gewichten herkalibreren op train-split (val uit bij train-lo<0,50/n<30) + snapshot | 1d+4h | production-ensemble H5/H10 | B1/ACC1 | **DONE (eerlijk negatief, 22-12)** — reproduceerbaar; dode-kaarten-uit +0,4/+0,5pp = ruis; rekalibratie alleen leaving 2/8 kaarten (pullback_long + adx_strong_trend), geen winst |
| F2 | Per-TF indicator-pools codificeren + cel-dekking/coverage uitbreiden (leading=trigger · lagging=filter · regime=gating; geen rescale) | alle 4 | per-TF pool-validatie | B2/ACC2 | **DONE (22-12)** — poort gehaald vóór promotion-rijpe cellen 1h+15m (meanrev_S: 1h 0,548 n=4435 lo=0,536 · 15m 0,530 n=16749 lo=0,524); 1d gated H5 0,594 (+5,3pp vs nullijn, dekking halveert, vs eigen A +1,8pp binnen ruis); 4h eerlijk negatief (geen edge → F3-materiaal) |
| F3 | Regime-shift: regime-voorwaardelijke gewichten (HMM4 × vol-kwartiel, purged CV) ⭐ sterkste bestaande hefbom | alle 4 | regime-ensembles | B3/ACC3 | **DONE 22-12** — poort gehaald via 11 promo-rijpe cellen (1h×5, 15m×5, 1d×1); purged-CV: 15m median 0,528 (min 0,510) + 1h 0,534 (min 0,506) = intraday-edge stabiel over alle blokken; 1d/4h eerlijk negatief op ensemble (1d F3glob H5 0,576 maar CV-median 0,50; 4h max 0,500 → 4h heeft F4/F5/F6 nodig); les: regime-voorwaardelijke ENSEMBLE-gewichten wonnen niet van globale (shrinkage te voorzichtig), maar regime-actieve INDIVIDUELE kaarten wel → F3_regime_results.json + shadow_ledger.json (15 cellen) |
| F4 | Daily-context filter intraday (EMA200+HMM4+vol) | 1h/15m | daily-filtered ensemble | B4/ACC4 | **DONE 22-12** — kaarten+gating in shadow_ledger; F10-n_eff-oordeel: geen promo-rijpe cel (eerlijk negatief) |
| F5 | Order-flow-laag: taker-imbalance + CVD | 1h/15m/4h | tcvd20-ensemble | B5/ACC5 | **DONE 22-12** — nominaal OOS 0,50–0,51 maar na n_eff-correctie (conc tot 78×) → monitor; eerlijk negatief |
| F6 | Funding-dynamiek: momentum + event-triggers | 1d/4h | funding-familie | B6/ACC6 | **DONE 22-12** — 4h z30_hi OOS 0,589 (n=163) maar n_eff=29<30 → monitor; eerlijk negatief na correctie |
| F7 | **Afwegingkader:** gekaleibreerd stacking per TF (log-odds + Brier) | alle 4 | stacking | B7/ACC7 | **DONE 22-12** — framework draait per TF; cells door F10 n_eff-getoetst (10 demote); stacking-winst t.o.v. stemming nog te meten (live-settlement) |
| F8 | Event-laag + bron-uitbreiding: DVOL/gamma + COT + F&G | alle 4 | evidence-cluster → regime-laag | B8/ACC8+D1–3 | **DEELS DONE** — F&G-condities op 4h-cellen geëvalueerd; DVOL-bewust → 2 cellen EXCL; **D2-COT niet gestart · deribit_daily.py WEL op disk (SFtRHL4\ingest) en levert daily csv (21u vers, dvOL 65,3) — eerdere 'ontbreekt'-melding was onjuist (verwarring met pad)** |
| F9 | **Fluisterlaag-koppeling:** grafiek-indicatoren → fluisterzinnen + scorebord | backend/UI | zin-laag | nieuw | **DONE 22-12 (v0.107)** — SHADOW-scorebord 39 cellen live; zinnen-koppeling (hitrate in fluisterzin) nog open als restpost |
| F10 | Live kalibratielus + n_eff/triple-barrier + shadow-scoring + eind-integratie | alle 4 | live ensemble | B9+B10/ACC9+10 | **DONE 23-12 (v0.108)** — TB 24/39 · n_eff-concurrency-correctie · kill-switch <0,45 · settle-log (wekelijks, nog no-op tot eerste bars) · paneel v2 live; 44×4h-promotie wacht op 2 weken shadow-data |

### D-track — datbronnen (groen licht 22-12: "a en b"; draaien als background-jobs)
- **D1 Deribit** (DVOL + put/call-OI + gamma-walls) → voedt F8 · **NU gestart**.
- **D2 CFTC COT** (wekelijks large-trader positioning) + Bybit/OKX account-ratio snapshots.
- **D3 Fear & Greed** (alternative.me, daily) + feature `fng_z` (20d z-score).
- Coinglass ($29/m liquidaties): **NOOIT-tot-verder** (§9-besluit) — liquidatie-proxy (OI+drying) zit al in features.

### P-track — platform
- P0 foundation ✅ (Xi3.0) · P1 bewaking ✅ (Xi3.2/v0.106 + qa_nightly LIVE Xi3.3, 04:30 UTC).
- **P2 frontend-eenwording** (1 thema, mobile-first, Lighthouse ≥90, 0 pageerrors) — na F3 of op verzoek.
- **P3 growth-engine** (SEO/OG/RSS/analytics-baseline/subscriber-hook) — na P2. Eerlijk kader:
  20k bezoekers + ~500–1.000 abonnees in 3m = haalbaar met content-machine; 20k betalenden = niet
  realiseerbaar zonder ad-budget (benchmarks: visitor→free 5–10%, free→paid mediaan 8%).

## §6 · Workflow per batch (vaste standaard)
1. **Start:** lees §5-acceptatie + MASTER_STATE + laatste changelog.
2. **Werk:** klein, testbaar, geen big-bang. Rekenwerk = background-job.
3. **QA-poort:** nulmeting-harness (acc) of qa_sim1.py (UI) — geen "geslaagd" zonder evidence.
4. **Deploy (indien nodig):** `_deploy.py 0.1XX` → FENIX Xi3.N in changelog.
5. **Afsluiting:** §8 changelog + MASTER_STATE-sync + kort verslag (wat/levert op/vervolg/verhouding/kan beter).
6. **Context-venster vol?** → handoff-prompt uit §1.5, state staat op disk.

## §7 · Pijpleiding-bewaking (wat bewaakt wat)
| Laag | Instrument | Frequentie |
|---|---|---|
| Live health | /api/health + badge | elke deploy + dagklik |
| State-drift | qa_state.py --sync | na elke deploy (automatisch) |
| UI-kwaliteit | qa_sim1.py (playwright) | nachtelijk (FB2) + voor UI-deploys |
| Data-versheid | meta_fresh per bron + stale-vlag | elke ingest + health |
| D1-quota | d1q-vlag + KV-cache + last-good | continu (v0.104) |
| Acc-eerlijkheid | nulmeting_harness.py + BH-FDR | elke acc-bewering |

## §8 · CHANGELOG (elke deploy/build/aanpassing — NOOIT overslaan)
- **23-12 · P1 intraday taker-flow + OI (pre-geregistreerd):** 16 leden (8/TF) uit PRE_REGISTERED_MEMBERS_2026-12-23.md geëvalueerd met vaste poorten (BH-q<0.10, OOS n≥100, net≥+5bps, Wilson-lo≥0.50). Uitslag: GEEN promotie — 15m-familie-poort wel (F1/F4/F5/O1 q<0.10) maar alle OOS-netten −8..−15 bps; 1h-familie-poort nee. OI-bronafwijking Binance→Bybit (retentie; vóór eval beslist, 17.600×1h). Les: intraday taker-extremen zijn significant maar te duur (gross≈0); dag-niveau taker_lo-blijft de levende as (MON_G4_15m_takerLO). Bestanden: 47CWouz\p1_flow.py, P1_flow_results.json, P1_FLOW_SUMMARY_2026-12-23.md; acc_research\takerflow_15m/1h.csv, oi_1h.csv.
| Datum | FENIX | Wat | Bewijs |
| 2026-12-26 | Xi3.20 (v0.120) | **Fluisterlaag A2 · server-perspectief + brain-grounding + 4U-vangnet:** nieuwe worker-route GET `/api/perspective` (D1-dagbundel px/EMA9-21-50/RSI14/ATR/20-dband/trend + funding + sterkste cellen per TF; KV-cache 10min + 7d stale-fallback; expliciete err-paden i.p.v. stille catches); front duwt 4U-bundel + doelen via `/api/context` → KV `p4push` (gesanitized, 7d); 4U-rij valt terug op server-bundel (src:'server') als Binance browser-blokkeert; brain-prompt nu uit echte feiten (`brainFacts`) + server-side grounding-gate (`brainGate`: elk $/%-getal in de zin moet in feiten staan → anders afkeuren + front houdt vorige regel; cache-sleutel `brain2`, oude ongegate cache vervallen). De stem fabriceert geen cijfers meer. Strict JSON-schema-output (uit plan) nog open → hoort bij B. | build 1.050.345 B, node --check rc=0; deploy try1 ok (V120+WVER+md5-roundtrip); qa_gate PASS (35/35 indicators, 0 browser-errs); API-smoke: perspective 200 / context-push ok n=400 / p4 fresh / brain-regel door gate; visuele QA `_qa_v0120_visual.py` 0 pageerrors (qa_out/v0120_*.png); stamp --check CLEAN. Bestanden: src/worker/post.js, src/ui/index.html, _qa_v0120_visual.py, FLUISTER_V2_PLAN.md (A2-status). |
| 2026-12-24 | Xi3.19 (v0.118) | **batch 8 · within-TF stacking + 1d-promotie + SH-telling-fix:** promotioneel maar 1 cel: 1d er60_long@H30 (champion-mask op extended horizon) train 80,5% n=123 q=0 → OOS 85% n=20 lo .678 (+10pp vs champion er60_long@H10) → PROMO-ledger-cel #54; 15m/1h/4h CHAMP_HOUDT (geen van de 16 within-TF stm-kandidaten won de train-only selectie; 1d funding-confluence alle 4 gedropt door rev3 — data-sparse ≤28 events vs MIN_N 120). cells.json 53→54; SH-telling-fix (batch 6/7 lieten monitor 17 staan ipv 20; nu uit cellen herleid: 22/10/20/2); v0.118 live (QA-GATE PASS, visueel 54 rijen/0 pageerrors, stamp CLEAN). LES: /health heeft edge-cache-lag → eerste 0.118-deploy gaf valse DRIFT/auto-rollback, na cache-settle CLEAN; SH-telling altijd uit cellen herleiden; build_views dekt FLW_FEED niet var SH. |
| 2026-12-24 | Xi3.18 (v0.116) | **batch 7 · 1d-specialisatie + XTF-proba-meta-stack:** promotioneel NEGATIEF (geen +1pp boven champion op een TF; CHAMP_HOUDT alle 4), MAAR 2 MONITOR-cellen: SLAAGB7_1d_er45L_x20_H30 (OOS 70,45% n=88 lo .6194, train 74,63% q=0 — eerste 1d-cel met n>80, 4,4× champion-n, +5,2pp hogere Wilson-lo dan champion) + SLAAGB7_4h_xtfm30_H60 (meta-GBM op GBM2-features + PIT cross-TF ens-probs; OOS 66,13% n=186 lo .6023, 2,4× champion-n). cells.json 51→53; FLW_FEED-drift gedicht (build_views vóór build); v0.116 live (QA-GATE PASS + visuele check 53 rijen / 0 pageerrors). Poort vs bevroren nulijn 4/4 PASS. | b25_batch7.py, slaag_results/b25_batch7.json, slaag_log.md b25-sectie |
| 2026-12-24 | Xi3.17 (v0.115) | **batch 6 · promotioneel NEGATIEF maar robuuste monitor:** cross-TF trend-regime-gating (xtf_c/xtf_r, PIT gesloten-bars) voegt bovenop champion niets toe (informatie zit al in de feature-set); regime-conditional GBM2 (rgmc, aparte modellen per realized-vol-regime): 15m rgmc16@H48 OOS 64,15% n=1406 lo .6202 (train .5575 q=0, OOS>train, rev3-stabiel) = champion-niveau met 4× n, maar Δchamp +0,69pp < +1pp-drempel → MONITOR-cel SLAAGB6_15m_rgmc16_H48; 1h/4h/1d rgmc ver beneden champion → CHAMP_HOUDT alle TFs. cells.json 50→51; v0.115 live (QA-GATE PASS). | b24_batch6.py, slaag_results/b24_batch6.json, slaag_log.md b24-sectie |
| 2026-12-24 | Xi3.16 | **batch 5 · EERLIJK NEGATIEF (#10+#12 afgesloten):** golden-formules-ensemble (top-5 uit 102, train-only rangschikking, confluence/meerderheid) en tcvd20-confidence-filter op de batch-4-winnaars (richtingsconfluence + train-only drempels mediane/70e percentiel) beide getoetst met ongewijzigd protocol (b21/b22: train-only selectie, purged OOS, BH-q, MIN_N-vloer, rev3-stabiliteit, champion binnen dezelfde run herrekend). Uitslag: golden-ensemble train 0.53-0.62 maar OOS 0.48-0.56 (inval 6-7pp = in-sample regime-fit); tcvd20-filter op 1h/4h/1d/15m onder de evidentienvloer (te dun, niet meetbaar). Δ t.o.v. champion: -5.57/0.0/0.0/0.0 pp → CHAMP_HOUDT op alle TFs; poort t.o.v. bevroren nulijn 4/4 PASS (die pass komt van bestaande kampioenen, niet van de nieuwe candidates). Geen ledger-wijziging. Les: train→OOS-spreiding >5pp = mechanisme zonder draagwijdte buiten de train-regimes. Bestanden: 47CWouz\b23_batch5.py, slaag_results\b23_batch5.json (new_cands-audit), slaag_log.md batch-5-sectie.
| 2026-12-24 | Xi3.15 (v0.114) | **batch-4 shadow-ledger + 1h-stabiliteit:** cells.json 45→50 (SLAAGB3_15m_ensr16@H96 63,5% n=364 · SLAAGB3_1h_mix 72,9% n=59 MONITOR+kill-switch · SLAAGB2_1h_gbm2r24 65,1% n=796 stabiele fallback · SLAAGB2_4h_ER055 72,7% n=77 · SLAAGB2_1d_ER060 75% n=20 TE-DUN); SH-blob in index.html her gegenereerd (was handmatig, nu cells.json-gedreven; ne/er null i.i.g. G4-cellen); telling 21/10/17/2; b22 rev3: A-priori train-half-stabiliteitsfilter (≥0,50 + ≥50 signals per helft) op ensemble/mix-kandidaten — 1h-mix bestaat de filter (helften 0,765/0,670), midden-OOS-deel 2/6 = kleine-steekproefruis, daarom MONITOR i.p.v. selectiewijziging. Les: SHADOW-paneel v2 leest var SH-blob in index.html, NIET FLW_FEED/cells.json — twee bronnen waren gaan drift-en; build_views dekt alleen feed+ledger. | _v0114_worker.js md5 487206ee… · QA-GATE PASS · _qa_v0114_visual.py 50 rijen/0 errs · slaag_results/b22_ens.json |
| 2026-12-23 | Xi3.14 (BUILD v0.113) | **adaptive-k90:** 90%-kegel wijder bij regime-disagreement (k90×(1+0,5·d); d = vol/mu-lag vs bevroren NRM per lab, clamp 0..1; kill-switch opts.adapt=0; k68/drift ongewijzigd). Backtest adaptive_k.py: 3×3000 bars, realized coverage, 72/48 ankers + embargo; uur test c90 0,73→0,81; static-recalibratie blijft afgewezen. QA v0.113 hard_pass=true; pin c90 15m 0,167→0,233 · uur 0,767→0,850. Limiet: 15m/5m crash-venster blijft onder nominaal → F11-kandidaat simcal-drift-nudge. | adaptive_k_results.json · qa_sim1_v0113_log.txt · _v0113_worker.js md5 177d12b2… |
| 2026-12-23 | Xi3.13 (QA) | **qa_sim1 lab-pin + sim-kalibratie-studie (geen deploy):** pin-replay per expliciete pool (fixture-DATA wisselde tussen deploys → ongepinnte runs onvergelijkbaar); pit-deiler gefixt (/term.length); gate herzien: hard = pageerrors==0 && mono && finite && term>=40, cov68/cov90 informationeel. Studie (60 ankers/pool, train 36 oud / test 24 nieuw, kwantielen exact drift-verschuifbaar): statische k68/k90-herijking AFGEWEZEN op OOS (uur train 0.69/0.92 → test 0.08/0.50); oorzaak drift/vol-lag in dec-rally (drift −2,3%/d vs realized +4,4%/d; ORACLE 0,94–1,00). Volgende werkstream: regime-voorwaardelijke adaptive-k schaling met eigen backtest. | gate.hard_pass=true · pin 15m 0.117/0.167 · 5m 0.033/0.067 · uur 0.367/0.767 · _qa_findings 23-12 |
| 2026-12-23 | Xi3.12 | **v0.112-build (hygiene, wacht op deploy):** marker-namespace opgeruimd (CSS-laaglabels nu `ORCA-LAAG-Vxxx`; `ORCA-FLWEG-Vxxx` blijft de échte, unieke deploy-marker); `stamp_version.py` = één bron voor doc-versieclaims (FENIX-koptitel + masthead, DRAAD-depel; modes --check/--bump-to/--sync-docs); `dns_watcher.py` deploy-target dynamisch (was vastgepin op 0.110 terwijl v0.111 op disk lag); `qa_sim1.py` fixture-verseheidspoort (borca.html byte-identiek aan src, anders rc=2). QA-gate rc=0 · pageerrors=0 · mono=true · cov68=0.65/cov90=0.97 identiek aan 23-12-ochtendrun = geen regressie. | stamp --check CLEAN · qa_sim1 rc=0 |
| 2026-12-23 | Xi3.11 | **v0.109-deploy: SHADOW-chip-toggle reparatie (root cause gevonden + gefixt):** f10_panel_patch had de v0.107-F9 `<script>`-blok vervangen maar de afsluitende `</script>` niet teruggezet → 4 `<script>` open / 3 dicht; browser behaviour: F10-blok liep door tot EOF (parse-fout) → chip deed niets, paneel-leeg. Fix: `</script>` heringed + versie-bumps. **Bijlagening deploy-keten:** eerste 0.109-deploy kreeg onteremde auto-rollback door edge-cache-race (health ouder dan HTML) → les uit v0.105 (“gate-recheck is leidend”) was nooit gecodificeerd; nu in `tests/qa_gate.py`: 2× hercheck met 20s ertussen vóór faal-besluit. Her-deploy: QA-GATE PASS · live geverifieerd (chip opent 39 rijen/4 TF-koppen, toggle terug, 0 pageerrors, health v0.109). | Version d7ae97e4 · lokale+live playwright-test · qa_state CLEAN |
| 2026-12-23 | Xi3.10 | **F10 uitgevoerd + v0.108-deploy (kalibratie-paneel v2):** `47CWouz\f10_kalibratie.py` — triple-barrier TB (TP 1×ATR14 · SL 1,5×ATR14 · SL eerst bij dubbele touch; dekking 24/39) + n_eff-concurrency-correctie (F5 fut_imb 15m: n 4800→115 · F6 4h cum_lo: conc tot 30×) + kill-switch/demote-regels (n_eff<30→MON · ledger-PROMO maar lo_eff<0,50→DEMOTE) → **21 promo / 10 demote / 6 monitor / 2 EXCL**. Settle-mechanisme (`--settle`) schrijft `calibratie_log.json` (nu correcte no-op; wekelijks via qa_nightly). `f10_panel_patch.py` → v0.108: paneel v2 (n_eff+expR-kolom · demote-oranje · EXCL doorstrepen · KALIBRATIE-chip) + **OG/SEO-meta** (P3-basis). 6 bugs in eigen code gevonden+gefixt+getest (o.a. feed-statusmatching 3dp-vs-4dp, default-EXCL in none-mask-pad, flcal-id-conflict). QA-GATE PASS · live 11/11 checks. | F10_results.json · calibratie_log.json · Version c451b3b8 · health v0.108 |
|---|---|---|---|
| 2026-12-22 | Xi3.9 | **F4–F8 uitgevoerd (naamsverandering ledger-gat gedicht):** f4_daily_filter/f5_taker/f6_funding/f7_stack/f8_events + results-JSONs + fluister_feed (39 cellen) + shadow_ledger. Deze changelog-regel ontbrak (ledger-drift, gevonden 23-12 bij kritische scan). | F4..F8_results.json · fluister_feed.json · shadow_ledger.json |
| 2026-12-22 | Xi3.8 | **F3 uitgevoerd — regime-shift (HMM4×vol-kwartiel, purged CV):** `47CWouz\f3_regime.py` — eigen DiagGMMHMM (pure-numpy EM; hmmlearn-DLL door app-control geblokkeerd), signed weights met shrinkage-hiërarchie cel→HMM-staat→globaal (k=100), kaarten/active-set identiek aan F2 → delta is puur regime-conditionering. Poort: **11 promo-rijpe cellen** (1h: rsi2_lo_L 0,546 lo=0,522 · rsi2_hi_S · bb_lo_L 0,586 · t3dn_L · t3up_S; 15m: rsi2_lo_L 0,538 lo=0,526 n=4670 · rsi2_hi_S 0,542 lo=0,530 n=4371 · t3dn_L 0,525 n=8679 · t3up_S · near_hi_S 26-sample=1,0 flag; 1d: adx_trend_S 0,557). Purged walk-forward-CV: 15m median 0,528 min 0,510 · 1h 0,534 min 0,506 (alle blokken >0,50) · 1d 0,50 · 4h 0,479. Eerlijk negatief: regime-ensemble won niet van globaal (1d F3glob H5 0,576 maar CV-median 0,50) · 4h blijft zonder edge → F4/F5/F6. Verrijking: interpretatietaabel (bv. rsi2_hi_1d dood=0,375 in staal-1; bb_lo_1h dood in staal-2) + regime-persistentie/transities + `shadow_ledger.json` (15 cellen, F2+F3, F10-voorbereiding). | F3_regime_results.json · shadow_ledger.json |
| 2026-12-22 | Xi3.7 | **F2 uitgevoerd — per-TF indicator-pools + cel-dekking:** `47CWouz\f2_pools.py` — 13 kaarten met ROLlen (leading=trigger · lagging=EMA200-filter · regime=vol-kwartiel), PIT-gewichten+gating-keuze alleen uit train, geen rescale. Resultaten: **promotion-rijpe cellen gevonden op 1h én 15m** (gated meanrev-short: 1h H6 0,548 n=4435 lo=0,536 stabiel 25/26 · 15m H16 0,530 n=16749 lo=0,524 stabiel; + 15m meanrev_long 0,522 lo=0,515; 15m range_short 0,518 maar 26-steekproef klein → watch). 1d: gated pool H5 0,594/H10 0,583 vs nullijn 0,541/0,564 (+5,3/+1,9pp) maar dekking halveert (0,19→0,10) t.o.v. ongeate variant A (+1,8pp H5, binnen Wilson-ruis) → eerlijk: mechanisme-winst aangetoond op 1d niet significant. 4h: eerlijk NEGATIEF — pool geen edge (A 0,48/B max 0,52 H60) → 4h heeft regime-conditionering nodig = F3-bewijs. Inzicht: intraday edges leven in het LAGE vol-half (1h/15m meanrev-gate=lo), 1d/4h in het HOGE (gate=hi) | F2_pool_results.json · §5 F2-rij · DRAAD-ledger | 
| 2026-12-22 | Xi3.6 | **Externe geheugen-uitbreiding + D1-DVOL-fix + F1 uitgevoerd:** (1) `47CWouz\geheugen_sync.py` — 11 state-dragers (FENIX/DRAAD/MASTER/PROJECT/QA e.a.) off-machine backup naar FENIX-repo via Contents API (alleen gewijzigde, sha-vergelijking); (2) deribit_daily.py DVOL-fix: endpoint gaf 400 zonder start/end_timestamp → stil None; nu DVOL 65,3 + lege kolom backfilled; (3) F1: harness-replay identiek aan bevroren nullijn (77,1/53,3/54,1/53,6 ✓) + `f1_rekalibratie.py`: basis-replica exact 0,541/0,564; variant A (obv_divergence+e200_retest eruit) H5 0,545/H10 0,569 = +0,4/+0,5pp binnen ruis; variant B (val-regel) leaving 2/8 kaarten, geen winst → **poort ≥1,5pp NIET gehaald (eerlijk negatief)**; aanbeveling dode-kaarten-uit = shadow-only, geen deploy zonder user-go | F1_rekalibratie_results.json · F1_harness_rerun.log · repo state/*.md | 
| 2026-12-22 | Xi3.5 | **§5 → F1–F10 (optie 2-keuze user) + draad-logprotocol:** executie-nummers nu F1–F10 (ACC1–10+D-track 1-op-1 gevouwen; F9 = nieuw: fluisterlaag-koppeling grafiek→zinnen). Nieuw: `DRAAD.md` (SFtRHL4) + `lees_draad.py` + PROMPTS_LOG.md (`--log`); startorde + batch-afsluit-plicht verruimd met DRAAD-leger. User-instruction: "vanaf nu alleen alles maken van deze build totdat het af is" = autonome F1–F10-uitvoering, verslag per batch | DRAAD.md + lees_draad.py op disk · §5 v3 |
| 2026-12-22 | Xi3.4 | **§5-herschrijving: de 10 accurate-batches hersteld** (FB-ACC1–10 uit BATCHES_10.md v2 + D-track Deribit/COT/F&G + P-track). Poort: ≥+1,5pp per batch op ≥1 TF t.o.v. bevroren nulijn (H10 56,4%) of promotion-rijpe cel. §9-besluiten verwerkt (D-track ja · Coinglass nee · golden=formules→ACC8 · tcvd20→ACC5). D1 Deribit gestart | §5 v2 op disk · nulijn-cijfers uit NULMETING_2026-12-21 + REGIME_SCAN_SAMENVATTING |
| 2026-12-22 | Xi3.3 | **qa_nightly LIVE op GitHub (FENIX-repo):** `qa_nightly.yml` geüpload naar `orrregiorijnmond-creator/FENIX` (.github/workflows/), eerste run handmatig gedispatcht → **GREEN: v0.106, geen stale bronnen, branding+versie synchroon**. Volgende nachten 04:30 UTC automatisch; bij rood → auto-issue in FENIX-repo. Token-bron: Windows Credential Manager (git:https://github.com) — uploads/verificaties vanaf nu autonoom via API, geen handmatige plak-stappen meer | Run success 2026-12-22 01:41 UTC · log "GREEN: v0.106" · workflow-state active |
| 2026-12-22 | Xi3.2 | **FB2 pijpleiding-bewaking (v0.106):** health-JSON + `stale`/`alerts` server-side (>26u/D1-bron), DATA-chip rood met exacte bronnen, `qa_nightly.yml` gestaged (04:30 UTC). Diagnose: cron-daily-fails = Bybit 403/OKX 429 via CF-egress (intermittent), GHA-pad gezond | Version 1f364cdc · health v0.106 stale=[] · QA-GATE PASS |
| 2026-12-22 | Xi3.1 | **FENIX XI3-deploy (v0.105):** basis v0.104 hernoemd naar FENIX-branding (titel/masthead/marker/WVER), qa_state.py branding-proof gemaakt, statische title-fix. 2 auto-rollbacks tijdens fixronde = bewaking werkt. QA-GATE PASS (browser 0 errs, indicators 35/35) | Version 900d2566 · health v0.105 · qa_state CLEAN |
| 2026-12-22 | Xi3.0 | FENIX-foundation: dit document + opruiming (23+14 items → _archive/fenix_20261222, MANIFEST) + geheugen-rotatie | root schoon, tokens intact, health v0.104 ok |
| 2026-12-21 | Xi2.6 | v0.104: D1-quota-resilience (KV-caches, quota-detectie, last-good stale-vlag) + _deploy.py NO_RB + wrangler-timeout | health d1q:true |
| 2026-12-21 | Xi1 | v0.99: P0-opruiming, eerlijke versie-markers, automatische qa_state-sync (rollback → v0.98) | Version a9ea6b7c |
| 2026-12-23 | — | **Audit-batch (geen deploy):** P0 g3-dedup/dvol/timegm + watcher v2 + `_deploy.py` auto-rollback bij onverifieerbare live; P1a `src/`+`mkver.py`+versie-agnostische `build.py` (check=byte-identiek); P1b `cells.json`-canon + `build_views.py` (check=identiek; 6 note_ledger + 1 bron_feed-drift gerepareerd); P1c 10 dode bestanden gearchiveerd + pointer. Zie `CODE_AUDIT_2026-12-23.md` + `_archive/README_2026-12-23.md`. Live blijft v0.107; v0.110 wacht op go. |

- **G2 cluster-merge + positionering (23-12, batch-only, GEEN deploy):** g2_cluster_merge.py; 63 G1-cellen → 14 clusters (15m:6/1h:3/4h:5), alle 14 promo-rijp; 42 gate-survivors (BH per cluster-familie, q=0,10). Top: 4h CMF reg_bull highvol acc 79,1% (n=43, lo 0,673); 4h RSI+MACD-hist hidden-bull fuseren tot 1 cluster (acc 69,5% n=131 lo 0,625 — het was 1 edge, niet 2); sterkste gate: 15m reg_bear mega-cluster (16 leden) + taker_lo acc 75,0% (n=168, lo 0,691 vs basis 54,3%). Bestanden: G2_results.json + G2_SUMMARY_2026-12-23.md.
- **G1 divergentie-engine (23-12, batch-only, GEEN deploy):** GMATRIX_WORKFLOW.md + g1_divergence.py; 588 cellen → 63 geverifieerd (15m:43/1h:14/4h:6, 1d:0). Top: 4h RSI-hid_bull-highvol lo 0,677 (acc 78,4%, lag 84,3%). Lookahead-poort wierp 33/96 af. Promotie naar shadow-ledger wacht op user-go. Zie G1_SUMMARY_2026-12-23.md.

## §9 · USER-BESLUTTEN (wachtrij)
- [x] **Beslist (22-12):** **Optie 2 → F1–F10** is de eenige executie-nummering (B/FB/ACC gevouwen; mapping-allene in `DRAAD.md`). Log-protocol geaccepteerd: **alle 3** onderdelen (DRAAD.md + lees_draad.py + sessieregel). Instructie: "vanaf nu alleen alles maken van deze build totdat het af is helemaal" = autonome uitvoering F1→F10 zonder tussenvragen, behalve user-besluiten die hier al openstáán.
- [x] **Beslist (22-12, "a en b"):** D-track DERIBIT/COT/F&G = **JA** (gratis, D1 nu gestart) · Coinglass = **nee, uitgesteld** (proxy in features; herzien als ACC8 het echt vraagt) · golden-formules = **(a) ensemble** (opgenomen in ACC8) · confidence-filter tcvd20 = **(a) signaalregel** (opgenomen in ACC5).
- [x] **Beslist (22-12):** §5-herschrijving naar geïntegreerde 10 (FB-ACC1–10 + D/P-track) met poort ≥+1,5pp per batch — "waar zijn de 10 batches"-klacht opgelost.
- [x] **Beslist (22-12):** qa_nightly LIVE op FENIX-repo (Xi3.3) + autonome GitHub-API-overname.
- [x] **Beslist (22-12):** FENIX XI3 (v0.105) behouden — "behouden en door". Volgende stap was FB2-bewaking →_done (Xi3.2/3.3).
- [x] **Beslist (21-12):** v0.99/v0.104 behouden.
- [ ] **Wacht:** shadow-promotie 44 4h-kampioenen — zit nu in ACC10 (na 2 weken shadow-data).

- **22-12 · v0.107 (F9 SHADOW-scorebord)**: fluisterlaag-krijg chip `SHADOW` (in flhead, want #flstrip is hidden sinds v0.71-slim) + paneel met 39 shadow-cellen (F2–F8) per TF: hitrate, Wilson-90%-ondergrens, n, horizon, status (promo-rijp/monitor/uitsluiten). Additief eigen IIFE, geen closure-ingreep. Lessons: (a) `<title>`+h-sub hardcoderen op elke versie-bump (qa_state checkt raw HTML); (b) geen dubbele JSON-wrapper bij inline data; (c) visuele check vóór 'af' — chip was onzichtbaar door verborgen strip. Version ID c59b038f-e324-4ea3-ba1d-12d1467c4027. 2 eerdere runtimes: auto-rollback hield live veilig (qa_state-drift door cache/hardcode).

- **23-12 · G-matrix G4+G5 (research, geen deploy):** G4 walk-forward (rolling 6m-vensters) op de 14 G2-clusters: 8 STANDHOUDT / 6 MORSTIG — 4h-edges deels regime-afhankelijk. G5 kosten-na-executie (taker 14bps / maker 6 / stress 20) op 10 cellen: enige netto-winnaar = 15m reg_bear k16 + taker_lo-gate (acc 75,0% n=168, netto +22,0/+30,0/+16,0 bps, breakeven-acc 55,7%, jaarconsistent). Shadow-ledger 39→45: promotiekandidaat MON_G4_15m_takerLO + 5× 4h-watchlist ( eerlijke G4-verdicts erbij); de 8 STANDHOUDT-clusters NIET gepromoveerd (G5 bewijst netto negatief). v0.110 SHADOW-paneel (45 cellen) gebouwd + node-check + md5-roundtrip OK — deploy wacht op DNS (dns_watcher.py automatiseert de wachtrij: deploy → g3_backfill → geheugen_sync). Bestanden: 47CWouz\{g4_walkforward,g5_costs,f11_v0110_patch,g3_backfill,dns_watcher}.py + G4/G5_results.json.

- **23-12 · G4B + F12 + v0.111 (gebouwd; queue blijft 0.110):** G4B gated walk-forward + non-overlap CI's: gated cel STANDHOUDT 6/6 vensters (slechtste 0,704; meetbaar vanaf 2024-10 want taker_lo-gate vuurt recent), Wilson OOS [67,9; 80,9], non-overlap n=112 [71,1; 85,9], block-bootstrap L=64 acc [68,5; 85,3] / taker-net [+15,8; +59,9] bps; frac-dun Wilson-ondergrenzen: STANDHOUDT-set ≥0,67 vs MORSTIG ≤0,43 (47CWouz\{g4b_gated_walkforward.py, G4B_results.json, G4B_SUMMARY_2026-12-23.md}). F12: GET `/api/feed` in post.js (single source cells.json → 45 cellen, no-store) + build_views-injector/-check; src 0.110→0.111, `_v0111_worker.js` (md5 0745a325…) + node --check + build --check IDENTIEK + route-test GET 200 / POST 404. Fixture-modernisering: `borca.html` hergegenereerd + `template.html` ververst naar v0.111; beide qa_sim1 groen (0 app-pageerrors, mono=true; nieuwe baseline cov68≈0,64 · cov90≈0,97–1,00 — zie _qa_findings-sectie 23-12). **Deploy-queue ongewijzigd op 0.110; v0.111 wacht op go.**

- **23-12 · Integraal voorstel v1 (plan-document, geen deploy):** `SFtRHL4\PROPOSAL_INTEGRAAL_2026-12-23.md` — counteragent-debat (VOORSTEL→COUNTER→UITSpraak) over 12 items (state-flow-ensemble, kalender, causale regime-engine, conformal-ACI, HMM batch-only, kostenbeleid verscherpt naar >+30bps stress, regime-voorwaardelijke settlement, data-gaten DVOL/intraday-flow/OI, build_gate.py, LLM batch-assistent, stoplijst + één begrensde interactie-sweep, TF-verdict-dashboard) + batch-routekaart P0–P4 + kill-switches + 3 open user-besluiten.
- **23-12 · P0-batch uitgevoerd (geen deploy):** (1) `build_gate.py` — één pre-deploy-poort, 5 stappen (stamp-check, node --check worker, blob-md5==src, qa_sim1 met playwright, qa_state), versies/paden van disk; eerste run 20:48 UTC **PASS** 5/5. (2) g3 DVOL-400 **fixed**: resolution=1D + start/end_timestamp → 5 balken opgehaald, 1 nieuw, totaal 2101 (was HTTP 400). (3) `calbat.py` kalender-battery over 15m/1h/4h/1d (bracket-assign fix, BH-FDR per TF-familie, sign-OOS 70/30): FDR-pass 51/17/6/1 cellen maar **alle OOS-netten negatief** (−0,1 tot −62 bps) → kalender dood als zelfstandig lid; counter-uitspraak B empirisch bevestigd (CALBAT_results.json). (4) `shadow_settle.py` settlement per regime-bucket voor MON_G4_15m_takerLO: full_oos HOUDT n=168 acc 75% lo 0,679 net +22bps; bear/low (0,773) en bull/low (0,684) HOUDT, high-buckets TE-DUN, **geen kills**; live-venster n=0 (settlement loopt, monitor herroepbaar) (SHADOW_SETTLE_results.json).
- **26-12 · v0.127 (batch B-S1/S2/S4 — fluisterlaag-diversiteit)**: (1) front-feiten naar worker: /api/context-ppush → ORCA_LATEST.snap.facts, brainFacts krijgt FRONT-feiten (≤8) + brainFiller-4U-vangnet gebruikt browser-feiten; (2) feiten-quota: FL._fhist markeert gebruikte feitenfamilies met 3-generaties-vermoeidheid + valfallback — QA ving ontbrekende schrijf-kant (RSI zat in 6/9 pols-zinnen, nu ≤5/9); (3) 7 nieuwe feitenfamilies (chg5, ETF-stroom, sessie-volatiliteit, funding-extreem, CCI, patroon-staart, volume-ratio) + S2B-verbandenband (beschikbaarheids-poort) + GJIJ jij-bank (4 richtingen, vervangt TGT bij vuur) + angle-hints; (4) worker: arc 1100→1600, cone 1300→1800, facts 900→1250. QA: qa_sim1 hard_pass, _qa_v0127_visual LOCAL+LIVE PASS, stamp --check CLEAN. Deploy: eerste poges vals-DRIFT door /health-edge-cache (title was al v0.127) → auto-rollback; re-deploy na 90s settle SUCCESS (les batch-8 #2 bevestigt). Bekende polish (bestond al): chip-ruimte om slot-waarden (“( 15)”) + lowercase na punt in echo. Version ID 6d4400a7-278d-4221-a5df-5a9b8156078b.

### v0.128 (26-12) — audit-fixes + fluisterlaag-taalpoets
- **F1:** /api/metrics heeft nu `live:{nDone,n68,c68}` (== byEngine-som, altijd consistent) + `calTs` i.p.v. de dubzinnige top-level n68/c68 die 0 leek terwijl byEngine 4 toonde. Live geverifieerd.
- **F2:** /api/gbm was POST-only (v0.90 batch-GBM) — GET gaf "onbekend-endpoint". Nu GET = observatie van de huidige gbm4h-state. Live: 200 + state.
- **Front-taal:** lintTxt kapitaliseert nu na een punt ("…3 dn. het…" → "Het") + haakjes-spaties ("( 15)"/"15 ,") weg; echo-bankfacten worden als eigen zin `cap()` i.p.v. `lcWord()`; zinnengenerator-fout "tien-daarrencijfer" → "tien-daagse cijfer".
- **Deploy-les:** QA-poort draait via sys.executable → deployen moet met `.venv-qa\Scripts\python.exe` + `PLAYWRIGHT_BROWSERS_PATH=<project>\ms-playwright`; systeem-python gaf ModuleNotFoundError → vals-rollback (v0.128 herdeployed, QA-GATE PASS).
- **Stamp:** bump-to 0.128 + fixture-copy + sync-docs (--live én --built!) → --check CLEAN.
- **Open (batch B rest):** modelkeuze llama vs mistral data-gestuurd (A/B draait al, brainstats), corpus-frequentie (~11,7u) bevestigen als intentie, chips-Budget soft-target monitor.
