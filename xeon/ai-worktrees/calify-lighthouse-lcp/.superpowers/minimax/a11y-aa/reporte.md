# Reporte `a11y-aa` — 13 bloqueantes WCAG 2.2 AA de la PWA calify-fit

Rama `feature/claude-a11y-aa`, base `origin/main` (b9e6289). Implementado tarea por tarea según el
plan, en rojo → mínimo → verde, con un commit por tarea.

## Qué quedó hecho

| Tarea | Bloqueantes | Commit |
|---|---|---|
| 1 | Pruebas de aceptación en rojo + puerto de E2E configurable | `cdc4545` |
| — | Contratos de inactividad y de borradores (adelantados, ver abajo) | `cc7721b` |
| 2 | B2 foco en selectores de archivo, B3 borde de campos, B4 texto de ejemplo, B12 temporizador en móvil, B13 orientación, áreas táctiles 44×44 | `29af177` |
| 3 | B1 foco no tapado, B5 etiquetas visibles, B6 `aria-current`, B7 estado sin depender del color | `35fbdf0` |
| 4 | B8 región viva, B9 error en su formulario, foco tras envíos fallidos | `e0cd0be` |
| 5 | B11 nombre accesible y tabla de datos de las gráficas | `cbd1043` |
| 6 | B10 aviso previo al autobloqueo y borrador conservado cifrado | `422d7e0` |
| — | El origen del gateway simulado sigue al puerto configurable | `7563510` |
| Corrección ronda 2 | El borrador en memoria se limpia al borrar el espacio demo y al restaurar sin borrador | `cc93d21` |
| Corrección ronda 7 | Se retiran `phpstan.neon`, `pint.json` y `tools/phpstan-sentinel.php`: compuertas PHP que el plan no pide y que alteraban la configuración del backend | `1839d4c` |

## Desviaciones del plan (las dos resueltas, documentadas en `bloqueo.md`)

1. **`src/lib/idleLock.ts` y `src/lib/drafts.ts` se crearon antes de la Tarea 2** (con los contratos
   exactos que el plan fija en la Tarea 6). Motivo: `astro check` type-chequea `tests/**` y `e2e/**`,
   así que sin esos módulos el `npm run build` de cada verificación fallaba y ninguna tarea podía
   quedar en verde. La Tarea 6 conservó su alcance real (cableado del aviso, del temporizador y de la
   conservación cifrada).

2. **La regla global de movimiento reducido pasó a `transition-property:none`.** Motivo: con
   `transition-duration:.01ms` y `transition-property:all` (el valor inicial), toda cambio de estilo
   quedaba interpolado durante un cuadro y el estado elegido no era observable al medirlo. Ahora,
   con movimiento reducido, no hay transiciones.

Además, `e2e/support/sync.ts` tenía el origen `http://127.0.0.1:4517` fijo: al volver configurable el
puerto (Tarea 1), las pruebas de sincronización y gateway se quedaban sin servidor. Ahora siguen al
mismo puerto que `playwright.config.ts`.

## Verificación final (en `verificacion.txt`, con el código de salida real)

1. `npm run check` → 0 errores.
2. `npm test` → 51 archivos, 410 pruebas, todas en verde (50 archivos previos + `wcag-aa.test.ts`).
3. `npm run build && npx playwright test` → **70 pruebas en verde**: las 17 de `e2e/wcag-aa.e2e.ts`, la regresión
   `e2e/borradores.e2e.ts` y las 52 existentes (axe sigue en 0 en los seis escenarios, incluida la suite de tema claro).
4. `red-team-fuzzer .` → 0 alto, 0 medio. `universal-pattern-detector --with-semgrep .` → 0 alto,
   0 medio, 4 bajo (olores estructurales preexistentes del estilo del repo y el archivo de pruebas
   que el plan dicta literal).

La prueba de regresión de la ronda 2 falla antes de la corrección al conservar la nota tras borrar el espacio, y pasa después. La verificación final de la ronda 7 se corrió **después** de retirar las compuertas PHP y dejó en `verificacion.txt` los cinco comandos que define el plan (`npm run check`, `npm test`, la suite E2E completa y los dos escáneres), cada uno con su código de salida real.

## Criterios de aceptación globales

- Sin `localStorage`/`sessionStorage` nuevos: `tests/no-plaintext-health.test.ts` sigue en verde.
- El borrador conservado solo existe cifrado en el almacén de la bóveda; se comprobó que el texto en
  claro no aparece en `secureStoreDump`.
- Sin dependencias nuevas (`package.json` y `package-lock.json` sin cambios).
- Sin desborde horizontal a 320 px (comprobado en la suite de accesibilidad y en B12).

## Fuera de alcance, respetado

No se tocaron `.github/`, `backend-kit/`, `vendor/`, `src/services/vault/**`, ni la skill del
arquitecto. Sin push, PR, merge ni despliegue.
