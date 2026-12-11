# Puestos extra sin números duplicados y con bloqueo administrativo

Repo `venta-puestos` (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/vp-extras-sin-duplicados`,
rama `bugfix/claude-extras-sin-duplicados-20261207`, base `20fa0502` (= `main` en producción).
Feria en curso «8 de Diciembre 2026»: sector «Molino – zona no numerada» con `totalPuestos=12` y 20 extras (13–32,
11 vendidos) en `ferias/{feriaId}/puestos_extra/{slugSector}_{numero}`. **No se toca ningún dato de producción.**

Rutas permitidas (y solo estas):
- `app/src/lib/catalogoSectores.js` y su copia `app/functions/compartido/catalogoSectores.js`
- `app/src/lib/bloqueoPuestos.js` y su copia `app/functions/compartido/bloqueoPuestos.js`
- `app/src/lib/estadoPuesto.js` y su copia `app/functions/compartido/estadoPuesto.js`
- `app/functions/src/bloqueo/operacion.js`
- `app/tests/unit/catalogoSectores.test.js`, `app/tests/unit/bloqueoPuestos.test.js`, `app/tests/unit/estadoPuesto.test.js`
- `app/functions/tests/unit/nucleo.test.js`
- `app/functions/tests/integracion/adminGuardarSectores.test.js`, `app/functions/tests/integracion/adminAgregarPuestoExtra.test.js`,
  `app/functions/tests/integracion/bloqueoPuestos.test.js`

Las copias de `compartido/` se regeneran SIEMPRE con `env -C app/functions npm run copiar-compartido` (nunca a mano);
`app/tests/unit/compartidoFunciones.test.js` exige sha256 idéntico.

## Diagnóstico

### Punto 1 — guarda al guardar sectores: YA EXISTE en servidor y en el panel; solo cambia el texto
- `app/functions/src/sectores/guardarSectores.js:60-68`: dentro de la transacción, para cada sector afectado lee
  `ferias/{id}/puestos` (máximo `numero` vendido/anulado) y `ferias/{id}/puestos_extra` con
  `where("sector","==",nombre).orderBy("numero","asc").limit(1)` → `ocupacion[nombre].minExtra`.
- `app/src/lib/catalogoSectores.js:222-229` (`sectoresAfectados`): incluye todo sector con `cambiosTotal`, así que subir
  12 → 32 sí entra a la lectura.
- `app/src/lib/catalogoSectores.js:378-383` (`evaluarImpacto`): `if (ocupado.minExtra !== null && total >= ocupado.minExtra)`
  agrega el bloqueo `ampliacion_pisa_extra` con el texto «No puedes ampliar «X» hasta N puestos: el puesto extra #M ya usa
  ese número.»; `guardarSectores.js:71-74` lo convierte en `catalogo_bloqueado` con `details.bloqueos` y NO escribe nada.
- El índice compuesto `puestos_extra (sector ASC, numero ASC)` existe: `app/firestore.indexes.json:97-110`.
- Panel: el formulario es `app/src/components/CatalogoSectores.jsx` (diálogo «Sectores y puestos»); guarda solo por
  `llamarFuncion("adminGuardarSectores", …)` (`:135`) y muestra `error.details.bloqueos` como lista bajo «No se puede
  guardar:» (`:140-146`). Ya probado en `app/tests/unit/catalogoSectoresUi.test.js:97-110`.
  El componente recibe solo `feria` (`:71`): no tiene los extras. **Decisión: no se toca el front.** Leer `puestos_extra`
  en el diálogo duplicaría la regla y abriría una carrera (un extra creado entre la lectura del panel y el guardado); el
  servidor ya lo decide en la transacción y el panel ya muestra su mensaje tal cual.
- Tests existentes: `app/tests/unit/catalogoSectores.test.js:197-202` y
  `app/functions/tests/integracion/adminGuardarSectores.test.js:137-141` (esperan el texto viejo).
- **Lo único que falta es el texto que pidió César:** «Ya existen puestos extra con esos números en <sector>; conviértelos o
  elige otro total.»

### Punto 2 — `adminAgregarPuestoExtra` no duplica números: YA CUBIERTO; solo faltan tests
- `app/functions/src/puestos/agregarPuestoExtra.js:186-189`: `numero = Math.max(total, 0, ...numerosExtra) + 1`, con
  `numerosExtra` = todos los `numero` enteros de `puestos_extra` del sector, leídos en la transacción. El número es
  siempre mayor que el total (ningún base) y que todo extra, también si un extra quedó con número ≤ total tras bajar el
  total.
- `:190-195`: además lee `puestos_extra/{id}` y `puestos/{id}` con el id calculado y rechaza `puesto_existente` si
  cualquiera existe (cubre un base vendido/bloqueado más allá del total y un extra con `numero` ilegible).
- Tests existentes: `app/functions/tests/integracion/adminAgregarPuestoExtra.test.js:95-99` (consecutivos), `:128-148`
  (base bloqueado/vendido con el mismo id). Faltan: extra con número ≤ total y extra con `numero` ilegible en el id
  calculado. No hay hueco que cerrar en esta callable.

### Punto 3 — bloqueo de puestos extra: NO soportado hoy
- `app/src/lib/bloqueoPuestos.js:144-146` (`clasificarPuesto`): todo `numero > totalSector` es «inexistente» con
  «No existe en el sector (máximo N)». Copia idéntica en `app/functions/compartido/bloqueoPuestos.js`.
- `app/functions/src/bloqueo/operacion.js:43-50`: solo arma refs `ferias/{id}/puestos/{id}` y `reservas/{id}`; `:80-82`
  escribe solo ahí. `:88` decide `estadoNuevo` por `plan.operacion === "borrar"`.
- `app/src/lib/bloqueoPuestos.js:185-187` (`documentoDesbloqueo`): con `estado_previo_bloqueo === "libre"` devuelve
  `{ operacion: "borrar" }`. **Aplicado a un extra borraría el puesto extra** (su documento ES el puesto): hay que
  restaurarlo a `estado: "disponible"`.
- `app/src/lib/bloqueoPuestos.js:163-181` (`documentoBloqueo`): con `previo` existente (el extra siempre existe, nace
  `estado: "disponible"`, `agregarPuestoExtra.js:237-239`) devuelve `actualizar`; con `anulado` mueve la venta a
  `venta_anulada_previa`. Sirve sin cambios para extras.
- `app/functions/src/bloqueo/nucleo.js` y `callables.js`: solo forma y sesión; delegan en `ejecutarLoteBloqueo`
  (`callables.js:27`). No cambian. El script de emergencia usa la misma operación y hereda el soporte.
- Venta: `app/functions/src/venta/registrarVenta.js:102-103` lee `puestos_extra/{id}` cuando `esExtra`;
  `app/functions/src/venta/nucleo.js:222-229` (`derivarPuesto`) rechaza `docPuesto.estado === "bloqueado"` con
  `puesto_no_disponible` ANTES de vender. **Un extra con `estado: "bloqueado"` en su documento ya no se puede vender**;
  falta el test (`app/functions/tests/unit/nucleo.test.js:271-279` no cubre «bloqueado» para extras).
- Reglas: `app/firestore.rules:1359-1375` (`puestos_extra`): `update` pasa por `escrituraPuesto`, cuyos caminos vetan
  `bloqueado` (`esVentaNueva` `:428-431`, `ajusteSinVenta` `:902-907`, que además impide poner `bloqueado_admin`), y
  `delete` veta `bloqueado` (`:1373-1374`). El bloqueo lo escribe Admin SDK. **No hace falta tocar `firestore.rules`.**
- Grilla del panel: `app/src/hooks/useFirestore.js:963-983` escucha TODOS los `puestos_extra` y los mapea con
  `puestoExtraDesdeDoc` (`app/src/lib/estadoPuesto.js:5-20`), que copia `estado` pero no arma `bloqueo`.
  `GestionPuestos.jsx:1620-1621` pinta «Bloqueado Adm.» por `puesto.estado === "bloqueado"` con
  `presentacionBloqueo(puesto)` (motivo/responsable de `puesto.bloqueo`), y `:2657-2675` usa
  `evaluarSeleccionDesbloqueo` (`bloqueoPuestos.js:257-275`), que exige `puesto.bloqueo.estadoPrevio`. Sin `bloqueo`,
  un extra bloqueado se vería «Bloqueado Adm. Motivo: sin registrar» y no se podría marcar para desbloquear.
  El oyente de bloqueos (`useFirestore.js:1006-1022`) solo mira `puestos`: los extras no lo necesitan porque su propio
  documento trae el estado. `BloqueoPuestos.jsx:72,102` solo llama a las callables y muestra su clasificación: no cambia.
- `puestoExtraDesdeDoc` también lo usa la venta para el precio (`venta/nucleo.js:232`), pero solo tras rechazar
  `bloqueado`; agregar `bloqueo` solo cuando `estado === "bloqueado"` no altera ningún otro caso.

## Tarea 1 — Texto de la guarda de sectores con extras (el bloqueo ya existe)

Cambio exacto:
- `app/src/lib/catalogoSectores.js:378-383`: mantener la condición y el `codigo: "ampliacion_pisa_extra"`; cambiar solo
  `mensaje` a:
  `` `Ya existen puestos extra con esos números en ${A}; conviértelos o elige otro total.` ``
  (texto literal de César, sin comillas « » alrededor del sector).
- Regenerar la copia: `env -C app/functions npm run copiar-compartido`.
- No tocar `guardarSectores.js`, `CatalogoSectores.jsx` ni `GestionFerias.jsx`.

Tests de aceptación:
- `app/tests/unit/catalogoSectores.test.js`, `describe("evaluarImpacto: bloqueos")`, caso «ampliar hasta el número de un
  puesto extra se bloquea» (`:197-202`): cambiar el `mensaje` esperado a
  «Ya existen puestos extra con esos números en Sector Tranque; conviértelos o elige otro total.» (entrada:
  `impacto([M(20), T(8)], { "Sector Tranque": { maxRegistrado: 0, minExtra: 6 } })`). **Rojo antes del cambio.**
- Mismo `describe`, caso nuevo «caso de la feria: subir la zona no numerada de 12 a 32 con extras 13-32 se bloquea»:
  feria local al test `{ sectores: [{ nombre: "Molino – zona no numerada", totalPuestos: 12 }], precios: [], agendaPagos: [] }`,
  `nuevos = [{ nombreAnterior: "Molino – zona no numerada", nombre: "Molino – zona no numerada", totalPuestos: 32, color: "azul", etiqueta: "MN", especiales: [] }]`,
  `comparacion = compararCatalogo(sectoresEfectivos(feria.sectores), nuevos)`,
  `ocupacion = { "Molino – zona no numerada": { maxRegistrado: 0, minExtra: 13 } }`.
  Espera `evaluarImpacto({ feria, nuevos, comparacion, ocupacion }).bloqueos` igual a
  `[{ codigo: "ampliacion_pisa_extra", mensaje: "Ya existen puestos extra con esos números en Molino – zona no numerada; conviértelos o elige otro total." }]`.
  Y con `totalPuestos: 12` (sin cambio) → `bloqueos: []`. Importar `compararCatalogo`/`sectoresEfectivos` como ya hace
  el archivo (`:4-8`). **Rojo antes del cambio** (texto).
- `app/functions/tests/integracion/adminGuardarSectores.test.js:137-141` («no amplía hasta el número de un puesto
  extra»): cambiar el `mensaje` esperado a «Ya existen puestos extra con esos números en Sector Tranque; conviértelos o
  elige otro total.»; mantener `codigo: "catalogo_bloqueado"` y la aserción de que la feria no cambió. Rojo antes del
  cambio (corre con emulador).
- Sin cambios y en verde: `app/tests/unit/catalogoSectoresUi.test.js` (el panel muestra `details.bloqueos` tal cual) y
  `app/tests/unit/compartidoFunciones.test.js`.

Verificación:
```
env -C app npm exec -- vitest run tests/unit/catalogoSectores.test.js tests/unit/catalogoSectoresUi.test.js tests/unit/compartidoFunciones.test.js
```
Integración (emulador, sin Docker; si el entorno no tiene Java, queda para la suite completa en GitHub):
```
env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/adminGuardarSectores.test.js --no-file-parallelism"'
```

## Tarea 2 — Tests que demuestran que `adminAgregarPuestoExtra` no repite números (sin cambio de código)

Cambio exacto: ninguno en `app/functions/src/`. Solo tests de caracterización en
`app/functions/tests/integracion/adminAgregarPuestoExtra.test.js`, dentro de `describe("adminAgregarPuestoExtra")`,
con los helpers del archivo (`sembrar`, `llamar`, `sol`, `extras`, `codigoDe`, `leer`). `Sector Tranque` tiene
`totalPuestos: 5` en `FERIA_BASE` (`tests/integracion/entorno.js:34`). Estos tests nacen en verde (el código ya es
correcto); si alguno sale rojo, PARAR y reportar: sería un hueco real que este plan no previó.

Casos:
1. «un extra con número menor o igual al total (total bajado) no provoca un duplicado: el siguiente es el mayor + 1»:
   sembrar `ferias/${FERIA}/puestos_extra/tranque_3` = `{ numero: 3, sector: "Sector Tranque", estado: "vendido", esExtra: true }`
   y `.../puestos_extra/tranque_8` = `{ numero: 8, sector: "Sector Tranque", estado: "disponible", esExtra: true }`.
   `await llamar("dev", sol())` → `toMatchObject({ estado: "creado", puestoId: "tranque_9", numero: 9 })`;
   `(await extras()).map((e) => e.numero).sort((a, b) => a - b)` → `[3, 8, 9]`.
2. «nunca reutiliza un número base: sin extras el primero es total + 1 aunque haya vendidos en la grilla»:
   sembrar `ferias/${FERIA}/puestos/tranque_5` = `{ numero: 5, sector: "Sector Tranque", estado: "vendido", venta: { ventaId: "v5" } }`.
   `llamar("dev", sol())` → `toMatchObject({ puestoId: "tranque_6", numero: 6 })`; `leer(".../puestos/tranque_5")`
   sigue `estado: "vendido"`.
3. «un extra con número ilegible en el id calculado se rechaza y no se pisa»: sembrar
   `ferias/${FERIA}/puestos_extra/tranque_6` = `{ sector: "Sector Tranque", estado: "vendido", esExtra: true, venta: { ventaId: "v6" } }`
   (sin `numero`). `codigoDe(llamar("dev", sol()))` → `"puesto_existente"`; `extras()` tiene longitud 1 y
   `leer(".../puestos_extra/tranque_6")` conserva `venta: { ventaId: "v6" }`; `leer(\`ferias/${FERIA}\`).tarifaVersion`
   → `undefined`.

Verificación (emulador; si no hay Java, en GitHub):
```
env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/adminAgregarPuestoExtra.test.js --no-file-parallelism"'
```

## Tarea 3 — Bloqueo y desbloqueo de puestos extra

Diseño mínimo: el número sigue mandando. `numero <= totalSector` → puesto de la grilla (comportamiento actual intacto).
`numero > totalSector` → es extra solo si existe `puestos_extra/{slug}_{numero}` con `esExtra === true`,
`numero === numero` y `sector === nombre canónico`; si no, «inexistente» como hoy. Bloquear y desbloquear un extra
actualizan SU documento en `puestos_extra` (nunca lo crean ni lo borran, nunca escriben en `puestos`). Falla cerrado si
un número ≤ total tiene a la vez un extra válido con ese id (dato anómalo): ni bloqueable ni desbloqueable.

Cambios exactos:

1. `app/src/lib/bloqueoPuestos.js`
   - `clasificarPuesto({ numero, sector, totalSector, doc, extra = null, reserva, ahoraMs, uid })`:
     - helper local `const esExtraDe = (d) => d?.esExtra === true && d.numero === numero && d.sector === sector;`
     - `resultado(...)` agrega `...(esExtra ? { esExtra: true } : {})` (variable local `esExtra`, false por defecto).
     - Si `Number.isInteger(numero) && numero >= 1 && numero <= totalSector` y `esExtraDe(extra)` →
       `resultado("conflicto", "Existe como puesto de la grilla y como puesto extra con el mismo número: revisa el sector antes de bloquearlo")`
       (`bloqueable` y `desbloqueable` quedan false por la regla actual).
     - Si `numero > totalSector` (entero ≥ 1) y `esExtraDe(extra)` → `esExtra = true` y se sigue la clasificación normal
       usando `doc = extra` (bloqueado / vendido / reservado / anulado / libre). Un extra con `estado: "disponible"`
       queda «libre».
     - En cualquier otro caso fuera de rango, el «inexistente» actual con el mismo texto
       «No existe en el sector (máximo N)».
   - `documentoDesbloqueo({ actual, motivo, usuario, marca, borrar, esExtra = false })`: si
     `actual.estado_previo_bloqueo === "libre"` y `esExtra === true` → `{ operacion: "actualizar", datos: { estado: "disponible",
     bloqueado_admin: borrar, motivo_bloqueo: borrar, lote_bloqueo_id: borrar, bloqueado_por: borrar, bloqueado_en: borrar,
     estado_previo_bloqueo: borrar, ultimo_bloqueo: {…mismo objeto que hoy arma el caso anulado…} } }`. Extraer el armado de
     `ultimo_bloqueo` (`:201-209`) a una función local y reutilizarla en ambos caminos. Sin `esExtra`, todo igual que hoy
     (`libre` → `borrar`).
   - `documentoBloqueo`: sin cambios.
2. `app/src/lib/estadoPuesto.js` — `puestoExtraDesdeDoc`: si `datos.estado === "bloqueado"`, devolver además
   `bloqueo: { motivo: datos.motivo_bloqueo, responsable: datos.bloqueado_por?.nombre, loteId: datos.lote_bloqueo_id, estadoPrevio: datos.estado_previo_bloqueo }`
   (misma forma que `aplicarBloqueosAPuestos`, `bloqueoPuestos.js:295-303`), y `venta: undefined`. Los demás estados, sin
   cambios.
3. `env -C app/functions npm run copiar-compartido` (regenera `compartido/bloqueoPuestos.js` y `compartido/estadoPuesto.js`).
4. `app/functions/src/bloqueo/operacion.js`
   - Junto a `puestoRefs` (`:44`): `const extraRefs = ids.map((id) => db.doc(\`ferias/${feriaId}/puestos_extra/${id}\`));`
   - `tx.getAll(perfil, feria, ...puestoRefs, ...reservaRefs, ...extraRefs)` (`:48-50`) — una sola tanda, antes de
     cualquier escritura; ajustar los índices de `resto` (`reserva` en `numeros.length + i`, `extra` en `2 * numeros.length + i`).
   - `clasificarPuesto({ …, doc: datosDe(resto[i]), extra: datosDe(resto[2 * numeros.length + i]), … })`.
   - En `filas`, `const esExtra = clasificacion.esExtra === true;` y guardar `doc: esExtra ? extraDoc : grillaDoc`,
     `puestoRef: esExtra ? extraRefs[i] : puestoRefs[i]`, `esExtra`.
   - `planDesbloqueo(numero, { actual: doc, motivo, usuario, marca, borrar, esExtra })`.
   - Defensa: si `esExtra && plan.operacion !== "actualizar"` → `throw new ErrorBloqueo("servicio")` (nunca crear ni
     borrar un extra).
   - `estadoNuevo` del desbloqueo (`:88`): `plan.operacion === "borrar" || plan.datos?.estado === "disponible" ? "libre" : "anulado"`.
   - El resto (reservas temporales, historial, `omitidos`, `readOnly` en preverificar) sin cambios.
5. No tocar `nucleo.js`, `callables.js`, `venta/*`, `BloqueoPuestos.jsx`, `GestionPuestos.jsx`, `useFirestore.js` ni
   `firestore.rules`.

Tests de aceptación:

A. `app/tests/unit/bloqueoPuestos.test.js`, `describe("clasificarPuesto")` nuevo bloque «puestos extra», con
   `const ext = { numero: 21, sector: "Molino", totalSector: 20, doc: null, reserva: null, ahoraMs: AHORA, uid: "u1" }` y
   `const EXTRA = { numero: 21, sector: "Molino", esExtra: true, estado: "disponible" }`:
   - extra disponible → `clasificarPuesto({ ...ext, extra: EXTRA })` `toMatchObject({ id: "molino_21", estado: "libre", bloqueable: true, desbloqueable: false, esExtra: true })`. **Rojo.**
   - extra vendido → `extra: { ...EXTRA, estado: "vendido", venta: { ventaId: "v21" } }` → `{ estado: "vendido", bloqueable: false, referencia: "v21", esExtra: true }`. **Rojo.**
   - extra anulado → `{ estado: "anulado", bloqueable: true, esExtra: true }`. **Rojo.**
   - extra bloqueado → `extra: { ...EXTRA, estado: "bloqueado", lote_bloqueo_id: "L9", estado_previo_bloqueo: "libre" }` →
     `{ estado: "bloqueado", desbloqueable: true, referencia: "L9", esExtra: true }`. **Rojo.**
   - extra con reserva vigente ajena → `reserva: { uid: "u9", nombre: "Op", expira: AHORA + 60000 }` → `estado: "reservado"`. **Rojo.**
   - sin extra, o extra de otro sector (`sector: "Tranque"`), o con otro número (`numero: 22`), o sin `esExtra` →
     `estado: "inexistente"`, razón «No existe en el sector (máximo 20)», y `"esExtra" in r` es `false`. Verde ya.
   - número ≤ total con extra válido del mismo id → `clasificarPuesto({ ...ext, numero: 7, extra: { ...EXTRA, numero: 7 } })`
     → `{ estado: "conflicto", bloqueable: false, desbloqueable: false }` y `razon` contiene «puesto extra». **Rojo.**
   - los casos existentes de `:62-89` siguen sin cambios y en verde (sin `extra` = comportamiento actual).
B. Mismo archivo, `describe("documentoBloqueo / documentoDesbloqueo")`:
   - «bloquear un extra disponible → actualiza, no crea»: `documentoBloqueo({ previo: { numero: 21, sector: "Molino", esExtra: true, estado: "disponible" }, numero: 21, sector: "Molino", motivo: "Motivo largo ok", loteId: "L1", usuario: USR, marca: MARCA, borrar: BORRAR })`
     → `{ operacion: "actualizar", datos: { estado: "bloqueado", bloqueado_admin: true, motivo_bloqueo: "Motivo largo ok", lote_bloqueo_id: "L1", bloqueado_por: USR, bloqueado_en: MARCA, estado_previo_bloqueo: "libre" } }`. Verde ya (caracteriza).
   - «desbloquear un extra que estaba libre → vuelve a disponible, no se borra»:
     `documentoDesbloqueo({ actual: { estado: "bloqueado", numero: 21, sector: "Molino", esExtra: true, bloqueado_admin: true, motivo_bloqueo: "M1 largo ok", lote_bloqueo_id: "L1", bloqueado_por: USR, bloqueado_en: "t0", estado_previo_bloqueo: "libre" }, motivo: "Se reabre el puesto", usuario: USR, marca: MARCA, borrar: BORRAR, esExtra: true })`
     → `toEqual({ operacion: "actualizar", datos: { estado: "disponible", bloqueado_admin: BORRAR, motivo_bloqueo: BORRAR, lote_bloqueo_id: BORRAR, bloqueado_por: BORRAR, bloqueado_en: BORRAR, estado_previo_bloqueo: BORRAR, ultimo_bloqueo: { motivo_bloqueo: "M1 largo ok", lote_bloqueo_id: "L1", bloqueado_por: USR, bloqueado_en: "t0", desbloqueado_por: USR, desbloqueado_en: MARCA, motivo_desbloqueo: "Se reabre el puesto" } } })`. **Rojo.**
   - «desbloquear un extra anulado → igual que un anulado de la grilla» (mismo `actual` del test `:83-93` con `esExtra: true`) → mismo resultado que hoy. Verde.
   - el test existente «desbloquear un libre → borrar» (`:81-82`) sigue igual (sin `esExtra`).
C. `app/tests/unit/estadoPuesto.test.js`, caso nuevo «un extra bloqueado trae los datos del bloqueo para la grilla»:
   `puestoExtraDesdeDoc("molino_104", { numero: 104, sector: "Sector Molino", estado: "bloqueado", esExtra: true, motivo_bloqueo: "Conteo físico", bloqueado_por: { uid: "u1", nombre: "Vicente A", rol: "admin" }, lote_bloqueo_id: "L1", estado_previo_bloqueo: "libre" })`
   → `toEqual({ id: "molino_104", numero: 104, fila: 0, columna: 0, sector: "Sector Molino", estado: "bloqueado", venta: undefined, esExtra: true, bloqueo: { motivo: "Conteo físico", responsable: "Vicente A", loteId: "L1", estadoPrevio: "libre" } })`. **Rojo.**
   Y en `app/tests/unit/bloqueoPuestos.test.js`: `evaluarSeleccionDesbloqueo({ seleccionBloqueados: [], seleccionVenta: [], puesto: <ese resultado>, gestion: true })` → `{ permitido: true }`; y `presentacionBloqueo(<ese resultado>, { gestion: true }).titulo` contiene «Motivo: Conteo físico» y «Responsable: Vicente A». **Rojo** (sin `bloqueo` hoy).
D. `app/functions/tests/unit/nucleo.test.js`, `describe("derivarPuesto")`, caso «extra: debe existir con esExtra…»
   (`:271-279`): agregar
   `expect(codigoDe(() => derivarPuesto({ id: "molino_21", esExtra: true }, FERIA, { ...base, estado: "bloqueado" }))).toBe("puesto_no_disponible");`
   Verde ya: demuestra que la venta no vende un extra bloqueado (`venta/nucleo.js:228`).
E. `app/functions/tests/integracion/bloqueoPuestos.test.js`, `describe("puestos extra")` nuevo. En su `beforeEach` local
   (además del global) sembrar, con `Sector Molino` en total 20 (`entorno.js:34`):
   `puestos_extra/molino_21` `{ numero: 21, sector: SECTOR, estado: "disponible", esExtra: true, createdAt: "2026-11-01T00:00:00.000Z", motivo: "Puesto adicional pedido en terreno", creadoPor: { uid: "dev", nombre: "Dev Uno" } }`,
   `puestos_extra/molino_22` `{ numero: 22, sector: SECTOR, estado: "anulado", esExtra: true, venta: VENTA_ANULADA }`,
   `puestos_extra/molino_23` `{ numero: 23, sector: SECTOR, estado: "vendido", esExtra: true, venta: { ventaId: "v23" } }`.
   - «preverificar reconoce los extras»: `preverificar(peticion({ uid: "adminGraneros", data: { feriaId: FERIA, sector: "Molino", puestosInput: "20-24" } }))`
     → `r.puestos.map((p) => [p.numero, p.estado, p.esExtra === true])` igual a
     `[[20, "libre", false], [21, "libre", true], [22, "anulado", true], [23, "vendido", true], [24, "inexistente", false]]`;
     no escribe nada (`leer(".../puestos/molino_21")` → `null`, `historial("puesto_bloqueado")` vacío). **Rojo.**
   - «bloquea extras en su documento, sin crear un puesto de la grilla»:
     `bloquear(peticion({ uid: "dev", data: { feriaId: FERIA, sector: SECTOR, puestos: [21, 22, 23], motivo: MOTIVO } }))`
     → `aplicados.map((p) => p.numero)` `[21, 22]`, `omitidos.map((p) => [p.numero, p.estado])` `[[23, "vendido"]]`;
     `leer(".../puestos_extra/molino_21")` `toMatchObject({ estado: "bloqueado", esExtra: true, numero: 21, estado_previo_bloqueo: "libre", lote_bloqueo_id: r.loteId, motivo: "Puesto adicional pedido en terreno", creadoPor: { uid: "dev", nombre: "Dev Uno" } })`;
     `leer(".../puestos_extra/molino_22")` `toMatchObject({ estado: "bloqueado", estado_previo_bloqueo: "anulado", venta_anulada_previa: VENTA_ANULADA })` y sin `venta`;
     `leer(".../puestos/molino_21")` y `leer(".../puestos/molino_22")` → `null`; `historial("puesto_bloqueado")` con 2 entradas
     y `detalles.puestoId` `molino_21`/`molino_22`. **Rojo.**
   - «registrarVenta rechaza un extra bloqueado» (`it.skipIf(sinJornadaPosible)`, mismo patrón que `:103-108`): tras
     bloquear `[21]`, `crearManejador()(peticion({ uid: "vend", data: solicitud({ puestos: [{ id: "molino_21", esExtra: true }] }) }))`
     rechaza con `{ code: "failed-precondition", message: "El puesto no se encuentra disponible por disposición de la organización" }`
     y `leer(".../puestos_extra/molino_21").estado` sigue `"bloqueado"`. **Rojo** (hoy no se puede bloquear el extra).
   - «desbloquear un extra lo devuelve a disponible sin borrarlo»: bloquear `[21, 22]`, luego
     `desbloquear(peticion({ uid: "adminGraneros", data: { feriaId: FERIA, sector: SECTOR, puestos: [21, 22], motivo: MOTIVO_D } }))`
     → `aplicados.map((p) => [p.numero, p.estadoNuevo])` `[[21, "libre"], [22, "anulado"]]`;
     `leer(".../puestos_extra/molino_21")` `toMatchObject({ estado: "disponible", esExtra: true, numero: 21, motivo: "Puesto adicional pedido en terreno" })`
     y sin `bloqueado_admin`, `motivo_bloqueo`, `lote_bloqueo_id`, `bloqueado_por`, `bloqueado_en`, `estado_previo_bloqueo`;
     con `ultimo_bloqueo.motivo_desbloqueo === MOTIVO_D`; `leer(".../puestos_extra/molino_22")` `toMatchObject({ estado: "anulado", venta: VENTA_ANULADA })`. **Rojo.**
   - «un número sobre el total sin extra sigue inexistente»: `bloquear(... puestos: [24] ...)` → `aplicados` `[]`,
     `omitidos` `[[24, "inexistente"]]`, sin documentos nuevos en `puestos` ni `puestos_extra`. Verde ya.
   - Todos los tests existentes del archivo siguen en verde sin cambios.

Verificación:
```
env -C app/functions npm run verificar-compartido
env -C app npm exec -- vitest run tests/unit/bloqueoPuestos.test.js tests/unit/estadoPuesto.test.js tests/unit/bloqueoPuestosUI.test.js tests/unit/desbloqueoMultipleNucleo.test.js tests/unit/desbloqueoMultiplePanel.test.js tests/unit/compartidoFunciones.test.js
env -C app/functions npm exec -- vitest run tests/unit/nucleo.test.js
```
Integración (emulador; si no hay Java, en GitHub):
```
env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/bloqueoPuestos.test.js tests/integracion/gestionarBloqueo.test.js tests/integracion/registrarVenta.test.js --no-file-parallelism"'
```

## Verificación final
```
env -C app/functions npm run verificar-compartido
env -C app npm run test:unit
env -C app/functions npm run test:unit
env -C app npm run test:funciones          # unit + integración de functions con emulador (o su job en GitHub vía ci-github.sh)
env -C app npm run test:reglas             # reglas no cambian; debe seguir verde (o su job en GitHub)
git -C /home/cesar/ai-worktrees/vp-extras-sin-duplicados diff --stat 20fa0502 -- app/src/lib/catalogoSectores.js app/functions/compartido/catalogoSectores.js app/src/lib/bloqueoPuestos.js app/functions/compartido/bloqueoPuestos.js app/src/lib/estadoPuesto.js app/functions/compartido/estadoPuesto.js app/functions/src/bloqueo/operacion.js app/tests/unit/catalogoSectores.test.js app/tests/unit/bloqueoPuestos.test.js app/tests/unit/estadoPuesto.test.js app/functions/tests/unit/nucleo.test.js app/functions/tests/integracion/adminGuardarSectores.test.js app/functions/tests/integracion/adminAgregarPuestoExtra.test.js app/functions/tests/integracion/bloqueoPuestos.test.js
git -C /home/cesar/ai-worktrees/vp-extras-sin-duplicados diff --stat 20fa0502   # debe listar SOLO las rutas anteriores
```
`git diff 20fa0502 -- app/firestore.rules app/functions/src/venta app/functions/src/sectores app/functions/src/puestos app/src/components app/src/hooks`
debe salir vacío.

## Fuera de alcance
- Migración de datos y conversión de extras a puestos base (plan posterior a la feria).
- Cambiar `totalPuestos` de cualquier sector en producción, o cualquier escritura/lectura en el Firestore de producción.
- Cambios en `firestore.rules`, `firestore.indexes.json`, venta (`app/functions/src/venta/*`), `adminGuardarSectores`
  (`guardarSectores.js`, `sectores/nucleo.js`), `adminAgregarPuestoExtra` y componentes React.
- El editor heredado de sectores de `GestionFerias.jsx:1328-1332` (ferias sin `sectoresVersion`): no pasa por la callable.
- Push, PR, merge, despliegue de functions/hosting y `firebase deploy`.

## Riesgos
- **Venta en vivo.** El cambio de la Tarea 3 no toca la venta; la venta ya rechaza `estado: "bloqueado"` en el
  documento del extra (`venta/nucleo.js:228`). El riesgo real es el desbloqueo: si `documentoDesbloqueo` devolviera
  `borrar` para un extra, se perdería el puesto (y su `creadoPor`/`motivo`). Lo cubren el test B «no se borra», el
  test E de integración y la defensa `esExtra && operacion !== "actualizar"` → `servicio`.
- **Feria heredada.** La guarda del punto 1 solo actúa en `adminGuardarSectores`. Si la feria «8 de Diciembre 2026»
  tuviera `sectoresVersion` 0, un Superadmin podría cambiar `totalPuestos` desde el editor heredado de `GestionFerias`
  (las reglas lo permiten, `firestore.rules:327-342`) sin la guarda. César debe confirmar en el panel que el diálogo
  «Sectores y puestos» muestra «Versión vigente» ≥ 1 para esa feria (solo mirar; no cambiar nada).
- **Datos anómalos.** Un extra con número ≤ total (por ese editor heredado o por datos antiguos) queda como «conflicto»
  en el bloqueo (falla cerrado): no se bloquea ni desbloquea desde el panel. Es intencional.
- **Ids heredados de extras** con otra forma (`extra_N`, `puestos_extra_*`, ver `venta/nucleo.js:358-365`) no se
  reconocen en el bloqueo: solo `{slugSector}_{numero}`, que es lo que crea `adminAgregarPuestoExtra`. Los 20 extras de
  la feria en curso tienen esa forma según César.
- **Lecturas de la transacción.** El bloqueo pasa de 2N+2 a 3N+2 lecturas (N ≤ 100): dentro de los límites de Firestore.
- **Texto del punto 1.** Cambia el mensaje visible; ningún e2e ni otro test lo cita (`grep` de «ya usa ese número» solo
  da los dos tests que se actualizan).
- **Tareas 2 y parte de la 3 nacen en verde** (caracterización). Si salen rojas, es un hueco real: parar y reportar, no
  ajustar el código de la venta ni de `adminAgregarPuestoExtra` dentro de este plan.
- Integración y reglas requieren emulador (Java); sin él, la evidencia es la de GitHub (`ci-github.sh`) sobre el commit.

PLAN_LISTO
