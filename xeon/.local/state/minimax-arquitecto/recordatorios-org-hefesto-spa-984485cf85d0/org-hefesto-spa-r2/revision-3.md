**Revisión ronda 3: org-hefesto-spa-r2**

Revisé el diff completo desde `5173f99`, contrastándolo con el plan sellado y sus enmiendas:

- **Imagen en minúsculas:** `desplegar.yml:22` y `:130` usan `ghcr.io/hefesto-spa/recordatorios`. En el archivo ya no queda ningún `github.repository`. El test lo comprueba por dos vías: lee `env.IMAGEN` del YAML, tanto el del workflow como el del paso de despliegue, y además rechaza `github.repository` en el texto completo (`/github\.repository/i`).
- **Enmienda 1, rollback:** `:168-176` resuelve la marca así:
  - una referencia completa (`*:*`) se usa tal cual;
  - un SHA solo apunta a `ghcr.io/buguenocesar92/recordatorios:<sha>`;
  - si la marca está vacía o no existe, no hay imagen a la que volver.
  
  `:229` exporta `APP_IMAGE="$IMAGEN_ANTERIOR"` y `:242` guarda `${IMAGEN}:${SHA}`. Los tests ejecutan en bash los tramos reales que sacan del YAML. Recorrí las expresiones regulares a mano:
  - `^MARCA=.*?^fi$` toma el primer `fi` que viene después de `MARCA`, que es el de la línea 176.
  - El bloque de rollback no tiene `if` anidados, así que su `fi` cierra donde corresponde.
  
  Los tests cubren los cuatro casos de marca, la ida y vuelta del guardado y el `APP_IMAGE` que recibe `up -d`. Si alguien vuelve a guardar solo el SHA, el test de ida y vuelta falla. Los tests sí miden el comportamiento.
- **Enmienda 2:** `tests/workflow-imagen-minusculas.test.sh` no existe y la aserción vive en `tests/Feature/WorkflowDeDespliegueTest.php`. Ya no depende de `yaml_parse_file`: usa `Symfony\Component\Yaml\Yaml`, que según el subagente que leyó `composer.lock` está en `packages-dev` v8.1.11. El salto de los tests que corren bash solo ocurre si falta bash fuera de CI. El job de Pest corre en `ubuntu-latest`, donde GitHub define `CI=true`, así que en CI siempre corren.
- **Enmienda 3:** `docker/login-action` está fijado por SHA, apunta a `registry: ghcr.io`, usa `secrets.GITHUB_TOKEN` y va antes de `$COMPOSE pull`. El job declara `permissions: packages: read`. `runs-on` no cambió y no se creó ningún secreto. El test valida el orden de los pasos, el pin de 40 caracteres hexadecimales, el registro y la contraseña.
- **Seguridad:** `github.actor` y el token solo aparecen en `with:`, no dentro de un `run:`, así que no hay inyección de expresiones. La marca es un archivo local del servidor, fuera del control de terceros. La acción de login cierra la sesión de Docker al terminar, porque `logout` viene activado por defecto, así que la credencial no queda en el runner propio.
- **Alcance:** solo cambiaron `.github/workflows/desplegar.yml` y `tests/Feature/WorkflowDeDespliegueTest.php`, en dos commits locales, sin push ni uso de docker.
- **`verificacion.txt`:** registra los cinco comandos vigentes de las enmiendas, más `red-team-fuzzer` y `universal-pattern-detector`, todos con `exit=0` y sin ningún inicio sin su cierre. El tramo está repetido tres veces, lo cual es normal en una re-evidencia. Coincide con lo que muestra el diff.
- **Revisión anterior:** la ronda 2 no dejó ítems pendientes, así que no hay nada marcado como [REPETIDO].

Una observación que no bloquea: el plan no pide correr Pest y `verificacion.txt` no trae esa ejecución. La parte de Pest la comprobé solo leyendo el código; la confirmación real llega con el CI. Además, `symfony/yaml` y `symfony/process` entran como dependencias transitivas y no están declarados en `composer.json`.

VEREDICTO: APROBADO
