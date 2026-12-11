Encontré cuatro cambios necesarios:

1. `roles/islas/tasks/tablero.yml:81-109`: al desactivar solo detiene y borra las unidades; deja script, configuración, Caddy, estado y archivos publicados. Debe eliminar todos los artefactos propios del tablero, y añadir tests de desinstalación.

2. `roles/islas/tasks/tablero-validar.yml:44-63`: acepta tipos inválidos por coerción (`cliente` no string, extras sin `concepto`/`mensual`, `compose` string). Debe validar tipos, controles, rangos y que `compose` sea lista; agregar casos negativos.

3. `roles/islas/tasks/tablero-validar.yml:50-51` y `roles/islas/templates/tablero.json.j2:10`: acepta `plan: null`, pero renderiza `plan: null`; `islas-tablero` rechaza luego la configuración. Debe rechazar null explícito o normalizarlo consistentemente al fallback, con test.

4. `roles/islas/files/islas-tablero:5,372-437,440-555,580`: el contrato promete etapas `json|html|estado|publicar`, pero el código solo emite `estado` o `publicar`. Debe distinguir construcción JSON, estado, HTML y publicación, y probar cada fallo.

VEREDICTO: CAMBIOS
Encontré cuatro cambios necesarios:

1. `roles/islas/tasks/tablero.yml:81-109`: al desactivar solo detiene y borra las unidades; deja script, configuración, Caddy, estado y archivos publicados. Debe eliminar todos los artefactos propios del tablero, y añadir tests de desinstalación.

2. `roles/islas/tasks/tablero-validar.yml:44-63`: acepta tipos inválidos por coerción (`cliente` no string, extras sin `concepto`/`mensual`, `compose` string). Debe validar tipos, controles, rangos y que `compose` sea lista; agregar casos negativos.

3. `roles/islas/tasks/tablero-validar.yml:50-51` y `roles/islas/templates/tablero.json.j2:10`: acepta `plan: null`, pero renderiza `plan: null`; `islas-tablero` rechaza luego la configuración. Debe rechazar null explícito o normalizarlo consistentemente al fallback, con test.

4. `roles/islas/files/islas-tablero:5,372-437,440-555,580`: el contrato promete etapas `json|html|estado|publicar`, pero el código solo emite `estado` o `publicar`. Debe distinguir construcción JSON, estado, HTML y publicación, y probar cada fallo.

VEREDICTO: CAMBIOS
