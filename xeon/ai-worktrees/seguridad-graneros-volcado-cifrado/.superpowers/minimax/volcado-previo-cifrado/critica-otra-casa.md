# Crítica de otra casa — volcado-previo-cifrado (ronda 5)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 07:24 -0300
- Plan criticado: sha256 15755dba8e916afa

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T07:21:22-03:00 contexto: git archive HEAD 3f1cd335 + .superpowers/minimax/volcado-previo-cifrado/plan.md tests
---
Revisado [.superpowers/minimax/volcado-previo-cifrado/plan.md](file:///home/cesar/.cache/agy1.fTbB8B/.superpowers/minimax/volcado-previo-cifrado/plan.md) (revisión r5) contra el código real del repositorio:

- **Rutas, citas y nombres de contenedores:** verificados contra [.github/workflows/imagen.yml](file:///home/cesar/.cache/agy1.fTbB8B/.github/workflows/imagen.yml#L708-L818), [docker-compose.yml](file:///home/cesar/.cache/agy1.fTbB8B/docker-compose.yml#L1-L220), [docker-compose.prod.yml](file:///home/cesar/.cache/agy1.fTbB8B/docker-compose.prod.yml#L147-L273), [docs/RESPALDOS.md](file:///home/cesar/.cache/agy1.fTbB8B/docs/RESPALDOS.md#L212-L216), [docs/DESPLIEGUE.md](file:///home/cesar/.cache/agy1.fTbB8B/docs/DESPLIEGUE.md#L262-L276), [CHANGELOG.md](file:///home/cesar/.cache/agy1.fTbB8B/CHANGELOG.md#L6-L120), [.gitignore](file:///home/cesar/.cache/agy1.fTbB8B/.gitignore#L111-L115) y los tests unitarios listados en la verificación final. Todos los bloques a reemplazar coinciden textualmente y los 4 contenedores de `--detener` (incluido `seguridad-graneros-app-worker-lento`) corresponden a los que acceden a MariaDB.
- **Lógica del bloque y seguridad:** sin `-p` en línea de comandos (`MYSQL_PWD` con soporte para `MARIADB_ROOT_PASSWORD_FILE`), `set -euo pipefail`, `umask 077`, `command -v age` fail-closed, marca de cierre vía `awk`, compresión `gzip -6`, cifrado con `age -r "$CLAVE_AGE" -o "$PARCIAL"` sin redirecciones `>` a archivo, piso de 512 bytes, `trap` de limpieza en `EXIT`/`INT`/`TERM`, permisos `700`/`640` y retención de 37 días para `.sql.gz.age` y `.sql` heredados.
- **Tests y criterios de verificación:** los 16 casos de `VolcadoPrevioCifradoTest` (16 rojos iniciales / 16 verdes finales con `--fail-on-skipped`), las actualizaciones de [WorkflowDeDespliegueTest.php](file:///home/cesar/.cache/agy1.fTbB8B/tests/Unit/WorkflowDeDespliegueTest.php#L64-L101) y los dobles/casos añadidos a [DespliegueVuelveAtrasTest.php](file:///home/cesar/.cache/agy1.fTbB8B/tests/Feature/DespliegueVuelveAtrasTest.php#L103-L166) cubren el camino sano y todos los modos de fallo sin verdes falsos.

No hay objeciones de fondo ni de forma.

CRITICA: SIN_OBJECIONES
--- rc=0
