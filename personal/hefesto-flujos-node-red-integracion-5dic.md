# Cierre de integración — hefesto-flujos-node-red

Repo: `hefesto-flujos-node-red`

Estado inicial: el trabajo de integración existía en una rama local y la rama remota `develop` no existía. El repositorio no tenía workflows propios de CI para pull requests; GitHub sí ejecuta CodeQL dinámico. No había una receta única en `deploy/`, faltaba `scripts/check_backup.py`, el catálogo local y la configuración de `gitleaks`.

Qué hice: publiqué la rama `feature/integracion-kits-20261206`, abrí y fusioné el PR a `develop`, y publiqué el release de `develop` a `main`. La receta queda en `deploy/compose.yaml`, `deploy/.env.example` y `deploy/README.md`; el contrato de respaldo queda compuesto por `scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py`; el catálogo local está en `catalogo.yaml`.

PR: #2 — https://github.com/Hefesto-spa/hefesto-flujos-node-red/pull/2  
Merge develop: `7b2ddfdb5f1cae1aa9c366605faaf3990deea169`  
Release PR: #3 — https://github.com/Hefesto-spa/hefesto-flujos-node-red/pull/3  
Release main: `84e35106c4ba9deeae737450cd814943bfa0484b`

CI: no existe una CI propia bajo `.github/workflows`. GitHub ejecutó CodeQL dinámico para el release: run `47636348434`, jobs `Analyze (javascript-typescript)` y `Analyze (python)`, terminó `success`; run sobre el merge a `main` `47636365364`, terminó `success`. Evidencia: https://github.com/Hefesto-spa/hefesto-flujos-node-red/actions/runs/47636348434 y https://github.com/Hefesto-spa/hefesto-flujos-node-red/actions/runs/47636365364.

Verificación local: `docker compose config` terminó sin errores ni variables sin resolver para `compose.yaml` y `deploy/compose.yaml`. El ciclo real `backup.py` → `check_backup.py` → `restore.py` se ejecutó sobre un volumen vacío y el archivo restaurado coincidió con el original. `gitleaks detect --source . --config .gitleaks.toml` terminó limpio, sin una allowlist nueva.

Producción: no desplegado/no verificado en Coolify. La API respondió con 0 aplicaciones, 0 bases de datos y un único servicio llamado `supabase`, en estado `running:healthy`; no aparece ningún recurso Node-RED. La URL del catálogo permanece `pendiente-de-url-coolify`.

Qué quedó a medias:

- Falta crear y desplegar manualmente la aplicación Docker Compose en Coolify; la API no muestra un recurso Node-RED existente.
- Falta asignar el dominio y reemplazar `pendiente-de-url-coolify` en `catalogo.yaml` cuando exista el despliegue.
- El repositorio no tiene una CI propia de pull requests; CodeQL dinámico sí terminó verde en el PR de release y en `main`.
