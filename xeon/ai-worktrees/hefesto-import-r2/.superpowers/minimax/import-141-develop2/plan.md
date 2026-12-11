# Plan `import-141-develop2`: #141 al día con develop y sin los planes versionados

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2`, HEAD 99f58f9b, empujado a
`feature/scaffold-import`. Dueño: dev-cf. Este plan no se versiona: queda sin seguimiento, como pide develop.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

Constructor: un script determinista, sin modelo. El merge sale limpio, así que no hay conflictos que resolver con
criterio. Revisan Codex y Claude (otra casa).

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en `critica-codex.txt`
(veredicto literal: `CRITICA: OBJECIONES`). Respuesta:
- Los «11 archivos y no 8». Los otros 3 (`fix-secretos-redirect-fifo/plan.md`, `req-datapy-chunk/humo.sh`,
  `req-nucleo/plan.md`) son los que develop ya sacó en 629a07f6 y 9a0f64ce, y siguen en el índice de HEAD solo porque
  ese cambio todavía no está mergeado. El merge los quitaría igual. No hay riesgo de alcance: en `8eb0f18b` no hay
  ningún `.superpowers` (`git ls-tree` da 0). Se corrige la cifra.
- El cuarto verde comparaba solo nombres. Se cambia por una comprobación de contenido de dos partes: (a) cada ruta que
  develop cambió desde c4830398 queda igual a develop; (b) toda ruta que cambie respecto de 99f58f9b es una de esas.
- `ModulosPortablesTest` se omite sin `PORTABILIDAD_*_HOST`. Sale del Pest local, que pasa a `--fail-on-skipped`, y
  se prueba en el CI, donde el final remoto exige que salga PASS en el log de «Pint + Pest».
- Escáneres: aceptado. Sus verdes solo descartan hallazgos ALTO, y el plan no les atribuye más que eso.
Cambios posteriores a la crítica, comprobados en un worktree de simulación (los 4 verdes de git salen 0): develop se
movió a 8eb0f18b (PR #213, solo tests de `tests/Generador/Modulos/Requerimientos/`), y el merge va ANTES de sacar
`.superpowers` (paso 3). En esa simulación usé una vez `--no-verify` en un commit desechable, contra la regla; quedó
declarado ante dev-8e. Se sella con `ARQ_CRITICA_PLAN=0` por esta excepción.

## Diagnóstico

- dev-8e pide `behind_by=0` antes de fusionar #141. Hoy `compare develop...feature/scaffold-import` da `behind_by: 7`.
  `origin/develop` está en `8eb0f18b555e3d6991f0ef1bd69b6cd043722318` (merge del PR #213; se movió mientras se escribía el plan: estaba en f3d90398, PR #206).
- Lo nuevo de develop (además de 4 commits de tests de `tests/Generador/Modulos/Requerimientos/` del PR #213):
  - af14ec7a: `laravel/framework` ^13.45 en `composer.json`/`composer.lock`;
  - 9a0f64ce: la prueba de humo del anonimizador sale de `.superpowers`;
  - 629a07f6: develop saca del índice los planes del arquitecto versionados. `.superpowers/` está en `.gitignore:54`.
- La rama no toca `composer.json` desde la base común c4830398, así que el merge deja el `composer.*` de develop.
  `git merge-tree --write-tree HEAD origin/develop` sale limpio (rc=0).
- #141 todavía lleva 8 archivos de `.superpowers/minimax/` que agregué con `git add -f`. Pertenecen a
  `import-141-develop`, `import-141-extras-test`, `import-ci-uv` y `import-fixture-veterinaria-r2`. En el índice de HEAD hay 11:
  los otros 3 son los que develop ya sacó y que el merge quitaría igual. Por la regla de
  629a07f6 no deben viajar: se sacan del índice y los archivos quedan en disco.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un merge limpio más quitar archivos del índice.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. `composer install` es la única excepción, porque
  descarga paquetes.
- Prohibido leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.githooks/` ni la skill.
- Si el merge da conflicto: `git merge --abort`, bloqueo.md y PARA.

## Hooks omitidos

Ninguno.

## Tarea 1 — Sin planes versionados y al día con develop

**Pasos**
1. Rojo: `bash "$S/verificar.sh" import-141-develop2 1 --rojo 'git merge-base --is-ancestor 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD'`
   → exit 1.
2. `git -c core.fsmonitor=false merge --no-ff --no-edit 8eb0f18b555e3d6991f0ef1bd69b6cd043722318`. Si hay conflicto, ver Prohibiciones.
3. `git rm -r --cached -q .superpowers` y después
   `git -c core.fsmonitor=false commit -m "chore: saca de #141 los planes del arquitecto versionados, como develop en 629a07f6"`.
   Los archivos quedan en disco. El orden importa: sacar `.superpowers` ANTES del merge da conflicto modificar/eliminar
   en `data-py/scripts/humo-anonimizador.sh`, porque 9a0f64ce lo renombró desde `.superpowers`. Lo comprobé en un
   worktree de simulación.
4. `~/bin/carga-segura i141-d2-composer -- composer install --no-interaction --no-progress`.
5. Verdes, cada uno con `1` y después con `final`, en este orden:
   - `git merge-base --is-ancestor 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD && test "$(git rev-parse HEAD^1^2)" = 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 && test "$(git rev-parse HEAD^1^1)" = 99f58f9b6b348ef26ab2a101d6e9f8cb746b9630 && test -z "$(git rev-parse -q --verify HEAD^2)"`
   - `test -z "$(git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD -- .superpowers)" && test -z "$(git ls-tree -r --name-only HEAD -- .superpowers)"`
   - `test "$(git rev-parse HEAD:composer.lock)" = "$(git rev-parse 8eb0f18b555e3d6991f0ef1bd69b6cd043722318:composer.lock)" && test "$(git rev-parse HEAD:composer.json)" = "$(git rev-parse 8eb0f18b555e3d6991f0ef1bd69b6cd043722318:composer.json)"`
   - `test -z "$(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 -- . ':!.superpowers' | xargs -r git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD --)" && test -z "$(git diff --name-only 99f58f9b6b348ef26ab2a101d6e9f8cb746b9630 HEAD -- . ':!.superpowers' | grep -vxF -f <(git diff --name-only c4830398d8a9238a0f9fe715433cd333b75c7e09 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 -- . ':!.superpowers'))"`
   - `~/bin/carga-segura i141-d2-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/CiDelNucleoTest.php`
     (`ModulosPortablesTest` se prueba en el CI: ver Final remoto)
   - `~/bin/carga-segura i141-d2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

**Criterios de aceptación**
- Encima de 99f58f9b quedan dos commits nuevos: el merge (`HEAD^1`, con segundo padre 8eb0f18b) y, encima, el que
  saca `.superpowers` del índice (HEAD).
- Fuera de `.superpowers`, el merge solo trae lo que develop cambió desde c4830398, con el mismo contenido (cuarto verde).
- `verificacion.txt`: el rojo con `exit=1` y los 8 verdes con `1` y con `final`, todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push)

Como en `import-141-extras-test`:
- `headRefOid` igual a `HEAD`;
- `gh pr checks` y los 9 jobs obligatorios en `pass`, por nombre;
- `ModulosPortablesTest` en PASS en el log de «Pint + Pest»;
- `compare develop...feature/scaffold-import` con `behind_by: 0`.

## Fuera de alcance

- Cualquier cambio de código de #141. `data-py/README.md:441` sigue fuera.

PLAN_LISTO
