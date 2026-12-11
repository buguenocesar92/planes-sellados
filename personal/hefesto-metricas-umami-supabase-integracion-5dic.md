# hefesto-metricas-umami-supabase — Integración (5/6-dic-2026)

Repo: `Hefesto-spa/hefesto-metricas-umami-supabase` · Entidad: Hefesto · Token `buguenocesar92` · push por SSH.

**Estado inicial:** `develop` y `main` al día (todos los PR anteriores mergeados y liberados), sin PR abiertos ni ramas
de integración en el remoto. El kit tenía compose y contrato de respaldo, pero **no** tenía `deploy/`, ni
`catalogo.yaml`, y el respaldo solo se ejercitaba con `docker` simulado. No había trabajo previo de integración en disco para este kit (la ruta `.worktrees/<kit>/` del encargo no existe). Sin PR abiertos ni ramas de integración en el remoto: todo lo anterior (contrato de respaldo, PR de cierre) ya estaba mergeado y liberado.

**Qué hice:** rama `feature/integracion-umami` desde `origin/develop` (worktree
`/home/cesar/Dev/ai-worktrees/hefesto-metricas-umami-supabase-integracion-5dic`) → PR a `develop` → CI verde → merge `--merge` → release
`develop` → `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.

PR: https://github.com/Hefesto-spa/hefesto-metricas-umami-supabase/pull/9   Merge develop: `a59d6836e91afa3bf2950d739555e79cc8a6134d`
Release: https://github.com/Hefesto-spa/hefesto-metricas-umami-supabase/pull/10   Release main: `ae8b13d012dba1a1b6aa82c09a1b1df821edd5e2`
Commits: `34212e9` feat(integracion) · `56f6058` test(respaldo) · `c390096` fix(respaldo) · `95f5e2e` test(receta)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue | **hecho** | `deploy/compose.yaml` (el compose raíz con los montajes referidos a la raíz), `deploy/.env.example` (solo nombres) y `deploy/README.md` (orden de instalación y cómo se levanta). `tests/receta_despliegue.bats` exige que `deploy/compose.yaml` renderice los mismos servicios/volúmenes/redes que el raíz y que toda variable del compose esté en la plantilla (el mismo test en los siete kits; su detección de deriva y de variable faltante se comprobó en rojo en el kit de métricas). |
| 2. Respaldo y restauración **probados** | **hecho** | PostgreSQL 17 efímero con `sql/01-supabase-app.sql` aplicado y los scripts conectados como `umami_app` (sin privilegios, como en Supabase): `seeded_rows=1` → `backup.py` → `check_backup.py` → `DROP TABLE` (`tables_after_drop=0`) → `restore.py --confirmar` → **`restored_rows=1`**. El ensayo (`tests/ensayo_restauracion.sh`) corre en la CI: log del run `47664697115` con `restored_rows=1`. `backup.py`, `check_backup.py` ya existían. Se añadió `scripts/restore.py`, que delega en `restore_db.py` (sin duplicar validaciones). |
| 3. Secrets | **hecho** | Solo por variable de entorno; `deploy/.env.example` sin valores (lo verifica bats). `gitleaks 8.18.4 detect` (la versión de la CI) sin hallazgos; `.gitleaks.toml` conserva solo `[allowlist]`, que cargan 8.18.4 y 8.30.1. El ensayo usa valores aleatorios generados al vuelo, nunca reales. |
| 4. Catálogo | **hecho** | `catalogo.yaml` en el kit: software e imagen por digest, receta, variables (secretos/configuración), estado del despliegue, URL (`null`), contrato de respaldo y licencia: Umami 3.4.0 — **MIT**, con la nota de la Ley 17.336. El repo del portal **no se tocó**. |
| 5. Despliegue | **no desplegado** | Ver Producción. |

## Fallos encontrados por el ensayo real

**Fallo real encontrado y corregido** (`c390096`): `restore_db.py` abortaba con `must be owner of schema public` al restaurar con el rol de aplicación, porque el filtro del TOC quitaba la entrada `SCHEMA public` pero no su `COMMENT ON SCHEMA public`. En Supabase el dueño de `public` es `postgres`: ninguna restauración hecha como indica el kit podía completarse. El ensayo pasó de rojo a verde con el fix.

## CI

PR a `develop` y release a `main`: `Compose, sintaxis, pruebas y secretos` **success**, `Analisis de vulnerabilidades y
secretos` **success** (y CodeQL donde el repo lo tiene). Suite bats local: 18/18.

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
