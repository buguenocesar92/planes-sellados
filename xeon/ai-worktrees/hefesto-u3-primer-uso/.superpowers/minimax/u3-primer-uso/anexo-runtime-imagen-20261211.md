# Anexo: la imagen de pruebas del carril se reconstruyó (11-dic-2026)

## Por qué

La revisión 6 (ítem 2) pide repetir la verificación final sobre el árbol actual, porque la
evidencia que hay en `verificacion.txt` es del 30-nov, anterior a `3b374dd4`, `eac1716d`,
`7c1ed8e0` y `51e929bb`.

El plan manda correr la suite con `bash .superpowers/minimax/u3-primer-uso/pest.sh`, y ese script
usa la imagen `hefesto-scaffold-app:release-20261122`. **Esa imagen ya no está en el daemon**
(el build del 22-nov se borró): `docker image inspect` responde «No such image». Tampoco se puede
reconstruir tal cual, porque la etapa `vendor` del `Dockerfile` hace `composer install` de los
paquetes privados `hefesto/laravel-shared`, `hefesto/laravel-ui` y `hefesto/laravel-candados`
(repositorios VCS privados) y eso exige un token de lectura que este carril no puede usar.

## Qué se hizo

Se reconstruyó **solo el runtime** que la suite necesita —el intérprete PHP con sus
extensiones y sus paquetes de sistema—, sin el `composer install` (el `vendor/` que usa la
suite es el del worktree, que `pest.sh` monta con `-v`), y se le puso el mismo nombre para que
`pest.sh` funcione **sin cambios**.

El contexto de build vive **dentro del carril**, en
`.superpowers/minimax/u3-primer-uso/runtime/Dockerfile` (carpeta ignorada por git, como todo
`.superpowers/`), para que la imagen sea reproducible desde la evidencia:

```
FROM dunglas/frankenphp:1.13.6-php8.5.13-alpine@sha256:f5dee11e6a96c5bb0f95be67d39368bc06553304b8f4d3d7fef400711ede7e64
RUN install-php-extensions pdo_mysql pdo_pgsql pcntl redis zip gd intl
RUN apk add --no-cache curl supervisor mariadb-client postgresql-client nodejs npm su-exec python3
WORKDIR /app
```

- La base es **la misma que la etapa de runtime del `Dockerfile` del repo**
  (`frankenphp:1.13.6-php8.5.13-alpine`), con el digest que devuelve el registro hoy (el que
  fijaba el `Dockerfile`, `sha256:8a719033…`, ya no existe en el registro).
- Las extensiones y los paquetes de sistema son **los mismos** que instala esa etapa
  (`pdo_mysql`, `pdo_pgsql`, `pcntl`, `redis`, `zip`, `gd`, `intl`; `curl supervisor
  mariadb-client postgresql-client nodejs npm su-exec`).
- Resultado: **PHP 8.5.13** y **sin `git`**, igual que el runtime del scaffold (su etapa
  instala `curl supervisor mariadb-client postgresql-client nodejs npm su-exec`: `git` no está).
- El build se registró con `verificar.sh` (`docker build -t hefesto-scaffold-app:release-20261122
  .superpowers/minimax/u3-primer-uso/runtime`), con su código de salida real.

## `python3`: por qué está y por qué no estaba

El repo prueba su propio harness Python (`agent-harness/cli_anything_hefesto/cli.py`) en
`tests/Generador/Nucleo/ArquitectoTest.php`. La imagen original del 22-nov lo traía: en la
corrida del 30-nov ese test salió en **verde** con el resto de la suite sin un solo fallo. Sin
`python3` dentro del contenedor, ese test falla (`shell_exec` devuelve `null`).

La etapa de runtime del `Dockerfile` **no** instala `python3` (el CI del repo corre en
`ubuntu-24.04`, donde sí está). La imagen de pruebas del carril necesita lo que el CI tiene:
por eso esta reconstrucción suma `python3` a los paquetes de la etapa de runtime. Es una
diferencia consciente respecto de la imagen de producción, y solo afecta al entorno de pruebas.

## El `git` que no está, y por qué

La primera reconstrucción salió de `composer:2` (Debian), que **sí trae `git`**. Con ella la
suite dio 7 fallos: `LosGitkeepDeStorageNoSeIgnoranTest` (6) y `Generador\Nucleo\MetaTest` (1).
La causa no es el código del carril sino el entorno: dentro del contenedor `git` existe pero no
resuelve el repositorio (el `.git` de un worktree es un archivo que apunta a una ruta **fuera**
del worktree, y esa ruta no está montada en el contenedor) → `git check-ignore` sale **128** en
vez de 1, y el manifest del generador queda con `commit: desconocido`.

Esos dos grupos de tests se saltan su parte de `git` cuando no hay `git` (el primero lo dice
explícitamente en su guarda, `tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php:17`), que es
lo que pasó en la corrida del 30-nov que el plan dio por buena. Con la base `frankenphp` (sin
`git`) el comportamiento de la suite es el mismo que entonces.

## Qué NO se tocó

- `pest.sh` no se editó: la verificación se registró con el comando literal del plan.
- El `vendor/` del worktree es el que se usa (`pest.sh` monta el worktree en `/app`).
- Las bases de datos las sigue levantando `pest.sh` en contenedores desechables y propios del
  carril (`u3-pu-mariadb-test` en el 33741 y `u3-pu-pg-test` en el 33742).
- Ningún contenedor, proceso o servicio ajeno fue inspeccionado.
