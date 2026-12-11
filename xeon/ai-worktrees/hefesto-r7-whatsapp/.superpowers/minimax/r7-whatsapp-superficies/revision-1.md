Revisé el diff completo contra el plan y `verificacion.txt` (leí todo salvo las líneas 736-799, que caen dentro de la tanda final de Pest). Todo cumple salvo un defecto de corrección en `RevokeConsent`.

## Cambios pedidos

1. **`app/WhatsApp/Actions/RevokeConsent.php:36`** — revocar una fila ya revocada no es inocuo.
   - **Qué está mal:** la acción llama siempre a `revokeByHash($consent->phone_hash, …)`, que cierra todo lo vigente de ese número, no la fila pedida. Si la persona se dio de baja (fila #1) y volvió a aceptar (fila #2, vigente), `handle($actor, 1)` revoca la #2 con origen `operator`. Además devuelve la vista de la #1 intacta, así que quien llama cree que no pasó nada. El plan pide: «Revocar una ya revocada devuelve su vista sin cambiarla».
   - **Corrección exacta:** después del `Gate::forUser($actor)->authorize('revoke', $consent);` y antes de tocar el registro, agregar:
     ```php
     if (! $consent->isActive()) {
         return ConsentView::fromModel($consent);
     }
     ```
     La autorización se queda antes de este atajo.
   - **Test:** ningún test de aceptación cubre este caso. Sin editar los existentes, crear `tests/Feature/WhatsApp/RevokeConsentYaRevocadaTest.php` con este recorrido:
     1. opt-in público de `+56912345678`;
     2. `RevokeConsent` sobre esa fila;
     3. nuevo opt-in público del mismo número (fila nueva, vigente);
     4. `RevokeConsent` otra vez con el id de la primera fila.

     Debe afirmar que la vista devuelta es la de la primera fila con el mismo `revokedAt`, que la segunda fila sigue con `isActive() === true`, y que hay exactamente un consentimiento vigente para ese número.
   - **Verificación:** registrar el rojo sin el arreglo y el verde con él usando `verificar.sh r7-whatsapp-superficies 3`, y volver a correr la tanda final (Pest, PHPStan, Pint).

## Lo demás cumple

- **Tarea 1:** `opt_in_text` sin `env()`, `OptInText`, `masked()` y las dos vistas con las claves en el orden pedido; no exponen `parameters`, seudónimos, IP ni `provider_message_id`.
- **Tarea 2:** policies con los seis permisos literales; el seeder los crea y los pone en el `syncPermissions` de `administrator`, y `user` no recibe ninguno.
- **Tarea 3:** firmas exactas, autorización antes de validar, orígenes acotados, `perPage` en 1..100, y los mensajes de excepción no repiten el número. La lista de estados de `ListMessages` coincide con las nueve constantes `STATUS_*`.
- **Tarea 4:** `WebhookPayloadReader` es copia literal de la lógica del controlador; el controlador ya no menciona `stop_keywords` ni `PhoneNumber`.
- **Alcance:** no se tocó ningún test, no hay rutas, controladores nuevos, dependencias ni secretos. La línea de `CHANGELOG.md` está.
- **Verificación:** coincide con lo esperado por el plan.
  - Rojo inicial: 28 fallidos.
  - Tareas 1 a 4: en verde.
  - Tanda final de Pest: 161 passed.
  - PHPStan: `[OK] No errors`.
  - Pint: passed.
  - `red-team-fuzzer`: 0 hallazgos.
  - `universal-pattern-detector`: salida 0 con 6 hallazgos BAJO, que el plan ya descartó (sin patrón).

## Observaciones que no bloquean

- **`RevokeConsent.php:32-34`:** el `findOrFail` va antes de la autorización, como manda el plan. Un actor sin permiso distingue «no existe» de «existe» por el tipo de excepción. Los controladores de U7 deberían responder lo mismo en ambos casos.
- **`MessageView.php:45`:** `createdAt` cae a `''` si `created_at` fuera nulo. No ocurre con filas reales.

VEREDICTO: CAMBIOS
