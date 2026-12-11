# Plan `i141-fix-module-add-atomico`: `scaffold module add` deja el proyecto a medias si una escritura falla (PR #141)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-i141-module-add`, rama `fix/i141-module-add-atomico`, nueva desde `origin/develop` 0b4644e4 (re-anclado por dev-da el 6-dic: las 4 rutas del plan son idénticas entre 45df1177 y develop; `git diff --stat` vacío).
Origen: revisión de otra casa, `~/Dev/reports/personal/hefesto-141-revision-otra-casa/TRIAJE.md` (fila N3, F02).
Constructor: Sonnet por la opción B (no sensible; MiniMax sin saldo el 6-dic). Revisa Copilot cuenta 2 (otra casa).
Este plan no se versiona.

**Base:** PR propio contra develop, independiente de los demás fixes de #141 (no toca el fixture veterinaria). Todas las comprobaciones de commit son relativas (`HEAD~1`). Antes de empezar: `git status --porcelain` vacío y `git merge-base --is-ancestor 0b4644e4 HEAD`.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en `critica-codex.txt`
(veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:

1. Test que hace fallar `bootstrap/providers.php` (método `registrarProveedores` extraído; ningún emisor genera un
   ServiceProvider, así que se prueba directo).
2. Test directo de `ParchearPorAncla` con archivo legible y no escribible (discrimina el retorno de `file_put_contents`,
   que `verificar()` no cubre) y los tests de extremo a extremo exigen sin `Warning` ni `file_put_contents(`.
3. El test de repetición afirma exit 1, mensaje y huella idéntica del primer intento antes del segundo.
4. Test de `deshacer()` con restos (lista lo que no pudo); `deshacer()` compara contenido y tipo tras restaurar.
5. Enlaces simbólicos: se rechazan los destinos fijos (parches, providers, meta) antes de escribir, `instantanea()` y
   `deshacer()` no los siguen; test con destino enlazado hacia fuera sin tocar el archivo externo.
6. Falso rojo bajo root: verde previo `test "$(id -u)" != 0`; si corre como root el constructor escribe `bloqueo.md` y para.
7. `vendor/bin/pint --dirty --format agent` antes del commit; `pint --test` como verde.
8. Secuencia: octavo, después de i141-fix-importer-py, nada en paralelo, comprobaciones relativas.

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

El comando es `generador/Consola/ComandoModule.php` (el TRIAJE lo cita sin el prefijo `Consola/`; `Importador/` no
tiene `ComandoModule.php`). `agregar()` comprueba todo antes de escribir (pasos 1-5, `:190-292`) y luego, en el paso 6
(`:294-318`), escribe sin red:

- `:300-302` sí comprueba `file_put_contents(...) === false` de los archivos copiados, pero lanza sin deshacer los ya
  copiados ni los directorios creados con `mkdir` (`:297`): el proyecto queda con parte del módulo y sin entrada en
  `.scaffold-meta.json`.
- `:308` (`bootstrap/providers.php`) ignora el retorno de `file_put_contents`.
- `:311-314` aplica los parches uno a uno: si el segundo falla, el primero ya está escrito en disco.
- `generador/Operaciones/ParchearPorAncla.php:44` ignora el retorno de `file_put_contents`: un archivo no escribible
  da un aviso de PHP y la excepción engañosa de `verificar()` («tenía que estar exactamente una vez ... y está 0»)
  porque el parche nunca se escribió.
- `generador/Generacion/Meta.php:119` (`guardar`, usado por `agregarModulo` en `:113`) ignora el retorno: si la meta no
  se puede escribir, `module add` sale 0 con el módulo copiado y sin registrar en la meta (reproducido en la copia
  aparte: salida `ok:true`, exit 0 y archivos copiados con `.scaffold-meta.json` de solo lectura).
- Los únicos errores que hoy se capturan en `execute()` (`:78`) son `ErrorDeUso|ErrorDeGeneracion|ErrorDeIr|ErrorDeOperacion`;
  cualquier otro `Throwable` a mitad de la escritura saldría con traza y sin rollback.
- Árbol git limpio (`exigirArbolLimpio`, `:351`) es el seguro actual, pero solo sirve si la persona sabe hacer `git
  clean`/`git restore`; el mensaje de error no lo dice y el módulo a medias no se distingue de uno completo.
- Rojo reproducido en copia aparte (`git worktree add --detach` sobre 884a65ec, y otra vez el 6-dic sobre develop 0b4644e4 con el mismo resultado, vendor copiado, quitada al terminar)
  con los tests de la Tarea 1 y el código sin tocar: fallan los 10 casos nuevos (3 de la tabla de fallos, repetición, 3
  de enlaces, `ParchearPorAncla`, providers y `deshacer`).
- Con el código de la Tarea 1 en la misma copia: pasan los 10 casos nuevos y los 25 de `ModuleAddTest.php`;
  `tests/Generador/Importador`, `ImportadorUniversalTest`, `Nucleo` y `AegisFactoryTest` (718 pruebas en 884a65ec; no re-contadas en develop), `pint --test` y
  PHPStan de la raíz sin errores. Las advertencias `file_get_contents(.env)` son del entorno (el worktree no tiene
  `.env`), no del plan; no se crea `.env`.
- Los permisos de solo lectura no frenan a root: los tests de permisos se omiten con `posix_geteuid() === 0` y
  `--fail-on-skipped` los vuelve rojos. Para que un rojo no sea falso, antes del rojo va un verde `test "$(id -u)" != 0`;
  si corre como root, el constructor escribe `bloqueo.md` y PARA. La CI de GitHub corre sin root.
- Enlaces: `exigirDentroDelProyecto()` (`:367`) solo se aplicaba a los destinos copiados (`:253-255`); los destinos fijos
  (`bootstrap/app.php`, panel, `bootstrap/providers.php`, meta) se leían y escribían siguiendo enlaces
  (`Proyecto::ruta()` en `Operaciones/Proyecto.php:40-47` no mira enlaces).
- Ningún emisor genera un `ServiceProvider` (grep de `ServiceProvider` en `generador/Importador`: vacío), así que la rama
  de `providers.php` no se alcanza con un módulo válido de extremo a extremo: se extrae a `registrarProveedores()` y se
  prueba con `ReflectionMethod`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? Sí: Memento en su versión mínima (array privado y dos métodos estáticos); Command no.

REGLA DE CONVENIENCIA (Memento, https://refactoring.guru/es/design-patterns/memento): «Aplica Memento sólo si se cumple alguna de las 2 condiciones de aplicabilidad del sitio; si el caso es único o trivial, una función o una rama condicional basta». Se cumple la primera condición (producir instantáneas del estado para restaurar un estado previo): `module add` escribe varios archivos y, si falla a medias, debe restaurar cada uno a su contenido anterior.

- **Command** (cada escritura como objeto con `ejecutar()`/`deshacer()`): **no.** Hay tres tipos de efecto (crear
  archivo, parchar archivo existente, crear directorio) y los parches ya son objetos propios (`ParchearPorAncla`, interfaz
  `Operacion` compartida con `scaffold new`/`add`). Un Command por escritura obligaría a tocar esa interfaz, que usan los
  presets, y a una jerarquía nueva para un solo llamador.
- **Memento** (guardar el estado para restaurarlo): **sí, en su versión mínima.** `instantanea()` es el memento: un
  `array<ruta, contenido>` de los destinos fijos que este `module add` va a modificar (de entre panel, `bootstrap/app.php`,
  `bootstrap/providers.php` y meta), más dos listas de lo que se creó (archivos y directorios). Sin clase propia: no hay
  invariantes que encapsular ni más de un uso, así que un array privado y dos métodos estáticos bastan.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/`
  ni la skill (`/home/cesar/.claude/skills/**`).
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`.
- No crear `.env` para silenciar los avisos de `file_get_contents(.env)`.
- Solo se editan las rutas permitidas. En particular no se tocan `generador/Importador/VerificadorDeModulo.php`,
  `generador/Importador/Compilador.php` ni `tests/Generador/Importador/ComandoModuleTest.php` (fuera de alcance de este plan), ni los emisores, `data-py/**` ni `schemas/**`.
- No cambiar la interfaz `Operacion` ni la firma pública de `ParchearPorAncla`, `Meta::agregarModulo` ni `Meta::guardar`
  (privada): solo comprobar el retorno de la escritura.
- Si `id -u` es 0 (root) no se corre nada de este plan: escribir `bloqueo.md` y PARAR.
- Los tests no se ajustan después de escribirlos. Si alguno no puede pasar con el código del plan, escribir
  `bloqueo.md` y PARAR.

## Hooks omitidos

Ninguno.

## Reanudación r2 (arquitecto, pausa del 6-dic)

En la pausa del 6-dic, la orden de dev-8e detuvo por PID al constructor de la r1. Quedó un bloque `### VERIFICAR inicio` sin `fin` en la `verificacion.txt` de la r1: la serie `i141-atomico-pest-mod`. Esa evidencia ya no se puede cerrar. Estado heredado:
- El commit de la Tarea 1 ya existe: `2a5f7f88`, con `HEAD~1` igual a `0b4644e4`. El árbol está limpio.
- El rojo de la Tarea 1 está en la evidencia de la r1. Salió con `exit=2`, que en la r1 era un error de recolección o de carga y no el rojo por aserción. **No se rehace**, porque el código ya está commiteado. El revisor debe leer la salida literal del rojo en la `verificacion.txt` de la r1 y confirmar que falló por el defecto, no por la infraestructura.

Qué hace el constructor en la r2:
1. Comprueba `test "$(git rev-parse HEAD)" = "$(git rev-parse 2a5f7f88)"` y que `git status --porcelain --untracked-files=no` sale vacío. Si no se cumple, bloqueo.md y PARA.
2. **No** repitas los pasos de test, rojo, código ni commit de la Tarea 1. Corre **todos** sus verdes, en el orden del plan y con el slug `i141-fix-module-add-atomico-r2`. Después corre los criterios de aceptación y la verificación final. Si un verde falla, bloqueo.md y PARA. Un arreglo sería un commit nuevo y lo decide el arquitecto.
3. Nunca edites ni borres la `verificacion.txt` de la r1 ni su espejo.

## Tarea 1 — `module add` comprueba cada escritura, rechaza enlaces y deshace todo ante un fallo

**Rutas permitidas:** `generador/Consola/ComandoModule.php`, `generador/Operaciones/ParchearPorAncla.php`,
`generador/Generacion/Meta.php`, `tests/Generador/Importador/ModuleAddTest.php`.

**Pasos**

0. Guardia anti falso rojo (verde previo; si sale distinto de 0, escribir `bloqueo.md` y PARAR):
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r2 1 'test "$(id -u)" != 0'`

1. En `tests/Generador/Importador/ModuleAddTest.php`: agregar a los `use` de cabecera, en su orden alfabético,
   `use Generador\Consola\ComandoModule;`, `use Generador\Consola\ErrorDeUso;`,
   `use Generador\Operaciones\ErrorDeOperacion;` y `use Generador\Operaciones\ParchearPorAncla;`. Los cuatro `use` y
   los tests se escriben en LA MISMA edición (un solo `Edit`/`Write`): el hook de Pint borra un `use` que todavía no
   se usa, y sin ellos `ComandoModule::class` y `ErrorDeUso::class` apuntarían a clases globales inexistentes. Los
   tests van al final del archivo (tras el test de `modulo.tsp`), tal cual:

```php

/**
 * Huella del árbol del proyecto (sin .git): ruta => «dir», «enlace» o sha1 del contenido. Dos huellas
 * iguales significan árbol idéntico, directorios incluidos.
 *
 * @return array<string, string>
 */
function huellaDelArbolParaModuleAdd(string $raiz): array
{
    $huella = [];
    $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS), RecursiveIteratorIterator::SELF_FIRST);
    foreach ($it as $info) {
        $relativa = substr($info->getPathname(), strlen($raiz) + 1);
        if ($relativa === '.git' || str_starts_with($relativa, '.git/')) {
            continue;
        }
        $huella[$relativa] = $info->isLink() ? 'enlace' : ($info->isDir() ? 'dir' : sha1((string) file_get_contents($info->getPathname())));
    }
    ksort($huella);

    return $huella;
}

/** Los permisos de solo lectura no frenan a root: sin ellos estos tests no prueban nada. */
function sinPermisosDeRootParaModuleAdd(): bool
{
    return seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null) || (function_exists('posix_geteuid') && posix_geteuid() === 0);
}

it('si una escritura falla a medias, deshace archivos copiados, parches y meta: el árbol queda idéntico', function (string $bloqueado, int $modo, int $modoOriginal, string $mensaje) {
    $antes = huellaDelArbolParaModuleAdd($this->proyecto);
    $ruta = "{$this->proyecto}/{$bloqueado}";
    chmod($ruta, $modo);

    try {
        $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    } finally {
        chmod($ruta, $modoOriginal);
    }

    expect($p->getExitCode())->toBe(1, $p->getOutput().$p->getErrorOutput())
        ->and($p->getOutput())->toBe('')
        ->and($p->getErrorOutput())->toContain($mensaje)
        ->and($p->getErrorOutput())->toContain('Se deshicieron los cambios')
        ->and($p->getErrorOutput())->not->toContain('Warning')
        ->and($p->getErrorOutput())->not->toContain('file_put_contents(')
        ->and(huellaDelArbolParaModuleAdd($this->proyecto))->toBe($antes)
        ->and(gitDeModuleAdd($this->proyecto, 'status', '--porcelain')->getOutput())->toBe('');
})->with([
    'el segundo parche (panel) no se puede escribir' => ['app/Providers/Filament/AdminPanelProvider.php', 0o444, 0o644, 'AdminPanelProvider.php'],
    'una migración no se puede escribir' => ['database/migrations', 0o555, 0o755, 'database/migrations'],
    'la meta no se puede escribir' => [Meta::ARCHIVO, 0o444, 0o644, Meta::ARCHIVO],
])->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'module add exige git y permisos que root ignora');

it('tras un fallo deshecho se puede repetir module add y entra completo', function () {
    $antes = huellaDelArbolParaModuleAdd($this->proyecto);
    $ruta = "{$this->proyecto}/app/Providers/Filament/AdminPanelProvider.php";
    chmod($ruta, 0o444);
    try {
        $primero = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    } finally {
        chmod($ruta, 0o644);
    }

    expect($primero->getExitCode())->toBe(1, $primero->getOutput().$primero->getErrorOutput())
        ->and($primero->getErrorOutput())->toContain('Se deshicieron los cambios')
        ->and(huellaDelArbolParaModuleAdd($this->proyecto))->toBe($antes);

    $segundo = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');

    expect($segundo->getExitCode())->toBe(0, $segundo->getErrorOutput())
        ->and(Meta::leer($this->proyecto)['modulos']['veterinaria']['version'])->toBe('1.0.0');
})->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'module add exige git y permisos que root ignora');

it('un destino fijo que es un enlace hacia fuera del proyecto se rechaza sin tocar el archivo externo', function (string $relativa) {
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    $ruta = "{$this->proyecto}/{$relativa}";
    copy($ruta, $externo);
    unlink($ruta);
    symlink($externo, $ruta);
    gitDeModuleAdd($this->proyecto, 'add', '-A');
    gitDeModuleAdd($this->proyecto, 'commit', '-qm', 'destino enlazado');
    $antes = huellaDelArbolParaModuleAdd($this->proyecto);
    $externoAntes = (string) file_get_contents($externo);

    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    $externoDespues = (string) file_get_contents($externo);
    unlink($externo);

    expect($p->getExitCode())->toBe(1, $p->getOutput().$p->getErrorOutput())
        ->and($p->getOutput())->toBe('')
        ->and($p->getErrorOutput())->toContain("{$relativa} es un enlace simbólico")
        ->and($externoDespues)->toBe($externoAntes)
        ->and(huellaDelArbolParaModuleAdd($this->proyecto))->toBe($antes)
        ->and(gitDeModuleAdd($this->proyecto, 'status', '--porcelain')->getOutput())->toBe('');
})->with([
    'panel' => ['app/Providers/Filament/AdminPanelProvider.php'],
    'bootstrap/app.php' => ['bootstrap/app.php'],
    'meta' => [Meta::ARCHIVO],
])->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('ParchearPorAncla comprueba la escritura: un archivo legible pero no escribible lanza y no se toca', function () {
    $proyecto = new Proyecto(origen: base_path(), destino: $this->proyecto, nombre: 'Clinica', slug: 'clinica', entidad: Entidad::Hefesto, puertoApp: 8201, puertoDb: 8202);
    $ruta = "{$this->proyecto}/bootstrap/app.php";
    $antes = (string) file_get_contents($ruta);
    chmod($ruta, 0o444);

    try {
        (new ParchearPorAncla('bootstrap/app.php', '->withMiddleware(function (Middleware $middleware) {', "\n        // nuevo\n"))->aplicar($proyecto);
    } finally {
        chmod($ruta, 0o644);
        expect((string) file_get_contents($ruta))->toBe($antes);
    }
})->throws(ErrorDeOperacion::class, 'No se pudo escribir bootstrap/app.php.')
    ->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'permisos que root ignora');

it('registrar proveedores comprueba la escritura de bootstrap/providers.php', function () {
    $ruta = "{$this->proyecto}/bootstrap/providers.php";
    chmod($ruta, 0o444);

    try {
        (new ReflectionMethod(ComandoModule::class, 'registrarProveedores'))->invoke(null, $ruta, ['App\\Modulos\\X\\XServiceProvider::class']);
    } finally {
        chmod($ruta, 0o644);
    }
})->throws(ErrorDeUso::class, 'No se pudo escribir bootstrap/providers.php.')
    ->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'permisos que root ignora');

it('deshacer lista lo que no pudo restaurar, sin seguir enlaces ni dar por bueno un tipo distinto', function () {
    $dir = $this->proyecto;
    $externo = sys_get_temp_dir().'/externo-'.bin2hex(random_bytes(4));
    file_put_contents($externo, 'ajeno');
    mkdir("{$dir}/cerrado", 0o755);
    file_put_contents("{$dir}/cerrado/creado.txt", 'x');
    mkdir("{$dir}/ahora-dir");
    symlink($externo, "{$dir}/enlazado");
    file_put_contents("{$dir}/cambiado.txt", 'otro');
    file_put_contents("{$dir}/bien.txt", 'distinto');
    chmod("{$dir}/cerrado", 0o555);
    $deshacer = new ReflectionMethod(ComandoModule::class, 'deshacer');

    try {
        $fallos = $deshacer->invoke(null, [
            "{$dir}/ahora-dir" => 'era archivo',
            "{$dir}/enlazado" => 'original',
            "{$dir}/cambiado.txt" => 'otro',
            "{$dir}/bien.txt" => 'restaurado',
        ], ["{$dir}/cerrado/creado.txt"], ["{$dir}/cerrado"]);
    } finally {
        chmod("{$dir}/cerrado", 0o755);
    }
    $externoDespues = (string) file_get_contents($externo);
    unlink($externo);

    expect($fallos)->toBe(["{$dir}/ahora-dir", "{$dir}/enlazado", "{$dir}/cerrado/creado.txt", "{$dir}/cerrado"])
        ->and($externoDespues)->toBe('ajeno')
        ->and(file_get_contents("{$dir}/bien.txt"))->toBe('restaurado');
})->skip(fn (): bool => sinPermisosDeRootParaModuleAdd(), 'permisos que root ignora');
```

2. Rojo (tests agregados, código sin tocar; corre como no-root gracias al paso 0):
   `bash "$S/verificar.sh" i141-fix-module-add-atomico-r2 1 --rojo '~/bin/carga-segura i141-atomico-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php'`
   → el comando sale 1 y fallan los 10 casos nuevos (ninguno omitido).

3. Editar:

   a. `generador/Operaciones/ParchearPorAncla.php:44`: reemplazar la línea
      `file_put_contents($ruta, substr($contenido, 0, $posicion).$this->inserta.substr($contenido, $posicion));` por:

```php
        $nuevo = substr($contenido, 0, $posicion).$this->inserta.substr($contenido, $posicion);
        if (@file_put_contents($ruta, $nuevo) !== strlen($nuevo)) {
            throw new ErrorDeOperacion("No se pudo escribir {$this->archivo}.");
        }
```

   b. `generador/Generacion/Meta.php:119` (método privado `guardar`): reemplazar la línea
      `file_put_contents($ruta, json_encode($datos, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)."\n");` por:

```php
        $json = json_encode($datos, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)."\n";
        if (@file_put_contents($ruta, $json) !== strlen($json)) {
            throw new ErrorDeGeneracion('No se pudo escribir '.basename($ruta).'.');
        }
```

      (`ErrorDeGeneracion` está en el mismo espacio de nombres `Generador\Generacion`: no lleva `use`.)

   c. `generador/Consola/ComandoModule.php`:

      - Después de `use Symfony\Component\Process\Process;` agregar la línea `use Throwable;`, en la MISMA edición que
        el bloque `// 6)` de más abajo (si se escribe antes, el hook de Pint la borra por no usarse y `catch (Throwable $e)`
        pasaría a ser `Generador\Consola\Throwable`, que no atrapa nada).
      - Junto a las constantes `ARCHIVO_APP` y `ARCHIVO_PANEL` (`:48-50`) agregar
        `private const string ARCHIVO_PROVEEDORES = 'bootstrap/providers.php';`.
      - En el docblock de `agregar()` (`:180-181`), después de «si algo falla, el proyecto queda como estaba.»,
        agregar: «Si una escritura falla, deshace todo lo escrito.». En el comentario del paso 3 (`:218`), cambiar «Árbol
        git limpio: si algo falla a medias, git es la vuelta atrás.» por «Árbol git limpio: vuelta atrás manual si el
        proceso muere a mitad (el rollback en proceso cubre los fallos de escritura).».
      - En `:285` cambiar `$rutaProveedores = "{$proyecto}/bootstrap/providers.php";` por
        `$rutaProveedores = "{$proyecto}/".self::ARCHIVO_PROVEEDORES;`.
      - Justo antes de la línea `$proyectoDeMeta = $parches === [] ? null : ...` (`:292`) agregar:

```php
        // Destinos fijos que module add también escribe: ni enlaces ni nada que salga del proyecto.
        $fijos = [Meta::ARCHIVO];
        if ($parches !== []) {
            array_push($fijos, self::ARCHIVO_APP, self::ARCHIVO_PANEL);
        }
        if ($proveedoresNuevos !== []) {
            $fijos[] = self::ARCHIVO_PROVEEDORES;
        }
        foreach ($fijos as $fijo) {
            self::exigirDentroDelProyecto("{$proyecto}/{$fijo}", $raizReal, $fijo);
        }
```

      - Reemplazar todo el bloque `// 6) Escribir.` (`:294-318`, desde esa línea hasta `Meta::agregarModulo(...)`
        inclusive; el `return $this->informarAgregado(...)` que sigue NO cambia) por:

```php
        // 6) Escribir con diario: ante cualquier fallo se deshace todo lo escrito.
        $previos = self::instantanea($proyecto, $fijos);
        $creados = [];
        $directorios = [];
        try {
            foreach ($escribir as $destino => $contenido) {
                $absoluto = "{$proyecto}/{$destino}";
                self::crearDirectorio(dirname($absoluto), $directorios);
                $creados[] = $absoluto;
                if (@file_put_contents($absoluto, $contenido) !== strlen($contenido)) {
                    throw new ErrorDeUso("No se pudo escribir {$destino}.");
                }
            }
            if ($proveedoresNuevos !== []) {
                self::registrarProveedores($rutaProveedores, $proveedoresNuevos);
            }
            if ($proyectoDeMeta !== null) {
                foreach ($parches as $parche) {
                    $parche->aplicar($proyectoDeMeta);
                    $parche->verificar($proyectoDeMeta);
                }
            }
            $archivos = array_values($copias);
            sort($archivos, SORT_STRING);
            Meta::agregarModulo($proyecto, $slug, $version, $archivos);
        } catch (Throwable $e) {
            $sinDeshacer = self::deshacer($previos, $creados, $directorios);
            $cierre = $sinDeshacer === []
                ? 'Se deshicieron los cambios: el proyecto quedó como estaba.'
                : "No pude deshacer todo; revisá con git status, git restore (archivos modificados) y git clean -fd (archivos nuevos):\n".implode("\n", $sinDeshacer);

            throw new ErrorDeUso(TextoDeTerminal::parrafo($e->getMessage())."\n{$cierre}", 0, $e);
        }
```

      - Antes de `private static function exigirArbolLimpio` agregar:

```php
    /**
     * Contenido actual de los destinos fijos que este module add va a modificar (los que ya existen). Los enlaces
     * ya los rechazó `exigirDentroDelProyecto()` sobre esos mismos destinos antes de llegar acá.
     *
     * @param  list<string>  $relativas
     * @return array<string, string> ruta absoluta => contenido
     */
    private static function instantanea(string $proyecto, array $relativas): array
    {
        $previos = [];
        foreach ($relativas as $relativa) {
            $ruta = "{$proyecto}/{$relativa}";
            if (is_file($ruta)) {
                $previos[$ruta] = (string) file_get_contents($ruta);
            }
        }

        return $previos;
    }

    /**
     * Crea el directorio y los que falten por encima, apuntando solo los que creó.
     *
     * @param  list<string>  $creados
     */
    private static function crearDirectorio(string $directorio, array &$creados): void
    {
        if (is_dir($directorio)) {
            return;
        }
        self::crearDirectorio(dirname($directorio), $creados);
        if (! @mkdir($directorio, 0o755) && ! is_dir($directorio)) {
            throw new ErrorDeUso("No se pudo crear el directorio {$directorio}.");
        }
        $creados[] = $directorio;
    }

    /** @param  list<string>  $nuevos */
    private static function registrarProveedores(string $ruta, array $nuevos): void
    {
        $texto = (string) file_get_contents($ruta);
        $posicion = (int) strrpos($texto, '];');
        $lineas = implode('', array_map(static fn (string $clase): string => "    \\{$clase},\n", $nuevos));
        $nuevo = substr($texto, 0, $posicion).$lineas.substr($texto, $posicion);
        if (@file_put_contents($ruta, $nuevo) !== strlen($nuevo)) {
            throw new ErrorDeUso('No se pudo escribir '.self::ARCHIVO_PROVEEDORES.'.');
        }
    }

    /**
     * Vuelve el proyecto a como estaba: restaura lo parchado, borra lo copiado y quita los
     * directorios que creó (del más hondo al más alto). Nunca sigue un enlace y comprueba el
     * resultado de cada paso, no su intento. Devuelve lo que no pudo deshacer.
     *
     * @param  array<string, string>  $previos
     * @param  list<string>  $creados
     * @param  list<string>  $directorios
     * @return list<string>
     */
    private static function deshacer(array $previos, array $creados, array $directorios): array
    {
        $fallos = [];
        foreach ($previos as $ruta => $contenido) {
            if (is_link($ruta)) {
                $fallos[] = $ruta;

                continue;
            }
            if (! is_file($ruta) || (string) file_get_contents($ruta) !== $contenido) {
                if (! is_dir($ruta)) {
                    @file_put_contents($ruta, $contenido);
                }
                if (! is_file($ruta) || (string) file_get_contents($ruta) !== $contenido) {
                    $fallos[] = $ruta;
                }
            }
        }
        foreach ($creados as $ruta) {
            if (is_link($ruta) || file_exists($ruta)) {
                @unlink($ruta);
            }
            if (is_link($ruta) || file_exists($ruta)) {
                $fallos[] = $ruta;
            }
        }
        foreach (array_reverse($directorios) as $directorio) {
            if (is_dir($directorio)) {
                @rmdir($directorio);
            }
            if (is_dir($directorio)) {
                $fallos[] = $directorio;
            }
        }

        return $fallos;
    }
```

      Nada más cambia en el archivo. `deshacer()` es `private static` a propósito: el test la llama con
      `ReflectionMethod`; no se hace pública.

4. Formato: `vendor/bin/pint --dirty --format agent` (solo esos cuatro archivos deben quedar modificados).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(module): module add comprueba cada escritura, rechaza enlaces y deshace archivos, parches y meta si algo falla" --only -- generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`

6. Verdes con `1` (`bash "$S/verificar.sh" i141-fix-module-add-atomico-r2 1 '<cmd>'`), cada uno con exit 0, en este orden:
   - `test "$(id -u)" != 0`
   - `~/bin/carga-segura i141-atomico-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php`
   - `~/bin/carga-segura i141-atomico-pest-mod -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ImportadorUniversalTest.php tests/Generador/Nucleo tests/Generador/AegisFactoryTest.php`
   - `~/bin/carga-segura i141-atomico-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `~/bin/carga-segura i141-atomico-pest-new -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Nucleo/InfoYAddTest.php tests/Generador/Nucleo/MetaTest.php tests/Generador/Nucleo/OperacionesDeContenidoTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ImportadorUniversalTest.php` (cubre `scaffold new`/`add`, `Meta::escribir`/`agregarOpcional` y `ParchearPorAncla` de los presets; rutas confirmadas con `ls tests/Generador`; si alguna suite salta por herramienta ausente, documentarlo en el informe en vez de quitar `--fail-on-skipped` a escondidas)
   - `bash "$S/verificar.sh" i141-fix-module-add-atomico-r2 1 '! grep -nE "file_put_contents\(.*\) === false" generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php'` (las escrituras comparan con `strlen`: una escritura corta también deshace; no hay test nuevo porque forzarla no es fiable)
   - `bash "$S/verificar.sh" i141-fix-module-add-atomico-r2 1 'grep -q "^use Throwable;" generador/Consola/ComandoModule.php'`
   - `bash "$S/verificar.sh" i141-fix-module-add-atomico-r2 1 'grep -q "catch (Throwable \$e)" generador/Consola/ComandoModule.php'`
   - `vendor/bin/pint --test generador/Consola/ComandoModule.php generador/Operaciones/ParchearPorAncla.php generador/Generacion/Meta.php tests/Generador/Importador/ModuleAddTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Consola/ComandoModule.php generador/Generacion/Meta.php generador/Operaciones/ParchearPorAncla.php tests/Generador/Importador/ModuleAddTest.php "`
   - `! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`

7. Final (con `final`, tras el verde de la tarea 1):
   - `~/bin/carga-segura i141-atomico-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ModuleAddTest.php`
   - `~/bin/carga-segura i141-atomico-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`
   (cada uno con `bash "$S/verificar.sh" i141-fix-module-add-atomico-r2 final '<cmd>'`.)

## Criterios de aceptación

- Un commit nuevo sobre `origin/develop` (más solo commits de `.superpowers/`, si los hay), con exactamente las 4 rutas de la
  tarea. `schemas/**`, `data-py/**`, `.github/**`, los emisores y `VerificadorDeModulo.php` no cambian.
- Toda escritura de `module add` se comprueba: archivos copiados, `bootstrap/providers.php`, parches por ancla y meta.
- Los destinos fijos que son enlaces simbólicos se rechazan antes de escribir y nunca se sigue un enlace al restaurar.
- Ante cualquier fallo antes o durante `Meta::agregarModulo`: exit 1, mensaje que nombra el archivo y dice «Se
  deshicieron los cambios», stdout vacío (sin avisos de PHP), y el árbol del proyecto (archivos, contenidos y
  directorios, sin `.git`) idéntico al de antes, con `git status --porcelain` vacío. Repetir `module add` después
  instala el módulo completo.
- Si el rollback no puede deshacer algo (archivo que desapareció, cambió de tipo, es enlace o no se puede borrar), lo lista
  y manda a `git status`, `git restore` (archivos modificados) y `git clean -fd` (archivos nuevos); `deshacer()` comprueba el resultado, no el intento.
- `verificacion.txt` tiene el rojo (`--rojo` de la tarea 1) y todos los verdes con `1` y con `final`, con `exit=0`, incluido el `test "$(id -u)" != 0` previo al rojo.

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

Tras empujar `fix/i141-module-add-atomico` y abrir su PR a develop, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh i141-fix-module-add-atomico-r2 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'

Tiene que salir con 0 (todos los checks en verde, salvo los de firma y provenance, que no corren en PR).

## Fuera de alcance

- Atomicidad ante muerte del proceso (SIGKILL, corte de luz) a mitad de la escritura: el rollback corre en el mismo
  proceso; sigue valiendo el árbol git limpio como vuelta atrás manual.
- Escritura atómica por archivo (temporal + `rename`) y bloqueo contra dos `module add` simultáneos.
- Cambiar la interfaz `Operacion`, los otros comandos que usan `ParchearPorAncla` (`scaffold new`/`add`), el verificador
  de módulos o el formato de la meta.
- Los avisos `file_get_contents(.env)` de la suite en el worktree.
- Push, PR a develop y final remoto: los hace el arquitecto; el merge, dev-8e.

## Crítica para sellar

Segunda crítica (Opus, `critica-plan.md`), 8 objeciones incorporadas:

1. `use` de los tests (paso 1) y `use Throwable;` (paso 3c) se escriben en la misma edición que el código que los usa; verde `grep -q "^use Throwable;"`.
2. Verde nuevo del paso 6 con los tests de `new`/`add`, meta y presets (`Nucleo/InfoYAddTest`, `MetaTest`, `OperacionesDeContenidoTest`, `PresetsDelNucleoPoliglotaTest`, `PresetsModulosSinFixturesTest`, `ImportadorUniversalTest`); `ContratosDePresetsTest.php` no existe en este árbol.
3. `instantanea($proyecto, $fijos)` en vez de la lista fija de 4; se quita el `is_link` de `instantanea()` (ya lo hace `exigirDentroDelProyecto` sobre los mismos destinos).
4. El test de `ParchearPorAncla` comprueba en el `finally` que el archivo es idéntico a `$antes`.
5. `sinPermisosDeRootParaModuleAdd()` usa `function_exists('posix_geteuid') && posix_geteuid() === 0`; `composer.json` no se toca.
6. Mensaje del rollback parcial y criterio de aceptación ahora citan `git status`, `git restore` (modificados) y `git clean -fd` (nuevos).
7. Se autoriza editar el docblock de `agregar()` y el comentario del paso 3 (`:218`) con el texto exacto.
8. Verde estático `grep -q "catch (Throwable \$e)"` en el paso 6.
9. Copilot cuenta 2: escrituras parciales; se compara con strlen y hay un verde estático.

El rojo no cambia: siguen siendo 10 casos nuevos que fallan (los cambios 1-8 no agregan ni quitan tests).

PLAN_LISTO
