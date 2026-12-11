# Plan: Pruebas E2E Playwright del flujo completo de ferias (venta-puestos)

Slug: `vp-e2e-flujo`. Base: la rama de integración que produce `integracion-front` (`release/ferias-front-20261106`,
worktree `/home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106`). El constructor crea su worktree desde ese
HEAD: `git -C /home/cesar/Dev/muni/venta-puestos worktree add -b test/e2e-flujo-20261107 /home/cesar/Dev/muni/.worktrees/vp-e2e-flujo-20261107 release/ferias-front-20261106`
(si la rama aún no existe, detenerse y reportar). `sesion tomar` al empezar, `sesion soltar` al terminar; antes de
operaciones destructivas `git -C <wt> rev-parse --show-toplevel` debe dar el worktree nuevo. Sin push, PR ni deploy.

## Instrucciones al constructor
- Registrar cada verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-e2e-flujo <N|final> [--rojo] '<cmd>'`.
- Commits `git commit --only -- <rutas>` (archivos nuevos: `git add` de esas rutas exactas antes), mensajes en español,
  convencionales, sin atribución a IA. Versiones exactas con `npm view` (nunca `latest` ni rangos).
- Todo vive en `app/e2e/` (excluido de vitest: `vitest.config.mjs` solo incluye `tests/`; comprobarlo). No tocar `src/`,
  `functions/` ni `firestore.rules`: si un selector no existe, el test se adapta al texto real (grep del componente); si
  falta un `aria-label` imprescindible, reportarlo en lugar de editar la UI.
- Entorno propio, **no** el 8380 ni 8761/8762/8766 (demo) ni 8181/9199: bloque **87xx/97xx**, comprobado libre con
  `ss -ltn` (9749 está ocupado: no usar): Firestore 8741 (ws 9741), Auth 8742, Functions 8743, hub 8744, logging 8745,
  front 8746, API Laravel simulada 8747. Candado propio `/tmp/claude-1000/emulador-vp-e2e.lock` (flock durante toda la
  corrida) y además `flock /tmp/claude-1000/emulador-ferias.lock` solo al levantar emuladores con
  `firebase-tools@15.34.0`. `export JAVA_TOOL_OPTIONS=-Xmx1g`. Proyecto `demo-venta-puestos`, sin credenciales reales
  (abortar si `GOOGLE_APPLICATION_CREDENTIALS` está definida). Configs temporales fuera del repo en
  `/tmp/claude-1000/vp-e2e-flujo/`.
- Reutilizar del worktree `/home/cesar/Dev/muni/.worktrees/vp-demo-20261106` (rama `demo/claude-video-funcionalidades-20261106`,
  no integrada; copiar el patrón, **no** mergearla): `demo/entorno/arrancar.sh` (candado con `flock` en proceso
  `sleep infinity`, espera con curl, trap de limpieza) y `seed/lib/demoFuncionalidades.mjs` (elenco sintético: marta
  admin, tomas devs, paula vendedora, rodrigo alcalde; RUT 99.xxx con `rutSintetico`; emails `@ejemplo.invalid`).
  Leer con `git -C <wt> show demo/claude-video-funcionalidades-20261106:<ruta>`.
- Playwright no está en el repo: agregar a `app/package.json` devDependencies `@playwright/test` con versión exacta
  cuyo chromium ya esté en `~/.cache/ms-playwright` (comprobar con `ls`; sin descargas innecesarias). axe: se inyecta
  `axe-core` (ya está 4.14.0) con `page.addScriptTag({ path: require.resolve("axe-core") })`; no se agrega
  `@axe-core/playwright`. Script `"test:e2e": "playwright test -c e2e/playwright.config.mjs"`.
- Build para el E2E: `PUBLIC_USAR_EMULADORES=true PUBLIC_EMULADOR_FIRESTORE_PORT=8741 PUBLIC_EMULADOR_AUTH_PORT=8742
  PUBLIC_EMULADOR_FUNCTIONS_PORT=8743 PUBLIC_API_FERIAS_URL=http://127.0.0.1:8747 PUBLIC_VENTAS_SERVIDOR=true
  PUBLIC_FIREBASE_PROJECT_ID=demo-venta-puestos npx astro build` y `astro preview --host 127.0.0.1 --port 8746`
  (las `PUBLIC_*` se fijan al compilar; salida a un `outDir` temporal para no pisar `dist`).

## Diagnóstico
- `app/package.json:11-14`: sin Playwright; `test:unit` = `vitest run tests/unit`; axe solo en jsdom con
  `color-contrast` apagado (`app/tests/helpers/axe.js:5-7`). En navegador real el contraste sí se mide: el E2E lo cubre.
- Puertos del cliente: Firestore/Auth `app/src/lib/firebase.js:68-69,98`; Functions
  `app/src/lib/ventaServidorCliente.js:15` (`PUBLIC_EMULADOR_FUNCTIONS_PORT`, defecto 5155); API pública
  `app/src/lib/apiFerias.js:45,78` (`PUBLIC_API_FERIAS_URL`, `POST /api/v1/inscripciones/{feriaId}`); venta en servidor
  solo con `feria.ventaServidor === true` y `PUBLIC_VENTAS_SERVIDOR=true`.
- Matriz final: `app/src/lib/matrizOficialNov2026.js:22-39` (rama matriz-final; montos
  `[La Compañía, Graneros, Público General]`; Molino Sur 1–157 = 74.000/111.000/148.000; Estacionamientos Público
  General = `null`); «Otra Comuna» debe resolver a «Público General» (`ventaForm.js:80-90`, `inscripcion.js:163-191`).
- Sin permiso: `aria-disabled` en `GestionPuestos.jsx:1308`, `DetalleInscrito.jsx`, `VoucherModal.jsx` (rama permisos);
  el clic no muta y muestra el motivo.
- Páginas en `app/src/pages/`: `index`, `inscripcion`, `inscritos`, `gestion-puestos`, `dashboard`, `historial`,
  `usuarios`, `presentacion` y `reportes` (tras la integración).
- Existe E2E previo solo en la rama de video (`demo/`, demo-engine sobre Playwright, puertos 8761/8762/8766, seed
  determinista); no hay E2E en la base. Se reutiliza su patrón de arranque y semilla.
- Laravel (`/home/cesar/Dev/muni/.worktrees/api-integracion-20261106`) no se levanta: requiere PHP 8.5, DB y correo; el
  frente de este plan es el front. La API se simula con servidor Node propio (`app/e2e/apiSimulada.mjs`, puerto 8747, CORS
  al origen 8746) que implementa el contrato de `apiFerias.js` y el canónico
  (`docs/CONTRATO-CANONICO-FERIA-VENTA-LARAVEL-2026-11-06.md`); el constructor los lee enteros antes de escribirla. Se
  eligió servidor y no `page.route` porque así se ejercita CORS y las cabeceras reales.

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**, son specs lineales con helpers de login/axe/captura; no hay
  variación de comportamiento que encapsular.

## Tarea 1 — Infraestructura: Playwright, entorno y humo
Archivos: `app/package.json` (+ lock), `app/e2e/playwright.config.mjs`, `app/e2e/entorno/{arrancar.sh,detener.sh,config.mjs}`,
`app/e2e/apiSimulada.mjs`, `app/e2e/humo.spec.mjs`, `app/.gitignore` (+`e2e/.run`, `e2e/salida`).
- `config.mjs` exporta `PUERTOS = { fs: 8741, ws: 9741, auth: 8742, fn: 8743, hub: 8744, log: 8745, front: 8746, api: 8747 }`.
- `arrancar.sh`: valida puertos libres, toma candado, escribe config temporal (copia de `app/firebase.test.json` con
  esos puertos, `host 127.0.0.1`, reglas y `functions.source` absolutos; `ui` desactivada), levanta
  `emulators:start --only auth,firestore,functions`, compila y sirve el front, arranca `apiSimulada.mjs`, siembra
  (Tarea 2), espera con curl y deja los PID en `e2e/.run/`. `detener.sh` lo baja todo y suelta el candado.
- `playwright.config.mjs`: `testDir: "."`, `workers: 1`, `fullyParallel: false`, `retries: 0`, `baseURL
  http://127.0.0.1:8746`, proyectos `escritorio` (1280x800) y `movil` (Pixel 7), `outputDir: "salida"`.

Test (`app/e2e/humo.spec.mjs`):
```js
import { test, expect } from "@playwright/test";
import { PUERTOS } from "./entorno/config.mjs";

test("el entorno E2E está en los puertos propios y la API simulada responde con CORS", async ({ request }) => {
  expect(Object.values(PUERTOS).every((p) => p >= 8700 && p <= 9799 && p !== 9749)).toBe(true);
  const fs = await request.get(`http://127.0.0.1:${PUERTOS.fs}/`);
  expect(fs.ok()).toBe(true);
  const opciones = await request.fetch(`http://127.0.0.1:${PUERTOS.api}/api/v1/inscripciones/x`, {
    method: "OPTIONS",
    headers: { Origin: `http://127.0.0.1:${PUERTOS.front}`, "Access-Control-Request-Method": "POST" },
  });
  expect(opciones.headers()["access-control-allow-origin"]).toBe(`http://127.0.0.1:${PUERTOS.front}`);
});

test("el front compilado carga en español", async ({ page }) => {
  await page.goto("/");
  await expect(page.locator("html")).toHaveAttribute("lang", "es");
});
```
Verificación:
- Rojo (antes de crear nada): `… 1 --rojo 'cd app && npx playwright test -c e2e/playwright.config.mjs e2e/humo.spec.mjs'` → falla.
- Verde: `… 1 'cd app && bash e2e/entorno/arrancar.sh && npx playwright test -c e2e/playwright.config.mjs e2e/humo.spec.mjs; r=$?; bash e2e/entorno/detener.sh; exit $r'` → 4 passed (2 tests x 2 proyectos).

Criterios: tras `detener.sh`, `ss -ltn` sin puertos 87xx/97xx propios y sin procesos java; candado liberado.

## Tarea 2 — Semilla, sesión y helpers (axe, capturas, tema)
Archivos: `app/e2e/semilla/{elenco.mjs,sembrar.mjs,consultas.mjs}`, `app/e2e/ayudas.mjs`, `app/e2e/ayudas.spec.mjs`.
- `sembrar.mjs` (Admin SDK contra emuladores con `FIRESTORE_EMULATOR_HOST`/`FIREBASE_AUTH_EMULATOR_HOST`; la dependencia
  `firebase-admin` ya existe en `app/functions`: se importa de ahí, sin agregar otra): usuarios Auth + doc de usuario con
  el esquema real (leer `app/src/lib/authAdmin.js` y `permisos.js`): `admin` con todos los permisos, `adminSinVentas`
  (sin `ventas`), `vendedor` con la feria asignada, `alcalde`, `devs`; feria «Feria E2E» (`ventaServidor:false`) y
  «Feria E2E Servidor» (`ventaServidor:true`), matriz `FILAS_MATRIZ_OFICIAL`, sector Molino Sur, puestos 1-20,
  formulario **sin feria** con preguntas dinámicas (una `select` y una de texto obligatoria) y catálogo de comunas.
  Datos 100 % sintéticos.
- `consultas.mjs` exporta `leerVentas()` y `leerHistorial()` (Admin SDK sobre el emulador; nombres de colección según `src/lib/`).
- `ayudas.mjs` exporta `entrar(page, clave)` (login por UI contra Auth emulator en cada test: la sesión vive en
  IndexedDB), `axe(page, nombre)` (inyecta axe-core, `runOnly` wcag2a/2aa/21a/21aa/22aa, **con** color-contrast; lanza
  con `id: selector` por violación), y `variantes(page, nombre, fn)` que ejecuta `fn` en claro y oscuro con
  `page.emulateMedia({ colorScheme })` y guarda `e2e/salida/capturas/<proyecto>/<nombre>-<claro|oscuro>.png`.

Test (`app/e2e/ayudas.spec.mjs`):
```js
import { test, expect } from "@playwright/test";
import { existsSync } from "node:fs";
import { axe, variantes, entrar } from "./ayudas.mjs";

test("axe falla con una violación real y pasa con una página limpia", async ({ page }) => {
  await page.setContent('<html lang="es"><head><title>t</title></head><body><main><h1>Ok</h1><img src="data:image/gif;base64,R0lGODlhAQABAAAAACw="></main></body></html>');
  await expect(axe(page, "sin-alt")).rejects.toThrow(/image-alt/);
  await page.setContent('<html lang="es"><head><title>t</title></head><body><main><h1>Ok</h1></main></body></html>');
  await axe(page, "limpia");
});

test("variantes guarda capturas en claro y oscuro", async ({ page }, info) => {
  await page.setContent('<html lang="es"><head><title>t</title></head><body><main><h1>Ok</h1></main></body></html>');
  await variantes(page, "humo-variantes", async () => {});
  for (const t of ["claro", "oscuro"]) {
    expect(existsSync(`e2e/salida/capturas/${info.project.name}/humo-variantes-${t}.png`)).toBe(true);
  }
});

test("el elenco sembrado inicia sesión (admin)", async ({ page }) => {
  await entrar(page, "admin");
  await expect(page.getByRole("link", { name: /inscritos/i }).first()).toBeVisible();
});
```
Verificación: rojo (sin `ayudas.mjs`) falla; verde con entorno arriba → 6 passed.

## Tarea 3 — Forastero se inscribe (formulario sin feria) y admin gestiona inscritos
Archivo: `app/e2e/inscripcion-admin.spec.mjs`. La API simulada responde 201 `{ id, estado: "pendiente" }` y el rechazo de
Graneros según el contrato canónico; el cliente además bloquea Graneros (texto: «solo para personas que no viven en Graneros»).
```js
import { test, expect } from "@playwright/test";
import { entrar, axe, variantes } from "./ayudas.mjs";

test.describe.configure({ mode: "serial" });

test("forastero se inscribe sin feria: comuna autocompletada y preguntas dinámicas", async ({ page }) => {
  await page.goto("/inscripcion");
  await variantes(page, "inscripcion-sin-feria", async () => { await axe(page, "inscripcion-sin-feria"); });
  await page.getByLabel(/^rut/i).fill("99.000.001-K");        // sintético, DV válido (calcular con rutSintetico)
  await page.getByLabel(/nombre/i).first().fill("Carlos Mena E2E");
  await page.getByLabel(/comuna/i).fill("Ren");
  await page.getByRole("option", { name: "Rengo" }).click();
  await expect(page.getByLabel(/comuna/i)).toHaveValue("Rengo");
  await page.getByLabel(/rubro/i).selectOption({ index: 1 });           // pregunta dinámica 1 (select)
  await page.getByLabel(/qué productos/i).fill("Verduras");             // pregunta dinámica 2 (texto obligatorio)
  await page.getByRole("checkbox", { name: /acepto/i }).check();
  const [req] = await Promise.all([
    page.waitForRequest((r) => r.url().includes("/api/v1/inscripciones/") && r.method() === "POST"),
    page.getByRole("button", { name: /enviar|inscribir/i }).click(),
  ]);
  expect(req.postDataJSON().comunaOrigen).toBe("Rengo");
  await expect(page.getByRole("status").or(page.getByRole("alert"))).toContainText(/recib|inscri/i);
});

test("Graneros es rechazado en el formulario sin feria", async ({ page }) => {
  await page.goto("/inscripcion");
  await page.getByLabel(/comuna/i).fill("Graneros");
  await expect(page.getByText(/solo para personas que no viven en Graneros/i)).toBeVisible();
  const posts = [];
  page.on("request", (r) => { if (r.method() === "POST" && r.url().includes("/api/v1/")) posts.push(r.url()); });
  await page.getByRole("button", { name: /enviar|inscribir/i }).click();
  expect(posts).toHaveLength(0);                                        // no sale ninguna inscripción
});

test("admin ve al inscrito (RUT parcial), lo vincula y le asigna puesto", async ({ page }, info) => {
  test.skip(info.project.name === "movil", "la administración se prueba en escritorio");
  await entrar(page, "admin");
  await page.goto("/inscritos");
  await variantes(page, "inscritos", async () => { await axe(page, "inscritos"); });
  await expect(page.getByText("Carlos Mena E2E")).toBeVisible();
  await expect(page.getByText(/99\.000\.\*\*\*-K/)).toBeVisible();
  await expect(page.getByText("99.000.001-K")).toHaveCount(0);
  await page.getByText("Carlos Mena E2E").click();
  await page.getByRole("button", { name: /vincular/i }).click();
  await page.getByRole("option", { name: /Feria E2E$/ }).click();
  await page.goto("/gestion-puestos");
  await page.getByRole("button", { name: /puesto 1\b/i }).click();
  await page.getByRole("button", { name: /asignar/i }).click();
  await expect(page.getByRole("status")).toContainText(/asignad/i);
});
```
Los nombres accesibles exactos se ajustan leyendo `FormularioInscripcion.jsx`, `Inscritos.jsx`, `DetalleInscrito.jsx` y
`GestionPuestos.jsx`; la semántica de cada aserción no cambia (comuna → `comunaOrigen` en el POST, Graneros sin POST y
con el texto del contrato, RUT parcial en pantalla, puesto asignado).
Verificación: rojo antes de implementar los helpers/semilla faltantes; verde → 5 passed (2 públicos x 2 proyectos + 1 admin en escritorio; el de móvil queda skipped).

## Tarea 4 — Venta en terreno (matriz de 3 columnas) y comprobante
Archivo: `app/e2e/venta.spec.mjs`. Cubre modo navegador (feria `ventaServidor:false`) y modo función (`ventaServidor:true`).
```js
import { test, expect } from "@playwright/test";
import { entrar, axe, variantes } from "./ayudas.mjs";
import { leerVentas } from "./semilla/consultas.mjs";
import { FILAS_MATRIZ_OFICIAL } from "../src/lib/matrizOficialNov2026.js";

const PUBLICO = FILAS_MATRIZ_OFICIAL[0].montos[2];                 // 148000, Molino Sur 1–157
const monto = (n) => new Intl.NumberFormat("es-CL", { style: "currency", currency: "CLP" }).format(n).replace(/\s/g, " ");

for (const modo of [{ feria: "Feria E2E", servidor: false }, { feria: "Feria E2E Servidor", servidor: true }]) {
  test(`vendedor vende (${modo.servidor ? "ventaServidor" : "navegador"}): «Otra Comuna» cobra Público General`, async ({ page }) => {
    await entrar(page, "vendedor");
    await page.goto("/gestion-puestos");
    await page.getByRole("combobox", { name: /feria/i }).selectOption({ label: modo.feria });
    const llamadas = [];
    page.on("request", (r) => { if (/registrarVenta/.test(r.url())) llamadas.push(r.url()); });
    await page.getByRole("button", { name: /puesto 5\b/i }).click();
    await page.getByLabel(/procedencia/i).selectOption("Otra Comuna");
    await page.getByLabel(/comuna de origen/i).fill("Rengo");
    await page.getByLabel(/^rut/i).fill("99.000.002-8");
    await page.getByLabel(/nombre/i).first().fill("Vecino Venta E2E");
    await expect(page.getByText(monto(PUBLICO)).first()).toBeVisible();   // el monto mostrado antes de vender
    await variantes(page, `venta-${modo.servidor ? "servidor" : "navegador"}`, async () => { await axe(page, "venta"); });
    await page.getByRole("button", { name: /registrar venta|vender/i }).click();
    const comprobante = page.getByRole("dialog", { name: /comprobante|voucher/i });
    await expect(comprobante).toBeVisible();
    await expect(comprobante).toContainText(monto(PUBLICO));
    expect(llamadas.length > 0).toBe(modo.servidor);                       // la función solo se invoca en modo servidor
    await axe(page, "comprobante");
    await page.keyboard.press("Escape");
    await expect(page.getByRole("dialog")).toHaveCount(0);
    const venta = (await leerVentas()).find((v) => v.nombre === "Vecino Venta E2E" && v.feriaNombre === modo.feria);
    expect(venta.monto).toBe(PUBLICO);
    expect(venta.procedencia).toBe("Público General");                     // equivalencia Otra Comuna → Público General
  });
}

test("la matriz muestra las tres columnas con los montos oficiales", async ({ page }, info) => {
  test.skip(info.project.name === "movil", "la matriz se administra en escritorio");
  await entrar(page, "admin");
  await page.goto("/gestion-puestos");
  await page.getByRole("button", { name: /matriz|precios/i }).click();
  for (const m of FILAS_MATRIZ_OFICIAL[0].montos) await expect(page.getByText(monto(m)).first()).toBeVisible();
  await axe(page, "matriz");
});
```
Si la feria servidor registra marca de origen (leer `app/functions/src` de `registrarVenta`), se agrega la aserción sobre
ese campo en el modo servidor y su ausencia en el modo navegador.
Verificación: rojo antes de sembrar la feria servidor; verde → 5 passed (2 ventas x 2 proyectos + matriz en escritorio).

## Tarea 5 — Permisos, bitácora y reporte por sector
Archivo: `app/e2e/zz-permisos-bitacora-reporte.spec.mjs` (el prefijo `zz-` ordena el archivo después de inscripción y venta).
```js
import { test, expect } from "@playwright/test";
import { entrar, axe, variantes } from "./ayudas.mjs";
import { leerVentas } from "./semilla/consultas.mjs";

test("admin sin permiso ventas ve el motivo (aria-disabled) y no puede vender", async ({ page }) => {
  const antes = (await leerVentas()).length;
  await entrar(page, "adminSinVentas");
  await page.goto("/gestion-puestos");
  const boton = page.getByRole("button", { name: /vender|registrar venta/i }).first();
  await expect(boton).toHaveAttribute("aria-disabled", "true");
  await boton.click();
  await expect(page.getByRole("status").or(page.getByRole("alert"))).toContainText(/permiso/i);
  expect((await leerVentas()).length).toBe(antes);
  await variantes(page, "sin-permiso", async () => { await axe(page, "sin-permiso"); });
});

test("alcalde es de solo lectura", async ({ page }) => {
  await entrar(page, "alcalde");
  await page.goto("/gestion-puestos");
  await expect(page.getByRole("button", { name: /vender|registrar venta|asignar|liberar/i }).first()).toHaveAttribute("aria-disabled", "true");
  await page.goto("/usuarios");
  await expect(page.getByRole("button", { name: /crear usuario|eliminar/i })).toHaveCount(0);
  await axe(page, "alcalde");
});

test("la bitácora muestra los eventos (asignación y venta) sin RUT completo", async ({ page }, info) => {
  test.skip(info.project.name === "movil", "los eventos nacen en la corrida de escritorio");
  await entrar(page, "admin");
  await page.goto("/historial");
  for (const t of [/asign/i, /venta/i]) await expect(page.getByText(t).first()).toBeVisible();
  await expect(page.getByText(/99\.00\d\.\d{3}-[\dK]/)).toHaveCount(0);
  await variantes(page, "historial", async () => { await axe(page, "historial"); });
});

test("el reporte por sector cuadra con las ventas registradas", async ({ page }, info) => {
  test.skip(info.project.name === "movil", "los reportes se leen en escritorio");
  const ventas = (await leerVentas()).filter((v) => v.sector === "Molino Sur");
  const total = ventas.reduce((s, v) => s + v.monto, 0);
  await entrar(page, "admin");
  await page.goto("/reportes");
  const fila = page.getByRole("row", { name: /Molino Sur/i });
  await expect(fila).toContainText(new Intl.NumberFormat("es-CL").format(total));
  await expect(fila).toContainText(String(ventas.length));
  await variantes(page, "reportes", async () => { await axe(page, "reportes"); });
});
```
Verificación: rojo con la semilla sin el usuario `adminSinVentas`; verde → 6 passed (2 permisos x 2 proyectos + bitácora y reporte en escritorio; los de móvil skipped).

## Tarea 6 — Verificación final
Con entorno arriba bajo ambos candados: `cd app && npm run test:e2e` → 0 fallos; capturas en
`app/e2e/salida/capturas/{escritorio,movil}/*-{claro,oscuro}.png` (≥ 1 por pantalla: inscripción, inscritos, venta,
comprobante, matriz, sin-permiso, alcalde, historial, reportes) y **cero violaciones axe** en todas (si hay una real
de la app no se silencia: se reporta con selector y se deja `test.fail` documentado). Luego `bash e2e/entorno/detener.sh`
y comprobar con `ss -ltn` que no queda nada en 87xx/97xx ni java propio.
Después, desde `app/`: `npm run test:unit`, `npm run test:funciones` (bajo `flock /tmp/claude-1000/emulador-ferias.lock`,
puertos libres como en `emu-exec.sh`), comparación de reglas contra la línea base de `integracion-front` (sin fallos
nuevos), `npm run build`; desde la raíz `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (salida 1 =
hallazgo alto, se corrige). Confirmar que `git status` no incluye `e2e/salida`, `e2e/.run` ni capturas y que no hay PII
real ni credenciales en el diff.

## Fuera de alcance
- Levantar Laravel real (siguiente fase con contenedor PHP 8.5 + DB; aquí la API es simulada y fiel al contrato).
- Cambios en `src/`, `functions/`, `firestore.rules` o CI; integrar la rama del video; correo real; Blaze/App Check real.
- Regresión visual por píxel (solo capturas para revisión humana); pruebas de carga.
- Push, PR y deploy.

PLAN_LISTO
