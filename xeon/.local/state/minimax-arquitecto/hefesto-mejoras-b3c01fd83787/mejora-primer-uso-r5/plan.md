# Plan r5 — PR #208 (feature/mejoras-nucleo-specs) al día con develop ba97066e: marca del panel

Slug: `mejora-primer-uso-r5` · Repo: `/home/cesar/ai-worktrees/hefesto-mejoras` (Hefesto-spa/hefesto-scaffold)
Rama: `feature/mejoras-nucleo-specs` · PR #208 (base `develop`). Arquitecto: Opus (10-dic-2026).
Ronda nueva de `mejora-primer-uso-r4` (sellado y APROBADO, no se toca). **Parte de `300193b503e7ee18c5b416dad4365b7bc88e8e79`**
(= `origin/feature/mejoras-nucleo-specs`).

## Datos de cliente: no

## Diagnóstico (medido el 10-dic tras `git fetch origin`)

1. `origin/develop` = `ba97066ee5ac76536a9dd07516a0baf6e2792791` (se fija ese SHA). HEAD va 42 delante y 210 detrás.
   `git merge-base HEAD ba97066e` = `f61ce626158a9d61df99ef662441d9800709bc9e` (el M2 de r4).
2. `git merge-tree --write-tree HEAD ba97066e`: **3 conflictos**, nada más:
   - `CHANGELOG.md:8-62` del árbol fusionado: entradas nuevas arriba de «## Sin publicar» en los dos lados.
   - `app/Providers/AppServiceProvider.php:22-33`: solo imports. HEAD agrega `App\Support\PuestaEnMarcha\…` (5) y
     `App\Support\Regional\{AplicadorRegional,ResolutorRegional}`; develop agrega `App\Support\EtiquetaDelDisparadorDeFiltros`.
     Ambos lados usan sus imports en código auto-fusionado. Resolución mecánica: unión.
   - `app/Providers/Filament/AdminPanelProvider.php:75-99`: **conflicto semántico**. La rama (`300193b5:…:73`) tiene
     `->brandName(fn (): string => __('panel.marca'))`; develop (#267, `ba97066e:…AdminPanelProvider.php:80-98`) tiene una
     Closure que devuelve `PerfilInstitucion::actual()->nombre_corto` y cae a la cadena fija `'Administración'` en dos
     casos: sin perfil (`$perfil === null`) y `TenantNoConfigurado` (con `report($e)`).
3. Decisión de César (10-dic): el nombre del perfil manda si existe; el respaldo deja de ser el literal y pasa a ser
   `__('panel.marca')`. El comportamiento de #267 con perfil queda intacto (incluido `report($e)` y la evaluación por petición).
4. Traducciones existentes en la rama: `lang/es/panel.php:8` `'Administración'`, `lang/en/panel.php:8` `'Administration'`,
   `lang/pt_BR/panel.php:8` `'Administração'`. `lang/es_CL/` solo tiene `chile.php`; `config/app.php:23,25` locale `es_CL`,
   fallback `es`, así que en el idioma por omisión `__('panel.marca')` = `'Administración'` y los tests de develop
   (`tests/Feature/Sitio/PieDelSitioTest.php:35-44` y `:132-145`) siguen valiendo sin cambios.
5. `PerfilInstitucion::tenantId()` (`ba97066e:app/Models/PerfilInstitucion.php:141-154`) lanza `TenantNoConfigurado` en
   producción sin `institucion.tenant_id` **antes** de tocar caché o base (lo evalúa `claveDeCache()` como argumento de
   `Cache::rememberForever`). Por eso el caso «producción sin tenant» se prueba sin base de datos y en local.
   Los casos con perfil o «sin perfil» necesitan MariaDB (`RefreshDatabase`): los corre el CI.
6. No es zona sensible: es el texto de la marca del panel y los imports de un provider.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: una integración de ramas y el cambio de un literal por una traducción.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <repo>` y `env -C <repo> …`.
- TDD: el rojo se registra primero con `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r5 <N> --rojo '<cmd>'`,
  luego el cambio y el verde sin `--rojo`. `verificacion.txt` es de solo anexar.
- Local solo: `php -l`, PHPStan sobre los archivos tocados, Pint y tests **sin base de datos**, todo por `~/bin/carga-segura`.
  Prohibido local: suite completa, PHPStan del repo entero, E2E, `npm run build`, Docker, `composer update`, subir `CARGA_MAX*`.
  Los tests con `RefreshDatabase` (p. ej. `PieDelSitioTest.php`) los corre el CI.
- Commits: `git -C <repo> -c core.fsmonitor=false commit --only -m "<mensaje dado>" -- <rutas>`. Español, sin
  atribución a IA, sin `--no-verify`, sin `*_OMITIR`. Excepción: el merge de la Tarea 1 se cierra sin rutas.
- Nunca `git reset --hard`, rebase, force-push, push, PR ni borrar ramas. El push lo hace el arquitecto.
- Si un conflicto distinto de los 3 del diagnóstico aparece o un test es contradictorio: **para**, escribe
  `.superpowers/minimax/mejora-primer-uso-r5/bloqueo.md` con `archivo:línea` y la salida literal.

## Tarea 1 — Integrar develop ba97066e

**Pasos:**
1. `git -C <repo> fetch origin`; `git -C <repo> rev-parse HEAD` debe ser `300193b503e7ee18c5b416dad4365b7bc88e8e79`
   (o un descendiente solo si la Tarea 1 ya está en `verificacion.txt`); si no, `bloqueo.md`.
2. `git -C <repo> -c core.fsmonitor=false merge --no-ff --no-commit ba97066ee5ac76536a9dd07516a0baf6e2792791`.
   `git -C <repo> diff --name-only --diff-filter=U` debe listar exactamente los 3 del diagnóstico 2; si no,
   `git merge --abort`, `bloqueo.md` y parar. Resolución:
   - `CHANGELOG.md`: todas las entradas de los dos lados en «## Sin publicar»; las de HEAD arriba, luego las de develop
     en su orden, sin reordenar ni perder ninguna.
   - `app/Providers/AppServiceProvider.php`: la unión de los `use` de los dos lados (8 líneas), en orden alfabético
     por FQCN (`EtiquetaDelDisparadorDeFiltros` antes de `PuestaEnMarcha\…`). Nada más cambia.
   - `app/Providers/Filament/AdminPanelProvider.php`: el bloque en conflicto se resuelve con **el lado de develop
     literal** (comentario y Closure, con `'Administración'`). El cambio a traducción es la Tarea 2 (TDD).
   Luego `git -C <repo> add -- <los 3 archivos>` y `test -z "$(git -C <repo> ls-files -u)"`.
3. Antes del commit (el pre-commit pasa Pint y PHPStan sobre los `.php` staged):
   `env -C <repo> ~/bin/carga-segura mejoras-r5-composer -- composer install --no-interaction --no-scripts` y
   `env -C <repo> ~/bin/carga-segura mejoras-r5-discover -- php artisan package:discover --no-interaction`.
   Si alguno sale ≠ 0: `git merge --abort`, `bloqueo.md` y parar.
3b. Antes del commit, comprobar que el hook no reformateará archivos ajenos:
   `F=$(git -C <repo> diff --cached --name-only --diff-filter=ACMR -- '*.php'); env -C <repo> XDEBUG_MODE=off ~/bin/carga-segura mejoras-r5-pinttest -- ./vendor/bin/pint --test $F`.
   Si falla en un archivo distinto de los 3 del diagnóstico: `git merge --abort`, `bloqueo.md` con la salida literal y parar.
   Si falla solo en uno de los 3, corregir su formato (la resolución) y repetir.
4. Cierre (sin rutas): `env -C <repo> ~/bin/carga-segura mejoras-r5-commit -- git -c core.fsmonitor=false commit -m "Merge develop ba97066e en feature/mejoras-nucleo-specs para publicar al día"`.
   Si el hook lo rechaza por la resolución de uno de los 3 archivos, corregir esa resolución y reintentar una vez; si no,
   `git merge --abort`, `bloqueo.md` y parar.
5. Anotar en `.superpowers/minimax/mejora-primer-uso-r5/reporte.md` una única línea `M3=<sha completo>` y la lista
   literal de archivos con conflicto.

**Tests de aceptación:** integración, sin test nuevo. Regresión: los comandos de abajo.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 1 'test "$(git rev-list --count HEAD..ba97066ee5ac76536a9dd07516a0baf6e2792791)" = 0 && test "$(git rev-list --count HEAD..300193b503e7ee18c5b416dad4365b7bc88e8e79)" = 0 && test -z "$(git ls-files -u)" && ! git grep -nE "^(<<<<<<<|>>>>>>>|\|\|\|\|\|\|\|)( |$)" -- CHANGELOG.md "*.php" "*.neon" "*.json" "*.yml" "*.yaml" "*.ts" "*.js" && php -l app/Providers/AppServiceProvider.php >/dev/null && php -l app/Providers/Filament/AdminPanelProvider.php >/dev/null'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 1 'M3=$(sed -n "s/^M3=//p" .superpowers/minimax/mejora-primer-uso-r5/reporte.md | tail -n1); test -n "$M3" || exit 2; test "$(git show --remerge-diff --name-only --format= "$M3" | LC_ALL=C sort -u | tr "\n" " ")" = "CHANGELOG.md app/Providers/AppServiceProvider.php app/Providers/Filament/AdminPanelProvider.php " && for u in "App\\Support\\EtiquetaDelDisparadorDeFiltros;" "App\\Support\\PuestaEnMarcha\\PuestaEnMarcha;" "App\\Support\\Regional\\AplicadorRegional;" "App\\Support\\Regional\\ResolutorRegional;"; do grep -qF "use $u" app/Providers/AppServiceProvider.php || exit 1; done && grep -qF "PerfilInstitucion::actual()" app/Providers/Filament/AdminPanelProvider.php && grep -qF "report(\$e);" app/Providers/Filament/AdminPanelProvider.php && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r5-stan -- ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers/AppServiceProvider.php app/Providers/Filament/AdminPanelProvider.php'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 1 'git show ba97066ee5ac76536a9dd07516a0baf6e2792791:CHANGELOG.md | grep "^### " | while IFS= read -r h; do grep -qxF -- "$h" CHANGELOG.md || { echo "falta: $h"; exit 1; }; done && git show 300193b503e7ee18c5b416dad4365b7bc88e8e79:CHANGELOG.md | grep "^### " | while IFS= read -r h; do grep -qxF -- "$h" CHANGELOG.md || { echo "falta: $h"; exit 1; }; done && test "$(git show HEAD:CHANGELOG.md | sed -n "/^## Sin publicar/,/^## [^S]/p" | grep -m1 "^### ")" = "$(git show 300193b503e7ee18c5b416dad4365b7bc88e8e79:CHANGELOG.md | sed -n "/^## Sin publicar/,/^## [^S]/p" | grep -m1 "^### ")"'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 1 'M3=$(sed -n "s/^M3=//p" .superpowers/minimax/mejora-primer-uso-r5/reporte.md | tail -n1); test -n "$M3" || exit 2; for p in ba97066ee5ac76536a9dd07516a0baf6e2792791 300193b503e7ee18c5b416dad4365b7bc88e8e79; do n=$(git diff --numstat "$p" "$M3" -- CHANGELOG.md | awk "{print \$2}"); test "${n:-0}" = 0 || { echo "lineas perdidas desde $p: $n"; exit 1; }; done'
```
(La segunda: el merge solo cambió a mano los 3 archivos; los imports de los dos lados están; la Closure de #267 sigue.
La tercera: ningún encabezado `###` de ninguno de los dos lados se perdió en `CHANGELOG.md` y la primera entrada bajo
«## Sin publicar» es la de HEAD (orden: HEAD arriba). Se registra tras el commit del merge y antes de la Tarea 2 (lee `HEAD:`). La cuarta: desde el merge-base
`f61ce626` los dos lados solo agregan líneas a `CHANGELOG.md` (medido: 0 líneas `-` en cada lado), así que del merge a cada
padre no puede haber ninguna línea borrada (`--numstat`, columna 2): una sería una entrada o viñeta perdida.)

**Commit:** el merge del paso 4.

## Tarea 2 — La marca del panel cae a la traducción, no al literal

**Pasos:**
1. **Antes de tocar `AdminPanelProvider.php`**, crear `tests/Feature/Panel/MarcaDelPanelTest.php` (sin `RefreshDatabase`;
   no toca la base) con este contenido:
   ```php
   <?php

   declare(strict_types=1);

   use App\Exceptions\TenantNoConfigurado;
   use Filament\Facades\Filament;
   use Illuminate\Support\Facades\Exceptions;

   // Sin base de datos: en producción sin INSTITUCION_TENANT_ID, PerfilInstitucion
   // falla cerrado antes de tocar caché o base, y el panel cae a la marca traducida.
   it('en producción sin tenant el panel se llama con la marca traducida del idioma activo', function (string $idioma, string $esperado) {
       Exceptions::fake();
       config(['institucion.tenant_id' => null]);
       app()->detectEnvironment(fn () => 'production');
       app()->setLocale($idioma);

       try {
           expect(Filament::getPanel('admin')->getBrandName())->toBe($esperado)
               ->and(__('panel.marca'))->toBe($esperado);
       } finally {
           app()->detectEnvironment(fn () => 'testing');
       }

       Exceptions::assertReported(TenantNoConfigurado::class);
   })->with([
       'inglés' => ['en', 'Administration'],
       'portugués' => ['pt_BR', 'Administração'],
       'español de Chile' => ['es_CL', 'Administración'],
   ]);
   ```
2. En `tests/Feature/Sitio/PieDelSitioTest.php` (base de datos, lo corre el CI), agregar al final, sin tocar los tests
   existentes:
   ```php
   it('sin perfil, el nombre del panel es la marca traducida del idioma activo', function (string $idioma, string $esperado) {
       app()->setLocale($idioma);

       expect(Filament\Facades\Filament::getPanel('admin')->getBrandName())->toBe($esperado);
   })->with([
       'inglés' => ['en', 'Administration'],
       'portugués' => ['pt_BR', 'Administração'],
       'español de Chile' => ['es_CL', 'Administración'],
   ]);

   it('con perfil, el nombre del panel es el del perfil en cualquier idioma', function (string $idioma) {
       app()->setLocale($idioma);
       PerfilInstitucion::factory()->create(['nombre_corto' => 'Valle Claro']);

       expect(Filament\Facades\Filament::getPanel('admin')->getBrandName())->toBe('Valle Claro');
   })->with(['en', 'pt_BR', 'es_CL']);
   ```
3. Primero, en serie, la sonda de entorno (bloque de verificación, primera línea, **sin** `--rojo`): el caso
   `español de Chile` debe salir verde antes del cambio, lo que prueba que el test corre sin base. Si sale ≠ 0,
   `bloqueo.md` con la salida literal y parar; si luego se resuelve el bloqueo, repetir la sonda con la misma cadena literal
   hasta que salga 0 antes de seguir (nunca editar `verificacion.txt`). Después registrar el rojo (segunda línea). Se espera rojo **solo** en
   `inglés` y `portugués` con un fallo de aserción `'Administración'` vs. el valor esperado; copiar a `reporte.md` las
   líneas `Failed asserting` del rojo. Si el rojo es por conexión a la base u otra excepción, `bloqueo.md` y parar.
4. En `app/Providers/Filament/AdminPanelProvider.php`, dentro de la Closure de `->brandName(...)`, la forma final es
   exactamente: `return __('panel.marca');` dentro del `catch (TenantNoConfigurado $e)` (tras `report($e);`), y
   `return $perfil === null ? __('panel.marca') : $perfil->nombre_corto;` al final. Nada más cambia en el archivo
   (comentario, `try/catch`, `report($e)`). Si PHPStan nivel 8 se queja del tipo de retorno de `__()`, anteponer
   `(string) ` a las dos llamadas y nada más.
5. En `CHANGELOG.md`, como **primera** entrada bajo `## Sin publicar`, agregar exactamente:
   ```
   ### El panel sin perfil se llama con la marca traducida

   - Sin perfil de la institución (o en producción sin tenant), el panel se llama con la marca traducida
     (`panel.marca`) del idioma activo, no con el literal «Administración». Con perfil, sigue mostrando su `nombre_corto`.

   ```
6. Registrar el verde.

**Tests de aceptación:** los 3 casos de `MarcaDelPanelTest.php` (local, sin base: rojo en `en` y `pt_BR` antes del paso 4,
verde después); los 6 casos nuevos de `PieDelSitioTest.php` y los existentes de ese archivo (CI, con MariaDB/Postgres).

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 2 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r5-marca -- ./vendor/bin/pest tests/Feature/Panel/MarcaDelPanelTest.php --filter="español de Chile"'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 2 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r5-marca -- ./vendor/bin/pest tests/Feature/Panel/MarcaDelPanelTest.php'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 2 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r5-marca -- ./vendor/bin/pest tests/Feature/Panel/MarcaDelPanelTest.php && php -l tests/Feature/Sitio/PieDelSitioTest.php >/dev/null && test "$(grep -c "Administración" app/Providers/Filament/AdminPanelProvider.php)" = 0 && test "$(grep -cF "__('"'"'panel.marca'"'"')" app/Providers/Filament/AdminPanelProvider.php)" = 2 && grep -qF "PerfilInstitucion::actual()" app/Providers/Filament/AdminPanelProvider.php && grep -qF "nombre_corto" app/Providers/Filament/AdminPanelProvider.php && grep -qxF "### El panel sin perfil se llama con la marca traducida" CHANGELOG.md && grep -qF "(\`panel.marca\`)" CHANGELOG.md && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r5-stan -- ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Providers/Filament/AdminPanelProvider.php'
```

**Commit:** `fix(panel): sin perfil de la institución el panel usa la marca traducida en vez del literal «Administración»`
(rutas: `app/Providers/Filament/AdminPanelProvider.php tests/Feature/Panel/MarcaDelPanelTest.php tests/Feature/Sitio/PieDelSitioTest.php CHANGELOG.md`).

## Tarea final

Constructor (local), sobre lo cambiado desde `M3`:
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 final 'M3=$(sed -n "s/^M3=//p" .superpowers/minimax/mejora-primer-uso-r5/reporte.md | tail -n1); test -n "$M3" || exit 2; F=$(git diff --name-only --diff-filter=d "$M3" HEAD -- "*.php"); test -z "$F" || { XDEBUG_MODE=off ~/bin/carga-segura mejoras-r5-pint -- ./vendor/bin/pint --format agent $F && git diff --exit-code -- $F; }'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 final 'M3=$(sed -n "s/^M3=//p" .superpowers/minimax/mejora-primer-uso-r5/reporte.md | tail -n1); test -n "$M3" || exit 2; T=$(mktemp -d "$HOME/.cache/r5-escaneo.XXXXXX"); git diff --name-only --diff-filter=d "$M3" HEAD | while read -r f; do mkdir -p "$T/$(dirname "$f")"; cp "$f" "$T/$f"; done; red-team-fuzzer --todo "$T"; r1=$?; universal-pattern-detector --with-semgrep --todo "$T" 2>&1 | tee -a .superpowers/minimax/mejora-primer-uso-r5/reporte.md; r2=${PIPESTATUS[0]}; rm -rf "$T"; test $r1 -eq 0 && test $r2 -eq 0'
```
Ambos escáneres aceptan `--todo` (comprobado con `--help` por el arquitecto: «analizar el repo completo, no solo el
diff»). Su salida 1 = hallazgo alto (CLAUDE.md global); la del detector además queda en `reporte.md` para que el
arquitecto la lea (excluye `tests/`: con este diff solo mira los `.php` de `app/`).
Si Pint reformatea algo: `commit --only -m "style: formato de Pint en r5" -- <archivos>` y repetir hasta salida 0.
Arquitecto (después de empujar; PHPStan nivel 8 completo, Pest con MariaDB/Postgres y E2E los corre el CI):
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r5 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```
Criterio: todos con salida 0; `git status --short` sin cambios fuera de `.superpowers/`.

## Publicación (arquitecto, después del APROBADO)

1. `git -C <repo> push origin feature/mejoras-nucleo-specs:feature/mejoras-nucleo-specs` (fast-forward; nunca force).
2. `gh pr checks 208 -R Hefesto-spa/hefesto-scaffold --watch` y `ci-github.sh`.
3. Merge autorizado por César (10-dic), con `<sha>` = el `git rev-parse HEAD` empujado en el paso 1. Antes, la PR #274
   (cargo audit) debe estar MERGED (coordinador, 10-dic): si no lo está, se espera; si al entrar deja la rama detrás de
   develop, se integra develop de nuevo (merge normal, sin conflictos esperados; si hay conflictos, rN) y se repiten CI y
   `revisar`. Solo con CI verde:
   `test "$(gh api repos/Hefesto-spa/hefesto-scaffold/compare/develop...<sha> --jq .behind_by)" = 0 && gh pr merge 208 -R Hefesto-spa/hefesto-scaffold --merge --match-head-commit <sha>`.

## Fuera de alcance

- Cambiar la Closure de #267 más allá de los dos literales (evaluación por petición, `report($e)`, `nombre_corto`).
- Agregar `lang/es_CL/panel.php` o tocar otras claves de `lang/`.
- Hallazgos de escáneres o fallos de CI sobre código de develop o de otros slugs: se anotan en `bloqueo.md`, no se corrigen.
- Revisión de fondo de los 210 commits de develop (ya pasaron su CI) y de los slugs previos de la rama (r4 aprobado):
  la revisión se concentra en `git show --remerge-diff <M3>` y `git diff <M3>..HEAD`.
- Push, PR, merge (arquitecto), Docker, `composer update`.

PLAN_LISTO
