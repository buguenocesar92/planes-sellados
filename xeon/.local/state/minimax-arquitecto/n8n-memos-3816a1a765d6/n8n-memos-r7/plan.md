# n8n-memos-r7: bitácora de despliegues en Memos por webhook validado (workflow n8n, test de comportamiento, CI)

Hefesto. Repo `Hefesto-spa/hefesto-notas-memos-supabase`, worktree `/home/cesar/ai-worktrees/n8n-memos` (en adelante
`$W`), rama `feature/n8n-workflows`, HEAD `3ad6c3f` (= `f12c8df` de `main` + el commit del plan viejo). Reemplaza a
`n8n-memos-r6`, que no convergió. Decisión de César (10-dic): rN corto, tests reales (nada de greps de texto: el README
no lleva test). Autenticación hacia Memos con **Header Auth** (`Authorization: Bearer memos_pat_…`), decidida por el
arquitecto porque `n8n-nodes-base@1.64.0` no trae la credencial `httpBearerAuth`. El remoto no tiene `develop`: el
hook del Xeon bloquea crearlo por push (pide `HUMAN_OVERRIDE`, que no se rodea). La publicación la hace el arquitecto,
no el constructor (ver Tarea final), **sin merge** (toca CI y credenciales).

## Datos de cliente: no

## Diagnóstico (medido el 10-dic)

- `ls $W/n8n $W/.github` → no existen. `compose.yaml:28` fija Memos `0.31.0`. `docs/INTEGRACIONES.md:2` exige HTTPS,
  cuenta dedicada y token fuera del JSON; `:4` define el caso: bitácora tras un despliegue, nota privada, duplicados y
  reintentos los gestiona el emisor.
- API de Memos `v0.31.0` (código del tag, `gh api repos/usememos/memos/contents/…?ref=v0.31.0`):
  `proto/api/v1/memo_service.proto:22-28` (`POST /api/v1/memos`, `body: "memo"`: el cuerpo es `{content, visibility}`),
  `:153-163` (`PRIVATE = 1`: solo el creador la lee), `:243-244` (`tags` sale del contenido: `#despliegue` crea la
  etiqueta). Auth: `server/auth/extract.go:8-11` (`Authorization: Bearer`), `server/auth/token.go:52`
  (`memos_pat_`).
- n8n: `n8n-nodes-base@1.64.0` (tarball, `npm pack`) trae `HttpHeaderAuth.credentials.js` y **no**
  `HttpBearerAuth.credentials.js`; de ahí Header Auth para `memos-api`. `typeVersion`: webhook 2, set 3.4, if 2.2,
  httpRequest 4.2, respondToWebhook 1.1 (las de los kits n8n hermanos, `n8n >= 1.64`).
- Operador `regex` del IF en `n8n@1.64.0`: `packages/workflow/src/NodeParameters/FilterParameter.ts:189-199`
  (`parseRegexPattern`: solo separa flags si el patrón es `/…/flags` completo, anclado con `^/(.*?)/([gimusy]*)$`; los
  cuatro patrones empiezan por `^`, así que se compilan tal cual) y `:276-277`. El test copia esa función.
- Escáneres: `red-team-fuzzer` y `universal-pattern-detector` están en `/usr/local/bin` y aceptan `--base` (el arquitecto
  los corrió hoy así en `shlink-kit-r3`, `n8n-changedetection-r6` e `isla-propia-sin-muni-r7`: exit 0, «Alcance: diff
  contra …»). Node local `v22.23.4`; igual los comandos fijan `--test-reporter=tap`.
- `.superpowers/` está ignorado (`git check-ignore -q .superpowers/minimax/n8n-memos-r7/verificacion.txt` → 0, por
  `.git/info/exclude:7`): `verificacion.txt` no ensucia `git status`. El remoto `hefesto` es
  `git@github.com:Hefesto-spa/hefesto-notas-memos-supabase.git` (`git remote get-url hefesto`, 10-dic).
- **Seguridad del diseño:** los cuatro campos tienen que ser texto (`typeof … === 'string'`; un número o una lista
  dan cadena vacía y 400); el webhook exige Header Auth (`memos-webhook`); `Validar` (AND estricto) rechaza con 400
  antes de escribir; la URL de Memos se arma siempre con `https://` (quita cualquier esquema de `base_url`), así el PAT
  nunca viaja en claro; la nota es `PRIVATE`; el workflow no guarda ejecuciones (llevarían el token del webhook).
- **Ensayo del arquitecto** (copia en `/tmp/claude-1000/s/077576683779/scratchpad/memos/w`): el test de abajo da 9/9
  contra el JSON de abajo; sin el JSON, 9 `not ok` y exit 1; con `PRIVATE` → `PUBLIC`, falla «Crear memo» y exit 1.
  SHA de las acciones verificados hoy con `git ls-remote`: `actions/checkout` `v4.2.2` =
  `11bd71901bbe5b1630ceea73d27597364c9af683`, `actions/setup-node` `v4.4.0` = `49933ea5288caeca8642d1e84afbd3f7d6820020`.
  El chequeo en Python de la CI sale 1 sin `n8n.yml` y 0 con el de abajo.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? **No**: un workflow declarativo, un test y un YAML.

## Reglas para el constructor

- `W=/home/cesar/ai-worktrees/n8n-memos`, `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Nunca
  `cd`. Cada verificación: `env -C $W bash $S/verificar.sh n8n-memos-r7 <1|2|final> [--rojo] '<cmd>'`, literal.
- Los bloques de este plan se copian **tal cual** con los comandos `awk` literales de cada paso (sin retipear).
  Prohibido escribir esos cuatro archivos con un editor o retocarlos a mano.
- No tocar el checkout principal `/home/cesar/Dev/personal/mvp/hefesto-notas-memos-supabase` ni otras ramas (hay otra
  sesión en este repo: marcador de `sesion` ajeno; trabajar solo en `$W`).
- Commit: `git -C $W add <rutas nuevas>` y `git -C $W commit --only -m "<mensaje literal>" -- <rutas>`. Sin atribución a
  IA, sin `--no-verify`. Prohibido: docker, push, PR, editar `verificacion.txt` o este plan, `reset --hard`, archivos
  fuera de la lista, credenciales reales. Si algo sale distinto de lo esperado:
  `$W/.superpowers/minimax/n8n-memos-r7/bloqueo.md` y PARA.

## Tarea 1: workflow `bitacora-despliegue` y su test de comportamiento

**Archivos nuevos**: `n8n/test/bitacora.test.mjs`, `n8n/workflows/bitacora-despliegue.json`. Nada más.

**Paso 0 — directorios y copia del test**, literal:
```sh
P=$W/.superpowers/minimax/n8n-memos-r7/plan.md
mkdir -p $W/n8n/test $W/n8n/workflows
awk '/^```js$/{f=1;next} f&&/^```$/{exit} f' "$P" > $W/n8n/test/bitacora.test.mjs
```

**Paso 1 — test** `n8n/test/bitacora.test.mjs` (lo que copia el Paso 0):

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';

const RAIZ = join(dirname(fileURLToPath(import.meta.url)), '..');
const leer = () => JSON.parse(readFileSync(join(RAIZ, 'workflows', 'bitacora-despliegue.json'), 'utf8'));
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
const TIPOS = {
  Webhook: ['n8n-nodes-base.webhook', 2],
  Config: ['n8n-nodes-base.set', 3.4],
  Validar: ['n8n-nodes-base.if', 2.2],
  'Crear memo': ['n8n-nodes-base.httpRequest', 4.2],
  'Responder 201': ['n8n-nodes-base.respondToWebhook', 1.1],
  'Responder 400': ['n8n-nodes-base.respondToWebhook', 1.1],
};
const a = (node) => [{ node, type: 'main', index: 0 }];

test('se importa inactivo y sin guardar datos de ejecución (traen el token del webhook)', () => {
  const w = leer();
  assert.deepEqual(Object.keys(w).sort(), ['active', 'connections', 'name', 'nodes', 'settings']);
  assert.equal(w.name, 'bitacora-despliegue — Memos');
  assert.equal(w.active, false);
  assert.deepEqual(w.settings, {
    executionOrder: 'v1',
    saveDataSuccessExecution: 'none',
    saveDataErrorExecution: 'none',
    saveManualExecutions: false,
    saveExecutionProgress: false,
  });
});

test('los nodos son exactamente estos, con su tipo, versión, id y posición', () => {
  const w = leer();
  assert.deepEqual(w.nodes.map((n) => n.name).sort(), Object.keys(TIPOS).sort());
  for (const [nombre, [tipo, version]] of Object.entries(TIPOS)) {
    const n = nodo(w, nombre);
    assert.equal(n.type, tipo, nombre);
    assert.equal(n.typeVersion, version, nombre);
    assert.match(n.id, UUID, `${nombre}: id UUID`);
    assert.ok(Array.isArray(n.position) && n.position.length === 2 && n.position.every(Number.isFinite), `${nombre}: position`);
  }
});

test('conexiones: valida antes de escribir; verdadero crea y responde 201, falso responde 400', () => {
  assert.deepEqual(leer().connections, {
    Webhook: { main: [a('Config')] },
    Config: { main: [a('Validar')] },
    Validar: { main: [a('Crear memo'), a('Responder 400')] },
    'Crear memo': { main: [a('Responder 201')] },
  });
});

test('ningún nodo está desactivado, traga errores, reintenta ni sigue sin datos; credenciales solo por nombre', () => {
  for (const n of leer().nodes) {
    const permitidas = ['credentials', 'id', 'name', 'parameters', 'position', 'type', 'typeVersion'];
    if (n.name === 'Webhook') permitidas.push('webhookId');
    for (const k of Object.keys(n)) assert.ok(permitidas.includes(k), `${n.name}: clave ${k} no permitida`);
    for (const c of Object.values(n.credentials ?? {})) assert.deepEqual(Object.keys(c), ['name'], `${n.name}: credencial`);
  }
});

test('el webhook es POST, exige Header Auth y responde desde los nodos de respuesta', () => {
  const n = nodo(leer(), 'Webhook');
  assert.match(n.webhookId, UUID);
  assert.deepEqual(n.parameters, {
    httpMethod: 'POST',
    path: 'bitacora-despliegue',
    authentication: 'headerAuth',
    responseMode: 'responseNode',
    options: {},
  });
  assert.deepEqual(n.credentials, { httpHeaderAuth: { name: 'memos-webhook' } });
});

test('Config deja pasar el body y solo trae el marcador de la URL', () => {
  const p = nodo(leer(), 'Config').parameters;
  assert.deepEqual(Object.keys(p).sort(), ['assignments', 'includeOtherFields', 'options']);
  assert.equal(p.includeOtherFields, true, 'sin esto el body del webhook no llega a Validar');
  assert.deepEqual(p.options, {});
  assert.deepEqual(Object.keys(p.assignments), ['assignments']);
  const asig = p.assignments.assignments;
  assert.equal(asig.length, 1);
  assert.deepEqual({ name: asig[0].name, value: asig[0].value, type: asig[0].type }, {
    name: 'base_url', value: 'https://REEMPLAZAR.example.cl', type: 'string',
  });
});

test('Validar: AND estricto de las cuatro reglas, y acepta o rechaza los payloads esperados', () => {
  const p = nodo(leer(), 'Validar').parameters;
  assert.deepEqual(p.options, {});
  const c = p.conditions;
  assert.deepEqual(Object.keys(c).sort(), ['combinator', 'conditions', 'options']);
  assert.equal(c.combinator, 'and');
  assert.deepEqual(c.options, { caseSensitive: true, leftValue: '', typeValidation: 'strict', version: 2 });
  assert.equal(c.conditions.length, 4);
  for (const x of c.conditions) assert.deepEqual(x.operator, { type: 'string', operation: 'regex' }, x.id);
  // Evalúa las condiciones como lo hace n8n 1.64: la expresión da el texto y la regex se arma con
  // parseRegexPattern (packages/workflow/src/NodeParameters/FilterParameter.ts:189-199 del tag n8n@1.64.0).
  const parseRegexPattern = (pattern) => {
    const m = (pattern || '').match(new RegExp('^/(.*?)/([gimusy]*)$'));
    return m ? new RegExp(m[1], m[2]) : new RegExp((pattern || '').toString());
  };
  const pasa = (body) => c.conditions.every((x) =>
    parseRegexPattern(x.rightValue).test(new Function('$json', `return (${cuerpo(x.leftValue)});`)({ body })));
  const bueno = { proyecto: 'recordatorios', version: 'v1.2.3+b4', resultado: 'exito', enlace: 'https://ci.example.cl/run/42' };
  assert.equal(pasa(bueno), true, 'payload válido');
  assert.equal(pasa({ ...bueno, resultado: 'fallo' }), true, 'resultado fallo');
  assert.equal(pasa(null), false, 'body nulo: 400, no 5xx');
  assert.equal(pasa({}), false, 'body vacío');
  assert.equal(pasa({ ...bueno, resultado: 'ok' }), false, 'resultado fuera de la lista');
  assert.equal(pasa({ ...bueno, resultado: 'Exito' }), false, 'sensible a mayúsculas');
  assert.equal(pasa({ ...bueno, proyecto: 'mi proyecto' }), false, 'proyecto con espacio');
  assert.equal(pasa({ ...bueno, proyecto: 'a'.repeat(65) }), false, 'proyecto de 65');
  assert.equal(pasa({ ...bueno, proyecto: '#otra-etiqueta' }), false, 'proyecto con #');
  assert.equal(pasa({ ...bueno, version: 'v1\n#x' }), false, 'versión con salto de línea');
  assert.equal(pasa({ ...bueno, enlace: 'http://ci.example.cl/run/42' }), false, 'enlace sin https');
  assert.equal(pasa({ ...bueno, enlace: 'https://ci.example.cl/#frag' }), false, 'enlace con #');
  assert.equal(pasa({ ...bueno, enlace: 'https://ci.example.cl/[x](javascript:1)' }), false, 'enlace con markdown');
  assert.equal(pasa({ ...bueno, enlace: 'https://' + 'a'.repeat(501) }), false, 'enlace de más de 500');
  assert.equal(pasa({ ...bueno, proyecto: ['recordatorios'] }), false, 'proyecto como array');
  assert.equal(pasa({ ...bueno, enlace: ['https://a.cl', 'https://b.cl'] }), false, 'enlace como array');
  assert.equal(pasa({ ...bueno, version: 123 }), false, 'versión numérica');
});

test('Crear memo: POST a /api/v1/memos con Header Auth por nombre y una nota PRIVATE', () => {
  const n = nodo(leer(), 'Crear memo');
  assert.deepEqual(n.credentials, { httpHeaderAuth: { name: 'memos-api' } });
  const { jsonBody, ...resto } = n.parameters;
  assert.deepEqual(resto, {
    method: 'POST',
    url: "={{ 'https://' + $('Config').first().json.base_url.replace(/^[a-z][a-z0-9+.-]*:\\/\\//i, '') }}/api/v1/memos",
    authentication: 'genericCredentialType',
    genericAuthType: 'httpHeaderAuth',
    sendBody: true,
    contentType: 'json',
    specifyBody: 'json',
    options: {},
  });
  // La URL se arma siempre con https:// (el PAT nunca viaja en claro) y lee el nodo Config.
  const expr = cuerpo(n.parameters.url.slice(0, n.parameters.url.indexOf('/api/v1/memos')));
  const url = (u) => new Function('$', `return (${expr});`)((nombre) => {
    assert.equal(nombre, 'Config', 'la URL lee el nodo Config');
    return { first: () => ({ json: { base_url: u } }) };
  });
  assert.equal(url('http://memos.example.cl'), 'https://memos.example.cl');
  assert.equal(url('HTTPS://memos.example.cl'), 'https://memos.example.cl');
  assert.equal(url('memos.example.cl'), 'https://memos.example.cl');
  const body = { proyecto: 'recordatorios', version: 'v1.2.3', resultado: 'exito', enlace: 'https://ci.example.cl/run/42' };
  const memo = JSON.parse(new Function('$json', `return (${cuerpo(jsonBody)});`)({ body }));
  assert.deepEqual(memo, { content: '#despliegue recordatorios v1.2.3 exito\nhttps://ci.example.cl/run/42', visibility: 'PRIVATE' });
});

test('las respuestas son 201 {"ok":true} y 400 {"ok":false}, sin devolver la nota', () => {
  const w = leer();
  assert.deepEqual(nodo(w, 'Responder 201').parameters, { respondWith: 'json', responseBody: '{"ok":true}', options: { responseCode: 201 } });
  assert.deepEqual(nodo(w, 'Responder 400').parameters, { respondWith: 'json', responseBody: '{"ok":false}', options: { responseCode: 400 } });
});
```

**Paso 2 — rojo**, literal: `env -C $W bash $S/verificar.sh n8n-memos-r7 1 --rojo 'node --test --test-reporter=tap n8n/test/bitacora.test.mjs'`
→ exit=1 (9 `not ok`, por `ENOENT`: el JSON no existe).

**Paso 3 — workflow** `n8n/workflows/bitacora-despliegue.json`, literal (los `id` y `webhookId` son UUID fijos; el
`\\n` del `jsonBody` y las `\\/` de la URL son barras escapadas en JSON). Se copia con, literal:
`awk '/^```json$/{f=1;next} f&&/^```$/{exit} f' "$P" > $W/n8n/workflows/bitacora-despliegue.json`

```json
{
  "name": "bitacora-despliegue — Memos",
  "active": false,
  "settings": {
    "saveDataSuccessExecution": "none",
    "saveDataErrorExecution": "none",
    "saveManualExecutions": false,
    "saveExecutionProgress": false,
    "executionOrder": "v1"
  },
  "nodes": [
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b01",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2,
      "position": [
        0,
        0
      ],
      "webhookId": "5c1d9e2a-7b3f-4e8a-b6c4-2f0a1d3e5b77",
      "parameters": {
        "httpMethod": "POST",
        "path": "bitacora-despliegue",
        "authentication": "headerAuth",
        "responseMode": "responseNode",
        "options": {}
      },
      "credentials": {
        "httpHeaderAuth": {
          "name": "memos-webhook"
        }
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b02",
      "name": "Config",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        200,
        0
      ],
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "1",
              "name": "base_url",
              "value": "https://REEMPLAZAR.example.cl",
              "type": "string"
            }
          ]
        },
        "includeOtherFields": true,
        "options": {}
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b03",
      "name": "Validar",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2.2,
      "position": [
        400,
        0
      ],
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict",
            "version": 2
          },
          "conditions": [
            {
              "id": "proyecto",
              "leftValue": "={{ typeof ($json.body || {}).proyecto === 'string' ? $json.body.proyecto : '' }}",
              "rightValue": "^[A-Za-z0-9._-]{1,64}$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            },
            {
              "id": "version",
              "leftValue": "={{ typeof ($json.body || {}).version === 'string' ? $json.body.version : '' }}",
              "rightValue": "^[A-Za-z0-9._+-]{1,64}$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            },
            {
              "id": "resultado",
              "leftValue": "={{ typeof ($json.body || {}).resultado === 'string' ? $json.body.resultado : '' }}",
              "rightValue": "^(exito|fallo)$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            },
            {
              "id": "enlace",
              "leftValue": "={{ typeof ($json.body || {}).enlace === 'string' ? $json.body.enlace : '' }}",
              "rightValue": "^https://[^\\s<>()\\[\\]\"'#`]{1,500}$",
              "operator": {
                "type": "string",
                "operation": "regex"
              }
            }
          ],
          "combinator": "and"
        },
        "options": {}
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b04",
      "name": "Crear memo",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        600,
        0
      ],
      "parameters": {
        "method": "POST",
        "url": "={{ 'https://' + $('Config').first().json.base_url.replace(/^[a-z][a-z0-9+.-]*:\\/\\//i, '') }}/api/v1/memos",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "sendBody": true,
        "contentType": "json",
        "specifyBody": "json",
        "jsonBody": "={{ JSON.stringify({ content: '#despliegue ' + $json.body.proyecto + ' ' + $json.body.version + ' ' + $json.body.resultado + '\\n' + $json.body.enlace, visibility: 'PRIVATE' }) }}",
        "options": {}
      },
      "credentials": {
        "httpHeaderAuth": {
          "name": "memos-api"
        }
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b05",
      "name": "Responder 201",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.1,
      "position": [
        800,
        0
      ],
      "parameters": {
        "respondWith": "json",
        "responseBody": "{\"ok\":true}",
        "options": {
          "responseCode": 201
        }
      }
    },
    {
      "id": "0b6f3c1e-6a2d-4c0b-9a51-1d2e3f4a5b06",
      "name": "Responder 400",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.1,
      "position": [
        600,
        200
      ],
      "parameters": {
        "respondWith": "json",
        "responseBody": "{\"ok\":false}",
        "options": {
          "responseCode": 400
        }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [
        [
          {
            "node": "Config",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Config": {
      "main": [
        [
          {
            "node": "Validar",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Validar": {
      "main": [
        [
          {
            "node": "Crear memo",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Responder 400",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Crear memo": {
      "main": [
        [
          {
            "node": "Responder 201",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

**Paso 4 — rojo por mutación** (prueba que el test detecta una nota pública), literal:
`env -C $W bash $S/verificar.sh n8n-memos-r7 1 --rojo 'd=$(mktemp -d) && trap "rm -rf $d" EXIT && cp -r n8n "$d"/ && sed -i "s/visibility: .PRIVATE./visibility: \x27PUBLIC\x27/" "$d"/n8n/workflows/bitacora-despliegue.json && grep -q "PUBLIC" "$d"/n8n/workflows/bitacora-despliegue.json && node --test --test-reporter=tap "$d"/n8n/test/bitacora.test.mjs > "$d"/salida.txt 2>&1; rc=$?; cat "$d"/salida.txt; [ "$rc" -eq 1 ] && grep -q "^not ok .* - Crear memo" "$d"/salida.txt && grep -q "^# pass 8$" "$d"/salida.txt && grep -q "^# fail 1$" "$d"/salida.txt && exit 1; exit 0'`
→ `verificar.sh` sale 0 y el bloque registra `exit=1` (el `node --test` de la copia falla **solo** en el test «Crear memo»: `# pass 8`, `# fail 1`).

**Paso 5 — verde**, literal:
`env -C $W bash $S/verificar.sh n8n-memos-r7 1 'node --test --test-reporter=tap n8n/test/bitacora.test.mjs && python3 -m json.tool n8n/workflows/bitacora-despliegue.json > /dev/null'`
→ exit=0 (`# pass 9`, `# fail 0`).

**Commit**: `git -C $W add n8n/test/bitacora.test.mjs n8n/workflows/bitacora-despliegue.json` y
`git -C $W commit --only -m "feat(n8n): bitácora de despliegues en Memos por webhook validado, nota privada" -- n8n/test/bitacora.test.mjs n8n/workflows/bitacora-despliegue.json`

## Tarea 2: CI que corre el test (acciones fijadas por SHA) y README

**Archivos nuevos**: `.github/workflows/n8n.yml`, `n8n/README.md`. Nada más.

**Paso 1**: `env -C $W bash $S/verificar.sh n8n-memos-r7 2 'python3 -c "import yaml"'` debe salir 0; si no, `bloqueo.md` y PARA (un `ModuleNotFoundError` no es
un rojo válido).

**Paso 2 — rojo** (no hay CI), literal:
`env -C $W bash $S/verificar.sh n8n-memos-r7 2 --rojo 'python3 -c "import os,sys,yaml; p=\".github/workflows/n8n.yml\"; sys.exit(1) if not os.path.exists(p) else None; d=yaml.safe_load(open(p)); s=d[\"jobs\"][\"contrato\"][\"steps\"]; ok=d.get(\"permissions\")=={\"contents\":\"read\"} and [x.get(\"uses\") for x in s[:2]]==[\"actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683\",\"actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020\"] and s[0].get(\"with\")=={\"persist-credentials\":False} and str(s[1][\"with\"][\"node-version\"])==\"22\" and s[2].get(\"run\")==\"node --test n8n/test/bitacora.test.mjs\" and len(s)==3 and all(d.get(True,{}).get(e,{}).get(\"paths\")==[\"n8n/**\",\".github/workflows/n8n.yml\"] for e in (\"push\",\"pull_request\")) and not any(\"if\" in x or \"continue-on-error\" in x for x in s); sys.exit(0 if ok else 1)"'`
→ exit=1.

**Paso 3 — `.github/workflows/n8n.yml`**, se copia con, literal:
`mkdir -p $W/.github/workflows && awk '/^```yaml$/{f=1;next} f&&/^```$/{exit} f' "$P" > $W/.github/workflows/n8n.yml`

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
      - run: node --test n8n/test/bitacora.test.mjs
```

**Paso 4 — `n8n/README.md`**, literal (no lleva test: decisión de César; lo comprueba el revisor):
Se copia con, literal: `awk '/^~~~~markdown$/{f=1;next} f&&/^~~~~$/{exit} f' "$P" > $W/n8n/README.md`

~~~~markdown
# Workflow n8n del kit hefesto-notas-memos-supabase

Un workflow para importar en el n8n **del cliente**: registra en Memos 0.31.0 una nota privada por cada despliegue que
informe un sistema externo (caso inicial de `docs/INTEGRACIONES.md`). Hefesto no aloja n8n para el cliente.

## Qué hace

| workflow | disparador → acción |
|---|---|
| `bitacora-despliegue.json` | Webhook POST autenticado → valida el payload → `POST /api/v1/memos` con visibilidad `PRIVATE` y etiqueta `#despliegue` → responde 201 `{"ok":true}`; si el payload no valida, 400 `{"ok":false}` |

## Endpoints y eventos

| endpoint/evento | URL de la doc oficial de la app | versión |
|---|---|---|
| `POST /api/v1/memos` (CreateMemo, cuerpo `{content, visibility}`, auth `Authorization: Bearer`; no pagina) | https://github.com/usememos/memos/blob/v0.31.0/proto/api/v1/memo_service.proto | Memos 0.31.0 |
| webhook bitacora-despliegue (POST, cabecera de memos-webhook) | — (lo expone n8n) | payload `{proyecto, version, resultado, enlace}` |

Autenticación de Memos verificada en `server/auth/extract.go` y `server/auth/token.go` de la etiqueta
`v0.31.0`: acepta un Personal Access Token (prefijo `memos_pat_`) en `Authorization: Bearer`.

## Contrato del payload (lo valida el nodo IF «Validar», todas las reglas a la vez)

Los cuatro campos deben ser **texto** (un número o una lista dan 400).

- `proyecto`: `^[A-Za-z0-9._-]{1,64}$`
- `version`: `^[A-Za-z0-9._+-]{1,64}$`
- `resultado`: `^(exito|fallo)$`
- `enlace`: `` ^https://[^\s<>()\[\]"'#`]{1,500}$ ``

Ejemplo: `{"proyecto": "portal", "version": "1.4.2", "resultado": "exito", "enlace": "https://ci.example.cl/runs/42"}`.
La nota queda como `#despliegue portal 1.4.2 exito` y, en la línea siguiente, el enlace. Las reglas impiden saltos de
línea, etiquetas falsas (ningún campo admite `#`), enlaces que no sean `https://` y textos enormes en la nota. No envíes credenciales ni datos
personales en el payload.

## Respuestas y reintentos

- 201 `{"ok":true}`: nota creada. No devuelve la nota.
- 400 `{"ok":false}`: payload inválido. No reintentar sin corregirlo.
- 403: cabecera de `memos-webhook` ausente o incorrecta (la responde n8n).
- 5xx: falló Memos o n8n. El emisor debe reintentar con espera creciente (por ejemplo 1, 5 y 15 minutos). Un reintento
  puede duplicar la nota si Memos la creó y la respuesta se perdió: los duplicados y reintentos los gestiona el emisor
  (`docs/INTEGRACIONES.md`).

## Credenciales (se reasignan tras importar: el JSON las trae solo por nombre)

- `memos-api` — tipo **Header Auth** (`httpHeaderAuth`; n8n 1.64 no trae «Bearer Auth»). Nombre de cabecera
  `Authorization`; valor `Bearer memos_pat_…`, con un Personal Access Token de una
  **cuenta dedicada** de Memos que no sea administradora, creado en la configuración de esa cuenta (tokens de acceso personales). Si la
  versión instalada permite fijar vencimiento, fíjalo y rota el token antes de que venza; rótalo también al cambiar de
  responsable. Riesgo: quien tenga el token puede crear y leer las notas de esa cuenta.
- `memos-webhook` — tipo **Header Auth** (`httpHeaderAuth`). Nombre de cabecera, por ejemplo `X-Hefesto-Token`; valor
  generado con `openssl rand -hex 32` y guardado solo en n8n y en el gestor de secretos del emisor. Rótalo si se filtra.

## Qué reemplazar tras importar

- Nodo `Config`: `base_url` = la URL de tu Memos (sin barra final), en lugar de `https://REEMPLAZAR.example.cl`. El nodo
  `Crear memo` la usa siempre con `https://` (quita cualquier esquema que traiga): el token nunca viaja en claro, y si tu
  Memos no tiene HTTPS la llamada falla y la informa el workflow de errores.
- Asigna las dos credenciales a sus nodos y copia la URL de producción del Webhook al emisor.
- Asigna `settings.errorWorkflow` (Settings del workflow → Error workflow) a tu workflow de errores: así te enteras de
  los 5xx. Doc: https://docs.n8n.io/flow-logic/error-handling/
- Limita las peticiones a la URL del webhook en el proxy inverso de tu n8n (por ejemplo, unas pocas por minuto por
  IP): el webhook es público y solo lo protege la cabecera de `memos-webhook`.
- Activa el workflow.

## Prueba de aceptación (manual, tras activar)

1. Envía un payload válido: respuesta 201 y una nota `#despliegue` privada en la cuenta dedicada.
2. Inicia sesión con **otro usuario** de Memos: la nota no se ve (visibilidad `PRIVATE`).
3. Envía `resultado: "ok"` o un enlace `http://`: respuesta 400 y ninguna nota nueva.
4. Envía sin la cabecera: respuesta 403.

## Retención de ejecuciones (requisito)

Los workflows no guardan ejecuciones (`saveDataSuccessExecution` y `saveDataErrorExecution` en `none`, y
`saveExecutionProgress` en `false`: el progreso a medias también llevaría las cabeceras con el token). Si para depurar
activas temporalmente «Save failed production executions», la instancia de n8n debe tener:

```
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168
```

(168 horas = 7 días; doc: https://docs.n8n.io/hosting/scaling/execution-data/). Vuelve a apagarla al terminar: una
ejecución guardada contiene el payload y las cabeceras, incluido el token de `memos-webhook`: rótalo después de
depurar.

## Nodos y versión mínima

Escritos para **n8n >= 1.64** (evidencia: el paquete `n8n-nodes-base@1.64.0` declara estas `typeVersion`).

| nodo | typeVersion | URL docs.n8n.io |
|---|---|---|
| `n8n-nodes-base.webhook` | 2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/ |
| `n8n-nodes-base.set` | 3.4 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/ |
| `n8n-nodes-base.if` | 2.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/ |
| `n8n-nodes-base.httpRequest` | 4.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/ |
| `n8n-nodes-base.respondToWebhook` | 1.1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook/ |

## Descartados

Ninguno.

## Licencia

Los JSON se importan en el n8n del cliente. n8n se distribuye con la Sustainable Use License: Hefesto no aloja n8n
para el cliente.
~~~~

**Paso 5 — verde**, literal:
`env -C $W bash $S/verificar.sh n8n-memos-r7 2 'python3 -c "import os,sys,yaml; p=\".github/workflows/n8n.yml\"; sys.exit(1) if not os.path.exists(p) else None; d=yaml.safe_load(open(p)); s=d[\"jobs\"][\"contrato\"][\"steps\"]; ok=d.get(\"permissions\")=={\"contents\":\"read\"} and [x.get(\"uses\") for x in s[:2]]==[\"actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683\",\"actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020\"] and s[0].get(\"with\")=={\"persist-credentials\":False} and str(s[1][\"with\"][\"node-version\"])==\"22\" and s[2].get(\"run\")==\"node --test n8n/test/bitacora.test.mjs\" and len(s)==3 and all(d.get(True,{}).get(e,{}).get(\"paths\")==[\"n8n/**\",\".github/workflows/n8n.yml\"] for e in (\"push\",\"pull_request\")) and not any(\"if\" in x or \"continue-on-error\" in x for x in s); sys.exit(0 if ok else 1)" && test -s n8n/README.md && node --test --test-reporter=tap n8n/test/bitacora.test.mjs'` → exit=0.

**Commit**: `git -C $W add .github/workflows/n8n.yml n8n/README.md` y
`git -C $W commit --only -m "ci(n8n): corre el test del workflow de bitácora y documenta su importación" -- .github/workflows/n8n.yml n8n/README.md`

## Tarea final

1. `env -C $W bash $S/verificar.sh n8n-memos-r7 final 'command -v red-team-fuzzer && command -v universal-pattern-detector'` → exit 0.
2. `env -C $W bash $S/verificar.sh n8n-memos-r7 final 'red-team-fuzzer --base 3ad6c3f .'` → exit 0.
3. `env -C $W bash $S/verificar.sh n8n-memos-r7 final 'universal-pattern-detector --with-semgrep --base 3ad6c3f .'` → exit 0.
4. `env -C $W bash $S/verificar.sh n8n-memos-r7 final 'node --test --test-reporter=tap n8n/test/bitacora.test.mjs && test -z "$(git status --short --untracked-files=all)"'` → exit 0.
5. `env -C $W bash $S/verificar.sh n8n-memos-r7 final '! git log 3ad6c3f..HEAD --format=%B%an%ae | grep -iE "co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini"'` → exit 0.
Salida 1 de un escáner = hallazgo; cualquier otra distinta de 0 = error de entorno; ambas a `bloqueo.md` y PARA.

Arquitecto (no el constructor): `revisar` con Opus (`ARQUITECTO_CADENA=claude`), como fija el brief de César de esta
tanda (`/tmp/claude-1000/s/077576683779/scratchpad/brief-construir.md`, 10-dic: revisar con
`CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus ARQUITECTO_CADENA=claude`; Opus no es revisión provisional, así que no hay `confirmar`). Tras APROBADO, la publicación la hace **el arquitecto**, no el constructor (orden del coordinador del 10-dic: «PR a
develop; si el remoto no tiene develop, crearlo desde main»):
1. `git -C $W rm --cached -q .superpowers/minimax/n8n-memos/plan.md` y
   `git -C $W commit --only -m "chore: saca del árbol el plan viejo de n8n-memos (los planes no se versionan)" -- .superpowers/minimax/n8n-memos/plan.md`.
2. Intentar `git -C $W push hefesto refs/remotes/hefesto/main:refs/heads/develop` (crear `develop` desde `main`). Si el hook
   lo rechaza, no se rodea: la base del PR pasa a ser `main` y se reporta para que César cree `develop`.
3. `git -C $W push -u hefesto feature/n8n-workflows` (refspec explícito; nunca `git push` sin refspec, porque el
   upstream heredado apunta a `main`) y comprobar con `git -C $W rev-parse --abbrev-ref @{u}` que da `hefesto/feature/n8n-workflows`.
4. `gh pr create -R Hefesto-spa/hefesto-notas-memos-supabase --base <develop|main> --head feature/n8n-workflows --title "feat(n8n): bitácora de despliegues en Memos por webhook validado" --body-file <archivo>`
   (cuerpo en español, sin atribución a IA, termina con «Sin merge: decide César.») y `gh pr checks <n> --watch`
   (código de salida real). **Sin merge.**

## Fuera de alcance

- `n8n/kit.json` (contrato común de los kits n8n): slug `n8n-memos-kit-json`.
- Probar el workflow contra un n8n y un Memos reales (prueba de aceptación del README): slug `n8n-memos-e2e`.
- Deduplicar notas por id de despliegue (`memo_id`): lo gestiona el emisor (`docs/INTEGRACIONES.md:4`).

PLAN_LISTO
