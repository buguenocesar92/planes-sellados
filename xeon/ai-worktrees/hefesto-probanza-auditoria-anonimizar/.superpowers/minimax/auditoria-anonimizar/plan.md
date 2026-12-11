# Anonimizar el árbol versionado de hefesto-probanza (cliente de auditoría)

Crítica de zona sensible: Opus solo lectura, 1-dic, CAMBIOS aplicados (ver critica-opus.md)

- **Repo:** `hefesto-probanza` (privado, Node ≥20 sin dependencias, `package.json`).
- **Rama:** `fix/auditoria-anonimizar`.
- **Base:** `origin/main` = `f23a34140d7f9ec76668a3575bea7c5945b62bd1` (no existe `origin/develop`; `origin/HEAD -> origin/main`).
- **Worktree:** `/home/cesar/ai-worktrees/hefesto-probanza-auditoria-anonimizar`.
- **Slug del arquitecto:** `auditoria-anonimizar` (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- **Hallazgo que cubre:** «datos de un cliente en archivos versionados» de
  `~/Dev/reports/personal/probanza-a-nucleo-diagnostico-20261201.md:70-74` (decisión de César, 1-dic: anonimizar por PR).

## Instrucciones para el orquestador (no para el constructor)

- Sellar **sin crítica externa**: `ARQ_CRITICA_PLAN=0 bash $S/claude-arquitecto.sh sellar auditoria-anonimizar`.
  Motivo: el plan y el diff tratan datos de un cliente; no se envían a DeepSeek ni a otro proveedor externo.
- **La revisión la hace Claude, no un proveedor externo** (ni Copilot, ni Codex, ni Antigravity, ni DeepSeek, ni MiniMax
  como revisor): `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar auditoria-anonimizar`.
- El checkout principal (`~/Dev/personal/mvp/hefesto-probanza`, rama `main`) tiene **un cambio sin commitear en
  `.gitignore`** (1 línea) que no es de esta tarea. No se toca.
- Prohibido en toda la tarea: borrar el repo, reescribir la historia (`filter-repo`, `filter-branch`, `rebase`,
  `commit --amend` sobre commits ajenos, `push --force`), tocar otras ramas.
- Confidencialidad: el nombre y el dominio del cliente **no se escriben en texto legible** en este plan, en la rama, en
  los commits, en el PR ni en informes. En este documento se le llama «el colegio cliente»; el test solo lleva huellas HMAC, nunca los términos ni una
  codificación reversible (corrección B1 de la crítica).

## Diagnóstico (verificado en la base `f23a341`)

Búsquedas hechas en el worktree con `git grep -n -i -I -E` sobre los 52 archivos de `git ls-files`: nombre del
colegio (con y sin espacios/puntos), ciudad, dominio, la palabra «colegio», direcciones IP, nombres de equipos
(`DESKTOP-`, `.local`, `.lan`, UNC), marcadores de personas (rector, director, profesor, apoderado, `Sr.`/`Sra.`,
correos), cifras e identificadores del informe real y frases citadas de su manual.

Resultado:

- **Direcciones IP:** solo `127.0.0.1` (loopback de la propia herramienta: `README.md:60,253,333,376`,
  `config/cargar.mjs:71`, `server/index.mjs:304`, fixtures de `puerta/`). No son del cliente: **no se cambian**.
- **Nombres de equipos internos y de personas del cliente:** ninguno. Los correos del escenario demo
  (`juan@correo.cl`, `ana@correo.cl`…) son inventados y declarados así (`demo/escenario.mjs:4`).
- **Nombres de archivo versionados:** ninguno contiene nombre, ciudad ni dominio. Los informes reales
  (`mesa/fixtures/spaudit-*.json`, `puerta/fixtures/vulnerabilidades-strix*.json`, `config/entidad.*.json`) están en
  `.gitignore:1-8` y **no existen en disco** (ni en el checkout principal ni en el worktree).
- **Metadatos:** `package.json` y `vendor/hefesto-anonimizador/manifest.json` no nombran al cliente. Autor y mensaje
  del único commit son historia: fuera de alcance (ver nota del PR).

### Inventario de apariciones (archivo:línea en la base)

**A. Dominio del colegio cliente (literal)**
- `README.md:404`
- `docs/LIMITES.md:310`
- `tests/mesa.test.mjs:45` (aserción `assert.equal(c.dominio, '<dominio>')`)
- `tests/config.test.mjs:200` (aserción `assert.equal(a.dominio, '<dominio>')`)

**B. «colegio» para referirse al cliente**
- `README.md:399`
- `config/README.md:84`
- `config/cargar.mjs:5`
- `docs/ARQUITECTURA.md:284`
- `docs/LIMITES.md:308, 315, 319, 320, 331, 335, 341, 343, 347, 353, 415, 533, 544`
- `mesa/correspondencias.mjs:87`
- `mesa/cruce.mjs:12`
- `tests/config.test.mjs:6, 191, 194, 196, 198, 208, 306, 309, 465, 473` (191-208: variable `colegio`)
- `tests/mesa.test.mjs:290` (forma parte del **nombre** de un test)
- `tools/medir-cobertura.mjs:15` (clave `colegio`, que se imprime como etiqueta de fila)

**C. Detalle de la auditoría real y contenido de su manual**
- `README.md:397-410`: los dos informes reales, cifras (controles, sin verificar, `NO_CUMPLE`) y el dominio.
- `README.md:413-415`: frase citada del manual del cliente («implementar sistemas…»).
- `README.md:417-425`: salida de ejemplo con las cifras reales de su informe.
- `README.md:469` y `README.md:532-538`: «147 controles» del informe real.
- `docs/ARQUITECTURA.md:276` (misma cita del manual) y `docs/ARQUITECTURA.md:281-285` (cifra real de controles
  corroborados, partida en dos líneas: el número está al final de la 282).
- `mesa/cruce.mjs:10-12` (misma cifra real) y `tests/mesa.test.mjs:110` (misma cifra, en comentario).
- `mesa/correspondencias.mjs:3-4`: un hallazgo real (`SP-22-02`, cabeceras) usado de ejemplo.
- `mesa/historia.mjs:6, 20`: `SP-18-03` (uno de los tres hallazgos reales) usado como ejemplo de id.
- `docs/LIMITES.md:288-364` (sección 6): cifras reales (147/144/32), los tres hallazgos reales con sus ids y áreas
  (`:347-348`), «las áreas Web y Correo son justamente las que tienen hallazgos» (`:336-337`), las contradicciones con
  ids reales (`:358-360`).
- `docs/LIMITES.md:414-417`: el procedimiento interno que «iba a seguir el colegio».
- `docs/LIMITES.md:487`: «147 controles».

No se tocan (y por qué):
- `tests/mesa.test.mjs` salvo las líneas 45, 110 y 290: sus aserciones numéricas y de ids (`:42-50`, `:132`, `:144-148`,
  `:362`…) son el contrato contra el informe real **no versionado**; cambiarlas rompería la prueba el día que el informe
  esté presente. Sin dominio ni nombre, no identifican al cliente. El test de aceptación excluye ese archivo solo para
  el patrón de cifras e ids (no para nombre, ciudad, dominio ni «colegio»).
- `mesa/fuentes.mjs:151-152` («146 … 147»): número suelto en un comentario técnico, sin identidad.
- `docs/LIMITES.md:441-507`: describen la evidencia recolectada **en la máquina del desarrollador**, no en el cliente.
- `mesa/fixtures/entidad-ejemplo/*`: fixture declarado inventado (`ejemplo.cl`); sus tests dependen de sus ids.
- `panel/index.html:78`: dice «organización real» sin identificarla; es honesto y se conserva.

### Estado de la suite (importante para la verificación)

`npm test` = `node tools/probar.mjs` (`package.json:15`), que descubre `tests/*.test.mjs` y corre `node --test`
(`tools/probar.mjs:18-28`). **En un checkout limpio la suite no puede dar verde, ni antes ni después de este cambio**:
`tests/mesa.test.mjs:29-30`, `tests/puerta.test.mjs:27,367`, `tests/config.test.mjs:31,45` y
`tools/medir-cobertura.mjs:15-18` leen archivos ignorados que no existen. Por eso la verificación de la suite es de
**no regresión**: el conjunto de tests que fallan después debe ser exactamente el de la base (con el único test
renombrado traducido), y los tests nuevos deben pasar. No se ejecutó nada al escribir este plan (pausa de carga).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** Es una sustitución de texto en documentación, comentarios y dos
aserciones, más un test de higiene que llama a `git grep`. No hay variación de comportamiento que encapsular ni
jerarquía que ordenar; un patrón solo agregaría indirección a un test de 80 líneas.

## Sustituciones (reglas exactas)

| Qué | Por qué se reemplaza |
|---|---|
| Nombre del colegio cliente, en cualquier forma | «la organización auditada» (con artículo ajustado: «de la organización auditada», «a la organización auditada») |
| Dominio del colegio cliente | `organizacion.example` (dominio reservado RFC 2606) |
| «el colegio» / «del colegio» refiriéndose al cliente | «la organización auditada» / «de la organización auditada» |
| Direcciones IP del cliente (no hay ninguna hoy) | 192.0.2.0/24, 198.51.100.0/24 o 2001:db8::/32 |
| Detalle real de la auditoría (cifras, ids de hallazgos reales, áreas con hallazgos, citas del manual, procedimiento interno) | ejemplo genérico **inventado y marcado** con «(ejemplo ficticio)» o, en bloques de salida, una línea previa «Salida ilustrativa, cifras ficticias:» |
| Identificador de hallazgo real usado como ejemplo de formato | `SP-01-01` (ficticio) |
| Cifra real de controles corroborados | «decenas de controles» |

Reglas de redacción: frases cortas, mismo tono del documento, sin inventar afirmaciones técnicas nuevas sobre el código.
Donde el texto decía que un informe real está en `mesa/fixtures/`, decir que los informes reales **no se versionan**
(`.gitignore`) y que el panel los lee si están presentes.

## Tarea 1: test de aceptación (rojo)

**Archivo nuevo:** `tests/anonimato.test.mjs` (modelo: `tests/higiene.test.mjs`, mismo estilo `node:test` y comentario
de cabecera con el porqué; el `t.skip` sin repositorio imita `tests/higiene.test.mjs:117-119`). `tools/probar.mjs` lo
descubre solo; no hay que registrarlo en ningún lado.

Paso previo obligatorio, **antes de crear el archivo** (línea base de la suite, en la base sin cambios):

```bash
cd /home/cesar/ai-worktrees/hefesto-probanza-auditoria-anonimizar
D=.superpowers/minimax/auditoria-anonimizar
~/bin/carga-segura probanza-base -- sh -c "node --test --test-reporter=tap tests/*.test.mjs > $D/tap-base.txt 2>&1; true"
grep -E '^[[:space:]]*not ok ' $D/tap-base.txt | sed -E 's/^[[:space:]]*not ok [0-9]+ - //; s/ # .*$//' | sort -u > $D/fallos-base.txt
```

No registrar este paso con `verificar.sh` (es una medición, no un criterio).

El test **no guarda ningún término en claro ni en una codificación reversible** (corrección B1 de la crítica): guarda
huellas HMAC-SHA256 con una sal fija versionada (`hefesto-probanza:anonimato:v1`; no es secreto, solo evita tablas
precalculadas). Normaliza cada línea de cada archivo de `git ls-files` (minúsculas, sin tildes, sin puntuación), la
parte en palabras y calcula la huella de cada ventana de 1 a 4 palabras unidas sin separador. Así reconoce el nombre
con o sin espacios, puntos o guiones, la palabra principal del nombre suelta (M3), la ciudad, la etiqueta del dominio,
la palabra con que se aludía al cliente, la cita del manual, la cifra de controles corroborados y, salvo en
`tests/mesa.test.mjs`, el id y las cifras del informe real. El arquitecto calculó las huellas en local y comprobó el
rojo de este archivo contra la base `f23a341`, sin escribir los términos en ningún archivo: falla exactamente en las
líneas del inventario A, B y C enforzables (29 en documentación, 21 en código y tests) y pasan la guarda y la de
nombres de archivo.

Contenido **exacto** del test (copiar tal cual; no se edita después para hacerlo pasar):

```js
// Anonimato del árbol versionado.
//
// POR QUÉ. El paquete se escribió contra el informe real de un cliente de
// auditoría, y su identidad y el detalle de esa auditoría quedaron en la
// documentación, en comentarios y en tests. Un repositorio que se comparte no
// lleva datos de un cliente. Esta prueba falla si vuelven a entrar.
//
// CÓMO, SIN REPETIR LO QUE PROHÍBE. Este archivo no guarda ningún término en
// claro ni en una codificación reversible: guarda HUELLAS. Cada línea de cada
// archivo versionado se normaliza (minúsculas, sin tildes, sin puntuación), se
// parte en palabras, y cada ventana de 1 a 4 palabras seguidas, unidas sin
// separador, se pasa por HMAC-SHA256 con la sal de abajo. Si una huella coincide
// con la lista, la prueba falla y dice solo archivo:línea.
//
// LÍMITES, DICHOS. La sal está versionada a propósito: no es un secreto, solo
// impide usar tablas precalculadas. Quien sospeche un término concreto puede
// comprobarlo calculando su huella; lo que no puede es leer la lista. Es
// ofuscación contra la lectura casual, no cifrado.
//
// Mira lo VERSIONADO (`git ls-files`), no el disco: los informes reales están en
// .gitignore y pueden existir en una máquina sin ser un problema.

import {test} from 'node:test';
import assert from 'node:assert/strict';
import {spawnSync} from 'node:child_process';
import {createHmac} from 'node:crypto';
import {readFileSync} from 'node:fs';
import {fileURLToPath} from 'node:url';
import {dirname, resolve} from 'node:path';

const raiz = resolve(dirname(fileURLToPath(import.meta.url)), '..');

const SAL = 'hefesto-probanza:anonimato:v1';
const huella = (t) => createHmac('sha256', SAL).update(t).digest('hex');

// Identidad del cliente y detalle de su auditoría: prohibido en todo el árbol.
const SIEMPRE = new Set([
  '43384ae1612ab3441eaf76e161991201c57abda6fb8d0aab0fa41d84086af1e6',
  '4615a401c19921a38eb0d22b5589a0af0b59f88b0d95b166df492363a4e3eb23',
  'bb12bd971c8ae0325c73bac30f8c842f52e7005b761f6d5cd6ce846426ea166d',
  'c32609e3a1a296923c9d8a808771c7dfbbc396b04e0e1f0905b2ec36b6345c07',
  '2818561bbb7b3167e6dfd2aa7a945de8165449eaecfbf9507d3e20ff25231a35',
  'b81ecc79c3a0c2836bc56068433315c9ba4c868d5421b477fe23f0db185d0d5f',
  'afff28a793eedd4ad35d40564886c893d01b6eb8906f2de98f45d01b8d46972d',
  '68a67ccb30365c77f00fb0f8b3fb64c0b509f170cbf94b34d9639ce7f4ee3ec1',
  'b3cd661d1d4a3c76621d931b25f7ab571f62cdc208211fe2f5aa4995992af387',
]);
// Cifras e identificadores del informe real. tests/mesa.test.mjs los conserva
// porque son sus aserciones contra el informe real no versionado.
const INFORME = new Set([
  'a116c66b467681f440c9dbbf5991905d59775a9aa6c7b26bf2cabd0edd62e68a',
  'e1b85f64ecdd5651d582e19c18a37765f3404a99aebcd67c5ad20ce71c10d3b3',
  '978d8d304f0a3c12e7d05cc93f83a30397be5bd75a5c6d766c05dee6e063e2ff',
]);
const EXENTO_DE_INFORME = 'tests/mesa.test.mjs';
// Control positivo: la huella de una palabra NO sensible que el README tiene
// que contener. Si la normalización o el HMAC se rompen, esto deja de
// encontrarse y la guarda falla en vez de dar verde por vacuidad.
const CONTROL = '6332a9fe2cbd28a7310f30cffa7afb0828f490159978262bf7096960f3195746';

function palabras(texto) {
  return texto
    .toLowerCase()
    .normalize('NFD')
    .replace(/\p{M}/gu, '')
    .replace(/[^a-z0-9]+/g, ' ')
    .trim()
    .split(' ')
    .filter(Boolean);
}

function huellasDe(texto) {
  const p = palabras(texto);
  const salida = new Set();
  for (let i = 0; i < p.length; i += 1) {
    let unida = '';
    for (let n = 0; n < 4 && i + n < p.length; n += 1) {
      unida += p[i + n];
      salida.add(huella(unida));
    }
  }
  return salida;
}

function git(args) {
  return spawnSync('git', args, {cwd: raiz, encoding: 'utf8', maxBuffer: 64 * 1024 * 1024});
}

function hayRepo() {
  const r = git(['rev-parse', '--is-inside-work-tree']);
  return r.status === 0 && r.stdout.trim() === 'true';
}

const SIN_REPO = hayRepo() ? false
  : 'sin repositorio git (paquete descomprimido): no hay árbol versionado que revisar';

function versionados() {
  const r = git(['ls-files', '-z']);
  assert.equal(r.status, 0, `git ls-files falló (código ${r.status}): ${r.stderr}`);
  return r.stdout.split('\0').filter(Boolean).sort();
}

function lineasDe(archivo) {
  const bytes = readFileSync(resolve(raiz, archivo));
  if (bytes.includes(0)) return [];
  return bytes.toString('utf8').split(/\r?\n/);
}

// archivo:línea de cada línea con una huella prohibida.
function coincidencias(archivos, {incluirInforme = true} = {}) {
  const quedan = [];
  for (const f of archivos) {
    const informe = incluirInforme && f !== EXENTO_DE_INFORME;
    lineasDe(f).forEach((linea, i) => {
      for (const h of huellasDe(linea)) {
        if (SIEMPRE.has(h) || (informe && INFORME.has(h))) {
          quedan.push(`${f}:${i + 1}`);
          break;
        }
      }
    });
  }
  return quedan;
}

const esDoc = (f) => f.endsWith('.md');

test('la búsqueda mira algo (guarda contra el verde vacío)', {skip: SIN_REPO}, () => {
  const archivos = versionados();
  assert.ok(archivos.length > 20, `git ls-files devolvió ${archivos.length} archivos`);
  assert.deepEqual(palabras('Ñandú, "Probanza".'), ['nandu', 'probanza']);
  const enReadme = lineasDe('README.md').some((l) => huellasDe(l).has(CONTROL));
  assert.ok(enReadme, 'la huella de control no aparece en README.md: la normalización o el HMAC están rotos');
});

test('la documentación no nombra a la organización auditada ni reproduce su auditoría', {skip: SIN_REPO}, () => {
  const quedan = coincidencias(versionados().filter(esDoc));
  assert.deepEqual(quedan, [], `quedan datos del cliente en: ${quedan.join(', ')}`);
});

test('el código, los tests y los fixtures no nombran a la organización auditada', {skip: SIN_REPO}, () => {
  const quedan = coincidencias(versionados().filter((f) => !esDoc(f)));
  assert.deepEqual(quedan, [], `quedan datos del cliente en: ${quedan.join(', ')}`);
});

test('ningún nombre de archivo versionado nombra a la organización auditada', {skip: SIN_REPO}, () => {
  const quedan = versionados().filter((f) => [...huellasDe(f)].some((h) => SIEMPRE.has(h)));
  assert.deepEqual(quedan, [], `nombres de archivo con datos del cliente: ${quedan.join(', ')}`);
});
```

Rojo esperado: fallan «la documentación…» y «el código…»; pasan la guarda y la de nombres de archivo (hoy ningún
nombre versionado coincide; queda como regresión). Dos entradas, las dos obligatorias (la compuerta exige una en verde
con el número de la tarea):

```bash
bash $S/verificar.sh auditoria-anonimizar 1 --rojo 'node --test tests/anonimato.test.mjs'
bash $S/verificar.sh auditoria-anonimizar 1 "node --test --test-name-pattern='la búsqueda mira algo|ningún nombre de archivo' tests/anonimato.test.mjs"
```

Si el constructor necesita saber qué texto reemplazar en una línea señalada, la lee en el archivo; no escribe los
términos en commits, en `.superpowers/` ni en mensajes. Si se agregan términos a la lista en el futuro, la huella se
calcula fuera del árbol con `node -e` y la misma sal, sin dejar el término en ningún archivo ni en el historial de shell
versionado.

Commit: `git commit --only -- tests/anonimato.test.mjs -m "Agrega prueba de que el árbol versionado no nombra al cliente auditado"`

## Tarea 2: anonimizar la documentación

**Archivos:** `README.md`, `docs/LIMITES.md`, `docs/ARQUITECTURA.md`, `config/README.md`. Aplicar la tabla de
sustituciones a cada línea de los grupos A, B y C del inventario que caiga en estos archivos. Concretamente:

1. `README.md:397-410`: reemplazar por un párrafo que diga que los informes reales de spaudit **no se versionan**
   (están en `.gitignore`), que hay dos tipos (sin evidencia de equipos; con evidencia recolectada en otra máquina) y
   que no son intercambiables porque **un informe de spaudit lleva el dominio configurado en el manual y no el de la
   máquina de donde salió la evidencia**. Si hace falta un dominio, usar `organizacion.example`. Sin cifras reales.
2. `README.md:413-415`: la cita del manual pasa a `un manual que pide "proteger el sitio web" sin decir cómo
   (ejemplo ficticio)`.
3. `README.md:417-425`: anteponer `Salida ilustrativa, cifras ficticias:` y reemplazar las cifras de la línea de
   conformidad por `100 revisados · 2 abiertos · 98 sin verificar`; ajustar la cobertura a valores coherentes inventados
   (p. ej. `2%  ->  5%`). Las líneas de seguridad y probanza pueden quedar (el fixture de Strix y el escenario son
   inventados).
4. `README.md:469`: `fixtures/           informe de ejemplo inventado; los reales no se versionan`.
   `README.md:532-538`: quitar «de 147 controles»; conservar que es una corrida real sobre una organización real.
5. `docs/ARQUITECTURA.md:276`: misma cita ficticia del punto 2. `:281-285`: «dio **decenas de controles corroborados
   por un solo hallazgo** … no habla de decenas de controles de la organización auditada».
6. `docs/LIMITES.md` sección 6 (`:288-364`): quitar las cifras reales (147, 144, 32, 3 `NO_CUMPLE`), el dominio
   (`organizacion.example` si hace falta), los tres ids y áreas reales de `:347-348` y `:358`, y la frase de `:336-337`
   sobre qué áreas tienen hallazgos. Donde el razonamiento necesite un caso, usar uno **marcado «(ejemplo ficticio)»**,
   p. ej.: «un control de correo (`SP-01-01`, ficticio) que solo se comprueba en vivo desaparece del informe hecho sin
   red». Conservar las lecciones (el dominio viene del manual; `--sin-vivo` no reproduce comprobaciones en vivo; la
   contradicción con el fixture de Strix es el mismo dato contado dos veces).
7. `docs/LIMITES.md:414-417`: «Ese es el camino natural de cualquier organización auditada: correr el recolector…»
   (sin describir el procedimiento del cliente). `:487`: «todos los controles del catálogo» en vez de la cifra.
8. `docs/LIMITES.md:533, 544` y `config/README.md:84`: «la organización auditada».

Verificación (debe quedar sin apariciones en documentación; la de código sigue roja hasta la Tarea 3):

```bash
bash $S/verificar.sh auditoria-anonimizar 2 "node --test --test-name-pattern='la documentación' tests/anonimato.test.mjs"
```

Commit: `git commit --only -- README.md docs/LIMITES.md docs/ARQUITECTURA.md config/README.md -m "Anonimiza la documentación: el cliente auditado pasa a ser la organización auditada"`

## Tarea 3: anonimizar código, comentarios, tests y herramientas

**Archivos y cambios exactos:**

- `config/cargar.mjs:5`: «el informe de la organización auditada».
- `mesa/correspondencias.mjs:3-4`: `Cruzar "un control web dice que faltan cabeceras de seguridad" con …` (sin id);
  `:86-87`: «escrita sobre el catálogo de spaudit de la organización auditada».
- `mesa/cruce.mjs:10-12`: «Con los datos reales dio **decenas de controles corroborados por un solo hallazgo**: …
  no habla de decenas de controles de la organización auditada».
- `mesa/historia.mjs:6, 20`: `SP-18-03` → `SP-01-01`.
- `tools/medir-cobertura.mjs:15`: clave `colegio` → `auditada` (solo cambia la etiqueta impresa de una herramienta de
  desarrollo; no es contrato público).
- `tests/mesa.test.mjs:45`: reemplazar la línea por
  `assert.ok(typeof c.dominio === 'string' && c.dominio.length > 0, 'el informe real declara un dominio');`
- `tests/mesa.test.mjs:110`: «dio decenas de controles corroborados por un solo CWE-306».
- `tests/mesa.test.mjs:290`: nombre `'el de la organización auditada (sin evidencia de equipos)'`.
- `tests/config.test.mjs:6, 306, 309, 465, 473`: «la organización auditada» con el artículo que corresponda.
- `tests/config.test.mjs:191-208`: renombrar la variable `colegio` a `porDefecto` (líneas 191, 194, 196, 198, 208) y
  reemplazar la línea 200 por `assert.notEqual(a.dominio, b.dominio, 'otra entidad, otro dominio');` (la 201 queda).
  La intención del test (cambiar de entidad cambia el dominio) se conserva sin el literal.

No cambiar ninguna otra aserción ni la lógica de ningún módulo.

Verificación:

```bash
bash $S/verificar.sh auditoria-anonimizar 3 'node --test tests/anonimato.test.mjs'
```

Commit: `git commit --only -- config/cargar.mjs mesa/correspondencias.mjs mesa/cruce.mjs mesa/historia.mjs tools/medir-cobertura.mjs tests/mesa.test.mjs tests/config.test.mjs -m "Anonimiza comentarios, tests y herramientas: sin nombre ni dominio del cliente auditado"`

## Reglas para el constructor

- TDD: Tarea 1 en rojo con el test tal cual; Tareas 2 y 3 lo llevan a verde. No editar este plan ni
  `tests/anonimato.test.mjs` para hacerlo pasar.
- **No escribir el nombre ni el dominio del colegio cliente** en commits, comentarios nuevos, nombres de archivo ni en
  `.superpowers/`. El test dice dónde quedan; el texto se lee en el archivo.
- Todo lo pesado (suite completa) por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez. No exportar
  variables `CARGA_*` ni subir cupos.
- No tocar `.env`, `.githooks`, `.gitignore`, `vendor/` (sellado por hashes, `tests/higiene.test.mjs:101-111`) ni la
  skill del arquitecto. No push, merge, rebase, `--amend`, cambio de rama ni nada que reescriba historia.
- Commits con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No crear archivos con datos reales ni copiar los informes ignorados.
- `tap-*.txt` y `fallos-*.txt` quedan en `.superpowers/` y pueden llevar nombres de test con la palabra que se
  reemplaza: **nunca se commitean** (por eso `git commit --only`).
- No agregar al árbol ningún término sensible en claro ni codificado (base64, hex, invertido, URL): solo huellas.

## Verificación final

Cada comando por separado, con `bash $S/verificar.sh auditoria-anonimizar final '<comando>'`:

1. Test de aceptación: `node --test tests/anonimato.test.mjs`
2. No regresión de la suite (el conjunto de fallos es el de la base, con el test renombrado traducido):
   ```bash
   D=.superpowers/minimax/auditoria-anonimizar; ~/bin/carga-segura probanza-final -- sh -c "node --test --test-reporter=tap tests/*.test.mjs > $D/tap-final.txt 2>&1; true" && grep -E '^[[:space:]]*not ok ' $D/tap-final.txt | sed -E 's/^[[:space:]]*not ok [0-9]+ - //; s/ # .*$//' | sort -u > $D/fallos-final.txt && sed 's/el del colegio (sin evidencia de equipos)/el de la organización auditada (sin evidencia de equipos)/' $D/fallos-base.txt | sort -u > $D/fallos-esperados.txt && diff $D/fallos-esperados.txt $D/fallos-final.txt
   ```
   (Si `fallos-base.txt` no existe porque se saltó el paso previo de la Tarea 1, generarlo en un worktree detached de
   `f23a341` fuera del repo, por `carga-segura`, y borrarlo después; nunca restaurar la base en esta rama.)
3. Suite con el comando real del repo, informativa (en checkout limpio sale ≠0 por los archivos ignorados ausentes,
   antes y después): `~/bin/carga-segura probanza-npm -- npm test` — registrar con `verificar.sh` solo si el
   orquestador lo pide; el criterio es el punto 2.
4. Escáneres sobre el diff: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
5. Diff limpio: `git diff --stat origin/main..HEAD` debe listar solo los 12 archivos de las Tareas 1-3.

No hay analizador estático en el repo (sin ESLint, sin `tsc`): no se cita ninguno.

## Nota para el PR (texto literal para el cuerpo)

> Este PR anonimiza el árbol versionado: el cliente de auditoría pasa a ser «la organización auditada», su dominio
> pasa a `organizacion.example` y el detalle de su auditoría se reemplaza por ejemplos ficticios marcados como tales. Un test
> (`tests/anonimato.test.mjs`) impide que vuelva a entrar.
>
> **La historia de git todavía contiene el dominio y el detalle de la auditoría** (commit `f23a341` y cualquier rama
> creada desde él). **La historia no se limpia: es decisión expresa de César**, y el repositorio sigue privado.

## Ley 21.719 (ajuste de César, 1-dic)

Búsqueda en la base: `git grep -n -i -I -E '21\.?719|19\.?628|ya rige|en vigencia|entra en vigencia|1 de diciembre|2026-12-01|Agencia'`
→ solo `docs/LIMITES.md:42` (Ley 19.628, correcto: es la exigible hoy) y `vendor/hefesto-anonimizador/core/sensible.mjs:1`
(cita del art. 2 letra g, sin afirmar vigencia; `vendor/` está sellado y no se toca). **No hay afirmaciones de
vigencia de la Ley 21.719 en el repo**, así que no se agregan frases prohibidas al test. Regla para el constructor:
ningún texto nuevo puede decir que la Ley 21.719 «ya rige», darle vigencia el 1-dic-2026 ni presentar a la Agencia como
obligación actual; si hiciera falta mencionarla, usar «entra en vigencia el 15 de octubre de 2027» y «estamos
preparados», y lo exigible hoy es la Ley 19.628.

## Decisiones del dueño (César), no del plan

1. (Resuelta, 1-dic) La historia de git **no** se limpia y el repo sigue privado. Si en el futuro se publicara, la
   historia seguiría exponiendo el dato: eso habría que replantearlo entonces.
2. Si el prefijo `SP-` de los ids y el nombre de la herramienta `spaudit` (flag `--spaudit`, clave `spaudit` en
   `config/cargar.mjs:79`, nombres de fixtures) derivan de las siglas del colegio cliente. Si es así, renombrarlos es un
   cambio de contrato público (CLI y configuración) y va en otro PR con nota de versión. Este plan no los toca. La
   crítica (N1) recomienda decidirlo antes de compartir el repo con alguien fuera de la empresa.
3. Si el fixture inventado `mesa/fixtures/entidad-ejemplo/informe-conformidad.json` copia redacción del informe real
   (p. ej. los controles web `SP-22-02`/`SP-22-04`). No se puede comprobar: el informe real no está en disco.
4. Si las pruebas que leen archivos ignorados deben saltarse con aviso cuando faltan, para que `npm test` dé verde en
   un clon limpio (hoy no puede; ya lo vio la auditoría del 29-nov).

## Fuera de alcance

- Reescribir o limpiar la historia (decisión expresa de César: no se hace), force-push, borrar el repo, tocar otras ramas o el checkout principal (que tiene `.gitignore`
  modificado sin commitear por otra sesión).
- Los informes reales ignorados y su eventual borrado en otras máquinas.
- Renombrar `spaudit`, el prefijo `SP-` o el catálogo de categorías (`mesa/correspondencias.mjs:31-81`).
- Cambiar las aserciones numéricas de `tests/mesa.test.mjs` contra el informe real.
- `vendor/` y el porte al núcleo (otros hallazgos del informe de diagnóstico).
- Hacer verde la suite en un clon limpio.


## Proveedores permitidos (decisión del 1-dic)

El árbol contiene datos de un cliente hasta que este plan termine. Constructor: **Claude headless (sonnet)**, lanzado
por el orquestador. Revisión: **solo Claude** (`ARQUITECTO_CADENA=claude`). Crítica del plan: desactivada
(`ARQ_CRITICA_PLAN=0`). **Nada de este árbol, del diff, de los logs ni de `verificacion.txt` se envía a MiniMax,
Codex, Copilot, Gemini/Antigravity ni DeepSeek**, ni por las herramientas del arnés ni por otra vía. Si una
herramienta del flujo lo exigiera, `bloqueo.md` y no se usa. No se hace push ni PR sin el visto bueno de César.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
