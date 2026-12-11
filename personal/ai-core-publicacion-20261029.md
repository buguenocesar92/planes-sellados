# Publicación de ai-core (2026-10-29)

Repo: https://github.com/buguenocesar92/ai-core  (visibilidad: PRIVATE, wiki desactivada, sin README)

## Auditoría
- gitleaks historial (`--log-opts="--all"`, 49 commits, todas las ramas): sin hallazgos.
- gitleaks árbol (`--no-git`): 498 hallazgos, ninguno en archivos versionados: 496 en `.venv/` y en el venv del worktree
  (librerías de terceros, ignorados/no versionados) y 2 en `google_service_account.json` (ignorado, nunca versionado).
- Historial (109 rutas distintas en `git log --all`): nunca versionados google_service_account.json, daemons.env,
  pendientes.json, backups/, google-muni.json, google-personal.json, *.key, *.pem. consentimiento/ y fuentes/ solo
  contienen código (app.py, importar_csv.py, mercado_publico.py, README). Solo hay plantillas `*.ejemplo`.
- Observación: el correo personal de César aparece en `daemons.env.ejemplo`, `configurar_canales.*` y `xeon_notifier.py`
  (entidad personal; aceptable en repo privado personal).
- .gitignore cubre .env, daemons.env, pendientes.json, google_service_account.json, google-muni/personal.json, backups/,
  .venv. No cubre `*.key`, `*.pem`, `*.env` genérico, `.worktrees/` ni datos en consentimiento/fuentes (hoy no hay).

## Publicación
- Remote origin https (GIT_ASKPASS, sin force ni --no-verify; no había pre-push).
- Ramas publicadas: feature/delta-cve-y-hunter-seguridad (d93deb0), main (31dfeb0).
- No publicadas: wip/*, fix/* de worktrees, plan/cierre-gaps-daemons, tmp/full-work.
- ls-remote confirma ambas ramas.
