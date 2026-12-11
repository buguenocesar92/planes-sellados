# Plan: cobro-flow-r8 (hefesto-bundle): el harness de n8n deja en el log por qué no levantó un servicio

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** con contenedores (pagos Flow). Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, HEAD `b716dff`
(PR #16 a develop). Base de sellado `d5e5ced` (la revisión cubre r3–r8).

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en .superpowers/minimax/cobro-flow-r8/critica-codex-20261204.md.

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 10 puntos)

1. `commit --only` con un archivo nuevo sin indexar: INCORPORADA (`git add` antes, en el comando de commit).
2. Ningún test ejercita `docker ps`/`docker logs`: INCORPORADA (test 4 con un `docker` falso y `P` definido).
3. No se prueba que sea el ÚLTIMO intento, ni stdout: INCORPORADA (test 1 con contador: cada intento imprime otra
   cosa por stdout y stderr).
4. «Rojo invertido» (`!=`): RECHAZADA. Con `--rojo`, `verificar.sh:181-184` sale 0 solo si el comando interno FALLA. El
   interno es `test "$f" != "<los tres esperados>"`: falla exactamente cuando los que fallan son los esperados. Es el
   mismo patrón de r7, que registró el rojo como corresponde (`exit=1`).
5. Secretos en el log de Actions: INCORPORADA. Los valores de todas las variables `S_*` de la corrida
   (`harness.sh:99-100`) se tapan con `[secreto]` antes de imprimir nada. Solo se imprimen los logs de los dos hosts del
   despachador (`$P-host`, `$P-host-ded`), no los de n8n ni los de Postgres. El test 4 prueba la redacción.
6. `name=^${P}-` como regex: INCORPORADA. Se filtra por prefijo literal con `awk index()` y los logs se piden por nombre
   exacto.
7. Cuerpo del commit sin verificar: INCORPORADA (el alcance exige la frase «tiempo agotado esperando despachador» en el cuerpo).
8. Referencias: INCORPORADA (`$HOSTC` en `harness.sh:214-220`, `$HOSTD` en `:222-228`, secretos en `:99-100`; el
   archivo de crítica existe).
9. Constructor contra arquitecto: INCORPORADA (aclarado abajo: la Tarea 1 la corre el constructor; las finales y el
   push, el arquitecto).
10. Push y lectura del log: INCORPORADA como acción posterior del arquitecto, fuera de `verificar.sh` y del constructor.
   La autoriza la orden vigente del coordinador (rama del PR #16).

## Datos de cliente: no

## Diagnóstico (verificado en HEAD b716dff)

- El job `n8n contrato Flow (contenedores)` de `.github/workflows/ci.yml` (lo agregó r3, `4634508`) nunca había corrido
  en los runners de GitHub antes del PR #16. En la corrida 47304886389 falló dos veces, igual las dos:
  `[harness] host de tenants (despachador HTTPS con TLS mutuo …)` y a los 39 s `[harness] tiempo agotado esperando
  despachador`. Ocurre antes de correr ningún test. El otro job, «Pruebas y lint», pasa.
- `tests/n8n/harness.sh:52-56`: `esperar` corre el comando con `>/dev/null 2>&1` y, al agotarse, solo dice «tiempo
  agotado». Por eso el log no muestra el error de `curl` (`harness.sh:233-234`) ni el estado o los logs del contenedor
  `$HOSTC` (`harness.sh:214-220`). Sin esa salida, cualquier arreglo es adivinar: este plan solo la hace visible.
  El arreglo del arranque va en un r9, con el log en la mano.
- `harness.sh:22` corre con `set -euo pipefail`; `log` (`:38`) escribe a stderr con el prefijo `[harness] `. `P` (`:25`)
  es el prefijo de todos los contenedores de la corrida. Los secretos de la corrida son `S_*` (`:99-100`, `printf -v`),
  hex de 48 caracteres.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es un cambio local a una función de un script de pruebas.

## Restricciones del constructor (obligatorias; la Tarea 1 completa es del constructor)

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido (zona sensible).
- Prohibido al constructor: red (`git fetch`/`pull`), push, PR, tags, `gh pr merge`, merge o push a develop o main,
  `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`,
  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
- Solo se tocan `tests/n8n/harness.sh` (solo la función `esperar`) y el archivo nuevo
  `tests/estaticos/harness-esperar.bats`. Los bats corren con `env LC_ALL=C`.
- Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`. `verificacion.txt` solo lo anexa
  `verificar.sh`. Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: `esperar` agotado deja la salida del último intento (con secretos tapados) y el estado de los contenedores de la corrida

Archivos: `tests/estaticos/harness-esperar.bats` (nuevo), `tests/n8n/harness.sh` (solo `esperar`, `:52-56`).

Test primero, `tests/estaticos/harness-esperar.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# harness.sh: si `esperar` agota el tiempo, deja en el log la salida del último intento y el estado de los contenedores
# de la corrida, con los secretos de la corrida tapados. Sin eso, el CI solo dice «tiempo agotado» y no hay forma de
# saber por qué no levantó el servicio (PR #16, corrida 47304886389).

setup() {
  RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
  eval "$(sed -n -e '/^log() {/p' -e '/^esperar() {/,/^}/p' "$RAIZ/tests/n8n/harness.sh")"
  unset P
  for v in $(compgen -v S_); do unset "$v"; done
}

@test "harness: esperar agotado muestra stdout y stderr del último intento, no de los anteriores" {
  run esperar prueba 2 sh -c 'n=$(cat "$1" 2>/dev/null || echo 0); n=$((n+1)); echo "$n" >"$1"; echo "salida-$n"; echo "error-$n" >&2; exit 7' _ "$BATS_TEST_TMPDIR/contador"
  [ "$status" -eq 1 ]
  [[ "$output" == *"tiempo agotado esperando prueba"* ]]
  grep -qx '\[harness\]   | salida-2' <<<"$output"
  grep -qx '\[harness\]   | error-2' <<<"$output"
  ! grep -q 'salida-1\|error-1' <<<"$output"
}

@test "harness: esperar con éxito no imprime nada" {
  run esperar prueba 2 sh -c 'echo ruido; echo mas-ruido >&2; exit 0'
  [ "$status" -eq 0 ]
  [ -z "$output" ]
}

@test "harness: esperar recorta la salida del último intento a sus 20 líneas finales" {
  run esperar prueba 1 sh -c 'seq 1 50 >&2; exit 1'
  [ "$status" -eq 1 ]
  [ "$(grep -c '^\[harness\]   | ' <<<"$output")" = 20 ]
  grep -qx '\[harness\]   | 50' <<<"$output"
  grep -qx '\[harness\]   | 31' <<<"$output"
  ! grep -qx '\[harness\]   | 30' <<<"$output"
}

@test "harness: esperar agotado muestra solo los contenedores del prefijo y los logs del despachador, con los secretos tapados" {
  mkdir -p "$BATS_TEST_TMPDIR/bin"
  cat >"$BATS_TEST_TMPDIR/bin/docker" <<'EOF'
#!/bin/sh
case "$1" in
  ps) printf '%s\n' 'hf-x-host Exited (1) 2 seconds ago' 'hf-x-pg Up 1 minute' 'otro-hf-x-host Up 1 hour' 'hfAx-host Up 1 hour' ;;
  logs) for a; do c="$a"; done; echo "arranque fallido en $c con secreto-abc123" ;;
esac
EOF
  chmod +x "$BATS_TEST_TMPDIR/bin/docker"
  P=hf-x
  S_PRUEBA=secreto-abc123
  PATH="$BATS_TEST_TMPDIR/bin:$PATH" run esperar despachador 1 sh -c 'echo "curl: fallo con secreto-abc123" >&2; exit 35'
  [ "$status" -eq 1 ]
  grep -qx '\[harness\]   | curl: fallo con \[secreto\]' <<<"$output"
  grep -qx '\[harness\]   ps | hf-x-host Exited (1) 2 seconds ago' <<<"$output"
  grep -qx '\[harness\]   ps | hf-x-pg Up 1 minute' <<<"$output"
  ! grep -q 'otro-hf-x-host\|hfAx-host' <<<"$output"
  grep -qx '\[harness\]   hf-x-host | arranque fallido en hf-x-host con \[secreto\]' <<<"$output"
  ! grep -q 'hf-x-pg |' <<<"$output"
  ! grep -q 'secreto-abc123' <<<"$output"
}
```

Rojo (antes de tocar `harness.sh`; deben fallar exactamente los tests 1, 3 y 4; el 2 ya pasa con el código actual):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/harness-esperar.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "harness: esperar agotado muestra solo los contenedores del prefijo y los logs del despachador, con los secretos tapados|harness: esperar agotado muestra stdout y stderr del último intento, no de los anteriores|harness: esperar recorta la salida del último intento a sus 20 líneas finales|"'`

Implementación: `esperar` (`harness.sh:52-56`) queda exactamente así (el resto del archivo no cambia):
```bash
esperar() { # esperar <descripción> <segundos> <comando…>; si se agota, deja la salida del último intento y el estado de los contenedores
  local que="$1" max="$2" salida="" tapar="" estado="" v c; shift 2
  for _ in $(seq 1 "$max"); do salida="$("$@" 2>&1)" && return 0; sleep 1; done
  # Los secretos de la corrida (S_*, hex) nunca llegan al log: se tapan antes de imprimir.
  for v in $(compgen -v S_ || true); do
    if [[ -n "${!v}" ]]; then tapar+="s/${!v}/[secreto]/g;"; fi
  done
  log "tiempo agotado esperando $que; salida del último intento:"
  printf '%s\n' "$salida" | tail -n 20 | sed "${tapar}s/^/[harness]   | /" >&2
  if [[ -n "${P:-}" ]] && command -v docker >/dev/null 2>&1; then
    estado="$(docker ps -a --format '{{.Names}} {{.Status}}' 2>&1 | awk -v p="$P-" 'index($1, p) == 1' || true)"
    printf '%s\n' "$estado" | sed "${tapar}s/^/[harness]   ps | /" >&2
    for c in "$P-host" "$P-host-ded"; do
      awk -v c="$c" '$1 == c { f = 1 } END { exit !f }' <<<"$estado" || continue
      docker logs --tail 20 "$c" 2>&1 | sed "${tapar}s/^/[harness]   $c | /" >&2 || true
    done
  fi
  return 1
}
```

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 1 'o="$(env LC_ALL=C bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 4 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/harness.sh && bash -n tests/n8n/harness.sh'`

Commit, en una sola invocación de shell, literal:
`git add -- tests/estaticos/harness-esperar.bats && m="$(mktemp)" && printf '%s\n\n%s\n' "test(n8n): si el harness agota la espera de un servicio, deja en el log la salida del último intento y el estado de los contenedores" "En GitHub el job de contenedores cae con «tiempo agotado esperando despachador» y el log no dice por qué. Ahora queda la salida del último intento, el estado de los contenedores de la corrida y los logs del despachador, con los secretos de la corrida tapados." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/n8n/harness.sh tests/estaticos/harness-esperar.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit:
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 1 'test "$(git rev-list --count b716dff..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "test(n8n): si el harness agota la espera de un servicio, deja en el log la salida del último intento y el estado de los contenedores" && git log -1 --format=%b | grep -qF "tiempo agotado esperando despachador" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/harness-esperar.bats tests/n8n/harness.sh " && test "$(git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -cE "^@@")" = 1 && git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -qF "+      docker logs --tail 20 " && git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -qF "+  for _ in \$(seq 1 \"\$max\"); do salida=" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor)

Desde un shell de fondo SIN tope de tiempo, de a una y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r8 final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r8-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r8-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r8-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r8-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
8. `git merge-base --is-ancestor d5e5ced HEAD && git merge-base --is-ancestor 060a4dd HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Acción posterior del arquitecto (fuera de `verificar.sh`): push de la rama del PR #16 con el pre-push completo y lectura
del log del job «n8n contrato Flow (contenedores)». Resultado esperado: el log muestra la salida del último intento y
el estado del despachador. El job puede seguir rojo, porque r8 no lo arregla: ese log es la entrada del r9.

## Fuera de alcance

- Arreglar el arranque del despachador en los runners de GitHub (r9, con el log de r8).
- Cualquier otro cambio a `harness.sh`, al workflow o a los tests de n8n.

PLAN_LISTO
