# Plan: Crear una feria nueva copiando otra o desde una plantilla guardada (callables `adminCrearFeriaDesdePlantilla` y `adminGuardarPlantilla`)

Slug: `vp-plantillas-feria`. Repo `muni-graneros/venta-puestos` (Municipalidad de Graneros). Cumple ADR-001
(`/home/cesar/Dev/reports/muni/ferias-20261106/ADR-001-backend-funciones.md`).

## Instrucciones al constructor (obligatorias)

- **Worktree propio** (no tocar el de `vp-venta-servidor`):
  ```bash
  git -C /home/cesar/Dev/muni/venta-puestos worktree add -b feature/claude-plantillas-feria-20261106 \
    /home/cesar/Dev/muni/.worktrees/vp-plantillas-feria-20261106 feature/claude-venta-servidor-20261106
  cd /home/cesar/Dev/muni/.worktrees/vp-plantillas-feria-20261106 && git log --oneline -1   # debe mostrar 12d0984 o un descendiente
  cd app && npm ci && npm --prefix functions ci
  ```
  Si `git worktree add` falla, **detente**: no sigas en un directorio común (memoria: un worktree fallido deja que
  `git -C` caiga en el checkout principal). `sesion tomar . "vp-plantillas-feria"` al empezar.
- **Scripts de emulador** (el 8380 lo ocupa un contenedor ajeno). Copia los de la rama base fuera del repo:
  ```bash
  D=/tmp/claude-1000/vp-plantillas-feria; mkdir -p $D
  for s in emu-exec.sh funciones-emu.sh comparar-reglas.sh; do
    sed -e 's#/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106#/home/cesar/Dev/muni/.worktrees/vp-plantillas-feria-20261106#g' \
        -e 's#/tmp/claude-1000/vp-venta-servidor#/tmp/claude-1000/vp-plantillas-feria#g' \
        /tmp/claude-1000/vp-venta-servidor/$s > $D/$s; done
  # Línea base de reglas ANTES de cualquier cambio (fallos preexistentes, no se arreglan aquí):
  cd /home/cesar/Dev/muni/.worktrees/vp-plantillas-feria-20261106/app
  bash $D/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" > $D/base.log 2>&1 || true
  sed 's/\x1b\[[0-9;]*m//g' $D/base.log | grep -E '^ ?FAIL ' | sed -E 's/^ ?//' | sort -u > $D/fallos-base.txt
  ```
  Todo emulador corre bajo `flock /tmp/claude-1000/emulador-ferias.lock` (ya lo hacen los scripts).
- Registrar **cada** verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-plantillas-feria <N|final> [--rojo] '<cmd>'`
  (primero `--rojo` con el test nuevo fallando, después en verde).
- Commits por tarea: `git add <rutas nuevas exactas>` y luego `git commit --only -- <rutas>`; mensajes en español,
  convencionales (`feat(funciones): …`, `test(reglas): …`), **sin atribución a IA**. No hay dependencias nuevas; si
  alguna hiciera falta, versión exacta con `npm view <paquete> version` (no la agregues sin pasar por el arquitecto).
- No toques `app/src/lib/ventaServidorCliente.js`, `app/functions/src/venta/**` (salvo importar `idOperacion`) ni la
  ruta de venta de `firestore.rules`. No edites la skill ni `~/.claude/**`.

## Diagnóstico

Cómo se crea hoy una feria (todo desde el navegador, protegido solo por Rules):

- `app/src/components/GestionFerias.jsx:770-912` `handleSubmit`: valida en el cliente (`validarAgendaPagos` :808,
  `validarConfiguracionFeria` :819), arma `dataToSave` con `Timestamp.fromDate(new Date(y, m-1, d, 12))` (:825-852) y
  llama a `crearFeriaConTarifa` (:886); después escribe el espejo público (`actualizarEspejoPublico` :742-766) y dos
  entradas de `historial` con `registrarHistorial` (:889-903). Tres escrituras separadas: si falla la segunda, la feria
  queda sin espejo o sin auditoría.
- `app/src/hooks/useFirestore.js:1192-1216` `crearFeriaConTarifa`: `writeBatch` con `ferias/{id}` y, si nace con tarifa,
  `tarifaVersion: 1` + `ferias/{id}/tarifas/1` `{version, antes: vacía, despues, por, en}`. Ese es el contrato que la
  función debe reproducir (lo exige `tarifaInicialRegistrada`, `app/firestore.rules:1013-1020`).
- `app/src/lib/configuracionFeria.js:252-265` `validarConfiguracionFeria`: validador puro (sin imports) de sectores,
  rubros, tiposProcedencia, agenda y precios. Se reutiliza en servidor.
- `app/src/lib/agendaPagos.js:39-64` `validarAgendaPagos`; las fechas de la agenda son días calendario `YYYY-MM-DD`
  (`:1-2`), así que desplazarlas es aritmética de días UTC, sin husos.
- `app/src/lib/tarifas.js:9-11` `tarifaDe` (puro).
- Puestos: la grilla se **genera** de `sectores` (`useFirestore.js:931-960`, `generarPuestosDesdeSectores`); los
  documentos de `ferias/{id}/puestos` son solo estado de venta → no se copian. Los puestos agregados a mano viven en
  `ferias/{id}/puestos_extra/{sectorSlug_numero}` con `{numero, sector, estado:"disponible", createdAt ISO, esExtra:true}`
  (`useFirestore.js:1107-1131`, id = `sector.toLowerCase().replace(/\s+/g,"_").replace("sector_","")+"_"+numero`) → se
  copian como definiciones, disponibles y sin venta.
- Campos que el cliente puede volver a editar después: `clavesFeriaAutorizadas` (`app/firestore.rules:157-168`). La
  feria creada por la función **no puede llevar ninguna otra clave** o la edición posterior desde el panel será
  rechazada (`hasOnly`). `ventaServidor` solo lo cambia devs (`:185-189`): no se copia.
- Tenant: `municipioId` / `tenantId` del usuario y de la feria; una feria sin municipio es «legado» y la ve cualquiera
  (`app/firestore.rules:70-84`). Permiso fino `gestion_ferias` (`:94-101`). La función de venta ya implementa el mismo
  criterio en `app/functions/src/venta/nucleo.js:136-152` (`verificarPerfil`).
- Patrón de función: núcleo puro + handler inyectable (`app/functions/src/venta/registrarVenta.js:10-127`), errores con
  `codigo` (`nucleo.js:57-63`, `369-374`), sesión/App Check/MFA (`nucleo.js:123-133`), exportación en
  `app/functions/src/index.js:31-38`. Código puro compartido por copia verificada:
  `app/functions/scripts/copiarCompartido.mjs:12` (`ENTRADAS`) y `app/tests/unit/compartidoFunciones.test.js:14`
  (hoy exige un cierre de **16** archivos).
- Historial: catálogo de etiquetas `app/src/components/Historial.jsx:62-80` y grupo «Ferias» `:220-224`.
- Lectura de colecciones nuevas: el comodín `app/firestore.rules:1745-1747` niega todo; `plantillas_feria` necesita
  una regla de **lectura** por tenant (escritura denegada).
- «Configuración de formulario»: **no existe hoy** por feria (grep de `configuracionFormulario|formulario_config|
  plantillas_feria` en `app/src` sin resultados; el espejo `inscripciones_publicas/{id}` solo lleva campos derivados,
  `app/src/lib/inscritos.js:150-196` y `app/firestore.rules:1444-1462`). La función crea el espejo de la feria nueva
  cerrado (`abierta:false`); copiar una configuración de formulario queda fuera de alcance hasta que exista.
- Bandera `PUBLIC_FUNCIONES_ACTIVAS` y cliente genérico `funcionesCliente.js`: no existen en esta base (solo
  `ventaServidorCliente.js:1-24`, fijo a `registrarVenta`).

Decisiones (no reabrir):
1. La feria nueva nace **desactivada** (`activa:false`) y con inscripciones **cerradas**: se revisa antes de operar.
2. «Versión vigente» de la matriz = `precios`/`preciosRubros` actuales del documento de la feria; la feria nueva
   empieza en `tarifaVersion: 1` con su registro `tarifas/1` (`antes` vacío). El historial de tarifas no se copia.
3. Desplazamiento = días entre la fecha de inicio de origen y la nueva; se aplica a cada bloque de la agenda, a
   `fechaFin` (misma duración) y a `fechaLlegada` (mismo desfase). Las fechas se guardan como instante
   `YYYY-MM-DDT15:00:00Z` (mediodía en UTC-3, 11:00 en UTC-4: siempre el mismo día en Chile).
4. Permiso: `devs`, o `admin` activo con `gestion_ferias` en `permisos` (el brief lo fija; el alias
   `configurar_ferias` de las Rules **no** autoriza aquí). Tenant: feria de origen del mismo municipio o legado (sin
   municipio); plantilla **estrictamente** del mismo municipio. La feria nueva hereda el municipio del usuario (o, para
   devs sin municipio, el del origen).
5. Las plantillas se guardan **desde una feria existente** (el cliente no envía contenido arbitrario): menos
   superficie de inyección.
6. Idempotencia por `idempotencyKey` en `operaciones_admin/{sha256(uid:clave)}` (colección solo Admin SDK).
7. Tope de 400 puestos extra por copia (la transacción escribe feria + tarifa + espejo + extras + 2-3 historial + op).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son dos funciones con núcleo puro y handler inyectable que ya
  siguen el patrón existente de `registrarVenta`; no hay tres variantes ni acoplamiento probado que justifiquen
  Factory/Strategy/Template Method.

## Tarea 1 — Núcleo puro compartido `plantillaFeria.js` (UI y funciones)

Archivos:
- Nuevo `app/src/lib/plantillaFeria.js` (puro: solo importa `./configuracionFeria.js` y `./agendaPagos.js`).
- `app/functions/scripts/copiarCompartido.mjs:12`: `ENTRADAS` agrega `"plantillaFeria.js"` y `"tarifas.js"` al final.
- Ejecutar `npm --prefix functions run copiar-compartido` (genera `functions/compartido/plantillaFeria.js`,
  `configuracionFeria.js`, `tarifas.js`).
- `app/tests/unit/compartidoFunciones.test.js:13-14`: la lista de dependencias agrega `"plantillaFeria.js"`,
  `"configuracionFeria.js"`, `"tarifas.js"` y `toHaveLength(16)` pasa a `toHaveLength(19)`.
- Nuevo test `app/tests/unit/plantillaFeria.test.js`.

Contrato exacto de `app/src/lib/plantillaFeria.js`:

```js
export const VERSION_PLANTILLA = 1;
export const LIMITE_PUESTOS_EXTRA = 400;
export const MAX_NOMBRE = 120;
export const NO_SE_COPIA = Object.freeze(["Ventas y pagos", "Compradores", "Inscripciones", "Reservas", "Cupos diarios", "Historial", "Vendedores asignados"]);
export const MENSAJES_PLANTILLA = Object.freeze({
  nombre: "Escribe un nombre de hasta 120 caracteres.",
  fechaInicio: "Elige una fecha de inicio válida.",
  origenSinFecha: "La feria de origen no tiene una fecha de inicio válida.",
  plantillaDanada: "La plantilla está vacía o dañada.",
  agendaDesplazada: "La agenda de pagos desplazada no es válida.",
  demasiadosExtra: `La feria tiene más de ${400} puestos agregados a mano: no se puede copiar.`,
});
/** "YYYY-MM-DD" + n días (UTC), o null si la fecha no es un día calendario válido. */
export function sumarDias(iso, dias) {}
/** Días enteros de `desde` a `hasta` (pueden ser negativos), o null si alguna fecha no es válida. */
export function diasEntre(desde, hasta) {}
/** Id del documento de puestos_extra: misma fórmula que agregarNuevoPuesto (useFirestore.js:1110). */
export function idPuestoExtra(sector, numero) {}
/**
 * Contenido de plantilla desde una feria. Solo copia la lista blanca: descripcion, ubicacion, limiteDiario,
 * sectores {nombre,totalPuestos,layout{filas,columnas}?}, rubros, tiposProcedencia, precios, preciosRubros,
 * agendaPagos (normalizada), normasComprobante, más fechaInicioReferencia, duracionDias, desfaseLlegadaDias,
 * puestosExtra [{sector,numero}] (deduplicados, sector existente, numero entero 1..9999, ordenados) y version.
 * Copia profunda (structuredClone/JSON) — nunca comparte referencias con `feria`.
 * @param feria documento de la feria (cualquier forma)
 * @param {{fechaInicio:string, fechaFin?:string|null, fechaLlegada?:string|null, puestosExtra?:Array<{sector,numero}>}} fechas ISO
 * @returns {{valido:boolean, errores:string[], contenido:object|null}}
 */
export function plantillaDesdeFeria(feria, fechas) {}
/**
 * Feria nueva (fechas ISO, sin Timestamps) desde un contenido de plantilla. Claves EXACTAS de `feria`:
 * nombre (recortado), descripcion, ubicacion, limiteDiario, sectores, rubros, tiposProcedencia, precios,
 * preciosRubros, agendaPagos (fechas desplazadas), normasComprobante, fechaInicio, fechaFin (ISO o null),
 * fechaLlegada (ISO o null), activa:false. Valida nombre, fecha, validarAgendaPagos y validarConfiguracionFeria.
 * @returns {{valido, errores, feria, puestosExtra:Array<{id,sector,numero}>, desfaseDias:number|null}}
 */
export function construirFeriaDesdePlantilla(contenido, { nombre, fechaInicio }) {}
/** Conteos para la vista previa. */
export function resumenCopia(contenido) {}
// → { sectores, puestos (suma totalPuestos + extras), puestosExtra, reglasPrecio (precios+preciosRubros),
//     bloquesPago, rubros, tiposProcedencia, limiteDiario, normas:boolean, noSeCopia: NO_SE_COPIA }
```

`limiteDiario`: entero ≥ 0 o, si no lo es, 0. `descripcion`/`ubicacion`/`normasComprobante`: texto o `""`.
Si `validarAgendaPagos` de la agenda desplazada falla, `errores` incluye `MENSAJES_PLANTILLA.agendaDesplazada` y el
primer error del validador; si falla `validarConfiguracionFeria`, se agregan sus errores tal cual.

Test completo `app/tests/unit/plantillaFeria.test.js`:

```js
import { describe, it, expect } from "vitest";
import {
  sumarDias, diasEntre, idPuestoExtra, plantillaDesdeFeria, construirFeriaDesdePlantilla, resumenCopia,
  NO_SE_COPIA, LIMITE_PUESTOS_EXTRA, MENSAJES_PLANTILLA,
} from "../../src/lib/plantillaFeria.js";

const FERIA = {
  nombre: "Feria de Primavera", descripcion: "Temporada", ubicacion: "Plaza", limiteDiario: 50, activa: true,
  municipioId: "graneros", tarifaVersion: 3, ventaServidor: true, createdAt: "marca-creada",
  sectores: [
    { nombre: "Sector Molino", totalPuestos: 10, layout: { filas: 2, columnas: 5 }, vendidos: 4 },
    { nombre: "Sector Plaza", totalPuestos: 4 },
  ],
  rubros: ["Bazar"], tiposProcedencia: ["Local", "Otra Comuna"],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 }],
  preciosRubros: [{ sector: "Sector Plaza", rubro: "Bazar", precios: { Local: 3000, "Otra Comuna": 4000 } }],
  agendaPagos: [
    { id: "b1", fecha: "2026-12-08", cantidad: 2, puestos: ["Sector Molino:1", "Sector Molino:2"] },
    { id: "b2", fecha: "2026-12-09", cantidad: 1, puestos: ["Sector Plaza:1"] },
  ],
  normasComprobante: "1. Llegar temprano.",
};
const FECHAS = { fechaInicio: "2026-12-07", fechaFin: "2026-12-10", fechaLlegada: "2026-12-06" };
const EXTRA = [{ sector: "Sector Molino", numero: 11 }];

describe("fechas de calendario", () => {
  it("suma días cruzando meses, años y bisiestos; rechaza fechas inexistentes", () => {
    expect(sumarDias("2026-12-08", 7)).toBe("2026-12-15");
    expect(sumarDias("2026-02-28", 1)).toBe("2026-03-01");
    expect(sumarDias("2028-02-28", 1)).toBe("2028-02-29");
    expect(sumarDias("2026-12-31", 1)).toBe("2027-01-01");
    expect(sumarDias("2026-12-08", -8)).toBe("2026-11-30");
    expect(sumarDias("2026-02-30", 1)).toBeNull();
    expect(sumarDias("08-12-2026", 1)).toBeNull();
  });
  it("cuenta días entre fechas", () => {
    expect(diasEntre("2026-12-07", "2027-03-07")).toBe(90);
    expect(diasEntre("2026-12-07", "2026-12-06")).toBe(-1);
    expect(diasEntre("x", "2026-01-01")).toBeNull();
  });
});

describe("idPuestoExtra", () => {
  it("usa la misma fórmula que agregarNuevoPuesto", () => {
    expect(idPuestoExtra("Sector Molino", 21)).toBe("molino_21");
    expect(idPuestoExtra("Gastronomía Sur", 3)).toBe("gastronomía_sur_3");
  });
});

describe("plantillaDesdeFeria", () => {
  it("copia solo la lista blanca, sin ventas, tenant, versión ni marcas", () => {
    const r = plantillaDesdeFeria(FERIA, {
      ...FECHAS,
      puestosExtra: [...EXTRA, { sector: "Sector Molino", numero: 11 }, { sector: "Sector Fantasma", numero: 1 }, { sector: "Sector Plaza", numero: 0 }],
    });
    expect(r.valido).toBe(true);
    expect(Object.keys(r.contenido).sort()).toEqual([
      "agendaPagos", "descripcion", "desfaseLlegadaDias", "duracionDias", "fechaInicioReferencia", "limiteDiario",
      "normasComprobante", "precios", "preciosRubros", "puestosExtra", "rubros", "sectores", "tiposProcedencia",
      "ubicacion", "version",
    ]);
    expect(r.contenido.sectores).toEqual([
      { nombre: "Sector Molino", totalPuestos: 10, layout: { filas: 2, columnas: 5 } },
      { nombre: "Sector Plaza", totalPuestos: 4 },
    ]);
    expect(r.contenido).toMatchObject({ fechaInicioReferencia: "2026-12-07", duracionDias: 3, desfaseLlegadaDias: -1, limiteDiario: 50, version: 1 });
    expect(r.contenido.puestosExtra).toEqual(EXTRA);
    const texto = JSON.stringify(r.contenido);
    for (const ajeno of ["municipioId", "tarifaVersion", "ventaServidor", "activa", "createdAt", "vendidos", "Feria de Primavera"]) {
      expect(texto).not.toContain(ajeno);
    }
  });
  it("es una copia profunda", () => {
    const { contenido } = plantillaDesdeFeria(FERIA, FECHAS);
    contenido.precios[0].precio = 1;
    contenido.agendaPagos[0].puestos.push("Sector Plaza:2");
    expect(FERIA.precios[0].precio).toBe(5000);
    expect(FERIA.agendaPagos[0].puestos).toHaveLength(2);
  });
  it("sin fin ni llegada: duración y desfase nulos", () => {
    const { contenido } = plantillaDesdeFeria(FERIA, { fechaInicio: "2026-12-07" });
    expect(contenido.duracionDias).toBeNull();
    expect(contenido.desfaseLlegadaDias).toBeNull();
    expect(contenido.puestosExtra).toEqual([]);
  });
  it("rechaza origen sin fecha y demasiados puestos extra", () => {
    expect(plantillaDesdeFeria(FERIA, { fechaInicio: "2026-13-01" })).toMatchObject({ valido: false, contenido: null, errores: [MENSAJES_PLANTILLA.origenSinFecha] });
    const muchos = Array.from({ length: LIMITE_PUESTOS_EXTRA + 1 }, (_, i) => ({ sector: "Sector Molino", numero: i + 11 }));
    const r = plantillaDesdeFeria(FERIA, { ...FECHAS, puestosExtra: muchos });
    expect(r.valido).toBe(false);
    expect(r.errores).toContain(`La feria tiene más de ${LIMITE_PUESTOS_EXTRA} puestos agregados a mano: no se puede copiar.`);
  });
});

describe("construirFeriaDesdePlantilla", () => {
  const { contenido } = plantillaDesdeFeria(FERIA, { ...FECHAS, puestosExtra: EXTRA });

  it("desplaza agenda, fin y llegada; nace desactivada; claves exactas; no muta la plantilla", () => {
    const r = construirFeriaDesdePlantilla(contenido, { nombre: "  Feria de Verano  ", fechaInicio: "2027-03-07" });
    expect(r.valido).toBe(true);
    expect(r.errores).toEqual([]);
    expect(r.desfaseDias).toBe(90);
    expect(r.feria.agendaPagos.map((b) => b.fecha)).toEqual(["2027-03-08", "2027-03-09"]);
    expect(r.feria).toMatchObject({ nombre: "Feria de Verano", fechaInicio: "2027-03-07", fechaFin: "2027-03-10", fechaLlegada: "2027-03-06", activa: false, limiteDiario: 50 });
    expect(r.feria.precios).toEqual(FERIA.precios);
    expect(r.feria.preciosRubros).toEqual(FERIA.preciosRubros);
    expect(r.puestosExtra).toEqual([{ id: "molino_11", sector: "Sector Molino", numero: 11 }]);
    expect(Object.keys(r.feria).sort()).toEqual([
      "activa", "agendaPagos", "descripcion", "fechaFin", "fechaInicio", "fechaLlegada", "limiteDiario", "nombre",
      "normasComprobante", "precios", "preciosRubros", "rubros", "sectores", "tiposProcedencia", "ubicacion",
    ]);
    expect(contenido.agendaPagos[0].fecha).toBe("2026-12-08");
  });
  it("sin duración ni desfase: fin y llegada nulos", () => {
    const sinFechas = plantillaDesdeFeria(FERIA, { fechaInicio: "2026-12-07" }).contenido;
    const r = construirFeriaDesdePlantilla(sinFechas, { nombre: "X", fechaInicio: "2027-01-10" });
    expect(r.feria.fechaFin).toBeNull();
    expect(r.feria.fechaLlegada).toBeNull();
  });
  it("valida nombre, fecha y contenido", () => {
    expect(construirFeriaDesdePlantilla(contenido, { nombre: "", fechaInicio: "2027-03-07" }).errores).toContain(MENSAJES_PLANTILLA.nombre);
    expect(construirFeriaDesdePlantilla(contenido, { nombre: "x".repeat(121), fechaInicio: "2027-03-07" }).errores).toContain(MENSAJES_PLANTILLA.nombre);
    expect(construirFeriaDesdePlantilla(contenido, { nombre: "Ok", fechaInicio: "2027-02-30" }).errores).toContain(MENSAJES_PLANTILLA.fechaInicio);
    expect(construirFeriaDesdePlantilla(null, { nombre: "Ok", fechaInicio: "2027-03-07" }).errores).toEqual([MENSAJES_PLANTILLA.plantillaDanada]);
    const danado = { ...contenido, precios: [{ sector: "Inexistente", desde: 1, hasta: 2, precio: 10 }] };
    const r = construirFeriaDesdePlantilla(danado, { nombre: "Ok", fechaInicio: "2027-03-07" });
    expect(r.valido).toBe(false);
    expect(r.errores).toContain("precios[0].sector no pertenece al catálogo.");
  });
});

describe("resumenCopia", () => {
  it("cuenta lo que se copia y lista lo que no", () => {
    const { contenido } = plantillaDesdeFeria(FERIA, { ...FECHAS, puestosExtra: EXTRA });
    expect(resumenCopia(contenido)).toEqual({
      sectores: 2, puestos: 15, puestosExtra: 1, reglasPrecio: 2, bloquesPago: 2, rubros: 1, tiposProcedencia: 2,
      limiteDiario: 50, normas: true, noSeCopia: NO_SE_COPIA,
    });
    expect(NO_SE_COPIA).toEqual(["Ventas y pagos", "Compradores", "Inscripciones", "Reservas", "Cupos diarios", "Historial", "Vendedores asignados"]);
  });
});
```

Verificación:
```bash
cd app && npx vitest run tests/unit/plantillaFeria.test.js tests/unit/compartidoFunciones.test.js
```
Esperado: rojo antes (módulo inexistente / cierre 16), verde después: `Test Files  2 passed`.
`npm --prefix functions run verificar-compartido` sale 0.

Criterios: módulo sin imports de Firebase/React ni `import.meta`; copia byte a byte en `functions/compartido/`.

## Tarea 2 — Núcleo de las funciones administrativas `functions/src/plantillas/nucleo.js`

Archivos: nuevo `app/functions/src/plantillas/nucleo.js`; nuevo test `app/functions/tests/unit/plantillasNucleo.test.js`.

Contrato exacto:

```js
import { createHash } from "node:crypto";
export { idOperacion } from "../venta/nucleo.js";
export const ESTADO_HTTP = Object.freeze({ no_autorizado: "unauthenticated", sin_permiso: "permission-denied", validacion: "invalid-argument", no_encontrada: "not-found", idempotencia_conflicto: "aborted", servicio: "unavailable" });
export const MENSAJES = Object.freeze({
  no_autorizado: "Inicia sesión para gestionar ferias.",
  sin_permiso: "No tienes permiso para gestionar ferias.",
  validacion: "Los datos no son válidos.",
  no_encontrada: "No se encontró la feria o la plantilla de origen.",
  idempotencia_conflicto: "Esta solicitud ya se usó con otros datos. Cierra el diálogo y vuelve a intentarlo.",
  servicio: "El servicio no está disponible. Intenta de nuevo en unos minutos.",
});
export class ErrorPlantilla extends Error { /* name "ErrorPlantilla", propiedad `codigo` (nunca `code`) */ }
export function verificarSesionAdmin(request, { exigirMfa, exigirAppCheck }) // → { uid, email }
//   sin uid → no_autorizado MENSAJES.no_autorizado; exigirAppCheck && !request.app → no_autorizado
//   "La aplicación no pudo verificarse. Recarga la página."; exigirMfa && !token.firebase.sign_in_second_factor →
//   no_autorizado "Se requiere verificación en dos pasos para gestionar ferias."
export function tenantDe(documento) // municipioId ?? tenantId ?? "" (solo strings)
export function verificarGestor(perfil) // → { rol, tenant }; devs activo; admin activo con "gestion_ferias"; resto sin_permiso
export function verificarFeriaOrigen(gestor, feria) // null → no_encontrada; devs ok; tenant feria "" ok; distinto → sin_permiso
export function verificarPlantilla(gestor, plantilla) // null → no_encontrada; devs ok; tenant distinto (incl. "") → sin_permiso
export function tenantNuevaFeria(gestor, origen) // gestor.tenant || tenantDe(origen)
export function validarSolicitudGuardar(data) // claves {feriaId, nombre, plantillaId?, idempotencyKey} → { feriaId, nombre (trim), plantillaId|null, idempotencyKey }
export function validarSolicitudCrear(data) // claves {origen:{tipo:"feria"|"plantilla", id}, nombre, fechaInicio, idempotencyKey} → normalizado
export function hashCanonico(valor) // sha256 hex de JSON canónico (claves ordenadas, undefined omitido)
export function isoDeFechaFeria(valor) // "YYYY-MM-DD" en America/Santiago desde string ISO, Date o {toDate()}; si no, null
export function mediodia(iso) // new Date(Date.UTC(a, m-1, d, 15))
export function documentoHistorial({ tipo, descripcion, perfil, uid, email, detalles, marca })
export function aHttpsError(error, HttpsError) // ErrorPlantilla → su estado y details {codigo}; otro → unavailable/servicio sin mensaje
```
Ids: `FERIA_ID = /^[A-Za-z0-9_-]{1,128}$/` (feriaId, plantillaId, origen.id), clave `/^[A-Za-z0-9_-]{16,128}$/`.
Errores de validación: clave desconocida → `Dato no válido en la solicitud: <clave>.` (solo si la clave cumple
`/^[A-Za-z][A-Za-z0-9_]{0,39}$/`, si no `MENSAJES.validacion`); nombre → `MENSAJES_PLANTILLA.nombre`; fecha →
`MENSAJES_PLANTILLA.fechaInicio` (importados de `../../compartido/plantillaFeria.js`; `fechaCalendarioValida` de
`../../compartido/agendaPagos.js`). `documentoHistorial` usa `nombreUsuarioSeguro` de `../../compartido/nombreUsuario.js`.

Test completo `app/functions/tests/unit/plantillasNucleo.test.js`:

```js
import { describe, it, expect } from "vitest";
import * as P from "../../src/plantillas/nucleo.js";

class FakeHttpsError extends Error {
  constructor(code, message, details) { super(message); this.code = code; this.details = details; }
}
const CLAVE = "clave-0000000000000001";
const req = ({ uid = "u1", mfa = true, app = true, data } = {}) => ({
  auth: uid ? { uid, token: { email: `${uid}@prueba.invalid`, firebase: mfa ? { sign_in_second_factor: "phone" } : {} } } : undefined,
  app: app ? { appId: "x" } : undefined,
  data,
});
const fallo = (fn) => { try { fn(); return null; } catch (e) { return { codigo: e.codigo, mensaje: e.message, tipo: e.name }; } };
const ESTRICTO = { exigirMfa: true, exigirAppCheck: true };

describe("verificarSesionAdmin", () => {
  it("exige sesión, App Check y segundo factor", () => {
    expect(fallo(() => P.verificarSesionAdmin(req({ uid: null }), ESTRICTO))).toEqual({ codigo: "no_autorizado", mensaje: "Inicia sesión para gestionar ferias.", tipo: "ErrorPlantilla" });
    expect(fallo(() => P.verificarSesionAdmin(req({ app: false }), ESTRICTO)).mensaje).toBe("La aplicación no pudo verificarse. Recarga la página.");
    expect(fallo(() => P.verificarSesionAdmin(req({ mfa: false }), ESTRICTO)).mensaje).toBe("Se requiere verificación en dos pasos para gestionar ferias.");
    expect(P.verificarSesionAdmin(req({ mfa: false, app: false }), { exigirMfa: false, exigirAppCheck: false })).toEqual({ uid: "u1", email: "u1@prueba.invalid" });
  });
});

describe("verificarGestor", () => {
  it("devs o admin activo con gestion_ferias; el resto no", () => {
    expect(P.verificarGestor({ rol: "devs", activo: true })).toEqual({ rol: "devs", tenant: "" });
    expect(P.verificarGestor({ rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "graneros" })).toEqual({ rol: "admin", tenant: "graneros" });
    expect(P.verificarGestor({ rol: "admin", permisos: ["gestion_ferias"], tenantId: "rancagua" })).toEqual({ rol: "admin", tenant: "rancagua" });
    for (const perfil of [
      null,
      { rol: "admin", activo: true, permisos: [] },
      { rol: "admin", activo: true, permisos: ["configurar_ferias"] },
      { rol: "admin", activo: false, permisos: ["gestion_ferias"] },
      { rol: "vendedor", activo: true, permisos: ["gestion_ferias"] },
      { rol: "alcalde", activo: true, permisos: ["gestion_ferias"] },
    ]) {
      expect(fallo(() => P.verificarGestor(perfil))?.codigo, JSON.stringify(perfil)).toBe("sin_permiso");
    }
  });
});

describe("tenant", () => {
  const admin = { rol: "admin", tenant: "graneros" };
  const devs = { rol: "devs", tenant: "" };
  it("feria de origen: mismo municipio o legado", () => {
    expect(fallo(() => P.verificarFeriaOrigen(admin, null))?.codigo).toBe("no_encontrada");
    expect(fallo(() => P.verificarFeriaOrigen(admin, { municipioId: "rancagua" }))?.codigo).toBe("sin_permiso");
    expect(fallo(() => P.verificarFeriaOrigen(admin, { tenantId: "rancagua" }))?.codigo).toBe("sin_permiso");
    expect(fallo(() => P.verificarFeriaOrigen(admin, { municipioId: "graneros" }))).toBeNull();
    expect(fallo(() => P.verificarFeriaOrigen(admin, {}))).toBeNull();
    expect(fallo(() => P.verificarFeriaOrigen(devs, { municipioId: "rancagua" }))).toBeNull();
  });
  it("plantilla: estrictamente del mismo municipio", () => {
    expect(fallo(() => P.verificarPlantilla(admin, null))?.codigo).toBe("no_encontrada");
    expect(fallo(() => P.verificarPlantilla(admin, { municipioId: "" }))?.codigo).toBe("sin_permiso");
    expect(fallo(() => P.verificarPlantilla(admin, { municipioId: "rancagua" }))?.codigo).toBe("sin_permiso");
    expect(fallo(() => P.verificarPlantilla(admin, { municipioId: "graneros" }))).toBeNull();
    expect(fallo(() => P.verificarPlantilla(devs, { municipioId: "rancagua" }))).toBeNull();
  });
  it("municipio de la feria nueva", () => {
    expect(P.tenantNuevaFeria(admin, { municipioId: "" })).toBe("graneros");
    expect(P.tenantNuevaFeria(devs, { municipioId: "rancagua" })).toBe("rancagua");
    expect(P.tenantNuevaFeria(devs, {})).toBe("");
  });
});

describe("solicitudes", () => {
  it("guardar plantilla", () => {
    expect(P.validarSolicitudGuardar({ feriaId: "f1", nombre: "  Primavera ", idempotencyKey: CLAVE })).toEqual({ feriaId: "f1", nombre: "Primavera", plantillaId: null, idempotencyKey: CLAVE });
    expect(P.validarSolicitudGuardar({ feriaId: "f1", nombre: "P", plantillaId: "p1", idempotencyKey: CLAVE }).plantillaId).toBe("p1");
    expect(fallo(() => P.validarSolicitudGuardar({ feriaId: "f1", nombre: "P", idempotencyKey: CLAVE, extra: 1 }))).toMatchObject({ codigo: "validacion", mensaje: "Dato no válido en la solicitud: extra." });
    expect(fallo(() => P.validarSolicitudGuardar({ feriaId: "f1", nombre: " ", idempotencyKey: CLAVE }))).toMatchObject({ codigo: "validacion", mensaje: "Escribe un nombre de hasta 120 caracteres." });
    expect(fallo(() => P.validarSolicitudGuardar({ feriaId: "a/b", nombre: "P", idempotencyKey: CLAVE }))?.codigo).toBe("validacion");
    expect(fallo(() => P.validarSolicitudGuardar({ feriaId: "f1", nombre: "P", idempotencyKey: "corta" }))?.codigo).toBe("validacion");
    expect(fallo(() => P.validarSolicitudGuardar(null))?.codigo).toBe("validacion");
  });
  it("crear feria", () => {
    const ok = { origen: { tipo: "plantilla", id: "p1" }, nombre: "Verano", fechaInicio: "2027-03-07", idempotencyKey: CLAVE };
    expect(P.validarSolicitudCrear(ok)).toEqual(ok);
    expect(fallo(() => P.validarSolicitudCrear({ ...ok, origen: { tipo: "otra", id: "p1" } }))?.codigo).toBe("validacion");
    expect(fallo(() => P.validarSolicitudCrear({ ...ok, origen: { tipo: "feria", id: "p1", mas: 1 } }))?.codigo).toBe("validacion");
    expect(fallo(() => P.validarSolicitudCrear({ ...ok, fechaInicio: "2027-02-30" }))).toMatchObject({ codigo: "validacion", mensaje: "Elige una fecha de inicio válida." });
  });
});

describe("fechas", () => {
  it("día de Chile de una fecha guardada", () => {
    expect(P.isoDeFechaFeria("2026-12-07")).toBe("2026-12-07");
    expect(P.isoDeFechaFeria({ toDate: () => new Date(Date.UTC(2026, 11, 7, 15)) })).toBe("2026-12-07");
    expect(P.isoDeFechaFeria(new Date(Date.UTC(2026, 11, 8, 2)))).toBe("2026-12-07");
    expect(P.isoDeFechaFeria(null)).toBeNull();
    expect(P.isoDeFechaFeria("")).toBeNull();
    expect(P.mediodia("2026-12-07").toISOString()).toBe("2026-12-07T15:00:00.000Z");
  });
});

describe("hash, historial y errores", () => {
  it("hash canónico independiente del orden de claves", () => {
    const a = P.hashCanonico({ b: 1, a: [1, { d: 2, c: 3 }] });
    expect(a).toBe(P.hashCanonico({ a: [1, { c: 3, d: 2 }], b: 1 }));
    expect(a).not.toBe(P.hashCanonico({ a: [1, { c: 3, d: 4 }], b: 1 }));
    expect(a).toMatch(/^[0-9a-f]{64}$/);
  });
  it("documento de historial sin PII", () => {
    expect(P.documentoHistorial({ tipo: "feria_creada", descripcion: "d", perfil: { nombre: "Ana" }, uid: "u1", email: "u1@x.cl", detalles: { feriaId: "f9" }, marca: "M" }))
      .toEqual({ tipo: "feria_creada", descripcion: "d", usuarioEmail: "u1@x.cl", usuarioNombre: "Ana", usuarioUid: "u1", timestamp: "M", detalles: { feriaId: "f9" } });
  });
  it("HttpsError con details.codigo; errores ajenos sin su mensaje", () => {
    const e = P.aHttpsError(new P.ErrorPlantilla("sin_permiso"), FakeHttpsError);
    expect([e.code, e.message, e.details]).toEqual(["permission-denied", "No tienes permiso para gestionar ferias.", { codigo: "sin_permiso" }]);
    const s = P.aHttpsError(new Error("boom con datos"), FakeHttpsError);
    expect([s.code, s.details]).toEqual(["unavailable", { codigo: "servicio" }]);
    expect(s.message).not.toContain("boom");
  });
});
```

Verificación: `cd app && npm --prefix functions run test:unit` → rojo antes (módulo inexistente), verde después
(incluye la suite previa `nucleo.test.js` sin cambios).

## Tarea 3 — Handlers transaccionales y exportación de las dos callables

Archivos:
- Nuevo `app/functions/src/plantillas/guardarPlantilla.js` → `export function crearGuardarPlantilla({ db, FieldValue, HttpsError, log, opciones, ahora = () => Date.now() })`.
- Nuevo `app/functions/src/plantillas/crearFeriaDesdePlantilla.js` → `export function crearCrearFeriaDesdePlantilla({ db, FieldValue, HttpsError, log, opciones, ahora = () => Date.now() })`.
- `app/functions/src/index.js`: agrega
  ```js
  const EXIGIR_MFA = defineBoolean("EXIGIR_MFA", { default: true, description: "Exigir segundo factor en las funciones administrativas" });
  const opcionesAdmin = () => ({ exigirMfa: EXIGIR_MFA.value() !== false, exigirAppCheck: !enEmulador });
  const LLAMABLE_ADMIN = { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 60, memory: "256MiB", maxInstances: 5 };
  export const adminGuardarPlantilla = onCall(LLAMABLE_ADMIN, (r) => guardar(r));
  export const adminCrearFeriaDesdePlantilla = onCall(LLAMABLE_ADMIN, (r) => crearFeria(r));
  ```
  (con `guardar`/`crearFeria` construidos igual que `manejar` en `:31-34`; actualizar el comentario de cabecera).
- Nuevo test `app/functions/tests/integracion/plantillas.test.js`.

Comportamiento (todas las lecturas antes que cualquier escritura; **una** transacción `maxAttempts: 5`):

`adminGuardarPlantilla(data)` → `{ ok:true, plantillaId, idempotentReplay }`
1. `verificarSesionAdmin`; `validarSolicitudGuardar`; `opId = idOperacion(uid, clave)`;
   `hash = hashCanonico({ feriaId, nombre, plantillaId })`; `nuevoRef = db.collection("plantillas_feria").doc()` fuera del callback.
2. tx: `getAll(usuarios/{uid}, ferias/{feriaId}, operaciones_admin/{opId}[, plantillas_feria/{plantillaId}])` y
   `tx.get(db.collection(\`ferias/${feriaId}/puestos_extra\`).limit(LIMITE_PUESTOS_EXTRA + 1))`.
3. `verificarGestor` → replay (mismo hash: devuelve `respuesta` con `idempotentReplay:true`; distinto:
   `idempotencia_conflicto`) → `verificarFeriaOrigen` → si viene `plantillaId`: `verificarPlantilla` (sobrescribe).
4. `plantillaDesdeFeria(feria, { fechaInicio: isoDeFechaFeria(feria.fechaInicio), fechaFin: isoDeFechaFeria(feria.fechaFin), fechaLlegada: isoDeFechaFeria(feria.fechaLlegada), puestosExtra: docs.map(d => ({ sector: d.data().sector, numero: d.data().numero })) })`;
   inválida → `ErrorPlantilla("validacion", errores[0])`.
5. Escribe `plantillas_feria/{id}`: `{ nombre, municipioId: tenantNuevaFeria(gestor, feria), contenido, origenFeriaId, version: 1, actualizadaPor: uid, actualizadaEn: marca }` + al crear `creadaPor: uid, creadaEn: marca` (al sobrescribir, `set(..., { merge: true })` sin tocar `creadaPor/creadaEn`).
   Historial `plantilla_guardada`: descripción `Plantilla "<nombre>" guardada desde la feria "<feria.nombre>"`,
   detalles `{ feriaId, feriaNombre, plantillaId, operacion: "plantilla_guardada" }`.
   `operaciones_admin/{opId}`: `{ uid, tipo: "guardar_plantilla", requestHash, respuesta, creadoEn: marca }`.

`adminCrearFeriaDesdePlantilla(data)` → `{ ok:true, feriaId, tarifaVersion: 1|null, puestosExtra, idempotentReplay }`
1. Sesión, solicitud, `opId`, `hash = hashCanonico({ origen, nombre, fechaInicio })`, `nuevaRef = db.collection("ferias").doc()` fuera del callback.
2. tx: `getAll(usuarios/{uid}, <ferias|plantillas_feria>/{origen.id}, operaciones_admin/{opId})`; si `tipo:"feria"`,
   también la consulta de `puestos_extra` (límite + 1).
3. `verificarGestor`, replay, `verificarFeriaOrigen` o `verificarPlantilla`.
4. `contenido` = `plantillaDesdeFeria(...)` (tipo feria, como arriba) o `plantilla.contenido`;
   `construirFeriaDesdePlantilla(contenido, { nombre, fechaInicio })`; inválida → `validacion` con `errores[0]`.
5. Escrituras:
   - `ferias/{nuevo}`: los campos de `feria` con `fechaInicio: mediodia(...)`, `fechaFin: mediodia(...)` **solo si no es
     null** (si es null se omite), `fechaLlegada: fechaLlegada ? mediodia(...) : null`, `activa:false`,
     `createdAt`/`updatedAt: marca`, `municipioId` **solo si** `tenantNuevaFeria` ≠ `""`, y `tarifaVersion: 1` solo si
     `cambioDeTarifa({}, feria) !== null` (de `../../compartido/tarifas.js`). Ninguna otra clave.
   - Con tarifa: `ferias/{nuevo}/tarifas/1` `{ version:1, antes:{precios:[],preciosRubros:[]}, despues: tarifaDe(feria), por: uid, en: marca }`.
   - Cada extra: `ferias/{nuevo}/puestos_extra/{id}` `{ numero, sector, estado:"disponible", createdAt: new Date(ahora()).toISOString(), esExtra:true }`.
   - `inscripciones_publicas/{nuevo}`: `{ nombre, ubicacion, fechaInicio, fechaFin (Date o ""), rubros, tiposProcedencia, activa:false, abierta:false, actualizado: marca }` + `municipioId` si hay tenant.
   - Historial `feria_creada`: `Nueva feria "<nombre>" creada desde la feria "<origen.nombre>"` o
     `… desde la plantilla "<plantilla.nombre>"`; detalles `{ feriaId: nuevo, feriaNombre: nombre, operacion: "feria_duplicada" | "feria_desde_plantilla" }`.
     Con tarifa, además `tarifa_modificada`: `Tarifa inicial de la feria "<nombre>" registrada (versión 1)`, detalles `{ feriaId, feriaNombre, tarifaVersion: 1 }`.
   - `operaciones_admin/{opId}`: `{ uid, tipo: "crear_feria_desde_plantilla", requestHash, respuesta, creadoEn: marca }`.
6. Logs: `log.info("feria_copiada", { uid, feriaId, origenTipo, puestosExtra, idempotentReplay })`; rechazos `log.warn(…, { codigo, uid })`;
   errores `log.error(…, { uid, tipo, codigoFirestore })`. Nunca nombres, cuerpos ni mensajes.

Test completo `app/functions/tests/integracion/plantillas.test.js`:

```js
import { describe, it, expect, beforeEach } from "vitest";
import { readFileSync } from "node:fs";
import { Timestamp, FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, PROYECTO, limpiarFirestore, sembrar, leer, peticion, codigoDe } from "./entorno.js";
import { crearGuardarPlantilla } from "../../src/plantillas/guardarPlantilla.js";
import { crearCrearFeriaDesdePlantilla } from "../../src/plantillas/crearFeriaDesdePlantilla.js";

const CLAVES_FERIA = ["nombre", "descripcion", "fechaInicio", "fechaFin", "ubicacion", "limiteDiario", "sectores", "precios", "rubros", "tiposProcedencia", "preciosRubros", "agendaPagos", "normasComprobante", "activa", "createdAt", "updatedAt", "municipioId", "tarifaVersion", "fechaLlegada", "ventaServidor"];
const PII = ["Persona Sintética", "12.345.678-5", "+56 9 1234 5678"];
const dia = (a, m, d) => Timestamp.fromDate(new Date(Date.UTC(a, m - 1, d, 15)));
const ORIGEN = {
  nombre: "Feria de Primavera", descripcion: "Temporada", ubicacion: "Plaza", limiteDiario: 50, activa: true, municipioId: "graneros",
  fechaInicio: dia(2026, 12, 7), fechaFin: dia(2026, 12, 10), fechaLlegada: null, tarifaVersion: 3, ventaServidor: true,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }, { nombre: "Sector Plaza", totalPuestos: 4 }],
  rubros: ["Bazar"], tiposProcedencia: ["Local", "Otra Comuna"],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 }],
  preciosRubros: [{ sector: "Sector Plaza", rubro: "Bazar", precios: { Local: 3000, "Otra Comuna": 4000 } }],
  agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 1, puestos: ["Sector Molino:1"] }],
  normasComprobante: "1. Llegar temprano.",
};
const USUARIOS = {
  devs: { rol: "devs", activo: true, nombre: "Dev", email: "devs@prueba.invalid" },
  gestor: { rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "graneros", nombre: "Gestora", email: "gestor@prueba.invalid" },
  sinPermiso: { rol: "admin", activo: true, permisos: [], municipioId: "graneros", nombre: "Sin Permiso", email: "sp@prueba.invalid" },
  otroTenant: { rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "rancagua", nombre: "Otro", email: "otro@prueba.invalid" },
  vend: { rol: "vendedor", activo: true, feriasAsignadas: ["origen"], nombre: "Vend", email: "vend@prueba.invalid" },
};
const VENTA = { nombrePersona: "Persona Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678", montoVenta: 5000 };

async function sembrarTodo() {
  await limpiarFirestore();
  const docs = { "ferias/origen": ORIGEN };
  for (const [uid, datos] of Object.entries(USUARIOS)) docs[`usuarios/${uid}`] = { uid, ...datos };
  Object.assign(docs, {
    "ferias/origen/puestos/molino_1": { numero: 1, sector: "Sector Molino", estado: "vendido", venta: VENTA },
    "ferias/origen/puestos_extra/molino_11": { numero: 11, sector: "Sector Molino", estado: "vendido", esExtra: true, venta: VENTA },
    "ferias/origen/compradores/puestos_molino_1": { rut: "12.345.678-5", rutId: "123456785" },
    "ferias/origen/inscripciones/i1": { estado: "asignada", nombre: "Persona Sintética" },
    "ferias/origen/reservas/molino_2": { uid: "vend", expira: new Date(Date.now() + 300000) },
    "ferias/origen/cupos_diarios/2026-12-07": { vendidos: 1 },
    "ferias/origen/tarifas/3": { version: 3 },
    "ferias/origen/operaciones_venta/op1": { estado: "confirmada" },
  });
  await sembrar(docs);
}
function manejadores({ exigirMfa = true, exigirAppCheck = true, registros = [] } = {}) {
  const log = { info: (...a) => registros.push(a), warn: (...a) => registros.push(a), error: (...a) => registros.push(a) };
  const deps = { db, FieldValue, HttpsError, log, opciones: () => ({ exigirMfa, exigirAppCheck }) };
  return { guardar: crearGuardarPlantilla(deps), crear: crearCrearFeriaDesdePlantilla(deps) };
}
const solicitudCrear = (extra = {}) => ({ origen: { tipo: "feria", id: "origen" }, nombre: "Feria de Verano", fechaInicio: "2027-03-07", idempotencyKey: "clave-crear-000000000001", ...extra });
const historial = async () => (await db.collection("historial").get()).docs.map((d) => d.data());
const tamano = async (ruta) => (await db.collection(ruta).get()).size;

describe("adminCrearFeriaDesdePlantilla / adminGuardarPlantilla (emulador)", () => {
  beforeEach(sembrarTodo);

  it("duplica: configuración, tarifa vigente como versión 1, agenda desplazada, extras disponibles y nada de ventas", async () => {
    const registros = [];
    const r = await manejadores({ registros }).crear(peticion({ uid: "gestor", data: solicitudCrear() }));
    expect(r).toMatchObject({ ok: true, tarifaVersion: 1, puestosExtra: 1, idempotentReplay: false });
    const nueva = await leer(`ferias/${r.feriaId}`);
    expect(Object.keys(nueva).filter((k) => !CLAVES_FERIA.includes(k))).toEqual([]);
    expect(nueva).toMatchObject({
      nombre: "Feria de Verano", activa: false, municipioId: "graneros", limiteDiario: 50, tarifaVersion: 1,
      precios: ORIGEN.precios, preciosRubros: ORIGEN.preciosRubros, sectores: ORIGEN.sectores,
      rubros: ["Bazar"], tiposProcedencia: ["Local", "Otra Comuna"], normasComprobante: "1. Llegar temprano.", fechaLlegada: null,
    });
    expect(nueva.ventaServidor).toBeUndefined();
    expect(nueva.agendaPagos).toEqual([{ id: "b1", fecha: "2027-03-08", cantidad: 1, puestos: ["Sector Molino:1"] }]);
    expect(nueva.fechaInicio.toDate().toISOString()).toBe("2027-03-07T15:00:00.000Z");
    expect(nueva.fechaFin.toDate().toISOString()).toBe("2027-03-10T15:00:00.000Z");
    const tarifas = await db.collection(`ferias/${r.feriaId}/tarifas`).get();
    expect(tarifas.docs.map((d) => d.id)).toEqual(["1"]);
    expect(tarifas.docs[0].data()).toMatchObject({ version: 1, antes: { precios: [], preciosRubros: [] }, despues: { precios: ORIGEN.precios, preciosRubros: ORIGEN.preciosRubros }, por: "gestor" });
    expect(await leer(`ferias/${r.feriaId}/puestos_extra/molino_11`)).toEqual({ numero: 11, sector: "Sector Molino", estado: "disponible", esExtra: true, createdAt: expect.any(String) });
    for (const col of ["puestos", "compradores", "inscripciones", "reservas", "cupos_diarios", "operaciones_venta", "ventas_anuladas", "personas"]) {
      expect(await tamano(`ferias/${r.feriaId}/${col}`), col).toBe(0);
    }
    expect(await leer(`inscripciones_publicas/${r.feriaId}`)).toMatchObject({ nombre: "Feria de Verano", abierta: false, activa: false, municipioId: "graneros" });
    const h = await historial();
    expect(h.map((x) => x.tipo).sort()).toEqual(["feria_creada", "tarifa_modificada"]);
    expect(h.find((x) => x.tipo === "feria_creada")).toMatchObject({
      usuarioUid: "gestor", usuarioNombre: "Gestora",
      descripcion: 'Nueva feria "Feria de Verano" creada desde la feria "Feria de Primavera"',
      detalles: { feriaId: r.feriaId, feriaNombre: "Feria de Verano", operacion: "feria_duplicada" },
    });
    expect(h.find((x) => x.tipo === "tarifa_modificada")).toMatchObject({ descripcion: 'Tarifa inicial de la feria "Feria de Verano" registrada (versión 1)', detalles: { tarifaVersion: 1 } });
    const texto = JSON.stringify(h) + JSON.stringify(nueva) + JSON.stringify(registros);
    for (const pii of PII) expect(texto).not.toContain(pii);
    const origen = await leer("ferias/origen");
    expect(origen.tarifaVersion).toBe(3);
    expect(origen.activa).toBe(true);
  });

  it("idempotencia: misma clave y datos → misma feria sin escribir de nuevo; datos distintos → conflicto", async () => {
    const { crear } = manejadores();
    const a = await crear(peticion({ uid: "gestor", data: solicitudCrear() }));
    const ferias = await tamano("ferias");
    const b = await crear(peticion({ uid: "gestor", data: solicitudCrear() }));
    expect(b).toMatchObject({ feriaId: a.feriaId, idempotentReplay: true });
    expect(await tamano("ferias")).toBe(ferias);
    expect((await historial()).length).toBe(2);
    expect(await codigoDe(crear(peticion({ uid: "gestor", data: solicitudCrear({ nombre: "Otra" }) })))).toBe("idempotencia_conflicto");
  });

  it("guarda plantilla por municipio, la sobrescribe y crea desde ella con fechas desplazadas", async () => {
    const { guardar, crear } = manejadores();
    const g = await guardar(peticion({ uid: "gestor", data: { feriaId: "origen", nombre: "Base primavera", idempotencyKey: "clave-guardar-0000000001" } }));
    expect(g).toMatchObject({ ok: true, idempotentReplay: false });
    const p = await leer(`plantillas_feria/${g.plantillaId}`);
    expect(p).toMatchObject({
      nombre: "Base primavera", municipioId: "graneros", origenFeriaId: "origen", creadaPor: "gestor", version: 1,
      contenido: { fechaInicioReferencia: "2026-12-07", duracionDias: 3, puestosExtra: [{ sector: "Sector Molino", numero: 11 }] },
    });
    for (const pii of PII) expect(JSON.stringify(p)).not.toContain(pii);
    expect((await historial()).map((x) => x.tipo)).toEqual(["plantilla_guardada"]);

    const s = await manejadores().guardar(peticion({ uid: "devs", data: { feriaId: "origen", nombre: "Base primavera v2", plantillaId: g.plantillaId, idempotencyKey: "clave-guardar-0000000002" } }));
    expect(s.plantillaId).toBe(g.plantillaId);
    expect(await leer(`plantillas_feria/${g.plantillaId}`)).toMatchObject({ nombre: "Base primavera v2", creadaPor: "gestor", actualizadaPor: "devs" });

    const r = await crear(peticion({ uid: "gestor", data: { origen: { tipo: "plantilla", id: g.plantillaId }, nombre: "Feria Navidad", fechaInicio: "2026-12-14", idempotencyKey: "clave-crear-000000000002" } }));
    const nueva = await leer(`ferias/${r.feriaId}`);
    expect(nueva.agendaPagos[0].fecha).toBe("2026-12-15");
    expect(nueva.municipioId).toBe("graneros");
    expect((await historial()).find((x) => x.tipo === "feria_creada")).toMatchObject({
      descripcion: 'Nueva feria "Feria Navidad" creada desde la plantilla "Base primavera v2"',
      detalles: { operacion: "feria_desde_plantilla" },
    });
  });

  it("permisos y tenant: rechaza sin escribir nada; devs hereda el municipio del origen", async () => {
    const { guardar, crear } = manejadores();
    await sembrar({ "plantillas_feria/pg": { nombre: "PG", municipioId: "graneros", contenido: {}, version: 1 } });
    const ferias = await tamano("ferias");
    expect(await codigoDe(crear(peticion({ uid: "sinPermiso", data: solicitudCrear() })))).toBe("sin_permiso");
    expect(await codigoDe(crear(peticion({ uid: "vend", data: solicitudCrear() })))).toBe("sin_permiso");
    expect(await codigoDe(crear(peticion({ uid: "otroTenant", data: solicitudCrear() })))).toBe("sin_permiso");
    expect(await codigoDe(crear(peticion({ uid: "otroTenant", data: solicitudCrear({ origen: { tipo: "plantilla", id: "pg" } }) })))).toBe("sin_permiso");
    expect(await codigoDe(guardar(peticion({ uid: "otroTenant", data: { feriaId: "origen", nombre: "X", idempotencyKey: "clave-guardar-0000000009" } })))).toBe("sin_permiso");
    expect(await codigoDe(crear(peticion({ uid: "gestor", data: solicitudCrear({ origen: { tipo: "feria", id: "noexiste" } }) })))).toBe("no_encontrada");
    expect(await tamano("ferias")).toBe(ferias);
    expect(await tamano("plantillas_feria")).toBe(1);
    expect(await historial()).toEqual([]);
    const r = await crear(peticion({ uid: "devs", data: solicitudCrear() }));
    expect((await leer(`ferias/${r.feriaId}`)).municipioId).toBe("graneros");
  });

  it("plantilla dañada: validacion sin escribir", async () => {
    await sembrar({ "plantillas_feria/rota": { nombre: "Rota", municipioId: "graneros", version: 1, contenido: { sectores: [{ nombre: "A", totalPuestos: 2 }], precios: [{ sector: "Inexistente", desde: 1, hasta: 2, precio: 10 }], fechaInicioReferencia: "2026-12-07" } } });
    const ferias = await tamano("ferias");
    expect(await codigoDe(manejadores().crear(peticion({ uid: "gestor", data: solicitudCrear({ origen: { tipo: "plantilla", id: "rota" } }) })))).toBe("validacion");
    expect(await tamano("ferias")).toBe(ferias);
  });

  it("sesión: sin segundo factor o sin App Check → no_autorizado", async () => {
    const { crear } = manejadores();
    expect(await codigoDe(crear(peticion({ uid: "gestor", mfa: false, data: solicitudCrear() })))).toBe("no_autorizado");
    expect(await codigoDe(crear(peticion({ uid: "gestor", app: false, data: solicitudCrear() })))).toBe("no_autorizado");
  });
});

describe("callables publicadas en el emulador de functions", () => {
  const config = JSON.parse(readFileSync(new URL("../../../firebase.test.json", import.meta.url), "utf8"));
  for (const nombre of ["adminCrearFeriaDesdePlantilla", "adminGuardarPlantilla"]) {
    it(`${nombre} sin sesión: 401 con details.codigo no_autorizado`, async () => {
      const r = await fetch(`http://127.0.0.1:${config.emulators.functions.port}/${PROYECTO}/southamerica-west1/${nombre}`, {
        method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ data: {} }),
      });
      expect(r.status).toBe(401);
      expect((await r.json()).error.details).toEqual({ codigo: "no_autorizado" });
    });
  }
});
```

Nota: en `entorno.js` exporta lo que falte (`limpiarFirestore` ya lo está). Si `peticion` no admite `app:false`
como en `entorno.js:76-83`, úsala tal cual: ya lo admite.

Verificación:
```bash
bash /tmp/claude-1000/vp-plantillas-feria/funciones-emu.sh
```
Esperado: rojo antes (módulos inexistentes), verde después; la suite previa de `registrarVenta` sigue verde.

## Tarea 4 — Reglas: lectura de `plantillas_feria` por municipio, escritura solo por función

Archivo `app/firestore.rules`, justo **antes** de `match /{document=**}` (`:1745`), fuera del camino de venta:

```
    // Plantillas de feria (vp-plantillas-feria): las escribe solo la función con Admin SDK.
    // Se leen por municipio; una consulta de admin debe filtrar por su municipioId.
    match /plantillas_feria/{plantillaId} {
      allow get, list: if esRol(['devs'])
        || (esRol(['admin']) && resource.data.municipioId == municipioUsuario());
      allow write: if false;
    }
    // Idempotencia de las funciones administrativas: solo Admin SDK.
    match /operaciones_admin/{operacionId} {
      allow read, write: if false;
    }
```

Test completo `app/tests/reglas/plantillasFeria.rules.test.js`:

```js
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { collection, deleteDoc, doc, getDoc, getDocs, query, setDoc, updateDoc, where } from "firebase/firestore";
import { beforeAll, beforeEach, afterAll, describe, it } from "vitest";
import { crearEntorno } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("plantillas-feria"); });
afterAll(async () => { await e?.env.cleanup(); });
beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "usuarios/devs": { uid: "devs", rol: "devs", activo: true },
    "usuarios/adminA": { uid: "adminA", rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "municipio-a" },
    "usuarios/adminB": { uid: "adminB", rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "municipio-b" },
    "usuarios/adminLegado": { uid: "adminLegado", rol: "admin", activo: true, permisos: ["gestion_ferias"] },
    "usuarios/adminInactivo": { uid: "adminInactivo", rol: "admin", activo: false, permisos: ["gestion_ferias"], municipioId: "municipio-a" },
    "usuarios/alcaldeA": { uid: "alcaldeA", rol: "alcalde", activo: true, municipioId: "municipio-a" },
    "usuarios/vendA": { uid: "vendA", rol: "vendedor", activo: true, municipioId: "municipio-a", feriasAsignadas: [] },
    "plantillas_feria/pA": { nombre: "A", municipioId: "municipio-a", contenido: {}, version: 1 },
    "plantillas_feria/pB": { nombre: "B", municipioId: "municipio-b", contenido: {}, version: 1 },
    "plantillas_feria/pLegado": { nombre: "L", municipioId: "", contenido: {}, version: 1 },
    "operaciones_admin/op1": { uid: "adminA" },
  });
});
const db = (uid) => e.db(uid);
const plantillas = (uid) => collection(db(uid), "plantillas_feria");

describe("plantillas_feria: lectura por municipio", () => {
  it("admin lee las de su municipio, por id y por consulta filtrada", async () => {
    await assertSucceeds(getDoc(doc(db("adminA"), "plantillas_feria/pA")));
    await assertFails(getDoc(doc(db("adminA"), "plantillas_feria/pB")));
    await assertFails(getDoc(doc(db("adminA"), "plantillas_feria/pLegado")));
    await assertSucceeds(getDocs(query(plantillas("adminA"), where("municipioId", "==", "municipio-a"))));
    await assertFails(getDocs(query(plantillas("adminA"), where("municipioId", "==", "municipio-b"))));
    await assertFails(getDocs(plantillas("adminA")));
  });
  it("admin sin municipio solo ve las de municipio vacío", async () => {
    await assertSucceeds(getDoc(doc(db("adminLegado"), "plantillas_feria/pLegado")));
    await assertFails(getDoc(doc(db("adminLegado"), "plantillas_feria/pA")));
  });
  it("devs lee y lista todo", async () => {
    await assertSucceeds(getDoc(doc(db("devs"), "plantillas_feria/pB")));
    await assertSucceeds(getDocs(plantillas("devs")));
  });
  it("alcalde, vendedor, inactivo y anónimo no leen", async () => {
    for (const uid of ["alcaldeA", "vendA", "adminInactivo", null]) {
      await assertFails(getDoc(doc(db(uid), "plantillas_feria/pA")));
    }
  });
});

describe("plantillas_feria y operaciones_admin: el cliente no escribe", () => {
  it("nadie crea, edita ni borra plantillas", async () => {
    await assertFails(setDoc(doc(db("devs"), "plantillas_feria/nueva"), { nombre: "N", municipioId: "", contenido: {} }));
    await assertFails(setDoc(doc(db("adminA"), "plantillas_feria/nueva"), { nombre: "N", municipioId: "municipio-a", contenido: {} }));
    await assertFails(updateDoc(doc(db("adminA"), "plantillas_feria/pA"), { nombre: "Cambio" }));
    await assertFails(deleteDoc(doc(db("devs"), "plantillas_feria/pA")));
  });
  it("operaciones_admin es solo del servidor", async () => {
    await assertFails(getDoc(doc(db("devs"), "operaciones_admin/op1")));
    await assertFails(setDoc(doc(db("devs"), "operaciones_admin/op2"), { uid: "devs" }));
  });
});
```
(Si `e.db(null)` no es el contexto anónimo en `tests/helpers/cierre.js`, usa el helper anónimo que ese archivo exponga
—léelo— sin cambiar el helper.)

Verificación:
```bash
cd app && bash /tmp/claude-1000/vp-plantillas-feria/emu-exec.sh firestore "vitest run tests/reglas/plantillasFeria.rules.test.js --no-file-parallelism"
bash /tmp/claude-1000/vp-plantillas-feria/comparar-reglas.sh
```
Esperado: el test nuevo rojo antes (comodín niega la lectura legítima) y verde después; `comparar-reglas.sh` imprime
`IDENTICAS` (fallos de la suite completa iguales a la línea base).

## Tarea 5 — UI en Gestión de ferias: «Duplicar feria», «Crear desde plantilla», «Guardar como plantilla»

Archivos:
- Nuevo `app/src/lib/funcionesCliente.js`:
  ```js
  export const MENSAJE_FUNCIONES_INACTIVAS = "Disponible al activar el plan Blaze";
  export const MENSAJE_SERVICIO = "El servicio no está disponible. Intenta de nuevo en unos minutos.";
  export function funcionesActivas() { return import.meta.env.PUBLIC_FUNCIONES_ACTIVAS === "true"; }
  export async function llamarFuncion(nombre, datos) // httpsCallable(getFunctions(app, REGION_FUNCIONES), nombre, { timeout: 60000 }), caché por nombre,
  //   misma preparación que ventaServidorCliente.js:50-60 (App Check fuera de emuladores, emulador en PUBLIC_EMULADOR_FUNCTIONS_PORT||5155); devuelve `data`
  export function mensajeDeErrorFuncion(error) // error.details?.codigo ? error.message : MENSAJE_SERVICIO
  export function nuevaClaveIdempotencia() // crypto.randomUUID().replaceAll("-", "")
  ```
- Nuevo `app/src/lib/plantillasCliente.js`: `export async function listarPlantillas({ uid, rol })` — devs:
  `getDocs(collection(db, "plantillas_feria"))`; otro rol: lee `usuarios/{uid}`, tenant = `municipioId ?? tenantId ?? ""`,
  `getDocs(query(collection(db,"plantillas_feria"), where("municipioId","==",tenant)))`. Devuelve
  `[{ id, nombre, contenido }]` ordenado por `nombre.localeCompare(…, "es")`.
- Nuevo `app/src/components/CopiarFeria.jsx` (default export). Props `{ modo: "duplicar"|"plantilla"|"guardar", feria, uid, rol, onCerrar, onListo }`.
  Diálogo con `useDialogoModal({ onCerrar })` (mismo marcado que `DialogoFeria`, `GestionFerias.jsx:401-420`:
  `role="dialog"`, `aria-modal="true"`, `aria-labelledby` al `<h2>`), botón «Cerrar» con nombre accesible, fondo
  cerrable. Títulos exactos: «Duplicar feria», «Crear desde plantilla», «Guardar como plantilla».
  - Campos (con `<label htmlFor>`): «Nombre de la nueva feria» (text, maxLength 120) y «Fecha de inicio» (date) en
    duplicar/plantilla; «Plantilla» (`<select>`, opción vacía «Elige una plantilla») en plantilla; «Nombre de la
    plantilla» en guardar.
  - Vista previa (duplicar: `plantillaDesdeFeria(feria, { fechaInicio: fechaIsoDeFeria(feria.fechaInicio), fechaFin: fechaIsoDeFeria(feria.fechaFin) || null, fechaLlegada: fechaIsoDeFeria(feria.fechaLlegada) || null, puestosExtra: [] })`;
    plantilla: `plantilla.contenido`; guardar: igual que duplicar). `<h3 id>` «Se copia» + `<ul aria-labelledby>` con
    exactamente: `Sectores: N`, `Puestos: N (todos disponibles)`, `Reglas de precio: N (tarifa vigente)`,
    `Bloques de la agenda de pago: N`, `Rubros: N`, `Tipos de procedencia: N`, `Límite diario: N` (o
    `Límite diario: sin tope` si 0), `Normas del comprobante: sí|no`; en duplicar/guardar además
    `Puestos agregados a mano: se copian disponibles`. `<h3>` «No se copia» + `<ul>` con `NO_SE_COPIA`.
    Con fecha válida: `<p>` `Agenda de pago: las fechas se mueven N días.` (N = `diasEntre(referencia, nueva)`;
    1 → «1 día»). Siempre: `La feria nueva queda desactivada y con inscripciones cerradas. Revísala antes de activarla.`
  - Validación local con `MENSAJES_PLANTILLA` antes de llamar; errores en `<p role="alert">`.
  - `idempotencyKey = useRef(nuevaClaveIdempotencia())`: la misma en los reintentos del mismo diálogo.
  - Envío: duplicar → `llamarFuncion("adminCrearFeriaDesdePlantilla", { origen: { tipo: "feria", id: feria.id }, nombre, fechaInicio, idempotencyKey })`;
    plantilla → igual con `{ tipo: "plantilla", id }`; guardar → `llamarFuncion("adminGuardarPlantilla", { feriaId: feria.id, nombre, idempotencyKey })`.
    Éxito: `onListo({ mensaje: "Feria creada correctamente", feriaId })` o `onListo({ mensaje: "Plantilla guardada correctamente", plantillaId })`.
    Error: `mensajeDeErrorFuncion(error)` en el `role="alert"`; el diálogo sigue abierto. Botón ocupado:
    `aria-busy` y texto «Creando…»/«Guardando…».
  - Botones «Crear feria» / «Guardar plantilla» y «Cancelar»; con `!funcionesActivas()` el principal queda
    `disabled` con `aria-describedby` a un `<p>` con `MENSAJE_FUNCIONES_INACTIVAS`.
  - Sin plantillas: `No hay plantillas guardadas para tu municipio.` y «Crear feria» deshabilitado.
  - Estilo: mismas clases Tailwind del panel (botones ≥ 44×44, foco visible `focus-visible:ring-2`, contraste AA,
    `motion-reduce:transition-none`).
- `app/src/components/GestionFerias.jsx` (cambios mínimos, sin tocar la lógica rescatada):
  - import `CopiarFeria` y `{ funcionesActivas, MENSAJE_FUNCIONES_INACTIVAS }`; estado `const [copia, setCopia] = useState(null)`.
  - En la barra lateral, inmediatamente después del botón «Crear Nueva Feria» (`:1349-1363`, mismo bloque
    `rol !== "alcalde" && rol !== "vendedor"`), un botón «Crear desde plantilla» → `setCopia({ modo: "plantilla", feria: null })`.
  - En cada tarjeta, junto a «Asignar vendedores» (`:1814-1830`, mismo condicional), dos botones con
    `aria-label={\`Duplicar feria ${feria.nombre}\`}` (texto visible «Duplicar») y
    `aria-label={\`Guardar ${feria.nombre} como plantilla\`}` (texto «Plantilla»).
  - Los tres: `disabled={!funcionesActivas()}` y, deshabilitados, `aria-describedby` a un único
    `<p id=… className="sr-only">` / texto visible en la barra con `MENSAJE_FUNCIONES_INACTIVAS`.
  - `{copia && <CopiarFeria … uid={user?.uid} rol={rol} onCerrar={() => setCopia(null)} onListo={({ mensaje }) => { setCopia(null); mostrarToast(mensaje, "success"); cargarFerias(); }} />}`.
- `app/src/components/Historial.jsx`: en `tipoConfig` (`:62-80`) agrega
  `plantilla_guardada: { icon: "Pl", color: "text-indigo-600", bgColor: "bg-indigo-100", label: "Plantilla guardada" }`
  y `"plantilla_guardada"` al grupo «Ferias» (`:223`).
- Nuevos tests `app/tests/unit/copiarFeria.test.js` y `app/tests/unit/gestionFeriasCopia.test.js`.

Test completo `app/tests/unit/copiarFeria.test.js`:

```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within, fireEvent } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";
import { plantillaDesdeFeria, NO_SE_COPIA } from "../../src/lib/plantillaFeria.js";

globalThis.React = React;
const llamarFuncion = vi.fn();
const listarPlantillas = vi.fn();
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));
vi.mock("../../src/lib/funcionesCliente.js", async (original) => ({ ...(await original()), llamarFuncion: (...a) => llamarFuncion(...a) }));
vi.mock("../../src/lib/plantillasCliente.js", () => ({ listarPlantillas: (...a) => listarPlantillas(...a) }));
const { default: CopiarFeria } = await import("../../src/components/CopiarFeria.jsx");

const FERIA = {
  id: "f1", nombre: "Feria Sintética", activa: true, fechaInicio: "2026-12-07", fechaFin: "2026-12-10", limiteDiario: 10,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }, { nombre: "Sector Plaza", totalPuestos: 5 }],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 5, precio: 5000 }],
  rubros: ["Bazar"], tiposProcedencia: ["Local"],
  preciosRubros: [{ sector: "Sector Molino", rubro: "Bazar", precios: { Local: 3000 } }],
  agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 1, puestos: ["Sector Molino:1"] }],
  normasComprobante: "1. Llegar temprano.",
};
const CONTENIDO = plantillaDesdeFeria(FERIA, { fechaInicio: "2026-12-07", fechaFin: "2026-12-10" }).contenido;
const CLAVE = expect.stringMatching(/^[A-Za-z0-9_-]{16,128}$/);

function montar(props = {}) {
  const onCerrar = vi.fn();
  const onListo = vi.fn();
  const user = userEvent.setup();
  render(React.createElement(CopiarFeria, { modo: "duplicar", feria: FERIA, uid: "u1", rol: "admin", onCerrar, onListo, ...props }));
  return { user, onCerrar, onListo };
}
const textos = (lista) => within(lista).getAllByRole("listitem").map((li) => li.textContent);

beforeEach(() => { vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true"); llamarFuncion.mockReset(); listarPlantillas.mockReset(); });
afterEach(() => { cleanup(); vi.unstubAllEnvs(); });

describe("CopiarFeria: duplicar", () => {
  it("muestra lo que se copia, lo que no, el desplazamiento y llama con el contrato exacto", async () => {
    llamarFuncion.mockResolvedValue({ ok: true, feriaId: "nueva1", tarifaVersion: 1, puestosExtra: 0, idempotentReplay: false });
    const { user, onListo } = montar();
    const dialogo = screen.getByRole("dialog", { name: "Duplicar feria" });
    expect(dialogo.getAttribute("aria-modal")).toBe("true");
    expect(textos(within(dialogo).getByRole("list", { name: "Se copia" }))).toEqual([
      "Sectores: 2", "Puestos: 15 (todos disponibles)", "Reglas de precio: 2 (tarifa vigente)", "Bloques de la agenda de pago: 1",
      "Rubros: 1", "Tipos de procedencia: 1", "Límite diario: 10", "Normas del comprobante: sí", "Puestos agregados a mano: se copian disponibles",
    ]);
    expect(textos(within(dialogo).getByRole("list", { name: "No se copia" }))).toEqual([...NO_SE_COPIA]);
    expect(within(dialogo).getByText("La feria nueva queda desactivada y con inscripciones cerradas. Revísala antes de activarla.")).toBeTruthy();
    await user.type(within(dialogo).getByLabelText("Nombre de la nueva feria"), "Feria de Verano");
    fireEvent.change(within(dialogo).getByLabelText("Fecha de inicio"), { target: { value: "2027-03-07" } });
    expect(within(dialogo).getByText("Agenda de pago: las fechas se mueven 90 días.")).toBeTruthy();
    expect(await violaciones(dialogo)).toEqual([]);
    await user.click(within(dialogo).getByRole("button", { name: "Crear feria" }));
    expect(llamarFuncion).toHaveBeenCalledWith("adminCrearFeriaDesdePlantilla", { origen: { tipo: "feria", id: "f1" }, nombre: "Feria de Verano", fechaInicio: "2027-03-07", idempotencyKey: CLAVE });
    expect(onListo).toHaveBeenCalledWith({ mensaje: "Feria creada correctamente", feriaId: "nueva1" });
  });

  it("error del servidor en texto, sin cerrar; el reintento reutiliza la clave", async () => {
    llamarFuncion.mockRejectedValue(Object.assign(new Error("No tienes permiso para gestionar ferias."), { details: { codigo: "sin_permiso" } }));
    const { user, onListo } = montar();
    await user.type(screen.getByLabelText("Nombre de la nueva feria"), "Feria de Verano");
    fireEvent.change(screen.getByLabelText("Fecha de inicio"), { target: { value: "2027-03-07" } });
    await user.click(screen.getByRole("button", { name: "Crear feria" }));
    expect((await screen.findByRole("alert")).textContent).toBe("No tienes permiso para gestionar ferias.");
    expect(onListo).not.toHaveBeenCalled();
    expect(screen.getByRole("dialog")).toBeTruthy();
    await user.click(screen.getByRole("button", { name: "Crear feria" }));
    expect(llamarFuncion.mock.calls[1][1].idempotencyKey).toBe(llamarFuncion.mock.calls[0][1].idempotencyKey);
  });

  it("error desconocido: mensaje genérico", async () => {
    llamarFuncion.mockRejectedValue(new Error("internal boom"));
    const { user } = montar();
    await user.type(screen.getByLabelText("Nombre de la nueva feria"), "X");
    fireEvent.change(screen.getByLabelText("Fecha de inicio"), { target: { value: "2027-03-07" } });
    await user.click(screen.getByRole("button", { name: "Crear feria" }));
    expect((await screen.findByRole("alert")).textContent).toBe("El servicio no está disponible. Intenta de nuevo en unos minutos.");
  });

  it("validación local: sin nombre o sin fecha no llama", async () => {
    const { user } = montar();
    await user.click(screen.getByRole("button", { name: "Crear feria" }));
    expect(screen.getByRole("alert").textContent).toBe("Escribe un nombre de hasta 120 caracteres.");
    await user.type(screen.getByLabelText("Nombre de la nueva feria"), "X");
    await user.click(screen.getByRole("button", { name: "Crear feria" }));
    expect(screen.getByRole("alert").textContent).toBe("Elige una fecha de inicio válida.");
    expect(llamarFuncion).not.toHaveBeenCalled();
  });

  it("Esc cierra", async () => {
    const { user, onCerrar } = montar();
    await user.keyboard("{Escape}");
    expect(onCerrar).toHaveBeenCalled();
  });

  it("sin PUBLIC_FUNCIONES_ACTIVAS: botón deshabilitado y explicado", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "false");
    montar();
    const boton = screen.getByRole("button", { name: "Crear feria" });
    expect(boton.disabled).toBe(true);
    const id = boton.getAttribute("aria-describedby");
    expect(document.getElementById(id).textContent).toBe("Disponible al activar el plan Blaze");
    expect(llamarFuncion).not.toHaveBeenCalled();
  });
});

describe("CopiarFeria: desde plantilla y guardar", () => {
  it("lista las plantillas del municipio, muestra su vista previa y crea", async () => {
    listarPlantillas.mockResolvedValue([{ id: "p1", nombre: "Base primavera", contenido: CONTENIDO }]);
    llamarFuncion.mockResolvedValue({ ok: true, feriaId: "nueva2" });
    const { user, onListo } = montar({ modo: "plantilla", feria: null });
    const dialogo = screen.getByRole("dialog", { name: "Crear desde plantilla" });
    await screen.findByRole("option", { name: "Base primavera" });
    expect(listarPlantillas).toHaveBeenCalledWith({ uid: "u1", rol: "admin" });
    await user.selectOptions(within(dialogo).getByLabelText("Plantilla"), "p1");
    expect(textos(within(dialogo).getByRole("list", { name: "Se copia" }))[0]).toBe("Sectores: 2");
    await user.type(within(dialogo).getByLabelText("Nombre de la nueva feria"), "Feria Navidad");
    fireEvent.change(within(dialogo).getByLabelText("Fecha de inicio"), { target: { value: "2026-12-14" } });
    expect(within(dialogo).getByText("Agenda de pago: las fechas se mueven 7 días.")).toBeTruthy();
    await user.click(within(dialogo).getByRole("button", { name: "Crear feria" }));
    expect(llamarFuncion).toHaveBeenCalledWith("adminCrearFeriaDesdePlantilla", { origen: { tipo: "plantilla", id: "p1" }, nombre: "Feria Navidad", fechaInicio: "2026-12-14", idempotencyKey: CLAVE });
    expect(onListo).toHaveBeenCalledWith({ mensaje: "Feria creada correctamente", feriaId: "nueva2" });
  });

  it("sin plantillas: aviso y botón deshabilitado", async () => {
    listarPlantillas.mockResolvedValue([]);
    montar({ modo: "plantilla", feria: null });
    expect(await screen.findByText("No hay plantillas guardadas para tu municipio.")).toBeTruthy();
    expect(screen.getByRole("button", { name: "Crear feria" }).disabled).toBe(true);
  });

  it("guardar como plantilla", async () => {
    llamarFuncion.mockResolvedValue({ ok: true, plantillaId: "p9" });
    const { user, onListo } = montar({ modo: "guardar" });
    const dialogo = screen.getByRole("dialog", { name: "Guardar como plantilla" });
    await user.type(within(dialogo).getByLabelText("Nombre de la plantilla"), "Base primavera");
    await user.click(within(dialogo).getByRole("button", { name: "Guardar plantilla" }));
    expect(llamarFuncion).toHaveBeenCalledWith("adminGuardarPlantilla", { feriaId: "f1", nombre: "Base primavera", idempotencyKey: CLAVE });
    expect(onListo).toHaveBeenCalledWith({ mensaje: "Plantilla guardada correctamente", plantillaId: "p9" });
  });
});
```

Test completo `app/tests/unit/gestionFeriasCopia.test.js`:

```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

globalThis.React = React;
let rolActual = "devs";
const FERIA = {
  nombre: "Feria Sintética", activa: true, fechaInicio: "2026-12-07", fechaFin: "2026-12-08", limiteDiario: 10,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }], precios: [{ sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 }],
  rubros: [], tiposProcedencia: ["Local"], preciosRubros: [], agendaPagos: [],
};
vi.mock("../../src/hooks/useAuth.js", () => ({
  useAuth: () => ({ user: { uid: "u1", email: "a@b.cl" }, rol: rolActual, nombre: "Ana", puedeAutorizar: true, signOut: vi.fn() }),
}));
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));
vi.mock("firebase/firestore", async (original) => ({
  ...(await original()),
  collection: vi.fn(() => ({})), doc: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({ docs: [{ id: "f1", data: () => FERIA }], forEach(fn) { this.docs.forEach(fn); } })),
  getDoc: vi.fn(async () => ({ exists: () => false, data: () => ({}) })),
  setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn(),
}));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCodigoAutorizacion: () => ({ codigo: "", segundosRestantes: 0, error: null }),
  validarCodigoAutorizacion: vi.fn(), registrarHistorial: vi.fn(),
  actualizarFeriaConTarifa: vi.fn(), crearFeriaConTarifa: vi.fn(),
  useHistorial: () => ({ historial: [], loading: false, error: null }), obtenerHistorialCompleto: vi.fn(async () => []),
}));
vi.mock("../../src/lib/plantillasCliente.js", () => ({ listarPlantillas: vi.fn(async () => []) }));
const { default: GestionFerias } = await import("../../src/components/GestionFerias.jsx");

afterEach(() => { cleanup(); vi.unstubAllEnvs(); rolActual = "devs"; });

describe("Gestión de Ferias: entradas de copia", () => {
  it("con funciones activas abre Duplicar, Guardar como plantilla y Crear desde plantilla", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
    const user = userEvent.setup();
    render(React.createElement(GestionFerias));
    await user.click(await screen.findByRole("button", { name: "Duplicar feria Feria Sintética" }));
    expect(screen.getByRole("dialog", { name: "Duplicar feria" })).toBeTruthy();
    await user.keyboard("{Escape}");
    await user.click(screen.getByRole("button", { name: "Guardar Feria Sintética como plantilla" }));
    expect(screen.getByRole("dialog", { name: "Guardar como plantilla" })).toBeTruthy();
    await user.keyboard("{Escape}");
    await user.click(screen.getAllByRole("button", { name: /Crear desde plantilla/ })[0]);
    expect(screen.getByRole("dialog", { name: "Crear desde plantilla" })).toBeTruthy();
  });

  it("sin la bandera: deshabilitados y explicados", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "false");
    render(React.createElement(GestionFerias));
    const boton = await screen.findByRole("button", { name: "Duplicar feria Feria Sintética" });
    expect(boton.disabled).toBe(true);
    expect(document.getElementById(boton.getAttribute("aria-describedby")).textContent).toContain("Disponible al activar el plan Blaze");
  });

  it("el alcalde no ve las entradas de copia", async () => {
    rolActual = "alcalde";
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
    render(React.createElement(GestionFerias));
    await screen.findByText("Feria Sintética");
    expect(screen.queryByRole("button", { name: /Duplicar feria/ })).toBeNull();
    expect(screen.queryByRole("button", { name: /Crear desde plantilla/ })).toBeNull();
  });

  it("el historial etiqueta plantilla_guardada", async () => {
    const { tipoConfig } = await import("../../src/components/Historial.jsx");
    expect(tipoConfig.plantilla_guardada.label).toBe("Plantilla guardada");
  });
});
```

Verificación:
```bash
cd app && npx vitest run tests/unit/copiarFeria.test.js tests/unit/gestionFeriasCopia.test.js tests/unit/gestionFeriasDialogo.test.js
```
Esperado: rojo antes (componentes/entradas inexistentes), verde después; `gestionFeriasDialogo` sigue verde (no se
rompe el diálogo existente). Verificación en vivo obligatoria (CLAUDE.md global): `npm run dev` con emuladores y
`PUBLIC_FUNCIONES_ACTIVAS=true`, capturas con chrome-devtools en escritorio y 390 px, claro y oscuro, foco por teclado
en los tres diálogos; adjuntar rutas de las capturas en `verificacion.txt`.

## Tarea 6 — Verificación final

```bash
V="bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-plantillas-feria final"
cd /home/cesar/Dev/muni/.worktrees/vp-plantillas-feria-20261106/app
$V 'npm run test:unit'
$V 'npm --prefix functions run verificar-compartido'
$V 'bash /tmp/claude-1000/vp-plantillas-feria/funciones-emu.sh'
$V 'bash /tmp/claude-1000/vp-plantillas-feria/comparar-reglas.sh'
$V 'npm run build'
$V 'cd .. && red-team-fuzzer .'
$V 'cd .. && universal-pattern-detector --with-semgrep .'
$V 'cd .. && git diff --stat feature/claude-venta-servidor-20261106...HEAD'
```
Esperado: unitarias verdes (sin fallos nuevos frente a la base), funciones verdes (unit + integración),
`comparar-reglas.sh` → `IDENTICAS`, build OK, escáneres salida 0 (salida 1 = hallazgo alto: corregir), y el diff solo
toca: `app/src/lib/{plantillaFeria,funcionesCliente,plantillasCliente}.js`, `app/src/components/{CopiarFeria,GestionFerias,Historial}.jsx`,
`app/functions/src/{index.js,plantillas/**}`, `app/functions/compartido/{plantillaFeria,configuracionFeria,tarifas}.js`,
`app/functions/scripts/copiarCompartido.mjs`, `app/firestore.rules`, y los tests nuevos/actualizados listados.
Revisión manual adicional: `grep -rn "console.log" app/functions/src/plantillas` vacío; ningún log con `nombre`/`data`.

## Fuera de alcance

- Configuración de formulario por feria: no existe hoy; cuando exista, se agrega a la lista blanca de `plantillaFeria.js`.
- Copiar `ventaServidor`, vendedores asignados, historial de tarifas (`tarifas/2..n`), ventas, compradores,
  inscripciones, reservas, cupos, personas, operaciones de venta o el estado del espejo (`abierta`).
- Listar/borrar/renombrar plantillas desde la UI (solo crear/sobrescribir y usar); borrar plantillas lo hace devs por consola.
- Migrar «Crear Nueva Feria» y la edición existente a funciones (otro slug del ADR-001); tampoco se toca la ruta de venta de las Rules.
- Unificar `ventaServidorCliente.js` con `funcionesCliente.js` (si otro slug de la etapa 2 crea `funcionesCliente.js`, el arquitecto jefe fusiona).
- Revisar automáticamente fechas escritas a mano dentro de `normasComprobante` de la copia (la edición existente ya las bloquea al guardar).
- Activar Blaze, desplegar funciones o cambiar `PUBLIC_FUNCIONES_ACTIVAS` en producción.

PLAN_LISTO
