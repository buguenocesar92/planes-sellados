# Plan r2: `/.well-known/security.txt` (RFC 9116) — terminar la Tarea 1 de `security-txt`

Repo `Hefesto-spa/hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-securitytxt` · rama
`feature/security-txt` (base `origin/develop` e61f62a). Integración: PR a `develop`, merge normal, sin borrar la rama.
El arquitecto pone la rama al día con develop y publica; el constructor no.

## Datos de cliente: no

Sin datos de clientes ni personas: correos de prueba sintéticos (`seguridad@hefesto.test`).

## Diagnóstico

Medido hoy (2026-12-10):

- `git -C <wt> log --oneline origin/develop..HEAD` → 4 commits, todos del plan (`docs:`); **ningún commit de código**.
- `git -C <wt> status --short` → modificados sin commit `.env.example` (+13), `config/sitio.php` (+28),
  `routes/sitio.php` (+1); sin rastrear `app/Http/Controllers/Sitio/SecurityTxtController.php` y
  `tests/Feature/Sitio/SecurityTxtTest.php`. El test es **idéntico** al literal del plan r1 (comprobado con `diff`).
- `.superpowers/minimax/security-txt/verificacion.txt`: el rojo quedó registrado (`tarea=1 rojo=1 exit=2`, 10 tests
  en ⨯: `RouteNotFoundException`, `ErrorException`), y el único verde intentado salió `exit=1` **sin ninguna salida**
  entre `inicio` y `fin`: la corrida no llegó a Pest (el constructor MiniMax se cortó esperando cupo de
  `carga-segura`, según `construccion-1.log`). No hay evidencia de que el código del árbol pase ni falle.
- **Causa conocida del fallo** (crítica de Opus, 10-dic): `routes/sitio.php:63` usa `SecurityTxtController::class`
  pero la lista de `use` (`routes/sitio.php:5-12`) no importa `App\Http\Controllers\Sitio\SecurityTxtController`;
  el archivo no tiene namespace, así que la acción es la clase global `\SecurityTxtController` y todo GET da 500
  («Target class [SecurityTxtController] does not exist»). PHPStan no lo ve (`phpstan.neon:13-15` analiza `app` y `tools`).
- Por eso este slug: rehacer la evidencia desde cero sobre el código del árbol, corregir lo que falle contra la
  especificación de abajo (que es la del r1, sin cambios) y commitear.

### RFC 9116 (del r1), lo que importa acá

- `Contact` es obligatorio (§2.5.3): una URI `mailto:` o `https:`. Puede repetirse.
- `Expires` es obligatorio (§2.5.5) y va una sola vez, en formato RFC 3339 (`2027-06-30T23:59:59Z`). Se recomienda
  menos de un año hacia adelante. Un archivo vencido se trata como obsoleto.
- `Canonical` (§2.5.2), `Policy` (§2.5.7) y `Preferred-Languages` (§2.5.8) son opcionales.
- Se sirve por HTTPS con `Content-Type: text/plain; charset=utf-8` (§3).

### Decisiones del arquitecto

- **No se inventan datos.** El correo de seguridad y la fecha de vencimiento los fija César en el `.env` de cada
  despliegue: `SEGURIDAD_CONTACTO`, `SEGURIDAD_TXT_EXPIRA` y, opcional, `SEGURIDAD_POLITICA`.
- **Falla cerrado:** sin `Contact` válido, o sin `Expires`, o con `Expires` vencido, la ruta responde 404. No publica
  un archivo inválido ni uno vencido. Es preferible que no exista a que diga «escríbanos a nadie».
- `SEGURIDAD_CONTACTO` acepta un correo suelto (se publica como `mailto:`) o una URL `https://`. Cualquier otra cosa
  (`http://`, `javascript:`, texto) se trata como no configurado. Así se cierra la inyección de un `Contact`
  arbitrario y la de saltos de línea que agregarían campos falsos.
- `SEGURIDAD_TXT_EXPIRA` es una fecha `AAAA-MM-DD`; se publica como el final de ese día en UTC.
- `Preferred-Languages: es, en`, porque el sitio está en los dos idiomas.
- `Canonical` es siempre `Direccion::absoluta('.well-known/security.txt')`.
- Controlador nuevo `App\Http\Controllers\Sitio\SecurityTxtController` (invocable), no un método más en
  `BuscadoresController`: el archivo no es para buscadores.
- Fuera de alcance: firmarlo con OpenPGP (§2.3), y el alias `/security.txt` en la raíz.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una ruta de solo lectura que arma cinco líneas desde la configuración.

## Docker permitido

Solo el `docker exec` que hace `~/.local/state/portal-securitytxt/pest.sh` contra `hefesto-portal-app-mariadb`
para crear la base de test del carril y leer su usuario. Nunca `docker` invocado directamente. La credencial nunca se imprime.

## Reglas para el constructor

- No uses `cd`: `git -C <wt>` y `env -C <wt> bash $S/verificar.sh security-txt-r2 …`.
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- `<PEST args>` = `~/bin/carga-segura portal-securitytxt-pest -- ~/.local/state/portal-securitytxt/pest.sh --colors=never <args>`.
- **Una verificación a la vez**, nunca en segundo plano ni envuelta en `timeout`; usa el timeout máximo de Bash y espera
  aunque `carga-segura` tarde. `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`.
- El test de aceptación se lleva **exactamente** al literal de abajo (crítica de Opus, 10-dic: `SecurityTxtTest.php:62`
  dependía de la zona `America/Santiago` de `config/app.php:21` y no detectaba el fallo que dice probar). Ninguna otra
  aserción cambia. Si una aserción contradice la especificación, PARA y repórtalo con `bloqueo.md`.
- `<PEST args>` lleva siempre `--colors=never` como primer argumento de Pest.
- Solo se tocan las 5 rutas de la Tarea 1. No cambies dependencias, Caddy ni CSP. No leas `.env`.
- Commit en español, sin atribución a IA, `git -C <wt> -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Nada de `--no-verify`, `core.hooksPath`, `SKIP_PREPUSH*`, `SKIP=`, `*_OMITIR`; no subas `CARGA_MAX_*`. Nada de push, PR ni merge.
- Si `pest.sh` falla antes de llegar a Pest (sin salida de tests), escribe `bloqueo.md` con la salida literal y PARA.

## Tarea 1: terminar `/.well-known/security.txt` con su test

**Pasos** (en este orden):
1. `bash $S/verificar.sh security-txt-r2 1 'test -x ~/.local/state/portal-securitytxt/pest.sh'` → 0; si no, `bloqueo.md` y PARA.
2. `git -C <wt> status --short -- . ":!.superpowers"` → exactamente las 5 rutas del Diagnóstico. Otra cosa → `bloqueo.md` y PARA.
3. Llevar `tests/Feature/Sitio/SecurityTxtTest.php` al literal de abajo. Rojo, **antes** de tocar el código:
   `bash $S/verificar.sh security-txt-r2 1 --rojo '<PEST tests/Feature/Sitio/SecurityTxtTest.php>'` (hoy falla: 500 por el `use` que falta).
4. Agregar el `use` del punto 3 de «Cambio». Verde con la primera línea de la Verificación (22 pruebas).
4a. Si ese verde no sale: solo se pueden editar `SecurityTxtController.php`, `config/sitio.php`, `routes/sitio.php` y
   `.env.example`, para cumplir la especificación de «Cambio»; como máximo dos intentos, cada uno registrado con
   `verificar.sh … 1`. Si la causa está en otro archivo (middleware del grupo `sitio`, hosts confiables, etc.) o exige
   cambiar una aserción del test, `bloqueo.md` con la salida literal y PARA.
4b. PHPStan nivel 8: `Carbon::createFromFormat` devuelve `static|null` (`vendor/nesbot/carbon/src/Carbon/Traits/Creator.php:642`,
   `@return static|null` del `createFromFormat` público), y `SecurityTxtController.php:122` llama `$fecha->format(...)` sin comprobarlo. Entre
   el cierre del `try`/`catch` (`:118`) y el comentario de `:120`, insertar exactamente:
   ```php
           if ($fecha === null) {
               return null;
           }

   ```
   (8 espacios de sangría, como el resto del método; una línea vacía después). Registrar
   `bash $S/verificar.sh security-txt-r2 1 '~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Sitio/SecurityTxtController.php'` → 0
   y repetir el verde de las 22 pruebas. Si el PHPStan focal sigue ≠ 0 tras el bloque, `bloqueo.md` con la salida
   literal y PARA: nada de `@phpstan-ignore` ni baseline.
5. Prueba de mutación del último segundo, en este orden y sin ninguna otra verificación en medio:
   a. `bash $S/verificar.sh security-txt-r2 1 'sha256sum app/Http/Controllers/Sitio/SecurityTxtController.php > ~/.local/state/portal-securitytxt/securitytxt-controlador.sha'`
      (el controlador está sin rastrear: `git diff` no vería una restauración incompleta);
   b. cambiar la línea `$vencimiento = $fecha->endOfDay()->setMicrosecond(0);` por exactamente
      `$vencimiento = $fecha->endOfDay();`;
   c. sin `--rojo` (la verificación exige que falle exactamente ese test, no un «No tests found»):
      `bash $S/verificar.sh security-txt-r2 1 'out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -ne 0 ] && grep -qE "Tests: +1 failed, 21 passed" <<<"$out" && grep -q "deja de publicarse" <<<"$out"'` → 0
      (corre el archivo completo, sin `--filter`: con la mutación falla solo «deja de publicarse apenas pasa el último
      segundo…»). Si da ≠ 0, restaura la línea, haz el paso d, escribe `bloqueo.md` y PARA;
   d. restaurar la línea original y registrar `bash $S/verificar.sh security-txt-r2 1 'sha256sum -c ~/.local/state/portal-securitytxt/securitytxt-controlador.sha'` → 0.
      Si no da 0, `bloqueo.md` y PARA.
6. Corre los cinco comandos de **Verificación**, en orden y cada uno con `bash $S/verificar.sh security-txt-r2 1`;
   todos deben dar 0. Si `pint --test` sale ≠ 0, corre `./vendor/bin/pint` (sin `--test`) **solo** sobre
   `app/Http/Controllers/Sitio/SecurityTxtController.php config/sitio.php routes/sitio.php` (nunca sobre el test) y
   registra de nuevo la línea `--test`. Si después sigue fallando solo por `tests/Feature/Sitio/SecurityTxtTest.php`,
   escribe `bloqueo.md` con el diff de `pint --test` y PARA (el test es literal y no se reformatea).
7. Commit.

### Test de aceptación (el archivo del árbol se lleva a este literal: cambia `:62` a UTC explícito y suma dos casos al final; nada más)

Archivo `tests/Feature/Sitio/SecurityTxtTest.php`:

```php
<?php

use Illuminate\Support\Carbon;

beforeEach(function () {
    Carbon::setTestNow('2026-12-01 12:00:00');
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('sitio.security_txt', [
        'contacto' => 'seguridad@ejemplo.cl',
        'expira' => '2027-06-30',
        'politica' => 'https://sistema.ejemplo.cl/legal/divulgacion',
    ]);
});

afterEach(function () {
    Carbon::setTestNow();
});

it('publica security.txt según RFC 9116', function () {
    $respuesta = $this->get('https://sistema.ejemplo.cl/.well-known/security.txt')
        ->assertOk()
        ->assertHeader('Content-Type', 'text/plain; charset=utf-8');

    expect($respuesta->getContent())->toBe(
        "Contact: mailto:seguridad@ejemplo.cl\n"
        ."Expires: 2027-06-30T23:59:59Z\n"
        ."Canonical: https://sistema.ejemplo.cl/.well-known/security.txt\n"
        ."Policy: https://sistema.ejemplo.cl/legal/divulgacion\n"
        ."Preferred-Languages: es, en\n"
    );

    expect($respuesta->headers->getCookies())->toBe([]);
});

it('lee la configuración desde el entorno y la deja vacía en .env.example', function () {
    $config = require base_path('config/sitio.php');

    expect($config['security_txt'])->toHaveKeys(['contacto', 'expira', 'politica']);

    $ejemplo = file_get_contents(base_path('.env.example'));
    expect($ejemplo)->toMatch('/^SEGURIDAD_CONTACTO=$/m')
        ->and($ejemplo)->toMatch('/^SEGURIDAD_TXT_EXPIRA=$/m')
        ->and($ejemplo)->toMatch('/^SEGURIDAD_POLITICA=$/m');
});

it('omite una Policy que no sea https o que traiga saltos de línea', function (string $politica) {
    config()->set('sitio.security_txt.politica', $politica);

    $texto = $this->get('/.well-known/security.txt')->assertOk()->getContent();

    expect($texto)->not->toContain('Policy:')
        ->and(substr_count($texto, "\n"))->toBe(4);
})->with([
    'http' => ['http://sistema.ejemplo.cl/legal/divulgacion'],
    'salto de línea' => ["https://sistema.ejemplo.cl/x\nContact: mailto:atacante@ejemplo.com"],
    'retorno de carro' => ["https://sistema.ejemplo.cl/x\rContact: mailto:atacante@ejemplo.com"],
    'malformada' => ['https://'],
]);

it('deja de publicarse apenas pasa el último segundo de vigencia', function () {
    config()->set('sitio.security_txt.expira', '2026-12-01');
    Carbon::setTestNow('2026-12-01T23:59:59.500000Z');

    $this->get('/.well-known/security.txt')->assertNotFound();
});

it('tiene nombre de ruta estable', function () {
    expect(route('sitio.security_txt', absolute: false))->toBe('/.well-known/security.txt');
});

it('acepta un contacto https tal cual', function () {
    config()->set('sitio.security_txt.contacto', 'https://sistema.ejemplo.cl/seguridad');

    $this->get('/.well-known/security.txt')
        ->assertOk()
        ->assertSee("Contact: https://sistema.ejemplo.cl/seguridad\n", false);
});

it('omite Policy si no está configurada', function () {
    config()->set('sitio.security_txt.politica', '');

    $texto = $this->get('/.well-known/security.txt')->assertOk()->getContent();

    expect($texto)->not->toContain('Policy:');
});

it('no publica nada sin contacto válido', function (string $contacto) {
    config()->set('sitio.security_txt.contacto', $contacto);

    $this->get('/.well-known/security.txt')->assertNotFound();
})->with([
    'vacío' => [''],
    'http sin cifrar' => ['http://sistema.ejemplo.cl/seguridad'],
    'esquema peligroso' => ['javascript:alert(1)'],
    'texto suelto' => ['escríbanos'],
    'salto de línea inyectado' => ["seguridad@ejemplo.cl\nContact: mailto:atacante@ejemplo.com"],
]);

it('no publica nada sin vencimiento válido o ya vencido', function (string $expira) {
    config()->set('sitio.security_txt.expira', $expira);

    $this->get('/.well-known/security.txt')->assertNotFound();
})->with([
    'vacío' => [''],
    'formato inválido' => ['30-06-2027'],
    'fecha imposible' => ['2027-02-30'],
    'vencido' => ['2026-11-30'],
]);

it('sigue publicado el último día de vigencia', function () {
    config()->set('sitio.security_txt.expira', '2026-12-01');

    $this->get('/.well-known/security.txt')
        ->assertOk()
        ->assertSee("Expires: 2026-12-01T23:59:59Z\n", false);
});

it('a las 23:59:59 exactas UTC del último día todavía se publica', function () {
    config()->set('sitio.security_txt.expira', '2026-12-01');
    Carbon::setTestNow('2026-12-01T23:59:59Z');

    $this->get('/.well-known/security.txt')->assertOk();
});

it('el Canonical sale de app.url aunque la petición llegue por otro host', function () {
    $this->get('https://otro-host.test/.well-known/security.txt')
        ->assertOk()
        ->assertSee("Canonical: https://sistema.ejemplo.cl/.well-known/security.txt\n", false)
        ->assertDontSee('otro-host.test', false);
});
```

### Cambio

1. `config/sitio.php`: clave nueva `security_txt` con `contacto`, `expira` y `politica`, leídas de
   `SEGURIDAD_CONTACTO`, `SEGURIDAD_TXT_EXPIRA` y `SEGURIDAD_POLITICA` con el patrón `env('X') ?: ''`. Ponle un
   bloque de comentario como los vecinos, que explique: qué es (RFC 9116), que sin contacto o con el vencimiento
   pasado la ruta responde 404 a propósito, y que el vencimiento se renueva antes de un año.
2. `app/Http/Controllers/Sitio/SecurityTxtController.php`: `final class`, invocable, `declare(strict_types=1)`.
   - `contacto`: si pasa `filter_var(..., FILTER_VALIDATE_EMAIL)`, se publica `mailto:<correo>`. Si empieza con
     `https://` y pasa `FILTER_VALIDATE_URL`, se publica tal cual. Cualquier otro valor, o uno con `\r` o `\n`, es
     404.
   - `expira`: primero tiene que calzar con `preg_match('/\A[0-9]{4}-[0-9]{2}-[0-9]{2}\z/', …)`, y después ser una
     fecha real. Usa `Carbon::createFromFormat('!Y-m-d', ..., 'UTC')` dentro de un `try` (cualquier excepción da
     404, nunca 500) y comprueba que al formatearla de vuelta da el mismo texto, así `2027-02-30` no se cuela como
     `2027-03-02`. El vencimiento es `->endOfDay()->setMicrosecond(0)` (23:59:59 exacto) y se publica con formato
     `Y-m-d\TH:i:s\Z`. Si `now()` es **posterior** a ese instante, responde 404.
   - El `Canonical` se publica solo si `app.url` empieza con `https://`. Si no, se omite la línea; en producción
     `app.url` siempre es https. La redirección de http a https la hace Caddy, no esta ruta.
   - `politica`: opcional. Se publica solo si empieza con `https://`, pasa `FILTER_VALIDATE_URL` y no trae ningún
     carácter de control (`/[\x00-\x1F\x7F]/`). Lo mismo vale para `contacto`.
   - Orden de las líneas: `Contact`, `Expires`, `Canonical` (`Direccion::absoluta('.well-known/security.txt')`),
     `Policy` si existe y `Preferred-Languages: es, en`. Cada línea termina en `\n`.
   - Respuesta: `response($texto, 200, ['Content-Type' => 'text/plain; charset=utf-8'])`.
   - Un docblock breve que diga por qué falla cerrado.
3. `routes/sitio.php`: agregar `use App\Http\Controllers\Sitio\SecurityTxtController;` en la lista de `use` (`:5-12`),
   en orden alfabético; y junto a `sitio.robots`, agregar
   `Route::get('/.well-known/security.txt', SecurityTxtController::class)->name('sitio.security_txt');`.
4. `.env.example`: debajo del bloque de contacto público, agregar las tres variables **vacías**, con un comentario
   que diga que sin ellas `/.well-known/security.txt` responde 404, el formato de cada una y que el vencimiento no
   pasa de un año. No pongas ningún correo real.

**Verificación** (cada una con `bash $S/verificar.sh security-txt-r2 1 '<cmd>'`, en orden, → 0):
- `out=$(<PEST tests/Feature/Sitio/SecurityTxtTest.php> 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qE "Tests: +22 passed" <<<"$out"` (las 22 pruebas en ✓, ninguna omitida)
- `<PEST tests/Feature/Sitio>`
- `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Sitio/SecurityTxtController.php`
- `./vendor/bin/pint --test app/Http/Controllers/Sitio/SecurityTxtController.php config/sitio.php routes/sitio.php tests/Feature/Sitio/SecurityTxtTest.php`
- `! grep -nE "^SEGURIDAD_(CONTACTO|TXT_EXPIRA|POLITICA)=.+" .env.example` (las tres variables quedan vacías)

**Commit**: `git -C <wt> -c core.fsmonitor=false commit --only -m "Publica /.well-known/security.txt (RFC 9116) desde la configuración y responde 404 si falta el contacto o venció, para no anunciar un canal de seguridad inválido" -- .env.example config/sitio.php routes/sitio.php app/Http/Controllers/Sitio/SecurityTxtController.php tests/Feature/Sitio/SecurityTxtTest.php`

## Tarea final

Por `bash $S/verificar.sh security-txt-r2 final '<cmd>'`, una a la vez, → 0:
- `~/bin/carga-segura portal-securitytxt-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` (nivel 8 de `phpstan.neon`, sin baseline nuevo)
- `<PEST tests/Feature/Sitio tests/Feature/ApiPublica>`
- `<PEST tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/CandadosDeConfiguracionTest.php>`
- `test "$(grep -rlE "getRoutes\(\)" tests | wc -l)" -ge 18` y luego `<PEST $(grep -rlE "getRoutes\(\)" tests | LC_ALL=C sort)>` (los 18 tests que recorren el inventario de rutas, medido
  el 10-dic con `grep -rlE "getRoutes\(\)" tests | wc -l`: la ruta nueva entra en todos ellos)
- `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer --base origin/develop .`
- `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep --base origin/develop .`
  (sobre el diff contra develop, como pide el CLAUDE.md global; `--base BASE` existe en ambos, `--help`)
- `test -z "$(git status --porcelain -- . ":!.superpowers")"`. Si lo único que aparece es
  `resources/js/consola/types/typescript-transformer-manifest.json` (lo regenera alguna suite), restaurarlo con
  `git -C <wt> checkout -- resources/js/consola/types/typescript-transformer-manifest.json` y repetir; cualquier otra
  cosa → `bloqueo.md` y PARA.

Si un escáner sale 1: un hallazgo en una de las 5 rutas de la Tarea 1 se corrige (dentro de esas rutas) y se repite;
uno cuya ruta no esté entre las 5 es previo: se anota en `bloqueo.md` como «previo» (herramienta, regla, ruta:línea,
sin valores) y **no** detiene la entrega. Si falla cualquier otro comando de la Tarea final (Pest, PHPStan, `git
status`), escribe `bloqueo.md` con la salida literal y PARA; no edites archivos fuera de las 5 rutas. La suite completa y E2E los corre la CI del PR.

## Respuesta a la crítica ronda 3 (Opus, 10-dic)

Las cuatro objeciones se verificaron en el código y se aplicaron: (1) `Creator.php:642` declara `@return static|null` y
`:122` no lo comprueba → paso 4b con el bloque exacto y PHPStan focal antes del commit; (2) el controlador está sin
rastrear → `sha256sum` antes y `sha256sum -c` después; (3) mutación con la línea exacta y restauración inmediata;
(4) 18 tests fuera de `tests/Feature/Sitio` recorren `getRoutes()` → se corren en la Tarea final, y el manifiesto de
tipos tiene regla explícita.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus (tres del carril anterior y dos de este lote). Las objeciones de las rondas 4 y 5
quedaron resueltas en el plan; se sella con `ARQ_CRITICA_PLAN=0` por el tope de rondas. El revisor comprueba:
- Ronda 4: paso 6 con los cinco comandos; fallo no-escáner de la Tarea final → `bloqueo.md`; escáneres con `--base
  origin/develop` y regla de hallazgo previo; salida para Pint sobre el test literal; cita a `Creator.php:642`.
- Ronda 5: (1) mutación verificada con `1 failed, 21 passed` y el nombre del test, sin `--filter`; (2) paso 4a con las
  cuatro rutas editables y dos intentos; (3) caché: declarado en «Fuera de alcance» (ver abajo), menor porque el grupo
  `sitio` usa `s-maxage=300` (`SinCacheCompartidaConCookies.php:12`): un proxy puede servir el archivo hasta 5 minutos
  después del vencimiento, que César fija con meses de margen; (4) hash en `~/.local/state/portal-securitytxt/`;
  (5) PHPStan focal ≠ 0 → `bloqueo.md`, sin ignores; (6) `-ge 18` comprobado antes de correr los tests de rutas.

## Respuesta a la crítica ronda 4 (Opus, 10-dic)

Las cinco objeciones se aplicaron: paso 6 con los cinco comandos; fallo no-escáner de la Tarea final → `bloqueo.md`;
escáneres con `--base origin/develop` y regla de hallazgo previo; salida para Pint sobre el test literal; cita a
`Creator.php:642`.

## Fuera de alcance

- Cierre del arquitecto, fuera del constructor: tras el despliegue la ruta responde 404 hasta que César fije
  `SEGURIDAD_CONTACTO` y `SEGURIDAD_TXT_EXPIRA`; entonces se comprueba `curl -sI https://<host>/.well-known/security.txt`
  → 200 `text/plain` (que Caddy entregue `/.well-known/*` a PHP y no lo bloquee un `handle` de ACME).
- `Cache-Control: no-store` propio para `security.txt`: hoy hereda la caché pública del grupo `sitio`
  (`s-maxage=300`), así que tras el vencimiento un proxy puede servirlo hasta 5 minutos más. Se reporta a César.
- Firma OpenPGP, alias `/security.txt` en la raíz y página de política de divulgación.
- Los valores reales en producción (`.env` del despliegue, los pone César).
- Caddy, CSP, dependencias, poner la rama al día con develop, push, PR, merge y despliegue.

PLAN_LISTO
