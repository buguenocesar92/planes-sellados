# hefesto-radar-freshrss-supabase — Integración (5/6-dic-2026)

Repo: `Hefesto-spa/hefesto-radar-freshrss-supabase` · Entidad: Hefesto · Token `buguenocesar92` · push por SSH.

**Estado inicial:** `develop` y `main` al día (todos los PR anteriores mergeados y liberados), sin PR abiertos ni ramas
de integración en el remoto. El kit tenía compose y contrato de respaldo, pero **no** tenía `deploy/`, ni
`catalogo.yaml`, y el respaldo solo se ejercitaba con `docker` simulado. No había trabajo previo de integración en disco para este kit (la ruta `.worktrees/<kit>/` del encargo no existe). Sin PR abiertos ni ramas de integración en el remoto: todo lo anterior (contrato de respaldo, PR de cierre) ya estaba mergeado y liberado.

**Qué hice:** rama `feature/integracion-freshrss` desde `origin/develop` (worktree
`/home/cesar/Dev/ai-worktrees/hefesto-radar-freshrss-supabase-integracion-5dic`) → PR a `develop` → CI verde → merge `--merge` → release
`develop` → `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.

PR: https://github.com/Hefesto-spa/hefesto-radar-freshrss-supabase/pull/9   Merge develop: `d6e3034dc5e9c331c11bec3494a37853a7d5b5f7`
Release: https://github.com/Hefesto-spa/hefesto-radar-freshrss-supabase/pull/10   Release main: `8c5a71950ae392594843993f4a77b1e946bfa11f`
Commits: `f18024e` feat(integracion) · `6b917ab` fix(respaldo) · `c367f03` test(receta)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue | **hecho** | `deploy/compose.yaml` (el compose raíz con los montajes referidos a la raíz), `deploy/.env.example` (solo nombres) y `deploy/README.md` (orden de instalación y cómo se levanta). `tests/receta_despliegue.bats` exige que `deploy/compose.yaml` renderice los mismos servicios/volúmenes/redes que el raíz y que toda variable del compose esté en la plantilla (el mismo test en los siete kits; su detección de deriva y de variable faltante se comprobó en rojo en el kit de métricas). |
| 2. Respaldo y restauración **probados** | **hecho** | PostgreSQL 17 efímero con `sql/01-supabase-app.sql` y rol `freshrss_app`, clave age desechable, `app` suplente: `seeded_rows=1` → `backup.py` → `check_backup.py` → `DROP TABLE` y volúmenes `data`/`extensions` vaciados → `restore.py --confirmar` → **`restored_rows=1`**, **`restored_files=1`** en los dos volúmenes. El ensayo (`tests/ensayo_restauracion.sh`) corre en la CI: log del run `47664718301` con `restored_rows=1`. `backup.py`, `check_backup.py`, `restore_db.py`, `restore_files.py` ya existían. Se añadió `scripts/restore.py`, que orquesta los dos. |
| 3. Secrets | **hecho** | Solo por variable de entorno; `deploy/.env.example` sin valores (lo verifica bats). `gitleaks 8.18.4 detect` (la versión de la CI) sin hallazgos; `.gitleaks.toml` conserva solo `[allowlist]`, que cargan 8.18.4 y 8.30.1. El ensayo usa valores aleatorios generados al vuelo, nunca reales. |
| 4. Catálogo | **hecho** | `catalogo.yaml` en el kit: software e imagen por digest, receta, variables (secretos/configuración), estado del despliegue, URL (`null`), contrato de respaldo y licencia: FreshRSS 1.30.1 — **AGPL-3.0**, con la nota de la Ley 17.336. El repo del portal **no se tocó**. |
| 5. Despliegue | **no desplegado** | Ver Producción. |

## Fallos encontrados por el ensayo real

**Mismo fallo real** (`6b917ab`): `COMMENT ON SCHEMA public` hacía abortar `pg_restore` con el rol de aplicación. Corregido.

## CI

PR a `develop` y release a `main`: `Compose, sintaxis, pruebas y secretos` **success**, `Analisis de vulnerabilidades y
secretos` **success** (y CodeQL donde el repo lo tiene). Suite bats local: 20/20.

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
3. `VOLUME_PREFIX` está en el `.env.example` raíz pero el compose no lo usa (volúmenes sin nombre fijo); no se incluyó en `deploy/.env.example`. Conviene limpiarlo o usarlo.
4. Sin `AGE_RECIPIENT` los volúmenes `data` y `extensions` no se respaldan (diseño del contrato).
