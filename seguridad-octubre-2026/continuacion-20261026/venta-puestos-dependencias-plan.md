# Dependencias de venta-puestos: especificación del arquitecto Codex

Slug: `venta-dependencias-20261026`. Constructor: MiniMax. Plan preparado el 2026-10-26; requiere sellado y revisión final por el flujo arquitecto, no es una aprobación de cambios aún inexistentes.

Worktree asignado por el orquestador: `/home/cesar/Dev/muni/.worktrees/continuacion-20261026-venta-dependencias`. Rama: `hotfix/codex-dependencias-20261026`. Base investigada: `origin/main=9dfddc55`. No cambiar de rama, no modificar otro worktree, no ejecutar reset/stash. Confirmar la raíz mediante `git rev-parse --show-toplevel` y que `.git` sea un archivo antes de cualquier escritura. Guardar el SHA base completo en la evidencia antes de instalar.

## Diagnóstico

- `app/package.json:14-16,21,35,38`: Astro 5.15.3, integración React 4.4.1, jsPDF 3.0.3 y overrides DOMPurify 3.3.0/Rollup 4.52.5. `app/package-lock.json:2913,3760,4657` fija esas versiones. La auditoría local guardada reporta 21 paquetes afectados, 2 críticos/15 altos/4 moderados; refrescarla, no asumir que sea vigente.
- `app/package.json:15`: `@astrojs/tailwind=6.0.2` declara peers Astro `^3 || ^4 || ^5` y Tailwind `^3.0.24`. No es una ruta válida para actualizar Astro a 7. El código instalado de esa integración solo agrega los plugins PostCSS Tailwind y Autoprefixer; con `applyBaseStyles:false` no inyecta CSS adicional.
- `app/astro.config.mjs:38-58,61-64`: mantener guarda de emuladores, `output:"static"` e integración React. `app/src/styles/global.css:11-13` ya incluye `@tailwind base/components/utilities`. `app/tailwind.config.mjs:9,13-19,79-123` contiene el tema, modo oscuro y utilidades propias que deben conservarse.
- `app/src/components/VoucherModal.jsx:450-470`: importación nombrada de `jsPDF`, render real con html2canvas, PNG, `addImage`, A4 y `save`. `Dashboard.jsx:2367-2383` usa la importación `default`, texto y `save`. Cambiar el paquete sin probar ambos contratos podría romper descargas.
- `app/package-lock.json`, entrada `node_modules/@firebase/firestore`: Firestore 4.9.2 declara gRPC `~1.9.0` y deja grpc-js 1.9.16 afectado. Firebase 12.19.0 también conserva esa restricción mediante Firestore 4.17.2: actualizar Firebase no elimina el problema. Se prescribe un override de seguridad limitado al consumidor, dentro del mismo major gRPC 1, con prueba real de transporte. No actualizar Firebase ni sus APIs en este plan.
- La base tiene 8 fallos heredados de autorización en 2 archivos unitarios; la evidencia previa comparable registra 54 tests verdes y 8 rojos. Medir otra vez contra el SHA base, no declarar verde una suite roja ni atribuir esos fallos al upgrade sin comparar sus nombres.

No se introduce ningún patrón de diseño: es una actualización de dependencias y del mecanismo equivalente de compilación CSS; no hay tres casos ni acoplamiento probado que justifique un patrón nuevo.

## Compatibilidad comprobada y fuentes

Consultas `npm view` reales del 2026-10-26, por registry con escalación tras `EAI_AGAIN` en el sandbox:

| Paquete elegido | Versión | Contrato relevante del registry |
|---|---|---|
| astro | 7.3.2 | Node >=22.12.0, npm >=9.6.5; Vite ^8.0.13, Zod ^4.5.4, Sharp opcional ^0.35.4 |
| @astrojs/react | 7.0.0 | Node >=22.12.0; Vite ^8.3.0, plugin-react ^6.1.1; React/ReactDOM 19 admitidos |
| vite | 8.3.0 | Node ^20.19.0 o >=22.12.0 |
| @vitejs/plugin-react | 6.1.1 | Node ^20.19.0 o >=22.12.0; peer Vite ^8.0.0; compiladores React opcionales |
| jspdf | 4.2.1 | exporta entradas browser/node; DOMPurify opcional ^3.3.1 |
| dompurify | 3.4.17 | parche fuera de los rangos afectados registrados |
| rollup | 4.59.0 | Node >=18, npm >=8 |
| sharp | 0.35.5 | Node >=20.9.0; satisface el rango opcional de Astro |
| zod | 4.6.6 | satisface ^4.5.4 de Astro |
| @grpc/grpc-js | 1.13.6 | Node >=12.10.0; proto-loader ^0.7.13 |
| postcss | 8.5.32 | Node ^10 o ^12 o >=14 |
| autoprefixer | 10.6.2 | Node ^10 o ^12 o >=14; peer PostCSS ^8.1.0 |
| postcss-selector-parser | 6.1.5 | Node >=4; satisface ^6.1.2 de Tailwind 3.4.18 y ^6.1.1 de postcss-nested 6.2.0 |
| playwright | 1.64.1 | Node >=20; dependencia de desarrollo para la aceptación real en Chromium |

Node disponible y activo: 22.23.2, npm 10.9.8. No elegir `latest`: Astro 7.4.2 y React integration 7.1.1 ya exigen Node >=22.23.4. No actualizar Node/nvm del host ni tocar el workflow. La matriz de candidatos comprueba engines/peers; la instalación estricta, el build y los tests son todavía pendientes y determinan la compatibilidad real. Si una transitiva nueva requiere un engine superior o una auditoría vigente afecta estos candidatos, registrar el paquete/rango/error exacto en `bloqueo.md` y volver al arquitecto; no bajar las exigencias.

Fuentes primarias: [registry Astro 7.3.2](https://registry.npmjs.org/astro/7.3.2), [React integration 7.0.0](https://registry.npmjs.org/@astrojs%2freact/7.0.0), [Vite 8.3.0](https://registry.npmjs.org/vite/8.3.0), [jsPDF 4.2.1](https://registry.npmjs.org/jspdf/4.2.1), [grpc-js 1.13.6](https://registry.npmjs.org/@grpc%2fgrpc-js/1.13.6). Conservar metadatos y `dist.integrity` de cada elección en la evidencia.

La migración de Astro 7 incluye Vite 8 y aconseja actualizar las integraciones conjuntamente; [guía oficial](https://docs.astro.build/en/guides/upgrade-to/v7/). Astro permite configurar plugins PostCSS en la raíz, que es la ruta usada aquí para conservar Tailwind 3; [documentación oficial](https://docs.astro.build/en/guides/styling/#postcss). No habilitar el React Compiler opcional; [integración React](https://docs.astro.build/en/guides/integrations-guide/react/).

Avisos comprobados: [jsPDF parche >=4.2.1](https://github.com/parallax/jsPDF/security/advisories/GHSA-wfv2-pwc8-crg5), [Astro AVIF parche 7.2.8](https://github.com/withastro/astro/security/advisories/GHSA-26w7-cxv4-gfx2), [DOMPurify parche 3.4.17](https://github.com/cure53/DOMPurify/security/advisories/GHSA-mrv2-3pqr-j5jr). La última fuente clasifica ese aviso LOW, distinto del HIGH guardado en el inventario: usar el dato actualizado y no repetir una severidad antigua.

## Paralelismo y evidencia

MiniMax coordinador debe lanzar hasta tres subagentes reales dentro de la memoria/slots disponibles, registrar sus IDs y repartir archivos exclusivos. A investiga versiones, auditoría y engines y escribe solo `$WORK/metadatos.md`; B crea solamente los cuatro archivos nuevos de aceptación definidos abajo; C compara integración Tailwind y propone el cambio en `$WORK/migracion-css.md`. El coordinador es el único escritor de `package.json`, `package-lock.json`, `astro.config.mjs` y `postcss.config.cjs`, y el único que ejecuta instalaciones o commits. Los agentes A/C no escriben código. B no modifica dependencias ni configuración. Si faltan slots, ejecutar esas partes secuencialmente y registrar la limitación real.

`WORK=.superpowers/minimax/venta-dependencias-20261026`. No modificar el plan sellado ni las revisiones. Guardar salida real y exit code de cada comprobación en `verificacion.txt`. En Bash, usar `set -o pipefail` y registrar inmediatamente `rc=${PIPESTATUS[0]}` cuando haya un pipe a tee; nunca usar el exit code de tee como resultado del test. No leer `.env*`, rescate/, docs/re/ ni credenciales. Las pruebas usan datos sintéticos y loopback.

## Tarea 1: baseline y aceptación antes del cambio

Archivos nuevos exclusivos del subagente B:

- `app/tests/aceptacion/pdf.html`.
- `app/tests/aceptacion/pdf.mjs`.
- `app/tests/aceptacion/grpc.test.mjs`.
- `app/tests/aceptacion/build.mjs`.

El coordinador primero registra `node --version`, `npm --version`, SHA base y `git status --porcelain`; ejecuta `npm ci` en app con caché bajo `.cache/` del worktree, `npm run test:unit -- --reporter=json --outputFile=<ruta absoluta $WORK/baseline-unit.json>`, `npm audit --json` y `npm audit --omit=dev --json`. Guardar resultados también cuando el comando devuelve 1. Un error de registry no es una auditoría sin hallazgos. Registrar nombres exactos de casos fallidos del baseline, no solo su número. La auditoría afectada constituye la prueba roja de seguridad.

Antes de ejecutar la aceptación PDF, exigir `pdfinfo`, `pdftotext` y `pdfimages` (Poppler ya está instalado en este host) y un Chromium disponible. No instalar paquetes del sistema. Si falta el navegador de la versión Playwright, se puede utilizar uno ya instalado mediante `PLAYWRIGHT_CHROMIUM_EXECUTABLE`, sin fijar rutas personales en el código. Si no hay uno usable, registrar bloqueo verificable en vez de omitir el smoke.

Contenido completo de `app/tests/aceptacion/pdf.html`:

```html
<!doctype html>
<html lang="es">
<meta charset="utf-8">
<title>Aceptación de PDF</title>
<body>
<div id="voucher" style="width:320px;padding:16px;background:white;color:#123456">
  <h1>Comprobante Graneros</h1><p>Puesto 7 — total $1000</p>
</div>
<script type="module">
window.aceptacionPdf = {
  async resumen() {
    const { default: jsPDF } = await import("jspdf");
    if (typeof jsPDF !== "function") throw new Error("jsPDF default no es constructor");
    const pdf = new jsPDF({ compress: false });
    pdf.setFontSize(20);
    pdf.text("Reporte Graneros", 20, 20);
    pdf.setFontSize(11);
    pdf.text("Total Vendidos: 7", 20, 65);
    pdf.text("Total Disponibles: 3", 20, 73);
    pdf.save("reporte_prueba.pdf");
  },
  async comprobante() {
    const [{ jsPDF }, html2canvas] = await Promise.all([import("jspdf"), import("html2canvas")]);
    if (typeof jsPDF !== "function") throw new Error("jsPDF nombrado no es constructor");
    const canvas = await html2canvas.default(document.getElementById("voucher"), {
      scale: 2, useCORS: true, logging: false, backgroundColor: "#ffffff",
    });
    const pdf = new jsPDF({ orientation: "portrait", unit: "mm", format: "a4" });
    const ancho = pdf.internal.pageSize.getWidth() - 20;
    const alto = Math.min(canvas.height * ancho / canvas.width, pdf.internal.pageSize.getHeight() - 20);
    pdf.addImage(canvas.toDataURL("image/png"), "PNG", 10, 10, ancho, alto);
    pdf.save("comprobante_puesto_7.pdf");
  },
};
</script>
</body></html>
```

Contenido completo de `app/tests/aceptacion/pdf.mjs`:

```js
import assert from "node:assert/strict";
import { mkdtemp, readFile, rm } from "node:fs/promises";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { fileURLToPath } from "node:url";
import { execFileSync } from "node:child_process";
import { createServer } from "vite";
import { chromium } from "playwright";

const root = fileURLToPath(new URL("../../", import.meta.url));
for (const programa of ["pdfinfo", "pdftotext", "pdfimages"]) {
  execFileSync(programa, ["-v"], { stdio: "pipe" });
}
const temporal = await mkdtemp(join(tmpdir(), "venta-pdf-"));
let server;
let browser;
try {
  server = await createServer({
    root, configFile: false, envDir: false,
    server: { host: "127.0.0.1", port: 0 },
    optimizeDeps: { include: ["jspdf", "html2canvas"] },
  });
  await server.listen();
  const puerto = server.httpServer.address().port;
  const origen = `http://127.0.0.1:${puerto}`;
  browser = await chromium.launch({
    headless: true,
    ...(process.env.PLAYWRIGHT_CHROMIUM_EXECUTABLE
      ? { executablePath: process.env.PLAYWRIGHT_CHROMIUM_EXECUTABLE } : {}),
  });
  const context = await browser.newContext({ acceptDownloads: true });
  await context.route("**/*", route => {
    const u = new URL(route.request().url());
    if (u.origin === origen || ["data:", "blob:"].includes(u.protocol)) return route.continue();
    return route.abort();
  });
  const page = await context.newPage();
  const errores = [];
  page.on("pageerror", e => errores.push(e.message));
  await page.goto(`${origen}/tests/aceptacion/pdf.html`);
  await page.waitForFunction(() => Boolean(window.aceptacionPdf));
  for (const [ruta, nombre] of [["resumen", "reporte_prueba.pdf"], ["comprobante", "comprobante_puesto_7.pdf"]]) {
    const [download] = await Promise.all([
      page.waitForEvent("download", { timeout: 30000 }),
      page.evaluate(r => window.aceptacionPdf[r](), ruta),
    ]);
    assert.equal(download.suggestedFilename(), nombre);
    const destino = join(temporal, nombre);
    await download.saveAs(destino);
    assert.equal(await download.failure(), null);
    const bytes = await readFile(destino);
    assert.match(bytes.subarray(0, 12).toString("latin1"), /^%PDF-1\./);
    assert.ok(bytes.length > 1000);
    const info = execFileSync("pdfinfo", [destino], { encoding: "utf8" });
    assert.match(info, /Pages:\s+1\b/);
    if (ruta === "resumen") {
      const texto = execFileSync("pdftotext", [destino, "-"], { encoding: "utf8" });
      assert.match(texto, /Reporte Graneros/);
      assert.match(texto, /Total Vendidos: 7/);
      assert.match(texto, /Total Disponibles: 3/);
    } else {
      assert.match(info, /Page size:\s+595\.\d+ x 841\.\d+/);
      const imagenes = execFileSync("pdfimages", ["-list", destino], { encoding: "utf8" });
      assert.match(imagenes, /^\s*1\s+\d+\s+image\s+\d+\s+\d+/m);
    }
  }
  assert.deepEqual(errores, []);
  console.log("PDF real: default/resumen y named/comprobante OK");
} finally {
  await browser?.close();
  await server?.close();
  await rm(temporal, { recursive: true, force: true });
}
```

Este smoke usa los dos contratos reales de biblioteca presentes en los componentes, descargas reales, render de canvas real y validación Poppler de los PDFs. No es una prueba integral de los modales de React ni pretende certificar todos sus estados de UI.

Contenido completo de `app/tests/aceptacion/grpc.test.mjs`:

```js
import test from "node:test";
import assert from "node:assert/strict";
import { createRequire } from "node:module";
const require = createRequire(import.meta.url);
const desdeFirestore = createRequire(require.resolve("@firebase/firestore"));
const grpc = desdeFirestore("@grpc/grpc-js");
const copiar = v => Buffer.from(v);

test("el gRPC usado por Firestore conserva transporte unary por loopback", async () => {
  const servidor = new grpc.Server();
  servidor.addService({
    eco: {
      path: "/graneros.Prueba/Eco", requestStream: false, responseStream: false,
      requestSerialize: copiar, requestDeserialize: copiar,
      responseSerialize: copiar, responseDeserialize: copiar,
    },
  }, { eco: (call, callback) => callback(null, call.request) });
  let cliente;
  try {
    const puerto = await new Promise((resolve, reject) => {
      servidor.bindAsync("127.0.0.1:0", grpc.ServerCredentials.createInsecure(),
        (error, valor) => error ? reject(error) : resolve(valor));
    });
    servidor.start();
    cliente = new grpc.Client(`127.0.0.1:${puerto}`, grpc.credentials.createInsecure());
    const recibido = await new Promise((resolve, reject) => {
      cliente.makeUnaryRequest("/graneros.Prueba/Eco", copiar, copiar,
        Buffer.from("graneros-sintetico"), { deadline: Date.now() + 5000 },
        (error, valor) => error ? reject(error) : resolve(valor));
    });
    assert.equal(recibido.toString(), "graneros-sintetico");
  } finally {
    cliente?.close();
    servidor.forceShutdown();
  }
});
```

Contenido completo de `app/tests/aceptacion/build.mjs`:

```js
import assert from "node:assert/strict";
import { readFile, readdir, stat } from "node:fs/promises";
import { join } from "node:path";
import { fileURLToPath } from "node:url";

const app = fileURLToPath(new URL("../../", import.meta.url));
const dist = join(app, "dist");
async function archivos(dir) {
  const encontrados = [];
  for (const e of await readdir(dir, { withFileTypes: true })) {
    const p = join(dir, e.name);
    encontrados.push(...(e.isDirectory() ? await archivos(p) : [p]));
  }
  return encontrados;
}
for (const ruta of ["index.html", "dashboard/index.html", "inscripcion/index.html"]) {
  assert.ok((await stat(join(dist, ruta))).size > 0, ruta);
  assert.match(await readFile(join(dist, ruta), "utf8"), /<html[\s>]/i);
}
const salida = await archivos(dist);
assert.ok(salida.some(p => p.endsWith(".js")), "faltan islas/client JS");
const css = (await Promise.all(salida.filter(p => p.endsWith(".css")).map(p => readFile(p, "utf8")))).join("\n");
assert.ok(css.length > 1000, "faltan estilos compilados");
assert.doesNotMatch(css, /@tailwind\s+(?:base|components|utilities)/);
assert.match(css, /--color-primario\s*:/);
assert.match(css, /data-modo/);
assert.match(css, /repeat\(20,\s*minmax\(0,\s*1fr\)\)/);
for (const prohibido of ["_worker.js", "server/entry.mjs"]) {
  assert.ok(!salida.includes(join(dist, prohibido)), `salida SSR inesperada: ${prohibido}`);
}
console.log("Build estático: rutas, JS, Tailwind3 y tema OK");
```

Compilar la base con emuladores y correr `node tests/aceptacion/build.mjs`; el gRPC de baseline se puede probar con `node --test tests/aceptacion/grpc.test.mjs`. El smoke PDF se corre cuando Playwright/Vite queden declarados en Tarea 2; su ausencia inicial no cuenta como regresión de la app. Commit local de los cuatro archivos y evidencia del baseline, sin tocar manifest/lock aún.

## Tarea 2: actualización atómica de dependencias y CSS equivalente

Archivos exactos del coordinador: `app/package.json`, `app/package-lock.json`, `app/astro.config.mjs`, nuevo `app/postcss.config.cjs`. No modificar fuentes React, Tailwind config, global.css ni pruebas existentes. No habilitar React Compiler.

Cambiar únicamente estas entradas del manifest, manteniendo todas las demás:

```json
{
  "dependencies": {
    "@astrojs/react": "7.0.0",
    "astro": "7.3.2",
    "jspdf": "4.2.1"
  },
  "devDependencies": {
    "autoprefixer": "10.6.2",
    "playwright": "1.64.1",
    "postcss": "8.5.32",
    "vite": "8.3.0"
  },
  "overrides": {
    "canvg": "3.0.11",
    "dompurify": "3.4.17",
    "core-js": "3.46.0",
    "@kurkle/color": "0.3.4",
    "rollup": "4.59.0",
    "vite": "$vite",
    "@vitejs/plugin-react": "6.1.1",
    "sharp": "0.35.5",
    "zod": "4.6.6",
    "tailwindcss": { "postcss-selector-parser": "6.1.5" },
    "postcss-nested": { "postcss-selector-parser": "6.1.5" },
    "@firebase/firestore": { "@grpc/grpc-js": "1.13.6" }
  }
}
```

El bloque anterior es un fragmento de sustitución selectiva, no un package.json completo. Quitar `dependencies["@astrojs/tailwind"]`. Conservar Firebase 12.5.0, React/ReactDOM 19.2.0, Tailwind 3.4.18 y Vitest 5.0.5. `$vite` es la referencia soportada por npm al spec de la dependencia directa, evita `EOVERRIDE`. Los dos overrides de selector-parser se limitan a consumidores compatibles; no degradar parsers de otros majors.

En `astro.config.mjs`, retirar solo el import de `@astrojs/tailwind` y `tailwind({applyBaseStyles:false})`; conservar el resto del archivo y dejar:

```js
export default defineConfig({
  output: "static",
  integrations: [react(), guardaEmuladores],
});
```

`app/postcss.config.cjs`, completo:

```js
const path = require("node:path");
module.exports = {
  plugins: [
    require("tailwindcss")({ config: path.join(__dirname, "tailwind.config.mjs") }),
    require("autoprefixer")(),
  ],
};
```

Esto reemplaza exactamente los plugins que agregaba la integración antigua con `nesting:false` y `applyBaseStyles:false`. Las directivas existentes siguen generando preflight una vez por el pipeline normal del CSS; no agregar imports globales ni cambiar a Tailwind 4.

Con el manifest completo ya editado, ejecutar UNA vez `npm install --package-lock-only --ignore-scripts --engine-strict` dentro de app y después `npm ci --engine-strict`. Usar el mismo Node 22.23.2 y caché local. No ejecutar dos npm a la vez. No construir ni revisar con el manifest a medias. Ejecutar `npm ls --all` y registrar sus mensajes completos; los overrides intencionales pueden aparecer como `overridden`, nunca peers `invalid` ni `ELSPROBLEMS`. No cambiar engines para esconder errores.

Aceptación: instalación estricta exit 0, `npm ls --all` exit 0, imports/build/PDF/gRPC descritos pasan. Si el registry actual resuelve una transitiva no compatible, dejar nombre+versión+engines en bloqueo y pedir replan a la cadena arquitectónica; no fijar más versiones por ensayo y error. Commit local `fix(dependencias): actualiza bibliotecas y conserva Tailwind 3 por PostCSS` con los cuatro archivos exactos.

## Tarea 3: aceptación completa y control de regresiones

Desde app, ejecutar con salida y exit codes reales:

```bash
W=$(git rev-parse --show-toplevel)
WORK="$W/.superpowers/minimax/venta-dependencias-20261026"
npm ci --engine-strict
npm ls --all
node --test tests/aceptacion/grpc.test.mjs
node tests/aceptacion/pdf.mjs
PUBLIC_USAR_EMULADORES=true npm run build
node tests/aceptacion/build.mjs
npm run test:unit -- --reporter=json --outputFile="$WORK/final-unit.json"
npm audit --audit-level=high --json > "$WORK/audit-final.json"
npm audit --omit=dev --audit-level=high --json > "$WORK/audit-final-prod.json"
```

Cada comando se registra individualmente con su salida y código; no ejecutar el bloque con `set -e` si eso impide recoger los dos inventarios o la comparación tras la suite heredada. Las auditorías se guardan en `$WORK/audit-final.json` y `$WORK/audit-final-prod.json`, luego ejecutar este gate completo:

```bash
python3 - "$WORK/audit-final.json" "$WORK/audit-final-prod.json" <<'PY'
import json, sys
for ruta in sys.argv[1:]:
    with open(ruta) as archivo:
        dato = json.load(archivo)
    assert not dato.get('error'), (ruta, dato.get('error'))
    cuenta = dato['metadata']['vulnerabilities']
    assert cuenta['critical'] == 0 and cuenta['high'] == 0, (ruta, cuenta)
    print(ruta, cuenta)
PY
```

Con `--audit-level=high`, exit 0 permite moderados/bajos documentados, nunca errores de consulta. Contrastar también los avisos concretos del inventario para probar que no se ocultaron ni excluyeron paquetes. No usar `--omit=optional` para hacer desaparecer Sharp/DOMPurify.

Comparar los resultados JSON unitarios baseline y final por `assertionResults` fallidos: `fullName` y nombre relativo del archivo. El conjunto final debe ser idéntico al baseline, o vacío si la nueva herramienta corrige legítimamente un fallo; cualquier caso NUEVO es regresión y bloquea. Registrar código 1 heredado cuando exista, nombres, conteos y comparación. No editar los tests existentes, no moverlos a skip ni afirmar que la suite completa está verde. Si la versión de Vitest modifica nombres/rutas, comprobar primero el formato sin normalizaciones que puedan ocultar casos; documentar la equivalencia.

Ejecutable completo de esa comparación, usando ambos JSON generados en el mismo worktree con el mismo runner:

```bash
python3 - "$WORK/baseline-unit.json" "$WORK/final-unit.json" <<'PY'
import json, sys
def resultados(ruta):
    with open(ruta) as archivo:
        dato = json.load(archivo)
    assert dato.get('testResults'), ('sin archivos de test', ruta)
    fallos = set()
    for grupo in dato['testResults']:
        casos = grupo.get('assertionResults', [])
        assert casos, ('archivo sin resultados', grupo.get('name'))
        for caso in casos:
            if caso.get('status') == 'failed':
                fallos.add((grupo['name'], caso['fullName']))
            else:
                assert caso.get('status') == 'passed', ('caso omitido/no ejecutado', grupo['name'], caso)
    return dato, fallos
base, fallos_base = resultados(sys.argv[1])
final, fallos_final = resultados(sys.argv[2])
assert base['numTotalTests'] == final['numTotalTests'], 'cambio inesperado en número de casos unitarios'
nuevos = fallos_final - fallos_base
assert not nuevos, ('regresiones', sorted(nuevos))
assert fallos_final == fallos_base or not fallos_final, 'cambio parcial de baseline: requiere explicación del arquitecto'
print('baseline:', sorted(fallos_base))
print('final:', sorted(fallos_final))
print('sin regresiones nuevas; exit 1 heredado debe seguir declarado si hay fallos')
PY
```

La guarda de build debe conservarse: validar que `astro.config.mjs` mantiene `guardaEmuladores` y su comportamiento actual; la prueba normal de build lleva explícitamente emuladores y no define claves de producción. No leer ni exportar `.env*` para probar producción. No conectar los tests a servicios externos; el fixture PDF usa `envDir:false` y bloquea otros orígenes.

Además verificar `git diff --check`, `git diff --stat <base>..HEAD` y que manifest/lock no cambien al repetir `npm ci`. Ejecutar las comprobaciones estáticas del flujo `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, conservar hallazgos y resolver solo los introducidos por el diff; `conveniencia.conveniente=false` no justifica refactor. Si un escáner no está instalado/no puede ejecutarse, registrar el error real para que el orquestador complete el check, no inventar su resultado.

Resumen requerido en `$WORK/reporte.md`: versiones antes/después y compatibilidad, auditorías con fecha/contadores, PDFs verificados (default y named), transporte gRPC, build estático/CSS, baseline heredado y casos nuevos, IDs/resultados de los subagentes, archivos/commits y bloqueos. El coordinador pide revisión del arquitecto mediante el script de la skill; las rondas CAMBIOS se corrigen. Sin salida 0 y `VEREDICTO: APROBADO` el trabajo no está cerrado. Si la aprobación queda provisional por zona sensible, conservarla como provisional y no publicar.

## Fuera de alcance

No leer ni modificar `rescate/`, `docs/re/`, `.env*`, credenciales, llaves, SOPS, secretos ni proyectos Firebase. No tocar tag de evidencia, allowlists, `.gitleaksignore`, pines/hooks, Node/nvm globales, CI, reglas Firebase, funciones de autorización, otras ramas/worktrees ni el PR hardening #6. No push, merge, publicación, despliegue ni reescritura de historia.

El cambio de rescate se realiza en su propio worktree por otro proceso: no duplicarlo. Antes de un futuro Strix o push de esta rama, el orquestador debe integrar/revisar la limpieza correspondiente y verificar el staging exacto sin secretos. La mera aprobación de este upgrade no autoriza escanear la base que todavía contiene el rescate. Ningún secreto se acepta como falso positivo.

PLAN_LISTO
