# Plan de cierre de `ci-tests-reales-r3`

## Diagnóstico

- El cierre de r3 ya existe. `cac800b60f8688276785ee6c58ce896c1b44a30c` tiene como padre directo a `fefa78cc0e44eb568ca460cc0da4cef4ebc14e84`. Su diff mide 2.741 bytes y contiene exactamente tres sustituciones en `tests/islas.bats` y un test estático nuevo en `tests/ci-tests-reales.bats`. Las Tareas 1 y 2 viven en `993da24` y `fefa78c`, respectivamente. [Plan anterior](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/plan.md:20)
- En el primer test de netns, la expresión anterior convertía `2100-2199` en `0-2199`. En el segundo, una sustitución adicional introducía el UID `65000`. Ambos valores dejaban UIDs fuera del mapa de `unshare -rn` y provocaban `EINVAL` al cargar las reglas. En `cac800b`, ambos tests cargan UID `0` y el primero muestra la salida de `iptables-restore` si falla. El segundo conserva la aserción `cerrado abre`. [tests/islas.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:891) · [tests/islas.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:1101) · [Plantilla de firewall](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/roles/firewall/templates/islas-salida.rules.j2:28)
- La revisión 1 validó el código, los rojos y verdes locales de las tres tareas y los dos escáneres. Rechazó el paso 3 remoto porque se descartó el resultado de `gh pr checks`, y el paso 4 porque faltaba completo. La revisión 2 aún encontró resultados remotos fallidos. La revisión 3 encontró los tres bloques en verde, pero pertenecen al run `47350100249` de `a86a7d8`. El `HEAD` actual y `revisado-head.txt` apuntan a ese commit, y el `base.txt` efectivo apunta a `c46d60b`. Así el revisor recibió el diff de cinco archivos y 35 guardas de otro carril. [Revisión 1](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-1.md:1) · [Revisión 2](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-2.md:1) · [Revisión 3](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-3.md:1) · [base.txt](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/base.txt:1)
- El PR #82 ya se fusionó. El merge `38a30d33` está en `origin/main` y su segundo padre es `a86a7d8`. El comando anterior `gh pr checks 82` ya no puede validar `cac800b` como cabeza de ese PR. El conector de GitHub devolvió `404` para el repo en esta sesión, por lo que la existencia y el resultado de una ejecución histórica de `cac800b` siguen pendientes de verificar. [Anexo del arquitecto](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/anexo-arquitecto-r3.md:66)
- `verificar.sh` anexa el comando, la salida y el código real en el registro y su espejo. La compuerta comprueba el último resultado por par de tarea y comando. El revisor genera `diff.patch` desde `base.txt` y el árbol activo, y `log.txt` desde `base.txt..HEAD`. Un verde histórico y un parche generado desde la rama actual pueden pasar la compuerta y aun así referirse a entregas distintas. [verificar.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:156) · [comprobar-entrega.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:110) · [claude-arquitecto.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1138)

## Patrones de diseño (Refactoring Guru)

**No**. El trabajo pendiente consiste en identificar un commit ya construido y verificar la evidencia de CI asociada a ese SHA.

## Cambios al plan

- El paso 3 conserva el límite de 5.400 segundos si hay que esperar, la exigencia de que todos los checks del CI estén en `pass` o `skipping` y el `pass` de los tres jobs obligatorios. La comprobación del `headRefOid` actual del PR se sustituye por el `head_sha` del run y de sus jobs. El PR fusionado impide cumplir la comparación anterior. Para la evidencia histórica se exige además la asociación con el PR #82. Si esa evidencia no se puede recuperar, la alternativa es ejecutar el mismo workflow mediante `workflow_dispatch` sobre una referencia nueva al mismo SHA, identificando el resultado como ejecución manual.
- Los pasos 4a y 4b conservan las aserciones. Los tres bloques registran el mismo SHA, run e intento. El paso 4b también registra el ID del job y exige que las cuatro líneas `ok` carezcan de directiva `# skip`.
- La revisión completa se prepara desde `d21aff7..cac800b`. El diff ordinario histórico mide 21.408 bytes porque incluye las dos tareas ya aceptadas. La única unidad de código de r3 mide 2.741 bytes y el cierre requiere cero cambios versionados nuevos. Presentar el diff ordinario completo al revisor.

### Referencias y ejecución

Ejecutar los bloques desde `/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales`. Usar estas variables en los bloques siguientes.

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
SLUG=ci-tests-reales-r3
WORK="$PWD/.superpowers/minimax/$SLUG"
STATE=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3
BASE=d21aff7c9de903ad85087d821ef9ace9a3863005
T1=993da2498053956793816c72aa1f8872f7b67d56
T2=fefa78cc0e44eb568ca460cc0da4cef4ebc14e84
OBJ=cac800b60f8688276785ee6c58ce896c1b44a30c
RAMA=bugfix/ci-tests-reales
REPO=Hefesto-spa/infra-contabo
```

Las Tareas 1–3 y el Final local están cumplidos. Conservar sus bloques originales. Solo si hace falta repetir un verde local, ejecutar su comando desde un árbol limpio en un checkout temporal de `OBJ`, siguiendo el procedimiento de revisión de la Tarea 5. Antes de cada verificación local que use Bats o escáneres, ejecutar `~/bin/carga-segura ci-tests-reales-r3-espera -- true`. Si `verificar.sh` devuelve `75`, esperar al verificador activo y repetir el mismo comando. Si devuelve `65` por un bloque abierto, seguir el bloqueo emitido por el script.

## Tarea 1: Conservar las 25 guardas y su prueba de contrato

**Archivos históricos de `993da24`**. `tests/ayudante.bash`, `tests/ci-tests-reales.bats`, `tests/borde.bats`, `tests/hefesto-gw-compose.bats`, `tests/islas-admin-vpn.bats`, `tests/islas-cloudflared.bats`, `tests/islas-ip-cliente.bats`, `tests/islas.bats`, `tests/portal-tunel-compose.bats` y `tests/vpn-acceso-caddy.bats`. Cero archivos para editar en esta ronda.

**Contrato**. `saltar_o_fallar()`, en `tests/ayudante.bash:119`, recibe el motivo en `"$*"`. Con `TESTS_REALES=1`, escribe `TESTS_REALES=1: este test no se salta en el CI: %s\n` en stderr y retorna `1`. Con el resto de valores llama a `skip "$*"`. El diff histórico sustituye `skip "` por `saltar_o_fallar "` en exactamente 25 líneas de guardas y conserva los motivos.

**Tests TDD completos**, con el `load ayudante` existente en `tests/ci-tests-reales.bats`.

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

**Verificación y aceptación**. El rojo conservado en las líneas 1–34 del registro termina con `rojo=1 exit=1` y falla en los dos tests con las guardas y el ayudante de la base. El verde siguiente muestra `1..2`, dos `ok` y `exit=0`. Los dos bloques verdes de diff verifican las 25 sustituciones exactas y cero eliminaciones en `tests/ayudante.bash`. Comando del verde funcional.

```bash
bash "$S/verificar.sh" "$SLUG" 1 '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
```

## Tarea 2: Conservar la preparación del runner de GitHub

**Archivos históricos de `fefa78c`**. `.github/workflows/ci.yml` y `tests/ci-tests-reales.bats`. Cero archivos para editar en esta ronda.

**Contrato**. El workflow `CI` prepara las imágenes en `jobs.bats`, antes de `make test`. `CI_IMAGEN_CADDY` corresponde al tag y digest de `roles/borde/defaults/main.yml`. `CI_IMAGEN_CLOUDFLARED` coincide con `IMAGEN_CF` de `tests/islas-cloudflared.bats` y con la referencia de `roles/islas/defaults/main.yml`. Las referencias exactas ya están en `.github/workflows/ci.yml:36–38` de `OBJ`. El paso de preparación y el entorno de `make test` usan estas expresiones exactas.

```yaml
if: runner.environment == 'github-hosted'
```

```yaml
TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}
```

**Tests TDD completos**, con el `load ayudante` y estas dos asignaciones existentes.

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

**Verificación y aceptación**. Conservar el rojo de las líneas 44–53 del registro, que falla con el workflow de `993da24`, y los verdes de las líneas 54–66. El verde funcional muestra dos `ok` del filtro, seis `ok` de `tests/runners-ci.bats`, `yamllint 1.38.0` y `exit=0`. El verde de diff confirma que el workflow solo agrega líneas y que el commit tiene los dos archivos indicados.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
```

## Tarea 3: Conservar el arreglo de los dos tests de netns

**Archivos históricos de `cac800b`**. `tests/islas.bats` y `tests/ci-tests-reales.bats`. Cero archivos para editar en esta ronda.

**Contrato**. Estas son las tres líneas finales de `tests/islas.bats`, en `OBJ:898`, `OBJ:900` y `OBJ:1108`, respectivamente. El test 988 sigue esperando `cerrado abre`. Se preservan el `iptables-restore --test` del test 977 y las reglas de la plantilla de producción.

```bash
  sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' <<<"$output"
```

**Test TDD completo**, al final de `tests/ci-tests-reales.bats`.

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

**Verificación y aceptación**. Conservar las líneas 67–86 del registro. El rojo falla en la primera aserción con `tests/islas.bats` de `fefa78c`. El verde filtrado muestra `1..1` y `ok 1 netns: …`. El archivo completo muestra `1..5`, cinco `ok` y cero saltos. `bats --count tests/islas.bats` devuelve `87`. `git diff --numstat "$T2" "$OBJ" -- tests/islas.bats` devuelve `3	3	tests/islas.bats`. La Tarea 4 acredita aparte la ejecución de los tests reales.

```bash
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'test "$(bats --count tests/islas.bats)" -eq 87 && test "$(git diff --numstat fefa78c cac800b -- tests/islas.bats)" = "$(printf "3\t3\ttests/islas.bats")"'"'"''
```

**Final local cumplido**. Conservar los dos verdes originales de las líneas 87–102. Si es imprescindible reproducirlos, usar estos comandos en el objeto de cierre con `carga-segura`. El esperado es `exit=0` en ambos. El detector de patrones queda registrado como escáner del carril y no acredita cobertura de Bash/Bats.

```bash
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- red-team-fuzzer .'
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- universal-pattern-detector --with-semgrep .'
```

## Tarea 4: Acreditar los pasos remotos 3, 4a y 4b para `cac800b` [REPETIDO]

**Archivos**. Anexar a `$WORK/verificacion.txt` y `$STATE/verificacion.espejo` exclusivamente mediante `verificar.sh`. `$WORK/bloqueo.md` solo si existe un bloqueo concreto. Cero archivos versionados para crear o modificar. El arquitecto ejecuta GitHub. MiniMax conserva y comprueba la evidencia local.

### 1. Identificar el run antes de abrir un bloque de verificación

Con la sesión autorizada de GitHub, ejecutar la consulta por workflow y SHA exactos. El comando imprime únicamente metadatos. Un error de API es un bloqueo de acceso. Una lista vacía tras una respuesta exitosa acredita ausencia de coincidencias.

```bash
(
  set -euo pipefail
  gh api --method GET --paginate --slurp "repos/$REPO/actions/workflows/ci.yml/runs" \
    -f head_sha="$OBJ" -f event=pull_request -f branch="$RAMA" -F per_page=100 |
    jq -r --arg sha "$OBJ" '
      [.[] | .workflow_runs[] |
        select(.head_sha == $sha and any(.pull_requests[]?; .number == 82))] |
      sort_by(.id) | reverse | .[] |
      [.id, .run_attempt, .status, (.conclusion // "-"), .html_url] | @tsv'
)
```

Elegir el primer run exitoso de esa salida. Si la ejecución exacta sigue pendiente, usar `timeout 5400 gh run watch "$R" -R "$REPO" --interval 300 --exit-status` y conservar su código de salida. Después consultar de nuevo el intento. Si hay un fallo, diagnosticar el run exacto antes de decidir. El endpoint filtra por `head_sha` y la verificación de abajo vuelve a comprobarlo. [API de ejecuciones de GitHub Actions](https://docs.github.com/en/rest/actions/workflow-runs#list-workflow-runs-for-a-workflow)

Si el run histórico o sus logs ya no están disponibles, el arquitecto autorizado puede ejecutar `ci.yml` mediante `workflow_dispatch` sobre una rama nueva que apunte a `OBJ`. Antes del dispatch, comprobar en GitHub que el workflow está habilitado y que `RUNNER_CI` no vale `xeon`. Si no se puede comprobar, registrar el bloqueo. Crear la referencia mediante `POST` para que una colisión impida la creación y no actualice una rama existente.

```bash
REF=ci-evidence/ci-tests-reales-r3-cac800b
gh api --method POST "repos/$REPO/git/refs" \
  -f ref="refs/heads/$REF" -f sha="$OBJ" --jq '.object.sha'
```

Esperado al crear la referencia: `cac800b60f8688276785ee6c58ce896c1b44a30c`. Verificar el destino antes del dispatch.

```bash
test "$(gh api "repos/$REPO/git/ref/heads/$REF" --jq '.object.sha')" = "$OBJ" &&
  gh workflow run ci.yml -R "$REPO" --ref "$REF"
```

Si la rama ya existe y apunta a `OBJ`, buscar primero un dispatch existente mediante el siguiente comando. Reutilizarlo si existe. Si el destino difiere, registrar el bloqueo. Tras un dispatch nuevo, consultar cada 30 segundos durante un máximo de cinco minutos hasta que aparezca su ID. Usar el mismo límite de 5.400 segundos para esperar el resultado. [Evento `workflow_dispatch`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch)

```bash
gh run list -R "$REPO" --workflow ci.yml --branch "$REF" --commit "$OBJ" \
  --event workflow_dispatch --limit 20 \
  --json databaseId,attempt,headSha,status,conclusion,url
```

Asignar `R` al ID numérico y `A` al número de intento completado. Usar `EVENTO=pull_request` para el histórico, o `EVENTO=workflow_dispatch` para la ejecución manual. Mantener esos tres valores durante los pasos 3, 4a y 4b.

### 2. Probar el filtro y registrar los tres bloques

Cargar estas funciones en la sesión del arquitecto. Se pasan como texto a `verificar.sh` y no se guardan como un script del repo.

```bash
validar_run() {
  jq -e --arg sha "$OBJ" --arg evento "$EVENTO" \
    --argjson run "$R" --argjson intento "$A" '
    .id == $run and .run_attempt == $intento and .head_sha == $sha
    and .path == ".github/workflows/ci.yml"
    and .event == $evento and .status == "completed" and .conclusion == "success"
    and (if $evento == "pull_request" then
      .head_branch == "bugfix/ci-tests-reales" and any(.pull_requests[]?; .number == 82)
    else
      $evento == "workflow_dispatch" and .head_branch == "ci-evidence/ci-tests-reales-r3-cac800b"
    end)' >/dev/null
}

validar_tap() {
  awk '
    BEGIN {
      nombres[1] = "firewall isla→isla: iptables-restore acepta el bloque"
      nombres[2] = "firewall islas: en un netns, el uid de isla no abre un puerto local"
      nombres[3] = "imagen real: lee el token del archivo"
      nombres[4] = "plantilla sitios: Caddy real valida"
    }
    { sub(/\r$/, "") }
    /^[[:space:]]*TESTS_REALES: 1[[:space:]]*$/ { real = 1 }
    /^[[:space:]]*not ok [0-9]+([[:space:]]|$)/ { fallo = 1 }
    /TESTS_REALES=1: este test no se salta/ { fallo = 1 }
    /# skip (sin (docker|docker compose|la imagen|unshare)|unshare sin permisos|docker no está instalado|dockerd no está instalado)/ { fallo = 1 }
    /^[[:space:]]*ok [0-9]+[[:space:]]+/ {
      linea = $0
      sub(/^[[:space:]]*ok [0-9]+[[:space:]]+/, "", linea)
      for (i = 1; i <= 4; i++) {
        if (index(linea, nombres[i]) == 1) {
          vistos[i]++
          if (linea ~ /# [Ss][Kk][Ii][Pp]/) fallo = 1
        }
      }
    }
    END {
      for (i = 1; i <= 4; i++) if (vistos[i] != 1) fallo = 1
      if (!real || fallo) exit 1
      print "TESTS_REALES=1"
      for (i = 1; i <= 4; i++) print "ok " nombres[i]
    }'
}

paso_remoto() {
  local paso datos jobs job id log
  paso=$1
  REPO=Hefesto-spa/infra-contabo
  OBJ=cac800b60f8688276785ee6c58ce896c1b44a30c
  R=$2
  A=$3
  EVENTO=$4
  [[ $R =~ ^[1-9][0-9]*$ && $A =~ ^[1-9][0-9]*$ ]] || return 1
  printf 'paso=%s sha=%s run=%s intento=%s evento=%s\n' "$paso" "$OBJ" "$R" "$A" "$EVENTO"
  datos=$(gh api "repos/$REPO/actions/runs/$R/attempts/$A" 2>/dev/null) ||
    { printf '%s\n' 'Error al consultar el intento'; return 1; }
  validar_run <<<"$datos" ||
    { printf '%s\n' 'Intento ajeno al cierre o sin éxito'; return 1; }

  jobs=$(gh api --paginate --slurp \
    "repos/$REPO/actions/runs/$R/attempts/$A/jobs?per_page=100" 2>/dev/null |
    jq -ce '[.[] | .jobs[]]') ||
    { printf '%s\n' 'Error al consultar los jobs del intento'; return 1; }

  jq -e --arg sha "$OBJ" --argjson run "$R" '
    length > 0
    and all(.[]; .head_sha == $sha and .run_id == $run and .status == "completed"
      and (.conclusion == "success" or .conclusion == "skipped" or .conclusion == "neutral"))
    and (["Tests (bats)", "Lint (yamllint, ansible-lint, shellcheck)", "Secretos (gitleaks)"] |
      . as $nombres | length == 3)
  ' >/dev/null <<<"$jobs" || return 1

  jq -e '
    . as $jobs |
    all(["Tests (bats)", "Lint (yamllint, ansible-lint, shellcheck)", "Secretos (gitleaks)"][];
      . as $nombre |
      [$jobs[] | select(.name == $nombre)] | length == 1 and .[0].conclusion == "success")
  ' >/dev/null <<<"$jobs" || return 1

  if [[ $paso == 3 ]]; then
    jq -r '.[] | [(if .conclusion == "success" then "pass" else "skipping" end), .name] | @tsv' <<<"$jobs"
    return
  fi

  job=$(jq -ce '.[] | select(.name == "Tests (bats)")' <<<"$jobs") || return 1
  id=$(jq -er '.id | select(type == "number" and . > 0)' <<<"$job") || return 1
  printf 'job=%s\n' "$id"

  if [[ $paso == 4a ]]; then
    jq -er '
      [.steps[] | select(.name == "Preparar imágenes y user namespaces para los tests reales")] |
      select(length == 1 and .[0].conclusion == "success") |
      .[0] | "\(.conclusion) \(.name)"' <<<"$job"
    return
  fi

  [[ $paso == 4b ]] || return 1
  log=$(gh run view "$R" -R "$REPO" --attempt "$A" --job "$id" --log 2>/dev/null) ||
    { printf '%s\n' 'Log del job no disponible'; return 1; }

  awk -F '\t' '
    $1 == "Tests (bats)" && $2 == "Correr los tests (make test)" {
      sub(/^[^\t]*\t[^\t]*\t/, "")
      sub(/^[^[:space:]]+[[:space:]]/, "")
      print
    }' <<<"$log" | validar_tap
}
```

En la primera expresión `jq` de `paso_remoto`, usar únicamente `length > 0 and all(…)`. Eliminar las dos líneas finales de esa expresión que empiezan por `and (["Tests (bats)"` y `. as $nombres`. La segunda expresión es la que verifica la presencia y el resultado de los tres nombres.

**Test completo del verificador**. Ejecutar tras definir las funciones y antes de los comandos remotos. Usa datos sintéticos y no llama a GitHub.

```bash
(
  set -euo pipefail
  R=42 A=1 EVENTO=pull_request
  datos=$(jq -nc --arg sha "$OBJ" '{
    id:42,run_attempt:1,head_sha:$sha,path:".github/workflows/ci.yml",
    event:"pull_request",head_branch:"bugfix/ci-tests-reales",
    status:"completed",conclusion:"success",pull_requests:[{number:82}]
  }')
  validar_run <<<"$datos"
  if validar_run <<<"$(jq '.head_sha = "a86a7d812a5675103f54401719cd66394ebcd7f7"' <<<"$datos")"; then exit 1; fi
  if validar_run <<<"$(jq '.pull_requests = [{number:83}]' <<<"$datos")"; then exit 1; fi
  if validar_run <<<"$(jq '.run_attempt = 2' <<<"$datos")"; then exit 1; fi

  tap=$(cat <<'TAP'
  TESTS_REALES: 1
ok 977 firewall isla→isla: iptables-restore acepta el bloque (en un netns propio, sin tocar el host)
ok 988 firewall islas: en un netns, el uid de isla no abre un puerto local y sí el resolver (iptables real)
ok 944 imagen real: lee el token del archivo con raíz de solo lectura, sin capacidades y como 65532 (sin red)
ok 992 plantilla sitios: Caddy real valida el bloque y pone los nombres exactos antes que el comodín
TAP
)
  validar_tap <<<"$tap"
  rechaza() {
    if validar_tap >/dev/null <<<"$1"; then return 1; fi
  }
  rechaza "${tap/TESTS_REALES: 1/TESTS_REALES: 0}"
  rechaza "${tap/ok 988/not ok 988}"
  rechaza "${tap/(iptables real)/(iptables real) # skip sin unshare}"
  rechaza "${tap%$'\n'*}"
  rechaza "$tap"$'\nok 993 otro test # skip dockerd no está instalado'
  rechaza "$tap"$'\nnot ok 999 otro test'
  rechaza "$tap"$'\nTESTS_REALES=1: este test no se salta en el CI'
  printf '%s\n' 'Pruebas del verificador remoto: OK'
)
```

Esperado: cinco líneas de evidencia sintética seguidas de `Pruebas del verificador remoto: OK`, con salida `0`.

**Comando de verificación remota**. Ejecutar con `R`, `A` y `EVENTO` ya seleccionados. Los argumentos quedan incorporados al comando registrado. Solo aceptar el cierre si los tres bloques salen en verde.

```bash
(
  set -euo pipefail
  definiciones=$(declare -f validar_run validar_tap paso_remoto)
  for paso in 3 4a 4b; do
    printf -v llamada 'paso_remoto %q %q %q %q' "$paso" "$R" "$A" "$EVENTO"
    bash "$S/verificar.sh" "$SLUG" final \
      "set -euo pipefail"$'\n'"$definiciones"$'\n'"$llamada"
  done
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
)
```

**Aceptación verificable**.

- Paso 3: línea `paso=3 sha=cac800b60f8688276785ee6c58ce896c1b44a30c run=… intento=… evento=…`, estados `pass` de `Tests (bats)`, `Lint (yamllint, ansible-lint, shellcheck)` y `Secretos (gitleaks)`, y ningún job fuera de `pass|skipping`. Los jobs se consultan por intento. [API de jobs por intento](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run-attempt)
- Paso 4a: la misma identidad, `job=…` y `success Preparar imágenes y user namespaces para los tests reales`.
- Paso 4b: la misma identidad y el mismo `job=…`, `TESTS_REALES=1` y cuatro líneas `ok` para los dos tests de netns y los dos de imagen. El filtro rechaza cualquier `not ok`, salto de las guardas reales o diagnóstico de `saltar_o_fallar` en el paso de tests. Solo salen al registro los títulos fijos validados.
- Cada bloque termina con `### VERIFICAR fin tarea=final rojo=0 exit=0`. El espejo coincide byte a byte. El anexo y el run `47350100249` quedan como antecedentes de `a86a7d8`.

Si GitHub agota la espera, registrar `CI sin ejecutar`. Si el intento falla por límite de Docker Hub, el arquitecto puede reejecutar el run exacto una vez para obtener los tres jobs en el mismo intento. Si se repite, registrar `límite de Docker Hub`. Si falla la preparación, el runner o el timeout del job, registrar SHA, run, intento, paso y diagnóstico sin valores sensibles. Si falla una aserción de producto, registrar el nombre del test y dejar bloqueado el cierre. Los arreglos posteriores pertenecen a otro plan. [Reejecución de GitHub Actions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)

## Tarea 5: Presentar `d21aff7..cac800b` a revisión completa

**Archivos**. El arquitecto corrige exclusivamente `$STATE/base.txt`. `claude-arquitecto.sh revisar` regenera `$STATE/diff.patch`, `$STATE/log.txt`, `$STATE/cambiados.txt`, `$STATE/sin-commit.txt` y los artefactos normales de revisión. Preservar las revisiones anteriores y ambos registros de verificación. El replanteo automático ya contempla versionar el plan sin borrar rondas. Evitar `sellar`, que recalcula la base y borra historial. [claude-arquitecto.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:732) · [Reemplazo del plan tras replanteo](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1015)

**Test completo de alcance**. Se puede ejecutar aunque el remoto siga pendiente. Valida los objetos Git, con independencia de la rama activa. Debe imprimir `Alcance r3: OK` y terminar en `0`.

```bash
alcance_r3() {
  test "$(git rev-parse "$OBJ^")" = "$T2" &&
  test "$(git rev-list --count "$T2..$OBJ")" = 1 &&
  test "$(git rev-list --reverse "$BASE..$OBJ")" = "$(printf '%s\n' "$T1" "$T2" "$OBJ")" &&
  test "$(git diff --numstat "$T2" "$OBJ")" = \
    "$(printf '13\t0\ttests/ci-tests-reales.bats\n3\t3\ttests/islas.bats')" &&
  printf '%s\n' 'Alcance r3: OK'
}
alcance_r3
```

**Comando de entrega**. Ejecutar después de los tres verdes de la Tarea 4. La sesión pasa temporalmente a `OBJ` y restaura la rama original al salir. Ante un árbol modificado o un fallo del checkout, detenerse y conservar el estado.

```bash
(
  set -euo pipefail
  alcance_r3
  test "$(git symbolic-ref --short HEAD)" = "$RAMA"
  partida=$(git rev-parse HEAD)
  test -z "$(git --no-optional-locks status --porcelain=v1)"
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
  bash "$S/comprobar-patrones.sh" "$STATE/plan.md"
  git switch --detach "$OBJ"
  trap 'git switch "$RAMA" && test "$(git rev-parse HEAD)" = "$partida"' EXIT
  test "$(git rev-parse HEAD)" = "$OBJ"
  test -z "$(git --no-optional-locks status --porcelain=v1)"

  printf '%s\n' "$BASE" >"$STATE/base.txt"
  test "$(head -n 1 "$STATE/base.txt")" = "$BASE"

  rc=0
  ARQ_REPLAN_AUTO=0 bash "$S/claude-arquitecto.sh" revisar "$SLUG" || rc=$?

  git diff --no-ext-diff --no-textconv "$BASE" "$OBJ" | cmp -s - "$STATE/diff.patch"
  test ! -s "$STATE/sin-commit.txt"
  test "$(git rev-list --count "$BASE..HEAD")" = 3
  printf 'Entrega comprobada: base=%s cierre=%s revisión_exit=%d\n' "$BASE" "$OBJ" "$rc"
  exit "$rc"
)
```

**Aceptación verificable**. `diff.patch` coincide byte a byte con el diff ordinario `BASE..OBJ`. `log.txt` contiene los tres commits del carril y `sin-commit.txt` está vacío. La revisión identifica `cac800b` como cierre y cita los tres bloques remotos del mismo intento. Si el script devuelve `4` por `APROBADO-PROVISIONAL`, el arquitecto ejecuta `bash "$S/claude-arquitecto.sh" confirmar "$SLUG"` con un revisor independiente, en la misma posición temporal de `HEAD=OBJ` y tras comprobar la base, antes de declarar el cierre. Cualquier `CAMBIOS`, bloqueo o falta de confirmación mantiene la entrega pendiente. Al salir, la rama original conserva su SHA de entrada.

## Fuera de alcance

- Reescribir, recrear, reordenar o incorporar commits. `a86a7d8`, la ampliación a 35 guardas y los merges posteriores quedan en su propio carril.
- Cambiar `.github/workflows/ci.yml`, `tests/ayudante.bash`, las plantillas o la lógica de los tests. El código de las Tareas 1–3 ya está construido.
- Mover la rama del PR #82, reabrirlo, crear otro PR, hacer force-push o fusionar cambios. La única publicación prevista es la referencia nueva para `workflow_dispatch`, si hace falta y el arquitecto dispone de autorización.
- Ejecutar Docker, `unshare`, la suite Bats completa o CI/CD en el Xeon. Tampoco cambiar `CARGA_MAX_TRABAJOS` ni `CARGA_MAX_HOLGADO`.
- Editar a mano la evidencia o el espejo, sustituir salidas, borrar revisiones, desactivar compuertas o tocar los registros de r2. Evitar leer archivos de credenciales o llaves, `.env` y contenido sops descifrado. Mantener los logs crudos fuera de la evidencia y del reporte.

PLAN_LISTO
# Plan de cierre de `ci-tests-reales-r3`

## Diagnóstico

- El cierre de r3 ya existe. `cac800b60f8688276785ee6c58ce896c1b44a30c` tiene como padre directo a `fefa78cc0e44eb568ca460cc0da4cef4ebc14e84`. Su diff mide 2.741 bytes y contiene exactamente tres sustituciones en `tests/islas.bats` y un test estático nuevo en `tests/ci-tests-reales.bats`. Las Tareas 1 y 2 viven en `993da24` y `fefa78c`, respectivamente. [Plan anterior](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/plan.md:20)
- En el primer test de netns, la expresión anterior convertía `2100-2199` en `0-2199`. En el segundo, una sustitución adicional introducía el UID `65000`. Ambos valores dejaban UIDs fuera del mapa de `unshare -rn` y provocaban `EINVAL` al cargar las reglas. En `cac800b`, ambos tests cargan UID `0` y el primero muestra la salida de `iptables-restore` si falla. El segundo conserva la aserción `cerrado abre`. [tests/islas.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:891) · [tests/islas.bats](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/tests/islas.bats:1101) · [Plantilla de firewall](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/roles/firewall/templates/islas-salida.rules.j2:28)
- La revisión 1 validó el código, los rojos y verdes locales de las tres tareas y los dos escáneres. Rechazó el paso 3 remoto porque se descartó el resultado de `gh pr checks`, y el paso 4 porque faltaba completo. La revisión 2 aún encontró resultados remotos fallidos. La revisión 3 encontró los tres bloques en verde, pero pertenecen al run `47350100249` de `a86a7d8`. El `HEAD` actual y `revisado-head.txt` apuntan a ese commit, y el `base.txt` efectivo apunta a `c46d60b`. Así el revisor recibió el diff de cinco archivos y 35 guardas de otro carril. [Revisión 1](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-1.md:1) · [Revisión 2](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-2.md:1) · [Revisión 3](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/revision-3.md:1) · [base.txt](/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3/base.txt:1)
- El PR #82 ya se fusionó. El merge `38a30d33` está en `origin/main` y su segundo padre es `a86a7d8`. El comando anterior `gh pr checks 82` ya no puede validar `cac800b` como cabeza de ese PR. El conector de GitHub devolvió `404` para el repo en esta sesión, por lo que la existencia y el resultado de una ejecución histórica de `cac800b` siguen pendientes de verificar. [Anexo del arquitecto](/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/anexo-arquitecto-r3.md:66)
- `verificar.sh` anexa el comando, la salida y el código real en el registro y su espejo. La compuerta comprueba el último resultado por par de tarea y comando. El revisor genera `diff.patch` desde `base.txt` y el árbol activo, y `log.txt` desde `base.txt..HEAD`. Un verde histórico y un parche generado desde la rama actual pueden pasar la compuerta y aun así referirse a entregas distintas. [verificar.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:156) · [comprobar-entrega.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:110) · [claude-arquitecto.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1138)

## Patrones de diseño (Refactoring Guru)

**No**. El trabajo pendiente consiste en identificar un commit ya construido y verificar la evidencia de CI asociada a ese SHA.

## Cambios al plan

- El paso 3 conserva el límite de 5.400 segundos si hay que esperar, la exigencia de que todos los checks del CI estén en `pass` o `skipping` y el `pass` de los tres jobs obligatorios. La comprobación del `headRefOid` actual del PR se sustituye por el `head_sha` del run y de sus jobs. El PR fusionado impide cumplir la comparación anterior. Para la evidencia histórica se exige además la asociación con el PR #82. Si esa evidencia no se puede recuperar, la alternativa es ejecutar el mismo workflow mediante `workflow_dispatch` sobre una referencia nueva al mismo SHA, identificando el resultado como ejecución manual.
- Los pasos 4a y 4b conservan las aserciones. Los tres bloques registran el mismo SHA, run e intento. El paso 4b también registra el ID del job y exige que las cuatro líneas `ok` carezcan de directiva `# skip`.
- La revisión completa se prepara desde `d21aff7..cac800b`. El diff ordinario histórico mide 21.408 bytes porque incluye las dos tareas ya aceptadas. La única unidad de código de r3 mide 2.741 bytes y el cierre requiere cero cambios versionados nuevos. Presentar el diff ordinario completo al revisor.

### Referencias y ejecución

Ejecutar los bloques desde `/home/cesar/ai-worktrees/infra-contabo-ci-tests-reales`. Usar estas variables en los bloques siguientes.

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
SLUG=ci-tests-reales-r3
WORK="$PWD/.superpowers/minimax/$SLUG"
STATE=/home/cesar/.local/state/minimax-arquitecto/infra-contabo-ci-tests-reales-3dd4fd2743b3/ci-tests-reales-r3
BASE=d21aff7c9de903ad85087d821ef9ace9a3863005
T1=993da2498053956793816c72aa1f8872f7b67d56
T2=fefa78cc0e44eb568ca460cc0da4cef4ebc14e84
OBJ=cac800b60f8688276785ee6c58ce896c1b44a30c
RAMA=bugfix/ci-tests-reales
REPO=Hefesto-spa/infra-contabo
```

Las Tareas 1–3 y el Final local están cumplidos. Conservar sus bloques originales. Solo si hace falta repetir un verde local, ejecutar su comando desde un árbol limpio en un checkout temporal de `OBJ`, siguiendo el procedimiento de revisión de la Tarea 5. Antes de cada verificación local que use Bats o escáneres, ejecutar `~/bin/carga-segura ci-tests-reales-r3-espera -- true`. Si `verificar.sh` devuelve `75`, esperar al verificador activo y repetir el mismo comando. Si devuelve `65` por un bloque abierto, seguir el bloqueo emitido por el script.

## Tarea 1: Conservar las 25 guardas y su prueba de contrato

**Archivos históricos de `993da24`**. `tests/ayudante.bash`, `tests/ci-tests-reales.bats`, `tests/borde.bats`, `tests/hefesto-gw-compose.bats`, `tests/islas-admin-vpn.bats`, `tests/islas-cloudflared.bats`, `tests/islas-ip-cliente.bats`, `tests/islas.bats`, `tests/portal-tunel-compose.bats` y `tests/vpn-acceso-caddy.bats`. Cero archivos para editar en esta ronda.

**Contrato**. `saltar_o_fallar()`, en `tests/ayudante.bash:119`, recibe el motivo en `"$*"`. Con `TESTS_REALES=1`, escribe `TESTS_REALES=1: este test no se salta en el CI: %s\n` en stderr y retorna `1`. Con el resto de valores llama a `skip "$*"`. El diff histórico sustituye `skip "` por `saltar_o_fallar "` en exactamente 25 líneas de guardas y conserva los motivos.

**Tests TDD completos**, con el `load ayudante` existente en `tests/ci-tests-reales.bats`.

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

**Verificación y aceptación**. El rojo conservado en las líneas 1–34 del registro termina con `rojo=1 exit=1` y falla en los dos tests con las guardas y el ayudante de la base. El verde siguiente muestra `1..2`, dos `ok` y `exit=0`. Los dos bloques verdes de diff verifican las 25 sustituciones exactas y cero eliminaciones en `tests/ayudante.bash`. Comando del verde funcional.

```bash
bash "$S/verificar.sh" "$SLUG" 1 '~/bin/carga-segura ci-tests-reales-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^guardas: '"'"' tests/ci-tests-reales.bats'
```

## Tarea 2: Conservar la preparación del runner de GitHub

**Archivos históricos de `fefa78c`**. `.github/workflows/ci.yml` y `tests/ci-tests-reales.bats`. Cero archivos para editar en esta ronda.

**Contrato**. El workflow `CI` prepara las imágenes en `jobs.bats`, antes de `make test`. `CI_IMAGEN_CADDY` corresponde al tag y digest de `roles/borde/defaults/main.yml`. `CI_IMAGEN_CLOUDFLARED` coincide con `IMAGEN_CF` de `tests/islas-cloudflared.bats` y con la referencia de `roles/islas/defaults/main.yml`. Las referencias exactas ya están en `.github/workflows/ci.yml:36–38` de `OBJ`. El paso de preparación y el entorno de `make test` usan estas expresiones exactas.

```yaml
if: runner.environment == 'github-hosted'
```

```yaml
TESTS_REALES: ${{ runner.environment == 'github-hosted' && '1' || '' }}
```

**Tests TDD completos**, con el `load ayudante` y estas dos asignaciones existentes.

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

**Verificación y aceptación**. Conservar el rojo de las líneas 44–53 del registro, que falla con el workflow de `993da24`, y los verdes de las líneas 54–66. El verde funcional muestra dos `ok` del filtro, seis `ok` de `tests/runners-ci.bats`, `yamllint 1.38.0` y `exit=0`. El verde de diff confirma que el workflow solo agrega líneas y que el commit tiene los dos archivos indicados.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '~/bin/carga-segura ci-tests-reales-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'bats -f "^ci: " tests/ci-tests-reales.bats && bats tests/runners-ci.bats && yamllint --version | grep -q 1.38.0 && yamllint -s .github/workflows/ci.yml'"'"''
```

## Tarea 3: Conservar el arreglo de los dos tests de netns

**Archivos históricos de `cac800b`**. `tests/islas.bats` y `tests/ci-tests-reales.bats`. Cero archivos para editar en esta ronda.

**Contrato**. Estas son las tres líneas finales de `tests/islas.bats`, en `OBJ:898`, `OBJ:900` y `OBJ:1108`, respectivamente. El test 988 sigue esperando `cerrado abre`. Se preservan el `iptables-restore --test` del test 977 y las reglas de la plantilla de producción.

```bash
  sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' "$BATS_TEST_TMPDIR/t.rules" > "$BATS_TEST_TMPDIR/t0.rules"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
    sed -E 's/--uid-owner [0-9]+(-[0-9]+)?/--uid-owner 0/' <<<"$output"
```

**Test TDD completo**, al final de `tests/ci-tests-reales.bats`.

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

**Verificación y aceptación**. Conservar las líneas 67–86 del registro. El rojo falla en la primera aserción con `tests/islas.bats` de `fefa78c`. El verde filtrado muestra `1..1` y `ok 1 netns: …`. El archivo completo muestra `1..5`, cinco `ok` y cero saltos. `bats --count tests/islas.bats` devuelve `87`. `git diff --numstat "$T2" "$OBJ" -- tests/islas.bats` devuelve `3	3	tests/islas.bats`. La Tarea 4 acredita aparte la ejecución de los tests reales.

```bash
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f '"'"'^netns: '"'"' tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/ci-tests-reales.bats'
bash "$S/verificar.sh" "$SLUG" 3 '~/bin/carga-segura ci-tests-reales-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bash -c '"'"'test "$(bats --count tests/islas.bats)" -eq 87 && test "$(git diff --numstat fefa78c cac800b -- tests/islas.bats)" = "$(printf "3\t3\ttests/islas.bats")"'"'"''
```

**Final local cumplido**. Conservar los dos verdes originales de las líneas 87–102. Si es imprescindible reproducirlos, usar estos comandos en el objeto de cierre con `carga-segura`. El esperado es `exit=0` en ambos. El detector de patrones queda registrado como escáner del carril y no acredita cobertura de Bash/Bats.

```bash
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- red-team-fuzzer .'
bash "$S/verificar.sh" "$SLUG" final '~/bin/carga-segura ci-tests-reales-r3-final -- universal-pattern-detector --with-semgrep .'
```

## Tarea 4: Acreditar los pasos remotos 3, 4a y 4b para `cac800b` [REPETIDO]

**Archivos**. Anexar a `$WORK/verificacion.txt` y `$STATE/verificacion.espejo` exclusivamente mediante `verificar.sh`. `$WORK/bloqueo.md` solo si existe un bloqueo concreto. Cero archivos versionados para crear o modificar. El arquitecto ejecuta GitHub. MiniMax conserva y comprueba la evidencia local.

### 1. Identificar el run antes de abrir un bloque de verificación

Con la sesión autorizada de GitHub, ejecutar la consulta por workflow y SHA exactos. El comando imprime únicamente metadatos. Un error de API es un bloqueo de acceso. Una lista vacía tras una respuesta exitosa acredita ausencia de coincidencias.

```bash
(
  set -euo pipefail
  gh api --method GET --paginate --slurp "repos/$REPO/actions/workflows/ci.yml/runs" \
    -f head_sha="$OBJ" -f event=pull_request -f branch="$RAMA" -F per_page=100 |
    jq -r --arg sha "$OBJ" '
      [.[] | .workflow_runs[] |
        select(.head_sha == $sha and any(.pull_requests[]?; .number == 82))] |
      sort_by(.id) | reverse | .[] |
      [.id, .run_attempt, .status, (.conclusion // "-"), .html_url] | @tsv'
)
```

Elegir el primer run exitoso de esa salida. Si la ejecución exacta sigue pendiente, usar `timeout 5400 gh run watch "$R" -R "$REPO" --interval 300 --exit-status` y conservar su código de salida. Después consultar de nuevo el intento. Si hay un fallo, diagnosticar el run exacto antes de decidir. El endpoint filtra por `head_sha` y la verificación de abajo vuelve a comprobarlo. [API de ejecuciones de GitHub Actions](https://docs.github.com/en/rest/actions/workflow-runs#list-workflow-runs-for-a-workflow)

Si el run histórico o sus logs ya no están disponibles, el arquitecto autorizado puede ejecutar `ci.yml` mediante `workflow_dispatch` sobre una rama nueva que apunte a `OBJ`. Antes del dispatch, comprobar en GitHub que el workflow está habilitado y que `RUNNER_CI` no vale `xeon`. Si no se puede comprobar, registrar el bloqueo. Crear la referencia mediante `POST` para que una colisión impida la creación y no actualice una rama existente.

```bash
REF=ci-evidence/ci-tests-reales-r3-cac800b
gh api --method POST "repos/$REPO/git/refs" \
  -f ref="refs/heads/$REF" -f sha="$OBJ" --jq '.object.sha'
```

Esperado al crear la referencia: `cac800b60f8688276785ee6c58ce896c1b44a30c`. Verificar el destino antes del dispatch.

```bash
test "$(gh api "repos/$REPO/git/ref/heads/$REF" --jq '.object.sha')" = "$OBJ" &&
  gh workflow run ci.yml -R "$REPO" --ref "$REF"
```

Si la rama ya existe y apunta a `OBJ`, buscar primero un dispatch existente mediante el siguiente comando. Reutilizarlo si existe. Si el destino difiere, registrar el bloqueo. Tras un dispatch nuevo, consultar cada 30 segundos durante un máximo de cinco minutos hasta que aparezca su ID. Usar el mismo límite de 5.400 segundos para esperar el resultado. [Evento `workflow_dispatch`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_dispatch)

```bash
gh run list -R "$REPO" --workflow ci.yml --branch "$REF" --commit "$OBJ" \
  --event workflow_dispatch --limit 20 \
  --json databaseId,attempt,headSha,status,conclusion,url
```

Asignar `R` al ID numérico y `A` al número de intento completado. Usar `EVENTO=pull_request` para el histórico, o `EVENTO=workflow_dispatch` para la ejecución manual. Mantener esos tres valores durante los pasos 3, 4a y 4b.

### 2. Probar el filtro y registrar los tres bloques

Cargar estas funciones en la sesión del arquitecto. Se pasan como texto a `verificar.sh` y no se guardan como un script del repo.

```bash
validar_run() {
  jq -e --arg sha "$OBJ" --arg evento "$EVENTO" \
    --argjson run "$R" --argjson intento "$A" '
    .id == $run and .run_attempt == $intento and .head_sha == $sha
    and .path == ".github/workflows/ci.yml"
    and .event == $evento and .status == "completed" and .conclusion == "success"
    and (if $evento == "pull_request" then
      .head_branch == "bugfix/ci-tests-reales" and any(.pull_requests[]?; .number == 82)
    else
      $evento == "workflow_dispatch" and .head_branch == "ci-evidence/ci-tests-reales-r3-cac800b"
    end)' >/dev/null
}

validar_tap() {
  awk '
    BEGIN {
      nombres[1] = "firewall isla→isla: iptables-restore acepta el bloque"
      nombres[2] = "firewall islas: en un netns, el uid de isla no abre un puerto local"
      nombres[3] = "imagen real: lee el token del archivo"
      nombres[4] = "plantilla sitios: Caddy real valida"
    }
    { sub(/\r$/, "") }
    /^[[:space:]]*TESTS_REALES: 1[[:space:]]*$/ { real = 1 }
    /^[[:space:]]*not ok [0-9]+([[:space:]]|$)/ { fallo = 1 }
    /TESTS_REALES=1: este test no se salta/ { fallo = 1 }
    /# skip (sin (docker|docker compose|la imagen|unshare)|unshare sin permisos|docker no está instalado|dockerd no está instalado)/ { fallo = 1 }
    /^[[:space:]]*ok [0-9]+[[:space:]]+/ {
      linea = $0
      sub(/^[[:space:]]*ok [0-9]+[[:space:]]+/, "", linea)
      for (i = 1; i <= 4; i++) {
        if (index(linea, nombres[i]) == 1) {
          vistos[i]++
          if (linea ~ /# [Ss][Kk][Ii][Pp]/) fallo = 1
        }
      }
    }
    END {
      for (i = 1; i <= 4; i++) if (vistos[i] != 1) fallo = 1
      if (!real || fallo) exit 1
      print "TESTS_REALES=1"
      for (i = 1; i <= 4; i++) print "ok " nombres[i]
    }'
}

paso_remoto() {
  local paso datos jobs job id log
  paso=$1
  REPO=Hefesto-spa/infra-contabo
  OBJ=cac800b60f8688276785ee6c58ce896c1b44a30c
  R=$2
  A=$3
  EVENTO=$4
  [[ $R =~ ^[1-9][0-9]*$ && $A =~ ^[1-9][0-9]*$ ]] || return 1
  printf 'paso=%s sha=%s run=%s intento=%s evento=%s\n' "$paso" "$OBJ" "$R" "$A" "$EVENTO"
  datos=$(gh api "repos/$REPO/actions/runs/$R/attempts/$A" 2>/dev/null) ||
    { printf '%s\n' 'Error al consultar el intento'; return 1; }
  validar_run <<<"$datos" ||
    { printf '%s\n' 'Intento ajeno al cierre o sin éxito'; return 1; }

  jobs=$(gh api --paginate --slurp \
    "repos/$REPO/actions/runs/$R/attempts/$A/jobs?per_page=100" 2>/dev/null |
    jq -ce '[.[] | .jobs[]]') ||
    { printf '%s\n' 'Error al consultar los jobs del intento'; return 1; }

  jq -e --arg sha "$OBJ" --argjson run "$R" '
    length > 0
    and all(.[]; .head_sha == $sha and .run_id == $run and .status == "completed"
      and (.conclusion == "success" or .conclusion == "skipped" or .conclusion == "neutral"))
    and (["Tests (bats)", "Lint (yamllint, ansible-lint, shellcheck)", "Secretos (gitleaks)"] |
      . as $nombres | length == 3)
  ' >/dev/null <<<"$jobs" || return 1

  jq -e '
    . as $jobs |
    all(["Tests (bats)", "Lint (yamllint, ansible-lint, shellcheck)", "Secretos (gitleaks)"][];
      . as $nombre |
      [$jobs[] | select(.name == $nombre)] | length == 1 and .[0].conclusion == "success")
  ' >/dev/null <<<"$jobs" || return 1

  if [[ $paso == 3 ]]; then
    jq -r '.[] | [(if .conclusion == "success" then "pass" else "skipping" end), .name] | @tsv' <<<"$jobs"
    return
  fi

  job=$(jq -ce '.[] | select(.name == "Tests (bats)")' <<<"$jobs") || return 1
  id=$(jq -er '.id | select(type == "number" and . > 0)' <<<"$job") || return 1
  printf 'job=%s\n' "$id"

  if [[ $paso == 4a ]]; then
    jq -er '
      [.steps[] | select(.name == "Preparar imágenes y user namespaces para los tests reales")] |
      select(length == 1 and .[0].conclusion == "success") |
      .[0] | "\(.conclusion) \(.name)"' <<<"$job"
    return
  fi

  [[ $paso == 4b ]] || return 1
  log=$(gh run view "$R" -R "$REPO" --attempt "$A" --job "$id" --log 2>/dev/null) ||
    { printf '%s\n' 'Log del job no disponible'; return 1; }

  awk -F '\t' '
    $1 == "Tests (bats)" && $2 == "Correr los tests (make test)" {
      sub(/^[^\t]*\t[^\t]*\t/, "")
      sub(/^[^[:space:]]+[[:space:]]/, "")
      print
    }' <<<"$log" | validar_tap
}
```

En la primera expresión `jq` de `paso_remoto`, usar únicamente `length > 0 and all(…)`. Eliminar las dos líneas finales de esa expresión que empiezan por `and (["Tests (bats)"` y `. as $nombres`. La segunda expresión es la que verifica la presencia y el resultado de los tres nombres.

**Test completo del verificador**. Ejecutar tras definir las funciones y antes de los comandos remotos. Usa datos sintéticos y no llama a GitHub.

```bash
(
  set -euo pipefail
  R=42 A=1 EVENTO=pull_request
  datos=$(jq -nc --arg sha "$OBJ" '{
    id:42,run_attempt:1,head_sha:$sha,path:".github/workflows/ci.yml",
    event:"pull_request",head_branch:"bugfix/ci-tests-reales",
    status:"completed",conclusion:"success",pull_requests:[{number:82}]
  }')
  validar_run <<<"$datos"
  if validar_run <<<"$(jq '.head_sha = "a86a7d812a5675103f54401719cd66394ebcd7f7"' <<<"$datos")"; then exit 1; fi
  if validar_run <<<"$(jq '.pull_requests = [{number:83}]' <<<"$datos")"; then exit 1; fi
  if validar_run <<<"$(jq '.run_attempt = 2' <<<"$datos")"; then exit 1; fi

  tap=$(cat <<'TAP'
  TESTS_REALES: 1
ok 977 firewall isla→isla: iptables-restore acepta el bloque (en un netns propio, sin tocar el host)
ok 988 firewall islas: en un netns, el uid de isla no abre un puerto local y sí el resolver (iptables real)
ok 944 imagen real: lee el token del archivo con raíz de solo lectura, sin capacidades y como 65532 (sin red)
ok 992 plantilla sitios: Caddy real valida el bloque y pone los nombres exactos antes que el comodín
TAP
)
  validar_tap <<<"$tap"
  rechaza() {
    if validar_tap >/dev/null <<<"$1"; then return 1; fi
  }
  rechaza "${tap/TESTS_REALES: 1/TESTS_REALES: 0}"
  rechaza "${tap/ok 988/not ok 988}"
  rechaza "${tap/(iptables real)/(iptables real) # skip sin unshare}"
  rechaza "${tap%$'\n'*}"
  rechaza "$tap"$'\nok 993 otro test # skip dockerd no está instalado'
  rechaza "$tap"$'\nnot ok 999 otro test'
  rechaza "$tap"$'\nTESTS_REALES=1: este test no se salta en el CI'
  printf '%s\n' 'Pruebas del verificador remoto: OK'
)
```

Esperado: cinco líneas de evidencia sintética seguidas de `Pruebas del verificador remoto: OK`, con salida `0`.

**Comando de verificación remota**. Ejecutar con `R`, `A` y `EVENTO` ya seleccionados. Los argumentos quedan incorporados al comando registrado. Solo aceptar el cierre si los tres bloques salen en verde.

```bash
(
  set -euo pipefail
  definiciones=$(declare -f validar_run validar_tap paso_remoto)
  for paso in 3 4a 4b; do
    printf -v llamada 'paso_remoto %q %q %q %q' "$paso" "$R" "$A" "$EVENTO"
    bash "$S/verificar.sh" "$SLUG" final \
      "set -euo pipefail"$'\n'"$definiciones"$'\n'"$llamada"
  done
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
)
```

**Aceptación verificable**.

- Paso 3: línea `paso=3 sha=cac800b60f8688276785ee6c58ce896c1b44a30c run=… intento=… evento=…`, estados `pass` de `Tests (bats)`, `Lint (yamllint, ansible-lint, shellcheck)` y `Secretos (gitleaks)`, y ningún job fuera de `pass|skipping`. Los jobs se consultan por intento. [API de jobs por intento](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run-attempt)
- Paso 4a: la misma identidad, `job=…` y `success Preparar imágenes y user namespaces para los tests reales`.
- Paso 4b: la misma identidad y el mismo `job=…`, `TESTS_REALES=1` y cuatro líneas `ok` para los dos tests de netns y los dos de imagen. El filtro rechaza cualquier `not ok`, salto de las guardas reales o diagnóstico de `saltar_o_fallar` en el paso de tests. Solo salen al registro los títulos fijos validados.
- Cada bloque termina con `### VERIFICAR fin tarea=final rojo=0 exit=0`. El espejo coincide byte a byte. El anexo y el run `47350100249` quedan como antecedentes de `a86a7d8`.

Si GitHub agota la espera, registrar `CI sin ejecutar`. Si el intento falla por límite de Docker Hub, el arquitecto puede reejecutar el run exacto una vez para obtener los tres jobs en el mismo intento. Si se repite, registrar `límite de Docker Hub`. Si falla la preparación, el runner o el timeout del job, registrar SHA, run, intento, paso y diagnóstico sin valores sensibles. Si falla una aserción de producto, registrar el nombre del test y dejar bloqueado el cierre. Los arreglos posteriores pertenecen a otro plan. [Reejecución de GitHub Actions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)

## Tarea 5: Presentar `d21aff7..cac800b` a revisión completa

**Archivos**. El arquitecto corrige exclusivamente `$STATE/base.txt`. `claude-arquitecto.sh revisar` regenera `$STATE/diff.patch`, `$STATE/log.txt`, `$STATE/cambiados.txt`, `$STATE/sin-commit.txt` y los artefactos normales de revisión. Preservar las revisiones anteriores y ambos registros de verificación. El replanteo automático ya contempla versionar el plan sin borrar rondas. Evitar `sellar`, que recalcula la base y borra historial. [claude-arquitecto.sh](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:732) · [Reemplazo del plan tras replanteo](/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1015)

**Test completo de alcance**. Se puede ejecutar aunque el remoto siga pendiente. Valida los objetos Git, con independencia de la rama activa. Debe imprimir `Alcance r3: OK` y terminar en `0`.

```bash
alcance_r3() {
  test "$(git rev-parse "$OBJ^")" = "$T2" &&
  test "$(git rev-list --count "$T2..$OBJ")" = 1 &&
  test "$(git rev-list --reverse "$BASE..$OBJ")" = "$(printf '%s\n' "$T1" "$T2" "$OBJ")" &&
  test "$(git diff --numstat "$T2" "$OBJ")" = \
    "$(printf '13\t0\ttests/ci-tests-reales.bats\n3\t3\ttests/islas.bats')" &&
  printf '%s\n' 'Alcance r3: OK'
}
alcance_r3
```

**Comando de entrega**. Ejecutar después de los tres verdes de la Tarea 4. La sesión pasa temporalmente a `OBJ` y restaura la rama original al salir. Ante un árbol modificado o un fallo del checkout, detenerse y conservar el estado.

```bash
(
  set -euo pipefail
  alcance_r3
  test "$(git symbolic-ref --short HEAD)" = "$RAMA"
  partida=$(git rev-parse HEAD)
  test -z "$(git --no-optional-locks status --porcelain=v1)"
  cmp -s "$WORK/verificacion.txt" "$STATE/verificacion.espejo"
  bash "$S/comprobar-patrones.sh" "$STATE/plan.md"
  git switch --detach "$OBJ"
  trap 'git switch "$RAMA" && test "$(git rev-parse HEAD)" = "$partida"' EXIT
  test "$(git rev-parse HEAD)" = "$OBJ"
  test -z "$(git --no-optional-locks status --porcelain=v1)"

  printf '%s\n' "$BASE" >"$STATE/base.txt"
  test "$(head -n 1 "$STATE/base.txt")" = "$BASE"

  rc=0
  ARQ_REPLAN_AUTO=0 bash "$S/claude-arquitecto.sh" revisar "$SLUG" || rc=$?

  git diff --no-ext-diff --no-textconv "$BASE" "$OBJ" | cmp -s - "$STATE/diff.patch"
  test ! -s "$STATE/sin-commit.txt"
  test "$(git rev-list --count "$BASE..HEAD")" = 3
  printf 'Entrega comprobada: base=%s cierre=%s revisión_exit=%d\n' "$BASE" "$OBJ" "$rc"
  exit "$rc"
)
```

**Aceptación verificable**. `diff.patch` coincide byte a byte con el diff ordinario `BASE..OBJ`. `log.txt` contiene los tres commits del carril y `sin-commit.txt` está vacío. La revisión identifica `cac800b` como cierre y cita los tres bloques remotos del mismo intento. Si el script devuelve `4` por `APROBADO-PROVISIONAL`, el arquitecto ejecuta `bash "$S/claude-arquitecto.sh" confirmar "$SLUG"` con un revisor independiente, en la misma posición temporal de `HEAD=OBJ` y tras comprobar la base, antes de declarar el cierre. Cualquier `CAMBIOS`, bloqueo o falta de confirmación mantiene la entrega pendiente. Al salir, la rama original conserva su SHA de entrada.

## Fuera de alcance

- Reescribir, recrear, reordenar o incorporar commits. `a86a7d8`, la ampliación a 35 guardas y los merges posteriores quedan en su propio carril.
- Cambiar `.github/workflows/ci.yml`, `tests/ayudante.bash`, las plantillas o la lógica de los tests. El código de las Tareas 1–3 ya está construido.
- Mover la rama del PR #82, reabrirlo, crear otro PR, hacer force-push o fusionar cambios. La única publicación prevista es la referencia nueva para `workflow_dispatch`, si hace falta y el arquitecto dispone de autorización.
- Ejecutar Docker, `unshare`, la suite Bats completa o CI/CD en el Xeon. Tampoco cambiar `CARGA_MAX_TRABAJOS` ni `CARGA_MAX_HOLGADO`.
- Editar a mano la evidencia o el espejo, sustituir salidas, borrar revisiones, desactivar compuertas o tocar los registros de r2. Evitar leer archivos de credenciales o llaves, `.env` y contenido sops descifrado. Mantener los logs crudos fuera de la evidencia y del reporte.

PLAN_LISTO
