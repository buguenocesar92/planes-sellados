# Bloqueo: la verificación Pest del plan no puede pasar a verde

## Qué falla

El comando de la Tarea 1 (verificación 1) y de la Tarea 2 (verificación 1) es
`cd personas-graneros && php85 … vendor/bin/pest … CiSinTokenEnDiscoTest.php`.

`/home/cesar/ai-worktrees/dev26/php85` monta solo el directorio actual (`-v "$PWD":"$PWD"`). Desde
`personas-graneros/`, el `.github/workflows` de la raíz del monorepo no existe dentro del contenedor.
El test no encuentra ningún workflow y falla siempre, con o sin la Tarea 2.

Medido con `glob()` en el contenedor: 0 workflows desde `personas-graneros/` y 6 desde la raíz.

## Consecuencia para la evidencia

- El `tarea=1 rojo=1` de `verificacion.txt` **no vale como rojo**: falló por `pasos` vacío y 0 encontrados.
- La "línea base: 3 fallos" del plan coincide en número con ese fallo por montaje. Probablemente se midió así.

## Diagnóstico (no registrado como verificación del plan)

Misma imagen y opciones que el wrapper, pero montando la raíz. Se ejecutó desde la raíz del worktree:

    R="$PWD"; docker run --rm -i --memory=2g --network=none -u "$(id -u):$(id -g)" -e HOME=/tmp \
      -v "$R":"$R" -w "$R/personas-graneros" --entrypoint php seguridad-graneros-app:php2shell-8.5.12 \
      -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiSinTokenEnDiscoTest.php

Resultado antes de la Tarea 2: 3 fallos y 22 aserciones, por los motivos correctos
(`composer config --global`, falta `GITHUB_TOKEN: ''` y falta `COMPOSER_AUTH`). El test sirve sin cambios.

Probar desde la raíz con el wrapper (`-c` y `--test-directory`) tampoco sirve: Pest busca `vendor/` en la raíz.

## Qué tiene que decidir el arquitecto

Reemplazar la verificación 1 de las Tareas 1 y 2 por el `docker run` de arriba (u otro que monte la raíz),
volver a sellar y relanzar. El constructor no edita el plan ni el wrapper, que está fuera del worktree.

Aparte, sobre la verificación 4 de la Tarea 2: `ImagenAutocontenidaTest.php:77` busca workflows en
`personas-graneros/.github/workflows`, carpeta que no existe. Ese caso no revisa ningún workflow, así que
su verde no dice nada sobre este cambio. Es previo a esta rama y no se tocó.

## Estado

- Tarea 1: commit `e00e6f8`. `php -l` y Pint en verde. Rojo válido pendiente de registrar.
- Tarea 2 y Final: sin empezar. Los workflows no se tocaron.
