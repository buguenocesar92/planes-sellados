# arcop-open-gen-auditor-sistema-completo · arcop-ci-node-20261030 (2026-10-30)

El CI del repo ahora valida lo que el repo contiene: el paquete Composer y los dos paquetes Node. Rama `feature/ci-node-20261030`, cuatro commits locales (`21a29ac`, `0b624d0`, `fc2d0f5`, `a3f5ae0`), sin push. Revisión del arquitecto: APROBADO, salida 0.

- `composer.lock` pasa a estar versionado (Laravel 13.39.0, pest 4.7.8, phpstan 2.3.4): sin lock, cada run resolvía el último Laravel admisible y el CI dejó de ser reproducible. No se corrió `composer update`.
- `AccionesController::formulario` ya no desreferencia `Request::route()` sin comprobar: sin ruta responde 404. Era el error que PHPStan nivel 8 rechazaba desde que el CI resolvió Laravel 13.
- `ci.yml`: job PHP (Pint, PHPStan, Pest, `composer audit`) y job Node con matriz de `packages/arcop-open` y `apps/gen-auditor` (`npm ci`, tests, build si existe, `npm audit --audit-level=high`). Antes ningún paso tocaba `apps/` ni `packages/`: el PR #1 (body-parser) entró sin un check que cubriera lo que cambiaba. Acciones fijadas por SHA, `permissions: contents: read` y runner elegido por la variable `RUNNER_CI`.
- La Tarea 4 (hallazgo MEDIUM de la revisión de seguridad del PR #2) quitó la excepción de Dependabot: `runs-on` ya no lleva `github.actor`, así que `RUNNER_CI` es el único interruptor y los PR de dependencias sin revisar no llegan al runner propio.
- Verificado en local con Node 24 (la versión del CI): arcop-open 12/12, gen-auditor 29/29, 0 vulnerabilidades en ambos; PHP 86 passed / 1 skipped, PHPStan sin errores, `actionlint` limpio. Escáneres estáticos: 0 hallazgos altos ni medios.
- Pendiente de César: `gh variable set RUNNER_CI --body xeon` para mover los jobs a los runners del Xeon; mientras tanto siguen en `ubuntu-latest`, que no arranca sin saldo en la cuenta.
- Sin probar: la ejecución real del workflow en GitHub (no hubo push). La frontera entre entidades —paquete Composer municipal y productos Node de Hefesto bajo el mismo repo— sigue abierta y es decisión de César.
