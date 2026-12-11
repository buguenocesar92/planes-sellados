# Plan r4 — PR #208 (feature/mejoras-nucleo-specs) al día con develop y CI verde

Slug: `mejora-primer-uso-r4` · Repo: `/home/cesar/ai-worktrees/hefesto-mejoras` (Hefesto-spa/hefesto-scaffold)
Rama: `feature/mejoras-nucleo-specs` · PR #208 (borrador, base `develop`). Arquitecto: Opus (10-dic-2026).
Ronda nueva de `mejora-primer-uso-r3` (sellado, no se toca). **Parte de `bd31624e`** (M1 de r3, local, sin push).

## Datos de cliente: no

## Diagnóstico (medido el 10-dic tras `git fetch origin`)

1. **Bloqueo de r3** (`.superpowers/minimax/mejora-primer-uso-r3/bloqueo.md`): la guarda 1b de r3 comparaba árboles
   completos, `git diff --name-only HEAD origin/develop -- <3 planes>`. Develop no tiene esos planes, así que siempre
   salen como `D` y la guarda da 1 aunque el merge no los toque. Lo que la guarda quiere detectar es que **develop** los
   cambie desde el merge-base: `git diff --name-only $(git merge-base HEAD f61ce626) f61ce626 -- <3 planes>`. Medido: el
   merge-base es `672190e611ac6d3129f34cd4de997cd8e85f91a1` y esa salida está vacía (0 líneas).
2. **M1 hecho** (`bd31624e`, «Merge de la rama del PR #208 en la local…»): `git rev-list --count HEAD..origin/feature/mejoras-nucleo-specs`
   = 0. Conflicto solo en `CHANGELOG.md`; el pre-commit rechazó la clave `scanDirectories` duplicada en `phpstan.neon`
   y se corrigió dentro del merge (`mejora-primer-uso-r3/reporte.md`). Nada más de r3 se construyó.
3. **M2 pendiente**: `origin/develop` = `f61ce626158a9d61df99ef662441d9800709bc9e` (se fija ese SHA). HEAD va 38 delante y
   221 detrás. `git merge-tree --write-tree HEAD f61ce626`: 5 conflictos, con estos bloques (líneas del árbol fusionado):
   - `CHANGELOG.md:8-59`: entradas nuevas arriba en «## Sin publicar» en los dos lados.
   - `app/Filament/Resources/HeadlessApiTokenResource.php:52-106`: HEAD tiene `canViewAny` con `can('view_any_user')` y
     `form()` con etiquetas i18n; develop pasa `canViewAny` a la policy (`can('viewAny', HeadlessApiToken::class)`,
     `f61ce626:…HeadlessApiTokenResource.php:39-42`) y **eliminó `form()`** (el formulario de emisión vive en
     `Pages/ListHeadlessApiTokens.php`, que se auto-fusiona con las etiquetas i18n de la rama: `__('tokens.campos.consumidor_corto')`, etc.).
     El árbol fusionado ya no importa `TextInput`/`CheckboxList`/`TagsInput`/`Schema` en el Resource.
   - `app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php:52-65`: HEAD cambió el
     `helperText` a `__('onboarding.pasos.campos.preaccion_ayuda')`; develop agregó `->regex(OnboardingStep::PATRON_PRE_ACCION)`
     (`f61ce626:app/Models/OnboardingStep.php:34`), `validationMessages`, el placeholder `[data-tour-accion=…]` y un
     `helperText` nuevo que describe la regla nueva.
   - `phpstan.neon:49-56`: solo el comentario sobre qué paquetes usa cada módulo. Una sola clave `scanDirectories` (`:63`).
   - `tests/Pest.php:3-9`: imports (`ArranqueConciliacion` de HEAD; `Filesystem` y `ExecutableFinder` de develop).
4. **Zona sensible**: la resolución toca la autorización de los tokens Headless API (`canViewAny`) y la validación del
   selector que el tour pulsa (`PATRON_PRE_ACCION`). En los dos se conserva **exactamente** lo de develop. Por eso la
   PR #208 no se fusiona en este slug.
5. **CI del PR en rojo** (run 47673941154 sobre `2f50924e`), cinco fallos: siguen las Tareas 2-4 de r3, sin cambios de
   fondo (ver abajo).
6. **Emisión de tokens**: en develop la acción `issueToken` de `Pages/ListHeadlessApiTokens.php` exige
   `->authorize(fn (): bool => auth()->user()?->can('create', HeadlessApiToken::class) ?? false)`
   (`f61ce626:…/ListHeadlessApiTokens.php:25`). En el árbol de `merge-tree` ese archivo difiere de develop **solo** en etiquetas
   (`->label(__('tokens.…'))`, opciones y título i18n; medido con `git diff f61ce626 <árbol> -- <archivo>`). El `authorize` se
   conserva; la Tarea 1 lo fija.
7. **Puerto ocupado (fallo 3 del CI)**: el run 47673941154 corrió sobre `2f50924e`, cuyo `ComandoNewTest.php:142` aún tenía el
   mensaje de dos puertos (`git show 2f50924e:…`). `bd31624e:…:142` ya tiene el de tres puertos, igual a `PuertoLibre.php:38`:
   la causa del fallo era el texto, y la Tarea 3 lo comprueba con su `--filter`.
8. `.superpowers/` que versiona develop: exactamente `.superpowers/minimax/contrato-vectores-firma/{mutar-vector.sh,plan.md}`
   (`git ls-tree -r --name-only f61ce626 -- .superpowers`).
9. **Trabajo local ajeno sin commitear:** 3 planes `.superpowers/minimax/mejora-{phpstan-baseline,primer-uso,rendimiento-nucleo}/plan.md`
   modificados. No se edita su contenido.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son una integración de ramas y cinco correcciones puntuales de
  tests y documentos; no hay tres casos ni acoplamiento que resolver.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <repo>` y `env -C <repo> …`.
- TDD donde hay comportamiento: el rojo se registra primero con
  `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r4 <N> --rojo '<cmd>'`, luego el cambio y el verde sin
  `--rojo`. `verificacion.txt` es de solo anexar.
- Local solo: `php -l`, PHPStan sobre los archivos tocados y tests **sin base de datos** por `~/bin/carga-segura`.
  Prohibido local: la suite completa, PHPStan de todo el repo, E2E, `npm run build`, Docker, `composer update`,
  subir `CARGA_MAX*`. Los tests con base de datos (Feature con `RefreshDatabase`, p. ej. `InstalarTest`) los
  corre el CI del PR.
- Commits: `git -C <repo> -c core.fsmonitor=false commit --only -m "<mensaje dado>" -- <rutas>`. Español, sin
  atribución a IA, sin `--no-verify`, sin `*_OMITIR`. **Excepciones explícitas:** los merges de la Tarea 1 y el
  desversionado de la Tarea 2 se cierran como dice cada tarea (un merge no admite commit parcial y `--only` volvería
  a versionar lo desversionado).
- Nunca `git reset --hard`, rebase, force-push, push, PR ni borrar ramas. El push lo hace el arquitecto.
- No modifiques el **contenido** de los 3 planes `.superpowers/minimax/*/plan.md` con cambios locales ajenos ni
  `verificacion.txt` de otros slugs. Desversionarlos (Tarea 2) sí está permitido: siguen en disco tal cual y su
  contenido no se commitea.
- Si un conflicto exige decidir comportamiento (no solo texto) o un test es contradictorio, **para**: escribe
  `.superpowers/minimax/mejora-primer-uso-r4/bloqueo.md` con `archivo:línea` y la salida literal.

## Tarea 1 — Integrar develop (M2)

**Pasos:**
1. `git -C <repo> fetch origin` y `git -C <repo> rev-parse HEAD` debe ser `bd31624e…` (o un descendiente solo si la Tarea 1
   ya está hecha según `verificacion.txt`); si no, `bloqueo.md`.
2. Guarda contra planes ajenos (corrige la 1b de r3): sale 0 si develop no tocó esos planes desde el merge-base:
   `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r4 1 'test -z "$(git diff --name-only "$(git merge-base HEAD f61ce626158a9d61df99ef662441d9800709bc9e)" f61ce626158a9d61df99ef662441d9800709bc9e -- .superpowers/minimax/mejora-phpstan-baseline/plan.md .superpowers/minimax/mejora-primer-uso/plan.md .superpowers/minimax/mejora-rendimiento-nucleo/plan.md)"'`
   Si sale ≠ 0, `bloqueo.md` y **no** mergear. Si el merge aborta con «untracked working tree files would be overwritten»
   o «Your local changes … would be overwritten», `bloqueo.md` con la salida literal, sin mover ni borrar nada.
3. `git -C <repo> -c core.fsmonitor=false merge --no-ff --no-commit f61ce626158a9d61df99ef662441d9800709bc9e`.
   Conflictos esperados: exactamente los 5 del diagnóstico 3 (`git diff --name-only --diff-filter=U`); si hay otros,
   `git merge --abort`, `bloqueo.md` y parar. Resolución:
   - `CHANGELOG.md`: todas las entradas de los dos lados en «## Sin publicar»; las de HEAD arriba, luego las de develop en
     su orden, sin reordenar.
   - `HeadlessApiTokenResource.php`: dentro del bloque en conflicto, **el lado de develop** (`canViewAny` con
     `can('viewAny', HeadlessApiToken::class)` y sin `form()`). Fuera del bloque no se toca nada: `table()` y `getNavigation*`
     conservan los `__('tokens.…')` de la rama (auto-fusionados). Los textos i18n del formulario siguen en
     `Pages/ListHeadlessApiTokens.php` (auto-fusionado, con el `authorize` de develop).
   - `StepsRelationManager.php`: dentro del bloque en conflicto, **el lado de develop** (regex, `validationMessages`,
     placeholder y `helperText` de develop); el `->label(__('onboarding.pasos.campos.preaccion'))` queda fuera del bloque y se
     conserva. La clave `onboarding.pasos.campos.preaccion_ayuda` queda sin uso; no se borra de `lang/`.
   - `phpstan.neon`: el bloque en conflicto (árbol fusionado `:49-56`) se reemplaza por exactamente estas dos líneas; el resto
     del comentario (antes y después del bloque) no cambia, y queda una sola clave `scanDirectories`:
     ```
         # Crypto y StateMachine; `pos` y `conciliacion` usan Chile y Core; `distribuidora`
         # usa Chile, Core y StateMachine. `scanDirectories` lee los
     ```
     Comentario final completo (de `# La app raíz NO depende…` a `# símbolos sin analizar esos archivos.`):
     ```
         # La app raíz NO depende de `hefesto/php` a propósito (el `packages/` no
         # viaja al proyecto generado: ver `PaqueteDelNucleoNoViajaTest`), así que
         # PHPStan no ve sus clases. Los módulos de `presets/modulos/` sí las usan:
         # `comun` (índice de búsqueda, RUT, máquina de estados) usa Chile, Core,
         # Crypto y StateMachine; `pos` y `conciliacion` usan Chile y Core; `distribuidora`
         # usa Chile, Core y StateMachine. `scanDirectories` lee los
         # símbolos sin analizar esos archivos.
     ```
   - `tests/Pest.php`: la unión sin duplicados de todos los `use` de los dos lados, incluido `Tests\TestCase` (fuera del
     bloque), en orden alfabético por FQCN: 4 `use` en total.
   Luego `git -C <repo> add -- <los 5 archivos>` y `test -z "$(git -C <repo> ls-files -u)"`.
4. Antes del commit (el pre-commit pasa Pint y PHPStan sobre todos los `.php` staged del merge y los re-agrega):
   `env -C <repo> ~/bin/carga-segura mejoras-r4-composer -- composer install --no-interaction --no-scripts` y
   `env -C <repo> ~/bin/carga-segura mejoras-r4-discover -- php artisan package:discover --no-interaction`
   (ninguno cambia el lock; `composer update` prohibido). Si alguno sale ≠ 0: `git merge --abort`, `bloqueo.md` y parar.
5. Cierre (excepción a `--only`: un merge no admite commit parcial):
   `env -C <repo> ~/bin/carga-segura mejoras-r4-commit -- git -c core.fsmonitor=false commit -m "Merge develop f61ce626 en feature/mejoras-nucleo-specs para publicar al día"`
   (el hook corre Pint y PHPStan sobre los `.php` staged; así queda bajo `carga-segura`).
   Si el hook lo rechaza, el merge sigue en curso: `bloqueo.md` con la salida literal; solo si el fallo está en uno de los 5
   archivos resueltos y es de la resolución (no de diseño), corregir esa resolución y reintentar una vez; si no,
   `git merge --abort` y parar.
6. Anotar en `.superpowers/minimax/mejora-primer-uso-r4/reporte.md` una única línea `M2=<sha completo>` (sin espacios; si ya existe, se reemplaza, nunca se agrega otra) y la
   lista literal de archivos con conflicto.

**Tests de aceptación:** integración, sin test nuevo. Regresión: los comandos de abajo.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 1 'test "$(git rev-list --count HEAD..f61ce626158a9d61df99ef662441d9800709bc9e)" = 0 && test "$(git rev-list --count HEAD..origin/feature/mejoras-nucleo-specs)" = 0 && test -z "$(git ls-files -u)" && ! git grep -nE "^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)" -- CHANGELOG.md "*.php" "*.neon" "*.json" "*.yml" "*.yaml" "*.ts" "*.js" && git diff --name-only --diff-filter=d bd31624e HEAD -- "*.php" | xargs -r -n1 php -l > /dev/null'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 1 'F=app/Filament/Resources/HeadlessApiTokenResource.php; grep -qE "can\(.viewAny., HeadlessApiToken::class\)" "$F" && ! grep -q "view_any_user" "$F" && ! grep -q "function form(" "$F" && grep -qF -e "->regex(OnboardingStep::PATRON_PRE_ACCION)" app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php && test "$(grep -c "scanDirectories:" phpstan.neon)" = 1 && grep -qF "# usa Chile, Core y StateMachine. \`scanDirectories\` lee los" phpstan.neon && test "$(grep -c "Crypto y StateMachine;" phpstan.neon)" = 1'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 1 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-stan -- ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-new -- ./vendor/bin/pest tests/Generador/Nucleo/ComandoNewTest.php --filter="dry-run|un puerto explícito ocupado"'
```
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 1 'M2=$(sed -n "s/^M2=//p" .superpowers/minimax/mejora-primer-uso-r4/reporte.md | tail -n1); test -n "$M2" || exit 2; test "$(git show --remerge-diff --name-only --format= "$M2" | LC_ALL=C sort -u | tr "\n" " ")" = "CHANGELOG.md app/Filament/Resources/HeadlessApiTokenResource.php app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php phpstan.neon tests/Pest.php "'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 1 'test "$(git diff f61ce626158a9d61df99ef662441d9800709bc9e HEAD -- app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php | grep -E "^[-+][^-+]" | grep -vE "__\(.tokens\.|^-.*(->label\(|->title\()|^-[[:space:]]*.[a-z:*]+. => ." | grep -c .)" = 0 && grep -qE -e "->authorize\(fn \(\): bool => auth\(\)->user\(\)\?->can\(.create., HeadlessApiToken::class\) \?\? false\)" app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 1 'test "$(grep -c "__(.tokens\." app/Filament/Resources/HeadlessApiTokenResource.php)" -ge "$(git show bd31624e:app/Filament/Resources/HeadlessApiTokenResource.php | sed "/function form(/,/^    }/d" | grep -c "__(.tokens\.")" && grep -qE "onboarding\.pasos\.campos\.preaccion.\)" app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php'
```
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 1 'diff <(git show f61ce626158a9d61df99ef662441d9800709bc9e:app/Filament/Resources/HeadlessApiTokenResource.php | grep -E "authorize|->can\(|function can") <(grep -E "authorize|->can\(|function can" app/Filament/Resources/HeadlessApiTokenResource.php) && diff <(git show f61ce626158a9d61df99ef662441d9800709bc9e:app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php | grep -E "regex|validationMessages|PATRON_PRE_ACCION|data-tour-accion") <(grep -E "regex|validationMessages|PATRON_PRE_ACCION|data-tour-accion" app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php) && test "$(grep -c "^use " tests/Pest.php)" = 4 && grep -q "^use Tests.TestCase;" tests/Pest.php && grep -q ArranqueConciliacion tests/Pest.php && grep -q "Filesystem.Filesystem;" tests/Pest.php && grep -q "ExecutableFinder;" tests/Pest.php'
```
(Toda línea de autorización del Resource y toda la validación del selector del tour quedan idénticas a develop; validado
por el arquitecto sobre el árbol simulado: 0.)
(Validadas por el arquitecto el 10-dic: la primera con `bd31624e` (lista `CHANGELOG.md phpstan.neon`, sus dos cambios a mano);
la segunda y la tercera sobre el árbol de `merge-tree` con los bloques resueltos como manda el paso 3: salida 0.)
(La primera: el merge solo cambió a mano los 5 archivos en conflicto; si el hook (Pint) reescribió otro archivo de develop,
sale ≠ 0 → `bloqueo.md`. La segunda: la emisión de tokens conserva el `authorize` de develop y solo cambian etiquetas. La
tercera: el Resource conserva todas las etiquetas i18n de la rama fuera de `form()` y el label del paso del tour.)
(La segunda línea del bloque anterior fija las resoluciones sensibles: el Resource de tokens usa la policy de develop, sin `view_any_user`
ni `form()`, y el regex del selector sigue. El caso del puerto ocupado ya está verde tras M2 (diagnóstico 7): si sale rojo, es regresión del merge → `bloqueo.md`.)

**Commit:** el merge del paso 5.

## Tarea 2 — Fuera del PR los planes versionados y los nombres de otra entidad

**Pasos:**
0. Confirmado por el arquitecto: `SinNombresDeOtraEntidadTest.php` (develop, `sinOtraEntidadVersionados`, línea ~67)
   enumera con `git ls-files`, así que desversionar los planes basta para ellos.
1. `git -C <repo> rm -r --cached --quiet -- .superpowers` y después volver a agregar **exactamente** lo que versiona develop:
   `git -C <repo> ls-tree -r -z --name-only f61ce626158a9d61df99ef662441d9800709bc9e -- .superpowers | xargs -0 git -C <repo> add -f --`
   (diagnóstico 8: los dos archivos de `contrato-vectores-firma/`). Los archivos siguen en disco: solo dejan de versionarse (`.gitignore:54`).
1b. Tras desversionar, correr `XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-entidad -- ./vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php --colors=never`
   y copiar su salida literal a `reporte.md`: solo esas líneas se reescriben en el paso 2.
1c. Nada ejecutable lee los planes desversionados: `diff <(git -C <repo> grep -hE "\.superpowers/" -- ':!*.md' ':!.superpowers' ':!.gitignore' | LC_ALL=C sort -u) <(git -C <repo> grep -hE "\.superpowers/" f61ce626158a9d61df99ef662441d9800709bc9e -- ':!*.md' ':!.superpowers' ':!.gitignore' | LC_ALL=C sort -u)`
   debe salir 0 (las referencias son las mismas que en develop, cuyo CI pasa sin esos archivos; medido por el arquitecto
   sobre el árbol de `merge-tree`: 0). Si no, `bloqueo.md` con la salida literal.
2. Reescribir **solo** las líneas que el test reporte, en **cualquier** documento `.md` versionado (se esperan las de
   `docs/superpowers/specs/2026-12-01-mejora-{phpstan-baseline,primer-uso,rendimiento-nucleo}-design.md`, pero los
   23 commits locales pueden sumar otras), quitando el nombre del sistema de otra entidad (p. ej. «César dio prioridad
   a otro proyecto hasta ~22:15»). Cada línea se reemplaza por exactamente una línea (`wc -l` igual antes y después; anotar
   ambos en `reporte.md`) y no se toca ningún archivo listado en `sinOtraEntidadExcepciones()` del test. Sin agregar excepciones al test. Si el test reporta código o un archivo no
   versionado: `bloqueo.md`.
3. Cierre (excepción a `--only`): `git -C <repo> add -- <specs reescritos>`; `git -C <repo> diff --cached
   --name-status` debe mostrar solo `D` bajo `.superpowers/**` (ninguna sobre `contrato-vectores-firma/`) y `M` en los `.md` reescritos; luego
   `git -C <repo> -c core.fsmonitor=false commit -m "chore(repo): los planes de .superpowers salen del PR y los specs dejan de nombrar sistemas de otra entidad"` **sin rutas**.

**Tests de aceptación:** `tests/Generador/SinNombresDeOtraEntidadTest.php` («ningún archivo versionado de Hefesto
nombra sistemas de otra entidad»): hoy rojo con 9 hallazgos; tras la tarea, verde.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 2 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-entidad -- ./vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 2 'C=$(git log -1 --format=%H --fixed-strings --grep="chore(repo): los planes de .superpowers salen del PR"); test -n "$C" || exit 2; XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-entidad -- ./vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php && diff <(git ls-files .superpowers | sort) <(git ls-tree -r --name-only f61ce626158a9d61df99ef662441d9800709bc9e -- .superpowers | sort) && ! git diff --name-status "$C~1" "$C" -- .superpowers | grep -v "^D" && ! git diff --name-only "$C~1" "$C" -- . ":(exclude).superpowers" | grep -v "\.md$" && ! git diff --name-only "$C~1" "$C" | grep -E "^docs/superpowers/specs/2026-11-26-(cierres-aceleracion|modulo-requerimientos)-design\.md$"'
```
(El rojo se registra **antes** de los pasos 1-2; el verde, **después** del commit de la Tarea 2 (la guarda localiza ese
commit por su mensaje, así que se puede repetir aunque HEAD avance). `ComandoNewTest.php` se corre solo con `--filter`: el archivo
completo genera proyectos y tiene un fallo intermitente conocido de npm/arborist ajeno al cambio.)

**Commit:** `chore(repo): los planes de .superpowers salen del PR y los specs dejan de nombrar sistemas de otra entidad`

## Tarea 3 — Los tests del generador al día con la rama

**Pasos:**
0. **Antes de tocar cualquier archivo**, registrar el `--rojo` del bloque de verificación de esta tarea (el de
   `NingunCandadoUsaToContainConMensajeTest` + `PhpstanSinSilenciosNuevosTest`); el verde va después del commit.
1. Copiar a `reporte.md` la lista `$reporte` del rojo de `NingunCandadoUsaToContainConMensajeTest`. Si es exactamente
   `Nucleo/MailpitEnDesarrolloTest.php:79` y `git -C <repo> grep -nF -e "->not->toContain('mailpit', " -- tests/Generador/Nucleo/MailpitEnDesarrolloTest.php`
   da una línea, aplicar el cambio; si la lista está vacía y el grep da 0, el paso no se aplica y se anota; en cualquier otro
   caso, `bloqueo.md` con la salida y parar. El cambio, en esa línea (hoy `:79`): reemplazar
   `expect((string) file_get_contents($ruta))->not->toContain('mailpit', "mailpit no va en {$ruta}");` por
   `expect(str_contains((string) file_get_contents($ruta), 'mailpit'))->toBeFalse("mailpit no va en {$ruta}");`.
2. Antes del rojo de esta tarea, anotar en `reporte.md` la salida literal de
   `git -C <repo> grep -n "ya están en uso" -- tests/Generador/Nucleo/ComandoNewTest.php` y si el paso se aplica o no.
   `tests/Generador/Nucleo/ComandoNewTest.php:142` (si tras la Tarea 1 la línea ya tiene el mensaje de tres puertos,
   no se toca y no hay rojo propio: lo dice `reporte.md`, citando el diagnóstico 7 (el CI falló sobre `2f50924e` por el
   mensaje de dos puertos); si se aplica, registrar **antes** del cambio
   `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r4 3 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-gen -- ./vendor/bin/pest tests/Generador/Nucleo/ComandoNewTest.php --filter="un puerto explícito ocupado"'`): la aserción pasa a
   `->toContain("puertos.app: {$puerto}, ".($puerto + 1).' o '.($puerto + 2).' ya están en uso')`, el mensaje real
   de `generador/Manifiesto/PuertoLibre.php:38`. No se toca `PuertoLibre.php`.
3. `tests/Generador/PhpstanSinSilenciosNuevosTest.php` (lista `$permitidas`, ~línea 70-83): manda la lista Actual del
   rojo; se agregan las rutas de `presets/modulos/` que aparecen solo en `+`, copiadas **literalmente** de la salida del
   rojo de este test (el diff de `toBe`), no de este plan. Lo esperado son tres; si son otro número, todas justificadas, se
   anota en `reporte.md` y se sigue (se esperan `presets/modulos/*/data-py/* (?)`, `presets/modulos/*/tests/* (?)` y
   `presets/modulos/comun/config`). Regla exacta: el test es `expect(exclusionesDelNeon())->toBe($permitidas)`
   (`PhpstanSinSilenciosNuevosTest.php:86`), así que en el diff del rojo las líneas `-` («Expected») son la `$permitidas`
   actual y las `+` («Actual») salen de `phpstan.neon`. `$permitidas` queda **idéntica a la lista Actual** (líneas `+`):
   las rutas que aparecen solo en `+` son las nuevas y se agregan copiadas literalmente, cada una con su justificación
   comprobada con `grep -nF -B3 -- '<ruta>' phpstan.neon`. La comparación es **por ruta, sin el índice** que PHPUnit
   antepone (`N => '…'` cambia al reordenar): extraer con `sed -nE "s/^([-+]) +[0-9]+ => '(.*)',?$/\1\2/p"` sobre la salida
   del rojo y ver qué rutas están solo en `-` y cuáles solo en `+`. Si una ruta nueva no tiene justificación, o hay alguna
   ruta solo en `-` (está en `$permitidas` y ya no en el neon), `bloqueo.md` con el diff literal y **no** se edita la lista. Con un
   comentario que remita a la justificación de `phpstan.neon` (bloque de `presets/modulos/`). No se toca
   `phpstan.neon`.

**Tests de aceptación** (los tres rojos hoy en el CI; regresión: el resto del archivo):
- `NingunCandadoUsaToContainConMensajeTest` → `$reporte === []`.
- `ComandoNewTest` › «un puerto explícito ocupado se rechaza antes de copiar…» → exit 1 y el stderr contiene el
  mensaje de tres puertos.
- `PhpstanSinSilenciosNuevosTest` › «excludePaths solo tiene las rutas permitidas» → arrays idénticos.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 3 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-gen -- ./vendor/bin/pest tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Generador/PhpstanSinSilenciosNuevosTest.php'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 3 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-gen -- ./vendor/bin/pest tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Generador/PhpstanSinSilenciosNuevosTest.php tests/Generador/Nucleo/MailpitEnDesarrolloTest.php && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-gen -- ./vendor/bin/pest tests/Generador/Nucleo/ComandoNewTest.php --filter="un puerto explícito ocupado"'
```

**Commit:** `test(generador): Mailpit sin aguja de más, mensaje de tres puertos y exclusiones de módulos que trajo develop`

## Tarea 4 — InstalarTest: el fallo simulado es solo el de la dueña

**Esta tarea no registra `--rojo` en local**: el test necesita base de datos. Su rojo es el del run 47673941154 del CI
(diagnóstico 2) y su verde lo da `ci-github.sh` en la Tarea final. Prohibido correr `InstalarTest` en local.

**Pasos:** en `tests/Feature/InstalarTest.php` (test «si User::create falla imprime solo la clase…», ~línea
151-153), el listener queda:
```php
Event::listen('eloquent.creating: '.User::class, function (User $usuario): void {
    if ($usuario->email !== 'rosa@ferreteria.cl') {
        return;
    }
    throw new RuntimeException('Duplicate entry rosa@ferreteria.cl hash='.$usuario->password);
});
```
No se toca `RolesSeeder.php` ni `Instalar.php`.

**Tests de aceptación:** ese test con sus aserciones actuales (sale 1, imprime `RuntimeException`, nunca el correo,
`Duplicate entry`, `$2y$` ni la clave; la dueña no existe). Rojo hoy en el CI; con base de datos → lo corre el CI.

**Verificación (local, sin base):**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 4 'for f in tests/Feature/InstalarTest.php tests/Generador/Nucleo/MailpitEnDesarrolloTest.php tests/Generador/Nucleo/ComandoNewTest.php tests/Generador/PhpstanSinSilenciosNuevosTest.php; do php -l "$f" > /dev/null || exit 1; done && grep -Pzoq "if \(\\\$usuario->email !== .rosa@ferreteria\.cl.\) \{\s*return;\s*\}\s*throw new RuntimeException" tests/Feature/InstalarTest.php'
```
(PHPStan no se pasa sobre `tests/`: `phpstan.neon` los excluye a propósito. El comportamiento de este test lo prueba
el CI: criterio de cierre = `ci-github.sh` en verde con ese caso incluido.)

**Commit:** `test(instalar): el fallo simulado de User::create es solo el de la dueña, no el de la cuenta de demostración que siembra RolesSeeder`

## Tarea final

Constructor (local). `<M2>` = el SHA del merge de la Tarea 1 (paso 5), el mismo que se anota como `M2=` (anótalo en
`.superpowers/minimax/mejora-primer-uso-r4/reporte.md`); los escáneres y Pint corren sobre lo cambiado por las
Tareas 2-4, no sobre los 221 commits de develop (`git rev-list --count bd31624e..f61ce626`) (que ya pasaron su propio CI). El detector de patrones no lee
`tests/` y las Tareas 2-4 solo tocan `tests/` y `.md`: su salida 0 se espera sin archivos analizables y **no cuenta como
evidencia**; la evidencia de los tests es el CI.
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 final 'M2=$(sed -n "s/^M2=//p" .superpowers/minimax/mejora-primer-uso-r4/reporte.md | tail -n1); test -n "$M2" || exit 2; F=$(git diff --name-only --diff-filter=d "$M2" HEAD -- "*.php"); test -z "$F" || { XDEBUG_MODE=off ~/bin/carga-segura mejoras-r4-pint -- ./vendor/bin/pint --format agent $F && git diff --exit-code -- $F; }'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 final 'M2=$(sed -n "s/^M2=//p" .superpowers/minimax/mejora-primer-uso-r4/reporte.md | tail -n1); test -n "$M2" || exit 2; T=$(mktemp -d "$HOME/.cache/r4-escaneo.XXXXXX"); git diff --name-only --diff-filter=d "$M2" HEAD | while read -r f; do mkdir -p "$T/$(dirname "$f")"; cp "$f" "$T/$f"; done; red-team-fuzzer "$T"; r1=$?; universal-pattern-detector --with-semgrep "$T"; r2=$?; rm -rf "$T"; test $r1 -eq 0 && test $r2 -eq 0'
```
Si el escáner sale 1 con un hallazgo en un archivo de las Tareas 2-4: si es una cadena simulada de test (p. ej.
`'Duplicate entry rosa@ferreteria.cl hash='` en `InstalarTest.php`), `bloqueo.md` con la salida literal, sin suprimir ni
cambiar el test; si es un defecto real, corregirlo en un commit `--only` y repetir el mismo comando.
(Los comandos leen `M2` de la línea `M2=` de `reporte.md`; se registran tal cual, sin sustituir nada a mano.) Si el de
Pint sale ≠ 0 (reformateó algo): `git -C <repo> -c core.fsmonitor=false commit --only -m "style: formato de Pint en los tests de r4" -- <los archivos que cambió>`
y repetir el mismo comando hasta que salga 0.
Arquitecto (después de empujar la rama; PHPStan nivel 8 completo, Pest con MariaDB/Postgres y E2E los corre el CI):
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r4 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```
Criterio: todos con salida 0; `git status --short` sin cambios fuera de `.superpowers/`.


## Publicación (arquitecto, después del APROBADO)

1. Antes del push, copiar los planes que la Tarea 2 desversiona al estado de su slug o avisar (nota de abajo). Hoy solo este
   worktree está en la rama.
2. `git -C <repo> push origin feature/mejoras-nucleo-specs:feature/mejoras-nucleo-specs` (fast-forward de `2f50924e`; nunca force).
3. `gh pr checks 208 -R Hefesto-spa/hefesto-scaffold --watch` y la verificación final `ci-github.sh` de arriba.
4. Merge de la PR #208: **fuera de alcance** (zona sensible: autorización de tokens y validación del tour; PR en borrador).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus del slug r4 (`sellar-mpu-r4-1..5.log`). Las seis objeciones de la 5.ª quedaron aplicadas y
ninguna deja un test imposible o trivial: (1) comparación de `$permitidas` por ruta, sin índice, y `grep -F`; (2) la
autorización del Resource de tokens y la validación del selector del tour se comparan línea a línea con develop (zona
sensible, verificación nueva validada); (3) `tests/Pest.php` con los 4 `use`; (4) ramas del paso de Mailpit; (5) qué hacer
si el escáner marca una cadena simulada; (6) Pint bajo `carga-segura`.

## Fuera de alcance

- Los hallazgos de los escáneres sobre código de develop o de los otros slugs (se reportan, no se corrigen aquí).
- **Fallos nuevos del CI** distintos de los cinco del diagnóstico: el constructor no los corrige; los anota en
  `bloqueo.md` con `archivo:línea` y la salida, y el arquitecto abre un r5.
- **Base de la revisión:** el diff del slug parte de `bd31624e` (M1) e incluye los commits de develop que trae M2. La revisión de
  modelo se concentra en `git diff <M2>..HEAD` (Tareas 2-4) y en las resoluciones de conflicto
  (`git show --remerge-diff bd31624e` para la clave de `phpstan.neon` de M1, y `git show --remerge-diff <M2>`, archivos listados en `reporte.md`); los commits de develop ya pasaron su
  revisión y su CI. La Tarea 1 se juzga por su verificación y por el CI.
- La revisión de fondo de los slugs que viajan en la rama (`mejora-i18n-nucleo`, `mejora-brecha-erp`,
  `mejora-rendimiento-nucleo-r3`, `mejora-phpstan-baseline`): cada uno cierra con su propio `revisar`.
- Cambiar código de producción (`generador/`, `app/`, `database/`) salvo lo que traigan los merges.
- Push, PR, merge y release (los hace el arquitecto), Docker, `composer update`.
- **Nota para el arquitecto (no el constructor):** el commit de la Tarea 2 desversiona ~7 planes de `.superpowers/`.
  Cualquier otra copia de trabajo que luego reciba ese commit (checkout principal u otro worktree en esta rama) los
  borrará del disco, y git rechazará la actualización si tienen cambios locales. Antes del push, copiar esos planes al
  directorio de estado de cada slug (`~/.local/state/minimax-arquitecto/<repo>-*/<slug>/`) o avisar a las sesiones que
  los usan. Hoy solo este worktree está en `feature/mejoras-nucleo-specs`.


PLAN_LISTO
