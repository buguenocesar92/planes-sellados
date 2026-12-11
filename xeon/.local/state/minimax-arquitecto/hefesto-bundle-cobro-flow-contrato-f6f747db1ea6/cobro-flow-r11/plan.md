# Plan: cobro-flow-r11 (hefesto-bundle): la respuesta inválida de Flow conserva la clave del buzón (la aserción imposible de r5)

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **pagos Flow** (contrato) y CI. Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, HEAD `4789fc1`
(PR #16 a develop). Base de sellado `d5e5ced` (la revisión cubre r3–r11).

## Crítica del plan: Opus (agy sin sesión, 4-dic; Codex sin cuota hasta las 10:48, «You've hit your usage limit»); ARQ_CRITICA_PLAN=0 por la excepción de Brain, con Opus como relevo de la orden del coordinador. Veredicto literal en .superpowers/minimax/cobro-flow-r11/critica-opus-20261204.md.

## Respuesta a la crítica de Opus (4-dic, una pasada, `CRITICA: OBJECIONES`, 3 puntos)

1. `! grep` no falla dentro de un test de bats (set -e ignora comandos negados): INCORPORADA, `if grep …; then false; fi`.
   La misma clase existe en `tests/estaticos/n8n.bats:28,34,54,514`, `n8n-nodos.bats:78` y en los bats de r9/r10: queda
   anotada para un r12, fuera de este alcance.
2. La frase «si escribiera la clave canónica, la igualdad falla» prometía de más: INCORPORADA, diagnóstico y commit
   reescritos con el alcance real de la aserción. El guardián por jq de las conexiones queda RECHAZADO aquí (fuera de
   alcance: el orden ya lo cubren `:131` y `:140`).
3. El alcance no comprobaba la línea añadida: INCORPORADA (`grep -qE "^[+] …token_hash…"` en el Verde 2; ERE porque la línea lleva comillas simples).

## Datos de cliente: no

## Diagnóstico (corrida 47319527781, cabeza 4789fc1)

- Con r10 la infraestructura del job «n8n contrato Flow (contenedores)» funciona: corren los 61 tests reales. Fallan 5,
  los de r5: `getStatus` sin `status`, con `status` nulo y con `flowOrder` decimal, texto o nulo
  (`tests/n8n/95_contrato_flow.bats`, todos por `respuesta_invalida`).
- El diagnóstico de cada uno muestra `evento=[rejected|respuesta de Flow inválida] pago=[pending 100000] verified=0
  mismatch=0 ignored=0 workflow.error=0`: el workflow rechaza bien. Falla `tests/n8n/contrato_flow.bash:132`:
  `[ "$(sql "SELECT count(*) FROM webhook_events WHERE id = $ev AND external_event_id IS NULL")" = 1 ]`.
- Esa aserción es imposible: `webhook_events.external_event_id` es `text NOT NULL`
  (`tests/n8n/fixtures/hefesto-registro/migraciones/0001_esquema.sql:534`) y el buzón crea el evento con
  `'token:' || h.hash` (`n8n/workflows/00-flow-buzon.json`, el `INSERT INTO webhook_events`). La rama inválida
  (`n8n/workflows/01-flow-procesar.json:175`) solo cambia `status`, `processed_at` y `last_error`. La clave canónica
  `'payment:<flowOrder>:status:<n>'` (`:235`) va después y no se alcanza. El error es del plan r5 (`plan.md:84`), que pidió
  `external_event_id IS NULL` cuando quería decir «sin clave canónica».
- Arreglo: la aserción exige lo que el contrato quiere decir, que el evento conserva la clave del buzón:
  `external_event_id = 'token:' || token_hash`. El workflow no se toca. Alcance honesto: en estos 5 casos la clave
  canónica no podría escribirse de todos modos (k nulo choca con NOT NULL; `123.5`/`"abc"` fallan en `$2::bigint`), así
  que esta aserción documenta el estado final y no protege el orden de los nodos; el orden ya lo cubren el estado
  `rejected` (`:131`) y `errores_wf` sin cambio (`:140`).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es una línea de un test de contrato.

## Restricciones del constructor (obligatorias; la Tarea 1 completa es del constructor)

- Constructor: **sonnet headless** (relevo declarado: Codex sin cuota hasta las 10:48 del 4-dic). MiniMax prohibido (zona
  sensible).
- Prohibido al constructor: red (`git fetch`/`pull`), push, PR, tags, `gh pr merge`, merge o push a develop o main,
  `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`,
  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
- Solo se tocan `tests/n8n/contrato_flow.bash` (solo la línea 132) y el archivo nuevo
  `tests/estaticos/contrato-flow-clave-token.bats`. Los bats corren con `env LC_ALL=C`.
- Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`. `verificacion.txt` solo lo anexa
  `verificar.sh`. Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: la respuesta inválida de Flow exige la clave del buzón, no un external_event_id nulo

Archivos: `tests/estaticos/contrato-flow-clave-token.bats` (nuevo), `tests/n8n/contrato_flow.bash` (`:132`).

Test primero, `tests/estaticos/contrato-flow-clave-token.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# contrato_flow.bash, respuesta_invalida: un getStatus inválido se rechaza antes de la clave canónica, así que el evento
# conserva la clave del buzón ('token:' || token_hash). webhook_events.external_event_id es NOT NULL: la aserción
# «external_event_id IS NULL» de r5 nunca podía cumplirse y tumbó cinco tests en GitHub (PR #16, corrida 47319527781).

setup() {
  R="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  C="$R/tests/n8n/contrato_flow.bash"
}

@test "contrato Flow: la respuesta inválida exige la clave del buzón, no un external_event_id nulo" {
  if grep -qF 'external_event_id IS NULL' "$C"; then false; fi
  l="$(grep -nxF "  [ \"\$(sql \"SELECT count(*) FROM webhook_events WHERE id = \$ev AND external_event_id = 'token:' || token_hash\")\" = 1 ]" "$C" | cut -d: -f1)"
  f="$(grep -nxF 'respuesta_invalida() {' "$C" | cut -d: -f1)"
  a="$(grep -nF "action = 'flow.invalid_response'" "$C" | cut -d: -f1)"
  [ "$(printf '%s\n' "$l" | grep -c .)" = 1 ]
  [ "$(printf '%s\n' "$f" | grep -c .)" = 1 ]
  [ "$(printf '%s\n' "$a" | grep -c .)" = 1 ]
  [ "$f" -lt "$l" ]
  [ "$l" -lt "$a" ]
}

@test "contrato Flow: el esquema exige external_event_id y el buzón lo crea como 'token:' || hash" {
  grep -qE '^  external_event_id +text NOT NULL,' "$R/tests/n8n/fixtures/hefesto-registro/migraciones/0001_esquema.sql"
  grep -qF "SELECT 'flow', 'token:' || h.hash, \$2, h.hash, 'received' FROM h" "$R/n8n/workflows/00-flow-buzon.json"
}
```

Rojo (antes de tocar `contrato_flow.bash`; falla exactamente el primer test):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-clave-token.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "contrato Flow: la respuesta inválida exige la clave del buzón, no un external_event_id nulo|"'`

Implementación (solo esta línea; el resto del archivo no cambia):
- `contrato_flow.bash:132`, que hoy es
  `  [ "$(sql "SELECT count(*) FROM webhook_events WHERE id = $ev AND external_event_id IS NULL")" = 1 ]`, queda:
  `  [ "$(sql "SELECT count(*) FROM webhook_events WHERE id = $ev AND external_event_id = 'token:' || token_hash")" = 1 ]`

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 1 'o="$(env LC_ALL=C bats tests/estaticos/contrato-flow-clave-token.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 10 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/contrato_flow.bash && bash -n tests/n8n/contrato_flow.bash'`

Commit, en una sola invocación de shell, literal:
`git add -- tests/estaticos/contrato-flow-clave-token.bats && m="$(mktemp)" && printf '%s\n\n%s\n' "test(pagos): la respuesta inválida de Flow conserva la clave del buzón en el contrato" "La aserción external_event_id IS NULL de r5 nunca podía cumplirse: la columna es NOT NULL y el buzón crea el evento con 'token:' || hash. Tumbó cinco tests del job de contenedores aunque el rechazo funcionaba. Ahora el contrato exige que el evento conserve la clave del buzón." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/n8n/contrato_flow.bash tests/estaticos/contrato-flow-clave-token.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit:
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 1 'git merge-base --is-ancestor 4789fc1 HEAD && test "$(git rev-list --count 4789fc1..HEAD)" = 1 && git diff -U0 HEAD~1 HEAD -- tests/n8n/contrato_flow.bash | grep -qxF -e "-  [ \"\$(sql \"SELECT count(*) FROM webhook_events WHERE id = \$ev AND external_event_id IS NULL\")\" = 1 ]" && git diff -U0 HEAD~1 HEAD -- tests/n8n/contrato_flow.bash | grep -qE "^[+]  \[ .*WHERE id = .ev AND external_event_id = .token:. [|][|] token_hash.\). = 1 \]\$" && test "$(git log -1 --format=%s)" = "test(pagos): la respuesta inválida de Flow conserva la clave del buzón en el contrato" && git log -1 --format=%b | grep -qF "nunca podía cumplirse" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/contrato-flow-clave-token.bats tests/n8n/contrato_flow.bash " && test "$(git diff --numstat HEAD~1 HEAD -- tests/n8n/contrato_flow.bash | cut -f1,2)" = "$(printf "1\t1")" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor)

Desde un shell de fondo SIN tope de tiempo, de a una y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r11-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r11-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r11-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r11-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
8. `git merge-base --is-ancestor d5e5ced HEAD && git merge-base --is-ancestor 060a4dd HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto (lo registra el ARQUITECTO tras el push de la rama del PR #16, acción autorizada por el coordinador; `GH_TOKEN`
se obtiene dentro del comando y nunca se imprime). Salida esperada: 0, con los dos jobs de `ci.yml` en `pass` (prueba de
ejecución real de los 61 tests de contenedores):
```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r11 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

## Fuera de alcance

- Cualquier cambio a los workflows de n8n, al harness o a otros tests de n8n. Si el job de contenedores cae en otro
  punto, va en un r12 con su log.

PLAN_LISTO
