# Plan: reportes de ventas armables en el panel y exportación CSV/XLSX en el servidor (`reporteVentas` / `reporteExportar`)

Repositorio `muni-graneros/venta-puestos`. Base de código: rama `feature/claude-venta-servidor-20261106`
(ya trae `app/functions/`). El arquitecto jefe crea el worktree de este slug; todos los comandos corren en su
raíz (por eso empiezan con `cd app &&`). Slug: `vp-reportes-exportacion`.

Objetivo: una pantalla `/reportes/` donde devs, admin (con permiso `ventas` o `historial`) y alcalde (solo
agregado) arman reportes de ventas de una feria en un rango de fechas: por sector, por día, por procedencia,
por categoría (rubro), por vendedor y por estado de pago (pagado / pendiente / anulado), con totales, un gráfico
Chart.js accesible (tabla equivalente siempre visible, gráfico alternable, nunca solo color) y exportación
CSV/XLSX **generada en el servidor** por la función callable `reporteExportar`: datos minimizados (RUT
parcial; nombre, teléfono y correo solo con el permiso explícito `exportar_contacto` y un motivo de lista
cerrada), auditoría en `historial` (quién, cuándo, qué) en la misma transacción que el control de frecuencia,
límite de filas, de bytes y de frecuencia. Blaze no está activo: todo se prueba en emulador; la pantalla queda
deshabilitada con «Disponible al activar el plan Blaze» sin `PUBLIC_FUNCIONES_ACTIVAS=true`.

## Instrucciones al constructor (obligatorias)

- Registra **cada** verificación (rojo y verde) con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion <N|final> [--rojo] '<cmd>'`.
- TDD por tarea: escribe primero el test de la tarea tal cual está aquí, registra el rojo (`--rojo`),
  implementa lo mínimo, registra el verde.
- Commit por tarea: `git add <rutas nuevas exactas>` (solo si hay archivos nuevos) y luego
  `git commit --only -- <rutas>`; nunca `git add -A` ni `git add .`. Mensajes en español, convencionales
  (`feat(reportes): …`, `test(reglas): …`), **sin ninguna atribución a IA**.
- No se agrega **ninguna** dependencia npm (el XLSX se arma con `node:zlib`). Si crees que necesitas una, para
  y repórtalo. Si algún día se agrega una, versión exacta verificada con `npm view <paquete>@<versión> version`.
- No toques `app/firestore.rules`. No edites tests existentes salvo **una** línea autorizada:
  `app/tests/unit/compartidoFunciones.test.js:14` (`toHaveLength(16)` → `toHaveLength(18)`, Tarea 2).
- Ningún log, mensaje de error, documento de `historial` ni respuesta de `reporteVentas` puede contener
  nombre, RUT completo, teléfono, correo, dirección, edad o género de un comprador.
- `cd app && npm ci` y `cd app/functions && npm ci` antes de la Tarea 1 si no hay `node_modules`.

### Emulador (fuera del repo, bajo candado)

El puerto 8380 lo ocupa un contenedor ajeno: **no** uses `npm run test:reglas` ni `npm run test:funciones`
directamente. Crea este script (fuera del repo, no se commitea) y úsalo siempre:

`/tmp/claude-1000/vp-reportes-exportacion/emu-exec.sh`
```bash
#!/usr/bin/env bash
# Uso (desde la raíz del worktree): bash /tmp/claude-1000/vp-reportes-exportacion/emu-exec.sh <only> "<comando interno, corre en app/>"
set -euo pipefail
if [ -z "${EN_FLOCK:-}" ]; then EN_FLOCK=1 exec flock /tmp/claude-1000/emulador-ferias.lock bash "$0" "$@"; fi
ONLY=$1; INTERNO=$2
WT=$(git rev-parse --show-toplevel)
DIR=/tmp/claude-1000/vp-reportes-exportacion; mkdir -p "$DIR"
TMPCFG=$DIR/firebase.test.json
libre() { local p=$1; while ss -ltnH "sport = :$p" | grep -q .; do p=$((p+1)); done; echo "$p"; }
export P_FS=$(libre 8461) P_WS=$(libre 9461) P_AUTH=$(libre 9471) P_HUB=$(libre 4461) P_LOG=$(libre 4471)
node -e '
const fs=require("fs"),path=require("path");const [src,dst,app]=process.argv.slice(1);const j=JSON.parse(fs.readFileSync(src,"utf8"));
j.firestore.rules=app+"/"+j.firestore.rules;
if(j.functions) j.functions=j.functions.map(f=>({...f,source:path.relative(path.dirname(dst),app+"/"+f.source)}));
const E=process.env; j.emulators.firestore.port=+E.P_FS; j.emulators.firestore.websocketPort=+E.P_WS; if(j.emulators.auth) j.emulators.auth.port=+E.P_AUTH;
if(j.emulators.functions) j.emulators.functions.port=5380;
j.emulators.hub={host:"127.0.0.1",port:+E.P_HUB}; j.emulators.logging={host:"127.0.0.1",port:+E.P_LOG};
j.emulators.ui={enabled:false};
fs.writeFileSync(dst,JSON.stringify(j,null,2)+"\n");' "$WT/app/firebase.test.json" "$TMPCFG" "$WT/app"
cd "$WT/app"
npx --yes firebase-tools@15.34.0 emulators:exec --config "$TMPCFG" --only "$ONLY" --project demo-venta-puestos "$INTERNO"
```
Si 5380 está ocupado por otra sesión, espera; **no mates procesos ajenos**.

### Línea base (antes de la Tarea 1)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 1 'cd app && npm run test:unit 2>&1 | tail -5; cd functions && npx vitest run tests/unit 2>&1 | tail -5'
bash /tmp/claude-1000/vp-reportes-exportacion/emu-exec.sh firestore "npx vitest run tests/reglas --no-file-parallelism" > /tmp/claude-1000/vp-reportes-exportacion/reglas-base.txt 2>&1 || true
grep -oE "FAIL +tests/reglas/[^>]+> .*" /tmp/claude-1000/vp-reportes-exportacion/reglas-base.txt | sort -u > /tmp/claude-1000/vp-reportes-exportacion/fallos-base.txt || true
```
Lo que ya falle en la base no se arregla (fuera de alcance); anótalo en el mensaje del commit de la Tarea 1.

## Diagnóstico

Leído en el worktree `/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106` (HEAD `12d0984`).

1. **El único "reporte" de ventas vive en el Dashboard y se arma en el navegador.**
   `app/src/components/Dashboard.jsx:1972-1973` (`useVentasPorFecha` + `resumenGraficoVentas`) dibuja ventas por
   día y sector con Chart.js (`Dashboard.jsx:3050-3053`, `aria-label` y `fallbackContent`) y la tabla
   equivalente (`Dashboard.jsx:3136-3149`). No hay vistas por procedencia, rubro, vendedor ni estado de pago, ni
   filtro por rango de fechas. La paleta accesible está en `app/src/lib/coloresGrafico.js:10` (`COLORES_SECTOR`,
   medida por `tests/unit/dashboardGrafico.test.js`) y la alternativa textual en `coloresGrafico.js:23`.
2. **La exportación de ventas es del cliente y saca PII completa.** `exportarCSV` (`Dashboard.jsx:2103-2347`)
   lee `puestos`, `puestos_extra` y `compradores` con el SDK y arma un CSV con nombre, RUT completo, teléfono,
   edad, género, dirección y comuna (cabecera `Dashboard.jsx:2220-2245`). El gate es solo de rol en el cliente
   (`app/src/lib/exportVentas.js:23`, y su comentario `:16-20` reconoce que no es un control real). La traza se
   escribe desde el navegador (`exportVentas.js:53-60`). No hay límite de tamaño ni de frecuencia, ni motivo.
   El criterio de "excluidas" (no comercio / emergencia / RUT de relleno) está inline en `Dashboard.jsx:2185-2216`
   y usa `esRutDeRelleno` (`app/src/lib/comprador.js:134`).
3. **Las anulaciones** se guardan como respaldo inmutable en `ferias/{f}/ventas_anuladas/{id}`
   (`app/src/hooks/useFirestore.js:342`), que solo leen devs y admin (`app/firestore.rules:1214`): el alcalde no
   podría contar anuladas desde el cliente. Con Admin SDK la función sí puede, y devolverle solo el agregado.
4. **Permisos finos.** `PERMISOS_DISPONIBLES` (`app/src/components/GestionUsuarios.jsx:76-104`) tiene `ventas` e
   `historial` pero no `exportar_contacto`; solo el rol admin recibe permisos (`GestionUsuarios.jsx:1294`).
   `useAuth` no expone `permisos` (`app/src/hooks/useAuth.js:290-301`): la pantalla debe recibir sus
   capacidades del servidor. El alcalde no tiene MFA (`app/src/lib/mfa.js:15`, `ROLES_OPERADORES_MFA` sin
   alcalde). `AuthGuard` deja pasar devs/admin/alcalde a cualquier ruta y manda al vendedor a su dashboard
   (`app/src/components/AuthGuard.jsx:485-511`).
5. **Bitácora.** La regla `tipoHistorialValido` (`app/firestore.rules:1489-1508`) es lista cerrada y
   `tests/unit/historialCatalogo.test.js:36-41` exige que sea igual a `tipoConfig` de
   `app/src/components/Historial.jsx`. Si el tipo nuevo `reporte_exportado` se agrega a `tipoConfig`, hay que
   agregarlo a la regla y el navegador podría **forjar** auditorías de exportación. Decisión: el tipo vive en un
   catálogo aparte `TIPOS_SOLO_SERVIDOR` que `configTipo` (`Historial.jsx:188-190`) consulta después de
   `tipoConfig`; la regla no cambia y sigue negando ese tipo al cliente. El filtro «Auditoría»
   (`Historial.jsx:253`) lo incluye.
6. **Reglas sin cambios.** El comodín `match /{document=**}` (`app/firestore.rules:1745`) ya niega al cliente la
   colección nueva `limites_exportacion/{uid}` (control de frecuencia, solo Admin SDK). Cero expresiones nuevas.
7. **Funciones.** `app/functions/src/index.js` es el único archivo que importa Firebase; los handlers reciben
   dependencias por parámetro (`app/functions/src/venta/registrarVenta.js:10-15`) y el núcleo puro vive aparte
   (`app/functions/src/venta/nucleo.js`). El código puro de `app/src/lib` se comparte por copia verificada:
   `ENTRADAS` en `app/functions/scripts/copiarCompartido.mjs:12` y `tests/unit/compartidoFunciones.test.js:14`
   fija el tamaño del cierre en 16. `rutParcial` (`app/src/lib/inscritos.js:291`), `unirComprador`
   (`comprador.js:84`), `validarRutVenta` (`app/src/lib/fichaRut.js:188`), `montoRegistrado`
   (`app/src/lib/precioVenta.js:103`), `escaparCSV` (`app/src/lib/csv.js:10`, neutraliza fórmulas) y
   `nombreUsuarioSeguro` (`app/src/lib/nombreUsuario.js:25`) ya están en el cierre.
8. **Cliente de funciones.** `app/src/lib/ventaServidorCliente.js:8-24` prepara App Check, región y emulador
   solo para `registrarVenta`. `tests/unit/appCheckEnterprise.test.js:83` solo permite llamar `obtenerAppCheck`
   desde ese archivo (y dos más) y `tests/unit/ventaServidorPanel.test.js:24-29` fija los literales
   `getFunctions(baseFirebase.default, REGION_FUNCIONES)` y `httpsCallable(funciones, "registrarVenta"`. Se
   generaliza ese archivo con `llamarFuncion(nombre, datos, opciones)` (ADR-001 punto 4) sin romper esos tests.
9. **Hosting.** La ruta `/reportes/` queda cubierta por el bloque de cabeceras `"/!(inscripcion)/**"`
   (`app/firebase.json:151-160`), cuya CSP ya permite `https://southamerica-west1-ferias-graneros.cloudfunctions.net`;
   el `dist/reportes/index.html` estático se sirve antes del rewrite `**` (`app/firebase.json:31`). No se toca
   `firebase.json`.
10. **Dependencias.** `chart.js@4.5.1` y `react-chartjs-2@5.3.1` ya están (`app/package.json:20,26`). No hay
    librería XLSX. `node:zlib` trae `crc32` y `deflateRawSync` (Node 22.23.2 local; runtime `nodejs22`).

### Decisiones

- **Vista y exportación en el servidor.** `reporteVentas` (agregado, JSON, sin filas) y `reporteExportar`
  (archivo). La vista también va por función porque el alcalde no lee `ventas_anuladas` y porque las capacidades
  (exportar, detalle, contacto) las decide el servidor. Sin Blaze la pantalla queda deshabilitada (ADR-001).
- **Núcleo puro compartido**: `app/src/lib/reporteVentas.js` (normalizar, filtrar, agrupar, totales) y
  `app/src/lib/reporteExportacion.js` (capacidades, validación, motivos, frecuencia, hojas, CSV, textos), copiados
  con hash a `functions/compartido/`. La pantalla usa los mismos validadores para mostrar errores.
- **Día de una venta** = `venta.cupoFecha` (fecha de la jornada en Chile) y, si falta, `fechaVenta.slice(0,10)`.
  Una anulada cuenta en el día de su venta original. Las excluidas (no comercio) no entran a grupos ni montos,
  se cuentan aparte (mismo criterio que el CSV del Dashboard, incluido que un giro vacío excluye).
- **Capacidades**: devs → ver, exportar resumen y detalle, **sin** contacto; admin con `ventas` o `historial`
  → ver, exportar resumen y detalle; contacto solo admin con además `exportar_contacto`; alcalde → ver y
  exportar **solo el resumen**; vendedor y admin sin esos permisos → nada. MFA (`REPORTES_EXIGIR_MFA`, defecto
  `true`) se exige a todos menos al alcalde (no tiene segundo factor y solo recibe agregados).
- **Contacto**: solo en el detalle, motivo de lista cerrada (sin texto libre, que podría llevar PII); el RUT sigue
  parcial aun con contacto. Columnas extra: Nombre, Teléfono, Correo.
- **Límites**: detalle ≤ 5.000 filas; archivo ≤ 5 MB; ≤ 5 exportaciones por usuario cada 10 minutos
  (`limites_exportacion/{uid}`), todo inyectable para probar.
- **Auditoría**: `historial` tipo `reporte_exportado` escrito en la **misma transacción** que la marca de
  frecuencia, después de generar el archivo y antes de devolverlo: si la transacción falla, el archivo no sale.
- **Entrega**: el archivo vuelve en la respuesta del callable en base64 (≤ 5 MB → ≤ 7 MB base64) y el panel lo
  descarga con un Blob. Sin Storage ni URLs firmadas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son dos funciones con un solo flujo cada una y las seis
  agrupaciones se resuelven con una función de clave por dimensión dentro de un mismo `agruparFilas`; no hay
  tres o más variantes intercambiables con comportamiento propio ni acoplamiento probado que un patrón GoF
  resuelva (Strategy, https://refactoring.guru/design-patterns/strategy, sería prematuro: dos formatos de
  salida, CSV y XLSX, se eligen con un `if` en un solo lugar).

## Tarea 1: Núcleo puro de los reportes (`app/src/lib/reporteVentas.js`)

**Archivos**: crear `app/src/lib/reporteVentas.js` y `app/tests/unit/reporteVentas.test.js`.

**Contrato** (módulo puro: solo imports relativos de `src/lib`, sin Firebase, React ni `import.meta`):

```js
import { montoRegistrado } from "./precioVenta.js";
import { rutParcial } from "./inscritos.js";
import { esRutDeRelleno, unirComprador } from "./comprador.js";
import { validarRutVenta } from "./fichaRut.js";

export const DIMENSIONES = Object.freeze([
  { id: "sector", texto: "Sector" }, { id: "dia", texto: "Día" }, { id: "procedencia", texto: "Procedencia" },
  { id: "categoria", texto: "Categoría (rubro)" }, { id: "vendedor", texto: "Vendedor" }, { id: "estadoPago", texto: "Estado de pago" },
]);
export const ESTADOS_PAGO = Object.freeze({ pagado: "Pagado", pendiente: "Pendiente", anulado: "Anulado" });
export const SIN_DATO = "Sin dato";
export const RANGO_MAXIMO_DIAS = 366;
export const MENSAJES_FILTROS = Object.freeze({
  solicitud: "La solicitud del reporte tiene datos no permitidos.",
  feria: "Elige una feria.",
  desde: "Escribe la fecha de inicio (AAAA-MM-DD).",
  hasta: "Escribe la fecha de término (AAAA-MM-DD).",
  orden: "La fecha de inicio no puede ser posterior a la de término.",
  rango: "El rango no puede superar 366 días.",
});
export function validarFiltrosReporte(data, { clavesExtra = [] } = {}) // { ok:true, filtros:{feriaId,desde,hasta} } | { ok:false, errores }
export function fechaDeVenta(venta)                       // "AAAA-MM-DD" | null
export function esVentaExcluida(venta, comprador)         // boolean
export function filaDesdePuesto({ id, coleccion, datos, comprador }) // fila | null
export function filaDesdeAnulada({ id, datos })          // fila | null
export function filtrarFilas(filas, { desde, hasta })
export function agruparFilas(filas, dimension)
export function totalesFilas(filas)
export function armarReporte(filas, filtros)              // { filtros, totales, grupos: { sector, dia, procedencia, categoria, vendedor, estadoPago } }
export function etiquetaGraficoReporte(grupos, dimension) // texto alternativo del gráfico
export function formatoPesos(n)                           // "$16.000"
```

Reglas exactas:
- `validarFiltrosReporte`: `data` debe ser objeto plano (no array, no null) → si no, `errores.solicitud`.
  Claves permitidas: `feriaId`, `desde`, `hasta` y `clavesExtra`; cualquier otra → `errores.solicitud` (nunca
  se repite el valor). `feriaId` string `/^[A-Za-z0-9_-]{1,128}$/` → si no, `errores.feriaId = MENSAJES_FILTROS.feria`.
  Fechas: `/^\d{4}-\d{2}-\d{2}$/` y que `new Date(Date.UTC(a, m-1, d))` devuelva el mismo año/mes/día; si no,
  `errores.desde`/`errores.hasta` con su mensaje. Si ambas son válidas: `desde > hasta` → `errores.hasta =
  MENSAJES_FILTROS.orden`; días inclusivos `(hasta − desde)/86400000 + 1 > 366` → `errores.hasta = MENSAJES_FILTROS.rango`.
  `filtros` solo lleva `feriaId`, `desde`, `hasta`.
- `fechaDeVenta`: `cupoFecha` si calza `/^\d{4}-\d{2}-\d{2}$/`; si no, `fechaVenta.slice(0,10)` si `fechaVenta`
  es string que empieza con esa forma; si no, `null`.
- `esVentaExcluida(venta, comprador)`: réplica exacta de `esExcluido` de `Dashboard.jsx:2185-2216`: normaliza
  (`toLowerCase().trim().normalize("NFD").replace(/[̀-ͯ]/g,"").replace(/\s+/g," ")`) `giro` y
  `nombrePersona`; `true` si `esRutDeRelleno(venta, comprador)`; si alguno es exactamente uno de
  `["no comercio","nocomercio","no-comercio","no_comercio","emergencia","ok","o.k","o.k.","okey","okay","1","a","-",".",""]`;
  o si alguno incluye `"no comercio"` o `"emergencia"`. `venta` nula → `false`.
- `filaDesdePuesto`: `null` si `datos?.estado !== "vendido"` o no hay `datos.venta` objeto. Fila:
  `{ origen: "puesto", coleccion, puestoId: id, numero, sector, esExtra: coleccion === "puestos_extra", fecha,
  procedencia, categoria, vendedor, estadoPago, monto, retirada, excluida, rutParcial, contacto }` con
  `numero = Number.isInteger(datos.numero) ? datos.numero : (parseInt(id.split("_").pop(), 10) || 0)`,
  `sector = datos.sector || venta.sectorVenta || SIN_DATO`, `procedencia/categoria/vendedor` = `tipoProcedencia`
  / `giro` / `usuarioVenta` recortados o `SIN_DATO` si quedan vacíos, `estadoPago = venta.pagado === true ?
  "pagado" : "pendiente"`, `monto = montoRegistrado(venta)`, `retirada = venta.ventaRetirada === true`,
  `excluida = esVentaExcluida(venta, comprador)`. Con `unido = unirComprador(venta, comprador)`:
  `rutParcial = venta.rutParcial || rutParcial(unido.rutId) || (validarRutVenta(unido.rut ?? "").ok ?
  rutParcial(validarRutVenta(unido.rut).rutId) : "")`; `contacto = { nombre: venta.nombrePersona ?? "",
  telefono: unido.telefono ?? "", email: unido.email ?? "" }` (strings).
- `filaDesdeAnulada({ datos })`: `null` si `datos?.venta` no es objeto. Igual que la anterior con
  `origen: "anulada"`, `coleccion = datos.coleccion`, `puestoId = datos.puestoId`, `numero = datos.numero`
  (o del id), `sector = datos.sector || venta.sectorVenta || SIN_DATO`, `estadoPago: "anulado"`, comprador `null`.
- `filtrarFilas`: filas con `fecha !== null && desde <= fecha && fecha <= hasta` (comparación de strings).
- `agruparFilas(filas, dimension)`: ignora las excluidas. Clave: `sector`→`sector`, `dia`→`fecha`,
  `procedencia`, `categoria`, `vendedor`, `estadoPago`. Cada grupo:
  `{ clave, etiqueta, ventas, pagadas, pendientes, anuladas, monto, montoPagado, montoPendiente, montoAnulado }`
  (`ventas = pagadas + pendientes`; `monto = montoPagado + montoPendiente`; `montoAnulado` suma las anuladas;
  monto `null` suma 0). `etiqueta = ESTADOS_PAGO[clave]` para `estadoPago`, si no `clave`. Orden: `dia`
  ascendente por clave; `estadoPago` en orden pagado, pendiente, anulado; el resto por `monto` desc, luego
  `ventas` desc, luego `clave.localeCompare(otra, "es")`. Solo grupos con alguna fila.
- `totalesFilas`: `{ ventas, pagadas, pendientes, anuladas, excluidas, sinMonto, monto, montoPagado,
  montoPendiente, montoAnulado }`; `excluidas` cuenta toda fila excluida (cualquier estado) y esas no suman en
  nada más; `sinMonto` = no excluidas, no anuladas, con `monto === null`.
- `armarReporte(filas, filtros)`: `f = filtrarFilas(filas, filtros)`; devuelve `{ filtros, totales:
  totalesFilas(f), grupos }` con una entrada por cada `DIMENSIONES[i].id`.
- `etiquetaGraficoReporte(grupos, dimension)`: `texto = DIMENSIONES.find(id).texto.toLowerCase()`; sin grupos:
  `` `Ventas por ${texto}: sin ventas en el rango elegido.` ``; si no:
  `` `Ventas por ${texto}: ${n} ${n === 1 ? "grupo" : "grupos"}, ${ventas} ventas, ${formatoPesos(monto)} en total. El detalle está en la tabla a continuación.` ``
  (sumas de `ventas` y `monto` de los grupos).
- `formatoPesos(n)`: `` `$${new Intl.NumberFormat("es-CL").format(n)}` ``.

**Test (completo)** — `app/tests/unit/reporteVentas.test.js`:

```js
import { describe, it, expect } from "vitest";
import {
  DIMENSIONES, SIN_DATO, MENSAJES_FILTROS, validarFiltrosReporte, fechaDeVenta, esVentaExcluida,
  filaDesdePuesto, filaDesdeAnulada, filtrarFilas, agruparFilas, totalesFilas, armarReporte,
  etiquetaGraficoReporte, formatoPesos,
} from "../../src/lib/reporteVentas.js";

const venta = (extra = {}) => ({
  cupoFecha: "2026-11-02", fechaVenta: "2026-11-02T13:00:00.000Z", giro: "Bazar", tipoProcedencia: "Comuna",
  usuarioVenta: "Vendedora Uno", vendedorUid: "vend", montoVenta: 5000, pagado: false,
  nombrePersona: "Persona Sintética", rutParcial: "12.345.***-5", ...extra,
});
const puesto = (id, ventaExtra = {}, extra = {}) => ({
  id, coleccion: "puestos",
  datos: { numero: Number(id.split("_").pop()), sector: "Sector Molino", estado: "vendido", venta: venta(ventaExtra), ...extra },
});
const fila = (p, comprador = null) => filaDesdePuesto({ ...p, comprador });
const anulada = (puestoId, ventaExtra = {}) => filaDesdeAnulada({
  id: `puestos_${puestoId}_123456`,
  datos: { coleccion: "puestos", puestoId, numero: Number(puestoId.split("_").pop()), sector: "Sector Molino", venta: venta(ventaExtra) },
});

describe("validarFiltrosReporte", () => {
  it("acepta feria y rango válidos y devuelve solo esas claves", () => {
    expect(validarFiltrosReporte({ feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30" }))
      .toEqual({ ok: true, filtros: { feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30" } });
  });
  it("rechaza fechas imposibles, orden invertido y rangos de más de 366 días", () => {
    expect(validarFiltrosReporte({ feriaId: "f1", desde: "2026-02-30", hasta: "2026-03-01" }).errores.desde).toBe(MENSAJES_FILTROS.desde);
    expect(validarFiltrosReporte({ feriaId: "f1", desde: "2026-11-01", hasta: "30-11-2026" }).errores.hasta).toBe(MENSAJES_FILTROS.hasta);
    expect(validarFiltrosReporte({ feriaId: "f1", desde: "2026-11-30", hasta: "2026-11-01" }).errores.hasta).toBe(MENSAJES_FILTROS.orden);
    expect(validarFiltrosReporte({ feriaId: "f1", desde: "2025-01-01", hasta: "2026-01-02" }).errores.hasta).toBe(MENSAJES_FILTROS.rango);
    expect(validarFiltrosReporte({ feriaId: "f1", desde: "2025-01-01", hasta: "2026-01-01" }).ok).toBe(true);
  });
  it("feria inválida, claves de más o cuerpo que no es objeto → error sin repetir el valor", () => {
    expect(validarFiltrosReporte({ feriaId: "a/b", desde: "2026-11-01", hasta: "2026-11-01" }).errores.feriaId).toBe(MENSAJES_FILTROS.feria);
    const r = validarFiltrosReporte({ feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-01", rut: "12.345.678-5" });
    expect(r.ok).toBe(false);
    expect(r.errores.solicitud).toBe(MENSAJES_FILTROS.solicitud);
    expect(JSON.stringify(r)).not.toContain("12.345.678-5");
    expect(validarFiltrosReporte(null).ok).toBe(false);
    expect(validarFiltrosReporte([]).errores.solicitud).toBe(MENSAJES_FILTROS.solicitud);
  });
  it("clavesExtra admite claves adicionales sin devolverlas en filtros", () => {
    expect(validarFiltrosReporte({ feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-01", formato: "csv" }, { clavesExtra: ["formato"] }))
      .toEqual({ ok: true, filtros: { feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-01" } });
  });
});

describe("fechaDeVenta", () => {
  it("prefiere la jornada (cupoFecha); si no, la fecha de fechaVenta; si no, null", () => {
    expect(fechaDeVenta({ cupoFecha: "2026-11-02", fechaVenta: "2026-11-03T02:00:00.000Z" })).toBe("2026-11-02");
    expect(fechaDeVenta({ fechaVenta: "2026-11-03T02:00:00.000Z" })).toBe("2026-11-03");
    expect(fechaDeVenta({ cupoFecha: "ayer" })).toBeNull();
    expect(fechaDeVenta(null)).toBeNull();
  });
});

describe("filaDesdePuesto / filaDesdeAnulada", () => {
  it("normaliza una venta pagada con RUT parcial y el contacto del comprador", () => {
    const f = fila(puesto("molino_3", { pagado: true }), { rutId: "123456785", telefono: "+56 9 1234 5678", email: "persona@prueba.invalid" });
    expect(f).toEqual({
      origen: "puesto", coleccion: "puestos", puestoId: "molino_3", numero: 3, sector: "Sector Molino", esExtra: false,
      fecha: "2026-11-02", procedencia: "Comuna", categoria: "Bazar", vendedor: "Vendedora Uno", estadoPago: "pagado",
      monto: 5000, retirada: false, excluida: false, rutParcial: "12.345.***-5",
      contacto: { nombre: "Persona Sintética", telefono: "+56 9 1234 5678", email: "persona@prueba.invalid" },
    });
  });
  it("sin procedencia, rubro o vendedor usa «Sin dato»; sin monto, null y pendiente", () => {
    const f = fila(puesto("molino_4", { giro: " ", tipoProcedencia: undefined, usuarioVenta: "", montoVenta: 0 }));
    expect([f.procedencia, f.categoria, f.vendedor, f.monto, f.estadoPago]).toEqual([SIN_DATO, SIN_DATO, SIN_DATO, null, "pendiente"]);
  });
  it("RUT legado completo en la venta: la fila solo lleva el parcial", () => {
    const f = fila(puesto("molino_5", { rutParcial: undefined, rut: "12.345.678-5" }));
    expect(f.rutParcial).toBe("12.345.***-5");
    expect(JSON.stringify({ ...f, contacto: undefined })).not.toContain("678");
  });
  it("un puesto que no está vendido o sin venta no es fila", () => {
    expect(fila(puesto("molino_6", {}, { estado: "disponible" }))).toBeNull();
    expect(filaDesdePuesto({ id: "molino_7", coleccion: "puestos", datos: { estado: "vendido" }, comprador: null })).toBeNull();
  });
  it("puesto extra: esExtra y número del id cuando el documento no lo trae", () => {
    const f = filaDesdePuesto({ id: "molino_21", coleccion: "puestos_extra", datos: { sector: "Sector Molino", estado: "vendido", esExtra: true, venta: venta() }, comprador: null });
    expect([f.esExtra, f.numero, f.coleccion]).toEqual([true, 21, "puestos_extra"]);
  });
  it("anulada: estado anulado con la fecha de la venta original; sin venta, null", () => {
    expect(anulada("molino_8", { pagado: true })).toMatchObject({ origen: "anulada", estadoPago: "anulado", puestoId: "molino_8", numero: 8, fecha: "2026-11-02", monto: 5000 });
    expect(filaDesdeAnulada({ id: "y", datos: { coleccion: "puestos", puestoId: "molino_9", venta: null } })).toBeNull();
  });
});

describe("esVentaExcluida (mismo criterio que el CSV del Dashboard)", () => {
  it.each([["giro", "No Comercio"], ["giro", "EMERGENCIA"], ["nombrePersona", "ok"], ["giro", "-"], ["giro", ""], ["giro", "venta no comercio"]])(
    "%s=%s → excluida", (campo, valor) => {
      expect(esVentaExcluida({ giro: "Bazar", nombrePersona: "Ana", [campo]: valor }, null)).toBe(true);
    });
  it("RUT de relleno → excluida; venta normal → no; sin venta → no", () => {
    expect(esVentaExcluida({ giro: "Bazar", nombrePersona: "Ana" }, { rut: "11.111.111-1" })).toBe(true);
    expect(esVentaExcluida({ giro: "Bazar", nombrePersona: "Ana" }, { rut: "12.345.678-5" })).toBe(false);
    expect(esVentaExcluida(null, null)).toBe(false);
  });
});

const FILAS = [
  fila(puesto("molino_1", { pagado: true, montoVenta: 5000 })),
  fila(puesto("molino_2", { montoVenta: 7000, cupoFecha: "2026-11-03", tipoProcedencia: "Otra comuna", giro: "Ropa", usuarioVenta: "Vendedor Dos" })),
  fila(puesto("molino_3", { montoVenta: undefined, cupoFecha: "2026-11-03" })),
  fila(puesto("tranque_1", { pagado: true, montoVenta: 4000 }, { sector: "Sector Tranque" })),
  fila(puesto("molino_9", { giro: "No comercio", montoVenta: 9000 })),
  anulada("molino_10", { montoVenta: 6000 }),
  fila(puesto("molino_11", { cupoFecha: "2026-12-01", montoVenta: 1000 })),
];
const NOV = { feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30" };
const g = (clave, campos) => ({ clave, etiqueta: clave, ventas: 0, pagadas: 0, pendientes: 0, anuladas: 0, monto: 0, montoPagado: 0, montoPendiente: 0, montoAnulado: 0, ...campos });

describe("filtrar, agrupar y totalizar", () => {
  const nov = filtrarFilas(FILAS, NOV);
  it("el rango es inclusivo y deja fuera diciembre", () => {
    expect(nov).toHaveLength(6);
    expect(nov.map((f) => f.puestoId)).not.toContain("molino_11");
  });
  it("totales: excluidas aparte, anuladas fuera del monto, sin monto contadas", () => {
    expect(totalesFilas(nov)).toEqual({
      ventas: 4, pagadas: 2, pendientes: 2, anuladas: 1, excluidas: 1, sinMonto: 1,
      monto: 16000, montoPagado: 9000, montoPendiente: 7000, montoAnulado: 6000,
    });
  });
  it("por sector, ordenado por monto", () => {
    expect(agruparFilas(nov, "sector")).toEqual([
      g("Sector Molino", { ventas: 3, pagadas: 1, pendientes: 2, anuladas: 1, monto: 12000, montoPagado: 5000, montoPendiente: 7000, montoAnulado: 6000 }),
      g("Sector Tranque", { ventas: 1, pagadas: 1, monto: 4000, montoPagado: 4000 }),
    ]);
  });
  it("por día, en orden de fecha", () => {
    expect(agruparFilas(nov, "dia")).toEqual([
      g("2026-11-02", { ventas: 2, pagadas: 2, anuladas: 1, monto: 9000, montoPagado: 9000, montoAnulado: 6000 }),
      g("2026-11-03", { ventas: 2, pendientes: 2, monto: 7000, montoPendiente: 7000 }),
    ]);
  });
  it("por estado de pago: pagado, pendiente, anulado, con etiqueta en texto", () => {
    const grupos = agruparFilas(nov, "estadoPago");
    expect(grupos.map((x) => [x.clave, x.etiqueta])).toEqual([["pagado", "Pagado"], ["pendiente", "Pendiente"], ["anulado", "Anulado"]]);
    expect(grupos[2]).toMatchObject({ ventas: 0, anuladas: 1, monto: 0, montoAnulado: 6000 });
  });
  it("por vendedor, procedencia y categoría", () => {
    expect(agruparFilas(nov, "vendedor").map((x) => [x.clave, x.monto])).toEqual([["Vendedora Uno", 9000], ["Vendedor Dos", 7000]]);
    expect(agruparFilas(nov, "procedencia").map((x) => x.clave)).toEqual(["Comuna", "Otra comuna"]);
    expect(agruparFilas(nov, "categoria").map((x) => x.clave)).toEqual(["Bazar", "Ropa"]);
  });
  it("empate de monto: más ventas primero y luego orden alfabético", () => {
    const filas = [
      fila(puesto("molino_1", { montoVenta: 5000, giro: "Zapatos" })),
      fila(puesto("molino_2", { montoVenta: 5000, giro: "Abarrotes" })),
      fila(puesto("molino_3", { montoVenta: 2500, giro: "Comida" })),
      fila(puesto("molino_4", { montoVenta: 2500, giro: "Comida" })),
    ];
    expect(agruparFilas(filas, "categoria").map((x) => x.clave)).toEqual(["Comida", "Abarrotes", "Zapatos"]);
  });
  it("armarReporte trae filtros, totales y las seis dimensiones", () => {
    const r = armarReporte(FILAS, NOV);
    expect(r.filtros).toEqual(NOV);
    expect(r.totales.ventas).toBe(4);
    expect(Object.keys(r.grupos).sort()).toEqual(DIMENSIONES.map((d) => d.id).sort());
  });
  it("texto alternativo del gráfico y formato de pesos", () => {
    const r = armarReporte(FILAS, NOV);
    expect(etiquetaGraficoReporte(r.grupos.sector, "sector"))
      .toBe("Ventas por sector: 2 grupos, 4 ventas, $16.000 en total. El detalle está en la tabla a continuación.");
    expect(etiquetaGraficoReporte([], "estadoPago")).toBe("Ventas por estado de pago: sin ventas en el rango elegido.");
    expect(formatoPesos(0)).toBe("$0");
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 1 --rojo 'cd app && npx vitest run tests/unit/reporteVentas.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 1 'cd app && npx vitest run tests/unit/reporteVentas.test.js && npm run test:unit'
```
Salida esperada: rojo por módulo inexistente; verde con todos los tests del archivo pasando y `test:unit` sin
fallos nuevos respecto de la línea base (el test de compartido sigue en 16: el módulo aún no es entrada).

**Aceptación**: módulo puro (sin `firebase`, `react` ni `import.meta`); test verde.
Commit: `feat(reportes): nucleo puro de reportes de ventas por sector, dia, procedencia, rubro, vendedor y pago`
(`git add app/src/lib/reporteVentas.js app/tests/unit/reporteVentas.test.js` y `git commit --only -- <esas rutas>`).

## Tarea 2: Reglas de exportación puras y copia compartida (`app/src/lib/reporteExportacion.js`)

**Archivos**: crear `app/src/lib/reporteExportacion.js`, `app/tests/unit/reporteExportacion.test.js`;
modificar `app/functions/scripts/copiarCompartido.mjs:12` (agregar `"reporteVentas.js", "reporteExportacion.js"`
al final de `ENTRADAS`), regenerar `app/functions/compartido/` con `cd app/functions && npm run copiar-compartido`
y cambiar **solo** `app/tests/unit/compartidoFunciones.test.js:14` a `expect(cierre).toHaveLength(18);`.

**Contrato** (puro; imports: `./csv.js` y `./reporteVentas.js`):

```js
export const PERMISOS_VER_REPORTES = Object.freeze(["ventas", "historial"]);
export const PERMISO_EXPORTAR_CONTACTO = "exportar_contacto";
export const FORMATOS = Object.freeze(["csv", "xlsx"]);
export const TIPOS_EXPORTACION = Object.freeze(["resumen", "detalle"]);
export const MOTIVOS_EXPORTACION_CONTACTO = Object.freeze([
  { valor: "notificar_pago", texto: "Avisar a los feriantes de pagos pendientes" },
  { valor: "fiscalizacion", texto: "Fiscalización o control municipal" },
  { valor: "solicitud_arcop", texto: "Solicitud ARCOP de la persona" },
]);
export const LIMITE_FILAS = 5000;
export const LIMITE_BYTES = 5 * 1024 * 1024;
export const FRECUENCIA = Object.freeze({ ventanaMs: 10 * 60 * 1000, maximo: 5 });
export const MENSAJE_FRECUENCIA = "Hiciste demasiadas exportaciones. Espera unos minutos e intenta de nuevo.";
export const MENSAJES_EXPORTACION = Object.freeze({
  formato: "Elige el formato: CSV o Excel (XLSX).",
  tipo: "Elige qué exportar: resumen o detalle.",
  conContacto: "Indica si incluyes los datos de contacto.",
  contactoSoloDetalle: "Los datos de contacto solo se incluyen en el detalle.",
  motivo: "Elige el motivo para exportar los datos de contacto.",
  motivoSobra: "El motivo solo se indica al incluir los datos de contacto.",
  sinPermiso: "No tienes permiso para exportar reportes de esta feria.",
  soloResumen: "Tu rol solo puede exportar el resumen.",
  sinPermisoContacto: "No tienes el permiso para exportar datos de contacto.",
});
export const CODIGOS_REPORTE = Object.freeze(["no_autorizado", "sin_permiso", "validacion", "limite_filas", "limite_tamano", "sin_datos", "frecuencia", "servicio"]);
export const COLUMNAS_DETALLE = Object.freeze(["N°", "Puesto", "Sector", "Tipo de puesto", "Fecha", "Procedencia", "Categoría (rubro)", "Vendedor", "Estado de pago", "Monto", "RUT (parcial)", "Retirada", "Estado del registro"]);
export const COLUMNAS_CONTACTO = Object.freeze(["Nombre", "Teléfono", "Correo"]);
export const COLUMNAS_GRUPO = Object.freeze(["Ventas", "Pagadas", "Pendientes", "Anuladas", "Monto total", "Monto pagado", "Monto pendiente", "Monto anulado"]);

export function capacidadesReporte(perfil)            // { puedeVer, puedeExportar, puedeExportarDetalle, puedeExportarContacto }
export function validarSolicitudExportacion(data)     // { ok:true, solicitud } | { ok:false, errores }
export function autorizarExportacion(capacidades, solicitud) // { permitido: true } | { permitido: false, mensaje }
export function evaluarFrecuencia(previo, ahoraMs)    // { permitido, marcas }
export function hojasResumen(reporte, { feriaNombre }) // [{ nombre, cabecera, filas }]
export function hojaDetalle(filas, { conContacto })    // { nombre: "Detalle", cabecera, filas }
export function csvDeHojas(hojas)                     // string con BOM
export function nombreArchivoReporte(solicitud)
export function descripcionExportacion(solicitud)
export function filtroAuditoria(solicitud)
export function mensajeErrorReporte(error, porDefecto)
```

Reglas exactas:
- `capacidadesReporte`: todo `false` si `perfil` no es objeto o está inactivo (`"activo" in perfil ?
  perfil.activo === true : true`). `permisos = Array.isArray(perfil.permisos) ? perfil.permisos : []`.
  devs → `{true, true, true, false}`; admin con `ventas` o `historial` → `{true, true, true,
  permisos.includes("exportar_contacto")}`; admin sin ellos → todo false; alcalde → `{true, true, false, false}`
  (ignora sus permisos); cualquier otro rol → todo false.
- `validarSolicitudExportacion`: `validarFiltrosReporte(data, { clavesExtra: ["formato","tipo","conContacto","motivo"] })`;
  si no ok, devolver esos errores. Luego: `formato ∈ FORMATOS` (si no `errores.formato`), `tipo ∈ TIPOS_EXPORTACION`
  (`errores.tipo`), `typeof conContacto === "boolean"` (`errores.conContacto`). Con `conContacto === true`:
  `tipo !== "detalle"` → `errores.conContacto = contactoSoloDetalle`; `motivo` no está en los `valor` de
  `MOTIVOS_EXPORTACION_CONTACTO` → `errores.motivo = motivo`. Con `conContacto === false` y `motivo !== undefined`
  → `errores.motivo = motivoSobra`. OK → `solicitud = { feriaId, desde, hasta, formato, tipo, conContacto,
  motivo: conContacto ? motivo : null }`.
- `autorizarExportacion`: `!puedeExportar` → `sinPermiso`; `tipo === "detalle" && !puedeExportarDetalle` →
  `soloResumen`; `conContacto && !puedeExportarContacto` → `sinPermisoContacto`; si no `{ permitido: true }`.
- `evaluarFrecuencia(previo, ahoraMs)`: `marcas` = números finitos de `previo?.marcas` (si es array) con
  `ahoraMs - FRECUENCIA.ventanaMs < m <= ahoraMs`; `permitido = marcas.length < FRECUENCIA.maximo`; si
  permitido, agrega `ahoraMs` al final.
- `hojasResumen(reporte, { feriaNombre })`: primera hoja `{ nombre: "Totales", cabecera: ["Indicador","Valor"],
  filas }` con exactamente: Feria, Desde, Hasta, Ventas, Pagadas, Pendientes, Anuladas, «Excluidas (no comercio)»,
  «Ventas sin monto registrado», «Monto total», «Monto pagado», «Monto pendiente», «Monto anulado» (ver test);
  luego una hoja por `DIMENSIONES` con `nombre = d.texto`, `cabecera = [d.texto, ...COLUMNAS_GRUPO]` y filas
  `[g.etiqueta, g.ventas, g.pagadas, g.pendientes, g.anuladas, g.monto, g.montoPagado, g.montoPendiente, g.montoAnulado]`.
- `hojaDetalle(filas, { conContacto })`: filas ordenadas por `fecha`, luego `sector.localeCompare(…, "es")`, luego
  `numero`. Cada fila: `[i+1, numero, sector, esExtra ? "Extra" : "Normal", fecha, procedencia, categoria,
  vendedor, ESTADOS_PAGO[estadoPago], monto ?? "No registrado", rutParcial, retirada ? "Sí" : "No",
  excluida ? "Excluido" : "Válido"]` y, con contacto, `contacto.nombre, contacto.telefono, contacto.email`.
  Sin contacto, la fila no lleva ningún dato de `contacto`.
- `csvDeHojas(hojas)`: `"﻿"` + líneas unidas con `"\n"`; cada celda con `escaparCSV`. Con una sola hoja:
  cabecera y filas. Con varias: por hoja, una línea con su nombre, la cabecera y sus filas, y una línea vacía
  entre hojas (ver test).
- `nombreArchivoReporte` → `` `reporte-${tipo}_${feriaId}_${desde}_${hasta}.${formato}` ``.
- `descripcionExportacion` → `` `Reporte de ventas exportado: ${tipo} ${formato.toUpperCase()} del ${desde} al ${hasta}, ` ``
  + (`con datos de contacto (motivo: ${texto del motivo})` | `sin datos de contacto`).
- `filtroAuditoria` → `` `${tipo}|${formato}|${desde}|${hasta}|${conContacto ? `contacto:${motivo}` : "sin_contacto"}` ``.
- `mensajeErrorReporte(error, porDefecto)`: si `error?.details?.codigo ∈ CODIGOS_REPORTE` y `error.message` es
  string no vacío → `error.message`; si no, `porDefecto`.

**Test (completo)** — `app/tests/unit/reporteExportacion.test.js`:

```js
import { describe, it, expect } from "vitest";
import {
  MENSAJES_EXPORTACION, LIMITE_FILAS, LIMITE_BYTES, FRECUENCIA, CODIGOS_REPORTE, COLUMNAS_DETALLE, COLUMNAS_CONTACTO,
  capacidadesReporte, validarSolicitudExportacion, autorizarExportacion, evaluarFrecuencia, hojasResumen,
  hojaDetalle, csvDeHojas, nombreArchivoReporte, descripcionExportacion, filtroAuditoria, mensajeErrorReporte,
} from "../../src/lib/reporteExportacion.js";
import { filaDesdePuesto, armarReporte, MENSAJES_FILTROS } from "../../src/lib/reporteVentas.js";

const BASE = { feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30" };
const SOL = (extra = {}) => ({ ...BASE, formato: "csv", tipo: "resumen", conContacto: false, ...extra });
const NADA = { puedeVer: false, puedeExportar: false, puedeExportarDetalle: false, puedeExportarContacto: false };
const venta = (extra = {}) => ({
  cupoFecha: "2026-11-02", giro: "Bazar", tipoProcedencia: "Comuna", usuarioVenta: "Vendedora Uno",
  montoVenta: 5000, pagado: true, nombrePersona: "Persona Sintética", rutParcial: "12.345.***-5", ...extra,
});
const fila = (id, ventaExtra = {}, comprador = null, extra = {}) => filaDesdePuesto({
  id, coleccion: "puestos", comprador,
  datos: { numero: Number(id.split("_").pop()), sector: "Sector Molino", estado: "vendido", venta: venta(ventaExtra), ...extra },
});
const COMPRADOR = { rutId: "123456785", telefono: "+56 9 1234 5678", email: "persona@prueba.invalid" };

describe("límites", () => {
  it("valores fijos del contrato", () => {
    expect(LIMITE_FILAS).toBe(5000);
    expect(LIMITE_BYTES).toBe(5242880);
    expect(FRECUENCIA).toEqual({ ventanaMs: 600000, maximo: 5 });
    expect([...CODIGOS_REPORTE].sort()).toEqual(["frecuencia", "limite_filas", "limite_tamano", "no_autorizado", "servicio", "sin_datos", "sin_permiso", "validacion"]);
  });
});

describe("capacidadesReporte", () => {
  it.each([
    [{ rol: "devs" }, { puedeVer: true, puedeExportar: true, puedeExportarDetalle: true, puedeExportarContacto: false }],
    [{ rol: "devs", permisos: ["exportar_contacto"] }, { puedeVer: true, puedeExportar: true, puedeExportarDetalle: true, puedeExportarContacto: false }],
    [{ rol: "admin", permisos: ["ventas"] }, { puedeVer: true, puedeExportar: true, puedeExportarDetalle: true, puedeExportarContacto: false }],
    [{ rol: "admin", permisos: ["historial", "exportar_contacto"] }, { puedeVer: true, puedeExportar: true, puedeExportarDetalle: true, puedeExportarContacto: true }],
    [{ rol: "admin", permisos: ["exportar_contacto"] }, NADA],
    [{ rol: "admin" }, NADA],
    [{ rol: "admin", permisos: ["ventas"], activo: false }, NADA],
    [{ rol: "alcalde", permisos: ["exportar_contacto", "ventas"] }, { puedeVer: true, puedeExportar: true, puedeExportarDetalle: false, puedeExportarContacto: false }],
    [{ rol: "vendedor", permisos: ["ventas"] }, NADA],
    [null, NADA],
  ])("%j", (perfil, esperado) => {
    expect(capacidadesReporte(perfil)).toEqual(esperado);
  });
});

describe("validarSolicitudExportacion", () => {
  it("resumen sin contacto: ok con motivo null", () => {
    expect(validarSolicitudExportacion(SOL())).toEqual({ ok: true, solicitud: { ...SOL(), motivo: null } });
  });
  it("detalle con contacto y motivo de la lista: ok", () => {
    const s = SOL({ tipo: "detalle", formato: "xlsx", conContacto: true, motivo: "fiscalizacion" });
    expect(validarSolicitudExportacion(s)).toEqual({ ok: true, solicitud: s });
  });
  it.each([
    [SOL({ formato: "pdf" }), "formato", MENSAJES_EXPORTACION.formato],
    [SOL({ tipo: "todo" }), "tipo", MENSAJES_EXPORTACION.tipo],
    [{ ...BASE, formato: "csv", tipo: "resumen" }, "conContacto", MENSAJES_EXPORTACION.conContacto],
    [SOL({ conContacto: true, motivo: "fiscalizacion" }), "conContacto", MENSAJES_EXPORTACION.contactoSoloDetalle],
    [SOL({ tipo: "detalle", conContacto: true }), "motivo", MENSAJES_EXPORTACION.motivo],
    [SOL({ tipo: "detalle", conContacto: true, motivo: "curiosidad" }), "motivo", MENSAJES_EXPORTACION.motivo],
    [SOL({ motivo: "fiscalizacion" }), "motivo", MENSAJES_EXPORTACION.motivoSobra],
    [SOL({ telefono: "+56 9 1234 5678" }), "solicitud", MENSAJES_FILTROS.solicitud],
    [SOL({ desde: "2026-13-01" }), "desde", MENSAJES_FILTROS.desde],
  ])("%j → error en %s", (data, campo, mensaje) => {
    const r = validarSolicitudExportacion(data);
    expect(r.ok).toBe(false);
    expect(r.errores[campo]).toBe(mensaje);
    expect(JSON.stringify(r)).not.toContain("+56");
  });
});

describe("autorizarExportacion", () => {
  const alcalde = capacidadesReporte({ rol: "alcalde" });
  const adminVentas = capacidadesReporte({ rol: "admin", permisos: ["ventas"] });
  it("el alcalde exporta el resumen y no el detalle", () => {
    expect(autorizarExportacion(alcalde, SOL())).toEqual({ permitido: true });
    expect(autorizarExportacion(alcalde, SOL({ tipo: "detalle" }))).toEqual({ permitido: false, mensaje: MENSAJES_EXPORTACION.soloResumen });
  });
  it("sin exportar_contacto no hay contacto; sin capacidades no hay nada", () => {
    expect(autorizarExportacion(adminVentas, SOL({ tipo: "detalle", conContacto: true, motivo: "fiscalizacion" })))
      .toEqual({ permitido: false, mensaje: MENSAJES_EXPORTACION.sinPermisoContacto });
    expect(autorizarExportacion(NADA, SOL())).toEqual({ permitido: false, mensaje: MENSAJES_EXPORTACION.sinPermiso });
  });
});

describe("evaluarFrecuencia", () => {
  const AHORA = 1_800_000_000_000;
  it("sin registro previo: permitido y marca la hora", () => {
    expect(evaluarFrecuencia(null, AHORA)).toEqual({ permitido: true, marcas: [AHORA] });
  });
  it("cinco en la ventana: no permitido y no agrega", () => {
    const marcas = [1, 2, 3, 4, 5].map((i) => AHORA - i * 1000);
    expect(evaluarFrecuencia({ marcas }, AHORA)).toEqual({ permitido: false, marcas });
  });
  it("descarta marcas viejas, futuras o basura", () => {
    const previo = { marcas: [AHORA - FRECUENCIA.ventanaMs - 1, AHORA - 1000, "x", Number.NaN, AHORA + 60000] };
    expect(evaluarFrecuencia(previo, AHORA)).toEqual({ permitido: true, marcas: [AHORA - 1000, AHORA] });
  });
});

describe("hojas, CSV y textos de auditoría", () => {
  const FILAS = [fila("molino_2", { pagado: false, montoVenta: 7000 }, COMPRADOR), fila("molino_1", {}, COMPRADOR)];
  const reporte = armarReporte(FILAS, BASE);

  it("resumen: hoja Totales y una por dimensión, sin datos de compradores", () => {
    const hojas = hojasResumen(reporte, { feriaNombre: "Feria sintética" });
    expect(hojas.map((h) => h.nombre)).toEqual(["Totales", "Sector", "Día", "Procedencia", "Categoría (rubro)", "Vendedor", "Estado de pago"]);
    expect(hojas[0].cabecera).toEqual(["Indicador", "Valor"]);
    expect(hojas[0].filas).toEqual([
      ["Feria", "Feria sintética"], ["Desde", "2026-11-01"], ["Hasta", "2026-11-30"], ["Ventas", 2], ["Pagadas", 1],
      ["Pendientes", 1], ["Anuladas", 0], ["Excluidas (no comercio)", 0], ["Ventas sin monto registrado", 0],
      ["Monto total", 12000], ["Monto pagado", 5000], ["Monto pendiente", 7000], ["Monto anulado", 0],
    ]);
    expect(hojas[1].cabecera).toEqual(["Sector", "Ventas", "Pagadas", "Pendientes", "Anuladas", "Monto total", "Monto pagado", "Monto pendiente", "Monto anulado"]);
    expect(hojas[1].filas).toEqual([["Sector Molino", 2, 1, 1, 0, 12000, 5000, 7000, 0]]);
    expect(hojas[6].filas).toEqual([["Pagado", 1, 1, 0, 0, 5000, 5000, 0, 0], ["Pendiente", 1, 0, 1, 0, 7000, 0, 7000, 0]]);
    const texto = JSON.stringify(hojas);
    for (const pii of ["Persona Sintética", "+56", "persona@prueba.invalid", "12.345.***-5"]) expect(texto).not.toContain(pii);
  });

  it("detalle sin contacto: ordenado, RUT parcial y nada de contacto", () => {
    const h = hojaDetalle(FILAS, { conContacto: false });
    expect(h.nombre).toBe("Detalle");
    expect(h.cabecera).toEqual([...COLUMNAS_DETALLE]);
    expect(h.filas[0]).toEqual([1, 1, "Sector Molino", "Normal", "2026-11-02", "Comuna", "Bazar", "Vendedora Uno", "Pagado", 5000, "12.345.***-5", "No", "Válido"]);
    expect(h.filas[1][0]).toBe(2);
    const texto = JSON.stringify(h);
    for (const pii of ["Persona Sintética", "+56", "persona@prueba.invalid", "123456785"]) expect(texto).not.toContain(pii);
  });

  it("detalle con contacto: tres columnas al final; monto ausente y excluido en texto", () => {
    const filas = [fila("molino_3", { montoVenta: undefined, giro: "No comercio" }, COMPRADOR)];
    const h = hojaDetalle(filas, { conContacto: true });
    expect(h.cabecera).toEqual([...COLUMNAS_DETALLE, ...COLUMNAS_CONTACTO]);
    expect(h.filas[0].slice(9)).toEqual(["No registrado", "12.345.***-5", "No", "Excluido", "Persona Sintética", "+56 9 1234 5678", "persona@prueba.invalid"]);
  });

  it("CSV: BOM, fórmulas neutralizadas y secciones por hoja", () => {
    expect(csvDeHojas([{ nombre: "A", cabecera: ["x", "y"], filas: [[1, "=2"]] }])).toBe("﻿x,y\n1,'=2");
    expect(csvDeHojas([{ nombre: "A", cabecera: ["x"], filas: [[1]] }, { nombre: "B", cabecera: ["y"], filas: [["b,c"]] }]))
      .toBe("﻿A\nx\n1\n\nB\ny\n\"b,c\"");
  });

  it("nombre de archivo, descripción y filtro de la auditoría", () => {
    const contacto = SOL({ tipo: "detalle", formato: "xlsx", conContacto: true, motivo: "fiscalizacion" });
    expect(nombreArchivoReporte(contacto)).toBe("reporte-detalle_f1_2026-11-01_2026-11-30.xlsx");
    expect(descripcionExportacion(SOL())).toBe("Reporte de ventas exportado: resumen CSV del 2026-11-01 al 2026-11-30, sin datos de contacto");
    expect(descripcionExportacion(contacto)).toBe("Reporte de ventas exportado: detalle XLSX del 2026-11-01 al 2026-11-30, con datos de contacto (motivo: Fiscalización o control municipal)");
    expect(filtroAuditoria(SOL())).toBe("resumen|csv|2026-11-01|2026-11-30|sin_contacto");
    expect(filtroAuditoria(contacto)).toBe("detalle|xlsx|2026-11-01|2026-11-30|contacto:fiscalizacion");
  });

  it("mensajeErrorReporte: mensaje del servidor solo con código del contrato", () => {
    expect(mensajeErrorReporte({ details: { codigo: "frecuencia" }, message: "Espera." }, "Falló")).toBe("Espera.");
    expect(mensajeErrorReporte({ details: { codigo: "otro" }, message: "Interno" }, "Falló")).toBe("Falló");
    expect(mensajeErrorReporte({ details: { codigo: "sin_permiso" }, message: "" }, "Falló")).toBe("Falló");
    expect(mensajeErrorReporte(new Error("x"), "Falló")).toBe("Falló");
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 2 --rojo 'cd app && npx vitest run tests/unit/reporteExportacion.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 2 'cd app && npx vitest run tests/unit/reporteExportacion.test.js tests/unit/compartidoFunciones.test.js && node functions/scripts/copiarCompartido.mjs --verificar && npm run test:unit'
```
Salida esperada: verde; `--verificar` imprime «functions/compartido coincide con src/lib.»; `test:unit` sin fallos nuevos.

**Aceptación**: `app/functions/compartido/` tiene exactamente el cierre (18 archivos, incluidos los dos nuevos);
la única línea de test existente editada es `compartidoFunciones.test.js:14`.
Commit: `feat(reportes): reglas puras de exportacion minimizada, motivos y limite de frecuencia` con
`git add app/src/lib/reporteExportacion.js app/tests/unit/reporteExportacion.test.js app/functions/compartido/reporteVentas.js app/functions/compartido/reporteExportacion.js`
y `git commit --only -- app/src/lib/reporteExportacion.js app/tests/unit/reporteExportacion.test.js app/functions/scripts/copiarCompartido.mjs app/functions/compartido app/tests/unit/compartidoFunciones.test.js`.

## Tarea 3: Funciones `reporteVentas` y `reporteExportar` (XLSX propio, auditoría y frecuencia en transacción)

**Archivos**
- Crear `app/functions/src/reportes/xlsx.js`, `app/functions/src/reportes/nucleo.js`,
  `app/functions/src/reportes/reportes.js`.
- Modificar `app/functions/src/index.js` (agregar dos exports; no tocar `registrarVenta`).
- Crear `app/functions/tests/unit/reportes.test.js`, `app/functions/tests/integracion/reportes.test.js` y
  `app/tests/reglas/reportesExportacion.rules.test.js`.

**`xlsx.js`** (solo `node:zlib`):
```js
import { crc32, deflateRawSync } from "node:zlib";
export const TIPO_MIME_XLSX = "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";
export function columna(i)               // 0→"A", 25→"Z", 26→"AA", 701→"ZZ", 702→"AAA"
export function escaparXml(texto)        // quita [\u0000-\u0008\u000B\u000C\u000E-\u001F￾￿] y escapa & < > " '
export function nombreHoja(nombre, usados) // reemplaza [ ] : * ? / \ por espacio, recorta, máx. 31, vacío→"Hoja", repetido→"<base> (2)" (recortando base para no pasar 31); agrega a `usados` (Set)
export function zip(entradas)            // [{ nombre, datos: string|Buffer }] → Buffer
export function libroXlsx(hojas)         // [{ nombre, cabecera, filas }] → Buffer
```
- `zip`: por entrada, `datos = Buffer.from(...)`, `comprimido = deflateRawSync(datos)`, `crc = crc32(datos)`.
  Cabecera local (30 bytes, little-endian): `0x04034b50`, versión 20, flags `0x0800` (UTF-8), método 8, hora 0,
  fecha 33 (1980-01-01), crc, tamaño comprimido, tamaño original, largo del nombre, extra 0; luego nombre y
  datos comprimidos. Directorio central (46 bytes + nombre): `0x02014b50`, versión creadora 20, versión 20,
  flags `0x0800`, método 8, hora 0, fecha 33, crc, tamaños, largo del nombre, extra 0, comentario 0, disco 0,
  atributos internos 0, externos 0, offset de la cabecera local; nombre. Fin (22 bytes): `0x06054b50`, 0, 0,
  n, n, tamaño del directorio, offset del directorio, comentario 0.
- `libroXlsx`: partes `[Content_Types].xml` (Default rels/xml + Override `/xl/workbook.xml` main y
  `/xl/worksheets/sheetN.xml` worksheet), `_rels/.rels` (officeDocument → `xl/workbook.xml`),
  `xl/workbook.xml` (`<sheet name="…" sheetId="N" r:id="rIdN"/>`), `xl/_rels/workbook.xml.rels`
  (`rIdN` → `worksheets/sheetN.xml`) y `xl/worksheets/sheetN.xml` con `<sheetData>`; fila 1 = cabecera.
  Celda número finito: `<c r="B2"><v>16000</v></c>`; string no vacío:
  `<c r="A1" t="inlineStr"><is><t xml:space="preserve">…</t></is></c>`; `null`/`undefined`/`""`: sin celda.
  **Nunca** `<f>`: una cadena que empieza con `=` queda como texto (no se evalúa). Todo XML empieza con
  `<?xml version="1.0" encoding="UTF-8" standalone="yes"?>`.

**`nucleo.js`** (puro; solo imports de `../../compartido/`):
```js
import { capacidadesReporte, MENSAJE_FRECUENCIA, descripcionExportacion, filtroAuditoria } from "../../compartido/reporteExportacion.js";
import { filaDesdePuesto, filaDesdeAnulada } from "../../compartido/reporteVentas.js";
import { idComprador } from "../../compartido/comprador.js";
import { nombreUsuarioSeguro } from "../../compartido/nombreUsuario.js";

export const ESTADO_HTTP = Object.freeze({ no_autorizado: "unauthenticated", sin_permiso: "permission-denied", validacion: "invalid-argument",
  limite_filas: "failed-precondition", limite_tamano: "failed-precondition", sin_datos: "failed-precondition", frecuencia: "resource-exhausted", servicio: "unavailable" });
export const MENSAJES = Object.freeze({
  no_autorizado: "Inicia sesión para ver los reportes.",
  sin_permiso: "No tienes permiso para ver los reportes de esta feria.",
  validacion: "Los filtros del reporte no son válidos.",
  limite_filas: "El reporte supera las 5.000 filas. Acota el rango de fechas.",
  limite_tamano: "El archivo supera los 5 MB. Acota el rango de fechas.",
  sin_datos: "No hay ventas en el rango elegido.",
  frecuencia: MENSAJE_FRECUENCIA,
  servicio: "El servicio de reportes no está disponible. Intenta de nuevo en unos minutos.",
});
export class ErrorReporte extends Error { /* name "ErrorReporte", propiedad `codigo` (NUNCA `code`), mensaje por defecto MENSAJES[codigo] */ }
export function verificarSesion(request, { exigirAppCheck })  // { uid, email, segundoFactor }
export function verificarMfa(sesion, perfil, exigirMfa)
export function verificarAcceso(perfil, feria, feriaId)       // capacidades
export function errorDeValidacion(errores)                   // ErrorReporte("validacion", primer mensaje)
export function filasDeSnapshots({ puestos, puestosExtra, anuladas, compradores }) // compradores: Map id→datos
export function documentoAuditoria({ perfil, uid, email, feriaId, feria, solicitud, filas, archivo, marca })
export function aHttpsError(error, HttpsError)
```
- `verificarSesion`: sin `request.auth.uid` string no vacío → `no_autorizado`; `exigirAppCheck && !request.app`
  → `ErrorReporte("no_autorizado", "La aplicación no pudo verificarse. Recarga la página.")`. Devuelve
  `segundoFactor: Boolean(auth.token?.firebase?.sign_in_second_factor)`.
- `verificarMfa`: `exigirMfa && perfil?.rol !== "alcalde" && !sesion.segundoFactor` →
  `ErrorReporte("no_autorizado", "Se requiere verificación en dos pasos para ver los reportes.")`.
- `verificarAcceso`: perfil o feria no objeto → `sin_permiso`; `c = capacidadesReporte(perfil)`; `!c.puedeVer` →
  `sin_permiso`; municipio igual que `verificarPerfil` de la venta (`app/functions/src/venta/nucleo.js:146-151`):
  `mf = municipioId ?? tenantId ?? ""` de la feria; pasa si `mf === ""`, rol devs, o el perfil tiene ese
  `municipioId`/`tenantId`; si no → `sin_permiso`. Devuelve `c`.
- `filasDeSnapshots`: cada elemento `{ id, datos }`; puestos con `coleccion: "puestos"`, extras con
  `"puestos_extra"`, comprador `compradores.get(idComprador(coleccion, id)) ?? null`; anuladas con
  `filaDesdeAnulada`; descarta `null`.
- `documentoAuditoria` → `{ tipo: "reporte_exportado", descripcion: descripcionExportacion(solicitud),
  usuarioEmail: email, usuarioNombre: nombreUsuarioSeguro(perfil?.nombre, email), usuarioUid: uid,
  timestamp: marca, detalles: { feriaId, ...(typeof feria?.nombre === "string" ? { feriaNombre: feria.nombre } : {}),
  filas, archivo, operacion: "reporte_exportado", filtro: filtroAuditoria(solicitud) } }`.
- `aHttpsError`: `ErrorReporte` con código conocido → `new HttpsError(ESTADO_HTTP[c], message, { codigo: c })`;
  cualquier otro → `new HttpsError("unavailable", MENSAJES.servicio, { codigo: "servicio" })`.

**`reportes.js`** (sin imports de Firebase):
```js
export function crearReporteVentas({ db, HttpsError, log, opciones })
export function crearReporteExportar({ db, FieldValue, HttpsError, log, opciones, ahora = () => Date.now(),
  limites = { filas: LIMITE_FILAS, bytes: LIMITE_BYTES } })
```
Lectura de datos común (fuera de transacción; no bloquea la venta): `Promise.all` de
`ferias/{f}/puestos where estado == "vendido"`, `ferias/{f}/puestos_extra where estado == "vendido"`,
`ferias/{f}/ventas_anuladas` y `ferias/{f}/compradores` → `filasDeSnapshots`.

`reporteVentas(request)`: 1) `sesion = verificarSesion(request, opciones())`; 2) `validarFiltrosReporte(request?.data)`
o `errorDeValidacion`; 3) `[perfilSnap, feriaSnap] = await db.getAll(db.doc("usuarios/"+uid), db.doc("ferias/"+feriaId))`;
4) `capacidades = verificarAcceso(perfil, feria, feriaId)`; `verificarMfa(sesion, perfil, opciones().exigirMfa)`;
5) filas → `armarReporte(filas, filtros)`; 6) `log.info("reporte_consultado", { feriaId, uid, ventas })`;
7) `return { ok: true, feria: { id: feriaId, nombre: typeof feria.nombre === "string" ? feria.nombre : feriaId }, ...reporte, capacidades }`.

`reporteExportar(request)`: 1) sesión; 2) `validarSolicitudExportacion` o `errorDeValidacion`; 3) perfil y feria;
`verificarAcceso`; `verificarMfa`; `autorizarExportacion` → si no, `ErrorReporte("sin_permiso", mensaje)`;
4) filas → `filtradas = filtrarFilas(filas, solicitud)`; vacío → `sin_datos`; 5) `tipo === "detalle"`:
`filtradas.length > limites.filas` → `limite_filas`; `hojas = [hojaDetalle(filtradas, { conContacto })]`;
resumen: `hojas = hojasResumen(armarReporte(filas, solicitud), { feriaNombre })`; 6) `contenido = formato === "csv" ?
Buffer.from(csvDeHojas(hojas), "utf8") : libroXlsx(hojas)`; `contenido.length > limites.bytes` → `limite_tamano`;
7) `archivo = nombreArchivoReporte(solicitud)`; 8) `db.runTransaction(async (tx) => { previo = await tx.get(db.doc("limites_exportacion/"+uid));
f = evaluarFrecuencia(previo.exists ? previo.data() : null, ahora()); if (!f.permitido) throw new ErrorReporte("frecuencia");
tx.set(limiteRef, { marcas: f.marcas, actualizado: FieldValue.serverTimestamp() }); tx.set(db.collection("historial").doc(),
documentoAuditoria({ …, filas: filtradas.length, marca: FieldValue.serverTimestamp() })) }, { maxAttempts: 5 })`;
9) `log.info("reporte_exportado", { feriaId, uid, tipo, formato, conContacto, filas })`; 10) `return { ok: true,
archivo, tipoMime: formato === "csv" ? "text/csv;charset=utf-8" : TIPO_MIME_XLSX, contenidoBase64:
contenido.toString("base64"), filas: filtradas.length, bytes: contenido.length }`.
Errores (ambas): `ErrorReporte` → `log.warn("reporte_rechazado", { codigo, feriaId, uid })`; otro →
`log.error("reporte_error", { feriaId, uid, tipo: error?.name ?? "desconocido", codigoFirestore: error?.code ?? null })`;
`throw aHttpsError(error, HttpsError)`. Nunca se registra el cuerpo ni el mensaje.

**`index.js`** — agregar, tras `registrarVenta`, sin cambiar lo existente:
```js
import { crearReporteVentas, crearReporteExportar } from "./reportes/reportes.js";
// Reportes: MFA por defecto para todos menos el alcalde (no tiene segundo factor y solo recibe agregados).
const REPORTES_EXIGIR_MFA = defineBoolean("REPORTES_EXIGIR_MFA", { default: true, description: "Exigir segundo factor para ver y exportar reportes" });
const opcionesReportes = () => ({ exigirMfa: REPORTES_EXIGIR_MFA.value() !== false, exigirAppCheck: !enEmulador });
const manejarReporte = crearReporteVentas({ db: getFirestore(), HttpsError, log: logger, opciones: opcionesReportes });
const manejarExportacion = crearReporteExportar({ db: getFirestore(), FieldValue, HttpsError, log: logger, opciones: opcionesReportes });
export const reporteVentas = onCall(
  { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 60, memory: "512MiB", maxInstances: 5 },
  (request) => manejarReporte(request),
);
export const reporteExportar = onCall(
  { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 60, memory: "512MiB", maxInstances: 3 },
  (request) => manejarExportacion(request),
);
```

**Test unitario (completo)** — `app/functions/tests/unit/reportes.test.js`:

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { inflateRawSync, crc32 } from "node:zlib";
import { columna, escaparXml, nombreHoja, zip, libroXlsx } from "../../src/reportes/xlsx.js";
import {
  ESTADO_HTTP, MENSAJES, ErrorReporte, verificarSesion, verificarMfa, verificarAcceso, filasDeSnapshots, aHttpsError,
} from "../../src/reportes/nucleo.js";
import { CODIGOS_REPORTE } from "../../compartido/reporteExportacion.js";

function leerZip(buf) {
  const fin = buf.length - 22;
  expect(buf.readUInt32LE(fin)).toBe(0x06054b50);
  const total = buf.readUInt16LE(fin + 10);
  let p = buf.readUInt32LE(fin + 16);
  const archivos = {};
  for (let i = 0; i < total; i++) {
    expect(buf.readUInt32LE(p)).toBe(0x02014b50);
    expect(buf.readUInt16LE(p + 8) & 0x0800).toBe(0x0800);
    const metodo = buf.readUInt16LE(p + 10);
    const crc = buf.readUInt32LE(p + 16);
    const comprimido = buf.readUInt32LE(p + 20);
    const largoNombre = buf.readUInt16LE(p + 28);
    const largoExtra = buf.readUInt16LE(p + 30);
    const largoComentario = buf.readUInt16LE(p + 32);
    const local = buf.readUInt32LE(p + 42);
    const nombre = buf.toString("utf8", p + 46, p + 46 + largoNombre);
    expect(buf.readUInt32LE(local)).toBe(0x04034b50);
    const inicio = local + 30 + buf.readUInt16LE(local + 26) + buf.readUInt16LE(local + 28);
    const datos = buf.subarray(inicio, inicio + comprimido);
    const plano = metodo === 8 ? inflateRawSync(datos) : datos;
    expect(crc32(plano) >>> 0).toBe(crc);
    archivos[nombre] = plano.toString("utf8");
    p += 46 + largoNombre + largoExtra + largoComentario;
  }
  return archivos;
}
const codigoDe = (fn) => { try { fn(); return "ok"; } catch (e) { return e.codigo ?? `sin-codigo:${e.message}`; } };

describe("xlsx", () => {
  it("columnas como en Excel", () => {
    expect([0, 25, 26, 701, 702].map(columna)).toEqual(["A", "Z", "AA", "ZZ", "AAA"]);
  });
  it("escapa XML y quita caracteres de control", () => {
    expect(escaparXml("<b>&\"'\u0007ñ")).toBe("&lt;b&gt;&amp;&quot;&apos;ñ");
  });
  it("nombres de hoja válidos, máximo 31 y sin repetir", () => {
    const usados = new Set();
    expect(nombreHoja("a/b:c", usados)).toBe("a b c");
    expect(nombreHoja("x".repeat(40), usados)).toHaveLength(31);
    expect(nombreHoja("Sector", usados)).toBe("Sector");
    expect(nombreHoja("Sector", usados)).toBe("Sector (2)");
    expect(nombreHoja("[]", usados)).toBe("Hoja");
  });
  it("zip: dos entradas con CRC y nombres UTF-8", () => {
    const archivos = leerZip(zip([{ nombre: "a.txt", datos: "hola" }, { nombre: "carpeta/ñ.xml", datos: Buffer.from("<x/>") }]));
    expect(archivos).toEqual({ "a.txt": "hola", "carpeta/ñ.xml": "<x/>" });
  });
  it("libro: partes OOXML, celdas tipadas y fórmulas como texto", () => {
    const libro = libroXlsx([
      { nombre: "Totales", cabecera: ["Indicador", "Valor"], filas: [["Monto total", 16000], ["Nota", null]] },
      { nombre: "Detalle", cabecera: ["Nombre"], filas: [["=HYPERLINK(\"http://x\")"], ["<b>&"]] },
    ]);
    expect(libro.subarray(0, 2).toString()).toBe("PK");
    const a = leerZip(libro);
    expect(Object.keys(a).sort()).toEqual(["[Content_Types].xml", "_rels/.rels", "xl/_rels/workbook.xml.rels", "xl/workbook.xml", "xl/worksheets/sheet1.xml", "xl/worksheets/sheet2.xml"]);
    expect(a["xl/workbook.xml"]).toContain('<sheet name="Totales" sheetId="1" r:id="rId1"/>');
    expect(a["xl/workbook.xml"]).toContain('<sheet name="Detalle" sheetId="2" r:id="rId2"/>');
    expect(a["[Content_Types].xml"]).toContain('PartName="/xl/worksheets/sheet2.xml"');
    expect(a["xl/worksheets/sheet1.xml"]).toContain('<c r="A1" t="inlineStr"><is><t xml:space="preserve">Indicador</t></is></c>');
    expect(a["xl/worksheets/sheet1.xml"]).toContain('<c r="B2"><v>16000</v></c>');
    expect(a["xl/worksheets/sheet1.xml"]).not.toContain('r="B3"');
    expect(a["xl/worksheets/sheet2.xml"]).toContain("=HYPERLINK(&quot;http://x&quot;)");
    expect(a["xl/worksheets/sheet2.xml"]).toContain("&lt;b&gt;&amp;");
    expect(a["xl/worksheets/sheet2.xml"]).not.toContain("<f>");
  });
});

describe("núcleo de reportes", () => {
  const peticion = ({ uid = "admin", mfa = true, app = true } = {}) => ({
    auth: { uid, token: { email: `${uid}@prueba.invalid`, firebase: mfa ? { sign_in_second_factor: "phone" } : {} } },
    app: app ? { appId: "x" } : undefined,
  });
  it("los códigos del servidor son los del contrato del panel", () => {
    expect(Object.keys(ESTADO_HTTP).sort()).toEqual([...CODIGOS_REPORTE].sort());
    for (const c of CODIGOS_REPORTE) expect(MENSAJES[c]).toBeTruthy();
    expect(new ErrorReporte("frecuencia").code).toBeUndefined();
  });
  it("sesión y App Check", () => {
    expect(codigoDe(() => verificarSesion({}, { exigirAppCheck: false }))).toBe("no_autorizado");
    expect(codigoDe(() => verificarSesion(peticion({ app: false }), { exigirAppCheck: true }))).toBe("no_autorizado");
    expect(verificarSesion(peticion(), { exigirAppCheck: true })).toEqual({ uid: "admin", email: "admin@prueba.invalid", segundoFactor: true });
  });
  it("MFA para todos menos el alcalde", () => {
    const sin = verificarSesion(peticion({ mfa: false }), { exigirAppCheck: false });
    expect(codigoDe(() => verificarMfa(sin, { rol: "admin" }, true))).toBe("no_autorizado");
    expect(codigoDe(() => verificarMfa(sin, { rol: "alcalde" }, true))).toBe("ok");
    expect(codigoDe(() => verificarMfa(sin, { rol: "admin" }, false))).toBe("ok");
  });
  it("acceso por permiso y municipio", () => {
    const feria = { nombre: "F", municipioId: "graneros" };
    expect(verificarAcceso({ rol: "admin", permisos: ["ventas"], municipioId: "graneros" }, feria, "f1")).toMatchObject({ puedeVer: true });
    expect(verificarAcceso({ rol: "devs" }, feria, "f1")).toMatchObject({ puedeVer: true, puedeExportarContacto: false });
    expect(verificarAcceso({ rol: "alcalde", tenantId: "graneros" }, feria, "f1")).toMatchObject({ puedeExportarDetalle: false });
    expect(codigoDe(() => verificarAcceso({ rol: "admin", permisos: ["ventas"], municipioId: "rancagua" }, feria, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarAcceso({ rol: "admin", permisos: [] }, { nombre: "F" }, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarAcceso({ rol: "vendedor", feriasAsignadas: ["f1"] }, { nombre: "F" }, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarAcceso({ rol: "admin", permisos: ["ventas"] }, null, "f1"))).toBe("sin_permiso");
  });
  it("filasDeSnapshots une el comprador por su id", () => {
    const venta = { cupoFecha: "2026-11-02", giro: "Bazar", montoVenta: 5000, nombrePersona: "Ana" };
    const filas = filasDeSnapshots({
      puestos: [{ id: "molino_1", datos: { numero: 1, sector: "S", estado: "vendido", venta } }, { id: "molino_2", datos: { estado: "disponible" } }],
      puestosExtra: [{ id: "molino_21", datos: { numero: 21, sector: "S", estado: "vendido", venta } }],
      anuladas: [{ id: "puestos_molino_3_1", datos: { coleccion: "puestos", puestoId: "molino_3", numero: 3, sector: "S", venta } }],
      compradores: new Map([["puestos_molino_1", { telefono: "+56 9 0000 0000" }]]),
    });
    expect(filas.map((f) => [f.puestoId, f.origen, f.esExtra])).toEqual([["molino_1", "puesto", false], ["molino_21", "puesto", true], ["molino_3", "anulada", false]]);
    expect(filas[0].contacto.telefono).toBe("+56 9 0000 0000");
  });
  it("aHttpsError: código del contrato o «servicio» sin el mensaje interno", () => {
    class H extends Error { constructor(c, m, d) { super(m); this.code = c; this.details = d; } }
    const e = aHttpsError(new ErrorReporte("frecuencia"), H);
    expect([e.code, e.message, e.details]).toEqual(["resource-exhausted", MENSAJES.frecuencia, { codigo: "frecuencia" }]);
    const s = aHttpsError(new Error("detalle interno con datos"), H);
    expect([s.code, s.message, s.details]).toEqual(["unavailable", MENSAJES.servicio, { codigo: "servicio" }]);
  });
  it("index.js exporta las dos funciones con App Check y MFA por parámetro", () => {
    const indice = readFileSync(new URL("../../src/index.js", import.meta.url), "utf8");
    expect(indice).toContain("export const reporteVentas = onCall(");
    expect(indice).toContain("export const reporteExportar = onCall(");
    expect(indice).toContain('defineBoolean("REPORTES_EXIGIR_MFA"');
    expect(indice.match(/enforceAppCheck: !enEmulador/g)).toHaveLength(3);
  });
});
```

**Test de integración (completo)** — `app/functions/tests/integracion/reportes.test.js`:

```js
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, limpiarFirestore, sembrar, leer, contar, peticion, codigoDe } from "./entorno.js";
import { crearReporteVentas, crearReporteExportar } from "../../src/reportes/reportes.js";
import { MENSAJE_FRECUENCIA } from "../../compartido/reporteExportacion.js";

const PII = ["Persona Sintética", "12.345.678-5", "123456785", "+56 9 1234 5678", "persona@prueba.invalid"];
const VENTA = (extra = {}) => ({
  cupoFecha: "2026-11-02", fechaVenta: "2026-11-02T13:00:00.000Z", giro: "Bazar", tipoProcedencia: "Comuna",
  usuarioVenta: "Vendedora Uno", vendedorUid: "vend", nombrePersona: "Persona Sintética", rutParcial: "12.345.***-5", pagado: false, ...extra,
});
const usuario = (rol, extra = {}) => ({ rol, activo: true, municipioId: "graneros", nombre: `Usuario ${rol}`, ...extra });
const SEMILLA = {
  "ferias/f1": { nombre: "Feria sintética", activa: true, municipioId: "graneros" },
  "usuarios/dev": usuario("devs", { municipioId: "otro" }),
  "usuarios/adminVentas": usuario("admin", { permisos: ["ventas"] }),
  "usuarios/adminContacto": usuario("admin", { permisos: ["ventas", "exportar_contacto"] }),
  "usuarios/adminSinPermisos": usuario("admin", { permisos: [] }),
  "usuarios/adminOtro": usuario("admin", { permisos: ["ventas"], municipioId: "rancagua" }),
  "usuarios/alcalde": usuario("alcalde"),
  "usuarios/vend": usuario("vendedor", { feriasAsignadas: ["f1"] }),
  "ferias/f1/puestos/molino_1": { numero: 1, sector: "Sector Molino", estado: "vendido", venta: VENTA({ pagado: true, montoVenta: 5000 }) },
  "ferias/f1/puestos/molino_2": { numero: 2, sector: "Sector Molino", estado: "vendido", venta: VENTA({ montoVenta: 7000, cupoFecha: "2026-11-03" }) },
  "ferias/f1/puestos/molino_3": { numero: 3, sector: "Sector Molino", estado: "disponible" },
  "ferias/f1/puestos_extra/tranque_21": { numero: 21, sector: "Sector Tranque", estado: "vendido", esExtra: true, venta: VENTA({ pagado: true, montoVenta: 4000 }) },
  "ferias/f1/ventas_anuladas/puestos_molino_4_123456": {
    coleccion: "puestos", puestoId: "molino_4", numero: 4, sector: "Sector Molino", venta: VENTA({ montoVenta: 6000 }),
    autorizacionId: "123456", anuladaPor: "dev", anuladaEn: new Date("2026-11-02T15:00:00Z"),
  },
  "ferias/f1/compradores/puestos_molino_1": { rut: "12.345.678-5", rutId: "123456785", telefono: "+56 9 1234 5678", email: "persona@prueba.invalid" },
};
const FILTROS = { feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30" };
const EXP = (extra = {}) => ({ ...FILTROS, formato: "csv", tipo: "resumen", conContacto: false, ...extra });
const deps = (registros) => ({
  db, FieldValue, HttpsError, opciones: () => ({ exigirMfa: true, exigirAppCheck: true }),
  log: { info: (...a) => registros.push(a), warn: (...a) => registros.push(a), error: (...a) => registros.push(a) },
});
const historial = async () => (await db.collection("historial").get()).docs.map((d) => d.data());
const decodificar = (r) => Buffer.from(r.contenidoBase64, "base64");

describe("reporteVentas (emulador)", () => {
  let registros;
  beforeEach(async () => { registros = []; await limpiarFirestore(); await sembrar(SEMILLA); });

  it("admin con permiso ventas: totales, grupos, capacidades y nada de PII", async () => {
    const r = await crearReporteVentas(deps(registros))(peticion({ uid: "adminVentas", data: FILTROS }));
    expect(r.feria).toEqual({ id: "f1", nombre: "Feria sintética" });
    expect(r.totales).toEqual({ ventas: 3, pagadas: 2, pendientes: 1, anuladas: 1, excluidas: 0, sinMonto: 0, monto: 16000, montoPagado: 9000, montoPendiente: 7000, montoAnulado: 6000 });
    expect(r.grupos.sector.map((g) => [g.clave, g.monto, g.anuladas])).toEqual([["Sector Molino", 12000, 1], ["Sector Tranque", 4000, 0]]);
    expect(r.grupos.estadoPago.map((g) => g.etiqueta)).toEqual(["Pagado", "Pendiente", "Anulado"]);
    expect(r.capacidades).toEqual({ puedeVer: true, puedeExportar: true, puedeExportarDetalle: true, puedeExportarContacto: false });
    const texto = JSON.stringify(r) + JSON.stringify(registros);
    for (const pii of [...PII, "12.345.***-5"]) expect(texto).not.toContain(pii);
    expect(await contar("historial")).toBe(0);
  });

  it("el alcalde ve el agregado sin segundo factor y no puede exportar detalle", async () => {
    const r = await crearReporteVentas(deps(registros))(peticion({ uid: "alcalde", mfa: false, data: FILTROS }));
    expect(r.totales.anuladas).toBe(1);
    expect(r.capacidades).toEqual({ puedeVer: true, puedeExportar: true, puedeExportarDetalle: false, puedeExportarContacto: false });
  });

  it("rechazos: sin MFA, vendedor, otro municipio, sin permisos y filtros inválidos", async () => {
    const f = crearReporteVentas(deps(registros));
    expect(await codigoDe(f(peticion({ uid: "adminVentas", mfa: false, data: FILTROS })))).toBe("no_autorizado");
    expect(await codigoDe(f(peticion({ uid: "vend", data: FILTROS })))).toBe("sin_permiso");
    expect(await codigoDe(f(peticion({ uid: "adminOtro", data: FILTROS })))).toBe("sin_permiso");
    expect(await codigoDe(f(peticion({ uid: "adminSinPermisos", data: FILTROS })))).toBe("sin_permiso");
    expect(await codigoDe(f(peticion({ uid: "adminVentas", data: { ...FILTROS, desde: "2026-12-01" } })))).toBe("validacion");
    expect(await codigoDe(f(peticion({ uid: "dev", app: false, data: FILTROS })))).toBe("no_autorizado");
  });
});

describe("reporteExportar (emulador)", () => {
  let registros;
  beforeEach(async () => { registros = []; await limpiarFirestore(); await sembrar(SEMILLA); });
  const exportar = (extra = {}) => crearReporteExportar({ ...deps(registros), ...extra });

  it("alcalde: resumen CSV sin PII, auditado en historial y con marca de frecuencia", async () => {
    const r = await exportar()(peticion({ uid: "alcalde", mfa: false, data: EXP() }));
    expect(r).toMatchObject({ ok: true, archivo: "reporte-resumen_f1_2026-11-01_2026-11-30.csv", tipoMime: "text/csv;charset=utf-8", filas: 4 });
    const csv = decodificar(r).toString("utf8");
    expect(csv.startsWith("﻿Totales\nIndicador,Valor\nFeria,Feria sintética")).toBe(true);
    expect(csv).toContain("Monto total,16000");
    for (const pii of [...PII, "12.345.***-5"]) expect(csv).not.toContain(pii);
    const [h] = await historial();
    expect(h).toMatchObject({
      tipo: "reporte_exportado", usuarioUid: "alcalde", usuarioEmail: "alcalde@prueba.invalid",
      descripcion: "Reporte de ventas exportado: resumen CSV del 2026-11-01 al 2026-11-30, sin datos de contacto",
      detalles: { feriaId: "f1", feriaNombre: "Feria sintética", filas: 4, archivo: r.archivo, operacion: "reporte_exportado", filtro: "resumen|csv|2026-11-01|2026-11-30|sin_contacto" },
    });
    expect((await leer("limites_exportacion/alcalde")).marcas).toHaveLength(1);
  });

  it("alcalde no exporta detalle: sin archivo, sin auditoría y sin marca", async () => {
    expect(await codigoDe(exportar()(peticion({ uid: "alcalde", mfa: false, data: EXP({ tipo: "detalle" }) })))).toBe("sin_permiso");
    expect(await contar("historial")).toBe(0);
    expect(await leer("limites_exportacion/alcalde")).toBeNull();
  });

  it("admin ventas: detalle XLSX con RUT parcial y sin contacto", async () => {
    const r = await exportar()(peticion({ uid: "adminVentas", data: EXP({ tipo: "detalle", formato: "xlsx" }) }));
    expect(r.archivo).toBe("reporte-detalle_f1_2026-11-01_2026-11-30.xlsx");
    expect(r.tipoMime).toBe("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet");
    const bytes = decodificar(r);
    expect(bytes.subarray(0, 2).toString()).toBe("PK");
    expect(r.bytes).toBe(bytes.length);
    expect(r.filas).toBe(4);
  });

  it("contacto: admin sin exportar_contacto → sin_permiso; sin motivo → validacion", async () => {
    const pedir = EXP({ tipo: "detalle", conContacto: true, motivo: "fiscalizacion" });
    expect(await codigoDe(exportar()(peticion({ uid: "adminVentas", data: pedir })))).toBe("sin_permiso");
    expect(await codigoDe(exportar()(peticion({ uid: "adminContacto", data: EXP({ tipo: "detalle", conContacto: true }) })))).toBe("validacion");
    expect(await contar("historial")).toBe(0);
  });

  it("contacto con permiso y motivo: trae nombre, teléfono y correo; RUT parcial; auditoría y logs sin PII", async () => {
    const r = await exportar()(peticion({ uid: "adminContacto", data: EXP({ tipo: "detalle", conContacto: true, motivo: "fiscalizacion" }) }));
    const csv = decodificar(r).toString("utf8");
    expect(csv).toContain("Persona Sintética");
    expect(csv).toContain("+56 9 1234 5678");
    expect(csv).toContain("persona@prueba.invalid");
    expect(csv).toContain("12.345.***-5");
    expect(csv).not.toContain("12.345.678-5");
    const [h] = await historial();
    expect(h.descripcion).toContain("(motivo: Fiscalización o control municipal)");
    expect(h.detalles.filtro).toBe("detalle|csv|2026-11-01|2026-11-30|contacto:fiscalizacion");
    const texto = JSON.stringify(h) + JSON.stringify(registros);
    for (const pii of PII) expect(texto).not.toContain(pii);
  });

  it("frecuencia: la sexta exportación en 10 minutos se rechaza", async () => {
    const f = exportar();
    for (let i = 0; i < 5; i++) await f(peticion({ uid: "adminVentas", data: EXP() }));
    let error;
    try { await f(peticion({ uid: "adminVentas", data: EXP() })); } catch (e) { error = e; }
    expect(error.details.codigo).toBe("frecuencia");
    expect(error.message).toBe(MENSAJE_FRECUENCIA);
    expect(await contar("historial")).toBe(5);
  });

  it("límites de filas y de bytes, y rango sin ventas: sin archivo ni auditoría", async () => {
    expect(await codigoDe(exportar({ limites: { filas: 2, bytes: 5242880 } })(peticion({ uid: "adminVentas", data: EXP({ tipo: "detalle" }) })))).toBe("limite_filas");
    expect(await codigoDe(exportar({ limites: { filas: 5000, bytes: 10 } })(peticion({ uid: "adminVentas", data: EXP() })))).toBe("limite_tamano");
    expect(await codigoDe(exportar()(peticion({ uid: "adminVentas", data: EXP({ desde: "2027-01-01", hasta: "2027-01-31" }) })))).toBe("sin_datos");
    expect(await contar("historial")).toBe(0);
    expect(await leer("limites_exportacion/adminVentas")).toBeNull();
  });
});
```
(Nota: `filas: 4` = 3 ventas + 1 anulada dentro del rango.)

**Test de reglas (caracterización: debe pasar sin tocar reglas)** — `app/tests/reglas/reportesExportacion.rules.test.js`:

```js
// La colección de frecuencia y la auditoría `reporte_exportado` las escribe solo la función (Admin SDK).
import { describe, it, beforeAll, afterAll } from "vitest";
import { addDoc, collection, doc, getDoc, setDoc, serverTimestamp } from "firebase/firestore";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { crearEntorno } from "../helpers/cierre.js";

let e;
const registro = (uid, tipo) => ({
  tipo, descripcion: "Exportación", usuarioEmail: `${uid}@prueba.invalid`, usuarioNombre: "Nombre",
  timestamp: serverTimestamp(), detalles: { filas: 1, filtro: "resumen|csv|2026-11-01|2026-11-30|sin_contacto" },
});

describe("reportes: lo que escribe la función no lo escribe el navegador", () => {
  beforeAll(async () => { e = await crearEntorno("reportes-exportacion"); });
  afterAll(async () => { await e.env.cleanup(); });

  it("nadie lee ni escribe limites_exportacion desde el cliente", async () => {
    await e.limpiar();
    await e.sembrar({ "limites_exportacion/admin": { marcas: [1] } });
    for (const uid of ["dev", "admin", "alcalde", "vend"]) {
      await assertFails(getDoc(doc(e.db(uid), "limites_exportacion", "admin")));
      await assertFails(setDoc(doc(e.db(uid), "limites_exportacion", uid), { marcas: [] }));
    }
  });

  it("ningún rol deja en la bitácora un reporte_exportado (el mismo registro con otro tipo sí pasa)", async () => {
    await e.limpiar();
    await assertSucceeds(addDoc(collection(e.db("admin"), "historial"), registro("admin", "historial_exportado")));
    for (const uid of ["dev", "admin", "alcalde"]) {
      await assertFails(addDoc(collection(e.db(uid), "historial"), registro(uid, "reporte_exportado")));
    }
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 3 --rojo 'cd app/functions && npx vitest run tests/unit/reportes.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 3 'cd app/functions && npx vitest run tests/unit && cd .. && bash /tmp/claude-1000/vp-reportes-exportacion/emu-exec.sh firestore "cd functions && npx vitest run tests/integracion/reportes.test.js --no-file-parallelism" && bash /tmp/claude-1000/vp-reportes-exportacion/emu-exec.sh firestore "npx vitest run tests/reglas/reportesExportacion.rules.test.js"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 3 'cd app/functions && node --input-type=module -e "import { libroXlsx } from \"./src/reportes/xlsx.js\"; import { writeFileSync } from \"node:fs\"; writeFileSync(\"/tmp/claude-1000/vp-reportes-exportacion/prueba.xlsx\", libroXlsx([{ nombre: \"Totales\", cabecera: [\"A\",\"B\"], filas: [[\"x\", 1]] }]))" && python3 -c "import zipfile,sys; z=zipfile.ZipFile(sys.argv[1]); assert z.testzip() is None; print(sorted(z.namelist()))" /tmp/claude-1000/vp-reportes-exportacion/prueba.xlsx'
```
Salida esperada: rojo por módulos inexistentes; verde con todos los unitarios de funciones (incluido
`nucleo.test.js` de la venta), los 10 de integración de reportes y los 2 de reglas; Python lista las 5 partes
del libro y `testzip()` devuelve `None`.

**Aceptación**: cero dependencias nuevas; `registrarVenta` intacto; `firestore.rules` sin cambios; ningún
`ErrorReporte` lleva `code`; ningún log ni documento de `historial` contiene PII.
Commit: `feat(funciones): reporteVentas y reporteExportar con XLSX propio, auditoria y limite de frecuencia`
(`git add` de los 6 archivos nuevos; `git commit --only --` esos 6 + `app/functions/src/index.js`).

## Tarea 4: Cliente de funciones generalizado y servicio de reportes del panel

**Archivos**: modificar `app/src/lib/ventaServidorCliente.js`; crear `app/src/lib/funcionesActivas.js`,
`app/src/lib/reportesCliente.js` y `app/tests/unit/reportesCliente.test.js`.

**`ventaServidorCliente.js`** queda exactamente así (los literales que fijan `ventaServidorPanel.test.js` y
`appCheckEnterprise.test.js` se conservan):
```js
// Cliente único de las Cloud Functions callable (ADR-001 punto 4): App Check, región y emulador en un solo lugar.
import { getFunctions, httpsCallable, connectFunctionsEmulator } from "firebase/functions";
import * as baseFirebase from "./firebase.js";
import { REGION_FUNCIONES, MENSAJE_SIN_APP_CHECK } from "./ventaServidor.js";

let instancia = null;
let llamable = null;
const llamables = new Map();

function instanciaFunciones() {
  if (instancia) return instancia;
  const usarEmuladores = import.meta.env.PUBLIC_USAR_EMULADORES === "true";
  // Fuera de emuladores las funciones exigen App Check: el panel lo inicializa recién aquí.
  if (!usarEmuladores && !baseFirebase.obtenerAppCheck()) throw new Error(MENSAJE_SIN_APP_CHECK);
  const funciones = getFunctions(baseFirebase.default, REGION_FUNCIONES);
  if (usarEmuladores) {
    const host = window.location.hostname === "localhost" ? "127.0.0.1" : window.location.hostname;
    connectFunctionsEmulator(funciones, host, Number(import.meta.env.PUBLIC_EMULADOR_FUNCTIONS_PORT || 5155));
  }
  instancia = funciones;
  return instancia;
}

export async function llamarFuncion(nombre, datos, { timeout = 30000 } = {}) {
  const clave = `${nombre}:${timeout}`;
  if (!llamables.has(clave)) llamables.set(clave, httpsCallable(instanciaFunciones(), nombre, { timeout }));
  const { data } = await llamables.get(clave)(datos);
  return data;
}

export async function registrarVentaServidor(solicitud) {
  if (!llamable) {
    const funciones = instanciaFunciones();
    llamable = httpsCallable(funciones, "registrarVenta", { timeout: 30000 });
  }
  const { data } = await llamable(solicitud);
  return data;
}
```
**`funcionesActivas.js`**:
```js
// Bandera de build de ADR-001: sin PUBLIC_FUNCIONES_ACTIVAS=true las pantallas que dependen de funciones se muestran deshabilitadas.
export const MENSAJE_FUNCIONES_INACTIVAS = "Disponible al activar el plan Blaze";
export function funcionesActivas(valor) { return valor === "true"; }
```
(Si al construir ya existe `app/src/lib/funcionesActivas.js` creado por otro slug con este mismo contrato, no lo
reescribas: úsalo y anótalo en el commit. Si existe con otro contrato, para y repórtalo.)

**`reportesCliente.js`**:
```js
import { llamarFuncion } from "./ventaServidorCliente.js";
export const MENSAJE_ERROR_REPORTE = "No se pudo cargar el reporte. Intenta de nuevo.";
export const MENSAJE_ERROR_EXPORTACION = "No se pudo exportar el reporte. Intenta de nuevo.";
export function pedirReporte(filtros) { return llamarFuncion("reporteVentas", filtros, { timeout: 60000 }); }
export function exportarReporte(solicitud) { return llamarFuncion("reporteExportar", solicitud, { timeout: 60000 }); }
/** Decodifica el base64 del servidor y lo descarga con un Blob (sin escribir en el DOM más que el enlace temporal). */
export function descargarArchivo({ archivo, tipoMime, contenidoBase64 }, { documento = globalThis.document, url = globalThis.URL } = {}) {
  const binario = atob(contenidoBase64);
  const bytes = Uint8Array.from(binario, (c) => c.charCodeAt(0));
  const enlace = documento.createElement("a");
  const href = url.createObjectURL(new Blob([bytes], { type: tipoMime }));
  enlace.href = href;
  enlace.download = archivo;
  enlace.click();
  url.revokeObjectURL(href);
}
export const servicioReportes = Object.freeze({ pedirReporte, exportarReporte, descargarArchivo });
```

**Test (completo)** — `app/tests/unit/reportesCliente.test.js`:
```js
import { describe, it, expect, vi } from "vitest";
import { readFileSync } from "node:fs";

const llamarFuncion = vi.fn(async (nombre, datos) => ({ nombre, datos }));
vi.mock("../../src/lib/ventaServidorCliente.js", () => ({ llamarFuncion: (...a) => llamarFuncion(...a) }));
const { pedirReporte, exportarReporte, descargarArchivo, servicioReportes } = await import("../../src/lib/reportesCliente.js");
const { funcionesActivas, MENSAJE_FUNCIONES_INACTIVAS } = await import("../../src/lib/funcionesActivas.js");

describe("servicio de reportes del panel", () => {
  it("llama a las funciones por nombre con 60 s de espera", async () => {
    await pedirReporte({ feriaId: "f1" });
    await exportarReporte({ feriaId: "f1", formato: "csv" });
    expect(llamarFuncion.mock.calls).toEqual([
      ["reporteVentas", { feriaId: "f1" }, { timeout: 60000 }],
      ["reporteExportar", { feriaId: "f1", formato: "csv" }, { timeout: 60000 }],
    ]);
    expect(Object.keys(servicioReportes).sort()).toEqual(["descargarArchivo", "exportarReporte", "pedirReporte"]);
  });

  it("descarga el archivo decodificado con su nombre y tipo, y libera la URL", async () => {
    const enlace = { click: vi.fn() };
    const documento = { createElement: vi.fn(() => enlace) };
    let blob;
    const url = { createObjectURL: vi.fn((b) => { blob = b; return "blob:x"; }), revokeObjectURL: vi.fn() };
    descargarArchivo({ archivo: "reporte.csv", tipoMime: "text/csv;charset=utf-8", contenidoBase64: Buffer.from("hola ñ").toString("base64") }, { documento, url });
    expect(documento.createElement).toHaveBeenCalledWith("a");
    expect([enlace.href, enlace.download]).toEqual(["blob:x", "reporte.csv"]);
    expect(enlace.click).toHaveBeenCalledTimes(1);
    expect(url.revokeObjectURL).toHaveBeenCalledWith("blob:x");
    expect(blob.type).toBe("text/csv;charset=utf-8");
    expect(Buffer.from(await blob.arrayBuffer()).toString("utf8")).toBe("hola ñ");
  });

  it("la bandera de funciones solo se enciende con el texto exacto true", () => {
    expect([funcionesActivas("true"), funcionesActivas("1"), funcionesActivas(undefined)]).toEqual([true, false, false]);
    expect(MENSAJE_FUNCIONES_INACTIVAS).toBe("Disponible al activar el plan Blaze");
  });

  it("el cliente único conserva la venta y agrega llamarFuncion", () => {
    const cliente = readFileSync(new URL("../../src/lib/ventaServidorCliente.js", import.meta.url), "utf8");
    expect(cliente).toContain("export async function llamarFuncion(nombre, datos, { timeout = 30000 } = {})");
    expect(cliente).toContain("httpsCallable(instanciaFunciones(), nombre, { timeout })");
    expect(cliente).toContain('httpsCallable(funciones, "registrarVenta"');
    expect(cliente.match(/getFunctions\(/g)).toHaveLength(1);
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 4 --rojo 'cd app && npx vitest run tests/unit/reportesCliente.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 4 'cd app && npx vitest run tests/unit/reportesCliente.test.js tests/unit/ventaServidorPanel.test.js tests/unit/appCheckEnterprise.test.js && npm run test:unit'
```
**Aceptación**: `ventaServidorPanel.test.js` y `appCheckEnterprise.test.js` siguen verdes sin tocarlos.
Commit: `feat(panel): cliente unico de funciones y servicio de reportes` (`git add` de los 3 archivos nuevos;
`git commit --only --` esos 3 + `app/src/lib/ventaServidorCliente.js`).

## Tarea 5: Pantalla `/reportes/` accesible, enlace desde el Dashboard, Historial y permiso `exportar_contacto`

**Archivos**: crear `app/src/components/Reportes.jsx`, `app/src/pages/reportes.astro`,
`app/tests/unit/reportesPantalla.test.js`; modificar `app/src/components/Dashboard.jsx` (solo el enlace),
`app/src/components/Historial.jsx` (`TIPOS_SOLO_SERVIDOR`, `configTipo`, filtro «Auditoría») y
`app/src/components/GestionUsuarios.jsx` (permiso nuevo).

**`Reportes.jsx`** — contrato:
```js
export function feriaDesdeBusqueda(search)   // new URLSearchParams(search).get("feria") ?? ""
export default function Reportes({
  servicio = servicioReportes,               // de ../lib/reportesCliente.js
  bandera = import.meta.env.PUBLIC_FUNCIONES_ACTIVAS,
  feriaIdInicial = typeof window === "undefined" ? "" : feriaDesdeBusqueda(window.location.search),
  leerFerias = leerFeriasPorDefecto,         // (rol, feriasAsignadas) => Promise<[{ id, nombre }]>
})
```
- `leerFeriasPorDefecto` usa `cargarFeriasSegunRol` (`../lib/ferias.js`) con lectores que hacen
  `await import("firebase/firestore")` y `await import("../lib/firebase.js")` dentro de la función (como
  `Dashboard.jsx` y `GestionFerias.jsx:556-565`), y devuelve `{ id, nombre }` ordenadas con `ordenarFerias`.
  Error al leer → texto «No se pudieron cargar las ferias.» con `role="alert"`.
- `const { rol, feriasAsignadas } = useAuth();` (`../hooks/useAuth.js`).
- Registra Chart.js para barras: `ChartJS.register(CategoryScale, LinearScale, BarElement, BarController, Tooltip, Legend)`;
  usa `Chart` de `react-chartjs-2` con `type="bar"`, `aria-label={etiquetaGraficoReporte(...)}`,
  `fallbackContent={<p>{etiqueta}</p>}`, `options={{ animation: false, responsive: true, maintainAspectRatio: false }}`,
  un solo dataset «Monto total» color `COLORES_SECTOR[0].hex`, dentro de un contenedor con altura fija
  `style={{ height: 320 }}` (sin CLS).
- Estructura y textos exactos:
  - `<main>` con `<h1>Reportes de ventas</h1>`.
  - Sin bandera (`!funcionesActivas(bandera)`): `<p role="status">Disponible al activar el plan Blaze</p>` y el
    formulario con `<fieldset disabled>`; no se llama al servicio.
  - Formulario de filtros (`<form>` con `onSubmit` que previene el envío): `<label>` «Feria» + `<select>` (opción
    vacía «Elige una feria»), «Desde» y «Hasta» (`type="date"`; por defecto `hasta = fechaCupo()` de
    `../lib/cupoDiario.js` y `desde = hasta.slice(0, 8) + "01"`), botón `type="submit"` «Ver reporte».
    Antes de llamar: `validarFiltrosReporte`; cada error se muestra en texto bajo su campo con id propio, el campo
    con `aria-invalid="true"` y `aria-describedby` a ese id (`feriaId` → select; `desde`; `hasta`; `solicitud` →
    párrafo `role="alert"`). Con errores no se llama al servicio.
  - Cargando: `<p role="status">Cargando el reporte…</p>`. Error: `<p role="alert">` con
    `mensajeErrorReporte(error, MENSAJE_ERROR_REPORTE)`.
  - Con reporte: `<h2>` con el nombre de la feria; totales en `<dl>` (Ventas, Pagadas, Pendientes, Anuladas,
    Excluidas (no comercio), Monto total, Monto pagado, Monto pendiente, Monto anulado; montos con `formatoPesos`);
    `<label>` «Agrupar por» + `<select>` con `DIMENSIONES` (cambia la vista sin volver a llamar al servidor);
    botón «Ocultar gráfico» / «Mostrar gráfico» con `aria-pressed` (true cuando el gráfico está visible); el
    gráfico; y **siempre** la `<table>` con `<caption>` `` `Ventas por ${texto.toLowerCase()}` `` y cabeceras
    `<th scope="col">`: `[texto, "Ventas", "Pagadas", "Pendientes", "Anuladas", "Monto total", "Monto pagado", "Monto pendiente"]`,
    filas con `g.etiqueta` en `<th scope="row">` y montos con `formatoPesos`.
  - Exportación (solo si `capacidades.puedeExportar`): `<fieldset>` con `<legend>Exportar</legend>`; radios
    «Resumen» y, solo con `puedeExportarDetalle`, «Detalle (una fila por venta)»; radios «CSV» y «Excel (XLSX)»;
    solo con `puedeExportarContacto`: checkbox «Incluir datos de contacto (nombre, teléfono y correo)» (deshabilitado
    salvo con «Detalle» elegido) y, marcado, `<label>` «Motivo» + `<select>` con opción vacía «Elige un motivo» y
    `MOTIVOS_EXPORTACION_CONTACTO`; texto fijo «La exportación queda registrada en el Historial con tu nombre, la
    fecha y lo exportado.»; botón «Exportar». Antes de llamar: `validarSolicitudExportacion` (errores en texto
    junto a su control, mismo patrón). Éxito: `servicio.descargarArchivo(respuesta)` y
    `<p role="status">` `` `Archivo ${archivo} descargado (${filas} filas).` ``. Error: `role="alert"` con
    `mensajeErrorReporte(error, MENSAJE_ERROR_EXPORTACION)`.
- Accesibilidad y estilo: controles con `<label htmlFor>`; botones e inputs de al menos 24×24 (`min-h-[44px]` en
  botones); foco visible (`focus-visible:ring-2`); bordes de campos `border-slate-500` (≥ 3:1); textos con las
  mismas clases que `Historial.jsx` (`text-slate-900`, `text-slate-700`); el estado de pago siempre en texto.
  `tests/unit/paletaGuarda.test.js` debe seguir verde.

**`reportes.astro`**:
```astro
---
import "../styles/global.css";
import Layout from "../layouts/Layout.astro";
import AuthGuard from "../components/AuthGuard.jsx";
import Reportes from "../components/Reportes.jsx";
---

<Layout title="Reportes - Venta de Puestos" description="Reportes de ventas de las ferias">{
  <AuthGuard client:load>
    <Reportes client:load />
  </AuthGuard>
}</Layout>
```

**`Dashboard.jsx`** — insertar justo después del bloque «Ver Ventas» (`Dashboard.jsx:2540-2560`), mismas
clases que ese botón:
```jsx
{(rol === "devs" || rol === "admin" || rol === "alcalde") && feriaIdActual && (
  <a
    href={`/reportes/?feria=${encodeURIComponent(feriaIdActual)}`}
    className={`w-full flex items-center gap-4 px-5 py-4 rounded-xl text-indigo-600 hover:bg-indigo-50 transition-all text-base ${sidebarCollapsed ? "lg:justify-center lg:px-4" : ""}`}
    title="Reportes"
  >
    <svg aria-hidden="true" className="w-7 h-7 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
    </svg>
    <span className={sidebarCollapsed ? "lg:hidden" : ""}>Reportes</span>
  </a>
)}
```
**`Historial.jsx`**: agregar `export const TIPOS_SOLO_SERVIDOR = { reporte_exportado: { icon: "RP", color:
"text-emerald-700", bgColor: "bg-emerald-100", label: "Reporte exportado" } };` (comentario: los escribe solo
una función con Admin SDK; la regla no los admite del cliente, por eso no van en `tipoConfig`), cambiar
`configTipo` a `return tipoConfig[tipo] || TIPOS_SOLO_SERVIDOR[tipo] || TIPO_POR_DEFECTO;` y el filtro
`auditoria` a `tipos: ["historial_exportado", "reporte_exportado"]`. `tipoConfig` **no** cambia.

**`GestionUsuarios.jsx`**: agregar al final de `PERMISOS_DISPONIBLES`
`{ id: "exportar_contacto", label: "Exportar contacto", descripcion: "Exportar nombre, teléfono y correo de compradores en los reportes (con motivo y registro en el Historial)" }`
y en `permisosInfo` `exportar_contacto: { label: "Contacto", icon: "M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z", color: "red" },`.

**Test (completo)** — `app/tests/unit/reportesPantalla.test.js`:
```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import picomatch from "picomatch";
import { render, cleanup, screen, fireEvent, within } from "@testing-library/react";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;
const auth = { rol: "admin", feriasAsignadas: [] };
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => auth }));
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null } }));
vi.mock("../../src/lib/reportesCliente.js", async () => {
  const real = await vi.importActual("../../src/lib/reportesCliente.js");
  return { ...real, servicioReportes: {} };
});
vi.mock("react-chartjs-2", () => ({ Chart: (p) => React.createElement("canvas", { role: "img", "aria-label": p["aria-label"] }) }));

const { default: Reportes, feriaDesdeBusqueda } = await import("../../src/components/Reportes.jsx");
const { configTipo, tipoConfig, filtros } = await import("../../src/components/Historial.jsx");
const { MENSAJES_FILTROS } = await import("../../src/lib/reporteVentas.js");
const { MENSAJES_EXPORTACION } = await import("../../src/lib/reporteExportacion.js");

afterEach(cleanup);

const GRUPO = (clave, extra = {}) => ({ clave, etiqueta: clave, ventas: 2, pagadas: 1, pendientes: 1, anuladas: 0, monto: 10000, montoPagado: 5000, montoPendiente: 5000, montoAnulado: 0, ...extra });
const REPORTE = (capacidades = {}) => ({
  ok: true, feria: { id: "f1", nombre: "Feria sintética" }, filtros: { feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30" },
  totales: { ventas: 2, pagadas: 1, pendientes: 1, anuladas: 1, excluidas: 0, sinMonto: 0, monto: 10000, montoPagado: 5000, montoPendiente: 5000, montoAnulado: 5000 },
  grupos: {
    sector: [GRUPO("Sector Molino")], dia: [GRUPO("2026-11-02")], procedencia: [GRUPO("Comuna")], categoria: [GRUPO("Bazar")],
    vendedor: [GRUPO("Vendedora Uno")], estadoPago: [GRUPO("pagado", { etiqueta: "Pagado" }), GRUPO("anulado", { etiqueta: "Anulado", ventas: 0 })],
  },
  capacidades: { puedeVer: true, puedeExportar: true, puedeExportarDetalle: true, puedeExportarContacto: true, ...capacidades },
});
const RESPUESTA = { ok: true, archivo: "reporte-detalle_f1_2026-11-01_2026-11-30.xlsx", tipoMime: "x", contenidoBase64: "YQ==", filas: 2, bytes: 1 };
const nuevoServicio = (reporte = REPORTE()) => ({
  pedirReporte: vi.fn(async () => reporte), exportarReporte: vi.fn(async () => RESPUESTA), descargarArchivo: vi.fn(),
});
const leerFerias = vi.fn(async () => [{ id: "f1", nombre: "Feria sintética" }]);
const montar = (props = {}) => render(React.createElement(Reportes, { bandera: "true", feriaIdInicial: "f1", leerFerias, ...props }));
const fechas = (desde, hasta) => {
  fireEvent.change(screen.getByLabelText("Desde"), { target: { value: desde } });
  fireEvent.change(screen.getByLabelText("Hasta"), { target: { value: hasta } });
};
async function cargar(servicio) {
  montar({ servicio });
  await screen.findByRole("option", { name: "Feria sintética" });
  fechas("2026-11-01", "2026-11-30");
  fireEvent.click(screen.getByRole("button", { name: "Ver reporte" }));
  await screen.findByRole("table");
}

describe("pantalla de reportes", () => {
  it("lee la feria de la URL", () => {
    expect(feriaDesdeBusqueda("?feria=f1&x=1")).toBe("f1");
    expect(feriaDesdeBusqueda("")).toBe("");
  });

  it("sin la bandera de funciones queda deshabilitada y no llama al servidor", async () => {
    const servicio = nuevoServicio();
    montar({ servicio, bandera: undefined });
    expect(await screen.findByText("Disponible al activar el plan Blaze")).toBeTruthy();
    expect(screen.getByRole("button", { name: "Ver reporte" }).closest("fieldset").disabled).toBe(true);
    expect(servicio.pedirReporte).not.toHaveBeenCalled();
  });

  it("pide el reporte con los filtros y muestra tabla, gráfico con texto alternativo y totales", async () => {
    const servicio = nuevoServicio();
    await cargar(servicio);
    expect(servicio.pedirReporte).toHaveBeenCalledWith({ feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30" });
    const tabla = screen.getByRole("table");
    expect(within(tabla).getByText("Ventas por sector")).toBeTruthy();
    expect(within(tabla).getByRole("rowheader", { name: "Sector Molino" })).toBeTruthy();
    expect(within(tabla).getAllByText("$10.000").length).toBeGreaterThan(0);
    expect(screen.getByRole("img").getAttribute("aria-label")).toContain("Ventas por sector");
    expect(screen.getByText("Feria sintética", { selector: "h2" })).toBeTruthy();
  });

  it("agrupar por estado de pago muestra el estado en texto; el gráfico se oculta y la tabla queda", async () => {
    await cargar(nuevoServicio());
    fireEvent.change(screen.getByLabelText("Agrupar por"), { target: { value: "estadoPago" } });
    expect(screen.getByText("Ventas por estado de pago")).toBeTruthy();
    expect(screen.getByRole("rowheader", { name: "Anulado" })).toBeTruthy();
    const alternar = screen.getByRole("button", { name: "Ocultar gráfico" });
    expect(alternar.getAttribute("aria-pressed")).toBe("true");
    fireEvent.click(alternar);
    expect(screen.queryByRole("img")).toBeNull();
    expect(screen.getByRole("table")).toBeTruthy();
    expect(screen.getByRole("button", { name: "Mostrar gráfico" }).getAttribute("aria-pressed")).toBe("false");
  });

  it("fechas invertidas: error en texto ligado al campo y sin llamada", async () => {
    const servicio = nuevoServicio();
    montar({ servicio });
    await screen.findByRole("option", { name: "Feria sintética" });
    fechas("2026-11-30", "2026-11-01");
    fireEvent.click(screen.getByRole("button", { name: "Ver reporte" }));
    const hasta = screen.getByLabelText("Hasta");
    expect(hasta.getAttribute("aria-invalid")).toBe("true");
    expect(document.getElementById(hasta.getAttribute("aria-describedby")).textContent).toBe(MENSAJES_FILTROS.orden);
    expect(servicio.pedirReporte).not.toHaveBeenCalled();
  });

  it("error del servidor con código del contrato: su mensaje; otro error: mensaje genérico", async () => {
    const servicio = nuevoServicio();
    servicio.pedirReporte.mockRejectedValueOnce({ details: { codigo: "sin_permiso" }, message: "No tienes permiso para ver los reportes de esta feria." });
    montar({ servicio });
    await screen.findByRole("option", { name: "Feria sintética" });
    fireEvent.click(screen.getByRole("button", { name: "Ver reporte" }));
    expect((await screen.findByRole("alert")).textContent).toBe("No tienes permiso para ver los reportes de esta feria.");
    servicio.pedirReporte.mockRejectedValueOnce(new Error("interno"));
    fireEvent.click(screen.getByRole("button", { name: "Ver reporte" }));
    expect(await screen.findByText("No se pudo cargar el reporte. Intenta de nuevo.")).toBeTruthy();
  });

  it("contacto: exige motivo y envía la solicitud exacta; descarga y confirma en texto", async () => {
    const servicio = nuevoServicio();
    await cargar(servicio);
    fireEvent.click(screen.getByLabelText("Detalle (una fila por venta)"));
    fireEvent.click(screen.getByLabelText("Excel (XLSX)"));
    fireEvent.click(screen.getByLabelText("Incluir datos de contacto (nombre, teléfono y correo)"));
    fireEvent.click(screen.getByRole("button", { name: "Exportar" }));
    expect(screen.getByText(MENSAJES_EXPORTACION.motivo)).toBeTruthy();
    expect(servicio.exportarReporte).not.toHaveBeenCalled();
    fireEvent.change(screen.getByLabelText("Motivo"), { target: { value: "fiscalizacion" } });
    fireEvent.click(screen.getByRole("button", { name: "Exportar" }));
    expect(await screen.findByText("Archivo reporte-detalle_f1_2026-11-01_2026-11-30.xlsx descargado (2 filas).")).toBeTruthy();
    expect(servicio.exportarReporte).toHaveBeenCalledWith({ feriaId: "f1", desde: "2026-11-01", hasta: "2026-11-30", formato: "xlsx", tipo: "detalle", conContacto: true, motivo: "fiscalizacion" });
    expect(servicio.descargarArchivo).toHaveBeenCalledWith(RESPUESTA);
    expect(screen.getByText("La exportación queda registrada en el Historial con tu nombre, la fecha y lo exportado.")).toBeTruthy();
  });

  it("capacidades del alcalde: solo resumen, sin contacto", async () => {
    await cargar(nuevoServicio(REPORTE({ puedeExportarDetalle: false, puedeExportarContacto: false })));
    expect(screen.getByLabelText("Resumen")).toBeTruthy();
    expect(screen.queryByLabelText("Detalle (una fila por venta)")).toBeNull();
    expect(screen.queryByLabelText("Incluir datos de contacto (nombre, teléfono y correo)")).toBeNull();
  });

  it("sin capacidad de exportar no aparece la sección", async () => {
    await cargar(nuevoServicio(REPORTE({ puedeExportar: false, puedeExportarDetalle: false, puedeExportarContacto: false })));
    expect(screen.queryByRole("group", { name: "Exportar" })).toBeNull();
  });

  it("sin violaciones de axe con el reporte cargado", async () => {
    await cargar(nuevoServicio());
    expect(await violaciones(document.body)).toEqual([]);
  });
});

describe("integración con el resto del panel", () => {
  it("el Dashboard enlaza a la pantalla de reportes de su feria", () => {
    const dashboard = readFileSync(new URL("../../src/components/Dashboard.jsx", import.meta.url), "utf8");
    expect(dashboard).toContain("href={`/reportes/?feria=${encodeURIComponent(feriaIdActual)}`}");
  });
  it("la página existe y la cubre la misma CSP del panel (con la región de las funciones)", () => {
    const pagina = readFileSync(new URL("../../src/pages/reportes.astro", import.meta.url), "utf8");
    expect(pagina).toContain("<Reportes client:load />");
    const config = JSON.parse(readFileSync(new URL("../../firebase.json", import.meta.url), "utf8"));
    const csp = config.hosting.headers.filter((b) => picomatch.isMatch("/reportes/", b.source))
      .flatMap((b) => b.headers).filter((h) => h.key === "Content-Security-Policy").pop().value;
    expect(csp).toContain("https://southamerica-west1-ferias-graneros.cloudfunctions.net");
    expect(csp).toContain("frame-ancestors 'none'");
  });
  it("Historial muestra reporte_exportado sin agregarlo al catálogo que admite la regla", () => {
    expect(tipoConfig.reporte_exportado).toBeUndefined();
    expect(configTipo("reporte_exportado").label).toBe("Reporte exportado");
    expect(filtros.find((f) => f.id === "auditoria").tipos).toEqual(["historial_exportado", "reporte_exportado"]);
  });
  it("Gestión de Usuarios ofrece el permiso exportar_contacto", () => {
    const usuarios = readFileSync(new URL("../../src/components/GestionUsuarios.jsx", import.meta.url), "utf8");
    expect(usuarios).toContain('id: "exportar_contacto"');
    expect(usuarios).toContain("exportar_contacto: { label: \"Contacto\"");
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 5 --rojo 'cd app && npx vitest run tests/unit/reportesPantalla.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion 5 'cd app && npx vitest run tests/unit/reportesPantalla.test.js tests/unit/historialCatalogo.test.js tests/unit/historialTipos.test.js tests/unit/historialPantalla.test.js tests/unit/paletaGuarda.test.js tests/unit/cabecerasCsp.test.js && npm run test:unit && npm run build'
```
Salida esperada: verde; `npm run build` genera `dist/reportes/index.html`.

**Aceptación**: tabla siempre visible; gráfico alternable con `aria-pressed`; estado de pago en texto; errores en
texto ligados al campo; axe sin violaciones; `historialCatalogo.test.js` intacto y verde; `paletaGuarda.test.js`
verde. Revisión en navegador (chrome-devtools/playwright, emulador o build con la bandera): capturas escritorio y
móvil, claro y oscuro, recorrido completo por teclado; si algo falla en contraste o foco, corrígelo en esta tarea.
Commit: `feat(panel): pantalla de reportes accesible con exportacion por servidor` (`git add` de los 3 nuevos;
`git commit --only --` esos 3 + `Dashboard.jsx`, `Historial.jsx`, `GestionUsuarios.jsx`).

## Tarea 6: Verificación final

Sin código nuevo. Comandos:
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion final 'cd app && npm run test:unit && node functions/scripts/copiarCompartido.mjs --verificar && cd functions && npx vitest run tests/unit'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion final 'bash /tmp/claude-1000/vp-reportes-exportacion/emu-exec.sh auth,firestore,functions "npm --prefix functions run test:integracion"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion final 'D=/tmp/claude-1000/vp-reportes-exportacion; bash $D/emu-exec.sh firestore "npx vitest run tests/reglas --no-file-parallelism" > $D/reglas-final.txt 2>&1; grep -oE "FAIL +tests/reglas/[^>]+> .*" $D/reglas-final.txt | sort -u > $D/fallos-final.txt; comm -13 $D/fallos-base.txt $D/fallos-final.txt | tee $D/fallos-nuevos.txt; test ! -s $D/fallos-nuevos.txt'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion final 'cd app && npm run build'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reportes-exportacion final 'git diff --stat $(git merge-base HEAD feature/claude-venta-servidor-20261106) -- app/firestore.rules app/package.json app/package-lock.json app/functions/package.json app/functions/package-lock.json app/firebase.json | tee /dev/stderr | (! grep -q .)'
```
Salida esperada: unitarios de app y funciones sin fallos nuevos; integración de funciones (venta + reportes) verde;
ningún fallo nuevo de reglas respecto de `fallos-base.txt`; build OK; los escáneres salen con 0 (salida 1 = hallazgo
alto: se corrige en la tarea que lo introdujo y se vuelve a correr); el último comando confirma que reglas,
manifiestos, lockfiles y `firebase.json` no cambiaron.

**Aceptación**: todo lo anterior registrado en `verificacion.txt`; `git status` limpio salvo artefactos ignorados.

## Fuera de alcance

- Cambiar `app/firestore.rules`, `app/firebase.json`, manifiestos o lockfiles; agregar dependencias.
- Quitar o rehacer el CSV/PDF actual del Dashboard (`exportarCSV`, `exportarPDF`) y su `exportVentas.js`;
  deduplicar `esExcluido` del Dashboard con `esVentaExcluida` (queda como deuda: hoy son copias idénticas).
- Endurecer la lectura de PII del alcalde en `puestos` (el `nombrePersona` sigue en la `venta`; rediseño aparte).
- Aplicar los permisos finos del admin al resto de las pantallas; solo los reportes los exigen.
- Desplegar funciones o activar Blaze; agregar `reporteVentas`/`reporteExportar` al workflow de CI más allá de lo
  que ya despliega `deploy --only functions`.
- Reportes de inscripciones, del Historial o multi-feria en un solo archivo; programación de reportes por correo.
- Corregir fallos de la línea base que existan antes de la Tarea 1.

PLAN_LISTO
