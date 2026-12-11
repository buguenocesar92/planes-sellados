# BRIEF — vault2fa-mvp (hefesto-vault-onedrive-api-2fa-v3)

**Objetivo**: transformación total a Hefesto (Grupo B del plan de transferencia) con los cinco puntos:
paquetes compartidos (documentar la no adopción: 404 en Packagist y stack no PHP), módulo de
privacidad, CI de la organización que corre la suite real, despliegue con la condición `Hefesto-spa/*`,
e interfaz con la marca Hefesto accesible WCAG 2.2 AA.

**Archivos acotados** (todo en `/home/cesar/ai-worktrees/vault2fa-mvp`, rama `feature/minimax-vault2fa-mvp`):
- `api/privacidad/{__init__,base_licitud,buscador,registro}.py` (nuevo) + `api/server.py` + `api/Dockerfile`
- `package.json`, `.github/workflows/{ci,desplegar}.yml` (nuevos)
- `ops/{tls_destino,preflight}.sh` (nuevos; el guard es el canónico, copiado sin cambios)
- `ui/{index.html,style.css,app.js}`
- `tests/{test_privacidad,test_ci,test_despliegue,test_accesibilidad}.py`, `tests/{recursos,tls_destino}.bats`
- `docs/transformacion-hefesto.md`, `CATALOGO.md`, `config/rclone/*.example`

**Invariantes**
- El cliente nunca decide a qué host/URL conecta el servidor: los destinos salen de `ui/config.json`,
  que genera `scripts/render.py`; no se agrega ningún campo de URL de destino.
- Tokens de OneDrive y secretos de 2FA solo por variable de entorno o gestor: nunca en el repo, ni en
  `.env*.example` (solo nombres), ni en logs, ni en mensajes de error. Scope mínimo anotado.
- 2FA: se delega en el perímetro (Authelia); no se reimplementa TOTP ni se inventa un segundo factor, y
  el secreto TOTP nunca se registra en claro. `hefesto/laravel-mfa` no aplica (PHP; el 2FA ya existe).
- `comoSeBusca()` público, **sin** la interfaz `DescribeComoSeBusca`, **sin** búsqueda por RUT; base
  legal de la Ley 21.719 (art. 12) por sistema.
- CI: `permissions: contents: read`, acciones por sha de 40, bats 1.13 y shellcheck 0.11 con sha/checksum
  fijados, `test:bats` y `lint:shell` en `package.json`, y un candado que impide que la CI deje de
  llamar un script declarado.
- Despliegue: una sola fuente para la condición del repo (`Hefesto-spa/*`); job `coolify` apagado y
  documentado (GitHub App sin registrar, deploy keys desactivadas, Coolify solo por VPN).

**No tocar**: el proxy Caddy; la arquitectura rclone/FUSE; los `.env` reales; nada de push, PR ni merge;
nada de `--no-verify`, `SKIP_*`, `*_OMITIR`, `HUSKY=0` ni `core.hooksPath`.

**Estado**: plan provisional (`ARQ_CRITICA_PLAN=0`: Codex sin cuota, MiniMax sin saldo, copilot/agy/opus
prohibidos). Siguiente: Tarea 1 con test rojo primero, commit local por tarea en español con el porqué.
