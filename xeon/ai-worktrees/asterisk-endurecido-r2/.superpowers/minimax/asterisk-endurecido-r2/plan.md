# Plan: asterisk-endurecido-r2 — la imagen endurecida de Asterisk se compila y se prueba en GitHub Actions

## Diagnóstico

- César prohibió cualquier carga en el Xeon el 2-dic: «nada de carga en este xeon nunca mas todo por github solo construccion de codigo». Por eso el build y la prueba de humo de la imagen endurecida (slug anterior `asterisk-endurecido`, rama local `feature/telefonia-1511-asterisk-endurecido`) pasan a GitHub Actions. Ese slug no se reutiliza: su evidencia tiene un humo interrumpido.
- `infra/asterisk` no existe en develop ni en main. Esta rama, `ci/asterisk-endurecido-r2`, es `origin/develop` más una copia del árbol `infra/asterisk` en 937102d6 (commit 819aa355). Es una rama solo de CI: **nunca se fusiona y no tiene PR**. Brain autorizó el push al repo privado de la organización, con una condición: que antes la Tarea 1 saque del árbol la IP de tailnet del Xeon.
- La IP de tailnet del Xeon aparece literal en 15 archivos de `infra/asterisk`:
  - código: `entrypoint.sh:40` (`IP_ANUNCIADA` por defecto), `scripts/validar-publicacion.sh:3,9` (lista permitida por defecto), `scripts/certificado-lab.sh`, `scripts/registro-wss-prueba.py:88`, `scripts/llamada-wss-prueba.py`, `softphone/index.html:7`, `docker-compose.tailscale.yml`;
  - prueba de humo: `tests/humo.sh:172,182`;
  - bats: `tests/infra.bats`, `tests/publicacion.bats`, `tests/webrtc.bats`, `tests/softphone.bats`, `tests/hook.bats:220`;
  - documentación: `README.md`, `CUTOVER_GTD.md`.

  La regla de César: en un archivo publicado solo puede ir la IP de ejemplo `100.64.0.10`.
- El Dockerfile compila desde `infra/asterisk`, que es su contexto de build: `COPY build/`, `templates/`, `scripts/`, `softphone/`, `entrypoint.sh`. `ARG MAKE_JOBS=8`.
- Patrón de workflows del repo: `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (`.github/workflows/ci.yml:303`), acciones fijadas por SHA de 40 hex.
- Los bats que no usan Docker son `decision`, `fuentes`, `hook`, `local`, `pjsip`, `publicacion`, `softphone` y `tls`. Los que llaman a Docker (`infra`, `dialplan`, `webrtc`) corren solo en Actions.

En este documento la IP del Xeon se escribe siempre como la expresión regular `100\.88\.136\.51`, nunca en literal, para que el propio plan no la contenga.

## Patrones de diseño (Refactoring Guru)

No amerita ninguno. La Tarea 1 es un reemplazo literal de un valor y la Tarea 2 es configuración declarativa de CI más un bats estático. Un patrón (Strategy para elegir el runner, Template Method para los pasos) solo añadiría indirección a un YAML lineal que GitHub ya ejecuta en orden.


## Reglas para el constructor

- **Sin Docker**: este plan no tiene la sección `## Docker permitido`. El constructor no ejecuta `docker`, ni `docker compose`, ni `humo.sh`. La prueba con Docker la hace GitHub Actions después del push, y el push lo hace el arquitecto.
- Nada de `carga-segura` ni de `CARGA_MAX*`.
- `verificacion.txt` es de solo anexar: nunca se edita, se renombra ni se borra.
- No se tocan el dialplan (`templates/extensions*.conf.tpl`), `extensions*.conf`, `local/` ni ningún archivo fuera de `infra/asterisk/` y `.github/workflows/asterisk-imagen.yml`.
- Commits en español con `git commit --only -- <rutas>`, sin atribución a la IA. Sin push.
- Los cambios al Dockerfile o a `build/` van en commits separados del commit de la IP, para que después se puedan llevar con cherry-pick a la rama real.

## Tarea 1 — Sacar la IP de tailnet del Xeon del árbol

Reemplazar cada aparición literal de `100\.88\.136\.51` en `infra/asterisk/` por `100.64.0.10`, en código, scripts, softphone, compose, bats y documentación. El reemplazo es exacto, sin otras ediciones. El laboratorio real no usa esta rama, así que el nuevo valor por omisión no lo afecta. En los comentarios donde ese valor se presente como «la IP del Xeon», pasar a llamarlo «IP de tailnet de ejemplo; en el laboratorio real va en `.env`».

Test nuevo en `infra/asterisk/tests/publicacion.bats`, rojo antes del reemplazo:

```bash
@test "p-ip: ningún archivo versionado contiene la IP de tailnet del Xeon" {
  ip="100.88"; ip="${ip}.136.51"
  run git -C "$BATS_TEST_DIRNAME" grep -n -F "$ip" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

Los demás bats sin Docker siguen en verde: comparan contra el mismo valor que ahora es `100.64.0.10`.

Verificación:
- rojo antes del reemplazo: `bash $S/verificar.sh asterisk-endurecido-r2 1 --rojo 'bats -f "p-ip" infra/asterisk/tests/publicacion.bats'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 1 'bats infra/asterisk/tests/publicacion.bats infra/asterisk/tests/decision.bats infra/asterisk/tests/fuentes.bats infra/asterisk/tests/hook.bats infra/asterisk/tests/local.bats infra/asterisk/tests/pjsip.bats infra/asterisk/tests/softphone.bats infra/asterisk/tests/tls.bats'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 1 '! git grep -nE "100\.88\.136\.51"'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 1 'shellcheck -S error infra/asterisk/entrypoint.sh infra/asterisk/scripts/validar-publicacion.sh infra/asterisk/tests/humo.sh'`

Commit: `asterisk: la IP de tailnet de ejemplo reemplaza a la del Xeon en todo el árbol (regla: ninguna IP personal publicada)`.

## Tarea 2 — Workflow `.github/workflows/asterisk-imagen.yml`

Crear el archivo con este contenido funcional. Los nombres de los pasos pueden variar; las restricciones no:

- `name: Imagen Asterisk endurecida (solo CI)`.
- Disparadores: **solo** `push` a la rama `ci/asterisk-endurecido-r2` y `workflow_dispatch`. Nada de `pull_request` ni de otras ramas.
- `permissions: contents: read` a nivel de workflow. Ninguna otra permission; nada de `packages`.
- `concurrency: { group: asterisk-imagen-${{ github.ref }}, cancel-in-progress: true }`.
- Un único job `imagen`:
  - `runs-on: ubuntu-latest` literal, sin `vars.RUNNER_CI`, `self-hosted` ni `xeon`;
  - `timeout-minutes: 120`.
- Pasos:
  1. `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` con `persist-credentials: false`.
  2. Instalar bats: `sudo apt-get update && sudo apt-get install -y bats`.
  3. Correr todos los bats: `bats infra/asterisk/tests/` (en el runner hay Docker, así que también corren `infra`, `dialplan` y `webrtc`).
  4. Build: `docker build --build-arg MAKE_JOBS=4 -t seguridad-graneros/asterisk-1511:endurecido infra/asterisk`. Sin `push`, sin login a ningún registro y sin `docker/build-push-action`.
  5. Comprobaciones de la imagen, cada una en un paso propio y con `set -euo pipefail`:
     - `docker run --rm --entrypoint asterisk seguridad-graneros/asterisk-1511:endurecido -V | grep -q '^Asterisk 20\.22\.0'`
     - `test "$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -u asterisk):$(docker run --rm --entrypoint id seguridad-graneros/asterisk-1511:endurecido -g asterisk)" = "100:101"`
     - el `ldd` de los módulos y del binario no tiene bibliotecas faltantes: `test -z "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'for f in /usr/lib/asterisk/modules/*.so /usr/sbin/asterisk; do ldd $f 2>&1 | grep -q "Error loading shared library" && echo $f; done')"`
     - no hay módulos `cdr_*` ni `cel_*`: `test -z "$(docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'ls /usr/lib/asterisk/modules/ | grep -E "^(cdr|cel)_"')"`
     - no hay cabeceras: `docker run --rm --entrypoint sh seguridad-graneros/asterisk-1511:endurecido -c 'test ! -e /usr/include'`
  6. Prueba de humo, con este `env:` en el paso:
     - imagen y proyecto: `ASTERISK_IMAGEN=seguridad-graneros/asterisk-1511:endurecido`, `ASTERISK_CONTENEDOR=asterisk-endurecido`, `COMPOSE_PROJECT_NAME=asterisk-endurecido`;
     - red: `LAB_SUBNET=172.29.17.0/24`, `ASTERISK_LAB_IP=172.29.17.2`;
     - puertos: `ASTERISK_PUERTO_SIP=25060`, `ASTERISK_PUERTO_RTP=13000-13050`, `ASTERISK_PUERTO_WSS=28089`;
     - certificados: `LAB_CERT_DIR=${{ runner.temp }}/asterisk-certs`, `LAB_CERT_MONTADO=${{ runner.temp }}/asterisk-certs/montado`, `LAB_CERT_SIN_TAILSCALE=1`.

     Ejecuta `bash infra/asterisk/tests/humo.sh`. Sin `ASTERISK_TAILNET` ni `TRANSCRIBIR_LAB`.
  7. Limpieza con `if: always()`: `docker compose -p asterisk-endurecido -f infra/asterisk/docker-compose.asterisk.yml down -v --remove-orphans || true` y `rm -f infra/asterisk/.env`.
- Prohibido en el archivo: `secrets.`, `ghcr.io`, `docker push`, `push: true`, `docker/login-action`, `carga-segura`, `self-hosted`, `xeon`, `pull_request` y `upload-artifact`. Esta última prohibición es porque el `.env` y los certificados de la prueba no deben salir del runner.

Test nuevo `infra/asterisk/tests/ci-imagen.bats`, rojo antes de crear el workflow. Lee `"$BATS_TEST_DIRNAME/../../../.github/workflows/asterisk-imagen.yml"` y comprueba:
1. el archivo existe;
2. `runs-on: ubuntu-latest` y ninguna aparición de `self-hosted`, `xeon` ni `RUNNER_CI`;
3. `contents: read` y ninguna aparición de `packages:`, `secrets.`, `ghcr.io`, `docker push`, `push: true`, `login-action` ni `upload-artifact`;
4. el workflow contiene la línea `ci/asterisk-endurecido-r2` y no contiene `pull_request`;
5. cada línea con `uses:` lleva `@` y 40 caracteres hexadecimales;
6. aparece `if: always()` y, en el mismo archivo, `down -v`;
7. el paso de humo trae `LAB_CERT_SIN_TAILSCALE: 1` (o `"1"`) y `ASTERISK_IMAGEN: seguridad-graneros/asterisk-1511:endurecido`;
8. no aparece `carga-segura` ni `CARGA_MAX`;
9. `actionlint` sobre el archivo sale 0 (con `skip` si `actionlint` no está instalado).

Verificación:
- rojo: `bash $S/verificar.sh asterisk-endurecido-r2 2 --rojo 'bats infra/asterisk/tests/ci-imagen.bats'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 2 'bats infra/asterisk/tests/ci-imagen.bats'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 2 'actionlint .github/workflows/asterisk-imagen.yml'`

Commit: `ci: workflow solo-CI que compila y prueba la imagen endurecida de Asterisk en GitHub, sin push de imagen`.

## Tarea 3 — Sacar el nombre de host de la tailnet del Xeon

Pedido por Brain el 3-dic. El nombre de host completo de la tailnet del Xeon (expresión regular `xeon-x99\.tail86[4]b6d\.ts\.net`) identifica la máquina y la tailnet. Aparece en `README.md:152,159`, `scripts/certificado-lab.sh:7,20` (`DOMINIO`), `scripts/llamada-wss-prueba.py:43`, `scripts/registro-wss-prueba.py:17,90`, `softphone/app.js:13,16`, `softphone/index.html:7` (CSP), `tests/softphone-configuracion.cjs:21,23,30`, `tests/softphone.bats:42` y `tests/webrtc.bats:126`.

Reemplazar cada aparición, dentro de `infra/asterisk/`, por `laboratorio.tailnet.example`, en reemplazo exacto. `docs/CI-RUNNERS-XEON.md` no se toca: ya está en develop y solo nombra la máquina, no la tailnet. Donde un comentario diga que ese nombre es el del Xeon, pasar a llamarlo «nombre de ejemplo; el laboratorio real lo fija en su copia local».

Test nuevo en `infra/asterisk/tests/publicacion.bats`, rojo antes del reemplazo:

```bash
@test "p-host: ningún archivo versionado contiene el id de la tailnet del Xeon" {
  id="tail86"; id="${id}4b6d"
  run git -C "$BATS_TEST_DIRNAME" grep -n -F "$id" -- ':(top)'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}
```

Verificación:
- rojo antes del reemplazo: `bash $S/verificar.sh asterisk-endurecido-r2 3 --rojo 'bats -f "p-host" infra/asterisk/tests/publicacion.bats'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 3 'bats infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/publicacion.bats infra/asterisk/tests/decision.bats infra/asterisk/tests/fuentes.bats infra/asterisk/tests/hook.bats infra/asterisk/tests/local.bats infra/asterisk/tests/pjsip.bats infra/asterisk/tests/softphone.bats infra/asterisk/tests/tls.bats'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 3 '! git grep -nE "tail86[4]b6d|xeon-x99\.tail"'`
- verde: `bash $S/verificar.sh asterisk-endurecido-r2 3 'node infra/asterisk/tests/softphone-configuracion.cjs'`

Commit: `asterisk: nombre de host de tailnet de ejemplo en vez del del Xeon (regla: nada que ubique al servidor en lo publicado)`.

## Verificación final (constructor, sin Docker)

- `bash $S/verificar.sh asterisk-endurecido-r2 final 'bats infra/asterisk/tests/ci-imagen.bats infra/asterisk/tests/publicacion.bats infra/asterisk/tests/decision.bats infra/asterisk/tests/fuentes.bats infra/asterisk/tests/hook.bats infra/asterisk/tests/local.bats infra/asterisk/tests/pjsip.bats infra/asterisk/tests/softphone.bats infra/asterisk/tests/tls.bats'`
- `bash $S/verificar.sh asterisk-endurecido-r2 final '! git grep -nE "100\.88\.136\.51"'`
- `bash $S/verificar.sh asterisk-endurecido-r2 final 'actionlint .github/workflows/asterisk-imagen.yml'`
- `bash $S/verificar.sh asterisk-endurecido-r2 final '! git grep -nE "tail86[4]b6d|xeon-x99\.tail"'`

## Después de la revisión (lo hace el arquitecto, no el constructor)

1. Fundir todos los commits de la rama (deb46716, el de la Tarea 1, el de la Tarea 2 y el de la Tarea 3) en un solo commit (`git reset --soft` sobre `origin/develop` y commit nuevo), para que ningún commit de la historia publicada contenga la IP.
2. Comprobar la historia completa:
   - `git log -p origin/develop..HEAD | grep -cE '100\.88\.136\.51'` debe dar 0;
   - `git grep -nE '100\.88\.136\.51'` debe salir vacío;
   - `git log -p origin/develop..HEAD | grep -cE 'tail86[4]b6d'` debe dar 0;
   - ninguna otra IP de `100.64.0.0/10` salvo `100.64.0.10` y los límites de rango de `hook.bats`.
3. Push de `ci/asterisk-endurecido-r2` a `Graneros-Municipalidad/seguridad-graneros`, sin PR, y seguir el run de Actions hasta que quede en verde.

## Fuera de alcance

- PR o merge a develop o main, y push de imagen a GHCR.
- Tocar el laboratorio vivo (`asterisk-1511`, `asterisk-f5*`, la imagen `:lab`), el worktree `seg-asterisk`, el dialplan o `extensions*.conf`.
- El runbook de `docs/DESPLIEGUE.md` y el cambio de imagen por defecto del compose: van después, en la rama real, cuando el humo de Actions esté en verde.
- Los slugs `seg-tel-*`, que se rehacen como r2 en otro carril.

PLAN_LISTO
