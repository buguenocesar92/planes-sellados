# Plan: automerge-parches

Rama `feature/automerge-parches`, apilada sobre `feature/cve-merge-gate-ref-fijada` (HEAD `af6526e`), que a su vez
va sobre los PR #14/#15 del merge gate. Worktree `/home/cesar/ai-worktrees/scripts-automerge`. Repo `~/Dev/scripts`
(cuenta personal `buguenocesar92`); la herramienta opera sobre `muni` y `personal` por separado y nada de este plan
cruza entidades: el dueño, la cuenta, el token y el estado siguen saliendo de `cmg_configurar`.

Objetivo (ítem 9 de la lista de automatización): los PRs de **dependabot** y de **cve-autofix** cuyo cambio sea solo
de nivel parche (semver x.y.Z; 0.x cuenta como menor/mayor) y con CI en verde estricto se fusionan solos a `develop`
por el camino que ya existe (`merge-gated.sh`: merge commit, rama conservada, nunca `main`). Menores y mayores quedan
para César con un aviso acotado. **El timer no se enciende**: este plan no toca systemd, timers ni cron, no ejecuta
`instalar-cve-merge-gate.sh`, no hace push, PR, merge ni llamadas reales a GitHub (todo test usa el `gh` y el `curl`
falsos de `ci-xeon/tests/stubs-cmg`).

Todo se prototipó fuera del repo (`~/ai-worktrees/.proto-automerge`, copia de `af6526e`): con el código de referencia
de abajo la suite queda en **196 ok** (170 actuales + 5 + 7 + 5 + 8 + 1), `shellcheck -x` sale 0, y
`red-team-fuzzer --todo` y `universal-pattern-detector --with-semgrep --todo` dan 0 ALTO / 0 MEDIO. Los cuatro
archivos de tests nuevos fallan contra `af6526e` (rojo comprobado: 1 de 5, 0 de 7, 0 de 5 y 0 de 8 pasan; el único que
pasa es la guarda de regresión «el parche sigue fusionándose»). Los tests son el contrato y el código de referencia
la implementación validada: **transcribir, no rediseñar**. Tests existentes que cambian: solo se agrega uno al final
de `test-instalar-cve-merge-gate.bats` (Tarea 4); `cmg-ayudante.bash` y `stubs-cmg/gh` ganan helpers sin cambiar los
que ya hay.

## Diagnóstico

Línea base medida hoy en el worktree: `bats ci-xeon/tests/` → `1..170`, 170 ok, rc 0.

### Lo que el gate ya hace y se reutiliza tal cual
- Única vía de fusión `merge-gated.sh` con `--merge --match-head-commit` (`ci-xeon/cve-merge-gate:1089`), relectura del
  head antes de fusionar (`:1081-1085`) y 2.º padre del merge = head validado (`:1121-1136`); `merge-gated.sh` es
  genérico (no mira autor ni rama: `~/Dev/scripts/ci-xeon/merge-gated.sh:98,122-134`), así que sirve igual para
  dependabot.
- Idle-awareness `cmg_host_libre` (`:226-265`, llamada en `:1240`), tope diario (`:1237`), freno (`:1229`), merge
  pendiente que bloquea (`:1235`), lock de despliegue tomado justo antes de fusionar (`:1268-1273`), `--informe` sin
  efectos (`:1177-1223`) y `--dry-run` por defecto (`:1294`).
- Validación de contenido por paquete: diff de manifiesto y lock acotado (`CMG_JQ_MANIFIESTO :124-134`,
  `CMG_JQ_LOCK_COMPOSER :136-161`, `CMG_JQ_LOCK_NPM :163-198`), origen = tag publicado (`cmg_ref_es_tag :421-449`),
  entrada = la de Packagist/npm (`:521-606`) y referencia fijada (`:646-681`), todo orquestado por
  `cmg_contenido_acotado_en` (`:694-738`).

### D1. Un minor de cve-autofix se fusiona solo
`cmg_clasificar_salto` (`:60-78`) devuelve rc 0 para `minor` y `cmg_pr_elegible` (`:773`) solo corta en rc≠0, así que
`v7.3.9 -> v7.4.23` sale elegible y `cmg_corrida` lo fusiona (`:1251`, `:1279`). El encabezado lo dice: «fusiona a
develop los PRs CVE patch/minor» (`:2`) y la unidad también (`instalar-cve-merge-gate.sh:56`). César pidió solo parches.
0.x ya se trata como mayor (`:72-74`) y no cambia.

### D2. El gate nunca ve un PR de dependabot
`cmg_candidatos` (`:353-378`) busca solo `label:security` (`:358`) y filtra por título `security(deps): ` (`:362`).
Aunque llegara, `cmg_pr_elegible` lo rechaza: rama `^bugfix/cve-auto-` (`:757`), autor en `CMG_AUTORES` (`:759`),
etiqueta `security` (`:760`), título (`:761`), paquete único sacado del título (`:774`), y commits de la identidad del
bot de cve-autofix (`cmg_commits_del_bot :383-401`). Forma real medida (solo lectura) en
`~/Dev/muni/licencias-graneros`: `.github/dependabot.yml` abre los PRs contra `develop` con el grupo `menores`
(`update-types: [minor, patch]`); el commit `0dc10e4b` («bump the menores group … with 15 updates») tiene autor
`dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>`, committer `GitHub <noreply@github.com>` y firma
de GitHub (`%G?` = `E` localmente por no tener la clave, `verified` en la API).

### D3. Un grupo «menores» arrastra mayores que su título no nombra
Memoria del 28-nov (`dependabot-menores-arrastra-mayores`): los PRs `dependabot/composer/develop/menores-*` suben
`spatie/laravel-permission` 7.4.2 → 8.5.1 (transitivo, roles y permisos) y `muni-graneros/laravel-muni-ui` 0.19 → 0.22
(0.x). La tabla del cuerpo de `0dc10e4b` lista 15 paquetes directos; los transitivos solo están en el lock. Los
programas jq actuales asumen **un** paquete: `quita` (`:126`), `sin` de composer (`:140-142`) y `sin`/`raiz` de npm
(`:181-186`) solo sacan `$p`, así que un lock con varios paquetes cambiados se rechaza entero. Para dependabot el
conjunto de paquetes tiene que salir del diff del lock (base vs head) y cada uno debe ser parche.

### D4. «CI verde» no mira los estados de commit
`cmg_estado_ci` (`:320-338`) solo lee `commits/<ref>/check-runs`. Cancelled y neutral ya dan `indeterminado` (no
verde) y el head se reconfirma antes de fusionar (`:1081-1085`), pero un estado de commit (`commits/<ref>/status`,
API de statuses) fallido o pendiente no frena nada, y `gh pr checks` sí lo cuenta. Sin estados la API responde
`state: pending` con `statuses: []` (por eso se mira cada estado y no el combinado).

### D5. Avisos de revisión humana sin tope
`cmg_corrida` avisa cada PR rc 3 con `cmg_avisar_una_vez` (`:1253-1255`): uno por PR, pero sin límite por día. Con
dependabot entran ~38 repos municipales con un grupo «menores» semanal casi siempre con algún minor: ~38 avisos de
Telegram el lunes. «Aviso acotado» = uno por PR, a lo más `CMG_AVISOS_DIA` (defecto 5) por día y entidad, y un único
resumen al pasar el tope; el resto queda en `--informe`.

### Riesgos que el plan no cambia (para César)
- Paquetes privados (`muni-graneros/laravel-muni-*`) no están en Packagist: un grupo que los toque sale «Packagist no
  conoce el paquete» → revisión humana (falla cerrado, `:528`).
- Un bump de Filament sin `filament:assets` deja el CI rojo en los repos municipales → nunca se fusiona.
- Alguien con escritura puede crear por la API un commit firmado por GitHub con autor `dependabot[bot]`; ya tiene
  escritura igual, y el contenido sigue acotado a parches verificados contra tag, Packagist/npm y la referencia fijada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos caminos de elegibilidad (cve-autofix y dependabot) que
  comparten las mismas funciones de validación; basta con parametrizar las existentes (`cmg_commits_de`,
  `cmg_json_acotado` con un conjunto de nombres, `cmg_contenido_acotado` sin paquete) y una función hermana
  `cmg_pr_elegible_dependabot`. Un Strategy o un Template Method en bash agregarían indirección sin ganar nada.

## Reglas para el constructor (todas las tareas)
- Commits locales por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, **sin** atribución a
  IA ni `Co-Authored-By`. Nada de push, PR, `gh` real, timers, systemd, cron ni `instalar-cve-merge-gate.sh` real.
- Solo se tocan `ci-xeon/cve-merge-gate`, `ci-xeon/instalar-cve-merge-gate.sh` (una línea, Tarea 4) y
  `ci-xeon/tests/**`. No tocar `deploy-lock.sh`, `merge-gated.sh`, **`despachador.sh`** (lo cambia otra sesión en `feat/ci-prioridad-en-caliente`) ni nada fuera de `ci-xeon/`.
- Antes de implementar cada tarea, escribir sus tests y registrar el rojo con `verificar.sh … --rojo`.
- `shellcheck -x ci-xeon/cve-merge-gate` en 0 al cerrar cada tarea.

## Tarea 1: solo parches de cve-autofix y CI verde estricto con estados de commit

Archivos: `ci-xeon/cve-merge-gate` (`cmg_estado_ci`, una línea en `cmg_pr_elegible`), `ci-xeon/tests/stubs-cmg/gh`,
`ci-xeon/tests/cmg-ayudante.bash` (helper `fx_status`), test nuevo `ci-xeon/tests/test-cve-merge-gate-solo-parche.bats`.

Contrato:
- `cmg_pr_elegible`: si la clase no es `patch` → rc 3 con `salto <clase> (<antes> <despues>): solo los parches se
  fusionan solos`. `cmg_clasificar_salto` no cambia (sigue clasificando `minor` con rc 0; su test lo cubre).
- `cmg_estado_ci <d> <r> <ref>`: además de los check-runs lee `repos/<d>/<r>/commits/<ref>/status`. Error, vacío o
  forma rara → rc 2. Sin estados: decide check-runs. Cualquier `failure`/`error` → `rojo`; `pending` → `pendiente`;
  check-runs no verdes mandan; `sin_checks` + estados todos `success` → `verde`.
- `stubs-cmg/gh`: una llamada a `…/commits/<ref>/status` solo la sirve una ruta cuyo patrón contenga `status`; sin
  ruta propia responde «sin estados» (así los 170 tests actuales, que usan rutas amplias como `'commits/s1/'`, no
  cambian). Un test que quiera otro estado lo antepone con `ruta_primero`.

Test (archivo completo, `ci-xeon/tests/test-cve-merge-gate-solo-parche.bats`):

```bash
#!/usr/bin/env bats
# automerge-parches, tarea 1: solo los parches se fusionan solos y el CI tiene que estar verde de verdad
# (check-runs y estados de commit: nada cancelado, neutral, pendiente ni rojo).
bats_require_minimum_version 1.5.0
load cmg-ayudante

TITULO_MINOR='security(deps): corrige CVE-2026-3333 en symfony/http-kernel (v7.3.9 -> v7.4.23)'

setup() {
  cmg_entorno
  fx_busqueda "$(item_busqueda demo 42 "$TITULO_PATCH")"
  escenario_verde demo 42
}

alertas() { find "$ALERTAS" -maxdepth 1 -name 'alerta.*' 2>/dev/null | wc -l; }

@test "test_cve_merge_gate_minor_de_cve_autofix_queda_para_revision_humana" {
  fx_busqueda "$(item_busqueda demo 46 "$TITULO_MINOR")"
  escenario_verde demo 46 "$TITULO_MINOR"
  fn cmg_pr_elegible muni-graneros demo 46
  [ "$status" -eq 3 ] || { echo "$status: $output"; return 1; }
  [[ "$output" == *"salto minor (v7.3.9 v7.4.23): solo los parches se fusionan solos"* ]] || { echo "$output"; return 1; }
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"OMITIDO muni-graneros/demo#46: salto minor"* ]] || { echo "$output"; return 1; }
  [ ! -s "$MG_LOG" ]
  [ "$(alertas)" -eq 1 ]; grep -q 'demo#46 no se fusiona solo: salto minor' "$ALERTAS"/alerta.*
  [ -e "$EST/avisados/demo-46" ]
}

@test "test_cve_merge_gate_minor_en_informe_es_revision_humana" {
  fx_busqueda "$(item_busqueda demo 46 "$TITULO_MINOR")"
  escenario_verde demo 46 "$TITULO_MINOR"
  run "$CMG" --informe --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"REVISION HUMANA muni-graneros/demo#46: salto minor"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"PROXIMA CORRIDA: no fusionaría (ningún candidato elegible)"* ]]
}

@test "test_cve_merge_gate_patch_sigue_fusionandose" {
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"FUSIONADO muni-graneros/demo#42"* ]] || { echo "$output"; return 1; }
}

@test "test_cve_merge_gate_estado_ci_mira_tambien_los_estados_de_commit" {
  fx_checks ok.json success skipped; : > "$GH_FIXTURES/rutas.tsv"; ruta 'commits/s1/check-runs' ok.json
  fn cmg_estado_ci muni-graneros demo s1
  [ "$status" -eq 0 ]; [ "$output" = verde ]            # sin estados de commit: decide check-runs
  for caso in "success:verde" "failure:rojo" "error:rojo" "pending:pendiente"; do
    fx_status "st-${caso%%:*}.json" success "${caso%%:*}"
    ruta_primero 'commits/s1/status' "st-${caso%%:*}.json"
    fn cmg_estado_ci muni-graneros demo s1
    [ "$status" -eq 0 ] || { echo "$caso: $status"; return 1; }
    [ "$output" = "${caso#*:}" ] || { echo "$caso dio $output"; return 1; }
    sed -i '1d' "$GH_FIXTURES/rutas.tsv"
  done
  # check-runs no verdes mandan aunque los estados de commit estén verdes; solo estados verdes sin check-runs = verde
  fx_status st-ok.json success
  fx_checks cancelado.json success cancelled; fx_checks vacio.json
  : > "$GH_FIXTURES/rutas.tsv"; ruta 'commits/s1/status' st-ok.json
  ruta 'commits/s1/check-runs' cancelado.json; ruta 'commits/s2/check-runs' vacio.json; ruta 'commits/s2/status' st-ok.json
  fn cmg_estado_ci muni-graneros demo s1; [ "$output" = indeterminado ] || { echo "$output"; return 1; }
  fn cmg_estado_ci muni-graneros demo s2; [ "$output" = verde ] || { echo "$output"; return 1; }
  # forma rara, 403 o vacío de la API de estados → no verificable
  echo '{"state":"success"}' > "$GH_FIXTURES/raro.json"; ruta_primero 'commits/s1/status' raro.json
  fn cmg_estado_ci muni-graneros demo s1; [ "$status" -eq 2 ]
  run env STUB_GH_403='commits/s2/status' bash -c 'source "$CMG"; cmg_estado_ci muni-graneros demo s2'
  [ "$status" -eq 2 ]
  run env STUB_GH_VACIO='commits/s2/status' bash -c 'source "$CMG"; cmg_estado_ci muni-graneros demo s2'
  [ "$status" -eq 2 ]
}

@test "test_cve_merge_gate_estado_de_commit_rojo_o_pendiente_en_el_head_no_fusiona" {
  for st in failure pending; do
    fx_status "head-$st.json" success "$st"; ruta_primero "commits/$HEADSHA/status" "head-$st.json"
    run "$CMG" --ejecutar --entidad muni
    [ "$status" -eq 0 ] || { echo "$st: $output"; return 1; }
    [[ "$output" == *"OMITIDO muni-graneros/demo#42: CI del head "* ]] || { echo "$st: $output"; return 1; }
    [ ! -s "$MG_LOG" ] || { echo "$st fusionó"; return 1; }
    sed -i '1d' "$GH_FIXTURES/rutas.tsv"
  done
}
```

Implementación de referencia:

1. En `cmg_pr_elegible`, justo después de la línea `clase="$(cmg_clasificar_salto $vers)" || …`:
```bash
  # solo los parches se fusionan solos: un minor queda para revisión humana (ítem 9, automerge de parches)
  [[ "$clase" == patch ]] || { echo "salto $clase ($vers): solo los parches se fusionan solos"; return 3; }
```
2. `cmg_estado_ci` completo (reemplaza la función y su comentario):
```bash
# cmg_estado_ci <dueño> <repo> <ref> → verde|rojo|pendiente|indeterminado|sin_checks (rc 0); rc 2 no verificable.
# Junta los check-runs (cancelled y neutral = indeterminado) y los estados de commit: verde solo si ninguno de los
# dos dice otra cosa (lo mismo que exigir bucket pass/skipping en todos los checks de gh pr checks).
cmg_estado_ci() {
  local d="$1" r="$2" ref="$3" est st
  cmg_api "check-runs $d/$r@$ref" --paginate "repos/$d/$r/commits/$ref/check-runs?per_page=100" || return 2
  est="$(jq -s -r '
    if all(.[]; type=="object" and (.check_runs|type)=="array") then . else error("forma") end
    | map(.check_runs) | add // []
    | map(select(.name|contains("Dependabot")|not))
    | group_by(.name) | map(max_by(.started_at // ""))
    | if length==0 then "sin_checks"
      elif any(.[]; .status=="completed" and (.conclusion|IN("failure","timed_out","action_required","startup_failure"))) then "rojo"
      elif any(.[]; .status!="completed") then "pendiente"
      elif all(.[]; .conclusion|IN("success","skipped")) then "verde"
      else "indeterminado" end' <<<"$CMG_JSON" 2>/dev/null)" || { cmg_log "check-runs $d/$r@$ref: forma inesperada"; return 2; }
  case "$est" in
    verde|rojo|pendiente|indeterminado|sin_checks) ;;
    *) cmg_log "check-runs $d/$r@$ref: estado inesperado"; return 2 ;;
  esac
  # estados de commit (API de statuses): gh pr checks también los cuenta. Sin ninguno la API responde state=pending
  # con statuses vacío, así que se mira cada estado y no el combinado.
  cmg_api "status $d/$r@$ref" "repos/$d/$r/commits/$ref/status" || return 2
  st="$(jq -r '
    if type == "object" and (.statuses | type) == "array" and all(.statuses[]; type == "object") then .statuses
    else error("forma") end
    | if length == 0 then "ninguno"
      elif any(.[]; .state == "failure" or .state == "error") then "rojo"
      elif any(.[]; .state == "pending") then "pendiente"
      elif all(.[]; .state == "success") then "verde"
      else "indeterminado" end' <<<"$CMG_JSON" 2>/dev/null)" || { cmg_log "status $d/$r@$ref: forma inesperada"; return 2; }
  case "$est/$st" in
    */ninguno) printf '%s\n' "$est" ;;
    rojo/*|*/rojo) echo rojo ;;
    pendiente/*|*/pendiente) echo pendiente ;;
    indeterminado/*|*/indeterminado) echo indeterminado ;;
    verde/verde|sin_checks/verde) echo verde ;;
    *) cmg_log "status $d/$r@$ref: estado inesperado"; return 2 ;;
  esac
}
```
3. `stubs-cmg/gh`, rama `api)`: el bucle de rutas pasa a ignorar, para una llamada de estados de commit, las rutas cuyo
   patrón no contenga `status` (los tests actuales usan rutas amplias como `'commits/s1/'` para los check-runs), y sin
   ruta propia responde «sin estados». El bloque desde después de `STUB_GH_VACIO` hasta el 404 queda así:
```bash
    # estados de commit (automerge-parches, tarea 1): solo los sirve una ruta que nombre "status"; las rutas amplias de
    # los tests de check-runs (p. ej. 'commits/s1/') no los capturan
    es_status=0; grep -qE -- 'repos/[^ ]+/commits/[^/ ]+/status( |$)' <<<"$args" && es_status=1
    while IFS=$'\t' read -r patron archivo; do
      [[ -n "$patron" ]] || continue
      [[ $es_status == 0 || "$patron" == *status* ]] || continue
      if grep -qE -- "$patron" <<<"$args"; then cat "$GH_FIXTURES/$archivo"; exit 0; fi
    done < "$GH_FIXTURES/rutas.tsv"
    # estados de commit sin ruta propia: ninguno, como en los repos reales (automerge-parches, tarea 1)
    if (( es_status )); then
      printf '{"state":"pending","total_count":0,"statuses":[]}\n'; exit 0
    fi
    printf '{"message":"Not Found"}\n'; echo 'gh: Not Found (HTTP 404)' >&2; exit 1 ;;
```
4. `cmg-ayudante.bash`, antes de `# fx_runs <archivo> [status]...`:
```bash
# fx_status <archivo> [success|failure|error|pending]...: GET commits/<ref>/status (sin estados: state=pending, vacío)
fx_status() {
  local a="$1"; shift
  printf '%s\n' "$@" | jq -R -s -c 'split("\n")|map(select(length>0))|to_entries|map({context:("ext"+(.key|tostring)),state:.value})
    | {state:(if length==0 then "pending" elif all(.[]; .state=="success") then "success" else "failure" end),
       total_count:length, statuses:.}' > "$GH_FIXTURES/$a"
}
```

Verificación:
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 1 --rojo 'bats ci-xeon/tests/test-cve-merge-gate-solo-parche.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 1 'bats ci-xeon/tests/ && shellcheck -x ci-xeon/cve-merge-gate ci-xeon/tests/stubs-cmg/gh'
```
Salida esperada: el rojo sale 0 (4 de 5 fallan antes de implementar); la segunda, `1..175` y 175 ok, rc 0.
Criterios: un minor de cve-autofix nunca llega a `merge-gated`; un estado de commit rojo o pendiente en el head deja el
PR `OMITIDO … CI del head <estado>`; los 170 tests anteriores siguen verdes sin tocarlos.
Commit: `fix(ci-xeon): cve-merge-gate solo fusiona parches y exige verdes también los estados de commit`.

## Tarea 2: qué cambia un lockfile y validadores acotados a un conjunto de paquetes

Archivos: `ci-xeon/cve-merge-gate` (`CMG_JQ_MANIFIESTO`, `CMG_JQ_LOCK_COMPOSER`, `CMG_JQ_LOCK_NPM`, `cmg_json_acotado`,
nuevos `CMG_JQ_CAMBIOS_COMPOSER`, `CMG_JQ_CAMBIOS_NPM` y `cmg_cambios_lock`), `ci-xeon/tests/cmg-ayudante.bash` (helper
`fx_lock_multi`), test nuevo `ci-xeon/tests/test-cve-merge-gate-cambios-lock.bats`.

Contrato:
- `cmg_json_acotado <ruta> <base> <head> <p> <antes> <despues> [<nombres-json>]`: con el 7.º argumento (array JSON de
  nombres) el diff puede tocar **cualquiera** de esos paquetes y el de `<p>` se valida como hoy; sin él vale `[<p>]` y
  el comportamiento es idéntico al actual (los tests existentes lo llaman con 6 argumentos).
- `cmg_cambios_lock <ruta> <base> <head>` (solo `composer.lock` o `package-lock.json`): rc 0 e imprime
  `paquete<TAB>antes<TAB>despues` por paquete cambiado (orden por nombre), todos `patch`; rc 3 si alguno no es parche
  (`<ruta>: N de M paquetes no son parche: <hasta 3 «p a -> z (clase)»>[ y K más]`), si el lock agrega o quita
  paquetes/copias, si un paquete npm cambia en varias copias con saltos distintos o si el lock npm no tiene `packages`
  (v1); rc 1 si no es JSON, hay duplicados, nombres inválidos o no cambia nada. En npm el nombre es lo que sigue al
  último `node_modules/` de la clave.

Test (archivo completo, `ci-xeon/tests/test-cve-merge-gate-cambios-lock.bats`):

```bash
#!/usr/bin/env bats
# automerge-parches, tarea 2: qué paquetes cambia un lockfile (el título de un PR agrupado de dependabot no nombra los
# transitivos que arrastra) y validadores de manifiesto y lock acotados a un conjunto de paquetes.
bats_require_minimum_version 1.5.0
load cmg-ayudante

A1="$(printf '%040d' 0 | tr 0 a)"; A2="$(printf '%040d' 0 | tr 0 b)"
B1="$(printf '%040d' 0 | tr 0 d)"; B2="$(printf '%040d' 0 | tr 0 e)"
P1="$(printf '%040d' 0 | tr 0 f)"; P2="$(printf '%040d' 0 | tr 0 9)"

setup() { cmg_entorno; D="$BATS_TEST_TMPDIR"; }

# npm_lock <axios> <follow-redirects> [extra-jq]: package-lock v3 con dos paquetes del registro y una copia anidada
npm_lock() {
  jq -n --arg a "$1" --arg f "$2" '
    def e($p; $v): {version: $v, resolved: ("https://registry.npmjs.org/" + $p + "/-/" + $p + "-" + $v + ".tgz"),
                    integrity: ("sha512-" + ($p + $v | gsub("[^A-Za-z0-9]"; "")) + "==")};
    {name: "x", lockfileVersion: 3, packages: {"": {name: "x", dependencies: {axios: "^1.7.0"}},
      "node_modules/axios": e("axios"; $a), "node_modules/follow-redirects": e("follow-redirects"; $f),
      "node_modules/legacy/node_modules/axios": e("axios"; $a), "node_modules/legacy": e("legacy"; "2.0.0")}}' | jq "${3:-.}"
}

@test "test_cve_merge_gate_cambios_lock_composer_lista_cada_paquete_que_cambia_con_sus_versiones" {
  fx_lock_multi "laravel/framework=v13.42.1=$A1" "firebase/php-jwt=v7.2.1=$B1" "rector/rector=2.8.4=$P1" > "$D/b.json"
  fx_lock_multi "laravel/framework=v13.42.2=$A2" "firebase/php-jwt=v7.2.2=$B2" "rector/rector=2.8.4=$P1" > "$D/h.json"
  fn cmg_cambios_lock composer.lock "$D/b.json" "$D/h.json"
  [ "$status" -eq 0 ] || { echo "$status: $output"; return 1; }
  [ "$output" = "$(printf 'firebase/php-jwt\tv7.2.1\tv7.2.2\nlaravel/framework\tv13.42.1\tv13.42.2')" ] || { echo "$output"; return 1; }
}

@test "test_cve_merge_gate_cambios_lock_composer_un_transitivo_menor_o_mayor_es_revision_humana" {
  # el caso real del 28-nov: el grupo «menores» arrastraba spatie/laravel-permission 7 -> 8 y un 0.x que sube de menor
  fx_lock_multi "firebase/php-jwt=v7.2.1=$B1" "spatie/laravel-permission=7.4.2=$P1" "muni-graneros/laravel-muni-ui=v0.19.0=$A1" \
    "laravel/octane=v2.24.0=$A1" "rector/rector=2.8.4=$P1" > "$D/b.json"
  fx_lock_multi "firebase/php-jwt=v7.2.2=$B2" "spatie/laravel-permission=8.5.1=$P2" "muni-graneros/laravel-muni-ui=v0.22.1=$A2" \
    "laravel/octane=v2.25.0=$A2" "rector/rector=2.8.5=$P2" > "$D/h.json"
  fn cmg_cambios_lock composer.lock "$D/b.json" "$D/h.json"
  [ "$status" -eq 3 ] || { echo "$status: $output"; return 1; }
  [[ "$output" == "composer.lock: 3 de 5 paquetes no son parche: "* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"laravel/octane v2.24.0 -> v2.25.0 (minor)"* ]]
  [[ "$output" == *"muni-graneros/laravel-muni-ui v0.19.0 -> v0.22.1 (major)"* ]]
  [[ "$output" == *"spatie/laravel-permission 7.4.2 -> 8.5.1 (major)"* ]]
  [[ "$output" != *"php-jwt"* && "$output" != *rector* ]]
}

@test "test_cve_merge_gate_cambios_lock_composer_mas_de_tres_no_parche_se_resume" {
  local b=() h=() i
  for i in 1 2 3 4 5; do b+=("v/p$i=1.$i.0=$A1"); h+=("v/p$i=1.$((i + 1)).0=$A2"); done
  fx_lock_multi "${b[@]}" > "$D/b.json"; fx_lock_multi "${h[@]}" > "$D/h.json"
  fn cmg_cambios_lock composer.lock "$D/b.json" "$D/h.json"
  [ "$status" -eq 3 ]
  [[ "$output" == *"5 de 5 paquetes no son parche: v/p1 1.1.0 -> 1.2.0 (minor), v/p2 "*", v/p3 "*" y 2 más" ]] || { echo "$output"; return 1; }
  [[ "$output" != *"v/p4"* ]]
}

@test "test_cve_merge_gate_cambios_lock_composer_paquete_nuevo_quitado_o_sin_cambios" {
  fx_lock_multi "firebase/php-jwt=v7.2.1=$B1" > "$D/b.json"
  fx_lock_multi "firebase/php-jwt=v7.2.2=$B2" "evil/nuevo=1.0.0=$P1" > "$D/h.json"
  fn cmg_cambios_lock composer.lock "$D/b.json" "$D/h.json"
  [ "$status" -eq 3 ]; [[ "$output" == *"el lock agrega o quita paquetes: +evil/nuevo"* ]] || { echo "$output"; return 1; }
  fn cmg_cambios_lock composer.lock "$D/h.json" "$D/b.json"
  [ "$status" -eq 3 ]; [[ "$output" == *"-evil/nuevo"* ]] || { echo "$output"; return 1; }
  fn cmg_cambios_lock composer.lock "$D/b.json" "$D/b.json"
  [ "$status" -eq 1 ]; [[ "$output" == *"no cambia ningún paquete"* ]]
  # misma versión con otra referencia: no hay salto que clasificar → revisión humana
  fx_lock_multi "firebase/php-jwt=v7.2.1=$B2" > "$D/r.json"
  fn cmg_cambios_lock composer.lock "$D/b.json" "$D/r.json"
  [ "$status" -eq 3 ]; [[ "$output" == *"firebase/php-jwt v7.2.1 -> v7.2.1 (invalido)"* ]] || { echo "$output"; return 1; }
  # basura, duplicados y nombres raros
  echo '[1]' > "$D/x.json"
  fn cmg_cambios_lock composer.lock "$D/x.json" "$D/h.json"; [ "$status" -eq 1 ]
  jq '.packages += [.packages[0]]' "$D/h.json" > "$D/dup.json"
  fn cmg_cambios_lock composer.lock "$D/b.json" "$D/dup.json"; [ "$status" -eq 1 ]; [[ "$output" == *"dos veces"* ]]
  fx_lock_multi 'mal nombre/x=1.0.0='"$B1" > "$D/m1.json"; fx_lock_multi 'mal nombre/x=1.0.1='"$B2" > "$D/m2.json"
  fn cmg_cambios_lock composer.lock "$D/m1.json" "$D/m2.json"; [ "$status" -eq 1 ]; [[ "$output" == *"nombre de paquete inválido"* ]]
  fn cmg_cambios_lock composer.json "$D/b.json" "$D/h.json"; [ "$status" -eq 1 ]
}

@test "test_cve_merge_gate_cambios_lock_npm_agrupa_las_copias_de_un_paquete" {
  npm_lock 1.7.0 1.15.5 > "$D/b.json"; npm_lock 1.7.4 1.15.6 > "$D/h.json"
  fn cmg_cambios_lock package-lock.json "$D/b.json" "$D/h.json"
  [ "$status" -eq 0 ] || { echo "$status: $output"; return 1; }
  [ "$output" = "$(printf 'axios\t1.7.0\t1.7.4\nfollow-redirects\t1.15.5\t1.15.6')" ] || { echo "$output"; return 1; }
  # una copia anidada con otro salto: revisión humana
  npm_lock 1.7.4 1.15.6 '.packages["node_modules/legacy/node_modules/axios"].version = "1.7.3"' > "$D/h2.json"
  fn cmg_cambios_lock package-lock.json "$D/b.json" "$D/h2.json"
  [ "$status" -eq 3 ]; [[ "$output" == *"axios cambia en varias copias con saltos distintos"* ]] || { echo "$output"; return 1; }
  # copia nueva, lockfile v1 y menor
  npm_lock 1.7.4 1.15.6 '.packages["node_modules/nuevo"] = {version: "1.0.0"}' > "$D/h3.json"
  fn cmg_cambios_lock package-lock.json "$D/b.json" "$D/h3.json"
  [ "$status" -eq 3 ]; [[ "$output" == *"+node_modules/nuevo"* ]]
  echo '{"lockfileVersion":1,"dependencies":{}}' > "$D/v1.json"
  fn cmg_cambios_lock package-lock.json "$D/v1.json" "$D/v1.json"
  [ "$status" -eq 3 ]; [[ "$output" == *"sin packages (v1)"* ]]
  npm_lock 1.8.0 1.15.6 > "$D/h4.json"
  fn cmg_cambios_lock package-lock.json "$D/b.json" "$D/h4.json"
  [ "$status" -eq 3 ]; [[ "$output" == *"1 de 2 paquetes no son parche: axios 1.7.0 -> 1.8.0 (minor)"* ]] || { echo "$output"; return 1; }
}

@test "test_cve_merge_gate_json_acotado_con_varios_paquetes_composer" {
  fx_lock_multi "laravel/framework=v13.42.1=$A1" "firebase/php-jwt=v7.2.1=$B1" > "$D/b.json"
  fx_lock_multi "laravel/framework=v13.42.2=$A2" "firebase/php-jwt=v7.2.2=$B2" > "$D/h.json"
  ns='["laravel/framework","firebase/php-jwt"]'
  fn cmg_json_acotado composer.lock "$D/b.json" "$D/h.json" laravel/framework v13.42.1 v13.42.2 "$ns"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  fn cmg_json_acotado composer.lock "$D/b.json" "$D/h.json" firebase/php-jwt v7.2.1 v7.2.2 "$ns"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  # sin el conjunto (como un PR de cve-autofix) el otro paquete sigue siendo un cambio ajeno
  fn cmg_json_acotado composer.lock "$D/b.json" "$D/h.json" laravel/framework v13.42.1 v13.42.2
  [ "$status" -eq 1 ]; [[ "$output" == *"el lock cambia paquetes distintos de laravel/framework"* ]]
  # manifiesto: el conjunto quita las restricciones de todos sus paquetes, y la de cada uno se valida con su versión
  jq -n '{require: {php: "^8.4", "laravel/framework": "^13.42.1", "firebase/php-jwt": "^7.2.1"}}' > "$D/mb.json"
  jq -n '{require: {php: "^8.4", "laravel/framework": "^13.42.2", "firebase/php-jwt": "^7.2.2"}}' > "$D/mh.json"
  fn cmg_json_acotado composer.json "$D/mb.json" "$D/mh.json" laravel/framework v13.42.1 v13.42.2 "$ns"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  fn cmg_json_acotado composer.json "$D/mb.json" "$D/mh.json" firebase/php-jwt v7.2.1 v7.2.2 "$ns"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  jq '.require.php = "^8.5"' "$D/mh.json" > "$D/mh2.json"
  fn cmg_json_acotado composer.json "$D/mb.json" "$D/mh2.json" laravel/framework v13.42.1 v13.42.2 "$ns"
  [ "$status" -eq 1 ]; [[ "$output" == *"cambia algo más"* ]]
  jq '.require["firebase/php-jwt"] = "dev-main"' "$D/mh.json" > "$D/mh3.json"
  fn cmg_json_acotado composer.json "$D/mb.json" "$D/mh3.json" firebase/php-jwt v7.2.1 v7.2.2 "$ns"
  [ "$status" -eq 1 ]; [[ "$output" == *"nueva restricción de firebase/php-jwt"* ]]
}

@test "test_cve_merge_gate_json_acotado_con_varios_paquetes_npm" {
  npm_lock 1.7.0 1.15.5 > "$D/b.json"; npm_lock 1.7.4 1.15.6 > "$D/h.json"
  ns='["axios","follow-redirects"]'
  fn cmg_json_acotado package-lock.json "$D/b.json" "$D/h.json" axios 1.7.0 1.7.4 "$ns"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  fn cmg_json_acotado package-lock.json "$D/b.json" "$D/h.json" follow-redirects 1.15.5 1.15.6 "$ns"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  fn cmg_json_acotado package-lock.json "$D/b.json" "$D/h.json" axios 1.7.0 1.7.4
  [ "$status" -eq 1 ]; [[ "$output" == *"el lock cambia paquetes distintos de axios"* ]]
  # un paquete fuera del conjunto que cambia sigue rechazándose
  npm_lock 1.7.4 1.15.6 '.packages["node_modules/legacy"].version = "2.0.1"' > "$D/h2.json"
  fn cmg_json_acotado package-lock.json "$D/b.json" "$D/h2.json" axios 1.7.0 1.7.4 "$ns"
  [ "$status" -eq 1 ]; [[ "$output" == *"distintos de axios"* ]]
}
```

Implementación de referencia:

1. En `CMG_JQ_MANIFIESTO`, la línea `def quita:` pasa a:
```
def quita: reduce $s[] as $k (.; if (.[$k] | type) == "object" then .[$k] |= with_entries(select(.key | IN($ns[]) | not)) else . end);
```
2. En `CMG_JQ_LOCK_COMPOSER`, las dos primeras líneas de `def sin:` pasan a:
```
def sin: (if (.packages | type) == "array" then .packages |= map(select(.name | IN($ns[]) | not)) else . end)
       | (if (."packages-dev" | type) == "array" then ."packages-dev" |= map(select(.name | IN($ns[]) | not)) else . end)
```
3. En `CMG_JQ_LOCK_NPM`: las líneas `def k:`/`def copia:` pasan a las cuatro de abajo, y `def raiz:`/`def sin:` a las
   siguientes (el resto del programa no cambia):
```
def k: "node_modules/" + $p;
def copia_de($q): . == ("node_modules/" + $q) or endswith("/node_modules/" + $q);
def copia: copia_de($p);
def de_ns: . as $key | any($ns[]; . as $q | $key | copia_de($q));
```
```
def sin_ns: with_entries(select(.key | IN($ns[]) | not));
def raiz: reduce ("dependencies", "devDependencies") as $s (.; if (.[$s] | type) == "object" then .[$s] |= sin_ns else . end);
def sin: (if (.packages | type) == "object" then
            .packages |= (with_entries(select(.key | de_ns | not))
                          | if (.[""] | type) == "object" then .[""] |= raiz else . end)
          else . end)
       | (if (.dependencies | type) == "object" then .dependencies |= sin_ns else . end);
```
4. `cmg_json_acotado` completo (agrega `ns` y `--argjson ns`):
```bash
# cmg_json_acotado <ruta> <base.json> <head.json> <paquete> <antes> <despues> [<nombres-json>] → rc 0 si el cambio
# se limita a los paquetes de <nombres-json> (por defecto solo <paquete>) y el de <paquete> es el de antes → despues;
# rc 1 e imprime "<ruta>: <motivo>". Con un PR de dependabot agrupado se llama una vez por paquete del grupo.
cmg_json_acotado() {
  local ruta="$1" b="$2" h="$3" p="$4" antes="$5" despues="$6" ns="${7:-}" prog s='[]' motivo
  [[ -n "$ns" ]] || ns="$(jq -cn --arg p "$p" '[$p]')" || { echo "$ruta: jq falló"; return 1; }
  case "${ruta##*/}" in
    composer.json) prog="$CMG_JQ_MANIFIESTO"; s='["require","require-dev"]' ;;
    package.json) prog="$CMG_JQ_MANIFIESTO"; s='["dependencies","devDependencies"]' ;;
    composer.lock) prog="$CMG_JQ_LOCK_COMPOSER" ;;
    package-lock.json) prog="$CMG_JQ_LOCK_NPM" ;;
    *) echo "$ruta: archivo no comparable"; return 1 ;;
  esac
  motivo="$(jq -n -r --slurpfile b "$b" --slurpfile h "$h" --arg p "$p" --arg antes "$antes" \
              --arg despues "$despues" --argjson s "$s" --argjson ns "$ns" "$prog" 2>/dev/null)" \
    || { echo "$ruta: no es JSON válido"; return 1; }
  [[ "$motivo" == OK ]] && return 0
  printf '%s: %s\n' "$ruta" "$motivo"; return 1
}
```
5. Inmediatamente después de `cmg_json_acotado`:
```bash
# Programas jq que listan qué paquetes cambia un lockfile entre base y head (PRs de dependabot: el título y el cuerpo
# no nombran los transitivos que arrastra un grupo). Imprimen "R1 <motivo>" (rechazo), "R3 <motivo>" (revisión
# humana) o una línea "C<TAB>paquete<TAB>antes<TAB>despues" por paquete cambiado. Un paquete que aparece o
# desaparece es revisión humana: no hay versión anterior con la que clasificar el salto.
# shellcheck disable=SC2016  # programas jq
CMG_JQ_CAMBIOS_COMPOSER='
def pk: [(.packages // [])[], (."packages-dev" // [])[]];
def idx: map({key: .name, value: .}) | from_entries;
def lista: .[0:5] | join(", ");
if ($b | length) != 1 or ($h | length) != 1 or ($b[0] | type) != "object" or ($h[0] | type) != "object" then "R1 no es un objeto JSON"
else ($b[0] | pk) as $pb | ($h[0] | pk) as $ph
  | if any(($pb + $ph)[]; type != "object" or (.name | type) != "string") then "R1 hay paquetes sin nombre"
    elif ($pb | map(.name) | unique | length) != ($pb | length) or ($ph | map(.name) | unique | length) != ($ph | length) then
      "R1 un paquete figura dos veces en el lock"
    else ($pb | idx) as $B | ($ph | idx) as $H
      | (($H | keys) - ($B | keys)) as $n | (($B | keys) - ($H | keys)) as $q
      | if ($n + $q | length) > 0 then "R3 el lock agrega o quita paquetes: \(($n | map("+" + .)) + ($q | map("-" + .)) | lista)"
        else [ $H | keys[] | select($B[.] != $H[.]) | "C\t\(.)\t\($B[.].version // "")\t\($H[.].version // "")" ]
          | if length == 0 then "R1 el lock no cambia ningún paquete" else .[] end
        end
    end
end'
# shellcheck disable=SC2016
CMG_JQ_CAMBIOS_NPM='
def nombre: sub("^(.*/)?node_modules/"; "");
def copias: with_entries(select(.key | contains("node_modules/")));
def lista: .[0:5] | join(", ");
if ($b | length) != 1 or ($h | length) != 1 or ($b[0] | type) != "object" or ($h[0] | type) != "object" then "R1 no es un objeto JSON"
elif ($b[0].packages | type) != "object" or ($h[0].packages | type) != "object" then "R3 lockfile sin packages (v1): revisarlo a mano"
else ($b[0].packages | copias) as $B | ($h[0].packages | copias) as $H
  | (($H | keys) - ($B | keys)) as $n | (($B | keys) - ($H | keys)) as $q
  | if ($n + $q | length) > 0 then "R3 el lock agrega o quita copias: \(($n | map("+" + .)) + ($q | map("-" + .)) | lista)"
    elif any(($B + $H)[]; type != "object") then "R1 hay copias que no son objetos"
    else [ $H | keys[] | select($B[.] != $H[.]) | {n: nombre, a: ($B[.].version // ""), z: ($H[.].version // "")} ]
      | group_by(.n) | map(unique)
      | if length == 0 then "R1 el lock no cambia ningún paquete"
        elif any(.[]; length > 1) then "R3 \(map(select(length > 1))[0][0].n) cambia en varias copias con saltos distintos"
        else .[] | .[0] | "C\t\(.n)\t\(.a)\t\(.z)" end
    end
end'
# cmg_cambios_lock <ruta> <base.json> <head.json> → rc 0 e imprime "paquete<TAB>antes<TAB>despues" por cada paquete
# que cambia el lockfile, todos de nivel parche · rc 3 e imprime el motivo si alguno no es parche (menor, mayor, 0.x),
# aparece o desaparece (revisión humana) · rc 1 e imprime el motivo si el lock no es comparable o no cambia nada.
cmg_cambios_lock() {
  local ruta="$1" b="$2" h="$3" prog salida tipo cp ca cz clase n=0 malos=() lineas=()
  local ok='^@?[A-Za-z0-9][A-Za-z0-9._~-]*(/[A-Za-z0-9][A-Za-z0-9._~-]*)?$'
  case "${ruta##*/}" in
    composer.lock) prog="$CMG_JQ_CAMBIOS_COMPOSER" ;;
    package-lock.json) prog="$CMG_JQ_CAMBIOS_NPM" ;;
    *) echo "$ruta: no es un lockfile"; return 1 ;;
  esac
  salida="$(jq -n -r --slurpfile b "$b" --slurpfile h "$h" "$prog" 2>/dev/null)" || { echo "$ruta: no es JSON válido"; return 1; }
  case "$salida" in
    "R1 "*) printf '%s: %s\n' "$ruta" "${salida#R1 }"; return 1 ;;
    "R3 "*) printf '%s: %s\n' "$ruta" "${salida#R3 }"; return 3 ;;
  esac
  while IFS=$'\t' read -r tipo cp ca cz; do
    [[ "$tipo" == C && "$cp" =~ $ok ]] || { echo "$ruta: nombre de paquete inválido en el lock"; return 1; }
    n=$((n + 1))
    clase="$(cmg_clasificar_salto "$ca" "$cz")"
    [[ "$clase" == patch ]] || malos+=("$cp $ca -> $cz ($clase)")
    lineas+=("$cp"$'\t'"$ca"$'\t'"$cz")
  done <<<"$salida"
  if (( ${#malos[@]} > 0 )); then
    local resto=""
    (( ${#malos[@]} <= 3 )) || resto=" y $(( ${#malos[@]} - 3 )) más"
    printf '%s: %s de %s paquetes no son parche: %s%s\n' "$ruta" "${#malos[@]}" "$n" \
      "$(printf '%s\n' "${malos[@]:0:3}" | paste -sd ',' - | sed 's/,/, /g')" "$resto"
    return 3
  fi
  printf '%s\n' "${lineas[@]}"
}
```
6. `cmg-ayudante.bash`, antes de `# fx_packagist <paquete>`:
```bash
# fx_lock_multi <paquete=version=ref40>...: composer.lock con esos paquetes (misma forma que fx_lock) y psr/log fijo
# (automerge-parches: PRs de dependabot agrupados)
fx_lock_multi() {
  printf '%s\n' "$@" | jq -R -s '[split("\n")[] | select(length > 0) | split("=") | {p: .[0], v: .[1], ref: .[2]}]
    | {"content-hash": "0123456789abcdef0123456789abcdef",
       packages: (map({name: .p, version: .v, source: {type: "git", url: ("https://github.com/" + .p + ".git"), reference: .ref},
                       dist: {type: "zip", url: ("https://api.github.com/repos/" + .p + "/zipball/" + .ref), reference: .ref, shasum: ""},
                       require: {php: ">=8.2"}, type: "library", autoload: {"psr-4": {"Demo\\": ""}},
                       "notification-url": "https://packagist.org/downloads/", license: ["MIT"], time: "2026-11-20T10:00:00+00:00"})
                  + [{name: "psr/log", version: "3.0.2", source: {type: "git", url: "https://github.com/php-fig/log.git", reference: "f16e1d5"}}]),
       "packages-dev": []}'
}
```

Verificación:
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 2 --rojo 'bats ci-xeon/tests/test-cve-merge-gate-cambios-lock.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 2 'bats ci-xeon/tests/ && shellcheck -x ci-xeon/cve-merge-gate'
```
Salida esperada: el rojo sale 0 (7 de 7 fallan); la segunda, `1..182` y 182 ok, rc 0.
Criterios: el caso real del 28-nov (parche + mayor de permisos + 0.x) sale rc 3 nombrando los saltos no parche; un PR de
cve-autofix (6 argumentos) sigue rechazando cualquier otro paquete del lock.
Commit: `feat(ci-xeon): cve-merge-gate sabe qué paquetes cambia un lock y valida diffs de varios paquetes`.

## Tarea 3: elegibilidad de un PR de dependabot

Archivos: `ci-xeon/cve-merge-gate` (`cmg_commits_del_bot` pasa a envolver la nueva `cmg_commits_de`; constantes
`CMG_DEPENDABOT_*`; `cmg_contenido_acotado`/`_en` con modo sin paquete; nuevas `cmg_cambio_acotado`, `cmg_rutas_pr`,
`cmg_pr_elegible_dependabot`; `cmg_pr_elegible` enruta), `ci-xeon/tests/cmg-ayudante.bash` (helpers de dependabot),
test nuevo `ci-xeon/tests/test-cve-merge-gate-dependabot-pr.bats`.

Contrato:
- `cmg_pr_elegible`: si el autor del PR es `dependabot[bot]` y `${CMG_DEPENDABOT:-1}` es 1, delega en
  `cmg_pr_elegible_dependabot` (con el JSON del PR ya leído). Si no, el camino de cve-autofix no cambia (un PR de
  dependabot con el interruptor apagado sale «autor no autorizado»).
- `cmg_pr_elegible_dependabot`: abierto, no draft, base `develop`, rama `^dependabot/(composer|npm_and_yarn)/…`, head y
  base en el mismo repo, head sha válido (rc 1 si no); archivos solo manifiestos/lockfiles modificados (rc 1); todos
  los commits con autor `dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>`, committer
  `GitHub <noreply@github.com>` y `verification.verified == true` (rc 1 «commits que no son de dependabot o sin firma
  verificada de GitHub»); luego `cmg_contenido_acotado <d> <r> <sha> "" "" "" <rutas…>`. rc 0 imprime
  `<head_sha> patch dependabot`. Título y cuerpo no deciden nada.
- `cmg_contenido_acotado` con paquete vacío: los cambios de cada lockfile salen de `cmg_cambios_lock` (rc 1/3 se
  propagan) y cada paquete pasa `cmg_cambio_acotado` (diff acotado al conjunto, tag, Packagist/npm, referencia
  fijada); el manifiesto de la misma carpeta y ecosistema se valida con los paquetes de su lock. Los lockfiles se
  procesan antes que los manifiestos y `cmg_manifiestos_con_lock` se comprueba al principio (mismo mensaje de hoy).
  Con paquete (cve-autofix) hace lo mismo que hoy con una sola línea de cambio.
- Las identidades de dependabot son constantes del archivo (ni entorno ni PR las cambian).

Test (archivo completo, `ci-xeon/tests/test-cve-merge-gate-dependabot-pr.bats`):

```bash
#!/usr/bin/env bats
# automerge-parches, tarea 3: un PR de dependabot hacia develop es elegible solo si cada paquete que cambia su lock
# (transitivos de un grupo incluidos) es parche y pasa las mismas comprobaciones que el paquete de un PR de cve-autofix.
bats_require_minimum_version 1.5.0
load cmg-ayudante

PARCHES=("laravel/framework=v13.42.1=v13.42.2" "firebase/php-jwt=v7.2.1=v7.2.2")

setup() {
  cmg_entorno
  fx_busqueda
  fx_busqueda_dependabot "$(item_dependabot demo 50 'chore(deps): bump the menores group with 2 updates')"
  escenario_dependabot demo 50 "${PARCHES[@]}"
}

alertas() { find "$ALERTAS" -maxdepth 1 -name 'alerta.*' 2>/dev/null | wc -l; }

@test "test_cve_merge_gate_dependabot_grupo_de_parches_es_elegible" {
  fn cmg_pr_elegible muni-graneros demo 50
  [ "$status" -eq 0 ] || { echo "$status: $output"; return 1; }
  [ "$output" = "$HEADSHA patch dependabot" ] || { echo "$output"; return 1; }
  # cada paquete del grupo se contrastó con su tag y con Packagist
  grep -q 'git/ref/tags/v13.42.2' "$STUB_LOG"; grep -q 'git/ref/tags/v7.2.2' "$STUB_LOG"
  grep -q 'p2/laravel/framework.json' "$CURL_LOG"; grep -q 'p2/firebase/php-jwt.json' "$CURL_LOG"
}

@test "test_cve_merge_gate_dependabot_rechaza_commits_ajenos_o_sin_firma" {
  for f in '.commit.verification.verified = false' 'del(.commit.verification)' '.commit.committer.name = "Cesar"' \
           '.commit.author.email = "dependabot[bot]@example.invalid"' '.commit.author.name = "buguenocesar92"'; do
    commit_dependabot "$f" | jq -s -c . > "$GH_FIXTURES/commits-demo-50.json"
    fn cmg_pr_elegible muni-graneros demo 50
    [ "$status" -eq 1 ] || { echo "$f -> $status: $output"; return 1; }
    [[ "$output" == *"commits que no son de dependabot o sin firma verificada de GitHub"* ]] || { echo "$f: $output"; return 1; }
  done
  # un segundo commit (p. ej. «update branch» de una persona) también descalifica
  { commit_dependabot; commit_dependabot '.commit.author.name = "Cesar" | .commit.author.email = "c@example.invalid"'; } \
    | jq -s -c . > "$GH_FIXTURES/commits-demo-50.json"
  edita pr-demo-50.json '.commits = 2'
  fn cmg_pr_elegible muni-graneros demo 50
  [ "$status" -eq 1 ] || { echo "$status: $output"; return 1; }
}

@test "test_cve_merge_gate_dependabot_rechaza_rama_base_fork_o_archivos_ajenos" {
  for f in '.head.ref = "dependabot/github_actions/develop/acciones-1"' '.head.ref = "bugfix/cve-auto-x"' \
           '.base.ref = "main"' '.head.repo.full_name = "otro/demo"' '.draft = true' '.state = "closed"'; do
    fx_dependabot_pr demo 50 "${PARCHES[@]}"; edita pr-demo-50.json "$f"
    fn cmg_pr_elegible muni-graneros demo 50
    [ "$status" -eq 1 ] || { echo "$f -> $status: $output"; return 1; }
  done
  fx_dependabot_pr demo 50 "${PARCHES[@]}"
  printf '[{"filename":"composer.lock","status":"modified"},{"filename":".github/workflows/ci.yml","status":"modified"}]\n' \
    > "$GH_FIXTURES/files-demo-50.json"
  fn cmg_pr_elegible muni-graneros demo 50
  [ "$status" -eq 1 ]; [[ "$output" == *"toca archivos fuera de composer/npm"* ]] || { echo "$output"; return 1; }
}

@test "test_cve_merge_gate_dependabot_cada_paquete_pasa_tag_packagist_y_manifiesto" {
  # Packagist publica otra referencia para uno de los paquetes del grupo → revisión humana
  edita packagist-firebase_php-jwt.json '.packages["firebase/php-jwt"][0].dist.shasum = "deadbeef"'
  fn cmg_pr_elegible muni-graneros demo 50
  [ "$status" -eq 3 ] || { echo "$status: $output"; return 1; }
  [[ "$output" == *"firebase/php-jwt v7.2.2 no coincide con Packagist"* ]] || { echo "$output"; return 1; }
  # el tag de un paquete apunta a otro commit → rechazo
  escenario_dependabot demo 50 "${PARCHES[@]}"
  edita tag-laravel_framework-v13.42.2.json ".object.sha = \"$REF_M\""
  fn cmg_pr_elegible muni-graneros demo 50
  [ "$status" -eq 1 ] || { echo "$status: $output"; return 1; }
  [[ "$output" == *"no es el commit del tag v13.42.2"* ]] || { echo "$output"; return 1; }
  # el manifiesto cambia algo más que las restricciones del grupo → rechazo
  escenario_dependabot demo 50 "${PARCHES[@]}"
  edita json-head-demo-50.json '.require.php = "^8.5"'
  fn cmg_pr_elegible muni-graneros demo 50
  [ "$status" -eq 1 ]; [[ "$output" == *"composer.json: el manifiesto cambia algo más"* ]] || { echo "$output"; return 1; }
  # el lock trae un paquete nuevo → revisión humana
  escenario_dependabot demo 50 "${PARCHES[@]}"
  edita lock-head-demo-50.json '.packages += [{name:"evil/nuevo",version:"1.0.0"}]'
  fn cmg_pr_elegible muni-graneros demo 50
  [ "$status" -eq 3 ]; [[ "$output" == *"agrega o quita paquetes: +evil/nuevo"* ]] || { echo "$output"; return 1; }
}

@test "test_cve_merge_gate_dependabot_menor_o_mayor_arrastrado_es_revision_humana" {
  # el caso del 28-nov: el grupo «menores» trae un parche y arrastra un mayor de permisos y un 0.x
  : > "$GH_FIXTURES/rutas.tsv"
  escenario_dependabot demo 51 "firebase/php-jwt=v7.2.1=v7.2.2" "spatie/laravel-permission=7.4.2=8.5.1" \
    "muni-graneros/laravel-muni-ui=v0.19.0=v0.22.1"
  fn cmg_pr_elegible muni-graneros demo 51
  [ "$status" -eq 3 ] || { echo "$status: $output"; return 1; }
  [[ "$output" == *"composer.lock: 2 de 3 paquetes no son parche:"*"spatie/laravel-permission 7.4.2 -> 8.5.1 (major)"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"muni-graneros/laravel-muni-ui v0.19.0 -> v0.22.1 (major)"* ]] || { echo "$output"; return 1; }
  ! grep -q 'p2/' "$CURL_LOG"      # sin consultas a Packagist: se decide antes
}
```

Implementación de referencia:

1. `cmg_commits_del_bot` y lo que sigue, reemplazando la función actual:
```bash
# cmg_commits_del_bot <dueño> <repo> <pr> <n_commits_del_pr> → rc 0 todos los commits tienen autor y committer
# (nombre y correo) iguales a la identidad del bot; rc 1 imprime el motivo; rc 2 no verificable (error, vacío,
# forma rara o identidad sin configurar). La lista se cruza con .commits del PR para detectar truncado.
cmg_commits_del_bot() {
  [[ -n "${CMG_BOT_NOMBRE:-}" && -n "${CMG_BOT_EMAIL:-}" ]] \
    || { cmg_log "identidad del bot sin configurar (CMG_BOT_NOMBRE/CMG_BOT_EMAIL)"; return 2; }
  cmg_commits_de "$1" "$2" "$3" "$4" "$CMG_BOT_NOMBRE" "$CMG_BOT_EMAIL" "$CMG_BOT_NOMBRE" "$CMG_BOT_EMAIL" 0 \
    "commits con autor o committer distinto de la identidad del bot"
}

# Identidad de los commits de dependabot (medida en los repos municipales: autor la cuenta del bot, committer GitHub,
# firma verificada por GitHub). Constantes de este archivo: ni el entorno ni el PR las cambian.
CMG_DEPENDABOT_LOGIN='dependabot[bot]'
CMG_DEPENDABOT_AUTOR='dependabot[bot]'
CMG_DEPENDABOT_CORREO='49699333+dependabot[bot]@users.noreply.github.com'
CMG_DEPENDABOT_COMMITTER='GitHub'
CMG_DEPENDABOT_COMMITTER_CORREO='noreply@github.com'

# cmg_commits_de <dueño> <repo> <pr> <n_commits_del_pr> <autor> <correo> <committer> <correo> <firmados 0|1> <motivo>
# → rc 0 todos los commits tienen ese autor y ese committer (y, con firmados=1, firma verificada por GitHub);
# rc 1 imprime <motivo> o el del truncado; rc 2 no verificable (error, vacío o forma rara). La lista se cruza con
# .commits del PR para detectar truncado.
cmg_commits_de() {
  local d="$1" r="$2" pr="$3" esperado="$4" an="$5" ae="$6" cn="$7" ce="$8" firma="$9" motivo="${10}" v
  [[ "$esperado" =~ ^[1-9][0-9]*$ ]] || { cmg_log "pr $d/$r#$pr: .commits inválido"; return 2; }
  [[ "$firma" == 0 || "$firma" == 1 ]] || { cmg_log "cmg_commits_de: firmados inválido"; return 2; }
  (( esperado < 250 )) || { echo "PR con $esperado commits (la API lista a lo más 250)"; return 1; }
  cmg_api "commits $d/$r#$pr" --paginate "repos/$d/$r/pulls/$pr/commits?per_page=100" || return 2
  v="$(jq -s -r --arg an "$an" --arg ae "$ae" --arg cn "$cn" --arg ce "$ce" --argjson f "$firma" \
         --argjson esp "$esperado" --arg m "$motivo" '
    if all(.[]; type == "array") then (add // []) else error("forma") end
    | if length == 0 then error("vacía")
      elif any(.[]; (.commit | type) != "object") then error("forma")
      elif length != $esp then "la lista de commits (\(length)) no coincide con el PR (\($esp))"
      elif all(.[]; .commit.author.name == $an and .commit.author.email == $ae
                    and .commit.committer.name == $cn and .commit.committer.email == $ce
                    and ($f == 0 or .commit.verification.verified == true)) then "OK"
      else $m end' <<<"$CMG_JSON" 2>/dev/null)" \
    || { cmg_log "commits $d/$r#$pr: lista vacía o forma inesperada"; return 2; }
  [[ "$v" == OK ]] && return 0
  printf '%s\n' "$v"; return 1
}
```
(El comentario de cabecera actual de `cmg_commits_del_bot` se conserva encima.)
2. `cmg_contenido_acotado`, `cmg_contenido_acotado_en` (reemplazan las actuales, con su comentario) y las dos nuevas
   a continuación:
```bash
# cmg_contenido_acotado <dueño> <repo> <head_sha> <paquete> <antes> <despues> <ruta>… → rc 0 / 1 motivo / 2 no verificable
# (imprime "registro público: …" si fue Packagist o npm) / 3 motivo: el lock no coincide con su registro público o
# (modo dependabot) algún paquete no es de nivel parche.
# Con <paquete> vacío (PR de dependabot) los paquetes y sus versiones salen de cada lockfile (cmg_cambios_lock) y cada
# uno pasa las mismas comprobaciones que el paquete del título de un PR de cve-autofix.
# Compara cada archivo entre la merge base (develop...head) y el head. Los locks pesan cientos de KB: van a archivos
# temporales, porque --argjson choca con el límite de 128 KB por argumento.
cmg_contenido_acotado() {
  local tmp rc
  tmp="$(mktemp -d "${TMPDIR:-/tmp}/cmg-diff.XXXXXX")" || { cmg_log "mktemp -d falló"; return 2; }
  cmg_contenido_acotado_en "$tmp" "$@"; rc=$?
  rm -rf -- "$tmp"
  return "$rc"
}
cmg_contenido_acotado_en() {
  local tmp="$1" d="$2" r="$3" sha="$4" p="$5" antes="$6" despues="$7" base ruta i=0 rc clave lista ns cp ca cz motivo
  local re='^([A-Za-z0-9._-]+/)*(composer\.json|composer\.lock|package\.json|package-lock\.json)$'
  local -a orden=()
  local -A cambios=()      # "<carpeta>|<composer|npm>" → líneas "paquete<TAB>antes<TAB>despues" de su lockfile
  shift 7
  cmg_api "compare $d/$r" "repos/$d/$r/compare/develop...$sha" || return 2
  base="$(jq -r '.merge_base_commit.sha // ""' <<<"$CMG_JSON" 2>/dev/null)"
  [[ "$base" =~ ^[0-9a-f]{40}$ ]] || { cmg_log "compare $d/$r: merge base inválida"; return 2; }
  for ruta in "$@"; do
    [[ "$ruta" =~ $re && "$ruta" != *..* ]] || { echo "ruta no permitida: $ruta"; return 1; }
  done
  (( $# > 0 )) || { echo "sin archivos que comparar"; return 1; }
  cmg_manifiestos_con_lock "$@" || return 1
  # los lockfiles primero: el manifiesto de la misma carpeta se valida con los paquetes que cambia su lock
  for ruta in "$@"; do case "${ruta##*/}" in composer.lock|package-lock.json) orden+=("$ruta") ;; esac; done
  for ruta in "$@"; do case "${ruta##*/}" in composer.lock|package-lock.json) ;; *) orden+=("$ruta") ;; esac; done
  for ruta in "${orden[@]}"; do
    i=$((i + 1))
    case "${ruta##*/}" in composer.*) clave="${ruta%/*}|composer" ;; *) clave="${ruta%/*}|npm" ;; esac
    [[ "$ruta" == */* ]] || clave=".|${clave#*|}"
    cmg_api "contenido $d/$r:$ruta@base" -H 'Accept: application/vnd.github.raw' "repos/$d/$r/contents/$ruta?ref=$base" || return 2
    printf '%s\n' "$CMG_JSON" > "$tmp/base-$i" || return 2
    cmg_api "contenido $d/$r:$ruta@head" -H 'Accept: application/vnd.github.raw' "repos/$d/$r/contents/$ruta?ref=$sha" || return 2
    printf '%s\n' "$CMG_JSON" > "$tmp/head-$i" || return 2
    case "${ruta##*/}" in
      composer.lock|package-lock.json)
        if [[ -n "$p" ]]; then
          lista="$p"$'\t'"$antes"$'\t'"$despues"
        else
          lista="$(cmg_cambios_lock "$ruta" "$tmp/base-$i" "$tmp/head-$i")"; rc=$?
          case "$rc" in 0) ;; 1|3) printf '%s\n' "$lista"; return "$rc" ;; *) return 2 ;; esac
        fi
        cambios[$clave]="$lista" ;;
      *) lista="${cambios[$clave]:-}"
         [[ -n "$lista" ]] || { echo "$ruta: sin lockfile validado en su carpeta"; return 1; } ;;
    esac
    ns="$(cut -f1 <<<"$lista" | jq -R -s -c 'split("\n") | map(select(length > 0))')" || return 2
    while IFS=$'\t' read -r cp ca cz; do
      motivo="$(cmg_cambio_acotado "$tmp" "$i" "$ruta" "$d" "$r" "$cp" "$ca" "$cz" "$ns")"; rc=$?
      (( rc == 0 )) || { printf '%s\n' "$motivo"; return "$rc"; }
    done <<<"$lista"
  done
  return 0
}

# cmg_cambio_acotado <tmp> <i> <ruta> <dueño> <repo> <paquete> <antes> <despues> <nombres-json> → comprobaciones de un
# paquete en un archivo ya bajado ($tmp/base-<i>, $tmp/head-<i>): el diff se limita a <nombres-json>, y en un lockfile
# el origen es el tag publicado (composer), la entrada es la del registro público y la referencia es la primera vista.
# rc 0 · 1 motivo · 2 no verificable ("registro público: …" o "registro local: …") · 3 motivo (revisión humana).
cmg_cambio_acotado() {
  local tmp="$1" i="$2" ruta="$3" d="$4" r="$5" p="$6" antes="$7" despues="$8" ns="$9" motivo rc eco ref
  cmg_json_acotado "$ruta" "$tmp/base-$i" "$tmp/head-$i" "$p" "$antes" "$despues" "$ns" || return 1
  if [[ "${ruta##*/}" == composer.lock ]]; then
    motivo="$(cmg_ref_es_tag "$tmp/head-$i" "$p" "$despues")"; rc=$?
    case "$rc" in 0) ;; 1) printf '%s: %s\n' "$ruta" "$motivo"; return 1 ;; *) return 2 ;; esac
  fi
  # el lock ya está acotado al paquete: ahora su entrada tiene que ser la que publica el registro público
  rc=0
  case "${ruta##*/}" in
    composer.lock) motivo="$(cmg_packagist_coincide "$tmp/head-$i" "$p" "$despues" "$tmp/registro-$i")"; rc=$? ;;
    package-lock.json) motivo="$(cmg_npm_coincide "$tmp/head-$i" "$p" "$despues" "$tmp/registro-$i")"; rc=$? ;;
  esac
  # todas las fuentes coinciden: además, la referencia tiene que ser la primera vista de esa versión (tag movido)
  if (( rc == 0 )); then
    eco=""
    case "${ruta##*/}" in
      composer.lock) eco=composer
        ref="$(jq -r --arg p "$p" '[(.packages // [])[], (."packages-dev" // [])[]] | map(select(.name == $p))
                 | .[0].source.reference // ""' "$tmp/head-$i" 2>/dev/null)" ;;
      package-lock.json) eco=npm; ref="$(jq -r '.dist.integrity // ""' "$tmp/registro-$i" 2>/dev/null)" ;;
    esac
    if [[ -n "$eco" ]]; then motivo="$(cmg_referencia_fijada "$eco" "$p" "$despues" "$ref" "$d/$r")"; rc=$?; fi
  fi
  case "$rc" in
    0) return 0 ;;
    3) printf '%s: %s\n' "$ruta" "$motivo"; return 3 ;;
    *) printf '%s\n' "${motivo:-registro público: no verificable}"; return 2 ;;   # o "registro local: …"
  esac
}

# cmg_rutas_pr <dueño> <repo> <pr> → rc 0 e imprime las rutas del PR (una por línea) si todas son manifiestos o
# lockfiles composer/npm modificados · rc 1 e imprime el motivo · rc 2 no verificable.
cmg_rutas_pr() {
  local d="$1" r="$2" pr="$3" archivos estados
  cmg_api "files $d/$r#$pr" --paginate "repos/$d/$r/pulls/$pr/files?per_page=100" || return 2
  archivos="$(jq -s -r 'if all(.[]; type=="array") then (add // []) else error("forma") end | .[] | .filename, (.previous_filename // empty)' \
    <<<"$CMG_JSON" 2>/dev/null)" || { cmg_log "files $d/$r#$pr: forma inesperada"; return 2; }
  cmg_archivos_permitidos <<<"$archivos" || { echo "toca archivos fuera de composer/npm"; return 1; }
  estados="$(jq -s -r '(add // []) | map(select(.status != "modified")) | length' <<<"$CMG_JSON" 2>/dev/null)" || return 2
  [[ "$estados" == 0 ]] || { echo "archivo añadido, borrado o renombrado (solo se admiten modificaciones)"; return 1; }
  jq -s -r '(add // []) | .[].filename' <<<"$CMG_JSON" 2>/dev/null || return 2
}
```
3. `cmg_pr_elegible` completo (enruta a dependabot y usa `cmg_rutas_pr`; incluye la línea de la Tarea 1) y, a
   continuación, la nueva `cmg_pr_elegible_dependabot`:
```bash
# cmg_pr_elegible <dueño> <repo> <pr> → rc 0 "<head_sha> patch[ dependabot]"; rc 1 motivo (incluye commits que no son
# de la identidad del bot y diffs que tocan algo más que el paquete del título); rc 3 aviso (minor, major, no parseable
# o lock que no coincide con su registro público); rc 2 no verificable (imprime "registro público: …" si el que
# no respondió fue Packagist o npm).
cmg_pr_elegible() {
  local d="$1" r="$2" pr="$3" autores veredicto titulo cuerpo sha vers clase ncommits rc
  local paquete rutas_txt antes despues
  local -a rutas
  local -a aut
  read -r -a aut <<<"${CMG_AUTORES:-${CMG_CUENTA:-$d}}"
  autores="$(printf '%s\n' "${aut[@]}" | jq -R -s -c 'split("\n")|map(select(length>0))')" || return 2
  cmg_api "pr $d/$r#$pr" "repos/$d/$r/pulls/$pr" || return 2
  if [[ "${CMG_DEPENDABOT:-1}" == 1 && "$(jq -r '.user.login? // ""' <<<"$CMG_JSON" 2>/dev/null)" == "$CMG_DEPENDABOT_LOGIN" ]]; then
    cmg_pr_elegible_dependabot "$d" "$r" "$pr"; return $?
  fi
  veredicto="$(jq -r --arg dr "$d/$r" --argjson autores "$autores" '
    if type!="object" then error("forma") else . end
    | [ (if .state!="open" then "estado \(.state)" else empty end),
        (if .draft!=false then "draft" else empty end),
        (if .base.ref!="develop" then "base \(.base.ref)" else empty end),
        (if ((.head.ref // "")|test("^bugfix/cve-auto-[a-z0-9._-]+$")|not) then "rama no cve-auto" else empty end),
        (if .head.repo.full_name!=$dr or .base.repo.full_name!=$dr then "head o base fuera de \($dr) (fork)" else empty end),
        (if (.user.login as $u | any($autores[]; . == $u)|not) then "autor no autorizado" else empty end),
        (if (any(.labels[]?; .name=="security")|not) then "sin etiqueta security" else empty end),
        (if ((.title // "")|startswith("security(deps): ")|not) then "título ajeno" else empty end),
        (if ((.head.sha // "")|test("^[0-9a-f]{40}$")|not) then "head sha inválido" else empty end)
      ] | if length>0 then "NO " + join("; ") else "OK" end' <<<"$CMG_JSON" 2>/dev/null)" \
    || { cmg_log "pr $d/$r#$pr: forma inesperada"; return 2; }
  if [[ "$veredicto" != OK ]]; then printf '%s\n' "${veredicto#NO }"; return 1; fi
  titulo="$(jq -r '.title' <<<"$CMG_JSON")" || return 2
  cuerpo="$(jq -r '.body // ""' <<<"$CMG_JSON")" || return 2
  sha="$(jq -r '.head.sha' <<<"$CMG_JSON")" || return 2
  ncommits="$(jq -r '.commits // ""' <<<"$CMG_JSON")" || return 2

  vers="$(cmg_versiones "$titulo" "$cuerpo")" || { echo "versiones no parseables (no parseable)"; return 3; }
  # shellcheck disable=SC2086  # "ANTES DESPUES" se separa a propósito
  clase="$(cmg_clasificar_salto $vers)" || { echo "salto $clase ($vers)"; return 3; }
  # solo los parches se fusionan solos: un minor queda para revisión humana (ítem 9, automerge de parches)
  [[ "$clase" == patch ]] || { echo "salto $clase ($vers): solo los parches se fusionan solos"; return 3; }
  paquete="$(cmg_paquete "$titulo")" || { echo "paquete no parseable (no parseable)"; return 3; }

  rutas_txt="$(cmg_rutas_pr "$d" "$r" "$pr")"; rc=$?
  case "$rc" in 0) ;; 1) printf '%s\n' "$rutas_txt"; return 1 ;; *) return 2 ;; esac
  mapfile -t rutas <<<"$rutas_txt"
  cmg_commits_del_bot "$d" "$r" "$pr" "$ncommits"; rc=$?
  case "$rc" in 0) ;; 1) return 1 ;; *) return 2 ;; esac
  read -r antes despues <<<"$vers"
  cmg_contenido_acotado "$d" "$r" "$sha" "$paquete" "$antes" "$despues" "${rutas[@]}"; rc=$?
  case "$rc" in 0) ;; 1|3) return "$rc" ;; *) return 2 ;; esac
  printf '%s %s\n' "$sha" "$clase"
}

# cmg_pr_elegible_dependabot <dueño> <repo> <pr> (con el JSON del PR ya en CMG_JSON) → rc 0 "<head_sha> patch dependabot"
# si cada paquete que cambia cada lockfile del PR es de nivel parche y pasa las comprobaciones de cmg_cambio_acotado;
# rc 1 motivo · rc 3 motivo (menor, mayor, 0.x, paquete nuevo o registro público que no coincide: revisión humana) ·
# rc 2 no verificable. El título y el cuerpo de dependabot no deciden nada: los paquetes salen del lock.
cmg_pr_elegible_dependabot() {
  local d="$1" r="$2" pr="$3" veredicto sha ncommits rutas_txt rc
  local -a rutas
  veredicto="$(jq -r --arg dr "$d/$r" '
    if type!="object" then error("forma") else . end
    | [ (if .state!="open" then "estado \(.state)" else empty end),
        (if .draft!=false then "draft" else empty end),
        (if .base.ref!="develop" then "base \(.base.ref)" else empty end),
        (if ((.head.ref // "")|test("^dependabot/(composer|npm_and_yarn)/[A-Za-z0-9._/@+-]+$")|not) then "rama no dependabot/composer ni npm_and_yarn" else empty end),
        (if .head.repo.full_name!=$dr or .base.repo.full_name!=$dr then "head o base fuera de \($dr) (fork)" else empty end),
        (if ((.head.sha // "")|test("^[0-9a-f]{40}$")|not) then "head sha inválido" else empty end)
      ] | if length>0 then "NO " + join("; ") else "OK" end' <<<"$CMG_JSON" 2>/dev/null)" \
    || { cmg_log "pr $d/$r#$pr: forma inesperada"; return 2; }
  if [[ "$veredicto" != OK ]]; then printf '%s\n' "${veredicto#NO }"; return 1; fi
  sha="$(jq -r '.head.sha' <<<"$CMG_JSON")" || return 2
  ncommits="$(jq -r '.commits // ""' <<<"$CMG_JSON")" || return 2
  rutas_txt="$(cmg_rutas_pr "$d" "$r" "$pr")"; rc=$?
  case "$rc" in 0) ;; 1) printf '%s\n' "$rutas_txt"; return 1 ;; *) return 2 ;; esac
  mapfile -t rutas <<<"$rutas_txt"
  cmg_commits_de "$d" "$r" "$pr" "$ncommits" "$CMG_DEPENDABOT_AUTOR" "$CMG_DEPENDABOT_CORREO" \
    "$CMG_DEPENDABOT_COMMITTER" "$CMG_DEPENDABOT_COMMITTER_CORREO" 1 \
    "commits que no son de dependabot o sin firma verificada de GitHub"; rc=$?
  case "$rc" in 0) ;; 1) return 1 ;; *) return 2 ;; esac
  cmg_contenido_acotado "$d" "$r" "$sha" "" "" "" "${rutas[@]}"; rc=$?
  case "$rc" in 0) ;; 1|3) return "$rc" ;; *) return 2 ;; esac
  printf '%s patch dependabot\n' "$sha"
}
```
4. `cmg-ayudante.bash`, antes de `# fx_packagist <paquete>` (después de `fx_lock_multi`):
```bash
# ref_de <paquete> <version>: referencia de 40 hex determinista para un paquete en una versión
ref_de() { printf '%s@%s' "$1" "$2" | sha1sum | cut -c1-40; }
# commit_dependabot [filtro-jq]: un elemento de pulls/N/commits con la identidad real de dependabot y firma verificada
commit_dependabot() {
  jq -cn '{sha:"d1",commit:{author:{name:"dependabot[bot]",email:"49699333+dependabot[bot]@users.noreply.github.com"},
           committer:{name:"GitHub",email:"noreply@github.com"},verification:{verified:true,reason:"valid"},
           message:"chore(deps): bump"}}' | jq -c "${1:-.}"
}
# item_dependabot <repo> <n> <titulo>: item de search/issues de un PR de dependabot (sin etiqueta security)
item_dependabot() {
  jq -cn --arg d "${DUENO_FX:-muni-graneros}" --arg r "$1" --argjson n "$2" --arg t "$3" \
    '{number:$n,title:$t,repository_url:("https://api.github.com/repos/"+$d+"/"+$r),created_at:"2026-11-21T10:00:00Z",
      pull_request:{url:"x"},user:{login:"dependabot[bot]"},labels:[{name:"dependencies"}]}'
}
# fx_busqueda_dependabot <item-json>...: respuesta de la búsqueda author:app/dependabot (antepuesta a la de security)
fx_busqueda_dependabot() {
  local items; items="$(printf '%s\n' "$@" | jq -s -c .)"
  jq -cn --argjson i "$items" '{total_count:($i|length),incomplete_results:false,items:$i}' > "$GH_FIXTURES/busqueda-dep.json"
  ruta_primero 'search/issues.*author:app/dependabot' busqueda-dep.json
}
# fx_dependabot_pr <repo> <n> <paquete=antes=despues>...: PR de dependabot hacia develop que sube esos paquetes en
# composer.lock (y la restricción de cada uno en composer.json), con commits de dependabot, el tag de cada versión
# nueva apuntando a su referencia y Packagist publicándola igual. psr/log no cambia.
fx_dependabot_pr() {
  local r="$1" n="$2" d="${DUENO_FX:-muni-graneros}" x p a z rb rz; shift 2
  local -a lb=() lh=()
  jq -n --arg d "$d" --arg r "$r" --argjson n "$n" --arg h "$HEADSHA" \
    '{number:$n,state:"open",draft:false,commits:1,title:"chore(deps): bump the menores group with updates",body:"",
      user:{login:"dependabot[bot]",type:"Bot"},labels:[{name:"dependencies"}],
      head:{ref:"dependabot/composer/develop/menores-0123abcd",sha:$h,repo:{full_name:($d+"/"+$r)}},
      base:{ref:"develop",repo:{full_name:($d+"/"+$r)}}}' > "$GH_FIXTURES/pr-$r-$n.json"
  printf '[{"filename":"composer.json","status":"modified"},{"filename":"composer.lock","status":"modified"}]\n' \
    > "$GH_FIXTURES/files-$r-$n.json"
  commit_dependabot | jq -s -c . > "$GH_FIXTURES/commits-$r-$n.json"
  printf '{"merge_base_commit":{"sha":"%s"}}\n' "$BASESHA" > "$GH_FIXTURES/compare-$r-$n.json"
  jq -n '{name:"app/demo",require:{php:"^8.4","psr/log":"^3.0"}}' > "$GH_FIXTURES/json-base-$r-$n.json"
  cp "$GH_FIXTURES/json-base-$r-$n.json" "$GH_FIXTURES/json-head-$r-$n.json"
  for x in "$@"; do
    IFS== read -r p a z <<<"$x"; rb="$(ref_de "$p" "$a")"; rz="$(ref_de "$p" "$z")"
    lb+=("$p=$a=$rb"); lh+=("$p=$z=$rz")
    edita "json-base-$r-$n.json" ".require[\"$p\"] = \"^${a#v}\""
    edita "json-head-$r-$n.json" ".require[\"$p\"] = \"^${z#v}\""
    jq -cn --arg z "$z" --arg s "$rz" '{ref:("refs/tags/"+$z),object:{type:"commit",sha:$s}}' > "$GH_FIXTURES/tag-${p//\//_}-$z.json"
    ruta "repos/$p/git/ref/tags/$z( |\$)" "tag-${p//\//_}-$z.json"
    fx_packagist "$p" "$z" "$rz" "$a" "$rb" > "$GH_FIXTURES/packagist-${p//\//_}.json"
    ruta "^https://repo\.packagist\.org/p2/$p\.json\$" "packagist-${p//\//_}.json"
  done
  fx_lock_multi "${lb[@]}" > "$GH_FIXTURES/lock-base-$r-$n.json"
  fx_lock_multi "${lh[@]}" > "$GH_FIXTURES/lock-head-$r-$n.json"
  ruta "repos/$d/$r/pulls/$n/files" "files-$r-$n.json"
  ruta "repos/$d/$r/pulls/$n/commits" "commits-$r-$n.json"
  ruta "repos/$d/$r/compare/develop\.\.\.$HEADSHA" "compare-$r-$n.json"
  ruta "repos/$d/$r/contents/composer\.lock\?ref=$BASESHA" "lock-base-$r-$n.json"
  ruta "repos/$d/$r/contents/composer\.lock\?ref=$HEADSHA" "lock-head-$r-$n.json"
  ruta "repos/$d/$r/contents/composer\.json\?ref=$BASESHA" "json-base-$r-$n.json"
  ruta "repos/$d/$r/contents/composer\.json\?ref=$HEADSHA" "json-head-$r-$n.json"
  ruta "repos/$d/$r/pulls/$n( |\$)" "pr-$r-$n.json"
}
# escenario_dependabot <repo> <n> <paquete=antes=despues>...: fx_dependabot_pr con CI verde, repo libre y merge del head
escenario_dependabot() {
  local r="$1" n="$2" d="${DUENO_FX:-muni-graneros}"
  fx_dependabot_pr "$@"
  fx_checks checks-verde.json success skipped
  fx_runs runs-libre.json completed
  ruta "repos/$d/$r/commits/$HEADSHA/check-runs" checks-verde.json
  ruta "repos/$d/$r/commits/develop/check-runs" checks-verde.json
  ruta "repos/$d/$r/commits/$STUB_MG_SHA/check-runs" checks-verde.json
  ruta "repos/$d/$r/actions/runs" runs-libre.json
  fx_commit_merge commit-merge.json "$HEADSHA"
  ruta "repos/$d/$r/commits/$STUB_MG_SHA( |\$)" commit-merge.json
}
```

Verificación:
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 3 --rojo 'bats ci-xeon/tests/test-cve-merge-gate-dependabot-pr.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 3 'bats ci-xeon/tests/ && shellcheck -x ci-xeon/cve-merge-gate'
```
Salida esperada: el rojo sale 0 (5 de 5 fallan); la segunda, `1..187` y 187 ok, rc 0.
Criterios: el grupo de parches es elegible y cada paquete se contrastó con su tag y con Packagist; el grupo con un mayor
arrastrado sale rc 3 sin consultar Packagist; commits ajenos o sin firma, ramas que no son de composer/npm, base `main`,
forks y archivos fuera de composer/npm se rechazan; los tests de cve-autofix siguen verdes.
Commit: `feat(ci-xeon): cve-merge-gate evalúa PRs de dependabot paquete por paquete desde el lock`.

## Tarea 4: candidatos de dependabot, aviso acotado y unidad lista

Archivos: `ci-xeon/cve-merge-gate` (`cmg_candidatos`, `cmg_configurar`, nueva `cmg_avisar_revision`, una línea de
`cmg_corrida`, encabezado y comentarios), `ci-xeon/instalar-cve-merge-gate.sh` (solo la línea `Description=` del
servicio), test nuevo `ci-xeon/tests/test-cve-merge-gate-dependabot.bats` y un test agregado al final de
`ci-xeon/tests/test-instalar-cve-merge-gate.bats`.

Contrato:
- `cmg_candidatos <d>`: con `CMG_DEPENDABOT=1` hace una segunda búsqueda `q=is:pr is:open base:develop user:<d>
  author:app/dependabot` (con `-X GET`, como la primera) y une ambas listas por `created_at` (orden estable): las de
  security con título `security(deps): ` y las de dependabot con `user.login == dependabot[bot]` y otro título. Error,
  vacío o forma rara de cualquiera → rc 2. Con `CMG_DEPENDABOT=0` no hay segunda búsqueda.
- `cmg_configurar`: `CMG_AVISOS_DIA` (defecto 5, entero) y `CMG_DEPENDABOT` (defecto 1, solo 0 o 1; otro valor → 2).
- `cmg_avisar_revision <marcador> <texto>`: reemplaza a `cmg_avisar_una_vez` solo en el caso rc 3 de `cmg_corrida`.
  Ya avisado → nada. Con `n` avisos hoy (líneas de `$CMG_EST/avisos-revision.<AAAA-MM-DD>`, UTC) `>= CMG_AVISOS_DIA`
  → un único AVISO de resumen por día (marcador `tope-avisos-<fecha>`) y el PR queda sin marcador. Si no, avisa como
  hoy y, solo en `--ejecutar`, cuenta el aviso. `--dry-run` no cuenta ni marca; `--informe` no avisa (no cambia).
- La línea `Description=` del servicio dice «PRs de parche (cve-autofix y dependabot)». El resto del instalador no
  cambia; **no se ejecuta** fuera de los tests (que usan `--no-activar` o un `systemctl` falso).

Test (archivo completo, `ci-xeon/tests/test-cve-merge-gate-dependabot.bats`):

```bash
#!/usr/bin/env bats
# automerge-parches, tarea 4: los PRs de dependabot hacia develop cuyo lock solo sube parches (cada paquete del
# grupo, transitivos incluidos) se fusionan solos por el mismo camino que los de cve-autofix; menores y mayores quedan
# para César con un aviso acotado.
bats_require_minimum_version 1.5.0
load cmg-ayudante

PARCHES=("laravel/framework=v13.42.1=v13.42.2" "firebase/php-jwt=v7.2.1=v7.2.2")

setup() {
  cmg_entorno
  fx_busqueda
  fx_busqueda_dependabot "$(item_dependabot demo 50 'chore(deps): bump the menores group with 2 updates')"
  escenario_dependabot demo 50 "${PARCHES[@]}"
}

alertas() { find "$ALERTAS" -maxdepth 1 -name 'alerta.*' 2>/dev/null | wc -l; }

@test "test_cve_merge_gate_dependabot_parches_se_fusionan_a_develop_por_merge_gated" {
  run "$CMG" --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"SECO: fusionaría muni-graneros/demo#50 (patch dependabot)"* ]] || { echo "$output"; return 1; }
  [ ! -s "$MG_LOG" ]
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"FUSIONADO muni-graneros/demo#50"* ]] || { echo "$output"; return 1; }
  [ "$(wc -l < "$MG_LOG")" -eq 1 ]
  grep -q '^merge-gated muni-graneros/demo 50 develop AUTORIZAR_MAIN= token=si$' "$MG_LOG"
  jq -e '.repo=="muni-graneros/demo" and .pr==50' "$EST/merges.jsonl"
  # la búsqueda de dependabot es del dueño de la entidad y solo hacia develop
  grep -q 'search/issues -f q=is:pr is:open base:develop user:muni-graneros author:app/dependabot' "$STUB_LOG"
  [ "$(alertas)" -eq 0 ]
}

@test "test_cve_merge_gate_dependabot_informe_lo_lista_como_elegible_sin_efectos" {
  run "$CMG" --informe --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"ELEGIBLE muni-graneros/demo#50 (patch dependabot) head=${HEADSHA:0:12}"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"PROXIMA CORRIDA: fusionaría muni-graneros/demo#50"* ]]
  [ ! -e "$EST" ]; [ ! -s "$MG_LOG" ]
}

@test "test_cve_merge_gate_dependabot_menor_o_mayor_arrastrado_queda_para_cesar_con_un_aviso" {
  # el caso del 28-nov: el grupo «menores» trae un parche y arrastra un mayor de permisos y un 0.x
  : > "$GH_FIXTURES/rutas.tsv"; fx_busqueda
  fx_busqueda_dependabot "$(item_dependabot demo 51 'chore(deps): bump the menores group with 3 updates')"
  escenario_dependabot demo 51 "firebase/php-jwt=v7.2.1=v7.2.2" "spatie/laravel-permission=7.4.2=8.5.1" \
    "muni-graneros/laravel-muni-ui=v0.19.0=v0.22.1"
  fn cmg_pr_elegible muni-graneros demo 51
  [ "$status" -eq 3 ] || { echo "$status: $output"; return 1; }
  [[ "$output" == *"composer.lock: 2 de 3 paquetes no son parche:"*"spatie/laravel-permission 7.4.2 -> 8.5.1 (major)"* ]] || { echo "$output"; return 1; }
  ! grep -q 'p2/' "$CURL_LOG"      # sin consultas a Packagist: se decide antes
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"OMITIDO muni-graneros/demo#51: composer.lock: 2 de 3 paquetes no son parche"* ]] || { echo "$output"; return 1; }
  [ ! -s "$MG_LOG" ]; [ "$(alertas)" -eq 1 ]; [ -e "$EST/avisados/demo-51" ]
  grep -q 'AVISO cve-merge-gate \[muni\]: muni-graneros/demo#51 no se fusiona solo' "$ALERTAS"/alerta.*
  # la corrida siguiente no vuelve a avisar ni fusiona
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ]; [ "$(alertas)" -eq 1 ]; [ ! -s "$MG_LOG" ]
  run "$CMG" --informe --entidad muni
  [[ "$output" == *"RECHAZADO muni-graneros/demo#51: ya avisado, requiere revisión humana"* ]] || { echo "$output"; return 1; }
}

@test "test_cve_merge_gate_dependabot_ci_no_verde_estricto_no_fusiona" {
  fx_checks cancelado.json success cancelled
  ruta_primero "repos/muni-graneros/demo/commits/$HEADSHA/check-runs" cancelado.json
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ]; [[ "$output" == *"OMITIDO muni-graneros/demo#50: CI del head indeterminado"* ]] || { echo "$output"; return 1; }
  [ ! -s "$MG_LOG" ]
  sed -i '1d' "$GH_FIXTURES/rutas.tsv"
  fx_status st-pend.json success pending; ruta_primero "commits/$HEADSHA/status" st-pend.json
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ]; [[ "$output" == *"OMITIDO muni-graneros/demo#50: CI del head pendiente"* ]] || { echo "$output"; return 1; }
  [ ! -s "$MG_LOG" ]
}

@test "test_cve_merge_gate_dependabot_respeta_host_ocupado_y_lock_de_despliegue" {
  echo "50.00 40.00 30.00 3/900 1" > "$CMG_LOADAVG_FILE"
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ]; [[ "$output" == *"BLOQUEADO: host ocupado"* ]]; [ ! -s "$MG_LOG" ]
  echo "10.00 9.00 8.00 3/900 1" > "$CMG_LOADAVG_FILE"
  exec {fd}>>"$CI_DEPLOY_LOCK"; flock -n "$fd"
  run "$CMG" --ejecutar --entidad muni
  exec {fd}>&-
  [ "$status" -eq 0 ]; [[ "$output" == *"BLOQUEADO: lock de despliegue tomado"* ]] || { echo "$output"; return 1; }
  [ ! -s "$MG_LOG" ]
}

@test "test_cve_merge_gate_dependabot_desactivado_no_busca_ni_fusiona" {
  CMG_DEPENDABOT=0 run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"SIN CANDIDATOS"* ]] || { echo "$output"; return 1; }
  ! grep -q 'author:app/dependabot' "$STUB_LOG"; [ ! -s "$MG_LOG" ]
  # aunque un PR de dependabot llegue por la búsqueda de security, con el interruptor apagado se trata como ajeno
  CMG_DEPENDABOT=0 run bash -c 'source "$CMG"; cmg_pr_elegible muni-graneros demo 50'
  [ "$status" -eq 1 ]; [[ "$output" == *"autor no autorizado"* ]] || { echo "$output"; return 1; }
  CMG_DEPENDABOT=si run "$CMG" --entidad muni
  [ "$status" -eq 2 ]
}

@test "test_cve_merge_gate_dependabot_personal_busca_solo_en_su_dueno" {
  : > "$GH_FIXTURES/rutas.tsv"; export DUENO_FX=buguenocesar92
  fx_busqueda
  fx_busqueda_dependabot "$(item_dependabot demo 50 'chore(deps): bump x')" "$(DUENO_FX=muni-graneros item_dependabot demo 9 'chore(deps): bump y')"
  escenario_dependabot demo 50 "${PARCHES[@]}"
  CI_ESTADO="$BATS_TEST_TMPDIR/ci-personal" CMG_DUENO=buguenocesar92 run "$CMG" --entidad personal
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"SECO: fusionaría buguenocesar92/demo#50 (patch dependabot)"* ]] || { echo "$output"; return 1; }
  grep -q 'user:buguenocesar92 author:app/dependabot' "$STUB_LOG"
  run ! grep -q 'muni-graneros' "$STUB_LOG"
}

@test "test_cve_merge_gate_avisos_de_revision_humana_tienen_tope_diario" {
  local n items=()
  : > "$GH_FIXTURES/rutas.tsv"; fx_busqueda
  for n in 61 62 63 64; do items+=("$(item_dependabot demo "$n" 'chore(deps): bump')"); done
  fx_busqueda_dependabot "${items[@]}"
  for n in 61 62 63 64; do escenario_dependabot demo "$n" "laravel/octane=v2.24.0=v2.25.0"; done
  CMG_AVISOS_DIA=2 run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(grep -c '^OMITIDO muni-graneros/demo#6[1-4]: composer.lock: 1 de 1 paquetes no son parche' <<<"$output")" -eq 4 ] || { echo "$output"; return 1; }
  [ "$(alertas)" -eq 3 ] || { cat "$ALERTAS"/alerta.*; return 1; }
  grep -l 'tope de 2 avisos de revisión humana alcanzado hoy' "$ALERTAS"/alerta.* | grep -q .
  [ -e "$EST/avisados/demo-61" ]; [ -e "$EST/avisados/demo-62" ]
  [ ! -e "$EST/avisados/demo-63" ]; [ ! -e "$EST/avisados/demo-64" ]
  # el mismo día no sale nada más
  CMG_AVISOS_DIA=2 run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ]; [ "$(alertas)" -eq 3 ]; [ ! -s "$MG_LOG" ]
  # --dry-run no cuenta ni marca
  rm -f "$EST"/avisos-revision.* "$EST"/avisados/*; rm -f "$ALERTAS"/alerta.*
  CMG_AVISOS_DIA=2 run "$CMG" --dry-run --entidad muni
  [ "$status" -eq 0 ]; [ "$(alertas)" -eq 0 ]; [ -z "$(ls "$EST"/avisados)" ]; ! ls "$EST"/avisos-revision.* 2>/dev/null
}
```

Test agregado al final de `ci-xeon/tests/test-instalar-cve-merge-gate.bats` (con una línea en blanco antes):

```bash
@test "test_instalar_la_unidad_describe_solo_parches_de_cve_autofix_y_dependabot" {
  run "$INST" --no-activar
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -qx 'Description=cve-merge-gate (muni): fusiona a develop PRs de parche (cve-autofix y dependabot) en ventana libre' \
    "$U/ci-xeon-cve-merge-gate-muni.service"
  run ! grep -qi 'minor' "$U/ci-xeon-cve-merge-gate-muni.service"
  run ! grep -q 'enable' "$STUB_LOG"
}
```

Implementación de referencia:

1. `cmg_candidatos` completo (reemplaza la actual con su comentario):
```bash
# cmg_candidatos <dueño> → "repo<TAB>pr" del más antiguo al más nuevo; rc 2 no verificable. Dos búsquedas: los PRs
# de cve-autofix (etiqueta security y título security(deps): …) y, con CMG_DEPENDABOT=1 (defecto), los de dependabot
# hacia develop. La búsqueda solo propone: cada candidato se reconfirma por REST en cmg_pr_elegible.
cmg_candidatos() {
  local d="$1" lista repo pr cve dep='{"items":[]}'
  cmg_api "search $d" -X GET search/issues \
    -f "q=is:pr is:open label:security base:develop user:$d" -f per_page=100 || return 2
  cve="$CMG_JSON"
  if [[ "${CMG_DEPENDABOT:-1}" == 1 ]]; then
    cmg_api "search dependabot $d" -X GET search/issues \
      -f "q=is:pr is:open base:develop user:$d author:app/dependabot" -f per_page=100 || return 2
    dep="$CMG_JSON"
  fi
  # las dos respuestas van por stdin (pueden pesar más que el límite de un argumento)
  lista="$(printf '%s\n%s\n' "$cve" "$dep" | jq -s -r --arg d "$d" --arg bot "$CMG_DEPENDABOT_LOGIN" '
    if length == 2 and all(.[]; type == "object" and (.items | type) == "array") then . else error("forma") end
    | def titulo_cve: (.title // "") | startswith("security(deps): ");
      ([.[0].items[] | select(.pull_request != null and titulo_cve)]
       + [.[1].items[] | select(.pull_request != null and ((.user.login? // "") == $bot) and (titulo_cve | not))])
    | sort_by(.created_at)
    | .[]
    | ((.repository_url // "") | capture("/repos/(?<o>[^/]+)/(?<r>[^/]+)$")?) as $m
    | select($m != null and $m.o == $d)
    | "\($m.r)\t\(.number)"' 2>/dev/null)" || { cmg_log "search $d: forma inesperada"; return 2; }
  while IFS=$'\t' read -r repo pr; do
    [[ -n "$repo" ]] || continue
    if [[ "$repo" =~ ^[A-Za-z0-9._-]+$ && "$pr" =~ ^[0-9]+$ ]]; then
      printf '%s\t%s\n' "$repo" "$pr"
    else
      # al journal y no a stderr: el stdout de esta función es la lista y quien llama puede mezclar ambos
      logger -t cve-merge-gate -- "candidato descartado por nombre inválido" 2>/dev/null || true
    fi
  done <<<"$lista"
  return 0
}
```
2. En `cmg_configurar`, tras `CMG_CI_POLL_S="${CMG_CI_POLL_S:-60}"`, el bloque de validación numérica pasa a:
```bash
  CMG_AVISOS_DIA="${CMG_AVISOS_DIA:-5}"
  CMG_DEPENDABOT="${CMG_DEPENDABOT:-1}"
  local v
  for v in "$CMG_TOPE_DIA" "$CMG_OMITIR_S" "$CMG_CI_TIMEOUT_S" "$CMG_CI_POLL_S" "$CMG_AVISOS_DIA"; do
    [[ "$v" =~ ^[0-9]+$ ]] || { cmg_err "configuración numérica inválida: $v"; return 2; }
  done
  [[ "$CMG_DEPENDABOT" == 0 || "$CMG_DEPENDABOT" == 1 ]] || { cmg_err "CMG_DEPENDABOT debe ser 0 o 1"; return 2; }
```
3. Después de `cmg_avisar_una_vez` (antes de `# cmg_marcador_escribir`):
```bash
# cmg_avisar_revision <marcador> <texto>: el AVISO de un PR que queda para revisión humana (menor, mayor, no parseable,
# paquete nuevo o registro público que no coincide). Una vez por PR y a lo más CMG_AVISOS_DIA por día (UTC) y entidad:
# pasado el tope sale un único AVISO de resumen ese día y los PRs no avisados quedan sin marcador para otro día. Solo
# --ejecutar cuenta (como cmg_avisar_una_vez, que solo ahí deja marcadores).
cmg_avisar_revision() {
  local hoy f n
  [[ ! -e "$CMG_EST/avisados/$1" ]] || return 0
  hoy="$(date -u +%F)"; f="$CMG_EST/avisos-revision.$hoy"
  n=0; [[ ! -f "$f" ]] || n="$(wc -l < "$f")"
  [[ "$n" =~ ^[0-9]+$ ]] || n="$CMG_AVISOS_DIA"
  if (( n >= CMG_AVISOS_DIA )); then
    cmg_avisar_una_vez "tope-avisos-$hoy" \
      "tope de $CMG_AVISOS_DIA avisos de revisión humana alcanzado hoy; el resto sale en cve-merge-gate --informe"
    return $?
  fi
  cmg_avisar_una_vez "$1" "$2" || return 1
  [[ "$CMG_MODO" != ejecutar ]] || printf '%s\n' "$1" >> "$f" || cmg_err "no se pudo contar el aviso en $f"
}
```
4. En `cmg_corrida`, caso `3)`: `cmg_avisar_una_vez "$repo-$pr" "$id no se fusiona solo: $salida" || return 1` pasa a
   `cmg_avisar_revision "$repo-$pr" "$id no se fusiona solo: $salida" || return 1`.
5. Encabezado del archivo (líneas 2 y 15 actuales) y comentarios de `cmg_pr_elegible`/`cmg_evaluar`:
```bash
# cve-merge-gate: fusiona a develop los PRs de parche (semver x.y.Z) de cve-autofix y de dependabot cuando el Xeon
# está libre. Menores, mayores y todo salto de 0.x quedan para revisión humana (un AVISO acotado, sin fusionar).
```
```bash
#   "SECO: fusionaría <dueño>/<repo>#<n> (patch[ dependabot])", "FUSIONADO <dueño>/<repo>#<n> merge=<sha12>",
#   "ESPERA: ...", "SIN CANDIDATOS".
# Dependabot (CMG_DEPENDABOT=1, defecto): PRs de dependabot[bot] desde dependabot/composer|npm_and_yarn/… hacia
#   develop, con commits de dependabot firmados por GitHub. Los paquetes salen del lock (no del título): cada uno,
#   transitivos de un grupo incluidos, tiene que ser parche y pasar las mismas comprobaciones que un PR de cve-autofix.
# Avisos de revisión humana: uno por PR y a lo más CMG_AVISOS_DIA (defecto 5) por día y entidad, más un resumen.
# CI verde: todos los check-runs success/skipped y ningún estado de commit fallido, pendiente o raro.
```
   En los comentarios de `cmg_pr_elegible` y `cmg_evaluar`, `rc 0 "<head_sha> <patch|minor>"` pasa a
   `rc 0 "<head_sha> patch[ dependabot]"` y el rc 3 menciona `minor`.
6. `instalar-cve-merge-gate.sh:56`:
```
Description=cve-merge-gate ($e): fusiona a develop PRs de parche (cve-autofix y dependabot) en ventana libre
```

Verificación:
```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 4 --rojo 'bats ci-xeon/tests/test-cve-merge-gate-dependabot.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches 4 'bats ci-xeon/tests/ && shellcheck -x ci-xeon/cve-merge-gate ci-xeon/instalar-cve-merge-gate.sh'
```
Salida esperada: el rojo sale 0 (8 de 8 fallan); la segunda, `1..196` y 196 ok, rc 0.
Criterios: un PR de dependabot de solo parches sale `SECO: fusionaría … (patch dependabot)` en `--dry-run`, `ELEGIBLE`
en `--informe` sin crear estado, y `FUSIONADO` por `merge-gated … develop` en `--ejecutar`; host ocupado y lock de
despliegue lo bloquean igual que a cve-autofix; la entidad personal solo busca en su dueño; con 4 PRs no parche y
`CMG_AVISOS_DIA=2` salen 3 avisos (2 + resumen) y ninguno más ese día.
Commit: `feat(ci-xeon): cve-merge-gate fusiona solo los parches de dependabot y acota los avisos de revisión humana`.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh automerge-parches final 'bats ci-xeon/tests/ && shellcheck -x ci-xeon/cve-merge-gate ci-xeon/deploy-lock.sh ci-xeon/instalar-cve-merge-gate.sh ci-xeon/tests/stubs-cmg/gh ci-xeon/tests/stubs-cmg/curl && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```
Salida esperada: `1..196`, 196 ok; shellcheck sin salida; ambos escáneres «0 ALTO» (rc 0). Además:
`git diff --stat af6526e -- ':!ci-xeon' ':!.superpowers'` vacío (nada fuera de `ci-xeon/` y del plan) y
`git log --format=%B af6526e..HEAD | grep -ci 'co-authored'` = 0.

## Fuera de alcance

- Encender nada: timer, `instalar-cve-merge-gate.sh` real, systemd, cron. César fusiona #14/#15 (y esta rama) y
  enciende el timer; hasta entonces el gate no corre solo.
- `merge-gated.sh` y `deploy-lock.sh` (se reutilizan sin cambios).
- PRs de dependabot de `github_actions`, `docker` u otros ecosistemas (tocan archivos fuera de composer/npm: se
  rechazan) y lockfiles npm v1 (revisión humana).
- Volver a evaluar un PR de dependabot ya avisado cuando dependabot lo reescribe con otras versiones: el marcador
  `avisados/<repo>-<pr>` lo deja para César (igual que hoy con cve-autofix); borrarlo a mano lo reevalúa.
- Rehacer PRs «menores» sin los mayores (`--with`): sigue siendo trabajo manual (memoria
  `dependabot-menores-arrastra-mayores`).
- Paquetes privados de `muni-graneros` fuera de Packagist: siguen yendo a revisión humana.
- Agregación de avisos en un único mensaje por corrida (el tope diario + resumen basta para acotar).

PLAN_LISTO
