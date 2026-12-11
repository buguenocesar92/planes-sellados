# hefesto-suscripciones-wallos-sqlite — Integración (5/6-dic-2026)

Repo: `Hefesto-spa/hefesto-suscripciones-wallos-sqlite` · Entidad: Hefesto · Token `buguenocesar92` · push por SSH.

**Estado inicial:** `develop` y `main` al día (todos los PR anteriores mergeados y liberados), sin PR abiertos ni ramas
de integración en el remoto. El kit tenía compose y contrato de respaldo, pero **no** tenía `deploy/`, ni
`catalogo.yaml`, y el respaldo solo se ejercitaba con `docker` simulado. Había un worktree previo (`.worktrees/hefesto-suscripciones-wallos-sqlite-integracion`, rama local `feature/integracion-kit-20261206`, nunca publicada) con `deploy/`, `catalogo.yaml` y un cambio en `.gitleaks.toml` sin commitear. **No se reutilizó tal cual**: `deploy/.env.example` con valores, catálogo sin licencia ni contrato, y `.gitleaks.toml` pasado a `[[allowlists]]` (al revés de lo pedido). Se rehízo sobre `origin/develop`; ese worktree quedó intacto.

**Qué hice:** rama `feature/integracion-wallos` desde `origin/develop` (worktree
`/home/cesar/Dev/ai-worktrees/hefesto-suscripciones-wallos-sqlite-integracion-5dic`) → PR a `develop` → CI verde → merge `--merge` → release
`develop` → `main` → CI verde → `AUTORIZAR_MAIN=1 gh pr merge --merge`.

PR: https://github.com/Hefesto-spa/hefesto-suscripciones-wallos-sqlite/pull/9   Merge develop: `1aa7139c86ea92f5d5a1364d5a903dc450eec662`
Release: https://github.com/Hefesto-spa/hefesto-suscripciones-wallos-sqlite/pull/10   Release main: `76746b2661720aeedc21d10487928e155238f2e6`
Commits: `10e81ec` feat(integracion) · `79b168d` test(receta)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue | **hecho** | `deploy/compose.yaml` (el compose raíz con los montajes referidos a la raíz), `deploy/.env.example` (solo nombres) y `deploy/README.md` (orden de instalación y cómo se levanta). `tests/receta_despliegue.bats` exige que `deploy/compose.yaml` renderice los mismos servicios/volúmenes/redes que el raíz y que toda variable del compose esté en la plantilla (el mismo test en los siete kits; su detección de deriva y de variable faltante se comprobó en rojo en el kit de métricas). |
| 2. Respaldo y restauración **probados** | **hecho** | Una `wallos.db` SQLite real en el volumen `db` de un proyecto efímero: `seeded_rows=1` → `backup.py` → `check_backup.py` → `DROP TABLE` dentro de la base (`tables_after_drop=0`) → volúmenes vaciados (el contrato solo restaura sobre destino vacío) → `restore.py --confirmar` → **`restored_rows=1`**, **`restored_files=1`** (`logos`). El ensayo (`tests/ensayo_restauracion.sh`) corre en la CI: log del run `47664746473` con `restored_rows=1`. `backup.py`, `restore.py`, `check_backup.py` ya existían y pasan el ensayo sin cambios. |
| 3. Secrets | **hecho** | Solo por variable de entorno; `deploy/.env.example` sin valores (lo verifica bats). `gitleaks 8.18.4 detect` (la versión de la CI) sin hallazgos; `.gitleaks.toml` conserva solo `[allowlist]`, que cargan 8.18.4 y 8.30.1. El ensayo usa valores aleatorios generados al vuelo, nunca reales. |
| 4. Catálogo | **hecho** | `catalogo.yaml` en el kit: software e imagen por digest, receta, variables (secretos/configuración), estado del despliegue, URL (`null`), contrato de respaldo y licencia: Wallos 5.8.3 — **GPL-3.0**, con la nota de la Ley 17.336. El repo del portal **no se tocó**. |
| 5. Despliegue | **no desplegado** | Ver Producción. |

## Fallos encontrados por el ensayo real

Sin fallos en los scripts.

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
3. **`db.tar.gz` (cuentas y hashes de contraseña) viaja sin cifrar** en el respaldo, a diferencia de los kits que cifran con age lo personal. Declarado en `catalogo.yaml` y en el PR; cambiarlo es una decisión del contrato.
