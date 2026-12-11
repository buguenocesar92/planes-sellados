# Reporte sg-catalogo-r3 (constructor)

Commits (base 4b4f6734):
- c4c19352 test(servicios): el modelo del catálogo expone su fábrica
- 714c8912 fix(servicios): el modelo del catálogo usa HasFactory
- 0b674233 test(servicios): la copia del contrato en el preset se vigila desde tests/Generador
- 8d07390f test(servicios): la segunda sincronización compara el instante y no el objeto

Rojos locales: T1 `Tests: 2 failed (0 assertions)` con 2 × `Call to undefined method App\Models\ServicioCatalogo::factory()`;
T2 `Tests: 1 failed, 5 passed` con `CatalogoApiContratoTest.php lee presets/`. T3: rojo remoto (C1) ya registrado.
Verdes: T1 50 passed, PHPStan OK; T2 43 passed y 1 passed (22 aserciones); T3 TAREA_3_OK; final 55 passed, escáneres con 0 ALTO/MEDIO, ARBOL_LIMPIO.
Nota: universal-pattern-detector sugiere Command en un método de 77 líneas (BAJO, no del cambio). Sin push.
