# Expanded State Job Training Outcomes directory

Public website: https://clibassi.github.io/state-job-training-outcomes/

Published on GitHub Pages December 3, 2026. See publication.json and qa/live-verification.json.

Open **index.html** directly in a browser. It works without a server, external scripts, fonts or network requests. External source links require internet access. The page supports search, state and source-type filters, seven suggested starting links and fourteen sources in the college/non-college outcome filter. All source links remain available with JavaScript disabled.

The original Downloads ZIP is unchanged. `inventory-data.json` and `original-index.html` preserve its files exactly. `original-review.html` provides an explicitly labeled, standalone version of the earlier figures and notes.

The directory is a source-finding artifact, not a dataset admission or integration project. No collection plans, workflow claims, app code or deployed services were changed.

See `verification-update.md` for the latest substantive verification and remaining gaps, `reconciliation.md` for discovery reconciliation, `research-scope.html` for the broader candidate screen, `citation-trail.json` for excerpts and locators, and `qa/verification.json` for browser checks.

Rebuild with `python3 reconcile.py`, then `python3 build.py`. The reconciliation script only reads retained files and writes this directory; it does not fetch sources. `supplemental-sources.json` contains the separately reviewed later discoveries. `reviewed-evidence.json` contains the first focused checks; `validation-overrides.json`, `validation-round-3-overrides.json`, `validation-round-4-overrides.json`, and `validation-round-5-overrides.json` apply the source corrections. `finalize-round-3.py` reproduces the final43 dispositions from retained review inputs. `verification-queue.json` records all 47 review dispositions. `verify.mjs` uses the existing project Playwright installation.

Evidence enforcement for this directory remains procedural. Exact-quote/hash checks and browser tests do not establish semantic entailment, current website availability or complete source coverage.
