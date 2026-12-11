# Plan rl-l4-4: la supresión solo cuenta como borrado lo que el disco confirmó

## Diagnóstico

- `src/Privacidad/Supresiones.php` (bucle de borrado tras la transacción): para cada ruta que existe hace
  `$disco->delete($ruta); $suprimidos++;` sin mirar lo que devuelve `delete()`. Si el disco no puede borrar (permisos,
  disco remoto caído), el archivo de acreditación queda en el disco, la columna `acreditacion_path` ya quedó en NULL
  dentro de la transacción, y la bitácora (`supresion.aplicada`, `archivos_suprimidos`) y el resumen al operador
  (`src/Privacidad/Ciclo/ResumenDeSupresion.php:26`) afirman que se borró. Ley 21.719: la evidencia de una supresión no
  puede declarar un borrado que no ocurrió. Lo reportó el constructor de rl-l4-3 (punto 9 de su resumen).
- `src/Privacidad/BarridoDeEvidencia.php:10` solo distingue suprimidos y no encontrados.

## Patrones de diseño (Refactoring Guru)

**No.** Es una corrección de conteo y de aviso dentro del flujo existente.

## Tarea 1: Distinguir los documentos que no se pudieron borrar y decirlo

Archivos a modificar: `src/Privacidad/BarridoDeEvidencia.php`, `src/Privacidad/Supresiones.php`,
`src/Privacidad/Ciclo/ResumenDeSupresion.php`. Archivo a crear: `tests/Feature/Arcop/BorradoNoConfirmadoTest.php`.

1. `BarridoDeEvidencia`: agrega un tercer parámetro con valor por defecto, para que las llamadas existentes sigan
   compilando:
   `public function __construct(public int $archivosSuprimidos, public int $archivosNoEncontrados, public int $archivosNoBorrados = 0) {}`
   y un método `public function quedoPendiente(): bool { return $this->archivosNoBorrados > 0; }`. Actualiza el docblock.
2. `Supresiones::aplicar`, en el bucle de borrado: si la ruta existe y `$disco->delete($ruta)` devuelve `true`, cuenta en
   `$suprimidos`; si devuelve `false`, cuenta en `$noBorrados` y guarda la ruta en `$pendientes[]`. Las rutas que no
   existen siguen contando en `$noEncontrados`. Pásale `$noBorrados` como tercer argumento a `BarridoDeEvidencia`.
3. En la entrada `supresion.aplicada` agrega la clave `'archivos_no_borrados' => $noBorrados` (solo el conteo; nunca rutas
   ni datos del titular en la bitácora).
4. Si `$noBorrados > 0`, además de la entrada anterior: `Log::warning('Supresión con documentos que el disco no borró', ['solicitud' => $s->getKey(), 'rutas' => $pendientes]);`
   (fachada `Illuminate\Support\Facades\Log`; las rutas son nombres opacos y van al log de la aplicación, que es donde el
   operador las puede limpiar a mano, no a la bitácora inmutable).
5. `ResumenDeSupresion`: cuando `$r->barrido?->quedoPendiente()` es verdadero, el cuerpo agrega exactamente
   ` No se pudieron borrar: N; hay que borrarlos a mano desde el disco de evidencia.` (con N el conteo), después del texto
   de documentos que ya existe. Sin pendientes, el texto queda exactamente igual que hoy.
6. No cambies nada más: ni la transacción, ni el orden de los pasos, ni los eventos existentes.

Test completo `tests/Feature/Arcop/BorradoNoConfirmadoTest.php`. Antes de escribirlo, lee
`tests/Feature/Arcop/SupresionesTest.php` y usa sus mismos ayudantes (`finalidadParaSuprimir`, `Escenario::persona`,
`Escenario::solicitud`, `eventosDeSupresion`); si alguno es una función definida en ese archivo, cópiala en este archivo
con otro nombre (`finalidadParaSuprimirNoConfirmado`) para no redeclararla. Copia también su `beforeEach` (disco de
evidencia declarado, `privacidad.disco_evidencia`, `Storage::fake`), porque `Bitacora::resolverDisco()` exige el disco
configurado; el `Storage::set('evidencia', $disco)` del test va DESPUÉS de ese `beforeEach`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\BarridoDeEvidencia;
use Hefesto\Shared\Privacidad\Ciclo\ResumenDeSupresion;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Supresiones;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Storage;

it('no cuenta como borrado un documento que el disco no pudo borrar, y lo avisa', function () {
    finalidadParaSuprimirNoConfirmado('boletin');
    $ana = Escenario::persona();
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Supresion, extra: ['acreditacion_path' => 'acreditaciones/poder.pdf']);

    $disco = Mockery::mock(Filesystem::class);
    $disco->shouldReceive('exists')->with('acreditaciones/poder.pdf')->andReturnTrue();
    $disco->shouldReceive('delete')->with('acreditaciones/poder.pdf')->andReturnFalse();
    Storage::set('evidencia', $disco);
    Log::spy();

    $r = app(Supresiones::class)->aplicar($s, 'El titular lo pidió y nada obliga a conservar');

    $datos = EntradaBitacora::query()->where('evento', 'supresion.aplicada')->sole()->datos;

    expect($r->barrido->archivosSuprimidos)->toBe(0)
        ->and($r->barrido->archivosNoBorrados)->toBe(1)
        ->and($r->barrido->quedoPendiente())->toBeTrue()
        ->and($datos['archivos_suprimidos'])->toBe(0)
        ->and($datos['archivos_no_borrados'])->toBe(1)
        ->and(json_encode($datos))->not->toContain('poder.pdf')
        ->and(ResumenDeSupresion::de($r)->cuerpo())->toContain('No se pudieron borrar: 1; hay que borrarlos a mano desde el disco de evidencia.');

    Log::shouldHaveReceived('warning')->once();
});

it('sin fallas de borrado, el resumen no cambia de texto', function () {
    $b = new BarridoDeEvidencia(2, 0);

    expect($b->archivosNoBorrados)->toBe(0)
        ->and($b->quedoPendiente())->toBeFalse();
});
```

Si `Escenario::solicitud`/`finalidadParaSuprimir` tienen otra firma, adapta SOLO esas llamadas a la firma real y
explícalo en el commit; las aserciones no cambian. Si `ResumenDeSupresion::de($r)->cuerpo()` no es la forma de obtener el
texto, usa la forma real que use `tests/Feature/Arcop/PreviaYResumenDeSupresionTest.php`.

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-4 1 --rojo 'vendor/bin/pest tests/Feature/Arcop/BorradoNoConfirmadoTest.php'`
(falla: hoy el documento cuenta como suprimido y no existe `archivosNoBorrados`).

Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-4 1 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest'`
(sale 0; toda la suite en verde, incluido el test existente «suprime de verdad»).

Criterios de aceptación:
- Un `delete()` que devuelve `false` no suma a `archivos_suprimidos`, suma a `archivos_no_borrados`, el resumen lo dice
  y queda un `Log::warning` con las rutas; la bitácora no contiene rutas.
- Con borrados exitosos, conteos y textos quedan como antes (los tests existentes no cambian).

Commit: `git commit --only -- src/Privacidad/BarridoDeEvidencia.php src/Privacidad/Supresiones.php src/Privacidad/Ciclo/ResumenDeSupresion.php tests/Feature/Arcop/BorradoNoConfirmadoTest.php`
(si `git commit --only` rechaza el archivo nuevo sin seguimiento, haz antes `git add` de esa ruta), en español, sin
atribución a IA.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-4 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer --todo . && universal-pattern-detector --with-semgrep .'`
(salida 0, sin hallazgos ALTO).

## Fuera de alcance

- Reintentar borrados, colas o comandos de limpieza.
- Cambiar la transacción, los eventos existentes o los tests existentes.
- Correr la suite contra MariaDB (lo hace el arquitecto).

PLAN_LISTO
