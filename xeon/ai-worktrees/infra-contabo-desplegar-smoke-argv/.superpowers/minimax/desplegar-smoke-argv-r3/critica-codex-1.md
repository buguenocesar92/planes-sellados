# Crítica Codex 1 de desplegar-smoke-argv-r3 (2026-12-04 02:04, codex exec read-only; excepción Brain 4-dic: agy sin sesión)

1. `.superpowers/minimax/desplegar-smoke-argv-r3/plan.md:27` — `construir-b.py` requiere un plan sellado en `~/.local/state/minimax-arquitecto/.../desplegar-smoke-argv-r3/plan.md`, pero ese estado no existe actualmente; el script terminaría en `construir-b.py:61-64` antes del bloque 0. Corrección exacta: ejecutar previamente `bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-desplegar-smoke-argv desplegar-smoke-argv-r3 8b13d6d` y verificar que se creen `plan.md` y `base.txt`.

2. `.superpowers/minimax/desplegar-smoke-argv-r3/plan.md:299,511` — el verde de Tarea 2 incluye `tests/islas-tablero-rol.bats`, cuyo test “Caddy real” ejecuta `docker image inspect` y `docker run` contra el daemon local. No existe `## Docker permitido` y el propio plan prohíbe Docker incluso localmente en :425 y :435. Corrección exacta: excluir ese archivo de la corrida local o ejecutar solo el filtro `-f "tablero: smoke.cmd es argv"` para ese archivo; dejar el test Caddy para CI.

3. `.superpowers/minimax/desplegar-smoke-argv-r3/plan.md:248` — el test que el plan da por presente en HEAD no coincide con `tests/islas-tablero-rol.bats:304`: contiene `<<<"$CALIFY")])}` y genera JSON inválido, por lo que el caso de 21 argumentos no prueba el límite argv. Corrección exacta: cambiarlo a `<<<"$CALIFY")]}`.

VEREDICTO: OBJECIONES