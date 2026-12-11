# Plan: gates-todo-skipped

Rama `bugfix/gates-todo-skipped` del repo `ci-xeon` (cuenta personal `buguenocesar92`), creada desde
`rescate/ci-xeon-vivo-20261128` (`83043ce`), que es byte a byte lo que hoy corre en el Xeon. Worktree
`/home/cesar/ai-worktrees/ci-xeon-gate-skipped`. Todo queda local: sin push, sin PR, sin CI, sin instalar ni
reiniciar nada en el equipo.

Bug: las dos guardas de «CI verde» de este repo dan el head por verde cuando **todos** los check-runs terminaron
`skipped`. Un PR cuyo CI se salta entero (p. ej. un workflow con `if:` que excluye a dependabot) pasa la guarda sin
que nada se haya probado, y `merge-gated.sh` llega a ejecutar `gh pr merge`. Las guardas tienen que fallar cerrado:
verde exige **al menos un check aprobado** (`completed`/`success`); los `skipped` pueden acompañarlo; cancelado,
pendiente, fallido, neutral o sin checks nunca es verde.

Es el mismo arreglo ya construido y aprobado en el repo `scripts` (rama `bugfix/gate-8a51-todo-skipped`, commit
`410699a`) sobre una copia de `gate-8a51.sh` idéntica a la de este repo (blob `028d747`). Aquí se porta a la copia
que de verdad cargan los motores y se extiende a `merge-gated.sh`, que duplica el mismo cálculo.

El arreglo y los tests se prototiparon fuera del repo (copias de los dos scripts en el scratchpad de la sesión): con
el código de referencia de abajo las dos suites nuevas dan **21 ok** (11 + 10) y `shellcheck -x` sale 0. Rojo
comprobado sin el arreglo: en `gate-8a51.sh` **6 de 11 fallan** (1, 6, 7, 8, 9 y 10) y en `merge-gated.sh` **5 de 10
fallan** (1, 6, 7, 8 y 9); los demás son guardas de regresión que ya pasan y tienen que seguir pasando. Los tests son
el contrato y el código de referencia la implementación validada: **transcribir, no rediseñar**.

## Diagnóstico

Qué copia corre de verdad:

- Los motores de fusión cargan el gate por ruta absoluta fija `/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh`:
  `paso-cve.sh:13`, `cved-merge-release.sh:14`, `merge-verdes.sh:5` y `fusionar-desde-develop.sh:4`. Esa ruta es
  el checkout principal de este repo (rama `rescate/ci-xeon-vivo-20261128`), no el `gate-8a51.sh` de la raíz del
  repo `scripts`. Llaman a `gate_checks_verdes` `paso-cve.sh:23` y `cved-merge-release.sh:41`.
- `merge-gated.sh` no carga el gate: repite el cálculo en línea (`merge-gated.sh:107-109` explica por qué: es
  multi-ámbito y el gate es solo municipal).

`gate-8a51.sh`:

- `gate_checks_verdes` (`gate-8a51.sh:80-95`) lee los check-runs del sha con `gate_api … --paginate`
  (`gate-8a51.sh:82`), se queda con la corrida más nueva de cada nombre y la vuelca a texto, una línea
  `nombre|status|conclusion` por check (`gate-8a51.sh:83`).
- **La causa** está en `gate-8a51.sh:89-94`: solo se cuentan los «malos» (no `completed`, o conclusión distinta de
  `success`/`skipped`, con los «Dependabot» excluidos) y, si no hay ninguno, `return 0` (`gate-8a51.sh:94`). Nada
  comprueba que algún check haya aprobado: una lista donde todo es `skipped` tiene cero malos y sale verde. La única
  defensa, `gate-8a51.sh:85-88`, cubre solo la lista vacía.
- Agravante, misma línea `gate-8a51.sh:89`: los «Dependabot» se sacan del cálculo, así que un CI saltado entero más
  un check «Dependabot» en `success`, o un head que solo tiene el check «Dependabot», también da verde.
- Segundo hueco en el mismo cálculo (`gate-8a51.sh:83` + `gate-8a51.sh:89`): el nombre del check es dato ajeno y se
  mezcla con los campos en un texto separado por `|` y por saltos de línea que después parte `awk`. Un check
  **fallido** llamado `x|completed|success` produce la línea `x|completed|success|completed|failure`, que `awk` lee
  como aprobada: hoy da rc 0 con un rojo delante. Un nombre con salto de línea inyecta una fila entera. Por eso la
  cuenta pasa a hacerse dentro de `jq`, sobre los campos reales.
- El contrato del encabezado documenta el comportamiento defectuoso: `gate-8a51.sh:28-29`.

`merge-gated.sh`:

- El paso (3) (`merge-gated.sh:92-99`) lee los check-runs del head (`merge-gated.sh:94`), los vuelca al mismo texto
  `nombre|status|conclusion` (`merge-gated.sh:95`) y solo cuenta «malos» con el mismo `awk`
  (`merge-gated.sh:98-99`). La única defensa es la lista vacía (`merge-gated.sh:97`). Mismos dos huecos: todo
  `skipped` (o `skipped` + «Dependabot») pasa, y un nombre `x|completed|success` esconde un rojo.
- Diferencia con el gate que **no** se cambia: aquí no se agrupa por nombre (cada check-run cuenta, también las
  corridas viejas de un check re-ejecutado). Es más estricto y se conserva.
- `CHECKS` (`merge-gated.sh:36`, `:96-99`) deja de usarse con el arreglo; su declaración se quita para que
  `shellcheck` no la marque.
- El índice de la línea 2 (`merge-gated.sh:2`) cita números de línea (`L114`, `L67`, `L131`) que se corren con el
  cambio y hay que actualizar.

Reproducción (prototipo en el scratchpad, scripts sin tocar y un `gh` falso que devuelve el fixture):

- `gate_checks_verdes demo abc123` con los check-runs `[skipped]` o `[skipped, skipped, skipped]` sale **0** sin
  escribir nada. Lo mismo con `[tests skipped, Dependabot success]`, con el mismo check re-ejecutado (`success` y
  después `skipped`) y con dos páginas todas `skipped`. Con `[x|completed|success → failure, tests success]`
  también sale 0.
- `merge-gated.sh o/r 7` con los check-runs `[skipped]` imprime `GATE OK … checks verdes` y **ejecuta**
  `gh pr merge 7 -R o/r --merge --match-head-commit abc123` (rc 0). Igual con `[tests skipped, Dependabot success]`
  y con `[x|completed|success → failure, tests success]`.

Lo que ya está bien y no cambia: lectura fallida o vacía bloquea; sin check-runs bloquea; `cancelled`, `failure`,
`neutral`, `timed_out`, `action_required`, `stale` o sin terminar bloquean; un `success` junto a `skipped` es verde.

### Decisión de diseño

- En `gate_checks_verdes`, un CI saltado entero sale con **rc 2** («no verificable»), el mismo código que ya usa
  «no tiene check-runs». rc 1 queda para «hay algo que no es verde». Los dos bloquean a los llamadores
  (`paso-cve.sh:23` usa `||`, `cved-merge-release.sh:41` usa `if`). En `merge-gated.sh` todo aborto es `fail`
  (exit 1), como hoy.
- Orden de precedencia en los dos: sin check-runs, algún malo, ningún aprobado, verde. Así un `cancelled` junto a
  `skipped` sigue diciendo «checks no verdes», que es el mensaje más útil.
- «Aprobado» es un check-run `completed` + `success` que no sea «Dependabot». La exclusión de «Dependabot» se
  conserva tal cual (por subcadena en el nombre); solo deja de poder volver verde un CI saltado.
- `jq` devuelve una sola fila TSV con tres cuentas (total, malos, aprobados) y el detalle de hasta 4 malos para el
  mensaje. `@tsv` escapa tabuladores y saltos de línea, y los caracteres de control del detalle se cambian por
  espacios: el nombre de un check no puede fabricar campos ni líneas. Si alguna cuenta no es un número, se bloquea.
- Los mensajes existentes se conservan letra por letra; se agrega uno por script («ningun check aprobado…»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es agregar una cuenta y una condición a dos bloques de 15
  líneas y mover el cálculo de `awk` a `jq`. Extraer el cálculo a una función compartida entre `gate-8a51.sh` y
  `merge-gated.sh` cambiaría la decisión ya tomada y documentada en `merge-gated.sh:107-109` (el gate es solo
  municipal); un Strategy o un Template Method para dos llamadores sería patternitis.

## Tarea 1: un CI saltado entero no es verde en gate_checks_verdes

Archivos:
- crear `tests/test-gate-8a51-checks.bats` (contenido completo abajo, transcribir tal cual), modo 644 como los
  demás `.bats` de `tests/`;
- modificar `gate-8a51.sh`: solo el cuerpo de `gate_checks_verdes` (líneas 80-95) y su contrato en el encabezado
  (líneas 28-29).

No se toca ningún otro archivo.

### Paso 1 (rojo): crear el test

`tests/test-gate-8a51-checks.bats`:

```bash
#!/usr/bin/env bats
# gates-todo-skipped: gate_checks_verdes solo da verde (rc 0) si al menos un check-run del head aprobó
# (completed/success). Un CI que se saltó entero (todo skipped) no probó nada: rc 2, igual que no tener checks.
# Cancelado, pendiente, fallido o neutral nunca es verde (rc 1). El nombre de un check es dato hostil: no puede
# fabricar un aprobado ni esconder un rojo.
bats_require_minimum_version 1.5.0

setup() {
  GATE="$BATS_TEST_DIRNAME/../gate-8a51.sh"
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/bin"
  : > "$STUB_LOG"
  # gh falso: registra la llamada y responde con el cuerpo y el rc del fixture; nunca toca la red
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'STUB'
#!/usr/bin/env bash
printf 'gh %s\n' "$*" >> "$STUB_LOG"
[ "${1:-}" = api ] || { echo "gh falso: solo api ($*)" >&2; exit 97; }
[ -r "$FX/cuerpo" ] && cat "$FX/cuerpo"
exit "$(cat "$FX/rc" 2>/dev/null || echo 0)"
STUB
  chmod +x "$BATS_TEST_TMPDIR/bin/gh"
  export FX STUB_LOG PATH="$BATS_TEST_TMPDIR/bin:$PATH" GH_TOKEN=tok-falso
}

# un_check <nombre> <status> <conclusion|null> [started_at] → objeto JSON de un check-run
un_check() {
  jq -cn --arg n "$1" --arg s "$2" --arg c "$3" --arg t "${4:-2026-11-20T10:00:00Z}" \
    '{name:$n, status:$s, conclusion:(if $c=="null" then null else $c end), started_at:$t}'
}
# pagina <conclusion>...: una página de la API con un check por conclusión (in_progress/queued = sin terminar)
pagina() {
  local c i=0
  for c in "$@"; do
    i=$((i+1))
    case "$c" in
      in_progress|queued) un_check "check-$i" "$c" null ;;
      *) un_check "check-$i" completed "$c" ;;
    esac
  done | jq -cs '{total_count:length, check_runs:.}'
}
# checks <conclusion>...: la API responde una sola página con esos checks
checks() { pagina "$@" > "$FX/cuerpo"; }
# cuerpo: arma una página con los check-runs que recibe por stdin (uno por línea, de un_check)
cuerpo() { jq -cs '{check_runs:.}' > "$FX/cuerpo"; }
# gate: corre gate_checks_verdes en un bash aparte (el gate hace set -u/pipefail al cargarse)
# shellcheck disable=SC2016  # el $1 lo expande el bash hijo, no este
gate() { run --separate-stderr bash -c '. "$1"; gate_checks_verdes demo abc123' _ "$GATE"; }
# sale <rc> [texto en stderr]
sale() {
  # shellcheck disable=SC2154  # $stderr lo asigna bats con run --separate-stderr
  [ "$status" -eq "$1" ] || { echo "rc $status, se esperaba $1: $stderr"; return 1; }
  [ -z "$output" ] || { echo "stdout inesperado: $output"; return 1; }
  [ -z "${2:-}" ] || [[ "$stderr" == *"$2"* ]] || { echo "stderr sin '$2': $stderr"; return 1; }
}

@test "test_gate_8a51_todo_skipped_no_es_verde" {
  checks skipped;                 gate; sale 2 "ningun check aprobado"
  checks skipped skipped skipped; gate; sale 2 "ningun check aprobado"
}

@test "test_gate_8a51_aprobado_con_skipped_es_verde" {
  checks success skipped;         gate; sale 0
  checks skipped success skipped; gate; sale 0
  checks success;                 gate; sale 0
  [ -z "$stderr" ]
}

@test "test_gate_8a51_cancelado_nunca_es_verde" {
  checks cancelled;                 gate; sale 1 "checks no verdes"
  checks cancelled skipped;         gate; sale 1 "checks no verdes"
  checks success cancelled skipped; gate; sale 1 "checks no verdes"
}

@test "test_gate_8a51_fallido_pendiente_o_neutral_nunca_es_verde" {
  local c
  for c in failure neutral timed_out action_required stale in_progress queued; do
    checks success "$c" skipped; gate; sale 1 "checks no verdes" || { echo "caso: $c"; return 1; }
    checks "$c" skipped;         gate; sale 1 "checks no verdes" || { echo "caso: $c + skipped"; return 1; }
  done
}

@test "test_gate_8a51_lista_vacia_no_es_verde" {
  checks;                                        gate; sale 2 "no tiene check-runs"
  echo '{"message":"Not Found"}' > "$FX/cuerpo"; gate; sale 2 "no tiene check-runs"
}

@test "test_gate_8a51_dependabot_no_cuenta_como_aprobado" {
  # el check «Dependabot» se excluye del cálculo: su success no vuelve verde un CI saltado entero
  { un_check tests completed skipped; un_check Dependabot completed success; } | cuerpo
  gate; sale 2 "ningun check aprobado"
  un_check Dependabot completed success | cuerpo
  gate; sale 2 "ningun check aprobado"
  # y sigue sin contar como rojo: con un aprobado real al lado, es verde
  { un_check tests completed success; un_check Dependabot completed failure; } | cuerpo
  gate; sale 0
}

@test "test_gate_8a51_la_corrida_mas_nueva_de_cada_check_manda" {
  # pasó y después se re-ejecutó saltado: lo vigente es skipped, no hay nada aprobado
  { un_check tests completed success 2026-11-20T10:00:00Z; un_check tests completed skipped 2026-11-20T11:00:00Z; } | cuerpo
  gate; sale 2 "ningun check aprobado"
  { un_check tests completed skipped 2026-11-20T10:00:00Z; un_check tests completed success 2026-11-20T11:00:00Z; } | cuerpo
  gate; sale 0
}

@test "test_gate_8a51_cuenta_todas_las_paginas" {
  # gh api --paginate concatena un documento JSON por página
  { pagina skipped skipped; un_check otro completed success | jq -cs '{check_runs:.}'; } > "$FX/cuerpo"
  gate; sale 0
  { pagina skipped skipped; un_check otro completed skipped | jq -cs '{check_runs:.}'; } > "$FX/cuerpo"
  gate; sale 2 "ningun check aprobado"
  { pagina success skipped; un_check otro completed failure | jq -cs '{check_runs:.}'; } > "$FX/cuerpo"
  gate; sale 1 "checks no verdes"
}

@test "test_gate_8a51_el_nombre_del_check_no_fabrica_un_aprobado_ni_esconde_un_rojo" {
  # un check fallido cuyo nombre imita los campos «|completed|success» sigue siendo rojo
  { un_check 'x|completed|success' completed failure; un_check tests completed success; } | cuerpo
  gate; sale 1 "checks no verdes"
  # un nombre con salto de línea no inyecta una fila aprobada
  { un_check $'Dependabot\nfalso|completed|success|x' completed failure; un_check tests completed skipped; } | cuerpo
  gate; sale 2 "ningun check aprobado"
  # el aborto cabe en una línea aunque el nombre traiga saltos y tabuladores
  { un_check $'feo\n\tnombre' completed failure; un_check tests completed success; } | cuerpo
  gate; sale 1 "checks no verdes"
  [ "$(printf '%s\n' "$stderr" | wc -l)" -eq 1 ] || { echo "$stderr"; return 1; }
}

@test "test_gate_8a51_lectura_fallida_o_ilegible_no_es_verde" {
  pagina success > "$FX/cuerpo"; echo 1 > "$FX/rc"
  gate; sale 2 "fallo la lectura"
  echo 0 > "$FX/rc"; : > "$FX/cuerpo"
  gate; sale 2 "respuesta vacia"
  echo 'esto no es json' > "$FX/cuerpo"
  gate; sale 2 "no parseables"
  echo '[1,2]' > "$FX/cuerpo"
  gate; sale 2 "no parseables"
  echo '{"check_runs":[{"name":7,"status":"completed","conclusion":"success"}]}' > "$FX/cuerpo"
  gate; sale 2 "no parseables"
}

@test "test_gate_8a51_consulta_los_check_runs_del_sha_paginados" {
  checks success; gate; sale 0
  grep -qxF 'gh api --paginate repos/muni-graneros/demo/commits/abc123/check-runs?per_page=100' "$STUB_LOG" \
    || { cat "$STUB_LOG"; return 1; }
  [ "$(wc -l < "$STUB_LOG")" -eq 1 ]
}
```

Qué cubre cada test (criterios de aceptación):
- todo skipped → no verde (rc 2): tests 1, 6, 7 y 8;
- aprobado + skipped → verde (rc 0): tests 2, 7 y 8;
- cancelado → no verde (rc 1), también fallido, pendiente y neutral: tests 3 y 4;
- lista vacía → no verde (rc 2): test 5;
- nombre inyectado (`x|completed|success`, saltos de línea) → no verde: test 9; lectura fallida o ilegible: test 10.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gates-todo-skipped 1 --rojo 'bats tests/test-gate-8a51-checks.bats'`
→ `1..11`, exactamente 6 `not ok` (1, 6, 7, 8, 9 y 10). Si falla otro o pasan los 11, parar: el test no se
transcribió bien o la base no es `83043ce`.

### Paso 2 (mínimo): corregir `gate_checks_verdes`

En `gate-8a51.sh`, reemplazar la función `gate_checks_verdes` entera (desde `gate_checks_verdes() {` hasta su `}` de
cierre, líneas 80-95) por esta. El resto del archivo no cambia:

```bash
gate_checks_verdes() {
  local repo="$1" sha="$2" res total malos aprobados detalle
  gate_api "check-runs de $repo@$sha" --paginate "repos/muni-graneros/$repo/commits/$sha/check-runs?per_page=100" || return 2
  # Todo se cuenta dentro de jq y sale en UNA fila TSV: el nombre de un check es dato ajeno y no puede
  # fabricar filas ni campos (saltos de linea, tabuladores o "|" en el nombre no cambian las cuentas).
  res="$(printf '%s' "$GATE_JSON" | jq -sr '
      (map(.check_runs // []) | add // [] | group_by(.name) | map(max_by(.started_at))) as $todos
      | ($todos | map(select(.name | contains("Dependabot") | not))) as $propios
      | ($propios | map(select(.status != "completed" or (.conclusion != "success" and .conclusion != "skipped")))) as $malos
      | [ ($todos | length),
          ($malos | length),
          ($propios | map(select(.status == "completed" and .conclusion == "success")) | length),
          ($malos[:4] | map("\(.name)|\(.status)|\(.conclusion)") | join(" ") | gsub("[[:cntrl:]]"; " ")) ]
      | @tsv' 2>/dev/null)" || {
    echo "GATE ABORT: check-runs de $repo@$sha no parseables (fail-closed)" >&2; return 2; }
  IFS=$'\t' read -r total malos aprobados detalle <<<"$res"
  if ! [[ "$total" =~ ^[0-9]+$ && "$malos" =~ ^[0-9]+$ && "$aprobados" =~ ^[0-9]+$ ]]; then
    echo "GATE ABORT: check-runs de $repo@$sha no parseables (fail-closed)" >&2; return 2
  fi
  if [ "$total" -eq 0 ]; then
    echo "GATE ABORT: $repo@$sha no tiene check-runs: sin validacion no se fusiona (fail-closed)" >&2
    return 2
  fi
  if [ "$malos" -ne 0 ]; then
    echo "GATE ABORT: checks no verdes en $repo@$sha: $malos -> $detalle" >&2
    return 1
  fi
  if [ "$aprobados" -eq 0 ]; then
    echo "GATE ABORT: $repo@$sha no tiene ningun check aprobado (todo skipped o solo Dependabot): un CI saltado entero no valida nada (fail-closed)" >&2
    return 2
  fi
  return 0
}
```

Los comentarios dentro del archivo van sin tildes, como el resto de `gate-8a51.sh`.

### Paso 3: contrato al día

En el encabezado de `gate-8a51.sh`, reemplazar las dos líneas del contrato de `gate_checks_verdes` (28-29):

```
#   gate_checks_verdes <repo> <sha>    -> 0 si todos los check-runs del head son success|skipped
#                                        (>=1, Dependabot excluido). 1 = hay rojos. 2 = no verificable.
```

por estas cuatro:

```
#   gate_checks_verdes <repo> <sha>    -> 0 si los check-runs del head (Dependabot excluido) son todos
#                                        success|skipped Y al menos uno es success. 1 = hay rojos, pendientes,
#                                        cancelados o neutral. 2 = no verificable: lectura fallida, sin
#                                        check-runs o ninguno aprobado (un CI saltado entero no valida nada).
```

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gates-todo-skipped 1 'bats tests/test-gate-8a51-checks.bats && shellcheck -x gate-8a51.sh tests/test-gate-8a51-checks.bats'
```

Salida esperada: exit 0, `1..11` con los 11 tests en `ok`, `shellcheck` sin salida.

Criterios de aceptación:
- los 11 tests de `tests/test-gate-8a51-checks.bats` pasan;
- en `gate-8a51.sh` no queda ningún `awk` dentro de `gate_checks_verdes`, y `gate_api`, `gate_4a_condicion`,
  `gate_base_desarrollada` y `gate_head_intacto` quedan byte a byte como estaban;
- la firma (`gate_checks_verdes <repo> <sha>`) y los códigos de salida 0/1/2 no cambian.

Commit (local, sin push, sin líneas de atribución a IA ni `Co-Authored-By`):
`git commit --only -m "fix(gate-8a51): un CI saltado entero (todo skipped) ya no cuenta como verde en gate_checks_verdes" -- gate-8a51.sh tests/test-gate-8a51-checks.bats`

Cuerpo del commit, una línea con el porqué: un head con todos los checks skipped pasaba la guarda sin nada probado;
verde exige ahora al menos un check aprobado, contado en jq para que el nombre de un check no pueda fabricarlo.

## Tarea 2: un CI saltado entero no se fusiona en merge-gated.sh

Archivos:
- crear `tests/test-merge-gated-checks.bats` (contenido completo abajo, transcribir tal cual), modo 644;
- modificar `merge-gated.sh`: el paso (3) (líneas 92-99), la declaración de la línea 36 y el índice de la línea 2.

No se toca ningún otro archivo.

### Paso 1 (rojo): crear el test

`tests/test-merge-gated-checks.bats`:

```bash
#!/usr/bin/env bats
# gates-todo-skipped: merge-gated.sh solo fusiona si al menos un check-run del head aprobó (completed/success).
# Un CI que se saltó entero (todo skipped) no probó nada: ABORT sin llamar a `gh pr merge`. Cancelado, pendiente,
# fallido o neutral nunca es verde. El nombre de un check es dato hostil: no puede fabricar un aprobado ni
# esconder un rojo.
bats_require_minimum_version 1.5.0

setup() {
  SCRIPT="$BATS_TEST_DIRNAME/../merge-gated.sh"
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/bin"
  : > "$STUB_LOG"
  # gh falso: registra cada llamada y responde por ruta; nunca toca la red. El PR pasa a merged tras `pr merge`.
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'STUB'
#!/usr/bin/env bash
printf 'gh %s\n' "$*" >> "$STUB_LOG"
if [ "${1:-}" = pr ] && [ "${2:-}" = merge ]; then : > "$FX/fusionado"; exit 0; fi
[ "${1:-}" = api ] || { echo "gh falso: llamada no prevista ($*)" >&2; exit 97; }
ruta="${*: -1}"
case "$ruta" in
  */check-runs\?*) [ -r "$FX/checks" ] && cat "$FX/checks"; exit "$(cat "$FX/rc-checks" 2>/dev/null || echo 0)" ;;
  */pulls\?state=open*) echo '[]' ;;
  */pulls/7)
    if [ -e "$FX/fusionado" ]; then m=true; else m=false; fi
    printf '{"draft":false,"state":"open","base":{"ref":"develop"},"head":{"sha":"abc123"},"mergeable":true,"mergeable_state":"clean","merged":%s,"merge_commit_sha":"fff999"}\n' "$m" ;;
  */commits/fff999) echo '{"parents":[{"sha":"p1"},{"sha":"p2"}]}' ;;
  *) echo "gh falso: ruta no prevista ($ruta)" >&2; exit 98 ;;
esac
STUB
  chmod +x "$BATS_TEST_TMPDIR/bin/gh"
  export FX STUB_LOG PATH="$BATS_TEST_TMPDIR/bin:$PATH" GH_TOKEN=tok-falso MG_TRIES=1 MG_SLEEP=0
}

# un_check <nombre> <status> <conclusion|null> → objeto JSON de un check-run
un_check() {
  jq -cn --arg n "$1" --arg s "$2" --arg c "$3" \
    '{name:$n, status:$s, conclusion:(if $c=="null" then null else $c end), started_at:"2026-11-20T10:00:00Z"}'
}
# pagina <conclusion>...: una página de la API con un check por conclusión (in_progress/queued = sin terminar)
pagina() {
  local c i=0
  for c in "$@"; do
    i=$((i+1))
    case "$c" in
      in_progress|queued) un_check "check-$i" "$c" null ;;
      *) un_check "check-$i" completed "$c" ;;
    esac
  done | jq -cs '{total_count:length, check_runs:.}'
}
# checks <conclusion>...: la API responde una sola página con esos checks
checks() { pagina "$@" > "$FX/checks"; }
# cuerpo: arma una página con los check-runs que recibe por stdin (uno por línea, de un_check)
cuerpo() { jq -cs '{check_runs:.}' > "$FX/checks"; }
# fusionar: corre merge-gated.sh contra el PR 7 con el log y el estado de fusión en limpio
fusionar() { : > "$STUB_LOG"; rm -f "$FX/fusionado"; run --separate-stderr bash "$SCRIPT" o/r 7; }
# aborta <texto en stderr>: sale 1, lo dice en una línea de stderr y NUNCA llamó a `gh pr merge`
aborta() {
  # shellcheck disable=SC2154  # $stderr lo asigna bats con run --separate-stderr
  [ "$status" -eq 1 ] || { echo "rc $status, se esperaba 1: $stderr"; return 1; }
  [[ "$stderr" == "ABORT [o/r#7 -> develop]: "*"$1"* ]] || { echo "stderr sin '$1': $stderr"; return 1; }
  ! grep -q '^gh pr merge' "$STUB_LOG" || { echo "se llamó a gh pr merge:"; cat "$STUB_LOG"; return 1; }
}
# fusiona: sale 0 y fusionó exactamente una vez, con merge commit y atado al head leído
fusiona() {
  [ "$status" -eq 0 ] || { echo "rc $status, se esperaba 0: $stderr"; return 1; }
  [ "$(grep -c '^gh pr merge' "$STUB_LOG")" -eq 1 ] || { cat "$STUB_LOG"; return 1; }
  grep -qxF 'gh pr merge 7 -R o/r --merge --match-head-commit abc123' "$STUB_LOG" || { cat "$STUB_LOG"; return 1; }
  [[ "$output" == *"GATE OK: o/r#7 -> develop"*"MERGEADO"* ]] || { echo "stdout: $output"; return 1; }
}

@test "test_merge_gated_todo_skipped_no_fusiona" {
  checks skipped;                 fusionar; aborta "ningun check aprobado"
  checks skipped skipped skipped; fusionar; aborta "ningun check aprobado"
}

@test "test_merge_gated_aprobado_con_skipped_fusiona" {
  checks success skipped;         fusionar; fusiona
  checks skipped success skipped; fusionar; fusiona
  checks success;                 fusionar; fusiona
  [ -z "$stderr" ]
}

@test "test_merge_gated_cancelado_no_fusiona" {
  checks cancelled;                 fusionar; aborta "checks no verdes"
  checks cancelled skipped;         fusionar; aborta "checks no verdes"
  checks success cancelled skipped; fusionar; aborta "checks no verdes"
}

@test "test_merge_gated_fallido_pendiente_o_neutral_no_fusiona" {
  local c
  for c in failure neutral timed_out action_required stale in_progress queued; do
    checks success "$c" skipped; fusionar; aborta "checks no verdes" || { echo "caso: $c"; return 1; }
    checks "$c" skipped;         fusionar; aborta "checks no verdes" || { echo "caso: $c + skipped"; return 1; }
  done
}

@test "test_merge_gated_lista_vacia_no_fusiona" {
  checks;                                        fusionar; aborta "no tiene check-runs"
  echo '{"message":"Not Found"}' > "$FX/checks"; fusionar; aborta "no tiene check-runs"
}

@test "test_merge_gated_dependabot_no_cuenta_como_aprobado" {
  # el check «Dependabot» se excluye del cálculo: su success no vuelve verde un CI saltado entero
  { un_check tests completed skipped; un_check Dependabot completed success; } | cuerpo
  fusionar; aborta "ningun check aprobado"
  un_check Dependabot completed success | cuerpo
  fusionar; aborta "ningun check aprobado"
  # y sigue sin contar como rojo: con un aprobado real al lado, fusiona
  { un_check tests completed success; un_check Dependabot completed failure; } | cuerpo
  fusionar; fusiona
}

@test "test_merge_gated_cuenta_todas_las_paginas" {
  # gh api --paginate concatena un documento JSON por página
  { pagina skipped skipped; un_check otro completed success | jq -cs '{check_runs:.}'; } > "$FX/checks"
  fusionar; fusiona
  { pagina skipped skipped; un_check otro completed skipped | jq -cs '{check_runs:.}'; } > "$FX/checks"
  fusionar; aborta "ningun check aprobado"
  { pagina success skipped; un_check otro completed failure | jq -cs '{check_runs:.}'; } > "$FX/checks"
  fusionar; aborta "checks no verdes"
}

@test "test_merge_gated_el_nombre_del_check_no_fabrica_un_aprobado_ni_esconde_un_rojo" {
  # un check fallido cuyo nombre imita los campos «|completed|success» sigue siendo rojo
  { un_check 'x|completed|success' completed failure; un_check tests completed success; } | cuerpo
  fusionar; aborta "checks no verdes"
  # un nombre con salto de línea no inyecta una fila aprobada
  { un_check $'Dependabot\nfalso|completed|success|x' completed failure; un_check tests completed skipped; } | cuerpo
  fusionar; aborta "ningun check aprobado"
  # el aborto cabe en una línea aunque el nombre traiga saltos y tabuladores
  { un_check $'feo\n\tnombre' completed failure; un_check tests completed success; } | cuerpo
  fusionar; aborta "checks no verdes"
  [ "$(printf '%s\n' "$stderr" | wc -l)" -eq 1 ] || { echo "$stderr"; return 1; }
}

@test "test_merge_gated_lectura_fallida_o_ilegible_no_fusiona" {
  pagina success > "$FX/checks"; echo 1 > "$FX/rc-checks"
  fusionar; aborta "fallo la lectura"
  echo 0 > "$FX/rc-checks"; : > "$FX/checks"
  fusionar; aborta "vacia"
  echo 'esto no es json' > "$FX/checks"
  fusionar; aborta "no parseable"
  echo '[1,2]' > "$FX/checks"
  fusionar; aborta "no parseable"
  echo '{"check_runs":[{"name":7,"status":"completed","conclusion":"success"}]}' > "$FX/checks"
  fusionar; aborta "no parseable"
}

@test "test_merge_gated_consulta_los_check_runs_del_head_paginados" {
  checks success; fusionar; fusiona
  grep -qxF 'gh api --paginate repos/o/r/commits/abc123/check-runs?per_page=100' "$STUB_LOG" \
    || { cat "$STUB_LOG"; return 1; }
}
```

Qué cubre cada test (criterios de aceptación):
- todo skipped → no fusiona: tests 1, 6 y 7;
- aprobado + skipped → fusiona, una sola vez y atado al head: tests 2 y 7 (aprobado solo: 6 y 10);
- cancelado → no fusiona, también fallido, pendiente y neutral: tests 3 y 4;
- lista vacía → no fusiona: test 5;
- nombre inyectado (`x|completed|success`, saltos de línea) → no fusiona: test 8; lectura fallida o ilegible: test 9.

«No fusiona» significa: exit 1, una línea `ABORT [o/r#7 -> develop]: …` en stderr y **ninguna** llamada
`gh pr merge` en el registro del `gh` falso.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gates-todo-skipped 2 --rojo 'bats tests/test-merge-gated-checks.bats'`
→ `1..10`, exactamente 5 `not ok` (1, 6, 7, 8 y 9). Si falla otro o pasan los 10, parar.

### Paso 2 (mínimo): corregir el paso (3)

En `merge-gated.sh`, reemplazar el bloque del paso (3) entero, estas 8 líneas (92-99):

```bash
# (3) checks del head ACTUAL: todos completed y success|skipped (neutral NO es verde).
#     Los checks cuyo nombre contiene "Dependabot" se excluyen (pueden ser neutral/skipped).
read_json "check-runs de $head" --paginate "repos/$FULL/commits/$head/check-runs?per_page=100"
read_val "$JSON_OUT" 'map(.check_runs // []) | add // [] | .[] | "\(.name)|\(.status)|\(.conclusion)"'
CHECKS="$VAL"
[ -n "$CHECKS" ] || fail "el PR no tiene check-runs: sin validacion no se fusiona (fail-closed)"
malos="$(printf '%s\n' "$CHECKS" | awk -F'|' 'index($1,"Dependabot")==0 && ($2!="completed" || ($3!="success" && $3!="skipped"))' | wc -l | tr -d ' ')"
[ "$malos" -eq 0 ] || fail "checks no verdes: $malos -> $(printf '%s\n' "$CHECKS" | awk -F'|' 'index($1,"Dependabot")==0 && ($2!="completed" || ($3!="success" && $3!="skipped"))' | head -4 | tr '\n' ' ')"
```

por estas:

```bash
# (3) checks del head ACTUAL: todos completed y success|skipped (neutral NO es verde) Y al menos
#     uno en success: un CI saltado entero (todo skipped) no valida nada y NO se fusiona.
#     Los checks cuyo nombre contiene "Dependabot" se excluyen (pueden ser neutral/skipped) y
#     tampoco cuentan como aprobados.
#     Todo se cuenta dentro de jq y sale en UNA fila TSV: el nombre de un check es dato ajeno y no
#     puede fabricar filas ni campos (saltos de linea, tabuladores o "|" no cambian las cuentas).
read_json "check-runs de $head" --paginate "repos/$FULL/commits/$head/check-runs?per_page=100"
# shellcheck disable=SC2016  # $todos, $propios y $malos son variables de jq, no de bash
read_val "$JSON_OUT" '
    (map(.check_runs // []) | add // []) as $todos
    | ($todos | map(select(.name | contains("Dependabot") | not))) as $propios
    | ($propios | map(select(.status != "completed" or (.conclusion != "success" and .conclusion != "skipped")))) as $malos
    | [ ($todos | length),
        ($malos | length),
        ($propios | map(select(.status == "completed" and .conclusion == "success")) | length),
        ($malos[:4] | map("\(.name)|\(.status)|\(.conclusion)") | join(" ") | gsub("[[:cntrl:]]"; " ")) ]
    | @tsv'
IFS=$'\t' read -r total malos aprobados detalle <<<"$VAL"
[[ "$total" =~ ^[0-9]+$ && "$malos" =~ ^[0-9]+$ && "$aprobados" =~ ^[0-9]+$ ]] || fail "check-runs no parseables (fail-closed)"
[ "$total" -gt 0 ] || fail "el PR no tiene check-runs: sin validacion no se fusiona (fail-closed)"
[ "$malos" -eq 0 ] || fail "checks no verdes: $malos -> $detalle"
[ "$aprobados" -gt 0 ] || fail "ningun check aprobado (todo skipped o solo Dependabot): un CI saltado entero no valida nada (fail-closed)"
```

Y en la línea 36, quitar la variable que deja de usarse:

```bash
JSON_OUT=""; VAL=""; CHECKS=""; REL=""
```

pasa a ser

```bash
JSON_OUT=""; VAL=""; REL=""
```

Los comentarios van sin tildes, como el resto de `merge-gated.sh`. No se agrega `group_by(.name)`: en este script
cada check-run cuenta, como hoy.

### Paso 3: índice de la línea 2 al día

El bloque nuevo tiene 14 líneas más. En la línea 2 de `merge-gated.sh`, `L114` pasa a `L128` y `L131` a `L145`
(`L67` no se mueve). La línea queda exactamente así:

```bash
# INDICE DE COMPROBACIONES (grep por nombre): 4a=PRs abiertos hacia main L128 | base=base pedido L67 | head=el head cambio L145
```

Comprobar con `grep -n 'read_json "PRs abiertos hacia main\|fail "base pedido\|fail "el head cambio' merge-gated.sh`
→ líneas 128, 67 y 145.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gates-todo-skipped 2 'bats tests/test-merge-gated-checks.bats && shellcheck -x merge-gated.sh tests/test-merge-gated-checks.bats && [ "$(grep -n "read_json \"PRs abiertos hacia main\|fail \"base pedido\|fail \"el head cambio" merge-gated.sh | cut -d: -f1 | paste -sd,)" = "67,128,145" ]'
```

Salida esperada: exit 0, `1..10` con los 10 tests en `ok`, `shellcheck` sin salida.

Criterios de aceptación:
- los 10 tests de `tests/test-merge-gated-checks.bats` pasan;
- en `merge-gated.sh` no queda ningún `awk` ni la variable `CHECKS`; los pasos (1), (2), (4), (5) y (6) quedan
  byte a byte como estaban (solo cambian las líneas 2, 36 y el bloque 92-99);
- el uso (`merge-gated.sh <owner/repo> <pr> [base]`) y los códigos de salida (0 fusionado, 1 abortado) no cambian.

Commit (local, sin push, sin líneas de atribución a IA ni `Co-Authored-By`):
`git commit --only -m "fix(merge-gated): un CI saltado entero (todo skipped) ya no se fusiona" -- merge-gated.sh tests/test-merge-gated-checks.bats`

Cuerpo del commit, una línea con el porqué: con todos los checks skipped el script llegaba a `gh pr merge` sin nada
probado; ahora exige al menos un check aprobado, contado en jq para que el nombre de un check no pueda fabricarlo.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gates-todo-skipped final 'set -o pipefail; s="$(mktemp)"; trap "rm -f \"$s\"" EXIT; bats tests/test-gate-8a51-checks.bats tests/test-merge-gated-checks.bats && shellcheck -x gate-8a51.sh merge-gated.sh tests/test-gate-8a51-checks.bats tests/test-merge-gated-checks.bats && { ~/bin/carga-segura final-gates-todo-skipped -- bats tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/gates-todo-skipped/linea-base-rojos.txt && ~/bin/carga-segura rtf-gates-todo-skipped -- red-team-fuzzer . && ~/bin/carga-segura upd-gates-todo-skipped -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: exit 0. Los rojos de `bats tests/` son exactamente los de `linea-base-rojos.txt` (medidos en
`83043ce` antes de tocar nada: 115 tests, 73 ok y 42 not ok, todos ajenos a este cambio), y los dos escáneres no dan ningún hallazgo ALTO. `linea-base-rojos.txt` lo dejó el arquitecto: no se edita.

`git diff --stat 83043ce -- . ':!.superpowers'` tiene que mostrar solo `gate-8a51.sh`, `merge-gated.sh`,
`tests/test-gate-8a51-checks.bats` y `tests/test-merge-gated-checks.bats`.

## Fuera de alcance

- Cualquier archivo que no sea los cuatro de arriba.
- Las otras guardas del gate (`gate_api`, `gate_4a_condicion`, `gate_base_desarrollada`, `gate_head_intacto`), los
  demás pasos de `merge-gated.sh` y la exclusión por nombre de los checks «Dependabot».
- `merge-verdes.sh:36` y `release-main.sh:36`: deciden con `gh pr checks … | awk` (cuentan lo que no es `pass` ni
  `skipping`), así que tienen el mismo hueco (todo `skipping` es verde) y además dan verde si `gh` falla o no
  devuelve nada. `fusionar-desde-develop.sh:55-70` cuenta `SUCCESS`/`SKIPPED` del rollup sin exigir un `SUCCESS`.
  `tren.sh` tiene su propio cálculo, que no se revisó aquí. Son otro mecanismo (`gh pr checks`/rollup, no check-runs) y van en su propio
  carril, que decide César.
- `cve-merge-gate` y `merge-4a.sh`: no existen en este repo (viven en el repo `scripts`; el primero ya está
  arreglado allá en `bugfix/merge-gate-todo-skipped`).
- `~/Dev/scripts/ci-xeon-personal/` (copia de la instancia personal) y los `produccion-2026-10-1*.sh` del repo
  `scripts`: pendientes, otro carril.
- Llevar el arreglo al checkout que corre (`~/Dev/scripts/ci-xeon`, rama `rescate/ci-xeon-vivo-20261128`) o a
  `~/.local/share/ci-xeon/cve-autofix`: instalar o desplegar no es parte de este plan.
- Estados de commit (`…/commits/<sha>/status`): las guardas solo miran check-runs y eso no cambia.
- Los archivos de la skill `minimax-con-arquitecto-claude` y de `~/.local/share/arquitecto-carriles`.
- Push, PR, CI, tags y cualquier llamada real a GitHub (los tests usan un `gh` falso; nunca `gh auth switch`).
- Arreglar los rojos preexistentes de `linea-base-rojos.txt`.

PLAN_LISTO
