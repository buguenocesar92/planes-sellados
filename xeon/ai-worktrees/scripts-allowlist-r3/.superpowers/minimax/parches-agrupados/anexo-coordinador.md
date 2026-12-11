# Anexo del arquitecto: segunda ronda de corrección por el code review de Copilot (29-nov)

La primera ronda (commit `586c5d0`) fijó el commit de `develop` solo en `--aplicar` y comparó el contenido de
`.github/dependabot.yml`. El code review de seguimiento de Copilot (`revision-copilot-directa.md`) volvió a dar
**VEREDICTO: CAMBIOS** con un hallazgo MEDIO, que el arquitecto reprodujo con un test (rojo demostrado):

> `agrupar-parches:223-229` aún permite una carrera que cambia el árbol de `develop` sin modificar
> `.github/dependabot.yml`. Por ejemplo, si se evalúa sin ese archivo y otra sesión añade `package.json`, el contenido
> fijado sigue siendo vacío y la aplicación usa el commit nuevo mediante un parche generado sobre el estado antiguo.
> […] la evaluación debe fijar y verificar el commit completo, no solo el contenido de ese archivo.

Corrección: `evaluar` resuelve la ref UNA vez a su commit, lee todo de ese commit y lo anota en
`$tmp/<entidad>-<repo>.base`; `--aplicar` crea el worktree desde ese commit y, si la ref ya no apunta a él, sale 1
«cambió durante la evaluación» sin tocar nada. La salida del modo diff no cambia (el detalle sigue siendo el nombre de
la ref).

## Qué hacer (una sola corrección, TDD, sin tocar nada más)

Archivos: `tests/agrupar-parches-aplicar.bats` y `agrupar-parches`. No se toca el plan sellado ni `ci-xeon/**`.

1. **Test primero.** En `tests/agrupar-parches-aplicar.bats`, inmediatamente antes de la línea
   `@test "un GIT_DIR o GIT_INDEX_FILE heredado (llamado desde un hook) no redirige a otro repo" {`, insertar este
   test completo (seguido de una línea vacía). El test de la ronda anterior («si develop avanza mientras se evalúa,
   --aplicar no pisa ese cambio…») se conserva tal cual.

```bash
@test "si develop avanza mientras se evalúa sin tocar dependabot.yml (otro ecosistema), --aplicar tampoco sigue: 1" {
  repo_con muni demo composer.json='{}'
  r="$AGRUPAR_DEV/muni/demo"
  # el commit de otra sesión agrega package.json: el archivo generado sobre el commit viejo no traería npm
  git -C "$r" checkout -q -b otra develop
  echo '{}' > "$r/package.json"; git -C "$r" add package.json
  git -C "$r" commit -q -m "otra sesión"; nuevo="$(git -C "$r" rev-parse HEAD)"
  git -C "$r" checkout -q main
  # jq de prueba (primero en el PATH): al leer composer.json mueve develop; después es el jq de verdad
  mkdir -p "$BATS_TEST_TMPDIR/bin-carrera"
  printf '#!/usr/bin/env bash\ngit -C "%s" update-ref refs/heads/develop "%s"\nexec "%s" "$@"\n' \
    "$r" "$nuevo" "$(command -v jq)" > "$BATS_TEST_TMPDIR/bin-carrera/jq"
  chmod +x "$BATS_TEST_TMPDIR/bin-carrera/jq"
  run --separate-stderr env PATH="$BATS_TEST_TMPDIR/bin-carrera:$PATH" "$AP" --entidad muni --aplicar demo
  [ "$status" -eq 1 ] || { echo "$status $output $stderr"; return 1; }
  [[ "$stderr" == *"cambió durante la evaluación"* ]]
  [ "$(git -C "$r" rev-parse develop)" = "$nuevo" ]          # control: la carrera ocurrió de verdad
  [ ! -e "$AGRUPAR_WT_DIR/agrupar-parches-demo" ]
  run ! git -C "$r" rev-parse --verify --quiet "$RAMA"
}

```

   Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh parches-agrupados 2 --rojo 'bats tests/agrupar-parches-aplicar.bats'`
   → `1..12`, falla solo el test nuevo (sale 0 en vez de 1).

2. **Corrección.** Aplicar a `agrupar-parches` exactamente este diff (nada más):

```diff
--- a/agrupar-parches
+++ b/agrupar-parches
@@ -145,19 +145,24 @@
 # evaluar <entidad> <repo>: imprime "<estado>\t<detalle>" y deja en $tmp/<entidad>-<repo>.{orig,nuevo} lo que
 # corresponda. Estados: al-dia, cambia, nuevo, sin-ecosistemas, sin-develop, manual, excluido, error.
 evaluar() {
-  local ent="$1" nombre="$2" repo="$DEV/$1/$2" ref orig nuevo conflictos rc
+  local ent="$1" nombre="$2" repo="$DEV/$1/$2" ref sha orig nuevo conflictos rc
   orig="$tmp/$ent-$nombre.orig"; nuevo="$tmp/$ent-$nombre.nuevo"
   if excluido "$nombre"; then printf 'excluido\tlo lleva otra sesión\n'; return 0; fi
   ref="$(base_de "$repo")" || { printf 'sin-develop\tno hay develop ni origin/develop\n'; return 0; }
+  # Todo se lee del MISMO commit, que queda anotado para --aplicar: la rama puede moverse (otra sesión) mientras
+  # se evalúa, y leerla por nombre cada vez mezclaría dos árboles.
+  sha="$(git -C "$repo" rev-parse --verify --quiet "$ref^{commit}")" \
+    || { printf 'sin-develop\tno hay develop ni origin/develop\n'; return 0; }
+  printf '%s\n' "$sha" > "$tmp/$ent-$nombre.base"
   # Con .github (o el archivo) como enlace simbólico, --aplicar escribiría a través del enlace, fuera del worktree.
-  if git -C "$repo" ls-tree "$ref" -- .github "$ARCHIVO" 2>/dev/null | grep -q '^120000 '; then
+  if git -C "$repo" ls-tree "$sha" -- .github "$ARCHIVO" 2>/dev/null | grep -q '^120000 '; then
     printf 'manual\t.github o %s es un enlace simbólico\n' "$ARCHIVO"; return 0
   fi
-  if git -C "$repo" ls-tree "$ref" -- .github 2>/dev/null | grep -qE '^[0-9]+ (blob|commit) '; then
+  if git -C "$repo" ls-tree "$sha" -- .github 2>/dev/null | grep -qE '^[0-9]+ (blob|commit) '; then
     printf 'manual\t.github no es un directorio\n'; return 0
   fi
-  if git -C "$repo" cat-file -e "$ref:$ARCHIVO" 2>/dev/null; then
-    git -C "$repo" show "$ref:$ARCHIVO" > "$orig"
+  if git -C "$repo" cat-file -e "$sha:$ARCHIVO" 2>/dev/null; then
+    git -C "$repo" show "$sha:$ARCHIVO" > "$orig"
     if ! "$YQ" -e '.updates | type == "!!seq"' "$orig" >/dev/null 2>&1; then
       printf 'error\t%s no es YAML válido o no tiene updates\n' "$ARCHIVO"; return 0
     fi
@@ -174,7 +179,7 @@
     return 0
   fi
   : > "$orig"
-  rc=0; generar "$repo" "$ref" > "$nuevo" || rc=$?
+  rc=0; generar "$repo" "$sha" > "$nuevo" || rc=$?
   case "$rc" in
     0) printf 'nuevo\t%s\n' "$ref" ;;
     3) printf 'sin-ecosistemas\tsin composer.json, package.json ni workflows en develop\n' ;;
@@ -220,12 +225,10 @@
   if [[ -e "$wt" ]] || git -C "$repo" rev-parse --verify --quiet "refs/heads/$RAMA" >/dev/null; then
     error "ya existe $wt o la rama $RAMA en $ENTIDAD/$APLICAR: no se toca"; exit 3
   fi
-  # evaluar leyó $ref por nombre. Se fija su commit y se comprueba que el archivo de ESE commit es el evaluado: si
-  # develop avanzó entre medio (otra sesión), el commit pisaría un cambio que el diff no mostró.
-  base="$(git -C "$repo" rev-parse --verify --quiet "$ref^{commit}")" \
-    || { error "$ENTIDAD/$APLICAR: $ref ya no existe"; exit 1; }
-  git -C "$repo" show "$base:$ARCHIVO" > "$tmp/base-fijada" 2>/dev/null || : > "$tmp/base-fijada"
-  cmp -s "$tmp/base-fijada" "$tmp/$ENTIDAD-$APLICAR.orig" \
+  # El worktree sale del commit que evaluar leyó (anotado en .base), no del nombre de la rama. Si develop avanzó
+  # entre medio (otra sesión), lo evaluado ya no es develop: no se aplica sobre una base vieja ni se pisa lo nuevo.
+  base="$(cat "$tmp/$ENTIDAD-$APLICAR.base")"
+  [[ "$(git -C "$repo" rev-parse --verify --quiet "$ref^{commit}" || true)" == "$base" ]] \
     || { error "$ENTIDAD/$APLICAR: $ref cambió durante la evaluación: vuelve a correr, no se tocó nada"; exit 1; }
   mostrar_diff "$ENTIDAD" "$APLICAR"
   limpiar_wt() { git -C "$repo" worktree remove --force "$wt" >/dev/null 2>&1 || true
```

   Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh parches-agrupados 2 'bats tests/agrupar-parches.bats tests/agrupar-parches-aplicar.bats && shellcheck -x agrupar-parches tests/agrupar-parches-ayudante.bash'`
   → exit 0, `1..26`, 26 ok.

3. **Commit** (`git commit --only -- agrupar-parches tests/agrupar-parches-aplicar.bats`, sin atribución a IA):
   `fix(agrupar-parches): evalúa y aplica sobre un único commit de develop, no sobre el nombre de la rama`.

4. **Verificación final**: volver a registrar las tres entradas `final` del plan (el comando encadenado de
   «Verificación final», `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`). Los rojos de la suite
   completa tienen que seguir siendo exactamente los 3 de `linea-base-rojos.txt`.

Contrato de `--aplicar` que queda: la rama se crea desde el commit evaluado; si la ref base se movió durante la
evaluación → **1** «cambió durante la evaluación», sin worktree ni rama.
