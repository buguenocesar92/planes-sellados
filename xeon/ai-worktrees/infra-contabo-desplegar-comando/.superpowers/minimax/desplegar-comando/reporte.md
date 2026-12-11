# Informe — plan `desplegar-comando` (tareas 1 a 4)

Rama `feature/desplegar-comando` (worktree `~/ai-worktrees/infra-contabo-desplegar-comando`), base `a318168`.
Este plan es **la base**, no el comando: entrega esquemas, el contrato de `graduacion.json`, la migración a
`islas/*.yml`, el registro de asignaciones y el despachador `bin/hefesto`. **No entrega `hefesto desplegar`**
(lo completan `desplegar-comando-b` y `desplegar-comando-2`, según el propio plan).

## Qué se entregó

| Tarea | Qué | Verificación (en `verificacion.txt`) |
|---|---|---|
| 1 | `scripts/hefesto-esquema.py`, `schemas/isla-v1.schema.json`, `tests/fixtures/esquemas/isla-comando.yml`, `tests/hefesto-esquemas.bats` (10 tests de la tarea 1), CI con `jsonschema` fijado | `bats tests/hefesto-esquemas.bats` → 22/22; `ruff` → 0 |
| 2 | `schemas/graduacion-v1.schema.json`, `schemas/ficha-isla-v1.schema.json`, `scripts/hefesto-graduacion.py`, los cuatro fixtures de `tests/fixtures/graduacion/`, `tests/fixtures/esquemas/ficha-valida.yml`, `tests/hefesto-graduacion.bats` (7 tests) y el bloque de 11 tests en `hefesto-esquemas.bats` | `bats tests/hefesto-esquemas.bats tests/hefesto-graduacion.bats` → 29/29; `ruff` → 0 |
| 3 | `islas/{portal,control,calify}.yml`, `group_vars/contabo/islas.yml`, `islas/_asignaciones.yml`, `islas/_presets.yml`, `scripts/hefesto-islas-lista.py`, `bin/hefesto`, `make islas-validar`, `tests/hefesto-islas.bats` (13 tests), `vars_contabo` en `tests/ayudante.bash` y la migración de los 8 tests que leían las islas de `vars.yml` | `bats tests/hefesto-islas.bats` → 13/13; `make islas-validar` → 3 `ESQUEMA_OK`; compuerta de los 27 archivos del barrido → `COMPUERTA_SUITE_OK 2 rojos conocidos` |
| 4 | lint, gitleaks, escáneres y suite completa | `make lint`, `make shellcheck`, `make secretos`, `ruff`, `ansible-playbook --syntax-check`, compuerta de `tests/*.bats` → `COMPUERTA_SUITE_OK 11 rojos conocidos`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` |

(Las 22 y las 29 son las del segundo test agregado en la ronda 2; el plan pedía 10 y 28.)

## Ronda 2 (corrección de la revisión 1)

`revision-1.md` pidió tres cambios. Los tres están hechos:

1. **El validador ya no inventa una segunda ruta por error `required`.** Antes emitía cada error dos veces: con la
   ruta del objeto que lo exige (`$.mvp_origen`) y con una segunda ruta inventada, la del campo ausente
   (`$.mvp_origen.version`). El contrato (Tarea 1, «Contrato CLI») dice que la ruta sale de `error.absolute_path`
   y nada más, y el `--json` que consumirá el plan b quedaba distinto del texto. Ahora `errores_de` emite **una**
   línea por error (`scripts/hefesto-esquema.py:104-114`); se borraron `FALTANTE` y el bloque que duplicaba la ruta.
   **No se tocó ningún test del plan**: los casos que esperan la ruta del objeto (`del(.mvp_origen.version)` →
   `$.mvp_origen`) ya pasaban con las dos rutas, y el que la revisión señalaba como contraejemplo
   (`tests/hefesto-esquemas.bats:273`) espera la del objeto, no la del campo. Se **agregó** un test que fija el
   contrato —un error `required` sale una vez, en la ruta del objeto, también en `--json`—
   (`tests/hefesto-esquemas.bats:496-508`), registrado en rojo antes del arreglo (`verificar.sh
   desplegar-comando 1 --rojo 'bats tests/hefesto-esquemas.bats'`: falló con las dos líneas) y en verde después.
2. **La suite completa se volvió a correr, en serie** (ver «El registro de la suite completa»).
3. **Los 9 rojos de la base tienen evidencia** (ver «Evidencia de los 9 rojos en la base»).


La suite completa y los 27 del barrido solo tienen **rojos de entorno de la base**: los 2 que el arquitecto dejó
medidos (`islas-aislamiento-docker.bats|setup_file failed` — la imagen por digest no está en el Xeon — y
`multi-servidor.bats|los secretos y los peers de Contabo son byte a byte los de antes` — compara
`secretos.sops.yaml` con la clave de Contabo, que este equipo no tiene) más **9 más que aparecieron al correr la
suite completa**, que se comprobaron en un checkout limpio de `a318168` (abajo está la salida literal).

### Evidencia de los 9 rojos en la base

Worktree de la base (el plan lo pide así: con `git archive` el árbol no tiene `.git` y fallan pruebas de entorno
ajenas al cambio):

```
git worktree add --detach /home/cesar/ai-worktrees/_base-desplegar-comando a318168
cd /home/cesar/ai-worktrees/_base-desplegar-comando
bash /home/cesar/ai-worktrees/infra-contabo-desplegar-comando/.superpowers/minimax/desplegar-comando/herramientas/compuerta-suite.sh \
  /home/cesar/ai-worktrees/infra-contabo-desplegar-comando/.superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt \
  tests/coolify.bats tests/despachador.bats tests/hermes-estado.bats tests/hermes-gh.bats \
  tests/islas-hermes.bats tests/tenants-host.bats tests/vpn-acceso-kernel.bats
```

Salida (código de salida 0):

```
COMPUERTA_SUITE_OK 9 rojos conocidos
```

Los 9 `not ok` de esa corrida, con su diagnóstico literal (TAP de la base, en
`.superpowers/minimax/desplegar-comando/suite/*.tap` del worktree de la base):

```
### tests/coolify.bats
not ok 6 sshd con Coolify: sshd -T da root solo desde el contenedor de Coolify (ni desde el resto de su red)
# (in test file tests/coolify.bats, line 66)
#   `grep -qx 'permitrootlogin without-password' <<<"$output"' failed
### tests/despachador.bats
not ok 26 pki: EKU serverAuth con el SAN pedido para el servidor y clientAuth con su CN para los clientes
# (in test file tests/despachador.bats, line 415)
#   `[[ "$output" == *"CN = $cn"* && "$output" == *"TLS Web Client Authentication"* && "$output" != *"Server Authentication"* ]]' failed
### tests/hermes-estado.bats
not ok 15 hermes-estado: sudoers renderizado valida con visudo
# (in test file tests/hermes-estado.bats, line 456)
#   `/usr/sbin/visudo -cf "$BATS_TEST_TMPDIR/hermes-sudoers"' failed
# /tmp/bats-run-kXuNyC/test/15/hermes-sudoers:19:69: syntax error: missing line terminator at end of file
# hermes-agente ALL=(hermes-gh) NOPASSWD: /usr/local/libexec/hermes-gh
#                                                                     ^
# visudo: invalid sudoers file
not ok 21 hermes-estado-lanzador: ninguna variable del agente llega a sudo (entorno vacío)
# (in test file tests/hermes-estado.bats, line 625)
#   `ANTHROPIC_AUTH_TOKEN=prueba-no-secreta \' failed
# coreutils: unknown program 'env-stub'
### tests/hermes-gh.bats
not ok 41 hermes-gh-lanzador: ninguna variable del agente llega a sudo (entorno vacío)
# (in test file tests/hermes-gh.bats, line 727)
#   `ANTHROPIC_AUTH_TOKEN=prueba-no-secreta \' failed
# coreutils: unknown program 'env-stub'
not ok 42 hermes-gh-lanzador: los argumentos llegan intactos a sudo (incluido uno con espacios)
# (in test file tests/hermes-gh.bats, line 748)
#   `ANTHROPIC_AUTH_TOKEN=prueba-no-secreta \' failed
# coreutils: unknown program 'env-stub'
### tests/islas-hermes.bats
not ok 66 sudoers-hermes.j2: renderizado pasa visudo -cf
# (in test file tests/islas-hermes.bats, line 1461)
#   `/usr/sbin/visudo -cf "$BATS_TEST_TMPDIR/hermes-sudoers"' failed
# /tmp/bats-run-i9EHFd/test/66/hermes-sudoers:19:69: syntax error: missing line terminator at end of file
# hermes-agente ALL=(hermes-gh) NOPASSWD: /usr/local/libexec/hermes-gh
#                                                                     ^
# visudo: invalid sudoers file
### tests/tenants-host.bats
not ok 10 sudoers: solo los scripts fijos con sus subcomandos, sin pty ni registro de entrada; visudo lo acepta
# (in test file tests/tenants-host.bats, line 132)
#   `[ "$status" -eq 0 ] || { echo "$output"; return 1; }' failed
# /tmp/bats-run-psawej/test/10/sudoers:4:33: syntax error: unknown setting: 'log_input'
# Defaults:hefesto-ops !use_pty, !log_input, !log_output, env_reset, !setenv, secure_path="/usr/sbin:/usr/bin:/sbin:/bin"
#                                 ^~~~~~~~~
# visudo: invalid sudoers file
### tests/vpn-acceso-kernel.bats
not ok 1 setup_file failed
# (from function `setup_file' in test file tests/vpn-acceso-kernel.bats, line 28)
#   `return 1' failed
# bats warning: Executed 1 instead of expected 6 tests
```

Los 9 IDs de la base salen **idénticos** a las 9 líneas 3-11 de `herramientas/rojos-base.txt` (`diff` vacío):

```
$ diff <(sed -n '3,11p' .../herramientas/rojos-base.txt | LC_ALL=C sort) <(LC_ALL=C sort ids-base.txt)
IDÉNTICOS: los 9 fallan igual en la base
```

Por qué falla cada uno:

| ID | Por qué falla en la base |
|---|---|
| `tests/coolify.bats\|sshd con Coolify: sshd -T da root solo desde el contenedor de Coolify (ni desde el resto de su red)` | OpenSSH 10.2 de este equipo: `sshd -T` ya no imprime `permitrootlogin without-password` |
| `tests/despachador.bats\|pki: EKU serverAuth con el SAN pedido para el servidor y clientAuth con su CN para los clientes` | la versión de OpenSSL de este equipo no imprime el EKU como el test espera |
| `tests/hermes-estado.bats\|hermes-estado: sudoers renderizado valida con visudo` | `visudo` de este equipo: «missing line terminator» en la línea de Hermes |
| `tests/hermes-estado.bats\|hermes-estado-lanzador: ninguna variable del agente llega a sudo (entorno vacío)` | el stub `env` no se encuentra con el PATH restringido (`coreutils: unknown program 'env-stub'`) |
| `tests/hermes-gh.bats\|hermes-gh-lanzador: ninguna variable del agente llega a sudo (entorno vacío)` | íd |
| `tests/hermes-gh.bats\|hermes-gh-lanzador: los argumentos llegan intactos a sudo (incluido uno con espacios)` | íd |
| `tests/islas-hermes.bats\|sudoers-hermes.j2: renderizado pasa visudo -cf` | `visudo` de este equipo (la misma línea de Hermes) |
| `tests/tenants-host.bats\|sudoers: solo los scripts fijos con sus subcomandos, sin pty ni registro de entrada; visudo lo acepta` | `visudo` de este equipo: «unknown setting: 'log_input'» |
| `tests/vpn-acceso-kernel.bats\|setup_file failed` | `IMAGEN_NO_DISPONIBLE`: falta `redis:7@sha256:…` en este equipo |

Esos 9 IDs se agregaron a `herramientas/rojos-base.txt` (archivo de trabajo del arquitecto, **no se commitea**),
que es lo que el plan pide para la tarea 4: «se agrega su ID exacto a `rojos-base.txt` con la evidencia de la base
en el informe, nunca un nombre suelto ni un comodín». **Ninguno de esos tests lo crea ni lo modifica este plan**:
son de `roles/ssh`, `roles/hermes`, `roles/tenants_host` y del verificador de kernel, y fallan igual en `a318168`.

El worktree de la base ya se borró (`git worktree remove --force /home/cesar/ai-worktrees/_base-desplegar-comando`).

### El registro de la suite completa

En la ronda 1 la corrida de la suite completa quedó registrada con la salida **fuera** del bloque (la línea `inicio`
se movió a mano). En la ronda 2 el comando se volvió a correr **en serie, sin ninguna otra verificación en paralelo**
(para que las marcas no se intercalen) y con `verificar.sh`, que escribe solo. El bloque que quedó, al final de
`verificacion.txt`:

```
### VERIFICAR inicio tarea=4 rojo=0 cmd=bash .superpowers/minimax/desplegar-comando/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt tests/*.bats
COMPUERTA_SUITE_OK 11 rojos conocidos
### VERIFICAR fin tarea=4 rojo=0 exit=0
```

Los 11 rojos son los 2 de los 27 del barrido (medidos por el arquitecto) más los 9 de la base cuya evidencia está
arriba. El bloque roto de la ronda 1 se dejó tal cual: **no se edita el archivo de evidencia a mano**.

### Escáneres

- `red-team-fuzzer .` → 0 alto, 0 medio (sobre el diff contra `3f3bf55`, 29 archivos).
- `universal-pattern-detector --with-semgrep .` → 0 alto, 0 medio, **1 bajo**: «Alta Complejidad Ciclomática» en
  `main` de `scripts/hefesto-esquema.py` (11 ramas, umbral 10), y el detector propone *Chain of Responsibility*.
  **No se refactorizó**: el arquitecto decidió que esta solución no amerita patrón de diseño, y el plan copió la
  forma exacta del CLI. El hallazgo es BAJO y la salida del escáner es 0 (el plan solo obliga a corregir cuando el
  escáner sale 1, es decir, un hallazgo alto).

## Desviaciones y decisiones (las que el arquitecto tiene que saber)

1. ~~**La ruta de un error `required` se reporta en dos líneas.**~~ **Resuelto en la ronda 2**: era una desviación
   mal justificada (la revisión 1 la desmintió: el test que la sostenía espera la ruta del objeto, no la del
   campo). El validador emite ahora **una** línea por error, en la ruta de `error.absolute_path`, como manda el
   contrato; se borró el código que inventaba la segunda ruta y se agregó un test que lo fija. Ver «Ronda 2».
2. **Un documento vacío (o un YAML/JSON `null`) se trata como ilegible**: `error: no se pudo leer <archivo> como
   YAML/JSON` y salida 2. El plan solo define el 2 para «inexistente o que no parsea»; un archivo vacío sí parsea,
   pero no es un documento. Ningún test del plan cubre ese caso.
3. **`bin/hefesto` lista los scripts, no los nombres de subcomando**: la línea de stderr es
   `subcomandos: hefesto-esquema hefesto-graduacion hefesto-islas-lista` (lectura literal de «la lista de los
   scripts hefesto-* menos doctor»). El subcomando que se escribe es el que va después de `hefesto`.
4. El `ci.yml` instala `jsonschema==4.23.0` (fijado, como pide el plan) mientras que en local hay 4.19.2: los 28
   tests de las tareas 1 y 2 (en la ronda 1) se corrieron **con las dos versiones** y dan lo mismo.
5. **Orden de las marcas de `verificacion.txt`.** La compuerta de la suite completa tarda ~40 min, así que en la
   ronda 1 se lanzó en segundo plano y, mientras corría, se registraron las demás verificaciones: sus marcas
   quedaron intercaladas y el protocolo de `verificar.sh` empareja cada `inicio` con el `fin` que viene después.
   Para arreglarlo se movió **a mano** la línea de `inicio` de esa corrida, y el bloque quedó sin salida (la línea
   `COMPUERTA_SUITE_OK 11 rojos conocidos` quedó fuera del bloque). **Eso no debiera hacerse: editar el archivo
   de evidencia a mano le quita el valor.** En la ronda 2 el comando se volvió a correr **en serie, sin ninguna otra
   verificación en paralelo**, con `verificar.sh` (que escribe solo); el bloque nuevo está al final del archivo,
   con la salida dentro y `exit=0`. El bloque roto de la ronda 1 se dejó tal cual (no se edita la evidencia a mano):
   el registro íntegro queda en `verificacion.txt`, y el bloque que vale es el último.

## Avisos para los otros carriles (salen del Diagnóstico del plan; no se tocaron aquí)

- **graduar (hefesto-scaffold)** tiene que subir su ejemplo y su esquema a `puertos.health {puerto, ruta}`,
  `plan: intermedio` (declara categorías de datos personales) y `aprobacion_cliente`. Hasta entonces un
  `graduacion.json` real sale `ESQUEMA_INVALIDO` en `--proyecto`. La compatibilidad real con el
  `ejemplo-aprobado.json` de graduar queda pendiente del carril `graduar-contrato-v1` (dev-2c): aquí solo se
  versiona y valida el fixture de este repo (`tests/fixtures/graduacion/aprobado.json`, con su huella).
- **`smoke.cmd` es un argv**, no un texto: `desplegar-firma-canales` y `desplegar-tablero-costo` tienen que
  aceptar el arreglo y unirlo con `join(" ")`.
- **`respaldo.conteos` ya no admite `consulta`**: `desplegar-restauracion` tiene que quitar su rama `consulta`.

## Lo que este plan NO entrega

`hefesto asignar`, `hefesto desplegar <cliente>` (`--solo-preparar`, `--proyecto`), `--aplicar`, `--cortar`,
`--retirar`, `hefesto estado`, el túnel y el DNS por la API de Cloudflare, ni el generador de isla desde ficha
(`--ficha`): según el propio plan, son los planes `desplegar-comando-b` y `desplegar-comando-2`, sobre esta misma
rama.
