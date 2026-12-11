# Ronda 2, corrección de la revisión 3

## Punto 1 de la revisión (revertir el spec de e2e) — NO tocado, por decisión del arquitecto

El anexo del arquitecto (3-dic, sobre la revisión 3 de Codex) resuelve este punto: el cambio del
commit `7d0dd10` en `e2e/tests/accesibilidad-consola-bitacora.spec.ts` lo hizo el arquitecto
—no el constructor— después de una ronda de CI, y revertirlo «byte a byte» reabriría el verde
falso que la revisión 1 había señalado (con `test.skip`, el test de aceptación podía pasar en
verde sin haber probado nada). El anexo dice literalmente «No toques ese archivo».

El constructor anterior tampoco lo había tocado (`construccion-2.log`: «El punto 1 no lo toqué,
como pedía el anexo»). Se mantiene `7d0dd10` tal cual.

## Punto 2 de la revisión (el test de minimización pasa con una respuesta vacía) — corregido

`tests/Feature/Consola/BitacoraLegibleTest.php`: el caso «no publica el id interno ni el nombre de
la cuenta afectada» recorría los eventos con un `foreach` y nada más. Con una respuesta vacía el
recorrido no corría ni una vez y el caso quedaba en verde sin haber mirado un solo evento: una
comprobación que no comprueba.

Ahora la lista se extrae a una variable y se afirma que no está vacía **antes** del recorrido:

```php
$eventos = eventosLegiblesQueLlegan($respuesta);

expect($eventos)->not->toBeEmpty('la consola no entregó eventos: el recorrido no revisó ninguno');

foreach ($eventos as $evento) {
    expect($evento['sujeto'])->not->toContain('Persona Sintética Afectada')
        ->and($evento['sujeto'])->not->toContain((string) $afectada->getKey());
}
```

Las comprobaciones de ausencia del nombre y del id se conservan tal cual, como pide el anexo.

## El rojo, y cómo se provocaba

Para demostrar el defecto se agregó un caso TEMPORAL al mismo archivo (ya retirado): borraba la
bitácora con `Activity::query()->delete()`, pedía `/consola/eventos` y recorría la lista vacía
con el mismo `foreach` del caso real. Resultado de esa corrida: **46 tests en verde, incluido
«no publica el id interno ni el nombre de la cuenta afectada» con la lista vacía**, y el caso
temporal en rojo con `Expecting [] not to be empty`. Eso es el defecto medido: el recorrido no
notaba la respuesta vacía.

El rojo está registrado en `verificacion.txt` con `rojo=1` y su código de salida real.

## Verificación

Todo registrado en `verificacion.txt` con su código de salida real:

| Tarea | Rojo | Comando | Salida |
|---|---|---|---|
| 5 | `rojo=1` | `inv-bitacora-pest.sh tests/Feature/Consola/BitacoraLegibleTest.php` | `exit=1` — el caso temporal falló con `Expecting [] not to be empty` (1 failed, 46 passed) |
| 5 | `rojo=0` | el mismo | `exit=0` — 46 passed (70 assertions) |
| final | `rojo=0` | `red-team-fuzzer .` | `exit=0` — 0 ALTO, 0 MEDIO |
| final | `rojo=0` | `universal-pattern-detector --with-semgrep .` | `exit=0` — 0 ALTO, 0 MEDIO, 7 BAJO |

Los 7 BAJO del detector de patrones están en archivos que este cambio no toca (los
borradores del carril viejo, `app/Data/Consola/EventoData.php` y los tests de JS de aceptación,
protegidos por el plan). Ninguno está en el diff de esta ronda.

- `php -l` del archivo: correcto.
- Pint sobre el archivo: `passed` (no cambió nada).

## Commit

`d286612` — «El test de minimización de la bitácora ya no pasa con la respuesta vacía».
Toca un solo archivo: `tests/Feature/Consola/BitacoraLegibleTest.php` (+9 −1).

## Lo que no se tocó

- `e2e/tests/accesibilidad-consola-bitacora.spec.ts`: intacto (ver Punto 1).
- `Eventos.tsx`, `EventoData.php`, `Tabla.tsx`: sin cambios; el arreglo es solo del test.
- No hubo push, no hubo PR y no hubo merge: los hace el arquitecto.

## La espera

Los dos escáneres tardaron horas en la cola de `carga-segura`: el umbral de arranque son
16 GiB de RAM disponible y un job de otra sesión (`spaudit-transcripts`) retuvo 13,4 GiB
durante toda la espera. No se tocó ese proceso ni se aflojó el umbral.
