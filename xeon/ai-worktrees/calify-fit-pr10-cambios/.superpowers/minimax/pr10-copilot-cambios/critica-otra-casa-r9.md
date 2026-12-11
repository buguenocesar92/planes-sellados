cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:55:11-03:00 contexto: git archive HEAD 37d0592 + .superpowers/minimax/pr10-copilot-cambios/plan.md
---
1. [FONDO] La reconciliación previa al login no es alcanzable después de recargar la app: `GET /api/v1/me` no está en `UNSIGNED_ROUTES` (`src/services/api.ts:16-17`) y `ApiClient` obtiene credenciales del gateway antes de enviarlo (`src/services/api.ts:188-192`). El emisor de esas credenciales exige una sesión activa (`tests/support/fakeVaultServer.ts:288-290`), pero el plan revoca esa sesión y rechaza el login de la cuenta borrada (`plan.md:575-577`). Así, tras una recarga, el prechequeo recibe 401 al pedir credenciales, no llega al GET y el login posterior falla; la prueba que espera `GET /api/v1/me 410` (`plan.md:713-715`) no acredita ese flujo real. **Corrección:** definir y verificar en el contrato de `account-deleted-410` una vía de recuperación que el cliente pueda alcanzar tras la revocación y una recarga, incluida la capa del gateway; probarla con un `ApiClient` nuevo, sin credenciales de gateway en memoria.

CRITICA: OBJECIONES
--- rc=0
