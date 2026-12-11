cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:38:57-03:00 contexto: git archive HEAD 37d0592 + .superpowers/minimax/pr10-copilot-cambios/plan.md
---
1. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:20,301-310`: un `401 unauthenticated` se trata como confirmación de borrado, pero la prueba usa `server.failAccountDelete(401, ...)`, que responde antes de marcar `accountDeleted` (`tests/support/fakeVaultServer.ts:331-346`). Así, el plan exige borrar los datos locales aunque la cuenta siga activa; además, una sesión vencida también puede producir ese 401. Exige una señal inequívoca de borrado —por ejemplo, respuesta idempotente de éxito o un código explícito de “ya eliminada”— y conserva los datos locales ante un 401 genérico. Ajusta el falso y la prueba para representar un borrado remoto real seguido de un reintento.

2. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:557-580`: la prueba de privacidad llama directamente a `client.send`, sin pasar por `deleteAccount` ni la ruta de la app. Pasaría aunque la fachada registrara o almacenara `options.password`; por tanto, no demuestra la afirmación que titula. Ejercita `deleteAccount` con el cliente real y una contraseña rechazada, y conserva las comprobaciones de red, consola y almacenamiento.

3. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:708-731,490-530`: las pruebas de la lógica de cambio de día son del helper, y las aserciones sobre `AppContext` buscan texto fuente; la prueba con `AppProvider` solo registra pasos y caminata en el día actual. Podría quedar roto el efecto real que avanza el panel y aun así pasar la aceptación. Añade una prueba de integración que monte `AppProvider` con el panel en una fecha anterior, provoque el avance del día y compruebe los totales y la persistencia del registro de hoy.

CRITICA: OBJECIONES
--- rc=0
