# Plan: la nota automática del enlace de ubicación sólo cuenta si es de la central

Rama `bugfix/incidente-notas-origen-central-20261201`, base de este plan `8132d664` (origin/develop). Worktree:
`/home/cesar/ai-worktrees/seg-notas-origen`. **Zona sensible** (anonimización, Ley 21.719).

## Diagnóstico

- `app/Models/Incidente.php:826-881 (firma en :849)`, `Incidente::redondearPosicionDelAfectado()` (método estático, no scope de
  visibilidad): decide qué incidentes tienen como coordenada «la posición de una persona» y la redondea a 3
  decimales. Un pin `manual` cuenta como de persona si el incidente es `Ciudadano`, si tiene un enlace de ubicación
  usado, o (líneas 864-870) si existe una nota con `user_id` null y `nota = GestorEnlacesUbicacion::NOTA_AUTOMATICA`.
  Ese `orWhereExists` NO filtra `incidente_notas.origen`.
- Llamadores: `app/Console/Commands/AnonimizarDenunciantes.php:63` (plazo vencido, `cerradosAntesDe`) y
  `app/Models/Persona.php:267` (`Persona::anonimizar()`, supresión del titular). No lo usa ningún recurso Filament,
  la API ni la consola React. No afecta a quién ve qué incidente: sólo a qué coordenadas se redondean.
- `incidente_notas.origen`: `database/migrations/2026_09_22_150000_agregar_origen_a_incidente_notas.php` (string(12),
  default `central`); enum `app/Enums/OrigenDeNota.php` con `Central` y `Vecino`; `app/Models/IncidenteNota.php:43`
  espeja el default y `:89-93` ya tiene `scopeDeLaCentral()`.
- Quién escribe notas con `user_id` null:
  - `app/Services/Ubicacion/GestorEnlacesUbicacion.php:169` (`NOTA_AUTOMATICA`) y `:161` (`NOTA_FUERA_DE_RANGO`):
    origen por omisión `central`.
  - `app/Models/Incidente.php:430-437` `agregarNotaDelVecino()`: `user_id` null, `origen = vecino`, texto LIBRE del
    vecino. Lo llama `app/Http/Controllers/ConsultaDeFolioController.php:88-117` (`/consultar/dato`, público con
    código de seguimiento). `app/Http/Requests/AgregarDatoDelVecinoRequest.php` sólo exige 5..500 caracteres: el
    vecino PUEDE escribir exactamente el texto de `NOTA_AUTOMATICA`.
- Vector concreto: `BuscadorDeAviso::buscarPorCodigo()` (`app/Support/Publico/BuscadorDeAviso.php:85`) sólo encuentra
  incidentes `origen = Ciudadano`, y esos ya entran por la primera rama (`Incidente.php:857`), así que la nota del
  vecino no cambia nada MIENTRAS el incidente siga siendo ciudadano. Deja de ser inocua cuando el operador
  reclasifica el canal: `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:151-156`, `Select::make('origen')`
  editable. Secuencia: vecino agrega como «dato» el texto exacto de la nota automática → operador cambia el canal a
  Llamada/Radio y fija un pin `manual` propio → al anonimizar, ese pin del OPERADOR se redondea como si fuera la casa
  del vecino.
- Qué gana el atacante: nada de confidencialidad. No ve ni expone ningún incidente ni dato; el efecto es una
  pérdida de precisión (~100 m) de la georreferencia de UN incidente suyo, en la estadística, después del plazo de
  conservación. Requiere conocer el texto exacto (está en el código público del repo, pero no en la UI) y una
  reclasificación posterior que no controla. **Riesgo real: BAJO (integridad, sobre-anonimización), no MEDIO.**
  El filtro va igual como defensa en profundidad: hoy el criterio dice «la nota que escribe el SISTEMA» y la consulta
  acepta una que escribió un tercero.
- Mismo patrón en otros sitios: `grep NOTA_AUTOMATICA app/` sólo da la definición, la escritura y esta consulta;
  `grep incidente_notas app/` sólo esta consulta. `NOTA_FUERA_DE_RANGO` no se consulta en ningún lado. No hay otra
  consulta con el mismo defecto.
- Pruebas existentes que ejercitan el método: `tests/Feature/AnonimizarDenunciantesTest.php` (n1 «redondea el pin
  manual si sólo queda la nota automática del enlace», n2 «conserva el pin manual si una nota de operador repite el
  texto automático») y `tests/Feature/PersonaTitularDeDatosTest.php` (n3). Ninguna cubre una nota `vecino`.

## Decisiones

1. El `orWhereExists` de la nota automática exige además `incidente_notas.origen = OrigenDeNota::Central`.
   Nada más cambia en el método (ni las otras ramas, ni el filtro de cámara, ni el `update`).
2. No se valida el texto del «dato» del vecino contra los textos del sistema: el filtro por origen ya separa ambos,
   y rechazar un texto legítimo del vecino no aporta.
3. Sin migración: la columna existe con default `central` y todas las notas automáticas históricas la tienen.

## Entorno

- `vendor/` ya está. Pest SOLO así, siempre el MISMO texto por verificación:
  `~/bin/carga-segura seg-notas -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-notas-origen <rutas de test>`
- La cola puede tardar: esperar, no cancelar. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o
  `CARGA_MAX_HOLGADO`. Sin `pkill -f`. No tocar `phpunit.xml`, `.githooks` ni archivos de entorno reales.
- El aviso de phpdotenv «Failed to open stream» no es un fallo.
- Al terminar, retirar los dos contenedores `seg-mfa-db-<sufijo>` y `seg-mfa-redis-<sufijo>` de ESTE worktree
  (sufijo: `printf '%s' /home/cesar/ai-worktrees/seg-notas-origen | sha256sum | cut -c1-6`).
- NO TOCAR (carriles de otra sesión): `app/**/Telefonia*`, `app/**/Llamada1511*`, `app/**/Transcripcion1511*`,
  `infra/asterisk/**`, `routes/telefonia.php`, `resources/js/consola/**`, `app/Support/Publico/**`, `e2e/**`,
  `database/migrations/**`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una condición más en una subconsulta existente. El modelo ya
  tiene `IncidenteNota::scopeDeLaCentral()`, pero la subconsulta es un `Query\Builder` crudo sobre la tabla y no un
  Eloquent de `IncidenteNota`; se usa el `where` directo con el enum, sin reestructurar.

## Tarea 1 — La nota automática sólo cuenta si su origen es la central

### Pruebas de aceptación (primero, en rojo)

Crear `tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\OrigenDeNota;
use App\Enums\OrigenIncidente;
use App\Enums\ProcedenciaUbicacion;
use App\Models\Incidente;
use App\Models\Persona;
use App\Services\Ubicacion\GestorEnlacesUbicacion;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * `Incidente::redondearPosicionDelAfectado()` trata un pin `manual` como la
 * casa del vecino si conserva la nota automática (sin autor) que escribe el
 * SISTEMA al aplicar un enlace de ubicación. El vecino también escribe notas
 * sin autor desde `/consultar/dato` (origen `vecino`) con texto libre: puede
 * copiar el texto exacto. Si después el operador reclasifica el canal y fija
 * su propio pin, esa nota no puede hacer que se redondee el punto del operador.
 */

it('la nota automática de la central sigue haciendo redondear el pin manual (comando)', function () {
    config(['despacho.denuncia_conservacion_dias' => 30]);

    $incidente = Incidente::factory()->create([
        'origen' => OrigenIncidente::Llamada, 'origen_ubicacion' => ProcedenciaUbicacion::Manual,
        'latitud' => -34.0664321, 'longitud' => -70.7297654, 'resuelto_en' => now()->subDays(31),
    ]);
    $nota = $incidente->notas()->create(['user_id' => null, 'nota' => GestorEnlacesUbicacion::NOTA_AUTOMATICA]);

    expect($nota->refresh()->origen)->toBe(OrigenDeNota::Central);

    $this->artisan('incidentes:anonimizar-denunciantes')->assertSuccessful();

    expect($incidente->refresh()->latitud)->toBe(-34.066)
        ->and($incidente->longitud)->toBe(-70.73);
});

it('un dato del vecino con el texto de la nota automática no hace redondear el pin del operador (comando)', function () {
    config(['despacho.denuncia_conservacion_dias' => 30]);

    // Entró como ciudadano, el vecino agregó el dato y el operador lo reclasificó a llamada.
    $incidente = Incidente::factory()->create([
        'origen' => OrigenIncidente::Llamada, 'origen_ubicacion' => ProcedenciaUbicacion::Manual,
        'latitud' => -34.0664321, 'longitud' => -70.7297654, 'resuelto_en' => now()->subDays(31),
    ]);
    $nota = $incidente->agregarNotaDelVecino(GestorEnlacesUbicacion::NOTA_AUTOMATICA);

    expect($nota->user_id)->toBeNull()
        ->and($nota->origen)->toBe(OrigenDeNota::Vecino)
        ->and($nota->nota)->toBe(GestorEnlacesUbicacion::NOTA_AUTOMATICA);

    $this->artisan('incidentes:anonimizar-denunciantes')->assertSuccessful();

    expect($incidente->refresh()->latitud)->toBe(-34.0664321)
        ->and($incidente->longitud)->toBe(-70.7297654);
});

it('anonimizar a la persona tampoco redondea el pin del operador por un dato del vecino', function () {
    $persona = Persona::factory()->create();
    $incidente = Incidente::factory()->for($persona)->create([
        'origen' => OrigenIncidente::Llamada, 'origen_ubicacion' => ProcedenciaUbicacion::Manual,
        'latitud' => -34.0664321, 'longitud' => -70.7297654,
        'estado' => EstadoIncidente::Cancelado, 'cancelado_en' => now()->subDay(),
    ]);
    $incidente->agregarNotaDelVecino(GestorEnlacesUbicacion::NOTA_AUTOMATICA);

    $persona->anonimizar();

    expect($incidente->refresh()->latitud)->toBe(-34.0664321)
        ->and($incidente->longitud)->toBe(-70.7297654);
});

it('anonimizar a la persona sigue redondeando con la nota automática de la central', function () {
    $persona = Persona::factory()->create();
    $incidente = Incidente::factory()->for($persona)->create([
        'origen' => OrigenIncidente::Llamada, 'origen_ubicacion' => ProcedenciaUbicacion::Manual,
        'latitud' => -34.0664321, 'longitud' => -70.7297654,
        'estado' => EstadoIncidente::Cancelado, 'cancelado_en' => now()->subDay(),
    ]);
    $incidente->notas()->create(['user_id' => null, 'nota' => GestorEnlacesUbicacion::NOTA_AUTOMATICA]);

    $persona->anonimizar();

    expect($incidente->refresh()->latitud)->toBe(-34.066)
        ->and($incidente->longitud)->toBe(-70.73);
});
```

Rojo esperado (antes de tocar `app/`): fallan EXACTAMENTE las dos pruebas del dato del vecino («un dato del vecino…
(comando)» y «anonimizar a la persona tampoco…»), con `latitud` -34.066 en vez de -34.0664321 (hoy la nota `vecino`
cuenta como automática y el pin se redondea). Las dos de la central deben PASAR ya. Si el rojo es otro (error de
factory, de columna, de cast, o falla una de la central), NO cambiar la prueba: escribir
`.superpowers/minimax/notas-origen/bloqueo.md` con la salida literal y terminar sin commit.

    bash $S/verificar.sh notas-origen 1 --rojo '~/bin/carga-segura seg-notas -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-notas-origen tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php'

### Cambio (solo `app/Models/Incidente.php`)

- En `redondearPosicionDelAfectado()`, dentro del `orWhereExists` de `incidente_notas` (hoy líneas 864-870), agregar
  la condición de que `incidente_notas.origen` sea `OrigenDeNota::Central` (el `use App\Enums\OrigenDeNota` ya está
  importado en el modelo). Es una igualdad con `OrigenDeNota::Central`, no una desigualdad con `Vecino`: un tercer
  origen futuro no debe entrar por defecto. Ningún otro cambio en el método ni en el SQL crudo.
- `agregarNotaDelVecino()` y el resto del modelo no se tocan: el arreglo es el filtro, no alterar lo que escribe el
  vecino.
- Docblock del método: donde dice «conserva la nota automática (sin autor) que el sistema escribe…», precisar «sin
  autor y de origen central»; y una frase: el vecino también escribe notas sin autor (origen `vecino`) con texto
  libre, por eso se exige el origen.
- PHPStan nivel 8 sin `@phpstan-ignore` ni línea base nueva.

### Documentación (misma tarea)

- `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Corregido`, agregar al final de esa lista:

      - **Anonimización: un «dato» del vecino ya no hace pasar por suya la posición que fijó el operador.** El redondeo
        a ~100 m del pin manual reconocía la nota automática del enlace de ubicación sólo por su texto y por no tener
        autor; un dato agregado desde `/consultar` con ese mismo texto, en un aviso que luego se reclasificaba de canal,
        hacía redondear el punto del operador. Ahora la nota tiene que ser de la central. Riesgo bajo (pérdida de
        precisión, sin exposición de datos). **Al desplegar:** nada (sin migraciones ni variables). Candado:
        tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php.

### Verificación (todas con salida 0)

    bash $S/verificar.sh notas-origen 1 '~/bin/carga-segura seg-notas -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-notas-origen tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php'
    bash $S/verificar.sh notas-origen final '~/bin/carga-segura seg-notas -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-notas-origen tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/PersonaTitularDeDatosTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php'
    bash $S/verificar.sh notas-origen final '~/bin/carga-segura seg-notas -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-notas-origen:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh notas-origen final 'docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-notas-origen:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test app/Models/Incidente.php tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php'
    bash $S/verificar.sh notas-origen final 'red-team-fuzzer .'
    bash $S/verificar.sh notas-origen final 'universal-pattern-detector --with-semgrep .'

Si una prueba EXISTENTE falla por el cambio, no adaptarla: `bloqueo.md` con la salida literal y terminar sin commit.

### Commit local

`git commit --only -- app/Models/Incidente.php tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php CHANGELOG.md`,
mensaje (sin atribución a IA):

    La nota automática del enlace sólo cuenta si es de la central

    El redondeo del pin manual reconocía la nota automática del enlace de
    ubicación por su texto y por no tener autor. El vecino también escribe
    notas sin autor desde /consultar, con texto libre: copiando ese texto,
    en un aviso reclasificado después de canal, hacía redondear el punto
    que fijó el operador. Ahora se exige origen central.

## Fuera de alcance

- Validar o filtrar el texto del «dato» del vecino en `AgregarDatoDelVecinoRequest` o en el controlador.
- Bloquear la reclasificación del canal en `IncidenteForm`.
- Las otras ramas de `redondearPosicionDelAfectado()` (ciudadano, enlace usado, afectado, cámara) y su SQL crudo.
- `NOTA_FUERA_DE_RANGO` y `GestorEnlacesUbicacion` (no cambia: ya escribe con origen central por omisión).
- Migraciones nuevas o backfill de `incidente_notas.origen`.
- Telefonía (`app/**/Telefonia*`, `Llamada1511`, `Transcripcion1511`, `infra/asterisk/**`, `routes/telefonia.php`),
  `resources/js/consola/**`, `app/Support/Publico/**`, `e2e/**`, `vendor/`, `composer.*`, `config/**`.
- Las pruebas existentes (no se editan). Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
