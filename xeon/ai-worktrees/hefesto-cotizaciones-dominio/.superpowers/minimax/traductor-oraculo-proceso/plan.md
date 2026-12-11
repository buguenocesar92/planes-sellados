# traductor-oraculo-proceso — oráculo en proceso para dominios TypeScript puros (E1, carril 2)

Repo: hefesto-scaffold, worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1`.
Spec: `docs/superpowers/specs/2026-11-30-traductor-universal-design.md` (§4, §6.4, §8, §9).
Solo commits locales, uno por tarea, en español, sin atribución a IA: `git commit --only -- <rutas>`. Sin push.

Abreviaturas usadas en los comandos (escribirlas completas al ejecutar):
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
- Los comandos de data-py corren con `uv run --locked --all-extras` (mismos extras que `uv sync --locked --all-extras`
  del CI) y con `env -C data-py`, porque `verificar.sh` ejecuta desde la raíz del repo.

Reglas duras para el constructor:
- Una invocación del constructor sigue con **todas** las tareas pendientes, en orden, hasta la 6; no se detiene
  tras una sola. La cola de `carga-segura` se espera.
- `arnes.mjs`: `Date()` llamado sin `new` también debe usar el reloj fijo (trampa `apply` del Proxy); se añade un
  caso al test del arnés que lo compruebe y se repite el verde de la Tarea 1.
- `verificacion.txt` no se edita nunca a mano: ni borrar, ni renombrar marcas, ni «retirar» entradas. Si un comando
  salió distinto de 0, se corrige la causa y se repite **el mismo comando, letra por letra, con el mismo número de
  tarea** (la compuerta toma el último resultado de cada par tarea+comando; un nombre nuevo deja el rojo vivo).
  Si un comando del plan no puede salir 0 por una causa ajena al carril, se escribe en `bloqueo.md` y se sigue.
- Los comandos largos se lanzan de modo que no los mate el límite de tiempo de la herramienta (segundo plano y
  esperar), para no dejar marcas `inicio` sin `fin`.
- Todo `pytest`, `uv`, `node` contra un origen y los escáneres van por `~/bin/carga-segura <nombre> -- <cmd>` y se
  registran con `verificar.sh`. Prohibido exportar o pasar `CARGA_MAX_*` u otra variable `CARGA_*`.
- No se modifica `/home/cesar/Dev/personal/mvp/hefesto-pos-source` (solo lectura) ni se copia código suyo al repo:
  al repo entran **datos de casos** (cargas JSON de acciones y textos de mensajes esperados), nunca funciones.
- Nunca `npm install`, `pnpm install` ni scripts del origen. El arnés no tiene dependencias npm.
- Nunca `--ro-bind / /` en bwrap (en este host falla si `/mnt/dep_informatica` está caído).
- No tocar `$S/*`, `verificacion.txt` a mano, ni las aserciones de los tests de este plan. Está permitido pasar
  `ruff format` y `ruff check --fix --select I` sobre los archivos nuevos (solo formato y orden de imports) y partir
  en dos sentencias una línea que supere 100 columnas; nunca `# noqa` ni cambiar lo que se afirma.
- Ningún test nuevo puede contener el texto `hefesto_data.importer` (lo prohíbe
  `tests/Generador/ImportadorNoViajaAProyectosTest.php:59-67` fuera de `data-py/tests/importer`).

## Diagnóstico

Base: este carril parte de la rama con `traductor-contratos` integrado (plan sellado
`.superpowers/minimax/traductor-contratos/plan.md`). Antes de empezar, comprobar que existen
`schemas/traductor/dorado-v1.schema.json`, `data-py/src/hefesto_data/traductor/__init__.py` y
`data-py/src/hefesto_data/traductor/contracts.py`; si falta alguno, **no se empieza**: se reporta como bloqueo.

Lo que se usa de ese carril (contrato exacto, Tarea 4 de su plan):
- `from hefesto_data.traductor.contracts import contract_errors, schemas_dir` con
  `def contract_errors(contract: str, document: object, base_dir: Path | None = None) -> list[ValidationIssue]`
  (`ValidationIssue = dict[str, str]`; `[]` = válido; contrato desconocido → `PipelineError("contrato_desconocido")`)
  y `def schemas_dir() -> Path` (`HEFESTO_TRADUCTOR_SCHEMAS_DIR` o `parents[4]/schemas/traductor`;
  `PipelineError("esquemas_no_encontrados", …)` si falta alguno de los cuatro esquemas). El contrato es `"dorado-v1"`.
  `contracts.py` importa el validador del importador (y con él `jsonschema`): sin el extra, el import lanza `ImportError`.
- `dorado-v1` es **cerrado** (`additionalProperties: false` en todo salvo estados y `entrada`): raíz
  `{dorado_version:"1", id, fuente, sintetico:true, caso}` (admite además `$schema` opcional, que aquí no se escribe);
  `id` casa `^[a-z0-9][a-z0-9_.-]{0,119}$`; `fuente` ∈ `test_origen|generado|cobertura|propuesto_llm`;
  `caso` operación `{tipo:"operacion", operacion, estado_inicial, entrada, actor, reloj, ids, resultado}` con
  `operacion` que casa `^[a-z][a-z0-9_]{0,62}$`, `actor` texto o `null`, `ids` lista de textos (1..100) y
  `resultado` `{aceptada:true, estado_final}` o `{aceptada:false, error, estado_final}` (`error` texto 1..500);
  `caso` consulta `{tipo:"consulta", consulta, estado, entrada, reloj, resultado}` con `resultado` `{valor}` o
  `{error}`. `estado_inicial`, `estado_final`, `estado` y `entrada` son objetos JSON (nunca lista ni `null`).
  `reloj` casa `^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(?:\.[0-9]{1,3})?Z$`.
- Ese carril ya excluye `/src/hefesto_data/traductor` y `/tests/traductor` de los proyectos generados
  (`presets/polars/Preset.php`, patrón anclado). Por eso **todas las fixtures de este carril viven bajo
  `data-py/tests/traductor/fixtures/`** (una ruta `data-py/tests/fixtures/traductor/` sí viajaría).

Origen (POS), verificado leyendo los archivos (commit `3e04f2b`):
- `lib/pos.ts:11` — `act(original,a)` clona con `structuredClone`, llama `upgrade`, valida `requestId`
  (`'Falta identificador de operación'`), y **antes de cualquier otra validación** devuelve el clon si
  `s.processed.includes(a.requestId)`. Única lectura de reloj: `new Date().toISOString()` en la misma línea.
- `lib/pos.ts:12` — delega en `advanced(s,a,now,session)`; `lib/pos.ts:13-22` — diez ramas `a.type==='…'`
  (`open`, `close`, `cash`, `sale`, `void`, `stock`, `product`, `customer`, `payment`, `settings`);
  `lib/pos.ts:23` — `throw new Error('Operación desconocida')`, auditoría, `processed.push`,
  `Object.assign(original,s);return original` (escribe sobre la entrada solo en el camino feliz).
- `lib/advanced.ts:12-23` — `advanced()` con nueve acciones (`stocktake`, `supplier`, `purchase`,
  `receivePurchase`, `cancelPurchase`, `supplierPayment`, `hold`, `removeHold`, `return`). Total: **19 operaciones**.
- Precondiciones: `check` (`lib/pos.ts:7`), `amount` (`lib/pos.ts:8`), `requireValue` (`lib/advanced.ts:8`),
  `cash` (`lib/advanced.ts:9`), `quantity` (`lib/advanced.ts:10`). Lanzan `Error` con mensaje literal
  (uno con plantilla: `Stock insuficiente: ${p.name}`, `lib/pos.ts:16`).
- Ids: `uid=()=>crypto.randomUUID()` (`lib/pos.ts:5`) y `crypto.randomUUID()` directo (`lib/advanced.ts:14-21`).
- `seed()` determinista (`lib/pos.ts:6`). Consultas exportadas: `balance` (`lib/pos.ts:9`), `expected`
  (`lib/pos.ts:10`), `tenders`, `refunded`, `netSale`, `supplierBalance`, `lineRefund` (`lib/advanced.ts:3-7`).
  `tenders(sale)` y `lineRefund(sale,line,qty)` **no reciben el estado**.
- `app/api/pos/route.ts:6` — producción usa el **valor devuelto** por `act`; los tests usan la **entrada mutada**
  (`tests/pos.test.mjs:3`, `tests/advanced.test.mjs:4`). El oráculo graba las dos cosas.
- `tests/pos.test.mjs:4-22` — 24 aserciones; `tests/advanced.test.mjs:7-28` — 35 aserciones (59 en total).
  Son scripts planos que importan `../lib/pos.ts` (`package.json:5-7` exige Node >= 22.13.0).
- `lib/advanced.ts:1` — `import type … from './pos'` (se borra al quitar tipos); `lib/pos.ts:1` importa
  `./advanced.ts` con extensión: el módulo carga sin `node_modules`.

Host (comprobado el 30-nov con sondas mínimas, sin tocar el POS):
- `node` del PATH: `/home/cesar/.nvm/versions/node/v22.23.4/bin/node`, **v22.23.4**, `process.features.typescript`
  = `strip`. `/usr/bin/node` es **v22.22.1 compilado sin TypeScript** (`ERR_NO_TYPESCRIPT`, `features.typescript`
  = `false`): **no sirve**. El Node útil vive bajo el HOME, así que el sandbox monta **solo su prefijo** en `/nodo`.
- `bwrap`: `/usr/bin/bwrap`, **bubblewrap 0.11.1**. Con los argumentos de la Tarea 2: `fetch` falla con
  `fetch failed` (causa `EAI_AGAIN`), `net.connect` con `ENETUNREACH`, `/origen` da `EROFS`, `/home/cesar` no existe,
  el entorno queda en `PATH,HOME,TZ,LANG,PWD` y `timeout 20` corta un bucle infinito con salida 124.
- La traza de V8 apunta al **inicio del identificador** de cada llamada (`at Module.act (file:///origen/dom.ts:4:113)`
  = columna de `check`), y `NODE_V8_COVERAGE` escribe rangos con desplazamientos sobre el `.ts` original (quitar
  tipos conserva posiciones). `node --experimental-test-coverage` solo aplica a `node --test`; el equivalente
  disponible en 22.23.4 para un proceso cualquiera es `NODE_V8_COVERAGE`, y es el que se usa.
- `~/bin/carga-segura:101-108` — una llamada anidada (ya dentro de un scope `cz-*`) ejecuta directo, sin fila.
  `~/bin/carga-segura:185-186` — fuera de un scope el trabajo va en segundo plano: **stdin no llega**. Por eso el
  sandbox entrega las peticiones en un archivo y el arnés acepta `--peticiones`.

Repo destino:
- `data-py/pyproject.toml:30-37` — único extra `importer`; `:39-40` el wheel empaqueta `src/hefesto_data` entero
  (un `.mjs` dentro viaja como recurso); `:46-53` ruff (línea 100, reglas E,F,I,B,UP); `:55-59` mypy estricto
  sobre `src`; `:61-62` bandit excluye `tests`.
- `data-py/src/hefesto_data/cli.py:48` `_SUBCOMMANDS`; `:213-228` patrón de subparser; `:312-331` patrón de import
  diferido con `PipelineError`; `:409-419` despacho. `data-py/src/hefesto_data/envelope.py:11-26` sobre JSON.
  `data-py/src/hefesto_data/errors.py:9-15` `PipelineError(code, message)`.
- `data-py/src/hefesto_data/importer/ir_validation.py:43-48` — patrón para localizar esquemas (`parents[4]/schemas`
  con variable de entorno de relevo).
- `.github/workflows/data-py.yml:68-83` — comandos reales: `uv sync --locked --all-extras`, `uv run ruff check .`,
  `uv run ruff format --check .`, `uv run mypy`, `uv run bandit -q -r src`, `uv run pytest`. El CI no instala Node
  con TypeScript, bwrap ni carga-segura: los tests que los necesitan se omiten allí.
- `data-py/tests/importer/conftest.py:28-32` — patrón `collect_ignore_glob` fuera del scaffold.
- Tras `traductor-contratos` existen `data-py/src/hefesto_data/traductor/{__init__,contracts}.py`,
  `data-py/tests/traductor/test_traductor_contracts.py` y `schemas/traductor/`. No existen
  `data-py/src/hefesto_data/traductor/oraculo/`, `data-py/tests/traductor/conftest.py` ni `traducciones/`.
  `.gitignore:54` ignora `.superpowers/`.
- Nombres de operación del POS en camelCase (`receivePurchase`, `cancelPurchase`, `supplierPayment`, `removeHold`)
  y de consultas (`netSale`, `supplierBalance`, `lineRefund`) **no casan** el patrón de identificador de `dorado-v1`:
  el dorado lleva el nombre normalizado a snake_case (regla en la Tarea 3); la `entrada` conserva el valor original.

## Patrones de diseño (Refactoring Guru)

No: hay un solo arnés, un solo sandbox y un solo tipo de oráculo (en proceso); el segundo (HTTP, E2) no existe aún y una Strategy hoy sería indirección sin segundo caso.

## Tarea 1 — Arnés Node `arnes.mjs` y dominio de juguete

Archivos nuevos:
- `data-py/src/hefesto_data/traductor/__init__.py`: si existe (lo crea `traductor-contratos`), se extiende; no se
  recrea. Este carril no necesita cambiarle nada.
- `data-py/src/hefesto_data/traductor/oraculo/__init__.py` (docstring de una línea)
- `data-py/src/hefesto_data/traductor/oraculo/arnes.mjs`
- `data-py/tests/traductor/fixtures/juguete/dominio.ts`, `data-py/tests/traductor/fixtures/juguete/apoyo.ts`
- `data-py/tests/traductor/conftest.py`, `data-py/tests/traductor/test_oraculo_arnes.py`

### Contrato `arnes-v1`

Invocación: `node --experimental-strip-types --disable-warning=ExperimentalWarning arnes.mjs --origen <dir absoluto>
[--peticiones <archivo>]`. Sin `--peticiones` lee stdin. Entrada: JSON Lines, una petición por línea. Salida: por
stdout **exactamente una línea JSON por petición, en el mismo orden**, escrita con `fs.writeSync(1, …)` apenas
termina cada caso. Salida 0 al terminar la entrada; 2 si faltan argumentos. Solo importa módulos `node:`.

Antes de importar el primer módulo del origen el arnés:
1. Sustituye `globalThis.Date` por un reloj fijo: `new Date()` sin argumentos y `Date.now()` devuelven el instante
   de la petición en curso; `new Date(args)`, `Date.parse`, `Date.UTC` se comportan igual que el original;
   `x instanceof Date` sigue siendo verdadero. El reloj no avanza dentro de un caso.
2. Define `globalThis.crypto.randomUUID` (con `Object.defineProperty`, `configurable: true, writable: true`) como
   contador: devuelve `"00000000-0000-4000-8000-" + String(n).padStart(12, "0")`, con `n` empezando en `ids.desde`
   de la petición y sumando 1 por llamada.
3. Redirige `console.log/info/warn/error/debug` a stderr (el dominio no puede ensuciar el protocolo).
No se controlan `Math.random`, `crypto.getRandomValues` ni `performance.now()`: los detecta la regla de estabilidad.

Los módulos se cargan con `await import(pathToFileURL(rutaReal).href)`, una vez por proceso, sin modificarlos.
Validación de `modulo`: cadena relativa POSIX, sin segmento `..`, sin `/` inicial, extensión `.ts|.mts|.mjs|.js`;
`fs.realpathSync(path.join(origen, modulo))` debe empezar por `fs.realpathSync(origen) + path.sep` y ser archivo
regular. Si no: fallo `ruta_fuera_del_origen` (o `modulo_no_carga` si no existe o el `import` lanza).

Petición de operación:
```json
{"id":"c1","tipo":"operacion","modulo":"dominio.ts","funcion":"act","estado_inicial":{},"entrada":{},
 "actor":null,"reloj":"2026-03-04T05:06:07.000Z","ids":{"desde":1}}
```
Llamada: `fn(estado, entrada)` si `actor` es `null`; `fn(estado, entrada, actor)` si es texto. `estado` es el objeto
recién salido de `JSON.parse` de esa línea (cada caso tiene su copia; el arnés no reutiliza objetos entre casos).
Si la función devuelve una promesa, se espera. Respuesta:
```json
{"id":"c1","aceptada":true,"estado_final":{},"retorno_es_entrada":true,"entrada_mutada":true,
 "entrada_tras":null,"ids_usados":2}
{"id":"c2","aceptada":false,"error":{"nombre":"Error","mensaje":"texto literal"},
 "traza":[{"modulo":"dominio.ts","funcion":"check","linea":5,"columna":63}],
 "estado_final":{},"retorno_es_entrada":false,"entrada_mutada":false,"entrada_tras":null,"ids_usados":0}
```
- `estado_final`: aceptada → **el valor que la función devuelve** (tras esperar la promesa). Debe ser un objeto
  no nulo y no arreglo; si no lo es, la respuesta es el fallo `retorno_no_es_objeto` (no hay dorado posible).
  Rechazada → `estado_inicial` **sin cambios**, tal como llegó en la petición (el arnés guarda una segunda copia
  de `JSON.parse` antes de llamar); si el dominio mutó su entrada antes de lanzar, eso solo se informa en
  `entrada_mutada`/`entrada_tras`.
- `retorno_es_entrada`: identidad `retorno === estado` (`false` en un rechazo). `entrada_mutada`:
  `JSON.stringify(estado)` cambió.
- `entrada_tras`: la entrada tras la llamada **solo** si `entrada_mutada && !(aceptada && retorno_es_entrada)`;
  si no, `null`.
- Estos tres campos y `error.nombre` son **observaciones**: el orquestador los guarda en `observaciones.jsonl`,
  nunca en el dorado (Tarea 3).
- `error.nombre` = `e.name`, `error.mensaje` = `e.message` literal; si lo lanzado no es `Error`:
  `{"nombre":"(no Error)","mensaje":String(e)}`.
- `traza`: marcos de `e.stack` que casan con `file://<ruta>:<línea>:<columna>` y cuya ruta está dentro del origen,
  en el orden de la pila; `modulo` relativo al origen; `funcion` es el nombre del marco sin el prefijo `Module.`
  (cadena vacía si no hay). Línea y columna 1-based tal como las da V8.

Petición de consulta: `{"id","tipo":"consulta","modulo","funcion","estado":{…}|null,"args":[…],"reloj","ids"}`.
Llamada: `fn(estado, ...args)` si `estado` no es `null`; `fn(...args)` si es `null`. Respuesta:
`{"id","valor":<JSON>}` (un `undefined` se serializa `null`) o `{"id","error":{…},"traza":[…]}`.

Fallo del arnés (no del dominio): `{"id":<id o null>,"fallo":{"codigo":"…","mensaje":"…"}}` con códigos
`peticion_invalida` (línea no JSON, `tipo` desconocido, `reloj` que no casa
`^\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d\.\d{3}Z$`, `ids.desde` no entero >= 1, falta un campo), `ruta_fuera_del_origen`,
`modulo_no_carga`, `funcion_ausente`, `retorno_no_es_objeto`. Un fallo no detiene el proceso: sigue con la
línea siguiente.

### Fixture (contenido exacto; una rama por línea, como los MVP)

`data-py/tests/traductor/fixtures/juguete/apoyo.ts`:
```ts
export const limpio=(v:any,max=80)=>String(v||'').trim().slice(0,max);
```
`data-py/tests/traductor/fixtures/juguete/dominio.ts`:
```ts
import {limpio} from './apoyo.ts';
export type Herramienta={id:string;nombre:string;disponibles:number};
export type Estado={herramientas:Herramienta[];prestamos:any[];bitacora:any[];vistos:string[]};
export function seed():Estado{return {herramientas:[{id:'h1',nombre:'Taladro',disponibles:2},{id:'h2',nombre:'Sierra',disponibles:0}],prestamos:[],bitacora:[],vistos:[]}}
function check(ok:unknown,msg:string):asserts ok{if(!ok)throw new Error(msg)}
function cantidad(v:any){const n=Number(v);check(Number.isSafeInteger(n)&&n>0,'Cantidad inválida');return n}
export function pendientes(s:Estado,persona:string){return s.prestamos.filter(p=>p.persona===persona&&!p.devuelto).reduce((a,p)=>a+p.cantidad,0)}
export function act(original:Estado,a:any){check(typeof a.requestId==='string'&&a.requestId.length>5,'Falta identificador de operación');if(original.vistos.includes(a.requestId))return structuredClone(original);const s=structuredClone(original);const ahora=new Date().toISOString();
if(a.type==='prestar'){const h=s.herramientas.find(x=>x.id===a.herramienta);check(h,'Herramienta inválida');check(limpio(a.persona),'Indica la persona');const n=cantidad(a.cantidad);check(h.disponibles>=n,`Sin existencias: ${h.nombre}`);h.disponibles-=n;s.prestamos.push({id:crypto.randomUUID(),fecha:ahora,herramienta:h.id,persona:limpio(a.persona),cantidad:n,devuelto:false})}
else if(a.type==='devolver'){const p=s.prestamos.find(x=>x.id===a.prestamo);check(p&&!p.devuelto,'Préstamo no disponible');p.devuelto=true;p.devueltoEn=ahora;s.herramientas.find(x=>x.id===p.herramienta)!.disponibles+=p.cantidad}
else if(a.type==='renombrar'){check(limpio(a.nombre),'Nombre obligatorio');const h=s.herramientas.find(x=>x.id===a.herramienta);check(h,'Herramienta inválida');h.nombre=limpio(a.nombre);console.log('renombrada')}
else throw new Error('Operación desconocida');
s.bitacora.push({id:crypto.randomUUID(),fecha:ahora,accion:a.type});s.vistos.push(a.requestId);Object.assign(original,s);return original}
```

### Tests de aceptación

`data-py/tests/traductor/conftest.py`:
```python
"""Utilidades de los tests del oráculo en proceso del traductor.

Los tests que ejecutan Node o el sandbox se omiten si falta la herramienta (el CI de GitHub no trae
Node con TypeScript, bwrap ni carga-segura). Con TRADUCTOR_EXIGIR_SANDBOX=1 la omisión es un fallo:
así la verificación local no queda verde sin haber probado nada.
"""

import json
import os
import shutil
import subprocess
from collections.abc import Callable
from pathlib import Path

import pytest

RAIZ_REPO = Path(__file__).resolve().parents[3]
ARNES = RAIZ_REPO / "data-py" / "src" / "hefesto_data" / "traductor" / "oraculo" / "arnes.mjs"
BANDERAS_NODE = ["--experimental-strip-types", "--disable-warning=ExperimentalWarning"]

# Fuera del scaffold (proyecto generado) no existen las fixtures ni traducciones/: no se recogen.
collect_ignore_glob: list[str] = [] if (RAIZ_REPO / "generador").is_dir() else ["test_oraculo_*.py"]

Llamar = Callable[[Path, list[dict[str, object]]], list[dict[str, object]]]


def _omitir(motivo: str) -> None:
    if os.environ.get("TRADUCTOR_EXIGIR_SANDBOX") == "1":
        pytest.fail(f"TRADUCTOR_EXIGIR_SANDBOX=1 y {motivo}")
    pytest.skip(motivo)


def _nodo_con_typescript() -> str | None:
    candidato = os.environ.get("ORACULO_NODE") or shutil.which("node")
    if candidato is None:
        return None
    try:
        sonda = subprocess.run(
            [candidato, "--experimental-strip-types", "-p", "String(process.features.typescript)"],
            capture_output=True,
            text=True,
            timeout=30,
            check=False,
        )
    except (OSError, subprocess.TimeoutExpired):
        return None
    return candidato if sonda.returncode == 0 and sonda.stdout.strip() == "strip" else None


@pytest.fixture(scope="session")
def nodo() -> str:
    encontrado = _nodo_con_typescript()
    if encontrado is None:
        _omitir("falta un Node >= 22.13 con soporte de TypeScript")
    assert encontrado is not None
    return encontrado


@pytest.fixture(scope="session")
def sandbox(nodo: str) -> None:
    if shutil.which("bwrap") is None:
        _omitir("falta bwrap")
    if not (Path.home() / "bin" / "carga-segura").is_file():
        _omitir("falta ~/bin/carga-segura")


@pytest.fixture
def arnes(nodo: str) -> Llamar:
    """Llama al arnés SIN sandbox: solo para fixtures propias del repo, nunca para un origen ajeno."""

    def llamar(origen: Path, peticiones: list[dict[str, object]]) -> list[dict[str, object]]:
        entrada = "".join(json.dumps(p, ensure_ascii=False) + "\n" for p in peticiones)
        proceso = subprocess.run(
            [nodo, *BANDERAS_NODE, str(ARNES), "--origen", str(origen)],
            input=entrada,
            capture_output=True,
            text=True,
            encoding="utf-8",
            timeout=60,
            check=False,
        )
        assert proceso.returncode == 0, proceso.stderr
        return [json.loads(linea) for linea in proceso.stdout.splitlines()]

    return llamar
```
(No hay fixture que esconda el esquema: los dorados se validan siempre contra el `dorado-v1` sellado del repo.)

`data-py/tests/traductor/test_oraculo_arnes.py`:
```python
"""Arnés Node del oráculo en proceso, contra el dominio de juguete (sin sandbox: es código propio)."""

import re
from collections.abc import Callable
from pathlib import Path

import pytest

FIXTURES = Path(__file__).resolve().parent / "fixtures"
JUGUETE = FIXTURES / "juguete"
ARNES = Path(__file__).resolve().parents[2] / "src/hefesto_data/traductor/oraculo/arnes.mjs"
RELOJ = "2026-03-04T05:06:07.000Z"

Llamar = Callable[[Path, list[dict[str, object]]], list[dict[str, object]]]


def uuid(n: int) -> str:
    return f"00000000-0000-4000-8000-{n:012d}"


def operacion(
    ident: str, estado: object, entrada: dict[str, object], desde: int = 1
) -> dict[str, object]:
    return {
        "id": ident,
        "tipo": "operacion",
        "modulo": "dominio.ts",
        "funcion": "act",
        "estado_inicial": estado,
        "entrada": entrada,
        "actor": None,
        "reloj": RELOJ,
        "ids": {"desde": desde},
    }


def consulta(ident: str, funcion: str, estado: object, args: list[object]) -> dict[str, object]:
    return {
        "id": ident,
        "tipo": "consulta",
        "modulo": "dominio.ts",
        "funcion": funcion,
        "estado": estado,
        "args": args,
        "reloj": RELOJ,
        "ids": {"desde": 1},
    }


def semilla(arnes: Llamar) -> dict[str, object]:
    respuesta = arnes(JUGUETE, [consulta("s", "seed", None, [])])
    valor = respuesta[0]["valor"]
    assert isinstance(valor, dict)
    return valor


PRESTAR = {
    "requestId": "prestamo-ana-1",
    "type": "prestar",
    "herramienta": "h1",
    "persona": "Ana",
    "cantidad": 1,
}


def test_el_arnes_no_tiene_dependencias_npm() -> None:
    fuente = ARNES.read_text(encoding="utf-8")
    importados = re.findall(r"""(?:from|import)\s*\(?\s*['"]([^'"]+)['"]""", fuente)
    assert importados, "el arnés debe importar módulos node:"
    assert all(nombre.startswith("node:") for nombre in importados), importados


def test_reloj_e_ids_inyectados(arnes: Llamar) -> None:
    estado = semilla(arnes)
    uno, dos = arnes(
        JUGUETE, [operacion("a", estado, PRESTAR), operacion("b", estado, PRESTAR, desde=7)]
    )
    assert uno["aceptada"] is True
    final = uno["estado_final"]
    assert isinstance(final, dict)
    assert final["prestamos"] == [
        {
            "id": uuid(1),
            "fecha": RELOJ,
            "herramienta": "h1",
            "persona": "Ana",
            "cantidad": 1,
            "devuelto": False,
        }
    ]
    assert final["bitacora"] == [{"id": uuid(2), "fecha": RELOJ, "accion": "prestar"}]
    assert uno["ids_usados"] == 2
    final_dos = dos["estado_final"]
    assert isinstance(final_dos, dict)
    assert final_dos["prestamos"][0]["id"] == uuid(7)
    assert final_dos["bitacora"][0]["id"] == uuid(8)


def test_dos_corridas_dan_la_misma_respuesta(arnes: Llamar) -> None:
    estado = semilla(arnes)
    peticiones = [
        operacion("a", estado, PRESTAR),
        operacion("b", estado, {**PRESTAR, "herramienta": "h2"}),
        consulta("c", "pendientes", estado, ["Ana"]),
    ]
    assert arnes(JUGUETE, peticiones) == arnes(JUGUETE, peticiones)


def test_error_literal_y_traza_al_sitio_de_la_llamada(arnes: Llamar) -> None:
    estado = semilla(arnes)
    (respuesta,) = arnes(JUGUETE, [operacion("a", estado, {**PRESTAR, "herramienta": "h2"})])
    assert respuesta["aceptada"] is False
    assert respuesta["error"] == {"nombre": "Error", "mensaje": "Sin existencias: Sierra"}
    assert respuesta["estado_final"] == estado
    assert respuesta["entrada_mutada"] is False
    assert respuesta["ids_usados"] == 0
    traza = respuesta["traza"]
    assert isinstance(traza, list)
    assert traza[0]["modulo"] == "dominio.ts"
    assert traza[0]["funcion"] == "check"
    lineas = (JUGUETE / "dominio.ts").read_text(encoding="utf-8").splitlines()
    textos = [lineas[m["linea"] - 1][m["columna"] - 1 :] for m in traza]
    assert any(texto.startswith("check(h.disponibles>=n") for texto in textos), textos


def test_marco_del_ayudante_y_de_su_llamada(arnes: Llamar) -> None:
    estado = semilla(arnes)
    (respuesta,) = arnes(JUGUETE, [operacion("a", estado, {**PRESTAR, "cantidad": 0})])
    assert respuesta["error"] == {"nombre": "Error", "mensaje": "Cantidad inválida"}
    traza = respuesta["traza"]
    assert isinstance(traza, list)
    assert [m["funcion"] for m in traza[:3]] == ["check", "cantidad", "act"]
    lineas = (JUGUETE / "dominio.ts").read_text(encoding="utf-8").splitlines()
    assert lineas[traza[2]["linea"] - 1][traza[2]["columna"] - 1 :].startswith(
        "cantidad(a.cantidad)"
    )


def test_la_entrada_del_caso_no_queda_mutada_y_la_mutacion_se_informa(arnes: Llamar) -> None:
    estado = semilla(arnes)
    antes = repr(estado)
    uno, dos = arnes(JUGUETE, [operacion("a", estado, PRESTAR), operacion("b", estado, PRESTAR)])
    assert repr(estado) == antes
    assert uno["entrada_mutada"] is True
    assert uno["retorno_es_entrada"] is True
    assert uno["entrada_tras"] is None
    assert {**dos, "id": "a"} == uno, "el segundo caso no debe ver el estado que mutó el primero"


def test_idempotencia_repetido_con_carga_invalida_se_acepta(arnes: Llamar) -> None:
    estado = semilla(arnes)
    (primera,) = arnes(JUGUETE, [operacion("a", estado, PRESTAR)])
    tras = primera["estado_final"]
    repetida = {
        "requestId": "prestamo-ana-1",
        "type": "prestar",
        "herramienta": "no-existe",
        "cantidad": -5,
    }
    (segunda,) = arnes(JUGUETE, [operacion("b", tras, repetida, desde=3)])
    assert segunda["aceptada"] is True
    assert segunda["estado_final"] == tras
    assert segunda["retorno_es_entrada"] is False
    assert segunda["entrada_mutada"] is False
    assert segunda["ids_usados"] == 0


def test_un_rechazo_devuelve_el_estado_inicial_aunque_el_dominio_lo_mute(
    arnes: Llamar, tmp_path: Path
) -> None:
    (tmp_path / "d.ts").write_text(
        "export function act(s:any,a:any){s.tocado=a.v;throw new Error('no')}\n", encoding="utf-8"
    )
    peticion = {**operacion("a", {"x": 1}, {"v": 2}), "modulo": "d.ts"}
    (respuesta,) = arnes(tmp_path, [peticion])
    assert respuesta["aceptada"] is False
    assert respuesta["estado_final"] == {"x": 1}
    assert respuesta["entrada_mutada"] is True
    assert respuesta["retorno_es_entrada"] is False
    assert respuesta["entrada_tras"] == {"x": 1, "tocado": 2}


@pytest.mark.parametrize("retorno", ["5", "null", "[1]", "undefined"])
def test_un_retorno_que_no_es_objeto_es_un_fallo(
    arnes: Llamar, tmp_path: Path, retorno: str
) -> None:
    (tmp_path / "d.ts").write_text(
        f"export function act(s:any,a:any){{return {retorno}}}\n", encoding="utf-8"
    )
    (respuesta,) = arnes(tmp_path, [{**operacion("a", {}, {}), "modulo": "d.ts"}])
    assert respuesta == {
        "id": "a",
        "fallo": {"codigo": "retorno_no_es_objeto", "mensaje": respuesta["fallo"]["mensaje"]},
    }


def test_consulta_con_y_sin_estado(arnes: Llamar) -> None:
    estado = semilla(arnes)
    (primera,) = arnes(JUGUETE, [operacion("a", estado, PRESTAR)])
    con_estado, sin_estado = arnes(
        JUGUETE,
        [
            consulta("q1", "pendientes", primera["estado_final"], ["Ana"]),
            consulta("q2", "pendientes", None, []),
        ],
    )
    assert con_estado == {"id": "q1", "valor": 1}
    assert sin_estado["id"] == "q2"
    assert sin_estado["error"]["nombre"] == "TypeError"
    assert "valor" not in sin_estado


def test_console_del_dominio_no_ensucia_el_protocolo(arnes: Llamar) -> None:
    estado = semilla(arnes)
    renombrar = {
        "requestId": "renombrar-1",
        "type": "renombrar",
        "herramienta": "h1",
        "nombre": "Taladro percutor",
    }
    respuestas = arnes(
        JUGUETE, [operacion("a", estado, renombrar), consulta("q", "seed", None, [])]
    )
    assert [r["id"] for r in respuestas] == ["a", "q"]
    assert respuestas[0]["aceptada"] is True


@pytest.mark.parametrize(
    "modulo",
    [
        "../hostil/dominio.ts",
        "sub/../../hostil/dominio.ts",
        "/etc/passwd",
        str(JUGUETE / "dominio.ts"),
        "..",
    ],
)
def test_rechaza_rutas_fuera_del_origen(arnes: Llamar, modulo: str) -> None:
    peticion = {**consulta("q", "seed", None, []), "modulo": modulo}
    (respuesta,) = arnes(JUGUETE, [peticion])
    assert respuesta == {
        "id": "q",
        "fallo": {"codigo": "ruta_fuera_del_origen", "mensaje": respuesta["fallo"]["mensaje"]},
    }


def test_rechaza_un_enlace_simbolico_que_sale_del_origen(arnes: Llamar, tmp_path: Path) -> None:
    origen = tmp_path / "origen"
    origen.mkdir()
    (origen / "fuga.ts").symlink_to(JUGUETE / "dominio.ts")
    (respuesta,) = arnes(origen, [{**consulta("q", "seed", None, []), "modulo": "fuga.ts"}])
    assert respuesta["fallo"]["codigo"] == "ruta_fuera_del_origen"


def test_un_fallo_no_detiene_el_lote(arnes: Llamar) -> None:
    estado = semilla(arnes)
    respuestas = arnes(
        JUGUETE,
        [
            consulta("q1", "no_existe", None, []),
            {**consulta("q2", "seed", None, []), "tipo": "otra"},
            {**consulta("q3", "seed", None, []), "reloj": "ayer"},
            {**consulta("q4", "seed", None, []), "modulo": "ausente.ts"},
            {**operacion("q5", estado, PRESTAR), "ids": {"desde": 0}},
            consulta("q6", "seed", None, []),
        ],
    )
    assert [r["id"] for r in respuestas] == ["q1", "q2", "q3", "q4", "q5", "q6"]
    assert [r.get("fallo", {}).get("codigo") for r in respuestas] == [
        "funcion_ausente",
        "peticion_invalida",
        "peticion_invalida",
        "modulo_no_carga",
        "peticion_invalida",
        None,
    ]
    assert respuestas[5]["valor"] == estado
```

Verificación (escribir primero conftest, fixtures y test; el rojo es antes de crear `arnes.mjs`):
- rojo: `bash $S/verificar.sh traductor-oraculo-proceso 1 --rojo '~/bin/carga-segura tr-oraculo-1 -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_arnes.py'`
- verde: `bash $S/verificar.sh traductor-oraculo-proceso 1 '~/bin/carga-segura tr-oraculo-1 -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_arnes.py'`
  → salida 0, `21 passed`, ningún `skipped`.
- `bash $S/verificar.sh traductor-oraculo-proceso 1 'node --check data-py/src/hefesto_data/traductor/oraculo/arnes.mjs'` → salida 0, sin texto.

Criterios: los 21 tests en verde sin omisiones; `arnes.mjs` solo importa `node:*`; las fixtures son exactamente las
de este plan. Commit: `feat(traductor): arnés Node del oráculo en proceso con reloj e ids deterministas`.

## Tarea 2 — Sandbox bwrap por carga-segura

Archivos nuevos: `data-py/src/hefesto_data/traductor/oraculo/sandbox.py`,
`data-py/tests/traductor/fixtures/hostil/dominio.ts`, `data-py/tests/traductor/test_oraculo_sandbox.py`.

### Contrato de `sandbox.py` (mypy estricto; solo biblioteca estándar)

```python
ARNES: Path            # Path(__file__).resolve().parent / "arnes.mjs"
NOMBRE_TRABAJO = "oraculo-traductor"

@dataclass(frozen=True)
class Limites:
    tiempo_s: int = 20
    memoria_mb: int = 256

def resolver_nodo() -> Path: ...
def argumentos_bwrap(*, origen: Path, entrada: Path, nodo: Path, limites: Limites,
                     salida: Path | None = None, zona: str = "UTC") -> list[str]: ...
def comando(*, origen: Path, entrada: Path, nodo: Path, limites: Limites,
            salida: Path | None = None, zona: str = "UTC") -> list[str]: ...
def ejecutar_lote(*, origen: Path, peticiones: Sequence[Mapping[str, object]],
                  limites: Limites | None = None, salida: Path | None = None,
                  zona: str = "UTC") -> list[dict[str, object]]: ...
```
(`limites=None` equivale a `Limites()`; no se pone la llamada en el valor por omisión: ruff B008.)

- `resolver_nodo()`: `ORACULO_NODE` o `shutil.which("node")`, resuelto con `Path.resolve()`. Lo sondea con
  `[nodo, "--experimental-strip-types", "-p", "process.version+' '+String(process.features.typescript)"]`; exige
  versión >= 22.13.0 y `strip`. Si no: `PipelineError("nodo_no_disponible", "hace falta Node >= 22.13 con TypeScript")`.
- `argumentos_bwrap` es **pura** (no toca el disco). Devuelve exactamente, en este orden:
  ```
  --unshare-all --die-with-parent --new-session --cap-drop ALL --clearenv
  --setenv PATH /usr/bin:/bin --setenv HOME /tmp --setenv TZ <zona> --setenv LANG C.UTF-8
  --ro-bind /usr /usr --ro-bind /etc /etc --ro-bind-try /opt /opt
  --symlink usr/bin /bin --symlink usr/lib /lib --symlink usr/lib64 /lib64 --symlink usr/sbin /sbin
  --proc /proc --dev /dev --tmpfs /tmp
  [--ro-bind <prefijo de nodo> /nodo]            # solo si nodo NO está bajo /usr ni /opt
  --ro-bind <origen> /origen --ro-bind <ARNES> /arnes/arnes.mjs --ro-bind <entrada> /entrada
  [--bind <salida> /salida --setenv NODE_V8_COVERAGE /salida/cobertura]   # solo si salida no es None
  --chdir /tmp
  <nodo dentro> --max-old-space-size=<memoria_mb> --experimental-strip-types
  --disable-warning=ExperimentalWarning /arnes/arnes.mjs --origen /origen --peticiones /entrada/peticiones.jsonl
  ```
  `<prefijo de nodo>` = `nodo.parent.parent` (el directorio que contiene `bin/node`); `<nodo dentro>` = la ruta
  original si está bajo `/usr` o `/opt`, si no `/nodo/bin/node`. Si el prefijo es `/`, es el HOME o es ancestro del
  HOME: `PipelineError("nodo_no_disponible", …)`. Nunca aparece el HOME ni `--ro-bind / /`. La red la quita
  `--unshare-all` (incluye `--unshare-net`).
- `comando(...)` = `[str(Path.home() / "bin" / "carga-segura"), NOMBRE_TRABAJO, "--", "timeout", "--kill-after=2",
  str(limites.tiempo_s), "bwrap", *argumentos_bwrap(...)]`.
- `ejecutar_lote`:
  1. Lista vacía → `[]` sin lanzar nada. Ids repetidos en el lote → `PipelineError("peticion_invalida", …)`.
  2. Si `~/bin/carga-segura` no es un archivo → `PipelineError("carga_segura_ausente", "falta ~/bin/carga-segura")`
     (se comprueba antes que Node). **No hay camino sin carga-segura ni sin bwrap.**
  3. `origen` debe ser un directorio existente (`PipelineError("origen_invalido", …)`); se pasa resuelto.
  4. Crea un directorio temporal privado (`tempfile.mkdtemp(prefix="oraculo-")`), escribe `peticiones.jsonl`
     (una petición por línea, `ensure_ascii=False`), lo monta como `/entrada` y lo borra al terminar (`finally`).
  5. Lanza `comando(...)` con `subprocess.run(..., capture_output=True, text=True, encoding="utf-8", check=False)`
     y `stdin=subprocess.DEVNULL`. Sin `shell=True`. (`# nosec B404`/`# nosec B603` con el motivo en el comentario;
     las cadenas `/tmp` de dentro del sandbox llevan `# nosec B108`.)
  6. Empareja respuestas por orden: la línea `i` debe ser JSON con el `id` de la petición `i`. La primera petición
     sin respuesta válida recibe `{"id":…,"fallo":{"codigo":C,"mensaje":…}}` con `C = "tiempo_agotado"` si el
     código de salida es 124 o 137, `"salida_ilegible"` si hubo una línea que no casa, y `"proceso_terminado"` en
     otro caso (el mensaje lleva el código de salida, nunca stderr completo: máximo 200 caracteres). Las peticiones
     siguientes se relanzan en un proceso nuevo (bucle hasta agotar la lista).
  7. Devuelve una respuesta por petición, en orden.

### Fixture `data-py/tests/traductor/fixtures/hostil/dominio.ts` (contenido exacto)
```ts
import net from 'node:net';
import fs from 'node:fs';
export function seed(){return {ok:true}}
export function act(s:any,a:any):any{
if(a.type==='eco')return {...s,eco:a.valor};
if(a.type==='red')return fetch('http://example.com/').then(r=>({...s,estado:r.status}));
if(a.type==='socket')return new Promise((ok,falla)=>{const c=net.connect(80,'1.1.1.1');c.on('connect',()=>{c.destroy();ok({...s,conectado:true})});c.on('error',(e:any)=>falla(new Error('socket:'+e.code)))});
if(a.type==='entorno')return {...s,home:process.env.HOME,claves:Object.keys(process.env).sort(),visibles:a.rutas.filter((r:string)=>fs.existsSync(r))};
if(a.type==='escribir'){fs.writeFileSync(a.ruta,'x');return {...s,escrito:a.ruta}}
if(a.type==='bucle'){for(;;){}}
if(a.type==='memoria'){const bloques:any[]=[];for(;;)bloques.push(new Array(1000000).fill(1))}
throw new Error('Operación desconocida')}
```
Este dominio **solo** se ejecuta dentro del sandbox (intenta salir a la red).

### Test de aceptación `data-py/tests/traductor/test_oraculo_sandbox.py`
```python
"""Sandbox del oráculo: bwrap sin red, sin HOME, solo lectura, con topes, siempre por carga-segura."""

import time
from pathlib import Path

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.traductor.oraculo.sandbox import (
    ARNES,
    NOMBRE_TRABAJO,
    Limites,
    argumentos_bwrap,
    comando,
    ejecutar_lote,
)

FIXTURES = Path(__file__).resolve().parent / "fixtures"
JUGUETE = FIXTURES / "juguete"
HOSTIL = FIXTURES / "hostil"
RELOJ = "2026-03-04T05:06:07.000Z"

BASE = [
    "--unshare-all",
    "--die-with-parent",
    "--new-session",
    "--cap-drop",
    "ALL",
    "--clearenv",
    "--setenv",
    "PATH",
    "/usr/bin:/bin",
    "--setenv",
    "HOME",
    "/tmp",
    "--setenv",
    "TZ",
    "UTC",
    "--setenv",
    "LANG",
    "C.UTF-8",
    "--ro-bind",
    "/usr",
    "/usr",
    "--ro-bind",
    "/etc",
    "/etc",
    "--ro-bind-try",
    "/opt",
    "/opt",
    "--symlink",
    "usr/bin",
    "/bin",
    "--symlink",
    "usr/lib",
    "/lib",
    "--symlink",
    "usr/lib64",
    "/lib64",
    "--symlink",
    "usr/sbin",
    "/sbin",
    "--proc",
    "/proc",
    "--dev",
    "/dev",
    "--tmpfs",
    "/tmp",
]
MONTAJES = [
    "--ro-bind",
    "/srv/origen",
    "/origen",
    "--ro-bind",
    str(ARNES),
    "/arnes/arnes.mjs",
    "--ro-bind",
    "/srv/entrada",
    "/entrada",
]
COLA = [
    "--max-old-space-size=128",
    "--experimental-strip-types",
    "--disable-warning=ExperimentalWarning",
    "/arnes/arnes.mjs",
    "--origen",
    "/origen",
    "--peticiones",
    "/entrada/peticiones.jsonl",
]
LIMITES = Limites(tiempo_s=5, memoria_mb=128)


def hostil(ident: str, entrada: dict[str, object]) -> dict[str, object]:
    return {
        "id": ident,
        "tipo": "operacion",
        "modulo": "dominio.ts",
        "funcion": "act",
        "estado_inicial": {"ok": True},
        "entrada": entrada,
        "actor": None,
        "reloj": RELOJ,
        "ids": {"desde": 1},
    }


def semilla(modulo: str = "dominio.ts") -> dict[str, object]:
    return {
        "id": "s",
        "tipo": "consulta",
        "modulo": modulo,
        "funcion": "seed",
        "estado": None,
        "args": [],
        "reloj": RELOJ,
        "ids": {"desde": 1},
    }


def test_argumentos_exactos_con_node_del_sistema() -> None:
    args = argumentos_bwrap(
        origen=Path("/srv/origen"),
        entrada=Path("/srv/entrada"),
        nodo=Path("/usr/bin/node"),
        limites=LIMITES,
    )
    assert args == [*BASE, *MONTAJES, "--chdir", "/tmp", "/usr/bin/node", *COLA]


def test_node_fuera_de_usr_monta_solo_su_prefijo() -> None:
    args = argumentos_bwrap(
        origen=Path("/srv/origen"),
        entrada=Path("/srv/entrada"),
        nodo=Path("/srv/nvm/versions/node/v22.23.4/bin/node"),
        limites=LIMITES,
        salida=Path("/srv/salida"),
        zona="America/Santiago",
    )
    base = [*BASE]
    base[base.index("UTC")] = "America/Santiago"
    assert args == [
        *base,
        "--ro-bind",
        "/srv/nvm/versions/node/v22.23.4",
        "/nodo",
        *MONTAJES,
        "--bind",
        "/srv/salida",
        "/salida",
        "--setenv",
        "NODE_V8_COVERAGE",
        "/salida/cobertura",
        "--chdir",
        "/tmp",
        "/nodo/bin/node",
        *COLA,
    ]


def test_nunca_monta_la_raiz_ni_el_home() -> None:
    args = argumentos_bwrap(
        origen=Path("/srv/origen"),
        entrada=Path("/srv/entrada"),
        nodo=Path("/usr/bin/node"),
        limites=LIMITES,
    )
    ternas = list(zip(args, args[1:], args[2:], strict=False))
    assert ("--ro-bind", "/", "/") not in ternas
    assert ("--bind", "/", "/") not in ternas
    assert "--unshare-all" in args
    assert "--share-net" not in args
    # El arnés puede vivir bajo el HOME (worktree local): lo prohibido es montar el HOME entero o un ancestro.
    home = Path.home()
    montajes = {"--bind", "--ro-bind", "--ro-bind-try", "--dev-bind"}
    fuentes = [Path(args[i + 1]) for i, a in enumerate(args[:-1]) if a in montajes]
    assert fuentes
    assert not any(fuente == home or fuente in home.parents for fuente in fuentes)


@pytest.mark.parametrize("nodo", ["/bin/node", str(Path.home() / "bin" / "node")])
def test_no_acepta_un_node_cuyo_prefijo_expone_la_raiz_o_el_home(nodo: str) -> None:
    with pytest.raises(PipelineError) as error:
        argumentos_bwrap(
            origen=Path("/srv/origen"),
            entrada=Path("/srv/entrada"),
            nodo=Path(nodo),
            limites=LIMITES,
        )
    assert error.value.code == "nodo_no_disponible"


def test_el_comando_pasa_por_carga_segura_y_timeout() -> None:
    orden = comando(
        origen=Path("/srv/origen"),
        entrada=Path("/srv/entrada"),
        nodo=Path("/usr/bin/node"),
        limites=LIMITES,
    )
    assert orden[:7] == [
        str(Path.home() / "bin" / "carga-segura"),
        NOMBRE_TRABAJO,
        "--",
        "timeout",
        "--kill-after=2",
        "5",
        "bwrap",
    ]
    assert orden[7:] == [*BASE, *MONTAJES, "--chdir", "/tmp", "/usr/bin/node", *COLA]
    assert NOMBRE_TRABAJO == "oraculo-traductor"


def test_sin_carga_segura_no_ejecuta(monkeypatch: pytest.MonkeyPatch, tmp_path: Path) -> None:
    monkeypatch.setattr(Path, "home", classmethod(lambda cls: tmp_path))
    with pytest.raises(PipelineError) as error:
        ejecutar_lote(origen=JUGUETE, peticiones=[semilla()])
    assert error.value.code == "carga_segura_ausente"


def test_lote_vacio_no_lanza_nada(monkeypatch: pytest.MonkeyPatch, tmp_path: Path) -> None:
    monkeypatch.setattr(Path, "home", classmethod(lambda cls: tmp_path))
    assert ejecutar_lote(origen=JUGUETE, peticiones=[]) == []


def test_ids_repetidos_en_el_lote() -> None:
    with pytest.raises(PipelineError) as error:
        ejecutar_lote(origen=JUGUETE, peticiones=[semilla(), semilla()])
    assert error.value.code == "peticion_invalida"


def test_el_juguete_corre_dentro_del_sandbox(sandbox: None) -> None:
    (respuesta,) = ejecutar_lote(origen=JUGUETE, peticiones=[semilla()])
    valor = respuesta["valor"]
    assert isinstance(valor, dict)
    assert [h["id"] for h in valor["herramientas"]] == ["h1", "h2"]


def test_sin_red(sandbox: None) -> None:
    eco, red, socket = ejecutar_lote(
        origen=HOSTIL,
        peticiones=[
            hostil("eco", {"type": "eco", "valor": 7}),
            hostil("red", {"type": "red"}),
            hostil("socket", {"type": "socket"}),
        ],
    )
    assert eco["aceptada"] is True, "control: el dominio hostil carga y responde"
    assert red["aceptada"] is False
    assert red["error"] == {"nombre": "TypeError", "mensaje": "fetch failed"}
    assert socket["aceptada"] is False
    assert str(socket["error"]["mensaje"]).startswith("socket:E")  # type: ignore[index]


def test_sin_home_real_ni_entorno_del_host(sandbox: None, monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("SECRETO_DE_PRUEBA", "no-debe-verse")
    rutas = [str(Path.home()), str(Path.home() / ".ssh"), "/home", "/root", "/mnt", "/var"]
    (respuesta,) = ejecutar_lote(
        origen=HOSTIL, peticiones=[hostil("e", {"type": "entorno", "rutas": rutas})]
    )
    final = respuesta["estado_final"]
    assert isinstance(final, dict)
    assert final["home"] == "/tmp"
    assert final["visibles"] == []
    assert set(final["claves"]) <= {"HOME", "LANG", "PATH", "PWD", "TZ"}


def test_solo_lectura_salvo_el_temporal(sandbox: None) -> None:
    origen, sistema, temporal = ejecutar_lote(
        origen=HOSTIL,
        peticiones=[
            hostil("o", {"type": "escribir", "ruta": "/origen/intruso"}),
            hostil("u", {"type": "escribir", "ruta": "/usr/intruso"}),
            hostil("t", {"type": "escribir", "ruta": "/tmp/permitido"}),
        ],
    )
    assert origen["aceptada"] is False
    assert "EROFS" in str(origen["error"])
    assert sistema["aceptada"] is False
    assert "EROFS" in str(sistema["error"])
    assert temporal["aceptada"] is True
    assert not (HOSTIL / "intruso").exists()
    assert not Path("/tmp/permitido").exists(), "el /tmp del sandbox es un tmpfs propio"


def test_tope_de_tiempo_corta_el_bucle_y_sigue_con_el_resto(sandbox: None) -> None:
    inicio = time.monotonic()
    antes, bucle, despues = ejecutar_lote(
        origen=HOSTIL,
        peticiones=[
            hostil("antes", {"type": "eco", "valor": 1}),
            hostil("bucle", {"type": "bucle"}),
            hostil("despues", {"type": "eco", "valor": 2}),
        ],
        limites=Limites(tiempo_s=3, memoria_mb=128),
    )
    assert antes["aceptada"] is True
    assert bucle["fallo"]["codigo"] == "tiempo_agotado"  # type: ignore[index]
    assert despues["aceptada"] is True
    assert time.monotonic() - inicio < 60


def test_tope_de_memoria_no_tumba_el_lote(sandbox: None) -> None:
    memoria, despues = ejecutar_lote(
        origen=HOSTIL,
        peticiones=[
            hostil("memoria", {"type": "memoria"}),
            hostil("despues", {"type": "eco", "valor": 2}),
        ],
        limites=Limites(tiempo_s=30, memoria_mb=64),
    )
    assert memoria["fallo"]["codigo"] in {"proceso_terminado", "tiempo_agotado"}  # type: ignore[index]
    assert despues["aceptada"] is True


def test_el_arnes_rechaza_rutas_fuera_del_origen_tambien_en_el_sandbox(sandbox: None) -> None:
    fuga, absoluta = ejecutar_lote(
        origen=JUGUETE,
        peticiones=[
            {**semilla("../arnes/arnes.mjs"), "id": "fuga"},
            {**semilla("/arnes/arnes.mjs"), "id": "absoluta"},
        ],
    )
    assert fuga["fallo"]["codigo"] == "ruta_fuera_del_origen"  # type: ignore[index]
    assert absoluta["fallo"]["codigo"] == "ruta_fuera_del_origen"  # type: ignore[index]


def test_la_cobertura_de_v8_queda_en_la_salida(sandbox: None, tmp_path: Path) -> None:
    ejecutar_lote(origen=JUGUETE, peticiones=[semilla()], salida=tmp_path)
    assert list((tmp_path / "cobertura").glob("*.json"))
```

Verificación:
- rojo: `bash $S/verificar.sh traductor-oraculo-proceso 2 --rojo '~/bin/carga-segura tr-oraculo-2 -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_sandbox.py'`
- verde: el mismo comando sin `--rojo` → salida 0, `17 passed`, ningún `skipped`.
- `bash $S/verificar.sh traductor-oraculo-proceso 2 '~/bin/carga-segura tr-oraculo-2 -- env -C data-py uv run --locked --all-extras mypy'` → `Success: no issues found`.
- `bash $S/verificar.sh traductor-oraculo-proceso 2 '~/bin/carga-segura tr-oraculo-2 -- env -C data-py uv run --locked --all-extras bandit -q -r src'` → salida 0.

Criterios: argumentos de bwrap idénticos a los del test; ningún camino de ejecución sin carga-segura+timeout+bwrap;
los tests de red, HOME, solo lectura, tiempo y memoria en verde. Commit:
`feat(traductor): sandbox bwrap sin red para ejecutar el dominio de origen`.

## Tarea 3 — Orquestador: casos, dorados `dorado-v1`, estabilidad y CLI

Archivos nuevos: `data-py/src/hefesto_data/traductor/oraculo/casos.py`,
`data-py/src/hefesto_data/traductor/oraculo/grabador.py`,
`data-py/tests/traductor/fixtures/juguete.perfil.json`, `data-py/tests/traductor/fixtures/juguete.casos.json`,
`data-py/tests/traductor/fixtures/inestable/dominio.ts`, `data-py/tests/traductor/fixtures/inestable.perfil.json`,
`data-py/tests/traductor/fixtures/inestable.casos.json`, `data-py/tests/traductor/test_oraculo_grabador.py`.
Archivos modificados: `data-py/src/hefesto_data/cli.py`, `data-py/pyproject.toml`, `data-py/uv.lock`, `data-py/README.md`.

### Extra `traductor`
En `data-py/pyproject.toml`, bajo `[project.optional-dependencies]`, después de `importer`:
```toml
traductor = [
    "jsonschema>=4.23,<5",
]
```
Regenerar el candado con `env -C data-py uv lock` (no cambia versiones: jsonschema ya está fijado por `importer`).
El extra y el candado son de este carril (`traductor-contratos` no los toca). `jsonschema` no se importa
directamente: llega **diferido** a través de `hefesto_data.traductor.contracts` (paso 0 de `grabar`).

### Formatos

`perfil-oraculo-v1` (cómo se llama al dominio):
```json
{"formato":"perfil-oraculo-v1","slug":"juguete",
 "operacion":{"modulo":"dominio.ts","funcion":"act","con_actor":false,"campo_operacion":"type","campo_idempotencia":"requestId"},
 "semilla":{"modulo":"dominio.ts","funcion":"seed"},
 "consultas":{"pendientes":{"modulo":"dominio.ts","funcion":"pendientes"}},
 "precondiciones":{"modulos":["dominio.ts"],"funciones":["check","cantidad"]},
 "reloj_base":"2026-01-01T12:00:00.000Z","zona":"UTC","limites":{"tiempo_s":20,"memoria_mb":256}}
```
Ese es el contenido exacto de `juguete.perfil.json`. `campo_idempotencia` puede ser `null`. Cada clave de
`consultas` debe casar `^[a-z][a-z0-9_]{0,62}$` (es el `consulta` del dorado; `funcion` conserva el nombre del
origen); si no, `PipelineError("perfil_invalido", …)`.

`casos-v1` — contenido exacto de `juguete.casos.json`:
```json
{"formato":"casos-v1",
 "escenarios":[
  {"id":"basico","fuente":"generado","desde":"semilla","pasos":[
    {"operacion":{"requestId":"prestamo-ana-1","type":"prestar","herramienta":"h1","persona":"Ana","cantidad":1}},
    {"afirma":{"ruta":["herramientas",0,"disponibles"],"igual":1}},
    {"consulta":"pendientes","args":["Ana"],"igual":1},
    {"operacion":{"type":"prestar","herramienta":"h2","persona":"Ana","cantidad":1},"rechaza":"Sin existencias: Sierra"},
    {"operacion":{"type":"devolver","prestamo":{"$ruta":["prestamos",0,"id"]}}},
    {"operacion":{"requestId":"prestamo-ana-1","type":"prestar","herramienta":"no-existe","cantidad":-5}},
    {"consulta":"pendientes","args":["Ana"],"igual":0}
  ]}],
 "dirigidos":[
  {"id":"prestar","desde":"semilla",
   "feliz":{"type":"prestar","herramienta":"h1","persona":"Luis","cantidad":2},
   "violaciones":[
    {"id":"herramienta-invalida","cambio":{"herramienta":"zz"}},
    {"id":"sin-persona","quita":["persona"]},
    {"id":"cantidad-invalida","cambio":{"cantidad":0}},
    {"id":"sin-existencias","cambio":{"cantidad":3},"rechaza":"Sin existencias: Taladro"}]},
  {"id":"renombrar","desde":"semilla",
   "feliz":{"type":"renombrar","herramienta":"h1","nombre":"Taladro percutor"},
   "violaciones":[{"id":"sin-nombre","cambio":{"nombre":"  "}}]}]}
```

Semántica (todo lo resuelve Python; el arnés nunca ve `$ruta`):
- **Escenario**: cadena de pasos sobre un estado. `desde`: `"semilla"`, `{"semilla":true,"parche":[…]}`,
  `{"escenario":"<id anterior>"}` o `{"escenario":"<id>","parche":[…]}` (estado final de la cadena de un escenario
  definido antes en el orden de carga). `parche` = lista de `{"ruta":[…],"valor":…}` aplicada sobre una copia
  (la última clave puede no existir; índices negativos válidos en listas).
- Tipos de paso (exactamente una de estas claves):
  - `operacion` (+ `rechaza` opcional: texto que debe estar contenido en `error.mensaje`; ausente = debe aceptarse).
  - `consulta` (+ `args`, + `sin_estado: true` para llamar sin estado, + `igual` opcional).
  - `afirma`: `{"ruta":[…],"igual":…}` contra el estado actual de la cadena. No genera dorado.
  - `suma`: `{"suma":[<paso consulta>,…],"igual":n}`; cada consulta interna genera su dorado y se afirma la suma.
- `{"$ruta":[…]}` en cualquier parte de una `operacion` o de `args` se sustituye por el valor en el estado actual
  de la cadena (claves de objeto como texto, índices de lista como enteros, negativos desde el final). Ruta que no
  existe → `PipelineError("ruta_inexistente", …)` con el id del paso.
- Estado de la cadena tras una operación: `estado_final` (el estado que la función devolvió) si fue aceptada; sin
  cambios si fue rechazada o hubo fallo.
- Id de paso (es el `id` del dorado y casa `^[a-z0-9][a-z0-9_.-]{0,119}$`): `e.<escenario>.<NNN>` (ordinal 1-based
  del paso, tres dígitos; las consultas de un `suma` añaden `.1`, `.2`…). Reloj del paso `n`: `reloj_base + n`
  segundos. `ids.desde` de la petición = 1 + ids usados antes en esa cadena.
- Si la operación no trae `campo_idempotencia` y el perfil lo define, se rellena con `<escenario>-<NNN>`.
- **Dirigido**: casos independientes sobre el mismo estado base (un solo lote al sandbox). Genera `d.<id>.feliz` y
  `d.<id>.<violación>`. Entrada de la violación = `feliz` con `cambio` (reemplazo superficial de claves), `quita`
  (claves eliminadas) y, si trae `desde`, otro estado base. `feliz` debe aceptarse; cada violación debe rechazarse
  (y contener `rechaza` si lo trae). Idempotencia automática: `d-<id>-<variante>`. Reloj: `reloj_base` más (pasos
  del escenario base + 1) segundos, o `reloj_base` si parte de la semilla. `ids.desde` = 1 + ids usados por la base.
- La semilla se obtiene una vez por repetición con una petición de consulta (`estado: null`, `args: []`); no es dorado.
- Ids de escenario, dirigido y violación: `^[a-z0-9][a-z0-9_-]{0,39}$` (sin punto: el punto separa el id del
  dorado). `fuente` de un escenario ∈ `test_origen|generado|cobertura|propuesto_llm` (el enum de `dorado-v1`);
  un escenario puede traer además `referencia` (texto libre, p. ej. el archivo de test de origen) que **no** viaja
  al dorado. Lo que no cumpla → `casos_invalidos`.

`dorado-v1` concreto: una línea por dorado en `dorados.jsonl`, en orden de generación, JSON canónico
(`json.dumps(sort_keys=True, separators=(",", ":"), ensure_ascii=False, allow_nan=False)`). Exactamente las claves
del esquema sellado, ni una más (se ven aquí con saltos de línea; en el archivo cada dorado es una sola línea):
```json
{"caso":{"actor":null,"entrada":{"cantidad":1,"herramienta":"h1","persona":"Ana","requestId":"prestamo-ana-1","type":"prestar"},
  "estado_inicial":{"bitacora":[],"herramientas":[…],"prestamos":[],"vistos":[]},
  "ids":["00000000-0000-4000-8000-000000000001","00000000-0000-4000-8000-000000000002"],
  "operacion":"prestar","reloj":"2026-01-01T12:00:01.000Z",
  "resultado":{"aceptada":true,"estado_final":{…}},"tipo":"operacion"},
 "dorado_version":"1","fuente":"generado","id":"e.basico.001","sintetico":true}
{"caso":{"actor":null,"entrada":{"requestId":"basico-004","type":"prestar",…},"estado_inicial":{…},"ids":[],
  "operacion":"prestar","reloj":"2026-01-01T12:00:04.000Z",
  "resultado":{"aceptada":false,"error":"Sin existencias: Sierra","estado_final":<idéntico a estado_inicial>},
  "tipo":"operacion"},
 "dorado_version":"1","fuente":"generado","id":"e.basico.004","sintetico":true}
{"caso":{"consulta":"pendientes","entrada":{"args":["Ana"]},"estado":{…},"reloj":"2026-01-01T12:00:03.000Z",
  "resultado":{"valor":1},"tipo":"consulta"},
 "dorado_version":"1","fuente":"generado","id":"e.basico.003","sintetico":true}
```
Reglas de construcción:
- `fuente` = la del escenario; en un dirigido, `"cobertura"`. `sintetico` siempre `true` (solo datos sintéticos).
- `operacion` = `identificador(entrada[campo_operacion])`: camelCase → snake_case
  (`re.sub(r"(?<=[a-z0-9])(?=[A-Z])", "_", v).lower()`; `receivePurchase` → `receive_purchase`). Si el campo falta,
  no es texto literal en el caso (un `$ruta` ahí no vale) o el resultado no casa `^[a-z][a-z0-9_]{0,62}$`: `PipelineError("operacion_no_identificable", …)` con
  el id del paso, **antes** de lanzar nada al sandbox. `entrada` conserva el valor original.
- `actor`: `null` si el perfil dice `con_actor: false` (POS y juguete).
- `ids` = los identificadores que el contador entregó en ese caso, en orden:
  `[f"00000000-0000-4000-8000-{n:012d}" for n in range(desde, desde + ids_usados)]` (`[]` si no consumió ninguno).
- `resultado` aceptado = `{"aceptada": true, "estado_final": <lo que la función devolvió>}`; rechazado =
  `{"aceptada": false, "error": error.mensaje, "estado_final": <estado_inicial sin cambios>}`.
- Consulta: `entrada` = `{"args": [...]}` (args ya resueltos); `estado` = el estado de la cadena, o `{}` en una
  consulta `sin_estado` (el esquema no admite `null`; la distinción va a la observación). `resultado` =
  `{"valor": …}` o `{"error": error.mensaje}`. Una consulta no lleva `actor` ni `ids`.
- La `traza` **no** entra al dorado (va a la cobertura, Tarea 4).

Observaciones (`observaciones.jsonl`, junto a `dorados.jsonl`): una línea canónica por dorado, mismo orden y mismo
`id`, con lo que no cabe en el contrato cerrado. **No** forman parte de la equivalencia (el motor nuevo no las
reproduce ni se comparan contra él); sirven para diagnosticar diferencias entre producción (usa el retorno) y los
tests del origen (usan la entrada mutada):
```json
{"entrada_mutada":true,"entrada_tras":null,"error_nombre":null,"id":"e.basico.001","retorno_es_entrada":true,"tipo":"operacion"}
{"error_nombre":null,"id":"e.basico.003","sin_estado":false,"tipo":"consulta"}
```
`error_nombre` = `error.nombre` del arnés en un rechazo o en una consulta con error; `null` si no hubo error.

### API
```python
# casos.py
def canonico(valor: object) -> str: ...
def resolver_rutas(valor: object, estado: object) -> object: ...
def expandir_dirigido(dirigido: Mapping[str, Any]) -> list[tuple[str, dict[str, Any]]]: ...   # [(variante, entrada)]
def cargar_perfil(ruta: Path) -> dict[str, Any]: ...       # PipelineError("perfil_invalido", …)
def cargar_casos(rutas: Sequence[Path]) -> dict[str, Any]: ...   # une archivos; PipelineError("casos_invalidos", …)
# grabador.py
def grabar(*, origen: Path, perfil: Path, casos: Sequence[Path], salida: Path) -> dict[str, Any]: ...
```
`cargar_casos` valida: `formato`, ids únicos (escenarios entre sí, dirigidos entre sí, violaciones dentro de su
dirigido) y con el patrón de arriba, `fuente` del enum, `desde` que apunta a un escenario **anterior**, cada paso
con exactamente una clave de tipo, consulta declarada en el perfil (esto último lo valida `grabar`). Archivos de más
de 4 MiB o JSON ilegible → `casos_invalidos`.

`grabar`:
0. **Antes de leer casos o lanzar nada**: import diferido de `hefesto_data.traductor.contracts` (`ImportError` →
   `PipelineError("extra_ausente", "instala con: uv sync --extra traductor")`) y llamada a `schemas_dir()`, que lanza
   `PipelineError("esquemas_no_encontrados", …)` si falta el esquema: **no hay grabación sin esquema**, ni rama
   «esquema ausente», ni variable propia para cambiar su ruta (la única es `HEFESTO_TRADUCTOR_SCHEMAS_DIR` del
   carril de contratos).
1. Ejecuta el plan completo **dos veces** (dos series independientes de `ejecutar_lote`). Solo la primera pasa
   `salida=<temporal>` al sandbox (cobertura de V8, Tarea 4).
2. Regla de estabilidad: por cada id, si la línea canónica del dorado **o** la de su observación difiere en un byte
   entre las dos repeticiones, o el id falta en una, el dorado **se descarta** (con su observación) y entra a
   `inestables` (`{"id":…,"motivo":"difiere"|"ausente"}`).
3. Un paso con `fallo` no genera dorado y entra a `fallos` (`{"id":…,"codigo":…}`).
4. Validación obligatoria: cada dorado estable pasa por `contract_errors("dorado-v1", dorado)`. Si alguno devuelve
   una lista no vacía: `PipelineError("dorado_invalido", "<n> dorados no cumplen dorado-v1: <id>, …")` (hasta 5 ids,
   nunca el contenido) **sin escribir** `dorados.jsonl` ni `observaciones.jsonl`. Sin errores:
   `informe["esquema"] = {"contrato":"dorado-v1","validado":true,"errores":0}`.
5. Escribe `salida/dorados.jsonl`, `salida/observaciones.jsonl` y `salida/informe-oraculo.json` (canónico + `\n`) y
   devuelve el informe:
```json
{"formato":"informe-oraculo-v1","slug":"juguete","nodo":"v22.23.4","origen_sha256":"<hex>",
 "dorados":{"total":13,"operaciones":11,"consultas":2,"aceptadas":5,"rechazadas":6},
 "operaciones":["devolver","prestar","renombrar"],"consultas":["pendientes"],
 "inestables":[],"fallos":[],
 "afirmaciones":{"explicitas":4,"fallidas":[]},
 "esquema":{"contrato":"dorado-v1","validado":true,"errores":0}}
```
`operaciones` y `consultas` listan los nombres **tal como van en los dorados** (snake_case), ordenados.
`origen_sha256`: sha256 de la concatenación, por orden de ruta, de `ruta\0contenido\0` de los módulos que nombra el
perfil. `afirmaciones.explicitas`: pasos de escenario con `afirma`, `igual` o `rechaza`. `afirmaciones.fallidas`:
`{"id":…,"clase":"afirma"|"igual"|"rechaza"|"debia_aceptar"|"debia_rechazar","esperado":…,"obtenido":…}`; una
afirmación fallida **no** descarta el dorado (la verdad la da el original; lo que está mal es el caso). El informe no
contiene rutas absolutas.

Fixtures de inestabilidad. `inestable/dominio.ts`:
```ts
export function seed(){return {valores:[] as any[]}}
export function act(s:any,a:any){const n=structuredClone(s);if(a.type==='fijo')n.valores.push(1);else if(a.type==='azar')n.valores.push(Math.random());else if(a.type==='mudo')throw new Error('');else throw new Error('Operación desconocida');return n}
```
(La rama `mudo` lanza un error con mensaje vacío: produce un dorado que el esquema sellado rechaza
—`error` exige `minLength: 1`— y así se prueba la validación obligatoria sin esquema falso.)
`inestable.perfil.json`: igual que el del juguete con `"slug":"inestable"`, `"campo_idempotencia":null`,
`"consultas":{}` y `"precondiciones":{"modulos":["dominio.ts"],"funciones":[]}`.
`inestable.casos.json`:
```json
{"formato":"casos-v1","escenarios":[
 {"id":"estable","fuente":"generado","desde":"semilla","pasos":[{"operacion":{"type":"fijo"}}]},
 {"id":"azaroso","fuente":"generado","desde":"semilla","pasos":[{"operacion":{"type":"azar"}}]}],
 "dirigidos":[]}
```

### CLI
`hefesto-data traducir-oraculo --origen DIR --perfil ARCHIVO --casos ARCHIVO [--casos ARCHIVO…] --salida DIR
[--estricto] [--json]`. Añadir `"traducir-oraculo"` a `_SUBCOMMANDS` (`cli.py:48`), su subparser (patrón de
`cli.py:213-228`, `--casos` con `action="append"`, `required=True`) y `_respond_traducir_oraculo` con import diferido
(patrón de `cli.py:312-331`; `ImportError` → `PipelineError("traductor_ausente", "el traductor no está instalado")`).
Con `--json`: `render("traducir-oraculo", data=informe)`. Sin `--json`, cinco líneas:
`dorados: N`, `precondiciones: E/T (P %)`, `no ejercitadas: K`, `inestables: I`, `afirmaciones fallidas: F`
(si el informe no trae la clave `precondiciones`, o su `total` es 0, las líneas 2 y 3 son
`precondiciones: sin medir` y `no ejercitadas: sin medir`). Con `--estricto`, tras escribir los archivos, si hay
inestables, fallos o afirmaciones fallidas: `PipelineError("oraculo_no_estricto", "<i> inestables, <f> fallos, <a>
afirmaciones fallidas")` → salida 1. En `data-py/README.md` añadir una sección corta `## traducir-oraculo` (qué hace,
el comando, que exige Node >= 22.13 con TypeScript, bwrap y `~/bin/carga-segura`, y que nunca corre con datos reales).

### Test de aceptación `data-py/tests/traductor/test_oraculo_grabador.py`
```python
"""Orquestador del oráculo: casos-v1, dorados dorado-v1, regla de estabilidad y CLI."""

import json
import tomllib
from pathlib import Path
from typing import Any

import pytest

from hefesto_data.cli import main
from hefesto_data.errors import PipelineError
from hefesto_data.traductor.oraculo.casos import (
    canonico,
    cargar_casos,
    expandir_dirigido,
    resolver_rutas,
)
from hefesto_data.traductor.contracts import contract_errors
from hefesto_data.traductor.oraculo.grabador import grabar

DATA_PY = Path(__file__).resolve().parents[2]
FIXTURES = Path(__file__).resolve().parent / "fixtures"
JUGUETE = FIXTURES / "juguete"
PERFIL = FIXTURES / "juguete.perfil.json"
CASOS = FIXTURES / "juguete.casos.json"
UUID_1 = "00000000-0000-4000-8000-000000000001"
UUID_2 = "00000000-0000-4000-8000-000000000002"
UUID_3 = "00000000-0000-4000-8000-000000000003"
RAIZ_DORADO = {"dorado_version", "id", "fuente", "sintetico", "caso"}


def _jsonl(ruta: Path) -> list[dict[str, Any]]:
    return [json.loads(linea) for linea in ruta.read_text(encoding="utf-8").splitlines()]


def dorados(salida: Path) -> dict[str, dict[str, Any]]:
    return {d["id"]: d for d in _jsonl(salida / "dorados.jsonl")}


def observaciones(salida: Path) -> dict[str, dict[str, Any]]:
    return {o["id"]: o for o in _jsonl(salida / "observaciones.jsonl")}


def test_el_extra_traductor_esta_declarado_y_en_el_candado() -> None:
    proyecto = tomllib.loads((DATA_PY / "pyproject.toml").read_text(encoding="utf-8"))
    assert proyecto["project"]["optional-dependencies"]["traductor"] == ["jsonschema>=4.23,<5"]
    candado = tomllib.loads((DATA_PY / "uv.lock").read_text(encoding="utf-8"))
    paquete = next(p for p in candado["package"] if p["name"] == "hefesto-data")
    assert {"name": "jsonschema"} in paquete["optional-dependencies"]["traductor"]


def test_canonico() -> None:
    assert canonico({"b": 1, "a": "ñ", "c": [1.5, None]}) == '{"a":"ñ","b":1,"c":[1.5,null]}'
    with pytest.raises(ValueError):
        canonico({"x": float("nan")})


def test_resolver_rutas() -> None:
    estado = {"a": [{"id": "x"}, {"id": "y"}], "b": {"c": 3}}
    valor = {"k": {"$ruta": ["a", -1, "id"]}, "l": [{"$ruta": ["a", 0]}, {"$ruta": ["b", "c"]}], "m": 1}
    assert resolver_rutas(valor, estado) == {"k": "y", "l": [{"id": "x"}, 3], "m": 1}
    for ruta in (["a", 5], ["z"], ["b", "c", "d"], ["a", "id"]):
        with pytest.raises(PipelineError) as error:
            resolver_rutas({"$ruta": ruta}, estado)
        assert error.value.code == "ruta_inexistente"


def test_expandir_dirigido() -> None:
    dirigido = {
        "id": "x",
        "desde": "semilla",
        "feliz": {"type": "t", "a": 1, "b": 2},
        "violaciones": [{"id": "v1", "cambio": {"a": 0}}, {"id": "v2", "quita": ["b"]}],
    }
    assert expandir_dirigido(dirigido) == [
        ("feliz", {"type": "t", "a": 1, "b": 2}),
        ("v1", {"type": "t", "a": 0, "b": 2}),
        ("v2", {"type": "t", "a": 1}),
    ]


@pytest.mark.parametrize(
    "contenido",
    [
        {"formato": "otro", "escenarios": [], "dirigidos": []},
        {
            "formato": "casos-v1",
            "dirigidos": [],
            "escenarios": [
                {"id": "a", "fuente": "generado", "desde": "semilla", "pasos": []},
                {"id": "a", "fuente": "generado", "desde": "semilla", "pasos": []},
            ],
        },
        {
            "formato": "casos-v1",
            "dirigidos": [],
            "escenarios": [
                {"id": "a", "fuente": "generado", "desde": {"escenario": "b"}, "pasos": []}
            ],
        },
        {
            "formato": "casos-v1",
            "dirigidos": [],
            "escenarios": [
                {
                    "id": "a",
                    "fuente": "generado",
                    "desde": "semilla",
                    "pasos": [{"operacion": {}, "consulta": "x"}],
                }
            ],
        },
        {
            "formato": "casos-v1",
            "dirigidos": [],
            "escenarios": [{"id": "a", "fuente": "fixture", "desde": "semilla", "pasos": []}],
        },
        {
            "formato": "casos-v1",
            "dirigidos": [],
            "escenarios": [{"id": "A.b", "fuente": "generado", "desde": "semilla", "pasos": []}],
        },
    ],
)
def test_casos_invalidos(tmp_path: Path, contenido: dict[str, Any]) -> None:
    archivo = tmp_path / "casos.json"
    archivo.write_text(json.dumps(contenido), encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        cargar_casos([archivo])
    assert error.value.code == "casos_invalidos"


def test_casos_ilegibles(tmp_path: Path) -> None:
    archivo = tmp_path / "casos.json"
    archivo.write_text("{no es json", encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        cargar_casos([archivo])
    assert error.value.code == "casos_invalidos"


def test_dos_grabaciones_dan_los_mismos_bytes(sandbox: None, tmp_path: Path) -> None:
    uno = grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path / "a")
    dos = grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path / "b")
    for nombre in ("dorados.jsonl", "observaciones.jsonl", "informe-oraculo.json"):
        assert (tmp_path / "a" / nombre).read_bytes() == (tmp_path / "b" / nombre).read_bytes()
    assert uno == dos
    assert uno["dorados"] == {
        "total": 13,
        "operaciones": 11,
        "consultas": 2,
        "aceptadas": 5,
        "rechazadas": 6,
    }
    assert uno["operaciones"] == ["devolver", "prestar", "renombrar"]
    assert uno["consultas"] == ["pendientes"]
    assert uno["inestables"] == []
    assert uno["fallos"] == []
    assert uno["afirmaciones"] == {"explicitas": 4, "fallidas": []}
    assert uno["esquema"] == {"contrato": "dorado-v1", "validado": True, "errores": 0}
    assert str(tmp_path) not in (tmp_path / "a" / "informe-oraculo.json").read_text(encoding="utf-8")


def test_cada_dorado_cumple_el_esquema_sellado(sandbox: None, tmp_path: Path) -> None:
    grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path)
    todos = _jsonl(tmp_path / "dorados.jsonl")
    assert len(todos) == 13
    for dorado in todos:
        assert contract_errors("dorado-v1", dorado) == [], dorado["id"]
        assert set(dorado) == RAIZ_DORADO
        assert dorado["dorado_version"] == "1"
        assert dorado["sintetico"] is True
        assert "formato" not in dorado


def test_contenido_y_orden_de_los_dorados(sandbox: None, tmp_path: Path) -> None:
    grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path)
    lineas = (tmp_path / "dorados.jsonl").read_text(encoding="utf-8").splitlines()
    assert [json.loads(linea)["id"] for linea in lineas] == [
        "e.basico.001",
        "e.basico.003",
        "e.basico.004",
        "e.basico.005",
        "e.basico.006",
        "e.basico.007",
        "d.prestar.feliz",
        "d.prestar.herramienta-invalida",
        "d.prestar.sin-persona",
        "d.prestar.cantidad-invalida",
        "d.prestar.sin-existencias",
        "d.renombrar.feliz",
        "d.renombrar.sin-nombre",
    ]
    assert all(linea == canonico(json.loads(linea)) for linea in lineas)
    por_id = dorados(tmp_path)
    primero = por_id["e.basico.001"]
    assert primero["fuente"] == "generado"
    caso = primero["caso"]
    assert set(caso) == {
        "tipo",
        "operacion",
        "estado_inicial",
        "entrada",
        "actor",
        "reloj",
        "ids",
        "resultado",
    }
    assert caso["tipo"] == "operacion"
    assert caso["operacion"] == "prestar"
    assert caso["actor"] is None
    assert caso["reloj"] == "2026-01-01T12:00:01.000Z"
    assert caso["ids"] == [UUID_1, UUID_2]
    assert caso["estado_inicial"]["prestamos"] == []
    assert caso["entrada"]["requestId"] == "prestamo-ana-1"
    assert set(caso["resultado"]) == {"aceptada", "estado_final"}
    assert caso["resultado"]["aceptada"] is True
    assert caso["resultado"]["estado_final"]["prestamos"] == [
        {
            "id": UUID_1,
            "fecha": "2026-01-01T12:00:01.000Z",
            "herramienta": "h1",
            "persona": "Ana",
            "cantidad": 1,
            "devuelto": False,
        }
    ]
    consulta = por_id["e.basico.003"]["caso"]
    assert set(consulta) == {"tipo", "consulta", "estado", "entrada", "reloj", "resultado"}
    assert consulta["tipo"] == "consulta"
    assert consulta["consulta"] == "pendientes"
    assert consulta["entrada"] == {"args": ["Ana"]}
    assert consulta["estado"] == caso["resultado"]["estado_final"]
    assert consulta["resultado"] == {"valor": 1}
    rechazo = por_id["e.basico.004"]["caso"]
    assert rechazo["entrada"]["requestId"] == "basico-004"
    assert rechazo["ids"] == []
    assert rechazo["resultado"] == {
        "aceptada": False,
        "error": "Sin existencias: Sierra",
        "estado_final": rechazo["estado_inicial"],
    }
    devolucion = por_id["e.basico.005"]["caso"]
    assert devolucion["entrada"]["prestamo"] == UUID_1, "$ruta resuelta contra el estado de la cadena"
    assert devolucion["ids"] == [UUID_3]
    assert devolucion["reloj"] == "2026-01-01T12:00:05.000Z"
    assert devolucion["estado_inicial"] == caso["resultado"]["estado_final"]
    dirigido = por_id["d.prestar.sin-persona"]
    assert dirigido["fuente"] == "cobertura"
    assert "persona" not in dirigido["caso"]["entrada"]
    assert dirigido["caso"]["entrada"]["requestId"] == "d-prestar-sin-persona"
    assert dirigido["caso"]["reloj"] == "2026-01-01T12:00:00.000Z"
    assert dirigido["caso"]["resultado"]["error"] == "Indica la persona"


def test_las_observaciones_van_aparte_y_alineadas(sandbox: None, tmp_path: Path) -> None:
    grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path)
    lineas = (tmp_path / "observaciones.jsonl").read_text(encoding="utf-8").splitlines()
    assert all(linea == canonico(json.loads(linea)) for linea in lineas)
    assert list(observaciones(tmp_path)) == list(dorados(tmp_path))
    por_id = observaciones(tmp_path)
    assert por_id["e.basico.001"] == {
        "id": "e.basico.001",
        "tipo": "operacion",
        "retorno_es_entrada": True,
        "entrada_mutada": True,
        "entrada_tras": None,
        "error_nombre": None,
    }
    assert por_id["e.basico.004"] == {
        "id": "e.basico.004",
        "tipo": "operacion",
        "retorno_es_entrada": False,
        "entrada_mutada": False,
        "entrada_tras": None,
        "error_nombre": "Error",
    }
    assert por_id["e.basico.003"] == {
        "id": "e.basico.003",
        "tipo": "consulta",
        "sin_estado": False,
        "error_nombre": None,
    }
    texto = (tmp_path / "dorados.jsonl").read_text(encoding="utf-8")
    for clave in ("retorno_es_entrada", "entrada_mutada", "entrada_tras", "ids_usados", "traza"):
        assert f'"{clave}"' not in texto


def test_dorado_de_idempotencia_repetido_con_carga_invalida(sandbox: None, tmp_path: Path) -> None:
    grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path)
    repetido = dorados(tmp_path)["e.basico.006"]["caso"]
    assert repetido["entrada"] == {
        "requestId": "prestamo-ana-1",
        "type": "prestar",
        "herramienta": "no-existe",
        "cantidad": -5,
    }
    assert repetido["resultado"] == {"aceptada": True, "estado_final": repetido["estado_inicial"]}
    assert repetido["ids"] == []
    assert observaciones(tmp_path)["e.basico.006"]["retorno_es_entrada"] is False


def test_una_afirmacion_fallida_se_informa_y_no_descarta_el_dorado(
    sandbox: None, tmp_path: Path
) -> None:
    casos = json.loads(CASOS.read_text(encoding="utf-8"))
    casos["escenarios"][0]["pasos"][2]["igual"] = 99
    casos["escenarios"][0]["pasos"][3]["rechaza"] = "otro mensaje"
    casos["dirigidos"][1]["violaciones"][0]["cambio"] = {"nombre": "válido"}
    archivo = tmp_path / "casos.json"
    archivo.write_text(json.dumps(casos, ensure_ascii=False), encoding="utf-8")
    informe = grabar(origen=JUGUETE, perfil=PERFIL, casos=[archivo], salida=tmp_path / "s")
    assert [(f["id"], f["clase"]) for f in informe["afirmaciones"]["fallidas"]] == [
        ("e.basico.003", "igual"),
        ("e.basico.004", "rechaza"),
        ("d.renombrar.sin-nombre", "debia_rechazar"),
    ]
    assert informe["dorados"]["total"] == 13


def test_lo_inestable_se_descarta_y_se_informa(sandbox: None, tmp_path: Path) -> None:
    informe = grabar(
        origen=FIXTURES / "inestable",
        perfil=FIXTURES / "inestable.perfil.json",
        casos=[FIXTURES / "inestable.casos.json"],
        salida=tmp_path,
    )
    assert informe["inestables"] == [{"id": "e.azaroso.001", "motivo": "difiere"}]
    assert list(dorados(tmp_path)) == ["e.estable.001"]
    assert list(observaciones(tmp_path)) == ["e.estable.001"]
    assert informe["dorados"]["total"] == 1


def test_sin_esquemas_no_hay_grabacion(tmp_path: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    vacio = tmp_path / "sin-esquemas"
    vacio.mkdir()
    monkeypatch.setenv("HEFESTO_TRADUCTOR_SCHEMAS_DIR", str(vacio))
    with pytest.raises(PipelineError) as error:
        grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path / "s")
    assert error.value.code == "esquemas_no_encontrados"
    assert not (tmp_path / "s" / "dorados.jsonl").exists()


def test_un_dorado_que_no_cumple_el_esquema_no_se_escribe(sandbox: None, tmp_path: Path) -> None:
    casos = {
        "formato": "casos-v1",
        "escenarios": [
            {
                "id": "mudo",
                "fuente": "generado",
                "desde": "semilla",
                "pasos": [{"operacion": {"type": "mudo"}, "rechaza": ""}],
            }
        ],
        "dirigidos": [],
    }
    archivo = tmp_path / "casos.json"
    archivo.write_text(json.dumps(casos), encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        grabar(
            origen=FIXTURES / "inestable",
            perfil=FIXTURES / "inestable.perfil.json",
            casos=[archivo],
            salida=tmp_path / "s",
        )
    assert error.value.code == "dorado_invalido"
    assert "e.mudo.001" in error.value.message
    assert not (tmp_path / "s" / "dorados.jsonl").exists()
    assert not (tmp_path / "s" / "observaciones.jsonl").exists()


def test_una_operacion_sin_nombre_identificable_no_llega_al_sandbox(tmp_path: Path) -> None:
    casos = {
        "formato": "casos-v1",
        "escenarios": [
            {
                "id": "anonima",
                "fuente": "generado",
                "desde": "semilla",
                "pasos": [{"operacion": {"herramienta": "h1"}}],
            }
        ],
        "dirigidos": [],
    }
    archivo = tmp_path / "casos.json"
    archivo.write_text(json.dumps(casos), encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        grabar(origen=JUGUETE, perfil=PERFIL, casos=[archivo], salida=tmp_path / "s")
    assert error.value.code == "operacion_no_identificable"


def test_cli_json(sandbox: None, tmp_path: Path, capsys: pytest.CaptureFixture[str]) -> None:
    argv = ["--json", "traducir-oraculo", "--origen", str(JUGUETE), "--perfil", str(PERFIL)]
    argv += ["--casos", str(CASOS), "--salida", str(tmp_path), "--estricto"]
    assert main(argv) == 0
    salida = capsys.readouterr()
    assert salida.err == ""
    sobre = json.loads(salida.out)
    assert sobre["ok"] is True
    assert sobre["command"] == "traducir-oraculo"
    assert sobre["data"]["dorados"]["total"] == 13
    assert (tmp_path / "dorados.jsonl").is_file()


def test_cli_humano(sandbox: None, tmp_path: Path, capsys: pytest.CaptureFixture[str]) -> None:
    argv = ["traducir-oraculo", "--origen", str(JUGUETE), "--perfil", str(PERFIL)]
    assert main([*argv, "--casos", str(CASOS), "--salida", str(tmp_path)]) == 0
    lineas = capsys.readouterr().out.splitlines()
    assert lineas[0] == "dorados: 13"
    assert lineas[3:] == ["inestables: 0", "afirmaciones fallidas: 0"]


def test_cli_estricto_falla_con_inestables(
    sandbox: None, tmp_path: Path, capsys: pytest.CaptureFixture[str]
) -> None:
    argv = ["--json", "traducir-oraculo", "--origen", str(FIXTURES / "inestable")]
    argv += ["--perfil", str(FIXTURES / "inestable.perfil.json")]
    argv += ["--casos", str(FIXTURES / "inestable.casos.json"), "--salida", str(tmp_path)]
    assert main([*argv, "--estricto"]) == 1
    sobre = json.loads(capsys.readouterr().out)
    assert sobre["error"]["code"] == "oraculo_no_estricto"
    assert (tmp_path / "informe-oraculo.json").is_file()
    assert main(argv) == 0


def test_cli_uso_invalido(capsys: pytest.CaptureFixture[str]) -> None:
    assert main(["--json", "traducir-oraculo", "--origen", "x"]) == 2
    assert json.loads(capsys.readouterr().out)["error"]["code"] == "usage"
```

Verificación:
- rojo: `bash $S/verificar.sh traductor-oraculo-proceso 3 --rojo '~/bin/carga-segura tr-oraculo-3 -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_grabador.py'`
- `bash $S/verificar.sh traductor-oraculo-proceso 3 '~/bin/carga-segura tr-oraculo-3 -- env -C data-py uv lock --check'` → salida 0.
- verde: el comando del rojo sin `--rojo` → salida 0, `25 passed`, ningún `skipped`. Ningún test de este carril
  omite por falta de esquema: sin `schemas/traductor/dorado-v1.schema.json` (carril `traductor-contratos` no
  integrado) la suite **falla**, y eso es un bloqueo de base, no algo que se arregle en este carril.
- `bash $S/verificar.sh traductor-oraculo-proceso 3 '~/bin/carga-segura tr-oraculo-3 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_traductor_contracts.py'`
  → salida 0 (el validador del carril de contratos sigue en verde con el `conftest.py` nuevo).
- `bash $S/verificar.sh traductor-oraculo-proceso 3 '~/bin/carga-segura tr-oraculo-3 -- env -C data-py uv run --locked --all-extras pytest tests/test_cli_base.py tests/importer/test_importer_cli.py'` → salida 0 (el CLI existente no se rompe).
- `bash $S/verificar.sh traductor-oraculo-proceso 3 '~/bin/carga-segura tr-oraculo-3 -- env -C data-py uv run --locked --all-extras mypy'` → `Success`.

Criterios: dos grabaciones byte a byte iguales; cada dorado pasa `contract_errors("dorado-v1", …) == []` y no lleva
claves fuera del esquema; las observaciones van solo en `observaciones.jsonl`; el caso inestable descartado e
informado; dorado de idempotencia presente; el CLI responde con el sobre de una línea. Commit:
`feat(traductor): orquestador del oráculo, dorados dorado-v1 y regla de estabilidad`.

## Tarea 4 — Cobertura de precondiciones e informe medible

Archivos nuevos: `data-py/src/hefesto_data/traductor/oraculo/cobertura.py`,
`data-py/tests/traductor/test_oraculo_cobertura.py`. Modificado: `grabador.py` (añade la clave `precondiciones`).

### Contrato
```python
@dataclass(frozen=True)
class Sitio:
    modulo: str          # relativo al origen
    linea: int           # 1-based
    columna: int         # 1-based, en unidades UTF-16 (como V8)
    desplazamiento: int  # 0-based desde el inicio del archivo, en unidades UTF-16
    funcion: str         # check, amount, …
    fragmento: str       # hasta 80 caracteres desde el inicio de la llamada, sin salto de línea

def sitios(origen: Path, modulos: Sequence[str], funciones: Sequence[str]) -> list[Sitio]: ...
def desplazamientos_alcanzados(cobertura: Path, modulo: str, desplazamientos: Sequence[int]) -> set[int]: ...
def medir(*, origen: Path, perfil: Mapping[str, Any], trazas: Iterable[Sequence[Mapping[str, Any]]],
          cobertura: Path | None) -> dict[str, Any]: ...
```
- `sitios`: lectura **léxica** (el lector con tree-sitter es otro carril). Un sitio es cada aparición de
  `<funcion>(` con `funcion` en la lista del perfil, no precedida por carácter de identificador, `$` ni `.`
  (`(?<![\w$.])`), y que no sea la definición (`function <funcion>(`). Orden: módulo, línea, columna. Lista de
  funciones vacía → `[]`. Los módulos se leen por la misma validación de ruta que el arnés (dentro del origen).
- Una precondición está **ejercitada** si algún resultado rechazado trae en su `traza` un marco con el mismo
  `(modulo, linea, columna)` que el sitio: es decir, existe un dorado en que esa llamada lanzó. Es la métrica de
  §9 («precondiciones con dorado»).
- **alcanzada** (informativa): el rango más pequeño de la cobertura de V8 que contiene el `desplazamiento` tiene
  `count > 0` en algún archivo de `cobertura/*.json` (entradas con `url` terminada en `/origen/<modulo>`).
  Limitación a documentar en el docstring: V8 cuenta por bloque, así que lo que sigue a un `throw` dentro del mismo
  bloque figura como alcanzado; por eso no es la métrica principal.
- `medir` devuelve:
```json
{"total":9,"ejercitadas":6,"porcentaje":66.7,
 "no_ejercitadas":[{"modulo":"dominio.ts","linea":8,"columna":44,"funcion":"check","alcanzada":true,"fragmento":"check(typeof a.requestId…"}]}
```
  `porcentaje` = `round(100 * ejercitadas / total, 1)`; con `total == 0` es `null`.
- `grabar` (modificación): junta las `traza` de las respuestas rechazadas de la primera repetición, llama a `medir`
  con el directorio de cobertura de esa repetición y añade `informe["precondiciones"]`. El `fragmento` es texto del
  origen: va al informe (que no se versiona) y nunca a un dorado.

### Test de aceptación `data-py/tests/traductor/test_oraculo_cobertura.py`
```python
"""Cobertura de precondiciones del oráculo: sitios, violadas por traza y alcanzadas por V8."""

import json
from pathlib import Path

import pytest

from hefesto_data.cli import main
from hefesto_data.traductor.oraculo.cobertura import (
    desplazamientos_alcanzados,
    medir,
    sitios,
)
from hefesto_data.traductor.oraculo.grabador import grabar

FIXTURES = Path(__file__).resolve().parent / "fixtures"
JUGUETE = FIXTURES / "juguete"
PERFIL = FIXTURES / "juguete.perfil.json"
CASOS = FIXTURES / "juguete.casos.json"


def test_sitios_del_juguete() -> None:
    encontrados = sitios(JUGUETE, ["dominio.ts"], ["check", "cantidad"])
    assert len(encontrados) == 9
    assert [s.funcion for s in encontrados].count("cantidad") == 1
    lineas = (JUGUETE / "dominio.ts").read_text(encoding="utf-8").splitlines()
    for sitio in encontrados:
        assert sitio.modulo == "dominio.ts"
        assert lineas[sitio.linea - 1][sitio.columna - 1 :].startswith(f"{sitio.funcion}(")
        assert sitio.fragmento == lineas[sitio.linea - 1][sitio.columna - 1 :][:80]
    assert not any(s.fragmento.startswith(("check(ok:", "cantidad(v:")) for s in encontrados)
    assert encontrados == sorted(encontrados, key=lambda s: (s.linea, s.columna))
    assert sitios(JUGUETE, ["dominio.ts"], []) == []


def test_columnas_y_desplazamientos_en_unidades_utf16(tmp_path: Path) -> None:
    fuente = "const t='😀';check(a,'m')\nx.check(1);mi_check(2)\n"
    (tmp_path / "x.ts").write_text(fuente, encoding="utf-8")
    (unico,) = sitios(tmp_path, ["x.ts"], ["check"])
    assert (unico.linea, unico.columna, unico.desplazamiento) == (1, 14, 13)
    assert unico.fragmento == "check(a,'m')"


def test_alcance_segun_la_cobertura_de_v8(tmp_path: Path) -> None:
    cobertura = tmp_path / "cobertura"
    cobertura.mkdir()
    rangos = [
        {"startOffset": 0, "endOffset": 100, "count": 1},
        {"startOffset": 40, "endOffset": 60, "count": 0},
    ]
    funciones = [{"functionName": "f", "isBlockCoverage": True, "ranges": rangos}]
    contenido = {
        "result": [
            {"scriptId": "1", "url": "file:///origen/dominio.ts", "functions": funciones},
            {"scriptId": "2", "url": "file:///origen/otro.ts", "functions": funciones},
            {"scriptId": "3", "url": "node:internal/x", "functions": funciones},
        ]
    }
    (cobertura / "coverage-1.json").write_text(json.dumps(contenido), encoding="utf-8")
    (cobertura / "roto.json").write_text("{", encoding="utf-8")
    assert desplazamientos_alcanzados(cobertura, "dominio.ts", [10, 50, 150]) == {10}
    assert desplazamientos_alcanzados(tmp_path / "no-existe", "dominio.ts", [10]) == set()


def test_medir_sin_trazas_ni_cobertura() -> None:
    perfil = json.loads(PERFIL.read_text(encoding="utf-8"))
    medida = medir(origen=JUGUETE, perfil=perfil, trazas=[], cobertura=None)
    assert medida["total"] == 9
    assert medida["ejercitadas"] == 0
    assert medida["porcentaje"] == 0.0
    assert len(medida["no_ejercitadas"]) == 9
    assert all(s["alcanzada"] is False for s in medida["no_ejercitadas"])
    sin_funciones = {**perfil, "precondiciones": {"modulos": ["dominio.ts"], "funciones": []}}
    assert medir(origen=JUGUETE, perfil=sin_funciones, trazas=[], cobertura=None) == {
        "total": 0,
        "ejercitadas": 0,
        "porcentaje": None,
        "no_ejercitadas": [],
    }


def test_el_informe_del_juguete_lista_lo_no_ejercitado(sandbox: None, tmp_path: Path) -> None:
    informe = grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path)
    medida = informe["precondiciones"]
    assert (medida["total"], medida["ejercitadas"], medida["porcentaje"]) == (9, 6, 66.7)
    pendientes = medida["no_ejercitadas"]
    assert [p["fragmento"][:24] for p in pendientes] == [
        "check(typeof a.requestId",
        "check(p&&!p.devuelto,'Pr",
        "check(h,'Herramienta inv",
    ]
    assert pendientes[2]["fragmento"].startswith("check(h,'Herramienta inválida');h.nombre=")
    assert all(p["alcanzada"] is True for p in pendientes)
    assert all(p["modulo"] == "dominio.ts" and p["funcion"] == "check" for p in pendientes)
    escrito = json.loads((tmp_path / "informe-oraculo.json").read_text(encoding="utf-8"))
    assert escrito["precondiciones"] == medida


def test_el_cli_humano_muestra_la_medida(
    sandbox: None, tmp_path: Path, capsys: pytest.CaptureFixture[str]
) -> None:
    argv = ["traducir-oraculo", "--origen", str(JUGUETE), "--perfil", str(PERFIL)]
    assert main([*argv, "--casos", str(CASOS), "--salida", str(tmp_path)]) == 0
    assert capsys.readouterr().out.splitlines() == [
        "dorados: 13",
        "precondiciones: 6/9 (66.7 %)",
        "no ejercitadas: 3",
        "inestables: 0",
        "afirmaciones fallidas: 0",
    ]
```

Verificación:
- rojo: `bash $S/verificar.sh traductor-oraculo-proceso 4 --rojo '~/bin/carga-segura tr-oraculo-4 -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_cobertura.py'`
- verde: el mismo sin `--rojo` → salida 0, `6 passed`.
- regresión: `bash $S/verificar.sh traductor-oraculo-proceso 4 '~/bin/carga-segura tr-oraculo-4 -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor'` → salida 0 (dos grabaciones siguen dando los mismos bytes con la clave nueva).

Criterios: 9 sitios, 6 ejercitados, 66,7 % y los 3 pendientes listados con `alcanzada: true` en el juguete.
Commit: `feat(traductor): mide las precondiciones ejercitadas por los dorados`.

## Tarea 5 — Casos del POS y corrida real (verificación local)

Archivos nuevos (solo datos y un test):
- `traducciones/pos/oraculo/perfil.json`
- `traducciones/pos/oraculo/casos/pos-test.json`, `…/casos/advanced-test.json`, `…/casos/dirigidos.json`,
  `…/casos/idempotencia.json`
- `traducciones/pos/oraculo/.gitignore` con una línea: `salida/`
- `data-py/tests/traductor/test_oraculo_pos.py`

Lectura del origen (autorizada: el POS es código propio de Hefesto): solo `lib/pos.ts`, `lib/advanced.ts`, `tests/pos.test.mjs`, `tests/advanced.test.mjs` de
`/home/cesar/Dev/personal/mvp/hefesto-pos-source`. **No ejecutar sus tests ni su código fuera del sandbox.**

`perfil.json` (contenido exacto):
```json
{"formato":"perfil-oraculo-v1","slug":"pos",
 "operacion":{"modulo":"lib/pos.ts","funcion":"act","con_actor":false,"campo_operacion":"type","campo_idempotencia":"requestId"},
 "semilla":{"modulo":"lib/pos.ts","funcion":"seed"},
 "consultas":{
  "balance":{"modulo":"lib/pos.ts","funcion":"balance"},
  "expected":{"modulo":"lib/pos.ts","funcion":"expected"},
  "tenders":{"modulo":"lib/advanced.ts","funcion":"tenders"},
  "refunded":{"modulo":"lib/advanced.ts","funcion":"refunded"},
  "net_sale":{"modulo":"lib/advanced.ts","funcion":"netSale"},
  "supplier_balance":{"modulo":"lib/advanced.ts","funcion":"supplierBalance"},
  "line_refund":{"modulo":"lib/advanced.ts","funcion":"lineRefund"}},
 "precondiciones":{"modulos":["lib/pos.ts","lib/advanced.ts"],"funciones":["check","amount","requireValue","cash","quantity"]},
 "reloj_base":"2026-01-01T12:00:00.000Z","zona":"UTC","limites":{"tiempo_s":20,"memoria_mb":256}}
```

Reglas de transcripción (los tests se re-expresan como **datos**, paso a paso y en su orden):
| En el test | Paso en `casos-v1` |
|---|---|
| `call({...})` | `{"operacion":{...}}` (sin `requestId` salvo que el test lo fije) |
| `assert.throws(()=>call({...}),/texto/)` | `{"operacion":{...},"rechaza":"texto"}` (el texto del patrón, literal) |
| `assert.equal(s.x[0].y, v)` | `{"afirma":{"ruta":["x",0,"y"],"igual":v}}` (`.at(-1)` → índice `-1`) |
| `assert.equal(expected(s,s.sessions[0]), v)` | `{"consulta":"expected","args":[{"$ruta":["sessions",0]}],"igual":v}` |
| `assert.equal(balance(s,id), v)` | `{"consulta":"balance","args":[{"$ruta":["customers",0,"id"]}],"igual":v}` |
| `id: s.sales[0].id` dentro de una acción | `"id":{"$ruta":["sales",0,"id"]}` |
| suma de `lineRefund(sample,l,l.qty)` (`advanced.test.mjs:26`) | `{"suma":[{"consulta":"line_refund","sin_estado":true,"args":[<sample>,<línea>,<qty>]},…],"igual":23}` |
| expresión calculada (`advanced.test.mjs:28`) | el literal que resulta de evaluar la expresión del test a mano |

- Las consultas se nombran por su clave del perfil (snake_case: `net_sale`, `supplier_balance`, `line_refund`), no
  por el nombre de la función del origen. `tenders(sale)` y `lineRefund(sample,line,qty)` no reciben estado: van con
  `"sin_estado":true` (el dorado lleva `estado: {}` y la observación `sin_estado: true`).
- `pos-test.json`: un escenario `pos-test`, `"fuente":"test_origen"`, `"referencia":"tests/pos.test.mjs"`,
  `"desde":"semilla"`; debe sumar **24** afirmaciones explícitas. `advanced-test.json`: un escenario `advanced-test`,
  `"fuente":"test_origen"`, `"referencia":"tests/advanced.test.mjs"`, `"desde":{"semilla":true,"parche":[…]}` con el parche que deja las cinco
  colecciones opcionales como listas vacías (el test parte de `upgrade(seed())`); debe sumar **35**.
- Un valor esperado es el **del test**. Si una afirmación falla en la corrida, se vuelve a leer el test y se corrige
  la transcripción; nunca se copia el valor que devolvió el oráculo para que «pase».
- `dirigidos.json`: escenarios de apoyo (`"fuente":"cobertura"`) que dejan los estados base (caja abierta, venta
  hecha, venta fiada con abono, compra en borrador, compra recibida, venta en espera, devolución parcial…) y un
  dirigido por cada una de las 19 operaciones, con `feliz` y **una violación por cada sitio de precondición que esa
  operación alcanza** (mutando una sola cosa sobre el caso feliz; cuando la precondición depende del estado, con
  `desde` o `parche`). Incluir al menos un paso de consulta para `tenders` y `refunded` (no tienen aserción en los
  tests). Meta: `precondiciones.porcentaje >= 90.0`; lo que quede fuera sale listado en el informe.
- `idempotencia.json`: escenario `idempotencia`, `"fuente":"generado"`, desde la semilla: abrir caja; una venta con
  `requestId` fijo (`"type":"sale"`); y como **último paso** el mismo `requestId`, también `"type":"sale"`, con una carga inválida (carrito vacío y medio de pago
  inexistente), **sin** `rechaza`: el original la acepta (`lib/pos.ts:11`).
- Solo datos sintéticos: nombres, RUT y correos inventados y marcados como de prueba (`example.com`); ningún dato real.

### Test de aceptación `data-py/tests/traductor/test_oraculo_pos.py`
```python
"""Casos del POS: validación estática (siempre) y corrida real contra el origen (solo local)."""

import hashlib
import json
import os
from pathlib import Path
from typing import Any

import pytest

from hefesto_data.traductor.contracts import contract_errors
from hefesto_data.traductor.oraculo.casos import cargar_casos, cargar_perfil
from hefesto_data.traductor.oraculo.grabador import grabar

RAIZ = Path(__file__).resolve().parents[3]
BASE = RAIZ / "traducciones" / "pos" / "oraculo"
PERFIL = BASE / "perfil.json"
CASOS = sorted((BASE / "casos").glob("*.json"))
EN_POS = "open close cash sale void stock product customer payment settings"
EN_ADVANCED = (
    "stocktake supplier purchase receivePurchase cancelPurchase supplierPayment hold removeHold return"
)
OPERACIONES = set(f"{EN_POS} {EN_ADVANCED}".split())
# Nombres en los dorados (patrón de identificador de dorado-v1): camelCase pasa a snake_case.
OPERACIONES_DORADO = set(f"{EN_POS} stocktake supplier purchase".split()) | {
    "receive_purchase",
    "cancel_purchase",
    "supplier_payment",
    "hold",
    "remove_hold",
    "return",
}
CONSULTAS = set("balance expected tenders refunded net_sale supplier_balance line_refund".split())
MODULOS = ("lib/pos.ts", "lib/advanced.ts")


def _explicitas(archivo: Path) -> int:
    casos = json.loads(archivo.read_text(encoding="utf-8"))
    pasos = [paso for escenario in casos["escenarios"] for paso in escenario["pasos"]]
    return sum(1 for paso in pasos if "afirma" in paso or "igual" in paso or "rechaza" in paso)


def test_archivos_de_casos_presentes_y_validos() -> None:
    assert [archivo.name for archivo in CASOS] == [
        "advanced-test.json",
        "dirigidos.json",
        "idempotencia.json",
        "pos-test.json",
    ]
    perfil = cargar_perfil(PERFIL)
    assert perfil["slug"] == "pos"
    assert set(perfil["consultas"]) == CONSULTAS
    casos = cargar_casos(CASOS)
    assert {e["id"] for e in casos["escenarios"]} >= {"pos-test", "advanced-test", "idempotencia"}


def test_las_59_aserciones_del_origen_estan_transcritas() -> None:
    assert _explicitas(BASE / "casos" / "pos-test.json") == 24
    assert _explicitas(BASE / "casos" / "advanced-test.json") == 35


def test_cada_operacion_tiene_caso_feliz_y_violaciones() -> None:
    assert len(OPERACIONES) == 19
    archivo = BASE / "casos" / "dirigidos.json"
    dirigidos = json.loads(archivo.read_text(encoding="utf-8"))["dirigidos"]
    felices = {d["feliz"]["type"] for d in dirigidos}
    assert felices == OPERACIONES
    sin_violaciones = sorted(d["id"] for d in dirigidos if not d["violaciones"])
    assert sin_violaciones == []


def test_los_casos_son_datos_y_no_codigo_del_origen() -> None:
    for archivo in [PERFIL, *CASOS]:
        texto = archivo.read_text(encoding="utf-8")
        json.loads(texto)
        for marca in ("=>", "function ", "structuredClone", "randomUUID", "import "):
            assert marca not in texto, f"{archivo.name} contiene código: {marca}"


def test_idempotencia_termina_en_el_repetido_con_carga_invalida() -> None:
    casos = json.loads((BASE / "casos" / "idempotencia.json").read_text(encoding="utf-8"))
    (escenario,) = [e for e in casos["escenarios"] if e["id"] == "idempotencia"]
    operaciones = [p["operacion"] for p in escenario["pasos"] if "operacion" in p]
    ultimo = escenario["pasos"][-1]
    assert "rechaza" not in ultimo
    repetidos = [o for o in operaciones[:-1] if o.get("requestId") == ultimo["operacion"]["requestId"]]
    assert len(repetidos) == 1
    assert ultimo["operacion"]["lines"] == []


def _huella(origen: Path) -> str:
    return hashlib.sha256(b"".join((origen / m).read_bytes() for m in MODULOS)).hexdigest()


@pytest.fixture(scope="module")
def corrida(sandbox: None, tmp_path_factory: pytest.TempPathFactory) -> tuple[dict[str, Any], Path]:
    ruta = os.environ.get("TRADUCTOR_ORIGEN_POS", "")
    origen = Path(ruta)
    if not ruta or not all((origen / m).is_file() for m in MODULOS):
        if os.environ.get("TRADUCTOR_EXIGIR_POS") == "1":
            pytest.fail("TRADUCTOR_EXIGIR_POS=1 y TRADUCTOR_ORIGEN_POS no apunta al origen del POS")
        pytest.skip("sin TRADUCTOR_ORIGEN_POS: la corrida real es verificación local")
    salida = tmp_path_factory.mktemp("pos")
    antes = _huella(origen)
    informe = grabar(origen=origen, perfil=PERFIL, casos=CASOS, salida=salida)
    assert _huella(origen) == antes, "el oráculo no puede modificar el origen"
    return informe, salida


def test_pos_sin_inestables_ni_fallos_ni_afirmaciones_fallidas(
    corrida: tuple[dict[str, Any], Path],
) -> None:
    informe, _ = corrida
    assert informe["inestables"] == []
    assert informe["fallos"] == []
    assert informe["afirmaciones"]["fallidas"] == []
    assert informe["afirmaciones"]["explicitas"] >= 59


def test_pos_todas_las_operaciones_y_consultas_tienen_dorado(
    corrida: tuple[dict[str, Any], Path],
) -> None:
    informe, _ = corrida
    assert len(OPERACIONES_DORADO) == 19
    assert set(informe["operaciones"]) == OPERACIONES_DORADO
    assert set(informe["consultas"]) == CONSULTAS
    assert informe["dorados"]["total"] >= 59


def test_pos_cobertura_de_precondiciones(corrida: tuple[dict[str, Any], Path]) -> None:
    informe, _ = corrida
    medida = informe["precondiciones"]
    assert medida["total"] > 0
    assert len(medida["no_ejercitadas"]) == medida["total"] - medida["ejercitadas"]
    assert medida["porcentaje"] >= 90.0, medida["no_ejercitadas"]


def test_pos_dorado_de_idempotencia_repetido_con_carga_invalida(
    corrida: tuple[dict[str, Any], Path],
) -> None:
    _, salida = corrida
    lineas = (salida / "dorados.jsonl").read_text(encoding="utf-8").splitlines()
    cadena = [d for d in map(json.loads, lineas) if d["id"].startswith("e.idempotencia.")]
    ultimo = cadena[-1]
    caso = ultimo["caso"]
    assert caso["tipo"] == "operacion"
    assert caso["operacion"] == "sale"
    assert caso["entrada"]["lines"] == []
    assert caso["resultado"] == {"aceptada": True, "estado_final": caso["estado_inicial"]}
    assert caso["ids"] == []
    vistas = (salida / "observaciones.jsonl").read_text(encoding="utf-8").splitlines()
    (observacion,) = [o for o in map(json.loads, vistas) if o["id"] == ultimo["id"]]
    assert observacion["retorno_es_entrada"] is False


def test_pos_cada_dorado_cumple_el_esquema_sellado(corrida: tuple[dict[str, Any], Path]) -> None:
    informe, salida = corrida
    assert informe["esquema"] == {"contrato": "dorado-v1", "validado": True, "errores": 0}
    lineas = (salida / "dorados.jsonl").read_text(encoding="utf-8").splitlines()
    vistas = (salida / "observaciones.jsonl").read_text(encoding="utf-8").splitlines()
    assert [json.loads(v)["id"] for v in vistas] == [json.loads(d)["id"] for d in lineas]
    for linea in lineas:
        dorado = json.loads(linea)
        assert contract_errors("dorado-v1", dorado) == [], dorado["id"]
        assert dorado["sintetico"] is True
        assert dorado["fuente"] in {"test_origen", "generado", "cobertura"}
```

Verificación:
- rojo (antes de crear los archivos de casos): `bash $S/verificar.sh traductor-oraculo-proceso 5 --rojo '~/bin/carga-segura tr-oraculo-5 -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_oraculo_pos.py'`
- estático: el mismo sin `--rojo` → salida 0, `5 passed, 5 skipped`.
- corrida real (verificación local, la ruta va por variable de entorno):
  `bash $S/verificar.sh traductor-oraculo-proceso 5 '~/bin/carga-segura tr-oraculo-5 -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source uv run --locked --all-extras pytest tests/traductor/test_oraculo_pos.py'`
  → salida 0, `10 passed`, ningún `skipped`.
- números para el informe del carril (deja `dorados.jsonl` e `informe-oraculo.json` en `traducciones/pos/oraculo/salida/`, ignorado por git):
  `bash $S/verificar.sh traductor-oraculo-proceso 5 '~/bin/carga-segura tr-oraculo-5 -- env -C data-py uv run --locked --all-extras hefesto-data traducir-oraculo --origen /home/cesar/Dev/personal/mvp/hefesto-pos-source --perfil ../traducciones/pos/oraculo/perfil.json --casos ../traducciones/pos/oraculo/casos/pos-test.json --casos ../traducciones/pos/oraculo/casos/advanced-test.json --casos ../traducciones/pos/oraculo/casos/dirigidos.json --casos ../traducciones/pos/oraculo/casos/idempotencia.json --salida ../traducciones/pos/oraculo/salida --estricto'`
  → salida 0 y cinco líneas: `dorados: N`, `precondiciones: E/T (P %)` con `P >= 90.0`, `no ejercitadas: K`,
  `inestables: 0`, `afirmaciones fallidas: 0`.
- `bash $S/verificar.sh traductor-oraculo-proceso 5 'git -C /home/cesar/Dev/personal/mvp/hefesto-pos-source status --porcelain'` → sin salida nueva respecto
  del estado previo a la tarea (anotar el previo antes de empezar; el origen no se toca).

Criterios: 24 + 35 aserciones transcritas y en verde contra el original; 19/19 operaciones y 7/7 consultas con
dorado; todos los dorados del POS cumplen el `dorado-v1` sellado; `>= 90 %` de precondiciones ejercitadas y el resto listado; 0 inestables; dorado «requestId repetido con
carga inválida se acepta». Si el 90 % no se alcanza, **no** se baja el umbral ni se edita el test: se reporta la
lista de `no_ejercitadas` como bloqueo. Los dorados y el informe del POS **no se commitean** (quedan en `salida/`).
Commit (solo `traducciones/pos/oraculo/perfil.json`, `casos/`, `.gitignore` y el test):
`feat(traductor): casos del oráculo para el POS (tests del origen, dirigidos e idempotencia)`.

## Tarea 6 — Cierre

Un comando a la vez, todos con salida 0, cada uno registrado con tarea `final`:
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- env -C data-py uv sync --locked --all-extras'`
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- env -C data-py uv run --locked --all-extras ruff check .'` → `All checks passed!`
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- env -C data-py uv run --locked --all-extras ruff format --check .'`
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- env -C data-py uv run --locked --all-extras mypy'` → `Success: no issues found`
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- env -C data-py uv run --locked --all-extras bandit -q -r src'`
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source uv run --locked --all-extras pytest'`
  (todo el paquete; en `tests/traductor` no se admite ningún `skipped`)
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- env -C data-py uv run --locked --all-extras pytest'`
  (como el CI: sin variables; debe quedar en verde con las omisiones de sandbox y sin fallos)
- `bash $S/verificar.sh traductor-oraculo-proceso 6 'node --check data-py/src/hefesto_data/traductor/oraculo/arnes.mjs'`
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- red-team-fuzzer .'` → salida 0 (salida 1 = hallazgo alto: se corrige)
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '~/bin/carga-segura tr-oraculo-fin -- universal-pattern-detector --with-semgrep .'` → salida 0
- `bash $S/verificar.sh traductor-oraculo-proceso 6 '! grep -nE "CARGA_(MAX|MIN)_[A-Z_]*=[0-9]" .superpowers/minimax/traductor-oraculo-proceso/verificacion.txt'`
  → salida 0 y sin líneas (nadie subió un cupo de carga-segura).
- `bash $S/verificar.sh traductor-oraculo-proceso 6 'git status --porcelain -- traducciones data-py && git log --oneline -6'` → sin archivos sin commitear
  salvo `data-py/.venv` y lo ignorado; cinco commits del carril.

Si un escáner marca los `subprocess` del sandbox o las rutas `/tmp` internas, se documenta el motivo en el comentario
`# nosec` (argumentos en lista, sin shell, ejecutable fijo por ruta absoluta, ruta dentro del sandbox); no se desactiva
la regla global ni se añade exclusión en `pyproject.toml`. Sin commit propio salvo correcciones de formato:
`chore(traductor): cierre del oráculo en proceso`.

## Fuera de alcance

- El lector de patrón y tree-sitter (extracción de operaciones, entradas y mensajes del código): aquí los sitios de
  precondición se cuentan de forma léxica solo para medir cobertura.
- `sistema-ir-v1`, `modulo-ir-v1`, los esquemas de `schemas/traductor/`, sus TypeSpec y `contracts.py`: los crea y
  sella `traductor-contratos`. Aquí no se edita ninguno; `dorado-v1` se **usa** (validación obligatoria) tal cual.
  Si el esquema sellado no puede representar un caso, se reporta; no se amplía el esquema en este carril.
- Generación PHP (Actions, proyector y cargador JSON↔tablas, tests Pest de dorados), puertos de boleta y cobro.
- El dominio de reservas y los otros cinco (`mutate` con `actor`, ICU, zona `America/Santiago`): el arnés ya acepta
  `actor` y `zona`, pero sus perfiles y casos no se escriben aquí.
- El oráculo de caja negra HTTP + base de datos (E2) y el orquestador PHP `scaffold traducir` (`generador/Traductor/`).
- Casos propuestos por LLM (§6.4, fuente 4), `autorizacion-origen-v1`, detección de licencias.
- Cambios en `.github/workflows/data-py.yml` (instalar Node con TypeScript o bwrap en el CI).
- El CI de GitHub no ejecuta el sandbox (sin bwrap ni carga-segura); queda para un carril de CI.
- Push, PR, tocar el repo del POS, versionar dorados del POS.

PLAN_LISTO
