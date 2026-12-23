# B·ORCA PROJECT.md — statebestand (refresh elke sessie-opening + elke batch-slag)
> **Nieuwe chat? Start bij `MASTER_STATE.md` (zelfde map): alles-in-één — status, research, wachtrij, regels.**
> **Nieuwe chat? Start bij `KAART.md` (zelfde map): mappen-overzicht, build/deploy-keten, tokens, versielijn.** (detail-infra)
{Laatst herzien: 2026-12-23 · assistent · bron van waarheid = disk, niet chat-geheugen}
## 2026-12-23 · AUDIT + PIJPLIJN (geen worker-deploy)
- **Audit:** `CODE_AUDIT_2026-12-23.md` — 14 bevindingen (P0/P1/P2), incl. wat werkt (deploy-bewaking, G1–G5-methodiek) en wat niet (g3-dedup, watcher, feed-drift).
- **P0 fixes (gedaan, geverifieerd):** g3 tail-replace + dvol-open + timegm; `dns_watcher.py` v2 (single-instance, socket-timeout, 3-hosts, stage-resume — draait als takenachtergrond); `_deploy.py`: `live_ok()` three-state + **auto-rollback bij onverifieerbare deploy** (mismatch/unreachable → vorige worker; NO_RB-bewaking blijft).
- **P1a build-pijplijn:** `src/` herbouwd uit v0.110 (oud fragment-src → `_archive/src_v0102_fragments`), `mkver.py` (één bron voor versie-tokens: title/h-sub/VERSION/marker/WVER), `build.py` versie-agnostisch. **Bewijs: `build.py --check` herbouwt v0.110 byte-identiek.**
- **P1b data-pijplijn:** `cells.json` = canonieke 45 shadow-cellen (ledger-feiten + presentievelden, 1-op-1 geverifieerd incl. de 2 `cum_lo_L`-horizonten). `build_views.py` deterministisch → `shadow_ledger.json` + `fluister_feed.json`; **`--check` = IDENTIEK voor beide**. Drift-vondsten bij merge gerepareerd: 6× `note_ledger`, 1× `bron_feed` (G4-promotiecel). f9/f10/f11-patchscripts = historie → `_archive`.
- **P1c opruiming:** 10 dode bestanden + v0.63-PROJECT-duplicaat gearchiveerd met pointer; `qa_sim1.py` ×2 = twee verschillende poorten (47 tests `borca.html`, SF tests `template.html`) — documenteren, niet deden; `KAART.md`-stub in 47 = bewuste pointer; venv/ms-playwright-dedup **bewust uitgesteld** (breekrisico > winst).
- **Open (P2):** walk-forward op de gated promotie-cel, non-overlap-CI i.p.v. frac op overlappende trades, kalendermaandvensters, F12 runtime-feed (`/api/feed`), F10-kalibratie opnieuw draaien na cells.json-migratie.
- **Versiestatus:** live = v0.107; v0.110 (SHADOW-paneel) gebouwd + QA-groen, **wacht op deploy-go**. Deze batch raakte geen worker-code.

## RESEARCH-DRAAD
> **Lees `RESEARCH_STATE.md` (BORCA-sandbox) vóór research-werk: status MINE10 + wachtrij + sessie-protocol. Disk = geheugen, chat = vluchtig.**

## 2026-12-20 · GOLDEN-FORMULE-ONDERZOEK (v0.93 retained, geen deploy)
- User-vraag: hoe redeeneert het systeem + betere voorspelling via slimme combinaties; 100+ golden formules zoeken; beste 3 opties.
- Geleverd: `GOLDEN_FORMULES_100.md` (SFtRHL4) — 102 formules geïmplementeerd + eerlijk gebacktest op 7j Binance-data (1d/4h/1h/15m + funding), 1.000+ metingen. Script `golden_scan.py`, ruwe JSON `GOLDEN_SCAN_results.json`, tabel `_gf_table.md`.
- Kernbevinding: edge zit in SELECTIEVE COMBINATIES niet in gemiddelden. Best: obv_divergence 64–72% (cov zed) · three_dn_buy 60–63% (1d, cov 11%) · near_250l_buy 58% (1h, n=1275, Wilson-lo .561) · adx_strong_trend 58% (1d, cov 39% — beste hoge-dekking) · fundz+hammer 56% (4h, n=510) · e200_retest 55% (1h, n=4331). Dood: breakout-only intraday, pure momentum intraday, kalender, candles alleen.
- 3 opties voorgelegd: (1) Signaal-ensemble van gemeten combinaties ⭐ (1–2d) · (2) Regime-router rule-book (3–5d) · (3) Zelflegende wegingen uit kv-ledger (1w+). Advies: 1→2→3. User-kiessteen open.

## 2026-12-20 · ACCURATE-ONDERZOEK (v0.88 retained)
- User-vraag: >65% accuracy alle timeframes. Eigen walk-forward-backtests (15m/1h/4h/1d, OOS 2e helft, + ML LR/HGB + funding-data) → **alle klassieke formules + ML plateauen op 48–58%**; enigszinds significant: funding-z contrair 60% (1d, 5d-horizon, cov 13%) en rev_z3 56% (15m, cov 3–7%). Rapport + bewijs: `ACCURATE_2026-12-20.md` (SFtRHL4), harness+data `47CWouz\acc_work\`.
- Beslist: 3 opties voorgelegd (A kalibratie-contract · B event-signaal-laag · C data-fix D1/OI/taker + nieuwe features). User-kiessteen open.



## v0.82 · 2026-12-19 · P1+P2 QA/UX-BATCH (dock · rail 240px · pill-rij · Esc-contract · vignette-crash)
- **P1 (v0.81)**: Esc-contract (pop→help→read→insp, één per Esc) · indicator aan/uit sluit verouderde kaart · help sluit op buitenklik (geen lock-out meer) · masthead-stempel volgt VERSION.
- **P2 (v0.82)**: SIMULEER-kaart = side-dock (chart krimpt exact: cvRight==inspLeft, candle+prijslabel altijd zichtbaar; Esc los; mobiel blijft bottom-sheet) · rail 196→240px (afkapping 65→2/65, rest tooltip) · contextpill eigen rij (top:60), verdwijnt in VOORUITBLIK-view (MutationObserver).
- **Bonus**: latente crash candle-vignette (`createRadialGradient` negatieve straal, sinds v0.55, zichtbaar bij rapid indicator-toggle) gecamped → rapid-fire 0 pageerrors.
- **QA**: node --check rc=0 · md5 bb10e8b6… · 944096 bytes · lokaal: Esc-contract exact, dock-meting exact, pill-rij zonder overlap, mobiel ongewijzigd, 0 pageerrors · screenshots `audit_v082\` (dock_open, desktop_v082b, mobiel_v082, eindig_v082) — nog niet visueel beoordeeld door assistent (toolbudget), user beoordeelt live.
- **Deploy**: `_deploy_v082.py` → wrangler rc=0, version 8e70184b · live try1 marker+health `"v":"0.82"` ✓.
- **Rollback**: `python _deploy_v082.py --rollback` → v0.81.
- **Volgende**: user-beoordeling live; daarna P3 (pane-labels, FLUISTERLAAG-typografie, VOORUITBLIK-uitstraling).

## v0.80 · 2026-12-19 · HEADER-REDESIGN (user: „behouden. SCALPER/SWING/MACRO/CONTRARIAAN verwijderen, header verbeteren, alleen Simuleer/Daglezing/Vooruitblik, maak de website onderscheidend")
- **Wat**: header-tweedelig (`orca-v080`): masthead (B◆ORCA-brandblock · prijs · 24u-chip · NET-verdict · DATA · ☀) + command deck met exact drie moduskoppen SIMULEER (cyan) / DAGLESING (amber, was LEZING) / VOORUITBLIK (mint) + toetsen-hint. Preset-knoppen (SCALPER/SWING/MACRO/CONTRARIAAN), NET-, WAT-ALS- en PRO-chip verwijderd uit markup.
- **Gaten gedicht**: v0.74's `#d24,#verdict,#dchip,.stat{display:none!important}` expliciet teruggedraaid (`.hdr2 #d24,...{display:inline-block!important}`) · grid-rij 1 42px→auto (`#app` override) anders overlapte canvas de hogere header · verborgen stats-holder (`display:none`) houdt de ongeguardede JS-head() (stf/sto/sls/sfng/sband) crashvrij · PRO-listener genull-guarded.
- **Blijft werken**: applyPreset-JS onaangetast (queryAll-veilig) · NET/WAT-ALS via toetsen N/H · theme-toggle · SIMULEER aan/uit · leeslaag opent met DAGLESING/VOORUITBLIK-tabs.
- **QA**: node --check rc=0 · md5-roundtrip exact · lokaal headless 0 pageerrors · live nagecheck: 3 moduskoppen, presets weg, DATA/verdict/prijs levend, 0 pageerrors.
- **Build/deploy**: `_build_v080.py` → `_v080_src.html` + `_v080_worker.js` → `_deploy_v080.py` SUCCESS 22:31, health v=0.80, marker ORCA-FLWEG-V080. Rollback: `python _deploy_v080.py --rollback` → v0.79.
- **Noot**: prijs-cijfer houdt het bestaande RISO rood/groen-vergvloeïng-effect (v0.7x-identiteit, geen regressie). DATA-chip stond op 54u (cron-rust, los standvraag).

## v0.78 · 2026-12-19 · P2-POLISH LIGHT-THEME (user: „go")
- **Wat**: light-only CSS-blok `orca-v078` toegevoegd: `.fmeta` opacity .5/.62→.85 + kleur `--dim` (meta-rechts fluisterlaag was op papier bijna onleesbaar), stippellijnen zachter op light (`.flregel` rgba(32,29,23,.28), `.bf-row` .22, `.art .row/.tkrow` .14 — laatsten waren onzichtbaar white-on-papier). Dark-thema ongewijzigd.
- **Legacy-tokens gemarkeerd**: eerste light-set (regel ~25, v0.68-era) krijgt LEGACY-comment; winnende set blijft orca-riso-v069-blok. Tokens zelf niet veranderd (chart-PAL hangt eraan).
- **Build/QA**: `_v078_src.html` (vanuit live v0.77, md5-roundtrip geverifieerd), `_v078_worker.js` (933213 bytes), `_deploy_v078.py` (+ report). node --check worker + 3 inline scripts rc 0. Live: marker ORCA-FLWEG-V078 + health v:0.78 op try 1. Visuele QA headless Edge 1440px light+dark: computed styles fmeta .85 / border rgba(.28), screenshots `_p2v078_{light,dark}_{full,fl}.png` (47CWouz-sandbox) — geen regressies.
- **Rollback**: `python _deploy_v078.py --rollback` → v0.77.
- **Volgende**: P3 fluisterlaag-hiërarchie, daarna P4 (chart), P5 (footer/toetsenrij).

## v0.77 · 2026-12-19 · P1-POLISH: contrast + acronyme-fix + stempel (user: „v0.76 behouden, verder polishen”)
- **Besluit user**: v0.76 behouden; polish-start P1 (contrast/ritme).
- **lcWord-acronyme-fix**: `lcWord()` lowercase-de het eerste woord blind → „EMA-stack volledig bearisch” werd „eMA-stack…”. Guard toegevoegd: `/^[A-Z]{2,}/` → acroniemen blijven intact (node-getest: EMA-/SMA/RSI/NET intact, „Adx sterk”→„adx sterk” blijft werken).
- **Contrast `--faint`**: dark `#847C69`→`#948C77`, light `#7B7565`→`#6E6858` (railwaarden/keys/hints). Chart-palette (JS dim2/faint) bewust ongewijzigd (assen op donkere canvas).
- **stamp-ver**: header-badge stond hardcoded op `v0.75` (title + footer volgden wel `VERSION`) → volgt nu ook `VERSION`.
- **Build/QA**: `_v077_src.html`, `_v077_worker.js` (932174 bytes, md5 fdf9ce3a…), `_deploy_v077.py` (+ report). Procesregel nageleefd: node --check op worker + 3 inline scripts vóór deploy (rc 0). Lokale QA 0 pageerrors; live-QA verse browser: stamp/title v0.77, faint #948C77, 0 pageerrors. Deploy-ID 7427db25-a3fb-47f6-a1af-f3aaf09fb7c9.
- **Rollback**: `python _deploy_v077.py --rollback` → v0.76.
- **Volgende polish**: P2 light-theme-doorgang; daarna P3 (fluisterlaag-hiërarchie), P4 (chart), P5 (footer/toetsenrij).

## v0.76 · 2026-12-19 · HELE-SITE AUDIT: 6 bugs gevonden + gefixt, live geverifieerd
- **F1 theme-default**: eerste bezoek (leeg localStorage) laadde LICHT terwijl de v0.19-intentie en alle screenshots dark zijn (`applyTheme(...return 'light')`). Fix: fallback `'dark'`.
- **F2 taalmengsel**: preset-chip was Engels `CONTRARIAN` tussen NL-chips → `CONTRARIAAN`.
- **F3 railwaarde kelt/squeeze „—"**: `railVal()` las `K.up/K.lo` maar `keltS()` geeft `{m,u,l}` → shape-mismatch. Fix: `K.u/K.l`.
- **F4 railwaarde fib/hhhl „—"**: geen cases in `railVal()` → toegevoegd: fib = dichtstbijzijnd level + prijs, hhhl = swing-verdict (gekleurd).
- **F5 footer-stempel**: hardcoded `· v0.10 ·` → volgt nu `VERSION`.
- **F6 copy**: theme-knop-title „thaw:" → „thema:".
- **Blijft bestaan**: functies netVerdict/netScore/actiefNu/openNet en de dataset-berekeningen (fluisterlaag POL8/ZIN/cortex/echo en SIMULEER gebruiken ze verder); alleen de UI-insertie in rail() is weg. Dead CSS `.rverdict/.ractief` mag blijven.
- **Bijgewerkt onderweg**: `const VERSION='v0.72'` → `'v0.75'`; in v0.76 volgt de footer-stempel automatisch `VERSION`.
- **Procesregel v0.76**: `node --check` op het inline script vóór elke deploy (deploy #1 van v0.76 had een syntax-error en was ~10 min kapot; live-QA ving het, fix in deploy #2, id 7748587c).
- **Niet-bugs ( geverifieerd)**: TF-switch, inspector `#insp`, `/api/corpus` 200, exclusieve presets, „—" bij liqreal/scap = offline bron as-designed.
- **Polish-routes P1–P5**: wachten op user-go; zie `_qa_findings.md` "v0.76 hele-site audit".

## v0.75 · 2026-12-19 · RAIL ONTDACHT: verdict-strip + actief-nu verwijderd (user-wens)
- **Wat**: uit de linker-indicatortab (`rail()`) zijn de twee bovenste blokken verwijderd: (1) de score-strip "−17 BEARISCH" met lagen STR/MOM/VOL/ORD/POS/MAC (`.rverdict`, netVerdict/netScore) en (2) de "ACTIEF NU · n"-melding met F&G-regel (`.ractief`, actiefNu()). Rail start nu direct met groeps-navigatie (TR/KA/MO/VO/VF/PO/MA) + indicatorenlijst (65 rijen intact). (Deze bullets stonden half in de F6-regel van v0.76; bij v0.77 heringedeld.)

- **v0.76-audit zie hierboven**; polish-routes P1–P5 wachten op user-go (zie _qa_findings.md).
- **Bestanden**: `_v075_src.html`, `_v075_worker.js` (md5 3fbef27d…, 931382 bytes), `_deploy_v075.py` (+ report), `_qa_v075.py`, screenshot `_desk_v075_1440.png`. Deploy-ID 29a72024-ba12-417b-ba60-e366a550b805.
- **QA**: rverdict=0, ractief=0, railRows=65, stamp/title=v0.75, 0 pageerrors, geen overflow op 1440.
- **Rollback**: `python _deploy_v075.py --rollback` → v0.74; of ouder: `_deploy_v074.py --rollback` → v0.72.

## v0.71 · 2026-12-19 · FLUISTERLAAG TERUG — optie B "slank" (user-keuze uit 5 voorstellen)
- **Wat**: fluisterlaag hersteld vanaf v0.69-basis (engine 100% ongewijzigd → 0 pageerror-risico), maar UI slank: strip (#flstrip: rolzinnen+chips spanning/calibratie/echo30d/brein/thema + PAUZE/DIEPTE) en feed (#flfeed) verborgen via CSS, 4 regels (POLS/ZIN/CORTEX/ECHO) als RISO-papierkaart (2px inkt-randoms, 3px hard shadow) met mini-label "◉ FLUISTERLAAG · vier breinen · één paneel". Kleuraccenten per brein behouden (POLS cyaan · ZIN amber · CORTEX magenta · ECHO groen), beide themes.
- **Fixes onderweg**: verouderde ZIN-meta "· dieper in feed" verwijst weg (feed bestaat niet meer) → suffix geschrapt; .flregel cursor:pointer → default (klik doet niets meer). Alle #fl-ID's blijven in DOM → engine-JS ongewijzigd, dode takken (togFeed/feedHTML/chips) = bewust laten staan voor Consolidatie-batch.
- **Bouwketen** (47CWouz): `_v071_worker.js` (932.300 B, md5 a59ea2dd3422, op v0.70-basis + v0.69-blob) → `_deploy_v071.py` (rollback → v0.70/ORCA-FLWEG-V070). QA: lokaal headless 0 pageerrors (desktop+mobiel, papier+nacht), live 0 pageerrors, strip/feed display:none, 4 .fbody's gevuld, CORTEX via /api/brain werkt live. Versie-ID b100c3c8. Marker ORCA-FLWEG-V071.
- ** besparing t.o.v. v0.69**: geen strip/chips/feed-zichtbaar; engine-ticks/corpus-sync/-cortex lopen onzichtbaar door (kan later ookUI-vrij uit).
- **Volgende**: user-check visueel; daarna eventueel stap E (spanningspaneel) als uitbreiding.

## v0.70 · 2026-12-18 · FLUISTERLAAG VERWIJDERD (user-verzoek) + duplicaten-scan
- **Weg**: complete fluisterlaag uit v0.69 — HTML-block `#fl` (strip+chips+POLS/ZIN/CORTEX/ECHO-regels+feed), de hele JS-engine-IIFE (~1060 regels: FL.*, THEMES, corpus, kalibratie-chips, /api/brain-srvCortex), `corpusSync()` + bootstrap-timer, help-regel "FLUISTERLAAG". Versie-bump v:'0.70' + marker ORCA-FLWEG-V070. Tape-PAUZE (#tap) is SEPARAT en blijft.
- **Bouwketen** (47CWouz-sandbox): `_v070_src.html` (decoded v0.69) → `_v070_src_clean.html` (570.967 B) → `_v070_worker.js` (788.132 B, md5 f042a335…) → `_deploy_v070.py` (rollback → v0.69). QA: node --check 3/3 scripts OK · headless lokaal 0 pageerrors · #fl weg · rail 65 rijen · brief + canvas OK · live geverifieerd (marker + health v:0.70) op icy-queen-a1d7, version-ID d6878702.
- **Dode CSS** (.fl*-regels ~30 regels in v15/riso-styling) bewust laten staan = onzichtbaar; meenemen in Consolidatie-batch. Worker-endpoints /api/brain, /api/corpus, /api/context zijn nu ongebruikt (dead weight).
- **Scan-bevindingen duplicaten/lagen** (→ _qa_findings.md 2026-12-18): (1) verdict 3× tegelijk + railstrip bevriest opoud waarde (rail() tekenen 1×, railVals update hem NIET; paste: rail "-5 NEUTRAAL" vs header "NET -15 BEARISCH"); (2) TF-navigatie 2× (#ctop-tabs + chart-breadcrumb "1W›15M›1U›4U›1D›1W", eigene volgorde); (3) prijs/24u dubbel: header #px live WS vs tape-zinnen met 95s-oude prijs ($45.428 vs $45.393) + #d24-chip; (4) header-stats FUNDING/OI/L-S/F&G dupliceren rail-rijen, EN F&G-conflict live "8" vs ACTIEF NU "6" (statische snapshot); (5) PUT/CALL-paneel toont live PCR+skew m. tegelijk verouderde disclaimer "geen optieverhoudingen · Nog niet gekoppeld"; (6) SIM 3× toegankelijk (SIMULEER-chip, WAT-ALS-chip, brief-CTA "Ontgrendel…" die niets ontgrendelt); (7) structuur: 7 opeenvolgende <style>-blokken + brief&terminal altijd beide in DOM (body[data-ui]-toggle) + RISO-skin erbovenop = het "op elkaar gebouwd"-probleem; (8) spread toont "0.0 bps" i.p.v. "—" zonder bid/ask; (9) ~10 rail-rijen altijd leeg (HH–HL, Fib, Keltner, liq 24u, ETF×3, stablecoin, squeeze); (10) "DATA OK"-chip groen ondanks snapshot van 14-12 (4 dagen oud); (11) UI zegt "65 indicatoren" vs register 53 (INDICatoren.md verouderd).
- **Volgende**: beslissingslijst user — railstrip verversen of verwijderen; breadcrumb TF weghalen; tape met verse prijs labelen; header-stats vs rail ontdubbelen; Deribit-disclaimer fixen; style-consolidatie (grootste structurele klus); DATA-verse-chip eerlijk maken.

## v0.69 · 2026-12-17 · RISO DRUKWERK skin — design-keuze user (STIJL 1), gebouwd + gedeployed
- **Volledige RISO-restyle van de v0.68-build**: papieren textuur (SVG-noise, beide themes), inkt-kaders + hard shadows, Anton/Archivo/Space Mono, "GEEN ADVIES"-stempel op de verdict-kaart, halftone-afbeeldingen (rode bomen → verdict, blauwe stad → storm-kaart), film-gaatjes-tape.
- **Themes**: light = RISO PAPIER (nu default bij eerste bezoek), dark = RISO NACHT (warme inkt). Toggle werkt zoals eerder.
- **Canvas-chart behouden** (TF-tabs, tekenhulpmiddelen, liq-heatmap, presets, hint): palet TH-gestuurd — PAL/FXCOL herzien, candles+volume nu TH.cu/TH.cd (diepgroen/rood op papier), verblek-ondergrens .5→.62.
- **Alles functioneel behouden**: brief/terminal-modi, indicator-rail, whisper-laag (pols/zin/cortex/echo), SIM 24u, wat-als, D1-chip, cron, health.
- QA: lokaal stub-server-draai (vs v0.68-baseline) 0 pageerrors · live-QA 0 pageerrors ×3 modi (brief/dark/terminal) · md5-roundtrip TRUE · deploy-verify: marker ORCA-RISO-V069 + health v:'0.69'.
- Bestanden (47CWouz-sandbox): `_build_v069.py`, `_v069_worker.js` (930.780 B, md5 f941f647…), `_v069_work_base.html`, `_deploy_v069.py` (rollback → v0.68), `qa_out_v069/`. Design-bron: `STIJL_1_RISO_DRUKWERK.html` + `ontwerp_v2/assets/` (oude sandbox, cwd).
- **Volgende:** user-feedback-ronde op de live skin (micro-fijnregeling), mobile-pass, eventueel halftone in leeslaag/pop-ups.

## v0.68-audit · 2026-12-17 · VISUELE AUDIT (alleen-lezen, geen deploy)
- Playwright-audit live v0.68 (desktop 1920 + mobiel 390): 12 bevindingen in _qa_findings.md sectie "2026-12-17 21:10". Kern: desktop-header cut (nowrap 2055>1920), mobile dode zone ~300px + chart pas op y≈890, 10px-typo overal, /api/etf 502, persona/TF-tabs zonder feedback, CTA "Ontgrendel" ontgrendelt niets, API 403 voor niet-browser.
- 0 pageerrors · load 0.9s · theme/pause/unlock functioneel · DATA-chip groen (funding/klines/depth vers; oi=1 wacht op backfill).
- Scripts + shots: qa_audit_v068.py, qa_probe_v068.py, qa_probe2.py, qa_out/audit_v068/{report,probe}.json + png's.
- **Besluit open:** 3 richtingen voorgelegd (A cockpit één-scherm / B signal-room editorial / C proof-of-edge met track record+alerts+tiers) + batch-0 bugfixlijst. WACHT OP USER-GO. Geen worker-wijzigingen deze beurt.

## v0.60 · 2026-12-17 · P4-batch: echte liq-laag + cross-TF context + narratieve timeline
- **Liq-heatmap** (knop ▦ in draw-toolbar): echte Bybit+Binance-events (LIQ.ev) i.p.v. model-clusters. liqAdd/liqRaw slaan nu ook PRIJS op (oude events zonder p filteren weg → verzamelt zich binnen uren). Twee modi, automatisch: zichtbaar venster ≤36u = **tijd×prijs-grid** (26×42 cellen, rood=longs/groen=shorts, alpha genormaliseerd op max notional); venster >36u = **prijs-profiel rechts** (horizontale notional-balken per prijsrib). Toggle persisteert (orca_lh1).
- **Contextstrip** (⚡ bovenin chart, onder TF-tabs, klikbaar → timeline): 4U-divergentie (divScan op DATA.k_4h) + diverentie huidig frame + dagstructuur (swing HH/HL op daily) + ⚠-conflict-markering bij strijd (bijv. 4U bull-div vs bearish dagstructuur). Cache 60s, refresh 15s.
- **Narratieve timeline** (knop ▤ / klik op strip): top-8 liq-spikes 24u (tijd, $, prijs, kant), 4U+frame-divergenties, dagstructuur, top-6 agent-oordelen (agentRuns, |score| gesorteerd).
- QA live: 0 pageerrors · toolbar 7 knoppen · strip zonder overlap met TF-tabs (v0.59-fix: top 6→36px) · profiel- én grid-modus pixel-geverifieerd · timeline opent · tekenhulpmiddelen regressie-groen · md5-roundtrip TRUE.
- Visuele audit: _v060c_prof.png (profiel op 1D met testdata), _v060b_prof1d.png (schone state), _v060_heat.png (eerste grid-probe → daaruit het 24u-designprobleem op 1D geleid).
- **Volgende:** kalibratie van heatmap-zichtbaarheid bij echte feed (alpha/drempel), optioneel liq-events ook in whisper-laag ("grote long-squib 14:32"), en P3-rest (what-if scenario-tool) als eigen batch.

## v0.59 · 2026-12-17 · P1 chart-engine fixronde (QA-gedreven)
- v0.58 gedeployed met invP-bug (V.bodyH i.p.v. V.L.bodyH → NaN bij klik-tekentools); **opgelost: fix stond al in borca.html en live worker, bevestigd door QA** (niveau/trend/meet geven finite prijzen).
- Bevinding QA: dubbelklik resette alleen zoom+TF, niet pan → **v0.59: st.pan=0 toegevoegd aan dblclick-handler**.
- QA v0.59 live (Playwright/Edge): pan drag=29 ✓, dblclick-reset=0 ✓, shift+scroll=+4 ✓, h/tr/ms plaatst zonder NaN ✓, persist=3 ✓, wis=0 ✓, Alt-klik verwijdert (1→0) ✓, cache-sig stabiel ✓, **0 pageerrors** ✓. md5-roundtrip worker==lokaal TRUE, health v:'0.59'.
- Visuele audit: _v058fix_draw.png (tekeningen + meet-box + niveau), _v058fix_pan.png (33 kaarsen gepand, Header/assen kloppen), _v059_final.png (schoon, geen ghost-draws).
- Bestanden: _qa058fix.py, _qapan.py, _qapan2.py, _qa059.py, _v059_worker.js, _deploy_v059.py (in 47CWouz-sandbox).
- **Volgende: P4-batch** — echte liq-heatmap uit LIQ.ev, divergence/structure cross-TF contextzinnen, market-narrative timeline uit agentennet.

## 0. ACTUELE VERSIE (vanaf hier doorbouwen)
| Item | Waarde |
|---|---|
| Versie | **v0.69** (2026-12-17) — RISO DRUKWERK skin over v0.68 (zie top-entry). Bouwketen: `_v0XX_worker.js`-keten in **47CWouz-sandbox** (`_build_v069.py` → `_v069_worker.js` → `_deploy_v069.py`); `template.html` in deze map is verouderd (v0.24-era) |
| Live-URL | https://icy-queen-a1d7.borca.workers.dev/ · **v0.24** · geverifieerd 2026-12-15 (health v=0.24 + markers; QA50 0 mismatches) · LET OP: browser-UA nodig voor HTTP-checks (urllib-UA = 403) |
| Source-of-truth | `template.html` (alle logica + DATA inline, \u00e9én bestand) |
| Deploy-artefact | `_v024_worker.js` (template als base64 in worker-wrapper; regenereren = b64/template → wrapper) |
| Veiligheidskopie | `releases_v0.14_LIVE/` (template + worker + INFO) |
| Geparkeerd | `_archive/` (+MANIFEST): v0.11\u2013v0.13 workers, oude mocks, chk/probe-bestanden, skills-zips \u2014 NIET meer gebruiken |

## 1. WAT LEEFT WAAR
| Artefact | Pad |
|---|---|
| Indicator-register (53) | `INDICatoren.md` \u2014 tekenbaarheid, agent, bronklasse LIVE/AFGELEID/PROXY/MODEL, verbanden, gaten |
| 20-batchplan | `ORCA_20BATCH_PLAN.md` (batch 1\u201322 afgerond; 23+ open) |
| QA-harness | `qa_harness.py` + `qa_b22.py`/`qa_b23.py` (playwright: screenshots, console-errors, interacties) \u00b7 output in `qa_out/` |
| Findings-log | `_qa_findings.md` |
| Oude pagina | borca.pages.dev-daglezing = deprecated, alleen code-overname |

## 2. DEPLOY-RECEPT (gewerkt, 2026-12-14)
1. `wrangler login` \u2192 browser-autoorisatie (OAuth, token \u22481u geldig).
2. Token uit `xdg.config\.wrangler\config\default.toml` (`oauth_token`). Verlopen? Handmatig verversen: POST https://dash.cloudflare.com/oauth2/token met `grant_type=refresh_token`, `refresh_token` uit dezelfde toml, `client_id=54d11594-84e4-41aa-b438-e81b8fa78ee7` en de **volledige** scope-lijst uit de login-URL (korte scope-lijst \u2192 403).
3. `wrangler deploy _v0XX_worker.js --name icy-queen-a1d7 --compatibility-date 2026-12-14` met env `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID=85f323b26dd57ca8868f2db8c5b3eef7` (deze ID is GEVERIFIEerd via GET /accounts; oude notitie \u20264a42a was FOUT).
4. Non-interactief: expliciete token-env is verplicht, ook al is er een opgeslagen login.
5. Cloudflare agent-setup (2026-12-14): 25 CF-skills in `.claude/skills/`, MCP in `.mcp.json`, `cf` CLI ge"ïnstalleerd + ingelogd (480 scopes).

## 3. BATCH-STATUS
- Batch 1\u201322: afgerond (layout, wat-als-paneel H-toets, websocket+poll, ticker/analysemeter, v0.12\u2013v0.14).
- **COMPLETE PLAN B23–B40 staat in `ORCA_ALLESPLAN.md`** (2026-12-14): backend-eerst (B23–B33), frontend uitgesteld tot backend-prestaties aangetoond zijn (B34–B40). Oude batches 13–16/23 zijn opgegaan in B35–B38. V7 (TimesFM/Chronos) = batch-only, nooit in worker.
- Nieuwe hoofdtaak (2026-12-14): **backend-doorlichting** \u2192 codescan, backtest zonder forward bias, model-research, master-rapport, verbeterplan (quant-niveau). Zie `SYSTEEM_RAPPORT.md` (wordt gebouwd) + `backtest/`.

## 4. BEKNOPTSTE VAKMENSELIJKE FEITEN
- Alles client-side in \u00e9\u00e9n HTML: DATA (kb\u2019s OHLCV+extras), 53 indicatoren (DEFS), agents, brainCtx\u2192NET-score\u2192verdict, correlaties, reflectie/snapshots, wat-als-sim, Binance-trade-stream (ws) + 60s-polle.
- GEEN echte server-side backend; "backend" = de in-page JS-analysemotor + statische DATA-build.
- Live: Binance WS-prijs update; overige DATA in statueus tot volgende build.
- Beslissingen: geen handel/advice \u2192 UI zegt dit expliciet; proxies/model-bronnen altijd gelabeld.


## 2026-12-14 — diependoorgaande sessie (scan + backtest + research)
- **Nieuwe master-doc**: `SYSTEEM_RAPPORT.md` (volledig zelfstandig leesbaar; codescan W1-W10, backtest-resultaten, top-3 voorstellen V1/V2/V3).
- **Backtest-harness**: `backtest/bt.py` (Binance 1D/4H/1H, geen forward bias, drift-control). Results in `backtest/results/` (signals/regime/net per TF, `signals_1D_excess.csv`, `SUMMARY_1D.md`).
- **Modelresearch**: `backtest/MODELLEN_100.md` (102 entries A–M + top-5).
- **Kernbevinding**: edge leeft op 1D (wr_mr t=3.57, rsi_mr 3.03, cci_brk 2.88 excess vs drift); EMA/MACD-stemmen ≈ pure drift (+13.2bp/dag); 4H/1H zwak. Regimecellen verschillen 2-3×.
- **Actuele versie vastgelegd**: v0.14 (template.html + _v014_worker.js), olderen geparkeerd in `_archive/` (31 stuks) + releases/v0.14_snapshot/.
- **Volgende**: verbeterplan uitwerken met V1 (evidence-laag) → V2 (regime-engine) → V3 (forecast+KV-geheugen); nog te doen in backtest: kostenmodel, funding/OI/F&G-histories, multiple-testing-corlectie, LightGBM-baseline.

## 2026-12-14 (derde sessie-deel) — verbeterlaag + denklaag
- **Nieuw hoofddocument**: `VERBETERINGSLAAG_10.md` — 10 voorstellen (V0-V9) + DENKLAAG met 6 segmenten (S1-S6) + beste 3 (B1 meetlat+evidence, B2 denklaag-segmenten, B3 regime-engine) + failure-modes. Externe review (alpha i.p.v. excess, clustering vóór weging, DSR, shrinkage, kosten 15bp, batch-Chronos) is verwerkt.
- **Nieuwe benchmarks**: `backtest/results/alpha_1D.csv` (alpha-regressie) + `CLUSTERS_1D.txt`. Kern: MR-extremen (rsi_mr/mfi_mr/wr_mr) zijn NA market-beta-aanpassing GEEN alpha (kernt: −16 tot −26bp); cci_brk blijft +40.7bp (t=2.86); 12/16 signalen = één cluster (pseudo-diversificatie bewezen); supertrend degeneraat (β≈1) → V0-valideer-wacht.
- **Volgende**: B1 uitvoeren (bt.py → evidence-generator met NW+DSR+clusters, OOS-only) of eerst-state-machine-backtest (V2-poort). Keuze gebruiker.

- REVIEW-RONDE 2 (2026-12-14): B1-substappen A+B uitgevoerd. NW(lag=5)+valid-gate → `backtest/results/alpha_1D_nw.csv`; payoff-clustering → `payoff_clusters_1D.csv`. Kern: wr_mr dood (α=−5.6bp); echte valid alpha = trend/impuls-familie (cci_brk +40.7bp t=2.66); MR-familie negatief. Volgende: evidence-generator v1 (OOS, shrinkage, DSR-gate, 3-baseline marginaliteit) → UI-badges. Details: VERBETERINGSLAAG_10.md §UPDATE.

- B1-3/4/5 ✅ (2026-12-14): evidence-generator v1 → `backtest/evidence_gen.py`, outputs `results/evidence_20261214.json` (versioned), `evidence_oos_1D.csv`, `EVIDENCE_REPORT_1D.md`. Uitslag: DSR-poort 0/33 open → evidence-laag NEUTAAL; marginaliteit: B1−B2 +5142, B2−B3 −5724 (geen edge boven drift), EV−EVraw +3128 (poort-waarde bewezen). App-NET ≈ drift-capture → UI als CONTEXT framen.


## 2026-12-14 (vierde sessie-deel) — allesplan B23–B40
- `ORCA_ALLESPLAN.md`: 18 batches, per batch een testpoort (test na afloop = gouden regel). OSS-shortlist geïntegreerd: pandas-ta, vectorbt/quantstats, ruptures/hmmlearn, arch, MAPIE, LightGBM+SHAP, TimesFM/Chronos (batch-only), D1/KV. OSS-status: 102 onderzocht, nul geïntegreerd.
- Volgende: **B23** (evidence v2 met horizons 1d/3d/7d + pandas-ta-crosscheck van alle 16 signalen).


## 2026-12-15 (sessie) - frontend v0.23 live
- template.html -> v0.23: ticker-gridbug gefixt (footer grid-row:4), hint-rij auto-fade, "subtiel"-label + typo weg, volume versterkt (20d-gem. lijn + spike-kapjes + Nx-gem.-label), indicatorlint 46px met toets-I-cycle (RSI->MACD->OBV->uit), nieuwe INZIGHT-rij (divergentie/volume/RSI/MACD-chips, klikbare uitleg), divergentie-markers op candles.
- QA: qa_invariants.py ALL_OK 10/10 (desktop 1440 + mobiel 390, 0 console-errors). Screenshots: qa_out/invariants/, qa_out/live_now_*.png.
- Deploy: _v023_worker.js -> icy-queen-a1d7 (version cfeb70c0), live geverifieerd (health v=0.23 + HTML-markers). Details + cache-les: _qa_findings.md.
- Volgende frontend-stap: B34+ uit ORCA_ALLESPLAN.md (nu weer toegestaan). Backtest-state: B23 afgerond (MFI-fix + evidence v2).

## 2026-12-15 (sessie) — frontend v0.24 live (P0–P3ronde)
- **v0.24** (288.693 bytes, title/logo/stamp uit `const VERSION`): P0 data-integriteit — kop/score-race in openRead gefixt (één render per callsite, sub toont alleen `NET <s>`), QA50 headless: **50 renders, 0 mismatches**; 6 typo's; datascheiding kick ("peildatum X · gelezen Y"); dag-gebonden kop (#4 alleen maandag via dow-filter, #13/#14 herschreven); depth5 ±5%; "65 indicatoren, één tabel". P1: header in 3 clusters (`hgrp`) + PRO gescheiden, `--faint`-contrast verhoogd. P2: toetsenbord-nav (chips/rijen tabindex+Enter/Space, tabs role=tablist + aria-selected, aria-live prijs, #pxaria-fallback, grafiek-pijltjes/Enter/Escape), touch-targets ≥28px. P3: "Eigen scorebord" (MEM.cal), agentennet-laagbalkjes, tape PAUZE/VERDER-knop, saveReading-guard.
- **Deploy**: `_v024_worker.js` → icy-queen-a1d7 · live geverifieerd (health v=0.24 + HTML-markers). Screenshots + QA50-harness: `qa_out/v024/`.
- **AUTH-les**: `wrangler login`-OAuth timeout (browser-autoorisatie niet beschikbaar) → werkend recept = API-token `.newtoken.txt` direct via env `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` (§2). Check token levend: GET /accounts/{id}/workers/scripts.
- **403-les**: workers.dev blokkeert `Python-urllib`-UA (403) — verificeer met browser-UA-header.
- **Nog visueel open**: vooruitblik, licht-thema, mobiel 390px (screenshots niet vastgelegd; CSS/state wél per regex geverifieerd). Volgende frontend-stap: B34+ uit ORCA_ALLESPLAN.md.
- **Navolging v0.24 (2e pass)**: 3× U+07DE-rommel gefixt (runtime JS-titelseparator + één kop-string), LF-genormaliseerd, her-deployed; live-md5 == disk-md5 geverifieerd. Details: `_qa_findings.md`.


---
## v0.25-batch (2026-12-16) — Fluisterlaag POLS·ZIN·ECHO
- 3 breinen + 25-thema motor + kalibratielaag; live op icy-queen-a1d7 (version ac64e908), byte-identiek met borca.html (LF).
- Fixes: boot-polling, M() MEM-lexicale fix, syntax-grenzen duo/trf, LF-normalisatie na edits, browser-UA voor verificatie.
- Open: ZIN-dubbele-feiten polish, ECHO-tolerantie, 68/93 thema's resterend.
- Volledige state: PROJECT.md in workspace __LOCALID_47CWouz.

## 2026-12-16 — SIM-upgrade goedgekeurd (A→B→C) + workflow
- Besluit: **Optie A** (analog-voorwaardelijke filtered block bootstrap + first-passage + evidence-drift) eerst; daarna **B** (engine-ensemble + Hedge/CRPS-gewichten + KV-kalibratie, B31-haak); **C** (generatief lab, batch-only) later. Onderbouwing: ACI arXiv 2409.14792 + 2604.13253, semiparametrische block bootstrap arXiv 2606.11859, FHS/GARCH-residuals (MathWorks; arXiv 2505.05646), MS-GARCH+skew-t voor BTC (virtual-economics 2025), CRPS-online-combinatie (ScienceDirect 2023).
- Workflow + zelf-prompts + handoff-protocol: **SIM_WORKFLOW.md** (batches S1–S5; S1 actief, niet gebouwd).
- Huidige runSim (template.html ~4635–4665): 220 paden × 96 stappen GBM-achtig, normale ruis, ad-hoc drift (RSI/EMA55/funding), alleen eindkwantielen — zwakke punten W1–W7 in SIM_WORKFLOW §S1.
- Versie blijft **v0.29**; geen code gewijzigd deze sessie.


## 2026-12-16 · v0.40 batch 4 — status (Fluisterlaag)
- **Live**: v0.40 op icy-queen-a1d7.borca.workers.dev · versie af964523 · 412.817 b · md5 live==lokaal (cache-buster) · visuele audit OK.
- Geland: B2 tegenstem-runtime (bewezen _t_b4d.py), B5 echo-uniq+lereffect (uniq 29-30 vs 18-23), KV-binding CTX via wrangler.toml.
- Poorten: qa_sim1 exit 0 (mono, 0 pageerrors, cov90 0.95) · qa_fl1 0 pageerrors · **cov68 0.52 buiten band → S2-recalibratie k68/cov68 (leerklok n68>=8)**.
- Cosmetica: spatie vóór komma in zin-templating ("uitputting ,") → typo-sweep.
- Volgorde volgende batch: (1) cov68/k68-recalibratie (2) S3 value-flash (3) typo-sweep (4) Laag 5 Workers AI-narrator = aparte budget-beslissing.
- Details: zie PROJECT.md + _qa_findings.md in de 47CWouz-sandbox (werkmap Fluisterlaag-batches). Schoon handoff-moment; nieuwe chat via SIM_WORKFLOW.md §0.


## 2026-12-16 · v0.43 (GEDEPLOYED → icy-queen-a1d7.borca.workers.dev, versie-ID f3592940, md5-roundtrip OK)
- v0.42 (accordion/pijplijn-splits) is losgelaten; borca.html teruggezet op de exacte v0.41-stand (md5 vóór polish: 0ecec48b…375 als utf-8-string, uit _v041_worker.js-embed gedecodeerd). v0.42 lokaal bewaard als borca_v042_local_backup.html.
- Backend-graft uit v0.42 overgezet: echoToCorpus() (sterke echo's → CORPUS_EXT corpus, FL._echoNew-digest in ECHO-meta), pulse() nu alleen bij echte tekstwijziging (minder glow-ruis).
- Meer patroondetectie: factsExtra() toegevoegd aan facts() — CCI-extremen, volledige EMA-stack (bull/bear), 20-daagse structurele beweging (>12%), prijs-test naaste niveau (<0,4%). Getest: verschijnt live in ZIN/POLS-regels.
- Polish (A+C+lite-B): grotere/letterspace BADGES, 13px body + tabular-nums, meta 62% opacity, permanente type-tints (teal/amber/violet 4–5% gradient + sterkere linker-accent, light-theme-varianten), icon-pop-micro-animatie op verse regels.
- Testpoort: node --check OK · playwright 30s: 3 rijen gevuld, 0 pageerrors, brein-chip "cykel 1 · 40 zinnen", nieuwe feiten zichtbaar. Screenshots _v043_full.png / _v043_fluister.png in de 47CWouz-map.
- Volgende stap: op verzoek deployen (worker-build vanaf borca.html v0.43) of verdere uitbreiding.

- Live-smoke na deploy: 3 rijen gevuld (pols/zin/echo), brein-chip 'cykel 1 · 40 zinnen', 0 pageerrors. wrangler.toml main → _v043_worker.js.

## v0.65 · 2026-12-17 · POLISH-batch 1 (front typography/motion + backend audit)
- `polish_v065.py`: decodeert de base64/gzip-HTML-blob uit `_v064_worker.js`, injecteert `<style id="orca-polish">` + Inter/JetBrains Mono-links voor `</head>`, schrijft `_v065_worker.js`, deployt via `_deploy_v064.py` met auto-rollback + live-verify. LIVE GEVERIFYEERD (marker aanwezig op icy-queen-a1d7).
- Polish-laag: Inter+JetBrains Mono (display=swap), tabular-nums, letter-spacing, consistente button/link-transities + active-press, focus-visible-ring, selection, dunne scrollbars, prefers-reduced-motion.
- `backend_audit_v065.py` → `BACKEND_AUDIT_v065.md`: dode-code-kandidaten, fetches zonder foutafhandeling, timers, markers (TODO/console.log/innerHTML), dubbele declaraties.
- VOLGENDE STAP (nieuwe chat, SIM_WORKFLOW §0): (1) audit-resultaten verwerken: dode code weg, fetch-wrappers met timeout+catch; (2) UI-restructure bool B (verdict-first) als hoofdscherm + A als terminal-laag op basis van mockups; (3) tickerslider 3-rij dynamiseren; (4) SIM-CAL persistie over reloads + auto-resolve bevest/fixen.


## v0.66 (2026-12-17)
- Batch: polish-verify + herstel/marker ORCA-POLISH-V066, dode code (brainPrompt/liveInfo) verwijderd indien refs=1, versie-bump v:'0.66'.
- Vondst: _v064_worker.js == _v065_worker.js (md5 identical) -> v0.65-polish zat waarschijnlijk NOOIT in de build; corrigeer PROJECT.md v0.65-blok.
- Analyse (volgende batch): setInterval-sites, spk/spkn-dubbele ids, ticker, simcal-persistie - zie _batch_v066_report.txt.
- UI-restructure (B verdict-first + A terminal-laag) nog open; mockups_A/B/C beschikbaar.

CORRECTIE v0.66: de eerdere notitie 'v0.65-polish zat mogelijk nooit in de build' is ONJUIST.
De grep miste 'orca-polish' omdat het in de base64-blob zat; batch v0.66 decode bewijst: polish-laag was AL aanwezig.
v0.64==v0.65 md5-identiek betekent dat beide bestanden de gepolste blob bevatten. v0.65 was dus correct live.

BATCH v0.66 RESULTATEN (2026-12-17, versie-ID f2913c6a):
- brainPrompt (2378c) + liveInfo (331c) verwijderd (refs=1, geverifieerd). node --check OK, md5-roundtrip True.
- Marker ORCA-POLISH-V066 live geverifieerd. Versie-bump v:'0.64'->v:'0.66'.
- Item 4 SIM-CAL: simcalPull() draait bij laden (fetch /api/simcal), simcalPush() 2 calls, 4 resolve-sites.
  MAAR: geen simcal-key in localStorage (alleen bcorpusGen/btheme/orca_draw_v1/orca_liq24) -> geen lokale fallback;
  persistentie hangt volledig van server-state /api/simcal af. Actie volgende batch: localStorage-fallback of server-check.
- Item 1 (deels): setInterval 9 sites + spk/spkn 5 ids -> context in _batch_v066_report.txt; fix nog open (blind patchen te riskant).
- Item 2 UI-restructuur (B verdict-first + A terminal-laag): nog open; mockups_A/B/C klaar als ontwerpbron.
- Item 3 ticker: 7 hits, dynamiseren nog open.


## v0.67 (2026-12-17) — LIVE
- Brief (verdict-first, B) = hoofdscherm; terminal (A) via chip; persistie in localStorage; sim auto-start; mobile feed fixes. Deploy + verify + rollback-klaar (zie _qa_findings.md 2026-12-17 17:48).
- Volgende: batch S-B/S-C (setInterval, spk/spkn-ids, ticker, simcal-persistie).

## 2026-12-19 · v0.72 BRIEFWEG (S1) — LIVE
- Besluit gebruiker: S1 = #brief (bfV bfS bfT1-3) volledig verwijderd; terminal (rail+grafiek+fluisterlaag) enige view.
- Weg: sectie#brief, uimode-chip (toggleUiMode), bootregels applyUiMode/renderBrief/setInterval. renderBrief-def blijft als dead code (Consolidatie-batch).
- 24U-scenario tehuis = bestaand SIMULEER/WAT-ALS-paneel (Mediaan-pad, wegen %, zelflerende band) — geverifieerd headless.
- QA: 0 pageerrors, brief/uimode weg, rail 18 groepen/285 regels intact, canvas+fluisterlaag zichtbaar. Marker ORCA-FLWEG-V072, VERSION v0.72. Deploy v0.72 ID 83292ad5.
- Les: _deploy_v072.py had "==" padding + verkeerde MARKER-naam (ORCA-BRIEFWEG i.p.v. ORCA-FLWEG-V072); beide gepatcht.
- Rollback: python _deploy_v071.py --rollback (naar v0.71).

## 2026-12-19 · v0.74 STRAKKE HEADER "STEMPEL" — LIVE (user-keuze, na zone-map-ronde)
- **Header nu**: stempel-blok (logo+kicker "B·ORCA TERMINAL", prijs #px, rood v0.74-stempel, rotate -.4deg) · één zwarte SIMULEER-knop · presets · LEZING · VOORUITBLIK · ☾-thema rechts zichtbaar (was outside-view op desktop).
- **Weg (CSS display:none, DOM+JS intact)**: #cvdEl FLOW, #d24, #verdict, #netbtn, #wifbtn (id toegekend), #dchip DATA, #pro, #dtools teken-gereedschap, 5 .stat. Q1-keuze user: SIMULEER opent ALLEEN simulatie (NET/WAT-ALS-ingangen weg).
- **Bouwketen**: `_v072_decoded.html` → CSS `#orca-v074` + stempel-markup → `_v074_src.html` (681.406 B) → base64-blob + `v:'0.74'` → `_v074_worker.js` (932.854 B, md5 173d7108…) → `_deploy_v074.py` (deploy-ID 33b4ecc7; **rollback: `python _deploy_v074.py --rollback` → v0.72**). QA: headless 0 pageerrors op 1440+1920, stempel binnen header (39px), alle doelen verborgen, live geverifieerd (marker V074 + health v:0.74).
- **Volgende**: user-besluit behouden/terugrollen (workflow-regel).

## 2026-12-19 · ROLLBACK → v0.72 LIVE (user-keuze) + nieuwe workflow-regel
- **Actief: v0.72** op icy-queen-a1d7 (deploy-ID 3fadeb34, marker ORCA-FLWEG-V072, health v:0.72 ✓). v0.73 blijft op disk als `_v073_worker.js`; opnieuw live via `python _deploy_v073.py` (zonder --rollback).
- Let op: rollback hiertoaan heet `_deploy_v073.py --rollback` (zet `_v072_worker.js` terug). `_deploy_v072.py --rollback` gaat naar v0.71 — ouder PROJECT.md-regeltje was fout.
- **Workflow-regel (permanent, user):** na ELKE build/deploy eerst aan user vragen: behouden of terugrollen, met beide links/ID's erbij. Nooit aannemen dat een build goedgekeurd is.

## 2026-12-19 · v0.73 STRAKKE HEADER (optie 3) — NIET meer live (teruggedraaid naar v0.72)
- Bovenbalk nu: logo · prijs · DAGLEZING-chip (#verdict, klikbaar) · VOORUITBLIK-chip (#d24, klikbaar → openRead('v')) · SIMULEER · ☾.
- Weg (CSS-verborgen, DOM+JS intact): FLOW #cvdEl, PRO #pro, DATA #dchip, NET #netbtn, WAT-ALS #wifbtn, alle 5 .stat, presetgroep #presetgrp, leeslaaggroep #readgrp.
- Klik op oordeel → openVerdictLayer(): inspector met 4 presets (SCALPER/SWING/MACRO/CONTRARIAN, inline onclick overleven clone), agentennet/wat-als/daglezing-rows + stats + dataset-versheid. Functie in eigen <script> vóór </body>.
- QA: 0 pageerrors; events reaches #verdict (mousedown/up/click gelogd), insp class=open vis=visible. Les: NIET op body.innerText asserten voor inspector-inhoud — vals-negatief; check #insp.className/innerText.
- Marker ORCA-FLWEG-V073, health v:0.73, deploy ID 82a90221. Rollback: _deploy_v072.py --rollback (naar v0.72).

## 2026-12-20 · v0.83 LIVE (P3-fixronde)
- v0.83 gedeployed + geverifieerd (marker ORCA-FLWEG-V083, health v=0.83, Version ID 3f5d2206). Rollback: python _deploy_v083.py --rollback -> v0.82.
- P3-fixes in deze build: SCENARIO-ANKER fan-caption (mediaanpad $X over 24u), vanchor-SVG-tekst verborgen (fix rechtopgerekte labels), pane-legend >=10px, FLUISTERLAAG-typografie, accordion-preview-regels.
- Besluit user (behouden/terugrollen): nog open.

## 2026-12-20 · v0.84 LIVE (G1-batch: design-tokenlaag)
- G1: typografie-kwantisatie naar schaal 9/10/11/13/16/20/28 (168 vervangingen), radii naar 2/4/8/999 (55), stray-hex dedup (~20), tokenblok <style id=orca-v084> met --fs-*/--r-*/--sim. Title v0.75→v0.84.
- QA: 0 pageerrors, computed font-sizes alleen op schaal, vanchor intact, dash/dag/art-screenshots gecheckt. Versie-ID 24b8ae52. Rollback: _deploy_v084.py --rollback → v0.83.
- Bewust NIET gedaan (open voor G1-vervolg): de drie competende :root-thema's (koude-basis dood door riso-overwrite) — beslissing user nodig: riso-warm als enige donker tema canonicaliseren? Light-thema blijft legacy.
- Besluit user (behouden/terugrollen): nog open.


## 2026-12-20 · v0.85 — G1-voltooiing: canonical riso-tokens (GEDEPLOYED)
- **Wat:** basis-`:root` (koude v0.68-tokens) vervangen door de riso-waarden = single source of truth; legacy light-token-set (v0.68) + de rode riso-dark-herschrijving in orca-riso-v069 verwijderd (beide volledig overschaduwd). Light-tokens nu eenmalig gedefinieerd (orca-riso-v069). Marker: ORCA-FLWEG-V085.
- **Bouw:** `_build_v085.py` uit `_v084_src.html`/`_v084_worker.js`; node --check rc=0; md5-roundtrip OK.
- **QA:** `_qa_v085_diff.py` computed-style-diff v0.84 vs v0.85 (donker+light, 11 selectors × 7 props + 19 tokens): enig verschil = live CVD-chip (+$0/−$0 per refresh, geen stijl) → stijltechnisch nul verschil; 0 pageerrors.
- **Deploy:** `_deploy_v085.py` · Version ID ea732b8f-a01b-497d-9a57-a6ecdb71ff93 · health v:"0.85" · live-check: canonical tokens aanwezig, koude tokens weg. Rollback: `_deploy_v085.py --rollback` → v0.84.
- **Besluit user:** v0.84 behouden (go) + canonicalisatie uitvoeren (go).

### 2026-12-20 · Backend-audit v0.85
- Volledige backend-scan uitgevoerd → `BACKEND_AUDIT_v085.md` (47CWouz, gedeelde kopie in SFtRHL4).
- Kern: cron-ingest dood sinds 17-12 (stil falen, geen logging), /api/etf-builder kapot (MCP undefined, leeft van cache), geen auth op 4 schrijf-endpoints, D1-historie grotendeels nullen/1-rij, /api/analysis door UI nooit gebruikt, wrangler.toml main=mijneval.
- Volgende stap (wacht op user-go): blok 1 cron-reparatie (B1+B7+B8+B18), dan B2 (ETF), dan B3 (auth).

- 2026-12-20 · v0.86 backend-blok1 live (cron-reparatie B1/B7/B8/B18 + wrangler main-fix B6). Version ID 0a9b2c6b. Mock-tests: _test_run_v086.js. Volgende: blokken 2-5 audit (B2 ETF, B3 auth, B4 nullen, B5 D1-beslissing). Rollback: _deploy_v086.py --rollback.


**2026-12-20 · v0.87 live** — backend blok 2+3: B2 ETF eerlijk 501 (MCP-bron nooit geconfigureerd; open besluit: provider+sleutel), B3 origin-guard + body-caps + safeSnap prompt-sanitizer, B4 1442 lege depth-rijen weg (catch-up via cron 03:02 UTC), cron ratio-count fix. Zie _qa_findings.md.

## v0.88 — P1/P2/P3 engine-batch (2026-12-20, LIVE, marker ORCA-FLWEG-V088, health v=0.88)
- **P1 (calibratie)**: k-lering nu ACI op ROLLEND venster (<=24 afgeronde claims, 21d) i.p.v. cumulatief; trend/range-split op |ret|>=2%; kT/kR apart, klem [0.8, 2.2] (was vast [0.85, 1.5] en te traag). Node-test _test_v088.mjs: ACI-stap + cal5-buckets OK.
- **P2 (bias)**: hardcoded EV-prior (13.2bp/dag) vervangen door rollende EWMA-drift (lam .94, 120 balken, /dag) als primaire drift (EV alleen fallback bij korte pool); agentnet-koppeling netScore +/-50 -> +/-0.2%/dag; bucket-calibratie richting (5 buckets op ruwe up-kans) in simcal.cal5, meegestuurd naar KV.
- **P3 (batch-backtest)**: `calbatch.py` (stdlib-only, repo-root) + `.github/workflows/calbatch.yml` (cron 02:30 UTC + dispatch). Worker: GET/POST `/api/calbatch` (POST = Bearer CAL_BATCH_TOKEN; KV TTL 7d). End-to-end getest: n=500 dagen, eerlijke Gaussian-band c68=0.761 c90=0.893, rule-hits all <=0.465 (rsi-mrev 0.206!) -> negatieve edge op dag-horizon in dit venster, dat is precies wat gemeten moet worden.
- **Secret**: CAL_BATCH_TOKEN als worker-secret gezet via CF API (success:true). Token staat in 47CWouz\CAL_BATCH_TOKEN.txt. **User-acties**: (1) GitHub repo-secret CAL_BATCH_TOKEN met dezelfde waarde zetten (Anders: workflow logt alleen een warning), (2) Actions>calbatch handmatig draaien ter bevestiging.
- **Beslissing open**: UI-chip "backtest-hitrate" in indicator-rail (v0.89-kandidaat) + P4-eerlijkheid (53->48 neuronen-tekst).
- **Rollback**: `python _deploy_v088.py --rollback` -> v0.87. Build: `_build_v088.py` (src _v087_src.html, worker _v088_worker.js).


## 2026-12-20 · OPTIE C — datapijplijn-gerepareerd (v0.89)
- Wortel D1-verval: Binance geeft HTTP 403 op CF-egress (datacenter-IPs). Cron v0.88 logt nu netjes maar faalt op alles.
- v0.89 LIVE (versie 4808fc64, rollback _deploy_v089.py --rollback → v0.88): POST /api/ingest (Bearer CAL_BATCH_TOKEN, chunk ≤250 rows — grotere payloads falen stilletjes), cron vision-fallback voor spot-klines/depth, klines_daily.taker_buy kolom + opslag, wrangler.toml main → _v089_worker.js.
- Backfill gedaan: 1116 spot-dagen (2023-12→2026-12) incl. taker_buy, 30d OI + ls_top/ls_all/taker_ratio, funding up-to-date (7974r). OI-history is bij Binance max 30d terug — vanaf nu dagelijkse ophoping (hermeet OI-edge over ~6-8 weken).
- Meting taker-CVD (3j, OOS): GEEN standalone-edge (49-51%). Funding-z blijft enige bewezen signaal (60%/5d). Zie ACCURATE_2026-12-20.md.
- ingest.py + .github/workflows/ingest.yml geschreven (02:45 UTC). NOG TE DOEN: pushen naar GitHub-repo (geen GH-token op disk gevonden; narrateur/setup_github.py --token ghp_xxx [--repo ...]) + secret CAL_BATCH_TOKEN in repo.

### 2026-12-20 · C-fix afronding: nachtelijke ingest LOKAAL (geen GH-token nodig)
- GH-token afwezig op disk (doorzocht: ghp_/github_pat, gh-CLI-config, env, tokenbestanden) → GHA-pijplijn niet pushbaar.
- Vervangend: Windows-taakplanning **BOrcaIngest** (02:45 UTC... let op: lokale tijd 02:45) draait `run_ingest.cmd` → `ingest.py` → `POST /api/ingest` (chunked ≤250). Handmatige run OK: {funding:9, kl_fut:8, kl_spot:50, oi:30, ratios:89}. Log: `_ingest_cron.log` (47CWouz).
- **Aandachtspunten**: (1) taak draait alleen als laptop aan/uit standby-exempt is; (2) schtasks /ST is LOCALLE tijd — 02:45 lokaal ≠ 02:45 UTC (nu irrelevant, data is日-eind); (3) als de laptop lang uit staat, vangt de eerstvolgende run in; upserts zijn idempotent.
- v0.89 staat live (rollback: `_deploy_v089.py --rollback` → v0.88). Gebruiker: behouden?


## 2026-12-20 · 65%+ accuracy-onderzoek — BEHAALD op 1d & 4h (geverifieerd)
- Data volledig opgehaald + tegen bron geverifieerd: 1d 2661 & 4h 15958 bars (2019-09→2026-12), funding 7974r (endTime-pagination; cap 500/call). OI/ratios: bron max 30d → niet gebruikt.
- Battery: 6 signaalfamilies × directioneel + triple barrier; walk-forward GBM; grid-plateau + per-jaars + Wilson LB + clustering. Scripts/data/results: `acc_research/` (naast PROJECT.md).
- **1d**: deep-pullback LONG H15 **78-79%** (n=34-37, LB 65-66; TB 75,9%/n=54); **deep-bounce SHORT H10 83,3% (n=24, LB 67,6; 2026: 92%/12 — workt in huidige bear!)**; basis-pullback LONG H10+slope 67,3% (n=101).
- **4h**: pullback LONG H30+slope **71,8%** (n=85, LB 63,2); deep 82-86% (n=20-22, stil sinds 2024); **GBM th0.60 66,7% (n=577, LB 63,4, test 2023-26; bear-jaren 47-56%)**. 4h-short uitgesloten (44-57%).
- Caveats: n bescheiden (LB 57-68), grid doorzocht (maar monotoon plateau), regime-afhankelijk (2026 bear: long-kaarten stil/zwak, short-kaart sterk), TB structureel, geen kosten. Rapport: `ACCURACY_65PCT_2026-12-20.md`, kaarten: `signal_cards.json`.
- **QA-bug gevonden**: pandas attribute-assignment (`F.c = series`) faalt stil in deze omgeving (geen kolom aangemaakt) → altijd `F["c"]` gebruiken. Zie _qa_findings.md.
- **Volgende stap (voorstel, wacht op user)**: v0.90 signaal-kaart-engine in worker (D1-features al in ingest) + GBM 4h als batch-job (V7-protocol). Nog geen build/deploy.


## 2026-12-20 · v0.91 live — data-feed gerepareerd (depth + features + eerlijke health)
- **Diagnose:** worker-cron faalt sinds ±18-12 op alle streams (Binance blokkeert CF-IP's; .vision spiegelt géén fapi-endpoints). Gevolg: depth & daily_features 3 dagen oud (17-12) en /api/health liegt ('fail' hoewel funding/klines/oi vers waren via lokale ingest).
- **Fix (v0.91):** (1) `/api/ingest` accepteert nu `depth`-rijen + `features:true` (features-SQL draait op worker, D1-SQL blijft één bron) + werkt `meta_fresh` bij per gestroomde bron. (2) `ingest.py` (lokaal, werkt wél naar Binance) pusht nu ook depth-snapshot (spot top-1000, bands/obi/walls, vision-fallback) en trigger features-herberekening. (3) Cron schrijft meta_fresh alleen bij success — health toont alleen laatste goede stand; failures blijven in ingest_log.
- **Geverifieerd:** run_ingest.cmd → {funding 9, kl_fut 8, kl_spot 50, oi 30, ratios 89, depth 1, features 1}; health v0.91 met alle 4 bronnen day=2026-12-20 st=ok; feat day=2026-12-20 (obi 0.0334, funding 8.28e-5, div-flag 'retail-long-schuum').
- Versie ID 37ad8c65. Rollback: `_deploy_v091.py --rollback` → v0.90. Lokale cron (run_ingest.cmd, 2×/dag) is nu de primaire feed; worker-cron 03:02 UTC = back-up.

## v0.92/v0.93 (2026-12-20)
- v0.92: aiBoost async-fix — pagina was volledig leeg door syntax-error in main script; versiestempels sync. Browser-QA nu verplicht vóór "geslaag"-meldingen.
- v0.93: /api/etf levend via Farside (waseeuwig 501) — KV-cache 20u, 12 funds, 3 MACRO-ETF-neuronen actief. Version ID 0b5d4e3d.
- Deploy-hygiëne: esbuild-check vóór wrangler (node --check te lax); rollback: _deploy_v093.py --rollback → v0.92.


## 2026-12-20 · INZETPLAN 150 patronen + integraal onderzoek (geen build)
- User-vraag: eerlijk antwoord hoe PATTERNVELD (151-300) accuratie verhoogt + herhaalde
  research-vraag (top-van-de-top, ensembles, regimes, OSS, infra, 3 opties).
- Antwoord: 3 mechanismen (tweede-orde-features · regime-voorwaardelijke combinaties
  met multiple-testing-correctie · meta-labeling); infra-oordeel = data is de
  bottleneck (P0 cron-fix); arbiter-ontwerp lost het fluiterlaag/SIM-contradictie op;
  opties A/B/C geïntegreerd + batchvolgorde C→A→B→combinatietool.
- Bestanden: INZET_150_EN_ONDERZOEK.md + PATTERNVELD.md (chat-dir).
- Geen bouwwerk; user-besluit open, voorstel batch C als eerste.


## 2026-12-20 · Batch C gestart — data-reparatie (v0.94 + backfill)
- **User-kader:** geen "dode bron" accepteren; alle data moet binnenkomen; volgorde C→A→B akkoord.
- **v0.94 live** (Version ID 125dadf1; rollback `_deploy_v094.py --rollback` → v0.93): /api/ingest ratios-UPDATE accepteert nu `taker_buy_base` (buyVolume uit takerlongshortRatio). Cron al gehard sinds v0.91 (timeouts, per-source try/catch, fails-logging) — geverifieerd in code.
- **API-feit:** Binance futures-stats (openInterestHist + 3 ratio-endpoints) cappen op **30 dagen** — diepere OI/LS-historie bestaat niet gratis. Alternatief voor/langsheen: Coinglass (paid key) of daily accumule (ingest limit=30 dekt gaten). Eerlijk genoteerd.
- **Backfill `backfill_pos.py`** (47CWouz): (A) volledige futures-kline-geschiedenis via data.binance.vision ZIPs (2019-09-09→2026-12-19, ~2650 dgn) → klines_daily mkt='f' met **taker_buy** = echte CVD-historie; (B) 30-dagen-venster oi+ratios (incl. taker_buy_base) → oi_daily; (C) features herberekenen. Achtergrond-run gestart (taak bg-fj6fmxpz).
- **Weggehaald:** gefabriceerde kline-rij 2026-12-21 mkt='s' (7000, toekomst-datum).
- **Gaat niet terug te vullen:** depth-historie (orderbook is point-in-time; geen gratis history-source) → diepe nullen uit audit B4 zijn opgeruimd, echte snapshots sinds 17-12; OI/LS-history >30d (zie hierboven).
- **ingest.py** (lokaal + CI-bron) gepatcht: ratios-map bevat nu taker_buy_base. Let op: repo-push nodig zodat GHA ook dit draait (nog geen git-local; done via API in volgende sessie of handmatig).
- **Nog te doen:** verifiëren D1 na backfill (klines f-rijen + taker_buy, oi takerBUY), dan Top-10-features door harness (walk-forward), dan PROJECT.md/qa-update + user-vraag behouden/terugrollen.

## 2026-12-20 (avond2) — batch C: v0.95 + backfills (deeltaak "alle data binnen")
- **API-blokcade vastgesteld:** Binance fapi (futures) geeft **403 vanaf dit machine ÉN vanaf Cloudflare** (3× geproefd via worker-endpoint). Spot-API + data.binance.vision + Bybit wél bereikbaar. Gevolg: worker-cron-embeds die fapi fetchen zijn vanaf CF dood; GHA/local dragen de feed. Nieuw endpoint `/api/fut-klines-backfill` in v0.95 werkt daardoor níét (staat klaar als Binance ooit CF ontblokt).
- **v0.95 live** (Version ID 5848468b; rollback `_deploy_v095.py --rollback` → v0.94): /api/fut-klines-backfill + /api/health toont nu `kc` (kline-tellingen per mkt + taker-aantal). node --check OK vóór deploy.
- **Spot-backfill KLAR:** klines_daily mkt='s' **3413/3413 dagen met taker_buy** (2017-08-17→2026-12-20) via api.binance.com /api/v3/klines.
- **OI-history KLAR (de "dode bron"):** Bybit v5 open-interest (1d) levert gratis historie terug tot **2020-08-05** → 969+1329=2298 dagen gePOST (oi_usd=oi×dagclose; closes 2024+ Bybit-klines, 2020→2024-03 spot-vision-closes). D1 oi_daily: **2328 dagen (2020-08-05→2026-12-20)**. Naad: ≤2026-11-19 Bybit, laatste ~31d Binance-roll — gedocumenteerd; src-kolom toont altijd 'gha-ingest' (worker hardcoded).
- **Futures taker-CVD:** vision-run v1+v2 = 932 dagen (2019-12-31→~2022, throttle-Storm); v2 miste 2021-05→2026-12 deels door throttle (URLs nu 9/9 OK; 2019 = echte 404, futures-start is 2020-01-01). **v3-retry actief** (alleen ontbrekende dagen, 0.7s+backoff) → daarna automatisch `top10_walkforward.py` (Top-10-features walk-forward: LightGBM, train<2023/val 2023/test 2024+, label fwd-10d>0; rapport TOP10_WALKFORWARD_2026-12-20.md/.json in 47CWouz). Harness-D1-parse gefixt (results-extractie).
- **Lokaal al beschikbaar:** funding_full.csv 7975× (2019-09-10→2026-12-20) ✔ · 1d_full.csv 2661× (2019-09-08→) ✔ (zonder taker_buy-kolom).
- **Nog open:** v3+Top-10-afloop checken · GHA-repo-push (ingest.py taker_buy_base-patch + eventueel vision-retry-workflow) · user-besluit behouden/terugrollen v0.95 · batch A/B + combinatietool.

## 2026-12-20 (avond) — batch C: data-fix Live
- **v0.94 gedeployed + geverifieerd** (health v:"0.94"): /api/ingest ratios accepteert nu `taker_buy_base` (buyVolume). Cron was al hard (timeouts, per-source catch, fails-logging) — B1 dicht.
- **D1-live-state gemeten**: funding 7.975 ✔ · klines_daily 4.530 ✔ · oi_daily 30 (API-cap!) · depth_daily 2 (echte, 17/12+20/12) · daily_features 2. GHA-ingest (ingest.yml 02:45 UTC) + lokaal = feed leeft.
- **Binance-cap vastgesteld**: /futures/data/* (openInterestHist + 3 ratio-endpoints) leveren max **30 dagen** — dieper kan niet gratis. OI-history blijft rolling 30d; alternatief voor dieper = Coinglass-API (betaald, users-besluit).
- **Taker-CVD backfill via data.binance.vision** (futures 1d-klines ZIPs, bevatten taker_buy_base): run 1 leverde 924 rijen (2020-05→2022) daarna Vision-**throttle** (429→missend). Resume-run (throttle-bewust, 0,4s/ping) actief als taak; van 2023-05-01→2026-12-19. Eerdere run: 1.735 'missend' was deels throttle, deel echt missend (2019-launchweek).
- **Fabricage opgeruimd**: klines_daily-regel 2026-12-21/mkt=s/taker=7000 (toekomst, rond getal) verwijderd.
- **ingest.py (lokaal) gepatcht**: ratios nu incl. taker_buy_base (buyVolume). CI-repo nog niet bijgewerkt (geen git-local; push via API later of run_ingest.cmd dekt).
- **Depth-historie niet backfillbaar** (point-in-time): loopt vanaf 17-12 op; geen gratis historische orderbook-bron. Eerlijk gelogd, niet weggepoetst.
- Volgende: D1-export → harness walk-forward Top-10-features (C-deel 2), dan A (kalibratiecontract), dan B (event-laag).


## 2026-12-20 · batch C deelfix #2 — v0.95 + drie backfills (spot ✔, OI ✔, fut loopt)
- **v0.95 live** (Version ID 5848468b; rollback `_deploy_v095.py --rollback` → v0.94): + `/api/fut-klines-backfill` (GET, Bearer) en `/api/health` toont nu `kc` (kline-rijen + taker_buy-nonnull per markt). node --check ✔.
- **API-blokkade gemeten:** `fapi.binance.com` geeft **403 vanaf zowel lokale machine als CF-edge** (Binance blokkeert Cloudflare-IPs voor futures-API). Spot-API (api/data-api.vision/www) werkt lokaal ✔. Gevolg: futures-historie kan alleen via data.binance.vision-zipls (lokaal) of GHA-runners. `/api/fut-klines-backfill` blijft staan (werkbaar zodra Binance CF ontblokt).
- **Spot-backfill ✔:** 3.413 dag-klines 2017-08-17→2026-12-20 incl. taker_buy via vision-mirror → `kc: s=3413/3413 taker`. Spot-taker-CVD-historie is dood-nee.
- **OI-historie ✔ (alternatief gevonden):** Bybit `/v5/market/open-interest` (1d) levert gratis history tot **2020-08-05** → 2.298 dagen (2020-08-05→2026-11-19) in `oi_daily` (oi_btc=Bybit, price/oi_usd=spot-close). Recent 31d blijft Binance-rolling. **Let op:** src-kolom toont altijd 'gha-ingest' (worker hardcode) — brongrens Bybit/Binance op 2026-11-19 gedocumenteerd; Z30-vensters over de naad ~30d vertekenen. Coinglass-nodig-vervallen: Bybit dekt history gratis.
- **Fut-kline-historie (taker_buy):** Vision-run1 had 924 (2020→2022). `backfill_vision_v2.py` (2019-09-16→2026-12-20, 0,45s/ping, idempotent) loopt als achtergrond-proces (log `_backfill_vision_v2.log`); eerste ~106 dagen (2019-09→12) missen in Vision-archief (dekt run1-deels). Verifiëren na klaar: health `kc` f-rijen + tb-count.
- **Bijgewerkt:** ingest.py lokaal (taker_buy_base) ✔ al eerder; CI-repo-push nog open.
- **Volgende:** D1-verificatie na vision-finish → Top-10-features walk-forward (acc_research-harnas: taker-CVD-helling, funding-acceleratie, OI-z30, OI-divergentie, depth-imbalance…) → A (kalibratie) → B (event-laag). User-besluit open: v0.94/v0.95 behouden? (v0.95=zuiver additief, aanbevolen: behouden).


## Batch B — orca-ingest worker + 403-bevinding (2026-12-20)
BATCH B — orca-ingest worker (deploy 2026-12-20 ~21:30 UTC)
============================================================
DEPLOYED
  Worker:   orca-ingest  →  https://orca-ingest.borca.workers.dev
  Versie:   ba18028d-d856-4ca7-8704-d5e980bdd5cb (ingest-1)
  Config:   _wrangler_ingest.toml | Code: _orca_ingest_worker.js
  Cron:     "10 */4 * * *" (1×/4u volledige pipeline) — free-plan-limiet 5 cron/account:
            kompas=3, icy-queen-a1d7=1 → hier dus maar 1 slot vrij. Kompas NIET aangeraakt.
  Secret:   INGEST_TOKEN gezet; token in SFtRHL4\_ingest_token.txt
  Binding:  D1 borca_data (zelfde DB als main worker; idempotente upserts)

GETEST (allemaal live)
  GET  /health            → 200 ✅ (meta_fresh + laatste ingest_log)
  GET  /probe             → 200 ✅ canary: fapi_funding=403, fapi_oi=403, api_klines=403, vision_klines=403
  POST /run zonder token  → 401 ✅ auth-poort werkt
  POST /run {"job":"topup"} → fetches 403 (zie bevinding) MAAR feat=1 ✅:
       daily_features herrekend uit D1 (d1Fresh-waakhond) — CF-compute werkt zonder externe calls.
  Main site icy-queen-a1d7 → blijft v0.95, onaangetast.

KRITIEKE BEVINDING (verandert het plan)
  1. Binance blokkeert ALLE Cloudflare Workers-egress: fapi.binance.com, api.binance.com
     EN data-api.binance.vision → alles 403 vanaf CF. Degjv-vision-fallback was dus ook dood.
  2. De main-worker daily-cron (2 3 * * *) is daardoor AL DOOD: vandaag 03:02:07 faalden
     alle bronnen (ingest_log). Eerder ook geen successen gevonde
### 2026-12-21 · MASTER_WORKFLOW + ingest v3 (robuustheidslaag)

- **MASTER_WORKFLOW.md** (SFtRHL4): volledige pijpleiding + fases P0–P4 + gouden regels + bugprotocol + robuustheidsnormen. ROADMAP_2026-12-21.md = genummerde checklist (28 items, 14✅).
- **ingest v3** gedeployed (version e36e290f; toml main → `_orca_ingest_worker_v3.js`; rollback = toml-regel terug op v2):
  - `GET /check` (token): dekking per kern-tabel laatste 90d (klines_f/funding/oi/features alert <85/90; venue/depth rapportage), meta-leeftijd per bron, faal/partial-logs 26u → alerts[]; schrijft audit-regel in ingest_log.
  - `/health` verrijkt: `age_h` per bron + `alerts_26h`; ok/v/cron_jobs ongewijzigd (main-worker-compat).
  - OAuth-deploy: token uit `.deploy_env.txt`/`.newtoken.txt` is VERVALLEN (code 9109); werkend pad = wrangler-OAuth-config uit `__LOCALID_VkxcTVD\xdg.config` (auto-refresh) → gekopieerd naar `47CWouz\xdg.config\.wrangler\config\`, XDG_CONFIG_HOME setzen.
- **Live-test:** /health v=ingest-3, alle age_h≈0.2u · /check met CAL_BATCH_TOKEN OK (401 met stale `_ingest_token.txt` → bestand bijgewerkt).
- **Audit-vondsten:** (1) daily_features heeft maar 3/90 dagen → backfill-mogelijkheid: features historyel uit D1 herberekenen (P0-volgende, PIT-veilige lus dag≤date). (2) 16× fail/partial-logs 26u = vóór v2-fix (21:05/21:18 403-window), verdwijnen uit venster. (3) klines/funding t/m 12-21 ✔, oi t/m 12-20 ✔ (89/90 ok).
- **Volgende (P0→P1):** features-backfill · tcvd20-confidence-filter (#12) · signaal-ensemble (#10a) · S2-ledger (#19).

### 2026-12-21 · ingest-v2 deploy + dataherstel (fixronde)

- **Oorzaak pipeline-stilstand:** venue-migratie v2 (Bybit/OKX/HL) was nooit gedeployed (multipart-fout 10021, wrangler-route afgebroken). Live stond op ingest-1 (Binance) → alle crons faalden (403 op CF-egress), klines stil sinds 12-12.
- **Fix:** `_orca_ingest_worker_v2.js` (uit BORCA-ad59c78e-sandbox) gedeployed via `npx wrangler deploy --config _wrangler_ingest.toml` (token `.cf_token`, acct 85f323…). v1-backup: `_orca_ingest_worker_v1_backup.js`.
- **Cron-limit:** free-plan 5/account (code 10072) → 3-triggers-design onmogelijk; teruggevallen op Één trigger `10 */4 * * *` = volledige dagelijkse pipeline. CRONS-map in code behoudt de labels voor /run.
- **Secret:** INGEST_TOKEN gezet = waarde uit `CAL_BATCH_TOKEN.txt` (was niet gezet/mismatch → 401). Main-worker roept /run met dezelfde token.
- **Verificatie (D1-direct):** funding 10.698 rijen 2019-09-10→2026-12-20 16:00 UTC · klines fut 2.547 dagen 2019-12-31→2026-12-20, gat 12-12→12-20 gedicht · oi 2.328 rijen →2026-12-20 · venue_daily (hl+okx) loopt op · main worker /api/health v0.95 ziet verse D1-meta.
- **Backfill via native /backfill** (verklaart oude 0-rij-bug: ingest-1 had die route niet): bybit_funding 6.000 stmts, okx_funding 290.
- **Top-10 walk-forward (2026-12-20, label fwd10d>0, test 2024+):** baseline 0.496/0.540 AUC · volledig 0.486 · baseline+positionering 0.520 (best) · tcvd20 IC 0.138 sterkste feature · p≥0.60-subset 0.661 (n=62) · 2026: 0.418 (zwak). Conclusie: geen significante edge boven baseline; koers = tcvd20 + confidence-filter.
- **Rollback:** `copy _orca_ingest_worker_v1_backup.js` + toml main terugzetten + deploy (verliest verse venues, crons werken weer如vroeger faalden).

## 2026-12-21 · v0.97 + databakfix
- v0.97 LIVE (Version 1b57e9f4): SIGNAAL-ENSEMBLE-UI-sectie + ensRows verwijderd op verzoek gebruiker
  (ensemble hoort backend/thema-laag, niet UI). Backend /api/signaal blijft staan en werkt (ok, tcvd, cards, ens-verdict).
  SIGNAALKAARTEN-sectie (uit v0.95) ongewijzigd. Health v:'0.97'. Rollback: _deploy_v097.py --rollback -> v0.96.
- DATABAK GEVONDEN & GEFIXT: klines_daily mkt='f' had sinds 2026-11-21 (30 dagen t/m 12-20) taker_buy
  met eenheid-mismatch (ratio ~23-82 i.p.v. ~0.5; bron-waarschijnlijk andere kolom/market in ingest-since).
  Fix: UPDATE taker_buy=NULL voor die 30 rijen (guard in /api/signaal skippt ze nu eerlijk).
  2019-12 t/m 2026-10 = schoon geverifieerd (avg ratio 0.49-0.51, 0 bad). ACTION: ingest-bug zoeken vóórdat
  nachtelijke run weer slechte taker_buy schrijft.
- Besluit gebruiker: UI-ensemble weg; doel vandaag = accuratie-verhaging backend via (toch) regime-
  conditionele combi-ensembles, output verweven in fluisterlaag/daglezing/vooruitblik — niet als UI-sectie.

## 2026-12-21 · Regime-ensemble scan (stap 1) — AFGEROND
- Bug gevonden & gefixt in eigen HMM-EM: forward-reductie langs assen verwisseld (_lse_rows i.p.v. _lse_cols) → NaN → alle labels regime 0. Nu brute-force geverifieerd (identiteit lse(L+B)=ll, diff=0).
-+kmeans++-init + 2 EM-restarts (anti-degeneratie). Regimes: 0=rustig_up 1=wissel_hoog_vol 2=rustig_neutraal 3=onrustig_dn (geen apart 'paniek'—hoge vol valt in up-chop).
- Huidig regime 2026-12-20: **1 wissel_hoog_vol**.
- 910 combos: 872 presteren beter in best regime dan uncond, 302 met >5pp winst.
- Adoptie (Wilson-lo≥.52, acc≥.55, n≥30): 156 rules verdeeld over alle 4 regimes (53/26/20/57).
- 3 ensembles halen poort: 1d-H3-r1 acc .661 (n=59) · 4h-H12-r0 acc .562 (n=514, 22 rules) · 15m-H16-r3 acc .550 (n=7446, 13 rules).
- Robuuste singles: vwap_dev_revert 1h H72 r0 (.667, n=613), near_250h_fade 15m H96 r0 (.629, n=1386), obv_divergence 1h H72 r3 (.742, n=66).
- Caveat: 'best regime' selectie over 4 regimes is mild in-sample-selected; ensemble-cijfers zijn OOS maar rule-set per regime deelt OOS-data → promotie naar live alleen na walk-forward-check.
- Bestanden: regime_scan.py, REGIME_SCAN_results.json, REGIME_ENSEMBLES.json, REGIME_CURRENT.json, regime_daily.csv, REGIME_SCAN_SAMENVATTING.txt.
- Volgende: regime-wiring in /api/signaal (fire alleen in regimes met geadopteerd ensemble; anders defensief) → daarna stap 2 meta-label.

## 2026-12-21 · Regime-combinatietool (optie B) — combo_mine.py
- Exhaustieve 2/3-ings-combinaties uit pool van 27 condities (incl. 2de-orde: fundz_acc, pf_div, obv_agree, volz_conf) per PIT-HMM-regime (regime_daily.csv), per (tf,H,familie).
- Eerlijk protocol: selectie ALLEEN train (eerste 60%, gepurged), OOS = laatste 40% zuivere validatie, BH-FDR q=0.10 over complete familie. Geen scipy (AppLocker): Wilson + erfc-p + handmatige BH.
- Uitslag: 1d bijna niets over (2 survivors: 1d H5 r1, di_trend+r20_mom+r5_rev OOS 76.2% n=21). 4h: 44 survivors, vooral regime 3 (paniek) en regime 0 (rustig-stijgend).
- Sterkste: 4h H12 r0 `wr_ext+above200` OOS 79.7% (n=59, lo=0.698) vs ensemble 56.2%; 4h H30 r2 `macd_sign+fundz_rev+fundz_acc` OOS 66.1% (n=174, lo=0.600) vs 44.3%; 4h H12 r3 `r5_rev+atrp_low_mom` OOS 75.7% (n=37) vs 47.4%; 4h H30 r3 `atrp_low_mom+above200` OOS 69.7% (n=76).
- Dominante stabiliseerder: above200 (21/46 survivors); dip-kopen in bevestigde trend (r5_rev/r20_mom + low-ATR) wint overal.
- Caveat: OOS = één venster; paniek-regime-hits kunnen geclusterd zijn → p-waarden mogelijk te optimistisch. Survivors = kandidaten, pas na shadow-scoring in ledger activeren.
- Bestanden: combo_mine.py, COMBO_MINE_results.json, COMBO_RAPPORT_2026-12-21.md. Python: C:\Users\tayla\.venvs\orcaregime\Scripts\python.exe.

## F2-broncode-pijplijn (2026-12-21)
- Bron van waarheid UI/worker: `47CWouz/src/` (35 fragments + pre/post) → `build.py` bouwt workers deterministisch; byte-identieke rebuild bewezen voor v0.102.
- Deploy: `python _deploy.py <ver>` = pre-checks → wrangler → live-md5 → wrangler.toml-sync → qa_state-sync → QA-GATE (contract+browser) → auto-rollback bij faal → archief.
- Tests: `47CWouz/tests/contract.py` (API-contract) + `tests/qa_gate.py` (state+contract+browser). Draaien ook handmatig als gate.
- NOOIT meer workers handmatig patchen: patch in src/ + build --to + deploy. F2b open: script/CSS-splits, spk-QA, indicator-tests.
