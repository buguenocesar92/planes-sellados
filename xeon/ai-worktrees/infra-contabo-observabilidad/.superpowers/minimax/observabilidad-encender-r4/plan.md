# Plan: encender la vigilancia que ya existe y sacarla de Contabo (`observabilidad-encender`)

> **r4 (4-dic):** mismo plan que `observabilidad-encender-r3` más tres tareas nuevas (9, 10 y 11) que arreglan lo que
> rompió el CI del PR. r4 **reconstruye la evidencia desde cero** en el slug `observabilidad-encender-r4` (Tareas 1–8
> como en r3, sobre el HEAD nuevo) y agrega 3 commits, uno por tarea nueva.
> - **Rama y HEAD:** `feature/observabilidad-encender`, **HEAD esperado `f0674a6`** (merge de
>   `origin/feature/hefesto-desplegar` en `9325496`, hecho por el coordinador antes de r4; primer padre `9325496`,
>   segundo `0efadf9`). PR **Hefesto-spa/infra-contabo#84**, base `feature/hefesto-desplegar`. La rama trae además los
>   planes hermanos `recuperacion-llaves` (`1c260e7`, `347ac50`) y `vigia-externo` (`9f5195d`, `4857c7f`, `6f2f4a3`); el
>   cuerpo del PR dice que la revisión cubre los tres. Al cerrar: `git rev-list --count f0674a6..HEAD` = 3 y `git diff --name-only f0674a6 HEAD` = los 6 archivos de las
>   Tareas 9–11.
> - **Sellado antes de construir; base de la revisión = la de r3: `65f0bbe44b0012ffdaa4134deba36e7ff441ad5c`.** El
>   arquitecto sella con `ARQ_CRITICA_PLAN=0` y deja `base.txt` en `65f0bbe` (a mano tras `sellar`:
>   `git rev-parse 65f0bbe > "$STATE/base.txt"`). El constructor no toca `base.txt`.
> - **Por qué r4 — CI run 47285789221 sobre `f0674a6`** (los tres fallos se reproducen en local con `bats -f` y
>   `yamllint -s .`; comprobado 4-dic):
>   1. `tests/hefesto-islas.bats:182` (test 737, «migración: islas_lista después …», `:157`): `AssertionError
>      ['islas_firma_saltar', 'monitoreo_activo', 'monitoreo_digest_verificado', 'monitoreo_latido_activo']`. `5abde96`
>      (Tarea 4) agregó `group_vars/contabo/vars.yml:143-145` (`monitoreo_activo`, `monitoreo_latido_activo`,
>      `monitoreo_digest_verificado`, los tres `false`) y el conjunto cerrado `nuevas` de `:177` solo admite
>      `islas_firma_saltar`. → **Tarea 9**.
>   2. `tests/multi-servidor.bats:162` (test 1310, «sin SERVIDOR, vmi3479100 resuelve …», `:57`): `sobran
>      ['monitoreo_activo', 'monitoreo_digest_verificado', 'monitoreo_latido_activo']`; el dict `nuevas` (`:78-122`) no
>      los fija. → **Tarea 9** (mismo commit que el punto 1: es la misma causa).
>   3. `tests/hefesto-islas.bats:201` (test 738, «barrido: …», `:186`): `sin clasificar: deriva-solo-aviso.bats`.
>      `tests/deriva-solo-aviso.bats:29` (de `3b2800f`, Tarea 5) nombra `group_vars/contabo/vars.yml` solo para
>      comprobar una ausencia (`! grep -q 'tenants_host_deriva_solo_aviso_activo' …`), y el barrido (`:199-203`) exige
>      que todo archivo nuevo que nombre esa ruta esté en la lista cerrada `mixtos` y lea `islas_lista` por
>      `vars_contabo`. El CI solo muestra el primero: simulado el bucle en local, detrás viene `tests/monitoreo-listo.bats:66`
>      (de `5abde96`, Tarea 4), con la misma causa. → **Tarea 10** (los dos archivos, un commit).
>   4. yamllint `line-length` en `docs/plantillas/dedicado/vars.yml:5` (133 > 120, de `347ac50`) y
>      `recuperacion/llaves.ejemplo.yaml:3` (125 > 120, de `1c260e7`), ambos de `recuperacion-llaves`. → **Tarea 11**.
> - **Rojos de las Tareas 1–8:** como en r3, desde el **padre del commit de cada tarea**, nunca la base; los anexos que
>   digan «rojo con los archivos de la base» quedan reemplazados por el procedimiento de cada tarea. El merge `f0674a6`
>   cambió `README.md` (lo restauran a HEAD los mismos `git checkout HEAD --` de cada rojo) y no toca ningún otro archivo
>   de implementación de las Tareas 1–8 (`git diff --stat 9325496 f0674a6`, 4-dic). Las Tareas 1–8 corren **antes** de
>   los commits de las Tareas 9–11.
> - **Rojos de las Tareas 9–11:** reales, en el estado de antes del cambio (el mismo comando que el verde). Si un rojo
>   de una tarea nueva **pasa**, `verificar.sh --rojo` sale 1 y el guion PARA (el diagnóstico estaría mal; no hay rojo
>   «no probatorio» en tareas nuevas). La Tarea 10 trae además un rojo por mutación que prueba que el test cambiado sigue
>   detectando lo que vigila.
> - **Paso 0 del carril (regla de dev-8e), antes de cualquier otra cosa:**
>   `make hooks && test "$(git config --get core.hooksPath)" = .githooks`. Si falla, `bloqueo.md` y PARA. El hook
>   `.githooks/pre-commit` es `gitleaks protect --staged` (`.githooks/pre-commit:13`; `Makefile:61-62` fija
>   `core.hooksPath`); corre en los tres commits de r4.
> - **Lanzamiento (arquitecto):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-observabilidad observabilidad-encender-r4`
>   (opción B: Codex en sandbox escribe, el script verifica y commitea; nunca MiniMax). En r4 el guion no tiene bloques
>   de código: los cambios de las Tareas 9–11 son reemplazos exactos de texto que hace un bloque shell con `python3`
>   (cada cadena vieja debe aparecer exactamente una vez; si no, sale 1 y PARA). El script corre la sección «Guion del
>   ejecutor (opción B)» en orden.
>   *Nota opción B:* las instrucciones al constructor sobre el timeout de la herramienta Bash (`BASH_MAX_TIMEOUT_MS`,
>   pedir 3600000 ms por comando), repetir esperas o cuentas cortadas y escribir `bloqueo.md` las cumple el guion y
>   `construir-b.py` (sin tope de tiempo; exporta `BASH_DEFAULT_TIMEOUT_MS=3600000` y `BASH_MAX_TIMEOUT_MS=3600000`; un bloque que falla escribe
>   `bloqueo.md` y PARA). Las reglas de abajo siguen vigentes; las diferencias están al inicio del guion.
> - **Docker no permitido** (no hay `## Docker permitido`): ningún comando de este plan usa Docker; de los cuatro archivos
>   de bats de las Tareas 9 y 10, dos solo nombran «docker» en listas de texto y dos no lo nombran (comprobado con `grep`, 4-dic).
> - **Mandan los tests commiteados en HEAD** (Tareas 1–8). Los bloques de tests de este plan son referencia; si difieren de HEAD,
>   gana HEAD. Las Tareas 9 y 10 cambian tests a propósito, con el texto exacto de su sección. Fuera de los cambios exactos de las Tareas 9–11, nunca cambies código, vars ni tests para que calcen con el texto
>   del plan.
> - Los comandos de las Tareas 5 y 7 excluyen en local el test de `tests/tenants-host.bats:127` «sudoers: solo los
>   scripts fijos…; visudo lo acepta» con `--negative-filter "^sudoers: solo los scripts fijos"` (idéntico en rojo y
>   verde; verificado: `bats --count tests/tenants-host.bats` da 82 sin el filtro y 81 con él), porque el `visudo` del
>   Xeon es `visudo-rs` y no entiende `log_input` (falla igual en la base; ver reporte.md de r2). Su evidencia queda
>   pendiente del CI del PR (ver «Fuera de alcance»).
> - PATH fijo en todos los comandos: `env PATH=$HOME/.local/bin:/usr/bin:$PATH` (el ansible de pipx primero:
>   `ansible-playbook` → `~/.local/bin`, ansible-core 2.21.6; el CI fija 2.21.5 en `.github/workflows/ci.yml:20`;
>   `bats` → `/usr/bin/bats` 1.13.0, `yamllint` → `~/.local/bin`, `shellcheck` → `/usr/bin`). Anota una vez, al inicio,
>   en reporte.md la versión de ansible (`ansible-playbook --version`, primera línea): vale para todos los verdes del carril.
> - **Una verificación a la vez**, nunca en background ni en paralelo: la siguiente empieza cuando terminó la anterior
>   (`verificacion.txt` y el árbol son compartidos entre el rojo y el verde).
> - Procedimiento de cada tarea (los comandos literales están en la sección «Verificación» de cada una):
>   0. **antes de cada rojo**: `test -z "$(git status --short)"`; si falla, escribe `bloqueo.md` y PARA. Registra en
>      reporte.md `git show --name-status --format= <sha> -- . ':!tests/'` y exige que las rutas `M` coincidan con la
>      lista del `git checkout` y las `A` con la del `mv`, salvo las exclusiones a propósito: el instalador en T1 y T2
>      (no se restaura) y, en T8, el checkout no-op del instalador (el commit no toca nada fuera de `tests/`; su `mv` es
>      el fixture de `tests/fixtures`). Si no coinciden: `bloqueo.md` con la tarea y las rutas, no corras ni el rojo ni
>      el verde de **esa** tarea y sigue con la siguiente; al final informa en reporte.md que esa tarea queda sin verde
>      (la regla 4 de la compuerta la rechazará). Comprobado con git (3-dic): las listas de este plan coinciden con los
>      7 commits.
>   1. **rojo**: `git checkout <commit>^ -- <archivos de implementación que existían en el padre>` y, para los
>      archivos **nuevos** de ese commit, `mv <archivo> <archivo>.fuera` (dentro del árbol; nunca rutas de `/tmp`). Los
>      tests quedan en HEAD. Checkout, `mv` y `test -n "$(git status --short)"` van encadenados con `&&` en una línea:
>      si falla, restaura (paso 3), escribe `bloqueo.md` y PARA, sin correr el rojo;
>   2. antes del rojo, registra en reporte.md la salida de `git show --format= <commit> -- tests/ | grep -E '^\+@test'`
>      (tests agregados) y `git show --stat --format= <commit> -- tests/` (archivos de test modificados). Corre el comando
>      literal de la tarea con `--rojo`: debe salir distinto de 0. Copia a reporte.md las líneas `not ok` del rojo. Un
>      `not ok` es probatorio solo en dos casos. (a) Extrae los nombres con
>      `git show --format= <sha> -- tests/ | grep -E '^\+@test' | sed -E 's/^\+@test "(.*)" \{$/\1/'`; un
>      `not ok N <texto>` es probatorio si `<texto>` es idéntico a uno de esos nombres. (b) En T3, además, la misma
>      extracción sobre `git show --format= 200be3d -- tests/respaldos.bats tests/respaldos-rol.bats | grep -E '^[+-]@test' | sed -E 's/^[+-]@test "(.*)" \{$/\1/'`
>      (hoy no da ningún nombre: 200be3d solo cambió cuerpos de test en esos dos archivos, no sus líneas `@test`).
>      Comprobado con git (3-dic): las 54 líneas `+@test` de los 7 commits terminan en `" {` y calzan con ese `sed`.
>      Ningún otro caso cuenta. Al menos
>      uno debe serlo (cada «Verificación» nombra un ejemplo). Si no lo
>      hay, anótalo como **rojo no probatorio**: ejecuta igual el paso 3 y el verde, deja el rojo registrado tal cual y
>      anota en reporte.md sus `not ok` y que ninguno cumplía (a) ni (b). Nunca repitas el rojo con otro comando ni
>      cambies archivos para forzarlo; la aprobación de esa tarea la decide la revisión;
>   3. **restaura**: `git checkout HEAD -- <esos mismos archivos>` y `mv <archivo>.fuera <archivo>`; comprueba
>      `test -z "$(git status --short)"` (debe salir 0) y recién entonces corre el verde con el mismo comando literal.
>   Si un rojo no termina (corte, cuelgue o fallo de `verificar.sh` o `carga-segura`), ejecuta el paso 3 **antes de
>   cualquier otra cosa** y anótalo en reporte.md. Nunca commitees el estado de rojo.
>   **Salidas de `verificar.sh`** (`verificar.sh:25-27`, `:143`, `:153`, `:181-184`): con `--rojo` sale 0 si el comando
>   falló y 1 si pasó. Si `verificar.sh --rojo` sale con 1 y la última línea de verificacion.txt es
>   `### VERIFICAR fin … exit=0`, es un **rojo no probatorio**, no un fallo: restaura (paso 3), corre el verde y sigue.
>   Solo cuentan como fallo de `verificar.sh` las salidas 64 (slug, tarea o comando inválidos), 65 (verificacion.txt
>   con un bloque `inicio` sin su `fin`: la verificación anterior se cortó; el propio script escribe `bloqueo.md`) y 75
>   (otra verificación del mismo slug en curso), o un bloque `inicio` sin su `fin`.
>   **Un verde que sale distinto de 0:** la compuerta rechaza la entrega sin revisión (`comprobar-entrega.sh:143-167`,
>   reglas 3 y 4: «Verificación en rojo» y «Tarea N sin verificación en verde»). No toques código, vars ni tests: copia
>   sus `not ok` a reporte.md, escribe `bloqueo.md` con la tarea y el test, sigue con las tareas independientes y no lo
>   repitas con otra cadena.
>   **Espera de `carga-segura` fuera del bloque:** `~/bin/carga-segura` espera sin tope (`until tranquilo; do … sleep 60;
>   done`, `carga-segura:182-185`; `UNA_VEZ=0` fijo en `:29`). Antes de cada `verificar.sh` de tarea, rojo y verde, corre
>   `~/bin/carga-segura observabilidad-encender-r4-espera -- true` (está escrito en cada «Verificación»): la fila se
>   espera sin abrir evidencia. Cada llamada corre en un scope `cz-<nombre>-<pid>` (`carga-segura:119`). Si tras un
>   corte queda un scope del carril en `systemctl --user list-units --type=scope 'cz-observabilidad-encender-r4-*'`,
>   anótalo en reporte.md y no corras la verificación siguiente hasta que ese scope termine (es del propio carril: no
>   choca con el límite (a)). Si el timeout corta la llamada de espera (`…-espera -- true`), no se abrió evidencia ni se
>   tocó el árbol: anótalo en reporte.md y repite la llamada. No es un bloqueo.
>   Cada llamada a `verificar.sh` va en primer plano con el timeout de la herramienta Bash en 3600000 ms (los lanzadores del
>   arquitecto exportan `BASH_MAX_TIMEOUT_MS=3600000`; si el constructor es Codex, además pide en cada comando un
>   timeout de al menos 3600000 ms). Antes de la primera verificación corre `test "${BASH_MAX_TIMEOUT_MS:-0}" -ge 3600000`;
>   si falla, escribe `bloqueo.md` («el harness no admite timeout de 60 min») y PARA, sin correr ningún rojo. Si un rojo queda cortado: (1) paso 3 de restauración; (2)
>   `test -z "$(git status --short)"`; (3) recién entonces la regla del bloque VERIFICAR sin fin (`bloqueo.md` y PARA).
>   La restauración del árbol manda sobre el PARA.
> - **Instalador viejo (incidente de la ronda 1):** antes de cualquier rojo que restaure `scripts/chequeo-externo-instalar.sh` desde una
>   revisión vieja, corre `git show <rev>:scripts/chequeo-externo-instalar.sh | grep -c '`'` y exige `0`. Si no es 0, escribe
>   `bloqueo.md` y PARA. Comprobado con git (3-dic): `65f0bbe`, `2c0f8b4^`, `2c0f8b4`, `4d3b150^`, `4d3b150`,
>   `9325496^` y HEAD dan 0; ninguna revisión que use este plan dispara la regla. Aun así, las Tareas 1 y 2 ya no restauran el
>   instalador (sus rojos los dan `scripts/chequeo-externo.sh` del padre y, en la Tarea 1, el `chequeo-externo.objetivos`
>   apartado). Solo la Tarea 8 lo toca (`9325496^`), con la comprobación delante, y es un no-op: `9325496` no lo cambia.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe
>   `.superpowers/minimax/observabilidad-encender-r4/bloqueo.md` con la línea y PARA.
> - `bloqueo.md` **nunca se commitea**: `.superpowers` está en `.gitignore` y `tests/gitignore.bats` fallaría. Se deja
>   sin commitear y se informa en reporte.md. Esto manda sobre cualquier `git add -f` de los anexos o de una crítica.
> - En r4 no se repite ningún commit de las Tareas 1–8: las líneas de commit antiguas están marcadas «ya hecho en <sha>; en r4
>   NO se repite». Las Tareas 9, 10 y 11 hacen un commit cada una (lo hace el guion). Si una corrección de revisión exige commit, la forma literal es
>   `git -c core.fsmonitor=false commit --only -m "<mensaje en español>" -- <rutas>` (`-m` siempre antes de `--`; regla de Brain: siempre con `-c core.fsmonitor=false` y nunca con
>   `-c core.hooksPath=/dev/null`).


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo `infra-contabo` (Hefesto; en r4 el PR es Hefesto-spa/infra-contabo#84, base `feature/hefesto-desplegar`, HEAD `f0674a6`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-observabilidad`, rama `feature/observabilidad-encender`, base **local**
`feature/respaldos-encender` @ `3287e19` (no existe en origin; trae `hefesto-restauracion` y el plan de
`respaldos-encender`, del que depende el plan hermano `restauracion-app-viva`). Este plan **no** depende de código de
`respaldos-encender`: si ese carril se reescribe, este se rebasa sin conflicto salvo el bloque final de
`group_vars/contabo/vars.yml` (Tarea 4, se agrega al final a propósito).

Fuente: `~/Dev/reports/personal/pu-observabilidad-propuesta-20261201.md` §1, B3, B4, B5 y B9 (parte infra-contabo).
Solo commits locales con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>` (en r4, uno por cada Tarea 9, 10 y 11, y correcciones de revisión). Nada de push, PR, CI, `make apply`, `make check`, sops,
`.env` ni conexión a Contabo. **Encender en producción = César** (compuerta `make monitoreo-listo` y runbook).

## Qué cubren otros carriles (no se duplica)

- `respaldos-encender` (`~/ai-worktrees/infra-contabo-respaldos-encender`): restic a R2 encendido, `pg_dump` de
  Coolify/Supabase, conteos exactos por tabla, Bucket Lock, `respaldos_restaurar_activo: true` (la restauración de
  prueba **semanal en el nodo**, `hefesto-restauracion.timer`) y la compuerta `make respaldos-listo`.
- `ic08-alertas-salen` (`~/ai-worktrees/infra-contabo-ic08-alertas`, rama `bugfix/ic08-alertas-salen`): catálogo
  cerrado de alertas y piso de críticas por Resend, compuerta `make alertas-listo`. Deja **fuera de alcance**, y por eso
  entra aquí: «un receptor de latidos fuera de Contabo» y «encender Uptime Kuma o su latido».
- `islas-aislamiento-vivo`: sondas negativas por isla con timer apagado. Nada de eso se toca aquí.
- La restauración **fuera del nodo** que carga la base y levanta la app: plan hermano `restauracion-app-viva`.
- Copia de claves fuera de Contabo y procedimiento de pérdida total: plan hermano `recuperacion-llaves`.
- Sondeo principal y página de estado pública en un VPS de otro proveedor (O3): plan hermano `vigia-externo`.

## Diagnóstico

Verificado en el worktree (`3287e19`):

- `scripts/chequeo-externo.sh:7-8` y `:26-27` vigilan `https://app.kraftdo.cl/` (200) y `https://nfc-api.kraftdo.cl/up`
  (404), y `:139-142` solo chequea esos dos. KraftDo NFC salió de Contabo el 2026-10-10: `roles/borde/defaults/main.yml:67`
  `borde_zonas_prohibidas: [kraftdo.cl]` y `README.md:571-575` («Desfasado desde la salida de KraftDo NFC… el chequeo
  avisa una caída que no es tal»). No vigila ninguna isla de Hefesto: `islas/portal.yml:11` `hefesto-studio.cl`,
  `islas/calify.yml:17` `api-calify.hefesto-studio.cl` (entrada túnel), `islas/control.yml:17` `hooks.hefesto-studio.cl`.
- `tests/documentacion-desfasada.bats:27-38` **fija** los valores viejos («el script no cambió sus valores por
  omisión»). Este plan los reemplaza por pedido de César (sesión 2026-12-01: «cámbialos por los de Hefesto»).
- Apariciones de «kraftdo» (sin distinguir mayúsculas) en el chequeo externo: `scripts/chequeo-externo.sh:7,8,26,27`,
  `scripts/chequeo-externo-instalar.sh:36` (Description «KraftDo»), `tests/chequeo-externo.bats:100,130`,
  `tests/stubs/chequeo-curl:5,31,32`, `tests/documentacion-desfasada.bats:29,36,37`, `README.md:557,567,571`,
  `docs/runbook-v6-doctor-gw.md:62`. En todo el repo hay 425 líneas en 64 archivos; las que **no** son del chequeo son
  historia o identificadores vivos que este plan no toca (ver «Fuera de alcance»): 174 en `docs/docker-bench-*.txt`
  (capturas), `docs/borde-hefesto.md` (30), `README.md` (26), planes y specs viejos, el bucket `kraftdo-respaldos` en
  fixtures (`tests/respaldos-rol.bats`, `tests/respaldos.bats`), `respaldo-kraftdo.timer` que absorbe el rol respaldos
  (`roles/respaldos/defaults/main.yml:66,83`, `tasks/main.yml:326,335`), la zona vetada del borde
  (`roles/borde/defaults/main.yml:67`, `roles/islas/tasks/tablero-validar.yml:39`) y `roles/integridad/defaults/main.yml:58`.
- El chequeo corre cada 5 min (`scripts/chequeo-externo-instalar.sh:55`) sin prioridad baja y sin nadie que vigile al
  vigilante: si el Xeon muere, nadie avisa (`README.md:592-594`, «Límites»).
- `roles/monitoreo/defaults/main.yml:4` `monitoreo_activo: false` y `:36` `monitoreo_latido_activo: false`; `:9-11` el
  digest de Kuma está **NO VERIFICADO**. `group_vars/contabo/vars.yml` no menciona `monitoreo_*`. El latido
  (`roles/monitoreo/files/monitoreo-latido`) empuja al Kuma del **mismo** servidor (`:15`); `chequeo-externo.sh:110-137`
  ya sabe leer el status page de ese Kuma por la VPN (`CHEQUEO_KUMA_ARCHIVO`): es el receptor externo que falta, en
  modo *pull* (el Xeon pregunta; Contabo nunca abre conexión hacia el Xeon).
- No hay página de estado fuera de Contabo (propuesta B3): el Kuma de `roles/monitoreo` cae con el VPS.
- Guarda de deriva: `roles/tenants_host/tasks/main.yml:5-6` encierra **todo** el rol, incluida la guarda
  (`:422-443` conf y unidades, `:469-475` habilitar), en `when: tenants_host_activo`, y `roles/tenants_host/defaults/main.yml:5`
  `tenants_host_activo: false`: en Contabo la guarda no corre. `:172` `tenants_host_deriva_detener: true` y
  `roles/tenants_host/files/hefesto-deriva:41-43`: sin `deriva.conf` o con `DETENER` raro **detiene** (lo seguro para
  tenants, peligroso para los ~50 MVP de Coolify sin `cl.hefesto.client_id`, que serían `sin_client_id`).

## Límites del constructor

Regla fija tras un incidente (coordinador, 2026-12-01). Incumplir cualquiera de estos puntos invalida la tarea:

- **(a) Nada de mirar contenedores ni procesos ajenos.** Prohibido `docker inspect`, `docker exec`, `docker logs`,
  `docker ps` sobre contenedores que no sean del carril, `podman`/`nerdctl` equivalentes, `ps`/`top`/`/proc/<pid>` de
  procesos ajenos y `systemctl status`/`journalctl` de unidades ajenas. Los **únicos** contenedores permitidos son los
  efímeros que crea este carril: nombre propio con el prefijo ``obs-`` del plan, claves solo por `--env-file`
  de un archivo 0600 creado por el propio test en `$BATS_TEST_TMPDIR`, puertos publicados solo en `127.0.0.1` (nunca
  `0.0.0.0` ni `::`), y borrados en `teardown`/`trap EXIT`.
- **(b) Nada de leer entorno ni credenciales de otros.** Prohibido leer `.env`, `*.env`, `secretos.sops.yaml`
  descifrado, `~/.config/**` ajeno, `~/.ssh`, `~/.aws`, tokens de `gh`, `/proc/*/environ` y variables de entorno que
  no haya puesto el propio test. Los tests usan solo valores de prueba inventados.
- **(c) `verificacion.txt` no se edita a mano.** Solo lo escribe `verificar.sh`. Tampoco se tocan `base.txt`, el plan
  ni `~/.claude/skills/**`.
- **Motor de pruebas fijo:** `bats` de `/usr/bin/bats` (bats-core ≥ 1.5, con `bats_require_minimum_version 1.5.0`),
  siempre como `env PATH=$HOME/.local/bin:/usr/bin:$PATH bats <archivos>`; Python solo como `python3 -I` (con `yaml` y `json` de la
  biblioteca del sistema); `shellcheck` y `yamllint -s` para el lint. Nada de instalar paquetes, `pip`, `npm` ni otra
  versión de bats.
- **Procesos y heredocs:** PROHIBIDO pkill, killall y kill por patrón; heredocs con texto que no debe expandirse van
  con <<'EOF'.
- **Salida por bloqueo:** si una tarea exige algo de esta lista (o de «Reglas para el constructor») para avanzar, no lo
  hagas: escribe `.superpowers/minimax/observabilidad-encender-r4/bloqueo.md` con la tarea, el comando que haría falta, por qué lo exige y
  qué probaste; **no lo commitees** (`.superpowers` está ignorado; se informa en reporte.md) y sigue con
  las tareas independientes. No inventes un rodeo.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son scripts de shell que leen una lista declarativa (`chequeo-externo.objetivos`) y un
`include_tasks` con dos condiciones. Un Strategy por tipo de chequeo o un Observer para los canales agregaría
indirección en bash para tres funciones (`http`, `tls`, `kuma`) y dos canales que ya existen.

## Decisiones

0. **Decisiones de César (2026-12-01)**: O1–O9 tal como vienen en la propuesta (§3); volcados de base cada 6 h; la
   restauración a un punto en el tiempo no se menciona en ningún texto; Cloudflare se declara punto único de falla.
   Siguen siendo de César el Bucket Lock, sops y los runners de las islas. Cobertura de cada O:
   O1, O2, O5, O6, O8 → Tarea 6 (documento y plantillas); O3 → plan hermano `vigia-externo` (VPS mínimo de otro
   proveedor con Kuma y página pública); O4 → Tarea 6 documenta, la activación (cuenta, Object Lock) es de César, y el
   rol ya trae Hetzner plantillado; O7 → Tarea 2 (prioridad `urgent` solo para plataforma caída) y Tarea 6; O9 →
   Tarea 3 (volcados cada 6 h) y Tarea 6 (sin otra capacidad de recuperación); Cloudflare → Tarea 6.
1. **Dónde vive el sondeo: dos vistas fuera de Contabo.** La principal y la página pública, en un VPS mínimo de otro
   proveedor con Kuma (O3, plan `vigia-externo`). El Xeon queda como **segunda vista** (systemd `--user`, sin sudo,
   rootless), porque cuesta cero, ya corre 24/7, `chequeo-externo` ya está escrito para él y el modo *pull* por la VPN
   no abre nada hacia el Xeon (que también corre trabajo municipal: ningún dato ni credencial de Hefesto entra a
   procesos de Graneros; el chequeo solo guarda estados `up/down`). Prioridad: un curl por objetivo por minuto, con
   `Nice=19`, `CPUWeight=1`, `IOWeight=1` y `MemoryMax=256M`: no compite con el CI (seguridad → muni → Hefesto).
   Vigilante del vigilante: Healthchecks.io (plan gratis; la URL en un archivo 0600 fuera del repo, nunca en argv).
2. **Objetivos declarativos**: `scripts/chequeo-externo.objetivos` (versionado, sin secretos) reemplaza las variables
   `CHEQUEO_APP_URL`/`CHEQUEO_NFC_*`. Un test obliga a que cada isla con `dominio` en `islas/*.yml` tenga objetivo, y
   el script **rechaza** cualquier objetivo con «kraftdo» (sin distinguir mayúsculas).
3. **Kuma en Contabo queda APAGADO en el repo (crítica H1) y lo enciende César en dos pasos**: `group_vars/contabo/vars.yml`
   deja `monitoreo_activo`, `monitoreo_latido_activo` y `monitoreo_digest_verificado` en `false` (Tarea 4), y
   `roles/monitoreo/tasks/validar.yml` rechaza `monitoreo_activo` sin `monitoreo_digest_verificado` en cualquier
   servidor. Paso 1 (César): verificar el digest, ponerlo y `monitoreo_activo` en `true`, apply y, lo primero, crear la
   cuenta de administrador de Kuma (runbook del README). Paso 2: el latido (necesita la push URL que solo existe con
   Kuma corriendo). `make monitoreo-listo` dice qué falta.
4. **Guarda de deriva solo-aviso, independiente del host de tenants** (`tenants_host_deriva_solo_aviso_activo`,
   apagado por omisión): instala solo `hefesto-deriva` con `DETENER=0` forzado. Encenderla en Contabo (y registrar
   antes los MVP como servicios para no recibir ~50 `sin_client_id`) es de César.

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Solo en este
  worktree. Si `git` o `grep` fallan por PATH: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- (r4: las Tareas 1–8 ya están commiteadas y las 9–11 las hace el guion con su texto exacto; manda el procedimiento de la cabecera y de cada «Verificación». Lo que sigue
  aplica solo si una ronda de revisión pide explícitamente una corrección; nunca por iniciativa propia ni para que un
  verde pase.) TDD por tarea: crea el test, corre el rojo con `verificar.sh … <N> --rojo '<cmd>'` (el **mismo** comando literal que
  el verde), implementa, corre el verde, commitea con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Mensajes en español, sin
  atribución a IA ni `Co-Authored-By`. Nunca `git add -A`, `reset`, push.
- El constructor NO corre dentro de `carga-segura`: cada comando de test va envuelto,
  `verificar.sh <slug> <N> '~/bin/carga-segura <nombre> -- …'`, tal como están los comandos literales de este plan. Nunca
  envuelvas a `verificar.sh` entero ni a ti mismo, y no subas `CARGA_MAX_*` (ni por entorno ni en archivos). Los bats van con `env PATH=$HOME/.local/bin:/usr/bin:$PATH` (ansible de pipx primero; ver cabecera r4).
- **Stubs**: todo stub nuevo o reescrito guarda cada llamada en un archivo propio de `STUB_ARGV_DIR` con
  `printf '%s\0' "$@"` (NUL como separador; sin argumentos, archivo vacío) y nunca reconstruye argv desde `$*`. Los
  tests leen ese argv con Python (`split('\0')`). `STUB_LOG` con `$*` queda solo para lectura humana.
- Ningún test llama a curl, openssl, systemctl, docker ni ansible contra un host real; `ansible-playbook` solo en local
  (`renderizar` de `tests/ayudante.bash`). Ningún test instala nada fuera de `$BATS_TEST_TMPDIR`.
- No toques `group_vars/*/secretos.sops.yaml`, `.env`, `~/.claude/skills/**` ni este plan. En r4
  no se edita `group_vars/contabo/vars.yml` (su bloque final ya está en `5abde96`; solo lo toca el checkout temporal
  del rojo de la Tarea 4 y la mutación del rojo de la Tarea 10, que se restauran enseguida).
- Si un comando de verificación no se puede ejecutar por el entorno (no por el código), regístralo igual con
  `verificar.sh` y explica la causa en reporte.md (en r4 solo hay los commits de las Tareas 9, 10 y 11).

## Tarea 1: objetivos de Hefesto en el chequeo externo y veto de «kraftdo»

Archivos: `scripts/chequeo-externo.sh`, `scripts/chequeo-externo.objetivos` (nuevo), `scripts/chequeo-externo-instalar.sh`,
`tests/stubs/chequeo-curl` (reescrito), `tests/chequeo-externo.bats` (reescrito), `tests/documentacion-desfasada.bats`
(los dos tests del chequeo), `README.md` (sección «Chequeo externo desde el Xeon»), `docs/runbook-v6-doctor-gw.md` §5.

### Implementación (histórico de r1, ya en HEAD en `2c0f8b4`; en r4 no se ejecuta ni se reescribe nada)

**`scripts/chequeo-externo.objetivos`** (exacto):

```
# Objetivos del chequeo externo de Hefesto (scripts/chequeo-externo.sh). Una línea por objetivo, campos separados por
# espacios: <nombre> <url https> <código HTTP esperado> <componente> [palabra que debe estar en el cuerpo]
# componente: sitio | ingreso | islas | central. La página de estado pública agrega por componente y NUNCA muestra el
# nombre (revelaría la cartera de clientes). Solo comentarios de línea completa.
# Códigos NO VERIFICADOS en vivo: la primera corrida en el Xeon los confirma (README, «Chequeo externo desde el Xeon»).
portal https://hefesto-studio.cl/up 200 sitio
calify https://api-calify.hefesto-studio.cl/up 200 islas
control https://hooks.hefesto-studio.cl/ 404 islas
# central https://central.hefesto-studio.cl/up 200 central   (cuando exista Central)
```

**`scripts/chequeo-externo.sh`**:

1. Se borran `APP_URL`, `NFC_URL`, `NFC_CODIGO` y sus validaciones. Nueva variable
   `OBJETIVOS="${CHEQUEO_OBJETIVOS:-${XDG_CONFIG_HOME:-$HOME/.config}/chequeo-externo/objetivos}"`.
2. `cargar_objetivos` corre **antes** de cualquier chequeo y de `mkdir`. Sale con 2 y un mensaje a stderr
   (`chequeo-externo: objetivos <motivo>`) si: el archivo no se puede leer (`ilegibles`); una línea no vacía y no
   comentario no tiene 4 o 5 campos (`linea_invalida`); `nombre` no calza `^[a-z][a-z0-9_]{1,30}$`, es `kuma` o se
   repite (`nombre_invalido`); la URL no calza la regex actual `^https://[A-Za-z0-9.-]+(:[0-9]+)?(/[A-Za-z0-9._~/-]*)?$`
   (`url_invalida`); el código no calza `^[1-5][0-9]{2}$` (`codigo_invalido`); el componente no es
   `sitio|ingreso|islas|central` (`componente_invalido`); la palabra no calza `^[A-Za-z0-9._-]{1,40}$`
   (`palabra_invalida`); la línea contiene `kraftdo` sin distinguir mayúsculas (`vetado_kraftdo`, se revisa primero);
   no queda ningún objetivo (`vacios`). Los objetivos quedan en arreglos paralelos `O_NOMBRE O_URL O_CODIGO O_PALABRA`.
3. `http <nombre> <url> <código> [palabra]`: sin palabra, igual que hoy (`-o /dev/null`). Con palabra, el cuerpo va a
   un temporal `mktemp "$ESTADO/.cuerpo.XXXXXX"` (borrado siempre), y si el código calza pero el cuerpo no contiene la
   palabra (`grep -qF -- "$palabra"`) es fallo con detalle `http=<código> palabra_ausente`.
4. El final queda: por cada objetivo `http "$nombre" "$url" "$codigo" "$palabra"` y `tls "tls_$nombre" "$url"`; después
   `[[ -z $KUMA_ARCHIVO ]] || kuma` y `exit 0`. La cabecera del script describe el archivo de objetivos (sin nombres de
   KraftDo).

**`scripts/chequeo-externo-instalar.sh`**: `Description=Chequeo externo de disponibilidad de Hefesto (segunda vía)`;
`instalar` también copia `scripts/chequeo-externo.objetivos` a `~/.config/chequeo-externo/objetivos` (0644, directorio
0700) y `comandos` dice que un cambio de objetivos se hace en el repo y se reinstala.

**`README.md`**, sección «Chequeo externo desde el Xeon»: «Qué mira» pasa a describir `chequeo-externo.objetivos`
(portal, calify, control; Central cuando exista; códigos NO VERIFICADOS hasta la primera corrida); se borra el punto
«Desfasado desde la salida de KraftDo NFC» y se agrega «Veto: un objetivo con `kraftdo` hace salir con 2». Ninguna
línea de la sección contiene «kraftdo». **`docs/runbook-v6-doctor-gw.md` §5**: el párrafo de `:62-65` pasa a «los
objetivos viven en `scripts/chequeo-externo.objetivos`; tras cambiarlos, `scripts/chequeo-externo-instalar.sh instalar`».

### Stub (`tests/stubs/chequeo-curl` de HEAD, tal cual; en r4 no se reescribe)

```bash
#!/usr/bin/env bash
# Stub de curl para tests/chequeo-externo.bats. Cada llamada deja su argv SEPARADO POR NUL
# en STUB_ARGV_DIR/<nnnnnn> (si está definido; sin argumentos, archivo vacío) y una línea "curl <args>" en STUB_LOG
# (solo lectura humana). Respuestas:
#   --config -                       vigilante: copia stdin a STUB_CURL_DIR/vigilante.<n>; rc STUB_VIGILANTE_RC
#   --config <ruta con "kuma">       imprime STUB_KUMA_CUERPO; rc STUB_KUMA_RC
#   --config <ruta con "notificar">  copia stdin a STUB_CURL_DIR/cuerpo.<n>; rc STUB_NOTIFICAR_RC
#   cualquier otra URL               busca la URL en STUB_HTTP_TABLA ("<url> <código> <rc> [cuerpo]", la última fila
#                                    gana); sin fila: 200, rc 0, cuerpo "ok". Con -o <archivo> escribe ahí el cuerpo.
set -u
if [[ -n ${STUB_ARGV_DIR:-} ]]; then
  mkdir -p "$STUB_ARGV_DIR"
  f="$STUB_ARGV_DIR/$(printf '%06d' $(($(find "$STUB_ARGV_DIR" -type f | wc -l) + 1)))"
  if (($# > 0)); then printf '%s\0' "$@" > "$f"; else : > "$f"; fi
fi
echo "curl $*" >> "${STUB_LOG:?}"
dir=${STUB_CURL_DIR:?}
mkdir -p "$dir"
cfg="" salida="" url="" anterior=""
for a in "$@"; do
  case $anterior in
  --config) cfg=$a ;;
  -o) salida=$a ;;
  esac
  [[ $a == https://* || $a == http://* ]] && url=$a
  anterior=$a
done
case $cfg in
-)
  n=$(($(find "$dir" -name 'vigilante.*' | wc -l) + 1))
  cat > "$dir/vigilante.$n"
  exit "${STUB_VIGILANTE_RC:-0}"
  ;;
*kuma*)
  rc=${STUB_KUMA_RC:-0}
  ((rc == 0)) && cat "${STUB_KUMA_CUERPO:?}"
  exit "$rc"
  ;;
*notificar*)
  n=$(($(find "$dir" -name 'cuerpo.*' | wc -l) + 1))
  cat > "$dir/cuerpo.$n"
  rc=${STUB_NOTIFICAR_RC:-0}
  ((rc != 0)) && exit "$rc"
  printf '200'
  exit 0
  ;;
esac
codigo=200 rc=0 cuerpo=ok
if [[ -n ${STUB_HTTP_TABLA:-} && -r ${STUB_HTTP_TABLA:-} ]]; then
  while read -r u c r b; do
    [[ $u == "$url" ]] && { codigo=$c; rc=$r; cuerpo=${b:-}; }
  done < "$STUB_HTTP_TABLA"
fi
if ((rc != 0)); then
  printf '000'
  exit "$rc"
fi
[[ -n $salida && $salida != /dev/null ]] && printf '%s\n' "$cuerpo" > "$salida"
printf '%s' "$codigo"
```

### Tests de aceptación (referencia de r1; manda `tests/chequeo-externo.bats` de HEAD, que además trae los tests de las Tareas 2 y 8; en r4 no se reemplaza)

```bash
#!/usr/bin/env bats
# Chequeo externo desde el Xeon (scripts/chequeo-externo.sh): objetivos de Hefesto declarados en
# scripts/chequeo-externo.objetivos, veto de «kraftdo», antirrebote, canales sin secretos en argv y latido de Kuma.
# curl, openssl y notify-send simulados; argv del stub de curl leído con separador NUL.
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
C="$RAIZ/scripts/chequeo-externo.sh"
I="$RAIZ/scripts/chequeo-externo-instalar.sh"
OBJ_REPO="$RAIZ/scripts/chequeo-externo.objetivos"
P="https://hefesto-studio.cl/up"
K="https://api-calify.hefesto-studio.cl/up"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export STUB_CURL_DIR="$BATS_TEST_TMPDIR/curl"
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  export STUB_HTTP_TABLA="$BATS_TEST_TMPDIR/tabla"
  export CURL_BIN="$S/chequeo-curl"
  export OPENSSL_BIN="$S/chequeo-openssl"
  export NOTIFY_SEND_BIN="$S/chequeo-notify-send"
  export CHEQUEO_ESTADO="$BATS_TEST_TMPDIR/estado"
  export CHEQUEO_LOG="$BATS_TEST_TMPDIR/chequeo.log"
  export CHEQUEO_NOTIFICAR_ARCHIVO="$BATS_TEST_TMPDIR/notificar.curl"
  export CHEQUEO_OBJETIVOS="$BATS_TEST_TMPDIR/objetivos"
  printf 'url = "https://ntfy.invalid/tema-secreto"\n' > "$CHEQUEO_NOTIFICAR_ARCHIVO"
  printf '# prueba\n%s\n%s\n' "portal $P 200 sitio" "calify $K 200 islas" > "$CHEQUEO_OBJETIVOS"
  : > "$STUB_LOG"
  : > "$STUB_HTTP_TABLA"
}

avisos() { grep -c '^notify-send ' "$STUB_LOG" || true; }
ntfy() { find "$STUB_CURL_DIR" -name 'cuerpo.*' 2> /dev/null | wc -l; }
responde() { printf '%s %s %s %s\n' "$1" "$2" "${3:-0}" "${4:-}" > "$STUB_HTTP_TABLA"; }
sano() { : > "$STUB_HTTP_TABLA"; }
# argv_curl: una línea JSON por llamada a curl, con sus argumentos tal cual (separador NUL del stub).
argv_curl() {
  python3 -I - "$STUB_ARGV_DIR" <<'PY'
import json, os, sys
d = sys.argv[1]
for f in sorted(os.listdir(d)) if os.path.isdir(d) else []:
    datos = open(os.path.join(d, f), 'rb').read().decode()
    print(json.dumps(datos.split('\0')[:-1] if datos else []))
PY
}

@test "todo sano: ningun aviso y los estados de portal y calify quedan up" {
  run "$C"
  [ "$status" -eq 0 ]
  [ "$(avisos)" -eq 0 ]
  [ "$(ntfy)" -eq 0 ]
  [ "$(cat "$CHEQUEO_ESTADO/portal.estado")" = up ]
  [ "$(cat "$CHEQUEO_ESTADO/calify.estado")" = up ]
  [ "$(cat "$CHEQUEO_ESTADO/tls_portal.estado")" = up ]
}

@test "cada objetivo se pide con su propia URL como argumento separado" {
  "$C"
  run argv_curl
  [[ $output == *"\"$P\""* ]]
  [[ $output == *"\"$K\""* ]]
}

@test "un solo fallo no avisa (antirrebote)" {
  responde "$P" 502
  run "$C"
  [ "$status" -eq 0 ]
  [ "$(avisos)" -eq 0 ]
  [ "$(cat "$CHEQUEO_ESTADO/portal.fallos")" -eq 1 ]
  grep -q 'FALLO portal n=1 http=502' "$CHEQUEO_LOG"
}

@test "dos fallos seguidos: up a down avisa una vez por notify-send y ntfy" {
  responde "$P" 502
  "$C"
  "$C"
  [ "$(avisos)" -eq 1 ]
  [ "$(ntfy)" -eq 1 ]
  grep -q 'CAIDO portal' "$STUB_LOG"
  grep -q 'CAIDO portal' "$CHEQUEO_LOG"
  grep -q 'Title: CAIDO portal' "$STUB_LOG"
  [ "$(cat "$CHEQUEO_ESTADO/portal.estado")" = down ]
  [ "$(cat "$CHEQUEO_ESTADO/calify.estado")" = up ]
}

@test "sin tormenta: una caida larga no repite el aviso" {
  responde "$K" 000 7
  for _ in 1 2 3 4 5 6; do "$C"; done
  [ "$(avisos)" -eq 1 ]
  [ "$(ntfy)" -eq 1 ]
}

@test "down a up avisa la recuperacion una vez y reinicia la cuenta" {
  responde "$P" 502
  "$C"
  "$C"
  sano
  "$C"
  [ "$(avisos)" -eq 2 ]
  grep -q 'RECUPERADO portal' "$STUB_LOG"
  [ "$(cat "$CHEQUEO_ESTADO/portal.estado")" = up ]
  [ "$(cat "$CHEQUEO_ESTADO/portal.fallos")" -eq 0 ]
  "$C"
  [ "$(avisos)" -eq 2 ]
}

@test "un exito entre dos fallos reinicia la cuenta (no cuenta como seguidos)" {
  responde "$P" 502
  "$C"
  sano
  "$C"
  responde "$P" 502
  "$C"
  [ "$(avisos)" -eq 0 ]
}

@test "codigo esperado distinto de 200 (control 404) es sano; otro codigo es fallo" {
  printf '%s\n' "control https://hooks.hefesto-studio.cl/ 404 islas" > "$CHEQUEO_OBJETIVOS"
  responde "https://hooks.hefesto-studio.cl/" 404
  "$C"
  [ "$(cat "$CHEQUEO_ESTADO/control.estado")" = up ]
  responde "https://hooks.hefesto-studio.cl/" 500
  "$C"
  "$C"
  grep -q 'CAIDO control' "$CHEQUEO_LOG"
  grep -q 'esperado=404' "$CHEQUEO_LOG"
}

@test "palabra: 200 sin la palabra en el cuerpo es fallo palabra_ausente; con la palabra es sano" {
  printf '%s\n' "portal $P 200 sitio Application" > "$CHEQUEO_OBJETIVOS"
  responde "$P" 200 0 "pagina-de-error"
  "$C"
  grep -q 'FALLO portal n=1 http=200 palabra_ausente' "$CHEQUEO_LOG"
  responde "$P" 200 0 "Application-up"
  "$C"
  [ "$(cat "$CHEQUEO_ESTADO/portal.fallos")" -eq 0 ]
  [ -z "$(find "$CHEQUEO_ESTADO" -name '.cuerpo.*')" ]
}

@test "TLS: certificado que vence en menos de 14 dias avisa por objetivo con el plazo de 14 dias" {
  STUB_OPENSSL_X509_RC=1 "$C"
  STUB_OPENSSL_X509_RC=1 "$C"
  grep -q 'CAIDO tls_portal' "$CHEQUEO_LOG"
  grep -q 'CAIDO tls_calify' "$CHEQUEO_LOG"
  grep -q 'x509 -noout -checkend 1209600' "$STUB_LOG"
  grep -q 'vence_en_menos_de_14_dias' "$CHEQUEO_LOG"
}

@test "TLS: sin conexion al 443 cuenta como fallo y nombra el host de Hefesto" {
  STUB_OPENSSL_RC=1 "$C"
  STUB_OPENSSL_RC=1 "$C"
  grep -q 'CAIDO tls_portal' "$CHEQUEO_LOG"
  grep -q 'tls_sin_conexion host=hefesto-studio.cl' "$CHEQUEO_LOG"
}

@test "el token del canal ntfy no aparece en ningun argumento de curl ni en el log" {
  responde "$P" 502
  "$C"
  "$C"
  run argv_curl
  [[ $output == *'"--config"'* ]]
  [[ $output != *tema-secreto* ]]
  ! grep -q 'tema-secreto' "$CHEQUEO_LOG"
}

@test "si el canal ntfy falla, queda en el log y el script no se cae" {
  responde "$P" 502
  STUB_NOTIFICAR_RC=22 "$C"
  STUB_NOTIFICAR_RC=22 run "$C"
  [ "$status" -eq 0 ]
  grep -q 'NOTIFICACION_FALLO canal=ntfy' "$CHEQUEO_LOG"
  [ "$(avisos)" -eq 1 ]
}

@test "sin archivo de notificacion configurado solo usa log y notify-send" {
  unset CHEQUEO_NOTIFICAR_ARCHIVO
  responde "$P" 502
  "$C"
  "$C"
  [ "$(avisos)" -eq 1 ]
  [ "$(ntfy)" -eq 0 ]
}

@test "configuracion invalida: sale con 2, dice el motivo y no llama a curl" {
  local caso
  while IFS='|' read -r caso motivo; do
    printf '%s\n' "$caso" > "$CHEQUEO_OBJETIVOS"
    : > "$STUB_LOG"
    run "$C"
    [ "$status" -eq 2 ] || { echo "no salió con 2: $caso"; return 1; }
    [[ $output == *"$motivo"* ]] || { echo "sin motivo $motivo: $output"; return 1; }
    [ ! -s "$STUB_LOG" ]
  done <<'CASOS'
portal http://hefesto-studio.cl/up 200 sitio|url_invalida
portal https://x.cl/;rm 200 sitio|url_invalida
portal https://hefesto-studio.cl/up 20 sitio|codigo_invalido
portal https://hefesto-studio.cl/up 200 tienda|componente_invalido
Portal https://hefesto-studio.cl/up 200 sitio|nombre_invalido
kuma https://hefesto-studio.cl/up 200 sitio|nombre_invalido
portal https://hefesto-studio.cl/up 200 sitio uno dos|linea_invalida
portal https://hefesto-studio.cl/up|linea_invalida
portal https://hefesto-studio.cl/up 200 sitio a;b|palabra_invalida
CASOS
  printf '%s\n%s\n' "portal $P 200 sitio" "portal $K 200 islas" > "$CHEQUEO_OBJETIVOS"
  run "$C"
  [ "$status" -eq 2 ]
  [[ $output == *nombre_invalido* ]]
  printf '# solo comentarios\n\n' > "$CHEQUEO_OBJETIVOS"
  run "$C"
  [ "$status" -eq 2 ]
  [[ $output == *vacios* ]]
  CHEQUEO_OBJETIVOS="$BATS_TEST_TMPDIR/no-existe" run "$C"
  [ "$status" -eq 2 ]
  [[ $output == *ilegibles* ]]
  CHEQUEO_UMBRAL=0 run "$C"
  [ "$status" -eq 2 ]
}

@test "veto: un objetivo con kraftdo (cualquier mayuscula) hace salir con 2 sin chequear nada" {
  for u in https://app.kraftdo.cl/ https://nfc-api.KraftDo.cl/up https://KRAFTDO.example/; do
    printf '%s\n%s\n' "portal $P 200 sitio" "viejo $u 200 sitio" > "$CHEQUEO_OBJETIVOS"
    : > "$STUB_LOG"
    run "$C"
    [ "$status" -eq 2 ]
    [[ $output == *vetado_kraftdo* ]]
    [ ! -s "$STUB_LOG" ]
  done
}

@test "objetivos versionados: validos, sin kraftdo y con cada isla de islas/*.yml que tiene dominio" {
  CHEQUEO_OBJETIVOS="$OBJ_REPO" run "$C"
  [ "$status" -eq 0 ]
  run python3 -I - "$RAIZ" <<'PY'
import glob, os, re, sys, yaml
raiz = sys.argv[1]
hosts = set()
for linea in open(os.path.join(raiz, 'scripts/chequeo-externo.objetivos')):
    linea = linea.strip()
    if not linea or linea.startswith('#'):
        continue
    hosts.add(re.match(r'^\S+ https://([^/:]+)', linea).group(1))
faltan = []
for f in sorted(glob.glob(os.path.join(raiz, 'islas/*.yml'))):
    if os.path.basename(f).startswith('_'):
        continue
    isla = yaml.safe_load(open(f)) or {}
    if isla.get('dominio') and isla['dominio'] not in hosts:
        faltan.append(isla['slug'])
print(' '.join(faltan))
sys.exit(1 if faltan else 0)
PY
  [ "$status" -eq 0 ] || { echo "islas sin objetivo: $output"; return 1; }
}

@test "lo que vigila el chequeo no contiene kraftdo (script, instalador, objetivos, stub y sección del README)" {
  run grep -il kraftdo "$C" "$I" "$OBJ_REPO" "$S/chequeo-curl"
  [ "$status" -eq 1 ]
  seccion=$(awk '/^### Chequeo externo desde el Xeon/{s=1; next} s && /^### /{exit} s' "$RAIZ/README.md")
  [ -n "$seccion" ]
  [[ ${seccion,,} != *kraftdo* ]]
}

# --- latido de Kuma (opcional) ---
kuma_cuerpo() { # kuma_cuerpo <segundos de antigüedad> <status>
  local t
  t=$(date -u -d "-$1 seconds" '+%Y-%m-%d %H:%M:%S.000')
  printf '{"heartbeatList":{"1":[{"status":1,"time":"2000-01-01 00:00:00.000"},{"status":%s,"time":"%s"}]}}' "$2" "$t" > "$STUB_KUMA_CUERPO"
}

preparar_kuma() {
  export STUB_KUMA_CUERPO="$BATS_TEST_TMPDIR/kuma.json"
  export CHEQUEO_KUMA_ARCHIVO="$BATS_TEST_TMPDIR/kuma.curl"
  printf 'url = "http://10.77.0.1:3001/api/status-page/heartbeat/x"\n' > "$CHEQUEO_KUMA_ARCHIVO"
}

@test "kuma: latido fresco y up no avisa" {
  preparar_kuma
  kuma_cuerpo 60 1
  "$C"
  [ "$(avisos)" -eq 0 ]
  [ "$(cat "$CHEQUEO_ESTADO/kuma.estado")" = up ]
}

@test "kuma: latido viejo (mas de 10 min) avisa tras dos pasadas" {
  preparar_kuma
  kuma_cuerpo 1800 1
  "$C"
  "$C"
  grep -q 'CAIDO kuma' "$CHEQUEO_LOG"
  grep -q 'ultimo_latido_hace_mas_de_10_min' "$CHEQUEO_LOG"
}

@test "kuma: latido reciente pero status down avisa; sin respuesta tambien" {
  preparar_kuma
  kuma_cuerpo 30 0
  "$C"
  "$C"
  grep -q 'ultimo_latido_status=0' "$CHEQUEO_LOG"
  : > "$CHEQUEO_LOG"
  STUB_KUMA_RC=7 "$C"
  grep -q 'kuma_sin_respuesta' "$CHEQUEO_LOG"
}

@test "kuma: sin CHEQUEO_KUMA_ARCHIVO no se consulta" {
  "$C"
  ! grep -q 'status-page' "$STUB_LOG"
  [ ! -e "$CHEQUEO_ESTADO/kuma.estado" ]
}

# --- instalador ---
@test "instalador: escribe solo bajo HOME (binario, objetivos, unidades), Description de Hefesto, sin secretos" {
  export HOME="$BATS_TEST_TMPDIR/home"
  mkdir -p "$HOME"
  run "$I" instalar
  [ "$status" -eq 0 ]
  [ -x "$HOME/.local/bin/chequeo-externo" ]
  cmp "$HOME/.local/bin/chequeo-externo" "$C"
  cmp "$HOME/.config/chequeo-externo/objetivos" "$OBJ_REPO"
  [ "$(stat -c %a "$HOME/.config/chequeo-externo")" = 700 ]
  t="$HOME/.config/systemd/user/chequeo-externo.timer"
  s="$HOME/.config/systemd/user/chequeo-externo.service"
  grep -q "^ExecStart=$HOME/.local/bin/chequeo-externo" "$s"
  grep -q '^Type=oneshot' "$s"
  grep -q '^Description=Chequeo externo de disponibilidad de Hefesto' "$s"
  [ -f "$t" ]
  [[ $output == *"systemctl --user enable --now chequeo-externo.timer"* ]]
  run grep -rqiE 'token|bearer|password|ntfy.sh/[a-z]|kraftdo' "$HOME/.config/systemd/user"
  [ "$status" -ne 0 ]
  run find "$HOME" -type f
  [ "$(printf '%s\n' "$output" | grep -vc -e '/.local/bin/' -e '/.config/systemd/user/' -e '/.config/chequeo-externo/')" -eq 0 ]
}

@test "instalador: comandos solo imprime y no escribe nada; argumento invalido sale con 2" {
  export HOME="$BATS_TEST_TMPDIR/home2"
  mkdir -p "$HOME"
  run "$I" comandos
  [ "$status" -eq 0 ]
  [[ $output == *"loginctl enable-linger"* ]]
  [ -z "$(find "$HOME" -type f)" ]
  run "$I" otra
  [ "$status" -eq 2 ]
}

@test "make instalar-chequeo-xeon imprime los comandos y no instala nada" {
  export HOME="$BATS_TEST_TMPDIR/home3"
  mkdir -p "$HOME"
  run make -s -C "$RAIZ" instalar-chequeo-xeon
  [ "$status" -eq 0 ]
  [[ $output == *"chequeo-externo-instalar.sh instalar"* ]]
  [ -z "$(find "$HOME" -type f)" ]
}
```

**`tests/documentacion-desfasada.bats`** (ya en HEAD; referencia): los dos tests «chequeo externo: …» (`:27-38`) quedaron así:

```bash
@test "chequeo externo: el README describe los objetivos de Hefesto y ya no dice que esta desfasado" {
  local seccion
  seccion=$(awk '/^### Chequeo externo desde el Xeon/{s=1; next} s && /^### /{exit} s' "$RAIZ/README.md")
  [[ "$seccion" == *"chequeo-externo.objetivos"* ]]
  [[ "$seccion" != *"Desfasado desde la salida"* ]]
}

@test "chequeo externo: el script ya no trae valores por omision de KraftDo y lee la lista de objetivos" {
  run grep -ci kraftdo "$RAIZ/scripts/chequeo-externo.sh"
  [ "$output" = 0 ]
  grep -qF 'CHEQUEO_OBJETIVOS' "$RAIZ/scripts/chequeo-externo.sh"
}
```

### Verificación

```bash
# rojo: implementación del padre de 2c0f8b4; tests y stub (tests/stubs/chequeo-curl) en HEAD
# not ok esperado (agregado por 2c0f8b4): al menos uno de «veto: un objetivo con kraftdo …» o «chequeo externo: el script ya no trae valores por omision de KraftDo …».
# Los not ok de los tests del instalador y de la sonda de T8 son esperados y NO probatorios (el instalador de HEAD copia
# scripts/chequeo-externo.objetivos, que está apartado).
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
git checkout 2c0f8b4^ -- scripts/chequeo-externo.sh README.md docs/runbook-v6-doctor-gw.md && mv scripts/chequeo-externo.objetivos scripts/chequeo-externo.objetivos.fuera && test -n "$(git status --short)"
# si esta línea falla: restaura (paso 3), escribe bloqueo.md y PARA; no corras el rojo
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 1 --rojo '~/bin/carga-segura observabilidad-encender-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats tests/documentacion-desfasada.bats'
# restaurar y verde
git checkout HEAD -- scripts/chequeo-externo.sh README.md docs/runbook-v6-doctor-gw.md
mv scripts/chequeo-externo.objetivos.fuera scripts/chequeo-externo.objetivos
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 1 '~/bin/carga-segura observabilidad-encender-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats tests/documentacion-desfasada.bats'
```

Commit: ya hecho en `2c0f8b4`; en r4 NO se repite.

## Tarea 2: vigilante del vigilante y prioridad baja en el Xeon

Archivos: `scripts/chequeo-externo.sh`, `scripts/chequeo-externo-instalar.sh`, `tests/chequeo-externo.bats` (tests
agregados al final), `README.md` (misma sección).

### Implementación (histórico de r1, ya en HEAD en `4d3b150`; en r4 no se ejecuta ni se reescribe nada)

1. `chequeo-externo.sh`: `VIGILANTE_ARCHIVO="${CHEQUEO_VIGILANTE_ARCHIVO:-}"`. Antes del `exit 0` final, si no está
   vacío, `vigilante`:
   - ilegible → `log "VIGILANTE_FALLO motivo=archivo_ilegible"`;
   - toma la **primera** línea que calce `^url[[:space:]]*=[[:space:]]*"(https://[A-Za-z0-9.-]+(/[A-Za-z0-9._~-]+)+)"[[:space:]]*$`;
     si no hay → `log "VIGILANTE_FALLO motivo=archivo_invalido"`;
   - si hay: `printf 'url = "%s"\n' "$u" | "$CURL" -fsS -m 10 -o /dev/null --config -` (la URL viaja por stdin, nunca
     por argv); si falla → `log "VIGILANTE_FALLO motivo=curl"`. Nunca escribe la URL en el log.
   El ping es «el sondeo terminó una pasada completa»: con la configuración inválida (salida 2) no hay ping, y
   Healthchecks avisa al vencer su plazo. La salida sigue siendo 0.
2. `chequeo-externo-instalar.sh`, servicio: bajo `[Service]` lleva exactamente `Nice=19`, `CPUWeight=1`, `IOWeight=1`,
   `MemoryMax=256M`, `TimeoutStartSec=4min`. Timer: `OnUnitActiveSec=1min` (antes 5min) y `AccuracySec=10s`, así dos
   fallos seguidos avisan en menos de 3 minutos (propuesta B3, «Hecho cuando»). `comandos` agrega: crear un chequeo en
   Healthchecks.io con período 1 min y gracia 5 min, guardar su URL en `~/.config/chequeo-externo/vigilante.curl`
   (0600, `url = "https://hc-ping.com/<uuid>"`) y el drop-in `Environment=CHEQUEO_VIGILANTE_ARCHIVO=%h/.config/chequeo-externo/vigilante.curl`.
3. **O7, qué despierta de noche**: `cargar_objetivos` guarda también `O_COMPONENTE`. Nueva variable
   `URGENTE="${CHEQUEO_URGENTE:-sitio central}"` (lista de componentes; cada palabra debe ser uno de los cuatro
   componentes, si no → salida 2 `chequeo-externo: CHEQUEO_URGENTE invalido`). `notificar` recibe un tercer argumento
   `prioridad` (`urgent` o `default`) y lo manda como `-H "Priority: <prioridad>"` al canal ntfy (no es secreto: va en
   argv). Es `urgent` solo un `CAIDO` de un objetivo cuyo componente está en `URGENTE` o un `CAIDO kuma` (el nodo sin
   latido = plataforma caída). `CAIDO tls_*`, `CAIDO` de otros componentes y todo `RECUPERADO` van `default`. El riesgo
   de pérdida de datos (respaldo viejo, restauración fallida, disco) no pasa por este script: lo envía el nodo (carril
   `ic08-alertas-salen`) y la restauración fuera del nodo (plan `restauracion-app-viva`).
4. `README.md`: «Límites» dice que la caída del Xeon la avisa Healthchecks por correo, y documenta la prioridad baja y
   `CHEQUEO_URGENTE`.

### Tests de aceptación (ya en HEAD al final de `tests/chequeo-externo.bats`; referencia; manda HEAD)

```bash
# --- O7: solo la plataforma caída despierta ---
@test "O7: caida del sitio o del nodo (kuma) va urgent; una isla, un TLS o una recuperacion van default" {
  responde "$P" 502
  "$C"
  "$C"
  grep -q 'Title: CAIDO portal.*Priority: urgent\|Priority: urgent.*Title: CAIDO portal' "$STUB_LOG"
  : > "$STUB_LOG"
  sano
  "$C"
  grep 'RECUPERADO portal' "$STUB_LOG" | grep -q 'Priority: default'
  : > "$STUB_LOG"
  responde "$K" 503
  "$C"
  "$C"
  grep 'CAIDO calify' "$STUB_LOG" | grep -q 'Priority: default'
  : > "$STUB_LOG"
  sano
  STUB_OPENSSL_X509_RC=1 "$C"
  STUB_OPENSSL_X509_RC=1 "$C"
  grep 'CAIDO tls_portal' "$STUB_LOG" | grep -q 'Priority: default'
  ! grep 'CAIDO tls_portal' "$STUB_LOG" | grep -q 'Priority: urgent'
}

@test "O7: CHEQUEO_URGENTE cambia que componentes despiertan y un valor raro sale con 2" {
  responde "$K" 503
  CHEQUEO_URGENTE="islas" "$C"
  CHEQUEO_URGENTE="islas" "$C"
  grep 'CAIDO calify' "$STUB_LOG" | grep -q 'Priority: urgent'
  CHEQUEO_URGENTE="todo" run "$C"
  [ "$status" -eq 2 ]
}
```

Nota: el stub registra la línea `curl $*` en `STUB_LOG`, así que `Title:` y `Priority:` de una misma notificación
quedan en la misma línea.

```bash
# --- vigilante del vigilante (Healthchecks) y prioridad ---
preparar_vigilante() {
  export CHEQUEO_VIGILANTE_ARCHIVO="$BATS_TEST_TMPDIR/vigilante.curl"
  printf '# ping de Healthchecks\nurl = "https://hc-ping.com/0f1e2d3c-uuid-secreto"\n' > "$CHEQUEO_VIGILANTE_ARCHIVO"
}

@test "vigilante: tras una pasada completa hace UN ping con la URL por stdin, nunca en argv ni en el log" {
  preparar_vigilante
  responde "$P" 502
  run "$C"
  [ "$status" -eq 0 ]
  [ "$(find "$STUB_CURL_DIR" -name 'vigilante.*' | wc -l)" -eq 1 ]
  grep -qx 'url = "https://hc-ping.com/0f1e2d3c-uuid-secreto"' "$STUB_CURL_DIR/vigilante.1"
  run argv_curl
  [[ $output == *'["-fsS", "-m", "10", "-o", "/dev/null", "--config", "-"]'* ]]
  [[ $output != *uuid-secreto* ]]
  ! grep -q 'uuid-secreto' "$CHEQUEO_LOG"
}

@test "vigilante: sin archivo configurado no hay ping" {
  "$C"
  [ "$(find "$STUB_CURL_DIR" -name 'vigilante.*' 2> /dev/null | wc -l)" -eq 0 ]
}

@test "vigilante: con la configuracion de objetivos invalida no hay ping (Healthchecks avisa por plazo vencido)" {
  preparar_vigilante
  printf '%s\n' "portal http://x 200 sitio" > "$CHEQUEO_OBJETIVOS"
  run "$C"
  [ "$status" -eq 2 ]
  [ "$(find "$STUB_CURL_DIR" -name 'vigilante.*' 2> /dev/null | wc -l)" -eq 0 ]
}

@test "vigilante: archivo ilegible, invalido o ping fallido quedan en el log sin la URL y la salida es 0" {
  export CHEQUEO_VIGILANTE_ARCHIVO="$BATS_TEST_TMPDIR/no-existe.curl"
  run "$C"
  [ "$status" -eq 0 ]
  grep -q 'VIGILANTE_FALLO motivo=archivo_ilegible' "$CHEQUEO_LOG"
  printf 'url = "http://hc-ping.com/x"\n' > "$BATS_TEST_TMPDIR/malo.curl"
  CHEQUEO_VIGILANTE_ARCHIVO="$BATS_TEST_TMPDIR/malo.curl" run "$C"
  [ "$status" -eq 0 ]
  grep -q 'VIGILANTE_FALLO motivo=archivo_invalido' "$CHEQUEO_LOG"
  preparar_vigilante
  STUB_VIGILANTE_RC=22 run "$C"
  [ "$status" -eq 0 ]
  grep -q 'VIGILANTE_FALLO motivo=curl' "$CHEQUEO_LOG"
  ! grep -q 'uuid-secreto' "$CHEQUEO_LOG"
}

@test "instalador: servicio con prioridad baja y tope de memoria; timer cada minuto" {
  export HOME="$BATS_TEST_TMPDIR/home4"
  mkdir -p "$HOME"
  "$I" instalar > /dev/null
  s="$HOME/.config/systemd/user/chequeo-externo.service"
  t="$HOME/.config/systemd/user/chequeo-externo.timer"
  for l in Nice=19 CPUWeight=1 IOWeight=1 MemoryMax=256M TimeoutStartSec=4min; do
    grep -qx "$l" "$s" || { echo "falta $l"; return 1; }
  done
  grep -qx 'OnUnitActiveSec=1min' "$t"
  ! grep -q 'OnUnitActiveSec=5min' "$t"
}

@test "instalador: comandos explica el vigilante de Healthchecks sin ninguna URL real" {
  run "$I" comandos
  [ "$status" -eq 0 ]
  [[ $output == *"CHEQUEO_VIGILANTE_ARCHIVO"* ]]
  [[ $output == *"vigilante.curl"* ]]
  [[ $output != *"hc-ping.com/"[0-9a-f]* ]]
}
```

### Verificación

```bash
# rojo: implementación del padre de 4d3b150 (ya trae la Tarea 1); tests en HEAD. Sin archivos nuevos. El instalador
# NO se restaura (incidente de la ronda 1); el rojo lo da chequeo-externo.sh del padre (sin vigilante ni O7).
# not ok esperado (agregado por 4d3b150): un test «O7: …» o «vigilante: …».
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
git checkout 4d3b150^ -- scripts/chequeo-externo.sh README.md && test -n "$(git status --short)"
# si esta línea falla: restaura (paso 3), escribe bloqueo.md y PARA; no corras el rojo
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 2 --rojo '~/bin/carga-segura observabilidad-encender-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats'
# restaurar y verde
git checkout HEAD -- scripts/chequeo-externo.sh README.md
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 2 '~/bin/carga-segura observabilidad-encender-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats'
```

Commit: ya hecho en `4d3b150`; en r4 NO se repite.

## Tarea 3: volcados cada 6 horas (decisión de César, O9) y aviso de respaldo viejo a las 7 h

Archivos: `roles/respaldos/defaults/main.yml`, `roles/respaldos/templates/general.env.j2`,
`roles/respaldos/files/respaldo`, `tests/respaldos-6h.bats` (nuevo), `README.md` (subsección de frecuencias).

En r4 está **PROHIBIDO cualquier `git merge`** (el merge `f0674a6` lo hizo el coordinador antes de r4). El conflicto de `cargar_backend` y de `.PHONY` del `Makefile` con
`respaldos-encender` queda para quien integre (ver r2 `reporte.md:39-43`).

### Implementación (histórico de r1, ya en HEAD en `200be3d`; en r4 no se ejecuta ni se reescribe nada)

1. `defaults/main.yml`: `respaldos_calendario_backup: "*-*-* 00/6:30:00"` (00:30, 06:30, 12:30, 18:30) y
   `respaldos_aleatorio_backup: 30min`, con el comentario «Cada 6 h en todos los planes (decisión de César,
   2026-12-01): RPO de 6 h. respaldo-kraftdo.timer ya no existe en Contabo». Nueva `respaldos_max_horas: 7` (un
   respaldo de más de 7 h es `RESPALDO_ANTIGUO`; antes 26).
2. `general.env.j2`: línea `RESPALDOS_MAX_HORAS={{ respaldos_max_horas | int }}`. En `respaldo`, `cargar_backend`
   admite la clave `RESPALDOS_MAX_HORAS` (validada `^[0-9]{1,3}$`, si no se ignora) y `:331` sigue con 26 como valor por
   omisión cuando falta (los tests existentes escriben `general.env` sin ella).
3. `politica()` (`respaldo:257-261`): cada plan antepone `--keep-last 4` (las cuatro copias de las últimas 24 h). El
   techo de 35 diarios de la Ley 21.719 no cambia (`tests/respaldos.bats:362-376` sigue verde).
4. Ningún texto nuevo menciona restauración a un punto en el tiempo: el RPO declarado es 6 h.

### Tests de aceptación (`tests/respaldos-6h.bats` de HEAD, tal cual)

```bash
#!/usr/bin/env bats
# Volcados cada 6 h (decisión de César 2026-12-01, O9): calendario, aviso de respaldo viejo a las 7 h y retención que
# conserva las cuatro copias del día. Sin restic real: solo defaults, plantilla y la función politica.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/respaldos"

@test "calendario del respaldo: cada 6 horas con aleatorio de 30 min" {
  run python3 -I -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1]));
print(d["respaldos_calendario_backup"], d["respaldos_aleatorio_backup"], d["respaldos_max_horas"])' "$R/defaults/main.yml"
  [ "$status" -eq 0 ]
  [ "$output" = "*-*-* 00/6:30:00 30min 7" ]
}

@test "systemd acepta el calendario y dispara cuatro veces por dia" {
  command -v systemd-analyze > /dev/null || skip "sin systemd-analyze"
  run systemd-analyze calendar --iterations=4 '*-*-* 00/6:30:00'
  [ "$status" -eq 0 ]
  [ "$(printf '%s\n' "$output" | grep -cE '(00|06|12|18):30:00')" -eq 4 ]
}

@test "general.env lleva RESPALDOS_MAX_HORAS del default" {
  renderizar "$R/templates/general.env.j2" "$BATS_TEST_TMPDIR/g" -e "@$R/defaults/main.yml"
  grep -qx 'RESPALDOS_MAX_HORAS=7' "$BATS_TEST_TMPDIR/g"
}

@test "respaldo lee RESPALDOS_MAX_HORAS y conserva 26 como valor por omision" {
  grep -q 'RESPALDOS_MAX_HORAS' "$R/files/respaldo"
  grep -qF 'max_horas=${RESPALDOS_MAX_HORAS:-26}' "$R/files/respaldo"
}

@test "politica: cada plan conserva las 4 ultimas copias ademas de sus diarios, semanales y mensuales" {
  run bash -c 'eval "$(sed -n "/^politica() {/,/^}/p" "$1")"; for p in basico intermedio premium; do PLAN=$p; politica "$p" > /dev/null 2>&1 || true; printf "%s|%s\n" "$p" "${POLITICA[*]}"; done' _ "$R/files/respaldo"
  [ "$status" -eq 0 ]
  [[ $output == *"basico|--keep-last 4 --keep-daily 7"* ]]
  [[ $output == *"intermedio|--keep-last 4 --keep-daily 7 --keep-weekly 4"* ]]
  [[ $output == *"premium|--keep-last 4 --keep-daily 7 --keep-weekly 4 --keep-monthly 3"* ]]
}
```

### Verificación

```bash
# rojo: implementación del padre de 200be3d; tests (respaldos-6h, respaldos, respaldos-rol) en HEAD. Sin archivos nuevos.
# not ok esperado (agregado por 200be3d en tests/respaldos-6h.bats): p. ej. «calendario del respaldo: cada 6 horas con aleatorio de 30 min».
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
git checkout 200be3d^ -- roles/respaldos/defaults/main.yml roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 README.md docs/dominio-hefesto-studio.md && test -n "$(git status --short)"
# si esta línea falla: restaura (paso 3), escribe bloqueo.md y PARA; no corras el rojo
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 3 --rojo '~/bin/carga-segura observabilidad-encender-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats'
# restaurar y verde
git checkout HEAD -- roles/respaldos/defaults/main.yml roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 README.md docs/dominio-hefesto-studio.md
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 3 '~/bin/carga-segura observabilidad-encender-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats'
```

Commit (con los ajustes de `tests/respaldos.bats` y `tests/respaldos-rol.bats`): ya hecho en `200be3d`; en r4 NO se repite.

## Tarea 4: compuerta `make monitoreo-listo` y Kuma de Contabo APAGADO en el repo hasta verificar el digest (crítica H1)

Commit `5abde96`. **Mandan los tests de HEAD** (`tests/monitoreo-listo.bats`, copiado abajo tal cual): el repo NO
enciende Kuma en Contabo; lo hace César tras verificar el digest. Nunca pongas `monitoreo_activo: true` en
`group_vars/contabo/vars.yml`.

Archivos de implementación (en HEAD): `group_vars/contabo/vars.yml` (bloque al final), `roles/monitoreo/defaults/main.yml`
(`monitoreo_digest_verificado: false`), `roles/monitoreo/tasks/validar.yml` (assert), `scripts/monitoreo-listo.sh`
(nuevo, 0755), `Makefile` (target `monitoreo-listo` y `.PHONY`), `README.md` («Monitoreo con Uptime Kuma»: runbook de
los dos pasos, con la cuenta de administrador de Kuma como primer paso tras el encendido). Tests: `tests/monitoreo-listo.bats`
(nuevo) y `tests/monitoreo.bats` (su helper `validar` pasa el digest verificado).

### Implementación (ya en HEAD; referencia)

#### Manual, solo César (no lo ejecuta el constructor ni el guion)

Nota documental: el comentario de `group_vars/contabo/vars.yml` describe el paso 1 del encendido, que hace César a mano
fuera de este carril: `docker buildx imagetools inspect louislam/uptime-kuma:2.5.5-slim-rootless` (contacta un registro
real). Este plan no tiene `## Docker permitido`: ningún bloque del guion ni ningún comando del constructor usa docker.


1. Al **final** de `group_vars/contabo/vars.yml`: `monitoreo_activo: false`, `monitoreo_latido_activo: false` y
   `monitoreo_digest_verificado: false`, con un comentario que dice que lo enciende César (paso 1: verificar el digest
   — paso manual de César, ver «Manual, solo César» abajo —, poner el digest verificado y `monitoreo_activo` en `true`, apply y crear la
   cuenta de administrador de Kuma; paso 2: push monitor, `monitoreo_push_url` en sops y latido en `true`).
2. `roles/monitoreo/defaults/main.yml`: `monitoreo_digest_verificado: false`. `roles/monitoreo/tasks/validar.yml`: assert
   «Validar que el digest de Kuma está verificado» (`monitoreo_digest_verificado | bool`) que hace fallar el apply con
   `monitoreo_activo` y sin el digest verificado, en cualquier servidor; el mensaje nombra `monitoreo_digest_verificado`.
3. `scripts/monitoreo-listo.sh [servidor]` (por omisión `contabo`; raíz del repo por `MONITOREO_LISTO_RAIZ` o la del
   script). Servidor que no calza `^[a-z][a-z0-9_-]{0,30}$` o sin `group_vars/<s>/vars.yml` → salida 2. Lee vars con
   `python3 -I` y `yaml.safe_load`; de `secretos.sops.yaml` **solo los nombres de clave de primer nivel** (sin llamar a
   sops; descarta `sops`). Imprime una línea por falta y sale 1 si hay alguna, o `LISTO` y 0:
   - `FALTA monitoreo_activo` si no es `true`;
   - `FALTA monitoreo_digest_verificado` si no es `true`;
   - con `monitoreo_latido_activo: true`: `FALTA monitoreo_push_url (sops)` si la clave no está;
   - con `monitoreo_latido_activo` distinto de `true`: imprime `AVISO latido apagado (paso 2)` (no cuenta como falta).
   Nunca imprime un valor.
4. `Makefile`: `monitoreo-listo: ; @scripts/monitoreo-listo.sh $(SERVIDOR)` y el nombre en `.PHONY`.

### Tests de aceptación (`tests/monitoreo-listo.bats` de HEAD, tal cual)

```bash
#!/usr/bin/env bats
# Compuerta de Uptime Kuma (scripts/monitoreo-listo.sh): lee vars y SOLO los nombres de clave del sops; nunca valores.
# Crítica H1 (1-dic): el repo NO enciende Kuma en Contabo (lo hace César tras verificar el digest) y el rol rechaza
# monitoreo_activo sin monitoreo_digest_verificado.
bats_require_minimum_version 1.5.0
load ayudante

M="$RAIZ/scripts/monitoreo-listo.sh"

setup() {
  export MONITOREO_LISTO_RAIZ="$BATS_TEST_TMPDIR/repo"
  mkdir -p "$MONITOREO_LISTO_RAIZ/group_vars/prueba"
}

# servidor <activo> <verificado> <latido> [claves sops…]
servidor() {
  local d="$MONITOREO_LISTO_RAIZ/group_vars/prueba"
  printf 'monitoreo_activo: %s\nmonitoreo_digest_verificado: %s\nmonitoreo_latido_activo: %s\n' "$1" "$2" "$3" > "$d/vars.yml"
  shift 3
  {
    for k in "$@"; do printf '%s: ENC[AES256_GCM,data:VALOR-SECRETO-%s,type:str]\n' "$k" "$k"; done
    printf 'sops:\n  age: []\n'
  } > "$d/secretos.sops.yaml"
}

@test "todo listo con el latido apagado: LISTO, aviso del paso 2 y salida 0" {
  servidor true true false
  run "$M" prueba
  [ "$status" -eq 0 ]
  [[ $output == *LISTO* ]]
  [[ $output == *"AVISO latido apagado (paso 2)"* ]]
}

@test "kuma apagado o digest sin verificar: una linea FALTA por cada cosa y salida 1" {
  servidor false false false
  run "$M" prueba
  [ "$status" -eq 1 ]
  [[ $output == *"FALTA monitoreo_activo"* ]]
  [[ $output == *"FALTA monitoreo_digest_verificado"* ]]
  [[ $output != *LISTO* ]]
}

@test "latido encendido sin la push URL en sops: FALTA; con la clave: LISTO; nunca imprime valores" {
  servidor true true true otra_clave
  run "$M" prueba
  [ "$status" -eq 1 ]
  [[ $output == *"FALTA monitoreo_push_url (sops)"* ]]
  servidor true true true monitoreo_push_url
  run "$M" prueba
  [ "$status" -eq 0 ]
  [[ $output == *LISTO* ]]
  [[ $output != *VALOR-SECRETO* ]]
  [[ $output != *ENC\[* ]]
}

@test "servidor invalido o inexistente: salida 2" {
  run "$M" '../etc'
  [ "$status" -eq 2 ]
  run "$M" nadie
  [ "$status" -eq 2 ]
}

@test "contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)" {
  run python3 -I -c 'import sys, yaml; v = yaml.safe_load(open(sys.argv[1]));
print(v.get("monitoreo_activo"), v.get("monitoreo_latido_activo"), v.get("monitoreo_digest_verificado"))' \
    "$RAIZ/group_vars/contabo/vars.yml"
  [ "$status" -eq 0 ]
  [ "$output" = "False False False" ]
}

@test "rol: validar rechaza monitoreo_activo sin el digest verificado y lo acepta verificado (critica H1)" {
  local R="$RAIZ/roles/monitoreo"
  grep -qx 'monitoreo_digest_verificado: false' "$R/defaults/main.yml"
  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" -e monitoreo_activo=true -e wg_servidor_ip=10.77.0.1 < /dev/null
  [ "$status" -ne 0 ]
  [[ $output == *monitoreo_digest_verificado* ]]
  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" -e monitoreo_activo=true -e wg_servidor_ip=10.77.0.1 \
    -e monitoreo_digest_verificado=true < /dev/null
  [ "$status" -eq 0 ]
}

@test "runbook: tras el encendido, el primer paso es crear la cuenta de administrador de Kuma" {
  local seccion
  seccion=$(awk '/^## Monitoreo con Uptime Kuma/{s=1; next} s && /^## /{exit} s' "$RAIZ/README.md")
  [[ $seccion == *"make monitoreo-listo"* ]]
  [[ $seccion == *"cuenta de administrador"* ]]
}

@test "make monitoreo-listo usa el script y por omision mira contabo" {
  grep -qE '^monitoreo-listo:' "$RAIZ/Makefile"
  grep -qE 'scripts/monitoreo-listo\.sh' "$RAIZ/Makefile"
  grep -qE '^\.PHONY:.*monitoreo-listo|^[[:space:]].*monitoreo-listo' "$RAIZ/Makefile"
}
```

### Verificación

```bash
# rojo: implementación del padre de 5abde96; tests (monitoreo-listo, monitoreo) en HEAD
# not ok esperado (agregado por 5abde96): p. ej. «contabo: el repo NO enciende Kuma …» o «rol: validar rechaza monitoreo_activo sin el digest verificado …».
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
git checkout 5abde96^ -- Makefile README.md group_vars/contabo/vars.yml roles/monitoreo/defaults/main.yml roles/monitoreo/tasks/validar.yml && mv scripts/monitoreo-listo.sh scripts/monitoreo-listo.sh.fuera && test -n "$(git status --short)"
# si esta línea falla: restaura (paso 3), escribe bloqueo.md y PARA; no corras el rojo
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 4 --rojo '~/bin/carga-segura observabilidad-encender-r4-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/monitoreo-listo.bats tests/monitoreo.bats'
# restaurar y verde
git checkout HEAD -- Makefile README.md group_vars/contabo/vars.yml roles/monitoreo/defaults/main.yml roles/monitoreo/tasks/validar.yml
mv scripts/monitoreo-listo.sh.fuera scripts/monitoreo-listo.sh
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 4 '~/bin/carga-segura observabilidad-encender-r4-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/monitoreo-listo.bats tests/monitoreo.bats'
```

El `git checkout` de `group_vars/contabo/vars.yml` al padre es solo para el rojo y se restaura enseguida (no es una
edición). Commit: ya hecho en `5abde96`; en r4 NO se repite.

## Tarea 5: guarda de deriva en modo solo-aviso, independiente del host de tenants

Archivos: `roles/tenants_host/tasks/deriva.yml` (nuevo), `roles/tenants_host/tasks/main.yml`,
`roles/tenants_host/defaults/main.yml`, `roles/tenants_host/templates/deriva.conf.j2`, `tests/deriva-solo-aviso.bats`
(nuevo), `README.md` («Guarda de deriva»: modo solo-aviso y cómo encenderlo).

### Implementación (histórico de r1, ya en HEAD en `3b2800f`; en r4 no se ejecuta ni se reescribe nada)

1. Defaults: `tenants_host_deriva_solo_aviso_activo: false`, con el comentario: «Instala SOLO la guarda de deriva con
   DETENER=0 aunque tenants_host_activo sea false (Contabo). Antes de encenderlo, registrar los MVP de Coolify como
   servicios (tenants_host_deriva_servicios) o se recibe un CONTENEDOR_RIESGOSO sin_client_id por cada uno.
   Encenderlo es decisión de César.»
2. `deriva.conf.j2`: `DETENER={{ 1 if (tenants_host_deriva_detener | bool and tenants_host_activo | bool) else 0 }}`.
   En el modo completo no cambia nada; en el independiente siempre 0.
3. `tasks/deriva.yml`: contiene, movidas sin cambiar sus nombres, las tareas «Instalar la configuración de la guarda de
   deriva», «Instalar las unidades de la guarda de deriva» y «Habilitar la guarda de deriva» (hoy en `main.yml:425-443`
   y `:469-475`), precedidas por «Instalar el script de la guarda de deriva» (copia de `hefesto-deriva` a
   `/usr/local/sbin/hefesto-deriva`, root 0755), «Crear los directorios de la guarda de deriva» (`/etc/hefesto` 0755,
   `/var/lib/hefesto/tenants` 0755 —igual que `main.yml`; no se cambia, otro modo iría y volvería en cada apply
   completo (`roles/tenants_host/tasks/deriva.yml:24-25`)— y `/var/lib/hefesto/servicios` 0700, root) y un `meta: flush_handlers` entre unidades y
   habilitación. En el modo completo esas copias son idempotentes con las de `main.yml` (mismo destino, contenido y modo).
4. `main.yml`: dentro del bloque de `tenants_host_activo`, en el lugar donde estaban, `include_tasks: deriva.yml`
   (nombre «Guarda de deriva (modo completo)»). Fuera de él, justo después, un bloque «Guarda de deriva solo-aviso
   (sin host de tenants)» con `when: (not (tenants_host_activo | bool)) and (tenants_host_deriva_solo_aviso_activo | bool)`
   que primero comprueba `/usr/local/lib/alertas.sh` (assert con el mismo mensaje que el bloque completo), crea
   `/run/hefesto` (tmpfiles y ahora, como `:177-190`), instala `/etc/hefesto/subdirectorios.conf` desde su plantilla y
   hace `include_tasks: deriva.yml`. Y un bloque «Retirar la guarda de deriva (apagada)» con
   `when: (not (tenants_host_activo | bool)) and (not (tenants_host_deriva_solo_aviso_activo | bool))` que detiene y
   deshabilita `hefesto-deriva.service` y `hefesto-deriva-barrido.timer` con `failed_when: false` (pueden no existir).
5. `group_vars/contabo/vars.yml` **no** cambia en esta tarea.

### Tests de aceptación (`tests/deriva-solo-aviso.bats` de HEAD; referencia)

El de HEAD, tal cual, que incluye los tres tests H2 de `:108-158` (comentario y ayudante `detener` en `:108-118`; tests
en `:120`, `:136` y `:152`): 10 tests en total, comprobado con `git show HEAD:tests/deriva-solo-aviso.bats`. Ya está
commiteado en `3b2800f`; en r4 no se crea ni se modifica.

### Verificación

```bash
# rojo: implementación del padre de 3b2800f; tests (deriva-solo-aviso, deriva, tenants-host) en HEAD
# antes del rojo, a reporte.md: los dos conteos; la diferencia debe ser exactamente 1 (hoy 82 y 81). Si no: bloqueo.md
# con la Tarea 5 y los dos conteos, sin restaurar nada; no corras ni el rojo ni el verde de la Tarea 5 y sigue con la
# Tarea 6. Si el timeout corta una llamada …-cuenta, no se abrió evidencia ni se tocó el árbol:
# anótalo en reporte.md y repítela; no es un bloqueo (misma regla que …-espera).
~/bin/carga-segura observabilidad-encender-r4-cuenta -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/tenants-host.bats
~/bin/carga-segura observabilidad-encender-r4-cuenta -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count --negative-filter "^sudoers: solo los scripts fijos" tests/tenants-host.bats
# not ok esperado (agregado por 3b2800f en tests/deriva-solo-aviso.bats): p. ej. «deriva.yml instala script, directorios, conf y unidades …» o «H2: …».
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
git checkout 3b2800f^ -- README.md roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva roles/tenants_host/handlers/main.yml roles/tenants_host/tasks/main.yml roles/tenants_host/templates/deriva.conf.j2 && mv roles/tenants_host/tasks/deriva.yml roles/tenants_host/tasks/deriva.yml.fuera && test -n "$(git status --short)"
# si esta línea falla: restaura (paso 3), escribe bloqueo.md y PARA; no corras el rojo
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 5 --rojo '~/bin/carga-segura observabilidad-encender-r4-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^sudoers: solo los scripts fijos" tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats'
# restaurar y verde
git checkout HEAD -- README.md roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva roles/tenants_host/handlers/main.yml roles/tenants_host/tasks/main.yml roles/tenants_host/templates/deriva.conf.j2
mv roles/tenants_host/tasks/deriva.yml.fuera roles/tenants_host/tasks/deriva.yml
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 5 '~/bin/carga-segura observabilidad-encender-r4-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^sudoers: solo los scripts fijos" tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats'
```

`tests/tenants-host.bats` y `tests/deriva.bats` van completos en el verde salvo el test de visudo
(`tests/tenants-host.bats:127`, ver cabecera r4). Commit (con el reapunte de `tests/tenants-host.bats`):
ya hecho en `3b2800f`; en r4 NO se repite.

## Tarea 6: documento de operación y continuidad (O1, O2, O4–O9) y Cloudflare como punto único de falla

Archivos: `docs/operacion-continuidad.md` (nuevo), `docs/plantillas/posmortem.md` (nuevo),
`docs/plantillas/aviso-brecha.md` (nuevo), `tests/operacion-continuidad.bats` (nuevo), `README.md` (un enlace en el
índice de documentos).

Decisiones de César (2026-12-01): O1–O9 se hacen tal como vienen en la propuesta
(`~/Dev/reports/personal/pu-observabilidad-propuesta-20261201.md` §3); volcados cada 6 h; la restauración a un punto en
el tiempo **no se menciona** en ningún texto; Cloudflare se declara punto único de falla.

### Implementación (histórico de r1, ya en HEAD en `6e95c77`; en r4 no se ejecuta ni se reescribe nada)

`docs/operacion-continuidad.md` con estas secciones (encabezados exactos), en español y sin datos de clientes:

1. `## Objetivos por plan (O1)`: tabla Básico / Intermedio / Premium con disponibilidad 99,5 % mensual en todo plan;
   RPO **6 h** en los tres (volcados cada 6 h, Tarea 3, decisión de César);
   RTO 1 día hábil / 8 h hábiles / 4 h hábiles **sin publicar** hasta tener cobertura. Medición: disponibilidad con el
   sondeo externo de 1 minuto (plan `vigia-externo`), RPO = ahora − último respaldo, RTO = duración de la última
   restauración completa (plan `restauracion-app-viva`).
2. `## Sin SLA con créditos (O2)`: solo objetivos publicados; sin créditos.
3. `## Dónde viven el sondeo y la página pública (O3)`: VPS mínimo de otro proveedor con Uptime Kuma (plan
   `vigia-externo`); el Xeon queda como segunda vista (`chequeo-externo`).
4. `## Segunda copia inmutable (O4)`: Hetzner Object Storage en modo COMPLIANCE, en **otra cuenta**, antes de la
   primera venta (a más tardar, antes del primer Premium). Activarla, el Bucket Lock de R2 y las credenciales: César.
5. `## Simulacros (O5)`: S1 pérdida del VPS (semestral), S2 llave fuera de línea (anual), con guion, cronómetro y acta en
   `~/Dev/reports/personal/`; fechas fijas: primer S1 y S2 antes de la primera venta.
6. `## Aviso de brecha al Dueño (O6)`: 24 h el aviso y 48 h el informe, con revisión de abogado; plantilla
   `docs/plantillas/aviso-brecha.md`; arts. 14 sexies y 15 bis de la Ley 21.719.
7. `## Qué despierta de noche (O7)`: solo plataforma caída (sitio, Central, nodo sin latido) o riesgo de pérdida de
   datos (respaldo de más de 7 h, restauración fallida, disco lleno en menos de 48 h); lo demás va al resumen diario.
   Se implementa con la prioridad `urgent` del canal (Tarea 2, `CHEQUEO_URGENTE`).
8. `## Posmortems (O8)`: se publican los que tuvieron impacto en clientes, sin datos de clientes; plantilla
   `docs/plantillas/posmortem.md` (sin culpables: línea de tiempo, impacto, causa, qué funcionó, acciones con dueño).
9. `## Volcados y punto de recuperación (O9)`: volcado cada 6 h; el punto de recuperación más reciente posible es el
   último volcado. No se ofrece ninguna otra capacidad de recuperación.
10. `## Cloudflare, punto único de falla`: declara que en una sola cuenta de Cloudflare viven el DNS de
    `hefesto-studio.cl`, el proxy y WAF, el túnel de `calify` (`islas/calify.yml:8` `entrada: tunel`), el certificado de
    origen y los respaldos en R2. Si la cuenta se suspende o Cloudflare cae: los sitios y el panel dejan de responder
    aunque Contabo esté sano, el túnel corta `calify`, y los respaldos de R2 quedan inaccesibles (no perdidos) mientras
    dure. Qué queda: la segunda copia en Hetzner (O4), el sondeo externo (avisa) y el procedimiento de mover el DNS a
    otro proveedor (S4 en papel, anual). Mientras no exista la segunda copia, una suspensión de la cuenta deja sin
    respaldo accesible.

`docs/plantillas/posmortem.md` y `docs/plantillas/aviso-brecha.md`: esqueletos con los campos de los puntos 6 y 8 y la
advertencia «sin datos de clientes ni de personas».

### Tests de aceptación (`tests/operacion-continuidad.bats` de HEAD, tal cual; mandan los de HEAD)

```bash
#!/usr/bin/env bats
# Operación y continuidad: O1–O9 como los decidió César (2026-12-01), Cloudflare declarado punto único de falla y
# ninguna promesa de restauración a un punto en el tiempo en los textos del repo.
bats_require_minimum_version 1.5.0
load ayudante

D="$RAIZ/docs/operacion-continuidad.md"

seccion() { awk -v t="$1" 'index($0, t) == 1 {s=1; next} s && /^## /{exit} s' "$D"; }

@test "existen las diez secciones con sus encabezados exactos" {
  for t in '## Objetivos por plan (O1)' '## Sin SLA con créditos (O2)' \
    '## Dónde viven el sondeo y la página pública (O3)' '## Segunda copia inmutable (O4)' '## Simulacros (O5)' \
    '## Aviso de brecha al Dueño (O6)' '## Qué despierta de noche (O7)' '## Posmortems (O8)' \
    '## Volcados y punto de recuperación (O9)' '## Cloudflare, punto único de falla'; do
    grep -qxF "$t" "$D" || { echo "falta: $t"; return 1; }
  done
}

@test "O1: 99,5 %, RPO de 6 h en los tres planes y el RTO de Premium sin publicar" {
  s=$(seccion '## Objetivos por plan (O1)')
  [[ $s == *"99,5"* ]]
  [ "$(printf '%s\n' "$s" | grep -c '6 h')" -ge 1 ]
  [[ $s != *"24 h"* ]]
  [[ $s == *"sin publicar"* ]]
}

@test "O4 y O6: otra cuenta en COMPLIANCE; aviso de brecha en 24 h e informe en 48 h con su plantilla" {
  s=$(seccion '## Segunda copia inmutable (O4)')
  [[ $s == *COMPLIANCE* ]]
  [[ $s == *"otra cuenta"* ]]
  s=$(seccion '## Aviso de brecha al Dueño (O6)')
  [[ $s == *"24 h"* && $s == *"48 h"* ]]
  [ -f "$RAIZ/docs/plantillas/aviso-brecha.md" ]
  [ -f "$RAIZ/docs/plantillas/posmortem.md" ]
}

@test "O7: solo plataforma caida o riesgo de perdida de datos despiertan, con la prioridad urgent" {
  s=$(seccion '## Qué despierta de noche (O7)')
  [[ $s == *"plataforma caída"* ]]
  [[ $s == *"pérdida de datos"* ]]
  [[ $s == *CHEQUEO_URGENTE* ]]
}

@test "Cloudflare: declara DNS, WAF, tunel y R2 en una sola cuenta y que pasa si cae" {
  s=$(seccion '## Cloudflare, punto único de falla')
  for x in DNS WAF túnel R2 'segunda copia' 'suspende'; do
    [[ $s == *"$x"* ]] || { echo "falta: $x"; return 1; }
  done
}

# Se excluyen además los tests de los planes hermanos recuperacion-llaves y vigia-externo, que nombran la frase solo
# para comprobar que sus documentos NO la traen (posteriores a la base de este plan).
@test "ningun texto del repo promete restauracion a un punto en el tiempo" {
  run git -C "$RAIZ" grep -n -i -I -E 'PITR|point[- ]in[- ]time|punto en el tiempo' -- . ':!.superpowers' ':!tests/operacion-continuidad.bats' \
    ':!tests/recuperacion-llaves.bats' ':!tests/vigia.bats'
  [ "$status" -eq 1 ] || { echo "$output"; return 1; }
}

@test "las plantillas advierten que no llevan datos de clientes" {
  grep -q 'sin datos de clientes' "$RAIZ/docs/plantillas/posmortem.md"
  grep -q 'sin datos de clientes' "$RAIZ/docs/plantillas/aviso-brecha.md"
}
```

### Verificación

```bash
# rojo: implementación del padre de 6e95c77; tests en HEAD
# not ok esperado (agregado por 6e95c77): p. ej. «existen las diez secciones con sus encabezados exactos».
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
git checkout 6e95c77^ -- README.md && mv docs/operacion-continuidad.md docs/operacion-continuidad.md.fuera && mv docs/plantillas/aviso-brecha.md docs/plantillas/aviso-brecha.md.fuera && mv docs/plantillas/posmortem.md docs/plantillas/posmortem.md.fuera && test -n "$(git status --short)"
# si esta línea falla: restaura (paso 3), escribe bloqueo.md y PARA; no corras el rojo
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 6 --rojo '~/bin/carga-segura observabilidad-encender-r4-t6 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/operacion-continuidad.bats'
# restaurar y verde
git checkout HEAD -- README.md
mv docs/operacion-continuidad.md.fuera docs/operacion-continuidad.md
mv docs/plantillas/aviso-brecha.md.fuera docs/plantillas/aviso-brecha.md
mv docs/plantillas/posmortem.md.fuera docs/plantillas/posmortem.md
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 6 '~/bin/carga-segura observabilidad-encender-r4-t6 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/operacion-continuidad.bats'
```

Los documentos ya están versionados en HEAD, así que `git grep` los ve en el verde. Commit: ya hecho en `6e95c77`; en r4 NO se repite.

## Tarea 7: lint y suite del carril

Sin código nuevo: corre lint y la suite de lo que toca el carril (los fallos del CI 47285789221 los arreglan las
Tareas 9–11, que corren después). En la Tarea 7 no se corrige nada: anota en reporte.md lo que
salga (también lo de fuera del carril, p. ej. `tests/multi-servidor.bats`, cuya línea base mueve `respaldos-encender`).
Si sale distinto de 0, la compuerta rechaza sin revisión (`comprobar-entrega.sh:143-167`): copia los `not ok` y los
hallazgos de lint a reporte.md, escribe `bloqueo.md` con la Tarea 7 y el test o archivo, sigue con las tareas
independientes y no toques el código.

### Verificación

```bash
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 7 '~/bin/carga-segura observabilidad-encender-r4-t7 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck scripts/chequeo-externo.sh scripts/chequeo-externo-instalar.sh scripts/monitoreo-listo.sh tests/stubs/chequeo-curl tests/fixtures/chequeo-externo/instalar-recursivo.sh'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 7 '~/bin/carga-segura observabilidad-encender-r4-t7b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s group_vars/contabo/vars.yml roles/tenants_host roles/respaldos/defaults'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 7 '~/bin/carga-segura observabilidad-encender-r4-t7c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^sudoers: solo los scripts fijos" tests/chequeo-externo.bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats tests/operacion-continuidad.bats tests/monitoreo-listo.bats tests/monitoreo.bats tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats tests/documentacion-desfasada.bats'
```

### Verificación final

La comprobación de alcance (`git show …`) es local y liviana, no está en la lista prohibida del anexo; se registra
en `final` antes de los dos escáneres.

Comprobación liviana del alcance, **acotada a los 7 commits de este carril** (los de `recuperacion-llaves` y
`vigia-externo` no cuentan); todo encadenado con `&&`, cada `!` niega solo su tubería:

```bash
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final '! git show --name-only --format= 2c0f8b4 4d3b150 200be3d 5abde96 3b2800f 6e95c77 9325496 | grep -E "secretos\.sops\.yaml|(^|/)\.env($|\.)|\.env$|\.agekey$|\.pem$|\.key$|\.psk$|CARGA[_]MAX" && ! git show --format= 2c0f8b4 4d3b150 200be3d 5abde96 3b2800f 6e95c77 9325496 -- . ":!.superpowers" | grep -E "^\+.*CARGA[_]MAX"'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final 'test -z "$(git status --short -- . ":!.superpowers")"'
```

La segunda línea exige el árbol limpio (sin `.fuera` ni archivos de un rojo sin restaurar) antes de los escáneres.

Aparte, sin registrarlo como verificación: `git diff --stat 3287e19...HEAD -- . ':!.superpowers'` (para el reporte).

Después, exactamente estos tres (cada escáner con su espera de `carga-segura` delante, fuera del bloque; las cadenas
registradas no cambian):

```
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final 'red-team-fuzzer .'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final 'P=84 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

- El tercero lo corre el arquitecto después de empujar la rama (PR #84 ya abierto; r4 corrige el comando de r3,
  que llamaba a `gh pr view` sin número ni repo correcto). Exige `headRefOid` = HEAD y los tres jobs en `pass` por nombre exacto. El constructor **nunca** registra esa
  línea, ni siquiera con el CI de vuelta (`anexo-coordinador.md:41-43`); solo corre los dos escáneres.
- Si un escáner sale distinto de 0: copia sus hallazgos (archivo:línea, sin valores) a reporte.md, escribe `bloqueo.md`
  con «final / <escáner>», no toques código ni tests y no lo repitas con otro comando.
- `universal-pattern-detector` solo analiza `.php/.ts/.js/.py` y excluye `tests/`: **no cubre nada de este diff** (bash,
  YAML, Jinja y Markdown). Se registra porque la compuerta lo exige, pero reporte.md anota cuántos archivos analizó y
  que su salida 0 no es evidencia de «sin hallazgos» para esta rama.
- La suite completa de bats y los linters del repo entero los corre el CI del PR (job Tests); en local solo los archivos de este plan.


Commit (solo si hubo correcciones dentro de los archivos de este plan): `git -c core.fsmonitor=false commit --only -m "<mensaje en español>" -- <rutas corregidas>`.

## Tarea 8: el instalador termina y no se llama a sí mismo (incidente de la ronda 1)

Pedido del coordinador (2-dic). En la ronda 1, comillas invertidas dentro del heredoc sin comillas de `comandos()` se
ejecutaron como sustitución de comando y `scripts/chequeo-externo-instalar.sh` se llamó a sí mismo sin fin (carga ~53).

Al final de `tests/chequeo-externo.bats` (ya en HEAD; usa la `$I` ya definida en la línea 10) está exactamente esto:

```bash
# Sonda: copia el instalador como real.sh junto a un envoltorio con su nombre que cuenta llamadas; cualquier
# autollamada (relativa desde la raíz o por $AQUI) pasa por el envoltorio. timeout 30 corta una recursión.
sonda_instalador() { # <script a probar> <subcomando>
  local d="$BATS_TEST_TMPDIR/sonda"
  rm -rf "$d"; mkdir -p "$d/scripts" "$BATS_TEST_TMPDIR/home"; : >"$BATS_TEST_TMPDIR/llamadas"
  cp "$RAIZ/scripts/chequeo-externo.sh" "$RAIZ/scripts/chequeo-externo.objetivos" "$d/scripts/"
  cp "$1" "$d/scripts/real.sh"
  printf '#!/usr/bin/env bash\necho x >>"%s/llamadas"\nexec "%s/scripts/real.sh" "$@"\n' \
    "$BATS_TEST_TMPDIR" "$d" >"$d/scripts/chequeo-externo-instalar.sh"
  chmod +x "$d/scripts/"*.sh
  (cd "$d" && HOME="$BATS_TEST_TMPDIR/home" timeout 30 "$d/scripts/chequeo-externo-instalar.sh" "$2" >/dev/null)
}

@test "instalador: comandos e instalar terminan en 30 s y no se llaman a sí mismos" {
  local a
  for a in comandos instalar; do
    run sonda_instalador "$I" "$a"
    [ "$status" -eq 0 ] || { echo "$a: status=$status"; false; }
    [ "$(wc -l <"$BATS_TEST_TMPDIR/llamadas")" -eq 1 ] || { echo "$a: $(wc -l <"$BATS_TEST_TMPDIR/llamadas") llamadas"; false; }
  done
  # Sin comillas invertidas en el instalador: el texto de los heredocs va con <<'EOF' o sin `.
  run grep -n '`' "$I"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
}

@test "instalador: la sonda detecta un instalador que se llama a sí mismo" {
  run sonda_instalador "$RAIZ/tests/fixtures/chequeo-externo/instalar-recursivo.sh" comandos
  [ "$(wc -l <"$BATS_TEST_TMPDIR/llamadas")" -gt 1 ]
}
```

Y `tests/fixtures/chequeo-externo/instalar-recursivo.sh` (0755, ya en HEAD) reproduce el fallo acotado a 3 niveles:

```bash
#!/usr/bin/env bash
# Reproduce el fallo de la ronda 1 de observabilidad-encender (el instalador se llama a sí mismo), acotado a 3
# niveles para no repetir la bomba de procesos. Solo lo usa tests/chequeo-externo.bats.
n=${RECURSION_NIVEL:-0}
if ((n < 3)); then
  RECURSION_NIVEL=$((n + 1)) "$(dirname "${BASH_SOURCE[0]}")/chequeo-externo-instalar.sh" "$@"
fi
exit 0
```

Los tests y el fixture ya están commiteados en `9325496` (primer padre del HEAD de r4, `f0674a6`). Un solo procedimiento (crítica, objeción 7): rojo =
fixture fuera del árbol y `scripts/chequeo-externo-instalar.sh` del padre `9325496^`; restaurar ambos. `9325496` no
toca el instalador (`git show --stat 9325496`: solo `tests/chequeo-externo.bats` y el fixture), así que su checkout al
padre deja el mismo contenido que HEAD: el rojo lo da el segundo test, que no encuentra el fixture.

```bash
# rojo; not ok esperado (agregado por 9325496): «instalador: la sonda detecta un instalador que se llama a sí mismo»
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
test "$(git show 9325496^:scripts/chequeo-externo-instalar.sh | grep -c '`')" = 0
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
git checkout 9325496^ -- scripts/chequeo-externo-instalar.sh && mv tests/fixtures/chequeo-externo/instalar-recursivo.sh tests/fixtures/chequeo-externo/instalar-recursivo.sh.fuera && test -n "$(git status --short)"
# si esta línea falla: restaura (paso 3), escribe bloqueo.md y PARA; no corras el rojo
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 8 --rojo '~/bin/carga-segura observabilidad-encender-r4-t8 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "instalador: " tests/chequeo-externo.bats'
# restaurar y verde
git checkout HEAD -- scripts/chequeo-externo-instalar.sh
mv tests/fixtures/chequeo-externo/instalar-recursivo.sh.fuera tests/fixtures/chequeo-externo/instalar-recursivo.sh
test -z "$(git status --short)"
# si falla: escribe bloqueo.md y PARA, sin restaurar nada
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 8 '~/bin/carga-segura observabilidad-encender-r4-t8 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "instalador: " tests/chequeo-externo.bats'
```

El rojo debe salir distinto de 0 y el verde 0. Si el verde falla, aplica la regla de la cabecera («Un verde
que sale distinto de 0»): `not ok` a reporte.md, `bloqueo.md` con la tarea y el test, y nunca toques el test ni el código. Commit: ya hecho en `9325496`; en r4 NO se repite.


Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic): «skipping» no vale para ninguno.

## Tarea 9: las líneas base de `vars.yml` de contabo admiten los tres interruptores de Kuma (CI 737 y 1310)

Archivos: `tests/hefesto-islas.bats`, `tests/multi-servidor.bats` (solo tests; ningún archivo de producción). Un commit.

Diagnóstico (verificado en `f0674a6`, 4-dic): `5abde96` (Tarea 4) agregó a `group_vars/contabo/vars.yml:143-145`
`monitoreo_activo: false`, `monitoreo_latido_activo: false` y `monitoreo_digest_verificado: false` (Decisión 3: Kuma
apagado en el repo). Dos tests fijan, con lista cerrada, las claves que `vars.yml` de contabo puede tener de más:

- `tests/hefesto-islas.bats:157` «migración: islas_lista después …»: el conjunto `nuevas` de `:177` solo admite
  `islas_firma_saltar` y el `assert` de `:178` (CI: `:182` es la línea de `[ "$status" -eq 0 ]`) falla con
  `['islas_firma_saltar', 'monitoreo_activo', 'monitoreo_digest_verificado', 'monitoreo_latido_activo']`.
- `tests/multi-servidor.bats:57` «sin SERVIDOR, vmi3479100 resuelve …»: el dict `nuevas` (`:78-122`) no los fija y el
  `print` de `:159` (antes del `assert` de `:160`) imprime `sobran ['monitoreo_activo', 'monitoreo_digest_verificado', 'monitoreo_latido_activo']`
  (CI: `:162`).

Arreglo: agregar los tres nombres al conjunto cerrado (y actualizar su comentario de `:175-176`) y fijar los tres en
`False` en `nuevas` de `multi-servidor.bats` (así un `true` en el repo vuelve a romper el test: lo enciende César en
producción, nunca el repo). El guion aplica estos reemplazos exactos con `python3` (cada texto viejo 1 vez; si ya está
el nuevo, no hace nada):

`tests/hefesto-islas.bats`, texto viejo (aparece exactamente 1 vez en `f0674a6`):

````text
# Claves que los carriles posteriores agregaron a vars.yml (lista cerrada): la excepción de firma de
# desplegar-firma-canales. Todo lo demás sigue idéntico a a318168.
nuevas = {"islas_firma_saltar"}
````

pasa a:

````text
# Claves que los carriles posteriores agregaron a vars.yml (lista cerrada): la excepción de firma de
# desplegar-firma-canales y los tres interruptores de Uptime Kuma de observabilidad-encender (apagados; los enciende
# César). Todo lo demás sigue idéntico a a318168.
nuevas = {"islas_firma_saltar", "monitoreo_activo", "monitoreo_latido_activo", "monitoreo_digest_verificado"}
````

`tests/multi-servidor.bats`, texto viejo (aparece exactamente 1 vez en `f0674a6`):

````text
"vps_cpus": 0, "vps_memoria_gib": 0, "r2_gb_mensual": 0}}
# Nuevas legítimas
````

pasa a:

````text
"vps_cpus": 0, "vps_memoria_gib": 0, "r2_gb_mensual": 0},
          # Uptime Kuma (observabilidad-encender): apagado, lo enciende César.
          "monitoreo_activo": False, "monitoreo_latido_activo": False, "monitoreo_digest_verificado": False}
# Nuevas legítimas
````

Verificación (rojo en `f0674a6`, antes del cambio; verdes después):

```bash
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 --rojo '~/bin/carga-segura observabilidad-encender-r4-t9 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "islas_lista despu|^sin SERVIDOR, vmi3479100 resuelve" tests/hefesto-islas.bats tests/multi-servidor.bats'
# not ok esperados: «migración: islas_lista después (islas-lista y Ansible) …» y «sin SERVIDOR, vmi3479100 resuelve …»
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 '~/bin/carga-segura observabilidad-encender-r4-t9 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "islas_lista despu|^sin SERVIDOR, vmi3479100 resuelve" tests/hefesto-islas.bats tests/multi-servidor.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 '~/bin/carga-segura observabilidad-encender-r4-t9b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/multi-servidor.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 '~/bin/carga-segura observabilidad-encender-r4-t9c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^barrido: " tests/hefesto-islas.bats'
```

El tercer verde excluye solo «barrido: …» (test 738), que es el rojo de la Tarea 10; el archivo entero va en el verde
de la Tarea 10. Commit: `git -c core.fsmonitor=false commit --only -m "tests: las líneas base de vars.yml de contabo admiten los tres interruptores de Kuma, apagados" -- tests/hefesto-islas.bats tests/multi-servidor.bats`.

## Tarea 10: `deriva-solo-aviso.bats` y `monitoreo-listo.bats` leen `vars.yml` de contabo por `vars_contabo` (CI 738)

Archivos: `tests/deriva-solo-aviso.bats` y `tests/monitoreo-listo.bats` (solo tests). Un commit.

Diagnóstico (verificado en `f0674a6`, 4-dic): el barrido `tests/hefesto-islas.bats:186` toma los `tests/*.bats` que
nombran `islas_lista` o `group_vars/contabo/vars.yml` y no estaban en la base `a318168`; a cada uno que nombre la ruta
le exige (`:199-203`) estar en la lista cerrada `mixtos` (`:197`), usar `"$(vars_contabo)"` y leer `v["islas_lista"]`
exactamente una vez. `tests/deriva-solo-aviso.bats:29` (de `3b2800f`) nombra la ruta solo para comprobar una
ausencia: `! grep -q 'tenants_host_deriva_solo_aviso_activo' "$RAIZ/group_vars/contabo/vars.yml"`, y el barrido falla
en `:201` con `sin clasificar: deriva-solo-aviso.bats`.

**El CI muestra solo el primer archivo** (el bucle corta en el primer `false`). Simulado el bucle en local (4-dic,
`f0674a6`): de los archivos nuevos que nombran la ruta, `islas-canales-rol.bats` está en `mixtos` y cumple; además de
`deriva-solo-aviso.bats` queda **`tests/monitoreo-listo.bats:66`** (de `5abde96`, Tarea 4: el test de `:63` «contabo:
el repo NO enciende Kuma …» lee `"$RAIZ/group_vars/contabo/vars.yml"`), que haría fallar el barrido con `sin clasificar:
monitoreo-listo.bats` en cuanto se arregle el primero. Los dos se arreglan igual y en el mismo commit.

**Arreglo elegido: el test lee la copia que arma `vars_contabo`** (`tests/ayudante.bash:150-164`: copia de `vars.yml`
de contabo con `islas_lista` armada desde `islas/*.yml`, la misma lectura que usan los tests migrados, que no nombran
la ruta; `tests/hefesto-islas.bats:218-220`). Así los dos archivos dejan de nombrar la ruta y el barrido no los
cuenta (`:200`, `|| continue`), sin tocar la guarda: `mixtos`, sus tres exigencias y las listas de la base quedan
iguales. Se descarta la excepción `solo_grep` en `hefesto-islas.bats` porque abre un hueco por nombre de archivo en una
guarda de lista cerrada. Lo que el test comprueba no se debilita: la copia conserva todas las claves de `vars.yml`
(`yaml.safe_load` + `safe_dump`; solo pierde comentarios, y un comentario no enciende nada), y `v=$(vars_contabo)` más
`[ -s "$v" ]` hacen fallar el test si la copia no se arma (sin eso, `! grep` sobre una ruta vacía pasaría); en
`monitoreo-listo.bats`, `f=$(vars_contabo)` corta el test si falla y `v.get` sobre una copia sin las claves daría `None`,
nunca `False False False`. El rojo por mutación lo prueba: con `tenants_host_deriva_solo_aviso_activo: true` agregado
y `monitoreo_activo: true` en `vars.yml` de contabo, los dos tests cambiados fallan.

`tests/deriva-solo-aviso.bats`, texto viejo (aparece exactamente 1 vez en `f0674a6`):

````text
  [ "$output" = False ]
  ! grep -q 'tenants_host_deriva_solo_aviso_activo' "$RAIZ/group_vars/contabo/vars.yml"
}
````

pasa a:

````text
  [ "$output" = False ]
  # Contabo no la enciende. Se lee la copia de vars.yml de contabo que arma vars_contabo (tests/ayudante.bash), como los
  # demás tests posteriores a la migración de islas; así el barrido de tests/hefesto-islas.bats no lo cuenta como lector
  # sin clasificar. Si vars_contabo falla, el test falla (nunca un grep sobre una ruta vacía).
  local v
  v=$(vars_contabo)
  [ -s "$v" ]
  ! grep -q 'tenants_host_deriva_solo_aviso_activo' "$v"
}
````

`tests/monitoreo-listo.bats`, texto viejo (aparece exactamente 1 vez en `f0674a6`):

````text
@test "contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)" {
  run python3 -I -c 'import sys, yaml; v = yaml.safe_load(open(sys.argv[1]));
print(v.get("monitoreo_activo"), v.get("monitoreo_latido_activo"), v.get("monitoreo_digest_verificado"))' \
    "$RAIZ/group_vars/contabo/vars.yml"
````

pasa a:

````text
@test "contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)" {
  # vars.yml de contabo por vars_contabo (tests/ayudante.bash), como los tests posteriores a la migración de islas;
  # si vars_contabo falla, el test falla.
  local f
  f=$(vars_contabo)
  run python3 -I -c 'import sys, yaml; v = yaml.safe_load(open(sys.argv[1]));
print(v.get("monitoreo_activo"), v.get("monitoreo_latido_activo"), v.get("monitoreo_digest_verificado"))' \
    "$f"
````

Verificación: rojo del barrido en el estado de después de la Tarea 9; cambio; rojo por mutación (se agrega
`tenants_host_deriva_solo_aviso_activo: true` al final de `group_vars/contabo/vars.yml`, se cambia su
`monitoreo_activo: false` por `true`, y se restaura con
`git checkout HEAD -- group_vars/contabo/vars.yml` en el mismo bloque, con `trap`); verdes.

```bash
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 --rojo '~/bin/carga-segura observabilidad-encender-r4-t10 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^barrido: " tests/hefesto-islas.bats'
# not ok esperado: «barrido: los 27 tests de la base …» con «sin clasificar: deriva-solo-aviso.bats»
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 --rojo '~/bin/carga-segura observabilidad-encender-r4-t10b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^por omision la guarda independiente|^contabo: el repo NO enciende Kuma" tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats'
# not ok esperados (con la mutación): «por omision la guarda independiente …» y «contabo: el repo NO enciende Kuma …»
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 '~/bin/carga-segura observabilidad-encender-r4-t10 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^barrido: " tests/hefesto-islas.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 '~/bin/carga-segura observabilidad-encender-r4-t10b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^por omision la guarda independiente|^contabo: el repo NO enciende Kuma" tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 '~/bin/carga-segura observabilidad-encender-r4-t10c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats tests/multi-servidor.bats tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats'
```

El último verde corre enteros `tests/hefesto-islas.bats`, `tests/multi-servidor.bats`, `tests/deriva-solo-aviso.bats`
y `tests/monitoreo-listo.bats` (50 tests; ninguno llama a Docker: los dos primeros solo lo nombran en listas de texto).
Commit: `git -c core.fsmonitor=false commit --only -m "tests: deriva-solo-aviso y monitoreo-listo leen vars.yml de contabo por vars_contabo y el barrido deja de verlos sin clasificar" -- tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats`.

## Tarea 11: yamllint `line-length` en dos comentarios de `recuperacion-llaves` (job Lint)

Archivos: `docs/plantillas/dedicado/vars.yml` (`:5`, 133 > 120, de `347ac50`) y `recuperacion/llaves.ejemplo.yaml`
(`:3`, 125 > 120, de `1c260e7`). Solo comentarios: el YAML resultante es el mismo. Un commit. Ningún test fija esas
líneas (`grep` de «Lo marcado PENDIENTE» y «comprueba los nombres» en `tests/` y `scripts/`: sin resultados, 4-dic).

`docs/plantillas/dedicado/vars.yml`, texto viejo (aparece exactamente 1 vez en `f0674a6`):

````text
# en recuperacion/llaves.sops.yaml), nunca con la de Contabo ni la del ensayo. Lo marcado PENDIENTE se ajusta antes del primer apply.
````

pasa a:

````text
# en recuperacion/llaves.sops.yaml), nunca con la de Contabo ni la del ensayo.
# Lo marcado PENDIENTE se ajusta antes del primer apply.
````

`recuperacion/llaves.ejemplo.yaml`, texto viejo (aparece exactamente 1 vez en `f0674a6`):

````text
# (o sops edit sobre un archivo nuevo) y carga cada valor dentro del editor. `make recuperacion-listo` comprueba los nombres.
````

pasa a:

````text
# (o sops edit sobre un archivo nuevo) y carga cada valor dentro del editor.
# `make recuperacion-listo` comprueba los nombres.
````

Verificación (el `PATH` pone `~/.local/bin` primero: `yamllint` y `ansible-lint` de pipx; el CI corre los tres
pasos del job «Lint (yamllint, ansible-lint, shellcheck)», `.github/workflows/ci.yml:162-170`):

```bash
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 11 --rojo '~/bin/carga-segura observabilidad-encender-r4-t11 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml'
# rojo esperado: «line too long» en ./docs/plantillas/dedicado/vars.yml:5 y ./recuperacion/llaves.ejemplo.yaml:3
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 11 '~/bin/carga-segura observabilidad-encender-r4-t11 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml'
```

yamllint solo sobre los dos archivos cambiados; ansible-lint y shellcheck los corre el job Lint del PR (crítica Claude 1, objeción 1). Commit:
`git -c core.fsmonitor=false commit --only -m "yamllint: los comentarios de la plantilla dedicada y del ejemplo de llaves caben en 120 columnas" -- docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml`.

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-observabilidad observabilidad-encender-r4`
sobre el plan sellado: cada bloque `shell` corre con `bash -euo pipefail` en el worktree (con `$S` y `$SLUG`
exportados) y un fallo escribe `bloqueo.md` y PARA todo (reanudable con `--desde K`). En r4 no hay bloques `codigo`:
los cambios de las Tareas 9–11 los aplica un bloque shell con `python3` (reemplazos exactos, idempotentes). Orden:
paso 0, Tareas 1 a 8 (re-evidencia sobre `f0674a6`), Tareas 9, 10 y 11 (rojo, cambio, verdes y commit),
Verificación final local, cierre (3 commits sobre `f0674a6`, árbol limpio).

**Diferencias con el procedimiento en prosa (opción B):**
- Donde el plan dice «bloqueo.md y sigue con la tarea siguiente» por un fallo de `verificar.sh` (verde distinto de 0,
  escáner con hallazgos, salidas 64/65/75), el guion PARA: `construir-b.py` escribe `bloqueo.md` y no sigue. El
  arquitecto decide si reanuda con `--desde`.
- Se modelan con `if` y se sigue, como exige el plan: (1) rutas `M`/`A` del commit que no coinciden con el checkout/`mv`
  (se anota en `bloqueo.md` y `reporte.md`, la tarea queda sin rojo ni verde y el bloque sale 0); (2) Tarea 5 con
  diferencia de conteos distinta de 1 (igual); (3) `verificar.sh --rojo` que sale 1 con la última línea
  `### VERIFICAR fin tarea=N rojo=1 exit=0` = rojo no probatorio, se anota y se sigue. Cualquier otra salida del rojo
  restaura y PARA.
- La restauración del paso 3 va en el mismo bloque que el rojo, con `trap restaurar EXIT` desde el checkout del rojo:
  si algo corta el bloque, el árbol se restaura antes de salir.
- Sin timeout: `construir-b.py` no pone tope a los bloques. La regla «el timeout cortó la espera: repítela» no aplica;
  la de la cuenta de la Tarea 5 sí se modela: cada `bats --count` vía carga-segura captura su retorno, anota el corte en
  reporte.md y se repite hasta 3 intentos antes de validar los conteos (tras 3 cortes: bloqueo.md y PARA). Un scope `cz-observabilidad-encender-r4-*` que quede tras un corte lo revisa el
  arquitecto antes de `--desde`.
- `bloqueo.md` y `reporte.md` los anexa el guion; nunca se commitean.
- Tareas 9–11: un rojo que pasa hace salir 1 a `verificar.sh --rojo` y el guion PARA (sin «rojo no probatorio» en
  tareas nuevas). Si el rojo falla pero sin todo lo esperado, se anota en reporte.md y sigue (lo juzga la revisión).
- Los rojos de las Tareas 1–8 capturan la salida de `verificar.sh --rojo` con `set +e` / `rc=$?` / `set -e` alrededor
  de la línea literal (antes `|| rc=$?`, que no quedaba literal en el plan).
- Regla 0 del formato: toda cadena `a && b` termina en `|| exit 1` o va como condición de un `if`; los bloques de
  tarea llevan `# no reanudable: …` con lo que hay que comprobar a mano antes de `--desde`.

```guion tarea=0 fase=shell
R=".superpowers/minimax/$SLUG/reporte.md"
/home/cesar/Dev/scripts/sesion estado .
git status
git log --oneline -3
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "${BASH_MAX_TIMEOUT_MS:-0}" -ge 3600000
test "$(git rev-parse HEAD)" = f0674a6d3015255bc1455b212c1a881e5fcaeab1
test "$(git rev-parse HEAD^1)" = 93254965ec511725e2b42c4df14ab5a518156e07
git merge-base --is-ancestor 65f0bbe44b0012ffdaa4134deba36e7ff441ad5c HEAD
if git rev-parse -q --verify MERGE_HEAD > /dev/null; then echo "merge en curso: PROHIBIDO en r4" >&2; exit 1; fi
test -z "$(git status --short)"
printf '# reporte r4 (opción B)\nansible: %s\n' "$(env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-playbook --version | sed -n 1p)" >> "$R"
```

```guion tarea=1 fase=shell
# no reanudable: si este bloque se cortó, antes de `--desde` comprobar a mano `git status --short` vacío y sin `*.fuera`
# (si no: `git checkout HEAD -- scripts/chequeo-externo.sh README.md docs/runbook-v6-doctor-gw.md` y devolver cada `*.fuera`); reanudar repite el rojo y el verde de la Tarea 1
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 1 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
# paso 0: rutas del commit fuera de tests/ contra las listas del checkout y del mv (con las exclusiones del plan)
git show --name-status --format= 2c0f8b4 -- . ':!tests/' | tee -a "$R"
ns=$(git show --name-status --format= 2c0f8b4 -- . ':!tests/')
m_real=$(awk '$1=="M"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
a_real=$(awk '$1=="A"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
o_real=$(awk 'NF && $1!="M" && $1!="A"' <<< "$ns")
m_esp=$(printf '%s\n' README.md docs/runbook-v6-doctor-gw.md scripts/chequeo-externo-instalar.sh scripts/chequeo-externo.sh | sed '/^$/d' | sort | tr '\n' ' ')
a_esp=$(printf '%s\n' scripts/chequeo-externo.objetivos | sed '/^$/d' | sort | tr '\n' ' ')
if [ "$m_real" != "$m_esp" ] || [ "$a_real" != "$a_esp" ] || [ -n "$o_real" ]; then
  printf 'Tarea 1: rutas de 2c0f8b4 no coinciden (M=%s A=%s otras=%s; esperado M=%s A=%s). Sin rojo ni verde; queda sin verde.\n' "$m_real" "$a_real" "$o_real" "$m_esp" "$a_esp" | tee -a "$B" >> "$R"
  exit 0
fi
# tests agregados y archivos de test modificados por 2c0f8b4
git show --format= 2c0f8b4 -- tests/ | { grep -E '^\+@test' || test $? = 1; } >> "$R"
git show --stat --format= 2c0f8b4 -- tests/ >> "$R"
nombres=$(git show --format= 2c0f8b4 -- tests/ | { grep -E '^\+@test' || test $? = 1; } | sed -E 's/^\+@test "(.*)" \{$/\1/')
# rojo: restauración garantizada (trap) desde aquí hasta el paso 3; la cadena checkout && mv && test va como
# condición de un `if !` (regla 0: su fallo no puede pasar de largo)
restaurar() { git checkout HEAD -- scripts/chequeo-externo.sh README.md docs/runbook-v6-doctor-gw.md; if [ -e scripts/chequeo-externo.objetivos.fuera ]; then mv scripts/chequeo-externo.objetivos.fuera scripts/chequeo-externo.objetivos; fi; }
trap restaurar EXIT
if ! { git checkout 2c0f8b4^ -- scripts/chequeo-externo.sh README.md docs/runbook-v6-doctor-gw.md && mv scripts/chequeo-externo.objetivos scripts/chequeo-externo.objetivos.fuera && test -n "$(git status --short)"; }; then
  restaurar; trap - EXIT
  test -z "$(git status --short)"
  echo "Tarea 1: falló el checkout/mv del rojo; árbol restaurado" | tee -a "$B" >> "$R"
  exit 1
fi
~/bin/carga-segura observabilidad-encender-r4-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 1 --rojo '~/bin/carga-segura observabilidad-encender-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats tests/documentacion-desfasada.bats'
rc=$?
set -e
# paso 3: restaurar siempre, antes de decidir nada
restaurar; trap - EXIT
test -z "$(git status --short)"
if [ "$rc" -eq 0 ]; then
  :
elif [ "$rc" -eq 1 ] && tail -n 1 "$V" | grep -qE '^### VERIFICAR fin tarea=1 rojo=1 exit=0$'; then
  echo "Tarea 1: rojo no probatorio (el comando pasó; el rojo salió 1)" >> "$R"
else
  echo "Tarea 1: el rojo salió $rc" | tee -a "$B" >> "$R"
  exit "$rc"
fi
noks=$(ultimo_bloque | { grep -E '^not ok ' || test $? = 1; })
printf '%s\n' "$noks" >> "$R"
prob=0
while IFS= read -r l; do
  [ -n "$l" ] || continue
  t=${l#not ok }; t=${t#* }
  if grep -qxF -- "$t" <<< "$nombres"; then prob=1; echo "probatorio: $t" >> "$R"; fi
done <<< "$noks"
if [ "$prob" -eq 0 ]; then echo "Tarea 1: rojo no probatorio: ningún not ok cumple (a) ni (b)" >> "$R"; fi
# verde
test -z "$(git status --short)"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 1 '~/bin/carga-segura observabilidad-encender-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats tests/documentacion-desfasada.bats'
```

```guion tarea=2 fase=shell
# no reanudable: si este bloque se cortó, antes de `--desde` comprobar a mano `git status --short` vacío y sin `*.fuera`
# (si no: `git checkout HEAD -- scripts/chequeo-externo.sh README.md` y devolver cada `*.fuera`); reanudar repite el rojo y el verde de la Tarea 2
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 2 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
# paso 0: rutas del commit fuera de tests/ contra las listas del checkout y del mv (con las exclusiones del plan)
git show --name-status --format= 4d3b150 -- . ':!tests/' | tee -a "$R"
ns=$(git show --name-status --format= 4d3b150 -- . ':!tests/')
m_real=$(awk '$1=="M"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
a_real=$(awk '$1=="A"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
o_real=$(awk 'NF && $1!="M" && $1!="A"' <<< "$ns")
m_esp=$(printf '%s\n' README.md scripts/chequeo-externo-instalar.sh scripts/chequeo-externo.sh | sed '/^$/d' | sort | tr '\n' ' ')
a_esp=$(printf '%s\n'  | sed '/^$/d' | sort | tr '\n' ' ')
if [ "$m_real" != "$m_esp" ] || [ "$a_real" != "$a_esp" ] || [ -n "$o_real" ]; then
  printf 'Tarea 2: rutas de 4d3b150 no coinciden (M=%s A=%s otras=%s; esperado M=%s A=%s). Sin rojo ni verde; queda sin verde.\n' "$m_real" "$a_real" "$o_real" "$m_esp" "$a_esp" | tee -a "$B" >> "$R"
  exit 0
fi
# tests agregados y archivos de test modificados por 4d3b150
git show --format= 4d3b150 -- tests/ | { grep -E '^\+@test' || test $? = 1; } >> "$R"
git show --stat --format= 4d3b150 -- tests/ >> "$R"
nombres=$(git show --format= 4d3b150 -- tests/ | { grep -E '^\+@test' || test $? = 1; } | sed -E 's/^\+@test "(.*)" \{$/\1/')
# rojo: restauración garantizada (trap) desde aquí hasta el paso 3; la cadena checkout && mv && test va como
# condición de un `if !` (regla 0: su fallo no puede pasar de largo)
restaurar() { git checkout HEAD -- scripts/chequeo-externo.sh README.md; }
trap restaurar EXIT
if ! { git checkout 4d3b150^ -- scripts/chequeo-externo.sh README.md && test -n "$(git status --short)"; }; then
  restaurar; trap - EXIT
  test -z "$(git status --short)"
  echo "Tarea 2: falló el checkout/mv del rojo; árbol restaurado" | tee -a "$B" >> "$R"
  exit 1
fi
~/bin/carga-segura observabilidad-encender-r4-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 2 --rojo '~/bin/carga-segura observabilidad-encender-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats'
rc=$?
set -e
# paso 3: restaurar siempre, antes de decidir nada
restaurar; trap - EXIT
test -z "$(git status --short)"
if [ "$rc" -eq 0 ]; then
  :
elif [ "$rc" -eq 1 ] && tail -n 1 "$V" | grep -qE '^### VERIFICAR fin tarea=2 rojo=1 exit=0$'; then
  echo "Tarea 2: rojo no probatorio (el comando pasó; el rojo salió 1)" >> "$R"
else
  echo "Tarea 2: el rojo salió $rc" | tee -a "$B" >> "$R"
  exit "$rc"
fi
noks=$(ultimo_bloque | { grep -E '^not ok ' || test $? = 1; })
printf '%s\n' "$noks" >> "$R"
prob=0
while IFS= read -r l; do
  [ -n "$l" ] || continue
  t=${l#not ok }; t=${t#* }
  if grep -qxF -- "$t" <<< "$nombres"; then prob=1; echo "probatorio: $t" >> "$R"; fi
done <<< "$noks"
if [ "$prob" -eq 0 ]; then echo "Tarea 2: rojo no probatorio: ningún not ok cumple (a) ni (b)" >> "$R"; fi
# verde
test -z "$(git status --short)"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 2 '~/bin/carga-segura observabilidad-encender-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/chequeo-externo.bats'
```

```guion tarea=3 fase=shell
# no reanudable: si este bloque se cortó, antes de `--desde` comprobar a mano `git status --short` vacío y sin `*.fuera`
# (si no: `git checkout HEAD -- roles/respaldos/defaults/main.yml roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 README.md docs/dominio-hefesto-studio.md` y devolver cada `*.fuera`); reanudar repite el rojo y el verde de la Tarea 3
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 3 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
# paso 0: rutas del commit fuera de tests/ contra las listas del checkout y del mv (con las exclusiones del plan)
git show --name-status --format= 200be3d -- . ':!tests/' | tee -a "$R"
ns=$(git show --name-status --format= 200be3d -- . ':!tests/')
m_real=$(awk '$1=="M"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
a_real=$(awk '$1=="A"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
o_real=$(awk 'NF && $1!="M" && $1!="A"' <<< "$ns")
m_esp=$(printf '%s\n' README.md docs/dominio-hefesto-studio.md roles/respaldos/defaults/main.yml roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 | sed '/^$/d' | sort | tr '\n' ' ')
a_esp=$(printf '%s\n'  | sed '/^$/d' | sort | tr '\n' ' ')
if [ "$m_real" != "$m_esp" ] || [ "$a_real" != "$a_esp" ] || [ -n "$o_real" ]; then
  printf 'Tarea 3: rutas de 200be3d no coinciden (M=%s A=%s otras=%s; esperado M=%s A=%s). Sin rojo ni verde; queda sin verde.\n' "$m_real" "$a_real" "$o_real" "$m_esp" "$a_esp" | tee -a "$B" >> "$R"
  exit 0
fi
# tests agregados y archivos de test modificados por 200be3d
git show --format= 200be3d -- tests/ | { grep -E '^\+@test' || test $? = 1; } >> "$R"
git show --stat --format= 200be3d -- tests/ >> "$R"
nombres=$(git show --format= 200be3d -- tests/ | { grep -E '^\+@test' || test $? = 1; } | sed -E 's/^\+@test "(.*)" \{$/\1/')
nombres="$nombres"$'\n'"$(git show --format= 200be3d -- tests/respaldos.bats tests/respaldos-rol.bats | { grep -E '^[+-]@test' || test $? = 1; } | sed -E 's/^[+-]@test "(.*)" \{$/\1/')"
# rojo: restauración garantizada (trap) desde aquí hasta el paso 3; la cadena checkout && mv && test va como
# condición de un `if !` (regla 0: su fallo no puede pasar de largo)
restaurar() { git checkout HEAD -- roles/respaldos/defaults/main.yml roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 README.md docs/dominio-hefesto-studio.md; }
trap restaurar EXIT
if ! { git checkout 200be3d^ -- roles/respaldos/defaults/main.yml roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 README.md docs/dominio-hefesto-studio.md && test -n "$(git status --short)"; }; then
  restaurar; trap - EXIT
  test -z "$(git status --short)"
  echo "Tarea 3: falló el checkout/mv del rojo; árbol restaurado" | tee -a "$B" >> "$R"
  exit 1
fi
~/bin/carga-segura observabilidad-encender-r4-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 3 --rojo '~/bin/carga-segura observabilidad-encender-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats'
rc=$?
set -e
# paso 3: restaurar siempre, antes de decidir nada
restaurar; trap - EXIT
test -z "$(git status --short)"
if [ "$rc" -eq 0 ]; then
  :
elif [ "$rc" -eq 1 ] && tail -n 1 "$V" | grep -qE '^### VERIFICAR fin tarea=3 rojo=1 exit=0$'; then
  echo "Tarea 3: rojo no probatorio (el comando pasó; el rojo salió 1)" >> "$R"
else
  echo "Tarea 3: el rojo salió $rc" | tee -a "$B" >> "$R"
  exit "$rc"
fi
noks=$(ultimo_bloque | { grep -E '^not ok ' || test $? = 1; })
printf '%s\n' "$noks" >> "$R"
prob=0
while IFS= read -r l; do
  [ -n "$l" ] || continue
  t=${l#not ok }; t=${t#* }
  if grep -qxF -- "$t" <<< "$nombres"; then prob=1; echo "probatorio: $t" >> "$R"; fi
done <<< "$noks"
if [ "$prob" -eq 0 ]; then echo "Tarea 3: rojo no probatorio: ningún not ok cumple (a) ni (b)" >> "$R"; fi
# verde
test -z "$(git status --short)"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 3 '~/bin/carga-segura observabilidad-encender-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats'
```

```guion tarea=4 fase=shell
# no reanudable: si este bloque se cortó, antes de `--desde` comprobar a mano `git status --short` vacío y sin `*.fuera`
# (si no: `git checkout HEAD -- Makefile README.md group_vars/contabo/vars.yml roles/monitoreo/defaults/main.yml roles/monitoreo/tasks/validar.yml` y devolver cada `*.fuera`); reanudar repite el rojo y el verde de la Tarea 4
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 4 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
# paso 0: rutas del commit fuera de tests/ contra las listas del checkout y del mv (con las exclusiones del plan)
git show --name-status --format= 5abde96 -- . ':!tests/' | tee -a "$R"
ns=$(git show --name-status --format= 5abde96 -- . ':!tests/')
m_real=$(awk '$1=="M"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
a_real=$(awk '$1=="A"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
o_real=$(awk 'NF && $1!="M" && $1!="A"' <<< "$ns")
m_esp=$(printf '%s\n' Makefile README.md group_vars/contabo/vars.yml roles/monitoreo/defaults/main.yml roles/monitoreo/tasks/validar.yml | sed '/^$/d' | sort | tr '\n' ' ')
a_esp=$(printf '%s\n' scripts/monitoreo-listo.sh | sed '/^$/d' | sort | tr '\n' ' ')
if [ "$m_real" != "$m_esp" ] || [ "$a_real" != "$a_esp" ] || [ -n "$o_real" ]; then
  printf 'Tarea 4: rutas de 5abde96 no coinciden (M=%s A=%s otras=%s; esperado M=%s A=%s). Sin rojo ni verde; queda sin verde.\n' "$m_real" "$a_real" "$o_real" "$m_esp" "$a_esp" | tee -a "$B" >> "$R"
  exit 0
fi
# tests agregados y archivos de test modificados por 5abde96
git show --format= 5abde96 -- tests/ | { grep -E '^\+@test' || test $? = 1; } >> "$R"
git show --stat --format= 5abde96 -- tests/ >> "$R"
nombres=$(git show --format= 5abde96 -- tests/ | { grep -E '^\+@test' || test $? = 1; } | sed -E 's/^\+@test "(.*)" \{$/\1/')
# rojo: restauración garantizada (trap) desde aquí hasta el paso 3; la cadena checkout && mv && test va como
# condición de un `if !` (regla 0: su fallo no puede pasar de largo)
restaurar() { git checkout HEAD -- Makefile README.md group_vars/contabo/vars.yml roles/monitoreo/defaults/main.yml roles/monitoreo/tasks/validar.yml; if [ -e scripts/monitoreo-listo.sh.fuera ]; then mv scripts/monitoreo-listo.sh.fuera scripts/monitoreo-listo.sh; fi; }
trap restaurar EXIT
if ! { git checkout 5abde96^ -- Makefile README.md group_vars/contabo/vars.yml roles/monitoreo/defaults/main.yml roles/monitoreo/tasks/validar.yml && mv scripts/monitoreo-listo.sh scripts/monitoreo-listo.sh.fuera && test -n "$(git status --short)"; }; then
  restaurar; trap - EXIT
  test -z "$(git status --short)"
  echo "Tarea 4: falló el checkout/mv del rojo; árbol restaurado" | tee -a "$B" >> "$R"
  exit 1
fi
~/bin/carga-segura observabilidad-encender-r4-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 4 --rojo '~/bin/carga-segura observabilidad-encender-r4-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/monitoreo-listo.bats tests/monitoreo.bats'
rc=$?
set -e
# paso 3: restaurar siempre, antes de decidir nada
restaurar; trap - EXIT
test -z "$(git status --short)"
if [ "$rc" -eq 0 ]; then
  :
elif [ "$rc" -eq 1 ] && tail -n 1 "$V" | grep -qE '^### VERIFICAR fin tarea=4 rojo=1 exit=0$'; then
  echo "Tarea 4: rojo no probatorio (el comando pasó; el rojo salió 1)" >> "$R"
else
  echo "Tarea 4: el rojo salió $rc" | tee -a "$B" >> "$R"
  exit "$rc"
fi
noks=$(ultimo_bloque | { grep -E '^not ok ' || test $? = 1; })
printf '%s\n' "$noks" >> "$R"
prob=0
while IFS= read -r l; do
  [ -n "$l" ] || continue
  t=${l#not ok }; t=${t#* }
  if grep -qxF -- "$t" <<< "$nombres"; then prob=1; echo "probatorio: $t" >> "$R"; fi
done <<< "$noks"
if [ "$prob" -eq 0 ]; then echo "Tarea 4: rojo no probatorio: ningún not ok cumple (a) ni (b)" >> "$R"; fi
# verde
test -z "$(git status --short)"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 4 '~/bin/carga-segura observabilidad-encender-r4-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/monitoreo-listo.bats tests/monitoreo.bats'
```

```guion tarea=5 fase=shell
# no reanudable: si este bloque se cortó, antes de `--desde` comprobar a mano `git status --short` vacío y sin `*.fuera`
# (si no: `git checkout HEAD -- README.md roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva roles/tenants_host/handlers/main.yml roles/tenants_host/tasks/main.yml roles/tenants_host/templates/deriva.conf.j2` y devolver cada `*.fuera`); reanudar repite el rojo y el verde de la Tarea 5
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 5 (r4, opción B)\n' >> "$R"
# conteos antes del rojo (vía carga-segura); diferencia exactamente 1 o se salta la Tarea 5
# un corte de carga-segura no aborta el bloque: se captura el retorno, se anota en reporte.md y se repite (hasta 3 intentos)
contar() {  # $1 = etiqueta; el resto, argumentos extra de bats --count
  local et=$1 i out rc; shift
  for i in 1 2 3; do
    if out=$(~/bin/carga-segura observabilidad-encender-r4-cuenta -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count "$@" tests/tenants-host.bats | tail -n 1); then
      printf '%s\n' "$out"; return 0
    else
      rc=$?
    fi
    echo "Tarea 5: cuenta $et cortada (intento $i de 3, rc=$rc); se repite" >> "$R"
  done
  return 1
}
if ! c1=$(contar sin-filtro); then echo "Tarea 5: cuenta sin filtro cortada 3 veces" | tee -a "$B" >> "$R"; exit 1; fi
if ! c2=$(contar con-filtro --negative-filter "^sudoers: solo los scripts fijos"); then echo "Tarea 5: cuenta con filtro cortada 3 veces" | tee -a "$B" >> "$R"; exit 1; fi
echo "Tarea 5: bats --count tenants-host = $c1 sin filtro, $c2 con filtro" >> "$R"
[[ $c1 =~ ^[0-9]+$ ]]
[[ $c2 =~ ^[0-9]+$ ]]
if [ $((c1 - c2)) -ne 1 ]; then
  echo "Tarea 5: conteos $c1 y $c2 (diferencia distinta de 1): sin rojo ni verde de la Tarea 5" | tee -a "$B" >> "$R"
  exit 0
fi
test -z "$(git status --short)"
# paso 0: rutas del commit fuera de tests/ contra las listas del checkout y del mv (con las exclusiones del plan)
git show --name-status --format= 3b2800f -- . ':!tests/' | tee -a "$R"
ns=$(git show --name-status --format= 3b2800f -- . ':!tests/')
m_real=$(awk '$1=="M"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
a_real=$(awk '$1=="A"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
o_real=$(awk 'NF && $1!="M" && $1!="A"' <<< "$ns")
m_esp=$(printf '%s\n' README.md roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva roles/tenants_host/handlers/main.yml roles/tenants_host/tasks/main.yml roles/tenants_host/templates/deriva.conf.j2 | sed '/^$/d' | sort | tr '\n' ' ')
a_esp=$(printf '%s\n' roles/tenants_host/tasks/deriva.yml | sed '/^$/d' | sort | tr '\n' ' ')
if [ "$m_real" != "$m_esp" ] || [ "$a_real" != "$a_esp" ] || [ -n "$o_real" ]; then
  printf 'Tarea 5: rutas de 3b2800f no coinciden (M=%s A=%s otras=%s; esperado M=%s A=%s). Sin rojo ni verde; queda sin verde.\n' "$m_real" "$a_real" "$o_real" "$m_esp" "$a_esp" | tee -a "$B" >> "$R"
  exit 0
fi
# tests agregados y archivos de test modificados por 3b2800f
git show --format= 3b2800f -- tests/ | { grep -E '^\+@test' || test $? = 1; } >> "$R"
git show --stat --format= 3b2800f -- tests/ >> "$R"
nombres=$(git show --format= 3b2800f -- tests/ | { grep -E '^\+@test' || test $? = 1; } | sed -E 's/^\+@test "(.*)" \{$/\1/')
# rojo: restauración garantizada (trap) desde aquí hasta el paso 3; la cadena checkout && mv && test va como
# condición de un `if !` (regla 0: su fallo no puede pasar de largo)
restaurar() { git checkout HEAD -- README.md roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva roles/tenants_host/handlers/main.yml roles/tenants_host/tasks/main.yml roles/tenants_host/templates/deriva.conf.j2; if [ -e roles/tenants_host/tasks/deriva.yml.fuera ]; then mv roles/tenants_host/tasks/deriva.yml.fuera roles/tenants_host/tasks/deriva.yml; fi; }
trap restaurar EXIT
if ! { git checkout 3b2800f^ -- README.md roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva roles/tenants_host/handlers/main.yml roles/tenants_host/tasks/main.yml roles/tenants_host/templates/deriva.conf.j2 && mv roles/tenants_host/tasks/deriva.yml roles/tenants_host/tasks/deriva.yml.fuera && test -n "$(git status --short)"; }; then
  restaurar; trap - EXIT
  test -z "$(git status --short)"
  echo "Tarea 5: falló el checkout/mv del rojo; árbol restaurado" | tee -a "$B" >> "$R"
  exit 1
fi
~/bin/carga-segura observabilidad-encender-r4-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 5 --rojo '~/bin/carga-segura observabilidad-encender-r4-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^sudoers: solo los scripts fijos" tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats'
rc=$?
set -e
# paso 3: restaurar siempre, antes de decidir nada
restaurar; trap - EXIT
test -z "$(git status --short)"
if [ "$rc" -eq 0 ]; then
  :
elif [ "$rc" -eq 1 ] && tail -n 1 "$V" | grep -qE '^### VERIFICAR fin tarea=5 rojo=1 exit=0$'; then
  echo "Tarea 5: rojo no probatorio (el comando pasó; el rojo salió 1)" >> "$R"
else
  echo "Tarea 5: el rojo salió $rc" | tee -a "$B" >> "$R"
  exit "$rc"
fi
noks=$(ultimo_bloque | { grep -E '^not ok ' || test $? = 1; })
printf '%s\n' "$noks" >> "$R"
prob=0
while IFS= read -r l; do
  [ -n "$l" ] || continue
  t=${l#not ok }; t=${t#* }
  if grep -qxF -- "$t" <<< "$nombres"; then prob=1; echo "probatorio: $t" >> "$R"; fi
done <<< "$noks"
if [ "$prob" -eq 0 ]; then echo "Tarea 5: rojo no probatorio: ningún not ok cumple (a) ni (b)" >> "$R"; fi
# verde
test -z "$(git status --short)"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 5 '~/bin/carga-segura observabilidad-encender-r4-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^sudoers: solo los scripts fijos" tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats'
```

```guion tarea=6 fase=shell
# no reanudable: si este bloque se cortó, antes de `--desde` comprobar a mano `git status --short` vacío y sin `*.fuera`
# (si no: `git checkout HEAD -- README.md` y devolver cada `*.fuera`); reanudar repite el rojo y el verde de la Tarea 6
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 6 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
# paso 0: rutas del commit fuera de tests/ contra las listas del checkout y del mv (con las exclusiones del plan)
git show --name-status --format= 6e95c77 -- . ':!tests/' | tee -a "$R"
ns=$(git show --name-status --format= 6e95c77 -- . ':!tests/')
m_real=$(awk '$1=="M"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
a_real=$(awk '$1=="A"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
o_real=$(awk 'NF && $1!="M" && $1!="A"' <<< "$ns")
m_esp=$(printf '%s\n' README.md | sed '/^$/d' | sort | tr '\n' ' ')
a_esp=$(printf '%s\n' docs/operacion-continuidad.md docs/plantillas/aviso-brecha.md docs/plantillas/posmortem.md | sed '/^$/d' | sort | tr '\n' ' ')
if [ "$m_real" != "$m_esp" ] || [ "$a_real" != "$a_esp" ] || [ -n "$o_real" ]; then
  printf 'Tarea 6: rutas de 6e95c77 no coinciden (M=%s A=%s otras=%s; esperado M=%s A=%s). Sin rojo ni verde; queda sin verde.\n' "$m_real" "$a_real" "$o_real" "$m_esp" "$a_esp" | tee -a "$B" >> "$R"
  exit 0
fi
# tests agregados y archivos de test modificados por 6e95c77
git show --format= 6e95c77 -- tests/ | { grep -E '^\+@test' || test $? = 1; } >> "$R"
git show --stat --format= 6e95c77 -- tests/ >> "$R"
nombres=$(git show --format= 6e95c77 -- tests/ | { grep -E '^\+@test' || test $? = 1; } | sed -E 's/^\+@test "(.*)" \{$/\1/')
# rojo: restauración garantizada (trap) desde aquí hasta el paso 3; la cadena checkout && mv && test va como
# condición de un `if !` (regla 0: su fallo no puede pasar de largo)
restaurar() { git checkout HEAD -- README.md; if [ -e docs/operacion-continuidad.md.fuera ]; then mv docs/operacion-continuidad.md.fuera docs/operacion-continuidad.md; fi; if [ -e docs/plantillas/aviso-brecha.md.fuera ]; then mv docs/plantillas/aviso-brecha.md.fuera docs/plantillas/aviso-brecha.md; fi; if [ -e docs/plantillas/posmortem.md.fuera ]; then mv docs/plantillas/posmortem.md.fuera docs/plantillas/posmortem.md; fi; }
trap restaurar EXIT
if ! { git checkout 6e95c77^ -- README.md && mv docs/operacion-continuidad.md docs/operacion-continuidad.md.fuera && mv docs/plantillas/aviso-brecha.md docs/plantillas/aviso-brecha.md.fuera && mv docs/plantillas/posmortem.md docs/plantillas/posmortem.md.fuera && test -n "$(git status --short)"; }; then
  restaurar; trap - EXIT
  test -z "$(git status --short)"
  echo "Tarea 6: falló el checkout/mv del rojo; árbol restaurado" | tee -a "$B" >> "$R"
  exit 1
fi
~/bin/carga-segura observabilidad-encender-r4-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 6 --rojo '~/bin/carga-segura observabilidad-encender-r4-t6 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/operacion-continuidad.bats'
rc=$?
set -e
# paso 3: restaurar siempre, antes de decidir nada
restaurar; trap - EXIT
test -z "$(git status --short)"
if [ "$rc" -eq 0 ]; then
  :
elif [ "$rc" -eq 1 ] && tail -n 1 "$V" | grep -qE '^### VERIFICAR fin tarea=6 rojo=1 exit=0$'; then
  echo "Tarea 6: rojo no probatorio (el comando pasó; el rojo salió 1)" >> "$R"
else
  echo "Tarea 6: el rojo salió $rc" | tee -a "$B" >> "$R"
  exit "$rc"
fi
noks=$(ultimo_bloque | { grep -E '^not ok ' || test $? = 1; })
printf '%s\n' "$noks" >> "$R"
prob=0
while IFS= read -r l; do
  [ -n "$l" ] || continue
  t=${l#not ok }; t=${t#* }
  if grep -qxF -- "$t" <<< "$nombres"; then prob=1; echo "probatorio: $t" >> "$R"; fi
done <<< "$noks"
if [ "$prob" -eq 0 ]; then echo "Tarea 6: rojo no probatorio: ningún not ok cumple (a) ni (b)" >> "$R"; fi
# verde
test -z "$(git status --short)"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 6 '~/bin/carga-segura observabilidad-encender-r4-t6 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/operacion-continuidad.bats'
```

```guion tarea=7 fase=shell
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 7 '~/bin/carga-segura observabilidad-encender-r4-t7 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck scripts/chequeo-externo.sh scripts/chequeo-externo-instalar.sh scripts/monitoreo-listo.sh tests/stubs/chequeo-curl tests/fixtures/chequeo-externo/instalar-recursivo.sh'
```

```guion tarea=7 fase=shell
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 7 '~/bin/carga-segura observabilidad-encender-r4-t7b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s group_vars/contabo/vars.yml roles/tenants_host roles/respaldos/defaults'
```

```guion tarea=7 fase=shell
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 7 '~/bin/carga-segura observabilidad-encender-r4-t7c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^sudoers: solo los scripts fijos" tests/chequeo-externo.bats tests/respaldos-6h.bats tests/respaldos.bats tests/respaldos-rol.bats tests/operacion-continuidad.bats tests/monitoreo-listo.bats tests/monitoreo.bats tests/deriva-solo-aviso.bats tests/deriva.bats tests/tenants-host.bats tests/documentacion-desfasada.bats'
```

```guion tarea=8 fase=shell
# no reanudable: si este bloque se cortó, antes de `--desde` comprobar a mano `git status --short` vacío y sin `*.fuera`
# (si no: `git checkout HEAD -- scripts/chequeo-externo-instalar.sh` y devolver cada `*.fuera`); reanudar repite el rojo y el verde de la Tarea 8
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 8 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
# paso 0: rutas del commit fuera de tests/ contra las listas del checkout y del mv (con las exclusiones del plan)
git show --name-status --format= 9325496 -- . ':!tests/' | tee -a "$R"
ns=$(git show --name-status --format= 9325496 -- . ':!tests/')
m_real=$(awk '$1=="M"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
a_real=$(awk '$1=="A"{print $2}' <<< "$ns" | sort | tr '\n' ' ')
o_real=$(awk 'NF && $1!="M" && $1!="A"' <<< "$ns")
m_esp=$(printf '%s\n'  | sed '/^$/d' | sort | tr '\n' ' ')
a_esp=$(printf '%s\n'  | sed '/^$/d' | sort | tr '\n' ' ')
if [ "$m_real" != "$m_esp" ] || [ "$a_real" != "$a_esp" ] || [ -n "$o_real" ]; then
  printf 'Tarea 8: rutas de 9325496 no coinciden (M=%s A=%s otras=%s; esperado M=%s A=%s). Sin rojo ni verde; queda sin verde.\n' "$m_real" "$a_real" "$o_real" "$m_esp" "$a_esp" | tee -a "$B" >> "$R"
  exit 0
fi
test "$(git show 9325496^:scripts/chequeo-externo-instalar.sh | grep -c '`')" = 0
# tests agregados y archivos de test modificados por 9325496
git show --format= 9325496 -- tests/ | { grep -E '^\+@test' || test $? = 1; } >> "$R"
git show --stat --format= 9325496 -- tests/ >> "$R"
nombres=$(git show --format= 9325496 -- tests/ | { grep -E '^\+@test' || test $? = 1; } | sed -E 's/^\+@test "(.*)" \{$/\1/')
# rojo: restauración garantizada (trap) desde aquí hasta el paso 3; la cadena checkout && mv && test va como
# condición de un `if !` (regla 0: su fallo no puede pasar de largo)
restaurar() { git checkout HEAD -- scripts/chequeo-externo-instalar.sh; if [ -e tests/fixtures/chequeo-externo/instalar-recursivo.sh.fuera ]; then mv tests/fixtures/chequeo-externo/instalar-recursivo.sh.fuera tests/fixtures/chequeo-externo/instalar-recursivo.sh; fi; }
trap restaurar EXIT
if ! { git checkout 9325496^ -- scripts/chequeo-externo-instalar.sh && mv tests/fixtures/chequeo-externo/instalar-recursivo.sh tests/fixtures/chequeo-externo/instalar-recursivo.sh.fuera && test -n "$(git status --short)"; }; then
  restaurar; trap - EXIT
  test -z "$(git status --short)"
  echo "Tarea 8: falló el checkout/mv del rojo; árbol restaurado" | tee -a "$B" >> "$R"
  exit 1
fi
~/bin/carga-segura observabilidad-encender-r4-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 8 --rojo '~/bin/carga-segura observabilidad-encender-r4-t8 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "instalador: " tests/chequeo-externo.bats'
rc=$?
set -e
# paso 3: restaurar siempre, antes de decidir nada
restaurar; trap - EXIT
test -z "$(git status --short)"
if [ "$rc" -eq 0 ]; then
  :
elif [ "$rc" -eq 1 ] && tail -n 1 "$V" | grep -qE '^### VERIFICAR fin tarea=8 rojo=1 exit=0$'; then
  echo "Tarea 8: rojo no probatorio (el comando pasó; el rojo salió 1)" >> "$R"
else
  echo "Tarea 8: el rojo salió $rc" | tee -a "$B" >> "$R"
  exit "$rc"
fi
noks=$(ultimo_bloque | { grep -E '^not ok ' || test $? = 1; })
printf '%s\n' "$noks" >> "$R"
prob=0
while IFS= read -r l; do
  [ -n "$l" ] || continue
  t=${l#not ok }; t=${t#* }
  if grep -qxF -- "$t" <<< "$nombres"; then prob=1; echo "probatorio: $t" >> "$R"; fi
done <<< "$noks"
if [ "$prob" -eq 0 ]; then echo "Tarea 8: rojo no probatorio: ningún not ok cumple (a) ni (b)" >> "$R"; fi
# verde
test -z "$(git status --short)"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 8 '~/bin/carga-segura observabilidad-encender-r4-t8 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "instalador: " tests/chequeo-externo.bats'
```

```guion tarea=9 fase=shell
# no reanudable: no cambia archivos; reanudar repite el rojo (solo vale antes del commit de la Tarea 9)
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 9 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
test "$(git rev-list --count f0674a6..HEAD)" = 0
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 --rojo '~/bin/carga-segura observabilidad-encender-r4-t9 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "islas_lista despu|^sin SERVIDOR, vmi3479100 resuelve" tests/hefesto-islas.bats tests/multi-servidor.bats'
b=$(ultimo_bloque)
printf '%s\n' "$b" | { grep -E '^(not ok |\./|  [0-9]+:)' || test $? = 1; } >> "$R"
if [[ $b != *"islas_lista después (islas-lista y Ansible)"* || $b != *"sin SERVIDOR, vmi3479100 resuelve las mismas variables"* || $b != *"monitoreo_latido_activo"* ]]; then
  echo "Tarea 9: el rojo no muestra todo lo esperado (ver verificacion.txt); queda a juicio de la revisión" >> "$R"
fi
```

```guion tarea=9 fase=shell
# no reanudable: el cambio es idempotente; si el commit de la Tarea 9 ya existe (rev-list = 1), reanudar desde el bloque siguiente
R=".superpowers/minimax/$SLUG/reporte.md"
test "$(git rev-list --count f0674a6..HEAD)" = 0
python3 - <<'PY'
import sys
cambios = [
    ('tests/hefesto-islas.bats',
     r'''# Claves que los carriles posteriores agregaron a vars.yml (lista cerrada): la excepción de firma de
# desplegar-firma-canales. Todo lo demás sigue idéntico a a318168.
nuevas = {"islas_firma_saltar"}
''',
     r'''# Claves que los carriles posteriores agregaron a vars.yml (lista cerrada): la excepción de firma de
# desplegar-firma-canales y los tres interruptores de Uptime Kuma de observabilidad-encender (apagados; los enciende
# César). Todo lo demás sigue idéntico a a318168.
nuevas = {"islas_firma_saltar", "monitoreo_activo", "monitoreo_latido_activo", "monitoreo_digest_verificado"}
'''),
    ('tests/multi-servidor.bats',
     r'''"vps_cpus": 0, "vps_memoria_gib": 0, "r2_gb_mensual": 0}}
# Nuevas legítimas''',
     r'''"vps_cpus": 0, "vps_memoria_gib": 0, "r2_gb_mensual": 0},
          # Uptime Kuma (observabilidad-encender): apagado, lo enciende César.
          "monitoreo_activo": False, "monitoreo_latido_activo": False, "monitoreo_digest_verificado": False}
# Nuevas legítimas'''),
]
for ruta, vieja, nueva in cambios:
    t = open(ruta, encoding='utf-8').read()
    nv, nn = t.count(vieja), t.count(nueva)
    if nv == 1 and nn == 0:
        open(ruta, 'w', encoding='utf-8').write(t.replace(vieja, nueva))
    elif not (nv == 0 and nn == 1):
        sys.exit(f'{ruta}: se esperaba la cadena vieja 1 vez (hay {nv}) o ya la nueva 1 vez (hay {nn})')
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/hefesto-islas.bats tests/multi-servidor.bats "
test -z "$(git status --short -- . ':!tests/hefesto-islas.bats' ':!tests/multi-servidor.bats')"
git diff -- tests/hefesto-islas.bats tests/multi-servidor.bats >> "$R"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 '~/bin/carga-segura observabilidad-encender-r4-t9 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "islas_lista despu|^sin SERVIDOR, vmi3479100 resuelve" tests/hefesto-islas.bats tests/multi-servidor.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 '~/bin/carga-segura observabilidad-encender-r4-t9b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/multi-servidor.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 9 '~/bin/carga-segura observabilidad-encender-r4-t9c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --negative-filter "^barrido: " tests/hefesto-islas.bats'
test -z "$(git status --short -- . ':!tests/hefesto-islas.bats' ':!tests/multi-servidor.bats')"
git -c core.fsmonitor=false commit --only -m "tests: las líneas base de vars.yml de contabo admiten los tres interruptores de Kuma, apagados" -- tests/hefesto-islas.bats tests/multi-servidor.bats
test -z "$(git status --short)"
test "$(git rev-list --count f0674a6..HEAD)" = 1
```

```guion tarea=10 fase=shell
# no reanudable: no cambia archivos; reanudar repite el rojo (solo vale antes del cambio de la Tarea 10)
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 10 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
test "$(git rev-list --count f0674a6..HEAD)" = 1
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 --rojo '~/bin/carga-segura observabilidad-encender-r4-t10 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^barrido: " tests/hefesto-islas.bats'
b=$(ultimo_bloque)
printf '%s\n' "$b" | { grep -E '^(not ok |\./|  [0-9]+:)' || test $? = 1; } >> "$R"
if [[ $b != *"barrido: los 27 tests de la base"* || $b != *"sin clasificar: deriva-solo-aviso.bats"* ]]; then
  echo "Tarea 10: el rojo no muestra todo lo esperado (ver verificacion.txt); queda a juicio de la revisión" >> "$R"
fi
```

```guion tarea=10 fase=shell
# no reanudable: si se cortó, antes de `--desde` comprobar a mano que `git diff --name-only` es solo
# tests/deriva-solo-aviso.bats y tests/monitoreo-listo.bats (si no: `git checkout HEAD -- group_vars/contabo/vars.yml`); el cambio es idempotente
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
test "$(git rev-list --count f0674a6..HEAD)" = 1
python3 - <<'PY'
import sys
cambios = [
    ('tests/deriva-solo-aviso.bats',
     r'''  [ "$output" = False ]
  ! grep -q 'tenants_host_deriva_solo_aviso_activo' "$RAIZ/group_vars/contabo/vars.yml"
}
''',
     r'''  [ "$output" = False ]
  # Contabo no la enciende. Se lee la copia de vars.yml de contabo que arma vars_contabo (tests/ayudante.bash), como los
  # demás tests posteriores a la migración de islas; así el barrido de tests/hefesto-islas.bats no lo cuenta como lector
  # sin clasificar. Si vars_contabo falla, el test falla (nunca un grep sobre una ruta vacía).
  local v
  v=$(vars_contabo)
  [ -s "$v" ]
  ! grep -q 'tenants_host_deriva_solo_aviso_activo' "$v"
}
'''),
    ('tests/monitoreo-listo.bats',
     r'''@test "contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)" {
  run python3 -I -c 'import sys, yaml; v = yaml.safe_load(open(sys.argv[1]));
print(v.get("monitoreo_activo"), v.get("monitoreo_latido_activo"), v.get("monitoreo_digest_verificado"))' \
    "$RAIZ/group_vars/contabo/vars.yml"
''',
     r'''@test "contabo: el repo NO enciende Kuma (lo hace Cesar), latido apagado y digest pendiente de verificar (critica H1)" {
  # vars.yml de contabo por vars_contabo (tests/ayudante.bash), como los tests posteriores a la migración de islas;
  # si vars_contabo falla, el test falla.
  local f
  f=$(vars_contabo)
  run python3 -I -c 'import sys, yaml; v = yaml.safe_load(open(sys.argv[1]));
print(v.get("monitoreo_activo"), v.get("monitoreo_latido_activo"), v.get("monitoreo_digest_verificado"))' \
    "$f"
'''),
]
for ruta, vieja, nueva in cambios:
    t = open(ruta, encoding='utf-8').read()
    nv, nn = t.count(vieja), t.count(nueva)
    if nv == 1 and nn == 0:
        open(ruta, 'w', encoding='utf-8').write(t.replace(vieja, nueva))
    elif not (nv == 0 and nn == 1):
        sys.exit(f'{ruta}: se esperaba la cadena vieja 1 vez (hay {nv}) o ya la nueva 1 vez (hay {nn})')
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats "
if grep -qF 'group_vars/contabo/vars.yml' tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats; then echo 'un test de la Tarea 10 sigue nombrando vars.yml de contabo' >&2; exit 1; fi
grep -qF 'v=$(vars_contabo)' tests/deriva-solo-aviso.bats
grep -qF 'f=$(vars_contabo)' tests/monitoreo-listo.bats
git diff -- tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats >> "$R"
# rojo por mutación: contabo enciende la guarda solo-aviso y Kuma; los dos tests cambiados deben fallar. Se restaura siempre (trap).
trap 'git checkout HEAD -- group_vars/contabo/vars.yml' EXIT
python3 - <<'PY'
p = 'group_vars/contabo/vars.yml'
t = open(p, encoding='utf-8').read()
if 'tenants_host_deriva_solo_aviso_activo' in t or not t.endswith('\n') or t.count('\nmonitoreo_activo: false\n') != 1:
    raise SystemExit('vars.yml de contabo no está como se espera para la mutación')
t = t.replace('\nmonitoreo_activo: false\n', '\nmonitoreo_activo: true\n')
open(p, 'w', encoding='utf-8').write(t + 'tenants_host_deriva_solo_aviso_activo: true\n')
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "group_vars/contabo/vars.yml tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats "
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 --rojo '~/bin/carga-segura observabilidad-encender-r4-t10b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^por omision la guarda independiente|^contabo: el repo NO enciende Kuma" tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats'
git checkout HEAD -- group_vars/contabo/vars.yml
trap - EXIT
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats "
b=$(ultimo_bloque)
printf '%s\n' "$b" | { grep -E '^(not ok |\./|  [0-9]+:)' || test $? = 1; } >> "$R"
if [[ $b != *"por omision la guarda independiente esta apagada y contabo no la enciende"* || $b != *"contabo: el repo NO enciende Kuma (lo hace Cesar)"* ]]; then
  echo "Tarea 10: el rojo no muestra todo lo esperado (ver verificacion.txt); queda a juicio de la revisión" >> "$R"
fi
```

```guion tarea=10 fase=shell
# no reanudable: si el commit de la Tarea 10 ya existe (rev-list = 2), reanudar desde el bloque siguiente
test "$(git rev-list --count f0674a6..HEAD)" = 1
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats "
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 '~/bin/carga-segura observabilidad-encender-r4-t10 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^barrido: " tests/hefesto-islas.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 '~/bin/carga-segura observabilidad-encender-r4-t10b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^por omision la guarda independiente|^contabo: el repo NO enciende Kuma" tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 10 '~/bin/carga-segura observabilidad-encender-r4-t10c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats tests/multi-servidor.bats tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats'
test -z "$(git status --short -- . ':!tests/deriva-solo-aviso.bats' ':!tests/monitoreo-listo.bats')"
git -c core.fsmonitor=false commit --only -m "tests: deriva-solo-aviso y monitoreo-listo leen vars.yml de contabo por vars_contabo y el barrido deja de verlos sin clasificar" -- tests/deriva-solo-aviso.bats tests/monitoreo-listo.bats
test -z "$(git status --short)"
test "$(git rev-list --count f0674a6..HEAD)" = 2
```

```guion tarea=11 fase=shell
# no reanudable: no cambia archivos; reanudar repite el rojo (solo vale antes del cambio de la Tarea 11)
R=".superpowers/minimax/$SLUG/reporte.md"; V=".superpowers/minimax/$SLUG/verificacion.txt"; B=".superpowers/minimax/$SLUG/bloqueo.md"
ultimo_bloque() { awk '/^### VERIFICAR inicio /{n=0} {l[++n]=$0} END{for(i=1;i<=n;i++) print l[i]}' "$V"; }
printf '\n## Tarea 11 (r4, opción B)\n' >> "$R"
test -z "$(git status --short)"
test "$(git rev-list --count f0674a6..HEAD)" = 2
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 11 --rojo '~/bin/carga-segura observabilidad-encender-r4-t11 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml'
b=$(ultimo_bloque)
printf '%s\n' "$b" | { grep -E '^(not ok |\./|  [0-9]+:)' || test $? = 1; } >> "$R"
if [[ $b != *"docs/plantillas/dedicado/vars.yml"* || $b != *"recuperacion/llaves.ejemplo.yaml"* || $b != *"line too long"* ]]; then
  echo "Tarea 11: el rojo no muestra todo lo esperado (ver verificacion.txt); queda a juicio de la revisión" >> "$R"
fi
```

```guion tarea=11 fase=shell
# no reanudable: el cambio es idempotente; si el commit de la Tarea 11 ya existe (rev-list = 3), reanudar desde el bloque siguiente
R=".superpowers/minimax/$SLUG/reporte.md"
test "$(git rev-list --count f0674a6..HEAD)" = 2
python3 - <<'PY'
import sys
cambios = [
    ('docs/plantillas/dedicado/vars.yml',
     r'''# en recuperacion/llaves.sops.yaml), nunca con la de Contabo ni la del ensayo. Lo marcado PENDIENTE se ajusta antes del primer apply.
''',
     r'''# en recuperacion/llaves.sops.yaml), nunca con la de Contabo ni la del ensayo.
# Lo marcado PENDIENTE se ajusta antes del primer apply.
'''),
    ('recuperacion/llaves.ejemplo.yaml',
     r'''# (o sops edit sobre un archivo nuevo) y carga cada valor dentro del editor. `make recuperacion-listo` comprueba los nombres.
''',
     r'''# (o sops edit sobre un archivo nuevo) y carga cada valor dentro del editor.
# `make recuperacion-listo` comprueba los nombres.
'''),
]
for ruta, vieja, nueva in cambios:
    t = open(ruta, encoding='utf-8').read()
    nv, nn = t.count(vieja), t.count(nueva)
    if nv == 1 and nn == 0:
        open(ruta, 'w', encoding='utf-8').write(t.replace(vieja, nueva))
    elif not (nv == 0 and nn == 1):
        sys.exit(f'{ruta}: se esperaba la cadena vieja 1 vez (hay {nv}) o ya la nueva 1 vez (hay {nn})')
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml "
test -z "$(git status --short -- . ':!docs/plantillas/dedicado/vars.yml' ':!recuperacion/llaves.ejemplo.yaml')"
git diff -- docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml >> "$R"
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 11 '~/bin/carga-segura observabilidad-encender-r4-t11 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml'
test -z "$(git status --short -- . ':!docs/plantillas/dedicado/vars.yml' ':!recuperacion/llaves.ejemplo.yaml')"
git -c core.fsmonitor=false commit --only -m "yamllint: los comentarios de la plantilla dedicada y del ejemplo de llaves caben en 120 columnas" -- docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml
test -z "$(git status --short)"
test "$(git rev-list --count f0674a6..HEAD)" = 3
```

```guion tarea=final fase=shell
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final '! git show --name-only --format= 2c0f8b4 4d3b150 200be3d 5abde96 3b2800f 6e95c77 9325496 | grep -E "secretos\.sops\.yaml|(^|/)\.env($|\.)|\.env$|\.agekey$|\.pem$|\.key$|\.psk$|CARGA[_]MAX" && ! git show --format= 2c0f8b4 4d3b150 200be3d 5abde96 3b2800f 6e95c77 9325496 -- . ":!.superpowers" | grep -E "^\+.*CARGA[_]MAX"'
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final 'test -z "$(git status --short -- . ":!.superpowers")"'
git diff --stat 3287e19...HEAD -- . ':!.superpowers' >> ".superpowers/minimax/$SLUG/reporte.md"
```

```guion tarea=final fase=shell
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final 'red-team-fuzzer .'
```

```guion tarea=final fase=shell
~/bin/carga-segura observabilidad-encender-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh observabilidad-encender-r4 final 'universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count f0674a6..HEAD)" = 3
test "$(git rev-parse HEAD~3)" = f0674a6d3015255bc1455b212c1a881e5fcaeab1
test "$(git diff --name-only f0674a6 HEAD | LC_ALL=C sort | tr '\n' ' ')" = "docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml tests/deriva-solo-aviso.bats tests/hefesto-islas.bats tests/monitoreo-listo.bats tests/multi-servidor.bats "
if git rev-parse -q --verify MERGE_HEAD > /dev/null; then echo "merge en curso: PROHIBIDO en r4" >&2; exit 1; fi
```

El final remoto (`gh pr checks`) no va en el guion: lo corre el arquitecto.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/observabilidad-encender-r4/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de observabilidad-encender-r4 (2026-12-04 04:49, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> **VEREDICTO: OBJECIONES.** Hay un defecto real, en la Tarea 11. Las Tareas 9 y 10 están bien.
>
> **Lo que comprobé y está bien:**
> - **Tarea 9:** cada cadena vieja aparece una sola vez. En `tests/hefesto-islas.bats:175-177` y `tests/multi-servidor.bats:121-123` los textos calzan. El dict resultante es Python válido y fija los tres valores en `False`, así que un `true` en el repo vuelve a romper el test. El rojo falla por la causa que da el CI: `:178` y `sobran` en `:157-160`.
> - **Tarea 10:**
>   - `vars_contabo` existe (`tests/ayudante.bash:152-164`) y los dos archivos ya cargan `ayudante`.
>   - La copia se arma una vez por corrida de bats, así que la mutación sí se ve en el rojo.
>   - Los comentarios nuevos no contienen `islas_lista` ni `group_vars/contabo/vars.yml`, así que el barrido (`:193`, `:200`) deja de contarlos.
>   - Ningún otro test nuevo nombra la ruta, salvo `islas-canales-rol`, que ya está en `mixtos`.
>   - El `trap` restaura `vars.yml` aunque falle el rojo por mutación.
> - **Comandos:** los de `verificar.sh` del guion coinciden literalmente con los del cuerpo en las Tareas 9, 10 y 11. No hay Docker ni fugas de secretos.
>
> **El defecto (Tarea 11):** sus verdes corren los linters del repo entero en local, y `ansible-lint` sin `--offline` sale a la red.
> - `ansible-lint` sin `--offline` prepara el entorno con `requirements.yml` vía `ansible-galaxy` y consulta si hay versión nueva. Eso contacta servidores externos, y el Xeon puede no tener red.
> - El plan dice en `plan.md:150` y `plan.md:1474` que «la suite completa, los linters del repo entero… los corre el CI del PR; en local solo los archivos de este plan».
> - `ansible-lint` y `make shellcheck` no prueban nada de un cambio que solo parte dos comentarios YAML. Si fallan por diferencias de versión con el CI (2.21.6 frente a 2.21.5), el guion se detiene sin motivo.
>
> 1. Corrección en `plan.md:1764-1773` (cuerpo de la Tarea 11) y en las líneas `verificar.sh … 11 …` de `plan.md:2491`, `:2529`, `:2533` y `:2535` (guion):
>    - Rojo y primer verde: cambiar `yamllint -s .` por `yamllint -s docs/plantillas/dedicado/vars.yml recuperacion/llaves.ejemplo.yaml` (mismo texto en ambos).
>    - Borrar los verdes `t11b` (`ansible-lint`) y `t11c` (`make shellcheck`), con su línea `carga-segura …-espera` delante, en el cuerpo y en el guion. Esos jobs los cubre el job «Lint» del PR, que ya exige el final remoto (`plan.md:1463`).
>    - Cambiar la frase de `plan.md:1775` por: «yamllint solo sobre los dos archivos cambiados; ansible-lint y shellcheck los corre el job Lint del PR».
>    - Si se decide mantener `ansible-lint`, como mínimo usar `ansible-lint --offline` en el cuerpo y en el guion, idéntico en ambos.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: Objeción 1 aceptada: la Tarea 11 corre yamllint solo sobre docs/plantillas/dedicado/vars.yml y recuperacion/llaves.ejemplo.yaml (rojo y verde, cuerpo y guion idénticos); se quitan los verdes t11b (ansible-lint) y t11c (make shellcheck), que cubre el job Lint del PR exigido en el final remoto.

## Fuera de alcance

- `make apply`, `make check`, sops, `.env`, push, PR y cualquier conexión a Contabo. Instalar el chequeo en el Xeon
  (`scripts/chequeo-externo-instalar.sh instalar`, `loginctl enable-linger`), crear el chequeo de Healthchecks y el
  status page de Kuma, cargar `monitoreo_push_url` y poner el latido en `true`: César (runbook).
- La página de estado pública y el sondeo principal (O3): plan hermano `vigia-externo`.
- Bucket Lock de R2, Object Lock de la segunda copia, sops y los runners de las islas: César.
- Encender `alertas_envio_activo` (carril `ic08-alertas-salen`) y los respaldos (carril `respaldos-encender`).
- Encender la guarda solo-aviso en Contabo y registrar los MVP de Coolify como servicios: César.
- La deriva de **configuración** (`make check --diff` semanal con una persona, `config_sha256` en el informe del
  agente, IC-14 de AIDE): propuesta B9, otro carril.
- Renombrar «kraftdo» fuera del chequeo externo: capturas `docs/docker-bench-*.txt`, historia (`RELEASE-NOTES`, planes
  y specs viejos), `docs/borde-hefesto.md`, el bucket `kraftdo-respaldos` de los fixtures, `respaldo-kraftdo.timer` que
  absorbe el rol respaldos y la zona vetada `kraftdo.cl` del borde (ese veto **debe** seguir nombrándola).
- Eliminar Cloudflare como punto único de falla (DNS en otro proveedor, segunda cuenta): se declara y documenta
  (Tarea 6); la mitigación la decide César.
- `docs/plantillas/vigia/vars.yml.ejemplo` necesita `monitoreo_digest_verificado` (comentado, con la instrucción de
  verificar el digest del vigía): pendiente del dueño de `vigia-externo`; avisar antes del merge. Hoy trae
  `monitoreo_activo: true` sin esa clave y, con el assert de la Tarea 4 en `roles/monitoreo/tasks/validar.yml`, un
  `vigia-apply` hecho con esa plantilla falla en validar.
- El cierre (revisar y merge) queda bloqueado hasta que el CI del PR corra o César autorice otra ruta; el final remoto
  lo corre el arquitecto, no el constructor. El constructor NO escribe `bloqueo.md` por esto: termina su trabajo local
  normalmente y lo anota en reporte.md.
- La evidencia verde del test `tests/tenants-host.bats:127` («sudoers: solo los scripts fijos…; visudo lo acepta»),
  excluido en local con `--negative-filter` (el `visudo` del Xeon es `visudo-rs`): la da el job «Tests (bats)» del
  PR #84 (en la corrida 47285789221 no estuvo entre los fallidos), que el final remoto exige en `pass`.
- Cualquier otro cambio en los
  planes hermanos `recuperacion-llaves` y `vigia-externo`: la Tarea 11 solo parte dos comentarios.
- Ampliar `mixtos` o agregar excepciones al barrido de `tests/hefesto-islas.bats` (Tarea 10: se descartó a propósito).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
