
## Ronda de corrección r2
- `VigenciaLeyDatos.php:11` y `:16`: docblocks reescritos para atribuir la vigencia a la Ley 21.719 (según la Ley 21.855) y aclarar que hasta entonces rige la Ley 19.628. Sin cambios de código.
- El resto de comentarios con «Ley 19.628; preparado para la 21.719» describen la base legal actual (minimización, trazabilidad, etc.), no una fecha de vigencia: se dejan.
- `uses(RefreshDatabase::class)` en `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php` (líneas 6-8) se mantiene: sin él la portada falla porque falta la tabla `legal_documents` (error registrado por el constructor de r1). La portada consulta esa tabla al renderizar.
- Verificación: tarea 2 (CitasDeLey) verde, tarea 1 (SinVigencia, 41 tests) verde, pint final passed.
