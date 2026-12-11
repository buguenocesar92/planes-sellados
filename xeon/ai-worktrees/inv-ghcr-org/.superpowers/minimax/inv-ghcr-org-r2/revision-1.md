1. `tests/Unit/LimpiezaGhcrTest.php:511`: la prueba usa `base_path()` en un archivo Unit que no arranca Laravel. La evidencia confirma que falla ejecutada sola (`verificacion.txt:324`) y solo pasa al mezclar tests Feature. Corrige a:

```php
$flujoCi = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/ci.yml');
```

Luego debe pasar la verificación de Tarea 2 ejecutando únicamente `tests/Unit/LimpiezaGhcrTest.php`.

VEREDICTO: CAMBIOS
1. `tests/Unit/LimpiezaGhcrTest.php:511`: la prueba usa `base_path()` en un archivo Unit que no arranca Laravel. La evidencia confirma que falla ejecutada sola (`verificacion.txt:324`) y solo pasa al mezclar tests Feature. Corrige a:

```php
$flujoCi = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/ci.yml');
```

Luego debe pasar la verificación de Tarea 2 ejecutando únicamente `tests/Unit/LimpiezaGhcrTest.php`.

VEREDICTO: CAMBIOS
