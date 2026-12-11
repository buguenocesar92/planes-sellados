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
  `bash $S/verificar.sh calidad-studio-seguridad <N|final> [--rojo] '<comando>'`, con el comando **literal** de la tarea.
- No toques `dist/` (está versionado; estas pruebas no lo necesitan ni lo modifican).


**Alcance de este plan:** solo HSD-01 (tareas 1 y 2). Se construye DESPUÉS del plan `calidad-studio-estaticos` (HSD-04 y HSD-06), ya commiteado en esta rama: `portable/estatico.mjs` ya existe y no se modifica aquí; los `archivo:línea` de `portable/server.mjs` se ubican por el texto citado, porque ese plan movió las líneas.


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
  marcha; el test de la tarea 5 del plan original (otro plan de esta rama) lo reproduce.
- `:253` solo trata `ENOENT`: `/index.html/x` (`ENOTDIR`) también da 503.

**Choque con la rama `feature/cms-html-saneado` (HSD-02).** Esa rama hoy solo tiene su plan. Según ese plan va a
tocar: `package.json`, `package-lock.json`, `src/lib/**`, `tests/*.test.ts`, `scripts/csp-hashes.mjs`,
`portable/csp.mjs`, `portable/security.mjs`, `portable/tests/security.test.mjs`, `portable/tests/csp*.test.mjs` y
`.github/workflows/docker.yml:31`. Este plan no toca ninguno de esos archivos. `portable/server.mjs` no lo toca
aquella rama.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa puntuales, sin 3 casos ni acoplamiento probado. Sacar el límite y el estático a dos módulos es extraer funciones para poder probarlas, no un patrón.

## Tarea 1: la IP del cliente sale de `X-Forwarded-For` solo con saltos de confianza declarados (HSD-01)

Archivos: `portable/auditoria.mjs`, `portable/server.mjs` (solo el comentario de `:53-58`),
`portable/tests/ip-confianza.test.mjs` (nuevo), `portable/tests/auditoria.test.mjs`,
`portable/tests/ratelimit.test.mjs`, `portable/tests/integracion-admin.test.mjs`, `compose.yaml`,
`portable/README.md`, `README.md`.

### Test de aceptación (archivo nuevo `portable/tests/ip-confianza.test.mjs`)

```js
// La IP del cliente solo sale de X-Forwarded-For cuando el operador declaró
// cuántos proxies de confianza hay delante (TRUSTED_PROXY_HOPS). Sin esa
// declaración, la cabecera la escribe cualquiera y no se usa (HSD-01).

import test, { after } from "node:test";
import assert from "node:assert/strict";
import { spawn } from "node:child_process";
import net from "node:net";
import path from "node:path";
import { fileURLToPath } from "node:url";
import {
  EVENTO_DE_ACCESO,
  ipDeCliente,
  saltosDeConfianza,
} from "../auditoria.mjs";

const aqui = path.dirname(fileURLToPath(import.meta.url));
const portable = path.resolve(aqui, "..");
const TOKEN = "token-de-prueba-de-la-confianza-0123456789";
const RUTA = "/api/ratelimit-prueba";
const hijos = [];

function peticion(cabeceras = {}, remoteAddress = "172.18.0.2") {
  return { headers: cabeceras, socket: { remoteAddress } };
}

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

function entorno(saltos, puerto) {
  const env = {
    ...process.env,
    ADMIN_API_TOKEN: TOKEN,
    PORT: String(puerto),
    APP_URL: "http://localhost:8080",
  };
  delete env.TRUSTED_PROXY_HOPS;
  if (saltos !== undefined) env.TRUSTED_PROXY_HOPS = saltos;
  return env;
}

function lanzar(saltos, puerto) {
  const hijo = spawn(
    process.execPath,
    [
      "--import",
      path.join(portable, "tests", "pg-falso.mjs"),
      path.join(portable, "server.mjs"),
    ],
    { env: entorno(saltos, puerto), stdio: ["ignore", "pipe", "pipe"] },
  );
  hijos.push(hijo);
  return hijo;
}

async function levantar(saltos) {
  const puerto = await puertoLibre();
  const hijo = lanzar(saltos, puerto);
  const estado = { puerto, salida: "" };
  hijo.stdout.on("data", (d) => (estado.salida += d.toString()));
  hijo.stderr.on("data", (d) => (estado.salida += d.toString()));
  await esperarA(async () => {
    try {
      return (await fetch(`http://127.0.0.1:${puerto}/api/health`)).ok;
    } catch {
      return false;
    }
  });
  return estado;
}

async function pedir(puerto, cabeceras = {}, ruta = RUTA) {
  const r = await fetch(`http://127.0.0.1:${puerto}${ruta}`, {
    headers: cabeceras,
  });
  await r.arrayBuffer();
  return r.status;
}

after(() => {
  for (const hijo of hijos) hijo.kill("SIGTERM");
});

test("Sin proxy de confianza se ignoran X-Forwarded-For y X-Real-IP", () => {
  const req = peticion(
    { "x-forwarded-for": "1.2.3.4", "x-real-ip": "5.6.7.8" },
    "203.0.113.5",
  );
  assert.equal(ipDeCliente(req, 0), "203.0.113.5");
});

test("Con un salto de confianza vale el último elemento de la cadena", () => {
  const req = peticion({ "x-forwarded-for": "1.2.3.4, 203.0.113.5" });
  assert.equal(ipDeCliente(req, 1), "203.0.113.5");
});

test("Dos visitantes tras dos proxies no comparten identidad", () => {
  const a = peticion({ "x-forwarded-for": "203.0.113.5, 172.18.0.7" });
  const b = peticion({ "x-forwarded-for": "198.51.100.9, 172.18.0.7" });
  assert.equal(ipDeCliente(a, 2), "203.0.113.5");
  assert.equal(ipDeCliente(b, 2), "198.51.100.9");
  // Lo que el cliente antepone no cambia el resultado.
  const c = peticion({
    "x-forwarded-for": "9.9.9.9, 203.0.113.5, 172.18.0.7",
  });
  assert.equal(ipDeCliente(c, 2), "203.0.113.5");
});

test("Una cadena más corta que los saltos declarados no se usa", () => {
  const req = peticion({ "x-forwarded-for": "1.2.3.4" }, "172.18.0.2");
  assert.equal(ipDeCliente(req, 2), "172.18.0.2");
  assert.equal(ipDeCliente(peticion({}, "172.18.0.2"), 1), "172.18.0.2");
});

test("Un elemento que no es una IP no llega a la bitácora", () => {
  for (const basura of ["<script>", "unknown", '1.2.3.4"\n{"evento":"x"}']) {
    const req = peticion({ "x-forwarded-for": basura }, "172.18.0.2");
    assert.equal(ipDeCliente(req, 1), "172.18.0.2");
  }
  const v6 = peticion({ "x-forwarded-for": "2001:db8::1" });
  assert.equal(ipDeCliente(v6, 1), "2001:db8::1");
});

test("X-Real-IP nunca decide, con o sin saltos", () => {
  const req = peticion({ "x-real-ip": "198.51.100.7" }, "172.18.0.2");
  assert.equal(ipDeCliente(req, 0), "172.18.0.2");
  assert.equal(ipDeCliente(req, 1), "172.18.0.2");
  assert.equal(ipDeCliente({ headers: {} }, 1), "unknown");
});

test("TRUSTED_PROXY_HOPS es un entero entre 0 y 5; vacío significa 0", () => {
  assert.equal(saltosDeConfianza(undefined), 0);
  assert.equal(saltosDeConfianza(""), 0);
  assert.equal(saltosDeConfianza("0"), 0);
  assert.equal(saltosDeConfianza("2"), 2);
  assert.equal(saltosDeConfianza("5"), 5);
  for (const malo of ["-1", "6", "1.5", "abc", "1 ", "0x1"])
    assert.throws(() => saltosDeConfianza(malo), /TRUSTED_PROXY_HOPS/);
});

test("Por omisión el servidor no cree en X-Forwarded-For", async () => {
  const { puerto } = await levantar(undefined);
  // Petición 1: intento al panel con una IP inventada. Queda en la bitácora.
  const r = await fetch(`http://127.0.0.1:${puerto}/api/admin/quotes`, {
    headers: {
      Authorization: "Bearer token-incorrecto-de-prueba-0123456789",
      "X-Forwarded-For": "203.0.113.200",
      "X-Real-IP": "203.0.113.201",
    },
  });
  await r.arrayBuffer();
  assert.equal(r.status, 401);

  // Peticiones 2 a 15: cada una dice venir de una IP distinta.
  for (let i = 2; i <= 15; i++) {
    const s = await pedir(puerto, {
      "X-Forwarded-For": `203.0.113.${i}`,
      "X-Real-IP": `198.51.100.${i}`,
    });
    assert.equal(s, 404, `la petición ${i} todavía cabe en el cubo`);
  }
  // Petición 16: hoy pasa (cubo nuevo por cada IP inventada); debe rebotar.
  assert.equal(
    await pedir(puerto, { "X-Forwarded-For": "203.0.113.99" }),
    429,
    "inventar X-Forwarded-For no puede abrir un cubo nuevo",
  );
});

test("La bitácora registra la IP del socket cuando no hay proxy de confianza", async () => {
  const servidor = await levantar(undefined);
  const r = await fetch(
    `http://127.0.0.1:${servidor.puerto}/api/admin/quotes`,
    {
      headers: {
        Authorization: "Bearer token-incorrecto-de-prueba-0123456789",
        "X-Forwarded-For": "203.0.113.200",
      },
    },
  );
  await r.arrayBuffer();
  assert.equal(r.status, 401);
  const lineas = () =>
    servidor.salida
      .split("\n")
      .filter((l) => l.includes(`"evento":"${EVENTO_DE_ACCESO}"`))
      .map((l) => JSON.parse(l));
  await esperarA(() => lineas().length > 0);
  assert.equal(lineas()[0].ip, "127.0.0.1");
  assert.ok(!servidor.salida.includes("203.0.113.200"));
});

test("Con TRUSTED_PROXY_HOPS=2 cada visitante tiene su propio cubo", async () => {
  const { puerto } = await levantar("2");
  const visitanteA = { "X-Forwarded-For": "203.0.113.5, 172.18.0.7" };
  const visitanteB = { "X-Forwarded-For": "198.51.100.9, 172.18.0.7" };
  for (let i = 1; i <= 15; i++)
    assert.equal(await pedir(puerto, visitanteA), 404);
  assert.equal(await pedir(puerto, visitanteA), 429);
  assert.equal(
    await pedir(puerto, visitanteB),
    404,
    "un visitante no puede agotar el cubo de todos los demás",
  );
});

test("Un TRUSTED_PROXY_HOPS inválido impide arrancar", async () => {
  const hijo = lanzar("abc", await puertoLibre());
  const codigo = await Promise.race([
    new Promise((resolve) => hijo.on("exit", (c) => resolve(c))),
    new Promise((resolve) => setTimeout(() => resolve("sigue-vivo"), 8000)),
  ]);
  assert.notEqual(
    codigo,
    "sigue-vivo",
    "el servidor arrancó con un valor inválido",
  );
  assert.notEqual(codigo, 0);
});
```

Rojo hoy: `saltosDeConfianza` no existe (el archivo no enlaza). Aunque existiera, la petición 16 con una IP
inventada distinta recibe 404 y la bitácora guarda `203.0.113.200`.

### Contrato

1. `portable/auditoria.mjs`, con `import { isIP } from "node:net";`:
   - `export function saltosDeConfianza(valor = process.env.TRUSTED_PROXY_HOPS)`: `undefined` o `""` → `0`. Si
     `valor` cumple `/^[0-5]$/` → ese entero. Cualquier otra cosa →
     `throw Error("TRUSTED_PROXY_HOPS debe ser un entero entre 0 y 5")`.
   - `const SALTOS = saltosDeConfianza();` a nivel de módulo: un valor inválido impide importar el módulo y, por lo
     tanto, arrancar el servidor (mismo criterio que `ADMIN_API_TOKEN` en `server.mjs:23-24`).
   - `export function ipDeCliente(req, saltos = SALTOS)`:
     ```js
     const remota = req?.socket?.remoteAddress || "unknown";
     if (saltos === 0) return remota;
     const cadena = req?.headers?.["x-forwarded-for"];
     if (typeof cadena !== "string") return remota;
     const partes = cadena.split(",").map((p) => p.trim()).filter(Boolean);
     if (partes.length < saltos) return remota;
     const candidata = partes[partes.length - saltos];
     return isIP(candidata) ? candidata : remota;
     ```
     `X-Real-IP` deja de leerse. **El valor por omisión seguro es 0: no creer en la cabecera.** Con `N` saltos se
     toma el elemento `N` contando desde la derecha: cada proxy de confianza añade la dirección de quien le habló.
   - Reescribe el comentario de `:56-64` para que explique esto y no «el último elemento».
2. `portable/server.mjs:53-58`: actualiza solo el comentario (el cubo usa la IP de confianza según
   `TRUSTED_PROXY_HOPS`). El cuerpo de `limited` no cambia en esta tarea.
3. `portable/tests/auditoria.test.mjs:112-135`: reemplaza ese test completo por
   ```js
   test("La IP sale de X-Forwarded-For solo con saltos de confianza", () => {
     const cadena = peticionFalsa(
       { "x-forwarded-for": "1.2.3.4, 5.6.7.8, 9.10.11.12" },
       { remoteAddress: "127.0.0.1" },
     );
     assert.equal(ipDeCliente(cadena, 1), "9.10.11.12");
     assert.equal(ipDeCliente(cadena, 2), "5.6.7.8");
     assert.equal(ipDeCliente(cadena, 0), "127.0.0.1");
     assert.equal(
       ipDeCliente(peticionFalsa({}, { remoteAddress: "127.0.0.1" }), 1),
       "127.0.0.1",
     );
     assert.equal(ipDeCliente(peticionFalsa(), 1), "unknown");
   });
   ```
   (`peticionFalsa(cabeceras, socket)` está en `:39-41` de ese archivo.)
4. `portable/tests/ratelimit.test.mjs:71-76` y `portable/tests/integracion-admin.test.mjs:73-77`: añade
   `TRUSTED_PROXY_HOPS: "1",` al `env` del `spawn`. Nada más cambia en esos dos archivos.
5. `compose.yaml`, servicio `app`, bloque `environment`: añade `TRUSTED_PROXY_HOPS: ${TRUSTED_PROXY_HOPS:-1}`. El
   compose es el de Coolify: Traefik delante y sin `ports:`. El 1 vive en el despliegue, no en el código.
6. `portable/README.md` (párrafo de `:40`) y `README.md` (lista de variables opcionales, `:48-52`): documenta
   `TRUSTED_PROXY_HOPS`. Sin definir = 0 = se usa la IP del socket. 1 = un proxy (Traefik). 2 = túnel + Traefik,
   **solo si** Traefik está configurado para confiar en el túnel y conservar la cadena. Con un override local que
   publique el puerto, déjalo en 0.

### Verificación

- Rojo: `bash $S/verificar.sh calidad-studio-seguridad 1 --rojo '~/bin/carga-segura studio-node-test -- node --test portable/tests/ip-confianza.test.mjs'` → 0 (el comando falló).
- Verde: `bash $S/verificar.sh calidad-studio-seguridad 1 '~/bin/carga-segura studio-node-test -- node --test portable/tests/ip-confianza.test.mjs'` → `exit=0`, 11 tests `pass`, 0 `fail`.
- Regresión: `bash $S/verificar.sh calidad-studio-seguridad 1 '~/bin/carga-segura studio-node-test -- npm test --prefix portable'` → `exit=0`, 0 `fail`.

### Criterios de aceptación

- Sin `TRUSTED_PROXY_HOPS`, ninguna cabecera cambia el cubo ni la IP de la bitácora.
- Con 2 saltos, dos visitantes distintos tienen cubos distintos.
- Un valor inválido impide arrancar. Un elemento que no es IP nunca llega a la bitácora.
- No se usó `CARGA_MAX*`; lo pesado corrió con `~/bin/carga-segura`.

Commit: los nueve archivos de «Archivos».

## Tarea 2: el mapa de cubos tiene tope y expulsa (HSD-01)

Archivos: `portable/limite.mjs` (nuevo), `portable/server.mjs`, `portable/tests/limite.test.mjs` (nuevo).

### Test de aceptación (archivo nuevo `portable/tests/limite.test.mjs`)

```js
// El mapa de cubos del límite de peticiones tiene tope: no puede crecer sin
// fin por más claves distintas que lleguen (HSD-01, CWE-770).

import test from "node:test";
import assert from "node:assert/strict";
import fs from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";
import { crearLimitador } from "../limite.mjs";

const aqui = path.dirname(fileURLToPath(import.meta.url));
const portable = path.resolve(aqui, "..");

function reloj(inicio = 1_000_000) {
  let t = inicio;
  return { ahora: () => t, avanzar: (ms) => (t += ms) };
}

test("Deja pasar 15 por ventana y rebota la 16ª", () => {
  const r = reloj();
  const l = crearLimitador({ ahora: r.ahora });
  for (let i = 1; i <= 15; i++) assert.equal(l.excedido("a"), false);
  assert.equal(l.excedido("a"), true);
  assert.equal(l.excedido("b"), false, "el límite es por clave");
});

test("La ventana se reinicia al vencer", () => {
  const r = reloj();
  const l = crearLimitador({ maximo: 2, ventanaMs: 1000, ahora: r.ahora });
  l.excedido("a");
  l.excedido("a");
  assert.equal(l.excedido("a"), true);
  r.avanzar(1001);
  assert.equal(l.excedido("a"), false);
});

test("El mapa nunca supera el tope, lleguen las claves que lleguen", () => {
  const r = reloj();
  const l = crearLimitador({ tope: 50, ahora: r.ahora });
  for (let i = 0; i < 5000; i++) {
    l.excedido("ip-" + i);
    assert.ok(l.tamano <= 50, `tamaño ${l.tamano} tras ${i + 1} claves`);
  }
  assert.equal(l.tamano, 50);
});

test("Al llenarse se expulsa el cubo más antiguo, no el recién llegado", () => {
  const r = reloj();
  const l = crearLimitador({ maximo: 1, tope: 3, ahora: r.ahora });
  l.excedido("vieja");
  r.avanzar(10);
  l.excedido("media");
  r.avanzar(10);
  l.excedido("nueva");
  r.avanzar(10);
  l.excedido("ultima"); // no cabe: sale "vieja"
  assert.equal(l.tamano, 3);
  assert.equal(l.excedido("ultima"), true, "la recién llegada conserva su cuenta");
  assert.equal(l.excedido("nueva"), true, "las vivas más nuevas no se tocan");
  assert.equal(l.excedido("media"), true);
});

test("Antes de expulsar un cubo vivo se limpian los vencidos", () => {
  const r = reloj();
  const l = crearLimitador({
    maximo: 1,
    ventanaMs: 1000,
    tope: 3,
    ahora: r.ahora,
  });
  l.excedido("a");
  l.excedido("b");
  r.avanzar(900);
  l.excedido("agotada");
  assert.equal(l.excedido("agotada"), true);
  r.avanzar(200); // "a" y "b" vencieron; "agotada" sigue viva
  l.excedido("c");
  assert.equal(l.tamano, 2, "quedan solo «agotada» y «c»");
  assert.equal(
    l.excedido("agotada"),
    true,
    "llenar el mapa no puede perdonarle el límite a quien ya lo agotó",
  );
});

test("purgar() borra los cubos vencidos", () => {
  const r = reloj();
  const l = crearLimitador({ ventanaMs: 1000, ahora: r.ahora });
  l.excedido("a");
  l.excedido("b");
  r.avanzar(1001);
  l.purgar();
  assert.equal(l.tamano, 0);
});

test("El servidor usa el limitador con tope y ya no un Map suelto", () => {
  const fuente = fs.readFileSync(path.join(portable, "server.mjs"), "utf8");
  assert.match(fuente, /from "\.\/limite\.mjs"/);
  assert.match(fuente, /crearLimitador\(/);
  assert.ok(!/new Map\(/.test(fuente), "server.mjs no debe tener su propio Map");
  const inicio = fuente.indexOf("function limited(");
  const cuerpo = fuente.slice(inicio, fuente.indexOf("\n}", inicio));
  assert.match(cuerpo, /ipDeCliente\(req\)/);
});
```

Rojo hoy: `portable/limite.mjs` no existe.

### Contrato

1. Archivo nuevo `portable/limite.mjs`, sin dependencias:
   ```js
   export function crearLimitador({
     maximo = 15,
     ventanaMs = 60000,
     tope = 10000,
     ahora = Date.now,
   } = {}) {
     const cubos = new Map();
     function purgar() {
       const t = ahora();
       for (const [clave, c] of cubos) if (c.hasta <= t) cubos.delete(clave);
     }
     function excedido(clave) {
       const t = ahora();
       let c = cubos.get(clave);
       if (!c || c.hasta <= t) {
         if (!c && cubos.size >= tope) {
           purgar();
           if (cubos.size >= tope) cubos.delete(cubos.keys().next().value);
         }
         c = { cuenta: 0, hasta: t + ventanaMs };
         cubos.delete(clave);
         cubos.set(clave, c);
       }
       c.cuenta++;
       return c.cuenta > maximo;
     }
     return {
       excedido,
       purgar,
       get tamano() {
         return cubos.size;
       },
     };
   }
   ```
   `Map` itera en orden de inserción, así que la primera clave es la del cubo más antiguo. Expulsar en vez de
   rechazar es a propósito: rechazar claves nuevas con el mapa lleno dejaría fuera a los visitantes legítimos.
2. `portable/server.mjs`:
   - importa `crearLimitador` de `"./limite.mjs"`;
   - reemplaza `:25-29` por `const limitador = crearLimitador();` y
     `setInterval(() => limitador.purgar(), 60000).unref();`;
   - `limited` (`:52-68`) queda `function limited(req) { return limitador.excedido(ipDeCliente(req)); }`, con su
     comentario. Tiene que seguir llamándose `limited` y contener `ipDeCliente(req)`:
     `portable/tests/ratelimit.test.mjs:135-150` lo comprueba leyendo el fuente.
   - No queda ningún `new Map(` en `server.mjs`.
   El tope es la constante por omisión (10 000 cubos, del orden de 1 MB). No se añade variable de entorno.

### Verificación

- Rojo: `bash $S/verificar.sh calidad-studio-seguridad 2 --rojo '~/bin/carga-segura studio-node-test -- node --test portable/tests/limite.test.mjs'` → 0.
- Verde: `bash $S/verificar.sh calidad-studio-seguridad 2 '~/bin/carga-segura studio-node-test -- node --test portable/tests/limite.test.mjs'` → `exit=0`, 7 tests `pass`, 0 `fail`.
- Regresión: `bash $S/verificar.sh calidad-studio-seguridad 2 '~/bin/carga-segura studio-node-test -- npm test --prefix portable'` → `exit=0`, 0 `fail`.

### Criterios de aceptación

- El mapa nunca pasa de `tope` entradas. Primero salen los vencidos; después, el más antiguo.
- Quien ya agotó su límite no lo recupera porque el mapa se llene con otras claves mientras siga habiendo vencidos
  que limpiar.
- El límite observable (15 por minuto y por cliente, 429 en la 16ª) no cambia.
- No se usó `CARGA_MAX*`; lo pesado corrió con `~/bin/carga-segura`.

Commit: los tres archivos de «Archivos».

## Verificación final

Desde la raíz del worktree, cada una con `bash $S/verificar.sh calidad-studio-seguridad final '<comando>'`:

- `~/bin/carga-segura studio-node-test -- npm test --prefix portable` → `exit=0`, 0 `fail` (los 7 archivos que ya
  existían más los 5 nuevos).
- `node --check portable/server.mjs && node --check portable/estatico.mjs && node --check portable/limite.mjs && node --check portable/auditoria.mjs` → `exit=0`.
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
