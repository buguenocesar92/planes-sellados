## Revisión ronda 3: onboarding-selector (todo el diff desde `d6e1507`)

La revisión anterior no dejó ítems abiertos, así que no hay nada marcado [REPETIDO].

### Contra el plan

**Tarea 1 (PHP): cumple**
- **Modelo** (`app/Models/OnboardingStep.php`): la constante `PATRON_PRE_ACCION` usa `\A…\z`. `preAccionPermitida()` y `booted()` con `saving` quedan tal como pide el plan. El docblock explica el motivo (M-1) y deja dicho que la barrera no cubre `query()->update()`, `insert`, `upsert`, `saveQuietly` ni `withoutEvents`.
- **Controlador** (`app/Http/Controllers/OnboardingController.php:91-93`): el filtro sigue en su lugar y no se debilitó. `title` y `description` siguen escapados con `e()`; `element_selector` no cambia.
- **Formulario** (`StepsRelationManager.php:45-53`): tiene `->regex(OnboardingStep::PATRON_PRE_ACCION)` y `validationMessages`. El placeholder y el texto de ayuda son los del plan, con su `use`.
- **Migración**: es autocontenida y está protegida con `hasTable`. Recorre con `lazyById` y aplica las tres reglas en orden. `down()` queda vacío con su comentario, no toca `element_selector`, no escribe valores en el log y se puede correr dos veces sin cambiar el resultado (lo prueba el test).
- **CHANGELOG**: lo marca como cambio incompatible e incluye la nota «Sistema ya generado».

**Tarea 2 (JS): cumple**
- **JS**: `public/js/onboarding.js` usa `preAccionPermitida` en `prepareStep` y en `usableSteps`. Con un valor no permitido nunca consulta el DOM. Las tres claves nuevas se suman a `window.Onboarding` sin cambiar las existentes.
- **Caché**: `scripts.blade.php` pasa a `?v=2`.

**Tests**
- Son copias literales: el `diff -q` del paso final 1 da exit 0, y su contenido en el diff coincide con lo que pide el plan.
- Prueban el vector de verdad: el recorrido de punta a punta carga el JS real con `autoStart` y comprueba que no hubo clic ni consulta. El API se prueba con filas insertadas por debajo del modelo, y hay casos borde (salto de línea final, 65 caracteres, coma, descendiente).
- **Rojo y verde** con el mismo texto de comando:
  - Tarea 1: rojo con exit 2 (39 fallos) y verde con 42 pasados.
  - Tarea 2: rojo con «pulsó "button.fi-btn-danger"» y verde con `# pass 8 / # fail 0`.

**Verificación final**
- Pasos 1 a 7, todos con exit 0:
  - PHPStan `[OK] No errors`.
  - Pint `passed`.
  - `red-team-fuzzer`: 0 ALTO y 0 MEDIO.
  - `universal-pattern-detector`: solo 2 BAJO de «método extenso», en código que ya existía.
  - Árbol limpio.
- **Suite completa comparada contra la base** (comando literal del plan v2): «base: 1645 tests, 70 fallos | rama: 1688 tests, 70 fallos | nuevos: 0», exit 0. Los 43 tests de más son los 42 de `OnboardingPreAccionTest` más el envoltorio JS, que se omite porque el contenedor no tiene Node.
- En lo que leí no aparece `CARGA_MAX`. Solo pude revisarlo por tramos (los marcadores de comando y el cierre de cada corrida) porque no tuve Bash para buscarlo en todo el archivo.

**Alcance y seguridad**
- Solo cambian los 11 archivos que autoriza el plan. Nada en `.github/`, `composer.*`, `package*.json`, `tools/` ni `phpstan.neon`.
- No hay inyección, SSRF, IDOR ni secretos.
- Revisé dos riesgos más:
  - `tests/js/` viaja a los proyectos generados, pero el `vitest.config.ts` del preset inertia-react incluye solo `resources/js/consola/**`, así que no recoge esos tests.
  - En un proyecto generado con Node, el envoltorio PHP corre los tests JS y debería pasar.

### Atención antes del merge (no es un cambio para MiniMax)

El último registro de `verificacion.txt` (línea 8045) no es un paso del plan. Es `gh pr checks 213 --watch --fail-fast`, que termina con exit=1:
- **Falló** el job bloqueante «Proyecto generado (stan + test)», en 50 s.
- **Siguen pendientes** «Pint + Pest», «Playwright E2E» y «Trivy».

Qué sé y qué no:
- Desde aquí no puedo leer los logs.
- **Por qué probablemente es del entorno:** con 50 s el job alcanzó a lo más la instalación o la generación, que dependen de `COMPOSER_GH_TOKEN` y de paquetes privados. No llega a PHPStan ni a Pest, y el diff no toca nada del generador ni de Composer.
- **No lo atribuyo al diff, pero tampoco lo descarto.**

Antes del merge, alguien tiene que mirar el log de ese run (`actions/runs/46819249395`) y esperar a que terminen los otros tres jobs. Además, el PR #213 ya existe aunque la aprobación seguía provisional. Eso queda fuera del alcance del constructor y conviene confirmar quién lo publicó.

VEREDICTO: APROBADO
