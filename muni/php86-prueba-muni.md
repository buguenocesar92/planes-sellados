# Prueba de PHP 8.6 en la base municipal y en atencionvecino (2026-11-28)

Solo pruebas locales: sin push, sin PR, sin tags, sin subir imágenes. Cuenta muni; nada de Hefesto.

## Veredicto

- La **imagen base** funciona con PHP 8.6.0 (estable, ZTS): build OK, `smoke.sh` OK, extensiones completas. Necesita dos cambios: `mbstring` ya no viene en la imagen oficial y `phpredis` 6.3.0 no compila contra 8.6 (se usó `redis 6.4.0RC1` desde PECL, que sí compila).
- **atencionvecino NO está listo para 8.6**: `composer install` se bloquea por cuatro paquetes y, forzando la instalación, la suite da 3 errores y 3 fallos nuevos frente a PHP 8.4.

## Versiones

| Pieza | Valor |
|---|---|
| PHP | 8.6.0 (cli, ZTS, `Thread Safety => enabled`), Zend Engine 4.6.0 |
| FrankenPHP / Caddy | 1.13.6 / 2.11.9 (la misma que la base actual; `1.14.0-php8.6.0-alpine` también existe, no se usó para la base municipal) |
| Imágenes de origen | `dunglas/frankenphp:1.13.6-php8.6.0-alpine` y `1.13.6-builder-php8.6.0-alpine` (por etiqueta, sin digest) |
| phpredis | **6.4.0RC1** (PECL). `6.3.0` falló al compilar (`zval_dtor`, `ZEND_WRONG_PARAM_COUNT` sin declarar). `pecl` no existe en la imagen: se baja el .tgz y se hace `phpize && ./configure --enable-redis && make` |
| Línea base de comparación | `dunglas/frankenphp:1.13.1-php8.4-alpine` (el FROM actual de atencionvecino), PHP 8.4.27 |

Docker Hub dio 429 (límite anónimo); las imágenes se bajaron por `mirror.gcr.io`.

## Paso 2: imagen base municipal (`php86-eval/muni-runtime:local`)

- Repo: `scaffold-laravel-filament-pwa`, de ahí sale `docker/base/` (la base `muni-php-runtime` vive allí, no en un repo aparte). Worktree `~/ai-worktrees/php86-muni-runtime`, rama local **`feature/evaluar-php86`** desde `origin/develop`.
- Commits locales: `f98790a` (target `php86` en `docker-bake.hcl`, fuera del grupo `default`) y `44b61fd` (Dockerfile: `ARG REDIS_PECL`; si viene, instala `mbstring` y compila redis desde PECL; sin él, receta de siempre, así php85/php84 no cambian). Más dos commits de planes.
- Build: **OK** (`docker build` con los build-args del target; tag local `php86-eval/muni-runtime:local`).
- `smoke.sh php86-eval/muni-runtime:local 8.6.0`: **SMOKE_OK** (versión, extensiones, go-jose parcheado, `cap_net_bind_service`, sin compiladores).
- `php -m`: Core ctype curl date dom fileinfo filter gd hash iconv intl json lexbor libxml mbstring mysqlnd openssl pcntl pcre PDO pdo_mysql pdo_sqlite Phar posix random readline redis Reflection session SimpleXML sodium SPL sqlite3 standard tokenizer uri xml xmlreader xmlwriter Zend OPcache zip zlib.
- Requeridas: pcntl OK, posix OK, redis OK (6.4.0RC1), intl OK, gd OK, opcache OK (v8.6.0), zip OK, pdo_mysql OK, mbstring OK.
- No se ejecutó el `ImagenBaseTest` del repo (no hay PHP en el host; la suite de la base corre en su CI). Pendiente y no ejecutado.
- Pendiente para producción: fijar digests y checksum del tarball de PECL (el revisor lo anotó), y esperar una release estable de phpredis para 8.6.

## Paso 3: atencionvecino

Repo `~/Dev/muni/atencionvecino`. Worktrees: `~/ai-worktrees/php86-atencionvecino` (rama local `feature/evaluar-php86` desde `develop`, sin cambios: 8.6) y `~/ai-worktrees/php86-atencionvecino-base84` (detached en `develop`, 8.4). Las dos en `167a224`. Imagen de pruebas: `FROM` la imagen local del paso 2 más `exif`, `git`, `unzip`, `poppler-utils` y composer (Dockerfile.eval de apoyo, no commiteado). No se editó el Dockerfile de producción de la app.

Entorno: red propia, MariaDB 11.8 y Redis 7 efímeros, `.env` vacío con variables de test por entorno, `--memory 3g`. `composer install` con token de lectura de los paquetes privados (no se imprimió ni se persistió).

### composer install en 8.6

Falla por requisitos de plataforma (cuatro paquetes bloqueados, sin esto no se puede instalar):

- `phpoffice/phpspreadsheet 1.30.7`: `php >=7.4.0 <8.5.0`
- `ezyang/htmlpurifier v4.19.1`: hasta `~8.5.0`
- `laminas/laminas-diactoros 3.9.0`: hasta `~8.5.0`
- `laravel/octane v2.22.0`: arrastrado por diactoros

Se instaló con `--ignore-platform-req=php` solo para poder medir. Esto no se arregló (no era el encargo).

### Suite PHPUnit (el repo usa PHPUnit 11, no Pest)

| | PHP 8.4.27 (develop) | PHP 8.6.0 |
|---|---|---|
| Tests / aserciones | 1352 / 4898 | 1352 / 5633 |
| Errores | 2 | 3 |
| Fallos | 11 | 14 |
| Deprecaciones PHPUnit | 0 | 3 |
| Saltados | 15 | 14 |

Preexistentes en ambas (11 en común, ruido de la suite aislada: `DespliegueSinServiciosCentralesTest` x9, `CandadoRegistroEnProduccionTest` x2). Solo en 8.4 (2): `IniDeProduccionSinArgumentosTest` y `MitigacionPhp2ShellTest` (miran el ini de la imagen de producción, que mi imagen de prueba 8.4 no trae; no son regresión).

**Nuevos en 8.6 (6):**

1. `RegistraAccesoAlVerRequerimientoTest` y `MfaCodigoDeRescateTest` (datasets `database` y `redis`): `ErrorException: Class Illuminate\Session\{ArraySessionHandler,DatabaseSessionHandler,CacheBasedSessionHandler} implementing SessionHandlerInterface is missing the create_sid() method which will be required in PHP 9.0`. Es una deprecación de 8.6 en Laravel 12.70 (vendor), que el handler de errores de Laravel convierte en excepción. Afecta a cualquier uso de esos handlers de sesión.
2. `EdicionComentariosTest` y `FolioPrimeroDelMesConcurrenciaTest`: consecuencia de la deprecación de `spl_object_hash()` (ver abajo), que se imprime dentro del HTML y en los subprocesos del test de concurrencia y rompe sus aserciones.
3. `TokenDeGithubNoExportadoTest`: el test dice que "el entorno de la prueba no entrega el token". Depende de mi harness (el token entra por archivo, no por entorno), no de PHP. Probablemente falso positivo del entorno.

### Deprecaciones

- `spl_object_hash()` deprecada desde 8.6, en `vendor/laravel/framework/src/Illuminate/Container/Container.php:1112`: **51.522 apariciones** en la suite. Es el ruido dominante.
- `create_sid()` ausente en los handlers de sesión de Laravel (arriba), "requerida en PHP 9.0".
- `PDO::MYSQL_ATTR_SSL_CA` deprecada (desde 8.5) en `config/database.php:61` y `:81` (código propio de la app; vale también para 8.5).

Laravel 12.x no declara soporte de 8.6; esto lo confirma. No se corrigió nada.

### PHPStan

PHPStan no es dependencia del repo. Se instaló larastan 3.15 de forma temporal en el `vendor` de cada worktree (sin tocar `composer.json`/`composer.lock`), nivel 8 sobre `app/`: **247 errores idénticos en 8.4 y en 8.6** (mismo conjunto, diferencia vacía). Es la deuda preexistente de nivel 8 sin baseline; PHP 8.6 no añade hallazgos.

## Constructor y revisión

- Constructor: **haiku** (`CONSTRUCTOR_MODELO=haiku`, `claude-sub-construye.sh`), dos planes sellados mínimos (`php86-runtime`, `php86-runtime-ext`). No se sondeó MiniMax.
- Verificación: `verificar.sh` con `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos.
- Revisión (`ARQUITECTO_CADENA=gemini,claude,claude-api`): ambos planes **APROBADO** por Claude (opus); Gemini no actuó (vetado en muni sin `ARQ_GEMINI_MUNI=1`). Primera ronda del plan 1 fue CAMBIOS solo porque faltaban las salidas de los escáneres.
- Caída del Xeon a mitad del trabajo: retomado desde el estado en disco; lo pesado del último tramo (PHPStan) va por `~/bin/carga-segura`. Los builds y la suite se hicieron antes de que existiera esa regla, con `MemAvailable` por encima de 8 GB comprobado antes de cada uno.

## Limpieza

Contenedores y redes efímeras (`php86eval-*`) borrados; no queda ninguno. Quedan las imágenes locales `php86-eval/muni-runtime:local`, `php86-eval/app-test:{84,86}` y las bases bajadas (borrables con `docker rmi`). Los worktrees `php86-*` quedan con `vendor/` propiedad de root (creado desde contenedor) y archivos `.phpunit-*.out`/`.phpstan-*.out` sin versionar. La evidencia está copiada en `~/Dev/reports/muni/php86-prueba-muni-evidencia/`.

## Sin hacer / pendiente

- No se corrigió ninguno de los fallos (instrucción).
- No se probó `octane:start`/arranque real de la app sobre 8.6 (solo la suite).
- `ImagenBaseTest` del repo base no corrió.
- Rama `feature/evaluar-php86` de ambos repos: solo local.
