# Plan cumplimiento-c0 — repo limpio y esqueleto del núcleo, con guardia de publicación en dos mitades

Repo `~/Dev/personal/cumplimiento-abierto` · rama `develop` · base: `1a0abeb` (solo `README.md` de esqueleto) más el commit de este plan.
Spec: `~/ai-worktrees/hefesto-cumplimiento-spec/docs/superpowers/specs/2026-11-29-modulo-cumplimiento-design.md`
(commit 6d8c27b; §3.5, §4.1–§4.5, §5.1, §10 carril C0, §11 criterios 1, 3, 4 y 5, §12 D1–D3 resueltas).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

**Sala limpia.** El contrato es este plan. El constructor **no abre nada fuera de este repo**: ni `~/Dev`, ni
`~/ai-worktrees`, ni reportes, ni otro paquete propio. Todo lo que hace falta está escrito acá. Si algo no cuadra,
se anota en `bloqueo.md`; no se resuelve mirando otro repo. La caja que lo impone por montaje la entrega este
mismo carril (Tarea 6): C0 se construye todavía sin ella y, desde C1, toda construcción corre adentro.

## Diagnóstico

- El repo tiene un solo archivo (`README.md`, 5 líneas) y dos ramas (`main`, `develop`) en `1a0abeb`. No hay
  `composer.json`, tests, CI ni documentos. No tiene remoto y **no se le agrega**: publicar es el carril C15.
- **El núcleo es un paquete de Composer (`type: library`), no una aplicación** (spec §5.1: el scaffold lo consume
  como dependencia). Se prueba con Orchestra Testbench.
- **Versiones comprobadas el 29-nov** (no cambiar sin anotarlo en el commit). `composer.json` de
  `hefesto-scaffold` en `origin/develop` (`a62d497`): PHP `^8.4`, `laravel/framework ^13.0`, `pestphp/pest ^4.7`,
  `larastan/larastan ^3.10`, `laravel/pint ^1.13`. Resolución real del conjunto de este plan en un directorio de
  prueba (Packagist, `composer install` sin errores): `laravel/framework v13.44.1`, `orchestra/testbench v11.3.0`
  (exige `laravel/framework ^13.32`), `pestphp/pest v4.7.8`, `pestphp/pest-plugin-laravel v4.1.0`,
  `phpunit/phpunit 12.5.33`, `larastan/larastan v3.15.0`, `phpstan/phpstan 2.3.7`, `laravel/pint v1.32.3`,
  `symfony/yaml v8.2.0`, `psr/clock 1.0.0`, `symfony/polyfill-intl-normalizer v1.43.0`. Todas resuelven desde
  `packagist.org`, sin repositorio privado ni token.
- **Licencias de producción resueltas:** MIT, BSD-3-Clause y Apache-2.0, más `nette/schema` y `nette/utils`, que
  declaran `BSD-3-Clause | GPL-2.0-only | GPL-3.0-only` (**a elección**): la comprobación de licencias tiene que
  tratar la lista como alternativas, no rechazar por contener «GPL».
- **Host de construcción (Xeon):** PHP 8.4.28 con `pdo_sqlite` y `pdo_mysql`. `pdo_pgsql` **no** está instalado
  en el sistema; el arquitecto lo dejó en un directorio de usuario y se activa con
  `PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql` (comprobado: `PDO::getAvailableDrivers()` da
  `mysql,sqlite,pgsql`). Ese prefijo va **solo** en los comandos de verificación de este plan, nunca en un
  archivo del repo. Están `gitleaks` 8.30.1, `actionlint`, `bats`, `bwrap`, `node` 22 y `npx`. `docker` existe,
  pero **el constructor no lo usa**: los motores de prueba los levanta quien lanza la construcción (§Preparación).
- **Datos externos ya comprobados (no se inventan ni se recalculan de memoria):**
  - Texto oficial de Apache-2.0 (`https://www.apache.org/licenses/LICENSE-2.0.txt`): 11358 bytes, sha256
    `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`.
  - `gitleaks_8.30.1_linux_x64.tar.gz`: sha256 `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb`
    (archivo de checksums de la versión).
  - `actions/checkout` `v6.1.0` = `d23441a48e516b6c34aea4fa41551a30e30af803`;
    `shivammathur/setup-php` `2.40.0` = `eb7c497e18156a6bbabfef1d3a82760b9eda3962`.
  - `gitleaks dir <árbol> --config <toml> --redact --no-banner` sale 0 en un árbol limpio y 1 con una clave
    privada PEM generada con `openssl genpkey -algorithm ed25519`; `[extend] useDefault = true` es configuración válida.
- **La lista de nombres propios y de clientes no puede vivir en el árbol público** (spec §4.3). Este repo es el
  repo privado de trabajo: todo lo privado va bajo `privado/`, que **nunca** se exporta, igual que `.superpowers/`.
  La mitad pública de la guardia solo lleva patrones genéricos.
- **El nombre del cliente auditado no se escribe en este plan** (el plan viaja a modelos externos). Se exige por
  huella (Tarea 5) y lo agrega una persona a la lista antes de C15.
- D1 resuelta (Apache-2.0 + DCO), pero la razón social del titular **no está confirmada**: el titular queda
  como `PENDIENTE: razón social` y la guardia en modo `--publicar` lo rechaza.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí: Strategy**, solo para las reglas de la guardia.
- Patrón: Strategy. La guardia aplica nueve reglas con la misma forma (ruta y contenido de un archivo → hallazgos)
  y los carriles siguientes van a sumar reglas; cada una es una clase que implementa `Regla` y la guardia recorre
  la lista.
- Regla de conveniencia: conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas, o hay un mapa
  de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta. Aquí son nueve.
- Enlace oficial: https://refactoring.guru/es/design-patterns/strategy
- El resto (proveedor de servicios, scripts de `privado/`, flujo de CI) no lleva patrón: son piezas únicas.

## Contrato (nombres exactos)

### Paquete

`composer.json`: `name` `cumplimiento-abierto/nucleo`; `type` `library`; `license` `Apache-2.0`; `description` en
inglés que incluye «does not certify compliance»; **sin** clave `repositories` ni `authors`;
`minimum-stability` `stable`; `config.sort-packages` true; `config.allow-plugins` solo `pestphp/pest-plugin`;
`extra.laravel.providers` = `["CumplimientoAbierto\\ProveedorDeCumplimiento"]`.
- `require`: `php ^8.4`, `illuminate/console ^13.0`, `illuminate/contracts ^13.0`, `illuminate/database ^13.0`,
  `illuminate/support ^13.0`, `psr/clock ^1.0`, `symfony/polyfill-intl-normalizer ^1.31`.
- `require-dev`: `larastan/larastan ^3.10`, `laravel/pint ^1.30`, `orchestra/testbench ^11.3`, `pestphp/pest ^4.7`,
  `pestphp/pest-plugin-laravel ^4.1`, `symfony/yaml ^8.0`.
- `autoload` PSR-4 `CumplimientoAbierto\` → `src/`. `autoload-dev`: `CumplimientoAbierto\Pruebas\` → `tests/`,
  `CumplimientoAbierto\Herramientas\` → `herramientas/`.
- `scripts`: `guardia` → `@php bin/guardia-publicacion`.
- `composer.lock` **se versiona**.

Archivos de base: `phpunit.xml` (una suite `nucleo` → `tests/`; sin variables de base de datos;
`cacheDirectory=".phpunit.cache"`, `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"` y
`xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"`, para que no deje `.phpunit.result.cache`
en la raíz ni cite otro dominio que el del espacio de nombres XML), `phpstan.neon`
(incluye `vendor/larastan/larastan/extension.neon`, `level: 8`, rutas `src`, `config`, `herramientas`, `tests`),
`pint.json` (`{"preset": "laravel"}`), `.editorconfig`, `.gitignore` (`/vendor/`, `/.phpunit.cache/`, `/.env`,
`/node_modules/`), `.gitattributes` (Tarea 5), `config/cumplimiento.php`, `src/ProveedorDeCumplimiento.php`.

```php
namespace CumplimientoAbierto;
final class ProveedorDeCumplimiento extends \Illuminate\Support\ServiceProvider {
    public function register(): void;   // mergeConfigFrom(config/cumplimiento.php, 'cumplimiento')
    public function boot(): void;       // publishes config (tag 'cumplimiento-config'); loadMigrationsFrom(database/migrations)
}
```

`config/cumplimiento.php` devuelve `['nombre_del_producto' => env('CUMPLIMIENTO_NOMBRE_DEL_PRODUCTO', 'Cumplimiento')]`.
Se crea `database/migrations/.gitkeep` (las migraciones llegan en C1).

### Motores de prueba

`tests/Soporte/ConexionDePrueba.php` (`CumplimientoAbierto\Pruebas\Soporte\ConexionDePrueba`, `final`):
`public static function motor(): string` y `/** @return array<string, mixed> */ public static function
configuracion(): array`. **Es el único archivo de `tests/` que lee `getenv('CUMPLIMIENTO_PRUEBAS_…')`.**
`tests/TestCase.php` (`CumplimientoAbierto\Pruebas\TestCase`, extiende `Orchestra\Testbench\TestCase`):
`getPackageProviders` devuelve el proveedor; `defineEnvironment` fija `database.default = 'pruebas'` y
`database.connections.pruebas = ConexionDePrueba::configuracion()`, según
`getenv('CUMPLIMIENTO_PRUEBAS_MOTOR')` (vacío ⇒ `sqlite`):

| Motor | Configuración de la conexión |
|---|---|
| `sqlite` | `driver sqlite`, `database :memory:`, `foreign_key_constraints true` |
| `mariadb` | `driver mariadb`, `host`, `port`, `database`, `username`, `password`, `charset utf8mb4`, `collation utf8mb4_bin` |
| `pgsql` | `driver pgsql`, `host`, `port`, `database`, `username`, `password`, `charset utf8` |

Valores por `getenv`, con estos nombres y valores por omisión: `CUMPLIMIENTO_PRUEBAS_HOST` (`127.0.0.1`),
`CUMPLIMIENTO_PRUEBAS_PUERTO` (`3306` en mariadb, `5432` en pgsql), `CUMPLIMIENTO_PRUEBAS_BASE`
(`cumplimiento_pruebas`), `CUMPLIMIENTO_PRUEBAS_USUARIO` (`root` en mariadb, `postgres` en pgsql),
`CUMPLIMIENTO_PRUEBAS_CLAVE` (vacía). Otro valor de motor ⇒ `InvalidArgumentException` con mensaje
`CUMPLIMIENTO_PRUEBAS_MOTOR desconocido: usar sqlite, mariadb o pgsql.` **No hay caída silenciosa a SQLite.**

`tests/Pest.php`: `pest()->extend(TestCase::class)->in('Integracion');`. Lo que está fuera de `tests/Integracion`
no arranca la aplicación.

`docker-compose.pruebas.yml` (para quien contribuye; el constructor no lo ejecuta): servicios `mariadb`
(`mariadb:11.8`, puerto `127.0.0.1:33906:3306`, base `cumplimiento_pruebas` en `MARIADB_DATABASE`,
`tmpfs: /var/lib/mysql`) y `postgres` (`postgres:17-alpine`, puerto `127.0.0.1:35932:5432`, base
`cumplimiento_pruebas` en `POSTGRES_DB`, `tmpfs: /var/lib/postgresql/data`). La variable de clave del
administrador de cada imagen (`MARIADB_ROOT_PASSWORD` y `POSTGRES_PASSWORD`) lleva el literal `pruebas`: no es
un secreto, es una base desechable que solo escucha en la interfaz local y no guarda datos.

### Guardia de publicación, mitad pública (`herramientas/Guardia/`, namespace `CumplimientoAbierto\Herramientas\Guardia`)

```php
final readonly class Hallazgo {          // aTexto(): "<ruta>:<linea>: <regla>: <detalle>"; linea 0 = regla de ruta
    public function __construct(public string $ruta, public int $linea, public string $regla, public string $detalle);
    public function aTexto(): string;
}
final readonly class Opciones {
    public function __construct(public string $raiz, public ?string $lista = null, public bool $publicar = false);
}
interface Regla {                        // Strategy
    public function id(): string;
    /** @return list<Hallazgo> */
    public function examinar(string $ruta, string $contenido): array;
}
final class ErrorDeUso extends \RuntimeException {}
final class GuardiaDePublicacion {
    public function __construct(Opciones $opciones);     // ErrorDeUso si la raíz, la lista o los permitidos no valen
    /** @return list<Hallazgo> ordenados por ruta, línea y regla */
    public function examinar(): array;
}
```

`bin/guardia-publicacion [--raiz=<dir>] [--lista=<archivo>] [--publicar]` (PHP, modo 100755, `#!/usr/bin/env php`).
Sin `--raiz`, la raíz es el directorio actual. Imprime un hallazgo por línea en la salida estándar y, en la de
error, `guardia: <n> hallazgo(s)`. **Salidas: 0 sin hallazgos, 1 con hallazgos, 2 error de uso** (opción
desconocida, raíz que no es directorio, lista ilegible, término de menos de 4 caracteres, expresión inválida,
fila inválida en `permitidos.tsv`).

**Qué archivos mira.** Si `<raiz>/.git` existe (`file_exists`: en un worktree es un archivo):
`git -c core.fsmonitor=false -c core.untrackedCache=false -C <raiz> ls-files -z --cached --others --exclude-standard`
(versionados más los sin seguimiento no ignorados), con `Symfony\Component\Process\Process` y arreglo de
argumentos; `core.fsmonitor=false` es obligatorio: sin él, `git` ejecutaría el programa que nombre la
configuración del árbol examinado. Si no hay `.git`: recorrido recursivo. Nunca entra en `.git/`, `vendor/` ni `node_modules/`. Sin `--publicar`
tampoco en `privado/` ni `.superpowers/`. No sigue enlaces simbólicos. Un archivo con un byte NUL en sus primeros
8000 bytes es binario: solo se le aplican las reglas de ruta. A `composer.lock` y `package-lock.json` (metadatos
de terceros, generados) **no** se les aplican `ip-no-reservada`, `tld-interno`, `url-no-reservada`,
`correo-no-reservado` ni `rut-valido`; el resto de las reglas sí. Tampoco se les aplican a los dos archivos de
configuración de la propia guardia (`guardia/permitidos.tsv` y `guardia/dominios-permitidos.txt`), que llevan
esos valores como dato.

**Las expresiones de las reglas genéricas no llevan el modificador `u`** (son ASCII y se aplican por bytes): un
archivo que no es UTF-8 válido se examina igual. Ninguna regla trata un `false` de `preg_*` como «no casa».

**Reglas genéricas** (`id` exacto; todas sin distinguir mayúsculas salvo que se diga):

| `id` | Qué marca | Excepciones fijas |
|---|---|---|
| `ip-no-reservada` | Todo literal IPv4 con octetos ≤ 255 (sin dígito ni punto pegado a los lados) y todo candidato IPv6 (tramo máximo de dígitos hexadecimales y `:` con al menos dos `:`, sin letra, dígito, `:` ni `.` pegado a los lados) que `filter_var(…, FILTER_VALIDATE_IP, FILTER_FLAG_IPV6)` acepte | `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `127.0.0.0/8`, `0.0.0.0`, `255.255.255.255`, `2001:db8::/32`, `::1`, `::` |
| `tld-interno` | Nombre de host que termina en `.local`, `.lan`, `.internal`, `.intranet`, `.corp`, `.localdomain`, `.home.arpa` o `.ts.net` | — |
| `url-no-reservada` | `esquema://host…` cuyo host no es reservado ni está permitido | Reservados: `localhost`, `example.com`, `example.net`, `example.org` y sus subdominios; todo lo que termina en `.example`, `.invalid`, `.test` o `.localhost`. Un host que es IP lo juzga `ip-no-reservada`. Permitidos: `guardia/dominios-permitidos.txt` (el dominio o un subdominio suyo) |
| `url-con-credenciales` | URL con usuario y clave antes de la arroba | Ninguna; el detalle es fijo: `URL con credenciales` (no repite la URL) |
| `correo-no-reservado` | `usuario@host` cuyo host no es reservado ni permitido. El host tiene al menos un punto y termina en un tramo de dos o más letras (así `actions/checkout@<sha>` y `paquete@1.2.3` no son correos) | Las mismas de `url-no-reservada` |
| `rut-valido` | `\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]` (sin dígito ni punto antes, sin letra ni dígito después) con dígito verificador correcto (módulo 11) | Rellenos: cuerpo de ocho dígitos iguales (`11111111`…`99999999`) y `12345678` |
| `clave-privada` | `/-----BEGIN (?:[A-Z0-9]+ )*PRIVATE KEY-----/` y `/AGE-SECRET-KEY-1[0-9A-Z]{20,}/` (distinguen mayúsculas) | Ninguna; detalle fijo `clave privada` |
| `marca-propia` | La cadena `hefesto` (en el código de la regla y en sus tests se arma por concatenación: el árbol no la contiene) | Los archivos `NOTICE` y `LICENSE` de la raíz |
| `ruta-prohibida` | Regla de ruta: archivo `.env` o `.env.*` distinto de `.env.example`; enlace simbólico cuyo destino sale de la raíz (`enlace fuera de la raíz`); archivo de más de 2 MiB (`archivo grande`) | — |

Dígito verificador de referencia (para los tests): `12345678-5`, `11111111-1`, `22222222-2`, `5126663-3`, `76086428-5`.

**Detalle de cada hallazgo** (es lo que se imprime y lo que compara `permitidos.tsv`): `ip-no-reservada` → la
IP tal como aparece; `tld-interno` → el nombre de host; `url-no-reservada` y `correo-no-reservado` → **solo el
host** (nunca la URL completa ni la parte local del correo); `rut-valido` → fijo, `RUT con dígito verificador
válido` (el RUT no se imprime); `marca-propia` → fijo, `marca propia`; `ruta-prohibida` → el motivo.

**`guardia/dominios-permitidos.txt`** (uno por línea, `#` comenta). La guardia lo lee de
`<raiz>/guardia/dominios-permitidos.txt`, igual que `permitidos.tsv`; si no existe, la lista es vacía. Las reglas
de URL y de correo reciben la lista por constructor. Contenido inicial exacto: `apache.org`,
`developercertificate.org`, `github.com`, `packagist.org`, `getcomposer.org`, `laravel.com`, `php.net`,
`w3.org`, `keepachangelog.com`, `semver.org`, `docker.com`.

**`guardia/permitidos.tsv`** (tres columnas separadas por tabulador: `regla`, `ruta` exacta relativa a la raíz,
`valor`; `#` comenta). Silencia en ese archivo los hallazgos de esa regla cuyo **detalle** es igual a `valor`;
`valor` `*` silencia la regla entera en ese archivo. Reglas de validación (cualquier falta ⇒ `ErrorDeUso`): la regla existe; no es `clave-privada`,
`url-con-credenciales`, `marca-propia`, `ruta-prohibida`, `termino-prohibido` ni ninguna de modo `--publicar`
(esas **nunca** se silencian); la
ruta no lleva comodines; `*` solo se admite en rutas bajo `tests/Herramientas/Guardia/` o `herramientas/Guardia/`.

**`--lista=<archivo>`** (mitad privada; el archivo vive fuera del árbol público). Una entrada por línea; vacías
y `#` se ignoran. Entrada normal: literal, sin distinguir mayúsculas, y **cada espacio de la entrada casa con
cualquier tramo de espacios, puntos, guiones o guiones bajos, incluso vacío** (`muni graneros` casa
`muni-graneros`, `muni_graneros` y `munigraneros`). Entrada `re:<expresión>`: PCRE sin delimitadores, se aplica
con `~…~iu`. Se aplica al **contenido y a la ruta** de cada archivo. Hallazgo `termino-prohibido` con detalle
`lista:<número de línea de la lista>`: **el término nunca se imprime**, tampoco en un error.
- **Contenido que no es UTF-8:** si `preg_match` devuelve `false` con `iu`, se reintenta con `i` solo; si sigue
  en `false`, se emite igual el hallazgo `termino-prohibido` con ese `lista:<n>` (falla cerrado).
- **Ruta que casa una entrada:** todos los hallazgos de ese archivo (de cualquier regla) llevan como ruta
  `ruta-oculta-<8 primeros hex del sha256 de la ruta real>`, y el de la ruta va con línea 0. La ruta real no se
  imprime.
- **Entrada inválida** (menos de 4 caracteres, o expresión que no compila): `ErrorDeUso` con mensaje exacto
  `lista:<n>: entrada inválida`, sin repetir la entrada.

**`--publicar`** (lo que exige C15; además de todo lo anterior):

| `id` | Qué marca |
|---|---|
| `ruta-privada` | Cualquier archivo bajo `privado/`, `.superpowers/`, `.claude/` o `docs/superpowers/`, o llamado `CLAUDE.md`, `AGENTS.md` o `GEMINI.md` |
| `pendiente` | La cadena `PENDIENTE:` (distingue mayúsculas) en cualquier archivo |
| `licencia` | `LICENSE` falta en la raíz o su sha256 no es `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30` |

### Documentos

- `LICENSE`: el texto oficial, **descargado** con `curl -fsSL -o LICENSE https://www.apache.org/licenses/LICENSE-2.0.txt`
  (no se escribe de memoria); el test comprueba el sha256.
- `NOTICE`: exactamente dos líneas: `cumplimiento-abierto` y `Copyright 2026 PENDIENTE: razón social`.
- `README.md` (inglés) y `README.es.md` (español). El **primer párrafo** de cada uno (el primer bloque de texto
  que no es título) lleva el límite: en inglés contiene `collects evidence` y `does not certify compliance`; en
  español, `reúne evidencia` y `no certifica cumplimiento`. Cada uno enlaza al otro. Los dos dicen además, con
  palabras propias: que no reemplaza a un auditor ni a un abogado; que sin evidencia un resultado es
  «no verificado»; que un recibo firmado prueba orden e instante, no que el contenido sea cierto; que no es firma
  electrónica avanzada. Estado del proyecto: en construcción, sin versión publicada. Cómo correr la suite (igual
  que `CONTRIBUTING.md`). **No** llevan la frase `cumple la ley` ni `certified`.
- `SECURITY.md` (inglés): reporte por el canal privado de reporte de vulnerabilidades del repositorio (pestaña
  de seguridad), nunca por un issue público; alcance (el código de este repositorio); acuse dentro de 7 días
  corridos; sin programa de recompensas. Sin direcciones de correo.
- `CONTRIBUTING.md` (inglés): DCO 1.1 con `git commit -s` y enlace a `https://developercertificate.org/` (el
  texto del DCO no se copia); cómo correr la suite sin servicios (`composer install` y `vendor/bin/pest`) y con
  motores (`docker compose -f docker-compose.pruebas.yml up -d` y las variables `CUMPLIMIENTO_PRUEBAS_*`); regla
  de datos: nunca datos reales; dominios `.example`/`.invalid`, IPs de documentación (RFC 5737 y RFC 3849) y RUT
  de relleno; `composer guardia` antes de enviar.
- `CODE_OF_CONDUCT.md` (inglés): corto y **con redacción propia** (no copiar un código de conducta existente);
  remite a `SECURITY.md` para el canal privado.
- `CHANGELOG.md`: formato Keep a Changelog, una sección `## [Unreleased]` con la entrada del esqueleto.
- `.env.example`: cada variable `CUMPLIMIENTO_*` con una línea de comentario encima; valores exactos:
  `CUMPLIMIENTO_NOMBRE_DEL_PRODUCTO=Cumplimiento`, `CUMPLIMIENTO_PRUEBAS_MOTOR=sqlite`,
  `CUMPLIMIENTO_PRUEBAS_HOST=127.0.0.1`, `CUMPLIMIENTO_PRUEBAS_PUERTO=`, `CUMPLIMIENTO_PRUEBAS_BASE=cumplimiento_pruebas`,
  `CUMPLIMIENTO_PRUEBAS_USUARIO=`, `CUMPLIMIENTO_PRUEBAS_CLAVE=`.

### CI (`.github/workflows/ci.yml`) y DCO

Un solo flujo, para runners alojados por GitHub (D3). Forma exigida:
- `on`: solo `push` y `pull_request`. `permissions: {contents: read}` a nivel del flujo y ningún `permissions` de
  trabajo. `concurrency` por referencia con `cancel-in-progress: true`.
- Cada trabajo: `runs-on: ubuntu-24.04`, `timeout-minutes` ≤ 20.
- Toda `uses` fijada por SHA de 40 hex, con la versión en un comentario al final de la línea. Solo se usan
  `actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803` (v6.1.0), siempre con `persist-credentials: false`,
  y `shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962` (2.40.0) con `php-version: '8.4'`,
  `coverage: none`, `tools: composer:v2`.
- **Nada** de: `pull_request_target`, `workflow_run`, `secrets.`, `actions/cache`, `id-token`, `self-hosted`,
  `continue-on-error`. Ningún `${{ … }}` dentro de un `run:` (los valores de contexto entran por `env:`).
- Trabajos:
  - `calidad`: `composer validate --strict`; `composer install --no-interaction --prefer-dist --no-progress`;
    `vendor/bin/pint --test`; `vendor/bin/phpstan analyse --no-progress --memory-limit=1G`; `vendor/bin/pest`;
    `php bin/guardia-publicacion`; `composer audit`.
  - `secretos`: `checkout` con `fetch-depth: 0`; descarga
    `https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz`, comprueba
    con `sha256sum -c` el hash del diagnóstico y corre `gitleaks git . --config .gitleaks.toml --redact --no-banner`.
  - `dco`: `if: github.event_name == 'pull_request'`; `checkout` con `fetch-depth: 0`; la rama base entra por
    `env: BASE: ${{ github.base_ref }}` y el paso corre `bin/comprobar-dco "origin/${BASE}..HEAD"`.
- `.gitleaks.toml` (comprobado con gitleaks 8.30.1: con esta forma, una clave bajo `vendor/` no cuenta y una
  bajo `src/` sí), exactamente:
  ```toml
  [extend]
  useDefault = true

  [[allowlists]]
  description = "installed dependencies"
  paths = ['''(^|/)vendor/''', '''(^|/)node_modules/''']
  ```

`bin/comprobar-dco <rango>` (bash, 100755, `set -euo pipefail`): `<rango>` tiene que casar
`^[A-Za-z0-9._/~^-]+(\.\.[A-Za-z0-9._/~^-]+)?$` y no empezar con `-` (si no, sale 2). Por cada commit de
`git rev-list --no-merges <rango>`: el mensaje tiene que traer una línea `Signed-off-by: <nombre> <<correo>>`
cuyo correo sea el del autor: **comparación literal** tras pasar ambos a minúsculas (`[[ "${a,,}" == "${b,,}" ]]`),
nunca como patrón ni expresión regular. Imprime `sin Signed-off-by: <sha corto>` por cada falta y sale 1; sin
faltas, sale 0. Rango sin commits ⇒ 0.

### Mitad privada (`privado/`; nunca se exporta)

- `privado/guardia/lista-negra.txt`, contenido inicial exacto (una entrada por línea, tras un comentario que
  explica el formato): `graneros`, `muni graneros`, `muni kit`, `kraftdo`, `codelco`, `spaudit`.
- `privado/guardia/obligatorios.sha256`: una huella por línea (`#` comenta); cada una es el sha256 de una entrada
  que **tiene que estar** en la lista, normalizada (minúsculas, sin espacios en los extremos, espacios internos
  reducidos a uno). Contenido inicial exacto, dos huellas:
  `44587a61d7f07959abe88b8b2f049a43c5e0710124d6735c73bcbfc58ccaf97d` (la entrada `graneros`) y
  `319e7d47c5a380d86fe383fd819d345bffe0043712823286bf0e7ada481cc039` (el nombre del cliente auditado: **no está
  en la lista inicial a propósito**; lo agrega una persona, junto con los dominios, hostnames e IPs propias y de
  clientes, antes de C15. El constructor no intenta adivinarlo).
- `privado/bin/guardia-privada [--publicar] [<árbol>]` (bash, 100755). `<árbol>` por omisión: la raíz del repo.
  Variables para tests: `GUARDIA_LISTA` y `GUARDIA_OBLIGATORIOS` (rutas alternativas). Pasos, en orden:
  1. `gitleaks` no está en el `PATH` ⇒ `falta gitleaks` y **sale 4** (nunca se omite en silencio).
  2. Huellas obligatorias que no están en la lista: sin `--publicar`, un aviso por la salida de error
     (`AVISO: la lista negra no está completa (falta la obligatoria #<n>)`) y sigue; con `--publicar`, ese mismo
     texto sin `AVISO: ` y **sale 3**.
  3. `php <repo>/bin/guardia-publicacion --raiz=<árbol> --lista=<lista> [--publicar]`.
  4. `gitleaks dir <árbol> --config <repo>/.gitleaks.toml --redact --no-banner`.
  Sale 1 si el paso 3 o el 4 dieron hallazgos (corre los dos siempre); 2 por error de uso; 0 si todo limpio.
- `.gitattributes` (raíz): `/privado export-ignore` y `/.superpowers export-ignore`.
- `privado/sala-limpia/caja.sh <repo> -- <comando…>` (bash, 100755): corre el comando con `bwrap` en una caja
  de **lista blanca**: adentro solo existe lo que se monta a propósito.
  - `<repo>` tiene que ser la raíz de un repo git cuyo `.git` es un **directorio** (no un worktree) y estar bajo
    `~/Dev`; si no, sale 2 sin ejecutar.
  - **Sistema:** `/usr`, `/etc` y `/opt` de solo lectura; los enlaces `/bin`, `/lib`, `/lib64` y `/sbin` hacia
    `usr/…`; `/proc` y `/dev` nuevos; `/tmp`, `/var`, `/run` y el directorio personal son `tmpfs` vacíos. De
    `/run` solo se monta, de lectura, `/run/systemd/resolve` (resolución de nombres). Nunca `/` entera (un
    montaje de red caído la rompe) ni `/run` entera (ahí están el socket de `docker`, el bus de usuario y los
    agentes de claves).
  - **Espacios propios:** `--unshare-pid` (adentro `/proc/1/comm` es `bwrap`; sin esto se leen los procesos del
    host y, por `/proc/<pid>/root`, todo lo oculto), `--new-session` y `--die-with-parent`. La red se comparte
    (Packagist, la API del modelo y los motores de prueba en `127.0.0.1`).
  - **Directorio personal:** se monta el repo (lectura y escritura, misma ruta), el estado del arquitecto de
    **este** repo (`~/.local/state/minimax-arquitecto/<id>`, lectura y escritura, creado si falta; `<id>` se
    calcula exactamente así, **sin salto de línea** en lo que se resume:
    `id="$(basename "$REPO")-$(printf '%s' "$(realpath "$REPO")" | sha256sum | cut -c1-12)"`; para este repo da
    `cumplimiento-abierto-17af5a8697aa`) y lo que liste
    `privado/sala-limpia/montajes.conf`.
  - **`montajes.conf`:** una entrada por línea, `ro <ruta>` o `rw <ruta>`, con `~` por el directorio personal;
    `#` comenta; una ruta que no existe en el host se salta. Contenido inicial exacto: `ro ~/.gitconfig`,
    `ro ~/bin`, `ro ~/.local/bin`, `ro ~/.nvm`, `ro ~/.local/lib/php84-pgsql`, `ro ~/.config/php84-pgsql` y
    `ro ~/.claude/skills`. Quien lanza la construcción agrega ahí lo que su constructor necesite; el constructor
    no la amplía. Variable para tests: `CAJA_MONTAJES` (ruta alternativa).
  - **Entradas que `caja.sh` rechaza** (sale 2 y nombra el número de línea, sin ejecutar; la validación se hace
    sobre el **texto** de la ruta, ya expandido `~` y sin `..` ni barras repetidas, **antes** de mirar si existe:
    primero se rechaza, después se salta lo que no existe): una ruta con `..`; el directorio
    personal mismo; `/`; cualquier ruta fuera del directorio personal; y cualquier ruta igual a, dentro de, o
    que contenga a una de: `~/Dev`, `~/ai-worktrees`, `~/ObsidianVaultEcosistema`, `~/.ssh`, `~/.gnupg`, `~/.age`,
    `~/.aws`, `~/.docker`, `~/.config/gh`, `~/.config/sops`, `~/.config/composer`, `~/.composer`, `~/.cache`,
    `~/.git-credentials`, `~/.npmrc`, `~/.claude/projects` y `~/.local/state`.
  - **Entorno:** `--clearenv`; solo pasan `PATH`, `HOME`, `USER`, `LANG`, `LC_ALL`, `TERM`, `TZ`,
    `PHP_INI_SCAN_DIR`, las que empiezan con `CUMPLIMIENTO_PRUEBAS_` y las nombradas en
    `privado/sala-limpia/entorno.conf` (un nombre por línea; inicial: solo un comentario; variable para tests:
    `CAJA_ENTORNO`). `entorno.conf` no admite `GH_TOKEN`, `GITHUB_TOKEN`, `COMPOSER_AUTH`, `SSH_AUTH_SOCK` ni
    `DBUS_SESSION_BUS_ADDRESS` (sale 2).
  - Dentro de la caja no hay bus de usuario, así que `~/bin/carga-segura` no puede abrir un scope: **la caja se
    lanza desde `carga-segura`**, y adentro `carga-segura` detecta que ya está en un scope y ejecuta directo.
- `privado/sala-limpia/similitud.sh <salida> <árbol> <referencia>…` (bash, 100755): copia a un temporal las
  fuentes de cada árbol (extensiones `php`, `js`, `jsx`, `ts`, `tsx`, `sql`, `sh`; sin `vendor/` ni `node_modules/`) y
  corre `npx -y jscpd@4.0.5 --silent --skipLocal --min-lines 6 --min-tokens 50 --format "php,javascript,jsx,typescript,tsx,sql,bash" --reporters json --output <dir> <árbol> <referencia>`
  entre el árbol nuevo y cada referencia. Comprobado con esa versión: una función PHP de 30 líneas copiada da
  un duplicado en `<dir>/jscpd-report.json` (clave `duplicates`) y dos distintas dan cero; un `.tsx` copiado
  **solo** se detecta si `tsx` está en `--format`; `jscpd` sale 0 haya o no duplicados; y si ningún archivo casa
  los formatos **no escribe el reporte**. Por eso: `npx` o `jscpd` con salida distinta de 0 ⇒ `similitud.sh`
  sale 2 (nunca «limpio» por un fallo de red); salida 0 sin reporte ⇒ esa referencia cuenta 0 bloques. **Umbral del carril:** cualquier bloque compartido entre el árbol y una referencia (de
  6 líneas y 50 tokens o más) es un hallazgo. Escribe `<salida>/resumen.txt` (una línea por referencia:
  `ref<i>: <n> bloques compartidos, <l> líneas`, y debajo cada bloque con archivo y rango de ambos lados) y sale
  1 si hay alguno, 0 si no, 2 por error de uso. Excepciones: `privado/sala-limpia/similitud-excepciones.txt`
  (rutas del árbol nuevo que no se comparan), **vacío** en este carril: un hallazgo se reescribe, no se justifica.
  Lo corre el arquitecto al cerrar cada carril con las referencias reales; **el constructor solo lo prueba con
  árboles sintéticos** y nunca recibe la ruta de una referencia.

## Preparación (no se commitea)

- **Motores de prueba: los levanta quien lanza la construcción, antes de empezar** (el constructor no usa
  `docker`). Con los mismos parámetros de `docker-compose.pruebas.yml` de §Contrato: MariaDB 11.8 en
  `127.0.0.1:33906` y Postgres 17 en `127.0.0.1:35932`, clave `pruebas`, base `cumplimiento_pruebas`, datos en
  `tmpfs`. Si un comando de motor falla por conexión rechazada, es un bloqueo de entorno: se anota en
  `bloqueo.md`, no se cambia el test.
- Prefijos de los comandos de motor (se usan tal cual en las verificaciones):
  - `MARIADB='CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas'`
  - `PGSQL='PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas'`
- Los tests que necesitan un árbol de archivos lo arman en un directorio temporal propio (`sys_get_temp_dir()`
  o `mktemp -d`) y lo borran al terminar. **Ningún test escribe dentro del repo.**
- Las cadenas que la guardia prohíbe y que un test necesita como entrada van **solo** en
  `tests/Herramientas/Guardia/` (silenciado por `permitidos.tsv`). Las de las reglas que no se silencian
  (`clave-privada`, credenciales en URL, `marca-propia` y la marca `PENDIENTE` seguida de dos puntos) se arman
  **por concatenación** tanto en los tests como en el código de la guardia (`'PENDIENTE'.':'`), nunca como
  literal completo: fuera de `NOTICE`, el árbol público no contiene esas cadenas.
- Los `.bats` de `privado/pruebas/` generan sus secretos de prueba en tiempo de ejecución
  (`openssl genpkey -algorithm ed25519`), nunca los traen escritos.

## Tarea 1 — Esqueleto del paquete, frontera sin paquetes privados y motores de prueba

Crea `composer.json`, `composer.lock` (con `composer install`), `phpunit.xml`, `phpstan.neon`, `pint.json`,
`.editorconfig`, `.gitignore`, `config/cumplimiento.php`, `src/ProveedorDeCumplimiento.php`,
`database/migrations/.gitkeep`, `tests/Pest.php`, `tests/TestCase.php`, `tests/Soporte/ConexionDePrueba.php`,
`docker-compose.pruebas.yml` y `.env.example`, según §Contrato.

Test `tests/Higiene/FronteraTest.php` (sin aplicación; lee archivos de la raíz):
- `composer.json`: `name === 'cumplimiento-abierto/nucleo'`, `type === 'library'`, `license === 'Apache-2.0'`;
  **no** tiene las claves `repositories` ni `authors`; `require` y `require-dev` son exactamente los mapas de
  §Contrato (`toBe` sobre las claves ordenadas y sus restricciones);
  `extra.laravel.providers === ['CumplimientoAbierto\\ProveedorDeCumplimiento']`.
- `composer.lock`: todo paquete de `packages` y `packages-dev` tiene
  `notification-url === 'https://packagist.org/downloads/'`; hay al menos 50 paquetes entre ambos (el test no
  pasa con un lock vacío).
- **Licencias de producción:** por cada paquete de `packages` del lock, su lista `license` no está vacía y **al
  menos una** de sus licencias no casa `/^(AGPL|GPL|SSPL|BUSL|CC-BY-NC|proprietary)/i`. Casos de la función
  auxiliar del test (`licenciaAceptable(array $licencias): bool`), con `toBe`: `['MIT']` → true;
  `['BSD-3-Clause', 'GPL-2.0-only', 'GPL-3.0-only']` → true; `['LGPL-2.1-or-later']` → true; `['GPL-3.0-only']` →
  false; `['AGPL-3.0-or-later', 'GPL-2.0-only']` → false; `['proprietary']` → false; `[]` → false.
- `.env.example`: toda línea que no es comentario ni vacía casa `/^CUMPLIMIENTO_[A-Z0-9_]+=[A-Za-z0-9._-]*$/`;
  cada una tiene una línea de comentario inmediatamente encima; el conjunto de nombres es **exactamente** el de
  §Contrato; ese conjunto es igual a la unión de los nombres de `env('…')` en `config/*.php` y de `getenv('…')`
  en `tests/Soporte/ConexionDePrueba.php` (ni falta ni sobra uno); ningún otro archivo de `tests/` (fuera de
  `tests/Higiene/`, que lleva la cadena como dato de este test) ni de `src/` contiene `getenv(`, y ningún archivo
  de `src/` contiene `env(`.
- No existe `.env` en la raíz; `.gitignore` contiene la línea `/.env`.
- `phpunit.xml` no contiene `DB_`, `CUMPLIMIENTO_PRUEBAS_` ni `https://`; su única aparición de `://` es
  `http://www.w3.org/2001/XMLSchema-instance`; y contiene `cacheDirectory=".phpunit.cache"`.
- `docker-compose.pruebas.yml` (leído con `Symfony\Component\Yaml\Yaml`): tiene exactamente los servicios
  `mariadb` y `postgres`; todo puerto publicado empieza con `127.0.0.1:`; ningún servicio declara `volumes`.

Test `tests/Integracion/MotorDePruebaTest.php` (con aplicación):
- `DB::connection()->getDriverName()` es igual a `ConexionDePrueba::motor()`.
- `DB::selectOne('select 1 as uno')->uno` es `1` (comparado como entero).
- `config('cumplimiento.nombre_del_producto') === 'Cumplimiento'`.
- `app()->getProviders(ProveedorDeCumplimiento::class)` no está vacío.

Test `tests/Higiene/MotorDesconocidoTest.php` (sin aplicación): lanza con `Symfony\Component\Process\Process`
`[PHP_BINARY, 'vendor/bin/pest', 'tests/Integracion/MotorDePruebaTest.php']` con el entorno
`CUMPLIMIENTO_PRUEBAS_MOTOR=oracle`: la salida no es 0 y contiene `CUMPLIMIENTO_PRUEBAS_MOTOR desconocido`.
Segundo caso, mismo archivo: `[PHP_BINARY, '-r', 'require "vendor/autoload.php"; echo \CumplimientoAbierto\Pruebas\Soporte\ConexionDePrueba::motor();']`
con el entorno `['CUMPLIMIENTO_PRUEBAS_MOTOR' => false]` (la variable quitada) imprime exactamente `sqlite`; y
con `'pgsql'`, `pgsql`.

Verificación:
- `bash $S/verificar.sh cumplimiento-c0 1 --rojo 'vendor/bin/pest tests/Higiene/FronteraTest.php tests/Integracion/MotorDePruebaTest.php tests/Higiene/MotorDesconocidoTest.php'`
- `bash $S/verificar.sh cumplimiento-c0 1 'composer validate --strict && vendor/bin/pest --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c0 1 'CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c0 1 'PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`

## Tarea 2 — Guardia de publicación, mitad pública

Crea `herramientas/Guardia/` (una clase por regla más las de §Contrato), `bin/guardia-publicacion`,
`guardia/dominios-permitidos.txt`, `guardia/permitidos.tsv` y **`LICENSE`** (descargado como dice §Documentos:
la regla `licencia` y su test lo necesitan ya). `permitidos.tsv` inicial: una fila
`<regla>⇥tests/Herramientas/Guardia/<archivo>⇥*` por cada regla genérica silenciable y cada archivo de test que
la necesite, y las filas con valor exacto que hagan falta para el propio código de `herramientas/Guardia/`
(por ejemplo, los sufijos de `tld-interno` en la clase de esa regla).

Test `tests/Herramientas/Guardia/ReglasTest.php` (unidad; cada regla sobre una cadena; `examinar('a.txt', $texto)`;
las reglas de URL y de correo se construyen con la lista `['github.com']`):
- `ip-no-reservada`, un hallazgo con el valor en el detalle para cada uno de: `10.0.0.5`, `172.16.3.4`,
  `192.168.1.10`, `100.64.0.1`, `169.254.169.254`, `8.8.8.8`, `fe80::1`, `fd00::1`, `2606:4700::1111`. Ninguno
  para: `192.0.2.7`, `198.51.100.20`, `203.0.113.99`, `127.0.0.1`, `0.0.0.0`, `2001:db8::1`, `::1`, la versión
  `8.30.1`, `v13.44.1`, `1.2.3.4.5`, `999.1.1.1`, la hora `12:30:45` y la llamada `DB::table('x')`.
  El número de línea del hallazgo es el de la línea donde está (texto de tres líneas, valor en la tercera → 3).
- `tld-interno`: marca `servidor.local`, `db01.corp`, `nodo.red.internal`, `equipo.ts.net`, `caja.home.arpa`;
  no marca `storage/local`, `local`, `interna`, `archivo.locale`.
- `url-no-reservada`: marca `https://intranet.acme-ejemplo.cl/x` y `ftp://files.acme-ejemplo.cl`; no marca
  `https://example.com/a`, `https://api.cliente.example/v1`, `http://localhost:8080`, `https://x.invalid`,
  `https://github.com/a/b`, `https://docs.github.com/x` (subdominio de un permitido),
  `https://192.0.2.10/x` (esa IP la juzga la otra regla).
- `url-con-credenciales`: una URL `https` armada por concatenación con usuario `u`, clave `p4ss` y host
  `db.example` → un hallazgo con detalle exacto `URL con credenciales`, y `aTexto()` **no** contiene `p4ss`.
- `correo-no-reservado`: marca `ana@acme-ejemplo.cl` con detalle exacto `acme-ejemplo.cl` (y `aTexto()` no
  contiene `ana@`); no marca `ana@example.com`, `soporte@cliente.example`, `x@y.invalid`, `git@github.com`,
  `actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803`, `jscpd@4.0.5` ni `@param`.
- `url-no-reservada`: el detalle de `https://intranet.acme-ejemplo.cl/x?a=1` es exactamente `intranet.acme-ejemplo.cl`.
- **Contenido que no es UTF-8:** `"Se\xF1or en 10.0.0.5"` → un hallazgo `ip-no-reservada` (la regla no se
  apaga por un byte inválido).
- `rut-valido`: marca `5.126.663-3`, `5126663-3` y `76.086.428-5`, con detalle exacto
  `RUT con dígito verificador válido` (y `aTexto()` no contiene `126`); no marca `5.126.663-4` (dígito incorrecto),
  `12.345.678-5`, `11.111.111-1`, `22222222-2` (rellenos), `2026-11-29`, `sha256-5126663-3x`.
- `clave-privada`: cabecera PEM armada partiendo **dentro de la palabra** (`'-----BEGIN PRIV'.'ATE KEY-----'`),
  las variantes `RSA`, `EC` y `OPENSSH` armadas igual, y `'AGE-SECRET-'.'KEY-1'.str_repeat('Q', 58)` → un
  hallazgo cada una con detalle exacto `clave privada`; `-----BEGIN PUBLIC KEY-----`,
  `-----BEGIN CERTIFICATE-----` y la cadena `'-----BEGIN '.'PRIVATE KEY-----'` escrita tal cual en un archivo
  (con las comillas y el punto en medio) → ninguno.
- `marca-propia`: marca `Hefesto`, `HEFESTO` y `hefesto/laravel-x` en `src/A.php`; no marca nada en `NOTICE` ni
  en `LICENSE`; sí marca en `docs/NOTICE` (la excepción es solo la raíz).

Test `tests/Herramientas/Guardia/GuardiaDePublicacionTest.php` (árboles temporales; ayuda local `arbol(array $archivos): string`):
- Árbol limpio (`README.md` con `https://example.com`) → `[]`.
- Recorre subdirectorios y **no** entra en `vendor/`, `node_modules/`, `.git/`, `privado/` ni `.superpowers/`
  (cada uno con un archivo que contiene `10.0.0.5`) → `[]`; con `publicar: true`, los de `privado/` y
  `.superpowers/` dan `ruta-privada` y además su `ip-no-reservada`; los de `vendor/` siguen sin mirarse.
- Con `.git` (el test hace `git init` y `git add`): un archivo ignorado por `.gitignore` con `10.0.0.5` no se
  mira; uno sin seguimiento y no ignorado sí.
- `ruta-prohibida`: `.env` y `config/.env.local` → hallazgo; `.env.example` no. Enlace simbólico dentro del
  árbol que apunta a un archivo de **fuera** con `10.0.0.5` → un hallazgo `ruta-prohibida` con detalle
  `enlace fuera de la raíz` y **ninguno** `ip-no-reservada` (no se leyó). Archivo de 2 MiB + 1 byte →
  `archivo grande`.
- Binario (`"\0"` en el primer bloque) con `10.0.0.5` adentro → `[]`.
- Orden: tres hallazgos en `b.txt:2`, `a.txt:9` y `a.txt:1` salen como `a.txt:1`, `a.txt:9`, `b.txt:2`.
- `permitidos.tsv` del árbol: fila `ip-no-reservada⇥a.txt⇥10.0.0.5` silencia ese valor en `a.txt`, no
  `10.0.0.6` en `a.txt` ni `10.0.0.5` en `b.txt`; y el propio `guardia/permitidos.tsv`, que contiene `10.0.0.5`,
  no da hallazgo. Fila `url-no-reservada⇥a.txt⇥intranet.acme-ejemplo.cl` silencia esa URL (el valor es el
  detalle). Dan `ErrorDeUso`: regla inexistente; regla `clave-privada`; regla `marca-propia`; regla
  `termino-prohibido`; regla `pendiente`; ruta con `*`; valor `*` en `src/A.php`.
- `dominios-permitidos.txt` del árbol: con `acme-ejemplo.cl` en `<árbol>/guardia/dominios-permitidos.txt`,
  `https://intranet.acme-ejemplo.cl/x` deja de marcarse; sin ese archivo, `https://github.com/a/b` **sí** se
  marca (la lista sale del árbol examinado, no del repo de la guardia).
- `git` endurecido: en un árbol con `.git` cuyo `.git/config` trae `core.fsmonitor` apuntando a un guion que
  crea un archivo testigo fuera del árbol, tras `examinar()` el testigo **no existe**.
- `--lista`: lista con `marca de prueba` y `re:cliente-[0-9]{3}`. Marcan `termino-prohibido`: contenido
  `Marca-De_Prueba`, `MARCADEPRUEBA`, `marca.de prueba` y `cliente-042`. El detalle es `lista:<n>` con el número
  de línea correcto y **ningún** `aTexto()` contiene `prueba` ni `cliente`. No marca
  `marcas de pruebas diferentes` ni `cliente-42`.
- `--lista`, contenido que no es UTF-8: `"Se\xF1or cliente-042"` y `"\xF1 Marca-De_Prueba"` → un
  `termino-prohibido` cada uno.
- `--lista`, ruta: un archivo `docs/marca-de-prueba/a.txt` cuyo contenido es `10.0.0.5` da **dos** hallazgos
  (`termino-prohibido` en línea 0 e `ip-no-reservada` en línea 1), ambos con ruta
  `'ruta-oculta-'.substr(hash('sha256', 'docs/marca-de-prueba/a.txt'), 0, 8)`; ningún `aTexto()` contiene `prueba`.
- `--lista`, errores: una entrada `abc` en la línea 2 → `ErrorDeUso` con mensaje exacto
  `lista:2: entrada inválida`; una `re:([` en la línea 3 → `lista:3: entrada inválida`; ninguno de los dos
  mensajes contiene `abc` ni `([`. Archivo de lista inexistente → `ErrorDeUso`.
- `publicar: true` sobre un árbol con `LICENSE` oficial (el test copia el `LICENSE` del repo),
  `guardia/dominios-permitidos.txt` con `apache.org`, `NOTICE` con la marca de titular pendiente en su segunda
  línea y `CLAUDE.md`: **exactamente dos** hallazgos,
  `CLAUDE.md:0: ruta-privada: …` y `NOTICE:2: pendiente: …`. Con `LICENSE` alterado en un byte → se suma
  `LICENSE:0: licencia: …`; sin `LICENSE` → ese mismo tercero. Sin `publicar`, el árbol original da `[]`.

Test `tests/Herramientas/Guardia/BinarioTest.php` (lanza `bin/guardia-publicacion` con `Process`):
- Árbol limpio → sale 0, salida estándar vacía, error `guardia: 0 hallazgo(s)`.
- Árbol con `a.txt` de una línea `10.0.0.5` → sale 1 y la salida estándar es exactamente
  `a.txt:1: ip-no-reservada: 10.0.0.5` más un salto de línea.
- `--inventada` → 2; `--raiz=/no/existe` → 2; `--lista=/no/existe` → 2.
- **El repo pasa su propia guardia:** `bin/guardia-publicacion` en la raíz del repo → sale 0.
- `permitidos.tsv` del repo: ninguna fila con valor `*` fuera de `tests/Herramientas/Guardia/` y
  `herramientas/Guardia/`; ninguna fila para `src/`.

Verificación:
- `bash $S/verificar.sh cumplimiento-c0 2 --rojo 'vendor/bin/pest tests/Herramientas/Guardia'`
- `bash $S/verificar.sh cumplimiento-c0 2 'vendor/bin/pest --fail-on-skipped && php bin/guardia-publicacion'`

## Tarea 3 — Documentos base, licencia y titular pendiente

Crea `NOTICE`, `README.md` (reemplaza el esqueleto), `README.es.md`, `SECURITY.md`, `CONTRIBUTING.md`,
`CODE_OF_CONDUCT.md` y `CHANGELOG.md`, según §Contrato (`LICENSE` ya existe desde la Tarea 2).

Test `tests/Higiene/DocumentosTest.php` (sin aplicación):
- Existen los ocho archivos y ninguno está vacío.
- `hash_file('sha256', 'LICENSE') === 'cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30'` y
  `filesize('LICENSE') === 11358`.
- `NOTICE` es exactamente `"cumplimiento-abierto\nCopyright 2026 ".'PENDIENTE'.": razón social\n"` (escrito
  así en el test, por concatenación: el archivo del test no lleva la marca completa).
- Primer párrafo de `README.md` (ayuda local `primerParrafo(string $md): string`: el primer bloque separado por
  línea en blanco cuya primera línea no empieza con `#`, `[`, `!` ni `<`): contiene `collects evidence` y
  `does not certify compliance`. El de `README.es.md`: `reúne evidencia` y `no certifica cumplimiento`.
- `README.md` contiene `README.es.md` y viceversa. Ninguno contiene `cumple la ley`, `certified` ni
  `certificado de cumplimiento` (sin distinguir mayúsculas). Ambos contienen `vendor/bin/pest`.
- `README.md` contiene `not verified`, `advanced electronic signature` y `auditor`; `README.es.md` contiene
  `no verificado`, `firma electrónica avanzada` y `auditor`.
- `SECURITY.md` contiene `7 days` y `bounty`, y no casa `/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[a-z]{2,}/`.
- `CONTRIBUTING.md` contiene `Signed-off-by`, `git commit -s`, `https://developercertificate.org/`,
  `vendor/bin/pest`, `docker-compose.pruebas.yml`, `CUMPLIMIENTO_PRUEBAS_MOTOR`, `RFC 5737`, `RFC 3849` y
  `composer guardia`; **no** contiene `Developer's Certificate of Origin 1.1` seguido del texto (basta comprobar
  que no contiene `I have the right to submit it`).
- `CODE_OF_CONDUCT.md` no contiene `Contributor Covenant` y contiene `SECURITY.md`.
- `CHANGELOG.md` contiene `## [Unreleased]`.
- La guardia (objeto, sin `publicar`) sobre la raíz del repo → `[]`.
- Ningún test del árbol público afirma que el repo «todavía no se puede publicar»: tras C15 dejaría de ser
  cierto y rompería el CI. Esa comprobación vive en `privado/pruebas/guardia-privada.bats` (Tarea 5).

Verificación:
- `bash $S/verificar.sh cumplimiento-c0 3 --rojo 'vendor/bin/pest tests/Higiene/DocumentosTest.php'`
- `bash $S/verificar.sh cumplimiento-c0 3 'vendor/bin/pest --fail-on-skipped && php bin/guardia-publicacion'`

## Tarea 4 — Flujo de CI sin secretos, gitleaks y comprobación de DCO

Crea `.github/workflows/ci.yml`, `.gitleaks.toml` y `bin/comprobar-dco`, según §Contrato.

Test `tests/Higiene/FlujoDeCiTest.php` (sin aplicación; `Yaml::parseFile` y el texto crudo):
- `.github/workflows/` contiene exactamente un archivo, `ci.yml`.
- Las claves de `on` son exactamente `push` y `pull_request`.
- `permissions === ['contents' => 'read']` y ningún trabajo tiene la clave `permissions`.
- `concurrency.cancel-in-progress === true`.
- Los trabajos son exactamente `calidad`, `secretos` y `dco`; cada uno con `runs-on === 'ubuntu-24.04'` y
  `timeout-minutes` entero entre 1 y 20.
- Toda `uses` de todo paso casa `/^[A-Za-z0-9._-]+\/[A-Za-z0-9._\/-]+@[0-9a-f]{40}$/` y el conjunto de valores
  distintos es exactamente los dos de §Contrato.
- Todo paso con `actions/checkout` tiene `with.persist-credentials === false`.
- Ningún `run` contiene `${{`. El texto crudo no contiene `pull_request_target`, `workflow_run`, `secrets.`,
  `actions/cache`, `id-token`, `self-hosted` ni `continue-on-error`.
- La unión de los `run` de `calidad` contiene `composer validate --strict`, `vendor/bin/pint --test`,
  `vendor/bin/phpstan analyse`, `vendor/bin/pest`, `php bin/guardia-publicacion` y `composer audit`.
- La unión de los `run` de `secretos` contiene `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb`,
  `sha256sum -c` y `gitleaks git . --config .gitleaks.toml --redact`; su `checkout` tiene `fetch-depth === 0`.
- `dco`: `if` es `github.event_name == 'pull_request'`; algún paso tiene `env.BASE === '${{ github.base_ref }}'`
  y su `run` contiene `bin/comprobar-dco "origin/${BASE}..HEAD"`.
- `.gitleaks.toml`, sin líneas vacías, es exactamente las cinco líneas de §Contrato.

Test `tests/Higiene/ComprobarDcoTest.php` (crea un repo temporal con `git init -b main`, identidad
`Ana Prueba <ana@example.com>` por `-c user.name=… -c user.email=…`, y lanza `bin/comprobar-dco` con `cwd` ahí):
- Dos commits con `-s` → `main~1..main` sale 0.
- Un commit sin firma → sale 1 y la salida contiene `sin Signed-off-by: ` seguido del sha corto de ese commit.
- Un commit cuyo mensaje trae `Signed-off-by: Otra Persona <otra@example.com>` (no es el autor) → sale 1.
- `Signed-off-by` con el correo del autor en mayúsculas → sale 0.
- Autor `a.b@example.com` y firma `axb@example.com` → sale 1 (el punto no es un comodín); autor
  `a*@example.com` y firma `abc@example.com` → sale 1.
- Rango sin commits (`main..main`) → 0. Rangos `--all`, `-n1` y `main; id` → 2, sin ejecutar nada.

Verificación:
- `bash $S/verificar.sh cumplimiento-c0 4 --rojo 'vendor/bin/pest tests/Higiene/FlujoDeCiTest.php tests/Higiene/ComprobarDcoTest.php'`
- `bash $S/verificar.sh cumplimiento-c0 4 'vendor/bin/pest --fail-on-skipped && actionlint .github/workflows/ci.yml && gitleaks dir . --config .gitleaks.toml --redact --no-banner'`

## Tarea 5 — Guardia, mitad privada: lista negra, términos obligatorios y exclusión de la exportación

Crea `privado/guardia/lista-negra.txt`, `privado/guardia/obligatorios.sha256`, `privado/bin/guardia-privada`,
`.gitattributes` y `privado/LEEME.md` (qué es `privado/`, que nunca se exporta y que la lista se completa a
mano antes de C15).

Test `privado/pruebas/guardia-privada.bats` (cada caso arma su árbol y sus listas con `mktemp -d`; `setup`
define `REPO` con `git rev-parse --show-toplevel`):
- Árbol limpio, lista sintética `termino sintetico` y obligatorios vacío → sale 0.
- Árbol con `a.txt` que contiene `Termino-Sintetico` → sale 1; la salida contiene `termino-prohibido` y `lista:`,
  y **no** contiene `sintetico` (sin distinguir mayúsculas).
- Árbol con una clave privada generada en el test con `openssl genpkey -algorithm ed25519 -out "$arbol/k.pem"` y
  lista sintética que no casa → sale 1 (lo detectan `clave-privada` y gitleaks; la salida no contiene el cuerpo
  de la clave: se comprueba con la segunda línea del `.pem`).
- **gitleaks de verdad se ejecuta** (la mitad PHP no tiene regla para esto): árbol con un archivo generado en
  el test, de una sola línea: la palabra `token`, un signo igual y el prefijo `ghp_` pegado a los 36
  hexadecimales de `openssl rand -hex 18` (se arma con `printf` en el test; no va escrito en ningún archivo del
  repo), y lista sintética que no casa → sale 1, y
  `php bin/guardia-publicacion --raiz=<ese árbol>` por sí sola sale 0 (comprobado con gitleaks 8.30.1: lo marca).
- `PATH` sin gitleaks (`PATH` reducido a un directorio temporal con enlaces a `bash`, `php`, `git`, `sha256sum`,
  `tr`, `sed`, `grep`, `cat` y lo que el script use) → sale 4 y la salida contiene `falta gitleaks`.
- Obligatorios con la huella de `termino ausente` y lista que no lo trae: sin `--publicar` → la salida de error
  contiene `AVISO: la lista negra no está completa (falta la obligatoria #1)` y la salida es la del resto (0 en
  árbol limpio); con `--publicar` → **sale 3**.
- Obligatorios con la huella de `termino sintetico` y lista que trae `  Termino   Sintetico ` (mayúsculas y
  espacios de más) → cumple (normalización).
- **Lista real:** `privado/guardia/lista-negra.txt` contiene las seis entradas iniciales, una por línea;
  `privado/guardia/obligatorios.sha256` tiene exactamente las dos huellas de §Contrato.
- **El repo real aún no se puede publicar:** `privado/bin/guardia-privada --publicar` sobre el repo → **sale 3** y
  la salida contiene `falta la obligatoria #2`.
- **Qué frena la publicación además de la lista:** `php bin/guardia-publicacion --publicar` en la raíz del repo
  → sale 1; su salida contiene una línea que empieza con `NOTICE:2: pendiente:` y al menos una `ruta-privada`;
  entre las líneas que **no** empiezan con `privado/` ni `.superpowers/` hay exactamente una de regla
  `pendiente` y ninguna de regla `licencia` ni `marca-propia`.
- **Árbol exportado:** `git archive --worktree-attributes HEAD | tar -x -C "$tmp"` y, sobre `$tmp`,
  `php bin/guardia-publicacion --raiz="$tmp" --publicar` no da ninguna `ruta-privada`.
- **El repo real pasa la guardia de trabajo:** `privado/bin/guardia-privada` sobre el repo → sale 0 y la salida
  de error contiene el aviso de la obligatoria `#2`.
- Árbol con un archivo que contiene `Municipalidad de Graneros`, usando la lista real → sale 1.
- `.gitattributes`: `git -C "$REPO" archive --worktree-attributes HEAD | tar -t` no lista ninguna ruta que
  empiece con `privado/` ni con `.superpowers/`, y sí lista `README.md`.
- Opción desconocida o `<árbol>` que no es directorio → sale 2.

Verificación:
- `bash $S/verificar.sh cumplimiento-c0 5 --rojo 'bats privado/pruebas/guardia-privada.bats'`
- `bash $S/verificar.sh cumplimiento-c0 5 'bats privado/pruebas/guardia-privada.bats && vendor/bin/pest --fail-on-skipped'`

## Tarea 6 — Sala limpia: caja de construcción y comparación de similitud

Crea `privado/sala-limpia/caja.sh`, `privado/sala-limpia/montajes.conf`, `privado/sala-limpia/entorno.conf`,
`privado/sala-limpia/similitud.sh` y `privado/sala-limpia/similitud-excepciones.txt` (solo un comentario),
según §Contrato.

Test `privado/pruebas/caja.bats` (usa `bwrap` real; si `bwrap` no está, el caso **falla**, no se omite; `caja`
es `"$REPO/privado/sala-limpia/caja.sh" "$REPO" --`; los casos que necesitan otra configuración usan
`CAJA_MONTAJES` y `CAJA_ENTORNO` con archivos temporales):
- `caja pwd` imprime `$REPO`; `caja test -w "$REPO/README.md"` sale 0.
- `caja ls "$HOME/Dev"` imprime exactamente el primer componente del camino al repo, y
  `caja ls "$(dirname "$REPO")"` imprime exactamente `cumplimiento-abierto`.
- **Lista blanca del directorio personal:** todo nombre que imprime `caja ls -A "$HOME"` es `Dev`, `.local` o
  el primer componente de una entrada de `montajes.conf`; y no existen adentro `~/.ssh`, `~/.config/gh`,
  `~/.git-credentials`, `~/ai-worktrees` ni `~/ObsidianVaultEcosistema` (`caja test -e <ruta>` sale distinto de 0
  para cada una, exista o no en el host).
- `caja cat /proc/1/comm` imprime `bwrap` (espacio de procesos propio).
- `caja test -e "<valor de XDG_RUNTIME_DIR en el host>/bus"` sale distinto de 0; `caja test -S /run/docker.sock`
  y `caja test -S /var/run/docker.sock` también.
- **Entorno:** con `GH_TOKEN`, `GITHUB_TOKEN`, `COMPOSER_AUTH`, `SSH_AUTH_SOCK`, `DBUS_SESSION_BUS_ADDRESS` y
  `VARIABLE_CUALQUIERA` exportadas por el test con un valor cualquiera, `caja env` no contiene ninguna; con
  `CUMPLIMIENTO_PRUEBAS_MOTOR` exportada con valor `mariadb`, sí la contiene; con `CAJA_ENTORNO` apuntando a un
  archivo que nombra `VARIABLE_CUALQUIERA`, esa pasa; con uno que nombra `GH_TOKEN`, `caja.sh` sale 2.
- `/tmp`: un archivo creado en el `/tmp` del host no existe adentro, y uno creado adentro no existe después afuera.
- Estado del arquitecto: `caja ls "$HOME/.local/state/minimax-arquitecto"` imprime exactamente
  `cumplimiento-abierto-17af5a8697aa` cuando `$REPO` es `/home/cesar/Dev/personal/cumplimiento-abierto` (literal
  comprobado), y en general lo que da la fórmula de §Contrato con `printf '%s'` (sin salto de línea).
- **Montajes:** con un directorio creado por el test en `"$HOME/.caja-prueba-$$"` (borrado en `teardown`) y un
  `CAJA_MONTAJES` que lo lista como `ro`, adentro se lee su archivo y no se puede escribir; listado como `rw`,
  se puede; una entrada cuya ruta no existe no impide arrancar.
- **Montajes rechazados** (cada uno, solo en un `CAJA_MONTAJES` temporal, hace que `caja.sh` salga 2 y la salida
  nombre la línea): `ro ~`, `ro /`, `ro /etc/shadow`, `rw ~/Dev`, `ro ~/Dev/otro`, `ro ~/.ssh`,
  `ro ~/.ssh/config`, `ro ~/.config` (contiene a `~/.config/gh`), `ro ~/.local/state`, `ro ~/ai-worktrees/x` y
  una línea que no empieza con `ro ` ni `rw `.
- El `montajes.conf` del repo tiene exactamente las siete entradas de §Contrato y `entorno.conf` ningún nombre.
- Red y herramientas: `caja getent hosts packagist.org` sale 0; `caja php -r 'echo 1;'` imprime `1`;
  `caja git -C "$REPO" status --short` sale 0.
- `caja sh -c 'exit 7'` sale 7 (propaga el código).
- `caja.sh /tmp -- true` y `caja.sh "$HOME" -- true` salen 2.

Test `privado/pruebas/similitud.bats` (árboles sintéticos generados en el test; necesita red para `npx`):
- Árbol `nuevo/src/A.php` y referencia `ref/src/B.php` que comparten una función PHP de 30 líneas generada en
  el test (un `for` que escribe 30 sentencias distintas) → sale 1; `resumen.txt` tiene una línea que casa
  `^ref1: [1-9][0-9]* bloques compartidos` y contiene las rutas `src/A.php` y `src/B.php`.
- Mismos árboles con funciones distintas (generadas con otra semilla y otros nombres) → sale 0 y `resumen.txt`
  contiene `ref1: 0 bloques compartidos`.
- Un bloque duplicado **dentro** del árbol nuevo (dos archivos suyos iguales) y referencia distinta → sale 0
  (`--skipLocal`: solo cuenta lo compartido con la referencia).
- `src/A.php` listado en un archivo de excepciones pasado por `SIMILITUD_EXCEPCIONES` → el primer caso sale 0.
- Dos referencias, solo la segunda comparte → sale 1 y `resumen.txt` tiene `ref1: 0 bloques` y una línea que
  casa `^ref2: [1-9]`.
- Un componente `.tsx` de 30 líneas compartido entre el árbol y la referencia → sale 1.
- Árbol y referencia que solo tienen archivos `.txt` (nada comparable) → sale 0 y `ref1: 0 bloques`.
- Con un `npx` de mentira antepuesto en el `PATH` que sale 1 → `similitud.sh` sale 2.
- Sin referencias, o con un árbol inexistente → sale 2.
- `similitud-excepciones.txt` del repo no tiene ninguna línea que no sea comentario o vacía.

Verificación:
- `bash $S/verificar.sh cumplimiento-c0 6 --rojo 'bats privado/pruebas/caja.bats privado/pruebas/similitud.bats'`
- `bash $S/verificar.sh cumplimiento-c0 6 'bats privado/pruebas/caja.bats privado/pruebas/similitud.bats'`

## Tarea final

- `bash $S/verificar.sh cumplimiento-c0 final '~/bin/carga-segura cumplimiento-c0 -- bash -c "composer validate --strict && vendor/bin/pest --fail-on-skipped && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test && composer audit"'`
- `bash $S/verificar.sh cumplimiento-c0 final 'CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c0 final 'PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c0 final 'bats privado/pruebas && privado/bin/guardia-privada && actionlint .github/workflows/ci.yml'`
- `bash $S/verificar.sh cumplimiento-c0 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh cumplimiento-c0 final 'universal-pattern-detector --with-semgrep .'`
  (salida 1 = hallazgo alto: se corrige).
- PHPStan es nivel 8 (`phpstan.neon`), sin `ignoreErrors` ni línea base.
- `git ls-files -s bin privado/bin privado/sala-limpia` muestra modo `100755` en `bin/guardia-publicacion`,
  `bin/comprobar-dco`, `privado/bin/guardia-privada`, `privado/sala-limpia/caja.sh` y `privado/sala-limpia/similitud.sh`.
- `git status --short` limpio salvo lo commiteado; no quedó ningún `.env`, `*.pem` ni directorio temporal en el
  repo; `git remote` no imprime nada; la skill del arquitecto no fue tocada.
- Commits locales por tarea (`git commit --only -- <rutas>`), en español, sin atribución a IA. Sin push, sin
  remoto, sin crear nada en GitHub.

## Fuera de alcance

- Crear el repo en GitHub, agregar un remoto, hacer push, etiquetar o publicar en Packagist (C15).
- La razón social del titular, el renombrado final y cualquier cambio a `LICENSE` (C15).
- Completar la lista negra con el nombre del cliente, dominios, hostnames e IPs reales: lo hace una persona,
  fuera de cualquier modelo. El constructor no los busca ni los adivina.
- El guion que exporta el árbol público y la guardia previa al push (C15); aquí solo quedan `export-ignore`,
  `--publicar` y `guardia-privada`.
- Migraciones, modelos, bitácora, firma, API, paneles y cualquier lógica de dominio (C1 en adelante). El trabajo
  de CI con MariaDB y Postgres como servicios lo agrega C1, que es el primero con migraciones.
- `tsc`, pruebas de front, `bats` del emisor de referencia y comprobación de tipos generados (carriles que los crean).
- Correr `similitud.sh` contra las fuentes reales (lo hace el arquitecto al cerrar cada carril).
- Instalar extensiones de PHP en el sistema, usar `docker` o `sudo`, y tocar cualquier archivo fuera del repo.
- Homoglifos y ofuscación deliberada en la guardia: detecta descuidos, no a un adversario.

PLAN_LISTO
