Ya tengo lo necesario y estoy escribiendo el plan.

# Plan: pulido HuellaDeCuenta v2, ronda 2 (dispositivos-graneros, 2026-10-29)

## Diagnóstico

Lo ya cumplido en la ronda 1 (commits `77f2947` y `6b84290`). **No se toca:**
- La guarda de `app/Filament/Pages/Auth/Ingresar.php:242-244` (`if (! is_string($correo) || trim($correo) === '') { return 'acceso-panel:cuenta:sin-correo'; }`).
- `JSON_THROW_ON_ERROR` en `database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php:111`.

Lo que la revisión 1 marcó como pendiente:

1. **El test no distingue el código nuevo del viejo.**
   - `tests/Feature/LlaveDeCuentaDelLimitadorTest.php:28-39` pone `app.key = ''` y asume que llamar al helper lanzaría `RuntimeException`. Es falso.
   - `app/Support/Seguridad/HuellaDeCuenta.php:37-45`: `paraRegistro` y `paraLimitador` llaman primero a `normalizar()`, que con `''` lanza `InvalidArgumentException` (línea 70). Solo después llegan a `hmac()` → `clave()` (línea 78).
   - Por eso el código viejo, que pasaba `''` al helper y atrapaba `InvalidArgumentException`, también daba `…sin-correo`. Ninguna prueba de comportamiento puede separarlos mientras el helper valide el correo antes que la clave.
   - **Decisión:** el helper lee y valida la clave antes de normalizar. Coincide con su propio docblock (`HuellaDeCuenta.php:26`: «sin una APP_KEY utilizable no se calcula ninguna huella»).
2. **`.githooks/strix-guard.sha256` está modificado y sin commitear.** Ya lo estaba al empezar esta ronda (`git status`) y no se sabe quién lo cambió. Es el pin que `.githooks/pre-push:85-90` compara con el sha256 del escáner.
3. **`verificacion.txt`** (`.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt`) tiene varios problemas:
   - La línea 1 es un hash suelto sin explicación.
   - La corrida filtrada de Pest falló con `--no-ansi` (Pest 4.7.8 / PHPUnit 12.5.33 no la aceptan; la opción válida es `--colors=never`).
   - No hay evidencia de MariaDB.
   - Los 3 fallos de la suite no tienen salida completa ni comparación contra la base `6a336fb`.
4. **Callers del helper afectados por el cambio de orden.** Todos atrapan solo `InvalidArgumentException`, así que con la clave vacía y correo vacío ahora propagan `RuntimeException`. Es el comportamiento deseado (falla cerrado):
   - `app/Listeners/RegistrarAcceso.php:59-65`
   - `Ingresar.php:248-252`
   - la migración, líneas 97-102. La migración no cambia de comportamiento con clave válida. El test `SeudonimizarCorreosDelRegistroTest.php:164-171` (sin filas → no exige clave) sigue valiendo, porque el `SELECT` de la línea 55 no trae filas sin `"cuenta"`.

## Cambios al plan

- La revisión 1 es la ronda 1 y **no marca ningún ítem como [REPETIDO]**. Aun así, reescribo los 5 ítems como pasos literales con comandos y salida esperada.
- **Tarea 1 (cambia el alcance, no el criterio):**
  - El plan anterior pedía que el test distinguiera el código viejo «mockeando o con `app.key` vacía». Con el helper actual eso es imposible: es `final`, todo es estático y el orden normalizar→clave hace que ambas versiones se comporten igual. Por eso se agrega un cambio mínimo al helper: validar la clave primero.
  - El criterio original («el test falla si se quita la guarda») se mantiene y ahora se comprueba con un comando.
  - El caso `'espacio Unicode'` sale del dataset con clave vacía, porque pasa la guarda a propósito, y va a un test propio con clave válida.
- **Tarea 3:** la verificación pasa a ser un script único con comandos y salidas exactas. Se agregan la comparación de fallos contra `6a336fb` y el registro de MariaDB.
- **`strix-guard.sha256`:** no se restaura con `git checkout`, porque podría borrar un cambio del usuario. Se deja sin commitear y documentado en `verificacion.txt` (la revisión acepta esta vía).

---

## Tarea 0: preparar `verificacion.txt` y documentar `strix-guard.sha256`

**Archivos:** solo `.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt`, que se reescribe desde cero. No tocar `.githooks/`.

Pasos (desde la raíz del repo `/home/cesar/Dev/muni/dispositivos-graneros`, en bash):

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
V=.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt
: > "$V"   # vacía el archivo: elimina el hash suelto de la línea 1
{
  echo '## Tarea 0: estado de .githooks/strix-guard.sha256'
  echo 'Ya estaba modificado y sin commitear antes de esta ronda. Esta tarea NO lo cambia, NO lo commitea y NO lo restaura: lo decide el usuario.'
  echo '$ git diff -- .githooks/strix-guard.sha256'
} >> "$V"
git diff -- .githooks/strix-guard.sha256 2>&1 | tee -a "$V"
```

**Criterios de aceptación**
- `head -1 "$V"` imprime exactamente `## Tarea 0: estado de .githooks/strix-guard.sha256`.
- `git status --porcelain .githooks/` sigue imprimiendo exactamente ` M .githooks/strix-guard.sha256`, sin cambios respecto al inicio.

---

## Tarea 1: el helper valida la clave antes que el correo, y los tests lo distinguen (TDD)

**Archivos a modificar, y solo estos:**
- `tests/Feature/HuellaDeCuentaTest.php`: agregar un test.
- `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`: reemplazar el archivo entero.
- `app/Support/Seguridad/HuellaDeCuenta.php`: el orden de la clave y el docblock.

### Paso 1.1: tests primero

**a)** En `tests/Feature/HuellaDeCuentaTest.php`, insertar **inmediatamente después de la línea 80** (el `})->with([... 'BOM y em-space' ...]);`) una línea en blanco y este test:

```php

it('sin clave utilizable lanza RuntimeException aunque el correo esté vacío: la clave se valida primero', function (string $correo) {
    config(['app.key' => '']);

    expect(fn () => HuellaDeCuenta::paraRegistro($correo))->toThrow(RuntimeException::class, 'APP_KEY ausente o vacía')
        ->and(fn () => HuellaDeCuenta::paraLimitador($correo))->toThrow(RuntimeException::class, 'APP_KEY ausente o vacía');
})->with(['vacío' => [''], 'espacios' => ['   '], 'NBSP' => ["\u{00A0}"]]);
```

**b)** Reemplazar **todo** el contenido de `tests/Feature/LlaveDeCuentaDelLimitadorTest.php` por esto:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\HuellaDeCuenta;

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

it('un correo ausente, vacío o que no es texto usa la llave fija sin llamar a la huella', function (mixed $correo) {
    // HuellaDeCuenta valida la clave antes que el correo: con la clave vacía,
    // cualquier llamada lanza RuntimeException, que llaveDeCuenta no atrapa.
    // Si la guarda no cortara antes, este test fallaría.
    config(['app.key' => '']);

    expect(Ingresar::llaveDeCuenta($correo))->toBe('acceso-panel:cuenta:sin-correo');
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'espacios' => ['   '],
    'arreglo' => [['a@ejemplo.cl']],
    'número' => [42],
]);

it('un correo de solo espacios Unicode pasa la guarda y cae en la llave fija', function (string $correo) {
    // trim() no recorta NBSP ni BOM: llega a la huella, que lo normaliza a vacío.
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    expect(Ingresar::llaveDeCuenta($correo))->toBe('acceso-panel:cuenta:sin-correo');
})->with([
    'NBSP' => ["\u{00A0}"],
    'BOM y em-space' => ["\u{FEFF}\u{2003}"],
]);

it('con un correo de verdad y sin clave de aplicación lanza en vez de usar una llave vacía', function () {
    config(['app.key' => '']);

    expect(fn () => Ingresar::llaveDeCuenta('a@ejemplo.cl'))->toThrow(RuntimeException::class);
});
```

**c)** Correr el **rojo** y guardarlo:

```bash
V=.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt
echo '## Tarea 1: rojo (tests nuevos, helper sin cambiar)' >> "$V"
echo '$ vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php --colors=never' >> "$V"
vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php --colors=never 2>&1 | tee -a "$V"
```

**Salida esperada:** `Tests:    3 failed, 20 passed`. Los 3 fallos son el test nuevo `…la clave se valida primero` con los datos `vacío`, `espacios` y `NBSP`; se lanza `InvalidArgumentException` en vez de `RuntimeException`. Si falla otra cosa, **detenerse y reportar**: no tocar más.

### Paso 1.2: cambiar el helper

En `app/Support/Seguridad/HuellaDeCuenta.php`:

**a)** Reemplazar las líneas 37-45 (los dos métodos públicos) exactamente por:

```php
    public static function paraRegistro(string $correo): string
    {
        $clave = self::clave();

        return self::hmac(self::normalizar($correo), $clave);
    }

    public static function paraLimitador(string $correo): string
    {
        $clave = self::clave();

        return self::hmac('limitador|'.self::normalizar($correo), $clave);
    }
```

**b)** Reemplazar el método `hmac` (líneas 76-79) exactamente por:

```php
    private static function hmac(string $mensaje, string $clave): string
    {
        return hash_hmac('sha256', $mensaje, $clave);
    }
```

**c)** En el docblock, reemplazar las líneas 26-28:

```
 * Falla cerrado: sin una APP_KEY utilizable no se calcula ninguna huella (un
 * HMAC con clave vacía sería atacable por diccionario), y un correo vacío tras
 * normalizar no tiene huella. Quien llama decide qué hacer con "sin correo".
```

por:

```
 * Falla cerrado: sin una APP_KEY utilizable no se calcula ninguna huella (un
 * HMAC con clave vacía sería atacable por diccionario), y un correo vacío tras
 * normalizar no tiene huella. Quien llama decide qué hacer con "sin correo".
 * La clave se valida ANTES que el correo: sin clave lanza RuntimeException
 * aunque el correo esté vacío, así que quien quiera evitar la excepción tiene
 * que descartar el correo vacío antes de llamar.
```

No cambiar nada más del archivo: ni `clave()`, ni `normalizar()`, ni la regex.

### Paso 1.3: verde y prueba de que el test detecta la guarda

```bash
V=.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt
echo '## Tarea 1: verde' >> "$V"
echo '$ vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php --colors=never' >> "$V"
vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php --colors=never 2>&1 | tee -a "$V"
```

**Esperado:** `Tests:    34 passed`, sin `failed` (23 de `HuellaDeCuentaTest` y 11 de `LlaveDeCuentaDelLimitadorTest`).

Ahora, la prueba de que sin la guarda el test falla. Se usa el `Ingresar.php` de la base `6a336fb`, que es exactamente el código anterior sin guarda, y luego se restaura:

```bash
V=.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt
git diff --quiet -- app/Filament/Pages/Auth/Ingresar.php || { echo 'ABORTAR: Ingresar.php tiene cambios sin commitear'; exit 1; }
echo '## Tarea 1: sin la guarda (Ingresar.php de 6a336fb) el test debe FALLAR' >> "$V"
echo '$ git show 6a336fb:app/Filament/Pages/Auth/Ingresar.php > app/Filament/Pages/Auth/Ingresar.php' >> "$V"
git show 6a336fb:app/Filament/Pages/Auth/Ingresar.php > app/Filament/Pages/Auth/Ingresar.php
echo '$ vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php --colors=never' >> "$V"
vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php --colors=never 2>&1 | tee -a "$V"
echo '$ git checkout -- app/Filament/Pages/Auth/Ingresar.php' >> "$V"
git checkout -- app/Filament/Pages/Auth/Ingresar.php
git diff --quiet -- app/Filament/Pages/Auth/Ingresar.php && echo 'Ingresar.php restaurado a HEAD' | tee -a "$V"
echo '## Tarea 1: con la guarda vuelve a pasar' >> "$V"
echo '$ vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php --colors=never' >> "$V"
vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php --colors=never 2>&1 | tee -a "$V"
```

**Esperado:**
- La corrida sin guarda da `Tests:    5 failed, 6 passed`. Los 5 fallos son el test `…sin llamar a la huella` con `nulo`, `vacío`, `espacios`, `arreglo` y `número`, por `RuntimeException: APP_KEY ausente o vacía…`.
- Después se imprime `Ingresar.php restaurado a HEAD`.
- La última corrida da `Tests:    11 passed`.

### Paso 1.4: Pint, PHPStan y commit

```bash
V=.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt
echo '$ vendor/bin/pint --test app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php' >> "$V"
vendor/bin/pint --test app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php 2>&1 | tee -a "$V"
echo '$ vendor/bin/phpstan analyse --no-progress --memory-limit=1G' >> "$V"
vendor/bin/phpstan analyse --no-progress --memory-limit=1G 2>&1 | tee -a "$V"
```

- **Esperado:** Pint sale con código 0 y sin archivos listados como por corregir. PHPStan imprime `[OK] No errors`.
- Si Pint marca algo: correr `vendor/bin/pint` con los mismos 3 archivos (sin `--test`) y repetir.

Commit (solo los 3 archivos y nunca `.githooks/`):

```bash
git add app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php
git commit --only app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php \
  -m 'La huella de cuenta valida la clave antes que el correo' \
  -m 'Sin APP_KEY utilizable lanza aunque el correo esté vacío. Así el test de la llave del limitador distingue la guarda de Ingresar: sin ella, el correo vacío llega a la huella y lanza.'
git show --stat --format=%s HEAD
```

**Criterios de aceptación de la Tarea 1**
- `git show --stat HEAD` lista exactamente esos 3 archivos y no lista `.githooks/strix-guard.sha256`.
- `git status --porcelain` muestra solo ` M .githooks/strix-guard.sha256`, más `verificacion.txt` si no está ignorado.
- `verificacion.txt` contiene en orden: el rojo con `3 failed`, el verde con `34 passed`, la corrida sin guarda con `5 failed, 6 passed`, `Ingresar.php restaurado a HEAD`, la corrida con guarda con `11 passed`, Pint sin errores y PHPStan `[OK] No errors`.
- El mensaje de commit está en español y no tiene `Co-Authored-By` ni mención a IA.

---

## Tarea 2: `json_encode` con excepción ✅ ya cumplida (commit `6b84290`)

**No tocar.** Su verificación es la corrida de `SeudonimizarCorreosDelRegistroTest.php` en la Tarea 3.

---

## Tarea 3: verificación con MariaDB desechable y fallos ajenos probados contra la base

**Archivo nuevo, fuera del repo:** `/tmp/verificar-huella-v2.sh`. No se commitea. Contenido exacto:

```bash
#!/usr/bin/env bash
set -uo pipefail
cd /home/cesar/Dev/muni/dispositivos-graneros
V=.superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt
RAMA=bugfix/claude-correo-en-log-2026-10-29

[ "$(git rev-parse --abbrev-ref HEAD)" = "$RAMA" ] || { echo "ABORTAR: no estoy en $RAMA"; exit 1; }
[ -f bootstrap/cache/config.php ] && { echo 'ABORTAR: hay config cacheada (bootstrap/cache/config.php)'; exit 1; }

NOMBRE="dg-huella-v2-$(date +%s)-$$"
PUERTO=""
for intento in $(seq 1 50); do
  p=$(shuf -i 33100-33999 -n 1)
  ss -ltn | grep -q ":$p " || { PUERTO=$p; break; }
done
[ -n "$PUERTO" ] || { echo 'ABORTAR: sin puerto libre'; exit 1; }
DG_DB_PASS="$(openssl rand -hex 16)"   # contraseña desechable: NO se escribe en ningún archivo

detener() {
  echo "\$ docker stop $NOMBRE" >> "$V"
  docker stop "$NOMBRE" 2>&1 | tee -a "$V"
  echo "\$ docker ps -a --filter name=$NOMBRE --format '{{.Names}}'   (vacío = eliminado por --rm)" >> "$V"
  docker ps -a --filter "name=$NOMBRE" --format '{{.Names}}' 2>&1 | tee -a "$V"
}
trap detener EXIT

echo '## Tarea 3: MariaDB desechable' >> "$V"
echo "\$ docker run -d --rm --name $NOMBRE -e MARIADB_ROOT_PASSWORD=<generada, no se registra> -e MARIADB_DATABASE=sistema_test -p 127.0.0.1:$PUERTO:3306 mariadb:11" >> "$V"
docker run -d --rm --name "$NOMBRE" -e MARIADB_ROOT_PASSWORD="$DG_DB_PASS" -e MARIADB_DATABASE=sistema_test \
  -p "127.0.0.1:$PUERTO:3306" mariadb:11 2>&1 | tee -a "$V"

listo=0
for i in $(seq 1 90); do
  if docker exec "$NOMBRE" sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -e "SELECT 1"' >/dev/null 2>&1; then listo=1; break; fi
  sleep 1
done
[ "$listo" = 1 ] || { echo 'ABORTAR: MariaDB no respondió en 90 s' | tee -a "$V"; exit 1; }
echo "MariaDB lista en ${i}s" | tee -a "$V"

export DB_CONNECTION=mariadb DB_URL= DB_HOST=127.0.0.1 DB_PORT="$PUERTO" DB_USERNAME=root DB_PASSWORD="$DG_DB_PASS"
echo "Variables de BD: DB_CONNECTION=mariadb DB_URL=(vacía) DB_HOST=127.0.0.1 DB_PORT=$PUERTO DB_DATABASE=sistema_test (forzada por phpunit.xml) DB_USERNAME=root DB_PASSWORD=<generada, no se registra>" >> "$V"

echo '## Tarea 3: Pest de los archivos tocados y relacionados' >> "$V"
echo '$ vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/SeudonimizarCorreosDelRegistroTest.php tests/Feature/RegistroDeAccesosTest.php --colors=never' >> "$V"
vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php \
  tests/Feature/SeudonimizarCorreosDelRegistroTest.php tests/Feature/RegistroDeAccesosTest.php --colors=never 2>&1 | tee -a "$V"

echo '## Tarea 3: suite completa (rama)' >> "$V"
echo '$ vendor/bin/pest --colors=never' >> "$V"
vendor/bin/pest --colors=never 2>&1 | tee -a "$V" | tee /tmp/suite-rama.txt >/dev/null

echo '## Tarea 3: los tests que fallan, en la rama y en la base 6a336fb' >> "$V"
echo '$ vendor/bin/pest tests/Unit/RedisAclTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php --colors=never   (rama)' >> "$V"
vendor/bin/pest tests/Unit/RedisAclTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php --colors=never 2>&1 | tee -a "$V" > /tmp/fallos-rama.txt

echo '$ git switch --detach 6a336fb' >> "$V"
git switch --detach 6a336fb 2>&1 | tee -a "$V"
echo '$ vendor/bin/pest tests/Unit/RedisAclTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php --colors=never   (base 6a336fb)' >> "$V"
vendor/bin/pest tests/Unit/RedisAclTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php --colors=never 2>&1 | tee -a "$V" > /tmp/fallos-base.txt
echo "\$ git switch $RAMA" >> "$V"
git switch "$RAMA" 2>&1 | tee -a "$V"

echo '$ diff <(grep -E "FAILED|✕|⨯" /tmp/fallos-base.txt) <(grep -E "FAILED|✕|⨯" /tmp/fallos-rama.txt)   (vacío = mismos fallos)' >> "$V"
diff <(grep -E 'FAILED|✕|⨯' /tmp/fallos-base.txt) <(grep -E 'FAILED|✕|⨯' /tmp/fallos-rama.txt) 2>&1 | tee -a "$V"
echo "diff salió con $? (0 = mismos fallos en base y rama)" | tee -a "$V"
echo '$ git diff --stat 6a336fb HEAD -- .githooks tests/Unit/RedisAclTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php docs/redis-acl.md docker/redis .env.example   (vacío = la rama no toca nada de lo que prueban)' >> "$V"
git diff --stat 6a336fb HEAD -- .githooks tests/Unit/RedisAclTest.php tests/Feature/HookPreCommitConPhpExcluidoTest.php docs/redis-acl.md docker/redis .env.example 2>&1 | tee -a "$V"
```

Ejecutarlo así, con `bash` y no con `sh`, para que funcione `<(...)`:

```bash
bash /tmp/verificar-huella-v2.sh
git rev-parse --abbrev-ref HEAD
docker ps -a --filter name=dg-huella-v2 --format '{{.Names}}'
```

**Salida esperada**
- `git rev-parse` imprime `bugfix/claude-correo-en-log-2026-10-29`.
- El `docker ps` final no imprime nada.
- En `verificacion.txt`:
  - el `docker run` (con un id de contenedor), `MariaDB lista en Ns` y la línea `Variables de BD:` sin la contraseña;
  - la corrida de los 4 archivos con `0 failed`. Si falla `SeudonimizarCorreosDelRegistroTest` o `RegistroDeAccesosTest`, **detenerse y reportar** la salida: no editar tests;
  - la suite completa, con su salida entera, incluidos los bloques `FAILED` con traza, que van completos en el archivo;
  - las dos corridas de `RedisAclTest` + `HookPreCommitConPhpExcluidoTest` (rama y base), `diff salió con 0` y el `git diff --stat` vacío;
  - al final, `docker stop <nombre>` y un `docker ps` vacío.

**Si `diff salió con` ≠ 0, o si la suite de la rama tiene un fallo fuera de esos dos archivos:** no decir «ajeno». Escribir en `verificacion.txt` `FALLO NO EXPLICADO: <test>` y reportarlo.

Al final, agregar a mano una única línea de cierre:

```bash
echo 'Fin: strix-guard.sha256 sigue sin commitear (decisión del usuario); fallos de la suite iguales a la base 6a336fb.' >> .superpowers/minimax/huella-v2-pulido-2026-10-29/verificacion.txt
```

Si el `diff` no dio 0, escribir en cambio `Fin: hay fallos que no están en la base, ver FALLO NO EXPLICADO.`

**Criterios de aceptación de la Tarea 3**
- `grep -c 'Unknown option' verificacion.txt` da `0`.
- `grep -E '^\$ docker run .* mariadb:11' verificacion.txt` y `grep '^\$ docker stop dg-huella-v2-' verificacion.txt` encuentran una línea cada uno.
- `grep -i -E 'DB_PASSWORD=[0-9a-f]{32}' verificacion.txt` no encuentra nada: la contraseña nunca se escribe.
- Cada bloque de salida de Pest va precedido de su línea `$ comando`.
- La rama sigue en `bugfix/claude-correo-en-log-2026-10-29` y no queda ningún contenedor `dg-huella-v2-*`.
- No hay commits nuevos en la Tarea 3: `git log --oneline -1` sigue mostrando el commit de la Tarea 1.

---

## Fuera de alcance

- **`.githooks/`, en especial `strix-guard.sha256`:** no editar, no commitear, no `git checkout`/`restore`. Se reporta al usuario.
- **Lo ya cumplido:**
  - `app/Filament/Pages/Auth/Ingresar.php`: su contenido final debe ser idéntico a HEAD. Solo se pisa temporalmente en el Paso 1.3 y se restaura ahí mismo.
  - La migración `2026_10_29_120000_…` y su `JSON_THROW_ON_ERROR`.
- **El resto del código:**
  - `app/Listeners/RegistrarAcceso.php` y los demás callers del helper.
  - `normalizar()`, `clave()` y la regex Unicode del helper.
  - `tests/Feature/RegistroDeAccesosTest.php` y `tests/Feature/SeudonimizarCorreosDelRegistroTest.php`: se corren, no se editan.
  - Arreglar `RedisAclTest` o `HookPreCommitConPhpExcluidoTest`.
- **Archivos sensibles:** leer o copiar `.env` o cualquier archivo de credenciales, o escribir la contraseña de la BD desechable en un archivo.
- **Publicar:** `git push`, PR, CHANGELOG, `--no-verify`, `--amend` de commits anteriores.

PLAN_LISTO
