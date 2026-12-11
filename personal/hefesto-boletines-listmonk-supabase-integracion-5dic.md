# hefesto-boletines-listmonk-supabase — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-boletines-listmonk-supabase` · Software: listmonk 6.2.0 sobre PostgreSQL Supabase dedicado

Repo: hefesto-boletines-listmonk-supabase
Estado inicial: el repo **no tenía `develop`** (solo `main`, `coolify` y `plan/w3-kits-odoo-b-2026-10-20`). Un carril anterior empujó `feature/integracion-5dic-listmonk` (1904d20, CI verde) **sin PR**: contrato de respaldo, `deploy/` y `catalogo.yaml`. Ese `deploy/` duplicaba `ops/`, `sql/` y `certs/` sin nada que evitara la divergencia, su `.env.example` traía valores de ejemplo y el catálogo no tenía licencia ni variables.
Qué hice: continué esa rama (no la reimplementé) en `~/Dev/ai-worktrees/hefesto-boletines-listmonk-supabase-integracion-5dic`; creé `develop` desde `main` (249121d) **por API**; PR #2 → CI verde → merge `--merge`; corrección de CodeQL en PR #4 → CI verde → merge; release #3 abierta.
PR: #2 https://github.com/Hefesto-spa/hefesto-boletines-listmonk-supabase/pull/2 (merge develop `55943633f470816859de8dfae631f6b108737c30`) · #4 https://github.com/Hefesto-spa/hefesto-boletines-listmonk-supabase/pull/4 (merge develop `5252ed638a5f28ed56462ecc9f1852da4847056b`)   Release main: **#3 abierta, sin mergear** https://github.com/Hefesto-spa/hefesto-boletines-listmonk-supabase/pull/3
CI: «pruebas» (shellcheck, render del compose y de la receta, bats 24/24, gitleaks) **verde** en #2, #4 y #3. En la release #3, **CodeQL falla**: `2 new alerts including 2 high severity security vulnerabilities` — `scripts/check-env.py:126` y `scripts/check-env.py:186` «Clear-text logging of sensitive information».
Producción: **no desplegado**. Coolify 4.4.6: proyecto `hefesto` con 0 aplicaciones; único recurso `supabase`.
Qué quedó a medias: (1) release a `main` sin mergear por CodeQL; (2) el dump de `public` (suscriptores, datos personales) no se cifra con age; (3) alta manual en Coolify.

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta | hecho (en `develop`) | `deploy/compose.yaml` = compose de la raíz con los binds `./certs`/`./ops` → `../certs`/`../ops`; se borraron las copias de `ops/`, `sql/` y `certs/` dentro de `deploy/`. `tests/receta.bats` comprueba que no diverge (y que `deploy/compose.bootstrap.yaml` es copia exacta). `deploy/.env.example` solo nombres; la CI renderiza la receta con un marcador por variable, con y sin bootstrap. `deploy/README.md` con el orden completo (Supabase dedicado → CA → recurso → variables → cadena preflight/prepare/configure/app → aceptación → respaldo). |
| 2. Respaldo **probado** | hecho, **y destapó un bug** | `tests/ensayo-restauracion.sh`: PostgreSQL 17 efímero preparado como Supabase con `sql/01-supabase-app.sql` (el mismo script del operador), cadena real del compose hasta `app` *healthy*, suscriptor testigo → `backup.py` → `check_backup.py` OK → `DROP TABLE subscribers` y `public` vaciado (`tablas_tras_destruccion=0`) + `uploads` vaciado → `restore.py --confirmar` → **`restored_rows=1`**, `archivo_testigo=testigo`, `app` *healthy*. La primera corrida **falló**: `pg_restore: error: could not execute query: ERROR: must be owner of schema public / Command was: COMMENT ON SCHEMA public`. `restore.py` filtraba la creación del esquema pero no su comentario; en Supabase (dueño `postgres`) la restauración real habría fallado igual. Corregido en 5b1bf92 con test rojo→verde (`tests/restore_toc.bats`). |
| 3. Secrets | hecho | Variables por entorno; `deploy/.env.example` sin valores. gitleaks 8.18.4 (historial y árbol) y 8.30.1: sin hallazgos (la CI del repo usa gitleaks 8.21.2 en Docker, también verde). |
| 4. Catálogo | hecho (en `develop`) | `catalogo.yaml`: listmonk **AGPL-3.0**, PostgreSQL, Supabase como servicio externo (Ley 17.336), imágenes por digest, variables, contrato y resultado del ensayo, con la advertencia del dump sin cifrar. |
| 5. Despliegue | **no desplegado** | API de Coolify: 0 aplicaciones. |

## CodeQL en la release #3 (por qué no la mergeé)

- `check-env.py:186` imprimía la **longitud** de cada clave secreta. Lo corregí (PR #4): ahora imprime solo nombre y veredicto. CodeQL la sigue marcando, porque el nombre de la clave sale de `kit['env_secretas']` y su heurística trata esos **nombres** como secreto.
- `check-env.py:126` imprime la lista de violaciones, que contiene nombres de variable, nunca valores.
- Ambas son, leyendo el código, falsos positivos. **No las descarté** en code scanning ni renombré variables para esquivar al escáner: CodeQL no es un check obligatorio de la regla de `main`, pero mergear con él en rojo sería forzarlo. Decisión para César: descartar las dos alertas como falso positivo (justificación arriba) y mergear #3 con `AUTORIZAR_MAIN=1 gh pr merge 3 --merge`.

## Residuo del ensayo

Una corrida fallida del ensayo (antes de corregir permisos del init) dejó contenedores detenidos/creados del proyecto efímero `ensayo-listmonk-1588930` (`app`, `configure`, `prepare`, `preflight`, `supabase`), su red `ensayo-listmonk-1588930_default`, el volumen `ensayo-listmonk-1588930-uploads` y el directorio `~/Dev/ai-worktrees/_ensayos/ensayo-listmonk-wozpQb`. El sandbox me negó borrarlos. Son solo del ensayo: se pueden quitar con `docker rm -f` de esos cinco contenedores, `docker network rm` y `docker volume rm` de esos nombres.
