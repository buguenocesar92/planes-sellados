# hefesto-tareas-vikunja-supabase — Integración (5/6-dic-2026)

Repo: `Hefesto-spa/hefesto-tareas-vikunja-supabase` · Entidad: Hefesto · Token `buguenocesar92` · push por SSH.

**Estado inicial:** `develop` y `main` al día (todos los PR anteriores mergeados y liberados), sin PR abiertos ni ramas
de integración en el remoto. El kit tenía compose y contrato de respaldo, pero **no** tenía `deploy/`, ni
`catalogo.yaml`, y el respaldo solo se ejercitaba con `docker` simulado. Había un worktree previo en `/tmp/hefesto-integracion-worktrees/hefesto-tareas-vikunja-supabase` (rama local `feature/integracion-5dic-2026`, nunca publicada, **basada en la rama `coolify` y no en `develop`**). **No se reutilizó**: quitaba los `:?` de fallo temprano del compose raíz, su `deploy/compose.yaml` era un `include` de 2 líneas, el catálogo no traía licencia y `.gitleaks.toml` quedaba solo con `[[allowlists]]`. Se rehízo sobre `origin/develop`; ese worktree quedó intacto.

**Qué hice:** rama `feature/integracion-vikunja` desde `origin/develop` (worktree
`/home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-5dic`) → PR a `develop` → CI verde → merge `--merge` → release
`develop` → `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.

PR: https://github.com/Hefesto-spa/hefesto-tareas-vikunja-supabase/pull/7   Merge develop: `6995842273dc4b13868aab77340d2bb2193f3cc4`
Release: https://github.com/Hefesto-spa/hefesto-tareas-vikunja-supabase/pull/8   Release main: `c3dc157f62bf2e7693270ec83d740ce24a3f6389`
Commits: `16e72c5` feat(integracion) · `04c084f` fix(respaldo) · `afc2c0e` test(receta)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue | **hecho** | `deploy/compose.yaml` (el compose raíz con los montajes referidos a la raíz), `deploy/.env.example` (solo nombres) y `deploy/README.md` (orden de instalación y cómo se levanta). `tests/receta_despliegue.bats` exige que `deploy/compose.yaml` renderice los mismos servicios/volúmenes/redes que el raíz y que toda variable del compose esté en la plantilla (el mismo test en los siete kits; su detección de deriva y de variable faltante se comprobó en rojo en el kit de métricas). |
| 2. Respaldo y restauración **probados** | **hecho** | PostgreSQL 17 efímero con `sql/01-supabase-app.sql` y rol `vikunja_app`, clave age desechable, `app` sustituida por un suplente (backup.py exige que esté activa): `seeded_rows=1` → `backup.py` → `check_backup.py` → `DROP TABLE` (`tables_after_drop=0`) y volumen `files` vaciado → `restore.py --confirmar` → **`restored_rows=1`**, **`restored_files=1`**. El ensayo (`tests/ensayo_restauracion.sh`) corre en la CI: log del run `47664707740` con `restored_rows=1`. `backup.py`, `check_backup.py`, `restore_db.py`, `restore_files.py` ya existían. Se añadió `scripts/restore.py`, que orquesta los dos restauradores. `tests/regression.py` distinguía el kit de Ghost por la existencia de `restore.py` (11 regresiones en rojo al añadirlo): ahora lo distingue por `restore_db.py`. |
| 3. Secrets | **hecho** | Solo por variable de entorno; `deploy/.env.example` sin valores (lo verifica bats). `gitleaks 8.18.4 detect` (la versión de la CI) sin hallazgos; `.gitleaks.toml` conserva solo `[allowlist]`, que cargan 8.18.4 y 8.30.1. El ensayo usa valores aleatorios generados al vuelo, nunca reales. |
| 4. Catálogo | **hecho** | `catalogo.yaml` en el kit: software e imagen por digest, receta, variables (secretos/configuración), estado del despliegue, URL (`null`), contrato de respaldo y licencia: Vikunja 2.7.0 — **AGPL-3.0-or-later**, con la nota de la Ley 17.336. El repo del portal **no se tocó**. |
| 5. Despliegue | **no desplegado** | Ver Producción. |

## Fallos encontrados por el ensayo real

**Mismo fallo real que en los demás kits Supabase** (`04c084f`): `COMMENT ON SCHEMA public` hacía abortar `pg_restore` con el rol de aplicación. Corregido.

## CI

PR a `develop` y release a `main`: `Compose, sintaxis, pruebas y secretos` **success**, `Analisis de vulnerabilidades y
secretos` **success** (y CodeQL donde el repo lo tiene). Suite bats local: 82/82.

## Producción

API `http://10.77.0.1:8000`, consultada al inicio y al cierre (6-dic-2026): **0 aplicaciones**, 0 bases de datos,
1 servicio (`supabase`, ajeno a este kit). El proyecto `hefesto` (entorno `production`) tiene 0 aplicaciones y 0
servicios. **El kit no está desplegado y no se afirma lo contrario.** El repo no tiene flujo de despliegue desde
GitHub (solo `ci.yml`) ni usa tags. El alta es manual: recurso *Docker Compose* en el proyecto `hefesto`, rama
`main`, *Docker Compose Location* `/deploy/compose.yaml` (o `/compose.yaml`, que renderiza igual), variables de
`deploy/.env.example` como Secrets, y dominio según `deploy/README.md`.

## Qué quedó a medias

1. **Sin despliegue**: el alta en Coolify es manual (ver Producción).
2. La ruta de compose en Coolify (`/deploy/compose.yaml` con montajes `../`) no se pudo probar contra Coolify; si no resuelve `../`, usar `/compose.yaml` (renderizado idéntico, lo exige la CI).
3. Sin `AGE_RECIPIENT` el respaldo sale **sin dump ni adjuntos** (es el diseño del contrato; lo declara el manifiesto y `catalogo.yaml`). Hay que configurarlo antes de dar el respaldo por operativo.
