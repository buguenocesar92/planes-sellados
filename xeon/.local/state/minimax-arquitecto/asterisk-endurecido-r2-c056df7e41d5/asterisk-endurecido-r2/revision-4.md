La verificación actual ya incluye las corridas rojas y verdes faltantes. El workflow coincide funcionalmente con el plan, pero quedan:

1. `.gitignore:160-166`: se modificó un archivo fuera del alcance permitido. Corrección: revertir esas líneas del `.gitignore` raíz; si se necesita conservar las exclusiones, trasladarlas a una regla dentro de `infra/asterisk/`.

2. `infra/asterisk/tests/ci-imagen.bats:26-39,56-60`: los tests permiten falsos verdes: no detectan permisos adicionales, ramas `push` adicionales ni `ASTERISK_TAILNET`/`TRANSCRIBIR_LAB` en el paso de humo. Corrección: validar la estructura YAML y exigir exactamente esos permisos, triggers y variables.

VEREDICTO: CAMBIOS
La verificación actual ya incluye las corridas rojas y verdes faltantes. El workflow coincide funcionalmente con el plan, pero quedan:

1. `.gitignore:160-166`: se modificó un archivo fuera del alcance permitido. Corrección: revertir esas líneas del `.gitignore` raíz; si se necesita conservar las exclusiones, trasladarlas a una regla dentro de `infra/asterisk/`.

2. `infra/asterisk/tests/ci-imagen.bats:26-39,56-60`: los tests permiten falsos verdes: no detectan permisos adicionales, ramas `push` adicionales ni `ASTERISK_TAILNET`/`TRANSCRIBIR_LAB` en el paso de humo. Corrección: validar la estructura YAML y exigir exactamente esos permisos, triggers y variables.

VEREDICTO: CAMBIOS
