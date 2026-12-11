# Reporte de construcción — r9-multicourier-superficies

Plan: `plan.md` (4 tareas). Todo el plan quedó implementado y commiteado en la rama
`feature/r9-multicourier-spec`. Sin push, PR ni merge (fuera de alcance).

## Commits (uno por tarea)

| Commit | Tarea |
|---|---|
| `e93b749` | Tarea 1 — vistas de solo lectura (`ShipmentView`, `CourierAccountView`, `LabelFile`, `Rate::toArray()`) |
| `cc990e9` | Tarea 2 — policies de envíos y de cuentas, y los siete permisos en el seeder |
| `f014131` | Tarea 3 — acciones del dominio (`QuoteShipment`, `RequestShipment`, `ListShipments`, `ShowShipment`, `GetShipmentLabel`, `ListCourierAccounts`) |
| `b60caeb` | Tarea 4 — `ReceiveCourierWebhook` + `WebhookOutcome`; el controlador sólo sabe de HTTP |
| `f4c7649` | Línea del `CHANGELOG.md` (el plan la pide junto a la sección de R9) |

## Verificaciones

Cada tarea tiene su marca `--rojo` (el test falla antes del código) y su corrida en verde, con el
código de salida real en `verificacion.txt`. Final, sobre el código definitivo:

| Comando | Resultado |
|---|---|
| Suite (`tests/Feature/Shipping` + policies + candados) | 254 passed (910 assertions), exit 0 |
| `phpstan analyse` (nivel 8, rutas del repo) | `[OK] No errors`, exit 0 |
| `pint --test` | passed, exit 0 |
| `red-team-fuzzer .` | 0 ALTO, 1 MEDIO, exit 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 14 BAJO, exit 0 |

## Decisiones y desviaciones

1. **Identificadores en inglés.** El plan exige identificadores en inglés en `app/Shipping`, como el
   resto del módulo. Se renombraron `$cuenta`/`$envios`/`$opcion`/`$depurado` a `$account`/`$shipping`/
   `$rate`/`$purged`. Los comentarios siguen en español.
2. **`ShipmentView::$accountUlid` es `?string`.** El plan no fija la nulabilidad. La columna
   `courier_account_id` tiene llave foránea, así que la cuenta siempre existe; se deja nullable para
   que `fromModel()` nunca lance y no tenga que inventar un valor.
3. **Sin `Gate::policy()` explícito.** Se comprobó por reflexión que la convención de Laravel
   resuelve `App\Policies\ShipmentPolicy` y `App\Policies\CourierAccountPolicy` para
   `App\Models\Shipping\*` (la lista de candidatos incluye `App\Policies\<Policy>`), así que no hace
   falta el registro a mano que sí hacen falta los modelos de fuera de `App\Models`.
4. **El `match` del controlador.** El detector de patrones lo marca (BAJO) como «4 ramas ⇒ Strategy».
   No se sigue: el plan dice que no amerita patrón y el `match` traduce un enum de tres casos, no
   una estrategia variable. Los otros dos BAJO de archivos nuevos son «lista larga de parámetros»
   (`RequestShipment::handle` con 6 y `ShipmentView::__construct` con 16): los dos los fija el plan y
   el test de aceptación los comprueba por reflexión.
5. **El MEDIO del fuzzer** (`app/Shipping/Jobs/DownloadShipmentLabel.php:87`, URL variable en `Http::get`)
   es de la carril anterior de R9, no de este plan: el archivo no está en el diff de estas tareas y
   el plan deja «cambiar jobs» fuera de alcance.
6. **`CHANGELOG.md`.** No existía sección de R9 (el carril anterior tampoco la dejó), así que se
   agregó una sección propia y acotada bajo «Sin publicar»: `### R9: superficies de envíos…`.

## Hallazgo de la revisión de seguridad que NO se aplicó (y por qué)

El escáner automático marcó `app/Shipping/Actions/ListShipments.php` como MEDIO: «la lista usa la
`ShipmentView` detallada con sólo `viewAny`; conviene una `ShipmentSummaryView` sin datos de
destinatario y seguimiento, o autorizar `view` envío por envío, y acotar la consulta al ámbito del
actor».

**No se aplicó, y no es un descuido: las dos remediaciones que propone rompen el test de
aceptación que este plan no puede tocar, y contradicen la spec sellada.**

1. **`ShipmentSummaryView`**: `tests/Feature/Shipping/ShippingSurfacesTest.php:279` exige que los
   ítems de la lista sean `ShipmentView` (`each->toBeInstanceOf(ShipmentView::class)`), y la spec
   (líneas 189-195) define UNA sola vista como «lo único que viaja a una pantalla o a la API», con
   `recipientName` incluido y deliberado: «Del destinatario solo el nombre… teléfono, correo y
   dirección no salen; el pedido ya los tiene».
2. **Autorizar `view` envío por envío**: la persona del test de lista (`:273`) tiene SÓLO
   `view_any_shipment`; con ese filtro la lista quedaría vacía y fallaría `:280`. El modelo de
   permisos que la spec fija (líneas 209-213) es exactamente «`viewAny` para la lista, `view` para el
   detalle», y `view_any_shipment` es un permiso que se le da a quien debe ver los envíos del
   negocio (spec, tabla de superficies: el dueño y el equipo los ven, y el staff de Hefesto los ve
   para diagnosticar uno trabado).
3. **Acotar la consulta al ámbito del actor**: no hay ámbito que acotar. La spec (pregunta 5,
   línea 247) dice «Hoy es un negocio por despliegue», y el plan deja «columna de tenant… o
   cualquier forma de multi-inquilino» explícitamente fuera de alcance.

Lo que la vista efectivamente expone es lo que el modelo ya lleva y el plan audita: **nunca** el id
interno, `external_id`, teléfono, correo, dirección, `label_path`, `label_source_url`, credenciales
ni el hash del token. La frontera de datos que la spec sí dibujó —y el permiso aparte
`download_label_shipment`— es la etiqueta: el PDF con nombre y dirección.

**Observación residual para el arquitecto (no es un agujero, pero conviene que lo sepa):**
`view_any_shipment` y `view_shipment` no aíslan datos; la lista lleva casi los mismos campos que el
detalle. Quien tenga `view_any_shipment` ve el nombre del destinatario y el seguimiento de todos los
envíos del despliegue. Si se quiere que `view_any_shipment` signifique «índice sin datos de
persona», es otro plan: hace falta una segunda vista y tocar el test de aceptación, que aquí está
sellado.

