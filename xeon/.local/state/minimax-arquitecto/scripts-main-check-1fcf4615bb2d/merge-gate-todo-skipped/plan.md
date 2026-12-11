# Plan: merge-gate-todo-skipped

Rama `bugfix/merge-gate-todo-skipped` de `~/Dev/scripts` (cuenta personal `buguenocesar92`), creada desde
`feature/parches-agrupados` (`6adfec2`, la punta que contiene a `feature/automerge-parches` y a
`feature/cve-merge-gate-ref-fijada`). Worktree `/home/cesar/ai-worktrees/scripts-gate-skipped`. Todo queda local:
sin push, sin PR, sin CI.

Bug: `ci-xeon/cve-merge-gate` da el CI por «verde» cuando **todos** los checks del commit terminaron `skipped`. Un PR
cuyo CI se salta entero (p. ej. un workflow con `if:` que excluye a dependabot) se fusionaría a develop sin que nada
se haya probado. La compuerta tiene que fallar cerrado: verde exige **al menos un check aprobado**; los `skipped`
pueden acompañarlo; cancelado, pendiente, fallido o sin checks nunca es verde.

El arreglo y los tests se prototiparon fuera del repo (copia de `ci-xeon/` en el scratchpad de la sesión): con el
código de referencia de abajo la suite nueva da **12 ok**, `shellcheck -x` sale 0 y `ci-xeon/tests/` completo no gana
ningún rojo. Rojo comprobado sin el arreglo: **7 de 12 fallan** (1, 5, 6, 7, 8, 9 y 11); los otros 5 son guardas de
regresión que ya pasan y tienen que seguir pasando. Los tests son el contrato y el código de referencia la
implementación validada: **transcribir, no rediseñar**.

## Diagnóstico

- El gate no usa `gh pr checks`: lee la API con `gh api` en `cmg_estado_ci` (`ci-xeon/cve-merge-gate:408-444`), que
  junta los check-runs del commit (`repos/<d>/<r>/commits/<ref>/check-runs`, línea 410) con los estados de commit
  (`.../status`, línea 427). Los tests lo simulan con el `gh` falso de `ci-xeon/tests/stubs-cmg/gh`.
- **La causa** está en `ci-xeon/cve-merge-gate:419`:
  `elif all(.[]; .conclusion|IN("success","skipped")) then "verde"`. `all` no distingue «algo pasó» de «nada corrió»:
  una lista donde todo es `skipped` cumple la condición y sale `verde`. La rama `sin_checks` de la línea 416 solo
  cubre la lista vacía.
- Agravante en `ci-xeon/cve-merge-gate:414`: los checks cuyo nombre contiene «Dependabot» se sacan antes de evaluar.
  Hoy un CI saltado entero más un check «Dependabot» en `success` también da verde, sin nada probado.
- La combinación final (`ci-xeon/cve-merge-gate:436-443`) devuelve tal cual el estado de los check-runs cuando no hay
  estados de commit (`*/ninguno`, línea 437), así que ese `verde` falso llega a los cuatro llamadores:
  - `ci-xeon/cve-merge-gate:1401-1402`: CI del head del PR → hoy pasa y el PR se fusiona.
  - `ci-xeon/cve-merge-gate:1403-1404`: CI de develop antes de fusionar → hoy pasa.
  - `ci-xeon/cve-merge-gate:1214-1216` (`cmg_post_merge`): CI de develop sobre el merge → hoy mueve el marcador a
    `hecho/` aunque develop no haya probado nada.
  - `ci-xeon/cve-merge-gate:1259-1261` (pendientes de corridas anteriores) → igual, `hecho/`.
  - `ci-xeon/cve-merge-gate:1431` (`--informe`) solo imprime el estado.
- Los comentarios documentan el comportamiento defectuoso como si fuera el contrato: `ci-xeon/cve-merge-gate:21`
  («CI verde: todos los check-runs success/skipped…») y `ci-xeon/cve-merge-gate:405-407`.
- Reproducción (registrada con `verificar.sh … 1 --rojo`, ver `verificacion.txt`): con el check-runs
  `[skipped, skipped]`, `cmg_estado_ci` imprime `verde` y `cve-merge-gate --ejecutar --entidad muni` imprime
  `FUSIONADO muni-graneros/demo#42` y `CI de develop verde tras muni-graneros/demo#42`.
- Lo que ya está bien y no cambia: lista vacía → `sin_checks` (no es verde: `1402` exige `verde`); `cancelled` y
  `neutral` → `indeterminado`; `failure` → `rojo`; sin terminar → `pendiente`; solo estados de commit en `success` sin
  check-runs → `verde` (`sin_checks/verde`, línea 441: un estado `success` es un check aprobado).

### Decisión de diseño

- El vocabulario de salida de `cmg_estado_ci` **no cambia** (`verde|rojo|pendiente|indeterminado|sin_checks`): un CI
  saltado entero sale como `indeterminado`, el estado que ya significa «terminó sin decir nada concluyente». Los
  llamadores ya lo tratan fallando cerrado y sin revertir (`1209`: «indeterminado nunca revierte»; el marcador queda en
  `pendiente/` y avisa una vez), así que no hay que tocar ningún llamador ni ningún mensaje.
- «Al menos un check aprobado» cuenta check-runs **y** estados de commit, igual que `gh pr checks`: check-runs todos
  `skipped` + un estado de commit `success` es verde. Para poder combinarlo, el jq de check-runs devuelve un valor
  interno `solo_skipped` que nunca sale de la función: `solo_skipped/ninguno` → `indeterminado`,
  `solo_skipped/verde` → `verde`, y con estados rojos, pendientes o raros manda la precedencia que ya existe.
- El orden de precedencia de los check-runs se conserva: rojo, pendiente, indeterminado (alguna conclusión fuera de
  `success|skipped`), y recién entonces verde (hay algún `success`) o `solo_skipped`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es corregir una condición booleana dentro de un filtro jq y
  agregar dos brazos a un `case` de bash. La tabla de estados en texto que ya existe basta; un State o un Strategy
  para cinco valores sería patternitis.

## Tarea 1: un CI saltado entero no es verde

Archivos:
- crear `ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats` (contenido completo abajo, transcribir tal cual);
- modificar `ci-xeon/cve-merge-gate`: solo `cmg_estado_ci` (líneas 405-444) y el comentario de la línea 21.

No se toca ningún otro archivo: ni `ci-xeon/tests/cmg-ayudante.bash`, ni `ci-xeon/tests/stubs-cmg/gh`, ni los demás
`.bats`.

### Paso 1 (rojo): crear el test

`ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats`, modo 644 como los demás `.bats` del directorio:

```bash
#!/usr/bin/env bats
# merge-gate-todo-skipped: un CI que se saltó entero (todos los checks skipped) no probó nada y no es verde.
# Verde exige al menos un check aprobado (check-run success o estado de commit success); los skipped pueden
# acompañarlo. Cancelado, pendiente, fallido o sin checks nunca es verde.
bats_require_minimum_version 1.5.0
load cmg-ayudante

setup() {
  cmg_entorno
  fx_busqueda "$(item_busqueda demo 42 "$TITULO_PATCH")"
  escenario_verde demo 42
}

# solo_rutas <regex> <archivo>...: deja rutas.tsv solo con esos pares (para las pruebas de la función sola)
solo_rutas() {
  : > "$GH_FIXTURES/rutas.tsv"
  while (( $# >= 2 )); do ruta "$1" "$2"; shift 2; done
}
# estado <ref> <esperado>: cmg_estado_ci responde rc 0 y exactamente ese estado
estado() {
  fn cmg_estado_ci muni-graneros demo "$1"
  [ "$status" -eq 0 ] || { echo "$1: rc $status: $output"; return 1; }
  [ "$output" = "$2" ] || { echo "$1 dio '$output', se esperaba '$2'"; return 1; }
}
# no_fusiona <motivo>: la corrida omite el PR 42 con ese motivo y no llama a merge-gated
no_fusiona() {
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"OMITIDO muni-graneros/demo#42: $1"* ]] || { echo "$output"; return 1; }
  [[ "$output" != *"FUSIONADO"* ]] || { echo "$output"; return 1; }
  [ ! -s "$MG_LOG" ] || { echo "fusionó: $(cat "$MG_LOG")"; return 1; }
}

@test "test_merge_gate_todo_skipped_estado_ci_no_es_verde" {
  fx_checks uno.json skipped; fx_checks tres.json skipped skipped skipped
  solo_rutas 'commits/s1/check-runs' uno.json 'commits/s2/check-runs' tres.json
  estado s1 indeterminado
  estado s2 indeterminado
}

@test "test_merge_gate_todo_skipped_un_aprobado_entre_skipped_es_verde" {
  fx_checks mixto.json skipped success skipped; fx_checks solo-ok.json success
  solo_rutas 'commits/s1/check-runs' mixto.json 'commits/s2/check-runs' solo-ok.json
  estado s1 verde
  estado s2 verde
}

@test "test_merge_gate_todo_skipped_cancelado_pendiente_o_fallido_nunca_es_verde" {
  fx_checks can-skip.json cancelled skipped;   fx_checks can-ok.json success cancelled skipped
  fx_checks pen-skip.json in_progress skipped; fx_checks rojo-skip.json failure skipped
  fx_checks neutral-skip.json neutral skipped
  solo_rutas 'commits/s1/check-runs' can-skip.json 'commits/s2/check-runs' can-ok.json \
             'commits/s3/check-runs' pen-skip.json 'commits/s4/check-runs' rojo-skip.json \
             'commits/s5/check-runs' neutral-skip.json
  estado s1 indeterminado
  estado s2 indeterminado
  estado s3 pendiente
  estado s4 rojo
  estado s5 indeterminado
}

@test "test_merge_gate_todo_skipped_lista_vacia_no_es_verde" {
  fx_checks vacio.json
  solo_rutas 'commits/s1/check-runs' vacio.json
  estado s1 sin_checks
}

@test "test_merge_gate_todo_skipped_el_check_de_dependabot_no_cuenta_como_aprobado" {
  # el check «Dependabot» se excluye del cálculo: su success no puede volver verde un CI saltado entero
  printf '%s\n' '{"total_count":2,"check_runs":[{"name":"tests","status":"completed","conclusion":"skipped","started_at":"2026-11-20T10:00:00Z"},{"name":"Dependabot","status":"completed","conclusion":"success","started_at":"2026-11-20T10:00:00Z"}]}' > "$GH_FIXTURES/dep.json"
  solo_rutas 'commits/s1/check-runs' dep.json
  estado s1 indeterminado
}

@test "test_merge_gate_todo_skipped_la_corrida_mas_nueva_de_cada_check_manda" {
  # el mismo check pasó y después se re-ejecutó saltado: lo vigente es skipped, no hay nada aprobado
  printf '%s\n' '{"total_count":2,"check_runs":[{"name":"tests","status":"completed","conclusion":"success","started_at":"2026-11-20T10:00:00Z"},{"name":"tests","status":"completed","conclusion":"skipped","started_at":"2026-11-20T11:00:00Z"}]}' > "$GH_FIXTURES/rerun.json"
  solo_rutas 'commits/s1/check-runs' rerun.json
  estado s1 indeterminado
}

@test "test_merge_gate_todo_skipped_con_estados_de_commit" {
  fx_checks skip.json skipped skipped
  fx_status st-ok.json success; fx_status st-pend.json success pending; fx_status st-rojo.json success failure
  # un estado de commit success es un check aprobado: junto a check-runs skipped es verde
  solo_rutas 'commits/s1/check-runs' skip.json 'commits/s1/status' st-ok.json \
             'commits/s2/check-runs' skip.json 'commits/s2/status' st-pend.json \
             'commits/s3/check-runs' skip.json 'commits/s3/status' st-rojo.json \
             'commits/s4/check-runs' skip.json
  estado s1 verde
  estado s2 pendiente
  estado s3 rojo
  estado s4 indeterminado          # sin estados de commit: nada aprobado
}

@test "test_merge_gate_todo_skipped_head_saltado_entero_no_fusiona" {
  fx_checks todo-skip.json skipped skipped
  ruta_primero "repos/muni-graneros/demo/commits/$HEADSHA/check-runs" todo-skip.json
  no_fusiona "CI del head indeterminado"
}

@test "test_merge_gate_todo_skipped_develop_saltado_entero_no_fusiona" {
  fx_checks todo-skip.json skipped skipped
  ruta_primero 'repos/muni-graneros/demo/commits/develop/check-runs' todo-skip.json
  no_fusiona "CI de develop indeterminado"
}

@test "test_merge_gate_todo_skipped_head_sin_checks_o_cancelado_no_fusiona" {
  fx_checks vacio.json
  ruta_primero "repos/muni-graneros/demo/commits/$HEADSHA/check-runs" vacio.json
  no_fusiona "CI del head sin_checks"
  sed -i '1d' "$GH_FIXTURES/rutas.tsv"
  fx_checks can.json success cancelled
  ruta_primero "repos/muni-graneros/demo/commits/$HEADSHA/check-runs" can.json
  no_fusiona "CI del head indeterminado"
}

@test "test_merge_gate_todo_skipped_merge_con_ci_saltado_no_queda_hecho" {
  # tras fusionar, un CI de develop saltado entero sobre el merge no cierra el marcador: sigue pendiente y avisa
  fx_checks todo-skip.json skipped skipped
  ruta_primero "repos/muni-graneros/demo/commits/$STUB_MG_SHA/check-runs" todo-skip.json
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"FUSIONADO muni-graneros/demo#42"* ]] || { echo "$output"; return 1; }
  [[ "$output" != *"CI de develop verde tras"* ]] || { echo "$output"; return 1; }
  [ -e "$EST/pendiente/demo-42" ] || { ls -R "$EST"; return 1; }
  [ ! -e "$EST/hecho/demo-42" ]
  grep -q 'CI de develop sin resultado concluyente (indeterminado)' "$ALERTAS"/alerta.*
}

@test "test_merge_gate_todo_skipped_mixto_sigue_fusionando" {
  fx_checks mixto.json skipped success skipped
  ruta_primero "repos/muni-graneros/demo/commits/$HEADSHA/check-runs" mixto.json
  run "$CMG" --ejecutar --entidad muni
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *"FUSIONADO muni-graneros/demo#42"* ]] || { echo "$output"; return 1; }
}
```

Qué cubre cada test (criterios de aceptación pedidos):
- todo skipped → no verde: tests 1, 5, 6, 7 (función) y 8, 9, 11 (corrida completa: no fusiona, no cierra el merge);
- mezcla aprobado + skipped → verde: tests 2, 7 (`s1`) y 12 (fusiona);
- cancelado → no verde (también pendiente, fallido y neutral): tests 3 y 10;
- lista vacía → no verde: tests 4 y 10.

Rojo:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-gate-todo-skipped 1 --rojo 'bats ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats'`
→ `1..12`, exactamente 7 `not ok` (1, 5, 6, 7, 8, 9, 11). Si falla otro o pasan los 12, parar: el test no se
transcribió bien o la base no es `6adfec2`.

### Paso 2 (mínimo): corregir `cmg_estado_ci`

En `ci-xeon/cve-merge-gate`, dentro del primer `jq` de `cmg_estado_ci`, reemplazar estas dos líneas (419-420):

```
      elif all(.[]; .conclusion|IN("success","skipped")) then "verde"
      else "indeterminado" end' <<<"$CMG_JSON" 2>/dev/null)" || { cmg_log "check-runs $d/$r@$ref: forma inesperada"; return 2; }
```

por estas tres:

```
      elif (all(.[]; .conclusion|IN("success","skipped")) | not) then "indeterminado"
      elif any(.[]; .conclusion=="success") then "verde"
      else "solo_skipped" end' <<<"$CMG_JSON" 2>/dev/null)" || { cmg_log "check-runs $d/$r@$ref: forma inesperada"; return 2; }
```

En el `case "$est" in` que valida ese resultado (línea 422), aceptar el valor interno:

```
    verde|rojo|pendiente|indeterminado|sin_checks|solo_skipped) ;;
```

En el `case "$est/$st" in` final (líneas 436-443), agregar el brazo `solo_skipped/ninguno` **antes** de `*/ninguno` y
sumar `solo_skipped/verde` al brazo verde. El bloque queda así, en este orden:

```
  case "$est/$st" in
    solo_skipped/ninguno) echo indeterminado ;;
    */ninguno) printf '%s\n' "$est" ;;
    rojo/*|*/rojo) echo rojo ;;
    pendiente/*|*/pendiente) echo pendiente ;;
    indeterminado/*|*/indeterminado) echo indeterminado ;;
    verde/verde|sin_checks/verde|solo_skipped/verde) echo verde ;;
    *) cmg_log "status $d/$r@$ref: estado inesperado"; return 2 ;;
  esac
```

`solo_skipped` no puede salir de la función: el brazo `*/ninguno` ya no lo recibe y los demás lo convierten.

### Paso 3: comentarios al día

- Línea 21, reemplazar por:
  `# CI verde: al menos un check aprobado (check-run success o estado de commit success), el resto success/skipped,`
  `#   y ningún estado de commit fallido, pendiente o raro. Un CI saltado entero (todo skipped) no es verde.`
- Comentario de `cmg_estado_ci` (líneas 405-407), reemplazar por:

```
# cmg_estado_ci <dueño> <repo> <ref> → verde|rojo|pendiente|indeterminado|sin_checks (rc 0); rc 2 no verificable.
# Junta los check-runs (cancelled y neutral = indeterminado) y los estados de commit: verde solo si ninguno de los
# dos dice otra cosa y al menos uno aprobó (lo mismo que exigir bucket pass/skipping en todos los checks de
# gh pr checks, con uno o más en pass). Check-runs todos skipped sin ningún estado de commit en success =
# indeterminado: un CI que se saltó entero no probó nada. solo_skipped es interno y nunca sale de la función.
```

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-gate-todo-skipped 1 'bats ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats ci-xeon/tests/test-cve-merge-gate-github.bats ci-xeon/tests/test-cve-merge-gate-solo-parche.bats ci-xeon/tests/test-cve-merge-gate-pendientes.bats && shellcheck -x ci-xeon/cve-merge-gate ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats'
```

Salida esperada: exit 0, ningún `not ok`, los 12 tests nuevos en `ok`, `shellcheck` sin salida.

Criterios de aceptación:
- los 12 tests de `test-cve-merge-gate-todo-skipped.bats` pasan;
- las suites existentes que ejercitan `cmg_estado_ci` (`-github`, `-solo-parche`, `-pendientes`) siguen en verde sin
  haberlas editado;
- `git diff --stat 6adfec2 -- . ':!.superpowers'` muestra solo `ci-xeon/cve-merge-gate` y el `.bats` nuevo;
- `grep -c solo_skipped ci-xeon/cve-merge-gate` da 5 (jq, validación, dos brazos del `case` y el comentario) y ningún
  llamador de `cmg_estado_ci` compara contra `solo_skipped`.

Commit (local, sin push, sin líneas de atribución a IA ni `Co-Authored-By`):
`git commit --only -m "fix(ci-xeon): un CI saltado entero (todo skipped) ya no cuenta como verde en cve-merge-gate" -- ci-xeon/cve-merge-gate ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats`

Cuerpo del commit, una línea con el porqué: un PR cuyo CI se salta entero se fusionaba a develop sin nada probado;
verde exige ahora al menos un check aprobado.

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh merge-gate-todo-skipped final 'set -o pipefail; s="$(mktemp)"; trap "rm -f \"$s\"" EXIT; bats ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats && shellcheck -x ci-xeon/cve-merge-gate ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats && { ~/bin/carga-segura final-merge-gate-todo-skipped -- bats tests/ publicar-ramas/tests/ ci-xeon/tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/merge-gate-todo-skipped/linea-base-rojos.txt && ~/bin/carga-segura rtf-merge-gate-todo-skipped -- red-team-fuzzer . && ~/bin/carga-segura upd-merge-gate-todo-skipped -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: exit 0. Los rojos de la suite completa son exactamente los de `linea-base-rojos.txt` (medidos en
`6adfec2` antes de tocar nada; ninguno es de `ci-xeon/tests/`), y los dos escáneres no dan ningún hallazgo ALTO.
`linea-base-rojos.txt` lo dejó el arquitecto: no se edita.

## Fuera de alcance

- Cualquier archivo que no sea `ci-xeon/cve-merge-gate` y `ci-xeon/tests/test-cve-merge-gate-todo-skipped.bats`. En
  particular no se editan `ci-xeon/tests/cmg-ayudante.bash`, `ci-xeon/tests/stubs-cmg/gh` ni los `.bats` existentes.
- Los llamadores de `cmg_estado_ci` (`cmg_pr_elegible`, `cmg_post_merge`, pendientes, `--informe`) y sus mensajes: ya
  tratan `indeterminado` fallando cerrado.
- La exclusión de los checks «Dependabot» (línea 414) y la regla de «la corrida más nueva manda» (línea 415).
- `gate-8a51.sh` (`gate_checks_verdes`, líneas 80-93), `merge-4a.sh` y `produccion-2026-10-1*.sh`: tienen la misma
  condición «todo success|skipped» y el mismo hueco, pero son otro gate con otros llamadores; va en un carril aparte
  que decide César.
- `merge-gated.sh`, `mavis-main-gate`, `ci-xeon/despachador.sh`, `ci-xeon/instalar-cve-merge-gate.sh` y la unidad
  instalada en el Xeon: no se reinstala ni se despliega nada.
- Los archivos de la skill `minimax-con-arquitecto-claude` y de `~/.local/share/arquitecto-carriles`.
- Push, PR, CI, tags y cualquier llamada real a GitHub (los tests usan el `gh` falso; nunca `gh auth switch`).
- Arreglar los rojos preexistentes de `linea-base-rojos.txt`.

PLAN_LISTO
