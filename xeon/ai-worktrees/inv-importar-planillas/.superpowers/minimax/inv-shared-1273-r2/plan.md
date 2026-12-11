# inv-shared-1273-r2: la herramienta del scaffold declara ^1.27.3

## Diagnóstico
CI del PR #31 (head `89a8336`, run 47368991226, «Pint + Pest»): 1 failed, 2880 passed.
`tests/Feature/VersionDelPaqueteCompartidoTest.php` («--shared=muni pide la misma versión mínima que composer.json ya
exige») exige que `tools/usar-paquete-compartido.php` contenga `'version' => '<la restricción de composer.json>',`.
r1 subió `composer.json:27` a `^1.27.3`, pero `tools/usar-paquete-compartido.php:197` sigue en `'version' => '^1.27',`.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: una cadena de versión.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/inv-shared-1273`, rama `bugfix/claude-shared-1273-20261204`.
- Solo se modifica la línea 197 de `tools/usar-paquete-compartido.php` (la entrada de `muni-graneros/laravel-muni-shared`;
  la de la línea 213, `^1.0`, es de otro paquete y no se toca). Prohibido tocar tests, composer, Docker, `CARGA_MAX*`,
  push, `ci-github.sh`, `verificacion.txt` y el plan. No leer `.env`.
- Commit: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- tools/usar-paquete-compartido.php`, sin atribución a una IA.

## Tarea 1: versión de shared en la herramienta
`tools/usar-paquete-compartido.php:197`: `'version' => '^1.27',` → `'version' => '^1.27.3',`.

Verificación, primero `--rojo` (antes del cambio) y después verde, mismo comando:
`bash $S/verificar.sh inv-shared-1273-r2 1 [--rojo] './vendor/bin/pest tests/Feature/VersionDelPaqueteCompartidoTest.php --fail-on-skipped --fail-on-incomplete'`

## Verificación final
El arquitecto: escáneres con salida 0, push y `ci-github.sh` sobre la cabeza publicada.

## Fuera de alcance
Todo lo demás de r1.

## Crítica
ARQ_CRITICA_PLAN=0: una cadena, con el fallo literal del CI; DeepSeek vetado en muni.

PLAN_LISTO
