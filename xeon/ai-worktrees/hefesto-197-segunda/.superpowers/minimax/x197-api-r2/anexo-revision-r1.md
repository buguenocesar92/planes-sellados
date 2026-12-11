1. `.superpowers/minimax/req-api/plan.md:321-343`: se modificó un plan anterior, aunque el plan prohíbe tocar `.superpowers/minimax/req-*`. Restaurar ese archivo al estado base y dejar el ajuste únicamente en el test o evidencia.

2. `tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php:17-26`: solo inspecciona middleware; no prueba XSRF real. Agregar POST/PUT autenticados sin `X-XSRF-TOKEN` que devuelvan 419 y casos válidos que prosperen.

3. `tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php:69-88`: el test de deriva no verifica `VistaPrevia`, `Comprobante` ni `ComprobanteFirmado`. Probar esos endpoints y comparar sus claves exactas contra el contrato.

4. `tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php:124-150`: los `Http::fake(['*' => ...])` aceptan cualquier host/ruta y no usan `Http::preventStrayRequests()`. Usar endpoints exactos y afirmar URL y una sola petición, especialmente para el caso de redirección.

5. `tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php:113-132`: la prueba PDF usa `trazas: []` y solo verifica algunos campos; puede pasar aunque falten estado, versión, fecha, firma o PR. Renderizar con una traza y afirmar todos los campos requeridos.

VEREDICTO: CAMBIOS
1. `.superpowers/minimax/req-api/plan.md:321-343`: se modificó un plan anterior, aunque el plan prohíbe tocar `.superpowers/minimax/req-*`. Restaurar ese archivo al estado base y dejar el ajuste únicamente en el test o evidencia.

2. `tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php:17-26`: solo inspecciona middleware; no prueba XSRF real. Agregar POST/PUT autenticados sin `X-XSRF-TOKEN` que devuelvan 419 y casos válidos que prosperen.

3. `tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php:69-88`: el test de deriva no verifica `VistaPrevia`, `Comprobante` ni `ComprobanteFirmado`. Probar esos endpoints y comparar sus claves exactas contra el contrato.

4. `tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php:124-150`: los `Http::fake(['*' => ...])` aceptan cualquier host/ruta y no usan `Http::preventStrayRequests()`. Usar endpoints exactos y afirmar URL y una sola petición, especialmente para el caso de redirección.

5. `tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php:113-132`: la prueba PDF usa `trazas: []` y solo verifica algunos campos; puede pasar aunque falten estado, versión, fecha, firma o PR. Renderizar con una traza y afirmar todos los campos requeridos.

VEREDICTO: CAMBIOS
