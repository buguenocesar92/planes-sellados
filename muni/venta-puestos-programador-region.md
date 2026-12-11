# venta-puestos — programador-region (el recálculo programado corre en una región con Cloud Scheduler)

Rama `bugfix/claude-programador-region-20261111` · worktree `~/Dev/muni/.worktrees/vp-programador-region-20261111` ·
base `40ce533` · plan `.superpowers/minimax/programador-region/plan.md` (sellado).

**Revisión del arquitecto: APROBADO** (Codex, ronda 1, salida 0). Sin push ni merge: el plan los deja
fuera de alcance (los hace el arquitecto).

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | `resumenProgramado` en `southamerica-east1`, con su constante propia y su comentario | `b750297` |

## El diagnóstico

El despliegue a producción del 2026-11-11 falló con
`Failed to upsert schedule function resumenProgramado in region southamerica-west1`: la API de Scheduler
responde `Location 'southamerica-west1' is not a valid location`, porque Cloud Scheduler no existe en
Santiago. La red de seguridad de 10 minutos nunca corrió. Los `onDocumentWritten` sí quedaron funcionando
en `southamerica-west1`.

## La decisión

- **Región propia para la programada.** `REGION_PROGRAMADOR = "southamerica-east1"` (São Paulo, la región
  más cercana con Scheduler), en `app/functions/src/index.js` junto a donde entra `REGION`. El resto de las
  funciones sigue en `REGION`.
- **Sin patrón de diseño.** El plan lo dice y no se introduce ninguno: es mover una región.
- **Horario y zona intactos.** `"every 10 minutes"` y `"America/Santiago"`. El cuerpo de la función tampoco
  cambió: Firestore se lee igual desde otra región.
- **El test separa las dos regiones.** El bucle `it.each(DISPARADORES_FIRESTORE)` sigue comprobando que los
  cuatro disparadores de Firestore están en `southamerica-west1`; la programada tiene su propio test de
  región, y el de horario y zona se quedó sin la aserción de región.

## Verificación

| Comando | Resultado |
| --- | --- |
| `cd app && npm --prefix functions run test:unit` (rojo, antes del código) | 1 test falla: la región es `southamerica-west1` |
| `cd app && npm --prefix functions run test:unit` | 23 archivos, 326 tests en verde |
| lint | No hay script `lint` en `app/package.json` ni en `app/functions/package.json`: nada que correr |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 82 BAJO (línea base heredada) |
| `git diff --check origin/main...HEAD` | Limpio |

No se corrieron emuladores de Firebase: en el host corre el CI del repo con el mismo proyecto de emulador y
chocan. La suite de integración la corre el CI.
