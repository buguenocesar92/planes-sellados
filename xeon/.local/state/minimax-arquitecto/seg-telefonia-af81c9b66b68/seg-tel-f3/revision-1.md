## Revisión seg-tel-f3, ronda 1

Las verificaciones registradas son coherentes con el diff y con lo que pide el plan:

- **Tarea 1, Pest:** el rojo registrado sale en 2; la corrida verde, en 0.
- **Tarea 2, Vitest y tsc:** los dos fallaron una vez (un timeout de Vitest y `echo` posiblemente null en tsc) y se repitieron idénticos hasta salir en 0.
- **Tarea 3:** sale en 0.
- **Verificación final:** Pest, Vitest, tsc y PHPStan salen en 0. Los dos escáneres no dan ningún hallazgo alto ni medio.

En Pest todos los tests figuran como avisos. Es el ruido conocido de `file_get_contents(/app/.env)` en un worktree, no fallos.

**Backend: correcto.**
- El endpoint autoriza con `viewAny`, deja fuera a quien solo ve emergencias, va con `throttle:consola`, está en la lista blanca de Ziggy y deja la bitácora `telefonia`/`numero_consultado` sin el número.
- El vínculo hace una comprobación temprana para responder 409, y además un `UPDATE … whereNull` dentro de la transacción que cierra la carrera entre dos operadores.
- La comprobación va después del atajo de idempotencia, así que un reintento con la misma clave no da 409 por error.
- La validación de `llamada_id` responde 422.

Los problemas están en la UI y en un hueco de los tests:

1. **`resources/js/consola/sala/llamadas1511.ts:55`: abre una segunda conexión WebSocket.** `useLlamadas1511` llama a `crearEcho()`, que crea un Echo nuevo. `useSalaEnVivo.ts` ya tiene el suyo y su cabecera dice «Una sola instancia por página». El plan pedía expresamente reutilizar la conexión en vivo y el store.
   - Consecuencias: dos sockets a Reverb por operador, una firma más contra el cupo de `broadcasting-auth`, y una conexión sin contingencia ni reconciliación. Si el socket se corta, una llamada que timbra en ese rato no aparece nunca.
   - **Corrección:** suscribir `central.telefonia` (los tres `.telefonia.llamada.*`) dentro del Echo de `useSalaEnVivo`, con el mismo filtro de permiso, y despachar al store (`store.ts`) una acción `llamada1511/aviso` que aplique `aplicarLlamada`. `useLlamadas1511` pasa a leer del store sin crear Echo. Hay que ajustar `llamadas1511.test.tsx` para que pruebe la suscripción a través de `useSalaEnVivo` y el reductor del store.

2. **`resources/js/consola/components/sala/BarraLlamadaEntrante.tsx:47` y `:52`: la región viva anuncia el contador cada segundo.**
   - El contador `<span data-contador>` cambia cada segundo dentro de un `role="status"`, que implica `aria-atomic="true"`. El lector de pantalla repetiría la barra entera cada segundo mientras timbra, y eso contradice el «no interrumpe» del plan y WCAG 2.2.1/4.1.3.
   - **Corrección:** dejar en la región viva solo el texto estático («Llamada entrante al 1511 · número · anexo»). Sacar el contador de esa región o marcarlo `aria-hidden="true"`; si se quiere que se lea, ofrecerlo aparte como texto que no se anuncia. Hay que agregar un test que compruebe que el texto de la región `role="status"` no cambia entre dos ticks del reloj (con `vi.useFakeTimers()` y `advanceTimersByTime(1000)`).

3. **`resources/js/consola/components/sala/TarjetaLlamada1511.tsx:42`: llama «avisos previos» a lo que son llamadas previas.**
   - `llamada.historial` es la lista de llamadas anteriores del número (estado, hora y anexo, según `Llamada1511Data`), no incidentes. «1 aviso previo de este número» le hace creer al operador que ya hubo un incidente registrado.
   - **Corrección:** cambiar el texto a «1 llamada previa de este número» / «N llamadas previas de este número».
   - De paso, en la línea 51: mostrar la etiqueta del estado en vez de `h.estado.replace('_', ' ')`, que solo reemplaza el primer guion bajo; y usar como `key` `${h.recibida_en}-${i}`, porque dos llamadas en el mismo segundo duplican la clave.
   - Hay que actualizar la aserción `/1 aviso previo/` de `LlamadaDel1511.test.tsx`.

4. **`tests/Feature/Telefonia/LlamadaEnLaSalaTest.php:55`: falta el caso de quien solo ve emergencias.**
   - El plan pide el mismo permiso que el canal, «`view_any_incidente` y no solo emergencias». El `abort_if(AlcanceDeIncidentes::soloEmergencias($usuario), 403)` de `LlamadaDeSalaController.php:31` no tiene test: si se borra, la suite sigue en verde.
   - **Corrección:** agregar un caso con un usuario que tenga `view_any_incidente` pero para el que `AlcanceDeIncidentes::soloEmergencias()` dé verdadero, con el rol o la configuración que use el repo. Debe comprobar `assertForbidden()`, `assertDontSee('987654321')` y cero entradas `numero_consultado`.

Dos cosas no las cuento como cambio:
- **«Copiar dirección anterior»:** no se implementó, pero ningún historial (`Llamada1511Data.historial` ni `HistorialDeNumeroData.avisos`) trae dirección, así que la condición «si el historial la trae» no se da.
- **«Pedir ubicación»:** aparece siempre deshabilitado, con el texto «próximamente», y no «solo una vez creado el incidente». Es aceptable porque la ruta en la consola es el carril C, fuera de alcance.

La parada de diseño con César sigue pendiente antes de integrar, como dice el plan.

VEREDICTO: CAMBIOS
