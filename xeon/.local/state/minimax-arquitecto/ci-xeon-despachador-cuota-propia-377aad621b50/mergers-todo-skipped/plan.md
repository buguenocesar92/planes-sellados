# Plan: mergers-todo-skipped

Rama `bugfix/mergers-todo-skipped` del repo `ci-xeon` (cuenta personal `buguenocesar92`), creada desde
`bugfix/gates-todo-skipped` (`7ef189c`). Worktree `/home/cesar/ai-worktrees/ci-xeon-mergers-skipped`. Todo queda
local: sin push, sin PR, sin CI, sin instalar ni reiniciar nada en el equipo. El checkout que corre en el Xeon
(`~/Dev/scripts/ci-xeon`) no se toca.

El carril anterior (`gates-todo-skipped`, ver su plan en `.superpowers/minimax/gates-todo-skipped/plan.md`) cerró el
hueco «todo skipped = verde» en `gate_checks_verdes` (`gate-8a51.sh`) y en `merge-gated.sh`. Quedó el mismo defecto en
los motores que deciden por **otro mecanismo** (`gh pr checks` y el `statusCheckRollup` de `gh pr view`):
`merge-verdes.sh`, `release-main.sh`, `fusionar-desde-develop.sh` y `tren.sh`.

La regla es la misma en todos: **verde exige al menos un check aprobado que no sea de Dependabot**. Todo saltado,
lista vacía, cancelado, pendiente, fallido, una llamada a `gh` que falla o no devuelve nada, o un nombre de check que
imita un aprobado, **no** es verde.

El arreglo y los tests se prototiparon fuera del repo (copia del árbol en el scratchpad de la sesión). Con el código de
referencia de abajo las cinco suites nuevas dan **47 ok** (10 + 8 + 9 + 7 + 13), `tren-pruebas.sh` sigue en 32/32 y
`shellcheck -x` no agrega ningún aviso. Rojo medido sobre `7ef189c` sin el arreglo: 10 de 10 (la función no existe),
5 de 8, 7 de 9, 4 de 7 y 6 de 13; el detalle va en cada tarea. Los tests son el contrato y el código de referencia la
implementación validada: **transcribir, no rediseñar**.

Los cinco archivos de test están **completos** en este plan y además, byte a byte iguales, en
`.superpowers/minimax/mergers-todo-skipped/tests/` (commiteados con el plan, antes de sellar). Se instalan con `cp`
desde ahí y cada verificación comprueba con `cmp` que no cambiaron: no se editan.

## Diagnóstico

Qué mira cada motor (líneas del árbol en `7ef189c`):

`merge-verdes.sh` (fusiona a `develop` las PR de una rama en los repos municipales; carga el gate en
`merge-verdes.sh:5-7`):

- `merge-verdes.sh:36`: `malos=$(gh pr checks … 2>/dev/null | awk -F'\t' '$1!="Dependabot" && $2!="pass" && $2!="skipping"' | wc -l)`
  y `merge-verdes.sh:37` salta solo si `malos != 0`. Solo se cuentan los «malos»:
  - todo `skipping` → 0 malos → sigue hasta `gh pr merge` (`merge-verdes.sh:43`);
  - `gh` falla o no imprime nada (sin red, 403 por límite de API, «no checks reported») → 0 líneas → 0 malos → fusiona.
    El `2>/dev/null` y la tubería tapan el código de salida;
  - el único check es «Dependabot» en `pass` → 0 malos → fusiona;
  - el nombre del check es la columna 1 de un texto separado por tabuladores: un check fallido cuyo nombre trae un
    tabulador (`x<TAB>pass`) corre las columnas y `awk` lo lee como `pass`.

`release-main.sh` (abre o reutiliza el release `develop → main`, informa y, con `MERGEAR=1` y `AUTORIZAR_MAIN=1`,
fusiona a `main`; es el script con el que se comprueba a mano si un release está verde):

- `release-main.sh:36` es la misma tubería que `merge-verdes.sh:36`, con los mismos cuatro huecos, y
  `release-main.sh:44` fusiona con `malos == 0`. Además el informe (`release-main.sh:37`) imprime
  `checks no verdes: 0` cuando `gh` falló: dice verde sin haber leído nada.
- `release-main.sh` no carga el gate (no hay `GATE=` en el archivo).

`fusionar-desde-develop.sh` (fusiona PRs a `develop` con criterio estricto; carga el gate en
`fusionar-desde-develop.sh:4-6`):

- `fusionar-desde-develop.sh:55` cuenta `total`, `en_curso`, `buenos` (`COMPLETED` + `SUCCESS` **o** `SKIPPED`) y
  `malos` del `statusCheckRollup`; `fusionar-desde-develop.sh:68-69` fusiona con `total > 0` y `buenos == total`.
  Nada exige un `SUCCESS`: todo `SKIPPED` da `buenos == total` y llega a `gh pr merge`
  (`fusionar-desde-develop.sh:78`). Lo mismo si lo único en `SUCCESS` es un check de Dependabot.
- Lo que ya está bien aquí y no cambia: las cuentas salen de `jq` (el nombre no puede fabricar campos), un rollup vacío
  o ausente da `total = 0`, una lectura fallida se salta (`fusionar-desde-develop.sh:47-50`), un `StatusContext`
  (sin `status`) cuenta como «en curso» y la coherencia del recuento (`fusionar-desde-develop.sh:64`) lo bloquea.
  Aquí Dependabot **no** se excluye de los rojos y se conserva así (es más estricto).

`tren.sh` (prueba varias PR juntas en una PR «tren» y, si sale verde, mergea las originales). Se revisó y **sí tiene
el defecto**:

- `evaluar_checks` (`tren.sh:137-144`) resume `gh pr checks --json name,bucket,link`: quita «Dependabot», y si no hay
  `fail`, `pending` ni `cancel` responde `verde` (`tren.sh:143`). Todo `skipping` es `verde`, y también cualquier
  bucket que no sea uno de esos tres (un valor nuevo o `null`).
- `esperar_checks` (`tren.sh:288-292`) convierte ese `verde` en `PROBAR_RES=verde` cuando no quedan runs vivos y
  pasaron 2 minutos; `resolver` (`tren.sh:166`) lo da por sano y `principal` mergea las PR originales. Un tren cuyo CI
  se saltó entero mergea todo sin haber probado nada.
- Lo que ya está bien: lista vacía → `vacio` → `sin-checks` (aborta); `gh` caído → se trata como lista vacía
  (`tren.sh:276`); `cancel` → `cancelado` (aborta); el cálculo está en `jq`, el nombre no fabrica campos.
- El test existente lo dice con todas las letras: `tren-pruebas.sh:65` «verde (skipping cuenta como verde)», con un
  `pass` al lado. Ese caso sigue siendo verde; lo que cambia es el caso sin ningún `pass`.

`gate-8a51.sh`: `gate_checks_verdes` (`gate-8a51.sh:82-114`) ya aplica la regla, pero sobre los **check-runs de un
sha** (`repos/…/commits/<sha>/check-runs`).

Reproducción (prototipo en el scratchpad, scripts sin tocar, `gh` falso que devuelve el fixture):

- `merge-verdes.sh demo` con checks `[skipping]`, con `gh pr checks` fallando sin salida, o con
  `[tests skipping, Dependabot pass]`: imprime `mergeada (rama conservada)` y **ejecuta**
  `gh pr merge ci/runners-xeon -R muni-graneros/demo --merge --match-head-commit abc123`.
- `MERGEAR=1 AUTORIZAR_MAIN=1 release-main.sh demo` con los mismos tres casos: imprime
  `checks no verdes: 0 → MERGEADA a main` y ejecuta `gh pr merge 7 … --match-head-commit abc123`.
- `fusionar-desde-develop.sh demo 7` con rollup `[SKIPPED]`: `>> FUSIONADA: 1/1 checks en SUCCESS/SKIPPED`.
- `evaluar_checks <<<'[{"name":"A","bucket":"skipping","link":"x"}]'` imprime `verde`, y `esperar_checks` deja
  `PROBAR_RES=verde`.

### Decisión de diseño

- **Un ayudante compartido en el gate, no `gate_checks_verdes` tal cual.** Se pidió preferir reutilizar. Los datos de
  los llamadores lo permiten solo en parte:
  - `merge-verdes.sh` y `release-main.sh` deciden con `gh pr checks` sobre un PR o una rama. `gh pr checks` incluye
    los **estados de commit** (contextos de status), que el endpoint de check-runs no trae: pasar estos dos a
    `gate_checks_verdes <repo> <sha>` dejaría de ver un status externo en rojo, y `release-main.sh` ni siquiera tiene
    el sha cuando decide. Por eso se agrega al gate **una** función hermana, `gate_pr_checks_verdes <repo> <pr|rama>`,
    con el mismo contrato de salida (0 verde, 1 rojos, 2 no verificable) y la misma forma (todo se cuenta en `jq`,
    una fila TSV), y los dos scripts la llaman. La lógica vive una sola vez, en la «fuente única de guardas».
  - `fusionar-desde-develop.sh` ya leyó el rollup junto con el head en **una** llamada (`gh pr view`, línea 46) y sus
    cuentas ya están en `jq`: se le agrega la cuenta que falta (aprobados). Cambiarlo a una segunda lectura
    separaría los checks del head que se fusiona.
  - `tren.sh` necesita un veredicto con más estados (rojo con enlace, pendiente, cancelado, vacío) para la bisección,
    no un sí/no: se corrige su `evaluar_checks` en el sitio.
- **El código de salida de `gh pr checks` no decide solo.** Sale 0 con checks cancelados y sale distinto de 0 sin
  imprimir lista cuando no hay checks o falla la lectura. Manda la lista, y solo si es exactamente **una** lista JSON
  bien formada (cada elemento con `name` y `bucket` de texto). Si la lista se ve verde pero `gh` salió con error, no
  se le cree: no verificable.
- **Buckets:** `pass` y `skipping` son los únicos que no son rojo. `fail`, `pending`, `cancel` y cualquier otro valor
  cuentan como «no verde». Verde exige además al menos un `pass`.
- **Dependabot:** en `gate_pr_checks_verdes` se excluye de los rojos el check de nombre **exacto** «Dependabot», como
  hacen hoy los tres scripts (`$1!="Dependabot"`, `.name != "Dependabot"`): no se afloja qué cuenta como rojo. Para
  contar como **aprobado**, el nombre no puede **contener** «Dependabot» (criterio del gate): es la combinación más
  estricta de las dos.
- **Orden de precedencia** en `gate_pr_checks_verdes`: no verificable (salida vacía o ilegible), sin checks, algún
  rojo, ningún aprobado, `gh` con error pese a lista verde, verde. Un `cancel` junto a `skipping` dice «checks no
  verdes», que es el mensaje más útil.
- **`release-main.sh` cambia su informe**: de `checks no verdes: N` a `checks verdes` o
  `checks NO verdes (<motivo>)`. No hay ningún consumidor que lea ese texto (se buscó en `~/Dev/scripts`); el motivo
  dice por qué no es verde, que es lo que se necesita al comprobar un release a mano.
- **`tren.sh`**: `evaluar_checks` gana dos estados, `saltado` (ningún aprobado) y `desconocido` (bucket que no se
  conoce). `saltado` espera igual que `verde` a que no queden runs vivos (un workflow que tarda en registrarse) y
  entonces termina la corrida como `saltado`; `desconocido` termina de inmediato. `resolver` ya trata todo lo que no
  es `verde` ni `rojo` como aborto («No se mergea nada» + alerta): no se toca.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es agregar una función de 40 líneas al gate (hermana de la que ya
  existe) y cambiar una condición en cuatro scripts. Hay tres mecanismos distintos (check-runs por sha, `gh pr checks`
  por PR, rollup de `gh pr view`) con dos, dos y un llamador: unificarlos detrás de un Strategy o un Adapter sería
  patternitis, y cambiaría qué API consulta cada motor, que no es parte de este arreglo.

## Tarea 1: gate_pr_checks_verdes, el verde de un PR según gh pr checks

Archivos:
- crear `tests/test-gate-8a51-pr-checks.bats` (modo 644, como los demás `.bats`);
- modificar `gate-8a51.sh`: **solo agregar** la función nueva y su contrato en el encabezado.

No se toca ningún otro archivo. `gate_api`, `gate_4a_condicion`, `gate_checks_verdes`, `gate_base_desarrollada` y
`gate_head_intacto` quedan byte a byte como están.

### Paso 1 (rojo): instalar el test

```bash
cp .superpowers/minimax/mergers-todo-skipped/tests/test-gate-8a51-pr-checks.bats tests/test-gate-8a51-pr-checks.bats
chmod 644 tests/test-gate-8a51-pr-checks.bats
```

Contenido completo de `tests/test-gate-8a51-pr-checks.bats` (el archivo del `cp` es este mismo texto):

```bash
#!/usr/bin/env bats
# mergers-todo-skipped: gate_pr_checks_verdes solo da verde (rc 0) si `gh pr checks --json name,bucket` lista
# todos los checks propios en pass|skipping Y al menos uno en pass. Un CI saltado entero (todo skipping) no probó
# nada: rc 2. Cancelado, fallido, pendiente o un bucket desconocido nunca es verde (rc 1). Si gh falla, no
# devuelve nada o devuelve algo que no es la lista esperada, tampoco (rc 2). El nombre de un check es dato hostil.
bats_require_minimum_version 1.5.0

setup() {
  GATE="$BATS_TEST_DIRNAME/../gate-8a51.sh"
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/home"
  : > "$STUB_LOG"
  # gh falso: registra la llamada y responde con el cuerpo y el rc del fixture; nunca toca la red
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'STUB'
#!/usr/bin/env bash
printf 'gh %s\n' "$*" >> "$STUB_LOG"
[ "${1:-} ${2:-}" = "pr checks" ] || { echo "gh falso: solo pr checks ($*)" >&2; exit 97; }
[ -r "$FX/checks" ] && cat "$FX/checks"
exit "$(cat "$FX/rc-checks" 2>/dev/null || echo 0)"
STUB
  chmod +x "$BATS_TEST_TMPDIR/bin/gh"
  export FX STUB_LOG PATH="$BATS_TEST_TMPDIR/bin:$PATH" HOME="$BATS_TEST_TMPDIR/home" GH_TOKEN=tok-falso
}

# un_check <nombre> <bucket> → un elemento de `gh pr checks --json name,bucket`
un_check() { jq -cn --arg n "$1" --arg b "$2" '{name:$n, bucket:$b}'; }
# checks <bucket>...: gh responde (rc 0) una lista con un check por bucket
checks() {
  local b i=0
  for b in "$@"; do i=$((i+1)); un_check "check-$i" "$b"; done | jq -cs . > "$FX/checks"
  echo 0 > "$FX/rc-checks"
}
# cuerpo: arma la lista con los checks que recibe por stdin (uno por línea, de un_check); rc 0
cuerpo() { jq -cs . > "$FX/checks"; echo 0 > "$FX/rc-checks"; }
# gate: corre gate_pr_checks_verdes en un bash aparte (el gate hace set -u/pipefail al cargarse)
# shellcheck disable=SC2016  # el $1 lo expande el bash hijo, no este
gate() { run --separate-stderr bash -c '. "$1"; gate_pr_checks_verdes demo 7' _ "$GATE"; }
# sale <rc> [texto en stderr]
sale() {
  # shellcheck disable=SC2154  # $stderr lo asigna bats con run --separate-stderr
  [ "$status" -eq "$1" ] || { echo "rc $status, se esperaba $1: $stderr"; return 1; }
  [ -z "$output" ] || { echo "stdout inesperado: $output"; return 1; }
  [ -z "${2:-}" ] || [[ "$stderr" == *"$2"* ]] || { echo "stderr sin '$2': $stderr"; return 1; }
}

@test "test_gate_pr_checks_todo_skipping_no_es_verde" {
  checks skipping;                   gate; sale 2 "ningun check aprobado"
  checks skipping skipping skipping; gate; sale 2 "ningun check aprobado"
}

@test "test_gate_pr_checks_aprobado_con_skipping_es_verde" {
  checks pass skipping;          gate; sale 0
  checks skipping pass skipping; gate; sale 0
  checks pass;                   gate; sale 0
  [ -z "$stderr" ]
}

@test "test_gate_pr_checks_cancelado_nunca_es_verde" {
  checks cancel;               gate; sale 1 "checks no verdes"
  checks cancel skipping;      gate; sale 1 "checks no verdes"
  checks pass cancel skipping; gate; sale 1 "checks no verdes"
}

@test "test_gate_pr_checks_fallido_pendiente_o_bucket_desconocido_nunca_es_verde" {
  local b
  for b in fail pending neutral PASS ""; do
    checks pass "$b" skipping; gate; sale 1 "checks no verdes" || { echo "caso: '$b'"; return 1; }
    checks "$b" skipping;      gate; sale 1 "checks no verdes" || { echo "caso: '$b' + skipping"; return 1; }
  done
}

@test "test_gate_pr_checks_lista_vacia_no_es_verde" {
  checks; gate; sale 2 "no reporta checks"
}

@test "test_gate_pr_checks_dependabot_no_cuenta_como_aprobado" {
  # el check «Dependabot» se excluye del cálculo: su pass no vuelve verde un CI saltado entero
  { un_check tests skipping; un_check Dependabot pass; } | cuerpo
  gate; sale 2 "ningun check aprobado"
  un_check Dependabot pass | cuerpo
  gate; sale 2 "ningun check aprobado"
  # tampoco aprueba un check que solo lleva «Dependabot» en el nombre
  { un_check tests skipping; un_check "Dependabot Updates" pass; } | cuerpo
  gate; sale 2 "ningun check aprobado"
  # «Dependabot» (nombre exacto) sigue sin contar como rojo: con un aprobado real al lado, es verde
  { un_check tests pass; un_check Dependabot fail; } | cuerpo
  gate; sale 0
  # pero la exclusión es por nombre exacto: un rojo que solo lleva «Dependabot» en el nombre sigue siendo rojo
  { un_check tests pass; un_check "Dependabot Updates" fail; } | cuerpo
  gate; sale 1 "checks no verdes"
}

@test "test_gate_pr_checks_el_nombre_del_check_no_fabrica_un_aprobado_ni_esconde_un_rojo" {
  # un check fallido cuyo nombre imita un campo «pass» sigue siendo rojo
  { un_check 'x|pass' fail; un_check $'y\tpass' fail; un_check tests pass; } | cuerpo
  gate; sale 1 "checks no verdes: 2"
  # un nombre con salto de línea no se hace pasar por «Dependabot» ni inyecta una fila aprobada
  { un_check $'Dependabot\nfalso\tpass' fail; un_check tests skipping; } | cuerpo
  gate; sale 1 "checks no verdes: 1"
  { un_check $'x\n0\t0\t5\t' skipping; } | cuerpo
  gate; sale 2 "ningun check aprobado"
  # el aborto cabe en una línea aunque el nombre traiga saltos y tabuladores
  { un_check $'feo\n\tnombre' fail; un_check tests pass; } | cuerpo
  gate; sale 1 "checks no verdes"
  [ "$(printf '%s\n' "$stderr" | wc -l)" -eq 1 ] || { echo "$stderr"; return 1; }
}

@test "test_gate_pr_checks_gh_falla_o_no_devuelve_nada_no_es_verde" {
  # gh falla sin salida (sin red, 403 por límite de API, «no checks reported»)
  rm -f "$FX/checks"; echo 1 > "$FX/rc-checks"
  gate; sale 2 "no verificables"
  echo 4 > "$FX/rc-checks"
  gate; sale 2 "no verificables"
  # gh sale 0 pero no imprime nada
  echo 0 > "$FX/rc-checks"; : > "$FX/checks"
  gate; sale 2 "no verificables"
  # gh dice que falló aunque la lista que imprimió se vea verde: no se le cree a la lista
  checks pass skipping; echo 1 > "$FX/rc-checks"
  gate; sale 2 "rc=1"
  checks pass; echo 8 > "$FX/rc-checks"
  gate; sale 2 "rc=8"
  # con rojos en la lista manda la lista, salga gh como salga
  checks pass fail; echo 1 > "$FX/rc-checks"
  gate; sale 1 "checks no verdes"
}

@test "test_gate_pr_checks_respuesta_ilegible_no_es_verde" {
  echo 0 > "$FX/rc-checks"
  echo 'esto no es json' > "$FX/checks";                      gate; sale 2 "no verificables"
  echo '{"message":"API rate limit exceeded"}' > "$FX/checks"; gate; sale 2 "no verificables"
  echo '[1,2]' > "$FX/checks";                                 gate; sale 2 "no verificables"
  echo '[{"name":7,"bucket":"pass"}]' > "$FX/checks";          gate; sale 2 "no verificables"
  echo '[{"name":"tests"}]' > "$FX/checks";                    gate; sale 2 "no verificables"
  echo '[{"name":"tests","bucket":null}]' > "$FX/checks";      gate; sale 2 "no verificables"
  # dos documentos JSON seguidos no son la respuesta de una sola llamada
  printf '%s\n%s\n' '[{"name":"a","bucket":"pass"}]' '[{"name":"b","bucket":"pass"}]' > "$FX/checks"
  gate; sale 2 "no verificables"
}

@test "test_gate_pr_checks_consulta_los_checks_del_pr_en_json" {
  checks pass; gate; sale 0
  grep -qxF 'gh pr checks 7 -R muni-graneros/demo --json name,bucket' "$STUB_LOG" || { cat "$STUB_LOG"; return 1; }
  [ "$(wc -l < "$STUB_LOG")" -eq 1 ]
}
```

Qué cubre cada test (criterios de aceptación):
- todo skipping → no verde (rc 2): tests 1 y 6;
- pass + skipping → verde (rc 0): tests 2 y 6;
- cancelado → no verde (rc 1), también fallido, pendiente y bucket desconocido: tests 3 y 4;
- lista vacía o `gh` que falla / no devuelve nada / devuelve algo ilegible → no verde (rc 2): tests 5, 8 y 9;
- nombre inyectado (`x|pass`, tabuladores, saltos de línea) → no verde: test 7;
- Dependabot no aprueba: test 6; la consulta exacta a `gh`: test 10.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 1 --rojo 'bats tests/test-gate-8a51-pr-checks.bats'`
→ `1..10` y los **10** en `not ok` (la función todavía no existe: `gate_pr_checks_verdes: orden no encontrada`,
rc 127). Si alguno pasa, parar: el test no se instaló bien.

### Paso 2 (mínimo): agregar la función

En `gate-8a51.sh`, **después** de la llave de cierre de `gate_checks_verdes` (línea 114, la línea `}` que sigue a su
`return 0`) y antes de la línea en blanco que precede a `# --- el PR que se va a fusionar TIENE que apuntar a
develop.`, insertar este bloque (empieza con una línea en blanco):

```bash

# Verde de un PR segun `gh pr checks` (incluye los estados de commit, que los check-runs no traen).
# Para los motores que deciden con el PR o la rama y no con un sha (merge-verdes.sh, release-main.sh).
gate_pr_checks_verdes() {
  local repo="$1" pr="$2" json rc res total malos aprobados detalle
  # El rc de gh NO decide solo: sale 0 con checks cancelados y sale !=0 sin lista cuando no hay checks
  # o falla la lectura. Manda la lista, y solo si es exactamente UNA lista bien formada.
  json="$(GH_TOKEN="${GH_TOKEN:-}" gh pr checks "$pr" -R "muni-graneros/$repo" --json name,bucket 2>/dev/null)"; rc=$?
  # Todo se cuenta dentro de jq y sale en UNA fila TSV: el nombre de un check es dato ajeno y no puede
  # fabricar filas ni campos. Rojo = cualquier bucket que no sea pass|skipping (el check de nombre exacto
  # "Dependabot" no cuenta). Aprobado = bucket pass y sin "Dependabot" en el nombre.
  res="$(printf '%s' "$json" | jq -sr '
      if length == 1 and (.[0] | type) == "array"
         and (.[0] | all(.[]; type == "object" and (.name | type) == "string" and (.bucket | type) == "string"))
      then .[0] else error("forma") end
      | map(select(.name != "Dependabot")) as $propios
      | ($propios | map(select(.bucket != "pass" and .bucket != "skipping"))) as $malos
      | [ length,
          ($malos | length),
          ($propios | map(select(.bucket == "pass" and (.name | contains("Dependabot") | not))) | length),
          ($malos[:4] | map("\(.name)|\(.bucket)") | join(" ") | gsub("[[:cntrl:]]"; " ")) ]
      | @tsv' 2>/dev/null)" || res=""
  IFS=$'\t' read -r total malos aprobados detalle <<<"$res"
  if ! [[ "$total" =~ ^[0-9]+$ && "$malos" =~ ^[0-9]+$ && "$aprobados" =~ ^[0-9]+$ ]]; then
    echo "GATE ABORT: checks de $repo#$pr no verificables (gh pr checks rc=$rc, salida vacia o no parseable; fail-closed)" >&2
    return 2
  fi
  if [ "$total" -eq 0 ]; then
    echo "GATE ABORT: $repo#$pr no reporta checks: sin validacion no se fusiona (fail-closed)" >&2
    return 2
  fi
  if [ "$malos" -ne 0 ]; then
    echo "GATE ABORT: checks no verdes: $malos en $repo#$pr -> $detalle" >&2
    return 1
  fi
  if [ "$aprobados" -eq 0 ]; then
    echo "GATE ABORT: $repo#$pr no tiene ningun check aprobado (todo skipping o solo Dependabot): un CI saltado entero no valida nada (fail-closed)" >&2
    return 2
  fi
  if [ "$rc" -ne 0 ]; then
    echo "GATE ABORT: gh pr checks de $repo#$pr salio con rc=$rc aunque su lista se ve verde: no verificable (fail-closed)" >&2
    return 2
  fi
  return 0
}
```

Los comentarios dentro de `gate-8a51.sh` van sin tildes, como el resto del archivo.

### Paso 3: contrato en el encabezado

En el encabezado de `gate-8a51.sh`, después de las cuatro líneas del contrato de `gate_checks_verdes` (líneas 28-31,
la última termina en `(un CI saltado entero no valida nada).`) y antes de la línea de `gate_head_intacto` (línea 32),
insertar estas seis:

```
#   gate_pr_checks_verdes <repo> <pr|rama> -> el mismo criterio medido con `gh pr checks --json name,bucket`
#                                        (trae tambien los estados de commit): 0 si todos los checks (el de
#                                        nombre "Dependabot" excluido) estan en pass|skipping Y al menos uno en
#                                        pass. 1 = hay rojos, pendientes, cancelados o un bucket desconocido.
#                                        2 = no verificable: gh fallo, no devolvio UNA lista bien formada, no hay
#                                        checks o ninguno aprobo (un CI saltado entero no valida nada).
```

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 1 'cmp .superpowers/minimax/mergers-todo-skipped/tests/test-gate-8a51-pr-checks.bats tests/test-gate-8a51-pr-checks.bats && bats tests/test-gate-8a51-pr-checks.bats tests/test-gate-8a51-checks.bats && shellcheck -x gate-8a51.sh tests/test-gate-8a51-pr-checks.bats'
```

Salida esperada: exit 0, `1..21` con los 21 tests en `ok` (10 nuevos + los 11 de `gate_checks_verdes`, que no pueden
romperse), `cmp` y `shellcheck` sin salida.

Criterios de aceptación:
- los 10 tests de `tests/test-gate-8a51-pr-checks.bats` pasan y los 11 de `tests/test-gate-8a51-checks.bats` siguen
  pasando;
- `git diff 7ef189c -- gate-8a51.sh` solo tiene líneas agregadas (ninguna borrada);
- firma `gate_pr_checks_verdes <repo> <pr|rama>`, salidas 0/1/2, mensajes por stderr con prefijo `GATE ABORT: ` en
  una sola línea, nada por stdout;
- llama a `gh` exactamente una vez: `gh pr checks <pr> -R muni-graneros/<repo> --json name,bucket`, con el
  `GH_TOKEN` del entorno.

Commit (local, sin push, sin líneas de atribución a IA ni `Co-Authored-By`):
`git commit --only -m "feat(gate-8a51): gate_pr_checks_verdes, el verde de un PR exige al menos un check aprobado" -- gate-8a51.sh tests/test-gate-8a51-pr-checks.bats`

Cuerpo del commit, una línea con el porqué: los motores que deciden con `gh pr checks` contaban solo los rojos y daban
verde un CI saltado entero o una lectura fallida; la regla queda una sola vez en el gate, contada en jq.

## Tarea 2: merge-verdes.sh no fusiona un CI saltado entero

Depende de la Tarea 1.

Archivos:
- crear `tests/test-merge-verdes-checks.bats` (modo 644);
- modificar `merge-verdes.sh`: solo las líneas 36-37.

### Paso 1 (rojo): instalar el test

```bash
cp .superpowers/minimax/mergers-todo-skipped/tests/test-merge-verdes-checks.bats tests/test-merge-verdes-checks.bats
chmod 644 tests/test-merge-verdes-checks.bats
```

Contenido completo de `tests/test-merge-verdes-checks.bats`:

```bash
#!/usr/bin/env bats
# mergers-todo-skipped: merge-verdes.sh solo fusiona si los checks del PR están todos en pass|skipping Y al menos
# uno aprobó. Un CI saltado entero (todo skipping) no probó nada: no llama a `gh pr merge`. Tampoco si hay un
# cancelado, si gh falla o no devuelve nada, ni si el nombre de un check intenta pasar por aprobado.
bats_require_minimum_version 1.5.0

setup() {
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/home"
  : > "$STUB_LOG"
  # El script carga el gate por ruta absoluta fija (la del checkout que corre en el Xeon). La copia bajo prueba
  # carga el gate de ESTE árbol: se prueba el código de la rama, no el instalado.
  SCRIPT="$BATS_TEST_TMPDIR/merge-verdes.sh"
  sed "s#^GATE=.*#GATE=$BATS_TEST_DIRNAME/../gate-8a51.sh#" "$BATS_TEST_DIRNAME/../merge-verdes.sh" > "$SCRIPT"
  grep -qxF "GATE=$BATS_TEST_DIRNAME/../gate-8a51.sh" "$SCRIPT"
  # gh falso: registra cada llamada y responde por subcomando; nunca toca la red.
  # `pr checks` sin --json imprime la tabla (nombre, bucket, ...) separada por tabuladores, como gh sin terminal.
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'STUB'
#!/usr/bin/env bash
printf 'gh %s\n' "$*" >> "$STUB_LOG"
case "${1:-} ${2:-}" in
  "auth token") echo tok-falso; exit 0 ;;
  "pr view") echo "7 OPEN abc123"; exit 0 ;;
  "pr merge") exit 0 ;;
  "pr checks")
    printf "%s" "${GH_TOKEN:-}" > "$FX/token-checks"
    if [ -r "$FX/checks" ]; then
      if [[ " $* " == *" --json "* ]]; then cat "$FX/checks"
      else jq -r '.[] | "\(.name)\t\(.bucket)\t1m\thttps://x"' "$FX/checks" 2>/dev/null; fi
    fi
    exit "$(cat "$FX/rc-checks" 2>/dev/null || echo 0)" ;;
esac
[ "${1:-}" = api ] || { echo "gh falso: llamada no prevista ($*)" >&2; exit 97; }
ruta=""; for a in "$@"; do case "$a" in repos/*) ruta="$a" ;; esac; done
case "$ruta" in
  */pulls\?state=open*) [[ " $* " == *" --jq "* ]] || echo '[]' ;;
  */pulls/7) echo '{"number":7,"base":{"ref":"develop"},"head":{"sha":"abc123"}}' ;;
  *) echo "gh falso: ruta no prevista ($ruta)" >&2; exit 98 ;;
esac
STUB
  chmod +x "$BATS_TEST_TMPDIR/bin/gh"
  export FX STUB_LOG PATH="$BATS_TEST_TMPDIR/bin:$PATH" HOME="$BATS_TEST_TMPDIR/home"
  unset GH_TOKEN RAMA GATE_4A_MODO
}

# un_check <nombre> <bucket> → un elemento de `gh pr checks --json name,bucket`
un_check() { jq -cn --arg n "$1" --arg b "$2" '{name:$n, bucket:$b}'; }
# checks <bucket>...: gh responde (rc 0) una lista con un check por bucket
checks() {
  local b i=0
  for b in "$@"; do i=$((i+1)); un_check "check-$i" "$b"; done | jq -cs . > "$FX/checks"
  echo 0 > "$FX/rc-checks"
}
# cuerpo: arma la lista con los checks que recibe por stdin (uno por línea, de un_check); rc 0
cuerpo() { jq -cs . > "$FX/checks"; echo 0 > "$FX/rc-checks"; }
# fusionar: corre merge-verdes.sh sobre el repo demo con el registro en limpio
fusionar() { : > "$STUB_LOG"; run --separate-stderr bash "$SCRIPT" demo; }
# no_fusiona: dijo que no está en verde y NUNCA llamó a `gh pr merge`
no_fusiona() {
  # shellcheck disable=SC2154  # $stderr lo asigna bats con run --separate-stderr
  [ "$status" -eq 0 ] || { echo "rc $status: $stderr"; return 1; }
  ! grep -q '^gh pr merge' "$STUB_LOG" || { echo "se llamó a gh pr merge:"; cat "$STUB_LOG"; return 1; }
  [[ "$output" == *"NO está en verde"* ]] || { echo "stdout: $output"; return 1; }
  [ -z "${1:-}" ] || [[ "$output" == *"$1"* ]] || { echo "stdout sin '$1': $output"; return 1; }
}
# fusiona: fusionó exactamente una vez, con merge commit y atado al head leído
fusiona() {
  [ "$status" -eq 0 ] || { echo "rc $status: $stderr"; return 1; }
  [ "$(grep -c '^gh pr merge' "$STUB_LOG")" -eq 1 ] || { echo "$output"; cat "$STUB_LOG"; return 1; }
  grep -qxF 'gh pr merge ci/runners-xeon -R muni-graneros/demo --merge --match-head-commit abc123' "$STUB_LOG" \
    || { cat "$STUB_LOG"; return 1; }
  [[ "$output" == *"mergeada (rama conservada)"* ]] || { echo "stdout: $output"; return 1; }
}

@test "test_merge_verdes_todo_skipping_no_fusiona" {
  checks skipping;                   fusionar; no_fusiona "ningun check aprobado"
  checks skipping skipping skipping; fusionar; no_fusiona "ningun check aprobado"
}

@test "test_merge_verdes_aprobado_con_skipping_fusiona" {
  checks pass skipping;          fusionar; fusiona
  checks skipping pass skipping; fusionar; fusiona
  checks pass;                   fusionar; fusiona
}

@test "test_merge_verdes_cancelado_no_fusiona" {
  checks cancel;               fusionar; no_fusiona
  checks cancel skipping;      fusionar; no_fusiona
  checks pass cancel skipping; fusionar; no_fusiona
}

@test "test_merge_verdes_fallido_o_pendiente_no_fusiona" {
  local b
  for b in fail pending; do
    checks pass "$b" skipping; fusionar; no_fusiona || { echo "caso: $b"; return 1; }
  done
}

@test "test_merge_verdes_sin_checks_o_gh_falla_no_fusiona" {
  # lista vacía
  checks; fusionar; no_fusiona "no reporta checks"
  # gh falla sin imprimir nada (sin red, 403 por límite de API, «no checks reported»)
  rm -f "$FX/checks"; echo 1 > "$FX/rc-checks"; fusionar; no_fusiona "no verificables"
  # gh sale 0 sin imprimir nada
  echo 0 > "$FX/rc-checks"; fusionar; no_fusiona "no verificables"
  # gh dice que falló aunque la lista que imprimió se vea verde
  checks pass skipping; echo 1 > "$FX/rc-checks"; fusionar; no_fusiona "rc=1"
}

@test "test_merge_verdes_dependabot_no_cuenta_como_aprobado" {
  { un_check tests skipping; un_check Dependabot pass; } | cuerpo
  fusionar; no_fusiona "ningun check aprobado"
  # y sigue sin contar como rojo: con un aprobado real al lado, fusiona
  { un_check tests pass; un_check Dependabot fail; } | cuerpo
  fusionar; fusiona
}

@test "test_merge_verdes_el_nombre_del_check_no_fabrica_un_aprobado_ni_esconde_un_rojo" {
  # un check fallido cuyo nombre imita la columna «pass» sigue siendo rojo
  { un_check $'x\tpass' fail; un_check tests pass; } | cuerpo
  fusionar; no_fusiona "checks no verdes"
  { un_check 'x|pass' fail; un_check tests pass; } | cuerpo
  fusionar; no_fusiona "checks no verdes"
  # un nombre con salto de línea no inyecta una fila aprobada en un CI saltado entero
  { un_check $'x\nfalso\tpass' skipping; } | cuerpo
  fusionar; no_fusiona "ningun check aprobado"
}

@test "test_merge_verdes_pide_los_checks_con_el_token_municipal" {
  checks pass; fusionar; fusiona
  grep -qxF 'gh pr checks ci/runners-xeon -R muni-graneros/demo --json name,bucket' "$STUB_LOG" || { cat "$STUB_LOG"; return 1; }
  [ "$(cat "$FX/token-checks")" = tok-falso ]
}
```

El test corre una copia del script con la línea `GATE=` apuntando al `gate-8a51.sh` de este árbol (el script la trae
fija al checkout del Xeon, que todavía no tiene la función nueva) y con `HOME` vacío.

Qué cubre cada test:
- todo skipping → no fusiona: test 1;
- pass + skipping → fusiona, una vez y atado al head: test 2;
- cancelado → no fusiona (también fallido y pendiente): tests 3 y 4;
- lista vacía o `gh` que falla / no devuelve nada → no fusiona: test 5;
- Dependabot no aprueba: test 6; nombre inyectado → no fusiona: test 7; consulta y token: test 8.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 2 --rojo 'bats tests/test-merge-verdes-checks.bats'`
→ `1..8`, exactamente 5 `not ok` (1, 5, 6, 7 y 8). Los tests 2, 3 y 4 son guardas de regresión que ya pasan. Si
falla otro o pasan los 8, parar.

### Paso 2 (mínimo): decidir con el gate

En `merge-verdes.sh`, reemplazar estas dos líneas (36-37):

```bash
  malos=$(GH_TOKEN="$T" gh pr checks "$RAMA" -R "muni-graneros/$r" 2>/dev/null | awk -F'\t' '$1!="Dependabot" && $2!="pass" && $2!="skipping"' | wc -l)
  if [[ "$malos" != 0 ]]; then echo "NO está en verde ($malos checks), salto"; continue; fi
```

por estas dos (el número de líneas no cambia, así el índice de la línea 2 sigue valiendo):

```bash
  motivo="$(GH_TOKEN="$T" gate_pr_checks_verdes "$r" "$RAMA" 2>&1)" \
    || { echo "NO está en verde, salto: ${motivo#GATE ABORT: }"; continue; }
```

`GH_TOKEN="$T"` delante de la función le pasa el token municipal a `gh` solo durante esa llamada. El motivo del gate
(su stderr) se imprime en la misma línea del repo, sin el prefijo `GATE ABORT: `.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 2 'cmp .superpowers/minimax/mergers-todo-skipped/tests/test-merge-verdes-checks.bats tests/test-merge-verdes-checks.bats && bats tests/test-merge-verdes-checks.bats && shellcheck -x -e SC1090 merge-verdes.sh && shellcheck -x tests/test-merge-verdes-checks.bats && [ "$(grep -n "gate_base_desarrollada \"\|gate_4a_condicion \"\|gate_head_intacto \"" merge-verdes.sh | cut -d: -f1 | paste -sd,)" = "40,41,42" ]'
```

Salida esperada: exit 0, `1..8` con los 8 en `ok`. `SC1090` (el `. "$GATE"` de la línea 7) es un aviso que el archivo
ya tiene en `7ef189c` y queda fuera de alcance; no puede aparecer ningún otro.

Criterios de aceptación:
- los 8 tests pasan;
- en `merge-verdes.sh` no queda ningún `awk` ni la variable `malos`; `git diff 7ef189c --stat -- merge-verdes.sh`
  muestra 2 líneas agregadas y 2 borradas;
- las llamadas del índice siguen en las líneas 40, 41 y 42.

Commit:
`git commit --only -m "fix(merge-verdes): un CI saltado entero o una lectura fallida de checks ya no se fusiona" -- merge-verdes.sh tests/test-merge-verdes-checks.bats`

Cuerpo, una línea: solo se contaban los checks rojos, así que todo skipping, `gh` caído o solo Dependabot pasaban por
verde; ahora decide `gate_pr_checks_verdes`.

## Tarea 3: release-main.sh no da por verde ni fusiona un release sin checks aprobados

Depende de la Tarea 1.

Archivos:
- crear `tests/test-release-main-checks.bats` (modo 644);
- modificar `release-main.sh`: cargar el gate, las líneas 36-37, la condición de la línea 44 y el índice de la línea 2.

### Paso 1 (rojo): instalar el test

```bash
cp .superpowers/minimax/mergers-todo-skipped/tests/test-release-main-checks.bats tests/test-release-main-checks.bats
chmod 644 tests/test-release-main-checks.bats
```

Contenido completo de `tests/test-release-main-checks.bats`:

```bash
#!/usr/bin/env bats
# mergers-todo-skipped: release-main.sh solo dice «verdes» (y solo fusiona a main con MERGEAR=1) si los checks del
# release están todos en pass|skipping Y al menos uno aprobó. Un CI saltado entero (todo skipping) no probó nada.
# Tampoco es verde si hay un cancelado, si gh falla o no devuelve nada, ni si el nombre de un check intenta pasar
# por aprobado.
bats_require_minimum_version 1.5.0

setup() {
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/home"
  : > "$STUB_LOG"
  # El script carga el gate por ruta absoluta fija (la del checkout que corre en el Xeon). La copia bajo prueba
  # carga el gate de ESTE árbol: se prueba el código de la rama, no el instalado.
  SCRIPT="$BATS_TEST_TMPDIR/release-main.sh"
  sed "s#^GATE=.*#GATE=$BATS_TEST_DIRNAME/../gate-8a51.sh#" "$BATS_TEST_DIRNAME/../release-main.sh" > "$SCRIPT"
  # gh falso: registra cada llamada y responde por subcomando; nunca toca la red.
  # `pr checks` sin --json imprime la tabla (nombre, bucket, ...) separada por tabuladores, como gh sin terminal.
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'STUB'
#!/usr/bin/env bash
printf 'gh %s\n' "$*" >> "$STUB_LOG"
case "${1:-} ${2:-}" in
  "auth token") echo tok-falso; exit 0 ;;
  "pr list") echo 7; exit 0 ;;
  "pr view")
    if [[ " $* " == *" headRefOid "* ]]; then echo abc123; else echo "MERGEABLE CLEAN"; fi
    exit 0 ;;
  "pr merge") exit 0 ;;
  "pr checks")
    printf "%s" "${GH_TOKEN:-}" > "$FX/token-checks"
    if [ -r "$FX/checks" ]; then
      if [[ " $* " == *" --json "* ]]; then cat "$FX/checks"
      else jq -r '.[] | "\(.name)\t\(.bucket)\t1m\thttps://x"' "$FX/checks" 2>/dev/null; fi
    fi
    exit "$(cat "$FX/rc-checks" 2>/dev/null || echo 0)" ;;
esac
[ "${1:-}" = api ] || { echo "gh falso: llamada no prevista ($*)" >&2; exit 97; }
ruta=""; for a in "$@"; do case "$a" in repos/*) ruta="$a" ;; esac; done
case "$ruta" in
  */branches/main) echo '{"name":"main"}' ;;
  */compare/main...develop) echo 3 ;;
  *) echo "gh falso: ruta no prevista ($ruta)" >&2; exit 98 ;;
esac
STUB
  # sleep falso: el script espera 3 s tras abrir o encontrar el release
  printf '#!/usr/bin/env bash\nexit 0\n' > "$BATS_TEST_TMPDIR/bin/sleep"
  chmod +x "$BATS_TEST_TMPDIR/bin/gh" "$BATS_TEST_TMPDIR/bin/sleep"
  export FX STUB_LOG PATH="$BATS_TEST_TMPDIR/bin:$PATH" HOME="$BATS_TEST_TMPDIR/home"
  unset GH_TOKEN GATE_4A_MODO TITULO
  export MERGEAR=1 AUTORIZAR_MAIN=1
}

# un_check <nombre> <bucket> → un elemento de `gh pr checks --json name,bucket`
un_check() { jq -cn --arg n "$1" --arg b "$2" '{name:$n, bucket:$b}'; }
# checks <bucket>...: gh responde (rc 0) una lista con un check por bucket
checks() {
  local b i=0
  for b in "$@"; do i=$((i+1)); un_check "check-$i" "$b"; done | jq -cs . > "$FX/checks"
  echo 0 > "$FX/rc-checks"
}
# cuerpo: arma la lista con los checks que recibe por stdin (uno por línea, de un_check); rc 0
cuerpo() { jq -cs . > "$FX/checks"; echo 0 > "$FX/rc-checks"; }
# liberar: corre release-main.sh sobre el repo demo con el registro en limpio
liberar() { : > "$STUB_LOG"; run --separate-stderr bash "$SCRIPT" demo; }
# no_fusiona [texto]: no dio el release por verde y NUNCA llamó a `gh pr merge`
no_fusiona() {
  # shellcheck disable=SC2154  # $stderr lo asigna bats con run --separate-stderr
  [ "$status" -eq 0 ] || { echo "rc $status: $stderr"; return 1; }
  ! grep -q '^gh pr merge' "$STUB_LOG" || { echo "se llamó a gh pr merge:"; cat "$STUB_LOG"; return 1; }
  [[ "$output" == *"PR #7 (+3) MERGEABLE CLEAN, checks"*"→ no se mergea todavía"* ]] || { echo "stdout: $output"; return 1; }
  [ -z "${1:-}" ] || [[ "$output" == *"$1"* ]] || { echo "stdout sin '$1': $output"; return 1; }
}
# fusiona: lo dio por verde y fusionó exactamente una vez, con merge commit y atado al head leído
fusiona() {
  [ "$status" -eq 0 ] || { echo "rc $status: $stderr"; return 1; }
  [ "$(grep -c '^gh pr merge' "$STUB_LOG")" -eq 1 ] || { echo "$output"; cat "$STUB_LOG"; return 1; }
  grep -qxF 'gh pr merge 7 -R muni-graneros/demo --merge --match-head-commit abc123' "$STUB_LOG" || { cat "$STUB_LOG"; return 1; }
  [[ "$output" == *"PR #7 (+3) MERGEABLE CLEAN, checks verdes → MERGEADA a main"* ]] || { echo "stdout: $output"; return 1; }
}

@test "test_release_main_todo_skipping_no_es_verde_ni_fusiona" {
  checks skipping;                   liberar; no_fusiona "ningun check aprobado"
  checks skipping skipping skipping; liberar; no_fusiona "ningun check aprobado"
}

@test "test_release_main_aprobado_con_skipping_fusiona" {
  checks pass skipping;          liberar; fusiona
  checks skipping pass skipping; liberar; fusiona
  checks pass;                   liberar; fusiona
}

@test "test_release_main_cancelado_no_fusiona" {
  checks cancel;               liberar; no_fusiona "checks no verdes: 1"
  checks cancel skipping;      liberar; no_fusiona "checks no verdes: 1"
  checks pass cancel skipping; liberar; no_fusiona "checks no verdes: 1"
}

@test "test_release_main_fallido_o_pendiente_no_fusiona" {
  local b
  for b in fail pending; do
    checks pass "$b" skipping; liberar; no_fusiona "checks no verdes: 1" || { echo "caso: $b"; return 1; }
  done
}

@test "test_release_main_sin_checks_o_gh_falla_no_fusiona" {
  # lista vacía
  checks; liberar; no_fusiona "no reporta checks"
  # gh falla sin imprimir nada (sin red, 403 por límite de API, «no checks reported»)
  rm -f "$FX/checks"; echo 1 > "$FX/rc-checks"; liberar; no_fusiona "no verificables"
  # gh sale 0 sin imprimir nada
  echo 0 > "$FX/rc-checks"; liberar; no_fusiona "no verificables"
  # gh dice que falló aunque la lista que imprimió se vea verde
  checks pass skipping; echo 1 > "$FX/rc-checks"; liberar; no_fusiona "rc=1"
}

@test "test_release_main_dependabot_no_cuenta_como_aprobado" {
  { un_check tests skipping; un_check Dependabot pass; } | cuerpo
  liberar; no_fusiona "ningun check aprobado"
  # y sigue sin contar como rojo: con un aprobado real al lado, fusiona
  { un_check tests pass; un_check Dependabot fail; } | cuerpo
  liberar; fusiona
}

@test "test_release_main_el_nombre_del_check_no_fabrica_un_aprobado_ni_esconde_un_rojo" {
  # un check fallido cuyo nombre imita la columna «pass» sigue siendo rojo
  { un_check $'x\tpass' fail; un_check tests pass; } | cuerpo
  liberar; no_fusiona "checks no verdes: 1"
  { un_check 'x|pass' fail; un_check tests pass; } | cuerpo
  liberar; no_fusiona "checks no verdes: 1"
  # un nombre con salto de línea no inyecta una fila aprobada en un CI saltado entero
  { un_check $'x\nfalso\tpass' skipping; } | cuerpo
  liberar; no_fusiona "ningun check aprobado"
  # el informe del repo sigue cabiendo en una línea
  [ "$(printf '%s\n' "$output" | wc -l)" -eq 1 ] || { echo "$output"; return 1; }
}

@test "test_release_main_sin_MERGEAR_informa_y_no_fusiona" {
  unset MERGEAR
  checks skipping; liberar
  [ "$status" -eq 0 ]
  if grep -q '^gh pr merge' "$STUB_LOG"; then cat "$STUB_LOG"; return 1; fi
  [[ "$output" == *"PR #7 (+3) MERGEABLE CLEAN, checks NO verdes ("*"ningun check aprobado"* ]] || { echo "stdout: $output"; return 1; }
  checks pass skipping; liberar
  [ "$status" -eq 0 ]
  if grep -q '^gh pr merge' "$STUB_LOG"; then cat "$STUB_LOG"; return 1; fi
  [[ "$output" == *"PR #7 (+3) MERGEABLE CLEAN, checks verdes" ]] || { echo "stdout: $output"; return 1; }
}

@test "test_release_main_carga_el_gate_y_pide_los_checks_con_el_token_municipal" {
  # el gate está en el camino real: ruta fija del checkout que corre en el Xeon
  grep -qxF 'GATE=/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh' "$BATS_TEST_DIRNAME/../release-main.sh"
  # shellcheck disable=SC2016  # se busca el texto literal, sin expandir
  grep -qxF '. "$GATE"' "$BATS_TEST_DIRNAME/../release-main.sh"
  checks pass; liberar; fusiona
  grep -qxF 'gh pr checks 7 -R muni-graneros/demo --json name,bucket' "$STUB_LOG" || { cat "$STUB_LOG"; return 1; }
  [ "$(cat "$FX/token-checks")" = tok-falso ]
}
```

Qué cubre cada test:
- todo skipping → no es verde ni fusiona: tests 1 y 8;
- pass + skipping → fusiona, una vez y atado al head: tests 2 y 8;
- cancelado → no fusiona (también fallido y pendiente): tests 3 y 4;
- lista vacía o `gh` que falla / no devuelve nada → no fusiona: test 5;
- Dependabot no aprueba: test 6; nombre inyectado → no fusiona: test 7;
- sin `MERGEAR` solo informa: test 8; el gate está cargado por su ruta fija y la consulta lleva el token: test 9.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 3 --rojo 'bats tests/test-release-main-checks.bats'`
→ `1..9`, exactamente 7 `not ok` (1, 2, 5, 6, 7, 8 y 9). Los tests 3 y 4 son guardas de regresión que ya pasan; el 2
está en rojo solo porque el informe todavía no dice `checks verdes`. Si falla otro o pasan los 9, parar.

### Paso 2 (mínimo)

a) Cargar el gate. En `release-main.sh`, reemplazar la línea 7:

```bash
set -u
```

por estas seis (mismo bloque que `merge-verdes.sh:4-7`, más la directiva de shellcheck):

```bash
set -u
# --- campana 8A51: fuente unica de guardas (REGLA 285: el gate tiene que estar EN el camino real) ---
GATE=/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh
[ -r "$GATE" ] || { echo "ABORT: no se encuentra el gate $GATE" >&2; exit 1; }
# shellcheck source=gate-8a51.sh
. "$GATE"
```

b) Decidir con el gate. Reemplazar las dos líneas del cálculo y el informe (36-37 antes del paso a):

```bash
  malos=$(GH_TOKEN="$T" gh pr checks "$pr" -R "muni-graneros/$r" 2>/dev/null | awk -F'\t' '$1!="Dependabot" && $2!="pass" && $2!="skipping"' | wc -l)
  printf 'PR #%s (+%s) %s, checks no verdes: %s' "$pr" "$adelante" "$info" "$malos"
```

por estas dos:

```bash
  if motivo="$(GH_TOKEN="$T" gate_pr_checks_verdes "$r" "$pr" 2>&1)"; then checks="verdes"; else checks="NO verdes (${motivo#GATE ABORT: })"; fi
  printf 'PR #%s (+%s) %s, checks %s' "$pr" "$adelante" "$info" "$checks"
```

c) La condición de fusión (línea 44 antes del paso a):

```bash
    if [[ "$malos" == 0 && "$info" == MERGEABLE* ]]; then
```

pasa a ser

```bash
    if [[ "$checks" == verdes && "$info" == MERGEABLE* ]]; then
```

d) El índice de la línea 2: el paso a agrega 5 líneas, así que todos los números suben 5, y se anota la comprobación
nueva. La línea 2:

```bash
# INDICE DE COMPROBACIONES (grep por nombre): 4a=headRefName L23 | base=base main L23,30 | owner=AUTORIZAR_MAIN L25,26,39,40 | head=head_pr L45,46,49 | atomico=--match-head-commit L49
```

queda exactamente así:

```bash
# INDICE DE COMPROBACIONES (grep por nombre): 4a=headRefName L28 | base=base main L28,35 | owner=AUTORIZAR_MAIN L30,31,44,45 | head=head_pr L50,51,54 | atomico=--match-head-commit L54 | checks=gate_pr_checks_verdes L41
```

El gate hace `set -uo pipefail` al cargarse; en este script no cambia ningún resultado (no hay `set -e` y ninguna
tubería decide un `if`). Los comentarios nuevos van sin tildes, como los del bloque copiado.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 3 'cmp .superpowers/minimax/mergers-todo-skipped/tests/test-release-main-checks.bats tests/test-release-main-checks.bats && bats tests/test-release-main-checks.bats && shellcheck -x release-main.sh tests/test-release-main-checks.bats && [ "$(grep -n "headRefName\|AUTORIZAR_MAIN\|head_pr\|gate_pr_checks_verdes" release-main.sh | cut -d: -f1 | paste -sd,)" = "2,28,30,31,41,44,45,50,51,54" ]'
```

Salida esperada: exit 0, `1..9` con los 9 en `ok`, `shellcheck` sin salida.

Criterios de aceptación:
- los 9 tests pasan;
- en `release-main.sh` no queda ningún `awk` ni la variable `malos`;
- el informe por repo sigue siendo una línea: `PR #<n> (+<k>) <mergeable> <estado>, checks verdes` o
  `…, checks NO verdes (<motivo del gate sin el prefijo GATE ABORT: >)`, seguido de la flecha de siempre;
- solo se llama a `gh pr merge` cuando `gate_pr_checks_verdes` salió 0 **y** el PR está `MERGEABLE`, con
  `AUTORIZAR_MAIN=1` y `MERGEAR=1` como hoy;
- el resto del script (apertura del release, `AUTORIZAR_MAIN`, lectura del head, `--match-head-commit`) queda igual.

Commit:
`git commit --only -m "fix(release-main): un release sin ningun check aprobado ya no sale verde ni se fusiona a main" -- release-main.sh tests/test-release-main-checks.bats`

Cuerpo, una línea: con todo skipping o con `gh` caído el informe decía «checks no verdes: 0» y `MERGEAR=1` fusionaba
a main; ahora decide `gate_pr_checks_verdes` y el informe dice el motivo.

## Tarea 4: fusionar-desde-develop.sh exige al menos un SUCCESS

No depende de las otras tareas.

Archivos:
- crear `tests/test-fusionar-desde-develop-checks.bats` (modo 644);
- modificar `fusionar-desde-develop.sh`: el comentario del criterio (líneas 11-13), las líneas 55, 58 y 61, y el
  bloque nuevo dentro del `if` de las líneas 68-69.

### Paso 1 (rojo): instalar el test

```bash
cp .superpowers/minimax/mergers-todo-skipped/tests/test-fusionar-desde-develop-checks.bats tests/test-fusionar-desde-develop-checks.bats
chmod 644 tests/test-fusionar-desde-develop-checks.bats
```

Contenido completo de `tests/test-fusionar-desde-develop-checks.bats`:

```bash
#!/usr/bin/env bats
# mergers-todo-skipped: fusionar-desde-develop.sh solo fusiona si el rollup del PR está entero en SUCCESS|SKIPPED
# Y al menos un check propio (no Dependabot) está en SUCCESS. Un CI saltado entero (todo SKIPPED) no probó nada:
# no llama a `gh pr merge`. Tampoco con un cancelado, sin checks, si gh falla, ni si el nombre de un check
# intenta pasar por aprobado.
bats_require_minimum_version 1.5.0

setup() {
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/home"
  : > "$STUB_LOG"
  # El script carga el gate por ruta absoluta fija (la del checkout que corre en el Xeon). La copia bajo prueba
  # carga el gate de ESTE árbol: se prueba el código de la rama, no el instalado.
  SCRIPT="$BATS_TEST_TMPDIR/fusionar-desde-develop.sh"
  sed "s#^GATE=.*#GATE=$BATS_TEST_DIRNAME/../gate-8a51.sh#" "$BATS_TEST_DIRNAME/../fusionar-desde-develop.sh" > "$SCRIPT"
  grep -qxF "GATE=$BATS_TEST_DIRNAME/../gate-8a51.sh" "$SCRIPT"
  # gh falso: registra cada llamada y responde por subcomando; nunca toca la red.
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'STUB'
#!/usr/bin/env bash
printf 'gh %s\n' "$*" >> "$STUB_LOG"
case "${1:-} ${2:-}" in
  "auth token") echo tok-falso; exit 0 ;;
  "pr view") [ -r "$FX/pr" ] && cat "$FX/pr"; exit "$(cat "$FX/rc-pr" 2>/dev/null || echo 0)" ;;
  "pr merge") exit 0 ;;
esac
[ "${1:-}" = api ] || { echo "gh falso: llamada no prevista ($*)" >&2; exit 97; }
ruta=""; for a in "$@"; do case "$a" in repos/*) ruta="$a" ;; esac; done
case "$ruta" in
  */pulls\?state=open*) [[ " $* " == *" --jq "* ]] || echo '[]' ;;
  */pulls/7) echo '{"number":7,"base":{"ref":"develop"},"head":{"sha":"abc123"}}' ;;
  *) echo "gh falso: ruta no prevista ($ruta)" >&2; exit 98 ;;
esac
STUB
  chmod +x "$BATS_TEST_TMPDIR/bin/gh"
  # HOME vacío: el script antepone $HOME/.local/bin y $HOME/bin al PATH y ahí vive el gh de verdad
  export FX STUB_LOG PATH="$BATS_TEST_TMPDIR/bin:$PATH" HOME="$BATS_TEST_TMPDIR/home"
  unset GH_TOKEN GATE_4A_MODO
}

# un_check <nombre> <status> <conclusion> → un CheckRun del statusCheckRollup de `gh pr view`
un_check() {
  jq -cn --arg n "$1" --arg s "$2" --arg c "$3" '{__typename:"CheckRun", name:$n, status:$s, conclusion:$c}'
}
# pr: arma la respuesta de `gh pr view` con los checks que recibe por stdin (uno por línea); rc 0
pr() {
  jq -cs '{state:"OPEN", isDraft:false, baseRefName:"develop", mergeable:"MERGEABLE", headRefOid:"abc123", statusCheckRollup:.}' > "$FX/pr"
  echo 0 > "$FX/rc-pr"
}
# checks <conclusion>...: un check terminado por conclusión (IN_PROGRESS/QUEUED = sin terminar)
checks() {
  local c i=0
  for c in "$@"; do
    i=$((i+1))
    case "$c" in
      IN_PROGRESS|QUEUED) un_check "check-$i" "$c" "" ;;
      *) un_check "check-$i" COMPLETED "$c" ;;
    esac
  done | pr
}
# fusionar: corre fusionar-desde-develop.sh sobre demo#7 con el registro en limpio
fusionar() { : > "$STUB_LOG"; run --separate-stderr bash "$SCRIPT" demo 7; }
# no_fusiona [texto]: NUNCA llamó a `gh pr merge` y no dijo FUSIONADA
no_fusiona() {
  # shellcheck disable=SC2154  # $stderr lo asigna bats con run --separate-stderr
  [ "$status" -eq 0 ] || { echo "rc $status: $stderr"; return 1; }
  if grep -q '^gh pr merge' "$STUB_LOG"; then echo "se llamó a gh pr merge:"; cat "$STUB_LOG"; return 1; fi
  [[ "$output" != *"FUSIONADA"* ]] || { echo "stdout: $output"; return 1; }
  [ -z "${1:-}" ] || [[ "$output" == *"$1"* ]] || { echo "stdout sin '$1': $output"; return 1; }
}
# fusiona: fusionó exactamente una vez, con merge commit y atado al head leído
fusiona() {
  [ "$status" -eq 0 ] || { echo "rc $status: $stderr"; return 1; }
  [ "$(grep -c '^gh pr merge' "$STUB_LOG")" -eq 1 ] || { echo "$output"; cat "$STUB_LOG"; return 1; }
  grep -qxF 'gh pr merge 7 -R muni-graneros/demo --merge --match-head-commit abc123' "$STUB_LOG" || { cat "$STUB_LOG"; return 1; }
  [[ "$output" == *">> FUSIONADA"* ]] || { echo "stdout: $output"; return 1; }
}

@test "test_fusionar_desde_develop_todo_skipped_no_fusiona" {
  checks SKIPPED;                 fusionar; no_fusiona "ningun check aprobado"
  checks SKIPPED SKIPPED SKIPPED; fusionar; no_fusiona "ningun check aprobado"
}

@test "test_fusionar_desde_develop_aprobado_con_skipped_fusiona" {
  checks SUCCESS SKIPPED;         fusionar; fusiona
  checks SKIPPED SUCCESS SKIPPED; fusionar; fusiona
  checks SUCCESS;                 fusionar; fusiona
  [[ "$output" == *"aprobados=1"* ]] || { echo "stdout: $output"; return 1; }
}

@test "test_fusionar_desde_develop_cancelado_no_fusiona" {
  checks CANCELLED;                 fusionar; no_fusiona "NO cumple el criterio estricto"
  checks CANCELLED SKIPPED;         fusionar; no_fusiona
  checks SUCCESS CANCELLED SKIPPED; fusionar; no_fusiona "NO cumple el criterio estricto"
}

@test "test_fusionar_desde_develop_fallido_pendiente_o_neutral_no_fusiona" {
  local c
  for c in FAILURE NEUTRAL TIMED_OUT ACTION_REQUIRED STALE STARTUP_FAILURE IN_PROGRESS QUEUED; do
    checks SUCCESS "$c" SKIPPED; fusionar; no_fusiona || { echo "caso: $c"; return 1; }
  done
  # un estado de commit (StatusContext) no trae status/conclusion: no se da por terminado
  { un_check tests COMPLETED SUCCESS; jq -cn '{__typename:"StatusContext", context:"ci/externo", state:"SUCCESS"}'; } | pr
  fusionar; no_fusiona
}

@test "test_fusionar_desde_develop_sin_checks_o_gh_falla_no_fusiona" {
  # rollup vacío o ausente
  checks; fusionar; no_fusiona
  echo '{"state":"OPEN","isDraft":false,"baseRefName":"develop","mergeable":"MERGEABLE","headRefOid":"abc123","statusCheckRollup":null}' > "$FX/pr"
  fusionar; no_fusiona
  echo '{"state":"OPEN","isDraft":false,"baseRefName":"develop","mergeable":"MERGEABLE","headRefOid":"abc123"}' > "$FX/pr"
  fusionar; no_fusiona
  # gh falla sin imprimir nada (sin red, 403 por límite de API)
  rm -f "$FX/pr"; echo 1 > "$FX/rc-pr"; fusionar; no_fusiona "no se pudo leer la PR"
  # gh imprime algo que no es la PR
  echo 0 > "$FX/rc-pr"; echo 'esto no es json' > "$FX/pr"; fusionar; no_fusiona
  echo '{"message":"API rate limit exceeded"}' > "$FX/pr"; fusionar; no_fusiona
}

@test "test_fusionar_desde_develop_dependabot_no_cuenta_como_aprobado" {
  { un_check tests COMPLETED SKIPPED; un_check Dependabot COMPLETED SUCCESS; } | pr
  fusionar; no_fusiona "ningun check aprobado"
  un_check "Dependabot Updates" COMPLETED SUCCESS | pr
  fusionar; no_fusiona "ningun check aprobado"
  # aquí Dependabot no se excluye de los rojos: su fallo bloquea, como hoy
  { un_check tests COMPLETED SUCCESS; un_check Dependabot COMPLETED FAILURE; } | pr
  fusionar; no_fusiona "NO cumple el criterio estricto"
  { un_check tests COMPLETED SUCCESS; un_check Dependabot COMPLETED SUCCESS; } | pr
  fusionar; fusiona
}

@test "test_fusionar_desde_develop_el_nombre_del_check_no_fabrica_un_aprobado_ni_esconde_un_rojo" {
  # un check fallido cuyo nombre imita los campos «|COMPLETED|SUCCESS» sigue siendo rojo
  { un_check 'x|COMPLETED|SUCCESS' COMPLETED FAILURE; un_check tests COMPLETED SUCCESS; } | pr
  fusionar; no_fusiona "NO cumple el criterio estricto"
  # un nombre con saltos de línea y barras no inyecta cuentas en un CI saltado entero
  { un_check $'x\n9|0|9|0|9' COMPLETED SKIPPED; un_check 'SUCCESS|1|0|1|0|1' COMPLETED SKIPPED; } | pr
  fusionar; no_fusiona "ningun check aprobado"
  # un nombre que no es texto no cuenta como aprobado
  echo '{"state":"OPEN","isDraft":false,"baseRefName":"develop","mergeable":"MERGEABLE","headRefOid":"abc123","statusCheckRollup":[{"name":7,"status":"COMPLETED","conclusion":"SUCCESS"}]}' > "$FX/pr"
  fusionar; no_fusiona
}
```

Qué cubre cada test:
- todo SKIPPED → no fusiona: tests 1 y 7;
- SUCCESS + SKIPPED → fusiona, una vez y atado al head: test 2;
- cancelado → no fusiona (también fallido, pendiente, neutral y un estado de commit): tests 3 y 4;
- rollup vacío o ausente, o `gh` que falla / devuelve algo ilegible → no fusiona: test 5;
- Dependabot no aprueba: test 6; nombre inyectado → no fusiona: test 7.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 4 --rojo 'bats tests/test-fusionar-desde-develop-checks.bats'`
→ `1..7`, exactamente 4 `not ok` (1, 2, 6 y 7). Los tests 3, 4 y 5 son guardas de regresión que ya pasan; el 2 está
en rojo solo porque la línea de cuentas todavía no trae `aprobados=`. Si falla otro o pasan los 7, parar.

### Paso 2 (mínimo)

a) La cuenta que falta. En la línea 55, el programa `jq` (una sola línea, entre comillas simples) arma cuatro cuentas
separadas por `|`. Se le agrega una quinta al final, **dentro de la misma cadena**: los checks `COMPLETED` +
`SUCCESS` cuyo nombre no contiene «Dependabot». La línea 55 queda exactamente así:

```bash
  cuentas=$(echo "$info" | jq -r '"\(.statusCheckRollup|length)|\([.statusCheckRollup[]?|select(.status!="COMPLETED")]|length)|\([.statusCheckRollup[]?|select(.status=="COMPLETED" and (.conclusion=="SUCCESS" or .conclusion=="SKIPPED"))]|length)|\([.statusCheckRollup[]?|select(.status=="COMPLETED" and (.conclusion!="SUCCESS" and .conclusion!="SKIPPED"))]|length)|\([.statusCheckRollup[]?|select(.status=="COMPLETED" and .conclusion=="SUCCESS" and ((.name // "")|contains("Dependabot")|not))]|length)"')
```

b) La línea 58 lee la quinta cuenta:

```bash
  IFS='|' read -r total en_curso buenos malos aprobados <<<"$cuentas"
```

c) La línea 61 la muestra:

```bash
  echo "  cuentas: total=$total buenos=$buenos malos=$malos en_curso=$en_curso aprobados=$aprobados"
```

d) Dentro del `if` del criterio estricto (líneas 68-69), como **primera** instrucción del cuerpo, antes de
`sha=$(echo "$info" | jq -r '.headRefOid')`, se agrega el bloque de cinco líneas. El `if` y la línea de `sha` (que no
cambian) quedan así:

```bash
  if [ "$state" = "OPEN" ] && [ "$draft" = "false" ] && [ "$base" = "develop" ] && [ "$mergeable" = "MERGEABLE" ] \
     && [ "$en_curso" = "0" ] && [ "$malos" = "0" ] && [ "$total" -gt 0 ] && [ "$buenos" = "$total" ]; then
    # verde exige al menos un SUCCESS propio: todo SKIPPED (o solo Dependabot en SUCCESS) no probo nada
    if ! [[ "$aprobados" =~ ^[0-9]+$ ]] || [ "$aprobados" -eq 0 ]; then
      echo "  >> NO se fusiona: ningun check aprobado (todo SKIPPED o solo Dependabot): un CI saltado entero no valida nada (fail-safe)"
      continue
    fi
    sha=$(echo "$info" | jq -r '.headRefOid')
```

Va **dentro** del `if` para que un PR que ya no cumplía (cancelado, cerrado, en curso) siga diciendo «NO cumple el
criterio estricto», como hoy.

e) El comentario del criterio (líneas 11-13):

```bash
# Criterio (unico): OPEN + no draft + base develop + MERGEABLE + TODOS los
# checks en estado terminal SUCCESS o SKIPPED (FAILURE bloquea) + al menos un
# check. Merge con --match-head-commit, sin --admin y sin --delete-branch.
```

pasa a ser

```bash
# Criterio (unico): OPEN + no draft + base develop + MERGEABLE + TODOS los
# checks en estado terminal SUCCESS o SKIPPED (FAILURE bloquea) + al menos un
# check en SUCCESS que no sea de Dependabot (un CI saltado entero, todo SKIPPED,
# no valida nada). Merge con --match-head-commit, sin --admin y sin --delete-branch.
```

Los comentarios van sin tildes, como el resto del archivo. Dependabot **no** se excluye de los rojos en este script
(sigue como hoy): solo deja de contar como aprobado.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 4 'cmp .superpowers/minimax/mergers-todo-skipped/tests/test-fusionar-desde-develop-checks.bats tests/test-fusionar-desde-develop-checks.bats && bats tests/test-fusionar-desde-develop-checks.bats && shellcheck -x -e SC1090,SC2155 fusionar-desde-develop.sh && shellcheck -x tests/test-fusionar-desde-develop-checks.bats'
```

Salida esperada: exit 0, `1..7` con los 7 en `ok`. `SC1090` (línea 6) y `SC2155` (línea 23) son avisos que el archivo
ya tiene en `7ef189c` y quedan fuera de alcance; no puede aparecer ningún otro.

Criterios de aceptación:
- los 7 tests pasan;
- el programa `jq` de la línea 55 sigue en **una** línea y entre comillas simples (ver el comentario de las líneas
  15-19 del script);
- la coherencia del recuento (línea 64) y las demás condiciones del `if` no cambian;
- el mensaje nuevo es `  >> NO se fusiona: ningun check aprobado (todo SKIPPED o solo Dependabot): un CI saltado
  entero no valida nada (fail-safe)`.

Commit:
`git commit --only -m "fix(fusionar-desde-develop): el criterio estricto exige al menos un check en SUCCESS" -- fusionar-desde-develop.sh tests/test-fusionar-desde-develop-checks.bats`

Cuerpo, una línea: con todo el rollup en SKIPPED (o solo Dependabot en SUCCESS) buenos == total y la PR se
fusionaba sin que nada se hubiera probado.

## Tarea 5: tren.sh no da por verde un tren cuyo CI se saltó entero

No depende de las otras tareas.

Archivos:
- crear `tests/test-tren-checks.bats` (modo 644);
- modificar `tren.sh`: `evaluar_checks` y su comentario (líneas 135-144), el caso `verde)` de `esperar_checks`
  (líneas 288-292) y el comentario de las líneas 149-150.

`tren-pruebas.sh` no se toca: sus 32 pruebas tienen que seguir pasando.

### Paso 1 (rojo): instalar el test

```bash
cp .superpowers/minimax/mergers-todo-skipped/tests/test-tren-checks.bats tests/test-tren-checks.bats
chmod 644 tests/test-tren-checks.bats
```

Contenido completo de `tests/test-tren-checks.bats`:

```bash
#!/usr/bin/env bats
# mergers-todo-skipped: el tren solo da una corrida por «verde» (y mergea las PR originales) si los checks de la
# PR del tren están todos en pass|skipping Y al menos uno aprobó. Un CI saltado entero (todo skipping) es
# «saltado»: ni verde ni rojo, el tren aborta y no se mergea nada. Cancelado, sin checks, gh caído o un bucket
# desconocido tampoco son verde.
bats_require_minimum_version 1.5.0

setup() {
  TREN="$BATS_TEST_DIRNAME/../tren.sh"
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/home"
  : > "$STUB_LOG"; echo 0 > "$FX/reloj"; echo 0 > "$FX/vivos"
  export TREN FX STUB_LOG HOME="$BATS_TEST_TMPDIR/home"
  unset TREN_POLL TREN_TOPE_MIN TREN_SIN_CHECKS
}

# evalua <json>: corre evaluar_checks (función pura de tren.sh) sobre la salida de `gh pr checks --json`
# shellcheck disable=SC2016  # el $1 lo expande el bash hijo, no este
evalua() { run --separate-stderr bash -c 'source "$1"; evaluar_checks' _ "$TREN" <<<"$1"; }
# da <estado>: evaluar_checks imprimió exactamente «<estado>\t-»
da() { [ "$output" = "$1"$'\t'"-" ] || { echo "se esperaba '$1', salió: $output"; return 1; }; }

# espera: corre esperar_checks con gh, la API, el reloj y sleep falsos. El reloj avanza 200 s por lectura.
# Imprime el PROBAR_RES final. `gh pr checks` responde $FX/checks; los runs vivos de la rama, $FX/vivos.
# shellcheck disable=SC2016  # todo el guion lo expande el bash hijo
espera() {
  run --separate-stderr bash -c '
    source "$1"; set +e
    sleep() { :; }
    log() { :; }
    date() { local t; t=$(( $(cat "$FX/reloj") + 200 )); echo "$t" > "$FX/reloj"; echo "$t"; }
    gh_m() { printf "gh %s\n" "$*" >> "$STUB_LOG"; if [ "$1 $2" = "pr checks" ] && [ -r "$FX/checks" ]; then cat "$FX/checks"; fi; return "$(cat "$FX/rc-checks" 2>/dev/null || echo 0)"; }
    api() { printf "api %s\n" "$*" >> "$STUB_LOG"; case "$*" in *"| length"*) cat "$FX/vivos" ;; esac; return 0; }
    SLUG=o/r; TREN_TOPE_MIN=30; TREN_SIN_CHECKS=300; PROBAR_RES=""; PROBAR_LINK=""
    esperar_checks 9 tren/x
    printf "%s\n" "$PROBAR_RES"' _ "$TREN"
}
# termina <res>: esperar_checks dejó PROBAR_RES=<res>
termina() {
  # shellcheck disable=SC2154  # $stderr lo asigna bats con run --separate-stderr
  [ "$status" -eq 0 ] || { echo "rc $status: $stderr"; return 1; }
  [ "$output" = "$1" ] || { echo "se esperaba PROBAR_RES=$1, salió: $output"; return 1; }
}
checks() { echo 0 > "$FX/reloj"; printf '%s\n' "$1" > "$FX/checks"; }

@test "test_tren_evaluar_checks_todo_skipping_no_es_verde" {
  evalua '[{"name":"A","bucket":"skipping","link":"x"}]';                                         da saltado
  evalua '[{"name":"A","bucket":"skipping","link":"x"},{"name":"B","bucket":"skipping","link":"y"}]'; da saltado
}

@test "test_tren_evaluar_checks_aprobado_con_skipping_es_verde" {
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"skipping","link":"y"}]'; da verde
  evalua '[{"name":"A","bucket":"pass","link":"x"}]';                                             da verde
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"Dependabot","bucket":"fail","link":"d"}]'; da verde
}

@test "test_tren_evaluar_checks_cancelado_rojo_y_pendiente_no_son_verde" {
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"cancel","link":"z"}]'
  [ "$output" = "cancelado"$'\t'"z" ]
  evalua '[{"name":"A","bucket":"skipping","link":"x"},{"name":"B","bucket":"cancel","link":"z"}]'
  [ "$output" = "cancelado"$'\t'"z" ]
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"fail","link":"f"}]'
  [ "$output" = "rojo"$'\t'"f" ]
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"pending","link":"y"}]'; da pendiente
}

@test "test_tren_evaluar_checks_bucket_desconocido_no_es_verde" {
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"neutral","link":"y"}]'; da desconocido
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":null,"link":"y"}]';      da desconocido
  evalua '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","link":"y"}]';                    da desconocido
  evalua '[{"name":"A","bucket":"PASS","link":"x"}]';                                            da desconocido
}

@test "test_tren_evaluar_checks_vacio_o_ilegible_no_es_verde" {
  evalua '[]'; da vacio
  evalua '[{"name":"Dependabot","bucket":"pass","link":"x"}]'; da vacio
  # lo que no es la lista esperada no produce ningún veredicto
  evalua '{"message":"API rate limit exceeded"}'; [ "$output" != "verde"$'\t'"-" ]
  evalua 'esto no es json';                       [ -z "$output" ]
  evalua '[1,2]';                                 [ -z "$output" ]
}

@test "test_tren_evaluar_checks_dependabot_no_cuenta_como_aprobado" {
  evalua '[{"name":"tests","bucket":"skipping","link":"x"},{"name":"Dependabot","bucket":"pass","link":"d"}]'; da saltado
  evalua '[{"name":"tests","bucket":"skipping","link":"x"},{"name":"Dependabot Updates","bucket":"pass","link":"d"}]'; da saltado
}

@test "test_tren_evaluar_checks_el_nombre_del_check_no_fabrica_un_aprobado_ni_esconde_un_rojo" {
  # un check fallido cuyo nombre imita un veredicto sigue siendo rojo
  evalua '[{"name":"verde\t-","bucket":"fail","link":"f"},{"name":"tests","bucket":"pass","link":"x"}]'
  [ "$output" = "rojo"$'\t'"f" ]
  # un nombre con salto de línea no inyecta un veredicto en un CI saltado entero
  evalua '[{"name":"x\nverde\t-","bucket":"skipping","link":"x"}]'; da saltado
  evalua '[{"name":"pass","bucket":"skipping","link":"pass"}]';     da saltado
}

@test "test_tren_esperar_checks_todo_skipping_aborta_sin_verde" {
  checks '[{"name":"A","bucket":"skipping","link":"x"},{"name":"B","bucket":"skipping","link":"y"}]'
  espera; termina saltado
}

@test "test_tren_esperar_checks_aprobado_con_skipping_es_verde" {
  checks '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"skipping","link":"y"}]'
  espera; termina verde
}

@test "test_tren_esperar_checks_cancelado_no_es_verde" {
  checks '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"cancel","link":"z"}]'
  espera; termina cancelado
}

@test "test_tren_esperar_checks_sin_checks_o_gh_falla_no_es_verde" {
  # lista vacía
  checks '[]'; espera; termina sin-checks
  # gh falla sin imprimir nada
  echo 0 > "$FX/reloj"; rm -f "$FX/checks"; echo 1 > "$FX/rc-checks"; espera; termina sin-checks
  # gh imprime algo que no es la lista: nunca hay veredicto y se corta por el tope de tiempo
  echo 0 > "$FX/rc-checks"; checks '{"message":"API rate limit exceeded"}'; espera; termina tope
  # bucket desconocido: se corta de inmediato, sin verde
  checks '[{"name":"A","bucket":"pass","link":"x"},{"name":"B","bucket":"neutral","link":"y"}]'; espera; termina desconocido
}

@test "test_tren_esperar_checks_saltado_espera_a_que_no_queden_runs_vivos" {
  # con runs vivos en la rama, «saltado» todavía no es definitivo: sigue esperando hasta el tope
  echo 2 > "$FX/vivos"
  checks '[{"name":"A","bucket":"skipping","link":"x"}]'
  espera; termina tope
}

@test "test_tren_resolver_aborta_si_el_tren_termina_saltado" {
  # resolver trata «saltado» como cualquier resultado que no es verde ni rojo: ABORTAR=1 y nada sano
  # shellcheck disable=SC2016  # el guion lo expande el bash hijo
  run --separate-stderr bash -c '
    source "$1"; set +e
    falso() { PROBAR_OK="$*"; PROBAR_RES=saltado; PROBAR_LINK="-"; }
    PROBAR_FN=falso; resolver 0 1 2 3
    printf "%s / %s / %s\n" "$ABORTAR" "$ABORTO_MOTIVO" "$RESUELTO"' _ "$TREN"
  [ "$status" -eq 0 ]
  [ "$output" = "1 / saltado / " ] || { echo "$output"; return 1; }
}
```

Qué cubre cada test:
- todo skipping → no es verde (`saltado`, el tren aborta): tests 1, 8, 12 y 13;
- pass + skipping → verde: tests 2 y 9;
- cancelado → no es verde (también rojo, pendiente y bucket desconocido): tests 3, 4 y 10;
- lista vacía, `gh` que falla o respuesta ilegible → no es verde: tests 5 y 11;
- Dependabot no aprueba: test 6; nombre inyectado → no es verde: test 7.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 5 --rojo 'bats tests/test-tren-checks.bats'`
→ `1..13`, exactamente 6 `not ok` (1, 4, 6, 7, 8 y 11). Los demás son guardas de regresión que ya pasan. Si falla otro
o pasan los 13, parar.

### Paso 2 (mínimo)

a) `evaluar_checks` y su comentario. Reemplazar las líneas 135-144:

```bash
# Resume `gh pr checks --json name,bucket,link`. Salida: <estado>\t<enlace>, estado en
# vacio | rojo | pendiente | cancelado | verde. Ignora el check «Dependabot».
evaluar_checks() {
  jq -r '[.[] | select(.name != "Dependabot")] as $c
    | if ($c | length) == 0 then "vacio\t-"
      elif any($c[]; .bucket == "fail") then "rojo\t\([$c[] | select(.bucket == "fail")][0].link // "-")"
      elif any($c[]; .bucket == "pending") then "pendiente\t-"
      elif any($c[]; .bucket == "cancel") then "cancelado\t\([$c[] | select(.bucket == "cancel")][0].link // "-")"
      else "verde\t-" end'
}
```

por:

```bash
# Resume `gh pr checks --json name,bucket,link`. Salida: <estado>\t<enlace>, estado en
# vacio | rojo | pendiente | cancelado | desconocido | saltado | verde. Ignora el check «Dependabot».
# verde = todos en pass|skipping Y al menos uno en pass (sin «Dependabot» en el nombre): un CI
# saltado entero (todo skipping) no probó nada y es «saltado»; un bucket que no se conoce, «desconocido».
evaluar_checks() {
  jq -r '[.[] | select(.name != "Dependabot")] as $c
    | if ($c | length) == 0 then "vacio\t-"
      elif any($c[]; .bucket == "fail") then "rojo\t\([$c[] | select(.bucket == "fail")][0].link // "-")"
      elif any($c[]; .bucket == "pending") then "pendiente\t-"
      elif any($c[]; .bucket == "cancel") then "cancelado\t\([$c[] | select(.bucket == "cancel")][0].link // "-")"
      elif any($c[]; .bucket != "pass" and .bucket != "skipping") then "desconocido\t-"
      elif any($c[]; .bucket == "pass" and ((.name // "") | tostring | contains("Dependabot") | not)) | not then "saltado\t-"
      else "verde\t-" end'
}
```

(dos líneas de comentario más y dos ramas `elif` nuevas antes del `else "verde\t-" end'`; lo demás, igual.)

b) `esperar_checks`. Reemplazar el caso `verde)` (líneas 288-292 antes del paso a):

```bash
      verde)
        # Un workflow que tarda en registrarse no tiene check todavía: verde sólo si además no
        # queda ningún run vivo en la rama y pasaron 2 min desde la apertura.
        vivos="$(api "repos/${SLUG}/actions/runs?branch=${rama}&per_page=50" --jq '[.workflow_runs[] | select(.status != "completed")] | length' 2>/dev/null || echo 1)"
        if [[ "$vivos" == 0 ]] && (( ahora - inicio >= 120 )); then PROBAR_RES=verde; PROBAR_LINK="-"; return 0; fi ;;
```

por:

```bash
      desconocido) PROBAR_RES="desconocido"; PROBAR_LINK="-"; return 0 ;;
      verde|saltado)
        # Un workflow que tarda en registrarse no tiene check todavía: el veredicto sólo vale si
        # además no queda ningún run vivo en la rama y pasaron 2 min desde la apertura. «saltado»
        # (ningún check aprobó) no es verde ni rojo: aborta el tren y no se mergea nada.
        vivos="$(api "repos/${SLUG}/actions/runs?branch=${rama}&per_page=50" --jq '[.workflow_runs[] | select(.status != "completed")] | length' 2>/dev/null || echo 1)"
        if [[ "$vivos" == 0 ]] && (( ahora - inicio >= 120 )); then PROBAR_RES="$est"; PROBAR_LINK="-"; return 0; fi ;;
```

`PROBAR_RES="$est"` deja `verde` o `saltado` según lo que dijo `evaluar_checks`. Los casos `rojo`, `vacio` y
`cancelado` y el tope de tiempo no cambian. `resolver` y `principal` no se tocan: ya abortan con cualquier resultado
que no sea `verde` ni `rojo`.

c) El comentario de la bisección (líneas 149-150 antes del paso a):

```bash
# combinación) y CONFLICTIVAS. Si una prueba no da verde ni rojo (tope de tiempo, sin checks,
# cancelado, seco) pone ABORTAR=1 y para todo: no es culpa de ninguna PR.
```

pasa a ser

```bash
# combinación) y CONFLICTIVAS. Si una prueba no da verde ni rojo (tope de tiempo, sin checks,
# cancelado, saltado, desconocido, seco) pone ABORTAR=1 y para todo: no es culpa de ninguna PR.
```

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped 5 'cmp .superpowers/minimax/mergers-todo-skipped/tests/test-tren-checks.bats tests/test-tren-checks.bats && bats tests/test-tren-checks.bats && bash tren-pruebas.sh && shellcheck -x tren.sh tren-pruebas.sh tests/test-tren-checks.bats'
```

Salida esperada: exit 0, `1..13` con los 13 en `ok`, `32/32 pruebas en verde`, `shellcheck` sin salida.

Criterios de aceptación:
- los 13 tests pasan y `tren-pruebas.sh` sigue en 32/32 sin haberse modificado;
- `evaluar_checks` sigue siendo una función pura (lee stdin, imprime `<estado>\t<enlace>`);
- `seleccionar`, `resolver`, `mergear` y `principal` quedan byte a byte como están.

Commit:
`git commit --only -m "fix(tren): un tren cuyo CI se salto entero ya no cuenta como verde" -- tren.sh tests/test-tren-checks.bats`

Cuerpo, una línea: evaluar_checks daba verde con todo skipping (y con cualquier bucket desconocido) y el tren mergeaba
las PR originales sin haber probado nada; ahora es «saltado» y aborta.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped final 'set -o pipefail; d=.superpowers/minimax/mergers-todo-skipped; s="$(mktemp)"; trap "rm -f \"$s\"" EXIT; for t in test-gate-8a51-pr-checks test-merge-verdes-checks test-release-main-checks test-fusionar-desde-develop-checks test-tren-checks; do cmp "$d/tests/$t.bats" "tests/$t.bats" || exit 1; done; bats tests/test-gate-8a51-pr-checks.bats tests/test-merge-verdes-checks.bats tests/test-release-main-checks.bats tests/test-fusionar-desde-develop-checks.bats tests/test-tren-checks.bats tests/test-gate-8a51-checks.bats tests/test-merge-gated-checks.bats && bash tren-pruebas.sh && shellcheck -x gate-8a51.sh release-main.sh tren.sh tren-pruebas.sh tests/test-gate-8a51-pr-checks.bats tests/test-merge-verdes-checks.bats tests/test-release-main-checks.bats tests/test-fusionar-desde-develop-checks.bats tests/test-tren-checks.bats && shellcheck -x -e SC1090 merge-verdes.sh && shellcheck -x -e SC1090,SC2155 fusionar-desde-develop.sh && { ~/bin/carga-segura final-mergers-todo-skipped -- bats tests/ > "$s" 2>&1 || true; } && grep -qx "1\.\.183" "$s" && [ "$(grep -cE "^(ok|not ok) " "$s")" -eq 183 ] && fuera="$( { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | LC_ALL=C comm -23 - "$d/linea-base-rojos.txt")" && { [ -z "$fuera" ] || { echo "ROJOS FUERA DE LA LINEA BASE:"; echo "$fuera"; exit 1; }; } && echo "suite completa: $(grep -c "^ok " "$s") ok, $(grep -c "^not ok " "$s") not ok (todos en la linea base)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped final '~/bin/carga-segura rtf-mergers-todo-skipped -- red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mergers-todo-skipped final '~/bin/carga-segura upd-mergers-todo-skipped -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: los tres con exit 0. El primero termina con la línea
`suite completa: <N> ok, <M> not ok (todos en la linea base)`.

Sobre la suite completa (`bats tests/`): en `7ef189c` son 136 tests; con los 47 nuevos, **183**. La suite ya trae rojos
ajenos a este cambio: `.superpowers/minimax/mergers-todo-skipped/linea-base-rojos.txt` lista los 42 nombres conocidos
(los mismos del carril anterior; medidos de nuevo sobre `7ef189c` salieron 40, porque dos de ellos, de
`tests/test-aislamiento.bats`, cuentan procesos qemu del equipo y dependen de qué más esté corriendo). Por eso la
comprobación **no** exige «exactamente la línea base»: exige que la suite haya corrido entera (183 resultados) y que
**ningún rojo esté fuera de la línea base**. Un rojo de la lista que hoy salga verde no es un fallo.
`linea-base-rojos.txt` lo dejó el arquitecto: no se edita.

`git diff --stat 7ef189c -- . ':!.superpowers'` tiene que mostrar solo diez archivos: `gate-8a51.sh`,
`merge-verdes.sh`, `release-main.sh`, `fusionar-desde-develop.sh`, `tren.sh` y los cinco `.bats` nuevos.

`verificacion.txt` y los `revision-*.md` de `.superpowers/minimax/mergers-todo-skipped/` **no se versionan**: los
commits de cada tarea llevan `--only -- <rutas>` con exactamente los archivos que nombra la tarea.

## Fuera de alcance

- Cualquier archivo que no sea los diez de arriba. En particular `gate_checks_verdes` y `merge-gated.sh` (carril
  anterior), `tren-pruebas.sh`, `paso-cve.sh` y `cved-merge-release.sh`.
- Los archivos de `.superpowers/minimax/mergers-todo-skipped/` (plan, `tests/`, `linea-base-rojos.txt`): no se editan.
- La exclusión por nombre del check «Dependabot» de los rojos en `merge-verdes.sh`, `release-main.sh` y `tren.sh`, y
  que `fusionar-desde-develop.sh` no lo excluya: se conservan.
- `seleccionar` de `tren.sh` (elige qué PR entran al tren mirando su rollup; no decide ningún merge) y la decisión de
  que `CANCELLED` no saque una PR del tren.
- Que `merge-verdes.sh:40-42` y `fusionar-desde-develop.sh` llamen a las guardas del gate sin pasarles
  `GH_TOKEN="$T"` de forma explícita (dependen del `GH_TOKEN` exportado o del entorno): es anterior y falla cerrado.
- Que `release-main.sh` lea el head (`head_pr`) después de mirar los checks: `gh pr checks` no deja atar el resultado
  a un sha. Es anterior a este cambio; se anota para otro carril.
- Los avisos `SC1090` y `SC2155` que `merge-verdes.sh` y `fusionar-desde-develop.sh` ya tienen.
- La ruta fija `GATE=/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh`: los scripts siguen cargando el gate del checkout
  que corre en el Xeon. Hasta que esta rama se despliegue allí, ese gate no tiene `gate_pr_checks_verdes`; desplegar
  (los cinco scripts **juntos**, nunca `merge-verdes.sh` o `release-main.sh` sin el gate nuevo) no es parte de este
  plan y lo decide César.
- `~/Dev/scripts/ci-xeon-personal/`, los `produccion-2026-10-1*.sh` del repo `scripts` y cualquier otra copia de estos
  motores fuera de este repo.
- Los archivos de la skill `minimax-con-arquitecto-claude` y de `~/.local/share/arquitecto-carriles`.
- Push, PR, CI, tags y cualquier llamada real a GitHub (los tests usan un `gh` falso con `HOME` vacío; nunca
  `gh auth switch`).
- Arreglar los rojos preexistentes de `linea-base-rojos.txt`.

PLAN_LISTO
