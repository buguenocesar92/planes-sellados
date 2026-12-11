# Plan: endurecer el build, el CI y el deploy de venta-puestos (D1–D7)

## Diagnóstico

Todo lo de esta sección lo leí en el checkout `/home/cesar/Dev/muni/venta-puestos`, rama `feature/actualizacion-8-diciembre` (HEAD `b975768`, que es la cabeza de la PR #4). No leí `app/.env.example` porque los permisos lo bloquean, y no hace falta.

- **D1 (el formulario no registra a nadie):**
  - `app/src/lib/firebase.js:77-84`: `appCheck` queda en `null` si no hay `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`.
  - `app/src/components/FormularioInscripcion.jsx:308-316` pide el token solo si `appCheck` existe, y `:346-351` corta con "Formulario no disponible: falta configuración de seguridad.".
  - `app/src/lib/apiFerias.js:31-40`: sin `PUBLIC_API_FERIAS_URL` el cliente no llama a nadie. El literal `/api/v1/inscripciones/` sale de `apiFerias.js:64`, así que si el bundle desplegado no lo trae, ese build no incluía este código.
  - La guarda de build (`app/astro.config.mjs:45-52`) solo exige las 6 variables `PUBLIC_FIREBASE_*`. Por eso deja compilar producción sin URL de la API y sin site key.
  - En esta rama el paso "Compilar producción" (`.github/workflows/ci-cd.yml:64-74`) sí recibe `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` (de un secreto que no existe) y `PUBLIC_API_FERIAS_URL` (de `vars`). El run de producción usó el workflow y el código de `main`; la Tarea 0 lo comprueba sin modificar nada.
- **D2 (el deploy no aplica las reglas):** `ci-cd.yml:78-80` corre `deploy --only hosting`, y `firebase-tools` va sin versión fija (`npx --yes firebase-tools`). `app/firebase.json:154-157` ya declara `"firestore": {"rules": "firestore.rules", ...}`, así que basta con agregar `firestore:rules` al `--only`.
- **D3 (main sin protección y con deploy automático):** el job `deploy` (`ci-cd.yml:42-46`) no tiene `environment:` y corre en cada push a main si `vars.DEPLOY_FIREBASE == 'true'`. Además `concurrency.cancel-in-progress: true` (`ci-cd.yml:13-15`) puede cancelar un deploy a medias si llega otro push.
- **D4 (CI verde no significa tests pasados):**
  - `ci-cd.yml:18-40` hace `npm ci`, `astro build` y `test -f`, y compila con `PUBLIC_USAR_EMULADORES: "true"` (`:24-25`).
  - `app/package.json:6-11` no tiene script `test`, y `devDependencies` (`:26-29`) no tiene vitest. No hay `vitest.config.*` ni `firebase.test.json`, y `app/node_modules` no tiene vitest.
  - Los tests de `app/tests/unit/*` (22 archivos) importan `vitest` y renderizan JSX con `react-dom/server` en entorno node, sin DOM (ver `gestionPuestosRender.test.js:8-15`).
  - Los 4 de `app/tests/reglas/*` usan `@firebase/rules-unit-testing` contra el emulador de Firestore en `127.0.0.1:8181`, cada uno con un projectId distinto: `demo-venta-puestos`, `-insc`, `-per`, `-res`. Por ejemplo `firestore.rules.test.js:30-33` e `inscripciones.rules.test.js:27-30`.
  - `app/firebase.json:175` tiene `"singleProjectMode": true`, incompatible con 4 projectIds. Por eso hace falta un `firebase.test.json` aparte.
  - `seed/package.json:13,22` ya usa `vitest run` con `vitest@5.0.5`. `app/node_modules/vite` es 6.4.4, que es el que usa Astro.
- **D5 (la guarda no hace lo que promete):** `firebase.js:14-16` dice que la guarda "prohíbe el projectId venta-puestos", pero `astro.config.mjs:45-52` no mira el projectId. `app/.firebaserc:3` = `venta-puestos-rescate`. El escape que ya existe es `RESCATE_CONFIG_ORIGINAL=1` (`astro.config.mjs:52`). El README (`README.md:44-47`) repite la promesa.
- **D6:** se comprueba con la API en la Tarea 9.
- **D7:**
  - `.gitignore` no ignora `.vscode/`.
  - Hay archivos sin trackear: `.superpowers/` y `.vscode/`.
  - Hay refs `origin-prs/*` y worktrees: se tratan en la Tarea 6.
- **Hallazgo extra (no se toca):** `app/firebase.json:26-29` reescribe `/inscritos/**` hacia `/inscritos/index.html`, pero no existe `app/src/pages/inscritos.astro`. Esa ruta da 404. Va al informe.

**Reglas generales para quien implementa:**
- Todo `gh` lleva `--repo muni-graneros/venta-puestos` o la ruta `repos/muni-graneros/venta-puestos/...`.
- Nunca operes sobre repos de `buguenocesar92`.
- Nunca imprimas valores de secretos ni de variables `PUBLIC_*` reales.
- No modifiques ningún archivo que diga "no modificar sin el arquitecto".
- No toques `rescate/`.

---

## Tarea 0: Preparar la rama y registrar el estado de main (solo lectura)

**Archivos:** ninguno.

**Comandos (en orden; si alguno no da lo esperado, DETENTE y repórtalo):**
```bash
cd /home/cesar/Dev/muni/venta-puestos
git rev-parse --abbrev-ref HEAD            # esperado: feature/actualizacion-8-diciembre
git status --porcelain                     # esperado exactamente: "?? .superpowers/" y "?? .vscode/"
git remote get-url origin                  # debe contener muni-graneros/venta-puestos
git fetch origin
test "$(git rev-parse HEAD)" = "$(git rev-parse origin/feature/actualizacion-8-diciembre)" && echo SINCRONIZADA
git switch -c fix/hardening-deploy
# Evidencia para el informe (no cambia nada):
git rev-parse --short origin/main
git show origin/main:.github/workflows/ci-cd.yml | grep -nE 'PUBLIC_API_FERIAS_URL|PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY' || echo "main NO pasa esas variables al build"
git cat-file -e origin/main:app/src/lib/apiFerias.js && echo "apiFerias.js existe en main" || echo "apiFerias.js NO existe en main"
```

**Aceptación:**
- Estás en `fix/hardening-deploy`, que parte de `b975768`.
- Las tres líneas de evidencia quedan copiadas tal cual para el informe (Tarea 10).

---

## Tarea 1: Hacer ejecutables los tests de `app/tests/` (vitest + emulador de reglas)

**Archivos:**
- Modificar `app/package.json` y `app/package-lock.json` (este último vía npm).
- Crear `app/vitest.config.mjs`.
- Crear `app/firebase.test.json`.

**Test rojo (antes de cambiar nada):**
```bash
cd app && npm test
```
Esperado: `npm error Missing script: "test"`.

**Paso 1: instalar dependencias.**
```bash
cd app
npm view @firebase/rules-unit-testing@5 peerDependencies --json   # debe incluir "firebase" con un rango que admita 12.5.0 (p. ej. "^12.0.0"); si no, DETENTE
npm install --save-dev --save-exact vitest@5.0.5 @firebase/rules-unit-testing@5
```
- Después, `package.json` debe quedar con versiones exactas (sin `^`) en `devDependencies`.
- Si `rules-unit-testing` quedó con `^`, edítalo a la versión exacta instalada: `node -p "require('./node_modules/@firebase/rules-unit-testing/package.json').version"`.

**Invariantes (no deben cambiar; la fidelidad del build depende de ellas):**
```bash
node -p "require('./node_modules/vite/package.json').version"     # 6.4.4
node -p "require('./node_modules/rollup/package.json').version"   # 4.52.5
node -p "require('./node_modules/astro/package.json').version"    # 5.15.3
node -p "require('./node_modules/firebase/package.json').version" # 12.5.0
```

**Plan B (solo si `npm install` da ERESOLVE o cambia alguna invariante):**
```bash
git checkout package.json package-lock.json && npm ci
npm install --save-dev --save-exact vitest@3.2.4 @firebase/rules-unit-testing@5
```
Repite las invariantes. Si siguen fallando, DETENTE.

**Paso 2: scripts en `app/package.json`.** Agrégalos dentro de `"scripts"` y deja intactos los existentes:
```json
"test": "npm run test:unit && npm run test:reglas",
"test:unit": "vitest run tests/unit",
"test:reglas": "npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos \"vitest run tests/reglas --no-file-parallelism\""
```

**Paso 3: crear `app/vitest.config.mjs` (contenido completo):**
```js
// Runner de los tests de app/tests (unitarios en Node sin DOM; reglas contra el emulador).
// Los componentes se renderizan con react-dom/server: no hace falta jsdom.
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    environment: "node",
    include: ["tests/**/*.test.js"],
  },
});
```

**Paso 4: crear `app/firebase.test.json` (contenido completo).** Va aparte porque los tests de reglas usan 4 projectIds y `firebase.json` tiene `singleProjectMode: true`:
```json
{
  "firestore": {
    "rules": "firestore.rules"
  },
  "emulators": {
    "firestore": {
      "host": "127.0.0.1",
      "port": 8181
    },
    "ui": {
      "enabled": false
    },
    "singleProjectMode": false
  }
}
```

**Verificación:**
- Requisitos: Java 21 instalado y el puerto 8181 libre. Antes de correr, apaga `make emuladores` si está arriba.
```bash
cd app
npm run test:unit
npm run test:reglas
npm run build && test -f dist/inscripcion/index.html && echo BUILD_OK
```
- Esperado en `test:unit`: `Test Files  22 passed (22)`.
- Esperado en `test:reglas`: `Test Files  4 passed (4)`, y que `emulators:exec` termine con exit 0.
- Esperado al final: `BUILD_OK`.

**Si algún test existente falla:** NO toques código de producción ni los tests. DETENTE y reporta el archivo, el nombre del test y el error. La Tarea 4 haría fallar el CI con ese test, y eso es justo lo que se busca.

**Aceptación:**
- `npm test` existe y sale con 0.
- Las invariantes de versiones se mantienen.
- `git diff --stat` solo muestra `app/package.json` y `app/package-lock.json`, más los 2 archivos nuevos.

**Commit:** `test(ci): runner vitest y reglas de Firestore en emulador`

---

## Tarea 2: La guarda de build rechaza los proyectos heredados y exige API y App Check (D5 y D1)

**Archivos:**
- Crear `app/tests/unit/guardaBuild.test.js`.
- Crear `app/scripts/guardaBuild.mjs`.
- Modificar `app/astro.config.mjs`, `app/src/lib/firebase.js` (solo el comentario de las líneas 11-16) y `README.md:44-47`.

**Test (TDD; escríbelo PRIMERO y COMPLETO). Este test ejecuta el hook real de `astro.config.mjs`:**
```js
// app/tests/unit/guardaBuild.test.js
// D5 y D1: la guarda de app/astro.config.mjs debe impedir compilar contra el Firebase del
// contratista anterior ("venta-puestos") o el de emuladores ("venta-puestos-rescate"), y una
// compilación de producción sin URL de la API ni site key de App Check (con esa build el
// formulario público no registra a nadie). Se ejecuta el hook real de la integración.
import { describe, it, expect, vi, beforeAll, afterAll, afterEach } from "vitest";
import { mkdtempSync, rmSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { pathToFileURL } from "node:url";
import astroConfig from "../../astro.config.mjs";

const VARIABLES = [
  "PUBLIC_USAR_EMULADORES", "RESCATE_CONFIG_ORIGINAL",
  "PUBLIC_FIREBASE_API_KEY", "PUBLIC_FIREBASE_AUTH_DOMAIN", "PUBLIC_FIREBASE_PROJECT_ID",
  "PUBLIC_FIREBASE_STORAGE_BUCKET", "PUBLIC_FIREBASE_MESSAGING_SENDER_ID", "PUBLIC_FIREBASE_APP_ID",
  "PUBLIC_API_FERIAS_URL", "PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY",
];

const PRODUCCION = {
  PUBLIC_FIREBASE_API_KEY: "clave-de-prueba-api",
  PUBLIC_FIREBASE_AUTH_DOMAIN: "ferias-graneros.firebaseapp.com",
  PUBLIC_FIREBASE_PROJECT_ID: "ferias-graneros",
  PUBLIC_FIREBASE_STORAGE_BUCKET: "ferias-graneros.appspot.com",
  PUBLIC_FIREBASE_MESSAGING_SENDER_ID: "111111111111",
  PUBLIC_FIREBASE_APP_ID: "1:111111111111:web:appdeprueba",
  PUBLIC_API_FERIAS_URL: "https://api-ferias.municipalidadgraneros.cl",
  PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: "site-key-de-prueba-0000",
};

// Raíz vacía: loadEnv no encuentra ningún .env y solo ve las variables del proceso.
let raiz;
beforeAll(() => { raiz = mkdtempSync(join(tmpdir(), "guarda-build-")); });
afterAll(() => { rmSync(raiz, { recursive: true, force: true }); });
afterEach(() => { vi.unstubAllEnvs(); });

function hookGuarda() {
  const integracion = astroConfig.integrations.find((i) => i && i.name === "rescate-guarda-emuladores");
  return integracion.hooks["astro:config:setup"];
}

/** Corre la guarda con `env` como único entorno. Devuelve el mensaje de error o null. */
function correrGuarda(env, command = "build") {
  for (const nombre of VARIABLES) vi.stubEnv(nombre, env[nombre] ?? "");
  try {
    hookGuarda()({ command, config: { root: pathToFileURL(raiz + "/") } });
    return null;
  } catch (error) {
    return error.message;
  }
}

describe("guarda de build: proyectos Firebase heredados (D5)", () => {
  it("rechaza producción contra el proyecto del contratista anterior (venta-puestos)", () => {
    expect(correrGuarda({ ...PRODUCCION, PUBLIC_FIREBASE_PROJECT_ID: "venta-puestos" })).toMatch(/"venta-puestos" está prohibido/);
  });
  it("rechaza producción contra el proyecto de emuladores (venta-puestos-rescate)", () => {
    expect(correrGuarda({ ...PRODUCCION, PUBLIC_FIREBASE_PROJECT_ID: "venta-puestos-rescate" })).toMatch(/"venta-puestos-rescate" está prohibido/);
  });
  it("no se esquiva con mayúsculas ni espacios", () => {
    expect(correrGuarda({ ...PRODUCCION, PUBLIC_FIREBASE_PROJECT_ID: " Venta-Puestos " })).toMatch(/"venta-puestos" está prohibido/);
  });
  it("también rechaza astro dev contra venta-puestos", () => {
    expect(correrGuarda({ ...PRODUCCION, PUBLIC_FIREBASE_PROJECT_ID: "venta-puestos" }, "dev")).toMatch(/"venta-puestos" está prohibido/);
  });
  it("con emuladores rechaza el projectId del contratista anterior", () => {
    expect(correrGuarda({ PUBLIC_USAR_EMULADORES: "true", PUBLIC_FIREBASE_PROJECT_ID: "venta-puestos" })).toMatch(/"venta-puestos" está prohibido/);
  });
  it("con emuladores acepta el projectId por defecto y venta-puestos-rescate", () => {
    expect(correrGuarda({ PUBLIC_USAR_EMULADORES: "true" })).toBeNull();
    expect(correrGuarda({ PUBLIC_USAR_EMULADORES: "true", PUBLIC_FIREBASE_PROJECT_ID: "venta-puestos-rescate" })).toBeNull();
  });
  it("RESCATE_CONFIG_ORIGINAL=1 sigue siendo el escape explícito", () => {
    expect(correrGuarda({ ...PRODUCCION, PUBLIC_FIREBASE_PROJECT_ID: "venta-puestos", RESCATE_CONFIG_ORIGINAL: "1" })).toBeNull();
  });
  it("astro preview no pasa por la guarda", () => {
    expect(correrGuarda({}, "preview")).toBeNull();
  });
});

describe("guarda de build: producción completa (D1)", () => {
  it("acepta la compilación de producción con todas las variables", () => {
    expect(correrGuarda(PRODUCCION)).toBeNull();
  });
  it("sin site key de App Check no compila (el formulario no podría registrar a nadie)", () => {
    const { PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY, ...resto } = PRODUCCION;
    const error = correrGuarda(resto);
    expect(error).toContain("PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY");
    expect(error).not.toContain("PUBLIC_API_FERIAS_URL");
  });
  it("sin URL de la API no compila", () => {
    const { PUBLIC_API_FERIAS_URL, ...resto } = PRODUCCION;
    const error = correrGuarda(resto);
    expect(error).toContain("PUBLIC_API_FERIAS_URL");
    expect(error).not.toContain("PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY");
  });
  it("una variable con solo espacios cuenta como faltante", () => {
    expect(correrGuarda({ ...PRODUCCION, PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: "   " })).toContain("PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY");
  });
  it("la URL de la API debe ser https", () => {
    expect(correrGuarda({ ...PRODUCCION, PUBLIC_API_FERIAS_URL: "http://api-ferias.municipalidadgraneros.cl" })).toMatch(/PUBLIC_API_FERIAS_URL debe empezar con https:\/\//);
  });
  it("si falta una variable de Firebase, el error la nombra", () => {
    const { PUBLIC_FIREBASE_APP_ID, ...resto } = PRODUCCION;
    expect(correrGuarda(resto)).toContain("PUBLIC_FIREBASE_APP_ID");
  });
  it("los mensajes de error nunca incluyen valores de las variables", () => {
    const { PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY, ...resto } = PRODUCCION;
    const errores = [correrGuarda(resto), correrGuarda({ ...PRODUCCION, PUBLIC_API_FERIAS_URL: "http://x.invalid/secreto" })];
    for (const error of errores) {
      expect(error).toBeTypeOf("string");
      expect(error).not.toContain(PRODUCCION.PUBLIC_FIREBASE_API_KEY);
      expect(error).not.toContain(PRODUCCION.PUBLIC_FIREBASE_APP_ID);
      expect(error).not.toContain("x.invalid");
    }
  });
});
```

**Rojo esperado:**
```bash
cd app && npx vitest run tests/unit/guardaBuild.test.js
```
- Deben fallar 11 tests:
  - Los 5 primeros del bloque D5.
  - Del bloque D1: "sin site key…", "sin URL…", "solo espacios…", "https…", "el error la nombra…" y "nunca incluyen valores…".
- Deben pasar 4: "emuladores acepta…", "escape explícito", "preview" y "acepta la compilación…".
- Resumen: `Tests  11 failed | 4 passed (15)`.

**Implementación:**

**1. Crear `app/scripts/guardaBuild.mjs`:**
```js
// app/scripts/guardaBuild.mjs
// Guarda de compilación que usa app/astro.config.mjs (tests: tests/unit/guardaBuild.test.js).
// Devuelve null si se puede compilar o el mensaje de error. Los mensajes nombran variables,
// nunca sus valores (solo el projectId prohibido, que es un nombre conocido).
export const VARIABLES_FIREBASE = [
  "PUBLIC_FIREBASE_API_KEY", "PUBLIC_FIREBASE_AUTH_DOMAIN", "PUBLIC_FIREBASE_PROJECT_ID",
  "PUBLIC_FIREBASE_STORAGE_BUCKET", "PUBLIC_FIREBASE_MESSAGING_SENDER_ID", "PUBLIC_FIREBASE_APP_ID",
];
export const VARIABLES_PRODUCCION = [...VARIABLES_FIREBASE, "PUBLIC_API_FERIAS_URL", "PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY"];

const PROJECT_IDS_PROHIBIDOS = {
  "venta-puestos": "proyecto Firebase del contratista anterior",
  "venta-puestos-rescate": "proyecto de los emuladores locales",
};

const valor = (env, nombre) => String(env[nombre] ?? "").trim();
const mensajeProhibido = (projectId) =>
  `Venta-puestos: el projectId "${projectId}" está prohibido (${PROJECT_IDS_PROHIBIDOS[projectId]}). ` +
  "Usa el proyecto municipal ferias-graneros.";

export function errorGuardaBuild(env) {
  if (env.RESCATE_CONFIG_ORIGINAL === "1") return null;
  const projectId = valor(env, "PUBLIC_FIREBASE_PROJECT_ID").toLowerCase();
  if (env.PUBLIC_USAR_EMULADORES === "true") {
    return projectId === "venta-puestos" ? mensajeProhibido(projectId) : null;
  }
  const faltan = VARIABLES_PRODUCCION.filter((nombre) => !valor(env, nombre));
  if (faltan.length > 0) {
    return (
      `Venta-puestos: faltan variables para compilar sin emuladores: ${faltan.join(", ")}. ` +
      "Define PUBLIC_USAR_EMULADORES=true para desarrollo local o todas las variables de producción " +
      "(ver docs/deploy-produccion.md)."
    );
  }
  if (Object.hasOwn(PROJECT_IDS_PROHIBIDOS, projectId)) return mensajeProhibido(projectId);
  if (!valor(env, "PUBLIC_API_FERIAS_URL").startsWith("https://")) {
    return "Venta-puestos: PUBLIC_API_FERIAS_URL debe empezar con https://.";
  }
  return null;
}
```

**2. Cambios en `app/astro.config.mjs`:**
- Agrega, después de la línea 6: `import { errorGuardaBuild } from "./scripts/guardaBuild.mjs";`
- Reemplaza las líneas 45-56 (de `const tieneConfigFirebase =` hasta el cierre del `throw`) por:
  ```js
      const error = errorGuardaBuild(env);
      if (error) throw new Error(error);
  ```
- Reemplaza el bloque de comentario de las líneas 33-37 por:
  ```js
  // GUARDA DEL RESCATE (no existía en el original y no cambia la salida del build). Lógica en
  // scripts/guardaBuild.mjs: `astro dev` y `astro build` se niegan a correr (1) sin
  // PUBLIC_USAR_EMULADORES=true y sin todas las variables de producción (6 PUBLIC_FIREBASE_*,
  // PUBLIC_API_FERIAS_URL https y PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY), y (2) con el projectId
  // "venta-puestos" (contratista anterior) o, fuera de emuladores, "venta-puestos-rescate". El único
  // escape es RESCATE_CONFIG_ORIGINAL=1 (solo para comparar el bundle con rescate/; ese dist no se sirve).
  ```
- No cambies el `name` de la integración ni la línea `loadEnv(...)`.

**3. En `app/src/lib/firebase.js`, reemplaza solo las líneas 14-16 (la frase desde "Ahora la config viene del entorno"). Va así:**
```js
// hablar contra su Firebase. Ahora la config viene del entorno (seis variables PUBLIC_FIREBASE_*) y la
// guarda de app/astro.config.mjs (scripts/guardaBuild.mjs) exige todas las variables de producción y
// rechaza los projectId "venta-puestos" y "venta-puestos-rescate" (escape: RESCATE_CONFIG_ORIGINAL=1).
```

**4. En `README.md`, reemplaza las líneas 45-47 (desde "el seed aborta" hasta "ese `dist` no se sirve.") por:**
```
detecta credenciales reales y `astro dev`/`astro build` (guarda en `app/astro.config.mjs` →
`app/scripts/guardaBuild.mjs`) se niegan a correr sin `PUBLIC_USAR_EMULADORES=true` salvo que estén todas las
variables de producción, y rechazan los projectId `venta-puestos` y `venta-puestos-rescate`. `make` y `npm run dev|build`
ya fijan la variable. `RESCATE_CONFIG_ORIGINAL=1` es el único escape (comparar el bundle con `rescate/`; ese `dist` no se sirve).
```

**Verificación:**
```bash
cd app
npx vitest run tests/unit/guardaBuild.test.js     # Tests  15 passed (15)
npm run test:unit                                  # Test Files  23 passed (23)
npm run build && echo BUILD_OK                     # BUILD_OK (modo emuladores sigue funcionando)
env -i PATH="$PATH" HOME="$HOME" npx astro build 2>&1 | grep -c "faltan variables para compilar sin emuladores"   # 1
```

**Aceptación:**
- Los 15 tests pasan.
- `npm run build` funciona.
- Un build sin emuladores y sin variables falla nombrando las variables y sin mostrar valores.

**Commit:** `fix(build): la guarda rechaza los proyectos Firebase heredados y exige API y App Check`

---

## Tarea 3: Verificador de bundle que no imprime valores (D1 y punto f)

**Archivos:**
- Crear `app/tests/unit/verificarBundle.test.js`.
- Crear `app/scripts/verificarBundle.mjs`.

**Test (completo, primero):**
```js
// app/tests/unit/verificarBundle.test.js
// D1: el build de producción del run 40370519990 salió sin PUBLIC_API_FERIAS_URL ni site key de
// App Check. Este verificador corre después de `astro build` y falla si la configuración no llegó
// al bundle, sin imprimir nunca los valores.
import { describe, it, expect, beforeAll, afterAll } from "vitest";
import { mkdtempSync, mkdirSync, writeFileSync, rmSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { verificarBundle, leerBundle } from "../../scripts/verificarBundle.mjs";

const ENV = {
  PUBLIC_API_FERIAS_URL: "https://api-ferias.ejemplo.test/",
  PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: "6LcSiteKeyDePrueba000000000000000000000",
  PUBLIC_FIREBASE_PROJECT_ID: "ferias-graneros",
};
const BUNDLE_BUENO = [{
  ruta: "_astro/firebase.abc.js",
  contenido: 'const a="https://api-ferias.ejemplo.test";fetch(`${a}/api/v1/inscripciones/${x}`);' +
    'new R("6LcSiteKeyDePrueba000000000000000000000");const p="ferias-graneros";',
}];
const BUNDLE_RUN_40370519990 = [{ ruta: "_astro/firebase.abc.js", contenido: 'const p="ferias-graneros";' }];

describe("verificarBundle", () => {
  it("acepta un bundle con la ruta de la API, la URL, la site key y el projectId", () => {
    const r = verificarBundle(BUNDLE_BUENO, ENV);
    expect(r.ok).toBe(true);
    expect(r.lineas).toEqual([
      "OK ruta /api/v1/inscripciones/",
      "OK PUBLIC_API_FERIAS_URL",
      "OK PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY",
      "OK PUBLIC_FIREBASE_PROJECT_ID",
    ]);
  });

  it("reproduce el run 40370519990: sin ruta de API, URL ni site key en el bundle, falla", () => {
    const r = verificarBundle(BUNDLE_RUN_40370519990, ENV);
    expect(r.ok).toBe(false);
    const salida = r.lineas.join("\n");
    expect(salida).toMatch(/^FALTA ruta \/api\/v1\/inscripciones\/: no aparece en el bundle$/m);
    expect(salida).toMatch(/^FALTA PUBLIC_API_FERIAS_URL: no aparece en el bundle$/m);
    expect(salida).toMatch(/^FALTA PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: no aparece en el bundle$/m);
    expect(salida).toMatch(/^OK PUBLIC_FIREBASE_PROJECT_ID$/m);
  });

  it("falla si la variable está vacía en el entorno (secreto inexistente)", () => {
    const r = verificarBundle(BUNDLE_BUENO, { ...ENV, PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: "" });
    expect(r.ok).toBe(false);
    expect(r.lineas).toContain("FALTA PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: variable vacía en el entorno");
  });

  it("no da por buena una variable demasiado corta para verificarse", () => {
    const r = verificarBundle(BUNDLE_BUENO, { ...ENV, PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: "6Lc" });
    expect(r.ok).toBe(false);
    expect(r.lineas).toContain("FALTA PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: valor de menos de 8 caracteres");
  });

  it("rechaza una compilación hecha con el escape RESCATE_CONFIG_ORIGINAL=1", () => {
    const r = verificarBundle(BUNDLE_BUENO, { ...ENV, RESCATE_CONFIG_ORIGINAL: "1" });
    expect(r.ok).toBe(false);
    expect(r.lineas).toContain("FALTA RESCATE_CONFIG_ORIGINAL: no se permite en una compilación a desplegar");
  });

  it("nunca imprime los valores", () => {
    const salida = [
      ...verificarBundle(BUNDLE_BUENO, ENV).lineas,
      ...verificarBundle(BUNDLE_RUN_40370519990, ENV).lineas,
    ].join("\n");
    expect(salida).not.toContain("api-ferias.ejemplo.test");
    expect(salida).not.toContain("6LcSiteKeyDePrueba");
    expect(salida).not.toContain("ferias-graneros");
  });
});

describe("leerBundle", () => {
  let dir;
  beforeAll(() => {
    dir = mkdtempSync(join(tmpdir(), "bundle-"));
    mkdirSync(join(dir, "sub"));
    writeFileSync(join(dir, "a.js"), "A");
    writeFileSync(join(dir, "sub", "b.html"), "B");
    writeFileSync(join(dir, "c.css"), "C");
    writeFileSync(join(dir, "d.js.map"), "D");
  });
  afterAll(() => { rmSync(dir, { recursive: true, force: true }); });

  it("lee solo .js y .html, recursivo, con rutas relativas ordenadas", () => {
    expect(leerBundle(dir)).toEqual([
      { ruta: "a.js", contenido: "A" },
      { ruta: "sub/b.html", contenido: "B" },
    ]);
  });
});
```

**Rojo esperado:**
```bash
npx vitest run tests/unit/verificarBundle.test.js
```
Falla el archivo entero con `Failed to load url ../../scripts/verificarBundle.mjs` (o "Cannot find module"), y la salida dice `Test Files  1 failed`.

**Implementación (`app/scripts/verificarBundle.mjs`). Contrato exacto:**
- `export function verificarBundle(archivos, env)`:
  - `archivos` es un `Array<{ruta, contenido}>`.
  - Devuelve `{ ok: boolean, lineas: string[] }`.
  - Las líneas van en este orden y con este formato exacto: `OK <etiqueta>` o `FALTA <etiqueta>: <motivo>`.
  - Une todos los `contenido` en un único texto `todo`.
- **Comprobación 1:** etiqueta `ruta /api/v1/inscripciones/`. Pasa si `todo.includes("/api/v1/inscripciones/")`. Motivo de falla: `no aparece en el bundle`.
- **Comprobaciones 2-4:** para cada nombre en `["PUBLIC_API_FERIAS_URL", "PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY", "PUBLIC_FIREBASE_PROJECT_ID"]`:
  - `v = String(env[nombre] ?? "").trim()`. Para `PUBLIC_API_FERIAS_URL` además `v = v.replace(/\/+$/, "")`.
  - Si `v === ""`: `FALTA <nombre>: variable vacía en el entorno`.
  - Si no, y `v.length < 8`: `FALTA <nombre>: valor de menos de 8 caracteres`.
  - Si no, y `!todo.includes(v)`: `FALTA <nombre>: no aparece en el bundle`.
  - Si no: `OK <nombre>`.
- **Al final:** si `env.RESCATE_CONFIG_ORIGINAL === "1"`, agrega `FALTA RESCATE_CONFIG_ORIGINAL: no se permite en una compilación a desplegar`.
- `ok = lineas.every((l) => l.startsWith("OK "))`.
- `export function leerBundle(dir)`:
  - Usa `readdirSync(dir, { recursive: true })` y `statSync(...).isFile()`.
  - Filtra `/\.(js|html)$/`, de modo que `d.js.map` no pasa.
  - Convierte las rutas a separador `/` con `split(sep).join("/")`, las ordena con `.sort()` y devuelve `{ ruta, contenido: readFileSync(..., "utf8") }`.
- **Bloque CLI al final del archivo:**
  ```js
  if (process.argv[1] && import.meta.url === pathToFileURL(process.argv[1]).href) {
    const resultado = verificarBundle(leerBundle(process.argv[2] || "dist"), process.env);
    for (const linea of resultado.lineas) console.log(linea);
    process.exit(resultado.ok ? 0 : 1);
  }
  ```
- Prohibido: `console.log` de cualquier valor o contenido.

**Verificación:**
```bash
cd app
npx vitest run tests/unit/verificarBundle.test.js   # Tests  7 passed (7)
npm run build >/dev/null && node scripts/verificarBundle.mjs dist; echo "exit=$?"
```
- El segundo comando es el build de emuladores, sin variables de producción. Esperado:
  - `OK ruta /api/v1/inscripciones/`
  - `FALTA PUBLIC_API_FERIAS_URL: variable vacía en el entorno`
  - `FALTA PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: variable vacía en el entorno`
  - `FALTA PUBLIC_FIREBASE_PROJECT_ID: variable vacía en el entorno`
  - `exit=1`
```bash
npm run test:unit                                   # Test Files  24 passed (24)
```

**Aceptación:**
- Los 7 tests pasan.
- La salida del CLI no contiene valores.

**Commit:** `feat(ci): verificador de que la configuración llega al bundle`

---

## Tarea 4: Workflow con job `test`, build de producción, reglas en el deploy y environment (D2, D3, D4)

**Archivos:**
- Crear `app/tests/unit/ci.test.js`.
- Reemplazar entero `.github/workflows/ci-cd.yml`.

**Test (completo, primero):**
```js
// app/tests/unit/ci.test.js
// Contrato del pipeline (D2, D3, D4): CI verde = tests pasan; el build valida la ruta de
// producción; el deploy aplica las reglas versionadas y espera al environment "production".
import { describe, it, expect } from "vitest";
import { readFileSync, existsSync } from "node:fs";

const leer = (ruta) => readFileSync(new URL(ruta, import.meta.url), "utf8");
const workflow = leer("../../../.github/workflows/ci-cd.yml");
const paquete = JSON.parse(leer("../../package.json"));
const firebaseJson = JSON.parse(leer("../../firebase.json"));

describe("workflow ci-cd.yml", () => {
  it("tiene un job Tests que corre unitarios y reglas, y build depende de él", () => {
    expect(workflow).toMatch(/^  test:\n    name: Tests$/m);
    expect(workflow).toContain("npm run test:unit");
    expect(workflow).toContain("npm run test:reglas");
    expect(workflow).toMatch(/^  build:\n    name: Build y validación\n    needs: test$/m);
  });
  it("el build no compila contra emuladores ni usa el escape del rescate", () => {
    expect(workflow).not.toContain("PUBLIC_USAR_EMULADORES");
    expect(workflow).not.toContain("RESCATE_CONFIG_ORIGINAL");
  });
  it("build y deploy verifican que la configuración llegó al bundle", () => {
    expect(workflow.split("node scripts/verificarBundle.mjs dist").length - 1).toBe(2);
  });
  it("el deploy aplica Hosting y reglas de Firestore con firebase-tools fijado", () => {
    expect(workflow).toContain("firebase-tools@15.34.0 deploy --only hosting,firestore:rules");
    expect(workflow).not.toMatch(/firebase-tools deploy/);
    expect(workflow).toContain("sha256sum firestore.rules");
    expect(workflow).toContain("GITHUB_STEP_SUMMARY");
  });
  it("el deploy espera al environment production", () => {
    expect(workflow).toMatch(/^    environment: production$/m);
  });
  it("solo se cancelan corridas de PR, nunca un deploy a medias", () => {
    expect(workflow).toContain("cancel-in-progress: ${{ github.event_name == 'pull_request' }}");
  });
});

describe("reglas versionadas y runner de tests", () => {
  it("firebase.json despliega app/firestore.rules", () => {
    expect(firebaseJson.firestore.rules).toBe("firestore.rules");
    expect(existsSync(new URL("../../firestore.rules", import.meta.url))).toBe(true);
  });
  it("package.json tiene los scripts y dependencias de test", () => {
    expect(paquete.scripts["test:unit"]).toBe("vitest run tests/unit");
    expect(paquete.scripts["test:reglas"]).toContain("--config firebase.test.json");
    expect(paquete.devDependencies.vitest).toBeTruthy();
    expect(paquete.devDependencies["@firebase/rules-unit-testing"]).toBeTruthy();
  });
});
```

**Rojo esperado:**
```bash
npx vitest run tests/unit/ci.test.js
```
- Fallan 6: todos los del bloque `workflow ci-cd.yml`.
- Pasan 2: los del bloque de reglas y runner.
- Resumen: `Tests  6 failed | 2 passed (8)`.

**Implementación: `.github/workflows/ci-cd.yml` con este contenido COMPLETO:**
```yaml
name: CI/CD Ferias Graneros

on:
  workflow_dispatch:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: venta-puestos-${{ github.ref }}
  # Un deploy a medias (Hosting sin reglas) es peor que esperar: solo se cancelan corridas de PR.
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    name: Tests
    runs-on: [self-hosted, munigraneros]
    defaults:
      run:
        working-directory: app
    steps:
      - name: Obtener código
        uses: actions/checkout@v4
      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: app/package-lock.json
      - name: Configurar Java (emulador de Firestore)
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
      - name: Instalar dependencias
        run: npm ci
      - name: Tests unitarios
        run: npm run test:unit
      - name: Tests de reglas de Firestore (emulador)
        run: npm run test:reglas

  build:
    name: Build y validación
    needs: test
    runs-on: [self-hosted, munigraneros]
    defaults:
      run:
        working-directory: app
    # Compila en modo producción con valores de relleno: valida la misma ruta de build que el
    # deploy sin exponer secretos. Este dist nunca se despliega y el projectId no es real.
    env:
      PUBLIC_FIREBASE_API_KEY: ci-relleno-api-key
      PUBLIC_FIREBASE_AUTH_DOMAIN: ci-relleno.invalid
      PUBLIC_FIREBASE_PROJECT_ID: ci-relleno-sin-deploy
      PUBLIC_FIREBASE_STORAGE_BUCKET: ci-relleno.invalid
      PUBLIC_FIREBASE_MESSAGING_SENDER_ID: "000000000000"
      PUBLIC_FIREBASE_APP_ID: "1:000000000000:web:ci-relleno"
      PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: ci-relleno-site-key-0000000000
      PUBLIC_API_FERIAS_URL: https://api-ferias.invalid
    steps:
      - name: Obtener código
        uses: actions/checkout@v4
      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: app/package-lock.json
      - name: Instalar dependencias
        run: npm ci
      - name: Compilar (modo producción, valores de relleno)
        run: npx astro build
      - name: Verificar salida
        run: test -f dist/index.html && test -f dist/inscripcion/index.html
      - name: Verificar que la configuración llega al bundle
        run: node scripts/verificarBundle.mjs dist

  deploy:
    name: Desplegar Firebase (Hosting y reglas)
    needs: build
    if: (github.event_name == 'push' && github.ref == 'refs/heads/main' || github.event_name == 'workflow_dispatch') && vars.DEPLOY_FIREBASE == 'true'
    environment: production
    runs-on: [self-hosted, munigraneros]
    defaults:
      run:
        working-directory: app
    env:
      FIREBASE_PROJECT_ID: ${{ secrets.FIREBASE_PROJECT_ID }}
      FIREBASE_SERVICE_ACCOUNT: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
      PUBLIC_FIREBASE_API_KEY: ${{ secrets.PUBLIC_FIREBASE_API_KEY }}
      PUBLIC_FIREBASE_AUTH_DOMAIN: ${{ secrets.PUBLIC_FIREBASE_AUTH_DOMAIN }}
      PUBLIC_FIREBASE_PROJECT_ID: ${{ secrets.PUBLIC_FIREBASE_PROJECT_ID }}
      PUBLIC_FIREBASE_STORAGE_BUCKET: ${{ secrets.PUBLIC_FIREBASE_STORAGE_BUCKET }}
      PUBLIC_FIREBASE_MESSAGING_SENDER_ID: ${{ secrets.PUBLIC_FIREBASE_MESSAGING_SENDER_ID }}
      PUBLIC_FIREBASE_APP_ID: ${{ secrets.PUBLIC_FIREBASE_APP_ID }}
      PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY: ${{ secrets.PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY }}
      PUBLIC_API_FERIAS_URL: ${{ vars.PUBLIC_API_FERIAS_URL }}
    steps:
      - name: Obtener código
        uses: actions/checkout@v4
      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: app/package-lock.json
      - name: Instalar dependencias
        run: npm ci
      - name: Compilar producción
        run: npx astro build
      - name: Verificar que la configuración llega al bundle
        run: node scripts/verificarBundle.mjs dist
      - name: Desplegar
        run: |
          printf '%s' "$FIREBASE_SERVICE_ACCOUNT" > "$RUNNER_TEMP/firebase-service-account.json"
          npx --yes firebase-tools@15.34.0 deploy --only hosting,firestore:rules \
            --project "$FIREBASE_PROJECT_ID" \
            --non-interactive
        env:
          GOOGLE_APPLICATION_CREDENTIALS: ${{ runner.temp }}/firebase-service-account.json
      - name: Constancia de reglas aplicadas
        run: |
          {
            echo "### Reglas de Firestore desplegadas"
            echo ""
            echo "- Commit: \`$GITHUB_SHA\`"
            echo "- Archivo: \`app/firestore.rules\`"
            echo "- sha256: \`$(sha256sum firestore.rules | cut -d' ' -f1)\`"
          } >> "$GITHUB_STEP_SUMMARY"
      - name: Borrar credencial temporal
        if: always()
        run: rm -f "$RUNNER_TEMP/firebase-service-account.json"
```

**Verificación:**
```bash
cd app
npx vitest run tests/unit/ci.test.js      # Tests  8 passed (8)
npm test                                   # unitarios: Test Files  25 passed (25); reglas: 4 passed
python3 -I -c "import sys,yaml; yaml.safe_load(open('../.github/workflows/ci-cd.yml')); print('YAML_OK')"
```
- El último comando debe imprimir `YAML_OK`.
- Si no hay `python3-yaml`, usa en su lugar `npx --yes yaml-lint@1.7.0 ../.github/workflows/ci-cd.yml`.

**Aceptación:**
- Pasan los 8 tests.
- El YAML es válido.
- Ningún valor real aparece en el repo; los de relleno terminan en `.invalid` o contienen `ci-relleno`.

**Commit:** `fix(ci): job de tests, build de producción, reglas en el deploy y environment production`

---

## Tarea 5: Documentar el procedimiento de App Check, del deploy y de la protección de main

**Archivos:** crear `docs/deploy-produccion.md`. Es solo documentación y no lleva test.

**Contenido obligatorio (con estas secciones y estos comandos literales):**

1. **"Qué despliega el pipeline":**
   - Hosting + `firestore:rules` desde `app/firestore.rules`.
   - Los índices NO se despliegan.
   - El resumen del job deja el commit y el sha256 de las reglas.
   - Para comparar en local: `sha256sum app/firestore.rules`. En la consola de Firebase, Firestore → Reglas → historial, debe aparecer un release a la hora del run.
2. **"Permisos de la cuenta de servicio":** el deploy de reglas requiere `roles/firebaserules.admin`, y para comprobar las APIs, `roles/serviceusage.serviceUsageConsumer`. Si el deploy da 403, César corre:
   ```
   gcloud projects add-iam-policy-binding ferias-graneros --member="serviceAccount:<EMAIL_DE_LA_CUENTA_DEL_SECRETO_FIREBASE_SERVICE_ACCOUNT>" --role="roles/firebaserules.admin"
   gcloud projects add-iam-policy-binding ferias-graneros --member="serviceAccount:<EMAIL_DE_LA_CUENTA_DEL_SECRETO_FIREBASE_SERVICE_ACCOUNT>" --role="roles/serviceusage.serviceUsageConsumer"
   ```
3. **"Registrar la site key de reCAPTCHA v3 para App Check (proyecto ferias-graneros)":** son pasos manuales de César.
   1. En https://www.google.com/recaptcha/admin/create (con la cuenta que administra el proyecto de Google Cloud `ferias-graneros`):
      - Tipo "reCAPTCHA v3 (basado en puntuación)". El código usa `ReCaptchaV3Provider`, así que NO sirve una clave Enterprise.
      - Etiqueta `ferias-graneros App Check`.
      - Dominios: `ferias.municipalidadgraneros.cl`, `ferias-graneros.web.app` y `ferias-graneros.firebaseapp.com`.
      - Proyecto de Google Cloud: `ferias-graneros`.
      - Resultado: una *site key* (pública) y una *secret key*.
   2. En la consola de Firebase, proyecto `ferias-graneros` → App Check → Apps: elige la app web cuyo App ID coincide con el secreto `PUBLIC_FIREBASE_APP_ID` → reCAPTCHA → pega la **secret key** → Guardar.
      - NO actives "Enforce" en Firestore ni en Auth: queda fuera de este cambio.
   3. Carga la **site key** como secreto, sin dejarla en el historial del shell:
      - `gh secret set PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY --repo muni-graneros/venta-puestos` (pide el valor de forma interactiva).
      - Comprueba con `gh secret list --repo muni-graneros/venta-puestos | cut -f1 | grep -x PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`.
   4. Comprueba que la API (`ferias-api-graneros`) valida los tokens de App Check contra el proyecto `ferias-graneros`. Es solo una revisión de su configuración: no se cambia nada.
   5. Después del deploy (aprobado por César), el paso "Verificar que la configuración llega al bundle" debe mostrar `OK PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` y `OK PUBLIC_API_FERIAS_URL`. Prueba de humo pública (solo lectura):
      ```bash
      base=https://ferias.municipalidadgraneros.cl; t=$(mktemp -d)
      curl -fsS "$base/inscripcion/prueba/" | grep -oE '/_astro/[A-Za-z0-9._-]+\.js' | sort -u > "$t/1"
      while read -r f; do curl -fsS "$base$f"; done < "$t/1" > "$t/c1"
      grep -oE '\./[A-Za-z0-9._-]+\.js' "$t/c1" | sed 's#^\./#/_astro/#' | sort -u > "$t/2"
      cat "$t/1" "$t/2" | sort -u | while read -r f; do curl -fsS "$base$f"; done | grep -c '/api/v1/inscripciones/'   # ≥ 1
      ```
4. **"Protección de main y environment production":** los comandos exactos de la Tarea 8, más esta frase: "Si `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` no existe, el deploy falla a propósito en 'Verificar que la configuración llega al bundle': publicar sin la site key deja el formulario sin poder registrar a nadie."

**Verificación:**
```bash
grep -c "gh secret set PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY --repo muni-graneros/venta-puestos" docs/deploy-produccion.md   # 1
```

**Aceptación:** el archivo existe, tiene las 4 secciones y no contiene ningún valor de secreto.

**Commit:** `docs(deploy): procedimiento de App Check, reglas y protección de main`

---

## Tarea 6: Higiene local (D7)

**Archivos:** modificar `.gitignore`. Agrega al final:
```
# Configuración local del editor
.vscode/
```

**Verificación y poda:**
```bash
cd /home/cesar/Dev/muni/venta-puestos
git status --porcelain                         # ya no aparece "?? .vscode/" (sí "?? .superpowers/": no se toca)
git remote | grep -x origin-prs || echo "sin remote origin-prs"
git config --get-regexp 'origin-prs' || echo "sin refspec origin-prs"   # si hay salida: NO editar, anotar para el informe
git for-each-ref --format='%(refname)' 'refs/remotes/origin-prs/'      # anota la lista (esperado: origin-prs/1..4)
git for-each-ref --format='%(refname)' 'refs/remotes/origin-prs/' | xargs -r -n1 git update-ref -d
git for-each-ref 'refs/remotes/origin-prs/' | wc -l                     # 0
# Worktrees: SOLO informar, no tocar
git worktree list
git worktree list --porcelain | awk '/^worktree /{print $2}' | while read -r w; do printf '%s\t%s\n' "$(git -C "$w" status --porcelain | wc -l)" "$w"; done
```

**Aceptación:**
- `.vscode/` queda ignorado.
- No queda ninguna ref `origin-prs/*`.
- La tabla de worktrees con su número de cambios queda copiada para el informe.
- No se modificó ningún worktree.

**Commit (solo `.gitignore`):** `chore: ignora .vscode/`

---

## Tarea 7: Publicar la rama y abrir la PR en borrador

**Comandos:**
```bash
cd /home/cesar/Dev/muni/venta-puestos
cd app && npm test && cd ..                     # todo verde antes de publicar
git log --oneline origin/feature/actualizacion-8-diciembre..HEAD   # 6 commits de las tareas 1-6
git push -u origin fix/hardening-deploy
gh pr create --repo muni-graneros/venta-puestos --base main --head fix/hardening-deploy --draft \
  --title "fix: endurece build, CI y deploy (tests, reglas, guarda de proyecto, App Check)" \
  --body "Cierra D1-D5 del diagnóstico. Incluye los commits de #4 (parte de feature/actualizacion-8-diciembre): mergear #4 primero o mergear esta en su lugar, según decida César. NO mergear sin OK de César. Requiere: environment 'production' creado antes del merge (docs/deploy-produccion.md) y el secreto PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY; sin él, el deploy falla a propósito en la verificación del bundle."
gh pr checks --repo muni-graneros/venta-puestos fix/hardening-deploy --watch
```
- **Esperado en los checks:**
  - `Tests` pass.
  - `Build y validación` pass.
  - `Desplegar Firebase (Hosting y reglas)` skipping, porque el evento es pull_request.
- **Si `Tests` falla en el runner** (por ejemplo, sin red para bajar el JAR del emulador o sin permisos para `setup-java`): DETENTE y reporta el log del paso. No desactives el job.

**Aceptación:** la PR está en borrador, con los checks verdes y el número anotado (en adelante, `<PR_PLAN>`).

---

## Tarea 8: Proteger main y crear el environment `production` (D3). Necesita a César

**Requisitos previos (si alguno falla, deja la tarea PENDIENTE con estos mismos comandos en el informe):**
```bash
gh api repos/muni-graneros/venta-puestos --jq .permissions.admin      # true
```
- `REVISOR_LOGIN` es el login de GitHub de César y **lo da César**. No lo adivines. Si no lo dio, la tarea queda pendiente.

**Comandos (en este orden, porque el environment exige que main ya esté protegida):**
```bash
gh api -X PUT repos/muni-graneros/venta-puestos/branches/main/protection --input - <<'JSON'
{
  "required_status_checks": { "strict": true, "checks": [ { "context": "Tests" }, { "context": "Build y validación" } ] },
  "enforce_admins": false,
  "required_pull_request_reviews": { "required_approving_review_count": 1, "dismiss_stale_reviews": true },
  "restrictions": null
}
JSON
REVISOR_ID=$(gh api "users/$REVISOR_LOGIN" --jq .id)
gh api -X PUT repos/muni-graneros/venta-puestos/environments/production --input - <<JSON
{ "wait_timer": 0, "prevent_self_review": false,
  "reviewers": [ { "type": "User", "id": $REVISOR_ID } ],
  "deployment_branch_policy": { "protected_branches": true, "custom_branch_policies": false } }
JSON
```

**Verificación por API:**
```bash
gh api repos/muni-graneros/venta-puestos/branches/main/protection --jq '[.required_pull_request_reviews.required_approving_review_count, .required_status_checks.strict, ([.required_status_checks.checks[].context]|sort)]'
# [1,true,["Build y validación","Tests"]]
gh api repos/muni-graneros/venta-puestos/environments/production --jq '[.protection_rules[].type]|sort'
# ["branch_policy","required_reviewers"]
gh api repos/muni-graneros/venta-puestos/environments/production --jq '.protection_rules[]|select(.type=="required_reviewers")|.reviewers[].reviewer.login'
# <REVISOR_LOGIN>
```

**Plan B si el PUT del environment responde que el plan de GitHub no permite revisores (HTTP 422 o un mensaje de billing):**
- En `.github/workflows/ci-cd.yml`, cambia la línea `if:` del job deploy por:
  `if: github.event_name == 'workflow_dispatch' && vars.DEPLOY_FIREBASE == 'true'`
- Commit `fix(ci): sin revisores de environment, el deploy solo es manual`, `npm test` y push.
- Anótalo en el informe.

**Decisión documentada:**
- `enforce_admins: false`. Con un solo revisor humano, el autor de una PR no puede aprobarla él mismo; el bypass de admin es el escape explícito y queda auditado.
- Si César lo quiere estricto: `gh api -X POST repos/muni-graneros/venta-puestos/branches/main/protection/enforce_admins`.

---

## Tarea 9: Comentar y cerrar la PR #3 (D6)

**Verifica primero. Si algo no da lo esperado, NO cierres la PR y repórtalo:**
```bash
gh pr view 3 --repo muni-graneros/venta-puestos --json state,baseRefName,headRefName --jq '[.state,.baseRefName,.headRefName]'
# ["OPEN","main","release/3.25.0"]
gh api repos/muni-graneros/venta-puestos/pulls/3/files --paginate --jq '[.[].filename]'
# ["app/firebase.json"]
diff <(gh api repos/muni-graneros/venta-puestos/pulls/3/files --paginate --jq '.[]|select(.filename=="app/firebase.json")|.patch') \
     <(gh api repos/muni-graneros/venta-puestos/pulls/4/files --paginate --jq '.[]|select(.filename=="app/firebase.json")|.patch') && echo IDENTICO
```

**Cierre (sin `--delete-branch`):**
```bash
gh pr close 3 --repo muni-graneros/venta-puestos --comment "Cierro por redundante: el único cambio de esta PR (app/firebase.json) es idéntico, línea a línea, al parche de app/firebase.json de la #4 (feature/actualizacion-8-diciembre → main), así que queda contenido en ella. Verificado comparando el patch de ambas con la API (pulls/3/files vs pulls/4/files). La rama release/3.25.0 no se borra; si hace falta, se reabre."
gh pr view 3 --repo muni-graneros/venta-puestos --json state --jq .state      # CLOSED
```

---

## Tarea 10: Informe final

**Archivo:** ninguno en el repo. Se entrega como respuesta.

**Contenido obligatorio:**
1. **Hecho:** tareas, commits (`git log --oneline origin/feature/actualizacion-8-diciembre..fix/hardening-deploy`), `<PR_PLAN>`, checks y salidas de verificación.
2. **Evidencia de la Tarea 0:** si `main` pasa las variables y si `apiFerias.js` existe en main.
3. **Pendiente de credenciales de Google Cloud:** la sección 3 de `docs/deploy-produccion.md` (site key, secret key en App Check y `gh secret set ...`), más los roles IAM si el deploy da 403.
4. **Pendiente de OK de César, con el comando para retomar cada cosa:**
   - Mergear #4: `gh pr merge 4 --repo muni-graneros/venta-puestos --merge`. Con la protección activa hace falta aprobación o `--admin`.
   - Mergear la rama del plan: `gh pr ready <PR_PLAN> --repo muni-graneros/venta-puestos && gh pr merge <PR_PLAN> --repo muni-graneros/venta-puestos --merge`.
   - Tarea 8 si quedó pendiente, con `REVISOR_LOGIN`.
   - Aprobar el deploy: en la pantalla del run, o con `gh api -X POST repos/muni-graneros/venta-puestos/actions/runs/<RUN_ID>/pending_deployments -F "environment_ids[]=$(gh api repos/muni-graneros/venta-puestos/environments/production --jq .id)" -f state=approved -f comment="OK César"`.
   - Deploy manual si aplica: `gh workflow run ci-cd.yml --repo muni-graneros/venta-puestos --ref main`.
   - Prueba de humo pública: sección 3.5 de `docs/deploy-produccion.md`.
5. **Decisiones abiertas para César:**
   - Qué hacer con `rescate/`. Hoy no se toca porque es evidencia.
   - Archivar el repo personal duplicado. No se tocó.
   - `enforce_admins`.
   - Mover los secretos al environment `production`.
   - Activar "Enforce" de App Check.
6. **Observaciones:**
   - Rewrite `/inscritos/**` sin página (`app/firebase.json:26-29`).
   - Refspec `origin-prs`, si lo había.
   - Tabla de worktrees con cambios sin commitear.
   - `.superpowers/` sin trackear.

---

## Fuera de alcance

- Fusionar PRs o ramas, sacar la PR del plan de borrador, desplegar a Firebase o lanzar `workflow_dispatch` sin OK explícito de César.
- Crear o cargar el secreto `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` o cualquier otro, crear claves de reCAPTCHA y tocar App Check o el IAM de `ferias-graneros`.
- Leer o imprimir `.env*`, `FIREBASE_SERVICE_ACCOUNT` o cualquier credencial.
- Modificar `rescate/`, reescribir historial, hacer force-push o borrar la rama `release/3.25.0`.
- Modificar los worktrees, `.superpowers/` o el refspec `origin-prs` del config. Solo se informan.
- Modificar tests existentes de `app/tests/`, sobre todo los marcados "no modificar sin el arquitecto", ni el código de producción para hacerlos pasar.
- Tocar la cuenta o los repos de `buguenocesar92`, `paginaweb-graneros`, el panel Filament, `ferias-api-graneros` o datos de Firestore de producción.
- Desplegar índices de Firestore (`firestore:indexes`), cambiar `app/firebase.json`, crear la página `/inscritos` y subir versiones de astro, vite, rollup, firebase o jspdf.

PLAN_LISTO
