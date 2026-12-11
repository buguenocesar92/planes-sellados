# Plan ci-guardia-token-2 — la misma guardia en todos los workflows que guardan la caché de vendor

Worktree `~/ai-worktrees/hefesto-ci-guardia-token` · rama `fix/ci-guardia-token` · base `5467c4b`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- `ci-guardia-token` puso la guardia en los dos pasos confiables de `.github/workflows/ci.yml`. Pero la caché
  `composer-${{ runner.os }}-${{ hashFiles('composer.lock') }}` con `path: vendor` es la MISMA clave en
  `.github/workflows/generador.yml:115-119` (instalación confiable con token en `:125-136`) y en
  `.github/workflows/integracion-nucleo.yml:67-71` (instalación confiable en `:74-85`). Cualquiera de esas corridas
  puede ser la que guarde la caché: sin guardia ahí, el hueco sigue.
- `generador.yml:210-220` instala en `/tmp/sistema-de-prueba` (proyecto generado), que no se cachea: queda fuera.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es el mismo bloque de shell en dos pasos más.

## Tarea 1 — prueba local sobre todos los workflows

Reescribir `tools/ci/probar-guardia-token.sh` para que:
1. Recorra `generador.yml`, `integracion-nucleo.yml` y `ci.yml` de `.github/workflows/`.
2. Exija que el total de apariciones de `grep -rqF -- "$COMPOSER_GH_TOKEN" vendor` en esos tres archivos sea
   exactamente 4 (2 en `ci.yml`, 1 en cada uno de los otros); si no, `echo` del conteo por archivo y salida 2.
3. Para CADA bloque `if … fi` encontrado (no solo el primero), corra los tres escenarios que ya prueba hoy
   (sin token en vendor → 0; token vacío → 0; token en vendor → 1 y la salida no contiene el token).
4. Termine con `guardia OK` y salida 0 solo si todo pasa.
Mantener `set -uo pipefail`, el `mktemp -d` con `trap` y que nunca imprima el token falso.

Orden: hacer esta tarea ANTES de la Tarea 2 para registrar el rojo (sale 2 por el conteo):
`bash $S/verificar.sh ci-guardia-token-2 1 --rojo 'bash tools/ci/probar-guardia-token.sh'`.

## Tarea 2 — guardia en generador.yml e integracion-nucleo.yml

Al FINAL del bloque `run:` de «Instalar dependencias (push/manual confiable)» de `generador.yml` (`:125-136`) y de
`integracion-nucleo.yml` (`:74-85`), después de `composer install …`, agregar el MISMO bloque que ya está en `ci.yml`
(comentario de tres líneas + `if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then …
exit 1; fi`), con la misma indentación del `run:` de ese paso. No tocar `generador.yml:210-220` ni otro paso.

Verificación:
- `bash $S/verificar.sh ci-guardia-token-2 2 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && bash tools/ci/probar-guardia-token.sh'`

## Tarea final

- `bash $S/verificar.sh ci-guardia-token-2 final 'actionlint .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/integracion-nucleo.yml && bash tools/ci/probar-guardia-token.sh && shellcheck tools/ci/probar-guardia-token.sh'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commits locales en español, sin atribución a IA. Sin push.

## Fuera de alcance

- `desplegar.yml`, el despliegue, la config del CI del Xeon, otros pasos y workflows.

PLAN_LISTO
