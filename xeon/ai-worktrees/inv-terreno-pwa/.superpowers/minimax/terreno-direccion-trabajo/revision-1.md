## Revisión de `terreno-direccion-trabajo`, ronda 1

La implementación cumple el plan en casi todo. Quedan dos desvíos pequeños, y por eso el veredicto es CAMBIOS.

### Lo que comprobé contra el diff y está bien
- **Alcance:** los 19 archivos tocados están en la lista permitida. `AltaDeActivoController`, `VerificarActivoRequest`, `ContextoInventarioData`, `resources/js/**` (salvo `generated.d.ts`), las policies y Filament quedan sin cambios. En `AltaDeActivosTest.php` solo cambiaron el título de `:121` y la aserción de `:125`.
- **`DireccionDeTrabajo`:** sigue el orden del plan (cuenta general, luego encargado, luego null). Ata la elección a la cuenta, olvida la clave cuando el valor está corrupto o la dirección ya no existe, y guarda el resultado una vez por petición, incluido el null. No guarda estado estático, así que es seguro con Octane.
- **Escrituras:** el código de `GuardarActivoRequest::authorize()` y `rules()`, `ElegirDireccionDeTrabajoRequest` y `DireccionDeTrabajoController` coincide al pie de la letra con el plan. El chequeo de `AuditoriaRecintoController::autorizar()` y el de `RegistrarDetallesRequest::authorize()` están donde el plan los pide y lanzan la misma `ModelNotFoundException`.
- **Lecturas:** `BootstrapController` calcula la dirección una sola vez y no cambia `direccion_fija_id`. La lista de direcciones sigue completa. Las rutas tienen el throttle de escritura y están dentro del grupo `/api/v1`.
- **Seguridad:** no encontré inyección, IDOR nuevo ni secretos. El oráculo del alta queda cerrado de dos formas: el encargado recibe el mismo 422 que con un recinto inexistente, y las cuentas sin rol de inventario reciben 403 antes de validar.
- **Tests:** los 17 de aceptación existen, todos los PUT y DELETE afirman su status, hay controles positivos y se aplica la regla de `flushSession`.
- **Verificaciones según `verificacion.txt`:**
  - El rojo falla por la lógica, como pide el plan. El primer intento salió con código 2, pero se repitió y salió con 1.
  - En verde pasan el test de estructura, Pint, PHPStan sin errores y `types:check`.
  - La corrida de las cuatro suites dio 65 tests en verde.
  - Los dos escáneres no reportan hallazgos altos.
  - La corrida final (Api + Checklist + Panel) dio 250 tests en verde.

  Todo esto es coherente con el diff.

### CAMBIOS
1. **`tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php:388`** (línea 1007 del diff): el test 16 usa la clave escrita a mano, `withSession(['inventario.direccion_de_trabajo' => 'abc'])`. El plan pide `withSession([DireccionDeTrabajo::CLAVE => 'abc'])`. El cambio a texto fijo vino en el commit `abf7b2b`, para que el rojo no fallara por la clase inexistente; ahora la clase existe. Si `CLAVE` cambiara, el test pasaría sin probar nada: las búsquedas dan 200, el bootstrap da null y `session()->has(CLAVE)` da false igual.
   **Corrección:** cambiar esa línea a `$this->withSession([DireccionDeTrabajo::CLAVE => 'abc']);`.
2. **`app/Http/Controllers/Api/V1/ResuelveActivoVisible.php:22`:** el plan (Tarea 1, punto 9) obliga a actualizar el comentario de `:21`, el docblock de `NO_ENCONTRADO`. Sigue diciendo solo «no existe» y «no visible».
   **Corrección:** `/** Mismo cuerpo y status para «no existe» y «no visible» (incluye lo que queda fuera de la dirección de trabajo: `visiblesEnTerrenoPara`, `DireccionDeTrabajo`): sin oráculo de existencia. */`.

### Observaciones (no bloquean)
- `DireccionDeTrabajo::direccionValida` (`app/Support/DireccionDeTrabajo.php`) también acepta un `usuario` guardado como texto y lo compara como texto. El plan pedía `usuario:int`. No tiene efecto práctico, porque solo `fijar()` escribe ese valor y siempre como entero.
- Falta una condición del plan: la Tarea 1 solo se aprueba con `DireccionDeTrabajoTest` en verde en GitHub y visible en el log. Ese paso es posterior (push y `ci-github.sh`) y no hay evidencia todavía.

VEREDICTO: CAMBIOS
