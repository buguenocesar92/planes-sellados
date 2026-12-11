Zona sensible: arnés de revisión (proveedores.sh). Construye sonnet y revisa Opus, por excepción: Codex no tiene cuota hasta las 10:48 y el bug cuelga las revisiones hoy (decisión de Brain).

# codex-stdin: `codex exec` cierra stdin

`K=skills/minimax-con-arquitecto-claude`, `S=$PWD/$K/scripts`.

## Datos de cliente: no

## Diagnóstico

`$K/scripts/proveedores.sh:326-330`: las dos llamadas a `codex exec` de `codex_lectura` (con `CODEX_ARQUITECTO_MODEL` y sin él) no redirigen stdin.

- Cuando Codex no tiene cuota, queda en «Reading additional input from stdin...» y no sale nunca.
- El 4-dic colgó 6 revisiones durante 2 a 3 h. Lo reportó dev-3a y Brain lo confirmó en el código.
- Es el mismo caso de la memoria `codex-exec-stdin-cuelga` (22-nov), que se resolvió en los lanzadores pero no aquí.

## Patrones de diseño (Refactoring Guru)

No aplica. Es una redirección.

## Tarea 1: `< /dev/null` en las dos llamadas a `codex exec`

En `$K/scripts/proveedores.sh:326-330`, agregar `</dev/null` al final de **ambas** llamadas a `codex exec`, antes de `|| rc=$?`. Nada más cambia.

### Test de aceptación: `$K/tests/codex-stdin.bats` (nuevo)

Sigue el patrón de `$K/tests/codex-aislado.bats:26-75` (`load aislar`, `aislar_entorno`, `skip` si no hay bwrap, `HOME` bajo `~/.cache`, `REPO` y `STATE` de prueba, `XDG_STATE_HOME` en el tmp). La diferencia es el `codex` falso: **lee stdin** con `cat >/dev/null` antes de escribir la respuesta en el archivo de `-o` y salir 0.

1. **Sin modelo:**
   - El stdin del proceso es un FIFO abierto en lectura y escritura que nadie cierra. Así, sin el arreglo, el `cat` del codex falso espera para siempre:
     ```
     mkfifo "$BATS_TEST_TMPDIR/f"
     exec 7<>"$BATS_TEST_TMPDIR/f"
     run timeout 20 bash -c 'source "$1/comun.sh"; source "$1/proveedores.sh"; codex_lectura sistema prompt' _ "$SCRIPTS" <&7
     ```
   - Se cargan los scripts como lo hace `codex-aislado.bats`, si ese archivo los carga de otra forma.
   - Exige `[ "$status" -ne 124 ]` (no se colgó) y `[ "$status" -eq 0 ]`.
   - Cierra el fd 7 al final.
2. **Con modelo:** lo mismo con `CODEX_ARQUITECTO_MODEL=m` exportado.

Si el bwrap externo de `codex_lectura` necesita más preparación, se copia la de `codex-aislado.bats` tal cual.

Verificación:

- `bash $S/verificar.sh codex-stdin 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/codex-stdin.bats'`
- `bash $S/verificar.sh codex-stdin 1 'bats skills/minimax-con-arquitecto-claude/tests/codex-stdin.bats skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats'`
- `bash $S/verificar.sh codex-stdin 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/proveedores.sh'`

## Verificación final

- `bash $S/verificar.sh codex-stdin final '~/bin/carga-segura codex-stdin-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh codex-stdin final 'red-team-fuzzer .'`
- `bash $S/verificar.sh codex-stdin final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Sacar el prompt del argv de `codex exec`. Va en el carril del router.
- Cualquier otro archivo fuera de `proveedores.sh` y `tests/codex-stdin.bats`.
- Push, instalación, Docker y `CARGA_MAX_TRABAJOS`.

Sellado sin crítica (`ARQ_CRITICA_PLAN=0`): el cambio es una redirección de dos líneas con un test que la prueba, y la urgencia la fija Brain. Opus revisa el resultado.

PLAN_LISTO
