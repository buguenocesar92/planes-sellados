# venta-puestos — fn-plantilla-equivalencias (8-nov-2026)

Rama `feature/claude-plantilla-equivalencias-20261108` (worktree `/home/cesar/Dev/muni/.worktrees/fn-plantilla-equivalencias-20261108`,
base `91cef5b`). **Aprobado** por Codex (`revision-2.md`, exit 0, fuera de zona sensible → aprobación final;
confirmado en `revision-4.md`, exit 0, tras la corrección de `revision-3.md`).
Rama local: el plan no pide push, merge ni despliegue.

## Qué hace

Al crear una feria desde otra feria o desde una plantilla guardada, ahora se copian también las
**equivalencias de procedencia**, pero solo las que siguen siendo válidas contra la matriz de precios que
se lleva la copia:

- `plantillaDesdeFeria` (núcleo puro) valida la tabla de la feria de origen contra la matriz que arma la
  plantilla; `construirFeriaDesdePlantilla` la vuelve a validar contra la matriz ya copiada. Una
  equivalencia que apunte a una categoría que la matriz ya no tiene se pierde en la copia.
- Si no queda ninguna equivalencia válida, la clave `equivalenciasProcedencia` **no aparece**: el formato
  anterior de las plantillas y de las ferias queda intacto.
- La tabla se acepta solo si es un objeto plano (`Object.prototype` o prototipo nulo) y nunca lanza: una
  clase, un prototipo ajeno o un proxy con trampa no son una tabla y no se copian.

El núcleo puro vive en `app/src/lib/plantillaFeria.js` y se copia byte a byte a `app/functions/compartido/`
(`npm run copiar-compartido`). Los handlers `adminGuardarPlantilla` y `adminCrearFeriaDesdePlantilla` no se
tocaron: escriben lo que arma el núcleo.

## Verificación

- `app/functions` unit: 18 archivos, 265 tests, verde. `app` unit: 303 archivos, 3547 tests (1 omitido),
  verde. `app/tests/unit/plantillaFeria.test.js` pasa sin tocarlo.
- Integración contra emulador: 9 archivos, 107 tests, verde. Los 4 casos nuevos comprueban el handler real:
  duplicar una feria, guardar plantilla y heredar, descartar la equivalencia cuya categoría ya no está, y
  no crear la clave cuando el origen no trae tabla.
- `npm run verificar-compartido`: `functions/compartido` coincide con `src/lib` (sha256).
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO; 2 BAJO de
  «método extenso» en `construirFeriaDesdePlantilla`, **preexistentes** (ya era de 60 líneas sobre un umbral
  de 50 antes de este cambio; quedó en 65).
- TDD con rojo primero en las dos tareas. La Tarea 2 además se comprobó por mutación: revirtiendo la copia
  compartida al estado previo, 3 de los 4 casos de integración detectan la ausencia del arreglo.
- `git status --porcelain` al terminar: **salida vacía** (árbol limpio, `app/firebase.test.json` restaurado;
  los puertos del emulador estaban libres y no hubo que reescribir la configuración).

## Fuera de alcance (respetado)

No se tocó la vista previa de «Duplicar feria» (`resumenCopia`), ni la bitácora, ni `citasPago`, ni las reglas
de Firestore, ni se rellenaron las ferias ya creadas sin equivalencias.

Detalle completo en `.superpowers/minimax/fn-plantilla-equivalencias/reporte.md` del worktree.
