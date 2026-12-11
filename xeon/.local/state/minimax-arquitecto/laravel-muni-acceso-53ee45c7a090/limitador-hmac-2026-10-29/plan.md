# Plan: llave del limitador por cuenta con HMAC (Ley 21.719) en laravel-muni-acceso

Objetivo: que la llave de caché del tope por cuenta deje de ser `sha1(strtolower(trim($correo)))` (reversible por
diccionario con acceso a la caché) y pase a ser un HMAC-SHA256 con `config('app.key')` y separación de dominio.
Diseño del arquitecto, ya construido en el scaffold (`f2a4537`, `336d6ae`, `8ebdd9d`); acá se adapta a un PAQUETE.

## Estado del repo (anotado el 2026-10-29, antes de planificar)

- `git status -sb`: `## develop...origin/develop` con ` M .githooks/strix-guard.sha256` (cambio AJENO sin commitear: pin
  del escáner strix-guard actualizado por otra sesión hace 9 días; no es nuestro y no se toca).
- `branch --show-current`: `develop`. `worktree list`: solo la raíz (`f4bdad3 [develop]`); ramas locales: `develop`,
  `hotfix/minimax-livewire-pksa-xhv3`.
- `sesion estado`: "Sin marcador de sesión". `remote -v`: `git@github-graneros:muni-graneros/laravel-muni-acceso.git`.
- Troncal de integración real: **`origin/develop`** (`.github/workflows/ci.yml`: push y PR sobre `[main, develop]`;
  `origin/develop` = `f4bdad3`, igual al HEAD local). Único tag: `v0.1.0`.
- Hay cambio ajeno sin commitear en la raíz => **trabajar en worktree propio, sin tocar la raíz**:

```bash
R=/home/cesar/Dev/muni/laravel-muni-acceso
git -C $R fetch origin
git -C $R worktree add $R/.worktrees/limitador-hmac -b bugfix/claude-limitador-hmac-2026-10-29 origin/develop
git -C $R/.worktrees/limitador-hmac status -sb   # verificar: limpio y en la rama nueva ANTES de editar
cd $R/.worktrees/limitador-hmac && composer install --no-progress --prefer-dist
```
  `.worktrees/` debe estar ignorado: comprobar `git check-ignore .worktrees` (si no lo está, NO tocar `.gitignore`
  de la raíz; usar `git commit --only -- <rutas>` siempre, que nunca arrastra `.worktrees/`).
  Si `worktree add` falla, NO usar `git -C` en la raíz: parar y reportar (un worktree fallido deja un dir común y los
  comandos caen en la raíz).
  El plan sellado debe re-sellarse desde el worktree (el estado del arquitecto se indexa por la ruta del repo).
  Copiar este `plan.md` al mismo subdirectorio `.superpowers/minimax/limitador-hmac-2026-10-29/` del worktree.

Es PAQUETE Composer (`muni-graneros/laravel-muni-acceso`, namespace `Muni\Acceso\`, PHP ^8.4, Laravel ^13, Filament ^5.10,
Pest ^4, Testbench ^11). No hay `activitylog` ni `app/` ni `app/Listeners/`.

## Diagnóstico

- `src/Filament/Ingresar.php:219-222` — `llaveDeCuenta()`: `return 'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)));`
  Defecto: SHA-1 sin clave del correo => la llave en caché (Redis o tabla `cache`, ventana `acceso.intentos.ventana_segundos`,
  60 s por omisión) se recupera por diccionario (`nombre.apellido@…`). Además `strtolower` no normaliza `Ñ`/tildes en mayúscula
  (`NUÑEZ@` y `nuñez@` serían dos cupos; la pone `mb_strtolower`). Cambiar a `mb_strtolower` es un cambio de comportamiento
  deseado y se prueba.
- `src/Filament/Ingresar.php:65` — único consumidor interno: `$llaveCuenta = static::llaveDeCuenta((string) ($this->data['email'] ?? ''));`
  (no cambia: sigue usando el método público).
- `src/Filament/Ingresar.php:209` — `llaveDelOrigen()`: `sha1($ip)`. Misma debilidad en esencia (espacio IPv4 trivial) pero es
  OTRO dato y OTRO alcance: **fuera de alcance** (anotado abajo).
- `src/Candados/CandadosDeAcceso.php:278,290,295-300,328,340` — la batería distribuida a las apps usa `Ingresar::llaveDeCuenta()`
  como caja negra (nunca recalcula el sha1) => sigue verde sin tocarla. `:344-358` calcula la llave de FÁBRICA de
  danharrin (`sha1(componente|método|ip)`, sin correo): no es nuestra, no se toca.
- `README.md:166-171` — el patrón documentado a portar a mano contiene `sha1(strtolower(trim($correo)))` (cabecera `:168-171`):
  hay que actualizarlo. `README.md:174-176` (`llaveDelOrigen`) no cambia.
- `tests/ReadmeTest.php:34-38` exige que la sección «Quién NO puede adoptarlo todavía» siga conteniendo `llaveDeCuenta`,
  `llaveDelOrigen` y `rateLimit`: el cambio al README debe conservarlos.
- `tests/TestCase.php:91` — `app.key` = `base64:`+32 bytes aleatorios por cada aplicación de prueba: la prueba "otra APP_KEY da otra
  llave" se hace con `config(['app.key' => …])` dentro del test.
- `grep` de `credentials['email']`, `activity`, `Failed` en `src/`: **sin resultados**. El paquete NO registra el correo en
  `activity_log` (eso vive en las apps, `RegistrarAcceso`). => **No hay tarea de listener ni de migración de datos** en este repo.
- CI real (`.github/workflows/ci.yml`): `./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`
  (nivel 8, solo `src/`, `treatPhpDocTypesAsCertain: false`), `./vendor/bin/pest`, `composer audit --no-dev --format=plain`, más Pest
  sobre MariaDB (`tools/pest-mariadb.sh`, Docker; "obligatorio antes de publicar una versión": no hace falta acá, el cambio no
  toca migraciones, lo corre el CI).

### Consumo por las apps (verificado, sin tocarlas)

- `grep 'laravel-muni-acceso' /home/cesar/Dev/muni/*/composer.json` => **solo el propio paquete**. Tampoco hay coincidencias en
  ningún `composer.lock` de `muni/*` ni en `personal/*/composer.json`. Hoy **ninguna app lo declara** en `composer.json`/`composer.lock`;
  los READMEs de otras apps lo mencionan (adopción pendiente: el README del paquete dice «Cada paso reemplaza algo que el sistema
  tenía copiado»). Versión publicada: `v0.1.0` (único tag, sin `version` en `composer.json`: la da el tag).
- Versión que saldría (semver, 0.x): **`v0.2.0`**. Razones: (1) añade API pública nueva (`Muni\Acceso\Support\HuellaDeCuenta`);
  (2) cambia el valor de la llave y la normalización de `llaveDeCuenta()` (contrato observable aunque no cambie la firma);
  (3) `[Sin publicar]` del CHANGELOG ya acumula entradas «Cambiado (rompe)» sin publicar, así que el siguiente corte es minor de todos
  modos. En 0.x `^0.1` NO resuelve a `0.2.0`: una app que declare `^0.1` debe subir el constraint a `^0.2` (o `^0.1 || ^0.2`) en su
  `composer.json` y correr `composer update muni-graneros/laravel-muni-acceso`. Las apps lo reciben **solo al actualizar**; este plan
  no etiqueta, no publica ni toca apps.
- Una app que hoy porta el patrón a mano (README) debe actualizar su copia: o adopta el paquete, o copia `HuellaDeCuenta` (se
  documenta en la Tarea 3).

## Tarea 1 — Helper `HuellaDeCuenta` (solo la parte del limitador) + sus pruebas

Archivos: crear `tests/Support/HuellaDeCuentaTest.php`, luego `src/Support/HuellaDeCuenta.php`.
Decisión de alcance: el paquete solo necesita `paraLimitador()`. El scaffold también tiene `paraRegistro()` (huella para
`activity_log`); este repo no registra correos, así que NO se incluye `paraRegistro()` (YAGNI). Si una app la necesita, hoy la
tiene en su propio `App\Support\Seguridad\HuellaDeCuenta` (scaffold). Ojo al consumirlas juntas: la separación de dominio
(`'limitador|'`) es la misma, así que el HMAC de ambos lados coincide si la normalización y el prefijo coinciden.

### 1a. Test primero (ROJO: la clase no existe)

`tests/Support/HuellaDeCuentaTest.php`:

```php
<?php

use Muni\Acceso\Support\HuellaDeCuenta;

/**
 * La llave de caché del tope por cuenta no puede revelar el correo (Ley 21.719):
 * HMAC con la clave de la aplicación, no un hash sin clave que se revierte por
 * diccionario.
 */
beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('es el HMAC-SHA256 del correo normalizado con prefijo de dominio y la clave de la aplicación', function () {
    expect(HuellaDeCuenta::paraLimitador('Quien@Ejemplo.cl'))
        ->toBe(hash_hmac('sha256', 'limitador|quien@ejemplo.cl', 'clave-de-prueba-no-productiva'));
});

it('normaliza mayúsculas, espacios y letras no ASCII', function () {
    // strtolower no toca la «Ñ»; mb_strtolower sí.
    expect(HuellaDeCuenta::paraLimitador('  NUÑEZ@Ejemplo.cl '))
        ->toBe(HuellaDeCuenta::paraLimitador('nuñez@ejemplo.cl'));
});

it('cuentas distintas dan huellas distintas', function () {
    expect(HuellaDeCuenta::paraLimitador('una@ejemplo.cl'))
        ->not->toBe(HuellaDeCuenta::paraLimitador('otra@ejemplo.cl'));
});

it('no es un hash sin clave del correo ni se deja revertir por diccionario', function () {
    $huella = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');

    expect($huella)->toMatch('/^[0-9a-f]{64}$/')
        ->and($huella)->not->toBe(sha1('una@ejemplo.cl'))
        ->and($huella)->not->toBe(hash('sha256', 'una@ejemplo.cl'))
        ->and($huella)->not->toBe(hash('sha256', 'limitador|una@ejemplo.cl'));
});

it('otra clave de aplicación da otra huella', function () {
    $antes = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');
    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::paraLimitador('una@ejemplo.cl'))->not->toBe($antes);
});
```

Verificación ROJO: `./vendor/bin/pest tests/Support/HuellaDeCuentaTest.php` => falla con `Class "Muni\Acceso\Support\HuellaDeCuenta" not found`
(5 pruebas fallidas). Guardar la salida en `verificacion.txt` (ver abajo).

### 1b. Implementación mínima

`src/Support/HuellaDeCuenta.php` (adaptación del scaffold: namespace del paquete, sin `declare(strict_types=1)` porque el resto de
`src/Support/*` no lo usa — seguir el patrón local; sin `paraRegistro`):

```php
<?php

namespace Muni\Acceso\Support;

/**
 * La huella de una cuenta (su correo) para la llave del limitador de intentos,
 * de modo que ni la caché guarde el correo ni se lo pueda reconstruir de ella
 * (Ley 21.719: dato personal solo si hace falta).
 *
 * HMAC-SHA256 del correo normalizado con `config('app.key')`, con un prefijo de
 * dominio ('limitador|') para que esta huella no sirva de pista contra otras
 * huellas del mismo correo (p. ej. la del registro de accesos de la app).
 *
 * Es SEUDONIMIZACIÓN, no anonimización: quien tenga APP_KEY puede calcular la
 * huella de un correo conocido. Rotar APP_KEY cambia las llaves (los contadores
 * en curso expiran con la ventana del limitador); APP_PREVIOUS_KEYS solo sirve
 * para descifrar, no para estas huellas.
 *
 * La normalización es una sola, aquí: minúsculas multibyte y sin espacios
 * alrededor.
 */
final class HuellaDeCuenta
{
    public static function paraLimitador(string $correo): string
    {
        return hash_hmac(
            'sha256',
            'limitador|'.mb_strtolower(trim($correo)),
            (string) config('app.key'),
        );
    }
}
```

Verificación VERDE: `./vendor/bin/pest tests/Support/HuellaDeCuentaTest.php` => `Tests: 5 passed`.
Commit local: `git commit --only -- src/Support/HuellaDeCuenta.php tests/Support/HuellaDeCuentaTest.php -m "Huella con clave del correo para el limitador de intentos (Ley 21.719)"`.

Criterios: clase `final`, un solo método público, sin dependencias nuevas, sin `sha1`.

## Tarea 2 — Usar `paraLimitador()` en `Ingresar::llaveDeCuenta()`

Archivos: crear `tests/Filament/LlaveDeCuentaDelLimitadorTest.php`, luego editar `src/Filament/Ingresar.php`.
(`tests/Filament/` no existe: crearlo; Pest.php ya hace `uses(TestCase::class)->in(__DIR__)` y cubre subdirectorios.)

### 2a. Test primero (ROJO antes del cambio)

```php
<?php

use Muni\Acceso\Filament\Ingresar;
use Muni\Acceso\Support\HuellaDeCuenta;

it('la llave del limitador por cuenta no contiene el SHA-1 del correo', function () {
    $llave = Ingresar::llaveDeCuenta('Victima@Ejemplo.test');

    expect($llave)->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'))
        ->and($llave)->not->toContain(sha1('victima@ejemplo.test'));
});

it('mayúsculas, espacios y letras no ASCII dan la misma llave', function () {
    expect(Ingresar::llaveDeCuenta('  NUÑEZ@Ejemplo.cl '))
        ->toBe(Ingresar::llaveDeCuenta('nuñez@ejemplo.cl'));
});

it('otra clave de aplicación da otra llave: un volcado de la caché no se revierte por diccionario', function () {
    config(['app.key' => 'clave-uno']);
    $uno = Ingresar::llaveDeCuenta('a@ejemplo.cl');
    config(['app.key' => 'clave-dos']);

    expect(Ingresar::llaveDeCuenta('a@ejemplo.cl'))->not->toBe($uno);
});

it('la llave no depende de la dirección de origen y conserva el prefijo', function () {
    expect(Ingresar::llaveDeCuenta('ana@graneros.cl'))->toStartWith('acceso-panel:cuenta:')
        ->and(Ingresar::llaveDeCuenta('ana@graneros.cl'))->not->toContain('ana');
});
```

Si `Muni\Acceso\Filament\Ingresar` no es el FQCN real, verificar con `grep -n "^namespace\|^class" src/Filament/Ingresar.php` y
usar el real. ROJO esperado antes del cambio: 1.ª (llave contiene sha1) y 3.ª (la llave actual no depende de la clave) fallan;
2.ª fallaba con `NUÑEZ` por `strtolower` (ASCII): también rojo; 4.ª puede ya pasar (aceptable, es regresión). Mínimo 3 rojos.
`./vendor/bin/pest tests/Filament/LlaveDeCuentaDelLimitadorTest.php` => `Tests: 3 failed, 1 passed` (aprox).

### 2b. Cambio mínimo

`src/Filament/Ingresar.php`, `use` (en orden alfabético con los existentes): `use Muni\Acceso\Support\HuellaDeCuenta;`
(si ya hay un `use Muni\Acceso\Support\…`, junto a él; el archivo está en `Muni\Acceso\Filament`, así que HuellaDeCuenta
no es del mismo namespace y necesita el `use`).

Reemplazar el docblock+cuerpo de `llaveDeCuenta()` (`:211-222`) por:

```php
    /**
     * La llave del tope por cuenta.
     *
     * Sin la IP a propósito: es lo que hace que el cupo sea de verdad por
     * cuenta y no por (cuenta, dirección). La normalización del correo y la
     * clave viven en HuellaDeCuenta, el único lugar donde se reduce un correo
     * a una huella, o «Ana@…» y «ana@…» serían dos cupos distintos para la
     * misma persona. Con clave, y no un SHA-1 del correo, para que un volcado
     * de la caché no se revierta por diccionario.
     */
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);
    }
```

NO tocar `llaveDelOrigen()` ni `authenticate()`.

Verificación VERDE: `./vendor/bin/pest tests/Filament/LlaveDeCuentaDelLimitadorTest.php` => `Tests: 4 passed`. Después la suite completa
(las baterías de `tests/Candados/` ejercitan el limitador de punta a punta): `./vendor/bin/pest` => todo en verde, sin pruebas rotas ni
omitidas nuevas. Confirmar que la prueba detecta el defecto: revertir temporalmente `llaveDeCuenta` al `sha1` (`git stash` está
vetado: editar a mano y deshacer) y ver ROJO; restaurar. Commit:
`git commit --only -- src/Filament/Ingresar.php tests/Filament/LlaveDeCuentaDelLimitadorTest.php -m "La llave del limitador por cuenta lleva clave, no SHA-1 del correo"`.

Nota de despliegue (va al CHANGELOG, Tarea 3): al actualizar, la llave cambia => los contadores en curso se reinician; expiran en
≤ `acceso.intentos.ventana_segundos` (60 s por omisión). Un atacante en pleno bloqueo recupera su cupo por una vez, como mucho
una ventana. No hay migración ni acción previa. Requiere `APP_KEY` definida (ya obligatoria en cualquier app Laravel).

## Tarea 3 — README y CHANGELOG

Archivos: `README.md` (`:164-171`), `CHANGELOG.md` (sección `## [Sin publicar]` > `### Seguridad`).
No hay prueba nueva: los cambios son documentales; `tests/ReadmeTest.php` debe seguir en verde (conservar las palabras
`llaveDeCuenta`, `llaveDelOrigen`, `rateLimit` en la sección).

1. `README.md` bloque de código `:166-171`: reemplazar el comentario y el cuerpo por

```php
// Dos llaves independientes. El correo (o el RUT) normalizado, para que
// «Ana@…» y «ana@…» no sean dos cupos, y reducido con HMAC y la clave de la
// aplicación (no un SHA-1 sin clave: la llave vive en la caché y se revierte
// por diccionario, Ley 21.719); la IP sola, sin la cuenta.
public static function llaveDeCuenta(string $correo): string
{
    return 'acceso-panel:cuenta:'.hash_hmac(
        'sha256',
        'limitador|'.mb_strtolower(trim($correo)),
        (string) config('app.key'),
    );
}
```
   (para quien porta a mano sin instalar el paquete; quien lo instala usa `Muni\Acceso\Support\HuellaDeCuenta::paraLimitador()`,
   idéntico resultado). Añadir bajo el bloque una frase: «Quien instale el paquete obtiene la misma llave con
   `Muni\Acceso\Support\HuellaDeCuenta::paraLimitador($correo)`; si la prueba de la app recalculaba el `sha1` de la llave, debe llamar
   a `Ingresar::llaveDeCuenta()` (la batería `IntentosDeAccesoAlPanel` ya lo hace).»
   `llaveDelOrigen` (`:174-176`) queda igual. La línea `:213` y `:227` hablan de la llave de FÁBRICA (`sha1(componente|método|IP)`):
   no se tocan.
2. `CHANGELOG.md`, bajo `## [Sin publicar]` / `### Seguridad`, añadir:
   - «La llave del tope por cuenta (`Ingresar::llaveDeCuenta()`) ya no es `sha1(correo)`: es HMAC-SHA256 con `APP_KEY` y prefijo de
     dominio (`Muni\Acceso\Support\HuellaDeCuenta::paraLimitador()`), para que un volcado de la caché no revele correos por diccionario
     (Ley 21.719; es seudonimización, no anonimización). La normalización pasa a `mb_strtolower`. **Al subir:** los contadores en
     curso se reinician (expiran en ≤ 60 s, `acceso.intentos.ventana_segundos`); no hay migración. Rotar `APP_KEY` también cambia las
     llaves. Si una app porta el limitador a mano (README), debe actualizar su copia.»
   - En la cabecera de versión pendiente, indicar «sale como v0.2.0 (en 0.x, `^0.1` no resuelve a 0.2: subir el constraint)». No
     renombrar `[Sin publicar]` a una versión (eso lo hace la publicación, fuera de alcance).

Verificación: `./vendor/bin/pest tests/ReadmeTest.php` => verde. Commit:
`git commit --only -- README.md CHANGELOG.md -m "Documenta la llave del limitador con HMAC y su efecto al actualizar"`.

## Verificación final (todo con `2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt`, desde el worktree)

```bash
./vendor/bin/pint --test                                          # esperado: PASS, sin archivos que corregir (si falla: ./vendor/bin/pint <rutas> y re-commitear)
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress     # esperado: [OK] No errors (nivel 8, sin baseline nueva)
./vendor/bin/pest                                                 # esperado: todo verde; incluye 5 + 4 pruebas nuevas
composer audit --no-dev --format=plain                           # esperado: sin avisos
red-team-fuzzer .                                                 # salida 1 = hallazgo alto: corregir
universal-pattern-detector --with-semgrep .                       # idem
git diff --stat origin/develop...HEAD                             # esperado: solo 6 archivos + (plan/verificacion ignorados o no)
git grep -n "sha1(strtolower" -- src README.md                    # esperado: sin resultados
```
`git diff --stat` debe listar exactamente: `src/Support/HuellaDeCuenta.php`, `src/Filament/Ingresar.php`,
`tests/Support/HuellaDeCuentaTest.php`, `tests/Filament/LlaveDeCuentaDelLimitadorTest.php`, `README.md`, `CHANGELOG.md`.
Nada de `.githooks/`, `composer.json`/`composer.lock`, `vendor/`.

Criterios de aceptación globales: (1) ninguna ruta de `src/` arma una llave con el correo sin clave; (2) la llave cambia con otra
`APP_KEY` (prueba); (3) dos escrituras del mismo correo (mayúsculas, espacios, `Ñ`) dan una sola llave; (4) la suite de baterías
(`tests/Candados`) sigue verde sin tocarla; (5) PHPStan 8 y Pint limpios.

## Fuera de alcance

- Publicar: NO push, NO PR, NO merge, NO tag `v0.2.0`, NO renombrar `[Sin publicar]`. (El push del repo está además bloqueado por el
  pin desactualizado de strix-guard; no usar `--no-verify`. La publicación es otra tarea, con autorización aparte.)
- Ejecutar migraciones en producción (no hay migraciones en este cambio) ni desplegar nada.
- Otros repos: las apps consumidoras/porteadoras (personas-graneros, atencionvecino y demás), `scaffold-laravel-filament-pwa`,
  `laravel-muni-candados`. No actualizar `composer.json` de ninguna app.
- `.githooks/` (incluido el ` M .githooks/strix-guard.sha256` ajeno de la raíz) y `composer.json`/`composer.lock` de este repo.
- `llaveDelOrigen()` (`sha1` de la IP): misma debilidad por diccionario sobre el espacio IPv4, pero es otro dato (IP) y otro diseño
  (`ip_hash` del scaffold usa SHA-256 con sal secreta); se anota para un plan aparte, no se mezcla.
- `paraRegistro()` y `cuenta_hash` en `activity_log`: este paquete no registra correos (`grep` sin resultados); viven en las apps.
- La llave de fábrica de danharrin (`livewire-rate-limiter:…`), que no incluye el correo.
- Cambios en la batería `src/Candados/CandadosDeAcceso.php` (usa `Ingresar::llaveDeCuenta()` como caja negra y no necesita cambio).

PLAN_LISTO
