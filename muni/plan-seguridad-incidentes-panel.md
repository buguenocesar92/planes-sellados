# Plan

Lista de incidentes del panel admin: lo más reciente primero, una pestaña «Abiertos» que conserva prioridad primero, y pestañas «Hoy» y «Sin ubicación». Lleva un filtro por móvil y un orden elegido por el usuario que de verdad se aplica. Es el pedido de César: opción A, carril de incidentes, decisión (a) vía dev-b4.

## Diagnóstico (develop ef1f1e7f)

- `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:97-98`: la consulta base de la tabla, `->modifyQueryUsing(...)`, hace `->orderByRaw("FIELD(prioridad, 'alta', 'media', 'baja')")->orderBy('created_at')`.
  - El orden queda en ascendente: lo más viejo primero.
  - Como va en la consulta base, el orden que el usuario elige con `sortTable` en `created_at` (`:274-277`) o en `folio` (`:109-112`) se agrega DESPUÉS y no cambia nada. Es un bug: la columna se puede ordenar, pero ordenarla no hace efecto.
  - No hay `defaultSort`.
- La búsqueda ya existe por folio (`:111` `searchable`) y por tipo (`:117`). Filtros actuales: estado `:297`, prioridad `:302`, desenlace `:307`, tipo `:316` y `TrashedFilter` `:325`. No hay filtro por móvil.
- `app/Filament/Resources/Incidentes/Pages/ListIncidentes.php:73-94`, `getTabs()`, tiene `todos`, `sin_confirmar`, `pendientes`, `en_curso` y `cerrados`.
  - `etapa()` (`:101-109`) y `conteoPorEstado()` (`:124`) usan UNA consulta con alcance para todos los contadores. El test es `tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php`.
  - No hay `getDefaultActiveTab()`, así que la pestaña por defecto es la primera, `todos`.
- `IncidenteResource` ya tiene badge de navegación (`:87`, `:96`). No se toca.
- Móvil: `Incidente::turno()` (`app/Models/Incidente.php:368`), `Turno::tramos(): HasMany<TurnoVehiculo>` (`app/Models/Turno.php:163`) y `TurnoVehiculo.vehiculo_id`. La columna `incidentes.patrulla_id` es heredada y no tiene relación: no la uses.
- `Incidente`: `latitud` y `longitud` son nulables. `EstadoIncidente` tiene los abiertos `sin_confirmar`, `pendiente`, `asignado`, `aceptado` y `en_sitio`, y los cerrados `resuelto` y `cancelado`. La zona es `config('app.timezone')`, que vale `America/Santiago`.
- Los tests que usan `ListIncidentes` son muchos (`git grep -l ListIncidentes tests`): `IncidenteResourceTest`, `TriajeEnLoteTest`, `GestionDeRiesgoTest`, `ListaDeIncidentesSeRefrescaSolaTest`, `IncidentesTablaCabeEnLaPantallaTest`, `PestanasDeIncidentesEnUnaConsultaTest`, `SinLazyLoadingTest` y otros. Algunos pueden asumir el orden ascendente o la pestaña `todos` por defecto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son pestañas y el orden de una tabla Filament existente.

## Tarea 1 — orden: lo más reciente primero, prioridad primero solo en «Abiertos»

- `IncidentesTable`: saca `orderByRaw(FIELD…)` y `orderBy('created_at')` de la consulta base (`:97-98`) y agrega `->defaultSort('created_at', 'desc')`. El orden que elija el usuario debe aplicarse de verdad.
- `ListIncidentes::getTabs()`, nueva pestaña `abiertos` («Abiertos») como PRIMERA y por defecto (`getDefaultActiveTab(): string|int|null` devuelve `'abiertos'`):
  - Usa `etapa('Abiertos', [SinConfirmar, Pendiente, Asignado, Aceptado, EnSitio])`. El contador sale de la misma consulta `conteoPorEstado()`.
  - Su `modifyQueryUsing` agrega `orderByRaw("FIELD(prioridad, 'alta', 'media', 'baja')")` ANTES del orden de la tabla. Resultado: prioridad primero y, dentro de cada prioridad, lo más reciente primero (porque `defaultSort` desc va después).
  - Comenta en una línea que es la decisión (a) de César: en «Abiertos» manda la prioridad.
- Las demás pestañas (`todos`, `sin_confirmar`, `pendientes`, `en_curso`, `cerrados`) quedan con lo más reciente primero, sin orden por prioridad.
- Tests en `tests/Feature/Panel/OrdenDeIncidentesTest.php` (patrón `assertCanSeeTableRecords([...], inOrder: true)`):
  1. Pestaña por defecto `abiertos`: con una alta vieja, una baja nueva y una alta nueva, el orden es alta nueva, alta vieja, baja nueva. No aparecen los resueltos ni los cancelados.
  2. Pestaña `todos`: lo más reciente primero, sin importar la prioridad.
  3. `cerrados`: lo más reciente primero.
  4. `sortTable('created_at', 'asc')` en la pestaña `todos` invierte el orden: el orden del usuario se aplica.
  5. El contador de `abiertos` es igual al número de abiertos con alcance. Gestión de riesgo solo cuenta los de Emergencias (patrón `GestionDeRiesgoTest`).
- Ajusta los tests existentes que asumían el orden ascendente o la pestaña `todos` por defecto: agrega `->set('activeTab', 'todos')`, o el `inOrder` nuevo, solo donde haga falta. **Nunca** borres ni debilites aserciones. Lista en `reporte.md` cada test tocado y por qué.

Verificación (entorno aislado de Seguridad: contenedor MariaDB PROPIO de este carril, o base `sistema_test_incidentes_panel` vía `phpunit.xml` local con `git update-index --skip-worktree`, nunca commiteado y borrada al terminar. Nunca el `app` del checkout principal ni la `sistema_test` compartida. **Solo archivos filtrados, sin `--parallel`**):

```bash
bash "$S/verificar.sh" incidentes-panel 1 --rojo '<pest aislado> tests/Feature/Panel/OrdenDeIncidentesTest.php'
bash "$S/verificar.sh" incidentes-panel 1 '<pest aislado> tests/Feature/Panel/OrdenDeIncidentesTest.php tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/TriajeEnLoteTest.php tests/Feature/GestionDeRiesgoTest.php tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php tests/Feature/IncidentesTablaCabeEnLaPantallaTest.php tests/Feature/SinLazyLoadingTest.php'
```

Commit: `fix(incidentes): lo más reciente primero y el orden del usuario se aplica; «Abiertos» conserva prioridad primero`.

## Tarea 2 — pestañas «Hoy» y «Sin ubicación»

- `hoy` («Hoy»): incidentes con `created_at` dentro de [hoy 00:00, mañana 00:00) en `config('app.timezone')`, calculado en cada petición con `where >=` y `where <`, nunca `whereDate`. Incluye abiertos y cerrados.
- `sin_ubicacion` («Sin ubicación»): ABIERTOS con `latitud` o `longitud` nulos.
- Orden de las pestañas: `abiertos`, `sin_confirmar`, `pendientes`, `en_curso`, `hoy`, `sin_ubicacion`, `cerrados`, `todos`.
- Los contadores de `hoy` y `sin_ubicacion` NO pueden agregar una consulta por pestaña. Amplía `conteoPorEstado()`, o crea un `conteos()` que lo reemplace, para que en UNA consulta con alcance salgan los totales por estado, el total de hoy y el total de abiertos sin ubicación (por ejemplo, `SUM(CASE ...)` con bindings, como en `app/Filament/Widgets/ResumenDeHoy.php` si ya está en develop; si no, el mismo enfoque). El contenido y el contador de cada pestaña usan la MISMA condición.
- Tests en `tests/Feature/Panel/PestanasHoyYSinUbicacionTest.php` (tiempo congelado en America/Santiago):
  1. `hoy` incluye uno de hoy a las 00:00 y uno de hoy a las 23:59. Excluye uno de ayer a las 23:59. Incluye uno cerrado hoy, creado hoy.
  2. `sin_ubicacion` incluye un abierto sin latitud y excluye un cerrado sin ubicación y un abierto con ubicación.
  3. Los badges de `hoy` y `sin_ubicacion` coinciden con lo que muestra cada pestaña.
  4. `PestanasDeIncidentesEnUnaConsultaTest` sigue en verde: los contadores de TODAS las pestañas salen de una consulta. Si ese test cuenta consultas, ajústalo solo si agrega una pestaña, nunca para permitir más consultas.
  5. Gestión de riesgo: los contadores de `hoy` y `sin_ubicacion` solo cuentan los de Emergencias.

Verificación:

```bash
bash "$S/verificar.sh" incidentes-panel 2 --rojo '<pest aislado> tests/Feature/Panel/PestanasHoyYSinUbicacionTest.php'
bash "$S/verificar.sh" incidentes-panel 2 '<pest aislado> tests/Feature/Panel/PestanasHoyYSinUbicacionTest.php tests/Feature/Panel/OrdenDeIncidentesTest.php tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php tests/Feature/GestionDeRiesgoTest.php'
```

Commit: `feat(incidentes): pestañas «Hoy» y «Sin ubicación», con los contadores en la misma consulta`.

## Tarea 3 — filtro por móvil

- `IncidentesTable`: `SelectFilter::make('movil')`, con la etiqueta «Móvil».
  - Las opciones son los vehículos activos (`Vehiculo::query()->where('activo', true)->orderBy('codigo')->pluck('codigo', 'id')`, con una sola consulta) y son buscables.
  - La consulta es `whereHas('turno.tramos', fn ($q) => $q->where('vehiculo_id', $valor))`. Sin valor, no filtra.
- Va después del filtro de tipo.
- Tests en `tests/Feature/Panel/FiltroDeMovilEnIncidentesTest.php`:
  1. `filterTable('movil', $vehiculoA->id)` muestra el incidente cuyo turno usó el móvil A y no el del móvil B ni uno sin turno.
  2. El filtro respeta el alcance: gestión de riesgo con el filtro sigue sin ver incidentes fuera de Emergencias.
  3. Sin lazy loading.

Verificación:

```bash
bash "$S/verificar.sh" incidentes-panel 3 --rojo '<pest aislado> tests/Feature/Panel/FiltroDeMovilEnIncidentesTest.php'
bash "$S/verificar.sh" incidentes-panel 3 '<pest aislado> tests/Feature/Panel/FiltroDeMovilEnIncidentesTest.php tests/Feature/SinLazyLoadingTest.php tests/Feature/IncidenteResourceTest.php'
```

Commit: `feat(incidentes): filtro por móvil en la lista del panel`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" incidentes-panel final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/Panel/OrdenDeIncidentesTest.php tests/Feature/Panel/PestanasHoyYSinUbicacionTest.php tests/Feature/Panel/FiltroDeMovilEnIncidentesTest.php tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/TriajeEnLoteTest.php tests/Feature/GestionDeRiesgoTest.php tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php tests/Feature/IncidentesTablaCabeEnLaPantallaTest.php tests/Feature/SinLazyLoadingTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa, Playwright ni el emulador** (OOM en el Xeon): la suite la valida el CI en la PR. **No edites CHANGELOG.md** (lo consolida dev-b4). Al terminar, borra la base o el contenedor de test propio de este carril.

## Fuera de alcance

- `IncidenteForm`, `EditIncidente` y `ViewIncidente` (los toca dev-10).
- `FiltroDeFecha` de muni-ui 0.23 (bloqueado por laravel-muni-mfa; llega en el carril de tablas).
- Filtro por sector (pendiente, llega con F9).
- Consola, sala, muro, app de terreno, exportar y badges de navegación (ya existen).
- Cambiar `AlcanceDeIncidentes` o `RolesSeeder`.

PLAN_LISTO
