# Plan: gate-8a51-todo-skipped

Rama `bugfix/gate-8a51-todo-skipped` de `~/Dev/scripts` (cuenta personal `buguenocesar92`), creada desde
`bugfix/merge-gate-todo-skipped` (`a4bc3e1`), que ya trae el mismo arreglo en `ci-xeon/cve-merge-gate`. Worktree
`/home/cesar/ai-worktrees/scripts-gate-8a51`. Todo queda local: sin push, sin PR, sin CI.

Bug: `gate_checks_verdes` de `gate-8a51.sh` da el CI del head por verde (rc 0) cuando **todos** los check-runs
terminaron `skipped`. Un PR cuyo CI se salta entero (p. ej. un workflow con `if:` que excluye a dependabot) pasa la
guarda sin que nada se haya probado. La guarda tiene que fallar cerrado: verde exige **al menos un check aprobado**
(`completed`/`success`); los `skipped` pueden acompañarlo; cancelado, pendiente, fallido, neutral o sin checks nunca
es verde.

El arreglo y los tests se prototiparon fuera del repo (copia de `gate-8a51.sh` en el scratchpad de la sesión): con el
código de referencia de abajo la suite nueva da **11 ok** y `shellcheck -x` sale 0. Rojo comprobado sin el arreglo:
**6 de 11 fallan** (1, 6, 7, 8, 9 y 10); los otros 5 son guardas de regresión que ya pasan y tienen que seguir
pasando. Los tests son el contrato y el código de referencia la implementación validada: **transcribir, no
rediseñar**.

## Diagnóstico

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
  como aprobada: hoy da rc 0 con un rojo delante. Un nombre con salto de línea inyecta una fila entera. Si el arreglo
  contara los aprobados con el mismo `awk`, el nombre podría fabricar el «aprobado» que se exige; por eso la cuenta
  pasa a hacerse dentro de `jq`, sobre los campos reales.
- El contrato del encabezado documenta el comportamiento defectuoso: `gate-8a51.sh:28-29` («0 si todos los check-runs
  del head son success|skipped»).
- Llamadores: en este repo ningún script llama a `gate_checks_verdes` (`merge-4a.sh:14` y
  `produccion-2026-10-13.sh`/`produccion-2026-10-14.sh` cargan el gate pero usan las otras tres guardas). La función
  es parte del contrato del gate que cargan los motores de fusión (`gate-8a51.sh:4-6`); su firma y sus códigos de
  salida (0 verde, 1 bloquea, 2 no verificable y bloquea) no cambian.
- Reproducción (prototipo en el scratchpad, `gate-8a51.sh` sin tocar y un `gh` falso que devuelve el fixture):
  con los check-runs `[skipped]` o `[skipped, skipped, skipped]`, `gate_checks_verdes demo abc123` sale **0** sin
  escribir nada. Lo mismo con `[tests skipped, Dependabot success]`, con el mismo check re-ejecutado
  (`success` y después `skipped`) y con dos páginas todas `skipped`. Con `[x|completed|success → failure, tests
  success]` también sale 0.
- Lo que ya está bien y no cambia: lectura fallida o vacía → 2 (`gate-8a51.sh:42-49`); sin check-runs → 2;
  `cancelled`, `failure`, `neutral`, `timed_out`, `action_required`, `stale` o sin terminar → 1; un `success` junto a
  `skipped` → 0.

### Decisión de diseño

- Un CI saltado entero sale con **rc 2** («no verificable»), el mismo código que ya usa «no tiene check-runs»: en los
  dos casos no hay ninguna validación sobre la que decidir. rc 1 queda para «hay algo que no es verde». Los dos
  bloquean a cualquier llamador que haga `gate_checks_verdes … || …`.
- Orden de precedencia: sin check-runs (2), algún malo (1), ningún aprobado (2), verde (0). Así un `cancelled` junto a
  `skipped` sigue diciendo «checks no verdes», que es el mensaje más útil.
- «Aprobado» es un check-run `completed` + `success` que no sea «Dependabot». La exclusión de «Dependabot» se
  conserva tal cual (por subcadena en el nombre); solo deja de poder volver verde un CI saltado.
- `jq` devuelve una sola fila TSV con tres cuentas (total, malos, aprobados) y el detalle de hasta 4 malos para el
  mensaje. `@tsv` escapa tabuladores y saltos de línea, y los caracteres de control del detalle se cambian por
  espacios: el nombre de un check no puede fabricar campos ni líneas. Si alguna cuenta no es un número, rc 2.
- Los mensajes existentes se conservan letra por letra («no tiene check-runs…», «checks no verdes en…», «no
  parseables…»); se agrega uno: «no tiene ningun check aprobado…».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es agregar una cuenta y una condición a una función de 15 líneas
  y mover el cálculo de `awk` a `jq`. Un State o un Strategy para tres códigos de salida sería patternitis.

## Tarea 1: un CI saltado entero no es verde en gate_checks_verdes

Archivos:
- crear `tests/gate-8a51.bats` (contenido completo abajo, transcribir tal cual), modo 644 como los demás `.bats` de
  `tests/`;
- modificar `gate-8a51.sh`: solo el cuerpo de `gate_checks_verdes` (líneas 80-95) y su contrato en el encabezado
  (líneas 28-29).

No se toca ningún otro archivo.

### Paso 1 (rojo): crear el test

`tests/gate-8a51.bats`:

```bash
#!/usr/bin/env bats
# gate-8a51-todo-skipped: gate_checks_verdes solo da verde (rc 0) si al menos un check-run del head aprobó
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

Qué cubre cada test (criterios de aceptación pedidos):
- todo skipped → rojo (rc 2): tests 1, 6, 7 y 8;
- aprobado + skipped → verde (rc 0): tests 2, 7 y 8;
- cancelado → rojo (rc 1), también fallido, pendiente y neutral: tests 3 y 4;
- lista vacía → rojo (rc 2): test 5;
- el nombre del check no decide el resultado: test 9; lectura fallida o ilegible: test 10.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gate-8a51-todo-skipped 1 --rojo 'bats tests/gate-8a51.bats'`
→ `1..11`, exactamente 6 `not ok` (1, 6, 7, 8, 9 y 10). Si falla otro o pasan los 11, parar: el test no se
transcribió bien o la base no es `a4bc3e1`.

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
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gate-8a51-todo-skipped 1 'bats tests/gate-8a51.bats && shellcheck -x gate-8a51.sh tests/gate-8a51.bats'
```

Salida esperada: exit 0, `1..11` con los 11 tests en `ok`, `shellcheck` sin salida.

Criterios de aceptación:
- los 11 tests de `tests/gate-8a51.bats` pasan;
- `git diff --stat a4bc3e1 -- . ':!.superpowers'` muestra solo `gate-8a51.sh` y `tests/gate-8a51.bats`;
- en `gate-8a51.sh` no queda ningún `awk` dentro de `gate_checks_verdes`, y `gate_api`, `gate_4a_condicion`,
  `gate_base_desarrollada` y `gate_head_intacto` quedan byte a byte como estaban;
- la firma (`gate_checks_verdes <repo> <sha>`) y los códigos de salida 0/1/2 no cambian.

Commit (local, sin push, sin líneas de atribución a IA ni `Co-Authored-By`):
`git commit --only -m "fix(gate-8a51): un CI saltado entero (todo skipped) ya no cuenta como verde en gate_checks_verdes" -- gate-8a51.sh tests/gate-8a51.bats`

Cuerpo del commit, una línea con el porqué: un head con todos los checks skipped pasaba la guarda sin nada probado;
verde exige ahora al menos un check aprobado, contado en jq para que el nombre de un check no pueda fabricarlo.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh gate-8a51-todo-skipped final 'set -o pipefail; s="$(mktemp)"; trap "rm -f \"$s\"" EXIT; bats tests/gate-8a51.bats && shellcheck -x gate-8a51.sh tests/gate-8a51.bats && { ~/bin/carga-segura final-gate-8a51-todo-skipped -- bats tests/ publicar-ramas/tests/ ci-xeon/tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/gate-8a51-todo-skipped/linea-base-rojos.txt && ~/bin/carga-segura rtf-gate-8a51-todo-skipped -- red-team-fuzzer . && ~/bin/carga-segura upd-gate-8a51-todo-skipped -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: exit 0. Los rojos de la suite completa son exactamente los de `linea-base-rojos.txt` (medidos en
`a4bc3e1` antes de tocar nada), y los dos escáneres no dan ningún hallazgo ALTO. `linea-base-rojos.txt` lo dejó el
arquitecto: no se edita.

## Fuera de alcance

- Cualquier archivo que no sea `gate-8a51.sh` y `tests/gate-8a51.bats`.
- Las otras guardas del gate (`gate_api`, `gate_4a_condicion`, `gate_base_desarrollada`, `gate_head_intacto`) y la
  exclusión por nombre de los checks «Dependabot».
- `merge-4a.sh:20-24`: su bucle de espera decide con una cuenta propia (`n > 0`, `pend = 0`, `bad = 0`) que tiene el
  mismo hueco y no llama a `gate_checks_verdes`. Igual `produccion-2026-10-13.sh:134` y
  `produccion-2026-10-14.sh:109` (cuentan `pass`/`skipped`/`failure` de `gh pr checks`). Son scripts de campañas ya
  ejecutadas con rutas fijas; cambiarlos es otro carril que decide César.
- Las copias de `gate-8a51.sh` fuera de este repo: `~/Dev/scripts/ci-xeon/gate-8a51.sh` (repo `ci-xeon`, la ruta que
  cargan `paso-cve.sh` y `cved-merge-release.sh`) y `~/Dev/scripts/ci-xeon-personal/gate-8a51.sh`. Hoy son idénticas
  byte a byte a la de este repo y tienen el mismo bug; son otros repositorios y van en su propio carril.
- `ci-xeon/cve-merge-gate` y sus tests: ya quedó arreglado en la rama base.
- Estados de commit (`…/commits/<sha>/status`): `gate_checks_verdes` solo mira check-runs y eso no cambia.
- Los archivos de la skill `minimax-con-arquitecto-claude` y de `~/.local/share/arquitecto-carriles`.
- Push, PR, CI, tags y cualquier llamada real a GitHub (los tests usan un `gh` falso; nunca `gh auth switch`).
- Arreglar los rojos preexistentes de `linea-base-rojos.txt`.

PLAN_LISTO
