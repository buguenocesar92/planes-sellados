# Plan: Equivalencias de procedencia por feria (procedencia → categoría de la matriz)

Slug: `vp-equivalencia-procedencia` · Repo: `muni-graneros/venta-puestos` · Base: rama
`feature/claude-venta-servidor-20261106` (HEAD `12d0984`).

## Instrucciones al constructor (obligatorias)

- **Worktree de trabajo** (en adelante `WT`): `/home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106`,
  rama `feature/claude-equivalencia-procedencia-20261106` creada desde `feature/claude-venta-servidor-20261106`.
  Si no existe:
  `git -C /home/cesar/Dev/muni/venta-puestos worktree add -b feature/claude-equivalencia-procedencia-20261106 /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106 feature/claude-venta-servidor-20261106`
  y luego `npm ci` en `$WT/app` y en `$WT/app/functions`. Antes de tocar: `/home/cesar/Dev/scripts/sesion tomar $WT "vp-equivalencia-procedencia"`.
  Verifica con `git -C $WT rev-parse --show-toplevel` que estás en el worktree y no en el checkout principal.
- **Cada verificación** se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-equivalencia-procedencia <N|final> [--rojo] '<cmd>'`
  (`--rojo` para la corrida que debe fallar antes de implementar).
- **Commits**: uno por tarea, `git -C $WT commit --only -- <rutas>`; si hay archivos nuevos, antes
  `git -C $WT add -- <rutas exactas>`. Mensajes en español, convencionales (`feat(precios): …`, `test(reglas): …`),
  **sin atribución a IA**, sin `Co-Authored-By`.
- **No se agregan dependencias.** Si alguna hiciera falta, versión exacta con `npm view <paquete> version`.
- **Emulador**: el 8380 lo ocupa un contenedor ajeno. Prepara scripts propios (no edites los originales):
  ```bash
  D=/tmp/claude-1000/vp-equivalencia-procedencia; mkdir -p $D
  for s in emu-exec.sh funciones-emu.sh comparar-reglas.sh; do
    sed -e 's#/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106#/home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106#g' \
        -e 's#/tmp/claude-1000/vp-venta-servidor#/tmp/claude-1000/vp-equivalencia-procedencia#g' \
        /tmp/claude-1000/vp-venta-servidor/$s > $D/$s
  done
  ```
  Todos usan `flock /tmp/claude-1000/emulador-ferias.lock`. **Línea base de reglas ANTES de cualquier cambio**
  (paso 0 de la Tarea 1):
  ```bash
  cd $WT/app && bash $D/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" > $D/base.log 2>&1; \
  sed 's/\x1b\[[0-9;]*m//g' $D/base.log | grep -E '^ ?FAIL ' | sed -E 's/^ ?//' | sort -u > $D/fallos-base.txt; wc -l $D/fallos-base.txt
  ```
  (se esperan del orden de 83 fallos preexistentes por el presupuesto de expresiones; no son tuyos).
- **Prohibido**: tocar `~/.claude/skills/**`, `firebase.test.json`, `functions/.env*`, las reglas del camino de venta
  (`escrituraPuesto`, `ventaNuevaConMonto`, cupos, compradores, reservas). No agregues expresiones a ese camino.
- Datos personales: ningún log ni historial nuevo lleva nombre, RUT, teléfono ni correo del comprador.
- Mensajes en español con el **texto exacto** indicado en cada tarea.

## Diagnóstico

Rutas relativas a `app/` del worktree base (`/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106/app`).

1. **La procedencia se usa tal cual como categoría de la matriz.**
   `src/lib/precioDinamicoFeria.js:242`: `const categoria = opciones.categoriaCliente ?? opciones.residencia ?? opciones.tipoProcedencia ?? categoriaDelPuesto(...)`;
   luego `coincide()` (`:176-183`) exige `selectorCoincide(categoriaDeRegla(regla), categoria)` (`:78-82`). Con la matriz
   oficial (`seed/fixtures/matrizPreciosOficial.mjs:18-22,71-76`: reglas con `residencia` = "Residentes Compañía" /
   "Residentes Graneros" / "Público General"), una venta con `tipoProcedencia: "Otra Comuna"` no calza con ninguna
   regla → `{ aplica: false }` (`:249`) → "Este puesto no tiene precio configurado…".
2. **Los tres adaptadores pasan solo la procedencia**, sin tabla de equivalencias:
   - `src/lib/precioVenta.js:85-95` `resultadoPrecioVenta` → `{ categoriaCliente: venta?.tipoProcedencia }` (`:92`).
     Lo usan el panel (`armarVenta`, `:305-321`) y el servidor (`functions/src/venta/nucleo.js:14,252-270`,
     `preciosDeVenta`, vía la copia `functions/compartido/precioVenta.js`).
   - `src/lib/precioPuesto.js:39-57` `precioPuestoConfigurado` (`:55`) y `:91-124` `resultadoPrecioPuesto` (`:113`).
3. **Copia verificada al servidor**: `functions/scripts/copiarCompartido.mjs:12` (`ENTRADAS`) calcula el cierre de imports
   y copia byte a byte; `precioDinamicoFeria.js` ya entra por el import de `precioVenta.js:26`. El test
   `tests/unit/compartidoFunciones.test.js:12-22` exige copia idéntica; el `predeploy` verifica (`tests/unit/despliegueFunciones.test.js:24`).
4. **Formulario de venta del panel**: `src/components/GestionPuestos.jsx:340-361` (`VentaDrawer`) arma
   `{ precios: preciosRango, preciosRubros }` en `:479` y `:504` (sin equivalencias) aunque recibe `feria` como prop
   (`:3944`). El guardado sí pasa la feria completa (`:2269` `armarVenta(..., feria, ...)`, `:2288-2291`
   `guardarVentaConPrecio({ feria })`), así que el `precioEsperado` enviado al servidor sale de `resultadoPrecioVenta`.
5. **Prellenado desde una inscripción**: `src/components/GestionPuestos.jsx:1701-1706`
   `inscripcionAVenta(sinRutCompleto({...}))`; `src/lib/inscripcion.js:208-220` copia `tipoProcedencia` sin traducir.
   `src/lib/ventaForm.js:70-73` rechaza una procedencia que no está en `tiposProcedencia` de la feria.
6. **Escritura de la feria desde el navegador**: `firestore.rules:156-168` `clavesFeriaAutorizadas()` es un `hasOnly`
   sobre **todo** el documento resultante: si la función guarda `equivalenciasProcedencia` y la clave no está en la lista,
   **toda** edición posterior de la feria desde Gestión de ferias falla. `:186-189` `ventaServidorIntacto()` es el
   patrón de campo escrito solo por servidor; `:1028-1036` create/update de `ferias/{id}`.
   `src/hooks/useFirestore.js:1154-1157` `sinVersion()` limpia el payload de `crearFeriaConTarifa`/`actualizarFeriaConTarifa`
   (`:1166-1189`, `tx.update` = fusión): ahí se quita `equivalenciasProcedencia` para que el formulario nunca reescriba
   una copia vieja.
7. **Gestión de ferias**: `src/components/GestionFerias.jsx:2600-2659` bloque «Categorías de residente/cliente»
   (`tiposProcedencia`); `:469` `editingFeria` (documento guardado). Ferias antiguas usan `["Local", "Otra Comuna"]`
   (`:373`, `:515`, `:703`, `:721`).
8. **Funciones**: `functions/src/index.js` (único archivo con Firebase; `registrarVenta`, App Check por
   `enforceAppCheck: !enEmulador`, MFA por `defineBoolean`); patrón núcleo puro + handler inyectable
   (`functions/src/venta/nucleo.js`, `registrarVenta.js`); entorno de integración `functions/tests/integracion/entorno.js`.
   No existe aún `PUBLIC_FUNCIONES_ACTIVAS` ni `src/lib/funcionesCliente.js` (ADR-001 punto 4).
   `tests/unit/appCheckEnterprise.test.js:83` prohíbe `obtenerAppCheck` fuera de una lista de archivos: el cliente
   nuevo debe entrar a esa lista.

Decisión de diseño: la traducción vive **dentro del resolver** (`resultadoPrecioDinamicoFeria`, opción
`equivalenciasProcedencia`), y los tres adaptadores la alimentan con `feria.equivalenciasProcedencia`. Sin tabla (o sin
entrada para esa procedencia) el resolver recibe exactamente lo mismo que hoy → compatibilidad total. Una equivalencia
que apunta a una categoría que ya no existe en la matriz deja el puesto **sin precio** (falla segura: nunca cobra otra
categoría).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es un mapa de datos (procedencia → categoría) aplicado en un único punto del resolver existente; no hay variantes de comportamiento ni jerarquías que justifiquen Strategy/Adapter adicionales.

## Tarea 1 — Resolver: equivalencias en `precioDinamicoFeria.js` y en los adaptadores (+ paridad cliente/servidor)

Paso 0: línea base de reglas (ver instrucciones). Registrar: `verificar.sh vp-equivalencia-procedencia 1 'wc -l /tmp/claude-1000/vp-equivalencia-procedencia/fallos-base.txt'`.

**Archivos**
- `app/src/lib/precioDinamicoFeria.js` (modificar)
- `app/src/lib/precioVenta.js` (modificar `resultadoPrecioVenta`)
- `app/src/lib/precioPuesto.js` (modificar `precioPuestoConfigurado` y `resultadoPrecioPuesto`)
- `app/functions/compartido/precioDinamicoFeria.js`, `app/functions/compartido/precioVenta.js` (regenerar con `npm --prefix functions run copiar-compartido`, nunca a mano)
- `app/tests/unit/equivalenciaProcedenciaPrecio.test.js` (nuevo)
- `app/functions/tests/unit/equivalenciasPrecio.test.js` (nuevo)

**Contratos exactos**

En `precioDinamicoFeria.js` agregar (exportadas):

```js
/**
 * Categoría de la matriz para una procedencia según la tabla de la feria
 * (`equivalenciasProcedencia: { "<procedencia>": "<categoría>" }`). Compara sin mayúsculas ni espacios
 * de borde. Sin tabla, sin entrada o con destino vacío devuelve la procedencia SIN CAMBIOS
 * (compatibilidad: una feria sin equivalencias resuelve igual que antes).
 */
export function categoriaSegunEquivalencias(procedencia, equivalencias) {
  if (clave(procedencia) === "" || !equivalencias || typeof equivalencias !== "object" || Array.isArray(equivalencias)) return procedencia;
  const llave = Object.keys(equivalencias).find((item) => clave(item) === clave(procedencia));
  if (llave === undefined) return procedencia;
  const destino = equivalencias[llave];
  return typeof destino === "string" && destino.trim() !== "" ? destino.trim() : procedencia;
}

/** Categorías de procedencia que usa la matriz (sin las genéricas), en orden de aparición y sin repetir. */
export function categoriasDeMatriz(precios = [], preciosRubros = []) {
  const vistas = new Map();
  for (const fila of reglasParaMatriz(precios, preciosRubros)) {
    for (const categoria of categoriaDeRegla(fila)) {
      if (esGenerico(categoria) || vistas.has(clave(categoria))) continue;
      vistas.set(clave(categoria), categoria);
    }
  }
  return [...vistas.values()];
}
```

En `resultadoPrecioDinamicoFeria` (`:240-260`) reemplazar la línea `:242` por:

```js
  const procedencia = opciones.categoriaCliente ?? opciones.residencia ?? opciones.tipoProcedencia ?? categoriaDelPuesto(puesto, opciones);
  const categoria = categoriaSegunEquivalencias(procedencia, opciones.equivalenciasProcedencia);
```
(el resto de la función usa `categoria` como hoy).

En `precioVenta.js:92`: `{ categoriaCliente: venta?.tipoProcedencia, equivalenciasProcedencia: feria?.equivalenciasProcedencia }`.
En `precioPuesto.js:55` y `:113`: `{ categoriaCliente: venta.tipoProcedencia, equivalenciasProcedencia: feria?.equivalenciasProcedencia }`.
Actualizar el JSDoc de `resultadoPrecioVenta` para mencionar `feria.equivalenciasProcedencia`.

Luego: `cd $WT/app && npm --prefix functions run copiar-compartido`.

**Test 1 (app) — `app/tests/unit/equivalenciaProcedenciaPrecio.test.js`**

```js
// app/tests/unit/equivalenciaProcedenciaPrecio.test.js
// Equivalencias de procedencia (slug vp-equivalencia-procedencia): "Otra Comuna" / "Local" se traducen a la
// categoría de la matriz oficial. Paridad exacta entre el panel (src/lib) y la función (functions/compartido).
import { describe, expect, it } from "vitest";
import { categoriaSegunEquivalencias, categoriasDeMatriz } from "../../src/lib/precioDinamicoFeria.js";
import { resultadoPrecioVenta as precioPanel } from "../../src/lib/precioVenta.js";
import { resultadoPrecioVenta as precioServidor } from "../../functions/compartido/precioVenta.js";
import { resultadoPrecioPuesto, precioPuestoConfigurado } from "../../src/lib/precioPuesto.js";
import { datosMatrizOficial, SECTORES_MATRIZ_OFICIAL } from "../../../seed/fixtures/matrizPreciosOficial.mjs";

const EQUIVALENCIAS = { "Otra Comuna": "Público General", Local: "Residentes Graneros" };
const FERIA_SIN = { ...datosMatrizOficial(), tiposProcedencia: ["Local", "Otra Comuna"] };
const FERIA_CON = { ...FERIA_SIN, equivalenciasProcedencia: EQUIVALENCIAS };
const PROCEDENCIAS = ["Otra Comuna", "otra comuna ", "Local", "Residentes Compañía", "Residentes Graneros", "Público General", "Desconocida", ""];
const FRONTERAS = [1, 2, 3, 156, 157, 158, 159, 196, 197, 224, 225, 226, 233, 297, 298, 299, 380, 381, 382, 567, 568, 569, 706, 707, 708, 999, 1000];
const PUESTOS = SECTORES_MATRIZ_OFICIAL.flatMap(({ nombre, totalPuestos }) =>
  FRONTERAS.filter((n) => n <= totalPuestos).map((numero) => ({ sector: nombre, numero })));
const visible = (r) => ({ aplica: r.aplica === true, precio: r.aplica === true ? r.precio : null });
const venta = (tipoProcedencia, sector) => ({ tipoProcedencia, sectorVenta: sector });

describe("categoriaSegunEquivalencias", () => {
  it("traduce sin distinguir mayúsculas ni espacios de borde", () => {
    expect(categoriaSegunEquivalencias("Otra Comuna", EQUIVALENCIAS)).toBe("Público General");
    expect(categoriaSegunEquivalencias("  otra COMUNA ", EQUIVALENCIAS)).toBe("Público General");
    expect(categoriaSegunEquivalencias("Local", EQUIVALENCIAS)).toBe("Residentes Graneros");
  });
  it("sin tabla, sin entrada o con destino vacío devuelve la procedencia sin cambios", () => {
    expect(categoriaSegunEquivalencias("Otra Comuna", undefined)).toBe("Otra Comuna");
    expect(categoriaSegunEquivalencias("Otra Comuna", null)).toBe("Otra Comuna");
    expect(categoriaSegunEquivalencias("Otra Comuna", ["Público General"])).toBe("Otra Comuna");
    expect(categoriaSegunEquivalencias("Otra Comuna", { Local: "Residentes Graneros" })).toBe("Otra Comuna");
    expect(categoriaSegunEquivalencias("Otra Comuna", { "Otra Comuna": "  " })).toBe("Otra Comuna");
    expect(categoriaSegunEquivalencias(undefined, EQUIVALENCIAS)).toBeUndefined();
    expect(categoriaSegunEquivalencias("", EQUIVALENCIAS)).toBe("");
  });
});

describe("categoriasDeMatriz", () => {
  it("la matriz oficial tiene exactamente sus tres categorías", () => {
    const { precios, preciosRubros } = datosMatrizOficial();
    expect(categoriasDeMatriz(precios, preciosRubros)).toEqual(["Residentes Compañía", "Residentes Graneros", "Público General"]);
  });
  it("la forma legacy preciosRubros aporta las claves de su mapa; sin matriz no hay categorías", () => {
    expect(categoriasDeMatriz([], [{ sector: "A", rubro: "Bazar", precios: { "Otra Comuna": 70000, Local: 60000 } }])).toEqual(["Otra Comuna", "Local"]);
    expect(categoriasDeMatriz(undefined, undefined)).toEqual([]);
    expect(categoriasDeMatriz([{ sector: "A", desde: 1, hasta: 5, precio: 1000 }], [])).toEqual([]);
  });
});

describe("matriz oficial con equivalencias", () => {
  it("Otra Comuna cobra Público General y Local cobra Residentes Graneros", () => {
    expect(visible(precioPanel({ sector: "MOLINO SUR", numero: 1 }, venta("Otra Comuna", "MOLINO SUR"), FERIA_CON))).toEqual({ aplica: true, precio: 130000 });
    expect(visible(precioPanel({ sector: "MOLINO SUR", numero: 1 }, venta("Local", "MOLINO SUR"), FERIA_CON))).toEqual({ aplica: true, precio: 113000 });
    expect(visible(precioPanel({ sector: "TRANQUE", numero: 197 }, venta("Otra Comuna", "TRANQUE"), FERIA_CON))).toEqual({ aplica: true, precio: 65000 });
  });
  it("«no aplica» de la categoría destino se respeta: Estacionamientos no se vende a Otra Comuna", () => {
    expect(visible(precioPanel({ sector: "ESTACIONAMIENTOS", numero: 1 }, venta("Otra Comuna", "ESTACIONAMIENTOS"), FERIA_CON))).toEqual({ aplica: false, precio: null });
    expect(visible(precioPanel({ sector: "ESTACIONAMIENTOS", numero: 1 }, venta("Local", "ESTACIONAMIENTOS"), FERIA_CON))).toEqual({ aplica: true, precio: 150000 });
  });
  it("los huecos de la matriz siguen sin precio", () => {
    expect(visible(precioPanel({ sector: "MOLINO SUR", numero: 158 }, venta("Otra Comuna", "MOLINO SUR"), FERIA_CON))).toEqual({ aplica: false, precio: null });
  });
  it("una categoría de la matriz elegida directamente se cobra igual con o sin tabla", () => {
    expect(visible(precioPanel({ sector: "MOLINO SUR", numero: 1 }, venta("Residentes Compañía", "MOLINO SUR"), FERIA_CON))).toEqual({ aplica: true, precio: 113000 });
  });
  it("una equivalencia hacia una categoría que ya no existe deja el puesto sin precio (nunca cobra otra)", () => {
    const feria = { ...FERIA_SIN, equivalenciasProcedencia: { "Otra Comuna": "Categoría Borrada" } };
    expect(visible(precioPanel({ sector: "MOLINO SUR", numero: 1 }, venta("Otra Comuna", "MOLINO SUR"), feria))).toEqual({ aplica: false, precio: null });
  });
  it("precioPuesto (dashboard y comprobante) usa la misma traducción", () => {
    const puesto = { sector: "MOLINO SUR", numero: 1 };
    expect(precioPuestoConfigurado(puesto, FERIA_CON, venta("Otra Comuna", "MOLINO SUR"))).toBe(130000);
    expect(visible(resultadoPrecioPuesto(puesto, FERIA_CON, venta("Otra Comuna", "MOLINO SUR")))).toEqual({ aplica: true, precio: 130000 });
  });
});

describe("compatibilidad: sin equivalencias el resultado es el de hoy", () => {
  it("Otra Comuna contra la matriz oficial sin tabla no tiene precio", () => {
    expect(visible(precioPanel({ sector: "MOLINO SUR", numero: 1 }, venta("Otra Comuna", "MOLINO SUR"), FERIA_SIN))).toEqual({ aplica: false, precio: null });
  });
  it("tabla ausente, vacía o sin la procedencia: idéntico resultado del resolver", () => {
    for (const p of PUESTOS) {
      for (const procedencia of PROCEDENCIAS) {
        const base = precioPanel(p, venta(procedencia, p.sector), FERIA_SIN);
        expect(precioPanel(p, venta(procedencia, p.sector), { ...FERIA_SIN, equivalenciasProcedencia: {} })).toEqual(base);
        expect(precioPanel(p, venta(procedencia, p.sector), { ...FERIA_SIN, equivalenciasProcedencia: { Ninguna: "Público General" } })).toEqual(base);
      }
    }
  });
});

describe("paridad panel / servidor / precioPuesto con la matriz oficial", () => {
  for (const [nombre, feria] of [["sin equivalencias", FERIA_SIN], ["con equivalencias", FERIA_CON]]) {
    it(`mismo resultado en cada puesto frontera y procedencia (${nombre})`, () => {
      for (const p of PUESTOS) {
        for (const procedencia of PROCEDENCIAS) {
          const v = venta(procedencia, p.sector);
          const panel = visible(precioPanel(p, v, feria));
          expect(visible(precioServidor(p, v, feria)), `${p.sector} ${p.numero} ${procedencia}`).toEqual(panel);
          expect(visible(resultadoPrecioPuesto(p, feria, v)), `${p.sector} ${p.numero} ${procedencia}`).toEqual(panel);
        }
      }
    });
  }
});
```

**Test 2 (funciones) — `app/functions/tests/unit/equivalenciasPrecio.test.js`**

```js
import { describe, it, expect } from "vitest";
import { preciosDeVenta, ErrorVenta } from "../../src/venta/nucleo.js";

const FERIA = {
  precios: [
    { sector: "MOLINO SUR", desde: 1, hasta: 157, paridad: "todos", residencia: "Residentes Graneros", prioridad: 0, precio: 113000 },
    { sector: "MOLINO SUR", desde: 1, hasta: 157, paridad: "todos", residencia: "Público General", prioridad: 0, precio: 130000 },
  ],
  preciosRubros: [],
  equivalenciasProcedencia: { "Otra Comuna": "Público General", Local: "Residentes Graneros" },
};
const PUESTO = { id: "molino_sur_1", numero: 1, sector: "MOLINO SUR", paraPrecio: { numero: 1, sector: "MOLINO SUR" }, precioEsperado: null };

describe("preciosDeVenta con equivalencias de procedencia", () => {
  it("cobra la categoría equivalente", () => {
    expect(preciosDeVenta([PUESTO], { giro: "Bazar", tipoProcedencia: "Otra Comuna" }, FERIA, null)).toEqual([130000]);
    expect(preciosDeVenta([PUESTO], { giro: "Bazar", tipoProcedencia: "Local" }, FERIA, null)).toEqual([113000]);
  });
  it("el precio esperado del panel con la misma tabla coincide", () => {
    expect(preciosDeVenta([{ ...PUESTO, precioEsperado: 130000 }], { giro: "Bazar", tipoProcedencia: "Otra Comuna" }, FERIA, null)).toEqual([130000]);
  });
  it("sin tabla, Otra Comuna no tiene precio (comportamiento anterior)", () => {
    const { equivalenciasProcedencia: _sin, ...feria } = FERIA;
    let error = null;
    try { preciosDeVenta([PUESTO], { giro: "Bazar", tipoProcedencia: "Otra Comuna" }, feria, null); } catch (e) { error = e; }
    expect(error).toBeInstanceOf(ErrorVenta);
    expect(error.codigo).toBe("sin_precio");
  });
});
```

**Verificación**
- Rojo (antes de implementar): `verificar.sh vp-equivalencia-procedencia 1 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npx vitest run tests/unit/equivalenciaProcedenciaPrecio.test.js && npm --prefix functions run test:unit'` → falla (`categoriaSegunEquivalencias is not a function` / `sin_precio`).
- Verde: `verificar.sh vp-equivalencia-procedencia 1 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npx vitest run tests/unit/equivalenciaProcedenciaPrecio.test.js tests/unit/compartidoFunciones.test.js tests/unit/matrizPreciosOficialCompleta.test.js && npm --prefix functions run test:unit && npm --prefix functions run verificar-compartido'`
  → todos los tests verdes y `functions/compartido coincide con src/lib.`

**Criterios de aceptación**: sin tabla el resolver devuelve exactamente lo mismo que antes (test de compatibilidad);
paridad panel/servidor/precioPuesto en todos los puestos frontera de la matriz oficial; copia `compartido/` idéntica.
Commit: `feat(precios): equivalencias de procedencia en el resolver de la matriz`.

## Tarea 2 — Módulo puro `equivalenciasProcedencia.js` (validador, filas editables y prellenado) copiado al servidor

**Archivos**
- `app/src/lib/equivalenciasProcedencia.js` (nuevo)
- `app/functions/scripts/copiarCompartido.mjs` (agregar `"equivalenciasProcedencia.js"` al final de `ENTRADAS`, `:12`)
- `app/functions/compartido/equivalenciasProcedencia.js` (generado con `npm --prefix functions run copiar-compartido`)
- `app/tests/unit/equivalenciasProcedencia.test.js` (nuevo)

**Contrato exacto — `app/src/lib/equivalenciasProcedencia.js`**

```js
// app/src/lib/equivalenciasProcedencia.js
// Tabla de equivalencias por feria: procedencia (lo que guarda el formulario público o la venta, p. ej.
// "Otra Comuna") → categoría de la matriz de precios (p. ej. "Público General").
// Módulo puro (sin Firebase ni React). Lo usan Gestión de ferias (errores y advertencias en pantalla), el
// prellenado de una venta desde una inscripción y la función `adminGuardarEquivalencias` (copia verificada en
// functions/compartido). El precio lo traduce el resolver (`precioDinamicoFeria.js`).
import { categoriaSegunEquivalencias, categoriasDeMatriz } from "./precioDinamicoFeria.js";

export const MAX_EQUIVALENCIAS = 30;
export const MAX_LARGO_PROCEDENCIA = 60;
/** Procedencia que el servidor de inscripciones fija para toda inscripción pública. */
export const PROCEDENCIA_INSCRIPCION = "Otra Comuna";
const FORMA_PROCEDENCIA = /^[\p{L}\p{N}][\p{L}\p{N} ()'-]*$/u;

export const MENSAJES_EQUIVALENCIAS = Object.freeze({
  forma: "Las equivalencias deben ser una tabla de procedencia a categoría.",
  demasiadas: `Puedes definir hasta ${MAX_EQUIVALENCIAS} equivalencias.`,
  sinCategorias: "La matriz de precios guardada no tiene categorías de procedencia: guarda primero la matriz.",
});

const clave = (valor) => (typeof valor === "string" ? valor.trim().toLocaleLowerCase("es-CL") : "");
const esTabla = (valor) => valor !== null && typeof valor === "object" && !Array.isArray(valor);
const tiposDe = (feria) => (Array.isArray(feria?.tiposProcedencia) ? feria.tiposProcedencia : [])
  .filter((tipo) => typeof tipo === "string" && tipo.trim() !== "");

/**
 * Valida la tabla contra la matriz VIGENTE de la feria (`precios`/`preciosRubros`).
 * Devuelve `{ valido, errores, advertencias, equivalencias }`; `equivalencias` va normalizada
 * (procedencia sin espacios de borde y destino con la ortografía de la matriz).
 * Advertencia (no bloquea): cada procedencia de `tiposProcedencia` que no es categoría de la matriz y no
 * tiene equivalencia.
 */
export function validarEquivalenciasProcedencia(entrada, feria = {}) {
  const errores = [];
  const advertencias = [];
  const equivalencias = {};
  if (!esTabla(entrada)) return { valido: false, errores: [MENSAJES_EQUIVALENCIAS.forma], advertencias, equivalencias };
  const pares = Object.entries(entrada);
  if (pares.length > MAX_EQUIVALENCIAS) return { valido: false, errores: [MENSAJES_EQUIVALENCIAS.demasiadas], advertencias, equivalencias };
  const categorias = categoriasDeMatriz(feria?.precios, feria?.preciosRubros);
  const categoriaPorClave = new Map(categorias.map((categoria) => [clave(categoria), categoria]));
  if (pares.length > 0 && categorias.length === 0) errores.push(MENSAJES_EQUIVALENCIAS.sinCategorias);
  const vistas = new Set();
  for (const [procedenciaCruda, destinoCrudo] of pares) {
    const procedencia = procedenciaCruda.trim();
    if (procedencia.length === 0 || procedencia.length > MAX_LARGO_PROCEDENCIA || !FORMA_PROCEDENCIA.test(procedencia)) {
      errores.push(`La procedencia "${procedencia.slice(0, MAX_LARGO_PROCEDENCIA)}" no es válida: usa hasta ${MAX_LARGO_PROCEDENCIA} letras, números, espacios, guiones o paréntesis.`);
      continue;
    }
    if (vistas.has(clave(procedencia))) {
      errores.push(`La procedencia "${procedencia}" está repetida.`);
      continue;
    }
    vistas.add(clave(procedencia));
    if (categoriaPorClave.has(clave(procedencia))) {
      errores.push(`"${procedencia}" ya es una categoría de la matriz: no necesita equivalencia.`);
      continue;
    }
    const destino = typeof destinoCrudo === "string" ? categoriaPorClave.get(clave(destinoCrudo)) : undefined;
    if (destino === undefined) {
      if (categorias.length > 0) errores.push(`La categoría elegida para "${procedencia}" no existe en la matriz de precios vigente.`);
      continue;
    }
    equivalencias[procedencia] = destino;
  }
  const conEquivalencia = new Set(Object.keys(equivalencias).map(clave));
  for (const tipo of tiposDe(feria)) {
    if (categoriaPorClave.has(clave(tipo)) || conEquivalencia.has(clave(tipo))) continue;
    advertencias.push(`La procedencia "${tipo.trim()}" no tiene categoría de la matriz: sus ventas no tendrán precio.`);
  }
  return { valido: errores.length === 0, errores, advertencias, equivalencias };
}

/**
 * Procedencias que se pueden asociar en Gestión de ferias: las de `tiposProcedencia`, las que ya tienen
 * equivalencia y la de las inscripciones públicas, sin las que ya son categoría de la matriz y sin repetir.
 */
export function procedenciasEditables(feria = {}) {
  const categorias = new Set(categoriasDeMatriz(feria?.precios, feria?.preciosRubros).map(clave));
  const guardadas = esTabla(feria?.equivalenciasProcedencia) ? Object.keys(feria.equivalenciasProcedencia) : [];
  const vistas = new Set();
  const filas = [];
  for (const candidata of [...tiposDe(feria), ...guardadas, PROCEDENCIA_INSCRIPCION]) {
    const texto = candidata.trim();
    if (texto === "" || categorias.has(clave(texto)) || vistas.has(clave(texto))) continue;
    vistas.add(clave(texto));
    filas.push(texto);
  }
  return filas;
}

/**
 * Procedencia con que se abre una venta desde una inscripción. Sin tabla de equivalencias, queda igual
 * (comportamiento anterior). Con tabla: si la feria ofrece esa procedencia se deja con la ortografía de la
 * feria; si no, y su equivalencia apunta a una procedencia que la feria ofrece, se usa esa; si no, queda igual.
 */
export function procedenciaParaVenta(procedencia, feria = {}) {
  if (typeof procedencia !== "string" || procedencia.trim() === "") return procedencia;
  const tabla = feria?.equivalenciasProcedencia;
  if (!esTabla(tabla) || Object.keys(tabla).length === 0) return procedencia;
  const tipos = tiposDe(feria);
  const ofrecida = (valor) => tipos.find((tipo) => clave(tipo) === clave(valor));
  const propia = ofrecida(procedencia);
  if (propia !== undefined) return propia;
  return ofrecida(categoriaSegunEquivalencias(procedencia, tabla)) ?? procedencia;
}

/** La venta prellenada desde una inscripción, con la procedencia traducida para esta feria. */
export function ventaPrellenadaConEquivalencia(venta, feria) {
  if (!venta || typeof venta !== "object" || venta.tipoProcedencia === undefined) return venta;
  return { ...venta, tipoProcedencia: procedenciaParaVenta(venta.tipoProcedencia, feria) };
}
```

**Test — `app/tests/unit/equivalenciasProcedencia.test.js`**

```js
// app/tests/unit/equivalenciasProcedencia.test.js
import { describe, expect, it } from "vitest";
import {
  validarEquivalenciasProcedencia, procedenciasEditables, procedenciaParaVenta, ventaPrellenadaConEquivalencia,
  MENSAJES_EQUIVALENCIAS, MAX_EQUIVALENCIAS, PROCEDENCIA_INSCRIPCION,
} from "../../src/lib/equivalenciasProcedencia.js";
import * as copia from "../../functions/compartido/equivalenciasProcedencia.js";
import { ENTRADAS } from "../../functions/scripts/copiarCompartido.mjs";
import { datosMatrizOficial } from "../../../seed/fixtures/matrizPreciosOficial.mjs";

const OFICIAL = { ...datosMatrizOficial(), tiposProcedencia: ["Local", "Otra Comuna"] };

describe("validarEquivalenciasProcedencia contra la matriz oficial", () => {
  it("acepta destinos que existen y normaliza ortografía y espacios", () => {
    const r = validarEquivalenciasProcedencia({ " Otra Comuna ": "público general", Local: "Residentes Graneros" }, OFICIAL);
    expect(r).toEqual({ valido: true, errores: [], advertencias: [], equivalencias: { "Otra Comuna": "Público General", Local: "Residentes Graneros" } });
  });
  it("rechaza un destino que no está en la matriz vigente", () => {
    const r = validarEquivalenciasProcedencia({ "Otra Comuna": "Forasteros" }, OFICIAL);
    expect(r.valido).toBe(false);
    expect(r.errores).toEqual(['La categoría elegida para "Otra Comuna" no existe en la matriz de precios vigente.']);
    expect(r.equivalencias).toEqual({});
  });
  it("advierte (sin bloquear) las procedencias de la feria sin destino", () => {
    const r = validarEquivalenciasProcedencia({ "Otra Comuna": "Público General" }, OFICIAL);
    expect(r.valido).toBe(true);
    expect(r.advertencias).toEqual(['La procedencia "Local" no tiene categoría de la matriz: sus ventas no tendrán precio.']);
  });
  it("una procedencia que ya es categoría no necesita equivalencia ni genera advertencia", () => {
    const feria = { ...OFICIAL, tiposProcedencia: ["Residentes Graneros", "Público General"] };
    expect(validarEquivalenciasProcedencia({}, feria)).toEqual({ valido: true, errores: [], advertencias: [], equivalencias: {} });
    expect(validarEquivalenciasProcedencia({ "residentes graneros": "Público General" }, feria).errores)
      .toEqual(['"residentes graneros" ya es una categoría de la matriz: no necesita equivalencia.']);
  });
  it("rechaza forma, repetidos, nombres inválidos y exceso", () => {
    expect(validarEquivalenciasProcedencia(null, OFICIAL).errores).toEqual([MENSAJES_EQUIVALENCIAS.forma]);
    expect(validarEquivalenciasProcedencia(["x"], OFICIAL).errores).toEqual([MENSAJES_EQUIVALENCIAS.forma]);
    expect(validarEquivalenciasProcedencia({ "Otra Comuna": "Público General", "otra comuna": "Residentes Graneros" }, OFICIAL).errores)
      .toEqual(['La procedencia "otra comuna" está repetida.']);
    expect(validarEquivalenciasProcedencia({ "<script>": "Público General" }, OFICIAL).errores)
      .toEqual(['La procedencia "<script>" no es válida: usa hasta 60 letras, números, espacios, guiones o paréntesis.']);
    expect(validarEquivalenciasProcedencia({ ["a".repeat(61)]: "Público General" }, OFICIAL).valido).toBe(false);
    const muchas = Object.fromEntries(Array.from({ length: MAX_EQUIVALENCIAS + 1 }, (_, i) => [`P${i}`, "Público General"]));
    expect(validarEquivalenciasProcedencia(muchas, OFICIAL).errores).toEqual([MENSAJES_EQUIVALENCIAS.demasiadas]);
    expect(validarEquivalenciasProcedencia({ "Otra Comuna": 5 }, OFICIAL).valido).toBe(false);
  });
  it("sin categorías en la matriz no se puede asociar nada", () => {
    const feria = { precios: [{ sector: "A", desde: 1, hasta: 5, precio: 1000 }], preciosRubros: [], tiposProcedencia: ["Local"] };
    expect(validarEquivalenciasProcedencia({ Local: "Público General" }, feria).errores).toEqual([MENSAJES_EQUIVALENCIAS.sinCategorias]);
  });
});

describe("procedenciasEditables", () => {
  it("tipos de la feria, guardadas y la de inscripciones, sin categorías de la matriz ni repetidos", () => {
    const feria = { ...OFICIAL, tiposProcedencia: ["Local", "Público General", "otra comuna"], equivalenciasProcedencia: { Rural: "Público General" } };
    expect(procedenciasEditables(feria)).toEqual(["Local", "otra comuna", "Rural"]);
    expect(procedenciasEditables({ ...OFICIAL, tiposProcedencia: [] })).toEqual([PROCEDENCIA_INSCRIPCION]);
  });
});

describe("prellenado de la venta desde una inscripción", () => {
  const feriaCategorias = { ...OFICIAL, tiposProcedencia: ["Residentes Compañía", "Residentes Graneros", "Público General"] };
  it("Otra Comuna se abre como la categoría equivalente cuando la feria ofrece categorías", () => {
    const feria = { ...feriaCategorias, equivalenciasProcedencia: { "Otra Comuna": "Público General" } };
    expect(procedenciaParaVenta("Otra Comuna", feria)).toBe("Público General");
    expect(ventaPrellenadaConEquivalencia({ nombrePersona: "X", tipoProcedencia: "Otra Comuna", comunaOrigen: "Rengo" }, feria))
      .toEqual({ nombrePersona: "X", tipoProcedencia: "Público General", comunaOrigen: "Rengo" });
  });
  it("si la feria ofrece la procedencia original, se conserva", () => {
    const feria = { ...OFICIAL, equivalenciasProcedencia: { "Otra Comuna": "Público General" } };
    expect(procedenciaParaVenta("Otra Comuna", feria)).toBe("Otra Comuna");
  });
  it("sin tabla: comportamiento anterior (sin cambios)", () => {
    expect(procedenciaParaVenta("Otra Comuna", feriaCategorias)).toBe("Otra Comuna");
    expect(ventaPrellenadaConEquivalencia({ tipoProcedencia: "Otra Comuna" }, feriaCategorias)).toEqual({ tipoProcedencia: "Otra Comuna" });
    expect(ventaPrellenadaConEquivalencia({ nombrePersona: "X" }, feriaCategorias)).toEqual({ nombrePersona: "X" });
    expect(ventaPrellenadaConEquivalencia(undefined, feriaCategorias)).toBeUndefined();
  });
});

describe("copia al servidor", () => {
  it("está en ENTRADAS y la copia valida igual", () => {
    expect(ENTRADAS).toContain("equivalenciasProcedencia.js");
    const entrada = { "Otra Comuna": "Público General", Local: "Nada" };
    expect(copia.validarEquivalenciasProcedencia(entrada, OFICIAL)).toEqual(validarEquivalenciasProcedencia(entrada, OFICIAL));
  });
});
```

**Verificación**
- Rojo: `verificar.sh vp-equivalencia-procedencia 2 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npx vitest run tests/unit/equivalenciasProcedencia.test.js'` (falla: módulo inexistente).
- Verde: `verificar.sh vp-equivalencia-procedencia 2 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npx vitest run tests/unit/equivalenciasProcedencia.test.js tests/unit/compartidoFunciones.test.js && npm --prefix functions run verificar-compartido'`.

**Criterios**: textos exactos de los mensajes; copia `compartido/` idéntica; sin imports de Firebase/React.
Commit: `feat(precios): validador y prellenado de equivalencias de procedencia`.

## Tarea 3 — Función callable `adminGuardarEquivalencias` (núcleo puro + handler + export)

**Archivos**
- `app/functions/src/equivalencias/nucleo.js` (nuevo, puro)
- `app/functions/src/equivalencias/guardarEquivalencias.js` (nuevo, handler inyectable)
- `app/functions/src/index.js` (export nuevo; no tocar `registrarVenta`)
- `app/functions/tests/unit/equivalencias.test.js` (nuevo)
- `app/functions/tests/integracion/adminGuardarEquivalencias.test.js` (nuevo)

**Contrato — `functions/src/equivalencias/nucleo.js`**

```js
// Núcleo puro de `adminGuardarEquivalencias` (ADR-001). Sin Firebase: solo el código compartido.
// Datos personales: no hay; la bitácora lleva la tabla (configuración), el uid y el correo del operador.
import { validarEquivalenciasProcedencia, MENSAJES_EQUIVALENCIAS } from "../../compartido/equivalenciasProcedencia.js";
import { nombreUsuarioSeguro } from "../../compartido/nombreUsuario.js";

export const PERMISOS_CONFIGURAR = Object.freeze(["gestion_ferias", "configurar_ferias"]);
export const ESTADO_HTTP_ADMIN = Object.freeze({
  no_autorizado: "unauthenticated", sin_permiso: "permission-denied", validacion: "invalid-argument", servicio: "unavailable",
});
export const MENSAJES_ADMIN = Object.freeze({
  no_autorizado: "Inicia sesión para configurar la feria.",
  sin_app_check: "La aplicación no pudo verificarse. Recarga la página.",
  sin_mfa: "Se requiere verificación en dos pasos para configurar la feria.",
  sin_permiso: "No tienes permiso para configurar esta feria.",
  validacion: "Las equivalencias no son válidas.",
  servicio: "El servicio no está disponible. Intenta de nuevo en unos minutos.",
});
const ID_FERIA = /^[A-Za-z0-9_-]{1,128}$/;

export class ErrorAdmin extends Error {
  constructor(codigo, mensaje = MENSAJES_ADMIN[codigo], errores = []) {
    super(mensaje);
    this.name = "ErrorAdmin";
    this.codigo = codigo;
    this.errores = errores;
  }
}

/** Sesión, App Check y segundo factor. Devuelve `{ uid, email }`. */
export function verificarSesionAdmin(request, { exigirMfa, exigirAppCheck }) {
  const auth = request?.auth;
  if (typeof auth?.uid !== "string" || auth.uid === "") throw new ErrorAdmin("no_autorizado");
  if (exigirAppCheck && !request.app) throw new ErrorAdmin("no_autorizado", MENSAJES_ADMIN.sin_app_check);
  if (exigirMfa && !auth.token?.firebase?.sign_in_second_factor) throw new ErrorAdmin("no_autorizado", MENSAJES_ADMIN.sin_mfa);
  return { uid: auth.uid, email: auth.token?.email ?? null };
}

/** `{ feriaId, equivalencias }` y nada más. */
export function validarSolicitudEquivalencias(data) {
  const esObjeto = (v) => v !== null && typeof v === "object" && !Array.isArray(v);
  if (!esObjeto(data) || Object.keys(data).some((k) => !["feriaId", "equivalencias"].includes(k))) {
    throw new ErrorAdmin("validacion");
  }
  if (typeof data.feriaId !== "string" || !ID_FERIA.test(data.feriaId)) throw new ErrorAdmin("validacion");
  if (!esObjeto(data.equivalencias)) throw new ErrorAdmin("validacion", MENSAJES_EQUIVALENCIAS.forma, [MENSAJES_EQUIVALENCIAS.forma]);
  return { feriaId: data.feriaId, equivalencias: data.equivalencias };
}

/** Permiso EXPLÍCITO (no solo rol): devs, o admin activo con gestion_ferias/configurar_ferias y del mismo municipio. */
export function verificarPermisoConfigurar(perfil, feria) {
  if (!perfil || typeof perfil !== "object") throw new ErrorAdmin("sin_permiso");
  if (("activo" in perfil ? perfil.activo === true : true) === false) throw new ErrorAdmin("sin_permiso");
  if (!feria || typeof feria !== "object") throw new ErrorAdmin("sin_permiso");
  if (perfil.rol === "devs") return;
  if (perfil.rol !== "admin") throw new ErrorAdmin("sin_permiso");
  const permisos = Array.isArray(perfil.permisos) ? perfil.permisos : [];
  if (!PERMISOS_CONFIGURAR.some((p) => permisos.includes(p))) throw new ErrorAdmin("sin_permiso");
  const mf = "municipioId" in feria ? feria.municipioId : ("tenantId" in feria ? feria.tenantId : "");
  const mismo = mf === "" || ("municipioId" in perfil && perfil.municipioId === mf) || ("tenantId" in perfil && perfil.tenantId === mf);
  if (!mismo) throw new ErrorAdmin("sin_permiso");
}

/** Valida contra la matriz VIGENTE (leída en la transacción). Lanza `validacion` con todos los errores. */
export function equivalenciasValidadas(equivalencias, feria) {
  const r = validarEquivalenciasProcedencia(equivalencias, feria);
  if (!r.valido) throw new ErrorAdmin("validacion", r.errores[0], r.errores);
  return r;
}

export function equivalenciasGuardadas(feria) {
  const t = feria?.equivalenciasProcedencia;
  return t !== null && typeof t === "object" && !Array.isArray(t) ? t : {};
}

export function mismasEquivalencias(a, b) {
  const ka = Object.keys(a).sort();
  const kb = Object.keys(b).sort();
  return ka.length === kb.length && ka.every((k, i) => k === kb[i] && a[k] === b[k]);
}

export function documentoHistorialEquivalencias({ perfil, uid, email, feriaId, feria, antes, despues, marca }) {
  const detalles = { feriaId };
  if (typeof feria?.nombre === "string") detalles.feriaNombre = feria.nombre;
  Object.assign(detalles, { antes, despues, operacion: "funcion_admin" });
  return {
    tipo: "equivalencias_procedencia_modificadas",
    descripcion: `Equivalencias de procedencia actualizadas (${Object.keys(despues).length})`,
    usuarioEmail: email,
    usuarioNombre: nombreUsuarioSeguro(perfil?.nombre, email),
    usuarioUid: uid,
    timestamp: marca,
    detalles,
  };
}

export function aHttpsErrorAdmin(error, HttpsError) {
  if (error instanceof ErrorAdmin && ESTADO_HTTP_ADMIN[error.codigo]) {
    const details = { codigo: error.codigo };
    if (error.errores.length > 0) details.errores = error.errores;
    return new HttpsError(ESTADO_HTTP_ADMIN[error.codigo], error.message, details);
  }
  return new HttpsError("unavailable", MENSAJES_ADMIN.servicio, { codigo: "servicio" });
}
```

**Contrato — `functions/src/equivalencias/guardarEquivalencias.js`**

```js
// Handler de `adminGuardarEquivalencias` (capa con efectos). Dependencias inyectadas para probar en emulador.
// Lee perfil y feria y escribe la tabla con su bitácora en UNA transacción. Guardar la misma tabla no
// escribe nada (idempotente por valor: un reintento no duplica la bitácora).
import * as N from "./nucleo.js";

export function crearGuardarEquivalencias({ db, FieldValue, HttpsError, log, opciones }) {
  return async function adminGuardarEquivalencias(request) {
    let feriaId = null;
    let uid = null;
    try {
      const sesion = N.verificarSesionAdmin(request, opciones());
      uid = sesion.uid;
      const solicitud = N.validarSolicitudEquivalencias(request?.data);
      feriaId = solicitud.feriaId;
      const feriaRef = db.doc(`ferias/${feriaId}`);
      const resultado = await db.runTransaction(async (tx) => {
        const [perfilSnap, feriaSnap] = await tx.getAll(db.doc(`usuarios/${uid}`), feriaRef);
        const perfil = perfilSnap.exists ? perfilSnap.data() : null;
        const feria = feriaSnap.exists ? feriaSnap.data() : null;
        N.verificarPermisoConfigurar(perfil, feria);
        const v = N.equivalenciasValidadas(solicitud.equivalencias, feria);
        const antes = N.equivalenciasGuardadas(feria);
        if (N.mismasEquivalencias(antes, v.equivalencias)) {
          return { ok: true, cambiado: false, equivalencias: v.equivalencias, advertencias: v.advertencias };
        }
        const marca = FieldValue.serverTimestamp();
        const email = perfil.email ?? sesion.email ?? "";
        tx.update(feriaRef, { equivalenciasProcedencia: v.equivalencias });
        tx.set(db.collection("historial").doc(), N.documentoHistorialEquivalencias({
          perfil, uid, email, feriaId, feria, antes, despues: v.equivalencias, marca,
        }));
        return { ok: true, cambiado: true, equivalencias: v.equivalencias, advertencias: v.advertencias };
      }, { maxAttempts: 5 });
      log.info("equivalencias_guardadas", { feriaId, uid, cambiado: resultado.cambiado, total: Object.keys(resultado.equivalencias).length });
      return resultado;
    } catch (error) {
      if (error instanceof N.ErrorAdmin) log.warn("equivalencias_rechazadas", { codigo: error.codigo, feriaId, uid });
      else log.error("equivalencias_error", { feriaId, uid, tipo: error?.name ?? "desconocido", codigoFirestore: error?.code ?? null });
      throw N.aHttpsErrorAdmin(error, HttpsError);
    }
  };
}
```

**`functions/src/index.js`** — agregar (después de `registrarVenta`, sin modificarlo) y documentar en el comentario de cabecera:

```js
import { crearGuardarEquivalencias } from "./equivalencias/guardarEquivalencias.js";
// MFA de las funciones administrativas (ADR-001: `EXIGIR_MFA`, por defecto true).
const EXIGIR_MFA = defineBoolean("EXIGIR_MFA", { default: true, description: "Exigir segundo factor en las funciones administrativas" });
const manejarEquivalencias = crearGuardarEquivalencias({
  db: getFirestore(), FieldValue, HttpsError, log: logger,
  opciones: () => ({ exigirMfa: EXIGIR_MFA.value() !== false, exigirAppCheck: !enEmulador }),
});
export const adminGuardarEquivalencias = onCall(
  { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 30, memory: "256MiB", maxInstances: 5 },
  (request) => manejarEquivalencias(request),
);
```
(Si al integrar ya existe `EXIGIR_MFA` definido por otro plan, reutilizar esa constante; no definirla dos veces.)

**Test unitario — `functions/tests/unit/equivalencias.test.js`**

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import {
  ErrorAdmin, verificarSesionAdmin, validarSolicitudEquivalencias, verificarPermisoConfigurar, equivalenciasValidadas,
  mismasEquivalencias, documentoHistorialEquivalencias, aHttpsErrorAdmin, MENSAJES_ADMIN,
} from "../../src/equivalencias/nucleo.js";

const FERIA = {
  nombre: "Feria oficial",
  precios: [
    { sector: "MOLINO SUR", desde: 1, hasta: 157, residencia: "Residentes Graneros", precio: 113000 },
    { sector: "MOLINO SUR", desde: 1, hasta: 157, residencia: "Público General", precio: 130000 },
  ],
  tiposProcedencia: ["Local", "Otra Comuna"],
};
const codigo = (fn) => { try { fn(); return "ok"; } catch (e) { expect(e).toBeInstanceOf(ErrorAdmin); return e.codigo; } };
const req = ({ uid = "a", mfa = true, app = true } = {}) => ({
  auth: { uid, token: { email: "a@prueba.invalid", firebase: mfa ? { sign_in_second_factor: "phone" } : {} } },
  app: app ? { appId: "x" } : undefined,
});
const OPC = { exigirMfa: true, exigirAppCheck: true };

describe("sesión", () => {
  it("exige auth, App Check y MFA con mensajes exactos", () => {
    expect(codigo(() => verificarSesionAdmin({}, OPC))).toBe("no_autorizado");
    expect(() => verificarSesionAdmin(req({ app: false }), OPC)).toThrow(MENSAJES_ADMIN.sin_app_check);
    expect(() => verificarSesionAdmin(req({ mfa: false }), OPC)).toThrow(MENSAJES_ADMIN.sin_mfa);
    expect(verificarSesionAdmin(req(), OPC)).toEqual({ uid: "a", email: "a@prueba.invalid" });
    expect(verificarSesionAdmin(req({ mfa: false, app: false }), { exigirMfa: false, exigirAppCheck: false }).uid).toBe("a");
  });
});

describe("solicitud", () => {
  it("solo feriaId y equivalencias", () => {
    expect(validarSolicitudEquivalencias({ feriaId: "f1", equivalencias: {} })).toEqual({ feriaId: "f1", equivalencias: {} });
    expect(codigo(() => validarSolicitudEquivalencias({ feriaId: "f1", equivalencias: {}, extra: 1 }))).toBe("validacion");
    expect(codigo(() => validarSolicitudEquivalencias({ feriaId: "../x", equivalencias: {} }))).toBe("validacion");
    expect(codigo(() => validarSolicitudEquivalencias({ feriaId: "f1", equivalencias: [] }))).toBe("validacion");
    expect(codigo(() => validarSolicitudEquivalencias(null))).toBe("validacion");
  });
});

describe("permiso explícito", () => {
  it("devs sí; admin solo con permiso y del mismo municipio; vendedor, alcalde e inactivos no", () => {
    expect(codigo(() => verificarPermisoConfigurar({ rol: "devs" }, FERIA))).toBe("ok");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "admin", permisos: ["gestion_ferias"] }, FERIA))).toBe("ok");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "admin", permisos: ["configurar_ferias"] }, FERIA))).toBe("ok");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "admin", permisos: [] }, FERIA))).toBe("sin_permiso");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "admin" }, FERIA))).toBe("sin_permiso");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "admin", permisos: ["gestion_ferias"], municipioId: "rancagua" }, { ...FERIA, municipioId: "graneros" }))).toBe("sin_permiso");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "admin", permisos: ["gestion_ferias"], municipioId: "graneros" }, { ...FERIA, municipioId: "graneros" }))).toBe("ok");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "admin", permisos: ["gestion_ferias"], activo: false }, FERIA))).toBe("sin_permiso");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "vendedor", permisos: ["gestion_ferias"] }, FERIA))).toBe("sin_permiso");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "alcalde" }, FERIA))).toBe("sin_permiso");
    expect(codigo(() => verificarPermisoConfigurar({ rol: "devs" }, null))).toBe("sin_permiso");
    expect(codigo(() => verificarPermisoConfigurar(null, FERIA))).toBe("sin_permiso");
  });
});

describe("validación contra la matriz vigente", () => {
  it("destino inexistente: validacion con todos los errores", () => {
    let error = null;
    try { equivalenciasValidadas({ "Otra Comuna": "Forasteros", Local: "Nada" }, FERIA); } catch (e) { error = e; }
    expect(error.codigo).toBe("validacion");
    expect(error.errores).toHaveLength(2);
    expect(error.message).toBe('La categoría elegida para "Otra Comuna" no existe en la matriz de precios vigente.');
  });
  it("válida: devuelve la tabla normalizada y la advertencia de Local", () => {
    expect(equivalenciasValidadas({ "Otra Comuna": "público general" }, FERIA)).toMatchObject({
      equivalencias: { "Otra Comuna": "Público General" },
      advertencias: ['La procedencia "Local" no tiene categoría de la matriz: sus ventas no tendrán precio.'],
    });
  });
});

describe("idempotencia, bitácora y errores HTTP", () => {
  it("mismasEquivalencias compara por valor", () => {
    expect(mismasEquivalencias({ a: "X", b: "Y" }, { b: "Y", a: "X" })).toBe(true);
    expect(mismasEquivalencias({ a: "X" }, { a: "Z" })).toBe(false);
    expect(mismasEquivalencias({}, { a: "X" })).toBe(false);
  });
  it("la bitácora no lleva datos de compradores", () => {
    const d = documentoHistorialEquivalencias({ perfil: { nombre: "Marta" }, uid: "a", email: "a@prueba.invalid", feriaId: "f1", feria: FERIA, antes: {}, despues: { "Otra Comuna": "Público General" }, marca: "M" });
    expect(d).toMatchObject({ tipo: "equivalencias_procedencia_modificadas", usuarioUid: "a", timestamp: "M", detalles: { feriaId: "f1", feriaNombre: "Feria oficial", antes: {}, despues: { "Otra Comuna": "Público General" }, operacion: "funcion_admin" } });
    expect(d.descripcion).toBe("Equivalencias de procedencia actualizadas (1)");
  });
  it("aHttpsErrorAdmin: código del contrato y errores en details; lo desconocido es servicio", () => {
    class H extends Error { constructor(code, message, details) { super(message); this.code = code; this.details = details; } }
    const e = aHttpsErrorAdmin(new ErrorAdmin("validacion", "m", ["m"]), H);
    expect([e.code, e.message, e.details]).toEqual(["invalid-argument", "m", { codigo: "validacion", errores: ["m"] }]);
    expect(aHttpsErrorAdmin(new ErrorAdmin("sin_permiso"), H).details).toEqual({ codigo: "sin_permiso" });
    expect(aHttpsErrorAdmin(new Error("x"), H).details).toEqual({ codigo: "servicio" });
  });
});

describe("index.js publica la función con App Check y MFA", () => {
  it("export, App Check y parámetro EXIGIR_MFA", () => {
    const f = readFileSync(new URL("../../src/index.js", import.meta.url), "utf8");
    expect(f).toMatch(/export const adminGuardarEquivalencias = onCall\(/);
    expect(f).toMatch(/defineBoolean\("EXIGIR_MFA"/);
    expect(f.match(/enforceAppCheck: !enEmulador/g)?.length).toBeGreaterThanOrEqual(2);
  });
});
```

**Test de integración (emulador) — `functions/tests/integracion/adminGuardarEquivalencias.test.js`**

```js
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, limpiarFirestore, sembrar, leer, contar, peticion, codigoDe } from "./entorno.js";
import { crearGuardarEquivalencias } from "../../src/equivalencias/guardarEquivalencias.js";

const FERIA = {
  nombre: "Feria oficial", activa: true, tiposProcedencia: ["Local", "Otra Comuna"],
  precios: [
    { sector: "MOLINO SUR", desde: 1, hasta: 157, paridad: "todos", residencia: "Residentes Graneros", prioridad: 0, precio: 113000 },
    { sector: "MOLINO SUR", desde: 1, hasta: 157, paridad: "todos", residencia: "Público General", prioridad: 0, precio: 130000 },
  ],
  preciosRubros: [],
};
const manejador = (registros = []) => crearGuardarEquivalencias({
  db, FieldValue, HttpsError,
  log: { info: (...a) => registros.push(a), warn: (...a) => registros.push(a), error: (...a) => registros.push(a) },
  opciones: () => ({ exigirMfa: true, exigirAppCheck: true }),
});
const pedir = (uid, equivalencias, extra = {}) => peticion({ uid, data: { feriaId: "f1", equivalencias }, ...extra });

describe("adminGuardarEquivalencias (emulador)", () => {
  beforeEach(async () => {
    await limpiarFirestore();
    await sembrar({
      "ferias/f1": FERIA,
      "ferias/f9": { ...FERIA, municipioId: "rancagua" },
      "usuarios/dev": { uid: "dev", rol: "devs", activo: true, email: "dev@prueba.invalid" },
      "usuarios/admin": { uid: "admin", rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "graneros", nombre: "Marta", email: "admin@prueba.invalid" },
      "usuarios/adminSin": { uid: "adminSin", rol: "admin", activo: true, permisos: ["registrar_ventas"], email: "s@prueba.invalid" },
      "usuarios/vend": { uid: "vend", rol: "vendedor", activo: true, feriasAsignadas: ["f1"], email: "v@prueba.invalid" },
    });
  });

  it("admin con permiso guarda la tabla normalizada con una bitácora en la misma transacción", async () => {
    const r = await manejador()(pedir("admin", { "Otra Comuna": "público general" }));
    expect(r).toEqual({ ok: true, cambiado: true, equivalencias: { "Otra Comuna": "Público General" }, advertencias: ['La procedencia "Local" no tiene categoría de la matriz: sus ventas no tendrán precio.'] });
    expect((await leer("ferias/f1")).equivalenciasProcedencia).toEqual({ "Otra Comuna": "Público General" });
    const historial = (await db.collection("historial").get()).docs.map((d) => d.data());
    expect(historial).toHaveLength(1);
    expect(historial[0]).toMatchObject({ tipo: "equivalencias_procedencia_modificadas", usuarioUid: "admin", detalles: { feriaId: "f1", antes: {}, despues: { "Otra Comuna": "Público General" } } });
  });

  it("guardar la misma tabla no escribe otra bitácora (reintento idempotente)", async () => {
    await manejador()(pedir("admin", { "Otra Comuna": "Público General" }));
    const r = await manejador()(pedir("admin", { "Otra Comuna": "Público General" }));
    expect(r.cambiado).toBe(false);
    expect(await contar("historial")).toBe(1);
  });

  it("destino que no está en la matriz vigente: invalid-argument con errores, sin escribir", async () => {
    let error = null;
    try { await manejador()(pedir("admin", { "Otra Comuna": "Forasteros" })); } catch (e) { error = e; }
    expect(error.code).toBe("invalid-argument");
    expect(error.details).toEqual({ codigo: "validacion", errores: ['La categoría elegida para "Otra Comuna" no existe en la matriz de precios vigente.'] });
    expect((await leer("ferias/f1")).equivalenciasProcedencia).toBeUndefined();
    expect(await contar("historial")).toBe(0);
  });

  it("sin permiso explícito, vendedor, otro municipio o feria inexistente: sin_permiso", async () => {
    expect(await codigoDe(manejador()(pedir("adminSin", {})))).toBe("sin_permiso");
    expect(await codigoDe(manejador()(pedir("vend", {})))).toBe("sin_permiso");
    expect(await codigoDe(manejador()(peticion({ uid: "admin", data: { feriaId: "f9", equivalencias: {} } })))).toBe("sin_permiso");
    expect(await codigoDe(manejador()(peticion({ uid: "dev", data: { feriaId: "nohay", equivalencias: {} } })))).toBe("sin_permiso");
    expect(await contar("historial")).toBe(0);
  });

  it("sin MFA o sin App Check: no_autorizado antes de leer", async () => {
    expect(await codigoDe(manejador()(pedir("admin", {}, { mfa: false })))).toBe("no_autorizado");
    expect(await codigoDe(manejador()(pedir("admin", {}, { app: false })))).toBe("no_autorizado");
  });

  it("devs puede vaciar la tabla (vuelve al comportamiento sin equivalencias)", async () => {
    await manejador()(pedir("dev", { "Otra Comuna": "Público General" }));
    const r = await manejador()(pedir("dev", {}));
    expect(r.cambiado).toBe(true);
    expect((await leer("ferias/f1")).equivalenciasProcedencia).toEqual({});
  });

  it("los logs no llevan la tabla ni correos", async () => {
    const registros = [];
    await manejador(registros)(pedir("admin", { "Otra Comuna": "Público General" }));
    const texto = JSON.stringify(registros);
    expect(texto).not.toContain("admin@prueba.invalid");
    expect(texto).not.toContain("Público General");
  });
});
```

**Verificación**
- Rojo: `verificar.sh vp-equivalencia-procedencia 3 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npm --prefix functions run test:unit'`.
- Verde unit: `verificar.sh vp-equivalencia-procedencia 3 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npm --prefix functions run test:unit'`.
- Verde integración (emulador, bajo flock): `verificar.sh vp-equivalencia-procedencia 3 'bash /tmp/claude-1000/vp-equivalencia-procedencia/funciones-emu.sh'` → incluye los tests existentes de `registrarVenta` (siguen verdes) y los nuevos.

**Criterios**: App Check + MFA + perfil releído + permiso explícito + validación compartida + transacción con bitácora;
errores `HttpsError` con `details.codigo`; logs sin la tabla ni correos. Commit:
`feat(funciones): adminGuardarEquivalencias valida contra la matriz vigente`.

## Tarea 4 — Reglas: `equivalenciasProcedencia` solo la escribe la función; el formulario de feria no la reescribe

**Archivos**
- `app/firestore.rules` (solo el bloque de `ferias/{feriaId}` y `clavesFeriaAutorizadas`; nada del camino de venta)
- `app/src/hooks/useFirestore.js` (`sinVersion`, `:1154-1157`)
- `app/tests/reglas/equivalenciasProcedencia.rules.test.js` (nuevo)

**Cambios exactos**
1. `clavesFeriaAutorizadas()` (`firestore.rules:156-168`): agregar al final de la lista, con comentario
   `// Equivalencias de procedencia: las escribe solo adminGuardarEquivalencias (Admin SDK).` la clave `'equivalenciasProcedencia'`.
2. Junto a `ventaServidorIntacto()` (`:186-189`) agregar:
   ```
    // La tabla de equivalencias no se crea, cambia ni borra desde el navegador (ni devs): la escribe la función.
    function equivalenciasIntactas() {
      return request.resource.data.get('equivalenciasProcedencia', null)
        == (resource == null ? null : resource.data.get('equivalenciasProcedencia', null));
    }
   ```
3. En `allow create` y `allow update` de `ferias/{feriaId}` (`:1028-1036`): agregar `&& equivalenciasIntactas()` después de `ventaServidorIntacto()`.
4. `useFirestore.js` `sinVersion`: `const { tarifaVersion: _version, id: _id, equivalenciasProcedencia: _equivalencias, ...resto } = datos || {};`
   con comentario: «La tabla de equivalencias la escribe solo la función: el formulario nunca reenvía su copia (tx.update fusiona y la conserva).»

**Test — `app/tests/reglas/equivalenciasProcedencia.rules.test.js`**

```js
// app/tests/reglas/equivalenciasProcedencia.rules.test.js
// `ferias/{f}.equivalenciasProcedencia` la escribe solo la Cloud Function adminGuardarEquivalencias (Admin SDK).
// El navegador (admin o devs) no la crea, cambia ni borra, y editar otra cosa de la feria la conserva.
import { describe, it, expect, beforeAll, afterAll, beforeEach, vi } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { doc, setDoc, updateDoc, deleteField } from "firebase/firestore";
import { crearEntorno } from "../helpers/cierre.js";

const puente = vi.hoisted(() => ({ db: null, uid: "admin" }));
vi.mock("../../src/lib/firebase.js", () => ({
  get db() { return puente.db; },
  auth: { get currentUser() { return { uid: puente.uid, email: `${puente.uid}@prueba.invalid` }; } },
}));

const FERIA = "f1";
const EQ = { "Otra Comuna": "Público General" };
let e;
let actualizarFeriaConTarifa;
const sembrarFeria = (extra = {}) => e.sembrar({ [`ferias/${FERIA}`]: { nombre: "Feria sintética", limiteDiario: 10, activa: true, ...extra } });

beforeAll(async () => {
  e = await crearEntorno("equivalencias-procedencia");
  ({ actualizarFeriaConTarifa } = await import("../../src/hooks/useFirestore.js"));
});
afterAll(async () => { await e?.env.cleanup(); });
beforeEach(async () => { await e.limpiar(); puente.db = e.db("admin"); puente.uid = "admin"; });

describe("equivalenciasProcedencia: solo la escribe la función", () => {
  it("admin edita otra cosa de una feria con equivalencias: pasa y se conservan", async () => {
    await sembrarFeria({ equivalenciasProcedencia: EQ });
    await assertSucceeds(updateDoc(doc(e.db("admin"), "ferias", FERIA), { nombre: "Feria renombrada" }));
    expect((await e.leer(`ferias/${FERIA}`)).equivalenciasProcedencia).toEqual(EQ);
  });

  it("admin no puede crear, cambiar ni borrar la tabla", async () => {
    await sembrarFeria();
    await assertFails(updateDoc(doc(e.db("admin"), "ferias", FERIA), { equivalenciasProcedencia: EQ }));
    await sembrarFeria({ equivalenciasProcedencia: EQ });
    await assertFails(updateDoc(doc(e.db("admin"), "ferias", FERIA), { equivalenciasProcedencia: { "Otra Comuna": "Residentes Graneros" } }));
    await assertFails(updateDoc(doc(e.db("admin"), "ferias", FERIA), { equivalenciasProcedencia: deleteField() }));
  });

  it("devs tampoco la escribe desde el navegador", async () => {
    await sembrarFeria({ equivalenciasProcedencia: EQ });
    await assertFails(updateDoc(doc(e.db("dev"), "ferias", FERIA), { equivalenciasProcedencia: {} }));
    await assertSucceeds(updateDoc(doc(e.db("dev"), "ferias", FERIA), { nombre: "Otra" }));
  });

  it("no se crea una feria con equivalencias desde el navegador; sin ellas sí", async () => {
    await assertFails(setDoc(doc(e.db("admin"), "ferias", "nueva1"), { nombre: "Nueva", activa: true, equivalenciasProcedencia: EQ }));
    await assertSucceeds(setDoc(doc(e.db("admin"), "ferias", "nueva2"), { nombre: "Nueva", activa: true }));
  });

  it("el guardado del formulario de feria no reenvía una copia vieja: la tabla del servidor se conserva", async () => {
    await sembrarFeria({ equivalenciasProcedencia: EQ });
    await actualizarFeriaConTarifa(FERIA, { nombre: "Desde el formulario", limiteDiario: 10, activa: true, equivalenciasProcedencia: { "Otra Comuna": "Residentes Graneros" } });
    const feria = await e.leer(`ferias/${FERIA}`);
    expect(feria.nombre).toBe("Desde el formulario");
    expect(feria.equivalenciasProcedencia).toEqual(EQ);
  });
});
```

**Verificación**
- Rojo: `verificar.sh vp-equivalencia-procedencia 4 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && bash /tmp/claude-1000/vp-equivalencia-procedencia/emu-exec.sh firestore "vitest run tests/reglas/equivalenciasProcedencia.rules.test.js"'`
  (falla: «admin edita otra cosa…» y «el guardado del formulario…» por el `hasOnly`).
- Verde: mismo comando sin `--rojo`.
- Sin regresiones: `verificar.sh vp-equivalencia-procedencia 4 'bash /tmp/claude-1000/vp-equivalencia-procedencia/comparar-reglas.sh'` → `IDENTICAS`
  (los fallos de la suite completa son exactamente los de la línea base; el archivo nuevo no aparece entre los fallos).
  Si `comparar-reglas.sh` compara contra `fallos-base.txt` de su `D`, ya apunta a la línea base del paso 0.

**Criterios**: ninguna expresión nueva en el camino de venta; solo 1 función y 2 llamadas en create/update de `ferias`.
Commit: `fix(reglas): equivalencias de procedencia solo por la función y el formulario no las pisa`.

## Tarea 5 — UI: Gestión de ferias (editor), formulario de venta y prellenado desde inscripción

**Archivos**
- `app/src/lib/funcionesCliente.js` (nuevo: cliente único de funciones administrativas)
- `app/src/components/EquivalenciasProcedencia.jsx` (nuevo)
- `app/src/components/GestionFerias.jsx` (montar el editor)
- `app/src/components/GestionPuestos.jsx` (`VentaDrawer` usa equivalencias; prellenado con equivalencia)
- `app/tests/unit/appCheckEnterprise.test.js` (`:83`: permitir `lib/funcionesCliente.js` en la lista de archivos que pueden usar `obtenerAppCheck`)
- `app/tests/unit/equivalenciasProcedenciaUI.test.js` (nuevo)

**Contrato — `app/src/lib/funcionesCliente.js`** (si al integrar ya existe por otro plan, agregar solo
`guardarEquivalenciasFeria` reutilizando su `llamarFuncion`, `funcionesActivas` y `mensajeErrorFuncion`):

```js
// app/src/lib/funcionesCliente.js
// Cliente único de las funciones callable administrativas (ADR-001). La venta sigue en ventaServidorCliente.js.
import { getFunctions, httpsCallable, connectFunctionsEmulator } from "firebase/functions";
import * as baseFirebase from "./firebase.js";
import { REGION_FUNCIONES } from "./ventaServidor.js";

export const MENSAJE_FUNCIONES_INACTIVAS = "Disponible al activar el plan Blaze";
export const MENSAJE_ERROR_FUNCION = "No se pudo conectar con el servidor. Intenta de nuevo en unos minutos.";
export const MENSAJE_SIN_APP_CHECK_ADMIN = "Falta la configuración de seguridad (App Check) para usar el servidor. Avisa al administrador.";

/** Bandera de build `PUBLIC_FUNCIONES_ACTIVAS=true`: sin ella las pantallas que usan funciones quedan deshabilitadas. */
export function funcionesActivas(bandera = import.meta.env.PUBLIC_FUNCIONES_ACTIVAS) {
  return bandera === "true";
}

let instancia = null;
function funciones() {
  if (instancia) return instancia;
  const usarEmuladores = import.meta.env.PUBLIC_USAR_EMULADORES === "true";
  if (!usarEmuladores && !baseFirebase.obtenerAppCheck()) throw new Error(MENSAJE_SIN_APP_CHECK_ADMIN);
  instancia = getFunctions(baseFirebase.default, REGION_FUNCIONES);
  if (usarEmuladores) {
    const host = window.location.hostname === "localhost" ? "127.0.0.1" : window.location.hostname;
    connectFunctionsEmulator(instancia, host, Number(import.meta.env.PUBLIC_EMULADOR_FUNCTIONS_PORT || 5155));
  }
  return instancia;
}

export async function llamarFuncion(nombre, datos) {
  const { data } = await httpsCallable(funciones(), nombre, { timeout: 30000 })(datos);
  return data;
}

/** Con `details.codigo` del contrato, el mensaje del servidor (no lleva datos personales); si no, uno genérico. */
export function mensajeErrorFuncion(error) {
  const codigo = error?.details?.codigo;
  return typeof codigo === "string" && typeof error?.message === "string" && error.message !== ""
    ? error.message
    : MENSAJE_ERROR_FUNCION;
}

export const guardarEquivalenciasFeria = (feriaId, equivalencias) =>
  llamarFuncion("adminGuardarEquivalencias", { feriaId, equivalencias });
```

**Contrato — `app/src/components/EquivalenciasProcedencia.jsx`**

Props: `{ feriaId: string, feria: object (documento GUARDADO), habilitado: boolean, guardar: (feriaId, equivalencias) => Promise<{ equivalencias, advertencias }>, onGuardado?: (equivalencias) => void }`.
Comportamiento exacto:
- `<section aria-labelledby={idTitulo}>` con `<h3 id={idTitulo}>Equivalencias de procedencia</h3>` y el párrafo
  «Indica qué categoría de la matriz de precios corresponde a cada procedencia. Se usa la matriz guardada de la feria.»
- Si `!habilitado`: párrafo visible «Disponible al activar el plan Blaze» (constante `MENSAJE_FUNCIONES_INACTIVAS`),
  selects y botón `disabled`.
- `categorias = categoriasDeMatriz(feria.precios, feria.preciosRubros)`. Si está vacía: párrafo
  «La matriz guardada no tiene categorías de procedencia.» y botón deshabilitado.
- Una fila por `procedenciasEditables(feria)`: `<label htmlFor={id}>` con la procedencia + `<select id={id}>` con
  `<option value="">Sin equivalencia</option>` y una opción por categoría. Valor inicial: `feria.equivalenciasProcedencia[procedencia]` o `""`.
- `tabla` = filas con valor no vacío → `{ procedencia: categoria }`. Advertencias en vivo:
  `validarEquivalenciasProcedencia(tabla, feria).advertencias`, en `<ul role="status" aria-live="polite">`.
- Botón `type="button"` «Guardar equivalencias» (mientras guarda: «Guardando…», `aria-busy="true"`), `min-h-[44px]`,
  foco visible (`focus-visible:ring-2 focus-visible:ring-offset-2`). Al pulsar: valida localmente; si no es válida,
  muestra `errores[0]` en `<p role="alert">`; si lo es, `await guardar(feriaId, v.equivalencias)`; éxito →
  `<p role="status">Equivalencias guardadas.</p>` y `onGuardado(respuesta.equivalencias)`; error →
  `<p role="alert">{mensajeErrorFuncion(error)}</p>` (importar `mensajeErrorFuncion` de `../lib/funcionesCliente.js`).
- Ningún `<form>` anidado (vive dentro del formulario de la feria): solo `type="button"`.
- Colores con contraste ≥ 4.5:1 en claro y oscuro (texto `text-slate-700`/`dark:text-slate-200`, bordes `border-campo`
  como el resto del modal); advertencias con icono + texto (el color nunca es el único portador).

**`GestionFerias.jsx`**: importar `EquivalenciasProcedencia` y `{ funcionesActivas, guardarEquivalenciasFeria }`.
Inmediatamente después del cierre del bloque «Categorías de residente/cliente» (antes de
`{(formData.rubros || []).length > 0 && (formData.tiposProcedencia || []).length > 0 && (`, ~`:2661`):

```jsx
{editingFeria?.id && (
  <EquivalenciasProcedencia
    feriaId={editingFeria.id}
    feria={editingFeria}
    habilitado={funcionesActivas()}
    guardar={guardarEquivalenciasFeria}
    onGuardado={(equivalencias) => setEditingFeria((f) => (f ? { ...f, equivalenciasProcedencia: equivalencias } : f))}
  />
)}
```

**`GestionPuestos.jsx`**:
1. `VentaDrawer` (`:340`): destructurar `feria` y en `:479` y `:504` usar
   `{ precios: preciosRango, preciosRubros, equivalenciasProcedencia: feria?.equivalenciasProcedencia }`.
2. Prellenado (`:1701-1706`): importar `ventaPrellenadaConEquivalencia` de `../lib/equivalenciasProcedencia.js` y usar
   `ventaPrellenadaConEquivalencia(inscripcionAVenta(sinRutCompleto({ ...inscripcionAsignada, ...contactoAsignacion })), feria)`,
   agregando `feria` a las dependencias del `useMemo`.

**Test — `app/tests/unit/equivalenciasProcedenciaUI.test.js`**

```js
// @vitest-environment jsdom
// app/tests/unit/equivalenciasProcedenciaUI.test.js
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { render, screen, cleanup, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

// Sin JSX en los tests (.js): React.createElement, como el resto de la suite.
globalThis.React = React;
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));
vi.mock("firebase/functions", () => ({ getFunctions: vi.fn(), httpsCallable: vi.fn(), connectFunctionsEmulator: vi.fn() }));

const { default: EquivalenciasProcedencia } = await import("../../src/components/EquivalenciasProcedencia.jsx");
const { mensajeErrorFuncion, funcionesActivas, MENSAJE_ERROR_FUNCION } = await import("../../src/lib/funcionesCliente.js");
const { renderToStaticMarkup } = await import("react-dom/server");
const { VentaDrawer } = await import("../../src/components/GestionPuestos.jsx");

const FERIA = {
  tiposProcedencia: ["Local", "Otra Comuna"],
  precios: [
    { sector: "MOLINO SUR", desde: 1, hasta: 157, paridad: "todos", residencia: "Residentes Graneros", prioridad: 0, precio: 113000 },
    { sector: "MOLINO SUR", desde: 1, hasta: 157, paridad: "todos", residencia: "Público General", prioridad: 0, precio: 130000 },
  ],
  preciosRubros: [],
};

afterEach(() => cleanup());

describe("funcionesCliente", () => {
  it("bandera y mensajes", () => {
    expect(funcionesActivas("true")).toBe(true);
    expect(funcionesActivas(undefined)).toBe(false);
    expect(mensajeErrorFuncion({ message: "No tienes permiso para configurar esta feria.", details: { codigo: "sin_permiso" } })).toBe("No tienes permiso para configurar esta feria.");
    expect(mensajeErrorFuncion(new Error("internal"))).toBe(MENSAJE_ERROR_FUNCION);
  });
});

describe("EquivalenciasProcedencia", () => {
  it("una fila etiquetada por procedencia con las categorías de la matriz y la advertencia en texto", () => {
    render(React.createElement(EquivalenciasProcedencia, { feriaId: "f1", feria: FERIA, habilitado: true, guardar: vi.fn() }));
    const local = screen.getByLabelText("Local");
    expect([...local.querySelectorAll("option")].map((o) => o.textContent)).toEqual(["Sin equivalencia", "Residentes Graneros", "Público General"]);
    expect(screen.getByLabelText("Otra Comuna")).toBeTruthy();
    expect(screen.getByText('La procedencia "Local" no tiene categoría de la matriz: sus ventas no tendrán precio.')).toBeTruthy();
  });

  it("guarda la tabla elegida y confirma", async () => {
    const guardar = vi.fn(async (_f, equivalencias) => ({ ok: true, equivalencias, advertencias: [] }));
    const onGuardado = vi.fn();
    render(React.createElement(EquivalenciasProcedencia, { feriaId: "f1", feria: FERIA, habilitado: true, guardar, onGuardado }));
    const u = userEvent.setup();
    await u.selectOptions(screen.getByLabelText("Otra Comuna"), "Público General");
    await u.selectOptions(screen.getByLabelText("Local"), "Residentes Graneros");
    await u.click(screen.getByRole("button", { name: "Guardar equivalencias" }));
    expect(guardar).toHaveBeenCalledWith("f1", { Local: "Residentes Graneros", "Otra Comuna": "Público General" });
    await waitFor(() => expect(screen.getByText("Equivalencias guardadas.")).toBeTruthy());
    expect(onGuardado).toHaveBeenCalledWith({ Local: "Residentes Graneros", "Otra Comuna": "Público General" });
  });

  it("el error del servidor se muestra como alerta con su texto", async () => {
    const guardar = vi.fn(async () => { throw Object.assign(new Error("No tienes permiso para configurar esta feria."), { details: { codigo: "sin_permiso" } }); });
    render(React.createElement(EquivalenciasProcedencia, { feriaId: "f1", feria: FERIA, habilitado: true, guardar }));
    await userEvent.setup().click(screen.getByRole("button", { name: "Guardar equivalencias" }));
    await waitFor(() => expect(screen.getByRole("alert").textContent).toBe("No tienes permiso para configurar esta feria."));
  });

  it("sin la bandera: deshabilitado con el texto de Blaze", () => {
    render(React.createElement(EquivalenciasProcedencia, { feriaId: "f1", feria: FERIA, habilitado: false, guardar: vi.fn() }));
    expect(screen.getByText("Disponible al activar el plan Blaze")).toBeTruthy();
    expect(screen.getByRole("button", { name: "Guardar equivalencias" }).disabled).toBe(true);
    expect(screen.getByLabelText("Local").disabled).toBe(true);
  });
});

describe("integración en el panel", () => {
  it("el formulario de venta cobra Otra Comuna con la categoría equivalente", () => {
    const feria = { ...FERIA, id: "f1", rubros: [], equivalenciasProcedencia: { "Otra Comuna": "Público General" } };
    const html = renderToStaticMarkup(React.createElement(VentaDrawer, {
      puestos: [{ id: "molino_sur_1", numero: 1, sector: "MOLINO SUR", fila: 1, columna: 1, estado: "disponible" }],
      onClose: () => {}, onSave: () => {}, onRemovePuesto: () => {},
      initialData: { nombrePersona: "Persona Sintética", telefono: "9 1234 5678", edad: "34", genero: "Femenino", giro: "Bazar", tipoProcedencia: "Otra Comuna", comunaOrigen: "Rengo" },
      esSobrescritura: false, preciosRango: feria.precios, rubros: [], tiposProcedencia: feria.tiposProcedencia,
      preciosRubros: [], sectores: [], feria, feriaId: "f1",
    }));
    expect(html).toContain("$130.000");
  });

  it("el prellenado desde inscripción y Gestión de ferias usan las equivalencias", () => {
    const puestos = readFileSync(new URL("../../src/components/GestionPuestos.jsx", import.meta.url), "utf8");
    expect(puestos).toMatch(/ventaPrellenadaConEquivalencia\(\s*inscripcionAVenta\(/);
    const ferias = readFileSync(new URL("../../src/components/GestionFerias.jsx", import.meta.url), "utf8");
    expect(ferias).toMatch(/<EquivalenciasProcedencia/);
    expect(ferias).toMatch(/guardar=\{guardarEquivalenciasFeria\}/);
  });
});
```
Nota: si el render de `VentaDrawer` en jsdom exige mocks de `useAuth`/`useFirestore`, copiar los `vi.mock` de
`tests/unit/gestionPuestosRender.test.js:27-52` al inicio del archivo (antes de los `await import`).

**Verificación**
- Rojo: `verificar.sh vp-equivalencia-procedencia 5 --rojo 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npx vitest run tests/unit/equivalenciasProcedenciaUI.test.js'`.
- Verde: `verificar.sh vp-equivalencia-procedencia 5 'cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npx vitest run tests/unit/equivalenciasProcedenciaUI.test.js tests/unit/appCheckEnterprise.test.js tests/unit/gestionPuestosRender.test.js'`.
- Visual (obligatoria por tocar UI): `npm run dev` en `$WT/app` con `PUBLIC_FUNCIONES_ACTIVAS=true` y emuladores; capturas
  del modal «Editar Feria» con la sección (escritorio 1280 y móvil 390, claro y oscuro), recorrido por teclado
  (Tab llega a cada select y al botón, foco visible, Esc sigue cerrando el diálogo), y sin la bandera (texto de Blaze).
  Guardar las capturas en `/tmp/claude-1000/vp-equivalencia-procedencia/capturas/` y registrar
  `verificar.sh vp-equivalencia-procedencia 5 'ls /tmp/claude-1000/vp-equivalencia-procedencia/capturas'`.

**Criterios**: WCAG 2.2 AA (label por select, alertas en texto, foco visible, 44×44 en el botón); sin `<form>` anidado;
sin la bandera la sección se ve deshabilitada con el texto exacto. Commit:
`feat(panel): editor de equivalencias de procedencia y prellenado con equivalencia`.

## Tarea 6 — Verificación final

Todos registrados con `verificar.sh vp-equivalencia-procedencia final '<cmd>'`:

1. `cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npm run test:unit` → verde completo.
2. `cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npm --prefix functions run verificar-compartido` → «functions/compartido coincide con src/lib.»
3. `bash /tmp/claude-1000/vp-equivalencia-procedencia/funciones-emu.sh` → tests unitarios e integración de funciones verdes.
4. `bash /tmp/claude-1000/vp-equivalencia-procedencia/comparar-reglas.sh` → `IDENTICAS` respecto de la línea base (sin fallos nuevos; los tests nuevos de Tarea 4 pasan).
5. `cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106/app && npm run build` → build sin errores.
6. `cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106 && red-team-fuzzer .` → salida 0 (salida 1 = hallazgo alto: corregir).
7. `cd /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106 && universal-pattern-detector --with-semgrep .` → salida 0.
8. `git -C /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106 log --oneline feature/claude-venta-servidor-20261106..HEAD` → 5 commits, uno por tarea, sin atribución a IA.
9. `git -C /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106 diff --stat feature/claude-venta-servidor-20261106..HEAD -- ~/.claude 2>/dev/null; git -C /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106 status --short` → árbol limpio.

Al terminar: `/home/cesar/Dev/scripts/sesion soltar /home/cesar/Dev/muni/.worktrees/vp-equivalencia-procedencia-20261106`.

## Fuera de alcance

- Cambiar el formulario público de inscripción, la API Laravel o la procedencia fija «Otra Comuna» (ramas forasteros).
- Migrar datos: no se escriben equivalencias en ferias existentes ni se modifica el seed (la configuración real la hace Fomento Productivo desde Gestión de ferias, o devs por la función).
- Revalidar o bloquear el guardado de la matriz cuando deja huérfana una equivalencia (hoy queda sin precio = falla segura; la advertencia la muestra el editor). Moverlo a función es parte del plan de matriz/configuración por funciones.
- Mover el resto de la configuración de feria (matriz, sectores, procedencias) a funciones callable.
- Versionar las equivalencias en `ferias/{id}/tarifas` (la bitácora `historial` guarda antes/después).
- Despliegue de funciones, activación de Blaze y de `PUBLIC_FUNCIONES_ACTIVAS` en producción; push, PR y merge.
- Cambios al camino de reglas de venta y a su presupuesto de expresiones.

PLAN_LISTO
