# Plan: hotfix del formulario público de inscripción (forasteros + configuración dinámica) sobre main

Slug: `vp-hotfix-formulario`. Repo `muni-graneros/venta-puestos`. Worktree (ya creado por César):
`/home/cesar/Dev/muni/.worktrees/vp-hotfix-formulario-20261106`, rama `hotfix/claude-formulario-forasteros-20261106`
desde `origin/main` (`b97336b`). Hotfix de hosting, **sin funciones**: la ADR-001 no aplica a este plan.

## Instrucciones al constructor

- Trabaja SOLO en `/home/cesar/Dev/muni/.worktrees/vp-hotfix-formulario-20261106`. Al empezar:
  `/home/cesar/Dev/scripts/sesion tomar . "vp-hotfix-formulario"`; al terminar `sesion soltar .`.
- Antes de la Tarea 1: `git -C /home/cesar/Dev/muni/.worktrees/vp-hotfix-formulario-20261106 rev-parse --abbrev-ref HEAD`
  debe imprimir `hotfix/claude-formulario-forasteros-20261106` y `git status --porcelain` debe estar vacío. Si no, DETENTE.
- `cd app && npm ci` (el worktree no trae `node_modules`). No cambies `package.json` ni `package-lock.json`: no hace
  falta ninguna dependencia nueva (`@testing-library/react` 16.3.3, `@testing-library/user-event` 14.6.8, `jsdom`
  30.1.3 y `vitest` 5.0.5 ya están). Si creyeras que falta una, versión exacta con `npm view <pkg> version` y DETENTE.
- **Prohibido tocar** `app/firestore.rules`, `app/firestore.indexes.json`, `app/functions/**`, `.github/**`,
  `app/firebase*.json` y la skill del arquitecto. Las reglas de main están certificadas en producción.
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-hotfix-formulario <N|final> [--rojo] '<cmd>'`.
  En cada tarea: primero el test en ROJO con `--rojo`, luego la implementación mínima y el VERDE.
- Commits: uno por tarea, `git add <rutas nuevas exactas>` y `git commit --only -- <rutas>`, mensaje en español,
  convencional, con el porqué, **sin atribución a IA** (ni `Co-Authored-By`). La Tarea 1 usa `git cherry-pick`
  (conserva autor y mensajes originales).
- Los tests de este plan se copian TAL CUAL. Si uno parece mal, DETENTE y repórtalo; no lo "arregles".
- Nada de PII en `console.*`. Textos en español exactamente como los da el plan.
- NO hagas push, PR, deploy ni `firebase` contra proyectos reales.

## Diagnóstico

Líneas del estado tras la Tarea 1 (idéntico a `feature/claude-form-forasteros-20261106` en `d69935f` para estos archivos).

- Forasteros: `git log 9201592..feature/claude-form-forasteros-20261106` = 6 commits `69deb9d` `525baee` `ae913ae`
  `175af38` `132482f` `d69935f` (14 archivos). De los archivos que tocan, **solo `app/src/lib/inscritos.js` difiere**
  entre `origin/main` y la base de integración `9201592` (la integración trae `espejoDesdeFeriaPreservando` y
  `detectarInconsistenciasEspejo`, líneas ~149-226); el hunk de forasteros se inserta tras `accionesInscripcion`
  (~:74), región idéntica. `FormularioInscripcion.jsx`, `Inscritos.jsx`, `inscripcion.js`, `apiFerias.js`,
  `paletaGuarda.test.js`, `inscripcion.test.js`, `formularioInscripcionExito.test.js` son idénticos en ambas.
  Simulación de solo lectura `git merge-tree --write-tree --merge-base=9201592 origin/main d69935f` ⇒ árbol
  `914540a`, **sin conflictos**. Ningún commit depende de código exclusivo de la integración (`Inscritos.jsx` de main
  no importa nada de lo nuevo de `inscritos.js`). No se pudo ejecutar la suite sobre ese árbol desde el arquitecto
  (sandbox): la verifica la Tarea 1.
- En el worktree de forasteros hay trabajo **sin commitear** en `app/tests/unit/inscritosComuna.test.js` (monta el
  panel con jsdom). Si al construir ya está commiteado en la rama, entra en el rango; si no, NO se copia.
- `app/src/components/FormularioInscripcion.jsx:248-257`: lee `inscripciones_publicas/{id}` y solo mira `abierta`;
  ignora `camposOpcionales`, `preguntas`, comunas, ventana.
- `FormularioInscripcion.jsx:327-335` (`cambiarComuna`): el aviso al instante está fijo a Graneros (`esGraneros`).
- `FormularioInscripcion.jsx:343-355`: `datos` sin `respuestas`; `validarInscripcion(datos)` sin configuración.
- `FormularioInscripcion.jsx:457-469`: el cuerpo enviado nunca lleva `respuestas`.
- `FormularioInscripcion.jsx:486` y `:551-562`: `clasificarRespuesta(respuesta, ETIQUETAS)` y el resumen filtran por
  `ETIQUETAS` fijas ⇒ un 422 `respuestas.<id>` cae en "generales" y no llega a su pregunta.
- `FormularioInscripcion.jsx:506-517`: un único estado "cerrado"; no hay "aún no abre" ni "ya cerró".
- `FormularioInscripcion.jsx:657-690`: edad y género se pintan siempre.
- `FormularioInscripcion.jsx:745-751`: ayuda de comuna fija ("…no viven en Graneros.").
- `FormularioInscripcion.jsx:797-799`: "Datos tratados" fijo (Ley 21.719: debe reflejar lo que de verdad se pide).
- `app/src/lib/inscripcion.js:119-189`: `validarInscripcion(datos)` valida edad (`:142-152`) y género (`:154`) siempre
  y la comuna con `errorDeComuna` (`:160-162`), que solo excluye Graneros (`comunasChile.js:108-113`).
- `app/src/lib/respuestaInscripcion.js:37-85`: no hay rama para `cupo_inscripciones_agotado`; un 409 de cupo sale como
  "No pudimos enviar tu inscripción" con la ayuda de reintentar, que es falso.
- `app/src/lib/apiFerias.js:5-13`: el comentario del contrato no menciona `respuestas` ni el 409 de cupo.
- Contrato API (plan `api-formulario-sin-feria`, `.superpowers/minimax/api-formulario-sin-feria/plan.md:150-200`):
  omisiones `camposOpcionales`⇒`{edad:true,genero:true}`, `preguntas`⇒`[]`, `comunasPermitidas`⇒`null`,
  `comunasExcluidas`⇒`["06106"]`; configuración corrupta ⇒ 403 `cerrada` (falla cerrada); ventana
  `abreEn <= ahora < cierraEn`; mensajes `Responde esta pregunta.`, `Máximo <max> caracteres.`,
  `Ingresa un número entre 0 y <max>.`, `Elige una de las opciones.`, `Responde sí o no.`; comuna fuera de regla
  `Tu comuna no puede inscribirse en este formulario.` (Graneros conserva su mensaje); 409
  `cupo_inscripciones_agotado` `Se completó el cupo de inscripciones de este formulario.`; 403 ventana
  `…aún no abren.` / `…ya cerraron.`. El contador de cupo NO está en el espejo ⇒ el cliente solo sabe "cupo completo"
  por el 409.
- Riesgos fuera del front (para el arquitecto jefe, no se arreglan aquí):
  - `app/firestore.rules:1076-1080` (main): `update` del espejo exige `keys().hasOnly([nombre, ubicacion, fechaInicio,
    fechaFin, rubros, tiposProcedencia, abierta, actualizado])` sobre el documento resultante ⇒ con claves de
    configuración, `GestionFerias.jsx:716-722` (`merge:true`) queda DENEGADO, y `Inscritos.jsx:361-364`
    (`setDoc` sin merge) las BORRA al abrir/cerrar desde el panel (vuelve a la omisión: excluye Graneros, sin
    ventana ni cupo). Con reglas congeladas: los formularios configurados se abren/cierran solo por artisan.
  - API de producción (`ferias-api-graneros` `origin/main` `a9dd9a8`, `NormalizadorInscripcion.php:128-147`): sin
    `tipoProcedencia` descarta `comunaOrigen` y no rechaza Graneros ⇒ **este front exige desplegar antes la API con
    forasteros** (y `api-formulario-sin-feria` para que la configuración tenga efecto en servidor).
  - Plan API `api-formulario-sin-feria:377-383`: el test espera aceptar `"Pan amasado"` (11 caracteres) con `max: 10`;
    contradice su propia regla `mb_strlen > max`. Aquí se sigue la regla (los tests usan `max` holgado).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son funciones puras de lectura/validación de un mapa y un render
  condicional por `tipo` con cuatro ramas fijas del contrato; un Strategy o Factory añadiría indirección sin acoplamiento
  probado ni variantes futuras conocidas.

## Tarea 1: traer forasteros a la rama hotfix (cherry-pick)

Archivos (los de los commits): `app/src/components/ComboboxComuna.jsx`, `app/src/components/FormularioInscripcion.jsx`,
`app/src/components/Inscritos.jsx`, `app/src/data/comunas-chile.json`, `app/src/lib/comunasChile.js`,
`app/src/lib/inscripcion.js`, `app/src/lib/inscritos.js`, `app/tests/unit/comboboxComuna.test.js`,
`app/tests/unit/comunasChile.test.js`, `app/tests/unit/formularioInscripcionExito.test.js`,
`app/tests/unit/formularioInscripcionForasteros.test.js`, `app/tests/unit/inscripcion.test.js`,
`app/tests/unit/inscritosComuna.test.js`, `app/tests/unit/paletaGuarda.test.js`.

Pasos:
1. Rango vigente: `git log --oneline 9201592..feature/claude-form-forasteros-20261106` (hoy 6 commits hasta `d69935f`;
   si hay más, entran todos). Anota los SHA en `verificacion.txt` con
   `verificar.sh vp-hotfix-formulario 1 'git log --oneline 9201592..feature/claude-form-forasteros-20261106'`.
2. ROJO: `verificar.sh vp-hotfix-formulario 1 --rojo 'cd app && npx vitest run tests/unit/formularioInscripcionForasteros.test.js tests/unit/comunasChile.test.js tests/unit/comboboxComuna.test.js tests/unit/inscritosComuna.test.js'`
   (falla: no existen).
3. `git cherry-pick 9201592..feature/claude-form-forasteros-20261106` (sin `-n`; un commit por original).
4. Conflictos: no se esperan. Si aparece uno en `app/src/lib/inscritos.js`, conserva el lado de main (`ours`) en las
   funciones `espejoDesdeFeria*`/`detectarInconsistenciasEspejo` (main NO debe recibir las de la integración) y añade
   solo `textoProcedencia` tal como está en `175af38`. En `Inscritos.jsx` o `paletaGuarda.test.js` toma el lado del
   commit (`theirs`), que es idéntico a main salvo el cambio de forasteros. Cualquier otro conflicto: `git cherry-pick
   --abort` y DETENTE. Toda adaptación se explica en el informe.
5. Comprobación de que las reglas no cambian: `git diff --exit-code origin/main -- app/firestore.rules app/functions`.

Test: los del rango (copiados por el cherry-pick), sin cambios. Criterio extra (guarda):

```bash
cd app && npx vitest run tests/unit/formularioInscripcionForasteros.test.js tests/unit/comunasChile.test.js \
  tests/unit/comboboxComuna.test.js tests/unit/inscritosComuna.test.js tests/unit/inscripcion.test.js \
  tests/unit/formularioInscripcionExito.test.js tests/unit/paletaGuarda.test.js
```

Verificación: `verificar.sh vp-hotfix-formulario 1 'cd app && npx vitest run tests/unit'` ⇒ `Test Files  N passed`, 0
failed. Además `verificar.sh vp-hotfix-formulario 1 'git diff --exit-code origin/main -- app/firestore.rules app/functions'` ⇒ salida 0.

Criterios: `git log --oneline origin/main..HEAD` muestra exactamente los commits del rango; suite unitaria verde;
reglas y funciones idénticas a main.

## Tarea 2: lectura y validación de la configuración del formulario (módulo puro)

Archivos: crear `app/src/lib/configFormulario.js`; crear `app/tests/unit/configFormulario.test.js`.

Contrato (JS, sin Firebase ni DOM; espejo de `ConfiguracionFormulario` de la API leída SIN `estricto`):

```js
// app/src/lib/configFormulario.js
import { COMUNAS_CHILE, CUT_GRANEROS, MENSAJE_COMUNA_FALTA, MENSAJE_COMUNA_DESCONOCIDA,
  MENSAJE_COMUNA_NO_PERMITIDA, buscarComuna, normalizarComuna } from "./comunasChile.js";

export const CAMPOS_OPCIONALES = ["edad", "genero"];
export const TIPOS_PREGUNTA = ["texto", "numero", "seleccion", "sino"];
export const MAX_PREGUNTAS = 8;
export const MAX_TEXTO = 200;
export const MAX_NUMERO = 1_000_000;
export const TOPE_INSCRIPCIONES = 100_000;
export const PATRON_ID_PREGUNTA = /^[a-z][a-z0-9_]{1,31}$/;
export const MENSAJE_COMUNA_FUERA_DE_REGLA = "Tu comuna no puede inscribirse en este formulario.";

/** Config normalizada, o null si el espejo trae configuración corrupta (⇒ el formulario se trata como cerrado). */
export function leerConfigFormulario(espejo) {}
/** "antes" | "abierta" | "despues"  (abierta si abreEn <= ahora < cierraEn; sin fechas ⇒ "abierta"). */
export function estadoVentana(config, ahora = new Date()) {}
/** (permitidas === null || permitidas.includes(cut)) && !excluidas.includes(cut) */
export function permiteComuna(config, cut) {}
/** Mensaje de error de la comuna según la config, o null. */
export function errorDeComunaSegun(config, texto) {}
/** Texto de ayuda bajo el campo comuna, o null. */
export function ayudaComuna(config) {}
/** { valores, errores } con claves de error "respuestas.<id>". Con errores, valores = {}. */
export function validarRespuestas(preguntas, respuestas) {}
/** Fecha y hora en es-CL, zona America/Santiago. */
export function formatearFechaHora(fecha) {}
/** Id del control de la pregunta en el DOM: "pregunta-<id>". */
export function idCampoPregunta(id) {}
/** Id al que lleva el enlace del resumen: el control, o su primera opción "…-si" en sí/no. */
export function idFocoPregunta(pregunta) {}
/** Lista "Datos tratados" del aviso de privacidad según lo que el formulario pide. */
export function datosTratados(config) {}
```

Reglas exactas de `leerConfigFormulario(espejo)` (espejo no objeto ⇒ `{}`; claves ajenas se ignoran):
- `camposOpcionales`: `undefined`/`null`/`[]` ⇒ `{edad:true, genero:true}`. Si no es objeto plano ⇒ `null`. Clave fuera
  de `CAMPOS_OPCIONALES` o valor no booleano ⇒ `null`. Las que falten valen `true`.
- `preguntas`: `undefined`/`null` ⇒ `[]`. No arreglo o `length > MAX_PREGUNTAS` ⇒ `null`. Por pregunta: `id` string que
  cumple `PATRON_ID_PREGUNTA` y único; `etiqueta` string que recortada mide 1..120 y sin `\p{Cc}`; `tipo` en
  `TIPOS_PREGUNTA`; `obligatoria` booleano o ausente (⇒ `false`); en `seleccion` `opciones` es arreglo de 1..20 strings
  únicos, recortados, 1..80 caracteres (se guardan recortados); en los demás tipos `opciones` debe estar ausente;
  `max`: en `texto` entero 1..`MAX_TEXTO` (omisión 200), en `numero` entero 0..`MAX_NUMERO` (omisión 1 000 000), en
  `seleccion`/`sino` debe estar ausente. Cualquier fallo ⇒ `null`. Forma normalizada con claves en orden
  `id, etiqueta, tipo, obligatoria` y luego `opciones` (solo selección) o `max` (solo texto y número). La lista negra
  de datos sensibles la aplica la API al escribir; el cliente no la repite.
- `comunasPermitidas`: `undefined`/`null` ⇒ `null`; si viene: arreglo NO vacío de strings `^\d{5}$` existentes en
  `COMUNAS_CHILE`, sin repetir; si no ⇒ `null` (config). `comunasExcluidas`: `undefined`/`null` ⇒ `[CUT_GRANEROS]`; si
  viene: igual pero puede ser `[]`.
- `abreEn`/`cierraEn`: `undefined`/`null` ⇒ `null`; si no, string que cumpla
  `/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}(:\d{2}(\.\d{1,9})?)?(Z|[+-]\d{2}:\d{2})$/`; la fracción se recorta/rellena a 3
  dígitos antes de `new Date(...)`; fecha inválida ⇒ `null` (config). Ambas presentes y `cierraEn <= abreEn` ⇒ `null`.
- `maxInscripciones`: `undefined`/`null` ⇒ `null`; si no, `Number.isInteger` en 1..`TOPE_INSCRIPCIONES`; si no ⇒ `null`.
- Devuelve `{ camposOpcionales, preguntas, comunasPermitidas, comunasExcluidas, abreEn, cierraEn, maxInscripciones }`
  (fechas como `Date`).

`errorDeComunaSegun(config, texto)`: vacío tras `normalizarComuna` ⇒ `MENSAJE_COMUNA_FALTA`; `buscarComuna` null ⇒
`MENSAJE_COMUNA_DESCONOCIDA`; `!permiteComuna` ⇒ `MENSAJE_COMUNA_NO_PERMITIDA` si el CUT es `CUT_GRANEROS`, si no
`MENSAJE_COMUNA_FUERA_DE_REGLA`; si no `null`.

`ayudaComuna(config)`: con `comunasPermitidas` ⇒ `"Pueden inscribirse personas de: " + nombres.join(", ") + "."`
(nombres oficiales en el orden de la config); si `comunasExcluidas` incluye `CUT_GRANEROS` ⇒
`"Esta inscripción es para personas que no viven en Graneros."` (texto de hoy); si `comunasExcluidas` no está vacía ⇒
`"No pueden inscribirse personas de: " + nombres.join(", ") + "."`; si no `null`.

`validarRespuestas(preguntas, respuestas)`: si `respuestas` no es objeto plano se toma `{}`; claves desconocidas se
descartan. Por pregunta en orden: valor `undefined`, `null` o string vacío tras `trim()` ⇒ si `obligatoria`
`"Responde esta pregunta."`, si no se omite. `texto`: debe ser string (si no, `"Responde esta pregunta."`); se reemplaza
`/\p{Cc}/gu` por espacio y se recorta; longitud en puntos de código (`[...s].length`) `> max` ⇒
`` `Máximo ${max} caracteres.` ``. `numero`: entero (`Number.isInteger`) o string que cumple `^\d{1,7}$` tras `trim()`,
convertido a número en 0..max; si no ⇒ `` `Ingresa un número entre 0 y ${max}.` ``. `seleccion`: string idéntico a una
opción; si no ⇒ `"Elige una de las opciones."`. `sino`: booleano estricto; si no ⇒ `"Responde sí o no."`.

`formatearFechaHora(fecha)`: `new Intl.DateTimeFormat("es-CL", { day: "numeric", month: "long", year: "numeric",
hour: "2-digit", minute: "2-digit", hourCycle: "h23", timeZone: "America/Santiago" }).format(fecha)`.

`datosTratados(config)`: une con `", "` y `" y "` antes del último:
`["nombre", "RUT", "celular", "correo electrónico", edad?"edad", genero?"género", "giro o rubro",
preguntas.length>0?"respuestas a las preguntas del formulario", "dirección o comuna de origen"]` + `"."`. Con la
config por omisión da exactamente el texto de hoy.

Test `app/tests/unit/configFormulario.test.js`:

```js
// app/tests/unit/configFormulario.test.js — no modificar sin el arquitecto.
// Espejo en el cliente del contrato de la API (api-formulario-sin-feria): la validación de aquí
// es para avisar antes de enviar; la frontera de seguridad es la API.
import { describe, it, expect } from "vitest";
import {
  leerConfigFormulario,
  estadoVentana,
  permiteComuna,
  errorDeComunaSegun,
  ayudaComuna,
  validarRespuestas,
  formatearFechaHora,
  idCampoPregunta,
  idFocoPregunta,
  datosTratados,
  MENSAJE_COMUNA_FUERA_DE_REGLA,
} from "../../src/lib/configFormulario.js";
import {
  MENSAJE_COMUNA_NO_PERMITIDA,
  MENSAJE_COMUNA_FALTA,
  MENSAJE_COMUNA_DESCONOCIDA,
} from "../../src/lib/comunasChile.js";

const PREGUNTAS = [
  { id: "producto", etiqueta: "¿Qué vas a vender?", tipo: "texto", obligatoria: true, max: 20 },
  { id: "metros", etiqueta: "Metros", tipo: "numero", obligatoria: false, max: 12 },
  { id: "toldo", etiqueta: "Toldo", tipo: "sino", obligatoria: true },
  { id: "turno", etiqueta: "Turno", tipo: "seleccion", obligatoria: false, opciones: ["Mañana", "Tarde"] },
];

describe("leerConfigFormulario", () => {
  it("un espejo sin configuración da exactamente el comportamiento de hoy", () => {
    expect(leerConfigFormulario({ nombre: "Feria", abierta: true, tiposProcedencia: ["Local"] })).toEqual({
      camposOpcionales: { edad: true, genero: true },
      preguntas: [],
      comunasPermitidas: null,
      comunasExcluidas: ["06106"],
      abreEn: null,
      cierraEn: null,
      maxInscripciones: null,
    });
    expect(leerConfigFormulario(null)).toEqual(leerConfigFormulario({}));
    expect(leerConfigFormulario({ camposOpcionales: [] }).camposOpcionales).toEqual({ edad: true, genero: true });
  });

  it("lee una configuración completa y completa las omisiones", () => {
    const cfg = leerConfigFormulario({
      camposOpcionales: { edad: false },
      preguntas: [
        { id: "producto", etiqueta: " ¿Qué vendes? ", tipo: "texto", obligatoria: true },
        { id: "metros", etiqueta: "Metros", tipo: "numero" },
        { id: "turno", etiqueta: "Turno", tipo: "seleccion", obligatoria: false, opciones: [" Mañana ", "Tarde"] },
        { id: "toldo", etiqueta: "Toldo", tipo: "sino", obligatoria: true },
      ],
      comunasPermitidas: ["06101", "06108"],
      comunasExcluidas: [],
      abreEn: "2026-11-09T11:00:00+00:00",
      cierraEn: "2026-11-09T20:00:00.123456789-03:00",
      maxInscripciones: 150,
    });
    expect(cfg.camposOpcionales).toEqual({ edad: false, genero: true });
    expect(cfg.preguntas).toEqual([
      { id: "producto", etiqueta: "¿Qué vendes?", tipo: "texto", obligatoria: true, max: 200 },
      { id: "metros", etiqueta: "Metros", tipo: "numero", obligatoria: false, max: 1000000 },
      { id: "turno", etiqueta: "Turno", tipo: "seleccion", obligatoria: false, opciones: ["Mañana", "Tarde"] },
      { id: "toldo", etiqueta: "Toldo", tipo: "sino", obligatoria: true },
    ]);
    expect(cfg.comunasPermitidas).toEqual(["06101", "06108"]);
    expect(cfg.comunasExcluidas).toEqual([]);
    expect(cfg.abreEn.toISOString()).toBe("2026-11-09T11:00:00.000Z");
    expect(cfg.cierraEn.toISOString()).toBe("2026-11-09T23:00:00.123Z");
    expect(cfg.maxInscripciones).toBe(150);
  });

  it.each([
    ["opcional desconocido", { camposOpcionales: { rut: true } }],
    ["opcional no booleano", { camposOpcionales: { edad: "si" } }],
    ["opcionales no objeto", { camposOpcionales: "edad" }],
    ["preguntas no lista", { preguntas: "x" }],
    ["más de 8 preguntas", { preguntas: Array.from({ length: 9 }, (_, i) => ({ id: `p${i}x`, etiqueta: "P", tipo: "sino" })) }],
    ["id inválido", { preguntas: [{ id: "1x", etiqueta: "P", tipo: "sino" }] }],
    ["id repetido", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "sino" }, { id: "aa", etiqueta: "Q", tipo: "sino" }] }],
    ["tipo desconocido", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "fecha" }] }],
    ["selección sin opciones", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "seleccion" }] }],
    ["opciones repetidas", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "seleccion", opciones: ["a", "a"] }] }],
    ["opciones en texto", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "texto", opciones: ["a"] }] }],
    ["max en sí/no", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "sino", max: 3 }] }],
    ["max de texto fuera de rango", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "texto", max: 201 }] }],
    ["max de número no entero", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "numero", max: 1.5 }] }],
    ["etiqueta vacía", { preguntas: [{ id: "aa", etiqueta: "  ", tipo: "texto" }] }],
    ["obligatoria no booleana", { preguntas: [{ id: "aa", etiqueta: "P", tipo: "texto", obligatoria: "si" }] }],
    ["comuna inexistente", { comunasExcluidas: ["99999"] }],
    ["comuna mal formada", { comunasPermitidas: ["6101"] }],
    ["permitidas vacía", { comunasPermitidas: [] }],
    ["fecha sin zona", { abreEn: "2026-11-09T08:00:00" }],
    ["fecha que no es texto", { cierraEn: 1731150000 }],
    ["cierre antes de apertura", { abreEn: "2026-11-10T08:00:00-03:00", cierraEn: "2026-11-09T08:00:00-03:00" }],
    ["cupo cero", { maxInscripciones: 0 }],
    ["cupo en texto", { maxInscripciones: "10" }],
    ["cupo sobre el tope", { maxInscripciones: 100001 }],
  ])("configuración corrupta (%s) ⇒ null: el formulario queda cerrado", (_nombre, extra) => {
    expect(leerConfigFormulario({ abierta: true, ...extra })).toBeNull();
  });
});

describe("ventana de apertura", () => {
  it("abierta si abreEn <= ahora < cierraEn; sin fechas siempre abierta", () => {
    const cfg = leerConfigFormulario({ abreEn: "2026-11-09T08:00:00-03:00", cierraEn: "2026-11-09T20:00:00-03:00" });
    expect(estadoVentana(cfg, new Date("2026-11-09T07:59:59-03:00"))).toBe("antes");
    expect(estadoVentana(cfg, new Date("2026-11-09T08:00:00-03:00"))).toBe("abierta");
    expect(estadoVentana(cfg, new Date("2026-11-09T19:59:59-03:00"))).toBe("abierta");
    expect(estadoVentana(cfg, new Date("2026-11-09T20:00:00-03:00"))).toBe("despues");
    expect(estadoVentana(leerConfigFormulario({}), new Date("2000-01-01T00:00:00Z"))).toBe("abierta");
  });

  it("formatea fecha y hora en es-CL con la hora de Chile", () => {
    const texto = formatearFechaHora(new Date("2026-11-09T11:00:00Z"));
    expect(texto).toContain("9 de noviembre de 2026");
    expect(texto).toContain("08:00");
  });
});

describe("regla de comunas", () => {
  it("por omisión excluye Graneros con el mensaje de hoy", () => {
    const cfg = leerConfigFormulario({});
    expect(permiteComuna(cfg, "06106")).toBe(false);
    expect(permiteComuna(cfg, "06101")).toBe(true);
    expect(errorDeComunaSegun(cfg, "graneros")).toBe(MENSAJE_COMUNA_NO_PERMITIDA);
    expect(errorDeComunaSegun(cfg, "")).toBe(MENSAJE_COMUNA_FALTA);
    expect(errorDeComunaSegun(cfg, "Springfield")).toBe(MENSAJE_COMUNA_DESCONOCIDA);
    expect(errorDeComunaSegun(cfg, "Rancagua")).toBeNull();
    expect(ayudaComuna(cfg)).toBe("Esta inscripción es para personas que no viven en Graneros.");
  });

  it("permitidas, exclusión vacía y exclusión de otra comuna", () => {
    expect(MENSAJE_COMUNA_FUERA_DE_REGLA).toBe("Tu comuna no puede inscribirse en este formulario.");
    const solo = leerConfigFormulario({ comunasPermitidas: ["06101"] });
    expect(errorDeComunaSegun(solo, "Machalí")).toBe(MENSAJE_COMUNA_FUERA_DE_REGLA);
    expect(errorDeComunaSegun(solo, "Rancagua")).toBeNull();
    expect(errorDeComunaSegun(solo, "Graneros")).toBe(MENSAJE_COMUNA_NO_PERMITIDA);
    expect(ayudaComuna(solo)).toBe("Pueden inscribirse personas de: Rancagua.");

    const todas = leerConfigFormulario({ comunasExcluidas: [] });
    expect(errorDeComunaSegun(todas, "Graneros")).toBeNull();
    expect(ayudaComuna(todas)).toBeNull();

    const otra = leerConfigFormulario({ comunasExcluidas: ["06108"] });
    expect(errorDeComunaSegun(otra, "Machalí")).toBe(MENSAJE_COMUNA_FUERA_DE_REGLA);
    expect(errorDeComunaSegun(otra, "Graneros")).toBeNull();
    expect(ayudaComuna(otra)).toBe("No pueden inscribirse personas de: Machalí.");
  });
});

describe("validarRespuestas (mismo contrato que la API)", () => {
  it("normaliza valores válidos y descarta claves desconocidas", () => {
    expect(validarRespuestas(PREGUNTAS, { producto: "  Pan\tamasado ", metros: "4", toldo: false, turno: "Tarde", otra: "x" }))
      .toEqual({ valores: { producto: "Pan amasado", metros: 4, toldo: false, turno: "Tarde" }, errores: {} });
    expect(validarRespuestas(PREGUNTAS, { producto: "Pan", toldo: true, metros: "", turno: "" }))
      .toEqual({ valores: { producto: "Pan", toldo: true }, errores: {} });
    expect(validarRespuestas(PREGUNTAS, { producto: "🙂".repeat(20), toldo: true }).errores).toEqual({});
  });

  it("errores por pregunta con los mensajes exactos de la API", () => {
    expect(validarRespuestas(PREGUNTAS, { producto: "a".repeat(21), metros: "13", turno: "Noche" })).toEqual({
      valores: {},
      errores: {
        "respuestas.producto": "Máximo 20 caracteres.",
        "respuestas.metros": "Ingresa un número entre 0 y 12.",
        "respuestas.toldo": "Responde esta pregunta.",
        "respuestas.turno": "Elige una de las opciones.",
      },
    });
    expect(validarRespuestas(PREGUNTAS, { producto: "Pan", toldo: "si", metros: "-1" }).errores).toEqual({
      "respuestas.metros": "Ingresa un número entre 0 y 12.",
      "respuestas.toldo": "Responde sí o no.",
    });
    expect(validarRespuestas(PREGUNTAS, "no es un mapa").errores).toEqual({
      "respuestas.producto": "Responde esta pregunta.",
      "respuestas.toldo": "Responde esta pregunta.",
    });
  });
});

describe("ids del DOM y aviso de privacidad", () => {
  it("ids de control y de foco", () => {
    expect(idCampoPregunta("producto")).toBe("pregunta-producto");
    expect(idFocoPregunta({ id: "producto", tipo: "texto" })).toBe("pregunta-producto");
    expect(idFocoPregunta({ id: "toldo", tipo: "sino" })).toBe("pregunta-toldo-si");
  });

  it("datos tratados: igual que hoy por omisión y fiel a lo que se pide", () => {
    expect(datosTratados(leerConfigFormulario({}))).toBe(
      "nombre, RUT, celular, correo electrónico, edad, género, giro o rubro y dirección o comuna de origen.",
    );
    expect(datosTratados(leerConfigFormulario({
      camposOpcionales: { edad: false, genero: false },
      preguntas: [{ id: "aa", etiqueta: "P", tipo: "sino" }],
    }))).toBe(
      "nombre, RUT, celular, correo electrónico, giro o rubro, respuestas a las preguntas del formulario y dirección o comuna de origen.",
    );
  });
});
```

Verificación: ROJO `verificar.sh vp-hotfix-formulario 2 --rojo 'cd app && npx vitest run tests/unit/configFormulario.test.js'`
(falla: módulo inexistente); VERDE `verificar.sh vp-hotfix-formulario 2 'cd app && npx vitest run tests/unit/configFormulario.test.js'`
⇒ todos pasan. Commit `feat(inscripcion): lee la configuración del formulario del espejo con el mismo contrato que la API`.

Criterios: módulo puro (sin `firebase`, sin `document`); test verde; suite unitaria completa verde.

## Tarea 3: validación del formulario y clasificación de respuestas según la configuración

Archivos: modificar `app/src/lib/inscripcion.js`, `app/src/lib/respuestaInscripcion.js`, `app/src/lib/apiFerias.js`
(solo el comentario del contrato); crear `app/tests/unit/inscripcionConfig.test.js`.

Contratos:
- `validarInscripcion(datos = {}, config = null)`: `const cfg = config ?? leerConfigFormulario({})`. Edad se valida y
  guarda solo si `cfg.camposOpcionales.edad`; género solo si `cfg.camposOpcionales.genero` (desactivados: ni error ni
  clave en `doc`). Comuna: `errorDeComunaSegun(cfg, comunaTexto)` en lugar de `errorDeComuna(comunaTexto)`. Si
  `cfg.preguntas.length > 0`: `validarRespuestas(cfg.preguntas, datos.respuestas)`; sus errores se suman a `errores`;
  sin errores, `doc.respuestas = valores`. Con 0 preguntas `doc` NO lleva `respuestas`. Con `config` nulo/omitido la
  salida es idéntica a la de hoy (los tests existentes de `inscripcion.test.js` no se tocan).
- `clasificarRespuesta`: antes de la rama `cerrada`, añadir
  `if (cuerpo.codigo === "cupo_inscripciones_agotado") return general("cupo", "Cupo completo", cuerpo.mensaje || "Se completó el cupo de inscripciones de este formulario.", "");`
  Lo demás igual (las claves `respuestas.<id>` ya llegan a `porCampo` si están en `etiquetas`).
- `apiFerias.js:5-13`: añadir `respuestas?` al cuerpo y `409 "cupo_inscripciones_agotado"` y `422 "comuna_no_permitida"`
  a las respuestas del comentario. Sin cambio de código.

Test `app/tests/unit/inscripcionConfig.test.js`:

```js
// app/tests/unit/inscripcionConfig.test.js — no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { validarInscripcion } from "../../src/lib/inscripcion.js";
import { leerConfigFormulario, MENSAJE_COMUNA_FUERA_DE_REGLA } from "../../src/lib/configFormulario.js";
import { clasificarRespuesta } from "../../src/lib/respuestaInscripcion.js";

const BASE = {
  nombrePersona: "Ana Prueba Soto",
  rut: "12.345.678-5",
  telefono: "912345678",
  email: "ana@correo.cl",
  edad: "34",
  genero: "Femenino",
  giro: "Repostería",
  comunaOrigen: "Rancagua",
  consentimiento: true,
};

describe("validarInscripcion con la configuración del espejo", () => {
  it("sin configuración es idéntica a la de hoy y no agrega respuestas", () => {
    const hoy = validarInscripcion(BASE);
    expect(hoy.ok).toBe(true);
    expect(validarInscripcion(BASE, null)).toEqual(hoy);
    expect(validarInscripcion(BASE, leerConfigFormulario({}))).toEqual(hoy);
    expect(hoy.doc).not.toHaveProperty("respuestas");
    expect(hoy.doc.edad).toBe(34);
    expect(hoy.doc.genero).toBe("Femenino");
  });

  it("los opcionales desactivados no se validan ni se guardan", () => {
    const cfg = leerConfigFormulario({ camposOpcionales: { edad: false, genero: false } });
    const r = validarInscripcion({ ...BASE, edad: "abc", genero: "Otro" }, cfg);
    expect(r.ok).toBe(true);
    expect(r.doc).not.toHaveProperty("edad");
    expect(r.doc).not.toHaveProperty("genero");
  });

  it("la comuna se valida con la regla del espejo", () => {
    const solo = leerConfigFormulario({ comunasPermitidas: ["06101"] });
    expect(validarInscripcion({ ...BASE, comunaOrigen: "Machalí" }, solo).errores.comunaOrigen)
      .toBe(MENSAJE_COMUNA_FUERA_DE_REGLA);
    const todas = leerConfigFormulario({ comunasExcluidas: [] });
    const r = validarInscripcion({ ...BASE, comunaOrigen: "graneros" }, todas);
    expect(r.ok).toBe(true);
    expect(r.doc.comunaOrigen).toBe("Graneros");
  });

  it("las respuestas se validan por pregunta y viajan en doc.respuestas", () => {
    const cfg = leerConfigFormulario({
      preguntas: [
        { id: "producto", etiqueta: "¿Qué vendes?", tipo: "texto", obligatoria: true },
        { id: "turno", etiqueta: "Turno", tipo: "seleccion", obligatoria: false, opciones: ["Mañana", "Tarde"] },
      ],
    });
    const mal = validarInscripcion({ ...BASE, respuestas: { turno: "Noche" } }, cfg);
    expect(mal.ok).toBe(false);
    expect(mal.errores).toEqual({
      "respuestas.producto": "Responde esta pregunta.",
      "respuestas.turno": "Elige una de las opciones.",
    });
    const bien = validarInscripcion({ ...BASE, respuestas: { producto: " Pan ", turno: "Tarde", extra: "x" } }, cfg);
    expect(bien.ok).toBe(true);
    expect(bien.doc.respuestas).toEqual({ producto: "Pan", turno: "Tarde" });
  });
});

describe("clasificarRespuesta con los códigos nuevos", () => {
  it("409 de cupo agotado tiene título propio y no invita a reintentar", () => {
    expect(clasificarRespuesta({
      status: 409,
      cuerpo: { ok: false, codigo: "cupo_inscripciones_agotado", mensaje: "Se completó el cupo de inscripciones de este formulario." },
    }, {})).toEqual({
      tipo: "general",
      codigo: "cupo",
      titulo: "Cupo completo",
      mensaje: "Se completó el cupo de inscripciones de este formulario.",
      ayuda: "",
    });
  });

  it("422 con respuestas.<id> va a la pregunta si su etiqueta está; lo desconocido queda general", () => {
    expect(clasificarRespuesta({
      status: 422,
      cuerpo: { codigo: "validacion", errores: { "respuestas.turno": "Elige una de las opciones.", otro: "Algo." } },
    }, { "respuestas.turno": "Turno" })).toEqual({
      tipo: "campos",
      porCampo: { "respuestas.turno": "Elige una de las opciones." },
      generales: ["Algo."],
    });
  });

  it("409 duplicada sigue igual", () => {
    const r = clasificarRespuesta({ status: 409, cuerpo: { codigo: "duplicada", mensaje: "Ya existe." } }, {});
    expect(r.codigo).toBe("duplicada");
    expect(r.titulo).toBe("No pudimos enviar tu inscripción");
  });
});
```

Verificación: ROJO `verificar.sh vp-hotfix-formulario 3 --rojo 'cd app && npx vitest run tests/unit/inscripcionConfig.test.js'`;
VERDE el mismo comando y además `verificar.sh vp-hotfix-formulario 3 'cd app && npx vitest run tests/unit/inscripcion.test.js tests/unit/respuestaInscripcion*.test.js tests/unit/avisoErrorInscripcion.test.js'`
(si el glob no encuentra archivo, quítalo del comando y anótalo). Commit
`feat(inscripcion): la validación y los avisos siguen la configuración del formulario (opcionales, preguntas, comunas, cupo)`.

Criterios: tests nuevos y existentes de `inscripcion`/`respuestaInscripcion` verdes sin editarlos.

## Tarea 4: el formulario público renderiza la configuración

Archivos: modificar `app/src/components/FormularioInscripcion.jsx`; crear
`app/tests/unit/formularioInscripcionConfig.test.js`. NO crear componentes en archivos nuevos (el guardián de paleta
excluye solo `FormularioInscripcion.jsx`); el componente de pregunta vive dentro del mismo archivo.

Cambios exactos:
1. Imports: `leerConfigFormulario, estadoVentana, errorDeComunaSegun, ayudaComuna, permiteComuna, formatearFechaHora,
   idCampoPregunta, idFocoPregunta, datosTratados` de `../lib/configFormulario.js`. Quitar `esGraneros` y
   `MENSAJE_COMUNA_NO_PERMITIDA` si quedan sin uso.
2. Estado `const [config, setConfig] = useState(() => leerConfigFormulario({}));` y `form.respuestas: {}`.
3. Carga del espejo (`:255-257`): `const cfg = leerConfigFormulario(datos); if (cfg) setConfig(cfg);`
   `if (datos.abierta !== true || cfg === null) setEstado("cerrado"); else { const v = estadoVentana(cfg); setEstado(v === "abierta" ? "formulario" : v); }`
   (estados nuevos `"antes"` y `"despues"`). La ventana del cliente es solo aviso; la decide la API.
4. Pantallas `"antes"` y `"despues"` con el mismo contenedor y estilos que `"cerrado"` (`:506-517`), texto exacto:
   - antes: `` `Las inscripciones de este formulario aún no abren. Abren el ${formatearFechaHora(config.abreEn)}.` ``
   - despues: `` `Las inscripciones de este formulario ya cerraron. Cerraron el ${formatearFechaHora(config.cierraEn)}.` ``
5. `const etiquetas = { ...ETIQUETAS, ...Object.fromEntries(config.preguntas.map((p) => [`respuestas.${p.id}`, p.etiqueta])) };`
   Usar `etiquetas` en lugar de `ETIQUETAS` en `clasificarRespuesta` (las 3 llamadas) y en `camposConError`.
   `camposAviso.id`: si `campo.startsWith("respuestas.")` ⇒ `idFocoPregunta(pregunta)` de esa pregunta; `giro` como hoy.
6. `cambiarComuna`: `const comuna = buscarComuna(texto); if (comuna && !permiteComuna(config, comuna.cut))
   setErrores(... comunaOrigen: errorDeComunaSegun(config, texto)) else limpiarError("comunaOrigen");`
7. `enviar`: `datos.respuestas = form.respuestas`; `validarInscripcion(datos, config)`; cuerpo con
   `...(config.preguntas.length > 0 ? { respuestas: docValidado.respuestas } : {})`. Rama del emulador: escribir el doc
   SIN `respuestas` (las reglas del emulador no aceptan esa clave): `const { respuestas: _omitida, ...docLocal } = docValidado;`.
8. Edad (`:657-671`) solo si `config.camposOpcionales.edad`; género (`:673-690`) solo si `config.camposOpcionales.genero`.
9. Comuna: `ayuda={ayudaComuna(config) ?? undefined}`.
10. Preguntas: tras el campo comuna y antes del consentimiento, `config.preguntas.map((p) => <PreguntaDinamica key={p.id} .../>)`.
    `PreguntaDinamica({ pregunta, valor, error, onCambiar })`, `pid = idCampoPregunta(pregunta.id)`, error con
    `id={`${pid}-error`}` y `className={ESTILO_ERROR}`:
    - `texto`: `<Campo id={pid} etiqueta={pregunta.etiqueta} obligatorio={pregunta.obligatoria} error={error}>` +
      `<input type="text" id={pid} name={pid} maxLength={pregunta.max} required={pregunta.obligatoria} value={valor ?? ""} className={ESTILO_INPUT} aria-invalid aria-describedby />`.
    - `numero`: igual, `inputMode="numeric"`, `ayuda={`Número entre 0 y ${pregunta.max}.`}`, sin `maxLength`.
    - `seleccion`: `<select id={pid} ...>` con `<option value="">Seleccionar</option>` y una opción por `opciones`.
    - `sino`: `<fieldset className="mb-4" aria-describedby={error ? `${pid}-error` : undefined}>` con
      `<legend className={ESTILO_LABEL}>{etiqueta}{obligatoria ? <span className="font-normal text-slate-600 dark:text-slate-400"> (obligatorio)</span> : null}</legend>`
      y dos `<label className="flex min-h-[44px] items-center gap-3 text-slate-800 dark:text-slate-100">` con
      `<input type="radio" id={`${pid}-si`|`${pid}-no`} name={pid} checked={valor === true|false} onChange={() => onCambiar(true|false)}
      aria-invalid={error ? "true" : undefined} aria-describedby={error ? `${pid}-error` : undefined}
      className="h-6 w-6 shrink-0 border-2 border-slate-400 text-primario-oscuro focus:outline-none focus-visible:ring-2 focus-visible:ring-primario dark:border-slate-500 dark:focus-visible:ring-primario-claro" />`
      y texto `Sí` / `No`.
    `cambiarRespuesta(id, valor)`: actualiza `form.respuestas[id]` y `limpiarError(`respuestas.${id}`)`.
    Todo `className` con `focus-visible:ring-primario` lleva también `dark:focus-visible:ring-primario-claro`
    (`formularioInscripcionA11y.test.js`). No añadir otro `<form` ni otro `type="submit"`.
11. Aviso de privacidad `:797-799`: `<span className="font-semibold">Datos tratados:</span> {datosTratados(config)}`.

Test `app/tests/unit/formularioInscripcionConfig.test.js`:

```js
// @vitest-environment jsdom
// app/tests/unit/formularioInscripcionConfig.test.js — no modificar sin el arquitecto.
// El formulario público lee la configuración del espejo `inscripciones_publicas/{id}`
// (contrato api-formulario-sin-feria). Un espejo sin configuración se ve y se envía como hoy.
import { describe, it, expect, beforeEach, afterEach, vi } from "vitest";
import * as React from "react";
import { render, cleanup, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { formatearFechaHora } from "../../src/lib/configFormulario.js";

globalThis.React = React;

const estado = vi.hoisted(() => ({ espejo: {} }));
const enviarInscripcionMock = vi.fn();

vi.mock("firebase/firestore", () => ({
  doc: () => ({ id: "doc" }),
  getDoc: async () => ({ exists: () => true, data: () => estado.espejo }),
  serverTimestamp: () => 0,
  setDoc: async () => {},
}));
vi.mock("firebase/app-check", () => ({ getToken: async () => ({ token: "jwt-de-prueba" }) }));
vi.mock("../../src/lib/firebase.js", () => ({ obtenerAppCheck: () => ({}), db: {} }));
vi.mock("../../src/lib/apiFerias.js", () => ({
  enviarInscripcion: (...args) => enviarInscripcionMock(...args),
}));
vi.mock("../../src/lib/altoEmbebido.js", () => ({ publicarAlto: () => {} }));
vi.mock("../../src/lib/inscripcion.js", async (importOriginal) => ({
  ...(await importOriginal()),
  esEnvioSospechoso: () => false,
}));

const { default: FormularioInscripcion } = await import("../../src/components/FormularioInscripcion.jsx");

const PREGUNTAS = [
  { id: "producto", etiqueta: "¿Qué vas a vender?", tipo: "texto", obligatoria: true, max: 40 },
  { id: "metros", etiqueta: "Metros de puesto", tipo: "numero", obligatoria: false, max: 12 },
  { id: "toldo", etiqueta: "¿Traes toldo?", tipo: "sino", obligatoria: true },
  { id: "turno", etiqueta: "Turno", tipo: "seleccion", obligatoria: false, opciones: ["Mañana", "Tarde"] },
];

const OK = { status: 201, cuerpo: { ok: true, mensaje: "ok" } };

beforeEach(() => {
  window.history.pushState({}, "", "/inscripcion/form-de-prueba");
  enviarInscripcionMock.mockReset();
});

afterEach(() => cleanup());

const montar = (extra = {}) => {
  estado.espejo = { abierta: true, nombre: "Feria de prueba", ...extra };
  const u = userEvent.setup();
  render(React.createElement(FormularioInscripcion));
  return u;
};

const listo = () => screen.findByRole("button", { name: "Enviar inscripción" });
const botonEnviar = () => screen.getByRole("button", { name: "Enviar inscripción" });

const completarBase = async (u, comuna = "Rancagua") => {
  await u.type(screen.getByLabelText(/Nombre completo/), "Ana Prueba Soto");
  await u.type(screen.getByLabelText(/^RUT/), "123456785");
  await u.type(screen.getByLabelText(/Celular/), "912345678");
  await u.type(screen.getByLabelText(/Correo electrónico/), "ana@correo.cl");
  await u.type(screen.getByLabelText(/Giro o rubro/), "Repostería");
  await u.type(screen.getByRole("combobox", { name: /Comuna donde vives/ }), comuna);
  await u.click(screen.getByLabelText(/Acepto que la Municipalidad/));
};

const completarPreguntasValidas = async (u) => {
  await u.type(screen.getByLabelText("¿Qué vas a vender? (obligatorio)"), "Pan amasado");
  await u.click(screen.getByRole("radio", { name: "No" }));
};

describe("formulario público: compatibilidad sin configuración", () => {
  it("se ve y se envía exactamente como hoy", async () => {
    enviarInscripcionMock.mockResolvedValue(OK);
    const u = montar();
    await listo();
    expect(screen.getByLabelText(/^Edad/)).toBeTruthy();
    expect(screen.getByLabelText(/^Género/)).toBeTruthy();
    expect(screen.queryAllByRole("radio")).toHaveLength(0);
    expect(screen.getByText("Esta inscripción es para personas que no viven en Graneros.")).toBeTruthy();
    expect(document.body.textContent).toContain(
      "Datos tratados: nombre, RUT, celular, correo electrónico, edad, género, giro o rubro y dirección o comuna de origen.",
    );
    await completarBase(u);
    await u.click(botonEnviar());
    await screen.findByRole("heading", { level: 2 });
    const cuerpo = enviarInscripcionMock.mock.calls[0][1];
    expect(Object.keys(cuerpo).sort()).toEqual(
      ["abiertoEn", "comunaOrigen", "consentimiento", "email", "giro", "nombrePersona", "rut", "sitioWeb", "telefono"].sort(),
    );
  });

  it("una configuración corrupta deja el formulario cerrado", async () => {
    montar({ preguntas: "no es una lista" });
    expect(await screen.findByText("Las inscripciones para esta feria no están abiertas.")).toBeTruthy();
    expect(screen.queryByRole("button", { name: "Enviar inscripción" })).toBeNull();
  });
});

describe("formulario público: campos opcionales y preguntas", () => {
  it("oculta los opcionales desactivados y no los envía", async () => {
    enviarInscripcionMock.mockResolvedValue(OK);
    const u = montar({ camposOpcionales: { edad: false, genero: false } });
    await listo();
    expect(screen.queryByLabelText(/^Edad/)).toBeNull();
    expect(screen.queryByLabelText(/^Género/)).toBeNull();
    await completarBase(u);
    await u.click(botonEnviar());
    await screen.findByRole("heading", { level: 2 });
    const cuerpo = enviarInscripcionMock.mock.calls[0][1];
    expect(cuerpo).not.toHaveProperty("edad");
    expect(cuerpo).not.toHaveProperty("genero");
  });

  it("renderiza cada tipo con etiqueta visible, obligatorias marcadas y sí/no como grupo", async () => {
    montar({ preguntas: PREGUNTAS });
    await listo();
    const producto = screen.getByLabelText("¿Qué vas a vender? (obligatorio)");
    expect(producto.id).toBe("pregunta-producto");
    expect(producto.getAttribute("maxlength")).toBe("40");
    expect(producto.required).toBe(true);
    const metros = screen.getByLabelText("Metros de puesto");
    expect(metros.getAttribute("inputmode")).toBe("numeric");
    expect(metros.required).toBe(false);
    const turno = screen.getByLabelText("Turno");
    expect(turno.tagName).toBe("SELECT");
    expect(within(turno).getAllByRole("option").map((o) => o.textContent)).toEqual(["Seleccionar", "Mañana", "Tarde"]);
    const grupo = screen.getByRole("group", { name: "¿Traes toldo? (obligatorio)" });
    const radios = within(grupo).getAllByRole("radio");
    expect(radios.map((r) => r.labels[0].textContent.trim())).toEqual(["Sí", "No"]);
    expect(radios[0].id).toBe("pregunta-toldo-si");
    expect(radios[0].className).toContain("h-6");
    expect(radios[0].className).toContain("w-6");
    expect(document.body.textContent).toContain("respuestas a las preguntas del formulario");
  });

  it("valida en el cliente con el contrato de la API, con el error en texto y enlazado", async () => {
    const u = montar({ preguntas: PREGUNTAS });
    await listo();
    await completarBase(u);
    await u.type(screen.getByLabelText("Metros de puesto"), "13");
    await u.click(botonEnviar());
    expect(enviarInscripcionMock).not.toHaveBeenCalled();
    const producto = screen.getByLabelText("¿Qué vas a vender? (obligatorio)");
    expect(producto.getAttribute("aria-invalid")).toBe("true");
    expect(producto.getAttribute("aria-describedby")).toContain("pregunta-producto-error");
    expect(document.getElementById("pregunta-producto-error").textContent).toBe("Responde esta pregunta.");
    expect(document.getElementById("pregunta-metros-error").textContent).toBe("Ingresa un número entre 0 y 12.");
    expect(document.getElementById("pregunta-toldo-error").textContent).toBe("Responde esta pregunta.");
    expect(screen.getByRole("radio", { name: "Sí" }).getAttribute("aria-describedby")).toContain("pregunta-toldo-error");
    expect(screen.getByRole("link", { name: "¿Qué vas a vender?: Responde esta pregunta." }).getAttribute("href"))
      .toBe("#pregunta-producto");
    expect(screen.getByRole("link", { name: "¿Traes toldo?: Responde esta pregunta." }).getAttribute("href"))
      .toBe("#pregunta-toldo-si");
  });

  it("envía respuestas {id: valor} con los tipos del contrato", async () => {
    enviarInscripcionMock.mockResolvedValue(OK);
    const u = montar({ preguntas: PREGUNTAS });
    await listo();
    await completarBase(u);
    await completarPreguntasValidas(u);
    await u.type(screen.getByLabelText("Metros de puesto"), "4");
    await u.selectOptions(screen.getByLabelText("Turno"), "Tarde");
    await u.click(botonEnviar());
    await screen.findByRole("heading", { level: 2 });
    expect(enviarInscripcionMock.mock.calls[0][1].respuestas).toEqual({
      producto: "Pan amasado",
      metros: 4,
      toldo: false,
      turno: "Tarde",
    });
  });

  it("un 422 respuestas.<id> de la API se muestra en su pregunta", async () => {
    enviarInscripcionMock.mockResolvedValue({
      status: 422,
      cuerpo: { ok: false, codigo: "validacion", errores: { "respuestas.turno": "Elige una de las opciones." } },
    });
    const u = montar({ preguntas: PREGUNTAS });
    await listo();
    await completarBase(u);
    await completarPreguntasValidas(u);
    await u.click(botonEnviar());
    expect(await screen.findByText("Elige una de las opciones.", { selector: "#pregunta-turno-error" })).toBeTruthy();
    expect(screen.getByLabelText("Turno").getAttribute("aria-invalid")).toBe("true");
    expect(screen.getByRole("link", { name: "Turno: Elige una de las opciones." }).getAttribute("href")).toBe("#pregunta-turno");
  });
});

describe("formulario público: ventana, cupo y comunas", () => {
  it("antes de abreEn dice cuándo abre y no muestra el formulario", async () => {
    montar({ abreEn: "2099-01-05T11:00:00+00:00" });
    const fecha = formatearFechaHora(new Date("2099-01-05T11:00:00Z"));
    expect(await screen.findByText(`Las inscripciones de este formulario aún no abren. Abren el ${fecha}.`)).toBeTruthy();
    expect(screen.queryByRole("button", { name: "Enviar inscripción" })).toBeNull();
  });

  it("después de cierraEn dice que cerró", async () => {
    montar({ cierraEn: "2000-01-01T00:00:00+00:00" });
    const fecha = formatearFechaHora(new Date("2000-01-01T00:00:00Z"));
    expect(await screen.findByText(`Las inscripciones de este formulario ya cerraron. Cerraron el ${fecha}.`)).toBeTruthy();
  });

  it("abierta:false manda aunque la ventana esté abierta", async () => {
    montar({ abierta: false, abreEn: "2000-01-01T00:00:00+00:00" });
    expect(await screen.findByText("Las inscripciones para esta feria no están abiertas.")).toBeTruthy();
  });

  it("409 de cupo agotado muestra «Cupo completo»", async () => {
    enviarInscripcionMock.mockResolvedValue({
      status: 409,
      cuerpo: { ok: false, codigo: "cupo_inscripciones_agotado", mensaje: "Se completó el cupo de inscripciones de este formulario." },
    });
    const u = montar({ maxInscripciones: 10 });
    await listo();
    await completarBase(u);
    await u.click(botonEnviar());
    expect(await screen.findByText("Cupo completo")).toBeTruthy();
    expect(screen.getByText("Se completó el cupo de inscripciones de este formulario.")).toBeTruthy();
  });

  it("comunas permitidas: avisa antes de enviar y no envía", async () => {
    const u = montar({ comunasPermitidas: ["06101"] });
    await listo();
    expect(screen.getByText("Pueden inscribirse personas de: Rancagua.")).toBeTruthy();
    await completarBase(u, "Machalí");
    expect((await screen.findAllByText("Tu comuna no puede inscribirse en este formulario.")).length).toBeGreaterThan(0);
    await u.click(botonEnviar());
    expect(enviarInscripcionMock).not.toHaveBeenCalled();
  });

  it("sin exclusiones Graneros se puede enviar", async () => {
    enviarInscripcionMock.mockResolvedValue(OK);
    const u = montar({ comunasExcluidas: [] });
    await listo();
    expect(screen.queryByText("Esta inscripción es para personas que no viven en Graneros.")).toBeNull();
    await completarBase(u, "Graneros");
    await u.click(botonEnviar());
    await screen.findByRole("heading", { level: 2 });
    expect(enviarInscripcionMock.mock.calls[0][1].comunaOrigen).toBe("Graneros");
  });
});
```

Verificación: ROJO `verificar.sh vp-hotfix-formulario 4 --rojo 'cd app && npx vitest run tests/unit/formularioInscripcionConfig.test.js'`;
VERDE el mismo y `verificar.sh vp-hotfix-formulario 4 'cd app && npx vitest run tests/unit'` (suite completa: los tests
de fuente `formularioInscripcionA11y`, `inscripcionContrasteNoTextual`, `inscripcionContrastePlaceholder`,
`atribucionRecaptcha`, `appCheckEnterprise`, `paletaGuarda` y los de forasteros siguen verdes sin tocarlos). Commit
`feat(inscripcion): el formulario público muestra preguntas, opcionales, ventana y regla de comunas del espejo`.

Criterios: tests verdes; ningún test existente modificado; contraste: solo clases ya medidas por los tests de paleta
(slate-800/100, slate-600/400, red-700/300, primario/primario-claro); control sí/no de 24×24 y fila de 44px.

## Tarea 5: verificación final

Sin cambios de código salvo correcciones que exijan estos comandos (cada corrección en su propio commit `fix(...)`).

1. `verificar.sh vp-hotfix-formulario final 'cd app && npm run test:unit'` ⇒ 0 fallos.
2. Reglas sin tocar: `verificar.sh vp-hotfix-formulario final 'git diff --exit-code origin/main -- app/firestore.rules app/firestore.indexes.json app/functions .github'` ⇒ salida 0.
3. Reglas contra la línea base de main (689/689): crea FUERA del repo
   `/tmp/claude-1000/vp-hotfix-formulario/emu-exec.sh` copiando `/tmp/claude-1000/vp-venta-servidor/emu-exec.sh` y
   cambiando solo `WT=/home/cesar/Dev/muni/.worktrees/vp-hotfix-formulario-20261106` y
   `TMPCFG=/tmp/claude-1000/vp-hotfix-formulario/firebase.test.json` (mantiene `flock /tmp/claude-1000/emulador-ferias.lock`,
   puertos libres y config temporal; no modifica `app/firebase.test.json`). Luego
   `verificar.sh vp-hotfix-formulario final 'bash /tmp/claude-1000/vp-hotfix-formulario/emu-exec.sh firestore "npx vitest run tests/reglas --no-file-parallelism"'`
   ⇒ `Tests  689 passed (689)`. Si el total difiere de 689 o hay fallos, compara con el mismo comando sobre un
   worktree temporal de `origin/main` (en `/tmp/claude-1000/vp-hotfix-formulario/main`) y
   reporta: no puede haber fallos nuevos.
4. Build: `verificar.sh vp-hotfix-formulario final 'cd app && npm run build'` ⇒ salida 0 y `dist/inscripcion/index.html`.
5. Bundle como el CI (`ci-cd.yml:260`): `verificar.sh vp-hotfix-formulario final 'cd app && node scripts/verificarBundle.mjs dist'`.
   La build local es de emuladores y sin variables de producción: si el script falla SOLO por variables/projectId de
   producción ausentes, regístralo y repórtalo como "verificado en CI" (no inventes valores ni los imprimas).
6. Escáneres sobre el diff: `verificar.sh vp-hotfix-formulario final 'red-team-fuzzer .'` y
   `verificar.sh vp-hotfix-formulario final 'universal-pattern-detector --with-semgrep .'` ⇒ salida 0 (salida 1 = hallazgo
   alto: corregir en commit propio y repetir).
7. `git status --porcelain` limpio; `git log --oneline origin/main..HEAD` = commits del rango de forasteros + 3 commits
   de este plan (+ correcciones). `sesion soltar .`.

## Fuera de alcance

- Publicar: push, PR, merge, deploy. Pasos para César/arquitecto jefe tras la aprobación:
  1. **Prerrequisito duro**: la API de producción con forasteros (`comunaOrigen` obligatoria, procedencia fija "Otra
     Comuna", `comuna_no_permitida`) desplegada ANTES que este front; sin ella la API de main descarta la comuna
     (`NormalizadorInscripcion.php:128-147`) y no rechaza Graneros. La configuración dinámica solo tiene efecto en
     servidor con `api-formulario-sin-feria` desplegado; sin ella el front funciona igual que con un espejo sin config.
  2. Push de `hotfix/claude-formulario-forasteros-20261106` y PR → `main` (cuenta `muni-graneros` con
     `GH_TOKEN="$(gh auth token --user muni-graneros)"`), CI verde (tests unitarios, reglas, build de producción,
     `verificarBundle.mjs`).
  3. Merge a `main` y `workflow_dispatch` de `ci-cd.yml` desde `main` con `vars.DEPLOY_FIREBASE == 'true'` (despliega
     hosting y `firestore:rules` de main, idénticas a las vigentes). Probar `/inscripcion/<id>` real en claro/oscuro,
     escritorio/móvil.
  4. Reintegrar `main` → `develop` y → la integración `feature/minimax-integracion-origin-main-2026-11-05` (los commits de
     forasteros ya están allí: el merge debe resolver a sus versiones; `inscritos.js` conserva las funciones de la
     integración).
- Reglas de Firestore (congeladas): con ellas, el panel no puede preservar las claves de configuración del espejo
  (`firestore.rules:1076-1080`; `Inscritos.jsx:361-364` las borra al abrir/cerrar; `GestionFerias.jsx:716-722` queda
  denegado). Hasta un plan de reglas: abrir/cerrar formularios configurados solo por artisan de la API.
- UI del panel para crear/configurar formularios y mostrar `respuestas` en el detalle del inscrito.
- Catálogo de formularios `sinFeria` en la portada, reapertura automática al llegar `abreEn` sin recargar,
  conocer el cupo antes de enviar (el contador no es público).
- Corregir el test del plan API `api-formulario-sin-feria:377-383` ("Pan amasado" con `max: 10`).
- Cualquier función (`app/functions`) y la ADR-001.

PLAN_LISTO
