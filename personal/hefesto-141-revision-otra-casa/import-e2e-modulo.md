# import-e2e-modulo — revisión Codex (otra casa), 2026-12-04 11:20

codex
Revisé los cinco commits y el estado efectivo de `HEAD` (`884a65ec`; todos son ancestros). El fix MariaDB del plan está presente. También comprobé los cambios posteriores: el fixture veterinario fue movido correctamente y no encontré correcciones posteriores para los defectos siguientes.

1. **Aislamiento multitenant fail-open — media**

`generador/Importador/Emisor/AlcanceDeTenantEmitter.php:66-71`  
También generado en `tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php:49-54`.

Si no hay tenant autenticado y el modelo ya contiene un `tenant_id` explícito, el método retorna sin lanzar excepción:

```php
Auth::forgetUser();

(new Paciente)
    ->forceFill(['tenant_id' => 't-b', ...])
    ->save();
```

En MariaDB, que no tiene RLS equivalente, esto puede insertar una fila en cualquier tenant. El test existente cubre “sin usuario y sin tenant_id”, pero no “sin usuario y con tenant_id explícito” (`EmisoresDeDatosTest.php:132-135`).

Corrección: cuando `$tenant === null`, rechazar siempre la creación, incluso si `$valor` no está vacío. Añadir una prueba específica para ese caso.

2. **Defaults de esquema pueden transportar secretos — media**

`data-py/src/hefesto_data/importer/synthesizer.py:23,405-414`  
El resultado se emite después como default en `generador/Importador/Emisor/MigracionPortableEmitter.php:168-169`.

Un esquema como:

```sql
api_key varchar(64) DEFAULT 'prod-secret'
```

pasa `SAFE_DEFAULT`, entra al IR y termina escrito en la migración generada. El etiquetado actual no identifica nombres como `api_key`, `token`, `password` o `secret`.

Corrección: no conservar defaults de campos con nombres sensibles; permitir únicamente defaults explícitamente seguros, como enums, booleanos y constantes numéricas. Añadir regresiones para secretos en defaults.

3. **PII cifrada queda expuesta por serialización Eloquent — media**

`generador/Importador/Emisor/ModeloEloquentEmitter.php:157-165`  
Manifestación actual: `tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Models/AtencionClinica.php:38-44`.

El emisor oculta los hashes, pero no los campos cifrados. Por tanto, una respuesta habitual como:

```php
return AtencionClinica::findOrFail($id);
```

o `json_encode($modelo)` serializa `diagnostico` ya descifrado. `expose_headless=false` solo protege el módulo headless generado; no protege la serialización genérica del modelo.

El test `EmisoresDeDatosTest.php:98-115` prueba cifrado en almacenamiento y descifrado al leer, pero no prueba que la serialización no exponga PII.

Corrección: incluir campos PII cifrados en `$hidden` por defecto y hacer visibles explícitamente solo en exportaciones o vistas autorizadas. Añadir una prueba de `toArray()`/JSON.

4. **Carrera de symlink permite lectura fuera del origen — baja**

`data-py/src/hefesto_data/importer/scanner.py:77-88,114-119`.

El scanner valida `resolve()` y después abre `entry.path`. Un proceso que controle un origen local puede sustituir el symlink entre ambas operaciones y hacer que se abra otro archivo, incluido uno fuera del origen o un secreto.

Corrección: abrir con `O_NOFOLLOW`/descriptor seguro y validar el descriptor, o rechazar symlinks completamente para orígenes locales.

No encontré SSRF en la URL GitHub permitida, inyección de comandos en el puente CLI, ni deserialización insegura evidente. Los defectos medios permanecen vigentes en `HEAD`.

REVISION: CAMBIOS
