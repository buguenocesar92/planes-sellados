Encontré un problema:

1. **`bin/instalar.sh:13` y `bin/tests/test-carga-segura-uso.sh:5`**: el `glob` ejecuta también `test-carga-segura-uso.sh` antes de la invocación explícita de la línea 14, usando un `CARGA_BIN` heredado. Eso permite ejecutar una ruta arbitraria y duplica el test. Cambiar el bucle para incluir solo los tests de `copilot-worker` y conservar la ejecución explícita con `CARGA_BIN="$ORIGEN/carga-segura"`.

VEREDICTO: CAMBIOS
Encontré un problema:

1. **`bin/instalar.sh:13` y `bin/tests/test-carga-segura-uso.sh:5`**: el `glob` ejecuta también `test-carga-segura-uso.sh` antes de la invocación explícita de la línea 14, usando un `CARGA_BIN` heredado. Eso permite ejecutar una ruta arbitraria y duplica el test. Cambiar el bucle para incluir solo los tests de `copilot-worker` y conservar la ejecución explícita con `CARGA_BIN="$ORIGEN/carga-segura"`.

VEREDICTO: CAMBIOS
