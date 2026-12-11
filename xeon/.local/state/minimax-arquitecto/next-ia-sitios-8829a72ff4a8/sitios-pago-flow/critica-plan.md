# Crítica del plan `sitios-pago-flow` (ronda 6)

El plan es sólido y casi todo cuadra con el código. Las APIs de las que depende (`config/sitios.php` con `flow.*` como strings vacíos, `AvisarCotizacion`, el hook `updating` de `SitiosCotizacion`, `Resultado<T>`, `EstadoCotizacion`, `leerFragmento`) coinciden con los planes de `sitios-astro-scaffold` y `sitios-cotizador`. Los conteos también cuadran: FlowPasarela 24, IniciarPago 9, ConfirmacionFlow 26, CrearCotizacion 18, AccesoACotizacion 11, CotizacionModelo 11 y pago.test.ts 8. `filament-admin/composer.json:68` sí define `stan`, y `phpunit.xml:23` trae `APP_KEY`, que `ShouldBeEncrypted` necesita en la cola sync.

Un límite de esta revisión: nada de `sitios-cotizador`, `sitios-contacto-seguro` ni `sitios-astro-scaffold` existe todavía en el árbol. `filament-admin/app` no tiene `Sitios/` y `astro-sitios/` no existe. Lo contrasté contra sus planes, no contra código construido. El plan ya obliga a escribir `bloqueo.md` si faltan.

## Objeciones

1. **Instrucción contradictoria en `AvisarCotizacion` (Tarea 3, líneas 609-612).** Dice «agregar dos plantillas» y después enumera tres (`pago`, `pago_duplicado`, `pago_revisar`) y cierra con «tres plantillas en total». Un implementador literal puede quedarse en dos y romper el caso «avisa a César…» (`assertSentCount(3)`).
   **Corrección:** cambiar «agregar dos plantillas» por «agregar **tres** plantillas».

2. **Los tests de la Tarea 4 pasarían aunque la isla no cambiara.** `pago.test.ts` solo prueba funciones puras de `pago.ts`. Nada comprueba que `VerCotizacion.tsx` llame a `mostrarBotonPago`, `urlDePagoFlow`, `guardarParaRetorno`, `recuperarRetorno` y `history.replaceState`, ni que el botón use `aria-busy`/`aria-disabled` en vez de `disabled`. La captura obligatoria solo cubre la ruta sin datos, y el botón queda declarado «sin verificar en vivo».
   **Corrección:** agregar a `pago.test.ts` un noveno caso que lea `astro-sitios/src/components/VerCotizacion.tsx` con `readFileSync` y exija:
   - que contenga `mostrarBotonPago(c, location.search)`, `location.assign(`, `urlDePagoFlow(`, `guardarParaRetorno(`, `recuperarRetorno(sessionStorage)`, `history.replaceState(null, "", "/cotizacion/?retorno=flow#" + `, `aria-busy`, `aria-disabled` y `role="status"`;
   - que no contenga `dangerouslySetInnerHTML`.

   Subir el conteo a 9 casos.

3. **Un monto o moneda que no coincide no deja traza en la base y repite el aviso.** En el paso 6 de `VerificarPagoFlow`, ese caso solo registra un log y despacha `pago_revisar`, sin evento en `sitios_cotizacion_eventos`. Como el intento sigue `creado`, cada nueva notificación o vuelta vuelve a encolar la verificación y repite el aviso por Telegram. Choca con la trazabilidad que exige la Ley 21.719 y con la conciliación manual.
   **Corrección:** dentro de la transacción, si no existe ya un evento `pago_revisar` con ese `commerce_order` en esa cotización:
   - crear el evento `pago_revisar` con `['commerce_order', 'amount' => $e->amount, 'currency' => $e->currency, 'flow_order']`;
   - devolver `AvisarCotizacion(..., 'pago_revisar', ...)` en la lista de trabajos;
   - si ya existe, no avisar de nuevo.

   En el dataset «no confirma…», agregar `expect(SitiosCotizacionEvento::where('type','pago_revisar')->count())->toBe($revisar ? 1 : 0)`. Agregar también un caso que publique dos veces la notificación con monto distinto y verifique `Queue::assertPushed(AvisarCotizacion::class, 1)`.

4. **La Tarea 3 no vuelve a correr los tests que puede romper.** Modifica `PagoController.php`, `routes/api.php` y `AppServiceProvider.php`, que ya usaron las Tareas 1 y 2, y su verde solo corre `ConfirmacionFlowTest` y `CrearCotizacionTest`. Una regresión en `pagar` o en el `bind` recién se vería en la verificación final, ya con el commit de la tarea hecho.
   **Corrección:** el verde de la Tarea 3 pasa a ser `vendor/bin/pest tests/Feature/Sitios/ConfirmacionFlowTest.php tests/Feature/Sitios/CrearCotizacionTest.php tests/Feature/Sitios/IniciarPagoTest.php tests/Feature/Sitios/FlowPasarelaTest.php`, con `77 passed` (26 + 18 + 9 + 24).

5. **«`amount` numérico» es ambiguo en `consultar` (línea 197).** `is_numeric` aceptaría `"129960"` como string, mientras que el esquema de Flow citado dice *number*. Dos implementaciones válidas se comportarían distinto y ningún test lo fija.
   **Corrección:** escribir «`amount` con `is_int($a) || is_float($a)` (un string se rechaza → `null`)». Agregar al dataset «respuesta rara de getStatus» la fila `'monto como texto' => fn () => Http::response(['flowOrder' => 1, 'commerceOrder' => 'x', 'status' => 2, 'amount' => '1', 'currency' => 'CLP'])`. El caso sube a 25 y la Tarea 3 a 78 si se aplica la objeción 4.

6. **El vector HMAC no tiene evidencia reproducible.** La línea 120 afirma que se calculó con Python, pero no hay ningún registro en `verificacion.txt`. Si el vector estuviera mal, el implementador no podría distinguir un vector malo de un `FirmaFlow` malo. No pude recalcularlo: esta revisión es de solo lectura y sin shell.
   **Corrección:** agregar a la Tarea 1, antes del rojo:
   `bash $S/verificar.sh sitios-pago-flow 1 'test "$(python3 -I -c "import hmac,hashlib;print(hmac.new(b\"secreto-de-prueba\",b\"amount5000apiKeyXXXX-XXXX-XXXXcommerceOrderNS-2612-7KQ4PZ-1currencyCLP\",hashlib.sha256).hexdigest())")" = 35fba0167882135bbf11d60a7acdb75b223a6bc09387361df520772b8f41456a'`
   Si sale distinto de 0, el implementador escribe `bloqueo.md` y para.

7. **Las referencias de línea de `AppServiceProvider` ya no serán ciertas (líneas 201-202 y 650-651).** El plan dice «`register()` (hoy vacío, `AppServiceProvider.php:15-18`)» y «patrón de `AppServiceProvider.php:23-48`». Hoy es así, pero `sitios-contacto-seguro` y `sitios-cotizador` agregan limitadores en `boot()` y probablemente bindings en `register()` antes de este plan. Con la regla «si contradice el código real → `bloqueo.md`», el implementador podría bloquearse sin motivo.
   **Corrección:** reemplazar por «agregar `$this->app->bind(PasarelaDePago::class, FlowPasarela::class);` al final de `register()`, sin tocar lo existente» y «llamar a `limitarFlowSitios()` como última línea de `boot()`, siguiendo el patrón de `limitarCotizacionesSitios()`».

CRITICA: OBJECIONES
