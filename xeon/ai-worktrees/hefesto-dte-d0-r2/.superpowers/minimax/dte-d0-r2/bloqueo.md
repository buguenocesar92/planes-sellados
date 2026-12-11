El commit único prescrito no puede completarse: el hook pre-commit exige el contenedor `app` para ejecutar PHPStan, pero no hay `vendor/` y el contenedor no está levantado. El plan prohíbe Docker y `--no-verify`, por lo que no existe una vía permitida para superar el hook.

PARA
