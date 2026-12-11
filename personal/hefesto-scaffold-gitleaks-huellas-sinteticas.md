# hefesto-scaffold · gitleaks-huellas-sinteticas (10-dic-2026)

- Worktree `/home/cesar/ai-worktrees/hefesto-scaffold-gitleaks-huellas`, rama `fix/gitleaks-huellas-sinteticas` (base `4939fe2a`), commit `3425e94a`.
- PR Hefesto-spa/hefesto-scaffold#270 a `develop`, **sin merge** (zona sensible: gate de secretos). Aprobación Opus provisional; falta la confirmación de otra casa (no Codex).
- Huellas agregadas a `.gitleaksignore`: `9efdd20c` (BajaAtrasadaTest.php:27), `d34ec432` y `1a811ee2` (CredencialesModeloTest.php:154). Las tres son valores inventados, leídos y confirmados.
- Test `GitleaksIgnoraSoloElFixtureDeObsidianTest.php` actualizado (rojo antes del verde). Escaneo con gitleaks de las tres ramas: rc=0 con el ignore nuevo.
- Las ramas se desbloquean cuando se fusiona develop después de la #270. Las notas quedaron en el `bloqueo.md` de cada una.
