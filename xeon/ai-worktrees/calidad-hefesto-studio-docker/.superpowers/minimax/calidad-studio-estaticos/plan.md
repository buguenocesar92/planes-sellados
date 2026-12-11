Plan: el servidor portable identifica al cliente solo por saltos de confianza declarados, acota su mapa de cubos y sirve los estáticos con caché, compresión y por flujo (HSD-01, HSD-04, HSD-06)

Repo: `hefesto-studio-docker` (Hefesto, cuenta `buguenocesar92`) · worktree
`/home/cesar/ai-worktrees/calidad-hefesto-studio-docker` · rama `feature/claude-calidad-mundial`, creada desde
`origin/main` (f0e9596). Viene de los hallazgos MEDIA HSD-01 y HSD-04 y del BAJA HSD-06 de la auditoría del 1-dic
(`~/Dev/reports/personal/auditoria-hefesto-hefesto-studio-docker-20261201.md`). Todos los `archivo:línea` de este
plan son de f0e9596; cada tarea mueve las líneas de las siguientes, así que ubica por el texto citado.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA** (nada de
  `Co-Authored-By`). Usa `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leas `.env`. No toques nada fuera de este worktree: ni el checkout principal
  `~/Dev/personal/hefesto-studio-docker`, ni el worktree `~/ai-worktrees/hefesto-studio-docker-cms-saneado` (otra
  sesión trabaja HSD-02 ahí), ni la skill del arquitecto, ni sus scripts, ni `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`: `npm ci` y `node --test`. **Prohibido definir,
  exportar o cambiar `CARGA_MAX*`** (`CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna otra variable de
  carga-segura). Si la cola no avanza, espera.
- **Ninguna dependencia nueva.** Todo sale de la biblioteca estándar de Node (`node:http`, `node:fs`, `node:zlib`,
  `node:stream/promises`, `node:net`, `node:crypto`). `portable/package.json` y los dos `package-lock.json` no cambian.
- Versiones reales: `portable/package.json` (`pg` 8.16.3, `"test": "node --test tests/*.test.mjs"`), raíz
  `package.json` (`engines.node >=22.23.4`, Astro ^7.4.4, vitest ^5.0.5). El Node local es v22.23.4; el `Dockerfile`
  y el CI usan Node 24. El código tiene que correr en los dos: no uses nada que no exista en Node 22.
- Ejecutor de estas pruebas: `node:test` + `node:assert/strict`, archivos `portable/tests/*.test.mjs`. El patrón de
  integración ya existe (`portable/tests/ratelimit.test.mjs:62-95`): se lanza `server.mjs` con
  `--import tests/pg-falso.mjs` en un puerto local. No hay red externa ni Postgres.
- Los archivos de test de cada tarea se crean **tal cual**, sin cambiarles ninguna aserción ni el nombre. Si una
  aserción te parece equivocada, detente y déjalo escrito en `reporte.md`; no la ajustes.
- Preparación, una sola vez (el worktree no tiene `node_modules`):
  `~/bin/carga-segura studio-npm -- npm ci --prefix portable` → 0.
- Evidencia: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` y cada comando de verificación se corre con
  `bash $S/verificar.sh calidad-studio-estaticos <N|final> [--rojo] '<comando>'`, con el comando **literal** de la tarea.
- No toques `dist/` (está versionado; estas pruebas no lo necesitan ni lo modifican).


**Alcance de este plan:** HSD-04 y HSD-06 (las tres tareas de este documento). Es el PRIMER plan que se construye en esta rama, desde `origin/main`. HSD-01 (saltos de confianza y `portable/limite.mjs`) va en el plan `calidad-studio-seguridad`, que se construye después: aquí NO se crea `portable/limite.mjs` ni se toca `ipDeCliente`. HSD-06 (la última tarea) tiene prioridad alta: si alguna de las dos anteriores se bloquea, déjalo escrito de inmediato en `reporte.md`.


## Reglas de aislamiento (obligatorias, 1-dic-2026)

- Prohibido usar `docker`, `podman` o `docker compose` y prohibido inspeccionar contenedores, procesos o servicios
  ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.). Si este plan lo
  necesitara, NO se busca un atajo: se escribe `bloqueo.md` con el motivo y se detiene la tarea.
- Prohibido leer el entorno, los archivos de entorno, las llaves o las credenciales de otros repos, servicios o
  usuarios. Ningún valor de secreto se copia a archivos, logs ni mensajes.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas es el que fija este plan (los comandos literales de cada tarea); no se cambia ni se agrega otro.
  Si un comando del plan no puede correr, `bloqueo.md` con la salida literal.

## Diagnóstico

Verificado contra el worktree en f0e9596.

**HSD-01 (MEDIA, vigente).**
- `portable/auditoria.mjs:65-79`: `ipDeCliente` devuelve siempre el último elemento de `X-Forwarded-For` (`:73-74`)
  y, si no hay, `X-Real-IP` (`:76-77`); el socket es el último recurso (`:78`). No sabe cuántos proxies hay delante.
- `portable/server.mjs:59`: el cubo del límite usa esa IP. `:127`, `:139` y `:161`: la bitácora de acceso a datos
  personales (Ley 21.719) también.
- Consecuencia (a): detrás de dos saltos (túnel + Traefik) el último elemento es la IP del proxy intermedio; todos
  los visitantes comparten un cubo de 15/min y la bitácora registra al proxy.
- Consecuencia (b): si el puerto queda alcanzable sin proxy (`README.md:58-60` describe el override con
  `ports: ["8080:3000"]`; `server.mjs:263` escucha en `0.0.0.0`), el cliente escribe la cabecera: evade el límite y
  elige la IP que queda en la bitácora.
- `portable/server.mjs:25-29`: `buckets` es un `Map` sin tope; solo se limpia cada 60 s. Con (b), cada petición
  crea una entrada.
- Topología documentada: Traefik de Coolify delante del servicio `app`, sin `ports:` (`README.md:39-42`,
  `portable/README.md:38-40`, `scripts/coolify-check.sh:88-91`). `compose.yaml` no declara nada sobre proxies.
  `portable/Caddyfile` es un resto: el compose ya no lo usa. Que haya además un túnel de Cloudflare delante de
  Traefik **no consta en el repo** (`docs/HANDOFF-MAESTRO-ECOSISTEMA.md:23-33` habla de Cloudflare Pages para el
  sitio estático). Por eso el número de saltos es configuración y no una constante.
- Tests que hoy fijan el comportamiento viejo y hay que actualizar: `portable/tests/auditoria.test.mjs:112-135`,
  `portable/tests/ratelimit.test.mjs:71-76` y `portable/tests/integracion-admin.test.mjs:73-77` (lanzan el servidor
  sin declarar proxies y esperan el último elemento de la cadena).

**HSD-04 (MEDIA, vigente).** Todo en `portable/server.mjs`:
- `:224` `readFile(file)` carga el archivo entero. `dist/plantillas/downloads/hefesto-packs.zip` pesa 9.384.833
  bytes y `dist/index.html` 1.933.785.
- `:238-246`: en cada petición a la portada convierte ese 1,9 MB a cadena, le inserta el `<script>` del runtime y
  lo vuelve a `Buffer`.
- `:247-250`: la respuesta solo lleva `Content-Type` y `Content-Length`. No hay `ETag`, `Last-Modified`,
  `Cache-Control` ni `Vary`; nunca hay 304. `:217` (runtime) igual.
- No hay compresión (ningún `zlib` en `portable/`), y el compose ya no pone a Caddy (`encode zstd gzip`) delante.
- `:226-237`: el mapa de tipos tiene 9 extensiones. `.xml` (los dos sitemap), `.txt`, `.csv` (96 archivos) y `.md`
  (52) salen como `application/octet-stream`. Los tipos de texto van sin `charset`.
- `dist/_astro/*` trae hash en el nombre (`client.XI9U0KhD.js`), y `public/_headers:7-8` ya lo declara inmutable
  para Cloudflare Pages; el servidor Node no.
- Guardia de recorrido de directorios en `:220-222`: correcta, hay que conservarla igual.

**HSD-06 (BAJA, vigente, y más grave de lo que dice el informe).**
- `:106` `await body(req)` con JSON roto lanza `SyntaxError`; con `null`, `:108` lanza `TypeError`; con más de
  16 kB, `:47` lanza `Error`. Los tres caen en el `catch` general (`:252-258`): 503 y `request_failed`.
- `:220` `decodeURIComponent` lanza `URIError` con `/%E0%A4%A`; `:223` `stat` lanza `ERR_INVALID_ARG_VALUE` con
  `%00`. También 503.
- **Nuevo, no está en el informe:** `:71` `new URL(req.url, "http://local")` está **fuera** del `try` (`:72`). Con
  `GET //` lanza `ERR_INVALID_URL` (comprobado con `node -e` en Node 22.23.4: `new URL("//","http://local")` lanza).
  El manejador es `async`, así que es un rechazo sin capturar y Node termina el proceso. Una sola petición anónima
  tumba el contenedor (lo levanta `restart: unless-stopped`, y se puede repetir). No se probó contra el servidor en
  marcha; el test de la tarea 3 lo reproduce.
- `:253` solo trata `ENOENT`: `/index.html/x` (`ENOTDIR`) también da 503.

**Choque con la rama `feature/cms-html-saneado` (HSD-02).** Esa rama hoy solo tiene su plan. Según ese plan va a
tocar: `package.json`, `package-lock.json`, `src/lib/**`, `tests/*.test.ts`, `scripts/csp-hashes.mjs`,
`portable/csp.mjs`, `portable/security.mjs`, `portable/tests/security.test.mjs`, `portable/tests/csp*.test.mjs` y
`.github/workflows/docker.yml:31`. Este plan no toca ninguno de esos archivos. `portable/server.mjs` no lo toca
aquella rama.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa puntuales, sin 3 casos ni acoplamiento probado. Sacar el límite y el estático a dos módulos es extraer funciones para poder probarlas, no un patrón.

## Tarea 1: estáticos con validadores de caché, tipos correctos y envío por flujo (HSD-04)

Archivos: `portable/estatico.mjs` (nuevo), `portable/server.mjs`, `portable/tests/estatico.test.mjs` (nuevo).

### Test de aceptación (archivo nuevo `portable/tests/estatico.test.mjs`)

Arma un sitio de mentira en un directorio temporal y lo sirve en un puerto efímero de `127.0.0.1`. El archivo de
64 MB es disperso (`truncate`): no ocupa disco.

```js
// El servidor estático valida caché, declara el tipo correcto y envía los
// archivos por flujo, sin cargarlos enteros en memoria (HSD-04).
//
// No usa el `dist/` real ni Postgres: arma un sitio de mentira en un
// directorio temporal y lo sirve en un puerto efímero de 127.0.0.1.

import test, { before, after } from "node:test";
import assert from "node:assert/strict";
import http from "node:http";
import fs from "node:fs/promises";
import os from "node:os";
import path from "node:path";
import { randomBytes } from "node:crypto";
import { crearEstatico } from "../estatico.mjs";

const RUNTIME = Buffer.from("console.log('runtime de prueba');\n");
const INYECCION = '<script src="/portable-runtime.js"></script>';
const SECRETO = "contenido-que-no-debe-salir";
const TAMANO_GRANDE = 64 * 1024 * 1024;
const ZIP = randomBytes(4096);

let base, raiz, servidor, puerto;

function pedir(ruta, { metodo = "GET", cabeceras = {} } = {}) {
  return new Promise((resolve, reject) => {
    const req = http.request(
      {
        host: "127.0.0.1",
        port: puerto,
        path: ruta,
        method: metodo,
        headers: cabeceras,
      },
      (res) => {
        const trozos = [];
        res.on("data", (c) => trozos.push(c));
        res.on("error", reject);
        res.on("end", () =>
          resolve({
            estado: res.statusCode,
            cabeceras: res.headers,
            cuerpo: Buffer.concat(trozos),
          }),
        );
      },
    );
    req.on("error", reject);
    req.end();
  });
}

async function escribir(relativa, contenido) {
  const destino = path.join(raiz, relativa);
  await fs.mkdir(path.dirname(destino), { recursive: true });
  await fs.writeFile(destino, contenido);
}

before(async () => {
  base = await fs.mkdtemp(path.join(os.tmpdir(), "hefesto-estatico-"));
  raiz = path.join(base, "sitio");
  await fs.mkdir(raiz);
  await fs.writeFile(path.join(base, "secreto.txt"), SECRETO);
  await fs.mkdir(path.join(base, "sitio-privado"));
  await fs.writeFile(path.join(base, "sitio-privado", "x.txt"), SECRETO);

  await escribir(
    "index.html",
    "<!doctype html><html><body><h1>Portada</h1></body></html>",
  );
  await escribir(
    "legal/privacidad/index.html",
    "<!doctype html><html><body><h1>Privacidad</h1></body></html>",
  );
  await escribir("_astro/client.XI9U0KhD.js", "export const a = 1;\n");
  await escribir("unified.js", "window.unified = true;\n");
  await escribir("sitemap-index.xml", '<?xml version="1.0"?><sitemapindex/>');
  await escribir("notas.txt", "hola\n");
  await escribir("datos.bin", "binario");
  await escribir("plantillas/downloads/pack.zip", ZIP);
  await escribir("grande.zip", "");
  await fs.truncate(path.join(raiz, "grande.zip"), TAMANO_GRANDE);

  const servir = crearEstatico({ raiz, runtime: RUNTIME });
  servidor = http.createServer(async (req, res) => {
    try {
      await servir(req, res, new URL(req.url, "http://local").pathname);
    } catch (e) {
      // 599 delata un error que el manejador dejó escapar.
      if (!res.headersSent) res.writeHead(599);
      res.end(String(e && e.code));
    }
  });
  await new Promise((r) => servidor.listen(0, "127.0.0.1", r));
  puerto = servidor.address().port;
});

after(async () => {
  servidor.closeAllConnections();
  await new Promise((r) => servidor.close(r));
  await fs.rm(base, { recursive: true, force: true });
});

test("La portada trae validadores, no-cache y el runtime inyectado una vez", async () => {
  const r = await pedir("/");
  assert.equal(r.estado, 200);
  assert.equal(r.cabeceras["content-type"], "text/html; charset=utf-8");
  assert.equal(r.cabeceras["cache-control"], "no-cache");
  assert.ok(r.cabeceras.etag, "falta ETag");
  assert.ok(
    !Number.isNaN(Date.parse(r.cabeceras["last-modified"])),
    "falta Last-Modified",
  );
  assert.equal(Number(r.cabeceras["content-length"]), r.cuerpo.length);
  const html = r.cuerpo.toString();
  assert.equal(html.split(INYECCION).length - 1, 1);
  assert.ok(html.indexOf(INYECCION) < html.indexOf("</body>"));
  assert.ok(html.includes("<h1>Portada</h1>"));
});

test("If-None-Match con el ETag vigente responde 304 sin cuerpo", async () => {
  const primera = await pedir("/");
  const etag = primera.cabeceras.etag;

  const igual = await pedir("/", { cabeceras: { "If-None-Match": etag } });
  assert.equal(igual.estado, 304);
  assert.equal(igual.cuerpo.length, 0);
  assert.equal(igual.cabeceras.etag, etag);
  assert.equal(igual.cabeceras["cache-control"], "no-cache");

  const lista = await pedir("/", {
    cabeceras: { "If-None-Match": `"otro", ${etag}` },
  });
  assert.equal(lista.estado, 304);

  const comodin = await pedir("/", { cabeceras: { "If-None-Match": "*" } });
  assert.equal(comodin.estado, 304);

  const distinto = await pedir("/", {
    cabeceras: { "If-None-Match": '"otro"' },
  });
  assert.equal(distinto.estado, 200);
  assert.ok(distinto.cuerpo.length > 0);
});

test("If-Modified-Since responde 304, y If-None-Match manda si vienen los dos", async () => {
  const primera = await pedir("/unified.js");
  const fecha = primera.cabeceras["last-modified"];

  const igual = await pedir("/unified.js", {
    cabeceras: { "If-Modified-Since": fecha },
  });
  assert.equal(igual.estado, 304);
  assert.equal(igual.cuerpo.length, 0);

  const vieja = await pedir("/unified.js", {
    cabeceras: { "If-Modified-Since": "Mon, 01 Jan 2001 00:00:00 GMT" },
  });
  assert.equal(vieja.estado, 200);

  const ambos = await pedir("/unified.js", {
    cabeceras: { "If-Modified-Since": fecha, "If-None-Match": '"otro"' },
  });
  assert.equal(ambos.estado, 200);
});

test("Si el archivo cambia, cambian el ETag y el contenido servido", async () => {
  await escribir(
    "cambia/index.html",
    "<!doctype html><html><body>uno</body></html>",
  );
  const antes = await pedir("/cambia/");
  await escribir(
    "cambia/index.html",
    "<!doctype html><html><body>dos y algo más</body></html>",
  );
  const futuro = new Date(Date.now() + 10_000);
  await fs.utimes(path.join(raiz, "cambia/index.html"), futuro, futuro);
  const despues = await pedir("/cambia/", {
    cabeceras: { "If-None-Match": antes.cabeceras.etag },
  });
  assert.equal(despues.estado, 200);
  assert.notEqual(despues.cabeceras.etag, antes.cabeceras.etag);
  assert.ok(despues.cuerpo.toString().includes("dos y algo más"));
});

test("La portada inyectada también se refresca cuando cambia index.html", async () => {
  const antes = await pedir("/");
  await escribir(
    "index.html",
    "<!doctype html><html><body><h1>Portada nueva</h1></body></html>",
  );
  const futuro = new Date(Date.now() + 20_000);
  await fs.utimes(path.join(raiz, "index.html"), futuro, futuro);
  const despues = await pedir("/");
  assert.notEqual(despues.cabeceras.etag, antes.cabeceras.etag);
  const html = despues.cuerpo.toString();
  assert.ok(html.includes("Portada nueva"));
  assert.equal(html.split(INYECCION).length - 1, 1);
});

test("Los activos con hash de /_astro/ son inmutables por un año", async () => {
  const r = await pedir("/_astro/client.XI9U0KhD.js");
  assert.equal(r.estado, 200);
  assert.equal(
    r.cabeceras["cache-control"],
    "public, max-age=31536000, immutable",
  );
  assert.equal(r.cabeceras["content-type"], "text/javascript; charset=utf-8");
  assert.ok(r.cabeceras.etag);
});

test("La política de caché sale del archivo servido, no del texto de la URL", async () => {
  // La URL empieza con /_astro/ pero resuelve a la portada.
  const r = await pedir("/_astro/..%2findex.html");
  assert.equal(r.estado, 200);
  assert.equal(r.cabeceras["content-type"], "text/html; charset=utf-8");
  assert.equal(r.cabeceras["cache-control"], "no-cache");
});

test("Las descargas se guardan un día y salen byte a byte", async () => {
  const r = await pedir("/plantillas/downloads/pack.zip");
  assert.equal(r.estado, 200);
  assert.equal(r.cabeceras["content-type"], "application/zip");
  assert.equal(r.cabeceras["cache-control"], "public, max-age=86400");
  assert.equal(Number(r.cabeceras["content-length"]), ZIP.length);
  assert.ok(r.cuerpo.equals(ZIP));
});

test("El sitemap y los .txt declaran su tipo; lo desconocido es octet-stream", async () => {
  const xml = await pedir("/sitemap-index.xml");
  assert.match(xml.cabeceras["content-type"], /^application\/xml/);
  const txt = await pedir("/notas.txt");
  assert.match(txt.cabeceras["content-type"], /^text\/plain/);
  const bin = await pedir("/datos.bin");
  assert.equal(bin.cabeceras["content-type"], "application/octet-stream");
  assert.equal(bin.cabeceras["cache-control"], "no-cache");
});

test("Un directorio sirve su index.html, con o sin barra final", async () => {
  for (const ruta of ["/legal/privacidad/", "/legal/privacidad"]) {
    const r = await pedir(ruta);
    assert.equal(r.estado, 200, ruta);
    assert.equal(r.cabeceras["content-type"], "text/html; charset=utf-8");
    assert.ok(r.cuerpo.toString().includes("<h1>Privacidad</h1>"));
    assert.ok(!r.cuerpo.toString().includes(INYECCION));
  }
});

test("Lo que no existe responde 404 en JSON y sin caché", async () => {
  for (const ruta of ["/no-existe.html", "/index.html/x", "/vacio/"]) {
    const r = await pedir(ruta);
    assert.equal(r.estado, 404, ruta);
    assert.deepEqual(JSON.parse(r.cuerpo.toString()), { error: "Not found" });
    assert.equal(r.cabeceras["cache-control"], "no-store");
    assert.equal(r.cabeceras.etag, undefined);
  }
});

test("Salir de la raíz sigue prohibido", async () => {
  for (const ruta of [
    "/..%2fsecreto.txt",
    "/..%2fsitio-privado%2fx.txt",
    "/..%2f..%2f..%2f..%2fetc%2fpasswd",
    "/legal/..%2f..%2fsecreto.txt",
  ]) {
    const r = await pedir(ruta);
    assert.equal(r.estado, 403, ruta);
    assert.deepEqual(JSON.parse(r.cuerpo.toString()), { error: "Forbidden" });
    assert.ok(!r.cuerpo.toString().includes(SECRETO));
  }
});

test("HEAD trae las mismas cabeceras y ningún cuerpo", async () => {
  const get = await pedir("/unified.js");
  const head = await pedir("/unified.js", { metodo: "HEAD" });
  assert.equal(head.estado, 200);
  assert.equal(head.cuerpo.length, 0);
  for (const c of ["content-type", "content-length", "etag", "cache-control"])
    assert.equal(head.cabeceras[c], get.cabeceras[c], c);
});

test("El runtime se sirve con validador y responde 304", async () => {
  const r = await pedir("/portable-runtime.js");
  assert.equal(r.estado, 200);
  assert.equal(r.cabeceras["content-type"], "text/javascript; charset=utf-8");
  assert.equal(r.cabeceras["cache-control"], "no-cache");
  assert.ok(r.cuerpo.equals(RUNTIME));
  const otra = await pedir("/portable-runtime.js", {
    cabeceras: { "If-None-Match": r.cabeceras.etag },
  });
  assert.equal(otra.estado, 304);
});

test("Un archivo grande se envía por flujo y un corte del cliente no rompe nada", async () => {
  const CONCURRENTES = 4;
  const antes = process.memoryUsage().arrayBuffers;
  // Cuatro descargas de 64 MB que reciben las cabeceras y no leen el cuerpo.
  // Con readFile el proceso retiene 256 MB; por flujo, unos pocos MB.
  const abiertas = await Promise.all(
    Array.from(
      { length: CONCURRENTES },
      () =>
        new Promise((resolve, reject) => {
          const req = http.get(
            { host: "127.0.0.1", port: puerto, path: "/grande.zip" },
            resolve,
          );
          req.on("error", reject);
        }),
    ),
  );
  await new Promise((r) => setTimeout(r, 300));
  const crecimiento = process.memoryUsage().arrayBuffers - antes;
  for (const res of abiertas) {
    assert.equal(res.statusCode, 200);
    assert.equal(Number(res.headers["content-length"]), TAMANO_GRANDE);
    res.destroy();
  }
  assert.ok(
    crecimiento < 128 * 1024 * 1024,
    `el proceso retuvo ${Math.round(crecimiento / 1048576)} MB sirviendo 4 x 64 MB`,
  );
  // Tras los cortes el servidor sigue atendiendo.
  await new Promise((r) => setTimeout(r, 100));
  const r = await pedir("/unified.js");
  assert.equal(r.estado, 200);
});
```

Rojo hoy: `portable/estatico.mjs` no existe.

### Contrato

1. Archivo nuevo `portable/estatico.mjs`. Importa solo de `node:fs` (`createReadStream`), `node:fs/promises`
   (`readFile`, `stat`), `node:path`, `node:crypto` (`createHash`) y `node:stream/promises` (`pipeline`).
   `export function crearEstatico({ raiz, runtime })` devuelve `async function servir(req, res, pathname)`.
   `raiz` es una ruta absoluta ya resuelta; `runtime` es un `Buffer`; `pathname` es `url.pathname` sin decodificar.
   `servir` supone que el método ya es `GET` o `HEAD` (el 405 se queda en `server.mjs`).
2. Respuestas de error, siempre JSON con `Content-Type: application/json` y `Cache-Control: no-store`, igual que
   `json()` de `server.mjs:30-36`:
   - fuera de la raíz → 403 `{"error":"Forbidden"}`;
   - `ENOENT` o `ENOTDIR`, o algo que no es archivo regular → 404 `{"error":"Not found"}`;
   - cualquier otro error **antes** de mandar cabeceras se relanza (el `catch` de `server.mjs` responde 503).
3. Resolución del archivo. **La guardia de recorrido se conserva literal**:
   ```js
   let archivo = path.resolve(raiz, "." + decodeURIComponent(pathname));
   if (!archivo.startsWith(raiz + path.sep) && archivo !== raiz) /* 403 */;
   let info = await stat(archivo);
   if (info.isDirectory()) {
     archivo = path.join(archivo, "index.html");
     info = await stat(archivo);
   }
   if (!info.isFile()) /* 404 */;
   ```
4. Tipos por extensión (en minúsculas); el resto, `application/octet-stream`:
   `.html` `text/html; charset=utf-8` · `.css` `text/css; charset=utf-8` · `.js` `text/javascript; charset=utf-8` ·
   `.json` `application/json; charset=utf-8` · `.xml` `application/xml; charset=utf-8` ·
   `.txt` `text/plain; charset=utf-8` · `.csv` `text/csv; charset=utf-8` · `.md` `text/markdown; charset=utf-8` ·
   `.webmanifest` `application/manifest+json` · `.svg` `image/svg+xml` · `.webp` `image/webp` · `.png` `image/png` ·
   `.jpg` y `.jpeg` `image/jpeg` · `.avif` `image/avif` · `.ico` `image/x-icon` · `.woff2` `font/woff2` ·
   `.zip` `application/zip`. `.php` se queda en `octet-stream` a propósito (son descargas, no se muestran).
5. `Cache-Control`, calculado sobre la **ruta relativa del archivo servido**
   (`path.relative(raiz, archivo)` con `/` como separador), nunca sobre el texto de la URL:
   - empieza con `_astro/` → `public, max-age=31536000, immutable`;
   - empieza con `plantillas/packs/` o `plantillas/downloads/` → `public, max-age=86400`;
   - todo lo demás, HTML incluido → `no-cache`.
6. Validadores: `ETag` débil `W/"<tamaño en hex>-<Math.floor(mtimeMs) en hex>"` y
   `Last-Modified: info.mtime.toUTCString()`.
   - Si viene `If-None-Match`: hay coincidencia si es `*` o si alguno de sus elementos (separados por coma, sin el
     prefijo `W/`) es igual al ETag sin su `W/`. Coincide → 304. No coincide → 200, **sin mirar**
     `If-Modified-Since`.
   - Si no viene `If-None-Match` y `If-Modified-Since` es una fecha válida:
     `Math.floor(info.mtimeMs / 1000) * 1000 <= Date.parse(valor)` → 304.
   - El 304 lleva `ETag`, `Last-Modified` y `Cache-Control`, sin cuerpo, sin `Content-Type` ni `Content-Length`.
7. Cuerpo del 200: `res.writeHead(200, { "Content-Type", "Content-Length": info.size, "ETag", "Last-Modified",
   "Cache-Control" })`. Con `HEAD`, `res.end()` y nada más. Con `GET`,
   `await pipeline(createReadStream(archivo), res)`. Si `pipeline` falla cuando las cabeceras ya salieron (el
   cliente cortó, o error de lectura), `res.destroy()` y la función termina sin relanzar: no es un 503 ni una línea
   `request_failed`. **Ningún archivo se lee entero con `readFile`**, salvo la portada del punto 8.
8. Portada (`archivo === path.join(raiz, "index.html")`): es la única que se lee con `readFile`, para insertarle
   `<script src="/portable-runtime.js"></script>` justo antes del último `</body>` (misma lógica de
   `server.mjs:238-246`). El resultado se guarda en una variable del cierre junto con su clave
   `` `${info.size}-${info.mtimeMs}` ``; si la clave cambia, se vuelve a leer. Su `ETag` y su `Content-Length` se
   calculan con el tamaño del `Buffer` **ya inyectado**. Se envía con `res.end(buffer)`.
9. `pathname === "/portable-runtime.js"`: lo responde `servir` con el `Buffer` `runtime`,
   `text/javascript; charset=utf-8`, `Cache-Control: no-cache`, `ETag` fuerte
   `"<12 primeros hex del sha256 del buffer>"` calculado una vez al crear, y 304 con `If-None-Match`.
10. `portable/server.mjs`:
    - importa `crearEstatico` de `"./estatico.mjs"`; `const servirEstatico = crearEstatico({ raiz: root, runtime });`
      junto a `:20-21`;
    - todo `:216-251` se reemplaza por `return await servirEstatico(req, res, url.pathname);` (el `await` es
      necesario para que el `catch` vea los errores);
    - `stat` deja de importarse en `server.mjs` si ya no se usa; `readFile` se sigue usando en `:21`.
    - `aplicarCabecerasDeSeguridad(res)` (`:70`) sigue antes de todo: los estáticos conservan CSP, HSTS y `nosniff`.
    No se admiten peticiones de rango (`Range`); no se anuncia `Accept-Ranges`.

### Verificación

- Rojo: `bash $S/verificar.sh calidad-studio-estaticos 1 --rojo '~/bin/carga-segura studio-node-test -- node --test portable/tests/estatico.test.mjs'` → 0.
- Verde: `bash $S/verificar.sh calidad-studio-estaticos 1 '~/bin/carga-segura studio-node-test -- node --test portable/tests/estatico.test.mjs'` → `exit=0`, 15 tests `pass`, 0 `fail`.
- Regresión: `bash $S/verificar.sh calidad-studio-estaticos 1 '~/bin/carga-segura studio-node-test -- npm test --prefix portable'` → `exit=0`, 0 `fail`.
- Sintaxis: `bash $S/verificar.sh calidad-studio-estaticos 1 'node --check portable/server.mjs && node --check portable/estatico.mjs'` → `exit=0`.

### Criterios de aceptación

- Toda respuesta 200 de un estático trae `ETag`, `Last-Modified` y `Cache-Control`; revalidar da 304 sin cuerpo.
- `_astro/*` es inmutable; el HTML es `no-cache`; la política sale del archivo servido.
- Cuatro descargas simultáneas de 64 MB no hacen crecer `arrayBuffers` más de 128 MB.
- Las cuatro rutas de recorrido del test siguen dando 403. `ENOTDIR` da 404.
- No se usó `CARGA_MAX*`; lo pesado corrió con `~/bin/carga-segura`.

Commit: los tres archivos de «Archivos».

## Tarea 2: compresión negociada br/gzip, solo para texto (HSD-04)

Archivos: `portable/estatico.mjs`, `portable/tests/estatico-compresion.test.mjs` (nuevo).

### Test de aceptación (archivo nuevo `portable/tests/estatico-compresion.test.mjs`)

```js
// El servidor estático comprime con br o gzip, según lo que pida el cliente,
// y solo los tipos de texto (HSD-04).

import test, { before, after } from "node:test";
import assert from "node:assert/strict";
import http from "node:http";
import fs from "node:fs/promises";
import os from "node:os";
import path from "node:path";
import zlib from "node:zlib";
import { randomBytes } from "node:crypto";
import { codificacionAceptada, crearEstatico } from "../estatico.mjs";

const RUNTIME = Buffer.from("console.log('runtime de prueba');\n".repeat(60));
const INYECCION = '<script src="/portable-runtime.js"></script>';
const PAGINA = Buffer.from(
  "<!doctype html><html><body>" +
    "<p>Hefesto Studio forja sistemas.</p>".repeat(400) +
    "</body></html>",
);
const PORTADA = Buffer.from(
  "<!doctype html><html><body>" +
    "<h2>Sistemas para avanzar.</h2>".repeat(400) +
    "</body></html>",
);
const SVG = Buffer.from(
  '<svg xmlns="http://www.w3.org/2000/svg">' +
    '<rect width="10" height="10"/>'.repeat(200) +
    "</svg>",
);
const CSS_CHICO = Buffer.from("body{margin:0}");
const ZIP = randomBytes(4096);

let base, servidor, puerto;

function pedir(ruta, { metodo = "GET", cabeceras = {} } = {}) {
  return new Promise((resolve, reject) => {
    const req = http.request(
      {
        host: "127.0.0.1",
        port: puerto,
        path: ruta,
        method: metodo,
        headers: cabeceras,
      },
      (res) => {
        const trozos = [];
        res.on("data", (c) => trozos.push(c));
        res.on("error", reject);
        res.on("end", () =>
          resolve({
            estado: res.statusCode,
            cabeceras: res.headers,
            cuerpo: Buffer.concat(trozos),
          }),
        );
      },
    );
    req.on("error", reject);
    req.end();
  });
}

const con = (valor) => ({ cabeceras: { "Accept-Encoding": valor } });

before(async () => {
  base = await fs.mkdtemp(path.join(os.tmpdir(), "hefesto-compresion-"));
  await fs.mkdir(path.join(base, "pagina"));
  await fs.writeFile(path.join(base, "index.html"), PORTADA);
  await fs.writeFile(path.join(base, "pagina", "index.html"), PAGINA);
  await fs.writeFile(path.join(base, "grafico.svg"), SVG);
  await fs.writeFile(path.join(base, "chico.css"), CSS_CHICO);
  await fs.writeFile(path.join(base, "datos.zip"), ZIP);

  const servir = crearEstatico({ raiz: base, runtime: RUNTIME });
  servidor = http.createServer(async (req, res) => {
    try {
      await servir(req, res, new URL(req.url, "http://local").pathname);
    } catch (e) {
      if (!res.headersSent) res.writeHead(599);
      res.end(String(e && e.code));
    }
  });
  await new Promise((r) => servidor.listen(0, "127.0.0.1", r));
  puerto = servidor.address().port;
});

after(async () => {
  servidor.closeAllConnections();
  await new Promise((r) => servidor.close(r));
  await fs.rm(base, { recursive: true, force: true });
});

test("codificacionAceptada elige br, luego gzip, y respeta q=0", () => {
  assert.equal(codificacionAceptada("gzip, deflate, br"), "br");
  assert.equal(codificacionAceptada("gzip"), "gzip");
  assert.equal(codificacionAceptada("GZIP"), "gzip");
  assert.equal(codificacionAceptada("br;q=0, gzip;q=0.5"), "gzip");
  assert.equal(codificacionAceptada("gzip;q=0, br;q=0"), null);
  assert.equal(codificacionAceptada("*"), "br");
  assert.equal(codificacionAceptada("br;q=0, *"), "gzip");
  assert.equal(codificacionAceptada("gzip;q=0, *;q=0"), null);
  assert.equal(codificacionAceptada("identity"), null);
  assert.equal(codificacionAceptada("deflate"), null);
  assert.equal(codificacionAceptada(""), null);
  assert.equal(codificacionAceptada(undefined), null);
});

test("Con br disponible el HTML sale en brotli y se descomprime igual", async () => {
  const r = await pedir("/pagina/", con("gzip, deflate, br"));
  assert.equal(r.estado, 200);
  assert.equal(r.cabeceras["content-encoding"], "br");
  assert.match(r.cabeceras.vary, /accept-encoding/i);
  assert.equal(r.cabeceras["content-type"], "text/html; charset=utf-8");
  assert.ok(r.cuerpo.length < PAGINA.length / 4, "no comprimió de verdad");
  assert.ok(zlib.brotliDecompressSync(r.cuerpo).equals(PAGINA));
  if (r.cabeceras["content-length"] !== undefined)
    assert.equal(Number(r.cabeceras["content-length"]), r.cuerpo.length);
});

test("Si el cliente solo acepta gzip, sale en gzip", async () => {
  for (const valor of ["gzip", "br;q=0, gzip"]) {
    const r = await pedir("/grafico.svg", con(valor));
    assert.equal(r.cabeceras["content-encoding"], "gzip", valor);
    assert.equal(r.cabeceras["content-type"], "image/svg+xml");
    assert.ok(zlib.gunzipSync(r.cuerpo).equals(SVG));
  }
});

test("Sin Accept-Encoding, o con identity, sale sin comprimir pero con Vary", async () => {
  for (const opciones of [{}, con("identity"), con("deflate")]) {
    const r = await pedir("/pagina/", opciones);
    assert.equal(r.estado, 200);
    assert.equal(r.cabeceras["content-encoding"], undefined);
    assert.equal(Number(r.cabeceras["content-length"]), PAGINA.length);
    assert.match(r.cabeceras.vary, /accept-encoding/i);
    assert.ok(r.cuerpo.equals(PAGINA));
  }
});

test("Lo que ya viene comprimido no se vuelve a comprimir", async () => {
  const r = await pedir("/datos.zip", con("br, gzip"));
  assert.equal(r.estado, 200);
  assert.equal(r.cabeceras["content-encoding"], undefined);
  assert.equal(Number(r.cabeceras["content-length"]), ZIP.length);
  assert.ok(r.cuerpo.equals(ZIP));
});

test("Un archivo de texto de menos de 1024 bytes no se comprime", async () => {
  const r = await pedir("/chico.css", con("br, gzip"));
  assert.equal(r.cabeceras["content-encoding"], undefined);
  assert.ok(r.cuerpo.equals(CSS_CHICO));
});

test("La portada con el runtime inyectado también se comprime", async () => {
  const br = await pedir("/", con("br"));
  assert.equal(br.cabeceras["content-encoding"], "br");
  const html = zlib.brotliDecompressSync(br.cuerpo).toString();
  assert.equal(html.split(INYECCION).length - 1, 1);
  assert.ok(html.includes("<h2>Sistemas para avanzar.</h2>"));

  const otra = await pedir("/", con("br"));
  assert.ok(otra.cuerpo.equals(br.cuerpo));

  const gz = await pedir("/", con("gzip"));
  assert.equal(gz.cabeceras["content-encoding"], "gzip");
  assert.equal(zlib.gunzipSync(gz.cuerpo).toString(), html);
});

test("El runtime también se comprime", async () => {
  const r = await pedir("/portable-runtime.js", con("gzip"));
  assert.equal(r.cabeceras["content-encoding"], "gzip");
  assert.ok(zlib.gunzipSync(r.cuerpo).equals(RUNTIME));
});

test("El validador es el mismo con y sin compresión, y es débil", async () => {
  const plano = await pedir("/pagina/");
  const br = await pedir("/pagina/", con("br"));
  assert.equal(br.cabeceras.etag, plano.cabeceras.etag);
  assert.match(plano.cabeceras.etag, /^W\//);

  const revalida = await pedir("/pagina/", {
    cabeceras: {
      "Accept-Encoding": "br",
      "If-None-Match": plano.cabeceras.etag,
    },
  });
  assert.equal(revalida.estado, 304);
  assert.equal(revalida.cuerpo.length, 0);
  assert.equal(revalida.cabeceras["content-encoding"], undefined);
});

test("HEAD anuncia la codificación y no manda cuerpo", async () => {
  const r = await pedir("/pagina/", {
    metodo: "HEAD",
    cabeceras: { "Accept-Encoding": "br" },
  });
  assert.equal(r.estado, 200);
  assert.equal(r.cabeceras["content-encoding"], "br");
  assert.equal(r.cuerpo.length, 0);
});
```

Rojo tras la tarea 1: `codificacionAceptada` no existe (el archivo no enlaza) y nada trae `Content-Encoding`.

### Contrato

Todo en `portable/estatico.mjs`, con `node:zlib` (`createBrotliCompress`, `createGzip`, `brotliCompress`, `gzip`,
`constants`) y `promisify` de `node:util`.

1. `export function codificacionAceptada(cabecera)` → `"br"`, `"gzip"` o `null`.
   - No es cadena o está vacía → `null`.
   - Se separa por comas; cada elemento es `nombre[;q=valor]`, nombre en minúsculas y sin espacios. Sin `q`, vale 1;
     un `q` que no sea número vale 0.
   - Para `br` y para `gzip`: si el nombre aparece, manda su `q`; si no aparece y hay `*`, manda el `q` de `*`; si
     no, 0.
   - Devuelve `"br"` si su `q > 0`; si no, `"gzip"` si su `q > 0`; si no, `null`. El servidor prefiere `br`; no
     ordena por `q`.
2. Es comprimible un archivo cuya extensión está en `.html .css .js .json .xml .txt .csv .md .svg .webmanifest`
   **y** cuyo cuerpo mide 1024 bytes o más. Nunca `.zip`, `.webp`, `.png`, `.jpg`, `.avif`, `.woff2` ni lo
   desconocido.
3. Toda respuesta 200 o 304 de una extensión de esa lista lleva `Vary: Accept-Encoding`, se comprima o no.
4. Si es comprimible y `codificacionAceptada(req.headers["accept-encoding"])` devuelve algo:
   - cabeceras: las de la tarea 1, más `Content-Encoding`, y **sin** `Content-Length` (sale troceado);
   - `GET`: `await pipeline(createReadStream(archivo), compresor, res)`, con el mismo tratamiento de errores de la
     tarea 1; `HEAD`: `res.end()`.
   - `br`: `createBrotliCompress({ params: { [constants.BROTLI_PARAM_QUALITY]: 5, [constants.BROTLI_PARAM_SIZE_HINT]: info.size } })`.
     `gzip`: `createGzip({ level: 6 })`.
5. Portada inyectada y `/portable-runtime.js` (ya están en memoria): se comprimen **una vez por codificación** con
   `promisify(brotliCompress)` / `promisify(gzip)` y los mismos parámetros, y se guarda la **promesa** en un `Map`
   del cierre con clave `` `${codificacion}:${etag}` `` (así dos peticiones simultáneas no comprimen dos veces).
   Cuando cambia la clave de la portada (tarea 1, punto 8), se borran sus entradas. Estas dos respuestas sí llevan
   `Content-Length` (el del `Buffer` comprimido).
6. El `ETag` no cambia con la codificación (por eso es débil). El 304 nunca lleva `Content-Encoding`.
7. Las respuestas JSON de `/api/*` **no** se comprimen: `server.mjs` no cambia en esta tarea.

### Verificación

- Rojo: `bash $S/verificar.sh calidad-studio-estaticos 2 --rojo '~/bin/carga-segura studio-node-test -- node --test portable/tests/estatico-compresion.test.mjs'` → 0.
- Verde: `bash $S/verificar.sh calidad-studio-estaticos 2 '~/bin/carga-segura studio-node-test -- node --test portable/tests/estatico-compresion.test.mjs'` → `exit=0`, 10 tests `pass`, 0 `fail`.
- Regresión: `bash $S/verificar.sh calidad-studio-estaticos 2 '~/bin/carga-segura studio-node-test -- npm test --prefix portable'` → `exit=0`, 0 `fail`.

### Criterios de aceptación

- Con `br` aceptado, HTML, CSS, JS, JSON, XML, SVG y texto de 1024 bytes o más salen en brotli; con solo `gzip`,
  en gzip; sin ninguno, sin comprimir. El contenido descomprimido es idéntico al archivo.
- Los `.zip` y las imágenes nunca llevan `Content-Encoding`.
- La portada no se comprime en cada petición.
- No se usó `CARGA_MAX*`; lo pesado corrió con `~/bin/carga-segura`.

Commit: los dos archivos de «Archivos».

## Tarea 3: una entrada mal formada responde 4xx y no tumba el proceso (HSD-06)

Archivos: `portable/server.mjs`, `portable/estatico.mjs`, `portable/tests/entradas-invalidas.test.mjs` (nuevo).

### Test de aceptación (archivo nuevo `portable/tests/entradas-invalidas.test.mjs`)

```js
// Una entrada mal formada es un error del cliente (4xx): no un 503, no una
// línea `request_failed` y, sobre todo, no la caída del proceso (HSD-06).

import test, { before, after } from "node:test";
import assert from "node:assert/strict";
import { spawn } from "node:child_process";
import http from "node:http";
import net from "node:net";
import path from "node:path";
import { fileURLToPath } from "node:url";

const aqui = path.dirname(fileURLToPath(import.meta.url));
const portable = path.resolve(aqui, "..");
const TOKEN = "token-de-prueba-de-las-entradas-0123456789";

let hijo, puerto;
let salida = "";

function puertoLibre() {
  return new Promise((resolve, reject) => {
    const s = net.createServer();
    s.on("error", reject);
    s.listen(0, "127.0.0.1", () => {
      const { port } = s.address();
      s.close(() => resolve(port));
    });
  });
}

async function esperarA(condicion, ms = 15000) {
  const limite = Date.now() + ms;
  for (;;) {
    if (await condicion()) return;
    if (Date.now() > limite)
      throw Error("tiempo agotado esperando la condición");
    await new Promise((r) => setTimeout(r, 50));
  }
}

// Petición cruda: `fetch` normaliza la ruta y aquí importa mandarla tal cual.
function pedir(ruta, { metodo = "GET", cuerpo } = {}) {
  return new Promise((resolve, reject) => {
    const cabeceras =
      cuerpo === undefined
        ? {}
        : {
            "Content-Type": "application/json",
            "Content-Length": Buffer.byteLength(cuerpo),
          };
    const req = http.request(
      {
        host: "127.0.0.1",
        port: puerto,
        path: ruta,
        method: metodo,
        headers: cabeceras,
        agent: false,
      },
      (res) => {
        const trozos = [];
        res.on("data", (c) => trozos.push(c));
        res.on("error", reject);
        res.on("end", () => {
          const texto = Buffer.concat(trozos).toString();
          let json = null;
          try {
            json = JSON.parse(texto);
          } catch {}
          resolve({ estado: res.statusCode, json });
        });
      },
    );
    req.on("error", reject);
    req.end(cuerpo);
  });
}

async function vivo() {
  try {
    return (await fetch(`http://127.0.0.1:${puerto}/api/health`)).ok;
  } catch {
    return false;
  }
}

before(async () => {
  puerto = await puertoLibre();
  const env = {
    ...process.env,
    ADMIN_API_TOKEN: TOKEN,
    PORT: String(puerto),
    APP_URL: "http://localhost:8080",
    N8N_CHAT_URL: "",
    N8N_CHAT_TOKEN: "",
  };
  delete env.TRUSTED_PROXY_HOPS;
  hijo = spawn(
    process.execPath,
    [
      "--import",
      path.join(portable, "tests", "pg-falso.mjs"),
      path.join(portable, "server.mjs"),
    ],
    { env, stdio: ["ignore", "pipe", "pipe"] },
  );
  hijo.stdout.on("data", (d) => (salida += d.toString()));
  hijo.stderr.on("data", (d) => (salida += d.toString()));
  await esperarA(vivo);
});

after(() => {
  if (hijo) hijo.kill("SIGTERM");
});

test("Una ruta que no es una URL válida responde 400 y no tumba el proceso", async () => {
  // Hoy `new URL("//", …)` lanza fuera del try y el proceso muere.
  const r = await pedir("//");
  assert.equal(r.estado, 400);
  assert.ok(await vivo(), "el servidor murió con GET //");
  assert.equal(hijo.exitCode, null);
});

test("Una ruta con codificación rota o un byte nulo responde 400", async () => {
  for (const ruta of ["/%E0%A4%A", "/a%00b", "/%"]) {
    const r = await pedir(ruta);
    assert.equal(r.estado, 400, ruta);
    assert.equal(typeof r.json?.error, "string");
  }
});

test("El asistente responde 400 a un JSON roto y 422 a uno sin pregunta", async () => {
  const roto = await pedir("/api/chat", { metodo: "POST", cuerpo: "{" });
  assert.equal(roto.estado, 400);

  for (const cuerpo of ["null", "[]", '"hola"', '{"question":7}']) {
    const r = await pedir("/api/chat", { metodo: "POST", cuerpo });
    assert.equal(r.estado, 422, cuerpo);
  }
});

test("Un cuerpo de más de 16 kB responde 413", async () => {
  const r = await pedir("/api/chat", {
    metodo: "POST",
    cuerpo: JSON.stringify({ question: "x".repeat(20000) }),
  });
  assert.equal(r.estado, 413);
});

test("Lo que ya respondía bien no cambia", async () => {
  const sinAsistente = await pedir("/api/chat", {
    metodo: "POST",
    cuerpo: JSON.stringify({ question: "¿Qué hacen?" }),
  });
  assert.equal(sinAsistente.estado, 503);
  assert.equal(sinAsistente.json.mode, "unconfigured");

  const cotizacion = await pedir("/api/quotes", { metodo: "POST", cuerpo: "{" });
  assert.equal(cotizacion.estado, 422);

  const inexistente = await pedir("/no-existe.html");
  assert.equal(inexistente.estado, 404);
});

test("Ninguna de esas entradas deja request_failed en el registro", async () => {
  assert.ok(await vivo());
  assert.ok(
    !salida.includes("request_failed"),
    "una entrada inválida no es una falla del servicio:\n" + salida,
  );
});
```

Rojo hoy: `GET //` mata el proceso (la petición termina en error de conexión y los tests siguientes no encuentran
servidor); sin eso, las rutas rotas y el JSON roto dan 503.

### Contrato

1. `portable/server.mjs:71`: la URL se interpreta dentro de un `try` propio.
   ```js
   let url;
   try {
     url = new URL(req.url, "http://local");
   } catch {
     return json(res, 400, { error: "Solicitud inválida." });
   }
   ```
2. `body()` (`:42-51`): los errores llevan estado.
   - más de 16000 bytes → `throw Object.assign(Error("Body too large"), { status: 413 })`;
   - `JSON.parse` que falla → `throw Object.assign(Error("Invalid JSON"), { status: 400 })`.
3. `/api/quotes` (`:88-97`) **no cambia**: su `catch` sigue respondiendo 422 a todo. Es terreno de HSD-03.
4. `/api/chat` (`:106-112`): la validación pasa a `typeof b?.question !== "string"` (con `null` responde 422).
5. `catch` general (`:252-258`), antes del `console.error`:
   - `if (res.headersSent) return res.destroy();`
   - `if (e.status === 413) { res.setHeader("Connection", "close"); return json(res, 413, { error: "Cuerpo demasiado grande." }); }`
   - `if (e.status === 400) return json(res, 400, { error: "Solicitud inválida." });`
   - el `ENOENT` → 404 que ya existe se conserva; el 503 y `request_failed` quedan para las fallas de verdad.
6. `portable/estatico.mjs`, al principio de `servir`:
   ```js
   let decodificada;
   try {
     decodificada = decodeURIComponent(pathname);
   } catch {
     /* 400 {"error":"Solicitud inválida."}, JSON y no-store */
   }
   if (decodificada.includes("\0")) /* el mismo 400 */;
   ```
   y la guardia usa `path.resolve(raiz, "." + decodificada)`. La comparación con `raiz + path.sep` no se toca.

### Verificación

- Rojo: `bash $S/verificar.sh calidad-studio-estaticos 3 --rojo '~/bin/carga-segura studio-node-test -- node --test portable/tests/entradas-invalidas.test.mjs'` → 0.
- Verde: `bash $S/verificar.sh calidad-studio-estaticos 3 '~/bin/carga-segura studio-node-test -- node --test portable/tests/entradas-invalidas.test.mjs'` → `exit=0`, 6 tests `pass`, 0 `fail`.
- Regresión: `bash $S/verificar.sh calidad-studio-estaticos 3 '~/bin/carga-segura studio-node-test -- npm test --prefix portable'` → `exit=0`, 0 `fail`.

### Criterios de aceptación

- `GET //` responde 400 y el proceso sigue vivo.
- Ruta con codificación rota o byte nulo → 400. JSON roto en el asistente → 400; sin pregunta → 422; cuerpo de más
  de 16 kB → 413.
- `/api/quotes`, el 404 y el 503 del asistente sin configurar responden igual que antes.
- Ninguna de esas entradas escribe `request_failed`.
- No se usó `CARGA_MAX*`; lo pesado corrió con `~/bin/carga-segura`.

Commit: los tres archivos de «Archivos».

## Verificación final

Desde la raíz del worktree, cada una con `bash $S/verificar.sh calidad-studio-estaticos final '<comando>'`:

- `~/bin/carga-segura studio-node-test -- npm test --prefix portable` → `exit=0`, 0 `fail` (los 7 archivos que ya
  existían más los 3 nuevos de este plan).
- `node --check portable/server.mjs && node --check portable/estatico.mjs && node --check portable/auditoria.mjs` → `exit=0`.
- `test -z "$(git diff --name-only origin/main -- dist package.json package-lock.json portable/package.json portable/package-lock.json portable/security.mjs portable/tests/security.test.mjs .github src tests scripts)"` → `exit=0`: no se tocó nada de la rama `cms-html-saneado`, ni dependencias, ni `dist/`.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- HSD-02 (HTML y URL del CMS, CSP): lo lleva la rama `feature/cms-html-saneado`. No se tocan `package.json`,
  `package-lock.json`, `src/lib/**`, `tests/*.test.ts`, `scripts/csp-hashes.mjs`, `portable/csp.mjs`,
  `portable/security.mjs`, `portable/tests/security.test.mjs`, `portable/tests/csp*.test.mjs` ni
  `.github/workflows/docker.yml`.
- HSD-03 (anti-bot, doble confirmación, plazo de conservación) y el manejador de `/api/quotes`
  (`portable/server.mjs:88-104`, `portable/core.mjs`).
- HSD-05 (kit Laravel), HSD-07 (digest de la imagen, `public/_headers`) y HSD-08 (accesibilidad del formulario,
  `portable/public/runtime.js`).
- `.env` y `.env.example`. Pantallas nuevas, textos y diseño.
- Precomprimir en el build, mover la inyección del runtime al build y cualquier cambio a `dist/`,
  `astro.config.mjs` o los scripts de build.
- Confiar en `CF-Connecting-IP` u otra cabecera de un proveedor; lista de proxies por CIDR; límite compartido entre
  réplicas. Configurar Traefik o el túnel. Borrar `portable/Caddyfile`.
- Peticiones de rango (`Range`). Seguir o rechazar enlaces simbólicos dentro de `dist/`.
- Push, PR, merge y despliegue.

PLAN_LISTO
