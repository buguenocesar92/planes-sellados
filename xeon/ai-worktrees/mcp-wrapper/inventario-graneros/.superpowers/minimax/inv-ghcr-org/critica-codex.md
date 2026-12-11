No edité nada. Objeciones:

1. **La solución de `GITHUB_ENV` no alimenta `${{ env.IMAGEN }}`.** El plan lo afirma en `.superpowers/minimax/inv-ghcr-org/plan.md:42-57`, pero las referencias actuales están en `.github/workflows/desplegar.yml:126-127,141,163,171,176,186-187`. `GITHUB_ENV` modifica el entorno del runner, no el contexto de expresiones `env`; los tags quedarían vacíos. La prueba propuesta solo verifica texto y pasaría en falso. [GitHub documenta esta diferencia](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts).

   **Corrección:** dar `id` al paso y publicar `imagen` mediante `$GITHUB_OUTPUT`; usar `${{ steps.<id>.outputs.imagen }}` en `with`/`env`, y `$IMAGEN` solo dentro de `run`. Añadir esa condición al test.

2. **El clone SSH es incumplible en una isla nueva.** El plan solo menciona el alias en `.superpowers/minimax/inv-ghcr-org/plan.md:60-64`; no crea la llave, no registra la Deploy Key ni configura `known_hosts`. El `fetch` posterior ocurre en `.github/workflows/desplegar.yml:501`.

   **Corrección:** documentar generación de llave Ed25519, Deploy Key read-only, bloque `Host github-inventario`, `IdentitiesOnly yes` y verificación segura de la huella de GitHub; cubrirlo en `ReadmeDeDespliegueDeLaIslaTest.php`.

3. **Falta un prerrequisito que puede hacer fallar todo el objetivo.** `.superpowers/minimax/inv-ghcr-org/plan.md:274-287` deja fuera la imagen base, pero `Dockerfile:175` usa `ghcr.io/muni-graneros/muni-php-runtime` y el build autentica con el token del repositorio nuevo (`.github/workflows/desplegar.yml:103-108`).

   **Corrección:** exigir antes del merge/primer build que la imagen sea pública o que el repositorio nuevo tenga acceso `Read` al paquete mediante “Manage Actions access”.

4. **Hay una referencia inexistente.** `.superpowers/minimax/inv-ghcr-org/plan.md:15` cita `origin/develop:.github/workflows/imagen.yml:78-79`; ese archivo no existe. El archivo real es `.github/workflows/imagen-base.yml`, y esas líneas son `setup-php` (`.github/workflows/imagen-base.yml:71-84`), no el patrón citado.

   **Corrección:** corregir la referencia o eliminarla si el patrón pertenece a otro repositorio.

5. **La aceptación exige `172.19.0.0/16`, pero la tarea no ordena escribirlo en el README.** El test lo exige en `.superpowers/minimax/inv-ghcr-org/plan.md:217-225`, mientras la redacción de `.superpowers/minimax/inv-ghcr-org/plan.md:185-206` solo exige `172.18.0.1` y `172.18.0.0/15`.

   **Corrección:** añadir explícitamente al runbook que el compose fija `172.18.0.0/16` y `172.19.0.0/16`.

6. **El Bats que prueba la fusión real no forma parte de la verificación.** El propio plan dice en `.superpowers/minimax/inv-ghcr-org/plan.md:228-234` que no se ejecutará y ningún workflow corre Bats. El Pest solo inspecciona el override crudo; no prueba `docker compose config`.

   **Corrección:** ejecutar `bats tests/scripts/compose-produccion.bats` en una etapa Docker-enabled del CI o como requisito bloqueante del arquitecto antes del primer `up`, registrando su resultado.

7. **La política “sin tests saltados” contradice el código existente.** El plan `.superpowers/minimax/inv-ghcr-org/plan.md:159-160,268-269` exige cero skips, pero `tests/Unit/LimpiezaGhcrTest.php:255-257` y `:281-283` todavía saltan si falta `jq`; además el docblock `:223-227` seguirá diciendo que se omite.

   **Corrección:** reemplazar `hayJqParaLimpieza()` por un prerrequisito que falle explícitamente, actualizar el docblock y verificar `jq` antes de ejecutar la suite.

8. **La limpieza sigue dejando crecer indefinidamente la imagen OCR.** `.github/workflows/limpieza-ghcr.yml:70` limpia por defecto solo `${REPO,,}`, mientras el despliegue publica también la imagen OCR (`.github/workflows/desplegar.yml:163,176`). El plan lo relega a acción manual en `.superpowers/minimax/inv-ghcr-org/plan.md:276-278`, sin test ni paso que garantice configurar `PAQUETES_GHCR`.

   **Corrección:** incluir ambos paquetes en la configuración comprobada del repositorio o hacer que la aceptación falle si `PAQUETES_GHCR` no contiene también `<repo>-ocr`.

9. **El comentario propuesto para limpieza describe un mecanismo que no existe.** `.superpowers/minimax/inv-ghcr-org/plan.md:113-115` dice que el nombre se arma en `$GITHUB_ENV`, pero el workflow lo arma localmente con `OWNER` y `REPO` (`.github/workflows/limpieza-ghcr.yml:68-70`).

   **Corrección:** documentar el mecanismo real o referir explícitamente al nombre que arma `desplegar.yml`, sin afirmar que limpieza usa `$GITHUB_ENV`.

CRITICA: OBJECIONES
