# Plan `import-141-develop3`: integrar en #141 el arreglo de PHPStan 2.4 (#225)

Entidad: Hefesto. Repo: `hefesto-scaffold`. Worktree: `~/ai-worktrees/hefesto-import-r2`, rama
`feature/scaffold-import-fixture-r2`, HEAD 911a9b80, empujado a `feature/scaffold-import`. Dueño: dev-cf. Fuera de
zona sensible. Lo pidió dev-8e. Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

Constructor: un script determinista, sin modelo (el merge es limpio). Revisan Codex y Opus.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic. Este plan repite la forma de `import-141-develop2`, criticado por Codex y aprobado por Codex y
Opus, con un solo cambio: no hay `.superpowers` que sacar, porque ya no está en el índice. Se sella con
`ARQ_CRITICA_PLAN=0`.

## Diagnóstico

- `origin/develop` avanzó a `098282d4303f7cc25fa9de170d1d53e6ffe7e852` con el merge de #225 (fix de PHPStan 2.4 en `packages/hefesto-php`). Sin ese
  arreglo, «Pint + Pest» de #141 falla en «PHPStan del paquete hefesto/php» (run de 911a9b80).
- La base común es `8eb0f18b`. Desde ahí develop cambia solo
  `packages/hefesto-php/{composer.json,src/Declarativo/Filament/FilamentMapper.php,tests/Declarativo/Filament/FilamentMapperTest.php}`,
  que #141 no toca. `git merge-tree --write-tree HEAD 098282d4303f7cc25fa9de170d1d53e6ffe7e852` sale limpio (rc=0).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un merge limpio.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. `composer install` es la única excepción.
- Prohibido leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. Si el merge da conflicto:
  `git merge --abort`, bloqueo.md y PARA.

## Hooks omitidos

Ninguno.

## Tarea 1 — #141 al día con develop

**Pasos**
1. Rojo: `bash "$S/verificar.sh" import-141-develop3 1 --rojo 'git merge-base --is-ancestor 098282d4303f7cc25fa9de170d1d53e6ffe7e852 HEAD'` → exit 1.
2. `git -c core.fsmonitor=false merge --no-ff --no-edit 098282d4303f7cc25fa9de170d1d53e6ffe7e852`.
3. `~/bin/carga-segura i141-d3-paquete -- composer -d packages/hefesto-php install --no-interaction --no-progress --prefer-dist`.
4. Verdes, cada uno con `1` y después con `final`, en este orden:
   - `test "$(git rev-parse HEAD^1)" = 911a9b8089947dbbc9e3884f8cfce798b59234d1 && test "$(git rev-parse HEAD^2)" = 098282d4303f7cc25fa9de170d1d53e6ffe7e852`
   - `test -z "$(git ls-tree -r --name-only HEAD -- .superpowers)"`
   - `test -z "$(git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 098282d4303f7cc25fa9de170d1d53e6ffe7e852 | xargs -r git diff --name-only 098282d4303f7cc25fa9de170d1d53e6ffe7e852 HEAD --)" && test -z "$(git diff --name-only 911a9b8089947dbbc9e3884f8cfce798b59234d1 HEAD | grep -vxF -f <(git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 098282d4303f7cc25fa9de170d1d53e6ffe7e852))"`
   - `~/bin/carga-segura i141-d3-stan-paquete -- env -C packages/hefesto-php vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress`
   - `~/bin/carga-segura i141-d3-pest-paquete -- env -C packages/hefesto-php vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Declarativo/Filament/FilamentMapperTest.php`
   - `~/bin/carga-segura i141-d3-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

**Criterios de aceptación**
- Un solo commit nuevo, el merge, con padres 911a9b80 y 098282d4303f7cc25fa9de170d1d53e6ffe7e852. Solo trae los 3 archivos de #225, con el contenido de
  develop.
- `verificacion.txt`: el rojo con `exit=1` y los 8 verdes con `1` y con `final`, todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push)

- `headRefOid` igual a `HEAD`.
- `gh pr checks` con rc=0 y los 9 jobs obligatorios en `pass`, comprobados por nombre.
- En el log de «Pint + Pest», `ModulosPortablesTest` en PASS y «PHPStan del paquete hefesto/php» con `[OK] No errors`.
- `behind_by: 0`.

## Fuera de alcance

- Cualquier cambio de código de #141.
- Los hallazgos de la revisión de Codex de los 12 carriles, que van en carriles de arreglo propios.

PLAN_LISTO
