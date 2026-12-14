---
date: 2026-12-14
project: toolkit-solibri
author: edkjo
tags: [solibri, plugin, deploy]
---

# Plugin redeployed after the Solibri 26.9.1 install

Came up from the KNM_Site-modell session (10016-kistefos): asked to read the models in the open Solibri instance,
the plugin did not answer.

## Found

- `localhost:10999` refused, 10876 down, with Solibri running (PID 9396, project `KNM_FEDERATED_KNM-SCOPE`).
- Cause: Solibri was updated to 26.9.1.126 on 2026-11-30. The install replaced `C:\Program Files\Solibri\SOLIBRI\lib`,
  and `skiplum-superuser.jar` was gone.

## Done

- `plugin/scripts/build.sh` (Temurin JDK 21) against the 26.9.1 libs: compiled, no errors, one deprecation note.
- Deployed: `C:\Program Files\Solibri\SOLIBRI\lib\skiplum-superuser.jar`, 57,194 B, 2026-12-14 12:49. Same file in
  `plugin/java/skiplum-superuser.jar`.

## Open

- Not loaded: Solibri reads `lib` at start, and the running instance was not restarted (edkjo's session, not
  restarted without his word). At 14:23 `:10999/skiplum/v1/health` still does not answer.
- Not tested against 26.9.1 at runtime. First call after the restart is the test.
- A Solibri update wipes the jar every time. Redeploy with `build.sh` after each update.
- Not mine, left as found: `README.md` modified (2026-11-14), untracked `META-INF/` (2026-06-18).
