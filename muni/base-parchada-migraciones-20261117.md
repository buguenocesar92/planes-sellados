# Migración de los sistemas a la base municipal parchada `muni-php-runtime` (corte 2026-11-17)

Estado de cada sistema, verificado con `gh` el 17-11-2026 (y el servidor en solo lectura). Base: `muni-php-runtime` 1.13.5 (FrankenPHP con go-jose parchado, CVE-2026-116587), publicada y pública (ver informe del scaffold).

## Qué se hizo y por qué

Cada sistema cambia la etapa final de su Dockerfile por la base con digest, conserva su versión de PHP, y su CI construye y escanea la imagen. Objetivo: quitar la vulnerabilidad alta de go-jose que Trivy marca «sin arreglo» en la imagen pública.

## Estado por sistema

| Sistema | PHP | Estado | Detalle verificado |
|---|---|---|---|
| scaffold-laravel-filament-pwa | n/a | **Publicada la base** | PR #163/#164/#165/#166; run 43918314589 |
| atencionvecino | 8.4 | **En producción** | PR #168 + release #169 (`555c303`); la isla corre `atencionvecino:555c303d…`; despliegue run 43953378835 en éxito |
| rrhh-graneros | 8.5 | **En `develop`** | PR #108 MERGED el 17-11 03:19 UTC (`14d27da`), checks verdes incluido «Imagen de producción»; no está en `main` |
| plataforma-graneros | 8.4 (cinco servicios Laravel) | **En `develop`** | PR #118 MERGED el 17-11 03:20 UTC (`f1a4676`), checks verdes; no está en `main` |
| seguridad-graneros | 8.5 | **En `develop`** | PR #264 MERGED el 17-11 03:20 UTC (`16519cd`), checks verdes; no está en `main`; producción sigue en `a990f7c1…` |
| dispositivos-graneros | 8.5 | **PR abierto** | #120 a `develop`: Pint, gitleaks y Trivy verdes; Playwright sin resultado al consultar |
| credenciales-graneros | 8.5 | **PR abierto** | #74 a `develop`: todos los checks verdes |
| discapacidad-graneros | 8.5 | **Pendiente el `FROM`** | #120 (piloto, a `main`): solo agrega al CI el job que construye y escanea la imagen; ese job queda en rojo a propósito (FrankenPHP 1.13.1 con 3 hallazgos altos) hasta que se cambie el `FROM`. No fusionar así |
| Resto de sistemas | | **Pendiente** | No encontré PR con «muni-php-runtime» ni «base parchada» en otros repos de la organización; no revisé repo por repo |

## Cómo se comprobó

`gh pr view` por PR (estado, commit de merge, checks), comparación de cada commit de merge contra `main` por la API (ninguno de rrhh/plataforma/seguridad está en `main`), búsqueda de PR en la organización y `docker ps` de solo lectura en el servidor para atencionvecino y seguridad.

## Pendientes y riesgos

- Los tres de `develop` (rrhh, plataforma, seguridad) llegan a producción solo con un release `develop`→`main` y el despliegue de cada repo; ver sus prerrequisitos (migraciones, secretos, un despliegue a la vez). Plataforma tiene además `develop` y `main` divergentes.
- Hay un congelamiento de producción del 16-11 mencionado en el README del monitoreo; confirmar que esté levantado antes de desplegar.
- No ejecuté Trivy ni construí imágenes hoy: el escaneo es el de los CI de cada PR.
- La base no se actualiza sola ante nuevos CVE; cada sistema tendrá que subir el digest al renovar la base.
