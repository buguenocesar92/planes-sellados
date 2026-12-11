# Plan verificar-pr: evidencia remota de CI que la compuerta pueda creer

Worktree: `/home/cesar/ai-worktrees/config-claude-verificar-pr`. Rama `feature/verificar-pr`, sacada de `main` en `b58f9d5`.

Pedido del coordinador (dev-8a / dev-1f, 2-dic): desde que César prohibió la carga en el Xeon, las tareas que necesitan
Postgres, MariaDB, docker o una suite pesada se verifican en GitHub Actions con
`verificar.sh <slug> <N|final> '<comando gh>'`. Hoy cada sesión arma ese comando a mano y es fácil equivocarse (ya se
difundió una línea que siempre salía 0).

## Diagnóstico

- `gh pr checks <N> --watch` sale 0 aunque haya checks **cancelados** (falso verde en seguridad #328, 25-nov) y no dice
  sobre qué sha corrió: un PR cuyo `headRefOid` no es el `HEAD` local prueba otro código.
- Sin `--watch`, un check pendiente sale con 8; con la API limitada (403) la lista sale vacía (falso verde del 24-nov si
  se lee con jq propio).
- `comprobar-entrega.sh` no ejecuta nada (lee archivos): la garantía tiene que estar en el comando registrado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un script lineal de comprobaciones con códigos de salida.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/verificar-pr.sh` (nuevo, ejecutable),
  `skills/minimax-con-arquitecto-claude/tests/verificar-pr.bats` (nuevo, contenido exacto de abajo, no se modifica) y
  `skills/minimax-con-arquitecto-claude/SKILL.md` (solo el párrafo de la Tarea 2).
- Prohibido: red real (`gh` real, `curl`), docker, `.env`, `~/.config-claude` (instalación viva) y sus hooks, inspeccionar
  procesos ajenos, editar `verificacion.txt` a mano, `gh auth switch`, push, `pkill -f`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: `scripts/verificar-pr.sh`

**Uso:** `bash verificar-pr.sh <N> -R <dueño>/<repo>`. Se corre desde la raíz del repo local (el HEAD que se compara).

**Criterios de aceptación:**
1. Valida argumentos: `N` entero positivo (`^[1-9][0-9]*$`), `-R` obligatorio con `^[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$`.
   Cualquier otro argumento o forma → mensaje de uso a stderr y salida 64.
2. Espera los checks: `gh pr checks N -R R --watch --interval I --fail-fast`, con `I` = `VERIFICAR_PR_INTERVALO`
   (por omisión 300; si no es entero positivo, salida 64). Si sale ≠ 0, imprime
   `verificar-pr: gh pr checks salió <rc>` a stderr y sale con ese mismo código.
3. Compara el sha: `gh pr view N -R R --json headRefOid -q .headRefOid` contra `git rev-parse HEAD`. Si difieren (o
   alguno está vacío): `verificar-pr: headRefOid <remoto> distinto de HEAD <local>` a stderr, salida 3.
4. Exige todos los buckets: `gh pr checks N -R R --json bucket,name -q '.[] | "\(.bucket)\t\(.name)"'`. Si sale ≠ 0 →
   salida con ese código. Si la lista está vacía → `verificar-pr: el PR no tiene checks` a stderr, salida 4. Si algún
   bucket no es exactamente `pass` o `skipping` → una línea `verificar-pr: check <name> en <bucket>` por cada uno a
   stderr y salida 5.
5. Éxito: imprime en stdout exactamente `VERIFICAR_PR_OK pr=<N> repo=<R> sha=<HEAD>` y sale 0.
6. Nunca llama `gh auth switch` ni lee tokens: usa la cuenta que trae el entorno (`GH_TOKEN` si viene).
7. `set -uo pipefail`, `shellcheck -S warning` limpio.

**Test de aceptación (contenido exacto de `tests/verificar-pr.bats`):**

```bash
#!/usr/bin/env bats
load aislar
SCRIPT="$BATS_TEST_DIRNAME/../scripts/verificar-pr.sh"

setup() {
  aislar_entorno
  export REPO="$BATS_TEST_TMPDIR/repo"
  git init -q "$REPO"; cd "$REPO"
  git -c user.name=t -c user.email=t@example.com commit -q --allow-empty -m inicial
  export HEAD_LOCAL; HEAD_LOCAL="$(git rev-parse HEAD)"
  mkdir -p "$BATS_TEST_TMPDIR/bin"
  export GH_LOG="$BATS_TEST_TMPDIR/gh.log"
  # gh falso: --watch sale con FAKE_WATCH_RC; pr view imprime FAKE_HEAD; checks --json imprime FAKE_BUCKETS.
  cat >"$BATS_TEST_TMPDIR/bin/gh" <<'GH'
#!/usr/bin/env bash
printf '%s\n' "$*" >>"$GH_LOG"
case " $* " in
  *" auth "*) exit 99 ;;
  *" checks "*"--watch"*) exit "${FAKE_WATCH_RC:-0}" ;;
  *" view "*) printf '%s\n' "${FAKE_HEAD-}" ;;
  *" checks "*"--json"*) printf '%b' "${FAKE_BUCKETS-}"; exit "${FAKE_JSON_RC:-0}" ;;
  *) exit 98 ;;
esac
GH
  chmod +x "$BATS_TEST_TMPDIR/bin/gh"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  export FAKE_HEAD="$HEAD_LOCAL"
  export FAKE_BUCKETS='pass\tbuild\nskipping\tdeploy\n'
}

@test "todo en pass/skipping y sha igual: sale 0 con la marca" {
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 0 ]
  [[ "$output" == *"VERIFICAR_PR_OK pr=5 repo=dueno/repo sha=$HEAD_LOCAL"* ]]
  grep -q -- 'pr checks 5 -R dueno/repo --watch --interval 300 --fail-fast' "$GH_LOG"
}

@test "el intervalo se puede bajar con VERIFICAR_PR_INTERVALO" {
  VERIFICAR_PR_INTERVALO=7 run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 0 ]
  grep -q -- '--interval 7 ' "$GH_LOG"
}

@test "un check cancelado da 5 aunque gh pr checks salga 0" {
  export FAKE_BUCKETS='pass\tbuild\ncancel\ttests\n'
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 5 ]
  [[ "$output" == *"check tests en cancel"* ]]
  [[ "$output" != *VERIFICAR_PR_OK* ]]
}

@test "un check pendiente o fallido también da 5" {
  export FAKE_BUCKETS='pending\tlint\nfail\ttests\n'
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 5 ]
  [[ "$output" == *"check lint en pending"* ]]
  [[ "$output" == *"check tests en fail"* ]]
}

@test "headRefOid distinto de HEAD da 3" {
  export FAKE_HEAD=0000000000000000000000000000000000000000
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 3 ]
  [[ "$output" == *"distinto de HEAD"* ]]
}

@test "headRefOid vacío da 3" {
  export FAKE_HEAD=''
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 3 ]
}

@test "sin checks da 4" {
  export FAKE_BUCKETS=''
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 4 ]
  [[ "$output" == *"no tiene checks"* ]]
}

@test "si la espera falla, sale con su código y no sigue" {
  export FAKE_WATCH_RC=8
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 8 ]
  [[ "$output" == *"gh pr checks salió 8"* ]]
  ! grep -q -- 'view' "$GH_LOG"
}

@test "si la lista de buckets falla (API limitada), sale con su código" {
  export FAKE_JSON_RC=1 FAKE_BUCKETS=''
  run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 1 ]
  [[ "$output" != *VERIFICAR_PR_OK* ]]
}

@test "argumentos inválidos dan 64 sin llamar a gh" {
  for args in "" "abc -R dueno/repo" "0 -R dueno/repo" "5" "5 -R" "5 -R dueno" "5 -R 'du eno/repo'" "5 -R dueno/repo extra" "5 -R 'dueno/repo;id'"; do
    eval "run bash \"\$SCRIPT\" $args"
    [ "$status" -eq 64 ]
  done
  VERIFICAR_PR_INTERVALO=x run bash "$SCRIPT" 5 -R dueno/repo
  [ "$status" -eq 64 ]
  [ ! -s "$GH_LOG" ]
}

@test "nunca cambia de cuenta de gh" {
  run bash "$SCRIPT" 5 -R dueno/repo
  ! grep -q '^auth' "$GH_LOG"
  ! grep -q 'auth switch' "$SCRIPT"
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh verificar-pr 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-pr.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh verificar-pr 1 'bats skills/minimax-con-arquitecto-claude/tests/verificar-pr.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar-pr.sh'` sale 0.

**Corrección del arquitecto (ronda 2, 2-dic):** la versión original de este test traía `"5 -R dueno/repo;id"` sin
comillas internas. Dentro de `eval`, el `;` separa comandos: corría `run … 5 -R dueno/repo` (argumentos válidos) y
luego `id`, así que el caso nunca podía dar 64. El constructor lo citó (`"5 -R 'dueno/repo;id'"`), que es lo que el caso
quiere probar (un repo con `;` se rechaza). Este plan adopta esa línea; no es una desviación del constructor.

**Criterio adicional (revisión 2 de Codex):** si `gh pr view` sale ≠ 0, `verificar-pr.sh` sale de inmediato con 3 (sin
seguir a los buckets), con un test de regresión en un archivo nuevo `tests/verificar-pr-vista.bats` (el gh falso del
setup de `verificar-pr.bats` se puede copiar; `pr view` debe salir 1 imprimiendo el sha local). Verificación: rojo
`bash $S/verificar.sh verificar-pr 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/verificar-pr-vista.bats'` ≠ 0
antes del arreglo, y verde
`bash $S/verificar.sh verificar-pr 1 'bats skills/minimax-con-arquitecto-claude/tests/verificar-pr.bats skills/minimax-con-arquitecto-claude/tests/verificar-pr-vista.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/verificar-pr.sh'` sale 0.
El constructor no corre `claude-arquitecto.sh revisar/confirmar`, ni `gh`, ni commitea `.superpowers/`.

## Tarea 2: documentarlo en `SKILL.md`

En la sección del paso de verificación (donde se explica `verificar.sh`), agregar un párrafo que diga: cuando la tarea
necesita base de datos, docker o una suite pesada (prohibidos en el Xeon desde el 2-dic), la evidencia es
`bash $S/verificar.sh <slug> <N|final> 'bash $S/verificar-pr.sh <PR> -R <dueño>/<repo>'`, sobre un PR (borrador vale)
cuyo HEAD es el commit de la tarea; para el rojo, un commit con solo el test y `--rojo`; códigos 3 (sha distinto),
4 (sin checks), 5 (algún check no está en pass/skipping), 64 (uso); intervalo `VERIFICAR_PR_INTERVALO` (300 s por
omisión, no bajarlo en uso real). Debe aparecer literal `verificar-pr.sh <PR> -R`.

**Verificación:**
- Verde: `bash $S/verificar.sh verificar-pr 2 'grep -qF "verificar-pr.sh <PR> -R" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/verificar-pr.bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh verificar-pr final 'red-team-fuzzer .'`
- `bash $S/verificar.sh verificar-pr final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Que `comprobar-entrega.sh` reconozca o exija `verificar-pr.sh` (va con el plan `compuerta-marcas`).
- Reintento automático cuando GitHub todavía no registró los workflows («no checks reported»): falla seguro y se
  reintenta a mano.

PLAN_LISTO
