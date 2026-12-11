# hefesto-secretos-privatebin-supabase — Integración (5/6-dic-2026)

Repo: `Hefesto-spa/hefesto-secretos-privatebin-supabase` · Entidad: Hefesto · Token `buguenocesar92` · push por SSH.

**Estado inicial:** `develop` y `main` al día (todos los PR anteriores mergeados y liberados), sin PR abiertos ni ramas
de integración en el remoto. El kit tenía compose y contrato de respaldo, pero **no** tenía `deploy/`, ni
`catalogo.yaml`, y el respaldo solo se ejercitaba con `docker` simulado. Había un worktree previo (`.worktrees/hefesto-secretos-privatebin-supabase-integracion`, rama local `feature/integracion-kit-20261206`, nunca publicada) con `deploy/`, `catalogo.yaml` y un cambio en `.gitleaks.toml` sin commitear. **No se reutilizó tal cual**: su `deploy/.env.example` traía valores, el catálogo no tenía licencia ni contrato de respaldo y el cambio de `.gitleaks.toml` pasaba a `[[allowlists]]`, al revés de lo pedido (la CI usa 8.18.4 y la forma vigente `[allowlist]` carga en 8.18.4 y en 8.30.1). Se rehízo sobre `origin/develop` y ese worktree quedó intacto.

**Qué hice:** rama `feature/integracion-privatebin` desde `origin/develop` (worktree
`/home/cesar/Dev/ai-worktrees/hefesto-secretos-privatebin-supabase-integracion-5dic`) → PR a `develop` → CI verde → merge `--merge` → release
`develop` → `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.

PR: https://github.com/Hefesto-spa/hefesto-secretos-privatebin-supabase/pull/8   Merge develop: `12a41803e227ce0e9ce05cbf282d3aa8798c7a86`
Release: https://github.com/Hefesto-spa/hefesto-secretos-privatebin-supabase/pull/9   Release main: `27c1961f9f4fb30b9a4729f707f81a9fe2d1946d`
Commits: `379b63a` feat(integracion) (incluye el fix de restore_db.py) · `1b91ff9` test(receta)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue | **hecho** | `deploy/compose.yaml` (el compose raíz con los montajes referidos a la raíz), `deploy/.env.example` (solo nombres) y `deploy/README.md` (orden de instalación y cómo se levanta). `tests/receta_despliegue.bats` exige que `deploy/compose.yaml` renderice los mismos servicios/volúmenes/redes que el raíz y que toda variable del compose esté en la plantilla (el mismo test en los siete kits; su detección de deriva y de variable faltante se comprobó en rojo en el kit de métricas). |
| 2. Respaldo y restauración **probados** | **hecho** | PostgreSQL 17 efímero con `sql/01-supabase-app.sql` y rol `privatebin_app` (el `preflight` estricto del kit se ejecuta dentro de la restauración y pasa): `seeded_rows=1` → `backup.py` → `check_backup.py` → `DROP TABLE` → `restore.py --confirmar … --accept-note-resurrection` → **`restored_rows=1`**. El ensayo (`tests/ensayo_restauracion.sh`) corre en la CI: log del run `47664728656` con `restored_rows=1`. `backup.py`, `check_backup.py`, `restore_db.py` ya existían. Se añadió `scripts/restore.py` (delega en `restore_db.py`; no salta la confirmación de resurrección de notas, que es una decisión del operador). |
| 3. Secrets | **hecho** | Solo por variable de entorno; `deploy/.env.example` sin valores (lo verifica bats). `gitleaks 8.18.4 detect` (la versión de la CI) sin hallazgos; `.gitleaks.toml` conserva solo `[allowlist]`, que cargan 8.18.4 y 8.30.1. El ensayo usa valores aleatorios generados al vuelo, nunca reales. |
| 4. Catálogo | **hecho** | `catalogo.yaml` en el kit: software e imagen por digest, receta, variables (secretos/configuración), estado del despliegue, URL (`null`), contrato de respaldo y licencia: PrivateBin 2.0.6 — **Zlib/libpng** (núcleo) + GPLv2/BSD-3/MIT/Apache-2.0/CC-BY de sus bibliotecas, con la nota de la Ley 17.336. El repo del portal **no se tocó**. |
| 5. Despliegue | **no desplegado** | Ver Producción. |

## Fallos encontrados por el ensayo real

**Fallo real encontrado y corregido**: `pg_restore: error: could not execute query: ERROR: must be owner of schema public` al restaurar con `privatebin_app`. Causa: `COMMENT ON SCHEMA public` en el TOC. Corregido en `restore_db.py`.

## CI

PR a `develop` y release a `main`: `Compose, sintaxis, pruebas y secretos` **success**, `Analisis de vulnerabilidades y
secretos` **success** (y CodeQL donde el repo lo tiene). Suite bats local: 19/19.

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
