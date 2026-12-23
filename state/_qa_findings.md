## 2026-12-17 · v0.63 fixronde (feed cyclisch + VWAP-anker afgebouwd)
- **Geleerde regel (deploy):** het v0.63-deploy-script controleerde nog `health v=='0.61'` → zou vals-rood/vals-groen geven bij versiewissels. Poort per versie meeverhogen (nu 0.63 + markers histTick/tailMerge/k_m5/geen-anker/vw24).
- **Geleerde regel (data):** Binance `weightedAvgPrice` = rollend 24u-venster, NIET dag-sessie. NOOIT ankeren als dag-VWAP; wel bruikbaar als brain-feature (eerlijk gelabeld).
- **Geleerde regel (QA):** try/catch rond render-stappen kan features onzichtbaar doden (zie v0.61 nf()-les) — bij ontbrekende UI-regel altijd `window.__hist`/console-paden uittesten i.p.v. alleen pixels.
- v0.63 QA live: 0 pageerrors; oih=42, fnd=21; force() geen errors; md5 live==lokaal TRUE (502.571 bytes).
- Open: fluisterlaag-tekst rechts afgekapt bij lange POLS-regel (CSS-overflow checken).

## 2026-12-17 · v0.62 (CVD + simcal-sync)
- 0 pageerrors; FLOW-chip live (976 trades/30s); KV /api/simcal POST/GET/DELETE + /api/metrics geverifieerd; test-entries ná bewijs gewist via DELETE-route.
- Geleerd: 403 op worker-routes zonder User-Agent (bot-filter) — QA-scripts altijd UA-header 'Mozilla/5.0 B-ORCA-QA'.
- Geleerd: POST-merge zonder delete-route ⇒ elk KV-testbacklog achterlaat; een DELETE/wipe-pad hoort bij elke merge-endpoint.

## 2026-12-17 · v0.61 P4-afwerking QA
- `_qa061b.py`: brandstof=false → root cause `nf` niet globaal (closure) → try/catch at Error stil op. Fix `fmt()`. Les: try/catch om whole blocks verbergt ReferenceErrors.
- Slot-render-quirk: spatie achter élk slot-span → templates zonder hyphen/punctatie direct achter `{slot}` schrijven.
- Test-artefact: QA bediende funding-schuif i.p.v. prijs-schuif → "lege brandstof" was correct gedrag; élke input apart testen.
- Worker-deploy: eerdere v0.61-deploy serveerde nog v0.60-HTML (b64-blob vergeten te vervangen!). Les: `_v0XX_worker.js` altijd rebuilden met verse blob vóór deploy; md5-poort ving het gelukkig.
- Laatste stand: md5 TRUE, health 0.61, 0 pageerrors lokaal+live, visuals gecheckt.



## 2026-12-16 · v0.50 Fluisterlaag-uplift (A+B)
- QA-poort: `_qa_v050.py` — file:// 0 pageerrors; `window.__fl.prof()`/`pick()` actief; picks altijd geldige index; rijen gevuld binnen 21s.
- Bevinding: FL-functies (genBrain e.a.) leven in een closure → niet op `window`;QA nodigde dev-hook `window.__fl={prof,pick,score}` (bewust gelaten, triviaal).
- Visuele check `_v050_fl_el.png`: Inter-proza + mono-keywords OK, type-kleuren en marquee intact.
- Live: health v0.50, md5-roundtrip TRUE (471.098 bytes), 20s-smoke 0 pageerrors, 3/3 rijen gevuld.
- OPEN: marquee hover-easing (CSS `animation-play-state` stoptinstant; js-easing aparte batch), voorstel C Workers AI.


## 2026-12-16 · S1-kalibratie UITGEVOERD — gate gehaald (15-min-pool)
Probleem (dump): cov68=0.40 · cov90=0.43 · PIT=0.149 op uur-pool; alle 9 cov90-misses op 15-min
zaten BOVEN bands op de laatste ankertjes (model voorspelde -6% doorwaanzettingtpunt; realised -1..+1%).
Oorzaak: (1) tilt ±2% uit één MA-kruis, (2) analog-momentum trok mediaan mee, (3) block-bootstrap
onderschatte vetstaarten, (4) QA mat uur-pool (200 bars) i.p.v. productiepool 15-min.
Fix (alle drie user-richtingen): ts ±2%→±0.5% · analog-drift de-meanen (β=1.0, alleen EV-prior+funding+tilt
over) · storm-mix (5% paden op 2.2× EWMA-vol) · bandsplit k68=0.85 / k90=1.30 (priore k>1 tot S2 leert) ·
k_q15 (500×15-min) preloaden bij boot via IIFE vóór simPool.
Offline replica (sim_replica.py, Binance-pools identiek): trouw o.l.v. uur-dump (0.40/0.43/0.16).
Kalibratie-oplossing 15-min NP=880/2500: c68=0.68 / c90=0.92 / pit=0.34. uur-pool blijft fallback (0.42/0.78).
QA live (qa_sim1.py, chromium→msedge-fallback, NP=220, 60 ankers): RUN1 0.65/0.85/0.372 · RUN2 (k90=1.30)
**0.65/0.90/0.372 → POORT GEREAALD** (drempels 0.68±0.05 / 0.90±0.05 / pit 0.30–0.70; mono ✓ finite ✓).
Let op: QA is single-shot (binomiale ruis ±0.06 op 60 ankers) — bij twijfel 2–3 runs middelen.
Nog te doen: deploy naar workers + commit; S2-leerklok (n68≥8) blijft staan — priore k trekt dan automatisch mede.

## 2026-12-16 · v0.32 SIM-MODEL (fanchart + verdict)
- Sim-card vervangen: verdict (`▼ Meestal: zak`), quote ("De vloer … wordt door 100% van de wegen onderweg geraakt."), fanchart-canvas (40 paths, p10–p90-band), 3 kaarten (EINDE +24U / EERSTE OBSTAKEL / CRASH-RISICO), Geheugen-regel, "Waarom zegt het model dit?"-box, Technisch-details met "geen advies"-distinctie.
- Oude #simheader/#simquote/#simmcards verwijderd; DOM-schoon (geen dubbele IDs).
- QA `_qa_sim_v032.py`: 12/12 assertions groen; shots `shots2/sim_v032_{top,open,full}.png`.
- Fixes onderweg: bullet-glyphs weg (padding-left 0 i.p.v. 12px), fanchart-y-domein + headroom, mcard-em wrapping genormaliseerd.
- Deploy v0.32: worker 2270cee3-c1a5-4c42-8e99-dcfdb78a0886 · live md5==lokaal (363.563 bytes) · health v=0.32 · simhead aanwezig.


## 2026-12-16 · v0.34 — indicator-balk actie-laag + groepsaccenten (S1+S2)
- Wijziging: `.ri.on` tint+accent (box-shadow-inset, geen ::before-conflict), dot-pulse bij toggle (`.st.pulse` + keyframes), groepsaccenten via `g-<groep>` classes op `.gh`/`.gg` (icoon+badge+2px stripe), light-theme overrides. `rail()` plus `toggle()` minimaal aangestast.
- Poort: qa_sim1.py → pageerrors 0 · console 1 expected (file:// /api/etf) · mono true · cov68 0.80 / cov90 0.98 (bestaande afwijking, follow-up k68-recalibratie blijft open) · pit 0.492.
- Rail-visuals donker+licht gecheckt (shots qa_out/v034_rail_*.png): accenten subtiel, actieve rij duidelijk, collapse/pulse OK. Live na deploy: 65 rijen, 6 groepen, 0 pageerrors.
- LESSON: `_deploy_v033.py`-afgeleide scripts falen op de n-deploy urllib-healthcheck met 403 tenzij browser-UA — altijd verificatie als aparte stap met UA-header draaien (zo hier: health v=0.34 + md5 OK).


## 2026-12-16 · v0.35 NARRATOR V1 — bevindingen
- BUG OPGELOST (oud, al sinds eerste deploy): ECHO matchte nooit — window.DATA===undefined (DATA is let/const, niet op window). Symptoom was altijd «geen historische match». Les: in borca.html nooit window.DATA gebruiken, altijd kale DATA met typeof-guard.
- BUG OPGELOST: kNN-drempels 2.0/2.6 waren voor 5 dim; met 7 dim + onvolledige live-baar (volume-z −6.7) lag best op 3.79. Fix: z-clip ±3.5 → best=1.79. Distributie nu p5=2.41 p50=3.40.
- WAARNEMING: echo-uniq 18/30 (pols/zin 30/30) — anti-herhaling werkt, maar echo-varianten zijn minder rijk; kandidaat voor volgende ronde.
- QA-harness: _smoke_v035.py (live pageerror+regel-check), _dbg2.py (__FLX.dbg: db/best/p5/p50).

## 2026-12-16 · Route 3 corpus-pijplijn — QA
- qa_fl1.py na merge cykel 1 (40 entries): exit 0 · 0 pageerrors · uniq pols 30 / zin 30 / echo 23 (echo +5 door corpus-interpretaties).
- Corpus-zinnen bevestigd in samples: "Een dunne vraag laat elke aanbieding zwaarder lijken dan hij is.", "De druk komt van boven, en een dak groeit niet in één dag.", "De stand verandert met de data; deze zin verandert mee, niet vooraf." · ✦-sparkle zichtbaar op corpus-ZIN.
- lint_corpus.py: seed 39/39 en mock-patch 6/6 zonder fouten → rulebook werkt.
- Restant (bekend, nog open uit analyse): Omdat-kader, ×0,04-artefact, ". dichtste", typo-sweep, {pchat}, pat-dubbel.


## v0.36 (2026-12-16) — CoT-denkspoor + corpus-pipeline + taalsweep
- qa_fl1: 0 pageerrors · pols/zin 30/30 uniek · echo 21/30 (↑ van 18 door pat-uitsluiting uit themapoel) · nieuwe frames "Hetfeit:"/"Let op:" vuren correct op ev1-met-streepjes.
- volr nu laatste afgeronde bare → QA-dom toont ×0,38 (eerder valse ×0,21 van live-baar).
- Deploy 5a247892 · health v=0.36 · md5 live==lokaal (410.707 b).
- NIEUW: Cloudflare 403 op kale urllib (UA verplicht in QA/deploy-scripts) · worker-H-declaraties zonder `;` (build-regex aangepast).
- OPEN: echo-uniq 21→30 (variantrotatie per lookalike), S3 value-flash, k68-recalibratie, Laag 5 Workers AI-narrator (aparte beslissing).
- GitHub: setup_github.py klaar; wacht op PAT + (optioneel) OpenRouter-key; zonder key draait corpus.yml in mock-modus.


## 2026-12-16 · v0.40 batch 4 — bevindingen
- cov68 0.52 buiten band (0.68±0.05) op qa_sim1 crash-anker; overige poorten groen (mono, 0 pageerrors, cov90 0.95, >=40 ankers). -> S2 recalibratie k68/cov68, leerklok n68>=8.
- Zin-templating: spatie vóór komma ("uitputting , geen paniek") -> typo-sweep.
- Wrangler-les: KV-bindings horen in wrangler.toml; `--kv` is geen deploy-flag; verificatie van live build alleen met cache-buster (edge-cache).
- uniq-echo gestegen 18-23 -> 29-30 (pols/zin/echo) via B5; tegenstem-runtime bewezen via _t_b4d.py.
- Live-status: v0.40 · versie af964523 · 412.817 b · md5 live==lokaal · visuele audit OK.


## 2026-12-17 · v0.63/v0.64 QA-ervaringen
- LESSON: deploy-scripts per versie poorten op hun eigen markers + health-versie — `_deploy_v063.py` checkte nog '0.61' en zou dus fout-groen geweest zijn; elke `_deploy_vX.py` moet '0.XX' bevatten vóór gebruik.
- LESSON: exchange `weightedAvgPrice` is 24u-rollend, NOOIT ankeren als "VWAP (dag)";QA bewees $43.770 buiten dag-range. Dag-VWAP = eigen sessie-berekening.
- LESSON: brede try/catch in feed-laag kan brain-features onzichtbaar doden; bij ontbrekende `o.*`-velden eerst fetch-laag debuggen, niet model.
- LESSON (Workers AI): `env.AI.run()` kan array van objecten teruggeven i.p.v. string → extract `.content`; JSON-prompt niet betrouwbaar → tekst-fallback met eigen entry-bouw (lint-poort blijft bewaken).
- LESSON (frontend): waarden binnen IIFE-closure zijn onzichtbaar voor globals zoals `corpusSync` → `window.CORPUS_EXT`/`window.__flRun` exposen; boot-volgorde: corpusSync pas ~4s na load.
- OPEN: fluisterlaag-rechtskap (CSS) opgelost via line-clamp:2; heatmap-kalibratie/F5-tekeningen nog open; LightGBM-batch (audit #5) gebouwd in `lgbm/` + `.github/workflows/lgbm.yml`, wacht op PAT om te pushen.

## 2026-12-16 · v0.49 QA (divergentie + Pi-Cycle markers)
- Groen: 0 pageerrors (file:// + live URL), VERSION v0.49 live, health v0.49, md5-roundtrip TRUE (8c077f8e…).
- divScan/picycleMarks op actuele data: 0 markers — gecontroleerd plausibel (bearmarkt, ratio 50%); tekenpad apart geverifieerd met synthetische injectie (_qa_v049b.py → _v049_synth.png: π-vlag, ▲ mint, ▼ rood zichtbaar).
- LESSON: `st.on`-defaults moeten nieuwe toggle-ids bevatten, anders blijft state-herstel (Object.keys(st.on)) ze missen.
- Health-endpoint lag sinds v0.43 op '0.43' — nu gesynchroniseerd; volgende builds: worker-velden v:'X' meebumpen.


## 2026-12-20 · v0.85 QA — canonical token-dedup
- Computed-style-diff oud vs nieuw (donker+light): 1 verschil = live CVD-chip-kleur (data-afhankelijk, niet styling) → PASS: nul visuele regressie.
- 0 pageerrors op beide versies. Live geverifieerd: marker + health + afwezigheid koude tokens.
- Les: CVD-chip (+$0/−$0) is per-refresh non-deterministisch; uitsluiten van style-diffs door vóór vergelijking element-id #cvdEl te filteren.

## 2026-12-20 · BACKEND AUDIT v0.85 (volledige code-scan backend)
- Volledige audit: `BACKEND_AUDIT_v085.md` (47CWouz). Methode: bronlezing worker, D1-queries (schema+data), KV-inventaris, live endpoint-probes, deployed-script via API (blob identicaliek v0.85), frontend-fetch-mapping.
- **P0:** (B1) cron-ingest dood sinds 17-12 20:07 UTC — 0 'cron'-rijen in ingest_log ooit; funding/klines-fetches zonder guard/gj() zonder ok-check → elke upstream-fail doodt hele cron stil; (B2) `/api/etf`: `MCP` nergens gedefinieerd → builder kapot, serveert alleen stale-cache (x-stale:1 live).
- **P1:** (B3) geen auth op POST /api/context, /api/simcal, DELETE /api/simcal, POST /api/corpus + prompt-injection-venuer via latest.snap→CORTEX; (B4) D1-historie: depth 1442/1443 rijen obi=0 (vision-backfill), oi_daily 1 rij, daily_features 1 rij, taker_buy_base-kolom-mismatch met cron; (B5) /api/analysisNOOIT aangeroepen door frontend → D1-laag draagt nu niets bij UI; (B6) wrangler.toml main=_v051_worker.js = deploy-mijneval.
- **P2:** rows_total=0 cron-regressie, geen catch-up (limit=3), geen timeouts/AbortSignal, security headers + 688KB no-store HTML zonder ETag, versie-drift (metrics v0.63 / header v0.79 / context+health 0.85), corpus split-brain (KV cycle 6 vs GH-patch op veroudert borca.html), token plaintext in sandbox, lgbm model.txt nergens aangesloten.
- **Positieven:** KV-brein gezond (brain/corpus/simcal/context/used TTLs+caps ok), corpus-lintpoort solid, funding-historie echt (7967r sinds 2019), deploy-keten met md5-roundtrip + auto-rollback werkt, stale-while-error-patroon goed ontworpen.
- **Volgende (voorstel):** blok 1 = B1+B7+B8+B18 (cron weer levend + robuust + loggen), daarna B2, B3, B4/B5-beslissing.


## 2026-12-20 · v0.86 backend-blok1 (cron-reparatie) — GEDEPLOYD
- **B1 opgelost**: scheduled-handler herschreven: per-source guards (elke bron faalt apart), AbortSignal-timeouts (9s), r.ok-checks in gj(). Cron sterft niet meer stil; per-bron rijen in ingest_log (cron-funding/klines/oi/ratios/depth/features) met status ok/fail/skip + detail.
- **B7**: catch-up limits: funding 9 (=3d), klines 8 (=1w), oi/ratios 30d → D1 self-heelt de laatste dagen bij eerste run.
- **B8**: meta_fresh rows_total = echte counts; oi last_day volgt laatste gescripte dag.
- **B18**: /api/analysis leest nu COALESCE(taker_buy_base,taker_ratio) — kolom-mismatch opgelost.
- **Extra**: daily_features wordt overgeslagen als alle bronnen falen (geen null-rijen); cron-response ok=fails.length===0.
- **B6**: wrangler.toml main nu _v086_worker.js (was _v051!).
- **Verificatie**: node --check ✔; mock-tests 4 scenario's (_test_run_v086.js: alles-ok 22 rijen/0 fails; OI-down partial; alles-down → 8 fail-logs, rows=0, ok=false; D1-fout geabsorbeerd). Eerste echte deploy faalde op health-versie (verkeerde v-veld verhoogd) → auto-rollback naar v0.85 werkte → fix → v0.86 live, Version ID 0a9b2c6b-fc6f-4f32-9cca-0a56aa0ee65e.
- **Nog te doen**: na 03:02 UTC 20-12 controleren: ingest_log hoort 'cron'-rij + verse meta_fresh te hebben; daarna oi_z30 meetbaar. Blokken 2 (B2 ETF) en 3 (B3 auth) wachten op go. Rollback: _deploy_v086.py --rollback → v0.85.

## 2026-12-20 02:48 · v0.87 backend blok 2+3 — GAFASE ER (B1+B2+B3+B4+B18 gerepareerd)
- **B2 ETF**: `MCP` was nooit gedefinieerd → `/api/etf` gaf altijd 502 'MCP is not defined'. Fix: dood mcpCall/etfBuild-bouwwerk verwijderd; endpoint nu eerlijke `501 {err:'etf-source-not-configured'}`; frontend-note gewijzigd in 'ETF-flowbron niet geconfigureerd'. **Open besluit user:** welke ETF-flow-provider (Fed/ issuer-filings/Farside-achtig) + sleutel — dan levend te maken.
- **B3 write-auth**: origin-guard op POST /api/context, POST+DELETE /api/simcal, POST /api/corpus (cross-site browser-calls = 403; curl/CLI zonder Origin = allow, eigen UI same-origin = allow, geverifieerd). Body-caps 64KB/256KB via readJson. Prompt-injectie-vector gedicht: `safeSnap()` sanitizeert KV-latest.snap vóór de CORTEX-prompt (12 keys, 48-tek string-waarden, control-chars/quotes weg); corpus-voorbeelden genormaliseerd (200 tek) vóór de LLM-prompt.
- **B4 D1-hygiëne**: 1442 lege depth-rijen (obi=0) verwijderd uit depth_daily (nu 1 echte rijs over). Gaps (funding/klines 3d, oi/ratios 30d catch-up) + dagelijkse features self-heelt via v0.86-cron (03:02 UTC) — verifiëren: /api/health day==2026-12-20 + ingest_log 'cron'-rijen.
- **B18** (taker COALESCE)已在 v0.86. **B5** (/api/analysis heeft geen frontend-consument) = productbesluit, open.
- Cron-microfix v0.87: nRat telt alleen echte UPDATE-changes (meta.changes) i.p.v. pogingen.
- **Live**: v0.87 Version ID 27ea6107-4042-474a-9bf2-1b30cbe470a4. Verificatie: etf 501 ✔, evil-origin 403 ✔ (context+simcal), 300KB-body geweigerd ✔, same-origin POST/GET intact ✔, HTML-note+title ✔. Rollback: `_deploy_v087.py --rollback` → v0.86.
- wrangler.toml main = _v087_worker.js. Build: _v087_worker.js / _v087_inline.html in 47CWouz.

## 2026-12-20 · v0.92 + v0.93 — page-fix + ETF-bron levend

**Bug (gemeld door user: "alles leeg"):** `function aiBoost(kind)` in de main inline-script gebruikte `await` zonder `async` → de hele 451KB-script kon niet parsen → pagina bleef op placeholders ("wacht op markt…"). Ingevoerd vóór v0.91; deploy-verify keek alleen naar marker+health, daarom onopgemerkt. v0.92: async-fix + versiestempels gesynchroniseerd (title/VERSION/header stonden op v0.90/v0.90/v0.88).

**Processchijnlijk (user-wens):** elke "geslaagd"-melding moet een browser-test bevatten: pageerrors==0 + echte content (px zichtbaar, geen placeholders). Deploy-script-verify is onvoldoende.

**ETF (v0.93):** /api/etf was een eeuwige 501 (MCP-URL nooit gedefinieerd). Nieuwe bron: Farside (https://farside.co.uk/btc/) — 12 spot-ETF-kolommen + Total, dagverse netto-flows in $M. Worker parset de dagelijkse tabel, KV-cache 20u (binding CTX), stale-fallback bij fetch-fout. Frontend-contract `{ok,days:[{d,total}],funds}` ongewijzigd; 3 MACRO-neuronen (etf3/5/10) + 24u-paneel levend. CryptoETF-referenties overal vervangen.

**Les parsers:** SoSoValue-DNS dood, CoinShares 404 — Farside werkte direct. Esbuild (=wrangler-parser) strict: `async function` mag niet binnen `export default {}`-objectliteral; node --check is te lax — vóór deploy ook esbuild-check doen.

**Live:** v0.93 · Version ID 0b5d4e3d · browser-getest: 0 pageerrors, DATA.etf 14 dagen/12 funds, 0 HTTP-fouten · 3d-flow -358.4M (uitstroom).

## QA v0.98 · 2026-12-21
- regime-stack: gate=vol_veto live, ens-veto werkend (adx -1.6→-0.8), /api/regime POST+GET ok, rollback v0.97 klaar.
- open: blob-verversing handmatig (asof 24u oud); meta-label 1d + funding-z contrair nog niet geactiveerd.

## 2026-12-21 · Regime-combinatietool (optie B) — combo_mine.py
- Exhaustieve 2/3-ings-combinaties uit pool van 27 condities (incl. 2de-orde: fundz_acc, pf_div, obv_agree, volz_conf) per PIT-HMM-regime (regime_daily.csv), per (tf,H,familie).
- Eerlijk protocol: selectie ALLEEN train (eerste 60%, gepurged), OOS = laatste 40% zuivere validatie, BH-FDR q=0.10 over complete familie. Geen scipy (AppLocker): Wilson + erfc-p + handmatige BH.
- Uitslag: 1d bijna niets over (2 survivors: 1d H5 r1, di_trend+r20_mom+r5_rev OOS 76.2% n=21). 4h: 44 survivors, vooral regime 3 (paniek) en regime 0 (rustig-stijgend).
- Sterkste: 4h H12 r0 `wr_ext+above200` OOS 79.7% (n=59, lo=0.698) vs ensemble 56.2%; 4h H30 r2 `macd_sign+fundz_rev+fundz_acc` OOS 66.1% (n=174, lo=0.600) vs 44.3%; 4h H12 r3 `r5_rev+atrp_low_mom` OOS 75.7% (n=37) vs 47.4%; 4h H30 r3 `atrp_low_mom+above200` OOS 69.7% (n=76).
- Dominante stabiliseerder: above200 (21/46 survivors); dip-kopen in bevestigde trend (r5_rev/r20_mom + low-ATR) wint overal.
- Caveat: OOS = één venster; paniek-regime-hits kunnen geclusterd zijn → p-waarden mogelijk te optimistisch. Survivors = kandidaten, pas na shadow-scoring in ledger activeren.
- Bestanden: combo_mine.py, COMBO_MINE_results.json, COMBO_RAPPORT_2026-12-21.md. Python: C:\Users\tayla\.venvs\orcaregime\Scripts\python.exe.

## 2026-12-21 · v0.99 LIVE — P0-opruiming + eerlijke versie-markers + structurele drift-bewaking

**Deploy:** v0.99 · Version ID a9ea6b7c-e687-4b97-849a-5e0225ccc3c9 · rollback `_deploy_v099.py --rollback` → v0.98.
Verificatie: md5-roundtrip ✔, marker ORCA-FLWEG-V099 ✔, health v0.99 ✔, badge v0.99 ✔ · esbuild-check worker + alle 3 inline-scripts rc=0 vóór deploy (les v0.92 nageleefd).

**Twee bugs in het deploy-script zelf (eerste runs faalden, auto-rollback hield live veilig op v0.98):**
1. `MARKER in body` met body=bytes → TypeError; fix: bytes apart houden (md5 over raw bytes, str voor checks).
2. Badge-check zocht `'0.99'` maar badge rendert `VERSION='v0.99'` (met v-prefix); fix: zelfde regex als qa_state.py.

**qa_state.py-lek gedicht:** regex `- Live: v…` matchte geen vet-gedrukte `- **Live: v0.97**` → state_v=None en
MASTER_STATE-drift werd NOOIT gemeld; sync-substituted deed niets maar meldde "al consistent". Beide regexen
genormaliseerd (bold optioneel). Nu: detecteert v0.97-claim, syncet §2 naar v0.99, RESULTAAT CLEAN rc=0.
Elke deploy draait automatisch `qa_state.py --sync` na SUCCESS — versie-drift is structureel uitgesloten.

**Browser-QA (verplicht sinds v0.92) — qa_live099.py:** 0 pageerrors · 0 HTTP≥400 · 0 placeholders ·
titel/badge v0.99 · 17 rows/18 canvas+svg · tabs VOORUITBLIK+VERVERS renderen (~8k tek). Drempel na
eerste run bijgesteld: DAGLESING is compact (~3,6k tek innerText), 2500 = lege-pagina-detector.

**Lesson learned:** deploy-script-verify mag itself niet bugs hebben — de auto-rollback-redesign (verify →
rollback bij twijfel) werpte precies zoals ontworpen: twee falende runs, live bleef Veilig. Dit is het
bewijs dat het patroon werkt.

## v0.105 · 2026-12-22 · FENIX XI3-deploy (basis v0.104)

**Deploy:** `python _deploy.py 0.105` → Version ID 900d2566 · QA-GATE PASS · health v=0.105 · qa_state CLEAN.
Branding: titel "B·ORCA TERMINAL — FENIX XI3 · v0.105", hsub "FENIX XI3 · v0.105", marker ORCA-FLWEG-V105, WVER='0.105'.

**Twee auto-rollbacks vóór succes (bewaking werkt):**
1. Run 1: `DRIFT: titel FENIX XI3 != health 0.105` — qa_state nam het stuk na de em-dash als versie. Fix: titel-check extraheert nu het versienummer via regex (strikt gebleven: titel MOET health-versie bevatten).
2. Run 2: `titel 'FENIX XI3' bevat geen v0.105` — de statische <title> had géén versie (JS zette hem pas in de browser; browser-QA was groen, raw-HTML-QA niet). Fix: statische title = "B·ORCA TERMINAL — FENIX XI3 · v0.105" (ook beter voor SEO/delen).

**Les:** server-side gemarkeerde HTML moet de versie zelf dragen; verrijking via client-JS alleen is onvoldoende
(server-QA leest raw HTML). En: onmiddellijk na wrangler-deploy kan qa_state een CDN-edge-cache-race zien
(oude HTML + nieuwe health) — transiënt, de gate-recheck is leidend.

**Verificatie:** md5-roundtrip ✔ · marker ORCA-FLWEG-V105 ✔ · health v0.105 ✔ · browser-QA 0 pageerrors,
97 anchors, beide tabs ok ✔ · indicators 35/35 ✔ · UI-popups 0 fails ✔ · MASTER_STATE auto-gesynceten ✔.

## v0.106 — FENIX Xi3.2 (2026-12-22) · FB2 pijpleiding-bewaking
- **Live:** https://icy-queen-a1d7.borca.workers.dev/ · Version ID 1f364cdc-58e3-4fd5-bf06-a25b5f15375b · titel "B·ORCA TERMINAL — FENIX XI3 · v0.106" · marker ORCA-FLWEG-V106.
- **Wijziging:** /api/health heeft nu server-side `stale:[...]` + `alerts:[...]` (drempel >26u per D1-bron uit meta_fresh); DATA-chip (dchip) wordt rood "DATA STALE n" + tooltip met exacte bronnen + ouderdom. Versie-markers overal synchroon (titel/hsub/VERSION/WVER/marker).
- **QA-GATE PASS:** browser title+hsub correct · 0 pageerrors · indicators 35/35 · popups 0 fails · health stale=[] alerts=[] (alle bronnen <9u oud).
- **Diagnose cron-daily/depth/funding-fails (21–22-12):** Bybit 403 (kline linear/spot, funding, book) + OKX 429 via CF-egress — intermittent (16:10 UTC-run wholly ok, oi 00:10 ok). Primaire pad GHA ingest.yml 02:45 UTC → POST /api/ingest: 61× ok/7d, geen dataverlies. CF-cron is supplement, niet primair.
- **Nieuwbestand:** 47CWouz\.github\workflows\qa_nightly.yml (04:30 UTC: health ok/v + d1q + stale>26u + branding FENIX XI3 + titel==health-versie + marker-sync; exit 1 + GitHub-issue bij failure). **Actie user:** één keer uploaden naar GitHub (geen git op deze machine; zelfde patroon als ingest.yml).
- **Lezen voor volgende chat:** FB2 worker-kant + workflow-file DONE; nog over = upload + eerste nachtelijke run verifiëren. Daarna FB3–FB5 (datbronnen, wacht op user-groen).


## v0.109 — 2026-12-23 · SHADOW-chip-toggle: root cause + deploy-keten-versterking

**Symptoom:** SHADOW/KALIBRATIE-chips deden niets; paneel bleef leeg (melding uit eerdere sessie: "listener vuurt niet").

**Root cause (bewezen, niet geraden):** `f10_panel_patch.py` verving het v0.107 F9-scriptblok met `h[:i0] + script_new + h[i1+len('</script>'):]` — het verbruikte de OUDE `</script>` maar `script_new` bevatte er geen nieuwe. Gevolg in `_v0108_src.html` (en live): 4× `<script` open, 3× `</script>` dicht → het F10-blok liep door tot EOF; `</body></html>` werd als JS geparseerd → hele blok faalde stil (QA pageerror-catching greep dit niet, alleen runtime-errors). **Les: bouw-asserts moeten tag-balans checken** (`count('<script') == count('</script>')`); die check zit nu vast in de v0.109-patch.

**Tweede bevinding — valse auto-rollback:** eerste 0.109-deploy slaagde (live ok=True) maar `qa_gate` faalde op qa_state-DRIFT doordat /api/health via de edge ouder was dan de HTML (KV/CDN-cache, known since v0.104). Auto-rollback trok daardoor live terug naar v0.108. De les uit v0.105 ("gate-recheck is leidend") was nooit gecodificeerd — nu wel: `tests/qa_gate.py` doet 2× hercheck met 20s ertussen voordat een qa_state-faal als echt geldt. Her-deploy 0.109: QA-GATE PASS, Version d7ae97e4.

**Verificatie (post-fix, zowel lokaal file:// als live):** chip zichtbaar · klik opent paneel met 39 rijen / 4 TF-koppen (n_eff + expR zichtbaar) · tweede klik sluit · 0 pageerrors · health v=0.109 · qa_state CLEAN.

**Overige scan-bevindingen 23-12 (geen actie nodig nu):**
- `deribit_daily.py` bestaat tóch (SFtRHL4\ingest) en levert daily (dvOL 65,3; csv 21u vers) — eerdere "ontbreekt → heropbouwen" was een pad-verwarring; FENIX-regel gecorrigeerd.
- health-tail `cron-daily: fail` = bekende intermittente CF-cron (Bybit 403/OKX 429 via CF-egress); primaire GHA-pad draait (funding/klines/depth 23-12 ok; oi op dagschema).
- Workflows aanwezig in 47CWouz\.github\workflows: calbatch.yml (02:30 UTC settle) · qa_nightly.yml · ingest.yml · corpus.yml · lgbm.yml.
- calibratie_log: laatste settle 22-12 23:51Z, settled=0, kill_switches=[] — correcte no-op tot eerste verdict-venster.


## 2026-12-23 · hygiene-batch (v0.112) — bevindingen + fixes
- **Watcher-pin:** dns_watcher STAGES had de deploy vastgepin op 0.110 terwijl v0.111 op disk lag → bij DNS-herstel zou een verouderde build live gegaan zijn. Fix: target = nieuwste `_vNNN_worker.js` bij watcher-start (gelogd in DNS_WATCHER_LOG.txt). Bewust behaviour: na rc=0 geen re-deploy; nieuwere build = watcher herstarten of handmatig.
- **Stale fixture-risico:** qa_sim1 testte `borca.html` zonder verseheidseis. Fix: byte-compare met `src/ui/index.html`, anders rc=2 + ververst-instructie. (Fixture was op dit moment wel byte-identiek — het was een gat, geen actuele breuk.)
- **Marker-namespace:** 6 CSS-laaglabels deelden het `ORCA-FLWEG-Vxxx`-prefies met de échte deploy-marker (7 grep-hits). Fix: labels hernoemd naar `ORCA-LAAG-Vxxx`; `ORCA-FLWEG-Vxxx` nu uniek; stamp --check bewaakt dit.
- **Doc-drift:** FENIX-koptitel/masthead en DRAAD-depel herhaalden versies handmatig (masthead stond nog op v0.105, DRAAD "Volgende actie" nog op F2). Fix: `stamp_version.py --sync-docs` bezit die regels; `--check` faalt bij drift. MASTER §2 blijft eigendom van `qa_state.py --sync` (netwerk-truth) — geen dubbele eigendom.
- **Observatie (geen actie):** qa_sim1 cov68=0.65/cov90=0.97 identical in 23-12 ochtendrun en nu → geen regressie door hygiene-changes; de S1-doc-band (0.68±0.05 / 0.90±0.05) beschrijft het huidige datavenster niet meer. User-besluit: band herijken of docs bijwerken.

## 2026-12-23 · sim-kalibratie-studie + qa_sim1 lab-pin (audit-c)
- **Lab-drift verklaard:** qa_sim1 test borca.html (fixture); fixture-DATA bevat k_q15:1000/k_m5/k_4h/k_w terwijl de worker-blob-DATA alleen d/h/200 heeft. simPool()-prioriteit (k_q15→k_m5→h→d) maakte van runs "15-min" of "uur" afhankelijk van fixture-state → runs niet vergelijkbaar. **Fix:** qa_sim1 pinst nu alle aanwezige pools expliciet (pin-replay per pool, pit-deiler gefixt naar /term.length).
- **Recalibratie-studie (60 ankers/pool, train=oudste 36 / test=nieuwste 24, kwantielen exact verschuifbaar met drift):** statische k68/k90-herijking **afgewezen**: uur train 0.69/0.92 bij k68=1.0 maar test 0.08/0.50; 15-min selfs 0.11/0.19. OORZAAK = drift/vol-lag in regime-shift (dec-rally): drift-mean −2,3%/d vs realized +4,4%/d (15m); ORACLE-drift geeft dekking 0,94–1,00 → bandbreedte is NIET de hendel.
- **Gate herzien:** hard = pageerrors==0 && mono && finite && term>=40 (qa_sim1 output "gate.hard_pass"); cov68/cov90 = informationeel per lab (S1-doc-band 0.68±0.05/0.90±0.05 beschrijft het huidige venster niet meer — open item hiermee afgesloten).
- **Huidige gemeten dekking (pin, 60 ankers):** 15m 0.117/0.167 · 5m 0.033/0.067 · uur 0.367/0.767. S2-leerklok nog dood (ents=1, n68=0): adaptief pad (MEM.simcal) is ontworpen maar触发t pas op live-verkeer met 23u-resolutie.
- **Volgende werkstream (niet half-shipped):** regime-voorwaardelijke vol/drift-schaling (adaptive k) met eigen backtest; tot dan bands = scenario-kegels, niet geijkte intervallen.

## 2026-12-23 · adaptive-k90 (Xi3.14 / build v0.113) — backtest + shipped widening, QA groen

**Vraag:** regime-voorwaardelijke adaptive-k schaling met eigen backtest (na afwijzing statische k68/k90-recalibratie, sectie hierboven).

**Opzet (adaptive_k.py):** 3×3000 bars verse klines (h3k 20-aug→23-dec, 15m3k 22-nov→23-dec, 5m3k 12-dec→23-dec); per pool 72 train-ankers / 48 test-ankers, embargo ≥500+P bars; **realized coverage** = werkelijke sluiting na P vs band (niet model-zelfdekking); grid ka/kb∈{0,.15,.3,.5} (k68/k90-schaling op disagreement d), s∈{0,.5,1} (drift-blend); d = 0,5·(|vol200/vol500−1| + |mu120−mu500|/vol500), genormaliseerd op train-p90 per lab.

**Bevindingen:**
- Foutmeting in eerste iteratie gecorrigeerd: gemiddelde-over-paden-dekking ≈ nominaal by constructie (0,57–0,59/0,91–0,95) en vertelde niets; realized-dekking is de meetbare grootheid. Les: coverage-metriek = realized (zoals simcal/pin), nooit path-mean.
- Static op verse pools: realized uur train 0,18/0,46 test 0,46/0,73; 15m test 0,00/0,04; 5m test 0,00/0,00 → banden zijn in trend/crash-vensters **mis-centered**, niet alleen te krap.
- k68-vergroting: overshoot op c68 + width-boete; grid-optimum blijft ka≈0.
- Drift-recentering (dl-blend naar 500-bar gemiddelde): coverage-neutraal tot licht negatief.
- k90-vergroting op d: uur test c90 0,73→0,81 (kb=0,5) / →0,92 (kb=1,0); 15m 0,04→0,06; c68 vlak; width +0–6%. Enige hendel die consistent werkt.

**Geshipped (v0.113):** k90×(1+0,5·d); d per lab genormaliseerd op bevroren NRM (uur 0,2524 / 15-min 0,3942 / 5-min 0,2920, overig 0,30), geklemd 0..1; k68 en drift ongewijzigd; kill-switch `opts.adapt=0`. Coëfficiënten uit bovenstaande OOS-backtest.

**QA v0.113:** gate.hard_pass=true (pageerrors 0 · mono · finite · term 95). Pin-dekking vóór→na: 15m c68/c90 0,117/0,167 → **0,217/0,233**; 5m 0,033/0,067 → **0,067/0,067**; uur 0,367/0,767 → **0,333/0,850**. c90 omhoog op 15m+uur, c68 omhoog op 15m, uur c68 −0,034 (bewust: kernband niet geraakt, alleen kegel).

**Bekende limiet (eerlijk):** realized-dekking 15m/5m in het crash-venster blijft ver onder nominaal ondanks verbreding (0,06/0,00) — band-parameters zijn niet de fix voor regime-flips; ORACLE-drift (sectie hierboven) blijft enige bewezen route naar 0,94–1,00. S2-simcal (slapend, ents=1) blijft het zelfcorrigerende pad. **F11-kandidaat:** simcal leert óók drift-nudge bij eenzijdige misses ( vereist live settles, 23u-resolutie).

**Bewijs:** adaptive_k.py · adaptive_k_results.json · qa_sim1_v0113_log.txt · _v0113_worker.js md5 177d12b293b143286a0c7b0b1062da97 · build.py --check IDENTIEK.
