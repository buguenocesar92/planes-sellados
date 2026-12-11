# Plan

F9, fase 1, «Catálogo local de calles de Graneros». Lo pidió César por medio de dev-b4. Las decisiones de César del 24-11 están en `/home/cesar/Dev/reports/muni/seguridad-f9-catalogo-calles-decisiones-20261124.md`:

- El sector de cada calle se carga **a mano en el panel**.
- Cada incidente guarda su **`calle_id`**. Se obtiene del autocompletado o, si no, de la coincidencia exacta de la parte «calle» de la dirección. El sector se lee desde la calle.
- Subir archivos desde el panel queda **fuera**, para una fase posterior.
- El filtro por sector en la tabla de incidentes va en un carril chico aparte, después de la PR #318, que hoy reescribe `IncidentesTable`.

## Diagnóstico (develop ef1f1e7f)

**Modelo `Calle`**
- `app/Models/Calle.php` tiene `$fillable` (:37) `nombre`, `nombre_norm`, `sector`, `centro_lat`, `centro_lng` y `tramos`.
- `tramos` es un **entero**: cuenta las líneas OSM promediadas. Casts en :42.
- `normalizar()` (:46-49), `scopeBuscar()` (:57-65) y `sugerencias()` (:74-86, mínimo 3, máximo 8).
- Migración `2026_09_22_110000_crear_calles.php:22-33`: `nombre_norm` único y `sector` nulable. En producción el sector está nulo en las 328 calles.

**Importador**
- `app/Console/Commands/ImportarCalles.php` hace `updateOrCreate` por `nombre_norm` (:85-97). Corre en cada despliegue (`.github/workflows/imagen.yml:1086`).
- Nunca toca `sector`, pero **pisa `centro_*` y `tramos`**. Si una calle cargada a mano aparece después en OSM con el mismo nombre, se pierde su punto.

**Geocodificación**
- `Muni\Shared\Geocoder` (`vendor/muni-graneros/laravel-muni-shared/src/Geocoder.php`) es una clase final estática. `buscar(?string $direccion, ?string $sector = null): ?array` (:45) devuelve `{lat, lng, nombre, aproximado}`. Los hosts son fijos (Nominatim y Photon) y no hay hook.
- La usan:
  - `app/Console/Commands/GeocodeAddresses.php:112`, que registra `activity('geocodificacion')` en :93-99.
  - La acción «Geocodificar» de `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:280-341`, con un modal de cesión a terceros (Ley 21.719), `activity('personas')` en :309-312 y `estaEnLaComuna()` en :103-112.

**Autocompletado**
- Panel, `IncidenteForm.php:202-270`: `Select calle_sugerida` (`dehydrated(false)`, con `Calle::sugerencias`). Al elegir rellena `direccion` y el centro. El `TextInput direccion` con `live(onBlur)` también fija el centro si el texto coincide exacto con una calle. **No guarda qué calle era.**
- Público: `CallesPublicasController` (`/denuncia/calles`) y `resources/js/publico/components/denuncia/Callejero.tsx`.

**Incidentes y territorio**
- `incidentes` no tiene `calle_id` ni `sector`. `Incidente::booted()` tiene `creating` (:175) y `saving` (:184).
- `app/Support/Consola/Muro/ZonaDesdeDireccion.php:23-35` recorta la dirección desde el primer dígito.
- `app/Support/Territorio\LimiteComunal`, singleton (`AppServiceProvider.php:176`), con `contiene()` en :52.

**Patrones a seguir**
- Patrón de Resource de catálogo: `app/Filament/Resources/TipoIncidentes/` con `TipoIncidentePolicy`.
- Permisos en `database/seeders/RolesSeeder.php`:
  - `$lectura` (:74-97) incluye `view_any_tipo_incidente` y `view_tipo_incidente` (:75).
  - `$escrituraCatalogo` (:108-111) es «el catálogo lo define la jefatura» y lo tienen SUPERVISOR y JEFATURA.

**Tests existentes**
- `tests/Feature/CallejeroTest.php`, `CallejeroVersionadoTest.php`, `CallejeroEnElDespliegueTest.php`, `CallejeroEnElFormularioDelIncidenteTest.php` y `Publico/CallesPublicasTest.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No formalmente.** La envoltura «catálogo primero, OSM después» es una función con dos pasos. Una cadena de responsabilidad para dos proveedores fijos sería ceremonia.

## Tarea 1 — catálogo editable en el panel

- **Migración** `add_origen_a_calles`:
  - `origen` string(10), por defecto `'osm'`, indexado. Valores `osm` y `manual`.
  - `editado_en` timestamp nulable.
  - Todas las filas existentes quedan `osm`.
- **`ImportarCalles`**:
  - No modifica una calle con `origen = manual` ni una con `editado_en` no nulo. La cuenta en «omitidas por edición manual» en la salida.
  - El resto sigue igual: `updateOrCreate` y nunca `sector`.
- **`CalleResource`** en `app/Filament/Resources/Calles/`, con el patrón de `TipoIncidentes`:
  - `$navigationGroup = 'Configuración'` si el grupo ya existe en develop. Si no, el mismo grupo que `TipoIncidenteResource`.
  - Etiqueta «Calles».
  - Tabla:
    - columnas `nombre` (buscable, ordenable), `sector` (buscable, ordenable, «Sin sector» cuando es nulo), `origen` («OSM» o «Manual», en texto) y `updated_at` (ordenable);
    - filtros por `sector` (SelectFilter con los sectores distintos, más la opción «Sin sector») y por `origen`;
    - `defaultSort('nombre')`.
  - Formulario:
    - `nombre` requerido y único por `nombre_norm`. `nombre_norm` se calcula en el modelo con `Calle::normalizar` y no se edita.
    - `sector`: `TextInput` con `datalist` o `Select` buscable con creación, sugiriendo los sectores existentes.
    - `centro_lat` y `centro_lng`, numéricos y requeridos al crear. La regla valida que el punto esté dentro de `LimiteComunal::contiene()` y, si no, muestra el error en texto «El punto queda fuera de la comuna de Graneros».
  - Al crear: `origen = manual`. Al editar: `editado_en = now()`.
  - Sin borrado. Una calle puede estar referenciada por incidentes (Tarea 2).
  - Texto de atribución en la página de lista: «Datos de calles: © colaboradores de OpenStreetMap (ODbL), más las calles cargadas por la Municipalidad».
- **`CallePolicy`** con el patrón de `TipoIncidentePolicy`.
- **Permisos**:
  - `view_any_calle` y `view_calle` en `$lectura`.
  - `create_calle` y `update_calle` en `$escrituraCatalogo`.
  - Sin `delete_*`.
  - Agrega los permisos nuevos a los tests que listan permisos (`git grep -ln "widget_resumen_operativo\|view_any_tipo_incidente" tests`, por ejemplo `ShieldConservaLaNomenclaturaV3Test.php` y `Sesion/PermisosDelRolExentoTest.php`) solo en la medida en que su lista exacta lo exija.
- **Tests** en `tests/Feature/Calles/CatalogoDeCallesTest.php`:
  1. Un SUPERVISOR crea «Los Quinotos» con sector y punto dentro de la comuna. Queda `origen = manual` y aparece en `Calle::sugerencias('quinot')`.
  2. Un punto fuera de la comuna da el error de validación en texto.
  3. Un nombre que ya existe, normalizado (por ejemplo «los  QUINOTOS»), da el error de unicidad.
  4. Editar el sector de una calle OSM deja `editado_en` y, después, `calles:importar` con un geojson de prueba que trae esa calle con otro centro NO la pisa. Una calle OSM sin editar sí se actualiza.
  5. Un OPERADOR ve la lista (200) y no puede crear (403 en la página create).
  6. El filtro «Sin sector» muestra solo las calles con sector nulo.
  7. `CallejeroTest` y `CallejeroEnElDespliegueTest` siguen en verde.

Verificación (entorno aislado de Seguridad: contenedor MariaDB PROPIO de este carril, o base `sistema_test_catalogo_calles` vía `phpunit.xml` local con `git update-index --skip-worktree`, que nunca se commitea y se borra al terminar. Nunca el `app` del checkout principal ni la `sistema_test` compartida. **Solo archivos filtrados, sin `--parallel`**):

```bash
bash "$S/verificar.sh" catalogo-calles 1 --rojo '<pest aislado> tests/Feature/Calles/CatalogoDeCallesTest.php'
bash "$S/verificar.sh" catalogo-calles 1 '<pest aislado> tests/Feature/Calles/CatalogoDeCallesTest.php tests/Feature/CallejeroTest.php tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/CallejeroVersionadoTest.php tests/Feature/ShieldConservaLaNomenclaturaV3Test.php tests/Feature/Sesion/PermisosDelRolExentoTest.php'
```

Commit: `feat(calles): catálogo editable en el panel; el importador OSM respeta las calles cargadas o editadas a mano`.

## Tarea 2 — cada incidente sabe su calle

- **Migración** `add_calle_id_a_incidentes`: `calle_id` foreignId nulable hacia `calles`, con `nullOnDelete()` e índice.
- **`Incidente::calle(): BelongsTo`.**
- **`App\Support\Calles\ReconocedorDeCalle::desdeDireccion(?string $direccion): ?Calle`**:
  1. Toma la parte anterior al primer dígito, con el mismo criterio de `ZonaDesdeDireccion`.
  2. Quita prefijos de tipo de vía comunes: «avenida», «av.», «av», «calle», «pasaje», «pje.» y «psje».
  3. Normaliza con `Calle::normalizar`.
  4. Busca coincidencia **EXACTA** de `nombre_norm`. Si no hay, prueba agregando cada prefijo de vía frente al nombre, porque en OSM el nombre puede traer «Avenida …».
  5. Si no encuentra nada, devuelve `null`. **Nunca** usa LIKE ni coincidencia parcial: sin certeza, queda sin calle.
  - Docblock: por qué solo coincidencia exacta.
- **`Incidente::saving`**: si cambió `direccion` y `calle_id` no se fijó en este mismo guardado, recalcula `calle_id` con el reconocedor.
  - Si la dirección queda vacía, `calle_id` queda nulo.
  - Sin consultas cuando `direccion` no cambió.
- **`IncidenteForm`**: al elegir en `calle_sugerida`, además fija un `Hidden::make('calle_id')` con el id de esa calle. Hoy busca por nombre, así que el constructor obtiene el id con una consulta por `nombre_norm`. Si después el usuario edita `direccion`, manda el reconocedor del `saving`. No toques el resto del formulario: lo trabaja dev-10, y este cambio debe ser mínimo y localizado en el bloque :202-270.
- **Comando `incidentes:reconocer-calles`**:
  - Recorre en lotes de 500 (`chunkById`) los incidentes con `calle_id` nulo y dirección no vacía. Asigna `calle_id` con el reconocedor, actualizando solo esa columna (`updateQuietly` o una consulta directa, sin disparar eventos ni la bitácora de cambios).
  - Es idempotente. Informa reconocidos y no reconocidos. Con `--dry-run` no escribe.
  - No registra direcciones en logs ni en la salida: solo los conteos.
- **Tests** en `tests/Feature/Calles/IncidenteConCalleTest.php`:
  1. El reconocedor:
     - «Los Quinotos 123» → Los Quinotos;
     - «av. O'Higgins 45» → la calle «Avenida O'Higgins» si así está en el catálogo;
     - «LOS   quinotos» → Los Quinotos;
     - «Los Quino» → null (nunca parcial);
     - `null` o `''` → null.
  2. Crear un incidente con esa dirección deja `calle_id`. Cambiar la dirección a una no reconocida deja `calle_id` en nulo.
  3. Sin consultas extra: guardar un incidente sin cambiar la dirección no consulta `calles`. Compruébalo con `DB::listen` o con el log de consultas.
  4. El comando con `--dry-run` no escribe. Sin él, asigna lo reconocible, deja lo demás en nulo y es idempotente: una segunda corrida da 0 reconocidos nuevos.
  5. En el panel, `Livewire::test(CreateIncidente)` eligiendo `calle_sugerida` guarda `calle_id`. Usa el patrón de `CallejeroEnElFormularioDelIncidenteTest.php`.
  6. Una denuncia pública con dirección reconocible deja `calle_id`. Cubre el `saving` desde `RegistroDeDenunciaCiudadana` con el patrón de sus tests.

Verificación:

```bash
bash "$S/verificar.sh" catalogo-calles 2 --rojo '<pest aislado> tests/Feature/Calles/IncidenteConCalleTest.php'
bash "$S/verificar.sh" catalogo-calles 2 '<pest aislado> tests/Feature/Calles tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/SinLazyLoadingTest.php'
```

Commit: `feat(calles): cada incidente guarda su calle, del autocompletado o por coincidencia exacta; comando para los antiguos`.

## Tarea 3 — geocodificar: catálogo primero, OSM después

- **`App\Support\Calles\Geocodificacion::buscar(?string $direccion): ?array`**, con la misma forma que `Geocoder::buscar`: `{lat, lng, nombre, aproximado}`, más `fuente: 'catalogo'|'osm'`.
  1. Si `ReconocedorDeCalle` encuentra la calle y tiene `centro_*`, devuelve el centro con `aproximado = true` (es el centro de la calle, no la numeración) y `fuente = catalogo`. No llama a terceros y no registra nada.
  2. Si no, delega en `Muni\Shared\Geocoder::buscar($direccion)` y devuelve `fuente = osm`.
  - No hay host configurable ni ninguna URL que venga del cliente.
- **Acción «Geocodificar» del `IncidenteForm`**:
  - Intenta primero el catálogo. Si acierta, fija el punto sin el modal de cesión, porque no sale a terceros, y sin `activity('personas')`.
  - Si no acierta, sigue el flujo de hoy (modal de cesión, `activity` y `Geocoder`), sin cambios.
  - `estaEnLaComuna()` sigue aplicando en ambos casos.
  - Si la estructura de la acción no permite saltar el modal antes de saber el resultado, deja el modal y solo evita la llamada a terceros y el `activity`. Explícalo en `reporte.md`.
- **`GeocodeAddresses`**: usa `Geocodificacion::buscar`. Registra `activity('geocodificacion')` y el `sleep(1)` solo cuando la fuente es OSM.
- **Tests** en `tests/Feature/Calles/GeocodificacionDesdeElCatalogoTest.php`, con `Http::fake()` para Nominatim y `Http::assertNothingSent()` cuando corresponde:
  1. Una dirección de una calle del catálogo devuelve el centro con `fuente = catalogo` y **no envía ninguna petición HTTP**.
  2. Una dirección que no está en el catálogo llama a Nominatim (falso) y devuelve `fuente = osm`.
  3. Acción del panel con una calle del catálogo: fija lat y lng, no hay `activity` en `personas` y no se envía HTTP.
  4. `GeocodeAddresses` con una dirección del catálogo: no hay HTTP ni `activity('geocodificacion')`.
  5. `GeocoderUserAgentTest` sigue en verde.

Verificación:

```bash
bash "$S/verificar.sh" catalogo-calles 3 --rojo '<pest aislado> tests/Feature/Calles/GeocodificacionDesdeElCatalogoTest.php'
bash "$S/verificar.sh" catalogo-calles 3 '<pest aislado> tests/Feature/Calles tests/Feature/GeocoderUserAgentTest.php tests/Feature/IncidenteFormDatosDelReportanteTest.php tests/Feature/ConsoleCommandsTest.php'
```

Commit: `feat(calles): geocodificar busca primero en el catálogo local y solo sale a OSM si no la encuentra`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" catalogo-calles final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/Calles tests/Feature/CallejeroTest.php tests/Feature/CallejeroEnElDespliegueTest.php tests/Feature/CallejeroVersionadoTest.php tests/Feature/CallejeroEnElFormularioDelIncidenteTest.php tests/Feature/Publico/CallesPublicasTest.php tests/Feature/GeocoderUserAgentTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/SinLazyLoadingTest.php tests/Feature/ShieldConservaLaNomenclaturaV3Test.php tests/Feature/Sesion/PermisosDelRolExentoTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa, Playwright ni el emulador** (OOM en el Xeon). La suite la valida el CI en la PR. **No edites CHANGELOG.md.** Al terminar, borra la base o el contenedor de test propio. En `reporte.md`, deja el paso de despliegue: correr `incidentes:reconocer-calles --dry-run` y después sin `--dry-run`, una vez, tras la migración.

## Fuera de alcance

- Filtro por sector en `IncidentesTable` (carril aparte, después de #318).
- Subir archivos de calles desde el panel (fase posterior).
- Polígonos de sectores.
- Cambiar `laravel-muni-shared` o el `Geocoder` del paquete.
- Autocompletado en la consola React.
- F6 (búsqueda global).
- El resto de `IncidenteForm`, `EditIncidente` y `ViewIncidente` (dev-10).

PLAN_LISTO
