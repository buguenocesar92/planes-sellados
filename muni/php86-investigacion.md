# Evaluación: subir las imágenes base PHP a 8.6 (sistemas municipales)

Fecha de la investigación: 2026-11-28. Solo lectura: no se cambió ningún repo, no se hizo pull de imágenes.
Las citas "no confirmado" indican que no encontré la fuente. Hefesto está en
`~/Dev/reports/personal/php86-investigacion-hefesto.md`.

## 1. ¿PHP 8.6 tiene release estable?

SÍ. PHP 8.6.0 GA, 19 nov 2026.
- https://www.php.net/supported-versions.php lista la rama 8.6: release inicial 19 Nov 2026, soporte activo hasta 31 Dic 2028, seguridad hasta 31 Dic 2030.
- https://www.php.net/ChangeLog-8.php: la entrada más reciente de la rama es `8.6.0` (19 Nov 2026); no hay entradas RC/beta por encima de ella. Junto a ella aparece 8.5.13 (19 Nov 2026).
- Último parche 8.6: **8.6.0** (no hay 8.6.1 en el changelog leído; la página https://www.php.net/releases/ vista por WebFetch estaba truncada y listaba 8.5.12 como último de 8.5, es decir, más vieja que el changelog; no la uso para el último parche).
- https://raw.githubusercontent.com/docker-library/php/master/versions.json confirma `"version": "8.6.0"` (tarball php-8.6.0.tar.xz) y existe también `8.6-rc`.
- Referencia de parcheado: las ramas anteriores están en 8.5.13 / 8.4.x / 8.3.x según el changelog; los Dockerfile de los repos citan 8.5.12 como "parcheada" (seguridad-graneros/Dockerfile:36-47); 8.5.13 salió después.

## 2. Imágenes

### php:8.6 (Docker Hub, API https://hub.docker.com/v2/repositories/library/php/tags?name=8.6)
- Existen `8.6`, `8.6.0`, `8.6-cli`, `-fpm`, `-apache`, `-nts`, `-zts`, y variantes `-trixie`, `-bookworm`, `-alpine3.23`, `-alpine3.24` (publicadas 2026-11-25/26).
- Hallazgo importante: en 8.6 las imágenes oficiales son **siempre ZTS**. `php:8.6`, `php:8.6-cli` y `php:8.6-zts` tienen el mismo digest `sha256:9bc69093...`; `php:8.6-nts` es otra (`sha256:0b502ac1...`). Fuente: docker-library/php `versions.json` (variantes `cli, apache, fpm, nts`; sin `zts`) y `8.6/trixie/cli/Dockerfile` (`--enable-zts`); comentario en https://raw.githubusercontent.com/php/frankenphp/v1.14.0/docker-bake.hcl línea 96: "Official images are always ZTS since PHP 8.6, which dropped the zts variant".
- Cambio fuerte: el Dockerfile oficial 8.6 ya **no compila `--enable-mbstring`** y no trae pecl/pear (grep sobre `8.6/trixie/cli/Dockerfile` sin coincidencias). Fuente adicional: notas de FrankenPHP 1.14.0 ("the PHP 8.6 Docker images no longer include mbstring nor PECL").

### dunglas/frankenphp con 8.6
- Tags en Docker Hub (API https://hub.docker.com/v2/repositories/dunglas/frankenphp/tags?name=php8.6): `php8.6`, `1-php8.6`, `1.14-php8.6`, `1.14.0-php8.6`, `1.14.0-php8.6.0`, y sufijos `-alpine`, `-trixie`, `-bookworm`, más `*-builder-php8.6*`. `1.14.0-php8.6-alpine` = `sha256:0b1a04c3...` (2026-11-24). `docker manifest inspect dunglas/frankenphp:php8.6` y `:1-php8.6` responden OK (multi-arch).
- Versión de FrankenPHP que trae 8.6: **v1.14.0** (release 2026-11-21, https://github.com/php/frankenphp/releases/tag/v1.14.0). Es la primera con 8.6; v1.13.6 (2026-11-19) aún no. En 1.14.0 PHP 8.6 pasa a ser el default de `latest`, `1`, `1.14`: **etiquetas flotantes sin `-php8.x` saltarían a 8.6 solas**; los repos usan tags fijos `1.13.x-php8.x-alpine` (atencionvecino/Dockerfile:58, seguridad-graneros/Dockerfile:61, ferias-api-graneros/Dockerfile:175), así que no les pasa.
- Notas de upgrade de 1.14.0: sin mbstring ni PECL en la imagen; instalar con `install-php-extensions`.
- Los binarios estáticos de 1.14.0 compilan redis, imagick, igbinary, apcu... "desde ramas de desarrollo o PRs" porque no hay release con soporte 8.6 (mismas notas).
- NO verifiqué `php -v`/`php -m` dentro de la imagen: `docker manifest inspect` de `php:8.5` y `dunglas/frankenphp:php8.5` falló por límite de pulls anónimos de Docker Hub, y no hice pull. Versión exacta de PHP dentro de 1.14.0-php8.6: la etiqueta `1.14.0-php8.6.0` existe; "no confirmado" por ejecución.

### Octane y FrankenPHP
- Los tres repos fijan FrankenPHP al mínimo que exige el Octane del lock (comentario atencionvecino/Dockerfile:44-57; `FrankenPhpYOctaneTest` y `docker/verificar-frankenphp.php` según ese comentario; los archivos no los abrí salvo el comentario). Octane 2.22.0 pide >=1.13.0 según ese comentario (no verificado contra el código de Octane); 1.14.0 lo cumple.

## 3. Extensiones (las que usan nuestros Dockerfiles)

Usadas hoy: atencionvecino `pdo_mysql pcntl opcache redis zip gd intl exif` (Dockerfile:70-78); seguridad-graneros `pdo_mysql pcntl opcache redis zip gd intl gmp` (:77-85); ferias-api `pdo_mysql pcntl opcache redis zip gd intl` (Dockerfile:178-185; el grep mostró además un comentario sobre pcov en :186-188 y no leí la línea final de la lista: si instala pcov, no confirmado). Además el lock de seguridad exige ext-mbstring, ext-posix, ext-pcntl, ext-zip, ext-intl, etc.

Fuente de soporte en install-php-extensions: tabla del README https://github.com/mlocati/docker-php-extension-installer (última release 2.13.4, 2026-11-24), columna PHP 8.6:

| Extensión | Estado en 8.6 | Fuente |
|---|---|---|
| pcntl, opcache, intl, gd, zip, pdo_mysql, exif, gmp | SOPORTADAS (check en IPE para 8.6). Núcleo de PHP; no hay changelog de bloqueo | README IPE |
| posix | núcleo; no figura en la tabla IPE (viene compilada en la imagen). No confirmado por tabla | no confirmado |
| mbstring | **Pasa a ser extensión opcional**: la imagen no la trae; IPE la marca soportada solo en 8.6. Hay que añadirla a `install-php-extensions` | README IPE; notas FrankenPHP 1.14.0 |
| redis (phpredis) | **BLOQUEA**: IPE sin check para 8.6. PECL: última estable 6.3.0 (2025-11-06), 6.4.0RC1 (2026-11-23, beta) https://pecl.php.net/package/redis; el repo añadió PHP 8.6 al CI el 2026-11-19 (PR #3013) | PECL, github.com/phpredis/phpredis |
| imagick | **BLOQUEA (si se usara)**: IPE sin check; PECL última 3.8.1 (2025-11-26) https://pecl.php.net/package/imagick; el soporte 8.6 está en master (PR #795, 2026-07-20) sin release. Ninguno de los 3 repos municipales lo instala | PECL, github.com/Imagick/imagick |
| pcov | IPE sin check para 8.6 (afecta solo a quien lo instale; en esta muestra solo Hefesto) | README IPE |

Resumen: el único bloqueo real para los sistemas municipales es **redis**. IPE no puede instalarlo para 8.6 hoy; sin phpredis no hay caché/sesiones/colas Redis ni Horizon en producción. Alternativa no evaluada: cliente `predis` (cambio de código, fuera de alcance).

## 4. Frameworks (composer.json / composer.lock)

Los repos: `~/Dev/muni/atencionvecino` (el de atención vecino; rama develop), `~/Dev/muni/seguridad-graneros` (develop), `~/Dev/muni/ferias-api-graneros` (rama bugfix/minimax-strix-2026-10-27).

| Repo | php (composer.json) | lock platform | laravel/framework | filament | livewire | horizon | octane |
|---|---|---|---|---|---|---|---|
| atencionvecino | ^8.4 | ^8.4 | v12.70.0 (php ^8.2) | no instalado | no instalado | no instalado | v2.22.0 |
| seguridad-graneros | ^8.4 | ^8.4 | v13.36.0 (^8.3) | v5.10.2 (^8.2) | v4.4.8 (^8.1) | v5.50.1 (^8.0) | v2.22.0 |
| ferias-api-graneros | ^8.5 | ^8.5 (+ `config.platform.php = 8.5.12`) | v13.38.0 (^8.3) | v5.10.3 (^8.2) | v4.4.8 (^8.1) | no instalado | v2.22.0 |

Ninguna restricción `php` de los paquetes excluye 8.6 (todas son `^8.x`). La pregunta es si lo prueban:

- **laravel/framework 13.x**: soporta 8.6 desde el PR #61771 "[13.x] Supports for PHP 8.6", fusionado 2026-11-20 (cambios en Collection y ValidatesAttributes por `SORT_LOCALE_STRING`/`strcoll()` y trim de `\f`); CI 13.x con `php: 8.6` en matriz (`.github/workflows/tests.yml`, líneas 54-60). Release publicadas con eso: v13.44.1 (2026-11-24); v13.43.0 (2026-11-17) es anterior. **Los locks (13.36.0 y 13.38.0) no lo incluyen**: hay que subir a >=13.44 antes de 8.6.
- **laravel/framework 12.x** (atencionvecino): la matriz de CI de 12.x es 8.2-8.4 más un caso 8.5 (workflows/tests.yml:42-51); sin 8.6. No hay PR 8.6 para 12.x en la búsqueda. La rama 12.x no declara soporte 8.6: **bloquea atencionvecino** (o requiere subir a Laravel 13).
- **laravel/octane** (master): matriz 8.2-8.5 con drivers swoole/openswoole/roadrunner-frankenphp (workflows/tests.yml:22). Sin 8.6 en CI. Última 2.26.0 (2026-11-24). No bloquea por restricción, pero sin respaldo de CI.
- **laravel/horizon** (5.x): matriz 8.2-8.5 (workflows/tests.yml:29 en rama 5.x). Sin 8.6 en CI. Última 5.52.0.
- **livewire/livewire** (v4, main): matriz `[8.4, 8.5]` (test-4.x.yml:102). Sin 8.6 en CI. Última 4.4.10 (2026-11-24). composer `^8.1`.
- **filament/filament** (5.x): CI `php: [8.6, 8.5, 8.4, 8.3]` (workflows/tests.yml:36). Soporta 8.6. Última 5.12.0 (2026-11-21).

Frameworks que bloquean: laravel/framework 12.x (atencionvecino); laravel/framework 13.x solo exige actualizar a >=13.44. Octane, Horizon y Livewire no tienen 8.6 en su CI (riesgo, no bloqueo declarado).

## 5. Cambios incompatibles/deprecaciones de 8.6 (UPGRADING, https://raw.githubusercontent.com/php/php-src/PHP-8.6/UPGRADING)

Que podrían afectarnos (a verificar con grep en cada repo; no lo hice):
- Imágenes: sin mbstring ni PECL; imagen oficial siempre ZTS.
- Sesión (seguridad, ferias): `session.use_strict_mode=1`, `session.cookie_httponly=1`, `session.cookie_samesite=Lax` por defecto; `session_set_save_handler` y `SessionHandlerInterface` sin `create_sid()`/`validateId()` deprecados; con `lazy_write` y sesiones vacías se llama a `updateTimestamp()`.
- Standard: `trim/ltrim/rtrim` ahora recortan `\f` por defecto (Laravel ya lo parchó en 13.44); `SORT_LOCALE_STRING`, `strcoll()`, `is_long/is_integer/is_double/doubleval`, `metaphone()` deprecados; `array_intersect()` cambia el orden de conversión; `unpack()` interpreta `<` `>` como endianness; `ValueError` ante NUL en `getenv/putenv/parse_str/proc_open cwd/file_exists`...; objetos en `http_build_query`, `array_walk` deprecados.
- Core: deprecados `return` en `finally`, valor de retorno en `__construct/__destruct`, `__debugInfo(): ?array`, nombres `readonly`, `let`, `is`, `_` como identificadores (una librería usaba `is` como clase: guzzle/promises 3.1.0), tercer argumento de `define()`; foreach por referencia revisita elementos tras compactar el array; `??`/`empty()` sobre propiedad mágica con `__isset()` que escribe ya no llama a `__get()`.
- SPL: `spl_object_hash()` deprecada (úsese `spl_object_id()`), `ArrayIterator::asort/ksort/...`, CSV en `SplFileObject`.
- intl: varios cambios de excepción/retorno (`IntlBreakIterator::getLocale`, `MessageFormatter::parse` PHP_INT_MIN int, `Collator` sort devuelve false).
- gd (usado por los tres): `imagesetstyle/imagefilter/imagecrop` validan tipos y lanzan `TypeError/ValueError`.
- zip (usado por los tres): `ZipArchive::extractTo`/`addGlob`/`addPattern` lanzan `TypeError` por tipos incorrectos; serializar `ZipArchive` lanza excepción.
- pcntl: `pcntl_alarm` y `pcntl_exec` lanzan `ValueError` en argumentos inválidos. posix, opcache, pdo_mysql: sin entradas relevantes en UPGRADING (grep del documento).
- Reflection: `ReflectionProperty::setValue()` con objeto de otra clase y `ReflectionMethod::invoke()` sobre método estático con objeto deprecados.
- mbstring: Unicode 18; `mbregex` deprecado; mysqli: `mysqli_get_charset()` y `stmt_init` sin query deprecados.
- PCRE: `preg_grep()` devuelve false ante error de ejecución.

## Veredicto

Hay 8.6 estable (8.6.0) e imágenes (`dunglas/frankenphp:1.14.0-php8.6[-alpine]`, `php:8.6`). Hoy no recomiendo subir: redis (phpredis) no tiene release estable ni soporte en install-php-extensions para 8.6; laravel/framework 12.x (atencionvecino) no declara 8.6; los locks de laravel 13.36/13.38 no traen el parche 8.6 (hay que ir a >=13.44.1). Pendientes si se avanza: añadir `mbstring` a install-php-extensions; revisar el `config.platform.php = 8.5.12` de ferias-api; no hay imagen 8.6 ejecutada por mí (límite de pulls), por lo que `php -v`/`php -m` dentro de la imagen queda "no confirmado".
