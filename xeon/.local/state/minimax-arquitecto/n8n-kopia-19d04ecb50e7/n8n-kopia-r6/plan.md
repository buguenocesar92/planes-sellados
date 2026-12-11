# Plan n8n-kopia-r6: workflow n8n `respaldo-viejo` (aviso en la 2.ª revisión atrasada), su test, README y CI

## Datos de cliente: no

Repo Hefesto-spa/hefesto-respaldo-kopia. Worktree `/home/cesar/ai-worktrees/n8n-kopia` (en adelante `$W`), rama
`feature/n8n-workflows`, base de este plan = HEAD `3396b96` (= `main` `7401bd8` + el commit del plan original).
Reemplaza a `n8n-kopia-r5`, que no convergió en 8 rondas. Decisión de César (10-dic): rN corto; se mantiene su decisión
de **avisar recién en la 2.ª revisión atrasada**, implementada por la antigüedad de la instantánea (sin estado entre
ejecuciones), y el README documenta sus tres límites.

## Diagnóstico (medido hoy en `$W` y en el tag `v0.23.1` de Kopia)

- `n8n/` y `.github/` no existen en la rama: no hay workflows, tests de n8n ni CI.
- Kopia 0.23.1 (`compose.yaml:20`). La API de control del servidor (`--control-api`, activa por omisión) expone
  `GET /api/v1/control/sources` (`internal/server/server.go:180` del tag `v0.23.1`), protegida por
  `requireServerControlUser` (`internal/server/server_authz_checks.go:75-87`): Basic Auth con la **cuenta de control**
  (`--server-control-username`, `Envar("KOPIA_SERVER_CONTROL_USER")`, `Default("server-control")`,
  `cli/command_server_start.go:109`). Hoy el compose exporta `KOPIA_SERVER_CONTROL_USERNAME` (`compose.yaml:62`), que
  Kopia no lee; eso lo corrige el slug `kopia-compose-env` en otra rama, no este plan.
- Respuesta (`internal/serverapi/serverapi.go:43-62`): `{ …, sources: [ { source: {host, userName, path}, status,
  lastSnapshot?, … } ] }`. `lastSnapshot` (`snapshot/manifest.go:19-39`) trae `endTime` (RFC 3339) e `incomplete` (texto,
  omitido si la instantánea está completa); falta si la fuente no tiene ninguna. `status` siempre viene (sin `omitempty`,
  `serverapi.go:56`). Sin fuentes, `sources: []` (`internal/server/api_sources.go:21-22`).
- La lista incluye las fuentes de clientes remotos (`server.go:673-722`, `syncSourcesLocked`). Su `lastSnapshot` se
  actualiza solo cuando el servidor refresca, cada `--refresh-interval` (`Default("4h")`, `cli/command_server_start.go:96`;
  el kit no lo cambia). Durante una subida Kopia escribe un punto de control (`incomplete`) cada 45 min
  (`snapshot/upload/upload.go:40`, `DefaultCheckpointInterval`). Peor retraso visto de un punto de control = 4 h 45 min.
- **Diseño (decisión de César):** el workflow corre cada 6 h. Una fuente avisa solo si ya estaba atrasada en la revisión
  anterior, cosa que se deduce de la edad de su `lastSnapshot` (solo avanza):
  - a) sin `lastSnapshot` → avisa (no hay edad que mirar: avisa desde la primera revisión; **límite 1**);
  - b) punto de control (`incomplete`) con `endTime` de más de 6 h → avisa. Una subida que avanza deja puntos de control
    de menos de 4 h 45 min: no avisa. Una fuente que solo escribe puntos de control y nunca termina no avisa nunca
    (**límite 2**). Con `--refresh-interval` mayor que 5 h los puntos de control visibles envejecen más de 6 h y hay avisos
    falsos (**límite 3**);
  - c) instantánea completa con `endTime` de más de `umbral_horas` + 6 h (26 + 6 = 32 h) → avisa. La revisión en que pasa
    `umbral_horas` no avisa; la siguiente, sí. Un `endTime` ilegible cuenta como atrasado (avisa, no calla).
- **Qué es `lastSnapshot` (v0.23.1):** `internal/server/source_manager.go:442-457` lista las instantáneas de la fuente,
  las ordena con `snapshot.SortByTime(…, true)` y toma la primera. `snapshot/manifest.go:242-251` ordena por `StartTime`
  descendente y, a igual `StartTime`, por `EndTime` descendente. Los puntos de control de una corrida que termina bien
  comparten su `StartTime` con la instantánea completa y tienen `EndTime` anterior: queda primero la completa, así que una
  corrida exitosa nunca deja un punto de control como `lastSnapshot`. Un punto de control de una corrida abortada queda
  detrás de la siguiente completa (su `StartTime` es anterior). Solo es `lastSnapshot` si no hubo una completa después: es
  justo la subida detenida que b) debe avisar.
- TLS: el `compose.yaml` base no activa TLS; solo `compose.tls.yaml:44-45`. Sin TLS la contraseña de control viajaría en
  claro: el nodo `Fuentes` antepone siempre `https://` y quita cualquier esquema que traiga `url_kopia`, así que no
  hay camino a HTTP; si Kopia corre sin TLS, el nodo falla y avisa el `errorWorkflow`. El README lo pone como requisito.
- Forma de referencia (solo forma JSON): `/home/cesar/ai-worktrees/n8n-chatwoot-r6/n8n/workflows/sin-respuesta.json`.
- Acciones de GitHub, medidas por el arquitecto el 10-dic con `git ls-remote`: `actions/checkout` `refs/tags/v4.2.2` =
  `11bd71901bbe5b1630ceea73d27597364c9af683`; `actions/setup-node` `refs/tags/v4.4.0` = `49933ea5288caeca8642d1e84afbd3f7d6820020`.
- Expresiones sin `?.`: se usa `($json.lastSnapshot || {})` para no depender del soporte de encadenamiento opcional en el
  motor de expresiones de n8n.

- Ensayo en seco del arquitecto (10-dic): el test literal de la Tarea 1 da 10/10 `ok` contra un JSON armado desde el
  Paso 3 y falla por `ENOENT` sin él; el rojo de la Tarea 2 sale 1 en HEAD.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: un JSON importable, su test y su documentación.

## Reglas para el constructor

- `W=/home/cesar/ai-worktrees/n8n-kopia` y `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`
  (definir las dos antes de cada comando). Todo con `env -C $W` o `git -C $W`; nunca `cd`.
- TDD: el test primero → rojo con `verificar.sh --rojo` → lo mínimo → verde → commit.
- El rojo solo vale si el comando focal termina con **exit=1** y la salida muestra los tests nuevos fallando por
  aserción o por el archivo que falta. Un exit distinto (2, 127…) o un error de sintaxis del test no es rojo: parar.
- Commits: antes `git -C $W add -- <solo las rutas nuevas>`; luego `git -C $W commit --only -m "<mensaje literal>" -- <rutas>`.
  Sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `core.hooksPath`. Nunca `git add -A`, `stash`, `reset`.
- Sin Docker, sin `gh`, sin push. No editar `verificacion.txt` ni este plan. Si algo no coincide: `bloqueo.md` y parar.
- Los `id` de nodos, asignaciones y condiciones: `node -e "console.log(crypto.randomUUID())"`; `position` libre.

## Tarea 1: el workflow `respaldo-viejo` y su test (estructura y comportamiento)

**Archivos nuevos**: `n8n/test/respaldo-viejo.test.mjs`, `n8n/workflows/respaldo-viejo.json`. Nada más.

**Paso 1 — test** `n8n/test/respaldo-viejo.test.mjs`, literal:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';

const RAIZ = join(dirname(fileURLToPath(import.meta.url)), '..');
const leer = () => JSON.parse(readFileSync(join(RAIZ, 'workflows', 'respaldo-viejo.json'), 'utf8'));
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
const CADENA = ['Cada 6 h', 'Config', 'Fuentes', 'Separar fuentes', 'Atrasadas', 'Contar', 'Correo'];
const TIPOS = {
  'Cada 6 h': ['n8n-nodes-base.scheduleTrigger', 1.2],
  Config: ['n8n-nodes-base.set', 3.4],
  Fuentes: ['n8n-nodes-base.httpRequest', 4.2],
  'Separar fuentes': ['n8n-nodes-base.splitOut', 1],
  Atrasadas: ['n8n-nodes-base.filter', 2.2],
  Contar: ['n8n-nodes-base.aggregate', 1],
  Correo: ['n8n-nodes-base.emailSend', 2.1],
};

// Reloj falso con la semántica de Luxon que usan las expresiones: valueOf() en ms (NaN si la fecha es ilegible).
const HORA = 3600e3;
const AHORA = Date.parse('2026-12-10T12:00:00Z');
const instante = (ms) => ({ valueOf: () => ms, minus: ({ hours }) => instante(ms - hours * HORA) });
const DateTime = { fromISO: (s) => instante(Date.parse(s)) };
const haceHoras = (h) => new Date(AHORA - h * HORA).toISOString();
const atrasada = (w, fuente, umbral = 26) => {
  const conds = nodo(w, 'Atrasadas').parameters.conditions.conditions;
  const config = (nombre) => { assert.equal(nombre, 'Config', 'las condiciones leen el nodo Config'); return { first: () => ({ json: { umbral_horas: umbral } }) }; };
  return conds.some((c) => new Function('$json', '$now', '$', 'DateTime', `return (${cuerpo(c.leftValue)});`)(
    fuente, instante(AHORA), config, DateTime) === true);
};

test('los nodos son exactamente los de la cadena, con su tipo y versión', () => {
  const w = leer();
  assert.deepEqual(w.nodes.map((n) => n.name).sort(), [...CADENA].sort());
  for (const [nombre, [tipo, version]] of Object.entries(TIPOS)) {
    const n = nodo(w, nombre);
    assert.equal(n.type, tipo, nombre);
    assert.equal(n.typeVersion, version, nombre);
    assert.match(n.id, UUID, `${nombre}: id UUID`);
    assert.ok(Array.isArray(n.position) && n.position.length === 2 && n.position.every(Number.isFinite), `${nombre}: position`);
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
  assert.equal(w.name, 'Kopia: fuentes con el respaldo atrasado');
  assert.equal(w.active, false);
  assert.deepEqual(w.settings, {
    executionOrder: 'v1',
    saveDataSuccessExecution: 'none',
    saveDataErrorExecution: 'none',
    saveManualExecutions: false,
  });
});

test('corre cada 6 horas: el 6 de las condiciones es este intervalo', () => {
  assert.deepEqual(nodo(leer(), 'Cada 6 h').parameters, { rule: { interval: [{ field: 'hours', hoursInterval: 6 }] } });
});

test('Config solo trae marcadores y el umbral numérico', () => {
  const p = nodo(leer(), 'Config').parameters;
  assert.deepEqual(Object.keys(p).sort(), ['assignments', 'options'], 'Config no lleva mode/jsonOutput ni otros campos');
  assert.deepEqual(p.options, {});
  assert.deepEqual(Object.keys(p.assignments), ['assignments']);
  const asig = p.assignments.assignments;
  assert.equal(asig.length, 5, 'sin asignaciones repetidas');
  assert.deepEqual(Object.fromEntries(asig.map((x) => [x.name, x.value])), {
    url_kopia: 'https://REEMPLAZAR-kopia:51515',
    url_panel: 'https://REEMPLAZAR-panel',
    aviso_para: 'REEMPLAZAR@example.cl',
    remitente: 'REEMPLAZAR@example.cl',
    umbral_horas: 26,
  });
  for (const x of asig) {
    assert.equal(x.type, x.name === 'umbral_horas' ? 'number' : 'string', x.name);
    assert.match(x.id, UUID, `${x.name}: id`);
  }
});

test('Fuentes consulta la API de control por HTTPS con Basic Auth por nombre', () => {
  const n = nodo(leer(), 'Fuentes');
  assert.deepEqual(n.parameters, {
    method: 'GET',
    url: "={{ 'https://' + $('Config').first().json.url_kopia.replace(/^[a-z][a-z0-9+.-]*:\\/\\//i, '') }}/api/v1/control/sources",
    authentication: 'genericCredentialType',
    genericAuthType: 'httpBasicAuth',
    options: {},
  });
  assert.deepEqual(n.credentials, { httpBasicAuth: { name: 'kopia-api' } });
  // La URL se arma siempre con https://, venga como venga url_kopia.
  const cuerpo = n.parameters.url.slice(4, n.parameters.url.indexOf(' }}'));
  const url = (u) => new Function('$', `return ${cuerpo};`)((nombre) => { assert.equal(nombre, 'Config'); return { first: () => ({ json: { url_kopia: u } }) }; });
  assert.equal(url('http://kopia:51515'), 'https://kopia:51515');
  assert.equal(url('HTTPS://kopia:51515'), 'https://kopia:51515');
  assert.equal(url('kopia:51515'), 'https://kopia:51515');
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

test('Atrasadas: tres condiciones booleanas combinadas con "or"', () => {
  const w = leer();
  assert.deepEqual(nodo(w, 'Separar fuentes').parameters, { fieldToSplitOut: 'sources', options: {} });
  const filtro = nodo(w, 'Atrasadas').parameters;
  assert.deepEqual(filtro.options, {});
  const c = filtro.conditions;
  assert.equal(c.combinator, 'or');
  assert.deepEqual(c.options, { caseSensitive: true, leftValue: '', typeValidation: 'loose', version: 2 });
  assert.equal(c.conditions.length, 3);
  for (const k of c.conditions) {
    assert.deepEqual(Object.keys(k).sort(), ['id', 'leftValue', 'operator', 'rightValue']);
    assert.match(k.id, UUID);
    assert.equal(k.rightValue, '');
    assert.deepEqual(k.operator, { type: 'boolean', operation: 'true', singleValue: true });
  }
});

test('comportamiento: avisa en la 2.ª revisión atrasada, no en la 1.ª, y una subida que avanza no avisa', () => {
  const w = leer();
  const completa = (h) => ({ status: 'IDLE', lastSnapshot: { endTime: haceHoras(h) } });
  const punto = (h) => ({ status: 'REMOTE', lastSnapshot: { endTime: haceHoras(h), incomplete: 'checkpoint' } });
  // a) sin instantánea: avisa desde la primera revisión (límite 1).
  assert.equal(atrasada(w, { status: 'IDLE' }), true, 'sin lastSnapshot');
  // c) completa: al día, 1.ª revisión atrasada (26-32 h) no avisa, 2.ª (> 32 h) sí.
  assert.equal(atrasada(w, completa(20)), false, 'completa de 20 h');
  assert.equal(atrasada(w, completa(27)), false, '1.ª revisión atrasada (27 h)');
  assert.equal(atrasada(w, completa(31.9)), false, '1.ª revisión atrasada (31,9 h)');
  assert.equal(atrasada(w, completa(33)), true, '2.ª revisión atrasada (33 h)');
  assert.equal(atrasada(w, completa(32.1)), true, '2.ª revisión atrasada (32,1 h)');
  assert.equal(atrasada(w, completa(17), 10), true, 'el umbral sale de Config');
  assert.equal(atrasada(w, completa(15.9), 10), false, 'umbral de Config: 1.ª revisión');
  assert.equal(atrasada(w, { status: 'IDLE', lastSnapshot: { endTime: 'ilegible' } }), true, 'endTime ilegible avisa');
  // Formato real de Kopia (Go: nanosegundos y desfase local, TZ America/Santiago en compose.yaml).
  assert.equal(atrasada(w, { status: 'IDLE', lastSnapshot: { endTime: '2026-12-09T00:00:00.123456789-03:00' } }), true, 'Kopia, 33 h');
  assert.equal(atrasada(w, { status: 'IDLE', lastSnapshot: { endTime: '2026-12-09T13:00:00.123456789-03:00' } }), false, 'Kopia, 20 h');
  // b) puntos de control: una subida remota que avanza (refresco de 4 h + 45 min) no avisa; uno detenido > 6 h sí.
  assert.equal(atrasada(w, punto(0.5)), false, 'punto de control de 30 min');
  assert.equal(atrasada(w, punto(4.75)), false, 'punto de control de 4 h 45 min');
  assert.equal(atrasada(w, punto(5.9)), false, 'punto de control de 5,9 h');
  assert.equal(atrasada(w, punto(6.1)), true, 'punto de control de 6,1 h');
  assert.equal(atrasada(w, punto(7)), true, 'punto de control detenido 7 h');
});

test('el correo va a Config.aviso_para, sin atribución, y solo lleva el conteo y el enlace', () => {
  const w = leer();
  assert.deepEqual(nodo(w, 'Contar').parameters, {
    fieldsToAggregate: { fieldToAggregate: [{ fieldToAggregate: 'status' }] },
    options: {},
  });
  const n = nodo(w, 'Correo');
  const p = n.parameters;
  assert.equal(p.fromEmail, "={{ $('Config').first().json.remitente }}");
  assert.equal(p.toEmail, "={{ $('Config').first().json.aviso_para }}");
  assert.equal(p.emailFormat, 'text');
  assert.deepEqual(p.options, { appendAttribution: false });
  assert.deepEqual(n.credentials, { smtp: { name: 'kopia-smtp' } });
  // Textos exactos: del ítem solo sale el conteo; nada de usuario@host:ruta.
  assert.deepEqual(Object.keys(p).sort(), ['emailFormat', 'fromEmail', 'options', 'subject', 'text', 'toEmail']);
  assert.equal(p.subject, '=Kopia: {{ $json.status.length }} fuentes con el respaldo atrasado');
  assert.equal(p.text, "=Hay {{ $json.status.length }} fuentes del repositorio con el respaldo atrasado (sin instantánea, punto de control detenido más de 6 h o última instantánea completa con más de {{ $('Config').first().json.umbral_horas + 6 }} h). Revisa el panel: {{ $('Config').first().json.url_panel }}");
});
```

**Paso 2 — rojo**: `env -C $W bash $S/verificar.sh n8n-kopia-r6 1 --rojo 'node --test n8n/test/respaldo-viejo.test.mjs'`
→ exit=1, los 10 tests `not ok` por `ENOENT` de `respaldo-viejo.json`.

**Paso 3 — workflow** `n8n/workflows/respaldo-viejo.json`, claves de primer nivel `name` («Kopia: fuentes con el respaldo
atrasado»), `nodes`, `connections`, `active: false`, `settings` (las cuatro del test) y nada más. Nodos en cadena
(`connections[<nodo>].main = [[{node, type: "main", index: 0}]]`), cada uno con `id` UUID y `position`:
1. `Cada 6 h`: `parameters.rule.interval = [{ "field": "hours", "hoursInterval": 6 }]`.
2. `Config`: asignaciones `url_kopia` = `"https://REEMPLAZAR-kopia:51515"`, `url_panel` = `"https://REEMPLAZAR-panel"`,
   `aviso_para` y `remitente` = `"REEMPLAZAR@example.cl"` (las cuatro `type: "string"`) y `umbral_horas` = `26` (`type: "number"`), cada asignación con su `id` UUID; `options: {}`.
3. `Fuentes`: `parameters` exactamente los del test; `credentials: { "httpBasicAuth": { "name": "kopia-api" } }`.
4. `Separar fuentes`: `{ "fieldToSplitOut": "sources", "options": {} }`.
5. `Atrasadas`: `conditions` = `{ "options": { "caseSensitive": true, "leftValue": "", "typeValidation": "loose", "version": 2 }, "combinator": "or", "conditions": [a, b, c] }`, `options: {}`;
   cada condición `{ "id": <UUID>, "leftValue": <expr>, "rightValue": "", "operator": { "type": "boolean", "operation": "true", "singleValue": true } }` con:
   - a) `={{ !$json.lastSnapshot }}`
   - b) `={{ !!($json.lastSnapshot || {}).incomplete && !(DateTime.fromISO(($json.lastSnapshot || {}).endTime || '') >= $now.minus({ hours: 6 })) }}`
   (b y c leen la fecha solo con `DateTime.fromISO(...)`, exactamente como aquí; nada de parseo propio.)
   - c) `={{ !!$json.lastSnapshot && !$json.lastSnapshot.incomplete && !(DateTime.fromISO($json.lastSnapshot.endTime || '') >= $now.minus({ hours: $('Config').first().json.umbral_horas + 6 })) }}`
6. `Contar`: `{ "fieldsToAggregate": { "fieldToAggregate": [{ "fieldToAggregate": "status" }] }, "options": {} }`.
7. `Correo`: `fromEmail`/`toEmail` del test (los dos leen `Config`); `subject` = `=Kopia: {{ $json.status.length }} fuentes con el respaldo atrasado`;
   `emailFormat: "text"`; `text` = `=Hay {{ $json.status.length }} fuentes del repositorio con el respaldo atrasado (sin instantánea, punto de control detenido más de 6 h o última instantánea completa con más de {{ $('Config').first().json.umbral_horas + 6 }} h). Revisa el panel: {{ $('Config').first().json.url_panel }}`;
   `options: { "appendAttribution": false }`; `credentials: { "smtp": { "name": "kopia-smtp" } }`.

El correo no lleva ningún campo de `source` (`usuario@host:ruta` es dato personal o de infraestructura).

**Verificación (verde)**: `env -C $W bash $S/verificar.sh n8n-kopia-r6 1 'node --test n8n/test/respaldo-viejo.test.mjs'` → exit=0, 10 `ok`.

**Commit** (literal): `git -C $W add -- n8n/test/respaldo-viejo.test.mjs n8n/workflows/respaldo-viejo.json && git -C $W commit --only -m "feat(n8n): aviso de respaldo atrasado de Kopia en la segunda revision, sin datos de las fuentes" -- n8n/test/respaldo-viejo.test.mjs n8n/workflows/respaldo-viejo.json`.

## Tarea 2: CI que corre el test (acciones fijadas por SHA) y README con los tres límites

**Archivos nuevos**: `.github/workflows/n8n.yml`, `n8n/README.md`. Nada más.

**Paso 1 — comprobar los SHA**: `git ls-remote https://github.com/actions/checkout refs/tags/v4.2.2` y
`git ls-remote https://github.com/actions/setup-node refs/tags/v4.4.0` deben imprimir los SHA del Diagnóstico; si no,
`bloqueo.md` y parar.

**Paso 1b**: `env -C $W python3 -c "import yaml"` debe salir 0 (PyYAML 6.0.3, medido por el arquitecto el 10-dic); si
no, `bloqueo.md` y parar: un `ModuleNotFoundError` no es un rojo válido.

**Paso 2 — rojo** (no hay CI):
`env -C $W bash $S/verificar.sh n8n-kopia-r6 2 --rojo 'python3 -c "import os,sys,yaml; p=\".github/workflows/n8n.yml\"; sys.exit(1) if not os.path.exists(p) else None; d=yaml.safe_load(open(p)); s=d[\"jobs\"][\"contrato\"][\"steps\"]; ok=d.get(\"permissions\")=={\"contents\":\"read\"} and [x.get(\"uses\") for x in s[:2]]==[\"actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683\",\"actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020\"] and s[0].get(\"with\")=={\"persist-credentials\":False} and str(s[1][\"with\"][\"node-version\"])==\"22\" and s[2].get(\"run\")==\"node --test n8n/test/respaldo-viejo.test.mjs\" and len(s)==3 and all(d.get(True,{}).get(e,{}).get(\"paths\")==[\"n8n/**\",\".github/workflows/n8n.yml\"] for e in (\"push\",\"pull_request\")) and not any(\"if\" in x or \"continue-on-error\" in x for x in s); sys.exit(0 if ok else 1)"'`
→ exit=1.

**Paso 3 — `.github/workflows/n8n.yml`**, literal:
```yaml
name: n8n
on:
  push:
    paths: ['n8n/**', '.github/workflows/n8n.yml']
  pull_request:
    paths: ['n8n/**', '.github/workflows/n8n.yml']
permissions:
  contents: read
jobs:
  contrato:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          persist-credentials: false
      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0
        with:
          node-version: '22'
      - run: node --test n8n/test/respaldo-viejo.test.mjs
```

**Paso 4 — `n8n/README.md`** (español, sin secretos ni hosts reales), con estas secciones:
- `## Qué hace`: cada 6 h consulta `GET /api/v1/control/sources` de Kopia 0.23.1
  (https://github.com/kopia/kopia/blob/v0.23.1/internal/server/server.go#L180) y, si hay fuentes con el respaldo
  atrasado, manda un correo con su **cantidad** y el enlace al panel (sin `usuario@host:ruta`: Ley 21.719). Sin
  fuentes atrasadas no hay correo. Es un resumen periódico: una fuente que sigue atrasada vuelve a contarse.
- `## Cuándo avisa`: solo en la **segunda** revisión que ve la fuente atrasada, deducido de la
  edad de la instantánea (no guarda estado): completa con más de `umbral_horas` + 6 h; punto de control detenido más de 6 h.
- `## Límites conocidos`, con estas tres frases literales:
  - «Una fuente sin instantáneas avisa desde la primera revisión.»
  - «Una fuente que solo genera puntos de control (checkpoints) y nunca termina una instantánea no avisa.»
  - «Si el intervalo de refresco del servidor (`--refresh-interval`, 4 h por omisión) es mayor que 5 h, aparecen avisos falsos.»
  (Margen conservador declarado: el umbral exacto es 5 h 15 min, porque un punto de control se ve con hasta refresco +
  45 min de antigüedad y el aviso salta a las 6 h. Se deja 5 h como margen conservador. En el README va sin atribuciones personales.)
- `## Requisitos`: n8n con los nodos Schedule Trigger 1.2, Set 3.4, HTTP Request 4.2, Split Out 1, Filter 2.2,
  Aggregate 1 y Send Email 2.1; Kopia con TLS (`compose.tls.yaml`): sin TLS la contraseña de control viaja en claro.
  `url_kopia` apunta al servicio por la **red interna** (p. ej. `https://<servicio-kopia>:51515`), nunca al dominio
  público de Traefik. Frase literal: «En Traefik se debe enrutar solo la UI (`/`), nunca `/api/v1/control/*` ni
  `/metrics`; el kit no lo impone: compruébalo en la configuración del dominio en Coolify (`compose.yaml:71-76`).» El
  certificado debe tener en su SAN exactamente el host de `url_kopia`, firmado por una CA que n8n confíe
  (`NODE_EXTRA_CA_CERTS`); cambiar el certificado obliga a actualizar `KOPIA_TLS_FINGERPRINT` en los clientes. Ese host
  tiene que resolver desde el contenedor de n8n (comprobar con `getent hosts <host>` dentro de él); que n8n y Kopia
  compartan red en Coolify es algo a **verificar** en la documentación de Coolify, no se da por hecho. Frase literal:
  «Ni el certificado público del dominio (opción A de `config/README.md`) ni el autogenerado por Kopia para `127.0.0.1`
  (opción B) sirven tal cual: el certificado tiene que incluir en su SAN el nombre interno del servicio que usa
  `url_kopia`; sin eso el nodo `Fuentes` falla por TLS.»
- `## Credenciales`: `kopia-api` del tipo «Basic Auth» con la **cuenta de control** (usuario de `KOPIA_SERVER_CONTROL_USER`,
  `server-control` si no está definida; contraseña de `KOPIA_SERVER_CONTROL_PASSWORD`), nunca la de la interfaz web;
  `kopia-smtp` del tipo SMTP. Nunca en el JSON. Frase literal: «Mientras el compose del kit exporte
  `KOPIA_SERVER_CONTROL_USERNAME` (que Kopia 0.23.1 ignora), el usuario de control efectivo es `server-control`, no el
  valor de esa variable; ver el slug `kopia-compose-env`.»
- `## Importar`: importar `workflows/respaldo-viejo.json`, reemplazar los valores de `Config`, **asignar el
  `errorWorkflow` del cliente en los ajustes del workflow** y activarlo a mano. Entrega como máximo una vez (sin
  reintentos): si el correo falla, la ejecución falla y la informa el `errorWorkflow`; sin él, un fallo de SMTP no deja
  rastro, porque el workflow no guarda datos de ejecución.

El README no lleva test automático (decisión de César, 10-dic: nada de tests por grep de texto); el revisor comprueba
que tenga las secciones de arriba, las tres frases literales de los límites, la frase literal del certificado, los nombres de las credenciales y ningún
host real.

**Verificación (verde)**: `env -C $W bash $S/verificar.sh n8n-kopia-r6 2 'python3 -c "import os,sys,yaml; p=\".github/workflows/n8n.yml\"; sys.exit(1) if not os.path.exists(p) else None; d=yaml.safe_load(open(p)); s=d[\"jobs\"][\"contrato\"][\"steps\"]; ok=d.get(\"permissions\")=={\"contents\":\"read\"} and [x.get(\"uses\") for x in s[:2]]==[\"actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683\",\"actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020\"] and s[0].get(\"with\")=={\"persist-credentials\":False} and str(s[1][\"with\"][\"node-version\"])==\"22\" and s[2].get(\"run\")==\"node --test n8n/test/respaldo-viejo.test.mjs\" and len(s)==3 and all(d.get(True,{}).get(e,{}).get(\"paths\")==[\"n8n/**\",\".github/workflows/n8n.yml\"] for e in (\"push\",\"pull_request\")) and not any(\"if\" in x or \"continue-on-error\" in x for x in s); sys.exit(0 if ok else 1)" && test -f n8n/README.md && node --test n8n/test/respaldo-viejo.test.mjs'` → exit=0.

**Commit** (literal): `git -C $W add -- .github/workflows/n8n.yml n8n/README.md && git -C $W commit --only -m "ci(n8n): corre el test del aviso de respaldo y documenta sus limites" -- .github/workflows/n8n.yml n8n/README.md`.

## Tarea final

1. `env -C $W bash $S/verificar.sh n8n-kopia-r6 final 'python3 -c "import os,sys,yaml; p=\".github/workflows/n8n.yml\"; sys.exit(1) if not os.path.exists(p) else None; d=yaml.safe_load(open(p)); s=d[\"jobs\"][\"contrato\"][\"steps\"]; ok=d.get(\"permissions\")=={\"contents\":\"read\"} and [x.get(\"uses\") for x in s[:2]]==[\"actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683\",\"actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020\"] and s[0].get(\"with\")=={\"persist-credentials\":False} and str(s[1][\"with\"][\"node-version\"])==\"22\" and s[2].get(\"run\")==\"node --test n8n/test/respaldo-viejo.test.mjs\" and len(s)==3 and all(d.get(True,{}).get(e,{}).get(\"paths\")==[\"n8n/**\",\".github/workflows/n8n.yml\"] for e in (\"push\",\"pull_request\")) and not any(\"if\" in x or \"continue-on-error\" in x for x in s); sys.exit(0 if ok else 1)" && test -f n8n/README.md && node --test n8n/test/respaldo-viejo.test.mjs'` → exit=0.
2. `env -C $W bash $S/verificar.sh n8n-kopia-r6 final 'red-team-fuzzer --base 3396b96 .'` → exit=0.
3. `env -C $W bash $S/verificar.sh n8n-kopia-r6 final 'universal-pattern-detector --with-semgrep --base 3396b96 .'` → exit=0.
Si un escáner sale 1, se anota el hallazgo en `bloqueo.md` y se para (no se cambia el umbral). Cualquier otro código
distinto de 0 (uso, entorno) también va a `bloqueo.md`, como error y no como hallazgo. La opción `--base` existe en los
dos escáneres (`red-team-fuzzer --help` y `universal-pattern-detector --help`, medido por el arquitecto el 10-dic).

## Fuera de alcance

- Corregir `KOPIA_SERVER_CONTROL_USERNAME` y el healthcheck del compose: slug `kopia-compose-env` (otra rama).
- `n8n/kit.json` y el test común de la plantilla de la tanda A: slug `n8n-kopia-contrato`.
- Estado entre ejecuciones (para que a) también espere a la 2.ª revisión) y un aviso para fuentes que solo escriben
  puntos de control: slug `n8n-kopia-estado`, si César lo pide.
- Subir `actions/checkout` y `actions/setup-node` a v5 (Node 24): deuda conocida, slug `n8n-kopia-ci-node24`.
- Cambiar el certificado de Kopia a una CA privada en producción (decisión operativa de César).
- Tocar `compose*.yaml`, `config/`, `docs/`, `scripts/`, `tests/` o el `README.md` raíz. Desplegar n8n. Push o PR (los hace el arquitecto).

PLAN_LISTO
