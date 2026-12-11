# scaffold-rls-falla-cerrado-fk-tenant-r5: cerrar la Tarea 2 (falla cerrado y FK compuestas); los pivotes van en otro plan

Worktree `~/ai-worktrees/hefesto-rls-tenant`, rama `fix/rls-falla-cerrado-fk-tenant`, repo `Hefesto-spa/hefesto-scaffold`, PR a develop. Es la continuación de `scaffold-rls-falla-cerrado-fk-tenant` (r1). Lee primero el plan sellado de la r1, que está en el mismo directorio `.superpowers/minimax/`: sus Decisiones, Reglas duras y Fuera de alcance siguen valiendo, salvo lo que esta r2 cambia explícitamente.

## Datos de cliente: no

## Diagnóstico (por qué hay r2/r3)

La r4 reemplaza a la r2 y la r3, que no se construyeron. Cambios: (a) la defensa de los pivotes (T3 de la r2/r3) sale de este plan, porque tiene que entrar en el mismo PR que `PivoteDeTenant` de dev-5e (entrega atómica, orden de dev-8e); va en el plan `scaffold-rls-pivotes-tenant`; (b) se incorporan las objeciones de Copilot-2 a la r3 que tocan la Tarea 2. Donde el texto dice «r2», léase «r4».

1. **La r1 quedó a medias en la pausa del 6-dic.** El constructor se detuvo por PID con el bloque `phpstan analyse` de la Tarea 2 abierto (`inicio` sin `fin`) en la `verificacion.txt` de la r1. Esa evidencia ya no se puede cerrar. Estado heredado:
   - el commit de la Tarea 1 es `86f6a587`;
   - la implementación de la Tarea 2 está en el árbol de trabajo **sin commit**, en 11 rutas: los dos emisores, `MigracionPortableEmitterTest.php`, `ModulosPortablesTest.php` (MM: en el árbol es igual a `86f6a587`; solo el índice difiere), los 6 dorados y `manifest.json`.
2. **El rojo de la Tarea 2 de la r1 salió con `exit=0`**, que es inválido, pero solo por el regex. Pest dio `4 failed, 1 warning`: los cuatro tests esperados fallaron por el defecto, y «sigue siendo simple» pasó con un *warning*. El warning no es del test. Lo da `tests/TestCase.php:11` al arrancar la app en un worktree sin `.env`: `file_get_contents(.env): Failed to open stream`. El arquitecto lo reprodujo el 6-dic con `--filter "sigue siendo simple" --display-warnings`. El rojo es válido en sustancia y la salida literal está en la `verificacion.txt` de la r1. No se rehace, porque el código ya está escrito. Todos los regex de rojo de esta r2 aceptan `passed` o `warning` en el test que debe pasar.
3. **Pivotes:** fuera de este plan; ver `## Fuera de alcance`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Esta r4 solo cierra y commitea la Tarea 2 ya implementada y agrega una guarda a un test. Un patrón no aporta: no hay variantes de comportamiento intercambiables.

## Reglas duras para el constructor

Las de la r1, más estas:
- Constructor: **MiniMax** en la sesión `claude-switch minimax` de César (ver `~/Dev/reports/planes-para-minimax.md`) o, si César lo decide, sonnet con `~/Dev/reports/personal/herramientas/sonnet-construye.sh`.
- Es zona sensible (aislamiento de tenant): la revisión la confirma otra casa (`~/Dev/reports/personal/herramientas/copilot2.sh` o Codex desde el 10-dic). Nunca revisa la misma casa que construyó.
- **Nunca** edites ni borres la `verificacion.txt` de la r1 ni su espejo. Esta r2 escribe en la suya.
- **Nada de `git stash`, `git checkout -- <ruta>`, `git restore` ni `git reset`** sobre las 11 rutas heredadas: son el trabajo de la Tarea 2.
- Si un comando no corre tal como está escrito, escribe `bloqueo.md` con la salida y PARA.

## Paso 0

1. `test "$(git rev-parse HEAD)" = "$(git rev-parse 86f6a587)"`. Si no se cumple, escribe bloqueo.md y PARA.
2. `test "$(git status --porcelain --untracked-files=no | cut -c4- | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`. Si no se cumple, escribe bloqueo.md y PARA.
3. `git diff HEAD --quiet -- tests/Generador/ModulosPortablesTest.php` debe salir con 0. En el árbol ese archivo es igual a `86f6a587`; solo el índice tiene un cambio viejo (`QueryException` calificado), que el commit `--only` de la Tarea 2 alinea. Si sale distinto de 0, escribe bloqueo.md y PARA.

## Tarea 2 (cierre): verdes y commit de lo ya implementado

Antes de los verdes, **un solo cambio nuevo** (objeción 1 de Copilot-2 a la r3): en `tests/Generador/ModulosPortablesTest.php`, dentro del test `en PostgreSQL una atención no puede apuntar al paciente de otro tenant`, justo después del bloque `if (! in_array('pgsql', PDO::getAvailableDrivers(), true) ...) { ... }`, agrega exactamente estas dos líneas (con la sangría del cuerpo del test):

```php
    $base = (string) config("database.connections.{$conexion}.database");
    expect(str_ends_with($base, '_test'))->toBeTrue("La base {$base} no termina en _test.");
```

Es la misma guarda que ya tiene el test de migraciones (`ModulosPortablesTest.php:117-118`): el test no puede hacer `migrate:reset` sobre una base que no sea de pruebas. Fuera de eso, no reescribas código. Corre los verdes de la r1 con el slug r4:

```bash
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 2 'php -l tests/Generador/ModulosPortablesTest.php && COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-r4-mp -- ./vendor/bin/pest tests/Generador/ModulosPortablesTest.php --fail-on-incomplete'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-r2-verde2 -- ./vendor/bin/pest tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Feature/MigracionesPortablesTest.php --fail-on-incomplete'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 2 'diff -r tests/Generador/fixtures/emisores/veterinaria/database tests/Generador/fixtures/modulos/veterinaria/database && cmp tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 2 'env -u APP_KEY ~/bin/carga-segura rls-r2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Si un verde falla, corrige solo lo mínimo dentro de las 11 rutas, siempre conforme al plan de la r1, y repite el verde. Si la corrección exige cambiar un test de la r1, escribe bloqueo.md y PARA.

Antes del commit: `vendor/bin/pint --format agent generador/Importador/Emisor/MigracionPortableEmitter.php generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php` (no pases Pint con escritura por los dorados: son salida byte a byte del emisor).

También antes del commit hay que comprobar, en solo lectura, que los dorados no los va a tocar ni rechazar ni el hook `pre-commit` (pasa Pint por todo `.php` staged y hace `git add`, `.githooks/pre-commit:35-53`) ni el job `estatico` de la CI (`pint --test` sobre todo el árbol, `ci.yml:99`):

`bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 2 './vendor/bin/pint --test tests/Generador/fixtures/emisores/veterinaria tests/Generador/fixtures/modulos/veterinaria'`

Si falla, **no** reformatees los dorados: escribe bloqueo.md con la salida y PARA. Que el emisor emita código ya formateado lo decide el arquitecto. El 6-dic, sobre el árbol actual, pasa.

Commit (solo esas rutas):

`git -c core.fsmonitor=false commit -m "fix(import): la RLS emitida falla cerrado y las FK entre tablas aisladas son compuestas con el tenant" --only -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/manifest.json`

Después del commit:

`bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 2 'vendor/bin/pint --format agent generador/Importador/Emisor/MigracionPortableEmitter.php generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php && git diff --exit-code -- generador tests && test -z "$(git status --porcelain --untracked-files=no)"'`

Y después del commit, que el commit lleve exactamente las 11 rutas y que los dorados commiteados (ya pasados por el hook) sigan coincidiendo con el emisor y con el manifest:

`bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 2 'test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/manifest.json " && COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-r5-dorados -- ./vendor/bin/pest tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php --fail-on-incomplete'`

## Verificación final

- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final 'test "$(git rev-list --count 0b4644e4..HEAD)" = 2 && test "$(git rev-parse HEAD~2)" = "$(git rev-parse 0b4644e4)"'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final '! git log --format=%B 0b4644e4..HEAD | grep -iE "co-authored-by|generated with"'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final 'test -z "$(git status --porcelain | grep -v "^?? .superpowers/")"'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final 'test "$(grep -c -F -e "no termina en _test" tests/Generador/ModulosPortablesTest.php)" = 2'` (la guarda `_test` está en los dos tests que migran)

## Lo que hace el arquitecto o César después (no el constructor)

1. **Rojo remoto de la Tarea 1.** Push de `86f6a587` sola a la rama `fix/rls-falla-cerrado-fk-tenant` y **PR en borrador hacia develop**. `ci.yml:15-18` solo corre en `pull_request` a main o develop, o en push a main: una rama temporal sin PR no dispara «Pint + Pest». `ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120` tiene que salir distinto de 0, con exactamente los dos tests de PostgreSQL de la Tarea 1 fallando en el job «Pint + Pest». Se anexa con `verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 1 --rojo`.
2. **Push de la rama completa y PR a develop.** El final remoto es `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r5 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'` en 0. Con el ruleset de la org 28886390, «CI listo» tiene que estar en verde y la rama al día con develop (develop entra por merge, sin rebase).
3. **Revisión de otra casa** (copilot2.sh o Codex), en `revision-N.md`. Después dev-8e fusiona.
4. **Al fusionar:** avisar a dev-5e. Su rama `i141-fix-emisores-datos` lleva además las tareas de `scaffold-rls-pivotes-tenant` (entrega atómica).

## Fuera de alcance

- **Pivotes `belongsToMany` aislados** (columna de tenant, FK compuestas y RLS): plan `scaffold-rls-pivotes-tenant`. Se construye en la misma rama y el mismo PR que `i141-fix-emisores-datos` de dev-5e, porque la migración (NOT NULL y WITH CHECK) y `PivoteDeTenant` (que llena la columna) tienen que entrar juntos. Si no, `attach()` rompe en las apps generadas (objeción 2 de Copilot-2 a la r3).

- Lo de la r1 (presets/modulos, `hefesto.tenant_id`, propagación a las apps, borrar la función en el `down`, MariaDB).
- Pivotes que unen con una tabla cuya primaria es la clave de tenant: el emisor los rechaza con `ErrorDeEmision`, sin soportarlos.
- Llenar la columna de tenant del pivote desde Eloquent: lo hace `i141-fix-emisores-datos` (dev-5e).
- Columnas extra del pivote (`withPivot`, timestamps del pivote): hoy el emisor no las emite.

## Crítica para sellar

Copilot-2 (copilot2.sh, cuenta cbuguenom3lla) objetó la r3 sellada (`critica-otra-casa.md` en el estado de la r3):
1. Los tests de PostgreSQL migraban sin comprobar que la base terminara en `_test`: el test de la Tarea 1 recibe la guarda en esta r4. El test de pivotes la lleva en su propio plan.
2. La ventana de `attach()` con NOT NULL rompe las apps generadas, no solo los tests: los pivotes salen de este PR y entran atómicos con `i141-fix-emisores-datos`. dev-8e eligió entre las opciones y dev-5e quedó coordinado.
3. Un `git grep` con patrón que empieza por `-` sin `-e`, y el candado del rojo sin `--cached`: ambos eran de la T3, que pasa al plan de pivotes y se corrige allí.

agy cuenta 1 (directo, agy1.sh) objetó la r4 sellada (`critica-otra-casa.md` de la r4). Lo incorporé en esta r5:
1. El marcador de rutas del commit no corría en bash: lo reemplacé por las 11 rutas literales.
2. Pint y el hook `pre-commit` sobre los dorados y `ModulosPortablesTest.php`:
   - `ModulosPortablesTest.php` entra en Pint;
   - antes del commit corre `pint --test` de solo lectura sobre los dorados (el 6-dic pasa);
   - después del commit se comprueban las rutas y se vuelven a correr los tests de los dorados.
3. El rojo remoto en una rama sin PR no dispara `ci.yml`: ahora es un PR en borrador hacia develop.

Se sella con `ARQ_CRITICA_PLAN=0` y se vuelve a criticar con copilot2.sh sobre la versión sellada (`critica-otra-casa.md`). Si hay objeciones, va una r5 antes de construir.

PLAN_LISTO
