# seg-faker-estables-v2 — dos tests que fallan cuando Faker genera la palabra prohibida

Rama `feature/tests-datos-faker-estables` desde `origin/develop` @ `9aaff243`. Sin push (lo hace el arquitecto).

## Diagnóstico

1. `tests/Feature/DenunciaSinCoordenadasEnElCadTest.php:124`: `->not->toContain('min')` sobre las etiquetas del selector. La etiqueta incluye el nombre del conductor (`OpcionesDeDespacho::nombreDeTurno`, `app/Support/Despacho/OpcionesDeDespacho.php:173`, nombre de `User::factory()`); en #383 (run 46333228657) Faker generó «Palomino» y el test falló. Lo que el test quiere prohibir es una DISTANCIA o un TIEMPO: los formatos son `distanciaLegible` (`round(m).' m'` o `'1,2 km'`, línea 268-273) y `duracionLegible` (`'N min'` o `'menos de 1 min'`, línea 275-280), unidos con `' — '` (línea 59-65).
2. `tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php:125`: `expect($carga)->not->toContain('Juana')` sobre el payload de `UbicacionDelAfectadoRecibida::broadcastWith()` (`id, folio, latitud, longitud, direccion`). La `direccion` sale de `fake()->streetAddress()` (`database/factories/IncidenteFactory.php:33`) y puede traer «Juana» (falló así en la suite local del carril seg-deps-menores, 29-nov). El test quiere probar que los datos del REPORTANTE no viajan, no que ninguna dirección contenga ese nombre.

## Por qué hay v2 (corrección del arquitecto)

El plan v1 (`.superpowers/minimax/seg-faker-estables/plan.md`, sellado en `782749d6`) pedía en la verificación final `phpstan analyse` sobre los DOS ARCHIVOS DE TEST. Ese comando sale con 1 también en `782749d6`, antes de cualquier cambio: `phpstan.neon` analiza solo `app/` y Larastan no entiende el tipado dinámico de Pest (80 líneas de salida antes y después, según `reporte.md` de v1). Fue un error del plan, no de la entrega, y la compuerta mecánica de v1 no tiene salida para él. v2 es el mismo plan con el PHPStan del proyecto. La construcción ya está hecha en `1e76c3fa` y `5710da96`; el rojo de la Tarea 1 quedó registrado en `.superpowers/minimax/seg-faker-estables/verificacion.txt` (`Expecting 'P-MIN · Rosa Palomino' not to contain 'min'`). Base de la revisión: `782749d6`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: dos aserciones de tests.

## Tarea 1 — El CAD prohíbe distancias y tiempos, no la sílaba «min»

En `DenunciaSinCoordenadasEnElCadTest.php`, reemplazar SOLO las dos aserciones `->and($etiquetas)->not->toContain('min')` y `->and($etiquetas)->not->toContain(' km')` por:

```php
        ->and($etiquetas)->not->toMatch('/\d+(,\d+)?\s*(m|km|min)\b/u')
        ->and($etiquetas)->not->toContain('menos de 1 min')
        ->and($etiquetas)->not->toContain(' — ');
```

y actualizar el comentario de arriba para decir que se prohíbe el FORMATO de distancia y tiempo de `OpcionesDeDespacho` (`distanciaLegible`/`duracionLegible` y el separador ` — `), no una sílaba que puede estar en un apellido («Palomino»).

Test de regresión nuevo en el mismo archivo (fija el apellido que rompía, para que la regla no vuelva a ser una búsqueda de texto):

```php
it('un conductor con «min» en el apellido no se confunde con un tiempo de llegada', function () {
    $patrullero = User::factory()->create(['name' => 'Rosa Palomino']);
    $patrullero->assignRole(Roles::PATRULLERO);
    Turno::abrir(
        [[$patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(['codigo' => 'P-MIN', 'ultima_lat' => -34.0672, 'ultima_lng' => -70.7271]),
        User::factory()->create(),
    );

    $incidente = denunciaRecienEnviada();
    $incidente->update(['estado' => EstadoIncidente::Pendiente]);

    $etiquetas = implode(' | ', OpcionesDeDespacho::paraElSelector($incidente));

    expect($etiquetas)->toContain('Palomino')
        ->and($etiquetas)->not->toMatch('/\d+(,\d+)?\s*(m|km|min)\b/u')
        ->and($etiquetas)->not->toContain(' — ');
});
```

(usa los mismos `use` e helpers que ya tiene el archivo; si alguno no está importado, agregarlo).

Verificación (desde la raíz del worktree):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-faker-estables-v2 1 '~/bin/carga-segura seg-faker-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-faker-estables tests/Feature/DenunciaSinCoordenadasEnElCadTest.php'` sobre el código ya construido (verde). El rojo está registrado en v1 (ver «Por qué hay v2»).
Commit: `test(cad): el selector sin ubicación prohíbe distancias y tiempos, no la sílaba «min» de un apellido`.

## Tarea 2 — El payload del afectado: centinelas que Faker no genera y dirección fija

En `EventosEnVivoDeUbicacionYTurnoTest.php`, test «nada del reportante viaja en el payload» (línea ~112-126):
- El `update` pasa a `['reportado_por' => 'Reportante Centinela Qx7', 'reportante_telefono' => '+56900077007', 'descripcion' => 'Relato Centinela Qx7', 'direccion' => 'Calle Fija 123']`.
- La aserción pasa a `expect($carga)->not->toContain('Centinela')->not->toContain('900077007')->not->toContain('Qx7');` y se agrega `->and($carga)->toContain('Calle Fija 123')` (la dirección SÍ viaja: es del lugar, no del reportante; así el test también prueba que el payload no está vacío).
- Un comentario de una línea: los valores son centinelas que Faker no produce (antes «Juana» salía en direcciones de `fake()->streetAddress()`).

Verificación: `verificar.sh seg-faker-estables-v2 2 '~/bin/carga-segura seg-faker-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-faker-estables tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php'`.
Commit: `test(ubicación): el payload del afectado se prueba con centinelas que Faker no genera`.

## Verificación final

`verificar.sh seg-faker-estables-v2 final` con: los dos archivos de test juntos (mismo comando con las dos rutas), `~/bin/carga-segura seg-faker-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (el del proyecto), `./vendor/bin/pint --test tests/Feature/DenunciaSinCoordenadasEnElCadTest.php tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`. Si no hay vendor: `~/bin/carga-segura seg-faker-install -- composer install --no-interaction` antes.

## Fuera de alcance

Código de la app (`OpcionesDeDespacho`, el evento, la factory), otros tests, workflows. Push, PR, merge.

## Crítica del plan

Plan mecánico de dos tests; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
