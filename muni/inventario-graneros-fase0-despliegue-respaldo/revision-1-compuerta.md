# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea 5): ~/bin/carga-segura inv-fase0-t5 -- tools/dev/test-aislado.sh fase0 tests/Feature/Inventario/EstructuraMunicipalTest.php tests/Feature/Inventario/SiembraSinEstructuraEnProduccionTest.php tests/Feature/ConsoleCommandsTest.php tests/Feature/SeederSinCuentasDemoTest.php tests/Feature/Inventario/RolesDelInventarioTest.php tests/Feature/NingunPermisoHuerfanoTest.php
2. Verificación interrumpida (tarea 6): ~/bin/carga-segura inv-fase0-t6 -- tools/dev/test-aislado.sh fase0 tests/Feature/SegundoFactorParaTodosLosRolesTest.php tests/Feature/MfaDoceSeisConfiguracionTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/MfaEndurecidoTest.php
3. Verificación interrumpida (tarea 7): ~/bin/carga-segura inv-fase0-t7 -- tools/dev/test-aislado.sh fase0 tests/Feature/ArranqueDeProduccionTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/CabecerasSeguridadPanelTest.php tests/Feature/ProxiesDeConfianzaTest.php
4. Verificación interrumpida (tarea 8): ~/bin/carga-segura inv-fase0-t8 -- tools/dev/test-aislado.sh fase0 tests/Feature/Inventario/Telemetria
5. Verificación interrumpida (tarea final): ~/bin/carga-segura inv-fase0-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G
6. Verificación interrumpida (tarea final): ~/bin/carga-segura inv-fase0-suite -- tools/dev/test-aislado.sh fase0
7. Tarea 6 sin verificación en verde.
8. Tarea 7 sin verificación en verde.
VEREDICTO: CAMBIOS
