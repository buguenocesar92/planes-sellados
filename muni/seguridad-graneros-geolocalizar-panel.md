# seguridad-graneros: guardar la ubicación a mano en el panel (23-nov)

## Causa raíz (reproducida en navegador, app local con incidente ficticio en `aceptado`)
- `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:322-344`: latitud y longitud eran `TextInput::numeric()` (`<input type="number">`). El navegador descarta en silencio lo que no es un número simple: al pegar el par de Google Maps («-34.07…, -70.73…») queda `badInput` y valor vacío. Con los dos vacíos, `requiredWith` cruzado no reclama y «Guardar cambios» guarda sin coordenadas: el formulario queda vacío, como vio César.
- Ningún error de validación se avisaba fuera del campo (`BasePage::onValidationError` vacío), y corregir el punto desde el panel no emitía eventos a la sala ni al tablero.
- Descartado: servidor, política y estado `aceptado` (un test Livewire con `fillForm` + `save` guarda bien). El incidente 5 de producción tiene `origen_ubicacion = geocodificada`, no `sin_precisar`.
- El geocodificar del panel y la búsqueda de calles funcionan en el servidor (328 calles en producción; `Calle::sugerencias('manuel')` = 6). Lo de «no busca» queda para la ronda siguiente, en navegador real.

## Rama bugfix/claude-guardar-ubicacion-20261123 (worktree /tmp/ai-worktrees/seguridad-geolocalizar-panel)
- 80f7f542: coma decimal y par pegado (`App\Support\Ubicacion\CoordenadaEscrita`, Adapter), reglas con mensajes claros y bbox de config.
- 2914bde2: aviso en pantalla «No se guardó: revisa los campos marcados» (Create y Edit).
- 43963d89: `UbicacionDelIncidenteCorregida` (`.incidente.ubicacion`, canal central) y `MuroDebeActualizarse::UBICACION` al cambiar el punto.
- Construyó Sonnet headless (MiniMax sin saldo). TDD rojo/verde registrado en las 3 tareas; la primera verificación final (tests de ubicación y formulario) pasó con exit 0.

## Pendiente
- El sistema mató al constructor por falta de memoria (Xeon ~7-8 GB libres) durante la suite completa `tests/Feature`. Faltan: suite completa Feature y Unit, phpstan, pint, red-team-fuzzer, universal-pattern-detector, `revisar`, push y PR. No se relanzó por la memoria.
- Ronda siguiente (`geolocalizar-panel`): autocompletado de dirección con `Geocoder::sugerencias()` acotado a Graneros, selector de punto en el mapa («Marcada en mapa»), aviso «Solo direcciones dentro de Graneros» en `IncidenteForm::direccion`/`calle_sugerida` y `ProcedimientoForm::direccion` (`app/Filament/Resources/Procedimientos/Schemas/ProcedimientoForm.php:83`). La consola y la app solo muestran la dirección; no tienen campos de entrada.
- Para César: catálogo local de calles de Graneros como respaldo del geocodificador (calles que no están en OpenStreetMap).
- laravel-muni-shared v1.26.0 está publicado: `Geocoder::sugerencias($q, $limite = 6, ?string $comuna = null)`. La ronda siguiente sube seguridad a ^1.26 (solo ese paquete en el lock), pasa 'Graneros' en los campos del panel y deja el filtro local como segundo filtro.
