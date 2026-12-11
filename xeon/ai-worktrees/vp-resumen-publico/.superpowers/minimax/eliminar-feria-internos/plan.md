# Plan: eliminar-feria-internos (el control privado del resumen no es historia de la feria)

## Diagnóstico
- CI del PR #169 (job 141286958654), `app/functions/tests/integracion/adminEliminarFeria.test.js`:
  - `:60` «una feria sin historia se borra…» falla con `feria_con_historia`, motivos `['internos']`.
  - `:84` «una feria con un puesto vendido NO se borra…» falla en `:88`: los motivos traen además `'internos'`.
- El carril resumen-publico agrega el control privado `ferias/{id}/internos/resumen`
  (`rutaControl`, `app/functions/src/publico/resumen.js:43`). Lo escriben `recalcularResumen` (`resumen.js:232`,
  `tx.set(refControl, { huella, calculadoDesde })`) y `reclamarRecalculo` (`resumen.js:287`, `reclamadoEn`).
  Los disparadores vivos (`resumenPorPuesto`, `resumenPorExtra`, `resumenPorFeria`, `resumenPorEspejo`,
  `resumenPorContador`, `app/functions/src/index.js:246-263`) corren en el emulador de la suite
  (`app/package.json:14`, `--only auth,firestore,functions`): toda feria sembrada con puestos recibe su control.
- eliminar-feria (ya en develop) trata como historia toda subcolección fuera de `SUBCOLECCIONES_SIN_HISTORIA`
  (`app/functions/src/ferias/nucleo.js:29-31`, que no trae `internos`): el recorrido de
  `app/functions/src/ferias/eliminarFeria.js:40-45` la anota en `previos` y `:61-62` rechaza. La limpieza de `:83`
  borra solo las de esa lista. Desplegados juntos, NINGUNA feria se podría borrar.
- `internos/resumen` es rastro técnico: `huella` (cinco conteos y booleanos), `calculadoDesde`, `reclamadoEn`.
  Sin personas, y se vuelve a calcular.
- Segunda dependencia encontrada (la cubre la Tarea 2): el control puede sobrevivir a su feria.
  `reclamarRecalculo` (`resumen.js:277-293`) escribe el control sin mirar si la feria existe, y `recalcularResumen`
  borra solo el resumen público cuando la feria ya no está (`resumen.js:176-186` y `:224-228`), nunca el control.
  Un disparador de una escritura anterior al borrado que llegue tarde (después de la limpieza de
  `eliminarFeria.js:83`) recrea `ferias/{id}/internos/resumen` y queda huérfano para siempre. En la suite eso
  rompería además `adminEliminarFeria.test.js:67` (`listCollections()` vacío) de forma intermitente.
  Los borrados de la limpieza no reclaman (`marcaDelCambio`, `resumen.js:262-267`, da null en un borrado), así que
  el único camino es el evento tardío.
- Quién más depende de la lista (revisado):
  - `app/functions/tests/unit/eliminarFeria.test.js:46` (las listas no se pisan): sigue valiendo.
  - `app/functions/tests/integracion/adminEliminarFeria.test.js:66` recorre la lista: cubrirá `internos` solo.
  - `docs/deploy-produccion.md:971-973` enumera las subcolecciones que se borran: hay que sumar `internos`.
  - Reglas: `internos` no tiene regla propia, lo cierra `match /{document=**}` (`app/firestore.rules:2182`) y ya lo
    prueba `app/tests/reglas/resumenControl.rules.test.js`. Sin cambios.
  - Panel (`app/src/components/GestionFerias.jsx:1182-1193`): solo muestra el mensaje del servidor. Sin cambios.
  - La exhaustividad con `listCollections` se conserva: una subcolección desconocida sigue impidiendo el borrado
    (caso `coleccion_nueva`, `adminEliminarFeria.test.js:117`).

## Patrones de diseño (Refactoring Guru)
¿La solución amerita un patrón de diseño? **No**, porque es sumar un nombre a una lista congelada y dos borrados en transacciones que ya existen.
Patrón: ninguno (https://refactoring.guru/design-patterns)
Regla de conveniencia: «un dato nuevo en una lista de configuración y un borrado más en una transacción existente no justifican una abstracción».

## Tarea 1: `internos` entra en `SUBCOLECCIONES_SIN_HISTORIA`

Archivos (los únicos a tocar):
- `app/functions/tests/integracion/adminEliminarFeria.test.js`
- `app/functions/tests/unit/eliminarFeria.test.js`
- `app/functions/src/ferias/nucleo.js`
- `docs/deploy-produccion.md`

### Test de aceptación (primero, tiene que quedar rojo)

En `app/functions/tests/integracion/adminEliminarFeria.test.js`. Los disparadores del emulador quedan ENCENDIDOS en
este archivo (no usar `sinDisparadoresVivos`): fueron ellos los que destaparon el defecto. Por eso el control se
siembra a mano (rojo determinista) y la comprobación final de «no queda nada» espera con `vi.waitFor`.

1. Imports (reemplazan las líneas 2, 3 y 7; se agrega la de `resumen.js`):
```js
import { describe, it, expect, beforeEach, vi } from "vitest";
import { FieldValue, Timestamp } from "firebase-admin/firestore";
import { SUBCOLECCIONES_SIN_HISTORIA } from "../../src/ferias/nucleo.js";
import { rutaControl } from "../../src/publico/resumen.js";
```

2. Debajo de `const FERIA = …` (línea 19), el control tal como lo deja el resumen público:
```js
// El control privado del resumen público: huella del último cálculo y último reclamo. Sin personas.
const CONTROL_RESUMEN = () => ({
  huella: { puestosVendidos: 0, extras: 1, extrasVendidos: 0, espejo: true, contador: true },
  calculadoDesde: Timestamp.fromMillis(1),
  reclamadoEn: Timestamp.fromMillis(2),
});
/** Espera a que los disparadores del emulador terminen: al final no queda nada bajo la feria borrada. */
const sinRestos = (feriaId) => vi.waitFor(async () => {
  expect((await db.doc(`ferias/${feriaId}`).listCollections()).map((c) => c.id)).toEqual([]);
}, { timeout: 20000, interval: 100 });
```

3. En `RESTOS_SIN_HISTORIA`, una entrada más (después de `"contadores/inscripciones"`):
```js
  "internos/resumen": CONTROL_RESUMEN(),
```

4. En `sembrarTodo`, dentro de `docs`, la feria con historia también tiene su control:
```js
    "ferias/usada/internos/resumen": CONTROL_RESUMEN(),
```

5. En el primer caso («una feria sin historia se borra…»), la línea 67
   (`expect(await db.doc("ferias/vacia").listCollections()).toEqual([]);`) se reemplaza por:
```js
    expect(await leer(rutaControl("vacia"))).toBeNull();
    await sinRestos("vacia");
```

6. En el caso «una feria con un puesto vendido NO se borra…», los motivos esperados NO cambian
   (`["puestos", "compradores", "inscripciones"]`, línea 88: `internos` nunca es motivo). Se agrega, después de la
   línea 94:
```js
    expect(await leer(rutaControl("usada"))).not.toBeNull();
```

7. Caso nuevo, después de «el superadmin tampoco borra una feria con historia»:
```js
  it("el control privado del resumen (`internos`) no es historia: la feria se borra y el control también", async () => {
    expect(rutaControl("vacia")).toBe("ferias/vacia/internos/resumen");
    expect(await leer(rutaControl("vacia"))).not.toBeNull();

    const r = await eliminar("gestor");
    expect(r).toEqual({ ok: true, feriaId: "vacia", limpiezaCompleta: true });
    expect(await leer("ferias/vacia")).toBeNull();
    expect(await leer("inscripciones_publicas/vacia")).toBeNull();
    expect(await leer(rutaControl("vacia"))).toBeNull();
    expect(await tamano("ferias/vacia/internos")).toBe(0);
    await sinRestos("vacia");
    expect(await historial()).toHaveLength(1);

    // El control de la otra feria no se toca.
    expect(await leer(rutaControl("usada"))).not.toBeNull();
  });

  it("solo `internos` (sin nada más) tampoco impide el borrado", async () => {
    await limpiarFirestore();
    await sembrar({
      "usuarios/gestor": { uid: "gestor", ...USUARIOS.gestor },
      "ferias/sola": FERIA("Feria sola"),
      "ferias/sola/internos/resumen": CONTROL_RESUMEN(),
    });
    expect(await eliminar("gestor", "sola")).toEqual({ ok: true, feriaId: "sola", limpiezaCompleta: true });
    expect(await leer("ferias/sola")).toBeNull();
    expect(await leer(rutaControl("sola"))).toBeNull();
    await sinRestos("sola");
  });
```

8. En `app/functions/tests/unit/eliminarFeria.test.js`, dentro de `describe("historia de la feria")`, un caso más
   (y el import `import { rutaControl } from "../../src/publico/resumen.js";`):
```js
  it("el control privado del resumen público se borra con la feria: su subcolección está en la lista sin historia", () => {
    const subcoleccion = rutaControl("f1").split("/")[2];
    expect(subcoleccion).toBe("internos");
    expect(SUBCOLECCIONES_SIN_HISTORIA).toContain(subcoleccion);
    expect(SUBCOLECCIONES_CON_HISTORIA).not.toContain(subcoleccion);
  });
```

No cambiar ninguna otra aserción ni caso de estos archivos.

### Arreglo mínimo
- `app/functions/src/ferias/nucleo.js:29-31`: agregar `"internos"` al final de `SUBCOLECCIONES_SIN_HISTORIA` y
  dejar dicho en el comentario de la línea 28 que `internos` es el control del resumen público
  (`publico/resumen.js`, `rutaControl`). No tocar `eliminarFeria.js`: el recorrido (`:42`) y la limpieza (`:83`)
  ya leen la lista. No importar `resumen.js` desde `nucleo.js` (el núcleo es puro, sin Firebase).
- `docs/deploy-produccion.md:971-973`: sumar `internos` a la enumeración («…`publico`, `contadores` e `internos`
  (el control privado del resumen público)»).

### Verificación
Bajo `flock /home/cesar/ai-worktrees/.emu.lock`. El constructor ya corre dentro de `~/bin/carga-segura`: NO envolver
estos comandos otra vez en carga-segura (se bloquearía esperando su propio cupo). `test:funciones` ignora el filtro
de archivo: corre primero los unitarios de functions y después TODA la integración.

Rojo (con los tests escritos y `nucleo.js` sin tocar):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-internos 1 --rojo 'flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones'
```
Tiene que fallar por el caso unitario nuevo (`eliminarFeria.test.js`: la lista no contiene `internos`). Como los
unitarios cortan la cadena antes del emulador, confirmar también el rojo de integración a mano y anotar la salida:
`flock /home/cesar/ai-worktrees/.emu.lock env -C app npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "npm --prefix functions run test:integracion"`
(esperado: `adminEliminarFeria.test.js` rojo con `feria_con_historia` / motivos con `internos`).

Verde (con el arreglo):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-internos 1 'flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones'
```
Si el único rojo que queda es `sinRestos` (queda `internos` tras el borrado), es la carrera del reclamo tardío que
cierra la Tarea 2: NO relajar el test ni apagar los disparadores; hacer la Tarea 2 y volver a correr esta
verificación de la tarea 1 hasta dejarla registrada en verde.

### Commit
```
git commit --only -- app/functions/src/ferias/nucleo.js app/functions/tests/integracion/adminEliminarFeria.test.js app/functions/tests/unit/eliminarFeria.test.js docs/deploy-produccion.md
```
Mensaje: «fix(ferias): el control privado del resumen (internos) no cuenta como historia; con él ninguna feria se podía eliminar».
Sin `Co-Authored-By` ni ninguna atribución a IA.

## Tarea 2: el control privado no sobrevive a su feria

Archivos (los únicos a tocar):
- `app/functions/tests/unit/resumenRecalculo.test.js`
- `app/functions/src/publico/resumen.js`

### Test de aceptación (primero, tiene que quedar rojo)

En `app/functions/tests/unit/resumenRecalculo.test.js`:

1. El import de `resumen.js` (línea 12) pasa a:
```js
import { recalcularResumen, rutaControl } from "../../src/publico/resumen.js";
```
   y debajo de `const CONTADOR = …` (línea 18):
```js
const CONTROL = rutaControl(FERIA);
```

2. En `crearDbFalso`, junto a `escribir`, un método más del Firestore de mentira:
```js
    borrar: (ruta) => guardados.delete(ruta),
```

3. Al final del archivo, un `describe` nuevo:
```js
describe("el resumen público: el control privado de una feria borrada", () => {
  const resumenViejo = () => ({ puestos: { total: 5, vendidos: 1, libres: 4 }, calculadoDesde: Timestamp.fromMillis(1) });
  const controlViejo = () => ({
    huella: { puestosVendidos: 1, extras: 0, extrasVendidos: 0, espejo: false, contador: false },
    calculadoDesde: Timestamp.fromMillis(1),
    reclamadoEn: Timestamp.fromMillis(2),
  });

  it("1. la feria ya no existe: se borran el resumen y su control", async () => {
    const db = crearDbFalso({ documentos: { [RESUMEN]: resumenViejo(), [CONTROL]: controlViejo() } });
    expect(await recalcularResumen(db, FERIA)).toBeNull();
    expect(db.documento(RESUMEN)).toBeUndefined();
    expect(db.documento(CONTROL)).toBeUndefined();
  });

  it("2. queda solo el control (un reclamo que llegó después del borrado): también se borra", async () => {
    const db = crearDbFalso({ documentos: { [CONTROL]: { reclamadoEn: Timestamp.fromMillis(2) } } });
    expect(await recalcularResumen(db, FERIA)).toBeNull();
    expect(db.documento(CONTROL)).toBeUndefined();
  });

  it("3. la feria se borra entre la lectura y la transacción: no publica y borra el control", async () => {
    const db = crearDbFalso({ documentos: { ...documentosBase(), [CONTROL]: controlViejo() } });
    let abrir;
    db.espera = new Promise((resolver) => { abrir = resolver; });
    const pendiente = recalcularResumen(db, FERIA);
    await esperar(() => db.llego);

    db.borrar(RUTA);
    abrir();

    expect(await pendiente).toBeNull();
    expect(db.documento(RESUMEN)).toBeUndefined();
    expect(db.documento(CONTROL)).toBeUndefined();
  });

  it("4. una feria recreada entre la lectura ausente y la transacción conserva su control", async () => {
    const db = crearDbFalso({ documentos: { [CONTROL]: controlViejo() } });
    let abrir;
    db.espera = new Promise((resolver) => { abrir = resolver; });
    const pendiente = recalcularResumen(db, FERIA);
    await esperar(() => db.llego);

    db.escribir(RUTA, documentosBase()[RUTA]);
    abrir();

    expect(await pendiente).toBeNull();
    expect(db.documento(CONTROL)).toEqual(controlViejo());
  });

  it("5. con la feria viva, el control se escribe con su huella (nada cambia)", async () => {
    const db = crearDbFalso();
    db.lectura = () => Timestamp.fromMillis(100);
    expect(await recalcularResumen(db, FERIA)).not.toBeNull();
    expect(db.documento(CONTROL).huella).toEqual({ puestosVendidos: 1, extras: 0, extrasVendidos: 0, espejo: false, contador: false });
    expect(db.documento(CONTROL).calculadoDesde.toMillis()).toBe(100);
  });
});
```
Los casos 1, 2 y 3 tienen que quedar rojos antes del arreglo (el control sigue ahí); 4 y 5 son de no regresión y
pasan desde antes.

### Arreglo mínimo
En `recalcularResumen` (`app/functions/src/publico/resumen.js:156-236`):
- Subir `const refControl = db.doc(rutaControl(feriaId));` junto a `ref` y `refFeria` (`:169-170`) y quitar la
  declaración de `:215`.
- Rama «la feria ya no existe» (`:176-186`):
```js
      if (!feriaActual.exists) {
        if (resumenActual.exists) tx.delete(ref);
        // El control privado tampoco sobrevive a su feria: un reclamo tardío puede haberlo recreado.
        // Borrado sin lectura previa: no suma lecturas.
        tx.delete(refControl);
      }
```
- Rama «se borró entre la lectura y la escritura» (`:224-228`): después de `if (actual.exists) tx.delete(ref);`,
  `tx.delete(refControl);`.
- Actualizar el comentario de `rutaControl` (`:38-43`): el control se borra con la feria
  (`adminEliminarFeria` y `recalcularResumen`).
- NO agregar lecturas (ni a `reclamarRecalculo` ni a ninguna transacción): los tests de costo
  (`resumenCostoDisparadores.test.js`, `resumenCostoProgramado.test.js`) cuentan lecturas y no pueden cambiar.
- No tocar `reclamarRecalculo`, `atenderCambio`, `resumenAlDia`, `revisarResumen` ni `index.js`: cuando el reclamo
  devuelve `true`, `atenderCambio` (`:306-307`) siempre recalcula después, y ese recálculo ahora borra el control.

### Verificación
Mismas reglas que la Tarea 1 (flock, sin carga-segura, la suite corre todo).

Rojo (tests escritos, `resumen.js` sin tocar):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-internos 2 --rojo 'env -C app/functions npx vitest run tests/unit/resumenRecalculo.test.js'
```
Verde:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-internos 2 'flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones'
```

### Commit
```
git commit --only -- app/functions/src/publico/resumen.js app/functions/tests/unit/resumenRecalculo.test.js
```
Mensaje: «fix(resumen): el control privado se borra con el resumen cuando la feria ya no existe; un reclamo tardío lo dejaba huérfano».
Sin `Co-Authored-By` ni ninguna atribución a IA.

## Verificación final
Cada comando con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh eliminar-feria-internos final '<cmd>'`:
- `flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones` (dos veces seguidas, las dos con
  salida 0: la segunda descarta la carrera con los disparadores vivos).
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

Salida 1 de un escáner = hallazgo alto sobre el diff: se corrige. Tras construir, comprobar con
`git status --short` que no se tocó nada fuera de los seis archivos del plan.

## Fuera de alcance
- `eliminarFeria.js`, `reclamarRecalculo`, los disparadores de `index.js` y el programado.
- Reglas de Firestore y sus tests, el panel (`GestionFerias.jsx`), `permisos.js`.
- Los tests de costo del resumen y `sinDisparadoresVivos`; no apagar disparadores en `adminEliminarFeria.test.js`.
- Limpiar controles huérfanos que ya existan en producción (el carril resumen-publico aún no está desplegado).
- Otras subcolecciones de la feria, el arnés de la skill, CI, push, PR y despliegue.

PLAN_LISTO
