Revisé el plan completo (1.818 líneas) contra el código actual (`filament-admin/routes/api.php`, `AppServiceProvider.php`), el catálogo real, `assets-sitios/plantillas.json` y los planes de los que depende (`sitios-astro-scaffold`, `sitios-catalogo-y-paginas`, `sitios-contacto-seguro`). Los números de control cuadran contra el catálogo y la división por 1,19, igual que los conteos de casos (44/11/18/11/2/16). También existen las claves `dominios.costos.*` y `avisos.*`, las firmas de `Catalogo::desdeArchivo(?string)`, `Huellas`, `IpCliente` y `Telegram::enviar`, y `cafeteria` en `plantillas.json`. Las objeciones que quedan:

1. **El aviso a Telegram puede llevar el nombre del cliente y ningún test lo detecta.** En la Tarea 3, paso 7 de la demo (`AvisarCotizacion($code, $nombre, 'demo', …)`), y en la Tarea 4 (`AvisarCotizacion($code, $nombre, 'aceptada', …)`), `$nombre` es ambiguo. En el controlador, `nombre` es el campo de la petición con el nombre de la persona. Un implementador literal manda ese dato personal a Telegram, y los tests solo miran `evento` y `total` (`CrearCotizacionTest` l. 802, `AccesoACotizacionTest` l. 1160).
   **Corrección:**
   - En `store`, el segundo argumento es siempre `$res->nombreServicio`.
   - En `aceptar`, es `$catalogo->servicio($fila->service_code)['nombre']`, con guarda `is_string` y, si falla, `service_code`.
   - Aserciones a agregar:
     - l. 802: `&& $j->servicio === 'Landing'`.
     - Test de la demo: `Queue::assertPushed(AvisarCotizacion::class, fn ($j) => $j->evento === 'demo' && $j->servicio === 'Demo gratis' && $j->plantilla === 'cafeteria')`, antes del segundo `Queue::fake()`.
     - l. 1160: `&& $j->servicio === 'Landing'`.

2. **El 201 «indistinguible» de la demo repetida sirve para saber si un correo ya pidió una demo.** El paso 5 de la Tarea 3 devuelve una URL con token. Quien la recibe hace `GET /api/sitios/cotizaciones/{codigo}` con ese token. Si responde 404, el correo ya pidió una demo en los últimos 30 días; si responde 200, no. Eso contradice lo que el plan cita de la spec §6.7, y el test solo compara claves del JSON (l. 922). Además, cualquiera crea demos a nombre de un correo ajeno y ve la URL.
   **Corrección:**
   - Para `servicio = demo`, la API responde siempre `202 {"data":{"recibido":true}}`, sin `codigo` ni `url`, tanto en el pedido nuevo como en el repetido. El enlace viaja solo por correo.
   - El test l. 917–926 afirma `assertExactJson(['data' => ['recibido' => true]])` en ambos casos.
   - En la Tarea 4, `emitirParaAcceso` de la demo toma el token desde el `EnviarCotizacionPorCorreo` que quedó en la cola: `Queue::assertPushed(..., function ($j) use (&$tok) { $tok = $j->token; return true; })`.
   - En `Cotizador.tsx`, con `servicio === "demo"` y `ok`, se muestra en `role="status"` el texto «Te mandamos el enlace de tu demo a tu correo.» y no se llama a `location.assign`.
   - `crearCotizacion` acepta 202 solo cuando se pidió la demo, con un test unitario.

3. **`WidgetTurnstile` no se va a dibujar.** El texto dice «inserta una sola vez el script y llama `window.turnstile?.render(…)`». Si se hace en el mismo `useEffect`, `window.turnstile` todavía es `undefined` y el `?.` lo silencia. En `VerCotizacion`, el widget además se monta y desmonta con las casillas: al volver a montarlo, el `load` ya pasó. Ningún test lo cubre.
   **Corrección:**
   - Si `window.turnstile` existe, `render` de inmediato.
   - Si no, buscar el script por `src` (y crearlo si no existe) y llamar `render` en su evento `load`.
   - En la limpieza del efecto, `window.turnstile?.remove?.(widgetId)`. Agregar `remove?(id: string): void` a `src/lib/turnstile.d.ts`; es el mismo archivo y no es una segunda declaración.
   - Extraer la decisión a una función pura `cargarTurnstile(win, doc, alListo)` en `src/lib/cotizacion.ts`, con dos tests: con `turnstile` presente llama de inmediato; ausente, espera el `load`.

4. **La aceptación en `VerCotizacion` está a medio especificar.**
   - (a) No se fija el cuerpo del POST. **Corrección:** `{ acepta_terminos: true, terminos_version: c.terminos_version, acepta_exclusion_retracto: true, "cf-turnstile-response": token }`.
   - (b) No dice qué mostrar ante `conflicto`, `validacion`, `limite`, `servicio` y `red` de `aceptarCotizacion`. Tampoco ante `no_encontrada`, `limite` y `red` de `obtenerCotizacion`. **Corrección:**
     - `no_encontrada` muestra el mismo texto que «sin fragmento válido».
     - `conflicto` muestra el `mensaje` en `role="alert"`.
     - `validacion` muestra el texto junto a la casilla, con `atributosError`.
     - El resto usa su `MENSAJES`.
     - Todo resultado que no sea `ok` incrementa `reinicio`.
   - (c) La etiqueta «(sitios-v1)» va fija en el texto. **Corrección:** se interpola `c.terminos_version`.
   - (d) En el controlador, `accepted_terms_version` no tiene origen definido. **Corrección:** `$catalogo->terminosVersion()`.

5. **Riesgo legal: se puede aceptar una renuncia al retracto cuyo texto es un marcador.** `TEXTO_RETRACTO` es `[PENDIENTE CÉSAR…]` y el servidor igual registra `retracto_excluido_at`. Es una constancia de consentimiento sobre un texto inexistente (Ley 19.496 art. 3 bis). La única compuerta de despliegue que pone el plan es la del recurso Filament, y nada verifica el contenido de `CONTRATO-SITIOS.md` ni de `ESTADO.md`.
   **Corrección:**
   - Agregar a «Prerrequisitos de despliegue» y a la viñeta de `ESTADO.md`: «No publicar `/cotizar/` ni `/cotizacion/` mientras `TEXTO_RETRACTO`, `/legal/terminos/` o `/legal/privacidad/` contengan `[PENDIENTE CÉSAR`».
   - En `AccesoACotizacionTest`, un `it` que lea `base_path('../docs/CONTRATO-SITIOS.md')` y exija `POST /api/sitios/cotizaciones`, `GET /api/sitios/cotizaciones/{codigo}`, `X-Cotizacion-Token`, `/cotizar/` y `TEXTO_RETRACTO`. Sube a 12 casos.

6. **Hay criterios ambiguos para un implementador literal.**
   - `filasDePie`: el monto de «Saldo a la entrega» no está definido. **Corrección:** `total - cobro_ahora`.
   - `CotizacionRequest::messages()` no nombra las claves. **Corrección:** `nombre.required`, `email.required`, `email.email`, `acepta_privacidad.accepted` y `plantilla.required_if`, con los textos citados.
   - En la Tarea 3, «`show` y `aceptar` responden 404» no dice cómo. **Corrección:** métodos stub que devuelven `response()->json(['message' => 'Cotización no encontrada.'], 404)`. Si no existen, la ruta da 500 por método inexistente.

CRITICA: OBJECIONES
