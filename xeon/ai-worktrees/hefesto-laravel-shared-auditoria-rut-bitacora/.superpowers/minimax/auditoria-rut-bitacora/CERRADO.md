# CERRADO: auditoria-rut-bitacora (2026-12-10)

**Motivo:** SUPERADO. Las cinco tareas del plan (H1-H4 y la nota del CHANGELOG) ya están en `origin/develop`
por la rama `bugfix/claude-auditoria-rut-bitacora-r2`, PR #14 MERGED (mergedAt y merge commit: 2026-12-02T07:48:16Z 5933cf75a391772e0c1094465afa605a36c486c7).

**Qué lo cubre (medido hoy tras `git fetch`):**
- H1: commit `09e014c` en develop (mismo contenido que `e585829` de esta rama; `git cherry` lo marca `+` solo
  porque el docblock difiere: develop ya tiene el `FORMATO` de H2 encima).
- H2: `3cc9f12` (`RutHelper::FORMATO`, `tests/RutValidoTest.php`).
- H3: `6cfc078` (`SsoClaims::rutDeClaims($claims, $claim = 'rut')`).
- H4: `5b60ed4` (migración `2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora.php`).
- CHANGELOG: publicado en la release 0.3.0 de develop/main.

**Restos en este worktree (no se borran, no sirven):** `tests/RutValidoTest.php` sin rastrear y un cambio sin
commit en `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php` (tarea 2/4 a medias de la ronda original), y un
bloque `### VERIFICAR inicio tarea=2` abierto en `verificacion.txt`. La rama `fix/auditoria-rut-bitacora` (1 commit,
54 detrás de develop) queda sin PR: no aporta nada que develop no tenga. Podarla queda a criterio de César.
