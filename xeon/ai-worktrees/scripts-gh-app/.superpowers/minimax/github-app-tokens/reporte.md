# Reporte de construcción — github-app-tokens

Repo `buguenocesar92/scripts`, worktree `~/ai-worktrees/scripts-gh-app`, rama `feature/github-app-tokens` desde
`842bda8`. Este archivo es un **artefacto local de construcción**: no forma parte del producto y **no está
versionado** (la revisión 2 pidió sacarlo del commit de implementación).

## Ronda 1 — las cinco tareas del plan

| Tarea | Commit | Verificación |
|---|---|---|
| 1. Biblioteca y `gh-app-token` | `2ff9083` | `1..27` ok, shellcheck limpio |
| 2. `instalar-gh-app-secretos` | `6556818` | `1..49` ok (27 + 22), shellcheck limpio |
| 3. Piloto muni (seguridad-graneros, local) | `272144c` | `1..7` ok |
| 4. Piloto personal (hefesto-cotizador, solo parche) | `6284993` | `1..13` ok |
| 5. `docs/github-app/PASOS-CESAR.md` | `e7c14ec` | `1..5` ok |

## Ronda 2 — correcciones que pidió la revisión 2 (veredicto CAMBIOS)

| # | Hallazgo | Qué se cambió | Commit |
|---|---|---|---|
| 1 | El token se guardaba y se usaba para revocar **antes** de validar su formato (`lib.sh`) | El formato se valida antes de escribir o usar el token; `gha_api` rechaza credenciales que no calcen con `^[A-Za-z0-9._-]+$`; test nuevo: un token manipulado no se guarda, no se usa y no provoca `DELETE` ni otra transferencia | `041118a` |
| 2 | `gha_no_compartida` leía la otra entidad con `head`/`openssl` y descartaba errores | La otra entidad se valida con `gha_seguro`, `gha_client_id` y `gha_clave` y **falla cerrado**; tests nuevos: directorio en 755, clave como enlace, client-id inválido, clave que no es clave | `041118a` |
| 3 | `gh auth token` con `\|\| true` aceptaba texto impreso antes de un fallo | Se captura el estado real y se exige salida no vacía; test nuevo: salida presente + estado distinto de cero | `ba3635f` |
| 4 | Un `gh secret list` inválido o truncado se tomaba como «el repo no usa el PAT» | La respuesta se valida con `jq -e` (arreglo de objetos con `name` textual) y aborta antes de escribir; tests nuevos: salida truncada y esquema equivocado | `ba3635f` |
| 5 | Un destino de `--composer-auth` que fuera directorio hacía que `mv -f` escribiera dentro y anunciara falsamente la ruta | El destino se rechaza antes de llamar a la API, se usa `mv -T --` y se comprueba que la ruta exacta quede como archivo regular; tests nuevos: destino directorio y destino enlace simbólico | `041118a` |
| 6 | El ejemplo asignaba a `COMPOSER_AUTH` la ruta del archivo (Composer espera el JSON) | El ejemplo usa `COMPOSER_AUTH="$(cat /tmp/composer-auth.json)" composer install`; test nuevo en `pasos.bats` | `abc6ad4` |
| 7 | La retirada del secreto pedía el token sin quitar `GH_TOKEN`/`GITHUB_TOKEN` y solo mostraba la entidad municipal | Se documenta `env -u GH_TOKEN -u GITHUB_TOKEN gh auth token --user <entidad>` con comprobación de estado, para **las dos** entidades, y el uso de la variable en `gh secret delete`; test nuevo en `pasos.bats` | `abc6ad4` |
| 8 | Se afirmaba que una App no instalada o una action bloqueada caían al PAT | El texto aclara que el respaldo al PAT opera **solo cuando el paso de la App se omite** por faltar los secretos; si el paso se ejecuta y falla, el job **se detiene** (no hay `continue-on-error`); test nuevo en `pasos.bats` | `abc6ad4` |
| 9 | `reporte.md` versionado sin ser parte del plan | Salió del índice (`git rm --cached`), sigue en disco como artefacto local | `f477c30` |

Todas las correcciones se hicieron con TDD: test rojo (`--rojo`) antes del código y verde después. Cada par
queda en `verificacion.txt` con su código de salida real.

## Estado final de la ronda 2

| Verificación | Resultado |
|---|---|
| `bats github-app/tests` | `1..80` ok (token 34 + instalar 25 + pasos 8 + piloto 13) |
| `bats publicar-ramas/tests` | `1..55` ok |
| `shellcheck -x` de los 3 ejecutables, la lib y los stubs | sin salida |
| `git grep` de marcador PEM en `github-app/` y `docs/github-app/` | sin coincidencias |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO (29 archivos analizados) |
| `universal-pattern-detector --with-semgrep .` | 0 hallazgos, **0 archivos analizados**: es un repo bash y ese detector no analiza shell. No es una aprobación: no dice nada (ver memoria `pattern-detector-no-analiza-shell`) |

Tarea 3 revalidada en esta ronda: `1..7` ok, los YAML de `docs/github-app/piloto-muni-graneros/` siguen
calzando con el worktree, la rama `feature/ci-github-app-token` de seguridad-graneros sigue **local** (commit
`28aaa6bd`, sin push) y `~/Dev/personal/hefesto-cotizador` no se tocó.

## Desviación que sigue en pie (del plan, no de esta ronda)

`github-app/tests/instalar.bats`, test 15 («--solo de un repo sin COMPOSER_GH_TOKEN sale 1 sin escribir»): el
plan lo escribe con `run` a secas y comprueba `$stderr`. En bats, sin `--separate-stderr` la salida de error
va a `$output` y `$stderr` queda **sin definir** (bats-core lo hace `unset`), así que ese test no podía pasar
tal como estaba: no es un defecto de la implementación sino de la invocación. Se cambió **solo** la invocación
a `run --separate-stderr` (con un comentario que lo explica); el mensaje, el código de salida y el comportamiento
esperado son los del plan.

## Seguridad: el vector que queda abierto (decisión del plan, no descuido)

- En **seguridad-graneros** las PR **del mismo repo** siguen corriendo el CI con credenciales, como antes: el
  cambio no amplía lo que ya recibía el PAT. Lo que cambia es que ahora, además del PAT, ese job puede leer
  `COMPOSER_APP_PRIVATE_KEY` (la clave de la App), que es una credencial de larga duración. Está declarado en
  `docs/github-app/PASOS-CESAR.md` → «Riesgos y decisiones», junto con la rotación como salida.
- En **hefesto-cotizador** las PR no reciben ningún token: el paso de la App lleva
  `github.event_name != 'pull_request' && …` y los pasos «(PR sin secretos)» quedan idénticos.
- El token de Composer nunca se imprime, nunca va en argv (la credencial viaja a `curl` por `-K -` y a
  `gh secret set` por stdin), no queda en `~/.composer/auth.json` (se arma `COMPOSER_AUTH` con `jq` leyendo la
  variable de entorno, dentro del paso) y dura una hora. Con la ronda 2, además, el token **se valida antes de
  escribirse o usarse** y la credencial que viaja a `curl` no puede contener caracteres que alteren la
  configuración.
- **Aviso del escáner de seguridad (revisado y aceptado):** cargar la clave de la App como secreto
  `actions`/`dependabot` de cada repo es exactamente lo que el hook marca, y es una decisión de diseño del
  plan sellado, no un descuido: la clave de la App es lo que permite emitir tokens de una hora con
  `contents: read` y alcance a los repos de paquetes. Lo que el plan deja fuera de alcance son las dos
  salidas reales (un *broker* central que guarde la clave y entregue tokens por HTTP, o un **environment** de
  GitHub con revisores obligatorios para los jobs que usan la App). Ambas están nombradas en
  `docs/github-app/PASOS-CESAR.md` → «Riesgos y decisiones», para que la decisión sea de César y no del
  implementador.
