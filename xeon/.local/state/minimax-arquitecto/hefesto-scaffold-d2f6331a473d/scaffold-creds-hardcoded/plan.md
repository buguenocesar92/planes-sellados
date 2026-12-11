He verificado todas las afirmaciones contra el código. A continuación, el plan corregido, punto por punto de la crítica.

---

# Plan de verificación: `verify/scaffold-creds-hardcoded`

> Resolución punto por punto de `critica-2.md`. Las objeciones críticas (1 y 2) se aplican como CAMBIOS obligatorios antes de toda otra tarea; las objeciones medias (3 y 4) se aplican como CAMBIOS en el cuerpo de las tareas respectivas; las objeciones bajas (5, 6, 7, 8) se aplican sólo donde el plan original las trataba.

## Diagnóstico

- **HEAD = `f916600`** sobre rama `verify/scaffold-creds-hardcoded` (rama dedicada, base `5224f82`).
- **Cherry-pick aplicado** (no se rehace): `a4fa195` ≡ `a3f8d76` del develop (fix compose sentinels) + `7b0c50e` ≡ `3c09a57` (endurecer tests). Stamp `f916600` es marcador, no revisión funcional.
- **`docker-compose.yml`** (179 líneas, leído completo):
  - `docker-compose.yml:45` → `      - DB_PASSWORD=${DB_PASSWORD:?Define DB_PASSWORD (≥32 chars). Ver docs/generacion-de-secretos.md}` (servicio `app`).
  - `docker-compose.yml:88` → `      - DB_PASSWORD=${DB_PASSWORD:?Define DB_PASSWORD (≥32 chars). Ver docs/generacion-de-secretos.md}` (servicio `worker`).
  - `docker-compose.yml:108` → `      MARIADB_PASSWORD: ${MARIADB_PASSWORD:?Define MARIADB_PASSWORD (≥32 chars). Ver docs/generacion-de-secretos.md}` (servicio `db`).
  - `docker-compose.yml:109` → `      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD:?Define MARIADB_ROOT_PASSWORD (≥32 chars, distinto). Ver docs/generacion-de-secretos.md}` (servicio `db`).
  - Sin ocurrencias literales `sistema_pass` ni `root_pass` en ninguna de las 179 líneas.
  - **Defaults silenciosos preservados fuera de scope** (la regex negativa sólo apunta a variables `*_PASSWORD`): `docker-compose.yml:27` (`BIND_HOST:-127.0.0.1`) y `docker-compose.yml:178` (`COMPOSER_AUTH_FILE:-./docker/composer-auth.placeholder`).
- **`tests/Dev/SinSecretosHardcodedEnComposeTest.php`** (67 líneas, leído completo): cinco `it(...)` cases.
  - Línea 38 usa `preg_match` (≥1), NO `preg_match_all` (=2): **debilidad documentada**. Si alguien borrara el sentinel de `docker-compose.yml:88` (worker) dejando sólo el de `app:45`, el test seguiría verde. La corrección es objeto de la Tarea 2.
  - Línea 65 regex negativa `/(?:DB|MARIADB|MARIADB_ROOT)_PASSWORD[\s=:]+\$\{[A-Z0-9_]+:-/m` no cubre `REDIS_PASSWORD` (correcto: `docker-compose.prod.yml:149` está fuera de scope).
- **`tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php`** (35 líneas, leído completo): un `it(...)` con `markTestSkipped` defensivo cuando `.env.example` no es legible (línea 18: `if (! is_readable($envPath))`). El mensaje del skip (líneas 23-27) cita `php bin/scaffold new --desde=scaffold-actualizado.json --overwrite-env-example`. **Hechos verificados**:
  - `generador/Consola/ComandoNew.php:104-122` (configure) declara exactamente 12 opciones: `--shared`, `--frontend`, `--db`, `--preset`, `--con`, `--port`, `--no-up`, `--no-git`, `--no-assets`, `--repos-locales`, `--desde`, `--dry-run`. **`--overwrite-env-example` no existe**; ni siquiera en `AYUDA` (líneas 35-61).
  - `scaffold-actualizado.json` no existe en el repo (verificado por Glob, 0 matches en cualquier subdirectorio versionado).
  - El mensaje miente al operador. La corrección es MUST (Tarea 6, antes opcional — promoción por Obj. 4).
- **`.env.example` no existe en el repo**. Verificado con `Glob **/.env*` desde `/home/cesar/Dev/personal/hefesto-scaffold` → 0 resultados. Coherente con `docs/generacion-de-secretos.md:79` ("este fix no toca ese archivo, solo el `docker-compose.yml`"). **El SKIP del test se debe a archivo inexistente, NO al sandbox del IDE** (Obj. 3 corrige el diagnóstico del borrador anterior).
- **`tests/Feature/CandadoDeCredencialesDePlantillaTest.php`** (42 líneas, leído completo): tres `it(...)` que usan `'sistema_pass'` literal como **fixture de prueba** del candado `CredencialesDePlantilla::comprobar()` en líneas 20, 29 y 38. Un `grep -r sistema_pass tests/` las cazaría como falso positivo (Tarea 7 anota; Obj. 7 NO renombra la fixture — fuera de scope).
- **`phpunit.xml:7-19`** declara tres testsuites: `Unit` (`tests/Unit`), `Feature` (`tests/Feature`), `Generador` (`tests/Generador`). **`tests/Dev/` no está declarado** (Obj. 1, CRÍTICO). Si Pest 4 NO auto-descubre `tests/Dev/`, los seis `it(...)` de los dos archivos quedan huérfanos: el plan cierra con exit 0 sin tests efectivos.
- **`tests/Pest.php:16-18`**: `pest()->extend(TestCase::class)->in('Feature', 'Generador');` — los tests de `tests/Dev/` corren con el `PHPUnit\Framework\TestCase` por defecto (aceptable: sólo leen texto y no requieren el bootstrap de Laravel).
- **`tools/dev/test-aislado.sh:156-174`**: invoca `./vendor/bin/pest -c /tmp/phpunit.xml "$@"`. Importante para la Tarea 0: el script (línea 170-171) hace `sed -e "s#<directory>\([a-z]\)#<directory>/app/\1#"` sobre la copia temporal. La captura `\([a-z]\)` toma la `t` inicial de `tests/Dev` (igual que con `tests/Unit`, etc.), así que cualquier `<testsuite name="Dev">` que el plan agregue se reescribirá a `<directory>/app/tests/Dev</directory>` correctamente en el contenedor.
- **`composer.json:43`**: `"pestphp/pest": "^4.7"`.
- **`tests/bootstrap.php:22-26`**: salvaguarda `DB_DATABASE` termina en `_test`. No afecta a los tests de `tests/Dev/` porque sólo leen texto.
- **`docs/generacion-de-secretos.md:39`** exige **≥ 32 caracteres**; **`:78`** declara "Docker Compose 2.x y superior (la sintaxis `${VAR:?mensaje}` es estándar)".
- **`docker-compose.prod.yml:149`** tiene `REDISCLI_AUTH: ${REDIS_PASSWORD:?…}` — fuera de scope; el test negativo de `docker-compose.yml` no lo apunta (correcto).

---

## Tarea 0 (PREREQUISITO, BLOQUEANTE): blindar que `tests/Dev/` se ejecute (Obj. 1)

**Por qué primero (CRÍTICO)**: si `phpunit.xml` no incluye `tests/Dev/`, los seis tests pueden pasar al vacío con exit 0 y cero tests efectivos. Esta tarea es **guardrail** y se aplica antes de CUALQUIER otra. Si no se cumple, **NO se sigue**; se modifica `phpunit.xml` y se reintenta.

**Archivos a modificar si falla**: `phpunit.xml`. Insertar entre `</testsuite>` del bloque `Generador` (línea 18) y `</testsuites>` (línea 19):

```xml
        <testsuite name="Dev">
            <directory>tests/Dev</directory>
        </testsuite>
```

### Verificación 0.1 — `--list-tests`

Comando exacto:

```bash
tools/dev/test-aislado.sh sin-secretos --list-tests
```

Salida esperada (los **6** nombres exactos, en este orden):

```
tests/Dev/SinSecretosHardcodedEnComposeTest.php
  no contiene literales de contraseña conocidos en docker-compose.yml
  DB_PASSWORD (servicios app y worker) está detrás de ${DB_PASSWORD:?…}
  MARIADB_PASSWORD (servicio db) está detrás de ${MARIADB_PASSWORD:?…}
  MARIADB_ROOT_PASSWORD (servicio db) está detrás de ${MARIADB_ROOT_PASSWORD:?…}
  ninguna contraseña usa default silencioso ${VAR:-…}
tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php
  .env.example no contiene literales de contraseña conocidos
```

**Si aparecen los 6** → continuar con Tarea 1.

**Si NO aparecen los 6** → **ABORTAR**:
1. Aplicar el bloque XML arriba en `phpunit.xml`.
2. Volver a correr `tools/dev/test-aislado.sh sin-secretos --list-tests`.
3. Sólo después de confirmar las 6 descripciones, continuar.

### Verificación 0.2 — corrida corta que confirme ejecución real (Obj. 8)

`--list-tests` puede listar sin ejecutar. Para confirmar que Pest realmente corre los seis `it`, se aplica un filtro acotado:

```bash
tools/dev/test-aislado.sh sin-secretos --filter SinSecretos
```

Salida esperada (mínimo; el detalle completo corresponde a Tareas 1-3):

```
PASS  tests/Dev/SinSecretosHardcodedEnComposeTest.php
  ✓ no contiene literales de contraseña conocidos en docker-compose.yml
  ✓ DB_PASSWORD (servicios app y worker) está detrás de ${DB_PASSWORD:?…}
  ✓ MARIADB_PASSWORD (servicio db) está detrás de ${MARIADB_PASSWORD:?…}
  ✓ MARIADB_ROOT_PASSWORD (servicio db) está detrás de ${MARIADB_ROOT_PASSWORD:?…}
  ✓ ninguna contraseña usa default silencioso ${VAR:-…}
SKIP  tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php
  ↪ .env.example no es legible desde esta sesión. …
```

Exit code esperado: 0 (Pest trata SKIP como éxito).

**Si PASS/SKIP no aparecen** (Pest corre 0 tests y devuelve 0): **ABORTAR** con el mismo protocolo XML que 0.1.

### Criterios de aceptación Tarea 0

1. `tools/dev/test-aislado.sh sin-secretos --list-tests` enumera los 6 nombres exactos arriba (no sólo algunos).
2. `tools/dev/test-aislado.sh sin-secretos --filter SinSecretos` ejecuta y emite PASS/SKIP reales (no exit 0 sin tests).
3. Si cualquiera falla: `phpunit.xml` queda modificado con el bloque `Dev`; ambos comandos se reejecutan y devuelven PASS antes de avanzar a Tarea 1.

> **NO VERIFICADO empíricamente** (sólo lectura; correr `--list-tests` exige el stack real). El operador debe ejecutar este paso ANTES de Tarea 1.

---

## Tarea 1: sentinels `${VAR:?…}` en `docker-compose.yml` — verificación estática

**Archivos a modificar**: ninguno. La tarea es **verificar** que el código commiteado coincide con el contrato del fix.

**Contrato del sentinel** (POSIX + Docker Compose v2+; coherente con `docs/generacion-de-secretos.md:78`):
- `${VAR:?msg}` aborta con código 1 y el mensaje **si la variable está `unset`**.
- `${VAR:=}` (vacía) **NO** dispara el fail-fast — por eso la guía exige ≥32 chars (no basta con definir vacía).

**Cuatro sentinels ya verificados en HEAD `f916600`**:

- `docker-compose.yml:45` — sentinel de `DB_PASSWORD` para servicio `app`.
- `docker-compose.yml:88` — sentinel de `DB_PASSWORD` para servicio `worker`.
- `docker-compose.yml:108` — sentinel de `MARIADB_PASSWORD` para servicio `db`.
- `docker-compose.yml:109` — sentinel de `MARIADB_ROOT_PASSWORD` para servicio `db`.

**Test literal commiteado** en `tests/Dev/SinSecretosHardcodedEnComposeTest.php:20-29`:

```php
it('no contiene literales de contraseña conocidos en docker-compose.yml', function (): void {
    $composePath = __DIR__ . '/../../docker-compose.yml';
    expect(file_exists($composePath))->toBeTrue();

    $contenido = file_get_contents($composePath);

    expect($contenido)
        ->not->toContain('sistema_pass')
        ->not->toContain('root_pass');
});
```

### Comando exacto de verificación (asume Tarea 0 verde)

```bash
tools/dev/test-aislado.sh sin-secretos --filter 'no contiene literales'
```

Salida esperada (un test verde):

```
PASS  tests/Dev/SinSecretosHardcodedEnComposeTest.php
  ✓ no contiene literales de contraseña conocidos en docker-compose.yml
```

### Criterios de aceptación Tarea 1

1. `grep -nE '\b(sistema_pass|root_pass)\b' docker-compose.yml` → **0 líneas**.
2. `grep -nE 'DB_PASSWORD\s*=\s*\$\{DB_PASSWORD\?:[^}]+\}' docker-compose.yml` → **2 líneas** (45 y 88).
3. `grep -nE 'MARIADB_PASSWORD:\s*\$\{MARIADB_PASSWORD\?:[^}]+\}' docker-compose.yml` → **1 línea** (108).
4. `grep -nE 'MARIADB_ROOT_PASSWORD:\s*\$\{MARIADB_ROOT_PASSWORD\?:[^}]+\}' docker-compose.yml` → **1 línea** (109).
5. El test `no contiene literales de contraseña conocidos en docker-compose.yml` pasa en verde.

---

## Tarea 2: endurecer regex de DB_PASSWORD a dos ocurrencias (`preg_match_all` → 2) — resuelve la debilidad del commit `7b0c50e`

**Por qué**: `tests/Dev/SinSecretosHardcodedEnComposeTest.php:38-40` usa `preg_match` (≥1). Esto NO cubre el compromiso explícito del fix ("DB_PASSWORD (servicios app y worker)"). Si alguien borrase `docker-compose.yml:88` dejando sólo `45`, el test seguiría verde.

**Archivos a modificar**: `tests/Dev/SinSecretosHardcodedEnComposeTest.php` — sustituir las líneas 31-40.

**Cambio exacto**:

Antes (literal commiteado, líneas 31-40):

```php
it('DB_PASSWORD (servicios app y worker) está detrás de ${DB_PASSWORD:?…}', function (): void {
    $composePath = __DIR__ . '/../../docker-compose.yml';
    $contenido = file_get_contents($composePath);

    // app/worker usan formato lista `- DB_PASSWORD=${...}`. El `-` inicial
    // puede estar presente (formato lista) o ausente; aceptamos ambos para
    // robustness.
    $pattern = '/^\s*-?\s*DB_PASSWORD\s*=\s*\$\{DB_PASSWORD\?:[^}]+\}/m';
    expect((bool) preg_match($pattern, $contenido))->toBeTrue();
});
```

Después:

```php
it('DB_PASSWORD (servicios app y worker) está detrás de ${DB_PASSWORD:?…}', function (): void {
    $composePath = __DIR__ . '/../../docker-compose.yml';
    $contenido = file_get_contents($composePath);

    // app/worker usan formato lista `- DB_PASSWORD=${...}`. El `-` inicial
    // puede estar presente (formato lista) o ausente; aceptamos ambos para
    // robustness. EXIGIMOS exactamente DOS coincidencias (app:45 y worker:88):
    // si alguien borrara el sentinel del worker dejando sólo el del app, el
    // test debe caer.
    $pattern = '/^\s*-?\s*DB_PASSWORD\s*=\s*\$\{DB_PASSWORD\?:[^}]+\}/m';
    expect(preg_match_all($pattern, $contenido))->toBe(2);
});
```

El cambio es de una línea: `(bool) preg_match(...)` → `preg_match_all(...)` y el `toBeTrue()` → `toBe(2)`.

### Comando exacto de verificación

```bash
tools/dev/test-aislado.sh sin-secretos --filter 'DB_PASSWORD'
```

Salida esperada (un test verde):

```
PASS  tests/Dev/SinSecretosHardcodedEnComposeTest.php
  ✓ DB_PASSWORD (servicios app y worker) está detrás de ${DB_PASSWORD:?…}
```

### Prueba de regresión (verifica que el endurecimiento rompe de verdad; Obj. 5)

Aplica la corrección del Obj. 5 (capturar `rc=$?` explícitamente, no fiarse del `&&`/`||`):

```bash
cd /home/cesar/Dev/personal/hefesto-scaffold
cp docker-compose.yml docker-compose.yml.bak
sed -i.bak '88d' docker-compose.yml

tools/dev/test-aislado.sh sin-secretos --filter 'DB_PASSWORD' >/tmp/p.out 2>&1
rc=$?

mv docker-compose.yml.bak docker-compose.yml

if [ "$rc" -eq 0 ]; then
    echo "BUG: el test sigue verde con una sola ocurrencia (endurecimiento NO funciona)"
    exit 1
fi
echo "OK: endurecimiento funciona (pest cayó al eliminar línea 88, rc=$rc)"
```

Salida esperada: `rc≠0`, el bloque `if` NO se ejecuta, y se imprime `OK: endurecimiento funciona …`.

Si por error el bloque `if` se ejecuta e imprime `BUG…`, el endurecimiento falló: **ABORTAR** y pedir CAMBIOS.

### Criterios de aceptación Tarea 2

1. `expect(preg_match_all($pattern, $contenido))->toBe(2);` está en `tests/Dev/SinSecretosHardcodedEnComposeTest.php` (líneas 31-40).
2. El test `DB_PASSWORD (servicios app y worker)…` pasa en verde sobre HEAD `f916600`.
3. La prueba de regresión (eliminar línea 88) devuelve rc≠0 y se imprime `OK:`.

---

## Tarea 3: sentinels de `db` y regex negativa del `:-` — verificación pura

**Archivos a modificar**: ninguno. La tarea es verificación.

**Tres tests literales commiteados** en `tests/Dev/SinSecretosHardcodedEnComposeTest.php:42-67`:

- `it('MARIADB_PASSWORD (servicio db) está detrás de ${MARIADB_PASSWORD:?…}'…)` — regex `'/^\s*MARIADB_PASSWORD:\s*\$\{MARIADB_PASSWORD\?:[^}]+\}/m'`, `preg_match` → `true`.
- `it('MARIADB_ROOT_PASSWORD (servicio db) está detrás de ${MARIADB_ROOT_PASSWORD:?…}'…)` — regex análogo, `preg_match` → `true`.
- `it('ninguna contraseña usa default silencioso ${VAR:-…}'…)` — regex `/(?:DB|MARIADB|MARIADB_ROOT)_PASSWORD[\s=:]+\$\{[A-Z0-9_]+:-/m`, `preg_match` → `false`. No apunta a `REDIS_PASSWORD` (correctamente fuera de scope).

### Comando exacto de verificación

```bash
tools/dev/test-aislado.sh sin-secretos --filter 'MARIADB|ninguna contraseña'
```

Salida esperada (3 tests verdes):

```
PASS  tests/Dev/SinSecretosHardcodedEnComposeTest.php
  ✓ MARIADB_PASSWORD (servicio db) está detrás de ${MARIADB_PASSWORD:?…}
  ✓ MARIADB_ROOT_PASSWORD (servicio db) está detrás de ${MARIADB_ROOT_PASSWORD:?…}
  ✓ ninguna contraseña usa default silencioso ${VAR:-…}
```

### Criterios de aceptación Tarea 3

1. `grep -nE 'MARIADB_PASSWORD:\s*\$\{MARIADB_PASSWORD\?:[^}]+\}' docker-compose.yml` → **1 línea** (108).
2. `grep -nE 'MARIADB_ROOT_PASSWORD:\s*\$\{MARIADB_ROOT_PASSWORD\?:[^}]+\}' docker-compose.yml` → **1 línea** (109).
3. `grep -nE '(?:DB|MARIADB|MARIADB_ROOT)_PASSWORD[\s=:]+\$\{[A-Z0-9_]+:-' docker-compose.yml` → **0 líneas**.
4. Los 3 tests pasan en verde.

---

## Tarea 4: el sentinel `:?` realmente aborta `docker compose` — verificación funcional

**Archivos a modificar**: ninguno.

Esta tarea es la verificación dinámica — la estática (Tareas 1-3) sólo prueba regex, no que el motor de Compose aborte.

### Sub-tarea 4A — Negativa: sin variables, el motor aborta

Comandos exactos:

```bash
cd /home/cesar/Dev/personal/hefesto-scaffold
unset DB_PASSWORD MARIADB_PASSWORD MARIADB_ROOT_PASSWORD
docker compose config 2>&1 | tee /tmp/compose.config.unset
echo "exit=$?"
```

Salida esperada: `exit=1`, y stderr contiene `DB_PASSWORD` o `MARIADB_PASSWORD` seguido de `Define`:

```
Error: DB_PASSWORD: Define DB_PASSWORD (≥32 chars). Ver docs/generacion-de-secretos.md
```

**Si caso devuelve `exit=0`**: el sentinel **no aborta** en esta versión de Compose → **ABORTAR** y pedir CAMBIOS antes de seguir.

### Sub-tarea 4B — Positiva: con variables, el motor pasa

Comandos exactos:

```bash
cd /home/cesar/Dev/personal/hefesto-scaffold
DB_PASSWORD="$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)" \
MARIADB_PASSWORD="$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)" \
MARIADB_ROOT_PASSWORD="$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)" \
docker compose config > /tmp/compose.config.set
echo "exit=$?"
```

Salida esperada: `exit=0`. El archivo `/tmp/compose.config.set` se crea (NO imprimir contenido: contiene los secretos). Sólo se archiva.

### Sub-tarea 4C — Negativa del negativo: con `:-` el motor NO aborta (Obj. 2)

**Por qué es crítico**: si el plan original usara `sed 's/${DB_PASSWORD:?/${DB_PASSWORD:-/'` **sin flag `g`**, sólo se transformaría la primera ocurrencia (línea 45); la línea 88 conservaría `:?` y el motor abortaría al validar el servicio `worker`. El exit=0 del plan anterior NO se cumpliría. La corrección del Obj. 2 es usar `sed -g` (global) sobre los **cuatro sentinels** en una pasada.

Comando corregido:

```bash
cd /home/cesar/Dev/personal/hefesto-scaffold
sed -e 's/${DB_PASSWORD:?/${DB_PASSWORD:-/g' \
    -e 's/${MARIADB_PASSWORD:?/${MARIADB_PASSWORD:-/g' \
    -e 's/${MARIADB_ROOT_PASSWORD:?/${MARIADB_ROOT_PASSWORD:-/g' \
    docker-compose.yml > /tmp/compose.broken.yml

grep -c '\${[A-Z_]*PASSWORD:-' /tmp/compose.broken.yml
```

Salida esperada del `grep -c`: **4** (las cuatro sustituciones aplicadas). Si devuelve <4, el sed no fue global y la prueba es inválida → repetir.

Continuar:

```bash
DB_PASSWORD="$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)" \
MARIADB_PASSWORD="$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)" \
MARIADB_ROOT_PASSWORD="$(openssl rand -base64 48 | tr -d '\n=' | head -c 48)" \
docker compose -f /tmp/compose.broken.yml config >/dev/null 2>&1
echo "exit=$?"
rm /tmp/compose.broken.yml
```

Salida esperada: `exit=0` (con default silencioso `:-` el motor no aborta — **esto confirma que el `?:` del commit es lo único que sostiene la verificación**, y por qué la regex negativa de Tarea 3 es necesaria).

### Criterios de aceptación Tarea 4

1. **4A**: `exit≠0`; stderr contiene al menos uno de `DB_PASSWORD`, `MARIADB_PASSWORD`, `MARIADB_ROOT_PASSWORD` seguido de `Define`.
2. **4B**: `exit=0`; `/tmp/compose.config.set` queda escrito (no se imprime).
3. **4C**: `grep -c` devuelve **4**; `exit=0` con el compose broken. Diferencia entre 4A y 4C demuestra que el endurecimiento contra `:-` **es** necesario.
4. Ningún comando imprime secretos reales a stdout.

---

## Tarea 5: el SKIP del sister-test `.env.example` se debe a archivo inexistente, no al sandbox (Obj. 3)

**Archivos a modificar**: ninguno.

### Hecho verificado

- `Glob **/.env*` desde `/home/cesar/Dev/personal/hefesto-scaffold` → **0 matches**.
- Coherente con `docs/generacion-de-secretos.md:79`: "este fix no toca ese archivo, solo el `docker-compose.yml`".
- Por tanto `is_readable(__DIR__ . '/../../.env.example')` (línea 18 del test) devuelve `false` y se ejecuta `markTestSkipped` (líneas 23-27). **El SKIP no es por sandbox del IDE**, sino por archivo no versionado.

### Test literal commiteado (no se modifica en esta tarea; sólo se valida su comportamiento)

`tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php:15-35`:

```php
it('.env.example no contiene literales de contraseña conocidos', function (): void {
    $envPath = __DIR__ . '/../../.env.example';

    if (! is_readable($envPath)) {
        $this->markTestSkipped(
            '.env.example no es legible desde esta sesión. '.
            'Para regenerarlo: '.
            'php bin/scaffold new --desde=scaffold-actualizado.json --overwrite-env-example',
        );
    }

    $contenido = file_get_contents($envPath);

    expect($contenido)
        ->not->toContain('sistema_pass')
        ->not->toContain('root_pass');
});
```

### Comando exacto de verificación

```bash
tools/dev/test-aislado.sh sin-secretos --filter 'no contiene literales de contraseña conocidos en docker-compose|no contiene literales de contraseña conocidos'
```

Salida esperada (un test PASS + un SKIP):

```
PASS  tests/Dev/SinSecretosHardcodedEnComposeTest.php
  ✓ no contiene literales de contraseña conocidos en docker-compose.yml
SKIP  tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php
  ↪ .env.example no es legible desde esta sesión. Para regenerarlo: php bin/scaffold new --desde=scaffold-actualizado.json --overwrite-env-example
```

Exit code: 0 (Pest trata SKIP como éxito). **Importante**: el mensaje del SKIP cita el flag ficticio (miente). La corrección del mensaje es la Tarea 6 (MUST).

### Criterios de aceptación Tarea 5

1. El test corre sin fallar: **SKIP** por archivo inexistente.
2. Queda declarado explícitamente en el reporte de cierre que `.env.example:87` queda **NO VERIFICADO** en esta sesión (no se emite veredicto positivo sobre su contenido).
3. Cuando `.env.example` vuelva a versionarse (sesión futura): `grep -nE '\b(sistema_pass|root_pass)\b' .env.example` debe devolver **0 líneas** o aplicar CAMBIOS.

---

## Tarea 6 (MUST, NO opcional): corregir el mensaje del SKIP — resuelve Obj. 4

**Por qué MUST**: el mensaje actual del skip cita `php bin/scaffold new --desde=scaffold-actualizado.json --overwrite-env-example`. **Verificado contra `generador/Consola/ComandoNew.php:104-122`** (configure, líneas 104-122): NO existe la opción `--overwrite-env-example`. **Verificado además** que `scaffold-actualizado.json` no existe en el repo (Glob 0 matches). El mensaje es una falsedad operativa: si el operador lo copia y lo ejecuta, falla. Es **obligatorio** corregir el mensaje.

**Archivos a modificar**: `tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php`.

**Cambio exacto** (sustituir las líneas 22-27 del bloque `markTestSkipped`):

Antes (literal commiteado):

```php
        if (! is_readable($envPath)) {
            // Al ejecutar tests desde un worktree o sesión sin acceso, skip explícito:
            // el operador debe correr el test desde una sesión donde `.env.example`
            // sea legible. El scaffold nuevo (>=2026-10-19) ya no versiona ese
            // literal, pero los proyectos generados antes pueden haberlo copiado.
            $this->markTestSkipped(
                '.env.example no es legible desde esta sesión. '.
                'Para regenerarlo: '.
                'php bin/scaffold new --desde=scaffold-actualizado.json --overwrite-env-example',
            );
        }
```

Después:

```php
        if (! is_readable($envPath)) {
            // `.env.example` no está versionado en este scaffold (verificado con
            // Glob, 2026-10-19: 0 matches). Algunos proyectos generados antes de
            // ese día pueden haberlo copiado desde el scaffold viejo. Para
            // regenerarlo o sobreescribirlo consultá `docs/generacion-de-secretos.md`
            // o ejecutá `php bin/scaffold new --help` para ver los flags vigentes.
            $this->markTestSkipped(
                '.env.example no está versionado (o no es legible) en este checkout. '.
                'Para regenerarlo: docs/generacion-de-secretos.md, '.
                'o `php bin/scaffold new --help` para los flags vigentes del generador.',
            );
        }
```

### Verificación opcional (informativa, no modifica nada)

```bash
php bin/scaffold new --help 2>&1 | grep -q 'overwrite-env-example' \
  && echo "Flag existe; considerar restaurar la nota específica" \
  || echo "Flag NO existe; el mensaje genérico es correcto"
```

Salida esperada: `Flag NO existe; …`. Si llegase a imprimir `Flag existe`, es una regresión y debe revisarse la lista de opciones del `ComandoNew` antes de avanzar.

### Comando exacto de verificación del fix

```bash
tools/dev/test-aislado.sh sin-secretos --filter 'no contiene literales de contraseña conocidos en docker-compose|no contiene literales de contraseña conocidos'
```

Salida esperada (el SKIP ahora lleva el mensaje genérico):

```
SKIP  tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php
  ↪ .env.example no está versionado (o no es legible) en este checkout. Para regenerarlo: …
```

Exit code: 0.

### Criterios de aceptación Tarea 6

1. `tests/Dev/SinSecretosHardcodedEnEnvExampleTest.php:22-31` ya **no menciona** el flag `--overwrite-env-example` ni el archivo `scaffold-actualizado.json`.
2. El test sigue corriendo como SKIP (porque `.env.example` sigue sin existir).
3. La nota informativa del `--help` imprime `Flag NO existe; …` (archivo en bitácora).

---

## Tarea 7: anotar `'sistema_pass'` como fixture intencional en `CandadoDeCredencialesDePlantillaTest.php` (Obj. 7 aplicado con anotación)

**Por qué**: `tests/Feature/CandadoDeCredencialesDePlantillaTest.php:20, 29, 38` usan `'sistema_pass'` literal como **fixture** para ejercitar el camino de fallo del candado `CredencialesDePlantilla::comprobar()`. La Obj. 7 señala la fragilidad (un `grep -r sistema_pass tests/` la cazaría como falso positivo y un agente futuro podría borrarla); **NO renombramos la fixture** (fuera de scope), pero añadimos docblock que la blinda explícitamente.

**Archivos a modificar**: `tests/Feature/CandadoDeCredencialesDePlantillaTest.php`.

**Cambio exacto** (sustituir el docblock de las líneas 5-15):

Antes:

```php
/**
 * El candado que impide que la contraseña del «.env.example» llegue a producción
 * tiene que distinguir un arranque real de uno de instalación.
 *
 * `composer install` dispara `package:discover`, que arranca la aplicación
 * cuando todavía no hay «.env»: sin él, APP_ENV toma su valor por defecto, que
 * es «production», y el candado tumbaba el propio install —en el CI y en el
 * build de la imagen— con un error que hablaba de la base de datos y despistaba.
 * La señal de que no hay instalación que proteger es que no hay clave de
 * aplicación: sin ella este sistema no sirve una sola petición.
 */
```

Después:

```php
/**
 * El candado que impide que la contraseña del «.env.example» llegue a producción
 * tiene que distinguir un arranque real de uno de instalación.
 *
 * `composer install` dispara `package:discover`, que arranca la aplicación
 * cuando todavía no hay «.env»: sin él, APP_ENV toma su valor por defecto, que
 * es «production», y el candado tumbaba el propio install —en el CI y en el
 * build de la imagen— con un error que hablaba de la base de datos y despistaba.
 * La señal de que no hay instalación que proteger es que no hay clave de
 * aplicación: sin ella este sistema no sirve una sola petición.
 *
 * NOTA: las literales `'sistema_pass'` que aparecen debajo (líneas 20, 29, 38)
 * son FIXTURES INTENCIONALES (no credenciales reales) para ejercitar el camino
 * de fallo del candado `CredencialesDePlantilla::comprobar()`. Un barrido global
 * con `grep -r sistema_pass tests/` las va a marcar como falso positivo — no
 * las limpies sin entender que son la entrada del test, no una credencial
 * filtrada. Análogamente para cualquier futuro renombrado de credenciales
 * literales en estos tests: coordiná con el candado antes de mover.
 */
```

### Comando exacto de verificación

```bash
tools/dev/test-aislado.sh sin-secretos --filter CandadoDeCredencialesDePlantilla
```

Salida esperada (3 tests verdes, sin colisión con el guard `DB_DATABASE` de `tests/bootstrap.php:22-26`, ya que este archivo testea `CredencialesDePlantilla::comprobar()` directamente):

```
PASS  tests/Feature/CandadoDeCredencialesDePlantillaTest.php
  ✓ no tumba la instalación: sin clave de aplicación no hay nada que proteger
  ✓ en una instalación de verdad sí frena la contraseña de la plantilla
  ✓ fuera de producción no se mete
```

Exit code: 0.

### Criterios de aceptación Tarea 7

1. El docblock ampliado menciona explícitamente que `'sistema_pass'` es fixture intencional.
2. Los 3 tests pasan en verde.

---

## Tarea 8: ejecutar la batería completa como cierre

### Comandos

```bash
# 8.1 — Candado compose (.env.example SKIP es aceptable)
tools/dev/test-aislado.sh sin-secretos --filter SinSecretos

# 8.2 — Candado de credenciales de plantilla
tools/dev/test-aislado.sh sin-secretos --filter CandadoDeCredencialesDePlantilla
```

### Salida agregada esperada

- **8.1**: 5 tests verdes del archivo compose + 1 SKIP del archivo env. Exit 0.
- **8.2**: 3 tests verdes. Exit 0.
- Total: 8 verdes + 1 SKIP, exit 0 en ambos casos.

### Criterio de aceptación Tarea 8

- Los dos comandos terminan con exit 0 y los nombres listados arriba.
- Si Tarea 0 no se ejecutó antes, los tests de `tests/Dev/` no aparecen → **ABORTAR** y volver a Tarea 0.

---

## Fuera de alcance

1. **Cherry-pick ya aplicado** (HEAD = `f916600`). No se vuelve a aplicar.
2. **Stamp `f916600`** — sólo marcador, no requiere revisión funcional.
3. **`.env.example:87`** — pendiente manual fuera de esta sesión (de hecho, el archivo ni siquiera está versionado). El sister-test ya tiene `markTestSkipped` defensivo (Tarea 5) y su mensaje se corrige (Tarea 6 MUST). Cualquier verificación real del contenido sigue siendo NO VERIFICABLE hasta que `.env.example` vuelva a versionarse.
4. **`tests/Feature/CandadoDeCredencialesDePlantillaTest.php`** — no se reescribe su lógica. Sólo se amplía el docblock (Tarea 7).
5. **`docker-compose.prod.yml:149`** (`REDIS_PASSWORD`) — fuera de scope. La Obj. 6 propuso ampliar la regex a `REDIS_PASSWORD`; queda anotado como iteración futura (no se aplica por defecto).
6. **Default silencioso en variables no-credencial** — `docker-compose.yml:27` (`BIND_HOST:-127.0.0.1`) y `docker-compose.yml:178` (`COMPOSER_AUTH_FILE:-./docker/composer-auth.placeholder`) **se preservan tal cual**. La regex negativa del test 5 sólo caza `(DB|MARIADB|MARIADB_ROOT)_PASSWORD`, no las toca.
7. **`presets/**`, `generador/**`, `docs/`, `.ai/`, `.claude/`, `recordatorios/`** — ninguno se toca. La propagación del cambio a esos árboles (si algún preset copia `docker-compose.yml` literal) es otro slug separado.
8. **`bin/scaffold`** — NO se modifica; sólo se ejecuta `--help` en Tarea 6 para diagnóstico del flag inexistente.
9. **`docs/generacion-de-secretos.md`** — sólo se cita; coherente con los sentinels (verificado: ≥32 chars en línea 39; sintaxis `${VAR:?}` aceptada en línea 78).
10. **`tests/bootstrap.php`**, **`tests/Pest.php`** — intactos.
11. **`docker/composer-auth.placeholder`, `Dockerfile`, `docker-entrypoint.sh`, `docker/docker-entrypoint.prod.sh`** — intactos. El secreto de Composer viaja por BuildKit (`--mount=type=secret`), no por ENV.
12. **Endurecer el regex del test positivo para exigir mensaje informativo** (Obj. 6, BAJA) — NO se aplica por defecto. Queda anotado como iteración futura.
13. **Renombrar la fixture `'sistema_pass'` a `'<SISTEMA_PASS_FIXTURE>'`** (Obj. 7 en su versión "blinda") — NO se aplica por defecto. Sólo se amplía el docblock en Tarea 7.
14. **No revelar valores de secretos**: este plan NUNCA imprime, cita ni resume contraseñas reales (ni `MARIADB_PASSWORD`, ni `MARIADB_ROOT_PASSWORD`, ni `DB_PASSWORD`, ni `REDIS_PASSWORD`); sólo se mencionan por nombre de variable. Los comandos de la Tarea 4 que setean variables usan `openssl rand -base64 48` y la salida se redirige a `/tmp/compose.config.set` — **NO** se imprime el contenido. Los comandos de prueba (4C) también pisan el `docker-compose.yml` con `sed -e …g` sobre `/tmp/compose.broken.yml`, no tocan el archivo versionado. La Tarea 2 usa `cp` + `sed -i.bak` y restaura con `mv`; en la rama la restauración es incondicional.

---

### Objeciones incorporadas (resumen, Obj. 1-8)

| Obj | Severidad | Resolución |
|---|---|---|
| 1 | CRÍTICO | Tarea 0 pasa a PREREQUISITO BLOQUEANTE con doble verificación (`--list-tests` + corrida corta). Protocolo ABORTAR + modificar `phpunit.xml` si falla. |
| 2 | CRÍTICO | Tarea 4C usa `sed -e …g` (global) sobre los tres nombres de variable; verifica `grep -c == 4` antes de invocar compose. |
| 3 | MEDIO | Tarea 5 reformulada: el SKIP es por archivo inexistente (verificado con Glob 0 matches), no por sandbox. |
| 4 | MEDIO | Tarea 6 promovida a MUST (antes opcional). Mensaje del skip corregido. Verificación independiente de la no-existencia del flag en `ComandoNew.php:104-122`. |
| 5 | BAJO | Tarea 2 usa captura explícita `rc=$?` + `mv` siempre; bloque `if` independiente del exit code de las ramas compuestas. |
| 6 | BAJO | NO se aplica; sólo anotado como iteración futura (Fuera de alcance §12). |
| 7 | BAJO | NO se renombra la fixture; docblock ampliado (Tarea 7) la blinda explícitamente. Anotado en Fuera de alcance §13. |
| 8 | BAJO | Tarea 0 añade corrida corta con `--filter SinSecretos` además de `--list-tests`. |

PLAN_LISTO
