# Plan: tools/generar-artefactos-qa.mjs (Oleada 2 F, v1) en hefesto-scaffold

## Objetivo
Un generador determinista, sin LLM y sin dependencias npm, que lea los manifiestos compilados de los módulos del motor
declarativo y emita, por módulo:
- `tests/e2e/generated/<slug>.spec.ts`: prueba de humo Playwright.
- `docs/demos/<slug>.demo.mjs`: guion de demo-engine.

La v1 cubre `remate_cierre`, `onboarding_hogar` y `ficha_comercio`. Fuente: los documentos del Drive de César
«arquitectura_cierres_de_aceleraci_n_y_ahorro_de_tokens_ia.md» (§3.2 y §3.3) y
«prompt_maestro_cierres_de_aceleraci_n_y_orquestaci_n_ia.md» (Fase 2), con el alcance de la v1 que fijó dev-8e
(sin factories, seeders ni Parquet, y sin integrarlo todavía en `./scaffold schema:compile`).

## Diagnóstico y decisiones
- Entrada: `schemas/modulos/<slug>.ui.schema.json`. Es el manifiesto que `tools/compilar-esquemas-ui.mjs` compila
  desde el `.tsp` y sella con `schema_sha256`, así que leerlo equivale a leer el `.tsp` sin depender de TypeSpec. Campos
  usados: `entity`, `dbTable`, `flow` (`null` o `{steps:[...]}`), `fields[]` (`name`, `dataType`, `required`,
  `ui.label`, `ui.widget`, `ui.placeholder`, `ui.section` y `validations[]`).
- La máquina de estados, si existe, está en `schemas/statemachine/fixtures/<slug>.machine.json` (formato
  `hefesto.statemachine/v1`: `initial`, `states`, `transitions[]` con `name`, `from` y, opcionalmente, `label`). Hoy
  solo la tiene `remate_cierre`.
- **Desvío deliberado de la spec:** la spec pide `docs/demos/<module>.demo.json`, pero demo-engine solo consume guiones
  ESM que exportan `default { id, titulo, escenas: [{ id, titulo, pasos: [{ actor, narrar, hacer }] }] }`
  (Hefesto-spa/demo-engine, docs/GUIONES.md). Por eso se emite `docs/demos/<slug>.demo.mjs`, que se graba con
  `demo grabar <id>`.
- **API de demo-engine, verificada por el arquitecto** (el constructor no tiene red) en `Hefesto-spa/demo-engine`
  `docs/GUIONES.md` al commit `0b3143487619`:
  - `:3-33`: «Un **guion** es un ESM que exporta un objeto `default`» con `id`, `titulo` y
    `escenas: [{ id, titulo, pasos: [{ actor, narrar, hacer: async (page) => { … } }] }]`.
  - `:37`: «`actor` debe existir en `config.actores`». `:38`: «`narrar` es opcional».
  - `:39-46`: «`hacer` recibe un objeto Playwright `Page` … y un segundo argumento `contexto` con, como mínimo,
    `{ config }`», con el ejemplo literal `hacer: async (page, { config }) => { await portada(page, { titulo: 'Bienvenida', marca: config.marca }); }`.
  - `:344`: «`portada(page, { titulo, subtitulo?, capitulo?, marca?, esperaMs? }) → Promise<void>`».
  - `:345`: «`cierre(page, { mensaje, marca?, esperaMs? }) → Promise<void>`».
  - **No documentado:** `config.baseURL` (solo aparece `baseURL?` como opción de `montar()`, `:258`) y el actor
    `operador` (depende de la `config.actores` del proyecto). Por eso el `reporte.md` dice «guion no grabado:
    `config.baseURL` y el actor `operador` no están validados contra demo-engine».
- `e2e/playwright.config.ts` usa `testDir: './tests'` (relativo a `e2e/`) y `e2e/tsconfig.json:29` solo incluye
  rutas de `e2e/`; el `package.json` raíz no tiene `@playwright/test`, y `generador/Operaciones/Exclusiones.php:43-159`
  no excluye `tests/e2e/generated/`. Por eso **hoy nada ejecuta ni compila estos specs**, ni aquí ni en un proyecto
  generado: integrarlos a una suite queda fuera de alcance (v1 solo garantiza que se generan y no derivan).
- `tools/`, `schemas/` y `esquemas-ui.yml` viajan a los proyectos generados: si un proyecto borra un módulo de
  ejemplo, el candado no debe romper su CI (ver «Módulo sin manifiesto» en la CLI), y los tests que leen ese
  manifiesto se omiten (`si(...)` en el test de aceptación). En este repo están los tres: `# skipped 0`.
- CI: el workflow `esquemas-ui.yml` ya se dispara con `schemas/**` y tiene un candado
  (`tests/Generador/CiDelNucleoTest.php:370-385`) que solo exige que *contenga* sus órdenes. Ahí van los tests nuevos
  y el candado de deriva de los artefactos. `contratos-node.yml` no sirve: su candado fija la lista exacta de rutas.

## Datos de cliente: no
Generador de código y de pruebas del scaffold de Hefesto. Todos los valores son sintéticos y deterministas (RUT y
EAN-13 calculados, nombres de ejemplo). No hay datos de clientes ni de la municipalidad. El RUT se calcula en el
tramo de persona jurídica (76.000.000–76.999.999), no en el de personas naturales: un RUT válido de persona natural
casi seguro pertenece a alguien real y quedaría versionado y en los videos (minimización, Ley 21.719). Aun así puede
coincidir con el de una empresa real; `reporte.md` lo dice.

## Patrones de diseño (Refactoring Guru)
**No**: un módulo de funciones puras (valores → texto). Un Template Method o un Builder agregaría clases sin
ganancia para tres módulos y dos artefactos.

## Reglas del constructor
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. `verificacion.txt` es de solo anexar.
- Prohibido: Docker, push, `gh`, red, `npm install`/`npm ci`, `composer`, `carga-segura`, `CARGA_MAX*`,
  `SKIP_PREPUSH*`, `--no-verify`, `core.hooksPath`, editar la skill o el arnés, leer `.env`. No agregues
  dependencias: solo los módulos nativos de Node (`node:fs`, `node:path`, `node:url`, `node:crypto`).
- No edites los esquemas (`schemas/**`) ni `e2e/`. En `tests/Generador/` solo se permite la edición exacta de la
  Tarea 2, paso 3 (un único `it(...)` de `CiDelNucleoTest.php`); nada más de ese directorio.
- Commits: primero `git add -- <rutas nuevas>` (sin eso `commit --only` falla con archivos sin rastrear), y luego
  `git -c core.fsmonitor=false commit --only -m '<mensaje en español con el porqué>' -- <rutas>`, con los hooks
  activos y sin Co-Authored-By ni atribución a una IA. No commitees `.superpowers/`.
- El test de aceptación de abajo se copia **tal cual** (byte a byte) a `tools/test/generar-artefactos-qa.test.mjs`. Si
  crees que está mal, escribe bloqueo.md: no lo cambies.

## Especificación de `tools/generar-artefactos-qa.mjs`
ESM con `#!/usr/bin/env node`. Exporta:
- `MODULOS_V1`: `['remate_cierre', 'onboarding_hogar', 'ficha_comercio']` (array congelado).
- `digitoVerificadorRut(cuerpo: number): string`: módulo 11 (factores 2..7 desde la derecha, `11 → '0'`, `10 → 'K'`).
- `rutValido(semilla: string): string`: cuerpo entre 76.000.000 y 76.999.999 (ver PRNG), en formato `'<cuerpo>-<dv>'` (sin puntos).
- `ean13Valido(prefijo: string, semilla: string): string`: prefijo, más dígitos del PRNG hasta 12, más el dígito GS1
  (pesos 1,3 alternados desde la izquierda).
- `generarModulo({ slug, esquema, maquina }): { spec: string, demo: string }`: función pura, sin E/S.
- Una función `main(argv)` que corre solo si el archivo se ejecuta directamente, comparando rutas reales:
  `process.argv[1] && realpathSync(process.argv[1]) === realpathSync(fileURLToPath(import.meta.url))` (sigue
  enlaces simbólicos). `main` termina siempre fijando `process.exitCode` explícito (0, 1 o 2).

PRNG: `r = mulberry32(createHash('sha256').update(semilla).digest().readUInt32BE(0))`, con `r()` en [0, 1). Cuerpo del
RUT: `76_000_000 + Math.floor(r() * 1_000_000)`. Cada dígito del EAN: `Math.floor(r() * 10)`. La semilla de cada
campo es `'<slug>:<nombre del campo>'`. Prohibido `Math.random`, `Date.now` o `new Date()`.

### Valores válidos e inválidos por campo (en el orden del esquema)
| Regla o widget | Válido | Inválido (para el rechazo en vivo) |
|---|---|---|
| `rut_mod11` | `rutValido('<slug>:<campo>')` | el mismo cuerpo con otro DV (el siguiente de `0123456789K`, cíclico), en el mismo formato `'<cuerpo>-<dv>'` sin puntos |
| `ean13_gs1` (`prefix`) | `ean13Valido(prefix, '<slug>:<campo>')` | el válido con el último dígito cambiado a `(d+1)%10` |
| `range` (`min`, `max`) | `String(min)` | `String(max + 1)` |
| `min_length` | `'Ejemplo ' + label` recortado o rellenado con `x` hasta cumplir `min` y, si existe, `max` | `'x'.repeat(min - 1)` si `min > 1` |
| `max_length` (sin `min_length`) | `'Ejemplo ' + label` recortado a `max` | sin inválido (el navegador trunca lo escrito si la UI pone `maxlength`: `aria-invalid` nunca pasaría a `true`) |
Aquí `min` es el `value` de la regla `min_length` y `max` el `value` de `max_length` (en los manifiestos esas reglas
usan `value`; `min` y `max` como propiedades solo existen en `range`).

| Regla o widget | Válido | Inválido (para el rechazo en vivo) |
|---|---|---|
| `regex` (`pattern`) | `ui.placeholder` si cumple `new RegExp(pattern)`; si no, **lanza** `Error` cuyo mensaje incluye el nombre del campo | `'!'` |
| `in` (`values`) | `values[0]`: con `selectOption` si `ui.widget === 'select'`; si no, con `fill` | sin inválido |
| widget `select` sin `in` | se lanza `Error` (no hay opción conocida) | — |
| widget `toggle` | marcado (`check()`) | sin inválido |
| widget `datetime` | `'2099-01-01T09:00'`; si el campo tiene `after_field`, `'2099-01-01T18:00'` | sin inválido |
| widget `gps_pin` | no se llena: línea de comentario `// <campo>: gps_pin se fija en el mapa, fuera del humo` | sin inválido |
| widget `camera_ocr` (gana sobre `max_length`) | `'Ejemplo ' + label`, recortado a `max` si tiene `max_length` | sin inválido |
| widget `text` o `textarea` sin reglas de la tabla | `'Ejemplo ' + label` | sin inválido |
**Algoritmo de selección (exacto), por campo:**
0. Si `ui.widget` no está en el enum de `schemas/core/hefesto-ui.tsp:17-28` (`text`, `textarea`, `number`,
   `money_clp`, `rut`, `select`, `barcode_ean13`, `camera_ocr`, `gps_pin`, `toggle`, `datetime`) → `Error` con el
   nombre del campo, **antes** de mirar las reglas.
1. Se apartan las reglas `required_if`, `future_date` y `after_field`: no eligen fila. `future_date` o `after_field`
   con un widget distinto de `datetime` → `Error`. `required_if` como **única** regla del campo, sin widget con fila
   (`select`, `toggle`, `datetime`, `gps_pin`, `camera_ocr`, `text`, `textarea`) → `Error`. Además, `required_if`
   lanza `Error` con el nombre del campo si `rule.equals !== true`, si `rule.field` no es un campo del mismo esquema
   con `ui.widget === 'toggle'`, o, con `flow`, si ese toggle está en una sección posterior a la del campo.
1b. **Reglas conocidas pero incompletas** (en `schemas/core/hefesto-ui.tsp:50-70` todos sus parámetros son
   opcionales) → `Error` con el nombre del campo, antes de elegir fila, si: `range` no cumple
   `Number.isFinite(min) && Number.isFinite(max)`; `min_length` o `max_length` no cumplen
   `Number.isInteger(value) && value >= 0`; `in` no trae `values` como array no vacío de strings; `regex` no trae
   `pattern` string, o el campo con `regex` no trae `ui.placeholder` string; `ean13_gs1` no trae `prefix` que
   cumpla `/^\d{0,12}$/`; `after_field` no trae `field` string, o ese `field` no es otro campo del mismo esquema
   con `ui.widget === 'datetime'` y sin regla `after_field` propia; o `ui.label` no es un string no vacío. `ean13Valido` también lanza con un prefijo así.
   El patrón se compila dentro de un `try/catch` que relanza `new Error(campo + ': regex inválido: ' + e.message)`. `required_if` no cambia el valor:
   como los toggles se marcan, sus dependientes se completan siempre.
2. Si el widget es `camera_ocr`, gana su fila (aunque tenga `max_length`).
3. Si no, la primera regla restante en este orden: `rut_mod11`, `ean13_gs1`, `range`, `regex`, `in`, `min_length`,
   `max_length`. Con una regla de la tabla, los widgets `rut`, `barcode_ean13`, `number` y `money_clp` no importan.
4. Si no hubo regla, decide el widget: `toggle`, `datetime`, `gps_pin`, `text` o `textarea` (un `select` sin `in`
   → `Error`).
5. Si no hubo ni regla ni widget con fila (por ejemplo, `number` sin `range`, `rut` sin `rut_mod11` o una regla
   desconocida sola) → `generarModulo` lanza `Error` con el nombre del campo: falla cerrado, salida 2 en la CLI.
5b. **Contraste:** el valor válido elegido se comprueba contra todas las reglas `min_length`, `max_length`, `regex`
   e `in` del campo (longitud en caracteres contra el `value` de cada regla de longitud, `new RegExp(pattern).test`, pertenencia a `values`); si no las cumple,
   `Error` con el nombre del campo. El inválido no se contrasta contra las reglas, con dos excepciones: si el campo
   tiene `regex` y `new RegExp(pattern).test('!')` es verdadero, el campo queda **sin inválido**; y si tiene
   `min_length` y un `regex` que acepta `'x'.repeat(min - 1)`, tampoco lleva inválido (sería una prueba que falla
   con la app correcta).
6. Con `flow` distinto de `null`, un campo cuya `ui.section` no esté en `flow.steps` (incluido `null`) → `Error` con
   el nombre del campo.
7. `slug` tiene que cumplir `/^[a-z][a-z0-9_]*$/` (se usa en `E2E_RUTA_<SLUG>` y en el `id`); si no, `Error`.
7b. Cada `field.name` y `entity` cumplen `/^[A-Za-z][A-Za-z0-9_]*$/`; si no, `Error` con el campo (o `entity`).
   Aun así, el título del `describe` y el del `fixme` se emiten con `literal(...)`.
8. `required_if` cuyo toggle aparece **después** del campo dependiente en `fields[]` → `Error` con el nombre del
   campo (así el orden de llenado de los tests 2 y 3 y del guion siempre marca el toggle primero).

**Literales:** una sola función `literal(s)` produce **todo** texto interpolado en el spec y en el guion (valores,
`label`, sección, `entity`, `titulo`, `mensaje`, `narrar`, `values[0]`, la ruta con `dbTable`): comillas simples, implementada exactamente así (código fuente del
`.mjs`):
```text
const literal = (s) => "'" + String(s)
  .replace(/\\/g, '\\\\').replace(/'/g, "\\'")
  .replace(/\n/g, '\\n').replace(/\r/g, '\\r')
  .replace(/\u2028/g, '\\u2028').replace(/\u2029/g, '\\u2029') + "'";
```
El resultado para U+2028 son los 6 caracteres `\u2028` (una sola barra), nunca el carácter crudo. Ningún texto
del manifiesto se interpola fuera de `literal(...)` (los `JSON.stringify` de `PASOS` y de las transiciones son la
única excepción, y ya son literales válidos). **Prohibido emitir template literals** (`` ` ``) en el spec y en el
guion.

### Contenido del spec (`tests/e2e/generated/<slug>.spec.ts`)
Cabecera: `// Generado por tools/generar-artefactos-qa.mjs desde schemas/modulos/<slug>.ui.schema.json. No editar a mano.`
Luego:
```ts
import { test, expect } from '@playwright/test';

// Ajustables por proyecto: la ruta del formulario y los textos de la interfaz.
const RUTA = process.env.E2E_RUTA_<SLUG EN MAYÚSCULAS> ?? <literal('/consola/' + dbTable + '/crear')>;
const UI = { guardar: /^(Guardar|Crear)$/i, siguiente: /^Siguiente$/i, confirmacion: /(guardad|cread)/i };
```
Si `flow` no es `null`: `const PASOS = <JSON.stringify(flow.steps)>;`, y los campos se agrupan por `ui.section` en
el orden de `PASOS`, con `await page.getByRole('button', { name: UI.siguiente }).click();` entre una sección y la
siguiente.

Tests, dentro de `test.describe(<literal(entity + ' (' + slug + ')')>, () => { ... })`:
1. `rechaza en vivo los valores inválidos`: `page.goto(RUTA)` y luego, en este orden exacto:
   - **Sin `flow`:** recorre `fields[]` en orden y solo emite los campos con inválido. Por cada uno: si tiene
     `required_if` y su toggle todavía no se marcó en este test, `await page.getByLabel(<literal(label del toggle)>).check();`;
     luego `await page.getByLabel(<literal(label)>).fill(<literal(inválido)>); await page.getByLabel(<literal(label)>).blur();
     await expect(page.getByLabel(<literal(label)>)).toHaveAttribute('aria-invalid', 'true');`.
   - **Con `flow`:** recorre las secciones en el orden de `PASOS` y, dentro de cada una, sus campos en el orden de
     `fields[]`. Un campo **con** inválido emite: el `check()` de su toggle si corresponde (toggle en la misma
     sección y todavía no marcado), el inválido, `blur`, la aserción y enseguida su válido
     (`fill(<literal(válido)>)`). Un campo **sin** inválido emite su valor válido **en su posición** (`fill`,
     `selectOption` o `check` según la tabla; un `toggle` ya marcado no se vuelve a marcar; un `gps_pin` emite su
     comentario). Entre una sección y la siguiente, `await page.getByRole('button', { name: UI.siguiente }).click();`;
     después de la última sección no hay clic.
2. `crea un registro con datos válidos`: llena todos los campos con su valor válido (según la tabla, con
   `fill`/`selectOption`/`check`), hace clic en `getByRole('button', { name: UI.guardar })` y espera
   `await expect(page.getByText(UI.confirmacion)).toBeVisible();`.
3. Solo si hay máquina: `const VISIBLES_EN_INICIAL = <JSON.stringify(nombres cuyas from incluyen initial)>;` y
   `const OCULTAS_EN_INICIAL = <JSON.stringify(el resto, en el orden del archivo)>;` (constantes a nivel de módulo,
   antes del describe). El test `muestra solo las transiciones legales del estado inicial` crea el registro como en el
   test 2 y luego, por cada nombre visible, `toBeVisible()` sobre
   `getByRole('button', { name: <literal(label ?? nombre)>, exact: true })`, y por cada oculto, `toHaveCount(0)` sobre
   el mismo localizador con `exact: true` (así «cancelar» no coincide con otro botón «Cancelar»). Las aserciones se
   emiten **desenrolladas**: una línea por transición con su `literal(label ?? name)`. Las dos constantes son solo
   documentación y no se recorren en un bucle (un bucle sobre los nombres perdería el `label`). Justo encima de las
   dos constantes, el spec lleva esta línea fija:
   `// Solo filtra por from: no evalúa guard, allowedRoles ni requiresStepUpMfa; el botón se busca por el label de la transición o, si no tiene, por su name.`
   **Si algún campo `gps_pin` es `required`,** los tests 2 y 3 se emiten como `test.fixme('<nombre> (falta fijar
   <campo> en el mapa)', async ({ page }) => { ... })`, con el mismo cuerpo. No pueden guardar sin la ubicación.
4. `otro tenant no ve el registro (403/404)`:
   ```ts
   test('otro tenant no ve el registro (403/404)', async ({ page, browser }) => {
     const url = process.env.E2E_URL_REGISTRO_AJENO;
     const dueno = process.env.E2E_STORAGE_TENANT_DUENO;
     test.skip(!url || !dueno, 'Definir E2E_URL_REGISTRO_AJENO (registro de otro tenant) y E2E_STORAGE_TENANT_DUENO (storageState de su tenant dueño)');
     // Primero el dueño lo ve: así una URL inexistente no pasa por un 404 cualquiera.
     const contexto = await browser.newContext({ storageState: dueno });
     const propia = await (await contexto.newPage()).goto(url!);
     expect(propia?.status()).toBe(200);
     await contexto.close();
     const respuesta = await page.goto(url!);
     expect([403, 404]).toContain(respuesta?.status());
   });
   ```
   Es texto fijo: no lleva nada del manifiesto.

### Contenido del guion (`docs/demos/<slug>.demo.mjs`)
Cabecera de una línea igual a la del spec. Luego:
```js
import { portada, cierre } from 'demo-engine';

const guion = {
  id: '<slug en camelCase: remate_cierre → remateCierre>',
  titulo: '<entity>: alta de un registro',
  escenas: [ ... ],
};
export default guion;
```
Escenas:
1. `portada`: un paso **sin `narrar`** que hace `await page.goto('about:blank');` y `await portada(page, { titulo: <literal(titulo)>, marca: config.marca });`.
2. `formulario`: un primer paso con `narrar: <literal('Abrimos el formulario de ' + entity + '.')>` que hace `await page.goto(config.baseURL + <literal(ruta por defecto del spec)>);`. Después, un paso por
   campo con valor válido (sin los `gps_pin`), con `narrar: 'Completamos «<label>».'` y el mismo
   `fill`/`selectOption`/`check` del spec. Si hay `flow`, entre una sección y la siguiente va un paso
   `{ actor: 'operador', narrar: 'Pasamos a «<sección siguiente>».', hacer: async (page, { config }) => { await page.getByRole('button', { name: /^Siguiente$/i }).click(); } }`.
   Último paso, literal:
   `{ actor: 'operador', narrar: 'Guardamos el registro.', hacer: async (page, { config }) => { await page.getByRole('button', { name: /^(Guardar|Crear)$/i }).click(); } }`,
   **salvo** que haya un campo `gps_pin` obligatorio: entonces el último paso es
   `{ actor: 'operador', narrar: 'Fijamos «<label del gps_pin>» en el mapa.', hacer: async (page, { config }) => {} }`
   (no guarda: sin la ubicación no se puede guardar, igual que el `fixme` del spec).
3. `cierre`: `await cierre(page, { mensaje: '<entity> registrado.', marca: config.marca });`, o
   `'<entity>: formulario completado.'` si hubo `gps_pin` obligatorio (nunca narra un éxito que no ocurrió).
Todos los pasos usan `actor: 'operador'` y `hacer: async (page, { config }) => { ... }`.

### CLI
`node tools/generar-artefactos-qa.mjs [--verificar] [--raiz <dir>]`: por defecto la raíz es el directorio padre de `tools/`.
Un `--raiz` relativo se resuelve con `path.resolve(process.cwd(), valor)`. Si `<raiz>/schemas/modulos` no existe como
directorio, sale 2 con `sin schemas/modulos en <raiz>` en stderr (así una raíz equivocada no pasa como «todo
omitido»).
- Sin opciones: escribe los 6 archivos (crea los directorios) y sale 0.
- `--verificar`: no escribe nada; compara cada archivo esperado con el del disco. Sale 1 si alguno falta o difiere, y
  nombra cada ruta en stdout (`deriva: tests/e2e/generated/remate_cierre.spec.ts (regenerar con node
  tools/generar-artefactos-qa.mjs)`). Si todos coinciden, sale 0.
- `main` captura toda excepción de lectura, de parseo o de `generarModulo`: escribe una línea en stderr (con el
  nombre del campo cuando lo hay) y fija `process.exitCode = 2`, sin dejar morir el proceso con un stack trace.
- Opción desconocida o `--raiz` sin valor: mensaje en stderr y salida 2. Un error de generación (regex sin
  placeholder válido o esquema ilegible) también sale 2.
- La máquina se busca en `<raiz>/schemas/statemachine/fixtures/<slug>.machine.json`; si no existe, es `null`.
- **Módulo sin manifiesto:** si `<raiz>/schemas/modulos/<slug>.ui.schema.json` no existe, ese slug se omite con
  `aviso: <slug> sin manifiesto, se omite` en stderr (si su spec o su guion siguen en disco, el aviso agrega
  ` (quedan artefactos huérfanos: <rutas>; bórralos)`); no cuenta como deriva, no se escribe su par y la salida no
  cambia por eso. Un manifiesto que existe pero no se puede leer o parsear sigue siendo salida 2.
- **Escritura atómica:** primero se generan en memoria los textos de todos los módulos presentes; solo si todos
  salen bien se escriben. Si uno falla (salida 2), no se escribe ningún archivo.

## Tarea 1: generador y test de aceptación
1. Crea el test con el contenido exacto del bloque siguiente (más un salto de línea final).

### Test de aceptación: `tools/test/generar-artefactos-qa.test.mjs`
```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { spawnSync } from 'node:child_process';
import { cpSync, existsSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';
import {
  digitoVerificadorRut,
  rutValido,
  ean13Valido,
  generarModulo,
  MODULOS_V1,
} from '../generar-artefactos-qa.mjs';

const raiz = fileURLToPath(new URL('../../', import.meta.url));
const leerJson = (ruta) => JSON.parse(readFileSync(join(raiz, ruta), 'utf8'));
const esquema = (slug) => leerJson(`schemas/modulos/${slug}.ui.schema.json`);
const maquinaRemate = () => leerJson('schemas/statemachine/fixtures/remate_cierre.machine.json');
// En un proyecto generado que borró un módulo de ejemplo, sus tests se omiten en vez de romper el CI.
const existe = (slug) => existsSync(join(raiz, `schemas/modulos/${slug}.ui.schema.json`));
const si = (...slugs) => ({ skip: !slugs.every(existe) && 'sin manifiesto' });

function rutPasaMod11(rut) {
  const m = /^(\d{1,8})-([0-9K])$/.exec(rut);
  if (!m) return false;
  return digitoVerificadorRut(Number(m[1])) === m[2];
}

function ean13PasaGs1(codigo) {
  if (!/^\d{13}$/.test(codigo)) return false;
  const d = [...codigo].map(Number);
  const suma = d.slice(0, 12).reduce((s, x, i) => s + x * (i % 2 === 0 ? 1 : 3), 0);
  return (10 - (suma % 10)) % 10 === d[12];
}

test('dígito verificador del RUT por módulo 11, incluida la K', () => {
  assert.equal(digitoVerificadorRut(12345678), '5');
  assert.equal(digitoVerificadorRut(11111111), '1');
  assert.equal(digitoVerificadorRut(10000013), 'K');
  assert.equal(digitoVerificadorRut(10000004), '0');
});

test('rutValido es determinista por semilla y siempre pasa módulo 11', () => {
  for (const semilla of ['ficha_comercio', 'a', 'b', 'c', 'remate_cierre']) {
    const rut = rutValido(semilla);
    assert.equal(rut, rutValido(semilla));
    assert.ok(rutPasaMod11(rut), rut);
    const cuerpo = Number(rut.split('-')[0]);
    assert.ok(cuerpo >= 76_000_000 && cuerpo <= 76_999_999, rut);
  }
  assert.notEqual(rutValido('a'), rutValido('b'));
});

test('ean13Valido respeta el prefijo 780 y el dígito GS1', () => {
  for (const semilla of ['x', 'y', 'z']) {
    const codigo = ean13Valido('780', semilla);
    assert.equal(codigo, ean13Valido('780', semilla));
    assert.ok(codigo.startsWith('780'), codigo);
    assert.ok(ean13PasaGs1(codigo), codigo);
  }
});

test('la v1 cubre exactamente los tres módulos de ejemplo', () => {
  assert.deepEqual([...MODULOS_V1].sort(), ['ficha_comercio', 'onboarding_hogar', 'remate_cierre']);
});

test('remate_cierre: spec con campos por etiqueta, rechazos y botones de la máquina de estados', si('remate_cierre'), () => {
  const { spec, demo } = generarModulo({ slug: 'remate_cierre', esquema: esquema('remate_cierre'), maquina: maquinaRemate() });
  assert.match(spec, /from '@playwright\/test'/);
  assert.match(spec, /getByLabel\('Título del remate'\)/);
  assert.match(spec, /getByLabel\('Descuento \(%\)'\)/);
  // Rango 10..90: el inválido es 91 y el válido está dentro del rango.
  assert.match(spec, /getByLabel\('Descuento \(%\)'\)\.fill\('91'\)/);
  assert.match(spec, /aria-invalid/);
  // Desde el estado inicial (borrador) se ven publicar y cancelar; agotar y vencer no existen en el DOM.
  assert.match(spec, /const VISIBLES_EN_INICIAL = \["publicar","cancelar"\];/);
  assert.match(spec, /const OCULTAS_EN_INICIAL = \["agotar","vencer"\];/);
  assert.match(spec, /toHaveCount\(0\)/);
  // Botones de transición por nombre exacto: «cancelar» no debe coincidir con otro botón «Cancelar».
  assert.match(spec, /exact: true/);
  // coordenadas es un gps_pin obligatorio: crear y transicionar quedan como fixme, no como un rojo seguro.
  assert.match(spec, /test\.fixme\('crea un registro con datos válidos \(falta fijar coordenadas en el mapa\)'/);
  assert.match(spec, /test\.fixme\('muestra solo las transiciones legales del estado inicial \(falta fijar coordenadas en el mapa\)'/);
  assert.match(spec, /E2E_URL_REGISTRO_AJENO/);
  // El aislamiento solo vale si el dueño ve el registro: sin eso un 404 de una URL inexistente sería un falso verde.
  assert.match(spec, /E2E_STORAGE_TENANT_DUENO/);
  assert.match(spec, /expect\(propia\?\.status\(\)\)\.toBe\(200\)/);
  assert.match(spec, /\[403, 404\]/);
  assert.doesNotMatch(spec, /Math\.random|Date\.now|new Date\(\)/);
  assert.doesNotMatch(readFileSync(join(raiz, 'tools/generar-artefactos-qa.mjs'), 'utf8'), /Math\.random|Date\.now|new Date\(/);
  assert.match(demo, /from 'demo-engine'/);
  assert.match(demo, /export default/);
  assert.match(demo, /id: 'remateCierre'/);
  assert.match(demo, /Título del remate/);
  // Sin la ubicación no se puede guardar: el guion no narra un éxito que no ocurre.
  assert.doesNotMatch(demo, /registrado/);
  assert.match(demo, /Fijamos «Ubicación del local» en el mapa\./);
});

test('onboarding_hogar: el flujo recorre las secciones en orden con «Siguiente»', si('onboarding_hogar'), () => {
  const { spec, demo } = generarModulo({ slug: 'onboarding_hogar', esquema: esquema('onboarding_hogar'), maquina: null });
  assert.match(spec, /const PASOS = \["perfil_hogar","medios_pago","vehiculo"\];/);
  const valido = spec.slice(spec.indexOf("'crea un registro con datos válidos'"));
  const iPerfil = valido.indexOf("getByLabel('Nombre del hogar')");
  const iIngreso = valido.indexOf("getByLabel('Ingreso líquido mensual (CLP)')");
  const iMedios = valido.indexOf("getByLabel('Banco o tarjeta principal')");
  const iVehiculo = valido.indexOf("getByLabel('¿Tienes vehículo?')");
  assert.ok(iPerfil > -1 && iPerfil < iIngreso && iIngreso < iMedios && iMedios < iVehiculo, 'campos fuera del orden de las secciones');
  assert.ok(valido.slice(iIngreso, iMedios).includes('UI.siguiente'), 'falta «Siguiente» entre perfil_hogar y medios_pago');
  // Test 1 en un flujo: tras el inválido se vuelve a escribir el válido antes de avanzar.
  const rechazo = spec.slice(spec.indexOf("'rechaza en vivo los valores inválidos'"), spec.indexOf("'crea un registro con datos válidos'"));
  const iMalo = rechazo.indexOf("getByLabel('Nombre del hogar').fill('x')");
  const iSiguiente = rechazo.indexOf('UI.siguiente');
  assert.ok(iMalo > -1 && iSiguiente > iMalo, 'el rechazo no recorre el flujo');
  assert.ok(/getByLabel\('Nombre del hogar'\)\.fill\('Ejemplo [^']+'\)/.test(rechazo.slice(iMalo, iSiguiente)), 'falta reescribir el valor válido antes de «Siguiente»');
  assert.match(demo, /Siguiente/);
  assert.match(demo, /Pasamos a «medios_pago»/);
  // Campo con required_if y toggle activado: se completa.
  assert.match(spec, /getByLabel\('Combustible del vehículo'\)\.selectOption\('gasolina'\)/);
  assert.doesNotMatch(spec, /VISIBLES_EN_INICIAL/);
});

test('ficha_comercio: RUT, EAN-13 y regex con valores válidos e inválidos', si('ficha_comercio'), () => {
  const { spec } = generarModulo({ slug: 'ficha_comercio', esquema: esquema('ficha_comercio'), maquina: null });
  const rut = rutValido('ficha_comercio:rut');
  assert.ok(rutPasaMod11(rut));
  assert.ok(spec.includes(`getByLabel('RUT del comercio').fill('${rut}')`), 'falta el RUT válido');
  const rutMalo = /getByLabel\('RUT del comercio'\)\.fill\('(\d+-[0-9K])'\)/g;
  const usados = [...spec.matchAll(rutMalo)].map((m) => m[1]);
  assert.ok(usados.some((r) => !rutPasaMod11(r)), 'falta un RUT inválido para el rechazo en vivo');
  const ean = ean13Valido('780', 'ficha_comercio:codigo_barras');
  assert.ok(spec.includes(`getByLabel('Código de barras').fill('${ean}')`), 'falta el EAN-13 válido');
  assert.ok(spec.includes("getByLabel('SKU').fill('ABC-1234')"), 'el SKU válido sale del placeholder');
  const rechazo = spec.slice(spec.indexOf("'rechaza en vivo los valores inválidos'"), spec.indexOf("'crea un registro con datos válidos'"));
  const iToggle = rechazo.indexOf("getByLabel('Hace despacho').check()");
  const iRadio = rechazo.indexOf("getByLabel('Radio de despacho (km)').fill('51')");
  assert.ok(iToggle > -1 && iRadio > iToggle, 'el toggle del required_if se marca antes de su campo dependiente');
  // regex gana sobre min_length: el válido sigue saliendo del placeholder.
  const e = esquema('ficha_comercio');
  e.fields.find((f) => f.name === 'sku').validations.unshift({ rule: 'min_length', value: 3 });
  // in sobre un widget que no es select: fill con values[0], nunca selectOption sobre un input.
  e.fields.find((f) => f.name === 'categoria').ui.widget = 'text';
  const otro = generarModulo({ slug: 'ficha_comercio', esquema: e, maquina: null }).spec;
  assert.ok(otro.includes("getByLabel('SKU').fill('ABC-1234')"), 'regex debe ganar sobre min_length');
  assert.match(otro, /\.fill\('panaderia'\)/);
  assert.doesNotMatch(otro, /selectOption\('panaderia'\)/);
});

test('las etiquetas con comilla simple y barra se escapan en el literal', si('ficha_comercio'), () => {
  const e = esquema('ficha_comercio');
  e.fields.find((f) => f.name === 'contacto_nombre').ui.label = "O'Higgins \\ sur";
  const { spec, demo } = generarModulo({ slug: 'ficha_comercio', esquema: e, maquina: null });
  assert.ok(spec.includes("getByLabel('O\\'Higgins \\\\ sur')"), 'escape incorrecto en el spec');
  assert.ok(demo.includes("O\\'Higgins \\\\ sur"), 'escape incorrecto en el guion');
  e.fields.find((f) => f.name === 'contacto_nombre').ui.label = 'Línea\u2028dos';
  const conSeparador = generarModulo({ slug: 'ficha_comercio', esquema: e, maquina: null });
  for (const texto of [conSeparador.spec, conSeparador.demo]) {
    assert.ok(texto.includes('Línea\\u2028dos'), 'U+2028 se escribe como la secuencia de escape \\u2028');
    assert.ok(!texto.includes('\u2028'), 'U+2028 crudo en el texto generado');
  }
});

test('un widget fuera de la tabla falla cerrado con el nombre del campo', si('remate_cierre', 'ficha_comercio'), () => {
  const e = esquema('remate_cierre');
  e.fields.find((f) => f.name === 'titulo').ui.widget = 'desconocido';
  assert.throws(() => generarModulo({ slug: 'remate_cierre', esquema: e, maquina: null }), /titulo/);
  // required_if solo con un toggle del mismo esquema y equals: true.
  const f1 = esquema('ficha_comercio');
  f1.fields.find((f) => f.name === 'radio_km').validations[0].equals = false;
  assert.throws(() => generarModulo({ slug: 'ficha_comercio', esquema: f1, maquina: null }), /radio_km/);
  const f2 = esquema('ficha_comercio');
  f2.fields.find((f) => f.name === 'radio_km').validations[0].field = 'contacto_nombre';
  assert.throws(() => generarModulo({ slug: 'ficha_comercio', esquema: f2, maquina: null }), /radio_km/);
});

test('un campo regex sin un placeholder que cumpla el patrón falla cerrado', si('ficha_comercio'), () => {
  const e = esquema('ficha_comercio');
  const sku = e.fields.find((f) => f.name === 'sku');
  sku.ui.placeholder = 'sin-formato';
  assert.throws(() => generarModulo({ slug: 'ficha_comercio', esquema: e, maquina: null }), /sku/);
  // El válido se contrasta con todas las reglas: el placeholder cumple el regex pero no el min_length.
  const e2 = esquema('ficha_comercio');
  e2.fields.find((f) => f.name === 'sku').validations.push({ rule: 'min_length', value: 10 });
  assert.throws(() => generarModulo({ slug: 'ficha_comercio', esquema: e2, maquina: null }), /sku/);
});

test('la generación es determinista: dos corridas dan el mismo texto', si('remate_cierre'), () => {
  const a = generarModulo({ slug: 'remate_cierre', esquema: esquema('remate_cierre'), maquina: maquinaRemate() });
  const b = generarModulo({ slug: 'remate_cierre', esquema: esquema('remate_cierre'), maquina: maquinaRemate() });
  assert.equal(a.spec, b.spec);
  assert.equal(a.demo, b.demo);
});

test('CLI: escribe los 6 artefactos y --verificar detecta la deriva', si(...MODULOS_V1), () => {
  const tmp = mkdtempSync(join(tmpdir(), 'qa-'));
  try {
    for (const dir of ['schemas/modulos', 'schemas/statemachine/fixtures', 'tools']) {
      cpSync(join(raiz, dir), join(tmp, dir), { recursive: true });
    }
    const correr = (...args) => spawnSync('node', ['tools/generar-artefactos-qa.mjs', ...args], { cwd: tmp, encoding: 'utf8' });

    const sinGenerar = correr('--verificar');
    assert.equal(sinGenerar.status, 1, sinGenerar.stdout + sinGenerar.stderr);

    const gen = correr();
    assert.equal(gen.status, 0, gen.stderr);
    for (const slug of MODULOS_V1) {
      readFileSync(join(tmp, `tests/e2e/generated/${slug}.spec.ts`), 'utf8');
      readFileSync(join(tmp, `docs/demos/${slug}.demo.mjs`), 'utf8');
    }
    assert.equal(correr('--verificar').status, 0);

    const ruta = join(tmp, 'tests/e2e/generated/remate_cierre.spec.ts');
    writeFileSync(ruta, readFileSync(ruta, 'utf8') + '\n// editado a mano\n');
    const deriva = correr('--verificar');
    assert.equal(deriva.status, 1);
    assert.match(deriva.stdout + deriva.stderr, /remate_cierre\.spec\.ts/);

    assert.equal(correr('--opcion-que-no-existe').status, 2);
    assert.equal(correr('--raiz').status, 2);
    const desdeOtroCwd = spawnSync('node', [join(tmp, 'tools/generar-artefactos-qa.mjs'), '--verificar', '--raiz', tmp], { cwd: tmpdir(), encoding: 'utf8' });
    assert.equal(desdeOtroCwd.status, 1, 'la deriva escrita arriba sigue ahí');
    correr();
    assert.equal(spawnSync('node', [join(tmp, 'tools/generar-artefactos-qa.mjs'), '--verificar', '--raiz', tmp], { cwd: tmpdir(), encoding: 'utf8' }).status, 0);

    // Un módulo de ejemplo borrado en el proyecto se omite con aviso: no es deriva ni error.
    const rutaOnboarding = join(tmp, 'schemas/modulos/onboarding_hogar.ui.schema.json');
    const onboarding = readFileSync(rutaOnboarding, 'utf8');
    rmSync(rutaOnboarding);
    const sinModulo = correr('--verificar');
    assert.equal(sinModulo.status, 0, sinModulo.stdout + sinModulo.stderr);
    assert.match(sinModulo.stderr, /onboarding_hogar/);
    writeFileSync(rutaOnboarding, onboarding);

    // Escritura atómica: si un módulo falla, no se escribe ninguno.
    const antes = readFileSync(join(tmp, 'tests/e2e/generated/remate_cierre.spec.ts'), 'utf8');
    writeFileSync(join(tmp, 'tests/e2e/generated/remate_cierre.spec.ts'), antes + '\n// marca\n');
    const rutaFicha = join(tmp, 'schemas/modulos/ficha_comercio.ui.schema.json');
    const ficha = JSON.parse(readFileSync(rutaFicha, 'utf8'));
    ficha.fields.find((f) => f.name === 'sku').ui.placeholder = 'sin-formato';
    writeFileSync(rutaFicha, JSON.stringify(ficha));
    assert.equal(correr().status, 2);
    assert.equal(readFileSync(join(tmp, 'tests/e2e/generated/remate_cierre.spec.ts'), 'utf8'), antes + '\n// marca\n');
  } finally {
    rmSync(tmp, { recursive: true, force: true });
  }
});

test('los artefactos del repo están al día con los esquemas', () => {
  const r = spawnSync('node', ['tools/generar-artefactos-qa.mjs', '--verificar'], { cwd: raiz, encoding: 'utf8' });
  assert.equal(r.status, 0, r.stdout + r.stderr);
});
```
2. Primero el rojo (el generador todavía no existe):
`bash $S/verificar.sh generar-artefactos-qa 1 --rojo 'node --test tools/test/generar-artefactos-qa.test.mjs'`
3. Implementa `tools/generar-artefactos-qa.mjs` según la especificación y ejecuta `node tools/generar-artefactos-qa.mjs`
   para emitir los 6 artefactos.
4. Verde:
`bash $S/verificar.sh generar-artefactos-qa 1 'node --test tools/test/generar-artefactos-qa.test.mjs'`
El resumen de `node --test` tiene que decir `# fail 0`, `# skipped 0` y `# pass 13`.
5. Verificaciones que el test congelado no cubre (todas tienen que salir 0):
   - Sintaxis de lo generado (el Node del host quita los tipos de un `.ts` con `--check`; lo comprobó el arquitecto
     con Node 22.23):
`bash $S/verificar.sh generar-artefactos-qa 1 'for f in docs/demos/*.demo.mjs tests/e2e/generated/*.spec.ts; do node --check "$f" || exit 1; done'`
   - Cabecera, actor y firma del guion:
`bash $S/verificar.sh generar-artefactos-qa 1 'grep -q "^// Generado por tools/generar-artefactos-qa.mjs" tests/e2e/generated/ficha_comercio.spec.ts && grep -q "^// Generado por tools/generar-artefactos-qa.mjs" docs/demos/ficha_comercio.demo.mjs && grep -q "actor: .operador." docs/demos/ficha_comercio.demo.mjs && grep -q "hacer: async (page, { config })" docs/demos/remate_cierre.demo.mjs'`
   - EAN-13 inválido del rechazo en vivo (el válido con el último dígito `(d+1)%10`):
`bash $S/verificar.sh generar-artefactos-qa 1 'node -e "import(\"./tools/generar-artefactos-qa.mjs\").then(({ ean13Valido }) => { const v = ean13Valido(\"780\", \"ficha_comercio:codigo_barras\"); const m = v.slice(0, 12) + String((Number(v[12]) + 1) % 10); const s = require(\"fs\").readFileSync(\"tests/e2e/generated/ficha_comercio.spec.ts\", \"utf8\"); process.exit(s.includes(\".fill(\u0027\" + m + \"\u0027)\") ? 0 : 1); })"'`
   - Sin template literals en lo generado:
`bash $S/verificar.sh generar-artefactos-qa 1 '! grep -l "\`" tests/e2e/generated/*.spec.ts docs/demos/*.demo.mjs'`
   - Raíz equivocada:
`bash $S/verificar.sh generar-artefactos-qa 1 'node tools/generar-artefactos-qa.mjs --verificar --raiz no-existe-qa; test $? -eq 2'`

Commit: `feat(qa): generador determinista de specs Playwright y guiones de demo-engine (v1)`, con el generador, el test
y los 6 artefactos.

## Tarea 2: el CI corre los tests y el candado de deriva
En `.github/workflows/esquemas-ui.yml`:
1. Agrega a los `paths` de `push` y de `pull_request`, después de `"tools/compilar-esquemas-ui.mjs"`:
   `"tools/generar-artefactos-qa.mjs"`, `"tools/test/**"`, `"tests/e2e/generated/**"` y `"docs/demos/**"`.
2. Al final de los `steps` del job `verificar`, agrega:
```yaml
      - name: Tests del generador de artefactos QA
        run: node --test tools/test/generar-artefactos-qa.test.mjs

      # Los specs Playwright y los guiones de demo-engine se generan de los manifiestos: si un
      # manifiesto cambió y no se regeneraron, o se editaron a mano, falla.
      - name: Candado de deriva de los artefactos QA
        run: node tools/generar-artefactos-qa.mjs --verificar
```
Antes del rojo, comprueba la dependencia (PyYAML está en el host; si faltara, escribe `bloqueo.md` y para):
`bash $S/verificar.sh generar-artefactos-qa 2 'python3 -c "import yaml"'`
Verificación (roja antes del cambio, verde después; mismo comando). La salida del rojo tiene que contener
`AssertionError` (no un `ImportError` ni un error de sintaxis):
`bash $S/verificar.sh generar-artefactos-qa 2 --rojo 'python3 -c "import yaml; w=yaml.safe_load(open(\".github/workflows/esquemas-ui.yml\")); r=[x.get(\"run\") for x in w[\"jobs\"][\"verificar\"][\"steps\"]]; assert r[-2:]==[\"node --test tools/test/generar-artefactos-qa.test.mjs\",\"node tools/generar-artefactos-qa.mjs --verificar\"], r; o=w.get(\"on\", w.get(True)); faltan=[(e, q) for e in (\"push\", \"pull_request\") for q in (\"tools/generar-artefactos-qa.mjs\", \"tools/test/**\", \"tests/e2e/generated/**\", \"docs/demos/**\") if q not in o[e][\"paths\"]]; assert not faltan, faltan"'`
Verde: el mismo comando, sin `--rojo`.

3. En `tests/Generador/CiDelNucleoTest.php`, **solo** dentro del `it('el workflow de esquemas UI corre los tests del
   compilador y el candado de deriva sin el CLI del scaffold', …)`, después de
   `->and($ordenes)->toContain('node tools/compilar-esquemas-ui.mjs --check')`, agrega exactamente:
```php
        ->and($ordenes)->toContain('node --test tools/test/generar-artefactos-qa.test.mjs')
        ->and($ordenes)->toContain('node tools/generar-artefactos-qa.mjs --verificar')
```
   No toques nada más del archivo. Este repo no tiene `vendor/` en el worktree, así que el Pest corre en CI; en local:
`bash $S/verificar.sh generar-artefactos-qa 2 'php -l tests/Generador/CiDelNucleoTest.php && test "$(git diff HEAD --numstat -- tests/Generador/CiDelNucleoTest.php)" = "$(printf "2\t0\ttests/Generador/CiDelNucleoTest.php")" && command grep -c "generar-artefactos-qa" tests/Generador/CiDelNucleoTest.php | command grep -qx 2'`
   (sintaxis válida, exactamente 2 líneas agregadas y 0 borradas respecto de `HEAD`, y las dos órdenes presentes).
   Corre esta verificación **antes** del commit de la Tarea 2. (`verificar.sh` solo acepta un número de tarea o `final`: todas las verificaciones de una tarea se registran con su número.)

Commit: `ci(esquemas-ui): tests y candado de deriva del generador de artefactos QA`, con el workflow y
`tests/Generador/CiDelNucleoTest.php`.

## Final
`bash $S/verificar.sh generar-artefactos-qa final 'node tools/generar-artefactos-qa.mjs --verificar'`,
`bash $S/verificar.sh generar-artefactos-qa final 'red-team-fuzzer .'` (sin `--todo` revisa solo el diff contra el
merge-base con `origin/develop` y los archivos sin rastrear: una salida 1 viene de este cambio y se corrige) y
`bash $S/verificar.sh generar-artefactos-qa final 'universal-pattern-detector --with-semgrep tools/generar-artefactos-qa.mjs'`.
Si ese escáner no analiza archivos `.mjs` (0 archivos analizados), `reporte.md` lo dice tal cual: no se cuenta como prueba.
`reporte.md` también dice: «`getByLabel` busca por subcadena: dos etiquetas donde una contiene a la otra generan
una violación del modo estricto de Playwright».
Escribe `.superpowers/minimax/generar-artefactos-qa/reporte.md` con lo hecho, los commits y el resultado de cada
verificación, y deja escrito que los specs generados **no se ejecutaron contra una app** (no hay app en este repo): solo
se verificó su generación. También dice que nada ejecuta ni compila todavía los specs (`tests/e2e/generated/` está
fuera de toda suite y de `tsc`) y que los guiones no se grabaron: `config.baseURL` y el actor `operador` no están
validados contra demo-engine. Y que el test de transiciones no considera guardas, roles ni MFA, y compara el nombre
exacto con mayúsculas: hay que ajustarlo antes de quitar el `fixme`. Que el RUT calculado (tramo
76.000.000–76.999.999) puede coincidir con el de una empresa real. Y la línea «Pest de `CiDelNucleoTest` no
ejecutado localmente (sin `vendor/` en el worktree)».

**Después del constructor (arquitecto):** tras el push, `ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <head>
--intervalo 120` sobre el commit publicado tiene que salir 0, incluidos el workflow que corre `tests/Generador`
(Pest de `CiDelNucleoTest`) y `esquemas-ui.yml`. El cierre depende de ese verde.

## Fuera de alcance
`ChileanFakerGenerator` para factories, seeders y Parquet; integrarlo en `./scaffold schema:compile` y el flag
`--sin-qa`; módulos fuera de la v1; ejecutar Playwright; integrar `tests/e2e/generated/` en una suite o en `tsc`;
grabar los guiones con demo-engine; excluir estos artefactos en `generador/Operaciones/Exclusiones.php`; el MCP; push
y PR (los hace el arquitecto).

## Críticas
- 6-dic noche, Opus (con `ARQ_CRITICOS=copilot,opus`): 13 objeciones, todas incorporadas (flujo y toggles en el test 1,
  `gps_pin` obligatorio como fixme, guion por secciones, tabla cerrada y fail-closed, PRNG fijado, prohibición
  medida en el generador, CLI con `--raiz`, escapes, escáner sobre el `.mjs`, pasos de CI verificados con YAML,
  orden de onboarding medido en el test 2).
- 6-dic noche, 2.ª pasada de Opus: 9 objeciones, todas incorporadas (algoritmo de selección exacto; `camera_ocr`
  gana y `max_length` sin inválido; `literal()` para todo texto en spec y guion, con assert en el guion; el guion de
  remate no guarda ni narra éxito; extracto literal de demo-engine con commit y línea; frase falsa de «plantillas»
  corregida y pasada a fuera de alcance; módulo sin manifiesto se omite con aviso (opción a, sin tocar
  `generador/`); escritura atómica con test; candado en `CiDelNucleoTest` permitido en la Tarea 2, paso 3).
- 6-dic noche, 3.ª pasada de Opus: 6 objeciones, todas incorporadas (paso 0 de widget fuera del enum, que es lo que
  mide el test «widget fuera de la tabla»; `textarea`; ruta con `dbTable` por `literal()` y sin template literals;
  `slug` validado; campo fuera de las secciones del flujo → `Error`; `2b` contra `HEAD` y antes del commit;
  ejecución directa por `realpathSync` y `process.exitCode` explícito).
- 6-dic noche, 4.ª pasada de Opus: 7 objeciones, todas incorporadas (`git add` antes de `commit --only` con archivos
  nuevos; tests omitidos sin manifiesto con `si(...)`; orden `regex`/`in` antes de las longitudes y contraste del
  válido contra todas las reglas; `in` sobre no-`select` con `fill`; `required_if` solo con toggle propio,
  `equals: true` y sección no posterior; `literal()` escrito como código, con test de U+2028; botones de transición
  con `exact: true`).
- 6-dic noche, 5.ª pasada de Opus: 5 objeciones de precisión, incorporadas sin tocar el test (comentario fijo y
  nota en `reporte.md` sobre guardas, roles, MFA y mayúsculas en las transiciones; `min`/`max` son el `value` de
  las reglas de longitud; en un flujo los campos sin inválido también se llenan con `fill`; firma de `hacer`
  uniforme; formato del RUT inválido sin puntos).
- 6-dic noche, 6.ª pasada de Opus: 4 objeciones latentes, incorporadas sin tocar el test (toggle de `required_if` en
  sección anterior no se vuelve a marcar; toggle después del dependiente → `Error`; `field.name`/`entity`
  validados y títulos de `describe`/`fixme` por `literal()`; nota de `getByLabel` por subcadena en `reporte.md`, más
  la pista de regeneración en el mensaje de deriva).
- 6-dic noche, 7.ª pasada de Opus: 4 objeciones, incorporadas sin tocar el test (paso «guardar» y `narrar` del
  guion fijados literalmente; el inválido `'!'` o de longitud no se emite si el `regex` lo acepta; `2pre` de PyYAML
  —comprobado instalado, 6.0.3— y rojo con `AssertionError`; hallazgos previos de `red-team-fuzzer` fuera del diff
  se reportan sin corregir). Los dos escáneres están en `/usr/local/bin`.
- 6-dic noche, 8.ª pasada de Opus: 7 objeciones, incorporadas sin tocar el test congelado (verificaciones `1c`
  sintaxis con `node --check`, `1d` cabecera/actor/firma, `1d-ean` y `1e` raíz equivocada → 2; `--raiz` relativo al
  cwd; orden exacto del test 1 en flujo; Pest de `CiDelNucleoTest` exigido en el CI tras el push; se quita la
  cláusula de hallazgos previos de `red-team-fuzzer`, que ya revisa solo el diff). Además, las etiquetas de
  verificación quedaron numéricas (`verificar.sh` solo acepta `N` o `final`), y las cuatro órdenes nuevas se probaron
  contra un generador falso (verdes, y la del EAN en rojo si falta el inválido).
- 6-dic noche, 9.ª pasada de Opus: 3 objeciones, incorporadas sin tocar el test (paso 1b: reglas conocidas
  incompletas y `label` vacío → `Error`; `regex` mal formado relanzado con el campo y `main` que captura y sale 2;
  aviso de artefactos huérfanos).
- 6-dic noche, 10.ª pasada de Opus: 2 objeciones menores, incorporadas sin tocar el test (comentario fijo de las
  transiciones alineado con `label ?? name`; `after_field` validado en el paso 1b). Comprobado por el arquitecto: el
  import `{ portada, cierre } from 'demo-engine'` corresponde a las firmas de `docs/GUIONES.md:344-345` y
  `node --check` acepta `.ts` con Node 22.23.
- 6-dic noche, 11.ª pasada de Opus: 3 objeciones, incorporadas (verificación sin template literals; RUT en el tramo
  de persona jurídica 76.000.000–76.999.999, que **cambia una línea del test congelado**, el rango de
  `rutValido`; transiciones desenrolladas con `label ?? name`). `reporte.md` dice que el RUT calculado puede
  coincidir con el de una empresa real.
- 6-dic, ronda 12, **otra casa** (Copilot cuenta 2, `critica-otra-casa.md` de esa ronda): 1 objeción de FONDO,
  incorporada: la prueba de aislamiento entre tenants exige que el dueño vea el registro (200) con
  `E2E_STORAGE_TENANT_DUENO` antes del 403/404, y el test congelado lo comprueba.
- 6-dic, ronda 13, **otra casa** (Copilot cuenta 2): `CRITICA: OK` sobre esta versión. Su única objeción es de
  FORMA: la lista de `include` está en `e2e/tsconfig.json:28`, no en la `:29` citada arriba; no cambia nada del
  trabajo.
- **Sellado con crítica externa: `.superpowers/minimax/generar-artefactos-qa/critica-otra-casa.md`.** Se usó
  `ARQ_CRITICA_PLAN=0` bajo la mecánica temporal autorizada por César vía dev-8e (6-dic): crítica de otra casa con
  cabecera de cuenta, casa y fecha, sin objeciones de fondo, sobre la versión vigente. Ronda 12:
  `critica-otra-casa-ronda12.md`.

PLAN_LISTO
