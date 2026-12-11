# Plan — cierre de los workflows n8n del kit hefesto-activos-snipeit-mariadb (`n8n-snipeit-r7`)

> 10-dic-2026. Arquitecto: Claude Opus (carril c11). Constructor: subagente `implementador-tdd` (Sonnet). Crítica y
> revisión: solo Claude (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`). Excepción decidida por César el 10-dic para
> esta tanda de carriles («solo Claude Opus + modelos baratos, máximos subagentes»): MiniMax sin saldo y Copilot/Codex
> fuera de la cadena hoy; por eso construye un subagente Sonnet y revisa Opus. Worktree `/home/cesar/ai-worktrees/n8n-snipeit`,
> rama `feature/n8n-workflows`, HEAD de partida `a031281`. Reemplaza al r6 (generado por plantilla, nunca sellado): este
> plan trae **todos los archivos literales**, ya probados por el arquitecto en una copia fuera del repo (29/29 en verde).

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic) sobre HEAD `a031281` (7 commits sobre `develop` `08b416e`, 4 commits detrás de `hefesto/develop`):

- Lo construido en r1-r4 (sellados con crítica omitida, sin revisión): `n8n/kit.json`, `n8n/README.md`,
  `n8n/test/workflows.test.mjs` (contrato r4), `n8n/workflows/garantia-por-vencer.json`,
  `n8n/workflows/devolucion-atrasada.json` y el paso de CI en `.github/workflows/ci.yml:21-25`.
- Con el **contrato r6** (test literal de abajo, el de la plantilla convergida) en una copia del kit:
  `node --test n8n/test/workflows.test.mjs` → `# pass 17`, `# fail 9`. Fallas:
  1. `kit.json` sin `clase` por aviso (`n8n/kit.json:8-17`): «clase inválida en garantia-por-vencer.json: undefined».
  2. `settings.saveDataErrorExecution` ausente en ambos workflows (`n8n/workflows/*.json:286-290`).
  3. Deduplicación por **fecha** (`"logic": "removeItemsUpToStoredDate"`, `n8n/workflows/garantia-por-vencer.json:182`,
     `n8n/workflows/devolucion-atrasada.json:182`): pierde avisos de activos con fecha anterior a la última guardada,
     y el contrato r6 solo permite dedupe entre ejecuciones en clase `nuevo`.
  4. El correo lee `asset_tag` y `model.name` (`n8n/workflows/garantia-por-vencer.json:198,200`,
     `n8n/workflows/devolucion-atrasada.json:198,200`): fuera de la lista blanca (Ley 21.719).
  5. README sin la línea literal `EXECUTIONS_DATA_MAX_AGE=<horas>` (`n8n/README.md:68` dice «un EXECUTIONS_DATA_MAX_AGE corto»).
  6. CI: «checkout, setup-node y el test en la misma lista de steps». Causa: el paso de checkout empieza con
     `- name:` y el `uses: actions/checkout@v4` queda con sangría 8 (`.github/workflows/ci.yml:16-17`), mientras
     `- uses: actions/setup-node@v4` tiene sangría 6 (`ci.yml:21`). El test mide la sangría en la línea del `uses:`.
     Se corrige poniendo `uses:` primero en ese mismo paso (YAML equivalente, mismo paso, mismo `with`).
- Objeción abierta de la crítica r5 (`.superpowers/minimax/n8n-snipeit-r5/critica-otra-casa.md`, Copilot cuenta 3):
  «[FONDO] se permite incluir `estado` en el correo sin advertir que Snipe-IT devuelve el nombre de una etiqueta de
  estado configurable». **Resolución:** el correo no lleva estado, ni etiqueta, ni modelo: solo id de activo, fecha,
  conteo y enlace al panel (Tarea 2).
- `kit.json` del r6 omitía `snipeit-smtp`, pero el test exige que la credencial del `emailSend` esté declarada:
  este plan la mantiene (`"credenciales": ["snipeit-api", "snipeit-smtp"]`).
- Diseño nuevo (clase `estado`, resumen periódico): `Cron diario → Config → Listar activos (HTTP, paginado, tope 50×100)
  → Separar activos (Split Out rows) → Filtrar → Fecha por activo (Set: fecha_activo = "<fecha> (activo <id>)")
  → Resumir (Aggregate fecha_activo → fechas_activos) → Enviar aviso`. Sin ítems tras el filtro, n8n no ejecuta los
  nodos siguientes: no hay correo vacío. El parámetro del Aggregate (`fieldsToAggregate.fieldToAggregate[]` con
  `renameField`/`outputFieldName`) está confirmado en el código del nodo (`Aggregate.node.ts`, vía context7).
- La paginación tiene tope (5000 activos): el correo siempre advierte que el resumen puede estar incompleto si el
  inventario es mayor y enlaza al panel (`Config.tope_activos`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son workflows declarativos de n8n (JSON) y un test de contrato; no hay código de aplicación donde aplicar un patrón.

## Reglas para el constructor

- Trabaja **solo** en `/home/cesar/ai-worktrees/n8n-snipeit`, siempre con `git -C <ruta>` / `env -C <ruta>`; nada de `cd`.
- Los archivos de este plan son **literales**: cópialos byte a byte, sin la línea de apertura y la de cierre del bloque
  exterior (tres backticks, o cuatro en el README); los bloques interiores (el de `EXECUTIONS_DATA_*` en el README) se
  copian tal cual. No «mejores» nada. Si un test resulta contradictorio con un archivo literal, **para y reporta**: no
  cambies el test ni el plan.
- TDD: la Tarea 1 primero registra el **rojo** con `verificar.sh … 1 --rojo`; luego la Tarea 2 registra el verde.
- Verificación solo con `verificar.sh` (nunca `tee`, nunca editar `verificacion.txt`, que es de solo anexar).
- Un commit por tarea, con el mensaje literal dado: `git -C /home/cesar/ai-worktrees/n8n-snipeit -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Archivos nuevos: `git -C /home/cesar/ai-worktrees/n8n-snipeit add -- <ruta>` antes. Todos los `verificar.sh` van con
  `env -C /home/cesar/ai-worktrees/n8n-snipeit` (ya escritos así abajo). Sin atribución a IA (ni `Co-Authored-By`), sin `--no-verify`, sin
  `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, sin subir `CARGA_MAX`.
- Prohibido: Docker, `gh`, push, merge, `git reset --hard`, borrar ramas o worktrees, tocar `.superpowers/` salvo lo que escribe `verificar.sh`.

## Tarea 1 — Contrato r6: test y `kit.json` (rojo)

**Pasos**

1. Reemplazar entero `n8n/test/workflows.test.mjs` por el literal de abajo: el contrato r6 de la plantilla sin cambios
   más, al final, un bloque «Específico del kit Snipe-IT» con tres tests (crítica Opus r7: el Set intermedio no puede
   arrastrar datos personales al correo; `tope_activos` tiene que coincidir con `maxRequests × limit`;
   `Resumir` produce exactamente `fechas_activos` y el correo lee solo ese campo).
   Por qué: es el contrato convergido de la tanda A; el actual (r4) acepta dedupe por fecha y `asset_tag` en el correo.
2. Reemplazar entero `n8n/kit.json` por el literal de abajo (agrega `clase: estado` a los dos avisos y las
   descripciones sin etiqueta ni modelo; conserva `snipeit-smtp`).
3. Registrar el rojo (los workflows actuales aún no cumplen).

`n8n/kit.json`:

```json
{
  "kit": "hefesto-activos-snipeit-mariadb",
  "app": "Snipe-IT v8.8.0 (snipe/snipe-it) + MariaDB 11.4",
  "credenciales": [
    "snipeit-api",
    "snipeit-smtp"
  ],
  "workflows": [
    {
      "archivo": "garantia-por-vencer.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario 08:00 -> resumen con ids de activo y fecha de vencimiento"
    },
    {
      "archivo": "devolucion-atrasada.json",
      "tipo": "aviso",
      "clase": "estado",
      "descripcion": "cron diario -> resumen con ids de activo y fecha, sin datos del usuario asignado"
    }
  ]
}
```

`n8n/test/workflows.test.mjs`:

```js
// Contrato de los workflows n8n del kit (Hefesto). Corre con `node --test n8n/test/workflows.test.mjs`, sin dependencias.
// Los workflows se entregan para importar en el n8n del cliente: deben ser deterministas, inactivos al importar,
// sin secretos y sin guardar datos de ejecuciones exitosas (Ley 21.719: minimización).
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync, readdirSync } from 'node:fs';
import { join, dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = join(dirname(fileURLToPath(import.meta.url)), '..');
const kit = JSON.parse(readFileSync(join(raiz, 'kit.json'), 'utf8'));
const dirWf = join(raiz, 'workflows');
const archivos = readdirSync(dirWf).filter((f) => f.endsWith('.json')).sort();
const leer = (f) => JSON.parse(readFileSync(join(dirWf, f), 'utf8'));
const meta = (f) => kit.workflows.find((w) => w.archivo === f) ?? {};
const usadas = new Set(archivos.flatMap((f) => leer(f).nodes.flatMap((n) => Object.values(n.credentials ?? {}).map((c) => c.name))));

const CLASES = ['nuevo', 'estado', 'salud', 'evento'];
const DISPARADOR = /^n8n-nodes-base\.(scheduleTrigger|webhook|cron|executeWorkflowTrigger|errorTrigger)$/;
// Alcanzables desde un conjunto de nodos por cualquier salida de connections.main.
const alcanzables = (w, desde, bloqueados = new Set()) => {
  const vistos = new Set(desde);
  const cola = [...desde];
  while (cola.length) {
    for (const rama of w.connections?.[cola.shift()]?.main ?? []) {
      for (const c of rama ?? []) if (!vistos.has(c.node) && !bloqueados.has(c.node)) { vistos.add(c.node); cola.push(c.node); }
    }
  }
  return vistos;
};
// Lista BLANCA de campos que un correo puede leer de los ítems (Ley 21.719). Los campos de Config no cuentan.
const CAMPO_PERMITIDO =
  /^(id|ids|uuid|code|codigo|number|numero|status|state|estado|severity|severidad|tipo|evento|event|count|conteo|cantidad|total|[a-z_]*_(id|ids|count|at|date|fecha)|(fecha|date|hora|due|vence|expires)[a-z_]*|enlace[a-z_]*|panel[a-z_]*)$/i;
// Lista BLANCA de tipos de nodo: ninguno guarda estado fuera de Remove Duplicates (ni bases, ni planillas, ni archivos).
const TIPOS_PERMITIDOS = new Set(['scheduleTrigger', 'webhook', 'set', 'httpRequest', 'splitOut', 'filter', 'if', 'switch',
  'removeDuplicates', 'aggregate', 'limit', 'sort', 'merge', 'dateTime', 'emailSend', 'wait', 'respondToWebhook', 'noOp',
  'stickyNote'].map((x) => `n8n-nodes-base.${x}`));
const TIPOS_PROHIBIDOS =
  /(^n8n-nodes-base\.(code|function|functionItem|executeCommand|ssh|readWriteFile|readBinaryFile|writeBinaryFile|localFileTrigger)$)|langchain|openAi|anthropic|mistral|gemini|ollama/i;
const SECRETOS = [
  /-----BEGIN [A-Z ]*PRIVATE KEY-----/,
  /\b(sk|pk|rk)_(live|test)_[A-Za-z0-9]{6,}/,
  /\bgh[pousr]_[A-Za-z0-9]{20,}/,
  /\bxox[abpr]-[A-Za-z0-9-]{10,}/,
  /\bBearer\s+[A-Za-z0-9._~+/-]{12,}/,
  /"(password|passwd|secret|token|api[_-]?key|apikey|access[_-]?token)"\s*:\s*"(?!=)[^"]{6,}"/i,
];

test('kit.json describe el kit y lista exactamente los workflows de la carpeta', () => {
  assert.equal(typeof kit.kit, 'string');
  assert.ok(kit.kit.length > 0);
  assert.ok(Array.isArray(kit.workflows) && kit.workflows.length > 0, 'kit.json sin workflows');
  assert.ok(Array.isArray(kit.credenciales), 'kit.json sin lista de credenciales');
  for (const w of kit.workflows) {
    assert.match(w.archivo, /^[a-z0-9][a-z0-9-]*\.json$/, `nombre de archivo inválido: ${w.archivo}`);
    assert.ok(['aviso', 'sincronizacion'].includes(w.tipo), `tipo inválido en ${w.archivo}: ${w.tipo}`);
    assert.ok(typeof w.descripcion === 'string' && w.descripcion.length > 10, `sin descripción: ${w.archivo}`);
    // clase de aviso: nuevo (ítem creado, id numérico creciente), estado (resumen periódico), salud (chequeo con
    // reintento) o evento (webhook entrante). Una sincronización no lleva clase.
    if (w.tipo === 'aviso') assert.ok(CLASES.includes(w.clase), `clase inválida en ${w.archivo}: ${w.clase}`);
    else assert.equal(w.clase, undefined, `${w.archivo}: una sincronización no lleva clase`);
  }
  assert.deepEqual(kit.workflows.map((w) => w.archivo).sort(), archivos);
  for (const c of kit.credenciales) assert.ok(usadas.has(c), `credencial declarada y no usada: ${c}`);
});

for (const archivo of archivos) {
  test(`${archivo}: forma importable, inactivo y sin guardar ejecuciones exitosas`, () => {
    const w = leer(archivo);
    assert.equal(typeof w.name, 'string');
    assert.ok(w.name.startsWith(archivo.replace(/\.json$/, '')), `name debe empezar por el nombre del archivo: ${w.name}`);
    assert.ok(Array.isArray(w.nodes) && w.nodes.length >= 2, 'nodes vacío');
    assert.equal(typeof w.connections, 'object');
    assert.equal(w.active, false);
    assert.equal(w.settings?.saveDataSuccessExecution, 'none');
    assert.equal(w.settings?.saveDataErrorExecution, 'none', 'saveDataErrorExecution: none (minimización por defecto; el errorWorkflow igual recibe el mensaje y el nodo)');
    assert.equal(w.settings?.executionOrder, 'v1');
    assert.equal(w.settings?.saveManualExecutions, false);
    assert.ok(!w.pinData || Object.keys(w.pinData).length === 0, 'pinData con datos');
    assert.ok(w.staticData == null, 'staticData exportado');
    assert.equal(w.meta?.instanceId, undefined, 'meta.instanceId de una instancia');
    const nombres = w.nodes.map((n) => n.name);
    assert.equal(new Set(nombres).size, nombres.length, 'nombres de nodo repetidos');
    for (const origen of Object.keys(w.connections)) assert.ok(nombres.includes(origen), `conexión desde nodo inexistente: ${origen}`);
    for (const salidas of Object.values(w.connections)) {
      for (const rama of salidas.main ?? []) for (const c of rama ?? []) assert.ok(nombres.includes(c.node), `conexión a nodo inexistente: ${c.node}`);
    }
  });

  test(`${archivo}: grafo conectado desde un disparador y el aviso llega a un correo`, () => {
    const w = leer(archivo);
    const nodos = w.nodes.filter((n) => n.type !== 'n8n-nodes-base.stickyNote');
    const disparadores = nodos.filter((n) => DISPARADOR.test(n.type)).map((n) => n.name);
    assert.equal(disparadores.length, 1, `debe haber exactamente un disparador (hay ${disparadores.length})`);
    const vistos = alcanzables(w, disparadores);
    for (const n of nodos) assert.ok(vistos.has(n.name), `${n.name}: nodo suelto, no se alcanza desde el disparador`);
    if (meta(archivo).tipo === 'aviso') {
      const correos = nodos.filter((n) => n.type === 'n8n-nodes-base.emailSend');
      assert.ok(correos.length > 0, 'un aviso necesita un nodo emailSend');
      if (meta(archivo).clase !== 'evento') assert.ok(nodos.some((n) => n.type === 'n8n-nodes-base.httpRequest'), 'un aviso por cron consulta la API con HTTP Request');
    }
    if (meta(archivo).clase === 'salud') {
      assert.ok(nodos.some((n) => n.type === 'n8n-nodes-base.wait'), 'salud: falta el Wait del reintento');
      assert.ok(nodos.filter((n) => n.onError === 'continueErrorOutput').length >= 2, 'salud: dos chequeos con continueErrorOutput');
    }
  });

  test(`${archivo}: sin nodos de código, de shell, de archivos locales ni de IA`, () => {
    for (const n of leer(archivo).nodes) {
      assert.doesNotMatch(n.type, TIPOS_PROHIBIDOS, `${n.name} (${n.type})`);
      assert.ok(TIPOS_PERMITIDOS.has(n.type), `${n.name}: tipo ${n.type} fuera de la lista blanca (nada guarda estado fuera de Remove Duplicates)`);
    }
  });

  test(`${archivo}: credenciales solo por nombre declarado en kit.json`, () => {
    for (const n of leer(archivo).nodes) {
      for (const [tipo, ref] of Object.entries(n.credentials ?? {})) {
        assert.deepEqual(Object.keys(ref), ['name'], `${n.name}: la credencial ${tipo} va solo por nombre`);
        assert.ok(kit.credenciales.includes(ref.name), `${n.name}: credencial no declarada «${ref.name}»`);
      }
    }
  });

  test(`${archivo}: los errores no se tragan`, () => {
    const w = leer(archivo);
    for (const n of w.nodes) {
      assert.notEqual(n.continueOnFail, true, `${n.name}: continueOnFail`);
      // continueErrorOutput solo si la salida de error (main[1]) está conectada: el error se maneja, no se traga.
      const salidaError = w.connections?.[n.name]?.main?.[1] ?? [];
      assert.ok(
        n.onError === undefined || n.onError === 'stopWorkflow' || (n.onError === 'continueErrorOutput' && salidaError.length > 0),
        `${n.name}: onError ${n.onError}${n.onError === 'continueErrorOutput' ? ' sin la salida de error conectada' : ''}`,
      );
      if (n.onError === 'continueErrorOutput') {
        const destino = [...alcanzables(w, salidaError.map((c) => c.node))].map((x) => w.nodes.find((y) => y.name === x)?.type);
        assert.ok(destino.some((ty) => ['n8n-nodes-base.wait', 'n8n-nodes-base.emailSend', 'n8n-nodes-base.respondToWebhook'].includes(ty)),
          `${n.name}: la salida de error tiene que llegar a un Wait (reintento), a un correo o a una respuesta del webhook`);
      }
      assert.notEqual(n.parameters?.options?.response?.response?.neverError, true, `${n.name}: neverError`);
    }
  });

  test(`${archivo}: HTTP con credencial, sin auth a mano en cabeceras ni query`, () => {
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      assert.ok(['genericCredentialType', 'predefinedCredentialType'].includes(n.parameters?.authentication), `${n.name}: sin credencial`);
      assert.ok(Object.keys(n.credentials ?? {}).length > 0, `${n.name}: sin credencial`);
      for (const c of Object.values(n.credentials ?? {})) assert.match(c.name, /-api$/, `${n.name}: el HTTP usa la credencial <kit>-api, no ${c.name}`);
      assert.doesNotMatch(String(n.parameters?.url ?? ''), /[?&](token|api_?key|apikey|key|auth|access_token|password|secret)=/i, `${n.name}: credencial en la query de la URL`);
      const params = [...(n.parameters?.headerParameters?.parameters ?? []), ...(n.parameters?.queryParameters?.parameters ?? [])];
      for (const p of params) assert.doesNotMatch(String(p.name ?? ''), /token|auth|key|secret|passw/i, `${n.name}: ${p.name} a mano`);
      const pag = n.parameters?.options?.pagination;
      if (pag) {
        const conf = pag.pagination ?? pag;
        assert.equal(conf.limitPagesFetched, true, `${n.name}: paginación sin tope`);
        assert.ok(Number(conf.maxRequests) > 0 && Number(conf.maxRequests) <= 50, `${n.name}: maxRequests entre 1 y 50`);
      }
      if (meta(archivo).tipo === 'aviso' && !/^(Login|Publicar|RPC)/.test(n.name)) {
        assert.ok([undefined, 'GET'].includes(n.parameters?.method), `${n.name}: un aviso solo lee (GET); login/publicación/RPC se nombran Login…/Publicar…/RPC…`);
      }
    }
  });

  test(`${archivo}: correos minimizados (Ley 21.719)`, () => {
    const texto = readFileSync(join(dirWf, archivo), 'utf8');
    for (const m of texto.matchAll(/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g)) assert.equal(m[0], 'REEMPLAZAR@example.cl', `correo literal: ${m[0]}`);
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
      assert.ok(Object.values(n.credentials ?? {}).some((c) => c.name.endsWith('-smtp')), `${n.name}: sin credencial -smtp`);
      if (meta(archivo).aviso_al_titular) assert.match(String(n.parameters?.toEmail ?? ''), /^=\{\{\s*\$json\.[A-Za-z_]*email\s*\}\}$/i, `${n.name}: toEmail del titular es exactamente {{ $json.<campo>email }}`);
      else assert.match(String(n.parameters?.toEmail ?? ''), /^=\{\{\s*\$\(['"]Config['"]\)\.(item|first\(\))\.json\.aviso_para\s*\}\}$/, `${n.name}: toEmail es exactamente {{ $('Config').first().json.aviso_para }}`);
      assert.match(String(n.parameters?.fromEmail ?? ''), /^(REEMPLAZAR@example\.cl|=\{\{\s*\$\(['"]Config['"]\)\.(item|first\(\))\.json\.remitente\s*\}\})$/, `${n.name}: fromEmail es REEMPLAZAR@example.cl o Config.remitente`);
      const { toEmail, fromEmail, ...resto } = n.parameters ?? {};
      assert.doesNotMatch(
        JSON.stringify(resto),
        /\b(content|messages|sender|meta|phone(_number)?|additional_attributes|first_?name|last_?name|answers|data\.values|body|last_non_activity_message|custom_attributes|contact)\b|\.(email|title|name|subject|description|notes?|comment)\b|JSON\.stringify|toJsonString|\$input\.all|\$json\s*}}|\.json\s*}}/i,
        `${n.name}: el cuerpo del correo no puede llevar contenido ni datos personales`,
      );
      // Lista blanca: toda lectura de un ítem (.json.X, $json.X, .json['X']) usa un campo permitido; Config no cuenta.
      const expr = JSON.stringify(resto).replace(/\$\(\\?['"]Config\\?['"]\)\.(item|first\(\))\.json\.[A-Za-z_]\w*/g, '');
      assert.doesNotMatch(expr, /(\$json|\.json)(?!\s*[.[])/, `${n.name}: $json/.json sin campo (alias o volcado)`);
      for (const m of expr.matchAll(/(?:\$json|\.json)\s*\[/g)) {
        const resto = expr.slice(m.index + m[0].length);
        assert.match(resto, /^\s*\\?['"][A-Za-z_]\w*\\?['"]\s*\]/, `${n.name}: acceso calculado a .json[...]; solo un literal simple`);
      }
      assert.doesNotMatch(expr, /Object\.(keys|values|entries)|\.json\s*[),\]]/, `${n.name}: el correo no puede volcar objetos completos`);
      for (const m of expr.matchAll(/(?:\$json|\.json)\s*(?:\.\s*([A-Za-z_]\w*)|\[\s*\\?['"]([^'"\\]+)\\?['"]\s*\])/g)) {
        const campo = m[1] ?? m[2];
        assert.match(campo, CAMPO_PERMITIDO, `${n.name}: el correo lee «${campo}», fuera de la lista blanca (id, estado, fechas, conteos, enlaces)`);
      }
    }
  });

  test(`${archivo}: sin secretos ni hosts literales`, () => {
    const texto = readFileSync(join(dirWf, archivo), 'utf8');
    for (const re of SECRETOS) assert.doesNotMatch(texto, re);
    for (const m of texto.matchAll(/https?:\/\/[A-Za-z0-9.-]+/g)) {
      assert.match(m[0], /^https:\/\/REEMPLAZAR/, `host literal: ${m[0]} (la URL base va en el nodo Config como https://REEMPLAZAR…)`);
    }
    const w = leer(archivo);
    for (const n of w.nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      assert.match(String(n.parameters?.url ?? ''), /^=/, `${n.name}: la URL debe ser una expresión que parte del nodo Config`);
    }
    if (w.nodes.some((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      assert.ok(w.nodes.some((x) => x.name === 'Config' && x.type === 'n8n-nodes-base.set'), 'falta el nodo Set «Config» con la URL base');
    }
    const config = w.nodes.find((x) => x.name === 'Config');
    for (const a of config?.parameters?.assignments?.assignments ?? []) {
      assert.doesNotMatch(String(a.value ?? ''), /^=|\{\{/, `Config.${a.name}: solo valores literales (Config no lee datos)`);
    }
    assert.equal(Object.keys(w.connections).filter((o) => (w.connections[o].main ?? []).flat().some((c) => c?.node === 'Config')).length,
      config ? 1 : 0, 'Config recibe solo desde el disparador');
    if (config) assert.ok(DISPARADOR.test(w.nodes.find((x) => (w.connections[x.name]?.main ?? []).flat().some((c) => c?.node === 'Config'))?.type ?? ''), 'Config va justo después del disparador');
    for (const a of config?.parameters?.assignments?.assignments ?? []) {
      if (/secret|token|key|passw/i.test(String(a.name))) assert.equal(a.value, 'REEMPLAZAR', `Config.${a.name} debe ser REEMPLAZAR`);
    }
  });

  test(`${archivo}: Remove Duplicates entre ejecuciones solo con id creciente, nunca historial ni fecha`, () => {
    // En n8n < 2.49 el modo «Value Is New» (removeItemsWithAlreadySeenKeyValues, el default) falla en TODAS las
    // ejecuciones una vez que el historial llega a historySize. El modo de fecha pierde ítems que califican con una
    // fecha menor a la guardada. Solo el id creciente de un ítem nuevo es un valor guardado seguro.
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.removeDuplicates')) {
      assert.ok([undefined, 'removeDuplicateInputItems', 'removeItemsSeenInPreviousExecutions'].includes(n.parameters?.operation), `${n.name}: operación ${n.parameters?.operation} no permitida`);
      if (n.parameters?.operation !== 'removeItemsSeenInPreviousExecutions') continue;
      assert.equal(n.parameters?.logic, 'removeItemsUpToStoredIncrementalKey', `${n.name}: logic debe ser removeItemsUpToStoredIncrementalKey (es ${n.parameters?.logic ?? 'el default removeItemsWithAlreadySeenKeyValues'})`);
      assert.match(String(n.parameters?.incrementalDedupeValue ?? ''), /^=\{\{\s*(Number\(\s*)?\$json\.id(\s*\))?\s*\}\}$/, `${n.name}: incrementalDedupeValue debe ser exactamente {{ $json.id }} (o Number($json.id))`);
      assert.equal(meta(archivo).clase, 'nuevo', `${n.name}: deduplicar entre ejecuciones solo en avisos de clase «nuevo» (un aviso de estado es un resumen periódico)`);
    }
    if (meta(archivo).clase === 'nuevo') {
      const dedupe = leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.removeDuplicates' && x.parameters?.operation === 'removeItemsSeenInPreviousExecutions');
      assert.equal(dedupe.length, 1, 'clase «nuevo»: exactamente un Remove Duplicates incremental por id');
      const w = leer(archivo);
      const inicio = w.nodes.filter((x) => DISPARADOR.test(x.type)).map((x) => x.name);
      const sinDedupe = alcanzables(w, inicio, new Set([dedupe[0].name]));
      for (const c of w.nodes.filter((x) => x.type === 'n8n-nodes-base.emailSend')) {
        assert.ok(!sinDedupe.has(c.name), `${c.name}: el correo se alcanza sin pasar por ${dedupe[0].name}`);
      }
    }
  });

  test(`${archivo}: todo webhook entrante está autenticado por n8n`, () => {
    for (const n of leer(archivo).nodes.filter((x) => x.type === 'n8n-nodes-base.webhook')) {
      assert.ok(['headerAuth', 'basicAuth'].includes(n.parameters?.authentication), `${n.name}: autenticación ${n.parameters?.authentication ?? 'none'}`);
      assert.ok(Object.keys(n.credentials ?? {}).length > 0, `${n.name}: sin credencial`);
    }
  });

  test(`${archivo}: cada tipo de nodo usado figura en la tabla de nodos del README`, () => {
    const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
    const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
    for (const n of leer(archivo).nodes) {
      const fila = filas.find((l) => l.includes(n.type));
      assert.ok(fila, `README sin fila | ${n.type} | typeVersion | URL |`);
      if (n.typeVersion !== undefined) assert.ok(fila.split('|').some((c) => c.trim().replace(/`/g, '') === String(n.typeVersion)), `README: typeVersion de ${n.type} no coincide`);
    }
  });
}

test('README: retención obligatoria de ejecuciones con error', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /EXECUTIONS_DATA_PRUNE=true/, 'README sin EXECUTIONS_DATA_PRUNE=true');
  const m = readme.match(/EXECUTIONS_DATA_MAX_AGE=(\d+)/);
  assert.ok(m && Number(m[1]) > 0 && Number(m[1]) <= 168, 'README: EXECUTIONS_DATA_MAX_AGE=<horas>, como máximo 168 (7 días)');
});

test('README: endpoints con su doc oficial, credenciales, versión mínima y Descartados', () => {
  const readme = readFileSync(join(raiz, 'README.md'), 'utf8');
  assert.match(readme, /^\|\s*endpoint/im, 'README sin la tabla «| endpoint/evento | URL de la doc oficial | versión |»');
  assert.ok([...readme.matchAll(/https:\/\/[^\s|)]+/g)].some((m) => !m[0].includes('docs.n8n.io')), 'README sin URL de la doc oficial de la app');
  assert.match(readme, /n8n >= \d+\.\d+/, 'README sin la versión mínima de n8n');
  assert.match(readme, /n8n-nodes-base@\d+\.\d+\.\d+/, 'README sin la evidencia del paquete n8n-nodes-base@X.Y.Z');
  assert.match(readme, /^#+\s*Descartados/m, 'README sin sección «Descartados»');
  assert.match(readme, /Sustainable Use/i, 'README sin el aviso de licencia');
  for (const c of kit.credenciales) assert.ok(readme.includes(c), `README no explica la credencial ${c}`);
  const filas = readme.split('\n').filter((l) => l.trim().startsWith('|'));
  for (const f of archivos) {
    for (const n of leer(f).nodes.filter((x) => x.type === 'n8n-nodes-base.httpRequest')) {
      const ruta = String(n.parameters?.url ?? '').split('}}').pop().split('?')[0].split('{{')[0].replace(/\/$/, '');
      if (!ruta) continue;
      const fila = filas.find((l) => l.includes(ruta) && /https:\/\/(?!docs\.n8n\.io)/.test(l));
      assert.ok(fila, `README sin fila de endpoint con URL oficial para ${ruta} (${f}: ${n.name})`);
    }
  }
});

test('CI: setup-node@v4 con Node 22 después de checkout y antes del test', () => {
  const dir = join(raiz, '..', '.github', 'workflows');
  const ymls = readdirSync(dir).filter((f) => /\.ya?ml$/.test(f));
  const sinComentarios = (f) => readFileSync(join(dir, f), 'utf8').split('\n').filter((l) => !l.trim().startsWith('#'));
  const conTest = ymls.filter((f) => sinComentarios(f).some((l) => l.includes('node --test n8n/test/workflows.test.mjs')));
  assert.equal(conTest.length, 1, 'un solo workflow de CI corre node --test n8n/test/workflows.test.mjs');
  const l = sinComentarios(conTest[0]);
  const i = (re) => l.findIndex((x) => re.test(x));
  const sangria = (x) => x.match(/^\s*/)[0].length;
  const checkout = i(/uses:\s*actions\/checkout@/);
  const setup = i(/uses:\s*actions\/setup-node@v4\b/);
  const version = i(/^\s+node-version:\s*['"]?22['"]?\s*$/);
  const corre = i(/^\s*-\s*run:\s*node --test n8n\/test\/workflows\.test\.mjs\s*$/);
  assert.ok(corre >= 0, 'el paso es exactamente «- run: node --test n8n/test/workflows.test.mjs»');
  for (const k of [corre + 1, corre + 2]) assert.doesNotMatch(l[k] ?? '', /^\s+(if|continue-on-error):/, 'el paso del test sin if ni continue-on-error');
  assert.match(l[setup + 1] ?? '', /^\s+with:\s*$/, 'setup-node@v4 lleva su bloque with');
  assert.ok(checkout >= 0 && setup > checkout, 'actions/setup-node@v4 después de actions/checkout');
  assert.ok(version > setup + 1 && version <= setup + 3, "node-version: '22' dentro del with de setup-node");
  for (let k = setup + 2; k <= version; k++) assert.ok(sangria(l[k]) > sangria(l[setup + 1]), "node-version: '22' dentro del with de setup-node");
  assert.ok(corre > version, 'el test corre después de setup-node');
  // Mismo job: los tres pasos tienen la misma sangría de «- » y ninguna línea entre ellos sale de esa lista de steps.
  const paso = sangria(l[checkout]);
  for (const k of [setup, corre]) assert.equal(sangria(l[k].replace(/^(\s*)-\s*run:/, '$1- run:')), paso, 'checkout, setup-node y el test en la misma lista de steps');
  for (let k = checkout + 1; k < corre; k++) {
    if (l[k].trim() !== '') assert.ok(sangria(l[k]) >= paso, `CI: la línea ${k + 1} sale de la lista de steps entre checkout y el test`);
    assert.doesNotMatch(l[k], /^\s*(-\s*)?(if|continue-on-error):/, `CI: «${l[k].trim()}» entre checkout y el test`);
  }
});

// ---- Específico del kit Snipe-IT (no es parte de la plantilla común) ----
test('kit snipeit: Set intermedio solo con la fecha del aviso y el id, sin campos extra', () => {
  const esperado = {
    'garantia-por-vencer.json': '={{ $json.warranty_expires.date }} (activo {{ $json.id }})',
    'devolucion-atrasada.json': '={{ $json.expected_checkin.date }} (activo {{ $json.id }})',
  };
  assert.deepEqual(archivos, Object.keys(esperado).sort());
  for (const f of archivos) {
    const sets = leer(f).nodes.filter((n) => n.type === 'n8n-nodes-base.set' && n.name !== 'Config');
    assert.equal(sets.length, 1, `${f}: un solo Set intermedio`);
    const a = sets[0].parameters?.assignments?.assignments ?? [];
    assert.deepEqual(a.map((x) => [x.name, x.value]), [['fecha_activo', esperado[f]]], `${f}: el Set solo arma fecha_activo con la fecha y el id`);
    assert.notEqual(sets[0].parameters?.includeOtherFields, true, `${f}: el Set no arrastra otros campos`);
  }
});

test('kit snipeit: tope_activos de Config coincide con maxRequests × limit de Listar activos', () => {
  for (const f of archivos) {
    const w = leer(f);
    const config = Object.fromEntries((w.nodes.find((n) => n.name === 'Config')?.parameters?.assignments?.assignments ?? []).map((a) => [a.name, a.value]));
    const http = w.nodes.find((n) => n.name === 'Listar activos');
    const pag = http?.parameters?.options?.pagination?.pagination ?? {};
    const limit = (http?.parameters?.queryParameters?.parameters ?? []).find((p) => p.name === 'limit')?.value;
    assert.ok(Number(pag.maxRequests) > 0 && Number(limit) > 0, `${f}: Listar activos sin maxRequests o limit`);
    assert.equal(Number(config.tope_activos), Number(pag.maxRequests) * Number(limit), `${f}: tope_activos distinto de maxRequests × limit`);
  }
});

test('kit snipeit: Resumir agrega fecha_activo en fechas_activos y el correo lee solo ese campo', () => {
  for (const f of archivos) {
    const w = leer(f);
    const aggs = w.nodes.filter((n) => n.type === 'n8n-nodes-base.aggregate');
    assert.equal(aggs.length, 1, `${f}: exactamente un Aggregate`);
    assert.equal(aggs[0].name, 'Resumir', `${f}: el Aggregate se llama Resumir`);
    assert.deepEqual(aggs[0].parameters?.fieldsToAggregate?.fieldToAggregate,
      [{ fieldToAggregate: 'fecha_activo', renameField: true, outputFieldName: 'fechas_activos' }], `${f}: Resumir agrega fecha_activo → fechas_activos`);
    assert.equal(w.connections?.Resumir?.main?.[0]?.[0]?.node, 'Enviar aviso', `${f}: Resumir conecta con Enviar aviso`);
    const correo = w.nodes.find((n) => n.name === 'Enviar aviso');
    const texto = `${correo?.parameters?.subject ?? ''}\n${correo?.parameters?.text ?? ''}`;
    const campos = [...texto.matchAll(/\$json\.([A-Za-z_]\w*)/g)].map((m) => m[1]);
    assert.ok(campos.length > 0 && campos.every((c) => c === 'fechas_activos'), `${f}: el correo lee solo $json.fechas_activos (lee: ${campos.join(', ')})`);
  }
});
```

**Tests de aceptación** (todos en ese archivo; corren con `node --test n8n/test/workflows.test.mjs`):

- ROJOS hoy (deben fallar en el paso 3): `kit.json describe el kit…` (clase), `<wf>: forma importable…`
  (`saveDataErrorExecution`), `<wf>: correos minimizados` (lee `asset_tag`), `<wf>: Remove Duplicates entre
  ejecuciones solo con id creciente…` (dedupe en clase estado), `README: retención obligatoria…`
  (`EXECUTIONS_DATA_MAX_AGE=` literal), `CI: setup-node@v4…` (sangría del checkout) y los tres del kit
  (`kit snipeit: Set intermedio…`: hoy no hay Set intermedio; `kit snipeit: tope_activos…`: hoy Config no tiene
  `tope_activos`; `kit snipeit: Resumir…`: hoy no hay Aggregate). Con el `kit.json` nuevo ya puesto, el test de `kit.json` pasa. Total exacto medido por el
  arquitecto en una copia: `# pass 18`, `# fail 11`.
- REGRESIÓN (ya verdes, deben seguir verdes): grafo conectado, sin nodos de código, credenciales por nombre, errores
  no tragados, HTTP con credencial, sin secretos ni hosts, webhooks autenticados, tabla de nodos del README, endpoints.

**Verificación**

```bash
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 1 --rojo 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 1 'bash -c "node --test --test-reporter=tap n8n/test/workflows.test.mjs > /tmp/n8n-snipeit-r7-t1.txt; grep -qx \"# pass 18\" /tmp/n8n-snipeit-r7-t1.txt && grep -qx \"# fail 11\" /tmp/n8n-snipeit-r7-t1.txt"'
```

Salida esperada: en la primera, el comando interno sale 1 y `verificar.sh` sale 0; la segunda sale 0 (falla por
los 11 motivos previstos, no por un error de copia). Si los números no coinciden, para y reporta.

**Commit**

```bash
git -C /home/cesar/ai-worktrees/n8n-snipeit -c core.fsmonitor=false commit --only -m "test(n8n): contrato r6, los avisos de Snipe-IT son resúmenes de estado sin deduplicar y el correo solo lleva ids y fechas" -- n8n/test/workflows.test.mjs n8n/kit.json
```

## Tarea 2 — Workflows de resumen, README y CI (verde)

**Pasos**

1. Reemplazar entero `n8n/workflows/garantia-por-vencer.json` por el literal de abajo. Qué cambia respecto de HEAD:
   - `settings` agrega `"saveDataErrorExecution": "none"`;
   - `Config` queda con `base_url`, `aviso_para`, `dias_aviso` (30) y `tope_activos` (5000);
   - se quita `Evitar repetidos` (Remove Duplicates por fecha);
   - se agregan `Fecha por activo` (Set 3.4, solo `fecha_activo`) y `Resumir` (Aggregate 1, `fecha_activo` → `fechas_activos`);
   - `Enviar aviso` manda un correo diario con el conteo, la lista «fecha (activo id)», el enlace al panel y la
     advertencia del tope; sin `asset_tag`, modelo ni estado.
2. Reemplazar entero `n8n/workflows/devolucion-atrasada.json` por su literal (mismo cambio; su `Config` no lleva
   `dias_aviso`, que no usaba).
3. Reemplazar entero `n8n/README.md` por el literal (tabla de nodos con `aggregate` y sin `removeDuplicates`,
   resumen periódico, sin campos de etiqueta/modelo, `EXECUTIONS_DATA_MAX_AGE=168` literal).
4. En `.github/workflows/ci.yml`, reemplazar **por contenido** (hoy en las líneas 16-17; si estas dos líneas no
   aparecen exactamente una vez, para y reporta) el bloque

```yaml
      - name: Descargar el repositorio
        uses: actions/checkout@v4
```

   por

```yaml
      - uses: actions/checkout@v4
        name: Descargar el repositorio
```

   (mismo paso, mismo `with: fetch-depth: 0` debajo; no tocar nada más del archivo).

`n8n/workflows/garantia-por-vencer.json`:

```json
{
  "name": "garantia-por-vencer",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "days",
              "daysInterval": 1,
              "triggerAtHour": 8
            }
          ]
        }
      },
      "name": "Cron diario",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [
        0,
        0
      ]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "a1",
              "name": "base_url",
              "value": "https://REEMPLAZAR-snipeit.example",
              "type": "string"
            },
            {
              "id": "a2",
              "name": "aviso_para",
              "value": "REEMPLAZAR@example.cl",
              "type": "string"
            },
            {
              "id": "a3",
              "name": "dias_aviso",
              "value": 30,
              "type": "number"
            },
            {
              "id": "a4",
              "name": "tope_activos",
              "value": 5000,
              "type": "number"
            }
          ]
        },
        "options": {}
      },
      "name": "Config",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        220,
        0
      ]
    },
    {
      "parameters": {
        "method": "GET",
        "url": "={{ $('Config').first().json.base_url }}/api/v1/hardware",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "limit",
              "value": "100"
            },
            {
              "name": "sort",
              "value": "id"
            },
            {
              "name": "order",
              "value": "asc"
            }
          ]
        },
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Accept",
              "value": "application/json"
            }
          ]
        },
        "options": {
          "pagination": {
            "pagination": {
              "paginationMode": "updateAParameterInEachRequest",
              "parameters": {
                "parameters": [
                  {
                    "type": "qs",
                    "name": "offset",
                    "value": "={{ $pageCount * 100 }}"
                  }
                ]
              },
              "paginationCompleteWhen": "other",
              "completeExpression": "={{ $response.body.rows.length < 100 }}",
              "limitPagesFetched": true,
              "maxRequests": 50
            }
          }
        }
      },
      "name": "Listar activos",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        440,
        0
      ],
      "credentials": {
        "httpBearerAuth": {
          "name": "snipeit-api"
        }
      }
    },
    {
      "parameters": {
        "fieldToSplitOut": "rows",
        "options": {}
      },
      "name": "Separar activos",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [
        660,
        0
      ]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "loose",
            "version": 2
          },
          "conditions": [
            {
              "id": "c1",
              "leftValue": "={{ $json.warranty_expires?.date }}",
              "operator": {
                "type": "string",
                "operation": "exists",
                "singleValue": true
              }
            },
            {
              "id": "c2",
              "leftValue": "={{ $json.warranty_expires?.date }}",
              "operator": {
                "type": "dateTime",
                "operation": "after"
              },
              "rightValue": "={{ $now.minus({days: 1}).toISODate() }}"
            },
            {
              "id": "c3",
              "leftValue": "={{ $json.warranty_expires?.date }}",
              "operator": {
                "type": "dateTime",
                "operation": "before"
              },
              "rightValue": "={{ $now.plus({days: Number($('Config').first().json.dias_aviso) + 1}).toISODate() }}"
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "name": "Filtrar",
      "type": "n8n-nodes-base.filter",
      "typeVersion": 2.2,
      "position": [
        880,
        0
      ]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "r1",
              "name": "fecha_activo",
              "value": "={{ $json.warranty_expires.date }} (activo {{ $json.id }})",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "name": "Fecha por activo",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        1100,
        0
      ]
    },
    {
      "parameters": {
        "fieldsToAggregate": {
          "fieldToAggregate": [
            {
              "fieldToAggregate": "fecha_activo",
              "renameField": true,
              "outputFieldName": "fechas_activos"
            }
          ]
        },
        "options": {}
      },
      "name": "Resumir",
      "type": "n8n-nodes-base.aggregate",
      "typeVersion": 1,
      "position": [
        1320,
        0
      ]
    },
    {
      "parameters": {
        "fromEmail": "REEMPLAZAR@example.cl",
        "toEmail": "={{ $('Config').first().json.aviso_para }}",
        "subject": "=Garantías por vencer: {{ $json.fechas_activos.length }} activo(s)",
        "emailFormat": "text",
        "text": "=Resumen diario: {{ $json.fechas_activos.length }} activo(s) con garantía que vence en los próximos {{ $('Config').first().json.dias_aviso }} días.\n\n{{ $json.fechas_activos.join('\\n') }}\n\nPanel: {{ $('Config').first().json.base_url }}/hardware\nSe revisan como máximo {{ $('Config').first().json.tope_activos }} activos por ejecución; si el inventario es mayor, el resumen puede estar incompleto: revisar el panel.",
        "options": {}
      },
      "name": "Enviar aviso",
      "type": "n8n-nodes-base.emailSend",
      "typeVersion": 2.1,
      "position": [
        1540,
        0
      ],
      "credentials": {
        "smtp": {
          "name": "snipeit-smtp"
        }
      }
    }
  ],
  "connections": {
    "Cron diario": {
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
            "node": "Listar activos",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Listar activos": {
      "main": [
        [
          {
            "node": "Separar activos",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Separar activos": {
      "main": [
        [
          {
            "node": "Filtrar",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Filtrar": {
      "main": [
        [
          {
            "node": "Fecha por activo",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Fecha por activo": {
      "main": [
        [
          {
            "node": "Resumir",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Resumir": {
      "main": [
        [
          {
            "node": "Enviar aviso",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "saveDataSuccessExecution": "none",
    "saveDataErrorExecution": "none",
    "saveManualExecutions": false
  },
  "tags": []
}
```

`n8n/workflows/devolucion-atrasada.json`:

```json
{
  "name": "devolucion-atrasada",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "days",
              "daysInterval": 1,
              "triggerAtHour": 8
            }
          ]
        }
      },
      "name": "Cron diario",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [
        0,
        0
      ]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "a1",
              "name": "base_url",
              "value": "https://REEMPLAZAR-snipeit.example",
              "type": "string"
            },
            {
              "id": "a2",
              "name": "aviso_para",
              "value": "REEMPLAZAR@example.cl",
              "type": "string"
            },
            {
              "id": "a4",
              "name": "tope_activos",
              "value": 5000,
              "type": "number"
            }
          ]
        },
        "options": {}
      },
      "name": "Config",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        220,
        0
      ]
    },
    {
      "parameters": {
        "method": "GET",
        "url": "={{ $('Config').first().json.base_url }}/api/v1/hardware",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendQuery": true,
        "queryParameters": {
          "parameters": [
            {
              "name": "limit",
              "value": "100"
            },
            {
              "name": "sort",
              "value": "id"
            },
            {
              "name": "order",
              "value": "asc"
            }
          ]
        },
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Accept",
              "value": "application/json"
            }
          ]
        },
        "options": {
          "pagination": {
            "pagination": {
              "paginationMode": "updateAParameterInEachRequest",
              "parameters": {
                "parameters": [
                  {
                    "type": "qs",
                    "name": "offset",
                    "value": "={{ $pageCount * 100 }}"
                  }
                ]
              },
              "paginationCompleteWhen": "other",
              "completeExpression": "={{ $response.body.rows.length < 100 }}",
              "limitPagesFetched": true,
              "maxRequests": 50
            }
          }
        }
      },
      "name": "Listar activos",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        440,
        0
      ],
      "credentials": {
        "httpBearerAuth": {
          "name": "snipeit-api"
        }
      }
    },
    {
      "parameters": {
        "fieldToSplitOut": "rows",
        "options": {}
      },
      "name": "Separar activos",
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [
        660,
        0
      ]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "loose",
            "version": 2
          },
          "conditions": [
            {
              "id": "c1",
              "leftValue": "={{ $json.expected_checkin?.date }}",
              "operator": {
                "type": "string",
                "operation": "exists",
                "singleValue": true
              }
            },
            {
              "id": "c2",
              "leftValue": "={{ $json.assigned_to }}",
              "operator": {
                "type": "object",
                "operation": "notEmpty",
                "singleValue": true
              }
            },
            {
              "id": "c3",
              "leftValue": "={{ $json.expected_checkin?.date }}",
              "operator": {
                "type": "dateTime",
                "operation": "before"
              },
              "rightValue": "={{ $now.toISODate() }}"
            }
          ],
          "combinator": "and"
        },
        "options": {}
      },
      "name": "Filtrar",
      "type": "n8n-nodes-base.filter",
      "typeVersion": 2.2,
      "position": [
        880,
        0
      ]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "r1",
              "name": "fecha_activo",
              "value": "={{ $json.expected_checkin.date }} (activo {{ $json.id }})",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "name": "Fecha por activo",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        1100,
        0
      ]
    },
    {
      "parameters": {
        "fieldsToAggregate": {
          "fieldToAggregate": [
            {
              "fieldToAggregate": "fecha_activo",
              "renameField": true,
              "outputFieldName": "fechas_activos"
            }
          ]
        },
        "options": {}
      },
      "name": "Resumir",
      "type": "n8n-nodes-base.aggregate",
      "typeVersion": 1,
      "position": [
        1320,
        0
      ]
    },
    {
      "parameters": {
        "fromEmail": "REEMPLAZAR@example.cl",
        "toEmail": "={{ $('Config').first().json.aviso_para }}",
        "subject": "=Devoluciones atrasadas: {{ $json.fechas_activos.length }} activo(s)",
        "emailFormat": "text",
        "text": "=Resumen diario: {{ $json.fechas_activos.length }} activo(s) asignados con devolución esperada vencida.\n\n{{ $json.fechas_activos.join('\\n') }}\n\nPanel: {{ $('Config').first().json.base_url }}/hardware\nSe revisan como máximo {{ $('Config').first().json.tope_activos }} activos por ejecución; si el inventario es mayor, el resumen puede estar incompleto: revisar el panel.",
        "options": {}
      },
      "name": "Enviar aviso",
      "type": "n8n-nodes-base.emailSend",
      "typeVersion": 2.1,
      "position": [
        1540,
        0
      ],
      "credentials": {
        "smtp": {
          "name": "snipeit-smtp"
        }
      }
    }
  ],
  "connections": {
    "Cron diario": {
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
            "node": "Listar activos",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Listar activos": {
      "main": [
        [
          {
            "node": "Separar activos",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Separar activos": {
      "main": [
        [
          {
            "node": "Filtrar",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Filtrar": {
      "main": [
        [
          {
            "node": "Fecha por activo",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Fecha por activo": {
      "main": [
        [
          {
            "node": "Resumir",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Resumir": {
      "main": [
        [
          {
            "node": "Enviar aviso",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "saveDataSuccessExecution": "none",
    "saveDataErrorExecution": "none",
    "saveManualExecutions": false
  },
  "tags": []
}
```

`n8n/README.md`:

````markdown
# Workflows n8n del kit Snipe-IT + MariaDB

Tabla de nodos usados (el test de contrato la comprueba contra los JSON):

| nodo | typeVersion | URL docs.n8n.io |
|---|---|---|
| `n8n-nodes-base.scheduleTrigger` | 1.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/ |
| `n8n-nodes-base.set` | 3.4 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.set/ |
| `n8n-nodes-base.httpRequest` | 4.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/ |
| `n8n-nodes-base.splitOut` | 1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitout/ |
| `n8n-nodes-base.filter` | 2.2 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.filter/ |
| `n8n-nodes-base.aggregate` | 1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.aggregate/ |
| `n8n-nodes-base.emailSend` | 2.1 | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.sendemail/ |

Versión mínima de n8n: **n8n >= 1.64**. Evidencia de cada `typeVersion`: el paquete publicado
`n8n-nodes-base@1.64.0` (revisado con `npm pack`, sin ejecutarlo) declara Schedule Trigger `[1, 1.1, 1.2]`,
HTTP Request `[3, 4, 4.1, 4.2]`, Split Out `1`, Filter `[2, 2.1, 2.2]`, Aggregate `1`, Set `3.4` y Send Email
`[2, 2.1]`; los JSON usan solo versiones de esa lista.

**Resumen periódico, sin deduplicación entre ejecuciones.** Los dos avisos son de clase `estado`: cada día listan
todos los activos que cumplen la condición en ese momento. Un activo que sigue cumpliéndola aparece de nuevo al día
siguiente, y eso es correcto (sigue por vencer o sigue atrasado). No se usa `Remove Duplicates`: el modo por fecha
pierde avisos de activos con fecha anterior a la última guardada, y el modo por defecto («Value Is New») hace fallar
el workflow en n8n < 2.49 cuando su historial llega a `historySize`. Si ningún activo cumple la condición, no se
envía correo.

## Qué hace cada workflow

| workflow | disparador → acción |
|---|---|
| `garantia-por-vencer.json` | cron diario 08:00 → `GET /api/v1/hardware` (paginado) → activos cuya garantía vence en `dias_aviso` días → un correo diario con el conteo y, por activo, la fecha de vencimiento y su id |
| `devolucion-atrasada.json` | cron diario 08:00 → `GET /api/v1/hardware` (paginado) → activos asignados con `expected_checkin` vencido → un correo diario con el conteo y, por activo, la fecha esperada y su id. No incluye datos del usuario asignado |

Cambio respecto de la descripción original del kit: el correo ya **no** lleva la etiqueta del activo
(`asset_tag`), el modelo ni el estado (`status_label` es el nombre de una etiqueta configurable, texto libre).
Solo ids de activo, fechas, el conteo y el enlace al panel (Ley 21.719: minimización).

Ambos solo leen (GET) y terminan con error si la API falla (no se tragan errores): la entrega es como máximo una
vez por día. Tras importar, asignar `settings.errorWorkflow` al workflow de errores del cliente.

## Endpoints usados

| endpoint | URL de la doc oficial | versión |
|---|---|---|
| `GET /api/v1/hardware` (`limit`, `offset`, `sort=id`, `order=asc`; campos `id`, `warranty_expires.date`, `expected_checkin.date`, `assigned_to`) | https://snipe-it.readme.io/reference/hardware-list | Snipe-IT v8.8.0 |
| Autenticación `Authorization: Bearer <token>` + `Accept: application/json` | https://snipe-it.readme.io/reference/authenticating-with-the-api | Snipe-IT v8.8.0 |

Paginación: orden estable por id ascendente (`sort=id`, `order=asc`), `offset = $pageCount * 100`, `limit=100`, se detiene cuando la página trae menos de 100 filas
(`rows`), con tope `maxRequests: 50` (hasta 5000 activos, `tope_activos` en `Config`). Si el inventario supera ese
tope, los activos que excedan los primeros `tope_activos` no se revisan: el resumen puede estar incompleto, y si
ninguno de los revisados cumple la condición no se envía correo. Con más de 5000 activos, subir `maxRequests` y
`tope_activos` (el test exige que `tope_activos` = `maxRequests` × `limit`) o revisar el panel. Límite de la verificación:
la doc muestra `expected_checkin` y `purchase_date` como `{date, formatted}` y `assigned_to` como objeto; para
`warranty_expires` la doc solo muestra ejemplos vacíos y se asume la misma forma `{date, formatted}`. Comprobar con
un activo real antes de activar.

## Credenciales (se asignan por nombre tras importar)

| nombre exacto | tipo en n8n | permiso mínimo y riesgo |
|---|---|---|
| `snipeit-api` | Header/Bearer Auth (`httpBearerAuth`) con el token personal de la API | usuario dedicado de Snipe-IT con permiso de solo ver activos (sin crear ni editar); rotar el token cada vez que cambie quien lo administra. Un token filtrado lee el inventario |
| `snipeit-smtp` | SMTP | cuenta que solo envía; un remitente dedicado, sin buzón de lectura |

Las credenciales viajan solo por nombre: tras importar, abrir cada nodo `Listar activos` y `Enviar aviso` y elegir
la credencial con ese nombre exacto.

## Qué reemplazar en `Config`

`base_url` (`https://REEMPLAZAR-snipeit.example` → URL del Snipe-IT del cliente, sin barra final), `aviso_para`
(`REEMPLAZAR@example.cl` → correo de quien recibe los avisos), `dias_aviso` (30, solo en garantía por vencer) y
`tope_activos` (5000; si se cambia, ajustar también `maxRequests` del nodo `Listar activos`). Cambiar también el
remitente `fromEmail` del nodo de correo. No hay webhook: ambos workflows son por sondeo diario.

## Retención de ejecuciones (requisito)

Los workflows no guardan ejecuciones exitosas ni fallidas (`saveDataSuccessExecution` y `saveDataErrorExecution`
en `none`). Si el cliente activa temporalmente «Save failed production executions» para depurar, la respuesta de
la API queda guardada: es obligatorio configurar la instancia con

```
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168
```

(horas, como máximo 7 días; https://docs.n8n.io/hosting/configuration/environment-variables/executions/) y
volver a apagar la opción al terminar.

## Descartados

Ninguno.

## Licencia

Los JSON se importan en el n8n **del cliente**. Hefesto no aloja n8n para el cliente: n8n se distribuye bajo la
Sustainable Use License.
````

**Tests de aceptación**

- Todos los de `n8n/test/workflows.test.mjs` en verde: exactamente `# pass 29`, `# fail 0` (los 11 rojos de la
  Tarea 1 pasan y la regresión sigue verde).
- PyYAML presente (primer comando de la verificación; si sale distinto de 0, para y reporta «PyYAML ausente», no
  instales nada). Los tres JSON parsean; `ci.yml` parsea como YAML.
- `kit.json`, los dos workflows, el README y el test son **byte a byte** iguales a su bloque literal del plan (comprobado por
  la verificación que lee el plan).
- El diff de `.github/workflows/ci.yml` son exactamente 2 líneas cambiadas (las 16-17).

**Verificación**

```bash
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 2 'python3 -c "import yaml"'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 2 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 2 'bash -c "node --test --test-reporter=tap n8n/test/workflows.test.mjs > /tmp/n8n-snipeit-r7-t2.txt; grep -qx \"# pass 29\" /tmp/n8n-snipeit-r7-t2.txt && grep -qx \"# fail 0\" /tmp/n8n-snipeit-r7-t2.txt"'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 2 'python3 -c "import glob, json, yaml; ws = sorted(glob.glob(\"n8n/workflows/*.json\")); assert len(ws) == 2, ws; [json.load(open(f)) for f in ws + [\"n8n/kit.json\"]]; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 2 'python3 -I -c "import json, re, sys; plan = open(\".superpowers/minimax/n8n-snipeit-r7/plan.md\").read(); fs = [\"n8n/kit.json\", \"n8n/workflows/garantia-por-vencer.json\", \"n8n/workflows/devolucion-atrasada.json\", \"n8n/README.md\", \"n8n/test/workflows.test.mjs\"]; bad = [f for f in fs if (lambda m: m is None or open(f).read() != m.group(2))(re.search(chr(96) + re.escape(f) + chr(96) + r\":\\n\\n(\\x60{3,4})[a-z]*\\n(.*?)\\1\\n\", plan, re.S))]; sys.exit(\"distintos del plan: \" + str(bad) if bad else 0)"'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 2 'bash -c "git diff --numstat a031281 -- .github/workflows/ci.yml | grep -qx \"2[[:space:]]2[[:space:]].github/workflows/ci.yml\""'
```

**Commit**

```bash
git -C /home/cesar/ai-worktrees/n8n-snipeit -c core.fsmonitor=false commit --only -m "fix(n8n): avisos de Snipe-IT como resumen diario sin deduplicar y sin etiqueta ni modelo en el correo, para no perder avisos ni exponer texto libre" -- n8n/workflows/garantia-por-vencer.json n8n/workflows/devolucion-atrasada.json n8n/README.md .github/workflows/ci.yml
```

## Tarea final — Cierre local

```bash
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 final 'cmp .superpowers/minimax/n8n-snipeit-r7/plan.md /home/cesar/.local/state/minimax-arquitecto/n8n-snipeit-34ff8985cfbf/n8n-snipeit-r7/plan.md'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 final 'node --test n8n/test/workflows.test.mjs'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 final 'universal-pattern-detector --with-semgrep .'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 final 'bash -c "! git log a031281..HEAD --format=%B%an%ae -- n8n .github | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
env -C /home/cesar/ai-worktrees/n8n-snipeit bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-snipeit-r7 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- n8n .github)\""'
```

Salida esperada: todos con código 0. El primero prueba que el plan del worktree, contra el que la Tarea 2 compara
byte a byte, es idéntico a la copia que guardó `claude-arquitecto.sh sellar` (así la comparación es contra el plan
**sellado**). La comprobación de atribución mira solo los commits de este plan
(`a031281..HEAD`); los de r1-r4 ya están publicados en la historia local y no se reescriben. Si `red-team-fuzzer` o `universal-pattern-detector` salen 1 (hallazgo alto)
sobre archivos de este plan, **para y reporta** el hallazgo; no lo corrijas fuera del plan. Stack: solo JSON y Node
sin dependencias (no aplica PHPStan, tsc ni ruff).

Si `red-team-fuzzer` o `universal-pattern-detector` salen ≠ 0, copia al informe las rutas de cada hallazgo. Si alguna
está bajo `n8n/` o es `.github/workflows/ci.yml`, para y reporta. Si todas están fuera de esas rutas, no corrijas
nada, anota «hallazgo preexistente fuera de alcance: <ruta>» y sigue con los comandos siguientes. La salida esperada
de esos dos comandos es entonces «0, o ≠ 0 solo con hallazgos fuera de `n8n/` y `ci.yml`».

## Crítica del plan

- Ronda 1 (Opus, `critica-plan.md`): 6 objeciones, todas aceptadas: (1) test del kit que fija el Set intermedio
  (solo fecha + id, sin `includeOtherFields`); (2) el rojo de la Tarea 1 fija `# pass 18 / # fail 10`; (3) el verde
  fija `# pass 28 / # fail 0`; (4) test que ata `tope_activos` a `maxRequests × limit`; (5) el parseo cuenta 2
  workflows aparte de `kit.json`; (6) la atribución se mira en `a031281..HEAD`.
- Ronda 2 (Opus): 5 objeciones, aceptadas: (1) test del Aggregate `Resumir` y de que el correo lee solo
  `fechas_activos` (rojo 18/11, verde 29/0); (2) regla de copia del bloque exterior; (3) `env -C` en todos los
  `verificar.sh` y `git -C` en `git add`; (4) excepción de cadena anotada en el encabezado; (5) el cambio de `ci.yml`
  se hace por contenido y se detiene si no calza.
- Ronda 3 (Opus): 5 objeciones, aceptadas y corregidas (el carril tenía un tope de 3 rondas; César lo subió a 5 el 10-dic): (1) el README
  dice que con más de `tope_activos` el resumen puede faltar en silencio; (2) `sort=id`, `order=asc` en ambos
  `Listar activos`; (3) comprobar PyYAML antes; (4) `--test-reporter=tap` en los conteos; (5) verificación byte a
  byte de los literales contra el plan. Re-medido: rojo 18/11, verde 29/0.
- Ronda 4 (Opus, 10-dic): 3 objeciones, aceptadas: (1) el README entra en la comprobación byte a byte (`fs`) y en el
  criterio; (2) `import yaml` pasa a ser el primer comando de la verificación de la Tarea 2; (3) la Tarea final
  compara con `cmp` el plan del worktree contra la copia sellada.
- Ronda 5 (Opus, 10-dic): 2 objeciones menores, aceptadas: (1) regla para hallazgos de los escáneres fuera de
  `n8n/` y `ci.yml`; (2) rondas ordenadas 1→5 y tope explicado.
- Total: 5 rondas de crítica Opus. La ronda 5 es la última antes de `sellar`.

## Sellado forzado (César, 10-dic)

Quinta ronda cumplida (tope que fijó César). Las 2 objeciones de la ronda 5 eran menores (una regla de qué hacer con
hallazgos preexistentes de los escáneres y el orden de esta sección) y están incorporadas; no queda ninguna objeción
pendiente conocida. Se sella con `ARQ_CRITICA_PLAN=0`.

## Fuera de alcance

- La app del kit, su compose, sus scripts y su documentación fuera de `n8n/` (y fuera de las 2 líneas de `ci.yml`).
- Nuevos workflows, webhooks, cobros. Desplegar n8n. Push, PR, merge (los hace el arquitecto tras APROBADO).
- Ponerse al día con `develop` (lo hace el arquitecto al publicar).

PLAN_LISTO
