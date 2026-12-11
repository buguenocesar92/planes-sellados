# Plan: catálogo de sectores y puestos por feria, editable desde el panel y guardado por la función callable `adminGuardarSectores`

Repositorio: `muni-graneros/venta-puestos` · slug `vp-catalogo-sectores` · base de referencia: rama
`feature/claude-venta-servidor-20261106` (HEAD `12d0984`, worktree de solo lectura
`/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106`). El constructor trabaja en el worktree que le asigne
el arquitecto jefe, creado **sobre esa rama** (necesita `app/functions/`). En todo el plan, `WT` es la raíz de ese
worktree (`WT=$(git rev-parse --show-toplevel)`) y las rutas `app/...` son relativas a `WT`.

Objetivo: que un `devs` o un `admin` con el permiso `gestion_puestos` edite, por feria, el catálogo de sectores
(nombre, total de puestos, ubicaciones especiales, color de la paleta AA con etiqueta de texto, orden) desde el panel,
y que el cambio lo valide y lo escriba **solo** la Cloud Function callable `adminGuardarSectores` (ADR-001): bloqueos
duros (reducir por debajo de un puesto con registro, pisar un puesto extra, quitar o renombrar un sector con
registros o referenciado por la matriz/agenda), advertencias que exigen confirmación (choques con la matriz de
precios), versión optimista (`sectoresVersion`), registro inmutable por versión y auditoría en `historial`, todo en una
transacción. Blaze NO está activo: nada se despliega; todo se prueba con emuladores.

## Instrucciones al constructor (obligatorias)

- Registrar **cada** verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores <N|final> [--rojo] '<cmd>'`
  (corre en la raíz del worktree: por eso los comandos empiezan con `cd app &&`). TDD por tarea: escribir el test,
  registrar el rojo con `--rojo`, implementar lo mínimo, registrar el verde.
- Commits por tarea con `git commit --only -- <rutas>`; si hay archivos nuevos, antes `git add -- <esas rutas exactas>`
  (nunca `git add -A` ni `git add .`). Mensajes en español, convencionales (`feat(sectores): …`, `test(reglas): …`),
  **sin ninguna atribución a IA** (ni `Co-Authored-By`).
- No se agregan dependencias. Si algo obligara a instalar una, versión exacta verificada con `npm view <pkg>@<ver> version`.
- Sin PII en logs, historial ni mensajes. Nunca credenciales ni `.env` reales en el repo.
- **Emulador**: `127.0.0.1:8380` lo ocupa un contenedor ajeno; no lo toques ni mates procesos ajenos. Antes de la
  Tarea 1 prepara los scripts con config temporal fuera del repo y el candado compartido:
  ```bash
  WT=$(git rev-parse --show-toplevel); D=/tmp/claude-1000/vp-catalogo-sectores; mkdir -p "$D"
  for f in emu-exec.sh funciones-emu.sh comparar-reglas.sh; do
    sed -e "s#/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106#$WT#g" \
        -e "s#/tmp/claude-1000/vp-venta-servidor#$D#g" "/tmp/claude-1000/vp-venta-servidor/$f" > "$D/$f"
  done
  cd "$WT/app" && npm ci && npm --prefix functions ci
  ```
- **Línea base** (antes de tocar código; si algo ya falla, se anota en el commit de la Tarea 1 y NO se arregla):
  ```bash
  bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 1 'cd app && npm run test:unit > /tmp/claude-1000/vp-catalogo-sectores/base-unit.log 2>&1; sed "s/\x1b\[[0-9;]*m//g" /tmp/claude-1000/vp-catalogo-sectores/base-unit.log | grep -E "^ ?(FAIL|×)" | sort -u > /tmp/claude-1000/vp-catalogo-sectores/base-unit-fallos.txt; bash /tmp/claude-1000/vp-catalogo-sectores/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism" > /tmp/claude-1000/vp-catalogo-sectores/base-reglas.log 2>&1; sed "s/\x1b\[[0-9;]*m//g" /tmp/claude-1000/vp-catalogo-sectores/base-reglas.log | grep -E "^ ?FAIL " | sed -E "s/^ ?//" | sort -u > /tmp/claude-1000/vp-catalogo-sectores/fallos-base.txt; wc -l /tmp/claude-1000/vp-catalogo-sectores/*fallos*.txt'
  ```
  `comparar-reglas.sh` (ya copiado) compara contra `fallos-base.txt` y sale 0 solo si las listas son idénticas.

## Diagnóstico

Leído en el worktree de referencia (HEAD `12d0984`):

1. **Dónde viven hoy los sectores.** No hay colección: son el arreglo `ferias/{id}.sectores = [{ nombre, totalPuestos,
   layout?, paridad?, id? }]`. Los escribe el **navegador** desde el diálogo de feria:
   `actualizarSector`/`agregarSector`/`eliminarSector` (`app/src/components/GestionFerias.jsx:1063-1086`; al renombrar
   arrastra `precios`/`preciosRubros` en memoria, al quitar los borra), la UI del editor
   (`GestionFerias.jsx:2109-2175`, inputs sin `<label>`, placeholder «Nombre del sector» / «Cantidad de puestos»,
   botón «Nuevo Sector»), validación `validarConfiguracionFeria` (`GestionFerias.jsx:819`, implementada en
   `app/src/lib/configuracionFeria.js:52-76`: nombre único exacto, `totalPuestos` 0..100000) y escritura con
   `actualizarFeriaConTarifa` (`GestionFerias.jsx:855`). Las Rules solo exigen que `sectores` sea lista ≤ 100
   (`app/firestore.rules:176`) dentro de `clavesFeriaAutorizadas` (`firestore.rules:156-168`); el update de la feria
   está en `firestore.rules:1031-1036`, el create en `:1028-1030`.
2. **Los puestos normales no existen como documentos**: se derivan en memoria. `generarPuestosDesdeSectores` y
   `slugSector` (`app/src/lib/grillaPuestos.js:36-50`): id `<slug>_<n>` con slug
   `nombre.toLowerCase().replace(/\s+/g,"_").replace("sector_","")`; sin sectores, la grilla por defecto Molino 1000 +
   Tranque 233 (`grillaPuestos.js:7-14`, `:70`). `puestoDeGrilla` (`grillaPuestos.js:62-78`) es lo que usa la función
   `registrarVenta` (`app/functions/src/venta/nucleo.js:208`) para no aceptar número ni sector del cliente.
   **Consecuencias**: renombrar un sector cambia los ids de sus puestos (las ventas en `ferias/{f}/puestos/<slug>_<n>`
   quedan huérfanas) y dos nombres con el mismo slug («Sector Norte» y «Norte») chocan.
3. **`puestos`** (`ferias/{f}/puestos/{id}`) nace al vender y conserva ventas y anulaciones (no se borran vendidos ni
   anulados: `firestore.rules:1057-1066`). El id cumple `idDeGrilla` (`firestore.rules:324-328`:
   `^[^/]{1,80}_[1-9][0-9]{0,3}$`) ⇒ **el número de puesto máximo real es 9999**, aunque `configuracionFeria.js:64`
   acepte hasta 100000.
4. **`puestos_extra`** (`ferias/{f}/puestos_extra/{id}`): `agregarNuevoPuesto` (`app/src/hooks/useFirestore.js:1107-1131`)
   crea `<slug>_<total+k>` con número **por encima** del total (`GestionPuestos.jsx:2683-2686`). `usePuestos`
   (`useFirestore.js:1006-1012`) oculta un extra cuya clave `${sector}_${numero}` ya existe en la grilla: si se
   **amplía** el sector hasta el número de un extra, el extra desaparece del panel (y puede venderse dos veces el mismo
   número). Hoy nada lo impide.
5. **Consumidores de `feria.sectores`**: `usePuestos(feriaId, feria?.sectores)` en `GestionPuestos.jsx:1631` y
   `PresentacionGrid.jsx:92`; `sectoresConfig` con valor por defecto en `GestionPuestos.jsx:1667-1670`; botones de
   sector con **paleta inline por índice** (`GestionPuestos.jsx:3549-3568`, el color es lo único que distingue el
   seleccionado además del texto); `esSectorMolino`/`formatearNumeroPuesto` leen `paridad` de la entrada
   (`app/src/lib/sectores.js:27-38`); la matriz exige que `precios[].sector` esté en el catálogo
   (`configuracionFeria.js:152`) y la agenda usa claves `"<sector>:<n>"` (`app/src/lib/agendaPagos.js:6`,
   `configuracionFeria.js:113`).
6. **«Ubicaciones especiales de la matriz»** son texto libre en la regla (`tipoPuesto` desde
   `app/src/components/MatrizPrecios.jsx:77-88`; claves en `app/src/lib/precioDinamicoFeria.js:8-10`) y se comparan
   contra campos de ubicación **del puesto** (`precioDinamicoFeria.js:121-124`), que ningún puesto trae hoy. No hay
   catálogo que diga qué ubicaciones especiales existen por sector: una regla con un nombre mal escrito nunca aplica y
   nadie se entera.
7. **Permisos**: el catálogo funcional constata que los permisos finos (`gestion_puestos`…) «se ven pero no se
   consultan» (`/home/cesar/Dev/reports/muni/ferias-20261106/catalogo-funcional.md:352`). La función debe exigirlo
   explícitamente.
8. **Patrón de función ya construido**: `app/functions/src/index.js:26-38` (onCall v2, `southamerica-west1`,
   `enforceAppCheck: !enEmulador`, `defineBoolean` para MFA), handler con dependencias inyectadas
   (`app/functions/src/venta/registrarVenta.js:10-126`: lecturas antes que escrituras, idempotencia por
   `sha256(uid:clave)`, errores con `codigo` sin `code`, logs sin PII), núcleo puro (`venta/nucleo.js:123-152`
   sesión/perfil/municipio, `:369-374` `aHttpsError`), copia verificada de `src/lib` a `functions/compartido/`
   (`app/functions/scripts/copiarCompartido.mjs:54` lista `ENTRADAS`), cliente callable
   (`app/src/lib/ventaServidorCliente.js:8-24`). Arnés de integración: `app/functions/tests/integracion/entorno.js`
   (`db`, `sembrar`, `limpiarFirestore`, `leer`, `peticion`).
9. **Bitácora**: la lista cerrada de tipos de la regla (`firestore.rules:1489-1497`) y `tipoConfig`
   (`app/src/components/Historial.jsx:63-80`) deben ser iguales (`app/tests/unit/historialCatalogo.test.js:37-41`); el
   grupo «Ferias» del filtro está en `Historial.jsx:221-224`. Las ferias escritas por la función no pasan por esa regla
   (Admin SDK), pero el tipo nuevo debe estar en ambas listas.
10. **Presupuesto de Rules**: el camino de venta (`escrituraPuesto`, cupos, compradores) ya está al límite. Este plan
    solo toca el `create`/`update` de `ferias/{id}` (un `get` de lista y dos comparaciones), dos `match` nuevos con
    `allow write: if false` y un literal más en la lista de tipos de `historial`. Nada en `puestos`, `cupos_diarios` ni
    `compradores`.

**Decisiones de diseño**
- Fuente de verdad: sigue siendo `ferias/{id}.sectores` (todos los consumidores la leen; no se migra a colección). La
  función agrega `color`, `etiqueta`, `especiales` a cada entrada y conserva `layout`, `paridad`, `id`.
- `ferias/{id}.sectoresVersion` (entero) marca una feria **gestionada por la función**: con la marca, las Rules niegan
  al navegador cambiar `sectores` y `sectoresVersion`; sin ella (ferias legadas, sin Blaze) el editor actual sigue
  funcionando. El diálogo de feria deshabilita su editor de sectores cuando `sectoresVersion > 0`.
- Identidad de sector entre versiones: `nombreAnterior` en la solicitud (null = sector nuevo). Renombrar o quitar solo
  se permite si el sector no tiene documentos en `puestos`/`puestos_extra` ni referencias en matriz/agenda (no hay
  cascada: fuera de alcance).
- Orden = orden del arreglo (botones Subir/Bajar; sin arrastrar). Color = clave de una **paleta cerrada** con contraste
  ≥ 4.5:1 con texto blanco; `etiqueta` de 1-3 caracteres obligatoria (sugerida desde el nombre) para que el color no
  sea el único portador.
- Dos fases: si hay advertencias y `confirmarAdvertencias` es false, la función responde
  `{ estado: "requiere_confirmacion", advertencias }` **sin escribir**; el panel muestra la lista y reenvía con
  confirmación.
- Idempotencia: `ferias/{f}/operaciones_admin/{sha256("sectores:"+uid+":"+clave)}` con `requestHash`; versión optimista
  con `versionEsperada`.
- Ocupación real por sector afectado con dos consultas `limit(1)` en la transacción (máximo número en `puestos`,
  mínimo número en `puestos_extra`); índices compuestos declarados en `firestore.indexes.json`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es una sola operación (validar → evaluar impacto → escribir en
  transacción) que sigue el núcleo puro + handler con dependencias inyectadas que ya usa `registrarVenta`; no hay tres
  variantes intercambiables ni acoplamiento probado que justifique Strategy/Command.

## Tarea 1 — Núcleo puro compartido `catalogoSectores.js` (validación, impacto, paleta AA)

**Archivos**
- Nuevo `app/src/lib/catalogoSectores.js` (puro; solo importa `./sectores.js`, `./grillaPuestos.js`, `./precioVenta.js`).
- `app/src/lib/grillaPuestos.js`: exportar `sectoresEfectivos(sectores)` y usarlo dentro de `puestoDeGrilla` (mismo
  comportamiento).
- `app/functions/scripts/copiarCompartido.mjs:54`: agregar `"catalogoSectores.js"` a `ENTRADAS`; luego
  `cd app && npm --prefix functions run copiar-compartido` (deben aparecer `functions/compartido/catalogoSectores.js`
  y `functions/compartido/sectores.js`).
- Nuevo test `app/tests/unit/catalogoSectores.test.js`.

**Contrato exacto** (`app/src/lib/catalogoSectores.js`)
```js
export const LIMITES_SECTORES = Object.freeze({ sectores: 50, nombre: 60, totalPuestos: 9999, etiqueta: 3,
  especiales: 20, nombreEspecial: 60, cantidadEspecial: 999 });
// Fondo = valor real de Tailwind 3.4 (700); texto blanco; contraste ≥ 4.5:1. Clases literales (JIT).
export const PALETA_SECTORES = Object.freeze({
  azul:    Object.freeze({ nombre: "Azul",    fondo: "#1d4ed8", texto: "#ffffff", clases: "bg-blue-700 text-white" }),
  verde:   Object.freeze({ nombre: "Verde",   fondo: "#047857", texto: "#ffffff", clases: "bg-emerald-700 text-white" }),
  ambar:   Object.freeze({ nombre: "Ámbar",   fondo: "#b45309", texto: "#ffffff", clases: "bg-amber-700 text-white" }),
  violeta: Object.freeze({ nombre: "Violeta", fondo: "#6d28d9", texto: "#ffffff", clases: "bg-violet-700 text-white" }),
  rosa:    Object.freeze({ nombre: "Rosa",    fondo: "#be123c", texto: "#ffffff", clases: "bg-rose-700 text-white" }),
  cian:    Object.freeze({ nombre: "Cian",    fondo: "#0e7490", texto: "#ffffff", clases: "bg-cyan-700 text-white" }),
  gris:    Object.freeze({ nombre: "Gris",    fondo: "#334155", texto: "#ffffff", clases: "bg-slate-700 text-white" }),
});
export const COLORES_POR_DEFECTO = Object.freeze(["azul", "violeta", "verde", "ambar", "rosa", "cian"]);
export function etiquetaSugerida(nombre): string
export function estiloSector(sector, indice): { clave: string, clases: string, etiqueta: string }
export function validarCatalogoSectores(lista): { valido: boolean, errores: string[], sectores: SectorSolicitud[] }
export function sectoresEditables(feria): SectorSolicitud[]
export function compararCatalogo(anteriores, nuevos): { errores: string[], agregados: string[], quitados: string[],
  renombrados: Array<{ de: string, a: string }>, cambiosTotal: Array<{ sector: string, antes: number, despues: number }> }
export function sectoresAfectados(comparacion, anteriores): string[]
export function evaluarImpacto({ feria, nuevos, comparacion, ocupacion }):
  { bloqueos: Array<{ codigo: string, mensaje: string }>, advertencias: Array<{ codigo: string, mensaje: string }> }
export function persistirSectores(nuevos, anteriores): Array<object>
// SectorSolicitud = { nombreAnterior: string|null, nombre: string, totalPuestos: number, color: string,
//                     etiqueta: string, especiales: Array<{ nombre: string, cantidad?: number }> }
```
Reglas de implementación:
- `normalizar` = `normalizarNombreSector` de `./sectores.js` (NFD sin marcas, minúsculas, trim).
- `etiquetaSugerida(nombre)`: NFD sin marcas, mayúsculas, separar por `/[^A-Z0-9]+/`, quitar vacíos, quitar la primera
  palabra si es `SECTOR`, conservar palabras con largo > 2 o solo dígitos, inicial de cada una, máximo 3; vacío → `"S"`.
- `estiloSector(sector, indice)`: `clave` = `sector.color` si está en `PALETA_SECTORES`, si no
  `COLORES_POR_DEFECTO[indice % 6]`; `clases` = las de esa clave; `etiqueta` = `sector.etiqueta` en mayúsculas si
  cumple `^[A-Z0-9]{1,3}$` tras `trim().toUpperCase()`, si no `etiquetaSugerida(sector.nombre)`.
- `validarCatalogoSectores(lista)` — mensajes **exactos**, en este orden por sector, acumulados:
  - no arreglo o vacío → `["Debe haber al menos un sector."]` (sale de inmediato); más de 50 →
    `["Puede haber hasta 50 sectores."]` (sale de inmediato).
  - no objeto plano → `El sector N no es válido.` (sigue con el siguiente).
  - clave fuera de `nombreAnterior, nombre, totalPuestos, color, etiqueta, especiales` →
    `El sector N tiene un campo no admitido.`
  - `nombreAnterior` no es `undefined`/`null`/string → `El sector N tiene un sector anterior no válido.`; un mismo
    `nombreAnterior` en dos sectores → `El sector anterior «X» aparece dos veces.`
  - nombre (trim) vacío, no string o > 60 → `El sector N necesita un nombre de hasta 60 caracteres.`; con `/` o `:` →
    `El nombre del sector N no puede llevar «/» ni «:».`; normalizado repetido →
    `El nombre «<nombre trim del repetido>» está repetido (sector N).`; mismo `slugSector` que un sector anterior de la
    lista (sin ser repetido por nombre) → `Los sectores I y N generan el mismo código de puesto («<slug>»): cambia uno de los nombres.`
  - `totalPuestos` no entero en 0..9999 → `El sector N debe tener entre 0 y 9999 puestos.`
  - `color` fuera de la paleta → `El color del sector N no está en la paleta.`
  - `etiqueta` (trim+mayúsculas) no cumple `^[A-Z0-9]{1,3}$` → `La etiqueta del sector N debe tener de 1 a 3 letras o números.`;
    repetida → `La etiqueta «X» está repetida (sector N).`
  - `especiales` (opcional, default `[]`) no arreglo o > 20 →
    `Las ubicaciones especiales del sector N deben ser una lista de hasta 20.`; por cada una (índice K desde 1): no
    objeto o clave fuera de `nombre, cantidad` → `La ubicación especial K del sector N tiene un campo no admitido.`;
    nombre vacío/no string/> 60 → `La ubicación especial K del sector N necesita un nombre de hasta 60 caracteres.`;
    `cantidad` presente y no entero 0..999 →
    `La cantidad de la ubicación especial K del sector N debe ser un entero entre 0 y 999.`; nombre normalizado repetido
    → `La ubicación especial «<nombre trim>» está repetida en el sector N.`
  - `sectores` normalizados: `{ nombreAnterior: string|null, nombre: trim, totalPuestos, color, etiqueta: mayúsculas,
    especiales: [{ nombre: trim, ...(cantidad !== undefined ? { cantidad } : {}) }] }`.
- `sectoresEditables(feria)`: sobre `sectoresEfectivos(feria?.sectores)`, cada entrada →
  `{ nombreAnterior: s.nombre, nombre: s.nombre, totalPuestos: s.totalPuestos, color, etiqueta, especiales }` con
  `color`/`etiqueta` de `estiloSector(s, i)` y `especiales` = copia de `s.especiales` válidos o `[]`.
- `compararCatalogo(anteriores, nuevos)`: `nombreAnterior` que no está en `anteriores` →
  error `El sector anterior «X» no existe en la feria.`; `agregados` = nombres con `nombreAnterior` null; `quitados` =
  anteriores no referenciados (en orden de `anteriores`); `renombrados` = `{ de, a }` si `nombre !== nombreAnterior`;
  `cambiosTotal` = `{ sector: nombreAnterior, antes, despues }` si cambia el total (también para renombrados).
- `sectoresAfectados(comparacion, anteriores)`: nombres de `anteriores` (en su orden) que están en `quitados`, en
  `renombrados[].de` o en `cambiosTotal[].sector`.
- `evaluarImpacto`: `ocupacion[nombre] ?? { maxRegistrado: 0, minExtra: null }`; `anteriores =
  sectoresEfectivos(feria.sectores)`; reglas de matriz = `feria.precios ?? []` más `feria.preciosRubros ?? []`.
  **Bloqueos** recorriendo `anteriores` en orden; para un sector A quitado o renombrado, en este orden:
  1. `sector_con_registros` si `maxRegistrado > 0 || minExtra !== null`:
     `«A» tiene puestos con ventas, anulaciones o puestos extra: no se puede quitar ni renombrar.`
  2. `sector_en_matriz` si K reglas (precios + preciosRubros) tienen `sector === A`:
     `«A» está en K regla(s) de la matriz de precios: cámbialas antes de quitar o renombrar el sector.`
  3. `sector_en_agenda` si algún `agendaPagos[].puestos[]` empieza con `A:`:
     `La agenda de pagos usa puestos de «A»: cámbiala antes de quitar o renombrar el sector.`
  Para un sector conservado (mismo nombre) con total nuevo T, en este orden:
  1. `reduccion_bajo_registro` si `maxRegistrado > T`:
     `No puedes dejar «A» con T puestos: el puesto #<max> tiene una venta o anulación registrada.`
  2. `ampliacion_pisa_extra` si `minExtra !== null && T >= minExtra`:
     `No puedes ampliar «A» hasta T puestos: el puesto extra #<minExtra> ya usa ese número.`
  3. `agenda_fuera_de_rango` para el **primer** puesto `A:n` de la agenda con `n > T`:
     `La agenda de pagos usa el puesto A:n, que dejaría de existir con T puestos.`
  **Advertencias** (con `nuevos` por nombre nuevo), en este orden:
  1. `regla_fuera_de_rango`: por cada `precios[i]` cuyo sector está en `nuevos` y `Number.isInteger(desde) && desde > total`:
     `La regla <i+1> de la matriz («S», desde D) queda fuera de los T puestos del sector.`
  2. `puestos_sin_precio`: `tramosSinPrecio({ ...feria, sectores: nuevos })` de `./precioVenta.js`, solo para sectores
     agregados o con `despues > antes`; mensaje
     `«S» queda sin precio en la matriz para los puestos <tramos>.` con `<tramos>` = los 3 primeros
     `describirTramo` unidos por `, ` y, si hay más, ` y <n> tramo(s) más`.
  3. `especial_sin_precio`: por cada especial de cada sector nuevo sin ninguna regla de `precios` del mismo sector cuya
     ubicación normalizada coincida: `La ubicación especial «E» de «S» no tiene precio en la matriz.`
  4. `ubicacion_fuera_de_catalogo`: por cada `precios[i]` cuyo sector está en `nuevos` y cuya primera ubicación no
     vacía (claves en orden `ubicacion, tipoPuesto, modoPuesto, clasificacion, tipoUbicacion, ubicacionTipo,
     identificador, codigoUbicacion`) no está entre los especiales normalizados del sector:
     `La regla <i+1> de la matriz usa la ubicación «U», que no está en el catálogo de «S».`
- `persistirSectores(nuevos, anteriores)`: por cada nuevo, `{ nombre, totalPuestos, color, etiqueta, especiales }` más
  `layout`, `paridad` e `id` del anterior con `nombre === nombreAnterior` si existen; nunca `nombreAnterior`.
- `grillaPuestos.js`: `export function sectoresEfectivos(sectores) { return !Array.isArray(sectores) || sectores.length === 0 ? SECTORES_POR_DEFECTO : sectores; }`
  y en `puestoDeGrilla` `const lista = sectoresEfectivos(sectores);`.

**Test completo** — `app/tests/unit/catalogoSectores.test.js`
```js
// app/tests/unit/catalogoSectores.test.js — vp-catalogo-sectores, Tarea 1 (no modificar sin el arquitecto).
import { describe, it, expect } from "vitest";
import colores from "tailwindcss/colors.js";
import {
  LIMITES_SECTORES, PALETA_SECTORES, COLORES_POR_DEFECTO, etiquetaSugerida, estiloSector, validarCatalogoSectores,
  sectoresEditables, compararCatalogo, sectoresAfectados, evaluarImpacto, persistirSectores,
} from "../../src/lib/catalogoSectores.js";
import { sectoresEfectivos, puestoDeGrilla } from "../../src/lib/grillaPuestos.js";

const canal = (x) => { const v = x / 255; return v <= 0.03928 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; };
const luminancia = (hex) => {
  const n = parseInt(hex.slice(1), 16);
  const [r, g, b] = [(n >> 16) & 255, (n >> 8) & 255, n & 255].map(canal);
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
};
const contraste = (a, b) => {
  const [claro, oscuro] = [luminancia(a), luminancia(b)].sort((x, y) => y - x);
  return (claro + 0.05) / (oscuro + 0.05);
};
const S = (nombre, totalPuestos, extra = {}) => ({
  nombreAnterior: nombre, nombre, totalPuestos, color: "azul", etiqueta: "A", especiales: [], ...extra,
});
const M = (total, extra = {}) => S("Sector Molino", total, { etiqueta: "M", ...extra });
const T = (total, extra = {}) => S("Sector Tranque", total, { etiqueta: "T", color: "verde", ...extra });
const FERIA = {
  sectores: [{ nombre: "Sector Molino", totalPuestos: 20 }, { nombre: "Sector Tranque", totalPuestos: 5 }],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 20, precio: 5000 },
    { sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 },
  ],
  agendaPagos: [{ id: "b1", fecha: "2026-12-08", cantidad: 1, puestos: ["Sector Molino:12"] }],
};
const LIBRE = { maxRegistrado: 0, minExtra: null };
const OCUPACION_VACIA = { "Sector Molino": LIBRE, "Sector Tranque": LIBRE };
const impacto = (nuevos, ocupacion = OCUPACION_VACIA, feria = FERIA) => {
  const comparacion = compararCatalogo(sectoresEfectivos(feria.sectores), nuevos);
  return evaluarImpacto({ feria, nuevos, comparacion, ocupacion });
};
const errores = (lista) => validarCatalogoSectores(lista).errores;

describe("paleta de sectores (WCAG 2.2 AA)", () => {
  it("cada color es el valor real de Tailwind y tiene contraste ≥ 4.5:1 con su texto", () => {
    expect(Object.keys(PALETA_SECTORES).length).toBeGreaterThanOrEqual(6);
    for (const [clave, c] of Object.entries(PALETA_SECTORES)) {
      const [, tono, grado] = /bg-([a-z]+)-(\d+)/.exec(c.clases);
      expect(colores[tono][grado].toLowerCase(), clave).toBe(c.fondo);
      expect(c.texto).toBe("#ffffff");
      expect(c.clases).toContain("text-white");
      expect(typeof c.nombre).toBe("string");
      expect(contraste(c.fondo, c.texto), clave).toBeGreaterThanOrEqual(4.5);
    }
  });
  it("los colores por defecto son 6, distintos y de la paleta", () => {
    expect(COLORES_POR_DEFECTO).toHaveLength(6);
    expect(new Set(COLORES_POR_DEFECTO).size).toBe(6);
    for (const c of COLORES_POR_DEFECTO) expect(PALETA_SECTORES[c]).toBeTruthy();
  });
  it("el tope de puestos coincide con el id de grilla (4 dígitos)", () => {
    expect(LIMITES_SECTORES.totalPuestos).toBe(9999);
    expect(LIMITES_SECTORES.sectores).toBe(50);
  });
});

describe("etiqueta y estilo", () => {
  it.each([
    ["Sector Molino", "M"], ["Sector Tranque", "T"], ["Juegos de entretención", "JE"], ["Zona Ñandú Norte", "ZNN"],
    ["Artesanía y Gastronomía Local Sur", "AGL"], ["42 Norte", "4N"], ["   ", "S"], ["Sector", "S"],
  ])("etiquetaSugerida(%j) = %j", (nombre, esperada) => {
    expect(etiquetaSugerida(nombre)).toBe(esperada);
  });
  it("estiloSector usa el color y la etiqueta guardados, o los por defecto si no sirven", () => {
    expect(estiloSector({ nombre: "Sector Molino", color: "verde", etiqueta: "mo" }, 0))
      .toEqual({ clave: "verde", clases: PALETA_SECTORES.verde.clases, etiqueta: "MO" });
    expect(estiloSector({ nombre: "Sector Tranque" }, 1))
      .toEqual({ clave: COLORES_POR_DEFECTO[1], clases: PALETA_SECTORES[COLORES_POR_DEFECTO[1]].clases, etiqueta: "T" });
    expect(estiloSector({ nombre: "Sector Molino", color: "#ff0000", etiqueta: "ABCD" }, 7))
      .toEqual({ clave: COLORES_POR_DEFECTO[1], clases: PALETA_SECTORES[COLORES_POR_DEFECTO[1]].clases, etiqueta: "M" });
  });
});

describe("validarCatalogoSectores", () => {
  it("un catálogo válido sale normalizado", () => {
    const r = validarCatalogoSectores([
      { nombreAnterior: "Sector Molino", nombre: "  Sector Molino ", totalPuestos: 20, color: "azul", etiqueta: " m ",
        especiales: [{ nombre: " Estacionamientos ", cantidad: 4 }, { nombre: "Ambulantes" }] },
      { nombre: "Nuevo", totalPuestos: 0, color: "rosa", etiqueta: "N" },
    ]);
    expect(r).toEqual({
      valido: true,
      errores: [],
      sectores: [
        { nombreAnterior: "Sector Molino", nombre: "Sector Molino", totalPuestos: 20, color: "azul", etiqueta: "M",
          especiales: [{ nombre: "Estacionamientos", cantidad: 4 }, { nombre: "Ambulantes" }] },
        { nombreAnterior: null, nombre: "Nuevo", totalPuestos: 0, color: "rosa", etiqueta: "N", especiales: [] },
      ],
    });
  });
  it("lista vacía o demasiado larga", () => {
    expect(errores([])).toEqual(["Debe haber al menos un sector."]);
    expect(errores("x")).toEqual(["Debe haber al menos un sector."]);
    const muchos = Array.from({ length: 51 }, (_, i) => S(`Sector ${i}`, 1, { etiqueta: `E${i}`.slice(0, 3) }));
    expect(errores(muchos)).toEqual(["Puede haber hasta 50 sectores."]);
  });
  it.each([
    [[null], "El sector 1 no es válido."],
    [[S("", 5)], "El sector 1 necesita un nombre de hasta 60 caracteres."],
    [[S("x".repeat(61), 5)], "El sector 1 necesita un nombre de hasta 60 caracteres."],
    [[S("A/B", 5)], "El nombre del sector 1 no puede llevar «/» ni «:»."],
    [[S("A:B", 5)], "El nombre del sector 1 no puede llevar «/» ni «:»."],
    [[S("Sector Mólino", 5), S("sector molino ", 5, { etiqueta: "B", nombreAnterior: null })], "El nombre «sector molino» está repetido (sector 2)."],
    [[S("Sector Norte", 5), S("Norte", 5, { etiqueta: "B" })], "Los sectores 1 y 2 generan el mismo código de puesto («norte»): cambia uno de los nombres."],
    [[S("A", 10000)], "El sector 1 debe tener entre 0 y 9999 puestos."],
    [[S("A", 2.5)], "El sector 1 debe tener entre 0 y 9999 puestos."],
    [[S("A", "10")], "El sector 1 debe tener entre 0 y 9999 puestos."],
    [[S("A", -1)], "El sector 1 debe tener entre 0 y 9999 puestos."],
    [[S("A", 5, { color: "#fff" })], "El color del sector 1 no está en la paleta."],
    [[S("A", 5, { etiqueta: "ABCD" })], "La etiqueta del sector 1 debe tener de 1 a 3 letras o números."],
    [[S("A", 5, { etiqueta: "a-" })], "La etiqueta del sector 1 debe tener de 1 a 3 letras o números."],
    [[S("A", 5, { etiqueta: "m" }), S("B", 5, { etiqueta: "M" })], "La etiqueta «M» está repetida (sector 2)."],
    [[S("A", 5, { foo: 1 })], "El sector 1 tiene un campo no admitido."],
    [[S("A", 5, { nombreAnterior: 5 })], "El sector 1 tiene un sector anterior no válido."],
    [[S("A", 5), S("B", 5, { etiqueta: "B", nombreAnterior: "A" })], "El sector anterior «A» aparece dos veces."],
    [[S("A", 5, { especiales: "x" })], "Las ubicaciones especiales del sector 1 deben ser una lista de hasta 20."],
    [[S("A", 5, { especiales: Array.from({ length: 21 }, (_, i) => ({ nombre: `U${i}` })) })], "Las ubicaciones especiales del sector 1 deben ser una lista de hasta 20."],
    [[S("A", 5, { especiales: [{ nombre: "" }] })], "La ubicación especial 1 del sector 1 necesita un nombre de hasta 60 caracteres."],
    [[S("A", 5, { especiales: [{ nombre: "U", cantidad: 1000 }] })], "La cantidad de la ubicación especial 1 del sector 1 debe ser un entero entre 0 y 999."],
    [[S("A", 5, { especiales: [{ nombre: "U", otra: 1 }] })], "La ubicación especial 1 del sector 1 tiene un campo no admitido."],
    [[S("A", 5, { especiales: [{ nombre: "Estacionamientos" }, { nombre: " estacionamientos" }] })], "La ubicación especial «estacionamientos» está repetida en el sector 1."],
  ])("error %#", (lista, mensaje) => {
    const r = validarCatalogoSectores(lista);
    expect(r.valido).toBe(false);
    expect(r.errores).toContain(mensaje);
  });
});

describe("sectoresEfectivos y grilla (regresión)", () => {
  it("sin sectores usa la grilla por defecto y puestoDeGrilla no cambia", () => {
    expect(sectoresEfectivos(undefined).map((s) => [s.nombre, s.totalPuestos])).toEqual([["Sector Molino", 1000], ["Sector Tranque", 233]]);
    expect(sectoresEfectivos([]).length).toBe(2);
    const propios = [{ nombre: "A", totalPuestos: 1 }];
    expect(sectoresEfectivos(propios)).toBe(propios);
    expect(puestoDeGrilla(undefined, "molino_1000")?.sector).toBe("Sector Molino");
    expect(puestoDeGrilla(undefined, "tranque_234")).toBeNull();
  });
});

describe("sectoresEditables", () => {
  it("parte de lo guardado y completa color y etiqueta", () => {
    const feria = { sectores: [
      { nombre: "Sector Molino", totalPuestos: 20, paridad: true },
      { nombre: "Gastro", totalPuestos: 3, color: "rosa", etiqueta: "G", especiales: [{ nombre: "Carro", cantidad: 2 }] },
    ] };
    expect(sectoresEditables(feria)).toEqual([
      { nombreAnterior: "Sector Molino", nombre: "Sector Molino", totalPuestos: 20, color: COLORES_POR_DEFECTO[0], etiqueta: "M", especiales: [] },
      { nombreAnterior: "Gastro", nombre: "Gastro", totalPuestos: 3, color: "rosa", etiqueta: "G", especiales: [{ nombre: "Carro", cantidad: 2 }] },
    ]);
  });
  it("feria sin sectores: la grilla por defecto", () => {
    expect(sectoresEditables({}).map((s) => [s.nombreAnterior, s.totalPuestos, s.color, s.etiqueta])).toEqual([
      ["Sector Molino", 1000, COLORES_POR_DEFECTO[0], "M"], ["Sector Tranque", 233, COLORES_POR_DEFECTO[1], "T"],
    ]);
  });
});

describe("compararCatalogo y sectoresAfectados", () => {
  const anteriores = [{ nombre: "Sector Molino", totalPuestos: 20 }, { nombre: "Sector Tranque", totalPuestos: 5 }, { nombre: "Gastro", totalPuestos: 3 }];
  it("agregados, quitados, renombrados y cambios de total", () => {
    const comparacion = compararCatalogo(anteriores, [
      M(15), { ...T(5), nombre: "Tranque Norte" }, S("Nuevo", 4, { nombreAnterior: null, etiqueta: "N" }),
    ]);
    expect(comparacion).toEqual({
      errores: [], agregados: ["Nuevo"], quitados: ["Gastro"],
      renombrados: [{ de: "Sector Tranque", a: "Tranque Norte" }],
      cambiosTotal: [{ sector: "Sector Molino", antes: 20, despues: 15 }],
    });
    expect(sectoresAfectados(comparacion, anteriores)).toEqual(["Sector Molino", "Sector Tranque", "Gastro"]);
  });
  it("un sector anterior que no existe es un error", () => {
    expect(compararCatalogo(anteriores, [S("Fantasma", 1)]).errores).toEqual(["El sector anterior «Fantasma» no existe en la feria."]);
  });
});

describe("evaluarImpacto: bloqueos", () => {
  it("sin cambios no hay nada", () => {
    expect(impacto([M(20), T(5)])).toEqual({ bloqueos: [], advertencias: [] });
  });
  it("no se reduce por debajo de un puesto con registro ni de la agenda", () => {
    const r = impacto([M(10), T(5)], { ...OCUPACION_VACIA, "Sector Molino": { maxRegistrado: 15, minExtra: null } });
    expect(r.bloqueos).toEqual([
      { codigo: "reduccion_bajo_registro", mensaje: "No puedes dejar «Sector Molino» con 10 puestos: el puesto #15 tiene una venta o anulación registrada." },
      { codigo: "agenda_fuera_de_rango", mensaje: "La agenda de pagos usa el puesto Sector Molino:12, que dejaría de existir con 10 puestos." },
    ]);
  });
  it("reducir justo hasta el último registrado sí se puede", () => {
    expect(impacto([M(15), T(5)], { "Sector Molino": { maxRegistrado: 15, minExtra: null } })).toEqual({ bloqueos: [], advertencias: [] });
  });
  it("ampliar hasta el número de un puesto extra se bloquea", () => {
    expect(impacto([M(20), T(8)], { "Sector Tranque": { maxRegistrado: 0, minExtra: 6 } }).bloqueos).toEqual([
      { codigo: "ampliacion_pisa_extra", mensaje: "No puedes ampliar «Sector Tranque» hasta 8 puestos: el puesto extra #6 ya usa ese número." },
    ]);
    expect(impacto([M(20), T(5)], { "Sector Tranque": { maxRegistrado: 0, minExtra: 6 } }).bloqueos).toEqual([]);
  });
  it("renombrar un sector de la matriz se bloquea", () => {
    expect(impacto([M(20), { ...T(5), nombre: "Tranque Norte" }])).toEqual({
      bloqueos: [{ codigo: "sector_en_matriz", mensaje: "«Sector Tranque» está en 1 regla(s) de la matriz de precios: cámbialas antes de quitar o renombrar el sector." }],
      advertencias: [],
    });
  });
  it("quitar un sector con registros, matriz y agenda: los tres motivos", () => {
    expect(impacto([T(5)], { "Sector Molino": { maxRegistrado: 3, minExtra: null } }).bloqueos).toEqual([
      { codigo: "sector_con_registros", mensaje: "«Sector Molino» tiene puestos con ventas, anulaciones o puestos extra: no se puede quitar ni renombrar." },
      { codigo: "sector_en_matriz", mensaje: "«Sector Molino» está en 1 regla(s) de la matriz de precios: cámbialas antes de quitar o renombrar el sector." },
      { codigo: "sector_en_agenda", mensaje: "La agenda de pagos usa puestos de «Sector Molino»: cámbiala antes de quitar o renombrar el sector." },
    ]);
  });
});

describe("evaluarImpacto: advertencias (choques con la matriz)", () => {
  it("regla fuera de rango, especial sin precio y ubicación fuera del catálogo", () => {
    const feria = {
      sectores: [{ nombre: "Sector Molino", totalPuestos: 20 }, { nombre: "Sector Tranque", totalPuestos: 5 }],
      precios: [
        { sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 },
        { sector: "Sector Molino", desde: 25, hasta: "final", precio: 6000 },
        { sector: "Sector Molino", tipoPuesto: "Ambulantes", precio: 2000 },
      ],
      agendaPagos: [],
    };
    const r = impacto([M(20, { especiales: [{ nombre: "Estacionamientos" }] }), T(5)], OCUPACION_VACIA, feria);
    expect(r.bloqueos).toEqual([]);
    expect(r.advertencias).toEqual([
      { codigo: "regla_fuera_de_rango", mensaje: "La regla 2 de la matriz («Sector Molino», desde 25) queda fuera de los 20 puestos del sector." },
      { codigo: "especial_sin_precio", mensaje: "La ubicación especial «Estacionamientos» de «Sector Molino» no tiene precio en la matriz." },
      { codigo: "ubicacion_fuera_de_catalogo", mensaje: "La regla 3 de la matriz usa la ubicación «Ambulantes», que no está en el catálogo de «Sector Molino»." },
    ]);
  });
  it("ampliar o agregar deja puestos sin precio", () => {
    expect(impacto([M(25), T(5)])).toEqual({
      bloqueos: [],
      advertencias: [{ codigo: "puestos_sin_precio", mensaje: "«Sector Molino» queda sin precio en la matriz para los puestos 21 a 25." }],
    });
    expect(impacto([M(20), T(5), S("Nuevo", 4, { nombreAnterior: null, etiqueta: "N", color: "rosa" })]).advertencias).toEqual([
      { codigo: "puestos_sin_precio", mensaje: "«Nuevo» queda sin precio en la matriz para los puestos 1 a 4." },
    ]);
  });
});

describe("persistirSectores", () => {
  it("conserva layout, paridad e id del anterior y no guarda nombreAnterior", () => {
    const anteriores = [{ nombre: "Sector Molino", totalPuestos: 20, paridad: true, layout: { filas: 0, columnas: 0 }, id: "molino" }];
    expect(persistirSectores([M(25, { color: "verde" }), S("Nuevo", 4, { nombreAnterior: null, etiqueta: "N" })], anteriores)).toEqual([
      { nombre: "Sector Molino", totalPuestos: 25, color: "verde", etiqueta: "M", especiales: [], paridad: true, layout: { filas: 0, columnas: 0 }, id: "molino" },
      { nombre: "Nuevo", totalPuestos: 4, color: "azul", etiqueta: "N", especiales: [] },
    ]);
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 1 --rojo 'cd app && npx vitest run tests/unit/catalogoSectores.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 1 'cd app && npx vitest run tests/unit/catalogoSectores.test.js tests/unit && node functions/scripts/copiarCompartido.mjs --verificar'
```
Salida esperada: rojo por módulo inexistente; verde con `catalogoSectores.test.js` pasando, el resto de `tests/unit`
sin fallos nuevos frente a `base-unit-fallos.txt`, y `functions/compartido coincide con src/lib.`

**Criterios de aceptación**: módulo puro sin Firebase/React; `functions/compartido/` contiene la copia byte a byte;
`puestoDeGrilla` sin cambio de comportamiento. Commit: `feat(sectores): núcleo puro del catálogo de sectores con paleta AA`.

## Tarea 2 — Función callable `adminGuardarSectores` (núcleo + handler + export)

**Archivos**
- Nuevo `app/functions/src/sectores/nucleo.js` (puro: `node:crypto` y `../../compartido/*`).
- Nuevo `app/functions/src/sectores/guardarSectores.js` (handler con dependencias inyectadas).
- `app/functions/src/index.js`: exportar `adminGuardarSectores`.
- Nuevos tests `app/functions/tests/unit/sectores.test.js` y `app/functions/tests/integracion/adminGuardarSectores.test.js`.

**Contrato `nucleo.js`**
```js
export const ESTADO_HTTP_SECTORES = Object.freeze({ no_autorizado: "unauthenticated", sin_permiso: "permission-denied",
  validacion: "invalid-argument", configuracion_desactualizada: "aborted", idempotencia_conflicto: "aborted",
  catalogo_bloqueado: "failed-precondition", servicio: "unavailable" });
export const MENSAJES_SECTORES = Object.freeze({
  no_autorizado: "Inicia sesión para editar los sectores.",
  sin_permiso: "No tienes permiso para editar los sectores de esta feria.",
  validacion: "Los datos de los sectores no son válidos.",
  configuracion_desactualizada: "Otra persona cambió los sectores de esta feria. Recarga para ver la versión vigente.",
  idempotencia_conflicto: "Este intento ya se usó con otros datos. Cierra el editor y vuelve a intentarlo.",
  catalogo_bloqueado: "El cambio de sectores no se puede guardar.",
  servicio: "El servicio no está disponible. Intenta de nuevo en unos minutos.",
});
export class ErrorSectores extends Error { constructor(codigo, mensaje = MENSAJES_SECTORES[codigo], extra = undefined) }
  // name "ErrorSectores", this.codigo, this.extra; SIN propiedad `code`.
export function verificarSesionAdmin(request, { exigirMfa, exigirAppCheck }): { uid, email }
  // sin uid → no_autorizado (mensaje por defecto); exigirAppCheck && !request.app →
  // "La aplicación no pudo verificarse. Recarga la página."; exigirMfa && !token.firebase.sign_in_second_factor →
  // "Se requiere verificación en dos pasos para editar los sectores."
export function verificarPermisoSectores(perfil, feria): void
  // sin perfil/feria → sin_permiso; activo = ("activo" in perfil) ? perfil.activo === true : true;
  // rol "devs" activo → ok (cualquier municipio); rol "admin" activo con Array.isArray(permisos) &&
  // permisos.includes("gestion_puestos") y mismo municipio (mismo criterio que venta/nucleo.js:146-150) → ok;
  // todo lo demás → sin_permiso.
export function validarSolicitudSectores(data): { feriaId, idempotencyKey, versionEsperada, confirmarAdvertencias, sectores }
  // objeto plano; claves permitidas exactas feriaId, idempotencyKey, versionEsperada, confirmarAdvertencias, sectores;
  // clave extra con nombre /^[A-Za-z][A-Za-z0-9_]{0,39}$/ → "Dato no válido en la solicitud: <clave>.", si no
  // MENSAJES_SECTORES.validacion; feriaId /^[A-Za-z0-9_-]{1,128}$/; idempotencyKey /^[A-Za-z0-9_-]{16,128}$/;
  // versionEsperada entero ≥ 0; confirmarAdvertencias boolean opcional (default false); sectores con
  // validarCatalogoSectores → si inválido ErrorSectores("validacion", errores[0], { errores }).
export function idOperacionSectores(uid, clave): string   // sha256(`sectores:${uid}:${clave}`) hex
export function hashSolicitudSectores(solicitud): string  // sha256 JSON canónico de {feriaId, versionEsperada, confirmarAdvertencias, sectores}
export function documentoHistorialSectores({ perfil, uid, email, feriaId, feria, version, comparacion, marca }): object
export function aHttpsErrorSectores(error, HttpsError): HttpsError
  // ErrorSectores con código conocido → new HttpsError(ESTADO_HTTP_SECTORES[c], message, { codigo: c, ...(extra ?? {}) });
  // cualquier otro → new HttpsError("unavailable", MENSAJES_SECTORES.servicio, { codigo: "servicio" }).
```

**Contrato `guardarSectores.js`** — `export function crearAdminGuardarSectores({ db, FieldValue, HttpsError, log, opciones })`
devuelve `async (request) => respuesta`. Orden obligatorio:
1. `verificarSesionAdmin(request, opciones())`; `validarSolicitudSectores(request?.data)`; `opId`; `requestHash`.
2. `db.runTransaction(async (tx) => { … }, { maxAttempts: 5 })`:
   a. `tx.getAll(usuarios/{uid}, ferias/{feriaId}, ferias/{feriaId}/operaciones_admin/{opId})`.
   b. `verificarPermisoSectores(perfil, feria)`.
   c. op existente: mismo `requestHash` → `{ ...op.respuesta, idempotentReplay: true }`; distinto →
      `ErrorSectores("idempotencia_conflicto")`.
   d. `versionActual = Number.isInteger(feria.sectoresVersion) ? feria.sectoresVersion : 0`; distinto de
      `versionEsperada` → `ErrorSectores("configuracion_desactualizada")`.
   e. `anteriores = sectoresEfectivos(feria.sectores)`; `comparacion = compararCatalogo(anteriores, solicitud.sectores)`;
      errores → `ErrorSectores("validacion", errores[0], { errores })`.
   f. Por cada nombre de `sectoresAfectados(comparacion, anteriores)`, en paralelo (`Promise.all`), dos lecturas:
      `tx.get(db.collection(\`ferias/${feriaId}/puestos\`).where("sector", "==", n).orderBy("numero", "desc").limit(1))`
      y lo mismo en `puestos_extra` con `orderBy("numero", "asc")`; `ocupacion[n] = { maxRegistrado: entero del
      primero o 0, minExtra: entero del primero o null }`.
   g. `evaluarImpacto(...)`; bloqueos → `ErrorSectores("catalogo_bloqueado", bloqueos[0].mensaje, { bloqueos: mensajes })`.
   h. advertencias y `!confirmarAdvertencias` → devolver
      `{ estado: "requiere_confirmacion", version: versionActual, advertencias: mensajes, idempotentReplay: false }`
      **sin escribir nada**.
   i. Escrituras: `version = versionActual + 1`; `tx.update(feriaRef, { sectores: persistirSectores(...),
      sectoresVersion: version, updatedAt: marca })`; `tx.set(ferias/{f}/sectores_versiones/{version}, { version,
      antes: feria.sectores ?? [], despues, por: uid, en: marca })`; `tx.set(historial/<auto>,
      documentoHistorialSectores(...))`; `tx.set(opRef, { uid, feriaId, accion: "adminGuardarSectores", requestHash,
      respuesta, creadoEn: marca })` con `respuesta = { estado: "guardado", version, advertencias: mensajes }`;
      devolver `{ ...respuesta, idempotentReplay: false }`. `marca = FieldValue.serverTimestamp()`.
3. Log `log.info("sectores_guardados", { feriaId, uid, version, estado })`; en error `log.warn("sectores_rechazados",
   { codigo, feriaId, uid })` o `log.error("sectores_error", { feriaId, uid, tipo, codigoFirestore })`; nunca mensajes
   ni cuerpos. Re-lanzar `aHttpsErrorSectores(error, HttpsError)`.

**`index.js`** (agregar, sin tocar `registrarVenta`; si otra rama ya definió `EXIGIR_MFA`, reutilizar esa constante):
```js
import { crearAdminGuardarSectores } from "./sectores/guardarSectores.js";
const EXIGIR_MFA = defineBoolean("EXIGIR_MFA", { default: true, description: "Exigir segundo factor en las funciones de administración" });
const manejarSectores = crearAdminGuardarSectores({
  db: getFirestore(), FieldValue, HttpsError, log: logger,
  opciones: () => ({ exigirMfa: EXIGIR_MFA.value() !== false, exigirAppCheck: !enEmulador }),
});
export const adminGuardarSectores = onCall(
  { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 30, memory: "256MiB", maxInstances: 5 },
  (request) => manejarSectores(request),
);
```

**Test completo 1** — `app/functions/tests/unit/sectores.test.js`
```js
// app/functions/tests/unit/sectores.test.js — vp-catalogo-sectores, Tarea 2 (no modificar sin el arquitecto).
import { describe, it, expect } from "vitest";
import {
  ErrorSectores, ESTADO_HTTP_SECTORES, MENSAJES_SECTORES, verificarSesionAdmin, verificarPermisoSectores,
  validarSolicitudSectores, idOperacionSectores, hashSolicitudSectores, documentoHistorialSectores, aHttpsErrorSectores,
} from "../../src/sectores/nucleo.js";
import { nombreUsuarioSeguro } from "../../compartido/nombreUsuario.js";

const fallo = (fn) => {
  try { fn(); return null; } catch (e) {
    expect(e).toBeInstanceOf(ErrorSectores);
    expect(e.code).toBeUndefined();
    return { codigo: e.codigo, mensaje: e.message, extra: e.extra };
  }
};
const REQ = ({ uid = "u1", mfa = true, app = true } = {}) => ({
  auth: uid ? { uid, token: { email: `${uid}@prueba.invalid`, firebase: mfa ? { sign_in_second_factor: "phone" } : {} } } : undefined,
  app: app ? { appId: "1:0:web:x" } : undefined,
});
const OPC = { exigirMfa: true, exigirAppCheck: true };
const SECTOR = { nombreAnterior: "Sector Molino", nombre: "Sector Molino", totalPuestos: 20, color: "azul", etiqueta: "M", especiales: [] };
const SOL = { feriaId: "f1", idempotencyKey: "clave-0000000000000001", versionEsperada: 0, confirmarAdvertencias: false, sectores: [SECTOR] };
class FalsoHttpsError extends Error { constructor(code, message, details) { super(message); this.code = code; this.details = details; } }

describe("verificarSesionAdmin", () => {
  it("exige sesión, App Check y segundo factor, con mensajes propios", () => {
    expect(verificarSesionAdmin(REQ(), OPC)).toEqual({ uid: "u1", email: "u1@prueba.invalid" });
    expect(fallo(() => verificarSesionAdmin(REQ({ uid: null }), OPC))).toMatchObject({ codigo: "no_autorizado", mensaje: "Inicia sesión para editar los sectores." });
    expect(fallo(() => verificarSesionAdmin(REQ({ app: false }), OPC))).toMatchObject({ codigo: "no_autorizado", mensaje: "La aplicación no pudo verificarse. Recarga la página." });
    expect(fallo(() => verificarSesionAdmin(REQ({ mfa: false }), OPC))).toMatchObject({ codigo: "no_autorizado", mensaje: "Se requiere verificación en dos pasos para editar los sectores." });
    expect(verificarSesionAdmin(REQ({ mfa: false, app: false }), { exigirMfa: false, exigirAppCheck: false }).uid).toBe("u1");
  });
});

describe("verificarPermisoSectores", () => {
  const permiso = (perfil, feria = { nombre: "F" }) => fallo(() => verificarPermisoSectores(perfil, feria));
  it("devs o admin con gestion_puestos", () => {
    expect(permiso({ rol: "devs", activo: true })).toBeNull();
    expect(permiso({ rol: "admin", activo: true, permisos: ["gestion_puestos"] })).toBeNull();
    expect(permiso({ rol: "admin", permisos: ["gestion_puestos", "ventas"] })).toBeNull();
  });
  it.each([
    [null], [{ rol: "admin", activo: true }], [{ rol: "admin", activo: true, permisos: ["gestion_ferias"] }],
    [{ rol: "admin", activo: true, permisos: "gestion_puestos" }], [{ rol: "admin", activo: false, permisos: ["gestion_puestos"] }],
    [{ rol: "vendedor", activo: true, feriasAsignadas: ["f1"], permisos: ["gestion_puestos"] }],
    [{ rol: "alcalde", activo: true, permisos: ["gestion_puestos"] }], [{ rol: "devs", activo: false }],
  ])("sin permiso: %j", (perfil) => {
    expect(permiso(perfil)).toEqual({ codigo: "sin_permiso", mensaje: "No tienes permiso para editar los sectores de esta feria.", extra: undefined });
  });
  it("feria inexistente: sin permiso", () => {
    expect(permiso({ rol: "devs", activo: true }, null)?.codigo).toBe("sin_permiso");
  });
  it("municipio: el admin solo edita ferias de su municipio; devs cualquiera", () => {
    const feria = { nombre: "F", municipioId: "graneros" };
    const admin = (extra) => ({ rol: "admin", activo: true, permisos: ["gestion_puestos"], ...extra });
    expect(permiso(admin({ municipioId: "rancagua" }), feria)?.codigo).toBe("sin_permiso");
    expect(permiso(admin({}), feria)?.codigo).toBe("sin_permiso");
    expect(permiso(admin({ municipioId: "graneros" }), feria)).toBeNull();
    expect(permiso(admin({ tenantId: "graneros" }), feria)).toBeNull();
    expect(permiso(admin({ municipioId: "graneros" }), { nombre: "F", tenantId: "graneros" })).toBeNull();
    expect(permiso({ rol: "devs", activo: true, municipioId: "rancagua" }, feria)).toBeNull();
  });
});

describe("validarSolicitudSectores", () => {
  it("una solicitud válida sale normalizada; confirmarAdvertencias por defecto false", () => {
    expect(validarSolicitudSectores(SOL)).toEqual(SOL);
    const { confirmarAdvertencias, ...sin } = SOL;
    expect(validarSolicitudSectores(sin).confirmarAdvertencias).toBe(false);
  });
  it.each([
    [{ ...SOL, extra: 1 }, "Dato no válido en la solicitud: extra."],
    [{ ...SOL, "a b": 1 }, MENSAJES_SECTORES.validacion],
    [{ ...SOL, feriaId: "a/b" }, "Dato no válido en la solicitud: feriaId."],
    [{ ...SOL, idempotencyKey: "corta" }, "Dato no válido en la solicitud: idempotencyKey."],
    [{ ...SOL, versionEsperada: -1 }, "Dato no válido en la solicitud: versionEsperada."],
    [{ ...SOL, versionEsperada: 1.5 }, "Dato no válido en la solicitud: versionEsperada."],
    [{ ...SOL, versionEsperada: "0" }, "Dato no válido en la solicitud: versionEsperada."],
    [{ ...SOL, confirmarAdvertencias: "si" }, "Dato no válido en la solicitud: confirmarAdvertencias."],
    [null, MENSAJES_SECTORES.validacion],
    [[SOL], MENSAJES_SECTORES.validacion],
  ])("rechaza %#", (data, mensaje) => {
    expect(fallo(() => validarSolicitudSectores(data))).toMatchObject({ codigo: "validacion", mensaje });
  });
  it("los errores del catálogo viajan completos en extra.errores", () => {
    expect(fallo(() => validarSolicitudSectores({ ...SOL, sectores: [] }))).toEqual({
      codigo: "validacion", mensaje: "Debe haber al menos un sector.", extra: { errores: ["Debe haber al menos un sector."] },
    });
  });
});

describe("idempotencia", () => {
  it("el id de la operación no guarda la clave y depende del usuario", () => {
    const a = idOperacionSectores("u1", "clave-0000000000000001");
    expect(a).toMatch(/^[0-9a-f]{64}$/);
    expect(a).not.toContain("clave");
    expect(idOperacionSectores("u2", "clave-0000000000000001")).not.toBe(a);
    expect(idOperacionSectores("u1", "clave-0000000000000001")).toBe(a);
  });
  it("el hash ignora la clave y el orden de las claves, pero no el contenido", () => {
    const base = hashSolicitudSectores(validarSolicitudSectores(SOL));
    const reordenado = { sectores: [SECTOR], confirmarAdvertencias: false, versionEsperada: 0, idempotencyKey: "otra-clave-000000000001", feriaId: "f1" };
    expect(hashSolicitudSectores(validarSolicitudSectores(reordenado))).toBe(base);
    expect(hashSolicitudSectores(validarSolicitudSectores({ ...SOL, confirmarAdvertencias: true }))).not.toBe(base);
    expect(hashSolicitudSectores(validarSolicitudSectores({ ...SOL, sectores: [{ ...SECTOR, totalPuestos: 21 }] }))).not.toBe(base);
  });
});

describe("documentoHistorialSectores", () => {
  it("resume el cambio sin datos personales en el detalle", () => {
    const MARCA = Symbol("marca");
    const doc = documentoHistorialSectores({
      perfil: { nombre: "Ana Admin" }, uid: "u1", email: "ana@prueba.invalid", feriaId: "f1", feria: { nombre: "Feria X" }, version: 3,
      comparacion: { agregados: ["Nuevo"], quitados: ["Gastro"], renombrados: [{ de: "Sector Tranque", a: "Tranque Norte" }], cambiosTotal: [{ sector: "Sector Molino", antes: 20, despues: 15 }] },
      marca: MARCA,
    });
    expect(doc).toEqual({
      tipo: "sectores_actualizados", descripcion: "Sectores de la feria actualizados (versión 3)",
      usuarioEmail: "ana@prueba.invalid", usuarioNombre: nombreUsuarioSeguro("Ana Admin", "ana@prueba.invalid"), usuarioUid: "u1", timestamp: MARCA,
      detalles: {
        feriaId: "f1", feriaNombre: "Feria X", version: 3, agregados: ["Nuevo"], quitados: ["Gastro"],
        renombrados: ["Sector Tranque → Tranque Norte"], cambiosTotal: ["Sector Molino: 20 → 15"],
      },
    });
    expect(JSON.stringify(doc.detalles)).not.toContain("@");
  });
});

describe("aHttpsErrorSectores", () => {
  it("traduce códigos y nunca filtra mensajes internos", () => {
    expect(ESTADO_HTTP_SECTORES).toEqual({
      no_autorizado: "unauthenticated", sin_permiso: "permission-denied", validacion: "invalid-argument",
      configuracion_desactualizada: "aborted", idempotencia_conflicto: "aborted", catalogo_bloqueado: "failed-precondition", servicio: "unavailable",
    });
    const e1 = aHttpsErrorSectores(new ErrorSectores("catalogo_bloqueado", "No puedes X.", { bloqueos: ["No puedes X.", "Y."] }), FalsoHttpsError);
    expect(e1).toMatchObject({ code: "failed-precondition", message: "No puedes X.", details: { codigo: "catalogo_bloqueado", bloqueos: ["No puedes X.", "Y."] } });
    const e2 = aHttpsErrorSectores(new Error("detalle interno con datos"), FalsoHttpsError);
    expect(e2).toMatchObject({ code: "unavailable", message: MENSAJES_SECTORES.servicio, details: { codigo: "servicio" } });
  });
});
```

**Test completo 2** — `app/functions/tests/integracion/adminGuardarSectores.test.js`
```js
// app/functions/tests/integracion/adminGuardarSectores.test.js — vp-catalogo-sectores, Tarea 2 (no modificar sin el arquitecto).
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, sembrar, limpiarFirestore, leer, peticion } from "./entorno.js";
import { crearAdminGuardarSectores } from "../../src/sectores/guardarSectores.js";

const F = "fs1";
const FERIA = {
  nombre: "Feria sectores", activa: true,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 20, paridad: true }, { nombre: "Sector Tranque", totalPuestos: 5 }],
  precios: [
    { sector: "Sector Molino", desde: 1, hasta: 20, precio: 5000 },
    { sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 },
  ],
  agendaPagos: [],
};
const USUARIOS = {
  dev: { rol: "devs", activo: true, nombre: "Dev", email: "dev@prueba.invalid" },
  adminOk: { rol: "admin", activo: true, permisos: ["gestion_puestos"], nombre: "Admin Puestos", email: "adminok@prueba.invalid" },
  adminSin: { rol: "admin", activo: true, permisos: ["gestion_ferias"], nombre: "Admin Sin", email: "adminsin@prueba.invalid" },
  adminOtro: { rol: "admin", activo: true, permisos: ["gestion_puestos"], municipioId: "rancagua", nombre: "Admin Otro", email: "adminotro@prueba.invalid" },
  vend: { rol: "vendedor", activo: true, feriasAsignadas: [F], nombre: "Vend", email: "vend@prueba.invalid" },
};
const M = (total, extra = {}) => ({ nombreAnterior: "Sector Molino", nombre: "Sector Molino", totalPuestos: total, color: "azul", etiqueta: "M", especiales: [], ...extra });
const T = (total, extra = {}) => ({ nombreAnterior: "Sector Tranque", nombre: "Sector Tranque", totalPuestos: total, color: "verde", etiqueta: "T", especiales: [], ...extra });
let n = 0;
const clave = () => `clave-sectores-${String(++n).padStart(8, "0")}`;
const sol = (sectores, extra = {}) => ({ feriaId: F, idempotencyKey: clave(), versionEsperada: 0, confirmarAdvertencias: false, sectores, ...extra });
const manejador = ({ exigirMfa = true, exigirAppCheck = true, registros = [] } = {}) => crearAdminGuardarSectores({
  db, FieldValue, HttpsError,
  log: { info: (...a) => registros.push(a), warn: (...a) => registros.push(a), error: (...a) => registros.push(a) },
  opciones: () => ({ exigirMfa, exigirAppCheck }),
});
const llamar = (uid, data, opciones) => manejador(opciones)(peticion({ uid, data }));
const fallo = async (promesa) => {
  try { await promesa; return null; } catch (e) { return { code: e.code, codigo: e.details?.codigo, mensaje: e.message, details: e.details }; }
};
const historial = async () => (await db.collection("historial").get()).docs.map((d) => d.data());
const REDUCIR_10 = "No puedes dejar «Sector Molino» con 10 puestos: el puesto #15 tiene una venta o anulación registrada.";

beforeEach(async () => {
  await limpiarFirestore();
  const docs = {
    [`ferias/${F}`]: FERIA,
    [`ferias/${F}/puestos/molino_15`]: { numero: 15, sector: "Sector Molino", estado: "vendido" },
    [`ferias/${F}/puestos_extra/tranque_6`]: { numero: 6, sector: "Sector Tranque", estado: "disponible", esExtra: true },
  };
  for (const [uid, datos] of Object.entries(USUARIOS)) docs[`usuarios/${uid}`] = { uid, ...datos };
  await sembrar(docs);
});

describe("adminGuardarSectores (emulador, Admin SDK y transacción)", () => {
  it("devs guarda: feria versionada, registro de la versión, historial y operación", async () => {
    const registros = [];
    const r = await llamar("dev", sol([M(18), T(5)]), { registros });
    expect(r).toEqual({ estado: "guardado", version: 1, advertencias: [], idempotentReplay: false });
    const despues = [
      { nombre: "Sector Molino", totalPuestos: 18, color: "azul", etiqueta: "M", especiales: [], paridad: true },
      { nombre: "Sector Tranque", totalPuestos: 5, color: "verde", etiqueta: "T", especiales: [] },
    ];
    const feria = await leer(`ferias/${F}`);
    expect(feria.sectores).toEqual(despues);
    expect(feria.sectoresVersion).toBe(1);
    expect(feria.precios).toEqual(FERIA.precios);
    const version = await leer(`ferias/${F}/sectores_versiones/1`);
    expect(version).toMatchObject({ version: 1, antes: FERIA.sectores, despues, por: "dev" });
    expect(version.en).toBeTruthy();
    const h = await historial();
    expect(h).toHaveLength(1);
    expect(h[0]).toMatchObject({ tipo: "sectores_actualizados", usuarioUid: "dev", detalles: { feriaId: F, version: 1, cambiosTotal: ["Sector Molino: 20 → 18"] } });
    expect((await db.collection(`ferias/${F}/operaciones_admin`).get()).size).toBe(1);
    expect(JSON.stringify(registros)).not.toContain("@prueba.invalid");
  });

  it("admin con gestion_puestos guarda", async () => {
    expect((await llamar("adminOk", sol([M(20, { color: "rosa" }), T(5)]))).version).toBe(1);
    expect((await leer(`ferias/${F}`)).sectores[0].color).toBe("rosa");
  });

  it("sin el permiso, de otro municipio, vendedor o feria inexistente: sin_permiso y nada escrito", async () => {
    await sembrar({ "ferias/fmun": { ...FERIA, municipioId: "graneros" } });
    const casos = [
      ["adminSin", sol([M(20), T(5)])],
      ["vend", sol([M(20), T(5)])],
      ["adminOtro", sol([M(20), T(5)], { feriaId: "fmun" })],
      ["dev", sol([M(20), T(5)], { feriaId: "nofx" })],
    ];
    for (const [uid, data] of casos) {
      expect(await fallo(llamar(uid, data)), uid).toMatchObject({ code: "permission-denied", codigo: "sin_permiso", mensaje: "No tienes permiso para editar los sectores de esta feria." });
    }
    expect((await leer(`ferias/${F}`)).sectoresVersion).toBeUndefined();
    expect(await historial()).toHaveLength(0);
  });

  it("sin segundo factor o sin App Check: no_autorizado", async () => {
    const sinMfa = await fallo(manejador()(peticion({ uid: "dev", mfa: false, data: sol([M(20), T(5)]) })));
    expect(sinMfa).toMatchObject({ code: "unauthenticated", codigo: "no_autorizado", mensaje: "Se requiere verificación en dos pasos para editar los sectores." });
    const sinApp = await fallo(manejador()(peticion({ uid: "dev", app: false, data: sol([M(20), T(5)]) })));
    expect(sinApp).toMatchObject({ code: "unauthenticated", codigo: "no_autorizado", mensaje: "La aplicación no pudo verificarse. Recarga la página." });
  });

  it("no reduce por debajo de un puesto vendido", async () => {
    const e = await fallo(llamar("dev", sol([M(10), T(5)])));
    expect(e).toMatchObject({ code: "failed-precondition", codigo: "catalogo_bloqueado", mensaje: REDUCIR_10 });
    expect(e.details.bloqueos).toEqual([REDUCIR_10]);
    const feria = await leer(`ferias/${F}`);
    expect(feria.sectores).toEqual(FERIA.sectores);
    expect(feria.sectoresVersion).toBeUndefined();
    expect(await leer(`ferias/${F}/sectores_versiones/1`)).toBeNull();
    expect(await historial()).toHaveLength(0);
  });

  it("no amplía hasta el número de un puesto extra", async () => {
    expect(await fallo(llamar("dev", sol([M(20), T(6)])))).toMatchObject({
      codigo: "catalogo_bloqueado", mensaje: "No puedes ampliar «Sector Tranque» hasta 6 puestos: el puesto extra #6 ya usa ese número.",
    });
  });

  it("renombrar un sector con extra y en la matriz: dos motivos", async () => {
    const e = await fallo(llamar("dev", sol([M(20), T(5, { nombre: "Tranque Norte" })])));
    expect(e.details.bloqueos).toEqual([
      "«Sector Tranque» tiene puestos con ventas, anulaciones o puestos extra: no se puede quitar ni renombrar.",
      "«Sector Tranque» está en 1 regla(s) de la matriz de precios: cámbialas antes de quitar o renombrar el sector.",
    ]);
  });

  it("advertencias: primero pide confirmación sin escribir; confirmado, guarda", async () => {
    const advertencia = "«Sector Molino» queda sin precio en la matriz para los puestos 21 a 25.";
    expect(await llamar("dev", sol([M(25), T(5)]))).toEqual({ estado: "requiere_confirmacion", version: 0, advertencias: [advertencia], idempotentReplay: false });
    expect((await leer(`ferias/${F}`)).sectoresVersion).toBeUndefined();
    expect(await historial()).toHaveLength(0);
    expect(await llamar("dev", sol([M(25), T(5)], { confirmarAdvertencias: true }))).toEqual({ estado: "guardado", version: 1, advertencias: [advertencia], idempotentReplay: false });
    expect((await leer(`ferias/${F}`)).sectores[0].totalPuestos).toBe(25);
  });

  it("versión desfasada: configuracion_desactualizada", async () => {
    await llamar("dev", sol([M(19), T(5)]));
    expect(await fallo(llamar("dev", sol([M(18), T(5)])))).toMatchObject({
      code: "aborted", codigo: "configuracion_desactualizada",
      mensaje: "Otra persona cambió los sectores de esta feria. Recarga para ver la versión vigente.",
    });
    expect((await llamar("dev", sol([M(18), T(5)], { versionEsperada: 1 }))).version).toBe(2);
  });

  it("idempotencia: el mismo intento se repite sin escribir; con otros datos, conflicto", async () => {
    const data = sol([M(18), T(5)]);
    const r1 = await llamar("dev", data);
    const r2 = await llamar("dev", data);
    expect(r2).toEqual({ ...r1, idempotentReplay: true });
    expect(await historial()).toHaveLength(1);
    expect(await fallo(llamar("dev", { ...data, sectores: [M(17), T(5)] }))).toMatchObject({ code: "aborted", codigo: "idempotencia_conflicto" });
  });

  it("solicitud inválida: invalid-argument con todos los errores", async () => {
    const e = await fallo(llamar("dev", sol([M(20), T(5, { nombre: "Sector Molino", etiqueta: "X" })])));
    expect(e).toMatchObject({ code: "invalid-argument", codigo: "validacion" });
    expect(e.details.errores).toContain("El nombre «Sector Molino» está repetido (sector 2).");
  });

  it("feria sin sectores (grilla por defecto): el primer guardado la deja explícita", async () => {
    await sembrar({ "ferias/fdef": { nombre: "Legado", activa: true } });
    const r = await llamar("dev", sol([M(1000), T(233)], { feriaId: "fdef" }));
    expect(r).toEqual({ estado: "guardado", version: 1, advertencias: [], idempotentReplay: false });
    expect((await leer("ferias/fdef")).sectores.map((s) => [s.nombre, s.totalPuestos])).toEqual([["Sector Molino", 1000], ["Sector Tranque", 233]]);
    expect((await leer("ferias/fdef/sectores_versiones/1")).antes).toEqual([]);
  });
});
```

**Verificación** (bajo `flock`, config temporal; `funciones-emu.sh` corre `test:unit` + `test:integracion` de funciones):
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 2 --rojo 'cd app && npm --prefix functions run test:unit -- tests/unit/sectores.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 2 'bash /tmp/claude-1000/vp-catalogo-sectores/funciones-emu.sh'
```
Salida esperada: rojo por módulo inexistente; verde con `sectores.test.js`, `adminGuardarSectores.test.js`,
`registrarVenta.test.js` y `http.test.js` pasando (el emulador de funciones carga `index.js` con la función nueva).

**Criterios de aceptación**: todas las lecturas antes de las escrituras; nada se escribe con bloqueos, con advertencias
sin confirmar ni con versión desfasada; errores con `details.codigo`; logs sin correos ni cuerpos.
Commit: `feat(funciones): adminGuardarSectores valida y versiona el catálogo de sectores`.

## Tarea 3 — Reglas (escritura del cliente cerrada en ferias versionadas), índices y tipo de bitácora

**Archivos**
- `app/firestore.rules`:
  1. `clavesFeriaAutorizadas` (`:156-168`): agregar `'sectoresVersion'` a la lista.
  2. Debajo de `ventaServidorIntacto` (`:186-189`), función nueva:
     ```
     // vp-catalogo-sectores: con `sectoresVersion` los sectores los gestiona `adminGuardarSectores` (Admin SDK):
     // el navegador no cambia `sectores` ni `sectoresVersion`. Sin la marca (ferias legadas) nada cambia.
     function sectoresDelServidorIntactos() {
       let antes = resource == null ? 0 : resource.data.get('sectoresVersion', 0);
       return request.resource.data.get('sectoresVersion', 0) == antes
         && (antes == 0 || request.resource.data.get('sectores', null) == resource.data.get('sectores', null));
     }
     ```
  3. `allow create` (`:1028-1030`) y `allow update` (`:1031-1036`) de `ferias/{feriaId}`: agregar al final
     `&& sectoresDelServidorIntactos()`.
  4. Dentro de `match /ferias/{feriaId}`, junto a `operaciones_venta`:
     ```
     // Registro inmutable de cada versión del catálogo de sectores: lo escribe solo la función.
     match /sectores_versiones/{version} {
       allow read: if esRol(['devs', 'admin']) && mismoMunicipioPropio(feriaId);
       allow write: if false;
     }
     // Idempotencia de las funciones de administración: solo Admin SDK.
     match /operaciones_admin/{operacionId} {
       allow read, write: if false;
     }
     ```
  5. `tipoHistorialValido` (`:1489-1497`): agregar `'sectores_actualizados'` junto a `'tarifa_modificada'`.
- `app/src/components/Historial.jsx`: en `tipoConfig` (`:63-80`) agregar
  `sectores_actualizados: { icon: "Se", color: "text-indigo-600", bgColor: "bg-indigo-100", label: "Sectores actualizados" },`
  y en el grupo `id: "ferias"` (`:221-224`) agregar `"sectores_actualizados"` al final de `tipos`.
- `app/firestore.indexes.json`: agregar al arreglo `indexes`
  ```json
  { "collectionGroup": "puestos", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "sector", "order": "ASCENDING" }, { "fieldPath": "numero", "order": "DESCENDING" } ] },
  { "collectionGroup": "puestos_extra", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "sector", "order": "ASCENDING" }, { "fieldPath": "numero", "order": "ASCENDING" } ] }
  ```
- Nuevos tests `app/tests/reglas/catalogoSectores.rules.test.js` y `app/tests/unit/catalogoSectoresContrato.test.js`.

**Test completo 1** — `app/tests/reglas/catalogoSectores.rules.test.js`
```js
// app/tests/reglas/catalogoSectores.rules.test.js — vp-catalogo-sectores, Tarea 3 (no modificar sin el arquitecto).
// Con `ferias/{f}.sectoresVersion` el catálogo de sectores lo escribe solo `adminGuardarSectores`: el navegador
// no cambia `sectores` ni `sectoresVersion`. Sin la marca (ferias legadas) el editor de feria sigue funcionando.
import { describe, it, beforeAll, afterAll, beforeEach } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { doc, getDoc, setDoc, updateDoc } from "firebase/firestore";
import { crearEntorno } from "../helpers/cierre.js";

const FERIA = "f1";
const SECTORES = [{ nombre: "Sector Molino", totalPuestos: 20 }];
let e;

beforeAll(async () => { e = await crearEntorno("catalogo-sectores"); });
afterAll(async () => { await e?.env.cleanup(); });
beforeEach(async () => { await e.limpiar(); });

const sembrarFeria = (extra = {}) => e.sembrar({
  [`ferias/${FERIA}`]: { nombre: "Feria sintética", limiteDiario: 10, activa: true, sectores: SECTORES, ...extra },
});
const feriaDe = (uid) => doc(e.db(uid), "ferias", FERIA);

describe("catálogo de sectores versionado", () => {
  it("feria legada (sin sectoresVersion): admin cambia sectores como hasta hoy", async () => {
    await sembrarFeria();
    await assertSucceeds(updateDoc(feriaDe("admin"), { sectores: [{ nombre: "Sector Molino", totalPuestos: 30 }] }));
  });

  it("feria versionada: ni admin ni devs cambian sectores desde el navegador", async () => {
    await sembrarFeria({ sectoresVersion: 2 });
    await assertFails(updateDoc(feriaDe("admin"), { sectores: [{ nombre: "Sector Molino", totalPuestos: 30 }] }));
    await assertFails(updateDoc(feriaDe("dev"), { sectores: [{ nombre: "Sector Molino", totalPuestos: 30 }] }));
  });

  it("feria versionada: editar otro campo con los sectores intactos pasa", async () => {
    await sembrarFeria({ sectoresVersion: 2 });
    await assertSucceeds(updateDoc(feriaDe("admin"), { nombre: "Feria renombrada" }));
    await assertSucceeds(updateDoc(feriaDe("admin"), { nombre: "Otra vez", sectores: SECTORES, sectoresVersion: 2 }));
  });

  it("nadie cambia ni inventa sectoresVersion desde el navegador", async () => {
    await sembrarFeria({ sectoresVersion: 2 });
    await assertFails(updateDoc(feriaDe("admin"), { sectoresVersion: 3 }));
    await assertFails(updateDoc(feriaDe("dev"), { sectoresVersion: 3 }));
    await sembrarFeria();
    await assertFails(updateDoc(feriaDe("admin"), { sectoresVersion: 1 }));
  });

  it("crear una feria con sectoresVersion falla; sin ella pasa", async () => {
    await assertFails(setDoc(doc(e.db("admin"), "ferias", "nueva1"), { nombre: "Nueva", activa: true, sectoresVersion: 1 }));
    await assertSucceeds(setDoc(doc(e.db("admin"), "ferias", "nueva2"), { nombre: "Nueva", activa: true, sectores: SECTORES }));
  });

  it("sectores_versiones: admin y devs leen, vendedor y alcalde no; nadie escribe", async () => {
    await sembrarFeria({ sectoresVersion: 1 });
    await e.sembrar({ [`ferias/${FERIA}/sectores_versiones/1`]: { version: 1, antes: [], despues: SECTORES, por: "dev" } });
    await assertSucceeds(getDoc(doc(e.db("admin"), "ferias", FERIA, "sectores_versiones", "1")));
    await assertSucceeds(getDoc(doc(e.db("dev"), "ferias", FERIA, "sectores_versiones", "1")));
    await assertFails(getDoc(doc(e.db("vend"), "ferias", FERIA, "sectores_versiones", "1")));
    await assertFails(getDoc(doc(e.db("alcalde"), "ferias", FERIA, "sectores_versiones", "1")));
    await assertFails(setDoc(doc(e.db("dev"), "ferias", FERIA, "sectores_versiones", "2"), { version: 2 }));
  });

  it("operaciones_admin es solo del servidor", async () => {
    await sembrarFeria();
    await assertFails(getDoc(doc(e.db("dev"), "ferias", FERIA, "operaciones_admin", "x")));
    await assertFails(setDoc(doc(e.db("dev"), "ferias", FERIA, "operaciones_admin", "x"), { a: 1 }));
  });
});
```

**Test completo 2** — `app/tests/unit/catalogoSectoresContrato.test.js`
```js
// app/tests/unit/catalogoSectoresContrato.test.js — vp-catalogo-sectores, Tarea 3 (no modificar sin el arquitecto).
import { describe, it, expect, vi } from "vitest";
import { readFileSync } from "node:fs";
import * as React from "react";

globalThis.React = React;
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
const { tipoConfig } = await import("../../src/components/Historial.jsx");
const leer = (ruta) => readFileSync(new URL(ruta, import.meta.url), "utf8");

describe("contrato del catálogo de sectores", () => {
  it("la bitácora conoce sectores_actualizados (regla y pantalla, grupo Ferias)", () => {
    expect(tipoConfig.sectores_actualizados).toMatchObject({ label: "Sectores actualizados" });
    expect(leer("../../firestore.rules")).toMatch(/function tipoHistorialValido[\s\S]*?'sectores_actualizados'/);
    expect(leer("../../src/components/Historial.jsx")).toMatch(/id: "ferias",[\s\S]*?tipos: \[[^\]]*"sectores_actualizados"/);
  });
  it("las consultas de ocupación de la función tienen sus índices compuestos", () => {
    const { indexes } = JSON.parse(leer("../../firestore.indexes.json"));
    const campos = (i) => i.fields.map((f) => `${f.fieldPath}:${f.order}`).join(",");
    expect(indexes.some((i) => i.collectionGroup === "puestos" && i.queryScope === "COLLECTION" && campos(i) === "sector:ASCENDING,numero:DESCENDING")).toBe(true);
    expect(indexes.some((i) => i.collectionGroup === "puestos_extra" && i.queryScope === "COLLECTION" && campos(i) === "sector:ASCENDING,numero:ASCENDING")).toBe(true);
  });
  it("las reglas cierran sectores_versiones y operaciones_admin a la escritura del cliente", () => {
    const reglas = leer("../../firestore.rules");
    expect(reglas).toMatch(/match \/sectores_versiones\/\{version\} \{[\s\S]*?allow write: if false;/);
    expect(reglas).toMatch(/match \/operaciones_admin\/\{operacionId\} \{\s*allow read, write: if false;/);
    expect(reglas).toMatch(/'sectoresVersion'/);
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 3 --rojo 'cd app && npx vitest run tests/unit/catalogoSectoresContrato.test.js && bash /tmp/claude-1000/vp-catalogo-sectores/emu-exec.sh firestore "vitest run tests/reglas/catalogoSectores.rules.test.js"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 3 'cd app && npx vitest run tests/unit/catalogoSectoresContrato.test.js tests/unit/historialCatalogo.test.js && bash /tmp/claude-1000/vp-catalogo-sectores/emu-exec.sh firestore "vitest run tests/reglas/catalogoSectores.rules.test.js tests/reglas/ventaServidor.rules.test.js tests/reglas/rf04Tarifas.rules.test.js tests/reglas/ferias.fechaLlegada.rules.test.js" && bash /tmp/claude-1000/vp-catalogo-sectores/comparar-reglas.sh'
```
Salida esperada: verde en los tests nuevos y en los de feria existentes; `comparar-reglas.sh` imprime `IDENTICAS`
(sin fallos nuevos frente a la línea base, incluidos `mutacionesPresupuesto` y `equivalenciaPresupuesto`).

**Criterios de aceptación**: ninguna expresión nueva en `puestos`, `cupos_diarios`, `compradores`; ferias legadas sin
cambio de comportamiento. Commit: `feat(reglas): cierra al cliente los sectores versionados y registra sus versiones`.

## Tarea 4 — Cliente de funciones, diálogo «Sectores y puestos» y enganche en Gestión de Ferias

**Archivos**
- Nuevo `app/src/lib/funcionesCliente.js` (si otra rama ya lo creó con la misma API `funcionesActivas`/`llamarFuncion`/
  `MENSAJE_FUNCIONES_INACTIVAS`, reutilízalo y no lo dupliques):
  ```js
  import { getFunctions, httpsCallable, connectFunctionsEmulator } from "firebase/functions";
  import * as baseFirebase from "./firebase.js";
  import { REGION_FUNCIONES, MENSAJE_SIN_APP_CHECK } from "./ventaServidor.js";
  export const MENSAJE_FUNCIONES_INACTIVAS = "Disponible al activar el plan Blaze";
  export function funcionesActivas(env = import.meta.env) { return env?.PUBLIC_FUNCIONES_ACTIVAS === "true"; }
  export function __reiniciarFunciones() { /* vacía la caché de instancia y llamables (solo tests) */ }
  export async function llamarFuncion(nombre, datos) {
    // nombre debe cumplir /^[a-z][A-Za-z]{2,63}$/ o rechaza con Error("Función desconocida.");
    // sin emuladores exige baseFirebase.obtenerAppCheck() o rechaza con Error(MENSAJE_SIN_APP_CHECK);
    // getFunctions(baseFirebase.default, REGION_FUNCIONES) una vez (con emuladores, connectFunctionsEmulator como
    // ventaServidorCliente.js:13-16); httpsCallable(funciones, nombre, { timeout: 30000 }) cacheado por nombre;
    // devuelve `data`.
  }
  ```
- Nuevo `app/src/components/CatalogoSectores.jsx` — `export default function CatalogoSectores({ feria, onCerrar, onGuardado })`:
  - Diálogo con `useDialogoModal({ onCerrar, bloqueado: guardando })`, `role="dialog"`, `aria-modal="true"`,
    `aria-labelledby` al título `Sectores y puestos — {feria.nombre}`; fondo que cierra al clic (como `DialogoFeria`,
    `GestionFerias.jsx:401-421`); botón de cierre con `aria-label="Cerrar"`; texto `Versión vigente: {sectoresVersion ?? 0}`.
  - Estado de filas desde `sectoresEditables(feria)` con textos de edición: `totalTexto` (string) y
    `especialesTexto` (nombres unidos por `", "`; al armar la solicitud se separa por coma, se recorta, se descartan
    vacíos y se conserva `cantidad` del especial guardado con el mismo nombre normalizado).
  - Por fila N (desde 1), todos con `<label>` visible o `aria-label` exacto: `Nombre del sector N` (input text),
    `Puestos del sector N` (input `inputMode="numeric"`), `Color del sector N` (`<select>` con una opción por clave de
    `PALETA_SECTORES`, texto = `nombre` de la paleta), `Etiqueta del sector N` (input `maxLength=3`, placeholder =
    `etiquetaSugerida(nombre)`), `Ubicaciones especiales del sector N` (input text, ayuda «Separadas por coma»);
    vista previa `aria-hidden` con las `clases` de `estiloSector` y la etiqueta; botones `Subir sector N` (deshabilitado
    en la primera), `Bajar sector N` (deshabilitado en la última), `Quitar sector N`; todos ≥ 44×44 px
    (`min-h-[44px] min-w-[44px]`) con `focus-visible:ring-2`.
  - `Agregar sector` agrega `{ nombreAnterior: null, nombre: "", totalTexto: "", color: COLORES_POR_DEFECTO[i % 6],
    etiqueta: "", especialesTexto: "" }`.
  - Solicitud: `sectores` = `validarCatalogoSectores(filas → { nombreAnterior, nombre, totalPuestos: /^\d+$/ ? Number : NaN,
    color, etiqueta: etiqueta.trim() || etiquetaSugerida(nombre), especiales })`. Botón `Guardar sectores`:
    deshabilitado si `!funcionesActivas()` (con `aria-describedby` al párrafo `Disponible al activar el plan Blaze`)
    o mientras guarda (texto `Guardando…`). Al pulsar: si inválido, muestra `role="alert"` con la lista de errores y no
    llama. Si válido, `llamarFuncion("adminGuardarSectores", { feriaId: feria.id, idempotencyKey, versionEsperada:
    feria.sectoresVersion ?? 0, confirmarAdvertencias, sectores: validacion.sectores })`; `idempotencyKey` =
    `crypto.randomUUID().replaceAll("-", "")` cacheado por `JSON.stringify` del cuerpo sin la clave.
  - Respuesta `requiere_confirmacion` → `role="alert"` con `Revisa antes de guardar:` + lista de advertencias y botones
    `Guardar de todos modos` (reenvía con `confirmarAdvertencias: true`) y `Volver a editar` (limpia el aviso).
    `guardado` → `onGuardado(version)`.
  - Error: con `details.bloqueos` (arreglo) → `role="alert"` con `No se puede guardar:` + lista; con `details.errores`
    → la lista; con `details.codigo` → `error.message`; si no → `No se pudieron guardar los sectores. Intenta de nuevo.`
  - Botón `Cancelar` → `onCerrar`.
- `app/src/components/GestionFerias.jsx`:
  - Estado `const [catalogoFeria, setCatalogoFeria] = useState(null);`.
  - En la tarjeta, dentro del bloque `rol !== "alcalde" && rol !== "vendedor"` de `GestionFerias.jsx:1852-1864`, un
    botón `type="button"` con texto visible `Sectores` y `aria-label={\`Sectores y puestos de ${feria.nombre}\`}` que hace
    `setCatalogoFeria(feria)` (mismo estilo que «Editar»).
  - Render: `{catalogoFeria && <CatalogoSectores feria={catalogoFeria} onCerrar={() => setCatalogoFeria(null)}
    onGuardado={(version) => { setCatalogoFeria(null); mostrarToast(\`Sectores guardados (versión ${version})\`, "success"); cargarFerias(); }} />}`.
  - Editor de sectores del diálogo de feria (`GestionFerias.jsx:2109-2175`): con `const sectoresGestionados =
    Number(formData.sectoresVersion) > 0;` deshabilitar los inputs de nombre/cantidad, el botón «Nuevo Sector» y los de
    eliminar, y mostrar `<p>Los sectores de esta feria se editan en «Sectores y puestos».</p>`.
- `app/.env.example`: agregar `# Habilita las pantallas que llaman a Cloud Functions (requiere plan Blaze).` y
  `PUBLIC_FUNCIONES_ACTIVAS=false`.
- Nuevos tests `app/tests/unit/funcionesCliente.test.js`, `app/tests/unit/catalogoSectoresUi.test.js`,
  `app/tests/unit/gestionFeriasSectores.test.js`.

**Test completo 1** — `app/tests/unit/funcionesCliente.test.js`
```js
// app/tests/unit/funcionesCliente.test.js — vp-catalogo-sectores, Tarea 4 (no modificar sin el arquitecto).
import { describe, it, expect, vi, beforeEach } from "vitest";

const fb = vi.hoisted(() => ({ appCheck: {}, httpsCallable: null }));
vi.mock("../../src/lib/firebase.js", () => ({ default: { app: "x" }, obtenerAppCheck: () => fb.appCheck }));
vi.mock("firebase/functions", () => ({
  getFunctions: vi.fn(() => ({ region: "southamerica-west1" })),
  connectFunctionsEmulator: vi.fn(),
  httpsCallable: (...args) => fb.httpsCallable(...args),
}));
const { funcionesActivas, llamarFuncion, MENSAJE_FUNCIONES_INACTIVAS, __reiniciarFunciones } = await import("../../src/lib/funcionesCliente.js");
const { MENSAJE_SIN_APP_CHECK } = await import("../../src/lib/ventaServidor.js");

beforeEach(() => {
  __reiniciarFunciones();
  fb.appCheck = {};
  fb.httpsCallable = vi.fn(() => async (datos) => ({ data: { eco: datos } }));
});

describe("funcionesCliente", () => {
  it("la bandera de build habilita las funciones solo con 'true'", () => {
    expect(funcionesActivas({ PUBLIC_FUNCIONES_ACTIVAS: "true" })).toBe(true);
    for (const v of ["false", "1", "TRUE", undefined]) expect(funcionesActivas({ PUBLIC_FUNCIONES_ACTIVAS: v })).toBe(false);
    expect(funcionesActivas({})).toBe(false);
    expect(MENSAJE_FUNCIONES_INACTIVAS).toBe("Disponible al activar el plan Blaze");
  });
  it("llama a la función por nombre y reutiliza el llamable", async () => {
    expect(await llamarFuncion("adminGuardarSectores", { a: 1 })).toEqual({ eco: { a: 1 } });
    expect(await llamarFuncion("adminGuardarSectores", { a: 2 })).toEqual({ eco: { a: 2 } });
    expect(fb.httpsCallable).toHaveBeenCalledTimes(1);
    expect(fb.httpsCallable).toHaveBeenCalledWith({ region: "southamerica-west1" }, "adminGuardarSectores", { timeout: 30000 });
  });
  it("rechaza nombres raros y la falta de App Check", async () => {
    await expect(llamarFuncion("../x", {})).rejects.toThrow("Función desconocida.");
    fb.appCheck = null;
    await expect(llamarFuncion("adminGuardarSectores", {})).rejects.toThrow(MENSAJE_SIN_APP_CHECK);
  });
});
```

**Test completo 2** — `app/tests/unit/catalogoSectoresUi.test.js`
```js
// @vitest-environment jsdom
// app/tests/unit/catalogoSectoresUi.test.js — vp-catalogo-sectores, Tarea 4 (no modificar sin el arquitecto).
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";
import { COLORES_POR_DEFECTO } from "../../src/lib/catalogoSectores.js";

globalThis.React = React;
const estado = vi.hoisted(() => ({ activas: true, llamar: null }));
vi.mock("../../src/lib/funcionesCliente.js", () => ({
  MENSAJE_FUNCIONES_INACTIVAS: "Disponible al activar el plan Blaze",
  funcionesActivas: () => estado.activas,
  llamarFuncion: (...args) => estado.llamar(...args),
}));
const { default: CatalogoSectores } = await import("../../src/components/CatalogoSectores.jsx");
afterEach(cleanup);
beforeEach(() => { estado.activas = true; estado.llamar = vi.fn(); });

const FERIA = {
  id: "f1", nombre: "Feria Sintética", sectoresVersion: 2,
  sectores: [
    { nombre: "Sector Molino", totalPuestos: 20, color: "azul", etiqueta: "M" },
    { nombre: "Sector Tranque", totalPuestos: 5, color: "verde", etiqueta: "T", especiales: [{ nombre: "Estacionamientos" }] },
  ],
};
const ADVERTENCIA = "«Sector Molino» queda sin precio en la matriz para los puestos 21 a 25.";
function montar() {
  const usuario = userEvent.setup();
  const onCerrar = vi.fn();
  const onGuardado = vi.fn();
  render(React.createElement(CatalogoSectores, { feria: FERIA, onCerrar, onGuardado }));
  return { usuario, onCerrar, onGuardado, dialogo: screen.getByRole("dialog", { name: "Sectores y puestos — Feria Sintética" }) };
}
const guardar = () => screen.getByRole("button", { name: "Guardar sectores" });

describe("CatalogoSectores", () => {
  it("es un diálogo accesible con una fila etiquetada por sector", async () => {
    const { dialogo } = montar();
    expect(dialogo.getAttribute("aria-modal")).toBe("true");
    expect(dialogo.contains(document.activeElement)).toBe(true);
    expect(screen.getByLabelText("Nombre del sector 1").value).toBe("Sector Molino");
    expect(screen.getByLabelText("Puestos del sector 1").value).toBe("20");
    expect(screen.getByLabelText("Color del sector 2").value).toBe("verde");
    expect(screen.getByLabelText("Etiqueta del sector 2").value).toBe("T");
    expect(screen.getByLabelText("Ubicaciones especiales del sector 2").value).toBe("Estacionamientos");
    expect(within(screen.getByLabelText("Color del sector 1")).getByRole("option", { name: "Azul" })).toBeTruthy();
    expect(screen.getByText("Versión vigente: 2")).toBeTruthy();
    expect(await violaciones(dialogo)).toEqual([]);
  });

  it("sin la bandera, guardar queda deshabilitado con el aviso de Blaze", () => {
    estado.activas = false;
    montar();
    expect(guardar().disabled).toBe(true);
    expect(screen.getByText("Disponible al activar el plan Blaze")).toBeTruthy();
    expect(estado.llamar).not.toHaveBeenCalled();
  });

  it("valida en el navegador antes de llamar y muestra el error en texto", async () => {
    const { usuario } = montar();
    await usuario.clear(screen.getByLabelText("Nombre del sector 1"));
    await usuario.click(guardar());
    expect(screen.getByRole("alert").textContent).toContain("El sector 1 necesita un nombre de hasta 60 caracteres.");
    expect(estado.llamar).not.toHaveBeenCalled();
  });

  it("advertencias: pide confirmación y reenvía con confirmarAdvertencias", async () => {
    estado.llamar
      .mockResolvedValueOnce({ estado: "requiere_confirmacion", version: 2, advertencias: [ADVERTENCIA], idempotentReplay: false })
      .mockResolvedValueOnce({ estado: "guardado", version: 3, advertencias: [ADVERTENCIA], idempotentReplay: false });
    const { usuario, onGuardado } = montar();
    const puestos = screen.getByLabelText("Puestos del sector 1");
    await usuario.clear(puestos);
    await usuario.type(puestos, "25");
    await usuario.click(guardar());
    expect(estado.llamar).toHaveBeenCalledTimes(1);
    const [nombre, datos] = estado.llamar.mock.calls[0];
    expect(nombre).toBe("adminGuardarSectores");
    expect(datos).toMatchObject({ feriaId: "f1", versionEsperada: 2, confirmarAdvertencias: false });
    expect(datos.idempotencyKey).toMatch(/^[A-Za-z0-9_-]{16,128}$/);
    expect(datos.sectores).toEqual([
      { nombreAnterior: "Sector Molino", nombre: "Sector Molino", totalPuestos: 25, color: "azul", etiqueta: "M", especiales: [] },
      { nombreAnterior: "Sector Tranque", nombre: "Sector Tranque", totalPuestos: 5, color: "verde", etiqueta: "T", especiales: [{ nombre: "Estacionamientos" }] },
    ]);
    const alerta = await screen.findByRole("alert");
    expect(alerta.textContent).toContain("Revisa antes de guardar:");
    expect(alerta.textContent).toContain(ADVERTENCIA);
    expect(onGuardado).not.toHaveBeenCalled();
    await usuario.click(screen.getByRole("button", { name: "Guardar de todos modos" }));
    await vi.waitFor(() => expect(onGuardado).toHaveBeenCalledWith(3));
    expect(estado.llamar).toHaveBeenCalledTimes(2);
    expect(estado.llamar.mock.calls[1][1]).toMatchObject({ confirmarAdvertencias: true, versionEsperada: 2 });
  });

  it("bloqueos del servidor: lista cada motivo en texto", async () => {
    const bloqueos = [
      "No puedes dejar «Sector Molino» con 10 puestos: el puesto #15 tiene una venta o anulación registrada.",
      "La agenda de pagos usa el puesto Sector Molino:12, que dejaría de existir con 10 puestos.",
    ];
    estado.llamar.mockRejectedValueOnce(Object.assign(new Error(bloqueos[0]), {
      code: "functions/failed-precondition", details: { codigo: "catalogo_bloqueado", bloqueos },
    }));
    const { usuario, onGuardado } = montar();
    await usuario.click(guardar());
    const alerta = await screen.findByRole("alert");
    expect(alerta.textContent).toContain("No se puede guardar:");
    for (const b of bloqueos) expect(alerta.textContent).toContain(b);
    expect(onGuardado).not.toHaveBeenCalled();
  });

  it("error con código: mensaje del servidor; sin código: mensaje genérico", async () => {
    estado.llamar
      .mockRejectedValueOnce(Object.assign(new Error("Otra persona cambió los sectores de esta feria. Recarga para ver la versión vigente."), { details: { codigo: "configuracion_desactualizada" } }))
      .mockRejectedValueOnce(new Error("internal"));
    const { usuario } = montar();
    await usuario.click(guardar());
    expect((await screen.findByRole("alert")).textContent).toContain("Otra persona cambió los sectores de esta feria. Recarga para ver la versión vigente.");
    await usuario.click(guardar());
    await vi.waitFor(() => expect(screen.getByRole("alert").textContent).toContain("No se pudieron guardar los sectores. Intenta de nuevo."));
    expect(screen.getByRole("alert").textContent).not.toContain("internal");
  });

  it("ordenar, agregar y quitar con botones con nombre", async () => {
    const { usuario } = montar();
    expect(screen.getByRole("button", { name: "Subir sector 1" }).disabled).toBe(true);
    expect(screen.getByRole("button", { name: "Bajar sector 2" }).disabled).toBe(true);
    await usuario.click(screen.getByRole("button", { name: "Bajar sector 1" }));
    expect(screen.getByLabelText("Nombre del sector 1").value).toBe("Sector Tranque");
    expect(screen.getByLabelText("Nombre del sector 2").value).toBe("Sector Molino");
    await usuario.click(screen.getByRole("button", { name: "Agregar sector" }));
    expect(screen.getByLabelText("Nombre del sector 3").value).toBe("");
    await usuario.click(screen.getByRole("button", { name: "Quitar sector 3" }));
    expect(screen.queryByLabelText("Nombre del sector 3")).toBeNull();
  });

  it("una fila nueva sin etiqueta usa la sugerida y va sin nombreAnterior", async () => {
    estado.llamar.mockResolvedValueOnce({ estado: "guardado", version: 3, advertencias: [], idempotentReplay: false });
    const { usuario, onGuardado } = montar();
    await usuario.click(screen.getByRole("button", { name: "Agregar sector" }));
    await usuario.type(screen.getByLabelText("Nombre del sector 3"), "Zona Gastronómica");
    await usuario.type(screen.getByLabelText("Puestos del sector 3"), "4");
    await usuario.click(guardar());
    await vi.waitFor(() => expect(onGuardado).toHaveBeenCalledWith(3));
    expect(estado.llamar.mock.calls[0][1].sectores[2]).toEqual({
      nombreAnterior: null, nombre: "Zona Gastronómica", totalPuestos: 4, color: COLORES_POR_DEFECTO[2], etiqueta: "ZG", especiales: [],
    });
  });

  it("Esc cierra", async () => {
    const { usuario, onCerrar } = montar();
    await usuario.keyboard("{Escape}");
    expect(onCerrar).toHaveBeenCalled();
  });
});
```

**Test completo 3** — `app/tests/unit/gestionFeriasSectores.test.js`
```js
// @vitest-environment jsdom
// app/tests/unit/gestionFeriasSectores.test.js — vp-catalogo-sectores, Tarea 4 (no modificar sin el arquitecto).
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

globalThis.React = React;
const estado = vi.hoisted(() => ({ rol: "devs", version: 2 }));
const FERIA = () => ({
  nombre: "Feria Sintética", activa: true, fechaInicio: "2026-12-07", fechaFin: "2026-12-08", limiteDiario: 10,
  sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }, { nombre: "Sector Plaza", totalPuestos: 5 }],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 5, precio: 5000 }], rubros: ["Bazar"], tiposProcedencia: ["Local"],
  preciosRubros: [], ...(estado.version ? { sectoresVersion: estado.version } : {}),
});
vi.mock("../../src/hooks/useAuth.js", () => ({
  useAuth: () => ({ user: { uid: "u1", email: "a@b.cl" }, rol: estado.rol, nombre: "Ana", puedeAutorizar: true, signOut: vi.fn() }),
}));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("../../src/lib/funcionesCliente.js", () => ({
  MENSAJE_FUNCIONES_INACTIVAS: "Disponible al activar el plan Blaze", funcionesActivas: () => false, llamarFuncion: vi.fn(),
}));
vi.mock("firebase/firestore", async (original) => ({
  ...(await original()),
  collection: vi.fn(() => ({})),
  doc: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({ docs: [{ id: "f1", data: () => FERIA() }], forEach(fn) { this.docs.forEach(fn); } })),
  getDoc: vi.fn(async () => ({ exists: () => false, data: () => ({}) })),
  setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn(),
}));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCodigoAutorizacion: () => ({ codigo: "", segundosRestantes: 0, error: null }),
  validarCodigoAutorizacion: vi.fn(), registrarHistorial: vi.fn(),
  actualizarFeriaConTarifa: vi.fn(), crearFeriaConTarifa: vi.fn(),
}));
const { default: GestionFerias } = await import("../../src/components/GestionFerias.jsx");
afterEach(() => { cleanup(); estado.rol = "devs"; estado.version = 2; });

describe("Gestión de Ferias: acceso al catálogo de sectores", () => {
  it("devs abre «Sectores y puestos» desde la tarjeta; Esc cierra y el foco vuelve", async () => {
    const usuario = userEvent.setup();
    render(React.createElement(GestionFerias));
    const boton = await screen.findByRole("button", { name: "Sectores y puestos de Feria Sintética" });
    await usuario.click(boton);
    expect(screen.getByRole("dialog", { name: "Sectores y puestos — Feria Sintética" })).toBeTruthy();
    await usuario.keyboard("{Escape}");
    expect(screen.queryByRole("dialog", { name: "Sectores y puestos — Feria Sintética" })).toBeNull();
    expect(document.activeElement).toBe(boton);
  });

  it("alcalde no ve el botón", async () => {
    estado.rol = "alcalde";
    render(React.createElement(GestionFerias));
    await screen.findAllByText("Feria Sintética");
    expect(screen.queryByRole("button", { name: "Sectores y puestos de Feria Sintética" })).toBeNull();
  });

  it("feria versionada: el editor de sectores del diálogo de feria queda de solo lectura con aviso", async () => {
    const usuario = userEvent.setup();
    render(React.createElement(GestionFerias));
    await usuario.click((await screen.findAllByRole("button", { name: /^Editar$/ }))[0]);
    const dialogo = screen.getByRole("dialog", { name: "Editar Feria" });
    expect(within(dialogo).getByText("Los sectores de esta feria se editan en «Sectores y puestos».")).toBeTruthy();
    for (const input of within(dialogo).getAllByPlaceholderText("Nombre del sector")) expect(input.disabled).toBe(true);
    for (const input of within(dialogo).getAllByPlaceholderText("Cantidad de puestos")) expect(input.disabled).toBe(true);
    expect(within(dialogo).getByRole("button", { name: /Nuevo Sector/ }).disabled).toBe(true);
  });

  it("feria legada (sin versión): el editor sigue habilitado", async () => {
    estado.version = 0;
    const usuario = userEvent.setup();
    render(React.createElement(GestionFerias));
    await usuario.click((await screen.findAllByRole("button", { name: /^Editar$/ }))[0]);
    const dialogo = screen.getByRole("dialog", { name: "Editar Feria" });
    expect(within(dialogo).queryByText("Los sectores de esta feria se editan en «Sectores y puestos».")).toBeNull();
    for (const input of within(dialogo).getAllByPlaceholderText("Nombre del sector")) expect(input.disabled).toBe(false);
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 4 --rojo 'cd app && npx vitest run tests/unit/funcionesCliente.test.js tests/unit/catalogoSectoresUi.test.js tests/unit/gestionFeriasSectores.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 4 'cd app && npx vitest run tests/unit/funcionesCliente.test.js tests/unit/catalogoSectoresUi.test.js tests/unit/gestionFeriasSectores.test.js tests/unit/gestionFeriasDialogo.test.js tests/unit/gestionFeriasFocoInicial.test.js tests/unit/gestionFeriasCarga.test.js'
```
Salida esperada: rojo por módulos inexistentes; verde en los tres nuevos y en los de Gestión de Ferias existentes.

**Criterios de aceptación**: el navegador no escribe sectores en ninguna ruta nueva (solo `llamarFuncion`); errores en
texto con `role="alert"`; teclado completo (Tab atrapado, Esc, foco de vuelta); axe sin violaciones.
Commit: `feat(panel): diálogo «Sectores y puestos» que guarda por la función adminGuardarSectores`.

## Tarea 5 — La grilla consume el catálogo: `BotonSector` con color AA y etiqueta

**Archivos**
- Nuevo `app/src/components/BotonSector.jsx` —
  `export default function BotonSector({ sector, indice, seleccionado, onSeleccionar })`:
  `<button type="button" aria-pressed={seleccionado} onClick={() => onSeleccionar(sector.nombre)}>` con
  `estilo = estiloSector(sector, indice)`; clases base `inline-flex items-center gap-1 px-2 md:px-2.5 py-1 rounded
  text-[10px] md:text-xs font-semibold min-h-[44px] min-w-[44px] transition-colors focus:outline-none
  focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-blue-700 motion-reduce:transition-none`;
  seleccionado → `${estilo.clases} shadow`; no seleccionado → `bg-slate-200 text-slate-800 hover:bg-slate-300 border
  border-slate-300`. Contenido: `<span data-muestra-sector aria-hidden="true" className={\`${estilo.clases} inline-flex
  items-center justify-center rounded px-1 min-w-[1.25rem]\`}>{estilo.etiqueta}</span>` + texto
  `sector.nombre.replace("Sector ", "")`.
- `app/src/components/GestionPuestos.jsx:3549-3568`: reemplazar el `map` con la paleta inline por
  `{sectoresConfig.map((sector, index) => (<BotonSector key={sector.nombre} sector={sector} indice={index}
  seleccionado={selectedSector === sector.nombre} onSeleccionar={handleSectorChange} />))}` e importar `BotonSector`.
  No tocar nada más del archivo.
- Nuevo test `app/tests/unit/botonSector.test.js`.

**Test completo** — `app/tests/unit/botonSector.test.js`
```js
// @vitest-environment jsdom
// app/tests/unit/botonSector.test.js — vp-catalogo-sectores, Tarea 5 (no modificar sin el arquitecto).
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { dirname, resolve } from "node:path";
import { fileURLToPath } from "node:url";
import { render, cleanup, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";
import { PALETA_SECTORES, COLORES_POR_DEFECTO } from "../../src/lib/catalogoSectores.js";

globalThis.React = React;
const AQUI = dirname(fileURLToPath(import.meta.url));
const { default: BotonSector } = await import("../../src/components/BotonSector.jsx");
afterEach(cleanup);
const montar = (props) => render(React.createElement("div", null,
  React.createElement(BotonSector, { indice: 0, seleccionado: false, onSeleccionar: () => {}, ...props })));
const MOLINO = { nombre: "Sector Molino", totalPuestos: 20, color: "verde", etiqueta: "M" };

describe("BotonSector", () => {
  it("seleccionado: color del catálogo, aria-pressed y etiqueta", () => {
    montar({ sector: MOLINO, seleccionado: true });
    const boton = screen.getByRole("button", { name: "Molino" });
    expect(boton.getAttribute("aria-pressed")).toBe("true");
    for (const clase of PALETA_SECTORES.verde.clases.split(" ")) expect(boton.className).toContain(clase);
    expect(boton.textContent).toContain("M");
  });

  it("no seleccionado: neutro, con muestra de color y etiqueta (el color no es el único dato)", () => {
    montar({ sector: MOLINO });
    const boton = screen.getByRole("button", { name: "Molino" });
    expect(boton.getAttribute("aria-pressed")).toBe("false");
    expect(boton.className).not.toContain("bg-emerald-700");
    const muestra = boton.querySelector("[data-muestra-sector]");
    expect(muestra.getAttribute("aria-hidden")).toBe("true");
    expect(muestra.className).toContain("bg-emerald-700");
    expect(muestra.textContent).toBe("M");
  });

  it("sin color guardado usa el color por defecto del índice y la etiqueta sugerida", () => {
    montar({ sector: { nombre: "Sector Tranque", totalPuestos: 5 }, indice: 1, seleccionado: true });
    const boton = screen.getByRole("button", { name: "Tranque" });
    expect(boton.className).toContain(PALETA_SECTORES[COLORES_POR_DEFECTO[1]].clases.split(" ")[0]);
    expect(boton.querySelector("[data-muestra-sector]").textContent).toBe("T");
  });

  it("clic y teclado seleccionan el sector; área táctil y foco visible", async () => {
    const onSeleccionar = vi.fn();
    const usuario = userEvent.setup();
    montar({ sector: MOLINO, onSeleccionar });
    const boton = screen.getByRole("button", { name: "Molino" });
    await usuario.click(boton);
    boton.focus();
    await usuario.keyboard("{Enter}");
    expect(onSeleccionar).toHaveBeenCalledTimes(2);
    expect(onSeleccionar).toHaveBeenCalledWith("Sector Molino");
    expect(boton.className).toContain("min-h-[44px]");
    expect(boton.className).toContain("min-w-[44px]");
    expect(boton.className).toContain("focus-visible:ring-2");
  });

  it("axe sin violaciones", async () => {
    const { container } = montar({ sector: MOLINO, seleccionado: true });
    expect(await violaciones(container)).toEqual([]);
  });

  it("GestionPuestos usa BotonSector y ya no trae la paleta inline de sectores", () => {
    const fuente = readFileSync(resolve(AQUI, "../../src/components/GestionPuestos.jsx"), "utf8");
    expect(fuente).toContain("<BotonSector");
    expect(fuente).not.toContain('{ active: "bg-purple-600", hover: "hover:bg-purple-100" }');
  });
});
```

**Verificación**
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 5 --rojo 'cd app && npx vitest run tests/unit/botonSector.test.js'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores 5 'cd app && npx vitest run tests/unit/botonSector.test.js && npm run test:unit'
```
Salida esperada: verde en `botonSector.test.js`; `test:unit` sin fallos nuevos frente a `base-unit-fallos.txt`.

**Criterios de aceptación**: mismo comportamiento de selección (`handleSectorChange`), color del catálogo con contraste
AA, etiqueta visible. Commit: `feat(puestos): botones de sector con color y etiqueta del catálogo`.

## Tarea 6 — Verificación final

Comandos (todos registrados):
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores final 'cd app && npm run test:unit > /tmp/claude-1000/vp-catalogo-sectores/final-unit.log 2>&1; sed "s/\x1b\[[0-9;]*m//g" /tmp/claude-1000/vp-catalogo-sectores/final-unit.log | grep -E "^ ?(FAIL|×)" | sort -u > /tmp/claude-1000/vp-catalogo-sectores/final-unit-fallos.txt; diff /tmp/claude-1000/vp-catalogo-sectores/base-unit-fallos.txt /tmp/claude-1000/vp-catalogo-sectores/final-unit-fallos.txt && echo UNIT_SIN_FALLOS_NUEVOS'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores final 'bash /tmp/claude-1000/vp-catalogo-sectores/funciones-emu.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores final 'bash /tmp/claude-1000/vp-catalogo-sectores/comparar-reglas.sh'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores final 'cd app && node functions/scripts/copiarCompartido.mjs --verificar && npm run build && PUBLIC_FUNCIONES_ACTIVAS=true npm run build'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-catalogo-sectores final 'universal-pattern-detector --with-semgrep .'
```
Salida esperada: `UNIT_SIN_FALLOS_NUEVOS`; funciones (unit + integración, incluido `http.test.js`) en verde;
`comparar-reglas.sh` → `IDENTICAS`; `functions/compartido coincide con src/lib.` y ambos builds sin error;
escáneres con salida 0 (un hallazgo alto se corrige en el código de este plan y se vuelve a correr todo).
Además: `git diff --stat <base>..HEAD` solo muestra archivos listados en este plan.

**Criterios de aceptación**: todo lo anterior; `git status` limpio; cinco commits de las tareas 1-5 (más el de
correcciones de escáneres si lo hubo), en español y sin atribución a IA.

## Fuera de alcance

- Hacer **vendibles** las ubicaciones especiales (puestos especiales en la grilla, en `registrarVenta` o en
  `precioDinamicoFeria`): aquí el catálogo de especiales es declarativo y solo alimenta advertencias.
- Cascada de renombre/eliminación hacia `precios`, `preciosRubros` y `agendaPagos` (hoy se bloquea con mensaje).
- Editar `paridad` (Molino), `layout` o `id` de un sector desde el catálogo (se conservan tal cual).
- Retirar el editor de sectores del diálogo de feria para ferias legadas, ni migrar en lote ferias a `sectoresVersion`.
- Exponer `permisos` en `useAuth`: la UI muestra el botón a devs/admin y el servidor exige `gestion_puestos`.
- Colores de sector en `PresentacionGrid`, `Dashboard`, `ListaPreciosModal` (`COLORES_SECTOR`) y en el editor del
  diálogo de feria; datalist de especiales en `MatrizPrecios`.
- Reservas vigentes sobre puestos que quedarían fuera del nuevo total.
- Unificar `verificarSesion`/permisos de venta y de administración en un módulo común de funciones.
- Corregir el límite `numeroPuesto` 100000 de `configuracionFeria.js` (inconsistente con `idDeGrilla` 9999).
- Despliegue de funciones, reglas o índices (Blaze inactivo) y corregir fallos de la línea base.

PLAN_LISTO
