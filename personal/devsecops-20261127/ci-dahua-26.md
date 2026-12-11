# CI dahua-reports PR #26 (feature/healthchecks-20261127 -> develop)

Fecha de consulta: 2026-11-28 ~02:30 UTC.

## Estado
- PR #26 abierto, base develop, head cc14152 (igual al HEAD local y a headRefOid).
- Diff vs develop (API compare): 1 commit adelantado, behind 0, solo deploy/docker-compose.yml (+7/-?).
  No hay conflicto: develop sigue en b7f2478.
- CI: run 46093249075 en estado `queued` desde 2026-11-28 01:28Z; jobs "Secretos (gitleaks)" y
  "ruff + pytest" sin iniciar. `gh pr checks 26` sale 8 (pending). No hay resultado que clasificar.
- Causa no confirmada: en esta sesión no se ve CI_REPOS en el entorno systemd de usuario y la API
  de runners no devolvió datos. Posible cola de runner/Xeon; no verificado.
- Develop: últimos runs completados en verde (2026-11-23, b7f2478).

## Acciones
- No fusionado (sin CI verde estricto). No se tocó main ni se usó --delete-branch.
- Monitor de checks detenido; no quedó ningún proceso de espera activo.

## Pendiente
- Cuando el run 46093249075 termine: si verde estricto, `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr merge 26 -R muni-graneros/dahua-reports --merge` (sin --delete-branch) y verificar state MERGED.
- Si falla: `gh run view 46093249075 -R muni-graneros/dahua-reports --log-failed`, clasificar y comparar con runs de develop.
