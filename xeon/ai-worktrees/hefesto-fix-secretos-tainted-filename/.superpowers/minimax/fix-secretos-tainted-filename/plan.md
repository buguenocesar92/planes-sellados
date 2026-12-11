# Plan: `SecretosDeArchivo` deja de leer rutas que puede fijar el cliente (semgrep `tainted-filename`)

Repo: `hefesto-scaffold` (Hefesto, cuenta personal). Rama nueva `fix/secretos-tainted-filename` creada desde
`origin/develop` (`83a43b8`) en un worktree propio, p. ej.
`git -C ~/Dev/personal/hefesto-scaffold worktree add -b fix/secretos-tainted-filename ~/ai-worktrees/hefesto-fix-secretos origin/develop`.
**No** parte de `feature/scaffold-import` ni toca el checkout principal (lo usa otra sesión).
Solo se tocan tres archivos: `app/Support/Despliegue/SecretosDeArchivo.php`,
`tests/Feature/SecretosDeArchivoTest.php` y `CHANGELOG.md`.

## Diagnóstico

Hallazgo: `semgrep scan --config p/php` (lo que corre `./scaffold security --sast`,
`generador/ControlPlane/AegisControlPlane.php:90`) da `php.lang.security.injection.tainted-filename.tainted-filename`
tres veces en `app/Support/Despliegue/SecretosDeArchivo.php`: línea 41 col 56 (`is_file($ruta)`), 41 col 80
(`is_readable($ruta)`) y 45 col 55 (`file_get_contents($ruta)`). Reproducido hoy sobre `origin/develop`: salida 1 con
`--error`.

**El riesgo es real, no un falso positivo.** Dos vectores, ambos reproducidos con un test en rojo:

1. **La ruta sí puede venir del cliente.** `SecretosDeArchivo.php:34` recorre `array_merge(getenv(), $_SERVER)`.
   El entorno lo fija el operador (`docker-compose.endurecido.yml:81-83,115-116`: `APP_KEY_FILE: /run/secrets/app_key`…),
   pero `$_SERVER` trae además cada cabecera de la petición como `HTTP_*`, y `HTTP_X_ALGO_FILE` cumple la regex de la
   línea 36. `bootstrap/app.php:25` llama a `cargar()` y `public/index.php:16` hace `require_once` de ese archivo
   **en cada petición** cuando no hay worker (php-fpm, `artisan serve`, FrankenPHP clásico). Una petición con
   `X-Algo-File: /run/secrets/app_key` deja el contenido de `app_key` en `$_SERVER['HTTP_X_ALGO']`, es decir, como
   cabecera `X-Algo` de la `Request`: cualquier cosa que refleje o registre cabeceras (Sentry —`bootstrap/app.php:20`—,
   páginas de depuración, logs) puede sacar el secreto. Con una ruta inexistente, la misma cabecera da un 500
   (`SecretosDeArchivo.php:42`).
   Alcance honesto: la isla de producción arranca con `php artisan octane:start --server=frankenphp`
   (`docker/docker-entrypoint.endurecido.sh:57-58`); ahí `bootstrap/app.php` se carga al arrancar el worker, sin
   petición, y el vector no debería alcanzarse (deducido del código de Octane, **no** probado contra un contenedor).
   Es un agujero latente de la clase que se abre con cualquier despliegue no worker de un sistema generado. No puede
   pisar `DB_PASSWORD`/`APP_KEY` (el destino siempre empieza por `HTTP_`).
2. **Enlaces simbólicos.** La línea 37 compara el prefijo de la cadena y la 41 solo rechaza `..`; nadie resuelve la
   ruta. Un enlace dentro del directorio que apunte fuera (`/proc/self/environ`, `/etc/passwd`) se lee entero. Hoy
   exige poder escribir en `/run/secrets` (no lo puede un cliente), así que es defensa en profundidad. Tampoco hay
   tope de tamaño: `file_get_contents` carga el archivo completo en memoria.

Directorio de secretos real: **solo `/run/secrets`**. Compose monta ahí cada secreto de archivo
(`docker-compose.endurecido.yml:53-63`, origen `${ISLA_SECRETOS}/app/*` en `:388-396`); `README-despliegue.md:241`
documenta `X_FILE: /run/secrets/x`. `docker-compose.prod.yml` y `docker-entrypoint.sh` no usan `*_FILE` para la app
(`COMPOSER_AUTH_FILE` es del build). No hace falta una lista de varios directorios: se mantiene `DIRECTORIO`.

Decisión: **corregir, no suprimir.** Con el arreglo, semgrep da 0 hallazgos sin ningún `nosemgrep` (la regla trata
`realpath()` como saneador); comprobado con el prototipo en
`/home/cesar/ai-worktrees/_planes/mejoras/fix-secretos-tainted-filename/scratch/repo` (15 tests verdes, PHPStan nivel 8
sin errores, Pint limpio, semgrep salida 0). `universal-pattern-detector --with-semgrep` usa reglas locales
(`~/.config/universal-pattern-detector/semgrep-rules.yml`, 16 reglas) que **no** incluyen `tainted-filename`: la
verificación del hallazgo es el `semgrep --config p/php` directo (necesita red para bajar el paquete de reglas).

Tests existentes: `tests/Feature/SecretosDeArchivoTest.php` (9 tests; declaran las variables en `$_SERVER` y pasan un
directorio temporal a `cargar()`). Todos siguen pasando sin cambios. Si el worktree no tiene archivo de entorno
(`.env`), Pest muestra un aviso de phpdotenv por test (`Failed to open stream`): es inofensivo y la salida es 0.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es endurecer una función estática de 30 líneas con cuatro
  comprobaciones en fila (origen del nombre, ruta real, tipo, tamaño). No hay variantes ni familias de objetos: una
  lista blanca de un solo directorio y un `if` bastan.

## Tarea 1: la ruta de un secreto nunca sale de la petición

Archivos: `tests/Feature/SecretosDeArchivoTest.php`, `app/Support/Despliegue/SecretosDeArchivo.php`.

Agregar estos dos tests **antes** de `it('el arranque carga los secretos antes de crear la aplicación'…)`, tal cual:

```php
it('ignora las cabeceras de la petición aunque terminen en _FILE', function (): void {
    // En modo clásico (php-fpm, `artisan serve`, FrankenPHP sin worker) cada
    // cabecera llega como $_SERVER['HTTP_*']: «X-Lo-Que-Sea-File: /run/secrets/app_key»
    // la escribe el cliente, no el operador. Nunca se lee.
    file_put_contents($this->directorio.'clave', 'secreto-que-no-se-refleja');
    ($this->declarar)('HTTP_X_PRUEBA_FILE', $this->directorio.'clave');
    ($this->declarar)('HTTP_X_AUSENTE_FILE', $this->directorio.'no-existe');

    $cargadas = SecretosDeArchivo::cargar($this->directorio);

    expect($cargadas)->toBe([])
        ->and(isset($_SERVER['HTTP_X_PRUEBA']))->toBeFalse()
        ->and(isset($_ENV['HTTP_X_PRUEBA']))->toBeFalse();
});

it('la ruta de un secreto solo sale del entorno, nunca de la petición', function (): void {
    // Quien fija la ruta es el operador (`environment:` del compose), no un
    // usuario. Y el hallazgo de semgrep se cierra con código, no silenciándolo.
    $fuente = (string) file_get_contents(app_path('Support/Despliegue/SecretosDeArchivo.php'));

    expect($fuente)->not->toMatch('/\$_(GET|POST|COOKIE|REQUEST|FILES)\b/')
        ->and($fuente)->not->toMatch('/\b(request|config)\s*\(|Request::|php:\/\/input/')
        ->and($fuente)->not->toContain('nosemgrep')
        ->and((new ReflectionMethod(SecretosDeArchivo::class, 'cargar'))->getNumberOfRequiredParameters())->toBe(0);

    $llamadas = [];
    $raices = [app_path(), base_path('bootstrap'), base_path('routes'), base_path('config')];
    foreach ($raices as $raiz) {
        $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS));
        foreach ($archivos as $archivo) {
            if ($archivo->getExtension() !== 'php' || str_contains($archivo->getPathname(), '/bootstrap/cache/')) {
                continue;
            }
            preg_match_all('/SecretosDeArchivo::cargar\(([^)]*)\)/', (string) file_get_contents($archivo->getPathname()), $encontradas);
            foreach ($encontradas[1] as $argumentos) {
                $llamadas[] = str_replace(base_path().'/', '', $archivo->getPathname()).':'.trim($argumentos);
            }
        }
    }

    // Una sola llamada en el código de la aplicación, y sin argumentos: el
    // directorio es la constante, no un valor que alguien pueda pasar.
    expect($llamadas)->toBe(['bootstrap/app.php:']);
});
```

Rojo esperado: el primero falla con `RuntimeException` (`HTTP_X_AUSENTE_FILE apunta a un archivo…`); el segundo ya
pasa (fija la invariante: una sola llamada, sin argumentos, sin superglobales de petición, sin `nosemgrep`).

Cambio mínimo en `cargar()`: añadir al `if (...) { continue; }` del bucle la condición
`|| str_starts_with($nombre, 'HTTP_')` (después de los `is_string`). Las variables `HTTP_*` se **ignoran** sin leer
nada ni lanzar (lanzar regalaría un 500 a quien mande la cabecera). Añadir al docblock de la clase:

```
 * De dónde sale la ruta: del entorno del proceso (`environment:` del compose),
 * que fija el operador. `$_SERVER` trae además, fuera del worker de Octane, las
 * cabeceras de la petición como `HTTP_*`; esas las escribe el cliente
 * («X-Algo-File: /run/secrets/app_key») y se descartan sin leer nada.
```

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php'` → 1 fallo
  (`ignora las cabeceras de la petición…`).
- Tras el cambio, el mismo comando sin `--rojo` → salida 0, 11 tests.

Criterios: una cabecera `*_FILE` no lee ningún archivo ni crea `HTTP_X_PRUEBA` en `$_SERVER`/`$_ENV`; los 9 tests
previos siguen verdes sin modificarlos. Commit:
`git commit --only -- app/Support/Despliegue/SecretosDeArchivo.php tests/Feature/SecretosDeArchivoTest.php`.

## Tarea 2: ruta real dentro del directorio, archivo regular y tamaño máximo

Archivos: los mismos dos.

Agregar estos cuatro tests a continuación de los de la Tarea 1 (antes del test del arranque), tal cual:

```php
it('rechaza un enlace simbólico que apunta fuera del directorio de secretos', function (): void {
    $ajeno = (string) tempnam(sys_get_temp_dir(), 'ajeno');
    file_put_contents($ajeno, 'contenido-de-fuera');
    symlink($ajeno, $this->directorio.'enlace');
    ($this->declarar)('HEFESTO_PRUEBA_ENLACE_FILE', $this->directorio.'enlace');

    try {
        expect(fn () => SecretosDeArchivo::cargar($this->directorio))
            ->toThrow(RuntimeException::class, 'HEFESTO_PRUEBA_ENLACE_FILE');
    } finally {
        unlink($ajeno);
    }

    expect(isset($_SERVER['HEFESTO_PRUEBA_ENLACE']))->toBeFalse();
});

it('acepta un enlace simbólico que se queda dentro del directorio de secretos', function (): void {
    // Así monta Kubernetes los secretos (`clave -> ..data/clave`).
    file_put_contents($this->directorio.'real', 'valor-enlazado');
    symlink($this->directorio.'real', $this->directorio.'alias');
    ($this->declarar)('HEFESTO_PRUEBA_ALIAS_FILE', $this->directorio.'alias');

    SecretosDeArchivo::cargar($this->directorio);

    expect($_SERVER['HEFESTO_PRUEBA_ALIAS'])->toBe('valor-enlazado');
});

it('rechaza lo que no es un archivo regular', function (): void {
    mkdir($this->directorio.'carpeta');
    ($this->declarar)('HEFESTO_PRUEBA_CARPETA_FILE', $this->directorio.'carpeta');

    try {
        expect(fn () => SecretosDeArchivo::cargar($this->directorio))
            ->toThrow(RuntimeException::class, 'HEFESTO_PRUEBA_CARPETA_FILE');
    } finally {
        rmdir($this->directorio.'carpeta');
    }
});

it('rechaza un archivo que supera el tamaño máximo sin cargarlo', function (): void {
    file_put_contents($this->directorio.'justo', str_repeat('a', SecretosDeArchivo::TAMANO_MAXIMO));
    file_put_contents($this->directorio.'enorme', str_repeat('b', SecretosDeArchivo::TAMANO_MAXIMO + 1));
    ($this->declarar)('HEFESTO_PRUEBA_JUSTO_FILE', $this->directorio.'justo');

    SecretosDeArchivo::cargar($this->directorio);
    expect(strlen($_SERVER['HEFESTO_PRUEBA_JUSTO']))->toBe(SecretosDeArchivo::TAMANO_MAXIMO);

    ($this->declarar)('HEFESTO_PRUEBA_ENORME_FILE', $this->directorio.'enorme');

    try {
        SecretosDeArchivo::cargar($this->directorio);
        $mensaje = '';
    } catch (RuntimeException $e) {
        $mensaje = $e->getMessage();
    }

    expect($mensaje)->toContain('HEFESTO_PRUEBA_ENORME_FILE')
        ->and(str_contains($mensaje, 'bbbb'))->toBeFalse()
        ->and(isset($_SERVER['HEFESTO_PRUEBA_ENORME']))->toBeFalse();
});
```

Rojo esperado: fallan «rechaza un enlace simbólico que apunta fuera…» (`Exception "RuntimeException" not thrown`) y
«rechaza un archivo que supera el tamaño máximo…» (`Error`: constante `TAMANO_MAXIMO` inexistente). «acepta un enlace
simbólico que se queda dentro» y «rechaza lo que no es un archivo regular» ya pasan: fijan comportamiento que el
arreglo no puede romper (los secretos de Kubernetes son enlaces internos).

Estado final de `app/Support/Despliegue/SecretosDeArchivo.php` (contrato exacto; es el prototipo verificado):

```php
<?php

declare(strict_types=1);

namespace App\Support\Despliegue;

use RuntimeException;

/**
 * Secretos entregados como archivos de solo lectura (`secrets:` de Compose).
 *
 * Por cada variable de entorno `X_FILE` cuyo valor sea una ruta dentro de
 * `/run/secrets/`, deja el contenido del archivo en `X` (en `$_SERVER` y
 * `$_ENV`, que es de donde lee `env()`), sin `putenv()`: el valor no entra al
 * entorno del proceso ni lo heredan los procesos hijos.
 *
 * Falla cerrado: una `X_FILE` que apunta a un archivo ausente, ilegible, vacío,
 * demasiado grande, que no es un archivo regular o que —resueltos los enlaces
 * simbólicos— queda fuera del directorio aborta el arranque nombrando la
 * VARIABLE, nunca el contenido.
 *
 * Solo mira rutas bajo `/run/secrets/` a propósito: `SSL_CERT_FILE` y compañía
 * también terminan en `_FILE` y no son secretos que cargar.
 *
 * De dónde sale la ruta: del entorno del proceso (`environment:` del compose),
 * que fija el operador. `$_SERVER` trae además, fuera del worker de Octane, las
 * cabeceras de la petición como `HTTP_*`; esas las escribe el cliente
 * («X-Algo-File: /run/secrets/app_key») y se descartan sin leer nada.
 */
final class SecretosDeArchivo
{
    public const string DIRECTORIO = '/run/secrets/';

    /** Un secreto es una clave o un JSON de credenciales: 64 KiB sobran. */
    public const int TAMANO_MAXIMO = 65536;

    /**
     * @return list<string> nombres de las variables cargadas (sin valores)
     */
    public static function cargar(string $directorio = self::DIRECTORIO): array
    {
        $cargadas = [];
        $raiz = realpath($directorio);

        foreach (array_merge(getenv(), $_SERVER) as $nombre => $ruta) {
            if (! is_string($nombre) || ! is_string($ruta)
                || str_starts_with($nombre, 'HTTP_')
                || preg_match('/^([A-Z][A-Z0-9_]*)_FILE$/', $nombre, $partes) !== 1
                || ! str_starts_with($ruta, $directorio)) {
                continue;
            }

            // La ruta la fija el operador (ver el docblock); aun así se resuelve
            // y se exige que el archivo real siga dentro del directorio.
            $real = str_contains($ruta, '..') || str_contains($ruta, "\0") ? false : realpath($ruta);

            if ($raiz === false || $real === false
                || ! str_starts_with($real, rtrim($raiz, DIRECTORY_SEPARATOR).DIRECTORY_SEPARATOR)
                || ! is_file($real) || ! is_readable($real)) {
                throw new RuntimeException("{$nombre} apunta a un archivo de secreto ausente, ilegible o fuera del directorio de secretos: revisar el montaje y su dueño (0400).");
            }

            $contenido = (string) file_get_contents($real, false, null, 0, self::TAMANO_MAXIMO + 1);

            if (strlen($contenido) > self::TAMANO_MAXIMO) {
                throw new RuntimeException("{$nombre} apunta a un archivo de secreto de más de ".self::TAMANO_MAXIMO.' bytes.');
            }

            $valor = rtrim($contenido, "\r\n");

            if ($valor === '') {
                throw new RuntimeException("{$nombre} apunta a un archivo de secreto vacío.");
            }

            $_SERVER[$partes[1]] = $valor;
            $_ENV[$partes[1]] = $valor;
            $cargadas[] = $partes[1];
        }

        sort($cargadas);

        return $cargadas;
    }
}
```

Puntos que no se negocian:
- `public const int TAMANO_MAXIMO = 65536;` y `DIRECTORIO` sin cambios; la firma de `cargar()` no cambia.
- La decisión de «¿es un secreto?» sigue siendo el prefijo textual (`SSL_CERT_FILE` se ignora); la de «¿se puede
  leer?» es `realpath($ruta)` bajo `realpath($directorio).'/'`. Si el directorio no existe, falla cerrado.
- Solo se abre `$real`, nunca `$ruta`, y con lectura acotada a `TAMANO_MAXIMO + 1` bytes.
- Los mensajes nombran la VARIABLE; nunca el contenido ni la ruta resuelta.
- Sin `nosemgrep`, sin `@`, sin `putenv()`.

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php'` → 2 fallos.
- Verde: mismo comando sin `--rojo` → salida 0, 15 tests (37 aserciones).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Despliegue/SecretosDeArchivo.php'`
  → `[OK] No errors`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename 2 './vendor/bin/pint --test app/Support/Despliegue/SecretosDeArchivo.php tests/Feature/SecretosDeArchivoTest.php'`
  → `"result":"passed"`.

Commit: `git commit --only -- app/Support/Despliegue/SecretosDeArchivo.php tests/Feature/SecretosDeArchivoTest.php`.

## Tarea 3: semgrep sin hallazgos y nota en el historial

Archivos: `CHANGELOG.md` (ningún cambio de código: si semgrep sigue marcando algo, se corrige el código de la Tarea 2,
**no** se añade `nosemgrep`; el test de la Tarea 1 lo prohíbe).

1. Comprobar binario: `semgrep --version` (hoy `1.182.1` en `~/.local/bin/semgrep`).
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename 3 'semgrep scan --config p/php --error --metrics=off --quiet app/Support/Despliegue/SecretosDeArchivo.php'`
   → salida 0 y sin texto. (En `origin/develop` el mismo comando sale 1 con los tres `tainted-filename`.)
3. En `CHANGELOG.md`, bajo `## Sin publicar`, reemplazar `Nada todavía.` por:

```markdown
### Seguridad: `SecretosDeArchivo` ya no lee rutas que pueda fijar el cliente

- Las variables `HTTP_*_FILE` (cabeceras de la petición en `$_SERVER`) se ignoran: fuera del worker de Octane, una
  cabecera `X-Algo-File: /run/secrets/app_key` dejaba el secreto en la cabecera `X-Algo` de la petición.
- La ruta se resuelve con `realpath()` y el archivo real debe quedar dentro de `/run/secrets`: un enlace simbólico
  hacia fuera aborta el arranque. Solo archivos regulares de hasta 64 KiB (`SecretosDeArchivo::TAMANO_MAXIMO`).
- Cierra los tres hallazgos `php.lang.security.injection.tainted-filename` de `./scaffold security --sast`, sin
  `nosemgrep`.
```

4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename 3 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php'` → salida 0.

Commit: `git commit --only -- CHANGELOG.md`.

## Tarea 4: escáneres y cierre

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename final 'red-team-fuzzer .'` → salida 0.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `[OK] No errors`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename final 'php -d memory_limit=1G vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php tests/Feature/SecretosFueraDeLaColaTest.php'`
  → salida 0. La suite `Feature` completa necesita la base `sistema_test`: correrla solo si el worktree la tiene
  (`make test`) y **una suite pesada a la vez**; si no hay base, dejarlo dicho en el informe, no inventar un verde.
- Sin push ni CI en este carril.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-secretos-tainted-filename <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias composer. No tocar nada fuera de los tres archivos listados.
- No modificar ni borrar los 9 tests existentes. No usar `nosemgrep`, `@phpstan-ignore` ni tocar la skill del
  arquitecto o sus reglas de semgrep para conseguir un verde.
- No crear archivos en `/run/secrets` ni levantar servidores o contenedores: todo se prueba con el directorio
  temporal que ya usa el test.

## Fuera de alcance

- Cambiar el origen a solo `getenv()` o quitar `$_SERVER` (los tests y el worker dependen de `$_SERVER`).
- Lista blanca de varios directorios o directorio configurable por entorno (el despliegue solo usa `/run/secrets`).
- `gateway-go` (`HEFESTO_GW_*_FILE`), `Dockerfile` (`/run/secrets/composer_auth`), los compose y los entrypoints.
- Añadir `tainted-filename` a las reglas locales de `universal-pattern-detector`.
- `README-despliegue.md` (el contrato del operador no cambia: `X_FILE: /run/secrets/x`).
- Push, PR, release y despliegue.

PLAN_LISTO
