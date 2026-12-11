Bloqueo dte-d0-r3

El comando exacto de la segunda verificación verde del plan:

`gitleaks dir --no-banner --redact tools/dte-spike .github/workflows/dte-spike-d0.yml`

termina con código 1 porque la versión instalada de gitleaks acepta un solo objetivo para `dir`; al recibir las dos rutas escanea el árbol completo y encuentra bloques del propio plan y de `construccion.log`. Con solo `tools/dte-spike` termina con código 0. No se puede corregir sin cambiar el comando sellado o el plan.

PARA
