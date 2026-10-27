---
date: 2026-10-27
project: toolkit/solibri
duration_hours: ~2
co_author: claude-opus-5-5
---

# Solibri 26.9 revival + one-repo merge

## Ask

> "been a long time. See if our work still works!"

Then: install a JDK, commit and push the plugin source, and merge everything into one Solibri
toolkit ("the entire idea is to make solibri work with agents end to end, including being able
to find clashes, set up and refine rules and classifications").

## Findings

- Solibri auto-updated 26.4.1 → **26.9.0.123** (2026-10-05).
- Our plugin jar was gone from `lib\`. In its place: a stale 40 KB Maven build
  `skiplum-solibri-tools-1.0-SNAPSHOT.jar` (2026-10-14), pre-wave-4 (no Projects tab, `/integrations` 404).
  Backed up to `C:\dev\solibri-bim-tools\java\backup-lib-2026-10-14_*.jar`.
- The Jun-19 `skiplum-superuser.jar` runs unchanged on 26.9 (JRE 21 in both).
- **26.9's bundled JRE no longer ships `javac.exe`**, which broke the build recipe.
- Wave-4 source (Projects tab + 9 endpoints) was never committed, and
  `EdvardGK/solibri-bim-tools` had never been pushed (repo did not exist on GitHub).

## Done

- Installed Temurin JDK 21 (`winget EclipseAdoptium.Temurin.21.JDK`, 21.0.12).
- Committed wave 4 (`4b10104`), created private `EdvardGK/solibri-bim-tools`, pushed.
- Merged it into this repo as `plugin/` via `git subtree` (history kept, `aa8de0c`).
- One build path: `plugin/scripts/build.sh` (javac + jar, deploys as `skiplum-superuser.jar`,
  removes stale `skiplum-solibri-tools*.jar`). Removed Maven `build.bat` + `pom.xml`, the path
  that produced the stale second jar.
- `.mcp.json`: `solibri` MCP server registered project-scoped for sessions in this repo.
- Archived `EdvardGK/solibri-bim-tools` and `EdvardGK/solibri-mcp-server` (the latter was a
  deprecated JS SSE server over 10876, nothing to port).
- Pushed `solibri-toolkit`.

## Verified (live Solibri 26.9, KSV_KvA.smc open)

With the jar edkjo built via `build.sh` (57 KB, 2026-10-27 08:29), after restart:
ping, integrations (Skiplum Projects tab instantiated), rulesets, results (162,795, skipped 0),
classifications (5), disciplines (25), component GUID count, components bbox: all 200.
Lifecycle (`cli.py launch/shutdown/su open`) works. MCP server loads 44 tools; `solibri_status`
and `solibri_model` return live data (called in-process, not yet from a registered session).

## State / next

- Solibri left running with KSV_KvA open.
- `C:\dev\solibri-bim-tools` is now redundant on disk (archived upstream); not deleted.
- Untracked `META-INF/` at repo root is an old investigation artifact, still untracked.
- Next: fresh session in `toolkit/solibri`, approve the `solibri` MCP server, run a first
  end-to-end pass (clashes, rules, classifications) on a real project through MCP.
- After any Solibri update: check `lib\skiplum-superuser.jar` is still there.
