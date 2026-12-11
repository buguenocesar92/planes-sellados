1. `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:6-8`: se eliminó `RefreshDatabase` y su aplicación, aunque el plan de r2 autorizaba únicamente ajustar las dos aserciones de la FAQ. Este cambio altera el aislamiento del test y queda fuera de alcance. Restaurar exactamente `use Illuminate\Foundation\Testing\RefreshDatabase;` y `uses(RefreshDatabase::class);`; no modificar el ciclo de vida del test.

VEREDICTO: CAMBIOS
1. `tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php:6-8`: se eliminó `RefreshDatabase` y su aplicación, aunque el plan de r2 autorizaba únicamente ajustar las dos aserciones de la FAQ. Este cambio altera el aislamiento del test y queda fuera de alcance. Restaurar exactamente `use Illuminate\Foundation\Testing\RefreshDatabase;` y `uses(RefreshDatabase::class);`; no modificar el ciclo de vida del test.

VEREDICTO: CAMBIOS
