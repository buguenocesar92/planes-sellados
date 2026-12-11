# import-emisores-datos — revisión Codex (otra casa), 2026-12-04 07:49

codex
Revisión sobre HEAD `1a691c2c`: el carril implementa los contratos, emisores, orden topológico, cifrado/hash, tenant y Composite previstos. Sin embargo, quedan estos defectos vigentes:

1. **Exposición de datos personales — media**  
   `generador/Importador/Emisor/ModeloEloquentEmitter.php:157-160`  
   Solo oculta columnas `_hash`; los campos cifrados se descifran al serializar el modelo. `Paciente::toArray()` puede incluir `tutor_rut` y `tutor_telefono`, y `AtencionClinica` puede incluir `diagnostico` de salud.  
   Escenario: un endpoint devuelve directamente `Paciente` mediante `response()->json($paciente)`.  
   Corrección: ocultar por defecto todos los campos clasificados como PII/financial/health, y exponerlos solo mediante recursos explícitos/autorizar. El defecto sigue en HEAD; no lo corrigieron commits posteriores.

2. **Asociación entre tenants mediante FK — media**  
   `generador/Importador/Emisor/MigracionPortableEmitter.php:96-112`  
   `generador/Importador/Emisor/ModeloEloquentEmitter.php:157`  
   Las FKs entre entidades aisladas son simples (`paciente_id → id`), sin comprobar que ambas filas compartan `tenant_id`.  
   Escenario: un usuario del tenant B crea `AtencionClinica` con el UUID conocido de un `Paciente` del tenant A; el hook asigna `tenant_id=B` y la base acepta la FK.  
   Corrección: validar el tenant del destino al crear/actualizar y reforzarlo con FK compuesta `(tenant_id, paciente_id)` → `(tenant_id, id)`. El test `EmisoresDeDatosTest.php:118-136` no cubre este caso. Sigue vigente en HEAD.

3. **IR válido que genera PHP inválido — media**  
   `generador/Importador/Emisor/Datos/Guardia.php:25-27`  
   `generador/Importador/Emisor/ModeloEloquentEmitter.php:196`  
   Un nombre de entidad como `Class` pasa la regex del IR, pero produce `class Class extends Model`, que no compila.  
   Corrección: rechazar palabras reservadas de PHP en nombres de entidad o aplicar un mapeo seguro; añadir prueba adversarial con `php -l`. Sigue vigente en HEAD.

4. **Cobertura insuficiente — baja**  
   `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:78-90`  
   El test llamado “migraciones ... corren y se revierten” solo verifica existencia de tablas; no comprueba columnas, FKs, índices ni aislamiento RLS. No detectaría el defecto de asociación entre tenants.

No observé SSRF, path traversal, secretos expuestos ni inyección en el camino normal validado; las rutas e identificadores están restringidos y los defaults usan `var_export()`.

REVISION: CAMBIOS
