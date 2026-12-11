# Plan r3 — PR #208 (feature/mejoras-nucleo-specs) al día con develop y CI verde

Slug: `mejora-primer-uso-r3` · Repo: `/home/cesar/ai-worktrees/hefesto-mejoras` (Hefesto-spa/hefesto-scaffold)
Rama: `feature/mejoras-nucleo-specs` · PR #208 (borrador, base `develop`). Arquitecto: Opus (carril c17, 10-dic-2026).

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic) con `git fetch origin`, `gh pr view 208`, `gh run view 47673941154 --log-failed` y
`git merge-tree`:

1. **La rama local y la del PR divergieron.** Local `5ac20e13` tiene 23 commits que el PR no tiene (i18n,
   conciliación bancaria `mejora-brecha-erp`, rendimiento r3); el PR (`origin/feature/mejoras-nucleo-specs` =
   `2f50924e`, «Merge develop en feature/mejoras-nucleo-specs», 6-dic) tiene 435 commits que local no tiene (el merge
   de develop). Respecto de `origin/develop`, local va 653 detrás y 36 delante. `git merge-tree HEAD
   origin/feature/mejoras-nucleo-specs`: **un** conflicto (`CHANGELOG.md`). `git merge-tree HEAD origin/develop`
   directo: 6 conflictos (`CHANGELOG.md`, `HeadlessApiTokenResource.php`, `StepsRelationManager.php`,
   `generador/Consola/ComandoNew.php`, `phpstan.neon`, `tests/Pest.php`); por eso primero se integra la rama del PR
   (que ya resolvió la mayoría el 6-dic) y después develop.
2. **CI del PR en rojo** (run 47673941154 sobre `2f50924e`): «Pint + Pest» con 5 fallos (3129 pasan) y «CI listo»
   en rojo por arrastre. Los fallos y su causa:
   - `tests/Feature/InstalarTest.php:151-166` («si User::create falla imprime solo la clase…»): el listener
     `eloquent.creating: User` lanza para **toda** creación de `User`, y `database/seeders/RolesSeeder.php:78-84`
     crea `admin@example.com` en `testing` antes que la dueña; la excepción sale del seeder (`RolesSeeder.php:80`)
     y no del `User::create` de la dueña. Arreglo **del test**: el listener solo lanza si
     `$usuario->email === 'rosa@ferreteria.cl'`.
   - `tests/Generador/NingunCandadoUsaToContainConMensajeTest.php:185` señala
     `tests/Generador/Nucleo/MailpitEnDesarrolloTest.php:79`:
     `->not->toContain('mailpit', "mailpit no va en {$ruta}")` (el segundo argumento es otra aguja).
   - `tests/Generador/Nucleo/ComandoNewTest.php:142` espera `"puertos.app: {$puerto} u ".($puerto + 1).' ya están
     en uso'`, pero la rama cambió el mensaje en `generador/Manifiesto/PuertoLibre.php:38` a tres puertos
     (`{$app}, {$app+1} o {$app+2} ya están en uso (… y el buzón de correo el tercero)`) al agregar Mailpit. El
     test de develop quedó con el mensaje viejo: se actualiza el test al mensaje de la rama.
   - `tests/Generador/PhpstanSinSilenciosNuevosTest.php:86` (test que solo existe en la rama): `excludePaths` de
     `phpstan.neon` tiene 3 rutas que trajo develop (`presets/modulos/*/data-py/* (?)`,
     `presets/modulos/*/tests/* (?)`, `presets/modulos/comun/config`; justificadas en `phpstan.neon:45` de develop)
     y la lista permitida del test no las tiene.
   - `tests/Generador/SinNombresDeOtraEntidadTest.php:115`: 9 hallazgos, todos en planes `.superpowers/minimax/*/plan.md`
     versionados por la rama y en `docs/superpowers/specs/2026-12-01-mejora-{phpstan-baseline,primer-uso,rendimiento-nucleo}-design.md`
     (nombran el sistema de otra entidad, p. ej. `…-design.md:178`). En develop `.gitignore:54` ya ignora
     `.superpowers/` y solo versiona 2 archivos de `contrato-vectores-firma/`; la rama versiona 7 planes más.
3. **Revisión previa:** `mejora-primer-uso-r2/revision-1.md` fue de compuertas (sin modelo): tarea 4 en rojo
   (Feature con SQLite, imposible en este repo: `REGEXP_REPLACE`), la verificación final con `gh pr checks` en rojo,
   tareas 1-3 sin verde y faltan los dos escáneres. Este r3 deja la evidencia final en el CI del PR
   (`ci-github.sh`) y los escáneres en `verificar.sh … final`.
4. **Trabajo local ajeno sin commitear:** `git status` muestra 3 planes `.superpowers/minimax/*/plan.md`
   modificados (anexos de reglas). No se tocan ni se commitean.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son una integración de ramas y cinco correcciones puntuales de
  tests y documentos; no hay tres casos ni acoplamiento que resolver.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <repo>` y `env -C <repo> …`.
- TDD donde hay comportamiento: el rojo se registra primero con
  `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r3 <N> --rojo '<cmd>'`, luego el cambio y el verde sin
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
  `.superpowers/minimax/mejora-primer-uso-r3/bloqueo.md` con `archivo:línea` y la salida literal.

## Tarea 1 — Integrar la rama del PR y develop

**Pasos:**
1. `git -C <repo> fetch origin`.
1b. Antes de **cada** merge (con `<lado>` = `origin/feature/mejoras-nucleo-specs` y luego `origin/develop`):
   `test -z "$(git -C <repo> diff --name-only HEAD <lado> -- .superpowers/minimax/mejora-phpstan-baseline/plan.md .superpowers/minimax/mejora-primer-uso/plan.md .superpowers/minimax/mejora-rendimiento-nucleo/plan.md)"`.
   Si sale ≠ 0 (el lado entrante cambia o borra un plan con cambios locales ajenos), `bloqueo.md` y **no** mergear.
   Medido por el arquitecto el 10-dic: vacío para los dos lados (el merge-base `672190e6` no tiene esos planes, así que
   develop no los toca, y la rama del PR los tiene idénticos a HEAD). Si un merge aborta con «untracked working tree files
   would be overwritten» o «Your local changes … would be overwritten», `bloqueo.md` con la salida literal, sin mover ni
   borrar nada.
2. `git -C <repo> -c core.fsmonitor=false merge --no-ff origin/feature/mejoras-nucleo-specs -m "Merge de la rama del PR #208 en la local: trae el merge de develop del 6-dic"`.
   Conflicto esperado: `CHANGELOG.md` → mantener el orden del archivo del lado de develop/PR (de más reciente a
   más antigua) e insertar las entradas de la rama local bajo el mismo encabezado `## [Unreleased]` (o el que tenga
   ese lado), **sin reordenar** las existentes.
3. `git -C <repo> -c core.fsmonitor=false merge --no-ff origin/develop -m "Merge develop en feature/mejoras-nucleo-specs para publicar al día"`.
   En cada conflicto, conservar ambas partes: lo de develop (candados, policies, `phpstan.neon` con sus
   exclusiones de `presets/modulos/`) y lo de la rama (i18n, Mailpit, conciliación). En `tests/Pest.php`, la unión
   de los helpers. En `ComandoNew.php`, la unión de opciones. Si dos cambios se excluyen, `bloqueo.md`.
   Cierre de **cada** merge con conflictos (excepción a la regla de commits): `git -C <repo> add -- <archivos
   resueltos>`, `test -z "$(git -C <repo> ls-files -u)"` y `git -C <repo> -c core.fsmonitor=false commit --no-edit`.
4. Comprobar que no quedan marcas de conflicto (el SHA previo a los merges es `5ac20e13`). Anotar en
   `.superpowers/minimax/mejora-primer-uso-r3/reporte.md` los SHA de los dos merges (`<M1>`, `<M2>`) y la lista
   literal de archivos que tuvieron conflicto en cada uno (`git diff --name-only --diff-filter=U` antes de cerrarlo).
5. Siempre, tras los dos merges (develop puede cambiar el `autoload` de `composer.json` o de `packages/*/composer.json`
   sin tocar el lock, y `--no-scripts` se salta el descubrimiento de proveedores):
   `env -C <repo> ~/bin/carga-segura mejoras-r3-composer -- composer install --no-interaction --no-scripts` y después
   `env -C <repo> ~/bin/carga-segura mejoras-r3-discover -- php artisan package:discover --no-interaction`.
   Ninguno cambia el lock; `composer update` sigue prohibido. Si alguno sale ≠ 0, `bloqueo.md` con la salida literal.

**Tests de aceptación:** ninguno nuevo (integración). Regresión: los comandos de abajo.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 1 'test "$(git rev-list --count HEAD..origin/develop)" = 0 && test "$(git rev-list --count HEAD..origin/feature/mejoras-nucleo-specs)" = 0 && test -z "$(git ls-files -u)" && ! git grep -nE "^(<<<<<<<|>>>>>>>)( |$)" -- CHANGELOG.md "*.php" "*.neon" "*.json" "*.yml" "*.yaml" "*.ts" "*.js" && git diff --name-only --diff-filter=d 5ac20e13 HEAD -- "*.php" | xargs -r -n1 php -l > /dev/null'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 1 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-stan -- ./vendor/bin/phpstan analyse --no-progress --memory-limit=1G <archivos .php de app/ y generador/ que tuvieron conflicto, literales de reporte.md> && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-new -- ./vendor/bin/pest tests/Generador/Nucleo/ComandoNewTest.php --filter="dry-run" --exclude-filter="puerto explícito ocupado"'
```
(`--exclude-filter` existe en el Pest instalado, comprobado con `./vendor/bin/pest --help`: el caso del puerto ocupado
(`ComandoNewTest.php:134`) puede seguir rojo hasta la Tarea 3, que es quien lo verifica.)
(En el segundo comando el constructor sustituye el marcador por las rutas literales antes de registrarlo; pueden ser,
si el segundo merge los deja en conflicto, `app/Filament/Resources/HeadlessApiTokenResource.php`,
`app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php` y
`generador/Consola/ComandoNew.php`. **Si en ninguno de los dos merges hubo conflicto en un `.php` de `app/` o
`generador/`, el tramo de PHPStan se reemplaza por `true` y se anota en `reporte.md`. Nunca se llama a
`phpstan analyse` sin rutas** (analizaría todo el repo, prohibido en local).)

**Commit:** los dos merges (mensajes literales de arriba).

## Tarea 2 — Fuera del PR los planes versionados y los nombres de otra entidad

**Pasos:**
0. Confirmado por el arquitecto: `SinNombresDeOtraEntidadTest.php` (develop, `sinOtraEntidadVersionados`, línea ~67)
   enumera con `git ls-files`, así que desversionar los planes basta para ellos.
1. `git -C <repo> rm -r --cached --quiet -- .superpowers` y después volver a agregar **solo** los dos archivos que
   versiona develop: `git -C <repo> add -f -- .superpowers/minimax/contrato-vectores-firma/plan.md .superpowers/minimax/contrato-vectores-firma/mutar-vector.sh`
   (si existen en el árbol tras el merge). Los archivos siguen en disco: solo dejan de versionarse (`.gitignore:54`).
2. Reescribir **solo** las líneas que el test reporte, en **cualquier** documento `.md` versionado (se esperan las de
   `docs/superpowers/specs/2026-12-01-mejora-{phpstan-baseline,primer-uso,rendimiento-nucleo}-design.md`, pero los
   23 commits locales pueden sumar otras), quitando el nombre del sistema de otra entidad (p. ej. «César dio prioridad
   a otro proyecto hasta ~22:15»). Sin agregar excepciones al test. Si el test reporta código o un archivo no
   versionado: `bloqueo.md`.
3. Cierre (excepción a `--only`): `git -C <repo> add -- <specs reescritos>`; `git -C <repo> diff --cached
   --name-status` debe mostrar solo `D` bajo `.superpowers/**` y `M` en los `.md` reescritos; luego
   `git -C <repo> -c core.fsmonitor=false commit -m "<mensaje>"` **sin rutas**.

**Tests de aceptación:** `tests/Generador/SinNombresDeOtraEntidadTest.php` («ningún archivo versionado de Hefesto
nombra sistemas de otra entidad»): hoy rojo con 9 hallazgos; tras la tarea, verde.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 2 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-entidad -- ./vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 2 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-entidad -- ./vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php && test "$(git ls-files .superpowers | wc -l)" -le 2 && ! git diff --name-status HEAD~1 HEAD -- .superpowers | grep -v "^D"'
```
(El rojo se registra **antes** de los pasos 1-2; el verde, **después** del commit de la Tarea 2 (la guarda
compara `HEAD~1..HEAD`, que tiene que ser ese commit). `ComandoNewTest.php` se corre solo con `--filter`: el archivo
completo genera proyectos y tiene un fallo intermitente conocido de npm/arborist ajeno al cambio.)

**Commit:** `chore(repo): los planes de .superpowers salen del PR y los specs dejan de nombrar sistemas de otra entidad`

## Tarea 3 — Los tests del generador al día con la rama

**Pasos:**
1. `tests/Generador/Nucleo/MailpitEnDesarrolloTest.php:79`: reemplazar
   `expect((string) file_get_contents($ruta))->not->toContain('mailpit', "mailpit no va en {$ruta}");` por
   `expect(str_contains((string) file_get_contents($ruta), 'mailpit'))->toBeFalse("mailpit no va en {$ruta}");`.
2. Antes del rojo de esta tarea, anotar en `reporte.md` la salida literal de
   `git -C <repo> grep -n "ya están en uso" -- tests/Generador/Nucleo/ComandoNewTest.php` y si el paso se aplica o no.
   `tests/Generador/Nucleo/ComandoNewTest.php:142` (si tras la Tarea 1 la línea ya tiene el mensaje de tres puertos,
   no se toca y no hay rojo propio: lo dice `reporte.md`; si se aplica, registrar **antes** del cambio
   `env -C <repo> bash $S/verificar.sh mejora-primer-uso-r3 3 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-gen -- ./vendor/bin/pest tests/Generador/Nucleo/ComandoNewTest.php --filter="un puerto explícito ocupado"'`): la aserción pasa a
   `->toContain("puertos.app: {$puerto}, ".($puerto + 1).' o '.($puerto + 2).' ya están en uso')`, el mensaje real
   de `generador/Manifiesto/PuertoLibre.php:38`. No se toca `PuertoLibre.php`.
3. `tests/Generador/PhpstanSinSilenciosNuevosTest.php` (lista `$permitidas`, ~línea 70-83): agregar las tres
   rutas de `presets/modulos/` copiadas **literalmente** de la salida del rojo de este test (el diff de `toBe`), no
   de este plan (se esperan `presets/modulos/*/data-py/* (?)`, `presets/modulos/*/tests/* (?)` y
   `presets/modulos/comun/config`). Regla exacta: el test es `expect(exclusionesDelNeon())->toBe($permitidas)`
   (`PhpstanSinSilenciosNuevosTest.php:86`), así que en el diff del rojo las líneas `-` («Expected») son la `$permitidas`
   actual y las `+` («Actual») salen de `phpstan.neon`. `$permitidas` queda **idéntica a la lista Actual** (líneas `+`):
   las rutas que aparecen solo en `+` son las nuevas y se agregan copiadas literalmente, cada una con su justificación
   comprobada con `grep -n -B3 '<ruta>' phpstan.neon`. Si una ruta nueva no tiene justificación, o hay alguna línea solo
   en `-` (está en `$permitidas` y ya no en el neon), `bloqueo.md` con el diff literal y **no** se edita la lista. Con un
   comentario que remita a la justificación de `phpstan.neon` (bloque de `presets/modulos/`). No se toca
   `phpstan.neon`.

**Tests de aceptación** (los tres rojos hoy en el CI; regresión: el resto del archivo):
- `NingunCandadoUsaToContainConMensajeTest` → `$reporte === []`.
- `ComandoNewTest` › «un puerto explícito ocupado se rechaza antes de copiar…» → exit 1 y el stderr contiene el
  mensaje de tres puertos.
- `PhpstanSinSilenciosNuevosTest` › «excludePaths solo tiene las rutas permitidas» → arrays idénticos.

**Verificación:**
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 3 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-gen -- ./vendor/bin/pest tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Generador/PhpstanSinSilenciosNuevosTest.php'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 3 'XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-gen -- ./vendor/bin/pest tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Generador/PhpstanSinSilenciosNuevosTest.php tests/Generador/Nucleo/MailpitEnDesarrolloTest.php && XDEBUG_MODE=off ~/bin/carga-segura mejoras-r3-gen -- ./vendor/bin/pest tests/Generador/Nucleo/ComandoNewTest.php --filter="un puerto explícito ocupado"'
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
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 4 'for f in tests/Feature/InstalarTest.php tests/Generador/Nucleo/MailpitEnDesarrolloTest.php tests/Generador/Nucleo/ComandoNewTest.php tests/Generador/PhpstanSinSilenciosNuevosTest.php; do php -l "$f" > /dev/null || exit 1; done && grep -Pzoq "if \(\\\$usuario->email !== .rosa@ferreteria\.cl.\) \{\s*return;\s*\}\s*throw new RuntimeException" tests/Feature/InstalarTest.php'
```
(PHPStan no se pasa sobre `tests/`: `phpstan.neon` los excluye a propósito. El comportamiento de este test lo prueba
el CI: criterio de cierre = `ci-github.sh` en verde con ese caso incluido.)

**Commit:** `test(instalar): el fallo simulado de User::create es solo el de la dueña, no el de la cuenta de demostración que siembra RolesSeeder`

## Tarea final

Constructor (local). `<M2>` = el SHA del commit del segundo merge de la Tarea 1 (anótalo en
`.superpowers/minimax/mejora-primer-uso-r3/reporte.md`); los escáneres y Pint corren sobre lo cambiado por las
Tareas 2-4, no sobre los 653 commits de develop (que ya pasaron su propio CI). El detector de patrones no lee
`tests/`: su 0 no es evidencia sobre los tests (esa evidencia es el CI).
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 final 'F=$(git diff --name-only --diff-filter=d <M2> HEAD -- "*.php"); test -z "$F" || { ./vendor/bin/pint --format agent $F && git diff --exit-code -- $F; }'
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 final 'T=$(mktemp -d "$HOME/.cache/r3-escaneo.XXXXXX"); git diff --name-only --diff-filter=d <M2> HEAD | while read -r f; do mkdir -p "$T/$(dirname "$f")"; cp "$f" "$T/$f"; done; red-team-fuzzer "$T"; r1=$?; universal-pattern-detector --with-semgrep "$T"; r2=$?; rm -rf "$T"; test $r1 -eq 0 && test $r2 -eq 0'
```
(El constructor sustituye `<M2>` por el SHA literal antes de registrar.)
Arquitecto (después de empujar la rama; PHPStan nivel 8 completo, Pest con MariaDB/Postgres y E2E los corre el CI):
```bash
env -C /home/cesar/ai-worktrees/hefesto-mejoras bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mejora-primer-uso-r3 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```
Criterio: todos con salida 0; `git status --short` sin cambios fuera de `.superpowers/`.

## Fuera de alcance

- Los hallazgos de los escáneres sobre código de develop o de los otros slugs (se reportan, no se corrigen aquí).
- **Fallos nuevos del CI** distintos de los cinco del diagnóstico: el constructor no los corrige; los anota en
  `bloqueo.md` con `archivo:línea` y la salida, y el arquitecto abre un r4.
- **Base de la revisión:** el diff del slug parte de `5ac20e13` e incluye los commits de develop. La revisión de
  modelo se concentra en `git diff <M2>..HEAD` (Tareas 2-4) y en las resoluciones de conflicto
  (`git show --remerge-diff <M1>` y `<M2>`, archivos listados en `reporte.md`); los commits de develop ya pasaron su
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

## Crítica del plan (registro)

- Ronda 4 (10-dic, Opus): 1 objeción incorporada: en el diff de `toBe` la lista a copiar es la Actual (líneas `+`).

- Ronda 3 (10-dic, Opus): 5 objeciones, todas incorporadas: `--exclude-filter` del puerto ocupado en la Tarea 1
  (opción comprobada); `composer install` + `package:discover` siempre; paso 1b contra planes ajenos (medido vacío, el
  merge-base no los tiene); regla exacta para `$permitidas`; nota al arquitecto sobre el desversionado en otras copias.

- Ronda 1 (10-dic, Opus vía `sellar`): 11 objeciones, todas incorporadas: cierre de merges y del desversionado sin
  `--only` (excepción declarada); desversionar los 3 planes ajenos permitido sin tocar su contenido; verificación de
  la Tarea 1 con `ls-files -u`, `CHANGELOG.md` incluido, `--diff-filter=d` desde `5ac20e13`; sin PHPStan sobre
  `tests/` (excluidos por `phpstan.neon`); `composer install` si cambia el lock; el test de puertos no se toca si ya
  está bien; `ComandoNewTest` con `--filter`; limpieza de nombres en cualquier `.md` versionado (el test usa
  `git ls-files`, confirmado); escáneres y Pint (`--format agent`, regla del repo) sobre lo cambiado; grep de la
  guarda del listener y CI como criterio de la Tarea 4.
- Ronda 2 (10-dic, Opus): 7 objeciones, todas incorporadas: verde de la Tarea 2 después de su commit y guarda con
  `HEAD~1..HEAD`; PHPStan y `ComandoNewTest --filter=dry-run` sobre los PHP con conflicto; rutas de `excludePaths`
  copiadas de la salida del rojo; regla de parada ante fallos nuevos del CI; base de la revisión explicada
  (`<M2>..HEAD` y `--remerge-diff`); guarda del listener comprobada en orden con `grep -Pzo`; orden de
  `CHANGELOG.md` sin reordenar.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (consultas.log 14:53, 14:57, 15:01; sellar-mpu4.log; sellar-mpu5.log). Las tres objeciones de la
5.ª quedaron aplicadas y ninguna era mayor (ninguna de seguridad ni deja un test imposible o trivial):
1. PHPStan sin rutas si no hubo conflictos en `.php`: el tramo pasa a `true` con nota en `reporte.md`; nunca sin rutas.
2. Rojo de la Tarea 4: declarado que no hay `--rojo` local; rojo = run 47673941154, verde = `ci-github.sh`.
3. Línea 142 ya correcta: se anota el `grep` en `reporte.md` y, si el paso se aplica, se registra su rojo propio.

PLAN_LISTO
