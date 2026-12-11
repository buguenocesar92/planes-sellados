# Plan: resumen-costo-sin-disparadores (los tests de costo del resumen corren sin los disparadores vivos del emulador)

## Diagnóstico
- El CI de #169 (run 46092960046, job 140873849213) falla en
  `app/functions/tests/integracion/resumenCostoProgramado.test.js:72`, caso «4. un cambio en el espejo»:
  esperado `motivo: "fuente_cambiada"`, recibido `motivo: "reclamo_pendiente"`.
- Causa: estos tests llaman a mano a `revisarResumen` y `atenderCambio` (`src/publico/resumen.js:300` y `:373`)
  y fabrican los eventos con `venderLote` (`tests/integracion/lecturasContadas.js:70-85`). Pero el emulador de functions
  tiene cargados los disparadores reales `resumenPorPuesto`, `resumenPorExtra`, `resumenPorFeria`, `resumenPorEspejo` y
  `resumenPorContador` (`src/index.js:237-258`). Cada escritura del test (la siembra de `sembrarFeria` con 300 puestos,
  o el `update` del espejo del caso 4) dispara también al disparador vivo. Este toma el reclamo
  (`reclamarRecalculo`, `resumen.js:277`) en segundo plano, y si lo hace antes de que el test lea el control,
  `resumenAlDia` (`resumen.js:344-346`) responde `reclamo_pendiente`. Es una carrera del test con el emulador,
  no un defecto del código.
- `resumenCostoDisparadores.test.js` tiene la misma exposición: cuenta lecturas y acciones de `atenderCambio`
  mientras el disparador vivo puede reclamar la misma venta.
- El emulador expone en el hub `PUT /functions/disableBackgroundTriggers` y `PUT /functions/enableBackgroundTriggers`
  (firebase-tools 15.34.0, `lib/emulator/hub.js:188-189`; la versión fijada está en `app/package.json:14`).
  `emulators:exec` exporta la dirección del hub en `FIREBASE_EMULATOR_HUB` (`lib/emulator/env.js:29`).
  Las callables y los tests que no dependen de disparadores no se ven afectados; el resto de los archivos los
  necesita encendidos, por eso hay que volver a encenderlos al terminar.

## Patrones de diseño (Refactoring Guru)
¿La solución amerita un patrón de diseño? **No**, porque es un helper de aislamiento de tests de dos líneas.
Patrón: ninguno (https://refactoring.guru/design-patterns)
Regla de conveniencia: «un arreglo de aislamiento en los tests no justifica una abstracción nueva».

## Tarea 1: helper `sinDisparadoresVivos()` y su uso en los dos archivos de costo
Archivos (los únicos a tocar):
- `app/functions/tests/integracion/lecturasContadas.js`: exportar
  ```js
  import { beforeAll, afterAll } from "vitest";
  /** Apaga los disparadores del emulador durante el archivo: estos tests los invocan a mano y cuentan sus lecturas. */
  export function sinDisparadoresVivos() {
    const hub = process.env.FIREBASE_EMULATOR_HUB;
    const pedir = async (ruta) => {
      if (!hub) throw new Error("FIREBASE_EMULATOR_HUB no está definido: corre los tests con emulators:exec");
      const r = await fetch(`http://${hub}/functions/${ruta}`, { method: "PUT" });
      if (!r.ok) throw new Error(`hub ${ruta}: HTTP ${r.status}`);
    };
    beforeAll(() => pedir("disableBackgroundTriggers"));
    afterAll(() => pedir("enableBackgroundTriggers"));
  }
  ```
  (si `lecturasContadas.js` ya importa de vitest, unificar el import).
- `app/functions/tests/integracion/resumenCostoProgramado.test.js` y
  `app/functions/tests/integracion/resumenCostoDisparadores.test.js`: importar `sinDisparadoresVivos` y llamarlo
  una vez a nivel de módulo, antes del `beforeEach` existente.
- No cambiar ninguna aserción, ningún caso ni código de `src/`.

Rojo: la carrera no es determinista; no se exige `--rojo`.

Verificación (con `verificar.sh resumen-costo-sin-disparadores 1 '<cmd>'`), bajo `flock /home/cesar/ai-worktrees/.emu.lock`.
El constructor ya corre dentro de `~/bin/carga-segura`: NO envolver estos comandos otra vez en carga-segura (se bloquearía esperando su propio cupo):
```
env -C app npm run test:funciones -- tests/integracion/resumenCostoProgramado.test.js
```
tres veces, todas con salida 0. Esta suite corre todos los archivos de integración en orden, así que también prueba
que los archivos que vienen después siguen pasando con los disparadores encendidos de nuevo, entre ellos
`resumenPublico.test.js`, que sí los necesita.

Commit: `git commit --only -- app/functions/tests/integracion/lecturasContadas.js app/functions/tests/integracion/resumenCostoProgramado.test.js app/functions/tests/integracion/resumenCostoDisparadores.test.js`
con el mensaje «test(resumen): los tests de costo corren con los disparadores del emulador apagados; competían por el reclamo».

## Verificación final
`verificar.sh resumen-costo-sin-disparadores final` con:
- `flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance
- Código de producción (`src/`), reglas, otros tests, CI, push.

PLAN_LISTO
