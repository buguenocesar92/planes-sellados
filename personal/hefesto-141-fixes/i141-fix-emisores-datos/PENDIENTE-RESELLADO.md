# Para el re-sellado de i141-fix-emisores-datos (acuerdo con dev-da, 6-dic)
- Entra primero la rN de dev-da de `scaffold-rls-falla-cerrado-fk-tenant`. Pone la columna de tenant en el pivote con el
  nombre de la clave del módulo (`$esquema->claveTenant`, hoy `tenant_id`), NOT NULL y del tipo de la clave de los
  padres; además FK compuestas y RLS ENABLE+FORCE con WITH CHECK.
- PivoteDeTenant::creating tiene que RELLENAR esa columna con el tenant actual (o el de `comoTenant`) antes de validar
  los extremos. Sin tenant, lanza la excepción.
- El nombre de la columna lo emite el emisor como constante, no va fijo en el código.
- Test nuevo: un attach o sync en un pivote con NOT NULL y WITH CHECK inserta la fila con el tenant correcto.
- Además: re-sellar sobre develop con credenciales ya fusionado (mismo bloque `$hidden`).
