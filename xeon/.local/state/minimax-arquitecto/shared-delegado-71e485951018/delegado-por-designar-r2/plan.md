# delegado-por-designar-r2: corrige dos comandos de verificación del plan sellado delegado-por-designar

## Diagnóstico
El constructor de `delegado-por-designar` hizo las 3 tareas (commits `26177b0`, `fd7ab1a`, `4826efe`). Dos comandos de verificación del plan sellado tenían errores. El código está bien; los comandos no:

1. **Tarea 2, «regla única»** (`plan.md:429` de delegado-por-designar): `! command grep -nE "(blank|trim)\(.*delegado" src/Privacidad/Console src/Privacidad/ExportacionDeDatos.php`. Sin `-r`, grep sale 2 («es un directorio») y el `!` lo convierte en 0: el chequeo pasa sin revisar `Console/`, un falso verde.
2. **Tarea 3** (`plan.md:501`): `! command grep -q "Sin publicar" CHANGELOG.md` falla porque `CHANGELOG.md:378` menciona «Sin publicar» en texto histórico de la 1.22.x. Lo que se quería comprobar es que no exista una **sección** `## [Sin publicar]`.

Además, el commit `4826efe` se hizo con la verificación de la Tarea 3 en rojo, por ese falso rojo. Su contenido es el del plan y no se rehace: esta r2 vuelve a verificar sobre ese mismo commit.

## Tarea 1: re-verificar las tareas 2 y 3 con los comandos corregidos
No se cambia código ni documentación. Si algún comando sale distinto de 0, PARA y escribe `bloqueo.md`: no corrijas el código.

```bash
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
```

Comandos, en este orden, desde la raíz del worktree:
- Mismo commit y árbol limpio (si sale distinto de 0, escribe `bloqueo.md` y PARA):
  `bash $S/verificar.sh delegado-por-designar-r2 1 'test "$(git rev-parse HEAD)" = "$(git rev-parse 4826efe)" && test -z "$(git status --porcelain -- src tests CHANGELOG.md docs)"'`
- Regla única (grep sale 1 = sin coincidencias; 2 = error, que también debe fallar):
  `bash $S/verificar.sh delegado-por-designar-r2 1 'test "$(command grep -rniP "\x27por designar\x27" src | wc -l)" = 1; a=$?; command grep -rnE "(blank|trim)\(.*delegado" src/Privacidad/Console src/Privacidad/ExportacionDeDatos.php; b=$?; test $a -eq 0 -a $b -eq 1'`
- Tarea 3 corregida:
  `bash $S/verificar.sh delegado-por-designar-r2 1 'command grep -q "^## \[1.28.0\] - 2026-12-06$" CHANGELOG.md && test "$(command grep -n "^## \[" CHANGELOG.md | head -1)" = "10:## [1.28.0] - 2026-12-06" && command grep -q "PRIVACIDAD_DELEGADO=. vacía es lo correcto" docs/privacidad/modulo.md && ! command grep -qE "^## \[Sin publicar\]" CHANGELOG.md && test "$(git diff --numstat a27c91c 4826efe -- CHANGELOG.md | cut -f2)" = 0'`
- Tests de la Tarea 2 (regresión):
  `bash $S/verificar.sh delegado-por-designar-r2 1 'XDEBUG_MODE=off vendor/bin/pest tests/Privacidad/DelegadoPorDesignarTest.php tests/Privacidad/DiagnosticoAdopcionTest.php tests/Privacidad/ExportarRatTest.php tests/Privacidad/ResolucionSolicitudTest.php tests/Privacidad/DelegadoDeProteccionTest.php'`

Esperado: los tres salen con 0. Esta tarea no lleva commit (no cambia archivos).

## Verificación final
```bash
bash $S/verificar.sh delegado-por-designar-r2 final 'XDEBUG_MODE=off vendor/bin/pest'
bash $S/verificar.sh delegado-por-designar-r2 final 'XDEBUG_MODE=off ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
bash $S/verificar.sh delegado-por-designar-r2 final './vendor/bin/pint --test'
bash $S/verificar.sh delegado-por-designar-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh delegado-por-designar-r2 final 'universal-pattern-detector --with-semgrep .'
```
La suite completa de Pest corre aquí (SQLite en memoria, sin Docker) porque el push lo hace César y no hay commit publicado sobre el que correr `ci-github.sh`. Es pesada: va con `~/bin/carga-segura shared-delegado-pest -- bash $S/verificar.sh ...`.

## Base de revisión
La r2 no genera commits, así que su diff desde el sellado queda vacío. Lo que se revisa es el código de `26177b0`, `fd7ab1a` y `4826efe`: el arquitecto corre `revisar delegado-por-designar` (el slug ORIGINAL, sellado sobre la base `a27c91c`) una vez que esta r2 anexe su evidencia. Con la r2 sola no hay aprobación.

## Patrones de diseño (Refactoring Guru)
**No.** No hay diseño nuevo: solo se vuelven a correr comprobaciones.

## Fuera de alcance
- Cambiar código, tests, CHANGELOG o docs.
- Rehacer o reescribir los commits `26177b0`, `fd7ab1a` y `4826efe`.
- Push, PR, tag y Docker.
- `composer test:mariadb` (obligatorio antes de taguear 1.28.0 según CLAUDE.md; requiere MariaDB desechable, lo corre César con `COMPOSER_PROCESS_TIMEOUT=0`).

## Objeciones descartadas
Ninguna. En la ronda 1 se aplicaron las 5. Para la 1, la base de revisión queda en el slug original y no en una base explícita de la r2.

PLAN_LISTO
