# Plan: `scaffold propagar` + llevar al scaffold los 3 arreglos de inventario-graneros

## Diagnóstico
Hoy un sistema se genera con `./scaffold new` (`generador/Consola/ComandoNew.php`) y queda con `.scaffold-meta.json`
(`generador/Generacion/Meta.php`): `scaffold.commit` = sha del scaffold con que nació (ej. inventario-graneros
`fc7445fe…`, ferias-api `90adbec7…`, dispositivos `bf2b0fb4…`; la rama puede ser `HEAD` = detached). No hay copier ni
`.scaffold-sync`. Resultado: un arreglo hecho en el scaffold no llega a los sistemas ya generados, y al revés.
La meta del repo generado es el punto de partida (`--desde`) cuando aún no hay `.scaffold-sync`.

Los 3 arreglos de inventario-graneros (checkout `~/Dev/muni/inventario-graneros`, integrados en `716beea`) viven SOLO
allí; el scaffold (`origin/develop`) no los tiene. Hay que llevarlos primero (Tareas 1-3), genéricos y sin vocabulario de
inventario (la nomenclatura del scaffold es neutra: elemento, visita, registro):

| Arreglo | Commit en inventario | Archivos allí | Dónde va en el scaffold |
|---|---|---|---|
| `pwa.js` fuera de las entradas de Vite: el panel entero daba 500 en el build de producción | `1575319` | `vite.config.js`, `tests/Feature/EntradasDeViteTest.php` | `tools/aplicar-frontend-terreno.php` (instala el `renderHook` que pide `Vite::asset('resources/js/pwa.js')`, línea ~383-411, y NO lo declara en `vite.config.js`) |
| El auditor solo-terreno no podía iniciar sesión | `4c2a178` | `app/Filament/Pages/Auth/Ingresar.php`, `app/Http/Responses/IngresoATerreno.php`, `app/Models/User.php`, `tests/Feature/IngresoDelAuditorDeTerrenoTest.php` | `app/Filament/Pages/Auth/Ingresar.php`, `app/Http/Responses/IngresoATerreno.php`, `app/Models/User.php`, `app/Support/Roles.php`, `database/seeders/RolesSeeder.php`, test nuevo |
| El escáner mandaba siempre `elemento_id: null` | `4a2f0fc` | `resources/js/terreno/pages/Terreno/Escaner.tsx`, `Escaner.test.tsx` | `presets/terreno/archivos/resources/js/terreno/pages/Terreno/Escaner.tsx` + `Escaner.test.tsx` al lado (como `colaOffline.test.ts`) |

Para ver cada diff: `git -C ~/Dev/muni/inventario-graneros show <commit>` (solo lectura; NO modificar ese repo).

Tests: Pest. Los de `tests/Generador/**` no necesitan base de datos. Los `tests/Feature/**` usan MariaDB `sistema_test`:
en este worktree no hay stack; probar con `tools/dev/test-aislado.sh scaffold-propagar <ruta del test>` (envuelto en
`~/bin/carga-segura`) y, si no hay stack Docker del scaffold levantado, NO inventar: dejar el test escrito, correr
PHPStan, y decir en el informe que quedó sin ejecutar (lo ejecuta el CI del Xeon en el PR).
`vendor/` ya está instalado en este worktree. Todo comando pesado: `~/bin/carga-segura <nombre> -- <comando>`.
Directorios temporales de TUS tests: NUNCA `/tmp`; usar `~/ai-worktrees/_pruebas-propagar/<aleatorio>/` y borrarlo en `afterEach`/`finally`.

## Patrones de diseño (Refactoring Guru)
- **Facade**: `Propagador::propagar(Opciones): Resultado` oculta git; el comando solo traduce opciones a `Opciones` e imprime.
- **Strategy** (acotado): `Filtro` decide qué ruta entra (reglas de exclusión duras/por defecto/incluir); sustituible sin tocar el Propagador.
- **Command-Query**: `PlanDePropagacion` (consulta, sin efectos) se calcula antes de tocar disco; `Propagador` ejecuta el plan.
- Un wrapper `Git` sobre `Symfony\Component\Process\Process` (ya en vendor) con argumentos en array, nunca por shell.
No más patrones: no amerita.

## Contrato de `scaffold propagar` (Tareas 4-9)
Código nuevo en `generador/Propagacion/` (namespace `Generador\Propagacion`, PSR-4 ya mapeado a `generador/`) y
`generador/Consola/ComandoPropagar.php` registrado en `generador/Consola/Aplicacion.php` junto a `ComandoInfo`.
`declare(strict_types=1)`, PHPStan nivel 8 limpio (`./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`), Pint.

    scaffold propagar <ruta-repo> [--desde=<ref>] [--hasta=<ref>] [--scaffold=<ruta>] [--incluir=<glob>]...
                      [--excluir=<glob>]... [--base=<rama>] [--fecha=AAAAMMDD] [--worktrees=<dir>]
                      [--simular] [--push] [--pr] [--cuenta-gh=<usuario>]

- `<ruta-repo>`: repo generado (debe ser un repo git; `realpath`). El nombre del repo = `basename` de esa ruta; debe cumplir
  `^[A-Za-z0-9][A-Za-z0-9._-]*$` o se rechaza (exit 1).
- `--scaffold`: checkout del scaffold donde se calcula el diff (default: la raíz del scaffold que corre el comando, `Aplicacion::raiz()`).
- `--hasta`: default `develop`. `--desde`: default = `ref` de `<repo>/.scaffold-sync` si existe; si no, `scaffold.commit` de
  `<repo>/.scaffold-meta.json`; si no hay ninguno, error claro (exit 1). Ambas refs se resuelven en el scaffold con
  `git rev-parse --verify --end-of-options <ref>^{commit}`; una ref que empieza por `-` se rechaza antes. Si `--desde` no es
  ancestro de `--hasta` (`git merge-base --is-ancestor`) → error (exit 1) con el mensaje «--desde no es ancestro de --hasta».
- Diff: en el checkout del scaffold, `git diff --no-ext-diff --no-textconv --no-renames --full-index --binary -z --raw <desde> <hasta>`
  para listar `(estado, modo_antes, modo_después, ruta)`; luego un parche POR ARCHIVO con `git diff --no-ext-diff --no-textconv
  --no-renames --full-index --binary <desde> <hasta> -- <ruta>`. Todos los `git` llevan `-c core.fsmonitor=false`
  (los hooks del repo NO se desactivan).
- Entran solo rutas de estado `M` o `D` que EXISTEN en el árbol del repo destino (su rama base). Las de estado `A` (nuevas en el
  scaffold), las que no existen en el destino y las de modo 120000 (enlaces simbólicos) o cuya ruta real salga del repo
  (`..`, absoluta, enlace en el destino) quedan en `omitidos` con su motivo; nunca se aplican.
- Exclusión (`Filtro`), orden de decisión:
  1. DURAS (no las salta ni `--incluir`): `.env`, `.env.*`, `**/.env*`, `.git/**`, `vendor/**`, `node_modules/**`, `storage/**`,
     `auth.json`, `.scaffold-meta.json`, `.scaffold-sync`, `database/migrations/**` (no se reescriben migraciones ya corridas).
  2. POR DEFECTO (las salta un `--incluir` que las nombre): código de dominio `app/Models/**`, `app/Policies/**`, `app/Actions/**`,
     `app/Data/**`, `app/Enums/**`, `app/Jobs/**`, `app/Observers/**`, `app/Livewire/**`, `app/Http/Controllers/**`,
     `app/Http/Requests/**`, `app/Filament/Resources/**`, `app/Filament/Widgets/**`; más `database/seeders/**`,
     `database/factories/**`, `composer.lock`, `package-lock.json`, `CHANGELOG.md`, `VERSION`, `docs/**`, `graphify-out/**`,
     `.superpowers/**`, `public/build/**`.
  3. `--excluir=<glob>` (repetible) suma exclusiones DUROS. `--incluir=<glob>` (repetible): si se pasa alguno, SOLO entran las
     rutas que coincidan con alguno, y esas rutas saltan las exclusiones por defecto (no las duras).
  Glob: `*` no cruza `/`, `**` sí, `?` un carácter; implementación propia o `fnmatch` con conversión; con test.
- Si el plan queda sin entradas aplicables: imprime «Nada que propagar» y los omitidos, exit 0, NO crea rama ni worktree.
- `--simular`: imprime el plan (aplicables y omitidos con motivo) y sale 0 sin crear nada.
- Aplicación: worktree `<worktrees>/<nombre-del-repo>` (default `$HOME/ai-worktrees/scaffold-sync`; el basename del worktree
  ES el nombre del repo por la allowlist de strix-guard) con rama nueva `chore/scaffold-sync-<fecha>` (`--fecha` default hoy
  `AAAAMMDD`) creada desde `--base` (default: `develop` si existe en el repo, si no `main`; NUNCA se commitea en la base ni se
  toca `main`). `git -C <repo> worktree add -b <rama> <ruta> <base>`. Si la rama o el directorio del worktree ya existen → error
  (exit 1), no se pisa nada. El checkout principal del repo no se toca.
- Por cada archivo aplicable, en el worktree: (a) escribir en el object DB del destino los blobs `antes` y `después` del parche con
  `git hash-object -w --stdin` (contenido leído con `git show <ref>:<ruta>` del scaffold) para que `--3way` tenga las bases;
  (b) `git apply --3way` del parche de ESE archivo (entrada por stdin). Clasificación: exit 0 → `aplicado`; exit ≠ 0 y
  `git ls-files -u -- <ruta>` no vacío → `conflicto` (marcadores `<<<<<<<` en el archivo, NO se resuelven); exit ≠ 0 sin
  entradas sin fusionar → `rechazado` con el stderr resumido (el archivo queda intacto). Un archivo no bloquea a los demás.
- Después: escribe `.scaffold-sync` (JSON con `esquema: 1`, `ref` = sha completo de `--hasta`, `ref_pedida`, `desde` = sha completo,
  `aplicado_el` ISO-8601 UTC, `scaffold` = rama/nombre de la ref si es útil) en la raíz del worktree y hace UN commit en la rama:
  `git add -A -- <rutas aplicadas y en conflicto> .scaffold-sync` + `git commit --only -- <esas rutas>` con mensaje en español
  «chore: sincroniza con el scaffold <desde7>..<hasta7>» (cuerpo: conteos). SIN `Co-Authored-By` ni atribución a ninguna IA. No se
  usa `--no-verify`: si un hook del repo rechaza el commit, el comando sale 1 con el motivo del hook y deja el worktree para inspección.
- Cuerpo del PR: archivo `<worktrees>/<nombre-del-repo>.pr-body.md` (HERMANO del worktree, fuera del repo), en español:
  rango de refs, lista de `aplicados`, sección «Conflictos (resolver a mano antes de fusionar)» con cada archivo y la instrucción
  de buscar `<<<<<<<`, «Rechazados» con su motivo, conteo de omitidos, y la advertencia «no fusionar con marcadores de conflicto».
  Sin atribución a IA.
- Salida por stdout: rama, worktree, listas por categoría, ruta del cuerpo del PR y la línea EXACTA del comando de PR:
  `gh pr create --base <base> --head <rama> --title "<…>" --body-file <ruta>` (con `-R <owner/repo>` tomado del `origin` del
  destino; entender `git@github-graneros:muni-graneros/x.git`, `git@github.com:o/r.git`, `https://github.com/o/r(.git)`).
  Si hay conflictos o rechazados, el comando lleva `--draft`.
- `--push`: SOLO con esta opción se hace `git push -u origin <rama>` desde el worktree (env `GIT_SSH_COMMAND='ssh -o
  ServerAliveInterval=15'`); se niega (exit 1) si la rama fuese `main`, `master` o `develop`. Sin `--push` no se contacta ningún remoto.
- `--pr`: exige `--push` (sin él, error de uso exit 1 antes de hacer nada). Con ambos, tras el push ejecuta el comando de PR de arriba
  (el binario de `gh` sale de la variable de entorno `SCAFFOLD_GH_BIN` si existe, si no `gh`; el token: si en `.scaffold-meta.json`
  `entidad` es `muni` o `--cuenta-gh` viene dada, `GH_TOKEN` = salida de `gh auth token --user <cuenta>` (cuenta `muni-graneros` para
  muni) puesto SOLO en el entorno del proceso hijo, nunca en argv ni impreso). Nunca `gh auth switch`.
- Exit: 0 sin conflictos ni rechazados (o «nada que propagar»/`--simular`); 2 si hubo conflictos o rechazados (la rama y el commit
  existen igual); 1 error de uso o de ejecución.

## Tarea 1: el arreglo de `pwa.js` en Vite (commit `1575319` de inventario)
`tools/aplicar-frontend-terreno.php`: dentro del bloque que instala el `renderHook` de `resources/js/pwa.js` en
`AdminPanelProvider`, o justo antes, asegurar que `vite.config.js` del proyecto generado declare `'resources/js/pwa.js'`
entre las entradas (idempotente: si ya está, no se duplica; con una ancla conocida y `fwrite(STDERR…)`+`exit(1)` si falta
la ancla, igual que el resto del archivo; revisar cómo la sección 3) inserta las entradas del terreno, líneas ~158-185, y
reutilizar su ancla). Agregar `tests/Feature/EntradasDeViteTest.php` al scaffold (portar el de inventario `1575319`: toda ruta
literal pedida a Vite con `Vite::asset('…')` o `@vite(…)` en `app/` y `resources/views` es una entrada de `vite.config.js`; viaja a
los proyectos generados, verificar que no lo quite `tools/quitar-lo-del-generador.php` ni lo contamine `ElGeneradorNoViaja*Test`).
Aceptación (tests Pest, rojos antes, verdes después):
 - Un test en `tests/Generador/` que aplica el aplicador sobre un proyecto mínimo temporal (en `~/ai-worktrees/_pruebas-propagar/…`; ver
   cómo lo hacen `AnclajesDelAplicadorDeFrontendTest.php` / `ElProyectoGeneradoTraeLaAppDeTerrenoTest.php` y su helper) y comprueba que
   `vite.config.js` contiene `'resources/js/pwa.js'` exactamente una vez, también tras aplicarlo dos veces.
 - Extender, sin romper, la aserción existente `expect($panel)->toContain('resources/js/pwa.js')` del test lento con la de `vite.config.js`.
 - `tests/Feature/EntradasDeViteTest.php` pasa sobre el árbol del scaffold (sin DB si es posible; si necesita TestCase con DB, anotarlo).
Verificación: `./vendor/bin/pest tests/Generador --filter="Vite|Anclajes"`

## Tarea 2: el escáner manda el elemento elegido (commit `4a2f0fc`)
Portar el cambio de `Escaner.tsx` tal cual (estado `elementoId`, `cambiarCodigo`, `elemento_id: elementoId`, reset tras registrar,
`setElementoId(elemento.id)` al elegir en «Buscar a mano») a `presets/terreno/archivos/resources/js/terreno/pages/Terreno/Escaner.tsx`
y copiar `Escaner.test.tsx` junto a él en el preset. Antes, comprobar que el archivo del scaffold es la misma base que tenía inventario
(`git -C ~/Dev/muni/inventario-graneros show 4a2f0fc^:resources/js/terreno/pages/Terreno/Escaner.tsx` vs el del preset; si difieren,
portar la INTENCIÓN, no el diff ciego). Si el preset ya tiene un candado que lista sus tests o sus archivos, actualizarlo.
Aceptación: un test Pest en `tests/Generador/` que lee el `Escaner.tsx` del preset y exige `elemento_id: elementoId` y
la ausencia de `elemento_id: null` (candado barato, sin node); y, si hay `node_modules` en el worktree o se instala con
`~/bin/carga-segura npm-propagar -- npm ci`, ejecutar el `Escaner.test.tsx` con vitest en un proyecto generado de prueba; si no se
puede, decirlo en el informe (no inventar).
Verificación: `./vendor/bin/pest tests/Generador --filter="Escaner|Terreno"`

## Tarea 3: el auditor solo-terreno puede iniciar sesión (commit `4c2a178`)
Versión GENÉRICA, sin el nombre `auditor_terreno`:
 - `app/Support/Roles.php`: `public const string OPERADOR_TERRENO = 'operador_terreno';` documentado (cuenta que trabaja solo en la app de
   terreno: sin panel, sale a `/terreno`).
 - `database/seeders/RolesSeeder.php`: `Role::firstOrCreate` de ese rol, SIN permisos (si `NingunPermisoHuerfanoTest` o algún test que
   enumera roles falla por el rol nuevo, actualizar ese test con criterio y decirlo en el informe).
 - `app/Models/User.php`: `trabajaSoloEnTerreno(): bool` = existe la ruta `terreno.escaner` (`Route::has`, porque el scaffold base no la
   trae: la instala el preset `terreno`) Y `! canAccessPanel(Filament::getPanel('admin'))` Y `hasRole(Roles::OPERADOR_TERRENO)`;
   `homePath()` devuelve `route('terreno.escaner', absolute: false)` si es así, si no `/admin`. Conservar el resto de `User`.
 - `app/Http/Responses/IngresoATerreno.php` (como en inventario) y en `app/Filament/Pages/Auth/Ingresar.php`:
   `isUserAllowedToAccessPanel()` acepta también a quien `trabajaSoloEnTerreno()`, y `authenticate()` devuelve `IngresoATerreno` para esa
   cuenta (ignora «intended»). El resto de `Ingresar` (cookie del correo, limitadores) NO se toca. Leer el `Ingresar` del scaffold: no es
   idéntico al de inventario (allí hay `HuellaDeCuenta`); adaptar el parche a lo que hay.
 - El panel le sigue respondiendo 403 a esa cuenta.
Aceptación: `tests/Feature/IngresoDelOperadorDeTerrenoTest.php`, portado de `IngresoDelAuditorDeTerrenoTest.php` (mismos 6 casos; rol
`OPERADOR_TERRENO`; para `route('terreno.escaner')` registrar en el test una ruta de prueba con ese nombre porque el scaffold base no la trae).
Ejecutable solo con base de datos (ver arriba): si no se puede correr, PHPStan nivel 8 limpio y declararlo SIN EJECUTAR.
Verificación: `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` y, si hay stack, `tools/dev/test-aislado.sh scaffold-propagar tests/Feature/IngresoDelOperadorDeTerrenoTest.php`

## Tarea 4: `Filtro` y `Git`
`generador/Propagacion/Filtro.php` (exclusiones duras / por defecto / `--incluir` / `--excluir`, glob con `*`, `**`, `?`) y
`generador/Propagacion/Git.php` (wrapper `Process` con array de argumentos, `-c core.fsmonitor=false`, entorno limpio de
`GIT_DIR`/`GIT_WORK_TREE`/`GIT_INDEX_FILE`; método para ejecutar con stdin; `ErrorDeGit` con el stderr).
Tests `tests/Generador/Propagacion/FiltroTest.php`: `.env`, `.env.local`, `app/Models/User.php` (por defecto), `database/migrations/x.php` (dura,
incluso con `--incluir`), `vite.config.js` (entra), `--incluir=app/Models/User.php` lo deja entrar, `--incluir` restringe, `**` y `*` con `/`.
Verificación: `./vendor/bin/pest tests/Generador/Propagacion/FiltroTest.php`

## Tarea 5: `PlanDePropagacion` (diff calculado, sin efectos)
`generador/Propagacion/PlanDePropagacion.php` + constructor desde (scaffold, destino, desde, hasta, filtro): las entradas
aplicables y los omitidos con motivo (`excluido`, `nuevo-en-el-scaffold`, `no-existe-en-el-destino`, `enlace-simbolico`, `ruta-insegura`).
Resolución de refs y verificación de ancestro. Rechaza refs que empiecen por `-`.
Tests con repos git temporales (helper `tests/Generador/Propagacion/Support` o funciones al inicio del test; directorio base
`~/ai-worktrees/_pruebas-propagar/<hex>/`, `git init -b main` con `user.name`/`user.email` por `-c`, borrado en `afterEach`):
scaffold con 2 commits (modifica `vite.config.js`, modifica `app/Models/User.php`, agrega `nuevo.txt`, borra `viejo.txt`) y destino con una
copia previa; el plan lista `vite.config.js` y `viejo.txt` como aplicables, `User.php` excluido, `nuevo.txt` omitido; rutas con `..` omitidas; `--desde` no ancestro → error.
Verificación: `./vendor/bin/pest tests/Generador/Propagacion/PlanDePropagacionTest.php`

## Tarea 6: `Propagador` (worktree, `git apply --3way`, commit, `.scaffold-sync`, cuerpo del PR)
`generador/Propagacion/Propagador.php`, `Opciones.php`, `Resultado.php` según el contrato. Casos de aceptación (tests en
`tests/Generador/Propagacion/PropagadorTest.php`, con repos temporales como arriba; el destino con `origin` = un repo bare temporal):
 1. **diff limpio aplicado**: el destino no tocó la línea; tras propagar, el archivo del worktree tiene el cambio, resultado `aplicado`, exit 0, rama
    `chore/scaffold-sync-<fecha>` con 1 commit, el checkout principal del destino y su rama base intactos (`git rev-parse` igual, `git status` limpio).
 2. **conflicto detectado y no resuelto**: el destino cambió la misma línea; el archivo conserva `<<<<<<<`/`>>>>>>>` con las dos versiones, resultado `conflicto`,
    exit 2, el cuerpo del PR lo lista en la sección de conflictos y el comando de PR lleva `--draft`; un segundo archivo limpio SÍ se aplicó.
 3. **exclusiones respetadas**: `.env`, una migración existente y `app/Models/*.php` cambiados en el scaffold NO se tocan en el worktree y figuran en omitidos; con
    `--incluir=app/Models/User.php` ese sí entra.
 4. **`.scaffold-sync` actualizado**: existe en el commit, JSON válido con `ref` = sha completo de `--hasta`; una segunda corrida sin `--desde` usa ese `ref` como desde (el plan solo ve lo nuevo).
 5. **sin `--push` no hay push**: tras propagar sin `--push`, `git ls-remote origin` del destino no tiene la rama; con `--push` sí la tiene, y con `--base`/rama `main` o `develop` se niega.
 6. Rechazado: un archivo borrado en el scaffold cuyo contenido el destino cambió → `rechazado` o `conflicto` (lo que git decida), nunca silencioso ni aplicado a ciegas.
 7. Rama o worktree ya existentes → error exit 1 y nada pisado; `--simular` no crea ni rama ni worktree.
 8. Ningún archivo del plan aplicable → «Nada que propagar», sin rama.
Verificación: `./vendor/bin/pest tests/Generador/Propagacion`

## Tarea 7: `ComandoPropagar` + registro en `Aplicacion`
`generador/Consola/ComandoPropagar.php` (`#[AsCommand(name: 'propagar', …)]`, opciones y exit codes del contrato, salida en español, errores a stderr),
registrado en `Aplicacion`. `--pr` sin `--push` = exit 1. `--pr` con `SCAFFOLD_GH_BIN` apuntando a un script falso en el directorio de pruebas (que escribe sus argumentos en un archivo):
test de que se invoca `pr create` con `--base`, `--head`, `--title`, `--body-file`, que el `GH_TOKEN` NO aparece en los argumentos, y que no se hace push sin `--push`.
Test de extremo a extremo vía `bin/scaffold propagar` (patrón de `BinarioDelGeneradorTest.php`): lista el comando (`list`), `--help` documenta todas las opciones.
Verificación: `./vendor/bin/pest tests/Generador/Propagacion tests/Generador/Nucleo`

## Tarea 8: que la herramienta no viaje al proyecto generado, documentación y CHANGELOG
Comprobar con `tests/Generador/ElGeneradorNoViajaNiContaminaTest.php` y `LosTestsDelGeneradorNoViajanTest.php` (y `tools/quitar-lo-del-generador.php`) que
`generador/Propagacion/**` y `tests/Generador/Propagacion/**` no viajan al proyecto generado; corregir lo que haga falta. Documentar el uso en
`docs/PROPAGAR.md` (uso, opciones, qué se excluye y por qué, flujo recomendado: simular → propagar → revisar conflictos → `--push --pr`, y que `.scaffold-sync`
se versiona en el repo destino), enlazarlo desde `README.md` y añadir una entrada a `CHANGELOG.md` (sección «Sin publicar»/la vigente, leyendo cómo está escrito).
Aceptación: los dos candados anteriores en verde.
Verificación: `./vendor/bin/pest tests/Generador/ElGeneradorNoViajaNiContaminaTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php`

## Tarea 9: aceptación global
`./vendor/bin/pest tests/Generador --exclude-group=lento` (o el grupo que corresponda; si hay tests `lento` que tocan lo modificado, correrlos aparte con `carga-segura`),
`./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` y `./vendor/bin/pint --test` sobre los archivos tocados, en verde. `git status` sin restos
en `~/ai-worktrees/_pruebas-propagar` (el directorio queda vacío). Prueba manual con `--simular` de la herramienta real contra una COPIA de un repo
generado hecho por el propio test (NO contra `~/Dev/muni/*`: está prohibido propagar a los repos reales en esta tarea).
Verificación: `./vendor/bin/pest tests/Generador --exclude-group=lento && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`

## Fuera de alcance
- Propagar a repos reales (inventario, ferias-api, dispositivos u otros): eso viene después.
- La rama `bugfix/ejemplos-sin-forma-de-secreto-20261128` y su worktree `~/ai-worktrees/ejemplos-secretos`: no tocar, no fusionar.
- Modificar `~/Dev/muni/inventario-graneros` o cualquier repo generado; tocar `main`; tags; push/PR (los hace el arquitecto).
- Resolver conflictos automáticamente; usar `git merge-file`/`checkout --theirs/--ours` para «ayudar»; `--no-verify`; `git stash`; `reset --hard` ajeno.
- Editar `.gitleaks.toml`, strix-guard, workflows de CI, `composer.json`/lock (salvo que sea imprescindible; si lo fuera, parar y reportar).
- Usar `/tmp` en los tests propios.

PLAN_LISTO
