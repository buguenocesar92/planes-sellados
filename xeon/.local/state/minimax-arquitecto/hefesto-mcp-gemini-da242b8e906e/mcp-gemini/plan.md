# Plan mcp-gemini: registrar hefesto-context para Gemini y herramienta `hefesto_statemachine_check`

Repo: `hefesto-scaffold` (Hefesto). Worktree: `/home/cesar/ai-worktrees/hefesto-mcp-gemini`, rama `feature/mcp-gemini`.
Todos los comandos se corren desde la raíz del worktree. Español en comentarios y commits; identificadores en inglés.

**Preparación (una vez, antes de la Tarea 1).**

El worktree no trae dependencias (están ignoradas por git). Instálalas:

```bash
composer install --no-interaction --no-scripts
npm ci --prefix schemas/typespec --ignore-scripts --no-audit --no-fund
```

Reglas de trabajo, iguales en las cuatro tareas:
- Test primero. Registra el ROJO antes de escribir el código: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini <N> --rojo '<comando>'`. Después el verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini <N> '<comando>'`.
- Un commit por tarea con `git commit --only -- <rutas>` (rutas exactas, listadas en cada tarea). Mensaje en español, sin atribución a ninguna IA.
- `node --test` siempre con archivos nombrados uno por uno (un comodín que no encuentra nada sale 0).
- No toques `schemas/statemachine/fixtures/`, el spec, `.githooks/` ni la skill del arquitecto. Nada de publicar la rama, abrir PR ni lanzar CI.
- Las advertencias amarillas («!» / `WARN`) de Pest en este worktree ya existían antes del cambio y no cuentan: lo que importa es el código de salida 0 y que no haya `FAIL`.

## Diagnóstico

1. **Gemini no ve el servidor.** `.mcp.json:23-27` registra `hefesto-context` (`node tools/mcp-hefesto-context/index.mjs`), pero `.gemini/config.json:1-5` solo declara `laravel-server`. La forma de ese archivo es `"<nombre>": { "command": ..., "args": [...] }`, sin `type` ni `env`.
2. **Nadie vigila `.gemini/config.json`.** `tests/Feature/HerramientasDelProyectoTest.php:40-90` busca credenciales solo en `.mcp.json` (ruta fija en la línea 50) y no hay ninguna prueba de que los dos archivos declaren el mismo servidor.
3. **No hay herramienta para validar una máquina de estados.** `tools/mcp-hefesto-context/index.mjs:29-73` declara cuatro herramientas; `hefesto_schema_map` solo lista las máquinas. El validador JS ya existe y es puro: `validateMachine` en `schemas/typespec/statemachine/src/machine.js:41-121` (sin imports, no necesita `node_modules`).
4. **Evaluar transiciones desde Node no es posible sin compilar, y no se va a reimplementar.** El contrato de evaluación vive en `core-rs/crates/hefesto-statemachine` (Rust) y `packages/hefesto-php/src/StateMachine/TransitionValidator.php` (PHP). El binding Wasm existe (`core-rs/crates/hefesto-wasm-bindings/src/statemachine.rs:10-20`, `validateTransition`) pero está detrás de la feature `statemachine`, apagada por defecto (`core-rs/crates/hefesto-wasm-bindings/Cargo.toml:15-19`); `core-rs/npm/core-wasm/scripts/build.sh:21-22` compila sin `--features`, y `core-rs/npm/core-wasm/.gitignore` ignora `/dist`: en el repo no hay ningún `.wasm`. **Decisión: la herramienta solo valida la máquina.** `state`, `action`, `payload` y `context` NO entran al `inputSchema`; `assertKnownArgs` (`index.mjs:76-80`) los rechaza con `invalid_arguments`. Un evaluador en JS sería una tercera copia del contrato: prohibido.
5. **`validateMachine` lanza con formas que no espera.** Con `transitions: [null]`, `transitions: [7]` o `guard: [null]` lanza `TypeError` (`machine.js:82-89` y `:110` leen propiedades sin comprobar que sea objeto), y con unos 30 000 niveles de anidación el `JSON.stringify` de sus mensajes lanza `RangeError`. Comprobado ejecutándolo. También lanza si la máquina misma no es un objeto (`validateMachine(null)`). Es un defecto del validador y se arregla ahí (Tarea 1, decisión del arquitecto): elementos que no son objeto JSON y anidación de más de 128 niveles devuelven `invalid-shape`. La herramienta MCP no lleva `try/catch` para esto.
6. **Tests que fijan la lista de herramientas y de archivos** (se rompen si no se actualizan):
   - `tools/mcp-hefesto-context/test/diagnostics.test.mjs:103-108` exige exactamente cuatro nombres en `tools/list`.
   - `tools/mcp-hefesto-context/test/protocol.test.mjs:74-86` recorre «las cuatro herramientas».
   - `tests/Generador/CiDelNucleoTest.php:344-347` exige 8 archivos `test/*.test.mjs` y que el paso `run: node --test …` de `.github/workflows/contratos-node.yml` (última línea del archivo) los nombre todos.
7. **Cupo.** `TOOL_CONCURRENCY` (`index.mjs:24`) solo limita las herramientas que lanzan procesos, y `test/limiter.test.mjs:49-51` fija ese objeto. La herramienta nueva no lanza procesos (valida ≤64 KiB en memoria), así que NO lleva cupo propio: pasa por `callTool` (`index.mjs:89-106`) igual que `hefesto_schema_map`, con `assertKnownArgs` y `fitToCap`. No modifiques `TOOL_CONCURRENCY`.

**Nota del arquitecto:** el tope es 128 (no 16) para coincidir con la Enmienda 1 del spec (profundidad máxima 128 en todos los validadores).

## Patrones de diseño (Refactoring Guru)

**No.** Es una entrada más en la tabla `TOOLS` que ya existe y un módulo de una función; no hay tres casos de variación que justifiquen Strategy, Adapter ni otro patrón. El validador se reutiliza importándolo, no envolviéndolo en una jerarquía.

## Tarea 1 — `validateMachine` nunca lanza: `invalid-shape` para lo que no es objeto y tope de profundidad

Archivos: `schemas/typespec/test/machine.test.js`, `schemas/typespec/statemachine/src/machine.js`.

Contrato nuevo de `validateMachine(machine)` (lo demás no cambia; los 25 fixtures inválidos conservan su código):
- `machine` que no es un objeto JSON (null, undefined, escalar, lista) → `[{ code: "invalid-shape", message: "la máquina debe ser un objeto JSON" }]` y termina.
- Más de `MAX_DEPTH = 128` niveles de objetos/listas anidados (la máquina es el nivel 1) → `[{ code: "invalid-shape", message: "la máquina anida más de 128 niveles" }]` y termina. Se mide con pila propia (sin recursión) y antes de cualquier `JSON.stringify`; una referencia circular también cae acá.
- Transición que no es objeto → `invalid-shape` con mensaje `cada transición debe ser un objeto JSON, llegó <JSON>` y sigue con la siguiente.
- Condición de guard que no es objeto → `invalid-shape` con mensaje `transición "<name>": cada condición del guard debe ser un objeto JSON, llegó <JSON>` y sigue con la siguiente.
- Se exporta `MAX_DEPTH`. `normalizeMachine` no cambia.

**Paso 1 (test primero).** En `schemas/typespec/test/machine.test.js`:

a) Línea 4: agrega `MAX_DEPTH` al import: `import { normalizeMachine, validateMachine, FORMAT, GUARD_OPS, MAX_DEPTH } from "../statemachine/src/machine.js";`

b) Agrega al final del archivo este bloque exacto (usa el `minimal` que ya existe en el archivo):

```js
test("una máquina que no es un objeto JSON da invalid-shape sin lanzar", () => {
  for (const value of [null, undefined, 7, "texto", true, [], [minimal()]]) {
    assert.deepEqual(validateMachine(value), [{ code: "invalid-shape", message: "la máquina debe ser un objeto JSON" }], JSON.stringify(value));
  }
});

test("una transición que no es un objeto JSON da invalid-shape y las demás se siguen validando", () => {
  for (const bad of [null, 7, "t", true, []]) {
    const errors = validateMachine({ ...minimal(), transitions: [bad, { name: "ir", from: ["a"], to: "zz" }] });
    assert.deepEqual(errors.map((e) => e.code), ["invalid-shape", "to-not-in-states"], JSON.stringify(bad));
    assert.equal(errors[0].message, `cada transición debe ser un objeto JSON, llegó ${JSON.stringify(bad)}`);
  }
});

test("una condición del guard que no es un objeto JSON da invalid-shape y las demás se siguen validando", () => {
  for (const bad of [null, 7, "c", false, []]) {
    const errors = validateMachine(minimal({ guard: [bad, { field: "x", op: "zz" }] }));
    assert.deepEqual(errors.map((e) => e.code), ["invalid-shape", "unknown-guard-op"], JSON.stringify(bad));
    assert.equal(errors[0].message, `transición "t": cada condición del guard debe ser un objeto JSON, llegó ${JSON.stringify(bad)}`);
  }
});

// Lista anidada `levels` veces alrededor de un 1: nest(1) = [1].
const nest = (levels) => {
  let value = 1;
  for (let i = 0; i < levels; i++) value = [value];
  return value;
};

test("tope de profundidad: MAX_DEPTH niveles se validan normal, uno más da invalid-shape", () => {
  assert.equal(MAX_DEPTH, 128);
  const tooDeep = [{ code: "invalid-shape", message: "la máquina anida más de 128 niveles" }];
  // La máquina es el nivel 1 y `states` el 2: nest(n) dentro de states llega al nivel n + 1.
  assert.deepEqual(validateMachine({ ...minimal(), extra: nest(MAX_DEPTH - 1) }), []);
  assert.deepEqual(validateMachine({ ...minimal(), extra: nest(MAX_DEPTH) }), tooDeep);
  assert.deepEqual(validateMachine({ ...minimal(), states: nest(MAX_DEPTH) }), tooDeep);
  assert.deepEqual(validateMachine(minimal({ guard: [{ field: "x", op: "eq", value: nest(MAX_DEPTH) }] })), tooDeep);
});

test("30 000 niveles de anidación no revientan la pila: invalid-shape", () => {
  assert.deepEqual(validateMachine({ ...minimal(), states: nest(30000) }), [{ code: "invalid-shape", message: "la máquina anida más de 128 niveles" }]);
});

test("una referencia circular no cuelga el validador: invalid-shape", () => {
  const machine = minimal();
  machine.self = machine;
  assert.deepEqual(validateMachine(machine).map((e) => e.code), ["invalid-shape"]);
});
```

**Paso 2 (rojo).** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 1 --rojo 'npm --prefix schemas/typespec run test:statemachine'`
Esperado: salida 1, `not ok … test/machine.test.js` (el import de `MAX_DEPTH` no existe todavía).

**Paso 3 (código).** `schemas/typespec/statemachine/src/machine.js` queda exactamente así (respecto del actual: se agregan `isObject`, `MAX_DEPTH`, `exceedsDepth`, las dos comprobaciones al inicio de `validateMachine` y un `if (!isObject(…))` al inicio de cada uno de los dos bucles):

```js
// Reglas del formato hefesto.statemachine/v1 (spec 2026-11-26-cierres-aceleracion-design.md).
// Funciones puras: no leen archivos ni evalúan nada como código.

export const FORMAT = "hefesto.statemachine/v1";
export const GUARD_OPS = Object.freeze(["eq", "ne", "gt", "gte", "lt", "lte", "in", "present"]);
const TRANSITION_NAME = /^[a-z][a-z0-9_]*$/;
export const MACHINE_NAME = /^[A-Z][A-Za-z0-9]*$/;

const isText = (v) => typeof v === "string" && v.length > 0;
// Escalar JSON: texto, número, booleano o null. Nunca objeto ni lista.
const isScalar = (v) => v === null || ["string", "number", "boolean"].includes(typeof v);
// Objeto JSON: ni null, ni lista, ni escalar.
const isObject = (v) => v !== null && typeof v === "object" && !Array.isArray(v);

// Una máquina válida usa 6 niveles (máquina > transitions > transición > guard > condición > value de "in").
export const MAX_DEPTH = 128;

// ¿`value` anida objetos o listas más allá de `max` niveles? Recorre con pila propia: no agota la del motor.
function exceedsDepth(value, max) {
  const pending = [[value, 1]];
  while (pending.length > 0) {
    const [node, depth] = pending.pop();
    if (node === null || typeof node !== "object") continue;
    if (depth > max) return true;
    for (const child of Array.isArray(node) ? node : Object.values(node)) pending.push([child, depth + 1]);
  }
  return false;
}

/** Devuelve una copia con los campos opcionales de cada transición rellenados con su valor por defecto. */
export function normalizeMachine(machine) {
  return {
    format: machine.format,
    machine: machine.machine,
    field: machine.field,
    initial: machine.initial,
    states: [...machine.states],
    final: [...machine.final],
    transitions: machine.transitions.map((t) => ({
      name: t.name,
      from: [...t.from],
      to: t.to,
      guard: (t.guard ?? []).map((c) => ({ ...c })),
      allowedRoles: [...(t.allowedRoles ?? [])],
      requiresStepUpMfa: t.requiresStepUpMfa ?? false,
      auditReasonRequired: t.auditReasonRequired ?? false,
      emitEvent: t.emitEvent ?? null,
    })),
  };
}

/**
 * Comprueba las reglas del formato (Enmienda 1 incluida). Devuelve [] si la máquina es válida;
 * si no, una lista de { code, message } en el orden en que se detectan. Primero la forma
 * (listas JSON, booleanos, null solo en emitEvent, textos no vacíos); si la forma falla en
 * listas no se recorre lo que no es lista. Nunca lanza: una máquina, transición o condición que
 * no es un objeto JSON, o una anidación de más de MAX_DEPTH niveles, da "invalid-shape".
 */
export function validateMachine(machine) {
  const errors = [];
  const add = (code, message) => errors.push({ code, message });
  const list = (value, where) => {
    if (Array.isArray(value)) return true;
    add("invalid-shape", `${where} debe ser una lista JSON, llegó ${JSON.stringify(value)}`);
    return false;
  };
  const text = (value, where) => {
    if (!isText(value)) add("empty-text", `${where} debe ser un texto no vacío, llegó ${JSON.stringify(value)}`);
  };

  if (!isObject(machine)) {
    add("invalid-shape", "la máquina debe ser un objeto JSON");
    return errors;
  }
  if (exceedsDepth(machine, MAX_DEPTH)) {
    add("invalid-shape", `la máquina anida más de ${MAX_DEPTH} niveles`);
    return errors;
  }
  if (machine.format !== FORMAT) {
    add("unsupported-format", `format debe ser "${FORMAT}", llegó ${JSON.stringify(machine.format)}`);
  }
  if (typeof machine.machine !== "string" || !MACHINE_NAME.test(machine.machine)) {
    add("invalid-machine-name", `machine ${JSON.stringify(machine.machine)} debe cumplir ^[A-Z][A-Za-z0-9]*$`);
  }
  text(machine.field, "field");
  text(machine.initial, "initial");
  const states = new Set();
  if (list(machine.states, "states")) {
    for (const s of machine.states) {
      text(s, "cada estado");
      if (states.has(s)) add("duplicate-state", `estado duplicado: "${s}"`);
      states.add(s);
    }
  }
  if (isText(machine.initial) && !states.has(machine.initial)) {
    add("initial-not-in-states", `initial "${machine.initial}" no está en states`);
  }
  const finals = new Set();
  if (list(machine.final, "final")) {
    for (const f of machine.final) {
      finals.add(f);
      if (!states.has(f)) add("final-not-in-states", `final "${f}" no está en states`);
    }
  }
  if (!list(machine.transitions, "transitions")) return errors;
  const names = new Set();
  for (const t of machine.transitions) {
    if (!isObject(t)) {
      add("invalid-shape", `cada transición debe ser un objeto JSON, llegó ${JSON.stringify(t)}`);
      continue;
    }
    const where = `transición "${t.name}"`;
    if (!TRANSITION_NAME.test(t.name)) {
      add("invalid-transition-name", `nombre de transición inválido: "${t.name}" (^[a-z][a-z0-9_]*$)`);
    }
    if (names.has(t.name)) add("duplicate-transition-name", `transición duplicada: "${t.name}"`);
    names.add(t.name);
    for (const key of ["guard", "allowedRoles", "requiresStepUpMfa", "auditReasonRequired"]) {
      if (key in t && t[key] === null) add("invalid-shape", `${where}: ${key} presente con null (solo emitEvent admite null)`);
    }
    for (const key of ["requiresStepUpMfa", "auditReasonRequired"]) {
      if (t[key] !== undefined && t[key] !== null && typeof t[key] !== "boolean") {
        add("invalid-shape", `${where}: ${key} debe ser booleano, llegó ${JSON.stringify(t[key])}`);
      }
    }
    if (list(t.from, `${where}: from`)) {
      for (const f of t.from) {
        text(f, `${where}: cada from`);
        if (isText(f) && !states.has(f)) add("from-not-in-states", `${where}: from "${f}" no está en states`);
        if (finals.has(f)) add("from-contains-final", `${where}: from "${f}" es un estado final`);
      }
    }
    text(t.to, `${where}: to`);
    if (isText(t.to) && !states.has(t.to)) add("to-not-in-states", `${where}: to "${t.to}" no está en states`);
    if (t.allowedRoles !== undefined && t.allowedRoles !== null && list(t.allowedRoles, `${where}: allowedRoles`)) {
      for (const r of t.allowedRoles) text(r, `${where}: cada rol`);
    }
    if (t.guard === undefined || t.guard === null || !list(t.guard, `${where}: guard`)) continue;
    for (const c of t.guard) {
      if (!isObject(c)) {
        add("invalid-shape", `${where}: cada condición del guard debe ser un objeto JSON, llegó ${JSON.stringify(c)}`);
        continue;
      }
      text(c.field, `${where}: field de la condición`);
      if (!GUARD_OPS.includes(c.op)) {
        add("unknown-guard-op", `${where}: op desconocido ${JSON.stringify(c.op)}`);
      } else if (c.op === "in" && !Array.isArray(c.value)) {
        add("in-requires-list", `${where}: la condición "in" sobre "${c.field}" exige value lista`);
      } else if (c.op === "in" ? !c.value.every(isScalar) : c.value !== undefined && !isScalar(c.value)) {
        add("guard-value-not-scalar", `${where}: value de "${c.op}" sobre "${c.field}" debe ser escalar (en "in", lista de escalares)`);
      }
    }
  }
  return errors;
}
```

**Paso 4 (verde).** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 1 'npm --prefix schemas/typespec run test:statemachine'`
Esperado: `# tests 47`, `# pass 47`, `# fail 0`, salida 0.

Criterios de aceptación:
- `validateMachine` no lanza con `null`, `transitions: [null]`, `transitions: [7]`, `guard: [null]`, 30 000 niveles de anidación ni una referencia circular.
- Los 25 fixtures inválidos siguen dando exactamente su código y `remate_cierre` sigue válido; los tests del decorador (`test/decorator.test.js`) siguen en verde sin tocarlos.
- No se cambian fixtures ni `statemachine/src/index.js`.

Commit: `git commit --only -m "statemachine: validateMachine devuelve invalid-shape en vez de lanzar con elementos que no son objeto o anidación excesiva" -- schemas/typespec/test/machine.test.js schemas/typespec/statemachine/src/machine.js`

## Tarea 2 — Registrar `hefesto-context` en `.gemini/config.json` y vigilarlo con Pest

Archivos: `tests/Feature/HerramientasDelProyectoTest.php`, `.gemini/config.json`.

**Paso 1 (test primero).** En `tests/Feature/HerramientasDelProyectoTest.php` reemplaza el bloque completo `it('ninguna herramienta lleva credenciales escritas en el repositorio', …);` (líneas 40-90) por lo siguiente: el test de credenciales pasa a correr sobre los dos archivos y se agrega uno nuevo. El resto del archivo no cambia.

```php
it('ninguna herramienta lleva credenciales escritas en el repositorio', function (string $archivo) {
    // Un .mcp.json se versiona y se publica con el proyecto. Una clave acá no
    // se filtra «si algo sale mal»: se filtra siempre, a todo el que clone.
    // Lo mismo vale para .gemini/config.json, que declara los MCP para Gemini.
    //
    // Lo que se prohíbe es el VALOR, no la palabra: buscar «token» como
    // subcadena marcaba «GITHUB_PERSONAL_ACCESS_TOKEN», que es precisamente el
    // nombre de la variable de entorno con la que se hace bien. Un test que
    // grita ante la forma correcta termina desactivado, y con él la vigilancia.
    // Así que se recorren los valores y se exige que cada dato sensible sea una
    // referencia sin resolver —«${VARIABLE}»— y no la credencial en claro.
    $config = json_decode((string) file_get_contents(base_path($archivo)), true);

    expect($config)->toBeArray("{$archivo} no es JSON válido");

    $sospechosos = ['api_key', 'apikey', 'token', 'secret', 'password', 'authorization'];

    $recorrer = function (array $nodo, string $ruta) use (&$recorrer, $sospechosos, $archivo): void {
        foreach ($nodo as $clave => $valor) {
            $donde = $ruta === '' ? (string) $clave : "{$ruta}.{$clave}";

            if (is_array($valor)) {
                $recorrer($valor, $donde);

                continue;
            }

            if (! is_string($valor)) {
                continue;
            }

            $claveEsSensible = (bool) preg_match(
                '/'.implode('|', array_map('preg_quote', $sospechosos)).'/i',
                (string) $clave
            );

            if ($claveEsSensible) {
                expect($valor)->toMatch('/^\$\{[A-Z0-9_]+\}$/', <<<TXT
                    «{$donde}» trae un valor literal en {$archivo}. Las credenciales
                    van por entorno: el valor debe ser una referencia «\${VARIABLE}».
                    TXT);
            }

            // Y una credencial puede colarse en un valor cuya clave no delata nada
            // —un «--header=Bearer eyJ…» dentro de args—, así que también se mira
            // la pinta del propio valor.
            expect($valor)->not->toMatch('/\b(Bearer\s+\S|sk-[A-Za-z0-9]|gh[pousr]_[A-Za-z0-9])/i', <<<TXT
                «{$donde}» parece contener una credencial en claro dentro de {$archivo}.
                TXT);
        }
    };

    $recorrer($config, '');
})->with(['.mcp.json', '.gemini/config.json']);

it('gemini y claude declaran el mismo servidor hefesto-context, sin entorno ni credenciales', function () {
    // El mapa del scaffold tiene que estar disponible igual para cualquier
    // agente. Si cada archivo apunta a un script distinto, uno de los dos
    // trabaja con un servidor que nadie prueba.
    $leer = fn (string $archivo): array => json_decode((string) file_get_contents(base_path($archivo)), true, 512, JSON_THROW_ON_ERROR);
    $orden = fn (?array $servidor): ?array => $servidor === null ? null : [
        'command' => $servidor['command'] ?? null,
        'args' => $servidor['args'] ?? null,
    ];

    $claude = $leer('.mcp.json')['mcpServers']['hefesto-context'] ?? null;
    $gemini = $leer('.gemini/config.json')['mcpServers']['hefesto-context'] ?? null;

    expect($claude)->not->toBeNull('Falta «hefesto-context» en .mcp.json')
        ->and($gemini)->not->toBeNull('Falta «hefesto-context» en .gemini/config.json')
        ->and($orden($gemini))->toBe($orden($claude))
        ->and($orden($gemini))->toBe(['command' => 'node', 'args' => ['tools/mcp-hefesto-context/index.mjs']])
        // Sin dependencias y sin secretos: no necesita ni admite variables de entorno.
        ->and($claude['env'] ?? [])->toBe([])
        ->and($gemini['env'] ?? [])->toBe([])
        ->and(is_file(base_path('tools/mcp-hefesto-context/index.mjs')))->toBeTrue('El script del servidor no existe');
});
```

**Paso 2 (rojo).** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 2 --rojo 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HerramientasDelProyectoTest.php'`
Esperado: código de salida 1, `1 failed`, con `Falta «hefesto-context» en .gemini/config.json`.

**Paso 3 (código).** `.gemini/config.json` queda exactamente así:

```json
{
  "mcpServers": {
    "laravel-server": { "command": "php", "args": ["artisan", "boost:mcp"] },
    "hefesto-context": { "command": "node", "args": ["tools/mcp-hefesto-context/index.mjs"] }
  }
}
```

**Paso 4 (verde).**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 2 'php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HerramientasDelProyectoTest.php && ./vendor/bin/pint --test tests/Feature/HerramientasDelProyectoTest.php'`
Esperado: salida 0, ningún `FAIL`, 6 tests (salen como advertencias «!», igual que antes del cambio) y `{"tool":"pint","result":"passed"}`.

Criterios de aceptación:
- `.gemini/config.json` y `.mcp.json` declaran `hefesto-context` con el mismo `command` y `args`; ninguno trae `env` con valores.
- El test de credenciales corre dos veces (dataset `.mcp.json` y `.gemini/config.json`).
- `.mcp.json` no se modifica.

Commit: `git commit --only -m "mcp: registra hefesto-context para Gemini y vigila que coincida con .mcp.json" -- tests/Feature/HerramientasDelProyectoTest.php .gemini/config.json`

## Tarea 3 — Módulo `lib/statemachine-check.mjs` (valida la máquina con `validateMachine`)

Archivos: `tools/mcp-hefesto-context/test/statemachine-check.test.mjs` (nuevo), `tools/mcp-hefesto-context/lib/statemachine-check.mjs` (nuevo), `.github/workflows/contratos-node.yml`, `tests/Generador/CiDelNucleoTest.php`.

Contrato de `statemachineCheck(machineText, { root })` (async):
- `machineText` no es string → `ToolError('invalid_arguments')`.
- Más de 65 536 bytes UTF-8 → `ToolError('machine_too_large')`.
- No existe `<root>/schemas/typespec/statemachine/src/machine.js` → `ToolError('validator_missing')`.
- No es JSON → `ToolError('invalid_json')`. Un JSON que no es un objeto (null, lista, escalar) NO es `ToolError`: lo juzga `validateMachine` (Tarea 1) y sale como `ok:false` con `invalid-shape`.
- Si no: `{ ok: boolean, errors: [{ code, message }], omitted: number }` con los errores de `validateMachine` tal cual (mismos códigos con guion, p. ej. `initial-not-in-states`), máximo 50, cada mensaje cortado a 300 caracteres + `…`. Una máquina inválida NO es `ToolError`: es `ok:false`.
- Sin `try/catch` alrededor de `validateMachine`: desde la Tarea 1 no lanza. Si algo inesperado lanzara, `callTool` (`index.mjs:101-105`) ya lo convierte en `internal`.
- El validador se carga con `import()` dinámico desde `root` (no `import` estático: si un proyecto no lo trae, el servidor entero no debe dejar de arrancar). No copies ninguna regla de `machine.js`.

**Paso 1 (test primero).** Crea `tools/mcp-hefesto-context/test/statemachine-check.test.mjs` con este contenido exacto:

```js
import assert from 'node:assert/strict';
import { mkdtempSync, readFileSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { test } from 'node:test';
import { ROOT } from '../index.mjs';
import { MAX_ERROR_MESSAGE_CHARS, MAX_MACHINE_BYTES, MAX_MACHINE_ERRORS, statemachineCheck, VALIDATOR_PATH } from '../lib/statemachine-check.mjs';

const FIXTURES = join(ROOT, 'schemas/statemachine/fixtures');
const fixtureText = (name) => readFileSync(join(FIXTURES, name), 'utf8');
const check = (value) => statemachineCheck(typeof value === 'string' ? value : JSON.stringify(value), { root: ROOT });
const rejectsWith = (promise, code) => assert.rejects(promise, (e) => e.code === code, code);

// Mismo mapa que schemas/typespec/test/machine.test.js: el código de validateMachine por fixture.
const EXPECTED_CODE = {
  initial_fuera_de_states: 'initial-not-in-states',
  to_fuera_de_states: 'to-not-in-states',
  from_fuera_de_states: 'from-not-in-states',
  from_contiene_final: 'from-contains-final',
  nombre_duplicado: 'duplicate-transition-name',
  nombre_invalido: 'invalid-transition-name',
  states_duplicados: 'duplicate-state',
  final_fuera_de_states: 'final-not-in-states',
  formato_desconocido: 'unsupported-format',
  op_desconocido: 'unknown-guard-op',
  in_sin_lista: 'in-requires-list',
  guard_objeto: 'invalid-shape',
  guard_null: 'invalid-shape',
  allowed_roles_null: 'invalid-shape',
  step_up_null: 'invalid-shape',
  transitions_objeto: 'invalid-shape',
  from_objeto: 'invalid-shape',
  in_valor_objeto: 'in-requires-list',
  in_elemento_objeto: 'guard-value-not-scalar',
  eq_valor_objeto: 'guard-value-not-scalar',
  eq_valor_lista: 'guard-value-not-scalar',
  machine_nombre_snake: 'invalid-machine-name',
  state_vacio: 'empty-text',
  rol_vacio: 'empty-text',
  field_vacio: 'empty-text',
};

const minimal = (extra = {}) => ({
  format: 'hefesto.statemachine/v1', machine: 'M', field: 'estado', initial: 'a', states: ['a', 'b'], final: ['b'],
  transitions: [{ name: 't', from: ['a'], to: 'b' }],
  ...extra,
});

test('constantes: 64 KiB de entrada, 50 errores, 300 caracteres por mensaje y la ruta del validador', () => {
  assert.equal(MAX_MACHINE_BYTES, 65536);
  assert.equal(MAX_MACHINE_ERRORS, 50);
  assert.equal(MAX_ERROR_MESSAGE_CHARS, 300);
  assert.equal(VALIDATOR_PATH, 'schemas/typespec/statemachine/src/machine.js');
});

test('la máquina válida remate_cierre responde ok sin errores', async () => {
  assert.deepEqual(await check(fixtureText('remate_cierre.machine.json')), { ok: true, errors: [], omitted: 0 });
});

test('las 25 máquinas inválidas del fixture responden ok:false con su código', async () => {
  const cases = JSON.parse(fixtureText('invalid-machines.json'));
  assert.equal(cases.length, 25);
  assert.deepEqual(cases.map((c) => c.name).sort(), Object.keys(EXPECTED_CODE).sort());
  for (const { name, machine } of cases) {
    const res = await check(machine);
    assert.equal(res.ok, false, name);
    assert.equal(res.omitted, 0, name);
    assert.deepEqual(res.errors.map((e) => e.code), [EXPECTED_CODE[name]], name);
    assert.ok(res.errors[0].message.length > 0, name);
    assert.deepEqual(Object.keys(res.errors[0]), ['code', 'message'], name);
  }
});

test('`machine` que no es texto o que no es JSON se rechaza con código estable', async () => {
  await rejectsWith(statemachineCheck({ format: 'x' }, { root: ROOT }), 'invalid_arguments');
  await rejectsWith(statemachineCheck(undefined, { root: ROOT }), 'invalid_arguments');
  await rejectsWith(check('{no es json'), 'invalid_json');
  await rejectsWith(check(''), 'invalid_json');
});

test('un JSON que no es un objeto responde ok:false con invalid-shape (lo decide validateMachine)', async () => {
  for (const text of ['null', '[]', '"texto"', '7', 'true']) {
    assert.deepEqual(await check(text), { ok: false, errors: [{ code: 'invalid-shape', message: 'la máquina debe ser un objeto JSON' }], omitted: 0 }, text);
  }
});

test('tope de 64 KiB medido en bytes UTF-8: justo en el tope pasa, un byte más no', async () => {
  const base = JSON.stringify(minimal());
  const atLimit = base + ' '.repeat(MAX_MACHINE_BYTES - Buffer.byteLength(base));
  assert.equal(Buffer.byteLength(atLimit), MAX_MACHINE_BYTES);
  assert.deepEqual(await check(atLimit), { ok: true, errors: [], omitted: 0 });
  await rejectsWith(check(`${atLimit} `), 'machine_too_large');
  await rejectsWith(check('ñ'.repeat(MAX_MACHINE_BYTES / 2 + 1)), 'machine_too_large');
});

test('una transición o condición que no es objeto da invalid-shape, no un error interno', async () => {
  const codes = async (machine) => (await check(machine)).errors.map((e) => e.code);
  assert.deepEqual(await codes(minimal({ transitions: [null] })), ['invalid-shape']);
  assert.deepEqual(await codes(minimal({ transitions: [7] })), ['invalid-shape']);
  assert.deepEqual(await codes(minimal({ transitions: [{ name: 't', from: ['a'], to: 'b', guard: [null] }] })), ['invalid-shape']);
});

test('un JSON anidado en exceso nunca da error interno', async () => {
  assert.deepEqual(await check(`{"states":${'['.repeat(200)}${']'.repeat(200)}}`), { ok: false, errors: [{ code: 'invalid-shape', message: 'la máquina anida más de 128 niveles' }], omitted: 0 });
  // Con 30 000 niveles, según la versión de Node revienta JSON.parse (invalid_json) o lo corta el validador (invalid-shape).
  const deep = `{"states":${'['.repeat(30000)}${']'.repeat(30000)}}`;
  assert.ok(Buffer.byteLength(deep) <= MAX_MACHINE_BYTES);
  const deepResult = await check(deep).catch((e) => e.code);
  assert.ok(deepResult === 'invalid_json' || deepResult.errors?.[0]?.code === 'invalid-shape', JSON.stringify(deepResult));
});

test('más de 50 errores: devuelve los primeros 50 y cuenta el resto en omitted', async () => {
  const transitions = Array.from({ length: 60 }, (_, i) => ({ name: `t${i}`, from: ['a'], to: 'zz' }));
  const res = await check(minimal({ transitions }));
  assert.equal(res.ok, false);
  assert.equal(res.errors.length, 50);
  assert.equal(res.omitted, 10);
  assert.ok(res.errors.every((e) => e.code === 'to-not-in-states'));
});

test('un mensaje que cita un valor enorme se corta a 300 caracteres más «…»', async () => {
  const res = await check(minimal({ format: 'x'.repeat(5000) }));
  assert.deepEqual(res.errors.map((e) => e.code), ['unsupported-format']);
  assert.equal(res.errors[0].message.length, MAX_ERROR_MESSAGE_CHARS + 1);
  assert.ok(res.errors[0].message.endsWith('…'));
  assert.ok(Buffer.byteLength(JSON.stringify(res)) < 1000);
});

test('en un proyecto sin el validador responde validator_missing', async () => {
  const empty = mkdtempSync(join(tmpdir(), 'hefesto-sm-'));
  try {
    await rejectsWith(statemachineCheck(JSON.stringify(minimal()), { root: empty }), 'validator_missing');
  } finally {
    rmSync(empty, { recursive: true, force: true });
  }
});
```

**Paso 2.** En `.github/workflows/contratos-node.yml`, en el paso «Tests del servidor MCP hefesto-context», agrega ` test/statemachine-check.test.mjs` al final de la línea `run: node --test …` (queda después de `test/schema-map.test.mjs`; orden alfabético). En `tests/Generador/CiDelNucleoTest.php:346` cambia `toHaveCount(8)` por `toHaveCount(9)`.

**Paso 3 (rojo).** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 3 --rojo '(cd tools/mcp-hefesto-context && node --test test/statemachine-check.test.mjs)'`
Esperado: salida 1 (`Cannot find module … lib/statemachine-check.mjs`).

**Paso 4 (código).** Crea `tools/mcp-hefesto-context/lib/statemachine-check.mjs` con este contenido exacto:

```js
import { existsSync } from 'node:fs';
import { join } from 'node:path';
import { pathToFileURL } from 'node:url';
import { ToolError } from './errors.mjs';

export const MAX_MACHINE_BYTES = 65536;
export const MAX_MACHINE_ERRORS = 50;
export const MAX_ERROR_MESSAGE_CHARS = 300;
// Única fuente de las reglas del formato en JS: el validador del decorador @statemachine. Aquí no se copia ninguna.
export const VALIDATOR_PATH = 'schemas/typespec/statemachine/src/machine.js';

// Valida el TEXTO JSON de una máquina hefesto.statemachine/v1. No evalúa transiciones: el contrato de
// evaluación vive en core-rs/crates/hefesto-statemachine (Rust) y packages/hefesto-php (PHP), y el paquete
// @hefesto/core-wasm se construye sin la feature `statemachine`, así que no hay evaluador cargable desde Node
// sin compilar. Escribir uno en JS sería una tercera copia del contrato.
export async function statemachineCheck(machineText, { root } = {}) {
  if (typeof machineText !== 'string') throw new ToolError('invalid_arguments', '`machine` debe ser un string con el JSON de la máquina.');
  if (Buffer.byteLength(machineText, 'utf8') > MAX_MACHINE_BYTES) {
    throw new ToolError('machine_too_large', `\`machine\` supera ${MAX_MACHINE_BYTES} bytes.`);
  }
  const validatorFile = join(root, VALIDATOR_PATH);
  if (!existsSync(validatorFile)) {
    throw new ToolError('validator_missing', `Falta ${VALIDATOR_PATH}: este proyecto no trae el validador de máquinas de estado.`);
  }
  let machine;
  try {
    machine = JSON.parse(machineText);
  } catch {
    throw new ToolError('invalid_json', '`machine` no es JSON válido.');
  }
  // La forma (objeto JSON, transiciones y condiciones que son objetos, profundidad) la juzga validateMachine.
  const { validateMachine } = await import(pathToFileURL(validatorFile).href);
  const found = validateMachine(machine);
  const errors = found.slice(0, MAX_MACHINE_ERRORS).map(({ code, message }) => ({
    code,
    message: message.length > MAX_ERROR_MESSAGE_CHARS ? `${message.slice(0, MAX_ERROR_MESSAGE_CHARS)}…` : message,
  }));
  return { ok: found.length === 0, errors, omitted: found.length - errors.length };
}
```

**Paso 5 (verde).**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 3 '(cd tools/mcp-hefesto-context && node --test test/statemachine-check.test.mjs) && php -d memory_limit=1G ./vendor/bin/pest tests/Generador/CiDelNucleoTest.php --filter=contratos-node && ./vendor/bin/pint --test tests/Generador/CiDelNucleoTest.php'`
Esperado: `# tests 11`, `# pass 11`, `# fail 0`; Pest sin `FAIL` y salida 0; pint `passed`.

Criterios de aceptación:
- La máquina `remate_cierre.machine.json` da `{ ok: true, errors: [], omitted: 0 }`; las 25 de `invalid-machines.json` dan `ok:false` con exactamente su código.
- `lib/statemachine-check.mjs` no contiene reglas del formato (ni regex de nombres, ni lista de operadores, ni comprobaciones de forma) ni `try/catch` alrededor de `validateMachine`: solo lo llama.
- El workflow nombra los 9 archivos de test y `CiDelNucleoTest` lo confirma.

Commit: `git commit --only -m "mcp: valida máquinas hefesto.statemachine/v1 reutilizando validateMachine" -- tools/mcp-hefesto-context/test/statemachine-check.test.mjs tools/mcp-hefesto-context/lib/statemachine-check.mjs .github/workflows/contratos-node.yml tests/Generador/CiDelNucleoTest.php`

## Tarea 4 — Exponer `hefesto_statemachine_check` en el servidor y documentarla

Archivos: `tools/mcp-hefesto-context/test/protocol.test.mjs`, `tools/mcp-hefesto-context/test/diagnostics.test.mjs`, `tools/mcp-hefesto-context/index.mjs`, `CLAUDE.md`.

**Paso 1 (tests primero).**

a) `test/diagnostics.test.mjs:103` y `:108`: renombra el test a `'tools/list expone exactamente las cinco herramientas y .mcp.json registra hefesto-context'` y cambia la lista esperada a
`['hefesto_catalog', 'hefesto_check_tsp', 'hefesto_diagnostics', 'hefesto_schema_map', 'hefesto_statemachine_check']`.

b) `test/protocol.test.mjs`, cabecera: reemplaza las líneas 3-4 (los dos `import` de `../index.mjs` y `./helpers.mjs`) por:

```js
import { readFileSync } from 'node:fs';
import { join } from 'node:path';
import { assertKnownArgs, handleLine, handleMessage, ROOT, SUPPORTED_PROTOCOL_VERSIONS, toolDefinitions } from '../index.mjs';
import { callTool, INIT_PARAMS, startServer } from './helpers.mjs';
```

c) `test/protocol.test.mjs:74-80`: renombra el test a `'un argumento extra se rechaza en las cinco herramientas antes de ejecutar nada'` y agrega al final de `cases` la fila `['hefesto_statemachine_check', { machine: '{}', x: 1 }],`.

d) Agrega al final de `test/protocol.test.mjs` este bloque exacto:

```js
const MACHINE_FIXTURE = readFileSync(join(ROOT, 'schemas/statemachine/fixtures/remate_cierre.machine.json'), 'utf8');

test('hefesto_statemachine_check se declara con `machine` como único argumento y avisa que no evalúa transiciones', () => {
  const tool = toolDefinitions().find((t) => t.name === 'hefesto_statemachine_check');
  assert.ok(tool, 'falta hefesto_statemachine_check en tools/list');
  assert.deepEqual(tool.inputSchema, {
    type: 'object',
    properties: { machine: { type: 'string', maxLength: 65536, description: 'Texto JSON de la máquina (.machine.json completo)' } },
    required: ['machine'],
    additionalProperties: false,
  });
  assert.match(tool.description, /no evalúa transiciones/);
});

test('hefesto_statemachine_check por stdio: válida, inválida, demasiado grande y JSON roto', async () => {
  const valid = await callTool(server, 'sm1', 'hefesto_statemachine_check', { machine: MACHINE_FIXTURE });
  assert.equal(valid.isError, false);
  assert.equal(valid.text, '{"ok":true,"errors":[],"omitted":0}');

  const broken = JSON.parse(MACHINE_FIXTURE);
  broken.initial = 'no_existe';
  const invalid = await callTool(server, 'sm2', 'hefesto_statemachine_check', { machine: JSON.stringify(broken) });
  assert.equal(invalid.isError, false);
  assert.deepEqual(invalid.data, { ok: false, errors: [{ code: 'initial-not-in-states', message: 'initial "no_existe" no está en states' }], omitted: 0 });

  const big = await callTool(server, 'sm3', 'hefesto_statemachine_check', { machine: ' '.repeat(65537) });
  assert.equal(big.isError, true);
  assert.deepEqual(big.data, { error: 'machine_too_large', message: '`machine` supera 65536 bytes.' });

  const notJson = await callTool(server, 'sm4', 'hefesto_statemachine_check', { machine: '{' });
  assert.deepEqual(notJson.data, { error: 'invalid_json', message: '`machine` no es JSON válido.' });

  const missing = await callTool(server, 'sm5', 'hefesto_statemachine_check', {});
  assert.deepEqual(missing.data, { error: 'invalid_arguments', message: '`machine` debe ser un string con el JSON de la máquina.' });
});

test('hefesto_statemachine_check rechaza state/action/payload/context: no evalúa transiciones', async () => {
  const res = await callTool(server, 'sm6', 'hefesto_statemachine_check', { machine: MACHINE_FIXTURE, state: 'borrador', action: 'publicar', payload: '{}', context: '{}' });
  assert.equal(res.isError, true);
  assert.deepEqual(res.data, { error: 'invalid_arguments', message: 'Argumentos no admitidos: state, action, payload, context' });
});

test('la respuesta de hefesto_statemachine_check pasa por el tope de 20 000 bytes aun con 60 errores de mensaje largo', async () => {
  const machine = JSON.parse(MACHINE_FIXTURE);
  machine.transitions = Array.from({ length: 60 }, (_, i) => ({ name: `t${i}`, from: ['borrador'], to: `${'z'.repeat(900)}${i}` }));
  const res = await callTool(server, 'sm7', 'hefesto_statemachine_check', { machine: JSON.stringify(machine) });
  assert.equal(res.isError, false);
  assert.ok(Buffer.byteLength(res.text, 'utf8') <= 20000, String(Buffer.byteLength(res.text, 'utf8')));
  assert.equal(res.data.ok, false);
  assert.equal(res.data.errors.length + res.data.omitted, 60);
});
```

**Paso 2 (rojo).** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 4 --rojo '(cd tools/mcp-hefesto-context && node --test test/diagnostics.test.mjs test/protocol.test.mjs)'`
Esperado: salida 1, `# fail 6`.

**Paso 3 (código).** En `tools/mcp-hefesto-context/index.mjs`:

a) Después de `import { schemaMap } from './lib/schema-map.mjs';` agrega:
`import { MAX_MACHINE_BYTES, statemachineCheck } from './lib/statemachine-check.mjs';`

b) En `TOOLS`, después de la entrada `hefesto_diagnostics` (antes del `];` de la línea 73), agrega esta entrada exacta:

```js
  {
    name: 'hefesto_statemachine_check',
    description:
      'Valida el JSON de una máquina hefesto.statemachine/v1 (máx. 64 KiB) con el validador del decorador @statemachine ' +
      'y devuelve {ok, errors:[{code, message}], omitted} (hasta 50 errores). Solo valida la máquina: no evalúa transiciones ' +
      '(state/action/payload/context no se admiten), porque el evaluador del contrato es Rust/PHP y no hay build Wasm con él.',
    inputSchema: {
      type: 'object',
      properties: { machine: { type: 'string', maxLength: MAX_MACHINE_BYTES, description: 'Texto JSON de la máquina (.machine.json completo)' } },
      required: ['machine'],
      additionalProperties: false,
    },
    handler: (args) => statemachineCheck(args.machine, { root: ROOT }),
  },
```

No toques `TOOL_CONCURRENCY`, `assertKnownArgs`, `callTool` ni `SERVER_INFO`.

**Paso 4 (documentación, `CLAUDE.md`).**

a) Línea 256 (fila `**hefesto-context**` de la tabla de herramientas): en la segunda columna cambia
«validar un `.tsp` (`hefesto_check_tsp`) y fallos de lint/test (`hefesto_diagnostics`)» por
«validar un `.tsp` (`hefesto_check_tsp`), validar una máquina de estados (`hefesto_statemachine_check`) y fallos de lint/test (`hefesto_diagnostics`)»;
y al final de la tercera columna (después de «una vez») agrega: «. Gemini lo recibe por `.gemini/config.json` con la misma orden (lo vigila una prueba)».

b) En la tabla «hefesto-context: cuándo usar cada herramienta», inserta esta fila entre la de `hefesto_check_tsp` (línea 278) y la de `hefesto_diagnostics` (línea 279), en una sola línea:

```markdown
| `hefesto_statemachine_check` | Para validar el JSON de una máquina `hefesto.statemachine/v1` antes de escribirla en `schemas/statemachine` | `machine` es el texto JSON completo, hasta 64 KiB; devuelve `{ok, errors:[{code, message}], omitted}` con los códigos de `validateMachine` (`schemas/typespec/statemachine/src/machine.js`, el mismo validador del decorador `@statemachine`), hasta 50 errores y 300 caracteres por mensaje; una máquina inválida responde `ok:false`, no un error de herramienta. **No evalúa transiciones**: `state`, `action`, `payload` y `context` se rechazan con `invalid_arguments`, porque el evaluador del contrato es `hefesto-statemachine` (Rust) y `Hefesto\StateMachine\TransitionValidator` (PHP), y `@hefesto/core-wasm` se construye sin la feature `statemachine` (no hay `.wasm` que Node pueda cargar sin compilar). Para probar una transición: `cargo test -p hefesto-statemachine` en `core-rs/` |
```

**Paso 5 (verde).**
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini 4 '(cd tools/mcp-hefesto-context && node --test test/cap.test.mjs test/catalog.test.mjs test/check-tsp.test.mjs test/diagnostics.test.mjs test/fs-util.test.mjs test/limiter.test.mjs test/protocol.test.mjs test/schema-map.test.mjs test/statemachine-check.test.mjs) && test "$(grep -c hefesto_statemachine_check CLAUDE.md)" = 2'`
Esperado: `# tests 66`, `# pass 66`, `# fail 0`, salida 0.

Criterios de aceptación:
- `tools/list` devuelve cinco herramientas; el `inputSchema` de la nueva solo tiene `machine` (string, `maxLength` 65536, requerido, `additionalProperties:false`).
- Por stdio: máquina válida → `{"ok":true,"errors":[],"omitted":0}`; inválida → `ok:false` con código; `state`/`action`/`payload`/`context` → `invalid_arguments`; más de 64 KiB → `machine_too_large`.
- La respuesta nunca supera 20 000 bytes.
- `TOOL_CONCURRENCY` sigue siendo `{ hefesto_diagnostics: 1, hefesto_check_tsp: 2 }` (`test/limiter.test.mjs` sin cambios y en verde).
- `CLAUDE.md` nombra la herramienta en las dos tablas y explica por qué no evalúa transiciones.

Commit: `git commit --only -m "mcp: expone hefesto_statemachine_check y la documenta; solo valida la máquina porque no hay evaluador Wasm" -- tools/mcp-hefesto-context/test/protocol.test.mjs tools/mcp-hefesto-context/test/diagnostics.test.mjs tools/mcp-hefesto-context/index.mjs CLAUDE.md`

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini final '(cd tools/mcp-hefesto-context && node --test test/cap.test.mjs test/catalog.test.mjs test/check-tsp.test.mjs test/diagnostics.test.mjs test/fs-util.test.mjs test/limiter.test.mjs test/protocol.test.mjs test/schema-map.test.mjs test/statemachine-check.test.mjs) && npm --prefix schemas/typespec run test:statemachine && php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HerramientasDelProyectoTest.php tests/Generador/CiDelNucleoTest.php && ./vendor/bin/pint --test tests/Feature/HerramientasDelProyectoTest.php tests/Generador/CiDelNucleoTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-gemini final 'universal-pattern-detector --with-semgrep .'
```

Esperado: Node MCP `# tests 66 / # fail 0`; TypeSpec `# tests 47 / # fail 0`; Pest salida 0 sin `FAIL`; pint `passed`; los dos escáneres con salida 0 (salida 1 = hallazgo alto: se corrige antes de cerrar).
Además comprueba que `git status --short` no muestre cambios fuera de los archivos listados en las tareas, y que `git diff feature/cierres-aceleracion --stat -- schemas/statemachine/ schemas/typespec/statemachine/src/index.js .mcp.json .githooks/` salga vacío.

## Fuera de alcance

- Evaluar transiciones (`state`/`action`/`payload`/`context`) y los 24 casos de `conformance.json`: requiere un build Wasm con la feature `statemachine`, que hoy no existe ni se versiona. No escribir un evaluador en JS.
- Cambiar `build.sh`, `Cargo.toml` o el paquete `@hefesto/core-wasm` para incluir `statemachine`.
- Llevar las reglas nuevas de forma/profundidad a los validadores Rust y PHP o a los fixtures: este carril solo evita que el validador JS lance.
- Duda anotada, sin resolver acá: Gemini CLI podría leer los MCP de `.gemini/settings.json` y no de `.gemini/config.json`. Se registra en `config.json` porque es el archivo y la forma que ya usa el repo; verificarlo y migrar es otro carril.
- Cambiar `.mcp.json`, los fixtures, el spec, `TOOL_CONCURRENCY` o los filtros `paths` de `contratos-node.yml`.
- Renombrar `laravel-server` en `.gemini/config.json` o migrar ese archivo a otro nombre o formato.
- Publicar la rama, abrir PR o lanzar CI.

PLAN_LISTO
