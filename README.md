name: qa-nightly
on:
  schedule:
    - cron: '30 4 * * *'   # 04:30 UTC — na de 02:45 ingest-run en de 03:02 compute-cron
  workflow_dispatch:
jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - name: Health + stale + branding
        run: |
          python3 - <<'PYEOF'
          import json, os, sys, time, urllib.request
          LIVE = "https://icy-queen-a1d7.borca.workers.dev/"
          UA = {"User-Agent": "Mozilla/5.0 B-ORCA-qa-nightly"}
          fails = []
          cb = str(int(time.time() * 1000))
          h = json.loads(urllib.request.urlopen(
              urllib.request.Request(LIVE + "api/health?cb=" + cb, headers=UA), timeout=30).read())
          v = str(h.get("v"))
          if not h.get("ok"):
              fails.append("health ok:false")
          if h.get("d1q"):
              fails.append("D1-leesquota uitgeput (reset 00:00 UTC)")
          stale = h.get("stale") or []
          if stale:
              fails.append("STALE>26u: " + ", ".join(stale))
          body = urllib.request.urlopen(
              urllib.request.Request(LIVE + "?cb=" + str(int(time.time() * 1000)), headers=UA),
              timeout=30).read().decode("utf-8", "replace")
          if "FENIX XI3" not in body:
              fails.append("branding 'FENIX XI3' ontbreekt in live HTML")
          if ("FENIX XI3 \u00b7 v" + v) not in body:
              fails.append("titel versie != health versie (health zegt v" + v + ")")
          marker = "ORCA-FLWEG-V" + v.replace(".", "").lstrip("0").zfill(3)
          if marker not in body:
              fails.append("marker " + marker + " ontbreekt in live HTML")
          summary = os.environ.get("GITHUB_STEP_SUMMARY")
          if summary:
              with open(summary, "a", encoding="utf-8") as f:
                  f.write("### QA-nachtlijk " + time.strftime("%Y-%m-%d %H:%M", time.gmtime()) + " UTC\n\n")
                  f.write("- health v: **" + v + "**\n")
                  f.write("- stale>26u: " + (", ".join(stale) if stale else "geen") + "\n")
                  f.write("- d1q: " + str(h.get("d1q")) + "\n")
                  f.write("- **RESULTAAT: " + ("FAIL — " + " | ".join(fails) if fails else "GREEN") + "**\n")
          if fails:
              print("FAIL:", " | ".join(fails))
              sys.exit(1)
          print("GREEN: v" + v + ", geen stale bronnen, branding + versie synchroon")
          PYEOF
      - name: Issue bij falen
        if: failure()
        continue-on-error: true
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh issue create --title "QA-nachtlijk FAIL $(date -u +%Y-%m-%d)" \
            --body "Zie de rode run voor de exacte melding: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}" \
            --label qa 2>/dev/null || echo "issue aanmaken mislukt (label 'qa' misschien afwezig)"
