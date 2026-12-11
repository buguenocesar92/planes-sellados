# Plan correo-fase-a (ronda 16): esqueleto, CI, diagnóstico DNS, guarda SSRF y recomendador

- **Repo:** `Hefesto-spa/hefesto-laravel-correo`, privado. Checkout en `~/Dev/personal/hefesto-laravel-correo`, rama `feature/fase-a`, que sale de `develop` `2225b37`.
- **Diseño:** `docs/superpowers/specs/2026-12-06-mail-discovery-migration-design.md`, aprobado por César el 6-dic.
- **Ronda 2:** atiende las 15 objeciones de la crítica de Opus de la ronda 1.
- **Sellado con crítica externa:** `.superpowers/minimax/correo-fase-a/critica-otra-casa.md` (Copilot cuenta 2, 2026-12-06T18:00, `CRITICA: OK` sobre esta versión del plan). Se sella con `ARQ_CRITICA_PLAN=0` según la mecánica temporal autorizada por César vía dev-8e: desde la ronda 4 la crítica la hace otra casa.
- **Ronda 16:** atiende las 4 objeciones de la ronda 15:
  1. Se verifica por número de línea que el `filter_var` va antes del chequeo de puertos y del socket, y que es la primera instrucción de `saludar`.
  2. El `Makefile` se genera con un `sed` literal y se compara contra esa misma tubería.
  3. La lista negra de red suma `imap_*`, `ftp_*`, `ldap_connect`, `SoapClient`, `mail(` y `stream_context_create`.
  4. En zona sensible, `revisar` lo aprueba una casa distinta de Anthropic y Opus solo confirma.

  **Por qué construye sonnet y no MiniMax:** lo decidió dev-8e por encargo de César el 2026-12-06 (reparto `~/Dev/reports/personal/reparto-hefesto-6dic.md`): en zona sensible construye sonnet o Codex, nunca MiniMax.
- **Ronda 15:** atiende las 4 objeciones de la ronda 14:
  1. (seguridad) `saludar` rechaza todo `$ip` que no sea una IP antes de abrir un socket, así que un nombre no puede saltarse la guarda.
  2. Se declara la desviación del DMARC organizacional.
  3. Se fija el orden de los constructores de `Precio` y `Opcion`.
  4. `confirmar` lo da una casa distinta de la que aprobó.
- **Ronda 14:** atiende las 3 objeciones de la ronda 13, validadas por dev-8e: casos de los sufijos de Zoho y de `.googlemail.com`; bordes de `fc00::/7`, `fe80::/10` y `::ffff:0:0:0/96`; `pint.json`, `LICENSE` y `phpunit.xml` salen del commit fijo de candados y se comparan.
- **Ronda 13:** atiende las 3 objeciones de la ronda 12, validadas por dev-8e: la verificación exige los tres flags literales del paso 3 de `ipPermitida` (el caso opcional `192.88.99.1` no se agrega: el arquitecto comprobó con `php -r` que **pasa** esos flags, así que no prueba el paso 3); el cierre incluye `revisar`, `confirmar` de otra casa, informe y aviso; el `.gitignore` excluye archivos de entorno y llaves.
- **Ronda 12:** atiende las 3 objeciones de la ronda 11: el DMARC ignora trozos sin `=` (un `;` final es común) con test; la verificación fija el contenido literal de `PUERTOS_PERMITIDOS` y que solo aparezca en la declaración y en el `in_array`; el doble TLS registra el timeout y los tests de la sonda esperan `'timeout' => 5`.
- **Ronda 11:** atiende las 3 objeciones de la ronda 10: el test de puertos levanta un servidor TCP real en un puerto efímero y comprueba que no recibió conexión (en el puerto 25 sin escucha el test pasaba sin la lista); el doble DNS del test de hosts inválidos tiene también las claves normalizadas, así que omitir la comparación `valor !== $host` provoca un saludo y el test falla; se comprueba la línea `test:` literal del `Makefile`. El arquitecto probó con `php -r` que `stream_socket_accept($srv, 0)` en modo no bloqueante devuelve `false` sin conexión y no `false` tras un `stream_socket_client`.
- **Ronda 10:** atiende las 6 objeciones de la ronda 9. Las copias de candados salen del commit fijo `9cff533a466eaba8bfacc007ec4559a829b04ef7` (`git rev-parse HEAD` de candados, comprobado por el arquitecto; su working tree tiene cambios ajenos sin commitear en `.githooks/pre-push`, por eso nunca se copia del working tree). Con `php -r` el arquitecto comprobó que `::7f00:1`, `::ffff:0:7f00:1` y `64:ff9b:1::a00:1` **pasan** `filter_var` con los tres flags: solo los bloquea el paso 4 (`enRangoBloqueado`), así que esos casos del dataset prueban que el paso 4 existe.
- **Ronda 9:** atiende las 8 objeciones de la ronda 8. El sha256 de `7ea85a90:tools/security/check-workflow-policy.sh` es `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003` (calculado por el arquitecto).
- **Ronda 8:** atiende las 3 objeciones de la ronda 7 (MX nulo, casos positivos de NAT64/6to4, política de workflows en el CI). El YAML con el paso nuevo se volvió a pasar por `check-workflow-policy.sh`.
- **Ronda 7:** atiende las 5 objeciones de la ronda 6.
- **`$S`:** antes de cualquier verificación, en cada shell: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Ronda 6:** atiende las 5 objeciones y las 2 observaciones de la ronda 5.
- **Docblocks:** todo docblock con más de una etiqueta (`@param`, `@return`, `@var`) se escribe **en varias líneas**, una etiqueta por línea; las versiones en una línea de este plan describen el contenido, no el formato.
- **Ronda 5:** atiende las 8 objeciones de la ronda 4. El arquitecto extrajo el YAML literal de la Tarea 1 a un repo de prueba y corrió `check-workflow-policy.sh` (de `7ea85a90`): «Política de workflows OK», rc=0.
- **Ronda 4:** atiende las 11 objeciones de la ronda 3. Los SHA de las actions los comprobó el arquitecto con `git ls-remote`: `actions/checkout` `refs/tags/v7.0.1` = `3d3c42e5…`; `shivammathur/setup-php` `refs/tags/2.40.0^{}` = `eb7c497e…` (tag anotado).
- **Ronda 3:** atiende las objeciones de la ronda 2. La objeción 14 (`--base` sin verificar) es falsa: `red-team-fuzzer --help` y `universal-pattern-detector --help` muestran `--base BASE` (comprobado por el arquitecto).
- **Roles:** zona sensible (SSRF). Construye **sonnet**, revisa **Copilot cuenta 2** (`GH_CONFIG_DIR=~/.config/gh-student2`). Se sella con `ARQ_CRITICOS=copilot,opus`.
- **Referencia:** `~/Dev/personal/hefesto-laravel-candados`. Se toma **solo** la forma de `composer.json`, `pint.json`, `phpunit.xml`, `.githooks/`, `Makefile` y `LICENSE`. Su `ci.yml` **no** cumple la política: el CI se escribe con el YAML literal de la Tarea 1.

## Datos de cliente: no

La fase A no maneja credenciales ni contenido de correos. Los tests solo usan:
- dominios de ejemplo: `example.com`, `example.org` y `.test`;
- IP públicas conocidas o de documentación.

## Diagnóstico

- El repo solo tiene `README.md` y el spec. No hay código.
- **Política de CI de dev-b6:**
  - La comprueba `tools/security/check-workflow-policy.sh`. Su copia canónica sale del repo principal del scaffold: `git -C /home/cesar/Dev/personal/hefesto-scaffold show 7ea85a90:tools/security/check-workflow-policy.sh`. Recibe la raíz del repo como `$1`.
  - En la Tarea 1, el constructor la **copia** a `tools/security/check-workflow-policy.sh` de este repo. Las verificaciones usan esa copia local, así que no dependen de un worktree efímero.
  - **Qué exige:**
    - `permissions` raíz;
    - actions fijadas por SHA de 40 caracteres;
    - `timeout-minutes` entre 1 y 60 en cada job;
    - con `pull_request`, `concurrency` raíz con `cancel-in-progress` en `true` o con la expresión de PR.
- `git -C /home/cesar/Dev/personal/hefesto-scaffold cat-file -e 7ea85a90:tools/security/check-workflow-policy.sh` sale 0 (comprobado por el arquitecto).
- **SHA de las actions:**
  - `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`, con `persist-credentials: false`;
  - `shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0`.
- `FILTER_FLAG_GLOBAL_RANGE` existe en el PHP local: `php -r 'var_dump(defined("FILTER_FLAG_GLOBAL_RANGE"));'` devuelve `true`. Está disponible desde PHP 8.2 y el paquete exige `^8.4`.

### Desviaciones declaradas respecto del spec

Este paquete provee **la lógica pura**.

0. **Regla 1 del recomendador.** El spec §3 dice «si ya usa Google o M365, no migrar». El plan agrega **Zoho**: es un destino de v1 (decisión de César en §9), así que proponerle migrar a Zoho a quien ya está en Zoho no tiene sentido.

1. **Precio y cargo.** El spec §3 los pone en `hefesto-cotizador`, con una tabla editable desde el panel. Aquí solo viven:
   - el cálculo (`CargoDeMigracion`);
   - la regla de no mostrar precios sin verificar, con `TablaDePrecios` **inyectada**.

   El cotizador construirá la tabla desde su panel y consumirá estas clases.
2. **El diagnóstico.** El spec §4.1 lo define como un *job* con un tope de 30 s. Aquí `DiagnosticoDeDominio` es síncrono y puro. Pasan a la fase B (ver `## Fuera de alcance`):
   - el job y su tope de 30 s;
   - el timeout de DNS;
   - autodiscover por el puerto 443;
   - la integración de `SondaImap` en el DTO.
3. **`SondaImap::sondear`.** Solo puede recibir hosts que salgan del DNS de un `Dominio` validado (los MX de `ResultadoDelDiagnostico::mx`), nunca un host escrito por el cliente. Así lo dice su docblock, y lo aplica el llamador de la fase B.
4. **DMARC del dominio organizacional.** Solo se consulta `_dmarc.<dominio>`. No se hace la búsqueda en el dominio organizacional de RFC 7489 §6.6.3, porque requiere la Public Suffix List: pasa a la fase B. Para un subdominio, `dmarc = null` significa «sin registro propio», no «sin política». El docblock de `$dmarc` lo dice.

## Patrones de diseño (Refactoring Guru)

- **¿Amerita un patrón?** Sí: Strategy.
- **Strategy** (https://refactoring.guru/design-patterns/strategy), para `ResolutorDns` y `ConectorTls`.
  - La implementación real usa `dns_get_record` y `stream_socket_client`.
  - Los tests usan dobles en memoria.
  - Regla de conveniencia: «usa Strategy cuando quieras usar diferentes variantes de un algoritmo dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución» y para aislar la lógica de negocio de los detalles de implementación. Así se prueba sin red.
- No hay otro patrón: el recomendador y el cargo son funciones puras.

## Fuera de alcance

- La búsqueda de DMARC en el dominio organizacional (RFC 7489 §6.6.3, Public Suffix List): fase B.
- **La fase B entera:**
  - `OrdenDeMigracion`, credenciales y OAuth;
  - imapsync, Cloudflare y la retención;
  - cualquier dependencia de `hefesto/laravel-shared`;
  - el job de diagnóstico con su tope de 30 s, el timeout de DNS y autodiscover por el 443;
  - la integración de la sonda en el DTO;
  - la lista configurable de rangos de la infraestructura propia (spec §5.4) en `GuardaDeDestino`.
- La tabla editable de precios, que va en `hefesto-cotizador`.
- Pantallas.
- Tests automatizados del camino TLS positivo, del TLS real contra un servidor y del rechazo de un certificado autofirmado: en la fase A el conector solo tiene el test de conexión fallida y las comprobaciones por grep.
- La lista negra de aislamiento de red no cubre `get_headers`, `file(`, `copy(` ni `SplFileObject`: no prueba aislamiento total.
- **Docker:** no hay `## Docker permitido`, así que no se usa.
- **`composer install`:** solo en este checkout, con `~/bin/carga-segura correo-fase-a -- composer install --no-interaction --no-progress`. El disco está al 95%: no copies `vendor/`.
- **Prohibido:** `*_OMITIR`, `SKIP_*`, `--no-verify`, `hooksPath`, `HUMAN_OVERRIDE` y `CARGA_MAX`.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El push y el PR los hace el arquitecto.
- **Commits:** uno por tarea, en español y sin atribución a IA. Haz `git add` de los archivos nuevos y después `git -c core.fsmonitor=false commit --only -- <rutas>`.
- **Si una verificación verde falla después del commit:** corrige y haz `git -c core.fsmonitor=false commit --amend --no-edit --only -- <rutas>` (la rama no está publicada); luego vuelve a correr **todas** las verificaciones verdes de esa tarea. Nunca un segundo commit por tarea.

## Tarea 1: esqueleto del paquete y CI conforme a la política

**Orden obligatorio:**

1. Escribe:
   - `composer.json`, `phpstan.neon`, `testbench.yaml` y `.gitignore`;
   - `tests/Pest.php`, `tests/TestCase.php` y `tests/Unit/PaqueteTest.php`.

   **No** crees `src/CorreoServiceProvider.php` todavía.
2. Instala las dependencias: `~/bin/carga-segura correo-fase-a -- composer install --no-interaction --no-progress`.
3. Rojo: `bash $S/verificar.sh correo-fase-a 1 --rojo './vendor/bin/pest tests/Unit/PaqueteTest.php'`. Tiene que fallar porque `CorreoServiceProvider` no existe.
4. Crea `src/CorreoServiceProvider.php`: extiende `Illuminate\Support\ServiceProvider`, con `register()` y `boot()` vacíos.
5. Crea:
   - `.githooks/pre-commit` y `.githooks/pre-push`, copiados **sin cambios** con `git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:.githooks/<nombre> > .githooks/<nombre> && chmod +x .githooks/<nombre>`;
   - `Makefile` y `CHANGELOG.md`;
   - `pint.json` y `LICENSE`, copiados sin cambios con `for f in pint.json LICENSE; do git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:$f > $f; done`;
   - `phpunit.xml` con `git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:phpunit.xml | sed 's/<testsuite name="candados">/<testsuite name="correo">/' > phpunit.xml`;
   - `.github/workflows/ci.yml`;
   - la copia de la política: `mkdir -p tools/security && git -C /home/cesar/Dev/personal/hefesto-scaffold show 7ea85a90:tools/security/check-workflow-policy.sh > tools/security/check-workflow-policy.sh && chmod +x tools/security/check-workflow-policy.sh`.
6. Commit. Después corre las verificaciones verdes.

**`composer.json`:**
- **Identidad:**
  - `name`: `hefesto/laravel-correo`;
  - `description`: `"Motor de descubrimiento, recomendación y migración de correo de Hefesto (Sección T)."`;
  - `type`: `library`; `license`: `proprietary`; `minimum-stability`: `stable`.
- **Dependencias:**
  - `require`: `php ^8.4`, `laravel/framework ^13.0`;
  - `require-dev`: `larastan/larastan ^3.0`, `laravel/pint ^1.18`, `orchestra/testbench ^11.0`, `pestphp/pest ^4.0`, `phpstan/phpstan ^2.0`.
- **Autoload:**
  - `autoload`: PSR-4 `Hefesto\Correo\` → `src/`;
  - `autoload-dev`: PSR-4 `Hefesto\Correo\Tests\` → `tests/`.
- **Laravel y plugins:**
  - `extra.laravel.providers`: `["Hefesto\\Correo\\CorreoServiceProvider"]`;
  - `config.allow-plugins.pestphp/pest-plugin`: `true`.
- **Además, y nada más:** `prefer-stable: true`, `config.sort-packages: true` y `scripts` `test`/`stan` iguales a los de candados.

**`phpstan.neon`:**
- `includes`: `vendor/larastan/larastan/extension.neon`;
- `level: 8`, `paths: [src]`;
- sin baseline.

**`pint.json` y `LICENSE`:** copias exactas del commit `9cff533a` de candados (paso 5).

**`phpunit.xml`:** el del commit `9cff533a` de candados con la testsuite renombrada a `correo` (paso 5); ningún otro cambio.

**`.gitignore`:**
- `/vendor`
- `composer.lock` (es una librería, igual que candados: **no** se commitea `composer.lock`)
- `/.superpowers/`
- `/.phpunit.cache`
- `/.phpunit.result.cache`
- `.envrc`
- `.direnv/`
- `.env`
- `.env.*`
- `!.env.example`
- `*.key`
- `*.pem`

**`testbench.yaml`**, literal:
```yaml
env:
  - CACHE_STORE=array
  - QUEUE_CONNECTION=sync
  - SESSION_DRIVER=array
```

**`tests/Pest.php`**, literal:
```php
<?php

declare(strict_types=1);

pest()->extend(Hefesto\Correo\Tests\TestCase::class)->in('Unit');
```

**`tests/TestCase.php`**, literal:
```php
<?php

declare(strict_types=1);

namespace Hefesto\Correo\Tests;

use Hefesto\Correo\CorreoServiceProvider;
use Orchestra\Testbench\TestCase as Base;

abstract class TestCase extends Base
{
    /** @return list<class-string> */
    protected function getPackageProviders($app): array
    {
        return [CorreoServiceProvider::class];
    }
}
```

**`tests/Unit/PaqueteTest.php`**, literal:
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\CorreoServiceProvider;

it('el provider es un ServiceProvider de Laravel', function (): void {
    expect(new CorreoServiceProvider(app()))->toBeInstanceOf(Illuminate\Support\ServiceProvider::class);
});

it('declara el provider para el auto-descubrimiento de Laravel', function (): void {
    $manifiesto = json_decode((string) file_get_contents(__DIR__.'/../../composer.json'), true);
    expect($manifiesto['extra']['laravel']['providers'])->toBe([CorreoServiceProvider::class]);
});
```

**`.github/workflows/ci.yml`**, literal:
```yaml
name: CI

on:
  workflow_dispatch:
  push:
    branches: [main, develop]
  pull_request:
  schedule:
    - cron: '17 6 * * 1'

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  pruebas:
    name: Pest + PHPStan + Pint + audit (PHP ${{ matrix.php }})
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    strategy:
      fail-fast: false
      matrix:
        php: ['8.4', '8.5']
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Setup PHP
        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: ${{ matrix.php }}
          coverage: none
          tools: composer:v2
          github-token: ''

      - name: Política de workflows
        run: |
          echo "dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003  tools/security/check-workflow-policy.sh" | sha256sum -c -
          bash tools/security/check-workflow-policy.sh "$GITHUB_WORKSPACE"

      - name: Instalar dependencias
        run: composer install --no-interaction --no-progress --prefer-dist

      - name: Validar composer.json
        run: composer validate --no-check-publish --strict

      - name: Pint
        run: ./vendor/bin/pint --test

      - name: PHPStan (nivel 8)
        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress

      - name: Auditoría de dependencias
        run: composer audit --format=plain

      - name: Pest
        run: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped

  ci-listo:
    name: CI listo
    if: always()
    needs: [pruebas]
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions: {}
    steps:
      - name: Todos los jobs de CI terminaron en success o skipped
        env:
          RESULTADOS: ${{ join(needs.*.result, ' ') }}
        run: |
          for r in $RESULTADOS; do
            case "$r" in
              success|skipped) ;;
              *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
            esac
          done
```

**`.githooks/`:** **prohibido modificarlos**. Si un hook necesita algo que no existe (por ejemplo, el pin local `strix-guard.sha256`, que candados no versiona), se anota en `bloqueo.md`, sin quitar líneas, y se sigue con el resto. No configures `core.hooksPath`.

**`Makefile`:** se genera con este comando literal: `git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:Makefile | sed 's/^test: ## .*/test: ## Suite del paquete de correo/' > Makefile`. No se edita a mano.

**`CHANGELOG.md`**, literal:
```markdown
# Changelog

## [Unreleased]

- Fase A: esqueleto del paquete, CI conforme a la política, diagnóstico DNS del dominio, guarda SSRF con sonda IMAP/TLS y recomendador con cálculo del cargo de migración.
```

**Pint sobre los tests literales:** el único cambio permitido a un test literal de este plan es el que haga `./vendor/bin/pint tests`.

**Verificaciones verdes**, después del commit:
- `bash $S/verificar.sh correo-fase-a 1 './vendor/bin/pest --fail-on-incomplete --fail-on-skipped && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && composer validate --no-check-publish --strict'`
- `bash $S/verificar.sh correo-fase-a 1 'cmp <(git -C /home/cesar/Dev/personal/hefesto-scaffold show 7ea85a90:tools/security/check-workflow-policy.sh) tools/security/check-workflow-policy.sh && for h in pre-commit pre-push; do cmp <(git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:.githooks/$h) .githooks/$h || exit 1; test -x .githooks/$h || exit 1; done && diff <(git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:Makefile | sed "s/^test: ## .*/test: ## Suite del paquete de correo/") Makefile && for f in pint.json LICENSE; do cmp <(git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:$f) $f || exit 1; done && diff <(git -C /home/cesar/Dev/personal/hefesto-laravel-candados show 9cff533a466eaba8bfacc007ec4559a829b04ef7:phpunit.xml | sed "s/name=\"candados\"/name=\"correo\"/") phpunit.xml && grep -qxF "test: ## Suite del paquete de correo" Makefile'`. La política, los hooks y el `Makefile` (salvo la línea `test:`) son copias exactas.
- `bash $S/verificar.sh correo-fase-a 1 'bash tools/security/check-workflow-policy.sh "$PWD" && grep -q "name: CI listo" .github/workflows/ci.yml && test "$(grep -cE "uses: [^ ]+@[0-9a-f]{40}" .github/workflows/ci.yml)" -eq 2 && ! grep -nE "uses: [^ ]+@v[0-9]" .github/workflows/ci.yml'`
- `bash $S/verificar.sh correo-fase-a 1 'composer audit --format=plain'`
- `bash $S/verificar.sh correo-fase-a 1 'test "$(git ls-remote https://github.com/actions/checkout refs/tags/v7.0.1 | cut -f1)" = 3d3c42e5aac5ba805825da76410c181273ba90b1 && test "$(git ls-remote https://github.com/shivammathur/setup-php "refs/tags/2.40.0^{}" | cut -f1)" = eb7c497e18156a6bbabfef1d3a82760b9eda3962'`

## Tarea 2: diagnóstico DNS del dominio

**Orden obligatorio:** 1) tests y dobles, sin tocar `src/`; 2) `--rojo`; 3) `src/`; 4) commit; 5) verificaciones verdes.

**Archivos:**
- `src/Dns/`: `ResolutorDns.php`, `ResolutorDnsDelSistema.php`;
- `src/Diagnostico/`: `Dominio.php`, `Proveedor.php`, `DiagnosticoDeDominio.php`, `ResultadoDelDiagnostico.php`;
- `tests/Dobles/ResolutorDnsEnMemoria.php`;
- `tests/Unit/`: `DominioTest.php`, `DiagnosticoDeDominioTest.php`, `ResolutorDnsDelSistemaTest.php`.

**Contratos exactos:**

- **`interface ResolutorDns`:**
  - `/** @return list<array{host: string, prioridad: int}> */ public function mx(string $dominio): array;`
  - `/** @return list<string> */ public function txt(string $nombre): array;`
  - `/** @return list<string> */ public function a(string $host): array;`: devuelve las IP de los registros A y AAAA.

- **`ResolutorDnsDelSistema`:**
  - llama `@dns_get_record(...)` (con `@`: dentro de Laravel el `E_WARNING` se volvería `ErrorException`) con `DNS_MX`, `DNS_TXT` y `DNS_A | DNS_AAAA`;
  - si la llamada devuelve `false`, devuelve `[]`;
  - cada método público es una sola expresión: `return self::mapearMx(@dns_get_record($dominio, DNS_MX) ?: []);`, `return self::mapearTxt(@dns_get_record($nombre, DNS_TXT) ?: []);` y `return self::mapearA(@dns_get_record($host, DNS_A | DNS_AAAA) ?: []);`;
  - el mapeo vive en tres métodos estáticos puros, que `mx`, `txt` y `a` llaman con el resultado de `dns_get_record`:
    - `/** @param array<mixed> $registros @return list<array{host: string, prioridad: int}> */ public static function mapearMx(array $registros): array`: solo `type === 'MX'`, `['host' => rtrim(strtolower($r['target']), '.'), 'prioridad' => (int) $r['pri']]`; descarta los registros cuyo host normalizado queda vacío (MX nulo, RFC 7505: `MX 0 .`);
    - `/** @param array<mixed> $registros @return list<string> */ public static function mapearTxt(array $registros): array`: solo `type === 'TXT'`, `implode('', $r['entries'] ?? [$r['txt']])`;
    - `/** @param array<mixed> $registros @return list<string> */ public static function mapearA(array $registros): array`: `type === 'A'` → `$r['ip']`, `type === 'AAAA'` → `$r['ipv6']`; los demás tipos se descartan.

- **`final class ResolutorDnsEnMemoria implements \Hefesto\Correo\Dns\ResolutorDns`** (namespace `Hefesto\Correo\Tests\Dobles`), con las firmas copiadas de la interfaz:
  - `/** @param array<string, list<array{host: string, prioridad: int}>> $mx @param array<string, list<string>> $txt @param array<string, list<string>> $a */ __construct(private array $mx, private array $txt, private array $a)`, indexados por nombre;
  - cada método devuelve `$this->X[$nombre] ?? []`.

- **`enum Proveedor: string`**, con valores literales: `Google = 'google'`, `Microsoft365 = 'microsoft365'`, `Zoho = 'zoho'`, `Otro = 'otro'`, `SinMx = 'sin_mx'`.

- **`final class Dominio`:**
  - `public readonly string $valor`, con el constructor privado y `public static function desde(string $entrada): self`.
  - **Normaliza:** aplica `trim`, pasa a minúsculas y quita **un** punto final.
  - **Lanza `InvalidArgumentException`** si se cumple cualquiera de estas condiciones:
    - el valor queda vacío o tiene más de 253 caracteres;
    - tiene menos de dos etiquetas;
    - alguna etiqueta:
      - está vacía;
      - tiene más de 63 caracteres;
      - no cumple `/^[a-z0-9-]+\z/` (con `\z`, nunca `$`: `$` acepta un `\n` final);
      - o empieza o termina con `-`;
    - es una IP (`filter_var(..., FILTER_VALIDATE_IP)`);
    - el TLD no cumple `/^(?:[a-z]{2,63}|xn--[a-z0-9-]+)\z/`;
    - el TLD es `local`, `internal`, `test`, `invalid`, `localhost`, `example`, `onion`, `arpa`, `lan`, `home`, `corp` o `intranet`.

- **`final class ResultadoDelDiagnostico`**, con propiedades `public readonly` en este orden en el constructor:
  1. `Proveedor $proveedor`;
  2. `/** @var list<array{host: string, prioridad: int}> */ array $mx`, con los hosts **normalizados** (minúsculas, sin punto final), ordenados por prioridad ascendente. Son la entrada de `SondaImap` (SNI y `peer_name`);
  3. `?string $spf`;
  4. `bool $spfMultiple`;
  5. `?string $dmarc`, con el docblock literal `/** null = sin registro en _dmarc.<dominio>; no se consultó el dominio organizacional */`;
  6. `?string $dmarcPolitica`;
  7. `/** @var list<string> */ array $dkimSelectores`, con este docblock literal: «lista vacía = no detectado entre los selectores conocidos; no significa ausencia de DKIM».

- **`DiagnosticoDeDominio::__construct(private ResolutorDns $dns)`.**
- **`DiagnosticoDeDominio::diagnosticar(Dominio $d): ResultadoDelDiagnostico`:**
  - **Proveedor**, según el MX de menor prioridad:
    - El host se pasa a minúsculas y se le quita el punto final.
    - Se compara por **sufijo con punto**:
      - `str_ends_with($h, '.google.com')` o `.googlemail.com` → `Google`;
      - `.mail.protection.outlook.com` o `.mx.microsoft` → `Microsoft365`;
      - `.zoho.com`, `.zoho.eu`, `.zoho.in`, `.zoho.com.au`, `.zoho.jp`, `.zohocloud.ca` o `.zoho.sa` → `Zoho`.
    - Antes de ordenar, filtra los MX con host normalizado vacío (vengan de cualquier `ResolutorDns`). Si no queda ninguno: proveedor `SinMx` y `mx = []`. Cualquier otro caso → `Otro`.
  - **SPF:** son los TXT del dominio que cumplen `preg_match('/^v=spf1(\s|$)/i', $t)` (RFC 7208 §4.5).
    - `spf` es el primero de ellos, o `null` si no hay.
    - `spfMultiple` es `count > 1`.
  - **DMARC:** `dmarc` es el primer TXT de `_dmarc.<dominio>` que cumple `preg_match('/^v=DMARC1\s*(;|$)/i', $t)` (RFC 7489), o `null` si no hay.
    - `dmarcPolitica`: se separa por `;`; cada etiqueta se parte por el **primer** `=`; los trozos sin `=` (vacíos o mal formados) se ignoran: nunca se desestructura sin comprobar que hay dos partes; coincide la etiqueta con `strtolower(trim($nombre)) === 'p'`; el valor es `strtolower(trim($valor))`. `sp` y `pct` no coinciden porque se compara el nombre completo por igualdad. Si no hay etiqueta `p`, `null`.
    - Nunca se toma `sp=` ni `pct=`.
  - **DKIM:** prueba en orden los selectores `google`, `selector1`, `selector2`, `zmail` y `default`, en `<selector>._domainkey.<dominio>`. Un selector se incluye si alguno de sus TXT cumple `preg_match('/(^|;)\s*(v=DKIM1\b|p=)/i', $t)` (RFC 6376: acepta `v=dkim1` y `k=rsa;p=…` sin espacio).

**`tests/Unit/DiagnosticoDeDominioTest.php`**, completo:
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Diagnostico\DiagnosticoDeDominio;
use Hefesto\Correo\Diagnostico\Dominio;
use Hefesto\Correo\Diagnostico\Proveedor;
use Hefesto\Correo\Diagnostico\ResultadoDelDiagnostico;
use Hefesto\Correo\Tests\Dobles\ResolutorDnsEnMemoria;

function correoDiagnostico(array $mx, array $txt): ResultadoDelDiagnostico
{
    return (new DiagnosticoDeDominio(new ResolutorDnsEnMemoria($mx, $txt, [])))->diagnosticar(Dominio::desde('example.com'));
}

it('detecta el proveedor por el MX de menor prioridad', function (array $mx, Proveedor $esperado): void {
    expect(correoDiagnostico(['example.com' => $mx], [])->proveedor)->toBe($esperado);
})->with([
    'google' => [[['host' => 'aspmx.l.google.com', 'prioridad' => 1]], Proveedor::Google],
    'microsoft' => [[['host' => 'example-com.mail.protection.outlook.com', 'prioridad' => 0]], Proveedor::Microsoft365],
    'microsoft dnssec' => [[['host' => 'example-com.a-v1.mx.microsoft', 'prioridad' => 0]], Proveedor::Microsoft365],
    'zoho australia' => [[['host' => 'mx.zoho.com.au', 'prioridad' => 10]], Proveedor::Zoho],
    'zoho' => [[['host' => 'mx.zoho.com', 'prioridad' => 10]], Proveedor::Zoho],
    'otro' => [[['host' => 'mail.example.com', 'prioridad' => 0]], Proveedor::Otro],
    'menor prioridad manda' => [[['host' => 'mx2.zoho.com', 'prioridad' => 20], ['host' => 'aspmx.l.google.com', 'prioridad' => 1]], Proveedor::Google],
    'sin mx' => [[], Proveedor::SinMx],
    'mx nulo' => [[['host' => '', 'prioridad' => 0]], Proveedor::SinMx],
    'contiene pero no termina' => [[['host' => 'google.com.atacante.test', 'prioridad' => 1]], Proveedor::Otro],
    'sufijo falso' => [[['host' => 'mx.notgoogle.com', 'prioridad' => 1]], Proveedor::Otro],
    'googlemail' => [[['host' => 'alt1.gmail-smtp-in.l.googlemail.com', 'prioridad' => 5]], Proveedor::Google],
    'zoho eu' => [[['host' => 'mx.zoho.eu', 'prioridad' => 10]], Proveedor::Zoho],
    'zoho in' => [[['host' => 'mx.zoho.in', 'prioridad' => 10]], Proveedor::Zoho],
    'zoho jp' => [[['host' => 'mx.zoho.jp', 'prioridad' => 10]], Proveedor::Zoho],
    'zoho ca' => [[['host' => 'mx.zohocloud.ca', 'prioridad' => 10]], Proveedor::Zoho],
    'zoho sa' => [[['host' => 'mx.zoho.sa', 'prioridad' => 10]], Proveedor::Zoho],
    'sufijo falso zoho' => [[['host' => 'mx.notzoho.eu', 'prioridad' => 10]], Proveedor::Otro],
    'mayúsculas y punto final' => [[['host' => 'ASPMX.L.GOOGLE.COM.', 'prioridad' => 1]], Proveedor::Google],
]);

it('devuelve los MX ordenados por prioridad', function (): void {
    $r = correoDiagnostico(['example.com' => [['host' => 'b.example.com', 'prioridad' => 20], ['host' => 'a.example.com', 'prioridad' => 5]]], []);
    expect(array_column($r->mx, 'prioridad'))->toBe([5, 20]);
});

it('un MX nulo deja la lista de MX vacía', function (): void {
    expect(correoDiagnostico(['example.com' => [['host' => '', 'prioridad' => 0]]], [])->mx)->toBe([]);
});

it('guarda los MX normalizados', function (): void {
    $r = correoDiagnostico(['example.com' => [['host' => 'ASPMX.L.GOOGLE.COM.', 'prioridad' => 1]]], []);
    expect($r->mx)->toBe([['host' => 'aspmx.l.google.com', 'prioridad' => 1]]);
});

it('fija los valores de los enums', function (): void {
    expect(array_map(fn ($c) => $c->value, Proveedor::cases()))->toBe(['google', 'microsoft365', 'zoho', 'otro', 'sin_mx']);
});

it('lee SPF, DMARC y los selectores DKIM conocidos', function (): void {
    $r = correoDiagnostico(
        ['example.com' => [['host' => 'aspmx.l.google.com', 'prioridad' => 1]]],
        [
            'example.com' => ['v=spf1 include:_spf.google.com ~all', 'otro=texto'],
            '_dmarc.example.com' => ['v=DMARC1; p=quarantine; rua=mailto:x@example.com'],
            'google._domainkey.example.com' => ['v=DKIM1; k=rsa; p=MIIB'],
            'selector1._domainkey.example.com' => ['v=DKIM1; k=rsa'],
            'selector2._domainkey.example.com' => ['k=rsa;p=MIIB'],
            'zmail._domainkey.example.com' => ['p=MIIB'],
            'default._domainkey.example.com' => ['k=rsa; p=MIIB'],
        ],
    );
    expect($r->spf)->toBe('v=spf1 include:_spf.google.com ~all')
        ->and($r->spfMultiple)->toBeFalse()
        ->and($r->dmarc)->toBe('v=DMARC1; p=quarantine; rua=mailto:x@example.com')
        ->and($r->dmarcPolitica)->toBe('quarantine')
        ->and($r->dkimSelectores)->toBe(['google', 'selector1', 'selector2', 'zmail', 'default']);
});

it('compara SPF y DMARC sin distinguir mayúsculas y normaliza la política', function (): void {
    $r = correoDiagnostico([], ['example.com' => ['V=SPF1 -all'], '_dmarc.example.com' => ['v=dmarc1; P=Reject']]);
    expect($r->spf)->toBe('V=SPF1 -all')->and($r->dmarcPolitica)->toBe('reject');
});

it('rechaza versiones de SPF y DMARC que solo empiezan igual', function (): void {
    $r = correoDiagnostico([], ['example.com' => ['v=spf10 -all'], '_dmarc.example.com' => ['v=DMARC10; p=reject']]);
    expect($r->spf)->toBeNull()->and($r->dmarc)->toBeNull()->and($r->dmarcPolitica)->toBeNull();
});

it('tolera punto y coma final y etiquetas sin igual en DMARC', function (): void {
    $r = correoDiagnostico([], ['_dmarc.example.com' => ['v=DMARC1; p=none;']]);
    expect($r->dmarcPolitica)->toBe('none');
    $r = correoDiagnostico([], ['_dmarc.example.com' => ['v=DMARC1; basura; ; p=reject']]);
    expect($r->dmarcPolitica)->toBe('reject');
});

it('no toma como DKIM un TXT que no lo es', function (): void {
    $r = correoDiagnostico([], ['google._domainkey.example.com' => ['v=spf1 -all'], 'zmail._domainkey.example.com' => ['sp=none']]);
    expect($r->dkimSelectores)->toBe([]);
});

it('toma la etiqueta p y no sp ni pct', function (): void {
    $r = correoDiagnostico([], ['_dmarc.example.com' => ['v=DMARC1; sp=none; pct=50; p=reject']]);
    expect($r->dmarcPolitica)->toBe('reject');
});

it('marca SPF múltiple y reporta ausencias como null', function (): void {
    $r = correoDiagnostico([], ['example.com' => ['v=spf1 -all', 'v=spf1 ~all']]);
    expect($r->spfMultiple)->toBeTrue()
        ->and($r->dmarc)->toBeNull()
        ->and($r->dmarcPolitica)->toBeNull()
        ->and($r->dkimSelectores)->toBe([]);
});
```

**`tests/Unit/DominioTest.php`**, completo:
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Diagnostico\Dominio;

it('normaliza un dominio válido', function (): void {
    expect(Dominio::desde('  Empresa.Example.COM. ')->valor)->toBe('empresa.example.com');
});

it('acepta etiquetas con guion interno y el largo máximo', function (): void {
    expect(Dominio::desde('mi-empresa.example.com')->valor)->toBe('mi-empresa.example.com')
        ->and(Dominio::desde(str_repeat('a.', 125).'com')->valor)->toHaveLength(253)
        ->and(Dominio::desde('ejemplo.xn--p1ai')->valor)->toBe('ejemplo.xn--p1ai');
});

it('rechaza lo que no es un dominio público', function (string $entrada): void {
    Dominio::desde($entrada);
})->throws(InvalidArgumentException::class)->with([
    'ip v4' => ['192.168.1.10'],
    'ip v6' => ['::1'],
    'con puerto' => ['example.com:993'],
    'una etiqueta' => ['localhost'],
    'tld local' => ['servidor.local'],
    'tld internal' => ['api.internal'],
    'tld test' => ['algo.test'],
    'tld invalid' => ['x.invalid'],
    'tld localhost' => ['a.localhost'],
    'etiqueta vacía' => ['a..example.com'],
    'caracter raro' => ['ex_ample.com'],
    'con esquema' => ['https://example.com'],
    'idn sin convertir' => ['ñandú.cl'],
    'vacío' => [''],
    'etiqueta larga' => [str_repeat('a', 64).'.com'],
    'más de 253' => [str_repeat('a.', 127).'com'],
    'guion al inicio' => ['-a.example.com'],
    'guion al final' => ['a-.example.com'],
    'tld example' => ['a.example'],
    'tld onion' => ['x.onion'],
    'tld arpa' => ['1.0.0.10.in-addr.arpa'],
    'tld corp' => ['srv.corp'],
    'salto de línea en etiqueta' => ["a\n.example.com"],
    'salto de línea en tld' => ["example.com\n.org"],
    'tld lan' => ['srv.lan'],
    'tld home' => ['nas.home'],
    'tld intranet' => ['wiki.intranet'],
    'tld numérico' => ['a.123'],
    'dos puntos finales' => ['example.com..'],
]);
```

**`tests/Unit/ResolutorDnsDelSistemaTest.php`**, completo (no depende de internet: `.invalid` nunca resuelve):
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Dns\ResolutorDnsDelSistema;

it('devuelve listas vacías sin lanzar cuando el nombre no resuelve', function (): void {
    $r = new ResolutorDnsDelSistema();
    expect($r->mx('nada.invalid'))->toBe([])
        ->and($r->txt('nada.invalid'))->toBe([])
        ->and($r->a('nada.invalid'))->toBe([]);
});

it('descarta el MX nulo', function (): void {
    expect(ResolutorDnsDelSistema::mapearMx([['type' => 'MX', 'target' => '.', 'pri' => '0']]))->toBe([]);
});

it('mapea MX normalizando el host y descarta otros tipos', function (): void {
    expect(ResolutorDnsDelSistema::mapearMx([
        ['type' => 'MX', 'target' => 'Mail.Example.COM.', 'pri' => '10'],
        ['type' => 'CNAME', 'target' => 'otro.example.com'],
    ]))->toBe([['host' => 'mail.example.com', 'prioridad' => 10]]);
});

it('une los trozos de un TXT y descarta otros tipos', function (): void {
    expect(ResolutorDnsDelSistema::mapearTxt([
        ['type' => 'TXT', 'txt' => 'v=spf1 a', 'entries' => ['v=spf1 ', 'include:x.example.com ~all']],
        ['type' => 'MX', 'target' => 'mx.example.com', 'pri' => 1],
    ]))->toBe(['v=spf1 include:x.example.com ~all']);
});

it('mapea A y AAAA y descarta otros tipos', function (): void {
    expect(ResolutorDnsDelSistema::mapearA([
        ['type' => 'A', 'ip' => '8.8.8.8'],
        ['type' => 'AAAA', 'ipv6' => '2606:4700:4700::1111'],
        ['type' => 'CNAME', 'target' => 'x.example.com'],
    ]))->toBe(['8.8.8.8', '2606:4700:4700::1111']);
});
```

**Verificación:**
- **Rojo:** `bash $S/verificar.sh correo-fase-a 2 --rojo './vendor/bin/pest tests/Unit/DiagnosticoDeDominioTest.php tests/Unit/DominioTest.php tests/Unit/ResolutorDnsDelSistemaTest.php'`
- **Verde:** `bash $S/verificar.sh correo-fase-a 2 './vendor/bin/pest --fail-on-incomplete --fail-on-skipped && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- **Verde (contrato):** `bash $S/verificar.sh correo-fase-a 2 'R=src/Dns/ResolutorDnsDelSistema.php; test "$(grep -c "@dns_get_record" $R)" -ge 3 && grep -q "DNS_MX" $R && grep -q "DNS_TXT" $R && grep -qE "DNS_A ?\| ?DNS_AAAA" $R && grep -q "no detectado" src/Diagnostico/ResultadoDelDiagnostico.php && grep -q "dominio organizacional" src/Diagnostico/ResultadoDelDiagnostico.php && grep -qE "(self|static)::mapearMx\(" $R && grep -qE "(self|static)::mapearTxt\(" $R && grep -qE "(self|static)::mapearA\(" $R'`

## Tarea 3: guarda SSRF y sonda IMAP/TLS (§5.4)

**Orden obligatorio:** 1) tests y dobles, sin tocar `src/`; 2) `--rojo`; 3) `src/`; 4) commit; 5) verificaciones verdes.

**Archivos:**
- `src/Red/`: `GuardaDeDestino.php`, `ConectorTls.php`, `ConectorTlsDelSistema.php`;
- `src/Diagnostico/SondaImap.php`;
- `tests/Dobles/ConectorTlsEnMemoria.php`;
- `tests/Unit/`: `GuardaDeDestinoTest.php`, `SondaImapTest.php`, `ConectorTlsDelSistemaTest.php`.

**Contratos exactos:**

- **`GuardaDeDestino::ipPermitida(string $ip): bool`**, en este orden:
  1. Si `filter_var($ip, FILTER_VALIDATE_IP)` falla → `false`.
  2. **IPv6 que lleva una IPv4 adentro:** se extrae la v4 con `inet_pton` y operaciones sobre bytes, y se devuelve `ipPermitida(v4)`. Así `::ffff:8.8.8.8` se permite y `::ffff:127.0.0.1` se bloquea. Los casos:
     - mapeada `::ffff:0:0/96`, en cualquier notación, incluida `::ffff:7f00:1`;
     - NAT64 `64:ff9b::/96`;
     - 6to4 `2002::/16`, cuya v4 son los bits 16 a 47.
  3. Si no pasa `filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE | FILTER_FLAG_GLOBAL_RANGE)` → `false`.
  4. **Bloqueo explícito por CIDR**: `ipPermitida` devuelve `false` si `public static function enRangoBloqueado(string $ip): bool` es `true`. `enRangoBloqueado` compara con `inet_pton` contra esta lista, aunque el flag ya cubra esos rangos, y devuelve `false` para texto que no sea IP:
     - **v4:** `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.0.0.0/24`, `192.0.2.0/24`, `192.168.0.0/16`, `198.18.0.0/15`, `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4` y `240.0.0.0/4`;
     - **v6:** `::/96` (incluye `::` y `::1`, y las IPv4-compatibles como `::7f00:1`), `fc00::/7`, `fe80::/10`, `ff00::/8`, `2001:db8::/32`, `::ffff:0:0:0/96` (IPv4-translated, RFC 2765), `2001::/23` (incluye Teredo `2001::/32`), `64:ff9b:1::/48` y `100::/64`.
  5. Si pasó todo → `true`.

- **`interface ConectorTls`:** `public function saludar(string $ip, int $puerto, string $sni, int $timeoutSegundos): ?string;`

- **`ConectorTlsDelSistema`**: la **primera** instrucción de `saludar` (entre la firma y ese `if` solo puede haber la línea `{`) es, literal, `if (filter_var($ip, FILTER_VALIDATE_IP) === false) { return null; }` (un nombre de host nunca llega a `stream_socket_client`, que lo resolvería por su cuenta y anularía la guarda y la defensa contra DNS rebinding); tiene `private const PUERTOS_PERMITIDOS = [993, 443];` (spec §5.4) y, si `! in_array($puerto, self::PUERTOS_PERMITIDOS, true)` (esa expresión literal), `saludar` devuelve `null` sin abrir socket. (Las únicas clases con efecto de red son `ResolutorDnsDelSistema` y `ConectorTlsDelSistema`). Su docblock dice literalmente: «Nunca se llama sin pasar antes por `GuardaDeDestino::ipPermitida` y con un puerto fijo de la clase llamadora». La variable del contexto se llama `$contexto`:
  - `$destino = filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV6) !== false ? '['.$ip.']' : $ip;`
  - `stream_socket_client('tls://'.$destino.':'.$puerto, $errno, $errstr, $timeoutSegundos, STREAM_CLIENT_CONNECT, $contexto)`, con este contexto, literal:
    ```php
    stream_context_create(['ssl' => [
        'verify_peer' => true,
        'verify_peer_name' => true,
        'peer_name' => $sni,
        'SNI_enabled' => true,
        'allow_self_signed' => false,
        'crypto_method' => STREAM_CRYPTO_METHOD_TLSv1_2_CLIENT | STREAM_CRYPTO_METHOD_TLSv1_3_CLIENT,
    ]]);
    ```
  - La llamada es `@stream_socket_client(...)` (con `@`, por la misma razón que `dns_get_record`). Si la conexión falla → `null`.
  - Si conecta:
    0. `stream_set_timeout($s, $timeoutSegundos);` (tope de lectura; el tope total de la operación lo pone el job de la fase B, y así lo dice el docblock).
    1. `$v = stream_get_meta_data($s)['crypto']['protocol'] ?? null;`
    2. `fclose($s)`.
    3. Devuelve `is_string($v) ? $v : null`.
  - No envía comandos IMAP.

- **`final class ConectorTlsEnMemoria implements \Hefesto\Correo\Red\ConectorTls`** (`tests/Dobles`), con la firma copiada de la interfaz:
  - `/** @param array<string, string> $versionesPorIp */ __construct(private array $versionesPorIp)`;
  - `public array $llamadas = []`;
  - `saludar` agrega `['ip' => $ip, 'puerto' => $puerto, 'sni' => $sni, 'timeout' => $timeoutSegundos]` a `$llamadas` y devuelve `$this->versionesPorIp[$ip] ?? null`.

- **`SondaImap`:**
  - Constructor `(ResolutorDns $dns, ConectorTls $conector, GuardaDeDestino $guarda)`.
  - `public function sondear(string $host): ?string`:
    0. Si `$host === ''`, o si `Dominio::desde($host)` lanza `InvalidArgumentException`, o si `Dominio::desde($host)->valor !== $host` (no acepta mayúsculas, espacios ni saltos de línea que `trim` quitaría) → `null`, sin resolver ni conectar.
    1. Resuelve `$dns->a($host)`.
    2. Si no hay IP → `null`.
    3. Si **alguna** IP no está permitida → `null`, sin conectar.
    4. Si no, `saludar($ips[0], 993, $host, 5)`: conecta a la IP y no al nombre, contra el DNS rebinding.
  - El puerto `993` y el timeout `5` son constantes privadas de la clase (`private const PUERTO = 993;` y `private const TIMEOUT_SEGUNDOS = 5;`).
  - El docblock de la clase dice que `$host` solo puede venir de los MX de un `Dominio` validado.

**`tests/Unit/GuardaDeDestinoTest.php`**, completo:
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Red\GuardaDeDestino;

it('permite IP públicas', function (string $ip): void {
    expect((new GuardaDeDestino())->ipPermitida($ip))->toBeTrue();
})->with(['8.8.8.8', '1.1.1.1', '2606:4700:4700::1111', '::ffff:8.8.8.8', '64:ff9b::808:808', '2002:808:808::1']);

it('bloquea IP internas, reservadas, encapsuladas o mal formadas', function (string $ip): void {
    expect((new GuardaDeDestino())->ipPermitida($ip))->toBeFalse();
})->with([
    '10.0.0.1', '172.16.5.4', '192.168.0.1', '127.0.0.1', '169.254.169.254', '100.64.0.1',
    '0.0.0.0', '224.0.0.1', '192.0.2.10', '198.51.100.1', '203.0.113.9', '255.255.255.255', '198.18.0.1',
    '::1', '::', 'fe80::1', 'fc00::1', 'fd12:3456::1', 'ff02::1', '2001:db8::1',
    '::ffff:127.0.0.1', '::ffff:10.0.0.1', '::ffff:7f00:1', '64:ff9b::a00:1', '2002:a00:1::1', '2002:a00:1::808:808', '::ffff:a00:1',
    '::7f00:1', '2001:0:4136:e378:8000:63bf:3fff:fdd2', '64:ff9b:1::a00:1', '::ffff:0:7f00:1',
    'example.com', '', '999.1.1.1',
]);

it('enRangoBloqueado respeta los bordes de cada CIDR', function (string $ip, bool $esperado): void {
    expect(GuardaDeDestino::enRangoBloqueado($ip))->toBe($esperado);
})->with([
    ['100.63.255.255', false], ['100.64.0.0', true], ['100.127.255.255', true], ['100.128.0.0', false],
    ['172.15.255.255', false], ['172.16.0.0', true], ['172.31.255.255', true], ['172.32.0.0', false],
    ['198.17.255.255', false], ['198.18.0.0', true], ['198.19.255.255', true], ['198.20.0.0', false],
    ['223.255.255.255', false], ['224.0.0.0', true],
    ['fbff:ffff::1', false], ['fc00::', true], ['fe80::', true], ['fec0::', false],
    ['fd12:3456::1', true], ['fdff:ffff:ffff:ffff:ffff:ffff:ffff:ffff', true], ['fe00::', false], ['fe7f:ffff::1', false],
    ['::ffff:0:ffff:ffff', true], ['::ffff:1:0:0', false],
    ['2001:db7:ffff::1', false], ['2001:db8::', true], ['2001:200::', false], ['2001:1ff::1', true],
    ['::ffff:ffff', true], ['::1:0:0', false],
    ['0.255.255.255', true], ['1.0.0.0', false], ['9.255.255.255', false], ['10.255.255.255', true], ['11.0.0.0', false],
    ['126.255.255.255', false], ['127.255.255.255', true], ['128.0.0.0', false],
    ['169.253.255.255', false], ['169.254.255.255', true], ['169.255.0.0', false],
    ['192.0.0.255', true], ['192.0.1.0', false], ['192.0.2.255', true], ['192.0.3.0', false],
    ['192.167.255.255', false], ['192.168.255.255', true], ['192.169.0.0', false],
    ['198.51.100.255', true], ['198.51.101.0', false], ['203.0.113.255', true], ['203.0.114.0', false],
    ['239.255.255.255', true], ['255.255.255.255', true],
    ['feff:ffff::1', false], ['ff00::', true], ['febf:ffff::1', true],
    ['2001:db8:ffff:ffff::1', true], ['2001:db9::', false],
    ['::ffff:0:0:0', true], ['::fffe:0:0:0', false],
    ['64:ff9b:1::', true], ['64:ff9b:1:ffff::1', true], ['64:ff9b:2::', false],
    ['100::1', true], ['100:0:0:1::', false],
    ['8.8.8.8', false], ['no-es-ip', false],
]);
```

**`tests/Unit/SondaImapTest.php`**, completo:
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Diagnostico\SondaImap;
use Hefesto\Correo\Red\GuardaDeDestino;
use Hefesto\Correo\Tests\Dobles\ConectorTlsEnMemoria;
use Hefesto\Correo\Tests\Dobles\ResolutorDnsEnMemoria;

it('saluda por TLS a la IP pública resuelta, en el puerto 993, con SNI del host', function (): void {
    $conector = new ConectorTlsEnMemoria(['8.8.4.4' => 'TLSv1.3']);
    $sonda = new SondaImap(new ResolutorDnsEnMemoria([], [], ['imap.example.com' => ['8.8.4.4']]), $conector, new GuardaDeDestino());
    expect($sonda->sondear('imap.example.com'))->toBe('TLSv1.3')
        ->and($conector->llamadas)->toBe([['ip' => '8.8.4.4', 'puerto' => 993, 'sni' => 'imap.example.com', 'timeout' => 5]]);
});

it('no conecta si alguna IP resuelta es interna', function (): void {
    $conector = new ConectorTlsEnMemoria(['8.8.4.4' => 'TLSv1.3', '10.0.0.5' => 'TLSv1.3']);
    $sonda = new SondaImap(new ResolutorDnsEnMemoria([], [], ['imap.example.com' => ['8.8.4.4', '10.0.0.5']]), $conector, new GuardaDeDestino());
    expect($sonda->sondear('imap.example.com'))->toBeNull()
        ->and($conector->llamadas)->toBe([]);
});

it('no resuelve ni conecta con un host vacío', function (): void {
    $conector = new ConectorTlsEnMemoria(['8.8.4.4' => 'TLSv1.3']);
    $sonda = new SondaImap(new ResolutorDnsEnMemoria([], [], ['' => ['8.8.4.4']]), $conector, new GuardaDeDestino());
    expect($sonda->sondear(''))->toBeNull()->and($conector->llamadas)->toBe([]);
});

it('no resuelve ni conecta con un host que no es nombre DNS público', function (string $h): void {
    $conector = new ConectorTlsEnMemoria(['8.8.4.4' => 'TLSv1.3']);
    $sonda = new SondaImap(new ResolutorDnsEnMemoria([], [], [$h => ['8.8.4.4'], 'mx.example.com' => ['8.8.4.4'], 'imap.internal' => ['8.8.4.4']]), $conector, new GuardaDeDestino());
    expect($sonda->sondear($h))->toBeNull()->and($conector->llamadas)->toBe([]);
})->with(['imap.internal', 'mx.example.com:25', '8.8.4.4', "mx.example.com\n", 'MX.Example.com']);

it('devuelve null si el host no resuelve o el saludo falla', function (): void {
    $conector = new ConectorTlsEnMemoria([]);
    $sonda = new SondaImap(new ResolutorDnsEnMemoria([], [], ['imap.example.com' => ['8.8.4.4']]), $conector, new GuardaDeDestino());
    expect($sonda->sondear('imap.example.com'))->toBeNull()
        ->and($sonda->sondear('nada.example.com'))->toBeNull()
        ->and($conector->llamadas)->toHaveCount(1);
});

it('con varias IP públicas conecta una sola vez, a la primera', function (): void {
    $conector = new ConectorTlsEnMemoria(['8.8.4.4' => 'TLSv1.3', '2606:4700:4700::1111' => 'TLSv1.3']);
    $sonda = new SondaImap(new ResolutorDnsEnMemoria([], [], ['imap.example.com' => ['8.8.4.4', '2606:4700:4700::1111']]), $conector, new GuardaDeDestino());
    expect($sonda->sondear('imap.example.com'))->toBe('TLSv1.3')
        ->and($conector->llamadas)->toBe([['ip' => '8.8.4.4', 'puerto' => 993, 'sni' => 'imap.example.com', 'timeout' => 5]]);
});

it('no conecta si la segunda IP es una v4 interna mapeada en v6', function (): void {
    $conector = new ConectorTlsEnMemoria(['2606:4700:4700::1111' => 'TLSv1.3']);
    $sonda = new SondaImap(new ResolutorDnsEnMemoria([], [], ['imap.example.com' => ['2606:4700:4700::1111', '::ffff:10.0.0.1']]), $conector, new GuardaDeDestino());
    expect($sonda->sondear('imap.example.com'))->toBeNull()->and($conector->llamadas)->toBe([]);
});
```


**`tests/Unit/ConectorTlsDelSistemaTest.php`**, completo (solo loopback, sin internet):
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Red\ConectorTlsDelSistema;

it('rechaza puertos fuera de 993 y 443 sin abrir socket', function (): void {
    $srv = stream_socket_server('tcp://127.0.0.1:0', $codigo, $mensaje);
    expect($srv)->not->toBeFalse();
    $nombre = (string) stream_socket_get_name($srv, false);
    $puerto = (int) substr($nombre, (int) strrpos($nombre, ':') + 1);
    expect($puerto)->toBeGreaterThan(0)
        ->and((new ConectorTlsDelSistema())->saludar('127.0.0.1', $puerto, 'localhost', 1))->toBeNull();
    stream_set_blocking($srv, false);
    expect(@stream_socket_accept($srv, 0))->toBeFalse();
    fclose($srv);
});

it('devuelve null sin lanzar cuando la conexión falla, en v4 y v6', function (string $ip): void {
    expect((new ConectorTlsDelSistema())->saludar($ip, 993, 'localhost', 1))->toBeNull();
})->with(['127.0.0.1', '::1']);
```

**Verificación:**
- **Rojo:** `bash $S/verificar.sh correo-fase-a 3 --rojo './vendor/bin/pest tests/Unit/GuardaDeDestinoTest.php tests/Unit/SondaImapTest.php tests/Unit/ConectorTlsDelSistemaTest.php'`
- **Verde (tests y análisis):** `bash $S/verificar.sh correo-fase-a 3 './vendor/bin/pest --fail-on-incomplete --fail-on-skipped && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- **Verde (verificación TLS en el código):** `bash $S/verificar.sh correo-fase-a 3 'F=src/Red/ConectorTlsDelSistema.php; grep -qF "'"'"'verify_peer'"'"' => true" $F && grep -qF "'"'"'verify_peer_name'"'"' => true" $F && grep -qF "'"'"'peer_name'"'"' => \$sni" $F && grep -qF "'"'"'allow_self_signed'"'"' => false" $F && grep -qF "STREAM_CRYPTO_METHOD_TLSv1_2_CLIENT | STREAM_CRYPTO_METHOD_TLSv1_3_CLIENT" $F && ! grep -rnE "verify_peer(_name)?'"'"' => (false|0)|allow_self_signed'"'"' => (true|1)" src && grep -qF "'"'"'tls://'"'"'" $F && grep -q "STREAM_CLIENT_CONNECT, \$contexto" $F && grep -q "stream_get_meta_data" $F && grep -q "fclose" $F && grep -q "stream_set_timeout" $F && grep -qF "FILTER_FLAG_IPV6" $F && grep -qF "'"'"'['"'"'.\$ip.'"'"']'"'"'" $F'`
- **Verde (supresión de warning):** `bash $S/verificar.sh correo-fase-a 3 'grep -q "@stream_socket_client" src/Red/ConectorTlsDelSistema.php'`
- **Verde (paso 4 cableado y puertos):** `bash $S/verificar.sh correo-fase-a 3 'grep -qE "(self|static)::enRangoBloqueado\(" src/Red/GuardaDeDestino.php && grep -qF "in_array(\$puerto, self::PUERTOS_PERMITIDOS, true)" src/Red/ConectorTlsDelSistema.php && grep -qF "filter_var(\$ip, FILTER_VALIDATE_IP) === false" src/Red/ConectorTlsDelSistema.php && grep -qF "FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE | FILTER_FLAG_GLOBAL_RANGE" src/Red/GuardaDeDestino.php && grep -qxE "\s*private const PUERTOS_PERMITIDOS = \[993, 443\];" src/Red/ConectorTlsDelSistema.php && test "$(grep -c "PUERTOS_PERMITIDOS" src/Red/ConectorTlsDelSistema.php)" -eq 2 && grep -qxE "\s*private const PUERTO = 993;" src/Diagnostico/SondaImap.php && grep -qxE "\s*private const TIMEOUT_SEGUNDOS = 5;" src/Diagnostico/SondaImap.php'`
- **Verde (orden del rechazo de nombres):** `bash $S/verificar.sh correo-fase-a 3 'F=src/Red/ConectorTlsDelSistema.php; a=$(grep -nF "filter_var(\$ip, FILTER_VALIDATE_IP) === false" $F | head -1 | cut -d: -f1); b=$(grep -nF "in_array(\$puerto, self::PUERTOS_PERMITIDOS, true)" $F | head -1 | cut -d: -f1); c=$(grep -n "@stream_socket_client" $F | head -1 | cut -d: -f1); d=$(grep -n "function saludar" $F | head -1 | cut -d: -f1); test -n "$a" -a -n "$b" -a -n "$c" -a -n "$d" && test "$d" -lt "$a" -a "$a" -lt "$b" -a "$b" -lt "$c" && test "$(grep -c "@stream_socket_client" $F)" -eq 1 && test -z "$(sed -n "$((d+1)),$((a-1))p" $F | grep -vxE "\s*\{?\s*")"'`

## Tarea 4: recomendador y cálculo del cargo

**Orden obligatorio:** 1) tests y dobles, sin tocar `src/`; 2) `--rojo`; 3) `src/`; 4) commit; 5) verificaciones verdes.

**Archivos:**
- `src/Recomendacion/`: `Destino.php`, `Precio.php`, `TablaDePrecios.php`, `Cuestionario.php`, `Opcion.php`, `Recomendador.php`, `CargoDeMigracion.php`;
- `tests/Unit/`: `RecomendadorTest.php`, `CargoDeMigracionTest.php`.

**Contratos exactos:**
- **`enum Destino: string`**, con valores literales (son el contrato que consume `hefesto-cotizador`): `MantenerActual = 'mantener_actual'`, `ZohoMail = 'zoho_mail'`, `GoogleWorkspace = 'google_workspace'`, `Microsoft365 = 'microsoft365'`, `CloudflareRouting = 'cloudflare_routing'`.
- **`final class Precio`:** constructor con promoción de propiedades `public readonly`, en este orden: `Destino $destino`, `float $usdPorCasillaMes`, `string $fuenteUrl`, `?DateTimeImmutable $verificadoEl`. Lanza `InvalidArgumentException` si `! is_finite($usdPorCasillaMes) || $usdPorCasillaMes < 0` o si `fuenteUrl` no empieza por `https://`.
- **`final class TablaDePrecios`:**
  - `/** @param array<mixed> $precios */ public function __construct(array $precios)`: valida cada elemento con `instanceof Precio` (si no, `InvalidArgumentException`) y lo guarda en una propiedad privada `/** @var array<string, Precio> */`, indexada por `$precio->destino->value`; un `Destino` repetido lanza `InvalidArgumentException`;
  - `public function para(Destino $d): ?Precio`, que devuelve `null` si falta ese destino.
- **`final class Cuestionario`:**
  - propiedades `public readonly`, en este orden: `int $casillas`, `bool $usaClienteDeEscritorio`, `bool $quiereSuite`, `bool $presupuestoCero`;
  - lanza `InvalidArgumentException` si `casillas < 1`.
- **`final class Opcion`:** constructor con promoción de propiedades `public readonly`, en este orden: `Destino $destino`, `?float $costoMensualUsd`, `bool $precioVerificado`, `?string $nota`.
- **`Recomendador::__construct(private TablaDePrecios $precios)`.**
- **`Recomendador::recomendar(Proveedor $p, Cuestionario $c): list<Opcion>`**. Aplica **la primera regla que corresponda, en este orden**:
  1. `Google`, `Microsoft365` o `Zoho` → `[MantenerActual]` (ya tiene buzón en un proveedor de v1). `SinMx` y `Otro` siguen las reglas 2 a 5.
  2. `presupuestoCero` → `[CloudflareRouting]`, con la nota literal `Solo reenvío: no hay buzón.`
  3. `quiereSuite` → `[GoogleWorkspace, Microsoft365]`.
  4. `usaClienteDeEscritorio` → `[ZohoMail]`.
  5. En otro caso → `[ZohoMail, CloudflareRouting]`. `CloudflareRouting` lleva la misma nota de la regla 2.
- **Precio de cada opción:**
  - **`MantenerActual`:**
    - siempre `costoMensualUsd = 0.0` y `precioVerificado = true`;
    - lleva la nota literal `Mantener el proveedor actual y agregar un subdominio transaccional en Resend.`
  - **Los demás destinos:**
    - si `para()` devuelve `null`, o `verificadoEl === null`, la opción va con `costoMensualUsd = null` y `precioVerificado = false`;
    - si no, `costoMensualUsd = round(casillas × usdPorCasillaMes, 2)` y `precioVerificado = true`.
  - La nota es `null` salvo en los casos literales de arriba.
- **`CargoDeMigracion::calcular(int $casillas, float $gbTotal, float $usdPorCasilla, float $topeGbPorCasilla, float $usdPorGbExceso): float`:**
  - devuelve `round(casillas × usdPorCasilla + max(0, gbTotal − casillas × topeGbPorCasilla) × usdPorGbExceso, 2)`;
  - lanza `InvalidArgumentException` si `casillas < 1`, si algún float no cumple `is_finite` o si alguno es negativo.

**`tests/Unit/RecomendadorTest.php`**, completo:
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Diagnostico\Proveedor;
use Hefesto\Correo\Recomendacion\Cuestionario;
use Hefesto\Correo\Recomendacion\Destino;
use Hefesto\Correo\Recomendacion\Precio;
use Hefesto\Correo\Recomendacion\Recomendador;
use Hefesto\Correo\Recomendacion\TablaDePrecios;

function correoTabla(bool $verificados): TablaDePrecios
{
    $f = $verificados ? new DateTimeImmutable('2026-12-06') : null;

    return new TablaDePrecios([
        new Precio(Destino::ZohoMail, 1.0, 'https://www.zoho.com/mail/pricing.html', $f),
        new Precio(Destino::GoogleWorkspace, 7.0, 'https://workspace.google.com/pricing', $f),
        new Precio(Destino::Microsoft365, 6.0, 'https://www.microsoft.com/microsoft-365/business', $f),
        new Precio(Destino::CloudflareRouting, 0.0, 'https://developers.cloudflare.com/email-routing/', $f),
    ]);
}

function correoDestinos(array $opciones): array
{
    return array_map(fn ($o) => $o->destino, $opciones);
}

it('no migra a quien ya está en Google, Microsoft 365 o Zoho, aunque los precios no estén verificados', function (Proveedor $p, bool $verificados): void {
    $o = (new Recomendador(correoTabla($verificados)))->recomendar($p, new Cuestionario(10, true, true, true));
    expect(correoDestinos($o))->toBe([Destino::MantenerActual])
        ->and($o[0]->costoMensualUsd)->toBe(0.0)
        ->and($o[0]->precioVerificado)->toBeTrue()
        ->and($o[0]->nota)->toBe('Mantener el proveedor actual y agregar un subdominio transaccional en Resend.');
})->with([Proveedor::Google, Proveedor::Microsoft365, Proveedor::Zoho])->with([true, false]);

it('aplica la matriz en orden a quien viene de hosting', function (Cuestionario $c, array $esperado): void {
    expect(correoDestinos((new Recomendador(correoTabla(true)))->recomendar(Proveedor::Otro, $c)))->toBe($esperado);
})->with([
    'presupuesto cero' => [new Cuestionario(1, false, false, true), [Destino::CloudflareRouting]],
    'presupuesto cero gana a suite' => [new Cuestionario(3, true, true, true), [Destino::CloudflareRouting]],
    'quiere suite' => [new Cuestionario(5, true, true, false), [Destino::GoogleWorkspace, Destino::Microsoft365]],
    'outlook sin suite' => [new Cuestionario(5, true, false, false), [Destino::ZohoMail]],
    'solo webmail' => [new Cuestionario(5, false, false, false), [Destino::ZohoMail, Destino::CloudflareRouting]],
]);

it('advierte la falta de buzón también en la opción por defecto', function (): void {
    $o = (new Recomendador(correoTabla(true)))->recomendar(Proveedor::Otro, new Cuestionario(5, false, false, false));
    expect($o[0]->nota)->toBeNull()->and($o[1]->nota)->toBe('Solo reenvío: no hay buzón.');
});

it('fija los valores de Destino', function (): void {
    expect(array_map(fn ($c) => $c->value, Destino::cases()))->toBe(['mantener_actual', 'zoho_mail', 'google_workspace', 'microsoft365', 'cloudflare_routing']);
});

it('advierte que Cloudflare Routing no tiene buzón', function (): void {
    $o = (new Recomendador(correoTabla(true)))->recomendar(Proveedor::Otro, new Cuestionario(1, false, false, true));
    expect($o[0]->nota)->toBe('Solo reenvío: no hay buzón.');
});

it('calcula el costo mensual por casillas con precio verificado', function (): void {
    $o = (new Recomendador(correoTabla(true)))->recomendar(Proveedor::Otro, new Cuestionario(4, true, true, false));
    expect($o[0]->costoMensualUsd)->toBe(28.0)->and($o[0]->precioVerificado)->toBeTrue()
        ->and($o[1]->costoMensualUsd)->toBe(24.0)->and($o[1]->precioVerificado)->toBeTrue();
});

it('redondea el costo a dos decimales', function (): void {
    $t = new TablaDePrecios([new Precio(Destino::ZohoMail, 1.1, 'https://www.zoho.com/mail/pricing.html', new DateTimeImmutable('2026-12-06'))]);
    $o = (new Recomendador($t))->recomendar(Proveedor::Otro, new Cuestionario(3, true, false, false));
    expect($o[0]->costoMensualUsd)->toBe(3.3);
});

it('nunca muestra un precio sin verificar', function (): void {
    $o = (new Recomendador(correoTabla(false)))->recomendar(Proveedor::Otro, new Cuestionario(4, true, true, false));
    foreach ($o as $opcion) {
        expect($opcion->costoMensualUsd)->toBeNull()->and($opcion->precioVerificado)->toBeFalse();
    }
});

it('trata un dominio sin MX igual que uno de hosting', function (): void {
    expect(correoDestinos((new Recomendador(correoTabla(true)))->recomendar(Proveedor::SinMx, new Cuestionario(5, false, false, false))))->toBe([Destino::ZohoMail, Destino::CloudflareRouting]);
});

it('trata un destino ausente de la tabla como sin verificar', function (): void {
    $o = (new Recomendador(new TablaDePrecios([])))->recomendar(Proveedor::Otro, new Cuestionario(2, true, false, false));
    expect(correoDestinos($o))->toBe([Destino::ZohoMail])
        ->and($o[0]->costoMensualUsd)->toBeNull()
        ->and($o[0]->precioVerificado)->toBeFalse();
});

it('rechaza precios inválidos y destinos repetidos', function (Closure $crear): void {
    $crear();
})->throws(InvalidArgumentException::class)->with([
    'negativo' => [fn () => new Precio(Destino::ZohoMail, -1.0, 'https://x.example.com', null)],
    'nan' => [fn () => new Precio(Destino::ZohoMail, NAN, 'https://x.example.com', null)],
    'sin https' => [fn () => new Precio(Destino::ZohoMail, 1.0, 'http://x.example.com', null)],
    'repetido' => [fn () => new TablaDePrecios([
        new Precio(Destino::ZohoMail, 1.0, 'https://x.example.com', null),
        new Precio(Destino::ZohoMail, 2.0, 'https://x.example.com', null),
    ])],
    'no es precio' => [fn () => new TablaDePrecios(['zoho'])],
]);

it('rechaza un cuestionario sin casillas', function (): void {
    new Cuestionario(0, false, false, false);
})->throws(InvalidArgumentException::class);
```

**`tests/Unit/CargoDeMigracionTest.php`**, completo:
```php
<?php

declare(strict_types=1);

use Hefesto\Correo\Recomendacion\CargoDeMigracion;

it('cobra por casilla y recarga solo el exceso sobre el tope', function (): void {
    $c = new CargoDeMigracion();
    expect($c->calcular(3, 10.0, 15.0, 5.0, 2.0))->toBe(45.0)
        ->and($c->calcular(3, 20.0, 15.0, 5.0, 2.0))->toBe(55.0)
        ->and($c->calcular(1, 5.5, 15.0, 5.0, 2.5))->toBe(16.25);
});

it('rechaza entradas inválidas', function (array $a): void {
    (new CargoDeMigracion())->calcular(...$a);
})->throws(InvalidArgumentException::class)->with([
    'sin casillas' => [[0, 1.0, 15.0, 5.0, 2.0]],
    'gb negativo' => [[1, -1.0, 15.0, 5.0, 2.0]],
    'precio negativo' => [[1, 1.0, -15.0, 5.0, 2.0]],
    'tope negativo' => [[1, 1.0, 15.0, -5.0, 2.0]],
    'exceso negativo' => [[1, 1.0, 15.0, 5.0, -2.0]],
    'nan' => [[1, NAN, 15.0, 5.0, 2.0]],
    'infinito' => [[1, 1.0, INF, 5.0, 2.0]],
]);
```

**Verificación:**
- **Rojo:** `bash $S/verificar.sh correo-fase-a 4 --rojo './vendor/bin/pest tests/Unit/RecomendadorTest.php tests/Unit/CargoDeMigracionTest.php'`
- **Verde:** `bash $S/verificar.sh correo-fase-a 4 './vendor/bin/pest --fail-on-incomplete --fail-on-skipped && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`

## Verificación final

- **Suite, estilo y dependencias:** `bash $S/verificar.sh correo-fase-a final './vendor/bin/pest --fail-on-incomplete --fail-on-skipped && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress && composer validate --no-check-publish --strict && composer audit --format=plain'`
- **Copia íntegra de la política:** `bash $S/verificar.sh correo-fase-a final 'cmp <(git -C /home/cesar/Dev/personal/hefesto-scaffold show 7ea85a90:tools/security/check-workflow-policy.sh) tools/security/check-workflow-policy.sh'`
- **Política de workflows:** `bash $S/verificar.sh correo-fase-a final 'bash tools/security/check-workflow-policy.sh "$PWD"'`
- **Aislamiento de red** (ninguna interfaz, docblock ni otra clase de `src` puede nombrar esas funciones): `bash $S/verificar.sh correo-fase-a final 'test "$(grep -rlE "stream_socket_client|fsockopen|socket_(create|connect)|curl_|dns_get_record|getmxrr|checkdnsrr|dns_check_record|gethostbyname|Http::|GuzzleHttp|Facades.Http|dns_get_mx|gethostbyaddr|stream_socket_server|fopen\(|file_get_contents\(|imap_(open|check|ping)|ftp_(ssl_)?connect|ldap_connect|SoapClient|\bmail\(|stream_context_create" src | sort | tr "\n" " ")" = "src/Dns/ResolutorDnsDelSistema.php src/Red/ConectorTlsDelSistema.php "'`
- **Sin ejecución de procesos:** `bash $S/verificar.sh correo-fase-a final '! grep -rnE "\b(shell_exec|exec|proc_open|popen|system|passthru|pcntl_exec)\s*\(" src'`
- **Secretos:** `bash $S/verificar.sh correo-fase-a final 'gitleaks git --no-banner --redact --log-opts="2225b37..HEAD" . && gitleaks dir --no-banner --redact src tests'`
- **Fuzzer:** `bash $S/verificar.sh correo-fase-a final 'red-team-fuzzer . --base 2225b37'`
- **Patrones:** `bash $S/verificar.sh correo-fase-a final 'universal-pattern-detector --with-semgrep . --base 2225b37'`

**Cierre**, lo hace el arquitecto:
1. `bash $S/claude-arquitecto.sh revisar correo-fase-a` con salida 0, aprobado por una casa distinta de Anthropic, porque construyó sonnet: Copilot cuenta 2 o, si no tiene cuota, Gemini. Opus no aprueba `revisar` aquí: solo confirma.
2. Zona sensible: `bash $S/claude-arquitecto.sh confirmar correo-fase-a` con Opus, que es una casa distinta de la que aprobó en `revisar`. Nunca lo da Codex.
3. Push y PR a `develop`.
4. `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-laravel-correo --sha <head> --intervalo 120` con rc=0.
5. Informe en `~/Dev/reports/personal/hefesto-laravel-correo-correo-fase-a.md` y `avisar-telegram "hefesto-laravel-correo: correo-fase-a aprobado"` (solo estado y nombres).
6. Hito a dev-8e.

PLAN_LISTO
