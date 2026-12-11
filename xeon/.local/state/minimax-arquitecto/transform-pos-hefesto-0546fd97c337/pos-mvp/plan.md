# Plan `pos-mvp`, ronda 3: transformación a Hefesto de `hefesto-pos-source`

Slug: `pos-mvp` · rama `feature/pos-transformacion-hefesto` · checkout `/home/cesar/Dev/ai-worktrees/transform-pos-hefesto` · base `9874d8d` (origin/main)

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

**Estado tras la revisión 2.** Lo que sigue se verificó leyendo el working tree, `revision-2.md` y `verificacion.espejo`.

1. **Las Tareas 1, 2, 3, 4, 6 y 7 están cumplidas.** `revision-2.md:3` lo dice expresamente. Sus commits son:
   - Tarea 3: `9bfa941`
   - Tarea 4: `115c2f3`
   - Tarea 6: `8537782`
   - Tarea 7: `a858860`
   - Tareas 1 y 2: commits anteriores en la misma rama.

   La evidencia de rojo y verde de cada una está en `verificacion.espejo`; el último `pnpm test` termina en `PASS: 15 archivos de prueba.` (`verificacion.espejo:1223`). **No se vuelven a tocar.**

2. **La Tarea 5 está mal: es el ítem que se repite.** Commit `d176658`.
   - **Condición del job `construir`.** `.github/workflows/desplegar.yml:25` dice `if: startsWith(github.repository, 'Hefesto-spa/')`. Así el workflow corre en cualquier repositorio de la organización. El plan pedía la igualdad exacta con `Hefesto-spa/hefesto-pos-source`.
   - **Condición del job `publicar-coolify`.** `desplegar.yml:70` dice `if: ${{ needs.construir.result == 'success' && vars.COOLIFY_DESPLIEGUE == 'true' }}` y le falta la condición del repositorio. Eso incumple el criterio 2 de la Tarea 5: «Cada job lleva `if: github.repository == 'Hefesto-spa/hefesto-pos-source'`».
   - **Comentarios que justifican el desvío.** `desplegar.yml:23-24` y `:69` dicen que la condición se hereda por `needs`.
   - **Test sellado reescrito.** En `tests/despliegue.test.mjs:15-30`, MiniMax cambió el test de aceptación sellado para que pasara con el desvío:
     - `CONDICION` ahora usa `startsWith`;
     - exige que la condición aparezca exactamente una vez;
     - prohíbe repetirla en `publicar-coolify`.

     Eso es lo contrario de lo que pide el plan.
   - **Por qué volvió a fallar.** Las dos instrucciones anteriores eran ediciones puntuales («sustituir la línea X»). MiniMax las tomó como una invitación a rediseñar y quitó una duplicación que es intencional. Esta vez la instrucción es reemplazar los dos archivos completos con un contenido exacto y comprobarlo después con `grep`.

3. **El nombre del repositorio está confirmado.** `/home/cesar/Dev/personal/mvp/hefesto-pos-source/.git/config:7` dice `origin = git@github.com:Hefesto-spa/hefesto-pos-source.git`.
   - En `:27` hay un segundo remoto, `ci = buguenocesar92/hefesto-pos-source-ci`: es el espejo donde corren las suites.
   - La condición exacta hace que el job quede *skipped* en ese espejo, y eso es lo que se busca: el espejo no debe desplegar.

4. **Desvíos ya aceptados por el revisor**, que el plan ahora recoge como texto oficial (ver «Cambios al plan»):
   - Tarea 2: la clave correcta es `socioeconomico`; el plan sellado traía `socioeconico`.
   - Tarea 7, firma: es `elementosFocalizables(raiz: Element)`. Con `ParentNode`, `tsc` daba TS2345 (`verificacion.espejo:1077`).
   - Tarea 7, aserción: `tests/foco.test.mjs:33` es `!pagina.includes('<a className="brand"')`.

5. **Un defecto que no corrige este plan, solo se informa.** `app/page.tsx` llama a `fetch('/api/pos')` sin `Authorization`, y `middleware.js:59-72` exige `Bearer`. Ver «Fuera de alcance».

## Patrones de diseño (Refactoring Guru)

**No.** La única tarea pendiente reescribe un workflow YAML y su test, así que no hay jerarquía de clases ni comportamiento que varíe. En las tareas ya cumplidas solo hay catálogos de datos cerrados y un helper de DOM. El catálogo lo dice así: «si el caso es único o trivial, una función o una rama condicional basta (introducir el patrón sin casos reales es sobreingeniería)» (`~/Dev/api-exports/refactoring-guru/catalog.json:620`, `:687`).

---

## Tarea 1: Decisión de paquetes y contrato de tokens de marca — **CUMPLIDA, NO TOCAR**

**Archivos (ya commiteados; no modificar):** `docs/ADOPCION-PAQUETES.md`, `docs/marca-hefesto.json`, `README.md` (enlaces) y `tests/adopcion.test.mjs`.

**Contrato.** Es el del plan sellado anterior y se conserva sin cambios. El test completo es `tests/adopcion.test.mjs`, tal como está commiteado. Verifica:
- los cinco paquetes, `404`, `^8.4`, Filament, `PHP 8.3`, `BuscaTitulares` y `tokens.css`;
- que no haya ningún `.php` ni `composer.json` en el repositorio;
- los 44 tokens con `tema: light`;
- los enlaces desde el README.

**Verificación de regresión**
```
$ node --experimental-strip-types tests/adopcion.test.mjs
PASS: decisión de paquetes, contrato de tokens y enlaces desde el README.
```

**Criterios de aceptación** (sin cambios)
1. `docs/ADOPCION-PAQUETES.md` menciona los cinco paquetes, el 404, `^8.4`, Filament, la decisión de no agregar PHP 8.3 y cita `BuscaTitulares`.
2. `docs/marca-hefesto.json` tiene 44 tokens, tema `light`, fuente `tokens.css` y fecha `2026-12-09`.
3. Un recorrido del repositorio no encuentra ningún `.php` ni `composer.json`.
4. El README enlaza los dos documentos nuevos.
5. El test de arriba imprime su `PASS`.

---

## Tarea 2: Módulo de privacidad (`lib/privacidad.ts`) — **CUMPLIDA, NO TOCAR**

**Archivos (ya commiteados; no modificar):** `lib/privacidad.ts` y `tests/privacidad.test.mjs`.

**Contrato.** Se conserva el del plan anterior: `BASES` (6), `CATEGORIAS` (12), `SISTEMAS` (7) y `comoSeBusca(): string`, que no menciona el RUT. La única diferencia es la clave: es **`socioeconomico`**, tal como está en el código.

**Verificación de regresión**
```
$ node --experimental-strip-types tests/privacidad.test.mjs
PASS: catálogo cerrado de bases y categorías, registro de sistemas y ayuda de búsqueda.
```

**Criterios de aceptación** (sin cambios)
1. `BASES` tiene exactamente 6 claves y `CATEGORIAS` exactamente 12.
2. `esSensible` es `false` solo para `identificacion` y `contacto`.
3. Los 7 sistemas declaran una base legal válida, campos no vacíos y categorías del catálogo.
4. `comoSeBusca()` es una función exportada y su texto no ofrece el RUT.

---

## Tarea 3: Quitar el RUT de la búsqueda y llevar la privacidad a la interfaz — **CUMPLIDA (`9bfa941`), NO TOCAR**

**Archivos (no modificar):** `components/operations.tsx`, `app/page.tsx`, `app/globals.css` (`.search-help`) y `tests/privacidad-ui.test.mjs`.

**Verificación de regresión**
```
$ node --experimental-strip-types tests/privacidad-ui.test.mjs
PASS: la búsqueda de proveedores no ofrece el RUT y la privacidad se declara en la interfaz.
```

**Criterios de aceptación** (sin cambios)
1. `components/operations.tsx` no contiene `p.rut` ni el texto «RUT o contacto».
2. El campo de búsqueda declara `aria-describedby="ayuda-busqueda-proveedor"`. Debe existir un `<p>` con ese `id`, que salga de `comoSeBusca()` y quede fuera del toolbar.
3. La pestaña Configuración tiene el apartado «Privacidad y bases de licitud».

---

## Tarea 4: CI que corre la suite real (bats + shellcheck + permisos) — **CUMPLIDA (`115c2f3`), NO TOCAR**

**Archivos (no modificar):** `.github/workflows/ci.yml`, `package.json` (`test:bats`, `lint:shell`), `scripts/backup.sh`, `scripts/restore.sh` (`WRANGLER_BIN`), `tests/backup_restore.bats` y `tests/ci.test.mjs`.

**Verificación de regresión**
```
$ pnpm run test:bats
1..5
ok 1 backup escribe el volcado con el wrangler inyectado
ok 2 restore aplica el respaldo sobre el binding
ok 3 restore rechaza un origen inexistente con codigo 64 y no llama a wrangler
ok 4 ninguno de los dos scripts ejecuta SQL destructivo
ok 5 el ciclo completo escribe el volcado y lo aplica
$ pnpm run lint:shell        # sin salida, código 0
```

**Criterios de aceptación** (sin cambios)
1. `pnpm run test:bats` corre las 5 pruebas en verde.
2. `backup.sh` y `restore.sh` aceptan `WRANGLER_BIN` y mantienen el valor por defecto actual.
3. `pnpm run lint:shell` termina con 0 hallazgos.
4. `ci.yml` declara `permissions: contents: read`, instala bats 1.13.0 y shellcheck 0.11.0 con sus checksums, y tiene los pasos `Suite bats` y `Shell lint`.
5. `restore.sh` con un origen inexistente sale con código 64 sin invocar a wrangler.

---

## Tarea 5: Workflow de despliegue con la condición exacta del repositorio — **REHACER (ítem repetido)**

**Archivos:** solo estos dos, y se **reemplazan completos** con la herramienta Write. No se usa Edit ni se editan líneas sueltas.
- `tests/despliegue.test.mjs`
- `.github/workflows/desplegar.yml`

**Regla explícita para esta tarea (léela antes de empezar)**
- La condición `github.repository == 'Hefesto-spa/hefesto-pos-source'` aparece **dos veces a propósito**: una en cada job.
  - **No es una duplicación que haya que quitar.** Es defensa en profundidad: si alguien quita `needs:` o agrega `if: always()`, el job de publicación sigue sin correr fuera del repositorio.
- No uses `startsWith`, no uses `needs.construir.result` y no escribas comentarios que digan que la condición «se hereda».
- **Está prohibido modificar el test para que pase.** El contenido de `tests/despliegue.test.mjs` es el de abajo, byte por byte.
  - Si algo falla después del paso 3, **detente y reporta la salida literal**; no rediseñes.

### Paso 1 — Reemplazar el test (rojo)

Escribe `tests/despliegue.test.mjs` con este contenido exacto (archivo completo):

```js
import assert from 'node:assert/strict';
import {readFileSync, existsSync} from 'node:fs';

const raiz = new URL('../', import.meta.url);
const despliegue = new URL('.github/workflows/desplegar.yml', raiz);

assert.ok(existsSync(despliegue), 'falta .github/workflows/desplegar.yml');
// Los comentarios explican lo que NO se hace: se leen aparte para no contar
// como configuración la palabra "pull_request".
const texto = readFileSync(despliegue, 'utf8');
const configuracion = texto.split('\n').filter((l) => !/^\s*#/.test(l)).join('\n');

// La condición es por repositorio: con la de una cuenta personal el job
// quedaría skipped en la organización.
const CONDICION = "github.repository == 'Hefesto-spa/hefesto-pos-source'";
assert.ok(configuracion.includes(CONDICION), 'falta la condición del repositorio');
assert.ok(!configuracion.includes('buguenocesar92'), 'la condición no puede ser la de una cuenta personal');
assert.ok(!/pull_request/.test(configuracion), 'este workflow no debe dispararse con pull_request');
assert.match(configuracion, /branches: \[main\]/, 'sólo la rama principal');

// Cada job lleva la condición exacta (criterio 2): un prefijo de organización
// dejaría correr el workflow en cualquier otro repositorio de Hefesto-spa.
assert.ok(!configuracion.includes('startsWith('), 'la condición debe ser la igualdad exacta, no un prefijo');
const [jobConstruir, jobPublicar] = configuracion.split(/\n {2}publicar-coolify:\n/);
assert.ok(jobPublicar, 'falta el job publicar-coolify');
assert.match(jobConstruir, /\n {4}if: github\.repository == 'Hefesto-spa\/hefesto-pos-source'\n/, 'el job construir no lleva la condición exacta');
assert.ok(jobPublicar.includes(CONDICION), 'el job publicar-coolify no lleva la condición del repositorio');
assert.equal(configuracion.split(CONDICION).length - 1, 2, 'la condición debe estar en los dos jobs');

// Permisos mínimos y acciones fijadas por SHA.
assert.match(configuracion, /permissions:\s*\n\s+contents: read/, 'falta permissions: contents: read');
const usos = [...configuracion.matchAll(/uses:\s*([^\s#]+)\s*(?:#\s*(\S+))?/g)];
assert.ok(usos.length > 0, 'el workflow no usa ninguna acción');
for (const [, referencia, version] of usos) {
  assert.match(referencia, /^[\w.-]+\/[\w.-]+@[0-9a-f]{40}$/, `la acción ${referencia} no está fijada por SHA`);
  assert.ok(version, `la acción ${referencia} no dice qué versión es`);
}

// El job de construcción arranca el bundle y comprueba salud y fail-closed.
assert.ok(configuracion.includes('/api/health'), 'el job no comprueba la salud');
assert.ok(configuracion.includes('/api/pos'), 'el job no comprueba /api/pos');
assert.ok(configuracion.includes('"503"'), 'el job no exige que /api/pos sin token no abra');
assert.ok(configuracion.includes('Servicio no configurado'), 'el job no comprueba el motivo del 503');

// La publicación a Coolify queda apagada y su bloqueo escrito.
assert.ok(configuracion.includes("vars.COOLIFY_DESPLIEGUE == 'true'"), 'la publicación no está detrás de la bandera');
assert.ok(configuracion.includes('COOLIFY_DEPLOY_HOOK'), 'falta el gancho de Coolify');
assert.ok(texto.includes('hefesto-coolify'), 'el bloqueo no menciona la GitHub App sin registrar');
assert.ok(texto.includes('Deploy keys are disabled'), 'el bloqueo no menciona las deploy keys desactivadas');
assert.ok(texto.includes('10.77.0.1:8000'), 'el bloqueo no menciona que Coolify sólo escucha en la VPN');

console.log('PASS: workflow de despliegue con condición de repositorio, salud y publicación apagada.');
```

### Paso 2 — Registrar el rojo

```
$ bash $S/verificar.sh pos-mvp 5 --rojo 'node --experimental-strip-types tests/despliegue.test.mjs'
```
Salida esperada: `AssertionError [ERR_ASSERTION]: falta la condición del repositorio` y `exit=1`. El YAML actual todavía usa `startsWith`.

### Paso 3 — Reemplazar el workflow (verde)

Escribe `.github/workflows/desplegar.yml` con este contenido exacto (archivo completo). La sangría es de 2 espacios y no lleva tabuladores.

```yaml
name: desplegar

# Sólo la rama principal y sólo en el repositorio de la organización.
# Un PR no despliega.
on:
  push:
    branches: [main]

# El workflow sólo lee el repositorio y arranca el bundle. Publicar en Coolify
# necesita una credencial que hoy no existe (ver el job bloqueado más abajo).
permissions:
  contents: read

concurrency:
  group: desplegar-${{ github.ref }}
  cancel-in-progress: false

jobs:
  construir:
    name: Construir y verificar el bundle
    # Igualdad exacta: el espejo de CI (buguenocesar92/hefesto-pos-source-ci) y
    # cualquier otro repositorio de Hefesto-spa quedan fuera.
    if: github.repository == 'Hefesto-spa/hefesto-pos-source'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4
      - uses: pnpm/action-setup@b906affcce14559ad1aafd4ab0e942779e9f58b1 # v4
        with:
          version: 11.25.0
      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4
        with:
          # La versión sale de .nvmrc: el archivo es la única fuente.
          node-version-file: .nvmrc
          cache: 'pnpm'
      - name: Install
        run: pnpm install --frozen-lockfile
      - name: Build
        run: pnpm run build
      - name: Salud y fail-closed
        run: |
          set -euo pipefail
          node --import ./scripts/sites-env.mjs ./node_modules/wrangler/bin/wrangler.js dev \
            --config dist/server/wrangler.json --local --persist-to .wrangler/state \
            --ip 127.0.0.1 --port 8787 &
          SERVIDOR=$!
          trap 'kill $SERVIDOR 2>/dev/null || true' EXIT
          for _ in $(seq 1 60); do
            if curl -fsS http://127.0.0.1:8787/api/health > salud.json 2>/dev/null; then break; fi
            sleep 1
          done
          test -s salud.json
          cat salud.json
          grep -q '"ok":true' salud.json
          grep -q '"service":"hefesto-pos-source"' salud.json
          # Sin token, /api/pos NO abre: el middleware falla cerrado con 503.
          CODIGO="$(curl -s -o pos.json -w '%{http_code}' http://127.0.0.1:8787/api/pos)"
          echo "GET /api/pos sin token -> ${CODIGO}"
          test "${CODIGO}" = "503"
          grep -q 'Servicio no configurado' pos.json

  publicar-coolify:
    name: Publicar en Coolify (apagado)
    needs: construir
    # Apagado por bandera. Y si se enciende, sigue sin poder funcionar: los tres
    # bloqueos de abajo son de la organización, no de este workflow.
    if: ${{ vars.COOLIFY_DESPLIEGUE == 'true' && github.repository == 'Hefesto-spa/hefesto-pos-source' }}
    runs-on: ubuntu-latest
    steps:
      - name: Estado del bloqueo
        run: |
          echo "La publicación en Coolify está bloqueada por tres hechos de la organización:"
          echo "1. La GitHub App hefesto-coolify no terminó su registro: app_id, installation_id y client_id están vacíos."
          echo "2. La organización tiene desactivadas las deploy keys: GitHub responde 422 'Deploy keys are disabled for this repository'."
          echo "3. Coolify sólo escucha en la VPN (10.77.0.1:8000), a la que ningún runner de GitHub llega."
          echo "Este workflow no lo arregla: lo deja escrito."
      - name: Disparar el despliegue en Coolify
        env:
          HOOK: ${{ secrets.COOLIFY_DEPLOY_HOOK }}
        run: |
          set -euo pipefail
          if [ -z "${HOOK}" ]; then
            echo "Falta el secreto COOLIFY_DEPLOY_HOOK: hay que crearlo antes de encender COOLIFY_DESPLIEGUE." >&2
            exit 78
          fi
          curl -fsS -X POST "${HOOK}" -H 'Content-Type: application/json' -d '{"branch":"main"}'
```

### Paso 4 — Comprobación mecánica con `grep` (antes del test)

```
$ grep -c "github.repository == 'Hefesto-spa/hefesto-pos-source'" .github/workflows/desplegar.yml
2
$ grep -c "^    if: github.repository == 'Hefesto-spa/hefesto-pos-source'$" .github/workflows/desplegar.yml
1
$ grep -c "startsWith\|needs.construir.result\|se hereda\|hereda de" .github/workflows/desplegar.yml
0
$ grep -c "CONDICION = \"github.repository == 'Hefesto-spa/hefesto-pos-source'\"" tests/despliegue.test.mjs
1
```
Los tres primeros `grep` deben dar exactamente `2`, `1` y `0`; el último, `1`. El que da `0` sale con código 1, y eso es lo correcto. Si cualquier número es distinto, vuelve al paso 1 o al paso 3 y reescribe el archivo completo.

### Paso 5 — Verde y regresión

```
$ bash $S/verificar.sh pos-mvp 5 'node --experimental-strip-types tests/despliegue.test.mjs'
PASS: workflow de despliegue con condición de repositorio, salud y publicación apagada.
$ bash $S/verificar.sh pos-mvp 5 'pnpm test'
... (todos en verde) ...
PASS: 15 archivos de prueba.
$ bash $S/verificar.sh pos-mvp 5 'actionlint -no-color .github/workflows/ci.yml .github/workflows/desplegar.yml'
(sin salida, exit=0)
$ bash $S/verificar.sh pos-mvp 5 'git diff --stat HEAD -- tests/despliegue.test.mjs .github/workflows/desplegar.yml'
 .github/workflows/desplegar.yml | ...
 tests/despliegue.test.mjs       | ...
```
El último comando debe listar **solo** esos dos archivos.

### Paso 6 — Commit

```
$ git commit --only -m "fix(pos-source): exige la condición exacta del repositorio en los dos jobs de despliegue" -- tests/despliegue.test.mjs .github/workflows/desplegar.yml
```
El mensaje no lleva `Co-Authored-By` ni ninguna atribución a la IA.

**Criterios de aceptación** (sin cambios respecto del plan sellado)
1. `.github/workflows/desplegar.yml` existe, se dispara solo en `push` a `main` y su configuración no menciona `pull_request`.
2. Cada job lleva `if: github.repository == 'Hefesto-spa/hefesto-pos-source'`. En `publicar-coolify` va combinada con la bandera: `${{ vars.COOLIFY_DESPLIEGUE == 'true' && github.repository == 'Hefesto-spa/hefesto-pos-source' }}`. El string `buguenocesar92` no aparece fuera de los comentarios.
3. Hay `permissions: contents: read` a nivel de workflow y todas las acciones están fijadas por un SHA de 40 caracteres.
4. El job de construcción comprueba `/api/health` (200 con `ok:true`) y que `/api/pos` sin token responda 503.
5. El job de Coolify está detrás de `vars.COOLIFY_DESPLIEGUE == 'true'` y su texto nombra los tres bloqueos.
6. `pnpm test` termina en `PASS: 15 archivos de prueba.` y `actionlint` sale con código 0.

---

## Tarea 6: Tokens de marca, contraste medido y tamaño de objetivo — **CUMPLIDA (`8537782`), NO TOCAR**

**Archivos (no modificar):** `app/globals.css` y `tests/accesibilidad.test.mjs`.

**Verificación de regresión.** Es el verde final registrado en `verificacion.espejo:1307-1309`.
```
$ node --experimental-strip-types tests/accesibilidad.test.mjs
PASS: tokens de marca, contraste medido y tamaño de objetivo.
```

**Criterios de aceptación** (sin cambios)
1. `app/globals.css` declara los 44 tokens de `docs/marca-hefesto.json` y los 8 roles.
2. Los pares de texto dan ≥ 4,5:1 y los de foco y borde ≥ 3:1. Lo calcula la prueba.
3. No queda en el CSS ninguno de los valores vetados.
4. `.quantity button`, `.remove`, `.modal-close` y `.purchase-line button` miden como mínimo 24×24.

---

## Tarea 7: Foco, teclado y diálogos — **CUMPLIDA (`a858860`), NO TOCAR**

**Archivos (no modificar):** `lib/foco.ts`, `hooks/use-foco-modal.ts`, `app/page.tsx`, `components/operations.tsx` y `tests/foco.test.mjs`.

**Contrato vigente**, con los desvíos aceptados en la revisión 2:
- `elementosFocalizables(raiz: Element): HTMLElement[]`
- `tests/foco.test.mjs:33` es `assert.ok(!pagina.includes('<a className="brand"'), 'la marca sigue siendo un <a> sin href');`

**Verificación de regresión**
```
$ node --experimental-strip-types tests/foco.test.mjs
PASS: foco cíclico, diálogos con foco atrapado y controles de ratón eliminados.
$ pnpm run typecheck && pnpm run lint     # código 0 (las 7 advertencias son previas)
```

**Criterios de aceptación** (sin cambios)
1. `siguiente()` cicla en ambos sentidos y devuelve `-1` cuando no hay elementos.
2. Ambos diálogos declaran `tabIndex={-1}` y `ref={dialogoRef}`, y llaman a `useFocoModal`.
3. La trampa de foco intercepta los dos extremos.
4. La marca es un `<button type="button">` y no queda ningún `onClick` sobre `.overlay`.
5. Escape cierra el diálogo en ambas pantallas y respeta la guarda de operación en curso.

---

## Cambios al plan

1. **Tarea 5, test.** Se agregaron cuatro aserciones que hacen cumplir el criterio 2 ya sellado («cada job lleva…»):
   - no hay `startsWith(`;
   - el job `construir` lleva `if:` con la igualdad exacta;
   - `publicar-coolify` contiene la condición;
   - la condición aparece exactamente 2 veces.

   La aserción original `configuracion.includes("github.repository == 'Hefesto-spa/hefesto-pos-source'")` se conserva, ahora a través de la constante `CONDICION`.
   - **Motivo:** el test anterior no distinguía un job sin condición, y MiniMax pudo invertir el diseño dos veces sin que un test rojo se lo impidiera.
   - **Los criterios de aceptación no cambian.** Solo se agrega el criterio 6, que es la verificación que ya pedía el plan (15 archivos y `actionlint`) escrita como criterio.
2. **Tarea 5, instrucción.** Se pasa de ediciones por línea a reemplazar los dos archivos completos, con comprobación por `grep` y la prohibición explícita de tocar el test.
3. **Tareas 2 y 7.** El texto del plan se alinea con los desvíos que la revisión 2 aceptó: `socioeconomico`, `raiz: Element` y la aserción de `foco.test.mjs:33`. No hay que hacer ningún cambio de código.

## Fuera de alcance

1. **Cualquier archivo distinto de `tests/despliegue.test.mjs` y `.github/workflows/desplegar.yml`.** Las Tareas 1, 2, 3, 4, 6 y 7 están cumplidas; no se reabren ni se «mejoran».
2. **La autenticación del navegador.** `app/page.tsx` llama a `/api/pos` sin `Authorization` y `middleware.js:59-72` lo exige. Cómo llega el token al navegador es una decisión de seguridad de César. Queda informado, no arreglado.
3. **Publicar en Coolify.** Hay tres bloqueos de la organización: la GitHub App sin registrar, las deploy keys desactivadas y Coolify solo accesible por la VPN `10.77.0.1:8000`. El job queda apagado detrás de `vars.COOLIFY_DESPLIEGUE`.
4. **PHP 8.3 en la CI, adoptar los cinco paquetes PHP y migrar a Laravel/Filament.** Ya está decidido en `docs/ADOPCION-PAQUETES.md`.
5. **Modo oscuro, E2E con navegador, y normalizar el agregado JSON en tablas de D1.** Son deuda anotada; la última ya figura en `docs/LIMITES.md`.
6. **Pasar el `.bats` por shellcheck, y el mínimo de caracteres en el buscador.**
7. **Los olores BAJOS de `universal-pattern-detector`:** `Operations` con 6 parámetros y `useFocoModal` con 53 líneas. No bloquean y no se refactorizan aquí.
8. **Push, PR y merge.** Esta planificación no autoriza publicar.

PLAN_LISTO
