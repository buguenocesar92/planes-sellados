1. [REPETIDO] `verificacion.txt:9288-9467`: no se registró la verificación final exigida por el plan (`gh pr checks`); solo hay checks locales/parciales. Corrección: ejecutar y registrar `gh pr checks <N> --watch --fail-fast`, confirmando todos los checks requeridos y `headRefOid` igual al HEAD revisado.

2. `.github/workflows/desplegar.yml:643-647`: si no hay base ni respaldos heredados, el paso sale antes de comprobar que `age` esté instalado, contradiciendo el contrato del plan y el prerrequisito documentado. Corrección: comprobar `command -v age` antes de esa salida temprana y agregar el caso de prueba correspondiente.

3. `README-despliegue.md:380-383`: afirma que un destinatario inválido detiene el despliegue “antes de tocar nada”, pero el workflow elimina respaldos `.sql` heredados antes de fallar. Corrección: documentar que se detiene antes de `git fetch` y del despliegue, pero elimina los respaldos heredados en claro.

VEREDICTO: CAMBIOS
1. [REPETIDO] `verificacion.txt:9288-9467`: no se registró la verificación final exigida por el plan (`gh pr checks`); solo hay checks locales/parciales. Corrección: ejecutar y registrar `gh pr checks <N> --watch --fail-fast`, confirmando todos los checks requeridos y `headRefOid` igual al HEAD revisado.

2. `.github/workflows/desplegar.yml:643-647`: si no hay base ni respaldos heredados, el paso sale antes de comprobar que `age` esté instalado, contradiciendo el contrato del plan y el prerrequisito documentado. Corrección: comprobar `command -v age` antes de esa salida temprana y agregar el caso de prueba correspondiente.

3. `README-despliegue.md:380-383`: afirma que un destinatario inválido detiene el despliegue “antes de tocar nada”, pero el workflow elimina respaldos `.sql` heredados antes de fallar. Corrección: documentar que se detiene antes de `git fetch` y del despliegue, pero elimina los respaldos heredados en claro.

VEREDICTO: CAMBIOS
