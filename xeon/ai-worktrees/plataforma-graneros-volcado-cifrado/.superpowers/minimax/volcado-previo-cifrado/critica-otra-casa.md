# Crítica de otra casa — volcado-previo-cifrado (ronda 4)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 06:48 -0300
- Plan criticado: sha256 f55a47a3b199ccde

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T06:44:40-03:00 contexto: git archive HEAD 84dd498 + .superpowers/minimax/volcado-previo-cifrado/plan.md
---
Se contrastó `.superpowers/minimax/volcado-previo-cifrado/plan.md` (r4) contra el código real del repositorio. No se encontraron objeciones de fondo ni de forma:

- **Rutas, líneas y contratos verificados:**
  - Bloques de respaldo, avisos de `volver_atras` y pasos posteriores en [imagen-registro-accesos.yml](file:///home/cesar/.cache/agy1.RLI3UH/.github/workflows/imagen-registro-accesos.yml#L459-L540) e [imagen-escaneo-archivos.yml](file:///home/cesar/.cache/agy1.RLI3UH/.github/workflows/imagen-escaneo-archivos.yml#L463-L543).
  - Clave pública, marca de cierre, tamaño mínimo y rotación/comparación nocturna en [lib-respaldo.sh](file:///home/cesar/.cache/agy1.RLI3UH/deploy/respaldos/lib-respaldo.sh#L7-L93) y [respaldo-graneros.sh](file:///home/cesar/.cache/agy1.RLI3UH/deploy/respaldos/respaldo-graneros.sh#L27-L122).
  - Compatibilidad de restauración (`--archivo`, `--contenedor`, `--motor`, `--detener`, descifrado, marca de cierre y carga MariaDB con `--databases --add-drop-database`) en [restaurar-graneros.sh](file:///home/cesar/.cache/agy1.RLI3UH/deploy/respaldos/restaurar-graneros.sh#L70-L234) y nombres de contenedores en [registro-accesos-graneros/docker-compose.yml](file:///home/cesar/.cache/agy1.RLI3UH/registro-accesos-graneros/docker-compose.yml#L3-L81), [escaneo-archivos-graneros/docker-compose.yml](file:///home/cesar/.cache/agy1.RLI3UH/escaneo-archivos-graneros/docker-compose.yml#L3-L120) e [islas.conf](file:///home/cesar/.cache/agy1.RLI3UH/deploy/respaldos/islas.conf#L14).
  - Tests Pest afectados en [registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php](file:///home/cesar/.cache/agy1.RLI3UH/registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php#L62-L69) y [escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php](file:///home/cesar/.cache/agy1.RLI3UH/escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php#L62-L69), inocuidad sobre ambos `WorkflowVuelveAtrasTest.php` y [vuelta-atras-imagen-local.bats](file:///home/cesar/.cache/agy1.RLI3UH/deploy/tests/vuelta-atras-imagen-local.bats#L51-L68).
  - Documentación y runbooks en [docs/RESPALDOS.md](file:///home/cesar/.cache/agy1.RLI3UH/docs/RESPALDOS.md#L126-L143), [registro-accesos-graneros/README-despliegue.md](file:///home/cesar/.cache/agy1.RLI3UH/registro-accesos-graneros/README-despliegue.md#L20-L150) y [escaneo-archivos-graneros/README-despliegue.md](file:///home/cesar/.cache/agy1.RLI3UH/escaneo-archivos-graneros/README-despliegue.md#L20).
- **Seguridad y verificabilidad:** la contraseña viaja solo por `MYSQL_PWD` dentro del contenedor, no se escribe SQL en claro ni redirecciones `>` a archivo, se aplican `umask 077`, `pipefail`, verificación de marca de cierre y piso de 512 bytes, escritura a `.parcial` con trampas `EXIT`/`INT`/`TERM` y renombre atómico; los 10 tests BATS y los criterios locales y de CI (`shell` y `servicios` en [ci.yml](file:///home/cesar/.cache/agy1.RLI3UH/.github/workflows/ci.yml#L197-L318)) son concretos y verificables.

CRITICA: SIN_OBJECIONES
--- rc=0
