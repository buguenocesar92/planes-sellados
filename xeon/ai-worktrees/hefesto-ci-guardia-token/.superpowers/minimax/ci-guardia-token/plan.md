# Plan ci-guardia-token — la caché de vendor nunca se guarda si contiene el token de Composer

Worktree `~/ai-worktrees/hefesto-ci-guardia-token` · rama `fix/ci-guardia-token` (desde `origin/develop` `5d5e82b`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- `.github/workflows/ci.yml:102-107` y `:262-268` cachean `vendor` con `actions/cache` (se guarda en el post-step al
  final del job, solo si el job terminó bien). Los pasos «Instalar dependencias (push/manual confiable)» (`:111-124`) e
  «Instalar dependencias PHP (push/manual confiable)» (`:272-285`) cargan `COMPOSER_GH_TOKEN` en la config global de
  Composer (fuera de `vendor`). Hoy no se ve el token en `vendor`, pero si un paquete cayera a instalación desde
  source, el remoto de su `.git` podría llevarlo y quedaría en la caché de Actions (en muni pasó con este patrón).
- Guardia pedida por dev-49 (27-nov), con dos correcciones del arquitecto: `cmd && { …; exit 1; }` como última línea
  devuelve 1 cuando NO hay coincidencia (rompería el paso sano), y con token vacío `grep -F ""` coincide con todo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son tres líneas de shell repetidas en dos pasos.

## Tarea 1 — guardia en los dos pasos de instalación confiable

Al FINAL del bloque `run:` de cada uno de los dos pasos «(push/manual confiable)» de `.github/workflows/ci.yml`,
después de `composer install …`, agregar exactamente:

```bash
          # La caché de `vendor` se guarda al terminar el job: si el token quedó dentro (p. ej. en el remoto
          # de un paquete instalado desde source), el paso falla y la caché no se guarda. -q no imprime la
          # coincidencia en el log; -F no interpreta el token como regex.
          if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
              echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
              exit 1
          fi
```

No se cambia ningún otro paso ni otro workflow.

Verificación (la guardia se prueba fuera del workflow con el mismo texto que quedó en `ci.yml`):
- `bash $S/verificar.sh ci-guardia-token 1 'actionlint .github/workflows/ci.yml'`
- `bash $S/verificar.sh ci-guardia-token 1 'test "$(grep -c "grep -rqF -- \"\$COMPOSER_GH_TOKEN\" vendor" .github/workflows/ci.yml)" -eq 2'`
- `bash $S/verificar.sh ci-guardia-token 1 'bash tools/ci/probar-guardia-token.sh'` con el script de la Tarea 2.

## Tarea 2 — prueba local de la guardia

Archivo nuevo `tools/ci/probar-guardia-token.sh` (ejecutable), exactamente:

```bash
#!/usr/bin/env bash
# Prueba la guardia «token en vendor» de .github/workflows/ci.yml: extrae el bloque `if … fi` tal cual
# está en el workflow y lo corre en tres escenarios. Sale 0 si los tres dan lo esperado.
set -uo pipefail
raiz="$(cd "$(dirname "$0")/../.." && pwd)"
bloque="$(awk '/if \[ -n "\$COMPOSER_GH_TOKEN" \] && grep -rqF/{f=1} f{print} f&&/^ *fi$/{exit}' "$raiz/.github/workflows/ci.yml")"
[[ -n "$bloque" ]] || { echo "no encontré la guardia en ci.yml"; exit 2; }
tmp="$(mktemp -d)"; trap 'rm -rf "$tmp"' EXIT
mkdir -p "$tmp/vendor/acme/pkg"; echo 'nada que ver' > "$tmp/vendor/acme/pkg/a.txt"
correr() { ( cd "$tmp" && COMPOSER_GH_TOKEN="$1" bash -c "set -e; $bloque" ) > "$tmp/salida" 2>&1; echo $?; }
fallos=0
[[ "$(correr 'ghp_falso.123+abc')" == 0 ]] || { echo "FALLO: sin token en vendor debía pasar"; fallos=1; }
[[ "$(correr '')" == 0 ]] || { echo "FALLO: con token vacío debía pasar"; fallos=1; }
echo 'url = https://ghp_falso.123+abc@github.com/x/y' > "$tmp/vendor/acme/pkg/.git-config"
[[ "$(correr 'ghp_falso.123+abc')" == 1 ]] || { echo "FALLO: con token en vendor debía fallar"; fallos=1; }
grep -qF 'ghp_falso.123+abc' "$tmp/salida" && { echo "FALLO: la salida no debe mostrar el token"; fallos=1; }
[[ "$fallos" == 0 ]] && echo "guardia OK"
exit "$fallos"
```

Orden: hacer esta Tarea 2 ANTES de editar `ci.yml`, para registrar el rojo (el script sale 2, «no encontré la guardia»):
`bash $S/verificar.sh ci-guardia-token 2 --rojo 'bash tools/ci/probar-guardia-token.sh'`. Después hacer la Tarea 1.
Verde: `bash $S/verificar.sh ci-guardia-token 2 'bash tools/ci/probar-guardia-token.sh'`

## Tarea final

- `bash $S/verificar.sh ci-guardia-token final 'actionlint .github/workflows/ci.yml && bash tools/ci/probar-guardia-token.sh && shellcheck tools/ci/probar-guardia-token.sh'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commit local en español, sin atribución a IA. Sin push (va en PR aparte después de #147).

## Fuera de alcance

- Otros workflows, el despachador y la config del CI del Xeon, el resto de `ci.yml`.

PLAN_LISTO
