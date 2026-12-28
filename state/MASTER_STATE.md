# MASTER_STATE.md — B·ORCA · ENIGE BRON VAN WAARHEID
> **FENIX-aanvulling (2026-12-22): werkvorm/workflow/batches/changelog = `FENIX_XI3.md` ( lees dat EERSTE, dan dit ).**
> **Nieuwe chat? Lees dit bestand als eerste.** Hierin staan: identiteit+regels, infra/deploy-status,
> volledige research-status, wachtrij+beste opties, bestandsmap. Andere bestanden zijn detail of legacy.
> Werk dit bestand bij na elke afgeronde stap/batch (state leeft op disk, niet in de chat).
> Laatst bijgewerkt: 2026-12-21 · door: assistent

## §1 Identiteit & gouden regels
- Doel: accuratie per TF (15m/1h/4h/1d, long+short) verhogen via combinaties/regimes/patronen.
- Protocol bias-vrij: PIT, causale features, chronologische splits + purge, OOS-poort, multiple-testing (BH-FDR).
- Shadow-only: promotie naar live uitsluitend via strikte OOS-poort; geen promotion zonder expliciete user-go.
- Deploy-regels: md5-roundtrip, node --check op worker+inline scripts vóór deploy; per versie rollback-script;
  na elke deploy user vragen: behouden of terugrollen.
- Machine: RTX 2000 Ada 8GB · ~56GB RAM · build/deploy-map 47CWouz · llama-server Qwen4-35B-A3B (losse draad).

## §2 Infra / deploy-status _______________________________________________________________________________________________________________________________________________(checked 2026-12-27 15:33 UTC — qa_state.py; bron van waarheid = /api/health + live HTML)_______________________________________________________________________________________________________________________________________________
- **Live: v0.137** — geverifieerd 2026-12-27 15:33 UTC via /api/health + live HTML (qa_state.py). Canonical: https://icy-queen-a1d7.borca.workers.dev/ — NOOIT een version-URL bookmarken (bevroren snapshot = zombie-link).
- **v0.98 (regime-stack) + v0.99 (P0-opruiming, eerlijke versie-markers, automatische qa_state-sync) zijn LIVE**
  (2026-12-21, Version ID a9ea6b7c-e687-4b97-849a-5e0225ccc3c9). Rollback: `_deploy_v099.py --rollback` → v0.98.
- URL: https://icy-queen-a1d7.borca.workers.dev/ · build/deploy: 47CWouz (deploy-scripts v025→v099).
- UI-thema: warm riso-v069-blok is canonical; basis-:root koud-grijs is dode code (G1-rondje opgeruimd in v0.84).
- **QA-nachtlijk LIVE (2026-12-22):** `qa_nightly.yml` draait op github.com/orrregiorijnmond-creator/FENIX (04:30 UTC; health/stale/branding/titel==marker; rood → auto-issue). Eerste run GREEN v0.106. GitHub-uploads/verificaties vanaf nu autonoom via API (token in Windows Credential Manager, target `git:https://github.com`).

## §3 Research-status (volledig, incl. cijfers)
### Afgerond
1. **Golden formules** → GOLDEN_FORMULES_100.md (SFtRHL4): 102 formules/1000+ metingen.
   Edge zit in selectieve combinaties, niet gemiddelden. Dood: breakout-only intraday, pure momentum intraday, kalender, candles alleen.
2. **Regime/shift-benchmark** → regime_bench.py: hmm4 beste causele regime-label (83-bars segmenten, momentum-spread 3.97pp vs permute-null p99=2.02); hmm6 = snelle shift-radar (2u latency); BOCPD vuurt niet op 1u BTC; GMM4 verworpen.
3. **MINE10 deep mining** (mine10.py, compleet 2026-12-21 11:18, 0 errors): 4 TF × 3 H × 7 regimes, pool 90 condities/TF (indicators + wiskunde/ritme), grand-BH over 8264 combos.
   - **4342 kampioenen** (q<0.05, OOS≥60%, n≥40). Beste: 15m **97,6%** (n=42, hoog_vol: sma21>sma50 & funding-z>1.5 & ACF1>0.15) · 1h **98,0%** (n=50, stijgend: rsi14 40-60 & atrp laag & funding-z>1.5) · 4h **84,4%** (n=45, dalend: tb daalt 10 & taker-delta stijgt & |fz| stijgt) · 1d **0**.
   - Lookahead-check top-15: max −4,0pp bij 1-bar-vertraging → geen leakage.
   - Ritme/wiskunde: geen significante FFT-cyclus (p=1,0); uur-effect zwak (1d ochtend-UTC t≈1,8); PE×VR: geordend+trendend=continuatie (1d laag-PE/hoog-VR +0,5…+0,7%); Hurst H2+momentum beter dan H0 op 15m.
   - Cross-TF: 0 condities op ≥3 TF's, acc-correlatie 0,039 → elk TF eigen champions.
   - Extra poorten: geen +5pp lift (R5). Bestanden: MINE10_FINAL.md · MINE10_DIGEST.txt · MINE10_CHAMPS.json (top 60) · R1..R10*.json · _mine10_full.log.
4. **Stijl-eenwording UI** (G1, v0.84): fonts 25→7 maten, radii→3+pil, stray hex→tokens; rest semantisch/bewust.

5. **G1 divergentie-engine** (23-12-2026 · GMATRIX_WORKFLOW.md · g1_divergence.py): 588 cellen (7 indicators × 4 signaaltypes × 3 vol-gates × 4 TF's × H's) → 114 BH → 96 promo-rijp → **63 geverifieerd na lookahead-poort** (15m:43 · 1h:14 · 4h:6 · 1d:0). Top: 4h H30 RSI hid_bull highvol acc 78,4% (lag 84,3%, n=51, lo 0,677) · 4h H30 CMF reg_bull highvol 79,1% (n=43) · 4h H30 hist hid_bull 71,3% (n=115). 33/96 vielen af op 1-bar-lag-Δ≤-2pp. 1d = 0 promo-rijp (familie is intraday/swing). Bestanden: 47CWouz\G1_{results,candidates,candidates_verified}.json · G1_SUMMARY_2026-12-23.md. Promotie naar shadow-leder wacht op user-go.
6. **G2 cluster-merge + positionering** (23-12-2026 · g2_cluster_merge.py · G2_results.json): 63 cellen → 14 clusters, alle promo-rijp; 42 gate-survivors. 4h-top: CMF reg_bull 79,1% (n=43) + RSI/MACD hidden-bull-ensemble 69,5% (n=131). Beste positionering-poort: taker-ratio (15m reg_bear+taker_lo 75,0% n=168). Deribit-data nog nagenoeg leeg (1 regel) → G3-backfill. Promotie naar shadow-ledger wacht op user-go.

### Bezig / open
- **Validatie-poort (run 2026-12-21 12:09, validate_mine10.py):** poort v2 = sig-n≥25 & beide OOS-helften (n≥8) acc≥60%. **57/57 PASS** (3 uur_dag-champs overgeslagen: geen regime-mask). Output: VALIDATE_RESULTS.md.
  - Eerlijke beperkingen: OOS-dekt per TF maar ~1 kalenderjaar (2026) → half-split = 2 halfjaren, geen multi-jaars-stabiliteit; MINE10_CHAMPS.json bevat alleen 15m/1h (4h/1d-kampioenen niet geverifieerd); 15m hoog_vol heeft geen cross-regime-dekking (regime-specifiek by construction).
  - Conclusie: temporele stabiliteit ín OOS bevestigd (H1 0.89–0.96 / H2 0.94–1.00); de echte gate blijft verse/forward-data of rolling re-mine.
  - Les: poort v1 (≥3 jaar-buckets) was structureel ontoegankelijk bij deze data-lengte — bij volgende poorten dekking eerst checken.
- **Regime-gated ensemble (run 2026-12-21 12:1x, ensemble_mine10.py → ENSEMBLE_RESULTS.md):** stem van actieve championnen per TF×horizon, OOS:
  1h H24: acc 0.904 (≥1) → 0.945 (≥3 actief, 55 bars) · 1h H12: 0.854→0.876 · 15m H96: 0.881→0.910 (212 bars) · 15m H48: 0.902–0.918 · 15m H16: 0.877.
  Lift t.o.v. base loopt tot +0.89 (1h H24 ≥3). Dekking: ~1–7 signalen/week per TF×H.
  → Concreet accuratie-mechanisme voor UI: fluisterlaag alleen bij ≥2–3 championnen in current regime.
- Besluit user: v0.98 deployen? · basis-:root canonicaliseren naar riso (voltooiing G1)?

## §4 Wachtrij + beste 3 opties (stand 2026-12-21)
- **A · Validatie-poort (NU running,AANBEVELING):** jaar-stabiliteit + recent-window + cross-regime stress op top-60. Alleen survivors mogen shadow-ensemble in. Eerlijke gate, geen nieuwe data nodig.
- **B · Meta-labeling:** LightGBM-klasseerder per TF op champion-signalen + regime-features (hmm4) → precisie van selectie omhoog, dekking daalt eerlijk. Hangt aan A-survivors.
- **C · 1d-special:** 0 kampioenen op 1d → nieuwe pool (week-features, langere horizons, wekelijse regimes) of eerlijke conclusie "geen edge op 1d". Sluit de grootste gat (daily-laag blind).
- Volgorde: A (running) → B met survivors; C als parallelle research-draad.

## §5 Bestandsmap
- **SFtRHL4** (state-anchor): MASTER_STATE.md (dit bestand) · PROJECT.md · KAART.md · GOLDEN_FORMULES_100.md · _qa_findings.md · INDICatoren.md.
- **BORCA-researchmap** `C:\Users\tayla\Documents\Unsloth Studio\Projects\BORCA-ad59c78e\sandbox`: mine10.py · regime_bench.py · validate_mine10.py · acc_work\{15m,1h,4h,1d,funding,spot_taker}.csv · MINE10_* · R*.json · VALIDATE_RESULTS.md.
- **47CWouz**: _build_v0NN.py · _v0NN_src.html · _v0NN_worker.js · _deploy_v0NN.py (rollback-keten).
- Sessie-protocol: lees MASTER_STATE.md + PROJECT.md; werk MASTER bij na elke stap; lange runs = background + log; output altijd naar disk.

## §6 · G-matrix-stand 23-12-2026 (actualiseert de §4-wachtrij)
- G1✅ G2✅ G4✅ (8 STANDHOUDT / 6 MORSTIG) G5✅ (1/10 winnaar na kosten: taker_lo-cel, netto +22 bps) · G3-script✅ (wachtrij).
- Shadow-ledger 45 cellen; 1 promotiekandidaat (MON_G4_15m_takerLO, 2 weken settlement + kill-switch).
- Wachtrij (DNS-down 23-12): deploy v0.110 → g3_backfill → geheugen_sync; dns_watcher.py (47CWouz) automatiseert zodra netwerk terug is.
- UI blijft de laatste batch (user-regel) — dit is de backend-/datenlaag.
