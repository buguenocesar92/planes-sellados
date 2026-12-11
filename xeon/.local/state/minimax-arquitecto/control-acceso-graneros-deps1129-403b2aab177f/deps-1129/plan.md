## Diagnóstico

- El cambio ya está aplicado y el árbol de trabajo está limpio: `composer.lock` quedó en Filament `v5.12.1` y CSP `3.32.0` (`composer.lock:2050-2512`, `composer.lock:8999-9002`); los pines permanecen en Shield `4.2.0`, MFA `v1.26.2`, Muni UI `v0.22.2` y Permission `7.4.2` (`composer.lock:439-442`, `composer.lock:5270-5273`, `composer.lock:5445-5448`, `composer.lock:9227-9230`).
- `composer.json` define las restricciones (`composer.json:18-33`, `composer.json:35-37`) y ejecuta `package:discover` más `filament:upgrade` en `post-autoload-dump` (`composer.json:64-67`). CI instala con scripts (`.github/workflows/ci.yml:108`, `:251`).
- Los assets publicados por Filament ya están actualizados en exactamente ocho archivos bajo `public/css/filament/` y `public/js/filament/`; `Dockerfile` solo copia esos archivos al contenedor (`Dockerfile:106-110`).
- La documentación ya declara Filament `v5.12.1` (`CLAUDE.md:274-280`), y el test compara esa tabla contra `packages` y `packages-dev` del lock (`tests/Feature/DocumentacionNoMienteTest.php:36-70`).
- Los tres commits funcionales ya existen: `7d82da8` (`composer.lock`), `15c2b49` (assets) y `f42d46b` (`CLAUDE.md`). No deben repetirse updates ni commits.
- La revisión 3 repitió cuatro fallos: auditoría de Composer con `exit=1`, PHPStan con `exit=125`, auditoría final con `exit=1` y `Final 6` rojo sin `bloqueo.md` (`revision-3.md:1-7`). No se aceptará una verificación alternativa.
- En esta sesión, `carga-segura` no pudo escribir su estado y `php85` no pudo conectar con Docker. Eso es bloqueo de infraestructura, no evidencia equivalente de éxito.

## Patrones de diseño (Refactoring Guru)

**No.** Es una actualización/verificación de dependencias y artefactos publicados; no introduce clases, objetos ni colaboraciones nuevas que requieran un patrón.

## Cambios al plan

No cambian los criterios de aceptación. Se conserva lo ya cumplido y se reescriben únicamente los cuatro procedimientos repetidos con precondiciones, comandos exactos y regla explícita de bloqueo.

## Tarea 1: validar el lock ya actualizado y cerrar los rojos de Composer/PHPStan

Archivos:

- Ya modificados, no volver a editar: `composer.lock`.
- Evidencia condicional: `.superpowers/minimax/deps-1129/bloqueo.md`.
- No modificar `composer.json`, código PHP ni tests.

Qué cambiar:

1. No ejecutar `composer update`, `composer install`, `filament:upgrade` con commit ni alterar `vendor/`.
2. Antes de la auditoría, comprobar que el arnés puede escribir estado:

   ```bash
   test -w /home/cesar/.local/state
   ```

   Si falla, crear `bloqueo.md` con el comando, `exit=1`, la causa y la salida no sensible. No usar una auditoría directa como sustituto.

3. Ejecutar exactamente:

   ```bash
   bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura ca1129-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction'
   ```

   Salida esperada: `No security vulnerability advisories found` y `exit=0`.

   Si termina con cualquier otro código, no comparar contra BASE ni ejecutar otra auditoría para declararla verde. Registrar el bloqueo exacto en `.superpowers/minimax/deps-1129/bloqueo.md`.

4. Comprobar el runtime requerido, sin usar PHP del host:

   ```bash
   /home/cesar/ai-worktrees/dev26/php85 -v
   ```

   Debe terminar con `exit=0` y mostrar PHP 8.5. Si informa que no puede conectar con Docker, registrar bloqueo y detenerse.

5. Ejecutar exactamente:

   ```bash
   bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura ca1129-stan1 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
   ```

   Salida esperada: `[OK] No errors` y `exit=0`. Está prohibido sustituirlo por PHP 8.4 del host.

Test completo de la tarea:

```bash
set -eu

expected=(
  'bezhansalleh/filament-shield 4.2.0'
  'filament/actions v5.12.1'
  'filament/filament v5.12.1'
  'filament/forms v5.12.1'
  'filament/infolists v5.12.1'
  'filament/notifications v5.12.1'
  'filament/query-builder v5.12.1'
  'filament/schemas v5.12.1'
  'filament/support v5.12.1'
  'filament/tables v5.12.1'
  'filament/upgrade v5.12.1'
  'filament/widgets v5.12.1'
  'laravel/framework v13.44.1'
  'livewire/livewire v4.4.10'
  'muni-graneros/laravel-muni-mfa v1.26.2'
  'muni-graneros/laravel-muni-ui v0.22.2'
  'spatie/laravel-csp 3.32.0'
  'spatie/laravel-permission 7.4.2'
)

installed="$(jq -r '(.packages + .["packages-dev"])[] | .name + " " + .version' composer.lock)"

for package in "${expected[@]}"; do
  grep -Fx "$package" <<<"$installed"
done

test "$(printf '%s\n' "$installed" | grep -Fxf <(printf '%s\n' "${expected[@]}") | wc -l)" -eq 18
test "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD -- composer.json composer.lock)" = composer.lock
/home/cesar/bin/carga-segura ca1129-pines -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Unit/PinDeFilamentShieldTest.php tests/Unit/MuniUiVersion0222Test.php tests/Unit/MfaVersion1262Test.php --colors=never
```

Salida esperada: 18 paquetes coincidentes, solo `composer.lock` cambiado contra BASE, y los tests de pines en verde.

Criterios de aceptación:

- La auditoría exacta de Tarea 1 termina en `exit=0`.
- PHPStan se ejecuta con `/home/cesar/ai-worktrees/dev26/php85`, no con PHP del host, y termina en `exit=0`.
- No se usa una comparación alternativa para ocultar un `exit` distinto de cero.
- `composer.json` no cambia.
- No se crea ningún commit nuevo.

## Tarea 2: comprobar que los assets publicados son idempotentes

Archivos exactos ya modificados; no editar otros:

- `public/css/filament/filament/app.css`
- `public/js/filament/filament/app.js`
- `public/js/filament/forms/components/markdown-editor.js`
- `public/js/filament/forms/components/rich-editor.js`
- `public/js/filament/forms/components/select.js`
- `public/js/filament/support/support.js`
- `public/js/filament/tables/components/columns/select.js`
- `public/js/filament/tables/tables.js`

Qué cambiar:

No regenerar ni volver a commitear los assets. Ejecutar la orden real del `post-autoload-dump`:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura ca1129-upgrade2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'
```

Si el runtime no está disponible, registrar bloqueo; no usar `artisan` con PHP del host.

Test completo de la tarea:

```bash
/home/cesar/bin/carga-segura ca1129-upgrade2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade >/dev/null
git -c core.fsmonitor= diff --quiet HEAD -- public/
test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"
test -z "$(git -c core.fsmonitor= diff --name-only 15c2b49~1 15c2b49 | grep -vE '^public/(js|css|fonts)/filament/')"
```

Salida esperada: `exit=0`, ningún cambio posterior en `public/`, y el commit `15c2b49` contiene únicamente assets Filament.

Criterios de aceptación:

- `filament:upgrade` es idempotente sobre el commit actual.
- No aparecen archivos fuera de `public/(js|css|fonts)/filament/`.
- No se crea otro commit.

## Tarea 3: comprobar la documentación de versiones

Archivo exacto ya modificado:

- `CLAUDE.md:280`.

Qué cambiar:

No editar nuevamente `CLAUDE.md`. El test existente debe permanecer exactamente con este contrato:

```php
it('la tabla de versiones del CLAUDE.md coincide con composer.lock', function () {
    $instaladas = docsVersionesInstaladas();

    preg_match_all(
        '/^\|\s*([a-z0-9\/-]+)\s*\|\s*`v?([0-9][0-9.]*)`\s*\|/m',
        docsRepo('CLAUDE.md'),
        $filas,
        PREG_SET_ORDER
    );

    expect($filas)->not->toBeEmpty('El CLAUDE.md ya no trae la tabla "Versiones de ESTE repo"');

    foreach ($filas as [, $paquete, $declarada]) {
        expect(array_key_exists($paquete, $instaladas))
            ->toBeTrue("El CLAUDE.md declara {$paquete}, que no está instalado");

        expect($declarada)->toBe(
            $instaladas[$paquete],
            "El CLAUDE.md dice que {$paquete} es v{$declarada} y composer.lock tiene v{$instaladas[$paquete]}"
        );
    }
});
```

Test y comando exactos:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 '/home/cesar/bin/carga-segura ca1129-doc1 -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones del CLAUDE.md coincide con composer.lock" --colors=never'
```

Salida esperada: el test pasa y no cambia ningún archivo.

Criterios de aceptación:

- `CLAUDE.md` conserva exactamente `filament/filament | v5.12.1`.
- El test de documentación termina en `exit=0`.
- No se crea ningún commit nuevo ni se modifican otros documentos.

## Tarea 4: cerrar la batería final y documentar cualquier bloqueo real

Archivos:

- `.superpowers/minimax/deps-1129/bloqueo.md`, solo si una compuerta falla.
- No modificar archivos versionados.
- No leer, mostrar ni copiar contenido de `.env`.

Qué cambiar:

1. Ejecutar `Final 6` primero como diagnóstico, separando las tres condiciones:

   ```bash
   printf '%s\n' 'tracked-status:'
   git -c core.fsmonitor= status --porcelain --untracked-files=no
   printf '%s\n' 'out-of-scope-diff:'
   git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE '^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$' || true
   printf '%s\n' 'vendor-hardlinks:'
   find vendor -type f -links +1 -print -quit
   ```

2. Si alguna salida no está vacía, crear `.superpowers/minimax/deps-1129/bloqueo.md` con:

   - la condición fallida;
   - el comando exacto;
   - `exit` observado;
   - salida no sensible;
   - corrección aplicada, únicamente si fue un artefacto temporal creado por esta ejecución.

   No usar `git reset`, `git checkout`, `rm -rf vendor` ni revertir cambios versionados automáticamente. Si el problema es un cambio versionado o un enlace duro, detenerse.

3. Ejecutar la compuerta exacta:

   ```bash
   bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)' 
   ```

   Salida esperada: `exit=0` y las tres salidas vacías.

4. Repetir la auditoría exacta de Composer, sin sustituto:

   ```bash
   /home/cesar/bin/carga-segura ca1129-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction
   ```

   Debe terminar en `exit=0` con `No security vulnerability advisories found`.

5. Repetir PHPStan con el runtime correcto:

   ```bash
   /home/cesar/bin/carga-segura ca1129-fin-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
   ```

   Debe terminar en `exit=0` con `[OK] No errors`.

6. Ejecutar las comprobaciones finales restantes:

   ```bash
   bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/control-acceso-graneros-deps1129 1df6e934edbf6c3dff28a0adf61f4c5242732079 composer.lock
   command -v red-team-fuzzer universal-pattern-detector
   /home/cesar/bin/carga-segura ca1129-rtf -- red-team-fuzzer .
   /home/cesar/bin/carga-segura ca1129-upd -- universal-pattern-detector --with-semgrep .
   ```

7. Solo después de todas las verificaciones, ejecutar la limpieza idempotente:

   ```bash
   T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"
   if test -e "$T"; then
     rm -f .env "$T"
   else
     echo ".env no lo creó este plan: no se toca"
   fi
   ```

Test completo de cierre:

```bash
test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE '^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$')"
test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"
test -z "$(find vendor -type f -links +1 | head -1)"
test ! -e "$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"
```

Criterios de aceptación:

- Las auditorías exactas de Tarea 1 y Final terminan en `exit=0`.
- PHPStan usa exclusivamente `/home/cesar/ai-worktrees/dev26/php85`.
- `Final 6` se comprueba con las tres cláusulas originales; una comparación alternativa no cuenta.
- Si alguna compuerta falla, existe `bloqueo.md` con salida no sensible y no se declara éxito.
- No quedan cambios versionados fuera de `composer.lock`, `CLAUDE.md` y los assets Filament permitidos.
- No quedan enlaces duros en `vendor/`.
- El testigo temporal no existe al terminar.

## Fuera de alcance

- No ejecutar nuevamente `composer update` ni `composer install`.
- No leer, imprimir, copiar ni modificar `.env`, credenciales, llaves, certificados, tokens, contraseñas, `auth.json` ni archivos sops.
- No modificar `composer.json`, código de aplicación, rutas, migraciones, workflows, `Dockerfile`, `package.json` ni `e2e/`.
- No subir `filament-shield` a 4.3.x, MFA a 1.26.3, Muni UI a 0.22.4+ ni Permission a 8.x.
- No modificar `vendor/` manualmente ni afectar otro worktree.
- No crear commits nuevos.
- No hacer push, abrir/cerrar PR ni ejecutar CI desde este plan.
- No sustituir PHP 8.5 por el PHP del host.
- No ocultar un fallo de auditoría, PHPStan o alcance con una comparación contra BASE.
- No corregir automáticamente cambios versionados detectados por `Final 6`.

PLAN_LISTO
## Diagnóstico

- El cambio ya está aplicado y el árbol de trabajo está limpio: `composer.lock` quedó en Filament `v5.12.1` y CSP `3.32.0` (`composer.lock:2050-2512`, `composer.lock:8999-9002`); los pines permanecen en Shield `4.2.0`, MFA `v1.26.2`, Muni UI `v0.22.2` y Permission `7.4.2` (`composer.lock:439-442`, `composer.lock:5270-5273`, `composer.lock:5445-5448`, `composer.lock:9227-9230`).
- `composer.json` define las restricciones (`composer.json:18-33`, `composer.json:35-37`) y ejecuta `package:discover` más `filament:upgrade` en `post-autoload-dump` (`composer.json:64-67`). CI instala con scripts (`.github/workflows/ci.yml:108`, `:251`).
- Los assets publicados por Filament ya están actualizados en exactamente ocho archivos bajo `public/css/filament/` y `public/js/filament/`; `Dockerfile` solo copia esos archivos al contenedor (`Dockerfile:106-110`).
- La documentación ya declara Filament `v5.12.1` (`CLAUDE.md:274-280`), y el test compara esa tabla contra `packages` y `packages-dev` del lock (`tests/Feature/DocumentacionNoMienteTest.php:36-70`).
- Los tres commits funcionales ya existen: `7d82da8` (`composer.lock`), `15c2b49` (assets) y `f42d46b` (`CLAUDE.md`). No deben repetirse updates ni commits.
- La revisión 3 repitió cuatro fallos: auditoría de Composer con `exit=1`, PHPStan con `exit=125`, auditoría final con `exit=1` y `Final 6` rojo sin `bloqueo.md` (`revision-3.md:1-7`). No se aceptará una verificación alternativa.
- En esta sesión, `carga-segura` no pudo escribir su estado y `php85` no pudo conectar con Docker. Eso es bloqueo de infraestructura, no evidencia equivalente de éxito.

## Patrones de diseño (Refactoring Guru)

**No.** Es una actualización/verificación de dependencias y artefactos publicados; no introduce clases, objetos ni colaboraciones nuevas que requieran un patrón.

## Cambios al plan

No cambian los criterios de aceptación. Se conserva lo ya cumplido y se reescriben únicamente los cuatro procedimientos repetidos con precondiciones, comandos exactos y regla explícita de bloqueo.

## Tarea 1: validar el lock ya actualizado y cerrar los rojos de Composer/PHPStan

Archivos:

- Ya modificados, no volver a editar: `composer.lock`.
- Evidencia condicional: `.superpowers/minimax/deps-1129/bloqueo.md`.
- No modificar `composer.json`, código PHP ni tests.

Qué cambiar:

1. No ejecutar `composer update`, `composer install`, `filament:upgrade` con commit ni alterar `vendor/`.
2. Antes de la auditoría, comprobar que el arnés puede escribir estado:

   ```bash
   test -w /home/cesar/.local/state
   ```

   Si falla, crear `bloqueo.md` con el comando, `exit=1`, la causa y la salida no sensible. No usar una auditoría directa como sustituto.

3. Ejecutar exactamente:

   ```bash
   bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura ca1129-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction'
   ```

   Salida esperada: `No security vulnerability advisories found` y `exit=0`.

   Si termina con cualquier otro código, no comparar contra BASE ni ejecutar otra auditoría para declararla verde. Registrar el bloqueo exacto en `.superpowers/minimax/deps-1129/bloqueo.md`.

4. Comprobar el runtime requerido, sin usar PHP del host:

   ```bash
   /home/cesar/ai-worktrees/dev26/php85 -v
   ```

   Debe terminar con `exit=0` y mostrar PHP 8.5. Si informa que no puede conectar con Docker, registrar bloqueo y detenerse.

5. Ejecutar exactamente:

   ```bash
   bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 1 '/home/cesar/bin/carga-segura ca1129-stan1 -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
   ```

   Salida esperada: `[OK] No errors` y `exit=0`. Está prohibido sustituirlo por PHP 8.4 del host.

Test completo de la tarea:

```bash
set -eu

expected=(
  'bezhansalleh/filament-shield 4.2.0'
  'filament/actions v5.12.1'
  'filament/filament v5.12.1'
  'filament/forms v5.12.1'
  'filament/infolists v5.12.1'
  'filament/notifications v5.12.1'
  'filament/query-builder v5.12.1'
  'filament/schemas v5.12.1'
  'filament/support v5.12.1'
  'filament/tables v5.12.1'
  'filament/upgrade v5.12.1'
  'filament/widgets v5.12.1'
  'laravel/framework v13.44.1'
  'livewire/livewire v4.4.10'
  'muni-graneros/laravel-muni-mfa v1.26.2'
  'muni-graneros/laravel-muni-ui v0.22.2'
  'spatie/laravel-csp 3.32.0'
  'spatie/laravel-permission 7.4.2'
)

installed="$(jq -r '(.packages + .["packages-dev"])[] | .name + " " + .version' composer.lock)"

for package in "${expected[@]}"; do
  grep -Fx "$package" <<<"$installed"
done

test "$(printf '%s\n' "$installed" | grep -Fxf <(printf '%s\n' "${expected[@]}") | wc -l)" -eq 18
test "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD -- composer.json composer.lock)" = composer.lock
/home/cesar/bin/carga-segura ca1129-pines -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Unit/PinDeFilamentShieldTest.php tests/Unit/MuniUiVersion0222Test.php tests/Unit/MfaVersion1262Test.php --colors=never
```

Salida esperada: 18 paquetes coincidentes, solo `composer.lock` cambiado contra BASE, y los tests de pines en verde.

Criterios de aceptación:

- La auditoría exacta de Tarea 1 termina en `exit=0`.
- PHPStan se ejecuta con `/home/cesar/ai-worktrees/dev26/php85`, no con PHP del host, y termina en `exit=0`.
- No se usa una comparación alternativa para ocultar un `exit` distinto de cero.
- `composer.json` no cambia.
- No se crea ningún commit nuevo.

## Tarea 2: comprobar que los assets publicados son idempotentes

Archivos exactos ya modificados; no editar otros:

- `public/css/filament/filament/app.css`
- `public/js/filament/filament/app.js`
- `public/js/filament/forms/components/markdown-editor.js`
- `public/js/filament/forms/components/rich-editor.js`
- `public/js/filament/forms/components/select.js`
- `public/js/filament/support/support.js`
- `public/js/filament/tables/components/columns/select.js`
- `public/js/filament/tables/tables.js`

Qué cambiar:

No regenerar ni volver a commitear los assets. Ejecutar la orden real del `post-autoload-dump`:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 2 '/home/cesar/bin/carga-segura ca1129-upgrade2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade > /dev/null && git -c core.fsmonitor= diff --quiet HEAD -- public/ && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"'
```

Si el runtime no está disponible, registrar bloqueo; no usar `artisan` con PHP del host.

Test completo de la tarea:

```bash
/home/cesar/bin/carga-segura ca1129-upgrade2 -- /home/cesar/ai-worktrees/dev26/php85 artisan filament:upgrade >/dev/null
git -c core.fsmonitor= diff --quiet HEAD -- public/
test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=all -- public/)"
test -z "$(git -c core.fsmonitor= diff --name-only 15c2b49~1 15c2b49 | grep -vE '^public/(js|css|fonts)/filament/')"
```

Salida esperada: `exit=0`, ningún cambio posterior en `public/`, y el commit `15c2b49` contiene únicamente assets Filament.

Criterios de aceptación:

- `filament:upgrade` es idempotente sobre el commit actual.
- No aparecen archivos fuera de `public/(js|css|fonts)/filament/`.
- No se crea otro commit.

## Tarea 3: comprobar la documentación de versiones

Archivo exacto ya modificado:

- `CLAUDE.md:280`.

Qué cambiar:

No editar nuevamente `CLAUDE.md`. El test existente debe permanecer exactamente con este contrato:

```php
it('la tabla de versiones del CLAUDE.md coincide con composer.lock', function () {
    $instaladas = docsVersionesInstaladas();

    preg_match_all(
        '/^\|\s*([a-z0-9\/-]+)\s*\|\s*`v?([0-9][0-9.]*)`\s*\|/m',
        docsRepo('CLAUDE.md'),
        $filas,
        PREG_SET_ORDER
    );

    expect($filas)->not->toBeEmpty('El CLAUDE.md ya no trae la tabla "Versiones de ESTE repo"');

    foreach ($filas as [, $paquete, $declarada]) {
        expect(array_key_exists($paquete, $instaladas))
            ->toBeTrue("El CLAUDE.md declara {$paquete}, que no está instalado");

        expect($declarada)->toBe(
            $instaladas[$paquete],
            "El CLAUDE.md dice que {$paquete} es v{$declarada} y composer.lock tiene v{$instaladas[$paquete]}"
        );
    }
});
```

Test y comando exactos:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 3 '/home/cesar/bin/carga-segura ca1129-doc1 -- /home/cesar/ai-worktrees/dev26/php85 vendor/bin/pest tests/Feature/DocumentacionNoMienteTest.php --filter="la tabla de versiones del CLAUDE.md coincide con composer.lock" --colors=never'
```

Salida esperada: el test pasa y no cambia ningún archivo.

Criterios de aceptación:

- `CLAUDE.md` conserva exactamente `filament/filament | v5.12.1`.
- El test de documentación termina en `exit=0`.
- No se crea ningún commit nuevo ni se modifican otros documentos.

## Tarea 4: cerrar la batería final y documentar cualquier bloqueo real

Archivos:

- `.superpowers/minimax/deps-1129/bloqueo.md`, solo si una compuerta falla.
- No modificar archivos versionados.
- No leer, mostrar ni copiar contenido de `.env`.

Qué cambiar:

1. Ejecutar `Final 6` primero como diagnóstico, separando las tres condiciones:

   ```bash
   printf '%s\n' 'tracked-status:'
   git -c core.fsmonitor= status --porcelain --untracked-files=no
   printf '%s\n' 'out-of-scope-diff:'
   git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE '^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$' || true
   printf '%s\n' 'vendor-hardlinks:'
   find vendor -type f -links +1 -print -quit
   ```

2. Si alguna salida no está vacía, crear `.superpowers/minimax/deps-1129/bloqueo.md` con:

   - la condición fallida;
   - el comando exacto;
   - `exit` observado;
   - salida no sensible;
   - corrección aplicada, únicamente si fue un artefacto temporal creado por esta ejecución.

   No usar `git reset`, `git checkout`, `rm -rf vendor` ni revertir cambios versionados automáticamente. Si el problema es un cambio versionado o un enlace duro, detenerse.

3. Ejecutar la compuerta exacta:

   ```bash
   bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-1129 final 'test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE "^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$")" && test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(find vendor -type f -links +1 | head -1)' 
   ```

   Salida esperada: `exit=0` y las tres salidas vacías.

4. Repetir la auditoría exacta de Composer, sin sustituto:

   ```bash
   /home/cesar/bin/carga-segura ca1129-fin-audit -- php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --no-interaction
   ```

   Debe terminar en `exit=0` con `No security vulnerability advisories found`.

5. Repetir PHPStan con el runtime correcto:

   ```bash
   /home/cesar/bin/carga-segura ca1129-fin-stan -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
   ```

   Debe terminar en `exit=0` con `[OK] No errors`.

6. Ejecutar las comprobaciones finales restantes:

   ```bash
   bash /home/cesar/ai-worktrees/dev26/deps/sin-mayores.sh /home/cesar/ai-worktrees/control-acceso-graneros-deps1129 1df6e934edbf6c3dff28a0adf61f4c5242732079 composer.lock
   command -v red-team-fuzzer universal-pattern-detector
   /home/cesar/bin/carga-segura ca1129-rtf -- red-team-fuzzer .
   /home/cesar/bin/carga-segura ca1129-upd -- universal-pattern-detector --with-semgrep .
   ```

7. Solo después de todas las verificaciones, ejecutar la limpieza idempotente:

   ```bash
   T="$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"
   if test -e "$T"; then
     rm -f .env "$T"
   else
     echo ".env no lo creó este plan: no se toca"
   fi
   ```

Test completo de cierre:

```bash
test -z "$(git -c core.fsmonitor= diff --name-only 1df6e934edbf6c3dff28a0adf61f4c5242732079 HEAD | grep -vE '^(composer\.lock|CLAUDE\.md|public/(js|css|fonts)/filament/.*|\.superpowers/minimax/deps-1129/plan\.md)$')"
test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)"
test -z "$(find vendor -type f -links +1 | head -1)"
test ! -e "$(git -c core.fsmonitor= rev-parse --git-dir)/deps-1129-env-creado"
```

Criterios de aceptación:

- Las auditorías exactas de Tarea 1 y Final terminan en `exit=0`.
- PHPStan usa exclusivamente `/home/cesar/ai-worktrees/dev26/php85`.
- `Final 6` se comprueba con las tres cláusulas originales; una comparación alternativa no cuenta.
- Si alguna compuerta falla, existe `bloqueo.md` con salida no sensible y no se declara éxito.
- No quedan cambios versionados fuera de `composer.lock`, `CLAUDE.md` y los assets Filament permitidos.
- No quedan enlaces duros en `vendor/`.
- El testigo temporal no existe al terminar.

## Fuera de alcance

- No ejecutar nuevamente `composer update` ni `composer install`.
- No leer, imprimir, copiar ni modificar `.env`, credenciales, llaves, certificados, tokens, contraseñas, `auth.json` ni archivos sops.
- No modificar `composer.json`, código de aplicación, rutas, migraciones, workflows, `Dockerfile`, `package.json` ni `e2e/`.
- No subir `filament-shield` a 4.3.x, MFA a 1.26.3, Muni UI a 0.22.4+ ni Permission a 8.x.
- No modificar `vendor/` manualmente ni afectar otro worktree.
- No crear commits nuevos.
- No hacer push, abrir/cerrar PR ni ejecutar CI desde este plan.
- No sustituir PHP 8.5 por el PHP del host.
- No ocultar un fallo de auditoría, PHPStan o alcance con una comparación contra BASE.
- No corregir automáticamente cambios versionados detectados por `Final 6`.

PLAN_LISTO
