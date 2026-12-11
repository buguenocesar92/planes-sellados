# Plan rescate-extract-ir-red-interna-r3: candado de red interna para extract-ir en isla-desplegar (infra-contabo)

> **Re-sellado (11-dic):** el plan **no cambia** (mismo texto que el r3 del 4-dic); lo que cambia es la **base** y el contador de rondas. La purga del estado dejó `base.txt` en `3f3bf55` (la fusión del PR #64, un punto viejo de la rama base): con esa base el diff del carril arrastraba el trabajo de **otros** carriles que entran por las fusiones de `origin/feature/hefesto-desplegar` (249 archivos, +22.942), y por eso la ronda 3 los marcó como «fuera de alcance». La base correcta es **`34b4040`**, la punta de `origin/feature/hefesto-desplegar` contra la que se abrió el PR #85 (`e92440b` = fusión de este carril): con ella el diff son **29 archivos, +1.784/−10**, que es exactamente la contribución del carril (el candado `red_interna`), sin un solo archivo ajeno. Las revisiones previas (1, 2 y 3) quedan copiadas en anexos `anexo-revision-N-previa.md` de esta carpeta. **Crítica del plan:** la cadena por defecto no respondió — Copilot sin créditos (cuota), DeepSeek sin saldo (402), Opus no se llama desde una sesión MiniMax y Antigravity (cuentas 1 y 2) respondió 429 «Individual quota reached» (reinicia en ~52 h) — así que se sella con `ARQ_CRITICA_PLAN=0` y este motivo por escrito, como autorizó César.

> **r3 (4-dic):** reemplaza a r2, que se detuvo en la Tarea 1 (bloque 5): «el mensaje de error no incluye los valores del bloque» falló porque la forma que el plan exigía (`loop_var: isla`) hace que Ansible vuelque la isla completa en el resultado del ítem fallido. El defecto era del plan; la Tarea 1 ahora fija el bucle por índice con la isla en `vars`. r2 no dejó commits; el arquitecto restauró `roles/islas/tasks/validar.yml` y `schemas/isla-v1.schema.json` y borró el `tests/islas-red-interna-validar.bats` sin seguimiento que había escrito el guion. Base: 637d5b2.

> **r2 (4-dic):** reemplaza al sellado `rescate-extract-ir-red-interna`, cuyo intento 1 se descartó sin commits: Codex escribió en `roles/islas/tasks/validar.yml:173` la expresión del ítem 9 de la Tarea 1 tal como la daba el plan (`- 'extract-ir-cliente' in …`), YAML inválido. El defecto era del plan; el ítem 9 ahora fija la forma YAML exacta. Antes del bloque 0 el arquitecto restauró `roles/islas/tasks/validar.yml` y `schemas/isla-v1.schema.json` (`git restore`, solo esos dos, sin commits del intento). Mismo HEAD base 637d5b2.

> Regla de César del 2-dic, 02:30: sin CI/CD en el Xeon. Local solo el test puntual por carga-segura; la suite completa la corre el CI del PR. Zona sensible: crítica de otra casa y APROBADO provisional hasta Opus.

Contexto: el plan Rescate 4B de hefesto-scaffold (edc3db2f, `.superpowers/minimax/rescate-plan-mapeo/plan.md`, líneas 2938-3213) agrega un adaptador que llama a `extract-ir`. `RESCATE_EXTRACT_IR_RED_INTERNA=true` solo puede ponerse si infra tiene un candado. Este plan construye ese candado en infra-contabo. **Este carril no declara `red_interna` en ninguna isla real: poner `red_interna` en una isla real lo decide César.**

Base del carril: `origin/feature/hefesto-desplegar` (PR #66): ahí ya existen `desplegar.json`, la firma y el smoke de `isla-desplegar`.

Nombres comunes y reglas: el contrato de hefesto-scaffold `af8fae12` (`.superpowers/minimax/rescate-compose-extract-ir/plan.md`, `ValidadorComposeExtractIr`: «Contrato con infra», líneas 130-171, constantes, «Normalización», «Dos modos», «Reglas exactas de `motivo`» 1-15 y los 10 fixtures con su sha256). Constantes: red `rescate-ir`; `SERVICIO` `extract-ir` (`user: "10001:10001"`), `CONSUMIDOR` `worker-rescate` (`user: "82:82"`), los dos con `group_add: ["10010"]` (`GRUPO`); `URL` `http://extract-ir:8000/importer/v1/extract-ir`; `CARPETA` `/run/secrets/extract-ir`; `TOKEN_FILE` `/run/secrets/extract-ir/token`; `VARIABLES` `RESCATE_EXTRACT_IR_URL`, `RESCATE_EXTRACT_IR_TOKEN_FILE`, `RESCATE_EXTRACT_IR_RED_INTERNA` en `worker-rescate`; `HEFESTO_IMPORTER_TOKEN_FILE` en `extract-ir`; `ORIGEN` `${ISLA_SECRETOS}/extract-ir-cliente` (renderizado en infra: `/var/lib/islas-secretos/<slug>/extract-ir-cliente`); `MONTAJE` = bind `ORIGEN` → `CARPETA` con `read_only: true`, en los dos. Consumidor del token en infra: `extract-ir-cliente` (uid 10001, gid 10010, modo `0440`), archivo `token`.

## Diagnóstico

- **Nombre del proyecto compose.** `isla-desplegar` llama a compose sin `-p` (`compose()`, `:94-98`, con `compose_args` de `:77-81`: `--project-directory "$PROYECTO" --env-file "$ENV_FILE"` y los `-f`), y `app.env.j2` no define `COMPOSE_PROJECT_NAME` (solo `ISLA_SLUG`, `app.env.j2:21`). El nombre lo fija el compose de la app: en hefesto-scaffold `docker-compose.endurecido.yml:31` y `docker-compose.prod.yml:26`, `name: ${ISLA_SLUG:?ISLA_SLUG sin definir (¿falta --env-file "$ISLA_ENV_FILE"?)}` (verificado en `deps-hefesto-scaffold`, `52c11d08`). Una app que no lo declare tomaría el nombre de la carpeta (`repo`): el candado no lo supone, lo comprueba con el motivo `nombre_proyecto` (el último del orden, acordado con hefesto-scaffold) y la paridad corre sin `-p`, en una carpeta `repo`, como en producción.

**Base del carril: `origin/feature/hefesto-desplegar`** (PR #66, aún sin fusionar; leído en `/home/cesar/ai-worktrees/infra-contabo-desplegar-integracion` en `637d5b2`). El worktree de `main` NO tiene `desplegar.json` ni firma ni smoke: esta rama sí. El carril se construye en un worktree nuevo cortado de `origin/feature/hefesto-desplegar` (no de `main`) y su PR apunta a esa rama (o a `main` si #66 ya se fusionó). Todo `archivo:línea` de abajo es de esa rama.

- `roles/islas/files/isla-desplegar:42-58`: la ruta de `desplegar.json` es FIJA (`CONF=/var/lib/islas-preparado/${usuario#isla-}/desplegar.json`, línea 45); solo `ISLA_DESPLEGAR_MODO_TEST=1` junto a `ISLA_DESPLEGAR_CONF_TEST`/`_DUENO_TEST` la mueven y se rechazan en la copia instalada bajo `/usr/local` (líneas 48-58). `conf_confiable` (197-206) exige archivo regular, no enlace, dueño root, sin escritura de grupo/otros y carpeta de root; `conf_mal` (208-212) falla cerrado con `fallar configuracion`.
- `isla-desplegar:214-246`: `desplegar.json` (`version` 1, `slug`, `repo`, `canal`, `firma_saltar`, `smoke`) se lee de `$conf` con un `jq` que arma `campos` separados por `|`; los errores de forma van por `conf_mal`.
- `isla-desplegar:180-195` `secretos_faltan`: ya pide `docker compose config --format json` UNA vez (línea 183), imprime «consumidor/archivo» de secretos que faltan y, con la firma exigida, líneas `@imagen <servicio>` del mismo `config` (187-189); `cfg=""` descarta el JSON (191). El script principal las separa con `grep` (261-262) y falla: `@imagen` → `fallar configuracion` (263-266), secretos → `etapa=secretos` (267-271). Es el mecanismo que se reutiliza: la etapa nueva agrega líneas `@red <motivo>` a esta misma función y no vuelve a llamar a `config`.
- `isla-desplegar:141-146` `fallar <etapa>`; `248-254` ya imprime `DESPLIEGUE_FALLIDO … etapa=firma motivo=excepcion_vencida` (el formato con `motivo=` que la etapa nueva sigue); `118-131` `avisar` (buzón con contador en el nombre).
- Orden actual: conf (217-246) → excepción vencida (249-254) → `config`/secretos (256-271) → firma, que hace `docker pull` (273-305, línea 284) → `compose pull` (307-311) → `up`/ventana/smoke (313-320). La etapa `red_interna` va **justo después del bloque de secretos (271) y antes de la firma (273)**: ningún `pull`, `docker pull`, `up` ni alerta `ISLA_FIRMA_SALTADA` ocurre antes.
- `roles/islas/files/islas-vigia:97`: `re_buzon` acepta `etapa=(config|configuracion|secretos|pull|firma|atestacion|up|readyz|smoke)`; `red_interna` no pasaría al log.
- `roles/islas/templates/desplegar.json.j2` (existe en la rama): `{{ {version, slug, repo, canal, firma_saltar, smoke} | to_json }}`; lo escribe la tarea «Configuración de isla-desplegar (firma, canal y smoke) — isla {{ isla.slug }}» en `roles/islas/tasks/isla.yml:231-237` (dest `{{ islas_preparado }}/desplegar.json`, root, grupo `{{ islas_usuario }}`, 0640). Se reutilizan plantilla, tarea, dueño, modo y ruta; solo se agrega un campo.
- `tests/islas-desplegar-rol.bats:78-82` y `84-94` comparan el JSON renderizado byte a byte con las claves actuales: por eso `red_interna` **solo se agrega al JSON cuando la isla lo declara** (sin él el JSON no cambia). `:96-118` es el contrato rol ↔ script; `:120` fija la tarea de `isla.yml` por su nombre (no se renombra).
- `roles/islas/tasks/validar.yml:120-146` («Validar canal y smoke de cada isla (opcionales)»: assert en 120-141, `loop_control` con `loop_var`/`label` en 144-146) es el patrón de asserts con `fail_msg` sin valores (`ISLAS_SMOKE`); la tarea nueva de `red_interna` va **inmediatamente después** (tras la línea 146, antes de «Validar el runner de cada isla (opcional)», `:151`). En esta rama, «Validar los secretos como archivos de cada isla» está en `validar.yml:511-549` (no en 423-461, que es `main`): fija claves exactas `archivos,gid,uid[,modo]` y `modo` ∈ 0400/0440 y corre DESPUÉS de la tarea nueva, por eso el assert de `red_interna` protege él mismo cada acceso a `secretos_archivos`.
- `roles/islas/tasks/secretos-archivo.yml:14-23` crea la carpeta de cada consumidor `root:<isla>` `0750`: alcanza para los secretos que se montan como archivo suelto (`secrets: file:`, solo cuentan los permisos del archivo), **no** para una carpeta montada: en Docker rootless esa carpeta se ve dentro del contenedor como `65534:0 0750`, y `worker-rescate` (82 + grupo 10010) y `extract-ir` (10001 + 10010) caen en «otros» sin `x`: EACCES al abrir `token`. Por eso la Tarea 2 la pone en `0751` para los consumidores con `modo: '0440'` (paso para otros, sin lectura ni escritura; cambiar el grupo de la carpeta al gid derivado no sirve, porque la isla dejaría de resolver el origen del bind). `secretos-archivo.yml:26-36`: `ansible.builtin.copy` con `content:`, `no_log`, `diff: false`, `mode: "{{ islas_secreto.modo | default('0400') }}"`, sin `unsafe_writes` (escritura atómica de Ansible). `roles/islas/defaults/main.yml:181` `islas_secretos_dir`; `:186-203` `islas_secretos_archivos_todos` deriva uid/gid (`base + uid - 1`; 0 = la isla) y `modo` (por omisión `'0400'`; el consumidor del token declara `'0440'`, que `validar.yml:511-549` ya admite).
- Respaldos: `roles/respaldos/defaults/main.yml:49-54` (`respaldos_servidor_rutas`) y `roles/respaldos/vars/main.yml:16-30` (`respaldos_repos_islas`: `~/datos` y `~/.local/share/docker/volumes`): hoy `/var/lib/islas-secretos` no aparece; falta fijarlo con un test.
- Patrones de test: `tests/isla-desplegar.bats:12-34` (setup con `ISLA_DESPLEGAR_MODO_TEST`, `ISLA_DESPLEGAR_CONF_TEST`, `ISLA_DESPLEGAR_DUENO_TEST`, `COSIGN_BIN`, conf con `firma_saltar` vigente), `:39-46` (`config_con_secretos`), `:101-105` (`llamadas`, `buzon` que filtra `ISLA_FIRMA_SALTADA`, `estado_previo`); `tests/isla-desplegar-firma.bats:36-47` (helper `conf`); stub `tests/stubs/isla-desplegar-docker` (`config` imprime `STUB_CONFIG`); `tests/islas-secretos-archivo.bats:21-27` (`validar()`), `:38-50`, `:57-69`, `:91-119` (en esta rama, `637d5b2`: `validar()`, derivado, mutaciones jq, tareas reales con `tests/render/tareas.yml` y `tarea` de `tests/ayudante.bash`).
- `yq` v4, `yamllint` y ansible-core 2.21 (pipx) están en `~/.local/bin`; el CI fija ansible-core 2.21.5 (`.github/workflows/ci.yml:20`). Los comandos de verificación usan `env PATH=$HOME/.local/bin:/usr/bin:$PATH`: `~/.local/bin` PRIMERO (con `/usr/bin` primero correría el ansible-core de Debian, que imprime el `fail_msg` partido en varias líneas); `/usr/bin` aporta `jq`, `shellcheck` y `python3`.
- `make shellcheck` (`Makefile:96-97`, lista `SCRIPTS_SH` en `:72-86`) incluye `roles/islas/files/isla-desplegar` e `islas-vigia`, pero NO `tests/*.bash`; el job `lint` del CI corre `yamllint -s .` y `make shellcheck` (`ci.yml:162-170`).

**Alcance de seguridad del candado (declarado):** el candado protege contra un compose mal armado o un cambio accidental (o un compose de la app comprometido que intente salir de la red interna), **no contra un usuario de isla hostil**: `isla-desplegar` lo corre el propio usuario de la isla, que ya controla su dockerd rootless. Lo que sí se exige: el bloque `red_interna` solo se lee del `desplegar.json` que escribe root en `/var/lib/islas-preparado/<slug>/` (ruta fija; `conf_confiable`), y **este carril no agrega ninguna variable de entorno ni override nuevo** que pueda apuntar el candado fuera de esa ruta: se usan solo los `ISLA_DESPLEGAR_*_TEST` ya existentes (inertes en la copia instalada). Un test lo fija (Tarea 3).

Diseño que cierra el plan (resumen):
- Campo opcional por isla `red_interna: {red, servicios: [worker-rescate, destino], destino, url_variable, token: {consumidor, archivo, ruta_contenedor}}`, con los valores exactos del contrato; el consumidor del token es exactamente uid 10001, gid 10010, modo `'0440'` (Tarea 1).
- El rol agrega al `desplegar.json` existente la clave `red_interna` (el bloque más `secretos: <islas_secretos_dir>/<slug>` y `token_uid`/`token_gid` = dueño derivado del token en el host), solo si la isla lo declara (Tarea 2). Sin la clave = isla sin candado.
- Etapa `red_interna` tras `config`/secretos y antes de la firma/`pull`, sobre el mismo JSON de `config` (Tareas 3 y 4): el contrato de hefesto-scaffold en modo renderizado, portado a jq (`CANDADO_JQ`, Tarea 3), más los añadidos de infra.
- Salida: stdout `DESPLIEGUE_FALLIDO etiqueta=<e> etapa=red_interna motivo=<m>`, aviso `ISLA_DESPLIEGUE_FALLIDO … etapa=red_interna`.

Motivos, en el orden del contrato (el primero que aplica manda; antes de todos, una `red_interna` con mala forma en `desplegar.json` sale por `conf_mal`, `etapa=configuracion`, sin `motivo=`):

| # | Motivo | Cuándo (modo renderizado; detalle en el contrato y en `CANDADO_JQ`) |
|---|---|---|
| 1 | `red_interna_sin_bloque` / `bloque_incompleto` / `sin_bloque` | falta `rescate-ir`, `extract-ir` o `worker-rescate`: interruptor en `'true'` / algo del rescate a medias (uno de los tres, una `RESCATE_EXTRACT_IR_*` o el grupo 10010) / nada |
| 2 | `network_mode` | `worker-rescate` o `extract-ir` con `network_mode`; **infra:** otro servicio con `network_mode` presente y distinto de `none` (`host`, `service:…`, `container:…`, …) |
| 3 | `red_externa` | `rescate-ir` con `external` distinto de `false` (ausente o `false` pasa: Choque 10) o con `name` distinto de `<proyecto>_rescate-ir`; redes de `extract-ir` ≠ `[rescate-ir]`; `extract-ir` con `ports` |
| 4 | `red_no_interna` | `rescate-ir.internal` ≠ `true` |
| 5 | `tercer_servicio` | servicios en `rescate-ir` ≠ exactamente los dos |
| 6 | `alias_tercero` | `hostname`/`container_name`/`extra_hosts`/`aliases` `extract-ir` en otro servicio; `links`/`external_links` hacia `extract-ir` (lista o mapa, incluido `otro:extract-ir`) desde un servicio distinto de los dos |
| 7 | `token_otro_servicio` | `RESCATE_EXTRACT_IR_*` fuera de `worker-rescate`; un tercero con montaje que toca el token o `secrets`/`configs` que menciona `extract-ir`; **infra:** un tercero con bind de un ancestro del archivo del token (hasta `/`) o con un `source` sin normalizar (`//`, `/./`, `/../`, o que termina en `/.` o `/..`); `volumes_from` no vacío en cualquier servicio (también `worker-rescate` y `extract-ir`); `pid` o `ipc` `host`, `service:…` o `container:…` en cualquier servicio (tercero o el par: con `/proc/<pid>/root` se llega al token); **infra, chequeo f:** un bind o `driver_opts.device` de un tercero que, resuelto con `realpath -m`, es el token o un ancestro (enlace simbólico versionado en el repo de la app); un tercero que referencia un `secrets`/`configs` de nivel superior con `file`, o un volumen con `driver_opts.device`, que llega al token, a un ancestro o a una ruta sin normalizar |
| 8 | `grupo_token` | `user` ≠ `USUARIOS` o `group_add` ≠ `["10010"]` en los dos; el grupo 10010 en otro servicio; **infra:** otro servicio con `user` de uid 10001 o gid 10010 |
| 9 | `variables_incompletas` | a `worker-rescate` le falta alguna de `VARIABLES` |
| 10 | `url_host` | `RESCATE_EXTRACT_IR_URL` ≠ `URL` |
| 11 | `variables_incompletas` | `RESCATE_EXTRACT_IR_RED_INTERNA` ≠ `'true'` |
| 12 | `token_archivo_suelto` | `TOKEN_FILE` distinto en un lado; no hay exactamente un bind de origen válido a `CARPETA` en cada lado; otro montaje o `secrets` del token en el cliente. Origen válido: absoluto, termina en `/extract-ir-cliente`, sin `//`, `/./`, `/../` y, **en infra**, igual a `/var/lib/islas-secretos/<slug>/extract-ir-cliente` |
| 13 | `token_montaje_rw` | alguno de los dos montajes sin `read_only: true` |
| 14 | `extract_ir_sin_endurecer` | `extract-ir` sin el endurecimiento del contrato (imagen `<proyecto>-extract-ir:`, `user`, `read_only`, `cap_drop`, `no-new-privileges`, `restart`, límites, healthcheck, sin claves prohibidas, `tmpfs` seguros, sin variables LLM/Anthropic/token plano) |
| 15 | `nombre_proyecto` | **el último**: el nombre del proyecto (`.name` renderizado) ≠ el slug de la isla (en modo fuente, el contrato pide que `name` empiece por `${ISLA_SLUG`). Las reglas anteriores usan el slug (`--arg slug`), no `.name`, para la red `<slug>_rescate-ir` y la imagen `<slug>-extract-ir:` |
| — | `isla_sin_red_interna` (**solo infra**) | la isla no declara `red_interna` y el compose trae el bloque completo |
| — | `token_archivo_invalido` (**solo infra**, chequeo f en bash) | con `red_interna` y sin motivo del jq: el archivo del token en el host no es regular, es enlace, está vacío o `stat -c '%a %u %g'` ≠ `440 <token_uid> <token_gid>` |

Compuerta: sin `red_interna` en la isla solo pasa `sin_bloque`; con `red_interna`, solo «sin motivo» (y luego el chequeo f).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es una función de validación lineal en un script de shell (una cadena de comprobaciones que devuelve el primer motivo): ninguna regla de conveniencia de Refactoring Guru (varias variantes intercambiables, estados con transiciones, creación compleja) se cumple, y un patrón agregaría capas en un script de ~160 líneas.

## Paso 0 (antes de la Tarea 1)

`make hooks && test "$(git config --get core.hooksPath)" = .githooks`. Si falla, es un bloqueo: el constructor PARA y lo reporta, sin seguir con ninguna tarea (opción B: es el bloque `tarea=0` del guion; si sale != 0, `construir-b.py` escribe `bloqueo.md` y para). Todos los commits del carril son `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`; nunca `-c core.hooksPath=/dev/null` ni `--no-verify`.

Lanzamiento: `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-extract-ir-red rescate-extract-ir-red-interna-r3` (opción B: Codex en sandbox escribe, el script verifica y commitea según «## Guion del ejecutor (opción B)»; nunca MiniMax).

## Tarea 1 — Forma de `red_interna` en `validar.yml`

Archivos: `schemas/isla-v1.schema.json` (agregar `red_interna` a `properties`: hoy `:7` tiene `"additionalProperties": false` y sin esto `make islas-validar` rechazaría una isla en `islas/<slug>.yml` que lo declare; desde la migración a `islas/`, `tests/ayudante.bash:117-119`, `vars_contabo`), `roles/islas/tasks/validar.yml` (tarea nueva insertada **después de la línea 146** (fin de «Validar canal y smoke de cada isla (opcionales)», `validar.yml:120-146`) **y antes del comentario de la línea 148** (`# El runner de GitHub es OPCIONAL…`, que con `:149-150` encabeza «Validar el runner de cada isla (opcional)», `:151`): nunca entre ese comentario y su tarea) y `tests/islas-red-interna-validar.bats` (nuevo).

Forma literal de la tarea: `ansible.builtin.assert` con `quiet: true`, `when: islas_lista[i].red_interna is defined`, el bucle **por índice** y la isla en `vars` de la tarea (r3: un ítem fallido de Ansible incluye la variable del bucle completa en el resultado aunque haya `label`; con `loop_var: isla` el fallo volcaba todo el bloque `red_interna`, y el test «el mensaje de error no incluye los valores del bloque» falló así en r2). Forma exacta:

```yaml
- name: Validar red_interna de cada isla (opcional)
  ansible.builtin.assert:
    that:
      - <reglas 1-10, con `isla.` como hoy>
    fail_msg: >-
      Isla {{ isla.slug }}: red_interna ...
    quiet: true
  vars:
    isla: "{{ islas_lista[i] }}"
  when: islas_lista[i].red_interna is defined
  loop: "{{ range(islas_lista | length) | list }}"
  loop_control:
    loop_var: i
    label: "{{ islas_lista[i].slug }}"
```

`when` usa `islas_lista[i]` (no `isla`): así no depende de cuándo evalúa Ansible los `vars` de la tarea. Probado por el arquitecto con ansible-core del Xeon: el fallo muestra solo `i: 0`, `assertion` y el `msg`; una isla sin el campo queda en `skipping`. `fail_msg: >-` cuya **primera línea empieza por `Isla {{ isla.slug }}: red_interna`** y no interpola ningún valor del bloque ni de `secretos_archivos`. Las aserciones de los tests buscan solo ese prefijo (`*"Isla calify: red_interna"*`), que ansible-core 2.21 (pipx, el del CI) imprime en una sola línea del `msg`: no dependen del formato de 2.16.

Reglas del assert, **en este orden literal** dentro de `that:` (Ansible evalúa la lista en orden y se detiene en la primera falsa, así que cada una protege a las siguientes). **Sin regex**: cada valor se compara con `==` contra la constante exacta del contrato, con un test `is string` antes donde la comparación sola no basta; `==` no lanza errores de plantilla con un número o una lista (un `is match` sobre un entero sí, y el mensaje ya no tendría `Isla calify: red_interna`):
1. `isla.red_interna is mapping`
2. `isla.red_interna.keys() | sort == ['destino', 'red', 'servicios', 'token', 'url_variable']`
3. `isla.red_interna.red is string` y luego `isla.red_interna.red == 'rescate-ir'`
4. `isla.red_interna.servicios is sequence`, `isla.red_interna.servicios is not string`, `isla.red_interna.servicios is not mapping`, `isla.red_interna.servicios | reject('string') | list | length == 0` y luego `isla.red_interna.servicios | sort == ['extract-ir', 'worker-rescate']` (exactamente 2, distintos, en cualquier orden)
5. `isla.red_interna.destino is string` y luego `isla.red_interna.destino == 'extract-ir'`
6. `isla.red_interna.url_variable is string` y luego `isla.red_interna.url_variable == 'RESCATE_EXTRACT_IR_URL'`
7. `isla.red_interna.token is mapping` y `isla.red_interna.token.keys() | sort == ['archivo', 'consumidor', 'ruta_contenedor']`
8. `isla.red_interna.token.consumidor is string` y `== 'extract-ir-cliente'`; `isla.red_interna.token.archivo is string` y `== 'token'`; `isla.red_interna.token.ruta_contenedor is string` y `== '/run/secrets/extract-ir'`
9. `isla.secretos_archivos | default({}) is mapping`, `'extract-ir-cliente' in isla.secretos_archivos | default({})`, `isla.secretos_archivos['extract-ir-cliente'] is mapping` (esta tarea corre ANTES de «Validar los secretos como archivos de cada isla», `validar.yml:511-549`, así que protege ella misma cada acceso), `isla.secretos_archivos['extract-ir-cliente'].archivos | default({}) is mapping` y `'token' in (isla.secretos_archivos['extract-ir-cliente'].archivos | default({}))` (con el `default`: sin `archivos`, una variable indefinida daría un error de plantilla sin `fail_msg`). **Forma YAML exacta (r2):** en `that:` toda expresión que empiece con comilla va entera entre comillas dobles, porque una línea de lista YAML que empieza con `'` termina el escalar en la comilla de cierre y el resto rompe el parseo (el intento 1 falló así en `validar.yml:173`). Estas dos líneas se escriben literalmente así:
   ```yaml
          - "'extract-ir-cliente' in (isla.secretos_archivos | default({}))"
          - "'token' in (isla.secretos_archivos['extract-ir-cliente'].archivos | default({}))"
   ```
   y ninguna otra línea de `that:` empieza con `'` o `"` sin cerrar el escalar completo
10. **la entrada del consumidor del token es exactamente `uid` 10001, `gid` 10010 y `modo` `'0440'` declarado**: `(… .uid | default('') | string) == '10001'`, `(… .gid | default('') | string) == '10010'`, `(… .modo | default('') | string) == '0440'` (sin `modo` falla, porque el derivado pondría 0400). Motivo: dos consumidores con uid distinto leen el token (`worker-rescate` 82:82 y `extract-ir` 10001:10001) por el grupo dedicado 10010; 0400, 0444, 0640 o 0600 no sirven.

Las constantes son las del contrato de hefesto-scaffold, las mismas que usa el candado de `isla-desplegar` (que no acepta otras): por eso no hacen falta regex de forma (`red` `^[a-z0-9]…`, `url_variable` sin `ISLA_`, `ruta_contenedor` sin `..`); los casos del test que los ejercitaban (`"Rescate"`, `"a b"`, `5`, `"../x"`, `"/run/../etc"`, …) fallan igual por la constante.

Propiedad nueva del esquema (forma exacta; comprobada por el arquitecto con `jsonschema` `Draft202012Validator`: `check_schema` pasa, la forma completa y `servicios` en el otro orden pasan; `otra`, `red: "otra-red"`, `servicios` repetidos y otra `ruta_contenedor` fallan):
```json
"red_interna": {
  "type": "object",
  "additionalProperties": false,
  "required": ["red", "servicios", "destino", "url_variable", "token"],
  "properties": {
    "red": {"const": "rescate-ir"},
    "servicios": {
      "type": "array",
      "minItems": 2,
      "maxItems": 2,
      "uniqueItems": true,
      "items": {"enum": ["worker-rescate", "extract-ir"]}
    },
    "destino": {"const": "extract-ir"},
    "url_variable": {"const": "RESCATE_EXTRACT_IR_URL"},
    "token": {
      "type": "object",
      "additionalProperties": false,
      "required": ["consumidor", "archivo", "ruta_contenedor"],
      "properties": {
        "consumidor": {"const": "extract-ir-cliente"},
        "archivo": {"const": "token"},
        "ruta_contenedor": {"const": "/run/secrets/extract-ir"}
      }
    }
  }
}
```
(Con el mismo formato del archivo: una clave por línea, como el resto de `isla-v1.schema.json`.)

Tests de aceptación (`tests/islas-red-interna-validar.bats`):

```bash
#!/usr/bin/env bats
# red_interna por isla (plan rescate-extract-ir-red-interna-r3, tarea 1): forma estricta del bloque que habilita el
# candado de red de isla-desplegar. Nombres comunes con hefesto-scaffold: red rescate-ir, servicios worker-rescate y
# extract-ir; el token lo leen los dos por el grupo 10010 (consumidor extract-ir-cliente 10001:10010, modo 0440).
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
RELLENO=$(printf 'x%.0s' {1..24})
SA='{"app": {"uid": 82, "gid": 82, "archivos": {"app_key": "APP_KEY", "db_password": "DB_PASSWORD"}},
  "db": {"uid": 999, "gid": 999, "archivos": {"db_password": "DB_PASSWORD"}},
  "cloudflared": {"uid": 65532, "gid": 65532, "archivos": {"tunnel_token": "CLOUDFLARED_TUNNEL_TOKEN"}},
  "extract-ir-cliente": {"uid": 10001, "gid": 10010, "modo": "0440", "archivos": {"token": "EXTRACT_IR_TOKEN"}}}'
RI='{"red": "rescate-ir", "servicios": ["worker-rescate", "extract-ir"], "destino": "extract-ir",
  "url_variable": "RESCATE_EXTRACT_IR_URL",
  "token": {"consumidor": "extract-ir-cliente", "archivo": "token", "ruta_contenedor": "/run/secrets/extract-ir"}}'
CALIFY=$(jq -c --argjson sa "$SA" --argjson ri "$RI" '. + {secretos_archivos: $sa, red_interna: $ri}' <<<'{"slug": "calify",
  "entrada": "tunel", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24", "dominio": "api.calify.test",
  "repo": "buguenocesar92/calify-fit-api", "recursos": {"cpus": 5, "memoria": "5G", "pids": 2048},
  "secretos_requeridos": ["APP_KEY", "DB_PASSWORD"]}')
SECRETOS="{\"calify\": {\"APP_KEY\": \"k$RELLENO\", \"DB_PASSWORD\": \"db$RELLENO\",
  \"CLOUDFLARED_TUNNEL_TOKEN\": \"t$RELLENO\", \"EXTRACT_IR_TOKEN\": \"e$RELLENO\"}}"

validar() {
  local lista=$1
  shift
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" -e islas_activo=true -e "{\"islas_lista\": $lista}" \
    -e "{\"islas_secretos\": $SECRETOS}" "$@" </dev/null 2>&1
}

@test "validar red_interna: la forma completa pasa (consumidor del token 10001:10010, modo 0440)" {
  run validar "[$CALIFY]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validar red_interna: una isla sin el campo sigue pasando (es opcional)" {
  run validar "[$(jq -c 'del(.red_interna)' <<<"$CALIFY")]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validar red_interna: cada forma inválida falla nombrando la isla y sin mostrar valores" {
  local mod
  for mod in \
    '.red_interna = "x"' '.red_interna = []' '.red_interna.otra = 1' 'del(.red_interna.red)' \
    'del(.red_interna.destino)' 'del(.red_interna.url_variable)' 'del(.red_interna.token)' \
    '.red_interna.red = "Rescate"' '.red_interna.red = "-ir"' '.red_interna.red = "a b"' \
    '.red_interna.red = ("a" * 64)' '.red_interna.red = 5' \
    '.red_interna.servicios = "worker-rescate,extract-ir"' '.red_interna.servicios = ["worker-rescate"]' \
    '.red_interna.servicios = ["worker-rescate", "worker-rescate"]' \
    '.red_interna.servicios = ["worker-rescate", "extract-ir", "otro"]' \
    '.red_interna.servicios = ["worker-rescate", "Extract-IR"]' '.red_interna.servicios = ["worker-rescate", "../x"]' \
    '.red_interna.destino = "otro"' '.red_interna.destino = 3' \
    '.red_interna.url_variable = "url"' '.red_interna.url_variable = "ISLA_URL"' \
    '.red_interna.url_variable = ("A" * 65)' \
    '.red_interna.token = "x"' '.red_interna.token.otra = 1' 'del(.red_interna.token.archivo)' \
    'del(.red_interna.token.consumidor)' 'del(.red_interna.token.ruta_contenedor)' \
    '.red_interna.token.consumidor = "app-x"' '.red_interna.token.consumidor = "db"' \
    '.red_interna.token.archivo = "otro"' \
    '.red_interna.token.ruta_contenedor = "run/x"' '.red_interna.token.ruta_contenedor = "/run/../etc"' \
    '.red_interna.token.ruta_contenedor = "/run/a b"' '.red_interna.token.ruta_contenedor = "/run/otra"' \
    '.red_interna.red = "otra-red"' '.red_interna.servicios = ["app", "extract-ir"]' '.red_interna.url_variable = "OTRA_URL"' \
    '.red_interna.servicios = ["worker-rescate", "otro"]' \
    '.secretos_archivos["extract-ir-cliente"].modo = "0400"' '.secretos_archivos["extract-ir-cliente"].modo = "0444"' \
    '.secretos_archivos["extract-ir-cliente"].modo = "0640"' '.secretos_archivos["extract-ir-cliente"].modo = "0600"' \
    'del(.secretos_archivos["extract-ir-cliente"].modo)' \
    '.secretos_archivos["extract-ir-cliente"].uid = 82' '.secretos_archivos["extract-ir-cliente"].gid = 10001' \
    '.secretos_archivos["extract-ir-cliente"].gid = 82' '.secretos_archivos["extract-ir-cliente"] = "x"' \
    '.secretos_archivos = []' 'del(.secretos_archivos)' 'del(.secretos_archivos["extract-ir-cliente"].archivos)' \
    '.secretos_archivos["extract-ir-cliente"].archivos = {"otro": "EXTRACT_IR_TOKEN"}'; do
    run validar "[$(jq -c "$mod" <<<"$CALIFY")]"
    [ "$status" -ne 0 ] || { echo "pasó: $mod"; false; }
    [[ "$output" == *"Isla calify: red_interna"* ]] || { echo "otro motivo: $mod"; echo "$output"; false; }
  done
}

@test "esquema isla-v1: red_interna con la forma exacta pasa por scripts/hefesto-esquema.py; otra clave u otra red fallan" {
  local base="$RAIZ/tests/fixtures/esquemas/isla-comando.yml" mod
  yq -o json -I0 '.' "$base" | jq -c --argjson ri "$RI" '. + {red_interna: $ri}' > "$BATS_TEST_TMPDIR/isla.json"
  run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$BATS_TEST_TMPDIR/isla.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  for mod in '.red_interna.otra = 1' '.red_interna.red = "otra-red"' '.red_interna.servicios = ["worker-rescate", "worker-rescate"]' \
    '.red_interna.token.ruta_contenedor = "/run/otra"'; do
    jq -c "$mod" "$BATS_TEST_TMPDIR/isla.json" > "$BATS_TEST_TMPDIR/mala.json"
    run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$BATS_TEST_TMPDIR/mala.json"
    [ "$status" -eq 1 ] || { echo "pasó: $mod"; echo "$output"; false; }
    [[ "$output" == *red_interna* ]]
  done
}

@test "validar red_interna: el mensaje de error no incluye los valores del bloque" {
  run validar "[$(jq -c '.red_interna.red = "Mal Nombre SENTINELA"' <<<"$CALIFY")]"
  [ "$status" -ne 0 ]
  [[ "$output" == *"Isla calify: red_interna"* ]]
  [[ "$output" != *SENTINELA* ]]
}
```

Verificación (rojo y verde):
- Rojo: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 1 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-validar.bats'`
- Verde: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-validar.bats tests/hefesto-esquemas.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/islas-red-interna-validar.bats'`
- Lint (el job `lint` del CI corre `yamllint -s .` y `ansible-lint`, `ci.yml:162-170`): `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint"'`

Commit local: `git -c core.fsmonitor=false commit --only -m "Valida la forma de red_interna por isla y en el esquema isla-v1 (token 0440 de 10001:10010)" -- schemas/isla-v1.schema.json roles/islas/tasks/validar.yml tests/islas-red-interna-validar.bats`.

## Tarea 2 — `red_interna` en el `desplegar.json` existente, etapa en el vigía, token 0440 y fuera de respaldos

Archivos: `roles/islas/templates/desplegar.json.j2` (existente: se agrega un campo), `roles/islas/files/islas-vigia:97` (agregar `|red_interna` **al final** de la alternancia de etapas, justo antes del `)`: `…|readyz|smoke|red_interna)$`), `roles/islas/tasks/secretos-archivo.yml` (la carpeta de cada consumidor, `:14-23`), `roles/islas/defaults/main.yml` (**solo el comentario** de `:177-179`: «Los directorios son de root (grupo de la isla, 0750)» pasa a «… 0750, o 0751 si el consumidor declara modo 0440»; ninguna variable cambia), `tests/islas-red-interna-infra.bats` (nuevo). **No** se crea otra plantilla, otra tarea ni otra ruta: la tarea `Configuración de isla-desplegar (firma, canal y smoke) — isla {{ isla.slug }}` de `isla.yml:231-237` sigue igual (mismo nombre, dest, owner root, grupo de la isla, 0640).

- `desplegar.json.j2`: terminar el diccionario con `| combine({'red_interna': isla.red_interna | combine({'secretos': …, 'token_uid': …, 'token_gid': …})} if isla.red_interna is defined else {}) | to_json`, donde `secretos` = `islas_secretos_dir ~ '/' ~ isla.slug`; `token_uid`/`token_gid` = `uid`/`gid` (enteros) del elemento de `islas_secretos_archivos_todos` con ese `slug`, `consumidor` y `archivo` (el dueño EN EL HOST tras el mapeo rootless: lo usa el chequeo f). Si hace falta un `set`, va dentro de la condición y con `{%- … -%}`: sin `red_interna` en la isla el archivo renderizado es byte a byte el de hoy (los tests existentes de `islas-desplegar-rol.bats` no cambian).
- `secretos-archivo.yml:14-23` (tarea «Carpeta de cada consumidor de secretos»): `mode` pasa a `"{{ '0751' if (islas_mis_secretos | selectattr('consumidor', 'equalto', islas_consumidor) | map(attribute='modo', default='0400') | map('string') | select('equalto', '0440') | list | length > 0) else '0750' }}"`: la carpeta de un consumidor con `modo: '0440'` queda `0751` (paso para otros, sin lectura ni escritura) para que los contenedores con el grupo extra lleguen al archivo; las demás siguen en `0750` (comprobado por el arquitecto con `tests/render/tareas.yml` sobre una copia: 751 para `extract-ir-cliente`, 750 para `app` y la carpeta de la isla, 440/400 los archivos). Actualizar el comentario de cabecera (`:1-5`). El `copy` (`:26-36`) no se toca: atómico, modo del derivado, sin `unsafe_writes`; el test lo fija.

Tests de aceptación (`tests/islas-red-interna-infra.bats`):

```bash
#!/usr/bin/env bats
# Tarea 2 del plan rescate-extract-ir-red-interna-r3: red_interna viaja como un campo más del desplegar.json existente
# (root:isla 0640) con la carpeta y el dueño derivado del token, el vigía acepta la etapa red_interna, el token se escribe
# 0440 (10001:10010 dentro del contenedor) de forma atómica, y la carpeta de secretos no entra en ningún repo restic.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
RESP="$RAIZ/roles/respaldos"
V="$R/files/islas-vigia"
S="$RAIZ/tests/stubs"
RELLENO=$(printf 'x%.0s' {1..24})
RI='{"red": "rescate-ir", "servicios": ["worker-rescate", "extract-ir"], "destino": "extract-ir",
  "url_variable": "RESCATE_EXTRACT_IR_URL",
  "token": {"consumidor": "extract-ir-cliente", "archivo": "token", "ruta_contenedor": "/run/secrets/extract-ir"}}'
SA='{"app": {"uid": 82, "gid": 82, "archivos": {"app_key": "APP_KEY"}},
  "extract-ir-cliente": {"uid": 10001, "gid": 10010, "modo": "0440", "archivos": {"token": "EXTRACT_IR_TOKEN"}}}'
CALIFY=$(jq -c --argjson sa "$SA" --argjson ri "$RI" '. + {secretos_archivos: $sa, red_interna: $ri}' <<<'{"slug": "calify",
  "entrada": "borde", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24", "dominio": "api.calify.test",
  "repo": "buguenocesar92/calify-fit-api", "recursos": {"cpus": 5, "memoria": "5G", "pids": 2048},
  "respaldo": {"plan": "intermedio"}}')
SECRETOS="{\"calify\": {\"APP_KEY\": \"k$RELLENO\", \"EXTRACT_IR_TOKEN\": \"t$RELLENO\"}}"

# conf <isla json> [más -e]: renderiza desplegar.json.j2 de esa isla en $BATS_TEST_TMPDIR/d.json.
conf() {
  local isla=$1
  shift
  renderizar "$R/templates/desplegar.json.j2" "$BATS_TEST_TMPDIR/d.json" -e "@$R/defaults/main.yml" \
    -e "{\"isla\": $isla, \"islas_lista\": [$isla]}" -i localhost, "$@"
}

@test "desplegar.json: con red_interna agrega un campo más (bloque, carpeta y dueño del token) y conserva los demás" {
  conf "$CALIFY"
  # subuid 300000000 + (2110 - 2100) * 65536 = 300655360; uid 10001 -> 300665360; gid 10010 -> 300665369.
  [ "$(jq -S -c '.red_interna' "$BATS_TEST_TMPDIR/d.json")" = "$(jq -S -c -n --argjson ri "$RI" \
    '$ri + {secretos: "/var/lib/islas-secretos/calify", token_uid: 300665360, token_gid: 300665369}')" ]
  [ "$(jq -c '[.version, .slug, .repo, .canal, .firma_saltar, .smoke]' "$BATS_TEST_TMPDIR/d.json")" = \
    '[1,"calify","buguenocesar92/calify-fit-api","estable",false,null]' ]
}

@test "desplegar.json: sin red_interna la clave no existe (el JSON es el de siempre, sin candado)" {
  conf "$(jq -c 'del(.red_interna)' <<<"$CALIFY")"
  [ "$(jq -c 'has("red_interna")' "$BATS_TEST_TMPDIR/d.json")" = false ]
  [ "$(jq -c . "$BATS_TEST_TMPDIR/d.json")" = \
    '{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":false,"smoke":null}' ]
}

@test "isla.yml: red_interna usa la misma tarea, plantilla, ruta, dueño y modo de siempre (sin otra plantilla ni ruta)" {
  run tarea roles/islas/tasks/isla.yml "Configuración de isla-desplegar (firma, canal y smoke) — isla {{ isla.slug }}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *'"src": "desplegar.json.j2"'* ]]
  [[ "$output" == *'"dest": "{{ islas_preparado }}/desplegar.json"'* ]]
  [[ "$output" == *'"owner": "root"'* ]]
  [[ "$output" == *'"group": "{{ islas_usuario }}"'* ]]
  [[ "$output" == *'"mode": "0640"'* ]]
  [ "$(ls "$R/templates" | grep -c 'desplegar')" -eq 1 ]
}

@test "islas-vigia: la etapa red_interna pasa al log; una etapa inventada sigue siendo inválida" {
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log" ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh" LOGGER_BIN=true
  export ISLAS_CONF="$BATS_TEST_TMPDIR/islas.conf" ISLAS_ESCUCHA=172.31.251.1 ISLAS_RED=islas ISLAS_BORDE=vps-ingress
  export DOCKER_BIN="$S/islas-docker" SS_BIN="$S/islas-ss" STUB_SS="$BATS_TEST_TMPDIR/ss.txt"
  export STUB_RED_CONTENEDORES="vps-ingress " ISLAS_BUZON="$BATS_TEST_TMPDIR/buzon"
  mkdir -p "$ESTADO_ALERTAS" "$ISLAS_BUZON/calify"
  : > "$LOG_ALERTAS"
  printf 'calify 2110 18010 18011\n' > "$ISLAS_CONF"
  : > "$STUB_SS"
  echo 'ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=red_interna' > "$ISLAS_BUZON/calify/1-1.alerta"
  echo 'ISLA_DESPLIEGUE_FALLIDO etiqueta=v3 anterior=v1 etapa=red_interna,x' > "$ISLAS_BUZON/calify/1-2.alerta"
  run "$V"
  grep -qx 'ISLA_DESPLIEGUE_FALLIDO isla=calify etiqueta=v2 anterior=v1 etapa=red_interna' \
    <(grep -E ' ISLA_DESPLIEGUE_FALLIDO( |$)' "$LOG_ALERTAS" | cut -d' ' -f2-)
  [ "$(grep -cE ' ISLA_BUZON_INVALIDO( |$)' "$LOG_ALERTAS")" -eq 1 ]
}

@test "token: derivado 0440, uid 10001 y gid 10010 del consumidor extract-ir-cliente dentro de la isla rootless" {
  printf '{{ islas_secretos_archivos_todos | to_json }}' > "$BATS_TEST_TMPDIR/sa.j2"
  renderizar "$BATS_TEST_TMPDIR/sa.j2" "$BATS_TEST_TMPDIR/sa.json" -e "@$R/defaults/main.yml" \
    -e "{\"islas_lista\": [$CALIFY]}" -i localhost,
  # subuid 300000000 + (2110 - 2100) * 65536 = 300655360; uid 10001 -> 300665360; gid 10010 -> 300665369.
  [ "$(jq -c '[.[] | select(.consumidor == "extract-ir-cliente") | [.archivo, .uid, .gid, .modo]]' \
    "$BATS_TEST_TMPDIR/sa.json")" = '[["token",300665360,300665369,"0440"]]' ]
}

@test "token: las tareas reales lo escriben 0440, con su dueño, y la reescritura es atómica (archivo nuevo, no in situ)" {
  local d="$BATS_TEST_TMPDIR/secretos" u g grupo mis ino1 ino2
  u=$(id -u)
  g=$(id -g)
  grupo=$(id -gn)
  # Sin root no se puede chown a 300665360:300665369: el dueño derivado se fija en el test anterior; aquí, el del test.
  mis=$(jq -cn --argjson u "$u" --argjson g "$g" '[{slug: "calify", consumidor: "extract-ir-cliente", archivo: "token",
    variable: "EXTRACT_IR_TOKEN", uid: $u, gid: $g, modo: "0440"}]')
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/secretos-archivo.yml" \
    -e "{\"isla\": $CALIFY, \"islas_secretos\": $SECRETOS, \"islas_mis_secretos\": $mis}" \
    -e "islas_secretos_dir=$d" -e "islas_usuario=$grupo" -e "islas_secretos_dueno=$(id -un)" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(stat -c '%a %u %g' "$d/calify/extract-ir-cliente/token")" = "440 $u $g" ]
  [ "$(cat "$d/calify/extract-ir-cliente/token")" = "t$RELLENO" ]
  ino1=$(stat -c %i "$d/calify/extract-ir-cliente/token")
  # Rotación: otro valor en sops. Ansible escribe un temporal en la misma carpeta y lo renombra: inodo distinto.
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/secretos-archivo.yml" \
    -e "{\"isla\": $CALIFY, \"islas_secretos\": {\"calify\": {\"APP_KEY\": \"k$RELLENO\", \"EXTRACT_IR_TOKEN\": \"nuevo$RELLENO\"}}, \"islas_mis_secretos\": $mis}" \
    -e "islas_secretos_dir=$d" -e "islas_usuario=$grupo" -e "islas_secretos_dueno=$(id -un)" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  ino2=$(stat -c %i "$d/calify/extract-ir-cliente/token")
  [ "$(cat "$d/calify/extract-ir-cliente/token")" = "nuevo$RELLENO" ]
  [ "$ino1" != "$ino2" ]
  [ "$(stat -c '%a' "$d/calify/extract-ir-cliente/token")" = 440 ]
  [[ "$output" != *"nuevo$RELLENO"* ]]
}

@test "token: las tareas reales dejan la carpeta del consumidor 0440 en 751 y las demás en 750" {
  local d="$BATS_TEST_TMPDIR/secretos" u g grupo mis
  u=$(id -u)
  g=$(id -g)
  grupo=$(id -gn)
  mis=$(jq -cn --argjson u "$u" --argjson g "$g" '[
    {slug: "calify", consumidor: "app", archivo: "app_key", variable: "APP_KEY", uid: $u, gid: $g, modo: "0400"},
    {slug: "calify", consumidor: "extract-ir-cliente", archivo: "token", variable: "EXTRACT_IR_TOKEN", uid: $u, gid: $g,
     modo: "0440"}]')
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/secretos-archivo.yml" \
    -e "{\"isla\": $CALIFY, \"islas_secretos\": $SECRETOS, \"islas_mis_secretos\": $mis}" \
    -e "islas_secretos_dir=$d" -e "islas_usuario=$grupo" -e "islas_secretos_dueno=$(id -un)" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(stat -c %a "$d/calify/extract-ir-cliente")" = 751 ]
  [ "$(stat -c %a "$d/calify/app")" = 750 ]
  [ "$(stat -c %a "$d/calify")" = 750 ]
  [ "$(stat -c %a "$d/calify/extract-ir-cliente/token")" = 440 ]
  [ "$(stat -c %a "$d/calify/app/app_key")" = 400 ]
}

@test "token: la tarea copy de secretos-archivo.yml no usa unsafe_writes (rename atómico: el lector nunca ve el archivo a medias)" {
  run tarea roles/islas/tasks/secretos-archivo.yml "Archivos de secretos de la isla {{ isla.slug }}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *'"ansible.builtin.copy"'* ]]
  [[ "$output" != *unsafe_writes* ]]
}

@test "respaldos: islas_secretos_dir no aparece en las rutas de ningún repo restic (respaldos_repos completo)" {
  printf '{{ respaldos_repos | to_json }}' > "$BATS_TEST_TMPDIR/r.j2"
  renderizar "$BATS_TEST_TMPDIR/r.j2" "$BATS_TEST_TMPDIR/r.json" -e "@$RESP/defaults/main.yml" \
    -e "@$RESP/vars/main.yml" -e "@$R/defaults/main.yml" -e islas_activo=true \
    -e "{\"islas_lista\": [$CALIFY]}" -i localhost,
  # El repo isla-calify existe y trae sus rutas (el test no pasa por vacío).
  [ "$(jq '[.[] | select(.nombre == "isla-calify")] | length' "$BATS_TEST_TMPDIR/r.json")" -eq 1 ]
  [ "$(jq '[.[] | select(.nombre == "isla-calify") | .rutas[]] | length' "$BATS_TEST_TMPDIR/r.json")" -gt 0 ]
  # Ninguna ruta de ningún repo (servidor, nfc, tenants, islas, adicionales) es la carpeta de secretos, está dentro de
  # ella ni es un ancestro suyo.
  [ "$(jq -r '[.[].rutas[]] | map(select(. as $r | "/var/lib/islas-secretos/calify/extract-ir-cliente/token"
    | (startswith(($r | rtrimstr("/")) + "/") or . == $r) or ($r | startswith("/var/lib/islas-secretos")))) | length' \
    "$BATS_TEST_TMPDIR/r.json")" -eq 0 ]
  # Ni los defaults, vars ni plantillas del rol respaldos nombran la carpeta.
  run grep -rn 'islas-secretos\|islas_secretos_dir' "$RESP/defaults" "$RESP/vars" "$RESP/templates"
  [ "$status" -eq 1 ]
}
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 2 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-infra.bats'`
- Verde: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 2 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-infra.bats tests/islas-desplegar-rol.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/islas-red-interna-infra.bats'`

(Los tests de token, tareas reales (salvo el de la carpeta 751), `unsafe_writes`, tarea de `isla.yml` y respaldos ya pasarían hoy: caracterizan lo que el candado supone. El rojo es el del archivo completo. `islas-desplegar-rol.bats` va solo en el verde, como regresión del JSON que no debe cambiar sin `red_interna`.)

- Lint: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 2 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint"'`

Commit local: `git -c core.fsmonitor=false commit --only -m "Lleva red_interna al desplegar.json, abre la carpeta del token 0751 para su grupo y acepta la etapa en el vigía" -- roles/islas/templates/desplegar.json.j2 roles/islas/tasks/secretos-archivo.yml roles/islas/defaults/main.yml roles/islas/files/islas-vigia tests/islas-red-interna-infra.bats`.

## Tarea 3 — Fixtures compartidos (byte a byte), normalizador local y candado `red_interna` (contrato completo y compuerta)

Archivos: `tests/fixtures/extract-ir/*.yml` (10, nuevos, copia byte a byte de hefesto-scaffold), `tests/red-interna.bash` (ayudantes, nuevo), `tests/isla-red-interna-abc.bats` (nuevo), `tests/islas-red-interna-infra.bats` (un test más, rol ↔ script), `roles/islas/files/isla-desplegar` (modificado: conf, `secretos_faltan` y bloque principal de esta rama), `.ansible-lint` (agregar `- tests/fixtures/extract-ir/` a `exclude_paths`, tras `docs/plantillas/isla/`: el job `lint` del CI corre `ansible-lint` sobre todo el repo, `ci.yml:166`, y vería los fixtures por primera vez), `.yamllint` (agregar `tests/fixtures/extract-ir/` a `ignore:`, tras `.superpowers/`: los fixtures traen una línea de 139 caracteres y no se pueden tocar; comprobado con yamllint 1.38: `yamllint -s .` queda en 0 con esa línea). **No se toca `.github/workflows/ci.yml`** (es del carril ci-tests-reales, que pone `TESTS_REALES` de forma condicional) **ni `tests/ayudante.bash`**: la paridad usa `guarda_paridad`, definida en `tests/red-interna.bash` (falla con `CI=true`, `skip` fuera del CI); no existe ni se usa ningún `saltar_o_fallar`.

**Contrato (hefesto-scaffold `af8fae12`, `.superpowers/minimax/rescate-compose-extract-ir/plan.md`: «Contrato con infra», líneas 130-171, constantes, «Normalización», «Dos modos» y «Reglas exactas de `motivo`» 1-15).** El candado de infra es ese contrato en **modo renderizado** (lo que ve es la salida de `docker compose config --format json`; el proyecto es `.name`), portado a jq, con los mismos motivos y el mismo orden. Traducciones al renderizado: `ORIGEN` = `/var/lib/islas-secretos/<slug>/extract-ir-cliente` (`red_interna.secretos` + `/extract-ir-cliente`); la red `rescate-ir` tiene `name` exactamente `<proyecto>_rescate-ir` y `external` ausente o `false` (`(.external // false) != false` da `red_externa`: desviación consciente del contrato, Choque 10; `internal: false` sigue dando `red_no_interna`); la imagen de `extract-ir` empieza por `<proyecto>-extract-ir:`. `alias_tercero` incluye `links`/`external_links` hacia `extract-ir` (lista: alguna parte de la entrada partida por `:` es `extract-ir`, también `otro:extract-ir`; mapa: una clave o un valor `extract-ir`) desde un servicio distinto de `extract-ir` y `worker-rescate`. El jq tolera igual las formas fuente (redes en lista, volúmenes cortos, `environment` en lista) para el normalizador local. **Añadidos solo de infra:** (1) `token_otro_servicio` también si un servicio distinto de `worker-rescate` y `extract-ir` hace bind de un ancestro del archivo del token (`$r.secretos`, `/var/lib/islas-secretos`, `/var/lib`, `/var`, `/`; regla general: `$ARCH` es la fuente o empieza por fuente + `/`) o de un `source` sin normalizar (contiene `//`, `/./` o `/../`, o termina en `/.` o `/..`: no se confía en que compose limpie la ruta); `grupo_token` también si un servicio distinto de esos dos tiene `user` con uid `10001` (dueño del token) o gid `10010`; `network_mode` también si un tercero lo tiene presente y distinto de `none`; `token_otro_servicio` también con `pid`/`ipc` `host`, `service:…` o `container:…` en cualquier servicio; `nombre_proyecto` (al final del orden): `.name` ≠ `$slug` (el contrato lo exige en modo renderizado; en modo fuente, que `name` empiece por `${ISLA_SLUG`); las reglas de red e imagen usan `$slug`; `token_otro_servicio` también con `volumes_from` no vacío en cualquier servicio (incluidos `worker-rescate` y `extract-ir`) y si un tercero referencia por nombre un `secrets`/`configs` de nivel superior con `file`, o un volumen con `driver_opts.device`, cuya ruta es el archivo del token, un ancestro o una ruta sin normalizar (en Docker rootless el root de un contenedor tiene `CAP_DAC_OVERRIDE` sobre los inodos mapeados y la carpeta 0751 deja pasar a «otros»: llegar al archivo basta para leerlo); (2) el origen válido del montaje, además de la regla del contrato (absoluto, termina en `/extract-ir-cliente`, sin `//`, `/./` ni `/../`), tiene que ser igual al `ORIGEN` de esta isla; (3) `isla_sin_red_interna` (compuerta, abajo); (4) el chequeo f en el host, `token_archivo_invalido` (Tarea 4).

**Compuerta:** si la isla NO declara `red_interna` (sin la clave en `desplegar.json`), cualquier motivo distinto de `sin_bloque` falla nombrándolo: un bloque a medias (`bloque_incompleto`), el interruptor sin bloque (`red_interna_sin_bloque`) o un bloque completo que la isla no declaró (`isla_sin_red_interna`, motivo solo de infra: el contrato no lo tiene porque no conoce la isla). Si la declara, todo lo que no sea «sin motivo» falla (también `sin_bloque`).

**Fixtures compartidos:** los 10 siguientes son copia **byte a byte** de los de hefesto-scaffold; el sha256 de cada uno está al lado y un test lo fija. El constructor escribe el contenido exacto entre las vallas (sin las vallas; termina en un salto de línea) y comprueba con `sha256sum` antes de seguir (opción B: lo hace el guion de la Tarea 3, heredoc + `sha256sum`). No los edita nunca después. **Si hefesto-scaffold cambia un sha256 tras su crítica, el arquitecto actualiza fixture y hash.** Comprobado por el arquitecto: los 10 extraídos de `af8fae12` dan su sha256 publicado (10/10). Los motivos de solo infra NO agregan fixtures: se prueban con mutaciones jq del ok renderizado (Tarea 4).

`tests/fixtures/extract-ir/extract-ir-ok.yml` — sha256 `b51a24cf5dbe2b1e5ad210e269c7c2517ce74fc567b7ee1ba2b37ec57f9c7c1e`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: acepta
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

`tests/fixtures/extract-ir/extract-ir-tercer-servicio.yml` — sha256 `77d479f5ba601f2efc05ba37778f397f1466338e394a539345c1da53af2bf590`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: tercer_servicio
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
  curioso:
    image: ${ISLA_SLUG}-curioso:${APP_REVISION:-local}
    networks:
      - rescate-ir
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

`tests/fixtures/extract-ir/extract-ir-internal-false.yml` — sha256 `56abb6218619740ef9c47225c1157c57c1c501b66707641d45f8155e92e1b05b`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_no_interna
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: false
```

`tests/fixtures/extract-ir/extract-ir-montaje-rw.yml` — sha256 `faf0ec4ca4b48e74bda272eced856a057f754d5620928b96b986817acb46e121`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: token_montaje_rw
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: false
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

`tests/fixtures/extract-ir/extract-ir-red-external.yml` — sha256 `35fef23049b51e7bbc1714fb6dde3d6334fdf36e0356519801a3a06261e1870a`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_externa
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    external: true
    name: compartida-rescate-ir
```

`tests/fixtures/extract-ir/extract-ir-network-mode.yml` — sha256 `a6d1efa5eaf27afe62fb1b9bc2e19da8b2c77a912b0fa0285201f3a5430fe28a`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: network_mode
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    network_mode: "service:worker-rescate"
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

`tests/fixtures/extract-ir/extract-ir-alias-tercero.yml` — sha256 `b67475146b1eb68be451707b84e8824ca1c1c90855cca39bd01a406ad3e9e164`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: alias_tercero
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
      - net-otra
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
  senuelo:
    image: ${ISLA_SLUG}-senuelo:${APP_REVISION:-local}
    networks:
      net-otra:
        aliases:
          - extract-ir
networks:
  rescate-ir:
    driver: bridge
    internal: true
  net-otra:
    driver: bridge
    internal: true
```

`tests/fixtures/extract-ir/extract-ir-url-otro-host.yml` — sha256 `a52f1bed3c813d8d9aed957109c3799ef818d4c19fa3355b8686278606abd540`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: url_host
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://otro-host:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

`tests/fixtures/extract-ir/extract-ir-token-archivo-suelto.yml` — sha256 `0d8296187f6a01eb6e2cf59e1281ec300a7315cb557dfdfe9624e389eea4aed4`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: token_archivo_suelto
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente/token
        target: /run/secrets/extract-ir/token
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

`tests/fixtures/extract-ir/extract-ir-red-interna-sin-bloque.yml` — sha256 `8e3700327f6f1fac772ac1ea3b58323b40337bed015a0ef15ebe8d16dd32bc26`:
```yaml
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_interna_sin_bloque
services:
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
```

`tests/red-interna.bash` (ayudantes compartidos por las Tareas 3, 4 y 5; `shellcheck` en 0, comprobado por el arquitecto; `MOTIVO_FIXTURE` es el dataset de Pest «acepta el ok y rechaza cada caso con su motivo estable» de hefesto-scaffold, copiado literal; `NORMALIZAR` imita `docker compose config`):

```bash
# shellcheck shell=bash disable=SC2016,SC2034,SC2154
# Ayudantes de los tests de la etapa red_interna de isla-desplegar (plan rescate-extract-ir-red-interna-r3).
# Se cargan con `load red-interna` después de `load ayudante` (que define RAIZ; bats define status y output).
D="$RAIZ/roles/islas/files/isla-desplegar"
S="$RAIZ/tests/stubs"
FIX="$RAIZ/tests/fixtures/extract-ir"
TOKEN_VALOR=$(printf 'T%.0s' {1..40})
# Motivo esperado de cada fixture compartido (el dataset de Pest de hefesto-scaffold, copiado literal; ok = pasa).
declare -gA MOTIVO_FIXTURE=(
  [extract-ir-ok.yml]=ok
  [extract-ir-tercer-servicio.yml]=tercer_servicio
  [extract-ir-internal-false.yml]=red_no_interna
  [extract-ir-montaje-rw.yml]=token_montaje_rw
  [extract-ir-red-external.yml]=red_externa
  [extract-ir-network-mode.yml]=network_mode
  [extract-ir-alias-tercero.yml]=alias_tercero
  [extract-ir-url-otro-host.yml]=url_host
  [extract-ir-token-archivo-suelto.yml]=token_archivo_suelto
  [extract-ir-red-interna-sin-bloque.yml]=red_interna_sin_bloque
)
# Lo que `docker compose config --format json` hace con un compose fuente y que el candado ve (en local no se usa docker):
# nombre del proyecto, name <proyecto>_<red> en cada red no externa (una externa sin name toma su clave), redes de cada
# servicio como mapa, volúmenes cortos en forma larga, environment como mapa de textos y group_add como textos.
NORMALIZAR='.name = $slug
| .networks = ((.networks // {}) | with_entries(.key as $k | .value |= ((. // {})
    | if has("name") then . elif .external == true then . + {name: $k} else . + {name: ($slug + "_" + $k)} end)))
| .services = ((.services // {}) | map_values(
    (if (.networks | type) == "array" then .networks = (reduce .networks[] as $x ({}; . + {($x): null})) else . end)
    | (if (.volumes | type) == "array" then .volumes |= map(if type == "string" then (split(":") as $p
        | {type: "bind", source: $p[0], target: $p[1]}
          + (if (($p[2] // "") | split(",") | index("ro")) != null then {read_only: true} else {} end)) else . end)
      else . end)
    | (if (.environment | type) == "array" then .environment = (reduce (.environment[] | capture("^(?<k>[^=]+)(=(?<v>.*))?$")) as $e ({}; . + {($e.k): ($e.v // "")})) else . end)
    | (if (.environment | type) == "object" then .environment |= map_values(if . == null or type == "string" then . else tostring end) else . end)
    | (if (.group_add | type) == "array" then .group_add |= map(tostring) else . end)))'

llamadas() { grep -E "docker compose .* $1( |$)" "$STUB_LOG" || true; }
buzon() { cat "$ISLA_BUZON"/*.alerta 2>/dev/null | grep -v '^ISLA_FIRMA_SALTADA ' || true; }

# guarda_paridad <motivo>: en el CI (CI=true) la paridad es obligatoria: si falta un requisito, falla; fuera del CI
# salta (en local nunca se usa docker). Autocontenida: no depende de ningún ayudante de otro carril.
guarda_paridad() { [[ ${CI:-} == true ]] && { echo "paridad extract-ir: falta requisito en CI: $*" >&2; return 1; }; skip "$*"; }

# renderizar_fixture <archivo en FIX, o ruta con /> <slug>: el compose fuente como lo entregaría
# `docker compose config --format json` (con `name: ${ISLA_SLUG}` en el compose de la app) con ISLA_SECRETOS=$SECRETOS,
# ISLA_SLUG=<slug> y sin APP_REVISION.
renderizar_fixture() {
  local f=$1 slug=$2
  [[ $f == */* ]] || f="$FIX/$f"
  sed -e "s|\${ISLA_SECRETOS}|$SECRETOS|g" -e "s|\${ISLA_SLUG}|$slug|g" -e 's|\${APP_REVISION:-local}|local|g' -- "$f" |
    yq -o json '.' | jq --arg slug "$slug" "$NORMALIZAR"
}

# preparar_red: entorno limpio e idempotente (se puede llamar varias veces dentro de un test): docker simulado,
# estado previo v1, token real 0440 en una carpeta 0751 temporal, candado con el bloque declarado y config del fixture ok.
preparar_red() {
  # `toca` marca cualquier source que contenga extract-ir: con la carpeta temporal dentro de un worktree
  # «…-extract-ir-…» los casos ok darían token_otro_servicio. Falla explícito en vez de dar un rojo engañoso.
  if [[ $BATS_TEST_TMPDIR == *extract-ir* ]]; then echo "TMPDIR no puede contener extract-ir"; return 1; fi
  # Un caso pudo dejar la carpeta del token sin escritura del dueño (0551): sin esto, el rm -rf no puede borrarla.
  chmod -R u+rwX "$BATS_TEST_TMPDIR/secretos" 2>/dev/null || true
  rm -rf "$BATS_TEST_TMPDIR/stub" "$BATS_TEST_TMPDIR/estado" "$BATS_TEST_TMPDIR/buzon" "$BATS_TEST_TMPDIR/secretos" "$BATS_TEST_TMPDIR/conf"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export DOCKER_BIN="$S/isla-desplegar-docker" SLEEP_BIN=true
  export ISLA_ENV_FILE="$BATS_TEST_TMPDIR/app.env" ISLA_PROYECTO_DIR="$BATS_TEST_TMPDIR/repo"
  export ISLA_ESTADO_DIR="$BATS_TEST_TMPDIR/estado" ISLA_BUZON="$BATS_TEST_TMPDIR/buzon/calify"
  export ISLA_COMPOSE_ARCHIVOS="docker-compose.endurecido.yml" ISLA_READYZ_SERVICIOS="app"
  export ISLA_VENTANA=0 ISLA_INTERVALO=10
  # Mismo mecanismo de test de la rama (la ruta de desplegar.json es fija en producción): sin overrides nuevos.
  export ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_CONF_TEST="$BATS_TEST_TMPDIR/conf/desplegar.json"
  ISLA_DESPLEGAR_DUENO_TEST=$(id -u)
  export ISLA_DESPLEGAR_DUENO_TEST ISLA_ESTADO_COMUN="$BATS_TEST_TMPDIR/hefesto-estado"
  export COSIGN_BIN="$S/isla-desplegar-cosign"
  SECRETOS="$BATS_TEST_TMPDIR/secretos/calify"
  mkdir -p "$STUB_DIR" "$ISLA_PROYECTO_DIR" "$ISLA_BUZON" "$ISLA_ESTADO_DIR" "$SECRETOS/extract-ir-cliente" "$BATS_TEST_TMPDIR/conf"
  : > "$STUB_LOG"
  : > "$ISLA_ENV_FILE"
  printf '%s' "$TOKEN_VALOR" > "$SECRETOS/extract-ir-cliente/token"
  chmod 0440 "$SECRETOS/extract-ir-cliente/token"
  chmod 0751 "$SECRETOS/extract-ir-cliente"
  printf 'v1\n' > "$ISLA_ESTADO_DIR/actual"
  candado_con
  config_de extract-ir-ok
}

# CONF_BASE: el desplegar.json que escribe el rol para una isla que aún construye su imagen (firma saltada con una
# excepción vigente, sin smoke): así la prueba no toca cosign y aísla la etapa red_interna.
CONF_BASE='{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":{"hasta":"2099-12-31","motivo":"aun construye su imagen en la isla"},"smoke":null}'

# candado_con [sin]: escribe el desplegar.json de root (ISLA_DESPLEGAR_CONF_TEST, 0644: sin escritura de grupo ni de
# otros). Sin argumento, la isla declara red_interna más lo que agrega el rol: la carpeta de secretos y el dueño del token
# en el host (token_uid/token_gid; en producción el derivado de 10001:10010, aquí el usuario del test, que es quien puede
# crear el archivo sin root). Con «sin», el JSON no trae la clave red_interna.
candado_con() {
  jq -c --arg s "$SECRETOS" --arg modo "${1:-con}" --argjson u "$(id -u)" --argjson g "$(id -g)" \
    '. + (if $modo == "sin" then {} else {red_interna: {
    red: "rescate-ir", servicios: ["worker-rescate", "extract-ir"], destino: "extract-ir",
    url_variable: "RESCATE_EXTRACT_IR_URL",
    token: {consumidor: "extract-ir-cliente", archivo: "token", ruta_contenedor: "/run/secrets/extract-ir"},
    secretos: $s, token_uid: $u, token_gid: $g}} end)' <<<"$CONF_BASE" > "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
}

# conf_mod <filtro jq>: modifica el desplegar.json de root ya escrito, conservando 0644.
conf_mod() {
  jq -c "$1" "$ISLA_DESPLEGAR_CONF_TEST" > "$BATS_TEST_TMPDIR/conf/otro.json"
  mv "$BATS_TEST_TMPDIR/conf/otro.json" "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
}

# config_de <fixture sin .yml> [filtro jq]: el fixture renderizado (renderizar_fixture, slug calify) más el filtro, como
# lo entrega el stub de docker. En el filtro, $S es la carpeta de secretos del test.
config_de() {
  renderizar_fixture "$1.yml" calify | jq --arg S "$SECRETOS" "${2:-.}" > "$BATS_TEST_TMPDIR/config.json"
  export STUB_CONFIG="$BATS_TEST_TMPDIR/config.json"
}

# motivo_de <config.json>: corre isla-desplegar (docker simulado, candado declarado) con ese config; imprime el motivo
# de la etapa red_interna, «ok» si despliega u «otro: <salida>».
motivo_de() {
  local salida
  preparar_red
  export STUB_CONFIG=$1
  salida=$("$D" v2 2>&1 </dev/null) || true
  case $salida in
    "DESPLIEGUE_OK "*) echo ok ;;
    *"etapa=red_interna motivo="*) echo "${salida##*motivo=}" ;;
    *) echo "otro: $salida" ;;
  esac
}

afirmar_ok() {
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = "DESPLIEGUE_OK etiqueta=v2 anterior=v1" ]
  [ -n "$(llamadas pull)" ]
  [ -n "$(llamadas up)" ]
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v2 ]
}

# afirmar_fallo <motivo>: falla cerrado en la etapa red_interna, sin pull ni up, con aviso y sin tocar el estado.
afirmar_fallo() {
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v2 etapa=red_interna motivo=$1" ] || { echo "$output"; false; }
  [ -z "$(llamadas pull)" ]
  [ -z "$(llamadas up)" ]
  # Nada de la firma corrió antes: ni `docker pull`/`docker tag` (isla-desplegar:284 y :302), ni la alerta o la bitácora
  # FIRMA_SALTADA (:277-278). Con `if … return 1` y no con `! grep`: en bats un `!` en medio de una función no falla.
  if grep -qE ' docker (pull|tag) ' "$STUB_LOG"; then echo "la firma corrió antes del candado"; return 1; fi
  if cat "$ISLA_BUZON"/*.alerta 2>/dev/null | grep -q FIRMA_SALTADA; then echo "alerta FIRMA_SALTADA"; return 1; fi
  if grep -qs FIRMA_SALTADA "$ISLA_ESTADO_DIR/registro.log"; then echo "bitácora FIRMA_SALTADA"; return 1; fi
  [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=red_interna" ]
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v1 ]
  [[ "$output" != *"$TOKEN_VALOR"* ]]
}
```

Tests de aceptación (`tests/isla-red-interna-abc.bats`):

```bash
#!/usr/bin/env bats
# Etapa red_interna de isla-desplegar (plan rescate-extract-ir-red-interna-r3, tarea 3): los 10 fixtures compartidos con
# hefesto-scaffold (byte a byte), cada uno con su motivo del contrato, la compuerta según la isla declare o no
# red_interna, la forma del bloque en desplegar.json y la paridad con docker compose config real (solo en el CI).
bats_require_minimum_version 1.5.0
load ayudante
load red-interna

setup() { preparar_red; }

SHA256=(
  "extract-ir-ok.yml b51a24cf5dbe2b1e5ad210e269c7c2517ce74fc567b7ee1ba2b37ec57f9c7c1e"
  "extract-ir-tercer-servicio.yml 77d479f5ba601f2efc05ba37778f397f1466338e394a539345c1da53af2bf590"
  "extract-ir-internal-false.yml 56abb6218619740ef9c47225c1157c57c1c501b66707641d45f8155e92e1b05b"
  "extract-ir-montaje-rw.yml faf0ec4ca4b48e74bda272eced856a057f754d5620928b96b986817acb46e121"
  "extract-ir-red-external.yml 35fef23049b51e7bbc1714fb6dde3d6334fdf36e0356519801a3a06261e1870a"
  "extract-ir-network-mode.yml a6d1efa5eaf27afe62fb1b9bc2e19da8b2c77a912b0fa0285201f3a5430fe28a"
  "extract-ir-alias-tercero.yml b67475146b1eb68be451707b84e8824ca1c1c90855cca39bd01a406ad3e9e164"
  "extract-ir-url-otro-host.yml a52f1bed3c813d8d9aed957109c3799ef818d4c19fa3355b8686278606abd540"
  "extract-ir-token-archivo-suelto.yml 0d8296187f6a01eb6e2cf59e1281ec300a7315cb557dfdfe9624e389eea4aed4" # gitleaks:allow (sha256 del fixture, no es secreto)
  "extract-ir-red-interna-sin-bloque.yml 8e3700327f6f1fac772ac1ea3b58323b40337bed015a0ef15ebe8d16dd32bc26"
)

@test "fixtures: los 10 compartidos con hefesto-scaffold son byte a byte los suyos (sha256) y no hay otros" {
  local par
  for par in "${SHA256[@]}"; do
    [ "$(sha256sum "$FIX/${par%% *}" | cut -d' ' -f1)" = "${par#* }" ] || { echo "cambió ${par%% *}"; false; }
  done
  [ "$(find "$FIX" -type f | wc -l)" -eq 10 ]
  [ "${#MOTIVO_FIXTURE[@]}" -eq 10 ]
}

@test "red_interna ok: el fixture ok renderizado pasa el candado, despliega y pide config una sola vez antes del pull" {
  run "$D" v2
  afirmar_ok
  [ "$(llamadas config | wc -l)" -eq 1 ]
  [ "$(grep -n ' config --format json$' "$STUB_LOG" | cut -d: -f1)" -lt "$(grep -n ' pull ' "$STUB_LOG" | cut -d: -f1)" ]
}

@test "red_interna: cada fixture compartido cae en el motivo del contrato (sin pull ni up, con aviso y sin tocar el estado)" {
  local f m
  for f in "${!MOTIVO_FIXTURE[@]}"; do
    m=${MOTIVO_FIXTURE[$f]}
    [ "$m" != ok ] || continue
    echo "fixture $f motivo $m"
    preparar_red
    config_de "${f%.yml}"
    run "$D" v2
    afirmar_fallo "$m"
  done
}

@test "red_interna: el compose fuente sin renderizar (sin name en la red) falla red_externa, como en el contrato" {
  yq -o json '.' "$FIX/extract-ir-ok.yml" > "$BATS_TEST_TMPDIR/fuente.json"
  export STUB_CONFIG="$BATS_TEST_TMPDIR/fuente.json"
  run "$D" v2
  afirmar_fallo red_externa
}

@test "compuerta sin red_interna: sin nada del rescate despliega como siempre (sin_bloque)" {
  candado_con sin
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2", networks: {"net-api": null}}'
  run "$D" v2
  afirmar_ok
}

@test "compuerta sin red_interna: un bloque completo, a medias o el interruptor fallan nombrando el motivo" {
  local par m filtro
  for par in \
    'isla_sin_red_interna|.' \
    'bloque_incompleto|del(.services["worker-rescate"])' \
    'bloque_incompleto|del(.services["extract-ir"], .services["worker-rescate"]) | .services.app = {image: "x"}' \
    'bloque_incompleto|del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"]) | .services.app = {image: "x", group_add: ["10010"]}' \
    'bloque_incompleto|del(.services["extract-ir"], .networks["rescate-ir"]) | .services["worker-rescate"].environment.RESCATE_EXTRACT_IR_RED_INTERNA = "True"' \
    'bloque_incompleto|del(.services["extract-ir"], .networks["rescate-ir"]) | .services["worker-rescate"].environment.RESCATE_EXTRACT_IR_RED_INTERNA = "1"'; do
    m=${par%%|*}
    filtro=${par#*|}
    echo "motivo $m filtro $filtro"
    preparar_red
    candado_con sin
    config_de extract-ir-ok "$filtro"
    run "$D" v2
    afirmar_fallo "$m"
  done
  preparar_red
  candado_con sin
  config_de extract-ir-red-interna-sin-bloque
  run "$D" v2
  afirmar_fallo red_interna_sin_bloque
}

@test "compuerta con red_interna: un compose sin nada del rescate falla (sin_bloque)" {
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2"}'
  run "$D" v2
  afirmar_fallo sin_bloque
}

@test "red_interna con la firma exigida: el candado falla antes de la firma (ni cosign, ni docker pull, ni docker tag)" {
  conf_mod '.firma_saltar = false'
  # La imagen de app es la que exige la firma (calify-app:v2): así no sale @imagen y se ve solo la etapa red_interna.
  config_de extract-ir-url-otro-host '.services.app = {image: "calify-app:v2"}'
  run "$D" v2
  afirmar_fallo url_host
  [ "$(grep -c '^cosign ' "$STUB_LOG")" -eq 0 ]
  [ -z "$(grep -E ' docker (pull|tag|image) ' "$STUB_LOG")" ]
  [ -z "$(grep -s FIRMA_ "$ISLA_ESTADO_DIR/registro.log")" ]
}

@test "red_interna: una red_interna con mala forma o con valores distintos del contrato falla cerrado por conf_mal (etapa=configuracion)" {
  local mod
  for mod in '.red_interna = "x"' '.red_interna = []' '.red_interna = null' 'del(.red_interna.secretos)' '.red_interna.secretos = 5' \
    '.red_interna.secretos = "/var/lib/islas-secretos/otra"' \
    '.red_interna.secretos = "relativa/x"' '.red_interna.secretos = "/var/../etc"' \
    '.red_interna.servicios = ["worker-rescate"]' '.red_interna.servicios = ["app", "extract-ir"]' \
    '.red_interna.destino = "otro"' '.red_interna.red = "otra-red"' '.red_interna.url_variable = "OTRA_URL"' \
    'del(.red_interna.token)' '.red_interna.token.ruta_contenedor = "/run/otra"' '.red_interna.token.consumidor = "otro"' \
    '.red_interna.otra = 1' 'del(.red_interna.token_uid)' '.red_interna.token_uid = "1000"' '.red_interna.token_gid = -1'; do
    echo "mod $mod"
    preparar_red
    conf_mod "$mod"
    run "$D" v2
    [ "$status" -eq 1 ]
    # conf_mal escribe «error: …» por stderr (run lo junta con stdout): se comprueba la línea de salida y que no hay motivo.
    [[ "$output" == *"DESPLIEGUE_FALLIDO etiqueta=v2 etapa=configuracion"* && "$output" != *motivo=* ]]
    [ -z "$(llamadas pull)" ]
    [ -z "$(llamadas up)" ]
    [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=configuracion" ]
  done
}

@test "red_interna: el bloque solo se lee del desplegar.json de root de siempre; el carril no agrega overrides ni rutas nuevas" {
  # Ninguna variable de entorno nueva: el conjunto con valor por omisión es exactamente el de la rama (sacado con este
  # mismo grep sobre 637d5b2; los ISLA_DESPLEGAR_*_TEST se rechazan bajo /usr/local).
  [ "$(grep -oE '\$\{[A-Z][A-Z0-9_]*:-' "$D" | sed -E 's/^\$\{//; s/:-$//' | LC_ALL=C sort -u | paste -sd' ' -)" = \
    'COSIGN_BIN DOCKER_BIN ISLA_BUZON ISLA_COMPOSE_ARCHIVOS ISLA_DESPLEGAR_CONF_TEST ISLA_DESPLEGAR_DUENO_TEST ISLA_DESPLEGAR_HOY_TEST ISLA_DESPLEGAR_MODO_TEST ISLA_ENV_FILE ISLA_ESPERA_UP ISLA_ESTADO_COMUN ISLA_ESTADO_DIR ISLA_INTERVALO ISLA_PROYECTO_DIR ISLA_READYZ_SERVICIOS ISLA_READYZ_URL ISLA_SMOKE_ESPERA ISLA_VENTANA SLEEP_BIN' ]
  # Y el conjunto COMPLETO de variables en mayúsculas que el script nombra ($X o ${X}, con o sin valor por omisión),
  # fuera del programa jq de CANDADO_JQ: el de 637d5b2 (mismo grep) más RED y CANDADO_JQ. Una lectura nueva tipo
  # $ISLA_RED_CONF o ${ISLA_X} sin valor por omisión lo rompe. Las variables nuevas del carril van en minúsculas
  # (redsalida, redmotivo, p, esperado), salvo RED y CANDADO_JQ.
  [ "$(sed "/^readonly CANDADO_JQ='$/,/^'$/d" "$D" | grep -oE '\$\{?[A-Z][A-Z0-9_]*' | sed -E 's/^\$\{?//' \
    | LC_ALL=C sort -u | paste -sd' ' -)" = \
    'ARCHIVOS ARGS BASH_SOURCE BUZON CANAL CANDADO_JQ CONF CONF_DUENO COSIGN COSIGN_BIN DOCKER DOCKER_BIN DORMIR EMISOR ENV_FILE ESPERA ESTADO ESTADO_COMUN FIRMA_HASTA FIRMA_SALTAR HOME HOY INTERVALO ISLA_BUZON ISLA_COMPOSE_ARCHIVOS ISLA_DESPLEGAR_CONF_TEST ISLA_DESPLEGAR_DUENO_TEST ISLA_DESPLEGAR_HOY_TEST ISLA_DESPLEGAR_MODO_TEST ISLA_ENV_FILE ISLA_ESPERA_UP ISLA_ESTADO_COMUN ISLA_ESTADO_DIR ISLA_INTERVALO ISLA_PROYECTO_DIR ISLA_READYZ_SERVICIOS ISLA_READYZ_URL ISLA_SMOKE_ESPERA ISLA_VENTANA PROYECTO RED REPO SERVICIOS SLEEP_BIN SLUG SMOKE_CMD SMOKE_COMPOSE SMOKE_ESPERA SMOKE_SERVICIO URL VENTANA' ]
  # RED y CANDADO_JQ se asignan siempre en el nivel superior, sin condición: nunca heredan un valor del entorno.
  grep -qE '^RED=\$\(jq' "$D"
  grep -qxF "readonly CANDADO_JQ='" "$D"
  [ "$(grep -cE '^(readonly |export |declare [-a-zA-Z]+ )?(RED|CANDADO_JQ)=|^[[:space:]]+(RED|CANDADO_JQ)=' "$D")" -eq 2 ]
  grep -qF 'CONF="/var/lib/islas-preparado/${usuario#isla-}/desplegar.json"' "$D"
  # Un desplegar.json que la isla pudo escribir (modo 0666) se rechaza como siempre, también con red_interna.
  chmod 0666 "$ISLA_DESPLEGAR_CONF_TEST"
  run "$D" v2
  [ "$status" -eq 1 ]
  [[ "$output" == *"DESPLIEGUE_FALLIDO etiqueta=v2 etapa=configuracion"* ]]
  [ -z "$(llamadas pull)" ]
}

@test "paridad (solo CI): el motivo sobre renderizar_fixture es el de docker compose config real, fixture por fixture" {
  # Solo en el CI: en local no se toca Docker aunque el equipo lo tenga (regla del 2026-12-01; ver `## Docker permitido`).
  [[ ${CI:-} == true ]] || guarda_paridad "solo CI (paridad extract-ir)"
  { command -v docker && docker compose version; } >/dev/null 2>&1 || guarda_paridad "sin docker compose (paridad extract-ir)"
  local f b d real local_
  for f in "$FIX"/extract-ir-*.yml; do
    b=$(basename "$f")
    # Como en producción: sin -p, carpeta del proyecto llamada repo y el name lo pone el compose de la app.
    d="$BATS_TEST_TMPDIR/paridad/${b%.yml}/repo"
    mkdir -p "$d"
    cp -- "$f" "$d/compose.yml"
    # Los fixtures no dan imagen a worker-rescate (en hefesto-scaffold la trae el compose de la app): se la da un
    # override que no toca nada de lo que mira el candado.
    printf 'name: ${ISLA_SLUG:?}\nservices:\n  worker-rescate:\n    image: calify-app:local\n' > "$d/imagen.yml"
    preparar_red
    env -u APP_REVISION ISLA_SECRETOS="$SECRETOS" ISLA_SLUG=calify docker compose --project-directory "$d" \
      -f "$d/compose.yml" -f "$d/imagen.yml" config --format json > "$d/real.json"
    renderizar_fixture "$b" calify > "$d/local.json"
    real=$(motivo_de "$d/real.json")
    local_=$(motivo_de "$d/local.json")
    echo "$b: real=$real local=$local_ esperado=${MOTIVO_FIXTURE[$b]}"
    [ "$real" = "$local_" ]
    [ "$real" = "${MOTIVO_FIXTURE[$b]}" ]
  done
}
```

Test que se agrega en esta tarea al final de `tests/islas-red-interna-infra.bats` (Tarea 2), rol ↔ script: el `desplegar.json` que renderiza el rol con `red_interna` lo acepta la validación de forma del paso 1 (si `token_uid` saliera como texto o con una clave de más, caería en `etapa=configuracion`). Carga los ayudantes dentro del test porque `tests/red-interna.bash` nace en esta tarea:

```bash
@test "rol ↔ script: el desplegar.json que renderiza el rol con red_interna lo acepta isla-desplegar (sale red_interna, no configuracion)" {
  load red-interna
  conf "$CALIFY" -e '{"islas_firma_saltar": {"calify": {"hasta": "2099-12-31", "motivo": "aun construye su imagen en la isla"}}}'
  preparar_red
  cp -- "$BATS_TEST_TMPDIR/d.json" "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2"}'
  run "$D" v2
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v2 etapa=red_interna motivo=sin_bloque" ] || { echo "$output"; false; }
}
```

Implementación en `isla-desplegar` (se reutiliza lo que la rama ya tiene):
1. **Leer `red_interna` en la sección de `desplegar.json` (líneas 214-246)**, en el nivel superior y sin condición (la línea empieza por `RED=$(jq`: nunca hereda un `RED` del entorno), con `conf_mal` para la forma: después de validar `$SLUG` (línea 228): `RED=$(jq -c 'if has("red_interna") then .red_interna else null end' <<<"$conf")`, sin ningún valor centinela, y a continuación, **siempre** (no solo cuando `RED != null`), un `jq -e --arg slug "$SLUG" '(has("red_interna") | not) or (.red_interna | type == "object" and <forma>)' <<<"$conf" > /dev/null || conf_mal "red_interna sin la forma esperada"`: la forma se aplica a todo `RED != null` y también a la clave presente con valor `null` (que da `RED=null` igual que la clave ausente: así un `"red_interna": null` no deja la isla sin candado en silencio). `<forma>`: objeto con claves exactas `[destino, red, secretos, servicios, token, token_gid, token_uid, url_variable]`; valores exactos del contrato (`red` `rescate-ir`, `destino` `extract-ir`, `servicios` `["worker-rescate", "extract-ir"]` en cualquier orden, `url_variable` `RESCATE_EXTRACT_IR_URL`, `token` exactamente `{consumidor: "extract-ir-cliente", archivo: "token", ruta_contenedor: "/run/secrets/extract-ir"}`); `secretos` string absoluto sin `..` y que termina en `"/" + $slug` (`(.secretos | endswith("/" + $slug))`: la carpeta es la de esta isla); `token_uid` y `token_gid` enteros 1..4294967294. Si falla: `conf_mal "red_interna sin la forma esperada"` (sale `etapa=configuracion`). Sin la clave, `RED=null` y el `jq -e` pasa. No se agrega ninguna variable de entorno ni ruta: el bloque viene del mismo `$conf` ya validado por `conf_confiable`.
2. **En `secretos_faltan` (líneas 180-195)**, que ya pide `docker compose config` una sola vez, antes de `cfg=""`: `redsalida=$(jq -r --argjson red "$RED" --arg slug "$SLUG" "$CANDADO_JQ" <<<"${cfg:-null}") || return 1` y la compuerta: si `RED == null`, imprimir `@red $redsalida` salvo que sea `sin_bloque`; si no, imprimir `@red $redsalida` si no está vacío (en la Tarea 4, si está vacío corre ahí el chequeo f). `CANDADO_JQ` es una variable de solo lectura del script con el jq de abajo entre comillas simples (el jq no tiene ninguna), asignada en el nivel superior y sin condición (no hereda nada del entorno), con esta forma literal: la línea `# shellcheck disable=SC2016  # programa jq, no expansión de shell`, luego la línea `readonly CANDADO_JQ='` sola, el jq, y una línea que es solo `'`. Sin el `disable`, `shellcheck` da SC2016 en la asignación (la excepción de jq/awk solo vale para argumentos de esos comandos) y el lint de las Tareas 3 y 4 y `make shellcheck` del CI fallan; el arquitecto lo comprobó con `shellcheck -x` sobre una copia del script con el bloque agregado (SC2016 es el único aviso y el `disable` lo quita). No pedir `config` otra vez.
3. **Separar y fallar** en el bloque principal, en este orden literal: **justo después de la línea 262** (`faltan=$(grep -v '^@imagen ' …) || faltan=""`) y **antes del `if` de la 263**, estas dos líneas:
   - `redmotivo=$(grep '^@red ' <<<"$faltan" | cut -d' ' -f2 | head -n 1) || redmotivo=""`
   - `faltan=$(grep -v '^@red ' <<<"$faltan") || faltan=""`
   (si se separaran después de la 267, las líneas `@red` contarían como secretos faltantes y saldría `etapa=secretos faltan=@red …`). Y **después de la línea 271** (fin del bloque de secretos) y **antes del paso 0b de firma** (273): `if [[ -n $redmotivo ]]; then avisar ISLA_DESPLIEGUE_FALLIDO red_interna; echo "DESPLIEGUE_FALLIDO etiqueta=$etiqueta etapa=red_interna motivo=$redmotivo"; exit 1; fi`, con el estilo de la línea 252. Los motivos son códigos fijos del jq (o del chequeo f), nunca valores del entorno. No imprimir `$cfg`, `$RED` ni el token.
4. Actualizar el comentario de cabecera de `isla-desplegar` (etapa 0c, tras 0). El runbook se toca en la Tarea 5.

`CANDADO_JQ` (de referencia: el arquitecto lo probó con jq 1.7 contra los 10 fixtures renderizados por `renderizar_fixture`, que dan exactamente `MOTIVO_FIXTURE`, y contra las 89 variaciones de la Tarea 4, que dan su motivo esperado; el constructor lo copia tal cual y solo lo cambia si un test lo exige):
```
# Entrada: `docker compose config --format json` (o null). $red: bloque red_interna de desplegar.json, o null.
# Salida: el motivo, o nada si cumple. Reglas 1-15 y orden: contrato de hefesto-scaffold (af8fae12, modo renderizado con
# proyecto = .name). Solo de infra: isla_sin_red_interna, ancestros en token_otro_servicio y origen == $red.secretos.
def env_mapa: (.environment // {}) | if type == "array"
  then reduce (.[] | tostring | capture("^(?<k>[^=]+)(=(?<v>.*))?$")) as $e ({}; . + {($e.k): ($e.v // "")})
  else map_values(if . == null then "" elif type == "string" then . else tostring end) end;
def redes: (.networks // []) | if type == "object" then keys else . end;
def grupos: [(.group_add // [])[] | tostring];
def vols: [(.volumes // [])[] | if type == "string" then (split(":") as $p | {type: "bind", source: $p[0], target: $p[1],
  read_only: ((($p[2] // "") | split(",") | index("ro")) != null)}) else . end];
def toca: ((.target // "") | startswith("/run/secrets/extract-ir")) or ((.source // "") | contains("extract-ir"));
def nombra_enlace: if type == "object" then (keys + [.[] | select(. != null) | tostring]) | index("extract-ir") != null
  else any(.[]; tostring | split(":") | index("extract-ir") != null) end;
def host_extra: (.extra_hosts // []) | if type == "object" then keys[] else .[] | tostring | capture("^(?<h>[^:=]+)").h end;
"rescate-ir" as $RED | "extract-ir" as $SRV | "worker-rescate" as $CLI | "10010" as $GR
| "http://extract-ir:8000/importer/v1/extract-ir" as $URL | "/run/secrets/extract-ir" as $CARPETA
| "/run/secrets/extract-ir/token" as $TF | {"extract-ir": "10001:10001", "worker-rescate": "82:82"} as $USU
| ["RESCATE_EXTRACT_IR_URL", "RESCATE_EXTRACT_IR_TOKEN_FILE", "RESCATE_EXTRACT_IR_RED_INTERNA"] as $VARS
| (.services // {}) as $s | (.networks // {}) as $n | (.name // "") as $nombre | $slug as $proy
| if ($n | has($RED) | not) or ($s | has($SRV) | not) or ($s | has($CLI) | not) then
    if [$s[] | env_mapa | .RESCATE_EXTRACT_IR_RED_INTERNA // empty | select(. == "true")] | length > 0
    then "red_interna_sin_bloque"
    elif ($n | has($RED)) or ($s | has($SRV)) or ($s | has($CLI))
      or ([$s[] | env_mapa | keys[] | select(startswith("RESCATE_EXTRACT_IR_"))] | length > 0)
      or ([$s[] | grupos | select(index($GR) != null)] | length > 0)
    then "bloque_incompleto" else "sin_bloque" end
  elif $red == null then "isla_sin_red_interna"
  else
    ($red.secretos + "/extract-ir-cliente") as $ORIGEN | ($ORIGEN + "/token") as $ARCH
    | ($s[$CLI] | env_mapa) as $ce | ($s[$SRV] | env_mapa) as $se
    | ($s | to_entries | map(select(.key != $SRV and .key != $CLI)) | map(.value)) as $otros
    | def origen_valido: (.source // "") as $o | ($o | startswith("/")) and ($o | endswith("/extract-ir-cliente"))
        and ([("//", "/./", "/../")] | map(. as $x | $o | contains($x)) | any | not) and $o == $ORIGEN;
      def exacto: .type == "bind" and origen_valido and .target == $CARPETA;
      # Ruta de host que llega al token: el archivo, un ancestro (hasta /) o una ruta sin normalizar.
      def ruta_mala: (rtrimstr("/") as $q | ($ARCH == $q or ($ARCH | startswith($q + "/"))))
        or contains("//") or contains("/./") or contains("/../") or endswith("/.") or endswith("/..");
      # Secrets/configs de nivel superior con `file` que llega al token o con `environment` que contiene extract-ir, y
      # volúmenes con `driver_opts.device` que llegan al token: un servicio los referencia por nombre, sin que el nombre
      # diga extract-ir.
      ([(.secrets // {}), (.configs // {}) | to_entries[]
        | select((.value.file | type == "string" and ruta_mala)
            or ((.value.environment // "") | tostring | contains("extract-ir"))) | .key])
        as $sc_malos
      | ([(.volumes // {}) | to_entries[] | select(.value.driver_opts.device | type == "string" and ruta_mala) | .key])
        as $vol_malos
      | first(
      ( [(([$s[$CLI], $s[$SRV] | has("network_mode")] | any)
          or ([$otros[] | select(has("network_mode") and (.network_mode | tostring) != "none")] | length > 0)),
          "network_mode"],
        [((($n[$RED].external // false) != false) or ($n[$RED].name != ($proy + "_" + $RED)) or (($s[$SRV] | redes) != [$RED])
          or ((($s[$SRV].ports // []) | length) > 0)), "red_externa"],
        [($n[$RED].internal != true), "red_no_interna"],
        [(([$s | to_entries[] | select(.value | redes | index($RED) != null) | .key] | sort) != [$SRV, $CLI]), "tercer_servicio"],
        [(([$s | to_entries[] | select(.key != $SRV) | .value
             | (.hostname, .container_name, host_extra,
                ((.networks // {}) | if type == "object" then (.[] | (. // {}) | .aliases // [] | .[]) else empty end))
             | select(. == $SRV)] | length > 0)
          or ([$otros[] | (.links // []), (.external_links // []) | select(nombra_enlace)] | length > 0)), "alias_tercero"],
        [(([$s | to_entries[] | select(.key != $CLI) | .value | env_mapa | keys[] | select(startswith("RESCATE_EXTRACT_IR_"))] | length > 0)
          or ([$otros[] | select((vols | map(select(toca)) | length > 0) or (((.secrets // []) + (.configs // [])) | tojson | contains("extract-ir")))] | length > 0)
          or ([$otros[] | vols[] | select(.type == "bind") | .source // "" | rtrimstr("/") as $q
               | select($ARCH == $q or ($ARCH | startswith($q + "/")))] | length > 0)
          or ([$otros[] | vols[] | select(.type == "bind") | .source // ""
               | select(contains("//") or contains("/./") or contains("/../") or endswith("/.") or endswith("/.."))]
              | length > 0)
          or ([$s[] | select((.volumes_from // []) | length > 0)] | length > 0)
          or ([$s[] | (.pid, .ipc) | select(. != null) | tostring
               | select(. == "host" or startswith("service:") or startswith("container:"))] | length > 0)
          or ([$otros[] | ((.secrets // [])[], (.configs // [])[]) | (if type == "object" then .source else . end) | tostring
               | select(. as $x | any($sc_malos[]; . == $x))] | length > 0)
          or ([$otros[] | vols[] | select(.type == "volume") | (.source // "") | tostring
               | select(. as $x | any($vol_malos[]; . == $x))] | length > 0)), "token_otro_servicio"],
        [(([$CLI, $SRV] | map(. as $k | $s[$k] | select((.user // "" | tostring) != $USU[$k] or grupos != [$GR])) | length > 0)
          or ([$otros[] | grupos | select(index($GR) != null)] | length > 0)
          or ([$otros[] | (.user // "" | tostring | split(":")) as $u
               | select($u[0] == "10001" or ($u[1] // "") == "10010")] | length > 0)), "grupo_token"],
        [([$VARS[] as $v | select($ce | has($v) | not)] | length > 0), "variables_incompletas"],
        [($ce.RESCATE_EXTRACT_IR_URL != $URL), "url_host"],
        [($ce.RESCATE_EXTRACT_IR_RED_INTERNA != "true"), "variables_incompletas"],
        [(($ce.RESCATE_EXTRACT_IR_TOKEN_FILE != $TF)
          or (($s[$CLI] | vols | map(select(exacto)) | length) != 1)
          or (($s[$CLI] | vols | map(select(toca)) | length) != 1)
          or ((($s[$CLI].secrets // []) + ($s[$CLI].configs // [])) | tojson | contains("extract-ir"))
          or ([(($s[$CLI].secrets // [])[], ($s[$CLI].configs // [])[]) | (if type == "object" then .source else . end)
               | tostring | select(. as $x | any($sc_malos[]; . == $x))] | length > 0)
          or ($se.HEFESTO_IMPORTER_TOKEN_FILE != $TF)
          or (($s[$SRV] | vols) as $v | ($v | length) != 1 or ($v[0] | exacto | not))), "token_archivo_suelto"],
        [([$s[$CLI], $s[$SRV] | vols[] | select(exacto) | select(.read_only != true)] | length > 0), "token_montaje_rw"],
        [($s[$SRV] | (
            ((.image // "" | tostring) | startswith($proy + "-extract-ir:")) and
            ((.user // "" | tostring) | test("^[1-9][0-9]*:[1-9][0-9]*$")) and
            .read_only == true and .cap_drop == ["ALL"] and
            ((.security_opt // []) | index("no-new-privileges:true") != null) and
            .restart == "unless-stopped" and has("cpus") and has("mem_limit") and has("pids_limit") and
            (.healthcheck.test != null) and
            ([("secrets", "env_file", "privileged", "cap_add", "pid", "ipc", "userns_mode", "devices", "extra_hosts") as $c
              | select(has($c))] | length == 0) and
            ([(.tmpfs // []) | if type == "string" then . else .[] end | tostring
              | (split(":")[0]) as $ruta | ((split(":")[1] // "") | split(",")) as $op
              | select(($ruta == "/tmp" or ($ruta | startswith("/run/"))) and ($op | index("noexec") != null)
                  and ($op | index("nosuid") != null) and ($op | index("nodev") != null) | not)] | length == 0) and
            ([$se | keys[] | select(startswith("HEFESTO_IMPORTER_LLM") or startswith("ANTHROPIC_")
               or (startswith("HEFESTO_IMPORTER_TOKEN") and . != "HEFESTO_IMPORTER_TOKEN_FILE"))] | length == 0)
          ) | not), "extract_ir_sin_endurecer"],
        [($nombre != $slug), "nombre_proyecto"]
      ) | select(.[0]) | .[1]) // empty
  end
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 3 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-abc.bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats'`
- Verde: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 3 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-abc.bats tests/islas-red-interna-infra.bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/isla-red-interna-abc.bats tests/red-interna.bash'`
- Lint (lo mismo que el job `lint` del CI, `ci.yml:162-170`: `yamllint -s .`, `ansible-lint` sin ruta y `make shellcheck`; más el script y `tests/red-interna.bash`, que `make shellcheck` no incluye): `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 3 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'`

El único salto declarado del plan es el test de paridad fuera del CI (`[[ ${CI:-} == true ]]` falso: en local nunca toca Docker, lo tenga o no el equipo) o sin `docker compose`: `guarda_paridad`, definida en `tests/red-interna.bash` (con `CI=true` falla en vez de saltar; fuera del CI hace `skip`). No existe ningún `saltar_o_fallar` en el repo (`tests/ayudante.bash` no lo define) y este plan no depende de él. En el verde local ese test sale como `skip` y es lo esperado; cualquier otro `skip` no.

(`isla-desplegar.bats`, `-firma.bats` y `-smoke.bats` van incluidos como regresión: sus casos existentes de secretos/config/firma/smoke deben seguir en verde; sus configs no tienen nada del rescate, dan `sin_bloque`, y las islas sin `red_interna` despliegan igual.)

Commit local: `git -c core.fsmonitor=false commit --only -m "Agrega el candado red_interna a isla-desplegar con el contrato de hefesto-scaffold y sus fixtures" -- tests/fixtures/extract-ir tests/red-interna.bash tests/isla-red-interna-abc.bats tests/islas-red-interna-infra.bats roles/islas/files/isla-desplegar .yamllint .ansible-lint`.

## Tarea 4 — Variaciones del contrato, añadidos de infra y archivo del token en el host (f)

Archivos: `roles/islas/files/isla-desplegar` (agregar el chequeo f en `secretos_faltan`), `tests/isla-red-interna-def.bats` (nuevo). Los fixtures ya existen (Tarea 3): no se tocan ni se agregan.

- **Variaciones:** cada caso de «cada variación del ok cae en su motivo» y de «modo renderizado: name exacto del proyecto, sin external, origen absoluto e imagen del proyecto» del contrato (`af8fae12`) es aquí una mutación jq del ok renderizado (`config_de extract-ir-ok '<filtro>'`) con el mismo motivo esperado; donde el contrato usa `${ISLA_SECRETOS}` aquí va `$S` (la carpeta de secretos del test), y donde agrega a una red en lista aquí se agrega al mapa (forma renderizada). Se suman `configs` de servicio de un tercero (`token_otro_servicio`) y del cliente (`token_archivo_suelto`, también por nombre de nivel superior que llega al token, caso «worker-rescate con un secreto de nombre neutro» del contrato) y secretos/configs de nivel superior cuyo `environment` contiene `extract-ir` (tercero y cliente), de la crítica de Codex 1, y los casos de los añadidos de infra: ancestros montados por un tercero (`token_otro_servicio`), origen bien formado de otra isla (`token_archivo_suelto`) y carpeta hermana (pasa). `ok` = pasa.
- **f) `token_archivo_invalido`, en bash dentro de `secretos_faltan`, después del jq del candado:** solo se ejecuta si `RED != null` y el jq no imprimió nada (`[[ $RED != null && -z $redsalida ]]`). La ruta se arma con `p=$(jq -r '.secretos + "/" + .token.consumidor + "/" + .token.archivo' <<<"$RED")` y lo esperado con `esperado=$(jq -r '"440 \(.token_uid) \(.token_gid)"' <<<"$RED")`. Si `[[ ! -f $p || -L $p || ! -s $p ]]`, o `$(stat -c '%a %u %g' -- "$p")` es distinto de `$esperado`, o la carpeta `$(dirname -- "$p")` no es un directorio (no enlace) con `stat -c '%a %u'` igual a `751 $CONF_DUENO` (0 = root en producción; en los tests, `ISLA_DESPLEGAR_DUENO_TEST`, el uid del usuario que corre la prueba, como ya hace `conf_confiable`), imprime `@red token_archivo_invalido`. **Antes** de esos `stat` (y del `cfg=""`), el mismo chequeo f resuelve los enlaces: con `jq -r --arg a worker-rescate --arg b extract-ir '[(.services // {}) | to_entries[] | select(.key != $a and .key != $b) | .value | (.volumes // [])[] | select(type == "object" and .type == "bind") | .source // empty] + [(.volumes // {})[] | (.driver_opts // {}).device // empty] | .[] | tostring' <<<"$cfg"` saca los `source` de los bind de los terceros y los `driver_opts.device` de los volúmenes; cada uno se resuelve con `r=$(realpath -m -- "$src")` y, con `t=$(realpath -m -- "$p")` y `r=${r%/}`, si `[[ $t == "$r" || $t == "$r"/* ]]` imprime `@red token_otro_servicio` (un enlace versionado en el repo de la app hacia la carpeta de secretos: el texto no lo delata, el dockerd rootless lo sigue al montar). Solo infra (el contrato no ve el host). La carpeta se compara con el literal `"751 $CONF_DUENO"` (nunca con `$(id -u)`): un test lo fija con `grep -F`. Comparación EXACTA con `440` (la isla no puede leer el archivo, pero sí hacer `stat`): rechaza 0400, 0444, 0600, 0640, cualquier bit x, escritura o ejecución de grupo y cualquier permiso de otros. **No reutilizar la máscara `& 0177` ni ningún chequeo de 0400**: rechazaría 0440. `token_uid`/`token_gid` son el dueño en el host del 10001:10010 del contenedor (los escribe el rol, Tarea 2). Nunca se lee el contenido.

Tests de aceptación (`tests/isla-red-interna-def.bats`):

```bash
#!/usr/bin/env bats
# Etapa red_interna de isla-desplegar (plan rescate-extract-ir-red-interna-r3, tarea 4): las variaciones del contrato de
# hefesto-scaffold como mutaciones jq del ok renderizado, los añadidos de infra (ancestros, origen de la isla) y el
# archivo del token en el host: 0440 exacto con el dueño:grupo de desplegar.json.
bats_require_minimum_version 1.5.0
load ayudante
load red-interna

setup() { preparar_red; }

# variaciones: <motivo esperado u ok>|<filtro jq sobre el ok renderizado>. Contrato af8fae12 + añadidos de infra al final.
variaciones() {
  cat <<'CASOS'
red_no_interna|.networks["rescate-ir"] |= del(.internal)
network_mode|.services["worker-rescate"].network_mode = "host"
red_externa|.services["extract-ir"].ports = [{target: 8000, published: "8000", protocol: "tcp", mode: "ingress"}]
red_externa|.services["extract-ir"].networks["net-egress"] = null
alias_tercero|.services.otro = {image: "x", hostname: "extract-ir", networks: {"net-x": null}}
alias_tercero|.services["worker-rescate"].extra_hosts = ["extract-ir:10.0.0.9"]
alias_tercero|.services["worker-rescate"].extra_hosts = ["extract-ir=10.0.0.9"]
alias_tercero|.services["worker-rescate"].extra_hosts = {"extract-ir": "10.0.0.9"}
alias_tercero|.services.otro = {image: "x", container_name: "extract-ir"}
tercer_servicio|.services.worker = {image: "x", networks: {"net-workers": null, "rescate-ir": null}}
token_otro_servicio|.services.worker = {image: "x", networks: {"net-workers": null}, environment: {RESCATE_EXTRACT_IR_URL: "http://extract-ir:8000/importer/v1/extract-ir"}}
token_otro_servicio|.services.worker = {image: "x", networks: {"net-workers": null}, volumes: [{type: "bind", source: ($S + "/extract-ir-cliente"), target: "/run/secrets/extract-ir", read_only: true}]}
token_otro_servicio|.services.api = {image: "x", networks: {"net-api-core": null}, secrets: [{source: "extract_ir", target: "extract-ir/token"}]}
token_otro_servicio|.services.api = {image: "x", networks: {"net-api-core": null}, configs: [{source: "extract_ir", target: "/extract-ir/token"}]}
token_otro_servicio|.services["extract-ir"].environment.RESCATE_EXTRACT_IR_URL = "http://extract-ir:8000/importer/v1/extract-ir"
grupo_token|.services.worker = {image: "x", networks: {"net-workers": null}, group_add: ["10010"]}
grupo_token|.services["extract-ir"].group_add = []
grupo_token|.services["extract-ir"].group_add = ["10010", "0"]
grupo_token|.services["extract-ir"].user = "0:0"
grupo_token|.services["worker-rescate"].user = "1000:1000"
ok|.services["worker-rescate"].group_add = [10010]
variables_incompletas|.services["worker-rescate"].environment |= del(.RESCATE_EXTRACT_IR_RED_INTERNA)
variables_incompletas|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_RED_INTERNA = "false"
variables_incompletas|.services["worker-rescate"].environment = {RESCATE_EXTRACT_IR_URL: "http://extract-ir:8000/importer/v1/extract-ir", RESCATE_EXTRACT_IR_TOKEN_ARCHIVO: "/run/secrets/extract-ir/token", RESCATE_EXTRACT_IR_RED_INTERNA: "true"}
url_host|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_URL = "https://extract-ir:8000/importer/v1/extract-ir"
url_host|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_URL = "http://extract-ir:8000/otra"
token_archivo_suelto|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_TOKEN_FILE = "/run/secrets/token"
token_archivo_suelto|.services["worker-rescate"].secrets = [{source: "extract_ir_token", target: "extract-ir-token"}]
token_archivo_suelto|.services["worker-rescate"].configs = [{source: "extract_ir_token", target: "/extract-ir-token"}]
token_archivo_suelto|.secrets = ((.secrets // {}) + {foo: {file: ($S + "/extract-ir-cliente/token")}}) | .services["worker-rescate"].secrets = [{source: "foo", target: "/run/secrets/foo"}]
ok|.services["worker-rescate"].volumes = [($S + "/extract-ir-cliente:/run/secrets/extract-ir:ro")]
token_montaje_rw|.services["worker-rescate"].volumes = [($S + "/extract-ir-cliente:/run/secrets/extract-ir:rw")]
ok|.services["worker-rescate"].environment |= (to_entries | map(.key + "=" + .value))
token_archivo_suelto|.services["extract-ir"].environment = {PYTHONDONTWRITEBYTECODE: "1"}
token_archivo_suelto|.services["extract-ir"].volumes += ["/srv/x:/datos:ro"]
token_montaje_rw|.services["extract-ir"].volumes[0].read_only = false
extract_ir_sin_endurecer|.services["extract-ir"].environment.HEFESTO_IMPORTER_TOKEN = "x"
extract_ir_sin_endurecer|.services["extract-ir"].read_only = false
extract_ir_sin_endurecer|.services["extract-ir"].environment.HEFESTO_IMPORTER_LLM = "1"
extract_ir_sin_endurecer|.services["extract-ir"].environment.ANTHROPIC_API_KEY_FILE = "/run/secrets/x"
extract_ir_sin_endurecer|.services["extract-ir"].secrets = [{source: "app_app_key", target: "app_app_key"}]
extract_ir_sin_endurecer|.services["extract-ir"].image = "python:3.12"
bloque_incompleto|.services |= del(.["worker-rescate"])
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["extract-ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["extract-ir:ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["otro:extract-ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: {"extract-ir": "ir"}}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: {"extract-ir": null}}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, external_links: ["extract-ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, external_links: ["extract-ir:ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, external_links: {"extract-ir": "ir"}}
ok|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["redis:cache"]}
ok|.services["worker-rescate"].links = ["extract-ir"]
red_externa|.networks["rescate-ir"].name = "otra-isla_rescate-ir"
red_externa|.networks["rescate-ir"].name = "rescate-ir"
red_externa|.networks["rescate-ir"] |= del(.name)
ok|.networks["rescate-ir"].external = false
red_no_interna|.networks["rescate-ir"].internal = false
token_archivo_suelto|.services["worker-rescate"].volumes[0].source = "secretos/extract-ir-cliente"
token_archivo_suelto|.services["extract-ir"].volumes[0].source = ($S + "/otra")
token_archivo_suelto|.services["extract-ir"].volumes[0].source = "/srv/../etc/extract-ir-cliente"
extract_ir_sin_endurecer|.services["extract-ir"].image = "otra-isla-extract-ir:local"
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: $S, target: "/m", read_only: true}]}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: ($S | sub("/[^/]+$"; "")), target: "/m", read_only: true}]}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: "/", target: "/m", read_only: true}]}
token_archivo_suelto|.services["worker-rescate"].volumes[0].source = "/var/lib/islas-secretos/otra/extract-ir-cliente" | .services["extract-ir"].volumes[0].source = "/var/lib/islas-secretos/otra/extract-ir-cliente"
ok|.services.otro = {image: "x", volumes: [{type: "bind", source: ($S + "/otro-consumidor"), target: "/m", read_only: true}]}
grupo_token|.services.worker = {image: "x", networks: {"net-workers": null}, user: "10001:10001"}
grupo_token|.services.worker = {image: "x", networks: {"net-workers": null}, user: "1000:10010"}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: "/var/lib/./islas-secretos", target: "/m", read_only: true}]}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: ($S + "/./"), target: "/m", read_only: true}]}
network_mode|.services.otro = {image: "x", network_mode: "service:worker-rescate"}
network_mode|.services.otro = {image: "x", network_mode: "container:calify-worker-rescate-1"}
token_otro_servicio|.services.otro = {image: "x", volumes_from: ["worker-rescate:ro"]}
token_otro_servicio|.services["worker-rescate"].volumes_from = ["otro"]
token_otro_servicio|.services["extract-ir"].volumes_from = ["otro"]
token_otro_servicio|.secrets = ((.secrets // {}) + {s: {file: ($S + "/extract-ir-cliente/token")}}) | .services.otro = {image: "x", secrets: [{source: "s", target: "/run/secrets/s"}]}
token_otro_servicio|.configs = ((.configs // {}) + {c: {file: ($S + "/extract-ir-cliente/./token")}}) | .services.otro = {image: "x", configs: [{source: "c", target: "/c"}]}
token_otro_servicio|.secrets = ((.secrets // {}) + {e: {environment: "extract-ir-token"}}) | .services.otro = {image: "x", secrets: [{source: "e", target: "/run/secrets/e"}]}
token_archivo_suelto|.configs = ((.configs // {}) + {e: {environment: "extract-ir-token"}}) | .services["worker-rescate"].configs = [{source: "e", target: "/e"}]
token_otro_servicio|.volumes = ((.volumes // {}) + {v: {driver: "local", driver_opts: {type: "none", o: "bind", device: $S}}}) | .services.otro = {image: "x", volumes: [{type: "volume", source: "v", target: "/m"}]}
ok|.volumes = ((.volumes // {}) + {v: {driver: "local", driver_opts: {type: "none", o: "bind", device: ($S + "/otro-consumidor")}}}) | .services.otro = {image: "x", volumes: [{type: "volume", source: "v", target: "/m"}]}
token_otro_servicio|.services.otro = {image: "x", pid: "service:worker-rescate"}
token_otro_servicio|.services.otro = {image: "x", pid: "host"}
token_otro_servicio|.services.otro = {image: "x", ipc: "service:extract-ir"}
network_mode|.services.otro = {image: "x", network_mode: "host"}
ok|.services.otro = {image: "x", network_mode: "none"}
token_otro_servicio|.services["worker-rescate"].pid = "host"
nombre_proyecto|.name = "repo"
CASOS
}

@test "red_interna: el fixture ok pasa y no imprime ni deja en el buzón el token" {
  run "$D" v2
  afirmar_ok
  [[ "$output" != *"$TOKEN_VALOR"* ]]
  [[ "$(buzon)" != *"$TOKEN_VALOR"* ]]
  [[ "$(cat "$STUB_LOG")" != *"$TOKEN_VALOR"* ]]
}

@test "red_interna: cada variación del ok renderizado cae en el motivo del contrato (o pasa)" {
  local m f n=0
  while IFS='|' read -r -u 3 m f; do
    n=$((n + 1))
    echo "caso $n: $m :: $f"
    preparar_red
    config_de extract-ir-ok "$f"
    run "$D" v2
    if [[ $m == ok ]]; then afirmar_ok; else afirmar_fallo "$m"; fi
  done 3< <(variaciones)
  [ "$n" -eq 89 ]
}

@test "red_interna: un tercero que monta cualquier ancestro del archivo del token, hasta /, falla (token_otro_servicio)" {
  local a="$SECRETOS/extract-ir-cliente/token" n=0
  while :; do
    a=${a%/*}
    [[ -n $a ]] || a=/
    n=$((n + 1))
    echo "ancestro $a"
    preparar_red
    config_de extract-ir-ok ".services.otro = {image: \"x\", volumes: [{type: \"bind\", source: \"$a\", target: \"/m\", read_only: true}]}"
    run "$D" v2
    afirmar_fallo token_otro_servicio
    [[ $a != / ]] || break
  done
  [ "$n" -ge 4 ]
}

@test "red_interna f: archivo del token ausente, directorio, enlace, vacío o con un modo distinto de 0440 falla (token_archivo_invalido)" {
  local caso t
  for caso in falta directorio enlace vacio m0400 m0444 m0600 m0640 m0450 m0460 m0441 m0442 m0540 m0550; do
    echo "caso $caso"
    preparar_red
    t="$SECRETOS/extract-ir-cliente/token"
    case $caso in
      falta) rm -f "$t" ;;
      directorio) rm -f "$t"; mkdir "$t" ;;
      enlace) printf '%s' "$TOKEN_VALOR" > "$SECRETOS/otro"; chmod 0440 "$SECRETOS/otro"; rm -f "$t"; ln -s "$SECRETOS/otro" "$t" ;;
      vacio) rm -f "$t"; : > "$t"; chmod 0440 "$t" ;;
      m*) chmod "${caso#m}" "$t" ;;
    esac
    run "$D" v2
    afirmar_fallo token_archivo_invalido
  done
}

@test "red_interna f: la carpeta del token distinta de 751 o enlace falla (token_archivo_invalido)" {
  local m c="$SECRETOS/extract-ir-cliente"
  for m in 0750 0755 0711 0771 0551; do
    echo "carpeta $m"
    preparar_red
    chmod "$m" "$c"
    run "$D" v2
    afirmar_fallo token_archivo_invalido
  done
  preparar_red
  mv -- "$c" "$SECRETOS/real"
  ln -s "$SECRETOS/real" "$c"
  run "$D" v2
  afirmar_fallo token_archivo_invalido
}

@test "red_interna f: un bind o un driver_opts.device de un tercero que es un enlace hacia la carpeta de secretos falla (token_otro_servicio)" {
  local l="$BATS_TEST_TMPDIR/repo/x"
  # El texto no dice extract-ir ni es ancestro del token: solo realpath lo ve.
  ln -sfn -- "$SECRETOS" "$l"
  config_de extract-ir-ok '.services.otro = {image: "x", volumes: [{type: "bind", source: ($S | sub("/secretos/calify$"; "/repo/x")), target: "/m", read_only: true}]}'
  run "$D" v2
  afirmar_fallo token_otro_servicio
  preparar_red
  ln -sfn -- "$SECRETOS/extract-ir-cliente" "$l"
  config_de extract-ir-ok '.volumes = ((.volumes // {}) + {v: {driver: "local", driver_opts: {type: "none", o: "bind", device: ($S | sub("/secretos/calify$"; "/repo/x"))}}})
    | .services.otro = {image: "x", volumes: [{type: "volume", source: "v", target: "/m"}]}'
  run "$D" v2
  afirmar_fallo token_otro_servicio
  # Un enlace a una carpeta hermana sigue pasando.
  preparar_red
  mkdir -p "$SECRETOS/otro-consumidor"
  ln -sfn -- "$SECRETOS/otro-consumidor" "$l"
  config_de extract-ir-ok '.services.otro = {image: "x", volumes: [{type: "bind", source: ($S | sub("/secretos/calify$"; "/repo/x")), target: "/m", read_only: true}]}'
  run "$D" v2
  afirmar_ok
}

@test "red_interna f: la carpeta se compara con el dueño de desplegar.json (CONF_DUENO), no con el uid de quien corre" {
  # Sin root no se puede tener la carpeta y desplegar.json de dueños distintos (conf_confiable exige el mismo
  # CONF_DUENO): se fija el texto del script.
  grep -qF '"751 $CONF_DUENO"' "$D"
  [ -z "$(grep -nF '751 $(id -u)' "$D")" ]
}

@test "red_interna f: 0440 con un dueño o un grupo distinto del que declara desplegar.json falla (token_archivo_invalido)" {
  conf_mod '.red_interna.token_uid += 1'
  run "$D" v2
  afirmar_fallo token_archivo_invalido
  preparar_red
  conf_mod '.red_interna.token_gid += 1'
  run "$D" v2
  afirmar_fallo token_archivo_invalido
}

@test "red_interna f: archivo regular, no vacío, 0440 y con el dueño:grupo de desplegar.json pasa (el 10001:10010 del contenedor)" {
  # En producción token_uid:token_gid es el derivado en el host de 10001:10010 (Tarea 2: 300665360:300665369 para
  # calify); sin root el test no puede hacer chown a esos ids, así que el candado declara los del usuario del test.
  [ "$(stat -c '%a %u %g' "$SECRETOS/extract-ir-cliente/token")" = "440 $(id -u) $(id -g)" ]
  [ "$(stat -c '%a %u' "$SECRETOS/extract-ir-cliente")" = "751 $(id -u)" ]
  [ "$(jq -r '"\(.red_interna.token_uid) \(.red_interna.token_gid)"' "$ISLA_DESPLEGAR_CONF_TEST")" = "$(id -u) $(id -g)" ]
  run "$D" v2
  afirmar_ok
}

@test "red_interna f: sin red_interna declarada el archivo del token no se mira (isla sin candado)" {
  candado_con sin
  rm -f "$SECRETOS/extract-ir-cliente/token"
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2"}'
  run "$D" v2
  afirmar_ok
}

@test "red_interna: el aviso del buzón de red_interna llega tal cual (sin motivo ni valores) y el vigía acepta la etapa" {
  config_de extract-ir-url-otro-host
  run "$D" v2
  afirmar_fallo url_host
  [[ "$(buzon)" != *motivo* ]]
  grep -qE 'etapa=\([^)]*\|red_interna[|)]' "$RAIZ/roles/islas/files/islas-vigia"
}
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 4 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-def.bats'`
- Verde: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 4 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-def.bats tests/isla-red-interna-abc.bats tests/isla-desplegar.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/isla-red-interna-def.bats'`
- Lint: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 4 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck -x roles/islas/files/isla-desplegar'`

(Las variaciones y los ancestros ya pasan con el jq de la Tarea 3; el rojo de este archivo es el del chequeo f.)

Commit local: `git -c core.fsmonitor=false commit --only -m "Comprueba en el host el archivo del token de extract-ir (0440 con su dueño) y fija las variaciones del contrato" -- roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats`.

## Tarea 5 — Plantilla `extract-ir.compose.yml`, rotación sin reinicio, README y runbook

Archivos: `docs/plantillas/isla/extract-ir.compose.yml` (nuevo), `docs/rotacion-secretos.md` (sección nueva tras `### Token del túnel de Cloudflare`), `README.md` (fila nueva en la tabla «Qué crea por isla», tras la fila que empieza por `| Túnel |`, `README.md:1534` en `637d5b2`; anclar por ese texto), `docs/runbook-isla-calify.md` (una línea que nombre la `etapa red_interna` de `isla-desplegar` y su `DESPLIEGUE_FALLIDO … etapa=red_interna motivo=<m>`, junto a la mención existente de `etapa=secretos`, `:130`), `tests/extract-ir-plantilla.bats` (nuevo).

Plantilla: la misma estructura que el fixture compartido `extract-ir-ok.yml` (endurecimiento, healthcheck, `user`/`group_add`, `rescate-ir` sin `name`), con un comentario de cabecera y el `healthcheck.test` en forma de bloque (la línea de 139 caracteres del fixture no pasaría `yamllint`). Comprobado por el arquitecto: `yamllint -s` en 0 y, leída con `yq -o json | jq -S`, idéntica al fixture ok. Contenido exacto:
```yaml
# extract-ir en la red interna rescate-ir de una isla (infra-contabo, rol islas; docs/rotacion-secretos.md). Se usa como
# archivo ADICIONAL, después del compose de la aplicación (que da la imagen y el resto de worker-rescate):
#   docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.endurecido.yml -f extract-ir.compose.yml up -d --wait
# Misma estructura que el fixture compartido extract-ir-ok.yml de hefesto-scaffold (un test lo compara).
# - red_interna en la isla la declara César, nunca el rol por sí solo. RESCATE_EXTRACT_IR_RED_INTERNA=true solo tiene
#   sentido con red_interna declarada: sin ella el candado de isla-desplegar falla (isla_sin_red_interna).
# - El token lo leen worker-rescate (82:82) y extract-ir (10001:10001) por el grupo 10010: archivo 0440, dueño 10001,
#   grupo 10010, en una CARPETA montada de solo lectura (la rotación por rename se ve sin reiniciar). Ningún otro
#   servicio monta la carpeta, entra a rescate-ir ni lleva el grupo 10010.
# - Sin ports y sin name en rescate-ir: solo worker-rescate alcanza a extract-ir, por la red interna.
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
```

Sección de `docs/rotacion-secretos.md`, título exacto `### Token de extract-ir (red interna, sin reinicio)`: procedimiento (cargar el valor nuevo en sops con `make isla-secreto-pegar ISLA=<slug> VARIABLE=EXTRACT_IR_TOKEN REEMPLAZAR=1` → apply del rol islas; el `copy` de Ansible escribe un temporal en la misma carpeta y hace rename, el lector nunca ve el archivo a medias; el adaptador relee el archivo en cada llamada, sin reinicio de contenedores); **por qué se monta la carpeta y no el archivo**: un bind de un archivo fija el inodo y el rename lo cambia, el contenedor seguiría viendo el viejo (inodo) hasta recrearlo; con la carpeta el contenedor ve el archivo nuevo; **por qué la carpeta del consumidor es 0751**: en Docker rootless la carpeta se ve como `65534:0` dentro del contenedor, y los dos lectores (82 y 10001, con el grupo 10010) son «otros»: necesitan `x` en la carpeta para llegar a `token`, sin poder listarla ni escribir; verificación (`isla-desplegar` exige el archivo en modo exactamente 0440 con dueño 10001 y grupo 10010 dentro del contenedor, no vacío ni enlace, y la carpeta en 751 de root); rollback (sops anterior y apply). Debe contener la palabra `inodo`.

Fila de README: `| Red interna (extract-ir) | Opcional (`red_interna: {red, servicios: [worker-rescate, destino], destino, url_variable, token: {consumidor, archivo, ruta_contenedor}}`, con los valores del contrato de hefesto-scaffold): …` describiendo el candado (etapa `red_interna` de `isla-desplegar`, las reglas y motivos del contrato más los de infra, la compuerta, `desplegar.json`, token 0440 de 10001:10010 leído por el grupo 10010) y terminando con: «Poner `red_interna` en una isla real lo decide César: el repo no la declara en ninguna isla real.»

Tests de aceptación (`tests/extract-ir-plantilla.bats`):

```bash
#!/usr/bin/env bats
# Tarea 5 del plan rescate-extract-ir-red-interna-r3: la plantilla tiene la estructura del fixture ok compartido y pasa por
# el MISMO candado de isla-desplegar (sin docker); la rotación sin reinicio está documentada, el runbook nombra la etapa
# y ninguna isla real declara red_interna.
bats_require_minimum_version 1.5.0
load ayudante
load red-interna

P="$RAIZ/docs/plantillas/isla/extract-ir.compose.yml"

setup() { preparar_red; }

# config_de_plantilla [filtro jq]: la plantilla renderizada como la entregaría docker compose config (slug calify).
config_de_plantilla() {
  renderizar_fixture "$P" calify | jq "${1:-.}" > "$BATS_TEST_TMPDIR/config.json"
  export STUB_CONFIG="$BATS_TEST_TMPDIR/config.json"
}

@test "plantilla: misma estructura que el fixture ok compartido (endurecimiento, healthcheck, user, group_add, red sin name)" {
  [ "$(yq -o json '.' "$P" | jq -S -c .)" = "$(yq -o json '.' "$FIX/extract-ir-ok.yml" | jq -S -c .)" ]
  [ "$(yq -o json '.networks["rescate-ir"] | has("name")' "$P")" = false ]
  [ "$(yq -o json '.services["extract-ir"] | has("ports")' "$P")" = false ]
}

@test "plantilla: pasa en positivo por el candado de isla-desplegar (mismo jq, sin docker)" {
  config_de_plantilla
  run "$D" v2
  afirmar_ok
}

@test "plantilla: sin internal: true el mismo candado la rechaza (red_no_interna)" {
  config_de_plantilla '.networks["rescate-ir"] |= del(.internal)'
  run "$D" v2
  afirmar_fallo red_no_interna
}

@test "plantilla: con la isla sin red_interna la plantilla falla cerrado (isla_sin_red_interna)" {
  candado_con sin
  config_de_plantilla
  run "$D" v2
  afirmar_fallo isla_sin_red_interna
}

@test "rotación: la sección del token de extract-ir explica el rename atómico, la relectura y por qué la carpeta" {
  grep -qx '### Token de extract-ir (red interna, sin reinicio)' "$RAIZ/docs/rotacion-secretos.md"
  local sec
  sec=$(awk '/^### Token de extract-ir/{f=1;next} /^### /{f=0} f' "$RAIZ/docs/rotacion-secretos.md")
  [[ "$sec" == *sops* ]]
  [[ "$sec" == *rename* ]]
  [[ "$sec" == *inodo* ]]
  [[ "$sec" == *carpeta* ]]
  [[ "$sec" == *"sin reinicio"* ]]
  [[ "$sec" == *"relee"* ]]
  [[ "$sec" == *0440* ]]
  [[ "$sec" == *0751* ]]
}

@test "README: la tabla de campos de isla documenta red_interna y deja la decisión a César" {
  grep -qE '^\| Red interna \(extract-ir\) \|' "$RAIZ/README.md"
  grep -E '^\| Red interna \(extract-ir\) \|' "$RAIZ/README.md" | grep -q 'red_interna'
  grep -E '^\| Red interna \(extract-ir\) \|' "$RAIZ/README.md" | grep -q 'lo decide César'
}

@test "runbook: el runbook de la isla calify nombra la etapa red_interna de isla-desplegar" {
  grep -q 'etapa red_interna' "$RAIZ/docs/runbook-isla-calify.md"
}

@test "ninguna isla real declara red_interna (poner red_interna en una isla real lo decide César)" {
  run grep -rEn '^[[:space:]]*red_interna:' "$RAIZ/group_vars" "$RAIZ/islas" "$RAIZ"/docs/islas-*-ejemplo.yml
  [ "$status" -eq 1 ]
}
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 5 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/extract-ir-plantilla.bats'`
- Verde: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 5 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/extract-ir-plantilla.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/extract-ir-plantilla.bats'`
- Lint: `bash $S/verificar.sh rescate-extract-ir-red-interna-r3 5 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'`

(El último test ya pasa hoy; fija que este carril no declara `red_interna`.)

Commit local: `git -c core.fsmonitor=false commit --only -m "Agrega la plantilla de extract-ir en red interna y documenta la rotación del token" -- docs/plantillas/isla/extract-ir.compose.yml docs/rotacion-secretos.md README.md docs/runbook-isla-calify.md tests/extract-ir-plantilla.bats`.

## Final

bash $S/verificar.sh rescate-extract-ir-red-interna-r3 final 'red-team-fuzzer .'
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 final '~/bin/carga-segura rescate-extract-ir-red-interna-r3-final-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'

(`universal-pattern-detector` solo mira `.php`/`.ts`/`.py` y excluye `tests/`: aquí no prueba nada; la evidencia del script es el shellcheck.)

Publicación (solo el arquitecto; el constructor NO lo corre: ni push, ni `gh pr create`):
1. Base: `gh pr view 66 --json state -q .state`; si imprime `MERGED`, la base es `main`; si no, `feature/hefesto-desplegar`.
2. `git push -u origin feature/rescate-extract-ir-red-interna`
3. `gh pr create --base <base> --head feature/rescate-extract-ir-red-interna --title "Candado de red interna para extract-ir en isla-desplegar" --body-file .superpowers/minimax/rescate-extract-ir-red-interna-r3/pr.md` (el arquitecto escribe `pr.md` antes, sin código ni secretos).

Orden de merge: este carril se fusiona después de ci-tests-reales. Antes de pedir el merge, el arquitecto comprueba que el log del job bats del PR muestra `ok` (no `# skip`) en el test de paridad.

Remoto (lo corre el arquitecto):
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R buguenocesar92/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'


Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic): «skipping» no vale para ninguno.

## Datos de cliente: no

El carril no lee ni mueve datos de clientes: solo configuración de despliegue, fixtures sintéticos y un token de servicio que nunca se imprime ni se lee (el chequeo f solo hace `stat`).

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-extract-ir-red rescate-extract-ir-red-interna-r3` sobre el plan SELLADO, en este
orden: cada bloque `fase=shell` con `bash -euo pipefail` en el worktree (`$S` y `$SLUG` exportados; si sale != 0 escribe
`bloqueo.md` y para) y cada bloque `fase=codigo` con Codex en sandbox, que solo puede tocar las `rutas=`. Los tests, la
plantilla y los 10 fixtures (con su sha256) los escribe el guion con heredoc, byte a byte desde este plan; Codex solo
implementa lo que el plan describe sin texto exacto. Los `verificar.sh` son los literales de cada tarea, cada uno precedido
de su espera en carga-segura. Antes de cada commit, `git add` solo de los archivos NUEVOS de la tarea (sin él,
`commit --only` no acepta rutas sin seguimiento) y un `git status` que prueba que no hay cambios fuera de sus rutas. El
final remoto (`gh pr checks`) y la publicación los corre el arquitecto: no están aquí.

```guion tarea=0 fase=shell
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
```

```guion tarea=1 fase=shell
cat > tests/islas-red-interna-validar.bats <<'FIN_GUION_TESTS_ISLAS_RED_INTERNA_VALIDAR_BATS'
#!/usr/bin/env bats
# red_interna por isla (plan rescate-extract-ir-red-interna-r3, tarea 1): forma estricta del bloque que habilita el
# candado de red de isla-desplegar. Nombres comunes con hefesto-scaffold: red rescate-ir, servicios worker-rescate y
# extract-ir; el token lo leen los dos por el grupo 10010 (consumidor extract-ir-cliente 10001:10010, modo 0440).
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
RELLENO=$(printf 'x%.0s' {1..24})
SA='{"app": {"uid": 82, "gid": 82, "archivos": {"app_key": "APP_KEY", "db_password": "DB_PASSWORD"}},
  "db": {"uid": 999, "gid": 999, "archivos": {"db_password": "DB_PASSWORD"}},
  "cloudflared": {"uid": 65532, "gid": 65532, "archivos": {"tunnel_token": "CLOUDFLARED_TUNNEL_TOKEN"}},
  "extract-ir-cliente": {"uid": 10001, "gid": 10010, "modo": "0440", "archivos": {"token": "EXTRACT_IR_TOKEN"}}}'
RI='{"red": "rescate-ir", "servicios": ["worker-rescate", "extract-ir"], "destino": "extract-ir",
  "url_variable": "RESCATE_EXTRACT_IR_URL",
  "token": {"consumidor": "extract-ir-cliente", "archivo": "token", "ruta_contenedor": "/run/secrets/extract-ir"}}'
CALIFY=$(jq -c --argjson sa "$SA" --argjson ri "$RI" '. + {secretos_archivos: $sa, red_interna: $ri}' <<<'{"slug": "calify",
  "entrada": "tunel", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24", "dominio": "api.calify.test",
  "repo": "buguenocesar92/calify-fit-api", "recursos": {"cpus": 5, "memoria": "5G", "pids": 2048},
  "secretos_requeridos": ["APP_KEY", "DB_PASSWORD"]}')
SECRETOS="{\"calify\": {\"APP_KEY\": \"k$RELLENO\", \"DB_PASSWORD\": \"db$RELLENO\",
  \"CLOUDFLARED_TUNNEL_TOKEN\": \"t$RELLENO\", \"EXTRACT_IR_TOKEN\": \"e$RELLENO\"}}"

validar() {
  local lista=$1
  shift
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" -e islas_activo=true -e "{\"islas_lista\": $lista}" \
    -e "{\"islas_secretos\": $SECRETOS}" "$@" </dev/null 2>&1
}

@test "validar red_interna: la forma completa pasa (consumidor del token 10001:10010, modo 0440)" {
  run validar "[$CALIFY]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validar red_interna: una isla sin el campo sigue pasando (es opcional)" {
  run validar "[$(jq -c 'del(.red_interna)' <<<"$CALIFY")]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validar red_interna: cada forma inválida falla nombrando la isla y sin mostrar valores" {
  local mod
  for mod in \
    '.red_interna = "x"' '.red_interna = []' '.red_interna.otra = 1' 'del(.red_interna.red)' \
    'del(.red_interna.destino)' 'del(.red_interna.url_variable)' 'del(.red_interna.token)' \
    '.red_interna.red = "Rescate"' '.red_interna.red = "-ir"' '.red_interna.red = "a b"' \
    '.red_interna.red = ("a" * 64)' '.red_interna.red = 5' \
    '.red_interna.servicios = "worker-rescate,extract-ir"' '.red_interna.servicios = ["worker-rescate"]' \
    '.red_interna.servicios = ["worker-rescate", "worker-rescate"]' \
    '.red_interna.servicios = ["worker-rescate", "extract-ir", "otro"]' \
    '.red_interna.servicios = ["worker-rescate", "Extract-IR"]' '.red_interna.servicios = ["worker-rescate", "../x"]' \
    '.red_interna.destino = "otro"' '.red_interna.destino = 3' \
    '.red_interna.url_variable = "url"' '.red_interna.url_variable = "ISLA_URL"' \
    '.red_interna.url_variable = ("A" * 65)' \
    '.red_interna.token = "x"' '.red_interna.token.otra = 1' 'del(.red_interna.token.archivo)' \
    'del(.red_interna.token.consumidor)' 'del(.red_interna.token.ruta_contenedor)' \
    '.red_interna.token.consumidor = "app-x"' '.red_interna.token.consumidor = "db"' \
    '.red_interna.token.archivo = "otro"' \
    '.red_interna.token.ruta_contenedor = "run/x"' '.red_interna.token.ruta_contenedor = "/run/../etc"' \
    '.red_interna.token.ruta_contenedor = "/run/a b"' '.red_interna.token.ruta_contenedor = "/run/otra"' \
    '.red_interna.red = "otra-red"' '.red_interna.servicios = ["app", "extract-ir"]' '.red_interna.url_variable = "OTRA_URL"' \
    '.red_interna.servicios = ["worker-rescate", "otro"]' \
    '.secretos_archivos["extract-ir-cliente"].modo = "0400"' '.secretos_archivos["extract-ir-cliente"].modo = "0444"' \
    '.secretos_archivos["extract-ir-cliente"].modo = "0640"' '.secretos_archivos["extract-ir-cliente"].modo = "0600"' \
    'del(.secretos_archivos["extract-ir-cliente"].modo)' \
    '.secretos_archivos["extract-ir-cliente"].uid = 82' '.secretos_archivos["extract-ir-cliente"].gid = 10001' \
    '.secretos_archivos["extract-ir-cliente"].gid = 82' '.secretos_archivos["extract-ir-cliente"] = "x"' \
    '.secretos_archivos = []' 'del(.secretos_archivos)' 'del(.secretos_archivos["extract-ir-cliente"].archivos)' \
    '.secretos_archivos["extract-ir-cliente"].archivos = {"otro": "EXTRACT_IR_TOKEN"}'; do
    run validar "[$(jq -c "$mod" <<<"$CALIFY")]"
    [ "$status" -ne 0 ] || { echo "pasó: $mod"; false; }
    [[ "$output" == *"Isla calify: red_interna"* ]] || { echo "otro motivo: $mod"; echo "$output"; false; }
  done
}

@test "esquema isla-v1: red_interna con la forma exacta pasa por scripts/hefesto-esquema.py; otra clave u otra red fallan" {
  local base="$RAIZ/tests/fixtures/esquemas/isla-comando.yml" mod
  yq -o json -I0 '.' "$base" | jq -c --argjson ri "$RI" '. + {red_interna: $ri}' > "$BATS_TEST_TMPDIR/isla.json"
  run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$BATS_TEST_TMPDIR/isla.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  for mod in '.red_interna.otra = 1' '.red_interna.red = "otra-red"' '.red_interna.servicios = ["worker-rescate", "worker-rescate"]' \
    '.red_interna.token.ruta_contenedor = "/run/otra"'; do
    jq -c "$mod" "$BATS_TEST_TMPDIR/isla.json" > "$BATS_TEST_TMPDIR/mala.json"
    run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$BATS_TEST_TMPDIR/mala.json"
    [ "$status" -eq 1 ] || { echo "pasó: $mod"; echo "$output"; false; }
    [[ "$output" == *red_interna* ]]
  done
}

@test "validar red_interna: el mensaje de error no incluye los valores del bloque" {
  run validar "[$(jq -c '.red_interna.red = "Mal Nombre SENTINELA"' <<<"$CALIFY")]"
  [ "$status" -ne 0 ]
  [[ "$output" == *"Isla calify: red_interna"* ]]
  [[ "$output" != *SENTINELA* ]]
}
FIN_GUION_TESTS_ISLAS_RED_INTERNA_VALIDAR_BATS
```

```guion tarea=1 fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 1 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-validar.bats'
```

```guion tarea=1 fase=codigo rutas=schemas/isla-v1.schema.json,roles/islas/tasks/validar.yml
Implementa la Tarea 1 del plan («## Tarea 1 — Forma de `red_interna` en `validar.yml`»). El test
`tests/islas-red-interna-validar.bats` ya está escrito: no lo toques.
(a) `schemas/isla-v1.schema.json`: agrega a `properties` (del nivel superior) la propiedad `red_interna` exactamente como el
bloque json «Propiedad nueva del esquema» de la Tarea 1, con el formato del archivo (indentación de 2 espacios, una clave
por línea, como el resto). No cambies nada más del archivo (ni `required` ni otras propiedades).
(b) `roles/islas/tasks/validar.yml`: inserta UNA tarea nueva `ansible.builtin.assert` inmediatamente después de la línea 146
(`    label: "{{ isla.slug }}"`, fin de «Validar canal y smoke de cada isla (opcionales)», líneas 120-146) y antes del
comentario de la línea 148 (`# El runner de GitHub es OPCIONAL…`, que con 149-150 encabeza «Validar el runner de cada isla
(opcional)»): nunca entre ese comentario y su tarea; una línea en blanco antes y otra después de la tarea nueva. Forma
literal (párrafo «Forma literal de la tarea», bloque yaml): `quiet: true`, `vars: {isla: "{{ islas_lista[i] }}"}`,
`when: islas_lista[i].red_interna is defined`, `loop: "{{ range(islas_lista | length) | list }}"`, `loop_control:` con
`loop_var: i` y `label: "{{ islas_lista[i].slug }}"` (NUNCA `loop_var: isla`: el fallo volcaría la isla), y `fail_msg: >-` cuya
primera línea empieza por `Isla {{ isla.slug }}: red_interna` y que no interpola ningún valor del bloque ni de
`secretos_archivos`. `that:` = las reglas 1-10 de «Reglas del assert», una aserción por elemento y EN ESE ORDEN LITERAL,
sin regex (`==` contra las constantes exactas, con `is string`/`is mapping`/`is sequence` antes donde el plan lo indica, y
los `default` de las reglas 9 y 10 tal como están escritos). Líneas de 120 caracteres como máximo (yamllint del repo),
sin valores octales implícitos; el resto del archivo no cambia.
```

```guion tarea=1 fase=shell
python3 - <<'FIN_GUION_ORDEN_VALIDAR'
l = open('roles/islas/tasks/validar.yml', encoding='utf-8').read().split('\n')
i = next(k for k, x in enumerate(l) if x.startswith('- name: Validar canal y smoke de cada isla'))
j = next(k for k, x in enumerate(l) if x.startswith('# El runner de GitHub es OPCIONAL'))
assert l[j - 1] == '', 'sin línea en blanco antes del comentario del runner'
assert l[j + 3] == '- name: Validar el runner de cada isla (opcional)', 'el comentario quedó separado de su tarea'
assert i < j and sum(x.startswith('- name: ') for x in l[i:j]) == 2, 'la tarea nueva no está entre canal/smoke y el runner'
assert any(x.strip() == 'when: islas_lista[i].red_interna is defined' for x in l[i:j]), 'falta when: islas_lista[i].red_interna is defined en la tarea nueva'
assert any(x.strip() == 'loop_var: i' for x in l[i:j]), 'la tarea nueva no usa loop_var: i (con loop_var: isla el fallo vuelca la isla)'
FIN_GUION_ORDEN_VALIDAR
```

```guion tarea=1 fase=shell
# no reanudable: si `git log -1` ya muestra «Valida la forma de red_interna por isla y en el esquema isla-v1 (token 0440 de 10001:10010)», el commit está hecho: reanudar con --desde el bloque siguiente
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-validar.bats tests/hefesto-esquemas.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/islas-red-interna-validar.bats'
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint"'
test -z "$(git -c core.fsmonitor=false status --short -- . ':!.superpowers' ':!schemas/isla-v1.schema.json' ':!roles/islas/tasks/validar.yml' ':!tests/islas-red-interna-validar.bats')"
git -c core.fsmonitor=false add -- tests/islas-red-interna-validar.bats
git -c core.fsmonitor=false commit --only -m "Valida la forma de red_interna por isla y en el esquema isla-v1 (token 0440 de 10001:10010)" -- schemas/isla-v1.schema.json roles/islas/tasks/validar.yml tests/islas-red-interna-validar.bats
```

```guion tarea=2 fase=shell
cat > tests/islas-red-interna-infra.bats <<'FIN_GUION_TESTS_ISLAS_RED_INTERNA_INFRA_BATS'
#!/usr/bin/env bats
# Tarea 2 del plan rescate-extract-ir-red-interna-r3: red_interna viaja como un campo más del desplegar.json existente
# (root:isla 0640) con la carpeta y el dueño derivado del token, el vigía acepta la etapa red_interna, el token se escribe
# 0440 (10001:10010 dentro del contenedor) de forma atómica, y la carpeta de secretos no entra en ningún repo restic.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
RESP="$RAIZ/roles/respaldos"
V="$R/files/islas-vigia"
S="$RAIZ/tests/stubs"
RELLENO=$(printf 'x%.0s' {1..24})
RI='{"red": "rescate-ir", "servicios": ["worker-rescate", "extract-ir"], "destino": "extract-ir",
  "url_variable": "RESCATE_EXTRACT_IR_URL",
  "token": {"consumidor": "extract-ir-cliente", "archivo": "token", "ruta_contenedor": "/run/secrets/extract-ir"}}'
SA='{"app": {"uid": 82, "gid": 82, "archivos": {"app_key": "APP_KEY"}},
  "extract-ir-cliente": {"uid": 10001, "gid": 10010, "modo": "0440", "archivos": {"token": "EXTRACT_IR_TOKEN"}}}'
CALIFY=$(jq -c --argjson sa "$SA" --argjson ri "$RI" '. + {secretos_archivos: $sa, red_interna: $ri}' <<<'{"slug": "calify",
  "entrada": "borde", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24", "dominio": "api.calify.test",
  "repo": "buguenocesar92/calify-fit-api", "recursos": {"cpus": 5, "memoria": "5G", "pids": 2048},
  "respaldo": {"plan": "intermedio"}}')
SECRETOS="{\"calify\": {\"APP_KEY\": \"k$RELLENO\", \"EXTRACT_IR_TOKEN\": \"t$RELLENO\"}}"

# conf <isla json> [más -e]: renderiza desplegar.json.j2 de esa isla en $BATS_TEST_TMPDIR/d.json.
conf() {
  local isla=$1
  shift
  renderizar "$R/templates/desplegar.json.j2" "$BATS_TEST_TMPDIR/d.json" -e "@$R/defaults/main.yml" \
    -e "{\"isla\": $isla, \"islas_lista\": [$isla]}" -i localhost, "$@"
}

@test "desplegar.json: con red_interna agrega un campo más (bloque, carpeta y dueño del token) y conserva los demás" {
  conf "$CALIFY"
  # subuid 300000000 + (2110 - 2100) * 65536 = 300655360; uid 10001 -> 300665360; gid 10010 -> 300665369.
  [ "$(jq -S -c '.red_interna' "$BATS_TEST_TMPDIR/d.json")" = "$(jq -S -c -n --argjson ri "$RI" \
    '$ri + {secretos: "/var/lib/islas-secretos/calify", token_uid: 300665360, token_gid: 300665369}')" ]
  [ "$(jq -c '[.version, .slug, .repo, .canal, .firma_saltar, .smoke]' "$BATS_TEST_TMPDIR/d.json")" = \
    '[1,"calify","buguenocesar92/calify-fit-api","estable",false,null]' ]
}

@test "desplegar.json: sin red_interna la clave no existe (el JSON es el de siempre, sin candado)" {
  conf "$(jq -c 'del(.red_interna)' <<<"$CALIFY")"
  [ "$(jq -c 'has("red_interna")' "$BATS_TEST_TMPDIR/d.json")" = false ]
  [ "$(jq -c . "$BATS_TEST_TMPDIR/d.json")" = \
    '{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":false,"smoke":null}' ]
}

@test "isla.yml: red_interna usa la misma tarea, plantilla, ruta, dueño y modo de siempre (sin otra plantilla ni ruta)" {
  run tarea roles/islas/tasks/isla.yml "Configuración de isla-desplegar (firma, canal y smoke) — isla {{ isla.slug }}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *'"src": "desplegar.json.j2"'* ]]
  [[ "$output" == *'"dest": "{{ islas_preparado }}/desplegar.json"'* ]]
  [[ "$output" == *'"owner": "root"'* ]]
  [[ "$output" == *'"group": "{{ islas_usuario }}"'* ]]
  [[ "$output" == *'"mode": "0640"'* ]]
  [ "$(ls "$R/templates" | grep -c 'desplegar')" -eq 1 ]
}

@test "islas-vigia: la etapa red_interna pasa al log; una etapa inventada sigue siendo inválida" {
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log" ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh" LOGGER_BIN=true
  export ISLAS_CONF="$BATS_TEST_TMPDIR/islas.conf" ISLAS_ESCUCHA=172.31.251.1 ISLAS_RED=islas ISLAS_BORDE=vps-ingress
  export DOCKER_BIN="$S/islas-docker" SS_BIN="$S/islas-ss" STUB_SS="$BATS_TEST_TMPDIR/ss.txt"
  export STUB_RED_CONTENEDORES="vps-ingress " ISLAS_BUZON="$BATS_TEST_TMPDIR/buzon"
  mkdir -p "$ESTADO_ALERTAS" "$ISLAS_BUZON/calify"
  : > "$LOG_ALERTAS"
  printf 'calify 2110 18010 18011\n' > "$ISLAS_CONF"
  : > "$STUB_SS"
  echo 'ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=red_interna' > "$ISLAS_BUZON/calify/1-1.alerta"
  echo 'ISLA_DESPLIEGUE_FALLIDO etiqueta=v3 anterior=v1 etapa=red_interna,x' > "$ISLAS_BUZON/calify/1-2.alerta"
  run "$V"
  grep -qx 'ISLA_DESPLIEGUE_FALLIDO isla=calify etiqueta=v2 anterior=v1 etapa=red_interna' \
    <(grep -E ' ISLA_DESPLIEGUE_FALLIDO( |$)' "$LOG_ALERTAS" | cut -d' ' -f2-)
  [ "$(grep -cE ' ISLA_BUZON_INVALIDO( |$)' "$LOG_ALERTAS")" -eq 1 ]
}

@test "token: derivado 0440, uid 10001 y gid 10010 del consumidor extract-ir-cliente dentro de la isla rootless" {
  printf '{{ islas_secretos_archivos_todos | to_json }}' > "$BATS_TEST_TMPDIR/sa.j2"
  renderizar "$BATS_TEST_TMPDIR/sa.j2" "$BATS_TEST_TMPDIR/sa.json" -e "@$R/defaults/main.yml" \
    -e "{\"islas_lista\": [$CALIFY]}" -i localhost,
  # subuid 300000000 + (2110 - 2100) * 65536 = 300655360; uid 10001 -> 300665360; gid 10010 -> 300665369.
  [ "$(jq -c '[.[] | select(.consumidor == "extract-ir-cliente") | [.archivo, .uid, .gid, .modo]]' \
    "$BATS_TEST_TMPDIR/sa.json")" = '[["token",300665360,300665369,"0440"]]' ]
}

@test "token: las tareas reales lo escriben 0440, con su dueño, y la reescritura es atómica (archivo nuevo, no in situ)" {
  local d="$BATS_TEST_TMPDIR/secretos" u g grupo mis ino1 ino2
  u=$(id -u)
  g=$(id -g)
  grupo=$(id -gn)
  # Sin root no se puede chown a 300665360:300665369: el dueño derivado se fija en el test anterior; aquí, el del test.
  mis=$(jq -cn --argjson u "$u" --argjson g "$g" '[{slug: "calify", consumidor: "extract-ir-cliente", archivo: "token",
    variable: "EXTRACT_IR_TOKEN", uid: $u, gid: $g, modo: "0440"}]')
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/secretos-archivo.yml" \
    -e "{\"isla\": $CALIFY, \"islas_secretos\": $SECRETOS, \"islas_mis_secretos\": $mis}" \
    -e "islas_secretos_dir=$d" -e "islas_usuario=$grupo" -e "islas_secretos_dueno=$(id -un)" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(stat -c '%a %u %g' "$d/calify/extract-ir-cliente/token")" = "440 $u $g" ]
  [ "$(cat "$d/calify/extract-ir-cliente/token")" = "t$RELLENO" ]
  ino1=$(stat -c %i "$d/calify/extract-ir-cliente/token")
  # Rotación: otro valor en sops. Ansible escribe un temporal en la misma carpeta y lo renombra: inodo distinto.
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/secretos-archivo.yml" \
    -e "{\"isla\": $CALIFY, \"islas_secretos\": {\"calify\": {\"APP_KEY\": \"k$RELLENO\", \"EXTRACT_IR_TOKEN\": \"nuevo$RELLENO\"}}, \"islas_mis_secretos\": $mis}" \
    -e "islas_secretos_dir=$d" -e "islas_usuario=$grupo" -e "islas_secretos_dueno=$(id -un)" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  ino2=$(stat -c %i "$d/calify/extract-ir-cliente/token")
  [ "$(cat "$d/calify/extract-ir-cliente/token")" = "nuevo$RELLENO" ]
  [ "$ino1" != "$ino2" ]
  [ "$(stat -c '%a' "$d/calify/extract-ir-cliente/token")" = 440 ]
  [[ "$output" != *"nuevo$RELLENO"* ]]
}

@test "token: las tareas reales dejan la carpeta del consumidor 0440 en 751 y las demás en 750" {
  local d="$BATS_TEST_TMPDIR/secretos" u g grupo mis
  u=$(id -u)
  g=$(id -g)
  grupo=$(id -gn)
  mis=$(jq -cn --argjson u "$u" --argjson g "$g" '[
    {slug: "calify", consumidor: "app", archivo: "app_key", variable: "APP_KEY", uid: $u, gid: $g, modo: "0400"},
    {slug: "calify", consumidor: "extract-ir-cliente", archivo: "token", variable: "EXTRACT_IR_TOKEN", uid: $u, gid: $g,
     modo: "0440"}]')
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/secretos-archivo.yml" \
    -e "{\"isla\": $CALIFY, \"islas_secretos\": $SECRETOS, \"islas_mis_secretos\": $mis}" \
    -e "islas_secretos_dir=$d" -e "islas_usuario=$grupo" -e "islas_secretos_dueno=$(id -un)" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(stat -c %a "$d/calify/extract-ir-cliente")" = 751 ]
  [ "$(stat -c %a "$d/calify/app")" = 750 ]
  [ "$(stat -c %a "$d/calify")" = 750 ]
  [ "$(stat -c %a "$d/calify/extract-ir-cliente/token")" = 440 ]
  [ "$(stat -c %a "$d/calify/app/app_key")" = 400 ]
}

@test "token: la tarea copy de secretos-archivo.yml no usa unsafe_writes (rename atómico: el lector nunca ve el archivo a medias)" {
  run tarea roles/islas/tasks/secretos-archivo.yml "Archivos de secretos de la isla {{ isla.slug }}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *'"ansible.builtin.copy"'* ]]
  [[ "$output" != *unsafe_writes* ]]
}

@test "respaldos: islas_secretos_dir no aparece en las rutas de ningún repo restic (respaldos_repos completo)" {
  printf '{{ respaldos_repos | to_json }}' > "$BATS_TEST_TMPDIR/r.j2"
  renderizar "$BATS_TEST_TMPDIR/r.j2" "$BATS_TEST_TMPDIR/r.json" -e "@$RESP/defaults/main.yml" \
    -e "@$RESP/vars/main.yml" -e "@$R/defaults/main.yml" -e islas_activo=true \
    -e "{\"islas_lista\": [$CALIFY]}" -i localhost,
  # El repo isla-calify existe y trae sus rutas (el test no pasa por vacío).
  [ "$(jq '[.[] | select(.nombre == "isla-calify")] | length' "$BATS_TEST_TMPDIR/r.json")" -eq 1 ]
  [ "$(jq '[.[] | select(.nombre == "isla-calify") | .rutas[]] | length' "$BATS_TEST_TMPDIR/r.json")" -gt 0 ]
  # Ninguna ruta de ningún repo (servidor, nfc, tenants, islas, adicionales) es la carpeta de secretos, está dentro de
  # ella ni es un ancestro suyo.
  [ "$(jq -r '[.[].rutas[]] | map(select(. as $r | "/var/lib/islas-secretos/calify/extract-ir-cliente/token"
    | (startswith(($r | rtrimstr("/")) + "/") or . == $r) or ($r | startswith("/var/lib/islas-secretos")))) | length' \
    "$BATS_TEST_TMPDIR/r.json")" -eq 0 ]
  # Ni los defaults, vars ni plantillas del rol respaldos nombran la carpeta.
  run grep -rn 'islas-secretos\|islas_secretos_dir' "$RESP/defaults" "$RESP/vars" "$RESP/templates"
  [ "$status" -eq 1 ]
}
FIN_GUION_TESTS_ISLAS_RED_INTERNA_INFRA_BATS
```

```guion tarea=2 fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 2 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-infra.bats'
```

```guion tarea=2 fase=shell
# no reanudable: si islas-vigia ya dice |smoke|red_interna), `git checkout -- roles/islas/files/islas-vigia` y reanudar aquí
python3 - <<'FIN_GUION_VIGIA'
p = 'roles/islas/files/islas-vigia'
t = open(p, encoding='utf-8').read()
viejo = "|up|readyz|smoke)$'"
assert t.count(viejo) == 1, 'la alternancia de etapas de re_buzon no está como dice el plan (islas-vigia:97)'
open(p, 'w', encoding='utf-8').write(t.replace(viejo, "|up|readyz|smoke|red_interna)$'"))
FIN_GUION_VIGIA
grep -qF "|readyz|smoke|red_interna)\$'" roles/islas/files/islas-vigia
```

```guion tarea=2 fase=codigo rutas=roles/islas/templates/desplegar.json.j2,roles/islas/tasks/secretos-archivo.yml,roles/islas/defaults/main.yml
Implementa la Tarea 2 del plan («## Tarea 2 — `red_interna` en el `desplegar.json` existente…»), salvo `islas-vigia` (ya
hecho por el script: no lo toques). El test `tests/islas-red-interna-infra.bats` ya está escrito: no lo toques.
(a) `roles/islas/templates/desplegar.json.j2`: termina el diccionario con
`| combine({'red_interna': isla.red_interna | combine({'secretos': …, 'token_uid': …, 'token_gid': …})} if isla.red_interna is defined else {}) | to_json`,
con `secretos` = `islas_secretos_dir ~ '/' ~ isla.slug` y `token_uid`/`token_gid` = `uid`/`gid` (enteros) del elemento de
`islas_secretos_archivos_todos` con ese `slug`, `consumidor` y `archivo` del bloque `token`. Si hace falta un `set`, va
dentro de la condición y con `{%- … -%}`: sin `red_interna` en la isla el renderizado debe ser byte a byte el de hoy.
(b) `roles/islas/tasks/secretos-archivo.yml`, tarea «Carpeta de cada consumidor de secretos» (líneas 14-23): el `mode` pasa
a exactamente
`"{{ '0751' if (islas_mis_secretos | selectattr('consumidor', 'equalto', islas_consumidor) | map(attribute='modo', default='0400') | map('string') | select('equalto', '0440') | list | length > 0) else '0750' }}"`
(si la línea supera 120 caracteres, pártela en un escalar plegado de YAML que yamllint acepte, sin cambiar la expresión).
Actualiza el comentario de cabecera (líneas 1-5) para decir que la carpeta de un consumidor con modo 0440 queda 0751
(paso para otros, sin lectura ni escritura) y las demás 0750. La tarea `copy` (26-36) NO se toca.
(c) `roles/islas/defaults/main.yml`: SOLO el comentario de las líneas 177-179: «Los directorios son de root (grupo de la isla,
0750)» pasa a «… 0750, o 0751 si el consumidor declara modo 0440»; reacomoda el párrafo del comentario para que ninguna
línea pase de 120 caracteres. Ninguna variable cambia.
```

```guion tarea=2 fase=shell
# no reanudable: si `git log -1` ya muestra «Lleva red_interna al desplegar.json, abre la carpeta del token 0751 para su grupo y acepta la etapa en el vigía», el commit está hecho: reanudar con --desde el bloque siguiente
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 2 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/islas-red-interna-infra.bats tests/islas-desplegar-rol.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/islas-red-interna-infra.bats'
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 2 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint"'
test -z "$(git -c core.fsmonitor=false status --short -- . ':!.superpowers' ':!roles/islas/templates/desplegar.json.j2' ':!roles/islas/tasks/secretos-archivo.yml' ':!roles/islas/defaults/main.yml' ':!roles/islas/files/islas-vigia' ':!tests/islas-red-interna-infra.bats')"
git -c core.fsmonitor=false add -- tests/islas-red-interna-infra.bats
git -c core.fsmonitor=false commit --only -m "Lleva red_interna al desplegar.json, abre la carpeta del token 0751 para su grupo y acepta la etapa en el vigía" -- roles/islas/templates/desplegar.json.j2 roles/islas/tasks/secretos-archivo.yml roles/islas/defaults/main.yml roles/islas/files/islas-vigia tests/islas-red-interna-infra.bats
```

```guion tarea=3 fase=shell
# no reanudable: antes de reanudar aquí, `git checkout -- tests/islas-red-interna-infra.bats .ansible-lint .yamllint` (el bloque agrega al final del bats y edita las dos listas de exclusión)
mkdir -p tests/fixtures/extract-ir
cat > tests/fixtures/extract-ir/extract-ir-ok.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_OK_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: acepta
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_OK_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-ok.yml | cut -d" " -f1)" = b51a24cf5dbe2b1e5ad210e269c7c2517ce74fc567b7ee1ba2b37ec57f9c7c1e
cat > tests/fixtures/extract-ir/extract-ir-tercer-servicio.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_TERCER_SERVICIO_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: tercer_servicio
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
  curioso:
    image: ${ISLA_SLUG}-curioso:${APP_REVISION:-local}
    networks:
      - rescate-ir
networks:
  rescate-ir:
    driver: bridge
    internal: true
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_TERCER_SERVICIO_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-tercer-servicio.yml | cut -d" " -f1)" = 77d479f5ba601f2efc05ba37778f397f1466338e394a539345c1da53af2bf590
cat > tests/fixtures/extract-ir/extract-ir-internal-false.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_INTERNAL_FALSE_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_no_interna
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: false
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_INTERNAL_FALSE_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-internal-false.yml | cut -d" " -f1)" = 56abb6218619740ef9c47225c1157c57c1c501b66707641d45f8155e92e1b05b
cat > tests/fixtures/extract-ir/extract-ir-montaje-rw.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_MONTAJE_RW_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: token_montaje_rw
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: false
networks:
  rescate-ir:
    driver: bridge
    internal: true
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_MONTAJE_RW_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-montaje-rw.yml | cut -d" " -f1)" = faf0ec4ca4b48e74bda272eced856a057f754d5620928b96b986817acb46e121
cat > tests/fixtures/extract-ir/extract-ir-red-external.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_RED_EXTERNAL_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_externa
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    external: true
    name: compartida-rescate-ir
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_RED_EXTERNAL_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-red-external.yml | cut -d" " -f1)" = 35fef23049b51e7bbc1714fb6dde3d6334fdf36e0356519801a3a06261e1870a
cat > tests/fixtures/extract-ir/extract-ir-network-mode.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_NETWORK_MODE_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: network_mode
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    network_mode: "service:worker-rescate"
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_NETWORK_MODE_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-network-mode.yml | cut -d" " -f1)" = a6d1efa5eaf27afe62fb1b9bc2e19da8b2c77a912b0fa0285201f3a5430fe28a
cat > tests/fixtures/extract-ir/extract-ir-alias-tercero.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_ALIAS_TERCERO_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: alias_tercero
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
      - net-otra
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
  senuelo:
    image: ${ISLA_SLUG}-senuelo:${APP_REVISION:-local}
    networks:
      net-otra:
        aliases:
          - extract-ir
networks:
  rescate-ir:
    driver: bridge
    internal: true
  net-otra:
    driver: bridge
    internal: true
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_ALIAS_TERCERO_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-alias-tercero.yml | cut -d" " -f1)" = b67475146b1eb68be451707b84e8824ca1c1c90855cca39bd01a406ad3e9e164
cat > tests/fixtures/extract-ir/extract-ir-url-otro-host.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_URL_OTRO_HOST_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: url_host
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://otro-host:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_URL_OTRO_HOST_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-url-otro-host.yml | cut -d" " -f1)" = a52f1bed3c813d8d9aed957109c3799ef818d4c19fa3355b8686278606abd540
cat > tests/fixtures/extract-ir/extract-ir-token-archivo-suelto.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_TOKEN_ARCHIVO_SUELTO_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: token_archivo_suelto
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente/token
        target: /run/secrets/extract-ir/token
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_TOKEN_ARCHIVO_SUELTO_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-token-archivo-suelto.yml | cut -d" " -f1)" = 0d8296187f6a01eb6e2cf59e1281ec300a7315cb557dfdfe9624e389eea4aed4
cat > tests/fixtures/extract-ir/extract-ir-red-interna-sin-bloque.yml <<'FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_RED_INTERNA_SIN_BLOQUE_YML'
# Fixture compartido con infra-contabo (se copia byte a byte y se compara su sha256).
# Caso: rechaza: red_interna_sin_bloque
services:
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
FIN_GUION_TESTS_FIXTURES_EXTRACT_IR_EXTRACT_IR_RED_INTERNA_SIN_BLOQUE_YML
test "$(sha256sum < tests/fixtures/extract-ir/extract-ir-red-interna-sin-bloque.yml | cut -d" " -f1)" = 8e3700327f6f1fac772ac1ea3b58323b40337bed015a0ef15ebe8d16dd32bc26
cat > tests/red-interna.bash <<'FIN_GUION_TESTS_RED_INTERNA_BASH'
# shellcheck shell=bash disable=SC2016,SC2034,SC2154
# Ayudantes de los tests de la etapa red_interna de isla-desplegar (plan rescate-extract-ir-red-interna-r3).
# Se cargan con `load red-interna` después de `load ayudante` (que define RAIZ; bats define status y output).
D="$RAIZ/roles/islas/files/isla-desplegar"
S="$RAIZ/tests/stubs"
FIX="$RAIZ/tests/fixtures/extract-ir"
TOKEN_VALOR=$(printf 'T%.0s' {1..40})
# Motivo esperado de cada fixture compartido (el dataset de Pest de hefesto-scaffold, copiado literal; ok = pasa).
declare -gA MOTIVO_FIXTURE=(
  [extract-ir-ok.yml]=ok
  [extract-ir-tercer-servicio.yml]=tercer_servicio
  [extract-ir-internal-false.yml]=red_no_interna
  [extract-ir-montaje-rw.yml]=token_montaje_rw
  [extract-ir-red-external.yml]=red_externa
  [extract-ir-network-mode.yml]=network_mode
  [extract-ir-alias-tercero.yml]=alias_tercero
  [extract-ir-url-otro-host.yml]=url_host
  [extract-ir-token-archivo-suelto.yml]=token_archivo_suelto
  [extract-ir-red-interna-sin-bloque.yml]=red_interna_sin_bloque
)
# Lo que `docker compose config --format json` hace con un compose fuente y que el candado ve (en local no se usa docker):
# nombre del proyecto, name <proyecto>_<red> en cada red no externa (una externa sin name toma su clave), redes de cada
# servicio como mapa, volúmenes cortos en forma larga, environment como mapa de textos y group_add como textos.
NORMALIZAR='.name = $slug
| .networks = ((.networks // {}) | with_entries(.key as $k | .value |= ((. // {})
    | if has("name") then . elif .external == true then . + {name: $k} else . + {name: ($slug + "_" + $k)} end)))
| .services = ((.services // {}) | map_values(
    (if (.networks | type) == "array" then .networks = (reduce .networks[] as $x ({}; . + {($x): null})) else . end)
    | (if (.volumes | type) == "array" then .volumes |= map(if type == "string" then (split(":") as $p
        | {type: "bind", source: $p[0], target: $p[1]}
          + (if (($p[2] // "") | split(",") | index("ro")) != null then {read_only: true} else {} end)) else . end)
      else . end)
    | (if (.environment | type) == "array" then .environment = (reduce (.environment[] | capture("^(?<k>[^=]+)(=(?<v>.*))?$")) as $e ({}; . + {($e.k): ($e.v // "")})) else . end)
    | (if (.environment | type) == "object" then .environment |= map_values(if . == null or type == "string" then . else tostring end) else . end)
    | (if (.group_add | type) == "array" then .group_add |= map(tostring) else . end)))'

llamadas() { grep -E "docker compose .* $1( |$)" "$STUB_LOG" || true; }
buzon() { cat "$ISLA_BUZON"/*.alerta 2>/dev/null | grep -v '^ISLA_FIRMA_SALTADA ' || true; }

# guarda_paridad <motivo>: en el CI (CI=true) la paridad es obligatoria: si falta un requisito, falla; fuera del CI
# salta (en local nunca se usa docker). Autocontenida: no depende de ningún ayudante de otro carril.
guarda_paridad() { [[ ${CI:-} == true ]] && { echo "paridad extract-ir: falta requisito en CI: $*" >&2; return 1; }; skip "$*"; }

# renderizar_fixture <archivo en FIX, o ruta con /> <slug>: el compose fuente como lo entregaría
# `docker compose config --format json` (con `name: ${ISLA_SLUG}` en el compose de la app) con ISLA_SECRETOS=$SECRETOS,
# ISLA_SLUG=<slug> y sin APP_REVISION.
renderizar_fixture() {
  local f=$1 slug=$2
  [[ $f == */* ]] || f="$FIX/$f"
  sed -e "s|\${ISLA_SECRETOS}|$SECRETOS|g" -e "s|\${ISLA_SLUG}|$slug|g" -e 's|\${APP_REVISION:-local}|local|g' -- "$f" |
    yq -o json '.' | jq --arg slug "$slug" "$NORMALIZAR"
}

# preparar_red: entorno limpio e idempotente (se puede llamar varias veces dentro de un test): docker simulado,
# estado previo v1, token real 0440 en una carpeta 0751 temporal, candado con el bloque declarado y config del fixture ok.
preparar_red() {
  # `toca` marca cualquier source que contenga extract-ir: con la carpeta temporal dentro de un worktree
  # «…-extract-ir-…» los casos ok darían token_otro_servicio. Falla explícito en vez de dar un rojo engañoso.
  if [[ $BATS_TEST_TMPDIR == *extract-ir* ]]; then echo "TMPDIR no puede contener extract-ir"; return 1; fi
  # Un caso pudo dejar la carpeta del token sin escritura del dueño (0551): sin esto, el rm -rf no puede borrarla.
  chmod -R u+rwX "$BATS_TEST_TMPDIR/secretos" 2>/dev/null || true
  rm -rf "$BATS_TEST_TMPDIR/stub" "$BATS_TEST_TMPDIR/estado" "$BATS_TEST_TMPDIR/buzon" "$BATS_TEST_TMPDIR/secretos" "$BATS_TEST_TMPDIR/conf"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export DOCKER_BIN="$S/isla-desplegar-docker" SLEEP_BIN=true
  export ISLA_ENV_FILE="$BATS_TEST_TMPDIR/app.env" ISLA_PROYECTO_DIR="$BATS_TEST_TMPDIR/repo"
  export ISLA_ESTADO_DIR="$BATS_TEST_TMPDIR/estado" ISLA_BUZON="$BATS_TEST_TMPDIR/buzon/calify"
  export ISLA_COMPOSE_ARCHIVOS="docker-compose.endurecido.yml" ISLA_READYZ_SERVICIOS="app"
  export ISLA_VENTANA=0 ISLA_INTERVALO=10
  # Mismo mecanismo de test de la rama (la ruta de desplegar.json es fija en producción): sin overrides nuevos.
  export ISLA_DESPLEGAR_MODO_TEST=1 ISLA_DESPLEGAR_CONF_TEST="$BATS_TEST_TMPDIR/conf/desplegar.json"
  ISLA_DESPLEGAR_DUENO_TEST=$(id -u)
  export ISLA_DESPLEGAR_DUENO_TEST ISLA_ESTADO_COMUN="$BATS_TEST_TMPDIR/hefesto-estado"
  export COSIGN_BIN="$S/isla-desplegar-cosign"
  SECRETOS="$BATS_TEST_TMPDIR/secretos/calify"
  mkdir -p "$STUB_DIR" "$ISLA_PROYECTO_DIR" "$ISLA_BUZON" "$ISLA_ESTADO_DIR" "$SECRETOS/extract-ir-cliente" "$BATS_TEST_TMPDIR/conf"
  : > "$STUB_LOG"
  : > "$ISLA_ENV_FILE"
  printf '%s' "$TOKEN_VALOR" > "$SECRETOS/extract-ir-cliente/token"
  chmod 0440 "$SECRETOS/extract-ir-cliente/token"
  chmod 0751 "$SECRETOS/extract-ir-cliente"
  printf 'v1\n' > "$ISLA_ESTADO_DIR/actual"
  candado_con
  config_de extract-ir-ok
}

# CONF_BASE: el desplegar.json que escribe el rol para una isla que aún construye su imagen (firma saltada con una
# excepción vigente, sin smoke): así la prueba no toca cosign y aísla la etapa red_interna.
CONF_BASE='{"version":1,"slug":"calify","repo":"buguenocesar92/calify-fit-api","canal":"estable","firma_saltar":{"hasta":"2099-12-31","motivo":"aun construye su imagen en la isla"},"smoke":null}'

# candado_con [sin]: escribe el desplegar.json de root (ISLA_DESPLEGAR_CONF_TEST, 0644: sin escritura de grupo ni de
# otros). Sin argumento, la isla declara red_interna más lo que agrega el rol: la carpeta de secretos y el dueño del token
# en el host (token_uid/token_gid; en producción el derivado de 10001:10010, aquí el usuario del test, que es quien puede
# crear el archivo sin root). Con «sin», el JSON no trae la clave red_interna.
candado_con() {
  jq -c --arg s "$SECRETOS" --arg modo "${1:-con}" --argjson u "$(id -u)" --argjson g "$(id -g)" \
    '. + (if $modo == "sin" then {} else {red_interna: {
    red: "rescate-ir", servicios: ["worker-rescate", "extract-ir"], destino: "extract-ir",
    url_variable: "RESCATE_EXTRACT_IR_URL",
    token: {consumidor: "extract-ir-cliente", archivo: "token", ruta_contenedor: "/run/secrets/extract-ir"},
    secretos: $s, token_uid: $u, token_gid: $g}} end)' <<<"$CONF_BASE" > "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
}

# conf_mod <filtro jq>: modifica el desplegar.json de root ya escrito, conservando 0644.
conf_mod() {
  jq -c "$1" "$ISLA_DESPLEGAR_CONF_TEST" > "$BATS_TEST_TMPDIR/conf/otro.json"
  mv "$BATS_TEST_TMPDIR/conf/otro.json" "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
}

# config_de <fixture sin .yml> [filtro jq]: el fixture renderizado (renderizar_fixture, slug calify) más el filtro, como
# lo entrega el stub de docker. En el filtro, $S es la carpeta de secretos del test.
config_de() {
  renderizar_fixture "$1.yml" calify | jq --arg S "$SECRETOS" "${2:-.}" > "$BATS_TEST_TMPDIR/config.json"
  export STUB_CONFIG="$BATS_TEST_TMPDIR/config.json"
}

# motivo_de <config.json>: corre isla-desplegar (docker simulado, candado declarado) con ese config; imprime el motivo
# de la etapa red_interna, «ok» si despliega u «otro: <salida>».
motivo_de() {
  local salida
  preparar_red
  export STUB_CONFIG=$1
  salida=$("$D" v2 2>&1 </dev/null) || true
  case $salida in
    "DESPLIEGUE_OK "*) echo ok ;;
    *"etapa=red_interna motivo="*) echo "${salida##*motivo=}" ;;
    *) echo "otro: $salida" ;;
  esac
}

afirmar_ok() {
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = "DESPLIEGUE_OK etiqueta=v2 anterior=v1" ]
  [ -n "$(llamadas pull)" ]
  [ -n "$(llamadas up)" ]
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v2 ]
}

# afirmar_fallo <motivo>: falla cerrado en la etapa red_interna, sin pull ni up, con aviso y sin tocar el estado.
afirmar_fallo() {
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v2 etapa=red_interna motivo=$1" ] || { echo "$output"; false; }
  [ -z "$(llamadas pull)" ]
  [ -z "$(llamadas up)" ]
  # Nada de la firma corrió antes: ni `docker pull`/`docker tag` (isla-desplegar:284 y :302), ni la alerta o la bitácora
  # FIRMA_SALTADA (:277-278). Con `if … return 1` y no con `! grep`: en bats un `!` en medio de una función no falla.
  if grep -qE ' docker (pull|tag) ' "$STUB_LOG"; then echo "la firma corrió antes del candado"; return 1; fi
  if cat "$ISLA_BUZON"/*.alerta 2>/dev/null | grep -q FIRMA_SALTADA; then echo "alerta FIRMA_SALTADA"; return 1; fi
  if grep -qs FIRMA_SALTADA "$ISLA_ESTADO_DIR/registro.log"; then echo "bitácora FIRMA_SALTADA"; return 1; fi
  [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=red_interna" ]
  [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v1 ]
  [[ "$output" != *"$TOKEN_VALOR"* ]]
}
FIN_GUION_TESTS_RED_INTERNA_BASH
cat > tests/isla-red-interna-abc.bats <<'FIN_GUION_TESTS_ISLA_RED_INTERNA_ABC_BATS'
#!/usr/bin/env bats
# Etapa red_interna de isla-desplegar (plan rescate-extract-ir-red-interna-r3, tarea 3): los 10 fixtures compartidos con
# hefesto-scaffold (byte a byte), cada uno con su motivo del contrato, la compuerta según la isla declare o no
# red_interna, la forma del bloque en desplegar.json y la paridad con docker compose config real (solo en el CI).
bats_require_minimum_version 1.5.0
load ayudante
load red-interna

setup() { preparar_red; }

SHA256=(
  "extract-ir-ok.yml b51a24cf5dbe2b1e5ad210e269c7c2517ce74fc567b7ee1ba2b37ec57f9c7c1e"
  "extract-ir-tercer-servicio.yml 77d479f5ba601f2efc05ba37778f397f1466338e394a539345c1da53af2bf590"
  "extract-ir-internal-false.yml 56abb6218619740ef9c47225c1157c57c1c501b66707641d45f8155e92e1b05b"
  "extract-ir-montaje-rw.yml faf0ec4ca4b48e74bda272eced856a057f754d5620928b96b986817acb46e121"
  "extract-ir-red-external.yml 35fef23049b51e7bbc1714fb6dde3d6334fdf36e0356519801a3a06261e1870a"
  "extract-ir-network-mode.yml a6d1efa5eaf27afe62fb1b9bc2e19da8b2c77a912b0fa0285201f3a5430fe28a"
  "extract-ir-alias-tercero.yml b67475146b1eb68be451707b84e8824ca1c1c90855cca39bd01a406ad3e9e164"
  "extract-ir-url-otro-host.yml a52f1bed3c813d8d9aed957109c3799ef818d4c19fa3355b8686278606abd540"
  "extract-ir-token-archivo-suelto.yml 0d8296187f6a01eb6e2cf59e1281ec300a7315cb557dfdfe9624e389eea4aed4" # gitleaks:allow (sha256 del fixture, no es secreto)
  "extract-ir-red-interna-sin-bloque.yml 8e3700327f6f1fac772ac1ea3b58323b40337bed015a0ef15ebe8d16dd32bc26"
)

@test "fixtures: los 10 compartidos con hefesto-scaffold son byte a byte los suyos (sha256) y no hay otros" {
  local par
  for par in "${SHA256[@]}"; do
    [ "$(sha256sum "$FIX/${par%% *}" | cut -d' ' -f1)" = "${par#* }" ] || { echo "cambió ${par%% *}"; false; }
  done
  [ "$(find "$FIX" -type f | wc -l)" -eq 10 ]
  [ "${#MOTIVO_FIXTURE[@]}" -eq 10 ]
}

@test "red_interna ok: el fixture ok renderizado pasa el candado, despliega y pide config una sola vez antes del pull" {
  run "$D" v2
  afirmar_ok
  [ "$(llamadas config | wc -l)" -eq 1 ]
  [ "$(grep -n ' config --format json$' "$STUB_LOG" | cut -d: -f1)" -lt "$(grep -n ' pull ' "$STUB_LOG" | cut -d: -f1)" ]
}

@test "red_interna: cada fixture compartido cae en el motivo del contrato (sin pull ni up, con aviso y sin tocar el estado)" {
  local f m
  for f in "${!MOTIVO_FIXTURE[@]}"; do
    m=${MOTIVO_FIXTURE[$f]}
    [ "$m" != ok ] || continue
    echo "fixture $f motivo $m"
    preparar_red
    config_de "${f%.yml}"
    run "$D" v2
    afirmar_fallo "$m"
  done
}

@test "red_interna: el compose fuente sin renderizar (sin name en la red) falla red_externa, como en el contrato" {
  yq -o json '.' "$FIX/extract-ir-ok.yml" > "$BATS_TEST_TMPDIR/fuente.json"
  export STUB_CONFIG="$BATS_TEST_TMPDIR/fuente.json"
  run "$D" v2
  afirmar_fallo red_externa
}

@test "compuerta sin red_interna: sin nada del rescate despliega como siempre (sin_bloque)" {
  candado_con sin
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2", networks: {"net-api": null}}'
  run "$D" v2
  afirmar_ok
}

@test "compuerta sin red_interna: un bloque completo, a medias o el interruptor fallan nombrando el motivo" {
  local par m filtro
  for par in \
    'isla_sin_red_interna|.' \
    'bloque_incompleto|del(.services["worker-rescate"])' \
    'bloque_incompleto|del(.services["extract-ir"], .services["worker-rescate"]) | .services.app = {image: "x"}' \
    'bloque_incompleto|del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"]) | .services.app = {image: "x", group_add: ["10010"]}' \
    'bloque_incompleto|del(.services["extract-ir"], .networks["rescate-ir"]) | .services["worker-rescate"].environment.RESCATE_EXTRACT_IR_RED_INTERNA = "True"' \
    'bloque_incompleto|del(.services["extract-ir"], .networks["rescate-ir"]) | .services["worker-rescate"].environment.RESCATE_EXTRACT_IR_RED_INTERNA = "1"'; do
    m=${par%%|*}
    filtro=${par#*|}
    echo "motivo $m filtro $filtro"
    preparar_red
    candado_con sin
    config_de extract-ir-ok "$filtro"
    run "$D" v2
    afirmar_fallo "$m"
  done
  preparar_red
  candado_con sin
  config_de extract-ir-red-interna-sin-bloque
  run "$D" v2
  afirmar_fallo red_interna_sin_bloque
}

@test "compuerta con red_interna: un compose sin nada del rescate falla (sin_bloque)" {
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2"}'
  run "$D" v2
  afirmar_fallo sin_bloque
}

@test "red_interna con la firma exigida: el candado falla antes de la firma (ni cosign, ni docker pull, ni docker tag)" {
  conf_mod '.firma_saltar = false'
  # La imagen de app es la que exige la firma (calify-app:v2): así no sale @imagen y se ve solo la etapa red_interna.
  config_de extract-ir-url-otro-host '.services.app = {image: "calify-app:v2"}'
  run "$D" v2
  afirmar_fallo url_host
  [ "$(grep -c '^cosign ' "$STUB_LOG")" -eq 0 ]
  [ -z "$(grep -E ' docker (pull|tag|image) ' "$STUB_LOG")" ]
  [ -z "$(grep -s FIRMA_ "$ISLA_ESTADO_DIR/registro.log")" ]
}

@test "red_interna: una red_interna con mala forma o con valores distintos del contrato falla cerrado por conf_mal (etapa=configuracion)" {
  local mod
  for mod in '.red_interna = "x"' '.red_interna = []' '.red_interna = null' 'del(.red_interna.secretos)' '.red_interna.secretos = 5' \
    '.red_interna.secretos = "/var/lib/islas-secretos/otra"' \
    '.red_interna.secretos = "relativa/x"' '.red_interna.secretos = "/var/../etc"' \
    '.red_interna.servicios = ["worker-rescate"]' '.red_interna.servicios = ["app", "extract-ir"]' \
    '.red_interna.destino = "otro"' '.red_interna.red = "otra-red"' '.red_interna.url_variable = "OTRA_URL"' \
    'del(.red_interna.token)' '.red_interna.token.ruta_contenedor = "/run/otra"' '.red_interna.token.consumidor = "otro"' \
    '.red_interna.otra = 1' 'del(.red_interna.token_uid)' '.red_interna.token_uid = "1000"' '.red_interna.token_gid = -1'; do
    echo "mod $mod"
    preparar_red
    conf_mod "$mod"
    run "$D" v2
    [ "$status" -eq 1 ]
    # conf_mal escribe «error: …» por stderr (run lo junta con stdout): se comprueba la línea de salida y que no hay motivo.
    [[ "$output" == *"DESPLIEGUE_FALLIDO etiqueta=v2 etapa=configuracion"* && "$output" != *motivo=* ]]
    [ -z "$(llamadas pull)" ]
    [ -z "$(llamadas up)" ]
    [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=configuracion" ]
  done
}

@test "red_interna: el bloque solo se lee del desplegar.json de root de siempre; el carril no agrega overrides ni rutas nuevas" {
  # Ninguna variable de entorno nueva: el conjunto con valor por omisión es exactamente el de la rama (sacado con este
  # mismo grep sobre 637d5b2; los ISLA_DESPLEGAR_*_TEST se rechazan bajo /usr/local).
  [ "$(grep -oE '\$\{[A-Z][A-Z0-9_]*:-' "$D" | sed -E 's/^\$\{//; s/:-$//' | LC_ALL=C sort -u | paste -sd' ' -)" = \
    'COSIGN_BIN DOCKER_BIN ISLA_BUZON ISLA_COMPOSE_ARCHIVOS ISLA_DESPLEGAR_CONF_TEST ISLA_DESPLEGAR_DUENO_TEST ISLA_DESPLEGAR_HOY_TEST ISLA_DESPLEGAR_MODO_TEST ISLA_ENV_FILE ISLA_ESPERA_UP ISLA_ESTADO_COMUN ISLA_ESTADO_DIR ISLA_INTERVALO ISLA_PROYECTO_DIR ISLA_READYZ_SERVICIOS ISLA_READYZ_URL ISLA_SMOKE_ESPERA ISLA_VENTANA SLEEP_BIN' ]
  # Y el conjunto COMPLETO de variables en mayúsculas que el script nombra ($X o ${X}, con o sin valor por omisión),
  # fuera del programa jq de CANDADO_JQ: el de 637d5b2 (mismo grep) más RED y CANDADO_JQ. Una lectura nueva tipo
  # $ISLA_RED_CONF o ${ISLA_X} sin valor por omisión lo rompe. Las variables nuevas del carril van en minúsculas
  # (redsalida, redmotivo, p, esperado), salvo RED y CANDADO_JQ.
  [ "$(sed "/^readonly CANDADO_JQ='$/,/^'$/d" "$D" | grep -oE '\$\{?[A-Z][A-Z0-9_]*' | sed -E 's/^\$\{?//' \
    | LC_ALL=C sort -u | paste -sd' ' -)" = \
    'ARCHIVOS ARGS BASH_SOURCE BUZON CANAL CANDADO_JQ CONF CONF_DUENO COSIGN COSIGN_BIN DOCKER DOCKER_BIN DORMIR EMISOR ENV_FILE ESPERA ESTADO ESTADO_COMUN FIRMA_HASTA FIRMA_SALTAR HOME HOY INTERVALO ISLA_BUZON ISLA_COMPOSE_ARCHIVOS ISLA_DESPLEGAR_CONF_TEST ISLA_DESPLEGAR_DUENO_TEST ISLA_DESPLEGAR_HOY_TEST ISLA_DESPLEGAR_MODO_TEST ISLA_ENV_FILE ISLA_ESPERA_UP ISLA_ESTADO_COMUN ISLA_ESTADO_DIR ISLA_INTERVALO ISLA_PROYECTO_DIR ISLA_READYZ_SERVICIOS ISLA_READYZ_URL ISLA_SMOKE_ESPERA ISLA_VENTANA PROYECTO RED REPO SERVICIOS SLEEP_BIN SLUG SMOKE_CMD SMOKE_COMPOSE SMOKE_ESPERA SMOKE_SERVICIO URL VENTANA' ]
  # RED y CANDADO_JQ se asignan siempre en el nivel superior, sin condición: nunca heredan un valor del entorno.
  grep -qE '^RED=\$\(jq' "$D"
  grep -qxF "readonly CANDADO_JQ='" "$D"
  [ "$(grep -cE '^(readonly |export |declare [-a-zA-Z]+ )?(RED|CANDADO_JQ)=|^[[:space:]]+(RED|CANDADO_JQ)=' "$D")" -eq 2 ]
  grep -qF 'CONF="/var/lib/islas-preparado/${usuario#isla-}/desplegar.json"' "$D"
  # Un desplegar.json que la isla pudo escribir (modo 0666) se rechaza como siempre, también con red_interna.
  chmod 0666 "$ISLA_DESPLEGAR_CONF_TEST"
  run "$D" v2
  [ "$status" -eq 1 ]
  [[ "$output" == *"DESPLIEGUE_FALLIDO etiqueta=v2 etapa=configuracion"* ]]
  [ -z "$(llamadas pull)" ]
}

@test "paridad (solo CI): el motivo sobre renderizar_fixture es el de docker compose config real, fixture por fixture" {
  # Solo en el CI: en local no se toca Docker aunque el equipo lo tenga (regla del 2026-12-01; ver `## Docker permitido`).
  [[ ${CI:-} == true ]] || guarda_paridad "solo CI (paridad extract-ir)"
  { command -v docker && docker compose version; } >/dev/null 2>&1 || guarda_paridad "sin docker compose (paridad extract-ir)"
  local f b d real local_
  for f in "$FIX"/extract-ir-*.yml; do
    b=$(basename "$f")
    # Como en producción: sin -p, carpeta del proyecto llamada repo y el name lo pone el compose de la app.
    d="$BATS_TEST_TMPDIR/paridad/${b%.yml}/repo"
    mkdir -p "$d"
    cp -- "$f" "$d/compose.yml"
    # Los fixtures no dan imagen a worker-rescate (en hefesto-scaffold la trae el compose de la app): se la da un
    # override que no toca nada de lo que mira el candado.
    printf 'name: ${ISLA_SLUG:?}\nservices:\n  worker-rescate:\n    image: calify-app:local\n' > "$d/imagen.yml"
    preparar_red
    env -u APP_REVISION ISLA_SECRETOS="$SECRETOS" ISLA_SLUG=calify docker compose --project-directory "$d" \
      -f "$d/compose.yml" -f "$d/imagen.yml" config --format json > "$d/real.json"
    renderizar_fixture "$b" calify > "$d/local.json"
    real=$(motivo_de "$d/real.json")
    local_=$(motivo_de "$d/local.json")
    echo "$b: real=$real local=$local_ esperado=${MOTIVO_FIXTURE[$b]}"
    [ "$real" = "$local_" ]
    [ "$real" = "${MOTIVO_FIXTURE[$b]}" ]
  done
}
FIN_GUION_TESTS_ISLA_RED_INTERNA_ABC_BATS
printf '\n' >> tests/islas-red-interna-infra.bats
cat >> tests/islas-red-interna-infra.bats <<'FIN_GUION_TESTS_ISLAS_RED_INTERNA_INFRA_BATS_X'
@test "rol ↔ script: el desplegar.json que renderiza el rol con red_interna lo acepta isla-desplegar (sale red_interna, no configuracion)" {
  load red-interna
  conf "$CALIFY" -e '{"islas_firma_saltar": {"calify": {"hasta": "2099-12-31", "motivo": "aun construye su imagen en la isla"}}}'
  preparar_red
  cp -- "$BATS_TEST_TMPDIR/d.json" "$ISLA_DESPLEGAR_CONF_TEST"
  chmod 0644 "$ISLA_DESPLEGAR_CONF_TEST"
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2"}'
  run "$D" v2
  [ "$status" -eq 1 ]
  [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v2 etapa=red_interna motivo=sin_bloque" ] || { echo "$output"; false; }
}
FIN_GUION_TESTS_ISLAS_RED_INTERNA_INFRA_BATS_X
python3 - <<'FIN_GUION_LINT'
p = '.ansible-lint'
t = open(p, encoding='utf-8').read()
a = '  - docs/plantillas/isla/\n'
assert t.count(a) == 1 and 'extract-ir' not in t, p
open(p, 'w', encoding='utf-8').write(t.replace(a, a + '  - tests/fixtures/extract-ir/\n'))
p = '.yamllint'
t = open(p, encoding='utf-8').read()
a = '  .superpowers/\n'
assert t.count(a) == 1 and 'extract-ir' not in t, p
open(p, 'w', encoding='utf-8').write(t.replace(a, a + '  tests/fixtures/extract-ir/\n'))
FIN_GUION_LINT
grep -qx '  - tests/fixtures/extract-ir/' .ansible-lint
grep -qx '  tests/fixtures/extract-ir/' .yamllint
```

```guion tarea=3 fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 3 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-abc.bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats'
```

```guion tarea=3 fase=codigo rutas=roles/islas/files/isla-desplegar
Implementa en `roles/islas/files/isla-desplegar` los puntos 1-4 de «Implementación en `isla-desplegar`» de la Tarea 3 del
plan (los números de línea son los de esta rama, antes de tu cambio): (1) leer `red_interna` de `$conf` tras validar
`$SLUG` (línea 228) con la línea que empieza por `RED=$(jq` y, SIEMPRE, el `jq -e` de forma con
`conf_mal "red_interna sin la forma esperada"`, con la `<forma>` exacta que da el plan; (2) en `secretos_faltan` (180-195),
antes de `cfg=""`, `redsalida=$(jq -r --argjson red "$RED" --arg slug "$SLUG" "$CANDADO_JQ" <<<"${cfg:-null}") || return 1`
y la compuerta (`RED == null`: imprimir `@red $redsalida` salvo `sin_bloque`; si no, imprimir `@red $redsalida` si no está
vacío), sin pedir `config` otra vez; (3) en el bloque principal, las dos líneas `redmotivo=…`/`faltan=…` justo después de
la 262 y antes del `if` de la 263, y el `if [[ -n $redmotivo ]]; then avisar ISLA_DESPLIEGUE_FALLIDO red_interna; echo
"DESPLIEGUE_FALLIDO etiqueta=$etiqueta etapa=red_interna motivo=$redmotivo"; exit 1; fi` después de la 271 y antes del
paso 0b de firma (273), con el estilo de la 252; (4) el comentario de cabecera (etapa 0c, tras 0).
`CANDADO_JQ`: variable de solo lectura en el nivel superior y sin condición, con esta forma literal: la línea
`# shellcheck disable=SC2016  # programa jq, no expansión de shell`, luego la línea `readonly CANDADO_JQ='` sola, luego el
bloque `CANDADO_JQ` del plan (el que sigue a «`CANDADO_JQ` (de referencia: …») COPIADO TAL CUAL, línea por línea y sin
reindentar, y una línea que es solo `'`. El script comprueba después que el bloque está literal. No agregues variables de
entorno, overrides ni rutas nuevas; no imprimas `$cfg`, `$RED` ni el token. El chequeo f (`token_archivo_invalido`) es
de la Tarea 4: no lo hagas ahora. Los tests ya están escritos (`tests/isla-red-interna-abc.bats`, `tests/red-interna.bash`,
`tests/islas-red-interna-infra.bats`): no los toques.
```

```guion tarea=3 fase=shell
python3 -c 'import sys; t = open(sys.argv[1], encoding="utf-8").read(); sys.exit(0 if "\nreadonly CANDADO_JQ=\x27\n" + sys.stdin.read() + "\x27\n" in t else "CANDADO_JQ no está literal en isla-desplegar")' roles/islas/files/isla-desplegar <<'FIN_GUION_CANDADO_JQ'
# Entrada: `docker compose config --format json` (o null). $red: bloque red_interna de desplegar.json, o null.
# Salida: el motivo, o nada si cumple. Reglas 1-15 y orden: contrato de hefesto-scaffold (af8fae12, modo renderizado con
# proyecto = .name). Solo de infra: isla_sin_red_interna, ancestros en token_otro_servicio y origen == $red.secretos.
def env_mapa: (.environment // {}) | if type == "array"
  then reduce (.[] | tostring | capture("^(?<k>[^=]+)(=(?<v>.*))?$")) as $e ({}; . + {($e.k): ($e.v // "")})
  else map_values(if . == null then "" elif type == "string" then . else tostring end) end;
def redes: (.networks // []) | if type == "object" then keys else . end;
def grupos: [(.group_add // [])[] | tostring];
def vols: [(.volumes // [])[] | if type == "string" then (split(":") as $p | {type: "bind", source: $p[0], target: $p[1],
  read_only: ((($p[2] // "") | split(",") | index("ro")) != null)}) else . end];
def toca: ((.target // "") | startswith("/run/secrets/extract-ir")) or ((.source // "") | contains("extract-ir"));
def nombra_enlace: if type == "object" then (keys + [.[] | select(. != null) | tostring]) | index("extract-ir") != null
  else any(.[]; tostring | split(":") | index("extract-ir") != null) end;
def host_extra: (.extra_hosts // []) | if type == "object" then keys[] else .[] | tostring | capture("^(?<h>[^:=]+)").h end;
"rescate-ir" as $RED | "extract-ir" as $SRV | "worker-rescate" as $CLI | "10010" as $GR
| "http://extract-ir:8000/importer/v1/extract-ir" as $URL | "/run/secrets/extract-ir" as $CARPETA
| "/run/secrets/extract-ir/token" as $TF | {"extract-ir": "10001:10001", "worker-rescate": "82:82"} as $USU
| ["RESCATE_EXTRACT_IR_URL", "RESCATE_EXTRACT_IR_TOKEN_FILE", "RESCATE_EXTRACT_IR_RED_INTERNA"] as $VARS
| (.services // {}) as $s | (.networks // {}) as $n | (.name // "") as $nombre | $slug as $proy
| if ($n | has($RED) | not) or ($s | has($SRV) | not) or ($s | has($CLI) | not) then
    if [$s[] | env_mapa | .RESCATE_EXTRACT_IR_RED_INTERNA // empty | select(. == "true")] | length > 0
    then "red_interna_sin_bloque"
    elif ($n | has($RED)) or ($s | has($SRV)) or ($s | has($CLI))
      or ([$s[] | env_mapa | keys[] | select(startswith("RESCATE_EXTRACT_IR_"))] | length > 0)
      or ([$s[] | grupos | select(index($GR) != null)] | length > 0)
    then "bloque_incompleto" else "sin_bloque" end
  elif $red == null then "isla_sin_red_interna"
  else
    ($red.secretos + "/extract-ir-cliente") as $ORIGEN | ($ORIGEN + "/token") as $ARCH
    | ($s[$CLI] | env_mapa) as $ce | ($s[$SRV] | env_mapa) as $se
    | ($s | to_entries | map(select(.key != $SRV and .key != $CLI)) | map(.value)) as $otros
    | def origen_valido: (.source // "") as $o | ($o | startswith("/")) and ($o | endswith("/extract-ir-cliente"))
        and ([("//", "/./", "/../")] | map(. as $x | $o | contains($x)) | any | not) and $o == $ORIGEN;
      def exacto: .type == "bind" and origen_valido and .target == $CARPETA;
      # Ruta de host que llega al token: el archivo, un ancestro (hasta /) o una ruta sin normalizar.
      def ruta_mala: (rtrimstr("/") as $q | ($ARCH == $q or ($ARCH | startswith($q + "/"))))
        or contains("//") or contains("/./") or contains("/../") or endswith("/.") or endswith("/..");
      # Secrets/configs de nivel superior con `file` que llega al token o con `environment` que contiene extract-ir, y
      # volúmenes con `driver_opts.device` que llegan al token: un servicio los referencia por nombre, sin que el nombre
      # diga extract-ir.
      ([(.secrets // {}), (.configs // {}) | to_entries[]
        | select((.value.file | type == "string" and ruta_mala)
            or ((.value.environment // "") | tostring | contains("extract-ir"))) | .key])
        as $sc_malos
      | ([(.volumes // {}) | to_entries[] | select(.value.driver_opts.device | type == "string" and ruta_mala) | .key])
        as $vol_malos
      | first(
      ( [(([$s[$CLI], $s[$SRV] | has("network_mode")] | any)
          or ([$otros[] | select(has("network_mode") and (.network_mode | tostring) != "none")] | length > 0)),
          "network_mode"],
        [((($n[$RED].external // false) != false) or ($n[$RED].name != ($proy + "_" + $RED)) or (($s[$SRV] | redes) != [$RED])
          or ((($s[$SRV].ports // []) | length) > 0)), "red_externa"],
        [($n[$RED].internal != true), "red_no_interna"],
        [(([$s | to_entries[] | select(.value | redes | index($RED) != null) | .key] | sort) != [$SRV, $CLI]), "tercer_servicio"],
        [(([$s | to_entries[] | select(.key != $SRV) | .value
             | (.hostname, .container_name, host_extra,
                ((.networks // {}) | if type == "object" then (.[] | (. // {}) | .aliases // [] | .[]) else empty end))
             | select(. == $SRV)] | length > 0)
          or ([$otros[] | (.links // []), (.external_links // []) | select(nombra_enlace)] | length > 0)), "alias_tercero"],
        [(([$s | to_entries[] | select(.key != $CLI) | .value | env_mapa | keys[] | select(startswith("RESCATE_EXTRACT_IR_"))] | length > 0)
          or ([$otros[] | select((vols | map(select(toca)) | length > 0) or (((.secrets // []) + (.configs // [])) | tojson | contains("extract-ir")))] | length > 0)
          or ([$otros[] | vols[] | select(.type == "bind") | .source // "" | rtrimstr("/") as $q
               | select($ARCH == $q or ($ARCH | startswith($q + "/")))] | length > 0)
          or ([$otros[] | vols[] | select(.type == "bind") | .source // ""
               | select(contains("//") or contains("/./") or contains("/../") or endswith("/.") or endswith("/.."))]
              | length > 0)
          or ([$s[] | select((.volumes_from // []) | length > 0)] | length > 0)
          or ([$s[] | (.pid, .ipc) | select(. != null) | tostring
               | select(. == "host" or startswith("service:") or startswith("container:"))] | length > 0)
          or ([$otros[] | ((.secrets // [])[], (.configs // [])[]) | (if type == "object" then .source else . end) | tostring
               | select(. as $x | any($sc_malos[]; . == $x))] | length > 0)
          or ([$otros[] | vols[] | select(.type == "volume") | (.source // "") | tostring
               | select(. as $x | any($vol_malos[]; . == $x))] | length > 0)), "token_otro_servicio"],
        [(([$CLI, $SRV] | map(. as $k | $s[$k] | select((.user // "" | tostring) != $USU[$k] or grupos != [$GR])) | length > 0)
          or ([$otros[] | grupos | select(index($GR) != null)] | length > 0)
          or ([$otros[] | (.user // "" | tostring | split(":")) as $u
               | select($u[0] == "10001" or ($u[1] // "") == "10010")] | length > 0)), "grupo_token"],
        [([$VARS[] as $v | select($ce | has($v) | not)] | length > 0), "variables_incompletas"],
        [($ce.RESCATE_EXTRACT_IR_URL != $URL), "url_host"],
        [($ce.RESCATE_EXTRACT_IR_RED_INTERNA != "true"), "variables_incompletas"],
        [(($ce.RESCATE_EXTRACT_IR_TOKEN_FILE != $TF)
          or (($s[$CLI] | vols | map(select(exacto)) | length) != 1)
          or (($s[$CLI] | vols | map(select(toca)) | length) != 1)
          or ((($s[$CLI].secrets // []) + ($s[$CLI].configs // [])) | tojson | contains("extract-ir"))
          or ([(($s[$CLI].secrets // [])[], ($s[$CLI].configs // [])[]) | (if type == "object" then .source else . end)
               | tostring | select(. as $x | any($sc_malos[]; . == $x))] | length > 0)
          or ($se.HEFESTO_IMPORTER_TOKEN_FILE != $TF)
          or (($s[$SRV] | vols) as $v | ($v | length) != 1 or ($v[0] | exacto | not))), "token_archivo_suelto"],
        [([$s[$CLI], $s[$SRV] | vols[] | select(exacto) | select(.read_only != true)] | length > 0), "token_montaje_rw"],
        [($s[$SRV] | (
            ((.image // "" | tostring) | startswith($proy + "-extract-ir:")) and
            ((.user // "" | tostring) | test("^[1-9][0-9]*:[1-9][0-9]*$")) and
            .read_only == true and .cap_drop == ["ALL"] and
            ((.security_opt // []) | index("no-new-privileges:true") != null) and
            .restart == "unless-stopped" and has("cpus") and has("mem_limit") and has("pids_limit") and
            (.healthcheck.test != null) and
            ([("secrets", "env_file", "privileged", "cap_add", "pid", "ipc", "userns_mode", "devices", "extra_hosts") as $c
              | select(has($c))] | length == 0) and
            ([(.tmpfs // []) | if type == "string" then . else .[] end | tostring
              | (split(":")[0]) as $ruta | ((split(":")[1] // "") | split(",")) as $op
              | select(($ruta == "/tmp" or ($ruta | startswith("/run/"))) and ($op | index("noexec") != null)
                  and ($op | index("nosuid") != null) and ($op | index("nodev") != null) | not)] | length == 0) and
            ([$se | keys[] | select(startswith("HEFESTO_IMPORTER_LLM") or startswith("ANTHROPIC_")
               or (startswith("HEFESTO_IMPORTER_TOKEN") and . != "HEFESTO_IMPORTER_TOKEN_FILE"))] | length == 0)
          ) | not), "extract_ir_sin_endurecer"],
        [($nombre != $slug), "nombre_proyecto"]
      ) | select(.[0]) | .[1]) // empty
  end
FIN_GUION_CANDADO_JQ
grep -qxF '# shellcheck disable=SC2016  # programa jq, no expansión de shell' roles/islas/files/isla-desplegar
```

```guion tarea=3 fase=shell
# no reanudable: si `git log -1` ya muestra «Agrega el candado red_interna a isla-desplegar con el contrato de hefesto-scaffold y sus fixtures», el commit está hecho: reanudar con --desde el bloque siguiente
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 3 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-abc.bats tests/islas-red-interna-infra.bats tests/isla-desplegar.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/isla-red-interna-abc.bats tests/red-interna.bash'
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 3 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'
test -z "$(git -c core.fsmonitor=false status --short -- . ':!.superpowers' ':!tests/fixtures/extract-ir' ':!tests/red-interna.bash' ':!tests/isla-red-interna-abc.bats' ':!tests/islas-red-interna-infra.bats' ':!roles/islas/files/isla-desplegar' ':!.yamllint' ':!.ansible-lint')"
git -c core.fsmonitor=false add -- tests/fixtures/extract-ir tests/red-interna.bash tests/isla-red-interna-abc.bats
git -c core.fsmonitor=false commit --only -m "Agrega el candado red_interna a isla-desplegar con el contrato de hefesto-scaffold y sus fixtures" -- tests/fixtures/extract-ir tests/red-interna.bash tests/isla-red-interna-abc.bats tests/islas-red-interna-infra.bats roles/islas/files/isla-desplegar .yamllint .ansible-lint
```

```guion tarea=4 fase=shell
cat > tests/isla-red-interna-def.bats <<'FIN_GUION_TESTS_ISLA_RED_INTERNA_DEF_BATS'
#!/usr/bin/env bats
# Etapa red_interna de isla-desplegar (plan rescate-extract-ir-red-interna-r3, tarea 4): las variaciones del contrato de
# hefesto-scaffold como mutaciones jq del ok renderizado, los añadidos de infra (ancestros, origen de la isla) y el
# archivo del token en el host: 0440 exacto con el dueño:grupo de desplegar.json.
bats_require_minimum_version 1.5.0
load ayudante
load red-interna

setup() { preparar_red; }

# variaciones: <motivo esperado u ok>|<filtro jq sobre el ok renderizado>. Contrato af8fae12 + añadidos de infra al final.
variaciones() {
  cat <<'CASOS'
red_no_interna|.networks["rescate-ir"] |= del(.internal)
network_mode|.services["worker-rescate"].network_mode = "host"
red_externa|.services["extract-ir"].ports = [{target: 8000, published: "8000", protocol: "tcp", mode: "ingress"}]
red_externa|.services["extract-ir"].networks["net-egress"] = null
alias_tercero|.services.otro = {image: "x", hostname: "extract-ir", networks: {"net-x": null}}
alias_tercero|.services["worker-rescate"].extra_hosts = ["extract-ir:10.0.0.9"]
alias_tercero|.services["worker-rescate"].extra_hosts = ["extract-ir=10.0.0.9"]
alias_tercero|.services["worker-rescate"].extra_hosts = {"extract-ir": "10.0.0.9"}
alias_tercero|.services.otro = {image: "x", container_name: "extract-ir"}
tercer_servicio|.services.worker = {image: "x", networks: {"net-workers": null, "rescate-ir": null}}
token_otro_servicio|.services.worker = {image: "x", networks: {"net-workers": null}, environment: {RESCATE_EXTRACT_IR_URL: "http://extract-ir:8000/importer/v1/extract-ir"}}
token_otro_servicio|.services.worker = {image: "x", networks: {"net-workers": null}, volumes: [{type: "bind", source: ($S + "/extract-ir-cliente"), target: "/run/secrets/extract-ir", read_only: true}]}
token_otro_servicio|.services.api = {image: "x", networks: {"net-api-core": null}, secrets: [{source: "extract_ir", target: "extract-ir/token"}]}
token_otro_servicio|.services.api = {image: "x", networks: {"net-api-core": null}, configs: [{source: "extract_ir", target: "/extract-ir/token"}]}
token_otro_servicio|.services["extract-ir"].environment.RESCATE_EXTRACT_IR_URL = "http://extract-ir:8000/importer/v1/extract-ir"
grupo_token|.services.worker = {image: "x", networks: {"net-workers": null}, group_add: ["10010"]}
grupo_token|.services["extract-ir"].group_add = []
grupo_token|.services["extract-ir"].group_add = ["10010", "0"]
grupo_token|.services["extract-ir"].user = "0:0"
grupo_token|.services["worker-rescate"].user = "1000:1000"
ok|.services["worker-rescate"].group_add = [10010]
variables_incompletas|.services["worker-rescate"].environment |= del(.RESCATE_EXTRACT_IR_RED_INTERNA)
variables_incompletas|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_RED_INTERNA = "false"
variables_incompletas|.services["worker-rescate"].environment = {RESCATE_EXTRACT_IR_URL: "http://extract-ir:8000/importer/v1/extract-ir", RESCATE_EXTRACT_IR_TOKEN_ARCHIVO: "/run/secrets/extract-ir/token", RESCATE_EXTRACT_IR_RED_INTERNA: "true"}
url_host|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_URL = "https://extract-ir:8000/importer/v1/extract-ir"
url_host|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_URL = "http://extract-ir:8000/otra"
token_archivo_suelto|.services["worker-rescate"].environment.RESCATE_EXTRACT_IR_TOKEN_FILE = "/run/secrets/token"
token_archivo_suelto|.services["worker-rescate"].secrets = [{source: "extract_ir_token", target: "extract-ir-token"}]
token_archivo_suelto|.services["worker-rescate"].configs = [{source: "extract_ir_token", target: "/extract-ir-token"}]
token_archivo_suelto|.secrets = ((.secrets // {}) + {foo: {file: ($S + "/extract-ir-cliente/token")}}) | .services["worker-rescate"].secrets = [{source: "foo", target: "/run/secrets/foo"}]
ok|.services["worker-rescate"].volumes = [($S + "/extract-ir-cliente:/run/secrets/extract-ir:ro")]
token_montaje_rw|.services["worker-rescate"].volumes = [($S + "/extract-ir-cliente:/run/secrets/extract-ir:rw")]
ok|.services["worker-rescate"].environment |= (to_entries | map(.key + "=" + .value))
token_archivo_suelto|.services["extract-ir"].environment = {PYTHONDONTWRITEBYTECODE: "1"}
token_archivo_suelto|.services["extract-ir"].volumes += ["/srv/x:/datos:ro"]
token_montaje_rw|.services["extract-ir"].volumes[0].read_only = false
extract_ir_sin_endurecer|.services["extract-ir"].environment.HEFESTO_IMPORTER_TOKEN = "x"
extract_ir_sin_endurecer|.services["extract-ir"].read_only = false
extract_ir_sin_endurecer|.services["extract-ir"].environment.HEFESTO_IMPORTER_LLM = "1"
extract_ir_sin_endurecer|.services["extract-ir"].environment.ANTHROPIC_API_KEY_FILE = "/run/secrets/x"
extract_ir_sin_endurecer|.services["extract-ir"].secrets = [{source: "app_app_key", target: "app_app_key"}]
extract_ir_sin_endurecer|.services["extract-ir"].image = "python:3.12"
bloque_incompleto|.services |= del(.["worker-rescate"])
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["extract-ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["extract-ir:ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["otro:extract-ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: {"extract-ir": "ir"}}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, links: {"extract-ir": null}}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, external_links: ["extract-ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, external_links: ["extract-ir:ir"]}
alias_tercero|.services.api = {image: "x", networks: {"net-api-core": null}, external_links: {"extract-ir": "ir"}}
ok|.services.api = {image: "x", networks: {"net-api-core": null}, links: ["redis:cache"]}
ok|.services["worker-rescate"].links = ["extract-ir"]
red_externa|.networks["rescate-ir"].name = "otra-isla_rescate-ir"
red_externa|.networks["rescate-ir"].name = "rescate-ir"
red_externa|.networks["rescate-ir"] |= del(.name)
ok|.networks["rescate-ir"].external = false
red_no_interna|.networks["rescate-ir"].internal = false
token_archivo_suelto|.services["worker-rescate"].volumes[0].source = "secretos/extract-ir-cliente"
token_archivo_suelto|.services["extract-ir"].volumes[0].source = ($S + "/otra")
token_archivo_suelto|.services["extract-ir"].volumes[0].source = "/srv/../etc/extract-ir-cliente"
extract_ir_sin_endurecer|.services["extract-ir"].image = "otra-isla-extract-ir:local"
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: $S, target: "/m", read_only: true}]}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: ($S | sub("/[^/]+$"; "")), target: "/m", read_only: true}]}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: "/", target: "/m", read_only: true}]}
token_archivo_suelto|.services["worker-rescate"].volumes[0].source = "/var/lib/islas-secretos/otra/extract-ir-cliente" | .services["extract-ir"].volumes[0].source = "/var/lib/islas-secretos/otra/extract-ir-cliente"
ok|.services.otro = {image: "x", volumes: [{type: "bind", source: ($S + "/otro-consumidor"), target: "/m", read_only: true}]}
grupo_token|.services.worker = {image: "x", networks: {"net-workers": null}, user: "10001:10001"}
grupo_token|.services.worker = {image: "x", networks: {"net-workers": null}, user: "1000:10010"}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: "/var/lib/./islas-secretos", target: "/m", read_only: true}]}
token_otro_servicio|.services.otro = {image: "x", volumes: [{type: "bind", source: ($S + "/./"), target: "/m", read_only: true}]}
network_mode|.services.otro = {image: "x", network_mode: "service:worker-rescate"}
network_mode|.services.otro = {image: "x", network_mode: "container:calify-worker-rescate-1"}
token_otro_servicio|.services.otro = {image: "x", volumes_from: ["worker-rescate:ro"]}
token_otro_servicio|.services["worker-rescate"].volumes_from = ["otro"]
token_otro_servicio|.services["extract-ir"].volumes_from = ["otro"]
token_otro_servicio|.secrets = ((.secrets // {}) + {s: {file: ($S + "/extract-ir-cliente/token")}}) | .services.otro = {image: "x", secrets: [{source: "s", target: "/run/secrets/s"}]}
token_otro_servicio|.configs = ((.configs // {}) + {c: {file: ($S + "/extract-ir-cliente/./token")}}) | .services.otro = {image: "x", configs: [{source: "c", target: "/c"}]}
token_otro_servicio|.secrets = ((.secrets // {}) + {e: {environment: "extract-ir-token"}}) | .services.otro = {image: "x", secrets: [{source: "e", target: "/run/secrets/e"}]}
token_archivo_suelto|.configs = ((.configs // {}) + {e: {environment: "extract-ir-token"}}) | .services["worker-rescate"].configs = [{source: "e", target: "/e"}]
token_otro_servicio|.volumes = ((.volumes // {}) + {v: {driver: "local", driver_opts: {type: "none", o: "bind", device: $S}}}) | .services.otro = {image: "x", volumes: [{type: "volume", source: "v", target: "/m"}]}
ok|.volumes = ((.volumes // {}) + {v: {driver: "local", driver_opts: {type: "none", o: "bind", device: ($S + "/otro-consumidor")}}}) | .services.otro = {image: "x", volumes: [{type: "volume", source: "v", target: "/m"}]}
token_otro_servicio|.services.otro = {image: "x", pid: "service:worker-rescate"}
token_otro_servicio|.services.otro = {image: "x", pid: "host"}
token_otro_servicio|.services.otro = {image: "x", ipc: "service:extract-ir"}
network_mode|.services.otro = {image: "x", network_mode: "host"}
ok|.services.otro = {image: "x", network_mode: "none"}
token_otro_servicio|.services["worker-rescate"].pid = "host"
nombre_proyecto|.name = "repo"
CASOS
}

@test "red_interna: el fixture ok pasa y no imprime ni deja en el buzón el token" {
  run "$D" v2
  afirmar_ok
  [[ "$output" != *"$TOKEN_VALOR"* ]]
  [[ "$(buzon)" != *"$TOKEN_VALOR"* ]]
  [[ "$(cat "$STUB_LOG")" != *"$TOKEN_VALOR"* ]]
}

@test "red_interna: cada variación del ok renderizado cae en el motivo del contrato (o pasa)" {
  local m f n=0
  while IFS='|' read -r -u 3 m f; do
    n=$((n + 1))
    echo "caso $n: $m :: $f"
    preparar_red
    config_de extract-ir-ok "$f"
    run "$D" v2
    if [[ $m == ok ]]; then afirmar_ok; else afirmar_fallo "$m"; fi
  done 3< <(variaciones)
  [ "$n" -eq 89 ]
}

@test "red_interna: un tercero que monta cualquier ancestro del archivo del token, hasta /, falla (token_otro_servicio)" {
  local a="$SECRETOS/extract-ir-cliente/token" n=0
  while :; do
    a=${a%/*}
    [[ -n $a ]] || a=/
    n=$((n + 1))
    echo "ancestro $a"
    preparar_red
    config_de extract-ir-ok ".services.otro = {image: \"x\", volumes: [{type: \"bind\", source: \"$a\", target: \"/m\", read_only: true}]}"
    run "$D" v2
    afirmar_fallo token_otro_servicio
    [[ $a != / ]] || break
  done
  [ "$n" -ge 4 ]
}

@test "red_interna f: archivo del token ausente, directorio, enlace, vacío o con un modo distinto de 0440 falla (token_archivo_invalido)" {
  local caso t
  for caso in falta directorio enlace vacio m0400 m0444 m0600 m0640 m0450 m0460 m0441 m0442 m0540 m0550; do
    echo "caso $caso"
    preparar_red
    t="$SECRETOS/extract-ir-cliente/token"
    case $caso in
      falta) rm -f "$t" ;;
      directorio) rm -f "$t"; mkdir "$t" ;;
      enlace) printf '%s' "$TOKEN_VALOR" > "$SECRETOS/otro"; chmod 0440 "$SECRETOS/otro"; rm -f "$t"; ln -s "$SECRETOS/otro" "$t" ;;
      vacio) rm -f "$t"; : > "$t"; chmod 0440 "$t" ;;
      m*) chmod "${caso#m}" "$t" ;;
    esac
    run "$D" v2
    afirmar_fallo token_archivo_invalido
  done
}

@test "red_interna f: la carpeta del token distinta de 751 o enlace falla (token_archivo_invalido)" {
  local m c="$SECRETOS/extract-ir-cliente"
  for m in 0750 0755 0711 0771 0551; do
    echo "carpeta $m"
    preparar_red
    chmod "$m" "$c"
    run "$D" v2
    afirmar_fallo token_archivo_invalido
  done
  preparar_red
  mv -- "$c" "$SECRETOS/real"
  ln -s "$SECRETOS/real" "$c"
  run "$D" v2
  afirmar_fallo token_archivo_invalido
}

@test "red_interna f: un bind o un driver_opts.device de un tercero que es un enlace hacia la carpeta de secretos falla (token_otro_servicio)" {
  local l="$BATS_TEST_TMPDIR/repo/x"
  # El texto no dice extract-ir ni es ancestro del token: solo realpath lo ve.
  ln -sfn -- "$SECRETOS" "$l"
  config_de extract-ir-ok '.services.otro = {image: "x", volumes: [{type: "bind", source: ($S | sub("/secretos/calify$"; "/repo/x")), target: "/m", read_only: true}]}'
  run "$D" v2
  afirmar_fallo token_otro_servicio
  preparar_red
  ln -sfn -- "$SECRETOS/extract-ir-cliente" "$l"
  config_de extract-ir-ok '.volumes = ((.volumes // {}) + {v: {driver: "local", driver_opts: {type: "none", o: "bind", device: ($S | sub("/secretos/calify$"; "/repo/x"))}}})
    | .services.otro = {image: "x", volumes: [{type: "volume", source: "v", target: "/m"}]}'
  run "$D" v2
  afirmar_fallo token_otro_servicio
  # Un enlace a una carpeta hermana sigue pasando.
  preparar_red
  mkdir -p "$SECRETOS/otro-consumidor"
  ln -sfn -- "$SECRETOS/otro-consumidor" "$l"
  config_de extract-ir-ok '.services.otro = {image: "x", volumes: [{type: "bind", source: ($S | sub("/secretos/calify$"; "/repo/x")), target: "/m", read_only: true}]}'
  run "$D" v2
  afirmar_ok
}

@test "red_interna f: la carpeta se compara con el dueño de desplegar.json (CONF_DUENO), no con el uid de quien corre" {
  # Sin root no se puede tener la carpeta y desplegar.json de dueños distintos (conf_confiable exige el mismo
  # CONF_DUENO): se fija el texto del script.
  grep -qF '"751 $CONF_DUENO"' "$D"
  [ -z "$(grep -nF '751 $(id -u)' "$D")" ]
}

@test "red_interna f: 0440 con un dueño o un grupo distinto del que declara desplegar.json falla (token_archivo_invalido)" {
  conf_mod '.red_interna.token_uid += 1'
  run "$D" v2
  afirmar_fallo token_archivo_invalido
  preparar_red
  conf_mod '.red_interna.token_gid += 1'
  run "$D" v2
  afirmar_fallo token_archivo_invalido
}

@test "red_interna f: archivo regular, no vacío, 0440 y con el dueño:grupo de desplegar.json pasa (el 10001:10010 del contenedor)" {
  # En producción token_uid:token_gid es el derivado en el host de 10001:10010 (Tarea 2: 300665360:300665369 para
  # calify); sin root el test no puede hacer chown a esos ids, así que el candado declara los del usuario del test.
  [ "$(stat -c '%a %u %g' "$SECRETOS/extract-ir-cliente/token")" = "440 $(id -u) $(id -g)" ]
  [ "$(stat -c '%a %u' "$SECRETOS/extract-ir-cliente")" = "751 $(id -u)" ]
  [ "$(jq -r '"\(.red_interna.token_uid) \(.red_interna.token_gid)"' "$ISLA_DESPLEGAR_CONF_TEST")" = "$(id -u) $(id -g)" ]
  run "$D" v2
  afirmar_ok
}

@test "red_interna f: sin red_interna declarada el archivo del token no se mira (isla sin candado)" {
  candado_con sin
  rm -f "$SECRETOS/extract-ir-cliente/token"
  config_de extract-ir-ok 'del(.services["extract-ir"], .services["worker-rescate"], .networks["rescate-ir"])
    | .services.app = {image: "calify-app:v2"}'
  run "$D" v2
  afirmar_ok
}

@test "red_interna: el aviso del buzón de red_interna llega tal cual (sin motivo ni valores) y el vigía acepta la etapa" {
  config_de extract-ir-url-otro-host
  run "$D" v2
  afirmar_fallo url_host
  [[ "$(buzon)" != *motivo* ]]
  grep -qE 'etapa=\([^)]*\|red_interna[|)]' "$RAIZ/roles/islas/files/islas-vigia"
}
FIN_GUION_TESTS_ISLA_RED_INTERNA_DEF_BATS
```

```guion tarea=4 fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 4 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-def.bats'
```

```guion tarea=4 fase=codigo rutas=roles/islas/files/isla-desplegar
Implementa el chequeo f de la Tarea 4 del plan («## Tarea 4 — …», viñeta «f) `token_archivo_invalido`») en
`roles/islas/files/isla-desplegar`, dentro de `secretos_faltan`, después del jq del candado y antes de `cfg=""`, solo si
`[[ $RED != null && -z $redsalida ]]`: primero la resolución de enlaces de los bind de terceros y los `driver_opts.device`
(el `jq -r --arg a worker-rescate --arg b extract-ir …` literal del plan, `realpath -m`, `r=${r%/}`, `@red
token_otro_servicio` si `[[ $t == "$r" || $t == "$r"/* ]]`); después `p=…` y `esperado=…` con los jq literales del plan y
`@red token_archivo_invalido` si `[[ ! -f $p || -L $p || ! -s $p ]]`, si `stat -c '%a %u %g' -- "$p"` ≠ `$esperado`, o si
`$(dirname -- "$p")` no es directorio (o es enlace) o su `stat -c '%a %u'` ≠ el literal `"751 $CONF_DUENO"` (nunca
`$(id -u)`). Comparación EXACTA con 440: no reutilices la máscara `& 0177` ni ningún chequeo de 0400. Nunca leas el
contenido del token ni lo imprimas. No cambies el `CANDADO_JQ` ni lo hecho en la Tarea 3. El test
`tests/isla-red-interna-def.bats` ya está escrito: no lo toques.
```

```guion tarea=4 fase=shell
# no reanudable: si `git log -1` ya muestra «Comprueba en el host el archivo del token de extract-ir (0440 con su dueño) y fija las variaciones del contrato», el commit está hecho: reanudar con --desde el bloque siguiente
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 4 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-red-interna-def.bats tests/isla-red-interna-abc.bats tests/isla-desplegar.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/isla-red-interna-def.bats'
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 4 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH shellcheck -x roles/islas/files/isla-desplegar'
test -z "$(git -c core.fsmonitor=false status --short -- . ':!.superpowers' ':!roles/islas/files/isla-desplegar' ':!tests/isla-red-interna-def.bats')"
git -c core.fsmonitor=false add -- tests/isla-red-interna-def.bats
git -c core.fsmonitor=false commit --only -m "Comprueba en el host el archivo del token de extract-ir (0440 con su dueño) y fija las variaciones del contrato" -- roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats
```

```guion tarea=5 fase=shell
cat > tests/extract-ir-plantilla.bats <<'FIN_GUION_TESTS_EXTRACT_IR_PLANTILLA_BATS'
#!/usr/bin/env bats
# Tarea 5 del plan rescate-extract-ir-red-interna-r3: la plantilla tiene la estructura del fixture ok compartido y pasa por
# el MISMO candado de isla-desplegar (sin docker); la rotación sin reinicio está documentada, el runbook nombra la etapa
# y ninguna isla real declara red_interna.
bats_require_minimum_version 1.5.0
load ayudante
load red-interna

P="$RAIZ/docs/plantillas/isla/extract-ir.compose.yml"

setup() { preparar_red; }

# config_de_plantilla [filtro jq]: la plantilla renderizada como la entregaría docker compose config (slug calify).
config_de_plantilla() {
  renderizar_fixture "$P" calify | jq "${1:-.}" > "$BATS_TEST_TMPDIR/config.json"
  export STUB_CONFIG="$BATS_TEST_TMPDIR/config.json"
}

@test "plantilla: misma estructura que el fixture ok compartido (endurecimiento, healthcheck, user, group_add, red sin name)" {
  [ "$(yq -o json '.' "$P" | jq -S -c .)" = "$(yq -o json '.' "$FIX/extract-ir-ok.yml" | jq -S -c .)" ]
  [ "$(yq -o json '.networks["rescate-ir"] | has("name")' "$P")" = false ]
  [ "$(yq -o json '.services["extract-ir"] | has("ports")' "$P")" = false ]
}

@test "plantilla: pasa en positivo por el candado de isla-desplegar (mismo jq, sin docker)" {
  config_de_plantilla
  run "$D" v2
  afirmar_ok
}

@test "plantilla: sin internal: true el mismo candado la rechaza (red_no_interna)" {
  config_de_plantilla '.networks["rescate-ir"] |= del(.internal)'
  run "$D" v2
  afirmar_fallo red_no_interna
}

@test "plantilla: con la isla sin red_interna la plantilla falla cerrado (isla_sin_red_interna)" {
  candado_con sin
  config_de_plantilla
  run "$D" v2
  afirmar_fallo isla_sin_red_interna
}

@test "rotación: la sección del token de extract-ir explica el rename atómico, la relectura y por qué la carpeta" {
  grep -qx '### Token de extract-ir (red interna, sin reinicio)' "$RAIZ/docs/rotacion-secretos.md"
  local sec
  sec=$(awk '/^### Token de extract-ir/{f=1;next} /^### /{f=0} f' "$RAIZ/docs/rotacion-secretos.md")
  [[ "$sec" == *sops* ]]
  [[ "$sec" == *rename* ]]
  [[ "$sec" == *inodo* ]]
  [[ "$sec" == *carpeta* ]]
  [[ "$sec" == *"sin reinicio"* ]]
  [[ "$sec" == *"relee"* ]]
  [[ "$sec" == *0440* ]]
  [[ "$sec" == *0751* ]]
}

@test "README: la tabla de campos de isla documenta red_interna y deja la decisión a César" {
  grep -qE '^\| Red interna \(extract-ir\) \|' "$RAIZ/README.md"
  grep -E '^\| Red interna \(extract-ir\) \|' "$RAIZ/README.md" | grep -q 'red_interna'
  grep -E '^\| Red interna \(extract-ir\) \|' "$RAIZ/README.md" | grep -q 'lo decide César'
}

@test "runbook: el runbook de la isla calify nombra la etapa red_interna de isla-desplegar" {
  grep -q 'etapa red_interna' "$RAIZ/docs/runbook-isla-calify.md"
}

@test "ninguna isla real declara red_interna (poner red_interna en una isla real lo decide César)" {
  run grep -rEn '^[[:space:]]*red_interna:' "$RAIZ/group_vars" "$RAIZ/islas" "$RAIZ"/docs/islas-*-ejemplo.yml
  [ "$status" -eq 1 ]
}
FIN_GUION_TESTS_EXTRACT_IR_PLANTILLA_BATS
```

```guion tarea=5 fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 5 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/extract-ir-plantilla.bats'
```

```guion tarea=5 fase=shell
mkdir -p docs/plantillas/isla
cat > docs/plantillas/isla/extract-ir.compose.yml <<'FIN_GUION_DOCS_PLANTILLAS_ISLA_EXTRACT_IR_COMPOSE_YML'
# extract-ir en la red interna rescate-ir de una isla (infra-contabo, rol islas; docs/rotacion-secretos.md). Se usa como
# archivo ADICIONAL, después del compose de la aplicación (que da la imagen y el resto de worker-rescate):
#   docker compose --env-file "$ISLA_ENV_FILE" -f docker-compose.endurecido.yml -f extract-ir.compose.yml up -d --wait
# Misma estructura que el fixture compartido extract-ir-ok.yml de hefesto-scaffold (un test lo compara).
# - red_interna en la isla la declara César, nunca el rol por sí solo. RESCATE_EXTRACT_IR_RED_INTERNA=true solo tiene
#   sentido con red_interna declarada: sin ella el candado de isla-desplegar falla (isla_sin_red_interna).
# - El token lo leen worker-rescate (82:82) y extract-ir (10001:10001) por el grupo 10010: archivo 0440, dueño 10001,
#   grupo 10010, en una CARPETA montada de solo lectura (la rotación por rename se ve sin reiniciar). Ningún otro
#   servicio monta la carpeta, entra a rescate-ir ni lleva el grupo 10010.
# - Sin ports y sin name en rescate-ir: solo worker-rescate alcanza a extract-ir, por la red interna.
services:
  extract-ir:
    restart: unless-stopped
    read_only: true
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
    image: ${ISLA_SLUG}-extract-ir:${APP_REVISION:-local}
    user: "10001:10001"
    group_add: ["10010"]
    environment:
      PYTHONDONTWRITEBYTECODE: "1"
      HEFESTO_IMPORTER_TOKEN_FILE: /run/secrets/extract-ir/token
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,uid=10001,gid=10001,mode=0700
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/importer/v1/health', timeout=3)
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
    cpus: 0.5
    mem_limit: 512m
    pids_limit: 128
  worker-rescate:
    user: "82:82"
    group_add: ["10010"]
    environment:
      RESCATE_EXTRACT_IR_URL: http://extract-ir:8000/importer/v1/extract-ir
      RESCATE_EXTRACT_IR_TOKEN_FILE: /run/secrets/extract-ir/token
      RESCATE_EXTRACT_IR_RED_INTERNA: "true"
    networks:
      - rescate-ir
    volumes:
      - type: bind
        source: ${ISLA_SECRETOS}/extract-ir-cliente
        target: /run/secrets/extract-ir
        read_only: true
networks:
  rescate-ir:
    driver: bridge
    internal: true
FIN_GUION_DOCS_PLANTILLAS_ISLA_EXTRACT_IR_COMPOSE_YML
```

```guion tarea=5 fase=codigo rutas=docs/rotacion-secretos.md,README.md,docs/runbook-isla-calify.md
Implementa la documentación de la Tarea 5 del plan («## Tarea 5 — Plantilla `extract-ir.compose.yml`…»; la plantilla y el
test ya los escribió el script: no los toques).
(a) `docs/rotacion-secretos.md`: sección nueva con el título exacto `### Token de extract-ir (red interna, sin reinicio)`,
inmediatamente después de la sección `### Token del túnel de Cloudflare` (antes del siguiente encabezado), con todo lo que
pide el párrafo «Sección de `docs/rotacion-secretos.md`» del plan: procedimiento con
`make isla-secreto-pegar ISLA=<slug> VARIABLE=EXTRACT_IR_TOKEN REEMPLAZAR=1` y apply del rol islas, rename atómico, el
adaptador relee el archivo en cada llamada (sin reinicio), por qué se monta la carpeta y no el archivo (inodo), por qué la
carpeta del consumidor es 0751, la verificación (0440, dueño 10001 y grupo 10010 dentro del contenedor, no vacío ni enlace,
carpeta 751 de root) y el rollback. Deben aparecer las palabras sops, rename, inodo, carpeta, «sin reinicio», relee,
0440 y 0751 dentro de la sección. Sin valores de secretos.
(b) `README.md`: fila nueva en la tabla «Qué crea por isla», inmediatamente después de la fila que empieza por `| Túnel |`,
que empiece por `| Red interna (extract-ir) | Opcional (` como dice el párrafo «Fila de README» del plan, describa el
candado y termine con «Poner `red_interna` en una isla real lo decide César: el repo no la declara en ninguna isla
real.» (mismo número de columnas que la tabla).
(c) `docs/runbook-isla-calify.md`: una línea, junto a la mención existente de `etapa=secretos` (cerca de la línea 130),
que nombre la `etapa red_interna` de `isla-desplegar` y su
`DESPLIEGUE_FALLIDO … etapa=red_interna motivo=<m>` (el texto literal `etapa red_interna` debe aparecer).
No declares `red_interna` en ninguna isla real ni en ejemplos.
```

```guion tarea=5 fase=shell
# no reanudable: si `git log -1` ya muestra «Agrega la plantilla de extract-ir en red interna y documenta la rotación del token», el commit está hecho: reanudar con --desde el bloque siguiente
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 5 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/extract-ir-plantilla.bats && ! grep -nE "^[[:space:]]*skip( |$)" tests/extract-ir-plantilla.bats'
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 5 '~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'
test -z "$(git -c core.fsmonitor=false status --short -- . ':!.superpowers' ':!docs/plantillas/isla/extract-ir.compose.yml' ':!docs/rotacion-secretos.md' ':!README.md' ':!docs/runbook-isla-calify.md' ':!tests/extract-ir-plantilla.bats')"
git -c core.fsmonitor=false add -- docs/plantillas/isla/extract-ir.compose.yml tests/extract-ir-plantilla.bats
git -c core.fsmonitor=false commit --only -m "Agrega la plantilla de extract-ir en red interna y documenta la rotación del token" -- docs/plantillas/isla/extract-ir.compose.yml docs/rotacion-secretos.md README.md docs/runbook-isla-calify.md tests/extract-ir-plantilla.bats
```

```guion tarea=final fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 final 'red-team-fuzzer .'
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 final 'universal-pattern-detector --with-semgrep .'
~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true
bash $S/verificar.sh rescate-extract-ir-red-interna-r3 final '~/bin/carga-segura rescate-extract-ir-red-interna-r3-final-lint -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'
```

```guion tarea=final fase=shell
test -z "$(git -c core.fsmonitor=false status --short -- . ':!.superpowers')"
```

## Docker permitido

Única excepción a la regla del 2026-12-01 (el constructor no usa Docker): `docker compose config --format json` (y el
`docker compose version` que lo precede para comprobar que existe), dentro del test «paridad (solo CI)» de
`tests/isla-red-interna-abc.bats`, y **solo cuando `CI=true`**, es decir, en el job bats de GitHub Actions. Es un render
local del compose fuente: sin daemon de contenedores, sin `pull`, `up`, `build`, `run`, `exec` ni red; no crea
contenedores, redes ni volúmenes. En el Xeon (local, sin `CI=true`) ese test hace `skip` por `guarda_paridad` antes de
buscar Docker, y ni el constructor ni ningún bloque del guion ejecuta `docker` (los `docker` del guion solo aparecen
dentro de los heredocs que escriben los tests y en el stub `tests/stubs/isla-desplegar-docker`; `revisar-guion.py` lo
comprueba). Con `CI=true` y sin `docker compose`, `guarda_paridad` falla: la paridad no se salta en el CI.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/rescate-extract-ir-red-interna-r3/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de rescate-extract-ir-red-interna-r3 (2026-12-04 03:26, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> Revisé el plan completo, `construir-b.py`, los archivos citados y los bloques del guion. No encontré defectos reales de ejecución, verificaciones rojo/verde, restauración, secretos, red, Docker ni contradicciones internas. Los 10 hashes de fixtures coinciden.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones; se sella tal cual.

## Fuera de alcance

- El compose real de la app (`docker-compose.endurecido.yml`) y el adaptador PHP que llama a `extract-ir` son de hefesto-scaffold. Aquí solo el candado, la plantilla y la documentación.
- Declarar `red_interna` en una isla real (calify, portal, control, etc.), ni en `group_vars/`, ni en `islas/*.yml`, ni en los ejemplos `docs/islas-*-ejemplo.yml`: lo decide César. Este carril no declara `red_interna` en ninguna isla real.
- Editar los 10 fixtures de `tests/fixtures/extract-ir/` después de crearlos: son copia byte a byte de hefesto-scaffold (`af8fae12`) con su sha256 fijado por test. Si hefesto-scaffold cambia un sha256 tras su crítica, el arquitecto actualiza fixture y hash; el constructor nunca.
- Prohibido para el constructor: `git push`, `gh pr create`, `gh pr checks` y `gh run` (la publicación y el remoto los corre el arquitecto).
- Agregar fixtures para los casos de solo infra (ancestros, origen de otra isla, `isla_sin_red_interna`, chequeo f): se prueban con mutaciones jq del ok renderizado o con el archivo del token del test.
- Si `verificacion.txt` tiene un `VERIFICAR inicio` sin `fin`, no tocarlo: escribir `bloqueo.md` y PARAR (opción B: lo comprueba `construir-b.py` antes del primer bloque).
- Sin docker en local (ningún `docker` real; solo el stub `tests/stubs/isla-desplegar-docker`). El único test que llama a `docker compose config` es el de paridad, que se salta de forma declarada (`guarda_paridad`) siempre que `CI` no sea `true`, antes de buscar Docker, y corre en el CI.
- Tocar `.github/workflows/ci.yml` o `tests/ayudante.bash` (son del carril ci-tests-reales). La guarda de la paridad es `guarda_paridad` de `tests/red-interna.bash`; no se usa ni se define `saltar_o_fallar`.
- No subir `CARGA_MAX_*` ni ninguna variable de cupo de carga-segura; el constructor no corre dentro de carga-segura (los comandos `verificar.sh` ya llaman a `~/bin/carga-segura`; opción B: el guion pone antes de cada uno su espera `~/bin/carga-segura rescate-extract-ir-red-interna-r3-espera -- true`, sin cupos).
- No tocar `defaults/main.yml` de islas (salvo el comentario de `:177-179`, Tarea 2) ni los roles de respaldos (solo se prueban), ni el login de GHCR. De `secretos-archivo.yml` solo cambia el modo de la carpeta del consumidor (Tarea 2); el `copy` queda igual.
- Crear otra plantilla, otra tarea de `isla.yml`, otra ruta o cualquier override de entorno para el candado: el bloque es un campo más del `desplegar.json` existente. Tampoco se toca la firma, el smoke ni los canales de la rama.
- No instalar el candado en los hosts ni aplicar el rol (ningún `make apply`).

## Choques

1. **Base de la rama.** `desplegar.json.j2`, la firma y el smoke existen solo en `origin/feature/hefesto-desplegar` (PR #66, sin fusionar); en `main` no. El carril depende de #66: se corta de esa rama y su PR apunta a ella (o a `main` cuando #66 se fusione). Si #66 cambia `isla-desplegar` antes de fusionarse, hay que rebasar el carril.
2. **«`${ISLA_SECRETOS}/<consumidor>` ya interpolado» sale de `desplegar.json` (`red_interna.secretos`), no del `.env`.** El `app.env` de la isla es de la isla; el candado usa la ruta que escribe root.
3. **Alcance del candado (explícito):** protege contra un compose mal armado o un cambio accidental, no contra un usuario de isla hostil (que ya controla su dockerd rootless). Esta rama ya fija la ruta de `desplegar.json` (`isla-desplegar:45`; los `ISLA_DESPLEGAR_*_TEST` exigen `MODO_TEST=1` y se rechazan bajo `/usr/local`): el carril no agrega override alguno y un test lo comprueba.
4. **El token es 0440, no 0400, y su carpeta 0751.** Lo leen dos consumidores con uid distinto (`worker-rescate` 82:82 y `extract-ir` 10001:10001) por el grupo dedicado 10010: archivo de dueño 10001, grupo 10010, modo 0440. Como se monta la **carpeta** (no el archivo suelto, como los demás secretos), su modo también cuenta: en Docker rootless se ve como `65534:0`, los dos lectores son «otros» y la `0750` de `secretos-archivo.yml:14-23` daría EACCES; por eso la carpeta del consumidor 0440 va en `0751` (Tarea 2). `validar.yml` exige la entrada exacta en `secretos_archivos` (Tarea 1); el rol la deriva al host con el mapeo rootless (Tarea 2) y el candado compara `stat` EXACTO del archivo contra `440 <token_uid> <token_gid>` y de la carpeta contra `751 <root>` (Tarea 4). No se usa la máscara `& 0177` (rechazaría 0440). Sin root, los tests no pueden hacer `chown` a 300665360:300665369: el caso que pasa usa el dueño del test declarado en `desplegar.json` (mismo código), y la correspondencia 10001:10010 → host la fija el test del derivado y del `desplegar.json` (Tarea 2).
5. **`candado_ilegible` desaparece como motivo propio:** una `red_interna` con mala forma en `desplegar.json` sale por el mecanismo existente `conf_mal` → `DESPLIEGUE_FALLIDO … etapa=configuracion` (sin `motivo=`), no por un motivo nuevo. (Sigue siendo una adición del plan respecto de la lista del arquitecto: falla cerrado ante un JSON roto.)
6. **Fixtures del contrato, no de infra.** Los 10 son los de hefesto-scaffold, en forma fuente; el candado de infra ve la forma renderizada. `renderizar_fixture` imita `docker compose config` (nombre del proyecto, `name` de las redes, mapas, volúmenes largos) y el test de paridad lo contrasta con compose real en el CI. Si compose cambia su forma de salida, la paridad falla en el CI antes de que el candado deje pasar algo.
7. **`red_interna` solo entra al JSON si la isla lo declara**, para no romper la comparación byte a byte de `tests/islas-desplegar-rol.bats:78-94`; consecuencia: «sin la clave» y «clave ausente por conf vieja» son lo mismo (sin candado).
8. **Base del PR por comprobar al publicar:** el arquitecto mira `gh pr view 66 --json state` antes de `gh pr create` (paso de Publicación en Final).
9. **Sin refactor de `config`:** esta rama ya pide `docker compose config` una sola vez dentro de `secretos_faltan`; la etapa nueva reutiliza esa función (líneas `@red <motivo>`, como `@imagen`) y no agrega otra llamada.
10. **`external: false` pasa (desviación del contrato).** El contrato pide que `rescate-ir` no tenga la clave `external`; aquí el candado usa `(.external // false) != false`. La paridad corre solo en el CI con compose 5.5.1 fijo (`ci.yml:34`, `:77-90`) y los hosts instalan Docker desde apt sin versión fija (`roles/islas/tasks/main.yml:21-24`): si una versión de compose escribiera `"external": false` en las redes no externas, `has("external")` bloquearía todos los despliegues con el rescate sin que ningún test lo viera. `external: true` sigue dando `red_externa` (fixture `extract-ir-red-external.yml`).

PLAN_LISTO
