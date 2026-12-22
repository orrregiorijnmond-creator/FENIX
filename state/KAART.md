# B·ORCA KAART.md — oriëntatiekaart voor elke agent (start hier, elke nieuwe chat)
{Laatst herzien: 2026-12-21 · F0-hardening · dit bestand is ORIENTATIE, geen state-bron}

> **LEES EERST MASTER_STATE.md** — dé bron van waarheid voor live-versie, infra en beslissingen.
> Die wordt automatisch gesynct door `qa_state.py --sync` bij elke deploy (versie-drift is hiermee structureel uitgesloten).
> Dit bestand bewaart alleen de mappenoriëntatie + workflows; bij tegenspraak wint MASTER_STATE.md + /api/health.

## 0. Snelle start voor een nieuwe agent
1. Lees **PROJECT.md** (state + batch-status + beslissingen) — zelfde map als dit bestand.
2. Werk volgens **SIM_WORKFLOW.md** (§0: nieuwe chat + handoff per batch).
3. Vind indicators in **INDICatoren.md**; open vragen in **_qa_findings.md**; langetermijn in **ORCA_ALLESPLAN.md**.
4. Bouw/deploy doe je ALTIJD via de scripts in de build-map (§2). Niet herschrijven depuis scratch.

## 1. Mappen — wat waar staat (geen secrets verplaatsen!)
| Map | Rol | Status |
|---|---|---|
| `C:\Users\tayla\.unsloth\studio\sandbox\__LOCALID_SFtRHL4` | **STATE-HOME**: PROJECT.md, SIM_WORKFLOW.md, INDICatoren.md, _qa_findings.md, ORCA_ALLESPLAN.md + `.newtoken.txt` (CF-token) | Actief — niet hernoemen |
| `C:\Users\tayla\.unsloth\studio\sandbox\__LOCALID_47CWouz` | **BUILD-KETEN**: `_build_v0xx.py`, `_deploy_v0xx.py` (actief: v070), `_tok46.txt` (token-kopie), wrangler.toml | Actief — scripts hebben HARDE paden hiernaar; niet verplaatsen |
| `C:\Users\tayla\Documents\Unsloth Studio\Projects\BORCA-ad59c78e\sandbox` | **ROMMEL-/SCRATCH-ZONE**: losse probes, screenshots, oude dumps. Sinds 2026-12-19 opgeruimd: alles ouder dan v0.70 zit in `_archive\` | Alleen scratch; NOOIT canonieke state hier |
| `C:\Users\tayla\.unsloth\studio\sandbox\__LOCALID_*` (overige) | Studio-chat-sandboxen (transcripts = gesprekken­geschiedenis): o.a. AG7Yetn, fVihKRy, XajDn3X, EOBshkN, Gf1JJZ0, cRxetgv, jj7KqSR | **Niet wissen** — archief; opruimen alleen expliciet (optie C) |

## 2. Bouw & deploy (bewezen keten)
- Actueel: `_deploy_v071.py` in 47CWouz → check → deploy → verify → auto-rollback (v0.70) → rapport `_deploy_v071_report.txt`.
- Token-zoekorde van deploy-scripts: `47CWouz\.newtoken.txt` → `SFtRHL4\.newtoken.txt` → `~\.newtoken.txt` (ook `_newtok.txt`).
- LIVE: https://icy-queen-a1d7.borca.workers.dev/ · health: `/api/health` (verwacht `{"ok":true,"v":"0.70"}`).
- Laatste deploy: 2026-12-18 00:47 UTC · version-ID `d6878702-d5ad-44f9-9abd-a44ab2581c3d` (100%) · preview-link-prefix `d6878702-`.
- Testpoort SIM: `qa_sim1.py` met `PLAYWRIGHT_BROWSERS_PATH=<project>\ms-playwright`.

## 3. Secrets / tokens — één entry, geen kopieën maken
- **Canoniek**: `SFtRHL4\.newtoken.txt` (Cloudflare API-token; deploy-scripts vinden hem hier).
- Legacy-kopieën (bestaansrecht tot eerste token-rotatie, dan wissen): `47CWouz\_tok46.txt`, rommel-map `.cf_token`, `.cf_last_deploy`, `.cf_last_worker`.
- Detailindex: `SFtRHL4\.secrets\README.md`. Advies: token roteer­en in Cloudflare-dashboard en kopieën sekaligus wissen.

## 4. Huidige versions-lijn
- **v0.71 = LIVE** (marker `ORCA-FLWEG-V071`; fluisterlaag terug als optie B 'slank': 4 regels RISO-kaart, geen strip/chips/feed — engine ongewijzigd uit v0.69, zie PROJECT.md).
- Rollback-doelen: v0.70 (`_deploy_v071.py --rollback` → `_v070_worker.js`); v0.69 = RISO DRUKWERK-skin-basis.
- Alle oudere `_v0xx_worker.js` in 47CWouz zijn history; niet deployen.

## 5. Archive-log (2026-12-19, optie B)
- Rommel-map opgeruimd: 250 PNGs → `_archive\screenshots\`, 27 naamloze versie-files → `_archive\version-files\`, `shots\`+`shots36\` → `_archive\shot-dirs\`, Chrome-debugprofiel `_cdp_v25\` → `_archive\cdp-profile\`.
- Niets verwijderd, niets verplaatst buiten de rommel-map. Build-keten en state-home onaangetast.
