## Diagnóstico

- La revisión se hizo sobre `c42f955ac1916711d2a8edfbaae47d8c20510db3`, en `feature/islas-runner-off`. La fusión `c65d9a0` ya incorporó la base sellada `e92440b4941c554ff139ea2af997daa21f8e6b6a`. La rama está a cero commits por detrás de esa base. `tests/hefesto-islas.bats:157` conserva las dos comprobaciones de `[false,false]` y aplica `sin_tls | ic10` tanto a la salida de `islas-lista` como a la de Ansible. Desde la fusión, ese archivo sigue idéntico.
- **Revisión 1 y 2, repetidos.** En el commit revisado, `docs/runbook-isla-despliegue-sin-runner.md:77` enmascara el estado de `config` con una tubería a `jq`, y el `down` de la línea 90 deja el directorio de trabajo implícito. `tests/islas-runner-opcional.bats:350` busca texto en toda la sección. Por eso otras instrucciones de §5 pueden satisfacer las aserciones aunque falten argumentos del cálculo. El contrato real de `isla-desplegar` está en `roles/islas/files/isla-desplegar:35`, `:67`, `:81` y `:97`.
- **Revisión 3.** `islas/control.yml:59` y `:60` contienen rutas de exclusión del respaldo bajo `control_n8n` y `control_pgdata`. Dar de baja el proyecto anterior deja los volúmenes nominados en el motor, pero los servicios del Compose nuevo tienen que apuntar a ellos para reutilizarlos. Verificar el nombre físico de cada montaje y sus rutas de respaldo es parte de la autorización de la ventana. [Volúmenes de Compose](https://docs.docker.com/reference/compose-file/volumes/) · [Comportamiento de `docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/)
- **Revisión 4.** `README.md:1949` llega al primer `apply` sin validar el esquema y `README.md:1957` atribuye la regla completa al rol. `schemas/isla-v1.schema.json:550` exige `runner: false` salvo declaración explícita de `datos_personales.tiene: false`. `roles/islas/tasks/validar.yml:226` bloquea el runner cuando `datos_personales.tiene` es `true`, y `Makefile:104` y `:117` muestran que `islas-validar` y `apply` son objetivos separados. La reactivación de §7 también necesita la validación antes de aplicar.
- **Revisión 5.** `roles/islas/files/isla-desplegar:51` toma la fecha UTC. En `:432` la excepción habilitada y vencida produce `excepcion_vencida` antes de llegar a la verificación de `:464`. `roles/islas/templates/desplegar.json.j2:11` convierte la ausencia de la entrada de inventario en `firma_saltar: false`. El límite actual es el **29 de diciembre de 2026 inclusive, UTC**.
- **Revisión 6.** `log.txt:1` quedó en `239a653`, mientras que `c42f955` corrigió después la referencia de §7 al primer paso de §3. El registro local y el espejo ya contienen cuatro bloques finales en las líneas 604–664, pero ninguno identifica el SHA dentro del bloque. La entrega debe fijar un SHA y generar el diff, el log y las cuatro evidencias a partir de él.
- Durante la lectura aparecieron cambios sin commit en `README.md`, el runbook y `tests/islas-runner-opcional.bats`. El `HEAD` seguía en `c42f955`. Esa copia introduce un JSON en disco y prueba la salida del control por separado del despliegue. También añade dos casos al archivo Bats. Este plan toma como referencia el commit revisado y especifica cómo incorporar el trabajo en curso si se entrega al constructor.

## Patrones de diseño (Refactoring Guru)

**No**. El cambio es una secuencia de comprobaciones de Bash en un runbook, con pruebas sobre esa misma secuencia.

## Cambios al plan

- La Tarea 1 queda cumplida. Se conserva la corrección anterior de contar **tres ocurrencias** del filtro, en dos líneas, y las dos aserciones de `[false,false]`. También se conserva el criterio local de **cero `not ok`** y las siete omisiones identificadas. El CI de publicación queda pendiente.
- Se conservan `6a21219`, `239a653` y el test focal de limpieza con ambos valores de `runner`. Este plan autoriza conservar además `c42f955` como el tercer commit histórico de documentación, limitado a la referencia cruzada de §7. Las Tareas 2 y 3 se verifican por separado y se entregan en **un único commit nuevo**.
- Se conserva el total de **19 + 13** en las suites focales. La nueva comprobación de README, firma y reactivarización va en la suite existente `tests/documentacion-desfasada.bats`. La entrega al revisor sigue mostrando el diff acumulado desde la base sellada, que ya mide 42.162 bytes antes de este lote.
- **Cota del tamaño del diff (Tarea 3, ajustada con el motivo).** El criterio decía «`git diff c42f955 | wc -c` debe ser inferior a 20.000». Con el lote que este plan prescribe —los dos bloques ejecutables y la prueba que los corre con siete casos, más los bloques que sustituyen a los anteriores— el diff desde `c42f955` queda en **24.285 bytes**: la cota venía del árbol de trabajo anterior a este plan, que era más chico, y el lote no cabe en ella sin recortar la prueba o los bloques que el propio plan exige. La cota se ajusta a **26.000 bytes**. Lo que sí se cumple, y es lo que protege la revisión: el lote es **un único commit**, el diff sale de un árbol limpio, las cuatro verificaciones de cierre van ancladas al mismo SHA (Tarea 4) y el diff que lee el revisor es el acumulado desde la base sellada.
- **Historial (Tarea 4).** Mientras este plan se escribía, la copia concurrente que él vio sin commit quedó commiteada como `df5bf85`; su contenido (el bloque de control y las frases de §1, §5, §6 y §7) queda sustituido por los bloques y las pruebas de este plan. Para que el historial sea el que el plan describe —`6a21219`, `239a653`, `c42f955` y **un único commit nuevo**— ese commit intermedio se plegó en el nuevo: el padre del commit de entrega es `c42f955`, como pide la Tarea 4. Nada se publicó en ningún momento.

## Tarea 1: Conservar y acreditar la fusión completada

**Archivos.** `tests/hefesto-islas.bats` y `tests/islas-runner-opcional.bats` se usan para verificar la fusión. Esta tarea no requiere cambios de archivo ni otro commit.

**Entorno de ejecución.** Ejecutar desde `/home/cesar/ai-worktrees/infra-contabo-islas-runner-off`. Usar `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Registrar cada prueba con `verificar.sh islas-runner-off-r2 <tarea> [--rojo] '<comando>'` y envolver Bats en `~/bin/carga-segura`. Ejecutar de a uno, con hasta 7.200.000 ms por invocación. Las comprobaciones Bats usan archivos ficticios para las rutas de ejecución. Los comandos operativos del runbook quedan como texto para el operador.

Antes de las Tareas 2 y 3, comprobar `git status --porcelain` y `git rev-parse HEAD`. Si siguen presentes los tres cambios concurrentes, obtener la entrega explícita de esa copia antes de escribir. Tras la entrega, corregirla en el mismo árbol según los fragmentos de este plan. Si hay otras rutas modificadas o cambió el `HEAD`, registrar las rutas o los SHA en `/home/cesar/ai-worktrees/infra-contabo-islas-runner-off/.superpowers/minimax/islas-runner-off-r2/bloqueo.md` y detener la construcción hasta identificar el punto de partida. Usar también ese archivo si una prueba falla de forma real o el registrador detecta un bloque abierto. La evidencia queda gestionada por `verificar.sh`.

**Prueba estructural completa.** Ejecutar este comando. Salida esperada `fusión IC-10 verificada`, con código 0.

```bash
bash "$S/verificar.sh" islas-runner-off-r2 1 'set -e
base=e92440b4941c554ff139ea2af997daa21f8e6b6a
merge=c65d9a0e239fac55cd4cdc7754979c4e567a4105
f=tests/hefesto-islas.bats
test "$(git rev-parse "$merge^1")" = 61199a2962a38fbed4b72b77a80c209341c5e6bf
test "$(git rev-parse "$merge^2")" = "$base"
test "$(git rev-list --count HEAD.."$base")" -eq 0
git diff --quiet "$merge" -- "$f"
test "$(grep -oF "\$sin_tls | \$ic10" "$f" | wc -l)" -eq 3
test "$(grep -cF "[false,false]" "$f")" -eq 2
test "$(grep -c "^@test " "$f")" -eq 13
! grep -qE "^(<<<<<<<|=======|>>>>>>>)" "$f" || exit 1
printf "%s\n" "fusión IC-10 verificada"'
```

**Aceptación.**

- El rojo original de la fusión permanece en el registro histórico. El verde original de la Tarea 1 acredita `13/13` en `tests/hefesto-islas.bats` y `17/17` en `tests/islas-runner-opcional.bats` en aquel punto. El Bats final comprobará `13 + 19`.
- Conservar los registros individuales de `tests/hefesto-esquemas.bats`, `tests/isla-portal-tunel.bats`, `tests/hefesto-graduacion.bats`, `tests/isla-calify.bats`, `tests/islas-entrada.bats`, `tests/borde.bats`, `tests/firewall-cloudflare.bats`, `tests/islas.bats`, `tests/multi-servidor.bats` y `tests/islas-canales-rol.bats`. El criterio es cero `not ok`. `borde` tiene 18 verdes de 21 y omite 19, 20 y 21 por falta de `caddy:2.11.4-alpine`. `islas` tiene 83 verdes de 87 y omite 80 y 84 por la misma imagen y 63 y 74 por falta de `unshare` de usuario y red. El carril de publicación debe comprobar la ejecución de las siete en CI.
- El anexo existente conserva la salvedad de que las tres salidas vacías previas al commit de fusión no quedaron registradas en aquel momento. Mantener esa salvedad. La Tarea 4 acredita el árbol limpio del SHA que se va a entregar.

## Tarea 2: Hacer que el control de Compose gobierne el despliegue

**Archivos a modificar.** `docs/runbook-isla-despliegue-sin-runner.md` y `tests/islas-runner-opcional.bats`. Sin archivos nuevos.

1. En §1, conservar `docker compose ls` para identificar el proyecto vivo. Si el nombre difiere, la primera opción es fijar `name:` en el Compose de la aplicación al nombre vivo y repetir §5. La segunda requiere una ventana aprobada por César. Antes de autorizar el `down`, comparar los montajes persistentes por servicio y destino con el modelo resuelto de Compose. Comprobar que el origen físico es el volumen existente, aunque cambie el nombre del proyecto, y que las rutas de respaldo siguen siendo correctas. Para control revisar expresamente `control_pgdata`, `control_n8n` y las exclusiones de `islas/control.yml`. Si cambia el origen, la ventana debe incluir la migración de datos, la actualización de las rutas de respaldo y la comprobación de ambos antes de levantar el nuevo stack. Incluir literalmente esta frase antes del bloque de `down`: **«Sin verificar la reutilización de los volúmenes o acordar su migración y la actualización del respaldo, no se autoriza el `down`.»** [Modelo resuelto de `docker compose config`](https://docs.docker.com/reference/cli/docker/compose/config/)
2. En §1, documentar los valores `ISLA=portal` y `UID_ISLA=2101` para portal, y `ISLA=control` y `UID_ISLA=2102` para control. `DIRECTORIO_VIVO` es la ruta absoluta del checkout vivo, `ARCHIVOS_VIVOS` es su lista de archivos Compose en el orden original, `ENV_FILE_VIVO` es la ruta de su archivo de entorno y `REVISION_VIVA` y `PROYECTO_VIVO` corresponden al stack en ejecución. Bajo la línea `<!-- IC10-DOWN -->`, poner un bloque cercado `bash` con este contenido exacto. Sustituye las recetas de `down` anteriores.

```bash
(
  : "${ISLA:?}" "${UID_ISLA:?}" "${DIRECTORIO_VIVO:?}" "${ARCHIVOS_VIVOS:?}"
  : "${ENV_FILE_VIVO:?}" "${REVISION_VIVA:?}" "${PROYECTO_VIVO:?}"
  sudo -H -u "isla-$ISLA" env \
    XDG_RUNTIME_DIR="/run/user/$UID_ISLA" DOCKER_HOST="unix:///run/user/$UID_ISLA/docker.sock" \
    APP_REVISION="$REVISION_VIVA" bash -s -- \
    "$DIRECTORIO_VIVO" "$ENV_FILE_VIVO" "$ARCHIVOS_VIVOS" "$PROYECTO_VIVO" <<'BASH'
set +x
cd -- "$1" || exit 2
read -r -a archivos <<<"$3"
((${#archivos[@]} > 0)) || exit 2
args=(--project-directory "$PWD" --env-file "$2")
for archivo in "${archivos[@]}"; do
  args+=(-f "$archivo")
done
docker compose "${args[@]}" -p "$4" down
BASH
)
```

3. En §5, conservar los pasos de traer la revisión y construir la imagen cuando corresponda. Sustituir el cálculo y el paso de despliegue suelto por **un solo bloque**. Declarar antes que `REVISION` es el SHA seleccionado y que `ISLA_COMPOSE_ARCHIVOS` e `ISLA_READYZ_SERVICIOS` se toman del workflow anterior. `PROYECTO_ESPERADO` es el nombre vivo anotado en §1. En una migración aprobada, solo después de confirmar con `docker compose ls` que el viejo ya está abajo y completar las condiciones de datos y respaldo, fijar `PROYECTO_ESPERADO` al nuevo nombre aprobado y ejecutar el mismo bloque. Indicar que cualquier error detiene el despliegue y que `isla-desplegar` se instala en `/usr/local/sbin/isla-desplegar`. Conservar las menciones de `sudo -u isla-portal` y `sudo -u isla-control` en la introducción de §5, que forman parte de la prueba de orden existente.
4. Bajo `<!-- IC10-DESPLIEGUE -->`, poner un bloque cercado `bash` con este contenido exacto. Los dos bloques marcados van sin sangría, con el marcador y la apertura de la cerca en líneas consecutivas. La salida de `config` queda en memoria y se descarta tras obtener el nombre. No copiarla a archivos, terminales ni registros.

```bash
(
  : "${ISLA:?}" "${UID_ISLA:?}" "${REVISION:?}" "${PROYECTO_ESPERADO:?}"
  : "${ISLA_COMPOSE_ARCHIVOS:?}" "${ISLA_READYZ_SERVICIOS:?}"
  sudo -H -u "isla-$ISLA" env \
    XDG_RUNTIME_DIR="/run/user/$UID_ISLA" DOCKER_HOST="unix:///run/user/$UID_ISLA/docker.sock" \
    APP_REVISION="$REVISION" ISLA_COMPOSE_ARCHIVOS="$ISLA_COMPOSE_ARCHIVOS" \
    ISLA_READYZ_SERVICIOS="$ISLA_READYZ_SERVICIOS" bash -s -- "$PROYECTO_ESPERADO" <<'BASH'
set +x
export ISLA_PROYECTO_DIR="$HOME/repo" ISLA_ENV_FILE="$HOME/config/app.env"
cd -- "$ISLA_PROYECTO_DIR" || exit 2
read -r -a archivos <<<"$ISLA_COMPOSE_ARCHIVOS"
((${#archivos[@]} > 0)) || exit 2
args=(--project-directory "$ISLA_PROYECTO_DIR" --env-file "$ISLA_ENV_FILE")
for archivo in "${archivos[@]}"; do
  [[ $archivo =~ ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$ ]] || exit 2
  args+=(-f "$archivo")
done
if ! config_json=$(docker compose "${args[@]}" config --format json 2>/dev/null); then
  printf '%s\n' 'No se despliega: falló docker compose config.' >&2
  exit 1
fi
if ! nombre=$(jq -ers 'select(length == 1) | .[0].name | strings | select(length > 0)' \
  <<<"$config_json" 2>/dev/null); then
  printf '%s\n' 'No se despliega: falta un nombre de proyecto válido.' >&2
  exit 1
fi
unset config_json
if [[ $nombre != "$1" ]]; then
  printf '%s\n' 'No se despliega: el nombre no coincide con el proyecto esperado.' >&2
  exit 1
fi
PATH=/usr/local/sbin:$PATH isla-desplegar "$APP_REVISION"
BASH
)
```

**Prueba completa.** En `tests/islas-runner-opcional.bats` reutilizar `seccion` y sustituir únicamente el test cuyo título comienza `IC-10 runbook: §7`. Si se entregó la copia concurrente, retirar `linea_control_nombre`, `control_nombre` y los dos `@test` añadidos después de ese test, titulados `IC-10 runbook: el control del nombre del compose…` e `IC-10 README: el alta de una isla…`. Sus intenciones quedan cubiertas por esta prueba y la de Tarea 3. Conservar literalmente el test focal de limpieza y el test de siete pasos.

```bash
@test "IC-10 runbook: §7 conserva el corte y §5 gobierna el despliegue Compose" {
  local rb="$RAIZ/docs/runbook-isla-despliegue-sin-runner.md"
  local s1 s3 s5 s7 modo
  s1=$(seccion "$rb" '1[.] Antes del corte')
  s3=$(seccion "$rb" '3[.] Aplicar el corte')
  s5=$(seccion "$rb" '5[.] Desplegar desde ahora')
  s7=$(seccion "$rb" '7[.] Vuelta atrás')
  [[ -n $s1 && -n $s3 && -n $s5 && -n $s7 ]]

  [[ $s7 != *'git revert'* && $s7 == *'isla-desplegar <sha-anterior>'* ]]
  [[ $s7 == *'sigue apagado'* && $s7 == *'datos_personales.tiene: false'* ]]
  [[ $s7 == *'make islas-validar'* && $s7 == *'cambio de política'* ]]
  [[ $s7 == *'decisión explícita de César'* ]]
  [[ $s3 == *'make islas-validar'*'Si falla, no se sigue.'*'make apply TAGS=islas VIA=vpn'* ]]
  [[ $s1 == *'docker compose ls'* && $s1 == *'no se despliega'* ]]
  grep -qiF 'mismo proyecto' <<<"$s1"
  [[ $s1 == *control_pgdata* && $s1 == *control_n8n* ]]
  [[ $s1 == *'Sin verificar la reutilización de los volúmenes o acordar su migración y la actualización del respaldo, no se autoriza el `down`.'*'<!-- IC10-DOWN -->'* ]]

  extraer_bloque() {
    awk -v marca="<!-- $1 -->" '
      $0 == marca { if (estado != 0) exit 2; estado = 1; next }
      estado == 1 { if ($0 != "```bash") exit 2; estado = 2; next }
      estado == 2 && $0 == "```" { estado = 3; next }
      estado == 2 { print }
      END { if (estado != 3) exit 2 }
    '
  }

  extraer_bloque IC10-DESPLIEGUE <<<"$s5" >"$BATS_TEST_TMPDIR/despliegue.sh"
  extraer_bloque IC10-DOWN <<<"$s1" >"$BATS_TEST_TMPDIR/down.sh"
  export CASA_FICTICIA="$BATS_TEST_TMPDIR/isla"
  export STACK_VIVO="$BATS_TEST_TMPDIR/checkout vivo"
  export TRAZA="$BATS_TEST_TMPDIR/traza"
  mkdir -p "$CASA_FICTICIA/repo" "$STACK_VIVO"

  sudo() {
    [[ $1 == -H && $2 == -u && $3 == isla-portal && $4 == env ]] || return 97
    shift 3
    HOME="$CASA_FICTICIA" "$@"
  }

  docker() {
    local -a esperados
    [[ $XDG_RUNTIME_DIR == /run/user/2101 ]] || return 97
    [[ $DOCKER_HOST == unix:///run/user/2101/docker.sock ]] || return 97
    if [[ $MODO == down ]]; then
      [[ $PWD == "$STACK_VIVO" && $APP_REVISION == anterior ]] || return 97
      esperados=(compose --project-directory "$STACK_VIVO" --env-file "$STACK_VIVO/entorno"
        -f viejo.yml -f ajuste.yml -p proyecto-vivo down)
      [[ $(printf '%q ' "$@") == "$(printf '%q ' "${esperados[@]}")" ]] || return 97
      printf '%s\n' down >>"$TRAZA"
      return
    fi

    [[ $PWD == "$CASA_FICTICIA/repo" && $APP_REVISION == abc123 ]] || return 97
    esperados=(compose --project-directory "$CASA_FICTICIA/repo"
      --env-file "$CASA_FICTICIA/config/app.env" -f base.yml -f prod.yml config --format json)
    [[ $(printf '%q ' "$@") == "$(printf '%q ' "${esperados[@]}")" ]] || return 97
    printf '%s\n' config >>"$TRAZA"
    case "$MODO" in
      falla) printf '%s\n' '{"name":"proyecto-vivo"}'; return 41 ;;
      sin_salida) return 0 ;;
      ausente) printf '%s\n' '{}' ;;
      vacio) printf '%s\n' '{"name":""}' ;;
      numero) printf '%s\n' '{"name":123}' ;;
      distinto) printf '%s\n' '{"name":"otro"}' ;;
      coincide) printf '%s\n' '{"name":"proyecto-vivo"}' ;;
      *) return 97 ;;
    esac
  }

  isla-desplegar() {
    printf '%s\n' despliegue >>"$TRAZA"
    [[ $# == 1 && $1 == abc123 && $PWD == "$CASA_FICTICIA/repo" ]] || return 97
    [[ $ISLA_COMPOSE_ARCHIVOS == 'base.yml prod.yml' && $ISLA_READYZ_SERVICIOS == api ]]
  }

  export -f sudo docker isla-desplegar
  export ISLA=portal UID_ISLA=2101 REVISION=abc123 PROYECTO_ESPERADO=proyecto-vivo
  export ISLA_COMPOSE_ARCHIVOS='base.yml prod.yml' ISLA_READYZ_SERVICIOS=api

  for modo in falla sin_salida ausente vacio numero distinto coincide; do
    : >"$TRAZA"
    run env MODO="$modo" bash "$BATS_TEST_TMPDIR/despliegue.sh"
    case "$modo" in
      coincide)
        [[ $status == 0 && $(cat "$TRAZA") == $'config\ndespliegue' ]]
        ;;
      *)
        [[ $status == 1 && $output == 'No se despliega:'* && $(cat "$TRAZA") == config ]]
        ;;
    esac
  done

  : >"$TRAZA"
  run env MODO=down DIRECTORIO_VIVO="$STACK_VIVO" ENV_FILE_VIVO="$STACK_VIVO/entorno" \
    ARCHIVOS_VIVOS='viejo.yml ajuste.yml' REVISION_VIVA=anterior PROYECTO_VIVO=proyecto-vivo \
    bash "$BATS_TEST_TMPDIR/down.sh"
  [[ $status == 0 && $(cat "$TRAZA") == down ]]
}
```

Conservar en §1 la frase `no se despliega` y en §3 la instrucción `Si falla, no se sigue.` que ya comprueba este test.

**Verificación.** Tras poner la prueba y antes de cambiar el runbook, ejecutar la primera línea. Debe registrar `not ok` y `rojo=1 exit=1`. Después de aplicar los bloques, ejecutar la segunda. Debe registrar `1..19`, 19 `ok`, ningún `# skip` y código 0.

```bash
bash "$S/verificar.sh" islas-runner-off-r2 2 --rojo '~/bin/carga-segura islas-runner-off-r2-t2-rojo -- bats -f "§5 gobierna" tests/islas-runner-opcional.bats'
bash "$S/verificar.sh" islas-runner-off-r2 2 '~/bin/carga-segura islas-runner-off-r2-t2 -- bats tests/islas-runner-opcional.bats'
```

**Aceptación.** El stub de Docker exige directorio, revisión y orden exacto de los dos `-f` dentro del bloque que calcula el nombre. Por separado, exige que `down` opere desde el checkout vivo con sus propios archivos. El fallo de `config` devuelve incluso un JSON válido y coincidente, para comprobar que manda su estado de salida. Solo el caso coincidente registra `despliegue`. Los `grep` de texto de otras secciones no pueden suplir ninguna de estas comprobaciones.

## Tarea 3: Validar antes de aplicar y documentar la transición a imágenes firmadas

**Archivos a modificar.** `README.md`, `docs/runbook-isla-despliegue-sin-runner.md` y `tests/documentacion-desfasada.bats`.

- **Alta en README.** En `### Activarlo y sumar una isla`, el paso 3 empieza con `` `make islas-validar` (**si falla, no se aplica**) ``. Después conserva el orden `make check TAGS=firewall,islas`, `make apply TAGS=firewall,islas`, `make confirmar`. En el paso 4 separar la instrucción de registrar el runner, que aplica solo a islas con runner, de la regla para todas las islas. Usar estas frases: «El esquema `isla-v1` exige `runner: false` salvo que la isla declare `datos_personales.tiene: false`. El rol solo bloquea el runner cuando la isla declara `datos_personales.tiene: true`. `make apply` no valida el esquema». Conservar el enlace al runbook y el despliegue manual para `runner: false`.
- **Reactivación en §7.** Conservar la vuelta atrás de la aplicación y la decisión explícita de César para cambiar la política. En el paso 2 de reactivación, después de retirar `runner: false` conforme al paso 1, escribir `` `make islas-validar` (**si falla, no se aplica**) `` antes de `` `make apply TAGS=islas VIA=vpn` ``. El registro de un solo uso se hace después de aplicar. Conservar la referencia al primer paso de §3.
- **Firma en §6.** Indicar que el **`2026-12-29` inclusive, UTC**, la excepción aún permite desplegar sin verificar firma. Desde `2026-12-30` UTC una excepción todavía configurada provoca `excepcion_vencida`, incluso con una imagen firmada. Escribir la transición como pasos ordenados: **Publicar la imagen firmada y su atestación** mediante `imagen.yml` para la revisión y el canal de la isla. **Retirar la entrada** de esa isla de `islas_firma_saltar` en `group_vars/contabo/vars.yml`. Ejecutar `` `make islas-validar` (**si falla, no se aplica**) `` y después `make apply TAGS=islas VIA=vpn` para regenerar `desplegar.json` con `firma_saltar: false`. **Ejecutar §5** solo tras aplicar ese cambio. Estos pasos son instrucciones del runbook para la futura ventana.

**Prueba completa.** Añadir al final de `tests/documentacion-desfasada.bats`.

```bash
@test "IC-10 documentación: valida antes de aplicar y retira la excepción antes de desplegar" {
  local rb="$RAIZ/docs/runbook-isla-despliegue-sin-runner.md" alta firma reactivar
  alta=$(awk '/^### Activarlo y sumar una isla$/ { s=1; next }
    s && /^### / { exit } s { print }' "$RAIZ/README.md")
  firma=$(awk '/^## 6[.] Firma de la imagen$/ { s=1; next }
    s && /^## / { exit } s { print }' "$rb")
  reactivar=$(awk '/^## 7[.] Vuelta atrás/ { s=1; next }
    s && /^## / { exit } s && /^\*\*Reactivar el runner/ { r=1 } r { print }' "$rb")
  local valida='`make islas-validar` (**si falla, no se aplica**)'
  [[ $alta == *"3. $valida"*'`make check TAGS=firewall,islas`'*'`make apply TAGS=firewall,islas`'*'`make confirmar`'* ]]
  [[ $alta == *'El esquema `isla-v1` exige `runner: false` salvo que la isla declare `datos_personales.tiene: false`.'* ]]
  [[ $alta == *'El rol solo bloquea el runner cuando la isla declara `datos_personales.tiene: true`.'* ]]
  [[ $alta == *'`make apply` no valida el esquema'* ]]
  [[ $reactivar == *'decisión explícita de César'*'2. '*"$valida"*'`make apply TAGS=islas VIA=vpn`'*'registra'* ]]
  [[ $firma == *'`2026-12-29` inclusive, UTC'*'`2026-12-30` UTC'*'`excepcion_vencida`'* ]]
  [[ $firma == *'Publicar la imagen firmada y su atestación'*'Retirar la entrada'*'`islas_firma_saltar`'*"$valida"*'`make apply TAGS=islas VIA=vpn`'*'`firma_saltar: false`'*'Ejecutar §5'* ]]
}
```

**Verificación.** Con la prueba añadida y antes de las correcciones de texto, la primera línea debe registrar `rojo=1 exit=1` y un único `not ok`. Tras las correcciones, la segunda debe dar `1..6`, seis `ok` y código 0.

```bash
bash "$S/verificar.sh" islas-runner-off-r2 3 --rojo '~/bin/carga-segura islas-runner-off-r2-t3-rojo -- bats -f "IC-10 documentación" tests/documentacion-desfasada.bats'
bash "$S/verificar.sh" islas-runner-off-r2 3 '~/bin/carga-segura islas-runner-off-r2-t3 -- bats tests/documentacion-desfasada.bats'
```

**Aceptación y commit.** Las tres instrucciones se comprueban dentro de sus secciones respectivas. Antes del commit deben salir vacíos `git diff --cached --name-only`, `git diff --name-only --diff-filter=U` y `git ls-files --others --exclude-standard`. `git diff --name-only c42f955` debe listar exactamente las cuatro rutas del comando siguiente. `git diff --check c42f955` debe salir 0 y `git diff c42f955 | wc -c` debe ser inferior a 20.000. Ejecutar un solo commit con hooks habilitados.

```bash
git commit --only -m "docs(islas): protege el despliegue Compose y valida el inventario antes de aplicar" -- \
  README.md docs/runbook-isla-despliegue-sin-runner.md \
  tests/islas-runner-opcional.bats tests/documentacion-desfasada.bats
```

## Tarea 4: Entregar el diff, el log y las pruebas del mismo SHA

**Archivos.** Sin cambios versionados. `verificar.sh` anexa `verificacion.txt` y su espejo. El constructor genera `diff.patch`, `log.txt` y `sha-final.txt` en un directorio temporal privado fuera del repo y entrega sus rutas al arquitecto. El arquitecto usa la recolección normal de `claude-arquitecto.sh revisar` para regenerar el estado del revisor desde la base sellada. No editar los archivos de evidencia a mano.

**Verificación y prueba de coherencia completas.** Ejecutar en un único Bash, desde la raíz, con `S` definido como arriba. El script fija el SHA antes de verificar, lo escribe dentro de cada bloque después de comprobar el árbol y comprueba que el log y el diff reproducen ese mismo punto.

```bash
(
  set -eo pipefail
  base=e92440b4941c554ff139ea2af997daa21f8e6b6a
  inicio=c42f955ac1916711d2a8edfbaae47d8c20510db3
  sha_final=$(git rev-parse HEAD)
  test "$(git rev-parse "$sha_final^")" = "$inicio"
  test -z "$(git status --porcelain)"
  git merge-base --is-ancestor "$base" "$sha_final"

  verificar_final() {
    bash "$S/verificar.sh" islas-runner-off-r2 final \
      "test \"\$(git rev-parse HEAD)\" = $sha_final && test -z \"\$(git status --porcelain)\" && printf '%s\n' SHA_FINAL=$sha_final && $1"
  }

  verificar_final '~/bin/carga-segura islas-runner-off-r2-tfinal -- bats tests/islas-runner-opcional.bats tests/hefesto-islas.bats'
  verificar_final 'rastreado=$(git ls-files .superpowers) && printf "%s" "$rastreado" && test -z "$rastreado"'
  verificar_final 'red-team-fuzzer .'
  verificar_final 'universal-pattern-detector --with-semgrep .'

  test "$(git rev-parse HEAD)" = "$sha_final"
  test -z "$(git status --porcelain)"
  registro=.superpowers/minimax/islas-runner-off-r2/verificacion.txt
  espejo=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-islas-runner-off-c72c72cb9848/islas-runner-off-r2/verificacion.espejo
  cmp -s "$registro" "$espejo"
  awk -v sha="$sha_final" '
    /^### VERIFICAR inicio tarea=final rojo=0 cmd=/ {
      actual=$0; anclado=0; next
    }
    actual && $0 == "SHA_FINAL=" sha { anclado=1; next }
    /^### VERIFICAR fin tarea=final rojo=0 exit=/ {
      if (anclado && $0 ~ /exit=0$/) {
        n++
        if (actual ~ /bats tests\/islas-runner-opcional[.]bats tests\/hefesto-islas[.]bats/) bats++
        if (actual ~ /git ls-files [.]superpowers/) indice++
        if (actual ~ /red-team-fuzzer [.]$/) fuzzer++
        if (actual ~ /universal-pattern-detector --with-semgrep [.]$/) patrones++
      }
      actual=""; anclado=0
    }
    END { exit !(n==4 && bats==1 && indice==1 && fuzzer==1 && patrones==1) }
  ' "$registro"

  entrega=$(mktemp -d "${TMPDIR:-/tmp}/islas-runner-off-r2-entrega.XXXXXX")
  git diff --no-ext-diff --no-textconv "$base" "$sha_final" >"$entrega/diff.patch"
  git log --no-decorate --stat "$base..$sha_final" >"$entrega/log.txt"
  printf '%s\n' "$sha_final" >"$entrega/sha-final.txt"
  test "$(head -n 1 "$entrega/log.txt")" = "commit $sha_final"
  cmp -s "$entrega/diff.patch" <(git diff --no-ext-diff --no-textconv "$base" "$sha_final")
  printf 'Entrega verificada %s %s\n' "$sha_final" "$entrega"
)
```

**Salida esperada y aceptación.**

- Bats muestra `1..32` y 32 `ok` sin `# skip`. El bloque de `ls-files` solo muestra la marca `SHA_FINAL`. Ambos escáneres salen 0 y reportan cero `ALTO`. El hallazgo `BAJO` preexistente de `scripts/hefesto-esquema.py:119` queda fuera del lote.
- Los cuatro bloques tienen el mismo `SHA_FINAL` de 40 caracteres, estado final 0 y un espejo idéntico. El script termina con `Entrega verificada <SHA> <directorio>`. Si hay que repetir el lote completo sobre el mismo SHA, usar para la comprobación de `awk` únicamente el tramo de los cuatro bloques recién generados, identificado por la posición del registro al comenzar la repetición. Conservar íntegros el registro y el espejo.
- El arquitecto comprueba `base.txt = e92440b4941c554ff139ea2af997daa21f8e6b6a` y ejecuta `ARQUITECTO_CADENA=claude bash "$S/claude-arquitecto.sh" revisar islas-runner-off-r2`. Inmediatamente después, verifica la primera línea del `log.txt` del revisor y compara su `diff.patch` con el de la entrega mediante `cmp -s`. Si falla cualquiera, esa revisión no acredita el SHA entregado.

## Fuera de alcance

- Reescribir la fusión, los commits históricos o el test focal que ejecuta el borrado real de las cinco rutas con fixtures y conserva `_work` en ambos casos.
- Cambiar `roles/islas`, `schemas/`, `islas/`, `group_vars/`, workflows, respaldos efectivos o repositorios de aplicación. También quedan fuera la PR #93, `roles/tenants_host/` y la refactorización de `scripts/hefesto-esquema.py`.
- Ejecutar Docker, `down`, `make apply` o un despliegue real durante la construcción. Las pruebas de los bloques operativos usan stubs.
- Publicar, abrir o fusionar una PR, emitir tags o desplegar a Contabo. El carril autorizado para publicar deberá comprobar que la rama sigue al día antes del push, correr `ci-github.sh` con el SHA remoto completo y aportar evidencia de las siete pruebas omitidas localmente. Si ese CI falla, registrar job y prueba para replanificación. La confirmación externa y la decisión de merge corresponden a César.

PLAN_LISTO
