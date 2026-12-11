# Plan: el buscador de titulares declara la interfaz `DescribeComoSeBusca` (laravel-muni-shared 1.27)

## Diagnóstico
`App\Privacidad\BuscadorDePersonas` (`app/Privacidad/BuscadorDePersonas.php:26`) tiene desde el PR #201 un método
público suelto `comoSeBusca(): string` que el formulario ARCOP del paquete de interfaz llama sin contrato. El paquete
compartido publicó `v1.27.0` (commit `02be35e`) con la interfaz opcional
`Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` (un solo método, `comoSeBusca(): string`). El paquete de
interfaz 0.23.1 consulta primero esa interfaz con `instanceof`; el método suelto solo se acepta mientras dure la
transición. El scaffold debe declarar la interfaz para que PHPStan vigile el contrato y los sistemas generados no
dependan de la transición.

Hoy el scaffold exige shared `^1.24` en dos sitios y el lock está en `v1.24.0`:
- `composer.json:27` — `"muni-graneros/laravel-muni-shared": "^1.24"`
- `tools/usar-paquete-compartido.php:196` — `'version' => '^1.24'` (lo que se escribe en el composer.json del sistema
  generado), con el comentario de `:195`.
- `composer.lock` — `muni-graneros/laravel-muni-shared` `v1.24.0`.

Entorno: este worktree no tiene `vendor/`. Composer del host es viejo y rechaza el lock: usar SIEMPRE
`php ~/ai-worktrees/dev26/composer/composer.phar` (2.11). Si pide credenciales de paquetes privados, `COMPOSER_AUTH` en
el entorno del comando con el token de `gh auth token --user muni-graneros`, sin imprimirlo ni escribirlo en disco
(nunca `gh auth switch`). Los tests de `tests/Feature` usan MariaDB: `tools/dev/test-aislado.sh` o una MariaDB y un
Redis efímeros propios (se retiran al terminar). Todo comando pesado por `~/bin/carga-segura arcop-if -- <cmd>`, uno a
la vez; la cola puede tardar: esperar, no saltarla. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o
`CARGA_MAX_HOLGADO`. No leer archivos de entorno reales; no tocar `.githooks`; temporales nunca en `/tmp`
(`~/ai-worktrees/_pruebas-arcop-if/`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es declarar una interfaz que la clase ya cumple y subir el mínimo de una dependencia; no hay estructura nueva.

## Tarea 1 — Prueba roja, subir shared a 1.27 y declarar la interfaz

Archivos (y solo estos):
- `tests/Feature/ArcopNuevaSolicitudTest.php`
- NUEVO `tests/Generador/ElMinimoDelPaqueteCompartidoTraeLaInterfazDelBuscadorTest.php`
- `composer.json`, `composer.lock`
- `tools/usar-paquete-compartido.php` (solo la línea de versión `:196` y su comentario)
- `app/Privacidad/BuscadorDePersonas.php`

### 1a. Pruebas (ANTES del código; las aserciones no se cambian)

En `tests/Feature/ArcopNuevaSolicitudTest.php`, agregar el `use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;`
(en orden alfabético con los demás) y esta prueba inmediatamente después de «el buscador de fábrica dice cómo se busca
a un titular», sin tocar las tres existentes:

```php
it('el buscador de fábrica declara la interfaz opcional del paquete', function () {
    // Sin la interfaz, el panel solo lo acepta por compatibilidad: con ella,
    // PHPStan vigila la firma y el formulario lo consulta con `instanceof`.
    expect(app(BuscaTitulares::class))->toBeInstanceOf(DescribeComoSeBusca::class);
});
```

Archivo nuevo `tests/Generador/ElMinimoDelPaqueteCompartidoTraeLaInterfazDelBuscadorTest.php`:

```php
<?php

/**
 * `App\Privacidad\BuscadorDePersonas` implementa una interfaz que el paquete
 * compartido trae desde la 1.27. Si el mínimo declarado queda más abajo, un
 * `composer update --prefer-lowest` o un sistema generado con un lock viejo
 * cargan una clase que implementa una interfaz inexistente: error fatal al
 * abrir «Nueva solicitud». Los dos sitios que escriben ese mínimo tienen que
 * decir lo mismo.
 */
it('el scaffold exige el paquete compartido desde la 1.27', function () {
    $composer = json_decode((string) file_get_contents(base_path('composer.json')), true, flags: JSON_THROW_ON_ERROR);

    expect($composer['require']['muni-graneros/laravel-muni-shared'])->toBe('^1.27');
});

it('el sistema generado nace exigiendo la misma versión', function () {
    $script = (string) file_get_contents(base_path('tools/usar-paquete-compartido.php'));

    $encontrado = preg_match(
        "/'paquete' => 'muni-graneros\\/laravel-muni-shared',.*?'version' => '([^']+)'/s",
        $script,
        $partes,
    );

    expect($encontrado)->toBe(1, 'no encuentro la versión del paquete compartido en usar-paquete-compartido.php');
    expect($partes[1])->toBe('^1.27');
});

it('el lock resuelve una versión que trae la interfaz', function () {
    $lock = json_decode((string) file_get_contents(base_path('composer.lock')), true, flags: JSON_THROW_ON_ERROR);

    $version = collect($lock['packages'])
        ->firstWhere('name', 'muni-graneros/laravel-muni-shared')['version'] ?? null;

    expect($version)->not->toBeNull();
    expect(version_compare(ltrim((string) $version, 'v'), '1.27.0', '>='))->toBeTrue("lock en {$version}");
});
```

Si la expresión de la segunda prueba no calza con el script («no encuentro la versión»), NO relajar la aserción:
escribir `.superpowers/minimax/arcop-interfaz/bloqueo.md` con el fragmento real del script.

Registrar el rojo (instalar `vendor/` del lock actual primero): la prueba nueva de Feature falla (la clase de la
interfaz no existe en 1.24) y las tres de Generador fallan.

    bash $S/verificar.sh arcop-interfaz 1 --rojo '<pest con base de datos> tests/Feature/ArcopNuevaSolicitudTest.php tests/Generador/ElMinimoDelPaqueteCompartidoTraeLaInterfazDelBuscadorTest.php'

### 1b. Código
1. `composer.json:27` → `"^1.27"`.
2. `tools/usar-paquete-compartido.php:196` → `'^1.27'`; en el comentario de `:195` agregar que la 1.27.0 trae
   `DescribeComoSeBusca`, que el buscador de fábrica implementa (conservar lo que ya dice de la 1.24).
3. Lock: `~/bin/carga-segura arcop-if -- php ~/ai-worktrees/dev26/composer/composer.phar update muni-graneros/laravel-muni-shared --no-interaction --no-progress`
   (sin `--with-all-dependencies`). El diff de `composer.lock` debe tocar SOLO el bloque de
   `muni-graneros/laravel-muni-shared` (versión `v1.27.0`, referencia `02be35e…`) y `content-hash`. Si Composer
   necesita mover otro paquete, o resuelve una referencia distinta de `02be35e`, detenerse y escribir `bloqueo.md`
   con la salida literal.
4. `app/Privacidad/BuscadorDePersonas.php`: `use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;` y
   `class BuscadorDePersonas implements BuscaTitulares, DescribeComoSeBusca`. El método no cambia. Ajustar su docblock
   solo para decir que cumple esa interfaz (opcional).

Sin `@phpstan-ignore`, sin tocar baselines, sin tocar la versión de `laravel-muni-ui`.

### Verificación (registrada con `verificar.sh`; `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`)

    bash $S/verificar.sh arcop-interfaz 1 '<pest con base de datos> tests/Feature/ArcopNuevaSolicitudTest.php tests/Feature/ArcopListoTest.php tests/Generador/ElMinimoDelPaqueteCompartidoTraeLaInterfazDelBuscadorTest.php'

Salida esperada: 12 pruebas pasan (4 + 5 + 3), 0 fallan.

    bash $S/verificar.sh arcop-interfaz 1 'test "$(git diff f3e4408 -- composer.lock | grep -c "^[-+] *\"name\"")" = 0 && git diff f3e4408 -- composer.lock | grep -q "02be35e"'

Salida esperada: código 0 (ningún paquete agregado ni quitado; la referencia nueva es la de la etiqueta).

    bash $S/verificar.sh arcop-interfaz final '~/bin/carga-segura arcop-if -- ./vendor/bin/pest tests/Generador'
    bash $S/verificar.sh arcop-interfaz final '~/bin/carga-segura arcop-if -- <pest con base de datos> tests/Feature --filter="Arcop|Privacidad|Candados|Correo|Mail|Mfa"'
    bash $S/verificar.sh arcop-interfaz final '~/bin/carga-segura arcop-if -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh arcop-interfaz final './vendor/bin/pint --test app/Privacidad/BuscadorDePersonas.php tests/Feature/ArcopNuevaSolicitudTest.php tests/Generador/ElMinimoDelPaqueteCompartidoTraeLaInterfazDelBuscadorTest.php tools/usar-paquete-compartido.php'
    bash $S/verificar.sh arcop-interfaz final 'red-team-fuzzer .'
    bash $S/verificar.sh arcop-interfaz final 'universal-pattern-detector --with-semgrep .'

Todas con código 0. El filtro de `tests/Feature` cubre lo que el paquete compartido toca entre 1.24 y 1.27 (ARCOP,
candados de configuración, correo institucional, segundo factor). Si algo falla ahí por el salto de versión (no por
este cambio), NO adaptar pruebas ni código fuera de la lista de archivos: escribir `bloqueo.md` con el error literal y
terminar. Fallos que ya ocurren sin el cambio (comprobarlo en `f3e4408`) se anotan como previos.

### Criterios de aceptación
- Las cuatro pruebas nuevas existen con las aserciones de arriba y pasan; el rojo quedó registrado con `--rojo`.
- El lock solo mueve `laravel-muni-shared` a `v1.27.0` (`02be35e`).
- Un solo commit local, en español y sin atribución a ninguna IA:
  `git commit --only -m "El buscador de titulares declara DescribeComoSeBusca: el scaffold exige laravel-muni-shared 1.27" -- <los seis archivos>`
  con cuerpo de 2-3 líneas con el porqué.
- Árbol limpio al terminar. NO hacer push ni abrir PR.

## Fuera de alcance
- Subir `laravel-muni-ui` (sigue en `^0.19`; lo lleva otro PR) o cualquier otro paquete.
- Quitar el método o cambiar su texto.
- README, CHANGELOG y CLAUDE.md (van en el PR de documentación).
- Otros sistemas; publicar, abrir PR o fusionar (lo hace el arquitecto).

PLAN_LISTO
