# Plan: sesion-revocada-carrera (test de integración con carrera contra el disparador de topes_sector)

## Diagnóstico
- El CI de #175 (run 46093799720, job 140825603626) falla en `app/functions/tests/integracion/sesionRevocadaAdmin.test.js:69`
  en 3 casos (adminGuardarEquivalencias, adminGuardarSectores, adminRecalcularGrillaSectores). En local falló una vez
  `bitacoraExportar` del mismo test y pasó al repetir.
- Causa: `instantanea()` (`sesionRevocadaAdmin.test.js:54-57`) serializa el documento completo `ferias/${FERIA}`.
  `sembrarBase()` (`tests/integracion/entorno.js:65`) escribe la feria y el disparador `crearGrillaPorFeria`
  (`app/functions/src/grilla/mantenerGrilla.js`, registrado en `app/functions/src/index.js`) añade `topes_sector`
  de forma asíncrona en el emulador de functions. Si el disparador escribe entre `antes` y la segunda instantánea,
  la comparación falla aunque la callable rechazada no haya escrito nada. El campo Received trae
  `"topes_sector":{...}` y el Expected no: es exactamente esa carrera.
- `topes_sector` lo escribe solo el disparador, nunca las callables bajo prueba; excluirlo de la instantánea no
  debilita lo que el test prueba (que la callable con sesión revocada no escribe). Mismo patrón que
  `feriaSinMapa` en `tests/integracion/grillaSectores.test.js:211`.

## Patrones de diseño (Refactoring Guru)
¿La solución amerita un patrón de diseño? **No**, porque es un arreglo de causa en un helper de test.
Razón: es un arreglo de causa en un helper de test (excluir un campo que escribe otro proceso); un patrón no aporta.
Patrón: ninguno (https://refactoring.guru/design-patterns)
Regla de conveniencia: «un cambio de una línea en un helper de test no justifica una abstracción nueva».

## Tarea 1: la instantánea ignora `topes_sector`
Archivo: `app/functions/tests/integracion/sesionRevocadaAdmin.test.js` (único archivo a tocar).
- En `instantanea`, reemplazar `await leer(\`ferias/${FERIA}\`)` por la feria sin `topes_sector`, por ejemplo:
  ```js
  /** La feria sin `topes_sector`: lo escribe el disparador de la grilla en segundo plano, no la callable. */
  const feriaSinMapa = async () => { const { topes_sector: _t, ...resto } = (await leer(`ferias/${FERIA}`)) ?? {}; return resto; };
  ```
  y usar `await feriaSinMapa()` como primer elemento del arreglo.
- No cambiar ningún otro test ni código de `src/`.
- Rojo: la carrera no es determinista; no se exige `--rojo`. La prueba es que el archivo pase 3 veces seguidas.

Verificación (cada una con `verificar.sh sesion-revocada-carrera 1 '<cmd>'`), bajo
`flock /home/cesar/ai-worktrees/.emu.lock`:
```
env -C app npm run test:funciones -- tests/integracion/sesionRevocadaAdmin.test.js
```
tres veces, todas con salida 0. Commit: `git commit --only -- app/functions/tests/integracion/sesionRevocadaAdmin.test.js`
con mensaje en español: «test(sesion): la instantánea ignora topes_sector, que escribe el disparador en segundo plano».

## Verificación final
`verificar.sh sesion-revocada-carrera final` con:
- `env -C app npm run test:funciones -- tests/integracion/sesionRevocadaAdmin.test.js tests/integracion/sesionRevocada.test.js`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance
- Código de producción (`src/`), otros tests, reglas, CI, push.

PLAN_LISTO
