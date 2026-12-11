**Revisión ronda 1: seg-registrar-incidente-r3**

La verificación está completa y coincide con el diff: rojo con los tres fallos esperados (k2, k3, a1), verde 29/29, Vitest 14/14, Pest `tests/Feature/Consola` 623 en verde, PHPStan sin errores, `tsc` exit 0, `red-team-fuzzer` 0 ALTO/0 MEDIO y `universal-pattern-detector` 0 ALTO/0 MEDIO. No hay cambios fuera de alcance ni secretos en el diff. La autorización en `authorize()` con una sola fuente, la huella sin datos personales en claro, k4 y a2 están correctos.

Hay dos problemas que los tests no detectan:

1. **`app/Http/Controllers/Consola/RegistrarIncidenteController.php:46` — el operador nunca ve el mensaje del 409.**
   - **Qué está mal:** el controlador responde `['message' => …]`, pero `resources/js/consola/sala/api.ts:37-58` (`mensajeDe`) sólo lee `datos.mensaje`. Con un 409 cae al `default` y muestra «No se pudo completar la acción. Vuelve a intentarlo.». El criterio «ante un 409, mostrar el mensaje» no se cumple en la aplicación real.
   - **Por qué pasa el test:** `ModalDeRegistro.test.tsx:185` fabrica el `ErrorDeSala` con el texto ya puesto, sin pasar por `pedir`.
   - **Corrección:**
     - Responder `['mensaje' => $conflicto->getMessage()]`.
     - Cambiar a `assertJsonPath('mensaje', …)` en `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php:321` y `:333`.

2. **`RegistrarIncidenteController.php:45-46` con `resources/js/consola/components/sala/ModalDeRegistro.tsx:578-581` — el candado vencido sigue pudiendo duplicar (diagnóstico 2 del plan).**
   - **Qué está mal:** `RegistroEnCurso` responde 409, igual que `ClaveDeEnvioReutilizada`, y el modal rota la clave ante cualquier 409.
   - **Secuencia que duplica:**
     1. El envío A con clave K sigue creando y su respuesta se pierde.
     2. El reintento B con K espera 10 s y recibe 409 «sigue en curso; reintenta».
     3. El modal cambia a K2.
     4. El operador reintenta, y C con K2 crea un segundo incidente mientras A también termina.
   - **Corrección en el servidor:** capturar `RegistroEnCurso` por separado y responder **503** (el plan lo permite) con `['mensaje' => …]`. Sólo `ClaveDeEnvioReutilizada` queda en 409.
   - **Corrección en el test Pest:** k3 (`RegistrarIncidenteEnSalaTest.php:332`) pasa a `assertStatus(503)`.
   - **Corrección en el modal:** la rotación sigue sólo en 409 (el código no cambia).
   - **Test Vitest nuevo en `ModalDeRegistro.test.tsx`:** ante `ErrorDeSala(503, 'Otro registro con esta clave sigue en curso; reintenta.')` se muestra la alerta y el segundo envío lleva la **misma** `clave_de_envio`.
   - **Registro:** volver a registrar el Pest y el Vitest de la Tarea 1 y la verificación final con `verificar.sh`.

VEREDICTO: CAMBIOS
