Tengo lo necesario. Resumen de lo verificado antes del plan:

- No hay shell en esta sesión (ni en subagentes), así que **no pude ejecutar `git fetch`** ni leer el contenido del hotfix: el worktree `vp-hotfix-formulario-20261030` está fuera del directorio permitido. Reconstruí el estado desde `.git/logs` y `.git/refs` (texto plano) y comparé la versión base del formulario (worktree `sacar-rescate`, 5ef90f7 = base de `app/` en 9dfddc5) con la actual.
- La rama solo difiere de la base en el formulario en **un hunk** (extracción del JWT, commit 5a8045f). El hotfix tocó esa misma zona (8f232ad "token de App Check como cadena"). El plan hace que el implementador capture el lado del hotfix con git y resuelva con reglas cerradas.

---

# Plan: integrar origin/develop en bugfix/minimax-cve-2026-10-27

## Diagnóstico

**Estado git (leído de `.git/`, sin fetch):**

- `HEAD` = `dfc12d3` (`.git/logs/HEAD:86`). La rama nace de `feature/minimax-hardening-deploy` (`73d5415`) más el merge `c1b9dcb` de `feature/claude-sacar-rescate` (`5ef90f7`, creada desde `origin/main` = `9dfddc5`, `.git/logs/refs/heads/feature/claude-sacar-rescate:1`).
- `origin/develop` y `origin/main` locales = `160e15b` (`.git/logs/refs/remotes/origin/develop:1`, `.git/logs/refs/remotes/origin/main:7`, ambos del 2026-10-31). El `fetch` de la Tarea 1 confirma si siguen ahí.
- El hotfix (`.git/logs/refs/heads/hotfix/claude-formulario-appcheck-20261030`) son tres commits sobre `9dfddc5`: `8f232ad` "fix(appcheck): proveedor reCAPTCHA Enterprise perezoso y token de App Check como cadena", `887c980` "fix(inscripcion): avisos propios de verificación y límite, CSP con reCAPTCHA Enterprise y atribución visible", `2f55623` "test(inscripcion): cubre el render del aviso de error y el guard del token de App Check". Se espera que `git merge-base HEAD origin/develop` sea `9dfddc5` (o `5ef90f7` si main también integró sacar-rescate): en ambos casos la base de `app/` es la misma.
- `.git/config` del repo no fija `merge.ff` ni `merge.conflictstyle`; la rama tiene upstream `origin/feature/minimax-hardening-deploy`, no `develop` (no se cambia).

**Lado nuestro (rama) respecto a la base, en la zona del hotfix:**

- `app/src/components/FormularioInscripcion.jsx:312-324`: único cambio del archivo respecto a la base (5a8045f). Base (worktree `sacar-rescate`, líneas 312-320):
  ```js
  let token = null;
  if (appCheck) {
    try {
      token = await getToken(appCheck, false);
    } catch {
      token = null;
    }
  }
  ```
  Rama (líneas 312-324): la llamada queda en `const resultado = await getToken(appCheck, false);` seguida de
  ```js
        // getToken devuelve un AppCheckTokenResult; la cabecera necesita sólo el JWT.
        token = typeof resultado?.token === "string" && resultado.token.trim()
          ? resultado.token
          : null;
  ```
  El resto del archivo (cabecera, pantallas, campos, honeypot) es idéntico a la base, línea por línea.
- `app/src/lib/apiFerias.js:59-78`: la rama agregó la guarda `typeof appCheckToken !== "string" || !appCheckToken.trim()` que devuelve `{status: 0, cuerpo: {codigo: "appcheck", mensaje: "Formulario no disponible: falta configuración de seguridad."}}`. En la base (`.worktrees/sacar-rescate/app/src/lib/apiFerias.js:63-67`) no existía.
- `app/src/lib/firebase.js`: idéntico a la base (líneas 72-88 = base 68-84). Los cambios del hotfix en este archivo se fusionan solos.
- Tests nuestros que fijan el contrato: `app/tests/unit/formularioInscripcionAppCheck.test.js:86-130` (JWT como cadena en la cabecera; sin token no hay `fetch` ni `setDoc` y se muestra el aviso), `app/tests/unit/apiFerias.test.js:84-103` (token inválido rechazado). `app/tests/unit/appCheck.test.js` es igual a la base.
- `app/tests/unit/cabecerasCsp.test.js:58-65` afirma que la CSP de `/inscripcion/**` **no contiene `'none'`**. Si el hotfix ("CSP con reCAPTCHA Enterprise") agregó `object-src 'none'` a ese bloque, esa aserción falla por un motivo ajeno a `frame-ancestors`. Se corrige midiendo la directiva exacta (Tarea 2, regla C3).
- `app/firebase.json`: la rama agregó CSP a los 9 bloques con `X-Frame-Options` (líneas 150-266). El bloque `/inscripcion/**` (105-128) es el que toca el hotfix; no son hunks adyacentes (`"**"` en 129-149 queda en medio), así que no debería haber conflicto textual.

**CI:**

- `.github/workflows/ci-cd.yml:5-8`: `pull_request.branches: [main]`, `push.branches: [main]`. Un PR hacia `develop` hoy no corre CI.
- `.github/workflows/ci-cd.yml:266-269`: condición del deploy `workflow_dispatch && github.ref == 'refs/heads/main' && vars.DEPLOY_FIREBASE == 'true'`. No se toca.
- `app/tests/unit/ci.test.js:12-38` prueba el workflow por texto; no cubre los disparadores. `docs/ci-y-despliegue.md:17` documenta solo PR hacia `main`.

**Verificación disponible (`app/package.json:11-13`):** `test:unit`, `test:reglas` (emulador de `firebase.test.json`, puerto 8380, `app/firebase.test.json:8`), `build` (con `PUBLIC_USAR_EMULADORES=true`). No existe script `lint` ni eslint en `devDependencies`; el chequeo estático del repo es `npx --no-install tsc --noEmit` (`docs/hardening-2026-10-27.md:448`). El emulador de desarrollo usa 8181 (`app/firebase.json:296`): nunca se usa. Los tests de reglas leen el puerto de `FIRESTORE_EMULATOR_HOST` (`app/tests/helpers/cierre.js:29`, `app/tests/reglas/inscripciones.rules.test.js:14`).

**Registro:** `.superpowers/` está ignorado (`.gitignore:36`) y es donde las rondas anteriores dejaron su `verificacion.txt`. Este trabajo escribe en `.superpowers/minimax/integrar-develop-2026-10-31/verificacion.txt` (en adelante `$V`). No hay archivo de crítica previa para esta tarea (la carpeta de estado solo tiene `archivos.txt` y `error.tmp` vacío).

---

## Tarea 1: Fetch, estado y ensayo del merge sin tocar el árbol

**Archivos:** crear `.superpowers/minimax/integrar-develop-2026-10-31/verificacion.txt` (`$V`). No se modifica ningún archivo versionado.

**Qué hacer** (todo desde `/home/cesar/Dev/muni/venta-puestos`; cada comando se anexa a `$V` con `>> "$V" 2>&1` y una cabecera `=== <nombre> $(date -Is) ===`):

```bash
mkdir -p .superpowers/minimax/integrar-develop-2026-10-31
V="$PWD/.superpowers/minimax/integrar-develop-2026-10-31/verificacion.txt"
git status --short --branch            # debe ser "## bugfix/minimax-cve-2026-10-27..." y solo "?? .worktrees/"
git fetch origin ; echo "exit_fetch=$?"
git rev-parse HEAD origin/develop origin/main
BASE_MERGE=$(git merge-base HEAD origin/develop); echo "BASE_MERGE=$BASE_MERGE"
git log --oneline "$BASE_MERGE..origin/develop"              # lo que trae develop
git diff --name-status "$BASE_MERGE" origin/develop          # archivos que trae develop
git diff --stat "$BASE_MERGE" origin/develop -- app/firestore.rules app/tests/reglas app/package.json app/package-lock.json
git merge-tree --write-tree --name-only HEAD origin/develop; echo "exit_merge_tree=$?"
```

Guardar las tres versiones del formulario para la Tarea 2 (índice del ensayo no sirve; se usan los commits):

```bash
D=.superpowers/minimax/integrar-develop-2026-10-31
git show "$BASE_MERGE:app/src/components/FormularioInscripcion.jsx" > "$D/formulario.base.jsx"
git show "HEAD:app/src/components/FormularioInscripcion.jsx"        > "$D/formulario.rama.jsx"
git show "origin/develop:app/src/components/FormularioInscripcion.jsx" > "$D/formulario.develop.jsx"
git diff --no-index "$D/formulario.base.jsx" "$D/formulario.develop.jsx" > "$D/hotfix.formulario.diff"; true
git diff --no-index "$D/formulario.base.jsx" "$D/formulario.rama.jsx"    > "$D/rama.formulario.diff"; true
git diff "$BASE_MERGE" origin/develop -- app/src/lib/firebase.js app/src/lib/apiFerias.js app/firebase.json app/tests > "$D/hotfix.resto.diff"
```

**Comprobaciones (anotar cada una en `$V`):**

1. `exit_fetch=0` y `git status` sin cambios versionados pendientes. Si hay cambios pendientes: detenerse y reportar (no hacer `stash`).
2. `git rev-parse origin/develop` igual a `origin/main` o un descendiente que contiene `2f55623` (`git merge-base --is-ancestor 2f55623 origin/develop; echo $?` → `0`). Si da `1`, detenerse y reportar: la premisa del objetivo no se cumple.
3. `rama.formulario.diff` tiene exactamente un hunk y sus únicas líneas `-`/`+` son las del Diagnóstico (base 312-320 → rama 312-324). Si hay más hunks, anotar cuáles y seguir (la Tarea 2 los trata con la regla general R0).
4. `git merge-tree` lista solo `app/src/components/FormularioInscripcion.jsx` como conflicto (la salida de `--write-tree` con conflicto es: hash del árbol, línea en blanco, lista de archivos en conflicto, mensajes). Si lista otros archivos, aplicar la tabla de contingencias de la Tarea 2 (regla R0). Si `merge-tree` no soporta `--write-tree` (git < 2.38), anotar el error y pasar a la Tarea 2: el merge real revela los conflictos.
5. El `--stat` sobre reglas, tests de reglas y lockfile se espera **vacío**. Si `app/package-lock.json` o `app/package.json` aparecen en `--name-status`, anotarlo: después del merge hay que correr `npm ci`.

**Test:** no hay código nuevo; la prueba es el contenido de `$V` con las cinco comprobaciones y sus salidas literales.

**Verificación:** `grep -c '^=== ' "$V"` → al menos `10` (una cabecera por comando). `git status --porcelain` → solo `?? .worktrees/`.

**Aceptación:** existen los cinco archivos de `$D` (`formulario.base.jsx`, `formulario.rama.jsx`, `formulario.develop.jsx`, `hotfix.formulario.diff`, `rama.formulario.diff`, `hotfix.resto.diff`); `$V` contiene `BASE_MERGE=<sha>` y la lista de conflictos del ensayo; el árbol versionado sigue limpio.

---

## Tarea 2: Merge de origin/develop conservando las dos intenciones en el formulario

**Archivos:** `app/src/components/FormularioInscripcion.jsx` (resolución del conflicto). Condicionalmente (solo si la regla lo dispara): `app/tests/unit/formularioInscripcionAppCheck.test.js` (C1, C2), `app/tests/unit/cabecerasCsp.test.js` (C3), un test del hotfix renombrado (C4), `app/src/lib/apiFerias.js` (C5). Nada más.

**Comando del merge** (merge commit, nunca rebase; sin commit automático para poder probar antes):

```bash
git -c merge.conflictstyle=diff3 merge --no-ff --no-commit origin/develop; echo "exit_merge=$?"
git diff --name-only --diff-filter=U        # lista de archivos en conflicto
```

`exit_merge=1` con `app/src/components/FormularioInscripcion.jsx` en la lista es lo esperado. Si `exit_merge=0` (sin conflictos, inesperado): no resolver nada, saltar a "Verificación" de esta tarea.

**Regla R0 (contingencias, se aplica a la lista de `--diff-filter=U`):**

| Archivo en conflicto | Acción |
|---|---|
| `app/src/components/FormularioInscripcion.jsx` | Reglas R1 a R3 de abajo. |
| `app/src/lib/apiFerias.js` | Regla C5. |
| Cualquier test en `app/tests/unit/` con conflicto **add/add** (mismo nombre creado por los dos lados) | Regla C4. |
| `app/firebase.json`, `app/firestore.rules`, `app/package.json`, `app/package-lock.json`, `.github/workflows/ci-cd.yml` o cualquier otro archivo | `git merge --abort`, anotar en `$V` la lista completa de `--diff-filter=U` y el `git diff` de cada uno, y **detenerse y reportar**. No se resuelven a mano. |

**R1. Intención del hotfix = lado `origin/develop`.** Partir del lado "theirs": `git checkout --theirs -- app/src/components/FormularioInscripcion.jsx` no sirve (pierde lo nuestro); en su lugar, abrir el archivo con los marcadores `<<<<<<< HEAD` / `||||||| base` / `=======` / `>>>>>>> origin/develop` y resolver **cada bloque de conflicto** así: el contenido resultante es el bloque de `origin/develop` (entre `=======` y `>>>>>>>`), al que se le aplica R2 si el bloque contiene la obtención del token. Fuera de los marcadores no se toca nada.

**R2. Intención de la rama = el token llega a `enviarInscripcion` como cadena JWT no vacía o no se envía.** Dentro del bloque que obtiene el token, localizar la línea del hotfix que obtiene el resultado de App Check. Hay dos formas posibles; se usa la que corresponda:

- **Forma A** (el hotfix sigue llamando `getToken(<instancia>, false)` desde el componente): la línea de llamada queda como la escribió el hotfix pero asignando a `resultado` (`const resultado = await getToken(<lo que ponga el hotfix>, false);`). Inmediatamente después, y reemplazando cualquier línea del hotfix que convierta `resultado` en `token`, van exactamente estas cuatro líneas de la rama:
  ```js
        // getToken devuelve un AppCheckTokenResult; la cabecera necesita sólo el JWT.
        token = typeof resultado?.token === "string" && resultado.token.trim()
          ? resultado.token
          : null;
  ```
  Las líneas del hotfix reemplazadas (si las hay) se copian en `$V` bajo `LINEAS DEL HOTFIX SUSTITUIDAS` con la justificación: "sustituida por la comprobación estricta de la rama (`typeof` + `trim`), que la cubre `formularioInscripcionAppCheck.test.js` casos `%j`". Si el hotfix ya trae una comprobación idéntica o equivalente con `typeof ... === "string"`, se conserva la del hotfix y se anota "equivalente, se conserva el texto del hotfix".
- **Forma B** (el hotfix obtiene el token con un helper nuevo, por ejemplo algo exportado desde `../lib/firebase.js`, que devuelve cadena, objeto o `null`): se conserva la llamada del hotfix asignada a `resultado` y debajo va este bloque, que normaliza las dos formas:
  ```js
        // El token va a la cabecera como cadena JWT; cualquier otra forma cuenta como ausencia de token.
        token = typeof resultado?.token === "string" && resultado.token.trim()
          ? resultado.token
          : typeof resultado === "string" && resultado.trim()
            ? resultado
            : null;
  ```
  Anotar en `$V` "Forma B: helper `<nombre>`".

En las dos formas, el `catch` deja `token = null` y, después del bloque, el flujo de `!token` (emuladores / aviso) es el del hotfix sin cambios.

**R3. Nada del hotfix se pierde sin justificación.** Después de resolver, antes de `git add`, correr el comprobador de líneas (escribirlo en `$D/comprobar-lineas.sh`):

```bash
#!/usr/bin/env bash
# Comprueba que toda línea agregada por un lado (diff base→lado) está en el archivo fusionado.
# Uso: comprobar-lineas.sh <diff> <archivo-fusionado>
set -u
faltan=0
grep '^+' "$1" | grep -v '^+++' | sed 's/^+//' | while IFS= read -r linea; do
  [ -z "${linea// }" ] && continue
  if ! grep -qxF -- "$linea" "$2"; then
    echo "FALTA: $linea"
    faltan=1
  fi
done
echo "fin"
```

```bash
bash "$D/comprobar-lineas.sh" "$D/hotfix.formulario.diff" app/src/components/FormularioInscripcion.jsx
bash "$D/comprobar-lineas.sh" "$D/rama.formulario.diff"   app/src/components/FormularioInscripcion.jsx
```

Salida esperada de cada uno: solo `fin`. Toda línea `FALTA:` del hotfix debe estar listada en `$V` bajo `LINEAS DEL HOTFIX SUSTITUIDAS` con su justificación (R2); una línea `FALTA:` del hotfix sin justificación es un fallo de la tarea. Una línea `FALTA:` de la rama solo se admite en la Forma B (las cuatro líneas de la rama se reemplazan por el bloque B) y se anota.

**C1 (condicional). Mensaje del aviso sin token.** Si en `hotfix.formulario.diff` cambia la cadena `"Formulario no disponible: falta configuración de seguridad."` del bloque `if (!token)`, en `app/tests/unit/formularioInscripcionAppCheck.test.js` se reemplaza ese literal en las líneas 114 y 127 por el literal exacto del hotfix. No se toca `app/src/lib/apiFerias.js` (su mensaje es de otra ruta: token inválido llegado al cliente). Anotar en `$V`.

**C2 (condicional). Forma del módulo `../lib/firebase.js`.** Si el formulario fusionado importa de `../lib/firebase.js` algo distinto de `appCheck` y `db` (ver `hotfix.formulario.diff`, línea `import { ... } from "../lib/firebase.js"`), el `vi.mock("../../src/lib/firebase.js", ...)` de `formularioInscripcionAppCheck.test.js:26` debe exportar exactamente esos nombres: si es una función que devuelve la instancia, `vi.fn().mockResolvedValue(mocks.appCheck)` (o `mockReturnValue` si el componente no la `await`ea); si es una función que devuelve el token, `mocks.getToken` pasa a ser esa función y los `mockResolvedValue({ token: jwt })` se mantienen tal cual (el bloque B acepta objeto o cadena). La aserción `expect(mocks.getToken).toHaveBeenCalledWith(mocks.appCheck, false)` de la línea 93 se cambia por `expect(mocks.getToken).toHaveBeenCalledTimes(1)` solo en la Forma B. Ninguna otra aserción cambia. Anotar en `$V`.

**C3 (condicional). CSP de `/inscripcion/**`.** Si tras el merge `npm run test:unit` falla en `cabecerasCsp.test.js` "el formulario embebido conserva frame-ancestors...", reemplazar las líneas 58-65 por:

```js
  it("el formulario embebido conserva frame-ancestors de la municipalidad y no queda en 'none'", () => {
    for (const r of ["/inscripcion/abc123", "/inscripcion/"]) {
      const d = directivas(cabecerasDe(r).get("Content-Security-Policy"));
      expect(d["frame-ancestors"]).toEqual([
        "'self'", "https://www.municipalidadgraneros.cl", "https://municipalidadgraneros.cl",
      ]);
      expect(cabecerasDe(r).has("X-Frame-Options")).toBe(false);
    }
  });
```

Es más estricto que antes (fija la lista exacta de orígenes) y deja de fallar por un `object-src 'none'` legítimo. Si el test no falla, no se toca.

**C4 (condicional). Test add/add.** Si un archivo de `app/tests/unit/` aparece en `--diff-filter=U` como add/add: `git show ":2:<ruta>" > <ruta>` (queda el nuestro) y `git show ":3:<ruta>" > <ruta con sufijo Develop antes de .test.js>` (por ejemplo `formularioInscripcionAppCheckDevelop.test.js`), `git add` de los dos. Los dos deben pasar; no se edita ninguna aserción.

**C5 (condicional). `apiFerias.js` en conflicto.** Resolver con R1 (lado `origin/develop`) y conservar íntegra la guarda de la rama (`apiFerias.js:64-74`: `if (typeof appCheckToken !== "string" || !appCheckToken.trim()) return {...codigo: "appcheck"...}`) como primera sentencia de `enviarInscripcion`. Si el hotfix trae una guarda equivalente, se conserva la del hotfix y `apiFerias.test.js:84-103` debe seguir pasando sin cambios.

**Test que prueba la tarea (TDD, ya existe completo en la rama):** `app/tests/unit/formularioInscripcionAppCheck.test.js` (líneas 1-130 tal cual, salvo C1/C2) más los tests que trae el hotfix en `2f55623` (`git diff --name-status "$BASE_MERGE" origin/develop -- app/tests`). Orden:

1. **Rojo esperado antes de resolver:** con los marcadores de conflicto en el archivo, `cd app && npx vitest run tests/unit/formularioInscripcionAppCheck.test.js` falla por error de sintaxis. Anotar.
2. Resolver (R1, R2, R3, C1 a C5).
3. **Verde:** `cd app && npx vitest run tests/unit/formularioInscripcionAppCheck.test.js tests/unit/apiFerias.test.js tests/unit/appCheck.test.js tests/unit/cabeceras.test.js tests/unit/cabecerasCsp.test.js tests/unit/formularioInscripcionA11y.test.js` → `Test Files  6 passed (6)`, `0 failed`. Luego los tests del hotfix: `npx vitest run <cada archivo nuevo o modificado por el hotfix en app/tests/unit>` → todos `passed`.

**Commit del merge** (es un merge en curso: `--only` no aplica, git lo rechaza):

```bash
git add app/src/components/FormularioInscripcion.jsx   # y solo los archivos tocados por C1..C5
git status --short                                       # ningún "UU"; ningún archivo fuera de la lista de R0/C*
git commit -m "merge: integra origin/develop (hotfix del formulario público y App Check) en bugfix/minimax-cve-2026-10-27

El token de App Check sigue viajando a la API solo como cadena JWT no vacía
(comprobación de la rama) y se conservan los avisos, el proveedor perezoso y la
CSP del hotfix 887c980/2f55623."
```

Si `$V` registró `app/package-lock.json` o `app/package.json` entre los archivos que trae develop: `cd app && npm ci` antes de los tests.

**Verificación:**

```bash
git rev-list --parents -n1 HEAD                 # tres hashes: el merge tiene dos padres
git diff origin/develop HEAD -- app/src/components/FormularioInscripcion.jsx
```

Salida esperada del `diff`: ningún bloque `-` salvo las líneas del hotfix sustituidas en R2 (anotadas en `$V`), y como `+` únicamente las líneas de la rama (Forma A: las cuatro líneas; Forma B: el bloque B). Copiar el diff completo a `$V`.

**Aceptación:** merge commit con dos padres y mensaje en español; `comprobar-lineas.sh` sin `FALTA:` no justificados; los seis tests nuestros y todos los del hotfix en verde; `git diff origin/develop HEAD -- app/src/components/FormularioInscripcion.jsx` solo agrega la comprobación del JWT; `$V` tiene la sección `LINEAS DEL HOTFIX SUSTITUIDAS` (vacía o con justificación por línea) y las notas C1 a C5 aplicadas o "no aplica".

---

## Tarea 3: Los PR hacia develop corren CI

**Archivos:** `.github/workflows/ci-cd.yml` (líneas 5-6), `app/tests/unit/ci.test.js` (agregar un `it`), `docs/ci-y-despliegue.md` (línea 17).

**Test primero** (agregar dentro de `describe("workflow ci-cd.yml", ...)` de `app/tests/unit/ci.test.js`, después del `it` "solo se cancelan corridas de PR..." de la línea 35-37):

```js
  it("los pull request hacia main y hacia develop corren el pipeline; el push y el deploy siguen solo en main", () => {
    const disparadores = workflow.slice(workflow.indexOf("\non:\n"), workflow.indexOf("\npermissions:"));
    expect(disparadores).toMatch(/^  pull_request:\n(?:\s+#.*\n)*    branches: \[main, develop\]$/m);
    expect(disparadores).toMatch(/^  push:\n(?:\s+#.*\n)*    branches: \[main\]$/m);
    expect(disparadores).not.toContain("develop]\n  push");
    expect(workflow).toContain("&& github.ref == 'refs/heads/main'");
    expect(workflow).toContain("github.event_name == 'workflow_dispatch'");
  });
```

**Rojo:** `cd app && npx vitest run tests/unit/ci.test.js` → `1 failed` con `AssertionError: expected '...' to match /^  pull_request:\n(?:\s+#.*\n)*    branches: \[main, develop\]$/m`.

**Cambio en `.github/workflows/ci-cd.yml`** (reemplazar exactamente las líneas 5-6):

```yaml
  pull_request:
    # main recibe los hotfix; develop, la integración. Los dos corren la misma
    # cadena sin secrets (ver el job build). El push y el deploy siguen atados a main.
    branches: [main, develop]
```

Las líneas 7-8 (`push: branches: [main]`) y 266-269 (condición del deploy) no se tocan.

**Cambio en `docs/ci-y-despliegue.md:17`:** reemplazar la celda `| \`pull_request\` hacia \`main\` |` por `| \`pull_request\` hacia \`main\` o \`develop\` |`. Nada más del documento.

**Verde:** `cd app && npx vitest run tests/unit/ci.test.js tests/unit/ciAislamiento.test.js` → `Test Files  2 passed (2)`, `0 failed`.

**Commit:**

```bash
git commit --only .github/workflows/ci-cd.yml app/tests/unit/ci.test.js docs/ci-y-despliegue.md \
  -m "ci: los pull request hacia develop también corren el pipeline

El push a main y la condición del deploy (workflow_dispatch desde refs/heads/main)
no cambian."
```

**Aceptación:** `git show --stat HEAD` lista exactamente esos tres archivos; `grep -n "branches:" .github/workflows/ci-cd.yml` muestra `[main, develop]` para `pull_request` y `[main]` para `push`; `grep -c "github.ref == 'refs/heads/main'" .github/workflows/ci-cd.yml` → `1`.

---

## Tarea 4: Verificación completa y diff de revisión

**Archivos:** solo `$V` (ninguno versionado). Si se necesita el puerto alternativo: crear y luego **borrar** `app/firebase.test.8396.json` (no versionar).

**Comandos** (desde `app/`, cada salida completa a `$V` con cabecera y `echo "exit_<nombre>=$?"`):

1. `npm run test:unit` → `Test Files  N passed (N)`, `Tests  M passed (M)`, sin la palabra `failed`. `M` debe ser al menos 374 (último conteo de la rama en `.superpowers/minimax/mensaje-rechazo-2026-10-30/verificacion.txt:11`) más 1 (Tarea 3) más los tests que agrega el hotfix. Anotar `M`.
2. `npx --no-install tsc --noEmit` → sin salida, `exit_tsc=0`.
3. `npm run build` → termina en `Complete!`; `test -f dist/index.html && test -f dist/inscripcion/index.html; echo $?` → `0`.
4. Tests de reglas. Primero el puerto: `ss -ltn | grep -E ':(8380|8181)\b' || echo libre`.
   - Si `8380` está libre: `npm run test:reglas`.
   - Si `8380` está ocupado: `sed 's/"port": 8380/"port": 8396/' firebase.test.json > firebase.test.8396.json` y `npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.8396.json --only firestore --project demo-venta-puestos "vitest run tests/reglas --no-file-parallelism"`; si 8396 también está ocupado, 8397 y luego 8398. Nunca 8181. Al terminar: `rm -f firebase.test.8396.json` (o el que se haya creado).
   - Esperado: todos los archivos de `tests/reglas` `passed`, `0 failed`, `exit_reglas=0`. El conteo debe coincidir con el de antes del merge si la Tarea 1 confirmó que develop no toca reglas ni `tests/reglas`.
5. `rm -rf dist .astro` (el build local no se versiona ni se deja; `node_modules` se queda).

**Diff de revisión** (desde la raíz, a `$V`):

```bash
BASE_MERGE=<el sha anotado en la Tarea 1>
git log --oneline --graph -6
git diff --stat "$BASE_MERGE" HEAD
git diff --stat origin/develop HEAD
git diff origin/develop HEAD -- app/src/components/FormularioInscripcion.jsx .github/workflows/ci-cd.yml app/tests/unit/ci.test.js docs/ci-y-despliegue.md
git diff HEAD^1 HEAD~1 -- app/src/components/FormularioInscripcion.jsx   # lo que el merge trajo del hotfix a la rama
git status --porcelain
```

**Aceptación:**

- `exit_unit=0`, `exit_tsc=0`, `exit_build=0`, `exit_reglas=0`, todos con la salida literal en `$V`.
- `git diff origin/develop HEAD -- app/src/components/FormularioInscripcion.jsx` solo agrega la comprobación del JWT (Tarea 2) y no quita líneas del hotfix fuera de las justificadas.
- `git diff --stat origin/develop HEAD` no incluye `app/firebase.test.*.json` nuevos ni `dist/`.
- `git status --porcelain` → solo `?? .worktrees/`.
- `git log` muestra, en orden: el commit de la Tarea 3 encima del merge commit con dos padres (`dfc12d3` y `origin/develop`).
- No se hizo `push`, no se abrió PR, no se cambió el upstream de la rama.

---

## Fuera de alcance

- `git rebase`, `git commit --amend`, `git push`, abrir PR, cambiar el upstream o renombrar la rama.
- Modificar cualquier línea del hotfix fuera del bloque de obtención del token (R2); reescribir avisos, CSP de `/inscripcion/**`, proveedor de App Check o "atribución visible" del hotfix.
- Tocar `push.branches`, la condición `if` del job `deploy`, runners, `permissions`, `concurrency` o cualquier otro job de `ci-cd.yml`.
- Editar `app/firestore.rules`, `app/tests/reglas/**`, `app/package.json`, `app/package-lock.json`, `app/firebase.json` (si entran en conflicto: `merge --abort` y reportar, regla R0).
- Agregar eslint, scripts `lint`, dependencias o overrides.
- Resolver conflictos "a ojo" eligiendo un lado completo (`checkout --ours/--theirs`).
- Tocar `.worktrees/`, `.superpowers/` de otras rondas, `docs/hardening-2026-10-27.md` ni el resto de `docs/ci-y-despliegue.md`.
- Usar el emulador de desarrollo (8181) o `make emuladores`.
- Dejar en el árbol `app/firebase.test.839x.json`, `dist/` o `.astro/`.

PLAN_LISTO
