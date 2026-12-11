**Revisión de `ci-composer-auth`, ronda 1: no hay cambios que pedir.**

**Tarea 1: test de aceptación.**
- `tests/Unit/CiSinTokenEnDiscoTest.php` tiene exactamente el contenido del plan.
- El commit es `7d8f0a1`, con tipo `test:` y sin atribución a IA.
- En la base, el registro `--rojo` muestra 3 fallos, los mismos que midió el arquitecto. Cada fallo apunta a un defecto real: el `--global` en "Auth Composer…", el `Setup PHP` sin `GITHUB_TOKEN` y el `composer install` sin `COMPOSER_AUTH`.
- `php -l` y `pint --test` salen 0.

**Tarea 2: workflows.**
- **setup-php:** los tres pasos (`ci.yml:115`, `:323`, `:450`) reciben `env: GITHUB_TOKEN: ''`. Ninguno recibe `github-token` ni `COMPOSER_TOKEN`.
- **Pasos que instalan:** "Install Composer Dependencies", "Instalar dependencias PHP" (incluidos los reintentos con `sleep`) e "Instalar dependencias de producción" llevan `COMPOSER_AUTH` con el valor exacto del scaffold. Ninguno conserva `COMPOSER_GH_TOKEN` en su `env`.
- **Lo borrado y lo conservado:**
  - Se quitó entero el paso "Auth Composer para paquetes privados", que interpolaba el secreto en el script y usaba `composer config --global`.
  - Se quitaron los bloques `if … composer config --global … fi`.
  - Se mantienen `composer config policy.advisories.block false`, su comentario de motivo y los reintentos.
- **Comentarios:** hay uno por bloque, en español, y dicen que el token viaja por `COMPOSER_AUTH` sin escribirse en disco.
- **Alcance:** no se tocaron `docker/build-push-action`, el Dockerfile ni `secret-files`. El commit `b169689` (`fix(ci):`) solo incluye `ci.yml`, y ningún test existente necesitó ajuste.

**Verificaciones.** Contrasté `verificacion.txt` con el diff y todo coincide con lo esperado; todo sale con código 0:
- el test nuevo da 3 verdes con 147 aserciones;
- `actionlint`;
- el `! grep` de `composer config --global`;
- los 5 tests de workflows de la línea base, con 30 verdes;
- PHPStan;
- `red-team-fuzzer` y `universal-pattern-detector`, ambos sin hallazgos.

El grep coincide con el diff: ya no queda ningún `composer config --global`.

**Seguridad.** El secreto ya no aparece en el texto de ningún `run:` y solo entra al `env` de los pasos que lo usan. Si el secreto llega vacío, se usa `github.token`, igual que en el scaffold. Rotar el token y purgar cachés sigue fuera de alcance, como dice el plan.

VEREDICTO: APROBADO
