# plat-kuma-cves — imagen de monitoreo (uptime-kuma-graneros) sin HIGH/CRITICAL con arreglo

Repo plataforma-graneros, worktree `~/ai-worktrees/plat-kuma-cves`, rama `bugfix/kuma-cves`.
Base: `3a2c3bae0675166878c9df2208bd3ca6a1716a1f` (origin/develop) + `61c91df` (cherry-pick de `77e1daa`: nombre de
la imagen en minúsculas, tarea 3 ya aprobada de plat-rollback-limpieza). Destino: PR a develop, después release a
main, publicación de la imagen y despliegue de la isla app-monitoreo.

**Estado: BORRADOR SIN SELLAR. No se sella ni se lanza constructor antes de la fecha de abajo.**

## Fecha de ejecución: 2026-12-12 (min-release-age=14)

`deploy/monitoreo/imagen/.npmrc` pide `min-release-age=14`. npm 10.9.x (local y de la imagen) ignora esa opción, así
que nadie la hace cumplir: la regla se respeta por decisión (Brain, 4-dic). Trivy sigue rojo hasta que entren TODAS
las versiones de abajo, así que no entra nada antes de que la última cumpla 14 días.

| Paquete | Instalado | Destino | Publicado (registro npm) | Cumple 14 días |
|---|---|---|---|---|
| `ws` (raíz, socket.io) | 8.21.3 | 8.23.0 | 2026-11-12 | sí (26-nov) |
| `ws` (dentro de `mqtt`) | 7.5.13 | 7.5.14 | 2026-11-12 | sí (26-nov) |
| `engine.io` | 6.6.11 | 6.6.13 (la 6.6.12 pide `ws ~8.21.0`; la 6.6.13 pide `ws ^8.23.0`) | 2026-11-23 | 2026-12-07 |
| `cross-spawn` | 7.0.6 | 7.1.0 | 2026-11-28 | 2026-12-12 |
| `tar` | 7.5.23 | 8.0.2 (**mayor 7 → 8**; exige Node ≥ 22, la imagen trae 22.23.5) | 2026-11-28 | 2026-12-12 |

**El 12-12, antes de sellar:** volver a consultar el registro (`curl -s https://registry.npmjs.org/<paquete>` →
`time`) y, si hay versiones más nuevas de la misma línea con ≥ 14 días y sin CVE propios, usar esas (tar tuvo 9
versiones entre el 28-nov y el 3-dic: preferir la más nueva que ya cumpla 14 días). Repetir Trivy con la base del
día: pueden haber aparecido hallazgos nuevos.

## Datos de cliente: no

Solo dependencias npm de la imagen de monitoreo, workflows y tests. Ningún dato de personas ni secreto.

## Diagnóstico

Compuerta de Trivy 0.74.0 (`deploy/monitoreo/imagen/compuerta-trivy.sh`, HIGH/CRITICAL con arreglo, sin
`.trivyignore`) en el run 47361180980 (PR #146, 4-dic, base de vulnerabilidades 2026-12-04 13:10 UTC): código 1,
**1 CRITICAL + 23 HIGH con arreglo**. Falla también en main todos los días desde el 29-nov (job `vigilar`).

- La base Debian 12.15: **0** HIGH/CRITICAL con arreglo. No hay que tocar la imagen base.
- Todo es npm, en `/app/node_modules`:
  - `cross-spawn` 7.0.6: CRITICAL CVE-2026-137199, HIGH CVE-2026-137198. Lo piden `cross-env`, `eslint` y
    `foreground-child` (`^7.0.x`): 7.1.0 entra en sus rangos.
  - `engine.io` 6.6.11: HIGH CVE-2026-137200. Lo pide `socket.io` (`~6.6.0`).
  - `tar` 7.5.23: 19 HIGH (CVE-2026-140230 … 140252, 140240, 140242); 18 solo se arreglan en 8.x. Es dependencia
    directa con override `"tar": "$tar"` (PARCHES.md). El servidor de Kuma no lo carga; lo usan
    `@louislam/sqlite3`/`@mapbox/node-pre-gyp` al instalar (descargan y extraen el binario de sqlite3).
  - `ws` 8.21.3 y 7.5.13 (`mqtt/node_modules/ws`): HIGH CVE-2026-140009. `engine.io`, `engine.io-client` y
    `socket.io-adapter` piden `ws ~8.21.0`; `mqtt` pide `ws ^7.5.5`.
- Informe completo descargado: artefacto `informe-trivy-monitoreo` del run 47361180980.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es una subida de dependencias en un lockfile.

## Tarea 1 — regenerar el lockfile en GitHub Actions (nunca en el Xeon)

En el Xeon no se corre `npm install` (tampoco `--package-lock-only`). El lockfile se regenera en un job de GitHub
Actions:

- Workflow nuevo `.github/workflows/lockfile-monitoreo.yml`, solo `workflow_dispatch` (input `rama`), runner
  `ubuntu-latest`, Node 22 con el npm de la imagen (10.9.x), `permissions: contents: write` solo en ese job.
  Hace checkout de la rama, corre en `deploy/monitoreo/imagen/`
  `npm install --package-lock-only --omit=dev --ignore-scripts --no-audit --no-fund`
  y commitea `package-lock.json` en esa misma rama (autor del commit: el bot de Actions; mensaje en español, sin
  atribución a IA). Alternativa aceptable: subirlo como artefacto y que el arquitecto lo commitee con
  `git commit --only`. En ningún caso se commitea `node_modules`.
- `package.json` (lo cambia el constructor antes de lanzar el job):
  - `dependencies.ws`: `~8.21.0` → `~8.23.0`; `dependencies.tar`: `~7.5.21` → `~8.0.2` (o la versión revisada el 12-12).
  - `overrides`: se agregan `"engine.io": "~6.6.13"`, `"cross-spawn": "^7.1.0"`, `"ws": "$ws"` y
    `"mqtt": { "ws": "^7.5.14" }` (mqtt se queda en ws 7). Se conservan los existentes (`@azure/identity`,
    `glob@10`, `lodash`, `minimatch@9`, `tar`).
- `PARCHES.md`: filas nuevas o actualizadas en «Dependencias subidas» para los cuatro paquetes, con los CVE de arriba,
  y una subsección en «Saltos de versión mayor» para **tar 7 → 8** (Node ≥ 22; qué lo usa; cómo se verificó: el
  `npm ci --omit=dev` del build instala `@louislam/sqlite3` y Kuma arranca y crea `kuma.db` en la prueba de humo).
  `HALLAZGOS-RESTANTES.md` se regenera con `hallazgos-restantes.py` sobre el informe nuevo si el workflow lo deja como
  artefacto.

### Test de aceptación — `.superpowers/minimax/plat-kuma-cves/aceptacion/lock-sin-cves.py` (lo escribió el arquitecto; no se edita)

`python3 -I .superpowers/minimax/plat-kuma-cves/aceptacion/lock-sin-cves.py .` sale 0 solo si en el lockfile:
1. ninguna copia de `cross-spawn`, `engine.io`, `tar` y `ws` queda bajo su mínimo con arreglo (y siguen instalados);
2. nada baja de versión ni salta de mayor respecto de la base `3a2c3ba`, salvo `tar`;
3. Uptime Kuma sigue en 2.5.11, no cambia `lockfileVersion` y todo paquete con `resolved` trae `integrity`;
4. se conservan los overrides `@azure/identity`, `glob@10`, `lodash` y `minimatch@9`.

Rojo medido por el arquitecto sobre la base (4-dic): sale 1 con exactamente 5 fallas: `cross-spawn` 7.0.6,
`engine.io` 6.6.11, `mqtt/node_modules/ws` 7.5.13, `tar` 7.5.23, `ws` 8.21.3. Si el 12-12 se eligen versiones
más nuevas, el arquitecto ajusta los mínimos del test **antes** de sellar.

### Cierre de la tarea 1

0a. Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-kuma-cves 1 --rojo 'python3 -I .superpowers/minimax/plat-kuma-cves/aceptacion/lock-sin-cves.py .'`
1. Cambiar `package.json` y `PARCHES.md`; agregar el workflow; push de la rama; lanzar el job con
   `gh workflow run lockfile-monitoreo.yml --ref bugfix/kuma-cves -f rama=bugfix/kuma-cves` (token muni) y traer su commit.
2. Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-kuma-cves 1 'set -e; python3 -I .superpowers/minimax/plat-kuma-cves/aceptacion/lock-sin-cves.py .; timeout 90 actionlint .github/workflows/lockfile-monitoreo.yml .github/workflows/imagen-monitoreo.yml; bats deploy/tests/imagen-monitoreo-minusculas.bats'`
3. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`.

## Tarea 2 (arquitecto) — Trivy verde en el PR

PR a develop. El job «Construir, compuerta de Trivy y prueba de humo» de `imagen-monitoreo.yml` (corre porque el PR
toca `deploy/monitoreo/imagen/**`) debe salir verde: código de la compuerta 0, sin `.trivyignore` ni umbral
relajado. Si queda un HIGH/CRITICAL sin arreglo publicado, se informa; no se suprime sin aviso a César/Brain.
Compuerta de merge: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/plataforma-graneros --sha <cabeza>`
y merge solo con salida 0 y `--merge --match-head-commit <cabeza>`. Revisión: `ARQUITECTO_CADENA=copilot,claude`
(ni Codex ni gemini/agy).

## Tarea 3 (arquitecto) — release, paquete y acceso desde el VPS

1. Release develop→main con `AUTORIZAR_MAIN=1 MERGEAR=1 bash /home/cesar/Dev/scripts/ci-xeon/release-main.sh plataforma-graneros`,
   bajo `flock` del deploy de la ola. El push a main dispara `publicar` (filtro de paths) y deja el digest en el
   resumen del run: es el nuevo `MONITOREO_IMAGEN_DIGEST`.
2. ANTES de tocar el VPS: el paquete `ghcr.io/graneros-municipalidad/uptime-kuma-graneros` se crea privado por
   defecto. Comprobar su visibilidad y si la isla puede bajarlo (¿`docker login` con token de lectura en
   app-monitoreo?) y la cuota de paquetes de la organización. Si el pull exige credenciales que el VPS no tiene,
   avisar al coordinador antes de tocar nada en el VPS.

## Tarea 4 — digest nuevo en la isla (carril siguiente, tras el release)

- `deploy/monitoreo/docker-compose.yml:21` y `:69`: `ghcr.io/muni-graneros/uptime-kuma-graneros@${MONITOREO_IMAGEN_DIGEST…}`
  → `ghcr.io/graneros-municipalidad/uptime-kuma-graneros@…`.
- `deploy/tests/monitoreo.bats:26` (prefijo esperado) y `:304` (`IMAGEN=`): al nombre nuevo.
- `deploy/monitoreo/isla-monitoreo.sh:9`: comentario con el nombre nuevo.
- Mismo flujo: PR a develop, `ci-github.sh`, merge, release.

## Tarea 5 (arquitecto) — despliegue verificado de app-monitoreo

- Hoy: contenedores `app-monitoreo-kuma` (127.0.0.1:8150→3001) y `app-monitoreo-receptor`, imagen `a331ad782f97`
  con el nombre viejo. Solo VPN: Caddy `172.16.87.10:9150`, 403 fuera de `10.8.0.0/24`.
- Los datos viven en el volumen `app-monitoreo_data` (`/app/data`). `isla-monitoreo.sh` lo conserva; **nunca**
  `down -v` ni `docker volume rm`. Antes de recrear: anotar `docker volume inspect app-monitoreo_data` y el número
  de monitores (`sqlite3 /app/data/kuma.db "select count(*) from monitor"` dentro del contenedor).
- `MONITOREO_IMAGEN_DIGEST=<digest nuevo> bash isla-monitoreo.sh` (como root en el VPS), bajo el `flock` del deploy.
- Verificar: ambos contenedores con la imagen nueva por digest, kuma `healthy`, `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:8150/`
  responde (302 al login), el receptor vivo, mismo número de monitores que antes.

## Reglas

- Sin Docker, sin `npm install`/`npm ci` y sin suites pesadas en el Xeon. La imagen se construye y se escanea en
  GitHub Actions.
- Constructor: MiniMax (`minimax-construye.sh` con sondeo de saldo; si no hay saldo, `ARQUITECTO_ESTRICTO=0 claude -p --model sonnet`).
  Ni Codex (cupo para Hefesto) ni gemini/agy.
- `aceptacion/` lo escribió el arquitecto: no se edita. `verificacion.txt` es de solo anexar. Commits en español, sin
  atribución a IA, con `git commit --only`. No tocar `.githooks`.
- No subir la mayor de Uptime Kuma. Si hace falta, se informa.

## Fuera de alcance

- `limpieza-ghcr.yml` (otro carril, deshabilitada; borrar imágenes requiere autorización de César).
- Que `PAQUETES` de `limpieza-ghcr.yml` incluya `uptime-kuma-graneros`.
- Otros repos.
