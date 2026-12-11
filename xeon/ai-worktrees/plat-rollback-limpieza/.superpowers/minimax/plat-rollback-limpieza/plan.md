# plat-rollback-limpieza — vuelta atrás con la imagen en disco, limpieza de GHCR por tipo de dueño, imagen de monitoreo en minúsculas

Repo plataforma-graneros, worktree `~/ai-worktrees/plat-rollback-limpieza`, rama `bugfix/rollback-limpieza-ghcr`.
Base: `3a2c3bae0675166878c9df2208bd3ca6a1716a1f` (origin/develop, merge de #143). Destino: PR a develop. Sin release
ni despliegue.

## Sellado sin nueva crítica (ARQ_CRITICA_PLAN=0)

Cuatro rondas de crítica (Opus; en la cuarta, Copilot y Opus). Todas las objeciones están aplicadas; las de la ronda 4
(shebang `#!/usr/bin/env bash` en los comandos falsos, comentario `:55` de `limpieza-ghcr.yml`, verificación en CI en
sección propia del arquitecto, publicación del PR por el arquitecto) quedaron verificadas en local: rojos de las
tareas 1-3 en la base (salida 1) y verdes 1, 2, 3 y final (salida 0, 65 `ok`). Decisión del coordinador (4-dic) por
la regla de un solo carril muni con Codex/agy a la vez.

## Datos de cliente: no

Solo workflows y tests; ningún dato de personas ni secreto.

## Diagnóstico

### A. La vuelta atrás pregunta al registro aunque la imagen anterior esté en disco

`docker-compose.prod.yml` de los dos servicios declara `pull_policy: always`
(`registro-accesos-graneros/docker-compose.prod.yml:4,34`, `escaneo-archivos-graneros/docker-compose.prod.yml:4,36`).
La función `volver_atras` del paso «Desplegar y verificar» vuelve a la imagen anterior con:

- `.github/workflows/imagen-registro-accesos.yml:524-525`: `export APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}"` y
  `$COMPOSE up -d --wait --wait-timeout 300` (14 espacios de sangría).
- `.github/workflows/imagen-escaneo-archivos.yml:527-528`: igual, con `--wait-timeout 900`.

Con `pull_policy: always`, ese `up` pide la imagen al registro. Si el registro no la entrega (la limpieza de GHCR
borró la versión, GHCR caído o token rechazado), el `up` falla y la vuelta atrás deja la isla con la versión nueva,
que es la que no funciona. `docker compose up --pull missing` usa la imagen local si está y solo la baja si falta.
Compose del VPS: `Docker Compose version v5.8.0`, y `docker compose up --help` lista
`--pull string  Pull image before running ("always"|"missing"|"never")` (comprobado por el arquitecto como
app-accesos). Es el mismo arreglo que ya está en producción en atencionvecino (`.github/workflows/imagen.yml:562`,
`APP_IMAGE=... $COMPOSE up -d --pull missing`, con su test
`DespliegueVuelveAtrasTest::test_recupera_la_imagen_local_aunque_su_etiqueta_ya_no_exista_en_el_registro`).

Qué se comprobó y qué no:
- El texto de la ayuda de Compose v5.8.0 (arriba). Que `up --pull missing` gana sobre el `pull_policy: always` del
  servicio NO se comprobó en vivo (no hay corrida de vuelta atrás real en atencionvecino ni aquí, y no se levantan
  contenedores en el Xeon ni en las islas para probarlo). Queda como «según la ayuda y el código de Compose, no en vivo».
- Que la imagen anterior esté en disco con el nombre NUEVO. En la isla `app-accesos` están
  `ghcr.io/graneros-municipalidad/registro-accesos-graneros-app:6d50d916…` (la desplegada, release #144) y `:1bf2e61e…`;
  la próxima vuelta atrás será a `6d50d916`, que ya tiene el nombre nuevo: no hace falta re-etiquetar. En `app-escaneo`
  no hay ninguna imagen de escaneo-archivos (no está desplegado): su primera vuelta atrás posible ya será con el
  nombre nuevo. Ninguna transición pendiente.
- Que nada borre la imagen anterior del disco:
  `grep -rnE 'image prune|system prune|rmi |builder prune' deploy/ registro-accesos-graneros/ escaneo-archivos-graneros/ .github/`
  no devuelve nada, y en el VPS no hay `prune` en `/etc/cron*` ni `/etc/systemd/system` (comprobado por el arquitecto).

El despliegue normal (`imagen-registro-accesos.yml:604`, `imagen-escaneo-archivos.yml:609`, 10 espacios) NO cambia:
ahí `pull_policy: always` es lo correcto.

`--pull missing` va al final de la línea (`... --wait-timeout 300 --pull missing`) para que los tests PHP existentes
sigan pasando: `tests/Unit/WorkflowVuelveAtrasTest.php:109` de cada servicio exige `up -d --wait` después de volver.

### B. limpieza-ghcr.yml usa siempre la ruta de usuario

`.github/workflows/limpieza-ghcr.yml:69` lista con `gh api --paginate "/users/$OWNER/packages/container/..."` y
`:176` borra con `gh api -X DELETE "/users/$OWNER/packages/container/..."`. Desde el traspaso, el dueño es la
organización `Graneros-Municipalidad`: la API de paquetes de una organización es `/orgs/<org>/...`, el listado falla,
el paquete «se omite» con un `::warning::` y no se borra nada. atencionvecino ya lo resolvió
(`limpieza-ghcr.yml:63-79` en develop): consulta `gh api "users/$OWNER" --jq .type` y elige `orgs` o `users`; si no
puede consultar o el tipo es otro, falla sin borrar. El bloque se copia tal cual
(`aceptacion/bloque-dueno.txt`, idéntico byte a byte a esas líneas de atencionvecino; comprobado con `diff`).

`escaneo-archivos-graneros/tests/Unit/LimpiezaGhcrTest.php:152-162` tiene un `gh` falso que responde el listado a
cualquier llamada que no sea DELETE. Con el cambio, la consulta del tipo recibiría el listado JSON como tipo y el
script fallaría («Tipo de dueño inesperado»). Hay que enseñarle al falso a responder `User` a
`gh api users/muni-graneros` (el dueño que usa ese test, `:196`). De paso se corrige su comentario de cabecera
(`:11`), que dice que la cuenta «es» de tipo usuario.

Con B la limpieza volvería a borrar de verdad (hoy no borra nada porque el listado falla) y con `KEEP=1`. César no
autorizó borrar imágenes, y el workflow ya está deshabilitado en GitHub. Por eso B también quita el `schedule:`
(`limpieza-ghcr.yml:25-26`, `cron '17 5 * * 0'`): queda solo `workflow_dispatch`, que nadie corre sin su autorización.

### C. imagen-monitoreo.yml escribe el dueño viejo a mano

`.github/workflows/imagen-monitoreo.yml:42`: `env: IMAGEN: ghcr.io/muni-graneros/uptime-kuma-graneros` a nivel de
workflow. Es la única mención de `muni-graneros` en el archivo. Los tres jobs la usan solo en `run:` de bash
(`$IMAGEN`/`${IMAGEN}`): `construir` (`:76-168`), `publicar` (`:198-229`), `vigilar` (`:256-288`). Se aplica el mismo
fijador que #143 dejó en registro/escaneo (`deploy/tests/imagen-en-minusculas.bats`): primer paso de cada job,
`shell: bash`, `run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/uptime-kuma-graneros" >> "$GITHUB_ENV"`, y se
quita el `IMAGEN:` del `env:` del workflow (un `env:` gana sobre `$GITHUB_ENV`).

`deploy/monitoreo/docker-compose.yml:21,69` (y `deploy/tests/monitoreo.bats:26`, comentario de
`deploy/monitoreo/isla-monitoreo.sh:9`) clavan `ghcr.io/muni-graneros/uptime-kuma-graneros@${MONITOREO_IMAGEN_DIGEST}`.
Eso queda FUERA de alcance: el digest que tiene hoy la isla es del paquete del dueño viejo, y con el token del
arquitecto `gh api /orgs/Graneros-Municipalidad/packages/container/uptime-kuma-graneros` da 404. Cambiar el compose
exige antes publicar la imagen con este workflow desde main bajo `graneros-municipalidad` y desplegar la isla con
el digest nuevo; hacerlo ahora rompería el siguiente `isla-monitoreo.sh`.

Consecuencia aceptada: desde que C llegue a main y hasta que se publique la imagen bajo la organización, `vigilar`
pide `ghcr.io/graneros-municipalidad/uptime-kuma-graneros:2.5.11-graneros.1`. Si el registro dice que no existe, el
job deja un `::warning::` y no vigila (`imagen-monitoreo.yml:259-262`); si responde `denied`, falla (`:263-266`). Y
después de publicar, vigila la imagen reconstruida, no el digest que corre la isla, hasta que la isla se actualice.
Hoy, con el nombre viejo, `vigilar` tampoco es fiable tras el traspaso. Los pasos para cerrar esto están en
«Pendiente tras el release».

### Línea base (medida por el arquitecto en la base)

- `bats deploy/tests`: 53 `ok`, 0 `not ok`, salida 0.
- `red-team-fuzzer .`: salida 0. `universal-pattern-detector --with-semgrep .`: salida 0, «Sin hallazgos».
- `"$HOME/.local/bin/actionlint" -shellcheck= -ignore 'label "accesos" is unknown' -ignore 'label "escaneo" is unknown'` sobre los 4
  workflows: salida 0. (Con shellcheck activado, actionlint no termina en minutos sobre los dos workflows grandes;
  por eso `-shellcheck=`. El CI no corre actionlint.)
- Los tres tests de aceptación nuevos, en un prototipo con los cambios de este plan, dan 12 `ok`; sobre la base, el
  de la tarea 1 da `ok 1` y `not ok 2`, `not ok 3`; el de la tarea 2 da `ok 2` y `not ok 1, 3, 4, 5, 6`; el de la tarea
  3 da `not ok 1, 2, 3`. `shellcheck 0.12.0 --severity=warning` sobre los tres: sin avisos. Los
  comandos falsos usan `#!/usr/bin/env bash` (la imagen `bats/bats:1.11.0` del CI trae bash fuera de `/bin`, como ya
  asumen `vigencia-imagenes.bats:36` y `monitoreo.bats:298`); no se probó en esa imagen porque en el Xeon no se corre
  Docker: lo confirma el job `shell` del PR.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son cambios de una línea o de un bloque copiado. B reutiliza un bloque probado en atencionvecino
(misma estrategia por tipo de dueño elegida con `case`, no un patrón de objetos). Los tests siguen el patrón de
«doble de prueba» del resto de `deploy/tests`: comandos falsos en el `PATH` que anotan en una bitácora.

## Tarea 1 — vuelta atrás con `--pull missing`

### Cambio

- `.github/workflows/imagen-registro-accesos.yml`, la línea de `volver_atras` (14 espacios)
  `              $COMPOSE up -d --wait --wait-timeout 300` pasa a
  `              $COMPOSE up -d --wait --wait-timeout 300 --pull missing`.
- `.github/workflows/imagen-escaneo-archivos.yml`, la línea de `volver_atras` (14 espacios)
  `              $COMPOSE up -d --wait --wait-timeout 900` pasa a
  `              $COMPOSE up -d --wait --wait-timeout 900 --pull missing`.
- Nada más en esos archivos. Las líneas de 10 espacios (despliegue normal) no se tocan.

### Test de aceptación — `deploy/tests/vuelta-atras-imagen-local.bats` (nuevo)

Es `.superpowers/minimax/plat-rollback-limpieza/aceptacion/vuelta-atras-imagen-local.bats`, copiado sin cambios
(`comprobar.sh` lo compara por sha256). Ejecuta el bash real del paso «Desplegar y verificar» con `docker`, `git`,
`curl` y `sleep` falsos; la imagen nueva falla en `up -d --wait`, y con «solo en disco» un `up -d` de la imagen
anterior sin `--pull missing|never` falla y deja `curl` sin respuesta. Casos:

1. control: con la imagen anterior en el registro, falla la nueva y vuelve a la anterior (pasa también en la base:
   prueba que el arnés ejecuta el paso real).
2. con la imagen anterior solo en disco, la vuelta atrás la usa sin preguntar al registro.
3. `--pull missing` aparece exactamente una vez en el paso y dentro de `volver_atras`.

### Cierre de la tarea 1 (en este orden)

0. `cp .superpowers/minimax/plat-rollback-limpieza/aceptacion/vuelta-atras-imagen-local.bats deploy/tests/`
0a. Rojo, tal cual:
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-rollback-limpieza 1 --rojo 'out=$(bats --tap deploy/tests/vuelta-atras-imagen-local.bats) || true; echo "$out"; if grep -qx "ok 1 control: con la imagen anterior en el registro, falla la nueva y vuelve a la anterior" <<<"$out" && grep -q "^not ok 2 con la imagen anterior solo en disco" <<<"$out" && grep -q "^not ok 3 solo la vuelta atrás usa --pull missing" <<<"$out"; then exit 1; else echo "ROJO INESPERADO"; exit 0; fi'`
    (sale 1 = rojo esperado: control verde y los casos 2 y 3 rojos por nombre).
1. Hacer el cambio de arriba.
2. Verificación de la tarea 1 (abajo), tal cual, hasta que salga 0.
3. Commit: `git -c core.fsmonitor=false add -- deploy/tests/vuelta-atras-imagen-local.bats` y
   `git -c core.fsmonitor=false commit --only -m "fix(despliegue): la vuelta atrás usa la imagen en disco (--pull missing)" -- .github/workflows/imagen-registro-accesos.yml .github/workflows/imagen-escaneo-archivos.yml deploy/tests/vuelta-atras-imagen-local.bats`

### Verificación de la tarea 1

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-rollback-limpieza 1 'set -e; bash .superpowers/minimax/plat-rollback-limpieza/comprobar.sh 1; out=$(bats --tap deploy/tests/vuelta-atras-imagen-local.bats); echo "$out"; [ "$(grep -c "^ok " <<<"$out")" -eq 3 ]'`

## Tarea 2 — limpieza-ghcr.yml elige /orgs o /users según el dueño y solo corre a mano

### Cambio

- `.github/workflows/limpieza-ghcr.yml`: insertar el contenido de
  `.superpowers/minimax/plat-rollback-limpieza/aceptacion/bloque-dueno.txt` (18 líneas: 17 de código y comentario con
  10 espacios de sangría y una en blanco al final) justo antes de la línea
  `          # Bytes que se liberan y bytes que quedan, para el resumen del trabajo.` (hoy `:63`).
- En el mismo archivo, `gh api --paginate "/users/$OWNER/` pasa a `gh api --paginate "/$PREFIJO/$OWNER/` (hoy `:69`) y
  `gh api -X DELETE "/users/$OWNER/` pasa a `gh api -X DELETE "/$PREFIJO/$OWNER/` (hoy `:176`). Las URL de
  `https://ghcr.io/...` (`:95`, `:100`, `:133`, `:140`) no cambian: el registro no distingue organización y usuario.
- Mismo archivo, disparadores: las líneas `  schedule:` y `    - cron: '17 5 * * 0'` (hoy `:25-26`) se reemplazan por
  una sola línea `  # Solo a mano: borrar imágenes requiere autorización de César (sin `schedule:`).`; `workflow_dispatch`
  y sus `inputs` quedan igual. En el comentario de cabecera (hoy `:4`), `nunca se borra ninguna. Una vez por semana`
  pasa a `nunca se borra ninguna. Al ejecutarlo a mano` (el resto de la línea y de las demás, igual). Y el comentario
  del paso (hoy `:55`) `          # En la ejecución programada no hay input: ahí se borra de verdad.` pasa a
  `          # Solo hay workflow_dispatch; sin input se borraría de verdad: correr primero con simular=true.`
- `escaneo-archivos-graneros/tests/Unit/LimpiezaGhcrTest.php`: en el `gh` falso, justo después del `fi` que cierra el
  bloque DELETE (hoy `:160`), agregar estas 4 líneas (4 espacios de sangría base, como el resto del heredoc):

```
    if [ "${1:-}" = "api" ] && [ "${2:-}" = "users/muni-graneros" ]; then
        echo User
        exit 0
    fi
```

- Mismo archivo, línea `:11`
  la línea que empieza con ` * La cuenta institucional` y termina en `es de tipo USUARIO con plan Free:` se reemplaza por estas 2 líneas:

```
 * La cuenta institucional (`muni-graneros`, de tipo USUARIO hasta el traspaso a la
 * organización `Graneros-Municipalidad`) tenía plan Free:
```

### Test de aceptación — `deploy/tests/limpieza-ghcr-dueno.bats` (nuevo)

Es `aceptacion/limpieza-ghcr-dueno.bats`, copiado sin cambios. Ejecuta el bash real del paso «Borrar versiones
sobrantes» con un `gh` falso que anota las llamadas, responde el tipo y hace fallar el listado (así no necesita `jq`,
que la imagen `bats/bats:1.11.0` del CI no trae). Casos:

1. dueño organización (`Graneros-Municipalidad`): consulta `users/graneros-municipalidad` y lista con
   `/orgs/graneros-municipalidad/...`, sin ninguna ruta `/users/`.
2. dueño usuario (`muni-graneros`): lista con `/users/muni-graneros/...` (pasa también en la base: control).
3. si la consulta del tipo falla: sale 1 con «No se pudo consultar el tipo de graneros-municipalidad» y no lista ni
   borra.
4. tipo inesperado (`Bot`): sale 1 con «Tipo de dueño inesperado para graneros-municipalidad: Bot» y no lista ni borra.
5. el DELETE y el listado usan `/$PREFIJO/$OWNER/` (una vez cada uno) y no queda `/users/$OWNER` en el workflow.
6. solo corre a mano: ninguna línea `schedule:` ni `- cron:` y sí `  workflow_dispatch:`.

### Cierre de la tarea 2 (en este orden)

0. `cp .superpowers/minimax/plat-rollback-limpieza/aceptacion/limpieza-ghcr-dueno.bats deploy/tests/`
0a. Rojo, tal cual:
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-rollback-limpieza 2 --rojo 'out=$(bats --tap deploy/tests/limpieza-ghcr-dueno.bats) || true; echo "$out"; if grep -q "^ok 2 dueño usuario" <<<"$out" && grep -q "^not ok 1 dueño organización" <<<"$out" && grep -q "^not ok 3 si no se puede consultar" <<<"$out" && grep -q "^not ok 4 un tipo de dueño inesperado" <<<"$out" && grep -q "^not ok 5 el borrado usa el mismo prefijo" <<<"$out" && grep -q "^not ok 6 solo corre a mano" <<<"$out"; then exit 1; else echo "ROJO INESPERADO"; exit 0; fi'`
1. Hacer el cambio de arriba (workflow y test PHP).
2. Verificación de la tarea 2 (abajo), tal cual, hasta que salga 0.
3. Commit: `git -c core.fsmonitor=false add -- deploy/tests/limpieza-ghcr-dueno.bats` y
   `git -c core.fsmonitor=false commit --only -m "fix(ghcr): la limpieza usa /orgs o /users según el dueño y solo corre a mano" -- .github/workflows/limpieza-ghcr.yml escaneo-archivos-graneros/tests/Unit/LimpiezaGhcrTest.php deploy/tests/limpieza-ghcr-dueno.bats`

### Verificación de la tarea 2

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-rollback-limpieza 2 'set -e; bash .superpowers/minimax/plat-rollback-limpieza/comprobar.sh 2; php -l escaneo-archivos-graneros/tests/Unit/LimpiezaGhcrTest.php; out=$(bats --tap deploy/tests/limpieza-ghcr-dueno.bats); echo "$out"; [ "$(grep -c "^ok " <<<"$out")" -eq 6 ]'`

`LimpiezaGhcrTest.php` no se ejecuta en local (sin `vendor/`): corre en el CI de GitHub (ver «Verificación en CI»).

## Tarea 3 — imagen-monitoreo.yml arma el nombre en minúsculas

### Cambio

- `.github/workflows/imagen-monitoreo.yml`: borrar la línea `  IMAGEN: ghcr.io/muni-graneros/uptime-kuma-graneros`
  del `env:` del workflow (hoy `:42`); `ETIQUETA` y `TRIVY_VERSION` quedan.
- Como primer paso de cada uno de los jobs `construir`, `publicar` y `vigilar` (inmediatamente después de su
  `    steps:`), estas 4 líneas (la última en blanco):

```
      - name: Nombre de la imagen en minúsculas
        shell: bash
        run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/uptime-kuma-graneros" >> "$GITHUB_ENV"

```

- Nada más. `deploy/monitoreo/**` y `deploy/tests/monitoreo.bats` no se tocan (ver Diagnóstico C).

### Test de aceptación — `deploy/tests/imagen-monitoreo-minusculas.bats` (nuevo)

Es `aceptacion/imagen-monitoreo-minusculas.bats`, copiado sin cambios. Casos:

1. el workflow no menciona `muni-graneros` ni `github.repository_owner` y no tiene ninguna línea `IMAGEN:` de `env:`.
2. `construir`, `publicar` y `vigilar` tienen el fijador (nombre, `shell: bash` y `run` exactos) como primer paso, y
   toda línea del job que usa `$IMAGEN`, `${IMAGEN}` o `env.IMAGEN` va después; el `run` aparece exactamente 3 veces.
3. el `run` del fijador, ejecutado con `GITHUB_REPOSITORY_OWNER=Graneros-Municipalidad`, escribe una sola línea
   `IMAGEN=ghcr.io/graneros-municipalidad/uptime-kuma-graneros`.

### Cierre de la tarea 3 (en este orden)

0. `cp .superpowers/minimax/plat-rollback-limpieza/aceptacion/imagen-monitoreo-minusculas.bats deploy/tests/`
0a. Rojo, tal cual:
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-rollback-limpieza 3 --rojo 'out=$(bats --tap deploy/tests/imagen-monitoreo-minusculas.bats) || true; echo "$out"; if grep -q "^not ok 1 el workflow no escribe el dueño a mano" <<<"$out" && grep -q "^not ok 2 construir, publicar y vigilar" <<<"$out" && grep -q "^not ok 3 el comando del fijador" <<<"$out"; then exit 1; else echo "ROJO INESPERADO"; exit 0; fi'`
1. Hacer el cambio de arriba.
2. Verificación de la tarea 3 (abajo), tal cual, hasta que salga 0.
3. Commit: `git -c core.fsmonitor=false add -- deploy/tests/imagen-monitoreo-minusculas.bats` y
   `git -c core.fsmonitor=false commit --only -m "fix(monitoreo): nombre de la imagen desde el dueño del repo, en minúsculas" -- .github/workflows/imagen-monitoreo.yml deploy/tests/imagen-monitoreo-minusculas.bats`

### Verificación de la tarea 3

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-rollback-limpieza 3 'set -e; bash .superpowers/minimax/plat-rollback-limpieza/comprobar.sh 3; out=$(bats --tap deploy/tests/imagen-monitoreo-minusculas.bats); echo "$out"; [ "$(grep -c "^ok " <<<"$out")" -eq 3 ]'`

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-rollback-limpieza final 'set -e; bash .superpowers/minimax/plat-rollback-limpieza/comprobar.sh final; out=$(bats --tap deploy/tests); echo "$out" | tail -3; [ "$(grep -c "^ok " <<<"$out")" -eq 65 ]; [ "$(grep -c "^not ok " <<<"$out" || true)" -eq 0 ]; "$HOME/.local/bin/actionlint" -shellcheck= -ignore "label \"accesos\" is unknown" -ignore "label \"escaneo\" is unknown" .github/workflows/imagen-registro-accesos.yml .github/workflows/imagen-escaneo-archivos.yml .github/workflows/limpieza-ghcr.yml .github/workflows/imagen-monitoreo.yml; red-team-fuzzer .; universal-pattern-detector --with-semgrep .'`

65 = 53 de la base + 3 + 6 + 3. En los escáneres, salida 1 = hallazgo alto: si está en un archivo de este plan, se
corrige; si está en otro archivo, no se toca: se escribe `bloqueo.md` y se detiene. Nunca se reformula un comando.

## Verificación en CI (solo el arquitecto, tras el PR; el constructor no hace nada de esto)

Tras la aprobación, el arquitecto publica la rama (`git push` por `origin` con `pushurl` SSH) y abre el PR a develop:
lo autorizó César en el encargo de este carril. Hasta entonces el cambio queda «verificado en local, no en CI». En el
CI del PR el arquitecto comprueba en el log de Pest del job de escaneo-archivos que «no borra la imagen desplegada…» e «informa de
los MB que libera…» salen `passed` y no `skipped` (se saltan sin `jq`); si salen saltados, queda escrito como no
verificado en el informe. Igual con el job `shell` de `ci.yml` (`make deploy-test`, imagen `bats/bats:1.11.0` con
busybox, sin `jq`, repo en solo lectura): el arquitecto comprueba en su log 65 `ok` y 0 `not ok`. Si un test nuevo
falla ahí por una diferencia de busybox, el arquitecto lo registra en `bloqueo.md` y corrige el test con un plan
nuevo; el constructor no lo toca. También en el CI del PR: el job `construir` de `imagen-monitoreo.yml` termina en
verde y su log muestra `Imagen construida: ghcr.io/graneros-municipalidad/uptime-kuma-graneros:2.5.11-graneros.1`; y
en el log de Pest de cada servicio, «vuelve a la versión anterior y verifica su salud…» sale `passed` en sus 4
variantes, no `skipped`.

## Reglas

- Sin Docker, sin `composer install`, sin `npm install`, sin suites PHP en local (carga cero en el Xeon).
- Si un 0a no registra rojo (el comando imprime «ROJO INESPERADO» y sale 0, y `verificar.sh` lo rechaza), se
  escribe `bloqueo.md` y se detiene sin tocar código.
- Los pasos 0 y 0a de cada tarea se ejecutan una sola vez. Es un reintento si `verificacion.txt` ya tiene el bloque
  `--rojo` de esa tarea: entonces no se repiten 0 y 0a, se corrige lo que observó la revisión, se vuelve a correr la
  verificación de la tarea y se hace un commit nuevo (no `--amend`).
- Los tests de `aceptacion/`, `comprobar.sh`, `esperado.sha256` y `bloque-dueno.txt` los escribió el arquitecto: no
  se editan. Si un test copiado no pasa con el cambio descrito, se escribe `bloqueo.md` y se detiene.
- `verificacion.txt` es de solo anexar. No tocar `.githooks`, ni `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO`, ni la
  skill del arquitecto. Sin push.
- Commits en español, sin atribución a IA.

## Pendiente tras el release (no lo hace el constructor)

1. Limpieza de GHCR: no ejecutarla hasta que César lo autorice. Ya está deshabilitada en GitHub y, con este plan, sin
   `schedule:`. Cuando lo autorice: `workflow_dispatch` con `simular=true`, revisar lo que conserva y lo que borraría,
   y en la primera corrida real contar los `::warning::No se pudo borrar` (si aparecen, el token no tiene permiso
   sobre los paquetes de la organización).
2. Monitoreo: el merge a main que toca `imagen-monitoreo.yml` dispara `publicar` solo (push con filtro de paths,
   `:25-29`) y crea el paquete en la organización, privado por defecto. Antes de llevarlo a la isla, comprobar su
   visibilidad y acceso (público, o `docker login` con token de lectura en la isla) y que la cuota de paquetes de la
   organización lo admite. Después, llevar a la isla el digest con `MONITOREO_IMAGEN_DIGEST=<digest> bash isla-monitoreo.sh`; en un carril siguiente, cambiar
   `deploy/monitoreo/docker-compose.yml:21,69`, `deploy/tests/monitoreo.bats:26,304` y el comentario de
   `isla-monitoreo.sh:9` al nombre nuevo.

## Fuera de alcance

- `deploy/monitoreo/docker-compose.yml`, `deploy/monitoreo/isla-monitoreo.sh`, `deploy/tests/monitoreo.bats` y el
  digest de la isla de monitoreo (Diagnóstico C).
- Que `PAQUETES` de `limpieza-ghcr.yml` incluya `uptime-kuma-graneros`.
- Los permisos del token de limpieza sobre paquetes de la organización (`GHCR_LIMPIEZA_TOKEN || GITHUB_TOKEN`).
- Los mismos arreglos en otros repos (atencionvecino, paginaweb, ferias, rrhh): otros carriles.
- Release a main y despliegue.

PLAN_LISTO
