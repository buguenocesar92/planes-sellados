# Plan: topes-carrera-tests (dos tests más compiten con el disparador de `topes_sector`)

## Diagnóstico
- Es la misma carrera que rompió el CI de #175 (`sesionRevocadaAdmin.test.js:69`; arreglada allí en `71dff783`).
  El disparador `grillaPorFeria` (`app/functions/src/grilla/mantenerGrilla.js:40-46`, registrado en `src/index.js`)
  agrega `topes_sector` en segundo plano a toda feria que no lo tenga al día (`topesAlDia`, `mantenerGrilla.js:21`).
  El valor es `topesSector(sectores)` (`app/functions/compartido/grillaPuestos.js:77`).
- `app/functions/tests/integracion/adminGuardarSectores.test.js:77-82` («admin con gestion_puestos es rechazado…»)
  compara la feria completa antes y después del rechazo. La feria `FERIA` (`:9-17`) se siembra sin `topes_sector`, y si
  el disparador escribe entre las dos lecturas, `toEqual(antes)` falla aunque la callable no haya escrito nada.
- `app/functions/tests/integracion/plantillas.test.js:63` exige que la feria creada desde la plantilla no tenga claves
  fuera de `CLAVES_FERIA` (`:9`). La feria nueva no trae `topes_sector`, el disparador se lo agrega en segundo plano,
  y si alcanza a escribirlo antes de la lectura de la `:62`, el test falla.

## Patrones de diseño (Refactoring Guru)
¿La solución amerita un patrón de diseño? **No**, porque son dos ajustes de siembra y aserción en tests.
Patrón: ninguno (https://refactoring.guru/design-patterns)
Regla de conveniencia: «un arreglo de aislamiento en dos tests no justifica una abstracción nueva».

## Tarea 1: sembrar el mapa al día y aceptar solo el mapa correcto
Archivos (los únicos a tocar):
- `app/functions/tests/integracion/adminGuardarSectores.test.js`: importar
  `import { topesSector } from "../../compartido/grillaPuestos.js";` y dar a `FERIA` el campo
  `topes_sector: topesSector(<los mismos sectores>)`, sembrado en el mismo documento. Así el disparador lo ve al día y
  no escribe nada, y el `toEqual(antes)` de la `:82` sigue comparando la feria completa, mapa incluido. Para no repetir
  el arreglo, sacar los sectores a una constante y usarla en `sectores` y en `topesSector(...)`. Las demás aserciones
  del archivo leen campos concretos y no cambian.
  Si algún test del archivo compara `FERIA` completa con lo leído después de un guardado exitoso, debe seguir pasando:
  revisarlo y, si se rompe, ajustar solo esa aserción para que espere el mapa recalculado, `topesSector(despues)`.
- `app/functions/tests/integracion/plantillas.test.js`: importar `topesSector` y, en la `:62-63`, separar el mapa:
  ```js
  const { topes_sector: mapa, ...resto } = nueva;
  expect(Object.keys(resto).filter((k) => !CLAVES_FERIA.includes(k))).toEqual([]);
  // El mapa lo agrega el disparador de la grilla en segundo plano; si ya llegó, tiene que ser la proyección de los sectores.
  if (mapa !== undefined) expect(mapa).toEqual(topesSector(nueva.sectores));
  ```
  y usar `nueva` igual que antes en las aserciones siguientes.
- No cambiar `src/`, ni otros tests, ni el resto de las aserciones.

Rojo: la carrera no es determinista; no se exige `--rojo`.

Verificación (cada una con `verificar.sh topes-carrera-tests 1 '<cmd>'`), bajo `flock /home/cesar/ai-worktrees/.emu.lock`.
El constructor ya corre dentro de `~/bin/carga-segura`, así que estos comandos no se vuelven a envolver:
```
env -C app npm run test:funciones
```
tres veces, todas con salida 0. Esta suite corre todos los archivos de integración.

Commit: `git commit --only -- app/functions/tests/integracion/adminGuardarSectores.test.js app/functions/tests/integracion/plantillas.test.js`
con el mensaje «test(grilla): la feria de sectores va con el mapa al día y la de plantillas acepta solo el mapa correcto; competían con el disparador».

## Verificación final
`verificar.sh topes-carrera-tests final` con:
- `flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance
- Código de producción (`src/`), reglas, otros tests, CI, push.

PLAN_LISTO
