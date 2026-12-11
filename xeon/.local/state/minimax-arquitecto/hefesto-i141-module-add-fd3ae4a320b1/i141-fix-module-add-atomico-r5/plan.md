# Plan `i141-fix-module-add-atomico-r5`: `scaffold module add` sin seguir enlaces estáticos ni pisar un destino que cambió (PR #141, r5)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-i141-module-add`, rama `fix/i141-module-add-atomico`. La r5 parte de HEAD `2a5f7f88`, que es el commit
de la Tarea 1, con `HEAD~1 = 0b4644e4` (origin/develop cuando se abrió la rama; hoy origin/develop es `8b0321ca`, ver
Diagnóstico). El PR #141 ya está fusionado en develop: esta rama va en un PR nuevo a develop. La r5 reemplaza a la r4 y a la r3 (ninguna se construyó: HEAD sigue en
`2a5f7f88`). Los planes r1 a r4 (`.superpowers/minimax/i141-fix-module-add-atomico{,-r2,-r3,-r4}/plan.md`) no se tocan.
La r5 es la r4 con la garantía acotada por decisión del coordinador dev-8e (9-dic), tras la crítica de Copilot a la r4: solo cambian textos, docblocks, comentarios y nombres de tests; el código ejecutable y los tests son los de la r4.
Origen: `~/Dev/reports/personal/hefesto-141-revision-otra-casa/TRIAJE.md` (fila N3, F02), la orden de dev-8e (**el TOCTOU se
arregla, no queda fuera de alcance**) y la crítica de otra casa a la r3 (Gemini, agy cuenta 2,
`.superpowers/minimax/i141-fix-module-add-atomico-r3/critica-otra-casa.md`, 5 objeciones de fondo y 1 de forma) y la de
Copilot a la r4 (cuenta 3, `.superpowers/minimax/i141-fix-module-add-atomico-r4/critica-otra-casa.md`, 1 objeción de fondo).

**Objetivo y garantía.** La Tarea 2 cubre enlaces simbólicos estáticos (existentes antes de ejecutar) y carreras sobre el destino final **dentro de cada primitiva**: la lectura (`lstat` → `fopen` → `fstat`, mismo inodo), la creación (`link()`, que no pisa) y el reemplazo **desde el `lstat` propio de `reemplazar()` hasta su `rename`**. Dos ventanas sobre el destino final **no** las cierra la r5 y quedan como trabajo del plan siguiente (no como riesgo aceptado; ver `## Pendiente para el plan siguiente`): (a) en leer-modificar-escribir, entre la lectura del llamador (`RutaSegura::leer`) y el `lstat` de `reemplazar()` (`ParchearPorAncla::aplicar`, `registrarProveedores`, `Meta::agregarModulo`/`agregarOpcional` → `guardar`), y (b) en `deshacer()`, entre `sinEnlaces` y `unlink`. En las dos puede pisarse o borrarse un archivo regular ajeno puesto en ese nombre, nunca a través de un enlace. La carrera sobre directorios ancestros durante fopen, mkdir, link, rename, unlink o el rollback queda como RIESGO ACEPTADO, por decisión del coordinador dev-8e (9-dic): exige un atacante local con escritura en los directorios del proyecto, que ya puede modificar el proyecto, y un helper nativo con primitivas *at (FFI o extensión) es desproporcionado para un CLI generador.

**Zona sensible: sí** (escrituras que pueden caer fuera del proyecto, TOCTOU). **Roles (decisión de César, 10-dic: solo Claude):** arquitecto, crítico del plan y revisor: **Claude Opus**. Constructor:
**subagente Sonnet `implementador-tdd`**. MiniMax, Codex, Copilot y Gemini no intervienen en la r5. La revisión de zona
sensible la hace Claude Opus; no hay confirmación de otra casa en esta ronda.
Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Datos de cliente: no

## Diagnóstico

Estado de partida, HEAD `2a5f7f88`, con el código de la Tarea 1 ya commiteado. Las líneas citadas son de ese commit
(medidas el 10-dic con `git show 2a5f7f88:<ruta>`).

**develop avanzó** desde `0b4644e4`: `origin/develop` está en `8b0321ca` (6 commits más, medido con
`git rev-list --count 0b4644e4..origin/develop`). Ninguno toca `generador/Consola/ComandoModule.php`,
`generador/Generacion/Meta.php`, `generador/Operaciones/**` ni `tests/Generador/Importador/ModuleAddTest.php`
(`git diff --stat 0b4644e4 origin/develop -- <esas rutas>` vacío) y `git merge-tree --write-tree HEAD origin/develop` sale
limpio. Las líneas citadas siguen valiendo; la rama no se rebasa en este plan (el verde de rutas compara `HEAD~1..HEAD`).

**Qué rutas les llegan a `Meta` y a `ParchearPorAncla` en producción** (medido el 10-dic con
`git grep -nE "new Proyecto\(|Meta::(leer|agregarOpcional|agregarModulo|guardar|escribir)\(" -- generador` sobre `2a5f7f88`).
`RutaSegura::sinEnlaces` exige raíz absoluta y canónica y distinta de `/`; todos los llamadores la dan canónica:
- `ComandoAdd.php:61`: `$directorio` = `ComandoNew::absoluta($opcion)` (`Path::makeAbsolute`, `ComandoNew.php:350-353`, que
  canonicaliza) o `getcwd()` (ruta física, sin `.`, `..` ni `/` final). Llega a `Meta::leer` (`:74`), `new Proyecto(destino:)`
  (`:125`) y `Meta::agregarOpcional` (`:140`).
- `ComandoInfo.php:28`: igual → `Meta::leer` (`:30`).
- `ComandoModule.php:209`: `ComandoNew::absoluta` → `Meta::leer` (`:210`), `Meta::agregarModulo` (`:333`) y
  `new Proyecto(destino:)` en `proyectoDesdeMeta` (`:529`, llamado en `:295` con ese `$proyecto`).
- `ComandoNew.php:179`: `Path::join($destinoPadre, slug)` (canónico), con `$destinoPadre` = `self::absoluta(...)` (`:176`) o
  `dirname($this->aplicacion->raiz())`, cuya raíz es `dirname(__DIR__)` de `bin/scaffold:8` (ruta real). Llega a
  `new Proyecto` (`:196`) y `Meta::escribir` (`:244`).
- `ComandoUpgrade.php:498-505`: `realpath()` → `Meta::leer` (`:208`).
- `Resumen.php:28`: `Proyecto` ficticio en `sys_get_temp_dir().'/scaffold-resumen'`; solo describe operaciones, no aplica
  ningún parche ni guarda meta.
- `Meta::guardar` recibe `$directorio.'/'.ARCHIVO` y usa `dirname()` como raíz: el mismo `$directorio` canónico.
Único caso no canónico: la raíz `/` (`scaffold info`/`add` desde `/`, o `--proyecto=/`). Lo rechaza `sinEnlaces` y ahora los
mensajes de `Meta::leer` y `ParchearPorAncla::leer` lo nombran («o la ruta del proyecto no es válida»). No hace falta
normalizar ningún llamador: no se agregan rutas.

### Lo que ya decía la r3 (sigue vigente)

- **Escrituras que siguen enlaces.** La comprobación de enlaces de `agregar()` corre en `generador/Consola/ComandoModule.php:305-307`
  y las escrituras después, por ruta, con `file_put_contents`, que sigue enlaces:
  - copias: `@file_put_contents($absoluto, …)` en `:318`;
  - proveedores: `registrarProveedores()`, `:418`;
  - parches: `ParchearPorAncla::aplicar()`, `generador/Operaciones/ParchearPorAncla.php:45`;
  - meta: `Meta::guardar()`, `generador/Generacion/Meta.php:120`, llamada desde `agregarModulo` (`:113`);
  - restauración: `deshacer()`, `ComandoModule.php:444`.
- **El paso 6 no se puede probar entero por la CLI**: ningún emisor genera un `ServiceProvider` y `Compilador::diferencias()`
  (`generador/Importador/Compilador.php:198-202`) rechaza lo que el IR no emite, así que un módulo con proveedor no pasa
  `module verify` (`ComandoModule.php:200-203`). Por eso el paso 6 (`:309-341`) se extrae a `escribirConDiario()` y el orden
  pasa a copias → parches → proveedores → meta (hoy los proveedores van antes que los parches, `:322-330`).
- **Primitivas de PHP.** `fopen($ruta, 'x')` es `O_CREAT|O_EXCL`: falla con `EEXIST` si ya hay algo con ese nombre, enlace
  colgante incluido, y no lo sigue. `rename()` en el mismo sistema de archivos es `rename(2)`: si el destino es un enlace,
  reemplaza el enlace. `link()` es `link(2)`: falla con `EEXIST` si el nombre nuevo ya existe (archivo, enlace o colgante) y no lo
  sigue. PHP no tiene `O_NOFOLLOW`, `O_NONBLOCK` ni `O_DIRECTORY` en `fopen`, ni `openat`/`renameat`/`linkat`; `dio` no está en el
  runtime. Los directorios intermedios se resuelven por nombre en cada llamada. `tempnam()` queda descartado (cae a
  `sys_get_temp_dir()` y el `rename` dejaría de ser atómico).
- La caché de `stat` de PHP guarda `is_link`/`lstat`: cada comprobación llama antes a `clearstatcache()`. Sin `@phpstan-impure`
  en las comprobaciones que leen el disco, PHPStan da `booleanAnd.rightAlwaysTrue` en la segunda llamada; la anotación es
  verdadera y no es una supresión.
- PHPUnit sale con 2 si hay tests en *error* (excepciones) y con 1 si solo hay fallos de aserción: el rojo no mira el código de
  salida, exige el conteo exacto y rechaza los patrones de infraestructura.

### Corrección de la r3 (objeción 6 de Gemini)

- La r3 decía que `:288-293` «lee `bootstrap/providers.php` siempre». **Es inexacto**: con `$proveedores === []` solo corre el
  `is_file()` de `:289` (que sigue el enlace para el `stat`, sin leer contenido); el `file_get_contents` de `:290` está dentro del
  callback de `array_filter`, que no corre sobre un arreglo vacío, y el de `:292` está detrás de `$proveedoresNuevos !== []`. La
  r5 mantiene la comprobación de `bootstrap/providers.php` siempre (el dataset del test de enlaces lo exige) por conservadora:
  un enlace ahí no es de un proyecto sano. Además, con proveedores, el archivo se lee **una sola vez** y con `RutaSegura::leer`.

### Lo que encontró Gemini y se comprobó (cada punto con su rojo medido en la copia aparte)

1. **`deshacer()` no recibe la raíz** (`:433`, `:444`, `:451-466`): restaura, borra y quita directorios por nombre, sin mirar los
   directorios intermedios. Medido: el test «deshacer con la raíz del proyecto…» sobre el código de HEAD termina en
   `ErrorException: file_get_contents(/tmp/externo-dir-…/creado.php): Failed to open stream`: **el `deshacer()` actual borró un
   archivo del directorio externo** a través de `enlazado/` y escribió `original` en el `app.php` externo.
2. **`$creados[]` se apila antes de escribir** (`:317`) y `file_put_contents` pisa un archivo ajeno que aparezca entre el paso 5
   y el 6: si después algo falla, `deshacer()` lo borra (`:452-454`). **`crearDirectorio()`** (`:399-409`) usa `is_dir`, que sigue
   enlaces, y `mkdir` por nombre: crea subdirectorios dentro de un directorio externo enlazado. Medido: «escribirConDiario no
   crea directorios a través de un directorio intermedio enlazado de antemano» y «si en el destino de una copia aparece un enlace…» fallan
   sobre HEAD (método inexistente / clase inexistente). El test de escritura de la r3 cubría 3 de los 5 puntos (faltaban copias y
   restauración); la r5 cubre los cinco (para enlaces estáticos y cambios del destino final).
3. **Lecturas que siguen enlaces antes de la comprobación**:
   - `Meta::leer()` en `:210` corre antes de cualquier comprobación de enlaces; `exigirDentroDelProyecto()` recién en `:305-307`.
     Medido por la CLI: con `.scaffold-meta.json` enlazado a una meta externa que ya trae `veterinaria 1.0.0`, `module add` sale
     **0 con `"ok": true`** (y `ya_instalado`), sin rechazar el enlace.
   - `parchesDeTenant()` lee `bootstrap/app.php` y el panel con `is_file` + `file_get_contents` (`:361`) antes de la
     comprobación, y solo los mete en `$fijos` si generan parches (`:299-301`). Medido: con ambos enlazados a archivos externos
     que ya nombran el middleware, `module add` sale **0 con `"ok": true`**.
   - `bootstrap/providers.php` colgante: sale **0** (no está en `$fijos` sin proveedores, `:302-304`).
   - `.scaffold-meta.json` colgante: sale 1, pero con «no tiene .scaffold-meta.json», no con el rechazo del enlace.
   - `instantanea()` (`:386-387`), `ParchearPorAncla::aplicar/verificar` (`ParchearPorAncla.php:29-35`, `:53-56`),
     `registrarProveedores()` (`:414`) y `Meta::leer()` (`Meta.php:67-70`) leen a través del enlace. Medido: con el destino
     enlazado a contenido externo arbitrario, `aplicar` y `verificar` devuelven sin lanzar («ya aplicado» / «está una vez»),
     `Meta::agregarModulo` y `registrarProveedores` escriben en el externo; con un enlace colgante, los mensajes son otros o salta
     un `ErrorException` de `file_get_contents`.
   - El FIFO de `:290` solo se alcanza con proveedores, que por la CLI no existen hoy (ver arriba); la r5 lo cierra igual (el
     lector exige archivo regular por `lstat` antes de abrir).
   - Los tests de la Tarea 1 y de la r3 preparaban el externo con `copy($ruta, $externo)`, que le da al externo el ancla, el JSON
     y el `];` del proyecto y esconde todo lo anterior. Los tests de la r5 usan contenido arbitrario y enlaces colgantes.
4. **Defectos del `EscrituraAtomica` de la r3** (r3 `plan.md:361-416`), comprobados leyendo el código propuesto:
   - `sinEnlaces()` comparaba prefijos léxicos sin rechazar `..`: `"{$raiz}/../afuera/x.php"` pasaba y se escribía fuera.
   - Con raíz `'/'`, `rtrim('/', '/') === ''` y el `for` nunca llega a `''` (`dirname('/') === '/'`): bucle infinito.
   - Si el destino desaparecía entre el `file_exists` y el `chmod`, `fileperms()` daba `false`, `false & 0o7777 === 0` y el
     `rename` publicaba un archivo `0000`. `is_file`/`is_writable` no se revalidaban antes del `rename`: un archivo que pasaba
     a `0444` se reemplazaba igual.
5. **El test de orden de la r3 era vacuo.** Medido: con el orden antiguo (proveedores antes que parches) en la copia, los dos casos
   de la r3 («con proveedor nuevo…») **pasan** (`2 warnings`, 0 fallos); el test nuevo de la r5 con el observador **falla**
   (`1 failed`, faltan `bootstrap/app.php` y el panel en la secuencia de publicaciones).

### Alcance de la garantía (decisión dev-8e, 9-dic)

La r5 cubre enlaces simbólicos estáticos (existentes antes de ejecutar) y carreras sobre el destino final **dentro de cada primitiva**: la lectura (`lstat` → `fopen` → `fstat`, mismo inodo), la creación (`link()`, que no pisa) y el reemplazo **desde el `lstat` propio de `reemplazar()` hasta su `rename`**. Dos ventanas sobre el destino final **no** las cierra la r5 y quedan como trabajo del plan siguiente (no como riesgo aceptado; ver `## Pendiente para el plan siguiente`): (a) en leer-modificar-escribir, entre la lectura del llamador (`RutaSegura::leer`) y el `lstat` de `reemplazar()` (`ParchearPorAncla::aplicar`, `registrarProveedores`, `Meta::agregarModulo`/`agregarOpcional` → `guardar`), y (b) en `deshacer()`, entre `sinEnlaces` y `unlink`. En las dos puede pisarse o borrarse un archivo regular ajeno puesto en ese nombre, nunca a través de un enlace. La carrera sobre directorios ancestros durante fopen, mkdir, link, rename, unlink o el rollback queda como RIESGO ACEPTADO, por decisión del coordinador dev-8e (9-dic): exige un atacante local con escritura en los directorios del proyecto, que ya puede modificar el proyecto, y un helper nativo con primitivas *at (FFI o extensión) es desproporcionado para un CLI generador.
La crítica de Copilot a la r4 lo confirma: las comprobaciones de ancestros reducen la ventana pero no la cierran sin descriptores de directorio (`openat`/`linkat`/`renameat`/`unlinkat` con `O_NOFOLLOW`), que PHP no expone. Ver `## Riesgo aceptado`.

### Medición en copia aparte

`git archive 2a5f7f88` más una copia de `vendor/`, fuera del worktree y sin `.git`, sin tocar el estado de git del worktree.

- Rojo (tests de la r5, código de HEAD): `Tests:    41 failed, 25 warnings (184 assertions)`. Detalle en el paso 2.
- Verde (tests y código de la r5):
  - `ModuleAddTest.php`: `Tests:    66 warnings (373 assertions)`, exit 0 (medido en la r4; la r5 suma 2 aserciones al test de
    `RutaSegura::leer` por el FIFO obligatorio, así que se esperan 375: **no medido**, el verde solo exige los 66 tests);
  - suite de módulos (`Importador`, `ImportadorUniversal`, `Nucleo`, `AegisFactory`): `Tests:    1 failed, 900 warnings (4217 assertions)`. El único rojo es
    `MetaTest › con git en el origen…`, porque la copia no es un repositorio git; con el `.git` de la copia restaurado,
    `MetaTest.php` da `5 warnings (22 assertions)`, sin fallos;
  - suite de `new`/`add`/presets/upgrade: `InfoYAddTest`, `MetaTest`, `OperacionesDeContenidoTest`, presets e importador:
    `1 failed, 45 warnings` (el mismo `MetaTest` de git); `FrontendAstroReactTest` y `Propagacion/ComandoUpgradePropagaTest`:
    `17 warnings (143 assertions)`, exit 0;
  - PHPStan de la raíz: `[OK] No errors`;
  - `pint --test` de los 6 archivos: `passed`.
- En el worktree, cada test que arranca la app sale como *warning* por el `file_get_contents(.env)` que falta. Los conteos
  aceptan `passed` o `warnings`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón la Tarea 2? No, porque es un arreglo de causa (leer y escribir sin seguir enlaces estáticos ni pisar un destino que cambió) con un solo comportamiento
por operación y sin variantes que intercambiar en tiempo de ejecución.

- **Memento** (`instantanea()` / `deshacer()`): **Sí, en su versión mínima, ya existente** desde la Tarea 1. La r5 no cambia la
  decisión (regla citada en la r2: «Aplica Memento sólo si se cumple alguna de las 2 condiciones de aplicabilidad del sitio; si
  el caso es único o trivial, una función o una rama condicional basta»).
- **Proxy o Decorator** sobre el sistema de archivos: **No.** No hay una interfaz de sistema de archivos que envolver; los
  llamadores usan funciones de PHP. Bastan funciones estáticas.
- **Strategy** (crear o reemplazar): **No.** Cada llamador sabe qué necesita (archivo nuevo o existente); son dos funciones con
  nombre propio, no una familia intercambiable.
- **Template Method** para el paso 6: **No.** `escribirConDiario()` es una extracción de método para poder probarlo.
- **Observer** para la costura de tests (`RutaSegura::observar()`): **No.** Es un único gancho opcional (`?Closure`) para que
  los tests provoquen la carrera en un instante exacto; no hay un grupo de suscriptores ni estado que propagar (regla de
  conveniencia de Observer: «si el caso es único o trivial, una función o una rama condicional basta»).
- **Long Parameter List / Introduce Parameter Object** para los 9 parámetros de `escribirConDiario()` (`universal-pattern-detector`
  marca `LONG_PARAM_LIST`, `conveniente: true`, severidad `BAJO`): **No.** Regla de conveniencia
  (`claude-arquitecto.sh patron long-parameter-list`): «Trata Long Parameter List (bloaters) sólo cuando el síntoma se repita o
  cuando encarece el mantenimiento; aplica el tratamiento del sitio y no lo fuerces en un caso aislado». Es un método `private
  static` con un solo llamador (`agregar()`) y un test por reflexión; los parámetros vienen de fuentes distintas ya calculadas en
  `agregar()`. Un objeto parámetro sería una clase nueva para una sola llamada.

Desviación justificada de «un helper privado»: las lecturas y escrituras viven en tres clases (`ComandoModule` en `Consola`,
`ParchearPorAncla` en `Operaciones`, usada también por `scaffold new`/`add`, y `Meta` en `Generacion`). Por eso hay dos clases
`final` e `@internal` en `Operaciones` (de la que `Meta` ya depende, `Meta.php:9`): `RutaSegura` (comprobar y leer) y
`EscrituraAtomica` (crear y reemplazar).

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar, copiar o borrar cualquier `verificacion.txt` (la de la r1, r2, r3, r4, r5 o sus espejos). Solo
  los escribe `verificar.sh`.
- Si la `verificacion.txt` de la r5 tiene un bloque `### VERIFICAR inicio` sin su `fin`, no la toques: escribe `bloqueo.md` con
  la línea y PARA. La serie `i141-atomico-pest-mod` de la r1 quedó abierta. No se cierra ni se toca.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No anidar `carga-segura`. No tocar `.env`, `.github/`,
  `.githooks/` ni la skill (`/home/cesar/.claude/skills/**`).
- No se agrega `ignoreErrors`, `@phpstan-ignore*`, `treatPhpDocTypesAsCertain: false` ni baseline. `@phpstan-impure` sí, solo
  donde lo indica el plan.
- No crear `.env` para silenciar los avisos de `file_get_contents(.env)`.
- Solo se editan las rutas permitidas de la Tarea 2. No se tocan `generador/Importador/**`,
  `tests/Generador/Importador/ComandoModuleTest.php`, los emisores, `data-py/**` ni `schemas/**`.
- No cambiar la interfaz `Operacion`, la firma pública de `ParchearPorAncla`, `Meta::agregarModulo`, `Meta::leer`,
  `Meta::guardar` ni `registrarProveedores`. `deshacer` solo gana el cuarto parámetro opcional `?string $raiz = null` (los
  tests de la Tarea 1 la llaman con 3). `crearDirectorio` gana `string $raiz` como segundo parámetro.
- `Meta::escribirAegis` (`Meta.php:144`) y `Meta::agregarOpcional` (lectura de `scaffold.json`, `Meta.php:88`) no se tocan.
- Si `id -u` es 0 (root) no se corre nada de este plan: escribir `bloqueo.md` y PARAR.
- Los tests no se ajustan después de escribirlos. Si alguno no puede pasar con el código del plan, escribir `bloqueo.md` y PARAR.
- No repetir los pasos de test, rojo, código ni commit de la Tarea 1.

## Docker permitido

No.

## Hooks omitidos

Ninguno.

## Paso 0 y reanudación r5

1. Comprobar `test "$(git rev-parse HEAD)" = "$(git rev-parse 2a5f7f88)"` y que
   `git status --porcelain --untracked-files=no` sale vacío. Si no, `bloqueo.md` y PARA.
2. Tarea 1: **no** se rehace. Solo se corren sus verdes con el slug r5 (abajo), **antes** de empezar la Tarea 2, porque su
   verde de rutas compara `HEAD~1..HEAD` y solo vale sobre `2a5f7f88`.
3. Tarea 2: completa, con TDD.

## Tarea 1: re-verificación de lo ya commiteado (`2a5f7f88`)

El rojo de la Tarea 1 está en la `verificacion.txt` de la r1 (`Tests: 10 failed, 15 warnings`, `exit=2`, tests en *error*, no
infraestructura). Verdes con `1`, en este orden, cada uno con
`bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 1 '<cmd>'` y exit 0:

- `test "$(id -u)" != 0`
- `~/bin/carga-segura i141-atomico-r5-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php`
- `~/bin/carga-segura i141-atomico-r5-pest-mod -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ImportadorUniversalTest.php tests/Generador/Nucleo tests/Generador/AegisFactoryTest.php`
- `~/bin/carga-segura i141-atomico-r5-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
- `~/bin/carga-segura i141-atomico-r5-pest-new -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Nucleo/InfoYAddTest.php tests/Generador/Nucleo/MetaTest.php tests/Generador/Nucleo/OperacionesDeContenidoTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ImportadorUniversalTest.php tests/Generador/FrontendAstroReactTest.php tests/Generador/Propagacion/ComandoUpgradePropagaTest.php`
- `! grep -nE "file_put_contents\(.*\) === false" generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php`
- `grep -q "^use Throwable;" generador/Consola/ComandoModule.php`
- `grep -q "catch (Throwable \$e)" generador/Consola/ComandoModule.php`
- `vendor/bin/pint --test generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`
- `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Consola/ComandoModule.php generador/Generacion/Meta.php generador/Operaciones/ParchearPorAncla.php tests/Generador/Importador/ModuleAddTest.php "`
- `! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`

Si un verde falla, `bloqueo.md` y PARA: un arreglo sería un commit nuevo y lo decide el arquitecto.

## Tarea 2: lecturas y escrituras de `module add` sin seguir enlaces estáticos ni pisar un destino que cambió; rollback con raíz; orden probado

**Rutas permitidas:** `generador/Operaciones/RutaSegura.php` (nuevo), `generador/Operaciones/EscrituraAtomica.php` (nuevo),
`generador/Consola/ComandoModule.php`, `generador/Operaciones/ParchearPorAncla.php`, `generador/Generacion/Meta.php`,
`tests/Generador/Importador/ModuleAddTest.php`.

**Pasos**

0. Guardia anti falso rojo (verde previo; si sale distinto de 0, `bloqueo.md` y PARA):
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 2 'test "$(id -u)" != 0'`

1. Tests, en `tests/Generador/Importador/ModuleAddTest.php`. Todo en **una sola edición** (un `Edit` o un `Write`): el hook
   de Pint borra un `use` que todavía no se usa. **No** se toca `beforeEach` ni `afterEach` (una referencia a `RutaSegura` ahí
   haría fallar los 66 tests en el rojo y lo volvería inútil; cada test que usa el observador lo quita en su `finally`).

   a. En los `use` de la cabecera, en orden alfabético: después de `use Generador\Consola\ErrorDeUso;` va
      `use Generador\Generacion\ErrorDeGeneracion;`; después de `use Generador\Operaciones\ErrorDeOperacion;` va
      `use Generador\Operaciones\EscrituraAtomica;`; después de `use Generador\Operaciones\Proyecto;` va
      `use Generador\Operaciones\RutaSegura;`.

   b. En el dataset del test «un destino fijo que es un enlace hacia fuera del proyecto se rechaza sin tocar el archivo
      externo» (`:346-350`), después de `    'meta' => [Meta::ARCHIVO],`, agregar la línea:

```php
    'bootstrap/providers.php' => ['bootstrap/providers.php'],
```

   c. Al final del archivo, tras el test de `deshacer` (`:379-408`), tal cual:

```php
/** Proyecto en memoria igual al que arma proyectoParaModuleAdd() (para los parches y la meta). */
function proyectoDeOperacionesParaModuleAdd(string $dir): Proyecto
{
    return new Proyecto(origen: base_path(), destino: $dir, nombre: 'Clinica', slug: 'clinica', entidad: Entidad::Hefesto, puertoApp: 8201, puertoDb: 8202);
}

/**
 * Argumentos reales de escribirConDiario() para veterinaria con un proveedor de prueba: copias, los parches
 * de parchesDeTenant y los cuatro destinos fijos.
 *
 * @return list<mixed>
 */
function entradasDeEscrituraParaModuleAdd(string $dir): array
{
    $parches = (new ReflectionMethod(ComandoModule::class, 'parchesDeTenant'))->invoke(null, $dir, 'veterinaria', 'Veterinaria');
    $escribir = [
        'app/Modulos/Veterinaria/VeterinariaServiceProvider.php' => "<?php\n// proveedor\n",
        'app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php' => "<?php\n// middleware\n",
        'database/migrations/2026_11_26_102030_veterinaria_0001_create_mascotas_table.php' => "<?php\n// migración\n",
    ];
    $fijos = [Meta::ARCHIVO, 'bootstrap/app.php', 'app/Providers/Filament/AdminPanelProvider.php', 'bootstrap/providers.php'];

    return [$dir, $fijos, $escribir, ['App\\Modulos\\Veterinaria\\VeterinariaServiceProvider::class'], $parches, proyectoDeOperacionesParaModuleAdd($dir), 'veterinaria', '1.0.0', array_keys($escribir)];
}

/** Corre escribirConDiario() y devuelve el mensaje del ErrorDeUso, o null si no lanzó. */
function escribirConDiarioParaModuleAdd(array $entradas): ?string
{
    try {
        (new ReflectionMethod(ComandoModule::class, 'escribirConDiario'))->invoke(null, ...$entradas);
    } catch (ErrorDeUso $e) {
        return $e->getMessage();
    }

    return null;
}

it('un destino fijo enlazado a contenido externo arbitrario o colgante se rechaza antes de leerlo', function (array $enlaces, string $mensaje) {
    $externos = [];
    foreach ($enlaces as $relativa => $contenido) {
        $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
        if ($contenido !== null) {
            file_put_contents($externo, $contenido);
        }
        unlink("{$this->proyecto}/{$relativa}");
        symlink($externo, "{$this->proyecto}/{$relativa}");
        $externos[$externo] = $contenido;
    }
    gitDeModuleAdd($this->proyecto, 'add', '-A');
    gitDeModuleAdd($this->proyecto, 'commit', '-qm', 'destinos enlazados');
    $antes = huellaDelArbolParaModuleAdd($this->proyecto);

    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    clearstatcache();
    $despues = array_map(static fn (string $externo): ?string => file_exists($externo) ? (string) file_get_contents($externo) : null, array_keys($externos));
    array_map(static fn (string $externo): bool => @unlink($externo), array_keys($externos));

    expect($p->getExitCode())->toBe(1, $p->getOutput().$p->getErrorOutput())
        ->and($p->getOutput())->toBe('')
        ->and($p->getErrorOutput())->toContain("{$mensaje} es un enlace simbólico")
        ->and($despues)->toBe(array_values($externos))
        ->and(huellaDelArbolParaModuleAdd($this->proyecto))->toBe($antes)
        ->and(gitDeModuleAdd($this->proyecto, 'status', '--porcelain')->getOutput())->toBe('');
})->with([
    'meta externa que ya trae el módulo instalado' => [[Meta::ARCHIVO => '{"esquema":1,"entidad":"hefesto","modulos":{"veterinaria":{"version":"1.0.0","archivos":[]}}}'], Meta::ARCHIVO],
    'meta colgante' => [[Meta::ARCHIVO => null], Meta::ARCHIVO],
    'app.php y panel externos que ya nombran el middleware' => [[
        'bootstrap/app.php' => "<?php // App\\Modulos\\Veterinaria\\Http\\Middleware\\FijarTenantEnPostgres::class\n",
        'app/Providers/Filament/AdminPanelProvider.php' => "<?php // App\\Modulos\\Veterinaria\\Http\\Middleware\\FijarTenantEnPostgres::class\n",
    ], 'bootstrap/app.php'],
    'providers.php colgante' => [['bootstrap/providers.php' => null], 'bootstrap/providers.php'],
])->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('con proveedor nuevo, si bootstrap/providers.php o la meta no se pueden escribir, la escritura de module add deshace copias, parches y proveedores', function (string $bloqueado, string $mensaje) {
    $dir = $this->proyecto;
    $antes = huellaDelArbolParaModuleAdd($dir);
    $entradas = entradasDeEscrituraParaModuleAdd($dir);
    chmod("{$dir}/{$bloqueado}", 0o444);

    try {
        $lanzada = escribirConDiarioParaModuleAdd($entradas);
    } finally {
        chmod("{$dir}/{$bloqueado}", 0o644);
    }

    expect($lanzada)->toBeString()
        ->and((string) $lanzada)->toContain($mensaje)
        ->and((string) $lanzada)->toContain('Se deshicieron los cambios')
        ->and(huellaDelArbolParaModuleAdd($dir))->toBe($antes)
        ->and(gitDeModuleAdd($dir, 'status', '--porcelain')->getOutput())->toBe('');
})->with([
    'bootstrap/providers.php no se puede escribir (tras copias y parches)' => ['bootstrap/providers.php', 'No se pudo escribir bootstrap/providers.php.'],
    'la meta no se puede escribir (tras copias, parches y proveedores)' => [Meta::ARCHIVO, 'No se pudo escribir '.Meta::ARCHIVO.'.'],
])->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'module add exige git y permisos que root ignora');

it('escribirConDiario escribe los parches antes que bootstrap/providers.php: si providers falla, los parches ya se escribieron y se deshacen', function () {
    $dir = $this->proyecto;
    $antes = huellaDelArbolParaModuleAdd($dir);
    $entradas = entradasDeEscrituraParaModuleAdd($dir);
    $publicados = [];
    chmod("{$dir}/bootstrap/providers.php", 0o444);

    try {
        RutaSegura::observar(function (string $momento, string $ruta) use (&$publicados, $dir): void {
            if ($momento === 'publicado') {
                $publicados[] = substr($ruta, strlen($dir) + 1);
            }
        });
        $lanzada = escribirConDiarioParaModuleAdd($entradas);
    } finally {
        chmod("{$dir}/bootstrap/providers.php", 0o644);
        RutaSegura::observar(null);
    }

    expect((string) $lanzada)->toContain('No se pudo escribir bootstrap/providers.php.')
        ->and((string) $lanzada)->toContain('Se deshicieron los cambios')
        ->and($publicados)->toBe([
            ...array_keys($entradas[2]),
            'bootstrap/app.php',
            'app/Providers/Filament/AdminPanelProvider.php',
            'bootstrap/app.php',
            'app/Providers/Filament/AdminPanelProvider.php',
        ])
        ->and(huellaDelArbolParaModuleAdd($dir))->toBe($antes);
})->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'module add exige git y permisos que root ignora');

it('si en el destino de una copia aparece un enlace justo antes de publicarla, escribirConDiario no lo pisa ni lo borra al deshacer', function () {
    $dir = $this->proyecto;
    $entradas = entradasDeEscrituraParaModuleAdd($dir);
    $primera = (string) array_key_first($entradas[2]);
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    file_put_contents($externo, 'ajeno');
    $antes = huellaDelArbolParaModuleAdd($dir);
    RutaSegura::observar(function (string $momento, string $ruta) use ($dir, $primera, $externo): void {
        if ($momento === 'antes-de-publicar' && $ruta === "{$dir}/{$primera}") {
            symlink($externo, $ruta);
        }
    });

    try {
        $lanzada = escribirConDiarioParaModuleAdd($entradas);
    } finally {
        RutaSegura::observar(null);
    }
    $externoDespues = (string) file_get_contents($externo);
    $sigueSiendoEnlace = is_link("{$dir}/{$primera}");
    unlink($externo);
    $esperada = [...$antes, 'app/Modulos' => 'dir', 'app/Modulos/Veterinaria' => 'dir', $primera => 'enlace'];
    ksort($esperada);

    expect((string) $lanzada)->toContain("No se pudo escribir {$primera}.")
        ->and((string) $lanzada)->toContain("{$dir}/app/Modulos/Veterinaria")
        ->and($sigueSiendoEnlace)->toBeTrue()
        ->and($externoDespues)->toBe('ajeno')
        ->and(huellaDelArbolParaModuleAdd($dir))->toBe($esperada);
});

it('escribirConDiario no crea directorios a través de un directorio intermedio enlazado de antemano', function () {
    $dir = $this->proyecto;
    $externo = sys_get_temp_dir().'/externo-dir-'.bin2hex(random_bytes(4));
    mkdir($externo);
    symlink($externo, "{$dir}/app/Modulos");
    $entradas = entradasDeEscrituraParaModuleAdd($dir);

    try {
        $lanzada = escribirConDiarioParaModuleAdd($entradas);
    } finally {
        $enElExterno = scandir($externo);
        unlink("{$dir}/app/Modulos");
        (new Filesystem)->remove($externo);
    }

    expect((string) $lanzada)->toContain("No creo el directorio {$dir}/app/Modulos/Veterinaria")
        ->and($enElExterno)->toBe(['.', '..']);
});

it('parche, verificación, meta y proveedores no leen ni escriben a través de un enlace que apareció después de la comprobación', function (string $relativa, Closure $operar, string $excepcion, string $mensaje, string $arbitrario, bool $conContenido) {
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    $contenidoExterno = $conContenido ? $arbitrario : null;
    if ($contenidoExterno !== null) {
        file_put_contents($externo, $contenidoExterno);
    }
    $ruta = "{$this->proyecto}/{$relativa}";
    unlink($ruta);
    symlink($externo, $ruta);
    $lanzada = null;

    try {
        $operar($this->proyecto);
    } catch (Throwable $e) {
        $lanzada = $e;
    }
    clearstatcache();
    $externoDespues = file_exists($externo) ? (string) file_get_contents($externo) : null;
    $sigueSiendoEnlace = is_link($ruta);
    @unlink($externo);

    expect($lanzada)->toBeInstanceOf($excepcion)
        ->and($lanzada?->getMessage())->toBe($mensaje)
        ->and($externoDespues)->toBe($contenidoExterno)
        ->and($sigueSiendoEnlace)->toBeTrue();
})->with([
    'parche por ancla' => ['bootstrap/app.php', fn (string $dir) => (new ParchearPorAncla('bootstrap/app.php', '->withMiddleware(function (Middleware $middleware) {', "\n        // nuevo\n"))->aplicar(proyectoDeOperacionesParaModuleAdd($dir)), ErrorDeOperacion::class, 'bootstrap/app.php es un enlace simbólico, no es un archivo regular, cambió mientras se leía o la ruta del proyecto no es válida: no lo sigo.', "ajeno\n        // nuevo\n"],
    'verificación del parche' => ['bootstrap/app.php', fn (string $dir) => (new ParchearPorAncla('bootstrap/app.php', '->withMiddleware(function (Middleware $middleware) {', "\n        // nuevo\n"))->verificar(proyectoDeOperacionesParaModuleAdd($dir)), ErrorDeOperacion::class, 'bootstrap/app.php es un enlace simbólico, no es un archivo regular, cambió mientras se leía o la ruta del proyecto no es válida: no lo sigo.', "ajeno\n        // nuevo\n"],
    'meta' => [Meta::ARCHIVO, fn (string $dir) => Meta::agregarModulo($dir, 'veterinaria', '1.0.0', []), ErrorDeGeneracion::class, Meta::ARCHIVO.' es un enlace simbólico, no es un archivo regular, cambió mientras se leía o la ruta del proyecto no es válida: no lo sigo.', '{"esquema":1,"entidad":"hefesto","modulos":{}}'],
    'proveedores' => ['bootstrap/providers.php', fn (string $dir) => (new ReflectionMethod(ComandoModule::class, 'registrarProveedores'))->invoke(null, "{$dir}/bootstrap/providers.php", ['App\\Modulos\\X\\XServiceProvider::class']), ErrorDeUso::class, 'No se pudo leer bootstrap/providers.php sin seguir enlaces.', "<?php\n\nreturn [\n];\n"],
])->with([
    'externo con contenido arbitrario' => [true],
    'enlace colgante' => [false],
]);

it('EscrituraAtomica::crear no pisa lo que ya hay en el destino', function (string $tipo) {
    $dir = $this->proyecto;
    $ruta = "{$dir}/app/Nuevo.php";
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    if ($tipo === 'enlace a un externo') {
        file_put_contents($externo, 'ajeno');
    }
    if (str_starts_with($tipo, 'enlace')) {
        symlink($externo, $ruta);
    } else {
        file_put_contents($ruta, 'mío');
        chmod($ruta, $tipo === 'archivo de solo lectura' ? 0o444 : 0o644);
    }

    $creado = EscrituraAtomica::crear($ruta, "nuevo\n", $dir);
    clearstatcache();
    $queda = is_link($ruta) ? 'enlace' : (string) file_get_contents($ruta);
    $externoDespues = file_exists($externo) ? (string) file_get_contents($externo) : null;
    @unlink($externo);

    expect($creado)->toBeFalse()
        ->and($queda)->toBe(str_starts_with($tipo, 'enlace') ? 'enlace' : 'mío')
        ->and($externoDespues)->toBe($tipo === 'enlace a un externo' ? 'ajeno' : null)
        ->and(glob("{$dir}/app/.*.tmp"))->toBe([]);
})->with(['enlace a un externo', 'enlace colgante', 'archivo de solo lectura', 'archivo ajeno']);

it('reemplazar: si el destino pasa a ser un enlace después de la revalidación, rename reemplaza el enlace y no escribe fuera', function () {
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    file_put_contents($externo, 'ajeno');
    $ruta = "{$this->proyecto}/bootstrap/app.php";
    RutaSegura::observar(function (string $momento, string $destino) use ($ruta, $externo): void {
        if ($momento === 'antes-de-publicar' && $destino === $ruta) {
            unlink($destino);
            symlink($externo, $destino);
        }
    });

    try {
        $escrito = EscrituraAtomica::reemplazar($ruta, "nuevo\n", $this->proyecto);
    } finally {
        RutaSegura::observar(null);
    }
    $externoDespues = (string) file_get_contents($externo);
    unlink($externo);

    expect($escrito)->toBeTrue()
        ->and($externoDespues)->toBe('ajeno')
        ->and(is_link($ruta))->toBeFalse()
        ->and(file_get_contents($ruta))->toBe("nuevo\n")
        ->and(glob("{$this->proyecto}/bootstrap/.*.tmp"))->toBe([]);
});

it('reemplazar no publica si el destino cambió mientras se escribía el temporal', function (Closure $cambiar, ?string $queda) {
    $dir = $this->proyecto;
    $ruta = "{$dir}/bootstrap/app.php";
    $original = (string) file_get_contents($ruta);
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    file_put_contents($externo, 'ajeno');
    RutaSegura::observar(function (string $momento, string $destino) use ($ruta, $externo, $cambiar): void {
        if ($momento === 'antes-de-revalidar' && $destino === $ruta) {
            $cambiar($ruta, $externo);
        }
    });

    try {
        $escrito = EscrituraAtomica::reemplazar($ruta, "nuevo\n", $dir);
    } finally {
        RutaSegura::observar(null);
    }
    clearstatcache();
    $estado = is_link($ruta) ? 'enlace' : (file_exists($ruta) ? (string) file_get_contents($ruta) : 'ausente');
    $externoDespues = (string) file_get_contents($externo);
    unlink($externo);

    expect($escrito)->toBeFalse()
        ->and($estado)->toBe($queda ?? $original)
        ->and($externoDespues)->toBe('ajeno')
        ->and(glob("{$dir}/bootstrap/.*.tmp"))->toBe([]);
})->with([
    'pasó a ser un enlace' => [function (string $ruta, string $externo): void {
        unlink($ruta);
        symlink($externo, $ruta);
    }, 'enlace'],
    'pasó a solo lectura' => [fn (string $ruta) => chmod($ruta, 0o444), null],
    'desapareció' => [fn (string $ruta) => unlink($ruta), 'ausente'],
    'otro archivo ocupó su lugar' => [function (string $ruta): void {
        file_put_contents("{$ruta}.otro", 'otro');
        rename("{$ruta}.otro", $ruta);
    }, 'otro'],
])->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'permisos que root ignora');

it('EscrituraAtomica conserva los permisos, no deja temporales y no crea dentro de un directorio intermedio enlazado de antemano', function () {
    $dir = $this->proyecto;
    chmod("{$dir}/bootstrap/app.php", 0o751);
    $escrito = EscrituraAtomica::reemplazar("{$dir}/bootstrap/app.php", "x\n", $dir);
    clearstatcache();
    $permisos = fileperms("{$dir}/bootstrap/app.php") & 0o7777;
    $externo = sys_get_temp_dir().'/externo-dir-'.bin2hex(random_bytes(4));
    mkdir($externo);
    symlink($externo, "{$dir}/app/Enlazado");
    $fuera = EscrituraAtomica::crear("{$dir}/app/Enlazado/A.php", "y\n", $dir);
    $enElExterno = scandir($externo);
    unlink("{$dir}/app/Enlazado");
    rmdir($externo);

    expect($escrito)->toBeTrue()
        ->and($permisos)->toBe(0o751)
        ->and(file_get_contents("{$dir}/bootstrap/app.php"))->toBe("x\n")
        ->and(glob("{$dir}/bootstrap/.*.tmp"))->toBe([])
        ->and($fuera)->toBeFalse()
        ->and($enElExterno)->toBe(['.', '..']);
});

it('EscrituraAtomica y RutaSegura rechazan rutas no canónicas, fuera de la raíz o con raíz vacía o «/»', function (string $ruta, string $raiz) {
    $dir = $this->proyecto;
    $fuera = dirname($dir).'/afuera-'.basename($dir).'.php';
    $ruta = str_replace(['{dir}', '{fuera}'], [$dir, basename($fuera)], $ruta);
    $raiz = str_replace('{dir}', $dir, $raiz);
    $original = (string) file_get_contents("{$dir}/bootstrap/app.php");

    expect(RutaSegura::sinEnlaces($ruta, $raiz))->toBeFalse()
        ->and(RutaSegura::leer($ruta, $raiz))->toBeNull()
        ->and(EscrituraAtomica::reemplazar($ruta, "x\n", $raiz))->toBeFalse()
        ->and(EscrituraAtomica::crear($ruta.'.nuevo', "x\n", $raiz))->toBeFalse()
        ->and(file_get_contents("{$dir}/bootstrap/app.php"))->toBe($original)
        ->and(file_exists("{$fuera}.nuevo"))->toBeFalse()
        ->and(file_exists(base_path('bootstrap/app.php.nuevo')))->toBeFalse();
})->with([
    'ruta relativa' => ['bootstrap/app.php', '{dir}'],
    'ruta con «..» que sale de la raíz' => ['{dir}/bootstrap/../../{fuera}', '{dir}'],
    'ruta con «.»' => ['{dir}/./bootstrap/app.php', '{dir}'],
    'ruta con un componente vacío' => ['{dir}//bootstrap/app.php', '{dir}'],
    'ruta fuera de la raíz' => ['{dir}/bootstrap/app.php', '{dir}/app'],
    'la ruta es la raíz' => ['{dir}', '{dir}'],
    'raíz vacía' => ['{dir}/bootstrap/app.php', ''],
    'raíz «/»' => ['{dir}/bootstrap/app.php', '/'],
    'raíz relativa' => ['{dir}/bootstrap/app.php', 'tmp'],
    'raíz con «..»' => ['{dir}/bootstrap/app.php', '{dir}/bootstrap/..'],
    'raíz con barra final' => ['{dir}/bootstrap/app.php', '{dir}/'],
]);

it('RutaSegura::leer solo devuelve un archivo regular sin enlaces, y nada si lo cambian por un enlace entre el lstat y el fopen', function () {
    $dir = $this->proyecto;
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    file_put_contents($externo, 'secreto');
    $externoDir = "{$externo}-dir";
    mkdir($externoDir);
    file_put_contents("{$externoDir}/a.txt", 'secreto');
    symlink($externo, "{$dir}/enlace.txt");
    symlink("{$externo}-no-existe", "{$dir}/colgante.txt");
    symlink($externoDir, "{$dir}/dir-enlazado");
    expect(function_exists('posix_mkfifo'))->toBeTrue();
    posix_mkfifo("{$dir}/fifo", 0o600);
    clearstatcache();
    expect(filetype("{$dir}/fifo"))->toBe('fifo');
    $ruta = "{$dir}/bootstrap/app.php";
    $original = (string) file_get_contents($ruta);
    RutaSegura::observar(function (string $momento, string $r) use ($ruta, $externo): void {
        if ($momento === 'antes-de-abrir' && $r === $ruta) {
            rename($ruta, "{$ruta}.apartado");
            symlink($externo, $ruta);
        }
    });

    try {
        $cambiado = RutaSegura::leer($ruta, $dir);
    } finally {
        RutaSegura::observar(null);
        unlink($ruta);
        rename("{$ruta}.apartado", $ruta);
    }
    $lecturas = array_map(static fn (string $r): ?string => RutaSegura::leer("{$dir}/{$r}", $dir), ['enlace.txt', 'colgante.txt', 'dir-enlazado/a.txt', 'fifo', 'bootstrap', 'bootstrap/app.php']);
    (new Filesystem)->remove([$externo, $externoDir]);

    expect($cambiado)->toBeNull()
        ->and($lecturas)->toBe([null, null, null, null, null, $original]);
});

it('deshacer con la raíz del proyecto no restaura, no borra ni quita directorios a través de un directorio intermedio enlazado de antemano', function () {
    $dir = $this->proyecto;
    $externo = sys_get_temp_dir().'/externo-dir-'.bin2hex(random_bytes(4));
    mkdir("{$externo}/sub", 0o755, true);
    file_put_contents("{$externo}/app.php", 'ajeno');
    file_put_contents("{$externo}/creado.php", 'ajeno');
    symlink($externo, "{$dir}/enlazado");

    $fallos = (new ReflectionMethod(ComandoModule::class, 'deshacer'))->invoke(null, ["{$dir}/enlazado/app.php" => 'original'], ["{$dir}/enlazado/creado.php"], ["{$dir}/enlazado/sub"], $dir);
    clearstatcache();
    $queda = [(string) file_get_contents("{$externo}/app.php"), (string) file_get_contents("{$externo}/creado.php"), is_dir("{$externo}/sub")];
    unlink("{$dir}/enlazado");
    (new Filesystem)->remove($externo);

    expect($fallos)->toBe(["{$dir}/enlazado/app.php", "{$dir}/enlazado/creado.php", "{$dir}/enlazado/sub"])
        ->and($queda)->toBe(['ajeno', 'ajeno', true]);
});
```

   Qué prueba cada test (objeción de Gemini entre corchetes):
   - caso `bootstrap/providers.php` del dataset: el archivo se comprueba siempre [r3-1, sigue];
   - «un destino fijo enlazado a contenido externo arbitrario o colgante se rechaza antes de leerlo» (4 casos, por la CLI): la
     comprobación corre antes de leer meta, `bootstrap/app.php`, panel y `providers.php` [3];
   - «con proveedor nuevo…» (2 casos): rollback completo de `escribirConDiario()` [r3-2, sigue];
   - «escribirConDiario escribe los parches antes que bootstrap/providers.php…»: secuencia exacta de publicaciones, con
     los parches escritos antes del fallo y deshechos después [5];
   - «si en el destino de una copia aparece un enlace justo antes de publicarla…»: `crear()` no pisa y `deshacer()` no borra
     lo ajeno porque `$creados` se apila solo tras publicar [2, punto copias];
   - «escribirConDiario no crea directorios a través de un directorio intermedio enlazado de antemano» [2, `crearDirectorio`, enlace estático];
   - «parche, verificación, meta y proveedores no leen ni escriben a través de un enlace…» (8 casos: 4 escritores × externo
     arbitrario o colgante; el contenido arbitrario de parche y verificación ya trae lo insertado, así que el código viejo
     devolvía «ya aplicado») [3, puntos parches, proveedores y meta];
   - «EscrituraAtomica::crear no pisa lo que ya hay en el destino» (4 casos) [2];
   - «reemplazar: si el destino pasa a ser un enlace después de la revalidación…»: la garantía de `rename()` [r3, sigue];
   - «reemplazar no publica si el destino cambió mientras se escribía el temporal» (4 casos: enlace, `0444`, desaparecido, otro
     inodo; el otro inodo se crea antes de soltar el viejo para que el sistema de archivos no reutilice el número) [4];
   - «EscrituraAtomica conserva los permisos…» [r3, sigue];
   - «EscrituraAtomica y RutaSegura rechazan rutas no canónicas…» (11 casos, incluidos `..` que sale de la raíz y raíz `/`) [4];
   - «RutaSegura::leer solo devuelve un archivo regular…»: enlace, colgante, directorio intermedio enlazado, FIFO, directorio y
     el cambio por un enlace entre el `lstat` y el `fopen` (costura `antes-de-abrir`) [3, `instantanea` y TOCTOU de lectura];
   - «deshacer con la raíz del proyecto…»: restauración, borrado y `rmdir` a través de un directorio intermedio enlazado de antemano [1, punto
     restauración].

2. Rojo (tests agregados, código sin tocar). Tiene que fallar con exactamente `41 failed` y 25 sin fallar. Si aparece un
   patrón de infraestructura o el conteo es otro, el comando sale 0 y `--rojo` lo marca como no-rojo:
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 2 --rojo 'o=$(~/bin/carga-segura i141-atomico-r5-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php 2>&1); printf "%s\n" "$o"; if printf "%s\n" "$o" | grep -qE "Fatal error|ParseError|Allowed memory size|Could not open input file|No tests found"; then echo INFRA; exit 0; fi; if printf "%s\n" "$o" | grep -qE "Tests: +41 failed, 25 (passed|warnings) \("; then echo ROJO_ESPERADO; exit 1; fi; echo ROJO_DISTINTO; exit 0'`

   Medido en la copia aparte: `Tests:    41 failed, 25 warnings (184 assertions)`. Los 41:
   - 1, dataset `bootstrap/providers.php`: sale 0 con `"ok": true` (aserción);
   - 4, CLI con externo arbitrario o colgante: 3 salen 0 con `"ok": true` y la meta colgante sale con «no tiene
     .scaffold-meta.json» (aserción);
   - 2, «con proveedor nuevo…»: `ReflectionException: Method …escribirConDiario() does not exist`;
   - 1, orden: `Error: Class "Generador\Operaciones\RutaSegura" not found`;
   - 1, enlace en el destino de una copia: `Error: Class … RutaSegura not found`;
   - 1, directorio intermedio en `escribirConDiario`: `ReflectionException`;
   - 8, lectores/escritores: 7 por aserción (`null is an instance of …` en los 4 de contenido arbitrario; mensaje distinto en
     parche, verificación y meta colgantes) y 1 por tipo (`ErrorException` en lugar de `ErrorDeUso`, proveedores colgante);
   - 4, `crear` no pisa: `Error: Class … EscrituraAtomica not found`;
   - 1, `rename` reemplaza el enlace: `Error: Class … RutaSegura not found`;
   - 4, revalidación de `reemplazar`: `Error: Class … RutaSegura not found`;
   - 1, permisos: `Error: Class … EscrituraAtomica not found`;
   - 11, rutas no canónicas: `Error: Class … RutaSegura not found`;
   - 1, `RutaSegura::leer`: `Error: Class … RutaSegura not found`;
   - 1, `deshacer` con raíz: `ErrorException: file_get_contents(/tmp/externo-dir-…/creado.php)`: el `deshacer()` de HEAD borró el
     archivo externo.

3. Código.

   a. Crear `generador/Operaciones/RutaSegura.php`, tal cual (el lector seguro: `lstat` → `fopen 'rb'` → `fstat` → mismo
      `dev`+`ino`; la comprobación de ancestros con parada garantizada; la costura de tests):

```php
<?php

declare(strict_types=1);

namespace Generador\Operaciones;

use Closure;

/**
 * Comprobación y lectura de archivos del proyecto: lee sin seguir enlaces estáticos y rechaza un archivo que cambió entre el lstat y el fopen; no protege contra el cambio concurrente de un directorio ancestro (riesgo aceptado).
 *
 * - sinEnlaces(): la ruta y la raíz son absolutas y canónicas (sin «.», «..» ni componentes vacíos), la raíz
 *   no es «/», la ruta cae estrictamente bajo la raíz y ni ella ni ningún directorio entre ella y la raíz
 *   (excluida) es un enlace.
 * - leer(): sinEnlaces → lstat (archivo regular) → fopen 'rb' → fstat → mismo dev+ino que el lstat → leer →
 *   sinEnlaces otra vez. Si el archivo se cambió por un enlace entre el lstat y el fopen, el fstat da otro
 *   inodo y no se devuelve nada.
 *
 * Riesgo aceptado (dev-8e, 9-dic): PHP no tiene openat ni O_NOFOLLOW/O_NONBLOCK en fopen. Un directorio
 * ancestro cambiado por un enlace durante el fopen no se detecta, y un enlace a un FIFO puesto entre el lstat
 * y el fopen bloquea el fopen (el fstat rechaza después lo leído).
 *
 * @internal usado por module add (ComandoModule), ParchearPorAncla, Meta y EscrituraAtomica.
 */
final class RutaSegura
{
    /** @var (Closure(string, string): void)|null */
    private static ?Closure $observador = null;

    /**
     * Costura solo para tests: $observador(momento, ruta) en 'antes-de-abrir' (leer) y en
     * 'antes-de-revalidar', 'antes-de-publicar' y 'publicado' (EscrituraAtomica). null la quita.
     *
     * @param  (Closure(string, string): void)|null  $observador
     */
    public static function observar(?Closure $observador): void
    {
        self::$observador = $observador;
    }

    /** @internal lo llama EscrituraAtomica. */
    public static function avisar(string $momento, string $ruta): void
    {
        if (self::$observador !== null) {
            (self::$observador)($momento, $ruta);
        }
    }

    /**
     * Lee el disco en cada llamada (otro proceso puede cambiarlo entre dos llamadas).
     *
     * @phpstan-impure
     */
    public static function sinEnlaces(string $ruta, string $raiz): bool
    {
        if ($raiz === '/' || ! self::canonica($raiz) || ! self::canonica($ruta) || ! str_starts_with($ruta, $raiz.'/')) {
            return false;
        }
        clearstatcache();
        // Termina: $ruta empieza por "$raiz/" y es canónica, así que dirname() llega exactamente a $raiz.
        for ($actual = $ruta; $actual !== $raiz; $actual = dirname($actual)) {
            if (is_link($actual)) {
                return false;
            }
        }

        return true;
    }

    /** Contenido del archivo regular $ruta, o null si no existe, no es regular, hay un enlace o cambió mientras se abría. */
    public static function leer(string $ruta, string $raiz): ?string
    {
        if (! self::sinEnlaces($ruta, $raiz)) {
            return null;
        }
        $antes = @lstat($ruta);
        if ($antes === false || ($antes['mode'] & 0o170000) !== 0o100000) {
            return null;
        }
        self::avisar('antes-de-abrir', $ruta);
        $manejador = @fopen($ruta, 'rb');
        if ($manejador === false) {
            return null;
        }
        $abierto = fstat($manejador);
        $contenido = $abierto !== false && $abierto['dev'] === $antes['dev'] && $abierto['ino'] === $antes['ino']
            ? stream_get_contents($manejador)
            : false;
        fclose($manejador);

        return $contenido !== false && self::sinEnlaces($ruta, $raiz) ? $contenido : null;
    }

    private static function canonica(string $ruta): bool
    {
        if (! str_starts_with($ruta, '/') || str_contains($ruta, "\0")) {
            return false;
        }
        foreach (explode('/', substr($ruta, 1)) as $parte) {
            if ($parte === '' || $parte === '.' || $parte === '..') {
                return false;
            }
        }

        return true;
    }
}
```

   b. Crear `generador/Operaciones/EscrituraAtomica.php`, tal cual (`crear()` publica con `link()`, que no pisa; `reemplazar()`
      revalida el inodo del `lstat` inicial justo antes del `rename()`):

```php
<?php

declare(strict_types=1);

namespace Generador\Operaciones;

/**
 * Escribe archivos del proyecto: no sigue enlaces estáticos ni pisa un destino que cambió desde su propio lstat; no protege contra el cambio concurrente de un directorio ancestro (riesgo aceptado). reemplazar() no conoce el inodo que leyó el llamador: la ventana entre esa lectura y su lstat queda para el plan siguiente. Dos modos:
 *
 * - crear(): archivo nuevo, no pisa nada. Temporal con fopen «x» (O_CREAT|O_EXCL) en el mismo directorio y
 *   publicación con link(temporal, ruta), que falla de forma atómica si en la ruta ya hay algo (archivo,
 *   enlace, colgante incluido, o directorio) y no sigue un enlace. Después se borra el temporal.
 * - reemplazar(): archivo regular que ya existe. Toma su lstat al principio, escribe el temporal y, justo antes
 *   del rename, revalida que siga siendo el mismo inodo, regular, escribible y sin enlaces en el camino. rename()
 *   reemplaza la entrada del directorio: si en el último instante apareció un enlace, se reemplaza el enlace.
 *   Los permisos salen del lstat inicial.
 *
 * Ambos devuelven false, sin avisos de PHP ni temporales sueltos, si no pudieron.
 *
 * Riesgo aceptado (dev-8e, 9-dic): PHP no tiene openat/renameat/linkat, así que fopen, link() y rename()
 * resuelven los directorios ancestros por nombre; un ancestro cambiado por un enlace en esa ventana desvía la
 * operación. Sin fsync ni bloqueo entre procesos. link() exige un sistema de archivos con enlaces duros (no FAT/exFAT).
 *
 * Efecto colateral aceptado: reemplazar() publica un inodo nuevo con rename(), así que exige permiso de escritura en
 * el directorio del archivo (el temporal se crea ahí), no solo en el archivo; el archivo queda del usuario que corre
 * el comando (se pierden dueño y grupo originales) y se pierden ACL, xattrs y enlaces duros. Un archivo escribible
 * dentro de un directorio de solo lectura ya no se parcha ni se restaura en deshacer(): devuelve false. Vale para
 * scaffold new, add, upgrade y module add (ParchearPorAncla, Meta::guardar y deshacer).
 *
 * @internal usado por module add (ComandoModule), ParchearPorAncla y Meta.
 */
final class EscrituraAtomica
{
    public static function crear(string $ruta, string $contenido, string $raiz): bool
    {
        if (! RutaSegura::sinEnlaces($ruta, $raiz)) {
            return false;
        }
        $temporal = self::temporal($ruta);
        if (! self::volcar($temporal, $contenido)) {
            return false;
        }
        RutaSegura::avisar('antes-de-revalidar', $ruta);
        $publicado = false;
        if (RutaSegura::sinEnlaces($ruta, $raiz)) {
            RutaSegura::avisar('antes-de-publicar', $ruta);
            $publicado = @link($temporal, $ruta);
        }
        @unlink($temporal);
        if ($publicado) {
            RutaSegura::avisar('publicado', $ruta);
        }

        return $publicado;
    }

    public static function reemplazar(string $ruta, string $contenido, string $raiz): bool
    {
        if (! RutaSegura::sinEnlaces($ruta, $raiz)) {
            return false;
        }
        $inicial = @lstat($ruta);
        if ($inicial === false || ! self::regularEscribible($ruta, $inicial)) {
            return false;
        }
        $temporal = self::temporal($ruta);
        if (! self::volcar($temporal, $contenido)) {
            return false;
        }
        RutaSegura::avisar('antes-de-revalidar', $ruta);
        $publicado = false;
        if (@chmod($temporal, $inicial['mode'] & 0o7777) && RutaSegura::sinEnlaces($ruta, $raiz) && self::mismoArchivo($ruta, $inicial)) {
            RutaSegura::avisar('antes-de-publicar', $ruta);
            $publicado = @rename($temporal, $ruta);
        }
        if (! $publicado) {
            @unlink($temporal);

            return false;
        }
        RutaSegura::avisar('publicado', $ruta);

        return true;
    }

    private static function temporal(string $ruta): string
    {
        return dirname($ruta).'/.'.basename($ruta).'.'.bin2hex(random_bytes(6)).'.tmp';
    }

    /** Crea $temporal con fopen «x» y escribe todo; si algo falla lo borra. */
    private static function volcar(string $temporal, string $contenido): bool
    {
        $manejador = @fopen($temporal, 'xb');
        if ($manejador === false) {
            return false;
        }
        $escrito = @fwrite($manejador, $contenido);
        $cerrado = fclose($manejador);
        if ($escrito === strlen($contenido) && $cerrado) {
            return true;
        }
        @unlink($temporal);

        return false;
    }

    /** @param  array<int|string, int>  $estado */
    private static function regularEscribible(string $ruta, array $estado): bool
    {
        return ($estado['mode'] & 0o170000) === 0o100000 && is_writable($ruta);
    }

    /**
     * @param  array<int|string, int>  $inicial
     *
     * @phpstan-impure
     */
    private static function mismoArchivo(string $ruta, array $inicial): bool
    {
        clearstatcache();
        $actual = @lstat($ruta);

        return $actual !== false && self::regularEscribible($ruta, $actual)
            && $actual['dev'] === $inicial['dev'] && $actual['ino'] === $inicial['ino'];
    }
}
```

   c. `generador/Operaciones/ParchearPorAncla.php` (mismo espacio de nombres: sin `use`):
      - En `aplicar()`, reemplazar las líneas `:29-32` (desde `        if (! is_file($ruta)) {` hasta
        `        $contenido = (string) file_get_contents($ruta);`) por `        $contenido = $this->leer($ruta, $proyecto);`.
      - En `:45`, reemplazar `        if (@file_put_contents($ruta, $nuevo) !== strlen($nuevo)) {` por
        `        if (! EscrituraAtomica::reemplazar($ruta, $nuevo, $proyecto->destino)) {` (el `throw` de `:46` no cambia).
      - En `verificar()`, reemplazar las líneas `:52-56` (desde `        $ruta = $proyecto->ruta($this->archivo);` hasta la línea de
        `$veces`) por `        $veces = substr_count($this->leer($proyecto->ruta($this->archivo), $proyecto), $this->inserta);`.
      - Antes del docblock `    /** Para mensajes: una línea, corta, sin saltos. */`, agregar:

```php
    /** Contenido del archivo con RutaSegura::leer: lee sin seguir enlaces estáticos y rechaza un archivo que cambió entre el lstat y el fopen; no protege contra el cambio concurrente de un directorio ancestro (riesgo aceptado). */
    private function leer(string $ruta, Proyecto $proyecto): string
    {
        $contenido = RutaSegura::leer($ruta, $proyecto->destino);
        if ($contenido !== null) {
            return $contenido;
        }
        if (! is_link($ruta) && ! file_exists($ruta)) {
            throw new ErrorDeOperacion("No existe {$this->archivo} en el destino.");
        }

        throw new ErrorDeOperacion("{$this->archivo} es un enlace simbólico, no es un archivo regular, cambió mientras se leía o la ruta del proyecto no es válida: no lo sigo.");
    }

```

   d. `generador/Generacion/Meta.php`, en una sola edición:
      - Agregar `use Generador\Operaciones\EscrituraAtomica;` después de `use Generador\Manifiesto\Manifiesto;` y
        `use Generador\Operaciones\RutaSegura;` después de `use Generador\Operaciones\Proyecto;`.
      - En `leer()` (`:67-70`), cambiar `        if (! is_file($ruta)) {` por `        if (! is_link($ruta) && ! is_file($ruta)) {` y la
        línea `        $meta = json_decode((string) file_get_contents($ruta), true);` por:

```php
        $texto = RutaSegura::leer($ruta, $directorio)
            ?? throw new ErrorDeGeneracion(self::ARCHIVO.' es un enlace simbólico, no es un archivo regular, cambió mientras se leía o la ruta del proyecto no es válida: no lo sigo.');
        $meta = json_decode($texto, true);
```

      - En `guardar()` (`:120`), reemplazar `        if (@file_put_contents($ruta, $json) !== strlen($json)) {` por:

```php
        $existe = is_link($ruta) || file_exists($ruta);
        $escrito = $existe ? EscrituraAtomica::reemplazar($ruta, $json, dirname($ruta)) : EscrituraAtomica::crear($ruta, $json, dirname($ruta));
        if (! $escrito) {
```

        (el `throw` de `:121` no cambia; `scaffold new` crea la meta y `scaffold.json` por `crear()`, `add`/`module add` los
        reemplazan).

   e. `generador/Consola/ComandoModule.php`, en una sola edición (el hook de Pint borraría un `use` sin uso).
      **Los números de línea son de HEAD `2a5f7f88` y solo sirven para orientarse; cada reemplazo se ubica por el texto
      exacto citado.** Aplica los reemplazos de abajo hacia arriba (`:374-469`, luego `:361`, `:297-341`, `:284-292`,
      `:261`, `:250-253`, y al final la inserción del paso 2 entre `:209` y `:210`); los dos `use` van en la misma edición
      (si se arma el archivo completo con un solo `Write`, el resultado tiene que ser el mismo). Las viñetas de abajo
      siguen el orden del archivo, no el de aplicación:
      - Después de `use Generador\Operaciones\ErrorDeOperacion;` agregar `use Generador\Operaciones\EscrituraAtomica;`, y después
        de `use Generador\Operaciones\Proyecto;` agregar `use Generador\Operaciones\RutaSegura;`.
      - En el paso 2, entre `        $proyecto = ComandoNew::absoluta($proyectoOpcion);` (`:209`) y `        $meta = Meta::leer($proyecto);`
        (`:210`), insertar:

```php
        $raizReal = realpath($proyecto);
        if ($raizReal === false) {
            throw new ErrorDeUso("El proyecto {$proyecto} no existe.");
        }
        // Cada destino fijo se comprueba antes de leerlo: ni enlaces estáticos ni nada que salga del proyecto.
        self::exigirDentroDelProyecto("{$proyecto}/".Meta::ARCHIVO, $raizReal, Meta::ARCHIVO);
```

      - En el paso 5, borrar las 4 líneas `:250-253` (`$raizReal = realpath($proyecto);` y su `if … throw … }`), que se movieron
        al paso 2.
      - En `:261`, cambiar `                if (file_get_contents($absoluto) !== $contenido) {` por
        `                if (RutaSegura::leer($absoluto, $proyecto) !== $contenido) {`.
      - Reemplazar el bloque `:284-292` (desde `        $parches = [];` hasta el `if ($proveedoresNuevos !== [] && ! str_contains(…'];')) {`
        inclusive; el `throw` y la `}` siguientes se quedan) por:

```php
        $fijos = [Meta::ARCHIVO];
        if ($middlewares !== []) {
            array_push($fijos, self::ARCHIVO_APP, self::ARCHIVO_PANEL);
        }
        // bootstrap/providers.php se comprueba siempre, haya o no proveedores: un enlace ahí no es de un proyecto sano.
        foreach ([...array_slice($fijos, 1), self::ARCHIVO_PROVEEDORES] as $fijo) {
            self::exigirDentroDelProyecto("{$proyecto}/{$fijo}", $raizReal, $fijo);
        }
        $parches = [];
        foreach ($middlewares as $nombreModulo) {
            $parches = [...$parches, ...self::parchesDeTenant($proyecto, $slug, $nombreModulo)];
        }
        $textoProveedores = $proveedores === [] || ! file_exists("{$proyecto}/".self::ARCHIVO_PROVEEDORES) ? null : self::leerFijo($proyecto, self::ARCHIVO_PROVEEDORES);
        $proveedoresNuevos = $textoProveedores === null ? [] : array_values(array_filter($proveedores, static fn (string $clase): bool => ! str_contains($textoProveedores, $clase)));
        if ($proveedoresNuevos !== [] && ! str_contains((string) $textoProveedores, '];')) {
```

      - Reemplazar el bloque `:297-341` (desde `        // Destinos fijos que module add también escribe…` hasta la `}` que
        cierra el `catch`, inclusive) por el texto siguiente. La línea `// 6) Escribir con diario…` queda (va dentro del
        reemplazo) y el `return $this->informarAgregado(...)` de `:343` no cambia:

```php
        if ($proveedoresNuevos !== []) {
            $fijos[] = self::ARCHIVO_PROVEEDORES;
        }

        // 6) Escribir con diario: ante cualquier fallo se deshace todo lo escrito.
        $archivos = array_values($copias);
        sort($archivos, SORT_STRING);
        self::escribirConDiario($proyecto, $fijos, $escribir, $proveedoresNuevos, $parches, $proyectoDeMeta, $slug, $version, $archivos);
```

      - En `parchesDeTenant()`, `:361`, cambiar `            $contenido = is_file($ruta) ? (string) file_get_contents($ruta) : null;`
        por `            $contenido = RutaSegura::leer($ruta, $proyecto);`.
      - Reemplazar el bloque `:374-469` completo (desde el docblock de `instantanea()` hasta la `}` que cierra `deshacer()`,
        inclusive: `instantanea`, `crearDirectorio`, `registrarProveedores` y `deshacer`) por:

```php
    /**
     * Escribe copias, parches, proveedores y meta, en ese orden. Las copias se crean sin pisar nada
     * (EscrituraAtomica::crear) y los demás se reemplazan (EscrituraAtomica::reemplazar). Ante cualquier
     * fallo deshace todo lo escrito y lanza ErrorDeUso con el motivo y el resultado del rollback.
     * No sigue enlaces estáticos ni pisa un destino que cambió dentro de cada escritura; no protege contra el
     * cambio concurrente de un directorio ancestro (riesgo aceptado). Pendiente (plan siguiente): la ventana entre
     * la lectura de un parche, de providers.php o de la meta y el lstat de reemplazar().
     *
     * @param  list<string>  $fijos  destinos fijos relativos que se pueden modificar (para la instantánea)
     * @param  array<string, string>  $escribir  destino relativo => contenido (archivos nuevos)
     * @param  list<string>  $proveedoresNuevos
     * @param  list<ParchearPorAncla>  $parches
     * @param  list<string>  $archivos  rutas relativas que se anotan en la meta
     */
    private static function escribirConDiario(string $proyecto, array $fijos, array $escribir, array $proveedoresNuevos, array $parches, ?Proyecto $proyectoDeMeta, string $slug, string $version, array $archivos): void
    {
        $previos = self::instantanea($proyecto, $fijos);
        $creados = [];
        $directorios = [];
        try {
            foreach ($escribir as $destino => $contenido) {
                $absoluto = "{$proyecto}/{$destino}";
                self::crearDirectorio(dirname($absoluto), $proyecto, $directorios);
                if (! EscrituraAtomica::crear($absoluto, $contenido, $proyecto)) {
                    throw new ErrorDeUso("No se pudo escribir {$destino}.");
                }
                $creados[] = $absoluto;
            }
            if ($proyectoDeMeta !== null) {
                foreach ($parches as $parche) {
                    $parche->aplicar($proyectoDeMeta);
                    $parche->verificar($proyectoDeMeta);
                }
            }
            if ($proveedoresNuevos !== []) {
                self::registrarProveedores("{$proyecto}/".self::ARCHIVO_PROVEEDORES, $proveedoresNuevos);
            }
            Meta::agregarModulo($proyecto, $slug, $version, $archivos);
        } catch (Throwable $e) {
            $sinDeshacer = self::deshacer($previos, $creados, $directorios, $proyecto);
            $cierre = $sinDeshacer === []
                ? 'Se deshicieron los cambios: el proyecto quedó como estaba.'
                : "No pude deshacer todo; revisá con git status, git restore (archivos modificados) y git clean -fd (archivos nuevos):\n".implode("\n", $sinDeshacer);

            throw new ErrorDeUso(TextoDeTerminal::parrafo($e->getMessage())."\n{$cierre}", 0, $e);
        }
    }

    /**
     * Contenido actual de los destinos fijos que este module add va a modificar (los que ya existen), leído
     * con RutaSegura::leer. Si uno existe y no se puede leer así, no se escribe nada.
     *
     * @param  list<string>  $relativas
     * @return array<string, string> ruta absoluta => contenido
     */
    private static function instantanea(string $proyecto, array $relativas): array
    {
        $previos = [];
        foreach ($relativas as $relativa) {
            $ruta = "{$proyecto}/{$relativa}";
            if (is_link($ruta) || file_exists($ruta)) {
                $previos[$ruta] = self::leerFijo($proyecto, $relativa);
            }
        }

        return $previos;
    }

    /** Un destino fijo que existe, leído con RutaSegura::leer; si no se puede, ErrorDeUso antes de escribir nada. */
    private static function leerFijo(string $proyecto, string $relativa): string
    {
        return RutaSegura::leer("{$proyecto}/{$relativa}", $proyecto)
            ?? throw new ErrorDeUso("No pude leer {$relativa} sin seguir enlaces (es un enlace, no es un archivo regular o cambió mientras lo leía): no escribo nada.");
    }

    /**
     * Crea el directorio y los que falten por encima, apuntando solo los que creó. Antes de cada mkdir
     * comprueba que ningún directorio entre él y la raíz sea un enlace, y después que lo creado sea un
     * directorio de verdad. No sigue enlaces estáticos; no protege contra el cambio concurrente de un
     * directorio ancestro durante el mkdir (riesgo aceptado).
     *
     * @param  list<string>  $creados
     */
    private static function crearDirectorio(string $directorio, string $raiz, array &$creados): void
    {
        if (is_dir($directorio)) {
            return;
        }
        self::crearDirectorio(dirname($directorio), $raiz, $creados);
        if (! RutaSegura::sinEnlaces($directorio, $raiz)) {
            throw new ErrorDeUso("No creo el directorio {$directorio}: hay un enlace simbólico en el camino o queda fuera del proyecto.");
        }
        $creado = @mkdir($directorio, 0o755);
        clearstatcache();
        if (! is_dir($directorio) || is_link($directorio)) {
            throw new ErrorDeUso("No se pudo crear el directorio {$directorio}.");
        }
        if ($creado) {
            $creados[] = $directorio;
        }
    }

    /** @param  list<string>  $nuevos */
    private static function registrarProveedores(string $ruta, array $nuevos): void
    {
        $raiz = dirname($ruta, 2);
        $texto = RutaSegura::leer($ruta, $raiz)
            ?? throw new ErrorDeUso('No se pudo leer '.self::ARCHIVO_PROVEEDORES.' sin seguir enlaces.');
        $posicion = (int) strrpos($texto, '];');
        $lineas = implode('', array_map(static fn (string $clase): string => "    \\{$clase},\n", $nuevos));
        $nuevo = substr($texto, 0, $posicion).$lineas.substr($texto, $posicion);
        if (! EscrituraAtomica::reemplazar($ruta, $nuevo, $raiz)) {
            throw new ErrorDeUso('No se pudo escribir '.self::ARCHIVO_PROVEEDORES.'.');
        }
    }

    /**
     * Vuelve el proyecto a como estaba: restaura lo parchado, borra lo copiado y quita los directorios que
     * creó (del más hondo al más alto). No sigue enlaces estáticos; la restauración no pisa un destino que
     * cambió desde el lstat de reemplazar(); el borrado no comprueba el inodo (pendiente). Si el
     * objetivo o un directorio entre él y la raíz es un enlace, no lo toca y lo informa. No protege contra el
     * cambio concurrente de un directorio ancestro (riesgo aceptado). Comprueba el resultado de cada paso, no
     * su intento. Pendiente (plan siguiente): entre sinEnlaces y unlink no comprueba que el archivo siga siendo
     * el inodo que publicó crear(). Devuelve lo que no pudo deshacer.
     *
     * @param  array<string, string>  $previos
     * @param  list<string>  $creados
     * @param  list<string>  $directorios
     * @param  string|null  $raiz  raíz del proyecto; null (compatibilidad) usa el directorio de cada ruta
     * @return list<string>
     */
    private static function deshacer(array $previos, array $creados, array $directorios, ?string $raiz = null): array
    {
        $fallos = [];
        foreach ($previos as $ruta => $contenido) {
            $base = $raiz ?? dirname($ruta);
            if (RutaSegura::leer($ruta, $base) === $contenido) {
                continue;
            }
            $restaurado = is_link($ruta) || file_exists($ruta)
                ? EscrituraAtomica::reemplazar($ruta, $contenido, $base)
                : EscrituraAtomica::crear($ruta, $contenido, $base);
            if (! $restaurado || RutaSegura::leer($ruta, $base) !== $contenido) {
                $fallos[] = $ruta;
            }
        }
        foreach ($creados as $ruta) {
            if (! is_link($ruta) && ! file_exists($ruta)) {
                continue;
            }
            if (! RutaSegura::sinEnlaces($ruta, $raiz ?? dirname($ruta)) || ! @unlink($ruta)) {
                $fallos[] = $ruta;
            }
        }
        foreach (array_reverse($directorios) as $directorio) {
            if (! is_link($directorio) && ! is_dir($directorio)) {
                continue;
            }
            if (! RutaSegura::sinEnlaces($directorio, $raiz ?? dirname($directorio)) || ! @rmdir($directorio)) {
                $fallos[] = $directorio;
            }
        }

        return $fallos;
    }
```

      Nada más cambia. `escribirConDiario()` es `private static` a propósito: el test la llama con `ReflectionMethod`.

4. Formato: `git add -- generador/Operaciones/RutaSegura.php generador/Operaciones/EscrituraAtomica.php` y luego
   `vendor/bin/pint --dirty --format agent`. Solo esos seis archivos deben quedar modificados o nuevos (fuera de `.superpowers/`).
   Antes del commit, este verde (exit 0) comprueba que todo test que llama directo a `Meta::leer/guardar/agregarModulo/
   agregarOpcional/escribir*` o a `new ParchearPorAncla(` está en alguna suite del paso 6 (medido el 10-dic sobre HEAD: solo
   `ModuleAddTest`, `ImportadorUniversalTest`, `Nucleo/InfoYAddTest`, `Nucleo/MetaModulosTest`, `Nucleo/MetaTest`,
   `Nucleo/OperacionesDeContenidoTest` y el fixture `tests/Generador/fixtures/preset-de-prueba/Preset.php`, que usan los tests
   de `tests/Generador/Nucleo`). Si sale 1, `bloqueo.md` y PARA (la suite la agrega el arquitecto):
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 2 'for f in $(git grep -lE "Meta::(leer|guardar|agregarModulo|agregarOpcional|escribir)\(|new ParchearPorAncla\(" -- generador tests); do case "$f" in generador/*|tests/Generador/fixtures/*) ;; tests/Generador/Importador/*|tests/Generador/Nucleo/*|tests/Generador/Propagacion/*|tests/Generador/ImportadorUniversalTest.php|tests/Generador/AegisFactoryTest.php|tests/Generador/PresetsDelNucleoPoliglotaTest.php|tests/Generador/PresetsModulosSinFixturesTest.php|tests/Generador/FrontendAstroReactTest.php) echo "en suite: $f";; *) echo "FUERA DE SUITE: $f"; exit 1;; esac; done'`

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(module): module add no sigue enlaces estáticos y revalida el destino dentro de cada escritura (crear con link sin pisar, reemplazar con rename revalidado), comprueba los destinos fijos antes de leerlos y deshace con la raíz del proyecto" --only -- generador/Operaciones/RutaSegura.php generador/Operaciones/EscrituraAtomica.php generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`
   (mensaje en español, sin atribución a ninguna IA).

6. Verdes con `2` (`bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 2 '<cmd>'`), cada uno con exit 0, en este orden:
   - `test "$(id -u)" != 0`
   - `o=$(~/bin/carga-segura i141-atomico-r5-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php 2>&1); rc=$?; printf "%s\n" "$o"; test "$rc" = 0 && printf "%s\n" "$o" | grep -qE "Tests: +66 (passed|warnings) \("`
     (los 66 tests corren y ninguno falla ni se omite; medido: `66 warnings (373 assertions)`).
   - `~/bin/carga-segura i141-atomico-r5-pest-mod -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ImportadorUniversalTest.php tests/Generador/Nucleo tests/Generador/AegisFactoryTest.php`
   - `~/bin/carga-segura i141-atomico-r5-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `~/bin/carga-segura i141-atomico-r5-pest-new -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Nucleo/InfoYAddTest.php tests/Generador/Nucleo/MetaTest.php tests/Generador/Nucleo/OperacionesDeContenidoTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ImportadorUniversalTest.php tests/Generador/FrontendAstroReactTest.php tests/Generador/Propagacion`
     (directorio `Propagacion` entero: incluye `ComandoUpgradeEnlacesTest`, que prueba que `upgrade` no lea la meta ni
     `scaffold.json` a través de enlaces; medido el 10-dic sobre HEAD: `Tests:    80 warnings (388 assertions)`, exit 0;
     cubre `ParchearPorAncla` y `Meta` desde `scaffold new`/`add`/`info`/`upgrade`, que ahora también leen y escriben con `RutaSegura`/`EscrituraAtomica`)
   - `! grep -n "file_put_contents" generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php`
   - `test "$(grep -c "file_put_contents" generador/Generacion/Meta.php)" = 1` (queda solo `escribirAegis`)
   - `! grep -n "file_get_contents" generador/Operaciones/ParchearPorAncla.php`
   - `test "$(grep -c "file_get_contents" generador/Consola/ComandoModule.php)" = 2` (solo el `manifest.json` y los archivos del
     módulo en `presets/modulos`, que no son del proyecto)
   - `grep -q "fopen(\$temporal, .xb.)" generador/Operaciones/EscrituraAtomica.php`
   - `grep -q "@link(\$temporal, \$ruta)" generador/Operaciones/EscrituraAtomica.php`
   - `grep -q "@rename(\$temporal, \$ruta)" generador/Operaciones/EscrituraAtomica.php`
   - `grep -q "abierto\[.dev.\] === \$antes\[.dev.\] && \$abierto\[.ino.\] === \$antes\[.ino.\]" generador/Operaciones/RutaSegura.php`
   - `grep -q "EscrituraAtomica::crear(\$absoluto, \$contenido, \$proyecto)" generador/Consola/ComandoModule.php`
   - `grep -q "self::deshacer(\$previos, \$creados, \$directorios, \$proyecto)" generador/Consola/ComandoModule.php`
   - `vendor/bin/pint --test generador/Operaciones/RutaSegura.php generador/Operaciones/EscrituraAtomica.php generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Consola/ComandoModule.php generador/Generacion/Meta.php generador/Operaciones/EscrituraAtomica.php generador/Operaciones/ParchearPorAncla.php generador/Operaciones/RutaSegura.php tests/Generador/Importador/ModuleAddTest.php "`
   - `test "$(git rev-parse HEAD~1)" = "$(git rev-parse 2a5f7f88)"`
   - `! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`

7. Final (con `final`, tras los verdes de las tareas 1 y 2), cada uno con
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 final '<cmd>'`:
   - `~/bin/carga-segura i141-atomico-r5-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php`
   - `~/bin/carga-segura i141-atomico-r5-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `o=$(universal-pattern-detector --with-semgrep generador/Operaciones/RutaSegura.php 2>&1); rc=$?; printf "%s\n" "$o"; test "$rc" = 0 && printf "%s\n" "$o" | grep -qE " [1-9][0-9]* archivos analizados"`
   - `o=$(universal-pattern-detector --with-semgrep generador/Operaciones/EscrituraAtomica.php 2>&1); rc=$?; printf "%s\n" "$o"; test "$rc" = 0 && printf "%s\n" "$o" | grep -qE " [1-9][0-9]* archivos analizados"`
   - `o=$(universal-pattern-detector --with-semgrep generador/Consola/ComandoModule.php 2>&1); rc=$?; printf "%s\n" "$o"; test "$rc" = 0 && printf "%s\n" "$o" | grep -qE " [1-9][0-9]* archivos analizados"`
   - `o=$(universal-pattern-detector --with-semgrep generador/Operaciones/ParchearPorAncla.php 2>&1); rc=$?; printf "%s\n" "$o"; test "$rc" = 0 && printf "%s\n" "$o" | grep -qE " [1-9][0-9]* archivos analizados"`
   - `o=$(universal-pattern-detector --with-semgrep generador/Generacion/Meta.php 2>&1); rc=$?; printf "%s\n" "$o"; test "$rc" = 0 && printf "%s\n" "$o" | grep -qE " [1-9][0-9]* archivos analizados"`
     (uno por archivo de código cambiado, cada uno con su `verificar.sh … final`: con `.` el detector excluye `tests/` y puede
     informar «0 archivos analizados» y salir 0; el `grep` exige que haya analizado el archivo. Medido sobre
     `ParchearPorAncla.php` de HEAD: `Alcance:  archivo · 1 archivos analizados`, `0 ALTO, 0 MEDIO, 0 BAJO`, exit 0. Un hallazgo
     `BAJO` no cambia el exit; `ALTO` sale 1 y se corrige)

## Criterios de aceptación

- Dos commits sobre `0b4644e4`: `2a5f7f88` (Tarea 1, 4 rutas) y uno nuevo (Tarea 2, exactamente las 6 rutas permitidas).
  No cambian `schemas/**`, `data-py/**`, `.github/**`, `generador/Importador/**` ni los emisores.
- **Garantía:** la Tarea 2 cubre enlaces simbólicos estáticos (existentes antes de ejecutar) y carreras sobre el destino final **dentro de cada primitiva**: la lectura (`lstat` → `fopen` → `fstat`, mismo inodo), la creación (`link()`, que no pisa) y el reemplazo **desde el `lstat` propio de `reemplazar()` hasta su `rename`**. Dos ventanas sobre el destino final **no** las cierra la r5 y quedan como trabajo del plan siguiente (no como riesgo aceptado; ver `## Pendiente para el plan siguiente`): (a) en leer-modificar-escribir, entre la lectura del llamador (`RutaSegura::leer`) y el `lstat` de `reemplazar()` (`ParchearPorAncla::aplicar`, `registrarProveedores`, `Meta::agregarModulo`/`agregarOpcional` → `guardar`), y (b) en `deshacer()`, entre `sinEnlaces` y `unlink`. En las dos puede pisarse o borrarse un archivo regular ajeno puesto en ese nombre, nunca a través de un enlace. La carrera sobre directorios ancestros durante fopen, mkdir, link, rename, unlink o el rollback queda como RIESGO ACEPTADO, por decisión del coordinador dev-8e (9-dic): exige un atacante local con escritura en los directorios del proyecto, que ya puede modificar el proyecto, y un helper nativo con primitivas *at (FFI o extensión) es desproporcionado para un CLI generador.
- `module add` comprueba cada destino fijo (meta siempre, `bootstrap/app.php` y panel si el módulo trae middleware de tenant,
  `bootstrap/providers.php` siempre) **antes de leerlo**: un enlace, con contenido externo arbitrario o colgante, sale con exit 1
  y «<destino> es un enlace simbólico», sin tocar el externo y con el árbol idéntico.
- Ninguna lectura de un archivo del proyecto en `module add` sigue un enlace estático ni lee un destino final que cambió (`Meta::leer`, `parchesDeTenant`, conflictos del paso 5,
  `providers.php`, `instantanea`, `ParchearPorAncla::aplicar/verificar`, `registrarProveedores`, `deshacer`):
  todas pasan por `RutaSegura::leer` (sinEnlaces → `lstat` regular → `fopen 'rb'` → `fstat` con el mismo `dev`+`ino` → sinEnlaces).
  `ParchearPorAncla` no puede devolver «ya aplicado» leyendo a través de un enlace estático o puesto en el destino final.
- Toda escritura de `module add` pasa por `EscrituraAtomica` (garantía acotada arriba):
  - archivos nuevos (copias) por `crear()`: temporal `fopen 'x'` y `link()`, que no pisa nada (enlace, colgante, `0444` o ajeno);
    `$creados` se apila solo tras publicar;
  - archivos existentes (parches, `providers.php`, meta, restauración) por `reemplazar()`: `lstat` inicial; justo antes del
    `rename`, mismo inodo, regular, escribible y sin enlaces; si no, `false` sin publicar; permisos del `lstat` inicial;
  - rutas y raíz absolutas y canónicas, raíz distinta de `''` y `/`, ruta estrictamente bajo la raíz; el bucle de ancestros
    termina siempre; no quedan temporales.
- `crearDirectorio()` comprueba los ancestros antes de cada `mkdir`, exige después un directorio que no sea enlace y apunta solo
  los que creó.
- `deshacer()` recibe la raíz del proyecto y no restaura, no borra ni quita directorios si el objetivo o un directorio entre él y
  la raíz es un enlace en el momento de comprobarlo: lo informa. El cambio concurrente de un ancestro durante el rollback es riesgo aceptado.
- El orden copias → parches → proveedores → meta está probado por la secuencia de publicaciones.
- `verificacion.txt` de la r5 tiene: los verdes de la Tarea 1 con `1`; el `test "$(id -u)" != 0` y el rojo de la Tarea 2 con `2`
  (`ROJO_ESPERADO` con `41 failed, 25 …`); todos los verdes con `2` y con `final`, con `exit=0`.

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

Tras empujar `fix/i141-module-add-atomico` y abrir un PR nuevo a develop (el #141 ya está fusionado), en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" i141-fix-module-add-atomico-r5 final 'bash "$S/ci-github.sh" --repo Hefesto-spa/hefesto-scaffold --intervalo 120'

Tiene que salir con 0 (todos los checks en verde, salvo los de firma y provenance, que no corren en PR).

## Riesgo aceptado

Decisión del coordinador dev-8e (9-dic). La garantía de la Tarea 2 cubre enlaces simbólicos estáticos (existentes antes de ejecutar) y carreras sobre el destino final **dentro de cada primitiva**: la lectura (`lstat` → `fopen` → `fstat`, mismo inodo), la creación (`link()`, que no pisa) y el reemplazo **desde el `lstat` propio de `reemplazar()` hasta su `rename`**. Dos ventanas sobre el destino final **no** las cierra la r5 y quedan como trabajo del plan siguiente (no como riesgo aceptado; ver `## Pendiente para el plan siguiente`): (a) en leer-modificar-escribir, entre la lectura del llamador (`RutaSegura::leer`) y el `lstat` de `reemplazar()` (`ParchearPorAncla::aplicar`, `registrarProveedores`, `Meta::agregarModulo`/`agregarOpcional` → `guardar`), y (b) en `deshacer()`, entre `sinEnlaces` y `unlink`. En las dos puede pisarse o borrarse un archivo regular ajeno puesto en ese nombre, nunca a través de un enlace. La carrera sobre directorios ancestros durante fopen, mkdir, link, rename, unlink o el rollback queda como RIESGO ACEPTADO, por decisión del coordinador dev-8e (9-dic): exige un atacante local con escritura en los directorios del proyecto, que ya puede modificar el proyecto, y un helper nativo con primitivas *at (FFI o extensión) es desproporcionado para un CLI generador.

Qué queda abierto, concretamente (PHP no expone `openat`/`linkat`/`renameat`/`unlinkat` ni `O_NOFOLLOW`/`O_DIRECTORY`/`O_NONBLOCK`,
y `dio` no está en el runtime):
- **Escritura.** Si otro proceso cambia por un enlace un directorio ancestro del destino entre la última revalidación y el
  `fopen` del temporal, el `mkdir`, el `link()` o el `rename()`, la operación resuelve la ruta nueva y puede crear o publicar
  el archivo dentro del directorio enlazado (lo normal es que falle porque el temporal no está ahí).
- **Rollback.** Lo mismo para la restauración, el `unlink()` y el `rmdir()` de `deshacer()`: un ancestro cambiado en esa ventana
  puede desviar la restauración o el borrado.
- **Lectura.** Si un ancestro pasa a ser un enlace después de la primera comprobación y vuelve antes de la segunda, el `lstat` y el
  `fopen` resuelven por el mismo enlace, el `dev`+`ino` coinciden y se lee el archivo externo. Un enlace a un FIFO puesto entre
  el `lstat` y el `fopen` bloquea el `fopen` (denegación de servicio local; el `fstat` rechaza después lo leído).

Por qué se acepta: exige un atacante local con escritura en los directorios del proyecto, que ya puede modificar el proyecto
directamente, y cerrarlo exige un helper nativo con primitivas `*at` (FFI o extensión), desproporcionado para un CLI generador.
Lo que sí queda cubierto y probado: enlaces estáticos (existentes antes de ejecutar, en el destino o en cualquier ancestro) y
carreras sobre el destino final (enlace, `0444`, archivo ajeno, desaparición u otro inodo en el archivo que se lee, crea,
reemplaza o borra) dentro de cada primitiva, salvo las dos ventanas de `## Pendiente para el plan siguiente`.

## Crítica Opus ronda 3 (10-dic): resolución

- (2) Docblocks de `RutaSegura`, `ParchearPorAncla::leer` y `deshacer()` y mensaje de commit del paso 5: reescritos con la
  redacción propuesta (no prometen «no pisa» en lecturas ni en el borrado). No cambia código ejecutable ni el rojo.
- (3) Enlaces versionados medidos el 10-dic (`git ls-files -s | awk '$1=="120000"'` en `2a5f7f88`): solo
  `core-rs/crates/hefesto-chile/tests/vectors/venta.json` y `public/docs/manual`. `ParchearPorAncla` se instancia **solo**
  en `ComandoModule.php:368` (`git grep -n ParchearPorAncla` fuera de tests), con `ARCHIVO_APP` (`bootstrap/app.php`) y
  `ARCHIVO_PANEL` (`app/Providers/Filament/AdminPanelProvider.php`); `Meta::guardar` escribe `.scaffold-meta.json` en la raíz.
  Ninguno está bajo esos enlaces: `scaffold new`/`add`/`upgrade` no parchean por ancla y la meta no cruza enlaces. El comando
  propuesto por el crítico no serviría (extrae `$archivo`, no una ruta). Sin verde adicional.
- (4) En el test «escribirConDiario escribe los parches antes que bootstrap/providers.php…» el `chmod(..., 0o444)` va antes
  y `RutaSegura::observar(...)` dentro del `try`, conservando el `finally`.
- (1) **Abierta: decisión de dev-8e/César.** Ver `## Pendiente para el plan siguiente`: dev-8e ordenó «el TOCTOU se arregla»;
  partir las ventanas (a) y (b) fue decisión del arquitecto, no de dev-8e. O se incorporan a esta rama (r6 con
  `RutaSegura::leerConIdentidad`, `reemplazar(..., ?array $esperado)` y el inodo de `crear()` en `deshacer()`, rojo medido),
  o dev-8e acepta por escrito fusionar con (a) y (b) abiertas y el slug del plan siguiente pasa a requisito del PR.

## Pendiente para el plan siguiente (no es riesgo aceptado)

La r5 no cierra dos ventanas sobre el **destino final** (las midió el crítico Opus en la ronda 2 leyendo el código del plan).
Se parte el trabajo para no agrandar más la r5; la garantía completa sobre el destino final se alcanza con el plan siguiente,
que el arquitecto abre con slug propio después de cerrar la r5:
- **Leer-modificar-escribir.** `ParchearPorAncla::aplicar()`, `registrarProveedores()` y `Meta::agregarModulo`/`agregarOpcional`
  → `guardar()` leen con `RutaSegura::leer` y después llaman a `EscrituraAtomica::reemplazar()`, que toma **su propio** `lstat`.
  Un archivo regular escribible puesto en ese nombre entre la lectura y ese `lstat` se pisa con contenido calculado sobre el
  viejo. Diseño previsto: `RutaSegura::leer` expone también `dev`+`ino` (variante que devuelve contenido e identidad) y
  `reemplazar()` acepta `?array $esperado` que compara con su `lstat` inicial; un test por llamador con la costura
  `antes-de-revalidar` cambiando el archivo por otro regular.
- **Borrado en `deshacer()`.** Entre `sinEnlaces` y `unlink` no comprueba que la ruta siga siendo el inodo que publicó `crear()`;
  un archivo ajeno puesto en ese nombre se borra. Diseño previsto: `crear()` deja el `dev`+`ino` del temporal (el mismo inodo
  que publica `link()`), `escribirConDiario` lo guarda en `$creados` y `deshacer()` hace `lstat` y compara antes del `unlink`; test
  con la costura cambiando el creado por otro archivo antes del rollback.
En las dos, nunca a través de un enlace (eso sí lo cubre la r5).

## Fuera de alcance

- **Carrera sobre directorios ancestros** durante `fopen`, `mkdir`, `link`, `rename`, `unlink` o el rollback: **riesgo aceptado**
  por decisión del coordinador dev-8e (9-dic). Detalle en `## Riesgo aceptado`. No se implementa un helper nativo con primitivas `*at`
  (FFI o extensión).
- `link()` exige un sistema de archivos con enlaces duros: un proyecto en FAT/exFAT o en un montaje que no los soporte ya no
  admite `module add` ni que `scaffold new` cree la meta (falla con «No se pudo escribir …», sin escribir a medias).
- `fsync` del archivo y del directorio; atomicidad ante muerte del proceso (SIGKILL, corte de luz): vale el árbol git limpio como
  vuelta atrás manual.
- Bloqueo contra dos `module add` simultáneos sobre el mismo proyecto.
- `Meta::escribirAegis` (`Meta.php:144`), `Meta::agregarOpcional` (lectura de `scaffold.json`, `Meta.php:88`), la lectura de
  `scaffold.json` en `ComandoUpgrade::leerMarca` y otras escrituras de `scaffold new`/`add` que no pasan por `ParchearPorAncla` ni
  por `Meta::guardar`.
- **Efecto colateral aceptado de `EscrituraAtomica::reemplazar()`** (crea un inodo nuevo con `rename`), en toda escritura de
  `ParchearPorAncla`, `Meta::guardar` y la restauración de `deshacer()`, o sea en `scaffold new`, `add`, `upgrade` y `module add`:
  (1) hace falta permiso de escritura en el **directorio** del archivo, porque el temporal se crea con `fopen 'xb'` en
  `dirname($ruta)` (`EscrituraAtomica::temporal/volcar`), no basta con que el archivo sea escribible; (2) el archivo pasa a ser
  del usuario que corre el comando (se pierden dueño y grupo originales); (3) se pierden ACL y xattrs; (4) se rompen los enlaces
  duros (el nombre apunta al inodo nuevo, los otros nombres conservan el contenido viejo). Caso que más importa: un archivo
  escribible dentro de un directorio de solo lectura antes se parchaba y se restauraba; ahora falla («No se pudo escribir …»),
  también dentro de `deshacer()`, que lo informa en el resultado del rollback. Otra estrategia de reemplazo (escribir en sitio
  sobre el descriptor) sería otro plan. Queda dicho en el docblock de `EscrituraAtomica`.
- Tests que generan con `scaffold new` (y por tanto pasan por `Meta::guardar` → `crear()`) fuera de las suites del paso 6
  (`GeneradorEligeFrontendTest`, `ModuloVeterinariaVersionadoTest`, `MotorPostgresTest` y otros de `tests/Generador`/`tests/Feature`):
  los cubre la suite completa del final remoto (`ci-github.sh`), no la verificación local.
- Efecto colateral aceptado: `scaffold info`/`add` ahora rechazan una `.scaffold-meta.json` que sea un enlace (`upgrade` ya lo hacía,
  `ComandoUpgrade.php:202-206`).
- La prueba por la CLI de un módulo con `ServiceProvider`: hace falta un emisor que lo genere (`generador/Importador/**`, fuera de
  las rutas). La cubre `escribirConDiario()`.
- Cambiar la interfaz `Operacion`, el verificador de módulos o el formato de la meta.
- Los avisos `file_get_contents(.env)` de la suite en el worktree.
- Push, PR a develop y final remoto: los hace el arquitecto; el merge, dev-8e.

## Crítica para sellar

Crítica de otra casa a la r3 (Gemini, agy cuenta 2, modelo `gemini-4-carbon-high`, `critica-otra-casa.md` del estado r3,
veredicto `CRITICA: OBJECIONES`). Las 6 objeciones se comprobaron en la copia aparte y **las 6 se incorporan**; ninguna resultó falsa (las de enlaces, con la
garantía acotada del punto 7).

1. **[FONDO] `deshacer()` no pasa la raíz a la escritura y borra sin mirar los ancestros.** Cierta: medido, el `deshacer()` de HEAD
   borró `creado.php` de un directorio externo enlazado y escribió en su `app.php`. Incorporada: `deshacer(…, ?string $raiz = null)`
   (los tests de la Tarea 1 siguen llamándola con 3); `escribirConDiario()` le pasa `$proyecto`; restaura con
   `EscrituraAtomica::reemplazar/crear` y, antes de cada `unlink`/`rmdir`, `RutaSegura::sinEnlaces()` con la misma regla de
   ancestros; si falla, no toca e informa. Test: «deshacer con la raíz del proyecto…».
2. **[FONDO] TOCTOU destructivo en `$creados` y `crearDirectorio()`; el test no cubría copias ni restauración.** Cierta.
   Incorporada: los archivos nuevos se publican con `EscrituraAtomica::crear()` (temporal `fopen 'x'` + `link()`, que falla de forma
   atómica si el destino existe) y `$creados[]` se apila **después** de publicar; `crearDirectorio()` comprueba los ancestros antes
   de cada `mkdir`, exige `is_dir && ! is_link` después y solo apunta lo que creó. Tests: «crear no pisa…» (4 casos), «si en el
   destino de una copia aparece un enlace justo antes de publicarla…» (costura `antes-de-publicar` dentro de `escribirConDiario`:
   el enlace sobrevive al rollback), «no crea directorios a través de un directorio intermedio enlazado de antemano», y la restauración en
   «deshacer con la raíz…».
3. **[FONDO] Lecturas que siguen enlaces antes de la validación y dentro de los escritores, enmascaradas por `copy()`.** Cierta:
   medido, `module add` sale 0 con `"ok": true` con la meta enlazada a una meta externa que ya trae el módulo, y con `app.php` y el
   panel enlazados a archivos que ya nombran el middleware. Incorporada: `exigirDentroDelProyecto()` corre antes de leer la meta
   (paso 2), `app.php`/panel y `providers.php` (antes de `parchesDeTenant`); toda lectura del proyecto pasa por `RutaSegura::leer`
   (`lstat` regular → `fopen 'rb'` → `fstat` mismo `dev`+`ino` → ancestros otra vez), usada por `ComandoModule` (`instantanea`,
   `parchesDeTenant`, conflictos, `providers.php`, `registrarProveedores`, `deshacer`), `ParchearPorAncla` y `Meta::leer`. Tests
   con contenido arbitrario y colgantes, nunca `copy()`: 4 casos por la CLI, 8 casos directos (4 escritores × 2) y el cambio por
   un enlace entre el `lstat` y el `fopen`. Matiz: el FIFO de `:290` solo se alcanza con proveedores, que hoy no llegan por la
   CLI; queda cerrado igual.
4. **[FONDO] `EscrituraAtomica` de la r3: escape con `..`, bucle infinito con raíz `/`, permisos `0000` y `0444` reemplazado.**
   Cierta (leyendo el código de la r3). Incorporada: `RutaSegura::sinEnlaces()` exige ruta y raíz absolutas y canónicas (sin `.`,
   `..`, componentes vacíos ni NUL), raíz distinta de `/` y ruta estrictamente bajo la raíz, lo que garantiza que el bucle de
   ancestros termina; `reemplazar()` toma el `lstat` al inicio, saca de ahí los permisos y, justo antes del `rename`, revalida mismo
   inodo, regular, escribible y sin enlaces; si no, `false` sin publicar. Tests: 11 rutas no canónicas y 4 cambios durante la
   escritura del temporal (enlace, `0444`, desaparecido —queda ausente, no `0000`—, otro inodo).
5. **[FONDO] El test del orden era vacuo.** Cierta: medido, con el orden antiguo los dos casos de la r3 pasan. Incorporada: la
   costura `RutaSegura::observar()` registra las publicaciones y el test exige la secuencia exacta (3 copias, `bootstrap/app.php`,
   panel, y en el rollback `bootstrap/app.php` y panel otra vez); con el orden antiguo falla (`1 failed`). Desvío respecto del
   «`$antesDeRenombrar`» de la r3: la costura por llamada no ve la secuencia entre llamadas de `escribirConDiario()`, por eso es
   un observador estático que solo usan los tests.
6. **[FORMA]** Incorporada: diagnóstico de `:288-293` corregido (con `$proveedores === []` solo corre `is_file`); decisión
   `LONG_PARAM_LIST` documentada (No, con su regla de conveniencia); `"$S"` entre comillas en «Final remoto».

Crítica de otra casa a la r4 (Copilot cuenta 3, modelo `auto`, `.superpowers/minimax/i141-fix-module-add-atomico-r4/critica-otra-casa.md`,
veredicto `CRITICA: OBJECIONES`). Dio por resueltas las objeciones #4, #5 y #6 de la r3, y #1, #2 y #3 resueltas para enlaces
estáticos y carreras sobre el destino final.

7. **[FONDO, Copilot a la r4] La carrera sobre directorios ancestros sigue abierta y el plan prometía más de lo que cumplía.**
   Cierta: la r4 reconocía el límite en «Fuera de alcance» pero sus criterios y docblocks hablaban de «ninguna lectura ni
   escritura sigue un enlace». Resuelta por decisión del coordinador dev-8e (9-dic): **se acota la garantía, sin helper nativo**.
   El objetivo, el diagnóstico, los criterios de aceptación, el título de la Tarea 2, el mensaje de commit, los docblocks y
   comentarios de `RutaSegura`, `EscrituraAtomica`, `ComandoModule` y `ParchearPorAncla`, y los nombres de los tres tests de
   directorio intermedio (ahora «enlazado de antemano») dicen la garantía exacta; la carrera de ancestros queda en
   `## Riesgo aceptado` y en «Fuera de alcance». La corrección propuesta (descriptores de directorio con `*at` y `O_NOFOLLOW`
   mediante un helper nativo) se descarta por desproporcionada. No cambia código ejecutable ni aserciones: los rojos y verdes
   medidos en la r4 siguen valiendo.

Conteo del rojo: 41 casos fallan sobre 66 (1 + 4 + 2 + 1 + 1 + 1 + 8 + 4 + 1 + 4 + 1 + 11 + 1 + 1). Fue medido en una copia
aparte, no supuesto.

## Respuesta a la crítica (ronda 1)

Crítico: Claude Opus (`critica-plan.md` del 10-dic sobre HEAD `2a5f7f88`, veredicto `CRITICA: OBJECIONES`, 6 objeciones).
Arquitecto, crítico y revisor son Claude Opus por decisión de César del 10-dic (solo Claude); constructor, subagente Sonnet
`implementador-tdd`. Las 6 se comprobaron contra el código y **las 6 se incorporan**; ninguna resultó falsa.

1. **Falta `ComandoUpgradeEnlacesTest` en la verificación.** Cierta: `tests/Generador/Propagacion/ComandoUpgradeEnlacesTest.php`
   existe y no estaba en ninguna suite local. Incorporada: el `pest-new` del paso 6 de la Tarea 2 corre el directorio
   `tests/Generador/Propagacion` entero (medido sobre HEAD: `80 warnings (388 assertions)`, exit 0) y el paso 4 agrega, antes del
   commit, el verde de cobertura con `git grep -lE` (no `rg`: `git grep` está siempre) sobre los llamadores directos de `Meta::*` y
   `new ParchearPorAncla(`. Medido hoy: todos los tests que aparecen ya están en alguna suite, así que no hubo que agregar ninguno.
   La Tarea 1 no cambia: verifica el código ya commiteado, que no toca `Meta::leer/guardar` por enlaces.
2. **El escáner final con `.` no prueba nada sobre el diff.** Cierta. Incorporada: 5 corridas de
   `universal-pattern-detector --with-semgrep <archivo>`, una por archivo de código cambiado, cada una con su `verificar.sh … final`
   y un `grep` que exige `N archivos analizados` con N ≥ 1 (formato medido sobre `ParchearPorAncla.php`).
3. **`reemplazar()` cambia el comportamiento de `new`/`add`/`upgrade`/rollback sin decirlo.** Cierta. Incorporada como efecto
   colateral aceptado en `## Fuera de alcance` (con la lista exacta: escritura en el directorio, dueño y grupo, ACL y xattrs,
   enlaces duros, y el caso del directorio de solo lectura, también en `deshacer()`) y en el docblock de `EscrituraAtomica`.
4. **El caso FIFO de `RutaSegura::leer` podía pasar sin crear el FIFO.** Cierta. Incorporada: el test exige
   `function_exists('posix_mkfifo')` y, tras crearlo, `filetype(...) === 'fifo'`; sin `if`. `posix` está en el runtime local
   (medido) y el repo ya usa `posix_mkfifo` en `tests/Feature/SecretosDeArchivoTest.php:236`. No cambia el rojo (el test sigue
   fallando por `RutaSegura` inexistente) ni el conteo de 66 tests.
5. **Mensaje engañoso de `Meta::leer` cuando la ruta no es canónica (raíz `/`).** Cierta: `RutaSegura::sinEnlaces` devuelve
   `false` con raíz `/` o ruta no canónica, y `ComandoInfo.php:28`/`ComandoAdd.php:61` parten de `getcwd()`. Incorporada: el
   `throw` del paso 3d y el mensaje esperado del caso `'meta'` del test «parche, verificación, meta y proveedores…» pasan a
   «… es un enlace simbólico, no es un archivo regular, cambió mientras se leía o la ruta del proyecto no es válida: no lo sigo.»
   en la misma edición del plan. Ningún otro test espera el texto viejo.
6. **Números de línea de 3e que se corren durante la edición.** Cierta. Incorporada al inicio del paso 3e: los números son de
   HEAD y solo orientan, cada reemplazo se ubica por el texto exacto y se aplican de abajo hacia arriba.

Además: diagnóstico actualizado con el avance de develop (`8b0321ca`, merge limpio, sin tocar las rutas del plan), PR nuevo a
develop (el #141 está fusionado) y roles de la cabecera.

## Respuesta a la crítica (ronda 2)

Crítico: Claude Opus (`critica-plan.md` del segundo sellado, veredicto `CRITICA: OBJECIONES`, 2 objeciones de fondo). Las dos
son ciertas y se incorporan.

1. **La garantía sobre el destino final prometía más que el código** (leer-modificar-escribir y borrado en `deshacer()`). Cierta:
   `reemplazar()` toma su propio `lstat` y `deshacer()` hace `unlink` por nombre tras `sinEnlaces`. Incorporada sin tocar código
   ni tests: la garantía exacta está en el Objetivo, el Alcance de la garantía, los Criterios, el Riesgo aceptado y los docblocks de
   `EscrituraAtomica`, `escribirConDiario` y `deshacer`. Las dos ventanas **no** se declaran riesgo aceptado: se parte el trabajo y
   quedan en `## Pendiente para el plan siguiente`, con el diseño de la alternativa del crítico (identidad `dev`+`ino` de la
   lectura a `reemplazar()`, y del `crear()` al `unlink` de `deshacer()`), para no bajar el alcance de la garantía final.
2. **Mensaje de `ParchearPorAncla` con raíz no canónica y llamadores de producción sin revisar.** Cierta en (a): el segundo
   `throw` del paso 3c y las filas «parche por ancla» y «verificación del parche» del test pasan al mismo texto que `Meta::leer`
   («…, cambió mientras se leía o la ruta del proyecto no es válida: no lo sigo.»); siguen fallando en el rojo por aserción, el
   conteo no cambia. (b): medido y escrito en el Diagnóstico con archivo:línea; todos los llamadores pasan una raíz canónica
   (`Path::makeAbsolute`, `getcwd()`, `realpath()`, `Path::join`, `dirname(__DIR__)`), salvo `/`, que se rechaza con el mensaje
   nuevo. No hay que normalizar ningún llamador ni agregar rutas.

PLAN_LISTO
