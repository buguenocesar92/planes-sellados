# Plan `i141-fix-module-add-atomico-r3`: escritura atómica sin seguir enlaces en `scaffold module add` (PR #141, r3)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-i141-module-add`, rama `fix/i141-module-add-atomico`. La r3 parte de HEAD `2a5f7f88`, que es el commit
de la Tarea 1, con `HEAD~1 = 0b4644e4` (origin/develop). Los planes r1 (`.superpowers/minimax/i141-fix-module-add-atomico/plan.md`)
y r2 (`.superpowers/minimax/i141-fix-module-add-atomico-r2/plan.md`) no se tocan.
Origen: `~/Dev/reports/personal/hefesto-141-revision-otra-casa/TRIAJE.md` (fila N3, F02), crítica de otra casa a la r2
(Copilot cuenta 2, `critica-otra-casa.md` del estado r2) y la orden de dev-8e: **el TOCTOU se arregla, no queda fuera de alcance**.
Constructor: Sonnet (opción B, no sensible). Revisa Copilot cuenta 2 (otra casa).
Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Datos de cliente: no

## Diagnóstico

Estado de partida, HEAD `2a5f7f88`, con el código de la Tarea 1 ya commiteado:

- **Objeción 1: `bootstrap/providers.php` no se vigila siempre.** `generador/Consola/ComandoModule.php:297-307` rechaza enlaces
  solo en los destinos de `$fijos`. `ARCHIVO_PROVEEDORES` entra en `$fijos` solo si `$proveedoresNuevos !== []` (`:302-304`).
  Pero `:288-293` lee `bootstrap/providers.php` siempre, con `is_file` y `file_get_contents`, que siguen enlaces. El test de
  enlaces (`tests/Generador/Importador/ModuleAddTest.php:325-350`) solo cubre el panel, `bootstrap/app.php` y la meta (`:346-350`).
  Se midió en la copia aparte: si se agrega `bootstrap/providers.php` al dataset, `module add` sale con 0 y `ok:true` aunque
  `providers.php` sea un enlace hacia fuera. El caso falla por aserción.
- **Objeción 2: el fallo de providers no se prueba de extremo a extremo.** El test `:367-377` llama a `registrarProveedores()`
  directamente y no pasa por el `catch` de rollback (`ComandoModule.php:334-341`). Por la CLI no hay forma de llegar ahí:
  ningún emisor genera un `ServiceProvider` (el grep de `ServiceProvider` en `generador/Importador` sale vacío) y
  `Compilador::diferencias()` (`generador/Importador/Compilador.php:198-202`) rechaza todo archivo declarado que el IR no emita.
  Por eso un módulo con proveedor no pasa `module verify` (`ComandoModule.php:200-203`). La salida es extraer el paso 6
  completo (`:309-341`) a `escribirConDiario()`. `agregar()` solo calcula las entradas y delega en ese método. El test lo
  invoca con proveedores reales, parches reales (`parchesDeTenant`) y `providers.php` o la meta sin permiso de escritura.
  Además, hoy los proveedores se escriben antes que los parches (`:322-330`): si `providers.php` falla, los parches aún no se
  aplicaron. En la r3 el orden pasa a copias → parches → proveedores → meta, así el fallo de `providers.php` también obliga a
  deshacer los parches.
- **Objeción 3: TOCTOU.** La comprobación de enlaces corre en `:305-307`, y la escritura después y por ruta:
  - copias: `@file_put_contents($absoluto, …)` en `:318`;
  - proveedores: `registrarProveedores()`, en `:418`;
  - parches: `ParchearPorAncla::aplicar()`, que lee con `is_file` y `file_get_contents` en `generador/Operaciones/ParchearPorAncla.php:28-32`
    y escribe en `:45`;
  - meta: `Meta::guardar()`, en `generador/Generacion/Meta.php:120`, llamada desde `agregarModulo` `:113`;
  - restauración: `deshacer()`, en `ComandoModule.php:444`.

  `file_put_contents` sigue enlaces. Si otro proceso cambia el destino por un enlace entre la comprobación y la escritura,
  el contenido se escribe fuera del proyecto. Se midió en la copia aparte: `ParchearPorAncla::aplicar`, `Meta::agregarModulo`
  y `registrarProveedores` sobre un destino que es un enlace escriben en el archivo externo y no lanzan nada. Son 3 casos que
  fallan por aserción.
- **Primitivas de PHP para no seguir enlaces.** `fopen($ruta, 'x')` es `O_CREAT|O_EXCL`. Si ya existe algo con ese nombre,
  incluido un enlace colgante, falla con `EEXIST` y no lo sigue. Es la única primitiva real de PHP que no sigue enlaces, y
  sirve para crear el temporal. Para reemplazar el destino, `rename()` sobre el mismo sistema de archivos es `rename(2)`:
  sustituye la entrada del directorio, y si esa entrada es un enlace, reemplaza el enlace y no escribe donde apunta. PHP no
  tiene `O_NOFOLLOW` para `fopen`, ni `openat`/`renameat` con un descriptor de directorio, ni `O_DIRECTORY`. `dio` no viene en
  el runtime, y `SplFileObject` usa el mismo `fopen`. Consecuencia: los directorios intermedios se resuelven por nombre en
  cada llamada.
- `tempnam()` queda descartado. Si el directorio no es escribible, crea el temporal en `sys_get_temp_dir()` y solo avisa.
  Con eso el `rename` cruzaría de sistema de archivos, y PHP lo resolvería copiando y borrando, que no es atómico.
- `rename()` reemplaza también un archivo de solo lectura que está en un directorio escribible. Los tests de la Tarea 1
  (`:300-302`, `:352-377`) usan `chmod 0444` y exigen el fallo. Por eso el helper rechaza un destino existente que no sea
  `is_writable`: se respeta el permiso del archivo, igual que antes. Además, el temporal recibe los permisos del archivo que
  reemplaza (`fileperms & 0o7777`). Si no se hiciera, un `bootstrap/app.php` 0755 pasaría a 0644 sin que nadie lo pidiera.
- La caché de `stat` de PHP guarda el resultado de `is_link`. El helper llama a `clearstatcache()` antes de cada comprobación.
- PHPStan recuerda el resultado de un método estático sin efectos. Sin `@phpstan-impure` en la comprobación, la segunda
  llamada da `booleanAnd.rightAlwaysTrue`. Se midió en la copia aparte. La anotación es verdadera, porque la función lee el
  disco, y no es una supresión: no es `phpstan-ignore`, ni `ignoreErrors`, ni `treatPhpDocTypesAsCertain`.
- Sobre la lectura de la r2 del `exit=2` del rojo de la r1: PHPUnit sale con 2 cuando hay tests en *error*, es decir con
  excepciones no capturadas como `ReflectionException` o `Error`, y con 1 cuando solo hay *fallos* de aserción. Un `exit=2`
  no implica error de infraestructura. Por eso el rojo de la r3 no mira el código de salida: exige el conteo exacto y rechaza
  los patrones de infraestructura.
- **Medición en copia aparte.** Se usó `git archive 2a5f7f88` más una copia de `vendor/`, fuera del worktree, sin tocar el
  estado de git del worktree.
  - Con los tests de la Tarea 2 y el código de HEAD, el rojo da `Tests:    8 failed, 25 warnings (170 assertions)`. Fallan:
    - el nuevo caso `bootstrap/providers.php` del test de enlaces, por aserción, porque sale 0;
    - los 2 casos de `escribirConDiario`, con `ReflectionException: Method …escribirConDiario() does not exist`;
    - los 3 casos de escritura sobre un enlace, por aserción: `null is an instance of …`;
    - el test de la costura, con `Class "Generador\Operaciones\EscrituraAtomica" does not exist`;
    - el test de permisos y de directorio enlazado, con `Error: Class … not found`.
  - Con el código de la Tarea 2:
    - `ModuleAddTest.php`: `Tests:    33 warnings (206 assertions)`, exit 0;
    - suite de módulos (`Importador`, `ImportadorUniversal`, `Nucleo`, `AegisFactory`): 868 tests, sin fallos atribuibles. El
      único rojo era `MetaTest › con git en el origen…`, porque la copia no era un repositorio git. Tras `git init` en la copia,
      `MetaTest` pasa;
    - suite de `new`/`add`/presets: `46 warnings`, exit 0;
    - PHPStan de la raíz: `[OK] No errors`;
    - `pint --test` de los 5 archivos: `passed`.
  - En este worktree, cada test que arranca la app sale como *warning* por el `file_get_contents(.env)` que falta (la r1
    registró `25 warnings` en verde). Los conteos aceptan `passed` o `warnings`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón la Tarea 2? No, porque es un arreglo de causa (escribir con temporal más rename sin seguir enlaces), con un solo comportamiento y sin variantes que intercambiar.

- La Tarea 1 ya usa **Memento** en su versión mínima (`instantanea()` y `deshacer()`; regla citada en la r2: «Aplica Memento
  sólo si se cumple alguna de las 2 condiciones de aplicabilidad del sitio; si el caso es único o trivial, una función o una
  rama condicional basta»). La r3 no cambia esa decisión.
- **Proxy o Decorator** sobre el sistema de archivos: **no.** Hay un solo comportamiento: escribir sin seguir enlaces. No hay
  una interfaz de sistema de archivos que envolver; los tres llamadores usan funciones de PHP. Basta una función estática.
- **Strategy** (atómica o directa): **no.** No hay una segunda estrategia que elegir en tiempo de ejecución. Todos los
  llamadores quieren la atómica.
- **Template Method** para el paso 6: **no.** `escribirConDiario()` es una extracción de método para poder probarlo, no una
  jerarquía.

Desviación justificada de «un helper privado»: las escrituras viven en tres clases. `ComandoModule` está en `Consola`,
`ParchearPorAncla` en `Operaciones` (y la usan también `scaffold new`/`add`) y `Meta` en `Generacion`. Un método `private`
no lo pueden llamar las tres. Por eso el helper es **una** clase `final` y `@internal`, con **un** método público estático
(`Generador\Operaciones\EscrituraAtomica::escribir`) y un privado (`sinEnlaces`). Va en `Operaciones`, de la que `Meta` ya
depende (`use Generador\Operaciones\Proyecto`, `Meta.php:9`).

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar, copiar o borrar cualquier `verificacion.txt` (la de la r1, la de la r2, la de la r3 o
  sus espejos). Solo los escribe `verificar.sh`.
- Si la `verificacion.txt` de la r3 tiene un bloque `### VERIFICAR inicio` sin su `fin`, no la toques: escribe `bloqueo.md`
  con la línea y PARA. La serie `i141-atomico-pest-mod` de la r1 quedó abierta. No se cierra ni se toca.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/` ni la
  skill (`/home/cesar/.claude/skills/**`).
- No se agrega `ignoreErrors`, `@phpstan-ignore*`, `treatPhpDocTypesAsCertain: false` ni baseline. `@phpstan-impure` sí, solo
  donde lo indica el plan.
- No crear `.env` para silenciar los avisos de `file_get_contents(.env)`.
- Solo se editan las rutas permitidas de la Tarea 2. No se tocan `generador/Importador/**`, `tests/Generador/Importador/ComandoModuleTest.php`,
  los emisores, `data-py/**` ni `schemas/**`.
- No cambiar la interfaz `Operacion` ni la firma de `ParchearPorAncla`, `Meta::agregarModulo`, `Meta::guardar`,
  `registrarProveedores` ni `deshacer`: los tests de la Tarea 1 las llaman tal cual.
- `Meta::escribirAegis` (`Meta.php:144`) no se toca. No es una escritura de `module add`.
- Si `id -u` es 0 (root) no se corre nada de este plan: escribir `bloqueo.md` y PARAR.
- Los tests no se ajustan después de escribirlos. Si alguno no puede pasar con el código del plan, escribir `bloqueo.md` y PARAR.
- No repetir los pasos de test, rojo, código ni commit de la Tarea 1.

## Docker permitido

No.

## Hooks omitidos

Ninguno.

## Reanudación r3

1. Comprobar `test "$(git rev-parse HEAD)" = "$(git rev-parse 2a5f7f88)"` y que
   `git status --porcelain --untracked-files=no` sale vacío. Si no, `bloqueo.md` y PARA.
2. Tarea 1: **no** se rehace. Solo se corren sus verdes con el slug r3 (abajo), **antes** de empezar la Tarea 2, porque su
   verde de rutas compara `HEAD~1..HEAD` y solo vale sobre `2a5f7f88`.
3. Tarea 2: completa, con TDD.

## Tarea 1: re-verificación de lo ya commiteado (`2a5f7f88`)

El rojo de la Tarea 1 está en la `verificacion.txt` de la r1 (`Tests: 10 failed, 15 warnings`, `exit=2`). Ese `exit=2` es
de tests en *error*, no de infraestructura (ver el Diagnóstico). El revisor lo lee ahí. Verdes con `1`, en este orden, cada
uno con `bash "$S/verificar.sh" i141-fix-module-add-atomico-r3 1 '<cmd>'` y exit 0:

- `test "$(id -u)" != 0`
- `~/bin/carga-segura i141-atomico-r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php`
- `~/bin/carga-segura i141-atomico-r3-pest-mod -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ImportadorUniversalTest.php tests/Generador/Nucleo tests/Generador/AegisFactoryTest.php`
- `~/bin/carga-segura i141-atomico-r3-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
- `~/bin/carga-segura i141-atomico-r3-pest-new -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Nucleo/InfoYAddTest.php tests/Generador/Nucleo/MetaTest.php tests/Generador/Nucleo/OperacionesDeContenidoTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ImportadorUniversalTest.php`
- `! grep -nE "file_put_contents\(.*\) === false" generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php`
- `grep -q "^use Throwable;" generador/Consola/ComandoModule.php`
- `grep -q "catch (Throwable \$e)" generador/Consola/ComandoModule.php`
- `vendor/bin/pint --test generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`
- `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Consola/ComandoModule.php generador/Generacion/Meta.php generador/Operaciones/ParchearPorAncla.php tests/Generador/Importador/ModuleAddTest.php "`
- `! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`

Si un verde falla, `bloqueo.md` y PARA: un arreglo sería un commit nuevo y lo decide el arquitecto.

## Tarea 2: providers.php siempre vigilado, rollback de providers probado y escritura atómica sin seguir enlaces

**Rutas permitidas:** `generador/Operaciones/EscrituraAtomica.php` (nuevo), `generador/Consola/ComandoModule.php`,
`generador/Operaciones/ParchearPorAncla.php`, `generador/Generacion/Meta.php`, `tests/Generador/Importador/ModuleAddTest.php`.

**Pasos**

0. Guardia anti falso rojo (verde previo; si sale distinto de 0, `bloqueo.md` y PARA):
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r3 2 'test "$(id -u)" != 0'`

1. Tests, en `tests/Generador/Importador/ModuleAddTest.php`. Todo en **una sola edición** (un `Edit` o un `Write`): el hook
   de Pint borra un `use` que todavía no se usa.

   a. En los `use` de la cabecera, en orden alfabético: después de `use Generador\Consola\ErrorDeUso;` va
      `use Generador\Generacion\ErrorDeGeneracion;`, y después de `use Generador\Operaciones\ErrorDeOperacion;` va
      `use Generador\Operaciones\EscrituraAtomica;`.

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

it('con proveedor nuevo, si bootstrap/providers.php o la meta no se pueden escribir, la escritura de module add deshace copias, parches y proveedores', function (string $bloqueado, string $mensaje) {
    $dir = $this->proyecto;
    $antes = huellaDelArbolParaModuleAdd($dir);
    $parches = (new ReflectionMethod(ComandoModule::class, 'parchesDeTenant'))->invoke(null, $dir, 'veterinaria', 'Veterinaria');
    $escribir = [
        'app/Modulos/Veterinaria/VeterinariaServiceProvider.php' => "<?php\n// proveedor\n",
        'app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php' => "<?php\n// middleware\n",
        'database/migrations/2026_11_26_102030_veterinaria_0001_create_mascotas_table.php' => "<?php\n// migración\n",
    ];
    $fijos = [Meta::ARCHIVO, 'bootstrap/app.php', 'app/Providers/Filament/AdminPanelProvider.php', 'bootstrap/providers.php'];
    $ruta = "{$dir}/{$bloqueado}";
    chmod($ruta, 0o444);
    $lanzada = null;

    try {
        (new ReflectionMethod(ComandoModule::class, 'escribirConDiario'))->invoke(null, $dir, $fijos, $escribir, ['App\\Modulos\\Veterinaria\\VeterinariaServiceProvider::class'], $parches, proyectoDeOperacionesParaModuleAdd($dir), 'veterinaria', '1.0.0', array_keys($escribir));
    } catch (ErrorDeUso $e) {
        $lanzada = $e->getMessage();
    } finally {
        chmod($ruta, 0o644);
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

it('una escritura de module add no sigue un enlace que apareció después de la comprobación: falla y el archivo externo queda intacto', function (string $relativa, Closure $escribir, string $excepcion, string $mensaje) {
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    $ruta = "{$this->proyecto}/{$relativa}";
    copy($ruta, $externo);
    unlink($ruta);
    symlink($externo, $ruta);
    $externoAntes = (string) file_get_contents($externo);
    $lanzada = null;

    try {
        $escribir($this->proyecto);
    } catch (Throwable $e) {
        $lanzada = $e;
    }
    $externoDespues = (string) file_get_contents($externo);
    $sigueSiendoEnlace = is_link($ruta);
    unlink($externo);

    expect($lanzada)->toBeInstanceOf($excepcion)
        ->and($lanzada?->getMessage())->toBe($mensaje)
        ->and($externoDespues)->toBe($externoAntes)
        ->and($sigueSiendoEnlace)->toBeTrue();
})->with([
    'parche por ancla' => ['bootstrap/app.php', fn (string $dir) => (new ParchearPorAncla('bootstrap/app.php', '->withMiddleware(function (Middleware $middleware) {', "\n        // nuevo\n"))->aplicar(proyectoDeOperacionesParaModuleAdd($dir)), ErrorDeOperacion::class, 'No se pudo escribir bootstrap/app.php.'],
    'meta' => [Meta::ARCHIVO, fn (string $dir) => Meta::agregarModulo($dir, 'veterinaria', '1.0.0', []), ErrorDeGeneracion::class, 'No se pudo escribir '.Meta::ARCHIVO.'.'],
    'proveedores' => ['bootstrap/providers.php', fn (string $dir) => (new ReflectionMethod(ComandoModule::class, 'registrarProveedores'))->invoke(null, "{$dir}/bootstrap/providers.php", ['App\\Modulos\\X\\XServiceProvider::class']), ErrorDeUso::class, 'No se pudo escribir bootstrap/providers.php.'],
]);

it('si el destino pasa a ser un enlace entre la última comprobación y el rename, rename reemplaza el enlace y no escribe fuera', function () {
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    file_put_contents($externo, 'ajeno');
    $ruta = "{$this->proyecto}/bootstrap/app.php";

    $escrito = EscrituraAtomica::escribir($ruta, "nuevo\n", $this->proyecto, function (string $destino) use ($externo): void {
        unlink($destino);
        symlink($externo, $destino);
    });
    $externoDespues = (string) file_get_contents($externo);
    unlink($externo);

    expect($escrito)->toBeTrue()
        ->and($externoDespues)->toBe('ajeno')
        ->and(is_link($ruta))->toBeFalse()
        ->and(is_file($ruta))->toBeTrue()
        ->and(file_get_contents($ruta))->toBe("nuevo\n")
        ->and(glob("{$this->proyecto}/bootstrap/.*.tmp"))->toBe([]);
});

it('EscrituraAtomica conserva los permisos, no deja temporales y rechaza un directorio intermedio enlazado', function () {
    $dir = $this->proyecto;
    chmod("{$dir}/bootstrap/app.php", 0o751);
    $escrito = EscrituraAtomica::escribir("{$dir}/bootstrap/app.php", "x\n", $dir);
    clearstatcache();
    $permisos = fileperms("{$dir}/bootstrap/app.php") & 0o7777;
    $externo = sys_get_temp_dir().'/externo-dir-'.bin2hex(random_bytes(4));
    mkdir($externo);
    symlink($externo, "{$dir}/app/Enlazado");
    $fuera = EscrituraAtomica::escribir("{$dir}/app/Enlazado/A.php", "y\n", $dir);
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
```

   Qué prueba cada test:
   - El caso nuevo `bootstrap/providers.php` corresponde a la objeción 1.
   - El test «con proveedor nuevo…» corresponde a la objeción 2. Recorre el mismo código que ejecuta `agregar()` en su paso 6,
     con su `catch` y su rollback.
   - El test «no sigue un enlace que apareció después de la comprobación» cubre la objeción 3 en cada punto de escritura. El
     enlace aparece después de la comprobación de `agregar()`, porque estos escritores no la ejecutan.
   - El test de la costura comprueba la garantía de `rename()`: un enlace que aparece en el último instante, después de la
     revalidación, se reemplaza y no se sigue. Con el código actual falla, porque no existe la escritura atómica.
   - El último test cubre la conservación de permisos, que no queden temporales y que se rechace un directorio intermedio
     enlazado.

2. Rojo (tests agregados, código sin tocar). Tiene que fallar con exactamente `8 failed` y 25 sin fallar. Si aparece un
   patrón de infraestructura o el conteo es otro, el comando sale 0 y `--rojo` lo marca como no-rojo:
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r3 2 --rojo 'o=$(~/bin/carga-segura i141-atomico-r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php 2>&1); printf "%s\n" "$o"; if printf "%s\n" "$o" | grep -qE "Fatal error|ParseError|Allowed memory size|Could not open input file|No tests found"; then echo INFRA; exit 0; fi; if printf "%s\n" "$o" | grep -qE "Tests: +8 failed, 25 (passed|warnings) \("; then echo ROJO_ESPERADO; exit 1; fi; echo ROJO_DISTINTO; exit 0'`
   Medido en la copia aparte: `Tests:    8 failed, 25 warnings (170 assertions)` y `ROJO_ESPERADO`. Los 8 son:
   - `providers.php` del test de enlaces, que sale 0;
   - 2 de `escribirConDiario`, con `ReflectionException`;
   - 3 de escritura sobre un enlace, por aserción;
   - la costura, con `ReflectionException`/`Error` de clase inexistente;
   - permisos, con `Error: Class … not found`.

3. Código.

   a. Crear `generador/Operaciones/EscrituraAtomica.php`, tal cual:

```php
<?php

declare(strict_types=1);

namespace Generador\Operaciones;

use Closure;

/**
 * Escribe un archivo sin seguir enlaces simbólicos: crea un temporal nuevo en el mismo directorio con
 * fopen «x» (O_CREAT|O_EXCL: falla si ya existe algo con ese nombre, enlace incluido, y no lo sigue),
 * comprueba justo antes del rename que ni el destino ni ningún directorio entre el destino y $raiz sea
 * un enlace, y hace rename(), que reemplaza la entrada del directorio (si el destino pasó a ser un
 * enlace en ese instante, se reemplaza el enlace; no se escribe donde apunta).
 *
 * Qué no garantiza: PHP no tiene openat/renameat ni O_NOFOLLOW/O_DIRECTORY, así que rename() resuelve
 * los directorios intermedios por su nombre. Si otro proceso cambia uno de ellos por un enlace entre la
 * última comprobación y el rename, el rename se hace en el directorio nuevo (normalmente falla porque
 * el temporal no está ahí). Tampoco hay fsync ni bloqueo entre dos procesos que escriban a la vez.
 *
 * @internal usado por module add (ComandoModule), ParchearPorAncla y Meta.
 */
final class EscrituraAtomica
{
    /**
     * true si escribió. false, sin avisos de PHP ni temporales sueltos, si no pudo, si encontró un
     * enlace o si el destino existe y no es un archivo escribible (rename pasaría por encima de un
     * archivo de solo lectura: se respeta el permiso). Conserva los permisos del archivo reemplazado.
     *
     * @param  string|null  $raiz  directorio del proyecto; los intermedios entre él y el destino no pueden ser enlaces
     * @param  (Closure(string): void)|null  $antesDeRenombrar  costura solo para tests: se llama con $ruta entre la última comprobación y el rename
     */
    public static function escribir(string $ruta, string $contenido, ?string $raiz = null, ?Closure $antesDeRenombrar = null): bool
    {
        $directorio = dirname($ruta);
        $raiz = rtrim($raiz ?? $directorio, '/');
        if (! self::sinEnlaces($ruta, $directorio, $raiz)) {
            return false;
        }
        $existe = file_exists($ruta);
        if ($existe && (! is_file($ruta) || ! is_writable($ruta))) {
            return false;
        }
        $temporal = $directorio.'/.'.basename($ruta).'.'.bin2hex(random_bytes(6)).'.tmp';
        $manejador = @fopen($temporal, 'xb');
        if ($manejador === false) {
            return false;
        }
        $escrito = @fwrite($manejador, $contenido);
        fclose($manejador);
        $listo = $escrito === strlen($contenido)
            && (! $existe || @chmod($temporal, fileperms($ruta) & 0o7777))
            && self::sinEnlaces($ruta, $directorio, $raiz);
        if ($listo && $antesDeRenombrar !== null) {
            $antesDeRenombrar($ruta);
        }
        if ($listo && @rename($temporal, $ruta)) {
            return true;
        }
        @unlink($temporal);

        return false;
    }

    /**
     * Ni el destino ni los directorios entre él y la raíz (excluida) son enlaces; el destino cae bajo la raíz.
     * Lee el disco en cada llamada (otro proceso puede cambiarlo entre dos llamadas).
     *
     * @phpstan-impure
     */
    private static function sinEnlaces(string $ruta, string $directorio, string $raiz): bool
    {
        clearstatcache();
        if (is_link($ruta)) {
            return false;
        }
        if ($directorio !== $raiz && ! str_starts_with($directorio.'/', $raiz.'/')) {
            return false;
        }
        for ($actual = $directorio; $actual !== $raiz; $actual = dirname($actual)) {
            if (is_link($actual)) {
                return false;
            }
        }

        return true;
    }
}
```

   b. `generador/Operaciones/ParchearPorAncla.php:45`: reemplazar
      `        if (@file_put_contents($ruta, $nuevo) !== strlen($nuevo)) {` por
      `        if (! EscrituraAtomica::escribir($ruta, $nuevo, $proyecto->destino)) {`
      (mismo espacio de nombres: sin `use`. El `throw` de `:46` no cambia.)

   c. `generador/Generacion/Meta.php`: en la misma edición, agregar `use Generador\Operaciones\EscrituraAtomica;` entre
      `use Generador\Manifiesto\Manifiesto;` y `use Generador\Operaciones\Proyecto;`, y en `:120` reemplazar
      `        if (@file_put_contents($ruta, $json) !== strlen($json)) {` por
      `        if (! EscrituraAtomica::escribir($ruta, $json)) {` (el `throw` de `:121` no cambia).

   d. `generador/Consola/ComandoModule.php`, en una sola edición, porque el hook de Pint borraría el `use` si quedara sin uso:
      - Después de `use Generador\Operaciones\ErrorDeOperacion;` (`:18`), agregar `use Generador\Operaciones\EscrituraAtomica;`.
      - En `:297`, después de la línea `        // Destinos fijos que module add también escribe: ni enlaces ni nada que salga del proyecto.`,
        agregar la línea `        // bootstrap/providers.php se comprueba siempre: se lee aunque no haya proveedores nuevos.`
      - En `:305`, cambiar `        foreach ($fijos as $fijo) {` por
        `        foreach (array_unique([...$fijos, self::ARCHIVO_PROVEEDORES]) as $fijo) {`
      - Reemplazar el bloque de `:310` a `:341` (desde `        $previos = self::instantanea($proyecto, $fijos);` hasta el
        `        }` que cierra el `catch`, inclusive). La línea `// 6) Escribir con diario…` de `:309` se queda, y también el
        `return $this->informarAgregado(...)` de `:343`. El reemplazo es:

```php
        $archivos = array_values($copias);
        sort($archivos, SORT_STRING);
        self::escribirConDiario($proyecto, $fijos, $escribir, $proveedoresNuevos, $parches, $proyectoDeMeta, $slug, $version, $archivos);
```

      - Antes del docblock de `instantanea()` (`:374`), agregar:

```php
    /**
     * Escribe copias, parches, proveedores y meta, en ese orden, cada uno con EscrituraAtomica. Ante
     * cualquier fallo deshace todo lo escrito y lanza ErrorDeUso con el motivo y el resultado del rollback.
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
                self::crearDirectorio(dirname($absoluto), $directorios);
                $creados[] = $absoluto;
                if (! EscrituraAtomica::escribir($absoluto, $contenido, $proyecto)) {
                    throw new ErrorDeUso("No se pudo escribir {$destino}.");
                }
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
            $sinDeshacer = self::deshacer($previos, $creados, $directorios);
            $cierre = $sinDeshacer === []
                ? 'Se deshicieron los cambios: el proyecto quedó como estaba.'
                : "No pude deshacer todo; revisá con git status, git restore (archivos modificados) y git clean -fd (archivos nuevos):\n".implode("\n", $sinDeshacer);

            throw new ErrorDeUso(TextoDeTerminal::parrafo($e->getMessage())."\n{$cierre}", 0, $e);
        }
    }

```

      - En `registrarProveedores()`, `:418`, cambiar `        if (@file_put_contents($ruta, $nuevo) !== strlen($nuevo)) {` por
        `        if (! EscrituraAtomica::escribir($ruta, $nuevo, dirname($ruta, 2))) {`. La raíz es la del proyecto, porque
        la ruta es `<proyecto>/bootstrap/providers.php`.
      - En `deshacer()`, `:444`, cambiar `                    @file_put_contents($ruta, $contenido);` por
        `                    EscrituraAtomica::escribir($ruta, $contenido);`. Su resultado se sigue comprobando en `:446`, como hasta
        ahora.

      Nada más cambia. `$rutaProveedores` (`:288`) se sigue usando en `:289-293`. `escribirConDiario()` es `private static`
      a propósito: el test la llama con `ReflectionMethod` y no se hace pública.

4. Formato: `git add -- generador/Operaciones/EscrituraAtomica.php` y luego `vendor/bin/pint --dirty --format agent`. Solo
   esos cinco archivos deben quedar modificados o nuevos (fuera de `.superpowers/`).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(module): module add escribe por temporal y rename sin seguir enlaces, vigila siempre providers.php y deshace también los parches si providers falla" --only -- generador/Operaciones/EscrituraAtomica.php generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`

6. Verdes con `2` (`bash "$S/verificar.sh" i141-fix-module-add-atomico-r3 2 '<cmd>'`), cada uno con exit 0, en este orden:
   - `test "$(id -u)" != 0`
   - `o=$(~/bin/carga-segura i141-atomico-r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php 2>&1); rc=$?; printf "%s\n" "$o"; test "$rc" = 0 && printf "%s\n" "$o" | grep -qE "Tests: +33 (passed|warnings) \("`
     (los 33 tests corren y ninguno falla ni se omite; medido: `33 warnings (206 assertions)`).
   - `~/bin/carga-segura i141-atomico-r3-pest-mod -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ImportadorUniversalTest.php tests/Generador/Nucleo tests/Generador/AegisFactoryTest.php`
   - `~/bin/carga-segura i141-atomico-r3-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `~/bin/carga-segura i141-atomico-r3-pest-new -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Nucleo/InfoYAddTest.php tests/Generador/Nucleo/MetaTest.php tests/Generador/Nucleo/OperacionesDeContenidoTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ImportadorUniversalTest.php`
     (cubre `ParchearPorAncla` y `Meta::guardar` desde `scaffold new`/`add`, que ahora también escriben de forma atómica)
   - `! grep -n "file_put_contents" generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php`
     (toda escritura de `module add` pasa por `EscrituraAtomica`)
   - `test "$(grep -c "file_put_contents" generador/Generacion/Meta.php)" = 1` (queda solo `escribirAegis`, que no es de `module add`)
   - `test "$(grep -c "EscrituraAtomica::escribir(" generador/Consola/ComandoModule.php)" = 3` (copias, proveedores, `deshacer`)
   - `grep -q "fopen(\$temporal, .xb.)" generador/Operaciones/EscrituraAtomica.php` (sin comillas simples: el comando va
     dentro de las comillas simples de `verificar.sh`)
   - `grep -q "foreach (array_unique(\[...\$fijos, self::ARCHIVO_PROVEEDORES\]) as \$fijo)" generador/Consola/ComandoModule.php`
   - `vendor/bin/pint --test generador/Operaciones/EscrituraAtomica.php generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Consola/ComandoModule.php generador/Generacion/Meta.php generador/Operaciones/EscrituraAtomica.php generador/Operaciones/ParchearPorAncla.php tests/Generador/Importador/ModuleAddTest.php "`
   - `test "$(git rev-parse HEAD~1)" = "$(git rev-parse 2a5f7f88)"`
   - `! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`

7. Final (con `final`, tras los verdes de las tareas 1 y 2), cada uno con
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r3 final '<cmd>'`:
   - `~/bin/carga-segura i141-atomico-r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php`
   - `~/bin/carga-segura i141-atomico-r3-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

## Criterios de aceptación

- Dos commits sobre `0b4644e4`: `2a5f7f88` (Tarea 1, 4 rutas) y uno nuevo (Tarea 2, exactamente las 5 rutas permitidas).
  No cambian `schemas/**`, `data-py/**`, `.github/**`, `generador/Importador/**` ni los emisores.
- `bootstrap/providers.php` como enlace se rechaza siempre, haya o no proveedores nuevos, con exit 1, sin tocar el archivo
  externo y con el árbol idéntico.
- Si `bootstrap/providers.php` o la meta no se pueden escribir durante la escritura de `module add`, se deshacen copias,
  parches y proveedores: árbol idéntico y `git status --porcelain` vacío.
- Toda escritura de `module add` (copias, parches por ancla, `bootstrap/providers.php`, meta y restauración) pasa por
  `EscrituraAtomica::escribir`, con este comportamiento:
  - el temporal se crea con `fopen 'x'` en el mismo directorio;
  - antes de crearlo y justo antes del `rename` se revalida que ni el destino ni los directorios intermedios del proyecto
    sean enlaces;
  - el destino se reemplaza con `rename`;
  - un destino que es un enlace no se sigue nunca: se rechaza, o, si aparece después de la revalidación, el `rename` lo
    reemplaza;
  - se conservan los permisos y no quedan temporales;
  - un archivo de solo lectura no se reemplaza.
- `verificacion.txt` de la r3 tiene:
  - los verdes de la Tarea 1 con `1`;
  - el `test "$(id -u)" != 0` y el rojo de la Tarea 2 con `2`: `ROJO_ESPERADO` con `8 failed, 25 …`;
  - todos los verdes con `2` y con `final`, con `exit=0`.

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

Tras empujar `fix/i141-module-add-atomico` y abrir su PR a develop, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh i141-fix-module-add-atomico-r3 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'

Tiene que salir con 0 (todos los checks en verde, salvo los de firma y provenance, que no corren en PR).

## Fuera de alcance

- **Límites del TOCTOU que PHP no permite cerrar.** No se declaran resueltos:
  - Si otro proceso cambia por un enlace un *directorio intermedio* del proyecto entre la última revalidación y el
    `rename()`, el `rename` resuelve la ruta nueva. Lo normal es que falle porque el temporal no está ahí, y el rollback
    corre. Pero un atacante que además replique el nombre aleatorio del temporal en el destino del enlace podría dejar ese
    archivo dentro del directorio enlazado. Cerrarlo exige `openat`/`renameat` con descriptor de directorio y
    `O_NOFOLLOW|O_DIRECTORY`, y PHP no los expone (`dio` no está en el runtime).
  - `crearDirectorio()` usa `mkdir`, que también resuelve por nombre. Los directorios nuevos nacen dentro de la ruta ya
    comprobada.
  - Modelo de amenaza: un proceso local con permiso de escritura en el proyecto. Ese proceso ya puede modificar el proyecto
    directamente. Lo que se evita es que `module add` escriba *fuera* del proyecto a través de un enlace.
- `fsync` del archivo y del directorio. Atomicidad ante muerte del proceso (SIGKILL, corte de luz): el rollback corre en el
  mismo proceso y sigue valiendo el árbol git limpio como vuelta atrás manual.
- Bloqueo contra dos `module add` simultáneos sobre el mismo proyecto.
- `Meta::escribirAegis` (`Meta.php:144`) y otras escrituras de `scaffold new`/`add` que no pasan por `ParchearPorAncla` ni por `Meta::guardar`.
- La prueba por la CLI de un módulo con `ServiceProvider`: hace falta un emisor que lo genere (`generador/Importador/**`,
  fuera de las rutas). La cubre `escribirConDiario()`.
- Cambiar la interfaz `Operacion`, el verificador de módulos o el formato de la meta.
- Los avisos `file_get_contents(.env)` de la suite en el worktree.
- Push, PR a develop y final remoto: los hace el arquitecto; el merge, dev-8e.

## Crítica para sellar

Crítica de otra casa a la r2 (Copilot cuenta 2, modelo `auto`, `critica-otra-casa.md`, veredicto `CRITICA: OBJECIONES`).
Las 3 objeciones quedan incorporadas:

1. **Falta `bootstrap/providers.php` en el test de enlaces** (r2 `:326-351`; código `ComandoModule.php:299-306`).
   Incorporada:
   - nuevo caso `'bootstrap/providers.php'` en el dataset (paso 1b);
   - el código comprueba `ARCHIVO_PROVEEDORES` siempre, con `array_unique([...$fijos, self::ARCHIVO_PROVEEDORES])` (paso 3d),
     porque se lee en `:288-293` aunque no haya proveedores nuevos;
   - en la copia aparte, el caso falla con el código actual (sale 0) y pasa con el nuevo.
2. **El fallo de providers no se verifica de extremo a extremo por el rollback de `agregar()`** (`ModuleAddTest.php:367-377`).
   Incorporada, con una aclaración: por la CLI es imposible, porque ningún emisor produce un `ServiceProvider` y
   `Compilador.php:198-202` rechaza archivos no emitidos, así que el módulo no pasa `module verify`. Se extrae el paso 6
   completo a `escribirConDiario()`, que es exactamente lo que `agregar()` ejecuta, con su `catch` y su rollback. El test
   (paso 1c) lo recorre con copias reales, los parches reales de `parchesDeTenant`, un proveedor y `providers.php` o la meta
   en 0444. Exige el mensaje, «Se deshicieron los cambios», huella del árbol idéntica y `git status` vacío. El orden pasa a
   copias → parches → proveedores → meta, para que el fallo de `providers.php` también deshaga parches. El caso de la meta
   deshace además `providers.php`. Los tests por la CLI de la Tarea 1 (`:280-303`) siguen cubriendo el mismo `catch` para el
   panel, la migración y la meta.
3. **TOCTOU entre la comprobación de enlaces y la escritura** (`ParchearPorAncla.php:44-46`, `ComandoModule.php:318`,
   `Meta.php:120`). Incorporada como arreglo, no como exclusión, por orden de dev-8e:
   - toda escritura de `module add` pasa por `EscrituraAtomica::escribir`: temporal con `fopen 'x'`, revalidación sin seguir
     enlaces justo antes del `rename` y `rename` que reemplaza el enlace en vez de seguirlo;
   - tests: los 3 escritores ante un destino que ya es un enlace (fallan hoy por aserción), la costura `$antesDeRenombrar`,
     que pone el enlace después de la revalidación y comprueba que el `rename` lo reemplaza sin tocar el externo, y el
     directorio intermedio enlazado;
   - qué garantiza y qué no queda escrito en el docblock de la clase y en `## Fuera de alcance` (directorio intermedio entre
     la revalidación y el `rename`).

Conteo del rojo: 8 casos nuevos fallan (1 + 2 + 3 + 1 + 1) sobre 33. Fue medido en una copia aparte, no supuesto.

PLAN_LISTO
