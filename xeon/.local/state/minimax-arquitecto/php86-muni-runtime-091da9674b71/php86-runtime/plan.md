# Plan php86-runtime: target de evaluacion PHP 8.6 en el bake de la base

## Diagnóstico
- `docker/base/docker-bake.hcl` declara solo `php85` y `php84` (líneas 24-55); el grupo `default` (línea 24) los lista.
- `docker/base/php-runtime/Dockerfile` ya parametriza `FRANKENPHP_BUILDER` y `FRANKENPHP_RUNTIME` por ARG: no se toca.
- Existen en Docker Hub `dunglas/frankenphp:1.13.6-php8.6.0-alpine` y `1.13.6-builder-php8.6.0-alpine` (misma FrankenPHP 1.13.6).
- Es una evaluación local: el target usa etiquetas (sin digest, aún no fijados) y NO entra al grupo `default`.
- `tests/Feature/ImagenBaseTest.php` solo exige que existan `target "php85"` y `target "php84"`; no se altera.

## Patrones de diseño (Refactoring Guru)
No: es un target de configuración HCL, copia estructural de los dos existentes; no hay lógica que amerite un patrón.

## Tarea 1
Añadir al final de `docker/base/docker-bake.hcl` un `target "php86"` análogo a `php84`, con
`FRANKENPHP_BUILDER = "dunglas/frankenphp:1.13.6-builder-php8.6.0-alpine"`,
`FRANKENPHP_RUNTIME = "dunglas/frankenphp:1.13.6-php8.6.0-alpine"`, tag
`${REGISTRY}/muni-php-runtime:1.13.6-php8.6-${TAG}`, precedido de un comentario que diga que es solo de evaluación
(etiquetas sin digest, fuera del grupo `default`). NO modificar el grupo `default`.
Aceptación: `grep -c 'target "php86"' docker/base/docker-bake.hcl` imprime 1;
el grupo `default` sigue listando solo `php85` y `php84`;
`docker buildx bake -f docker/base/docker-bake.hcl --print php86` sale 0.
Verificación: `grep -c 'target "php86"' docker/base/docker-bake.hcl && docker buildx bake -f docker/base/docker-bake.hcl --print php86 >/dev/null`

## Fuera de alcance
Dockerfile, smoke.sh, tests, digests, push, publicación, otros archivos.

PLAN_LISTO
