Zona sensible: aislamiento del constructor (`entorno-minimo.sh`, `minimax-construye.sh`). Construye sonnet vía claude-api (César, 6-dic). Revisa Opus.

# minimax-entorno-minimo-r2: corrección de dos tests del plan sellado y una precisión de diseño

`K=skills/minimax-con-arquitecto-claude`, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Datos de cliente: no

## Diagnóstico

El slug `minimax-entorno-minimo` (plan v11, base 743259e) quedó construido en dd6dce0 con una sola verificación en rojo, `bats tests/entorno-minimo.bats tests/minimax-construye.bats tests/minimax-cuentas.bats` (exit 1). Las dos causas son errores del plan, no del código:

1. **em22** (`$K/tests/entorno-minimo.bats:546-562`). El bloqueo del socket abstracto funciona: dentro del entorno, `connect` falla con `PermissionError: Operation not permitted`. Pero la sonda de la línea 558 corre `python3 -c "$py"` sin redirigir stderr, así que el traceback de Python repite el código fuente, incluida la línea `print("conectado")`, y la aserción `[[ "$output" != *conectado* ]]` (línea 561) falla por ese texto.
2. **`$K/tests/minimax-cuentas.bats`** (9 tests en rojo en la corrida de dd6dce0, `verificacion.txt:478-507`: los de las líneas 59, 67, 75, 82, 91, 107, 122, 131 y 148; todos fallan en `[ "$status" -eq … ]`, es decir, por el código de salida con el `bwrap` real). El plan v11 adaptó `minimax-construye.bats` al entorno mínimo, pero no esta suite. Su `setup()` (líneas 11-56) no mockea `bwrap` (usa el real, con `env -i`) ni aísla `HOME`/`TMPDIR`, y su mock de `claude-switch` (líneas 15-23) escribe en `$T`, una variable que no pasa la lista blanca de `entorno_minimo_env` (`entorno-minimo.sh:145`). `MINIMAX_KEY_FILE` sí pasa (está en la lista blanca, y `entorno-minimo.sh:422` monta la key en solo lectura). El mock de `curl` corre fuera del entorno (la sonda de saldo es previa al lanzamiento) y puede seguir usando `$T`. Además, el test de la línea 91 pasa el código de salida con `MOCK_EXIT=5` (línea 93) y el mock lo lee en la línea 22; `MOCK_EXIT` tampoco pasa la lista blanca (`entorno-minimo.sh:144-148`), así que ese test necesita el mecanismo de archivo de `minimax-construye.bats:33-35`.
3. **Precisión de diseño.** El plan v11 (línea 130) pedía rechazar cualquier `remote.*.url` «con `@` antes del host». Eso bloquearía todos los remotos ssh, y un usuario ssh no es un secreto. El constructor implementó (`entorno-minimo.sh:291-299`) rechazar `esquema://usuario@` salvo `ssh://` y `git+ssh://` sin `:`; la forma scp (`git@github.com:a/b`) no tiene esquema y pasa. El arquitecto acepta esa regla para `remote.*.url`; falta fijarla con un test. **Quedan vectores abiertos que este slug no cierra** (el secreto quedaría legible dentro del entorno porque `$c/config` se monta en solo lectura, `entorno-minimo.sh:392`): `remote.*.pushurl`, `url.<con-credencial>.insteadOf`/`pushInsteadOf` (el token va en la clave), `include.path`/`includeIf.*.path`, `config.worktree` (de `$c` y de `$g`) y un token usado como usuario ssh. Van en el slug de seguimiento `entorno-minimo-git-credenciales` (ver «Fuera de alcance»); hasta que se instale, la regla de operación sigue siendo que el constructor no recibe repos con credenciales en la config de git.

**Suite completa sobre dd6dce0** (6-dic, `carga-segura`, `env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/`): `1..527`, solo 10 `not ok`: em22 y los 9 de `minimax-cuentas.bats` listados arriba. Ninguna otra suite falla.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: corrección de tests y un test nuevo.

## Tarea 1: em22 captura solo stdout de la sonda

- `$K/tests/entorno-minimo.bats:558-561` pasan, literalmente, a:

  ```
  sonda "python3 -c $(printf '%q' "$py") $nombre 2>&1 | tail -n 1; exit \${PIPESTATUS[0]}"
  echo "$output"
  [ "$status" -eq 1 ]
  [[ "$output" == *PermissionError* ]]
  [[ "$output" != *conectado* ]]
  ```

  La última línea del traceback es `PermissionError: [Errno 1] Operation not permitted`: el test exige el EPERM de Landlock y no cualquier fallo (127, `ECONNREFUSED`, error del lanzador). Nada más cambia en em22 ni en el resto del archivo en esta tarea.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo-r2 1 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em22:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats'`

## Tarea 2: `minimax-cuentas.bats` corre con el entorno mínimo simulado

Solo cambia `setup()` de `$K/tests/minimax-cuentas.bats` y, como única excepción, el `@test` de la línea 91 («un fallo que no es de saldo se propaga sin rotar»).

- Inmediatamente después de `aislar_entorno` (línea 12) y antes de la línea 13: `export HOME="$BATS_TEST_TMPDIR/home"`, `mkdir -p "$HOME"`, `git config -f "$HOME/.gitconfig" user.name t`, `git config -f "$HOME/.gitconfig" user.email t@t` y `export TMPDIR="$BATS_TEST_TMPDIR"`, igual que `minimax-construye.bats:16-20`. La línea 13 (`export MOCKDIR=… T="$BATS_TEST_TMPDIR"`) se conserva: el mock de `curl` y los `@test` siguen usando `$T` fuera del entorno.
- El mock de `claude-switch` empieza con `T="$(dirname "$PWD")"` (el entorno hace `--chdir` al repo `$T/repo`, así que el padre de `$PWD` es `$T`), y su última línea `exit "${MOCK_EXIT:-0}"` pasa a `c=0; [[ -f "$T/mock.exit" ]] && c="$(cat "$T/mock.exit")"; exit "$c"`; el resto del mock queda igual.
- En el `@test` de la línea 91, la línea 93 `MOCK_EXIT=5 run bash "$SCRIPT" demo` pasa a `echo 5 > "$T/mock.exit"; run bash "$SCRIPT" demo`; sus aserciones no cambian.
- Se agrega el mock de `bwrap` copiado **literal** de `minimax-construye.bats:53-68`, con el `EOF` de cierre incluido (anota argv en `bwrap.args`, hace `cd` al `--chdir`, quita el lanzador de Landlock y hace `exec`), insertado justo antes de la línea 44 (`chmod +x …`). La línea 44 pasa a `chmod +x "$MOCKDIR/claude-switch" "$MOCKDIR/curl" "$MOCKDIR/bwrap"`, y `export ENTORNO_MINIMO_BWRAP="$MOCKDIR/bwrap"` va inmediatamente después de la línea 45 (después de `aislar_entorno`, que hace `unset ENTORNO_MINIMO_BWRAP` en `aislar.bash:23`).
- El mock de `curl` no cambia.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo-r2 2 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`: la salida muestra `1..13` y 13 `ok`, sin `not ok`.

## Tarea 3: test que fija la regla de remotos ssh

Test nuevo al final de `$K/tests/entorno-minimo.bats`:

- **em35: un usuario ssh no es credencial; una contraseña sí.** Con la misma preparación de repo de em33 (mismo `REPO`, `KEY`, `PLAN`, `STATE` del `setup`):
  - `git -C "$REPO" remote add origin ssh://git@github.com/a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 0 ]`; `[[ "$output" == *dentro-ok* ]]`.
  - `git -C "$REPO" remote set-url origin git@github.com:a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 0 ]`.
  - `git -C "$REPO" remote set-url origin git+ssh://git@github.com/a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 0 ]`.
  - `git -C "$REPO" remote set-url origin ssh://u:secreto-ssh@github.com/a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 1 ]`; `[[ "$output" == *"credenciales en la config de git"* ]]`; `[[ "$output" != *secreto-* ]]`; `[[ "$output" != *dentro-ok* ]]`.
  - `git -C "$REPO" remote set-url origin https://x@github.com/a/b`; `sonda 'echo dentro-ok'`; `[ "$status" -eq 1 ]`; `[[ "$output" == *"credenciales en la config de git"* ]]`; `[[ "$output" != *dentro-ok* ]]`.

Puede estar verde desde el primer intento (fija lo ya construido); no cuenta como rojo. Para comprobar que detecta un retroceso, el coordinador (no el constructor), en una copia temporal fuera del worktree que no se commitea, quita `|| [[ "$info" == *:* ]]` de `entorno-minimo.sh:295` y muestra que `bats --filter "^em35:"` falla; después registra la corrida normal en verde.

**Verificación:**

- `bash $S/verificar.sh minimax-entorno-minimo-r2 3 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats --filter "^em3[35]:" skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats'`

## Verificación final

- `bash $S/verificar.sh minimax-entorno-minimo-r2 final 'env -u ENTORNO_MINIMO_PERMITIR_SKIP bats skills/minimax-con-arquitecto-claude/tests/entorno-minimo.bats skills/minimax-con-arquitecto-claude/tests/minimax-construye.bats skills/minimax-con-arquitecto-claude/tests/minimax-cuentas.bats'`
- `bash $S/verificar.sh minimax-entorno-minimo-r2 final '~/bin/carga-segura entorno-minimo-r2-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh minimax-entorno-minimo-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh minimax-entorno-minimo-r2 final 'universal-pattern-detector --with-semgrep .'`

Todas las verificaciones (por tarea y finales) las registra el coordinador con `verificar.sh`, fuera del entorno del constructor y antes de `revisar`; el constructor no corre `verificar.sh` ni `carga-segura`, solo los `bats` hasta verde.

## Fuera de alcance

- Cualquier cambio en `scripts/` (el código de dd6dce0 no se toca).
- Los vectores de credenciales de git que no cubre `_entorno_minimo_credenciales_git` (`pushurl`, `insteadOf`, `include*`, `config.worktree`, token como usuario ssh): slug de seguimiento `entorno-minimo-git-credenciales`.
- Si otra suite de `tests/` falla en la verificación final, el constructor se detiene, lo anota en `bloqueo.md` (suite y test) y no la toca.
- Cualquier otra suite, cualquier otro test de `entorno-minimo.bats` salvo las líneas 558-561 y em35, y cualquier `@test` de `minimax-cuentas.bats` salvo el de la línea 91.

PLAN_LISTO
