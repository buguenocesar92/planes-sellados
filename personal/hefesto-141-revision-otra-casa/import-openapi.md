# import-openapi — revisión Codex (otra casa), 2026-12-04 11:50

codex
Revisé los cinco commits con `git show` y confirmé los archivos vigentes en `HEAD`. Los commits posteriores no corrigen estos defectos.

1. [openapi.py:229](/home/cesar/ai-worktrees/hefesto-import-r2/data-py/src/hefesto_data/importer/parsers/openapi.py:229) — se ignora `nullable`/`x-nullable` colocado junto a un `$ref`.

   Escenario: una propiedad requerida usa `{$ref: "...", nullable: true}`. El parser sigue el destino sin conservar esa bandera y genera la columna/FK como no nullable. La API puede aceptar `null`, pero la migración resultante lo rechaza.

   Severidad: media.  
   Corrección: acumular `nullable` y `x-nullable` antes de resolver el `$ref`. Vigente en `HEAD`.

2. [scanner.py:101](/home/cesar/ai-worktrees/hefesto-import-r2/data-py/src/hefesto_data/importer/scanner.py:101) — la integración no respeta la coincidencia insensible a mayúsculas definida por el plan.

   Escenario: `OpenAPI.YAML` pasa `OPENAPI.accepts_path()`, pero el scanner compara `.YAML` contra extensiones minúsculas y nunca lo abre; el origen termina como `sin_esquemas`.

   Severidad: media.  
   Corrección: normalizar el sufijo antes de compararlo con `extensions` (o hacer esa comparación case-insensitive). Vigente en `HEAD`.

3. [synthesizer.py:391](/home/cesar/ai-worktrees/hefesto-import-r2/data-py/src/hefesto_data/importer/synthesizer.py:391) — defaults que contienen datos personales pueden quedar en claro en `modulo.ir.json`.

   Escenario: `rut.default = "11111111-1"` o `nombre.default = "Juan Perez"`. OpenAPI conserva el valor, el sintetizador lo copia al IR y el etiquetador solo cambia `security.storage` a `encrypted_seguro`; no elimina el default. El artefacto generado conserva el dato personal en texto claro.

   Severidad: media.  
   Corrección: omitir o redactar defaults de campos clasificados como PII antes de serializar el IR, y añadir una prueba específica. El e2e actual solo verifica `encrypted_seguro` en [ImportadorUniversalTest.php:96](/home/cesar/ai-worktrees/hefesto-import-r2/tests/Generador/ImportadorUniversalTest.php:96). Vigente en `HEAD`.

4. [test_importer_scanner_openapi.py:147](/home/cesar/ai-worktrees/hefesto-import-r2/data-py/tests/importer/test_importer_scanner_openapi.py:147) — la prueba “ajenos ni se abren ni cuentan” no prueba realmente el límite de archivos.

   Todos los archivos ajenos aparecen después de `api/openapi.json` en el orden del scanner y `max_files=1` detiene el recorrido tras abrir el OpenAPI válido. Un scanner que contara archivos ajenos antes también pasaría esta prueba.

   Severidad: baja.  
   Corrección: colocar el OpenAPI después de varios archivos ajenos y comprobar que sigue siendo leído con `max_files=1`.

No encontré SSRF, path traversal, ejecución/deserialización insegura ni lectura de `.env`/credenciales en el parser. Hay hallazgos medios vigentes.

REVISION: CAMBIOS
