revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T19:21:51-03:00 contexto: git archive HEAD 0b4644e4 + .superpowers/minimax/i141-fix-credenciales-r2/plan.md
---
### Respuesta a las cinco preguntas

1. **¿El diagnóstico y los `archivo:línea` son correctos?**
   En lo sustancial, sí: la causa raíz, el comportamiento de los emisores, la paridad PHP/Python y los bloques «antes» de los 6 diffs coinciden con `HEAD` en todos los archivos inspeccionados (`schemas/ir/modulo-ir-v1.schema.json`, `schemas/ir/modulo-ir.tsp`, `Esquema.php`, `ValidadorIr.php`, `ir_validation.py`, `security_tagger.py`, `synthesizer.py`, `openapi.py`, `ReglasUi.php`, `FilamentResourceEmitter.php`, `ModeloEloquentEmitter.php`, `TestModuloEmitter.php`, `FastApiModuleEmitter.php`, `MigracionPortableEmitter.php`, `TypeSpecModuloEmitter.php`). Hay solo tres desvíos menores de número de línea (ver *DE FORMA*).

2. **¿Los tests de aceptación prueban lo que dicen y fallarían sin el cambio?**
   Sí en general: las rutas exactas del corpus (`/entities/0/fields/6/...` en `veterinaria.json`, `/entities/0/fields/2/...` en `minimo.json`), los 41 positivos / 21 negativos, la paridad del dataset compartido de 64 filas, los casos de caracterización declarados explícitamente como tales y los rojos (incluido el paso 2 bis del stub) son coherentes y fallarían sin los cambios. Sin embargo, falta cobertura en la Tarea 5 para credenciales terminadas en `_hash` (`password_hash`, `api_token_hash`), lo que deja pasar un defecto real en el test emitido (ver *DE FONDO*).

3. **¿El código propuesto cierra el hallazgo de seguridad sin abrir otro?**
   Sí en el plano de seguridad: clasifica credenciales por nombre y por `format: password`, endurece credenciales debilitadas, las excluye de FastAPI y Filament, las oculta en `$hidden`, reemplaza `EncryptedSeguro` (fail-open) por los casts nativos `encrypted`/`encrypted:array` (fail-closed), usa `hashed` para el password de tablas de usuarios (`users`/`usuarios` con o sin prefijo) y cierra la vía de IR manual en ambos validadores (`credencial_sin_clasificar`, `headless_pii` y forma estricta en esquema). El riesgo residual (cifrado reversible para passwords fuera de `users`/`usuarios`, `$fillable` y hashes heredados) queda documentado en el diagnóstico y en «Fuera de alcance».

4. **¿Los comandos de verificación son válidos y literales?**
   Sí: los listados ordenados con `LC_ALL=C sort` de cada tarea (15, 6, 3, 4, 2 y 8 archivos) y el consolidado final de 33 archivos coinciden exactamente con los `git commit --only` y con los asuntos literales de los 6 commits (`HEAD~6..HEAD`).

5. **¿Hay huecos que dejen al constructor cumplir la letra y no la intención?**
   No en los candados de proceso (diffs literales, listas exactas de archivos y commits, prohibición de supresiones, escáneres sobre `HEAD~6`). El único hueco real está en la Tarea 5: `CredencialesTestModuloTest.php` solo inspecciona texto emitido para `password`/`remember_token` y no detecta la incompatibilidad con `password_hash`/`api_token_hash`.

---

### Objeciones DE FONDO

1. **Los tests emitidos por `TestModuloEmitter` fallan en ejecución para credenciales terminadas en `_hash` (`password_hash`, `api_token_hash`)**
   - [TestModuloEmitter.php:265](file:///home/cesar/.cache/agy1.tdCxD8/generador/Importador/Emisor/TestModuloEmitter.php#L265) (`valoresDeFabrica()`) omite del array de la fábrica cualquier campo donde `ReglasUi::esHash($campo)` sea `true`.
   - [ReglasUi.php:69-72](file:///home/cesar/.cache/agy1.tdCxD8/generador/Importador/Emisor/ReglasUi.php#L69-L72) define `esHash()` únicamente como `str_ends_with($name, '_hash')`, asumiendo que es una columna sintética de `searchable_hash`.
   - En cambio, [TestModuloEmitter.php:343-357](file:///home/cesar/.cache/agy1.tdCxD8/generador/Importador/Emisor/TestModuloEmitter.php#L343-L357) (`testPii()`) **no** omite `ReglasUi::esHash($campo)`: incluye todo campo cifrado (`storage === 'encrypted_seguro'`) cuyo tipo no sea `uuid`/`boolean`/`json`.
   - Antes de este plan, `password_hash` y `api_token_hash` quedaban `public`/`plain` y `testPii()` no los tocaba. Con la Tarea 2 ([plan.md:736,773,1078,1095](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L736)), ambos pasan a ser `credential` con `storage: encrypted_seguro` y `nullable: true`.
   - Con el plan actual, para cualquier entidad importada con `password_hash` o `api_token_hash`, la fábrica emitida deja la columna en `NULL`, mientras `testPii()` emite `expect($fila['password_hash'])->toBeString()->not->toBe('texto de prueba')->and(Crypt::decryptString((string) $fila['password_hash']))->toBe('texto de prueba')`, rompiendo `ModuloTest.php` en el proyecto generado.
   - **Corrección necesaria:** en [TestModuloEmitter.php:265](file:///home/cesar/.cache/agy1.tdCxD8/generador/Importador/Emisor/TestModuloEmitter.php#L265), no omitir credenciales en la fábrica (`(ReglasUi::esHash($campo) && ! ReglasUi::esCredencial($campo))`) y añadir un caso en `CredencialesTestModuloTest.php` ([plan.md:1796-1867](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L1796-L1867)) con `password_hash` (o `api_token_hash`) verificando que la fábrica lo incluye y `testPii()` lo descifra.

---

### Objeciones DE FORMA

1. **Anclas menores desplazadas en el plan:**
   - [plan.md:128](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L128) cita [modulo-ir.tsp:40-48](file:///home/cesar/.cache/agy1.tdCxD8/schemas/ir/modulo-ir.tsp#L40-L49) (el bloque `enum Classification` cierra en `:49`).
   - [plan.md:167](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L167) cita [NombresYEsquemaTest.php:206](file:///home/cesar/.cache/agy1.tdCxD8/tests/Generador/Importador/Emisores/NombresYEsquemaTest.php#L207) (la aserción de `Esquema::CLASIFICACIONES` está en `:207`).
   - [plan.md:2457](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L2457) cita [TestModuloEmitter.php:100](file:///home/cesar/.cache/agy1.tdCxD8/generador/Importador/Emisor/TestModuloEmitter.php#L100) y `:122` (el `use` del modelo del módulo está en [TestModuloEmitter.php:127](file:///home/cesar/.cache/agy1.tdCxD8/generador/Importador/Emisor/TestModuloEmitter.php#L127)).
2. **Borde de mutación de tipo en `tag_ir()` para credenciales ya clasificadas (`format: password`):**
   - En [plan.md:1167-1172](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L1167-L1172) (`data-py/src/hefesto_data/importer/security_tagger.py`), el guarda `and not credential` solo comprueba `is_credential()` y no `field["security"]["classification"] == "credential"`. Un campo OpenAPI con `format: password` cuyo nombre sea `email`, `rut` o `telefono` pasaría a tipo `email`/`rut_cl`/`phone_cl` en lugar de conservar `string`. Conviene unificar `is_cred = credential or field["security"]["classification"] == "credential"` antes del bloque `if rule is not None`.
3. **Compuerta de «Entorno» incompleta respecto a `@typespec/compiler`:**
   - [plan.md:287](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L287) comprueba `vendor/autoload.php` y `data-py/.venv/bin/pytest`, pero no `schemas/typespec/node_modules/.bin/tsp`, pese a que [plan.md:1671](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L1671) omite el test de compilación TypeSpec si falta `tsp` y la Tarea 4 corre Pest con `--fail-on-skipped`.
4. **Tarea 6 sin comando `--rojo` para Python:**
   - [plan.md:2217-2218](file:///home/cesar/.cache/agy1.tdCxD8/.superpowers/minimax/i141-fix-credenciales-r2/plan.md#L2217-L2218) registra rojo solo para `NombreDeCredencialTest.php` y no para `data-py/tests/importer/test_importer_credenciales_nombres.py`, aunque la tarea modifica `ir_validation.py`.

CRITICA: OBJECIONES
--- rc=0
