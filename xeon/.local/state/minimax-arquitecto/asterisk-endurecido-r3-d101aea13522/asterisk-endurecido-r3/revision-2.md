1. `infra/asterisk/tests/ci-imagen.bats:50-58`: solo comprueba que la rama requerida exista; permite ramas adicionales bajo `push.branches`. Corrección exacta: afirmar que la lista contiene únicamente `ci/asterisk-endurecido-r2`.

2. `infra/asterisk/tests/ci-imagen.bats:99-133`: no verifica el `name` requerido ni el `concurrency.group`. Corrección exacta: comprobar `name: Imagen Asterisk endurecida (solo CI)` y `group: asterisk-imagen-${{ github.ref }}`.

3. `infra/asterisk/tests/ci-imagen.bats:82-97`: valida los nombres de las variables del humo, pero no sus valores obligatorios. Corrección exacta: comprobar los 12 pares `VARIABLE: valor` definidos en el plan, incluidos subnet, IP, puertos y rutas de certificados.

4. `infra/asterisk/tests/ci-imagen.bats:118-119`: contar seis apariciones de `set -euo pipefail` no demuestra que cada comprobación de imagen esté en un paso separado y estricto. Corrección exacta: extraer cada bloque de paso de validación y exigir en cada uno su comando correspondiente y `set -euo pipefail`.

5. `infra/asterisk/tests/ci-imagen.bats:45`: la prohibición no detecta un eventual comando `docker login`, aunque el plan exige no iniciar sesión en ningún registro. Corrección exacta: añadir `docker login` a la expresión de elementos prohibidos.

VEREDICTO: CAMBIOS
1. `infra/asterisk/tests/ci-imagen.bats:50-58`: solo comprueba que la rama requerida exista; permite ramas adicionales bajo `push.branches`. Corrección exacta: afirmar que la lista contiene únicamente `ci/asterisk-endurecido-r2`.

2. `infra/asterisk/tests/ci-imagen.bats:99-133`: no verifica el `name` requerido ni el `concurrency.group`. Corrección exacta: comprobar `name: Imagen Asterisk endurecida (solo CI)` y `group: asterisk-imagen-${{ github.ref }}`.

3. `infra/asterisk/tests/ci-imagen.bats:82-97`: valida los nombres de las variables del humo, pero no sus valores obligatorios. Corrección exacta: comprobar los 12 pares `VARIABLE: valor` definidos en el plan, incluidos subnet, IP, puertos y rutas de certificados.

4. `infra/asterisk/tests/ci-imagen.bats:118-119`: contar seis apariciones de `set -euo pipefail` no demuestra que cada comprobación de imagen esté en un paso separado y estricto. Corrección exacta: extraer cada bloque de paso de validación y exigir en cada uno su comando correspondiente y `set -euo pipefail`.

5. `infra/asterisk/tests/ci-imagen.bats:45`: la prohibición no detecta un eventual comando `docker login`, aunque el plan exige no iniciar sesión en ningún registro. Corrección exacta: añadir `docker login` a la expresión de elementos prohibidos.

VEREDICTO: CAMBIOS
