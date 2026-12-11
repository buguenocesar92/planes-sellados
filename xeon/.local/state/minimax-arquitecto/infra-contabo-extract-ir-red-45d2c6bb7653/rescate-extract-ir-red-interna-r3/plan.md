## Diagnóstico

El punto de partida es `714a633b5931ec00b85d7d8746960df731c3cbcb`. La entrega es un parche sobre ese commit. Las tareas 1, 2 y 5 ya están implementadas. De las tareas 3 y 4 quedan pendientes el transporte de diagnósticos y rutas, y la comprobación de alias visibles desde el cliente.

- El esquema y el rol ya validan el bloque opcional `red_interna`. El rol lo incorpora al `desplegar.json` existente, con la ruta de secretos y el UID/GID del token. El vigía ya reconoce la etapa `red_interna`. [isla-v1.schema.json:333](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/schemas/isla-v1.schema.json:333), [validar.yml:162](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/tasks/validar.yml:162), [desplegar.json.j2:20](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/templates/desplegar.json.j2:20), [islas-vigia:97](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/islas-vigia:97).
- **Revisión 3.1 [REPETIDO].** En el commit de partida, `secretos_faltan` separa rutas por LF y mezcla diagnósticos de tres tipos. El consumidor borra cualquier línea que coincida con `@imagen` o con un `@red` permitido, incluso si proviene del nombre de un archivo. El paso `f` codifica orígenes con base64, pero `$(…)` elimina el LF final tanto al decodificar como al capturar `realpath`. Durante la lectura apareció una edición local en este mismo bloque que empieza a separar motivos y a cambiar la decodificación. Sigue en curso y no pertenece al SHA revisado. [isla-desplegar:315](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:315), [isla-desplegar:350](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:350), [isla-desplegar:479](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:479).
- **Revisión 3.2.** `alias_tercero` revisa campos explícitos y enlaces de terceros. Le faltan la clave de servicio que Compose registra como alias de red y los enlaces de `worker-rescate`. La comprobación anterior de `tercer_servicio` ya usa el nombre físico de la red. [isla-desplegar:227](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:227), [isla-desplegar:250](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:250), [referencia de servicios de Docker Compose](https://docs.docker.com/reference/compose-file/services/).
- La revisión 1 ya tiene regresiones para la red física, mayúsculas en alias y `extra_hosts`, binds adicionales del cliente, límites y healthcheck, y el centinela del entorno interpolado. También se cubren enlaces de `secrets` y `configs` de nivel superior y el ancestro `/`. Conservarlas. [isla-red-interna-def.bats:11](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:11), [isla-red-interna-def.bats:222](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:222), [isla-red-interna-def.bats:298](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:298), [isla-red-interna-def.bats:338](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:338).
- **Revisiones 2, 3.3 [REPETIDO] y 3.4.** El último bloque local registra las 17 pruebas actuales de la tarea 4 y lint. Las salidas de los dos escáneres pertenecen al bloque anterior. La línea de paridad disponible en el último bloque es un salto local. El workflow `CI` instala Compose `5.5.1` y llama a `make test`. La paridad hace `skip` fuera de `CI=true`, y falla si falta Compose en CI. [verificacion.txt:623](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt:623), [verificacion.txt:665](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt:665), [verificacion.txt:693](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt:693), [ci.yml:34](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.github/workflows/ci.yml:34), [ci.yml:136](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.github/workflows/ci.yml:136), [isla-red-interna-abc.bats:158](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-abc.bats:158).
- El merge local `e92440b` identifica al PR #85 y tiene como segundo padre `de7b949`. Su evidencia histórica corresponde a un commit anterior a `714a633`. Los recuentos Bats y las referencias anteriores se comprobaron localmente. La consulta remota con `gh` se detuvo por falta de autenticación.

## Patrones de diseño (Refactoring Guru)

**No**. El candado conserva una secuencia fija de validaciones con un primer motivo de fallo y un único consumidor.

## Cambios al plan

- Se conservan los criterios de aceptación originales. Para tareas cumplidas, el archivo Bats citado contiene el test completo que se reutiliza. Para cambios pendientes, se incluyen los cuerpos completos de los tests nuevos o reemplazados.
- El tamaño se mide desde `714a633`. La base histórica `34b4040` se usa para los escáneres del carril. Los cambios heredados identificados en `anexo-revision-3-previa.md` quedan fuera del parche. Conserva el historial y el registro anterior.
- Trabaja en un checkout limpio de `714a633` si la edición local observada sigue presente. Conserva esa edición en su checkout. Usa los hooks del repo para los commits, con `make hooks && test "$(git config --get core.hooksPath)" = .githooks` antes del primero.
- La evidencia remota añade una ejecución `workflow_dispatch` del SHA exacto. Los tres checks obligatorios del PR siguen siendo requisito. El checkout normal de un evento `pull_request` puede probar el commit de merge de GitHub. [Eventos de GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request).

## Tarea 1: Conservar la validación del bloque por isla

**Archivos exactos.** `schemas/isla-v1.schema.json`, `roles/islas/tasks/validar.yml`, `tests/islas-red-interna-validar.bats`. Ediciones pendientes: ninguna.

**Contrato y test completo.** Usa los cinco `@test` de `tests/islas-red-interna-validar.bats` con sus helpers actuales. Deben conservar el bloque opcional, claves exactas, par de servicios y referencia al consumidor `extract-ir-cliente` con UID `10001`, GID `10010` y modo `0440`. Las formas inválidas deben fallar identificando la isla y omitir los valores rechazados.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1 -- \
  env CI=false bats --formatter tap \
  tests/islas-red-interna-validar.bats tests/hefesto-esquemas.bats
```

**Aceptación.** Exit `0`, cabecera `1..27`, 27 `ok` sin saltos.

## Tarea 2: Conservar la configuración renderizada, el vigía y los respaldos

**Archivos exactos.** `roles/islas/templates/desplegar.json.j2`, `roles/islas/tasks/secretos-archivo.yml`, `roles/islas/defaults/main.yml`, `roles/islas/files/islas-vigia`, `tests/islas-red-interna-infra.bats`. Ediciones pendientes: ninguna.

**Contrato y test completo.** Usa los diez `@test` completos de `tests/islas-red-interna-infra.bats`. Verifican que el `desplegar.json` siga en la ruta y tarea existentes con `root:isla` y `0640`, que `red_interna` aparezca solo cuando se declara, que el UID/GID sea el derivado del consumidor y que el vigía acepte la etapa. Conserva el `copy` atómico, la carpeta `0751` del consumidor `0440`, `0750` para los demás consumidores y la exclusión de la carpeta de secretos de todos los repositorios restic.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2 -- \
  env CI=false bats --formatter tap \
  tests/islas-red-interna-infra.bats tests/islas-desplegar-rol.bats
```

**Aceptación.** Exit `0`, cabecera `1..18`, 18 `ok` sin saltos.

## Tarea 3: Separar diagnósticos y preservar rutas completas [REPETIDO]

**Modificar únicamente** `roles/islas/files/isla-desplegar` y `tests/isla-red-interna-def.bats`. Conservar `tests/fixtures/extract-ir/`, `tests/red-interna.bash`, `tests/isla-red-interna-abc.bats`, `.ansible-lint` y `.yamllint`.

**TDD.** Sustituye los dos `@test` que empiezan en las líneas 316 y 327 del commit de partida por estos dos. Ejecuta primero el filtro `^red_interna rutas:` sobre `714a633` con los tests sustituidos. Debe salir `1` con ambos `not ok`.

```bash
@test "red_interna rutas: un enlace con LF interior o final se comprueba con su nombre completo" {
  local nombre enlace json
  for nombre in $'x\ny' $'x\n'; do
    preparar_red
    enlace="$ISLA_PROYECTO_DIR/$nombre"
    ln -sfn -- "$SECRETOS/extract-ir-cliente" "$enlace"
    json=$(jq -cn --arg ruta "$enlace" '$ruta')
    config_de extract-ir-ok \
      ".services.otro = {image: \"x\", volumes: [{type: \"bind\", source: $json, target: \"/m\", read_only: true}]}"
    run "$D" v2
    afirmar_fallo token_otro_servicio
  done
}

@test "red_interna rutas: un secreto se comprueba entero y su nombre no cambia la etapa" {
  local sufijo base ruta json
  for sufijo in '@red alias_tercero' '@imagen app'; do
    preparar_red
    base="$BATS_TEST_TMPDIR/consumidor/archivo"
    ruta="$base"$'\n'"$sufijo"
    mkdir -p -- "${base%/*}"
    printf x >"$base"
    json=$(jq -cn --arg ruta "$ruta" '$ruta')
    config_de extract-ir-ok ".secrets.prueba = {file: $json}"
    run --separate-stderr "$D" v2
    [ "$status" -eq 1 ]
    [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v2 etapa=secretos faltan=$(printf '%q' "consumidor/archivo"$'\n'"$sufijo")" ]
    [ -z "$stderr" ]
    [ -z "$(llamadas pull)" ]
    [ -z "$(llamadas up)" ]
    [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v1 ]
    [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=secretos" ]

    printf x >"$ruta"
    run "$D" v2
    afirmar_ok
  done
}
```

**Implementación.**

1. Sustituye `secretos_faltan` por `inspeccionar_compose`. Llámala directamente en el shell que despliega, con `if ! inspeccionar_compose; then` y el cuerpo existente de `etapa=config` para errores. Inicializa `imagenes=''`, `redmotivo=''` y `faltantes=()` justo antes de la llamada. La función asigna esas tres variables y devuelve `0` al completar la inspección. Su stdout queda vacío. `faltantes` es un array Bash de nombres acortados y aptos para imprimir, `imagenes` es la lista separada por comas, y `redmotivo` contiene un solo código fijo o la cadena vacía.
2. Conserva una sola llamada a `compose "$etiqueta" config --format json`. Mantén `cfg` local. Comprueba con `jq -e 'type == "object"'` que la entrada es un objeto. Envía a `/dev/null` el stderr de Compose y de cada `jq` que procesa `cfg` o `RED`. Con la firma exigida, conserva `unique` y la selección actual de servicios vigilados, incluido smoke si corresponde. Sustituye el emisor `@imagen` por este filtro capturado directamente en `imagenes`:

   ```jq
   . as $c |
   [$ARGS.positional | unique[] | select(($c.services[.].image // "") != $img)] |
   join(",")
   ```

3. Para `archivos`, `fuentes_terceros` y `fuentes_par`, conserva base64 **por registro**, con una única conversión al final de cada extracción. En `archivos`, extrae `(.secrets // {})[] | .file // empty`. En los otros dos conserva las selecciones del commit de partida. Sustituye la conversión final a base64 en las tres extracciones por:

   ```jq
   if type != "string" then error("ruta invalida")
   elif contains("\u0000") then error("ruta invalida")
   elif length == 0 then empty
   else @base64 end
   ```

   En la validación de `RED` de la línea 431 añade `and (contains("\u0000") | not)` dentro del filtro de `.secretos`. En cada bucle lee **solo la línea codificada**. Comprueba primero el estado de la decodificación, y quita el centinela después. Para el paso `f` conserva también los bytes de la salida de `realpath`:

   ```bash
   [[ -n $b64 ]] || continue
   src=$(printf '%s' "$b64" | base64 -d 2>/dev/null && printf '.') || return 1
   src=${src%.}

   # Solo en los bucles del paso f.
   r=$(realpath -m -- "$src" 2>/dev/null && printf '.') || return 1
   r=${r%$'\n.'}
   r=${r%/}
   ```

   Captura `t` con la misma forma `realpath -m … && printf '.'` y quita exactamente `$'\n.'`. Conserva la comparación `[[ $t == "$r" || $t == "$r"/* ]]`, incluido el caso de `/`. En el bucle de `archivos`, aplica `[[ -s $src ]]` a la ruta decodificada antes de acortarla. Solo para los faltantes, usa exactamente:

   ```bash
   nombre=${src#"${src%/*/*}/"}
   if [[ $nombre == *[[:cntrl:]]* ]]; then
     printf -v nombre '%q' "$nombre"
   fi
   faltantes+=("$nombre")
   ```

4. Asigna el resultado de `CANDADO_JQ` a `redmotivo`. Si `RED == null` y el resultado es `sin_bloque`, vacíalo. Ejecuta el paso `f` cuando `RED != null` y `redmotivo` está vacío. Conserva el orden de los motivos: terceros, montajes del par, archivo del token. Asigna `token_archivo_invalido` únicamente si todavía no hay motivo. Conserva los chequeos de tipo, enlace, tamaño, UID/GID y modos del archivo y la carpeta. Usa la lista `motivos_red` únicamente sobre `redmotivo` con `[[ -z $redmotivo || $redmotivo =~ ^($motivos_red)$ ]] || return 1`. Elimina la generación y el parseo de `@red` y `@imagen`, incluido cualquier archivo auxiliar introducido por el intento local.
5. Conserva la prioridad del consumidor `config` → imagen `configuracion` → `secretos` → `red_interna`. En el bloque `secretos` usa `if ((${#faltantes[@]})); then` y forma la lista con `printf '%s\n' "${faltantes[@]}" | sort -u | paste -sd, -`. Preserva las líneas públicas y las alertas existentes. Mantén ambas comprobaciones antes de firma, `pull` y `up`. Los errores internos de extracción, decodificación o resolución salen por `config`.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3 -- bash -c '
  set -e
  export CI=false
  bats --formatter tap --filter "^red_interna rutas:" tests/isla-red-interna-def.bats
  bats --formatter tap tests/isla-red-interna-abc.bats tests/isla-desplegar.bats \
    tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats
  shellcheck -x roles/islas/files/isla-desplegar
'
```

**Aceptación.** El filtro da `1..2` y dos `ok`. La segunda corrida da `1..59` y exit `0`, con un solo `# skip`, el de paridad local. La base de diez fixtures sigue pasando la comparación de hashes. Un nombre que contiene LF conserva su identidad hasta `-s` y `realpath`. Un secreto faltante con nombre ordinario conserva el formato `consumidor/archivo`; los caracteres de control se escapan en una sola línea. Los casos rechazados conservan `v1` y la etapa correcta.

## Tarea 4: Comprobar los alias efectivos del cliente

**Modificar únicamente** `roles/islas/files/isla-desplegar` y `tests/isla-red-interna-def.bats`.

**TDD.** Añade estos dos `@test` completos después de los dos de la tarea 3. El filtro `^red_interna alias efectivo:` debe dar dos `not ok` antes de cambiar `CANDADO_JQ`.

```bash
@test "red_interna alias efectivo: la clave de servicio coincide en una red física compartida" {
  preparar_red
  config_de extract-ir-ok '
    .networks.front = {name: "calify_front"} |
    .networks.otro_nombre = {name: "calify_front"} |
    .services["worker-rescate"].networks.front = null |
    .services["Extract-Ir"] = {image: "x", networks: {otro_nombre: null}}'
  run "$D" v2
  afirmar_fallo alias_tercero

  preparar_red
  config_de extract-ir-ok '
    .networks.aislada = {name: "calify_aislada"} |
    .services["Extract-Ir"] = {image: "x", networks: {aislada: null}}'
  run "$D" v2
  afirmar_ok
}

@test "red_interna alias efectivo: distingue el enlace interno legítimo de enlaces que redirigen al cliente" {
  local mutacion
  for mutacion in \
    '.links = ["otro:EXTRACT-IR"]' \
    '.external_links = ["otro:Extract-Ir"]' \
    '.external_links = ["extract-ir"]'; do
    preparar_red
    config_de extract-ir-ok \
      ".services.otro = {image: \"x\", networks: {front: null}} |
       .networks.front = {name: \"calify_front\"} |
       .services[\"worker-rescate\"].networks.front = null |
       .services[\"worker-rescate\"] |= ($mutacion)"
    run "$D" v2
    afirmar_fallo alias_tercero
  done

  for mutacion in '.links = ["extract-ir"]' '.links = ["extract-ir:Extract-Ir"]'; do
    preparar_red
    config_de extract-ir-ok ".services[\"worker-rescate\"] |= ($mutacion)"
    run "$D" v2
    afirmar_ok
  done
}
```

**Implementación.** Dentro del ámbito de `clave_efectiva($k)`, antes de `first(...)`, añade:

```jq
def redes_dns:
  if .network_mode == "none" then []
  elif .networks == null then ["default"]
  else redes end | map(clave_efectiva(.));

def enlaces_cliente:
  if type == "array" then
    .[] | split(":") | {destino: .[0], alias: (.[1] // .[0])}
  elif type == "object" then
    to_entries[] | {destino: .key, alias: (.value // .key)}
  else empty end;
```

Inmediatamente después de esas definiciones y antes de `first(...)`, liga `| ($s[$CLI] | redes_dns) as $redes_cliente`. Mantén los dos predicados que ya están en el caso `alias_tercero`. En ese mismo caso añade exactamente estos tres operandos `or`, antes de `"alias_tercero"`:

```jq
or any($s | to_entries[] | select(.key != $SRV);
  ((.key | ascii_downcase) == $SRV) and
  any(.value | redes_dns[]; . as $fisica | ($redes_cliente | index($fisica)) != null))
or any($s[$CLI].links | enlaces_cliente;
  ((.alias | tostring | ascii_downcase) == $SRV) and .destino != $SRV)
or any($s[$CLI].external_links | enlaces_cliente;
  (.alias | tostring | ascii_downcase) == $SRV)
```

Compara el alias con `ascii_downcase`. Compara el destino de un `link` interno con la clave exacta del servicio. Un destino de `external_links` se resuelve fuera del conjunto de servicios del Compose y un alias `extract-ir` allí falla. Conserva la precedencia de `tercer_servicio` y el resto del contrato.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4 -- bash -c '
  set -e
  export CI=false
  bats --formatter tap --filter "^red_interna alias efectivo:" tests/isla-red-interna-def.bats
  bats --formatter tap tests/isla-red-interna-def.bats
  shellcheck -x roles/islas/files/isla-desplegar
'
```

**Aceptación.** Dos `ok` en el filtro y `1..19` con 19 `ok` en el archivo completo, todos sin saltos. Los alias de terceros y los enlaces del cliente a otros destinos fallan con `alias_tercero` antes de `pull` y `up`. Ambos enlaces legítimos pasan. Las regresiones existentes de confidencialidad, límites y healthcheck, ancestros, red física y permisos siguen verdes.

## Tarea 5: Conservar la plantilla y la documentación de rotación

**Archivos exactos.** `docs/plantillas/isla/extract-ir.compose.yml`, `docs/rotacion-secretos.md`, `README.md`, `docs/runbook-isla-calify.md`, `tests/extract-ir-plantilla.bats`. Ediciones pendientes: ninguna.

**Contrato y test completo.** Usa los ocho `@test` completos de `tests/extract-ir-plantilla.bats`. La plantilla conserva la estructura del fixture válido y pasa por el mismo candado. La documentación mantiene la rotación por reemplazo atómico dentro del directorio montado, visible sin reinicio, y el runbook nombra la etapa. Ninguna isla real declara el bloque.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5 -- \
  env CI=false bats --formatter tap tests/extract-ir-plantilla.bats
```

**Aceptación.** Exit `0`, `1..8` y ocho `ok` sin saltos.

## Tarea 6: Registrar la verificación local del SHA final

**Modificar únicamente el registro ignorado** `.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt`, mediante anexado. Usa un archivo temporal para el bloque nuevo. El registro queda fuera del commit.

**Prueba y comando completos.** Corre el bloque desde el checkout limpio, después de commitear las tareas 3 y 4. `SHA_REV` es el resultado de `git rev-parse HEAD` tomado en ese momento. Antes de ejecutar, comprueba que el registro anterior tenga un fin por cada `VERIFICAR inicio`. Si hay una entrada abierta, escribe `bloqueo.md` en el mismo directorio y detén el anexado, como exige el plan anterior.

```bash
export SHA_REV="$(git rev-parse HEAD)"
export BASE_CARRIL=34b4040e5a94d1b3aaa9fee26adb8c31bd22317e
~/bin/carga-segura rescate-extract-ir-red-interna-r3-final -- bash -s <<'BASH'
set -uo pipefail
export CI=false
inicio=714a633b5931ec00b85d7d8746960df731c3cbcb
test "$(git rev-parse HEAD)" = "$SHA_REV" || exit 1
git diff --quiet && git diff --cached --quiet || exit 1
test "$(git diff --name-only "$inicio" "$SHA_REV")" = "$(printf '%s\n' roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats)" || exit 1
test "$(git diff --no-ext-diff "$inicio" "$SHA_REV" | wc -c)" -lt 20000 || exit 1
git diff --check "$inicio" "$SHA_REV" || exit 1
printf '### VERIFICAR inicio tarea=final sha=%s\n' "$SHA_REV"

total=0
paso() {
  local nombre=$1 rc=0
  shift
  printf '### %s sha=%s\n' "$nombre" "$SHA_REV"
  "$@" || rc=$?
  printf '%s exit=%s sha=%s\n' "$nombre" "$rc" "$SHA_REV"
  if ((rc != 0)); then total=1; fi
}
escaner() {
  "$@" 2>&1 | awk '
    /^Hallazgos: [0-9]+ ALTO, [0-9]+ MEDIO(, [0-9]+ BAJO)?$/ {print; n++}
    END {if (n != 1) exit 1}
  '
  local -a rc=("${PIPESTATUS[@]}")
  printf 'scanner_exit=%s\n' "${rc[0]}"
  if ((rc[0] != 0)); then return "${rc[0]}"; fi
  return "${rc[1]}"
}
paso tarea4 bats --formatter tap tests/isla-red-interna-def.bats
paso suite bats --formatter tap \
  tests/islas-red-interna-validar.bats tests/hefesto-esquemas.bats \
  tests/islas-red-interna-infra.bats tests/isla-red-interna-abc.bats \
  tests/extract-ir-plantilla.bats tests/isla-desplegar.bats \
  tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats \
  tests/islas-desplegar-rol.bats
paso red-team-fuzzer escaner red-team-fuzzer --base "$BASE_CARRIL" .
paso universal-pattern-detector escaner \
  universal-pattern-detector --base "$BASE_CARRIL" --with-semgrep .
paso yamllint yamllint -s .
paso ansible-lint ansible-lint
paso shellcheck make shellcheck
paso shellcheck-despliegue shellcheck -x roles/islas/files/isla-desplegar
paso shellcheck-ayudante shellcheck tests/red-interna.bash
test "$(git rev-parse HEAD)" = "$SHA_REV" || total=1
printf '### VERIFICAR fin tarea=final sha=%s exit=%s\n' "$SHA_REV" "$total"
exit "$total"
BASH
```

Antes de los escáneres, comprueba por **nombres solamente** que `git diff --name-only "$BASE_CARRIL" "$SHA_REV"` enumere los archivos del carril y que `git ls-files --others --exclude-standard` no aporte rutas para escanear. Si el checkout tiene archivos locales ajenos, usa el checkout limpio. El filtro publica el resumen real de cada escáner y su código de retorno, sin imprimir fragmentos de hallazgos. Si hay una interrupción, anota el retorno del lanzador, conserva el archivo temporal y repite la verificación completa del mismo SHA cuando haya cupo.

**Aceptación.** El bloque nuevo identifica un único SHA. Debe incluir `1..19` con 19 `ok` en `tarea4`, `1..110` en `suite` con el único salto de paridad local, ambas líneas `Hallazgos:`, ambos `scanner_exit=0`, los cinco lints en `0` y `VERIFICAR fin ... exit=0`. El parche medido contra `714a633` toca dos archivos y pesa menos de 20 000 bytes. Anexa el bloque completo después de revisar estas condiciones.

## Tarea 7: Acreditar los tres jobs y la paridad real para el mismo SHA [REPETIDO]

**Modificar únicamente** `.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt`, mediante anexado. Esta tarea corresponde al arquitecto. El constructor entrega el SHA local de la tarea 6.

1. Publica la rama candidata y usa un PR abierto cuyo `headRefOid` sea `SHA_REV`. Si hace falta abrir el PR de corrección, aplica la regla de base del plan anterior: PR #66 fusionado → `main`; en caso contrario → `feature/hefesto-desplegar`. El PR #85 es histórico. Obtén `PR_NUM` del PR candidato y `RAMA` de su `headRefName`.
2. Espera que el PR tenga los tres checks obligatorios en `pass`. Para obtener evidencia de ejecución sobre el commit exacto, comprueba la punta de `RAMA` y lanza el workflow existente:

   ```bash
   repo=Hefesto-spa/infra-contabo
   test "$(gh pr view "$PR_NUM" -R "$repo" --json headRefOid -q .headRefOid)" = "$SHA_REV"
   test "$(git ls-remote --exit-code origin "refs/heads/$RAMA" | cut -f1)" = "$SHA_REV"
   gh workflow run ci.yml -R "$repo" --ref "$RAMA"
   gh run list -R "$repo" --workflow ci.yml --event workflow_dispatch --commit "$SHA_REV" \
     --json databaseId,headSha,headBranch,status,conclusion,url
   ```

   Usa el ID de la ejecución recién lanzada que tenga exactamente `headSha == SHA_REV` y `headBranch == RAMA`. Si todavía no aparece, vuelve a consultar la lista. Define `RUN_ID` con ese ID y espera con `gh run watch "$RUN_ID" -R "$repo" --interval 30 --exit-status`. Un rerun exige capturar de nuevo el intento y los IDs de jobs.
3. Usa esta función para extraer **exactamente una** línea TAP de paridad aprobada. Prueba el filtro en local con las muestras siguientes antes de consultar el log. Las salidas esperadas son un `ok 123 ...` y `exit 1` para cada muestra rechazada.

   ```bash
   paridad_tap() {
     awk '
       {
         sub(/\r$/, "")
         if (match($0, /(^|[[:space:]])(not )?ok [0-9]+ paridad \(solo CI\): /)) {
           linea = substr($0, RSTART)
           sub(/^[[:space:]]+/, "", linea)
           n++
           if (linea ~ /^ok [0-9]+ paridad \(solo CI\): el motivo sobre renderizar_fixture es el de docker compose config real, fixture por fixture$/)
             valida = linea
         }
       }
       END {
         if (n != 1 || valida == "") exit 1
         print valida
       }'
   }

   titulo='paridad (solo CI): el motivo sobre renderizar_fixture es el de docker compose config real, fixture por fixture'
   printf 'Tests (bats)\tCorrer los tests (make test)\t2026-12-11T00:00:00Z ok 123 %s\n' "$titulo" | paridad_tap
   for caso in "ok 123 $titulo # skip solo CI" "not ok 123 $titulo" 'ok 123 otra prueba'; do
     if printf '%s\n' "$caso" | paridad_tap; then exit 1; fi
   done
   ```

4. Con `paridad_tap` definida en ese mismo Bash, ejecuta el siguiente bloque con `set -euo pipefail` y captura su salida en un temporal. Añade la salida al registro solo si el bloque sale `0`.

   ```bash
   set -euo pipefail
   repo=Hefesto-spa/infra-contabo
   requeridos='["Tests (bats)","Lint (yamllint, ansible-lint, shellcheck)","Secretos (gitleaks)"]'
   test "$(git rev-parse HEAD)" = "$SHA_REV"
   test "$(gh pr view "$PR_NUM" -R "$repo" --json headRefOid -q .headRefOid)" = "$SHA_REV"
   checks=$(gh pr checks "$PR_NUM" -R "$repo" --json name,bucket,link)
   jq -e --argjson req "$requeridos" '
     . as $c | all($c[]; .bucket == "pass" or .bucket == "skipping") and
     all($req[]; . as $n | [$c[] | select(.name == $n) | .bucket] == ["pass"])
   ' <<<"$checks" >/dev/null

   datos=$(gh run view "$RUN_ID" -R "$repo" --json attempt,headSha,event,conclusion,jobs,url)
   jq -e --arg sha "$SHA_REV" --argjson req "$requeridos" '
     . as $r |
     .headSha == $sha and .event == "workflow_dispatch" and .conclusion == "success" and
     all($req[]; . as $n |
       [$r.jobs[] | select(.name == $n) | .conclusion] == ["success"])
   ' <<<"$datos" >/dev/null
   intento=$(jq -er '.attempt' <<<"$datos")
   job=$(jq -er '.jobs[] | select(.name == "Tests (bats)") | .databaseId' <<<"$datos")
   linea=$(gh run view "$RUN_ID" -R "$repo" --attempt "$intento" --job "$job" --log | paridad_tap)
   test "$(gh run view "$RUN_ID" -R "$repo" --json attempt -q .attempt)" = "$intento"
   test "$(gh pr view "$PR_NUM" -R "$repo" --json headRefOid -q .headRefOid)" = "$SHA_REV"
   printf 'sha=%s pr=%s run=%s intento=%s job_bats=%s\n' "$SHA_REV" "$PR_NUM" "$RUN_ID" "$intento" "$job"
   jq -r --argjson req "$requeridos" '.[] | select(.name as $n | $req | index($n)) | [.name,.bucket,.link] | @tsv' <<<"$checks"
   jq -r '.url, (.jobs[] | [.name,.conclusion,.url] | @tsv)' <<<"$datos"
   printf '%s\n' "$linea"
   ```

**Aceptación.** El mismo SHA figura en el bloque local, la cabecera remota y el PR candidato. Quedan registrados los tres `pass` del PR, los tres `success` de la ejecución exacta, sus URLs, el ID del job `Tests (bats)` y una sola línea `ok N paridad (solo CI): … fixture por fixture` de su log. `# skip`, log expirado, job incompleto, SHA distinto o error de acceso dejan la tarea abierta. Si el log remoto muestra `not ok`, conserva el run y el fixture que falló y devuelve ese fallo al arquitecto antes de sellar.

## Fuera de alcance

- Cambiar los fixtures compartidos o sus hashes, el workflow `ci.yml`, `Makefile`, `tests/ayudante.bash`, el compose real de la app o el adaptador PHP en hefesto-scaffold.
- Activar `red_interna` en islas reales o ejemplos. Cambiar la firma, smoke, canales, GHCR, roles de respaldos, o la ruta, dueño y modo del `desplegar.json`.
- Revertir cambios heredados de otros carriles. Rigen el diff incremental desde `714a633` y el re-sellado histórico documentado.
- Ejecutar Docker real en local para este carril. En la paridad remota solo se usan `docker compose version` y `docker compose config --format json`. Quedan fuera los despliegues y aplicaciones del rol.
- Publicación remota por el constructor, cambio de cupos `CARGA_MAX_*`, modificación del historial de evidencia, lectura de credenciales o llaves, descifrado de SOPS y publicación de valores de secretos.

PLAN_LISTO
## Diagnóstico

El punto de partida es `714a633b5931ec00b85d7d8746960df731c3cbcb`. La entrega es un parche sobre ese commit. Las tareas 1, 2 y 5 ya están implementadas. De las tareas 3 y 4 quedan pendientes el transporte de diagnósticos y rutas, y la comprobación de alias visibles desde el cliente.

- El esquema y el rol ya validan el bloque opcional `red_interna`. El rol lo incorpora al `desplegar.json` existente, con la ruta de secretos y el UID/GID del token. El vigía ya reconoce la etapa `red_interna`. [isla-v1.schema.json:333](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/schemas/isla-v1.schema.json:333), [validar.yml:162](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/tasks/validar.yml:162), [desplegar.json.j2:20](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/templates/desplegar.json.j2:20), [islas-vigia:97](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/islas-vigia:97).
- **Revisión 3.1 [REPETIDO].** En el commit de partida, `secretos_faltan` separa rutas por LF y mezcla diagnósticos de tres tipos. El consumidor borra cualquier línea que coincida con `@imagen` o con un `@red` permitido, incluso si proviene del nombre de un archivo. El paso `f` codifica orígenes con base64, pero `$(…)` elimina el LF final tanto al decodificar como al capturar `realpath`. Durante la lectura apareció una edición local en este mismo bloque que empieza a separar motivos y a cambiar la decodificación. Sigue en curso y no pertenece al SHA revisado. [isla-desplegar:315](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:315), [isla-desplegar:350](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:350), [isla-desplegar:479](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:479).
- **Revisión 3.2.** `alias_tercero` revisa campos explícitos y enlaces de terceros. Le faltan la clave de servicio que Compose registra como alias de red y los enlaces de `worker-rescate`. La comprobación anterior de `tercer_servicio` ya usa el nombre físico de la red. [isla-desplegar:227](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:227), [isla-desplegar:250](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/roles/islas/files/isla-desplegar:250), [referencia de servicios de Docker Compose](https://docs.docker.com/reference/compose-file/services/).
- La revisión 1 ya tiene regresiones para la red física, mayúsculas en alias y `extra_hosts`, binds adicionales del cliente, límites y healthcheck, y el centinela del entorno interpolado. También se cubren enlaces de `secrets` y `configs` de nivel superior y el ancestro `/`. Conservarlas. [isla-red-interna-def.bats:11](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:11), [isla-red-interna-def.bats:222](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:222), [isla-red-interna-def.bats:298](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:298), [isla-red-interna-def.bats:338](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-def.bats:338).
- **Revisiones 2, 3.3 [REPETIDO] y 3.4.** El último bloque local registra las 17 pruebas actuales de la tarea 4 y lint. Las salidas de los dos escáneres pertenecen al bloque anterior. La línea de paridad disponible en el último bloque es un salto local. El workflow `CI` instala Compose `5.5.1` y llama a `make test`. La paridad hace `skip` fuera de `CI=true`, y falla si falta Compose en CI. [verificacion.txt:623](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt:623), [verificacion.txt:665](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt:665), [verificacion.txt:693](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt:693), [ci.yml:34](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.github/workflows/ci.yml:34), [ci.yml:136](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/.github/workflows/ci.yml:136), [isla-red-interna-abc.bats:158](/home/cesar/ai-worktrees/infra-contabo-extract-ir-red/tests/isla-red-interna-abc.bats:158).
- El merge local `e92440b` identifica al PR #85 y tiene como segundo padre `de7b949`. Su evidencia histórica corresponde a un commit anterior a `714a633`. Los recuentos Bats y las referencias anteriores se comprobaron localmente. La consulta remota con `gh` se detuvo por falta de autenticación.

## Patrones de diseño (Refactoring Guru)

**No**. El candado conserva una secuencia fija de validaciones con un primer motivo de fallo y un único consumidor.

## Cambios al plan

- Se conservan los criterios de aceptación originales. Para tareas cumplidas, el archivo Bats citado contiene el test completo que se reutiliza. Para cambios pendientes, se incluyen los cuerpos completos de los tests nuevos o reemplazados.
- El tamaño se mide desde `714a633`. La base histórica `34b4040` se usa para los escáneres del carril. Los cambios heredados identificados en `anexo-revision-3-previa.md` quedan fuera del parche. Conserva el historial y el registro anterior.
- Trabaja en un checkout limpio de `714a633` si la edición local observada sigue presente. Conserva esa edición en su checkout. Usa los hooks del repo para los commits, con `make hooks && test "$(git config --get core.hooksPath)" = .githooks` antes del primero.
- La evidencia remota añade una ejecución `workflow_dispatch` del SHA exacto. Los tres checks obligatorios del PR siguen siendo requisito. El checkout normal de un evento `pull_request` puede probar el commit de merge de GitHub. [Eventos de GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request).

## Tarea 1: Conservar la validación del bloque por isla

**Archivos exactos.** `schemas/isla-v1.schema.json`, `roles/islas/tasks/validar.yml`, `tests/islas-red-interna-validar.bats`. Ediciones pendientes: ninguna.

**Contrato y test completo.** Usa los cinco `@test` de `tests/islas-red-interna-validar.bats` con sus helpers actuales. Deben conservar el bloque opcional, claves exactas, par de servicios y referencia al consumidor `extract-ir-cliente` con UID `10001`, GID `10010` y modo `0440`. Las formas inválidas deben fallar identificando la isla y omitir los valores rechazados.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t1 -- \
  env CI=false bats --formatter tap \
  tests/islas-red-interna-validar.bats tests/hefesto-esquemas.bats
```

**Aceptación.** Exit `0`, cabecera `1..27`, 27 `ok` sin saltos.

## Tarea 2: Conservar la configuración renderizada, el vigía y los respaldos

**Archivos exactos.** `roles/islas/templates/desplegar.json.j2`, `roles/islas/tasks/secretos-archivo.yml`, `roles/islas/defaults/main.yml`, `roles/islas/files/islas-vigia`, `tests/islas-red-interna-infra.bats`. Ediciones pendientes: ninguna.

**Contrato y test completo.** Usa los diez `@test` completos de `tests/islas-red-interna-infra.bats`. Verifican que el `desplegar.json` siga en la ruta y tarea existentes con `root:isla` y `0640`, que `red_interna` aparezca solo cuando se declara, que el UID/GID sea el derivado del consumidor y que el vigía acepte la etapa. Conserva el `copy` atómico, la carpeta `0751` del consumidor `0440`, `0750` para los demás consumidores y la exclusión de la carpeta de secretos de todos los repositorios restic.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t2 -- \
  env CI=false bats --formatter tap \
  tests/islas-red-interna-infra.bats tests/islas-desplegar-rol.bats
```

**Aceptación.** Exit `0`, cabecera `1..18`, 18 `ok` sin saltos.

## Tarea 3: Separar diagnósticos y preservar rutas completas [REPETIDO]

**Modificar únicamente** `roles/islas/files/isla-desplegar` y `tests/isla-red-interna-def.bats`. Conservar `tests/fixtures/extract-ir/`, `tests/red-interna.bash`, `tests/isla-red-interna-abc.bats`, `.ansible-lint` y `.yamllint`.

**TDD.** Sustituye los dos `@test` que empiezan en las líneas 316 y 327 del commit de partida por estos dos. Ejecuta primero el filtro `^red_interna rutas:` sobre `714a633` con los tests sustituidos. Debe salir `1` con ambos `not ok`.

```bash
@test "red_interna rutas: un enlace con LF interior o final se comprueba con su nombre completo" {
  local nombre enlace json
  for nombre in $'x\ny' $'x\n'; do
    preparar_red
    enlace="$ISLA_PROYECTO_DIR/$nombre"
    ln -sfn -- "$SECRETOS/extract-ir-cliente" "$enlace"
    json=$(jq -cn --arg ruta "$enlace" '$ruta')
    config_de extract-ir-ok \
      ".services.otro = {image: \"x\", volumes: [{type: \"bind\", source: $json, target: \"/m\", read_only: true}]}"
    run "$D" v2
    afirmar_fallo token_otro_servicio
  done
}

@test "red_interna rutas: un secreto se comprueba entero y su nombre no cambia la etapa" {
  local sufijo base ruta json
  for sufijo in '@red alias_tercero' '@imagen app'; do
    preparar_red
    base="$BATS_TEST_TMPDIR/consumidor/archivo"
    ruta="$base"$'\n'"$sufijo"
    mkdir -p -- "${base%/*}"
    printf x >"$base"
    json=$(jq -cn --arg ruta "$ruta" '$ruta')
    config_de extract-ir-ok ".secrets.prueba = {file: $json}"
    run --separate-stderr "$D" v2
    [ "$status" -eq 1 ]
    [ "$output" = "DESPLIEGUE_FALLIDO etiqueta=v2 etapa=secretos faltan=$(printf '%q' "consumidor/archivo"$'\n'"$sufijo")" ]
    [ -z "$stderr" ]
    [ -z "$(llamadas pull)" ]
    [ -z "$(llamadas up)" ]
    [ "$(cat "$ISLA_ESTADO_DIR/actual")" = v1 ]
    [ "$(buzon)" = "ISLA_DESPLIEGUE_FALLIDO etiqueta=v2 anterior=v1 etapa=secretos" ]

    printf x >"$ruta"
    run "$D" v2
    afirmar_ok
  done
}
```

**Implementación.**

1. Sustituye `secretos_faltan` por `inspeccionar_compose`. Llámala directamente en el shell que despliega, con `if ! inspeccionar_compose; then` y el cuerpo existente de `etapa=config` para errores. Inicializa `imagenes=''`, `redmotivo=''` y `faltantes=()` justo antes de la llamada. La función asigna esas tres variables y devuelve `0` al completar la inspección. Su stdout queda vacío. `faltantes` es un array Bash de nombres acortados y aptos para imprimir, `imagenes` es la lista separada por comas, y `redmotivo` contiene un solo código fijo o la cadena vacía.
2. Conserva una sola llamada a `compose "$etiqueta" config --format json`. Mantén `cfg` local. Comprueba con `jq -e 'type == "object"'` que la entrada es un objeto. Envía a `/dev/null` el stderr de Compose y de cada `jq` que procesa `cfg` o `RED`. Con la firma exigida, conserva `unique` y la selección actual de servicios vigilados, incluido smoke si corresponde. Sustituye el emisor `@imagen` por este filtro capturado directamente en `imagenes`:

   ```jq
   . as $c |
   [$ARGS.positional | unique[] | select(($c.services[.].image // "") != $img)] |
   join(",")
   ```

3. Para `archivos`, `fuentes_terceros` y `fuentes_par`, conserva base64 **por registro**, con una única conversión al final de cada extracción. En `archivos`, extrae `(.secrets // {})[] | .file // empty`. En los otros dos conserva las selecciones del commit de partida. Sustituye la conversión final a base64 en las tres extracciones por:

   ```jq
   if type != "string" then error("ruta invalida")
   elif contains("\u0000") then error("ruta invalida")
   elif length == 0 then empty
   else @base64 end
   ```

   En la validación de `RED` de la línea 431 añade `and (contains("\u0000") | not)` dentro del filtro de `.secretos`. En cada bucle lee **solo la línea codificada**. Comprueba primero el estado de la decodificación, y quita el centinela después. Para el paso `f` conserva también los bytes de la salida de `realpath`:

   ```bash
   [[ -n $b64 ]] || continue
   src=$(printf '%s' "$b64" | base64 -d 2>/dev/null && printf '.') || return 1
   src=${src%.}

   # Solo en los bucles del paso f.
   r=$(realpath -m -- "$src" 2>/dev/null && printf '.') || return 1
   r=${r%$'\n.'}
   r=${r%/}
   ```

   Captura `t` con la misma forma `realpath -m … && printf '.'` y quita exactamente `$'\n.'`. Conserva la comparación `[[ $t == "$r" || $t == "$r"/* ]]`, incluido el caso de `/`. En el bucle de `archivos`, aplica `[[ -s $src ]]` a la ruta decodificada antes de acortarla. Solo para los faltantes, usa exactamente:

   ```bash
   nombre=${src#"${src%/*/*}/"}
   if [[ $nombre == *[[:cntrl:]]* ]]; then
     printf -v nombre '%q' "$nombre"
   fi
   faltantes+=("$nombre")
   ```

4. Asigna el resultado de `CANDADO_JQ` a `redmotivo`. Si `RED == null` y el resultado es `sin_bloque`, vacíalo. Ejecuta el paso `f` cuando `RED != null` y `redmotivo` está vacío. Conserva el orden de los motivos: terceros, montajes del par, archivo del token. Asigna `token_archivo_invalido` únicamente si todavía no hay motivo. Conserva los chequeos de tipo, enlace, tamaño, UID/GID y modos del archivo y la carpeta. Usa la lista `motivos_red` únicamente sobre `redmotivo` con `[[ -z $redmotivo || $redmotivo =~ ^($motivos_red)$ ]] || return 1`. Elimina la generación y el parseo de `@red` y `@imagen`, incluido cualquier archivo auxiliar introducido por el intento local.
5. Conserva la prioridad del consumidor `config` → imagen `configuracion` → `secretos` → `red_interna`. En el bloque `secretos` usa `if ((${#faltantes[@]})); then` y forma la lista con `printf '%s\n' "${faltantes[@]}" | sort -u | paste -sd, -`. Preserva las líneas públicas y las alertas existentes. Mantén ambas comprobaciones antes de firma, `pull` y `up`. Los errores internos de extracción, decodificación o resolución salen por `config`.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t3 -- bash -c '
  set -e
  export CI=false
  bats --formatter tap --filter "^red_interna rutas:" tests/isla-red-interna-def.bats
  bats --formatter tap tests/isla-red-interna-abc.bats tests/isla-desplegar.bats \
    tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats
  shellcheck -x roles/islas/files/isla-desplegar
'
```

**Aceptación.** El filtro da `1..2` y dos `ok`. La segunda corrida da `1..59` y exit `0`, con un solo `# skip`, el de paridad local. La base de diez fixtures sigue pasando la comparación de hashes. Un nombre que contiene LF conserva su identidad hasta `-s` y `realpath`. Un secreto faltante con nombre ordinario conserva el formato `consumidor/archivo`; los caracteres de control se escapan en una sola línea. Los casos rechazados conservan `v1` y la etapa correcta.

## Tarea 4: Comprobar los alias efectivos del cliente

**Modificar únicamente** `roles/islas/files/isla-desplegar` y `tests/isla-red-interna-def.bats`.

**TDD.** Añade estos dos `@test` completos después de los dos de la tarea 3. El filtro `^red_interna alias efectivo:` debe dar dos `not ok` antes de cambiar `CANDADO_JQ`.

```bash
@test "red_interna alias efectivo: la clave de servicio coincide en una red física compartida" {
  preparar_red
  config_de extract-ir-ok '
    .networks.front = {name: "calify_front"} |
    .networks.otro_nombre = {name: "calify_front"} |
    .services["worker-rescate"].networks.front = null |
    .services["Extract-Ir"] = {image: "x", networks: {otro_nombre: null}}'
  run "$D" v2
  afirmar_fallo alias_tercero

  preparar_red
  config_de extract-ir-ok '
    .networks.aislada = {name: "calify_aislada"} |
    .services["Extract-Ir"] = {image: "x", networks: {aislada: null}}'
  run "$D" v2
  afirmar_ok
}

@test "red_interna alias efectivo: distingue el enlace interno legítimo de enlaces que redirigen al cliente" {
  local mutacion
  for mutacion in \
    '.links = ["otro:EXTRACT-IR"]' \
    '.external_links = ["otro:Extract-Ir"]' \
    '.external_links = ["extract-ir"]'; do
    preparar_red
    config_de extract-ir-ok \
      ".services.otro = {image: \"x\", networks: {front: null}} |
       .networks.front = {name: \"calify_front\"} |
       .services[\"worker-rescate\"].networks.front = null |
       .services[\"worker-rescate\"] |= ($mutacion)"
    run "$D" v2
    afirmar_fallo alias_tercero
  done

  for mutacion in '.links = ["extract-ir"]' '.links = ["extract-ir:Extract-Ir"]'; do
    preparar_red
    config_de extract-ir-ok ".services[\"worker-rescate\"] |= ($mutacion)"
    run "$D" v2
    afirmar_ok
  done
}
```

**Implementación.** Dentro del ámbito de `clave_efectiva($k)`, antes de `first(...)`, añade:

```jq
def redes_dns:
  if .network_mode == "none" then []
  elif .networks == null then ["default"]
  else redes end | map(clave_efectiva(.));

def enlaces_cliente:
  if type == "array" then
    .[] | split(":") | {destino: .[0], alias: (.[1] // .[0])}
  elif type == "object" then
    to_entries[] | {destino: .key, alias: (.value // .key)}
  else empty end;
```

Inmediatamente después de esas definiciones y antes de `first(...)`, liga `| ($s[$CLI] | redes_dns) as $redes_cliente`. Mantén los dos predicados que ya están en el caso `alias_tercero`. En ese mismo caso añade exactamente estos tres operandos `or`, antes de `"alias_tercero"`:

```jq
or any($s | to_entries[] | select(.key != $SRV);
  ((.key | ascii_downcase) == $SRV) and
  any(.value | redes_dns[]; . as $fisica | ($redes_cliente | index($fisica)) != null))
or any($s[$CLI].links | enlaces_cliente;
  ((.alias | tostring | ascii_downcase) == $SRV) and .destino != $SRV)
or any($s[$CLI].external_links | enlaces_cliente;
  (.alias | tostring | ascii_downcase) == $SRV)
```

Compara el alias con `ascii_downcase`. Compara el destino de un `link` interno con la clave exacta del servicio. Un destino de `external_links` se resuelve fuera del conjunto de servicios del Compose y un alias `extract-ir` allí falla. Conserva la precedencia de `tercer_servicio` y el resto del contrato.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t4 -- bash -c '
  set -e
  export CI=false
  bats --formatter tap --filter "^red_interna alias efectivo:" tests/isla-red-interna-def.bats
  bats --formatter tap tests/isla-red-interna-def.bats
  shellcheck -x roles/islas/files/isla-desplegar
'
```

**Aceptación.** Dos `ok` en el filtro y `1..19` con 19 `ok` en el archivo completo, todos sin saltos. Los alias de terceros y los enlaces del cliente a otros destinos fallan con `alias_tercero` antes de `pull` y `up`. Ambos enlaces legítimos pasan. Las regresiones existentes de confidencialidad, límites y healthcheck, ancestros, red física y permisos siguen verdes.

## Tarea 5: Conservar la plantilla y la documentación de rotación

**Archivos exactos.** `docs/plantillas/isla/extract-ir.compose.yml`, `docs/rotacion-secretos.md`, `README.md`, `docs/runbook-isla-calify.md`, `tests/extract-ir-plantilla.bats`. Ediciones pendientes: ninguna.

**Contrato y test completo.** Usa los ocho `@test` completos de `tests/extract-ir-plantilla.bats`. La plantilla conserva la estructura del fixture válido y pasa por el mismo candado. La documentación mantiene la rotación por reemplazo atómico dentro del directorio montado, visible sin reinicio, y el runbook nombra la etapa. Ninguna isla real declara el bloque.

**Verificación.**

```bash
~/bin/carga-segura rescate-extract-ir-red-interna-r3-t5 -- \
  env CI=false bats --formatter tap tests/extract-ir-plantilla.bats
```

**Aceptación.** Exit `0`, `1..8` y ocho `ok` sin saltos.

## Tarea 6: Registrar la verificación local del SHA final

**Modificar únicamente el registro ignorado** `.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt`, mediante anexado. Usa un archivo temporal para el bloque nuevo. El registro queda fuera del commit.

**Prueba y comando completos.** Corre el bloque desde el checkout limpio, después de commitear las tareas 3 y 4. `SHA_REV` es el resultado de `git rev-parse HEAD` tomado en ese momento. Antes de ejecutar, comprueba que el registro anterior tenga un fin por cada `VERIFICAR inicio`. Si hay una entrada abierta, escribe `bloqueo.md` en el mismo directorio y detén el anexado, como exige el plan anterior.

```bash
export SHA_REV="$(git rev-parse HEAD)"
export BASE_CARRIL=34b4040e5a94d1b3aaa9fee26adb8c31bd22317e
~/bin/carga-segura rescate-extract-ir-red-interna-r3-final -- bash -s <<'BASH'
set -uo pipefail
export CI=false
inicio=714a633b5931ec00b85d7d8746960df731c3cbcb
test "$(git rev-parse HEAD)" = "$SHA_REV" || exit 1
git diff --quiet && git diff --cached --quiet || exit 1
test "$(git diff --name-only "$inicio" "$SHA_REV")" = "$(printf '%s\n' roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats)" || exit 1
test "$(git diff --no-ext-diff "$inicio" "$SHA_REV" | wc -c)" -lt 20000 || exit 1
git diff --check "$inicio" "$SHA_REV" || exit 1
printf '### VERIFICAR inicio tarea=final sha=%s\n' "$SHA_REV"

total=0
paso() {
  local nombre=$1 rc=0
  shift
  printf '### %s sha=%s\n' "$nombre" "$SHA_REV"
  "$@" || rc=$?
  printf '%s exit=%s sha=%s\n' "$nombre" "$rc" "$SHA_REV"
  if ((rc != 0)); then total=1; fi
}
escaner() {
  "$@" 2>&1 | awk '
    /^Hallazgos: [0-9]+ ALTO, [0-9]+ MEDIO(, [0-9]+ BAJO)?$/ {print; n++}
    END {if (n != 1) exit 1}
  '
  local -a rc=("${PIPESTATUS[@]}")
  printf 'scanner_exit=%s\n' "${rc[0]}"
  if ((rc[0] != 0)); then return "${rc[0]}"; fi
  return "${rc[1]}"
}
paso tarea4 bats --formatter tap tests/isla-red-interna-def.bats
paso suite bats --formatter tap \
  tests/islas-red-interna-validar.bats tests/hefesto-esquemas.bats \
  tests/islas-red-interna-infra.bats tests/isla-red-interna-abc.bats \
  tests/extract-ir-plantilla.bats tests/isla-desplegar.bats \
  tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats \
  tests/islas-desplegar-rol.bats
paso red-team-fuzzer escaner red-team-fuzzer --base "$BASE_CARRIL" .
paso universal-pattern-detector escaner \
  universal-pattern-detector --base "$BASE_CARRIL" --with-semgrep .
paso yamllint yamllint -s .
paso ansible-lint ansible-lint
paso shellcheck make shellcheck
paso shellcheck-despliegue shellcheck -x roles/islas/files/isla-desplegar
paso shellcheck-ayudante shellcheck tests/red-interna.bash
test "$(git rev-parse HEAD)" = "$SHA_REV" || total=1
printf '### VERIFICAR fin tarea=final sha=%s exit=%s\n' "$SHA_REV" "$total"
exit "$total"
BASH
```

Antes de los escáneres, comprueba por **nombres solamente** que `git diff --name-only "$BASE_CARRIL" "$SHA_REV"` enumere los archivos del carril y que `git ls-files --others --exclude-standard` no aporte rutas para escanear. Si el checkout tiene archivos locales ajenos, usa el checkout limpio. El filtro publica el resumen real de cada escáner y su código de retorno, sin imprimir fragmentos de hallazgos. Si hay una interrupción, anota el retorno del lanzador, conserva el archivo temporal y repite la verificación completa del mismo SHA cuando haya cupo.

**Aceptación.** El bloque nuevo identifica un único SHA. Debe incluir `1..19` con 19 `ok` en `tarea4`, `1..110` en `suite` con el único salto de paridad local, ambas líneas `Hallazgos:`, ambos `scanner_exit=0`, los cinco lints en `0` y `VERIFICAR fin ... exit=0`. El parche medido contra `714a633` toca dos archivos y pesa menos de 20 000 bytes. Anexa el bloque completo después de revisar estas condiciones.

## Tarea 7: Acreditar los tres jobs y la paridad real para el mismo SHA [REPETIDO]

**Modificar únicamente** `.superpowers/minimax/rescate-extract-ir-red-interna-r3/verificacion.txt`, mediante anexado. Esta tarea corresponde al arquitecto. El constructor entrega el SHA local de la tarea 6.

1. Publica la rama candidata y usa un PR abierto cuyo `headRefOid` sea `SHA_REV`. Si hace falta abrir el PR de corrección, aplica la regla de base del plan anterior: PR #66 fusionado → `main`; en caso contrario → `feature/hefesto-desplegar`. El PR #85 es histórico. Obtén `PR_NUM` del PR candidato y `RAMA` de su `headRefName`.
2. Espera que el PR tenga los tres checks obligatorios en `pass`. Para obtener evidencia de ejecución sobre el commit exacto, comprueba la punta de `RAMA` y lanza el workflow existente:

   ```bash
   repo=Hefesto-spa/infra-contabo
   test "$(gh pr view "$PR_NUM" -R "$repo" --json headRefOid -q .headRefOid)" = "$SHA_REV"
   test "$(git ls-remote --exit-code origin "refs/heads/$RAMA" | cut -f1)" = "$SHA_REV"
   gh workflow run ci.yml -R "$repo" --ref "$RAMA"
   gh run list -R "$repo" --workflow ci.yml --event workflow_dispatch --commit "$SHA_REV" \
     --json databaseId,headSha,headBranch,status,conclusion,url
   ```

   Usa el ID de la ejecución recién lanzada que tenga exactamente `headSha == SHA_REV` y `headBranch == RAMA`. Si todavía no aparece, vuelve a consultar la lista. Define `RUN_ID` con ese ID y espera con `gh run watch "$RUN_ID" -R "$repo" --interval 30 --exit-status`. Un rerun exige capturar de nuevo el intento y los IDs de jobs.
3. Usa esta función para extraer **exactamente una** línea TAP de paridad aprobada. Prueba el filtro en local con las muestras siguientes antes de consultar el log. Las salidas esperadas son un `ok 123 ...` y `exit 1` para cada muestra rechazada.

   ```bash
   paridad_tap() {
     awk '
       {
         sub(/\r$/, "")
         if (match($0, /(^|[[:space:]])(not )?ok [0-9]+ paridad \(solo CI\): /)) {
           linea = substr($0, RSTART)
           sub(/^[[:space:]]+/, "", linea)
           n++
           if (linea ~ /^ok [0-9]+ paridad \(solo CI\): el motivo sobre renderizar_fixture es el de docker compose config real, fixture por fixture$/)
             valida = linea
         }
       }
       END {
         if (n != 1 || valida == "") exit 1
         print valida
       }'
   }

   titulo='paridad (solo CI): el motivo sobre renderizar_fixture es el de docker compose config real, fixture por fixture'
   printf 'Tests (bats)\tCorrer los tests (make test)\t2026-12-11T00:00:00Z ok 123 %s\n' "$titulo" | paridad_tap
   for caso in "ok 123 $titulo # skip solo CI" "not ok 123 $titulo" 'ok 123 otra prueba'; do
     if printf '%s\n' "$caso" | paridad_tap; then exit 1; fi
   done
   ```

4. Con `paridad_tap` definida en ese mismo Bash, ejecuta el siguiente bloque con `set -euo pipefail` y captura su salida en un temporal. Añade la salida al registro solo si el bloque sale `0`.

   ```bash
   set -euo pipefail
   repo=Hefesto-spa/infra-contabo
   requeridos='["Tests (bats)","Lint (yamllint, ansible-lint, shellcheck)","Secretos (gitleaks)"]'
   test "$(git rev-parse HEAD)" = "$SHA_REV"
   test "$(gh pr view "$PR_NUM" -R "$repo" --json headRefOid -q .headRefOid)" = "$SHA_REV"
   checks=$(gh pr checks "$PR_NUM" -R "$repo" --json name,bucket,link)
   jq -e --argjson req "$requeridos" '
     . as $c | all($c[]; .bucket == "pass" or .bucket == "skipping") and
     all($req[]; . as $n | [$c[] | select(.name == $n) | .bucket] == ["pass"])
   ' <<<"$checks" >/dev/null

   datos=$(gh run view "$RUN_ID" -R "$repo" --json attempt,headSha,event,conclusion,jobs,url)
   jq -e --arg sha "$SHA_REV" --argjson req "$requeridos" '
     . as $r |
     .headSha == $sha and .event == "workflow_dispatch" and .conclusion == "success" and
     all($req[]; . as $n |
       [$r.jobs[] | select(.name == $n) | .conclusion] == ["success"])
   ' <<<"$datos" >/dev/null
   intento=$(jq -er '.attempt' <<<"$datos")
   job=$(jq -er '.jobs[] | select(.name == "Tests (bats)") | .databaseId' <<<"$datos")
   linea=$(gh run view "$RUN_ID" -R "$repo" --attempt "$intento" --job "$job" --log | paridad_tap)
   test "$(gh run view "$RUN_ID" -R "$repo" --json attempt -q .attempt)" = "$intento"
   test "$(gh pr view "$PR_NUM" -R "$repo" --json headRefOid -q .headRefOid)" = "$SHA_REV"
   printf 'sha=%s pr=%s run=%s intento=%s job_bats=%s\n' "$SHA_REV" "$PR_NUM" "$RUN_ID" "$intento" "$job"
   jq -r --argjson req "$requeridos" '.[] | select(.name as $n | $req | index($n)) | [.name,.bucket,.link] | @tsv' <<<"$checks"
   jq -r '.url, (.jobs[] | [.name,.conclusion,.url] | @tsv)' <<<"$datos"
   printf '%s\n' "$linea"
   ```

**Aceptación.** El mismo SHA figura en el bloque local, la cabecera remota y el PR candidato. Quedan registrados los tres `pass` del PR, los tres `success` de la ejecución exacta, sus URLs, el ID del job `Tests (bats)` y una sola línea `ok N paridad (solo CI): … fixture por fixture` de su log. `# skip`, log expirado, job incompleto, SHA distinto o error de acceso dejan la tarea abierta. Si el log remoto muestra `not ok`, conserva el run y el fixture que falló y devuelve ese fallo al arquitecto antes de sellar.

## Fuera de alcance

- Cambiar los fixtures compartidos o sus hashes, el workflow `ci.yml`, `Makefile`, `tests/ayudante.bash`, el compose real de la app o el adaptador PHP en hefesto-scaffold.
- Activar `red_interna` en islas reales o ejemplos. Cambiar la firma, smoke, canales, GHCR, roles de respaldos, o la ruta, dueño y modo del `desplegar.json`.
- Revertir cambios heredados de otros carriles. Rigen el diff incremental desde `714a633` y el re-sellado histórico documentado.
- Ejecutar Docker real en local para este carril. En la paridad remota solo se usan `docker compose version` y `docker compose config --format json`. Quedan fuera los despliegues y aplicaciones del rol.
- Publicación remota por el constructor, cambio de cupos `CARGA_MAX_*`, modificación del historial de evidencia, lectura de credenciales o llaves, descifrado de SOPS y publicación de valores de secretos.

PLAN_LISTO
