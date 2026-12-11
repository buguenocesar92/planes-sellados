# Plan: cobro-flow-r9 (hefesto-bundle): el despachador de pruebas puede leer su PKI en los runners de GitHub

Entidad: **Hefesto** (org `Hefesto-spa`). Zona sensible: **CI** con contenedores (pagos Flow). Rama
`feature/cobro-flow-contrato`, worktree `/home/cesar/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, HEAD `c54c19f`
(PR #16 a develop). Base de sellado `d5e5ced` (la revisión cubre r3–r9).

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal en .superpowers/minimax/cobro-flow-r9/critica-codex-20261204.md.

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 7 puntos)

1 y 5. Prueba de ejecución local con `correr.sh`: RECHAZADA. En el Xeon no se corre Docker (regla vigente: E2E y
   contenedores solo en GitHub Actions). Además, el Xeon usa Docker rootless, donde el defecto no se reproduce. La prueba
   de ejecución es el job «n8n contrato Flow (contenedores)» del final remoto, que debe quedar en `pass`. Localmente, el
   test 2 ejecuta las líneas REALES de copia y apertura del harness con `umask 077`.
2. La CA privada fuera, probada sobre el código real: INCORPORADA. El test 1 exige las líneas exactas `mkdir … && cp …`
   de `:231` y `:239`, solo con los tres archivos. El test 2 ejecuta esas líneas y comprueba qué queda en el directorio.
3. El dedicado solo por texto: INCORPORADA (los dos tests recorren los dos directorios).
4. Comodín en el `chmod`: INCORPORADA en parte. Se enumeran los tres archivos, sin comodín. `server.key` legible (644)
   queda como excepción explícita: es la llave de una PKI desechable de una sola corrida, en un contenedor sin red de
   salida, y ya era 644 antes de este cambio. Aplicar `root:hefesto-ops` con 750/640 dentro del contenedor exigiría
   `docker exec` como root antes de `docker start`, que no se puede porque el contenedor aún no corre; queda RECHAZADO.
6. Traspaso del push: INCORPORADA. Tras las finales locales, el ARQUITECTO empuja la rama del PR #16 (acción autorizada
   por el coordinador) y recién ahí corre el final remoto.
7. Archivo de crítica ausente: INCORPORADA (existe, con el veredicto literal).

## Datos de cliente: no

## Diagnóstico (log de r8, corrida 47310447269, cabeza c54c19f)

- El job «n8n contrato Flow (contenedores)» falla antes de cualquier test. El log que agregó r8 lo muestra:
  `hf-n8n-ci-host Exited (1)` y `hf-n8n-ci-host-ded Exited (1)`, ambos con
  `dispatcher.py, line 114, in main … ctx.load_cert_chain(…"server.pem", …"server.key") … PermissionError: [Errno 13]
  Permission denied`. Luego el cliente ve `curl: (6) Could not resolve host: ops-host`: el contenedor ya murió.
- Causa: `tests/n8n/harness.sh` fija `umask 077` en `arriba()`. Toda la PKI (`ca.pem`, `server.pem`) nace en 600 y los
  directorios en 700. Solo `server.key` se abre (`harness.sh:232` y `:240`). `docker cp "$R/pki-servidor/."`
  (`:233`, `:241`) copia también el modo del directorio y de cada archivo a `/etc/hefesto-dispatcher`. El despachador
  corre como `hefesto-ops` (`--user hefesto-ops`, `:228` y `:236`), un uid distinto del dueño copiado, y no puede leer
  `server.pem`. En el Xeon (Docker rootless) no se veía; en el runner (Docker con root) sí.
- Arreglo: antes del `docker cp`, abrir el directorio copiado (755) y todos sus archivos (644). Es una PKI desechable de
  una sola corrida, en un contenedor sin red de salida. Las llaves privadas de la CA (`$R/pki/ca.key`) no se copian.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: son dos líneas de un script de pruebas.

## Restricciones del constructor (obligatorias; la Tarea 1 completa es del constructor)

- Constructor: **Codex** (`codex exec -s workspace-write … < /dev/null`). MiniMax prohibido (zona sensible).
- Prohibido al constructor: red (`git fetch`/`pull`), push, PR, tags, `gh pr merge`, merge o push a develop o main,
  `git stash`, `reset`, `rebase`, `checkout` de rama, `commit --amend`, `pkill`, `CARGA_MAX_*`, `SKIP_PREPUSH_TESTS`,
  `--no-verify`, `core.hooksPath`, Docker, `carga-segura`, `make lint` y editar la skill.
- Solo se tocan `tests/n8n/harness.sh` (solo las líneas 232 y 240) y el archivo nuevo
  `tests/estaticos/harness-pki-permisos.bats`. Los bats corren con `env LC_ALL=C`.
- Mensajes en español con el porqué, sin atribución a IA ni `Co-Authored-By`. `verificacion.txt` solo lo anexa
  `verificar.sh`. Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.

## Tarea 1: la PKI de cada despachador queda legible para otro uid antes de copiarla al contenedor

Archivos: `tests/estaticos/harness-pki-permisos.bats` (nuevo), `tests/n8n/harness.sh` (`:232` y `:240`).

Test primero, `tests/estaticos/harness-pki-permisos.bats`, con exactamente este contenido:
```bash
#!/usr/bin/env bats
# harness.sh: el despachador corre como hefesto-ops (otro uid) y lee su PKI en /etc/hefesto-dispatcher. La PKI nace con
# umask 077: si el directorio y los .pem no se abren antes del docker cp, en los runners de GitHub el despachador muere
# con PermissionError en load_cert_chain (PR #16, corrida 47310447269).

setup() {
  H="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)/tests/n8n/harness.sh"
}

# abrir <dir>: la línea exacta que deja legible la copia de la PKI de un despachador (solo los tres archivos, sin comodín).
abrir() {
  printf '  chmod 755 "$R/%s" && chmod 644 "$R/%s/ca.pem" "$R/%s/server.pem" "$R/%s/server.key" # contenedor desechable: el despachador corre con otro uid y debe poder leer su PKI' "$1" "$1" "$1" "$1"
}

@test "harness: cada despachador copia solo ca.pem, server.pem y server.key, y los abre antes del docker cp" {
  for par in pki-servidor:pki pki-ded-servidor:pki-ded; do
    d="${par%%:*}" o="${par#*:}"
    m="$(grep -nxF "  mkdir \"\$R/$d\" && cp \"\$R/$o/ca.pem\" \"\$R/$o/server.pem\" \"\$R/$o/server.key\" \"\$R/$d/\"" "$H" | cut -d: -f1)"
    a="$(grep -nxF "$(abrir "$d")" "$H" | cut -d: -f1)"
    c="$(grep -nF "docker cp \"\$R/$d/.\"" "$H" | cut -d: -f1)"
    [ "$(printf '%s\n' "$m" | grep -c .)" = 1 ]
    [ "$(printf '%s\n' "$a" | grep -c .)" = 1 ]
    [ "$(printf '%s\n' "$c" | grep -c .)" = 1 ]
    [ "$m" -lt "$a" ]
    [ "$a" -lt "$c" ]
    [ "$(grep -cF "\"\$R/$d" "$H")" = 3 ]
  done
  ! grep -qF 'ca.key" "$R/pki-servidor' "$H"
  ! grep -qF 'ca.key" "$R/pki-ded-servidor' "$H"
}

@test "harness: con umask 077, las líneas reales de copia y apertura dejan cada directorio en 755, sus tres archivos en 644 y la llave de la CA fuera" {
  for par in pki-servidor:pki pki-ded-servidor:pki-ded; do
    d="${par%%:*}" o="${par#*:}"
    R="$BATS_TEST_TMPDIR/r-$d"
    copia="$(grep -F "  mkdir \"\$R/$d\" && cp " "$H")"
    apertura="$(grep -F "  chmod 755 \"\$R/$d\"" "$H" || true)"
    [ -n "$copia" ]
    ( umask 077
      mkdir -p "$R/$o" && touch "$R/$o/ca.pem" "$R/$o/server.pem" "$R/$o/server.key" "$R/$o/ca.key"
      eval "$copia"
      eval "$apertura" )
    [ "$(stat -c %a "$R/$d")" = 755 ]
    [ "$(cd "$R/$d" && ls | LC_ALL=C sort | tr '\n' ' ')" = "ca.pem server.key server.pem " ]
    for f in ca.pem server.pem server.key; do [ "$(stat -c %a "$R/$d/$f")" = 644 ]; done
    [ "$(stat -c %a "$R/$o/ca.key")" = 600 ]
  done
}
```

Rojo (antes de tocar `harness.sh`; fallan exactamente los dos tests):
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 1 --rojo 'o="$(env LC_ALL=C bats tests/estaticos/harness-pki-permisos.bats)"; printf "%s\n" "$o"; f="$(printf "%s\n" "$o" | sed -n "s/^not ok [0-9]* //p" | LC_ALL=C sort | tr "\n" "|")"; test "$f" != "harness: cada despachador copia solo ca.pem, server.pem y server.key, y los abre antes del docker cp|harness: con umask 077, las líneas reales de copia y apertura dejan cada directorio en 755, sus tres archivos en 644 y la llave de la CA fuera|"'`

Implementación (solo estas dos líneas; el resto del archivo no cambia, incluidos los `mkdir … && cp …` de `:231` y `:239`):
- `harness.sh:232`, que hoy es `  chmod 644 "$R/pki-servidor/server.key" # contenedor desechable: el usuario del despachador (otro uid) debe poder leerla`, queda:
  `  chmod 755 "$R/pki-servidor" && chmod 644 "$R/pki-servidor/ca.pem" "$R/pki-servidor/server.pem" "$R/pki-servidor/server.key" # contenedor desechable: el despachador corre con otro uid y debe poder leer su PKI`
- `harness.sh:240`, que hoy es `  chmod 644 "$R/pki-ded-servidor/server.key"`, queda:
  `  chmod 755 "$R/pki-ded-servidor" && chmod 644 "$R/pki-ded-servidor/ca.pem" "$R/pki-ded-servidor/server.pem" "$R/pki-ded-servidor/server.key" # contenedor desechable: el despachador corre con otro uid y debe poder leer su PKI`

Verde (código 0):
1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 1 'o="$(env LC_ALL=C bats tests/estaticos/harness-pki-permisos.bats tests/estaticos/harness-esperar.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && test "$(printf "%s\n" "$o" | grep -c "^ok ")" = 6 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip" && shellcheck -x tests/n8n/harness.sh && bash -n tests/n8n/harness.sh'`

Commit, en una sola invocación de shell, literal:
`git add -- tests/estaticos/harness-pki-permisos.bats && m="$(mktemp)" && printf '%s\n\n%s\n' "fix(n8n): el despachador de pruebas puede leer su PKI aunque corra con otro uid" "En los runners de GitHub el despachador moría con PermissionError en load_cert_chain: la PKI nace con umask 077 y solo se abría server.key. Ahora el directorio copiado queda en 755 y sus archivos en 644; la llave de la CA no se copia." >"$m" && git -c core.fsmonitor=false commit --only -F "$m" -- tests/n8n/harness.sh tests/estaticos/harness-pki-permisos.bats; r=$?; rm -f "$m"; exit $r`

Alcance, tras el commit:
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 1 'test "$(git rev-list --count c54c19f..HEAD)" = 1 && test "$(git log -1 --format=%s)" = "fix(n8n): el despachador de pruebas puede leer su PKI aunque corra con otro uid" && git log -1 --format=%b | grep -qF "PermissionError en load_cert_chain" && test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/estaticos/harness-pki-permisos.bats tests/n8n/harness.sh " && test "$(git diff --numstat HEAD~1 HEAD -- tests/n8n/harness.sh | cut -f1,2)" = "$(printf "2\t2")" && test -z "$(git status --porcelain)"'`

## Verificación final (la corre el ARQUITECTO, no el constructor)

Desde un shell de fondo SIN tope de tiempo, de a una y en orden, cada `<cmd>` envuelto así:
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 final '<cmd>'` → código 0:
1. Precondición (si falla, es bloqueo, nunca verde): `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`
2. `o="$(~/bin/carga-segura r9-estaticos -- bash -O extglob -c "cd \"$PWD\" && env LC_ALL=C bats --recursive tests/!(n8n|n8n-pendientes)")"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -q "^not ok"`
3. `~/bin/carga-segura r9-lint -- make lint ESTRICTO=1`
4. `~/bin/carga-segura r9-rtf -- red-team-fuzzer .`
5. `~/bin/carga-segura r9-upd -- universal-pattern-detector --with-semgrep .`
6. `actionlint && jq empty n8n/workflows/01-flow-procesar.json`
7. `gitleaks git --redact --log-opts="d5e5ced..HEAD" .`
8. `git merge-base --is-ancestor d5e5ced HEAD && git merge-base --is-ancestor 060a4dd HEAD && test -z "$(git ls-files .superpowers)" && test -z "$(git status --porcelain)" && test "$(git log --format=%B d5e5ced..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0`

Remoto (lo registra el ARQUITECTO tras el push de la rama del PR #16, acción autorizada por el coordinador; `GH_TOKEN`
se obtiene dentro del comando y nunca se imprime). Salida esperada: 0, con los dos jobs de `ci.yml` en `pass`:
```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" cobro-flow-r9 final 'export GH_TOKEN="$(gh auth token --user buguenocesar92)"; R=Hefesto-spa/hefesto-bundle; n="$(gh pr list -R $R --head feature/cobro-flow-contrato --state open --json number -q ".[].number")"; test "$(printf "%s\n" "$n" | grep -c .)" = 1 && test "$(gh pr view "$n" -R $R --json baseRefName -q .baseRefName)" = develop && git merge-base --is-ancestor 060a4dd HEAD && test "$(gh pr view "$n" -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && timeout 7200 gh pr checks "$n" -R $R --watch --interval 300 && b="$(gh pr checks "$n" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pruebas y lint (sin servicios externos)" "n8n contrato Flow (contenedores)"; do test "$(gh pr checks "$n" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done && test -z "$(gh pr checks "$n" -R $R --json name -q ".[] | select(.name==\"Fixture hefesto-registro igual al origen\") | .name")"'
```

## Fuera de alcance

- Cualquier otro cambio a `harness.sh`, al workflow o a los tests de n8n. Si el job de contenedores cae después en otro
  punto, va en un r10 con su log.

PLAN_LISTO
