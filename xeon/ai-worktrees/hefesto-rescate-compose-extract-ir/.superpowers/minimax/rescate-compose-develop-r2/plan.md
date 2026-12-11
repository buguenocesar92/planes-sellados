# Plan `rescate-compose-develop-r2`: compose extract-ir al día con develop y sin los planes versionados

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-rescate-compose-extract-ir`, rama `feature/rescate-compose-extract-ir`. HEAD dfa52556 es el
carril `rescate-compose-extract-ir`, aprobado por Codex y confirmado por Opus, y todavía no está empujado. Zona sensible
(infra). Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

Constructor: un script determinista, sin modelo. Revisa Codex y confirma Claude, que es otra casa.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Este plan repite la forma de `import-141-develop2`
(hefesto-import-r2). Codex criticó ese plan y sus objeciones ya están incorporadas aquí:
- la cifra de archivos de `.superpowers`;
- comprobar contenido y no solo nombres;
- `ModulosPortablesTest` va en el CI;
- el alcance de los escáneres.

También el orden: primero el merge y después sacar `.superpowers`, comprobado en simulación.

Crítica de Codex de este plan, en `critica-codex.txt` (veredicto literal: `CRITICA: OBJECIONES`). Respuesta:
- «develop» se refiere a `origin/develop` (8eb0f18b); la rama local `develop` está desactualizada y no se usa.
- Se agregó Pest de `tests/Generador/Modulos/Requerimientos/`, que develop cambió. En el slug anterior cayó en sqlite
  (`REGEXP_REPLACE`: esos tests necesitan MariaDB o PostgreSQL) y se quita. Corren en el CI («Pint + Pest»), y el
  cuarto verde prueba que esos archivos son los de develop.
- Se agrega `composer audit` después del `composer install`.
- `ModulosPortablesTest` no existe en esta rama: es de #141. Este plan no lo cita como verde.
- Pint: los archivos PHP que trae el merge vienen de develop tal cual (el cuarto verde exige el mismo contenido) y
  pasaron su propio CI. No hay PHP nuevo propio que formatear.
- Escáneres: se acepta su alcance (solo descartan hallazgos ALTO).
Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Por qué hay r2

Este plan reemplaza a `rescate-compose-develop`. La construcción de ese slug quedó hecha: el merge ca88bb7a y el commit
9df97d1b que saca `.superpowers`. Su compuerta rechazó un verde imposible de cumplir en sqlite: ver
`rescate-compose-develop/decisiones.md`. r2 se sella sobre la base dfa52556, como r5 de #141, y solo vuelve a
verificar: el rojo en dfa52556 desacoplado y los verdes en la rama (9df97d1b), con los mismos comandos literales.
No se reconstruye nada. Los pasos 2 a 4 ya están hechos y el script los comprueba con los verdes.

## Diagnóstico

- La rama sale de c4830398, y `origin/develop` está en `8eb0f18b555e3d6991f0ef1bd69b6cd043722318` (PR #213). Lo nuevo de develop:
  - laravel/framework ^13.45 (af14ec7a);
  - la prueba de humo del anonimizador sale de `.superpowers` (9a0f64ce);
  - develop saca del índice los planes versionados (629a07f6);
  - tests de `tests/Generador/Modulos/Requerimientos/` (PR #213).
- `git merge-tree --write-tree HEAD 8eb0f18b` sale limpio. La rama no toca `composer.*` desde c4830398.
- La rama lleva `.superpowers/minimax/rescate-compose-extract-ir/{plan.md,critica-codex.txt}`, versionados en
  321a561e y 0d95156d. Por la regla de 629a07f6 se sacan del índice y quedan en disco. En el índice también están los 3
  que develop ya quitó, y el merge los quita igual.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un merge limpio más quitar archivos del índice.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. `composer install` es la única excepción.
- Prohibido leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.githooks/` ni la skill.
- Si el merge da conflicto: `git merge --abort`, bloqueo.md y PARA.

## Hooks omitidos

Ninguno.

## Tarea 1 — Sin planes versionados y al día con develop

**Pasos**
1. Rojo: `bash "$S/verificar.sh" rescate-compose-develop-r2 1 --rojo 'git merge-base --is-ancestor 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD'`
   → exit 1.
2. `git -c core.fsmonitor=false merge --no-ff --no-edit 8eb0f18b555e3d6991f0ef1bd69b6cd043722318`.
3. `git rm -r --cached -q .superpowers` y después
   `git -c core.fsmonitor=false commit -m "chore: saca de la rama los planes del arquitecto versionados, como develop en 629a07f6"`.
4. `~/bin/carga-segura rescate-dev-composer -- composer install --no-interaction --no-progress`.
5. Verdes, cada uno con `1` y después con `final`, en este orden:
   - `git merge-base --is-ancestor 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD && test "$(git rev-parse HEAD^1^2)" = 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 && test "$(git rev-parse HEAD^1^1)" = dfa525561d41f4c6a2ba41883a387660e7debc11 && test -z "$(git rev-parse -q --verify HEAD^2)"`
   - `test -z "$(git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD -- .superpowers)" && test -z "$(git ls-tree -r --name-only HEAD -- .superpowers)"`
   - `test "$(git rev-parse HEAD:composer.lock)" = "$(git rev-parse 8eb0f18b555e3d6991f0ef1bd69b6cd043722318:composer.lock)" && test "$(git rev-parse HEAD:composer.json)" = "$(git rev-parse 8eb0f18b555e3d6991f0ef1bd69b6cd043722318:composer.json)"`
   - `test -z "$(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 -- . ':!.superpowers' | xargs -r git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD --)" && test -z "$(git diff --name-only dfa525561d41f4c6a2ba41883a387660e7debc11 HEAD -- . ':!.superpowers' | grep -vxF -f <(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 -- . ':!.superpowers'))"`
   - `~/bin/carga-segura rescate-dev-pest -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ComposeExtractIrValidadorTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/Nucleo/EsquemaTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Generador/LosTestsQueEjecutanHerramientasTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`
   - `~/bin/carga-segura rescate-dev-audit -- composer audit --no-interaction`
   - `~/bin/carga-segura rescate-dev-stan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

**Criterios de aceptación**
- Encima de dfa52556 quedan dos commits: el merge (`HEAD^1`, con segundo padre 8eb0f18b) y, encima, el que saca
  `.superpowers` del índice.
- Fuera de `.superpowers`, el merge solo trae lo que develop cambió desde c4830398, con el mismo contenido.
- `verificacion.txt`: el rojo con `exit=1` y los 9 verdes con `1` y con `final`, todos con `exit=0`.

## Fuera de alcance

- Cualquier cambio de código del carril. La firma de `bloque()` con `?string $secretos` queda para cuando infra la use
  (observación de Opus).

PLAN_LISTO
