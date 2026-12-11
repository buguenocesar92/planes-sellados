# Plan: venta de puestos escrita por una Cloud Function callable (`registrarVenta`) detrás de la marca `ventaServidor`

Repositorio: `muni-graneros/venta-puestos` · worktree `/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106`
· rama `feature/claude-venta-servidor-20261106` · slug `vp-venta-servidor`.

Objetivo: que la venta nueva (puesto + comprador + cupo del día + reserva + bitácora + idempotencia) la
escriba **una sola autoridad de confianza** —una Cloud Function v2 callable con Admin SDK y
`runTransaction`— cuando la feria tenga `ventaServidor: true` y el build traiga
`PUBLIC_VENTAS_SERVIDOR=true`. Con la marca apagada todo sigue exactamente como hoy. Blaze NO está
activo: nada se despliega; todo se prueba en emuladores (auth + firestore + functions).

## Diagnóstico

Verificado leyendo el código del worktree (HEAD `9201592`):

1. **El escritor actual es el navegador.** `registrarVentasConCupo(feriaId, puestos, ventaData, { ventaId })`
   en `app/src/hooks/useFirestore.js:1947`. Tope de 10 puestos: constante `MAX_PUESTOS_POR_VENTA`
   (`useFirestore.js:1841`) y `evaluarTopeDeVenta` (`useFirestore.js:1951`, implementación pura en
   `app/src/lib/topeVenta.js:14`, que además limita a 5 cuando hay extras).
2. **`config/dia` se lee FUERA de la transacción** (`useFirestore.js:1968`) y la fecha del cupo sale de
   `jornadaDeclarada(dia) ?? fechaCupo()` (`useFirestore.js:1976`): el cliente no valida la ventana; la
   valida la regla `esFechaDeLaJornada` (`app/firestore.rules:270`).
3. **La transacción del cliente** (`useFirestore.js:1978`) lee feria, cupo y reservas; evalúa
   `evaluarFeriaAbiertaALaVenta` (`:1994`) y `evaluarCupo` (`:1996`); la agenda con
   `agendaParaPuesto` (`:2001`); escribe cada puesto con `escribirVenta` (`:1893`, set+merge con
   `deleteField` de los campos de gestión, PII y operación), el comprador
   `compradores/{coleccion}_{puestoId}` (PII, `:1938-1944`), el cupo (`tx.set(cupoRef…)` `:2018`,
   estado de `estadoCupoDelDia` `:1883`) y borra las reservas existentes (`:2036`).
   **La transacción NO comprueba que el puesto no esté vendido ni que la reserva sea ajena**: lo hacen las
   reglas (`esVentaNueva` `firestore.rules:260`, `reservaLibreOPropia` `:928`). El Admin SDK se salta las
   reglas, así que la función tiene que comprobar ambas cosas explícitamente.
4. **Auditoría fuera de la transacción.** `registrarHistorial` (`useFirestore.js:645`) se llama después de
   guardar, desde `GestionPuestos.jsx:2429-2441` (tipo `venta_registrada`, detalles `feriaId`,
   `feriaNombre`, `puestoNumero`, `sector`, `montoVenta`). Si falla, la venta queda sin rastro.
5. **Idempotencia del cliente.** `ventaIdDelIntento` (`app/src/components/GestionPuestos.jsx:2198-2208`)
   da un id estable entre reintentos idénticos (32 hex con `randomUUID`); se usa como `ventaId`
   (`GestionPuestos.jsx:2340-2353`). La reserva previa la hace `reservarPuestos` (`useFirestore.js:2050`)
   desde `guardarConReserva` (`GestionPuestos.jsx:2225`).
6. **Precio.** Lo que hoy se guarda es `precioVenta(puesto, venta, feria)` (`app/src/lib/precioVenta.js:78`)
   vía `armarVenta` (`precioVenta.js:298`), que devuelve **0** cuando no aplica. El resultado con motivo lo
   da `resultadoPrecioDinamicoFeria` (`app/src/lib/precioDinamicoFeria.js:240`). Ojo:
   `resultadoPrecioPuesto` (`app/src/lib/precioPuesto.js:91`) **cortocircuita con `venta.montoVenta` o
   `venta.precioModificado`** (`precioPuesto.js:94-100`): la función nunca debe pasarle datos del cliente;
   usará un `resultadoPrecioVenta` nuevo con la misma construcción de argumentos que `precioVenta`.
   **El sector del precio es `venta.sectorVenta`**, y el panel lo fija al sector del PRIMER puesto
   (`GestionPuestos.jsx:373` y `:527`): en una venta multisector todos se cobran con el sector del primero.
   La función reproduce ese comportamiento (paridad), derivando el sector del primer puesto en el servidor.
7. **La grilla de puestos normales no existe como documentos**: `generarPuestosDesdeSectores`
   (`useFirestore.js:151-160`) y `generarPuestosPorDefecto` (`:140-142`, Molino 1000 + Tranque 233) la
   generan en memoria con el slug `nombre.toLowerCase().replace(/\s+/g,"_").replace("sector_","")`. La
   función necesita la misma derivación para no aceptar `numero`/`sector` del cliente: se extrae a un
   módulo puro.
8. **Reglas.** `escrituraPuesto` (`firestore.rules:911-925`) es el camino caliente del presupuesto de 1000
   expresiones (`docs/firestore-rules-budget-1000.md`). Toda venta nueva del cliente exige que el cupo del
   día cambie en el mismo commit (`cupoIncrementado` `:418-456`: `despues != null`, `anadidas.size() > 0`),
   y el cupo pasa por `match /cupos_diarios/{fecha}` (`:1244-1324`), que ya llama a
   `feriaVendeHoy(feriaId, vendidos)` (`:238-242`, una sola lectura de la feria; ahí se cortó la feria
   inactiva en s68b sin tocar el camino del puesto). El comprador de una venta nueva solo pasa si su clave
   entra al cupo en el mismo lote (`ventaNuevaDelLote`, `:1089-1098`). **Conclusión:** cortar en
   `feriaVendeHoy` bloquea puesto, cupo y comprador de una venta nueva sin agregar expresiones a
   `escrituraPuesto`. `clavesFeriaAutorizadas` (`:156-166`) no admite `ventaServidor`: hoy una feria con esa
   clave (escrita por Admin SDK) **rompería toda edición de la feria desde el panel**; hay que agregarla y
   blindarla (solo `devs` la cambia). El comodín final `match /{document=**}` (`:1728`) ya niega
   `operaciones_venta`; se agrega un `match` explícito.
9. **CI.** `app/tests/unit/ciPoliticaRunners.test.js:114-119` exige exactamente los jobs
   `["aislamiento","test","build","deploy"]`: el despliegue de funciones tiene que ser un **paso** del job
   `deploy`, no un job. `ci.test.js:60` y `ciAislamiento.test.js:90` buscan el texto exacto
   `run: rm -rf node_modules dist .astro`: esa línea no se toca. `ciPoliticaRunners.test.js:134-138` fija el
   `if:` del job deploy: no se toca.
10. **CSP.** `connect-src` de las 9 páginas con `X-Frame-Options` (`app/firebase.json`, bloque de
    `/gestion-puestos/**` desde `:203`) no permite `*.cloudfunctions.net`; `app/tests/unit/cabecerasCsp.test.js:42`
    fija la lista exacta.
11. **App Check en el panel.** `obtenerAppCheck()` (`app/src/lib/firebase.js`) es perezoso y hoy el panel
    NO lo inicializa; con `enforceAppCheck: true` la llamada a la función tiene que inicializarlo antes.
12. **Entorno.** No hay `app/functions/` ni clave `functions` en `app/firebase.json`. `.gitignore` raíz
    ignora `.env.*` (no se pueden versionar `.env` de funciones). El worktree no tiene `node_modules`.
    Al escribir este plan el puerto 8380 (emulador de `test:reglas`) estaba ocupado por otra sesión.
13. **Versiones verificadas con `npm view` (2026-11-06):** `firebase-functions@7.4.0` (publicada
    2026-09-15, peer `firebase-admin ^14`), `firebase-admin@14.5.0` (2026-09-23), `vitest@5.0.5` (la del
    app), `firebase-tools@15.34.0`. El cliente `firebase@12.19.0` ya trae `firebase/functions`.

### Decisiones

- **Compartir el resolver: copia generada y versionada con prueba de hash.** Firebase sube solo la carpeta
  `functions/`; un import `../../src/lib` o un workspace con `file:` rompe en Cloud Build. El script
  `app/functions/scripts/copiarCompartido.mjs` calcula el **cierre de imports** desde una lista de entradas
  en `app/src/lib`, falla si algún archivo importa algo no relativo (Firebase, React) o usa `import.meta`, y
  copia byte a byte a `app/functions/compartido/`. La copia se versiona (así los tests y el emulador corren
  sin paso previo) y `app/tests/unit/compartidoFunciones.test.js` exige sha256 idéntico y ningún archivo de
  más: si alguien cambia `src/lib` sin regenerar, `test:unit` queda rojo. El `predeploy` de `firebase.json`
  corre `--verificar` (no regenera): se despliega exactamente lo revisado.
- **Región `southamerica-west1` (Santiago):** usuarios en Chile, Functions 2.ª gen disponible ahí.
  Condición: Firestore de `ferias-graneros` debería estar en la misma región o cerca; si no, cada lectura
  transaccional cruza continentes. La región vive en UNA constante por lado (`app/functions/src/config.js`
  y `app/src/lib/ventaServidor.js`) y un test exige que sean iguales y que la CSP la incluya. Ver riesgos.
- **Multi-puesto:** se conserva el comportamiento actual (1 a 10 puestos, máx. 5 si hay extras, todos
  comparten `ventaId`, una sola entrada de bitácora con el total). `ventaId` lo genera el servidor
  (32 hex, fuera del callback de la transacción para que no cambie en reintentos).
- **Contrato de errores:** `HttpsError(estado, mensaje, { codigo })` con los códigos del plan Laravel
  (`no_autorizado`→`unauthenticated` 401, `sin_permiso`→`permission-denied` 403, `puesto_ocupado` /
  `cupo_agotado` / `idempotencia_conflicto` / `configuracion_desactualizada`→`aborted` 409,
  `validacion`→`invalid-argument` 400, `servicio`→`unavailable` 503) más tres extensiones necesarias para
  mensajes claros: `feria_inactiva`, `jornada_cerrada`, `sin_precio` → `failed-precondition` (400).
  MFA ausente = `no_autorizado` (la sesión no tiene la garantía exigida). Dentro de la transacción solo se
  lanza `ErrorVenta` (sin propiedad `code`, para que el Admin SDK no lo confunda con un error reintentable);
  se traduce a `HttpsError` fuera.
- **Idempotencia:** `ferias/{f}/operaciones_venta/{sha256(uid + ":" + idempotencyKey)}` con
  `requestHash = sha256(JSON canónico de {feriaId, puestos, comprador})`, `ventaId`, `historialId`,
  `respuesta` (sin PII) y `creadoEn`. La clave nunca se guarda en claro. Se lee y se crea en la MISMA
  transacción que la venta. El panel usa como `idempotencyKey` el mismo `ventaIdDelIntento`.
- **App Check en emulador:** `enforceAppCheck: process.env.FUNCTIONS_EMULATOR !== "true"`. El handler
  además comprueba `request.app` cuando `exigirAppCheck` es true (defensa en profundidad), y eso se prueba
  inyectando la petición. MFA: parámetro `VENTAS_EXIGIR_MFA` (`defineBoolean`, defecto `true`); la prueba
  HTTP contra el emulador demuestra que por defecto rechaza un token sin segundo factor.

### Reglas de construcción (obligatorias para el constructor)

- Antes de la Tarea 1: `cd app && npm ci`, y **línea base**:
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 1 'cd app && npm run test:unit; npm run test:reglas'`
  (si algo ya falla en la base, anótalo en el commit de la Tarea 1 y no lo arregles: fuera de alcance).
  Si el puerto 8380/9380/5380 está ocupado por otra sesión, espera; **no mates procesos ajenos**.
- TDD por tarea: escribir los tests de la tarea, registrar el rojo con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor <N> --rojo '<comando>'`,
  implementar lo mínimo, registrar el verde con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor <N> '<comando>'`.
  El comando corre en la raíz del worktree (por eso los comandos empiezan con `cd app &&`).
- Commit por tarea con `git commit --only -- <rutas>` (nunca `git add -A`), mensaje en español con forma
  `tipo(ámbito): descripción`, **sin ninguna atribución a IA**.
- Versiones exactas en `package.json` (sin `^`/`~`), verificadas con `npm view <paquete>@<versión> version`
  antes de instalarlas. No inventes versiones. Nunca credenciales, tokens ni `.env` en el repo.
- No toques `escrituraPuesto`, `cupoIncrementado` ni ninguna otra regla fuera de lo que dice la Tarea 4.
  No compactes reglas. No edites tests existentes salvo `cabecerasCsp.test.js` (Tarea 5, lista de
  `connect-src`).
- Ningún log, mensaje de error ni documento de bitácora puede contener nombre, RUT, teléfono, correo,
  dirección, edad o género del comprador.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, la función tiene un único caso de uso (registrar una
  venta) y una sola implementación de cada dependencia; no hay ≥3 variantes de un mismo comportamiento ni
  acoplamiento probado que un patrón GoF resuelva. Se usa solo separación "núcleo puro / capa con efectos"
  y paso de dependencias por parámetro (`crearRegistrarVenta({ db, FieldValue, HttpsError, log, opciones })`)
  para poder probar con el emulador y con peticiones inyectadas. Introducir Strategy
  (https://refactoring.guru/design-patterns/strategy) para "escritor cliente vs servidor" sería prematuro:
  son dos caminos con un `if` en un solo lugar (`modoVenta`), y la regla de conveniencia pide ≥3 casos.

## Re-plan v3 (arquitecto jefe, 6-nov) — aplica a Tareas 2 y 5

1. **Bloqueo Tarea 5 resuelto con la opción A.** Se autoriza editar SOLO `app/tests/unit/appCheckEnterprise.test.js:83` para que la lista de archivos permitidos a llamar `obtenerAppCheck` incluya también `lib/ventaServidorCliente.js`. `ReCaptchaV3Provider` sigue prohibido en todo `src`. Commit dentro del de la Tarea 5.
2. **Sectores mezclados (corrección de seguridad de cobro, Tarea 2):** una venta con puestos de más de un sector se rechaza con `validacion` (nunca se cobra un puesto con la tarifa de otro sector). En `preciosDeVenta` (o en `validarSolicitud`, donde ya se derivan los puestos), antes de calcular: si `new Set(puestos.map(p => p.sector)).size > 1` → `throw new ErrorVenta("validacion", "Una venta solo puede incluir puestos de un mismo sector.")`. Test obligatorio, agregar a `describe("preciosDeVenta")` en `app/functions/tests/unit/nucleo.test.js`:

```js
  it("puestos de sectores distintos en una misma venta → validacion (nunca la tarifa de otro sector)", () => {
    expect(codigoDe(() => preciosDeVenta([der("molino_1"), der("tranque_1")], ficha, FERIA, null))).toBe("validacion");
  });
```

   El panel (Tarea 5), cuando use la función, muestra el mensaje en texto si el servidor responde `validacion`. Commit: `fix(funciones): una venta no mezcla sectores para no cobrar con otra tarifa`. Regenerar la copia de `compartido/` si tocaste `src/lib`.
3. Base de revisión: todo el diff desde `9201592` (Tareas 1-6).

## Tarea 1 — Base pura compartida y copia verificada para las funciones

**Archivos**
- Crear `app/src/lib/grillaPuestos.js` (puro): mover desde `useFirestore.js:121-142` y `:151-160`
  `TOTAL_PUESTOS_MOLINO`, `TOTAL_PUESTOS_TRANQUE`, `generarPuestosMolino`, `generarPuestosTranque`,
  `generarPuestosPorDefecto`, `generarPuestosDesdeSectores` (código idéntico) y agregar:
  - `export function slugSector(nombre)` → `String(nombre).toLowerCase().replace(/\s+/g, "_").replace("sector_", "")`.
  - `export function puestoDeGrilla(sectores, puestoId)` → `{ id, numero, sector, estado: "disponible" }` o
    `null`. Separa por el ÚLTIMO `_`; el sufijo debe ser entero ≥ 1 sin ceros a la izquierda
    (`String(n) === sufijo`); busca el primer sector cuyo `slugSector(nombre) === prefijo` y
    `numero <= Number(totalPuestos)`; sin sectores (`!Array.isArray || length === 0`) usa
    `[{ nombre: "Sector Molino", totalPuestos: 1000 }, { nombre: "Sector Tranque", totalPuestos: 233 }]`.
    Sector sin `nombre` string se salta. `puestoId` no string → `null`.
  - Exportar también `generarPuestosPorDefecto` y `generarPuestosDesdeSectores`.
- Modificar `app/src/hooks/useFirestore.js`: borrar esas definiciones e importar
  `{ generarPuestosPorDefecto, generarPuestosDesdeSectores }` de `../lib/grillaPuestos.js`. Mover
  `estadoCupoDelDia` (`:1868-1891`, con su JSDoc) a `app/src/lib/cupoDiario.js` (exportada, código
  idéntico), agregarla al import existente de `../lib/cupoDiario.js` (`useFirestore.js:99`) y re-exportarla
  con `export { estadoCupoDelDia };` para no romper `tests/unit/cupoLegado.test.js`.
- Modificar `app/src/lib/precioVenta.js`: agregar
  ```js
  /** El precio de la matriz con su motivo: `{ aplica, precio, regla, ... }`. «No aplica» y «sin regla»
   *  devuelven `aplica: false, precio: null`; nunca 0. Misma construcción de argumentos que `precioVenta`. */
  export function resultadoPrecioVenta(puesto, venta, feria) {
    const sector = venta?.sectorVenta || venta?.sector || puesto?.sector;
    const reglas = normalizarReglasPrecios(feria?.precios, feria?.preciosRubros);
    if (reglas.length === 0) return { aplica: false, precio: null, regla: null };
    const resultado = resultadoPrecioDinamicoFeria(
      { ...puesto, sector, rubro: venta?.giro || puesto?.rubro || puesto?.giro },
      reglas,
      { categoriaCliente: venta?.tipoProcedencia },
    );
    return resultado.aplica === true ? resultado : { ...resultado, aplica: false, precio: null };
  }
  ```
  y reescribir `precioVenta` como
  `const r = resultadoPrecioVenta(puesto, venta, feria); return r.aplica === true ? r.precio : 0;`.
- Crear `app/functions/package.json`:
  ```json
  {
    "name": "venta-puestos-funciones",
    "private": true,
    "type": "module",
    "main": "src/index.js",
    "engines": { "node": "22" },
    "scripts": {
      "test:unit": "vitest run tests/unit",
      "test:integracion": "vitest run tests/integracion --no-file-parallelism",
      "copiar-compartido": "node scripts/copiarCompartido.mjs",
      "verificar-compartido": "node scripts/copiarCompartido.mjs --verificar"
    },
    "dependencies": { "firebase-admin": "14.5.0", "firebase-functions": "7.4.0" },
    "devDependencies": { "vitest": "5.0.5" }
  }
  ```
  Verificar antes: `npm view firebase-functions@7.4.0 version`, `npm view firebase-admin@14.5.0 version`,
  `npm view vitest@5.0.5 version`. Generar y versionar `app/functions/package-lock.json` con
  `npm install --prefix app/functions`.
- Crear `app/functions/vitest.config.mjs`:
  `defineConfig({ test: { environment: "node", include: ["tests/**/*.test.js"], testTimeout: 60000, hookTimeout: 60000, fileParallelism: false } })`.
- Crear `app/functions/scripts/copiarCompartido.mjs` con:
  - `export const ENTRADAS = Object.freeze(["topeVenta.js", "ventaForm.js", "fichaRut.js", "precioVenta.js", "agendaPagos.js", "cupoDiario.js", "jornadaDia.js", "comprador.js", "grillaPuestos.js", "estadoPuesto.js", "nombreUsuario.js"]);`
  - `export function cierreCompartido(dirLib)` → array ordenado de nombres de archivo: recorrido en anchura
    desde `ENTRADAS`, leyendo imports/exports estáticos con la regex
    `/(?:^|\n)\s*(?:import|export)\s+(?:[^'";]*?\s+from\s+)?["']([^"']+)["']/g`. Lanza `Error` si un
    especificador no cumple `/^\.\/[A-Za-z0-9_-]+\.js$/`, si el archivo contiene `import(` dinámico
    (`/\bimport\s*\(/`) o el texto `import.meta`.
  - `export function diferenciasCompartido(dirLib, dirCompartido)` → array de strings
    (`falta <f>`, `distinto <f>`, `sobra <f>`) comparando el cierre con los archivos de `dirCompartido` por
    sha256 (`node:crypto`). Directorio inexistente = todo `falta`.
  - `export function copiarCompartido(dirLib, dirCompartido)` → crea el directorio, borra lo que sobra y
    copia cada archivo del cierre byte a byte.
  - Ejecución directa (solo si `import.meta.url === pathToFileURL(process.argv[1]).href`):
    `LIB = ../../src/lib/`, `DEST = ../compartido/` relativos al script; con `--verificar` imprime las
    diferencias y sale con 1 si hay alguna; sin flag, copia y sale con 0.
- Generar `app/functions/compartido/*` con `node app/functions/scripts/copiarCompartido.mjs` (resultado
  esperado: los 11 de `ENTRADAS` + `precioDinamicoFeria.js`, `inscripcion.js`, `inscritos.js`, `csv.js`,
  `personas.js` = 16 archivos). Se versionan.

**Tests (escribir primero)**

`app/tests/unit/grillaPuestos.test.js`
```js
import { describe, it, expect } from "vitest";
import { generarPuestosDesdeSectores, generarPuestosPorDefecto, puestoDeGrilla, slugSector } from "../../src/lib/grillaPuestos.js";

const SECTORES = [
  { nombre: "Sector Molino", totalPuestos: 12 },
  { nombre: "Sector Ñuñoa Sur", totalPuestos: 3 },
  { nombre: "Extra", totalPuestos: 2 },
];

describe("grillaPuestos", () => {
  it("genera los ids de la grilla con el slug del sector", () => {
    const ids = generarPuestosDesdeSectores(SECTORES).map((p) => p.id);
    expect(ids.slice(0, 2)).toEqual(["molino_1", "molino_2"]);
    expect(ids).toContain("ñuñoa_sur_3");
    expect(ids).toContain("extra_2");
    expect(ids).toHaveLength(17);
  });

  it("puestoDeGrilla reconoce exactamente los puestos que genera la grilla", () => {
    for (const p of generarPuestosDesdeSectores(SECTORES)) {
      expect(puestoDeGrilla(SECTORES, p.id)).toEqual({ id: p.id, numero: p.numero, sector: p.sector, estado: "disponible" });
    }
  });

  it("sin sectores usa la grilla por defecto (Molino 1000, Tranque 233)", () => {
    expect(generarPuestosPorDefecto()).toHaveLength(1233);
    expect(puestoDeGrilla([], "molino_1000")).toMatchObject({ numero: 1000, sector: "Sector Molino" });
    expect(puestoDeGrilla(undefined, "tranque_233")).toMatchObject({ numero: 233, sector: "Sector Tranque" });
    expect(puestoDeGrilla([], "tranque_234")).toBeNull();
  });

  it("rechaza ids fuera de la grilla o mal formados", () => {
    for (const id of ["molino_13", "molino_0", "molino_01", "molino_", "_1", "molino", "otro_1", "molino_1.5", null, 7]) {
      expect(puestoDeGrilla(SECTORES, id), String(id)).toBeNull();
    }
  });

  it("slugSector reproduce el id histórico", () => {
    expect(slugSector("Sector Molino")).toBe("molino");
    expect(slugSector("Sector  Tranque Norte")).toBe("tranque_norte");
  });
});
```

`app/tests/unit/precioVentaResultado.test.js`
```js
import { describe, it, expect } from "vitest";
import { precioVenta, resultadoPrecioVenta } from "../../src/lib/precioVenta.js";

const FERIA = {
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 },
    { sector: "Sector Molino", desde: 11, hasta: 20, precio: null },
    { sector: "Sector Molino", desde: 21, hasta: "final", precio: 7000 },
  ],
};
const p = (numero, sector = "Sector Molino") => ({ id: `x_${numero}`, numero, sector, estado: "disponible" });

describe("resultadoPrecioVenta", () => {
  it("aplica: mismo precio que precioVenta", () => {
    expect(resultadoPrecioVenta(p(5), {}, FERIA)).toMatchObject({ aplica: true, precio: 5000 });
    expect(precioVenta(p(5), {}, FERIA)).toBe(5000);
    expect(resultadoPrecioVenta(p(25), {}, FERIA)).toMatchObject({ aplica: true, precio: 7000 });
  });

  it("no aplica (precio null): aplica false y precio null; precioVenta da 0", () => {
    expect(resultadoPrecioVenta(p(15), {}, FERIA)).toMatchObject({ aplica: false, precio: null });
    expect(precioVenta(p(15), {}, FERIA)).toBe(0);
  });

  it("hueco sin regla y feria sin reglas: aplica false, precio null", () => {
    expect(resultadoPrecioVenta(p(3, "Sector Tranque"), {}, FERIA)).toMatchObject({ aplica: false, precio: null });
    expect(resultadoPrecioVenta(p(3), {}, {})).toEqual({ aplica: false, precio: null, regla: null });
  });

  it("sectorVenta de la venta manda sobre el sector del puesto (paridad con armarVenta)", () => {
    expect(resultadoPrecioVenta(p(5, "Sector Tranque"), { sectorVenta: "Sector Molino" }, FERIA).precio).toBe(5000);
  });

  it("ignora montoVenta y precioModificado de la venta: el precio sale solo de la matriz", () => {
    expect(resultadoPrecioVenta(p(5), { montoVenta: 1, precioModificado: 2 }, FERIA).precio).toBe(5000);
  });

  it("paridad exacta con precioVenta en una matriz con procedencia, rubro y prioridad", () => {
    const feria = {
      precios: [
        { sector: "Sector Molino", desde: 1, hasta: 50, residencia: "Local", precio: 3000 },
        { sector: "Sector Molino", desde: 1, hasta: 50, residencia: "Otra Comuna", precio: 6000 },
        { sector: "Sector Molino", desde: 1, hasta: 50, residencia: "Otra Comuna", rubro: "Comida", precio: 9000, prioridad: 1 },
      ],
    };
    for (const venta of [{ tipoProcedencia: "Local" }, { tipoProcedencia: "Otra Comuna" }, { tipoProcedencia: "Otra Comuna", giro: "Comida" }, {}]) {
      for (const numero of [1, 2, 49, 50, 51]) {
        const r = resultadoPrecioVenta(p(numero), venta, feria);
        expect(r.aplica === true ? r.precio : 0).toBe(precioVenta(p(numero), venta, feria));
      }
    }
  });
});
```

`app/tests/unit/cupoDiarioEstado.test.js`
```js
import { describe, it, expect } from "vitest";
import { estadoCupoDelDia } from "../../src/lib/cupoDiario.js";

describe("estadoCupoDelDia (módulo puro)", () => {
  it("sin contador: legado 0 y una clave por puesto", () => {
    expect(estadoCupoDelDia(null, [{ id: "a_1" }, { id: "a_2" }], "v1")).toEqual({ vendidos: 2, legado: 0, puestos: { a_1_v1: true, a_2_v1: true } });
  });
  it("contador legacy sin mapa: el legado es el vendidos previo", () => {
    expect(estadoCupoDelDia({ vendidos: 3 }, [{ id: "a_1" }], "v9")).toEqual({ vendidos: 4, legado: 3, puestos: { a_1_v9: true } });
  });
  it("con mapa: conserva claves y legado", () => {
    expect(estadoCupoDelDia({ vendidos: 2, legado: 1, puestos: { b_1_v0: true } }, [{ id: "a_1" }], "v2"))
      .toEqual({ vendidos: 3, legado: 1, puestos: { b_1_v0: true, a_1_v2: true } });
  });
});
```

`app/tests/unit/compartidoFunciones.test.js`
```js
import { describe, it, expect } from "vitest";
import { readFileSync, readdirSync } from "node:fs";
import { fileURLToPath } from "node:url";
import { cierreCompartido, diferenciasCompartido, ENTRADAS } from "../../functions/scripts/copiarCompartido.mjs";

const LIB = fileURLToPath(new URL("../../src/lib/", import.meta.url));
const COMPARTIDO = fileURLToPath(new URL("../../functions/compartido/", import.meta.url));

describe("código compartido con las funciones", () => {
  it("el cierre de importaciones incluye las entradas y sus dependencias puras", () => {
    const cierre = cierreCompartido(LIB);
    for (const f of ENTRADAS) expect(cierre).toContain(f);
    for (const f of ["precioDinamicoFeria.js", "inscripcion.js", "inscritos.js", "csv.js", "personas.js"]) expect(cierre).toContain(f);
    expect(cierre).toHaveLength(16);
  });

  it("la copia de functions/compartido es byte a byte igual a src/lib (sha256)", () => {
    expect(diferenciasCompartido(LIB, COMPARTIDO)).toEqual([]);
  });

  it("functions/compartido no tiene archivos ajenos al cierre", () => {
    expect(readdirSync(COMPARTIDO).sort()).toEqual([...cierreCompartido(LIB)].sort());
  });

  it("ningún archivo compartido importa Firebase o React ni usa import.meta", () => {
    for (const f of cierreCompartido(LIB)) {
      const fuente = readFileSync(`${LIB}${f}`, "utf8");
      expect(fuente, f).not.toMatch(/from\s+["'](firebase|react)/);
      expect(fuente, f).not.toContain("import.meta");
    }
  });
});
```

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 1 --rojo 'cd app && npx vitest run tests/unit/grillaPuestos.test.js tests/unit/precioVentaResultado.test.js tests/unit/cupoDiarioEstado.test.js tests/unit/compartidoFunciones.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 1 'cd app && npx vitest run tests/unit/grillaPuestos.test.js tests/unit/precioVentaResultado.test.js tests/unit/cupoDiarioEstado.test.js tests/unit/compartidoFunciones.test.js tests/unit/cupoLegado.test.js tests/unit/precioVenta.test.js tests/unit/precioPuesto.test.js && node functions/scripts/copiarCompartido.mjs --verificar && npm run test:unit'
```
Salida esperada: los 4 archivos nuevos en verde (19 tests), `cupoLegado`/`precioVenta`/`precioPuesto` en
verde, `--verificar` sin diferencias (exit 0) y `test:unit` sin fallos nuevos respecto de la línea base.

**Criterios de aceptación**
- `useFirestore.js` ya no define la grilla ni `estadoCupoDelDia`; los importa (y re-exporta
  `estadoCupoDelDia`). Comportamiento del panel idéntico.
- `precioVenta` mantiene su contrato (0 cuando no aplica); `resultadoPrecioVenta` nunca da 0.
- 16 archivos en `app/functions/compartido/`, idénticos a `src/lib`.
- Commit: `refactor(venta): extrae grilla, cupo y precio puros y copia verificada para funciones`
  con `git commit --only -- app/src/lib/grillaPuestos.js app/src/lib/cupoDiario.js app/src/lib/precioVenta.js app/src/hooks/useFirestore.js app/functions/package.json app/functions/package-lock.json app/functions/vitest.config.mjs app/functions/scripts/copiarCompartido.mjs app/functions/compartido app/tests/unit/grillaPuestos.test.js app/tests/unit/precioVentaResultado.test.js app/tests/unit/cupoDiarioEstado.test.js app/tests/unit/compartidoFunciones.test.js`.

## Tarea 2 — Núcleo puro de la venta (`app/functions/src/venta/nucleo.js`)

Sin imports de Firebase. Solo `node:crypto` y `../../compartido/*.js`. Exporta exactamente:

| Export | Contrato |
|---|---|
| `class ErrorVenta extends Error` | `constructor(codigo, mensaje = MENSAJES[codigo])`; `name = "ErrorVenta"`; propiedad `codigo` (NO `code`). |
| `ESTADO_HTTP` | `Object.freeze({ no_autorizado: "unauthenticated", sin_permiso: "permission-denied", puesto_ocupado: "aborted", cupo_agotado: "aborted", idempotencia_conflicto: "aborted", configuracion_desactualizada: "aborted", validacion: "invalid-argument", feria_inactiva: "failed-precondition", jornada_cerrada: "failed-precondition", sin_precio: "failed-precondition", servicio: "unavailable" })` |
| `MENSAJES` | Texto en español por código, sin datos personales. `servicio`: "El servicio de ventas no está disponible. Intenta de nuevo en unos minutos." `idempotencia_conflicto`: "Este intento de venta ya se usó con otros datos. Cierra el formulario y vuelve a intentarlo." `configuracion_desactualizada`: "Las tarifas de la feria cambiaron. Recarga la página para ver el precio vigente." `sin_permiso`: "No tienes permiso para vender en esta feria." `jornada_cerrada`: `MENSAJE_JORNADA_CERRADA` de `jornadaDia.js`. |
| `validarSolicitud(data)` | Objeto plano con claves EXACTAS `feriaId`, `idempotencyKey`, `puestos`, `comprador` (cualquier otra → `validacion`). `feriaId` `/^[A-Za-z0-9_-]{1,128}$/`. `idempotencyKey` `/^[A-Za-z0-9_-]{16,128}$/`. `puestos`: array 1..10; cada uno con claves ⊆ `{id, esExtra, precioEsperado}`, `id` `/^[^/]{1,80}_[1-9][0-9]{0,3}$/` (misma forma que `idDeGrilla` de las reglas), `esExtra` booleano obligatorio, `precioEsperado` ausente o entero > 0; ids únicos; `evaluarTopeDeVenta` (extras ≤ 5). `comprador`: objeto con claves ⊆ `nombrePersona, rut, telefono, email, edad, genero, giro, tipoProcedencia, direccion, comunaOrigen`. Devuelve `{ feriaId, idempotencyKey, puestos: [{ id, esExtra, precioEsperado: n|null }], comprador }`. El mensaje de `validacion` puede nombrar el campo, nunca su valor. |
| `verificarSesion(request, { exigirMfa, exigirAppCheck })` | Sin `request.auth.uid` → `no_autorizado` "Inicia sesión para vender."; `exigirAppCheck && !request.app` → `no_autorizado` "La aplicación no pudo verificarse. Recarga la página."; `exigirMfa && !request.auth.token?.firebase?.sign_in_second_factor` → `no_autorizado` "Se requiere verificación en dos pasos para vender.". Devuelve `{ uid, email: token.email ?? null }`. |
| `verificarPerfil(perfil, feria, feriaId)` | Mismo criterio que `operaFeria`+`mismoMunicipio` (`firestore.rules:70-84,140-147`): perfil null → `sin_permiso`; `activo` = `"activo" in perfil ? perfil.activo === true : true`; rol ∈ `devs, admin, vendedor`; feria null → `sin_permiso`; vendedor con `feriaId` en `feriasAsignadas`; tenant: `mf = "municipioId" in feria ? feria.municipioId : ("tenantId" in feria ? feria.tenantId : "")`; pasa si `mf === ""` o rol `devs` o `perfil.municipioId === mf` (con la clave presente) o `perfil.tenantId === mf` (con la clave presente). |
| `verificarFeriaAbierta(feria)` | `evaluarFeriaAbiertaALaVenta(feria)`; no permitido → `feria_inactiva` con su `mensaje`. |
| `fechaJornadaServidor(dia, ahoraMs)` | `jornadaVigente(dia, ahoraMs, 0)`; además la fecha debe ser igual a `new Date(ahoraMs - 3h).toISOString().slice(0,10)` o a la de `-4h` (mismo criterio que `esDiaDelServidor`). Si no, `null`. |
| `idOperacion(uid, clave)` | `sha256(uid + ":" + clave)` hex. |
| `hashSolicitud(solicitud)` | sha256 hex del JSON canónico (claves ordenadas recursivamente; arrays en su orden) de `{ feriaId, puestos, comprador }` (sin `idempotencyKey`). |
| `derivarPuesto(solicitado, feria, docPuesto)` | Normal: `puestoDeGrilla(feria.sectores, id)` o `validacion`; `docPuesto?.estado === "vendido"` → `puesto_ocupado` "El puesto N ya está vendido.". Extra: `docPuesto` debe existir con `esExtra === true`, `numero` entero y `id` terminando en `_${numero}` (si no → `validacion`); `estado === "vendido"` → `puesto_ocupado`. Devuelve `{ id, numero, sector, esExtra, coleccion: "puestos"|"puestos_extra", paraPrecio }` donde `paraPrecio` es el objeto de la grilla o `puestoExtraDesdeDoc(id, docPuesto)`. |
| `reservaAjenaVigente(reserva, uid, ahoraMs)` | `false` si no hay reserva o `reserva.uid === uid`; si `expira` no se puede leer (ni `toMillis` ni número) → `true` (falla cerrado); si no, `expira > ahoraMs`. |
| `verificarCupo(feria, cupoPrevio, solicitados)` | `evaluarCupo({ limite: feria.limiteDiario ?? null, vendidosHoy: cupoPrevio?.vendidos ?? 0, solicitados })`; no permitido → `cupo_agotado` con su `mensaje`. |
| `validarComprador(comprador, feria)` | Reutiliza `validarFichaVenta` de `ventaForm.js` con `edad` convertida a texto solo si es `number` (`{ ...comprador, edad: typeof edad === "number" ? String(edad) : edad }`) y opciones `{ tieneRubros: rubros.length > 0, rubros: feria.rubros ?? [], tiposProcedencia: feria.tiposProcedencia ?? [] }`; además `genero` ≤ 30. Error → `validacion` (sin valores). Devuelve `{ ficha: doc, rutId: validarRutVenta(doc.rut).rutId }`. |
| `preciosDeVenta(puestos, ficha, feria, tarifas)` | Para cada puesto: `resultadoPrecioVenta(p.paraPrecio, { giro: ficha.giro, tipoProcedencia: ficha.tipoProcedencia, sectorVenta: puestos[0].sector }, feria)`. `aplica !== true` o precio no entero > 0 → `sin_precio` (`mensajeSinPrecio([numeros])`). Si `tarifas?.montoMaximoVenta` es entero > 0 y el precio lo supera → `sin_precio`. Luego, si `p.precioEsperado != null && p.precioEsperado !== precio` → `configuracion_desactualizada`. Devuelve `number[]`. |
| `ventaBase({ ficha, rutId, perfil, email, sectorVenta, fechaVenta })` | `{ ...ficha, rutId, usuarioVenta: perfil.nombre || email || "Usuario desconocido", fechaVenta, sectorVenta, pagado: false }` (misma forma que `ventaData` del panel, `GestionPuestos.jsx:521-528` + `pagado:false` de `:2350`). |
| `documentosPuesto({ puesto, ventaBase, montoVenta, cupoFecha, vendedorUid, ventaId, agendaPagos, borrar })` | Réplica de `escribirVenta` (`useFirestore.js:1893-1945`): venta = `{ ...ventaBase, cupoFecha, vendedorUid, ventaId, ...(bloque ? { bloquePagoId, fechaPagoProgramada } : {}), montoVenta }` con `bloque = agendaParaPuesto(agendaPagos, puesto)`; `separarComprador`; `datosPuesto = { estado: "vendido", venta, numero, sector }` + (`esExtra:true, fila:0, columna:0` si extra) + `borrar` en `operacionId, operacionTipo, operacionPor, operacionEn, autorizacionId`; en `venta`, `borrar` en cada clave AUSENTE de la lista de `useFirestore.js:1926-1930`. Devuelve `{ datosPuesto, compradorId: idComprador(coleccion, id), comprador: (vacío ? null : comprador) }`. |
| `documentoCupo(cupoPrevio, puestos, ventaId, marca)` | `{ ...estadoCupoDelDia(cupoPrevio, puestos, ventaId), puesto: puestos[0].id, dia: marca, actualizado: marca }` (orden de claves irrelevante). |
| `documentoHistorial({ perfil, uid, email, feriaId, feria, puestos, montoTotal, marca })` | `{ tipo: "venta_registrada", descripcion: "Venta de N puesto(s) (#a, #b)", usuarioEmail: email, usuarioNombre: nombreUsuarioSeguro(perfil.nombre, email), usuarioUid: uid, timestamp: marca, detalles: { feriaId, feriaNombre (solo si es string), puestoNumero: puestos[0].numero, sector: puestos[0].sector, montoVenta: montoTotal, operacion: "venta_servidor" } }`. Claves de `detalles` ⊆ lista de `detalleHistorialValido` (`firestore.rules:1542`). |
| `respuestaVenta({ ventaId, cupoFecha, vendidosHoy, puestos, montos, agendaPagos })` | `{ ok: true, ventaId, cupoFecha, vendidosHoy, montoTotal, puestos: [{ id, numero, sector, montoVenta, bloquePagoId: b?.id ?? null, fechaPagoProgramada: b?.fecha ?? null }] }`. |
| `aHttpsError(error, HttpsError)` | `ErrorVenta` → `new HttpsError(ESTADO_HTTP[codigo], error.message, { codigo })`; cualquier otro → `new HttpsError("unavailable", MENSAJES.servicio, { codigo: "servicio" })` (sin filtrar el mensaje original). |

**Test (escribir primero)** — `app/functions/tests/unit/nucleo.test.js`
```js
import { describe, it, expect } from "vitest";
import {
  ErrorVenta, ESTADO_HTTP, validarSolicitud, verificarSesion, verificarPerfil, verificarFeriaAbierta, verificarCupo,
  idOperacion, hashSolicitud, fechaJornadaServidor, derivarPuesto, reservaAjenaVigente, validarComprador,
  preciosDeVenta, ventaBase, documentosPuesto, documentoCupo, documentoHistorial, respuestaVenta, aHttpsError,
} from "../../src/venta/nucleo.js";
import { resultadoPrecioVenta } from "../../compartido/precioVenta.js";

const BORRAR = Symbol("borrar");
const MARCA = Symbol("marca");
const ts = (ms) => ({ toMillis: () => ms });
const FERIA = {
  nombre: "Feria sintética", activa: true, limiteDiario: 10,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 20 }, { nombre: "Sector Tranque", totalPuestos: 5 }],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 },
    { sector: "Sector Molino", desde: 11, hasta: 20, precio: null },
    { sector: "Sector Molino", desde: 21, hasta: "final", precio: 7000 },
  ],
  agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 1, puestos: ["Sector Molino:3"] }],
};
const COMPRADOR = {
  nombrePersona: "Persona Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678",
  email: "persona@prueba.invalid", edad: 34, genero: "Femenino", giro: "Bazar",
};
const SOLICITUD = { feriaId: "f1", idempotencyKey: "clave-0000000000000001", puestos: [{ id: "molino_1", esExtra: false }], comprador: COMPRADOR };
const PII = ["Persona Sintética", "12.345.678-5", "123456785", "+56 9 1234 5678", "persona@prueba.invalid"];
const codigoDe = (fn) => {
  try { fn(); return "ok"; } catch (e) { expect(e).toBeInstanceOf(ErrorVenta); return e.codigo; }
};

describe("validarSolicitud", () => {
  it("acepta la solicitud mínima", () => {
    expect(validarSolicitud(SOLICITUD)).toMatchObject({ feriaId: "f1", puestos: [{ id: "molino_1", esExtra: false, precioEsperado: null }] });
  });
  it("rechaza claves desconocidas: el cliente nunca aporta monto ni derivados", () => {
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, montoVenta: 1 }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: [{ id: "molino_1", esExtra: false, montoVenta: 1 }] }))).toBe("validacion");
    for (const k of ["montoVenta", "ventaId", "vendedorUid", "cupoFecha", "bloquePagoId", "fechaPagoProgramada", "pagado", "rutId", "precioModificado"]) {
      expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, comprador: { ...COMPRADOR, [k]: "x" } })), k).toBe("validacion");
    }
  });
  it("idempotencyKey de 16 a 128 caracteres seguros", () => {
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, idempotencyKey: "corta" }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, idempotencyKey: "a".repeat(129) }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, idempotencyKey: "con espacio 0000000" }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, idempotencyKey: "a".repeat(16) }))).toBe("ok");
  });
  it("entre 1 y 10 puestos, sin repetir; con extras hasta 5", () => {
    const p = (n, esExtra = false) => ({ id: `molino_${n}`, esExtra });
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: [] }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: Array.from({ length: 11 }, (_, i) => p(i + 1)) }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: Array.from({ length: 10 }, (_, i) => p(i + 1)) }))).toBe("ok");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: [p(1), p(1)] }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: Array.from({ length: 6 }, (_, i) => p(i + 1, i === 0)) }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: [{ id: "molino_1" }] }))).toBe("validacion");
  });
  it("precioEsperado opcional, entero positivo", () => {
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: [{ id: "molino_1", esExtra: false, precioEsperado: 0 }] }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: [{ id: "molino_1", esExtra: false, precioEsperado: 10.5 }] }))).toBe("validacion");
    expect(validarSolicitud({ ...SOLICITUD, puestos: [{ id: "molino_1", esExtra: false, precioEsperado: 5000 }] }).puestos[0].precioEsperado).toBe(5000);
  });
  it("ids con forma de grilla y feriaId seguro", () => {
    for (const id of ["../x_1", "molino", "molino_0", "a/b_1", ""]) {
      expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, puestos: [{ id, esExtra: false }] })), id).toBe("validacion");
    }
    expect(codigoDe(() => validarSolicitud({ ...SOLICITUD, feriaId: "f/1" }))).toBe("validacion");
    expect(codigoDe(() => validarSolicitud(null))).toBe("validacion");
  });
  it("el mensaje de validación no repite datos personales", () => {
    try { validarSolicitud({ ...SOLICITUD, comprador: { ...COMPRADOR, rutId: "123456785" } }); } catch (e) {
      for (const pii of PII) expect(e.message).not.toContain(pii);
    }
  });
});

describe("verificarSesion", () => {
  const req = ({ auth = { uid: "u1", token: { email: "u1@prueba.invalid", firebase: { sign_in_second_factor: "phone" } } }, app = { appId: "x" } } = {}) => ({ auth, app, data: {} });
  const OP = { exigirMfa: true, exigirAppCheck: true };
  it("sin sesión → no_autorizado", () => {
    expect(codigoDe(() => verificarSesion(req({ auth: null }), OP))).toBe("no_autorizado");
  });
  it("sin App Check cuando se exige → no_autorizado", () => {
    expect(codigoDe(() => verificarSesion(req({ app: null }), OP))).toBe("no_autorizado");
    expect(verificarSesion(req({ app: null }), { ...OP, exigirAppCheck: false }).uid).toBe("u1");
  });
  it("sin segundo factor → no_autorizado; con VENTAS_EXIGIR_MFA=false pasa", () => {
    const sinMfa = req({ auth: { uid: "u1", token: { firebase: {} } } });
    expect(codigoDe(() => verificarSesion(sinMfa, OP))).toBe("no_autorizado");
    expect(verificarSesion(sinMfa, { ...OP, exigirMfa: false }).uid).toBe("u1");
  });
  it("con todo, devuelve uid y correo del token", () => {
    expect(verificarSesion(req(), OP)).toEqual({ uid: "u1", email: "u1@prueba.invalid" });
  });
});

describe("verificarPerfil", () => {
  const vend = { rol: "vendedor", activo: true, feriasAsignadas: ["f1"], email: "v@prueba.invalid", nombre: "V" };
  it("vendedor con la feria asignada pasa; sin ella → sin_permiso", () => {
    expect(codigoDe(() => verificarPerfil(vend, FERIA, "f1"))).toBe("ok");
    expect(codigoDe(() => verificarPerfil(vend, FERIA, "f2"))).toBe("sin_permiso");
  });
  it("perfil inexistente, inactivo, activo null o rol no permitido → sin_permiso", () => {
    expect(codigoDe(() => verificarPerfil(null, FERIA, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarPerfil({ ...vend, activo: false }, FERIA, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarPerfil({ ...vend, activo: null }, FERIA, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarPerfil({ ...vend, rol: "alcalde" }, FERIA, "f1"))).toBe("sin_permiso");
  });
  it("activo ausente cuenta como activo (igual que las reglas)", () => {
    const sinActivo = { rol: "vendedor", feriasAsignadas: ["f1"] };
    expect(codigoDe(() => verificarPerfil(sinActivo, FERIA, "f1"))).toBe("ok");
  });
  it("feria inexistente → sin_permiso", () => {
    expect(codigoDe(() => verificarPerfil(vend, null, "f1"))).toBe("sin_permiso");
  });
  it("tenant: distinto → sin_permiso; igual, devs o feria sin tenant → pasa", () => {
    const feriaTenant = { ...FERIA, municipioId: "graneros" };
    expect(codigoDe(() => verificarPerfil({ rol: "admin", municipioId: "rancagua" }, feriaTenant, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarPerfil({ rol: "admin" }, feriaTenant, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarPerfil({ rol: "admin", municipioId: "graneros" }, feriaTenant, "f1"))).toBe("ok");
    expect(codigoDe(() => verificarPerfil({ rol: "admin", tenantId: "graneros" }, { ...FERIA, tenantId: "graneros" }, "f1"))).toBe("ok");
    expect(codigoDe(() => verificarPerfil({ rol: "devs" }, feriaTenant, "f1"))).toBe("ok");
    expect(codigoDe(() => verificarPerfil({ rol: "admin", municipioId: "rancagua" }, FERIA, "f1"))).toBe("ok");
  });
});

describe("feria y cupo", () => {
  it("feria inactiva o sin activa:true → feria_inactiva", () => {
    expect(codigoDe(() => verificarFeriaAbierta({ ...FERIA, activa: false }))).toBe("feria_inactiva");
    expect(codigoDe(() => verificarFeriaAbierta({ ...FERIA, activa: "true" }))).toBe("feria_inactiva");
    expect(codigoDe(() => verificarFeriaAbierta(FERIA))).toBe("ok");
  });
  it("cupo: agotado → cupo_agotado; sin límite siempre pasa", () => {
    expect(codigoDe(() => verificarCupo(FERIA, { vendidos: 10 }, 1))).toBe("cupo_agotado");
    expect(codigoDe(() => verificarCupo(FERIA, { vendidos: 9 }, 2))).toBe("cupo_agotado");
    expect(codigoDe(() => verificarCupo(FERIA, { vendidos: 9 }, 1))).toBe("ok");
    expect(codigoDe(() => verificarCupo({ ...FERIA, limiteDiario: 0 }, { vendidos: 999 }, 10))).toBe("ok");
  });
});

describe("idempotencia", () => {
  it("idOperacion es sha256 hex de uid:clave y no contiene la clave", () => {
    const id = idOperacion("u1", "clave-0000000000000001");
    expect(id).toMatch(/^[0-9a-f]{64}$/);
    expect(id).not.toContain("clave");
    expect(idOperacion("u2", "clave-0000000000000001")).not.toBe(id);
  });
  it("hashSolicitud no depende del orden de las claves y sí del contenido", () => {
    const s = validarSolicitud(SOLICITUD);
    const reordenada = validarSolicitud({
      comprador: Object.fromEntries(Object.entries(COMPRADOR).reverse()),
      puestos: SOLICITUD.puestos, idempotencyKey: SOLICITUD.idempotencyKey, feriaId: "f1",
    });
    expect(hashSolicitud(reordenada)).toBe(hashSolicitud(s));
    expect(hashSolicitud(validarSolicitud({ ...SOLICITUD, puestos: [{ id: "molino_2", esExtra: false }] }))).not.toBe(hashSolicitud(s));
    expect(hashSolicitud(validarSolicitud({ ...SOLICITUD, comprador: { ...COMPRADOR, edad: 35 } }))).not.toBe(hashSolicitud(s));
  });
  it("la clave de idempotencia no entra al hash del cuerpo", () => {
    expect(hashSolicitud(validarSolicitud({ ...SOLICITUD, idempotencyKey: "otra-clave-00000000" }))).toBe(hashSolicitud(validarSolicitud(SOLICITUD)));
  });
});

describe("fechaJornadaServidor", () => {
  const desde = Date.UTC(2026, 10, 10, 4);
  const hasta = Date.UTC(2026, 10, 11, 3);
  const dia = { fecha: "2026-11-10", desde: ts(desde), hasta: ts(hasta) };
  it("dentro de la ventana devuelve la fecha de la jornada", () => {
    expect(fechaJornadaServidor(dia, Date.UTC(2026, 10, 10, 15))).toBe("2026-11-10");
  });
  it("fuera de la ventana, sin documento o con otra fecha → null", () => {
    expect(fechaJornadaServidor(dia, desde - 1)).toBeNull();
    expect(fechaJornadaServidor(dia, hasta)).toBeNull();
    expect(fechaJornadaServidor(null, Date.UTC(2026, 10, 10, 15))).toBeNull();
    expect(fechaJornadaServidor({ ...dia, fecha: "2026-11-09" }, Date.UTC(2026, 10, 10, 15))).toBeNull();
  });
});

describe("derivarPuesto", () => {
  it("puesto de grilla: número y sector salen de la feria, no del cliente", () => {
    expect(derivarPuesto({ id: "molino_7", esExtra: false }, FERIA, null))
      .toMatchObject({ id: "molino_7", numero: 7, sector: "Sector Molino", esExtra: false, coleccion: "puestos" });
  });
  it("id fuera de la grilla → validacion", () => {
    expect(codigoDe(() => derivarPuesto({ id: "molino_21", esExtra: false }, FERIA, null))).toBe("validacion");
  });
  it("ya vendido → puesto_ocupado; anulado se puede revender", () => {
    expect(codigoDe(() => derivarPuesto({ id: "molino_7", esExtra: false }, FERIA, { estado: "vendido" }))).toBe("puesto_ocupado");
    expect(codigoDe(() => derivarPuesto({ id: "molino_7", esExtra: false }, FERIA, { estado: "anulado", numero: 7, sector: "Sector Molino" }))).toBe("ok");
  });
  it("extra: debe existir con esExtra; número y sector del documento", () => {
    const base = { numero: 21, sector: "Sector Molino", estado: "disponible", esExtra: true };
    expect(codigoDe(() => derivarPuesto({ id: "molino_21", esExtra: true }, FERIA, null))).toBe("validacion");
    expect(codigoDe(() => derivarPuesto({ id: "molino_21", esExtra: true }, FERIA, { ...base, esExtra: undefined }))).toBe("validacion");
    expect(derivarPuesto({ id: "molino_21", esExtra: true }, FERIA, base))
      .toMatchObject({ id: "molino_21", numero: 21, sector: "Sector Molino", esExtra: true, coleccion: "puestos_extra" });
    expect(codigoDe(() => derivarPuesto({ id: "molino_21", esExtra: true }, FERIA, { ...base, numero: 22 }))).toBe("validacion");
    expect(codigoDe(() => derivarPuesto({ id: "molino_21", esExtra: true }, FERIA, { ...base, estado: "vendido" }))).toBe("puesto_ocupado");
  });
});

describe("reservaAjenaVigente", () => {
  const ahora = Date.UTC(2026, 10, 10, 15);
  it("sin reserva o propia: no bloquea", () => {
    expect(reservaAjenaVigente(null, "u1", ahora)).toBe(false);
    expect(reservaAjenaVigente({ uid: "u1", expira: ts(ahora + 60000) }, "u1", ahora)).toBe(false);
  });
  it("ajena vigente bloquea; ajena vencida no", () => {
    expect(reservaAjenaVigente({ uid: "u2", expira: ts(ahora + 60000) }, "u1", ahora)).toBe(true);
    expect(reservaAjenaVigente({ uid: "u2", expira: ts(ahora - 1) }, "u1", ahora)).toBe(false);
  });
  it("ajena con expira ilegible: bloquea (falla cerrado)", () => {
    expect(reservaAjenaVigente({ uid: "u2", expira: "mañana" }, "u1", ahora)).toBe(true);
  });
});

describe("validarComprador", () => {
  it("normaliza con las reglas del formulario y deriva rutId", () => {
    const { ficha, rutId } = validarComprador(COMPRADOR, FERIA);
    expect(rutId).toBe("123456785");
    expect(ficha).toMatchObject({ nombrePersona: "Persona Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678", edad: 34, genero: "Femenino", giro: "Bazar", email: "persona@prueba.invalid" });
  });
  it("RUT con DV malo, teléfono inválido, edad fuera de rango, género largo o nombre no texto → validacion", () => {
    for (const cambio of [{ rut: "12.345.678-9" }, { telefono: "123" }, { edad: 0 }, { edad: 121 }, { edad: "34a" }, { genero: "x".repeat(31) }, { nombrePersona: "ab" }, { nombrePersona: { $gt: "" } }]) {
      expect(codigoDe(() => validarComprador({ ...COMPRADOR, ...cambio }, FERIA)), JSON.stringify(cambio)).toBe("validacion");
    }
  });
  it("feria con rubros: giro y procedencia del catálogo", () => {
    const feria = { ...FERIA, rubros: ["Bazar"], tiposProcedencia: ["Local", "Otra Comuna"] };
    expect(codigoDe(() => validarComprador({ ...COMPRADOR, giro: "Armas", tipoProcedencia: "Local", direccion: "Calle 1" }, feria))).toBe("validacion");
    expect(codigoDe(() => validarComprador({ ...COMPRADOR, tipoProcedencia: "Marte" }, feria))).toBe("validacion");
    expect(validarComprador({ ...COMPRADOR, tipoProcedencia: "Local", direccion: "Calle 1" }, feria).ficha.direccion).toBe("Calle 1");
  });
});

describe("preciosDeVenta", () => {
  const der = (id) => ({ ...derivarPuesto({ id, esExtra: false }, FERIA, null), precioEsperado: null });
  const ficha = validarComprador(COMPRADOR, FERIA).ficha;
  it("el monto es el del resolver compartido", () => {
    expect(preciosDeVenta([der("molino_1"), der("molino_9")], ficha, FERIA, null)).toEqual([5000, 5000]);
    expect(resultadoPrecioVenta(der("molino_1").paraPrecio, { giro: "Bazar", sectorVenta: "Sector Molino" }, FERIA).precio).toBe(5000);
  });
  it("«no aplica» (precio null) y hueco sin regla → sin_precio, nunca 0", () => {
    expect(codigoDe(() => preciosDeVenta([der("molino_15")], ficha, FERIA, null))).toBe("sin_precio");
    expect(codigoDe(() => preciosDeVenta([der("tranque_2")], ficha, FERIA, null))).toBe("sin_precio");
  });
  it("precioEsperado distinto → configuracion_desactualizada; igual → pasa", () => {
    expect(codigoDe(() => preciosDeVenta([{ ...der("molino_1"), precioEsperado: 4000 }], ficha, FERIA, null))).toBe("configuracion_desactualizada");
    expect(preciosDeVenta([{ ...der("molino_1"), precioEsperado: 5000 }], ficha, FERIA, null)).toEqual([5000]);
  });
  it("respeta configuracion/tarifas.montoMaximoVenta", () => {
    expect(codigoDe(() => preciosDeVenta([der("molino_1")], ficha, FERIA, { montoMaximoVenta: 4999 }))).toBe("sin_precio");
    expect(preciosDeVenta([der("molino_1")], ficha, FERIA, { montoMaximoVenta: 5000 })).toEqual([5000]);
  });
  it("el sector de precio es el del primer puesto (paridad con armarVenta del panel)", () => {
    expect(preciosDeVenta([der("molino_1"), der("tranque_2")], ficha, FERIA, null)).toEqual([5000, 5000]);
  });
});

describe("documentosPuesto (misma forma que escribirVenta)", () => {
  const { ficha, rutId } = validarComprador(COMPRADOR, FERIA);
  const base = ventaBase({ ficha, rutId, perfil: { nombre: "Vendedora Uno" }, email: "v@prueba.invalid", sectorVenta: "Sector Molino", fechaVenta: "2026-11-10T15:00:00.000Z" });
  const puesto = derivarPuesto({ id: "molino_3", esExtra: false }, FERIA, null);
  const docs = documentosPuesto({ puesto, ventaBase: base, montoVenta: 5000, cupoFecha: "2026-11-10", vendedorUid: "vend", ventaId: "v123", agendaPagos: FERIA.agendaPagos, borrar: BORRAR });
  it("la venta no lleva PII, sí rutParcial y los derivados del servidor", () => {
    expect(docs.datosPuesto.venta).toMatchObject({
      nombrePersona: "Persona Sintética", montoVenta: 5000, pagado: false, cupoFecha: "2026-11-10", vendedorUid: "vend",
      ventaId: "v123", rutParcial: "12.345.***-5", bloquePagoId: "b1", fechaPagoProgramada: "2026-12-08",
      usuarioVenta: "Vendedora Uno", sectorVenta: "Sector Molino", giro: "Bazar", fechaVenta: "2026-11-10T15:00:00.000Z",
    });
    for (const k of ["rut", "rutId", "telefono", "email", "edad", "genero", "direccion", "comunaOrigen"]) {
      expect(docs.datosPuesto.venta[k], k).toBe(BORRAR);
    }
  });
  it("una reventa no hereda gestión ni operación anterior", () => {
    for (const k of ["precioModificado", "fechaPago", "informeSocial", "justificacion", "ventaRetirada", "justificacionRetiro", "fechaRetiro"]) {
      expect(docs.datosPuesto.venta[k], k).toBe(BORRAR);
    }
    for (const k of ["operacionId", "operacionTipo", "operacionPor", "operacionEn", "autorizacionId"]) expect(docs.datosPuesto[k], k).toBe(BORRAR);
    expect(docs.datosPuesto).toMatchObject({ estado: "vendido", numero: 3, sector: "Sector Molino" });
  });
  it("el comprador va a compradores/puestos_<id> con la PII", () => {
    expect(docs.compradorId).toBe("puestos_molino_3");
    expect(docs.comprador).toEqual({ rut: "12.345.678-5", rutId: "123456785", telefono: "+56 9 1234 5678", email: "persona@prueba.invalid", edad: 34, genero: "Femenino" });
  });
  it("puesto extra: esExtra, fila 0, columna 0 y comprador puestos_extra_<id>", () => {
    const extra = derivarPuesto({ id: "molino_21", esExtra: true }, FERIA, { numero: 21, sector: "Sector Molino", estado: "disponible", esExtra: true });
    const d = documentosPuesto({ puesto: extra, ventaBase: base, montoVenta: 7000, cupoFecha: "2026-11-10", vendedorUid: "vend", ventaId: "v123", agendaPagos: [], borrar: BORRAR });
    expect(d.datosPuesto).toMatchObject({ esExtra: true, fila: 0, columna: 0, numero: 21 });
    expect(d.compradorId).toBe("puestos_extra_molino_21");
    expect(d.datosPuesto.venta.bloquePagoId).toBeUndefined();
  });
});

describe("cupo, bitácora y respuesta", () => {
  it("cupo: incremento exacto con claves puestoId_ventaId y marca del servidor", () => {
    const c = documentoCupo({ vendidos: 2, legado: 0, puestos: { x_1_v0: true, x_2_v0: true } }, [{ id: "molino_1" }, { id: "molino_2" }], "v9", MARCA);
    expect(c).toEqual({ vendidos: 4, legado: 0, puestos: { x_1_v0: true, x_2_v0: true, molino_1_v9: true, molino_2_v9: true }, puesto: "molino_1", dia: MARCA, actualizado: MARCA });
  });
  it("historial venta_registrada sin PII del comprador", () => {
    const h = documentoHistorial({ perfil: { nombre: "Vendedora Uno" }, uid: "vend", email: "v@prueba.invalid", feriaId: "f1", feria: FERIA, puestos: [{ numero: 1, sector: "Sector Molino" }, { numero: 2, sector: "Sector Molino" }], montoTotal: 10000, marca: MARCA });
    expect(h).toEqual({
      tipo: "venta_registrada", descripcion: "Venta de 2 puestos (#1, #2)", usuarioEmail: "v@prueba.invalid", usuarioNombre: "Vendedora Uno",
      usuarioUid: "vend", timestamp: MARCA,
      detalles: { feriaId: "f1", feriaNombre: "Feria sintética", puestoNumero: 1, sector: "Sector Molino", montoVenta: 10000, operacion: "venta_servidor" },
    });
    const texto = JSON.stringify(h);
    for (const pii of PII) expect(texto).not.toContain(pii);
  });
  it("respuesta sin PII, con agenda por puesto y total", () => {
    const puestos = [derivarPuesto({ id: "molino_3", esExtra: false }, FERIA, null), derivarPuesto({ id: "molino_4", esExtra: false }, FERIA, null)];
    expect(respuestaVenta({ ventaId: "v1", cupoFecha: "2026-11-10", vendidosHoy: 2, puestos, montos: [5000, 5000], agendaPagos: FERIA.agendaPagos })).toEqual({
      ok: true, ventaId: "v1", cupoFecha: "2026-11-10", vendidosHoy: 2, montoTotal: 10000,
      puestos: [
        { id: "molino_3", numero: 3, sector: "Sector Molino", montoVenta: 5000, bloquePagoId: "b1", fechaPagoProgramada: "2026-12-08" },
        { id: "molino_4", numero: 4, sector: "Sector Molino", montoVenta: 5000, bloquePagoId: null, fechaPagoProgramada: null },
      ],
    });
  });
});

describe("aHttpsError", () => {
  class FakeHttpsError extends Error {
    constructor(code, message, details) { super(message); this.code = code; this.details = details; }
  }
  it("traduce cada código del contrato a su estado y deja details.codigo", () => {
    for (const [codigo, estado] of Object.entries(ESTADO_HTTP)) {
      const e = aHttpsError(new ErrorVenta(codigo, "m"), FakeHttpsError);
      expect(e.code).toBe(estado);
      expect(e.details).toEqual({ codigo });
    }
    expect(ESTADO_HTTP).toMatchObject({
      no_autorizado: "unauthenticated", sin_permiso: "permission-denied", puesto_ocupado: "aborted", cupo_agotado: "aborted",
      idempotencia_conflicto: "aborted", configuracion_desactualizada: "aborted", validacion: "invalid-argument", servicio: "unavailable",
    });
  });
  it("un error desconocido es «servicio» y no filtra su mensaje", () => {
    const e = aHttpsError(new Error("detalle interno con 12.345.678-5"), FakeHttpsError);
    expect(e.code).toBe("unavailable");
    expect(e.details).toEqual({ codigo: "servicio" });
    expect(e.message).not.toContain("12.345");
  });
  it("ErrorVenta no expone `code` (el Admin SDK no debe reintentarlo)", () => {
    expect(new ErrorVenta("puesto_ocupado").code).toBeUndefined();
  });
});
```

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 2 --rojo 'cd app/functions && npm ci && npm run test:unit'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 2 'cd app/functions && npm run test:unit && grep -L "firebase" src/venta/nucleo.js'
```
Salida esperada: `tests/unit/nucleo.test.js` en verde (≈45 tests); `grep -L` imprime
`src/venta/nucleo.js` (el núcleo no menciona Firebase).

**Criterios de aceptación**
- `nucleo.js` no importa nada de `firebase-*` ni lee el entorno; solo `node:crypto` y `../../compartido/`.
- Ningún mensaje de error contiene valores del comprador.
- Commit: `feat(funciones): nucleo puro de la venta en servidor` con
  `git commit --only -- app/functions/src/venta/nucleo.js app/functions/tests/unit/nucleo.test.js`.

## Tarea 3 — Handler transaccional, función callable y pruebas en emulador

**Archivos**
- Crear `app/functions/src/config.js`:
  ```js
  export const REGION = "southamerica-west1";
  export const ORIGENES = Object.freeze(["https://ferias.municipalidadgraneros.cl", "https://ferias-graneros.web.app", "https://ferias-graneros.firebaseapp.com"]);
  ```
- Crear `app/functions/src/venta/registrarVenta.js` (sin imports de Firebase; dependencias inyectadas):
  ```js
  import { randomUUID } from "node:crypto";
  import * as N from "./nucleo.js";

  export function crearRegistrarVenta({ db, FieldValue, HttpsError, log, opciones, ahora = () => Date.now(), nuevoId = () => randomUUID().replaceAll("-", "") }) {
    return async function registrarVenta(request) { /* ver orden abajo */ };
  }
  ```
  Orden obligatorio dentro de `registrarVenta(request)`:
  1. `const sesion = N.verificarSesion(request, opciones())` (antes de leer nada).
  2. `const solicitud = N.validarSolicitud(request?.data)`; `opId = N.idOperacion(uid, key)`;
     `requestHash = N.hashSolicitud(solicitud)`; `ventaId = nuevoId()` (FUERA del callback: fijo en reintentos).
  3. `db.runTransaction(async (tx) => { … }, { maxAttempts: 5 })`:
     a. `tx.getAll(usuarios/{uid}, ferias/{f}, config/dia, configuracion/tarifas, ferias/{f}/operaciones_venta/{opId})`.
     b. `N.verificarPerfil(perfil, feria, feriaId)`.
     c. Si existe la operación: `requestHash` igual → `return { ...op.respuesta, idempotentReplay: true }`
        (sin ninguna escritura); distinto → `ErrorVenta("idempotencia_conflicto")`.
     d. `N.verificarFeriaAbierta(feria)`; `cupoFecha = N.fechaJornadaServidor(dia, ahora())` o
        `ErrorVenta("jornada_cerrada")`; `N.validarComprador(solicitud.comprador, feria)`.
     e. Segunda lectura: `tx.getAll(...refsPuesto, ...refsReserva, cupoRef)` (puesto en `puestos` o
        `puestos_extra` según `esExtra`; reserva `ferias/{f}/reservas/{id}`; cupo
        `ferias/{f}/cupos_diarios/{cupoFecha}`).
     f. `N.derivarPuesto` por puesto (agregar `precioEsperado`); `N.reservaAjenaVigente` →
        `ErrorVenta("puesto_ocupado", "El puesto N lo está atendiendo otro operador.")`;
        `N.verificarCupo(feria, cupoPrevio, n)`; `montos = N.preciosDeVenta(...)`.
     g. Escrituras (todas después de todas las lecturas): por puesto `tx.set(ref, datosPuesto, { merge: true })`
        y comprador (`tx.set` o `tx.delete` si `null`); `tx.set(cupoRef, N.documentoCupo(...))` (sin merge);
        `tx.delete` de cada reserva que EXISTÍA; `historialRef = db.collection("historial").doc()` +
        `tx.set(historialRef, N.documentoHistorial(...))`; `tx.set(opRef, { uid, feriaId, requestHash,
        estado: "confirmada", ventaId, historialId: historialRef.id, respuesta, creadoEn: marca })` donde
        `respuesta = N.respuestaVenta(...)`, `marca = FieldValue.serverTimestamp()`,
        `borrar = FieldValue.delete()`, `email = perfil.email ?? sesion.email ?? ""`,
        `fechaVenta = new Date(ahora()).toISOString()`, `vendidosHoy = cupoPrevio?.vendidos ?? 0`.
     h. `return { ...respuesta, idempotentReplay: false }`.
  4. Éxito: `log.info("venta_registrada", { feriaId, uid, puestos: n, idempotentReplay })`.
  5. Error: `ErrorVenta` → `log.warn("venta_rechazada", { codigo, feriaId, uid })`; otro →
     `log.error("venta_error", { feriaId, uid, tipo: error?.name ?? "desconocido", codigoFirestore: error?.code ?? null })`
     (nunca el mensaje ni el cuerpo); en ambos casos `throw N.aHttpsError(error, HttpsError)`.
- Crear `app/functions/src/index.js` (único archivo que importa Firebase):
  ```js
  import { initializeApp } from "firebase-admin/app";
  import { getFirestore, FieldValue } from "firebase-admin/firestore";
  import { onCall, HttpsError } from "firebase-functions/v2/https";
  import { defineBoolean } from "firebase-functions/params";
  import * as logger from "firebase-functions/logger";
  import { REGION, ORIGENES } from "./config.js";
  import { crearRegistrarVenta } from "./venta/registrarVenta.js";

  initializeApp();
  // MFA obligatoria por defecto. Solo se apaga declarando VENTAS_EXIGIR_MFA=false en el entorno de la función.
  const VENTAS_EXIGIR_MFA = defineBoolean("VENTAS_EXIGIR_MFA", { default: true, description: "Exigir segundo factor para registrar ventas" });
  // App Check se desactiva SOLO en el emulador (FUNCTIONS_EMULATOR=true lo fija firebase-tools, nunca producción).
  const enEmulador = process.env.FUNCTIONS_EMULATOR === "true";
  const manejar = crearRegistrarVenta({
    db: getFirestore(), FieldValue, HttpsError, log: logger,
    opciones: () => ({ exigirMfa: VENTAS_EXIGIR_MFA.value() !== false, exigirAppCheck: !enEmulador }),
  });
  export const registrarVenta = onCall(
    { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 30, memory: "256MiB", maxInstances: 10 },
    (request) => manejar(request),
  );
  ```
  Antes de escribirlo, comprobar las rutas reales del paquete instalado:
  `cd app/functions && node -e "Promise.all([import('firebase-functions/v2/https'),import('firebase-functions/params'),import('firebase-functions/logger')]).then(([h,p,l])=>console.log(typeof h.onCall,typeof h.HttpsError,typeof p.defineBoolean,typeof l.info))"`
  debe imprimir `function function function function`. Si alguna ruta cambió en 7.4.0, usar la que exporte
  el paquete (p. ej. `firebase-functions/https`) y dejarlo anotado en el commit; no cambiar versión.
- Modificar `app/firebase.test.json` (los puertos 8380 se conservan):
  ```json
  {
    "firestore": { "rules": "firestore.rules" },
    "functions": [{ "source": "functions", "codebase": "default", "runtime": "nodejs22" }],
    "emulators": {
      "firestore": { "host": "127.0.0.1", "port": 8380 },
      "auth": { "host": "127.0.0.1", "port": 9380 },
      "functions": { "host": "127.0.0.1", "port": 5380 },
      "ui": { "enabled": false },
      "singleProjectMode": false
    }
  }
  ```
- Modificar `app/package.json`: agregar el script
  `"test:funciones": "npm --prefix functions run test:unit && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos \"npm --prefix functions run test:integracion\""`
  (no tocar `test:unit` ni `test:reglas`).
- Crear `app/functions/tests/integracion/entorno.js` y los dos archivos de test de abajo.

**Cómo se prueba App Check y MFA (documentarlo también en el JSDoc de `index.js`)**
- Producción: `enforceAppCheck: true` → `onCall` rechaza con 401 antes del handler si falta el token.
- Emulador: `FUNCTIONS_EMULATOR=true` → `enforceAppCheck: false` y `exigirAppCheck: false`.
- El rechazo por App Check ausente se prueba en el handler inyectando `exigirAppCheck: true` y
  `request.app` indefinido (tests de abajo). El default de MFA se prueba por HTTP contra el emulador con un
  token real del emulador de Auth (no tiene segundo factor).

**Tests (escribir primero)**

`app/functions/tests/integracion/entorno.js`
```js
import { initializeApp, getApps } from "firebase-admin/app";
import { getFirestore, Timestamp, FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { crearRegistrarVenta } from "../../src/venta/registrarVenta.js";
import { fechaCupo } from "../../compartido/cupoDiario.js";

export const PROYECTO = "demo-venta-puestos";
if (!process.env.FIRESTORE_EMULATOR_HOST) throw new Error("Falta FIRESTORE_EMULATOR_HOST: corre con `npm run test:funciones`.");
const app = getApps()[0] ?? initializeApp({ projectId: PROYECTO });
export const db = getFirestore(app);

export const FERIA = "f1";
export const FECHA = fechaCupo();
const [anio, mes, dia] = FECHA.split("-").map(Number);
const desde = () => Math.max(Date.now() - 60000, Date.UTC(anio, mes - 1, dia, 4));
const hasta = () => Math.min(Date.now() + 3600000, Date.UTC(anio, mes - 1, dia + 1, 3));
// Entre las 02:00 y ~04:01 UTC ninguna jornada cumple el día del servidor: las ventas exitosas se omiten.
export const sinJornadaPosible = desde() >= hasta() || desde() > Date.now();
const jornada = () => ({ fecha: FECHA, desde: Timestamp.fromMillis(desde()), hasta: Timestamp.fromMillis(hasta()), abiertaPor: "admin", actualizado: Timestamp.now() });

export const COMPRADOR = {
  nombrePersona: "Persona Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678",
  email: "persona@prueba.invalid", edad: 34, genero: "Femenino", giro: "Bazar",
};
export const PII = ["Persona Sintética", "12.345.678-5", "123456785", "+56 9 1234 5678", "persona@prueba.invalid"];
export const FERIA_BASE = {
  nombre: "Feria sintética", activa: true, limiteDiario: 10,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 20 }, { nombre: "Sector Tranque", totalPuestos: 5 }],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 },
    { sector: "Sector Molino", desde: 11, hasta: 20, precio: null },
    { sector: "Sector Molino", desde: 21, hasta: "final", precio: 7000 },
  ],
  agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 1, puestos: ["Sector Molino:3"] }],
};
const USUARIOS = {
  vend: { rol: "vendedor", activo: true, feriasAsignadas: ["f1"], nombre: "Vendedora Uno", email: "vend@prueba.invalid" },
  vend2: { rol: "vendedor", activo: true, feriasAsignadas: ["f1"], nombre: "Vendedor Dos", email: "vend2@prueba.invalid" },
  inactivo: { rol: "vendedor", activo: false, feriasAsignadas: ["f1"], nombre: "Inactivo", email: "inactivo@prueba.invalid" },
  alcalde: { rol: "alcalde", activo: true, nombre: "Alcalde", email: "alcalde@prueba.invalid" },
  adminOtro: { rol: "admin", activo: true, municipioId: "rancagua", nombre: "Admin Otro", email: "adminotro@prueba.invalid" },
  adminGraneros: { rol: "admin", activo: true, municipioId: "graneros", nombre: "Admin Graneros", email: "admingraneros@prueba.invalid" },
};

export async function limpiarFirestore() {
  const r = await fetch(`http://${process.env.FIRESTORE_EMULATOR_HOST}/emulator/v1/projects/${PROYECTO}/databases/(default)/documents`, { method: "DELETE" });
  if (!r.ok) throw new Error(`No se pudo limpiar el emulador: ${r.status}`);
}
export async function sembrar(documentos) {
  const lote = db.batch();
  for (const [ruta, datos] of Object.entries(documentos)) lote.set(db.doc(ruta), datos);
  await lote.commit();
}
export async function sembrarBase({ feria = {}, conJornada = true } = {}) {
  await limpiarFirestore();
  const docs = {
    [`ferias/${FERIA}`]: { ...FERIA_BASE, ...feria },
    "ferias/f2": { ...FERIA_BASE, nombre: "Otra feria" },
  };
  for (const [uid, datos] of Object.entries(USUARIOS)) docs[`usuarios/${uid}`] = { uid, ...datos };
  if (conJornada) docs["config/dia"] = jornada();
  await sembrar(docs);
}
export async function leer(ruta) {
  const s = await db.doc(ruta).get();
  return s.exists ? s.data() : null;
}
export async function contar(coleccion) {
  return (await db.collection(coleccion).get()).size;
}
export function peticion({ uid = "vend", mfa = true, app = true, data } = {}) {
  const firebase = mfa ? { sign_in_provider: "password", sign_in_second_factor: "phone" } : { sign_in_provider: "password" };
  return {
    auth: { uid, token: { uid, email: `${uid}@prueba.invalid`, firebase } },
    app: app ? { appId: "1:000000000000:web:prueba", token: {} } : undefined,
    data,
  };
}
export function solicitud({ puestos = [{ id: "molino_1", esExtra: false }], clave = "clave-0000000000000001", comprador = COMPRADOR, feriaId = FERIA } = {}) {
  return { feriaId, idempotencyKey: clave, puestos, comprador };
}
export function crearManejador({ exigirMfa = true, exigirAppCheck = true, registros = [] } = {}) {
  const log = {
    info: (...a) => registros.push(["info", ...a]),
    warn: (...a) => registros.push(["warn", ...a]),
    error: (...a) => registros.push(["error", ...a]),
  };
  return crearRegistrarVenta({ db, FieldValue, HttpsError, log, opciones: () => ({ exigirMfa, exigirAppCheck }) });
}
export async function codigoDe(promesa) {
  try { await promesa; return "ok"; } catch (e) { return e?.details?.codigo ?? `sin-codigo:${e?.message}`; }
}
```

`app/functions/tests/integracion/registrarVenta.test.js`
```js
import { describe, it, expect, beforeEach } from "vitest";
import {
  db, FECHA, FERIA, COMPRADOR, PII, sinJornadaPosible, sembrarBase, sembrar, leer, contar,
  peticion, solicitud, crearManejador, codigoDe,
} from "./entorno.js";
import { resultadoPrecioVenta } from "../../compartido/precioVenta.js";

const RUTA = (id, col = "puestos") => `ferias/${FERIA}/${col}/${id}`;
const CUPO = () => `ferias/${FERIA}/cupos_diarios/${FECHA}`;
const ok = it.skipIf(sinJornadaPosible);

describe("registrarVenta con Admin SDK y transacción (emulador)", () => {
  beforeEach(async () => { await sembrarBase(); });

  ok("vende: precio del resolver, cupo +1, comprador aparte, historial y logs sin PII, reserva propia borrada", async () => {
    await sembrar({ [`ferias/${FERIA}/reservas/molino_3`]: { uid: "vend", nombre: "V", expira: new Date(Date.now() + 300000) } });
    const registros = [];
    const r = await crearManejador({ registros })(peticion({ data: solicitud({ puestos: [{ id: "molino_3", esExtra: false, precioEsperado: 5000 }] }) }));
    expect(r).toMatchObject({ ok: true, cupoFecha: FECHA, montoTotal: 5000, idempotentReplay: false, vendidosHoy: 0 });
    expect(r.ventaId).toMatch(/^[A-Za-z0-9]{32}$/);
    const puesto = await leer(RUTA("molino_3"));
    const feria = await leer(`ferias/${FERIA}`);
    expect(puesto.estado).toBe("vendido");
    expect(puesto.venta.montoVenta).toBe(resultadoPrecioVenta({ id: "molino_3", numero: 3, sector: "Sector Molino", estado: "disponible" }, { giro: "Bazar", sectorVenta: "Sector Molino" }, feria).precio);
    expect(puesto.venta).toMatchObject({ montoVenta: 5000, vendedorUid: "vend", ventaId: r.ventaId, cupoFecha: FECHA, bloquePagoId: "b1", fechaPagoProgramada: "2026-12-08", rutParcial: "12.345.***-5", pagado: false });
    expect(puesto.venta.rut).toBeUndefined();
    expect(puesto.venta.telefono).toBeUndefined();
    expect(await leer(`ferias/${FERIA}/compradores/puestos_molino_3`)).toMatchObject({ rut: "12.345.678-5", rutId: "123456785", telefono: "+56 9 1234 5678" });
    expect(await leer(CUPO())).toMatchObject({ vendidos: 1, legado: 0, puestos: { [`molino_3_${r.ventaId}`]: true }, puesto: "molino_3" });
    expect(await leer(`ferias/${FERIA}/reservas/molino_3`)).toBeNull();
    const historial = (await db.collection("historial").get()).docs.map((d) => d.data());
    expect(historial).toHaveLength(1);
    expect(historial[0]).toMatchObject({ tipo: "venta_registrada", usuarioUid: "vend", detalles: { feriaId: FERIA, montoVenta: 5000, operacion: "venta_servidor" } });
    const textos = JSON.stringify(historial) + JSON.stringify(registros);
    for (const pii of PII) expect(textos).not.toContain(pii);
  });

  ok("varios puestos comparten ventaId; el cupo sube exactamente lo vendido; un solo historial", async () => {
    const r = await crearManejador()(peticion({ data: solicitud({ puestos: [{ id: "molino_1", esExtra: false }, { id: "molino_2", esExtra: false }] }) }));
    const [a, b] = await Promise.all([leer(RUTA("molino_1")), leer(RUTA("molino_2"))]);
    expect(a.venta.ventaId).toBe(r.ventaId);
    expect(b.venta.ventaId).toBe(r.ventaId);
    expect((await leer(CUPO())).vendidos).toBe(2);
    expect(await contar("historial")).toBe(1);
    expect(r.montoTotal).toBe(10000);
  });

  ok("puesto extra: se vende en puestos_extra con su comprador", async () => {
    await sembrar({ [RUTA("molino_21", "puestos_extra")]: { numero: 21, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: "2026-11-01T00:00:00.000Z" } });
    await crearManejador()(peticion({ data: solicitud({ puestos: [{ id: "molino_21", esExtra: true }] }) }));
    expect(await leer(RUTA("molino_21", "puestos_extra"))).toMatchObject({ estado: "vendido", esExtra: true, fila: 0, columna: 0, venta: { montoVenta: 7000 } });
    expect(await leer(`ferias/${FERIA}/compradores/puestos_extra_molino_21`)).not.toBeNull();
  });

  ok("reventa de un anulado: no hereda precio modificado, gestión, PII ni operación", async () => {
    await sembrar({
      [RUTA("molino_4")]: {
        numero: 4, sector: "Sector Molino", estado: "anulado", operacionId: "op1", operacionTipo: "cancelar", autorizacionId: "123456",
        venta: { nombrePersona: "Anterior", montoVenta: 5000, precioModificado: 100, pagado: true, fechaPago: "2026-11-01T00:00:00.000Z", informeSocial: true, ventaId: "viejo", cupoFecha: "2026-11-01", rut: "9.999.999-9" },
      },
    });
    await crearManejador()(peticion({ data: solicitud({ puestos: [{ id: "molino_4", esExtra: false }] }) }));
    const p = await leer(RUTA("molino_4"));
    expect(p.estado).toBe("vendido");
    for (const k of ["precioModificado", "fechaPago", "informeSocial", "rut"]) expect(p.venta[k], k).toBeUndefined();
    for (const k of ["operacionId", "operacionTipo", "autorizacionId"]) expect(p[k], k).toBeUndefined();
    expect(p.venta.pagado).toBe(false);
    expect(p.venta.ventaId).not.toBe("viejo");
  });

  ok("puesto ya vendido → puesto_ocupado sin escribir nada", async () => {
    await sembrar({ [RUTA("molino_1")]: { numero: 1, sector: "Sector Molino", estado: "vendido", venta: { ventaId: "otra", montoVenta: 5000 } } });
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud() })))).toBe("puesto_ocupado");
    expect((await leer(RUTA("molino_1"))).venta.ventaId).toBe("otra");
    expect(await contar("historial")).toBe(0);
    expect(await leer(CUPO())).toBeNull();
  });

  ok("reserva ajena vigente → puesto_ocupado; vencida no bloquea y se borra", async () => {
    await sembrar({ [`ferias/${FERIA}/reservas/molino_1`]: { uid: "otro", nombre: "Otro", expira: new Date(Date.now() + 300000) } });
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud() })))).toBe("puesto_ocupado");
    expect(await leer(RUTA("molino_1"))).toBeNull();
    await sembrar({ [`ferias/${FERIA}/reservas/molino_1`]: { uid: "otro", nombre: "Otro", expira: new Date(Date.now() - 1000) } });
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud({ clave: "clave-0000000000000002" }) })))).toBe("ok");
    expect(await leer(`ferias/${FERIA}/reservas/molino_1`)).toBeNull();
  });

  ok("cupo agotado → cupo_agotado", async () => {
    await sembrar({ [CUPO()]: { vendidos: 10, legado: 10, puestos: {}, puesto: "x_1", dia: new Date(), actualizado: new Date() } });
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud() })))).toBe("cupo_agotado");
    expect(await leer(RUTA("molino_1"))).toBeNull();
  });

  it("feria inactiva → feria_inactiva", async () => {
    await sembrarBase({ feria: { activa: false } });
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud() })))).toBe("feria_inactiva");
  });

  it("sin jornada abierta → jornada_cerrada", async () => {
    await sembrarBase({ conJornada: false });
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud() })))).toBe("jornada_cerrada");
  });

  it("vendedor sin la feria asignada → sin_permiso", async () => {
    expect(await codigoDe(crearManejador()(peticion({ uid: "vend", data: solicitud({ feriaId: "f2" }) })))).toBe("sin_permiso");
  });

  ok("tenant distinto → sin_permiso; mismo tenant pasa", async () => {
    await sembrarBase({ feria: { municipioId: "graneros" } });
    expect(await codigoDe(crearManejador()(peticion({ uid: "adminOtro", data: solicitud() })))).toBe("sin_permiso");
    expect(await codigoDe(crearManejador()(peticion({ uid: "adminGraneros", data: solicitud() })))).toBe("ok");
  });

  it("usuario inactivo o rol alcalde → sin_permiso", async () => {
    expect(await codigoDe(crearManejador()(peticion({ uid: "inactivo", data: solicitud() })))).toBe("sin_permiso");
    expect(await codigoDe(crearManejador()(peticion({ uid: "alcalde", data: solicitud() })))).toBe("sin_permiso");
  });

  it("sin MFA, sin App Check exigido o sin sesión → no_autorizado", async () => {
    expect(await codigoDe(crearManejador()(peticion({ mfa: false, data: solicitud() })))).toBe("no_autorizado");
    expect(await codigoDe(crearManejador()(peticion({ app: false, data: solicitud() })))).toBe("no_autorizado");
    expect(await codigoDe(crearManejador()({ data: solicitud() }))).toBe("no_autorizado");
    expect(await contar("historial")).toBe(0);
  });

  ok("con VENTAS_EXIGIR_MFA=false la venta sin segundo factor pasa", async () => {
    expect(await codigoDe(crearManejador({ exigirMfa: false })(peticion({ mfa: false, data: solicitud() })))).toBe("ok");
  });

  ok("precioEsperado distinto → configuracion_desactualizada", async () => {
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud({ puestos: [{ id: "molino_1", esExtra: false, precioEsperado: 4500 }] }) })))).toBe("configuracion_desactualizada");
    expect(await leer(RUTA("molino_1"))).toBeNull();
  });

  ok("«no aplica» (precio null) y hueco sin regla → sin_precio, nunca una venta de $0", async () => {
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud({ puestos: [{ id: "molino_15", esExtra: false }] }) })))).toBe("sin_precio");
    expect(await codigoDe(crearManejador()(peticion({ data: solicitud({ puestos: [{ id: "tranque_2", esExtra: false }] }) })))).toBe("sin_precio");
    expect(await contar(`ferias/${FERIA}/puestos`)).toBe(0);
  });

  it("montoVenta enviado por el cliente → validacion", async () => {
    const data = { ...solicitud(), comprador: { ...COMPRADOR, montoVenta: 1 } };
    expect(await codigoDe(crearManejador()(peticion({ data })))).toBe("validacion");
  });

  ok("replay: misma clave y mismo cuerpo → misma respuesta, sin doble escritura", async () => {
    const manejar = crearManejador();
    const data = solicitud();
    const primera = await manejar(peticion({ data }));
    const segunda = await manejar(peticion({ data }));
    expect(segunda).toEqual({ ...primera, idempotentReplay: true });
    expect((await leer(CUPO())).vendidos).toBe(1);
    expect(await contar("historial")).toBe(1);
    const ops = await db.collection(`ferias/${FERIA}/operaciones_venta`).get();
    expect(ops.size).toBe(1);
    const op = JSON.stringify(ops.docs[0].data());
    expect(op).not.toContain(data.idempotencyKey);
    for (const pii of PII) expect(op).not.toContain(pii);
  });

  ok("misma clave con otro cuerpo → idempotencia_conflicto", async () => {
    const manejar = crearManejador();
    await manejar(peticion({ data: solicitud() }));
    expect(await codigoDe(manejar(peticion({ data: solicitud({ puestos: [{ id: "molino_2", esExtra: false }] }) })))).toBe("idempotencia_conflicto");
    expect(await leer(RUTA("molino_2"))).toBeNull();
  });

  ok("la misma clave de otro usuario no choca (la operación se indexa por uid)", async () => {
    const manejar = crearManejador();
    await manejar(peticion({ uid: "vend", data: solicitud() }));
    expect(await codigoDe(manejar(peticion({ uid: "vend2", data: solicitud({ puestos: [{ id: "molino_2", esExtra: false }] }) })))).toBe("ok");
  });

  ok("concurrencia: dos operadores, mismo puesto, a la vez → exactamente uno gana", async () => {
    const manejar = crearManejador();
    const resultados = await Promise.allSettled([
      manejar(peticion({ uid: "vend", data: solicitud({ clave: "clave-concurrente-0001" }) })),
      manejar(peticion({ uid: "vend2", data: solicitud({ clave: "clave-concurrente-0002" }) })),
    ]);
    const ganadores = resultados.filter((r) => r.status === "fulfilled");
    const perdedores = resultados.filter((r) => r.status === "rejected");
    expect(ganadores).toHaveLength(1);
    expect(perdedores).toHaveLength(1);
    expect(perdedores[0].reason.details).toEqual({ codigo: "puesto_ocupado" });
    expect((await leer(RUTA("molino_1"))).venta.ventaId).toBe(ganadores[0].value.ventaId);
    expect((await leer(CUPO())).vendidos).toBe(1);
    expect(await contar("historial")).toBe(1);
  }, 60000);

  ok("concurrencia: el mismo intento dos veces a la vez → una venta y dos respuestas iguales", async () => {
    const manejar = crearManejador();
    const data = solicitud({ clave: "clave-replay-concurrente" });
    const [a, b] = await Promise.all([manejar(peticion({ data })), manejar(peticion({ data }))]);
    expect(a.ventaId).toBe(b.ventaId);
    expect([a.idempotentReplay, b.idempotentReplay].sort()).toEqual([false, true]);
    expect(await contar("historial")).toBe(1);
    expect((await leer(CUPO())).vendidos).toBe(1);
  }, 60000);

  ok("concurrencia: el último cupo lo gana uno solo", async () => {
    await sembrarBase({ feria: { limiteDiario: 1 } });
    const manejar = crearManejador();
    const resultados = await Promise.allSettled([
      manejar(peticion({ uid: "vend", data: solicitud({ clave: "clave-cupo-000000001", puestos: [{ id: "molino_1", esExtra: false }] }) })),
      manejar(peticion({ uid: "vend2", data: solicitud({ clave: "clave-cupo-000000002", puestos: [{ id: "molino_2", esExtra: false }] }) })),
    ]);
    expect(resultados.filter((r) => r.status === "fulfilled")).toHaveLength(1);
    expect(resultados.find((r) => r.status === "rejected").reason.details).toEqual({ codigo: "cupo_agotado" });
    expect((await leer(CUPO())).vendidos).toBe(1);
  }, 60000);
});
```

`app/functions/tests/integracion/http.test.js`
```js
import { describe, it, expect, beforeAll } from "vitest";
import { readFileSync } from "node:fs";
import { sembrarBase, sembrar, PROYECTO, solicitud } from "./entorno.js";

const config = JSON.parse(readFileSync(new URL("../../../firebase.test.json", import.meta.url), "utf8"));
const FUNCION = `http://127.0.0.1:${config.emulators.functions.port}/${PROYECTO}/southamerica-west1/registrarVenta`;
const AUTH = process.env.FIREBASE_AUTH_EMULATOR_HOST ?? `127.0.0.1:${config.emulators.auth.port}`;

const llamar = (data, token) => fetch(FUNCION, {
  method: "POST",
  headers: { "Content-Type": "application/json", ...(token ? { Authorization: `Bearer ${token}` } : {}) },
  body: JSON.stringify({ data }),
});

describe("registrarVenta publicada en el emulador de functions", () => {
  beforeAll(async () => { await sembrarBase(); });

  it("sin sesión: 401 con details.codigo no_autorizado", async () => {
    const r = await llamar(solicitud());
    expect(r.status).toBe(401);
    const cuerpo = await r.json();
    expect(cuerpo.error.status).toBe("UNAUTHENTICATED");
    expect(cuerpo.error.details).toEqual({ codigo: "no_autorizado" });
  });

  it("token real sin segundo factor: VENTAS_EXIGIR_MFA vale true por defecto → no_autorizado", async () => {
    const alta = await fetch(`http://${AUTH}/identitytoolkit.googleapis.com/v1/accounts:signUp?key=demo-api-key`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email: `sinmfa${Date.now()}@prueba.invalid`, password: "clave-de-prueba-123", returnSecureToken: true }),
    });
    expect(alta.ok).toBe(true);
    const { idToken, localId } = await alta.json();
    await sembrar({ [`usuarios/${localId}`]: { uid: localId, rol: "vendedor", activo: true, feriasAsignadas: ["f1"], nombre: "Sin MFA", email: "sinmfa@prueba.invalid" } });
    const r = await llamar(solicitud(), idToken);
    expect(r.status).toBe(401);
    const cuerpo = await r.json();
    expect(cuerpo.error.details).toEqual({ codigo: "no_autorizado" });
    expect(cuerpo.error.message).toMatch(/dos pasos/);
  });
});
```

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 3 --rojo 'cd app && npm run test:funciones'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 3 'cd app && npm run test:funciones'
```
Salida esperada: unitarios de funciones en verde y, dentro de `emulators:exec`, `registrarVenta.test.js`
(23 tests; los marcados `ok` se omiten solo entre 02:00 y ~04:01 UTC) y `http.test.js` (2 tests) en verde;
`emulators:exec` sale con 0. Si se corre entre 02:00 y 04:01 UTC, repetir fuera de esa franja para que el
verde cubra las ventas exitosas.

**Criterios de aceptación**
- Ninguna escritura sale de la transacción; ninguna lectura ocurre después de una escritura.
- Replay no escribe nada; conflicto no escribe nada; todo rechazo deja Firestore como estaba.
- Los logs contienen solo `codigo`, `feriaId`, `uid`, cantidades y tipos de error.
- Commit: `feat(funciones): registrarVenta callable con transaccion, idempotencia y auditoria` con
  `git commit --only -- app/functions/src app/functions/tests/integracion app/firebase.test.json app/package.json`.

## Tarea 4 — Reglas: la marca `ventaServidor` corta la venta nueva del cliente

**Archivo** `app/firestore.rules` (solo estos cambios, sin reordenar ni compactar nada más):
1. `clavesFeriaAutorizadas()` (`:156-166`): agregar `'ventaServidor'` a la lista, con un comentario de una
   línea ("venta escrita solo por la función; la cambia devs").
2. `configuracionFeriaBienFormada()` (`:167-183`): antes de `&& true;` agregar
   `&& (!('ventaServidor' in d) || d.ventaServidor is bool)`.
3. Nueva función de nivel superior, junto a las anteriores:
   ```
   // La marca `ventaServidor` (venta nueva solo por la Cloud Function) la enciende o apaga únicamente devs.
   function ventaServidorIntacto() {
     let antes = resource == null ? false : resource.data.get('ventaServidor', false);
     return request.resource.data.get('ventaServidor', false) == antes || esRol(['devs']);
   }
   ```
   y agregar `&& ventaServidorIntacto()` al final de `allow create` (`:1018-1019`) y de `allow update`
   (`:1020-1024`) de `match /ferias/{feriaId}`.
4. `feriaVendeHoy(feriaId, vendidos)` (`:238-242`): agregar, después de `f.get('activa', false) == true`,
   `&& f.get('ventaServidor', false) != true` y una línea de comentario: con la marca, el contador del día
   no lo escribe el cliente; como toda venta nueva exige el cupo en el mismo lote (`cupoIncrementado`,
   `ventaNuevaDelLote`), se cae el lote entero sin tocar `escrituraPuesto`.
5. Dentro de `match /ferias/{feriaId}`: `match /operaciones_venta/{operacionId} { allow read, write: if false; }`
   con comentario "idempotencia de la función: solo Admin SDK".

**Test (escribir primero)** — `app/tests/reglas/ventaServidor.rules.test.js`
```js
// app/tests/reglas/ventaServidor.rules.test.js
// Con `ferias/{f}.ventaServidor == true` la venta nueva la escribe solo la Cloud Function (Admin SDK):
// el navegador no puede escribir el contador del día y, por eso, tampoco el puesto vendido ni el comprador
// de una venta nueva. Con la marca apagada o ausente, nada cambia.
import { describe, it, expect, beforeAll, afterAll, beforeEach, vi } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { doc, getDoc, setDoc, updateDoc, writeBatch, serverTimestamp, Timestamp } from "firebase/firestore";
import { crearEntorno, FECHA, sinJornadaPosible } from "../helpers/cierre.js";

const puente = vi.hoisted(() => ({ db: null, uid: "vend" }));
vi.mock("../../src/lib/firebase.js", () => ({
  get db() { return puente.db; },
  auth: { get currentUser() { return { uid: puente.uid, email: `${puente.uid}@prueba.invalid` }; } },
}));

const FERIA = "f1";
const ID = "a_1";
let e;
let registrarVentasConCupo;

const VENTA = { nombrePersona: "Persona Sintética", montoVenta: 5000, pagado: false, rutParcial: "12.345.***-5", vendedorUid: "vend" };
const COMPRADOR = { rut: "12.345.678-5", rutId: "123456785", telefono: "+56 9 1234 5678" };

const marcarFeria = (ventaServidor) => e.sembrar({
  [`ferias/${FERIA}`]: { nombre: "Feria sintética", limiteDiario: 10, activa: true, ...(ventaServidor === undefined ? {} : { ventaServidor }) },
});

const loteVenta = ({ ventaId = "v1", conCupo = true, conPuesto = true, conComprador = true } = {}) => {
  const db = e.db("vend");
  const b = writeBatch(db);
  if (conPuesto) {
    b.set(doc(db, "ferias", FERIA, "puestos", ID), { numero: 1, sector: "Sector A", estado: "vendido", venta: { ...VENTA, cupoFecha: FECHA, ventaId } });
  }
  if (conCupo) {
    b.set(doc(db, "ferias", FERIA, "cupos_diarios", FECHA), {
      vendidos: 1, legado: 0, puestos: { [`${ID}_${ventaId}`]: true }, puesto: ID, dia: serverTimestamp(), actualizado: serverTimestamp(),
    });
  }
  if (conComprador) b.set(doc(db, "ferias", FERIA, "compradores", `puestos_${ID}`), COMPRADOR);
  return b.commit();
};

beforeAll(async () => {
  e = await crearEntorno("venta-servidor");
  puente.db = e.db("vend");
  ({ registrarVentasConCupo } = await import("../../src/hooks/useFirestore.js"));
});
afterAll(async () => { await e?.env.cleanup(); });
beforeEach(async () => {
  await e.limpiar();
  puente.db = e.db("vend");
  puente.uid = "vend";
});

describe("ventaServidor: la venta nueva la escribe solo el servidor", () => {
  it.skipIf(sinJornadaPosible)("con ventaServidor false el lote del navegador sigue pasando", async () => {
    await marcarFeria(false);
    await assertSucceeds(loteVenta());
  });

  it.skipIf(sinJornadaPosible)("sin la marca (ferias actuales) el lote del navegador sigue pasando", async () => {
    await marcarFeria(undefined);
    await assertSucceeds(loteVenta());
  });

  it("con ventaServidor true el lote completo del navegador se rechaza", async () => {
    await marcarFeria(true);
    await assertFails(loteVenta());
  });

  it("con ventaServidor true el contador del día no se puede escribir solo", async () => {
    await marcarFeria(true);
    await assertFails(loteVenta({ conPuesto: false, conComprador: false }));
  });

  it("con ventaServidor true el puesto vendido sin contador se rechaza", async () => {
    await marcarFeria(true);
    await assertFails(loteVenta({ conCupo: false, conComprador: false }));
  });

  it("con ventaServidor true el comprador de una venta nueva se rechaza", async () => {
    await marcarFeria(true);
    await assertFails(loteVenta({ conPuesto: false, conCupo: false }));
  });

  it.skipIf(sinJornadaPosible)("el escritor real registrarVentasConCupo: pasa con false y se rechaza con true", async () => {
    const puestos = [{ id: "a_2", numero: 2, sector: "Sector A", montoVenta: 5000 }];
    const ventaData = { nombrePersona: "Persona Sintética", pagado: false };
    await marcarFeria(false);
    await expect(registrarVentasConCupo(FERIA, puestos, ventaData, { ventaId: "vcliente1" })).resolves.toMatchObject({ ok: true });
    await e.limpiar();
    await marcarFeria(true);
    await assertFails(registrarVentasConCupo(FERIA, puestos, ventaData, { ventaId: "vcliente2" }));
  });
});

describe("con ventaServidor true, lo que no es venta nueva sigue pasando", () => {
  beforeEach(async () => {
    await marcarFeria(true);
    await e.sembrar({ [`ferias/${FERIA}/puestos/${ID}`]: { numero: 1, sector: "Sector A", estado: "vendido", venta: { ...VENTA, cupoFecha: FECHA, ventaId: "v1" } } });
  });

  it("marcar el pago", async () => {
    await assertSucceeds(updateDoc(doc(e.db("vend"), "ferias", FERIA, "puestos", ID), { "venta.pagado": true, "venta.fechaPago": "2026-11-10T12:00:00.000Z" }));
  });

  it("reservar un puesto (el panel reserva antes de llamar a la función)", async () => {
    await assertSucceeds(setDoc(doc(e.db("vend"), "ferias", FERIA, "reservas", "a_3"), { uid: "vend", nombre: "Vendedor", expira: Timestamp.fromMillis(Date.now() + 300000) }));
  });

  it("leer el puesto y el cupo", async () => {
    await assertSucceeds(getDoc(doc(e.db("vend"), "ferias", FERIA, "puestos", ID)));
    await assertSucceeds(getDoc(doc(e.db("vend"), "ferias", FERIA, "cupos_diarios", FECHA)));
  });
});

describe("la marca ventaServidor de la feria", () => {
  it("admin edita otra cosa de una feria marcada: pasa (la marca se conserva)", async () => {
    await marcarFeria(true);
    await assertSucceeds(updateDoc(doc(e.db("admin"), "ferias", FERIA), { nombre: "Feria renombrada" }));
  });

  it("admin no puede encender ni apagar la marca", async () => {
    await marcarFeria(undefined);
    await assertFails(updateDoc(doc(e.db("admin"), "ferias", FERIA), { ventaServidor: true }));
    await marcarFeria(true);
    await assertFails(updateDoc(doc(e.db("admin"), "ferias", FERIA), { ventaServidor: false }));
  });

  it("devs la enciende y la apaga, solo como booleano", async () => {
    await marcarFeria(undefined);
    await assertSucceeds(updateDoc(doc(e.db("dev"), "ferias", FERIA), { ventaServidor: true }));
    await assertSucceeds(updateDoc(doc(e.db("dev"), "ferias", FERIA), { ventaServidor: false }));
    await assertFails(updateDoc(doc(e.db("dev"), "ferias", FERIA), { ventaServidor: "true" }));
  });

  it("admin no crea una feria ya marcada; sin la marca sí", async () => {
    await assertFails(setDoc(doc(e.db("admin"), "ferias", "nueva1"), { nombre: "Nueva", activa: true, ventaServidor: true }));
    await assertSucceeds(setDoc(doc(e.db("admin"), "ferias", "nueva2"), { nombre: "Nueva", activa: true }));
  });

  it("operaciones_venta es solo del servidor: ni devs la lee ni la escribe", async () => {
    await assertFails(getDoc(doc(e.db("dev"), "ferias", FERIA, "operaciones_venta", "x")));
    await assertFails(setDoc(doc(e.db("dev"), "ferias", FERIA, "operaciones_venta", "x"), { a: 1 }));
  });
});
```

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 4 --rojo 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/reglas/ventaServidor.rules.test.js"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 4 'cd app && npm run test:reglas'
```
Salida esperada: rojo antes del cambio (al menos "lote completo con true", "registrarVentasConCupo con
true", "admin edita feria marcada" y "devs la enciende" fallan); después, `test:reglas` completo sin fallos
nuevos respecto de la línea base (incluidos `mutacionesPresupuesto`, `equivalenciaPresupuesto` y
`presupuestoCodigo`, que no deben cambiar porque `escrituraPuesto` no se tocó).

**Criterios de aceptación**
- `git diff app/firestore.rules` muestra solo los 5 cambios listados.
- Con la marca ausente o `false`, toda la suite de reglas existente sigue igual.
- Commit: `feat(reglas): marca ventaServidor bloquea la venta nueva desde el navegador` con
  `git commit --only -- app/firestore.rules app/tests/reglas/ventaServidor.rules.test.js`.

## Tarea 5 — Panel: usar la función solo con la marca y la bandera de build

**Archivos**
- Crear `app/src/lib/ventaServidor.js` (puro):
  ```js
  export const REGION_FUNCIONES = "southamerica-west1";
  export const CODIGOS_VENTA_SERVIDOR = Object.freeze(["no_autorizado", "sin_permiso", "puesto_ocupado", "cupo_agotado", "idempotencia_conflicto", "configuracion_desactualizada", "validacion", "feria_inactiva", "jornada_cerrada", "sin_precio", "servicio"]);
  export const MENSAJE_ERROR_SERVIDOR = "no se pudo conectar con el servidor";
  export const MENSAJE_SIN_APP_CHECK = "Falta la configuración de seguridad (App Check) para vender por el servidor. Avisa al administrador.";
  export const MENSAJE_VENTA_SERVIDOR_NO_HABILITADA = "Esta feria registra las ventas en el servidor y este panel no tiene esa opción activada. Avisa al administrador.";
  const CAMPOS_COMPRADOR = ["nombrePersona", "rut", "telefono", "email", "edad", "genero", "giro", "tipoProcedencia", "direccion", "comunaOrigen"];
  /** "cliente" (como hoy) | "servidor" | "bloqueado" (feria marcada y build sin la bandera: nunca dos escritores). */
  export function modoVenta(feria, bandera) { if (feria?.ventaServidor !== true) return "cliente"; return bandera === "true" ? "servidor" : "bloqueado"; }
  export function solicitudVentaServidor({ feriaId, idempotencyKey, puestos, montos, ventaData }) { /* ver test */ }
  export function mensajeErrorVentaServidor(error) { /* código conocido → error.message; si no → MENSAJE_ERROR_SERVIDOR */ }
  ```
  `solicitudVentaServidor` devuelve `{ feriaId, idempotencyKey, puestos: [{ id, esExtra: p.esExtra === true, precioEsperado? }], comprador }`;
  `precioEsperado` solo si `montos[i]` es entero > 0; `comprador` toma de `ventaData` solo `CAMPOS_COMPRADOR`
  con valor distinto de `undefined`, `null` y `""`.
- Crear `app/src/lib/ventaServidorCliente.js`:
  ```js
  // Llamada a la Cloud Function `registrarVenta`. Solo con feria.ventaServidor === true y PUBLIC_VENTAS_SERVIDOR=true.
  import { getFunctions, httpsCallable, connectFunctionsEmulator } from "firebase/functions";
  import * as baseFirebase from "./firebase.js";
  import { REGION_FUNCIONES, MENSAJE_SIN_APP_CHECK } from "./ventaServidor.js";

  let llamable = null;

  function prepararLlamada() {
    const usarEmuladores = import.meta.env.PUBLIC_USAR_EMULADORES === "true";
    // Fuera de emuladores la función exige App Check: el panel lo inicializa recién aquí (antes no lo usaba).
    if (!usarEmuladores && !baseFirebase.obtenerAppCheck()) throw new Error(MENSAJE_SIN_APP_CHECK);
    const funciones = getFunctions(baseFirebase.default, REGION_FUNCIONES);
    if (usarEmuladores) {
      const host = window.location.hostname === "localhost" ? "127.0.0.1" : window.location.hostname;
      connectFunctionsEmulator(funciones, host, Number(import.meta.env.PUBLIC_EMULADOR_FUNCTIONS_PORT || 5155));
    }
    return httpsCallable(funciones, "registrarVenta", { timeout: 30000 });
  }

  export async function registrarVentaServidor(solicitud) {
    if (!llamable) llamable = prepararLlamada();
    const { data } = await llamable(solicitud);
    return data;
  }
  ```
  (namespace import a propósito: los tests que mockean `firebase.js` sin `default`/`obtenerAppCheck` no
  rompen al importar `GestionPuestos.jsx`.)
- Modificar `app/src/components/GestionPuestos.jsx`:
  1. Imports: `import { modoVenta, solicitudVentaServidor, mensajeErrorVentaServidor, MENSAJE_VENTA_SERVIDOR_NO_HABILITADA } from "../lib/ventaServidor.js";`
     y `import { registrarVentaServidor } from "../lib/ventaServidorCliente.js";`.
  2. En `handleSaveVenta` (`:2254`), antes de `const resumen = await guardarVentaConPrecio(`, declarar
     `let ventaPorServidor = false;`.
  3. En la rama de venta nueva (el `else` de `:2336`), ANTES del bloque actual de `registrarVentasConCupo`:
     ```js
     const modo = modoVenta(feria, import.meta.env.PUBLIC_VENTAS_SERVIDOR);
     if (modo === "bloqueado") throw new Error(MENSAJE_VENTA_SERVIDOR_NO_HABILITADA);
     if (modo === "servidor") {
       try {
         await registrarVentaServidor(
           solicitudVentaServidor({
             feriaId: currentFeriaId,
             idempotencyKey: ventaIdDelIntento(puestosAVender, ventaData),
             puestos: puestosAVender,
             montos: puestosVendidos.map((puesto) => puesto.venta.montoVenta),
             ventaData,
           }),
         );
       } catch (error) {
         // Solo el código: el mensaje del servidor no lleva datos del vecino, pero el objeto de error no se vuelca.
         console.error("[GestionPuestos] La función rechazó la venta:", error?.details?.codigo ?? error?.code ?? "sin código");
         throw new Error(mensajeErrorVentaServidor(error), { cause: error });
       }
       ventaPorServidor = true;
       return;
     }
     ```
     El bloque existente de `registrarVentasConCupo` queda intacto debajo (camino por defecto).
  4. La bitácora del cliente (`:2429`): `if (!esSobrescritura && puestosAVender.length > 0) {` pasa a
     `if (!esSobrescritura && !ventaPorServidor && puestosAVender.length > 0) {` (la escribió el servidor en
     la transacción). Fichas (`guardarFichaPersona`) y asignación de inscripción siguen como hoy.
- Modificar `app/firebase.json`: en los **9 bloques con `X-Frame-Options`**, agregar
  `https://southamerica-west1-ferias-graneros.cloudfunctions.net` al final de `connect-src` (después de
  `https://www.google.com`). Los bloques de `/inscripcion/**` no cambian. Hacerlo con un script de Node que
  edite el JSON (no a mano), conservando el formato de 2 espacios.
- Modificar `app/tests/unit/cabecerasCsp.test.js:42`: agregar
  `"https://southamerica-west1-ferias-graneros.cloudfunctions.net"` al final del array esperado de
  `connect-src` (único test existente que se edita).

**Tests (escribir primero)**

`app/tests/unit/ventaServidor.test.js`
```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import {
  modoVenta, solicitudVentaServidor, mensajeErrorVentaServidor, CODIGOS_VENTA_SERVIDOR,
  MENSAJE_VENTA_SERVIDOR_NO_HABILITADA, MENSAJE_ERROR_SERVIDOR, REGION_FUNCIONES,
} from "../../src/lib/ventaServidor.js";
import { REGION } from "../../functions/src/config.js";
import { ESTADO_HTTP } from "../../functions/src/venta/nucleo.js";

const firebaseJson = JSON.parse(readFileSync(new URL("../../firebase.json", import.meta.url), "utf8"));

describe("modoVenta", () => {
  it("una feria sin la marca vende como hoy (cliente)", () => {
    expect(modoVenta(null, "true")).toBe("cliente");
    expect(modoVenta({}, "true")).toBe("cliente");
    expect(modoVenta({ ventaServidor: false }, "true")).toBe("cliente");
    expect(modoVenta({ ventaServidor: "true" }, "true")).toBe("cliente");
  });
  it("feria marcada y PUBLIC_VENTAS_SERVIDOR=true → servidor", () => {
    expect(modoVenta({ ventaServidor: true }, "true")).toBe("servidor");
  });
  it("feria marcada y build sin la bandera → bloqueado (nunca dos escritores)", () => {
    for (const bandera of [undefined, "", "false", "1", true]) expect(modoVenta({ ventaServidor: true }, bandera)).toBe("bloqueado");
    expect(MENSAJE_VENTA_SERVIDOR_NO_HABILITADA).toMatch(/servidor/);
  });
});

describe("solicitudVentaServidor", () => {
  const ventaData = {
    nombrePersona: "Persona Sintética", rut: "12.345.678-5", rutId: "123456785", telefono: "+56 9 1234 5678", email: "p@prueba.invalid",
    edad: 34, genero: "Femenino", giro: "Bazar", tipoProcedencia: "Local", direccion: "Calle 1", usuarioVenta: "Vendedora",
    fechaVenta: "2026-11-10T12:00:00.000Z", sectorVenta: "Sector Molino", montoVenta: 1, pagado: false,
  };
  it("manda solo los datos del comprador: nada derivado ni el monto", () => {
    const s = solicitudVentaServidor({ feriaId: "f1", idempotencyKey: "a".repeat(32), puestos: [{ id: "molino_1", esExtra: undefined, numero: 1, sector: "Sector Molino" }], montos: [5000], ventaData });
    expect(s).toEqual({
      feriaId: "f1", idempotencyKey: "a".repeat(32), puestos: [{ id: "molino_1", esExtra: false, precioEsperado: 5000 }],
      comprador: { nombrePersona: "Persona Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678", email: "p@prueba.invalid", edad: 34, genero: "Femenino", giro: "Bazar", tipoProcedencia: "Local", direccion: "Calle 1" },
    });
  });
  it("sin monto válido no manda precioEsperado; omite vacíos", () => {
    const s = solicitudVentaServidor({ feriaId: "f1", idempotencyKey: "a".repeat(32), puestos: [{ id: "molino_21", esExtra: true }], montos: [null], ventaData: { nombrePersona: "X", email: "", direccion: null } });
    expect(s.puestos).toEqual([{ id: "molino_21", esExtra: true }]);
    expect(s.comprador).toEqual({ nombrePersona: "X" });
  });
});

describe("mensajeErrorVentaServidor", () => {
  it("con un código del contrato muestra el mensaje del servidor", () => {
    for (const codigo of CODIGOS_VENTA_SERVIDOR) {
      expect(mensajeErrorVentaServidor({ code: "functions/aborted", message: `msg ${codigo}`, details: { codigo } })).toBe(`msg ${codigo}`);
    }
  });
  it("sin código conocido, un texto genérico", () => {
    expect(mensajeErrorVentaServidor({ code: "functions/internal", message: "INTERNAL" })).toBe(MENSAJE_ERROR_SERVIDOR);
    expect(mensajeErrorVentaServidor(null)).toBe(MENSAJE_ERROR_SERVIDOR);
    expect(mensajeErrorVentaServidor({ details: { codigo: "inventado" }, message: "x" })).toBe(MENSAJE_ERROR_SERVIDOR);
  });
  it("los códigos del cliente son exactamente los del servidor", () => {
    expect([...CODIGOS_VENTA_SERVIDOR].sort()).toEqual(Object.keys(ESTADO_HTTP).sort());
  });
});

describe("región y CSP", () => {
  it("cliente y funciones usan la misma región", () => {
    expect(REGION_FUNCIONES).toBe(REGION);
  });
  it("las CSP del panel permiten llamar a la función", () => {
    const host = `https://${REGION}-ferias-graneros.cloudfunctions.net`;
    const conXfo = firebaseJson.hosting.headers.filter((b) => b.headers.some((h) => h.key === "X-Frame-Options"));
    expect(conXfo).toHaveLength(9);
    for (const b of conXfo) {
      const csp = b.headers.find((h) => h.key === "Content-Security-Policy").value;
      const connect = csp.split(";").map((d) => d.trim()).find((d) => d.startsWith("connect-src")).split(/\s+/);
      expect(connect, b.source).toContain(host);
    }
  });
});
```

`app/tests/unit/ventaServidorPanel.test.js`
```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const panel = readFileSync(new URL("../../src/components/GestionPuestos.jsx", import.meta.url), "utf8");
const cliente = readFileSync(new URL("../../src/lib/ventaServidorCliente.js", import.meta.url), "utf8");

describe("panel de venta: escritor por servidor detrás de la marca", () => {
  it("decide el modo con la feria y la bandera de build", () => {
    expect(panel).toContain("modoVenta(feria, import.meta.env.PUBLIC_VENTAS_SERVIDOR)");
  });
  it("en modo servidor llama a la función con la clave del intento", () => {
    expect(panel).toMatch(/registrarVentaServidor\(\s*solicitudVentaServidor\(/);
    expect(panel).toContain("idempotencyKey: ventaIdDelIntento(puestosAVender, ventaData)");
  });
  it("modo bloqueado: no se intenta escribir", () => {
    expect(panel).toContain("throw new Error(MENSAJE_VENTA_SERVIDOR_NO_HABILITADA)");
  });
  it("el escritor del navegador sigue siendo el camino por defecto", () => {
    expect(panel).toContain("await registrarVentasConCupo(");
  });
  it("en modo servidor el panel no escribe una segunda bitácora venta_registrada", () => {
    expect(panel).toMatch(/if \(!esSobrescritura && !ventaPorServidor && puestosAVender\.length > 0\)/);
  });
  it("el cliente exige App Check fuera de emuladores, usa la región compartida y el emulador", () => {
    expect(cliente).toContain("obtenerAppCheck()");
    expect(cliente).toContain("getFunctions(baseFirebase.default, REGION_FUNCIONES)");
    expect(cliente).toContain('httpsCallable(funciones, "registrarVenta"');
    expect(cliente).toContain("connectFunctionsEmulator");
  });
});
```

**Verificación**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 5 --rojo 'cd app && npx vitest run tests/unit/ventaServidor.test.js tests/unit/ventaServidorPanel.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 5 'cd app && npx vitest run tests/unit/ventaServidor.test.js tests/unit/ventaServidorPanel.test.js tests/unit/cabecerasCsp.test.js tests/unit/cabeceras.test.js tests/unit/integracionPr6.test.js && npm run test:unit && npm run build'
```
Salida esperada: los dos archivos nuevos en verde (16 tests), CSP en verde, `test:unit` sin fallos nuevos y
`npm run build` termina con exit 0.

**Criterios de aceptación**
- Sin `ventaServidor: true` en la feria, el panel ejecuta exactamente el mismo código que antes.
- En modo servidor no hay escritura cliente de puesto/cupo/comprador ni bitácora `venta_registrada`.
- Commit: `feat(panel): venta por servidor detras de ventaServidor y PUBLIC_VENTAS_SERVIDOR` con
  `git commit --only -- app/src/lib/ventaServidor.js app/src/lib/ventaServidorCliente.js app/src/components/GestionPuestos.jsx app/firebase.json app/tests/unit/cabecerasCsp.test.js app/tests/unit/ventaServidor.test.js app/tests/unit/ventaServidorPanel.test.js`.

## Tarea 6 — Despliegue preparado (sin activar), documentación y verificación final

**Archivos**
- `app/firebase.json`: agregar al nivel raíz
  ```json
  "functions": [{
    "source": "functions",
    "codebase": "default",
    "runtime": "nodejs22",
    "ignore": ["node_modules", ".git", "firebase-debug.log", "firebase-debug.*.log", "*.local", ".env*", "tests", "scripts", "vitest.config.mjs"],
    "predeploy": ["node \"$RESOURCE_DIR/scripts/copiarCompartido.mjs\" --verificar"]
  }]
  ```
  y en `emulators`: `"functions": { "port": 5155 }`.
- `.github/workflows/ci-cd.yml` (sin agregar jobs, sin tocar `if:` del job deploy ni la línea
  `run: rm -rf node_modules dist .astro`):
  1. Job `test`, después del paso "Tests de reglas Firestore (emulador)":
     ```yaml
           - name: Instalar dependencias de funciones
             run: rm -rf functions/node_modules && npm ci --prefix functions
           - name: Tests de funciones (emulador de auth, firestore y functions)
             run: npm run test:funciones
     ```
  2. Job `build`, en `env`: `PUBLIC_VENTAS_SERVIDOR: "${{ github.event_name == 'pull_request' && 'false' || vars.PUBLIC_VENTAS_SERVIDOR }}"`.
  3. Job `deploy`, nuevo paso entre "Constancia de reglas aplicadas" y "Borrar credencial temporal":
     ```yaml
           - name: Desplegar funciones
             # Requiere plan Blaze. Apagado por defecto: solo corre con la variable de repo DEPLOY_FUNCTIONS en 'true'.
             if: vars.DEPLOY_FUNCTIONS == 'true'
             env:
               FIREBASE_PROJECT_ID: "${{ secrets.FIREBASE_PROJECT_ID }}"
               PUBLIC_FIREBASE_PROJECT_ID: "${{ secrets.PUBLIC_FIREBASE_PROJECT_ID }}"
               GOOGLE_APPLICATION_CREDENTIALS: "${{ runner.temp }}/firebase-service-account.json"
             run: |
               set -euo pipefail
               if [ -z "${FIREBASE_PROJECT_ID:-}" ] || [ "$FIREBASE_PROJECT_ID" != "$PUBLIC_FIREBASE_PROJECT_ID" ]; then
                 echo "::error::Proyecto de funciones vacío o distinto del de la app"
                 exit 1
               fi
               test -s "$GOOGLE_APPLICATION_CREDENTIALS"
               npm ci --prefix functions --ignore-scripts
               npx --yes firebase-tools@15.34.0 deploy --only functions \
                 --project "$FIREBASE_PROJECT_ID" \
                 --non-interactive
     ```
- Crear `docs/venta-servidor.md` (corto, operativo): qué hace `registrarVenta`; contrato de solicitud,
  respuesta y la tabla de códigos (`details.codigo` → HTTP); región `southamerica-west1` y la condición de
  comprobar la ubicación de Firestore antes de activar; cómo se prueba App Check (`enforceAppCheck` en
  producción, `FUNCTIONS_EMULATOR` en emulador, prueba del handler con `exigirAppCheck`); MFA y
  `VENTAS_EXIGIR_MFA`; activación por pasos: (1) plan Blaze, (2) variable de repo `DEPLOY_FUNCTIONS=true` y
  roles de la service account para desplegar funciones, (3) despliegue manual por `workflow_dispatch`,
  (4) `PUBLIC_VENTAS_SERVIDOR=true` y nuevo despliegue de hosting, (5) un devs pone
  `ferias/{id}.ventaServidor = true` en una feria de prueba; rollback: devs pone `ventaServidor: false`
  (vuelve el escritor del navegador, nunca dos a la vez); `operaciones_venta` sin retención todavía.
- Crear `app/tests/unit/despliegueFunciones.test.js` (abajo).

**Test (escribir primero)** — `app/tests/unit/despliegueFunciones.test.js`
```js
import { describe, it, expect } from "vitest";
import { readFileSync, existsSync } from "node:fs";

const leer = (ruta) => readFileSync(new URL(ruta, import.meta.url), "utf8");
const WORKFLOW = leer("../../../.github/workflows/ci-cd.yml");
const firebaseJson = JSON.parse(leer("../../firebase.json"));
const firebaseTest = JSON.parse(leer("../../firebase.test.json"));
const paquete = JSON.parse(leer("../../package.json"));
const paqueteFunciones = JSON.parse(leer("../../functions/package.json"));

function bloqueJob(texto, nombre) {
  const cab = new RegExp(`^  ${nombre}:[ \\t]*$`, "m").exec(texto);
  if (!cab) return "";
  const resto = texto.slice(cab.index + cab[0].length);
  const fin = resto.search(/^  [A-Za-z_][\w-]*:[ \t]*$/m);
  return cab[0] + (fin === -1 ? resto : resto.slice(0, fin));
}
const pasos = (bloque) => bloque.split(/^      - (?=name:|uses:)/m).slice(1);

describe("funciones: configuración de Firebase", () => {
  it("firebase.json declara la fuente functions con Node 22 y verifica la copia compartida antes de desplegar", () => {
    const f = firebaseJson.functions[0];
    expect(f).toMatchObject({ source: "functions", codebase: "default", runtime: "nodejs22" });
    expect(f.predeploy).toEqual(['node "$RESOURCE_DIR/scripts/copiarCompartido.mjs" --verificar']);
    expect(f.ignore).toEqual(expect.arrayContaining(["node_modules", "tests", "scripts", ".env*"]));
    expect(firebaseJson.emulators.functions.port).toBe(5155);
  });
  it("firebase.test.json levanta auth y functions en puertos propios", () => {
    expect(firebaseTest.emulators.firestore.port).toBe(8380);
    expect(firebaseTest.emulators.auth.port).toBe(9380);
    expect(firebaseTest.emulators.functions.port).toBe(5380);
    expect(firebaseTest.functions[0].source).toBe("functions");
  });
  it("versiones exactas en functions/package.json, Node 22 y lockfile", () => {
    expect(paqueteFunciones.engines.node).toBe("22");
    for (const v of Object.values({ ...paqueteFunciones.dependencies, ...paqueteFunciones.devDependencies })) expect(v).toMatch(/^\d+\.\d+\.\d+$/);
    expect(paqueteFunciones.dependencies["firebase-functions"]).toBeTruthy();
    expect(paqueteFunciones.dependencies["firebase-admin"]).toBeTruthy();
    expect(existsSync(new URL("../../functions/package-lock.json", import.meta.url))).toBe(true);
  });
  it("test:funciones corre los unitarios y el emulador con auth, firestore y functions", () => {
    expect(paquete.scripts["test:funciones"]).toContain("firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore,functions --project demo-venta-puestos");
    expect(paquete.scripts["test:unit"]).toBe("vitest run tests/unit");
  });
});

describe("funciones: CI y despliegue", () => {
  it("el job test instala las dependencias de funciones y corre test:funciones después de las reglas", () => {
    const t = bloqueJob(WORKFLOW, "test");
    const iReglas = t.indexOf("npm run test:reglas");
    const iInstalar = t.indexOf("npm ci --prefix functions");
    const iFunciones = t.indexOf("npm run test:funciones");
    expect(iReglas).toBeGreaterThan(-1);
    expect(iInstalar).toBeGreaterThan(iReglas);
    expect(iFunciones).toBeGreaterThan(iInstalar);
  });
  it("el deploy de funciones es un PASO del job deploy, condicionado a vars.DEPLOY_FUNCTIONS == 'true'", () => {
    const ps = pasos(bloqueJob(WORKFLOW, "deploy"));
    const i = ps.findIndex((p) => p.startsWith("name: Desplegar funciones\n"));
    expect(i).toBeGreaterThan(-1);
    const paso = ps[i];
    expect(paso).toContain("if: vars.DEPLOY_FUNCTIONS == 'true'");
    expect(paso).toContain("firebase-tools@15.34.0 deploy --only functions");
    expect(paso).toContain("npm ci --prefix functions --ignore-scripts");
    expect(paso).not.toMatch(/continue-on-error|\|\| true/);
    const iHosting = ps.findIndex((p) => p.startsWith("name: Desplegar\n"));
    const iBorrar = ps.findIndex((p) => p.startsWith("name: Borrar credencial temporal\n"));
    expect(i).toBeGreaterThan(iHosting);
    expect(i).toBeLessThan(iBorrar);
  });
  it("el deploy de hosting y reglas no cambia y es el único otro deploy", () => {
    expect(WORKFLOW).toContain("firebase-tools@15.34.0 deploy --only hosting,firestore:rules");
    expect(WORKFLOW.match(/deploy --only [^\n]*functions/g)).toHaveLength(1);
  });
  it("el build recibe PUBLIC_VENTAS_SERVIDOR, apagado en los PR", () => {
    expect(bloqueJob(WORKFLOW, "build")).toContain(`PUBLIC_VENTAS_SERVIDOR: "\${{ github.event_name == 'pull_request' && 'false' || vars.PUBLIC_VENTAS_SERVIDOR }}"`);
  });
  it("la documentación de activación cubre Blaze, App Check, MFA y el rollback", () => {
    const doc = leer("../../../docs/venta-servidor.md");
    for (const t of ["Blaze", "DEPLOY_FUNCTIONS", "PUBLIC_VENTAS_SERVIDOR", "ventaServidor", "App Check", "FUNCTIONS_EMULATOR", "VENTAS_EXIGIR_MFA", "southamerica-west1", "rollback"]) {
      expect(doc, t).toContain(t);
    }
  });
});
```

**Verificación (incluye la final)**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 6 --rojo 'cd app && npx vitest run tests/unit/despliegueFunciones.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor 6 'cd app && npx vitest run tests/unit/despliegueFunciones.test.js tests/unit/ci.test.js tests/unit/ciAislamiento.test.js tests/unit/ciPoliticaRunners.test.js tests/unit/cabecerasCsp.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor final 'cd app && npm run test:unit && npm run test:reglas && npm run test:funciones && node functions/scripts/copiarCompartido.mjs --verificar && npm run build'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-servidor final 'git status --short && git diff --stat 9201592..HEAD'
```
Salida esperada: `despliegueFunciones` y los tests de CI existentes en verde; en la verificación final,
`test:unit`, `test:reglas` y `test:funciones` sin fallos nuevos respecto de la línea base, `--verificar`
sin diferencias, `npm run build` con exit 0; `git status` limpio y el diff solo con los archivos de las
Tareas 1-6. Ejecutar la verificación final fuera de la franja 02:00-04:01 UTC (ahí se omiten las ventas
exitosas).

**Criterios de aceptación**
- Sin `vars.DEPLOY_FUNCTIONS == 'true'` el pipeline hace exactamente lo de hoy en el deploy.
- Ningún secreto nuevo en el repo; el paso de funciones reutiliza la credencial temporal ya existente.
- Commit: `ci(funciones): prepara despliegue opcional de funciones y documenta la activacion` con
  `git commit --only -- app/firebase.json .github/workflows/ci-cd.yml docs/venta-servidor.md app/tests/unit/despliegueFunciones.test.js`.

## Fuera de alcance

- Activar Blaze, desplegar funciones, encender `ventaServidor` en cualquier feria de producción o fijar
  `PUBLIC_VENTAS_SERVIDOR`/`DEPLOY_FUNCTIONS` en GitHub.
- Correcciones, anulaciones, pagos, códigos de autorización, fichas `personas` y asignación de
  inscripciones: siguen escritas por el navegador como hoy (la ficha valida contra el puesto, que la función
  escribe con la misma forma).
- Rate limiting por operador/feria, `consumeAppCheckToken` (tokens de un solo uso) y retención/TTL de
  `operaciones_venta`.
- Validar la matriz completa con `validarReglasPrecios` en el servidor (hoy el panel tampoco lo hace al
  vender; agregarlo podría frenar ventas con matrices legadas). Cambiar la regla "el sector del precio es el
  del primer puesto".
- UI para encender la marca (la cambia devs desde consola o script).
- Compactar o reescribir reglas, el presupuesto de 1000 expresiones y quitar el escritor del navegador.
- Laravel / `ferias-api-graneros` y Webpay.
- E2E en navegador del panel en modo servidor (requiere emulador de funciones en el entorno de desarrollo y
  App Check; queda para la activación).
- Corregir fallos de la línea base que existan antes de la Tarea 1.

PLAN_LISTO
