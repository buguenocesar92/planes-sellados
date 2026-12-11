# Plan n8n-changedetection-r6: un workflow n8n, `vigilancia-con-error`, con su test, README y paso de CI

## Datos de cliente: no

Repo Hefesto-spa/hefesto-vigilancia-changedetection. Worktree `/home/cesar/ai-worktrees/n8n-changedetection` (en adelante
`$W`), rama `feature/n8n-workflows`, base de este plan = HEAD `a3da9c3` (= `origin/main` `30b1fe1` + el commit del plan
original). Reemplaza a `n8n-changedetection-r5`, que no convergió en 8 rondas. Decisión de César (10-dic): rN corto,
1 o 2 tareas, tests mínimos pero reales; todo lo demás a `## Fuera de alcance` con su slug siguiente.

## Diagnóstico (medido hoy en `$W`)

- `n8n/` no existe en la rama (`ls $W/n8n` → no existe). No hay ningún workflow ni test de n8n.
- API de changedetection.io fijada en el kit (`compose.yaml:4`, 0.60.9). Verificado por el arquitecto el 10-dic en el
  código del tag `0.60.9` (`gh api repos/dgtlmoon/changedetection.io/contents/changedetectionio/api/Watch.py?ref=0.60.9`,
  `:596-619`): `GET /api/v1/watch` con `@auth.check_token` (cabecera `x-api-key`) devuelve **un objeto** cuyas claves
  son los UUID de los watches y cuyo valor trae `last_changed`, `last_checked`, `last_error`, `link`, `open_link`,
  `page_title`, `tags`, `title`, `url`, `viewed`. `last_error` es `False` sin error y un texto con error. El parámetro
  `with_errors` de la doc de `master` **no existe** en 0.60.9: el filtro se hace en n8n.
- n8n entrega ese objeto como un solo ítem (`$json` = el objeto). Por eso hace falta pasar de «objeto por UUID» a una
  lista antes de separar ítems.
- `.github/workflows/ci.yml:15-19`: el job `validacion` arranca con `actions/checkout@v4` y no instala Node; ningún paso
  corre tests de n8n.
- Forma de referencia (solo forma JSON, no lógica): `/home/cesar/ai-worktrees/n8n-chatwoot-r6/n8n/workflows/sin-respuesta.json`
  (Schedule 1.2 → Set 3.4 `Config` → HTTP 4.2 con `genericCredentialType`/`httpHeaderAuth` → Split Out 1 → Filter 2.2 →
  Aggregate 1 → Send Email 2.1; `settings` con `saveData*: none`).

- gitleaks (crítica ronda 3): la CI fija gitleaks 8.18.4 (`ci.yml:29`). El arquitecto descargó ese mismo binario
  (release oficial `v8.18.4`, `gitleaks version` → `8.18.4`) y corrió `gitleaks detect --no-git --source <copia>/n8n
  --config .gitleaks.toml --no-banner --redact` sobre un `vigilancia-con-error.json` conforme a este plan (incluida la
  línea `"authentication": "genericCredentialType"`): **no leaks found**, exit 0. No hace falta tocar `.gitleaks.toml`
  ni la versión de la CI. La comprobación definitiva es el paso `Buscar secretos` de la CI en el PR (la mira el arquitecto
  antes de aprobar; el constructor no tiene Docker ni descarga binarios).
- Ensayo en seco del arquitecto (10-dic): el test literal de la Tarea 1 da 10/10 `ok` contra un JSON armado desde el
  Paso 3 y falla por `ENOENT` sin él.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es un JSON importable y su test.

## Reglas para el constructor

- `W=/home/cesar/ai-worktrees/n8n-changedetection` y `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`
  (definir las dos antes de cada comando). Todo con `env -C $W` o `git -C $W`; nunca `cd`.
- TDD: el test primero → rojo con `verificar.sh --rojo` → lo mínimo → verde → commit.
- El rojo solo vale si el comando focal termina con **exit=1** y la salida muestra los tests nuevos fallando por
  aserción o por el archivo que falta (`ENOENT` del workflow). Un exit distinto (2, 127…) o un error de sintaxis del
  test no es rojo: parar y reportar.
- Commits: antes `git -C $W add -- <solo las rutas nuevas>`; luego `git -C $W commit --only -m "<mensaje literal>" -- <rutas>`.
  Sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `core.hooksPath`. Nunca `git add -A`, `stash`, `reset`.
- Sin Docker, sin `gh`, sin push. No editar `verificacion.txt` ni este plan. Si algo no coincide: `bloqueo.md` y parar.
- Los UUID de `id` de cada nodo se generan con `node -e "console.log(crypto.randomUUID())"`; `position` libre.

## Tarea 1: el workflow `vigilancia-con-error` y su test

**Archivos nuevos**: `n8n/test/vigilancia.test.mjs`, `n8n/workflows/vigilancia-con-error.json`. Nada más.

**Paso 1 — test** `n8n/test/vigilancia.test.mjs`, literal:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';

const RAIZ = join(dirname(fileURLToPath(import.meta.url)), '..');
const leer = () => JSON.parse(readFileSync(join(RAIZ, 'workflows', 'vigilancia-con-error.json'), 'utf8'));
const nodo = (w, nombre) => {
  const n = w.nodes.find((x) => x.name === nombre);
  assert.ok(n, `falta el nodo ${nombre}`);
  return n;
};
const cuerpo = (v) => {
  const m = /^=\{\{([\s\S]*)\}\}$/.exec(v);
  assert.ok(m, `no es una expresión n8n: ${v}`);
  return m[1];
};

const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/;
const CADENA = ['Cada 6 horas', 'Config', 'Listar watches', 'Lista', 'Separar watches', 'Solo con error', 'Juntar ids', 'Avisar por correo'];
const TIPOS = {
  'Cada 6 horas': ['n8n-nodes-base.scheduleTrigger', 1.2],
  Config: ['n8n-nodes-base.set', 3.4],
  'Listar watches': ['n8n-nodes-base.httpRequest', 4.2],
  Lista: ['n8n-nodes-base.set', 3.4],
  'Separar watches': ['n8n-nodes-base.splitOut', 1],
  'Solo con error': ['n8n-nodes-base.filter', 2.2],
  'Juntar ids': ['n8n-nodes-base.aggregate', 1],
  'Avisar por correo': ['n8n-nodes-base.emailSend', 2.1],
};

test('los nodos son exactamente los de la cadena, con su tipo y versión', () => {
  const w = leer();
  assert.deepEqual(w.nodes.map((n) => n.name).sort(), [...CADENA].sort());
  for (const [nombre, [tipo, version]] of Object.entries(TIPOS)) {
    const n = nodo(w, nombre);
    assert.equal(n.type, tipo, nombre);
    assert.equal(n.typeVersion, version, nombre);
    assert.match(n.id, UUID, `${nombre}: id UUID`);
  }
});

test('la cadena está conectada en orden, sin ramas ni nodos sueltos', () => {
  const w = leer();
  for (let i = 0; i < CADENA.length - 1; i++) {
    assert.deepEqual(w.connections[CADENA[i]], { main: [[{ node: CADENA[i + 1], type: 'main', index: 0 }]] }, CADENA[i]);
  }
  assert.deepEqual(Object.keys(w.connections).sort(), CADENA.slice(0, -1).sort());
});

test('se importa inactivo y sin guardar datos de ejecución', () => {
  const w = leer();
  assert.deepEqual(Object.keys(w).sort(), ['active', 'connections', 'name', 'nodes', 'settings']);
  assert.equal(w.name, 'changedetection: watches con error');
  assert.equal(w.active, false);
  assert.deepEqual(w.settings, {
    executionOrder: 'v1',
    saveDataSuccessExecution: 'none',
    saveDataErrorExecution: 'none',
    saveManualExecutions: false,
  });
});

test('corre cada 6 horas', () => {
  assert.deepEqual(nodo(leer(), 'Cada 6 horas').parameters, { rule: { interval: [{ field: 'hours', hoursInterval: 6 }] } });
});

test('Config solo trae marcadores REEMPLAZAR', () => {
  const p = nodo(leer(), 'Config').parameters;
  assert.deepEqual(Object.keys(p).sort(), ['assignments', 'options'], 'Config no lleva mode/jsonOutput ni otros campos');
  assert.deepEqual(p.options, {});
  assert.deepEqual(Object.keys(p.assignments), ['assignments']);
  const asig = p.assignments.assignments;
  assert.equal(asig.length, 4, 'sin asignaciones repetidas');
  assert.deepEqual(Object.fromEntries(asig.map((x) => [x.name, x.value])), {
    base_url: 'https://REEMPLAZAR',
    panel_url: 'https://REEMPLAZAR',
    aviso_para: 'REEMPLAZAR@example.cl',
    remitente: 'REEMPLAZAR@example.cl',
  });
  for (const x of asig) {
    assert.equal(x.type, 'string', x.name);
    assert.match(x.id, UUID, `${x.name}: id`);
  }
});

test('la consulta es GET /api/v1/watch con la credencial por nombre y sin secretos a mano', () => {
  const n = nodo(leer(), 'Listar watches');
  // GET por omisión; options vacío: sin allowUnauthorizedCerts, proxy ni cabeceras o query a mano.
  assert.deepEqual(n.parameters, {
    url: "={{ $('Config').first().json.base_url }}/api/v1/watch",
    authentication: 'genericCredentialType',
    genericAuthType: 'httpHeaderAuth',
    options: {},
  });
  assert.deepEqual(n.credentials, { httpHeaderAuth: { name: 'changedetection-api' } });
});

test('ningún nodo está desactivado, traga errores, reintenta ni sigue sin datos; credenciales solo por nombre', () => {
  const PERMITIDAS = ['credentials', 'id', 'name', 'parameters', 'position', 'type', 'typeVersion'];
  for (const n of leer().nodes) {
    for (const k of Object.keys(n)) assert.ok(PERMITIDAS.includes(k), `${n.name}: clave ${k} no permitida`);
    for (const k of ['disabled', 'alwaysOutputData', 'executeOnce', 'retryOnFail', 'continueOnFail']) {
      assert.ok(!n[k], `${n.name}: ${k}`);
    }
    assert.ok(n.onError === undefined || n.onError === 'stopWorkflow', `${n.name}: onError`);
    for (const c of Object.values(n.credentials ?? {})) assert.deepEqual(Object.keys(c), ['name'], `${n.name}: credencial`);
  }
});

test('Lista convierte la respuesta de la API 0.60.9 en uuid + con_error, sin títulos ni URLs', () => {
  const n = nodo(leer(), 'Lista');
  assert.deepEqual(Object.keys(n.parameters).sort(), ['assignments', 'options'], 'Lista no arrastra otros campos');
  assert.deepEqual(n.parameters.options, {});
  const asig = n.parameters.assignments.assignments;
  assert.equal(asig.length, 1);
  assert.match(asig[0].id, UUID);
  assert.equal(asig[0].name, 'watches');
  assert.equal(asig[0].type, 'array');
  const evaluar = new Function('$json', `return (${cuerpo(asig[0].value)});`);
  const respuesta = {
    '11111111-1111-4111-8111-111111111111': { last_error: false, title: 'Página de Juan Pérez', url: 'https://a.example', last_checked: 1 },
    '22222222-2222-4222-8222-222222222222': { last_error: 'Timeout al conectar', title: 't', url: 'https://b.example', last_checked: 2 },
    '33333333-3333-4333-8333-333333333333': { last_error: '', title: 'u', url: 'https://c.example', last_checked: 3 },
  };
  assert.deepEqual(evaluar(respuesta), [
    { uuid: '11111111-1111-4111-8111-111111111111', con_error: false },
    { uuid: '22222222-2222-4222-8222-222222222222', con_error: true },
    { uuid: '33333333-3333-4333-8333-333333333333', con_error: false },
  ]);
  assert.deepEqual(evaluar({}), []);
});

test('Separar, Filtrar y Juntar: un ítem por watch, solo los con error, ids en una lista', () => {
  const w = leer();
  assert.deepEqual(nodo(w, 'Separar watches').parameters, { fieldToSplitOut: 'watches', options: {} });
  const filtro = nodo(w, 'Solo con error').parameters;
  assert.deepEqual(filtro.options, {});
  const f = filtro.conditions;
  assert.equal(f.combinator, 'and');
  assert.deepEqual(f.options, { caseSensitive: true, leftValue: '', typeValidation: 'strict', version: 2 });
  assert.equal(f.conditions.length, 1);
  assert.match(f.conditions[0].id, UUID);
  assert.equal(f.conditions[0].leftValue, '={{ $json.con_error }}');
  assert.equal(f.conditions[0].rightValue, '');
  assert.deepEqual(f.conditions[0].operator, { type: 'boolean', operation: 'true', singleValue: true });
  assert.deepEqual(nodo(w, 'Juntar ids').parameters, {
    fieldsToAggregate: { fieldToAggregate: [{ fieldToAggregate: 'uuid', renameField: true, outputFieldName: 'ids' }] },
    options: {},
  });
});

test('el correo va a Config.aviso_para, sin atribución, y del ítem solo lee los ids', () => {
  const n = nodo(leer(), 'Avisar por correo');
  const p = n.parameters;
  assert.equal(p.fromEmail, "={{ $('Config').first().json.remitente }}");
  assert.equal(p.toEmail, "={{ $('Config').first().json.aviso_para }}");
  assert.equal(p.emailFormat, 'text');
  assert.deepEqual(p.options, { appendAttribution: false });
  assert.deepEqual(n.credentials, { smtp: { name: 'changedetection-smtp' } });
  // Textos exactos: del ítem solo salen los UUID y su cantidad; nada de títulos ni URLs vigiladas.
  assert.deepEqual(Object.keys(p).sort(), ['emailFormat', 'fromEmail', 'options', 'subject', 'text', 'toEmail']);
  assert.equal(p.subject, '=changedetection: {{ $json.ids.length }} watches con error');
  assert.equal(p.text, "={{ $json.ids.length }} watches terminaron su última revisión con error: {{ $json.ids.join(', ') }}.\nRevísalos en el panel: {{ $('Config').first().json.panel_url }}");
});
```

**Paso 2 — rojo**: `env -C $W bash $S/verificar.sh n8n-changedetection-r6 1 --rojo 'node --test n8n/test/vigilancia.test.mjs'`
→ exit=1, los 10 tests `not ok` por `ENOENT` de `vigilancia-con-error.json`.

**Paso 3 — workflow** `n8n/workflows/vigilancia-con-error.json` con claves de primer nivel `name`
(«changedetection: watches con error»), `nodes`, `connections`, `active: false`, `settings` (las cuatro del test) y nada
más. Nodos, en este orden y conectados en cadena (`connections[<nodo>].main = [[{node, type: "main", index: 0}]]`):
1. `Cada 6 horas`: `parameters.rule.interval = [{ "field": "hours", "hoursInterval": 6 }]`.
2. `Config`: `parameters.assignments.assignments` = `base_url` y `panel_url` (`"https://REEMPLAZAR"`, `type: "string"`)
   `aviso_para` y `remitente` (`"REEMPLAZAR@example.cl"`, `type: "string"`), cada una con su `id` UUID; `options: {}`.
3. `Listar watches`: `url` del test, `authentication: "genericCredentialType"`, `genericAuthType: "httpHeaderAuth"`,
   `options: {}`; `credentials: { "httpHeaderAuth": { "name": "changedetection-api" } }`. Sin `method` (GET por omisión).
4. `Lista`: una asignación `watches`, `type: "array"`, `value`:
   `={{ Object.keys($json).map(uuid => ({ uuid: uuid, con_error: Boolean($json[uuid].last_error) })) }}`; `options: {}`.
5. `Separar watches`: `fieldToSplitOut: "watches"`, `options: {}`.
6. `Solo con error`: `conditions` = `{ "options": { "caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2 },
   "conditions": [{ "id": <UUID>, "leftValue": "={{ $json.con_error }}", "rightValue": "", "operator": { "type": "boolean", "operation": "true", "singleValue": true } }],
   "combinator": "and" }`, `options: {}`.
7. `Juntar ids`: `fieldsToAggregate.fieldToAggregate = [{ "fieldToAggregate": "uuid", "renameField": true, "outputFieldName": "ids" }]`, `options: {}`.
8. `Avisar por correo`: `fromEmail` y `toEmail` del test (los dos leen `Config`); `subject`: `=changedetection: {{ $json.ids.length }} watches con error`;
   `emailFormat: "text"`; `text`:
   `={{ $json.ids.length }} watches terminaron su última revisión con error: {{ $json.ids.join(', ') }}.\nRevísalos en el panel: {{ $('Config').first().json.panel_url }}`;
   `options: { "appendAttribution": false }`; `credentials: { "smtp": { "name": "changedetection-smtp" } }`.

Sin datos de ítems más allá de los UUID (Ley 21.719: ni títulos ni URLs vigiladas). Si no hay watches con error, el
`Filter` no deja pasar ítems y no sale correo.

**Verificación (verde)**: `env -C $W bash $S/verificar.sh n8n-changedetection-r6 1 'node --test n8n/test/vigilancia.test.mjs'` → exit=0, 10 `ok`.

**Commit**: `feat(n8n): workflow que avisa por correo los watches con error, solo con sus UUID` sobre
`n8n/test/vigilancia.test.mjs n8n/workflows/vigilancia-con-error.json`.

## Tarea 2: README del workflow y paso de CI que corre el test

**Archivos**: `.github/workflows/ci.yml` (modificado), `n8n/README.md` (nuevo). Nada más.

**Paso 0**: `env -C $W python3 -c "import yaml"` debe salir 0 (PyYAML 6.0.3 instalado, medido por el arquitecto el
10-dic); si no, `bloqueo.md` y parar: un `ModuleNotFoundError` no es un rojo válido.

**Paso 1 — rojo** (la CI todavía no corre el test):
`env -C $W bash $S/verificar.sh n8n-changedetection-r6 2 --rojo 'python3 -c "import yaml,sys; s=yaml.safe_load(open(\".github/workflows/ci.yml\"))[\"jobs\"][\"validacion\"][\"steps\"]; nodo=[i for i,x in enumerate(s) if str(x.get(\"uses\",\"\")).startswith(\"actions/setup-node@\") and str(x.get(\"with\",{}).get(\"node-version\"))==\"22\"]; test=[i for i,x in enumerate(s) if str(x.get(\"run\",\"\")).strip()==\"node --test n8n/test/vigilancia.test.mjs\"]; sys.exit(0 if nodo and test and nodo[0]<test[0] and not any(\"if\" in s[i] or s[i].get(\"continue-on-error\") for i in nodo+test) else 1)"'`
→ exit=1.

**Paso 2 — CI**: en `.github/workflows/ci.yml`, justo después del paso `Descargar el repositorio` (`:16-19`) y antes de
`actions/setup-python@v5` (`:21`), insertar con la misma sangría:
```yaml
      - uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Tests de los workflows n8n
        run: node --test n8n/test/vigilancia.test.mjs

```
Nada más cambia en `ci.yml`.

**Paso 3 — `n8n/README.md`** (prosa en español, sin secretos ni hosts reales), con estas secciones:
- `## Qué hace`: cada 6 horas consulta `GET /api/v1/watch` de changedetection.io 0.60.9 y, si algún watch terminó su
  última revisión con error (`last_error`), manda **un** correo con la cantidad y los UUID, y el enlace al panel. Es un
  resumen periódico: un watch que sigue con error vuelve a aparecer en el resumen siguiente. Sin errores, no hay correo.
- `## Importar`: importar `workflows/vigilancia-con-error.json` en el n8n del cliente (versiones de nodo: Schedule 1.2,
  Set 3.4, HTTP Request 4.2, Split Out 1, Filter 2.2, Aggregate 1, Send Email 2.1); reemplazar en `Config` `base_url`
  (URL HTTPS de changedetection), `panel_url`, `aviso_para` y `remitente`; **asignar el `errorWorkflow` del cliente en
  los ajustes del workflow**; activarlo a mano.
- `## Credenciales`: `changedetection-api` del tipo «Header Auth» con nombre de cabecera `x-api-key` y como valor la API
  key de changedetection (Ajustes → API); `changedetection-smtp` del tipo SMTP. Nunca en el JSON ni en `Config`.
- `## Datos personales (Ley 21.719)`: el correo solo lleva UUID, la cantidad y el enlace al panel; nunca títulos ni URLs
  vigiladas. El workflow no guarda datos de ejecución (`saveData*: none`).
- `## Entrega`: como máximo una vez (sin reintentos); si el correo falla, la ejecución falla y la informa el
  `errorWorkflow` asignado al importar. Sin `errorWorkflow`, un fallo de SMTP no deja rastro, porque el workflow no guarda
  datos de ejecución.

El README no lleva test automático (decisión de César, 10-dic: nada de tests por grep de texto); el revisor comprueba que
tenga las cinco secciones de arriba, los nombres de las credenciales, `x-api-key` y ningún host real.

**Verificación (verde)**: `env -C $W bash $S/verificar.sh n8n-changedetection-r6 2 'python3 -c "import yaml,sys; s=yaml.safe_load(open(\".github/workflows/ci.yml\"))[\"jobs\"][\"validacion\"][\"steps\"]; nodo=[i for i,x in enumerate(s) if str(x.get(\"uses\",\"\")).startswith(\"actions/setup-node@\") and str(x.get(\"with\",{}).get(\"node-version\"))==\"22\"]; test=[i for i,x in enumerate(s) if str(x.get(\"run\",\"\")).strip()==\"node --test n8n/test/vigilancia.test.mjs\"]; sys.exit(0 if nodo and test and nodo[0]<test[0] and not any(\"if\" in s[i] or s[i].get(\"continue-on-error\") for i in nodo+test) else 1)" && test -f n8n/README.md && node --test n8n/test/vigilancia.test.mjs'` → exit=0.

**Commit** (literal): `git -C $W add -- n8n/README.md && git -C $W commit --only -m "ci(n8n): corre el test del workflow de watches con error y documenta su importación" -- .github/workflows/ci.yml n8n/README.md`.

## Tarea final

`env -C $W bash $S/verificar.sh n8n-changedetection-r6 final 'test -f n8n/README.md && node --test n8n/test/vigilancia.test.mjs && python3 -c "import json; json.load(open(\"n8n/workflows/vigilancia-con-error.json\"))"'` → exit=0.
La CI real corre en GitHub tras el push (la publica el arquitecto, no el constructor).

## Fuera de alcance

- Workflow `pagina-cambio` (webhook de notificación de changedetection, `headerAuth`, IF por UUID, aviso genérico):
  slug siguiente `n8n-changedetection-webhook`.
- `n8n/kit.json` (contrato común de la tanda A: clases, credenciales declaradas, lista blanca de tipos) y el test común de
  la plantilla: slug `n8n-changedetection-contrato`.
- Paginación (la API 0.60.9 no pagina `GET /api/v1/watch`), deduplicación entre ejecuciones, `staticData`.
- Tocar la app del kit, su compose, `deploy/`, `ops/`, `scripts/`, `tests/` o el `README.md` raíz. Desplegar n8n.

PLAN_LISTO
