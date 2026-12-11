# Plan

Que el job «Reinicio de Redis y worker (despliegue)» de la PR #125 funcione con la base actual de la imagen.

## Diagnóstico

- En el CI de la PR #125 el paso «Imagen mínima con el supervisor de producción» (`.github/workflows/ci.yml:312-326`)
  aborta con `La base de la última etapa del Dockerfile (ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-2026.11@sha256:…) ya no es dunglas/frankenphp:<versión>-alpine`.
- El job viene del 16-nov (PR #83); desde entonces la última etapa del `Dockerfile` (`:188`) parte de
  `ghcr.io/muni-graneros/muni-php-runtime:<versión>@sha256:…`, la base municipal parchada, no de `dunglas/frankenphp`.
- El paso construye una imagen mínima `FROM <base>` + `apk add supervisor` y comprueba `supervisord --version`; luego
  `tests/despliegue/worker-se-recupera.sh` la usa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es ajustar una guarda de CI a la base real.

## Tarea 1

- Averigua (y escríbelo en `reporte.md` con la evidencia) sobre la base `muni-php-runtime` que hoy usa el Dockerfile:
  si es Alpine o Debian (`docker run --rm --entrypoint sh <base> -c 'cat /etc/os-release'`), y si ya trae
  `supervisord` (`command -v supervisord`). Si el pull exige autenticación a GHCR, usa la misma que ya usa el CI para
  construir la imagen (busca el login en `ci.yml`), nunca un token nuevo ni impreso.
- Ajusta el paso:
  - el `case` acepta `ghcr.io/muni-graneros/muni-php-runtime:*` (con o sin `@sha256`) además de `dunglas/frankenphp:*-alpine`;
  - si la base ya trae `supervisord`, no instala nada; si no, instala con el gestor que corresponda (`apk` o `apt-get`);
  - cualquier otra base sigue abortando con un mensaje claro.
- Amplía `tests/Feature/CiCorreLasPruebasDeReinicioTest.php` para exigir que el paso acepte la base municipal.
- `bash tests/despliegue/worker-se-recupera.sh` debe pasar en local con la imagen que arma el paso (corre el mismo
  bloque del paso a mano y deja la salida en `verificacion.txt`).

Verificación:

```bash
bash "$S/verificar.sh" ci-reinicio-base 1 --rojo 'bash tools/dev/test-aislado.sh cireinicio_base tests/Feature/CiCorreLasPruebasDeReinicioTest.php'
bash "$S/verificar.sh" ci-reinicio-base 1 'bash tools/dev/test-aislado.sh cireinicio_base tests/Feature/CiCorreLasPruebasDeReinicioTest.php'
bash "$S/verificar.sh" ci-reinicio-base 1 'S48_IMAGEN=ferias-api-s48-prueba:local bash -c "$(awk "/name: Imagen mínima con el supervisor de producción/{f=1} f&&/run: \\|/{r=1;next} r&&/^      - name:/{exit} r" .github/workflows/ci.yml | sed "s/^          //")" && S48_IMAGEN=ferias-api-s48-prueba:local bash tests/despliegue/worker-se-recupera.sh; rc=$?; docker image rm -f ferias-api-s48-prueba:local >/dev/null 2>&1; exit $rc'
```

Si el tercer comando no puede extraer el bloque así, córrelo con un script equivalente en `reporte.md` y regístralo con
`verificar.sh` igual. Salida esperada: rojo por aserción; los dos verdes con exit 0.

Commit: `fix(ci): la prueba de reinicio acepta la base municipal muni-php-runtime`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" ci-reinicio-base final '<comando>'`, todos con exit 0:

```bash
bash tools/dev/test-aislado.sh cireinicio_base_final
bash tools/dev/test-aislado.sh cireinicio_base_final --pint
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

## Fuera de alcance

- Cambiar el Dockerfile, `docker/supervisord.conf` o `worker-se-recupera.sh` (salvo que el diagnóstico demuestre que
  el script asume Alpine; entonces dilo y ajústalo mínimo).
- Push, PR o merge.

PLAN_LISTO
