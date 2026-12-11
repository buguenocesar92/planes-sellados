# Plan

Cerrar los hallazgos de la auditoría de `feature/claude-rendimiento-panel-y-denuncia-20261119` (rendimiento del panel e incidentes en tiempo real) antes de encender `incidentes-en-tiempo-real`.

## Diagnóstico

Auditoría del 20-nov. Apta; un medio y dos bajos. Confirma rutas y líneas leyendo el código antes de tocar.

1. **M-1 (media).** `app/Providers/Filament/AdminPanelProvider.php:393` solo incluye `incidentes-en-vivo.js` en el `<head>` si el interruptor estaba encendido al cargar la página, mientras `IncidentesTable.php:56` y `app/Support/ListaDeIncidentesEnVivo.php` (`sondeo()`) quitan el `poll('30s')` en el siguiente render apenas se enciende. Una pestaña abierta antes de encender recibe el pie con `x-data="incidentesEnVivo(...)"` sin el guion que lo define: la lista queda sin sondeo y sin tiempo real hasta recargar a mano (es la falla del 18-nov). `MapasDelPanel::visibles()` (`AdminPanelProvider.php:390`) usa el mismo patrón para `mapa.js`.
2. **B-1 (baja).** `docker/docker-entrypoint.prod.sh:96` hace `view:cache` (que primero borra las vistas compiladas) sobre `storage`, volumen que comparten app, worker y reverb (`docker-compose.prod.yml:56,95,135`): un job del worker que compila una vista en ese segundo puede fallar (se reintenta).
3. **B-2 (baja).** `resources/js/incidentes-en-vivo.js`, `soltarCanal`: al salir de la lista hace `echo.leave()` del canal `central.muro` completo, no solo `stopListening` de su oyente.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es cargar siempre un guion pequeño, un respaldo de sondeo y una ruta de vistas propia.

## Tarea 1

M-1: encender o apagar el interruptor con la lista abierta nunca la deja sin refresco.

- `incidentes-en-vivo.js` se carga siempre en el panel (es pequeño y no hace nada sin el pie).
- El pie en vivo trae además su propio respaldo: si el componente Alpine no llega a iniciar, la tabla sigue refrescándose cada 30 s (por ejemplo, el pie lleva `wire:poll.30s` y el guion lo quita al iniciar correctamente; elige la forma más simple que funcione con Livewire 4 y Filament 5 instalados y justifícala en `reporte.md`).
- Si `MapasDelPanel::visibles()` tiene el mismo defecto con `mapa.js`, corrígelo igual o explica en `reporte.md` por qué no aplica.
- `docs/DESPLIEGUE.md`: al encender el interruptor no hace falta recargar las pestañas (o, si hiciera falta en algún caso, dilo).

Test de aceptación (Pest, junto a `PieDeLaListaEnVivoTest` con sus helpers de usuario con MFA):

```php
it('encender el interruptor con la lista abierta no la deja sin sondeo ni sin motor', function () {
    Feature::deactivate(ListaDeIncidentesEnVivo::INTERRUPTOR);
    $documento = $this->actingAs($this->central)->get(IncidenteResource::getUrl('index'))->getContent();

    Feature::activate(ListaDeIncidentesEnVivo::INTERRUPTOR);
    $html = Livewire::actingAs($this->central)->test(ListIncidentes::class)->call('$refresh')->html();

    expect(str_contains($html, 'wire:poll') || str_contains($documento, 'incidentes-en-vivo'))->toBeTrue();
});
```

Ajusta los nombres (`$this->central`, la constante del interruptor, la clase de la página) a los reales del test vecino. Agrega el caso inverso (apagar con la lista abierta deja el `poll('30s')`).

Verificación:

```bash
bash "$S/verificar.sh" incidentes-en-vivo-ajustes 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="nVivo|iempoReal|ieDeLaLista" tests/Feature'
bash "$S/verificar.sh" incidentes-en-vivo-ajustes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="nVivo|iempoReal|ieDeLaLista|ncidente|apa" tests/Feature'
bash "$S/verificar.sh" incidentes-en-vivo-ajustes 1 'node --test tests/js/incidentes-en-vivo.test.js tests/js/mapa-coalescencia.test.js'
```

Commit: `fix(panel): encender el tiempo real con la lista abierta no la deja sin refresco`.

## Tarea 2

B-1 y B-2.

- Las vistas compiladas de cada contenedor van fuera del volumen compartido: `VIEW_COMPILED_PATH` apunta a una carpeta dentro del contenedor (fuera de `storage` montado) en `docker-compose.prod.yml` para app, worker y reverb; el `view:cache` del arranque compila ahí. Verifica que el usuario del contenedor puede escribir en esa ruta (entrypoint, Dockerfile).
- `soltarCanal` deja de abandonar el canal: solo `stopListening` del evento propio.

Tests de aceptación: un test Pest de configuración que lea `docker-compose.prod.yml` y exija `VIEW_COMPILED_PATH` fuera de `/app/storage` en los tres servicios; un caso en `tests/js/incidentes-en-vivo.test.js` que exija que al salir no se llame `leave`.

Verificación:

```bash
bash "$S/verificar.sh" incidentes-en-vivo-ajustes 2 --rojo 'node --test tests/js/incidentes-en-vivo.test.js'
bash "$S/verificar.sh" incidentes-en-vivo-ajustes 2 'node --test tests/js/incidentes-en-vivo.test.js'
bash "$S/verificar.sh" incidentes-en-vivo-ajustes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="achesDeArranque|nfiguracionDeProduccion|ompose" tests/Feature tests/Unit'
```

Commit: `fix(despliegue): vistas compiladas por contenedor y la lista no abandona el canal compartido`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" incidentes-en-vivo-ajustes final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Si en la raíz hay un archivo de entorno creado por el arnés de E2E, bórralo antes de Pest. Nunca pases a Pest un archivo y la carpeta que lo contiene juntos. Una línea al CHANGELOG por tarea.

## Fuera de alcance

- Encender el interruptor.
- SSR de Inertia.

PLAN_LISTO
