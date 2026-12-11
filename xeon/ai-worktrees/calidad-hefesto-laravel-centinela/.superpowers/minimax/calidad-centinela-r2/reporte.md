# Reporte ronda de corrección (revision-1)

## Ítem 1 — recorte de `metodo`
`tests/RecorteDeColumnasTest.php`: test nuevo con método HTTP `METODOMUYLARGO` (14 caracteres) que afirma
`mb_strlen(Senal::sole()->metodo) === 10`. Verde (3 tests). Commit `3ae56b5`.

## Ítem 2 — fallo del logger
`tests/CaptacionNoRompeTest.php`: test nuevo donde `Log::warning()` lanza y `Centinela::sinRomper()` no propaga.
Verde (4 tests). Mismo commit `3ae56b5`. Evidencia verde reanexada con `verificar.sh` (tareas 1 y 2).
No se registró un rojo de los dos tests nuevos: el código que prueban ya existía (T1/T2).

## Ítem 3 — `exit=2` en los rojos de T1 y T4
No es un defecto de la evidencia: Pest/PHPUnit devuelve 2 cuando algún test termina con excepción no capturada
(error) y 1 cuando solo hay aserciones fallidas. En T1 los 3 fallos son `QueryException`/500 y en T4 hay errores por
`TipoDeSenal::TopeAlcanzado`/`Centinela::hayCupo()` inexistentes. `verificar.sh --rojo` acepta cualquier salida
distinta de 0, y las salidas 90/91 (temporal) no aparecen. Los rojos son válidos; la «salida 1» del plan debe leerse
«salida distinta de 0 con los fallos esperados». No se regeneró: repetirlo daría 2 de nuevo.

## Ítem 4 — 18 vs 17 tests en T4
El archivo `tests/TopeDeSenalesTest.php` del propio plan (líneas 775-1106) contiene 18 `it(`, y el commit `f1e849a`
tiene 18. El «17» de `plan.md:1127` es un error de conteo de la prosa del plan (el rojo esperado, 14 fallos + 4
guardas = 18, lo confirma). La evidencia (18 verdes) es la correcta; el plan no se edita.

## Ítem 5 — versiones resueltas del CI (run 46826004605, paso «Instalar dependencias», PHP 8.3, 8.4 y 8.5 idénticas)
Obtenidas con `gh run view 46826004605 --log`, no con `composer show`:

- laravel/framework v13.45.0
- livewire/livewire v4.4.10
- filament/filament v5.12.4
- orchestra/testbench v11.3.0
- pestphp/pest v4.7.8

(La suite se corrió localmente contra el `vendor/` de la ronda 1; el CI resolvió versiones algo más nuevas y pasó.)
