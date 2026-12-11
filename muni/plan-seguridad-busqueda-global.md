# Plan

F6 «Búsqueda global» en seguridad-graneros. Lo pidió César vía dev-b4.

Las decisiones de César del 24-11 están en `/home/cesar/Dev/reports/muni/seguridad-f6-busqueda-global-decisiones-20261124.md`:

1. **RUT**: índice ciego HMAC con una clave **dedicada** `INDICE_RUT_CLAVE` (nunca `APP_KEY`). Exige el RUT completo con DV válido, tiene un throttle propio y deja registro en `activity_log` sin el RUT ni su hash.
2. **Patente**: se busca en `procedimiento_fotos.patente_confirmada` y lleva al incidente del procedimiento.
3. **Dirección**: espera a F9. Queda fuera.

La búsqueda funciona en el panel (búsqueda global de Filament, `ctrl+k` ya configurado) y en la consola (atajo `Ctrl+K`). Respeta el alcance y las policies.

Esto revierte, por decisión de César, la nota de `app/Http/Controllers/DenunciaCiudadanaController.php:28-37`, que rechazaba un índice determinista del RUT. Hay que actualizar ese comentario para que remita a esta decisión.

## Diagnóstico (develop ef1f1e7f)

- **RUT del incidente**: `incidentes.reportante_rut_norm` guarda `RutHelper::normalize` cifrado con `EncryptedSeguro` (IV aleatorio, `app/Models/Incidente.php:169`). No tiene índice. Se escribe en `app/Services/Publico/RegistroDeDenunciaCiudadana.php:274`.
  - `Muni\Shared\RutHelper` (`vendor/muni-graneros/laravel-muni-shared/src/RutHelper.php`) expone `clean`, `normalize`, `format`, `validate` y `calcularDv`.
- **Patrón de índice ciego**: `app/Support/Vecino/IndiceDeCorreo.php:13-18` (`hash_hmac('sha256', …, config('app.key'))`).
  - Se recalcula en `Incidente::saving` (`:184-194`).
  - El relleno lo hace `app/Console/Commands/IndexarCorreosDeDenunciantes.php`.
  - El borrado ocurre en `app/Console/Commands/AnonimizarDenunciantes.php:73-85` y en `app/Models/Persona.php:238-247`.
  - Tests: `tests/Feature/Vecino/IndiceDeCorreoTest.php`.
- **Patente**: `procedimiento_fotos.patente_leida` y `patente_confirmada`, sin cifrar y sin índice (`database/migrations/2026_09_22_100000_agregar_vision_a_fotos_y_capturas_de_camara.php:17,24-27`). Modelo en `app/Models/ProcedimientoFoto.php:27-31,105-117`. `Procedimiento::incidente()` puede ser nulo.
- **Panel**: `IncidenteResource::$recordTitleAttribute = 'folio'` (`app/Filament/Resources/Incidentes/IncidenteResource.php:59`) ya activa la búsqueda global por folio.
  - `getEloquentQuery()` aplica `AlcanceDeIncidentes::aplicar` (`:71-81`).
  - `AdminPanelProvider.php:238` define `globalSearchKeyBindings(['command+k','ctrl+k'])`.
- **Consola**: no hay búsqueda en el servidor.
  - Rutas en `routes/consola.php:64-` (grupo con `auth`, `mfa`, `mfa.fuerte`, `can:access_panel_admin`, `SoloOperacionDeLaCentral` y `throttle:consola`, que da 120/min por usuario según `AppServiceProvider.php:763-771`).
  - Los atajos viven en `resources/js/consola/sala/atajos.ts`: `MAPA_DE_ATAJOS` en `:27-41`, la leyenda en `:44-56`, e `instalarAtajos` en `:143-180`, que **ignora Ctrl/Alt/Meta** en `:145` y también modales y campos en `:162`. Se pueden apagar por WCAG 2.1.4 (`:70-83`).
  - Se montan en `pages/Sala.tsx:225,232`. La ayuda está en `components/sala/AyudaDeAtajos.tsx`.
- **Bitácora de búsquedas sensibles**: `app/Privacidad/BuscadorDePersonas.php:88-94` usa el log `privacidad` y solo guarda `cantidad`, nunca el término.
- **Alcance**: `app/Support/Despacho/AlcanceDeIncidentes.php`, con `usuario()` (:49), `soloEmergencias()` (:62), `aplicar()` (:88) y `permite()` (:101).
- **Tipos TS**: se generan desde las Data classes (`php artisan typescript:transform` → `resources/js/consola/types/generated.d.ts`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Un buscador que detecta el tipo de término y aplica una consulta acotada por cada tipo. Tres ramas fijas no justifican una estrategia polimórfica.

## Tarea 1 — índice ciego del RUT

- `config/indices.php` (nuevo): `'rut_clave' => env('INDICE_RUT_CLAVE')`. Sin valor por omisión. Documéntalo en `.env.example` con el comentario: «clave dedicada (no APP_KEY), 32+ bytes aleatorios; rotarla exige `incidentes:indexar-ruts --todos`».
- `app/Support/Indices/IndiceDeRut.php`:
  - `calcular(?string $rut): ?string`:
    - Devuelve null si no hay clave configurada, si el RUT es nulo o vacío, o si `! RutHelper::validate($rut)`.
    - En otro caso devuelve `hash_hmac('sha256', RutHelper::normalize($rut), clave)`.
  - `disponible(): bool`: hay clave y mide al menos 32 bytes.
  - Docblock: por qué la clave es dedicada (unos 30 millones de RUT posibles, inversión por fuerza bruta si la clave se filtra; rotar `APP_KEY` no debe romperlo) y que esto lo decidió César el 24-11.
- Migración: `incidentes.reportante_rut_indice` como `char(64)` nulable, con índice.
- `Incidente::saving`: si cambió `reportante_rut_norm`, recalcula `reportante_rut_indice` con `IndiceDeRut::calcular` (el atributo ya llega descifrado al modelo). Sigue el patrón del correo en `:184-194`.
- Comando `incidentes:indexar-ruts {--todos}`, con el patrón de `IndexarCorreosDeDenunciantes`:
  - Sin `--todos`, procesa solo los que tienen `reportante_rut_norm` no nulo e índice nulo. Con `--todos`, recalcula todos (rotación de la clave).
  - Usa `chunkById(500)` y escribe solo la columna, sin eventos.
  - Muestra solo conteos. Nunca imprime RUT.
  - Sin clave: sale con un código distinto de 0 y el mensaje «Falta INDICE_RUT_CLAVE».
- Anonimización: agrega `'reportante_rut_indice' => null` en `AnonimizarDenunciantes.php` (junto a `:81-82`) y en `Persona.php` (junto a `:243-244`).
- Actualiza el comentario de `DenunciaCiudadanaController.php:28-37`: la búsqueda del panel y la consola usa ahora un índice HMAC con clave dedicada (decisión de César, 24-11, F6); la consulta pública por folio sigue igual.
- Tests en `tests/Feature/Busqueda/IndiceDeRutTest.php`:
  1. Mismo RUT con formatos distintos («12.345.678-5» y «123456785») da el mismo índice. Un RUT distinto da otro índice. Un RUT inválido o vacío da null.
  2. Sin clave configurada, el índice es null y `disponible()` es false.
  3. El índice NO depende de `APP_KEY`: cambiar `app.key` no cambia el índice.
  4. Al crear un incidente con RUT se guarda el índice. Al cambiar el RUT, se recalcula.
  5. El comando rellena los que faltan, es idempotente y `--todos` recalcula tras cambiar la clave. Su salida no contiene el RUT.
  6. `AnonimizarDenunciantes` y el borrado de `Persona` dejan el índice en null. Usa el patrón de los tests existentes de anonimización (`git grep -l AnonimizarDenunciantes tests`).

Verificación (entorno aislado de Seguridad: contenedor MariaDB PROPIO de este carril, o base `sistema_test_busqueda_global` vía `phpunit.xml` local con `git update-index --skip-worktree`, nunca commiteada y borrada al terminar; nunca el `app` del checkout principal ni la `sistema_test` compartida. **Solo archivos filtrados, sin `--parallel`**. En el entorno de test define `INDICE_RUT_CLAVE` con `config()->set` en cada test; nunca en un archivo versionado):

```bash
bash "$S/verificar.sh" busqueda-global 1 --rojo '<pest aislado> tests/Feature/Busqueda/IndiceDeRutTest.php'
bash "$S/verificar.sh" busqueda-global 1 '<pest aislado> tests/Feature/Busqueda/IndiceDeRutTest.php tests/Feature/Vecino/IndiceDeCorreoTest.php'
```

Commit: `feat(busqueda): índice ciego del RUT con clave dedicada, relleno y borrado al anonimizar`.

## Tarea 2 — buscador en el servidor y búsqueda global del panel

- `app/Support/Busqueda/BuscadorDeIncidentes.php`, método `buscar(string $termino, ?User $usuario): ResultadoDeBusqueda`. El resultado es un DTO o Data con `tipo` (`folio`|`rut`|`patente`|`vacio`|`rut_no_disponible`) y `incidentes`, una colección de a lo más 10.
  - Lee el término con `trim` y un tope de 40 caracteres.
  - Detecta el tipo en este orden:
    1. **RUT**: el término, sin puntos ni guion, tiene 8 o 9 caracteres con DV válido (`RutHelper::validate`).
       - Si `! IndiceDeRut::disponible()`, devuelve tipo `rut_no_disponible` sin resultados.
       - Si no, `where('reportante_rut_indice', IndiceDeRut::calcular($termino))`.
    2. **Folio**: coincidencia exacta o por prefijo del folio. Usa el formato real (revisa `git grep -n "folio" app/Models/Incidente.php`) y `LIKE 'prefijo%'` con comodines escapados, desde 3 caracteres.
    3. **Patente**: se normaliza a mayúsculas sin espacios ni guiones y debe tener entre 5 y 6 caracteres alfanuméricos. Es coincidencia EXACTA sobre `procedimiento_fotos.patente_confirmada`, comparada igual de normalizada.
       - Si hace falta, agrega una columna `patente_confirmada_norm` generada o calculada, con índice. Así lo exige el plan: no se hace LIKE `%…%` sobre la tabla.
       - Lleva a los incidentes de esos procedimientos (`whereHas('procedimientos.fotos', …)` o la relación que exista; los procedimientos sin incidente no entran).
    4. Si no calza con nada, devuelve tipo `vacio`.
  - SIEMPRE parte de `AlcanceDeIncidentes::aplicar(Incidente::query(), $usuario)` y filtra con `$usuario->can('view', $incidente)` antes de devolver.
  - Trae `with(['tipo'])`, ordena por `created_at` desc, con límite 10 y sin N+1.
  - Bitácora: `activity('busquedas')->causedBy($usuario)` con las propiedades `{tipo, cantidad, superficie: 'panel'|'consola'}` para TODA búsqueda de tipo `rut` o `patente`, aunque no tenga resultados. Nunca guarda el término, el RUT ni su hash.
- Panel: en `IncidenteResource`, `getGloballySearchableAttributes()` → `['folio']`. Sobrescribe el método de resultados de la búsqueda global que exista en Filament 5.11 (revisa `vendor/filament/filament/src/Resources/Resource.php` o `Concerns/HasGlobalSearch.php`: `getGlobalSearchResults` u otro equivalente) para que, cuando el término sea RUT o patente, use `BuscadorDeIncidentes` con `superficie = panel`. Con folio, sigue el comportamiento normal con `getEloquentQuery()`.
  - Detalles del resultado: tipo, estado y fecha. **Nunca** nombre, teléfono, correo ni RUT del denunciante.
- Throttle: limitador `busqueda` en `AppServiceProvider`, 10/min por usuario para RUT y patente, aplicado dentro del buscador con `RateLimiter::attempt` y la llave `busqueda:<user_id>` (nunca el término). Al pasarse, el tipo es `limite` y no hay resultados.
- Tests en `tests/Feature/Busqueda/BuscadorDeIncidentesTest.php`:
  1. Un RUT válido encuentra el incidente con ese RUT. El mismo RUT con otro formato también. Un RUT con DV inválido no se interpreta como RUT.
  2. Sin `INDICE_RUT_CLAVE`, el tipo es `rut_no_disponible` y no hay resultados.
  3. Folio: el exacto y el prefijo de 3 caracteres o más encuentran el incidente. Un `%` en el término no actúa como comodín.
  4. Patente: «AB-CD 12» encuentra el incidente cuyo procedimiento tiene una foto con `patente_confirmada` «ABCD12». `patente_leida` sin confirmar NO cuenta. Un procedimiento sin incidente no aparece.
  5. Alcance: gestión de riesgo no encuentra incidentes fuera de Emergencias, ni por RUT ni por patente.
  6. Bitácora: una búsqueda por RUT con resultado y otra sin resultado dejan una entrada `busquedas` cada una, con `tipo` y `cantidad`. Ninguna entrada contiene el RUT, sus dígitos ni el hash (revisa `properties` y `description`).
  7. Throttle: la búsqueda 11 por RUT dentro del mismo minuto da `limite`.
  8. Panel: la búsqueda global de Filament (`Filament::getGlobalSearchProvider()->getResults(...)` o la API de 5.11) con un RUT devuelve el folio del incidente, y los detalles no incluyen datos del denunciante.
  9. Sin N+1 (`preventLazyLoading` activo).

Verificación:

```bash
bash "$S/verificar.sh" busqueda-global 2 --rojo '<pest aislado> tests/Feature/Busqueda/BuscadorDeIncidentesTest.php'
bash "$S/verificar.sh" busqueda-global 2 '<pest aislado> tests/Feature/Busqueda tests/Feature/GestionDeRiesgoTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/SinLazyLoadingTest.php'
```

Commit: `feat(busqueda): buscador por folio, RUT y patente con alcance, bitácora y límite; búsqueda global del panel`.

## Tarea 3 — búsqueda en la consola con Ctrl+K

- Ruta: `GET /consola/buscar?q=` (`consola.buscar`), dentro del grupo de la consola. `BusquedaController` responde JSON `ResultadoDeBusquedaData` (Data class, tipos TS generados) con `tipo` y `incidentes[]`. Cada incidente lleva `{id, folio, tipo, estado, estado_label, creado_en, url}`, donde `url` = `IncidenteResource::getUrl('view', …)` del panel. Usa `superficie = consola`.
  - Valida `q` como requerido, string, máximo 40.
  - Respuestas: 422 si falta `q` y 429 si se supera el límite.
- `atajos.ts`: agrega una rama para `Ctrl+K` / `Meta+K` que abre la búsqueda. Es la ÚNICA combinación con modificador permitida. Respeta el interruptor que apaga los atajos (WCAG 2.1.4) y no se dispara dentro de un modal abierto. Súmala a la leyenda (`:44-56`) y a `AyudaDeAtajos`.
- Componente `components/sala/BuscadorGlobal.tsx`, con el patrón del diálogo de la consola que ya exista (busca `role="dialog"` en `resources/js/consola/components`):
  - Diálogo modal que atrapa el foco, se cierra con `Esc` y devuelve el foco al elemento anterior.
  - Campo con `label` visible «Buscar por folio, RUT o patente».
  - Debounce de 300 ms y `AbortController`.
  - Lista de resultados con enlace al panel: folio, tipo, estado y fecha. El estado va en texto, no solo en color.
  - Mensajes en texto para `vacio` («Sin resultados»), `rut_no_disponible` («La búsqueda por RUT no está disponible») y `limite` («Demasiadas búsquedas; espera un minuto»).
  - Área táctil ≥ 24×24 y `prefers-reduced-motion` respetado.
- Montarlo en `pages/Sala.tsx`.
- Tests:
  - Pest, en `tests/Feature/Consola/BusquedaEnLaConsolaTest.php`:
    1. Un operador con un RUT recibe el incidente.
    2. Sin `q` se responde 422.
    3. Gestión de riesgo recibe 403, porque la consola ya la excluye con `SoloOperacionDeLaCentral`.
    4. El JSON no contiene datos del denunciante.
    5. La búsqueda 11 por RUT responde 429 o tipo `limite`, uno de los dos según lo que decidas, pero consistente.
  - vitest:
    - `atajos.test.ts`: `Ctrl+K` y `Meta+K` disparan `buscar-global`, no se disparan con los atajos apagados, y las demás combinaciones con Ctrl siguen ignoradas.
    - Un test del componente con Testing Library, si el repo lo usa: Esc cierra el diálogo y los mensajes aparecen en texto. Si no lo usa, extrae la lógica de mensajes a un `.ts` puro y pruébala ahí.

Verificación:

```bash
bash "$S/verificar.sh" busqueda-global 3 --rojo '<pest aislado> tests/Feature/Consola/BusquedaEnLaConsolaTest.php'
bash "$S/verificar.sh" busqueda-global 3 '<pest aislado> tests/Feature/Consola/BusquedaEnLaConsolaTest.php tests/Feature/Busqueda'
bash "$S/verificar.sh" busqueda-global 3 'npx vitest run resources/js/consola/sala/atajos.test.ts'
bash "$S/verificar.sh" busqueda-global 3 'npx tsc --noEmit'
```

Commit: `feat(consola): búsqueda global con Ctrl+K por folio, RUT y patente`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" busqueda-global final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/Busqueda tests/Feature/Consola/BusquedaEnLaConsolaTest.php tests/Feature/Vecino/IndiceDeCorreoTest.php tests/Feature/GestionDeRiesgoTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/SinLazyLoadingTest.php
npx vitest run resources/js/consola/sala
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa, Playwright ni el emulador.** **No edites CHANGELOG.md.** Al terminar, borra la base o el contenedor de test propio.

En `reporte.md` deja los pasos de despliegue:
1. Generar `INDICE_RUT_CLAVE` (32+ bytes aleatorios) en el secreto de producción.
2. Migrar.
3. Correr `php artisan incidentes:indexar-ruts`.

Sin la clave, la búsqueda por RUT queda «no disponible» y el resto funciona.

## Fuera de alcance

- Buscar por dirección (espera a F9) y buscar en `personas` (es materia de ARCOP).
- Cambiar `laravel-muni-shared` o `AlcanceDeIncidentes`.
- La consulta pública por folio (`BuscadorDeAviso`).
- La app de terreno.
- `IncidenteForm`, `EditIncidente` y `ViewIncidente` (dev-10).

PLAN_LISTO
