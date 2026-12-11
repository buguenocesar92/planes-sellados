# Plan: `gh pr create` con hint en stderr deja `pr=` con basura

## Diagnóstico
- `release-main.sh:35-37`: `url=$(gh pr create … 2>&1 | tail -1)` y `pr="${url##*/}"`. gh 2.106 escribe en stderr un hint
  de varias líneas («hint: if you need to wait for this pull request… gh event listen …»). Con `2>&1` la última línea
  es el hint, `pr` queda con basura, `gh pr view` falla y se informa «checks no verificables» aunque el PR se creó
  (dispositivos #147). No hay validación de que `pr` sea un número.
- Mismo defecto (`gh pr create … 2>&1 | tail -1`) en otros tres sitios:
  - `tren.sh:327` (`url`, luego `TREN_PR="${url##*/}"`; ya valida `^[0-9]+$` pero la PR se abandona por culpa del hint).
  - `paso-cve.sh:53` (`pr=…`; ya tiene `[ -z "$pr" ]` pero con basura no está vacío).
  - `cved-merge-release.sh:69` (`n=… | tail -1 | sed 's|.*/||'`; sin validación posterior).
- Revisados y que quedan igual (grep `tail -1|head -1|2>&1 |` sobre `*.sh`, sin tests/):
  - `instalar-personal.sh:241` `gh auth token … >/dev/null 2>&1`: solo descarta salida, no captura; sin defecto.
  - `release-main.sh:21,23,28,29,38,40`: `gh api/pr list/pr view … 2>/dev/null` con `--jq`/`-q`: stdout limpio, stderr descartado; sin defecto.
  - `cved-merge-release.sh:67,70`, `paso-cve.sh:46,59`: `gh pr list/view … 2>/dev/null` con `--jq`; sin defecto.
  - `release-main.sh:41` `motivo="$(… gate_pr_checks_verdes … 2>&1)"`: captura a propósito el mensaje del gate (no es salida de gh con `tail`); sin defecto.
  - Cualquier otro `tail -1`/`head -1` del repo no filtra salida de `gh` (verificar con el grep del criterio 4).

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: es un filtro de una línea (grep de la URL) en cuatro llamadas puntuales de un script de shell; un helper o patrón añadiría indirección sin beneficio.

## Tarea 1
Archivos: `release-main.sh`, `tren.sh`, `paso-cve.sh`, `cved-merge-release.sh`, nuevo `tests/test-release-main-pr-hint.bats`.

### Cambio
Patrón común (stderr NO se mezcla; se descarta; se queda solo con la línea que es exactamente una URL de PR):
`url=$(gh pr create … 2>/dev/null | grep -E '^https://github\.com/.+/pull/[0-9]+$' | tail -1)`
y `pr="${url##*/}"`.
1. `release-main.sh`: reemplazar `2>&1 | tail -1` por `2>/dev/null | grep -E '^https://github\.com/.+/pull/[0-9]+$' | tail -1`. Tras `pr="${url##*/}"` añadir:
   `if [[ ! "$pr" =~ ^[0-9]+$ ]]; then echo ' → ERROR: gh pr create no devolvió la URL del PR; no se verifican checks'; continue; fi`
   (una sola línea de salida por repo, igual que los otros «→ BLOQUEADO»; el `printf` previo del nombre del repo ya salió).
2. `tren.sh:327`: mismo filtro; el `log` de error debe decir `gh no devolvió la URL del PR` (en vez de imprimir `$url`).
3. `paso-cve.sh:53`: mismo filtro (el `[ -z "$pr" ]` posterior ya falla con mensaje claro).
4. `cved-merge-release.sh:69`: mismo filtro (conserva el `sed 's|.*/||'`), y tras el `fi` del `if [ -z "$n" ]` añadir
   `[ -n "$n" ] || { log "$r: retro: gh no devolvió la URL del PR"; pendientes=1; continue; }`.

### Test (archivo completo `tests/test-release-main-pr-hint.bats`)
```bash
#!/usr/bin/env bats
# release-main.sh: el número del PR sale de la URL que gh pr create imprime en STDOUT; el hint multilínea de gh 2.106
# (stderr) no puede contaminarlo. Sin URL se falla con mensaje claro, sin seguir con pr vacío.
bats_require_minimum_version 1.5.0

setup() {
  FX="$BATS_TEST_TMPDIR/fx"; STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  mkdir -p "$FX" "$BATS_TEST_TMPDIR/bin" "$BATS_TEST_TMPDIR/home"
  : > "$STUB_LOG"
  SCRIPT="$BATS_TEST_TMPDIR/release-main.sh"
  sed "s#^GATE=.*#GATE=$BATS_TEST_DIRNAME/../gate-8a51.sh#" "$BATS_TEST_DIRNAME/../release-main.sh" > "$SCRIPT"
  cat > "$BATS_TEST_TMPDIR/bin/gh" <<'STUB'
#!/usr/bin/env bash
printf 'gh %s\n' "$*" >> "$STUB_LOG"
case "${1:-} ${2:-}" in
  "auth token") echo tok-falso; exit 0 ;;
  "pr list") exit 0 ;;   # no hay release abierto: el script debe crearlo
  "pr create")
    if [ -r "$FX/sin-url" ]; then
      echo "error: no se pudo crear" >&2; exit 1
    fi
    {
      echo "hint: if you need to wait for this pull request to be merged or checked, you can run:"
      echo "hint:   gh event listen --repo muni-graneros/demo pull_request"
      echo "hint: (esta es la ultima linea de stderr)"
    } >&2
    echo "https://github.com/muni-graneros/demo/pull/147"
    exit 0 ;;
  "pr view")
    if [[ " $* " == *" headRefOid "* ]]; then echo abc1230000000000000000000000000000000000; else echo "MERGEABLE CLEAN"; fi
    exit 0 ;;
  "pr checks")
    if [[ " $* " == *" --json "* ]]; then echo '[{"name":"t","bucket":"pass"}]'; fi
    exit 0 ;;
esac
[ "${1:-}" = api ] || { echo "gh falso: llamada no prevista ($*)" >&2; exit 97; }
ruta=""; for a in "$@"; do case "$a" in repos/*) ruta="$a" ;; esac; done
case "$ruta" in
  */branches/main) echo '{"name":"main"}' ;;
  */compare/main...develop) echo 3 ;;
  *) echo '{"number":147,"head":{"sha":"abc1230000000000000000000000000000000000"},"base":{"ref":"main"}}' ;;
esac
STUB
  printf '#!/usr/bin/env bash\nexit 0\n' > "$BATS_TEST_TMPDIR/bin/sleep"
  chmod +x "$BATS_TEST_TMPDIR/bin/gh" "$BATS_TEST_TMPDIR/bin/sleep"
  export FX STUB_LOG PATH="$BATS_TEST_TMPDIR/bin:$PATH" HOME="$BATS_TEST_TMPDIR/home"
  unset GH_TOKEN GATE_4A_MODO TITULO MERGEAR
  export AUTORIZAR_MAIN=1
}

@test "test_release_main_pr_create_con_hint_en_stderr_toma_el_numero_de_la_url" {
  run --separate-stderr bash "$SCRIPT" demo
  [ "$status" -eq 0 ]
  [[ "$output" == *"PR #147 (+3) MERGEABLE CLEAN, checks verdes"* ]] || { echo "stdout: $output"; return 1; }
  grep -q '^gh pr view 147 -R muni-graneros/demo ' "$STUB_LOG" || { cat "$STUB_LOG"; return 1; }
}

@test "test_release_main_pr_create_sin_url_falla_con_mensaje_y_no_sigue" {
  : > "$FX/sin-url"
  run --separate-stderr bash "$SCRIPT" demo
  [ "$status" -eq 0 ]
  [[ "$output" == *"gh pr create no devolvió la URL del PR"* ]] || { echo "stdout: $output"; return 1; }
  if grep -q '^gh pr view' "$STUB_LOG"; then cat "$STUB_LOG"; return 1; fi
  if grep -q '^gh pr checks' "$STUB_LOG"; then cat "$STUB_LOG"; return 1; fi
}

@test "test_ningun_gh_pr_create_mezcla_stderr_con_tail" {
  # ningún script (fuera de tests/) vuelve a capturar `gh pr create … 2>&1 | tail -1`
  run bash -c "grep -nE 'gh(_m)? pr create.*2>&1 *\\| *tail' \"$BATS_TEST_DIRNAME\"/../*.sh"
  [ "$status" -eq 1 ] || { echo "$output"; return 1; }
}
```
Nota: `release-main.sh` pone `--body` en la línea siguiente a `gh pr create`; el grep del tercer test mira la línea con `2>&1 | tail`,
así que debe cubrir también esa línea: usar `grep -nE '2>&1 *\| *tail -1' *.sh` y comprobar que ninguna línea restante pertenece a un `gh pr create`
(si hay otros `2>&1 | tail -1` legítimos, acotar el grep a las líneas de `release-main.sh`, `tren.sh`, `paso-cve.sh`, `cved-merge-release.sh` y a las 2 líneas previas con `grep -B2`).

### Verificación
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
1. Rojo (antes de implementar): `bash $S/verificar.sh release-pr-hint 1 --rojo 'bats tests/test-release-main-pr-hint.bats'`
2. Verde (después): `bash $S/verificar.sh release-pr-hint 1 'bats tests/test-release-main-pr-hint.bats tests/test-release-main-checks.bats tests/test-release-main-head.bats tests/test-tren-checks.bats && shellcheck -S warning release-main.sh tren.sh paso-cve.sh cved-merge-release.sh'`
   (si shellcheck ya reportaba avisos previos en esos scripts, no introducir nuevos: comparar con `git show origin/main:<archivo> | shellcheck -S warning -` y dejar constancia.)

### Criterios de aceptación
1. Los 3 tests nuevos pasan y fallan antes del cambio (rojo real).
2. Suites bats existentes de release-main y tren siguen en verde.
3. `shellcheck -S warning` sin avisos nuevos en los 4 scripts.
4. Ningún `gh pr create` de los 4 scripts captura stderr con `2>&1`.
5. Commit local con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Fuera de alcance
- Cambiar `gate-8a51.sh`, `config.sh` o cualquier script no listado.
- Tocar `/var/lib/ci-xeon`, `/etc/ci-xeon`, `/usr/local/lib/ci-xeon`, reiniciar servicios, sudo.
- Reescribir los demás tests existentes o el arnés de la skill.
- Silenciar el hint con `GH_PROMPT_DISABLED` u otras variables de gh.

PLAN_LISTO
