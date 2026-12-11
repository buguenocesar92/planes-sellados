# hefesto-scaffold — cierre 2026-10-29

**`main` final:** `0c41d8e` (release #47). 0 PRs abiertos.

## Fusionado
- #38 hotfix `permissions:` duplicado → `main` 64f7870 con CI/Generador/Supply chain en `success`.
- #39 bumps de Dependabot #18/#19 reaplicados (sus runs no reciben secretos de Actions; #18/#19 cerrados).
- #41 sync `main → develop` (CVE Filament 5.11.0, proxies fail-closed; lo abrió otra sesión ya terminada).
- #43 generador:
  - Imports ordenados tras `--shared` (Pint rojo de fábrica).
  - `vitest ^5.0.5` + `@types/node ^22.12` (la consola inertia-react no se generaba con npm 10).
- #44 `security --sast`:
  - Ejecuta semgrep e informa `missing`.
  - La salida de semgrep queda en regla/ruta/línea, sin el secreto.
- #45 handoff actualizado. #46 release `develop → main`.
- #42 README de rojos de entorno, corregido (npm 10 ya no es de entorno) y llevado a `main` por #47.
- Suite completa de `develop` cc5ad69 (= árbol de `main` 0c41d8e) con MariaDB: 1132 verdes, 0 fallos.

## Verificación
- Revisión del arquitecto (Opus) APROBADA en los 4 slugs, construidos por constructores Claude (Sonnet/Haiku).
- Suite en serie con MariaDB: 1079 pasan, 0 fallan.
- E2E real `--shared=hefesto --frontend=inertia-react` con npm 10.9.8, todos con exit 0:
  - composer install
  - npm ci
  - vitest 27/27
  - tsc
  - pint
- Pint y PHPStan 8 limpios. agent-harness 10/10. gitleaks y strix-guard sin secretos.

## Pendiente
- **CI de GitHub sin cuota** («recent account payments have failed / spending limit»).
  - Desde #43 ningún job arranca.
  - #41, #43, #44, #45 y #46 se fusionaron con evidencia local, por decisión de César.
  - Al restablecer el cobro: re-ejecutar los runs de `0c41d8e` (re-ejecución de prueba a las 21:3x: sigue sin cuota) y aceptar solo `success`/`skipped`.
- Opcional: crear el secreto de Dependabot `COMPOSER_GH_TOKEN` para que sus PRs pasen solos.
