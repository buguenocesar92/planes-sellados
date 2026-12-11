# inv-ci-rapido-r5: age y jq antes del primer Pest del job de tests

## Diagnóstico
El CI del PR #18 tras r4 (head `e372cda`, run 47358539695, job «Pint + Pest») cae en un solo test:
`tests/Unit/LimpiezaGhcrTest.php:534` «instala age y jq en el job de Pest antes de ejecutar Pest» —
`Failed asserting that 14 is less than 11.` (1 failed, 2867 passed).
El test toma el PRIMER paso del job `tests` cuyo `run` contiene `vendor/bin/pest`. En la rama, ese paso es el 11,
«Arquitectura» (lo agregó el CI rápido), y el paso «Instalar age y jq…» que trajo develop quedó en el 14, después de
«Auditoría de dependencias» y «Migraciones». El merge de r4 puso el paso de develop justo antes de «Seleccionar tests
impactados», como pedía el plan, pero ese plan no sabía que «Arquitectura» ya corre Pest antes.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: mover un paso de YAML.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/inv-ci-rapido`, rama `feature/ci-rapido-develop`.
- Solo se modifica `.github/workflows/ci.yml`. Prohibido tocar tests, Docker, `CARGA_MAX*`, composer, npm, push,
  `claude-arquitecto.sh`, `verificacion.txt` y el plan. No leer `.env`.
- Commit: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- .github/workflows/ci.yml`, sin
  atribución a una IA.

## Tarea 1: mover el paso
Mueve el paso «Instalar age y jq (los usan DespliegueVuelveAtrasTest y LimpiezaGhcrTest)» del job `tests`, sin cambiar
su contenido ni su comentario, para que quede inmediatamente ANTES de «Arquitectura» (después de «Análisis estático»).
El orden relativo de todos los demás pasos no cambia.

Verificación: primero `--rojo` (antes de mover, el test cae) y después verde, el mismo comando:
`bash $S/verificar.sh inv-ci-rapido-r5 1 --rojo './vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php tests/Unit/FiltrosPorRutaDelCiTest.php --fail-on-incomplete'`
y luego `bash $S/verificar.sh inv-ci-rapido-r5 1 './vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php tests/Unit/FiltrosPorRutaDelCiTest.php --fail-on-incomplete'`.

## Verificación final
`bash $S/verificar.sh inv-ci-rapido-r5 final 'git diff --stat e372cda..HEAD -- . ":(exclude).github/workflows/ci.yml" ":(exclude).superpowers"'`
debe salir vacío. El arquitecto empuja y espera el CI del PR #18.

## Fuera de alcance
Todo lo demás de r2–r4.

## Crítica
ARQ_CRITICA_PLAN=0: movimiento de un paso con el fallo literal del CI como evidencia; gemini/agy suspendidos.

PLAN_LISTO
