# Plan: disc-onboarding-test-semilla — arreglar OnboardingPreAccionTest (solo el test)

Repo: discapacidad-graneros. Worktree: `/home/cesar/ai-worktrees/disc-onboarding-test-semilla`, rama local
`fix/disc-onboarding-test-semilla`, base `4d9f78afc33250b3773bd2eb0292529131189cf0` (cabeza de la PR #148,
`bugfix/claude-onboarding-selector-20261201`, ya al día con develop). Autorizado por el coordinador: SOLO
`tests/Feature/OnboardingPreAccionTest.php`. Ningún otro archivo, ni código de producto ni otros tests.

## Diagnóstico

El CI de GitHub de la PR #148 (run 47360986749, job «Run Tests & Linters», cabeza 4d9f78a) falla solo en
`Tests\Feature\OnboardingPreAccionTest`. Dos causas, las dos del test, no del producto:

1. **Semilla.** `tests/TestCase.php:23` tiene `protected bool $seed = true`: con `RefreshDatabase` corre
   `DatabaseSeeder`, y `database/seeders/OnboardingToursSeeder.php:31-38` crea los tours reales con 24 pasos.
   El test supone la tabla vacía:
   - `:81` `expect(OnboardingStep::count())->toBe(0)` → «Failed asserting that 24 is identical to 0» (12 casos).
   - `:96` `expect(OnboardingStep::count())->toBe(3)` → 27, no 3.
   - `:199` y `:206`: la prueba de la migración lee TODAS las filas de `onboarding_steps` por `order` y cuenta
     todas las que tienen `element_selector = '.fi-sidebar'`: las filas de la semilla se mezclan.
2. **Rol equivocado.** `:102-104` y `:117-119` crean y asignan `super_admin`. En este repo el administrador es
   `Roles::ADMINISTRADOR` = `'administrador'` (`app/Support/Roles.php:27`), y el controlador solo deja
   previsualizar un tour por `tour_id` a ese rol (`app/Http/Controllers/OnboardingController.php:39`
   `$user->hasRole(Roles::ADMINISTRADOR)`). Con `super_admin` el API responde `{"tour": null}` y
   `steps.0.element_selector` sale null → «Failed asserting that null is identical to '.fi-sidebar'» en `:112`
   (13 casos) y el caso de `:115`. El rol `administrador` ya existe en la base de test porque lo crea la semilla
   pero solo si `RolesSeeder` pasa su guarda de entorno; para no depender de eso el test lo asegura como
   `tests/Feature/MfaAjustesAccesoTest.php:27`: `Role::findOrCreate(Roles::ADMINISTRADOR, 'web')` y luego
   `assignRole(Roles::ADMINISTRADOR)`).

Estos tests nunca habían corrido en el CI: el 2-dic el job caía antes, en `composer install` (404 de paquetes
privados tras el paso a la organización).

**Decisión: acotar las aserciones al tour del test, no `$seed = false`.** M-1 trata de que NINGUNA fila de la
base, tampoco las heredadas, entregue una pre-acción fuera de la lista blanca; con la semilla presente el test
se parece más a producción (la migración corre sobre los pasos reales y el bucle final de `:208-210`, que ya es
global, comprueba que todo lo que queda en la tabla está permitido, semilla incluida). Además `$seed = false`
dejaría sin el rol `administrador` a los tests del API y obligaría a crearlo a mano. Por eso: conteos y lecturas
por `tour_id` del tour creado en el test, y el conteo global solo como «no cambió».

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es un arreglo de aserciones en un test existente, sin estructura nueva.

## Tarea 1 — acotar los conteos al tour del test y usar el rol administrador del repo

Archivo único: `tests/Feature/OnboardingPreAccionTest.php`. Cambios exactos:

1. Imports: agregar `use App\Support\Roles;` (orden alfabético, entre `App\Models\User` y
   `Illuminate\Foundation\Testing\RefreshDatabase`). `use Spatie\Permission\Models\Role;` SE MANTIENE.
2. Caso «el modelo se niega a guardar…» (`:74-82`): antes del `expect(fn () => …)->toThrow(…)` guardar
   `$antes = OnboardingStep::count();`. Reemplazar `expect(OnboardingStep::count())->toBe(0);` por
   `expect($tour->steps()->count())->toBe(0)->and(OnboardingStep::count())->toBe($antes);` (forma final exacta, una línea).
3. Caso «el modelo guarda la pre-acción permitida…» (`:84-98`), una sola pasada:
   - en `:94` y en `:97` reemplazar `OnboardingStep::query()->where('order', 3)->sole()` por
     `OnboardingStep::query()->where('tour_id', $tour->id)->where('order', 3)->sole()` (la semilla tiene pasos
     con `order` 3 en sus dos tours y `sole()` lanzaría «multiple records»);
   - en `:96` reemplazar `expect(OnboardingStep::count())->toBe(3)` por `expect($tour->steps()->count())->toBe(3)`.
   (`comprobar.sh` falla si queda alguna `OnboardingStep::query()->where('order'`.)
4. Casos del API (`:100-113` y `:115-127`), en cada uno: reemplazar
   `Role::create(['name' => 'super_admin', 'guard_name' => 'web']);` por `Role::findOrCreate(Roles::ADMINISTRADOR, 'web');`
   y `$admin->assignRole('super_admin');` por `$admin->assignRole(Roles::ADMINISTRADOR);`. Nada más.
5. Caso de la migración (`:182-211`): en las dos consultas de la aserción agregar `->where('tour_id', $tour->id)`
   justo después de `DB::table('onboarding_steps')`:
   `DB::table('onboarding_steps')->where('tour_id', $tour->id)->orderBy('order')->pluck(...)` y
   `DB::table('onboarding_steps')->where('tour_id', $tour->id)->where('element_selector', '.fi-sidebar')->count()`.
   El bucle final (`foreach (DB::table('onboarding_steps')->whereNotNull(...)…)`) queda GLOBAL, sin tocar.
6. No cambiar nombres de casos, datasets, helpers ni ningún otro caso.

### Rojo (antes de editar), una vez

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh disc-onboarding-test-semilla 1 --rojo 'bash .superpowers/minimax/disc-onboarding-test-semilla/comprobar.sh'`
— debe salir distinto de 0 (el arquitecto ya lo vio salir 1 sobre la base con 6 «FALLO»).
`comprobar.sh` lo escribió el arquitecto: no se edita.

### Verde (después de editar)

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh disc-onboarding-test-semilla 1 'bash .superpowers/minimax/disc-onboarding-test-semilla/comprobar.sh && timeout 120 /home/cesar/Dev/muni/discapacidad-graneros/vendor/bin/pint --test tests/Feature/OnboardingPreAccionTest.php'`
— debe salir 0. Si pint falla por estilo: correr el mismo binario sin `--test` sobre ese archivo y volver a correr
el comando verde COMPLETO con `verificar.sh` (no solo pint). Si después de pint `comprobar.sh` falla por el formato
(p. ej. una cadena partida en varias líneas), escribir `bloqueo.md`: no reescribir el test para esquivar el grep.

### Commit

`git -c core.fsmonitor=false add -- tests/Feature/OnboardingPreAccionTest.php` y
`git -c core.fsmonitor=false commit --only -m "test(onboarding): acota los conteos al tour del test y usa el rol administrador del repo" -- tests/Feature/OnboardingPreAccionTest.php`.
Mensaje en español, sin atribución a IA (nada de Co-Authored-By).

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh disc-onboarding-test-semilla final 'bash .superpowers/minimax/disc-onboarding-test-semilla/comprobar.sh && timeout 120 /home/cesar/Dev/muni/discapacidad-graneros/vendor/bin/pint --test tests/Feature/OnboardingPreAccionTest.php'`

Pest NO corre en el Xeon (sin base de test ni Docker): la suite corre en GitHub. Tras el commit, el arquitecto
exige que `git diff --name-only 4d9f78afc33250b3773bd2eb0292529131189cf0..HEAD` devuelva exactamente
`tests/Feature/OnboardingPreAccionTest.php` (si devuelve otra cosa: no se empuja; `.superpowers/` no se commitea),
confirma con `git fetch` que la cabeza remota de `bugfix/claude-onboarding-selector-20261201` sigue en `4d9f78a`
(si avanzó: no se empuja, se reconcilia aparte), empuja con
`git -c remote.origin.pushurl=git@github-graneros:Graneros-Municipalidad/discapacidad-graneros.git push origin HEAD:refs/heads/bugfix/claude-onboarding-selector-20261201`
y anexa el CI con
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh disc-onboarding-test-semilla final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/discapacidad-graneros --sha <sha>'`,
con `<sha>` = `git rev-parse HEAD` tomado después del push (exit 0 = todo verde), antes de `revisar`.
Si `ci-github.sh` sale distinto de 0: no se corre `revisar`. Se lee el log del job; si falla
`OnboardingPreAccionTest`, se vuelve a la Tarea 1 con el caso y el mensaje exactos (commit nuevo); si falla otro
archivo, se reporta como bloqueo ajeno sin tocarlo.

## Reintentos

Si la revisión pide cambios: corregir solo lo observado, mismo archivo, commit nuevo (no `--amend`), sin repetir
el rojo.

## Reglas

Sin Docker. Sin `composer install`/`npm install`. No tocar `.githooks`, `tests/TestCase.php`, `tests/Pest.php`,
seeders, migraciones, controladores ni otros tests. No push (lo hace el arquitecto). `verificacion.txt` es de solo
anexar. Si algo no calza con este plan, escribir `bloqueo.md` y detenerse.

## Fuera de alcance

- La aserción de contraste intermitente de `e2e/tests/a11y-auth.spec.ts` (`.sub`).
- Cambiar `$seed` del TestCase o de otros archivos.
- Vuelta atrás del CD sin `--pull missing` y `laravel-muni-shared` 1.24.0.

## Datos de cliente: no

PLAN_LISTO
