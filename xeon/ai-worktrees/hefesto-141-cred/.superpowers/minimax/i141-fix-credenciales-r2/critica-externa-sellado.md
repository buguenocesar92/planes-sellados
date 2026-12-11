revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:24:07-03:00 contexto: git archive HEAD 0b4644e4 + .superpowers/minimax/i141-fix-credenciales-r2/plan.md
---
### Respuestas a las cinco preguntas

1. **¿El diagnóstico y los `archivo:línea` son correctos?**  
   Sí. Todas las anclas del repositorio verificadas contra el código actual coinciden (entre otras: [security_tagger.py](file:///home/cesar/.cache/agy1.y7BAH4/data-py/src/hefesto_data/importer/security_tagger.py#L56-L213), [synthesizer.py](file:///home/cesar/.cache/agy1.y7BAH4/data-py/src/hefesto_data/importer/synthesizer.py#L394-L395), [openapi.py](file:///home/cesar/.cache/agy1.y7BAH4/data-py/src/hefesto_data/importer/parsers/openapi.py#L49), [modulo-ir-v1.schema.json](file:///home/cesar/.cache/agy1.y7BAH4/schemas/ir/modulo-ir-v1.schema.json#L166-L168), [modulo-ir.tsp](file:///home/cesar/.cache/agy1.y7BAH4/schemas/ir/modulo-ir.tsp#L40-L49), [Esquema.php](file:///home/cesar/.cache/agy1.y7BAH4/generador/Importador/Emisor/Datos/Esquema.php#L23), [ValidadorIr.php](file:///home/cesar/.cache/agy1.y7BAH4/generador/Importador/Ir/ValidadorIr.php#L454-L573), [ir_validation.py](file:///home/cesar/.cache/agy1.y7BAH4/data-py/src/hefesto_data/importer/ir_validation.py#L78-L322), [FastApiModuleEmitter.php](file:///home/cesar/.cache/agy1.y7BAH4/generador/Importador/Emisor/FastApiModuleEmitter.php#L257-L263), [FilamentResourceEmitter.php](file:///home/cesar/.cache/agy1.y7BAH4/generador/Importador/Emisor/FilamentResourceEmitter.php#L245), [ModeloEloquentEmitter.php](file:///home/cesar/.cache/agy1.y7BAH4/generador/Importador/Emisor/ModeloEloquentEmitter.php#L98), [TestModuloEmitter.php](file:///home/cesar/.cache/agy1.y7BAH4/generador/Importador/Emisor/TestModuloEmitter.php#L337-L378) y [User.php](file:///home/cesar/.cache/agy1.y7BAH4/app/Models/User.php#L122)). Las anclas de `vendor/` no están presentes en el worktree sin instalar dependencias y el plan ya ordena re-verificarlas en «Entorno».

2. **¿Los tests de aceptación prueban lo que dicen y fallarían sin el cambio?**  
   Sí. Cada tarea separa los tests rojos de las pruebas de caracterización (guardas), comprueba rutas exactas de error en PHP y Python (índices `6` sobre [veterinaria.json](file:///home/cesar/.cache/agy1.y7BAH4/tests/Generador/fixtures/ir/validos/veterinaria.json#L22-L108) y `2` sobre [minimo.json](file:///home/cesar/.cache/agy1.y7BAH4/tests/Generador/fixtures/ir/validos/minimo.json#L20-L46)), exige doble rojo con stub en la Tarea 2 para probar las aserciones más allá del `ImportError`, y verifica en SQLite real tanto el cifrado con fallo cerrado (`DecryptException`) como el hashing (`Hash::check`) y `$hidden`.

3. **¿El código propuesto cierra el hallazgo de seguridad sin abrir otro?**  
   Sí:
   - Clasifica credenciales por nombre (`is_credential` / `NombreDeCredencial`, paridad fijada con 64 filas) y por `format: password` en OpenAPI, y rechaza IRs manuales u overlays con nombres de credencial mal clasificados (`credencial_sin_clasificar` en ambos validadores).
   - Excluye credenciales de FastAPI (`esPersonal()`), Filament (`form()` y `table()`), API headless (`headless_pii`), exportación ARCOP (`arcop_exportable: false`, `arcop_erasable: purge`) y serialización Eloquent (`$hidden`), además de prohibir `searchable_hash`, `default`, `length`, `nullable: false`, `primary` y `unique`.
   - Evita el fallo abierto de `EncryptedSeguro` usando el cast nativo `encrypted` / `encrypted:array`, y evita el cifrado reversible en passwords de tablas de usuarios (`users`/`usuarios` y variantes en castellano) usando `hashed`, dejando documentados la decisión de cifrado reversible para credenciales de servicios externos y los riesgos residuales en «Fuera de alcance».

4. **¿Los comandos de verificación son válidos y literales?**  
   Sí. Los comandos de `verificar.sh`, Pest, pytest, Pint, Ruff, mypy, bandit, PHPStan, escáneres (`--base HEAD~6 .`), listas de archivos ordenadas con `LC_ALL=C sort` (incluyendo los 33 archivos de la verificación final) y asuntos literales de los 6 commits en `HEAD~6..HEAD` coinciden exactamente.

5. **¿Hay huecos que dejen al constructor cumplir la letra y no la intención?**  
   No. Los diffs y tests son literales, cada commit restringe su alcance con `--only` y lo valida con `git diff --name-only HEAD~1 HEAD`, se prohíbe regenerar dorados o agregar supresiones (`phpstan-ignore`, `# noqa`, `# type: ignore`, `# nosec`), y las compuertas de rojo/verde están cerradas.

---

### Objeciones DE FONDO

Ninguna.

---

### Objeciones DE FORMA

1. **[plan.md](file:///home/cesar/.cache/agy1.y7BAH4/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L968)** (`test_importer_credenciales.py`): usa `@pytest.mark.skipif(not INVALIDOS.is_dir(), reason="el corpus de paridad no viaja")` sin el resguardo `if (RAIZ / "generador").is_dir(): raise RuntimeError(...)` que sí usan [test_importer_ir_validation.py](file:///home/cesar/.cache/agy1.y7BAH4/data-py/tests/importer/test_importer_ir_validation.py#L23-L26) y [plan.md](file:///home/cesar/.cache/agy1.y7BAH4/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L2201-L2204) (`test_importer_credenciales_nombres.py`). Conviene mantener el mismo patrón para que una ausencia accidental del corpus en el scaffold falle en vez de omitirse.
2. **[plan.md](file:///home/cesar/.cache/agy1.y7BAH4/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L299)** (sección «Entorno»): la compuerta de la línea 294 exige `vendor/autoload.php`, `data-py/.venv/bin/pytest` y `schemas/typespec/node_modules/.bin/tsp`, pero la instrucción de bloqueo al constructor en la línea 299 solo nombra `vendor/` y `data-py/.venv` y omite `schemas/typespec/node_modules/.bin/tsp`.
3. **[plan.md](file:///home/cesar/.cache/agy1.y7BAH4/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L1914-L1916)** (Tarea 5, paso 2): el desglose descriptivo del rojo menciona el dataset en castellano y la guarda «fuera de una tabla de usuarios», pero no actualiza el conteo para los tests de `_hash` añadidos en la ronda 5 ([plan.md](file:///home/cesar/.cache/agy1.y7BAH4/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L1871-L1894): 2 casos rojos de `password_hash`/`api_token_hash` y 1 guarda de `rut_hash`).

CRITICA: SOLO FORMA
--- rc=0
