1. `presets/modulos/requerimientos/src/GitHub/ClienteGitHub.php:101-103`: `prsDeRama()` trata respuestas HTTP 500 con JSON como una lista vacía y devuelve `[]`; el sincronizador informa éxito como `sin_pr` en vez de fallar. Verificar el estado y lanzar `GitHubNoDisponible` antes de decodificar. Agregar test con respuesta 500.

2. `presets/modulos/requerimientos/src/GitHub/GitHubBridgeService.php:121-153`: la comprobación de `RamaOcupada` y `firstOrCreate()` no son atómicas. Dos jobs concurrentes de tenants distintos pueden reservar la misma rama y sobrescribir contenido. Usar un lock distribuido por repositorio+rama alrededor de la comprobación, creación y escritura; agregar prueba concurrente.

3. `presets/modulos/requerimientos/src/GitHub/SincronizadorDeTrazas.php:144-164`: `audit_lote_id` se lee antes de la transacción. Dos ejecuciones concurrentes pueden ver `null` y reemplazarse mutuamente sin motivo. Leer la traza con `lockForUpdate()` dentro de la transacción y decidir allí si fija, repite o rechaza; agregar prueba de concurrencia.

VEREDICTO: CAMBIOS
1. `presets/modulos/requerimientos/src/GitHub/ClienteGitHub.php:101-103`: `prsDeRama()` trata respuestas HTTP 500 con JSON como una lista vacía y devuelve `[]`; el sincronizador informa éxito como `sin_pr` en vez de fallar. Verificar el estado y lanzar `GitHubNoDisponible` antes de decodificar. Agregar test con respuesta 500.

2. `presets/modulos/requerimientos/src/GitHub/GitHubBridgeService.php:121-153`: la comprobación de `RamaOcupada` y `firstOrCreate()` no son atómicas. Dos jobs concurrentes de tenants distintos pueden reservar la misma rama y sobrescribir contenido. Usar un lock distribuido por repositorio+rama alrededor de la comprobación, creación y escritura; agregar prueba concurrente.

3. `presets/modulos/requerimientos/src/GitHub/SincronizadorDeTrazas.php:144-164`: `audit_lote_id` se lee antes de la transacción. Dos ejecuciones concurrentes pueden ver `null` y reemplazarse mutuamente sin motivo. Leer la traza con `lockForUpdate()` dentro de la transacción y decidir allí si fija, repite o rechaza; agregar prueba de concurrencia.

VEREDICTO: CAMBIOS
