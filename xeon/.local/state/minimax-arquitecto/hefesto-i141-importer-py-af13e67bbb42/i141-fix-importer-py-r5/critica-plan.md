Revisé el plan contra el código de `a1d8e040`: `security_tagger.py`, `synthesizer.py`, `parsers/openapi.py`, `summary.py`, `ir_validation.py`, el esquema del IR, `importer_resumenes.py`, `pyproject.toml`, las fixtures PHP, `verificar.sh` y `comprobar-entrega.sh`. Las cinco objeciones de la crítica r5 anterior están incorporadas.

**Lo que está bien**
- Los bloques «antes» aparecen literales.
- Los conteos de rojos cuadran: 19 + 3 en la Tarea 3 y 5 en la Tarea 5.
- `test_una_primaria_o_fk_con_raw_type_password_no_se_cifra` pasa hoy, porque el esquema acepta una primaria `text`.
- Las fixtures PHP (`supabase-sql`, `laravel-legacy`) no tienen campos con nombre de credencial ni defaults personales, así que la suite Pest no debería cambiar por la Tarea 3.

Objeciones:

1. **La Tarea 3 (B3) rompe `ruff check` por largo de línea (E501).** `data-py/pyproject.toml:52` fija `line-length = 100`, y `:57` activa `E`. El comentario que se agregó en la r5 tiene dos líneas de más de 100 caracteres, con 12 espacios de sangría:
   - `# Solo texto: un `password_changed_at` (datetime) o un `api_key_enabled` (boolean) no son` → 101 caracteres.
   - `# credenciales. Una FK o una primaria con nombre de credencial tampoco se cifra: la relación` → 104 caracteres.

   `ruff format` no corta comentarios, así que el verde `ruff check . && ruff format --check .` de la Tarea 3 sale con 1. Esto nunca se midió: la medición del 9-dic fue anterior a esta versión de B3 y solo cubrió pytest focal.
   **Corrección:** en el «Después» de B3, reemplazar las tres líneas de comentario por:
   ```python
               # Solo texto: `password_changed_at` (datetime) o `api_key_enabled` (boolean) no
               # son credenciales. Una FK o una primaria con nombre de credencial tampoco se
               # cifra: la relación se apoya en esa columna y una primaria cifrada abortaría la
               # importación.
   ```

2. **Nada impide que se repita el corte que mató a la r1.** La r1 paró por un `### VERIFICAR inicio` sin `fin`, porque el lanzador no exportaba `BASH_MAX_TIMEOUT_MS`. `verificar.sh:148-154` sale con 65 ante un bloque abierto y deja el slug inutilizable. Este plan agrega cuatro corridas Pest:
   - `ImportadorUniversalTest.php:22` lanza `bin/scaffold` con un tope de 900 s por proceso.
   - `carga-segura` puede quedarse esperando su puerta sin límite.

   El plan no dice con qué timeout corre el constructor cada `verificar.sh`. Con el tope por defecto de la herramienta Bash (2 min, máximo 10), el verde Pest de la Tarea 1 puede cortarse y matar el slug r5 antes de la Tarea 2.
   **Corrección:** agregar en «Reglas para el constructor»:
   - «Todo `bash "$S/verificar.sh" …` se lanza con la herramienta Bash con `timeout: 600000`. Los que llevan `vendor/bin/pest` o `pytest -q tests/importer` completo se lanzan con `run_in_background: true` y se espera a que terminen. Nunca se interrumpe un `verificar.sh` en curso.»
   - «Si un `verificar.sh` sale con 65, se escribe `bloqueo.md` y se PARA.»

   Y en el Paso 0: «comprobar que `BASH_MAX_TIMEOUT_MS` ≥ 1800000 en el entorno del constructor; si no, `bloqueo.md` y PARA».

3. **La Tarea 5 (B1) hace desaparecer en silencio una tabla OpenAPI cuyo `id` tiene `format: password`.** `parsers/openapi.py:50` define `_ID_TYPES = {"uuid","int","bigint","string"}`, y `:320` descarta el esquema si `identifier.raw_type` no está en ese conjunto. Hoy ese `id` sale `raw_type: "string"` y el esquema es tabla. Después de B1 sale `"password"`, la entidad entera se pierde con el aviso «no tiene una propiedad id escalar» y las FK que apuntan a ella también.
   - No está en «Fuera de alcance».
   - Ningún test lo cubre.
   - Contradice el test de B6, que justamente garantiza que una primaria `password` no se cifra.

   **Corrección:**
   - En la Tarea 5, agregar B1b: `_ID_TYPES = frozenset({"uuid", "int", "bigint", "string", "password"})`, en una ruta ya permitida.
   - Agregar a `test_importer_credencial_formato.py` este test:
     ```python
     def test_un_id_format_password_sigue_siendo_tabla_y_no_se_cifra(tmp_path: Path) -> None:
         texto = json.dumps({"openapi": "3.0.3", "components": {"schemas": {
             "Llave": {"type": "object", "properties": {"id": {"type": "string", "format": "password"}}},
             "Uso": {"type": "object", "required": ["id", "llave"], "properties": {
                 "id": {"type": "integer"}, "llave": {"$ref": "#/components/schemas/Llave"}}}}}})
         (tmp_path / "openapi.json").write_text(texto, encoding="utf-8")
         ir, _ = synthesize(scan(tmp_path), slug="llaves")
         por_tabla = {e["table"]: {f["name"]: f for f in e["fields"]} for e in ir["entities"]}
         assert por_tabla["llave"]["id"]["security"]["storage"] == "plain"
         assert por_tabla["uso"]["llave_id"]["security"]["storage"] == "plain"
         assert ir_errors(ir) == []
     ```
     Se escribe con el formato que deje `ruff format`.
   - Subir el rojo esperado de la Tarea 5 de 5 a 6.

   Si en cambio se acepta la pérdida de la tabla, hay que decirlo explícitamente en «Fuera de alcance», con el motivo.

4. **La restricción a `TEXT_TYPES` deja fuera credenciales `uuid` y no está declarada.** Ejemplos: `reset_token uuid`, `api_token uuid`, `invitation_token uuid`. Son tokens reales, pero B3 (Tarea 3) solo cifra por nombre los campos `string`/`text`, así que quedan `public` y `plain`. «Fuera de alcance» enumera las vías no cubiertas (pistas de modelo, `writeOnly`, otras grafías de `format`, colisión de enum), pero no esta.
   **Corrección:** agregar en «Fuera de alcance»: «Una credencial por nombre con tipo no texto (`uuid`, `json`; por ejemplo `reset_token uuid`) queda `public`/`plain`. La guarda `TEXT_TYPES` existe para no cifrar `password_changed_at` ni `api_key_enabled`. Se acepta como riesgo: un uuid no lleva default portable (`TYPES_WITHOUT_DEFAULT`), así que no hay valor en claro en el IR, pero la columna no queda cifrada en la base generada.»

CRITICA: OBJECIONES
