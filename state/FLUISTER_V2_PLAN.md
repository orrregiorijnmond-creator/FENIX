# FLUISTERLAAG v2 — PLAN (besluit 2026-12-26: A → B → C)

Doel: van "mooie zinnen" naar **een on-air analyst die de gebruiker wijzer maakt**.
Principe: deterministische kern (getal → zinnen) + LLM als uitzondering, nooit als motor.
Geen fabrikant-cijfers: elke claim komt uit SH/DEFS/feiten en is na 72u verifieerbaar.

## Batch A1 — DE VERTALER (nu, frontend-only, geen worker-wijziging)
- **ctx() +4U-blok**: 4u-balken (DATA.k_4h of agg(1h,4)), trend (EMA9/21/55), RSI, Donchian, SMA50, 24u-chg. Memo 5 min.
- **TARGET-GRAMMATIC** (uit cel-logica, deterministisch):
  * `bestCell(tf,dir)` — beste SH-cel (PROMO>MONITOR, Direction-matching, n-gewogen).
  * `tgtCalc` — doel1 = dichtste weerstand (DH/s50/vw), doel2 = daarvandaan; verval = dichtste steun (DL/s50/vw);
    horizon uit cel-H of tf-standaard (4U: ~2 dagen); kans/n uit cel.
  * NIEUWE ZIN-BANK `TGT[1|-1|0]` — 3-5 zinnen per richting, alle met bestaande slots + nieuw {doel1}{doel2}{verval}{hz}{kans}{cel}{atr}.
  * ZIN krijgt 1 target-zin per run (75%) → elke zinnende zin heeft nu een prijs, horizon en verval.
- **MACRO-RAND**: `macroTxt(C)` uit mdX-slots (funding, F&G, ETF, OI, L/S) → 1 macro-zin in ZIN (45%) als er iets opvallends is.
- **4U-REGEL** (5de rij, eigen gekleurde stripe teal): `gen4u()` + `slots4u()` — eigen bank U4[1|-1|0], eigen meta (px · chg/24u · RSI), eigen feed-blok.
- **ARC** (narratieve staat + meetbare claims): `m.arc={cl:[],st:[]}` in MEM; doelen met horizon; `arcResolve` per run (72u-venster, doel/verval);
  chip `flarc` (4U-doelen h/n); POLS-opener "Eerder: doel $X — geraakt/naast gehouden." als herinnering (max 1×/claim).
- **LEESBAARHEID-LINT**: `lintTxt()` op alle gegenereerde tekst — witruimte-opruiming, max 1 em-dash per zin (de rest → komma), geen dubbele punten.
- **GRAFIEK-KOPPELING (v1)**: `⌖`-knop per rij → `flRefGo(brain)` scrollt+licht de bijbehorende indicator-rij in de rail op (M2D-map fact-code→DEFS-id). Volledige hover-links = batch C.
- **Acceptatie**: build v0.119 groen, QA 0 pageerrors, 4U-rij gevuld met getal+doel, lint geen '—'-regen, chip werkt, fref werkt, bestaande 4 lagen intact.

## Batch A2 — BACKEND SLIMMER & CLEANER (worker + build)
- `/api/perspective`: server-side 4H+macro-bundel (KV-cache 10 min) — front kan eropvallen als Binance geblokkeerd is (NU al probleem: 403).
- `/api/brain`-prompt: verrijkt met levels/doelen/cellen uit de front-snapshot (LLM krijgt getallen mee → geen vondst-zinnen meer).
- `/api/brain`-output: JSON-schema (zinnen + refs + target-velden) + lint-gate server-side (em-dash, lengte, slot-dekking).
- Worker-code opschonen: prompt-builders uit elkaar, dode code weg, foutpaden expliciet (geen stille {}-catches waar het telt).
- Build-pijplijn: build_views vóór build (cells-wijziging), stamp --check na deploy (les batch 7/8), health-cache-lag accepting (les batch 8).
- **Acceptatie**: perspective-bundel met echte 4H-data, prompt met levels, JSON-output gevalideerd, node --check groen, QA groen.
- **STATUS ✅ GEREALISEERD 26-12-2026 — v0.120 live, QA-GATE PASS:**
  * `/api/perspective` (worker): D1-dagbundel (px, EMA9/21/50, RSI14, ATR, 20-dband, trend, verse-dag-vlag) + funding + sterkste cellen per TF; KV-cache 10 min + 7-dagse stale-fallback (`stale:true`); expliciete err-paden.
  * Front-duw: `srvPush` stuurt 4U-bundel + doelen (tg: d1/d2/verval/horizon/cel/kans) mee via `/api/context` → KV `p4push` (sanitized: alleen getallen + korte strings, 7d). Live-roundtrip geverifieerd (`p4_fresh:true`).
  * Brain: prompt uit echte feiten (`brainFacts`) + server-side grounding-gate (`brainGate`: elk $/%-getal in de zin moet in feiten staan → anders afkeuren + front houdt vorige regel; cache-sleutel `brain2`). Prompt-builders als genoemde functies, dode `caches.default`-funding-pad weg.
  * 4U-vangnet: als Binance browser-blokkeert, vult het H4-blok zich uit `p4` (`src:'server'`).
  * Bewijs: build 1.050.345 B (node --check rc=0), deploy try1 ok (marker V120+WVER+md5-roundtrip), qa_gate PASS (35/35 indicators, 0 browser-errs), API-smoke (perspective 200 / context-push ok / p4 fresh / brain-regel door gate), visuele QA `_qa_v0120_visual.py` 0 pageerrors (qa_out/v0120_*.png), stamp --check CLEAN.
  * Caveats: (1) gefaseerde test (Binance geblokkeerd) vulde de 4U-rij wel, maar het route-pattern matchte mogelijk niet de echte klines-host → fallback niet 100% end-to-end aangetoond (wel endpoint- + codeniveau); volgende keer pattern `**/*binance*/`. (2) Strict JSON-schema-brain-output uit het plan is nog open (grounding-gate dekt nummer-fabrikage af); hoort bij batch B.

## Batch B — DE REDACTEUR (LLM als second opinion, cyclus i.p.v. streams)
- Cyclus ~15-20 min: worker roept brain 1× aan met de verrijkte prompt (A2) → 3 zinnen + target + macro-perspective.
- Front: cyclustimer + VERVERS-knop; zinnen komen uit {lokaal deterministisch, worker-LLM} met duidelijke bron-markers.
- Arc-geheugen in de prompt (eerste 10 arc-regels) → LLM herinnert zich eerdere doelen.
- Modelkeuze: llama-3.3-70b vs huidig — meten op consistentie (zelfde input → zelfde structuur), niet op "mooi".
- **Acceptatie**: 24u draai zonder manuele between, 0 lege zinnen, ≤1% pageerrors, teksten verschillen aantoonbaar van vaste bank.

### Batch B status — B-S1/S2/S4 uitgevoerd (26-12, v0.127 LIVE)
- **S1 front-feiten → worker**: /api/context-ppush bewaart snap.facts in ORCA_LATEST; brainFacts krijgt FRONT-feiten (≤8) erbij, brainFiller-4U-vangnet gebruikt browser-feiten i.p.v. kale melding.
- **S2 diversiteit**: 7 nieuwe feitenfamilies (chg5, ETF-stroom, sessie-volatiliteit, funding-extreem, CCI, patroon-staart, volume-ratio) + S2B-band (12 kruis-verbanden, beschikbaarheids-poort, ≤1/zin, 40%) + GJIJ jij-bank (4 richtingen × 3 varianten, vervangt TGT als die vuurt) + angle-hints funding/sentiment/waarschuwing.
- **S4 worker**: arc-slice 1100→1600, pad-cone 1300→1800, totale facts 900→1250.
- **QA**: qa_sim1 hard_pass ✓ · _qa_v0127_visual LOCAL+LIVE PASS (RSI-quota ≤5/9, jij ≥1, DOM slot-vrij, 0 pageerrors) · stamp --check CLEAN · eerste deploy auto-rollback op /health-cache-lag, re-deploy na 90s SUCCESS.
- **Les**: quota kan alleen werken als de schrijf-kant bestaat — _fhist werd wel gelezen maar nooit bijgewerkt (QA-vangst: RSI 6/9 pols-zinnen).
- **Bekende polish (bestond al vóór v0.127, ook op live v0.126)**: chip-ruimte rond slot-waarden in zinnen (“( 15)”, “15 ,”) + lowercase na punt in echo-regel → polish-batch.
- **Nog open voor batch B** (zoals boven gepland): cyclustimer + VERVERS-knop front, bron-markers, modelkeuze llama vs mistral *(modelkeuze klaar in v0.129 — zie volgend blok)*.

### Batch B status — B-S5 modelkeuze + corpus-groei-fix (26-12, v0.129 LIVE)
- **Modelkeuze llama ↔ mistral**: BRAIN_MODELS wisselen per cykel (idx%2). Live geverifieerd: idx 18 = mistral-small-3.1-24b, idx 19 = llama-3.3-70b — beide json/grounded ok, `/api/brain?force=1` ≈3s.
- **Corpus-groei-fix (1101)**: lint-poort + corpusGrow/corpusGrowInner stonden per ongeluk GENEST inside settleArcs (na diens return) door een verkeerde patch-verankerking → routeroep `corpusGrow` = ReferenceError → Workers 1101 (niet catchbaar; `node --check` vangt scope-fouten NIET). Na verplaatsing naar module-niveau: groei-getest met throttle verwijderd (KV `ts` weg, backup `_corpus_backup.json`) → **200 added:6 cycle 14 total 107, lint rejected:0**.
- **Grow-wrapper**: `corpusGrow` catch → 200 JSON-err i.p.v. 500 — QA-poort blijft schoon bij AI-fouten.
- **Health**: `corpusAge` (uren sinds laatste groei) + `sel` toegevoegd.
- **QA**: _deploy.py QA-GATE PASS (errs:[], title v0.129, UI-POPUPS + INDICATORS 35/35) · stamp --check CLEAN · wrangler.toml main → _v0129_worker.js · cron `17 * * * *` herdeployed.
- **Nog open voor batch B**: cyclustimer + VERVERS-knop front, bron-markers, strict JSON-schema brain-output, polish-batch (chip-ruimte + lowercase na punt).

### Batch B status — v0.130: RSI-quota + cyclustimer/VERVERS + bron-markers (27-12, LIVE)
- **RSI-quota (brain-prompt)**: "Gebruik RSI maximaal 1 keer per cykel" — live geverifieerd: cykel 24 (mistral) draaide met 0× RSI i.p.v. eerdere 3×-RSI-cyclus. Nog sterker dan quota: angle-rotatie doet de rest.
- **Cyclustimer + VERVERS-knop**: front toont "CYKEL #n · x MIN" (uit health.brainAge); VERVERS-knop = `?force=1` (worker-lock 5 min, anders cached). Meta-regel toont model-mix: "n× llm · m× lokaal".
- **Bron-markers**: per zin ✦ (LLM) vs ◦ (lokaal/deterministisch) — gebruiker ziet waar tekst vandaan komt.
- **Taal-fixes (v0.128→herbevestigd)**: lintTxt capitaliseert na punt + haalt spaties vóór leesteken weg; brain-fill gebruikt " · "-separators.
- **QA**: build_gate PASS · _qa_v0130_visual: title "B·ORCA Terminal v0.130", 0 pageerrors, timer+VERVERS+markers+quota allemaal in screenshot · _deploy.py QA-GATE PASS · stamp --check CLEAN · corpus cycle 14/107 ongewijzigd.
- **Batch B damit bijna compleet**; resterend: strict JSON-schema brain-output (nu soft-repair + fallback), polish micro-ruimte.

### Batch B status — v0.131/v0.132: corpus-stofquota (27-12, LIVE)
- **v0.131 stofquota**: `sub`-stats in GET /api/corpus (stof = dir≠null of concrete reg; sfeer = dir:null+reg:any) · ankermodus bij sfeer>55% (gopen/gint/gcl moeten richting-plichtig) · open-dedup (eerste 4 woorden) · roterende voorbeelden. Live-test: anker trapte af, maar mistral volgde ankerregels niet → **1/16 toegevoegd** (15× dir:null afgewezen). Mechanisme werkte, handhaving te streng.
- **v0.132 deterministische repair**: i.p.v. de LLM erom te smeken wordt dir/reg ZELF toegekend via Nederlandse lexicon-cues (`dirFromText`: daalt/klautert/… → -1/1, geen cue → 0-neutraal; `regFromText`: paniek/greed/calm/chop-cues) + twist uitgezonderd + **retry-ronde** bij >50% afkeur (met afkeur-redenen in de prompt) + `rep`-teller in de response. Helper-unitgetest (4/4, 'dieper'-vals-positief eruit gehaald).
- **Live-groei-test (cycle 15→16)**: POST n=16 → **added 8, rep 12, ratio 0.34→0.38** (v0.131: 1 toegevoegd). Nieuwe entries dragend richting-cues: "dalen…steiler" → dir=-1/reg=panic. Saniteit: 0 dubbele ids, 0 korte zinnen, ts hersteld (throttle vanzelf weer aan). Backup: `_corpus_kv_backup_v0132.json`.
- **Deploy-les (nieuw)**: `_deploy.py` QA-poort faalde op `set PLAYWRIGHT_BROWSERS_PATH=%CD%\ms-playwright` — cmd vouwt %CD% uit vóór de `cd /d` in dezelfde regel → poort wees naar leeg pad → auto-rollback naar v0.131. **Altijd absolute path** in de set. Tweede poging met absoluut pad: QA-GATE PASS → v0.132 SUCCESS.
- **QA**: build_gate PASS 5/5 · helpers 4/4 · QA-GATE PASS (titel v0.132, 120 ankers, 0 errs) · stamp --check CLEAN · growth-test live.
- **Batch B damit af rond behalve** strict JSON-schema brain-output; doelstof-ratio ≥0.5 via :17-cron monitoring (ankermodus deactiveert zelf bij sfeer≤55%).

## Batch C — DE STEER (user-facing diep)

### Batch C status — C-S1: arc-hitrate-dashboard (27-12, v0.133 LIVE)
- **Worker**: nieuwe GET `/api/arcs` serveert KV `arcs` (settleArcs-output uit :17-cron) + `settled`/`hr`-velden; 10-min settle-cache zodat GET niet per bezoeker de DB raakt. Live: 3 open claims, px uit 4u-bron, 0 pageerrors.
- **UI**: `flarc`-chip (4U-doelen) nu klikbaar (role=button/tabindex, act-amber) → toggle `#flarcp` ARC-HITRATE-paneel tussen grafiek en FLUISTERLAAG-head: hitrate-regel (geraakt/verval/verlopen/open + peil-prijs+bron) + laatste 12 claims (status, richting-pijl, doel, verval, horizon, datum) + eerlijke-footer (settled = hit+miss+exp; verlopen telt mee). Chip-dragt `· W x%` zodra er gesette claims zijn (window._arcsHR).
- **Les (geheugen)**: patches met Python-op-file-derived-ankers + `newline=""` — het eerste patch-atttempt normaliseerde CRLF→LF over het hele bestand (8000+ regels spook-diff); backups `_post.js.bak_v0133`/`_index.html.bak_v0133` bewaren de CRLF-originelen.
- **QA-bewijs**: build_gate 5/5 PASS (stamp CLEAN · node --check · blob==src · qa_sim1 pageerrors=0/term=86 · qa_state CLEAN) · deploy QA-GATE PASS (titel v0.133, 123 ankers) · stamp --check CLEAN · visueel: paneel+screenshot qa_out/steer_arcp_v0133.png.
- **Volgende C-slices**: (3) vraag-aan-het-systeem; (4) sim-trade scoring; (5) grafiek→tekst hover-links; (6) micro-lessen. (Slice 2 = hieronder, DONE.)

### Batch C status — C-S2: per-bron/per-richting + sid + footer-waar (27-12, v0.134 LIVE)
- **Worker (`settleArcs` + `/api/arcs`)**: per-claim stabiele `sid` (korte id i.p.v. ruwe timestamp als label) + `src`/`k` (4u/zin); server-aggregaten `byk`/`bydir` (n/hit/miss/exp/open/settled/hr per bron en richting) mee in de response; ouder KV-cache-zonder-stats fallback: UI aggregert zelf uit `list` met dezelfde sleutels (backward-compat).
- **UI**: paneel-rijen "per bron: 4U · ZIN · overig" en "per richting: ↑ omhoog · ↓ omlaag · ↔ neutraal" (h/settled · hr% of "open n"); claim-rij toont `sid` i.p.v. ruwe timestamp; chip-tooltip + footer eerlijk herzien (paneel = worker-authoritative; chip-teller h/n blijft lokaal; W% uit worker-ledger).
- **Fix tijdens QA**: footer werd afgekapt — `#fl` (FLUISTERLAAG-container) zet `white-space:nowrap` en #flarcp erfde dat; `#flarcp{…white-space:normal}` toegevoegd, opnieuw gebouwd (md5 8058642f IDENTIEK) en herdeployd.
- **Les (geheugen)**: post.js regel 1 `';` is GKYN syntax-fout — pre.js eindigt op `const H='` en post.js sluit de string (two-part bundle-split). `node --check` hoort op het sample bundle (`_v0134_worker.js`, rc=0), niet op ruwe post.js.
- **QA-bewijs**: build_gate 5/5 PASS (stamp CLEAN · node --check · blob==src · qa_sim1 pageerrors=0/term=94 · qa_state CLEAN) · deploy QA-GATE PASS (titel v0.134, 123 ankers, UI-POPUPS + INDICATORS 35/35, 0 errs) · stamp --check CLEAN · live: /api/arcs met sid+byk+bydir (3 open, dn2/up1) · paneel+screenshot nader bekeken.


### Batch C status — C-S3: DE VRAAG (vraag-aan-het-systeem) + dubbel-percent-hotfix (27-12, v0.135/v0.136 LIVE)
- **UI (v0.135)**: VRAAG-chip opent een Q&A-paneel met deterministisch antwoord (geen chat-LLM, < 2s): 9 intenties — waarom omlaag / waarom omhoog / doel / hitrate / trend / volume / funding / wat nu / help — plus vrije invoer en `/`-shortcut. Antwoorden uit feiten + cel-dossier + worker-ledger (`/api/arcs`); preset-chips; evidence-chips (↗) springen+flashen naar de indicator-rail.
- **SH-expose fix**: `bestCell` las `SH` uit de gesloten shadow-IIFE → altijd `ReferenceError` → cel-antwoorden nooit echt (cel-slot bleef "—"). Nu module-scoped: **54 cellen** bereikbaar (live geverifieerd).
- **Dubbel-percent-hotfix (v0.136)**: trend-antwoord bouwde `pc(C.chg10,1)+'% 10d'` — maar `pc()` geeft al "+X%" terug → dubbel percent (“+X%% 10d”). Fixed naar `pc(C.chg10,1)+' 10d'`. Live-fetch bevestigt: gefixte string count=1, bug-string count=0.
- **Lessen (geheugen)**: (1) `pc(x,d)` kapot al een percent-teken — er nooit een achter plakken. (2) `bestCell` mag geen overschaduilde variabele uit een gesloten shadow-IIFE lezen (altijd null). (3) QA-probe gaf een vals-FAIL voor "trend?" (testvolgorde/async-artefact, niet de feature) — directe live-debug bevestigt trend werkt; probe-asserts op exacte tokens i.p.v. substring.
- **Deploy-race (les)**: eerste `_deploy.py 0.136` faalde op `QA-GATE FAIL qa_state` (propagation: health zag nog 0.135) → auto-rollback naar 0.135; retry `_deploy.py 0.136` → `live try1 ok=True` → SUCCESS (Version `b91c1740`). Patroon: bij een versie-bump kan de eerste poging een stale edge treffen; rollback + retry lost het op.
- **QA-bewijs**: build_gate 5/5 PASS (stamp CLEAN · node --check · blob==src `36f779a8a6` · qa_sim1 pageerrors=0/term=94 · qa_state CLEAN) · deploy QA-GATE PASS (titel v0.136, 129 ankers, UI-POPUPS + INDICATORS 35/35, 0 errs) · stamp --check --live 0.136 CLEAN (9/9) · live-fetch: title v0.136 · marker ORCA-FLWEG-V136 · percent-fix aanwezig.


- Grafiek→tekst: hover/ klik op indicator-rij → die indicator als slot in de volgende zin (FL._refs → hover-link).
- Vraag-aan-het-systeem: mini-invoer "waarom omlaag?" → antwoord uit feiten+cel (deterministisch, geen chat-LLM).
- Verantwoordbaarheids-dashboard: uitbreiding shadow-panel met arc-hitrate per bron (4U/zin), per richting.
- Micro-lessen: uit cel-dossier automatisch 1 leer-zin per dag in de feed.
- Sim-trade scoring: doelen uit A1 ook als sim-posities (TP doel1, SL verval) — meetbare prestatie in de chip.
- **Acceptatie**: hover-link werkt op 5 indicatoren, vraag-antwoord < 2s, dashboard toont hitrate, sim-scoring loopt.

### Batch C status — C-S4: sim-trade scoring (27-12, v0.137 LIVE)
- **Worker**: `px0` (entry-prijs bij eerste sighting van een claim) + `pc` (sluitprijs bevroren bij settlement) + `r.pnl = dir×(pc−px0)/px0×100` per afgeronde trade; globale `sim:{n,wins,loss,scratch,avg,tot}` in `/api/arcs` + brain-snapshot (`out.arcs.sim`). TP=doel1, SL=verval, exp=scratch (telt mee in gem/som, geen win). Claims van vóór v0.137 missen px0/pc → tellen niet mee (eerlijker dan raden; footer legt uit).
- **UI**: paneel-rij «sim-trade: N trades · TP · SL · scratch · gem · som» met eerlijke lege-state; claim-rijen krijgen entry→sluit pnl-badge (title=entry/sluit-prijzen); chip `E +x%` (sim-expectancy) naast W% + chip-title-extensie; VRAAG «hitrate?» krijgt sim-regel; footer: entry-timing (max ~20 min na claim), formule P&L, uitsluiting oud-claims.
- **Live-verificatie**: `/api/arcs` geeft `sim{n:0,…}` terug (3 open claims — px0 verzamelt zich; eerste getallen zodra horizonnen verstrikt zijn); pageerrors 0; VRAAG end-to-end met sim-regel; build_gate 5/5; stamp --check CLEAN; screenshots nagekeken (paneel-rij + footer niet afgekapt).
- **Lessen (geheugen)**: (1) `src/ui/index.html` én `src/worker/post.js` zijn CRLF — patchen met `newline=''` + `
→
`-conversie (een eerdere CR-count=0 was een text-mode-illusie). (2) `build.py --check` vergelijkt alleen de worker-bundle — inline UI-scripts worden NIET gesyntactisch gecheckt; `_chk_ui.py` extraheert alle 5 inline `<script>`-blokken en draait `node --check` op elk. Die ving een missende `)` in de chip-title (symptoom: `simRun is not defined` in qa_sim1). (3) Deploy met absolute `PLAYWRIGHT_BROWSERS_PATH`: deze keer geen qa_state-race — try1 OK.

## Bepalingen
- Elke batch: build → QA visueel → deploy → stamp-check → live sanity → verslag. Geen batch zonder groene QA.
- cells.json-wijziging (alleen batch 7/8-stof) → build_views vóór build.
- Geheugen: les per batch in project-memory + FLUISTER_V2_PLAN.md bijwerken.

### v0.128 (26-12) — audit-fixes + fluisterlaag-taalpoets
- **F1:** /api/metrics heeft nu `live:{nDone,n68,c68}` (== byEngine-som, altijd consistent) + `calTs` i.p.v. de dubzinnige top-level n68/c68 die 0 leek terwijl byEngine 4 toonde. Live geverifieerd.
- **F2:** /api/gbm was POST-only (v0.90 batch-GBM) — GET gaf "onbekend-endpoint". Nu GET = observatie van de huidige gbm4h-state. Live: 200 + state.
- **Front-taal:** lintTxt kapitaliseert nu na een punt ("…3 dn. het…" → "Het") + haakjes-spaties ("( 15)"/"15 ,") weg; echo-bankfacten worden als eigen zin `cap()` i.p.v. `lcWord()`; zinnengenerator-fout "tien-daarrencijfer" → "tien-daagse cijfer".
- **Deploy-les:** QA-poort draait via sys.executable → deployen moet met `.venv-qa\Scripts\python.exe` + `PLAYWRIGHT_BROWSERS_PATH=<project>\ms-playwright`; systeem-python gaf ModuleNotFoundError → vals-rollback (v0.128 herdeployed, QA-GATE PASS).
- **Stamp:** bump-to 0.128 + fixture-copy + sync-docs (--live én --built!) → --check CLEAN.
- **Open (batch B rest):** modelkeuze llama vs mistral data-gestuurd (A/B draait al, brainstats), corpus-frequentie (~11,7u) bevestigen als intentie, chips-Budget soft-target monitor.
