# Plan: cobro-flow-r10 (hefesto-bundle): las credenciales de prueba entran a n8n por stdin, legibles para su usuario

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** con contenedores (pagos Flow). Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, HEAD `7b18e6c`
(PR #16 a develop). Base de sellado `d5e5ced` (la revisión cubre r3–r10).

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en .superpowers/minimax/cobro-flow-r10/critica-codex-20261204.md.

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 7 puntos)

1. Archivo de crítica ausente: INCORPORADA (existe, con el veredicto literal).
2, 3 y 4. Prueba en ejecución con el contenedor real (`id -u`, `stat` del archivo dentro, import exitoso): RECHAZADA para
   lo local. En el Xeon no se corre Docker (E2E y contenedores solo en GitHub Actions), y con Docker rootless el defecto
   no se reproduce. La prueba en ejecución es el job «n8n contrato Flow (contenedores)» del final remoto, que debe pasar
   `import:credentials` y quedar en `pass`. La redacción del diagnóstico queda como «el archivo copiado no es legible
   para el usuario de n8n (dueño distinto y modo 600)», que es lo que el log permite afirmar (INCORPORADA).
5. Traspaso del push: INCORPORADA. Tras las finales locales, el ARQUITECTO empuja la rama del PR #16 (acción autorizada
   por el coordinador) y recién ahí corre el final remoto.
6. Alcance: INCORPORADA (`git merge-base --is-ancestor 7b18e6c HEAD` y la línea quitada exacta en el diff).
7. Limpieza si falla `import:credentials` y ruta predecible: RECHAZADA. `/tmp/creds.json` vive dentro de un contenedor
   desechable de la corrida, sin red de salida y sin otros procesos. Si el import falla, `correr.sh` lo destruye con
   `abajo` («limpieza: docker ps -a y docker network ls sin recursos hf-n8n-ci-*», visto en el log). El archivo nace en
   600, solo para el usuario de n8n.

## Datos de cliente: no

## Diagnóstico (corrida 47314947751, cabeza 7b18e6c)

- Con r9 el despachador ya arranca. El job «n8n contrato Flow (contenedores)» avanza hasta
  `[harness] credenciales de prueba (n8n import:credentials, desde un archivo 0600 que se borra)` y a los 10 s cae
  (`exit code 1`) sin otra línea: `harness.sh:327` manda la salida de `import:credentials` a `/dev/null`.
- Causa (misma clase que r9): `arriba()` fija `umask 077` (`harness.sh:110`), así que `"$R/creds.json"` (`:325`) nace en
  600 con el uid del runner. `docker cp` (`:326`) conserva ese uid y ese modo dentro del contenedor, y n8n corre con su
  propio usuario (`docker run … "$IMG_N8N"`, `:293`, sin `--user`). Ese usuario no puede leer `/tmp/creds.json` y el
  import falla. En el Xeon (Docker rootless) no se veía.
- El repo ya resolvió esto en `scripts/n8n-importar.sh:37-39`: escribe por stdin con `docker exec -i`, así el archivo
  nace del usuario del contenedor. Ese mismo script es el que importa los workflows justo después (`harness.sh:341`), y
  por eso los workflows no tienen el problema. Las otras copias del harness (`:233`, `:241`, `:246`, `:250`) van a
  contenedores ya corregidos en r9 o que corren como root (el cliente `$CLI`).
- Arreglo: `:326` escribe `/tmp/creds.json` por stdin con `umask 077`. El archivo queda en 600 y su dueño es el usuario
  de n8n, que puede leerlo; nadie más dentro del contenedor puede. `:328` lo sigue borrando.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es una línea de un script de pruebas, con el mismo patrón que `n8n-importar.sh`.

## Restricciones del constructor (obligatorias; la Tarea 1 completa es del constructor)

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido (zona sensible).
- Prohibido al constructor: red (`git fetch`/`pull`), push, PR, tags, `gh pr merge`, merge o push a develop o main,
  `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`,
  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
- Solo se tocan `tests/n8n/harness.sh` (solo la línea 326) y el archivo nuevo `tests/estaticos/harness-creds-n8n.bats`.
  Los bats corren con `env LC_ALL=C`.
- Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`. `verificacion.txt` solo lo anexa
  `verificar.sh`. Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: las credenciales de prueba entran a n8n por stdin, con dueño el usuario de n8n y modo 600

Archivos: `tests/estaticos/harness-creds-n8n.bats` (nuevo), `tests/n8n/harness.sh` (`:326`).

Test primero, `tests/estaticos/harness-creds-n8n.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# harness.sh: las credenciales de prueba entran a n8n por stdin (docker exec -i), como hace scripts/n8n-importar.sh.
# Con docker cp, el archivo conserva el uid del runner y el modo 600 (umask 077), y n8n, que corre con su propio
# usuario, no puede leerlo: el job de contenedores caía en import:credentials (PR #16, corrida 47314947751).

setup() {
  H="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)/tests/n8n/harness.sh"
}

@test "harness: las credenciales de prueba entran a n8n por stdin, no con docker cp" {
  ! grep -qF 'docker cp "$R/creds.json"' "$H"
  e="$(grep -nxF "  docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json' <\"\$R/creds.json\" # por stdin, como n8n-importar.sh: el archivo nace del usuario de n8n (docker cp conserva el uid del runner)" "$H" | cut -d: -f1)"
  g="$(grep -nF ']'"'"' >"$R/creds.json"' "$H" | cut -d: -f1)"
  i="$(grep -nF 'n8n import:credentials --input=/tmp/creds.json' "$H" | cut -d: -f1)"
  [ "$(printf '%s\n' "$e" | grep -c .)" = 1 ]
  [ "$(printf '%s\n' "$g" | grep -c .)" = 1 ]
  [ "$(printf '%s\n' "$i" | grep -c .)" = 1 ]
  [ "$g" -lt "$e" ]
  [ "$e" -lt "$i" ]
}

@test "harness: la línea real copia el contenido completo, con modo 600, por docker exec -i al contenedor de n8n" {
  B="$BATS_TEST_TMPDIR"
  mkdir -p "$B/bin" "$B/dest" "$B/r"
  cat >"$B/bin/docker" <<'EOF'
#!/bin/sh
printf '%s\n' "$*" >>"$DEST/llamadas"
[ "$1 $2 $3 $4 $5" = "exec -i hf-x-n8n sh -c" ] || exit 9
exec sh -c "$(printf '%s' "$6" | sed "s#/tmp/#$DEST/#g")"
EOF
  chmod +x "$B/bin/docker"
  printf '{"secreto":"valor-de-prueba"}\n' >"$B/r/creds.json"
  linea="$(grep -F "docker exec -i \"\$N8N\" sh -c 'umask 077 && cat >/tmp/creds.json'" "$H" || true)"
  [ -n "$linea" ]
  ( export DEST="$B/dest" PATH="$B/bin:$PATH"; R="$B/r"; N8N=hf-x-n8n; eval "$linea" )
  cmp "$B/r/creds.json" "$B/dest/creds.json"
  [ "$(stat -c %a "$B/dest/creds.json")" = 600 ]
  [ "$(wc -l <"$B/dest/llamadas")" = 1 ]
}
```

Rojo (antes de tocar `harness.sh`; fallan exactamente los dos tests):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/harness-creds-n8n.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "harness: la línea real copia el contenido completo, con modo 600, por docker exec -i al contenedor de n8n|harness: las credenciales de prueba entran a n8n por stdin, no con docker cp|"'`

Implementación (solo esta línea; el resto del archivo no cambia):
- `harness.sh:326`, que hoy es `  docker cp "$R/creds.json" "$N8N:/tmp/creds.json" >/dev/null`, queda:
  `  docker exec -i "$N8N" sh -c 'umask 077 && cat >/tmp/creds.json' <"$R/creds.json" # por stdin, como n8n-importar.sh: el archivo nace del usuario de n8n (docker cp conserva el uid del runner)`

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 1 'o="$(env LC_ALL=C bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 8 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/harness.sh && bash -n tests/n8n/harness.sh'`

Commit, en una sola invocación de shell, literal:
`git add -- tests/estaticos/harness-creds-n8n.bats && m="$(mktemp)" && printf '%s\n\n%s\n' "fix(n8n): las credenciales de prueba entran a n8n por stdin y su usuario puede leerlas" "En los runners de GitHub el job de contenedores caía en import:credentials: docker cp conservaba el uid del runner y el modo 600, y n8n corre con otro usuario. Ahora el archivo se escribe por docker exec -i, como en n8n-importar.sh, y nace del usuario de n8n." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/n8n/harness.sh tests/estaticos/harness-creds-n8n.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit:
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 1 'git merge-base --is-ancestor 7b18e6c HEAD && test "$(git rev-list --count 7b18e6c..HEAD)" = 1 && git diff -U0 HEAD~1 HEAD -- tests/n8n/harness.sh | grep -qxF -e "-  docker cp \"\$R/creds.json\" \"\$N8N:/tmp/creds.json\" >/dev/null" && test "$(git log -1 --format=%s)" = "fix(n8n): las credenciales de prueba entran a n8n por stdin y su usuario puede leerlas" && git log -1 --format=%b | grep -qF "caía en import:credentials" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/harness-creds-n8n.bats tests/n8n/harness.sh " && test "$(git diff --numstat HEAD~1 HEAD -- tests/n8n/harness.sh | cut -f1,2)" = "$(printf "1\t1")" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor)

Desde un shell de fondo SIN tope de tiempo, de a una y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r10-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r10-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r10-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r10-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
8. `git merge-base --is-ancestor d5e5ced HEAD && git merge-base --is-ancestor 060a4dd HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto (lo registra el ARQUITECTO tras el push de la rama del PR #16, acción autorizada por el coordinador; `GH_TOKEN`
se obtiene dentro del comando y nunca se imprime). Salida esperada: 0, con los dos jobs de `ci.yml` en `pass`:
```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r10 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

## Fuera de alcance

- Cualquier otro cambio a `harness.sh`, al workflow o a los tests de n8n. Si el job de contenedores cae después en otro
  punto, va en un r11 con su log.

PLAN_LISTO
