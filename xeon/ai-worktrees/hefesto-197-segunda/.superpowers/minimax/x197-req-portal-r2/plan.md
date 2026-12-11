# x197-req-portal-r2: la suite Pest del PR #197 no carga (función de test redeclarada) y la rama al día con develop

Repo `Hefesto-spa/hefesto-scaffold` · worktree `/home/cesar/ai-worktrees/hefesto-197-segunda` · rama local de trabajo
`fix/req-portal-ci-colision`, creada desde `origin/feature/req-portal` (`fb7f545b`, punta del PR #197). La rama
`feature/req-portal` está sacada en otro worktree (`/home/cesar/ai-worktrees/hefesto-req-portal`), por eso se trabaja en
esta rama local; el arquitecto la publica después como avance rápido de `feature/req-portal` (sin force). Entidad
Hefesto. Zona SENSIBLE (portal con tokens de GitHub, anonimización y datos de requerimientos): el PR queda abierto con CI
verde, sin merge.

## Diagnóstico (medido el 10-dic)

1. CI del PR #197 en rojo: `gh pr view 197 -R Hefesto-spa/hefesto-scaffold --json statusCheckRollup` →
   `Pint + Pest=FAILURE`, `CI listo=FAILURE`, el resto SUCCESS (run 47675999669, headSha `fb7f545b`).
   El paso `php -d memory_limit=1G ./vendor/bin/pest` muere al CARGAR la suite, antes de correr un solo test:
   `PHP Fatal error: Cannot redeclare function consultasDelListado() (previously declared in tests/Feature/ListadosSinConsultasPorFilaTest.php:36)`
   en `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php:13`.
2. Causa: el merge de develop (`fb7f545b`) trajo `tests/Feature/ListadosSinConsultasPorFilaTest.php`, que declara la
   función global `consultasDelListado(Closure $accion): int` (línea 36); el PR declara otra función global con el mismo
   nombre, `consultasDelListado(object $test, User $u): int`, en `PortalListadoTest.php:13`, usada en las líneas 36, 38 y
   40 del mismo archivo. Las funciones de nivel superior de los archivos Pest comparten el espacio global: dos archivos
   con el mismo nombre no pueden cargarse en el mismo proceso.
3. Reproducido en local sin base de datos (la carga falla antes de conectar):
   `env APP_ENV=testing ./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`
   → exit 1 con el mismo `Cannot redeclare function consultasDelListado()`.
4. Otras funciones duplicadas en `tests/` (`git grep -hoE "^function [a-zA-Z_0-9]+" origin/feature/req-portal -- tests | sort | uniq -d`):
   `veterinariaComoTenant`, `veterinariaCrearAtencionClinica`, `veterinariaCrearPaciente`, pero están en fixtures
   (`tests/Generador/fixtures/.../ModuloTest.php(.golden)`) que la suite no carga y ya existen así en `origin/develop`:
   fuera de alcance.
5. La rama está 47 commits detrás de `origin/develop` (`git rev-list --count HEAD..origin/develop` = 47; el PR dice
   `mergeStateStatus=BEHIND`). `git merge-tree --write-tree --name-only origin/feature/req-portal origin/develop` no
   reporta conflictos; `composer.lock` y `package-lock.json` no cambian.
6. La suite completa necesita MariaDB (`phpunit.xml`), que no existe en local y el constructor no usa Docker: la suite
   y las E2E se verifican en la CI de GitHub sobre el commit publicado (lo hace el arquitecto). En local: la CARGA de la
   suite completa con `pest --list-tests` (detecta cualquier redeclaración en todo `tests/`), Pint y PHPStan.
7. Rondas anteriores: `x197-mover-humo-r3` APROBADO; la revisión cruzada final pidió CAMBIOS que ya están en
   `0b4d9cd7` (ancestro de `fb7f545b`). Nada pendiente de esas rondas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es renombrar una función auxiliar de test que choca con otra; un
  solo caso, sin acoplamiento que justifique estructura nueva.

## Reglas para el constructor (obligatorias)

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-197-segunda`, en la rama `fix/req-portal-ci-colision` (comprobar con
  `git -C <ruta> branch --show-current`). Usa `git -C <ruta>` o `env -C <ruta>`; nunca `cd`. No hagas checkout de
  otra rama ni toques el worktree `hefesto-req-portal`.
- TDD: el ROJO de la Tarea 2 se registra ANTES de cambiar el código, con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh x197-req-portal-r2 2 --rojo '<comando>'`
  ejecutado con `env -C /home/cesar/ai-worktrees/hefesto-197-segunda`. Cada verificación se registra con
  `verificar.sh x197-req-portal-r2 <N|final> '<comando>'`.
- **Prohibido** editar `verificacion.txt` a mano. Los comandos de este plan no llevan comillas simples: van a
  `verificar.sh` entre comillas simples tal cual.
- Commits en español con el mensaje LITERAL de cada tarea, sin `Co-Authored-By` ni atribución a IA:
  `git -C <ruta> -c core.fsmonitor=false commit -m "<mensaje>" --only -- <rutas>` (el `-m` SIEMPRE antes de `--`).
  El único commit sin `--only` es el de merge de la Tarea 1. Nunca `--no-verify`, `*_OMITIR`, `git stash`,
  `git add -A`, `git reset --hard`, `git rebase`, push ni PR.
- **Prohibido** Docker, inspeccionar procesos o contenedores ajenos, y exportar o pasar `CARGA_MAX*`. Lo pesado va por
  `~/bin/carga-segura <nombre> -- <comando>`. Si `carga-segura` no arranca en 15 minutos, PARA y escribe `bloqueo.md`;
  no lo rodees.
- No tocar `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml`, `vendor/` ni
  `tests/Feature/ListadosSinConsultasPorFilaTest.php` (viene de develop).
- Si un test o verificación es contradictorio o imposible, PARA y escribe
  `.superpowers/minimax/x197-req-portal-r2/bloqueo.md` con la salida exacta.

## Tarea 1: traer `origin/develop` (merge, sin rebase)

**Pasos**
1. `git -C /home/cesar/ai-worktrees/hefesto-197-segunda fetch origin develop feature/req-portal`.
2. Comprobar que la rama no quedó atrás de la remota: `git -C <ruta> merge-base --is-ancestor origin/feature/req-portal HEAD`
   (exit 0). Si sale 1 (alguien empujó a `feature/req-portal`), PARA y escribe `bloqueo.md`.
3. `git -C <ruta> merge --no-ff --no-edit origin/develop -m "Merge develop en feature/req-portal: trae la base actual para que la CI del PR #197 sea válida"`.
   El mensaje nombra la rama de destino final (`feature/req-portal`); no es un error.
   Se espera merge limpio. Si hubiera conflicto solo en `CHANGELOG.md`, conservar las dos entradas sin perder texto,
   `git -C <ruta> add CHANGELOG.md` y `git -C <ruta> -c core.fsmonitor=false commit --no-edit`. Conflicto en cualquier
   otro archivo → PARA y `bloqueo.md`. Tras ese commit de merge con conflicto, comprobar que el hook no reformateó
   código ajeno: `test -z "$(git diff --name-only HEAD^2 HEAD -- "*.php" | grep -v "^tests/Generador/Modulos/Requerimientos/" | grep -v "^presets/modulos/requerimientos/")"`;
   si sale 1, PARA y `bloqueo.md`.

**Tests de aceptación**: regresión, ninguno nuevo.

**Verificación** (`verificar.sh x197-req-portal-r2 1 '<comando>'`, cada una exit 0):
- `test "$(git rev-list --count HEAD..origin/develop)" = 0`
- `git merge-base --is-ancestor origin/develop HEAD`
- `test -z "$(git grep -hoE "^function [a-zA-Z_0-9]+" HEAD -- tests ":(exclude)tests/Generador/fixtures/**" | sort | uniq -d | grep -vx "function consultasDelListado")"`
  (ningún otro choque de funciones globales tras el merge; si sale 1, PARA y `bloqueo.md`)
- `git merge-base --is-ancestor fb7f545bd807931157474581e0bc14b24c0b3854 HEAD`

**Commit**: el de merge del paso 3.

## Tarea 2: la función auxiliar del listado del portal deja de chocar con la de develop

**Pasos**
1. ROJO (antes de tocar nada), registrar:
   `verificar.sh x197-req-portal-r2 2 --rojo '! ( ~/bin/carga-segura x197r2-carga -- env APP_ENV=testing ./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php 2>&1 | grep -q "Cannot redeclare function consultasDelListado()" )'`
   (si aparece el mensaje sale 1, que es el rojo esperado; si sale 0, el mensaje NO apareció: PARA y escribe
   `bloqueo.md` con la salida completa del comando sin el grep).
2. En `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php` renombrar la función de la línea 13
   `consultasDelListado(object $test, User $u): int` a `consultasDelListadoDelPortal(object $test, User $u): int`, y sus
   tres llamadas (líneas 36, 38 y 40). No cambiar nada más del archivo (ni firma, ni cuerpo, ni aserciones).
3. `./vendor/bin/pint tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`.

**Tests de aceptación**
- Rojo hoy: la carga conjunta de los dos archivos (paso 1) sale 1.
- Verde tras el cambio: la misma carga sale 0 y lista los tests de los dos archivos.
- Regresión de toda la suite: `pest --list-tests` sobre TODO `tests/` sale 0 (ninguna otra redeclaración tras el merge).

**Verificación** (`verificar.sh x197-req-portal-r2 2 '<comando>'`, cada una exit 0):
- `! ( ~/bin/carga-segura x197r2-carga -- env APP_ENV=testing ./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php 2>&1 | grep -q "Cannot redeclare function consultasDelListado()" )` (el MISMO comando del rojo; en verde debe salir 0 porque el mensaje ya no aparece)
- `~/bin/carga-segura x197r2-carga -- env APP_ENV=testing ./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`
- `~/bin/carga-segura x197r2-carga -- env APP_ENV=testing ./vendor/bin/pest --list-tests tests/Feature/ListadosSinConsultasPorFilaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php > .superpowers/minimax/x197-req-portal-r2/lista.txt && grep -qF "ListadosSinConsultasPorFilaTest::__pest_evaluable_it_el_listado_de_usuarios_hace_las_mismas_consultas" .superpowers/minimax/x197-req-portal-r2/lista.txt && grep -qF "PortalListadoTest::__pest_evaluable_it_el_PR_mostrado_es_el_de_la_traza" .superpowers/minimax/x197-req-portal-r2/lista.txt`
  (se busca el nombre del método que genera Pest, `Clase::__pest_evaluable_it_<descripción con _>`, comprobado el 10-dic; si `--list-tests`
  imprime otro formato, PARA y `bloqueo.md` con la salida, sin adaptar el grep, de los tests reales
  `ListadosSinConsultasPorFilaTest.php:114` y `PortalListadoTest.php:65`)
- `~/bin/carga-segura x197r2-carga-todo -- env APP_ENV=testing ./vendor/bin/pest --list-tests`
- `test "$(git grep -c "consultasDelListadoDelPortal" -- tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php)" = "tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php:4"`
- `! git grep -nE "consultasDelListado\(" -- tests/Generador`
- `./vendor/bin/pint --test tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`
- Después del commit: `test "$(git diff --name-only HEAD~1 HEAD)" = "tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php"`

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-197-segunda -c core.fsmonitor=false commit -m "test(requerimientos): la función auxiliar del listado del portal se llama consultasDelListadoDelPortal, porque develop declara otra consultasDelListado global y la suite no cargaba" --only -- tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php`

## Tarea final

Registrar con `verificar.sh x197-req-portal-r2 final '<comando>'` (cada uno exit 0):
1. `~/bin/carga-segura x197r2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
2. `./vendor/bin/pint --test` (igual que la CI, `.github/workflows/ci.yml:99`)
3. `~/bin/carga-segura x197r2-carga-todo -- env APP_ENV=testing ./vendor/bin/pest --list-tests`
4. `red-team-fuzzer .`
5. `universal-pattern-detector --with-semgrep .`
6. `test -z "$(git status --porcelain --untracked-files=no)"`

**Aceptación del objetivo (la comprueba el arquitecto):** tras publicar, `Pint + Pest=SUCCESS` y todos los checks del
PR #197 en verde (`gh pr view 197 -R Hefesto-spa/hefesto-scaffold --json statusCheckRollup`), registrado con
`verificar.sh x197-req-portal-r2 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`.
Si `Pint + Pest` falla en tests (no en la carga), el arquitecto abre `x197-req-portal-r3` con el log del run; los
fallos conocidos como inestables (`HeadlessRebuildOutboxSkipLockedTest`, `ComandoNewTest` por npm,
`ObsidianSyncRestosTest`) se reintentan una vez antes de replanificar. El constructor NO hace push.

## Fuera de alcance

- Las funciones duplicadas de los fixtures `veterinaria` (no se cargan; ya están así en develop).
- Cambiar `tests/Feature/ListadosSinConsultasPorFilaTest.php` o el contenido de los tests del portal.
- Push, PR, merge; levantar bases de datos o contenedores.

PLAN_LISTO
