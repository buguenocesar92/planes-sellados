cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:43:27-03:00 contexto: git archive HEAD 37d0592 + .superpowers/minimax/pr10-copilot-cambios/plan.md
---
1. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:557,559,567`: `idEsperado` está tipado como `number` y «viva» exige un `data.user.id` numérico, pero `Session.user.id` es `string` (`src/types/domain.ts:30`) y el servidor falso devuelve `ACCOUNT_ID = '1'` (`tests/support/fakeVaultServer.ts:86,299`). La llamada tras el login no compila con ese tipo y la prueba integrada de cuenta viva quedaría como `pendiente`. Aceptar y comparar IDs como string o número normalizándolos; alinear el tipo del parámetro y la respuesta falsa.

2. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:544`; `src/services/account.ts:101-130`: la marca confirmada actual comparte `untrustedDeletionStorage`, y `deletionPending()` lo interpreta como borrado pendiente. Si `markDeletionUnconfirmed` reutiliza ese estado para manejar fallos de escritura —como pide “el mismo manejo de errores”—, un fallo al persistir la marca previa al DELETE hará que el arranque limpie datos sin confirmación. Exigir estado de confianza separado para cada marca y probar que falla la escritura de la marca no confirmada sin activar `resumePendingDeletion`.

3. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:548,553`; `src/context/AppContext.tsx:383-386`: tras un 2xx, `confirmarYLimpiar` puede fallar en `markDeletionPending` o `clearDeletionUnconfirmed` antes de llamar a `eraseLocal`. Ese error no es necesariamente `AccountCleanupError`, por lo que `AppContext` no ejecuta `resetAfterDeletion`; la cuenta ya se borró en el servidor, pero los datos siguen accesibles en la app. Definir el fallo de finalización como error de limpieza posterior a confirmación, intentar la limpieza local y asegurar el cierre del estado en memoria aun si falla la persistencia de marcas.

4. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:28,567`: el plan reconoce que la API actual revoca la sesión sin ofrecer `account_deleted`; entonces el login falla y la marca mantiene los datos de salud en el dispositivo sin plazo ni vía de resolución. Informar de ello a César no mitiga la retención de datos personales. Hacer que la disponibilidad del 410 sea una condición de despliegue de este flujo, o definir una salida de retención/disposición compatible con la regla de confirmación antes de publicarlo.

CRITICA: OBJECIONES
--- rc=0
