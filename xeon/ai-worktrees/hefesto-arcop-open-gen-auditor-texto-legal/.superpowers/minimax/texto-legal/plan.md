# Texto legal de la Ley 21.719 en hefesto-arcop-open-gen-auditor (vigencia 15-10-2027; hoy rige la 19.628)

- Rama: `fix/texto-legal`, creada desde `origin/develop` @ `5a592b7` (igual a `origin/main`).
- Worktree: `/home/cesar/ai-worktrees/hefesto-arcop-open-gen-auditor-texto-legal`.
- Cubre: orden de César del 2026-12-01, «Texto legal» (sin id de informe). Es el mismo arreglo que la Tarea 3 del
  repo hermano (`arcop-open-gen-auditor-sistema-completo`, plan `auditoria-modales-contraste`), adaptado a las
  líneas de esta base. La prueba guardiana es **la misma, con la misma lista cerrada**.
- Entidad: Hefesto. Dos tareas, un solo carril.

## Diagnóstico

Todo verificado leyendo la base `5a592b7`. Rutas relativas a la raíz del worktree.

**Hecho de fondo** (instrucción de César): la Ley 21.719 **no rige hoy**. La Ley 21.855 (BCN idNorma 1230520, fuente
dada por César; el arquitecto no la abrió) postergó su vigencia al **15 de octubre de 2027**. Hoy rige la Ley
19.628. La mención de la 21.719 se queda, con la fecha nueva, y se dice que el sistema ya está preparado para ella.
Prohibido: «ya rige», «vigente» o «en vigor» para la 21.719 hoy; el 1-dic-2026 como fecha de vigencia; la Agencia de
Protección de Datos como obligación actual.

**Pila de pruebas.** `apps/gen-auditor/package.json:14`: `"test": "node --test tests/*.test.js"` (Node `>=22.12`; el
equipo tiene v22.23.4). Modelo de estilo: `apps/gen-auditor/tests/security.test.js:1`
(`import test from 'node:test';import assert from 'node:assert/strict'`). No hay `node_modules` en el worktree: la
prueba guardiana no los necesita (solo `node:fs`); la suite completa sí (preparación en la verificación final). El CI
(`.github/workflows/ci.yml`) solo corre el paquete PHP; no corre nada de `apps/gen-auditor`.

**Inventario** (`git grep -nE '21\.719|21719|Agencia|1 de diciembre|01-12-2026|1-dic|ya rige|vigente|en vigor'` y
además `-i 'agencia|vigencia|obligatori|diciembre'` sobre la base):

| Archivo:línea | Texto hoy | Problema | Acción |
|---|---|---|---|
| `apps/gen-auditor/web/main.jsx:48` (pie `footnote` de la vista Privacidad, **público**) | «Transición normativa: Ley 21.719 desde el 01-12-2026. …» | fecha derogada como vigencia | Tarea 1 |
| `apps/gen-auditor/docs/SEGURIDAD.md:8` | «La Ley 21.719 entra en vigor el 01-12-2026. …» | fecha derogada, «en vigor» | Tarea 1 |
| `ESTADO-Y-PENDIENTES.md:51` | «transición Ley 21.719 (vigente desde 01-12-2026)» | «vigente desde», fecha derogada | Tarea 1 |
| `README.md:8-9` | «El ciclo ARCOP de la **Ley 21.719** —…» | presenta la 21.719 como la ley que se cumple hoy | Tarea 1 |
| `composer.json:3` (`description`) | «El ciclo ARCOP de la Ley 21.719 (…)» | igual | Tarea 1 |
| `CHANGELOG.md:139` | «solicitudes de la Ley 21.719» | entrada histórica | No se reescribe; Tarea 2 agrega una entrada nueva |
| `CLAUDE.md:3` | «el ciclo ARCOP de la Ley 21.719 como panel Blade» | instrucciones de agente | **No se toca** (decide César) |
| `.github/workflows/ci.yml:27`, `src/Http/Controllers/RecepcionController.php:84` | comentarios internos | no hablan de vigencia | No se tocan |
| `docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md:5` | «ciclo ARCOP completo de la Ley 21.719» | plan histórico, no habla de vigencia | No se toca |
| `apps/gen-auditor/server/app.js:96`, `apps/gen-auditor/openapi.json:2775`, `composer.json:6` (`ley-21719`) | identificador `CL-21719` / etiqueta | código de dato, no texto | No se tocan (cambiarlos rompe la API) |
| `apps/gen-auditor/docs/SEGURIDAD.md:5` | URL de Academia Judicial con «crea-la-agencia» | URL de la fuente | No se toca |

No hay en la base ninguna mención de la Agencia como obligación ni de «ya rige». Las demás coincidencias de
`vigente`/`vigencia`/`obligatori` (`README.md:62`, `README.md:200`, `config/arcop-panel.php:49`,
`resources/views/solicitudes/show.blade.php:55`, `src/Http/Controllers/RecepcionController.php:148`,
`apps/gen-auditor/web/main.jsx:49`, `apps/gen-auditor/docs/SEGURIDAD.md:13,24,53`, `VALIDACION.md:12`) hablan de
bloqueos, autorizaciones, claves o campos, no de la ley.

**Comprobado por el arquitecto** en una copia de los cinco archivos fuera del repo: la prueba guardiana da
`# pass 2 / # fail 9` en la base y `# pass 11 / # fail 0` con los cinco reemplazos de la Tarea 1; `composer.json`
sigue siendo JSON válido. Cada texto viejo aparece exactamente una vez.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son reemplazos de texto en cinco archivos, una prueba de lectura
  de archivos y una entrada de CHANGELOG; no hay variantes de comportamiento ni acoplamiento que resolver.

## Reglas para el constructor (todas las tareas)

- TDD estricto: copias el test de la tarea **tal cual**, lo corres y confirmas el **rojo esperado**; luego el cambio
  mínimo; luego verde. Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español, **sin
  atribución a IA** (ni `Co-Authored-By`).
- Los reemplazos son **literales**: copia el «texto nuevo» exacto, sin reformular ni agregar frases.
- No editar este plan ni los tests de aceptación para hacerlos pasar. Si un test parece equivocado, escribe
  `.superpowers/minimax/texto-legal/bloqueo.md` con la evidencia y sigue con la otra tarea.
- Todo lo pesado (`npm ci`, `npm test`, `npm run build`) va por `~/bin/carga-segura <nombre> -- <comando>`, un trabajo
  a la vez. No exportar variables `CARGA_*` ni subir cupos. `node --test tests/texto-legal.test.js` no tiene
  dependencias y corre directo.
- No tocar `.env`, `.githooks`, `CLAUDE.md`, `.github/`, `src/`, `openapi.json`, `server/`, ni las entradas
  históricas de `CHANGELOG.md`, ni los worktrees `wt-*` ni otros checkouts. No push, merge, rebase ni cambio de rama.
  Nada de credenciales en código ni en logs.
- No agregar dependencias. `.superpowers/` no se versiona en este repo: no lo agregues a ningún commit.

## Tarea 1: prueba guardiana y textos de la Ley 21.719 (main.jsx, docs, README, composer)

**Archivos:** `apps/gen-auditor/tests/texto-legal.test.js` (nuevo), `apps/gen-auditor/web/main.jsx`,
`apps/gen-auditor/docs/SEGURIDAD.md`, `ESTADO-Y-PENDIENTES.md`, `README.md`, `composer.json`.

**Comportamiento exacto** (reemplazos literales; cada texto viejo aparece una sola vez):

1. `apps/gen-auditor/web/main.jsx:48` (dentro de `<p className="footnote">…</p>`; no se toca nada más de la línea)

   Texto actual:

```text
Transición normativa: Ley 21.719 desde el 01-12-2026. No se aplican plazos ni decisiones de un régimen sin revisar su vigencia y alcance.
```

   Texto nuevo:

```text
Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y Gen-Auditor ya está preparado para ella. No se aplican plazos ni decisiones de un régimen sin revisar su vigencia y alcance.
```

2. `apps/gen-auditor/docs/SEGURIDAD.md:8`

   Texto actual:

```text
- La Ley 21.719 entra en vigor el 01-12-2026. Versionar reglas y revisar régimen aplicable. No calcular derechos/plazos nuevos como si estuvieran vigentes antes de esa fecha.
```

   Texto nuevo:

```text
- Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027 ([Ley 21.855](https://www.bcn.cl/leychile/navegar?idNorma=1230520), que postergó su vigencia) y el sistema ya está preparado para ella. Versionar reglas y revisar régimen aplicable. No calcular derechos ni plazos de la Ley 21.719 antes del 15 de octubre de 2027.
```

3. `ESTADO-Y-PENDIENTES.md:51` (solo este fragmento de la línea)

   Texto actual:

```text
Ley 19.628 y transición Ley 21.719 (vigente desde 01-12-2026), plazos
```

   Texto nuevo:

```text
Ley 19.628 (la que rige hoy) y Ley 21.719 (entra en vigencia el 15 de octubre de 2027; el sistema ya está preparado para ella), plazos
```

4. `README.md:8-9`

   Texto actual:

```text
El ciclo ARCOP de la **Ley 21.719** —recibir la solicitud de un vecino y
resolverla con fundamento— como panel Blade, para **cualquier Laravel 12/13**.
```

   Texto nuevo:

```text
El ciclo ARCOP —recibir la solicitud de un vecino y resolverla con
fundamento— como panel Blade, para **cualquier Laravel 12/13**. Diseñado
conforme a la **Ley 19.628**, que es la que rige hoy, y preparado para la
**Ley 21.719**, que entra en vigencia el 15 de octubre de 2027.
```

5. `composer.json:3` (valor de `"description"`)

   Texto actual:

```text
El ciclo ARCOP de la Ley 21.719 (recepción y resolución de solicitudes) como panel Blade, para cualquier Laravel: sin Filament, sin Livewire, sin Tailwind y sin JS.
```

   Texto nuevo:

```text
El ciclo ARCOP (recepción y resolución de solicitudes) como panel Blade, para cualquier Laravel: sin Filament, sin Livewire, sin Tailwind y sin JS. Diseñado conforme a la Ley 19.628 y preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.
```

`composer.json` debe seguir siendo JSON válido. No se cambian `keywords` (`ley-21719`) ni ningún `CL-21719`.

**Test de aceptación (prueba guardiana)** — `apps/gen-auditor/tests/texto-legal.test.js`, tal cual (idéntico al del
repo hermano):

```js
// Prueba guardiana del texto legal (orden de César, 2026-12-01).
// Hecho: la Ley 21.719 NO rige hoy; su vigencia se postergó al 15 de octubre de 2027 (Ley 21.855).
// Lo exigible hoy es la Ley 19.628. La mención de la 21.719 se mantiene, con la fecha nueva y
// diciendo que el sistema ya está preparado para ella.
// Lista CERRADA de frases prohibidas: agregar una frase nueva aquí es una decisión del dueño.
import test from 'node:test';import assert from 'node:assert/strict';import {readFileSync} from 'node:fs';

const root=new URL('../../../',import.meta.url);
// main.jsx es la interfaz pública; los demás son documentación versionada que la describe.
const FILES=['apps/gen-auditor/web/main.jsx','apps/gen-auditor/docs/SEGURIDAD.md','ESTADO-Y-PENDIENTES.md','README.md','composer.json'];
const read=f=>{let s=readFileSync(new URL(f,root),'utf8');if(f.endsWith('.jsx'))s=s.replace(/\/\*[\s\S]*?\*\//g,'').replace(/(^|[\s;{}])\/\/[^\n]*/g,'$1');return s;};

const FORBIDDEN=[
 [/\bya rige\b/i,'«ya rige»'],
 [/\bya (est[aá] )?vigente\b/i,'«ya vigente»'],
 [/\bya entr[oó] en (vigencia|vigor)\b/i,'«ya entró en vigencia/vigor»'],
 [/\b(vigente|en vigor|en vigencia|rige) desde\b/i,'«vigente/en vigor/rige desde» (la vigencia se dice con «entra en vigencia el 15 de octubre de 2027»)'],
 [/\b0?1[-/.]12[-/.]2026\b|\b2026-12-01\b|\b1[ º°]?(de )?dic(iembre|\.)?( de)? 2026\b|\b1-dic-2026\b/i,'1 de diciembre de 2026 (fecha de vigencia derogada)'],
 [/\b(debe|deber[aá]n?|obligaci[oó]n|obligatori[oa]|exig\w*|notific\w*|report\w*|informar)\b[^.\n]{0,80}\bAgencia\b/i,'la Agencia de Protección de Datos presentada como obligación actual'],
];
// Ventana de la frase que rodea cada mención: del delimitador anterior al siguiente.
function sentences(text,needle){const out=[];let i=-1;
 while((i=text.indexOf(needle,i+1))!==-1){
  let a=i,b=i;while(a>0&&!/[.!?\n<>'"`]/.test(text[a-1])||(a>0&&text[a-1]==='.'&&/\d/.test(text[a-2]||'')&&/\d/.test(text[a]||'')))a--;
  while(b<text.length&&!/[.!?\n<>'"`]/.test(text[b])||(text[b]==='.'&&/\d/.test(text[b-1]||'')&&/\d/.test(text[b+1]||'')))b++;
  out.push(text.slice(a,b+1));}
 return out;}

for(const f of FILES){
 test(`${f}: sin frases prohibidas sobre la vigencia`,()=>{
  const t=read(f),fails=[];
  for(const [re,label] of FORBIDDEN){const m=re.exec(t);if(m)fails.push(`${label}: «${t.slice(Math.max(0,m.index-60),m.index+m[0].length+60).replace(/\s+/g,' ')}»`);}
  assert.deepEqual(fails,[]);
 });
 test(`${f}: cada mención de la Ley 21.719 que habla de vigencia lleva la fecha nueva, y el sistema se declara preparado`,()=>{
  const t=read(f);if(!t.includes('21.719'))return;
  const fails=[];
  for(const s of sentences(t,'21.719'))if(/vigen|vigor|\brig[ea]\b|desde|transici/i.test(s)&&!/15 de octubre de 2027/.test(s))fails.push(s.replace(/\s+/g,' ').trim());
  assert.deepEqual(fails,[],'mención de vigencia sin «15 de octubre de 2027»');
  assert.match(t,/preparad[oa]s?\s+para\s+(ella|la\s+\**Ley\s+21\.719)/i,'falta decir que el sistema ya está preparado para la Ley 21.719');
 });
}

test('la interfaz nombra la ley que rige hoy (19.628) junto a la 21.719',()=>{
 const t=read('apps/gen-auditor/web/main.jsx');
 assert.match(t,/21\.719/,'la interfaz debe seguir mencionando la Ley 21.719 (no se quita)');
 assert.match(t,/19\.628/,'la interfaz debe decir que hoy rige la Ley 19.628');
 assert.match(t,/entra en vigencia el 15 de octubre de 2027/,'fórmula de vigencia: «entra en vigencia el 15 de octubre de 2027»');
});
```

**Rojo esperado en la base:** `# pass 2`, `# fail 9` (README y composer pasan el de frases prohibidas y fallan el de
«preparado»; los otros tres archivos fallan los dos; falla el de la interfaz).

**Verificación** (con `bash $S/verificar.sh texto-legal 1 [--rojo] '<comando>'`):

```bash
cd /home/cesar/ai-worktrees/hefesto-arcop-open-gen-auditor-texto-legal/apps/gen-auditor
node --test tests/texto-legal.test.js                                            # → # pass 11, # fail 0
node -e "JSON.parse(require('fs').readFileSync('../../composer.json','utf8'))"   # → salida 0
```

**Criterios de aceptación:** 11/11 en la prueba guardiana; JSON válido; `git diff 5a592b7 --stat` de esta tarea toca
solo los seis archivos listados.

**Commit:** `git commit --only -- apps/gen-auditor/tests/texto-legal.test.js apps/gen-auditor/web/main.jsx apps/gen-auditor/docs/SEGURIDAD.md ESTADO-Y-PENDIENTES.md README.md composer.json -m "docs(legal): la Ley 21.719 entra en vigencia el 15-10-2027 (Ley 21.855); hoy rige la 19.628 y el sistema queda preparado"`

## Tarea 2: entrada nueva en el CHANGELOG

**Archivo:** `CHANGELOG.md` (el repo usa Keep a Changelog; hoy `## Sin publicar` está vacío, línea 8).

**Comportamiento exacto:** insertar, justo debajo de la línea `## Sin publicar` (dejando una línea en blanco antes y
después del bloque), este texto literal. No se modifica ninguna otra línea del archivo, en particular la entrada
histórica de la línea 139.

```markdown
### Corregido

- **Fecha de vigencia de la Ley 21.719 en Gen-Auditor y en la documentación.** Hoy rige la Ley 19.628.
  La Ley 21.719 entra en vigencia el 15 de octubre de 2027 (la Ley 21.855 postergó la fecha anterior) y el sistema ya está preparado para ella.
  Corregidos el pie de la vista Privacidad, `apps/gen-auditor/docs/SEGURIDAD.md`, `ESTADO-Y-PENDIENTES.md`, el
  `README.md` y la descripción de `composer.json`. La prueba `apps/gen-auditor/tests/texto-legal.test.js` impide
  que vuelvan las frases prohibidas.
```

**Test de aceptación** (comando de shell; sale 1 en la base y 0 con la entrada):

```bash
cd /home/cesar/ai-worktrees/hefesto-arcop-open-gen-auditor-texto-legal
bash -c 'sec=$(awk "/^## Sin publicar/{f=1;next} /^## \\[/{f=0} f" CHANGELOG.md); printf "%s" "$sec" | grep -q "entra en vigencia el 15 de octubre de 2027" && printf "%s" "$sec" | grep -q "Ley 19.628" && ! printf "%s" "$sec" | grep -qiE "ya rige|01-12-2026|1 de diciembre|en vigor" && test "$(git diff 5a592b7 -- CHANGELOG.md | grep -c "^-[^-]")" = 0'
```

**Rojo esperado en la base:** salida 1 (la sección `## Sin publicar` está vacía).

**Verificación** (con `bash $S/verificar.sh texto-legal 2 [--rojo] '<comando>'`): el comando de arriba → salida 0.

**Criterios de aceptación:** la entrada está dentro de `## Sin publicar`; el diff de `CHANGELOG.md` contra la base
solo agrega líneas (cero líneas borradas).

**Commit:** `git commit --only -- CHANGELOG.md -m "docs(changelog): registra la corrección de la vigencia de la Ley 21.719"`

## Verificación final

```bash
cd /home/cesar/ai-worktrees/hefesto-arcop-open-gen-auditor-texto-legal/apps/gen-auditor
~/bin/carga-segura gen-auditor-npm-ci -- npm ci
~/bin/carga-segura gen-auditor-test -- npm test        # suite completa de node:test (incluye texto-legal)
~/bin/carga-segura gen-auditor-build -- npm run build  # Vite: comprobación de sintaxis de main.jsx
cd /home/cesar/ai-worktrees/hefesto-arcop-open-gen-auditor-texto-legal
git diff --quiet 5a592b7 -- CLAUDE.md .github src apps/gen-auditor/server apps/gen-auditor/openapi.json   # → salida 0
```

La app no tiene ESLint ni `tsc` (es `.jsx`): el build de Vite es la comprobación estática. El paquete PHP solo
cambia la `description` de `composer.json`; Pint, PHPStan y Pest no se ven afectados y no se corren. Si un test ajeno
de `npm test` falla por entorno (por ejemplo `database.test.js` con PGlite), registra la salida en
`verificacion.txt` y escribe `bloqueo.md` con el error literal antes de tocar nada (nada de `git stash` ni de
cambiar de rama para comparar: esta tarea no toca `server/` ni `sql/`).

## Fuera de alcance

- **Defectos de diálogos nativos (CA-7) y de contraste y foco (CA-8)** que esta copia comparte con el repo hermano
  (`main.jsx`, `style.css`): necesitan su propio carril; no se tocan aquí.
- `CLAUDE.md:3` (mención de la 21.719 en las instrucciones de agente): decide César.
- `CHANGELOG.md:139` y `docs/superpowers/plans/2026-08-24-ciclo1-panel-arcop-blade.md:5`: historial, no se reescribe.
- Identificadores `CL-21719` (API, SQL, OpenAPI) y la etiqueta `ley-21719` de `composer.json`: códigos, no texto.
- Añadir la prueba guardiana al CI (`.github/workflows/ci.yml` no corre `apps/gen-auditor`): carril aparte.
- El nombre del paquete `muni-graneros/laravel-arcop-panel` en `composer.json:2` dentro de un repo Hefesto: decide
  César.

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
