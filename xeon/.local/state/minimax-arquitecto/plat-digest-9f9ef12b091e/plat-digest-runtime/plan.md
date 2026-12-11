# plat-digest-runtime: un solo digest de muni-php-runtime en los cinco sistemas PHP, y Dependabot que los sube juntos

## Diagnóstico
El PR #133 de Dependabot sube `muni-php-runtime` de `sha256:91d4b747…` a `sha256:9444ab58…`, pero solo en
`personas-graneros/Dockerfile:30`. `.github/dependabot.yml:60-65` vigila únicamente `/personas-graneros` entre los PHP.
El candado `registro-accesos-graneros/tests/Unit/VersionDeFrankenphpTest.php` exige la MISMA referencia en los cinco
Dockerfiles, y falla con `Failed asserting that actual size 2 matches expected size 1`. El mismo choque se va a repetir
con cada digest nuevo.

Las cinco líneas `FROM ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.4-2026.11@sha256:91d4b7471694c354637419ec370b3c7144c17359ba8f74a4a43f82fc1819a77d AS php-base`
están en:
- `personas-graneros/Dockerfile:30`
- `registro-accesos-graneros/Dockerfile:30`
- `mensajeria-graneros/Dockerfile:30`
- `escaneo-archivos-graneros/Dockerfile:30`
- `firma-graneros/Dockerfile:31`

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: es un cambio de configuración.

## Docker permitido
No.

## Reglas del constructor
- Solo se modifican esos cinco Dockerfiles y `.github/dependabot.yml`.
- El tag no cambia: solo el digest, a `sha256:9444ab583d9b7143c4504dbfa00d4b96bbdaeb2581cce85eba644bf81a665809`, el del
  #133.
- Prohibido: Docker, carga-segura, `composer install/update`, la suite completa, push y `claude-arquitecto.sh`. No
  editar `verificacion.txt` ni el plan. No leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: el mismo digest en los cinco y Dependabot sobre los cinco
- Reemplazar el digest viejo por el nuevo en las cinco líneas `FROM` (y en cualquier comentario de esos Dockerfiles
  que cite el digest viejo).
- En `.github/dependabot.yml`, en la entrada `package-ecosystem: docker` (`:58-65`), sumar a `directories` las cuatro
  rutas `/registro-accesos-graneros`, `/mensajeria-graneros`, `/escaneo-archivos-graneros` y `/firma-graneros`.
  El grupo `menores` ya existente (`:71`) junta los cambios del mismo paquete en un solo PR, así que los cinco suben a
  la vez. No se toca nada más del archivo.

Verificación de la Tarea 1 (primero `--rojo`, después en verde):
`bash -c 'set -e; test "$(grep -h "muni-php-runtime:" */Dockerfile | grep -o "sha256:[0-9a-f]*" | sort -u)" = "sha256:9444ab583d9b7143c4504dbfa00d4b96bbdaeb2581cce85eba644bf81a665809"; for d in registro-accesos-graneros mensajeria-graneros escaneo-archivos-graneros firma-graneros personas-graneros; do grep -q "\"/$d\"" .github/dependabot.yml; done; python3 -c "import yaml,sys; yaml.safe_load(open(\".github/dependabot.yml\"))"'`

El candado `VersionDeFrankenphpTest` corre en GitHub (no hay `vendor` local y está prohibido instalarlo).

## Verificación final
- `verificar.sh plat-digest-runtime final 'red-team-fuzzer .'`
- El arquitecto empuja, abre el PR a develop y corre `ci-github.sh`. Tras el merge, el #133 queda superado y se cierra
  con esa razón.

## Fuera de alcance
- Cambiar el tag o la versión de FrankenPHP.
- Las imágenes Python (#139 cerrado por Python 3.15).

## Crítica
`ARQ_CRITICA_PLAN=0`: es un reemplazo literal de un digest, ya publicado por Dependabot en #133, más cuatro líneas de
config; el candado existente es la prueba. La revisión del arquitecto hace de crítica.

PLAN_LISTO
