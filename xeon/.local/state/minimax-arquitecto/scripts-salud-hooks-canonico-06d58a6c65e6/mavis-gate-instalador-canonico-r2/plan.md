# Plan mavis-gate-instalador-canonico-r2 (re-plan del bloqueado por el pin de la flota)

Repo `buguenocesar92/scripts` (personal). Worktree `/home/cesar/ai-worktrees/scripts-salud-hooks-canonico`, rama
`bugfix/claude-salud-hooks-canonico`, HEAD = `origin/main` = `a589de9` (merge de la PR #27). Base de publicación:
`main` (el repo no tiene `develop` ni CI). Zona sensible (strix-guard): la PR queda abierta, sin merge.

## Datos de cliente: no

Solo scripts del gate de secretos y tests con repos sintéticos en `$BATS_TEST_TMPDIR`.

## Decisión de César (10-dic)

El pin bueno de la flota es **`cf5ef520129b6e5d0c6e7883cffd33e56d621a3d87d432e9e72009a5db8f27eb`**, el sha256 de
`strix-guard/strix-guard` en main tras la PR #27. Este r2 alinea tests y README con ese valor y hace lo que pedía el
plan original (`.superpowers/minimax/mavis-gate-instalador-canonico/plan.md`, BLOQUEADO tras 5 rondas solo por el
pin), con las objeciones 2-6 de su ronda 5 resueltas.

## Diagnóstico (medido por el arquitecto sobre `a589de9`, 10-dic)

1. **`bats tests/` está rojo en main** (269 tests: 265 ok, 4 not ok):
   - Pin viejo: `strix-guard/tests/instalar-hooks.bats:18` y `strix-guard/tests/hallazgos-rango.bats:19` fijan
     `PIN_FLOTA="da34f9b8…"`, exigido en `instalar-hooks.bats:73-77` (test 109 de la suite) y
     `hallazgos-rango.bats:136` (test 63). `sha256sum strix-guard/strix-guard` = `cf5ef520…`.
     `strix-guard/README.md:69` cita `da34f9b8…`.
   - git 2.53 rechaza `git remote add origin/foo` cuando existe `origin` («remote name 'origin/foo' is a subset of
     existing remote 'origin'»): `hallazgos-rango.bats:87` y `:258` (tests 64 y 71). `git config
     remote.origin/foo.url <url>` crea el mismo remoto (lo lista `git remote`) sin esa validación; los tests lo usan
     solo para tener un remoto con `/` en el nombre.
   Consecuencia: `salud-hooks --reparar` corre las suites (`reparar()`, `salud-hooks.sh:313-323`) y aborta en
   producción desde la PR #27.
2. Lo que pedía el plan original y sigue faltando en main:
   - `strix-guard/verificacion/salud-hooks.sh:48`: `INSTALLER_RAW="${STRIX_GUARD_INSTALLER:-$DIR/strix-guard
     instalar-hook}"`. `--reparar` reinstala con el subcomando legacy, cuya plantilla embebida es vieja
     (`strix-guard/strix-guard:1457`: rama nueva → `--not --remotes` sin validar el remoto) y degrada el gate. El
     canónico es `strix-guard/instalar-hooks`, que toma el escáner de `STRIX_GUARD_ESCANER` (`instalar-hooks:539`,
     defecto `$HOME/Dev/scripts/strix-guard/strix-guard`).
   - `strix-guard/hooks/pre-push.sha256` y `strix-guard/tests/instalar-hook-canonico.bats` (12 tests) existen en
     `8534748` y no en main. Traídos sin cambios: 11 ok y exactamente 1 not ok (el test 5, «el escaner conserva su
     sha256…», por el `SHA_ESCANER="da34f9b8…"` de su línea 36). `sha256sum -c pre-push.sha256` → OK.
   - `salud-hooks.bats:72` exporta el legacy en el `setup`: ningún test cubre el defecto.
   - `salud-hooks.sh:79` solo comprueba `$DIR/strix-guard`; sin `$DIR/instalar-hooks`, `--reparar` saldría 1 por
     repo en vez de 2 (configuración). Con `STRIX_GUARD_INSTALLER=" "`, `read -r -a` da un arreglo vacío y
     `salud-hooks.sh:354` ejecuta `"$repo"` como si fuera el comando: falla y sale 1 en vez de 2 (configuración).
3. Objeciones 2-6 de la ronda 5 del plan original, resueltas aquí: `STRIX_GUARD_ESCANER` se pasa solo al
   instalador en la llamada (`salud-hooks.sh:354`), no se exporta global (las suites de `reparar()` no lo heredan);
   el comentario y el `SHA_ESCANER` de `instalar-hook-canonico.bats:34-36` se reemplazan por la fuente única del pin;
   comentario del stub legacy corregido; regresión de los 12 tests traídos medida (1 not ok antes, 12 ok después);
   instalador en blanco → salida 2, con test.
4. El arquitecto ensayó los parches de abajo en un clon aparte: tras la Tarea 1, `bats tests/instalar-hooks.bats
   tests/hallazgos-rango.bats` → 39 ok (el test 71, «T2 (repro hallazgo 3)», corre sin skip con gitleaks
   instalado); tras los tests de la Tarea 2, `salud-hooks.bats` → 21 tests, exactamente 6 not ok y 15 ok; tras la
   Tarea 3, 21 ok; `shellcheck -x` limpio; `bats tests/` (ensayo con 20 tests en `salud-hooks.bats`) → `1..287`,
   287 ok, 0 not ok (1 skip); con el test 21 del escáner, `1..288`.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: un valor compartido de test, un valor por omisión y una guarda.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 <N|final> [--rojo] '<comando>'`. Nunca
  `cd` en tus comandos; el `cd` dentro de la cadena que recibe `verificar.sh` sí (corre en `bash -c` desde la raíz).
- Los cambios se aplican **solo** con los parches literales de este plan, copiando tal cual el comando «Aplicar»
  de cada tarea (extrae el bloque a un `.diff` dentro de `.superpowers/`, `git apply --check` y `git apply`). Si
  falla, PARA y escribe `bloqueo.md` con la salida; no edites a mano.
- Los comandos de verificación de cada tarea ya vienen completos (con `S=…` y `env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico`): cópialos tal cual.
- Un commit por tarea, con el comando literal y completo de cada tarea. Español, sin atribución a IA, sin saltar
  hooks.
- `.superpowers/` NO está ignorado en este repo: nunca lo agregues a un commit.
- Prohibido: Docker, push, PR, merge, borrar ramas o worktrees, editar `verificacion.txt`, tocar
  `/home/cesar/Dev/scripts`, `strix-guard/strix-guard` y `strix-guard/hooks/pre-push`.

## Tarea 1 — Pin de la flota en un solo archivo y remotos anidados con git 2.53

**Rojo** (antes de aplicar):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 1 --rojo 'cd strix-guard && bats tests/instalar-hooks.bats tests/hallazgos-rango.bats'`

**Aplicar** (desde la raíz del worktree): `env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico awk '/^<!-- parche t1 -->$/{getline; f=1; next} f&&/^```$/{exit} f' .superpowers/minimax/mavis-gate-instalador-canonico-r2/plan.md > /home/cesar/ai-worktrees/scripts-salud-hooks-canonico/.superpowers/minimax/mavis-gate-instalador-canonico-r2/t1.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply --check .superpowers/minimax/mavis-gate-instalador-canonico-r2/t1.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply .superpowers/minimax/mavis-gate-instalador-canonico-r2/t1.diff`

<!-- parche t1 -->
```diff
diff --git a/strix-guard/README.md b/strix-guard/README.md
index e4b0b90..7325ea1 100644
--- a/strix-guard/README.md
+++ b/strix-guard/README.md
@@ -66,7 +66,7 @@ todos esos pins en commits revisables. El instalador no lo ejecuta (los
 hooks ejecutan el escaner), así que puede corregirse sin tocar el pin.
 
 **`strix-guard instalar-hook` queda obsoleto y DEPRECADO**: se conserva solo
-porque cambiar `strix-guard/strix-guard` cambiaría su sha256 (`da34f9b8…`), que
+porque cambiar `strix-guard/strix-guard` cambiaría su sha256 (`cf5ef520…`), que
 es el pin de la flota. No usarlo: el subcomando viejo no tiene el preflight, ni
 la escritura atómica, ni el rango por remoto. Para reparar o instalar hooks
 combinados usa siempre `strix-guard/instalar-hooks` y el propagador.
diff --git a/strix-guard/tests/hallazgos-rango.bats b/strix-guard/tests/hallazgos-rango.bats
index 8e1d9ac..a888465 100644
--- a/strix-guard/tests/hallazgos-rango.bats
+++ b/strix-guard/tests/hallazgos-rango.bats
@@ -16,7 +16,7 @@ PROP="$RAIZ/verificacion/propagar-hooks-rango.sh"
 LIB="$RAIZ/lib/contrato-hooks.sh"
 PLANTILLA="$RAIZ/hooks/pre-push"
 CERO="0000000000000000000000000000000000000000"
-PIN_FLOTA="da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
+source "$RAIZ/tests/pin-flota.bash"
 VALOR="aB3dE5fG7hJ9kL1mN2pQ4rS6tU8vW0xY2zZ4c"
 INTERMEDIO='rango="$local_sha --not --remotes=${1:?strix-guard: falta el nombre del remoto del push}"'
 NUEVO_ESPERADO="$(cat <<'EOF'
@@ -84,7 +84,7 @@ repo_remotos() { # repo con remotos normales, uno con "/" y tres con nombres no
   d="$(nuevo_repo "$BATS_TEST_TMPDIR/remotos")"
   git -C "$d" remote add origin "file://$BATS_TEST_TMPDIR/no-existe.git"
   git -C "$d" remote add A "file://$BATS_TEST_TMPDIR/a.git"
-  git -C "$d" remote add origin/foo "file://$BATS_TEST_TMPDIR/foo.git"
+  git -C "$d" config remote.origin/foo.url "file://$BATS_TEST_TMPDIR/foo.git"
   git -C "$d" config 'remote.o*.url' file:///z
   git -C "$d" config 'remote.-x.url' file:///z
   git -C "$d" config 'remote.a --max-count=0.url' file:///z
@@ -255,7 +255,7 @@ commit_con_secreto() { # $1 = repo
   git init -q --bare "$BATS_TEST_TMPDIR/O.git"
   d="$(nuevo_repo "$BATS_TEST_TMPDIR/hijo")"
   git -C "$d" remote add origin "$BATS_TEST_TMPDIR/O.git"
-  git -C "$d" remote add origin/foo "file://$BATS_TEST_TMPDIR/no-existe.git"
+  git -C "$d" config remote.origin/foo.url "file://$BATS_TEST_TMPDIR/no-existe.git"
   git -C "$d" checkout -qb x
   commit_con_secreto "$d"
   git -C "$d" update-ref refs/remotes/origin/foo/x HEAD
diff --git a/strix-guard/tests/instalar-hooks.bats b/strix-guard/tests/instalar-hooks.bats
index 1ddc05a..cbae148 100755
--- a/strix-guard/tests/instalar-hooks.bats
+++ b/strix-guard/tests/instalar-hooks.bats
@@ -15,7 +15,7 @@ POST_TPL="$RAIZ/hooks/post-commit"
 # instalador, el propagador y estos tests. Copiarlas aqui es lo que dejo que
 # el instalador y el propagador se separaran.
 source "$RAIZ/lib/contrato-hooks.sh"
-PIN_FLOTA="da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
+source "$RAIZ/tests/pin-flota.bash"
 CERO="0000000000000000000000000000000000000000"
 
 setup() {
diff --git a/strix-guard/tests/pin-flota.bash b/strix-guard/tests/pin-flota.bash
new file mode 100644
index 0000000..6c5ed16
--- /dev/null
+++ b/strix-guard/tests/pin-flota.bash
@@ -0,0 +1,4 @@
+# sha256 de strix-guard/strix-guard que pinea la flota: cf5ef520, el escaner de main tras la PR #27
+# (decision de Cesar, 2026-12-10). Unica definicion para las suites. Si cambias el escaner, actualiza este
+# valor en el MISMO commit: salud-hooks --reparar corre las suites y aborta (fallo cerrado) si no coincide.
+PIN_FLOTA="cf5ef520129b6e5d0c6e7883cffd33e56d621a3d87d432e9e72009a5db8f27eb"
```

**Verde:**

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 1 'cd strix-guard && out="$(bats tests/instalar-hooks.bats tests/hallazgos-rango.bats)"; rc=$?; printf "%s\n" "$out" | tail -3; test $rc -eq 0 && test "$(grep -c "^ok" <<<"$out")" -eq 39 && ! grep -q "^not ok" <<<"$out" && grep -q "^ok [0-9]* T2 (repro hallazgo 3)" <<<"$out" && ! grep -q "T2 (repro hallazgo 3).*# skip" <<<"$out"'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 1 'test "$(sha256sum strix-guard/strix-guard | cut -d" " -f1)" = cf5ef520129b6e5d0c6e7883cffd33e56d621a3d87d432e9e72009a5db8f27eb && ! git grep -n da34f9b8 -- strix-guard/tests strix-guard/README.md'`

**Commit:** `git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico add -- strix-guard/tests/pin-flota.bash && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico commit --only -m 'test(strix-guard): el pin de la flota pasa a cf5ef520 en una sola definicion y los remotos anidados se crean con git config (git 2.53)' -- strix-guard/tests/pin-flota.bash strix-guard/tests/instalar-hooks.bats strix-guard/tests/hallazgos-rango.bats strix-guard/README.md`

## Tarea 2 — Tests: instalador canónico y defecto de salud-hooks

**Pasos**

1. `git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico checkout 8534748 -- strix-guard/tests/instalar-hook-canonico.bats strix-guard/hooks/pre-push.sha256`
2. Medición de los 12 traídos antes de editarlos (se asevera en positivo: exactamente 1 not ok, el 5, el del sha
   del escáner; sale 0 si se cumple):
   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 'cd strix-guard && out="$(bats tests/instalar-hook-canonico.bats)"; printf "%s\n" "$out" | grep "^not ok"; test "$(grep -c "^not ok" <<<"$out")" -eq 1 && grep -q "^not ok 5 el escaner conserva su sha256" <<<"$out"'`
3. Aplicar el parche `t2a` (sha del escáner desde `pin-flota.bash`): `env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico awk '/^<!-- parche t2a -->$/{getline; f=1; next} f&&/^```$/{exit} f' .superpowers/minimax/mavis-gate-instalador-canonico-r2/plan.md > /home/cesar/ai-worktrees/scripts-salud-hooks-canonico/.superpowers/minimax/mavis-gate-instalador-canonico-r2/t2a.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply --check .superpowers/minimax/mavis-gate-instalador-canonico-r2/t2a.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply .superpowers/minimax/mavis-gate-instalador-canonico-r2/t2a.diff`
4. Aplicar el parche `t2b` (comentario del stub legacy y 6 tests nuevos al final de `salud-hooks.bats`): `env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico awk '/^<!-- parche t2b -->$/{getline; f=1; next} f&&/^```$/{exit} f' .superpowers/minimax/mavis-gate-instalador-canonico-r2/plan.md > /home/cesar/ai-worktrees/scripts-salud-hooks-canonico/.superpowers/minimax/mavis-gate-instalador-canonico-r2/t2b.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply --check .superpowers/minimax/mavis-gate-instalador-canonico-r2/t2b.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply .superpowers/minimax/mavis-gate-instalador-canonico-r2/t2b.diff`

<!-- parche t2a -->
```diff
--- a/strix-guard/tests/instalar-hook-canonico.bats
+++ b/strix-guard/tests/instalar-hook-canonico.bats
@@ -31,9 +31,9 @@
 INST="$RAIZ/instalar-hooks"
 PLANTILLA="$RAIZ/hooks/pre-push"
 ESCANER="$RAIZ/strix-guard"
-# sha256 del escaner: lo pinea la flota. Mientras sea este, el escaner NO se
-# puede tocar (cambiarlo obliga a republicar el pin en 45 repos).
-SHA_ESCANER="da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
+# sha256 del escaner: el pin de la flota, definido una sola vez en tests/pin-flota.bash.
+source "$RAIZ/tests/pin-flota.bash"
+SHA_ESCANER="$PIN_FLOTA"
 CERO="0000000000000000000000000000000000000000"
 
 setup() {
```

<!-- parche t2b -->
```diff
diff --git a/strix-guard/tests/salud-hooks.bats b/strix-guard/tests/salud-hooks.bats
index 5ff2292..1955ed4 100755
--- a/strix-guard/tests/salud-hooks.bats
+++ b/strix-guard/tests/salud-hooks.bats
@@ -38,10 +38,8 @@ setup() {
   printf '%s\n' '#!/usr/bin/env bash' '# STRIX_GUARD_HOOK_V1' '# fuente canonica' > "$GATE/hooks/post-commit"
   chmod +x "$GATE/hooks/post-commit"
 
-  # instalador canonico simulado: replica la semantica real de
-  # cmd_instalar_hook (preserva el hook previo como .xeon-strix-original
-  # SOLO si no era un hook STRIX; si ya era STRIX pero desalineado, lo
-  # actualiza en sitio y NO toca el original preservado).
+  # instalador LEGACY simulado ("strix-guard instalar-hook"): stub explicito de los tests previos; el defecto
+  # real es instalar-hooks, fijado por el test "sin STRIX_GUARD_INSTALLER...".
   printf '%s\n' \
     '#!/usr/bin/env bash' \
     '[[ "${1:-}" == "instalar-hook" ]] || exit 2' \
@@ -71,6 +69,7 @@ setup() {
   export STRIX_GUARD_ROOTS="$FAKE/muni $FAKE/personal"
   export STRIX_GUARD_INSTALLER="$GATE/strix-guard instalar-hook"
   export STRIX_GUARD_SUITES="$GATE/tests"
+  unset STRIX_GUARD_ESCANER   # el defecto ($STRIX_GUARD_DIR/strix-guard) no depende del entorno de quien corre las suites
 
   # repositorio con el hook alineado y sin riesgo
   repo_ok="$FAKE/muni/repo-ok"
@@ -268,3 +267,94 @@ assert d["total"]==8, d
   [[ "$output" == *"--reparar"* ]]
   [[ "$output" == *"--dry-run"* ]]
 }
+
+@test "sin STRIX_GUARD_INSTALLER, --reparar usa el instalador canonico instalar-hooks y no el legacy" {
+  unset STRIX_GUARD_INSTALLER
+  # stub del instalador canonico: anota el repo y copia la fuente del post-commit
+  printf '%s\n' \
+    '#!/usr/bin/env bash' \
+    'for repo in "$@"; do' \
+    '  printf "%s\n" "$repo" >> "'"$GATE"'/canonico.log"' \
+    '  dir="$(git -C "$repo" rev-parse --git-path hooks)"' \
+    '  [[ "$dir" != /* ]] && dir="$repo/$dir"' \
+    '  mkdir -p "$dir"' \
+    '  cp -a "'"$GATE"'/hooks/post-commit" "$dir/post-commit"' \
+    '  chmod +x "$dir/post-commit"' \
+    'done' \
+    > "$GATE/instalar-hooks"
+  chmod +x "$GATE/instalar-hooks"
+  run "$SCRIPT" --reparar
+  [ "$status" -eq 0 ]
+  [ -f "$GATE/canonico.log" ]
+  grep -qx "$FAKE/muni/repo-sin-gate" "$GATE/canonico.log"
+  grep -qx "$FAKE/muni/repo-desalineado" "$GATE/canonico.log"
+  # el stub canonico de este test no imprime nada; el legacy simulado imprime "  post-commit -> ...":
+  # si aparece, se llamo al legacy
+  [[ "$output" != *"  post-commit -> "* ]]
+  run bash -c "sha256sum '$FAKE/muni/repo-sin-gate/.git/hooks/post-commit' | cut -d' ' -f1"
+  [ "$output" = "$(sha256sum "$GATE/hooks/post-commit" | cut -d' ' -f1)" ]
+}
+
+@test "integracion: --reparar con el instalador canonico REAL realinea post-commit y deja la plantilla pre-push" {
+  unset STRIX_GUARD_INSTALLER
+  cp -a "$RAIZ/instalar-hooks" "$GATE/instalar-hooks"
+  cp -a "$RAIZ/lib" "$GATE/lib"
+  cp -a "$RAIZ/hooks/pre-push" "$GATE/hooks/pre-push"
+  unset STRIX_GUARD_ESCANER   # salud-hooks debe pasarle al instalador $STRIX_GUARD_DIR/strix-guard
+  run "$SCRIPT" --reparar
+  [ "$status" -eq 0 ]
+  for r in repo-sin-gate repo-desalineado; do
+    cmp -s "$GATE/hooks/post-commit" "$FAKE/muni/$r/.git/hooks/post-commit"
+    cmp -s "$GATE/hooks/pre-push" "$FAKE/muni/$r/.git/hooks/pre-push"
+    [ "$(tr -d '[:space:]' < "$FAKE/muni/$r/.git/hooks/strix-guard.sha256")" = "$(sha256sum "$GATE/strix-guard" | cut -d' ' -f1)" ]
+  done
+}
+
+@test "integracion: si el instalador real falla cerrado en un repo, --reparar no sale 0 y no toca el original" {
+  unset STRIX_GUARD_INSTALLER
+  unset STRIX_GUARD_ESCANER
+  cp -a "$RAIZ/instalar-hooks" "$GATE/instalar-hooks"
+  cp -a "$RAIZ/lib" "$GATE/lib"
+  cp -a "$RAIZ/hooks/pre-push" "$GATE/hooks/pre-push"
+  local h="$FAKE/muni/repo-desalineado/.git/hooks"
+  printf '%s\n' '#!/usr/bin/env bash' '# hook propio sin marca del gate' > "$h/post-commit"
+  printf '%s\n' '#!/usr/bin/env bash' '# original preservado distinto' > "$h/post-commit.xeon-strix-original"
+  local sha_orig
+  sha_orig="$(sha256sum "$h/post-commit.xeon-strix-original" | cut -d' ' -f1)"
+  run "$SCRIPT" --reparar
+  [ "$status" -ne 0 ]
+  [[ "$output" == *"fallo la reinstalacion"* ]]
+  [ "$(sha256sum "$h/post-commit.xeon-strix-original" | cut -d' ' -f1)" = "$sha_orig" ]
+  # repo por repo: el fallo de uno no impide reparar los demas
+  cmp -s "$GATE/hooks/post-commit" "$FAKE/muni/repo-sin-gate/.git/hooks/post-commit"
+}
+
+@test "sin STRIX_GUARD_INSTALLER y sin instalar-hooks, --reparar sale 2 (error de configuracion)" {
+  unset STRIX_GUARD_INSTALLER
+  rm -f "$GATE/instalar-hooks"
+  run "$SCRIPT" --reparar
+  [ "$status" -eq 2 ]
+  [[ "$output" == *"no existe el instalador"* ]]
+}
+
+@test "STRIX_GUARD_INSTALLER en blanco: --reparar sale 2 (error de configuracion), no 1" {
+  export STRIX_GUARD_INSTALLER=" "
+  run "$SCRIPT" --reparar
+  [ "$status" -eq 2 ]
+  [[ "$output" == *"no existe el instalador"* ]]
+}
+
+@test "sin STRIX_GUARD_INSTALLER y sin instalar-hooks, el modo informe no exige instalador" {
+  unset STRIX_GUARD_INSTALLER
+  rm -f "$GATE/instalar-hooks"
+  run "$SCRIPT" --json
+  [ "$status" -eq 1 ]
+  [[ "$output" != *"no existe el instalador"* ]]
+}
+
+@test "STRIX_GUARD_ESCANER inexistente: --reparar sale 2 (error de configuracion)" {
+  export STRIX_GUARD_ESCANER="$BATS_TEST_TMPDIR/no-existe"
+  run "$SCRIPT" --reparar
+  [ "$status" -eq 2 ]
+  [[ "$output" == *"no existe el escaner"* ]]
+}
```

**Tests de aceptación**

- `instalar-hook-canonico.bats`: 12 ok (la plantilla `79f51c5d…`, el pin `cf5ef520…` y los casos del gate).
- `salud-hooks.bats` nuevos, **ROJOS hoy** (main repara con el legacy): «sin STRIX_GUARD_INSTALLER, --reparar usa
  el instalador canonico…», «integracion: --reparar con el instalador canonico REAL…», «integracion: si el
  instalador real falla cerrado…», «sin STRIX_GUARD_INSTALLER y sin instalar-hooks, --reparar sale 2…»,
  «STRIX_GUARD_INSTALLER en blanco: --reparar sale 2…», «STRIX_GUARD_ESCANER inexistente: --reparar sale 2…».
  El de fallo cerrado comprueba además que `repo-sin-gate` igual se reparó (repo por repo). «…el modo informe no exige instalador»: verde hoy y después.
- Los 14 previos de `salud-hooks.bats`: verdes. Total 21: hoy exactamente 6 not ok y 15 ok.

**Verificación**

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 --rojo 'cd strix-guard && bats -f "sin STRIX_GUARD_INSTALLER, --reparar usa" tests/salud-hooks.bats'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 --rojo 'cd strix-guard && bats -f "integracion: --reparar con el instalador canonico REAL" tests/salud-hooks.bats'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 --rojo 'cd strix-guard && bats -f "si el instalador real falla cerrado" tests/salud-hooks.bats'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 --rojo 'cd strix-guard && bats -f "sin instalar-hooks, --reparar sale 2" tests/salud-hooks.bats'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 --rojo 'cd strix-guard && bats -f "STRIX_GUARD_INSTALLER en blanco" tests/salud-hooks.bats'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 'cd strix-guard && out="$(bats tests/salud-hooks.bats)"; test "$(grep -c "^not ok" <<<"$out")" -eq 6 && test "$(grep -c "^ok" <<<"$out")" -eq 15'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 --rojo 'cd strix-guard && bats -f "STRIX_GUARD_ESCANER inexistente" tests/salud-hooks.bats'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 2 'cd strix-guard && test "$(bats --count tests/instalar-hook-canonico.bats)" -eq 12 && bats tests/instalar-hook-canonico.bats && cd hooks && sha256sum -c pre-push.sha256'`

**Commit:** `git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico add -- strix-guard/tests/instalar-hook-canonico.bats strix-guard/hooks/pre-push.sha256 && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico commit --only -m 'test(strix-guard): fija el instalador canonico y que salud-hooks no repare con la copia embebida vieja' -- strix-guard/tests/instalar-hook-canonico.bats strix-guard/hooks/pre-push.sha256 strix-guard/tests/salud-hooks.bats`

## Tarea 3 — salud-hooks.sh repara con el instalador canónico

**Aplicar** el parche `t3` (cabecera; bloque de `:48-51` con el defecto `$DIR/instalar-hooks` y
`ESCANER_INSTALADOR`; guarda de instalador vacío o inexistente → salida 2 solo en `--reparar`;
`STRIX_GUARD_ESCANER` pasado solo en la llamada al instalador; escáner inexistente o no ejecutable → salida 2): `env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico awk '/^<!-- parche t3 -->$/{getline; f=1; next} f&&/^```$/{exit} f' .superpowers/minimax/mavis-gate-instalador-canonico-r2/plan.md > /home/cesar/ai-worktrees/scripts-salud-hooks-canonico/.superpowers/minimax/mavis-gate-instalador-canonico-r2/t3.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply --check .superpowers/minimax/mavis-gate-instalador-canonico-r2/t3.diff && git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico apply .superpowers/minimax/mavis-gate-instalador-canonico-r2/t3.diff`

<!-- parche t3 -->
```diff
diff --git a/strix-guard/verificacion/salud-hooks.sh b/strix-guard/verificacion/salud-hooks.sh
index 88a7521..d4906e4 100755
--- a/strix-guard/verificacion/salud-hooks.sh
+++ b/strix-guard/verificacion/salud-hooks.sh
@@ -31,7 +31,8 @@
 #   STRIX_GUARD_DIR        (defecto ~/Dev/scripts/strix-guard)
 #   STRIX_GUARD_ROOTS      (defecto "$HOME/Dev/muni $HOME/Dev/personal")
 #   STRIX_GUARD_HOOK       (defecto post-commit)
-#   STRIX_GUARD_INSTALLER  (defecto "$STRIX_GUARD_DIR/strix-guard instalar-hook")
+#   STRIX_GUARD_INSTALLER  (defecto "$STRIX_GUARD_DIR/instalar-hooks")
+#   STRIX_GUARD_ESCANER    (defecto "$STRIX_GUARD_DIR/strix-guard"; se pasa solo al instalador)
 #   STRIX_GUARD_SUITES     (defecto "$STRIX_GUARD_DIR/tests")
 #
 # Exit code:
@@ -45,10 +46,21 @@ set -uo pipefail
 DIR="${STRIX_GUARD_DIR:-$HOME/Dev/scripts/strix-guard}"
 HOOK="${STRIX_GUARD_HOOK:-post-commit}"
 ROOTS_RAW="${STRIX_GUARD_ROOTS:-$HOME/Dev/muni $HOME/Dev/personal}"
-INSTALLER_RAW="${STRIX_GUARD_INSTALLER:-$DIR/strix-guard instalar-hook}"
-# el instalador canonico es "<script> instalar-hook": se parte en dos piezas
-# para poder invocarlo sin quoting erroneo del comando completo.
+# EL INSTALADOR. El canonico es "$DIR/instalar-hooks": lee la plantilla del
+# gate de la fuente unica (hooks/pre-push) y la instala byte a byte.
+#
+# POR QUE NO "strix-guard instalar-hook". Ese subcomando lleva DENTRO una
+# COPIA EMBEBIDA de una plantilla VIEJA (rango de rama nueva sin remoto
+# validado): reinstalar con el degradaria el hook v2 de la flota. No se
+# corrige dentro del escaner porque su sha256 esta pineado en los repos de la
+# flota (ver la cabecera de instalar-hooks).
+# El instalador puede llevar argumentos: se parte en piezas para invocarlo
+# sin quoting erroneo del comando completo.
+INSTALLER_RAW="${STRIX_GUARD_INSTALLER:-$DIR/instalar-hooks}"
 read -r -a INSTALLER <<< "$INSTALLER_RAW"
+# el instalador real toma el escaner de STRIX_GUARD_ESCANER (instalar-hooks:539):
+# se le pasa SOLO a el, acoplado a $DIR (las suites de reparar() no lo heredan).
+ESCANER_INSTALADOR="${STRIX_GUARD_ESCANER:-$DIR/strix-guard}"
 SUITES="${STRIX_GUARD_SUITES:-$DIR/tests}"
 FUENTE="$DIR/hooks/$HOOK"
 
@@ -308,6 +320,8 @@ imprimir() {
 reparar() {
   log ""
   log "== Modo --reparar =="
+  if (( ${#INSTALLER[@]} == 0 )) || ! command -v -- "${INSTALLER[0]}" >/dev/null 2>&1; then error "no existe el instalador: ${INSTALLER_RAW}"; exit 2; fi
+  if [[ ! -f "$ESCANER_INSTALADOR" || ! -x "$ESCANER_INSTALADOR" ]]; then error "no existe el escaner: ${ESCANER_INSTALADOR}"; exit 2; fi
 
   # 1) las suites del gate deben estar en verde antes de reinstalar nada
   if [[ -d "$SUITES" ]] && compgen -G "$SUITES/*.bats" > /dev/null; then
@@ -351,7 +365,7 @@ reparar() {
     repo="$(find_repo_path "${REPOS[$i]}")"
     [[ -n "$repo" ]] || continue
     log "-- reinstalando: ${REPOS[$i]} ($repo)"
-    if "${INSTALLER[@]}" "$repo"; then
+    if STRIX_GUARD_ESCANER="$ESCANER_INSTALADOR" "${INSTALLER[@]}" "$repo"; then
       reparados=$((reparados + 1))
     else
       error "   fallo la reinstalacion en $repo"
```

**Verificación**

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 3 'cd strix-guard && out="$(bats tests/salud-hooks.bats)"; test "$(grep -c "^ok" <<<"$out")" -eq 21 && ! grep -q "^not ok" <<<"$out"'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 3 'cd strix-guard && STRIX_GUARD_ESCANER=/no/existe bats tests/salud-hooks.bats'` (entorno contaminado:
  el `setup` hace `unset STRIX_GUARD_ESCANER`, así que debe salir 0)
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 3 'cd strix-guard && bats tests/salud-hooks.bats tests/instalar-hook-canonico.bats tests/instalar-hooks.bats tests/hooks-regression.bats && cd .. && shellcheck -x strix-guard/verificacion/salud-hooks.sh'`
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 3 '! grep -nE "^[[:space:]]*export STRIX_GUARD_ESCANER" strix-guard/verificacion/salud-hooks.sh && grep -qF "if STRIX_GUARD_ESCANER=\"\$ESCANER_INSTALADOR\" \"\${INSTALLER[@]}\" \"\$repo\"; then" strix-guard/verificacion/salud-hooks.sh'`

**Commit:** `git -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico commit --only -m 'fix(strix-guard): salud-hooks repara con el instalador canonico y no con la copia embebida vieja' -- strix-guard/verificacion/salud-hooks.sh`

## Tarea final

Cada uno con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; env -C /home/cesar/ai-worktrees/scripts-salud-hooks-canonico bash "$S/verificar.sh" mavis-gate-instalador-canonico-r2 final '<comando>'`, todos en exit 0:

1. `cd strix-guard && out="$(bats tests/)"; rc=$?; printf "%s\n" "$out" | grep -E "^(not ok|1\.\.)"; test $rc -eq 0 && ! grep -q "^not ok" <<<"$out" && test "$(head -1 <<<"$out")" = "1..288"`
2. `shellcheck -x strix-guard/verificacion/salud-hooks.sh`
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep .` (si analiza 0 archivos, se anota «sin cobertura», no «sin
   hallazgos»)
5. `! git grep -nE 'STRIX_GUARD_INSTALLER=.*instalar-hook([^s]|$)' -- . ':!strix-guard/tests' ':!.superpowers' ':!strix-guard/CORRECCION-STRIX.md'`
6. `test "$(git rev-list --count a589de9..HEAD)" -eq 3 && test -z "$(git status --short -- . ':!.superpowers')"`
7. `! git grep -n da34f9b8 -- strix-guard/tests strix-guard/README.md && git grep -qn 'source "$RAIZ/tests/pin-flota.bash"' -- strix-guard/tests/instalar-hook-canonico.bats`

## Fuera de alcance

- Republicar el pin `cf5ef520…` en los repos de la flota (lo hace César; este plan solo alinea suites y README).
- `strix-guard/CORRECCION-STRIX.md` (histórico, cita `da34f9b8…` a propósito).
- Corregir la copia embebida de `strix-guard/strix-guard` (cambiaría el pin).
- `5d9961e` y `preflight-allowlist.bats` (rama allowlist, `allowlist-portafolio-backend-r4`, que se apila sobre esta).
- Push, PR y merge (los hace el arquitecto tras APROBADO; zona sensible: sin merge).
- El checkout `/home/cesar/Dev/scripts`.

## Crítica

Ronda 1 (Opus, 10-dic): 5 objeciones, todas aplicadas: comando de aplicar literal sin `bash -c` (a un `.diff` en
`.superpowers/`, con `--check`); verificaciones con `S=…` y `env -C` completos; la medición previa de los 12 tests
traídos sin `--rojo`, aseverada en positivo; la tarea final comprueba que no vuelve `da34f9b8` y que
`instalar-hook-canonico.bats` usa `pin-flota.bash`; el diagnóstico del instalador en blanco corregido (hoy sale 1
porque `:354` ejecuta `"$repo"`).

Ronda 2 (Opus, 10-dic): 4 objeciones, todas aplicadas: la regla de verificación ya no duplica `env -C` (la forma
`env -C <dir> S=…` sin comando imprimía el entorno); guarda y test del escáner inexistente → salida 2 (21 tests,
6 rojos hoy, `1..288`; ensayado: rojo 6/15 sobre el código de main, verde 21/21 con t3); el test de fallo cerrado
comprueba que `repo-sin-gate` se reparó igual; la Tarea 1 exige que el test 71 corra sin skip.

Ronda 3 (Opus, 10-dic): 2 objeciones, aplicadas: sin el marcador de ruta del worktree en comandos literales (checkout y commits completos
por tarea); el grep de llamadores legacy excluye `.superpowers/` (planes históricos versionados) y
`CORRECCION-STRIX.md` (medido hoy sobre `a589de9`: sin coincidencias ni con ni sin la exclusión).

Ronda 4 (Opus, 10-dic): 1 objeción, aplicada: el `setup` de `salud-hooks.bats` hace `unset STRIX_GUARD_ESCANER`
(parche t2b regenerado), para que los tests de `--reparar` no dependan del entorno de quien los corre; los `unset`
de los dos tests de integración se conservan como documentación. Ensayado: rojo 6/15 antes de t3, verde 21/21
después y 21/21 con `STRIX_GUARD_ESCANER=/no/existe`; la Tarea 3 lo verifica.

PLAN_LISTO
