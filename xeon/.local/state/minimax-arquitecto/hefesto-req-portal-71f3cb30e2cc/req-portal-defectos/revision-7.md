**Revisión ronda 7 (req-portal-defectos)**

Revisé el código en su estado actual contra el plan y sigue cumpliéndolo. No encontré IDOR, SSRF, inyección ni secretos:
- **Lista blanca por tenant:** `ReposPermitidos.php:22-94` la arma por tenant, descarta `nuevo_modulo` y no tiene valores por defecto que dejen pasar algo.
- **Puente:** `GitHubBridgeService.php:34` toma el tenant del requerimiento (`$r->tenant_id`), no de la sesión.
- **`/sistemas`:** `SistemasController.php:18-34` exige permiso de crear y responde `[]` cuando no hay tenant.
- **Crear requerimiento:** `RequerimientosController.php:43-49` valida `sistema_destino` con `Rule::in` contra los sistemas del tenant más `nuevo_modulo`.
- **Comando:** `CifrarRespuestas.php` es idempotente, `--revertir` es todo o nada y la salida nunca muestra `respuesta`, ni siquiera cuando falla una escritura.

Lo que sigue abierto es la evidencia de las verificaciones.

**CAMBIOS:**

1. **[REPETIDO] `.superpowers/minimax/req-portal-defectos/verificacion.txt:3399-3434` y 3436-3884: sigue sin haber un verde registrado del estado final del contrato OpenAPI.**
   - Después de la ronda 6, el archivo termina en la línea 3884 sin ninguna corrida nueva de los dos comandos de Pest pedidos.
   - Después del cambio del contrato, la Tarea 4 solo tiene `npm run api:check` (líneas 3563-3605) y la Tarea 6 no tiene nada.
   - El «## item 1 verde» (3399-3434) sigue siendo texto pegado fuera de las marcas de `verificar.sh`, sin código de salida.
   - **Corrección exacta:** correr en serie, con salida 0, estos dos comandos sin tocar su texto:
     - `bash $S/verificar.sh req-portal-defectos 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'`
     - `bash $S/verificar.sh req-portal-defectos 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'`

2. **`tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php` (commit `6ae2dafe`, junto con los merges de develop `264e7583` y `fb7f545b`): el último verde de la Tarea 3 es anterior a esos cambios.**
   - Ese archivo está en el comando verde de la Tarea 3, y el verde registrado (líneas 195-232 del resumen) es anterior.
   - **Corrección exacta:** volver a correr en serie, con salida 0, el comando verde de la Tarea 3 del plan tal cual: `bash $S/verificar.sh req-portal-defectos 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'`

VEREDICTO: CAMBIOS
