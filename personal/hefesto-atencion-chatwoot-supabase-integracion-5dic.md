# hefesto-atencion-chatwoot-supabase — integración (6-dic-2026)

Repo: Hefesto-spa/hefesto-atencion-chatwoot-supabase
Estado inicial: el trabajo **no estaba perdido**. La rama `feature/integracion-5dic` (3 commits: receta, catálogo,
restore.py, CI, restauración en la base del kit) estaba publicada en el remoto, sin PR, con su worktree vivo en
`.worktrees/hefesto-atencion-chatwoot-supabase-integracion-5dic` dentro del checkout principal. `develop` (1dbe5d2)
iba por detrás de `main` (a8e334f, PR #1 coolify). gitleaks 8.18.4 y 8.21.2: 0 hallazgos en todo el historial,
también sin `.gitleaks.toml` (la excepción de dc9b68c ya no suprime nada).
Qué hice:
- Retomé esa rama tal cual en `feature/integracion-chatwoot-5dic` (worktree `/home/cesar/Dev/ai-worktrees/atencion-chatwoot-integracion`).
- Ensayo real de respaldo/restauración: PostgreSQL 17 y Redis 7.4 efímeros (web/worker = contenedor alpine con el
  mismo volumen `/app/storage`, porque la imagen de Chatwoot no está en local y no hacía falta para el contrato).
  Fila + adjunto + clave Redis → `backup.py` → `check_backup.py` OK → `DROP TABLE` → `restore.py --confirmar` sobre
  volúmenes nuevos y vacíos → **restored_rows=1** en la base `chatwoot_kit` (no en `postgres`), adjunto y clave de
  vuelta. Un segundo restore sobre destino poblado se niega (código 5).
- Bug que encontró el ensayo: `restore.py` corría `docker compose` en el cwd del llamador (fallaba desde otra carpeta;
  desde la carpeta de otro kit habría actuado sobre otro proyecto). TDD: prueba roja (el stub registra el cwd) → `cwd=ROOT` → verde.
- `catalogo.yaml` completado: software e imágenes por digest, licencias (Chatwoot CE MIT, sin Enterprise; Redis 7.4
  RSALv2/SSPLv1; PostgreSQL License), variables, contrato de respaldo, último ensayo, estado del despliegue.
- `deploy/.env.example` solo con nombres (sin valores); `deploy/README.md` con cómo se levanta y se respalda.
- Coolify consultado por API (solo lectura): ningún recurso de Chatwoot → `no-desplegado`, `url: null`.
PR: #2 https://github.com/Hefesto-spa/hefesto-atencion-chatwoot-supabase/pull/2   Merge develop: e4db5e43ff8ed8f34a5cfced517faf2ec09845dc
Release: #3 https://github.com/Hefesto-spa/hefesto-atencion-chatwoot-supabase/pull/3   Release main: 292c64142e7f49331bf114e16dc20d5e47d90ef7
CI: PR #2 `pruebas` pass (x2); PR #3 `pruebas` pass (x2); push a main run 47662171696 success. Suite local: bats 18/18,
shellcheck limpio, render de compose.yaml y deploy/compose.yaml. Push aceptado por el escáner de secretos sin
excepciones (sin HUMAN_OVERRIDE).
Producción: no despliega. No hay workflow de imagen/despliegue ni recurso en Coolify.
Qué quedó a medias:
- Despliegue: falta crear el proyecto Supabase dedicado, el recurso Compose en Coolify apuntando a
  `deploy/compose.yaml`, las variables y el dominio (decisión de cliente/dominio pendiente).
- El ensayo no ejecutó la imagen real de Chatwoot (sí Postgres y Redis reales); falta un ensayo con Chatwoot
  arrancado (onboarding, adjunto real) cuando exista el recurso.
- `scripts/kit.json` exige `DB_HOST` y `DB_PASSWORD`, que el compose no usa (usa `POSTGRES_HOST`/`POSTGRES_PASSWORD`):
  alias heredados; conviene unificarlos.
- El mensaje del commit 21def76 (ya publicado) habla de «tres kits», «trivy» y «Baserow»: se escribió para varios
  kits y no describe bien este repo (solo cambió el render de la receta en la CI). No se reescribe historial.
- El catálogo de los kits de referencia (alertas, actas, agenda) empieza con un `+` sobrante (residuo de un diff) y
  sin licencia; aquí no se copió ese defecto. La PR #2 de alertas tiene la CI en rojo.
- Restos del ensayo: directorio `/home/cesar/Dev/ai-worktrees/atencion-ensayo` (con un `.env` de claves aleatorias
  efímeras) y volúmenes docker `atencion-ensayo_*` (contenedores detenidos). No se borraron porque la sesión no
  permite eliminar volúmenes; se pueden quitar a mano.
- Ramas antiguas `feature/integracion-5dic`, `plan/w3-kits-odoo-b-2026-10-20` y `coolify` siguen en el remoto (no se borran ramas).
