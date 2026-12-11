# Reporte — seg-deps-menores (ronda 2)

## Filament queda EXCLUIDO en 5.11.3 (filament/filament y filament/upgrade)

- El plan pedía 5.11.3 → 5.12.1; `composer update filament/filament filament/upgrade --with-dependencies`
  resolvió **v5.12.2** (ambos paquetes, y `filament:upgrade` + `filament:assets` publicaron 24 archivos de `public/`).
- Con 5.12.2, la suite Pest completa (`verificar.sh seg-deps-menores 1`, registrada en `verificacion.txt`) da
  **40 failed, 430 passed, exit 1** (la misma cifra de la primera corrida de la ronda 1).
- Con ambos paquetes de vuelta en **v5.11.3** exacto (y `public/` y `composer.lock` como en HEAD), los 14 archivos
  que fallaban corren verdes: 218 tests, 1187 aserciones, 0 failed, exit 0 (registrado en `verificacion.txt`).
  Se descartan, por tanto, los otros paquetes del lock como causa.
- Causa: Filament 5.12.x. Mensajes:
  - 29 × `Component has errors: "data.latitud" => ["El campo latitud debe ser una cadena de caracteres."]`
    (a veces también `data.longitud`) en formularios del panel (los campos de coordenadas llegan como no-cadena).
  - 9 × 404 inesperado (`Expected response status code [200] but received 404`, `Failed asserting that 404 is identical to 200/403`).
  - 1 × `Component missing error: data.email`.
  - 1 × `Failed asserting that false is true.` (aserción de las pruebas de poll/MFA).
- Tests que fallan (cantidad): Calles/IncidenteConCalleTest (5), GateMfaLivewireTest (1), GuardarUbicacionDelIncidenteTest (2),
  IncidenteCreadoTest (1), IncidenteFormDatosDelReportanteTest (2), IngresoConElMismoTrabajoTest (1),
  MetodoFuerte/GestionConSesionDebilTest (4), MetodoFuerte/InscripcionObligadaTest (2), ProcedimientoResourceTest (1),
  Sesion/PollDelPanelConLaSesionVencidaTest (2), TelefonoDelReportanteEnElPanelTest (11),
  Ubicacion/PuntoMarcadoEnElMapaTest (4), Ubicacion/UbicacionDelProcedimientoTest (3), UbicarDesdeLaBandejaTest (1).
- No se tocó código de la app ni tests (fuera de alcance). Adoptar 5.12.x exige un carril propio que adapte la app.

## Mayores transitivas en npm (aceptadas, no se revierten; ninguna directa cambia de mayor)

- `@maplibre/geojson-vt` 6.1.1 → 7.0.1, arrastrada por `maplibre-gl`.
- `qs-esm` 7.0.3 → 8.0.2, arrastrada por `ziggy-js`.
