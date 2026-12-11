# Anexo del arquitecto para los carriles de calidad de hefesto-scaffold (2-dic)
Se suma al anexo común (anexo-reglas-20261202.md) y manda sobre los comandos de verificación del plan.
- En el Xeon no hay MariaDB ni Postgres sin docker, y docker está prohibido. **No corras tests que necesiten base de datos**
  (Pest con RefreshDatabase o `source .superpowers/minimax/_base/env-tests.sh`), ni la suite `tests/Generador`, ni
  Playwright, ni E2E, ni PHPStan completo. Tampoco escribas bloqueo.md por no poder correrlos: los corre el CI del PR en GitHub.
- Sí corre lo liviano y sin base: `php -l` y `./vendor/bin/pint --test` sobre los archivos tocados, `bats`, `shellcheck`,
  `node --test` de archivos puntuales y `diff -q` de las copias de aceptación. Regístralo con verificar.sh como verificación
  de la tarea N (rojo antes del cambio cuando el plan pide rojo, verde después).
- Copias literales de tests de aceptación que choquen con Pint: no crees pint.json ni uses --no-verify. Copia literal,
  y si Pint la cambia en el hook, escribe la salida exacta en bloqueo.md y sigue con lo independiente.
