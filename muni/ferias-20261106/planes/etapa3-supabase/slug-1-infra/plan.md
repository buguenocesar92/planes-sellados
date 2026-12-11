# Plan: Supabase autoalojado local en el Xeon (stack recortado, MFA TOTP y verificación en vivo del hash `$fbscrypt$`)

Slug: `sb-infra-local`. Repo `muni-graneros/venta-puestos`. Worktree **`/home/cesar/Dev/muni/.worktrees/vp-supabase`**,
rama **`feature/claude-supabase-migracion`** (creada desde `feature/claude-venta-servidor-20261106`, HEAD `794592b`).
**No se mergea a `develop` ni a `main`** (decisión de César: plan B y futuro). Todo corre en el Xeon; **nada se toca
en el VPS municipal**.

Instrucciones al constructor:

- Trabaja solo dentro de `/home/cesar/Dev/muni/.worktrees/vp-supabase`. Antes de empezar:
  `/home/cesar/Dev/scripts/sesion tomar . "sb-infra-local"`. Al terminar: `sesion soltar .`.
- Registra cada verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sb-infra-local <N|final> [--rojo] '<cmd>'`.
  El paso rojo se registra con `--rojo` **antes** de implementar.
- Commits: `git add <rutas exactas nuevas>` y luego `git commit --only -- <rutas>`. Nunca `git add -A` ni `git add .`.
  Mensajes en español, convencionales (`feat(supabase): …`, `test(supabase): …`, `chore(supabase): …`), **sin
  atribución a IA**. Un commit por tarea.
- Necesitas red: descarga de archivos de `raw.githubusercontent.com` (tag fijo) e imágenes Docker. Si el entorno no
  tiene red, detente y repórtalo; no inventes contenido de archivos oficiales.
- Memoria del Xeon: 62 GiB totales y **~3 GiB disponibles** al planificar. No levantes nada fuera de `sb.sh`. Si
  `sb.sh arriba` se niega por memoria, **no bajes el umbral**: repórtalo como bloqueo.
- Puertos: gateway `127.0.0.1:56321` y Postgres `127.0.0.1:56322`. No uses 8380, 87xx ni 97xx. Proyecto Compose
  `ferias-sb`, contenedores `ferias-sb-*`, candado `/tmp/claude-1000/supabase-ferias.lock`.
- Los secretos locales viven solo en `supabase/.env.local` (0600, ignorado por git). **Nunca** los imprimas en logs,
  commits ni en la salida de los tests. Los tests muestran nombres de variables, nunca valores.
- No modifiques nada bajo `app/` ni la skill del arquitecto. Herramientas: Node `v22.23.2` (está instalado) para
  `node --test`, Docker Compose `v5.5.1` (soporta las etiquetas `!override` y `!reset`). No se agregan dependencias npm.

## Diagnóstico

- No existe infraestructura Supabase en el repo: `ls /home/cesar/Dev/muni/.worktrees/vp-supabase` muestra solo
  `app docs emuladores Makefile README.md residuo-d3-incremento-exacto.md scripts seed verificar.sh`.
- `.gitignore:7-9` ignora `.env` y `.env.*`. Eso ignoraría el `.env.example` oficial vendorizado, así que hace falta
  una excepción `!supabase/oficial/.env.example`. `.gitignore:16-21` ya ignora `*.pem`/`*.key`.
- Compose oficial `self-hosted/v0.8.4` (5-nov-2026), en `docker/docker-compose.yml` del repo `supabase/supabase`:
  - `:70-108` `api-gw` (Envoy `v1.39.6`): `depends_on: studio` (`:87-89`) y `ports: ${API_GW_HTTP_PORT}:8000`
    (`:90-91`), que **publica en 0.0.0.0**.
  - `:109-248` `auth` (`supabase/gotrue:v2.197.0`). Las llaves asimétricas vienen comentadas (`#GOTRUE_JWT_KEYS`,
    `:151-152`), y también la MFA (`# GOTRUE_MFA_TOTP_*`, `:210-215`).
  - `:249-283` `rest`: `PGRST_JWT_SECRET: ${JWT_JWKS:-${JWT_SECRET}}` (`:275`).
  - `:284-330` `realtime`: `#API_JWT_JWKS` comentado (`:316-318`).
  - `:331-416` `storage` + `imgproxy`. No se usan: la app no importa `firebase/storage`.
  - `:417-433` `meta`.
  - `:434-477` `functions` (`edge-runtime:v1.77.9`): `#SUPABASE_JWKS` comentado (`:453-455`) y
    `VERIFY_JWT: "${FUNCTIONS_VERIFY_JWT}"`.
  - `:478-532` `db` (`supabase/postgres:17.6.1.136`): los datos van a un bind `./volumes/db/data` (`:492`) que
    quedaría dentro del repo.
  - `:533-586` `supavisor`.
  - Todos usan `container_name: supabase-*`, que chocaría con cualquier otro Supabase del host.
- `.env.example` oficial: `JWT_KEYS=` (`:52`), `JWT_JWKS=` (`:55`), `DISABLE_SIGNUP=false` (`:175`),
  `FUNCTIONS_VERIFY_JWT=false` (`:305`), `API_GW_HTTP_PORT=8000` (`:353`).
  - `utils/generate-keys.sh --update-env` y `utils/add-new-auth-keys.sh --update-env` reescriben el `.env` del
    **directorio actual**. El segundo usa `node` local (≥16) o Docker.
- GoTrue v2.197.0, `internal/crypto/password.go`:
  - `:37` `FirebaseScryptPrefix = "$fbscrypt"`.
  - `:61` regex `^\$fbscrypt\$v=…,n=…,r=…,p=…(,ss=…)?(,sk=…)?\$<salt>\$<hash>$`.
  - `:105-150`: `n` es el **exponente** (`memory = 1 << n`), no N.
  - `:322-333` scrypt(password, salt‖ss, N, r, p, 32) → AES-256-CTR con IV cero sobre la signer key.
  - `:341` `CompareHashAndPassword` lo despacha por prefijo.
- Vector oficial `firebase/scrypt` README:
  - signer key `jxspr8Ki0RYycVU8zykbdLGjFQ3McFUH0uiiTvC8pVMXAn210wjLNmdZJzxUECKbm0QsEmYUSDzZvpjeJ9WmXA==`.
  - Salt separator `Bw==`, rounds 8, mem_cost 14.
  - Salt `42xEC+ixf3L2lw==`, contraseña `user1password`.
  - Hash `lSrfV15cpx95/sZS2W9c9Kp6i/LVgQNDNC/qzrCnh1SAyZvqmZqAjTdn3aoItz+VHjoZilo78198JAdRuid5lQ==`.
  - El arquitecto lo reprodujo con `node:crypto` y coincide.
- Medición del Xeon (6-nov): `free -g` muestra 62 de total y 3 disponibles. Puertos 56321 y 56322 libres (`ss -ltn`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es configuración de infraestructura y scripts de shell sin
  variantes de comportamiento ni acoplamiento entre objetos.

## Tarea 1 — Vendorizar el paquete oficial `self-hosted/v0.8.4` con manifiesto sha256

Archivos nuevos:

- `supabase/scripts/vendorizar-oficial.sh`: descarga a `supabase/oficial/` **exactamente** esta lista desde
  `https://raw.githubusercontent.com/supabase/supabase/self-hosted/v0.8.4/docker/<ruta>`:
  - `docker-compose.yml`, `.env.example`
  - `utils/generate-keys.sh`, `utils/add-new-auth-keys.sh`
  - `volumes/api/envoy/{envoy.yaml,cds.yaml,lds.template.yaml,docker-entrypoint.sh}`
  - `volumes/db/{_supabase.sql,jwt.sql,logs.sql,pooler.sql,realtime.sql,roles.sql,webhooks.sql}`, `volumes/db/init/data.sql`
  - `volumes/functions/{deno.jsonc,hello/index.ts,main/index.ts,main/memory-pressure.ts}`
  - `volumes/snippets/.gitkeep`

  Usa `curl -fsSL --max-time 60`, `set -euo pipefail` y falla si alguna descarga falla. Escribe
  `supabase/oficial/VERSION` con `self-hosted/v0.8.4` y genera `supabase/oficial/MANIFIESTO.sha256`
  (`sha256sum` de cada archivo, rutas relativas a `supabase/oficial`, ordenadas con `LC_ALL=C sort`, sin incluir
  VERSION ni el propio manifiesto).
- `supabase/scripts/verificar-oficial.sh`: `cd supabase/oficial && sha256sum --check --quiet --strict MANIFIESTO.sha256`.
  Además falla si hay archivos bajo `supabase/oficial/` que no estén en el manifiesto (excepto `VERSION` y
  `MANIFIESTO.sha256`). Salida 0 = íntegro; 6 = alterado.
- `supabase/oficial/**`: el resultado de ejecutar el script una vez. Se commitea: el código de terceros queda
  auditable en el diff.
- `.gitignore`: agrega al final:
  ```
  # Supabase local (sb-infra-local)
  !supabase/oficial/.env.example
  supabase/.env.local
  ```

Test completo, `supabase/tests/oficial.test.mjs`:

```js
// node --test supabase/tests/oficial.test.mjs
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync, writeFileSync, existsSync } from "node:fs";
import { spawnSync } from "node:child_process";
import { join } from "node:path";

const RAIZ = new URL("../..", import.meta.url).pathname;
const OFICIAL = join(RAIZ, "supabase/oficial");
const ESPERADOS = [
  "docker-compose.yml", ".env.example", "utils/generate-keys.sh", "utils/add-new-auth-keys.sh",
  "volumes/api/envoy/envoy.yaml", "volumes/api/envoy/cds.yaml", "volumes/api/envoy/lds.template.yaml",
  "volumes/api/envoy/docker-entrypoint.sh", "volumes/db/_supabase.sql", "volumes/db/jwt.sql", "volumes/db/logs.sql",
  "volumes/db/pooler.sql", "volumes/db/realtime.sql", "volumes/db/roles.sql", "volumes/db/webhooks.sql",
  "volumes/db/init/data.sql", "volumes/functions/deno.jsonc", "volumes/functions/hello/index.ts",
  "volumes/functions/main/index.ts", "volumes/functions/main/memory-pressure.ts", "volumes/snippets/.gitkeep",
].sort();

const verificar = () => spawnSync("bash", [join(RAIZ, "supabase/scripts/verificar-oficial.sh")], { cwd: RAIZ, encoding: "utf8" });

test("la versión vendorizada es self-hosted/v0.8.4", () => {
  assert.equal(readFileSync(join(OFICIAL, "VERSION"), "utf8").trim(), "self-hosted/v0.8.4");
});

test("el manifiesto lista exactamente los archivos esperados", () => {
  const rutas = readFileSync(join(OFICIAL, "MANIFIESTO.sha256"), "utf8").trim().split("\n")
    .map((l) => l.replace(/^[0-9a-f]{64}\s+\*?/, "").replace(/^\.\//, "")).sort();
  assert.deepEqual(rutas, ESPERADOS);
});

test("las imágenes del compose oficial son las del tag fijado", () => {
  const compose = readFileSync(join(OFICIAL, "docker-compose.yml"), "utf8");
  for (const img of ["supabase/postgres:17.6.1.136", "supabase/gotrue:v2.197.0", "postgrest/postgrest:v14.18",
    "supabase/realtime:v2.148.3", "supabase/edge-runtime:v1.77.9", "envoyproxy/envoy:v1.39.6"]) {
    assert.ok(compose.includes(`image: ${img}`), `falta ${img}`);
  }
});

test("verificar-oficial.sh acepta el árbol íntegro", () => {
  const r = verificar();
  assert.equal(r.status, 0, r.stderr);
});

test("verificar-oficial.sh rechaza un archivo alterado y uno intruso", () => {
  const ruta = join(OFICIAL, "volumes/db/jwt.sql");
  const original = readFileSync(ruta);
  const intruso = join(OFICIAL, "intruso.txt");
  try {
    writeFileSync(ruta, Buffer.concat([original, Buffer.from("\n-- alterado\n")]));
    assert.equal(verificar().status, 6);
    writeFileSync(ruta, original);
    writeFileSync(intruso, "x");
    assert.equal(verificar().status, 6);
  } finally {
    writeFileSync(ruta, original);
    if (existsSync(intruso)) spawnSync("rm", ["-f", intruso]);
  }
  assert.equal(verificar().status, 0);
});

test(".gitignore conserva el .env.example oficial e ignora el .env.local", () => {
  const r1 = spawnSync("git", ["check-ignore", "-q", "supabase/oficial/.env.example"], { cwd: RAIZ });
  const r2 = spawnSync("git", ["check-ignore", "-q", "supabase/.env.local"], { cwd: RAIZ });
  assert.equal(r1.status, 1, "el .env.example oficial no debe ignorarse");
  assert.equal(r2.status, 0, "el .env.local debe ignorarse");
});
```

Verificación: `node --test supabase/tests/oficial.test.mjs` muestra `# fail 0` (antes de implementar: falla por
ENOENT). Criterios de aceptación:

- `bash supabase/scripts/vendorizar-oficial.sh` es reproducible: una segunda ejecución deja `git status` limpio.
- No hay ningún archivo oficial fuera de la lista.

## Tarea 2 — Override `supabase/docker-compose.ferias.yml` (stack recortado, solo loopback, MFA TOTP, ES256)

Archivo nuevo `supabase/docker-compose.ferias.yml`. Se usa siempre como
`docker compose -p ferias-sb -f supabase/oficial/docker-compose.yml -f supabase/docker-compose.ferias.yml --env-file <env>`.
Contrato exacto:

```yaml
# Supabase local de ferias (sb-infra-local). Override del compose oficial self-hosted/v0.8.4.
# Solo loopback, sin Storage/imgproxy/Supavisor, Studio y meta bajo el perfil "studio".
name: ferias-sb
services:
  studio:
    container_name: ferias-sb-studio
    profiles: ["studio"]
    mem_limit: 512m
  meta:
    container_name: ferias-sb-meta
    profiles: ["studio"]
    mem_limit: 128m
  api-gw:
    container_name: ferias-sb-gw
    depends_on: !override
      db:
        condition: service_healthy
      auth:
        condition: service_started
      rest:
        condition: service_started
    ports: !override
      - "127.0.0.1:56321:8000/tcp"
    mem_limit: 128m
  auth:
    container_name: ferias-sb-auth
    mem_limit: 128m
    environment:
      GOTRUE_JWT_KEYS: ${JWT_KEYS}
      GOTRUE_DISABLE_SIGNUP: "true"
      GOTRUE_EXTERNAL_PHONE_ENABLED: "false"
      GOTRUE_EXTERNAL_ANONYMOUS_USERS_ENABLED: "false"
      GOTRUE_MFA_TOTP_ENROLL_ENABLED: "true"
      GOTRUE_MFA_TOTP_VERIFY_ENABLED: "true"
      GOTRUE_MFA_PHONE_ENROLL_ENABLED: "false"
      GOTRUE_MFA_PHONE_VERIFY_ENABLED: "false"
      GOTRUE_MFA_MAX_ENROLLED_FACTORS: "3"
  rest:
    container_name: ferias-sb-rest
    mem_limit: 128m
    environment:
      PGRST_JWT_SECRET: ${JWT_JWKS}
  realtime:
    container_name: ferias-sb-realtime
    mem_limit: 384m
    environment:
      API_JWT_JWKS: ${JWT_JWKS}
  functions:
    container_name: ferias-sb-functions
    mem_limit: 256m
    environment:
      SUPABASE_JWKS: ${JWT_JWKS}
      VERIFY_JWT: "true"
  db:
    container_name: ferias-sb-db
    mem_limit: 1g
    ports: !override
      - "127.0.0.1:56322:5432/tcp"
    volumes:
      - ferias-sb-db-data:/var/lib/postgresql/data
  storage:
    profiles: ["omitido"]
  imgproxy:
    profiles: ["omitido"]
  supavisor:
    profiles: ["omitido"]
volumes:
  ferias-sb-db-data: {}
```

Si `docker compose config` revela otra dependencia hacia un servicio omitido o del perfil `studio` (por ejemplo,
`depends_on` de `functions` u otro), corrígela **solo** con `depends_on: !override` en este archivo. Nunca
editando `supabase/oficial/`.

Test completo, `supabase/tests/compose.test.mjs`:

```js
// node --test supabase/tests/compose.test.mjs   (no levanta contenedores: solo `docker compose config`)
import { test, before, after } from "node:test";
import assert from "node:assert/strict";
import { readFileSync, writeFileSync, mkdtempSync, rmSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { spawnSync } from "node:child_process";

const RAIZ = new URL("../..", import.meta.url).pathname;
let dir, envFile;
const JWKS_FALSO = '{"keys":[{"kty":"EC","crv":"P-256","x":"x","y":"y"}]}';
const KEYS_FALSAS = '[{"kty":"EC","crv":"P-256","d":"d","x":"x","y":"y"}]';

before(() => {
  dir = mkdtempSync(join(tmpdir(), "ferias-sb-compose-"));
  envFile = join(dir, ".env");
  const base = readFileSync(join(RAIZ, "supabase/oficial/.env.example"), "utf8")
    .replace(/^JWT_KEYS=.*$/m, `JWT_KEYS=${KEYS_FALSAS}`)
    .replace(/^JWT_JWKS=.*$/m, `JWT_JWKS=${JWKS_FALSO}`);
  writeFileSync(envFile, base, { mode: 0o600 });
});
after(() => rmSync(dir, { recursive: true, force: true }));

function config(perfiles = []) {
  const args = ["compose", "-p", "ferias-sb", "-f", "supabase/oficial/docker-compose.yml",
    "-f", "supabase/docker-compose.ferias.yml", "--env-file", envFile,
    ...perfiles.flatMap((p) => ["--profile", p]), "config", "--format", "json"];
  const r = spawnSync("docker", args, { cwd: RAIZ, encoding: "utf8" });
  assert.equal(r.status, 0, r.stderr);
  return JSON.parse(r.stdout);
}

test("sin perfiles solo corren los seis servicios necesarios", () => {
  assert.deepEqual(Object.keys(config().services).sort(),
    ["api-gw", "auth", "db", "functions", "realtime", "rest"]);
});

test("el perfil studio agrega solo studio y meta", () => {
  assert.deepEqual(Object.keys(config(["studio"]).services).sort(),
    ["api-gw", "auth", "db", "functions", "meta", "realtime", "rest", "studio"]);
});

test("solo se publican 56321 y 56322 y siempre en 127.0.0.1", () => {
  const publicados = [];
  for (const [nombre, s] of Object.entries(config(["studio"]).services)) {
    for (const p of s.ports ?? []) {
      assert.equal(p.host_ip, "127.0.0.1", `${nombre} publica fuera de loopback`);
      publicados.push(String(p.published));
    }
  }
  assert.deepEqual(publicados.sort(), ["56321", "56322"]);
});

test("contenedores con prefijo propio y límite de memoria total ≤ 2,4 GiB sin studio", () => {
  const servicios = config().services;
  let total = 0;
  for (const [nombre, s] of Object.entries(servicios)) {
    assert.match(s.container_name, /^ferias-sb-/, nombre);
    assert.ok(s.mem_limit, `${nombre} sin mem_limit`);
    total += Number(s.mem_limit);
  }
  assert.ok(total <= 2.4 * 1024 ** 3, `total ${total}`);
});

test("auth: registro cerrado, MFA TOTP sí, teléfono no, firma ES256 con JWT_KEYS", () => {
  const e = config().services.auth.environment;
  assert.equal(e.GOTRUE_DISABLE_SIGNUP, "true");
  assert.equal(e.GOTRUE_EXTERNAL_PHONE_ENABLED, "false");
  assert.equal(e.GOTRUE_EXTERNAL_ANONYMOUS_USERS_ENABLED, "false");
  assert.equal(e.GOTRUE_MFA_TOTP_ENROLL_ENABLED, "true");
  assert.equal(e.GOTRUE_MFA_TOTP_VERIFY_ENABLED, "true");
  assert.equal(e.GOTRUE_MFA_PHONE_ENROLL_ENABLED, "false");
  assert.equal(e.GOTRUE_MFA_PHONE_VERIFY_ENABLED, "false");
  assert.equal(e.GOTRUE_JWT_KEYS, KEYS_FALSAS);
});

test("rest, realtime y functions verifican con el JWKS; functions exige JWT", () => {
  const s = config().services;
  assert.equal(s.rest.environment.PGRST_JWT_SECRET, JWKS_FALSO);
  assert.equal(s.realtime.environment.API_JWT_JWKS, JWKS_FALSO);
  assert.equal(s.functions.environment.SUPABASE_JWKS, JWKS_FALSO);
  assert.equal(s.functions.environment.VERIFY_JWT, "true");
});

test("los datos de Postgres van a un volumen con nombre, nunca dentro del repo", () => {
  const vols = config().services.db.volumes;
  const datos = vols.find((v) => v.target === "/var/lib/postgresql/data");
  assert.equal(datos.type, "volume");
  assert.equal(datos.source, "ferias-sb-db-data");
});

test("las imágenes no se cambian respecto del tag oficial", () => {
  const s = config().services;
  assert.equal(s.db.image, "supabase/postgres:17.6.1.136");
  assert.equal(s.auth.image, "supabase/gotrue:v2.197.0");
  assert.equal(s["api-gw"].image, "envoyproxy/envoy:v1.39.6");
});
```

Verificación: `node --test supabase/tests/compose.test.mjs` muestra `# fail 0`. Antes de crear el override falla:
el servicio `storage` aparece y el puerto se publica sin `host_ip`.

## Tarea 3 — Secretos locales y `supabase/scripts/sb.sh` (candado, memoria, puertos)

Archivos nuevos:

1. `supabase/scripts/generar-env-local.sh [destino]`. El destino por defecto es `supabase/.env.local`.
   - `set -euo pipefail` y `umask 077`. Si el destino existe, sale con 1 y el mensaje `Ya existe <destino>: no se
     sobrescribe`.
   - Copia `supabase/oficial/.env.example` y las dos utilidades a un `mktemp -d`, hace `cd` allí y ejecuta
     `sh generate-keys.sh --update-env` y `sh add-new-auth-keys.sh --update-env`, redirigiendo su stdout a
     `/dev/null`: imprimen las llaves.
   - Después fija con `sed`:
     - `SUPABASE_PUBLIC_URL=http://127.0.0.1:56321` y `API_EXTERNAL_URL=http://127.0.0.1:56321/auth/v1`
     - `SITE_URL=http://127.0.0.1:4321`
     - `API_GW_HTTP_PORT=56321` y `KONG_HTTP_PORT=56321`
     - `DISABLE_SIGNUP=true`, `ENABLE_EMAIL_AUTOCONFIRM=false` y `FUNCTIONS_VERIFY_JWT=true`
     - `COMPOSE_FILE=`
     - `DASHBOARD_USERNAME=ferias`
   - `DASHBOARD_PASSWORD` debe contener al menos una letra: si no la tiene, se regenera con `openssl rand -hex 16`
     hasta que la tenga.
   - Mueve el `.env` resultante al destino con modo `0600` y borra el temporal con `shred -u` sobre `.env` y
     `.env.old`, y luego `rm -rf`.
   - Nunca imprime valores.
2. `supabase/scripts/sb.sh {arriba|abajo|estado|psql|borrar-datos --si}`:
   - Variables configurables:

     | Variable | Por defecto |
     |---|---|
     | `SB_ENV_FILE` | `supabase/.env.local` |
     | `SB_MEMINFO` | `/proc/meminfo` |
     | `SB_MEM_MIN_MB` | `3000` |
     | `SB_LOCK` | `/tmp/claude-1000/supabase-ferias.lock` |
     | `SB_PUERTO_GW` | `56321` |
     | `SB_PUERTO_DB` | `56322` |
     | `SB_DRY_RUN` | `0` |

   - Comando base: `docker compose -p ferias-sb -f supabase/oficial/docker-compose.yml -f supabase/docker-compose.ferias.yml --env-file "$SB_ENV_FILE"`.
     Se ejecuta desde la raíz del repo, que el script calcula con `git rev-parse --show-toplevel`.
   - `arriba`: aplica las compuertas en este orden, con estos códigos de salida y estos mensajes exactos:

     | Salida | Condición | Mensaje |
     |---|---|---|
     | 2 | `SB_ENV_FILE` no existe | `Falta <ruta>: ejecuta supabase/scripts/generar-env-local.sh` |
     | 6 | `verificar-oficial.sh` falla | `El paquete oficial no calza con el manifiesto` |
     | 4 | `flock -n` sobre `SB_LOCK` no se obtiene | `Otra sesión está levantando o bajando Supabase (candado <ruta>)` |
     | 3 | Si el stack **no** está en marcha (con `SB_DRY_RUN=1` se asume que no) y `MemAvailable` está bajo el umbral | `Memoria insuficiente: <n> MiB disponibles, se exigen <umbral>` |
     | 5 | Si no está en marcha y un puerto ya escucha (comprobar con `ss -ltnH "sport = :<p>"`) | `Puerto <p> ocupado` |

     Para saber si está en marcha usa `docker ps -q --filter label=com.docker.compose.project=ferias-sb`.
     Después, con `SB_DRY_RUN=1` imprime el comando completo `... up -d --wait` y sale con 0. Si no, lo ejecuta.
     `--wait` espera los healthchecks.
   - `abajo`: toma el candado y ejecuta `down`. **Conserva el volumen.**
   - `estado`: `ps`.
   - `psql`: `docker exec -it ferias-sb-db psql -U supabase_admin -d postgres`.
   - `borrar-datos --si`: toma el candado y ejecuta `down -v`. Sin `--si` sale con 1.

Test completo, `supabase/tests/sb.test.mjs`:

```js
// node --test supabase/tests/sb.test.mjs   (no levanta contenedores: compuertas y SB_DRY_RUN)
import { test, before, after } from "node:test";
import assert from "node:assert/strict";
import { mkdtempSync, writeFileSync, rmSync, statSync, readFileSync, existsSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { spawnSync, spawn } from "node:child_process";
import { createServer } from "node:net";

const RAIZ = new URL("../..", import.meta.url).pathname;
const SB = join(RAIZ, "supabase/scripts/sb.sh");
let dir;
const meminfo = (mb) => { const f = join(dir, `meminfo-${mb}`); writeFileSync(f, `MemTotal: 65000000 kB\nMemAvailable: ${mb * 1024} kB\n`); return f; };
const correr = (args, env = {}) => spawnSync("bash", [SB, ...args], {
  cwd: RAIZ, encoding: "utf8",
  env: { ...process.env, SB_ENV_FILE: join(dir, "env"), SB_LOCK: join(dir, "lock"), SB_DRY_RUN: "1",
    SB_MEMINFO: meminfo(8000), SB_PUERTO_GW: "56391", SB_PUERTO_DB: "56392", ...env },
});

before(() => { dir = mkdtempSync(join(tmpdir(), "ferias-sb-sh-")); writeFileSync(join(dir, "env"), "X=1\n", { mode: 0o600 }); });
after(() => rmSync(dir, { recursive: true, force: true }));

test("sin archivo de entorno sale con 2", () => {
  const r = correr(["arriba"], { SB_ENV_FILE: join(dir, "no-existe") });
  assert.equal(r.status, 2);
  assert.match(r.stderr + r.stdout, /Falta .*generar-env-local\.sh/);
});

test("con memoria insuficiente sale con 3 y no ejecuta docker", () => {
  const r = correr(["arriba"], { SB_MEMINFO: meminfo(1200) });
  assert.equal(r.status, 3);
  assert.match(r.stderr + r.stdout, /Memoria insuficiente: 1200 MiB disponibles, se exigen 3000/);
});

test("con el candado tomado por otra sesión sale con 4", async () => {
  const lock = join(dir, "lock");
  const otra = spawn("flock", [lock, "sleep", "5"]);
  await new Promise((r) => setTimeout(r, 300));
  try {
    const r = correr(["arriba"]);
    assert.equal(r.status, 4);
    assert.match(r.stderr + r.stdout, /Otra sesión está levantando o bajando Supabase/);
  } finally { otra.kill(); }
});

test("con un puerto ocupado sale con 5", async () => {
  const srv = createServer().listen(56391, "127.0.0.1");
  await new Promise((r) => srv.once("listening", r));
  try {
    const r = correr(["arriba"]);
    assert.equal(r.status, 5);
    assert.match(r.stderr + r.stdout, /Puerto 56391 ocupado/);
  } finally { srv.close(); }
});

test("en seco imprime el comando exacto del proyecto ferias-sb", () => {
  const r = correr(["arriba"]);
  assert.equal(r.status, 0, r.stderr);
  for (const parte of ["docker compose -p ferias-sb", "-f supabase/oficial/docker-compose.yml",
    "-f supabase/docker-compose.ferias.yml", `--env-file ${join(dir, "env")}`, "up -d --wait"]) {
    assert.ok(r.stdout.includes(parte), `falta «${parte}»`);
  }
});

test("borrar-datos sin --si se niega", () => {
  assert.equal(correr(["borrar-datos"]).status, 1);
});

test("generar-env-local crea un 0600 completo, sin valores por defecto, y no sobrescribe", () => {
  const destino = join(dir, "env-generado");
  const gen = join(RAIZ, "supabase/scripts/generar-env-local.sh");
  const r = spawnSync("bash", [gen, destino], { cwd: RAIZ, encoding: "utf8" });
  assert.equal(r.status, 0, r.stderr);
  assert.equal(statSync(destino).mode & 0o777, 0o600);
  const env = Object.fromEntries(readFileSync(destino, "utf8").split("\n")
    .filter((l) => /^[A-Z_]+=/.test(l)).map((l) => [l.slice(0, l.indexOf("=")), l.slice(l.indexOf("=") + 1)]));
  const ejemplo = Object.fromEntries(readFileSync(join(RAIZ, "supabase/oficial/.env.example"), "utf8").split("\n")
    .filter((l) => /^[A-Z_]+=/.test(l)).map((l) => [l.slice(0, l.indexOf("=")), l.slice(l.indexOf("=") + 1)]));
  for (const k of ["POSTGRES_PASSWORD", "JWT_SECRET", "ANON_KEY", "SERVICE_ROLE_KEY", "SECRET_KEY_BASE",
    "VAULT_ENC_KEY", "PG_META_CRYPTO_KEY", "REALTIME_DB_ENC_KEY", "DASHBOARD_PASSWORD", "JWT_KEYS", "JWT_JWKS",
    "SUPABASE_PUBLISHABLE_KEY", "SUPABASE_SECRET_KEY"]) {
    assert.ok(env[k], `${k} vacío`);
    if (ejemplo[k]) assert.notEqual(env[k], ejemplo[k], `${k} conserva el valor de ejemplo`);
  }
  assert.match(env.DASHBOARD_PASSWORD, /[a-z]/i);
  assert.ok(JSON.parse(env.JWT_JWKS).keys.some((k) => k.kty === "EC" && k.crv === "P-256" && !k.d));
  assert.equal(env.DISABLE_SIGNUP, "true");
  assert.equal(env.FUNCTIONS_VERIFY_JWT, "true");
  assert.equal(env.API_EXTERNAL_URL, "http://127.0.0.1:56321/auth/v1");
  assert.ok(!r.stdout.includes(env.JWT_SECRET) && !r.stderr.includes(env.JWT_SECRET), "imprimió un secreto");
  const r2 = spawnSync("bash", [gen, destino], { cwd: RAIZ, encoding: "utf8" });
  assert.equal(r2.status, 1);
  assert.ok(existsSync(destino));
});
```

Verificación: `node --test supabase/tests/sb.test.mjs` muestra `# fail 0`. Luego, una vez y de verdad:
`bash supabase/scripts/generar-env-local.sh`. Criterios de aceptación:

- `git status --short` no muestra `supabase/.env.local`.
- Ningún secreto aparece en la salida.

## Tarea 4 — Humo en vivo: gateway, JWKS ES256, PostgREST, Realtime, Edge Function y MFA TOTP extremo a extremo

Archivos nuevos:

- `supabase/tests/lib/entorno.mjs`: lee `supabase/.env.local` (sin imprimirlo) y exporta `URL = "http://127.0.0.1:56321"`,
  `ANON`, `SERVICIO` (la `SERVICE_ROLE_KEY`), `POSTGRES_PASSWORD`, `decodificarJwt(t)` (header y payload) y `totp(secretoBase32, t = Date.now())`
  (RFC 6238: SHA-1, 30 s, 6 dígitos, con `node:crypto`).
- `supabase/tests/humo.test.mjs` (abajo).

Antes de correrlo: `bash supabase/scripts/sb.sh arriba`. La primera vez descarga imágenes, ~3–4 GB. Al terminar el
slug el stack **queda arriba** para los demás slugs. No lo bajes.

```js
// SB_VIVO=1 node --test supabase/tests/humo.test.mjs   (requiere `sb.sh arriba`)
import { test, after } from "node:test";
import assert from "node:assert/strict";
import { randomUUID } from "node:crypto";
import { URL as BASE, ANON, SERVICIO, decodificarJwt, totp } from "./lib/entorno.mjs";

const vivo = process.env.SB_VIVO === "1";
const admin = { apikey: SERVICIO, Authorization: `Bearer ${SERVICIO}`, "Content-Type": "application/json" };
const creados = [];
after(async () => { for (const id of creados) await fetch(`${BASE}/auth/v1/admin/users/${id}`, { method: "DELETE", headers: admin }); });

async function crearUsuario() {
  const email = `humo-${randomUUID()}@ferias.invalid`;
  const password = `Hm-${randomUUID()}`;
  const r = await fetch(`${BASE}/auth/v1/admin/users`, { method: "POST", headers: admin,
    body: JSON.stringify({ email, password, email_confirm: true }) });
  assert.equal(r.status, 200, await r.text());
  const u = await r.json(); creados.push(u.id);
  return { email, password, id: u.id };
}
async function login(email, password) {
  const r = await fetch(`${BASE}/auth/v1/token?grant_type=password`, { method: "POST",
    headers: { apikey: ANON, "Content-Type": "application/json" }, body: JSON.stringify({ email, password }) });
  return { status: r.status, cuerpo: await r.json() };
}

test("auth responde sano por el gateway", { skip: !vivo }, async () => {
  const r = await fetch(`${BASE}/auth/v1/health`, { headers: { apikey: ANON } });
  assert.equal(r.status, 200);
});

test("el JWKS publica solo la llave pública EC P-256", { skip: !vivo }, async () => {
  const { keys } = await (await fetch(`${BASE}/auth/v1/.well-known/jwks.json`)).json();
  assert.ok(keys.some((k) => k.kty === "EC" && k.crv === "P-256"));
  for (const k of keys) { assert.equal(k.d, undefined); assert.equal(k.k, undefined); }
});

test("el registro público está cerrado", { skip: !vivo }, async () => {
  const r = await fetch(`${BASE}/auth/v1/signup`, { method: "POST", headers: { apikey: ANON, "Content-Type": "application/json" },
    body: JSON.stringify({ email: `x-${randomUUID()}@ferias.invalid`, password: "Abcdef-123456" }) });
  assert.ok(r.status >= 400 && r.status < 500, `status ${r.status}`);
});

test("PostgREST responde con la anon key y meta (/pg) no se abre con ella", { skip: !vivo }, async () => {
  const r = await fetch(`${BASE}/rest/v1/`, { headers: { apikey: ANON, Authorization: `Bearer ${ANON}` } });
  assert.equal(r.status, 200);
  const pg = await fetch(`${BASE}/pg/tables`, { headers: { apikey: ANON, Authorization: `Bearer ${ANON}` } });
  assert.notEqual(pg.status, 200);
});

test("la Edge Function de ejemplo exige JWT y responde con uno válido", { skip: !vivo }, async () => {
  const sin = await fetch(`${BASE}/functions/v1/hello`, { method: "POST" });
  assert.ok(sin.status === 401 || sin.status === 403, `sin JWT: ${sin.status}`);
  const con = await fetch(`${BASE}/functions/v1/hello`, { method: "POST", headers: { apikey: ANON, Authorization: `Bearer ${ANON}` } });
  assert.equal(con.status, 200);
});

test("Realtime acepta unirse a un canal con la anon key", { skip: !vivo }, async () => {
  const ws = new WebSocket(`ws://127.0.0.1:56321/realtime/v1/websocket?apikey=${ANON}&vsn=1.0.0`);
  const respuesta = await new Promise((resolve, reject) => {
    const t = setTimeout(() => reject(new Error("sin respuesta de Realtime en 10 s")), 10000);
    ws.onopen = () => ws.send(JSON.stringify({ topic: "realtime:humo", event: "phx_join", ref: "1",
      payload: { config: { broadcast: { self: false }, presence: { key: "" }, postgres_changes: [] }, access_token: ANON } }));
    ws.onmessage = (m) => { const d = JSON.parse(m.data); if (d.ref === "1") { clearTimeout(t); resolve(d); } };
    ws.onerror = (e) => { clearTimeout(t); reject(e); };
  });
  ws.close();
  assert.equal(respuesta.payload.status, "ok", JSON.stringify(respuesta.payload));
});

test("MFA TOTP extremo a extremo: aal1 → enrolar → desafío → aal2 firmado ES256", { skip: !vivo }, async () => {
  const u = await crearUsuario();
  const l = await login(u.email, u.password);
  assert.equal(l.status, 200);
  assert.equal(decodificarJwt(l.cuerpo.access_token).payload.aal, "aal1");
  const auth = { apikey: ANON, Authorization: `Bearer ${l.cuerpo.access_token}`, "Content-Type": "application/json" };
  const enr = await (await fetch(`${BASE}/auth/v1/factors`, { method: "POST", headers: auth,
    body: JSON.stringify({ factor_type: "totp", friendly_name: "humo" }) })).json();
  assert.ok(enr.id && enr.totp?.secret, "no devolvió el secreto TOTP");
  const ch = await (await fetch(`${BASE}/auth/v1/factors/${enr.id}/challenge`, { method: "POST", headers: auth })).json();
  const v = await fetch(`${BASE}/auth/v1/factors/${enr.id}/verify`, { method: "POST", headers: auth,
    body: JSON.stringify({ challenge_id: ch.id, code: totp(enr.totp.secret) }) });
  assert.equal(v.status, 200, await v.clone().text());
  const tok = decodificarJwt((await v.json()).access_token);
  assert.equal(tok.payload.aal, "aal2");
  assert.equal(tok.header.alg, "ES256");
  const malo = await fetch(`${BASE}/auth/v1/factors/${enr.id}/verify`, { method: "POST", headers: auth,
    body: JSON.stringify({ challenge_id: ch.id, code: "000000" }) });
  assert.notEqual(malo.status, 200);
});
```

Verificación: `SB_VIVO=1 node --test supabase/tests/humo.test.mjs` muestra `# fail 0` y `# skip 0`. Sin el stack
arriba, con `SB_VIVO=1`, falla con `ECONNREFUSED`: ese es el rojo. Criterios de aceptación:

- `docker ps --format '{{.Names}}'` muestra solo los seis `ferias-sb-*`.
- `ss -ltn` muestra 56321 y 56322 solo en 127.0.0.1.
- `docker stats --no-stream` registra el consumo real en `verificacion.txt`: solo nombres y MiB.

## Tarea 5 — Verificación en vivo de contraseñas Firebase en GoTrue (`$fbscrypt$`)

Este es el punto de decisión **D2**. Archivos nuevos:

- `supabase/tests/lib/firebaseScrypt.mjs`:
  - `hashFirebase({ password, saltB64, saltSepB64, signerKeyB64, rounds, memCost })` → base64. Implementa
    `scryptSync(password, salt‖saltSep, 64, { N: 2 ** memCost, r: rounds, p: 1, maxmem: 256 MiB })` y AES-256-CTR con
    los primeros 32 bytes y un IV de 16 ceros sobre la signer key.
  - `cadenaGoTrue({ saltB64, saltSepB64, signerKeyB64, rounds, memCost, hashB64 })` →
    `` `$fbscrypt$v=1,n=${memCost},r=${rounds},p=1,ss=${saltSepB64},sk=${signerKeyB64}$${saltB64}$${hashB64}` ``.
    **`n` es el exponente**, por `password.go:105-150`.
- `supabase/tests/fbscrypt.test.mjs` (abajo). Para escribir en `auth.users` usa
  `docker exec -i ferias-sb-db psql -v ON_ERROR_STOP=1 -U supabase_admin -d postgres` con el SQL por **stdin**, y
  `PGPASSWORD` tomado de `entorno.mjs`.

```js
// node --test supabase/tests/fbscrypt.test.mjs            (el vector corre siempre)
// SB_VIVO=1 node --test supabase/tests/fbscrypt.test.mjs  (además, login en vivo)
import { test, after } from "node:test";
import assert from "node:assert/strict";
import { randomUUID } from "node:crypto";
import { spawnSync } from "node:child_process";
import { hashFirebase, cadenaGoTrue } from "./lib/firebaseScrypt.mjs";
import { URL as BASE, ANON, SERVICIO, POSTGRES_PASSWORD } from "./lib/entorno.mjs";

// Vector publicado en https://github.com/firebase/scrypt (README, sección «Password Hashing»).
const VECTOR = {
  password: "user1password", saltB64: "42xEC+ixf3L2lw==", saltSepB64: "Bw==", rounds: 8, memCost: 14,
  signerKeyB64: "jxspr8Ki0RYycVU8zykbdLGjFQ3McFUH0uiiTvC8pVMXAn210wjLNmdZJzxUECKbm0QsEmYUSDzZvpjeJ9WmXA==",
  esperado: "lSrfV15cpx95/sZS2W9c9Kp6i/LVgQNDNC/qzrCnh1SAyZvqmZqAjTdn3aoItz+VHjoZilo78198JAdRuid5lQ==",
};
const vivo = process.env.SB_VIVO === "1";
const admin = { apikey: SERVICIO, Authorization: `Bearer ${SERVICIO}`, "Content-Type": "application/json" };
const creados = [];
after(async () => { for (const id of creados) await fetch(`${BASE}/auth/v1/admin/users/${id}`, { method: "DELETE", headers: admin }); });

const sql = (texto) => spawnSync("docker", ["exec", "-i", "-e", `PGPASSWORD=${POSTGRES_PASSWORD}`, "ferias-sb-db",
  "psql", "-v", "ON_ERROR_STOP=1", "-qAt", "-U", "supabase_admin", "-d", "postgres"], { input: texto, encoding: "utf8" });

test("el algoritmo reproduce el vector oficial de firebase/scrypt", () => {
  assert.equal(hashFirebase(VECTOR), VECTOR.esperado);
});

test("la cadena GoTrue usa n = mem_cost (exponente), no 2^mem_cost", () => {
  const c = cadenaGoTrue({ ...VECTOR, hashB64: VECTOR.esperado });
  assert.ok(c.startsWith("$fbscrypt$v=1,n=14,r=8,p=1,ss=Bw==,sk="), c);
  assert.ok(c.endsWith(`$${VECTOR.saltB64}$${VECTOR.esperado}`));
});

test("GoTrue acepta la contraseña original con el hash de Firebase y rechaza otra", { skip: !vivo }, async () => {
  const email = `fbscrypt-${randomUUID()}@ferias.invalid`;
  const r = await fetch(`${BASE}/auth/v1/admin/users`, { method: "POST", headers: admin,
    body: JSON.stringify({ email, password: `Tmp-${randomUUID()}`, email_confirm: true }) });
  assert.equal(r.status, 200, await r.text());
  const { id } = await r.json(); creados.push(id);
  const cadena = cadenaGoTrue({ ...VECTOR, hashB64: VECTOR.esperado }).replaceAll("'", "''");
  const upd = sql(`update auth.users set encrypted_password = '${cadena}' where id = '${id}';`);
  assert.equal(upd.status, 0, upd.stderr);

  const ok = await fetch(`${BASE}/auth/v1/token?grant_type=password`, { method: "POST",
    headers: { apikey: ANON, "Content-Type": "application/json" }, body: JSON.stringify({ email, password: VECTOR.password }) });
  assert.equal(ok.status, 200, await ok.clone().text());
  assert.ok((await ok.json()).access_token);

  const mal = await fetch(`${BASE}/auth/v1/token?grant_type=password`, { method: "POST",
    headers: { apikey: ANON, "Content-Type": "application/json" }, body: JSON.stringify({ email, password: "otra-clave-123" }) });
  assert.equal(mal.status, 400);
});
```

Verificación: `node --test supabase/tests/fbscrypt.test.mjs` y `SB_VIVO=1 node --test supabase/tests/fbscrypt.test.mjs`
muestran `# fail 0`. Regla de bloqueo:

- **Si el vector pasa pero el login en vivo falla**, no modifiques el test, no cambies la versión de GoTrue y no
  intentes otra codificación por tu cuenta.
- Registra la salida con `verificar.sh … 5` y detente con `BLOQUEO D2` en el informe. Esa decisión es del arquitecto:
  restablecimiento guiado.
- Las pruebas usan solo el vector público. **Nunca** uses hashes reales de operadores.

## Tarea 6 — Verificación final

Comandos, cada uno con `verificar.sh sb-infra-local final '<cmd>'`:

1. `bash supabase/scripts/verificar-oficial.sh`
2. `node --test supabase/tests/oficial.test.mjs supabase/tests/compose.test.mjs supabase/tests/sb.test.mjs supabase/tests/fbscrypt.test.mjs`
3. `SB_VIVO=1 node --test supabase/tests/humo.test.mjs supabase/tests/fbscrypt.test.mjs`
4. `cd app && npm run test:unit` (ninguna regresión: el slug no toca `app/`)
5. `cd app && npm run build`
6. `git diff --name-only 794592b..HEAD | grep -v -E '^(supabase/|\.gitignore$)' ; test $? -eq 1`. Solo cambiaron
   `supabase/**` y `.gitignore`. Comparar las reglas contra la línea base **no aplica**: `app/firestore.rules` no
   cambió, y este comando lo demuestra.
7. `git ls-files supabase | grep -E '\.env\.local$|\.env$' ; test $? -eq 1`. No se versionó ningún secreto.
8. `red-team-fuzzer .`
9. `universal-pattern-detector --with-semgrep .`

Criterios de aceptación:

- Todo en salida 0.
- El stack queda arriba (`bash supabase/scripts/sb.sh estado` muestra los seis servicios `healthy` o `running`).
- `MemAvailable` del Xeon queda anotado.
- Un hallazgo alto de los escáneres sobre `supabase/oficial/` (código de terceros) se reporta, **no se edita** el
  archivo oficial.

## Fuera de alcance

- Cualquier cosa en el VPS municipal: isla `app-ferias`, Caddy, `secretos-graneros`, respaldos `pg_dump` y timers
  (slug `sb-infra-vps`, solo con autorización de César).
- Esquema, RLS, RPC, Edge Function `venta` e importador de datos o usuarios reales (slugs `sb-esquema`, `sb-rls`,
  `sb-venta`, `sb-importador`, `sb-auth`).
- Cambios en `app/` (front, `useFirestore.js`, reglas) y en la API Laravel (`api-supabase`).
- Studio: queda solo bajo `--profile studio` y no se prueba en este slug.
- SMTP: los correos de GoTrue no se configuran (el registro está cerrado).
- Captcha de GoTrue (decisión D5).
- Merge a `develop` o `main`, push y PR.

PLAN_LISTO
