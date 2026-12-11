## Diagnóstico

- `app/src/lib/firebase.js:4` importa `ReCaptchaEnterpriseProvider`; `app/src/lib/firebase.js:72-85` inicializa App Check con Enterprise.
- `docs/deploy-produccion.md:3-5,113-146` todavía exige reCAPTCHA v3, cita `ReCaptchaV3Provider`, prohíbe Enterprise y solicita una `secret key`.
- `docs/ci-y-despliegue.md:211-243` repite la instrucción v3 y el paso obsoleto de registrar una clave secreta.
- `docs/hardening-2026-10-27.md:124-127` conserva una referencia factual obsoleta a `ReCaptchaV3Provider`.
- `app/firebase.json:105-109` contiene la CSP de producción para `/inscripcion/**` sin `localhost`. Las CSP de rutas autenticadas sí incluyen localhost en `app/firebase.json:151-159`.
- El modo local existente está definido por `Makefile:80-84`: `make build`, `make emuladores` y `make dev`; `app/package.json:7-8` fuerza `PUBLIC_USAR_EMULADORES=true`.
- Las revisiones previas no dejan defectos pendientes aplicables: `revision-3.md:11-23` pidió evidencias adicionales y `revision-4.md:3-12` registra su corrección.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección documental y de verificación de configuración; no introduce colaboración entre objetos ni lógica que justifique un patrón de diseño.

## Tarea 1: Alinear App Check con reCAPTCHA Enterprise

### Archivos exactos

Modificar:

- `docs/deploy-produccion.md`
- `docs/ci-y-despliegue.md`
- `docs/hardening-2026-10-27.md`

Crear:

- `app/tests/unit/appCheckDocumentation.test.js`

### Qué cambiar

En `docs/deploy-produccion.md`:

- Sustituir toda mención operativa a “reCAPTCHA v3” por “reCAPTCHA Enterprise”.
- Cambiar el título de la sección 3 a:

```md
## 3. Registrar la site key de reCAPTCHA Enterprise para App Check (proyecto `ferias-graneros`)
```

- Referir el proveedor como `ReCaptchaEnterpriseProvider` y el archivo como `app/src/lib/firebase.js`, sin citas de línea como `:84-85`.
- Reemplazar la tabla de tipo de clave por:

```md
| Tipo | **reCAPTCHA Enterprise** |
```

- Eliminar completamente la prohibición “NO una clave Enterprise”.
- Cambiar el texto de “dos valores” para indicar que el procedimiento usa la site key Enterprise.
- Sustituir la sección 3.2 por instrucciones para registrar la site key en Firebase App Check con el proveedor **reCAPTCHA Enterprise**.
- No pedir, copiar ni registrar una secret key. Incluir explícitamente:

```md
Para reCAPTCHA Enterprise no se registra una clave secreta en este procedimiento:
Firebase App Check usa la site key Enterprise y el repositorio solo recibe
`PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`.
```

- Mantener el comando `gh secret set PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`; ese secreto contiene la site key pública, no una secret key.
- No alterar las instrucciones de `FIREBASE_SERVICE_ACCOUNT` ni ningún valor de secreto.

En `docs/ci-y-despliegue.md`:

- Cambiar `clave pública de sitio de reCAPTCHA v3` por `site key pública de reCAPTCHA Enterprise`.
- Cambiar `proveedor reCAPTCHA v3` por `proveedor reCAPTCHA Enterprise`.
- Eliminar la instrucción:

```md
Firebase (App Check → reCAPTCHA v3 → *Secret key*)
```

- Sustituirla por el registro de la site key en `Firebase App Check → reCAPTCHA Enterprise`.
- Mantener únicamente nombres de variables y placeholders; nunca valores reales.

En `docs/hardening-2026-10-27.md:125-127`, reemplazar la referencia a `ReCaptchaV3Provider` por `ReCaptchaEnterpriseProvider` y eliminar cualquier número de línea obsoleto.

### Test completo, escrito antes del cambio

Crear `app/tests/unit/appCheckDocumentation.test.js` con:

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const root = new URL("../../../", import.meta.url);
const leer = (ruta) => readFileSync(new URL(ruta, root), "utf8");

const deploy = leer("docs/deploy-produccion.md");
const ci = leer("docs/ci-y-despliegue.md");
const hardening = leer("docs/hardening-2026-10-27.md");

describe("documentación de App Check", () => {
  it("documenta Enterprise y no conserva el proveedor v3", () => {
    for (const documento of [deploy, ci]) {
      expect(documento).toContain("reCAPTCHA Enterprise");
      expect(documento).toContain("ReCaptchaEnterpriseProvider");
      expect(documento).not.toContain("ReCaptchaV3Provider");
      expect(documento).not.toMatch(/reCAPTCHA\s+v3/i);
      expect(documento).not.toMatch(/app\/src\/lib\/firebase\.js:\d+(?:-\d+)?/);
    }

    expect(hardening).toContain("ReCaptchaEnterpriseProvider");
    expect(hardening).not.toContain("ReCaptchaV3Provider");
  });

  it("documenta la site key y elimina el flujo de secret key", () => {
    expect(deploy).toContain("PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY");
    expect(deploy).toContain("no se registra una clave secreta");
    expect(deploy).not.toMatch(/reCAPTCHA\s+v3/i);
    expect(ci).not.toMatch(/reCAPTCHA\s+v3/i);
    expect(ci).not.toMatch(/App Check\s*→\s*reCAPTCHA[^\\n]*secret key/i);
  });
});
```

### Verificación exacta

Antes de modificar la documentación, el test debe fallar por las referencias v3 existentes. Después:

```bash
cd app
npx --no-install vitest run tests/unit/appCheckDocumentation.test.js
```

Salida esperada:

```text
✓ tests/unit/appCheckDocumentation.test.js (2 tests)
Test Files  1 passed
Tests       2 passed
```

### Criterios de aceptación

- No aparece `ReCaptchaV3Provider` en `docs/`.
- No aparece una instrucción operativa para crear o registrar una clave reCAPTCHA v3.
- Ambos documentos operativos nombran `reCAPTCHA Enterprise` y `ReCaptchaEnterpriseProvider`.
- El procedimiento solo carga `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`.
- No se imprimen ni agregan valores de secretos.

## Tarea 2: Documentar la prueba local sin abrir la CSP de producción

### Archivos exactos

Modificar:

- `docs/ci-y-despliegue.md`

Crear:

- `app/tests/unit/localFormCspDocumentation.test.js`

No modificar:

- `app/firebase.json`

### Qué cambiar

Agregar junto a la sección de desarrollo local de `docs/ci-y-despliegue.md` una subsección como esta:

```md
### Probar el formulario localmente

No se agrega `localhost` a la CSP de producción de `/inscripcion/**`.
El formulario local se prueba con Astro Dev, que no aplica las cabeceras de Firebase
Hosting, pero conserva `PUBLIC_USAR_EMULADORES=true` y conecta con los emuladores.

Desde la raíz del repositorio:

```bash
make install
make build
```

En otra terminal:

```bash
make emuladores
```

Con los emuladores arriba, en otra terminal:

```bash
make seed
make dev
```

Abrir:

```text
http://localhost:4321/inscripcion/<feria-id>/
```

`make dev` sirve la app mediante Astro Dev y conecta Auth/Firestore a los emuladores.
No usar esta prueba para validar la CSP de producción ni agregar orígenes locales a
`app/firebase.json`.
```

Debe quedar explícito que:

- `make dev` usa el puerto `4321`.
- `make emuladores` usa los emuladores existentes.
- La CSP productiva de `/inscripcion/**` permanece sin `localhost` ni `127.0.0.1`.
- La prueba local se ejecuta por Astro Dev, no modificando Firebase Hosting.

### Test completo, escrito antes del cambio

Crear `app/tests/unit/localFormCspDocumentation.test.js` con:

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const root = new URL("../../../", import.meta.url);
const leer = (ruta) => readFileSync(new URL(ruta, root), "utf8");

const ci = leer("docs/ci-y-despliegue.md");
const firebase = JSON.parse(leer("app/firebase.json"));

describe("prueba local del formulario y CSP productiva", () => {
  it("documenta la ruta local por Astro Dev sin abrir la CSP productiva", () => {
    expect(ci).toContain("No se agrega `localhost` a la CSP de producción");
    expect(ci).toContain("make build");
    expect(ci).toContain("make emuladores");
    expect(ci).toContain("make seed");
    expect(ci).toContain("make dev");
    expect(ci).toContain("http://localhost:4321/inscripcion/<feria-id>/");
    expect(ci).toContain("app/firebase.json");
  });

  it("mantiene la CSP de /inscripcion/** sin orígenes locales", () => {
    const bloque = firebase.hosting.headers.find(
      (item) => item.source === "/inscripcion/**",
    );
    expect(bloque).toBeDefined();

    const csp = bloque.headers.find(
      (header) => header.key === "Content-Security-Policy",
    )?.value;

    expect(csp).toBeTruthy();
    expect(csp).not.toMatch(/https?:\/\/localhost(?::|\/)/);
    expect(csp).not.toMatch(/https?:\/\/127\.0\.0\.1(?::|\/)/);
  });
});
```

### Verificación exacta

```bash
cd app
npx --no-install vitest run tests/unit/localFormCspDocumentation.test.js
```

Salida esperada:

```text
✓ tests/unit/localFormCspDocumentation.test.js (2 tests)
Test Files  1 passed
Tests       2 passed
```

Además:

```bash
git diff --exit-code -- app/firebase.json
```

Salida esperada: ninguna; código de salida `0`.

### Criterios de aceptación

- `app/firebase.json` no aparece modificado.
- La CSP de `/inscripcion/**` no contiene `localhost` ni `127.0.0.1`.
- La documentación permite probar el formulario en `http://localhost:4321` mediante `make dev`.
- No se recomienda usar una CSP productiva ampliada para pruebas locales.

## Tarea 3: Verificación final y commit aislado

### Archivos exactos

Solo deben quedar modificados por esta tarea:

- `docs/deploy-produccion.md`
- `docs/ci-y-despliegue.md`
- `docs/hardening-2026-10-27.md`
- `app/tests/unit/appCheckDocumentation.test.js`
- `app/tests/unit/localFormCspDocumentation.test.js`

No incluir:

- `app/.env.example`
- `.worktrees/`
- `app/firebase.json`
- cualquier archivo de credenciales

### Test completo

Ejecutar la suite documental y la suite unitaria:

```bash
cd app
npx --no-install vitest run tests/unit/appCheckDocumentation.test.js tests/unit/localFormCspDocumentation.test.js
npm run test:unit
```

Verificaciones textuales:

```bash
cd ..
if rg -n -i 'ReCaptchaV3Provider|reCAPTCHA\s+v3|clave[^[:space:]]*[[:space:]]+de[[:space:]]+reCAPTCHA[^[:space:]]*[[:space:]]+v3' docs; then
  exit 1
else
  echo "OK: docs sin referencias operativas a reCAPTCHA v3"
fi
```

```bash
git diff --check
git diff --exit-code -- app/firebase.json
```

Salida esperada:

```text
OK: docs sin referencias operativas a reCAPTCHA v3
```

`git diff --check` y `git diff --exit-code -- app/firebase.json` deben terminar con código `0` y sin salida.

### Criterios de aceptación

- Todas las pruebas terminan con código `0`.
- El diff no contiene cambios en `app/firebase.json`.
- Se preservan los cambios ajenos ya existentes en `app/.env.example` y `.worktrees/`.
- Crear al menos un commit convencional, por ejemplo:

```bash
git add docs/deploy-produccion.md docs/ci-y-despliegue.md docs/hardening-2026-10-27.md \
  app/tests/unit/appCheckDocumentation.test.js \
  app/tests/unit/localFormCspDocumentation.test.js

git commit -m "docs(app-check): actualiza reCAPTCHA Enterprise y prueba local"
```

- No ejecutar `git push`, no publicar y no abrir PR.

## Fuera de alcance

- No modificar `app/firebase.json`.
- No modificar `app/src/lib/firebase.js` ni ningún código de producción.
- No cambiar la CSP de producción para permitir `localhost`.
- No registrar, rotar, imprimir ni leer claves, tokens, certificados, `.env` o archivos SOPS.
- No cambiar el workflow de CI, Firebase Hosting, reglas de Firestore, dependencias ni configuración de Coolify.
- No publicar, hacer push, abrir PR ni fusionar ramas.

PLAN_LISTO
## Diagnóstico

- `app/src/lib/firebase.js:4` importa `ReCaptchaEnterpriseProvider`; `app/src/lib/firebase.js:72-85` inicializa App Check con Enterprise.
- `docs/deploy-produccion.md:3-5,113-146` todavía exige reCAPTCHA v3, cita `ReCaptchaV3Provider`, prohíbe Enterprise y solicita una `secret key`.
- `docs/ci-y-despliegue.md:211-243` repite la instrucción v3 y el paso obsoleto de registrar una clave secreta.
- `docs/hardening-2026-10-27.md:124-127` conserva una referencia factual obsoleta a `ReCaptchaV3Provider`.
- `app/firebase.json:105-109` contiene la CSP de producción para `/inscripcion/**` sin `localhost`. Las CSP de rutas autenticadas sí incluyen localhost en `app/firebase.json:151-159`.
- El modo local existente está definido por `Makefile:80-84`: `make build`, `make emuladores` y `make dev`; `app/package.json:7-8` fuerza `PUBLIC_USAR_EMULADORES=true`.
- Las revisiones previas no dejan defectos pendientes aplicables: `revision-3.md:11-23` pidió evidencias adicionales y `revision-4.md:3-12` registra su corrección.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección documental y de verificación de configuración; no introduce colaboración entre objetos ni lógica que justifique un patrón de diseño.

## Tarea 1: Alinear App Check con reCAPTCHA Enterprise

### Archivos exactos

Modificar:

- `docs/deploy-produccion.md`
- `docs/ci-y-despliegue.md`
- `docs/hardening-2026-10-27.md`

Crear:

- `app/tests/unit/appCheckDocumentation.test.js`

### Qué cambiar

En `docs/deploy-produccion.md`:

- Sustituir toda mención operativa a “reCAPTCHA v3” por “reCAPTCHA Enterprise”.
- Cambiar el título de la sección 3 a:

```md
## 3. Registrar la site key de reCAPTCHA Enterprise para App Check (proyecto `ferias-graneros`)
```

- Referir el proveedor como `ReCaptchaEnterpriseProvider` y el archivo como `app/src/lib/firebase.js`, sin citas de línea como `:84-85`.
- Reemplazar la tabla de tipo de clave por:

```md
| Tipo | **reCAPTCHA Enterprise** |
```

- Eliminar completamente la prohibición “NO una clave Enterprise”.
- Cambiar el texto de “dos valores” para indicar que el procedimiento usa la site key Enterprise.
- Sustituir la sección 3.2 por instrucciones para registrar la site key en Firebase App Check con el proveedor **reCAPTCHA Enterprise**.
- No pedir, copiar ni registrar una secret key. Incluir explícitamente:

```md
Para reCAPTCHA Enterprise no se registra una clave secreta en este procedimiento:
Firebase App Check usa la site key Enterprise y el repositorio solo recibe
`PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`.
```

- Mantener el comando `gh secret set PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`; ese secreto contiene la site key pública, no una secret key.
- No alterar las instrucciones de `FIREBASE_SERVICE_ACCOUNT` ni ningún valor de secreto.

En `docs/ci-y-despliegue.md`:

- Cambiar `clave pública de sitio de reCAPTCHA v3` por `site key pública de reCAPTCHA Enterprise`.
- Cambiar `proveedor reCAPTCHA v3` por `proveedor reCAPTCHA Enterprise`.
- Eliminar la instrucción:

```md
Firebase (App Check → reCAPTCHA v3 → *Secret key*)
```

- Sustituirla por el registro de la site key en `Firebase App Check → reCAPTCHA Enterprise`.
- Mantener únicamente nombres de variables y placeholders; nunca valores reales.

En `docs/hardening-2026-10-27.md:125-127`, reemplazar la referencia a `ReCaptchaV3Provider` por `ReCaptchaEnterpriseProvider` y eliminar cualquier número de línea obsoleto.

### Test completo, escrito antes del cambio

Crear `app/tests/unit/appCheckDocumentation.test.js` con:

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const root = new URL("../../../", import.meta.url);
const leer = (ruta) => readFileSync(new URL(ruta, root), "utf8");

const deploy = leer("docs/deploy-produccion.md");
const ci = leer("docs/ci-y-despliegue.md");
const hardening = leer("docs/hardening-2026-10-27.md");

describe("documentación de App Check", () => {
  it("documenta Enterprise y no conserva el proveedor v3", () => {
    for (const documento of [deploy, ci]) {
      expect(documento).toContain("reCAPTCHA Enterprise");
      expect(documento).toContain("ReCaptchaEnterpriseProvider");
      expect(documento).not.toContain("ReCaptchaV3Provider");
      expect(documento).not.toMatch(/reCAPTCHA\s+v3/i);
      expect(documento).not.toMatch(/app\/src\/lib\/firebase\.js:\d+(?:-\d+)?/);
    }

    expect(hardening).toContain("ReCaptchaEnterpriseProvider");
    expect(hardening).not.toContain("ReCaptchaV3Provider");
  });

  it("documenta la site key y elimina el flujo de secret key", () => {
    expect(deploy).toContain("PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY");
    expect(deploy).toContain("no se registra una clave secreta");
    expect(deploy).not.toMatch(/reCAPTCHA\s+v3/i);
    expect(ci).not.toMatch(/reCAPTCHA\s+v3/i);
    expect(ci).not.toMatch(/App Check\s*→\s*reCAPTCHA[^\\n]*secret key/i);
  });
});
```

### Verificación exacta

Antes de modificar la documentación, el test debe fallar por las referencias v3 existentes. Después:

```bash
cd app
npx --no-install vitest run tests/unit/appCheckDocumentation.test.js
```

Salida esperada:

```text
✓ tests/unit/appCheckDocumentation.test.js (2 tests)
Test Files  1 passed
Tests       2 passed
```

### Criterios de aceptación

- No aparece `ReCaptchaV3Provider` en `docs/`.
- No aparece una instrucción operativa para crear o registrar una clave reCAPTCHA v3.
- Ambos documentos operativos nombran `reCAPTCHA Enterprise` y `ReCaptchaEnterpriseProvider`.
- El procedimiento solo carga `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`.
- No se imprimen ni agregan valores de secretos.

## Tarea 2: Documentar la prueba local sin abrir la CSP de producción

### Archivos exactos

Modificar:

- `docs/ci-y-despliegue.md`

Crear:

- `app/tests/unit/localFormCspDocumentation.test.js`

No modificar:

- `app/firebase.json`

### Qué cambiar

Agregar junto a la sección de desarrollo local de `docs/ci-y-despliegue.md` una subsección como esta:

```md
### Probar el formulario localmente

No se agrega `localhost` a la CSP de producción de `/inscripcion/**`.
El formulario local se prueba con Astro Dev, que no aplica las cabeceras de Firebase
Hosting, pero conserva `PUBLIC_USAR_EMULADORES=true` y conecta con los emuladores.

Desde la raíz del repositorio:

```bash
make install
make build
```

En otra terminal:

```bash
make emuladores
```

Con los emuladores arriba, en otra terminal:

```bash
make seed
make dev
```

Abrir:

```text
http://localhost:4321/inscripcion/<feria-id>/
```

`make dev` sirve la app mediante Astro Dev y conecta Auth/Firestore a los emuladores.
No usar esta prueba para validar la CSP de producción ni agregar orígenes locales a
`app/firebase.json`.
```

Debe quedar explícito que:

- `make dev` usa el puerto `4321`.
- `make emuladores` usa los emuladores existentes.
- La CSP productiva de `/inscripcion/**` permanece sin `localhost` ni `127.0.0.1`.
- La prueba local se ejecuta por Astro Dev, no modificando Firebase Hosting.

### Test completo, escrito antes del cambio

Crear `app/tests/unit/localFormCspDocumentation.test.js` con:

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const root = new URL("../../../", import.meta.url);
const leer = (ruta) => readFileSync(new URL(ruta, root), "utf8");

const ci = leer("docs/ci-y-despliegue.md");
const firebase = JSON.parse(leer("app/firebase.json"));

describe("prueba local del formulario y CSP productiva", () => {
  it("documenta la ruta local por Astro Dev sin abrir la CSP productiva", () => {
    expect(ci).toContain("No se agrega `localhost` a la CSP de producción");
    expect(ci).toContain("make build");
    expect(ci).toContain("make emuladores");
    expect(ci).toContain("make seed");
    expect(ci).toContain("make dev");
    expect(ci).toContain("http://localhost:4321/inscripcion/<feria-id>/");
    expect(ci).toContain("app/firebase.json");
  });

  it("mantiene la CSP de /inscripcion/** sin orígenes locales", () => {
    const bloque = firebase.hosting.headers.find(
      (item) => item.source === "/inscripcion/**",
    );
    expect(bloque).toBeDefined();

    const csp = bloque.headers.find(
      (header) => header.key === "Content-Security-Policy",
    )?.value;

    expect(csp).toBeTruthy();
    expect(csp).not.toMatch(/https?:\/\/localhost(?::|\/)/);
    expect(csp).not.toMatch(/https?:\/\/127\.0\.0\.1(?::|\/)/);
  });
});
```

### Verificación exacta

```bash
cd app
npx --no-install vitest run tests/unit/localFormCspDocumentation.test.js
```

Salida esperada:

```text
✓ tests/unit/localFormCspDocumentation.test.js (2 tests)
Test Files  1 passed
Tests       2 passed
```

Además:

```bash
git diff --exit-code -- app/firebase.json
```

Salida esperada: ninguna; código de salida `0`.

### Criterios de aceptación

- `app/firebase.json` no aparece modificado.
- La CSP de `/inscripcion/**` no contiene `localhost` ni `127.0.0.1`.
- La documentación permite probar el formulario en `http://localhost:4321` mediante `make dev`.
- No se recomienda usar una CSP productiva ampliada para pruebas locales.

## Tarea 3: Verificación final y commit aislado

### Archivos exactos

Solo deben quedar modificados por esta tarea:

- `docs/deploy-produccion.md`
- `docs/ci-y-despliegue.md`
- `docs/hardening-2026-10-27.md`
- `app/tests/unit/appCheckDocumentation.test.js`
- `app/tests/unit/localFormCspDocumentation.test.js`

No incluir:

- `app/.env.example`
- `.worktrees/`
- `app/firebase.json`
- cualquier archivo de credenciales

### Test completo

Ejecutar la suite documental y la suite unitaria:

```bash
cd app
npx --no-install vitest run tests/unit/appCheckDocumentation.test.js tests/unit/localFormCspDocumentation.test.js
npm run test:unit
```

Verificaciones textuales:

```bash
cd ..
if rg -n -i 'ReCaptchaV3Provider|reCAPTCHA\s+v3|clave[^[:space:]]*[[:space:]]+de[[:space:]]+reCAPTCHA[^[:space:]]*[[:space:]]+v3' docs; then
  exit 1
else
  echo "OK: docs sin referencias operativas a reCAPTCHA v3"
fi
```

```bash
git diff --check
git diff --exit-code -- app/firebase.json
```

Salida esperada:

```text
OK: docs sin referencias operativas a reCAPTCHA v3
```

`git diff --check` y `git diff --exit-code -- app/firebase.json` deben terminar con código `0` y sin salida.

### Criterios de aceptación

- Todas las pruebas terminan con código `0`.
- El diff no contiene cambios en `app/firebase.json`.
- Se preservan los cambios ajenos ya existentes en `app/.env.example` y `.worktrees/`.
- Crear al menos un commit convencional, por ejemplo:

```bash
git add docs/deploy-produccion.md docs/ci-y-despliegue.md docs/hardening-2026-10-27.md \
  app/tests/unit/appCheckDocumentation.test.js \
  app/tests/unit/localFormCspDocumentation.test.js

git commit -m "docs(app-check): actualiza reCAPTCHA Enterprise y prueba local"
```

- No ejecutar `git push`, no publicar y no abrir PR.

## Fuera de alcance

- No modificar `app/firebase.json`.
- No modificar `app/src/lib/firebase.js` ni ningún código de producción.
- No cambiar la CSP de producción para permitir `localhost`.
- No registrar, rotar, imprimir ni leer claves, tokens, certificados, `.env` o archivos SOPS.
- No cambiar el workflow de CI, Firebase Hosting, reglas de Firestore, dependencias ni configuración de Coolify.
- No publicar, hacer push, abrir PR ni fusionar ramas.

PLAN_LISTO
