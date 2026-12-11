# Reporte del constructor — sesion-callables

Rama `bugfix/claude-sesion-callables-20261127`. Tres tareas implementadas tal como las pide el plan, un commit local por tarea.

| Tarea | Commit | Rojo | Verde |
|---|---|---|---|
| 1 — helper `src/sesion.js` | `3a98e0f6` | `Cannot find module '../../src/sesion.js'` | 21 tests |
| 2 — venta, reportes, usuarios | `f5ca344c` | 9 de 16 con `expected null not to be null` | 16 de integración; 458 unitarios de funciones |
| 3 — resto de callables y guardia | `024b36df` | guardia: 9 fallos; integración: 11 fallos | guardia 28; 486 unitarios; 50 de integración |

Sin desviaciones del plan en el código de producción ni en los tests (copiados literalmente del plan).

## Verificación final

| Comando | Salida |
|---|---|
| `env -C app/functions npx vitest run tests/unit` | 0 (486 tests) |
| `env -C app npm run test:unit` | **1** (2 fallos, ajenos al cambio; ver A) |
| `copiarCompartido.mjs --verificar` | 0 («functions/compartido coincide con src/lib») |
| `env -C app npm run build` | 0 |
| `npm run test:funciones` (1.ª corrida) | **1** (2 fallos intermitentes; ver B) |
| `npm run test:funciones` (2.ª corrida, mismo árbol) | 0 (274 de integración, 486 unitarios) |
| `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO) |
| `universal-pattern-detector --with-semgrep .` | 0 (solo BAJO heredados) |
| `git status --short` | vacío |

## A. `app` test:unit queda en rojo por un test con fecha vencida (ajeno a esta rama)

`app/tests/unit/gestionFormulariosFaltantes.test.jsx` (2 tests) falla también aislado. Sus líneas 29 y 46 fijan
`cierraEn: "2026-11-27T13:00:00-03:00"` sin reloj simulado: desde hoy a las 16:00 UTC la «ventana completa» ya cerró y el
panel no llama a «Abrir». Esta rama no toca `app/src` ni `app/tests` (`git diff 83a742a5 --stat -- app/src app/tests` sale
vacío), así que falla igual en `develop`. No lo corregí: está fuera de los archivos del plan. Necesita un carril propio
(fecha relativa o reloj simulado) y va a romper la suite de cualquier rama desde hoy.

## B. El test de aceptación de la Tarea 3 es intermitente con el emulador de funciones

En la primera corrida de `test:funciones` fallaron dos casos de `sesionRevocadaAdmin.test.js`
(`adminGuardarEquivalencias` y `adminPreverificarBloqueo`, «rechaza el token anterior… y no escribe nada») en la línea 69,
`expect(await instantanea()).toBe(antes)`. El rechazo por sesión sí ocurrió (las tres aserciones anteriores pasaron). La
única diferencia entre las dos instantáneas es `topes_sector` en `ferias/{FERIA}`: lo escribe el disparador
`grillaPorFeria` (`index.js:168`, `grilla/mantenerGrilla.js:35`) después de `sembrarBase()`, y a veces cae entre la
instantánea de antes y la de después. Con `--only auth,firestore` (el comando de la Tarea 3) el disparador no corre y el
test es estable; con `test:funciones` (que levanta funciones) depende del momento. La segunda corrida salió verde sin
cambiar nada.

No toqué el test porque es el literal del plan. Arreglo sugerido para el arquitecto: que `instantanea()` excluya
`topes_sector` de la feria, o que el caso espere a que el disparador termine antes de tomar la instantánea de «antes».
Mientras tanto la suite completa de funciones puede salir roja al azar en CI.

## Notas de entorno

- No hay `libfaketime` en este host: las corridas con emulador usaron el reloj real (≈18:00 UTC, fuera de la ventana
  02:00–04:01 UTC, así que no se omitió ningún test de venta).
- Las verificaciones se registraron con `verificar.sh` (código de salida real) en `verificacion.txt`. El bloque rojo de la
  primera corrida de `test:funciones` sigue ahí, seguido del bloque verde del mismo comando.
