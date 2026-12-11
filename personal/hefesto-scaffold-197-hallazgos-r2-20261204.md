# #197: resultados de la revisión cruzada r2 (4-dic, dev-9c)

| carril | rango | revisor | veredicto |
|---|---|---|---|
| x197-portal-subrayado | d19684a4 | Codex | APROBADO |
| x197-filament-r2 | 640f42c4..8d2f947c | Codex | APROBADO |
| x197-integracion-r2 | fd6a820e..33c55df4 | Codex | CAMBIOS (3) |
| x197-api-r2 | f2861d20..01e6e8aa | Codex | CAMBIOS (5) |
| x197-api-cierre-r2 | e9f372c3..8b71c6ac | Opus (Copilot sin cuota) | CAMBIOS (2, en tests) |
| x197-github-r2 | fc4266e2..2f8aa5c3 | Opus (Copilot sin cuota) | CAMBIOS (2) |
| x197-integracion-anon-r2, chunk-r2, mover-humo-r2 | | — | sin revisar: Tarea 1 en rojo; los Humo se saltan por diseño en CI (requieren docker hefesto-anonimizador:local); se rehacen con r3 |
| x197-req-portal | dc676b92..ef0db99a | Codex | CAMBIOS → carril de arreglo req-portal-segunda-casa (Codex construye) |

## x197-integracion-r2

1. `presets/modulos/requerimientos/src/GitHub/ClienteGitHub.php:101-103`: `prsDeRama()` trata respuestas HTTP 500 con JSON como una lista vacía y devuelve `[]`; el sincronizador informa éxito como `sin_pr` en vez de fallar. Verificar el estado y lanzar `GitHubNoDisponible` antes de decodificar. Agregar test con respuesta 500.

2. `presets/modulos/requerimientos/src/GitHub/GitHubBridgeService.php:121-153`: la comprobación de `RamaOcupada` y `firstOrCreate()` no son atómicas. Dos jobs concurrentes de tenants distintos pueden reservar la misma rama y sobrescribir contenido. Usar un lock distribuido por repositorio+rama alrededor de la comprobación, creación y escritura; agregar prueba concurrente.

3. `presets/modulos/requerimientos/src/GitHub/SincronizadorDeTrazas.php:144-164`: `audit_lote_id` se lee antes de la transacción. Dos ejecuciones concurrentes pueden ver `null` y reemplazarse mutuamente sin motivo. Leer la traza con `lockForUpdate()` dentro de la transacción y decidir allí si fija, repite o rechaza; agregar prueba de concurrencia.


## x197-api-r2

1. `.superpowers/minimax/req-api/plan.md:321-343`: se modificó un plan anterior, aunque el plan prohíbe tocar `.superpowers/minimax/req-*`. Restaurar ese archivo al estado base y dejar el ajuste únicamente en el test o evidencia.

2. `tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php:17-26`: solo inspecciona middleware; no prueba XSRF real. Agregar POST/PUT autenticados sin `X-XSRF-TOKEN` que devuelvan 419 y casos válidos que prosperen.

3. `tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php:69-88`: el test de deriva no verifica `VistaPrevia`, `Comprobante` ni `ComprobanteFirmado`. Probar esos endpoints y comparar sus claves exactas contra el contrato.

4. `tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php:124-150`: los `Http::fake(['*' => ...])` aceptan cualquier host/ruta y no usan `Http::preventStrayRequests()`. Usar endpoints exactos y afirmar URL y una sola petición, especialmente para el caso de redirección.

5. `tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php:113-132`: la prueba PDF usa `trazas: []` y solo verifica algunos campos; puede pasar aunque falten estado, versión, fecha, firma o PR. Renderizar con una traza y afirmar todos los campos requeridos.


## x197-api-cierre-r2

**Lo que hay que cambiar, en los tests.** El plan prohíbe tocar código en este carril, así que ambos ítems van a un carril nuevo:

1. `tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php:569-572` — el test no prueba el `lockForUpdate()` de `RequerimientoTransiciones.php:105`, aunque el commit dice que sí. Si se quita `->lockForUpdate()`, el test sigue en verde. Con la fila bloqueada por la otra conexión, la transición choca igual con el error 1205 por dos caminos: el insert de `sellar()` en `req_versiones` (su clave foránea pide un bloqueo sobre la fila padre) y el `UPDATE` de `$fresco->save()`.
   **Corrección:** después de `->and($error->errorInfo[1] ?? null)->toBe(1205)`, agregar
   `->and(strtolower($error->getSql()))->toContain('for update')->toContain('req_requerimientos')`.
   Así el timeout tiene que ocurrir en la lectura bloqueante. Hay que confirmar que el test falla al quitar `->lockForUpdate()` y vuelve a pasar al reponerlo.

2. `tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php:548-550` y `limpiarBloqueo` (`:509-522`) — el test cierra la transacción de `Arranque::preparar()` con commits, pero la limpieza no borra todo lo que quedó guardado:
   - el rol `solicitante` creado con `Role::findOrCreate` (`:538`) queda en la base de pruebas y puede afectar a otros tests;
   - si algo falla entre `:539` y `:555`, antes de entrar al `try`, la limpieza no corre.

   **Corrección:**
   - mover la creación del usuario y del requerimiento dentro del `try`, con `$u` y `$r` iniciados en `null` antes;
   - en `limpiarBloqueo`, borrar también el rol si este test lo creó: guardar `$rolNuevo = ! Role::where('name', 'solicitante')->exists()` antes de crearlo y, si es `true`, borrarlo con `Role::findByName('solicitante', 'web')->delete()`, que también quita sus asignaciones;
   - vaciar la caché de permisos con `app(\Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions()`.


## x197-github-r2

1. **Un PR mergeado contra cualquier rama despliega el requerimiento.**
   - **Dónde:** `presets/modulos/requerimientos/src/GitHub/ClienteGitHub.php:93-122`, `presets/modulos/requerimientos/src/GitHub/SincronizadorDeTrazas.php:59-92`.
   - **Qué pasa:** `prsDeRama` no devuelve la rama destino del PR (`base.ref`) y el sincronizador da por desplegado cualquier PR mergeado de la rama `feat/req-…`. Alguien con permiso de escritura en el repo puede abrir un PR de esa rama hacia una rama descartable y mergearlo. El requerimiento pasa a `desplegado_auditado` sin que el código llegue a `develop` ni a `main`. La API de GitHub `GET /pulls?head=owner:rama&state=all` no filtra por destino.
   - **Corrección esperada:** que `prsDeRama` incluya `'base' => self::texto($pr['base']['ref'] ?? null)` en cada elemento (y en su `@return`). Que el sincronizador solo trate un PR como mergeado, y solo aplique `desplegar`, si su `base` es la rama base configurada (`requerimientos.github.rama_base`, saneada como en `GitHubBridgeService::ramaBase()`). Si no lo es, se registra el PR como `abierto`/`mergeado` sin desplegar.
   - **Test que falta en `SincronizarTrazasTest`:** un PR mergeado con `base.ref = 'otra-rama'` debe dejar el requerimiento en `EnConstruccion` y no llamar a `desplegar`.

2. **El job del webhook no tolera la carrera que ya se corrigió en el comando.**
   - **Dónde:** `presets/modulos/requerimientos/src/GitHub/SincronizarTraza.php:30-38`.
   - **Qué pasa:** el commit 2f8aa5c3 hizo que el comando programado tolere la `TransicionRechazada` cuando el job ya desplegó el requerimiento. El caso simétrico queda sin cubrir: si el comando despliega mientras corre el job, `sincronizar()` lanza `TransicionRechazada`, el job falla y gasta reintentos con backoff, y deja ruido en `failed_jobs`.
   - **Corrección esperada:** capturar `TransicionRechazada` en `handle()` y terminar sin error, porque el requerimiento ya fue desplegado por la otra vía.
   - **Test que falta:** un requerimiento en un estado donde `desplegar` se rechaza, con un PR mergeado, debe ejecutar el job sin excepción.


