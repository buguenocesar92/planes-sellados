# (r2, autorizado por el coordinador dev-8a el 2-dic: el carril pu-contratos quedó con una verificación interrumpida por la pausa de carga; mismo plan, reconstruido desde la base a62d497a con evidencia nueva; el verificacion.txt viejo no se toca ni se copia)
# PU contratos: esquemas comunes de la plataforma unificada (v1) e interfaz `Entitlements`

Rama `feature/pu-contratos-r2` (desde `origin/develop` @ `a62d497a`), worktree `/home/cesar/ai-worktrees/hefesto-pu-contratos-r2`.
Especificación que manda: anexo `docs/superpowers/specs/2026-11-30-plataforma-unificada-contratos-design.md` §0–§5
(en el worktree `/home/cesar/ai-worktrees/hefesto-plataforma-unificada`) y el spec principal
`2026-11-30-plataforma-unificada-design.md` §5.2, §5.4–§5.6, §6.1 y §11. Solo esquemas JSON, ejemplos, tests, una
función pura en JS y una interfaz PHP con su implementación local. Nada de endpoints, agente, Central ni cobro.

## Precondición sobre #155 (fábrica F1)

- La convención canónica (anexo §0, fila «Ubicación» y «Versión»; §7 «Fábrica: Aceptado») es la de F1, que vive en
  `origin/feature/fabrica-f1-catalogo` (PR #155, **OPEN**, cabeza `976461c3`, base exacta `a62d497a`: sin conflictos
  esperables con esta rama).
- **Tareas 1–6 NO dependen de #155**: solo usan `ajv` 8.20.0, que ya está en develop (`schemas/package.json:12`,
  `schemas/package-lock.json:243-244`).
- **Tareas 7 y 8 SÍ dependen de #155**: leen `schemas/catalogo-modulos/v1.json` (ids, versiones y estados de los
  módulos) y replican los patrones de `schemas/catalogo-modulos/v1.schema.json`. Archivos de #155 que necesitan en el
  árbol de esta rama: `schemas/catalogo-modulos/v1.json`, `schemas/catalogo-modulos/v1.schema.json`,
  `schemas/test/catalogo-modulos.test.mjs` (para que `npm test` final incluya su contrato), y como referencia de estilo
  `schemas/mvp/v1.schema.json`, `schemas/mvp/fixtures/mvp.ejemplo.json`, `schemas/test/mvp.test.mjs`.
- Comprobación antes de la Tarea 7 (sale 0 solo si #155 ya está en la base de la rama):
  `git cat-file -e HEAD:schemas/catalogo-modulos/v1.json && git cat-file -e HEAD:schemas/catalogo-modulos/v1.schema.json`
- Si sale distinto de 0: el constructor **no** fusiona, no hace rebase ni cherry-pick de #155 por su cuenta. Escribe
  `.superpowers/minimax/pu-contratos-r2/bloqueo.md` con «Tareas 7–8 esperan a que #155 llegue a develop; rebase de
  feature/pu-contratos sobre origin/develop pendiente del orquestador» y termina las Tareas 1–6. El rebase lo hace el
  orquestador cuando #155 esté fusionado.

Preparación única (antes de la Tarea 1, una sola vez, no es verificación):
- `cd schemas && ~/bin/carga-segura pu-contratos-npm -- npm ci` (no hay `schemas/node_modules` en el worktree; está
  ignorado por `schemas/.gitignore:1`).
- Antes de la Tarea 6: `cd packages/hefesto-php && ~/bin/carga-segura pu-contratos-composer -- composer install --no-interaction --no-progress --prefer-dist`
  (no existe `packages/hefesto-php/vendor`; `vendor/` y `composer.lock` están en `packages/hefesto-php/.gitignore`).

## Diagnóstico

Convención de F1 (rama `origin/feature/fabrica-f1-catalogo`, salvo que diga otra cosa):

- **Validador y framework: JavaScript, Ajv 8.20.0 con `Ajv2020` en modo `strict`, tests con `node:test` +
  `node:assert/strict`.** No hay validador PHP ni Python ni comando `scaffold` que valide esquemas.
  - `schemas/test/catalogo-modulos.test.mjs:1-12`: imports (`node:test`, `node:assert/strict`, `node:fs`,
    `node:path`, `node:url`, `ajv/dist/2020.js`), `raiz` = dos niveles arriba, `leer()`, y
    `new Ajv2020({ allErrors: true, strict: true }).compile(esquema)`.
  - `schemas/test/catalogo-modulos.test.mjs:57-77` y `schemas/test/mvp.test.mjs:76-97`: los **inválidos son
    mutaciones en el test** (diccionario `mutaciones` + bucle `test(\`rechaza: ${nombre}\`)`), no archivos.
  - `schemas/test/mvp.test.mjs:10-11`: el **ejemplo válido** vive en `schemas/<pieza>/fixtures/<pieza>.ejemplo.json`.
    (`catalogo-modulos` tiene en cambio `v1.json` porque es el catálogo real, no un ejemplo.)
  - `schemas/test/mvp.test.mjs:33-44,66-74`: reglas que JSON Schema no expresa se prueban en el test («el consumidor
    las comprueba») y el README tiene la sección `## Qué exige el esquema y qué exige el consumidor`.
  - Tests en `schemas/test/<pieza>.test.mjs`; corren con `node --test` desde `schemas/` (`schemas/package.json:6`
    en develop: `"test": "node --test test/*.test.mjs"`). Comandos de F1: `.superpowers/minimax/f1-catalogo/plan.md:124`
    (`cd schemas && npm ci && node --test test/catalogo-modulos.test.mjs`), `:200` y `:209` (`cd schemas && npm test`).
- **Draft y cabecera:** `schemas/catalogo-modulos/v1.schema.json:2-4`: `"$schema": "https://json-schema.org/draft/2020-12/schema"`,
  `"$id": "urn:hefesto:schema:catalogo-modulos:v1"`, `"title": "hefesto.catalogo-modulos/v1"`. `:7-11`: el documento
  **exige** su propia clave `"$schema"` con `const` = `$id` y `"formato"` con `const` = `hefesto.<pieza>/v1`;
  `additionalProperties: false` en la raíz (`:8`) y en cada objeto.
- **Patrones reutilizables de F1:** id de módulo `^[a-z][a-z0-9-]{1,40}$` (`catalogo-modulos/v1.schema.json:19-22`);
  semver `^[0-9]+\.[0-9]+\.[0-9]+$` (`:24-27`); estado de módulo `disponible|parcial|planificado` (`:97-100`);
  sha256 `^[0-9a-f]{64}$` (`schemas/mvp/v1.schema.json:137-139`).
- **Estilo de condicionales bajo `strict`:** `schemas/mvp/v1.schema.json:93-111` y `:200-250`: `allOf` de `if/then`,
  y **cada subesquema que usa `properties` o `required` declara `"type": "object"` y redeclara en `properties` las
  claves que pone en `required`** (si no, Ajv `strict` aborta la compilación con `strictTypes`/`strictRequired`).
  Nulables con `anyOf: [{...}, {"type": "null"}]` (`origin/feature/graduar:schemas/graduacion/v1.schema.json:51-57`),
  **nunca** `"type": ["string", "null"]` (Ajv `strict` sin `allowUnionTypes` lo rechaza). **Sin `"format"`**: no hay
  `ajv-formats` en `schemas/package.json:10-13`; fechas por `pattern`.
- **Graduar difiere y no es canon:** `origin/feature/graduar:schemas/graduacion/v1.schema.json:3` usa `$id`
  `https://hefesto.studio/...` y su ejemplo está en `schemas/graduacion/ejemplo-aprobado.json` (sin `fixtures/`);
  fecha con desfase permitido `:236-238`. El anexo §0 fija F1 como canon y dice que graduar «se queda como está»: no se
  toca y no se imita. Para fechas se usa la variante solo UTC (anexo §0, fila «Fechas»):
  `^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]+)?Z$`.
- **CI ya cubre `schemas/**`:** `.github/workflows/esquemas-ui.yml:7-16` (paths), `:42` (`npm ci --prefix schemas`),
  `:45` (`node --test schemas/test/*.test.mjs`), Node 26 (`:38`). Local: Node v22.23.4 (suficiente para `node:test`
  y `structuredClone`). No hay que tocar workflows.
- **Lugar natural para contratos PHP del núcleo: SÍ existe.** `packages/hefesto-php` (develop), paquete `hefesto/php`
  (`packages/hefesto-php/composer.json`), con precedente exacto de «interfaz + implementación por omisión»:
  `src/Declarativo/Contracts/StepUpMfaGate.php:11-15` + `src/Declarativo/DenyAllStepUpMfaGate.php:11-17`, enlazada
  con `singletonIf` en `src/Core/NucleoServiceProvider.php:25-26`. PSR-4 `Hefesto\Core\` → `src/Core/`
  (`composer.json:36`), y el autocargador del monorepo ya lo mapea (`tests/Pest.php:16`). `tests/EsqueletoTest.php:14`
  **fija la lista exacta de prefijos PSR-4**: por eso la interfaz va bajo `Hefesto\Core\Entitlements\` (subcarpeta de
  `src/Core/`) y no en un prefijo nuevo, que obligaría a tocar `composer.json`, `tests/Pest.php` y `EsqueletoTest`.
  PHPStan nivel 8 sobre `src` (`packages/hefesto-php/phpstan.neon:2-4`). CI del paquete: `.github/workflows/ci.yml:196-209`
  (`composer install` y `vendor/bin/pest` y `phpstan` dentro de `packages/hefesto-php`). Estilo de test Pest:
  `tests/Declarativo/StepUpMfaGateTest.php:14-25` (aplicación mínima con `NucleoServiceProvider`).
- Anexo §8 (fila `slug`): el `slug` de la orden es `^[a-z][a-z0-9]{2,19}$`, sin guiones (no es el slug de F1/mvp).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son seis JSON Schema con ejemplos y tests, una función pura de
  mínimo sobre un orden total, y una interfaz PHP con una implementación trivial; no hay tres variantes concretas ni
  acoplamiento probado que lo justifique. La interfaz + implementación por omisión replica el precedente ya existente
  de `StepUpMfaGate`, no introduce un patrón nuevo.

## Reglas comunes a las Tareas 1–5 y 7 (esquemas)

- Archivos por pieza: `schemas/<pieza>/v1.schema.json`, `schemas/<pieza>/fixtures/<pieza>.ejemplo.json`,
  `schemas/<pieza>/README.md`, `schemas/test/<pieza>.test.mjs`.
- Cabecera de cada esquema: `"$schema": "https://json-schema.org/draft/2020-12/schema"`, `"$id": "urn:hefesto:schema:<pieza>:v1"`,
  `"title": "hefesto.<pieza>/v1"`, `"description"` en español que diga quién lo lee y qué reglas comprueba el
  consumidor. Raíz `type: object`, `additionalProperties: false`, `required` incluye `"$schema"` (const = `$id`) y
  `"formato"` (const = `hefesto.<pieza>/v1`).
- `additionalProperties: false` en **todos** los objetos salvo donde el plan diga otra cosa (`parametros` de la orden,
  `cupos` de derechos: ahí se restringe con `propertyNames` y `additionalProperties` con esquema).
- Cada esquema es autocontenido: define en su propio `$defs` lo que use (como F1 repite `slug`/`version` en `mvp`).
  `$defs` comunes, con estos nombres y valores exactos:
  - `ulid`: `{"type": "string", "pattern": "^[0-9A-HJKMNP-TV-Z]{26}$"}`
  - `fecha_utc`: `{"type": "string", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(\\.[0-9]+)?Z$"}`
  - `sha256`: `{"type": "string", "pattern": "^[0-9a-f]{64}$"}`
  - `version`: `{"type": "string", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$"}`
  - `id_producto`: `{"type": "string", "pattern": "^[a-z][a-z0-9-]{1,40}$"}` (mismo patrón que `id_modulo` de F1)
  - `clave_derecho`: `{"type": "string", "maxLength": 64, "pattern": "^[a-z][a-z0-9_]*(\\.[a-z][a-z0-9_]*)*$"}`
  - `firma`: `{"type": "string", "minLength": 1, "maxLength": 4096}` (cadena opaca no vacía; el formato real lo fija
    D12 antes de PU-3, ver Preguntas).
  - `unidad_consumo`: `{"type": "string", "enum": ["usd_micro", "mensajes", "paginas"]}`
- Nada de `"format"`, nada de `"type": [..., "null"]`, nada de palabras clave propias (Ajv `strict`).
- Bajo `strictTypes`, todo subesquema (también dentro de `if`/`then`/`not`/`properties`) que use palabras clave de
  objeto declara `"type": "object"`, el que use de arreglo (`contains`, `maxItems`, `items`) declara `"type": "array"`
  y el que use numéricas (`exclusiveMinimum`, `minimum`) declara `"type": "number"` o `"integer"`. Si Ajv avisa o
  aborta al compilar, se corrige el esquema, nunca se baja `strict` en el test.
- README de cada pieza (corto): «Qué es», «Quién lo lee», `## Qué exige el esquema y qué exige el consumidor` (lista de
  las reglas que el esquema no expresa), y que nunca lleva secretos ni datos de clientes salvo lo declarado.
- TDD: primero el test (copiado tal cual de este plan), verificado en rojo con `--rojo`; después esquema, ejemplo y
  README; después el mismo comando en verde.

## Tarea 1: orden de alta (`hefesto.orden/v1`)

Archivos: `schemas/orden/v1.schema.json`, `schemas/orden/fixtures/orden.ejemplo.json`, `schemas/orden/README.md`,
`schemas/test/orden.test.mjs`.

Esquema (anexo §2), raíz `required`: `$schema`, `formato`, `orden_id`, `organizacion_id`, `producto`, `catalogo`,
`operacion`, `parametros`, `emitida_en`, `vence_en`, `firma_central`, `firma_staff`. Opcional: `accion`.
- `orden_id`, `organizacion_id`: `ulid`.
- `producto`: objeto `{id: id_producto, version: version}`, ambos obligatorios, `additionalProperties: false`.
- `catalogo`: objeto `{commit: ^[0-9a-f]{40}$, sha256: sha256}`, ambos obligatorios, `additionalProperties: false`.
- `operacion`: enum exacto `["preparar", "aplicar", "verificar", "suspender", "retirar", "configurar", "revertir"]`.
  Regla: `operacion == revertir` ⇒ `parametros` exige `orden_origen` y `maxProperties: 1` (vuelve a la versión
  anterior al `aplicar` identificado por `orden_origen`; no lleva nada más). Fuera de `revertir`, `orden_origen`
  no tiene regla propia.
- `accion`: `{"type": "string", "pattern": "^[a-z][a-z0-9_]{1,40}$"}`. Regla: `operacion == configurar` ⇒ `accion`
  obligatoria; cualquier otra operación ⇒ `accion` prohibida (`not: {required: ["accion"]}`).
- `parametros`: `type: object`, `maxProperties: 20`,
  `propertyNames`: `{"type": "string", "pattern": "^[a-z][a-z0-9_]{0,40}$", "not": {"enum": ["comando", "imagen", "url", "ejecutor", "script"]}}`,
  `properties.slug`: `{"type": "string", "pattern": "^[a-z][a-z0-9]{2,19}$"}`,
  `properties.orden_origen`: `ulid`,
  `properties.persona_id`: `ulid` (una acción sobre una persona lleva su `persona_id`, nunca su correo ni su nombre),
  `additionalProperties`: `anyOf` de `{"type": "string", "pattern": "^[a-z0-9][a-z0-9_.-]{0,62}$"}`, `{"type": "integer"}`,
  `{"type": "boolean"}` (solo escalares: no hay texto libre, URL, imagen, comando ni datos personales; el patrón
  excluye `@`, espacios, `:` y `/`).
- `emitida_en`, `vence_en`: `fecha_utc`.
- `firma_central`: `firma`.
- `firma_staff`: `anyOf [firma, {"type": "null"}]`. Regla: `operacion == retirar` ⇒ `firma_staff` es `firma` (no
  `null`). En las demás puede ser `null` o una firma.
- **No** existen `ejecutor` ni `imagen` en la orden (los resuelve el agente desde el catálogo firmado): los rechaza
  `additionalProperties: false`.

Ejemplo `schemas/orden/fixtures/orden.ejemplo.json` (exacto):

```json
{
  "$schema": "urn:hefesto:schema:orden:v1",
  "formato": "hefesto.orden/v1",
  "orden_id": "01JE5X7Q8R9S0T1V2W3X4Y5Z6A",
  "organizacion_id": "01HZX3K9QW5R7T2M4N6P8V0BCD",
  "producto": { "id": "isla", "version": "1.0.0" },
  "catalogo": {
    "commit": "a62d497aa966e27734c01b855bd912628aacaee0",
    "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  },
  "operacion": "aplicar",
  "parametros": { "slug": "panaderialucia", "plan": "basico" },
  "emitida_en": "2026-12-01T14:00:00Z",
  "vence_en": "2026-12-02T14:00:00Z",
  "firma_central": "ZmlybWEtZGUtZWplbXBsbw",
  "firma_staff": null
}
```

README, sección del consumidor: el agente verifica la firma central y la de staff sobre la orden canónica + hash del
catálogo, `vence_en > emitida_en` y que no venció, idempotencia por `orden_id` + `operacion`, que `accion` esté en la
lista cerrada `acciones` del producto en el catálogo, y valida `parametros` contra el esquema del producto leído de
git. Firma de staff fuera de `retirar` (acciones con `requiere_firma: true` en el catálogo, como el ingreso de
emergencia o el corte de una graduación): la exige el agente, no este esquema.

Test completo `schemas/test/orden.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/orden/v1.schema.json");
const ejemplo = () => leer("schemas/orden/fixtures/orden.ejemplo.json");
const validar = new Ajv2020({ allErrors: true, strict: true }).compile(esquema);
const FIRMA = "ZmlybWEtc3RhZmYtZGUtZWplbXBsbw";

test("el ejemplo cumple el esquema", () => {
  assert.equal(validar(ejemplo()), true, JSON.stringify(validar.errors));
});

test("draft 2020-12, $id, formato y $schema del ejemplo", () => {
  assert.equal(esquema.$schema, "https://json-schema.org/draft/2020-12/schema");
  assert.equal(esquema.$id, "urn:hefesto:schema:orden:v1");
  assert.equal(ejemplo().$schema, esquema.$id);
  assert.equal(ejemplo().formato, "hefesto.orden/v1");
});

test("acepta las operaciones que no exigen firma de staff", () => {
  for (const op of ["preparar", "aplicar", "verificar", "suspender"]) {
    const o = ejemplo();
    o.operacion = op;
    assert.equal(validar(o), true, `${op}: ${JSON.stringify(validar.errors)}`);
  }
});

test("retirar con firma de staff es válida", () => {
  const o = ejemplo();
  o.operacion = "retirar";
  o.firma_staff = FIRMA;
  assert.equal(validar(o), true, JSON.stringify(validar.errors));
});

test("configurar con una acción de la lista es válida", () => {
  const o = ejemplo();
  o.operacion = "configurar";
  o.accion = "alta_usuario";
  o.parametros = { rol: "vendedor", persona_id: "01HZX3K9QW5R7T2M4N6P8V0BCG" };
  assert.equal(validar(o), true, JSON.stringify(validar.errors));
});

test("revertir con la orden de origen es válida", () => {
  const o = ejemplo();
  o.operacion = "revertir";
  o.parametros = { orden_origen: "01JE5X7Q8R9S0T1V2W3X4Y5Z6B" };
  assert.equal(validar(o), true, JSON.stringify(validar.errors));
});

test("firma_staff en una operación que no la exige se admite", () => {
  const o = ejemplo();
  o.firma_staff = FIRMA;
  assert.equal(validar(o), true, JSON.stringify(validar.errors));
});

test("parámetros enteros, booleanos o vacíos son válidos", () => {
  const o = ejemplo();
  o.parametros = { slug: "panaderialucia", asientos: 5, demo: false };
  assert.equal(validar(o), true, JSON.stringify(validar.errors));
  o.parametros = {};
  assert.equal(validar(o), true, JSON.stringify(validar.errors));
});

test("el README separa lo que exige el esquema de lo que exige el consumidor", () => {
  const readme = readFileSync(join(raiz, "schemas/orden/README.md"), "utf8");
  assert.ok(readme.includes("## Qué exige el esquema y qué exige el consumidor"));
});

const mutaciones = {
  "retirar sin firma_staff (null)": (o) => { o.operacion = "retirar"; o.firma_staff = null; },
  "retirar sin la clave firma_staff": (o) => { o.operacion = "retirar"; delete o.firma_staff; },
  "retirar con firma_staff vacía": (o) => { o.operacion = "retirar"; o.firma_staff = ""; },
  "sin la clave firma_staff en aplicar": (o) => { delete o.firma_staff; },
  "configurar sin accion": (o) => { o.operacion = "configurar"; },
  "revertir sin orden_origen": (o) => { o.operacion = "revertir"; o.parametros = {}; },
  "revertir con parámetros de más": (o) => { o.operacion = "revertir"; o.parametros = { orden_origen: "01JE5X7Q8R9S0T1V2W3X4Y5Z6B", plan: "basico" }; },
  "revertir con orden_origen que no es ULID": (o) => { o.operacion = "revertir"; o.parametros = { orden_origen: "anterior" }; },
  "accion fuera de configurar": (o) => { o.accion = "alta_usuario"; },
  "accion con texto libre": (o) => { o.operacion = "configurar"; o.accion = "rm -rf /"; },
  "campo extra comando": (o) => { o.comando = "docker run alpine"; },
  "campo extra imagen": (o) => { o.imagen = "ghcr.io/otro/imagen:latest"; },
  "campo extra url": (o) => { o.url = "https://evil.example/hook"; },
  "ejecutor enviado por Central": (o) => { o.ejecutor = "isla"; },
  "parámetro comando": (o) => { o.parametros.comando = "id"; },
  "parámetro imagen": (o) => { o.parametros.imagen = "alpine"; },
  "parámetro url": (o) => { o.parametros.url = "evil.example"; },
  "parámetro con URL en el valor": (o) => { o.parametros.origen = "https://evil.example/x"; },
  "parámetro con texto libre": (o) => { o.parametros.nota = "texto libre con espacios"; },
  "parámetro con correo (dato personal)": (o) => { o.parametros.correo = "dueno@example.com"; },
  "persona_id que no es ULID": (o) => { o.operacion = "configurar"; o.accion = "baja_usuario"; o.parametros.persona_id = "lucia"; },
  "accion con guion (no snake_case)": (o) => { o.operacion = "configurar"; o.accion = "alta-usuario"; },
  "parámetro objeto": (o) => { o.parametros.extra = { a: 1 }; },
  "parámetro arreglo": (o) => { o.parametros.lista = ["a"]; },
  "nombre de parámetro con mayúsculas": (o) => { o.parametros.Plan = "basico"; },
  "slug con guion": (o) => { o.parametros.slug = "panaderia-lucia"; },
  "slug de dos letras": (o) => { o.parametros.slug = "ab"; },
  "operación desconocida": (o) => { o.operacion = "borrar"; },
  "orden_id en minúsculas (no ULID)": (o) => { o.orden_id = "01je5x7q8r9s0t1v2w3x4y5z6a"; },
  "organizacion_id con U (no ULID)": (o) => { o.organizacion_id = "01HZX3K9QW5R7T2M4N6P8V0BCU"; },
  "organizacion_id que no es ULID": (o) => { o.organizacion_id = "org-123"; },
  "fecha con desfase en vez de UTC": (o) => { o.emitida_en = "2026-12-01T11:00:00-03:00"; },
  "fecha sin hora": (o) => { o.vence_en = "2026-12-02"; },
  "sha256 del catálogo corto": (o) => { o.catalogo.sha256 = "abc"; },
  "sha256 con prefijo": (o) => { o.catalogo.sha256 = `sha256:${"a".repeat(64)}`; },
  "commit abreviado": (o) => { o.catalogo.commit = "a62d497"; },
  "producto con versión no semver": (o) => { o.producto.version = "1.0"; },
  "producto con campo extra": (o) => { o.producto.imagen = "x"; },
  "firma_central vacía": (o) => { o.firma_central = ""; },
  "firma_central que no es texto": (o) => { o.firma_central = { alg: "ed25519" }; },
  "sin firma_central": (o) => { delete o.firma_central; },
  "sin parametros": (o) => { delete o.parametros; },
  "formato equivocado": (o) => { o.formato = "hefesto.orden/v2"; },
  "$schema equivocado": (o) => { o.$schema = "urn:hefesto:schema:mvp:v1"; },
};
for (const [nombre, mutar] of Object.entries(mutaciones)) {
  test(`rechaza: ${nombre}`, () => {
    const o = ejemplo();
    mutar(o);
    assert.equal(validar(o), false);
  });
}
```

Verificación: `cd schemas && node --test test/orden.test.mjs` → salida 0, `# fail 0`.
(Rojo previo: `bash $S/verificar.sh pu-contratos-r2 1 --rojo 'cd schemas && node --test test/orden.test.mjs'`.)

Criterios: todos los tests en verde; ningún otro archivo de `schemas/` cambia. Commit:
`git commit --only -- schemas/orden schemas/test/orden.test.mjs -m "feat(esquemas): orden de alta v1; retirar exige firma de staff y no hay texto libre"`.

## Tarea 2: sobre de resultado (`hefesto.orden-resultado/v1`)

Archivos: `schemas/orden-resultado/v1.schema.json`, `schemas/orden-resultado/fixtures/orden-resultado.ejemplo.json`,
`schemas/orden-resultado/README.md`, `schemas/test/orden-resultado.test.mjs`.

Esquema (anexo §2, «Sobre de resultado»), raíz `required`: `$schema`, `formato`, `orden_id`, `operacion`, `estado`,
`evidencias`, `pendientes`, `error`.
- `orden_id`: `ulid`. `operacion`: mismo enum exacto que la Tarea 1.
- `estado`: enum exacto `["hecha", "sin_cambios", "rechazada", "fallida", "necesita_persona"]`.
- `evidencias`, `pendientes`: arreglos de `{"type": "string", "minLength": 1, "maxLength": 300}`.
- `error`: `anyOf [ {type: object, required [codigo, mensaje], additionalProperties: false, codigo: ^[A-Z][A-Z0-9_]{1,63}$, mensaje: string 1..500}, {type: null} ]`.
- Reglas: `estado ∈ {rechazada, fallida}` ⇒ `error` es objeto (no `null`); `estado ∈ {hecha, sin_cambios}` ⇒
  `error` es `null`; `necesita_persona` admite ambos.

Ejemplo exacto:

```json
{
  "$schema": "urn:hefesto:schema:orden-resultado:v1",
  "formato": "hefesto.orden-resultado/v1",
  "orden_id": "01JE5X7Q8R9S0T1V2W3X4Y5Z6A",
  "operacion": "aplicar",
  "estado": "hecha",
  "evidencias": ["smoke: 3 chequeos ok", "respaldo inicial creado"],
  "pendientes": [],
  "error": null
}
```

README, sección del consumidor: calce con `hefesto-desplegar/v1` (`creada`/`actualizada` → `hecha`; salidas 3/4 →
`necesita_persona`/`fallida`), que el traductor lo hace el ejecutor y no el esquema; evidencias y pendientes nunca
llevan secretos ni datos de clientes (el esquema solo limita el largo).

Test completo `schemas/test/orden-resultado.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/orden-resultado/v1.schema.json");
const ejemplo = () => leer("schemas/orden-resultado/fixtures/orden-resultado.ejemplo.json");
const validar = new Ajv2020({ allErrors: true, strict: true }).compile(esquema);
const ERROR = { codigo: "NO_DISPONIBLE", mensaje: "el ejecutor aún no implementa aplicar" };

test("el ejemplo cumple el esquema", () => {
  assert.equal(validar(ejemplo()), true, JSON.stringify(validar.errors));
});

test("draft 2020-12, $id, formato y $schema del ejemplo", () => {
  assert.equal(esquema.$schema, "https://json-schema.org/draft/2020-12/schema");
  assert.equal(esquema.$id, "urn:hefesto:schema:orden-resultado:v1");
  assert.equal(ejemplo().$schema, esquema.$id);
  assert.equal(ejemplo().formato, "hefesto.orden-resultado/v1");
});

test("cada estado con el error que le corresponde es válido", () => {
  const casos = [
    ["hecha", null], ["sin_cambios", null], ["rechazada", ERROR], ["fallida", ERROR],
    ["necesita_persona", null], ["necesita_persona", ERROR],
  ];
  for (const [estado, error] of casos) {
    const r = ejemplo();
    r.estado = estado;
    r.error = error;
    assert.equal(validar(r), true, `${estado}: ${JSON.stringify(validar.errors)}`);
  }
});

test("pendientes con contenido es válido", () => {
  const r = ejemplo();
  r.estado = "necesita_persona";
  r.pendientes = ["César corre hefesto desplegar --aplicar"];
  assert.equal(validar(r), true, JSON.stringify(validar.errors));
});

test("el README separa lo que exige el esquema de lo que exige el consumidor", () => {
  const readme = readFileSync(join(raiz, "schemas/orden-resultado/README.md"), "utf8");
  assert.ok(readme.includes("## Qué exige el esquema y qué exige el consumidor"));
});

const mutaciones = {
  "rechazada sin error": (r) => { r.estado = "rechazada"; r.error = null; },
  "fallida sin error": (r) => { r.estado = "fallida"; r.error = null; },
  "hecha con error": (r) => { r.error = { ...ERROR }; },
  "sin_cambios con error": (r) => { r.estado = "sin_cambios"; r.error = { ...ERROR }; },
  "estado de desplegar sin traducir (creada)": (r) => { r.estado = "creada"; },
  "error sin mensaje": (r) => { r.estado = "fallida"; r.error = { codigo: "NO_DISPONIBLE" }; },
  "código de error en minúsculas": (r) => { r.estado = "fallida"; r.error = { codigo: "no_disponible", mensaje: "x" }; },
  "error con traza": (r) => { r.estado = "fallida"; r.error = { ...ERROR, traza: "at line 1" }; },
  "mensaje de error de más de 500": (r) => { r.estado = "fallida"; r.error = { codigo: "X1", mensaje: "x".repeat(501) }; },
  "campo extra con la salida cruda": (r) => { r.salida = "log completo del contenedor"; },
  "evidencia vacía": (r) => { r.evidencias = [""]; },
  "evidencia de más de 300": (r) => { r.evidencias = ["x".repeat(301)]; },
  "evidencia que no es texto": (r) => { r.evidencias = [{ archivo: "x" }]; },
  "sin pendientes": (r) => { delete r.pendientes; },
  "sin error": (r) => { delete r.error; },
  "orden_id que no es ULID": (r) => { r.orden_id = "01JE5X7Q8R9S0T1V2W3X4Y5Z6"; },
  "operación desconocida": (r) => { r.operacion = "desplegar"; },
  "formato equivocado": (r) => { r.formato = "hefesto.orden/v1"; },
};
for (const [nombre, mutar] of Object.entries(mutaciones)) {
  test(`rechaza: ${nombre}`, () => {
    const r = ejemplo();
    mutar(r);
    assert.equal(validar(r), false);
  });
}
```

Verificación: `cd schemas && node --test test/orden-resultado.test.mjs` → salida 0, `# fail 0`.

Criterios: tests en verde. Commit:
`git commit --only -- schemas/orden-resultado schemas/test/orden-resultado.test.mjs -m "feat(esquemas): sobre de resultado de orden v1; rechazo y falla siempre dicen su error"`.

## Tarea 3: informe de estado del nodo (`hefesto.estado-nodo/v1`)

Archivos: `schemas/estado-nodo/v1.schema.json`, `schemas/estado-nodo/fixtures/estado-nodo.ejemplo.json`,
`schemas/estado-nodo/README.md`, `schemas/test/estado-nodo.test.mjs`.

Esquema (anexo §3), raíz `required`: `$schema`, `formato`, `nodo`, `emitido_en`, `unidades`.
- `nodo`: `^[a-z][a-z0-9-]{1,40}$`. `emitido_en`: `fecha_utc`. `unidades`: arreglo (puede estar vacío) de `unidad`.
- `unidad`: `additionalProperties: false`, todos obligatorios: `organizacion_id` (`ulid`), `producto_id`
  (`id_producto`), `tipo` enum exacto `["isla", "instancia", "vitrina"]`, `version` (`version`), `estado` enum exacto
  `["aprovisionando", "activa", "suspendida", "en_baja", "retirada", "fallida"]` (**sin `archivada`**: anexo §3 dice
  que el nodo no puede informarla), `smoke_ok` (`anyOf [boolean, null]`), `latidos_atrasados` (`integer`, `minimum 0`),
  `ultimo_respaldo_en` y `ultima_restauracion_probada_en` (`anyOf [fecha_utc, null]`).
- Regla: `estado == suspendida` ⇒ `smoke_ok` es `null` (`const: null`).
- Nunca contenido, registros ni datos personales: `additionalProperties: false` en raíz y unidad.

Ejemplo exacto:

```json
{
  "$schema": "urn:hefesto:schema:estado-nodo:v1",
  "formato": "hefesto.estado-nodo/v1",
  "nodo": "contabo-1",
  "emitido_en": "2026-12-01T14:05:00Z",
  "unidades": [
    {
      "organizacion_id": "01HZX3K9QW5R7T2M4N6P8V0BCD",
      "producto_id": "isla",
      "tipo": "isla",
      "version": "1.4.2",
      "estado": "activa",
      "smoke_ok": true,
      "latidos_atrasados": 0,
      "ultimo_respaldo_en": "2026-12-01T03:00:00Z",
      "ultima_restauracion_probada_en": "2026-11-24T04:00:00Z"
    },
    {
      "organizacion_id": "01HZX3K9QW5R7T2M4N6P8V0BCE",
      "producto_id": "boletines",
      "tipo": "instancia",
      "version": "2.1.0",
      "estado": "suspendida",
      "smoke_ok": null,
      "latidos_atrasados": 0,
      "ultimo_respaldo_en": "2026-11-30T03:00:00Z",
      "ultima_restauracion_probada_en": null
    },
    {
      "organizacion_id": "01HZX3K9QW5R7T2M4N6P8V0BCF",
      "producto_id": "vitrina",
      "tipo": "vitrina",
      "version": "1.0.0",
      "estado": "activa",
      "smoke_ok": true,
      "latidos_atrasados": 0,
      "ultimo_respaldo_en": null,
      "ultima_restauracion_probada_en": null
    }
  ]
}
```

README, sección del consumidor: Central mantiene `archivada`; umbrales de respaldo (26 h / 35 días, spec §5.6) y
«sin informe en una hora ⇒ `a_pedido`» los aplica Central, no el esquema; `Latido` de observabilidad no cambia de
nombre.

Test completo `schemas/test/estado-nodo.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/estado-nodo/v1.schema.json");
const ejemplo = () => leer("schemas/estado-nodo/fixtures/estado-nodo.ejemplo.json");
const validar = new Ajv2020({ allErrors: true, strict: true }).compile(esquema);

test("el ejemplo cumple el esquema", () => {
  assert.equal(validar(ejemplo()), true, JSON.stringify(validar.errors));
});

test("draft 2020-12, $id, formato y $schema del ejemplo", () => {
  assert.equal(esquema.$schema, "https://json-schema.org/draft/2020-12/schema");
  assert.equal(esquema.$id, "urn:hefesto:schema:estado-nodo:v1");
  assert.equal(ejemplo().$schema, esquema.$id);
  assert.equal(ejemplo().formato, "hefesto.estado-nodo/v1");
});

test("smoke_ok admite null: en suspendida y en cualquier otro estado que el nodo informa", () => {
  for (const estado of ["aprovisionando", "activa", "suspendida", "en_baja", "retirada", "fallida"]) {
    const e = ejemplo();
    e.unidades[0].estado = estado;
    e.unidades[0].smoke_ok = null;
    assert.equal(validar(e), true, `${estado}: ${JSON.stringify(validar.errors)}`);
  }
});

test("un nodo sin unidades informa igual", () => {
  const e = ejemplo();
  e.unidades = [];
  assert.equal(validar(e), true, JSON.stringify(validar.errors));
});

test("el README separa lo que exige el esquema de lo que exige el consumidor", () => {
  const readme = readFileSync(join(raiz, "schemas/estado-nodo/README.md"), "utf8");
  assert.ok(readme.includes("## Qué exige el esquema y qué exige el consumidor"));
});

const mutaciones = {
  "suspendida con smoke_ok true": (e) => { e.unidades[1].smoke_ok = true; },
  "suspendida con smoke_ok false": (e) => { e.unidades[1].smoke_ok = false; },
  "smoke_ok como texto": (e) => { e.unidades[0].smoke_ok = "ok"; },
  "sin smoke_ok": (e) => { delete e.unidades[0].smoke_ok; },
  "archivada la informa el nodo": (e) => { e.unidades[0].estado = "archivada"; },
  "estado desconocido": (e) => { e.unidades[0].estado = "caida"; },
  "tipo desconocido": (e) => { e.unidades[0].tipo = "mvp"; },
  "contenido extra en una unidad (registros)": (e) => { e.unidades[0].registros = ["GET /admin 200"]; },
  "dato personal en una unidad (correo)": (e) => { e.unidades[0].correo_dueno = "dueno@example.com"; },
  "detalle del smoke en una unidad": (e) => { e.unidades[0].smoke = [{ chequeo: "up", ok: true, ms: 12 }]; },
  "campo extra en la raíz": (e) => { e.datos = {}; },
  "latidos negativos": (e) => { e.unidades[0].latidos_atrasados = -1; },
  "latidos decimales": (e) => { e.unidades[0].latidos_atrasados = 1.5; },
  "versión no semver": (e) => { e.unidades[0].version = "1.4"; },
  "respaldo con fecha no UTC": (e) => { e.unidades[0].ultimo_respaldo_en = "2026-12-01T00:00:00-03:00"; },
  "sin ultima_restauracion_probada_en": (e) => { delete e.unidades[0].ultima_restauracion_probada_en; },
  "organizacion_id que no es ULID": (e) => { e.unidades[0].organizacion_id = "org-123"; },
  "nodo con mayúsculas": (e) => { e.nodo = "Contabo-1"; },
  "sin emitido_en": (e) => { delete e.emitido_en; },
  "formato equivocado": (e) => { e.formato = "hefesto.latido/v1"; },
};
for (const [nombre, mutar] of Object.entries(mutaciones)) {
  test(`rechaza: ${nombre}`, () => {
    const e = ejemplo();
    mutar(e);
    assert.equal(validar(e), false);
  });
}
```

Verificación: `cd schemas && node --test test/estado-nodo.test.mjs` → salida 0, `# fail 0`.

Criterios: tests en verde. Commit:
`git commit --only -- schemas/estado-nodo schemas/test/estado-nodo.test.mjs -m "feat(esquemas): informe de estado del nodo v1, sin contenido ni datos personales"`.

## Tarea 4: registro de aceptaciones (`hefesto.aceptacion/v1`)

Archivos: `schemas/aceptacion/v1.schema.json`, `schemas/aceptacion/fixtures/aceptacion.ejemplo.json`,
`schemas/aceptacion/README.md`, `schemas/test/aceptacion.test.mjs`.

Esquema (anexo §4), raíz `required`: `$schema`, `formato`, `aceptacion_id`, `organizacion_id`, `persona_id`, `rol`,
`documentos`, `aceptado_en`, `contexto`, `ip_hmac`.
- `aceptacion_id`, `organizacion_id`, `persona_id`: `ulid`.
- `rol`: enum exacto `["dueno", "encargado", "vendedor"]` (roles de U2, spec §5.2).
- `documentos`: arreglo `minItems 1` de `documento`: `{id: ^[a-z][a-z0-9_]{1,63}$, version: ^[0-9A-Za-z][0-9A-Za-z._-]{0,31}$, sha256: sha256}`,
  los tres obligatorios, `additionalProperties: false` (el texto no viaja: se conserva por su hash).
- `aceptado_en`: `fecha_utc`.
- `contexto`: objeto, `additionalProperties: false`, tres obligatorios: `producto_id` (`anyOf [id_producto, null]`),
  `orden_id` (`anyOf [ulid, null]`), `finalidad` (`anyOf [{string 1..200}, null]`); y uno **opcional**: `origen`
  (`anyOf [{"type": "string", "minLength": 1, "maxLength": 300}, {"type": "null"}]`: URL de repositorio o dominio
  normalizado, lo usa el traductor).
- `ip_hmac`: `^[0-9a-f]{64}$` (HMAC-SHA256 con sal rotada; dato personal).
- `$defs.referencia` (anexo §4, «Referencia a una aceptación»): `{aceptacion_id: ulid, sha256: sha256}`, ambos
  obligatorios, `additionalProperties: false`. Otros contratos la referencian como
  `urn:hefesto:schema:aceptacion:v1#/$defs/referencia`.

Ejemplo exacto:

```json
{
  "$schema": "urn:hefesto:schema:aceptacion:v1",
  "formato": "hefesto.aceptacion/v1",
  "aceptacion_id": "01JE5X7Q8R9S0T1V2W3X4Y5Z6B",
  "organizacion_id": "01HZX3K9QW5R7T2M4N6P8V0BCD",
  "persona_id": "01HZX3K9QW5R7T2M4N6P8V0BCG",
  "rol": "dueno",
  "documentos": [
    {
      "id": "terminos_gratis",
      "version": "2026-12",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    }
  ],
  "aceptado_en": "2026-12-01T14:00:00Z",
  "contexto": { "producto_id": "rescate-sitio", "orden_id": null, "finalidad": null },
  "ip_hmac": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
}
```

README, sección del consumidor: una aceptación no se edita ni se borra (se reemplaza); el `sha256` de la referencia es
el del registro en forma canónica guardado en Central; `ip_hmac` entra a la tabla de tratamientos; la conservación
la fija D11 (abierta); calce con rescate, T10, graduar y traductor según anexo §4 (ninguno cambia).

Test completo `schemas/test/aceptacion.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/aceptacion/v1.schema.json");
const ejemplo = () => leer("schemas/aceptacion/fixtures/aceptacion.ejemplo.json");
const ajv = new Ajv2020({ allErrors: true, strict: true });
const validar = ajv.compile(esquema);
const validarReferencia = ajv.compile({ $ref: "urn:hefesto:schema:aceptacion:v1#/$defs/referencia" });
const HASH = "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855";

test("el ejemplo cumple el esquema", () => {
  assert.equal(validar(ejemplo()), true, JSON.stringify(validar.errors));
});

test("draft 2020-12, $id, formato y $schema del ejemplo", () => {
  assert.equal(esquema.$schema, "https://json-schema.org/draft/2020-12/schema");
  assert.equal(esquema.$id, "urn:hefesto:schema:aceptacion:v1");
  assert.equal(ejemplo().$schema, esquema.$id);
  assert.equal(ejemplo().formato, "hefesto.aceptacion/v1");
});

test("contexto con orden y finalidad, y varios documentos, es válido", () => {
  const a = ejemplo();
  a.contexto = { producto_id: "traductor", orden_id: "01JE5X7Q8R9S0T1V2W3X4Y5Z6A", finalidad: "migrar el sitio" };
  a.documentos.push({ id: "autorizacion_origen", version: "1", sha256: HASH });
  a.rol = "encargado";
  assert.equal(validar(a), true, JSON.stringify(validar.errors));
});

test("contexto.origen es opcional y admite texto o null", () => {
  for (const origen of ["github.com/panaderialucia/sitio", "panaderialucia.cl", null]) {
    const a = ejemplo();
    a.contexto.origen = origen;
    assert.equal(validar(a), true, `${origen}: ${JSON.stringify(validar.errors)}`);
  }
});

test("la referencia a una aceptación es {aceptacion_id, sha256}", () => {
  assert.equal(validarReferencia({ aceptacion_id: "01JE5X7Q8R9S0T1V2W3X4Y5Z6B", sha256: HASH }), true,
    JSON.stringify(validarReferencia.errors));
  assert.equal(validarReferencia({ aceptacion_id: "01JE5X7Q8R9S0T1V2W3X4Y5Z6B" }), false);
  assert.equal(validarReferencia({ aceptacion_id: "acept-1", sha256: HASH }), false);
  assert.equal(validarReferencia({ aceptacion_id: "01JE5X7Q8R9S0T1V2W3X4Y5Z6B", sha256: HASH, persona_nombre: "Lucía" }), false);
});

test("el README separa lo que exige el esquema de lo que exige el consumidor", () => {
  const readme = readFileSync(join(raiz, "schemas/aceptacion/README.md"), "utf8");
  assert.ok(readme.includes("## Qué exige el esquema y qué exige el consumidor"));
});

const mutaciones = {
  "documento sin sha256": (a) => { delete a.documentos[0].sha256; },
  "sha256 en mayúsculas": (a) => { a.documentos[0].sha256 = HASH.toUpperCase(); },
  "sha256 con prefijo": (a) => { a.documentos[0].sha256 = `sha256:${HASH}`; },
  "sin documentos": (a) => { a.documentos = []; },
  "documento con el texto completo": (a) => { a.documentos[0].texto = "Términos..."; },
  "id de documento con espacio": (a) => { a.documentos[0].id = "terminos gratis"; },
  "rol desconocido": (a) => { a.rol = "admin"; },
  "rol con tilde": (a) => { a.rol = "dueño"; },
  "persona_id que no es ULID": (a) => { a.persona_id = "persona-1"; },
  "aceptacion_id que no es ULID": (a) => { a.aceptacion_id = "01JE5X7Q8R9S0T1V2W3X4Y5Z6I"; },
  "aceptado_en sin zona": (a) => { a.aceptado_en = "2026-12-01T14:00:00"; },
  "contexto con un nombre": (a) => { a.contexto.nombre = "Lucía"; },
  "contexto sin finalidad": (a) => { delete a.contexto.finalidad; },
  "origen vacío": (a) => { a.contexto.origen = ""; },
  "origen que no es texto": (a) => { a.contexto.origen = { host: "x" }; },
  "origen de más de 300": (a) => { a.contexto.origen = "x".repeat(301); },
  "orden_id del contexto que no es ULID": (a) => { a.contexto.orden_id = "orden-7"; },
  "IP en claro": (a) => { a.ip_hmac = "190.100.1.2"; },
  "sin ip_hmac": (a) => { delete a.ip_hmac; },
  "nombre de la persona en la raíz": (a) => { a.nombre_persona = "Lucía Pérez"; },
  "formato equivocado": (a) => { a.formato = "hefesto.aceptaciones/v1"; },
};
for (const [nombre, mutar] of Object.entries(mutaciones)) {
  test(`rechaza: ${nombre}`, () => {
    const a = ejemplo();
    mutar(a);
    assert.equal(validar(a), false);
  });
}
```

Verificación: `cd schemas && node --test test/aceptacion.test.mjs` → salida 0, `# fail 0`.

Criterios: tests en verde. Commit:
`git commit --only -- schemas/aceptacion schemas/test/aceptacion.test.mjs -m "feat(esquemas): registro de aceptaciones v1 y su referencia {aceptacion_id, sha256}"`.

## Tarea 5: derechos y tramos (`hefesto.derechos/v1`)

Archivos: `schemas/derechos/v1.schema.json`, `schemas/derechos/fixtures/derechos.ejemplo.json`,
`schemas/derechos/fixtures/tramo.ejemplo.json`, `schemas/derechos/README.md`, `schemas/test/derechos.test.mjs`.

Esquema (anexo §5, tabla de rutas). La **raíz** es la respuesta de `GET /derechos/v1`; `required`: `$schema`,
`formato`, `organizacion_id`, `plan`, `epoca`, `capacidades`, `cupos`, `emitido_en`, `vence_en`, `firma`.
- `organizacion_id`: `ulid`. `plan`: enum exacto `["gratis", "basico", "intermedio", "premium"]`.
- `epoca`: `integer`, `minimum 0` (época de derechos, anexo §5: «toda respuesta lleva la época»).
- `capacidades`: arreglo `uniqueItems` de `clave_derecho`.
- `cupos`: `type: object`, `propertyNames: clave_derecho`, `additionalProperties: {"type": "integer", "minimum": 0}`,
  `required: ["seats"]` con `properties.seats: {"type": "integer", "minimum": 0}` (todo plan declara sus asientos;
  nunca «sin tope» ni `null`).
- `emitido_en`, `vence_en`: `fecha_utc`. `firma`: `firma`.
- `$defs.pedido_tramo` (cuerpo de `POST /derechos/v1/tramos`): `{medidor: clave_derecho, cantidad: integer ≥ 1, unidad: unidad_consumo}`, todos obligatorios.
- `$defs.tramo` (respuesta): `{tramo_id: ulid, medidor: clave_derecho, cantidad: integer ≥ 1, unidad: unidad_consumo, epoca: integer ≥ 0, vence_en: fecha_utc, firma: firma}`, todos obligatorios.
- `$defs.rechazo_tramo` (respuesta de `POST /derechos/v1/tramos` cuando no hay tramo, anexo §5):
  `{rechazo: {motivo: enum exacto ["sin_saldo", "no_autorizado"]}}`, ambos niveles con `required` y
  `additionalProperties: false`.
- `$defs.consumo` (cuerpo de `POST /derechos/v1/consumos`): `{tramo_id: ulid, usado: integer ≥ 0, unidad: unidad_consumo}`, todos obligatorios.
- `additionalProperties: false` en los cuatro `$defs` y en la raíz.

Ejemplos exactos. `schemas/derechos/fixtures/derechos.ejemplo.json`:

```json
{
  "$schema": "urn:hefesto:schema:derechos:v1",
  "formato": "hefesto.derechos/v1",
  "organizacion_id": "01HZX3K9QW5R7T2M4N6P8V0BCD",
  "plan": "intermedio",
  "epoca": 7,
  "capacidades": ["pos", "whatsapp"],
  "cupos": { "seats": 5, "pos.cajas": 2 },
  "emitido_en": "2026-12-01T14:00:00Z",
  "vence_en": "2026-12-01T14:10:00Z",
  "firma": "ZmlybWEtZGUtZWplbXBsbw"
}
```

`schemas/derechos/fixtures/tramo.ejemplo.json`:

```json
{
  "tramo_id": "01JE5X7Q8R9S0T1V2W3X4Y5Z6C",
  "medidor": "ia",
  "cantidad": 500000,
  "unidad": "usd_micro",
  "epoca": 7,
  "vence_en": "2026-12-01T15:00:00Z",
  "firma": "ZmlybWEtZGUtZWplbXBsbw"
}
```

README, sección del consumidor: el tramo se descuenta una sola vez por `tramo_id`; `usado ≤ cantidad` del tramo, la
validez de la firma, que la época no retroceda y la gracia/caché (§5.5) los comprueba la isla o Central, no el
esquema; «sin saldo» (`rechazo.motivo: sin_saldo`) y «Central no responde» (sin respuesta) son resultados distintos;
las claves salen del catálogo de productos.

Test completo `schemas/test/derechos.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/derechos/v1.schema.json");
const ejemplo = () => leer("schemas/derechos/fixtures/derechos.ejemplo.json");
const tramo = () => leer("schemas/derechos/fixtures/tramo.ejemplo.json");
const ajv = new Ajv2020({ allErrors: true, strict: true });
const validar = ajv.compile(esquema);
const def = (n) => ajv.compile({ $ref: `urn:hefesto:schema:derechos:v1#/$defs/${n}` });
const validarTramo = def("tramo");
const validarPedido = def("pedido_tramo");
const validarConsumo = def("consumo");
const validarRechazo = def("rechazo_tramo");
const rechazo = () => ({ rechazo: { motivo: "sin_saldo" } });
const pedido = () => ({ medidor: "ia", cantidad: 500000, unidad: "usd_micro" });
const consumo = () => ({ tramo_id: "01JE5X7Q8R9S0T1V2W3X4Y5Z6C", usado: 120000, unidad: "usd_micro" });

test("la respuesta de ejemplo cumple el esquema", () => {
  assert.equal(validar(ejemplo()), true, JSON.stringify(validar.errors));
});

test("draft 2020-12, $id, formato y $schema del ejemplo", () => {
  assert.equal(esquema.$schema, "https://json-schema.org/draft/2020-12/schema");
  assert.equal(esquema.$id, "urn:hefesto:schema:derechos:v1");
  assert.equal(ejemplo().$schema, esquema.$id);
  assert.equal(ejemplo().formato, "hefesto.derechos/v1");
});

test("tramo, pedido y consumo de ejemplo son válidos", () => {
  assert.equal(validarTramo(tramo()), true, JSON.stringify(validarTramo.errors));
  assert.equal(validarPedido(pedido()), true, JSON.stringify(validarPedido.errors));
  assert.equal(validarConsumo(consumo()), true, JSON.stringify(validarConsumo.errors));
});

test("las tres unidades declaradas son válidas", () => {
  for (const unidad of ["usd_micro", "mensajes", "paginas"]) {
    const t = tramo();
    t.unidad = unidad;
    assert.equal(validarTramo(t), true, `${unidad}: ${JSON.stringify(validarTramo.errors)}`);
  }
});

test("el rechazo de un tramo dice su motivo: sin_saldo o no_autorizado", () => {
  for (const motivo of ["sin_saldo", "no_autorizado"]) {
    assert.equal(validarRechazo({ rechazo: { motivo } }), true, `${motivo}: ${JSON.stringify(validarRechazo.errors)}`);
  }
});

test("un tramo no es un rechazo ni un rechazo es un tramo", () => {
  assert.equal(validarRechazo(tramo()), false);
  assert.equal(validarTramo(rechazo()), false);
});

test("consumo de cero es válido (se devuelve todo el tramo)", () => {
  const c = consumo();
  c.usado = 0;
  assert.equal(validarConsumo(c), true, JSON.stringify(validarConsumo.errors));
});

test("el README separa lo que exige el esquema de lo que exige el consumidor", () => {
  const readme = readFileSync(join(raiz, "schemas/derechos/README.md"), "utf8");
  assert.ok(readme.includes("## Qué exige el esquema y qué exige el consumidor"));
});

const rechazos = {
  respuesta: [validar, ejemplo, {
    "sin seats": (d) => { delete d.cupos.seats; },
    "seats sin tope (null)": (d) => { d.cupos.seats = null; },
    "cupo negativo": (d) => { d.cupos["pos.cajas"] = -1; },
    "cupo decimal": (d) => { d.cupos["pos.cajas"] = 1.5; },
    "clave de cupo con mayúsculas": (d) => { d.cupos.Seats = 1; },
    "capacidades repetidas": (d) => { d.capacidades = ["pos", "pos"]; },
    "capacidad con espacio": (d) => { d.capacidades = ["punto de venta"]; },
    "plan desconocido": (d) => { d.plan = "enterprise"; },
    "sin epoca": (d) => { delete d.epoca; },
    "epoca negativa": (d) => { d.epoca = -1; },
    "firma vacía": (d) => { d.firma = ""; },
    "organizacion_id que no es ULID": (d) => { d.organizacion_id = "org-1"; },
    "vence_en no UTC": (d) => { d.vence_en = "2026-12-01T11:10:00-03:00"; },
    "derechos dentro del token (campo extra)": (d) => { d.token = "eyJ..."; },
    "formato equivocado": (d) => { d.formato = "hefesto.derechos/v2"; },
  }],
  tramo: [validarTramo, tramo, {
    "tramo sin unidad": (t) => { delete t.unidad; },
    "unidad desconocida": (t) => { t.unidad = "usd"; },
    "tramo_id que no es ULID": (t) => { t.tramo_id = "tramo-1"; },
    "cantidad cero": (t) => { t.cantidad = 0; },
    "sin vencimiento": (t) => { delete t.vence_en; },
    "sin firma": (t) => { delete t.firma; },
    "sin epoca": (t) => { delete t.epoca; },
    "campo extra": (t) => { t.saldo_restante = 10; },
  }],
  pedido: [validarPedido, pedido, {
    "pedido sin unidad": (p) => { delete p.unidad; },
    "pedido de cero": (p) => { p.cantidad = 0; },
    "pedido con tramo_id elegido por el cliente": (p) => { p.tramo_id = "01JE5X7Q8R9S0T1V2W3X4Y5Z6C"; },
  }],
  rechazo: [validarRechazo, rechazo, {
    "motivo desconocido": (r) => { r.rechazo.motivo = "central_caida"; },
    "rechazo sin motivo": (r) => { delete r.rechazo.motivo; },
    "motivo en la raíz": (r) => { r.motivo = "sin_saldo"; },
    "rechazo con detalle extra": (r) => { r.rechazo.saldo = 0; },
    "rechazo con un tramo adentro": (r) => { r.tramo_id = "01JE5X7Q8R9S0T1V2W3X4Y5Z6C"; },
  }],
  consumo: [validarConsumo, consumo, {
    "consumo sin unidad": (c) => { delete c.unidad; },
    "usado negativo": (c) => { c.usado = -1; },
    "tramo_id que no es ULID": (c) => { c.tramo_id = "01JE5X7Q8R9S0T1V2W3X4Y5ZL"; },
  }],
};
for (const [pieza, [validador, base, mutaciones]] of Object.entries(rechazos)) {
  for (const [nombre, mutar] of Object.entries(mutaciones)) {
    test(`rechaza (${pieza}): ${nombre}`, () => {
      const x = base();
      mutar(x);
      assert.equal(validador(x), false);
    });
  }
}
```

Verificación: `cd schemas && node --test test/derechos.test.mjs` → salida 0, `# fail 0`.

Criterios: tests en verde. Commit:
`git commit --only -- schemas/derechos schemas/test/derechos.test.mjs -m "feat(esquemas): respuesta de derechos y tramos v1; todo consumo lleva unidad y todo plan sus asientos"`.

## Tarea 6: interfaz PHP `Entitlements` y su implementación local

Lugar: `packages/hefesto-php/src/Core/Entitlements/` (namespace `Hefesto\Core\Entitlements`; ver Diagnóstico: no se
toca `composer.json`, `tests/Pest.php` ni `tests/EsqueletoTest.php`). Archivos, todos con `declare(strict_types=1);`:

- `Decision.php`: `enum Decision { case Allowed; case Denied; case Unavailable; }` (enum puro, sin valores).
- `Entitlements.php`: `interface Entitlements` con exactamente:
  - `public function can(string $capability): Decision;`
  - `public function limit(string $quota): QuotaLimit;`
  - `public function lease(string $meter, int $amount): LeaseResult;`
  - `public function report(Lease $lease, int $used): void;`
  Docblock con la regla del contrato (anexo §5): ante `Unavailable` se **niega** todo lo que amplía privilegios o
  inicia un consumo nuevo; solo sigue lo ya concedido y en uso, dentro de la gracia; `report` es idempotente por tramo.
- `QuotaLimit.php`: `final readonly class QuotaLimit`, constructor **privado**; fábricas
  `public static function of(int $value): self` (lanza `\InvalidArgumentException` si `$value < 0`),
  `public static function unlimited(): self`, `public static function unavailable(): self`; consultas
  `public function value(): ?int` (el número en `of`, `null` en los otros dos), `public function isUnlimited(): bool`,
  `public function isUnavailable(): bool`.
- `Lease.php`: `final readonly class Lease` con
  `public function __construct(public string $id, public string $meter, public int $amount, public ?\DateTimeImmutable $expiresAt)`;
  lanza `\InvalidArgumentException` si `$id === ''`, `$meter === ''` o `$amount < 1`.
- `LeaseResult.php`: `final readonly class LeaseResult`, constructor privado; fábricas
  `public static function granted(Lease $lease): self`, `public static function noBalance(): self`,
  `public static function unavailable(): self`; consultas `public function isGranted(): bool`,
  `public function isNoBalance(): bool`, `public function isUnavailable(): bool`, `public function lease(): ?Lease`
  (el tramo solo en `granted`).
- `LocalEntitlements.php`: `final class LocalEntitlements implements Entitlements`. Docblock: «implementación local para
  lotes internos sin Central y mientras no exista PU-4: todo habilitado, sin tope, nunca `Unavailable`; **no** se
  enlaza por omisión en `NucleoServiceProvider`: el sistema la enlaza explícitamente». Comportamiento:
  `can($c)` → `Decision::Allowed`; `limit($q)` → `QuotaLimit::unlimited()`; `lease($m, $a)` →
  `LeaseResult::granted(new Lease('local-'.bin2hex(random_bytes(16)), $m, $a, null))`; `report($lease, $used)` →
  no hace nada si `0 <= $used <= $lease->amount`. Lanza `\InvalidArgumentException` si `$c`, `$q` o `$m` son `''`,
  si `$a < 1` (vía `Lease`), o si `$used < 0` o `$used > $lease->amount`.
- **No** se modifica `src/Core/NucleoServiceProvider.php` (anexo §5: no se enlaza sola; cada proyecto la elige).

Test completo `packages/hefesto-php/tests/Core/EntitlementsTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Core\Entitlements\Decision;
use Hefesto\Core\Entitlements\Entitlements;
use Hefesto\Core\Entitlements\Lease;
use Hefesto\Core\Entitlements\LeaseResult;
use Hefesto\Core\Entitlements\LocalEntitlements;
use Hefesto\Core\Entitlements\QuotaLimit;
use Hefesto\Core\NucleoServiceProvider;
use Illuminate\Config\Repository;
use Illuminate\Foundation\Application;

function aplicacionSinDerechos(): Application
{
    $app = new Application(sys_get_temp_dir().'/hefesto-derechos-'.bin2hex(random_bytes(6)));
    $app->instance('config', new Repository([]));
    $app->instance('env', 'testing');
    $app->register(NucleoServiceProvider::class);
    $app->boot();

    return $app;
}

it('Decision tiene exactamente tres casos, en este orden', function () {
    expect(array_map(static fn (Decision $d): string => $d->name, Decision::cases()))
        ->toBe(['Allowed', 'Denied', 'Unavailable']);
});

it('QuotaLimit distingue un tope, sin tope y no disponible', function () {
    $cinco = QuotaLimit::of(5);
    expect($cinco->value())->toBe(5)
        ->and($cinco->isUnlimited())->toBeFalse()
        ->and($cinco->isUnavailable())->toBeFalse();

    expect(QuotaLimit::of(0)->value())->toBe(0);

    $sinTope = QuotaLimit::unlimited();
    expect($sinTope->value())->toBeNull()
        ->and($sinTope->isUnlimited())->toBeTrue()
        ->and($sinTope->isUnavailable())->toBeFalse();

    $noDisponible = QuotaLimit::unavailable();
    expect($noDisponible->value())->toBeNull()
        ->and($noDisponible->isUnlimited())->toBeFalse()
        ->and($noDisponible->isUnavailable())->toBeTrue();
});

it('QuotaLimit rechaza un tope negativo', function () {
    QuotaLimit::of(-1);
})->throws(InvalidArgumentException::class);

it('LeaseResult distingue tramo concedido, sin saldo y no disponible', function () {
    $tramo = new Lease('t-1', 'ia', 100, null);

    $concedido = LeaseResult::granted($tramo);
    expect($concedido->isGranted())->toBeTrue()
        ->and($concedido->lease())->toBe($tramo)
        ->and($concedido->isNoBalance())->toBeFalse()
        ->and($concedido->isUnavailable())->toBeFalse();

    $sinSaldo = LeaseResult::noBalance();
    expect($sinSaldo->isGranted())->toBeFalse()
        ->and($sinSaldo->lease())->toBeNull()
        ->and($sinSaldo->isNoBalance())->toBeTrue()
        ->and($sinSaldo->isUnavailable())->toBeFalse();

    $noDisponible = LeaseResult::unavailable();
    expect($noDisponible->isGranted())->toBeFalse()
        ->and($noDisponible->lease())->toBeNull()
        ->and($noDisponible->isNoBalance())->toBeFalse()
        ->and($noDisponible->isUnavailable())->toBeTrue();
});

it('Lease rechaza id o medidor vacíos y cantidad menor que 1', function (string $id, string $medidor, int $cantidad) {
    new Lease($id, $medidor, $cantidad, null);
})->with([
    'id vacío' => ['', 'ia', 1],
    'medidor vacío' => ['t-1', '', 1],
    'cantidad cero' => ['t-1', 'ia', 0],
    'cantidad negativa' => ['t-1', 'ia', -5],
])->throws(InvalidArgumentException::class);

it('la implementación local cumple el contrato: todo habilitado, sin tope, nunca Unavailable', function () {
    $derechos = new LocalEntitlements;

    expect($derechos)->toBeInstanceOf(Entitlements::class)
        ->and($derechos->can('pos'))->toBe(Decision::Allowed)
        ->and($derechos->can('cumplimiento.gestionado'))->toBe(Decision::Allowed)
        ->and($derechos->limit('seats')->isUnlimited())->toBeTrue()
        ->and($derechos->limit('seats')->isUnavailable())->toBeFalse();

    $resultado = $derechos->lease('ia', 500);
    expect($resultado->isGranted())->toBeTrue()
        ->and($resultado->isUnavailable())->toBeFalse()
        ->and($resultado->lease()?->meter)->toBe('ia')
        ->and($resultado->lease()?->amount)->toBe(500)
        ->and($resultado->lease()?->expiresAt)->toBeNull();
});

it('la implementación local da un id de tramo distinto en cada pedido', function () {
    $derechos = new LocalEntitlements;
    $a = $derechos->lease('ia', 1)->lease();
    $b = $derechos->lease('ia', 1)->lease();

    expect($a)->not->toBeNull()
        ->and($b)->not->toBeNull()
        ->and($a?->id)->not->toBe($b?->id);
});

it('report es idempotente y acepta de cero a la cantidad del tramo', function () {
    $derechos = new LocalEntitlements;
    $tramo = $derechos->lease('whatsapp.mensajes', 10)->lease();
    expect($tramo)->toBeInstanceOf(Lease::class);
    assert($tramo instanceof Lease);

    $derechos->report($tramo, 0);
    $derechos->report($tramo, 10);
    $derechos->report($tramo, 10);
})->throwsNoExceptions();

it('report rechaza un uso negativo o mayor que el tramo', function (int $usado) {
    (new LocalEntitlements)->report(new Lease('t-2', 'ia', 10, null), $usado);
})->with([-1, 11])->throws(InvalidArgumentException::class);

it('la implementación local rechaza un pedido de tramo de cero', function () {
    (new LocalEntitlements)->lease('ia', 0);
})->throws(InvalidArgumentException::class);

it('la implementación local rechaza una capacidad vacía', function () {
    (new LocalEntitlements)->can('');
})->throws(InvalidArgumentException::class);

it('la implementación local rechaza un cupo vacío', function () {
    (new LocalEntitlements)->limit('');
})->throws(InvalidArgumentException::class);

it('la implementación local rechaza un medidor vacío', function () {
    (new LocalEntitlements)->lease('', 1);
})->throws(InvalidArgumentException::class);

it('el núcleo no enlaza Entitlements por omisión: el sistema elige su implementación', function () {
    expect(aplicacionSinDerechos()->bound(Entitlements::class))->toBeFalse();
});
```

Verificación (desde la raíz del repo; requiere el `composer install` de la preparación):
`cd packages/hefesto-php && ~/bin/carga-segura pu-contratos-pest -- php -d memory_limit=1G vendor/bin/pest tests/Core/EntitlementsTest.php && ~/bin/carga-segura pu-contratos-phpstan -- vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress`
→ salida 0; Pest sin fallos; PHPStan nivel 8 `[OK] No errors`.

Criterios: tests en verde; PHPStan nivel 8 sin errores ni baseline nueva; `composer.json`, `tests/Pest.php`,
`tests/EsqueletoTest.php` y `NucleoServiceProvider.php` sin cambios. Commit:
`git commit --only -- packages/hefesto-php/src/Core/Entitlements packages/hefesto-php/tests/Core/EntitlementsTest.php -m "feat(hefesto-php): contrato Entitlements con resultado tipado e implementación local sin enlazar"`.

## Tarea 7: catálogo de productos (`hefesto.catalogo-productos/v1`) — requiere #155

Antes de empezar: comprobación de la sección «Precondición sobre #155». Si falla, `bloqueo.md` y no se hace.

Archivos: `schemas/catalogo-productos/v1.schema.json`, `schemas/catalogo-productos/fixtures/catalogo-productos.ejemplo.json`,
`schemas/catalogo-productos/README.md`, `schemas/test/catalogo-productos.test.mjs`. El ejemplo es **ilustrativo**: no
es el catálogo real ni fija precios, asientos ni plazos (el README lo dice).

Esquema (anexo §1, spec §5.5 y §6.1). Raíz `required`: `$schema`, `formato`, `productos` (`minItems 1`).
`producto`, `additionalProperties: false`, `required`: `id`, `version`, `titulo`, `tipo`, `estado`, `plan_minimo`,
`requiere`, `incompatible_con`, `modulos`, `datos_personales`, `precio`, `derechos`, `compuertas`. Opcionales
condicionados: `ejecutor`, `partes`, `servicio`, `acciones`.
- `id`: `id_producto`. `version`: `version`. `titulo`: string 1..80.
- `tipo`: enum exacto `["plan", "modulo", "servicio", "migracion", "a_medida", "paquete"]`.
- `estado`: enum exacto `["disponible", "piloto", "a_pedido", "proximamente"]` (valores de máquina, sin espacios ni
  tildes).
- `plan_minimo`: enum exacto `["gratis", "basico", "intermedio", "premium"]`.
- `ejecutor`: enum exacto `["isla", "modulo-en-isla", "mvp-coolify", "servicio", "graduacion", "migracion"]`
  (lista cerrada del anexo §1 = spec principal §5.4).
- `acciones` (opcional): arreglo `uniqueItems` de `{id: {"type": "string", "pattern": "^[a-z][a-z0-9_]{1,40}$"}, requiere_firma: boolean}`,
  ambos obligatorios, `additionalProperties: false`. Son las únicas `accion` que admite `configurar` para ese producto;
  quien hace cumplir `requiere_firma` es el agente (fuera de alcance).
- `requiere`, `incompatible_con`: arreglos `uniqueItems` de `id_producto`.
- `partes`: arreglo `uniqueItems`, `minItems 2`, de `id_producto`.
- `servicio`: `{"type": "string", "pattern": "^servicios/[a-z0-9-]+\\.yml$"}`.
- `modulos`: arreglo `uniqueItems` de `{id: ^[a-z][a-z0-9-]{1,40}$, version: version}` (ambos obligatorios,
  `additionalProperties: false`; mismos patrones que F1 `catalogo-modulos/v1.schema.json:19-27`).
- `datos_personales`: boolean.
- `precio`: `{cantidad: anyOf [{type number, minimum 0}, {type null}], unidad: enum ["uf", "clp"], periodo: enum ["mensual", "unico", "incluido", "por_definir"]}`,
  los tres obligatorios, `additionalProperties: false`. Reglas: `por_definir` ⇒ `cantidad` `null`; `incluido` ⇒
  `cantidad` `const 0`; `mensual` o `unico` ⇒ `cantidad` `{type number, exclusiveMinimum 0}`.
- `derechos`: arreglo de `derecho` (`oneOf` por `tipo`, cada rama `additionalProperties: false`):
  `capacidad` `{clave, tipo}`; `cupo` `{clave, tipo, cantidad: integer ≥ 0}`;
  `consumo` `{clave, tipo, cantidad: integer ≥ 0, unidad: unidad_consumo, periodo: enum ["diario", "mensual"]}`.
  `clave`: `clave_derecho`.
- `compuertas`: `{respaldo: boolean, retiro: boolean, licencia: anyOf [boolean, {"const": "no_aplica"}], arcop: boolean}`,
  los cuatro obligatorios, `additionalProperties: false`.
- Reglas (`allOf` de `if/then` al estilo `mvp/v1.schema.json:93-111`):
  1. `tipo == paquete` ⇒ `partes` obligatorio, `modulos` y `derechos` `maxItems 0` (las claves siguen presentes,
     vacías, para que todo producto tenga la misma forma), `ejecutor` y `acciones` prohibidos.
     `tipo != paquete` ⇒ `partes` prohibido.
  1b. `tipo ∈ {plan, paquete}` ⇒ `ejecutor` prohibido; `tipo ∈ {modulo, servicio, migracion, a_medida}` ⇒ `ejecutor`
     obligatorio.
  2. `tipo == servicio` ⇒ `servicio` obligatorio; `tipo != servicio` ⇒ `servicio` prohibido.
  3. `tipo == plan` ⇒ `derechos` `contains` `{clave: const "seats", tipo: const "cupo"}` (anexo §5: todo plan declara
     sus asientos).
  4. `datos_personales == true` ⇒ `plan_minimo` `not const "gratis"` (spec §6.1 reglas 2 y 3).

Ejemplo exacto `schemas/catalogo-productos/fixtures/catalogo-productos.ejemplo.json`:

```json
{
  "$schema": "urn:hefesto:schema:catalogo-productos:v1",
  "formato": "hefesto.catalogo-productos/v1",
  "productos": [
    {
      "id": "basico",
      "version": "1.0.0",
      "titulo": "Plan Básico",
      "tipo": "plan",
      "estado": "piloto",
      "plan_minimo": "basico",
      "requiere": [],
      "incompatible_con": [],
      "modulos": [{ "id": "login-mfa", "version": "1.0.0" }],
      "datos_personales": true,
      "precio": { "cantidad": 1.5, "unidad": "uf", "periodo": "mensual" },
      "derechos": [{ "clave": "seats", "tipo": "cupo", "cantidad": 3 }],
      "acciones": [{ "id": "habilitar_ingreso_emergencia", "requiere_firma": true }],
      "compuertas": { "respaldo": true, "retiro": false, "licencia": "no_aplica", "arcop": true }
    },
    {
      "id": "reportes-pdf",
      "version": "1.0.0",
      "titulo": "Reportes en PDF",
      "tipo": "modulo",
      "estado": "disponible",
      "plan_minimo": "basico",
      "ejecutor": "modulo-en-isla",
      "requiere": ["basico"],
      "incompatible_con": [],
      "modulos": [{ "id": "reportes", "version": "1.0.0" }],
      "datos_personales": false,
      "precio": { "cantidad": 0, "unidad": "uf", "periodo": "incluido" },
      "derechos": [{ "clave": "reportes", "tipo": "capacidad" }],
      "compuertas": { "respaldo": true, "retiro": true, "licencia": true, "arcop": false }
    },
    {
      "id": "boleta",
      "version": "1.0.0",
      "titulo": "Boleta electrónica",
      "tipo": "modulo",
      "estado": "piloto",
      "plan_minimo": "intermedio",
      "ejecutor": "modulo-en-isla",
      "requiere": ["basico"],
      "incompatible_con": [],
      "modulos": [{ "id": "sii", "version": "1.0.0" }],
      "datos_personales": true,
      "precio": { "cantidad": null, "unidad": "uf", "periodo": "por_definir" },
      "derechos": [{ "clave": "boleta", "tipo": "capacidad" }],
      "compuertas": { "respaldo": true, "retiro": false, "licencia": "no_aplica", "arcop": true }
    },
    {
      "id": "boletines",
      "version": "1.0.0",
      "titulo": "Boletines",
      "tipo": "servicio",
      "estado": "a_pedido",
      "plan_minimo": "basico",
      "ejecutor": "servicio",
      "servicio": "servicios/boletines.yml",
      "acciones": [
        { "id": "alta_usuario", "requiere_firma": false },
        { "id": "baja_usuario", "requiere_firma": false }
      ],
      "requiere": ["basico"],
      "incompatible_con": [],
      "modulos": [],
      "datos_personales": true,
      "precio": { "cantidad": null, "unidad": "uf", "periodo": "por_definir" },
      "derechos": [{ "clave": "boletines.envios", "tipo": "consumo", "cantidad": 1000, "unidad": "mensajes", "periodo": "mensual" }],
      "compuertas": { "respaldo": false, "retiro": false, "licencia": false, "arcop": false }
    },
    {
      "id": "pack-comercio",
      "version": "1.0.0",
      "titulo": "Paquete comercio",
      "tipo": "paquete",
      "estado": "piloto",
      "plan_minimo": "basico",
      "partes": ["basico", "reportes-pdf"],
      "requiere": [],
      "incompatible_con": [],
      "modulos": [],
      "datos_personales": true,
      "precio": { "cantidad": null, "unidad": "uf", "periodo": "por_definir" },
      "derechos": [],
      "compuertas": { "respaldo": true, "retiro": false, "licencia": "no_aplica", "arcop": true }
    }
  ]
}
```

README, sección del consumidor: ids únicos, `requiere`/`incompatible_con`/`partes` apuntan a productos existentes y no
a sí mismos, cada `modulos[]` existe en `schemas/catalogo-modulos/v1.json` con esa versión, claves de derecho e ids
de `acciones` únicos por producto, `requiere_firma` lo hace cumplir el agente, estado efectivo (Tarea 8) y la comprobación en ejecución (compuertas, fuente de más de una hora ⇒
`a_pedido`) la hacen Central y el test, no el esquema; precios reales: spec §6.1 y decisiones abiertas de César.

Test completo `schemas/test/catalogo-productos.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import Ajv2020 from "ajv/dist/2020.js";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const esquema = leer("schemas/catalogo-productos/v1.schema.json");
const ejemplo = () => leer("schemas/catalogo-productos/fixtures/catalogo-productos.ejemplo.json");
const catalogoModulos = leer("schemas/catalogo-modulos/v1.json");
const validar = new Ajv2020({ allErrors: true, strict: true }).compile(esquema);
const p = (c, id) => c.productos.find((x) => x.id === id);

test("el ejemplo cumple el esquema", () => {
  assert.equal(validar(ejemplo()), true, JSON.stringify(validar.errors));
});

test("draft 2020-12, $id, formato y $schema del ejemplo", () => {
  assert.equal(esquema.$schema, "https://json-schema.org/draft/2020-12/schema");
  assert.equal(esquema.$id, "urn:hefesto:schema:catalogo-productos:v1");
  assert.equal(ejemplo().$schema, esquema.$id);
  assert.equal(ejemplo().formato, "hefesto.catalogo-productos/v1");
});

test("los ids son únicos y requiere, incompatible_con y partes apuntan a productos existentes", () => {
  const c = ejemplo();
  const ids = c.productos.map((x) => x.id);
  assert.equal(new Set(ids).size, ids.length);
  for (const x of c.productos) {
    for (const d of [...x.requiere, ...x.incompatible_con, ...(x.partes ?? [])]) assert.ok(ids.includes(d), `${x.id} → ${d}`);
    assert.ok(!x.requiere.includes(x.id), `${x.id} se requiere a sí mismo`);
  }
});

test("cada módulo de un producto existe en el catálogo de módulos con esa versión", () => {
  const porId = Object.fromEntries(catalogoModulos.modulos.map((m) => [m.id, m]));
  for (const x of ejemplo().productos) {
    for (const { id, version } of x.modulos) {
      assert.ok(porId[id], `${x.id}: módulo ${id} no está en el catálogo de módulos`);
      assert.equal(porId[id].version, version, `${x.id}: ${id}`);
    }
  }
});

test("las claves de derechos y los ids de acciones son únicos dentro de cada producto", () => {
  for (const x of ejemplo().productos) {
    const claves = x.derechos.map((d) => d.clave);
    assert.equal(new Set(claves).size, claves.length, x.id);
    const acciones = (x.acciones ?? []).map((a) => a.id);
    assert.equal(new Set(acciones).size, acciones.length, x.id);
  }
});

test("los seis ejecutores de la lista cerrada son válidos en un producto que lo exige", () => {
  for (const ejecutor of ["isla", "modulo-en-isla", "mvp-coolify", "servicio", "graduacion", "migracion"]) {
    const c = ejemplo();
    p(c, "reportes-pdf").ejecutor = ejecutor;
    assert.equal(validar(c), true, `${ejecutor}: ${JSON.stringify(validar.errors)}`);
  }
});

test("acciones es opcional", () => {
  const c = ejemplo();
  delete p(c, "basico").acciones;
  delete p(c, "boletines").acciones;
  assert.equal(validar(c), true, JSON.stringify(validar.errors));
});

test("cada estado declarado y cada precio válido se aceptan", () => {
  for (const estado of ["disponible", "piloto", "a_pedido", "proximamente"]) {
    const c = ejemplo();
    p(c, "basico").estado = estado;
    assert.equal(validar(c), true, `${estado}: ${JSON.stringify(validar.errors)}`);
  }
  const c = ejemplo();
  p(c, "boleta").precio = { cantidad: 18, unidad: "uf", periodo: "unico" };
  p(c, "boletines").precio = { cantidad: 25000, unidad: "clp", periodo: "mensual" };
  assert.equal(validar(c), true, JSON.stringify(validar.errors));
});

test("un plan gratis sin datos personales es válido", () => {
  const c = ejemplo();
  c.productos.push({
    id: "gratis", version: "1.0.0", titulo: "Plan Gratis", tipo: "plan", estado: "disponible",
    plan_minimo: "gratis", requiere: [], incompatible_con: [], modulos: [],
    datos_personales: false, precio: { cantidad: 0, unidad: "uf", periodo: "incluido" },
    derechos: [{ clave: "seats", tipo: "cupo", cantidad: 1 }, { clave: "ia", tipo: "consumo", cantidad: 100000, unidad: "usd_micro", periodo: "diario" }],
    compuertas: { respaldo: false, retiro: false, licencia: "no_aplica", arcop: false },
  });
  assert.equal(validar(c), true, JSON.stringify(validar.errors));
});

test("el README separa lo que exige el esquema de lo que exige el consumidor", () => {
  const readme = readFileSync(join(raiz, "schemas/catalogo-productos/README.md"), "utf8");
  assert.ok(readme.includes("## Qué exige el esquema y qué exige el consumidor"));
});

const mutaciones = {
  "estado con espacio (a pedido)": (c) => { p(c, "boletines").estado = "a pedido"; },
  "estado con tilde (próximamente)": (c) => { p(c, "boleta").estado = "próximamente"; },
  "estado de módulo en un producto (parcial)": (c) => { p(c, "basico").estado = "parcial"; },
  "precio sin unidad": (c) => { delete p(c, "basico").precio.unidad; },
  "precio en dólares": (c) => { p(c, "basico").precio.unidad = "usd"; },
  "precio número suelto": (c) => { p(c, "basico").precio = 1.5; },
  "por_definir con cantidad": (c) => { p(c, "boleta").precio.cantidad = 2; },
  "incluido con cantidad": (c) => { p(c, "reportes-pdf").precio.cantidad = 1; },
  "mensual en cero": (c) => { p(c, "basico").precio.cantidad = 0; },
  "mensual sin cantidad (null)": (c) => { p(c, "basico").precio.cantidad = null; },
  "tipo desconocido": (c) => { p(c, "basico").tipo = "suscripcion"; },
  "plan mínimo desconocido": (c) => { p(c, "basico").plan_minimo = "pro"; },
  "paquete sin partes": (c) => { delete p(c, "pack-comercio").partes; },
  "paquete con una sola parte": (c) => { p(c, "pack-comercio").partes = ["basico"]; },
  "paquete con módulos": (c) => { p(c, "pack-comercio").modulos = [{ id: "reportes", version: "1.0.0" }]; },
  "paquete con ejecutor": (c) => { p(c, "pack-comercio").ejecutor = "isla"; },
  "paquete con acciones": (c) => { p(c, "pack-comercio").acciones = [{ id: "alta_usuario", requiere_firma: false }]; },
  "partes en un módulo": (c) => { p(c, "reportes-pdf").partes = ["basico", "boleta"]; },
  "módulo sin ejecutor": (c) => { delete p(c, "reportes-pdf").ejecutor; },
  "servicio sin ejecutor": (c) => { delete p(c, "boletines").ejecutor; },
  "plan con ejecutor": (c) => { p(c, "basico").ejecutor = "isla"; },
  "ejecutor fuera de la lista (servicio-gestionado)": (c) => { p(c, "boletines").ejecutor = "servicio-gestionado"; },
  "ejecutor fuera de la lista (vitrina)": (c) => { p(c, "reportes-pdf").ejecutor = "vitrina"; },
  "acción sin requiere_firma": (c) => { delete p(c, "boletines").acciones[0].requiere_firma; },
  "requiere_firma como texto": (c) => { p(c, "boletines").acciones[0].requiere_firma = "si"; },
  "id de acción con guion": (c) => { p(c, "boletines").acciones[0].id = "alta-usuario"; },
  "id de acción con mayúsculas": (c) => { p(c, "boletines").acciones[0].id = "AltaUsuario"; },
  "acción con comando": (c) => { p(c, "boletines").acciones[0].comando = "useradd"; },
  "acciones repetidas idénticas": (c) => { p(c, "boletines").acciones = [{ id: "alta_usuario", requiere_firma: false }, { id: "alta_usuario", requiere_firma: false }]; },
  "servicio sin ficha": (c) => { delete p(c, "boletines").servicio; },
  "ficha de servicio fuera de servicios/": (c) => { p(c, "boletines").servicio = "../secretos.yml"; },
  "ficha de servicio en un módulo": (c) => { p(c, "reportes-pdf").servicio = "servicios/reportes.yml"; },
  "consumo sin unidad": (c) => { delete p(c, "boletines").derechos[0].unidad; },
  "consumo sin periodo": (c) => { delete p(c, "boletines").derechos[0].periodo; },
  "consumo con unidad desconocida": (c) => { p(c, "boletines").derechos[0].unidad = "usd"; },
  "cupo sin cantidad": (c) => { delete p(c, "basico").derechos[0].cantidad; },
  "capacidad con cantidad": (c) => { p(c, "reportes-pdf").derechos[0].cantidad = 1; },
  "tipo de derecho desconocido": (c) => { p(c, "reportes-pdf").derechos[0].tipo = "flag"; },
  "clave de derecho con mayúsculas": (c) => { p(c, "basico").derechos[0].clave = "Seats"; },
  "plan sin seats": (c) => { p(c, "basico").derechos = []; },
  "plan con seats como capacidad": (c) => { p(c, "basico").derechos = [{ clave: "seats", tipo: "capacidad" }]; },
  "gratis con datos personales": (c) => { p(c, "basico").plan_minimo = "gratis"; },
  "licencia con texto": (c) => { p(c, "basico").compuertas.licencia = "si"; },
  "compuerta faltante": (c) => { delete p(c, "basico").compuertas.arcop; },
  "id con mayúsculas": (c) => { p(c, "basico").id = "Basico"; },
  "módulo con versión no semver": (c) => { p(c, "basico").modulos[0].version = "1.0"; },
  "clave extra en un producto": (c) => { p(c, "basico").imagen = "ghcr.io/x/y"; },
  "catálogo vacío": (c) => { c.productos = []; },
  "formato equivocado": (c) => { c.formato = "hefesto.catalogo-modulos/v1"; },
};
for (const [nombre, mutar] of Object.entries(mutaciones)) {
  test(`rechaza: ${nombre}`, () => {
    const c = ejemplo();
    mutar(c);
    assert.equal(validar(c), false);
  });
}
```

Verificación: `cd schemas && node --test test/catalogo-productos.test.mjs` → salida 0, `# fail 0`.

Criterios: tests en verde; `schemas/catalogo-modulos/**` sin cambios. Commit:
`git commit --only -- schemas/catalogo-productos/v1.schema.json schemas/catalogo-productos/fixtures schemas/catalogo-productos/README.md schemas/test/catalogo-productos.test.mjs -m "feat(esquemas): catálogo de productos v1 con estados de máquina y precio siempre con unidad"`.

## Tarea 8: estado efectivo del catálogo (función pura) — requiere #155 y la Tarea 7

Archivos: `schemas/catalogo-productos/estado-efectivo.mjs`, `schemas/test/estado-efectivo.test.mjs`.

Contrato del módulo ES (sin dependencias, sin E/S, no muta sus entradas):
- `export const ESTADOS_PRODUCTO` = `Object.freeze(["disponible", "piloto", "a_pedido", "proximamente"])`, de mejor a
  peor.
- `export const TOPE_POR_MODULO` = `Object.freeze({ disponible: "disponible", parcial: "piloto", planificado: "proximamente" })` (anexo §1).
- `export function topePorModulo(estadoModulo)`: devuelve el tope; lanza `TypeError` si el estado no está en la tabla.
- `export function estadoEfectivo({ declarado, estadosModulos = [], comprobado = null })`: el **peor** (mayor índice en
  `ESTADOS_PRODUCTO`) entre `declarado`, los topes de cada `estadosModulos[i]` y `comprobado` (si no es `null`).
  Lanza `TypeError` si `declarado` o `comprobado` (no nulo) no están en `ESTADOS_PRODUCTO`, o si un estado de módulo
  no está en la tabla. Nunca mejora el declarado.
- `export function estadosDeModulos(producto, catalogoModulos)`: devuelve el arreglo de `estado` de cada
  `producto.modulos[i]` buscado por `id` en `catalogoModulos.modulos`; lanza `Error` si un id no existe o la versión
  no coincide.
- `export function estadoEfectivoDeProducto(id, productos, catalogoModulos)`: busca el producto por `id` en el arreglo
  `productos` (lanza `Error` si no existe). Si no es `paquete`: `estadoEfectivo({ declarado, estadosModulos: estadosDeModulos(producto, catalogoModulos) })`.
  Si es `paquete` (anexo §1: «su estado efectivo es el peor de sus partes»): el peor entre su `estado` declarado y el
  estado efectivo de cada una de sus `partes`, calculado con esta misma función. Lanza `Error` si una parte no existe
  o si hay un ciclo de partes (un paquete que se contiene a sí mismo, directa o indirectamente).

Test completo `schemas/test/estado-efectivo.test.mjs`:

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
import {
  ESTADOS_PRODUCTO, TOPE_POR_MODULO, topePorModulo, estadoEfectivo, estadosDeModulos, estadoEfectivoDeProducto,
} from "../catalogo-productos/estado-efectivo.mjs";

const raiz = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (r) => JSON.parse(readFileSync(join(raiz, r), "utf8"));
const productos = leer("schemas/catalogo-productos/fixtures/catalogo-productos.ejemplo.json").productos;
const catalogoModulos = leer("schemas/catalogo-modulos/v1.json");

test("el orden de los estados va de mejor a peor", () => {
  assert.deepEqual([...ESTADOS_PRODUCTO], ["disponible", "piloto", "a_pedido", "proximamente"]);
  assert.ok(Object.isFrozen(ESTADOS_PRODUCTO));
});

test("la tabla de topes es la del anexo §1", () => {
  assert.deepEqual({ ...TOPE_POR_MODULO }, { disponible: "disponible", parcial: "piloto", planificado: "proximamente" });
  assert.equal(topePorModulo("disponible"), "disponible");
  assert.equal(topePorModulo("parcial"), "piloto");
  assert.equal(topePorModulo("planificado"), "proximamente");
});

test("un estado de módulo desconocido lanza", () => {
  assert.throws(() => topePorModulo("beta"), TypeError);
  assert.throws(() => estadoEfectivo({ declarado: "disponible", estadosModulos: ["beta"] }), TypeError);
});

test("el efectivo es el peor entre declarado, módulos y comprobado", () => {
  const casos = [
    [{ declarado: "disponible" }, "disponible"],
    [{ declarado: "disponible", estadosModulos: ["disponible"] }, "disponible"],
    [{ declarado: "disponible", estadosModulos: ["disponible", "parcial"] }, "piloto"],
    [{ declarado: "disponible", estadosModulos: ["planificado"] }, "proximamente"],
    [{ declarado: "piloto", estadosModulos: ["disponible"], comprobado: "a_pedido" }, "a_pedido"],
    [{ declarado: "a_pedido", estadosModulos: ["parcial"], comprobado: null }, "a_pedido"],
    [{ declarado: "proximamente", estadosModulos: [], comprobado: "disponible" }, "proximamente"],
    [{ declarado: "a_pedido", estadosModulos: ["planificado"], comprobado: "a_pedido" }, "proximamente"],
  ];
  for (const [entrada, esperado] of casos) {
    assert.equal(estadoEfectivo(entrada), esperado, JSON.stringify(entrada));
  }
});

test("nunca mejora el declarado", () => {
  for (const declarado of ESTADOS_PRODUCTO) {
    for (const comprobado of [null, ...ESTADOS_PRODUCTO]) {
      const efectivo = estadoEfectivo({ declarado, estadosModulos: ["disponible"], comprobado });
      assert.ok(ESTADOS_PRODUCTO.indexOf(efectivo) >= ESTADOS_PRODUCTO.indexOf(declarado), `${declarado}/${comprobado}`);
    }
  }
});

test("estados con espacio, tilde o desconocidos lanzan", () => {
  assert.throws(() => estadoEfectivo({ declarado: "a pedido" }), TypeError);
  assert.throws(() => estadoEfectivo({ declarado: "próximamente" }), TypeError);
  assert.throws(() => estadoEfectivo({ declarado: "disponible", comprobado: "beta" }), TypeError);
});

test("no muta la entrada", () => {
  const entrada = Object.freeze({ declarado: "piloto", estadosModulos: Object.freeze(["parcial"]), comprobado: null });
  assert.equal(estadoEfectivo(entrada), "piloto");
});

test("con el catálogo de módulos real (F1), el estado efectivo de cada producto del ejemplo", () => {
  const efectivo = Object.fromEntries(productos.map((x) => [
    x.id, estadoEfectivoDeProducto(x.id, productos, catalogoModulos),
  ]));
  assert.deepEqual(efectivo, {
    basico: "piloto",
    "reportes-pdf": "piloto",
    boleta: "proximamente",
    boletines: "a_pedido",
    "pack-comercio": "piloto",
  });
});

const paquete = (partes, estado = "disponible") => ({
  id: "pack-prueba", tipo: "paquete", estado, partes, modulos: [],
});

test("un paquete toma el peor estado efectivo de sus partes", () => {
  const conBoleta = [...productos, paquete(["basico", "boleta"])];
  assert.equal(estadoEfectivoDeProducto("pack-prueba", conBoleta, catalogoModulos), "proximamente");
  const conServicio = [...productos, paquete(["reportes-pdf", "boletines"])];
  assert.equal(estadoEfectivoDeProducto("pack-prueba", conServicio, catalogoModulos), "a_pedido");
});

test("un paquete nunca mejora su estado declarado", () => {
  const lista = [...productos, paquete(["basico", "reportes-pdf"], "proximamente")];
  assert.equal(estadoEfectivoDeProducto("pack-prueba", lista, catalogoModulos), "proximamente");
});

test("un paquete con una parte inexistente lanza", () => {
  const lista = [...productos, paquete(["basico", "no-existe"])];
  assert.throws(() => estadoEfectivoDeProducto("pack-prueba", lista, catalogoModulos), Error);
});

test("un producto inexistente lanza", () => {
  assert.throws(() => estadoEfectivoDeProducto("no-existe", productos, catalogoModulos), Error);
});

test("un ciclo de paquetes lanza en vez de colgarse", () => {
  const a = { id: "pack-a", tipo: "paquete", estado: "disponible", partes: ["basico", "pack-b"], modulos: [] };
  const b = { id: "pack-b", tipo: "paquete", estado: "disponible", partes: ["basico", "pack-a"], modulos: [] };
  assert.throws(() => estadoEfectivoDeProducto("pack-a", [...productos, a, b], catalogoModulos), Error);
});

test("un módulo que no está en el catálogo o con otra versión lanza", () => {
  assert.throws(() => estadosDeModulos({ id: "x", modulos: [{ id: "pos", version: "1.0.0" }] }, catalogoModulos), Error);
  assert.throws(() => estadosDeModulos({ id: "x", modulos: [{ id: "reportes", version: "9.9.9" }] }, catalogoModulos), Error);
});
```

Verificación: `cd schemas && node --test test/estado-efectivo.test.mjs` → salida 0, `# fail 0`.

Criterios: tests en verde; la función no importa nada fuera de sí misma. Commit:
`git commit --only -- schemas/catalogo-productos/estado-efectivo.mjs schemas/test/estado-efectivo.test.mjs -m "feat(esquemas): estado efectivo del catálogo, el peor entre declarado, módulos, comprobado y partes del paquete"`.

## Verificación final

Con `bash $S/verificar.sh pu-contratos-r2 final '<comando>'`, cada uno por separado:
- `cd schemas && npm test` → salida 0 (incluye los tests de F1 y los existentes de develop; ninguno se toca).
- `cd packages/hefesto-php && ~/bin/carga-segura pu-contratos-pest -- php -d memory_limit=1G vendor/bin/pest tests/Core/EntitlementsTest.php && ~/bin/carga-segura pu-contratos-phpstan -- vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress` → salida 0.
- `red-team-fuzzer .` → salida 0.
- `universal-pattern-detector --with-semgrep .` → salida 0.

## Prohibiciones para el constructor

- No subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ningún cupo de `~/bin/carga-segura`; no exportar variables
  `CARGA_*`. Lo pesado (npm ci, composer install, pest, phpstan) va por `carga-segura`, un trabajo a la vez.
- No tocar la skill `minimax-con-arquitecto-claude` ni sus scripts (`verificar.sh`, `proveedores.sh`,
  `comprobar-entrega.sh`, etc.), ni este `plan.md`, `base.txt` o `cambiados.txt`.
- No tocar `.env*`, `.githooks/`, `.github/`, `composer.json` (raíz ni del paquete), `schemas/package.json`,
  `schemas/package-lock.json`, `tests/Pest.php`, `tests/EsqueletoTest.php`, `NucleoServiceProvider.php`, ni ningún
  esquema existente (`schemas/core`, `schemas/statemachine`, `schemas/typespec`, `schemas/modulos`, `schemas/openapi`,
  `schemas/catalogo-modulos`, `schemas/mvp`, `schemas/graduacion`). No renombrar contratos existentes
  (`graduacion/v1`, `hefesto.mvp/v1`, `hefesto.catalogo-modulos/v1`, `hefesto-desplegar/v1`, `rescate-evento-v1`,
  `autorizacion-origen-v1`).
- No cambiar los tests de aceptación de este plan para que pasen: si uno es imposible, `bloqueo.md` con el error literal.
- No fusionar, rebasar ni cherry-pick de #155 u otras ramas; no cambiar de rama.
- Commits por tarea con `git commit --only -- <rutas>`, mensajes en español, **sin `Co-Authored-By` ni ninguna
  atribución a IA**. Sin push, sin PR, sin tag.
- Ningún dato real de clientes, secreto ni credencial en ejemplos: los ULID, hashes y firmas del plan son de ejemplo.

## Decisiones confirmadas por el arquitecto principal (anexo actualizado, 1-dic)

Ya no son preguntas; el constructor y el revisor las toman como especificación:
- La orden no lleva `ejecutor` ni `imagen` (el anexo corrigió su ejemplo).
- `ejecutor` del catálogo: enum cerrado `isla | modulo-en-isla | mvp-coolify | servicio | graduacion | migracion`;
  prohibido en `plan` y `paquete`, obligatorio en los demás tipos.
- `paquete`: solo `partes` (≥ 2), sin ejecutor, módulos, derechos ni acciones; su estado efectivo es el peor de sus
  partes (y nunca mejor que su declarado); parte inexistente = error.
- Precio (`por_definir` ⇒ `null`, `incluido` ⇒ 0, `mensual`/`unico` ⇒ > 0), `licencia` booleano o `"no_aplica"`,
  unidades `usd_micro | mensajes | paginas` cerradas y período `diario | mensual`, `capacidad` sin cantidad,
  coherencia estado/error del resultado, `archivada` fuera del informe del nodo, `ip_hmac` de 64 hex, orden de estados
  `proximamente` < `a_pedido` < `piloto` < `disponible`, `$schema` obligatorio en documentos raíz.
- Parámetros de la orden: solo escalares y nunca datos personales; una acción sobre una persona lleva `persona_id`.
- Firma de staff: el esquema de la orden la exige solo en `retirar`; el catálogo declara `acciones: [{id, requiere_firma}]`
  y `configurar` exige `accion` snake_case; hacer cumplir `requiere_firma` es del agente.
- `contexto.origen` opcional, texto o `null`.
- `epoca` entero ≥ 0 obligatorio en respuesta y tramo; rechazo de tramo `{rechazo: {motivo: sin_saldo | no_autorizado}}`.
- `LocalEntitlements` no se enlaza por omisión (anexo §5); el test que lo exige se mantiene.

## Preguntas al arquitecto principal

- **P10. Formato de las firmas** (D12, abierta; anexo §9 «no decide»). **Elegido mientras tanto:** `firma_central`,
  `firma_staff`, la `firma` de derechos y la del tramo son cadenas opacas no vacías (1–4096), sin patrón. Cuando D12 fije
  algoritmo y formato, se publica una versión que lo valide.

## Fuera de alcance

- Endpoints HTTP (`/agente/v1/tomar|eventos|resultado|estado`, `/derechos/v1`, `/derechos/v1/tramos`,
  `/derechos/v1/consumos`), autenticación del agente, límite de peticiones y biblioteca de arriendo.
- Agente del nodo, ejecutores (`hefesto desplegar` y su `suspender`), Central, panel, sitio, UI de cualquier tipo.
- Firma criptográfica real, verificación de firmas, ancla de confianza, rotación y revocación de llaves (D12).
- Cobro, estados de cobro y calce `pagada` (manda R1, `feature/cobro-dte-spec`).
- Enlazar `Entitlements` en el contenedor, adaptadores `SeatLimit` (U2) y `Capacidades` (cumplimiento), implementación
  por red, caché y gracia de 72 h.
- Comprobación en ejecución del estado efectivo (compuertas reales, fuente con más de una hora ⇒ `a_pedido`).
- Hacer cumplir `acciones[].requiere_firma` y la firma del corte de graduación o del ingreso de emergencia (agente).
- El catálogo de productos real, precios de complementos, asientos por plan, plazos de mora/exportación/volcado
  (D11), razón social (D8b), respaldo en Básico (D13), WhatsApp (D14), D16, D17 y cualquier otra decisión abierta de
  César: no se inventan.
- Validar estos esquemas desde PHP o desde un comando `scaffold`; tocar `graduacion/v1`, `mvp`, `catalogo-modulos`,
  `rescate-evento-v1` o `autorizacion-origen-v1`; workflows de CI.
- Push, PR, merge, rebase sobre develop (lo hace el orquestador cuando #155 esté fusionado).

PLAN_LISTO
