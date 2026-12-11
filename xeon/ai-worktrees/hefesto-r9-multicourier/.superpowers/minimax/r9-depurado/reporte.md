# Reporte de construcción — r9-depurado

Rama `feature/r9-multicourier-spec` · worktree `~/ai-worktrees/hefesto-r9-multicourier` · 1 tarea del plan
`.superpowers/minimax/r9-depurado/plan.md`, en verde y commiteada (`3fe69c1`).

## Qué quedó

Un aviso tardío del courier ya no devuelve la etiqueta a un envío cuyos datos personales fueron depurados:

- `App\Shipping\ShipmentStatusUpdater::apply()`: la descarga exige además que `$shipment->pii_purged_at === null`.
  Sin eso, la fila depurada volvía a guardar `label_source_url` y despachaba `DownloadShipmentLabel`, y el PDF con
  nombre y dirección del destinatario volvía al disco después del plazo de conservación (Ley 21.719, spec §6).
- `App\Shipping\Jobs\DownloadShipmentLabel::handle()`: la guardia temprana también corta cuando el envío está
  depurado (defensa en profundidad, por si la fila llega con URL por este bug o por una escritura manual). No pide
  nada por HTTP.
- El estado, el estado crudo del courier (`courier_status`) y el número de seguimiento se siguen actualizando y
  siguen emitiendo `ShipmentStatusChanged`: no son datos personales del destinatario. `apply()` sigue sin escribir
  campos de destinatario, así que no hay repoblado.

Sin patrón de diseño nuevo: el arquitecto decidió que es una guardia de dos condiciones en dos puntos existentes.

## Desviaciones del plan

Ninguna. El test se copió literal y el arreglo se limitó a las dos guardas que pide el plan.

## Hallazgos de los escáneres (salida 0, no bloquean)

- `red-team-fuzzer`: 0 ALTO, 1 MEDIO (`SSRF_HTTP_URL_VARIABLE` en `DownloadShipmentLabel.php:87`). Es un falso
  positivo y preexistente: la URL pasa por `LabelUrlGuard::allows($url, $driver->labelHosts())` justo antes (https, sin
  credenciales, puerto 443, host en la lista del operador) y la petición va sin redirecciones. El escáner es estático y
  no ve el candado. La línea no la cambió esta tarea (sólo corrió de la 79 a la 87).
- `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 12 BAJO. Dos BAJO apuntan a archivos que esta tarea tocó
  (`DownloadShipmentLabel::handle` y `ShipmentStatusUpdater::apply`, ambos "método extenso", umbral 50 líneas), pero
  **ya estaban sobre el umbral antes**: medidos en el commit padre `22e429c` dan 54 y 56 líneas (ahora 62 y 62, con
  el comentario y la condición). Los BAJO proponen Command/Strategy/DTO: el plan NO pidió patrones y el arquitecto
  los descartó. No se siguen.

## Verificación final

| Comando | Resultado |
|---|---|
| `pest.sh tests/Feature/Shipping` (tarea 1) | 187 passed, 0 failed (630 aserciones) |
| `pest.sh tests/Feature/Shipping tests/Feature/ApiExigeSegundoFactorTest.php` | 190 passed, 0 failed (635 aserciones) |
| `phpstan analyse --memory-limit=2G` | `[OK] No errors` (nivel 8) |
| `pint --test app/Shipping tests/Feature/Shipping` | passed |
| `red-team-fuzzer .` | exit 0 |
| `universal-pattern-detector --with-semgrep .` | exit 0 |

Test rojo de la tarea 1 (antes del arreglo): `pest.sh tests/Feature/Shipping/ShippingPurgedLabelTest.php` →
**5 failed**, exactamente lo que el arquitecto había medido: URL guardada (`:51`), job despachado, `StrayRequestException`
por la descarga (tests 3 y 4) y etiqueta guardada por el job (`:98`).

## Fuera de alcance (no se tocó)

Cualquier otro cambio del módulo de envíos, pantallas, y borrar etiquetas que el courier siga sirviendo en su
propio almacenamiento (es del courier). Push/PR/merge/despliegue: no corresponde a este plan.
