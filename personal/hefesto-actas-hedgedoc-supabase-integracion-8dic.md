# hefesto-actas-hedgedoc-supabase — Integración Grupo A (8-10 dic 2026)

Repo: `Hefesto-spa/hefesto-actas-hedgedoc-supabase` · Entidad: Hefesto · worktree
`~/ai-worktrees/hefesto-actas-hedgedoc-supabase-integracion-8dic` · rama `feature/minimax-integracion-actas-8dic`
· base `origin/develop` d22153c · 8 commits locales, **sin push** (lo hace el coordinador).

**Estado inicial (verificado, no supuesto):** el checkout local estaba en la rama `coolify` (5d90703),
desfasada: `deploy/` y `catalogo.yaml` **ya** estaban en `origin/develop` (PR #9, 6-dic). El plan se
selló sobre esa base real, con dos hallazgos que el plan original (6-dic) no tenía.

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue | **hecho** | `deploy/compose.yaml` + `deploy/.env.example` (las 10 variables del compose, sólo nombres) + `deploy/README.md` (orden, preflight que **funciona**, `COMPOSE_PROJECT_NAME`). **Dos fallos reales corregidos**: el digest de HedgeDoc daba **HTTP 404** en quay (la receta NO desplegaba) → digest verificado y `docker pull` OK; y `dbtools` tenía `PGDATABASE`/`PGUSER`/`PGSSLMODE` fijos (el respaldo copiaba la base equivocada) → parametrizados |
| 2. Respaldo y restauración **probados** | **hecho** | El dump de las actas y los adjuntos viajan **cifrados con age** (`public.dump.age`, `files.tar.gz.age`); sin receptor ⇒ código 5 (no hay modo degradado en claro); `check_backup`/`restore.py` rechazan con 4 el material en claro. **Ensayo real** (`tests/ensayo_restauracion.sh`): Postgres 17 Alpine efímero, TLS verify-full con CA propia, rol `hedgedoc_app` que no es dueño de `public`, HedgeDoc sano antes y después → `restored_rows=1`, `restored_attachment=ok`, `app_sana_despues=ok` |
| 3. Secrets | **hecho** | Sólo por variable de entorno; el `.env` nunca en claro (`env.vars`/`env.age`); `gitleaks 8.18.4` (la versión de la CI): **no leaks found** sobre repo e historial |
| 4. Catálogo | **hecho** | `catalogo.yaml` con id, software + digest verificado, licencia AGPL-3.0, receta, variables, despliegue real y contrato de respaldo cifrado con el ensayo y su resultado. El portal lee el catálogo de cada kit: el repo del portal no se toca |
| 5. Despliegue | **no desplegado** | API de Coolify (`http://10.77.0.1:8000`, sólo lectura) consultada el **2026-12-10**: **0 aplicaciones**, proyecto `hefesto` (id 2), 1 servicio `supabase` (running:healthy). El alta es manual |

## Revisión de arquitecto (Codex, 2 rondas)

`ARQUITECTO_CADENA=codex … revisar hedgedoc-kit` → **VEREDICTO: CAMBIOS** (9 ítems). Los **reales** se
arreglaron en 3 commits (`36742db`, `4901766`, `1553a24`):

- **Grave:** `restore.py` pasaba `--dbname=postgres`, que **pisaba** el `PGDATABASE` del servicio
  `dbtools`: con `DB_NAME≠postgres` la restauración entraba en la base equivocada. Ahora la base sale de
  `PGDATABASE` (que sigue a `DB_NAME`) y hay test con `DB_NAME=otra_base`.
- El ensayo hacía `rm -rf` sobre una ruta arbitraria que daba el usuario → ahora usa sólo un
  `mktemp -d` propio.
- `deploy/README.md` mandaba un preflight que **fallaba** (la plantilla de deploy tiene valores vacíos)
  → ahora el comando sale con código 0.
- El ensayo usaba `docker network ls/inspect` y `docker volume rm` (fuera del alcance de Docker del
  plan) → se quitaron; y ahora comprueba que no quedan contenedores ni volúmenes.

Los otros seis se consideraron ruido (conteo de tests del propio plan, la fecha real de la observación de
Coolify —que sí está en `verificacion.txt`— y los cambios **necesarios** en `coolify-check.sh`, que se
rompía con el `include` de la receta desplegada).

## Verificación

`bats tests/` → **36/36, 0 fallos** · ensayo real → `ENSAYO OK` (dos corridas) · `red-team-fuzzer` 0
alto/0 medio · `universal-pattern-detector` 0 alto/0 medio (3 bajos preexistentes) · `py_compile` 0 ·
`scripts/respaldo_contrato.py` sin cambios (contrato compartido intacto). Todo registrado en
`.superpowers/minimax/hedgedoc-kit/verificacion.txt` (22 bloques, con el espejo del estado).

## Qué quedó a medias

1. **Sin despliegue**: el alta en Coolify es manual (ver el punto 5).
2. La aceptación funcional con usuarios reales (`docs/ACEPTACION.md`) sigue pendiente.
3. Queda un volumen huérfano `ensayo-actas-2569550_uploads` del 6-dic (de una corrida anterior); el
   `docker volume rm` que lo limpiaría está fuera del alcance de Docker del plan, así que no se tocó.
4. El plan se selló **sin crítica externa automática** (Copilot y DeepSeek sin cuota; agy/agy2 sin cuota
   el 10-dic) y se aplicó a mano la crítica de Codex.
