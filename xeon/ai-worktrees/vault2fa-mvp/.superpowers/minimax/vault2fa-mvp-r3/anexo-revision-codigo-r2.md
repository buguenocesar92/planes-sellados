1. [REPETIDO] `verificacion.txt:410-415`: `universal-pattern-detector` se ejecutó con `--base ba08721`, pero reportó `0 archivos analizados`; por tanto, no demuestra que inspeccionó el diff. Corrección: registrar una ejecución que analice los archivos modificados y muestre `Alcance: diff contra ba08721`, con código 0.

2. `ops/preflight.sh:54-61` y `tests/tls_destino.bats:140-165`: no se reconoce el formato válido `- "PGHOST=destino.example.com"` de Compose. Un servicio protegido podría usarlo y quedar fuera de `SERVICIOS`, permitiendo que un servicio sombra local oculte el destino remoto. Corrección: aceptar entradas `KEY=VALUE` con comillas YAML y añadir un caso Bats equivalente que exija bloqueo.

Los tres hallazgos anteriores restantes sí aparecen corregidos: soporte de listas sin comillas, `trap` de limpieza y ejecución con `--base` en la cadena principal.

VEREDICTO: CAMBIOS
1. [REPETIDO] `verificacion.txt:410-415`: `universal-pattern-detector` se ejecutó con `--base ba08721`, pero reportó `0 archivos analizados`; por tanto, no demuestra que inspeccionó el diff. Corrección: registrar una ejecución que analice los archivos modificados y muestre `Alcance: diff contra ba08721`, con código 0.

2. `ops/preflight.sh:54-61` y `tests/tls_destino.bats:140-165`: no se reconoce el formato válido `- "PGHOST=destino.example.com"` de Compose. Un servicio protegido podría usarlo y quedar fuera de `SERVICIOS`, permitiendo que un servicio sombra local oculte el destino remoto. Corrección: aceptar entradas `KEY=VALUE` con comillas YAML y añadir un caso Bats equivalente que exija bloqueo.

Los tres hallazgos anteriores restantes sí aparecen corregidos: soporte de listas sin comillas, `trap` de limpieza y ejecución con `--base` en la cadena principal.

VEREDICTO: CAMBIOS
