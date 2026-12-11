# storage-onedrive-docker-2fa — cierre 5-dic-2026

## Estado inicial
- `Hefesto-spa/storage-onedrive-docker-2fa` (público). `main` = `develop` = `6bb4df4` («Importa el código desde storage-onedrive-docker-2fa.zip»). **Sin CI versionada**: el repositorio no tenía ningún workflow en `.github/workflows`; el único análisis era el *CodeQL Setup* dinámico de GitHub.
- PR #1 «ci: CodeQL en el repo (el análisis dinámico no corría con el repo archivado)» (`bugfix/ci-codeql` → `develop`), abierto por el carril anterior, con **la CI en rojo**: `Analyze (python)` y `Analyze (actions)` en `failure`.
- **El repositorio ya no está archivado** (`isArchived: false`): lo desarchivó el carril anterior para poder publicar la rama. No se vuelve a archivar (decisión de César) y no se tocó nada más de ese estado.

## Qué hice
1. **Diagnostiqué la causa real del rojo**, que no era el código ni los permisos: **dos setups de CodeQL conviviendo**. El repositorio tenía activo el *setup por defecto* de la plataforma (workflow dinámico `dynamic/github-code-scanning/codeql`, no versionado) y el PR agregaba el *setup avanzado* versionado. El error literal de la corrida `47597029708`:
   ```
   CodeQL analyses from advanced configurations cannot be processed when the default setup is enabled
   ```
   La corrida anterior (`CodeQL Setup`, 2026-12-04) sí falló por el archivado (los jobs quedaron `queued`, sin `runner_name` y sin logs: nunca llegaron a un runner), pero ese era un síntoma anterior.
2. **Dejé una sola configuración: la avanzada, versionada en el repositorio** — la que usa la organización cuando el análisis tiene que ser reproducible y aparecer en el PR. Para eso desactivé el setup por defecto:
   ```
   PATCH /repos/Hefesto-spa/storage-onedrive-docker-2fa/code-scanning/default-setup  {"state": "not-configured"}
   ```
   Comprobado: `GET .../code-scanning/default-setup` → `{"state":"not-configured"}`. El setup por defecto solo analizaba `python`; el workflow del repo analiza `python` **y** `actions` (los propios workflows) con `security-extended`.
3. **Terminé el trabajo a medias**: el repositorio no tenía CI y su test (`tests/check_config.py`) no lo ejecutaba nadie. Agregué `.github/workflows/ci.yml`, que renderiza la configuración de laboratorio desde `.env.example` y pasa ese test, más la sintaxis de los scripts de shell y de Python. No usa Docker ni secretos.
4. PR a `develop` con CI verde, merge `--merge`; luego PR `develop` → `main` («Release: …»), CI verde, merge con `AUTORIZAR_MAIN=1`.

## Resultado
- **PR a develop**: #1 «ci: CodeQL en el repo y CI de invariantes (el setup por defecto y el avanzado se pisaban)» — https://github.com/Hefesto-spa/storage-onedrive-docker-2fa/pull/1 — **MERGED**, merge `724c2bb12f864ba45bfc04a86635a5788e9e716a`.
- **Release a main**: PR #2 «Release: CodeQL en el repo y CI de invariantes» — https://github.com/Hefesto-spa/storage-onedrive-docker-2fa/pull/2 — **MERGED**, merge `9083ea4e0d0f5b002788eb09cb2976138a26fc34`.
- `main` = `9083ea4e`, `develop` = `724c2bb1`. La rama `bugfix/ci-codeql` se conserva (no se borran ramas).

## CI (evidencia)
- PR #1, commit `90272a7`: `Analyze (python)` **pass (51s)**, `Analyze (actions)` **pass (40s)**, `CodeQL` **pass (2s)**, `Invariantes del contenedor` **pass (9s)**.
- Corrida `47597029708` **re-ejecutada** tras desactivar el setup por defecto: `Analyze (python)` **success**, `Analyze (actions)` **success** (antes: `failure` con el error citado).
- PR #2 (release): los cuatro checks en **pass**.
- Push a `main` (`9083ea4e`): `CI` **success**, `CodeQL` **success**.
- Local: `cp .env.example .env && python3 scripts/render.py && python3 tests/check_config.py` → `PASS: static isolation, mount propagation, TOTP and header ordering`; `bash -n` en `setup.sh` y `scripts/*.sh` sin errores; `py_compile` de los scripts de Python sin errores.

## Producción
- **No despliega desde GitHub.** El repositorio entrega infraestructura (compose de Caddy + Authelia + File Browser + Rclone) para un host Linux; no hay workflow de despliegue ni imagen publicada. El despliegue es manual sobre el host: `sudo ./setup.sh prepare` y `docker compose up` (ver README). El propio README advierte: «No se ha ejecutado Docker en el entorno de generación. Completar las pruebas de aceptación antes de producción».
- No se tocó ningún host ni ningún servidor.

## Qué quedó a medias
- **Las pruebas de aceptación en Docker no existen**: el test del repositorio es estático (invariantes del compose y de la configuración renderizada). El compose, el montaje FUSE de Rclone y el portal con 2FA no se probaron en un host real, porque no hay host de pruebas ni CI con Docker en este repositorio. Es la brecha que el README ya declara.
- **El setup dinámico de CodeQL sigue listado como «active»** en la API de workflows (`dynamic/github-code-scanning/codeql`), pero es un residuo de la plataforma: con el setup por defecto en `not-configured` no vuelve a ejecutar (la última corrida dinámica fue la del 2026-12-04). Comprobado en las corridas posteriores: ninguna dinámica nueva.
- **El repositorio quedó público** (`visibility: public`). El plan de open source de Hefesto (`hefesto-plan-open-source-20261201.md`) avisa de que el código propio de casi todos los repos públicos es «todos los derechos reservados» y no trae licencia propia: este repositorio **no tiene `LICENSE`**. Si se mantiene público, falta decidir la licencia.

## Notas
- La causa del rojo no era el archivado (ese fue el síntoma del run del 2026-12-04) sino la convivencia de los dos setups de CodeQL. Con el setup por defecto desactivado, la corrida re-ejecutada quedó verde y la configuración que queda es la versionada en el repositorio.
- Se respetó la regla de no borrar ramas y de no tocar `main` sin PR.
