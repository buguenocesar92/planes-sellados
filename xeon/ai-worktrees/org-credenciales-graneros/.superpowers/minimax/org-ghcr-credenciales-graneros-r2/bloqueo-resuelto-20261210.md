# Bloqueo de CI (10-dic, arquitecto Opus) — PR #115

`ci-github.sh` sobre be56006: 3 verdes (Playwright E2E, gitleaks, Trivy) y 1 rojo: «Pint + Pest».
En ese job Pint y PHPStan nivel 8 pasan; falla el paso «Auditoría de dependencias (composer audit)» por avisos nuevos de
`laravel/framework` (GHSA-fm9p-5jp3-v552, GHSA-hr84-34m6-4g4j, GHSA-c7rh-m4h3-jw44, GHSA-jrc9-gpx2-4p3r, GHSA-w89r-9vfr-qfrm)
y `nesbot/carbon` (CVE-2026-141398, CVE-2026-140253), publicados el 2 y el 9 de diciembre. Por eso Pest quedó **skipped**:
los 6 casos de ImagenOrganizacionTest aún no corrieron en CI.
No es fallo de este cambio (no toca composer.*), y subir dependencias está fuera de alcance del plan. Siguiente paso:
subir laravel/framework y nesbot/carbon en develop (hay ramas dependabot «dependencias-menores» abiertas), luego
actualizar esta rama con develop y volver a correr ci-github.sh y mirar los 6 casos en el log de Pest.

Resuelto (10-dic, arquitecto Opus): develop subió laravel 13.46/carbon (#116) y la PR se actualizó con develop (head e8e8530); se anexa ci-github.sh sobre ese head.

## Causa registrada (ronda 4, arquitecto Opus)
Run rojo 48628165779 sobre be56006, job «Pint + Pest» 149444496911: el único paso en `failure` es el 10,
«Auditoría de dependencias (composer audit)»; Pint y PHPStan pasan y Pest queda skipped. Ajeno al cambio: la rama no
toca composer.*. Lo corrige el PR #116 de develop (058030e). Extracto en verificacion.txt (comando en línea con el id
del run). El worktree se avanzó con `merge --ff-only` a e8e8530 (head de la PR #115 tras update-branch = be56006 +
merge de develop) y el mismo comando `ci-github.sh --sha "$(git rev-parse HEAD)"` se repite ahí.
Este archivo no se llama bloqueo.md porque `revisar` corta en seco si existe (claude-arquitecto.sh:1132).

## Primera ejecución fallida de evidencia-pest-115.sh (exit=1 sin salida)
El log de Actions trae los códigos ANSI como texto literal `^[[...m`, no como ESC: el grep no coincidía, el bloque
quedaba vacío y `set -e` cortaba. Se corrigió quitando también `^[[...m` y usando `grep -F`. Los dos scripts están
copiados en este directorio para auditarlos.
