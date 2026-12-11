# Plan de Construcción: Canal Autónomo y Fallback de Actualizaciones APK de Terreno

## Diagnóstico
- La app Android "Terreno Graneros" (`cl.graneros.seguridad.terreno`) contiene `ActualizadorPlugin.java` que descarga e instala APKs vía `PackageInstaller` de Android con validación SHA-256 y soporte para Android 12+ silencioso (`USER_ACTION_NOT_REQUIRED`).
- Sin embargo, `catalogo.ts` solo consulta a `dispositivos-graneros` (`/catalogo/v1/apps/.../ultima`). Si el teléfono no está enrolado en ese MDM, responde `sin-inscribir` y la app no actualiza.
- Cuando el servidor Laravel aplica `ExigirVersionMinimaDeTerreno` (HTTP 426 Upgrade Required), la app retiene eventos en cola pero no proporciona al usuario un mecanismo directo de actualización inmediata si el catálogo externo está ausente.
- El sondeo de versión ocurre cada 6 horas (`CADA_SEIS_HORAS_MS`); no hay notificación en tiempo real ante una nueva versión publicada.

## Tarea 1: Endpoint de Versión de Terreno en Servidor (Laravel)
- **Archivos:**
  - `routes/api.php`
  - `app/Http/Controllers/Api/VersionTerrenoController.php`
  - `config/despacho.php`
  - `tests/Feature/Api/VersionTerrenoTest.php`
- **Especificación:**
  - En `routes/api.php`, agregar ruta pública protegida por throttle:
    `Route::get('/terreno/version', [VersionTerrenoController::class, 'ultima'])->name('api.terreno.version');`
  - En `config/despacho.php`, agregar claves de configuración:
    `'terreno_version_vigente' => env('TERRENO_VERSION_VIGENTE', 0),`
    `'terreno_version_nombre' => env('TERRENO_VERSION_NOMBRE', '1.3.2'),`
    `'terreno_version_sha256' => env('TERRENO_VERSION_SHA256', ''),`
    `'terreno_version_url' => env('TERRENO_VERSION_URL', ''),`
    `'terreno_version_tamano' => (int) env('TERRENO_VERSION_TAMANO', 0),`
  - Si `terreno_version_vigente <= 0`, responder 204 No Content o JSON `{"disponible": false}`.
  - Si hay versión vigente, responder JSON con la forma del contrato:
    ```json
    {
      "disponible": true,
      "version": {
        "version_code": 10302,
        "version_name": "1.3.2",
        "sha256": "...",
        "tamano": 15000000,
        "notas": "Actualización de seguridad",
        "url": "https://seguridad.municipalidadgraneros.cl/api/terreno/descarga/10302",
        "obligatoria": true,
        "confirmacion": "si-se-puede-omitir"
      }
    }
    ```
- **Test primero (`tests/Feature/Api/VersionTerrenoTest.php`):**
  - Comprobar que responde datos estructurados cuando está configurado.
  - Comprobar que respeta throttle de peticiones.
  - Comprobar que `ExigirVersionMinimaDeTerreno` incluye la URL de consulta en el cuerpo del error 426 (`url_actualizacion`).
- **Verificación:** `php artisan test --filter=VersionTerrenoTest`

## Tarea 2: Evento Reverb para Notificación Inmediata de Nueva Versión
- **Archivos:**
  - `app/Events/AppActualizacionPublicada.php`
  - `app/Console/Commands/AvisarActualizacionTerreno.php`
  - `routes/channels.php`
  - `tests/Feature/AvisarActualizacionTerrenoTest.php`
- **Especificación:**
  - Evento `AppActualizacionPublicada` que implementa `ShouldBroadcastNow`.
  - Transmite por el canal de presencia o canal privado de terreno (`terreno.flota`).
  - Comando artisan `php artisan terreno:avisar-actualizacion` para disparar el broadcast al desplegar una nueva versión.
- **Test primero:** `tests/Feature/AvisarActualizacionTerrenoTest.php`
- **Verificación:** `php artisan test --filter=AvisarActualizacionTerrenoTest`

## Tarea 3: Cliente Frontend con Fallback Autónomo y Alerta 426
- **Archivos:**
  - `resources/app-terreno/catalogo.ts`
  - `resources/app-terreno/catalogo-fallback.test.ts`
  - `resources/app-terreno/ui/useActualizacion.ts`
  - `resources/app-terreno/ui/AvisoDeActualizacion.tsx`
  - `resources/app-terreno/ui/AvisoDeActualizacion.test.tsx`
- **Especificación:**
  - En `catalogo.ts`: Si `urlDelCatalogo()` es null o el catálogo externo responde `sin-inscribir` o falla de red, intentar consultar el endpoint propio del servidor `seguridad-graneros`: `/api/terreno/version`.
  - En `useActualizacion.ts`: Escuchar el evento de Reverb `AppActualizacionPublicada` para ejecutar `refrescar()` inmediatamente sin esperar las 6 horas.
  - En `AvisoDeActualizacion.tsx`: Si la app recibe HTTP 426 (bloqueo por versión mínima), mostrar modal prioritario bloqueante con el botón "Actualizar ahora" permitiendo descargar e instalar inmediatamente.
- **Test primero:** `npm run test:vitest resources/app-terreno/catalogo-fallback.test.ts`
- **Verificación:** `npm run test:vitest`

## Fuera de Alcance
- Modificar el Keystore o certificados de producción de Android.
- Tocar los flujos de pánico/SOS (deben seguir exentos de comprobaciones de versión).
- Editar políticas de autorización de Filament o migraciones de base de datos no relacionadas.

PLAN_LISTO
