# php86-base — informe de construcción

**Rama:** `feature/php86-base-20261128` · **Base sellada:** `81b1df6` · **Plan:** `.superpowers/minimax/php86-base/plan.md`

Qué se hizo, con la evidencia de cada paso. Todo quedó commiteado en cuatro commits, uno por
tarea del plan.

## Qué cambió

| Tarea | Qué | Commit |
|---|---|---|
| 1 | `docker/base/php-runtime/Dockerfile` parametrizado con `ARG FRANKENPHP_VERSION` / `PHPREDIS` / `EXTRA_EXTENSIONS`; target `php86` en `docker/base/docker-bake.hcl` (FrankenPHP 1.14.0, PHP 8.6.0 ZTS, los dos digests verificados) | `be4d39b` |
| 2 | `99-security-cve-2026-126714.ini` con las dos directivas de cookie; `smoke.sh` con la versión de FrankenPHP como tercer argumento y la rama 8.6 (sin phpredis, con mbstring, ZTS); `tools/dev/imagen-base.sh` con las tres variantes | `b2f5f89` |
| 3 | El job que publica espera 3 imágenes; fixtures del lector de digests con `php86`; `docs/IMAGEN-BASE.md` con la variante nueva y la sección «PHP 8.6» | `4ec0c2a` |
| 4 | `predis/predis` en `require`; `REDIS_CLIENT=predis` en `.env.example`, en los tres servicios del compose y en la suite; `app:doctor` dice con qué cliente se conectó | `b58740d` |

## Evidencia

| Qué | Resultado |
|---|---|
| `docker buildx bake --print php86` | sale 0, muestra los dos digests de la 8.6 |
| `tools/dev/imagen-base.sh build php86` + `smoke php86` | `SMOKE_OK ghcr.io/muni-graneros/muni-php-runtime:1.14.0-php8.6-local` |
| `tools/dev/imagen-base.sh build php85` + `smoke php85` | `SMOKE_OK ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local` (la receta parametrizada reproduce EXACTAMENTE la de antes) |
| Pest en la base `81b1df6` (registrada con `verificar.sh`) | 0 fallos, 5 skipped, 1525 pasaron |
| Pest en la rama tras restaurar `composer.lock` | 2 fallos, 5 skipped, 1530 pasaron |
| Pest en `81b1df6` + `predis/predis` en `composer.json` y lock intacto | exactamente los mismos 2 fallos |
| **Fallos NUEVOS de esta rama** | **ninguno** respecto de esa base (`comm -13` vacío, en `verificacion.txt`) |
| PHPStan nivel 8 | `[OK] No errors` (registrado con `verificar.sh`) |
| Pint | `passed` |
| `red-team-fuzzer --base 81b1df6 .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --base 81b1df6 --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO |

Los 2 fallos que quedan son los candados de sincronía del lock (`Tests\Generador\ElProyectoGeneradoTraePwaYTiempoRealTest`,
`Tests\Generador\UsarPaqueteCompartidoNoDuplicaRepositoriosTest`): el plan exige `predis/predis` en `composer.json` sin
regenerar el lock. Ver `bloqueo.md`.

## `composer.lock`

Restaurado al estado de `81b1df6` (commit `437cd5b`); `composer.json` conserva `"predis/predis": "^3.8"`.
**El lock de predis se regenera tras traer la rama de dev-48** (`bugfix/claude-laravel-13441-20261128`); con eso los dos
candados vuelven a verde.

## Lo que el plan escribió mal

El comando de verificación de la tarea 4 nombra `tests/Feature/DockerComposeDesarrollo*`, y ese
archivo no existe en el repo: el candado del compose de desarrollo vive en
`tests/Unit/DockerComposeDesarrolloTest.php`. El comando del plan, tal cual, sale con código 2
(«Test file not found») y no mide el código. La verificación que sí mide está registrada en
verde, con el archivo que existe.

## Fuera de alcance, respetado

`Dockerfile` raíz de la app, `ci.yml`, `package-lock.json`, los targets `php85`/`php84` (salvo los
dos ARG explícitos), publicación de imágenes, tags, push y merge.

## Notas de entorno (no son parte del repositorio)

- La suite se corrió contra una MariaDB y un Redis propios (contenedores `php86-mariadb` y
  `php86-redis`) y con `composer` 2.11.1 y `npm` 11 en el PATH: con el Composer 2.8.9 del host,
  `composer validate` falla por versión y se llevan por delante tres tests del generador.
- `predis/predis` se instaló además en el `vendor/` local (que está en `.gitignore`) para que la
  suite pudiera ejercitar el cliente de verdad en vez de saltarse esa parte.
- `docker-compose.prod.yml` no declara variables de Redis: las toma del `.env` de producción, que
  se copia de `.env.example`. Con `REDIS_CLIENT=predis` en la plantilla, producción queda con el
  mismo cliente que la base 8.6 necesita.
