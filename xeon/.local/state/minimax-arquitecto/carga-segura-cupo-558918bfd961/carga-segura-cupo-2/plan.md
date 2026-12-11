# Plan carga-segura-cupo-2: cerrar los huecos que dejó la revisión del carril carga-segura-cupo

Mismo worktree y rama que `carga-segura-cupo` (`feature/claude-carga-segura-cupo`), sobre su HEAD aprobado.
`carga-segura-cupo` quedó APROBADO en la ronda 1 (revisión de Claude Fable 5.2). Su revisión listó 5 observaciones
no bloqueantes. Una de ellas (la 4) deja abierto el mismo atajo que el carril quería cerrar. Este plan cierra las 4
que tienen arreglo barato.

## Diagnóstico

- `carga-segura/carga-segura:20,89,112,123,138` y `awk` en `psi`/`ram_gb`/`carga1`/`holgura_gb`: `getent`, `id`, `grep`,
  `head`, `tr`, `awk`, `env`, `realpath` y `date` se resuelven por PATH. El que llama controla el PATH. Un `grep`
  falso que imprima `0` deja `en_curso` en 0 trabajos, y un `getent` falso cambia el hogar, y con él el `.max`. Es
  el mismo atajo por entorno que se quería cerrar (observación 4).
- `carga-segura/carga-segura:89`: `tr -d '[:space:]'` pega los espacios internos. Un `.max` con `1 2` se lee como 12
  y se recorta a 8, cuando el contrato pide 3 (observación 1).
- `carga-segura/carga-segura:140`: si los dos `realpath` fallan, `"" == ""` concede la prioridad (observación 3).
- `carga-segura/instalar.sh:30`: si falta la línea `# <<< SOLO-TEST`, el `sed` borra hasta el final. La copia
  truncada pasa `bash -n` y se instala (observación 5).
- La observación 2 (un `-C` ajeno en un trabajo `seg-*` le quita la prioridad) falla hacia el lado estricto y deja
  rastro en el log: se deja como está.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son cuatro arreglos de causa de una o dos líneas cada uno.

## Tarea 1: PATH fijo, .max estricto y prioridad sin comparación vacía

Archivos: `carga-segura/carga-segura`; tests añadidos al final de `carga-segura/tests/carga-segura.bats`
(contenido exacto abajo).

Contratos:
1. La primera línea ejecutable después de `set -uo pipefail` es exactamente
   `PATH_LLAMADOR="$PATH"; export PATH=/usr/bin:/bin`, antes de `nombre="$1"` y de cualquier otro comando. Así el script y sus hijos usan los binarios del sistema. El comando del
   trabajo también corre con ese PATH: los trabajos usan `~/bin`, `~/.local/bin` y el `vendor/bin` del repo. Para no
   romperlos, el comando del trabajo (lo que va
   después de `nice -n 15`, y el `exec "$@"` de la llamada anidada) se lanza con `env PATH="$PATH_LLAMADOR"`. El
   PATH del que llama vale para su trabajo, nunca para las decisiones de la fila.
2. El `.max` se lee solo quitando espacios iniciales y finales (no los internos). El resultado tiene que cumplir
   `^[0-9]+$`; si no, se usa 3 y no se registra aviso de techo.
3. `en_seguridad_graneros` devuelve falso si cualquiera de los dos `realpath` sale vacío.

Tests (añadir tal cual al final de `carga-segura.bats`):

```bash
@test "PATH: un grep falso en PATH no deja la cuenta de trabajos en 0" {
  mkdir -p "$R/pathfalso"
  printf '#!/bin/sh\necho 0\n' > "$R/pathfalso/grep"; chmod +x "$R/pathfalso/grep"
  ram_gb 20; en_curso 4
  PATH="$R/pathfalso:$PATH" correr t-grep true
  [ "$status" -eq 75 ]
  /usr/bin/grep -q 't-grep espera:' "$LOG"
}

@test "PATH: el comando del trabajo conserva el PATH del que llama" {
  mkdir -p "$R/mibin"
  printf '#!/bin/sh\necho herramienta-propia\n' > "$R/mibin/mi-herramienta"; chmod +x "$R/mibin/mi-herramienta"
  PATH="$R/mibin:$PATH" correr t-mipath mi-herramienta
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == *herramienta-propia* ]]
}

@test "PATH: se fija antes de cualquier comando del script" {
  run awk '/^set -uo pipefail$/{s=1; next} s && /^[^#[:space:]]/{print; exit}' "$SCRIPT"
  [ "$output" = 'PATH_LLAMADOR="$PATH"; export PATH=/usr/bin:/bin' ] || { echo "primera línea ejecutable: $output"; return 1; }
}

@test ".max con espacios internos no se pega: se usa 3" {
  echo "1 2" > "$R/home/.config/carga-segura.max"
  ram_gb 20; en_curso 3
  correr t-espacios true
  [ "$status" -eq 75 ]
  run ! grep -q 'recortado al techo' "$LOG"
}

@test ".max con espacios alrededor se acepta" {
  printf '  2 \n' > "$R/home/.config/carga-segura.max"
  ram_gb 20; en_curso 1
  correr t-borde true
  [ "$status" -eq 0 ] || { echo "$output"; cat "$LOG"; return 1; }
}
```

Nota de contrato para el test 2 (`mi-herramienta`): hoy pasa porque el script no fija el PATH. Con el contrato 1
tiene que **seguir** pasando: es el test que impide que el arreglo rompa los trabajos reales.

Verificación:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh carga-segura-cupo-2 1 --rojo "bats --filter 'grep falso|antes de cualquier|espacios internos' carga-segura/tests/carga-segura.bats"
bash $S/verificar.sh carga-segura-cupo-2 1 'bats carga-segura/tests/carga-segura.bats'      # 1..28, sin not ok
bash $S/verificar.sh carga-segura-cupo-2 1 'shellcheck -x carga-segura/carga-segura'
```

## Tarea 2: el instalador exige los dos marcadores, en orden

Archivos: `carga-segura/instalar.sh`; tests añadidos al final de `carga-segura/tests/instalar.bats`.

Contrato: antes de generar la copia, `instalar.sh` comprueba en el script de origen tres cosas: hay exactamente una
línea `^# >>> SOLO-TEST$`, hay exactamente una `^# <<< SOLO-TEST$`, y la de apertura va antes que la de cierre. Si
algo no se cumple, sale con 1, con el mensaje `error: marcadores SOLO-TEST incompletos`, y no toca el destino ni
deja respaldo. Para poder probarlo, el origen se puede cambiar con `INSTALAR_ORIGEN` (por defecto, el
`carga-segura` junto al instalador). El instalador no es una frontera de seguridad: lo que instala sigue pasando por
la validación de `CARGA_TEST_` y por `bash -n`.

Tests (añadir tal cual al final de `instalar.bats`):

```bash
@test "sin el marcador de cierre no instala ni respalda" {
  o="$BATS_TEST_TMPDIR/origen"
  printf '#!/usr/bin/env bash\n# >>> SOLO-TEST\necho prueba\necho real\n' > "$o"
  antes=$(stat -c %i "$INSTALAR_DESTINO")
  INSTALAR_ORIGEN="$o" run "$INSTALAR"
  [ "$status" -eq 1 ]
  [[ "$output" == *"marcadores SOLO-TEST incompletos"* ]]
  [ "$(stat -c %i "$INSTALAR_DESTINO")" = "$antes" ]
  [ -z "$(ls -A "$INSTALAR_RESPALDO_DIR")" ]
}

@test "marcadores invertidos no instalan" {
  o="$BATS_TEST_TMPDIR/origen"
  printf '#!/usr/bin/env bash\n# <<< SOLO-TEST\necho real\n# >>> SOLO-TEST\n' > "$o"
  INSTALAR_ORIGEN="$o" run "$INSTALAR"
  [ "$status" -eq 1 ]
  [[ "$output" == *"marcadores SOLO-TEST incompletos"* ]]
}
```

Verificación:

```bash
bash $S/verificar.sh carga-segura-cupo-2 2 --rojo "bats --filter 'marcador' carga-segura/tests/instalar.bats"
bash $S/verificar.sh carga-segura-cupo-2 2 'bats carga-segura/tests/instalar.bats'          # 1..7
bash $S/verificar.sh carga-segura-cupo-2 2 'shellcheck -x carga-segura/instalar.sh'
bash $S/verificar.sh carga-segura-cupo-2 final 'bats carga-segura/tests/'                   # 1..35
bash $S/verificar.sh carga-segura-cupo-2 final 'red-team-fuzzer .'
bash $S/verificar.sh carga-segura-cupo-2 final 'universal-pattern-detector --with-semgrep .'
```

Criterios de aceptación (las dos tareas): los 35 tests pasan; ningún test de `carga-segura-cupo` cambió; shellcheck
limpio.

## Fuera de alcance

- La observación 2 (un `-C` ajeno quita la prioridad): falla hacia el lado estricto y queda en el log.
- Instalar en `~/bin`: lo hace el arquitecto después del APROBADO. Siguen vigentes las demás exclusiones del plan
  `carga-segura-cupo`.
- Defensa contra el mismo usuario que edita el script.

PLAN_LISTO
