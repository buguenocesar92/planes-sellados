# hefesto-transferencias-gokapi-sqlite — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-transferencias-gokapi-sqlite` · Software: Gokapi 2.2.4 (SQLite embebido)

Repo: hefesto-transferencias-gokapi-sqlite
Estado inicial: Contrato de respaldo ya en `main` (PR #6/#7). Cambios sin commitear del carril anterior en `/tmp/hefesto-integracion-worktrees/…` con los mismos defectos que en Kimai (gitleaks al revés, `.env.example` vaciado, `deploy/compose.yaml` con `include`, que además rompía el bind `./ops`); no se publicaron tal cual.
Qué hice: worktree `~/Dev/ai-worktrees/hefesto-transferencias-gokapi-sqlite-integracion-5dic` desde `develop`, rama `feature/integracion-catalogo-5dic`, commit `19e684b`; PR a `develop` → CI verde → merge `--merge` → release a `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`. Verificado con `git merge-base --is-ancestor 19e684b hefesto/main`. El repo no usa tags.
PR: #8 https://github.com/Hefesto-spa/hefesto-transferencias-gokapi-sqlite/pull/8   Merge develop: `6ea0fdb81775e197d8afbf4bf6ffb3ff12023f98`   Release main: #9 `f45fc2ef357cd64c2cf6e62bd4b4e5257db6cfbd`
CI: PR y release en verde: «Compose, sintaxis, pruebas y secretos» (render del compose, py_compile, shellcheck, bats, gitleaks 8.18.4) y «Analisis de vulnerabilidades y secretos» (trivy).
Producción: **no desplegado**. API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit.
Qué quedó a medias: Sin despliegue: alta manual con `deploy/README.md` (incluye el asistente privado por túnel). El ensayo no usa una base creada por Gokapi (el asistente web no es desatendido).

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta | hecho | `deploy/compose.yaml` = compose de la raíz con el bind `./ops` → `../ops` (única diferencia, comprobada por `tests/receta.bats`); `deploy/.env.example` solo nombres; `deploy/README.md` con el orden, incluido el asistente privado (no desatendido) y `INITIAL_SETUP_COMPLETE`. `docker compose -f deploy/compose.yaml config` OK. |
| 2. Respaldo y restauración **probado** | hecho | Volúmenes reales `data`/`config` con la imagen fijada (servicios `permissions` y `filetools`). SQLite con 1 fila testigo en `data` + `config.json` testigo → `backup.py` con receptor age → `check_backup.py` OK → `DROP TABLE` (`filas_tras_drop=sin-tabla`) y volúmenes vaciados → `restore.py --confirmar` → **`restored_rows=1`**, `config_restaurado=si`, propietario `1000:1000`. **Límite declarado**: la SQLite es sintética, porque Gokapi solo crea la suya tras el asistente web. Reproducible: `tests/ensayo-restauracion.sh` (no lo corre la CI: necesita Docker, age y openssl; destruye solo su proyecto efímero). |
| 3. Secrets | hecho | Variables por entorno; `deploy/.env.example` sin valores (lo comprueba `tests/receta.bats`). `.gitleaks.toml` solo con `[allowlist]`. gitleaks **8.18.4** (historial y árbol) y 8.30.1: sin hallazgos. |
| 4. Catálogo | hecho | `catalogo.yaml` en el kit: software, versión, imagen por digest, **licencia** (Gokapi AGPL-3.0; nota Ley 17.336), receta, variables, contrato de respaldo con el resultado del ensayo, estado y URL (`null`). El repo del portal no se tocó. |
| 5. Despliegue | **no desplegado** | API de Coolify `http://10.77.0.1:8000` (4.4.6), consultada el 6-dic: proyectos `My first project` y `hefesto`; **0 aplicaciones**; el único recurso es el servicio `supabase` (`running:healthy`). Ningún recurso de este kit. El alta es manual. |

Suite local: `bats tests/` 15/15.
