# venta-puestos — los tests de reglas y de funciones ya no dependen de la hora ni del día

Rama `bugfix/claude-ventana-medianoche-20261111` · worktree
`/home/cesar/Dev/muni/.worktrees/vp-ventana-medianoche-20261111` · base `9963ebf` · plan
`.superpowers/minimax/ventana-medianoche/plan.md` (3 tareas; la 3 se agregó al plan después de sellarlo,
por el fallo del día que encontré en el CI del 11-nov).

**Revisión del arquitecto: APROBADO-PROVISIONAL (Codex, ronda 2).** Es provisional porque el diff toca
CI, que es zona sensible: la segunda opinión la firma otro arquitecto y quedó pendiente por cuota del
proveedor. `confirmar` se intentó dos veces (la segunda, con el enfriamiento ya vencido): en las dos
Copilot respondió «SIN CUOTA/DISPONIBILIDAD» (su ventana de 30 min se reinicia en cada intento) y Gemini
está vetado en repos municipales por entidad. Es un bloqueo técnico de la casa de copia, no un defecto de
la entrega.
**Sin push**: el plan lo excluye y una aprobación provisional no habilita publicar.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | `scripts/ci/relojDeMediodia.mjs`: el reloj del emulador y de vitest al mediodía del día de Chile (15:00 UTC) con `libfaketime`, sin root. `test:reglas` y `test:funciones` pasan por el envoltorio; en CI sin la librería NO se corre la suite (fail closed) | `00b68f3` |
| 1 | Los filtros de vitest viajan por `FILTROS` y se validan (sólo rutas simples) para que `npm run test:reglas -- <archivos>` siga funcionando | `09ca98c` |
| 2 | Suite completa con el reloj: reglas **1030/1030** y funciones **136/136** (+ 284 unitarios de functions) | — |
| 3 | `cuposCodigos.rules.test.js`: la fecha que debe ser DISTINTA sale de la jornada del test (FECHA + 2 días) y no de un literal | `83ee59a` |
| 1 (revisión) | `FILTROS` heredado del entorno ya no se propaga; `FAKETIME_DONT_FAKE_MONOTONIC` pasa a `"1"` como pide el plan | `5b08131` |

## Los dos fallos que arregla

1. **La hora.** Las reglas de venta sólo aceptan una venta si `request.time` cae en la jornada abierta
   (`config/dia`) y, por diseño (H2/Y5: de 00:00 a 01:00 de Chile no se vende), entre las 03:00 y las
   04:00 UTC **no existe ninguna jornada válida** para el día de Chile. Los tests siembran la jornada con
   el reloj REAL (`app/tests/helpers/cierre.js` y `app/functions/tests/integracion/entorno.js`), así que
   una suite que corría (o cruzaba) esa hora veía denegar ventas que deberían pasar: en el run
   42948957821 del CI fallaron decenas de tests de venta con `PERMISSION_DENIED`.
   El arreglo es correr las suites con el reloj fijo en el mediodía del día de Chile (15:00 UTC = 12:00
   en UTC-3 y 11:00 en UTC-4, dentro de toda jornada válida), con `libfaketime` y sin root.

2. **El día.** `cuposCodigos.rules.test.js` sembraba una venta con `cupoFecha: "2026-11-11"` para
   comprobar que se rechaza. La regla exige que `cupoFecha` sea el día del SERVIDOR (`esDiaDelServidor`),
   así que ese día la venta **pasaba** y el test se ponía rojo («Expected request to fail, but it
   succeeded»): 1 fallo de 1030 en el CI del 11-nov. El reloj de mediodía no lo arregla (fija la hora, no
   el día). Ahora la fecha sale de la jornada del test + 2 días, con `Date.UTC` para que no dependa de la
   zona del runner.

## La evidencia

Todo en `.superpowers/minimax/ventana-medianoche/verificacion.txt`, con el código de salida real de cada
comando:

- Tarea 1: el rojo con el reloj externo en 03:30Z (exit 1) y los verdes 1b (reloj externo, 69 tests),
  1c (hora real, 69 tests) y el unitario del envoltorio (20 tests).
- Tarea 2: `test:reglas` 1030/1030 y `test:funciones` 136/136, ambos exit 0.
- Tarea 3: el rojo del archivo solo (exit 1, con el mensaje literal) y el verde después del arreglo.
- Final: `npm run test:unit` (374 archivos, 4121 tests), `npm run build`, `red-team-fuzzer .` (0 ALTO,
  0 MEDIO), `universal-pattern-detector --with-semgrep .` (0 ALTO, 0 MEDIO, 77 BAJO heredados, ninguno
  en los archivos tocados) y el árbol limpio.

## Lo que decide el arquitecto

La ronda 1 pidió dos cambios, los dos aplicados:

1. `FILTROS` heredado del entorno ya no se propaga al comando (el texto del comando lleva
   `${FILTROS:-tests/reglas}` y se evalúa con `sh -c`): su valor sale siempre de los filtros de la línea
   de comandos, que ya se validan.
2. `FAKETIME_DONT_FAKE_MONOTONIC` pasa a `"1"`, como fija el plan. Lo que las reglas ven (`request.time`)
   es el reloj de pared en los dos casos, así que el resultado de la suite no cambia; lo que cambia es el
   apagado del emulador de Firestore: con el reloj monotónico real, su watchdog ve un tiempo transcurrido
   enorme y `emulators:exec` avisa «Error stopping Firestore Emulator». **Medido**: la suite completa pasa
   igual (1030/1030 y 136/136), el puerto queda libre antes de que el comando devuelva y la JVM no queda
   viva; lo que cuesta es la espera del apagado (~4 s por corrida: 18 s con `"1"` contra 14 s con `"0"`,
   que apagaba limpio y sin aviso).

## Estado de la sesión

Esta sesión es el constructor que lanzó el bucle `minimax-construye.sh` + `claude-arquitecto.sh revisar`
(cadena copilot → codex → claude → claude-api → minimax). El bucle sale cuando la revisión NO pide
cambios: como aquí salió 4 (APROBADO-PROVISIONAL), no habrá un segundo constructor sobre este worktree.
Al terminar esta sesión el bucle hace **una** revisión más (la tercera, con Claude en la cadena); si esa
pidiera cambios, entraría otra vuelta de constructor en este mismo worktree.

## Notas de entorno

- El emulador del puerto 8385 (fijo en `app/firebase.test.json`) lo tenía otra sesión con **otro**
  worktree y **otras** reglas. No se tocó: las corridas locales usaron `scripts/ci/puertosLibres.mjs`
  (el mismo mecanismo que el job de CI, que reescribe `app/firebase.test.json` con puertos libres) y el
  archivo quedó restaurado al final: el árbol está limpio y `app/firebase.test.json` sigue con el 8385.
- El SHA-256 fijado en el workflow (`25fc8987…b11e9`) se comprobó contra el `.deb` descargado, y
  `dpkg -x` produce exactamente la ruta que el job exporta como `FAKETIME_LIB`.
- `app/functions/compartido/` está al día con `app/src/lib` (`copiarCompartido.mjs --verificar` ✓).

## Fuera de alcance (según el plan)

Push, PR, merge, despliegue, Telegram y `.env`. La rama queda local y lista para que la revise la sesión
de Claude.
