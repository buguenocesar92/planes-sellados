# Reporte `cuenta-derechos` — derechos de cuenta live (exportar y suprimir)

Rama `feature/minimax-cuenta-derechos`, base `origin/main` (b9e6289). Implementado tarea por tarea
según el plan, en rojo → mínimo → verde, con un commit local por tarea.

## Qué quedó hecho

| Tarea | Estado | Commit |
|---|---|---|
| 1 | Fachada de cuenta y transporte firmado (exportar + suprimir) | `b646174`, `211fc7b` |
| 2 | Integración UI y diálogo accesible | `09a9e14`, `8efc792` |
| 3 | Sincronización suspendible | `dd8d99b` |
| 4 | Verificación registrada (`./verificar.sh`) | `006aa91` |
| 5 | No reanudar tras limpieza local posterior al DELETE | `5e6dc13` |
| 6 | Barrera E2E determinista por petición (sin `holdWrites`) | `03cfcfe` |
| — | Enmienda 2: contraseña de la cuenta al eliminar | `eb638b6` |
| 7 | Cierre de la matriz de errores de supresión (esta corrida) | `b361d57`, `a4b715f`, `0bcf445` |

## Qué añadió esta corrida

El plan y sus dos enmiendas ya estaban implementados y en verde; esta corrida cerró los dos huecos
que quedaban frente a la Enmienda 2 («Errores del API mostrados en texto, sin borrar nada local» y
«Tests Vitest y e2e: sin contraseña → error y nada borrado; incorrecta → error y nada borrado»):

1. **Matriz de errores en Vitest** (`tests/account.test.ts`): contraseña ausente, contraseña
   incorrecta, límite de intentos (429 con `Retry-After`), 403 y caída de red — todos dejan el
   dispositivo intacto (`eraseLocal` y `forgetSession` sin llamarse) y la cuenta viva en el servidor.
2. **El 429 dice cuándo reintentar** (`src/services/account.ts`): la fachada ya conservaba el
   `Retry-After` en el error, pero el mensaje que ve la persona no lo decía. Ahora el mensaje del
   servidor viaja con el aviso («Reintenta en 30 s.»), en la supresión y en la exportación.
3. **E2E**: tras una contraseña incorrecta se comprueba que la bóveda cifrada del dispositivo sigue
   ahí, no solo que la cuenta sigue viva en el servidor.

El único cambio de código de producción fue el texto del aviso del 429. Todo lo demás ya estaba.

## Patrón

Fachada (`Facade`) en `src/services/account.ts`: una sola puerta para el transporte firmado, la
exportación local, la bóveda, las fotos, la sesión, los datos legacy y las cachés. Cumple la regla de
conveniencia (6 o más dependencias distintas). Enlace: https://refactoring.guru/es/design-patterns/facade

## Verificación (en `verificacion.txt`, con el código de salida real)

| Tarea | Comando | Exit |
|---|---|---|
| 1 | `npm test -- --run tests/account.test.ts` | 0 |
| 2 | `npm test -- --run tests/account-ui-cableado.test.ts` | 0 |
| 3 | `npm test -- --run tests/sync-suspension.test.ts` | 0 |
| 5 | `npm test -- --run tests/account.test.ts tests/account-ui-cableado.test.ts tests/sync-suspension.test.ts` | 0 |
| 6 | `npm run test:e2e -- e2e/cuenta-derechos.e2e.ts` | 0 |
| 4 | `./verificar.sh` | 0 |
| 8 (rojo) | `npm test -- --run tests/account-ui-cableado.test.ts` (hallazgos de revisión 2) | 1 |
| 8 | `npm test -- --run tests/account-ui-cableado.test.ts` | 0 |
| 8 | `npm run test:e2e -- e2e/cuenta-derechos.e2e.ts` | 0 |
| final | `red-team-fuzzer .` | 0 |
| final | `universal-pattern-detector --with-semgrep .` | 0 |

`./verificar.sh` completo: `npm run check` 0 errores · Vitest 55 archivos y 434 pruebas en verde ·
Playwright 6 pruebas en verde · Prettier sin diferencias · `npm run build` sin errores.

## Notas

- Las pruebas focalizadas de las tareas 1, 2, 3 y 5 suman 14, 3, 2 y 19 casos respectivamente;
  las pruebas adicionales de la revisión 2 quedan cubiertas en la tarea 8.
- Los dos escáneres estáticos no marcaron hallazgos altos ni medios. `universal-pattern-detector`
  marca seis olores BAJOS preexistentes (`api.ts`, `AppContext.tsx` y el tamaño del propio spec E2E);
  dividirlos está fuera del alcance del plan.
- Node.js del entorno: `v22.23.4`, cumple el `>=22.23.4` que exige Astro (el plan anticipaba 22.23.2).

## Cierre de la revisión 2

El commit `6fa8b6f` resuelve ambos hallazgos: el diálogo relaciona explícitamente su descripción y
alerta mediante `aria-describedby`, y los campos de contraseña y confirmación tienen `width:100%` y
`min-height:44px`, con cobertura Vitest y E2E en claro y oscuro.

## Corrección de la revisión 1

El commit `1508c4d` resuelve los tres hallazgos de aislamiento y limpieza pendiente:

- un conflicto de vínculo entre cuentas ya no se oculta y `syncOnce` sólo se prepara cuando el id de la bóveda coincide con el de la sesión;
- el arranque espera la limpieza pendiente antes de marcar `ready`, y el inicio de sesión/registro queda bloqueado mientras la marca exista;
- `resumePendingDeletion` y `deleteAccount` sólo olvidan la sesión después de una limpieza completa, y los borrados de `localStorage` propagan/verifican fallos para conservar el reintento.

La prueba TDD adicional está en `tests/account.test.ts` y el cableado en `tests/account-cableado.test.ts` y `tests/sync-cableado.test.ts`. El commit `d07c2b8` actualiza la aserción existente para el nuevo guard de cuenta.

La verificación registrada final (`verificacion.txt`) muestra: 55 archivos Vitest / 434 pruebas, 6 E2E, lint y build en verde; `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sin hallazgos altos ni medios. Se conserva el hint preexistente de `tests/secure-store.test.ts` y los avisos bajos del detector.
