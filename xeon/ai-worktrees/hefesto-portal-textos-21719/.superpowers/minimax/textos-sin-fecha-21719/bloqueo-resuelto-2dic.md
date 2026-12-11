# Bloqueo: dos verificaciones del plan no pueden dar 0

Tareas 1 y 2 implementadas y commiteadas (3 commits locales). PHPStan, Pint, red-team-fuzzer, universal-pattern-detector (exit 0)
y el test de la Tarea 2 están en verde. Quedan dos verificaciones imposibles tal como están escritas:

## 1. Verificación final, comando de Pest: el plan pasa el mismo archivo dos veces
Comando literal del plan: `pest.sh tests/Feature/Sitio tests/Feature/Legal tests/Feature/Landing tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php`
(`tests/Feature/Legal` ya contiene `SinVigenciaDeLaLey21719Test.php`). Error literal (exit 255):

    ERROR Test case [Tests\TestCase] can not be used. The folder [.../tests/Feature/Legal/SinVigenciaDeLaLey21719Test.php] already uses the test case [Tests\TestCase].
    Location: vendor/pestphp/pest/src/Repositories/TestRepository.php:191

Arreglo propuesto: quitar el archivo suelto del comando (queda cubierto por `tests/Feature/Legal`). Sin él el resultado es
183 pasados y 1 fallido (punto 2).

## 2. `tests/Feature/Landing/LandingTest.php:85` falla ya en HEAD (no es regresión)
«plataforma lista los planes del fixture del registro real»: `Expected ... To contain: Básico`. Reproducido restaurando
temporalmente `lang/{es,en}/sitio.php` a HEAD: falla igual. Ninguna cadena tocada por este plan interviene (usa el fixture
del registro real). Por eso la Tarea 1 (segundo comando) y el final dan exit 1 solo por este test.

## Ajustes menores a los tests del plan (aserciones intactas)
- `SinVigenciaDeLaLey21719Test.php`: añadí `uses(RefreshDatabase::class);` (sin él la portada falla: falta la tabla `legal_documents`).
- `CitasDeLeyEnComentariosTest.php`: añadí `uses(Tests\TestCase::class);` (en `tests/Unit` `base_path()` no arranca la app); Pint reformateó el archivo.
