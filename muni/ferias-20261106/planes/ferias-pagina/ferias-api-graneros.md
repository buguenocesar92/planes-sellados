# Plan: catalogo-descripcion-cierre-20261108

Base: `origin/develop` (1e6c27c). El checkout local está en `bugfix/minimax-strix-2026-10-27`, 97 commits adelante de otra rama y con `.githooks/post-commit.bak-20261104` sin seguimiento: trabajar en worktree nuevo desde `origin/develop`. Versiones: PHP ^8.5, Laravel ^13.0, Pest ^4.7.

## Diagnóstico

1. **Catálogo público**: `routes/ferias.php:93-95` (`GET /api/v1/ferias`, prefijo en `bootstrap/app.php:49`) → `app/Http/Controllers/Ferias/CatalogoController.php:18-69` → `FirestoreRest::catalogoFerias` (`app/Ferias/Firebase/FirestoreRest.php:55-137`) → `ProyeccionFeriaPublica::desde` (`app/Ferias/ProyeccionFeriaPublica.php:54-116`).
2. **Falta la descripción.** La lista blanca (`ProyeccionFeriaPublica.php:58`) no incluye `descripcion`, aunque el panel de Firebase la guarda en la feria (`venta-puestos/app/src/components/GestionFerias.jsx:541,801,1827`). La única descripción que sale es `textos.descripcion` (`CatalogoController.php:83-110`, de `ContenidoDeFeria`), que hoy es `null` en las 3 ferias de producción (medido el 2026-11-08).
3. **Feria terminada publicada como abierta.** En producción `?estado=abierta` devuelve «FERIA DE INVIERNO, ESPECIAL DIA DEL NIÑO» (`fechaFin` `2026-08-09T16:00:00Z`, `activa:false`) con `abierta:true`. `abierta` solo mira el flag del espejo y la ventana de `ConfiguracionFormulario` (`ProyeccionFeriaPublica.php:82,104`), nunca `fechaFin`. La landing pública también la muestra: `app/Support/Sitio/FeriasAbiertas.php:42-67` → `prepara()` (`:185-220`) usa `FeriaPublica::desdeEspejo` (`app/Support/Sitio/FeriaPublica.php:71-86`) sin filtrar por fecha. La misma falla pasa por `feriasConInscripcionAbierta` (`FirestoreRest.php:496`, filtro `abierta == true`).
4. **Sin banner** en ningún documento ni proyección: no se agrega acá (lo aporta el panel de web-graneros).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? No: son dos reglas puntuales de proyección (un campo más en la lista blanca y el cierre por fecha) dentro de clases que ya existen. Un arreglo de causa no es un patrón.

## Tarea 1 — `descripcion` en la proyección pública

**Archivos:** `app/Ferias/ProyeccionFeriaPublica.php`. Agregar `private static function descripcion(mixed $valor): ?string`, que devuelve el string con `trim`, CRLF/CR normalizados a `\n`, no vacío, `mb_strlen ≤ 2000` y sin caracteres de control salvo `\n` (`/[\x00-\x09\x0B-\x1F\x7F]/u`, la misma regla que `TextosDeFormulario.php:34`). En cualquier otro caso devuelve null. En `desde()`, después de las listas: `if (($d = self::descripcion($espejo['descripcion'] ?? null)) !== null) { $publica['descripcion'] = $d; }`. `CatalogoController` no cambia: `textos` sigue aparte y quien consume decide la precedencia.

**Test (escribir primero)**, agregar a `tests/Unit/Ferias/ProyeccionFeriaPublicaTest.php`:
```php
it('expone la descripción saneada de la feria', function () {
    $feria = ProyeccionFeriaPublica::desde('f1', [
        'nombre' => 'Feria 1',
        'descripcion' => "  Feria de Navidad\r\ncon artesanía  ",
    ]);

    expect($feria['descripcion'])->toBe("Feria de Navidad\ncon artesanía");
});

it('omite una descripción vacía, larga, no textual o con controles', function (mixed $valor) {
    $feria = ProyeccionFeriaPublica::desde('f1', ['nombre' => 'Feria 1', 'descripcion' => $valor]);

    expect($feria)->not->toHaveKey('descripcion');
})->with([
    'vacía' => ['   '],
    'larga' => [str_repeat('a', 2001)],
    'arreglo' => [['x']],
    'control' => ["hola\x07"],
    'null' => [null],
]);
```

**Verificación:**
- `bash $S/verificar.sh catalogo-descripcion-cierre-20261108 1 --rojo './vendor/bin/pest tests/Unit/Ferias/ProyeccionFeriaPublicaTest.php'`
- `bash $S/verificar.sh catalogo-descripcion-cierre-20261108 1 './vendor/bin/pest tests/Unit/Ferias tests/Feature/Ferias/CatalogoApiTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G'`. Esperado: verde.

**Criterios de aceptación:** `GET /api/v1/ferias` incluye `descripcion` solo cuando el espejo trae un texto válido. Ningún otro campo nuevo sale.

## Tarea 2 — Una feria terminada no figura abierta (catálogo y landing)

**Regla:** si `fechaFin` es una fecha interpretable y su **día calendario en America/Santiago** es anterior a hoy en America/Santiago, la feria es `abierta=false` y `estado='cerrada'`. Sin `fechaFin` (p. ej. `sinFeria`) o con una fecha que no se puede interpretar, la regla no aplica (comportamiento actual). El último día de la feria sigue abierta.

**Archivos:**
- `app/Ferias/ProyeccionFeriaPublica.php`: después de la línea 104 (que ya recibe `$ahora`), aplicar la regla con `CarbonImmutable::parse($espejo['fechaFin'])->setTimezone('America/Santiago')->startOfDay()` contra `($ahora ?? now())->setTimezone('America/Santiago')->startOfDay()`, con `try/catch` en el parse. Aplicarla también en la rama de configuración corrupta: queda cerrada igual.
- `app/Support/Sitio/FeriasAbiertas.php`: en `todas()`/`respaldo()`, al convertir con `objetos()`, descartar las `FeriaPublica` cuyo `fechaFin` (ya normalizado como día, `FeriaPublica.php:62,204-214`) sea anterior a hoy en Chile. Agregar `public function terminoAntesDe(CarbonInterface $hoy): bool` en `FeriaPublica`. Se filtra al leer, no solo al preparar, para que el «último bueno» de 24h no la reviva.
- `tests/Feature/Sitio/FeriasAbiertasTest.php` (existente): agregar en `beforeEach` `$this->travelTo(CarbonImmutable::parse('2026-11-08 12:00', 'America/Santiago'));`, porque sus espejos terminan el 2026-12-24. Es el único cambio a ese archivo.

**Test (escribir primero)**, agregar a `tests/Unit/Ferias/ProyeccionFeriaPublicaTest.php`:
```php
use Carbon\CarbonImmutable;

it('cierra en el catálogo una feria cuyo último día ya pasó', function () {
    $feria = ProyeccionFeriaPublica::desde('4vuu', [
        'nombre' => 'FERIA DE INVIERNO',
        'fechaInicio' => '2026-08-07T16:00:00Z',
        'fechaFin' => '2026-08-09T16:00:00Z',
        'abierta' => true,
    ], null, CarbonImmutable::parse('2026-11-08 12:00', 'America/Santiago'));

    expect($feria['abierta'])->toBeFalse()->and($feria['estado'])->toBe('cerrada');
});

it('sigue abierta el último día y antes', function (string $ahora) {
    $feria = ProyeccionFeriaPublica::desde('wtRy', [
        'nombre' => '8 de Diciembre 2026',
        'fechaFin' => '2026-12-08T15:00:00Z',
        'abierta' => true,
    ], null, CarbonImmutable::parse($ahora, 'America/Santiago'));

    expect($feria['abierta'])->toBeTrue();
})->with(['antes' => '2026-11-08 12:00', 'último día de noche' => '2026-12-08 23:30']);

it('sin fecha de término o con fecha ilegible no cambia el estado', function (array $extra) {
    $feria = ProyeccionFeriaPublica::desde('Bn1q', array_merge([
        'nombre' => 'Formulario temporal',
        'abierta' => true,
        'sinFeria' => true,
    ], $extra), null, CarbonImmutable::parse('2027-01-01 12:00', 'America/Santiago'));

    expect($feria['abierta'])->toBeTrue();
})->with(['sin fechaFin' => [[]], 'ilegible' => [['fechaFin' => 'no-es-fecha']]]);
```
Agregar a `tests/Feature/Sitio/FeriasAbiertasTest.php`:
```php
it('la portada no lista una feria cuyo último día ya pasó, ni desde el último bueno', function () {
    $this->repo->espejos['vieja'] = espejoDeFeriaAbierta([
        'feriaId' => 'vieja', 'nombre' => 'Feria de Invierno',
        'fechaInicio' => '2026-08-07', 'fechaFin' => '2026-08-09',
    ]);
    $this->repo->espejos['f2'] = espejoDeFeriaAbierta(['feriaId' => 'f2']);

    $nombres = fn () => array_map(fn (FeriaPublica $f) => $f->nombre, app(FeriasAbiertas::class)->todas()['ferias']);

    expect($nombres())->toBe(['Feria de Navidad']);

    // Lo cacheado no la revive al día siguiente de que termine otra.
    $this->travelTo(CarbonImmutable::parse('2026-12-25 09:00', 'America/Santiago'));
    expect($nombres())->toBe([]);
});
```
(Ajustar la clave `feriaId` a cómo `RepositorioFeriasEnMemoria::feriasConInscripcionAbierta` arma cada espejo: ver `tests/Fakes/RepositorioFeriasEnMemoria.php`. El test de la portada existente en `:43` muestra la forma.)

**Verificación:**
- `bash $S/verificar.sh catalogo-descripcion-cierre-20261108 2 --rojo './vendor/bin/pest tests/Unit/Ferias/ProyeccionFeriaPublicaTest.php tests/Feature/Sitio/FeriasAbiertasTest.php'`
- `bash $S/verificar.sh catalogo-descripcion-cierre-20261108 2 './vendor/bin/pest tests/Unit/Ferias tests/Feature/Sitio tests/Feature/Ferias && ./vendor/bin/phpstan analyse --memory-limit=2G'`. Esperado: verde.
- Final: `bash $S/verificar.sh catalogo-descripcion-cierre-20261108 final './vendor/bin/pest && ./vendor/bin/phpstan analyse --memory-limit=2G'`, más `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

**Criterios de aceptación:** con los datos de producción, `?estado=abierta` devuelve solo «8 de Diciembre 2026» y «Formulario temporal». La landing (`/`) deja de mostrar la feria de invierno.

## Fuera de alcance

- Si `POST /api/v1/inscripciones/{feriaId}` (`routes/ferias.php:115`, `InscripcionController`) acepta inscripciones en una feria terminada: es un riesgo aparte que hay que auditar. Este plan solo cambia lo que se publica.
- Usar `activa:false` como criterio de cierre: la semántica activa/abierta es del panel de Firebase y no se cambia sin decisión del dueño.
- Banner o imagen de feria en la API, y corregir el dato `abierta:true` en Firestore (`inscripciones_publicas/4vuuMwRzbWCM2j7aTJxb`).
- Recortar de la respuesta pública `comunasExcluidas`, `preguntas` y `tenantId`: no son datos personales y el formulario los consume.

PLAN_LISTO
