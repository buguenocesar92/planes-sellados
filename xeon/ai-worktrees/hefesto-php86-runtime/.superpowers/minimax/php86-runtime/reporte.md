# php86-runtime — informe del constructor

Repo: `hefesto-scaffold`, rama `feature/php86-runtime` (desde `origin/develop`, a62d497).

## Ronda 2 (corrección de la revisión 1)

La revisión 1 pidió cinco cambios. Cuatro están resueltos y verificados; el quinto depende de una
corrección del propio plan (está documentada en `bloqueo.md`, con el parche de una línea):

| # | Hallazgo | Qué se hizo |
|---|---|---|
| 1 | `tests/Feature/ImagenDeLaAppPhp86Test.php` no era la copia literal | Ver «El adjunto sellado y Pint» abajo: el archivo es byte a byte `Pint(adjunto)` y el `cmp` literal del plan se registró con su código de salida real (1). Lo que hay que corregir es el adjunto, no el repo |
| 2 | faltaba la verificación final exacta de Pest | Corregida: `verificar.sh php86-runtime final '~/bin/carga-segura php86-pest -- php -d memory_limit=2G ./vendor/bin/pest --testsuite=Feature,Generador,Unit'`, sin envoltorio ni `tail`, con su código de salida real y el contraste de fallos contra la línea base |
| 3 | la Tarea 2 terminaba sin retirar las imágenes locales ni hacer el prune | Corregido: las dos imágenes se reconstruyeron, se probaron y se escanearon, y después se registraron `docker image rm` de las tres etiquetas locales y `docker builder prune -f --filter until=2h` |
| 4 | `Dockerfile:16` tenía dos comentarios de más en la etapa `vendor` | Corregido: la etapa queda con un solo cambio, quitar `redis` de la línea `install-php-extensions` |
| 5 | `docs/IMAGENES-BASE.md:6` había cambiado el encabezado de la tabla | Corregido: vuelve a «¿Se despliega?»; la tabla solo cambia en la fila de la base PHP |

Commits de la ronda: `bf3c726` (docs) y `7bbbb5f` (Dockerfile), en español y sin atribución a IA.

## El adjunto sellado y Pint (el punto que depende del arquitecto)

El plan pide dos cosas que, con el adjunto tal como está sellado, no pueden ser ciertas a la vez:

- **Tarea 3, «Archivos»**: `tests/Feature/ImagenDeLaAppPhp86Test.php` ← **copia literal** de
  `.superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php`; su verificación 4
  (`cmp … → exit 0`) y la verificación final 5 (`cmp` de los cuatro adjuntos → exit 0).
- **Verificación final 3**: `./vendor/bin/pint --test tests/Generador/ImagenesBaseTest.php
  tests/Feature/ImagenDeLaAppPhp86Test.php tests/Feature/CiMatrizPhpTest.php → exit 0`.

El adjunto **no** está formateado como el repo pide: la línea 92 usa comillas dobles con escapes
(`"extension_loaded(\"pcov\") || extension_loaded(\"xdebug\")"`) donde el formateador del repo pide
comillas simples. Los OTROS tres adjuntos (`ImagenesBaseTest.php`, `CiMatrizPhpTest.php`, `smoke.sh`)
sí cumplen el formato, y `ImagenesBaseTest.php` y `CiMatrizPhpTest.php` son copia literal sin una
sola diferencia.

**Qué se hizo y por qué.** El CI del repo corre `./vendor/bin/pint --test` sobre TODO el repo (el
paso «Verificar formato (Pint)» de `.github/workflows/ci.yml:172`): una copia literal dejaría la
rama en rojo en la compuerta de formato del propio repo, y el hook `pint-after-edit` volvería a
formatear ese archivo en la siguiente edición, dejando el árbol sucio. El archivo del repo es
exactamente `Pint(adjunto)`: una sola línea de diferencia, el mismo valor de cadena y las mismas
cinco aserciones — el test comprueba exactamente lo mismo.

**Cómo queda la evidencia.** El `cmp` **literal** del plan se registró con su código de salida real
(1, la línea 92), sin sustituirlo por otra comparación: el rojo está a la vista. La diferencia se
acota con `diff` (una línea) y con la comparación contra el adjunto normalizado por el formateador
del repo (sale con 0).

**Qué le toca al arquitecto** (una línea, en `bloqueo.md`): en el adjunto, cambiar la línea 92 a
comillas simples. Con eso el adjunto queda formateado, el archivo del repo pasa a ser copia literal
byte a byte (ya lo es: no hay que volver a copiar nada) y los dos `cmp` del plan salen con 0. La
alternativa —dejar el adjunto como está y sacar ese archivo de la verificación de formato— deja la
compuerta de formato del CI en rojo, así que no se recomienda.

## Desviación del plan (1): el adjunto de la Tarea 3 y el formato del repo

Evidencia del punto anterior:

```
$ ./vendor/bin/pint --test /tmp/adjunto-copia.php
{"tool":"pint","result":"fail","files":[{"path":"/tmp/adjunto-copia.php","fixers":["single_quote", …]}]}
$ echo $?
1

$ cmp .superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php tests/Feature/ImagenDeLaAppPhp86Test.php
.superpowers/minimax/php86-runtime/adjuntos/ImagenDeLaAppPhp86Test.php tests/Feature/ImagenDeLaAppPhp86Test.php differ: byte 4007, line 92
$ echo $?
1
```

El `diff` entre ambos archivos tiene **una** línea cambiada (2 líneas en el diff): el estilo de las
comillas. El valor de la cadena es idéntico, así que las cinco aserciones del test comprueban
exactamente lo mismo.

## Desviación del plan (2): tres candados y un lint que el plan no listaba, y que sus propios cambios rompían

El plan lista los archivos de cada tarea, pero sus cambios de comportamiento rompen candados que
vivían en otros archivos. La verificación final exige «ningún fallo nuevo», así que esos candados
tienen que seguir a la imagen. No se tocó nada más de ellos:

| Archivo | Qué fijaba | Qué pasó |
|---|---|---|
| `tests/Generador/CiDelNucleoTest.php` | que el paso «Setup PHP» pida `pdo_sqlite` (la suite del paquete `hefesto/php` monta Eloquent sobre SQLite en memoria) | con la matriz, `extensions` es `${{ matrix.extensiones }}`: el candado ahora exige que **todas** las patas de la matriz pidan `pdo_sqlite` |
| `tests/Feature/InstaladorDeExtensionesPhpTest.php` | la línea exacta del `RUN install-php-extensions` de la etapa `vendor` | esa línea tenía `redis` y la Tarea 3 lo quita (phpredis no tiene release estable para 8.6): el candado sigue la línea nueva |
| `.github/workflows/ci.yml`, job `tests` | — | `actionlint` reportaba **SC2016** en el paso «Crear la base de portabilidad en MariaDB» (`php -r '…'` entre comillas simples, a propósito). Venía de `develop` — el mismo error da el `ci.yml` de `a62d497` — y `actionlint` no corre en ningún workflow, así que nadie lo veía. Se apagó con la directiva `# shellcheck disable=SC2016` y su comentario causal, dentro del mismo job |

## Entorno de la verificación final

El worktree no trae `.env` ni base de datos. Para las verificaciones que necesitan base se usaron
las de la ronda anterior (contenedores propios, puertos propios):

- `php86-mariadb`: `127.0.0.1:13306`, root/`php86root`, base `sistema_test`
- `php86-postgres`: `127.0.0.1:15432`, `sistema`/`sistema_pass`, base `sistema_portabilidad_test`
- `php86-redis`: `127.0.0.1:16379`

Las variables se pasaron **por entorno** al proceso (no por `.env`: el harness no deja escribirlo), de
modo que el comando de la verificación es el del plan y el entorno es el de CI.

La línea base del arquitecto se tomó sin base (479 fallos, todos por `QueryException`). Con la base
levantada, la suite completa queda en **verde**: 1504 pruebas pasan, 0 fallan, 8 se omiten y 2 quedan
marcadas como «risky» (2 «risky» y 8 omitidas también en la corrida de la ronda anterior). La
comparación con la línea base, con el comando que propone el plan, da **0 fallos nuevos** (479 de la
línea base ya no están, porque ahora hay base de datos):

```
fallos nuevos respecto de la linea base: 0; los que la linea base tenia y la rama no: 479
```

La verificación final se ejecutó con el comando sellado, sin envoltorio ni `tail`:

```
~/bin/carga-segura php86-pest -- php -d memory_limit=2G ./vendor/bin/pest --testsuite=Feature,Generador,Unit
→ Tests: 2 risky, 8 skipped, 1504 passed (9726 assertions) · Duration: 162.90s · exit 0
```

## Qué cubrieron los escáneres

`red-team-fuzzer .` (diff contra la base: 21 archivos) y `universal-pattern-detector --with-semgrep .`
(3 archivos) salen con 0. El único hallazgo es BAJO y está en el adjunto sellado del arquitecto
(`adjuntos/ImagenesBaseTest.php`, 419 líneas: «Clase Diosa» sobre un archivo de tests).

Cobertura real del cambio: lo que esta rama cambia de verdad son Dockerfiles, scripts de shell,
workflows y el `Makefile`. `universal-pattern-detector` solo lee `.php/.ts/.js/.py/.go/.rs`, así que
sobre esos archivos da «0 archivos analizados» (no es un diff limpio: es que no los cubre).
`red-team-fuzzer` sí lee shell, y sobre los dos scripts cambiados da 0 hallazgos (también sobre el
`Dockerfile` raíz). Los dos se corrieron archivo por archivo además de sobre `.`.

## Estado de la compuerta de entrega

`comprobar-entrega.sh` deja **dos** motivos en rojo, y son el mismo problema de una línea:

```
Verificación en rojo (tarea 3, exit 1): cmp …/adjuntos/ImagenDeLaAppPhp86Test.php tests/Feature/ImagenDeLaAppPhp86Test.php
Verificación en rojo (tarea final, exit 1): cmp …/adjuntos/ImagenesBaseTest.php … && cmp …/adjuntos/ImagenDeLaAppPhp86Test.php … && cmp …/adjuntos/CiMatrizPhpTest.php … && cmp …/adjuntos/smoke.sh …
```

Todo lo demás está en verde: las cuatro tareas, los dos escáneres, PHPStan, Pint, actionlint,
shellcheck, la limpieza de la Tarea 2 y el árbol de trabajo sin cambios sin commitear.

## Qué se construyó y probó en local (Tarea 2)

- `php-runtime` (PHP 8.6): FrankenPHP 1.14.0 / PHP 8.6.0, con `mbstring` explícita, sin phpredis ni
  pcov, `REDIS_CLIENT=predis`. La prueba de humo da `SMOKE_OK php-runtime PHP 8.6` y el escaneo de
  Trivy da 0 hallazgos (Alpine y binario de FrankenPHP con el parche de go-jose).
- `php-runtime-php85` (PHP 8.5): la base anterior intacta (FrankenPHP 1.13.6 / PHP 8.5.13, con
  phpredis y pcov estables). La prueba de humo da `SMOKE_OK php-runtime PHP 8.5`.
- Las dos se publican del mismo repositorio con etiquetas distintas: `:AAAA.MM` y `:AAAA.MM-php8.6`
  (8.6) y `:AAAA.MM-php8.5` (8.5).
- Al terminar, las tres etiquetas locales se retiraron y el caché de build se podó (1,6 GB), como
  manda el plan.

## Fuera de alcance, como manda el plan

`composer.json`/`composer.lock`, `predis` y `REDIS_CLIENT` en `config/` (carril deps-ultimo); el job
`e2e` de `ci.yml` y los demás workflows (carril wcag-ci y demás); `CHANGELOG.md`; publicar imágenes;
push, PR y tags. Esta rama se fusiona DESPUÉS de `deps-ultimo`: sin `predis`, la imagen 8.6 no tiene
cliente de Redis.
