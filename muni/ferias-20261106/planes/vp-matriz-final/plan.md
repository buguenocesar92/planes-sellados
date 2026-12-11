# Plan: Matriz de precios oficial nov. 2026 (3 categorías, Molino Sur impar / Norte par) cargable desde el panel

Slug: `vp-matriz-final` · Repo: `muni-graneros/venta-puestos` · Base: rama de integración
`feature/minimax-integracion-origin-main-2026-11-05` (HEAD `9201592`, worktree de lectura
`/home/cesar/Dev/muni/.worktrees/vp-budget-fix-20261106`). Fuente de los montos: imagen
`/home/cesar/Dev/WhatsApp Image 2026-11-06 at 21.52.03.jpeg` (transcrita en la Tarea 1).

## Instrucciones al constructor (obligatorias)

- **Worktree** (en adelante `WT`): `/home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106`, rama
  `feature/claude-matriz-final-20261106` creada desde la integración. Si no existe:
  `git -C /home/cesar/Dev/muni/venta-puestos worktree add -b feature/claude-matriz-final-20261106 /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106 feature/minimax-integracion-origin-main-2026-11-05`
  y luego `npm ci` en `$WT/app` y en `$WT/seed`. Antes de tocar: `/home/cesar/Dev/scripts/sesion tomar $WT "vp-matriz-final"`.
  Comprueba con `git -C $WT rev-parse --show-toplevel` que estás en el worktree y no en el checkout principal.
- **Cada verificación** se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-matriz-final <N|final> [--rojo] '<cmd>'`
  (`--rojo` en la corrida que debe fallar antes de implementar). En los comandos usa rutas absolutas.
- **Commits**: uno por tarea, `git -C $WT commit --only -- <rutas>`; con archivos nuevos, antes
  `git -C $WT add -- <rutas exactas>`. Mensajes en español, convencionales, **sin atribución a IA** ni `Co-Authored-By`.
- **No se agregan dependencias.** Si alguna hiciera falta: versión exacta con `npm view <paquete> version`.
- **Emulador** (solo Tarea 1 paso 0 y Tarea 5): el 8380 lo ocupa un contenedor ajeno. Script propio, sin editar el original:
  ```bash
  D=/tmp/claude-1000/vp-matriz-final; mkdir -p $D
  sed -e 's#/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106#/home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106#g' \
      -e 's#/tmp/claude-1000/vp-venta-servidor#/tmp/claude-1000/vp-matriz-final#g' \
      /tmp/claude-1000/vp-venta-servidor/emu-exec.sh > $D/emu-exec.sh
  ```
  (usa `flock /tmp/claude-1000/emulador-ferias.lock` y una config temporal fuera del repo).
- **Prohibido**: tocar `~/.claude/skills/**`, `app/firestore.rules`, `firebase.test.json`, `app/src/hooks/useFirestore.js`,
  `app/src/lib/precioDinamicoFeria.js` (el resolver NO cambia), `seed/importar-csv.mjs`. Ninguna función nueva (ADR-001 no aplica).
- Mensajes de UI con el **texto exacto** de este plan. Sin PII en logs.

## Diagnóstico

Rutas relativas a `WT` (verificadas en la base).

1. **Datos viejos y con dos columnas iguales.** `seed/fixtures/matrizPreciosOficial.mjs:50-64` trae montos de otra
   versión (113.000/130.000…) y `:71-76` escribe el MISMO `residente` para "Residentes Compañía" y "Residentes Graneros".
   La imagen nueva tiene tres columnas distintas (p. ej. 74.000 / 111.000 / 148.000). El nombre de la columna en la
   imagen es «Residentes **La** Compañía» (`:18` dice "Residentes Compañía", lectura errónea del encabezado justificado).
2. **Sectores inventados que no existen en la feria real.** `:37-44` define sectores "MOLINO SUR" (706), "MOLINO NORTE"
   (1000), "MOLINO" (1)… La feria real tiene **un solo** "Sector Molino" de 1..1000 y "Sector Tranque" de 233
   (`seed/importar-csv.mjs:43-44`, `app/src/lib/sectores.js:7` `NOMBRE_SECTOR_MOLINO`, grilla por defecto
   Molino 1000 + Tranque 233). El validador de configuración exige que el sector de cada regla esté en
   `feria.sectores` (`app/src/lib/configuracionFeria.js:152-154`): la matriz actual **no carga** sobre la feria real.
3. **Convención Sur = impar / Norte = par: verificada.** El sistema heredado codifica estas mismas filas como
   `Sector Molino` con `paridad: "impar"` (1–157, 159–297, 299–567, 569) y `"par"` (2–224, 226–380, 382–706, 708–1000)
   en `seed/importar-csv.mjs:58-65`; `app/src/lib/sectores.js:25-40` (`esSectorMolino`) y `app/src/lib/paridad.js:54-67`
   (`sectorTieneParidad`) tratan el Molino como numeración plana con lados par/impar. Todos los bordes de la imagen
   cumplen la regla (Sur empieza y termina en impar, Norte en par). Consecuencia: **los "huecos" no existen**:
   158, 298 y 568 son pares → Molino Norte (2–224, 226–380, 382–706); 225, 381 y 707 son impares → Molino Sur
   (159–297, 299–567, 569–final). Con paridad, 1..1000 queda cubierto sin solapes. (El heredado tenía un error: Sur
   "569–569" en vez de "569 al final"; la imagen nueva lo corrige.)
4. **"al final".** El resolver ya acepta `hasta: null` como abierto (`precioDinamicoFeria.js:104-115`), pero la
   instrucción es "final = total de puestos del sector": se resuelve **al cargar** con `sector.totalPuestos`.
5. **«No aplica».** El resolver distingue `precio: null` con regla (`aplica:false`, `:256-258`) de "sin regla"
   (`:249`); `precioValido` acepta `null` (`:278-285`); `configuracionFeria.js:172` también. Nunca 0.
6. **Paridad en validadores.** `validarReglasPrecios` (`precioDinamicoFeria.js:322-335`, `mismaParidad` `:327`) y
   `seSolapan` (`configuracionFeria.js:196-215`, `:198`) no marcan solape entre una regla `impar` y una `par`: la matriz
   con paridad valida sin prioridades extra.
7. **Editor y versionado.** `app/src/components/MatrizPrecios.jsx:43-50` (botón "+ Regla"), `:145-147` (contador),
   `:171` (estado de validación). `app/src/components/GestionFerias.jsx:695-707` abre la edición proyectando
   `precios`+`preciosRubros` con `reglasParaMatriz` y deja `preciosRubros: []`; `:813-821` valida antes de guardar;
   `:855-884` guarda con `actualizarFeriaConTarifa` y registra `tarifa_modificada`; `:1088-1110` handlers de reglas;
   `:2296-2311` props de `MatrizPrecios`. `app/src/hooks/useFirestore.js:1199-1221`: si cambia la tarifa sube
   `tarifaVersion` y escribe `ferias/{id}/tarifas/{version}` inmutable con `antes`/`despues`/`por`/`en` → la versión
   anterior queda conservada para rollback. **El guardado de la matriz no pasa por función en la base** (no hay
   `app/functions`: `git merge-base --is-ancestor feature/claude-venta-servidor-20261106 HEAD` → 1), así que la acción
   nueva solo llena el editor y el guardado sigue por el camino versionado existente.
8. **Cargador CLI** `seed/lib/cargaMatrizOficial.mjs:83-89,97-100` exige que la feria tenga exactamente los sectores
   inventados, y `:111-117` **sobrescribe** `rubros` y `tiposProcedencia` (en la feria real borraría "Otra Comuna",
   que llevan las inscripciones públicas, y `ventaForm.js:71` rechazaría esas ventas).
9. **Consumidores del fixture**: `seed/seed.mjs:35,281`, `seed/tests/matrizPreciosOficial.test.mjs`,
   `seed/tests/demoMatrizProcedenciasParidad.test.mjs:19-27`, `seed/tests/cargaMatrizOficial.test.mjs:5,19,69-86`,
   `seed/cargar-matriz-oficial.mjs`. Prueba de app con montos viejos: `app/tests/unit/matrizPreciosOficialCompleta.test.js:14-28`.
   `app/tests/unit/precioIntegracionMatriz.test.js` usa su propia feria y no se toca.
10. **Equivalencias.** No hay código de equivalencias procedencia→categoría en la base (el slug
    `vp-equivalencia-procedencia` se construye sobre `feature/claude-venta-servidor-20261106`). Queda como paso de
    configuración documentado (Tarea 2 docblock y Tarea 5).
11. **Riesgo observado (fuera de alcance):** `app/src/components/FormularioInscripcion.jsx:233-235` ofrece al público
    `feria.tiposProcedencia`; al agregar las tres categorías a la feria, el formulario público las mostrará.

Decisión de diseño: los datos de la imagen y el armado de reglas viven en un módulo puro de la app
`app/src/lib/matrizOficialNov2026.js` (lo usan el panel, el seed y el cargador CLI; el seed ya importa de `app/src/lib`).
Las filas se describen por **zona** (MOLINO, MOLINO_NO_NUMERADA, TRANQUE, ESTACIONAMIENTOS, AMBULANTES) y se mapean a
los sectores reales de la feria por nombre normalizado; una fila sin sector se **omite y se explica**, nunca se inventa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es una tabla de datos más una función pura que la proyecta sobre los sectores de la feria; el resolver y el guardado versionado existentes no cambian.

## Tarea 1 — Módulo puro `matrizOficialNov2026.js` (datos de la imagen + armado de reglas)

**Paso 0 (antes de cualquier cambio): línea base de reglas.**
```bash
D=/tmp/claude-1000/vp-matriz-final
cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && bash $D/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" > $D/base.log 2>&1; \
sed 's/\x1b\[[0-9;]*m//g' $D/base.log | grep -E '^ ?FAIL ' | sed -E 's/^ ?//' | sort -u > $D/fallos-base.txt; wc -l $D/fallos-base.txt
```
Registrar: `verificar.sh vp-matriz-final 1 'wc -l /tmp/claude-1000/vp-matriz-final/fallos-base.txt'`.

**Archivos**
- `app/src/lib/matrizOficialNov2026.js` (nuevo)
- `app/tests/unit/matrizOficialNov2026.test.js` (nuevo)

**Contrato exacto**
```js
// app/src/lib/matrizOficialNov2026.js
import { normalizarNombreSector } from "./sectores.js";

export const PROCEDENCIA_LA_COMPANIA = "Residentes La Compañía";
export const PROCEDENCIA_GRANEROS = "Residentes Graneros";
export const PROCEDENCIA_PUBLICO = "Público General";
/** Orden = columnas de la imagen; `montos[i]` corresponde a esta lista. */
export const TIPOS_PROCEDENCIA_MATRIZ_OFICIAL = Object.freeze([PROCEDENCIA_LA_COMPANIA, PROCEDENCIA_GRANEROS, PROCEDENCIA_PUBLICO]);
export const FINAL = "final";

/** Nombres de sector aceptados por zona, ya normalizados con `normalizarNombreSector` (sin tildes, minúsculas). */
export const ZONAS_MATRIZ_OFICIAL = Object.freeze({
  MOLINO: Object.freeze(["sector molino", "molino"]),
  MOLINO_NO_NUMERADA: Object.freeze(["molino zona no numerada", "molino - zona no numerada", "molino – zona no numerada", "zona no numerada", "molino no numerado", "molino sin numerar"]),
  TRANQUE: Object.freeze(["sector tranque", "tranque"]),
  ESTACIONAMIENTOS: Object.freeze(["estacionamientos", "estacionamiento"]),
  AMBULANTES: Object.freeze(["ambulantes", "ambulante"]),
});

/**
 * Filas de la imagen del municipio (6-nov-2026). `montos` = [La Compañía, Graneros, Público General];
 * `null` = guion de la imagen (no aplica). Molino Sur = impares y Molino Norte = pares del mismo "Sector Molino".
 * `hasta: FINAL` = total de puestos del sector de la feria al momento de cargar.
 */
export const FILAS_MATRIZ_OFICIAL = Object.freeze([
  { etiqueta: "MOLINO SUR – 1 al 157", zona: "MOLINO", desde: 1, hasta: 157, paridad: "impar", montos: [74000, 111000, 148000] },
  { etiqueta: "MOLINO NORTE – 2 al 224", zona: "MOLINO", desde: 2, hasta: 224, paridad: "par", montos: [74000, 111000, 148000] },
  { etiqueta: "MOLINO SUR – 159 al 297", zona: "MOLINO", desde: 159, hasta: 297, paridad: "impar", montos: [49000, 74000, 99000] },
  { etiqueta: "MOLINO NORTE – 226 al 380", zona: "MOLINO", desde: 226, hasta: 380, paridad: "par", montos: [49000, 74000, 99000] },
  { etiqueta: "MOLINO SUR – 299 al 567", zona: "MOLINO", desde: 299, hasta: 567, paridad: "impar", montos: [41000, 62000, 82000] },
  { etiqueta: "MOLINO NORTE – 382 al 706", zona: "MOLINO", desde: 382, hasta: 706, paridad: "par", montos: [41000, 62000, 82000] },
  { etiqueta: "MOLINO SUR – 569 al final", zona: "MOLINO", desde: 569, hasta: FINAL, paridad: "impar", montos: [37000, 55000, 74000] },
  { etiqueta: "MOLINO NORTE – 708 al final", zona: "MOLINO", desde: 708, hasta: FINAL, paridad: "par", montos: [37000, 55000, 74000] },
  { etiqueta: "MOLINO – Zona no numerada", zona: "MOLINO_NO_NUMERADA", desde: 1, hasta: FINAL, paridad: "todos", montos: [24000, 36000, 48000] },
  { etiqueta: "TRANQUE – 1 al 196", zona: "TRANQUE", desde: 1, hasta: 196, paridad: "todos", montos: [66000, 99000, 132000] },
  { etiqueta: "TRANQUE – 197 al 233", zona: "TRANQUE", desde: 197, hasta: 233, paridad: "todos", montos: [37000, 55000, 74000] },
  { etiqueta: "ESTACIONAMIENTOS", zona: "ESTACIONAMIENTOS", desde: 1, hasta: FINAL, paridad: "todos", montos: [150000, 150000, null] },
  { etiqueta: "AMBULANTES", zona: "AMBULANTES", desde: 1, hasta: FINAL, paridad: "todos", montos: [12000, 12000, 12000] },
].map((fila) => Object.freeze({ ...fila, montos: Object.freeze(fila.montos) })));

/**
 * @param {Array<{nombre:string,totalPuestos:number}>|undefined} sectores  feria.sectores
 * @returns {{ reglas: Array<{sector:string,desde:number,hasta:number,paridad:string,residencia:string,prioridad:0,precio:number|null}>,
 *             omitidas: Array<{etiqueta:string,motivo:string}> }}
 */
export function reglasMatrizOficial(sectores) { /* … */ }

/**
 * Proyección para el editor: NO muta `formData`. Reemplaza `precios` por las reglas oficiales, deja
 * `preciosRubros: []` y agrega al final de `tiposProcedencia` las categorías que falten (conserva las existentes,
 * p. ej. "Local" y "Otra Comuna"). No toca `rubros` ni ningún otro campo.
 * @returns {{ formData: object, reglas: number, omitidas: Array<{etiqueta:string,motivo:string}> }}
 */
export function aplicarMatrizOficial(formData) { /* … */ }
```
Reglas de `reglasMatrizOficial`, por cada fila en orden:
- candidatos = sectores (objeto con `nombre` string) cuyo `normalizarNombreSector(nombre)` está en `ZONAS_MATRIZ_OFICIAL[zona]`.
- 0 candidatos → omitida con motivo exacto `"la feria no tiene ese sector"`; >1 → `"más de un sector corresponde a esa fila"`.
- `hasta` = `sector.totalPuestos` si la fila dice `FINAL`, si no el número de la fila. Si `hasta` no es entero o
  `hasta < desde` → omitida con motivo exacto `` `el sector «${sector.nombre}» tiene ${sector.totalPuestos} puestos` ``.
- Si no: una regla por categoría, `{ sector: sector.nombre, desde, hasta, paridad, residencia: TIPOS[i], prioridad: 0, precio: montos[i] }`.
- `sectores` no arreglo → como lista vacía.

**Test completo** — `app/tests/unit/matrizOficialNov2026.test.js`
```js
// app/tests/unit/matrizOficialNov2026.test.js — slug vp-matriz-final, Tarea 1.
// Montos transcritos a mano de la imagen del municipio (6-nov-2026), independientes del módulo.
import { describe, expect, it } from "vitest";
import {
  FILAS_MATRIZ_OFICIAL,
  PROCEDENCIA_GRANEROS,
  PROCEDENCIA_LA_COMPANIA,
  PROCEDENCIA_PUBLICO,
  TIPOS_PROCEDENCIA_MATRIZ_OFICIAL,
  aplicarMatrizOficial,
  reglasMatrizOficial,
} from "../../src/lib/matrizOficialNov2026.js";
import { validarReglasPrecios } from "../../src/lib/precioDinamicoFeria.js";
import { validarConfiguracionFeria } from "../../src/lib/configuracionFeria.js";

const SECTORES_REALES = [
  { nombre: "Sector Molino", totalPuestos: 1000, paridad: true },
  { nombre: "Molino zona no numerada", totalPuestos: 12 },
  { nombre: "Sector Tranque", totalPuestos: 233 },
  { nombre: "Estacionamientos", totalPuestos: 8 },
  { nombre: "Ambulantes", totalPuestos: 15 },
];

const MONTOS_DE_LA_IMAGEN = [
  ["MOLINO SUR – 1 al 157", 74000, 111000, 148000],
  ["MOLINO NORTE – 2 al 224", 74000, 111000, 148000],
  ["MOLINO SUR – 159 al 297", 49000, 74000, 99000],
  ["MOLINO NORTE – 226 al 380", 49000, 74000, 99000],
  ["MOLINO SUR – 299 al 567", 41000, 62000, 82000],
  ["MOLINO NORTE – 382 al 706", 41000, 62000, 82000],
  ["MOLINO SUR – 569 al final", 37000, 55000, 74000],
  ["MOLINO NORTE – 708 al final", 37000, 55000, 74000],
  ["MOLINO – Zona no numerada", 24000, 36000, 48000],
  ["TRANQUE – 1 al 196", 66000, 99000, 132000],
  ["TRANQUE – 197 al 233", 37000, 55000, 74000],
  ["ESTACIONAMIENTOS", 150000, 150000, null],
  ["AMBULANTES", 12000, 12000, 12000],
];

describe("matriz oficial nov. 2026: datos de la imagen", () => {
  it("tiene las 13 filas con sus tres montos independientes", () => {
    expect(FILAS_MATRIZ_OFICIAL.map((f) => [f.etiqueta, ...f.montos])).toEqual(MONTOS_DE_LA_IMAGEN);
  });

  it("las categorías son las tres columnas de la imagen, en orden", () => {
    expect(TIPOS_PROCEDENCIA_MATRIZ_OFICIAL).toEqual(["Residentes La Compañía", "Residentes Graneros", "Público General"]);
  });

  it("«no aplica» es null, nunca 0, y solo en estacionamientos / público general", () => {
    const montos = FILAS_MATRIZ_OFICIAL.flatMap((f) => f.montos);
    expect(montos).not.toContain(0);
    expect(montos.filter((m) => m === null)).toHaveLength(1);
    expect(FILAS_MATRIZ_OFICIAL.find((f) => f.etiqueta === "ESTACIONAMIENTOS").montos[2]).toBeNull();
  });

  it("Molino Sur son impares y Molino Norte pares; con paridad 1..1000 queda cubierto una sola vez", () => {
    for (const f of FILAS_MATRIZ_OFICIAL.filter((x) => x.etiqueta.startsWith("MOLINO SUR"))) {
      expect(f.paridad, f.etiqueta).toBe("impar");
      expect(f.desde % 2, f.etiqueta).toBe(1);
    }
    for (const f of FILAS_MATRIZ_OFICIAL.filter((x) => x.etiqueta.startsWith("MOLINO NORTE"))) {
      expect(f.paridad, f.etiqueta).toBe("par");
      expect(f.desde % 2, f.etiqueta).toBe(0);
    }
    const molino = reglasMatrizOficial(SECTORES_REALES).reglas
      .filter((r) => r.sector === "Sector Molino" && r.residencia === PROCEDENCIA_PUBLICO);
    for (let n = 1; n <= 1000; n += 1) {
      const lado = n % 2 === 0 ? "par" : "impar";
      expect(molino.filter((r) => r.paridad === lado && n >= r.desde && n <= r.hasta), `puesto ${n}`).toHaveLength(1);
    }
  });
});

describe("reglasMatrizOficial(sectores)", () => {
  it("arma 39 reglas válidas sobre los sectores de la feria real", () => {
    const { reglas, omitidas } = reglasMatrizOficial(SECTORES_REALES);
    expect(omitidas).toEqual([]);
    expect(reglas).toHaveLength(39);
    expect(validarReglasPrecios(reglas)).toEqual({ valido: true, errores: [] });
    expect(validarConfiguracionFeria({
      sectores: SECTORES_REALES,
      tiposProcedencia: [...TIPOS_PROCEDENCIA_MATRIZ_OFICIAL],
      precios: reglas,
    })).toEqual({ valido: true, errores: [] });
  });

  it("«al final» es el total de puestos del sector", () => {
    const { reglas } = reglasMatrizOficial(SECTORES_REALES);
    const hasta = (sector, desde, paridad) => reglas.find((r) => r.sector === sector && r.desde === desde && r.paridad === paridad).hasta;
    expect(hasta("Sector Molino", 569, "impar")).toBe(1000);
    expect(hasta("Sector Molino", 708, "par")).toBe(1000);
    expect(hasta("Molino zona no numerada", 1, "todos")).toBe(12);
    expect(hasta("Estacionamientos", 1, "todos")).toBe(8);
    expect(hasta("Ambulantes", 1, "todos")).toBe(15);
    expect(hasta("Sector Tranque", 197, "todos")).toBe(233);
  });

  it("usa el nombre exacto del sector de la feria, prioridad 0 y una categoría por regla", () => {
    const { reglas } = reglasMatrizOficial(SECTORES_REALES);
    expect(new Set(reglas.map((r) => r.sector))).toEqual(new Set(SECTORES_REALES.map((s) => s.nombre)));
    expect(new Set(reglas.map((r) => r.prioridad))).toEqual(new Set([0]));
    expect(reglas.find((r) => r.sector === "Estacionamientos" && r.residencia === PROCEDENCIA_PUBLICO)).toEqual({
      sector: "Estacionamientos", desde: 1, hasta: 8, paridad: "todos", residencia: PROCEDENCIA_PUBLICO, prioridad: 0, precio: null,
    });
    expect(reglas.find((r) => r.sector === "Sector Molino" && r.desde === 2 && r.residencia === PROCEDENCIA_GRANEROS)).toEqual({
      sector: "Sector Molino", desde: 2, hasta: 224, paridad: "par", residencia: PROCEDENCIA_GRANEROS, prioridad: 0, precio: 111000,
    });
  });

  it("reconoce los nombres sin importar mayúsculas, tildes ni guiones", () => {
    const { reglas, omitidas } = reglasMatrizOficial([
      { nombre: "MOLINO", totalPuestos: 1000 },
      { nombre: "Molino – Zona no numerada", totalPuestos: 3 },
      { nombre: "TRANQUE", totalPuestos: 233 },
      { nombre: "ESTACIONAMIENTOS", totalPuestos: 2 },
      { nombre: "AMBULANTES", totalPuestos: 2 },
    ]);
    expect(omitidas).toEqual([]);
    expect(reglas).toHaveLength(39);
  });

  it("omite y explica las filas sin sector o cuyo «final» no alcanza el inicio", () => {
    const { reglas, omitidas } = reglasMatrizOficial([
      { nombre: "Sector Molino", totalPuestos: 600 },
      { nombre: "Sector Tranque", totalPuestos: 233 },
    ]);
    expect(omitidas).toEqual([
      { etiqueta: "MOLINO NORTE – 708 al final", motivo: "el sector «Sector Molino» tiene 600 puestos" },
      { etiqueta: "MOLINO – Zona no numerada", motivo: "la feria no tiene ese sector" },
      { etiqueta: "ESTACIONAMIENTOS", motivo: "la feria no tiene ese sector" },
      { etiqueta: "AMBULANTES", motivo: "la feria no tiene ese sector" },
    ]);
    expect(reglas).toHaveLength(27);
  });

  it("si dos sectores corresponden a la misma fila no adivina", () => {
    const { omitidas } = reglasMatrizOficial([
      { nombre: "Sector Molino", totalPuestos: 1000 },
      { nombre: "Molino", totalPuestos: 10 },
    ]);
    expect(omitidas.filter((o) => /^MOLINO (SUR|NORTE)/.test(o.etiqueta)).map((o) => o.motivo))
      .toEqual(Array(8).fill("más de un sector corresponde a esa fila"));
  });

  it("sin sectores no arma reglas y explica todas las filas", () => {
    expect(reglasMatrizOficial(undefined)).toEqual({
      reglas: [],
      omitidas: FILAS_MATRIZ_OFICIAL.map((f) => ({ etiqueta: f.etiqueta, motivo: "la feria no tiene ese sector" })),
    });
  });
});

describe("aplicarMatrizOficial(formData)", () => {
  it("reemplaza reglas, vacía preciosRubros y agrega categorías sin quitar las existentes ni mutar", () => {
    const antes = {
      nombre: "Feria Navideña",
      sectores: SECTORES_REALES,
      tiposProcedencia: ["Local", "Otra Comuna"],
      rubros: ["Bazar"],
      precios: [{ sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 }],
      preciosRubros: [{ sector: "Sector Molino", rubro: "Bazar", precios: { Local: 3000 } }],
    };
    const copia = structuredClone(antes);
    const { formData, reglas, omitidas } = aplicarMatrizOficial(antes);
    expect(antes).toEqual(copia);
    expect(reglas).toBe(39);
    expect(omitidas).toEqual([]);
    expect(formData.precios).toEqual(reglasMatrizOficial(SECTORES_REALES).reglas);
    expect(formData.preciosRubros).toEqual([]);
    expect(formData.tiposProcedencia).toEqual(["Local", "Otra Comuna", PROCEDENCIA_LA_COMPANIA, PROCEDENCIA_GRANEROS, PROCEDENCIA_PUBLICO]);
    expect(formData.rubros).toEqual(["Bazar"]);
    expect(formData.nombre).toBe("Feria Navideña");
    expect(formData.sectores).toBe(antes.sectores);
  });

  it("no duplica una categoría que ya existe", () => {
    const { formData } = aplicarMatrizOficial({ sectores: SECTORES_REALES, tiposProcedencia: [PROCEDENCIA_PUBLICO] });
    expect(formData.tiposProcedencia).toEqual([PROCEDENCIA_PUBLICO, PROCEDENCIA_LA_COMPANIA, PROCEDENCIA_GRANEROS]);
  });
});
```

**Verificación**
- Rojo: `verificar.sh vp-matriz-final 1 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && npx vitest run tests/unit/matrizOficialNov2026.test.js'` → falla (módulo inexistente).
- Verde: mismo comando sin `--rojo` → todos los casos pasan.

**Criterios de aceptación**: módulo puro sin Firebase; ningún `0` como «no aplica»; 39 reglas válidas por ambos
validadores; omisiones con los motivos exactos. Commit: `feat(precios): matriz oficial nov. 2026 como módulo puro con tres categorías y paridad Sur/Norte`.

## Tarea 2 — Fixture del seed, cargador CLI y prueba de precios COMPLETA

**Archivos**
- `seed/fixtures/matrizPreciosOficial.mjs` (reescribir)
- `seed/lib/cargaMatrizOficial.mjs` (`prepararCarga`)
- `seed/tests/matrizPreciosOficial.test.mjs` (reescribir), `seed/tests/demoMatrizProcedenciasParidad.test.mjs` (primer `it`),
  `seed/tests/cargaMatrizOficial.test.mjs` (agregar un `it`)
- `app/tests/unit/matrizPreciosOficialCompleta.test.js` (reescribir)

**Fixture** (contenido exigido; los comentarios pueden ampliarse):
```js
/**
 * Feria de demostración con la matriz de precios oficial del municipio (imagen del 6-nov-2026).
 * Los montos y el armado de reglas viven en app/src/lib/matrizOficialNov2026.js (el panel usa el mismo módulo).
 *
 * Convención verificada: "MOLINO SUR" = puestos impares y "MOLINO NORTE" = puestos pares del único
 * "Sector Molino" 1..1000 (seed/importar-csv.mjs:58-65, app/src/lib/sectores.js). Por eso 158/298/568 (pares) y
 * 225/381/707 (impares) NO son huecos: pertenecen al otro lado. "al final" = totalPuestos del sector.
 * Las cantidades de "Molino zona no numerada", "Estacionamientos" y "Ambulantes" son de DEMOSTRACIÓN: la imagen
 * no las trae y cada feria real define las suyas.
 *
 * Configuración de la feria real (paso operativo): las inscripciones públicas llegan con
 * tipoProcedencia "Otra Comuna". Cuando exista la tabla de equivalencias (slug vp-equivalencia-procedencia),
 * configurar `equivalenciasProcedencia: { "Otra Comuna": "Público General" }`. Mientras no exista, una venta con
 * "Otra Comuna" queda SIN precio (falla segura) y el vendedor debe elegir "Público General".
 */
import {
  FILAS_MATRIZ_OFICIAL,
  PROCEDENCIA_GRANEROS,
  PROCEDENCIA_LA_COMPANIA,
  PROCEDENCIA_PUBLICO,
  TIPOS_PROCEDENCIA_MATRIZ_OFICIAL,
  reglasMatrizOficial,
} from "../../app/src/lib/matrizOficialNov2026.js";

export { FILAS_MATRIZ_OFICIAL, PROCEDENCIA_GRANEROS, PROCEDENCIA_LA_COMPANIA, PROCEDENCIA_PUBLICO, TIPOS_PROCEDENCIA_MATRIZ_OFICIAL };
/** Alias histórico: el nombre correcto de la columna es «Residentes La Compañía». */
export const PROCEDENCIA_COMPANIA = PROCEDENCIA_LA_COMPANIA;

export const RUBROS_MATRIZ_OFICIAL = [ /* los 8 rubros actuales, sin cambios */ ];

export const SECTORES_MATRIZ_OFICIAL = [
  { nombre: "Sector Molino", totalPuestos: 1000, paridad: true },
  { nombre: "Molino zona no numerada", totalPuestos: 12 },
  { nombre: "Sector Tranque", totalPuestos: 233 },
  { nombre: "Estacionamientos", totalPuestos: 8 },
  { nombre: "Ambulantes", totalPuestos: 15 },
];

export function datosMatrizOficial() {
  const { reglas, omitidas } = reglasMatrizOficial(SECTORES_MATRIZ_OFICIAL);
  if (omitidas.length > 0) throw new Error(`[matriz-oficial] filas sin sector en la demo: ${omitidas.map((o) => o.etiqueta).join(", ")}`);
  return {
    nombre: "Feria de precios oficial",
    descripcion: "Matriz de precios oficial del municipio (nov. 2026): precio por sector, rango, lado del Molino y procedencia",
    ubicacion: "Plaza de Armas",
    sectores: SECTORES_MATRIZ_OFICIAL.map((sector) => ({ ...sector, layout: { filas: 0, columnas: 0 } })),
    rubros: [...RUBROS_MATRIZ_OFICIAL],
    tiposProcedencia: [...TIPOS_PROCEDENCIA_MATRIZ_OFICIAL],
    precios: reglas,
    preciosRubros: [],
  };
}
```

**Cargador CLI** `seed/lib/cargaMatrizOficial.mjs`: quitar el import de `datosMatrizOficial` y `sectoresCompatibles`;
importar `aplicarMatrizOficial` de `../../app/src/lib/matrizOficialNov2026.js`. En `prepararCarga`, tras `validarTenant`:
```js
const { formData, omitidas } = aplicarMatrizOficial(feria);
if (omitidas.length > 0) {
  throw error(`los sectores de la feria no cubren la matriz oficial: ${omitidas.map((o) => `${o.etiqueta} (${o.motivo})`).join("; ")}; no se sobrescriben automáticamente`);
}
// … cálculo de versión sin cambios …
const patch = {
  tiposProcedencia: clonar(formData.tiposProcedencia),
  precios: clonar(formData.precios),
  preciosRubros: [],
  tarifaVersion: siguienteVersion,
};
```
(`rubros` deja de estar en el patch; `CAMPOS_MATRIZ` no cambia.)

**Tests del seed**
- `seed/tests/matrizPreciosOficial.test.mjs` — reemplazar completo por:
```js
// Matriz oficial nov. 2026 tal como la carga el seed (slug vp-matriz-final, Tarea 2).
import { describe, expect, it } from "vitest";
import { validarConfiguracionFeria } from "../../app/src/lib/configuracionFeria.js";
import { normalizarReglasPrecios, resultadoPrecioDinamicoFeria } from "../../app/src/lib/precioDinamicoFeria.js";
import {
  FILAS_MATRIZ_OFICIAL,
  PROCEDENCIA_GRANEROS,
  PROCEDENCIA_LA_COMPANIA,
  PROCEDENCIA_PUBLICO,
  SECTORES_MATRIZ_OFICIAL,
  datosMatrizOficial,
} from "../fixtures/matrizPreciosOficial.mjs";
import { FERIAS } from "../seed.mjs";

const feria = FERIAS.find((f) => f.data.nombre === "Feria de precios oficial");
const precio = (sector, numero, categoria) => resultadoPrecioDinamicoFeria(
  { sector, numero },
  normalizarReglasPrecios(feria.data.precios, feria.data.preciosRubros),
  { categoriaCliente: categoria },
);

describe("feria del seed con la matriz oficial nov. 2026", () => {
  it("es válida, con 13 filas, 39 reglas, los sectores reales y las tres categorías", () => {
    expect(feria).toBeTruthy();
    expect(FILAS_MATRIZ_OFICIAL).toHaveLength(13);
    expect(feria.data.sectores.map((s) => s.nombre)).toEqual(["Sector Molino", "Molino zona no numerada", "Sector Tranque", "Estacionamientos", "Ambulantes"]);
    expect(feria.data.sectores.map((s) => s.nombre)).toEqual(SECTORES_MATRIZ_OFICIAL.map((s) => s.nombre));
    expect(feria.data.tiposProcedencia).toEqual([PROCEDENCIA_LA_COMPANIA, PROCEDENCIA_GRANEROS, PROCEDENCIA_PUBLICO]);
    expect(feria.data.precios).toHaveLength(39);
    expect(validarConfiguracionFeria(feria.data)).toEqual({ valido: true, errores: [] });
    expect(validarConfiguracionFeria(datosMatrizOficial()).valido).toBe(true);
  });

  it("devuelve el monto de la imagen en bordes de fila y por categoría", () => {
    expect(precio("Sector Molino", 1, PROCEDENCIA_LA_COMPANIA).precio).toBe(74000);
    expect(precio("Sector Molino", 157, PROCEDENCIA_GRANEROS).precio).toBe(111000);
    expect(precio("Sector Molino", 224, PROCEDENCIA_PUBLICO).precio).toBe(148000);
    expect(precio("Sector Molino", 999, PROCEDENCIA_PUBLICO).precio).toBe(74000);
    expect(precio("Sector Molino", 1000, PROCEDENCIA_LA_COMPANIA).precio).toBe(37000);
    expect(precio("Sector Tranque", 196, PROCEDENCIA_PUBLICO).precio).toBe(132000);
    expect(precio("Sector Tranque", 197, PROCEDENCIA_GRANEROS).precio).toBe(55000);
    expect(precio("Molino zona no numerada", 1, PROCEDENCIA_PUBLICO).precio).toBe(48000);
    expect(precio("Ambulantes", 15, PROCEDENCIA_PUBLICO).precio).toBe(12000);
  });

  it("estacionamientos: público general no aplica (la regla existe y lo dice)", () => {
    const r = precio("Estacionamientos", 1, PROCEDENCIA_PUBLICO);
    expect(r).toMatchObject({ aplica: false, precio: null });
    expect(r.regla.residencia).toBe(PROCEDENCIA_PUBLICO);
  });

  it("una procedencia desconocida no hereda el precio de otra", () => {
    for (const [sector, numero] of [["Sector Molino", 1], ["Sector Tranque", 1], ["Estacionamientos", 1], ["Ambulantes", 1]]) {
      expect(precio(sector, numero, "Procedencia Que No Existe"), `${sector} ${numero}`).toMatchObject({ aplica: false, precio: 0 });
    }
  });
});
```
- `seed/tests/demoMatrizProcedenciasParidad.test.mjs`: el primer `it` pasa a llamarse
  `"conserva las tres procedencias y usa paridad solo en el Molino"`; reemplazar `PROCEDENCIA_COMPANIA` por
  `PROCEDENCIA_LA_COMPANIA` en el import y en el `toEqual`, y la línea de paridad por:
  ```js
  expect(new Set(reglasOficiales.map((regla) => regla.paridad))).toEqual(new Set(["impar", "par", "todos"]));
  expect(new Set(reglasOficiales.filter((r) => r.paridad !== "todos").map((r) => r.sector))).toEqual(new Set(["Sector Molino"]));
  ```
- `seed/tests/cargaMatrizOficial.test.mjs`: agregar dentro del `describe` existente:
  ```js
  it("sobre la feria real conserva rubros y procedencias existentes y agrega las tres categorías", () => {
    const real = { ...base, rubros: ["Bazar"], tiposProcedencia: ["Local", "Otra Comuna"] };
    const plan = prepararCarga(real, { tenantId: TENANT });
    expect(plan.patch).not.toHaveProperty("rubros");
    expect(plan.patch.tiposProcedencia).toEqual(["Local", "Otra Comuna", "Residentes La Compañía", "Residentes Graneros", "Público General"]);
    expect(plan.reglas).toBe(39);
  });
  ```
  El caso existente "rechaza sectores no coincidentes" debe seguir pasando sin cambios (el mensaje contiene "sectores").

**Test completo de app** — `app/tests/unit/matrizPreciosOficialCompleta.test.js` (reemplazar todo):
```js
// app/tests/unit/matrizPreciosOficialCompleta.test.js — slug vp-matriz-final, Tarea 2.
// Cada fila de la imagen (6-nov-2026): borde inferior y superior × 3 categorías, con el monto exacto.
// Se prueba la feria real cargada desde el panel (aplicarMatrizOficial) y la feria demo del seed.
import { describe, expect, it } from "vitest";
import { normalizarReglasPrecios, resultadoPrecioDinamicoFeria } from "../../src/lib/precioDinamicoFeria.js";
import { precioPuestoConfigurado, resultadoPrecioPuesto } from "../../src/lib/precioPuesto.js";
import { aplicarMatrizOficial } from "../../src/lib/matrizOficialNov2026.js";
import { datosMatrizOficial } from "../../../seed/fixtures/matrizPreciosOficial.mjs";

const LC = "Residentes La Compañía";
const GR = "Residentes Graneros";
const PG = "Público General";

const SECTORES = [
  { nombre: "Sector Molino", totalPuestos: 1000 },
  { nombre: "Molino zona no numerada", totalPuestos: 12 },
  { nombre: "Sector Tranque", totalPuestos: 233 },
  { nombre: "Estacionamientos", totalPuestos: 8 },
  { nombre: "Ambulantes", totalPuestos: 15 },
];
const FERIA_REAL = aplicarMatrizOficial({ sectores: SECTORES, tiposProcedencia: ["Local", "Otra Comuna"], precios: [], preciosRubros: [] }).formData;
const FERIA_DEMO = datosMatrizOficial();

// [fila, sector, borde inferior, borde superior, La Compañía, Graneros, Público General]
const FILAS = [
  ["MOLINO SUR 1–157", "Sector Molino", 1, 157, 74000, 111000, 148000],
  ["MOLINO NORTE 2–224", "Sector Molino", 2, 224, 74000, 111000, 148000],
  ["MOLINO SUR 159–297", "Sector Molino", 159, 297, 49000, 74000, 99000],
  ["MOLINO NORTE 226–380", "Sector Molino", 226, 380, 49000, 74000, 99000],
  ["MOLINO SUR 299–567", "Sector Molino", 299, 567, 41000, 62000, 82000],
  ["MOLINO NORTE 382–706", "Sector Molino", 382, 706, 41000, 62000, 82000],
  ["MOLINO SUR 569–final", "Sector Molino", 569, 999, 37000, 55000, 74000],
  ["MOLINO NORTE 708–final", "Sector Molino", 708, 1000, 37000, 55000, 74000],
  ["MOLINO zona no numerada", "Molino zona no numerada", 1, 12, 24000, 36000, 48000],
  ["TRANQUE 1–196", "Sector Tranque", 1, 196, 66000, 99000, 132000],
  ["TRANQUE 197–233", "Sector Tranque", 197, 233, 37000, 55000, 74000],
  ["ESTACIONAMIENTOS", "Estacionamientos", 1, 8, 150000, 150000, null],
  ["AMBULANTES", "Ambulantes", 1, 15, 12000, 12000, 12000],
];
const CATEGORIAS = [[LC, 4], [GR, 5], [PG, 6]];
const CASOS = FILAS.flatMap((f) => [f[2], f[3]].flatMap((numero) => CATEGORIAS.map(([cat, i]) => [f[0], f[1], numero, cat, f[i]])));

it("la feria demo usa los mismos sectores y totales que la feria real de esta prueba", () => {
  expect(FERIA_DEMO.sectores.map(({ nombre, totalPuestos }) => ({ nombre, totalPuestos }))).toEqual(SECTORES);
  expect(CASOS).toHaveLength(78);
});

describe.each([
  ["feria real cargada desde el panel", FERIA_REAL],
  ["feria demo del seed", FERIA_DEMO],
])("%s", (_nombre, feria) => {
  const reglas = normalizarReglasPrecios(feria.precios, feria.preciosRubros);
  const resolver = (sector, numero, categoria) => resultadoPrecioDinamicoFeria({ sector, numero }, reglas, { categoriaCliente: categoria });

  it("trae las tres categorías", () => {
    expect(feria.tiposProcedencia).toEqual(expect.arrayContaining([LC, GR, PG]));
  });

  it.each(CASOS)("%s · %s %i · %s → %s", (_fila, sector, numero, categoria, esperado) => {
    const r = resolver(sector, numero, categoria);
    if (esperado === null) {
      expect(r.aplica).toBe(false);
      expect(r.precio).toBeNull();
      expect(r.regla?.residencia).toBe(PG);
    } else {
      expect(r).toMatchObject({ aplica: true, precio: esperado });
    }
  });

  it("los «huecos» de la imagen son del otro lado: 158/298/568 pares (Norte), 225/381/707 impares (Sur)", () => {
    expect([158, 298, 568].map((n) => resolver("Sector Molino", n, PG).precio)).toEqual([148000, 99000, 82000]);
    expect([225, 381, 707].map((n) => resolver("Sector Molino", n, PG).precio)).toEqual([99000, 82000, 74000]);
    expect([158, 225].map((n) => resolver("Sector Molino", n, LC).precio)).toEqual([74000, 49000]);
  });

  it("un puesto fuera de toda fila no tiene precio (no se inventa)", () => {
    for (const [sector, numero] of [["Sector Tranque", 234], ["Sector Molino", 1001], ["Ambulantes", 16]]) {
      for (const categoria of [LC, GR, PG]) {
        expect(resultadoPrecioPuesto({ sector, numero }, feria, { tipoProcedencia: categoria }), `${sector} ${numero} ${categoria}`)
          .toEqual({ aplica: false, precio: null, regla: null });
      }
    }
  });

  it("estacionamientos: el público general no aplica y la venta no lo cobra", () => {
    expect(precioPuestoConfigurado({ sector: "Estacionamientos", numero: 1 }, feria, { tipoProcedencia: PG })).toBe(0);
    expect(resultadoPrecioPuesto({ sector: "Estacionamientos", numero: 1 }, feria, { tipoProcedencia: PG })).toMatchObject({ aplica: false, precio: null });
    expect(precioPuestoConfigurado({ sector: "Estacionamientos", numero: 8 }, feria, { tipoProcedencia: LC })).toBe(150000);
    expect(precioPuestoConfigurado({ sector: "Estacionamientos", numero: 8 }, feria, { tipoProcedencia: GR })).toBe(150000);
  });

  it("ambulantes: el mismo monto para las tres categorías", () => {
    expect([LC, GR, PG].map((c) => precioPuestoConfigurado({ sector: "Ambulantes", numero: 7 }, feria, { tipoProcedencia: c }))).toEqual([12000, 12000, 12000]);
  });

  it("«Otra Comuna» sin equivalencia configurada no hereda ningún precio", () => {
    expect(resultadoPrecioPuesto({ sector: "Sector Molino", numero: 1 }, feria, { tipoProcedencia: "Otra Comuna" }))
      .toEqual({ aplica: false, precio: null, regla: null });
  });
});
```

**Verificación**
- Rojo (antes de tocar el fixture): `verificar.sh vp-matriz-final 2 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && npx vitest run tests/unit/matrizPreciosOficialCompleta.test.js'` → fallan los casos de la "feria demo del seed".
- Verde app: mismo comando sin `--rojo` → todo pasa.
- Verde seed: `verificar.sh vp-matriz-final 2 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/seed && npx vitest run tests/matrizPreciosOficial.test.mjs tests/demoMatrizProcedenciasParidad.test.mjs tests/cargaMatrizOficial.test.mjs'` → todo pasa (los que dependen del emulador pueden quedar *skipped* como hoy).
- `verificar.sh vp-matriz-final 2 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/seed && npx vitest run'` → sin fallos nuevos respecto de la base (251 ok / 30 skipped según el handoff; reportar los números reales).

**Criterios**: ningún monto viejo (`113000`, `130000`, `101000`, `116000`) queda en `seed/fixtures` ni en
`app/tests/unit/matrizPreciosOficialCompleta.test.js`; el cargador ya no borra "Otra Comuna" ni `rubros`.
Commit: `feat(seed): matriz oficial nov. 2026 en la feria demo y en el cargador, conservando procedencias y rubros`.

## Tarea 3 — Acción «Cargar matriz oficial (nov. 2026)» en el editor (sin guardar)

**Archivos**
- `app/src/components/MatrizPrecios.jsx`
- `app/src/components/GestionFerias.jsx`
- `app/tests/unit/matrizOficialEditor.test.js` (nuevo)

**Contrato**
- `MatrizPrecios` recibe la prop nueva `cargarMatrizOficial: () => { reglas: number, omitidas: Array<{etiqueta, motivo}> }`.
  Importa `useState` de `"react"` y `ConfirmModal` de `"./ConfirmModal.jsx"`. Estado local `confirmandoOficial`
  (bool) y `resumenOficial` (`null` | retorno de la prop).
- Cabecera (`:43-50`): envolver los botones en `<div className="flex shrink-0 flex-wrap justify-end gap-2">` y agregar
  antes de "+ Regla":
  ```jsx
  <button
    type="button"
    onClick={() => setConfirmandoOficial(true)}
    disabled={sectores.length === 0 || typeof cargarMatrizOficial !== "function"}
    aria-haspopup="dialog"
    className="shrink-0 rounded-lg border border-amber-700 bg-white px-3 py-2 text-xs font-semibold text-amber-800 shadow-sm transition hover:bg-amber-50 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-700 disabled:cursor-not-allowed disabled:border-slate-300 disabled:text-slate-600"
  >
    Cargar matriz oficial (nov. 2026)
  </button>
  ```
- Confirmación (al final del `<section>`):
  ```jsx
  {confirmandoOficial && (
    <ConfirmModal
      title="¿Cargar la matriz oficial (nov. 2026)?"
      message={`Se reemplazarán las reglas del editor (${reglas.length} actualmente) por las de la matriz oficial del municipio.\n\nNo se guarda nada todavía: revisa las reglas y presiona «Guardar». Al guardar se crea una nueva versión de la tarifa y la anterior queda en el historial para volver a ella.`}
      confirmText="Cargar en el editor"
      cancelText="Cancelar"
      type="warning"
      onConfirm={() => { setResumenOficial(cargarMatrizOficial()); setConfirmandoOficial(false); }}
      onCancel={() => setConfirmandoOficial(false)}
    />
  )}
  ```
- Resultado: contenedor **siempre montado** (para que el lector de pantalla anuncie el cambio) como primer hijo del
  área con scroll (`:54`), antes del aviso azul:
  ```jsx
  <div role="status" aria-label="Resultado de la carga de la matriz oficial" className={resumenOficial ? "mb-4 rounded-lg border border-amber-300 bg-amber-50 px-3 py-2 text-[11px] text-amber-900" : ""}>
    {resumenOficial && (
      <>
        <p className="font-semibold">Matriz oficial cargada en el editor: {resumenOficial.reglas} reglas. Aún no está guardada: revisa y presiona «Guardar».</p>
        {resumenOficial.omitidas.length > 0 && (
          <>
            <p className="mt-1">No se cargaron estas filas:</p>
            <ul className="mt-1 list-disc pl-4">
              {resumenOficial.omitidas.map((o) => <li key={o.etiqueta}>{o.etiqueta}: {o.motivo}</li>)}
            </ul>
          </>
        )}
      </>
    )}
  </div>
  ```
- `GestionFerias.jsx`: `import { aplicarMatrizOficial } from "../lib/matrizOficialNov2026.js";` y, después de
  `eliminarPrecio` (`:1103-1106`):
  ```js
  // Carga la matriz oficial SOLO en el editor: el guardado (y la nueva versión de tarifa) lo hace «Guardar».
  const cargarMatrizOficial = () => {
    const resultado = aplicarMatrizOficial(formData);
    setFormData(resultado.formData);
    return { reglas: resultado.reglas, omitidas: resultado.omitidas };
  };
  ```
  y pasar `cargarMatrizOficial={cargarMatrizOficial}` a `<MatrizPrecios … />` (`:2296`). No se toca `handleSubmit`.

**Test completo** — `app/tests/unit/matrizOficialEditor.test.js`
```js
// @vitest-environment jsdom
// app/tests/unit/matrizOficialEditor.test.js — slug vp-matriz-final, Tarea 3.
import { afterEach, describe, expect, it } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { cleanup, render, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";
import MatrizPrecios from "../../src/components/MatrizPrecios.jsx";
import { aplicarMatrizOficial } from "../../src/lib/matrizOficialNov2026.js";
import { validarReglasPrecios } from "../../src/lib/precioDinamicoFeria.js";

globalThis.React = React;
afterEach(cleanup);

const INICIAL = {
  nombre: "Feria Navideña",
  sectores: [{ nombre: "Sector Molino", totalPuestos: 1000 }, { nombre: "Sector Tranque", totalPuestos: 233 }],
  tiposProcedencia: ["Local", "Otra Comuna"],
  rubros: [],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 10, paridad: "todos", prioridad: 0, precio: 5000 }],
  preciosRubros: [],
};
const TODOS_LOS_SECTORES = [
  ...INICIAL.sectores,
  { nombre: "Molino zona no numerada", totalPuestos: 12 },
  { nombre: "Estacionamientos", totalPuestos: 8 },
  { nombre: "Ambulantes", totalPuestos: 15 },
];
const BOTON = { name: "Cargar matriz oficial (nov. 2026)" };
const nada = () => {};

// Arnés con el mismo cableado que GestionFerias (estado local + aplicarMatrizOficial). Nada se persiste.
function Arnes({ inicial = INICIAL }) {
  const [formData, setFormData] = React.useState(inicial);
  const cargarMatrizOficial = () => {
    const r = aplicarMatrizOficial(formData);
    setFormData(r.formData);
    return { reglas: r.reglas, omitidas: r.omitidas };
  };
  return React.createElement(MatrizPrecios, {
    formData,
    validacion: validarReglasPrecios(formData.precios),
    cargarMatrizOficial,
    actualizarPrecio: nada, agregarPrecio: nada, eliminarPrecio: nada,
    nuevoRubro: "", setNuevoRubro: nada, agregarRubro: nada, eliminarRubro: nada,
    nuevoTipoProcedencia: "", setNuevoTipoProcedencia: nada, agregarTipoProcedencia: nada, eliminarTipoProcedencia: nada,
  });
}

describe("acción «Cargar matriz oficial (nov. 2026)»", () => {
  it("pide confirmación accesible y Cancelar no toca el editor", async () => {
    const user = userEvent.setup();
    render(React.createElement(Arnes));
    const boton = screen.getByRole("button", BOTON);
    await user.click(boton);
    const dialogo = screen.getByRole("alertdialog", { name: "¿Cargar la matriz oficial (nov. 2026)?" });
    expect(dialogo.textContent).toContain("Se reemplazarán las reglas del editor (1 actualmente) por las de la matriz oficial del municipio.");
    expect(dialogo.textContent).toContain("No se guarda nada todavía: revisa las reglas y presiona «Guardar». Al guardar se crea una nueva versión de la tarifa y la anterior queda en el historial para volver a ella.");
    expect(await violaciones(dialogo)).toEqual([]);
    await user.click(within(dialogo).getByRole("button", { name: "Cancelar" }));
    expect(screen.queryByRole("alertdialog")).toBeNull();
    expect(screen.getByText(/^1 regla configurada\./)).toBeTruthy();
    expect(document.activeElement).toBe(boton);
  });

  it("Esc cierra la confirmación sin cargar", async () => {
    const user = userEvent.setup();
    render(React.createElement(Arnes));
    await user.click(screen.getByRole("button", BOTON));
    await user.keyboard("{Escape}");
    expect(screen.queryByRole("alertdialog")).toBeNull();
    expect(screen.getByText(/^1 regla configurada\./)).toBeTruthy();
  });

  it("Confirmar carga las reglas en el editor sin guardar y explica las filas que no se cargaron", async () => {
    const user = userEvent.setup();
    render(React.createElement(Arnes));
    await user.click(screen.getByRole("button", BOTON));
    await user.click(within(screen.getByRole("alertdialog")).getByRole("button", { name: "Cargar en el editor" }));
    expect(screen.queryByRole("alertdialog")).toBeNull();
    expect(screen.getByText(/^30 reglas configuradas\./)).toBeTruthy();
    const aviso = screen.getByRole("status", { name: "Resultado de la carga de la matriz oficial" });
    expect(aviso.textContent).toContain("Matriz oficial cargada en el editor: 30 reglas. Aún no está guardada: revisa y presiona «Guardar».");
    expect(aviso.textContent).toContain("No se cargaron estas filas:");
    expect(within(aviso).getAllByRole("listitem").map((li) => li.textContent)).toEqual([
      "MOLINO – Zona no numerada: la feria no tiene ese sector",
      "ESTACIONAMIENTOS: la feria no tiene ese sector",
      "AMBULANTES: la feria no tiene ese sector",
    ]);
    expect(screen.getByText("Matriz lista para guardar")).toBeTruthy();
  });

  it("con todos los sectores carga 39 reglas y no lista omisiones", async () => {
    const user = userEvent.setup();
    render(React.createElement(Arnes, { inicial: { ...INICIAL, sectores: TODOS_LOS_SECTORES } }));
    await user.click(screen.getByRole("button", BOTON));
    await user.click(within(screen.getByRole("alertdialog")).getByRole("button", { name: "Cargar en el editor" }));
    expect(screen.getByText(/^39 reglas configuradas\./)).toBeTruthy();
    const aviso = screen.getByRole("status", { name: "Resultado de la carga de la matriz oficial" });
    expect(aviso.textContent).not.toContain("No se cargaron");
  });

  it("sin sectores el botón está deshabilitado", () => {
    render(React.createElement(Arnes, { inicial: { ...INICIAL, sectores: [] } }));
    expect(screen.getByRole("button", BOTON).disabled).toBe(true);
  });
});

describe("cableado en GestionFerias", () => {
  const gestion = readFileSync(new URL("../../src/components/GestionFerias.jsx", import.meta.url), "utf8");

  it("pasa la acción al editor y la acción no escribe en Firestore", () => {
    expect(gestion).toContain("cargarMatrizOficial={cargarMatrizOficial}");
    const inicio = gestion.indexOf("const cargarMatrizOficial = ");
    expect(inicio).toBeGreaterThan(-1);
    const cuerpo = gestion.slice(inicio, gestion.indexOf("\n  };", inicio));
    expect(cuerpo).toContain("aplicarMatrizOficial(formData)");
    expect(cuerpo).not.toMatch(/actualizarFeriaConTarifa|crearFeriaConTarifa|updateDoc|setDoc|writeBatch|runTransaction/);
  });
});
```

**Verificación**
- Rojo: `verificar.sh vp-matriz-final 3 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && npx vitest run tests/unit/matrizOficialEditor.test.js'` → falla (no hay botón).
- Verde: mismo comando → pasa. Además, sin regresiones del editor:
  `verificar.sh vp-matriz-final 3 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && npx vitest run tests/unit/matrizPreciosGenerica.test.js tests/unit/gestionFeriasDialogo.test.js tests/unit/gestionFeriasFocoInicial.test.js tests/unit/gestionFeriasCarga.test.js'`.
- UI en vivo (obligatorio, no automatizable aquí): con el emulador y el seed, abrir Gestión de ferias → Editar
  «Feria de precios oficial» → botón → confirmar; capturas escritorio y 390 px, foco visible del botón y del diálogo,
  Esc, Tab atrapado. Guardar y comprobar en el emulador que `tarifaVersion` subió y existe `ferias/{id}/tarifas/{v}`
  con `antes` = reglas previas. Adjuntar las capturas en `/tmp/claude-1000/vp-matriz-final/capturas/`.

**Criterios**: la acción nunca guarda; el guardado sigue por `actualizarFeriaConTarifa` (versión nueva + registro
inmutable con la versión anterior); diálogo con `role="alertdialog"`, foco inicial en «Cancelar», Esc, foco devuelto al
botón; textos exactos. Commit: `feat(ferias): acción para cargar la matriz oficial nov. 2026 en el editor, sin guardar`.

## Tarea 4 — Paridad del resolver con los adaptadores de venta y con la copia del servidor (si existe)

La base **no** tiene `app/functions/compartido` (se verificó; llega con `feature/claude-venta-servidor-20261106`).
El test compara el resolver con los tres adaptadores de venta del panel y, **cuando exista** la copia del servidor,
también con ella (se activa sola al integrar). Es un test de guarda: pasa al primer intento; su capacidad de detectar
divergencias se demuestra con una copia mutada (`--rojo`).

**Archivos**: `app/tests/unit/paridadMatrizOficialServidor.test.js` (nuevo).

**Test completo**
```js
// app/tests/unit/paridadMatrizOficialServidor.test.js — slug vp-matriz-final, Tarea 4.
// Mismos montos en: resolver del panel, precioVenta, precioPuestoConfigurado, resultadoPrecioPuesto y, si existe,
// la copia del servidor app/functions/compartido/precioDinamicoFeria.js (o COMPARTIDO_DIR para probar el detector).
import { describe, expect, it } from "vitest";
import { existsSync } from "node:fs";
import { resolve } from "node:path";
import { fileURLToPath, pathToFileURL } from "node:url";
import { normalizarReglasPrecios, resultadoPrecioDinamicoFeria } from "../../src/lib/precioDinamicoFeria.js";
import { precioVenta } from "../../src/lib/precioVenta.js";
import { precioPuestoConfigurado, resultadoPrecioPuesto } from "../../src/lib/precioPuesto.js";
import { TIPOS_PROCEDENCIA_MATRIZ_OFICIAL, aplicarMatrizOficial } from "../../src/lib/matrizOficialNov2026.js";

const APP = fileURLToPath(new URL("../../", import.meta.url));
const DIR_COMPARTIDO = process.env.COMPARTIDO_DIR ? resolve(process.env.COMPARTIDO_DIR) : resolve(APP, "functions/compartido");
const COPIA = resolve(DIR_COMPARTIDO, "precioDinamicoFeria.js");

const SECTORES = [
  { nombre: "Sector Molino", totalPuestos: 1000 },
  { nombre: "Molino zona no numerada", totalPuestos: 12 },
  { nombre: "Sector Tranque", totalPuestos: 233 },
  { nombre: "Estacionamientos", totalPuestos: 8 },
  { nombre: "Ambulantes", totalPuestos: 15 },
];
const FERIA = aplicarMatrizOficial({ sectores: SECTORES, tiposProcedencia: ["Local", "Otra Comuna"] }).formData;
const REGLAS = normalizarReglasPrecios(FERIA.precios, FERIA.preciosRubros);

// Bordes de las 39 reglas + el primer número fuera de cada sector, × categorías oficiales, "Otra Comuna" y vacío.
const PUESTOS = [...new Map([
  ...FERIA.precios.flatMap((r) => [r.desde, r.hasta].map((n) => [`${r.sector}:${n}`, { sector: r.sector, numero: n }])),
  ...SECTORES.map((s) => [`${s.nombre}:${s.totalPuestos + 1}`, { sector: s.nombre, numero: s.totalPuestos + 1 }]),
]).values()];
const CATEGORIAS = [...TIPOS_PROCEDENCIA_MATRIZ_OFICIAL, "Otra Comuna", ""];
const CASOS = PUESTOS.flatMap((p) => CATEGORIAS.map((c) => [p.sector, p.numero, c]));
const visible = (r) => ({ aplica: r.aplica, precio: r.precio, reglaIndex: r.reglaIndex ?? null });

describe("paridad del resolver con los adaptadores de venta (matriz oficial nov. 2026)", () => {
  it("cubre bordes de todas las filas y un puesto fuera de rango por sector", () => {
    expect(PUESTOS.length).toBeGreaterThanOrEqual(25);
    expect(CASOS.length).toBe(PUESTOS.length * 5);
  });

  it.each(CASOS)("%s %i «%s»: resolver = precioVenta = precioPuestoConfigurado = resultadoPrecioPuesto", (sector, numero, categoria) => {
    const r = resultadoPrecioDinamicoFeria({ sector, numero }, REGLAS, { categoriaCliente: categoria });
    const venta = { tipoProcedencia: categoria };
    const cobrado = r.aplica ? r.precio : 0;
    expect(precioVenta({ sector, numero }, venta, FERIA)).toBe(cobrado);
    expect(precioPuestoConfigurado({ sector, numero }, FERIA, venta)).toBe(cobrado);
    expect(resultadoPrecioPuesto({ sector, numero }, FERIA, venta))
      .toMatchObject(r.aplica ? { aplica: true, precio: r.precio } : { aplica: false, precio: null });
  });

  it("si se indica COMPARTIDO_DIR, la copia existe (no se salta en silencio)", () => {
    if (process.env.COMPARTIDO_DIR) expect(existsSync(COPIA)).toBe(true);
  });
});

describe.skipIf(!existsSync(COPIA))("copia del servidor (functions/compartido)", () => {
  it.each(CASOS)("%s %i «%s»: la copia del servidor da lo mismo que el panel", async (sector, numero, categoria) => {
    const copia = await import(pathToFileURL(COPIA).href);
    const reglasCopia = copia.normalizarReglasPrecios(FERIA.precios, FERIA.preciosRubros);
    expect(visible(copia.resultadoPrecioDinamicoFeria({ sector, numero }, reglasCopia, { categoriaCliente: categoria })))
      .toEqual(visible(resultadoPrecioDinamicoFeria({ sector, numero }, REGLAS, { categoriaCliente: categoria })));
  });
});
```

**Verificación**
```bash
WT=/home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106; D=/tmp/claude-1000/vp-matriz-final
mkdir -p $D/compartido-igual $D/compartido-mutado
cp $WT/app/src/lib/precioDinamicoFeria.js $D/compartido-igual/
sed 's/return { aplica: true, precio: ganadora.precio, regla/return { aplica: true, precio: ganadora.precio + 1, regla/' \
  $WT/app/src/lib/precioDinamicoFeria.js > $D/compartido-mutado/precioDinamicoFeria.js
grep -c 'ganadora.precio + 1' $D/compartido-mutado/precioDinamicoFeria.js   # debe imprimir 1
```
- Verde (base, sin copia; la parte del servidor queda *skipped*): `verificar.sh vp-matriz-final 4 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && npx vitest run tests/unit/paridadMatrizOficialServidor.test.js'`.
- Verde con copia idéntica: `verificar.sh vp-matriz-final 4 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && COMPARTIDO_DIR=/tmp/claude-1000/vp-matriz-final/compartido-igual npx vitest run tests/unit/paridadMatrizOficialServidor.test.js'` → pasa, sin *skipped*.
- Rojo (detector): `verificar.sh vp-matriz-final 4 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && COMPARTIDO_DIR=/tmp/claude-1000/vp-matriz-final/compartido-mutado npx vitest run tests/unit/paridadMatrizOficialServidor.test.js'` → falla en la parte del servidor.
  Si vitest no resolviera el import desde `/tmp`, usar `$WT/app/tests/.tmp-compartido-{igual,mutado}/` y **no** commitearlos (borrarlos al terminar).

**Criterios**: ningún archivo de `src/` cambia en esta tarea. Commit: `test(precios): paridad de la matriz oficial entre resolver, adaptadores de venta y copia del servidor`.

## Tarea 5 — Verificación final

```bash
WT=/home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106; D=/tmp/claude-1000/vp-matriz-final
```
1. `verificar.sh vp-matriz-final final 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && npm run test:unit'` → 0 fallos.
2. `verificar.sh vp-matriz-final final 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/seed && npx vitest run'` → sin fallos nuevos.
3. Tests de funciones: **no aplica** en esta base; registrar `verificar.sh vp-matriz-final final 'test ! -d /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app/functions && echo "sin app/functions en la base"'`.
4. Reglas contra la línea base (no se tocaron, no debe haber fallos nuevos):
   ```bash
   cd $WT/app && bash $D/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" > $D/final.log 2>&1; \
   sed 's/\x1b\[[0-9;]*m//g' $D/final.log | grep -E '^ ?FAIL ' | sed -E 's/^ ?//' | sort -u > $D/fallos-final.txt
   ```
   `verificar.sh vp-matriz-final final 'test -z "$(comm -13 /tmp/claude-1000/vp-matriz-final/fallos-base.txt /tmp/claude-1000/vp-matriz-final/fallos-final.txt)"'` → salida 0.
5. `verificar.sh vp-matriz-final final 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app && npm run build'` → build OK.
6. `verificar.sh vp-matriz-final final 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106 && red-team-fuzzer .'` y
   `verificar.sh vp-matriz-final final 'cd /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106 && universal-pattern-detector --with-semgrep .'` → salida 0 (un hallazgo alto se corrige).
7. Montos viejos fuera: `verificar.sh vp-matriz-final final '! grep -rnE "\b(113000|130000|101000|116000|77000|86000)\b" /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/seed/fixtures /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app/src/lib/matrizOficialNov2026.js /home/cesar/Dev/muni/.worktrees/vp-matriz-final-20261106/app/tests/unit/matrizPreciosOficialCompleta.test.js'`.
8. `git -C $WT status --short` limpio (sin archivos temporales) y `/home/cesar/Dev/scripts/sesion soltar $WT`.

**Paso de configuración documentado (sin código en esta base)** — para la feria real, al publicar:
- Sectores esperados por la matriz: "Sector Molino" (1..1000, Sur = impares, Norte = pares), "Sector Tranque" (233) y,
  si la feria los vende, sectores "Molino zona no numerada", "Estacionamientos" y "Ambulantes" con su cantidad.
  Crear esos sectores ANTES de usar la acción; si faltan, la acción lo dice y no carga esas filas.
- Procedencias: la acción agrega "Residentes La Compañía", "Residentes Graneros" y "Público General" y conserva
  "Local" y "Otra Comuna". Las inscripciones públicas traen "Otra Comuna": cuando se integre
  `vp-equivalencia-procedencia`, configurar `equivalenciasProcedencia: { "Otra Comuna": "Público General" }` (y decidir
  con el municipio a qué categoría va "Local"; sin decisión queda sin precio). Hasta entonces el vendedor elige la categoría.
- Guardar crea `tarifaVersion` nueva y `ferias/{id}/tarifas/{v}` con la versión anterior en `antes` (rollback = volver
  a cargar esas reglas y guardar, lo que crea otra versión).

## Fuera de alcance

- Código de equivalencias procedencia→categoría (slug `vp-equivalencia-procedencia`). **Conflicto conocido:** sus tests
  (`planes/vp-equivalencia-procedencia/plan.md`, Test 1 `:163-233` y `:441-443`) usan `datosMatrizOficial()` con
  sectores "MOLINO SUR" y montos 113.000/130.000; el que se integre segundo debe actualizar esas expectativas a
  "Sector Molino" con paridad y a los montos nuevos (p. ej. Molino 1, Público General = 148.000; "MOLINO SUR 158" deja
  de ser hueco).
- Mover el guardado de la matriz a una función callable (ADR-001) y la UI de rollback de tarifas.
- Filtrar en el formulario público (`FormularioInscripcion.jsx:233-235`) las categorías de residente: hoy el público vería
  "Residentes La Compañía/Graneros" al agregarse a `tiposProcedencia` (riesgo de autodeclaración a precio menor; decidirlo aparte).
- Puestos extra numerados sobre el total del sector: quedan sin precio (falla segura) porque "final" = total al cargar;
  volver a cargar la matriz tras ampliar el sector.
- Cambiar `precioDinamicoFeria.js`, `firestore.rules`, `useFirestore.js`, `importar-csv.mjs` o datos productivos.
- Correr el cargador CLI contra producción (lo corre César con `MATRIZ_OFICIAL_AUTORIZADA`).

PLAN_LISTO
