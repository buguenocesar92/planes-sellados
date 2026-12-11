# Plan de cierre de `ci-tests-reales-r3`

## Diagnóstico

- `HEAD` está separado en `cac800b60f8688276785ee6c58ce896c1b44a30c` y el árbol está limpio. El rango `d21aff7..cac800b` contiene solo `993da24`, `fefa78c` y `cac800b`, en ese orden. La rama `bugfix/ci-tests-reales` apunta a `a86a7d8`, que fue la cabeza fusionada del PR #82 en `38a30d33`. El `base.txt`, `revisado-head.txt` y `diff.patch` actuales ya corresponden al cierre correcto. El registro todavía termina con `Alcance r3: OK`, sin una salida que acredite el resultado de `revisar` para ese paquete. [base.txt](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/base.txt:1) · [revisado-head.txt](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revisado-head.txt:1) · [Registro](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:211)
- Las 25 guardas pasan por `saltar_o_fallar`. El job `Tests (bats)` prepara las imágenes por digest, habilita los user namespaces y pasa `TESTS_REALES=1` a `make test` en GitHub. Los dos tests de netns cargan reglas con UID `0` porque los rangos y otros UID quedan fuera del mapa de `unshare -rn`. El segundo conserva la aserción `cerrado abre`. [tests/ayudante.bash](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/ayudante.bash:119) · [.github/workflows/ci.yml](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.github/workflows/ci.yml:139) · [tests/islas.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:898) · [Aserción de red](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:1124)
- El registro atribuye los tres jobs verdes a `47285835532`, intento `1`. Falta comprobar que **los metadatos de ese intento** contienen `.pull_requests[].number == 82`. La prueba sintética registrada nunca invoca `validar_run`. El bloque de Bats usa una ventana de tiempo truncada a segundos y puede tomar líneas de pasos vecinos. La pertenencia del commit al PR y el nombre de la rama tampoco acreditan la asociación del run con el PR. [Prueba sintética anterior](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:183) · [Paso 3](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:191) · [Paso 4b](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:202)
- La compuerta pasa hoy porque comprueba el último resultado por tarea y comando. La revisión 2 exigió verdes de las Tareas 4 y 5, pero el verde mecánico actual no resuelve los hallazgos de la revisión 3. El revisor genera el diff desde `base.txt` contra el árbol activo y genera el log desde `base.txt..HEAD`. Solo escribe la marca de revisión después de recibir una respuesta del revisor. [Revisión 2](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-2.md:1) · [Revisión 3](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-3.md:1) · [comprobar-entrega.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:110) · [Generación del paquete](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1138) · [Marca revisada](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1288)

## Patrones de diseño (Refactoring Guru)

**No**. El cierre verifica evidencia de CI y un rango de commits ya construido mediante los comandos existentes.

## Cambios al plan

- El verde histórico de la Tarea 2 exige cinco `ok` en `tests/runners-ci.bats`. El criterio anterior de seis es imposible para `fefa78c`, cuyo archivo define cinco pruebas. Conservar el registro tal como salió. La versión `1.38.0` se comprueba en silencio con `grep -q`. [tests/runners-ci.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/runners-ci.bats:40) · [Verde histórico](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:54)
- Se mantiene el criterio vigente de acreditar una ejecución histórica del PR #82 para el SHA exacto o, si esa evidencia no se puede recuperar, una ejecución manual explícita sobre el mismo SHA. El `headRefOid` actual del PR fusionado ya no puede acreditar aquella cabeza histórica. Se mantienen los tres jobs obligatorios, el límite de espera de 5.400 segundos y las comprobaciones de los pasos 4a y 4b.
- El cierre requiere cero cambios versionados nuevos. El arreglo de `cac800b` ocupa 2.741 bytes. El diff histórico completo ocupa 21.408 bytes porque incluye las dos tareas anteriores. El revisor debe recibir ese diff íntegro.

Ejecutar desde la raíz indicada. Cargar estas variables en la misma sesión Bash en que se ejecuten los bloques.

```bash
cd /home/cesar/ai-worktrees/infra-contabo-ci-tests-reales
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
SLUG=ci-tests-reales-r3
WORK="$PWD/.superpowers/minimax/$SLUG"
STATE=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3
BASE=d21aff7c9de903ad85087d821ef9ace9a3863005
T1=993da2498053956793816c72aa1f8872f7b67d56
T2=fefa78cc0e44eb568ca460cc0da4cef4ebc14e84
OBJ=cac800b60f8688276785ee6c58ce896c1b44a30c
REPO=Hefesto-spa/infra-contabo
RAMA=bugfix/ci-tests-reales
REF=ci-evidence/ci-tests-reales-r3-cac800b
```

Las Tareas 1–3 y los dos escaneos locales ya están cumplidos. Conservar los registros históricos. Si es imprescindible repetir un verde local, usar el árbol limpio en `OBJ` y ejecutar primero `~/bin/carga-segura ci-tests-reales-r3-espera -- true`. Con un `75` de `verificar.sh`, esperar al verificador activo y repetir el mismo comando. Con un `65` por bloque abierto, registrar el bloqueo y detener la entrega.

## Tarea 1: Conservar las 25 guardas y su prueba de contrato

**Archivos históricos de `993da24`**. `tests/ayudante.bash`, `tests/ci-tests-reales.bats`, `tests/borde.bats`, `tests/hefesto-gw-compose.bats`, `tests/islas-admin-vpn.bats`, `tests/islas-cloudflared.bats`, `tests/islas-ip-cliente.bats`, `tests/islas.bats`, `tests/portal-tunel-compose.bats` y `tests/vpn-acceso-caddy.bats`. Cero archivos que editar.

**Contrato**. `saltar_o_fallar()` recibe el motivo en `"$*"`. Con `TESTS_REALES=1` escribe `TESTS_REALES=1: este test no se salta en el CI: %s\n` en stderr y retorna `1`. En los demás casos llama a `skip "$*"`. Las 25 sustituciones conservan los motivos originales.

**TDD completo**, ya en `tests/ci-tests-reales.bats` con `load ayudante`.

```bash
@test "guardas: ningún test salta por docker, compose, imagen o unshare sin pasar por saltar_o_fallar" {
  run grep -rnE 'skip "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  local otros=()
  for f in "$RAIZ"/tests/*.bats; do [[ $f == */ci-tests-reales.bats ]] || otros+=("$f"); done
  [ "$(grep -hoE 'saltar_o_fallar "sin (docker|docker compose|la imagen|unshare)' "${otros[@]}" | wc -l)" -eq 25 ]
  [ "$(grep -hoE 'saltar_o_fallar "' "${otros[@]}" | wc -l)" -eq 25 ]
}

@test "guardas: sin TESTS_REALES el test se salta; con TESTS_REALES=1 falla y dice por qué" {
  local f="$BATS_TEST_TMPDIR/guarda.bats"
  printf '%s\n' '#!/usr/bin/env bats' "load $RAIZ/tests/ayudante" \
    '@test "sonda" { false || saltar_o_fallar "sin la imagen x en este equipo"; }' >"$f"
  run env -u TESTS_REALES bats "$f"
  [ "$status" -eq 0 ]
  [[ $output == *"# skip sin la imagen x"* ]]
  run env TESTS_REALES=1 bats "$f"
  [ "$status" -ne 0 ]
  [[ $output == *"not ok 1 sonda"* ]]
  [[ $output == *"TESTS_REALES=1: este test no se salta"* ]]
}
```

**Verificación y aceptación**. Conservar las líneas 1–43 de `$WORK/verificacion.txt`. El rojo falla en ambas pruebas con las guardas y el ayudante de la base y termina con `rojo=1 exit=1`. El verde funcional devuelve `1..2`, dos `ok` y `exit=0`. Los verdes de diff acreditan 25 sustituciones exactas y cero eliminaciones en el ayudante.

```bash
bash "$S/verificar.sh" "$SLUG" 1 '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
```

## Tarea 2: Conservar la preparación del runner de GitHub

**Archivos históricos de `fefa78c`**. `.github/workflows/ci.yml` y `tests/ci-tests-reales.bats`. Cero archivos que editar.

**Contrato**. Insertar la preparación antes de `make test` en `jobs.bats` fue el cambio de `fefa78c`. `CI_IMAGEN_CADDY` usa el tag y digest de `roles/borde/defaults/main.yml`. `CI_IMAGEN_CLOUDFLARED` coincide con `IMAGEN_CF` y con `roles/islas/defaults/main.yml`. Las referencias exactas están en `.github/workflows/ci.yml:36–38` de `OBJ`. La condición del paso y la variable del paso de Bats son, respectivamente, `if: runner.environment == 'github-hosted'` y `TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}`.

**TDD completo**, ya en `tests/ci-tests-reales.bats` con `load ayudante`.

```bash
CI_YML="$RAIZ/.github/workflows/ci.yml"
CADDY_DIGEST="caddy:$(yq .borde_imagen_version "$RAIZ/roles/borde/defaults/main.yml")@$(yq .borde_imagen_digest "$RAIZ/roles/borde/defaults/main.yml")"

@test "ci: el job bats descarga las imágenes por digest, habilita userns y activa TESTS_REALES solo en GitHub" {
  local j paso cf v
  [ "$(yq '.env.CI_IMAGEN_CADDY' "$CI_YML")" = "$CADDY_DIGEST" ]
  cf=$(sed -n "s/^IMAGEN_CF='\(.*\)'$/\1/p" "$RAIZ/tests/islas-cloudflared.bats")
  [[ $cf == *@sha256:* ]]
  [ "$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")" = "$cf" ]
  grep -qx "  $cf" "$RAIZ/roles/islas/defaults/main.yml"
  j=$(yq -o json '.jobs.bats' "$CI_YML")
  paso=$(jq -c '.steps[] | select(.name == "Preparar imágenes y user namespaces para los tests reales")' <<<"$j")
  [ -n "$paso" ]
  [ "$(jq -r '.if' <<<"$paso")" = "runner.environment == 'github-hosted'" ]
  run jq -r '.run' <<<"$paso"
  [[ $output == *'docker pull "$CI_IMAGEN_CADDY"'* ]]
  [[ $output == *'docker tag "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine'* ]]
  [[ $output == *'docker pull "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [ "$(head -n1 <<<"$output")" = "set -euo pipefail" ]
  [ "$(tail -n1 <<<"$output")" = "unshare -rn true" ]
  [[ $output == *"sudo modprobe -a nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT"* ]]
  [[ $output == *"for m in nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT; do"* ]]
  [[ $output == *$'ipt_REJECT; do\n  modinfo -n "$m" > /dev/null 2>&1 || echo "falta módulo: $m"\ndone\nsudo modprobe -a '* ]]
  [[ $output == *'docker image inspect "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [[ $output == *"sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0"* ]]
  while read -r v; do
    [[ $(yq ".env.$v" "$CI_YML") =~ @sha256:[0-9a-f]{64}$ ]] || { echo "pull sin digest: $v"; false; }
  done < <(jq -r '.run' <<<"$paso" | sed -n 's/^ *docker pull "\$\([A-Z_]*\)"$/\1/p')
  [ "$(jq -r '.run' <<<"$paso" | grep -c 'docker pull')" -eq 2 ]
  [ "$(jq -r '.run' <<<"$paso" | grep -cE 'docker pull "\$[A-Z_]+"$')" -eq 2 ]
  [ "$(jq '[.steps[].name] | index("Preparar imágenes y user namespaces para los tests reales")' <<<"$j")" -lt \
    "$(jq '[.steps[] | (.run // "") | test("make test")] | index(true)' <<<"$j")" ]
  [ "$(jq -r '.steps[] | select((.run // "") | test("make test")) | .env.TESTS_REALES' <<<"$j")" = \
    "\${{ runner.environment == 'github-hosted' && '1' || '' }}" ]
}

@test "ci: cada guarda de imagen pide caddy:2.11.4-alpine o la cloudflared del CI, nada más" {
  local f v val cf n=0
  cf=$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")
  for f in "$RAIZ"/tests/*.bats; do
    [[ $f == */ci-tests-reales.bats ]] && continue
    while read -r v; do
      n=$((n + 1))
      while read -r val; do
        val=${val#\"}; val=${val%\"}; val=${val#\'}; val=${val%\'}
        [[ $val =~ ^\$\{[A-Z_]+:-(.*)\}$ ]] && val=${BASH_REMATCH[1]}
        [[ $val == caddy:2.11.4-alpine || $val == "$cf" ]] || { echo "$f: $v=$val"; false; }
      done < <(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")
      [ -n "$(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")" ] || { echo "$f: $v sin asignación"; false; }
    done < <(grep -oE 'saltar_o_fallar "sin la imagen \$[A-Za-z_]+' "$f" | sed 's/.*\$//' | sort -u)
  done
  [ "$n" -eq 7 ]
}
```

**Verificación y aceptación**. Conservar las líneas 44–66 del registro. El rojo falla con el workflow de `993da24`. El verde funcional muestra `1..2`, dos `ok`, luego `1..5`, cinco `ok` de `tests/runners-ci.bats` y `exit=0`. El verde de diff acredita que el workflow solo agrega líneas y que el commit contiene los dos archivos de esta tarea.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
```

## Tarea 3: Conservar el arreglo de los dos tests de netns

**Archivos históricos de `cac800b`**. `tests/islas.bats` y `tests/ci-tests-reales.bats`. Cero archivos que editar.

**Contrato**. Las tres líneas del arreglo son `tests/islas.bats:898`, `:900` y `:1108`. Se conservan `iptables-restore --test`, la aserción `cerrado abre` y la plantilla de producción.

```bash
  sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' <<<"$output"
```

**TDD completo**, ya al final de `tests/ci-tests-reales.bats`.

```bash
@test "netns: las reglas cargadas en unshare -rn solo usan --uid-owner 0 (ni rangos ni otros uid)" {
  # En unshare -rn solo el uid 0 está mapeado: un rango (2100-2199 queda 0-2199) o un uid como 65000 da EINVAL en
  # RULE_APPEND (CI run 47278299083, tests 977 y 988). En el Xeon esos tests se saltan: este los cuida en local.
  local f="$RAIZ/tests/islas.bats"
  [ "$(grep -cF 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$f")" -eq 2 ]
  run grep -nF -- '--uid-owner 65000' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  run grep -nF 's/--uid-owner [0-9]+/--uid-owner 0/' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # Si la carga de t0.rules falla, el test muestra la salida de iptables-restore.
  [ "$(grep -A1 -F "t0.rules' && iptables -S ISLAS-SALIDA\"" "$f" | tail -n1)" = '  [ "$status" -eq 0 ] || { echo "$output"; false; }' ]
}
```

**Verificación y aceptación**. Conservar las líneas 67–86. El rojo falla en la primera aserción con `tests/islas.bats` de `fefa78c`. Los verdes devuelven `1..1` con un `ok`, `1..5` con cinco `ok` sin saltos y una comprobación silenciosa de 87 tests y `3` adiciones y `3` eliminaciones en `tests/islas.bats`. Los tres terminan en `exit=0`.

```bash
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'test "$(bats --count tests/islas.bats)" -eq 87 && test "$(git diff --numstat fefa78c cac800b -- tests/islas.bats)" = "$(printf "3\t3\ttests/islas.bats")"'"'"''
```

**Final local cumplido**. Conservar los dos verdes de las líneas 87–102. El esperado de cada comando es `exit=0`.

```bash
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- red-team-fuzzer .'
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- universal-pattern-detector --with-semgrep .'
```

## Tarea 4: Acreditar los pasos 3, 4a y 4b del mismo intento [REPETIDO]

**Archivos**. Anexar únicamente mediante `verificar.sh` a `$WORK/verificacion.txt` y `$STATE/verificacion.espejo`. Usar `$WORK/bloqueo.md` si hay un impedimento concreto. El arquitecto ejecuta las operaciones de GitHub con la sesión autorizada. MiniMax verifica el registro y su espejo. Cero archivos versionados que crear o modificar.

### 4.1. Cargar el verificador literal

`validar_run SHA RUN INTENTO EVENTO` recibe por stdin el JSON del endpoint de intentos. `validar_tap` recibe por stdin la salida de `gh run view --log`. El código de `gh` 2.106.0 antepone a cada línea `job<TAB>paso<TAB>` y usa `UNKNOWN STEP` cuando falta la asociación. Usar igualdad literal de los dos campos y exigir que toda la evidencia proceda de las líneas seleccionadas. [Código de `gh run view` 2.106.0](https://github.com/cli/cli/blob/v2.106.0/pkg/cmd/run/view/view.go#L537-L555)

```bash
validar_run() {
  jq -e --arg sha "$1" --argjson r "$2" --argjson a "$3" --arg e "$4" '
    .id == $r and .run_attempt == $a and .head_sha == $sha
    and .path == ".github/workflows/ci.yml"
    and .status == "completed" and .conclusion == "success" and .event == $e
    and (if $e == "pull_request" then
      .head_branch == "bugfix/ci-tests-reales" and any(.pull_requests[]?; .number == 82)
    else
      $e == "workflow_dispatch" and .head_branch == "ci-evidence/ci-tests-reales-r3-cac800b"
    end)
  ' >/dev/null
}

validar_tap() {
  awk -F '\t' '
    BEGIN {
      n[1] = "firewall isla→isla: iptables-restore acepta el bloque (en un netns propio, sin tocar el host)"
      n[2] = "firewall islas: en un netns, el uid de isla no abre un puerto local y sí el resolver (iptables real)"
      n[3] = "imagen real: lee el token del archivo con raíz de solo lectura, sin capacidades y como 65532 (sin red)"
      n[4] = "plantilla sitios: Caddy real valida el bloque y pone los nombres exactos antes que el comodín"
    }
    $1 == "Tests (bats)" && $2 == "Correr los tests (make test)" {
      sub(/^[^\t]*\t[^\t]*\t/, "")
      sub(/^[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[^[:space:]]+[[:space:]]/, "")
      sub(/\r$/, "")
      if ($0 ~ /^[[:space:]]*TESTS_REALES: 1[[:space:]]*$/) real = 1
      if ($0 ~ /^[[:space:]]*not ok [0-9]+([[:space:]]|$)/) fallo = 1
      if ($0 ~ /TESTS_REALES=1: este test no se salta/) fallo = 1
      if (tolower($0) ~ /#[[:space:]]*skip[[:space:]]+(sin (docker|la imagen|unshare)|unshare sin permisos|docker no está instalado|dockerd no está instalado)/) fallo = 1
      if ($0 ~ /^[[:space:]]*ok [0-9]+[[:space:]]+/) {
        sub(/^[[:space:]]*ok [0-9]+[[:space:]]+/, "")
        sub(/[[:space:]]+$/, "")
        for (i = 1; i <= 4; i++) {
          if ($0 == n[i]) vistos[i]++
          if (index($0, n[i]) == 1 && tolower($0) ~ /#[[:space:]]*skip/) fallo = 1
        }
      }
    }
    END {
      for (i = 1; i <= 4; i++) if (vistos[i] != 1) fallo = 1
      if (!real || fallo) exit 1
      print "TESTS_REALES=1"
      for (i = 1; i <= 4; i++) print "ok " n[i]
    }'
}

paso_remoto() {
  local paso=$1 r=$2 a=$3 evento=$4 sha=$5 repo=$6
  local intento jobs job id nombre vinculo
  [[ $r =~ ^[1-9][0-9]*$ && $a =~ ^[1-9][0-9]*$ ]] || return 1
  intento=$(gh api "repos/$repo/actions/runs/$r/attempts/$a" 2>/dev/null) ||
    { printf '%s\n' 'API: intento no disponible'; return 1; }
  validar_run "$sha" "$r" "$a" "$evento" <<<"$intento" ||
    { printf '%s\n' 'Intento rechazado por identidad, asociación o resultado'; return 1; }

  if [[ $evento == pull_request ]]; then
    vinculo=$(jq -er '[.pull_requests[].number] | map(select(. == 82)) | first' <<<"$intento") || return 1
    printf 'asociacion_pr=%s fuente=actions/runs/%s/attempts/%s\n' "$vinculo" "$r" "$a"
  else
    vinculo=$(jq -er '.head_branch' <<<"$intento") || return 1
    printf 'ejecucion_manual=%s fuente=actions/runs/%s/attempts/%s\n' "$vinculo" "$r" "$a"
  fi

  jobs=$(gh api --paginate --slurp \
    "repos/$repo/actions/runs/$r/attempts/$a/jobs?per_page=100" 2>/dev/null |
    jq -ce '[.[] | .jobs[]]') ||
    { printf '%s\n' 'API: jobs del intento no disponibles'; return 1; }

  jq -e --arg sha "$sha" --argjson run "$r" '
    . as $jobs |
    length > 0
    and all(.[]; .head_sha == $sha and .run_id == $run and .status == "completed"
      and (.conclusion == "success" or .conclusion == "skipped" or .conclusion == "neutral"))
    and all(["Tests (bats)", "Lint (yamllint, ansible-lint, shellcheck)", "Secretos (gitleaks)"][];
      . as $nombre |
      [$jobs[] | select(.name == $nombre)] | length == 1 and .[0].conclusion == "success")
  ' >/dev/null <<<"$jobs" ||
    { printf '%s\n' 'Jobs: identidad o conclusiones rechazadas'; return 1; }

  printf 'paso=%s sha=%s run=%s intento=%s evento=%s\n' "$paso" "$sha" "$r" "$a" "$evento"
  if [[ $paso == 3 ]]; then
    jq -r '.[] | [(if .conclusion == "success" then "pass" else "skipping" end), .name] | @tsv' <<<"$jobs"
    return
  fi

  job=$(jq -ce '.[] | select(.name == "Tests (bats)")' <<<"$jobs") || return 1
  id=$(jq -er '.id | select(type == "number" and . > 0)' <<<"$job") || return 1
  printf 'job=%s\n' "$id"
  case "$paso" in
    4a) nombre='Preparar imágenes y user namespaces para los tests reales' ;;
    4b) nombre='Correr los tests (make test)' ;;
    *) return 1 ;;
  esac
  jq -er --arg nombre "$nombre" '
    [.steps[] | select(.name == $nombre)] |
    select(length == 1 and .[0].conclusion == "success") |
    .[0] | "success \(.name)"
  ' <<<"$job" || return 1
  if [[ $paso == 4b ]]; then
    gh run view -R "$repo" --attempt "$a" --job "$id" --log 2>/dev/null |
      validar_tap ||
      { printf '%s\n' 'Bats: evidencia exacta del paso no disponible o rechazada'; return 1; }
  fi
}
```

### 4.2. Ejecutar y registrar el TDD completo

El fixture llama a las mismas funciones que usa el remoto. Cada mutación debe provocar un rechazo. La prueba de otro paso y la de otro job conservan timestamps y contenido idénticos para detectar un filtro que use solo tiempo o solo uno de los nombres.

```bash
test_remoto() {
  local sha=$1 datos mutado tap filas prefijo paso job
  datos=$(jq -nc --arg sha "$sha" '{
    id:42, run_attempt:1, head_sha:$sha, path:".github/workflows/ci.yml",
    event:"pull_request", head_branch:"bugfix/ci-tests-reales",
    status:"completed", conclusion:"success", pull_requests:[{number:82}]
  }') || return 1
  validar_run "$sha" 42 1 pull_request <<<"$datos" || return 1

  local mutacion
  for mutacion in '.head_sha = "otro"' '.pull_requests = [{number:83}]' \
    '.pull_requests = []' '.run_attempt = 2'; do
    mutado=$(jq -ce "$mutacion" <<<"$datos") || return 1
    if validar_run "$sha" 42 1 pull_request <<<"$mutado"; then return 1; fi
  done

  mutado=$(jq -ce '
    .event="workflow_dispatch" |
    .head_branch="ci-evidence/ci-tests-reales-r3-cac800b" | .pull_requests=[]
  ' <<<"$datos") || return 1
  validar_run "$sha" 42 1 workflow_dispatch <<<"$mutado" || return 1
  if validar_run "$sha" 42 1 pull_request <<<"$mutado"; then return 1; fi

  job='Tests (bats)'
  paso='Correr los tests (make test)'
  prefijo="$job"$'\t'"$paso"$'\t'
  tap='  TESTS_REALES: 1
ok 977 firewall isla→isla: iptables-restore acepta el bloque (en un netns propio, sin tocar el host)
ok 988 firewall islas: en un netns, el uid de isla no abre un puerto local y sí el resolver (iptables real)
ok 944 imagen real: lee el token del archivo con raíz de solo lectura, sin capacidades y como 65532 (sin red)
ok 992 plantilla sitios: Caddy real valida el bloque y pone los nombres exactos antes que el comodín'
  filas=$(awk -v p="$prefijo" '{print p "2026-12-01T12:00:00.1234567Z " $0}' <<<"$tap") || return 1
  validar_tap <<<"$filas" || return 1

  local caso
  for caso in "${filas//"$paso"/Otro paso}" "${filas//"$job"/Otro job}" \
    "${filas/TESTS_REALES: 1/TESTS_REALES: 0}" "${filas/ok 988/not ok 988}" \
    "${filas/(iptables real)/(iptables real) # SKIP motivo}" "${filas%$'\n'*}" \
    "$filas"$'\n'"${filas##*$'\n'}" \
    "$filas"$'\n'"${prefijo}ok 993 otro # skip dockerd no está instalado" \
    "$filas"$'\n'"${prefijo}not ok 999 otro test" \
    "$filas"$'\n'"${prefijo}TESTS_REALES=1: este test no se salta en el CI"; do
    if validar_tap >/dev/null <<<"$caso"; then return 1; fi
  done

  printf '%s\n' 'Pruebas del verificador remoto v3: OK'
}

(
  set -euo pipefail
  defs=$(declare -f validar_run validar_tap test_remoto)
  printf -v llamada 'test_remoto %q' "$OBJ"
  cmd="set -euo pipefail"$'\n'"$defs"$'\n'"$llamada"
  bash -c "$cmd"
  bash "$S/verificar.sh" "$SLUG" 4 "$cmd"
)
```

Esperado en el bloque registrado de tarea `4` y salida `0`: `TESTS_REALES=1`, cuatro líneas `ok` con los títulos de `n[1]` a `n[4]`, `Pruebas del verificador remoto v3: OK` y `### VERIFICAR fin tarea=4 rojo=0 exit=0`.

### 4.3. Resolver el intento y registrar los tres verdes

1. Probar primero `R=47285835532`, `A=1`, `EVENTO=pull_request`. Consultar directamente el endpoint del intento y extraer solo los campos necesarios. Un `82` en `prs` permite probar ese candidato con el verificador. Una lista vacía o un número distinto exige buscar otro candidato. [API del intento](https://docs.github.com/en/rest/actions/workflow-runs#get-a-workflow-run-attempt)

   ```bash
   R=47285835532
   A=1
   EVENTO=pull_request
   gh api "repos/$REPO/actions/runs/$R/attempts/$A" \
     --jq '{id,run_attempt,head_sha,path,event,status,conclusion,prs:[.pull_requests[]?.number]}'
   ```

2. Si el primer candidato queda descartado o su log carece de las etiquetas requeridas, buscar otros runs exactos. Probar los intentos completados que cumplan la asociación, empezando por el más reciente. Para un candidato pendiente usar `timeout 5400 gh run watch "$R" -R "$REPO" --interval 300 --exit-status` y volver a consultar su intento. Si falla el acceso a la API, registrar el bloqueo. [API de runs por workflow](https://docs.github.com/en/rest/actions/workflow-runs#list-workflow-runs-for-a-workflow)

   ```bash
   (
     set -euo pipefail
     gh api --method GET --paginate --slurp "repos/$REPO/actions/workflows/ci.yml/runs" \
       -f head_sha="$OBJ" -f event=pull_request -f branch="$RAMA" -F per_page=100 |
       jq -r --arg sha "$OBJ" '
         [.[] | .workflow_runs[] |
           select(.head_sha == $sha and any(.pull_requests[]?; .number == 82))] |
         sort_by(.id) | reverse | .[] |
         [.id, .run_attempt, .status, (.conclusion // "-")] | @tsv'
   )
   ```

3. Si la evidencia histórica no se puede recuperar, usar la alternativa manual ya prevista. El arquitecto autorizado verifica en GitHub que `ci.yml` está habilitado y que la variable `RUNNER_CI` está ausente o difiere de `xeon`. Buscar primero un dispatch reutilizable con el comando de abajo. Crear la referencia solo si no existe. Si existe, comprobar su destino. Ante un destino distinto, detenerse. Ejecutar el dispatch solo si la ref apunta a `OBJ` y la lista no contiene un dispatch reutilizable. Después de un dispatch nuevo, consultar cada 30 segundos hasta cinco minutos para obtener su ID. Esperar con el mismo límite de 5.400 segundos. Usar `EVENTO=workflow_dispatch` y el ID y número de intento del dispatch. [Evento `workflow_dispatch`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch)

   ```bash
   gh run list -R "$REPO" --workflow ci.yml --branch "$REF" --commit "$OBJ" \
     --event workflow_dispatch --limit 20 \
     --json databaseId,attempt,headSha,status,conclusion
   ```

   Solo si falta la referencia:

   ```bash
   gh api --method POST "repos/$REPO/git/refs" \
     -f ref="refs/heads/$REF" -f sha="$OBJ" --jq '.object.sha'
   ```

   Esperado en la creación: `cac800b60f8688276785ee6c58ce896c1b44a30c`. Para un dispatch nuevo:

   ```bash
   test "$(gh api "repos/$REPO/git/ref/heads/$REF" --jq '.object.sha')" = "$OBJ" &&
     gh workflow run ci.yml -R "$REPO" --ref "$REF"
   ```

4. Fijar `R`, `A` y `EVENTO` una sola vez para el lote. Ejecutar este bloque completo. Los tres comandos pasan primero en lectura antes de abrir los tres bloques `final`. Si alguna consulta falla, diagnosticar antes de reintentar. Si falla la escritura de un bloque, corregir el impedimento y repetir el mismo comando registrado con la misma identidad. La compuerta conserva el último resultado de cada par tarea/comando. [API de jobs por intento](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run-attempt)

   ```bash
   (
     set -euo pipefail
     defs=$(declare -f validar_run validar_tap paso_remoto)
     comandos=()
     for paso in 3 4a 4b; do
       printf -v llamada 'paso_remoto %q %q %q %q %q %q' "$paso" "$R" "$A" "$EVENTO" "$OBJ" "$REPO"
       comandos+=("set -euo pipefail"$'\n'"$defs"$'\n'"$llamada")
     done
     for cmd in "${comandos[@]}"; do bash -c "$cmd"; done
     for cmd in "${comandos[@]}"; do bash "$S/verificar.sh" "$SLUG" final "$cmd"; done
     cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
   )
   ```

**Aceptación verificable**.

- Paso 3, 4a y 4b muestran el mismo SHA, run, intento y evento. Los tres bloques históricos imprimen `asociacion_pr=82 fuente=actions/runs/<R>/attempts/<A>` a partir del JSON validado. Los tres bloques manuales imprimen `ejecucion_manual=ci-evidence/ci-tests-reales-r3-cac800b` y la misma fuente.
- Paso 3 muestra `pass` para `Tests (bats)`, `Lint (yamllint, ansible-lint, shellcheck)` y `Secretos (gitleaks)`. Cada job adicional aparece como `pass` o `skipping`.
- Paso 4a muestra `job=<ID>` y `success Preparar imágenes y user namespaces para los tests reales`. Paso 4b muestra el mismo `job=<ID>`, `success Correr los tests (make test)`, `TESTS_REALES=1` y los cuatro `ok` de la prueba sintética, extraídos por nombre exacto de job y paso, sin saltos. Solo se registran los títulos fijos validados.
- Cada bloque termina en `### VERIFICAR fin tarea=final rojo=0 exit=0`. Ambos registros son idénticos. El run `47350100249` permanece como antecedente de `a86a7d8`.

Si se agota la espera, registrar `CI sin ejecutar`. Si la causa es el límite de Docker Hub, el arquitecto puede reejecutar una vez el run exacto y comprobar el intento nuevo completo. Si se repite, registrar `límite de Docker Hub`. Si falla la preparación, el runner o una aserción, registrar SHA, run, intento, paso y diagnóstico sin valores sensibles. Una aserción de producto fallida mantiene el cierre pendiente.

## Tarea 5: Revisar y registrar el paquete `d21aff7..cac800b` [REPETIDO]

**Archivos**. El arquitecto usa `$STATE/base.txt` y permite que `claude-arquitecto.sh` genere `$STATE/diff.patch`, `$STATE/log.txt`, `$STATE/cambiados.txt`, `$STATE/sin-commit.txt`, `revisado-head.txt` y los demás artefactos normales de revisión. `verificar.sh` anexa el resultado a `$WORK/verificacion.txt` y `$STATE/verificacion.espejo`. Conservar las revisiones anteriores y usar la sustitución versionada de plan que hace el replanteo. El plan nuevo debe estar en `$STATE/plan.md` y `$WORK/plan.md`. El incremento de `plan-version.txt` frente a `revisado-version.txt` activa la revisión completa. [Reemplazo versionado](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1015) · [Selección de revisión completa](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1205)

**Test completo de alcance y del paquete**. Cargar las dos funciones. `alcance_r3` puede ejecutarse de inmediato y debe imprimir `Alcance r3: OK`, con salida `0`. `comprobar_paquete` se ejecuta después del revisor. Comprueba el diff ordinario byte a byte, los SHA del log en orden, la ausencia de cambios pendientes y que una ronda nueva haya escrito las marcas.

```bash
alcance_r3() {
  test "$(git rev-parse "$OBJ^")" = "$T2" &&
  test "$(git rev-list --count "$T2..$OBJ")" = 1 &&
  test "$(git rev-list --reverse "$BASE..$OBJ")" = "$(printf '%s\n' "$T1" "$T2" "$OBJ")" &&
  test "$(git diff --numstat "$T2" "$OBJ")" = \
    "$(printf '13\t0\ttests/ci-tests-reales.bats\n3\t3\ttests/islas.bats')" &&
  printf '%s\n' 'Alcance r3: OK'
}

comprobar_paquete() {
  local anterior=$1 actual
  alcance_r3 &&
  test "$(git rev-parse HEAD)" = "$OBJ" &&
  test -z "$(git --no-optional-locks status --porcelain=v1)" &&
  test "$(cat "$STATE/base.txt")" = "$BASE" &&
  git diff --no-ext-diff --no-textconv "$BASE" "$OBJ" | cmp -s - "$STATE/diff.patch" &&
  test "$(sed -n 's/^commit \([0-9a-f]\{40\}\)$/\1/p' "$STATE/log.txt")" = \
    "$(printf '%s\n' "$OBJ" "$T2" "$T1")" &&
  test -f "$STATE/sin-commit.txt" &&
  test ! -s "$STATE/sin-commit.txt" &&
  test "$(cat "$STATE/revisado-head.txt")" = "$OBJ" &&
  cmp -s "$STATE/plan-version.txt" "$STATE/revisado-version.txt" &&
  actual=$(cat "$STATE/ronda.txt") &&
  [[ $actual =~ ^[0-9]+$ && $anterior =~ ^[0-9]+$ ]] &&
  (( 10#$actual > 10#$anterior )) &&
  test -s "$STATE/revision-$actual.md"
}

alcance_r3
```

**Comando de entrega**. Ejecutar tras comprobar los tres verdes nuevos de la Tarea 4. Mantener la raíz original del worktree, que el arnés usa para resolver `$STATE`. Si ya está separado en `OBJ`, ejecutar ahí mismo. Si está en otra posición limpia, el bloque guarda y restaura la posición inicial. Ejecutar el revisor fuera de `verificar.sh`, de modo que lea un registro con todos sus bloques cerrados. Solo después registrar el resultado real capturado.

```bash
(
  set -euo pipefail
  alcance_r3
  test -z "$(git --no-optional-locks status --porcelain=v1)"
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
  cmp -s "$STATE/plan.md" "$WORK/plan.md"
  test "$(grep -cx PLAN_LISTO "$STATE/plan.md")" = 1
  bash "$S/comprobar-patrones.sh" "$STATE/plan.md"

  entrada=$(git rev-parse HEAD)
  rama_entrada=$(git branch --show-current)
  if [[ $entrada != "$OBJ" || -n $rama_entrada ]]; then
    git switch --detach "$OBJ"
    restaurar_entrada() {
      local rc=$?
      if [[ -n $rama_entrada ]]; then
        git switch "$rama_entrada" || exit 1
      else
        git switch --detach "$entrada" || exit 1
      fi
      test "$(git rev-parse HEAD)" = "$entrada" || exit 1
      exit "$rc"
    }
    trap restaurar_entrada EXIT
  fi

  test "$(git rev-parse HEAD)" = "$OBJ"
  test -z "$(git --no-optional-locks status --porcelain=v1)"
  if [[ $(cat "$STATE/base.txt") != "$BASE" ]]; then
    printf '%s\n' "$BASE" >"$STATE/base.txt"
  fi
  bash "$S/comprobar-entrega.sh" "$STATE/plan.md" "$WORK/verificacion.txt" \
    "$STATE/cambiados.txt" "$STATE/sin-commit.txt" "$STATE/verificacion.espejo"

  antes=$(cat "$STATE/ronda.txt")
  rc=0
  ARQ_REPLAN_AUTO=0 bash "$S/claude-arquitecto.sh" revisar "$SLUG" || rc=$?
  printf 'revisar_exit=%d\n' "$rc"
  if (( rc == 4 )); then
    comprobar_paquete "$antes"
    rc=0
    ARQ_REPLAN_AUTO=0 bash "$S/claude-arquitecto.sh" confirmar "$SLUG" || rc=$?
    printf 'confirmar_exit=%d\n' "$rc"
  fi
  (( rc == 0 )) || exit "$rc"
  comprobar_paquete "$antes"

  defs=$(declare -f alcance_r3 comprobar_paquete)
  printf -v vars 'BASE=%q T1=%q T2=%q OBJ=%q STATE=%q' "$BASE" "$T1" "$T2" "$OBJ" "$STATE"
  printf -v llamada 'comprobar_paquete %q' "$antes"
  printf -v salida 'printf %q %q %q %q' \
    'Entrega comprobada: base=%s cierre=%s revisión_exit=%d\n' "$BASE" "$OBJ" "$rc"
  bash "$S/verificar.sh" "$SLUG" 5 \
    "set -euo pipefail"$'\n'"$vars"$'\n'"$defs"$'\n'"$llamada"$'\n'"$salida"
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
)
```

**Aceptación verificable**. La revisión nueva identifica `cac800b` y cita los tres bloques remotos del mismo intento. `revisado-head.txt` contiene `OBJ` y la versión revisada coincide con la del plan. Si hubo aprobación provisional, la segunda opinión independiente también queda aprobada en `OBJ`. El bloque de tarea 5 contiene `Entrega comprobada: base=d21aff7c9de903ad85087d821ef9ace9a3863005 cierre=cac800b60f8688276785ee6c58ce896c1b44a30c revisión_exit=0` y termina en `### VERIFICAR fin tarea=5 rojo=0 exit=0`. Una revisión con cambios, una compuerta fallida o una confirmación pendiente dejan la entrega abierta. La posición original de `HEAD` se conserva al salir.

## Fuera de alcance

- Crear, reordenar, reescribir o incorporar commits. Cambiar código, workflows, guardas, reglas de producción o el número de pruebas. La ampliación a 35 guardas y los cambios posteriores de `a86a7d8` pertenecen a otro carril.
- Mover la rama compartida, reabrir el PR #82, abrir otro PR, hacer force-push o fusionar. La alternativa autorizable se limita a la referencia nueva exacta para el dispatch.
- Ejecutar Docker, `unshare`, la suite Bats completa o CI/CD en el Xeon. Cambiar `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- Usar `sellar` para reemplazar el plan durante este cierre. Editar manualmente la evidencia, el espejo o la marca de revisión. Borrar rondas, eludir compuertas o tocar registros de otros carriles.
- Leer archivos de credenciales, llaves, `.env` o contenido sops descifrado. Registrar logs crudos o valores sensibles.

PLAN_LISTO
# Plan de cierre de `ci-tests-reales-r3`

## Diagnóstico

- `HEAD` está separado en `cac800b60f8688276785ee6c58ce896c1b44a30c` y el árbol está limpio. El rango `d21aff7..cac800b` contiene solo `993da24`, `fefa78c` y `cac800b`, en ese orden. La rama `bugfix/ci-tests-reales` apunta a `a86a7d8`, que fue la cabeza fusionada del PR #82 en `38a30d33`. El `base.txt`, `revisado-head.txt` y `diff.patch` actuales ya corresponden al cierre correcto. El registro todavía termina con `Alcance r3: OK`, sin una salida que acredite el resultado de `revisar` para ese paquete. [base.txt](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/base.txt:1) · [revisado-head.txt](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revisado-head.txt:1) · [Registro](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:211)
- Las 25 guardas pasan por `saltar_o_fallar`. El job `Tests (bats)` prepara las imágenes por digest, habilita los user namespaces y pasa `TESTS_REALES=1` a `make test` en GitHub. Los dos tests de netns cargan reglas con UID `0` porque los rangos y otros UID quedan fuera del mapa de `unshare -rn`. El segundo conserva la aserción `cerrado abre`. [tests/ayudante.bash](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/ayudante.bash:119) · [.github/workflows/ci.yml](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.github/workflows/ci.yml:139) · [tests/islas.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:898) · [Aserción de red](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:1124)
- El registro atribuye los tres jobs verdes a `47285835532`, intento `1`. Falta comprobar que **los metadatos de ese intento** contienen `.pull_requests[].number == 82`. La prueba sintética registrada nunca invoca `validar_run`. El bloque de Bats usa una ventana de tiempo truncada a segundos y puede tomar líneas de pasos vecinos. La pertenencia del commit al PR y el nombre de la rama tampoco acreditan la asociación del run con el PR. [Prueba sintética anterior](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:183) · [Paso 3](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:191) · [Paso 4b](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:202)
- La compuerta pasa hoy porque comprueba el último resultado por tarea y comando. La revisión 2 exigió verdes de las Tareas 4 y 5, pero el verde mecánico actual no resuelve los hallazgos de la revisión 3. El revisor genera el diff desde `base.txt` contra el árbol activo y genera el log desde `base.txt..HEAD`. Solo escribe la marca de revisión después de recibir una respuesta del revisor. [Revisión 2](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-2.md:1) · [Revisión 3](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-3.md:1) · [comprobar-entrega.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:110) · [Generación del paquete](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1138) · [Marca revisada](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1288)

## Patrones de diseño (Refactoring Guru)

**No**. El cierre verifica evidencia de CI y un rango de commits ya construido mediante los comandos existentes.

## Cambios al plan

- El verde histórico de la Tarea 2 exige cinco `ok` en `tests/runners-ci.bats`. El criterio anterior de seis es imposible para `fefa78c`, cuyo archivo define cinco pruebas. Conservar el registro tal como salió. La versión `1.38.0` se comprueba en silencio con `grep -q`. [tests/runners-ci.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/runners-ci.bats:40) · [Verde histórico](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/verificacion.txt:54)
- Se mantiene el criterio vigente de acreditar una ejecución histórica del PR #82 para el SHA exacto o, si esa evidencia no se puede recuperar, una ejecución manual explícita sobre el mismo SHA. El `headRefOid` actual del PR fusionado ya no puede acreditar aquella cabeza histórica. Se mantienen los tres jobs obligatorios, el límite de espera de 5.400 segundos y las comprobaciones de los pasos 4a y 4b.
- El cierre requiere cero cambios versionados nuevos. El arreglo de `cac800b` ocupa 2.741 bytes. El diff histórico completo ocupa 21.408 bytes porque incluye las dos tareas anteriores. El revisor debe recibir ese diff íntegro.

Ejecutar desde la raíz indicada. Cargar estas variables en la misma sesión Bash en que se ejecuten los bloques.

```bash
cd /home/cesar/ai-worktrees/infra-contabo-ci-tests-reales
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
SLUG=ci-tests-reales-r3
WORK="$PWD/.superpowers/minimax/$SLUG"
STATE=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3
BASE=d21aff7c9de903ad85087d821ef9ace9a3863005
T1=993da2498053956793816c72aa1f8872f7b67d56
T2=fefa78cc0e44eb568ca460cc0da4cef4ebc14e84
OBJ=cac800b60f8688276785ee6c58ce896c1b44a30c
REPO=Hefesto-spa/infra-contabo
RAMA=bugfix/ci-tests-reales
REF=ci-evidence/ci-tests-reales-r3-cac800b
```

Las Tareas 1–3 y los dos escaneos locales ya están cumplidos. Conservar los registros históricos. Si es imprescindible repetir un verde local, usar el árbol limpio en `OBJ` y ejecutar primero `~/bin/carga-segura ci-tests-reales-r3-espera -- true`. Con un `75` de `verificar.sh`, esperar al verificador activo y repetir el mismo comando. Con un `65` por bloque abierto, registrar el bloqueo y detener la entrega.

## Tarea 1: Conservar las 25 guardas y su prueba de contrato

**Archivos históricos de `993da24`**. `tests/ayudante.bash`, `tests/ci-tests-reales.bats`, `tests/borde.bats`, `tests/hefesto-gw-compose.bats`, `tests/islas-admin-vpn.bats`, `tests/islas-cloudflared.bats`, `tests/islas-ip-cliente.bats`, `tests/islas.bats`, `tests/portal-tunel-compose.bats` y `tests/vpn-acceso-caddy.bats`. Cero archivos que editar.

**Contrato**. `saltar_o_fallar()` recibe el motivo en `"$*"`. Con `TESTS_REALES=1` escribe `TESTS_REALES=1: este test no se salta en el CI: %s\n` en stderr y retorna `1`. En los demás casos llama a `skip "$*"`. Las 25 sustituciones conservan los motivos originales.

**TDD completo**, ya en `tests/ci-tests-reales.bats` con `load ayudante`.

```bash
@test "guardas: ningún test salta por docker, compose, imagen o unshare sin pasar por saltar_o_fallar" {
  run grep -rnE 'skip "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  local otros=()
  for f in "$RAIZ"/tests/*.bats; do [[ $f == */ci-tests-reales.bats ]] || otros+=("$f"); done
  [ "$(grep -hoE 'saltar_o_fallar "sin (docker|docker compose|la imagen|unshare)' "${otros[@]}" | wc -l)" -eq 25 ]
  [ "$(grep -hoE 'saltar_o_fallar "' "${otros[@]}" | wc -l)" -eq 25 ]
}

@test "guardas: sin TESTS_REALES el test se salta; con TESTS_REALES=1 falla y dice por qué" {
  local f="$BATS_TEST_TMPDIR/guarda.bats"
  printf '%s\n' '#!/usr/bin/env bats' "load $RAIZ/tests/ayudante" \
    '@test "sonda" { false || saltar_o_fallar "sin la imagen x en este equipo"; }' >"$f"
  run env -u TESTS_REALES bats "$f"
  [ "$status" -eq 0 ]
  [[ $output == *"# skip sin la imagen x"* ]]
  run env TESTS_REALES=1 bats "$f"
  [ "$status" -ne 0 ]
  [[ $output == *"not ok 1 sonda"* ]]
  [[ $output == *"TESTS_REALES=1: este test no se salta"* ]]
}
```

**Verificación y aceptación**. Conservar las líneas 1–43 de `$WORK/verificacion.txt`. El rojo falla en ambas pruebas con las guardas y el ayudante de la base y termina con `rojo=1 exit=1`. El verde funcional devuelve `1..2`, dos `ok` y `exit=0`. Los verdes de diff acreditan 25 sustituciones exactas y cero eliminaciones en el ayudante.

```bash
bash "$S/verificar.sh" "$SLUG" 1 '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
```

## Tarea 2: Conservar la preparación del runner de GitHub

**Archivos históricos de `fefa78c`**. `.github/workflows/ci.yml` y `tests/ci-tests-reales.bats`. Cero archivos que editar.

**Contrato**. Insertar la preparación antes de `make test` en `jobs.bats` fue el cambio de `fefa78c`. `CI_IMAGEN_CADDY` usa el tag y digest de `roles/borde/defaults/main.yml`. `CI_IMAGEN_CLOUDFLARED` coincide con `IMAGEN_CF` y con `roles/islas/defaults/main.yml`. Las referencias exactas están en `.github/workflows/ci.yml:36–38` de `OBJ`. La condición del paso y la variable del paso de Bats son, respectivamente, `if: runner.environment == 'github-hosted'` y `TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}`.

**TDD completo**, ya en `tests/ci-tests-reales.bats` con `load ayudante`.

```bash
CI_YML="$RAIZ/.github/workflows/ci.yml"
CADDY_DIGEST="caddy:$(yq .borde_imagen_version "$RAIZ/roles/borde/defaults/main.yml")@$(yq .borde_imagen_digest "$RAIZ/roles/borde/defaults/main.yml")"

@test "ci: el job bats descarga las imágenes por digest, habilita userns y activa TESTS_REALES solo en GitHub" {
  local j paso cf v
  [ "$(yq '.env.CI_IMAGEN_CADDY' "$CI_YML")" = "$CADDY_DIGEST" ]
  cf=$(sed -n "s/^IMAGEN_CF='\(.*\)'$/\1/p" "$RAIZ/tests/islas-cloudflared.bats")
  [[ $cf == *@sha256:* ]]
  [ "$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")" = "$cf" ]
  grep -qx "  $cf" "$RAIZ/roles/islas/defaults/main.yml"
  j=$(yq -o json '.jobs.bats' "$CI_YML")
  paso=$(jq -c '.steps[] | select(.name == "Preparar imágenes y user namespaces para los tests reales")' <<<"$j")
  [ -n "$paso" ]
  [ "$(jq -r '.if' <<<"$paso")" = "runner.environment == 'github-hosted'" ]
  run jq -r '.run' <<<"$paso"
  [[ $output == *'docker pull "$CI_IMAGEN_CADDY"'* ]]
  [[ $output == *'docker tag "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine'* ]]
  [[ $output == *'docker pull "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [ "$(head -n1 <<<"$output")" = "set -euo pipefail" ]
  [ "$(tail -n1 <<<"$output")" = "unshare -rn true" ]
  [[ $output == *"sudo modprobe -a nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT"* ]]
  [[ $output == *"for m in nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT; do"* ]]
  [[ $output == *$'ipt_REJECT; do\n  modinfo -n "$m" > /dev/null 2>&1 || echo "falta módulo: $m"\ndone\nsudo modprobe -a '* ]]
  [[ $output == *'docker image inspect "$CI_IMAGEN_CADDY" caddy:2.11.4-alpine "$CI_IMAGEN_CLOUDFLARED"'* ]]
  [[ $output == *"sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0"* ]]
  while read -r v; do
    [[ $(yq ".env.$v" "$CI_YML") =~ @sha256:[0-9a-f]{64}$ ]] || { echo "pull sin digest: $v"; false; }
  done < <(jq -r '.run' <<<"$paso" | sed -n 's/^ *docker pull "\$\([A-Z_]*\)"$/\1/p')
  [ "$(jq -r '.run' <<<"$paso" | grep -c 'docker pull')" -eq 2 ]
  [ "$(jq -r '.run' <<<"$paso" | grep -cE 'docker pull "\$[A-Z_]+"$')" -eq 2 ]
  [ "$(jq '[.steps[].name] | index("Preparar imágenes y user namespaces para los tests reales")' <<<"$j")" -lt \
    "$(jq '[.steps[] | (.run // "") | test("make test")] | index(true)' <<<"$j")" ]
  [ "$(jq -r '.steps[] | select((.run // "") | test("make test")) | .env.TESTS_REALES' <<<"$j")" = \
    "\${{ runner.environment == 'github-hosted' && '1' || '' }}" ]
}

@test "ci: cada guarda de imagen pide caddy:2.11.4-alpine o la cloudflared del CI, nada más" {
  local f v val cf n=0
  cf=$(yq '.env.CI_IMAGEN_CLOUDFLARED' "$CI_YML")
  for f in "$RAIZ"/tests/*.bats; do
    [[ $f == */ci-tests-reales.bats ]] && continue
    while read -r v; do
      n=$((n + 1))
      while read -r val; do
        val=${val#\"}; val=${val%\"}; val=${val#\'}; val=${val%\'}
        [[ $val =~ ^\$\{[A-Z_]+:-(.*)\}$ ]] && val=${BASH_REMATCH[1]}
        [[ $val == caddy:2.11.4-alpine || $val == "$cf" ]] || { echo "$f: $v=$val"; false; }
      done < <(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")
      [ -n "$(sed -n "s/^ *$v=\(.*\)$/\1/p" "$f")" ] || { echo "$f: $v sin asignación"; false; }
    done < <(grep -oE 'saltar_o_fallar "sin la imagen \$[A-Za-z_]+' "$f" | sed 's/.*\$//' | sort -u)
  done
  [ "$n" -eq 7 ]
}
```

**Verificación y aceptación**. Conservar las líneas 44–66 del registro. El rojo falla con el workflow de `993da24`. El verde funcional muestra `1..2`, dos `ok`, luego `1..5`, cinco `ok` de `tests/runners-ci.bats` y `exit=0`. El verde de diff acredita que el workflow solo agrega líneas y que el commit contiene los dos archivos de esta tarea.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
```

## Tarea 3: Conservar el arreglo de los dos tests de netns

**Archivos históricos de `cac800b`**. `tests/islas.bats` y `tests/ci-tests-reales.bats`. Cero archivos que editar.

**Contrato**. Las tres líneas del arreglo son `tests/islas.bats:898`, `:900` y `:1108`. Se conservan `iptables-restore --test`, la aserción `cerrado abre` y la plantilla de producción.

```bash
  sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' <<<"$output"
```

**TDD completo**, ya al final de `tests/ci-tests-reales.bats`.

```bash
@test "netns: las reglas cargadas en unshare -rn solo usan --uid-owner 0 (ni rangos ni otros uid)" {
  # En unshare -rn solo el uid 0 está mapeado: un rango (2100-2199 queda 0-2199) o un uid como 65000 da EINVAL en
  # RULE_APPEND (CI run 47278299083, tests 977 y 988). En el Xeon esos tests se saltan: este los cuida en local.
  local f="$RAIZ/tests/islas.bats"
  [ "$(grep -cF 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$f")" -eq 2 ]
  run grep -nF -- '--uid-owner 65000' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  run grep -nF 's/--uid-owner [0-9]+/--uid-owner 0/' "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # Si la carga de t0.rules falla, el test muestra la salida de iptables-restore.
  [ "$(grep -A1 -F "t0.rules' && iptables -S ISLAS-SALIDA\"" "$f" | tail -n1)" = '  [ "$status" -eq 0 ] || { echo "$output"; false; }' ]
}
```

**Verificación y aceptación**. Conservar las líneas 67–86. El rojo falla en la primera aserción con `tests/islas.bats` de `fefa78c`. Los verdes devuelven `1..1` con un `ok`, `1..5` con cinco `ok` sin saltos y una comprobación silenciosa de 87 tests y `3` adiciones y `3` eliminaciones en `tests/islas.bats`. Los tres terminan en `exit=0`.

```bash
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'test "$(bats --count tests/islas.bats)" -eq 87 && test "$(git diff --numstat fefa78c cac800b -- tests/islas.bats)" = "$(printf "3\t3\ttests/islas.bats")"'"'"''
```

**Final local cumplido**. Conservar los dos verdes de las líneas 87–102. El esperado de cada comando es `exit=0`.

```bash
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- red-team-fuzzer .'
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- universal-pattern-detector --with-semgrep .'
```

## Tarea 4: Acreditar los pasos 3, 4a y 4b del mismo intento [REPETIDO]

**Archivos**. Anexar únicamente mediante `verificar.sh` a `$WORK/verificacion.txt` y `$STATE/verificacion.espejo`. Usar `$WORK/bloqueo.md` si hay un impedimento concreto. El arquitecto ejecuta las operaciones de GitHub con la sesión autorizada. MiniMax verifica el registro y su espejo. Cero archivos versionados que crear o modificar.

### 4.1. Cargar el verificador literal

`validar_run SHA RUN INTENTO EVENTO` recibe por stdin el JSON del endpoint de intentos. `validar_tap` recibe por stdin la salida de `gh run view --log`. El código de `gh` 2.106.0 antepone a cada línea `job<TAB>paso<TAB>` y usa `UNKNOWN STEP` cuando falta la asociación. Usar igualdad literal de los dos campos y exigir que toda la evidencia proceda de las líneas seleccionadas. [Código de `gh run view` 2.106.0](https://github.com/cli/cli/blob/v2.106.0/pkg/cmd/run/view/view.go#L537-L555)

```bash
validar_run() {
  jq -e --arg sha "$1" --argjson r "$2" --argjson a "$3" --arg e "$4" '
    .id == $r and .run_attempt == $a and .head_sha == $sha
    and .path == ".github/workflows/ci.yml"
    and .status == "completed" and .conclusion == "success" and .event == $e
    and (if $e == "pull_request" then
      .head_branch == "bugfix/ci-tests-reales" and any(.pull_requests[]?; .number == 82)
    else
      $e == "workflow_dispatch" and .head_branch == "ci-evidence/ci-tests-reales-r3-cac800b"
    end)
  ' >/dev/null
}

validar_tap() {
  awk -F '\t' '
    BEGIN {
      n[1] = "firewall isla→isla: iptables-restore acepta el bloque (en un netns propio, sin tocar el host)"
      n[2] = "firewall islas: en un netns, el uid de isla no abre un puerto local y sí el resolver (iptables real)"
      n[3] = "imagen real: lee el token del archivo con raíz de solo lectura, sin capacidades y como 65532 (sin red)"
      n[4] = "plantilla sitios: Caddy real valida el bloque y pone los nombres exactos antes que el comodín"
    }
    $1 == "Tests (bats)" && $2 == "Correr los tests (make test)" {
      sub(/^[^\t]*\t[^\t]*\t/, "")
      sub(/^[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[^[:space:]]+[[:space:]]/, "")
      sub(/\r$/, "")
      if ($0 ~ /^[[:space:]]*TESTS_REALES: 1[[:space:]]*$/) real = 1
      if ($0 ~ /^[[:space:]]*not ok [0-9]+([[:space:]]|$)/) fallo = 1
      if ($0 ~ /TESTS_REALES=1: este test no se salta/) fallo = 1
      if (tolower($0) ~ /#[[:space:]]*skip[[:space:]]+(sin (docker|la imagen|unshare)|unshare sin permisos|docker no está instalado|dockerd no está instalado)/) fallo = 1
      if ($0 ~ /^[[:space:]]*ok [0-9]+[[:space:]]+/) {
        sub(/^[[:space:]]*ok [0-9]+[[:space:]]+/, "")
        sub(/[[:space:]]+$/, "")
        for (i = 1; i <= 4; i++) {
          if ($0 == n[i]) vistos[i]++
          if (index($0, n[i]) == 1 && tolower($0) ~ /#[[:space:]]*skip/) fallo = 1
        }
      }
    }
    END {
      for (i = 1; i <= 4; i++) if (vistos[i] != 1) fallo = 1
      if (!real || fallo) exit 1
      print "TESTS_REALES=1"
      for (i = 1; i <= 4; i++) print "ok " n[i]
    }'
}

paso_remoto() {
  local paso=$1 r=$2 a=$3 evento=$4 sha=$5 repo=$6
  local intento jobs job id nombre vinculo
  [[ $r =~ ^[1-9][0-9]*$ && $a =~ ^[1-9][0-9]*$ ]] || return 1
  intento=$(gh api "repos/$repo/actions/runs/$r/attempts/$a" 2>/dev/null) ||
    { printf '%s\n' 'API: intento no disponible'; return 1; }
  validar_run "$sha" "$r" "$a" "$evento" <<<"$intento" ||
    { printf '%s\n' 'Intento rechazado por identidad, asociación o resultado'; return 1; }

  if [[ $evento == pull_request ]]; then
    vinculo=$(jq -er '[.pull_requests[].number] | map(select(. == 82)) | first' <<<"$intento") || return 1
    printf 'asociacion_pr=%s fuente=actions/runs/%s/attempts/%s\n' "$vinculo" "$r" "$a"
  else
    vinculo=$(jq -er '.head_branch' <<<"$intento") || return 1
    printf 'ejecucion_manual=%s fuente=actions/runs/%s/attempts/%s\n' "$vinculo" "$r" "$a"
  fi

  jobs=$(gh api --paginate --slurp \
    "repos/$repo/actions/runs/$r/attempts/$a/jobs?per_page=100" 2>/dev/null |
    jq -ce '[.[] | .jobs[]]') ||
    { printf '%s\n' 'API: jobs del intento no disponibles'; return 1; }

  jq -e --arg sha "$sha" --argjson run "$r" '
    . as $jobs |
    length > 0
    and all(.[]; .head_sha == $sha and .run_id == $run and .status == "completed"
      and (.conclusion == "success" or .conclusion == "skipped" or .conclusion == "neutral"))
    and all(["Tests (bats)", "Lint (yamllint, ansible-lint, shellcheck)", "Secretos (gitleaks)"][];
      . as $nombre |
      [$jobs[] | select(.name == $nombre)] | length == 1 and .[0].conclusion == "success")
  ' >/dev/null <<<"$jobs" ||
    { printf '%s\n' 'Jobs: identidad o conclusiones rechazadas'; return 1; }

  printf 'paso=%s sha=%s run=%s intento=%s evento=%s\n' "$paso" "$sha" "$r" "$a" "$evento"
  if [[ $paso == 3 ]]; then
    jq -r '.[] | [(if .conclusion == "success" then "pass" else "skipping" end), .name] | @tsv' <<<"$jobs"
    return
  fi

  job=$(jq -ce '.[] | select(.name == "Tests (bats)")' <<<"$jobs") || return 1
  id=$(jq -er '.id | select(type == "number" and . > 0)' <<<"$job") || return 1
  printf 'job=%s\n' "$id"
  case "$paso" in
    4a) nombre='Preparar imágenes y user namespaces para los tests reales' ;;
    4b) nombre='Correr los tests (make test)' ;;
    *) return 1 ;;
  esac
  jq -er --arg nombre "$nombre" '
    [.steps[] | select(.name == $nombre)] |
    select(length == 1 and .[0].conclusion == "success") |
    .[0] | "success \(.name)"
  ' <<<"$job" || return 1
  if [[ $paso == 4b ]]; then
    gh run view -R "$repo" --attempt "$a" --job "$id" --log 2>/dev/null |
      validar_tap ||
      { printf '%s\n' 'Bats: evidencia exacta del paso no disponible o rechazada'; return 1; }
  fi
}
```

### 4.2. Ejecutar y registrar el TDD completo

El fixture llama a las mismas funciones que usa el remoto. Cada mutación debe provocar un rechazo. La prueba de otro paso y la de otro job conservan timestamps y contenido idénticos para detectar un filtro que use solo tiempo o solo uno de los nombres.

```bash
test_remoto() {
  local sha=$1 datos mutado tap filas prefijo paso job
  datos=$(jq -nc --arg sha "$sha" '{
    id:42, run_attempt:1, head_sha:$sha, path:".github/workflows/ci.yml",
    event:"pull_request", head_branch:"bugfix/ci-tests-reales",
    status:"completed", conclusion:"success", pull_requests:[{number:82}]
  }') || return 1
  validar_run "$sha" 42 1 pull_request <<<"$datos" || return 1

  local mutacion
  for mutacion in '.head_sha = "otro"' '.pull_requests = [{number:83}]' \
    '.pull_requests = []' '.run_attempt = 2'; do
    mutado=$(jq -ce "$mutacion" <<<"$datos") || return 1
    if validar_run "$sha" 42 1 pull_request <<<"$mutado"; then return 1; fi
  done

  mutado=$(jq -ce '
    .event="workflow_dispatch" |
    .head_branch="ci-evidence/ci-tests-reales-r3-cac800b" | .pull_requests=[]
  ' <<<"$datos") || return 1
  validar_run "$sha" 42 1 workflow_dispatch <<<"$mutado" || return 1
  if validar_run "$sha" 42 1 pull_request <<<"$mutado"; then return 1; fi

  job='Tests (bats)'
  paso='Correr los tests (make test)'
  prefijo="$job"$'\t'"$paso"$'\t'
  tap='  TESTS_REALES: 1
ok 977 firewall isla→isla: iptables-restore acepta el bloque (en un netns propio, sin tocar el host)
ok 988 firewall islas: en un netns, el uid de isla no abre un puerto local y sí el resolver (iptables real)
ok 944 imagen real: lee el token del archivo con raíz de solo lectura, sin capacidades y como 65532 (sin red)
ok 992 plantilla sitios: Caddy real valida el bloque y pone los nombres exactos antes que el comodín'
  filas=$(awk -v p="$prefijo" '{print p "2026-12-01T12:00:00.1234567Z " $0}' <<<"$tap") || return 1
  validar_tap <<<"$filas" || return 1

  local caso
  for caso in "${filas//"$paso"/Otro paso}" "${filas//"$job"/Otro job}" \
    "${filas/TESTS_REALES: 1/TESTS_REALES: 0}" "${filas/ok 988/not ok 988}" \
    "${filas/(iptables real)/(iptables real) # SKIP motivo}" "${filas%$'\n'*}" \
    "$filas"$'\n'"${filas##*$'\n'}" \
    "$filas"$'\n'"${prefijo}ok 993 otro # skip dockerd no está instalado" \
    "$filas"$'\n'"${prefijo}not ok 999 otro test" \
    "$filas"$'\n'"${prefijo}TESTS_REALES=1: este test no se salta en el CI"; do
    if validar_tap >/dev/null <<<"$caso"; then return 1; fi
  done

  printf '%s\n' 'Pruebas del verificador remoto v3: OK'
}

(
  set -euo pipefail
  defs=$(declare -f validar_run validar_tap test_remoto)
  printf -v llamada 'test_remoto %q' "$OBJ"
  cmd="set -euo pipefail"$'\n'"$defs"$'\n'"$llamada"
  bash -c "$cmd"
  bash "$S/verificar.sh" "$SLUG" 4 "$cmd"
)
```

Esperado en el bloque registrado de tarea `4` y salida `0`: `TESTS_REALES=1`, cuatro líneas `ok` con los títulos de `n[1]` a `n[4]`, `Pruebas del verificador remoto v3: OK` y `### VERIFICAR fin tarea=4 rojo=0 exit=0`.

### 4.3. Resolver el intento y registrar los tres verdes

1. Probar primero `R=47285835532`, `A=1`, `EVENTO=pull_request`. Consultar directamente el endpoint del intento y extraer solo los campos necesarios. Un `82` en `prs` permite probar ese candidato con el verificador. Una lista vacía o un número distinto exige buscar otro candidato. [API del intento](https://docs.github.com/en/rest/actions/workflow-runs#get-a-workflow-run-attempt)

   ```bash
   R=47285835532
   A=1
   EVENTO=pull_request
   gh api "repos/$REPO/actions/runs/$R/attempts/$A" \
     --jq '{id,run_attempt,head_sha,path,event,status,conclusion,prs:[.pull_requests[]?.number]}'
   ```

2. Si el primer candidato queda descartado o su log carece de las etiquetas requeridas, buscar otros runs exactos. Probar los intentos completados que cumplan la asociación, empezando por el más reciente. Para un candidato pendiente usar `timeout 5400 gh run watch "$R" -R "$REPO" --interval 300 --exit-status` y volver a consultar su intento. Si falla el acceso a la API, registrar el bloqueo. [API de runs por workflow](https://docs.github.com/en/rest/actions/workflow-runs#list-workflow-runs-for-a-workflow)

   ```bash
   (
     set -euo pipefail
     gh api --method GET --paginate --slurp "repos/$REPO/actions/workflows/ci.yml/runs" \
       -f head_sha="$OBJ" -f event=pull_request -f branch="$RAMA" -F per_page=100 |
       jq -r --arg sha "$OBJ" '
         [.[] | .workflow_runs[] |
           select(.head_sha == $sha and any(.pull_requests[]?; .number == 82))] |
         sort_by(.id) | reverse | .[] |
         [.id, .run_attempt, .status, (.conclusion // "-")] | @tsv'
   )
   ```

3. Si la evidencia histórica no se puede recuperar, usar la alternativa manual ya prevista. El arquitecto autorizado verifica en GitHub que `ci.yml` está habilitado y que la variable `RUNNER_CI` está ausente o difiere de `xeon`. Buscar primero un dispatch reutilizable con el comando de abajo. Crear la referencia solo si no existe. Si existe, comprobar su destino. Ante un destino distinto, detenerse. Ejecutar el dispatch solo si la ref apunta a `OBJ` y la lista no contiene un dispatch reutilizable. Después de un dispatch nuevo, consultar cada 30 segundos hasta cinco minutos para obtener su ID. Esperar con el mismo límite de 5.400 segundos. Usar `EVENTO=workflow_dispatch` y el ID y número de intento del dispatch. [Evento `workflow_dispatch`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch)

   ```bash
   gh run list -R "$REPO" --workflow ci.yml --branch "$REF" --commit "$OBJ" \
     --event workflow_dispatch --limit 20 \
     --json databaseId,attempt,headSha,status,conclusion
   ```

   Solo si falta la referencia:

   ```bash
   gh api --method POST "repos/$REPO/git/refs" \
     -f ref="refs/heads/$REF" -f sha="$OBJ" --jq '.object.sha'
   ```

   Esperado en la creación: `cac800b60f8688276785ee6c58ce896c1b44a30c`. Para un dispatch nuevo:

   ```bash
   test "$(gh api "repos/$REPO/git/ref/heads/$REF" --jq '.object.sha')" = "$OBJ" &&
     gh workflow run ci.yml -R "$REPO" --ref "$REF"
   ```

4. Fijar `R`, `A` y `EVENTO` una sola vez para el lote. Ejecutar este bloque completo. Los tres comandos pasan primero en lectura antes de abrir los tres bloques `final`. Si alguna consulta falla, diagnosticar antes de reintentar. Si falla la escritura de un bloque, corregir el impedimento y repetir el mismo comando registrado con la misma identidad. La compuerta conserva el último resultado de cada par tarea/comando. [API de jobs por intento](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run-attempt)

   ```bash
   (
     set -euo pipefail
     defs=$(declare -f validar_run validar_tap paso_remoto)
     comandos=()
     for paso in 3 4a 4b; do
       printf -v llamada 'paso_remoto %q %q %q %q %q %q' "$paso" "$R" "$A" "$EVENTO" "$OBJ" "$REPO"
       comandos+=("set -euo pipefail"$'\n'"$defs"$'\n'"$llamada")
     done
     for cmd in "${comandos[@]}"; do bash -c "$cmd"; done
     for cmd in "${comandos[@]}"; do bash "$S/verificar.sh" "$SLUG" final "$cmd"; done
     cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
   )
   ```

**Aceptación verificable**.

- Paso 3, 4a y 4b muestran el mismo SHA, run, intento y evento. Los tres bloques históricos imprimen `asociacion_pr=82 fuente=actions/runs/<R>/attempts/<A>` a partir del JSON validado. Los tres bloques manuales imprimen `ejecucion_manual=ci-evidence/ci-tests-reales-r3-cac800b` y la misma fuente.
- Paso 3 muestra `pass` para `Tests (bats)`, `Lint (yamllint, ansible-lint, shellcheck)` y `Secretos (gitleaks)`. Cada job adicional aparece como `pass` o `skipping`.
- Paso 4a muestra `job=<ID>` y `success Preparar imágenes y user namespaces para los tests reales`. Paso 4b muestra el mismo `job=<ID>`, `success Correr los tests (make test)`, `TESTS_REALES=1` y los cuatro `ok` de la prueba sintética, extraídos por nombre exacto de job y paso, sin saltos. Solo se registran los títulos fijos validados.
- Cada bloque termina en `### VERIFICAR fin tarea=final rojo=0 exit=0`. Ambos registros son idénticos. El run `47350100249` permanece como antecedente de `a86a7d8`.

Si se agota la espera, registrar `CI sin ejecutar`. Si la causa es el límite de Docker Hub, el arquitecto puede reejecutar una vez el run exacto y comprobar el intento nuevo completo. Si se repite, registrar `límite de Docker Hub`. Si falla la preparación, el runner o una aserción, registrar SHA, run, intento, paso y diagnóstico sin valores sensibles. Una aserción de producto fallida mantiene el cierre pendiente.

## Tarea 5: Revisar y registrar el paquete `d21aff7..cac800b` [REPETIDO]

**Archivos**. El arquitecto usa `$STATE/base.txt` y permite que `claude-arquitecto.sh` genere `$STATE/diff.patch`, `$STATE/log.txt`, `$STATE/cambiados.txt`, `$STATE/sin-commit.txt`, `revisado-head.txt` y los demás artefactos normales de revisión. `verificar.sh` anexa el resultado a `$WORK/verificacion.txt` y `$STATE/verificacion.espejo`. Conservar las revisiones anteriores y usar la sustitución versionada de plan que hace el replanteo. El plan nuevo debe estar en `$STATE/plan.md` y `$WORK/plan.md`. El incremento de `plan-version.txt` frente a `revisado-version.txt` activa la revisión completa. [Reemplazo versionado](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1015) · [Selección de revisión completa](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1205)

**Test completo de alcance y del paquete**. Cargar las dos funciones. `alcance_r3` puede ejecutarse de inmediato y debe imprimir `Alcance r3: OK`, con salida `0`. `comprobar_paquete` se ejecuta después del revisor. Comprueba el diff ordinario byte a byte, los SHA del log en orden, la ausencia de cambios pendientes y que una ronda nueva haya escrito las marcas.

```bash
alcance_r3() {
  test "$(git rev-parse "$OBJ^")" = "$T2" &&
  test "$(git rev-list --count "$T2..$OBJ")" = 1 &&
  test "$(git rev-list --reverse "$BASE..$OBJ")" = "$(printf '%s\n' "$T1" "$T2" "$OBJ")" &&
  test "$(git diff --numstat "$T2" "$OBJ")" = \
    "$(printf '13\t0\ttests/ci-tests-reales.bats\n3\t3\ttests/islas.bats')" &&
  printf '%s\n' 'Alcance r3: OK'
}

comprobar_paquete() {
  local anterior=$1 actual
  alcance_r3 &&
  test "$(git rev-parse HEAD)" = "$OBJ" &&
  test -z "$(git --no-optional-locks status --porcelain=v1)" &&
  test "$(cat "$STATE/base.txt")" = "$BASE" &&
  git diff --no-ext-diff --no-textconv "$BASE" "$OBJ" | cmp -s - "$STATE/diff.patch" &&
  test "$(sed -n 's/^commit \([0-9a-f]\{40\}\)$/\1/p' "$STATE/log.txt")" = \
    "$(printf '%s\n' "$OBJ" "$T2" "$T1")" &&
  test -f "$STATE/sin-commit.txt" &&
  test ! -s "$STATE/sin-commit.txt" &&
  test "$(cat "$STATE/revisado-head.txt")" = "$OBJ" &&
  cmp -s "$STATE/plan-version.txt" "$STATE/revisado-version.txt" &&
  actual=$(cat "$STATE/ronda.txt") &&
  [[ $actual =~ ^[0-9]+$ && $anterior =~ ^[0-9]+$ ]] &&
  (( 10#$actual > 10#$anterior )) &&
  test -s "$STATE/revision-$actual.md"
}

alcance_r3
```

**Comando de entrega**. Ejecutar tras comprobar los tres verdes nuevos de la Tarea 4. Mantener la raíz original del worktree, que el arnés usa para resolver `$STATE`. Si ya está separado en `OBJ`, ejecutar ahí mismo. Si está en otra posición limpia, el bloque guarda y restaura la posición inicial. Ejecutar el revisor fuera de `verificar.sh`, de modo que lea un registro con todos sus bloques cerrados. Solo después registrar el resultado real capturado.

```bash
(
  set -euo pipefail
  alcance_r3
  test -z "$(git --no-optional-locks status --porcelain=v1)"
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
  cmp -s "$STATE/plan.md" "$WORK/plan.md"
  test "$(grep -cx PLAN_LISTO "$STATE/plan.md")" = 1
  bash "$S/comprobar-patrones.sh" "$STATE/plan.md"

  entrada=$(git rev-parse HEAD)
  rama_entrada=$(git branch --show-current)
  if [[ $entrada != "$OBJ" || -n $rama_entrada ]]; then
    git switch --detach "$OBJ"
    restaurar_entrada() {
      local rc=$?
      if [[ -n $rama_entrada ]]; then
        git switch "$rama_entrada" || exit 1
      else
        git switch --detach "$entrada" || exit 1
      fi
      test "$(git rev-parse HEAD)" = "$entrada" || exit 1
      exit "$rc"
    }
    trap restaurar_entrada EXIT
  fi

  test "$(git rev-parse HEAD)" = "$OBJ"
  test -z "$(git --no-optional-locks status --porcelain=v1)"
  if [[ $(cat "$STATE/base.txt") != "$BASE" ]]; then
    printf '%s\n' "$BASE" >"$STATE/base.txt"
  fi
  bash "$S/comprobar-entrega.sh" "$STATE/plan.md" "$WORK/verificacion.txt" \
    "$STATE/cambiados.txt" "$STATE/sin-commit.txt" "$STATE/verificacion.espejo"

  antes=$(cat "$STATE/ronda.txt")
  rc=0
  ARQ_REPLAN_AUTO=0 bash "$S/claude-arquitecto.sh" revisar "$SLUG" || rc=$?
  printf 'revisar_exit=%d\n' "$rc"
  if (( rc == 4 )); then
    comprobar_paquete "$antes"
    rc=0
    ARQ_REPLAN_AUTO=0 bash "$S/claude-arquitecto.sh" confirmar "$SLUG" || rc=$?
    printf 'confirmar_exit=%d\n' "$rc"
  fi
  (( rc == 0 )) || exit "$rc"
  comprobar_paquete "$antes"

  defs=$(declare -f alcance_r3 comprobar_paquete)
  printf -v vars 'BASE=%q T1=%q T2=%q OBJ=%q STATE=%q' "$BASE" "$T1" "$T2" "$OBJ" "$STATE"
  printf -v llamada 'comprobar_paquete %q' "$antes"
  printf -v salida 'printf %q %q %q %q' \
    'Entrega comprobada: base=%s cierre=%s revisión_exit=%d\n' "$BASE" "$OBJ" "$rc"
  bash "$S/verificar.sh" "$SLUG" 5 \
    "set -euo pipefail"$'\n'"$vars"$'\n'"$defs"$'\n'"$llamada"$'\n'"$salida"
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
)
```

**Aceptación verificable**. La revisión nueva identifica `cac800b` y cita los tres bloques remotos del mismo intento. `revisado-head.txt` contiene `OBJ` y la versión revisada coincide con la del plan. Si hubo aprobación provisional, la segunda opinión independiente también queda aprobada en `OBJ`. El bloque de tarea 5 contiene `Entrega comprobada: base=d21aff7c9de903ad85087d821ef9ace9a3863005 cierre=cac800b60f8688276785ee6c58ce896c1b44a30c revisión_exit=0` y termina en `### VERIFICAR fin tarea=5 rojo=0 exit=0`. Una revisión con cambios, una compuerta fallida o una confirmación pendiente dejan la entrega abierta. La posición original de `HEAD` se conserva al salir.

## Fuera de alcance

- Crear, reordenar, reescribir o incorporar commits. Cambiar código, workflows, guardas, reglas de producción o el número de pruebas. La ampliación a 35 guardas y los cambios posteriores de `a86a7d8` pertenecen a otro carril.
- Mover la rama compartida, reabrir el PR #82, abrir otro PR, hacer force-push o fusionar. La alternativa autorizable se limita a la referencia nueva exacta para el dispatch.
- Ejecutar Docker, `unshare`, la suite Bats completa o CI/CD en el Xeon. Cambiar `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- Usar `sellar` para reemplazar el plan durante este cierre. Editar manualmente la evidencia, el espejo o la marca de revisión. Borrar rondas, eludir compuertas o tocar registros de otros carriles.
- Leer archivos de credenciales, llaves, `.env` o contenido sops descifrado. Registrar logs crudos o valores sensibles.

PLAN_LISTO
