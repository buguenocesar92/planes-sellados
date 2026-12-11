# Plan critica-obligatoria: sin crítica en zona sensible no se sella, y revisar exige la crítica registrada

Worktree: `/home/cesar/ai-worktrees/config-claude-critica-obligatoria`, rama `feature/critica-obligatoria`, sacada de
`main` instalado `e24892b`.

Hallazgo (Brain, 3-dic): desde el 2-dic varias sesiones sellaban con `ARQ_CRITICA_PLAN=0` por costumbre y decenas de
planes, varios de zona sensible, quedaron sin crítica. Hoy `ARQ_CRITICA_PLAN=0` no pide nada: el «porqué escrito en el
plan» es solo un consejo del mensaje, y `revisar` no mira si hubo crítica. Este carril endurece; no afloja nada.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1314-1331` (`sellar`): con `ARQ_CRITICA_PLAN=0`
  escribe `omitida` en `$STATE/critico-plan.txt` y sella, sin motivo y sin mirar la zona.
- `claude-arquitecto.sh:1276-1297` (`planificar`): sella con `sellar_plan` sin pasar por la crítica de la cadena.
- `claude-arquitecto.sh:1067-1069` (`hacer_revision`): solo exige `plan.md` y `base.txt`; no mira `critico-plan.txt`.
- `scripts/criticos.sh:438-478` (`criticar_plan`): con respuesta (OK u OBJECIONES) escribe `<critico>[ <modelo>]` en
  `critico-plan.txt`; sin respuesta, `ninguno`. Los críticos válidos son `gemini`, `copilot`, `deepseek` y `opus`.
- `scripts/comun.sh:93-97` (`archivos_sensibles`): filtra rutas por stdin contra `zonas-sensibles.txt`.
- `tests/aislar.bash:31`: las suites sellan con `ARQ_CRITICA_PLAN=0`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una guarda de entrada en `sellar`/`planificar` y otra en
  `revisar`; se extrae una función para no duplicar la de `sellar` en `planificar`.

## Reglas para el constructor

- Solo este worktree. Archivos permitidos, y nada más:
  - `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh`
  - `skills/minimax-con-arquitecto-claude/tests/critica-obligatoria.bats` (nuevo, contenido exacto, no se modifica)
  - `skills/minimax-con-arquitecto-claude/tests/aislar.bash` (dos cambios exactos, Tarea 1)
  - `skills/minimax-con-arquitecto-claude/tests/criticos.bats` (una aserción exacta, Tarea 1)
  - `skills/minimax-con-arquitecto-claude/SKILL.md` (Tarea 2)
- Si con estos cambios la suite completa tiene algún `not ok` que no sea de los listados, **no** se toca ese test:
  `bloqueo.md` con el nombre del test, su salida y la causa.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar`, `criticar` o `planificar` fuera de los
  tests; `gh`; push; commitear algo bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker;
  subir `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr
  verificaciones que este plan no pide; agregar variables que apaguen estas guardas. Si una verificación se corta, no
  se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh critica-obligatoria <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: la crítica no se omite en zona sensible ni sin motivo, y revisar la exige

**Criterios de aceptación (`claude-arquitecto.sh`):**

1. Función nueva `_plan_zonas_sensibles <plan>`: extrae del plan los tokens con forma de ruta
   (`grep -oE '[[:alnum:]_.~-]*(/[[:alnum:]_.-]+)+/?|[[:alnum:]_-]+\.[[:alpha:]][[:alnum:]]{0,5}'`), los pasa por
   `archivos_sensibles` y los imprime ordenados y sin repetir (`sort -u`). Sin coincidencias no imprime nada y sale 0.
2. Función nueva `_critica_antes_de_sellar <plan>` con la lógica actual de `sellar` (líneas 1314-1331), más:
   - Con `ARQ_CRITICA_PLAN=0`, **antes** de escribir nada en `$STATE`:
     - si `_plan_zonas_sensibles` imprime algo: stderr
       `PLAN EN ZONA SENSIBLE: no se puede omitir la crítica (ARQ_CRITICA_PLAN=0). Rutas: <rutas separadas por espacio>`
       y sale 1;
     - si `ARQ_CRITICA_MOTIVO` no calza con `^[^[:cntrl:]]{15,300}$`: stderr
       `ARQ_CRITICA_PLAN=0 exige ARQ_CRITICA_MOTIVO (15 a 300 caracteres, una línea) con el porqué de omitir la crítica`
       y sale 1.
   - Si pasa, escribe `omitida: <ARQ_CRITICA_MOTIVO>` en `$STATE/critico-plan.txt` (en vez de `omitida`) e imprime
     en stderr `CRITICA OMITIDA: <motivo>`.
   - Con `ARQ_CRITICA_PLAN=1`, el comportamiento es el de hoy (rc 0 sigue, 2 sale 2, otro sale con su rc y el mensaje
     `PLAN SIN CRÍTICA`), y el mensaje de `PLAN SIN CRÍTICA` y el de `PLAN OBJETADO` nombran
     `ARQ_CRITICA_PLAN=0 con ARQ_CRITICA_MOTIVO (no vale en zona sensible)` en vez de «el porqué escrito en el plan».
3. `sellar` llama a `_critica_antes_de_sellar "$WORK/plan.md"` en lugar del bloque actual; el resto igual.
4. `planificar`: en vez de `sellar_plan "$STATE/plan-nuevo.md"`, copia `plan-nuevo.md` a `$WORK/plan.md`, llama a
   `_critica_antes_de_sellar "$WORK/plan.md"` (si falla, el plan queda en `$WORK/plan.md` sin sellar y se sale con ese
   rc) y luego `sellar_plan "$WORK/plan.md"`. El manejo de `critica-pendiente.tmp`, `arquitecto-plan.txt` y los
   mensajes siguientes no cambia.
5. `hacer_revision`: justo después de la comprobación de `plan.md`/`base.txt` (línea 1069) y **solo** con
   `modo == revisar`, antes de calcular rondas, compuertas o llamar a un modelo: la primera línea de
   `$STATE/critico-plan.txt` tiene que calzar con `^(gemini|copilot|deepseek|opus)( [^[:space:]]+)?$`, o con
   `^omitida: [^[:cntrl:]]{15,300}$` **y** `_plan_zonas_sensibles "$STATE/plan.md"` vacío. Si no (archivo ausente,
   `ninguno`, `omitida` a secas, motivo corto, omisión con el plan en zona sensible): stderr
   `PLAN SIN CRÍTICA REGISTRADA para '<slug>' (critico-plan.txt: <primera línea o «ausente»>): vuelve a sellar con crítica`
   y sale **1**, sin escribir `revision-*.md` ni `ronda.txt`.
6. `ARQ_CRITICA_MOTIVO` no se valida en `_validar_entorno` (solo importa con `ARQ_CRITICA_PLAN=0`).
7. **Solo para planes sellados con esta regla** (decisión de Brain, 3-dic: no trabar el release de seguridad ni los
   carriles ya sellados sin crítico disponible). `sellar_plan` escribe `regla-critica-v1` en
   `$STATE/critica-regla.txt` en cada sellado (lo usan `sellar` y `planificar`). En `hacer_revision` (criterio 5), si
   el registro no es válido **y** `$STATE/critica-regla.txt` no existe (plan sellado antes de instalar la regla), no
   se sale: stderr `AVISO: sellado sin crítica antes de la regla (critico-plan.txt: <primera línea o «ausente»>)`, una
   línea `<fecha -Iseconds> revisar critica-anterior-a-la-regla` anexada a `$STATE/consultas.log`, y la revisión
   sigue como hoy. Con `critica-regla.txt` presente, el criterio 5 se aplica sin excepción.
8. **Borrar el marcador no anula la regla** (Brain, 3-dic). `sellar_plan`, además, escribe `date +%s` en
   `$ARQ_GLOBAL/regla-critica-desde.txt` **solo si no existe** (marca de instalación: el primer sello con la regla;
   nunca se reescribe). En `hacer_revision`, si falta `$STATE/critica-regla.txt`, existe
   `$ARQ_GLOBAL/regla-critica-desde.txt` con un entero, y el mtime de `$STATE/base.txt` (`stat -c %Y`) es **mayor o
   igual** que esa marca: stderr
   `MARCADOR DE CRÍTICA AUSENTE para '<slug>': el plan se selló con la regla (base.txt posterior a la instalación) y falta critica-regla.txt`
   y sale **1**, sin escribir `revision-*.md` ni `ronda.txt`, aunque el registro de crítica sea válido. Solo cuando
   falta la marca global o el sello es anterior a ella se aplica el AVISO del criterio 7.

**Ajustes de tests existentes (exactos, nada más):**

- `tests/aislar.bash`: agregar `ARQ_CRITICA_MOTIVO` a la lista del `unset` (después de `ARQ_CRITICA_PLAN`) y, justo
  después de `export ARQ_CRITICA_PLAN=0`, la línea
  `export ARQ_CRITICA_MOTIVO="suites aisladas: la crítica se prueba aparte"`.
- `tests/criticos.bats` (test «t1: ARQ_CRITICA_PLAN=0 …»): `[ "$(cat "$(estado)/critico-plan.txt")" = omitida ]` →
  `[ "$(cat "$(estado)/critico-plan.txt")" = "omitida: $ARQ_CRITICA_MOTIVO" ]`.

**Test nuevo `tests/critica-obligatoria.bats`, contenido exacto:**

```bash
#!/usr/bin/env bats
# Crítica obligatoria: con ARQ_CRITICA_PLAN=0, sellar/planificar rechazan un plan en zona sensible y exigen
# ARQ_CRITICA_MOTIVO; revisar exige una crítica (o una omisión con motivo fuera de zona) registrada.

bats_require_minimum_version 1.5.0
load aislar

ARQ="$BATS_TEST_DIRNAME/../scripts/claude-arquitecto.sh"
SECCION=$'\n## Patrones de diseño (Refactoring Guru)\n\n- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa, no un problema de estructura.\n'
MOTIVO_OK="objeción falsa del crítico, ver nota del plan"

setup() {
  aislar_entorno
  export MOCKDIR="$BATS_TEST_TMPDIR/bin"; mkdir -p "$MOCKDIR"
  cat > "$MOCKDIR/claude" <<'EOF'
#!/usr/bin/env bash
echo x >> "$BATS_TEST_TMPDIR/claude.llamadas"
printf '%s\n' "$MOCK_SALIDA"
EOF
  chmod +x "$MOCKDIR/claude"
  export PATH="$MOCKDIR:$PATH" XDG_STATE_HOME="$BATS_TEST_TMPDIR/state" ARQUITECTO_CADENA=claude
  export REPO="$BATS_TEST_TMPDIR/repo"
  git init -q "$REPO"
  git -C "$REPO" -c user.email=t@t -c user.name=t commit -q --allow-empty -m inicial
  cd "$REPO"
  export WORK="$REPO/.superpowers/minimax/demo"
  mkdir -p "$WORK"
}

estado() { find "$XDG_STATE_HOME/minimax-arquitecto" -mindepth 2 -maxdepth 2 -type d -name demo | head -1; }
plan() { printf '## Diagnóstico\nCambiar `%s`.\n\n## Datos de cliente: no\n%s## Tarea 1\nhacer algo\nPLAN_LISTO\n' "$1" "$SECCION" > "$WORK/plan.md"; }
sellado() { [ -n "$(estado)" ] && [ -f "$(estado)/plan.md" ]; }

@test "co1: ARQ_CRITICA_PLAN=0 con el plan en zona sensible: no se sella y nombra la ruta" {
  plan "app/Http/Middleware/VerificarAcceso.php"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" run bash "$ARQ" sellar demo
  [ "$status" -eq 1 ]
  [[ "$output" == *"PLAN EN ZONA SENSIBLE"* ]]
  [[ "$output" == *"app/Http/Middleware/VerificarAcceso.php"* ]]
  ! sellado
}

@test "co2: la skill del arquitecto es zona sensible: tampoco se omite" {
  plan "skills/minimax-con-arquitecto-claude/scripts/verificar.sh"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" run bash "$ARQ" sellar demo
  [ "$status" -eq 1 ]
  [[ "$output" == *"PLAN EN ZONA SENSIBLE"* ]]
  ! sellado
}

@test "co3: fuera de zona, ARQ_CRITICA_PLAN=0 sin motivo o con motivo corto no sella" {
  plan "src/a.php"
  unset ARQ_CRITICA_MOTIVO
  run bash "$ARQ" sellar demo
  [ "$status" -eq 1 ]
  [[ "$output" == *"exige ARQ_CRITICA_MOTIVO"* ]]
  ! sellado
  ARQ_CRITICA_MOTIVO="porque sí" run bash "$ARQ" sellar demo
  [ "$status" -eq 1 ]
  ! sellado
}

@test "co4: fuera de zona y con motivo, sella y registra la omisión con su motivo" {
  plan "src/a.php"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" run bash "$ARQ" sellar demo
  [ "$status" -eq 0 ]
  sellado
  [ "$(cat "$(estado)/critico-plan.txt")" = "omitida: $MOTIVO_OK" ]
  [[ "$output" == *"CRITICA OMITIDA: $MOTIVO_OK"* ]]
}

@test "co5: planificar pasa por la misma guarda: en zona sensible no sella y deja el plan en WORK" {
  export MOCK_SALIDA=$'## Diagnóstico\nCambiar `routes/web.php`.\n'"$SECCION"$'## Tarea 1\nhacer algo\nPLAN_LISTO'
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 1 ]
  [[ "$output" == *"PLAN EN ZONA SENSIBLE"* ]]
  ! sellado
  grep -qF 'routes/web.php' "$WORK/plan.md"
}

@test "co6: planificar fuera de zona registra la omisión con motivo" {
  export MOCK_SALIDA=$'## Diagnóstico\nCambiar `src/a.php`.\n'"$SECCION"$'## Tarea 1\nhacer algo\nPLAN_LISTO'
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" run bash "$ARQ" planificar demo "x"
  [ "$status" -eq 0 ]
  sellado
  [ "$(cat "$(estado)/critico-plan.txt")" = "omitida: $MOTIVO_OK" ]
}

@test "co7: revisar sin crítica registrada (ausente, ninguno, omitida a secas) sale 1 sin gastar ronda ni modelo" {
  plan "src/a.php"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" bash "$ARQ" sellar demo
  s="$(estado)"
  for r in AUSENTE ninguno omitida "omitida: corto"; do
    if [ "$r" = AUSENTE ]; then rm -f "$s/critico-plan.txt"; else printf '%s\n' "$r" > "$s/critico-plan.txt"; fi
    run bash "$ARQ" revisar demo
    [ "$status" -eq 1 ]
    [[ "$output" == *"PLAN SIN CRÍTICA REGISTRADA"* ]]
  done
  [ -z "$(ls "$s"/revision-*.md 2>/dev/null)" ]
  [ ! -e "$s/ronda.txt" ]
  [ ! -e "$BATS_TEST_TMPDIR/claude.llamadas" ]
}

@test "co8: revisar rechaza una omisión registrada si el plan sellado está en zona sensible" {
  plan "src/a.php"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" bash "$ARQ" sellar demo
  s="$(estado)"
  printf '## Tarea 1\nCambiar `database/migrations/x.php`.\nPLAN_LISTO\n' > "$s/plan.md"
  run bash "$ARQ" revisar demo
  [ "$status" -eq 1 ]
  [[ "$output" == *"PLAN SIN CRÍTICA REGISTRADA"* ]]
}

@test "co9: revisar con crítica registrada o con omisión válida pasa la guarda" {
  plan "src/a.php"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" bash "$ARQ" sellar demo
  s="$(estado)"
  run bash "$ARQ" revisar demo
  [[ "$output" != *"PLAN SIN CRÍTICA REGISTRADA"* ]]
  [ -n "$(ls "$s"/revision-*.md 2>/dev/null)" ]
  printf 'gemini gemini-4-carbon-high\n' > "$s/critico-plan.txt"
  run bash "$ARQ" revisar demo
  [[ "$output" != *"PLAN SIN CRÍTICA REGISTRADA"* ]]
}

@test "co10: un plan sellado antes de la regla (sin critica-regla.txt) pasa con AVISO y queda en el log" {
  plan "src/a.php"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" bash "$ARQ" sellar demo
  s="$(estado)"
  [ "$(cat "$s/critica-regla.txt")" = regla-critica-v1 ]
  rm -f "$s/critica-regla.txt"
  # La regla se instaló DESPUÉS de este sello: el plan es anterior a la regla.
  echo $(( $(date +%s) + 3600 )) > "$XDG_STATE_HOME/minimax-arquitecto/regla-critica-desde.txt"
  printf 'omitida\n' > "$s/critico-plan.txt"
  run bash "$ARQ" revisar demo
  [[ "$output" != *"PLAN SIN CRÍTICA REGISTRADA"* ]]
  [[ "$output" != *"MARCADOR DE CRÍTICA AUSENTE"* ]]
  [[ "$output" == *"AVISO: sellado sin crítica antes de la regla (critico-plan.txt: omitida)"* ]]
  grep -q 'revisar critica-anterior-a-la-regla' "$s/consultas.log"
  [ -n "$(ls "$s"/revision-*.md 2>/dev/null)" ]
}

@test "co11: borrar critica-regla.txt de un plan sellado con la regla no la anula: MARCADOR DE CRÍTICA AUSENTE" {
  plan "src/a.php"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" bash "$ARQ" sellar demo
  s="$(estado)"
  g="$XDG_STATE_HOME/minimax-arquitecto/regla-critica-desde.txt"
  [[ "$(cat "$g")" =~ ^[0-9]+$ ]]
  primera="$(cat "$g")"
  ARQ_CRITICA_MOTIVO="$MOTIVO_OK" bash "$ARQ" sellar demo
  [ "$(cat "$g")" = "$primera" ]
  rm -f "$s/critica-regla.txt"
  printf 'gemini gemini-4-carbon-high\n' > "$s/critico-plan.txt"
  run bash "$ARQ" revisar demo
  [ "$status" -eq 1 ]
  [[ "$output" == *"MARCADOR DE CRÍTICA AUSENTE"* ]]
  [ -z "$(ls "$s"/revision-*.md 2>/dev/null)" ]
  [ ! -e "$s/ronda.txt" ]
}
```

**Verificación:**
- Rojo (test commiteado antes del código): `bash $S/verificar.sh critica-obligatoria 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/critica-obligatoria.bats'` ≠ 0.
- Verde: `bash $S/verificar.sh critica-obligatoria 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura critica-obligatoria -- bats skills/minimax-con-arquitecto-claude/tests/'` sale 0 (suite completa de la skill).

## Tarea 2: SKILL.md

En el párrafo de la cadena de críticos (el que dice `$STATE/critico-plan.txt` guarda …), en «Objeción falsa», en el
paso 3 «Sellar» de la Dirección B y en la fila de `ARQ_CRITICA_PLAN` de la tabla de variables: `ARQ_CRITICA_PLAN=0`
exige `ARQ_CRITICA_MOTIVO` (15 a 300 caracteres, queda como `omitida: <motivo>`), no vale si el plan cita una ruta de
zona sensible (`PLAN EN ZONA SENSIBLE`), `planificar` pasa por la misma guarda, y `revisar` sale 1 con
`PLAN SIN CRÍTICA REGISTRADA` si el estado sellado no trae una crítica o una omisión válida; los planes sellados antes
de la regla pasan con `AVISO: sellado sin crítica antes de la regla`, y si a un plan sellado con la regla le falta
`critica-regla.txt`, `revisar` sale 1 con `MARCADOR DE CRÍTICA AUSENTE`. Fila nueva en la tabla para
`ARQ_CRITICA_MOTIVO`.

**Verificación:**
- Verde: `bash $S/verificar.sh critica-obligatoria 2 'grep -qF "ARQ_CRITICA_MOTIVO" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "PLAN EN ZONA SENSIBLE" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "PLAN SIN CRÍTICA REGISTRADA" skills/minimax-con-arquitecto-claude/SKILL.md && grep -qF "MARCADOR DE CRÍTICA AUSENTE" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh critica-obligatoria final 'red-team-fuzzer .'`
- `bash $S/verificar.sh critica-obligatoria final 'universal-pattern-detector --with-semgrep .'` (exigido por la
  compuerta instalada; sobre bash/bats/Markdown analiza 0 archivos: no es evidencia de calidad)
- `bash $S/verificar.sh critica-obligatoria final 'test -z "$(git diff --name-only e24892b..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/claude-arquitecto\.sh|tests/(critica-obligatoria\.bats|aislar\.bash|criticos\.bats)|SKILL\.md)")"'`

## Fuera de alcance

- `ARQ_ZONAS_FILE` sigue pudiendo apuntar a otro archivo de zonas (hueco conocido, igual que en `revisar`): carril
  aparte si Brain lo pide.
- Que `confirmar` repita la guarda (ya pasó por `revisar`).
- Re-criticar los planes viejos en zona sensible (lo ordenan los coordinadores; aquí solo pasan con AVISO, criterio 7).
- Codex como manejador de `criticar` (propuesta de dev-8e): carril aparte.
- Hueco residual conocido: borrar **a la vez** `critica-regla.txt` y la marca global `regla-critica-desde.txt` (o
  tocar el mtime de `base.txt`) devuelve el AVISO. Exige manipular el estado fuera del repo a propósito; igual que el
  espejo.
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
