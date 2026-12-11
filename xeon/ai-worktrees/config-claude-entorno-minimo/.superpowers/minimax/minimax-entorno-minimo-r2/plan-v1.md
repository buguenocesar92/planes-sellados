Zona sensible: aislamiento del constructor (`entorno-minimo.sh`, `minimax-construye.sh`). Construye sonnet vía claude-api (César, 6-dic). Revisa Opus.

# minimax-entorno-minimo-r2: corrección de dos tests del plan sellado y una precisión de diseño

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

## Diagnóstico

El slug `minimax-entorno-minimo` (plan v11, base 743259e) quedó construido en dd6dce0 con una sola verificación en rojo, `bats tests/entorno-minimo.bats tests/minimax-construye.bats tests/minimax-cuentas.bats` (exit 1). Las dos causas son errores del plan, no del código:

1. **em22** (`$K/tests/entorno-minimo.bats:546-562`). El bloqueo del socket abstracto funciona: dentro del entorno, `connect` falla con `PermissionError: Operation not permitted`. Pero la sonda de la línea 558 corre `python3 -c "$py"` sin redirigir stderr, así que el traceback de Python repite el código fuente, incluida la línea `print("conectado")`, y la aserción `[[ "$output" != *conectado* ]]` (línea 561) falla por ese texto.
2. **`$K/tests/minimax-cuentas.bats`** (8 tests en rojo en la corrida de dd6dce0: los de las líneas 67, 75, 82, 91, 107, 122, 131 y 148). El plan v11 adaptó `minimax-construye.bats` al entorno mínimo, pero no esta suite. Su `setup()` (líneas 11-56) no mockea `bwrap` (usa el real, con `env -i`) ni aísla `HOME`/`TMPDIR`, y su mock de `claude-switch` (líneas 15-23) escribe en `$T`, una variable que no pasa la lista blanca de `entorno_minimo_env` (`entorno-minimo.sh:145`). `MINIMAX_KEY_FILE` sí pasa (está en la lista blanca, y `entorno-minimo.sh:422` monta la key en solo lectura). El mock de `curl` corre fuera del entorno (la sonda de saldo es previa al lanzamiento) y puede seguir usando `$T`.
3. **Precisión de diseño.** El plan v11 (línea 130) pedía rechazar cualquier `remote.*.url` «con `@` antes del host». Eso bloquearía todos los remotos ssh, y un usuario ssh no es un secreto. El constructor implementó (`entorno-minimo.sh:291-299`) rechazar `esquema://usuario@` salvo `ssh://` y `git+ssh://` sin `:`; la forma scp (`git@github.com:a/b`) no tiene esquema y pasa. El arquitecto acepta esa regla; falta fijarla con un test.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: corrección de tests y un test nuevo.

## Tarea 1: em22 captura solo stdout de la sonda

- `$K/tests/entorno-minimo.bats:558` pasa a: `sonda "python3 -c $(printf '%q' "$py") $nombre 2>/dev/null"`. Nada más cambia en em22 ni en el resto del archivo en esta tarea.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo-r2 1 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em22:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats'`

## Tarea 2: `minimax-cuentas.bats` corre con el entorno mínimo simulado

Solo cambia `setup()` de `$K/tests/minimax-cuentas.bats`; ningún `@test` ni sus aserciones.

- Antes de crear los mocks: `export HOME="$BATS_TEST_TMPDIR/home"`, `mkdir -p "$HOME"`, `git config -f "$HOME/.gitconfig" user.name t`, `git config -f "$HOME/.gitconfig" user.email t@t` y `export TMPDIR="$BATS_TEST_TMPDIR"`, igual que `minimax-construye.bats:16-20`.
- El mock de `claude-switch` empieza con `T="$(dirname "$PWD")"` (el entorno hace `--chdir` al repo `$T/repo`, así que el padre de `$PWD` es `$T`); el resto del mock queda igual.
- Se agrega el mock de `bwrap` copiado **literal** de `minimax-construye.bats:53-67` (anota argv en `bwrap.args`, hace `cd` al `--chdir`, quita el lanzador de Landlock y hace `exec`), con `chmod +x` y `export ENTORNO_MINIMO_BWRAP="$MOCKDIR/bwrap"`.
- El mock de `curl` no cambia.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo-r2 2 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`

## Tarea 3: test que fija la regla de remotos ssh

Test nuevo al final de `$K/tests/entorno-minimo.bats`:

- **em35: un usuario ssh no es credencial; una contraseña sí.** Con la misma preparación de repo de em33 (mismo `REPO`, `KEY`, `PLAN`, `STATE` del `setup`):
  - `git -C "$REPO" remote add origin ssh://git@github.com/a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 0 ]`; `[[ "$output" == *dentro-ok* ]]`.
  - `git -C "$REPO" remote set-url origin git@github.com:a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 0 ]`.
  - `git -C "$REPO" remote set-url origin ssh://u:secreto-ssh@github.com/a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 1 ]`; `[[ "$output" != *secreto-* ]]`; `[[ "$output" != *dentro-ok* ]]`.

Puede estar verde desde el primer intento (fija lo ya construido); no cuenta como rojo.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo-r2 3 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em3[35]:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats'`

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo-r2 final 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`
- `bash $S/verificar.sh minimax-entorno-minimo-r2 final '~/bin/carga-segura entorno-minimo-r2-final -- bats skills/minimax-con-arquitecto-claude/tests/'`

## Fuera de alcance

- Cualquier cambio en `scripts/` (el código de dd6dce0 no se toca).
- Cualquier otra suite y cualquier otro test de `entorno-minimo.bats` salvo la línea 558 y em35.

PLAN_LISTO
