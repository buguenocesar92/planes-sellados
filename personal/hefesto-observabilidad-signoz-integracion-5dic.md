# hefesto-observabilidad-signoz — Integración (5/6-dic-2026)

Repo: `Hefesto-spa/hefesto-observabilidad-signoz` · Entidad: Hefesto · Token `buguenocesar92` · push por SSH.

**Estado inicial:** `develop` y `main` al día (todos los PR anteriores mergeados y liberados), sin PR abiertos ni ramas
de integración en el remoto. El kit tenía compose y contrato de respaldo, pero **no** tenía `deploy/`, ni
`catalogo.yaml`, y el respaldo solo se ejercitaba con `docker` simulado. No había trabajo previo de integración en disco para este kit (la ruta `.worktrees/<kit>/` del encargo no existe). Sin PR abiertos ni ramas de integración en el remoto: todo lo anterior (contrato de respaldo, PR de cierre) ya estaba mergeado y liberado.

**Qué hice:** rama `feature/integracion-signoz` desde `origin/develop` (worktree
`/home/cesar/Dev/ai-worktrees/hefesto-observabilidad-signoz-integracion-5dic`) → PR a `develop` → CI verde → merge `--merge` → release
`develop` → `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.

PR: https://github.com/Hefesto-spa/hefesto-observabilidad-signoz/pull/8   Merge develop: `627822def11107ab0a9f66edc98832d097f1a4ac`
Release: https://github.com/Hefesto-spa/hefesto-observabilidad-signoz/pull/9   Release main: `3ddbe774348315a2f9588a542c856999dd3301d9`
Commits: `1098eed` feat(integracion) (receta, catálogo, ensayo y los dos fixes con sus regresiones)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue | **hecho** | `deploy/compose.yaml` (el compose raíz con los montajes referidos a la raíz), `deploy/.env.example` (solo nombres) y `deploy/README.md` (orden de instalación y cómo se levanta). `tests/receta_despliegue.bats` exige que `deploy/compose.yaml` renderice los mismos servicios/volúmenes/redes que el raíz y que toda variable del compose esté en la plantilla (el mismo test en los siete kits; su detección de deriva y de variable faltante se comprobó en rojo en el kit de métricas). |
| 2. Respaldo y restauración **probados** | **hecho** | Metastore PostgreSQL 16 del kit en un proyecto efímero; ClickHouse y Keeper creados sin arrancar, con un archivo sembrado en sus volúmenes: `seeded_rows=1` → `backup-signoz.sh` → `check_backup.py` → `DROP TABLE` (`tables_after_drop=0`) y volúmenes vaciados → `restore-signoz.sh --confirmar … --force` (confirmación «SI SEGURO» por stdin) → **`restored_rows=1`**, **`restored_files=1`** (clickhouse y keeper). El ensayo (`tests/ensayo_restauracion.sh`) corre en la CI: log del run `47664677025` con `restored_rows=1`. El kit usa `backup-signoz.sh` y `restore-signoz.sh` (el contrato admite nombres de shell); no se añadieron envoltorios `.py` para no duplicar entradas. |
| 3. Secrets | **hecho** | Solo por variable de entorno; `deploy/.env.example` sin valores (lo verifica bats). `gitleaks 8.18.4 detect` (la versión de la CI) sin hallazgos; `.gitleaks.toml` conserva solo `[allowlist]`, que cargan 8.18.4 y 8.30.1. El ensayo usa valores aleatorios generados al vuelo, nunca reales. |
| 4. Catálogo | **hecho** | `catalogo.yaml` en el kit: software e imagen por digest, receta, variables (secretos/configuración), estado del despliegue, URL (`null`), contrato de respaldo y licencia: SigNoz 0.146.0 Community — **MIT** (fuera de `ee/`, bajo SigNoz Enterprise License); colector **AGPL-3.0**; ClickHouse Apache-2.0, con la nota de la Ley 17.336. El repo del portal **no se tocó**. |
| 5. Despliegue | **no desplegado** | Ver Producción. |

## Fallos encontrados por el ensayo real

**Dos fallos reales: ningún respaldo se podía restaurar.** (1) `backup-signoz.sh` escribe `.COMPLETO` después del manifiesto y la cobertura del contrato lo contaba como no declarado: `check_backup.py` y `restore-signoz.sh` rechazaban todo respaldo (`sin declarar: .COMPLETO`). (2) `restore-signoz.sh` leía `manifest.sha256` dejando un espacio delante del nombre (`declara ' postgres-metastore.dump' pero no está en la carpeta`). Ambos corregidos, con prueba de regresión en `tests/backup_restore.bats` comprobada en rojo antes del fix.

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
3. El ensayo no arranca ClickHouse: prueba el respaldo en frío de sus volúmenes, no que ClickHouse lea los datos restaurados.
4. La vía B (Foundry nativo en Coolify) sigue sin probar, como ya declaraba `docs/02-INSTALACION-COOLIFY.md`.
