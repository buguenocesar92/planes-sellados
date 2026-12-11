## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git sí se ejecutaron. La rama actual es `bugfix/minimax-strix-2026-10-27`; no está basada actualmente en `origin/develop`: el merge-base es `fc54069a`, `HEAD` es `0fb683e` y `origin/develop` es `b1c83a7`.
- Hay cambios ajenos sin commitear en `.githooks/pre-push:103`, `.githooks/strix-guard.sha256:1` y `app/Providers/AppServiceProvider.php:112-116`, además de `.worktrees/redis-upload-progress/` sin seguimiento. No deben descartarse, guardarse ni incluirse accidentalmente.
- El pin deseado ya está en el árbol de trabajo y en `origin/develop`: `.githooks/strix-guard.sha256:1` debe contener exactamente `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`.
- El cambio de `.githooks/pre-push:103` coincide con `origin/develop`: debe conservarse `rango="$local_sha --not --remotes"`.
- La integración simulada con el merge-base actual no presenta conflictos. `origin/develop` aporta cambios en `.env.example`, `.githooks/pre-push`, `.githooks/strix-guard.sha256`, `.github/workflows/desplegar.yml`, `Dockerfile`, `composer.lock`, `deploy/Caddyfile.ferias-api`, `docker-compose.prod.yml`, `resources/views/emails/auth/mfa.blade.php` y sus pruebas de despliegue.
- La rama local contiene la implementación del tope de recuperación y sus pruebas. Deben preservarse `TIMEBOX_MICROSEGUNDOS = 800_000` (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:82-92`), el `hit()` atómico (`:208-222`), la devolución condicionada del cupo (`:224-243`) y el registro best-effort (`:180-196`).
- Las pruebas existentes cubren esos contratos en `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:112-175`, `tests/Feature/RecuperacionConFalloNeutralTest.php:101-204` y `tests/Feature/RecuperacionDevuelveElCupoTest.php:46-130`. La revisión previa quedó aprobada; el import de `Hash` ya está corregido en `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:18` (`.superpowers/minimax/tope-endurecer-2026-11-01/revision-3.md:3-14`).
- El repo es Laravel 13/PHP 8.5 con Pest (`composer.json:5,15,22,45-47`). PHPStan está fijado al nivel 8 (`phpstan.neon:4-5`). La suite Pest se ejecuta mediante `make test` (`Makefile:66-70`, `README.md:222-227`); CI también verifica Pint, PHPStan, JavaScript y Bats (`.github/workflows/ci.yml:138-157,213-223`).

## Patrones de diseño (Refactoring Guru)

**No**. La tarea es integración Git, preservación de cambios locales, fijación de un hash y verificación; no introduce colaboración entre objetos ni lógica de ejecución que justifique un patrón de diseño.

## Tarea 1: Preflight, protección de cambios ajenos y actualización de referencias

### Archivos

- No modificar archivos versionados.
- Crear únicamente si el merge queda bloqueado: `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/bloqueo.md`.
- No tocar ningún `bloqueo.md` ni plan de otro slug.

### Qué cambiar

Desde la raíz del repo:

```bash
sesion estado .
git status
git branch --show-current
git worktree list
git fetch origin --prune
```

Si `git fetch origin --prune` falla, detenerse y registrar el error exacto en el `bloqueo.md` propio, sin inventar una referencia actualizada.

Antes del merge, comprobar que el trabajo ajeno sigue presente y que solo se usan referencias explícitas:

```bash
test "$(git branch --show-current)" = "bugfix/minimax-strix-2026-10-27"
git status --short --untracked-files=all -- .githooks/pre-push .githooks/strix-guard.sha256 app/Providers/AppServiceProvider.php .worktrees
git diff --quiet HEAD -- .githooks/pre-push && exit 1
git diff --quiet HEAD -- .githooks/strix-guard.sha256 && exit 1
git diff --quiet HEAD -- app/Providers/AppServiceProvider.php && exit 1
test -d .worktrees/redis-upload-progress
test "$(tr -d '[:space:]' < .githooks/strix-guard.sha256)" = "da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
echo PRECONDICIONES_OK
```

### Test TDD completo

El bloque anterior es el test de precondiciones. Debe ejecutarse antes del merge y producir:

```text
PRECONDICIONES_OK
```

Si el merge rechaza explícitamente el árbol por cambios locales y el archivo causante no es idéntico a `origin/develop`, escribir en el `bloqueo.md` propio:

- ruta exacta;
- salida exacta de Git;
- por qué Git no puede integrar sin sobrescribirla;
- confirmación de que no se ejecutó `stash`, `reset`, `checkout`, `restore` ni `--no-verify`.

Detenerse después de escribirlo.

### Criterios de aceptación

- `origin/develop` existe después del fetch.
- `.worktrees/redis-upload-progress/` continúa sin seguimiento.
- `app/Providers/AppServiceProvider.php` continúa modificado y no se prepara para commit.
- Ningún archivo de credenciales o entorno real se abre o modifica.
- Si no hay bloqueo, el test termina con `PRECONDICIONES_OK`.

## Tarea 2: Integrar `origin/develop` con merge commit

### Archivos

El merge puede incorporar únicamente los cambios reales de `origin/develop` en:

- `.env.example`
- `.githooks/pre-push`
- `.githooks/strix-guard.sha256`
- `.github/workflows/desplegar.yml`
- `Dockerfile`
- `composer.lock`
- `deploy/Caddyfile.ferias-api`
- `docker-compose.prod.yml`
- `resources/views/emails/auth/mfa.blade.php`
- `tests/Feature/DespliegueEsperaAlCiTest.php`
- `tests/Feature/HigieneDeDespliegueTest.php`
- `tests/Feature/WorkflowDeDespliegueTest.php`

No preparar `app/Providers/AppServiceProvider.php` ni `.worktrees/`.

### Qué cambiar

Simular primero el merge con las referencias recién actualizadas:

```bash
BASE="$(git merge-base HEAD origin/develop)"
TMP="$(mktemp)"
trap 'rm -f "$TMP"' EXIT
git merge-tree "$BASE" HEAD origin/develop > "$TMP"
if rg -q '^(<<<<<<<|=======|>>>>>>>|CONFLICT)' "$TMP"; then
    sed -n '1,240p' "$TMP"
    exit 1
fi
echo MERGE_SIMULADO_SIN_CONFLICTOS
```

Si `origin/develop` ya es ancestro de `HEAD`, no ejecutar un segundo merge. En ese caso continuar con la Tarea 3 para producir el commit real del pin.

Si aún hace falta integrar:

```bash
git merge --no-ff origin/develop -m "chore(git): integra origin/develop y fija el pin de Strix"
```

No usar `--only`, `--no-verify`, `stash`, `reset`, `checkout` ni `restore`.

Reglas exactas para conflictos:

- `.githooks/pre-push`: conservar el cambio de `origin/develop`:

  ```bash
  rango="$local_sha --not --remotes"
  ```

- `.githooks/strix-guard.sha256`: conservar exactamente:

  ```text
  da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c
  ```

- En archivos de recuperación, conservar la intención de la rama actual: Timebox de `800_000`, tope basado en el retorno de `RateLimiter::hit()`, devolución solo cuando `$cobrado` y captura best-effort del logger. Integrar solamente hunks no relacionados provenientes de `origin/develop`.
- En los archivos de despliegue y sus pruebas, conservar los cambios de `origin/develop` salvo que exista un hunk local independiente; no eliminar pruebas.
- `app/Providers/AppServiceProvider.php` es trabajo ajeno y no forma parte del merge.

### Test TDD completo

Después del merge:

```bash
test -z "$(git diff --name-only --diff-filter=U)"
test -z "$(git ls-files -u)"
git diff --check
test "$(git show -s --format='%P' HEAD | wc -w)" -eq 2
echo MERGE_RESUELTO
```

Salida esperada:

```text
MERGE_RESUELTO
```

## Tarea 3: Verificar el tope, revisar el índice completo y cerrar el merge

### Archivos

- Todos los archivos realmente incluidos por el merge de la Tarea 2.
- `.githooks/strix-guard.sha256`, solo si aún no quedó en el índice con el hash requerido.
- No modificar ni preparar `app/Providers/AppServiceProvider.php`.
- No incluir `.worktrees/redis-upload-progress/`.

### Qué cambiar

Ejecutar primero la prueba específica del comportamiento que debe sobrevivir a la integración:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app \
  php -d memory_limit=1G ./vendor/bin/pest \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
  tests/Feature/RecuperacionConFalloNeutralTest.php \
  tests/Feature/RecuperacionDevuelveElCupoTest.php \
  tests/Feature/RecuperacionEnElWorkerSinFugaTest.php
```

Esperado: salida Pest exitosa, sin `FAILED` ni `ERROR`.

Comprobar el pin sin mostrar ningún binario ni credencial:

```bash
test -f .githooks/strix-guard.sha256
test "$(tr -d '[:space:]' < .githooks/strix-guard.sha256)" = "da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
```

Revisar el índice completo antes de commitear:

```bash
git diff --cached --name-status
git diff --cached --check
git diff --cached --stat
git diff --cached --
```

La revisión debe confirmar que no aparece `app/Providers/AppServiceProvider.php`, `.worktrees/` ni archivos de credenciales. Preparar paths concretos, nunca `git add -A`:

```bash
git add -- <paths-resueltos-por-el-merge>
git add -- .githooks/strix-guard.sha256
```

El commit debe hacerse sin `--only` y sin `--no-verify`:

```bash
git commit -m "chore(git): integra origin/develop y fija el pin de Strix"
```

### Test TDD completo

```bash
test "$(git show -s --format='%s' HEAD)" = "chore(git): integra origin/develop y fija el pin de Strix"
test "$(git show -s --format='%P' HEAD | wc -w)" -eq 2
test "$(git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]')" = "da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
test -z "$(git diff --name-only --diff-filter=U)"
git status --short --untracked-files=all | rg -q 'app/Providers/AppServiceProvider.php'
git status --short --untracked-files=all | rg -q '^\?\? \.worktrees/'
echo COMMIT_DE_MERGE_VALIDO
```

Salida esperada:

```text
COMMIT_DE_MERGE_VALIDO
```

## Tarea 4: Suite completa, PHPStan y reporte de evidencia

### Archivos

Crear fuera del repo:

- `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh`
- `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificacion.txt`

Crear solo si existe un fallo:

- `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/reporte.md`

No crear scripts de verificación dentro del repo.

### Qué cambiar

`verificar.sh` debe contener este comportamiento completo, sin imprimir variables de entorno ni secretos:

```bash
#!/usr/bin/env bash
set -uo pipefail

ESTADO=/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01
REPO="${VERIF_REPO:-/home/cesar/Dev/muni/ferias-api-graneros}"
VERIF="$ESTADO/verificacion.txt"
ETIQUETA="$1"
shift

mkdir -p "$ESTADO"
cd "$REPO"

{
    printf '=== %s ===\n' "$ETIQUETA"
    "$@"
    estado=$?
    printf '=== fin %s: salida %s ===\n' "$ETIQUETA" "$estado"
    exit "$estado"
} 2>&1 | tee -a "$VERIF"

exit "${PIPESTATUS[0]}"
```

Ejecutar:

```bash
chmod +x /home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  suite-pest env DC_EXEC_FLAGS=-T make test

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  phpstan docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  pint docker compose exec -T app ./vendor/bin/pint --test

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  bats make test-bats

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  javascript npm run test:js

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  typecheck make typecheck

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  e2e make e2e
```

Salidas esperadas:

- Pest: salida exitosa, sin líneas `FAILED`.
- PHPStan: `[OK] No errors`.
- Pint: verificación exitosa, sin archivos marcados como fallidos.
- Bats: salida con pruebas `ok`.
- JavaScript, TypeScript y Playwright: código de salida cero y sin fallos.

Si una prueba falla, ejecutar la misma verificación sobre una worktree temporal separada de `origin/develop`, sin cambiar de rama en la raíz compartida. Si el fallo se reproduce allí, registrar en `reporte.md`:

- comando exacto;
- código de salida;
- salida relevante sin secretos;
- confirmación de que también ocurre en `origin/develop`.

Si solo falla después de la integración, corregir únicamente el archivo que introdujo el fallo, sin debilitar ni eliminar pruebas, y repetir la verificación.

### Test TDD completo

```bash
VERIF=/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificacion.txt

test -s "$VERIF"
for etiqueta in suite-pest phpstan pint bats javascript typecheck e2e; do
    rg -q "^=== fin ${etiqueta}: salida 0 ===$" "$VERIF"
done
rg -q '\[OK\] No errors' "$VERIF"
! rg -q 'FAILED|ERROR|not ok' "$VERIF"
echo VERIFICACION_COMPLETA
```

Salida esperada:

```text
VERIFICACION_COMPLETA
```

### Criterios de aceptación

- `verificacion.txt` contiene únicamente salidas reales de los comandos ejecutados.
- No contiene valores de secretos, credenciales ni contenido de archivos de entorno.
- PHPStan finaliza en nivel 8 sin errores.
- La suite y las verificaciones complementarias finalizan con código cero.
- Si existe una falla heredada, está documentada en `reporte.md` sin cambiar el test para ocultarla.
- No se publica nada, no se hace push y no se abre PR.

## Fuera de alcance

- No rehacer ni cambiar el comportamiento del tope de recuperación.
- No modificar `app/Providers/AppServiceProvider.php`.
- No tocar `.worktrees/redis-upload-progress/`.
- No editar `bloqueo.md`, `reporte.md` ni planes de otros slugs.
- No leer ni modificar `.env`, llaves, certificados, `auth.json`, archivos SOPS ni credenciales reales.
- No cambiar Coolify, despliegues fuera de los cambios que entren automáticamente desde `origin/develop`, ni fusionar a `main`.
- No ejecutar `git push`, crear PR ni publicar artefactos.
- No usar `--no-verify`, `stash`, `reset`, `checkout`, `restore` ni `git add -A`.

PLAN_LISTO

## Bloqueo de crítica externa

El sellado automático devolvió código 6 porque copilot y deepseek fueron omitidos
por falta de la marca requerida de ausencia de datos de cliente. La crítica
directa autorizada mediante `flock ~/.cache/agy1.turno agy2 gemini-4-neon-high`
no produjo respuesta utilizable dentro del tiempo disponible y fue interrumpida.
Se continúa con el plan existente, sin datos de clientes, RUT, correos ni secretos.

ARQ_CRITICA_PLAN=0: bloqueo técnico de disponibilidad de críticos; no se obtuvo
una crítica independiente para modificar el plan.
## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git sí se ejecutaron. La rama actual es `bugfix/minimax-strix-2026-10-27`; no está basada actualmente en `origin/develop`: el merge-base es `fc54069a`, `HEAD` es `0fb683e` y `origin/develop` es `b1c83a7`.
- Hay cambios ajenos sin commitear en `.githooks/pre-push:103`, `.githooks/strix-guard.sha256:1` y `app/Providers/AppServiceProvider.php:112-116`, además de `.worktrees/redis-upload-progress/` sin seguimiento. No deben descartarse, guardarse ni incluirse accidentalmente.
- El pin deseado ya está en el árbol de trabajo y en `origin/develop`: `.githooks/strix-guard.sha256:1` debe contener exactamente `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`.
- El cambio de `.githooks/pre-push:103` coincide con `origin/develop`: debe conservarse `rango="$local_sha --not --remotes"`.
- La integración simulada con el merge-base actual no presenta conflictos. `origin/develop` aporta cambios en `.env.example`, `.githooks/pre-push`, `.githooks/strix-guard.sha256`, `.github/workflows/desplegar.yml`, `Dockerfile`, `composer.lock`, `deploy/Caddyfile.ferias-api`, `docker-compose.prod.yml`, `resources/views/emails/auth/mfa.blade.php` y sus pruebas de despliegue.
- La rama local contiene la implementación del tope de recuperación y sus pruebas. Deben preservarse `TIMEBOX_MICROSEGUNDOS = 800_000` (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:82-92`), el `hit()` atómico (`:208-222`), la devolución condicionada del cupo (`:224-243`) y el registro best-effort (`:180-196`).
- Las pruebas existentes cubren esos contratos en `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:112-175`, `tests/Feature/RecuperacionConFalloNeutralTest.php:101-204` y `tests/Feature/RecuperacionDevuelveElCupoTest.php:46-130`. La revisión previa quedó aprobada; el import de `Hash` ya está corregido en `tests/Feature/TopeDeRecuperacionPorCuentaTest.php:18` (`.superpowers/minimax/tope-endurecer-2026-11-01/revision-3.md:3-14`).
- El repo es Laravel 13/PHP 8.5 con Pest (`composer.json:5,15,22,45-47`). PHPStan está fijado al nivel 8 (`phpstan.neon:4-5`). La suite Pest se ejecuta mediante `make test` (`Makefile:66-70`, `README.md:222-227`); CI también verifica Pint, PHPStan, JavaScript y Bats (`.github/workflows/ci.yml:138-157,213-223`).

## Patrones de diseño (Refactoring Guru)

**No**. La tarea es integración Git, preservación de cambios locales, fijación de un hash y verificación; no introduce colaboración entre objetos ni lógica de ejecución que justifique un patrón de diseño.

## Tarea 1: Preflight, protección de cambios ajenos y actualización de referencias

### Archivos

- No modificar archivos versionados.
- Crear únicamente si el merge queda bloqueado: `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/bloqueo.md`.
- No tocar ningún `bloqueo.md` ni plan de otro slug.

### Qué cambiar

Desde la raíz del repo:

```bash
sesion estado .
git status
git branch --show-current
git worktree list
git fetch origin --prune
```

Si `git fetch origin --prune` falla, detenerse y registrar el error exacto en el `bloqueo.md` propio, sin inventar una referencia actualizada.

Antes del merge, comprobar que el trabajo ajeno sigue presente y que solo se usan referencias explícitas:

```bash
test "$(git branch --show-current)" = "bugfix/minimax-strix-2026-10-27"
git status --short --untracked-files=all -- .githooks/pre-push .githooks/strix-guard.sha256 app/Providers/AppServiceProvider.php .worktrees
git diff --quiet HEAD -- .githooks/pre-push && exit 1
git diff --quiet HEAD -- .githooks/strix-guard.sha256 && exit 1
git diff --quiet HEAD -- app/Providers/AppServiceProvider.php && exit 1
test -d .worktrees/redis-upload-progress
test "$(tr -d '[:space:]' < .githooks/strix-guard.sha256)" = "da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
echo PRECONDICIONES_OK
```

### Test TDD completo

El bloque anterior es el test de precondiciones. Debe ejecutarse antes del merge y producir:

```text
PRECONDICIONES_OK
```

Si el merge rechaza explícitamente el árbol por cambios locales y el archivo causante no es idéntico a `origin/develop`, escribir en el `bloqueo.md` propio:

- ruta exacta;
- salida exacta de Git;
- por qué Git no puede integrar sin sobrescribirla;
- confirmación de que no se ejecutó `stash`, `reset`, `checkout`, `restore` ni `--no-verify`.

Detenerse después de escribirlo.

### Criterios de aceptación

- `origin/develop` existe después del fetch.
- `.worktrees/redis-upload-progress/` continúa sin seguimiento.
- `app/Providers/AppServiceProvider.php` continúa modificado y no se prepara para commit.
- Ningún archivo de credenciales o entorno real se abre o modifica.
- Si no hay bloqueo, el test termina con `PRECONDICIONES_OK`.

## Tarea 2: Integrar `origin/develop` con merge commit

### Archivos

El merge puede incorporar únicamente los cambios reales de `origin/develop` en:

- `.env.example`
- `.githooks/pre-push`
- `.githooks/strix-guard.sha256`
- `.github/workflows/desplegar.yml`
- `Dockerfile`
- `composer.lock`
- `deploy/Caddyfile.ferias-api`
- `docker-compose.prod.yml`
- `resources/views/emails/auth/mfa.blade.php`
- `tests/Feature/DespliegueEsperaAlCiTest.php`
- `tests/Feature/HigieneDeDespliegueTest.php`
- `tests/Feature/WorkflowDeDespliegueTest.php`

No preparar `app/Providers/AppServiceProvider.php` ni `.worktrees/`.

### Qué cambiar

Simular primero el merge con las referencias recién actualizadas:

```bash
BASE="$(git merge-base HEAD origin/develop)"
TMP="$(mktemp)"
trap 'rm -f "$TMP"' EXIT
git merge-tree "$BASE" HEAD origin/develop > "$TMP"
if rg -q '^(<<<<<<<|=======|>>>>>>>|CONFLICT)' "$TMP"; then
    sed -n '1,240p' "$TMP"
    exit 1
fi
echo MERGE_SIMULADO_SIN_CONFLICTOS
```

Si `origin/develop` ya es ancestro de `HEAD`, no ejecutar un segundo merge. En ese caso continuar con la Tarea 3 para producir el commit real del pin.

Si aún hace falta integrar:

```bash
git merge --no-ff origin/develop -m "chore(git): integra origin/develop y fija el pin de Strix"
```

No usar `--only`, `--no-verify`, `stash`, `reset`, `checkout` ni `restore`.

Reglas exactas para conflictos:

- `.githooks/pre-push`: conservar el cambio de `origin/develop`:

  ```bash
  rango="$local_sha --not --remotes"
  ```

- `.githooks/strix-guard.sha256`: conservar exactamente:

  ```text
  da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c
  ```

- En archivos de recuperación, conservar la intención de la rama actual: Timebox de `800_000`, tope basado en el retorno de `RateLimiter::hit()`, devolución solo cuando `$cobrado` y captura best-effort del logger. Integrar solamente hunks no relacionados provenientes de `origin/develop`.
- En los archivos de despliegue y sus pruebas, conservar los cambios de `origin/develop` salvo que exista un hunk local independiente; no eliminar pruebas.
- `app/Providers/AppServiceProvider.php` es trabajo ajeno y no forma parte del merge.

### Test TDD completo

Después del merge:

```bash
test -z "$(git diff --name-only --diff-filter=U)"
test -z "$(git ls-files -u)"
git diff --check
test "$(git show -s --format='%P' HEAD | wc -w)" -eq 2
echo MERGE_RESUELTO
```

Salida esperada:

```text
MERGE_RESUELTO
```

## Tarea 3: Verificar el tope, revisar el índice completo y cerrar el merge

### Archivos

- Todos los archivos realmente incluidos por el merge de la Tarea 2.
- `.githooks/strix-guard.sha256`, solo si aún no quedó en el índice con el hash requerido.
- No modificar ni preparar `app/Providers/AppServiceProvider.php`.
- No incluir `.worktrees/redis-upload-progress/`.

### Qué cambiar

Ejecutar primero la prueba específica del comportamiento que debe sobrevivir a la integración:

```bash
docker compose exec -T -e DB_DATABASE=sistema_test app \
  php -d memory_limit=1G ./vendor/bin/pest \
  tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
  tests/Feature/RecuperacionConFalloNeutralTest.php \
  tests/Feature/RecuperacionDevuelveElCupoTest.php \
  tests/Feature/RecuperacionEnElWorkerSinFugaTest.php
```

Esperado: salida Pest exitosa, sin `FAILED` ni `ERROR`.

Comprobar el pin sin mostrar ningún binario ni credencial:

```bash
test -f .githooks/strix-guard.sha256
test "$(tr -d '[:space:]' < .githooks/strix-guard.sha256)" = "da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
```

Revisar el índice completo antes de commitear:

```bash
git diff --cached --name-status
git diff --cached --check
git diff --cached --stat
git diff --cached --
```

La revisión debe confirmar que no aparece `app/Providers/AppServiceProvider.php`, `.worktrees/` ni archivos de credenciales. Preparar paths concretos, nunca `git add -A`:

```bash
git add -- <paths-resueltos-por-el-merge>
git add -- .githooks/strix-guard.sha256
```

El commit debe hacerse sin `--only` y sin `--no-verify`:

```bash
git commit -m "chore(git): integra origin/develop y fija el pin de Strix"
```

### Test TDD completo

```bash
test "$(git show -s --format='%s' HEAD)" = "chore(git): integra origin/develop y fija el pin de Strix"
test "$(git show -s --format='%P' HEAD | wc -w)" -eq 2
test "$(git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]')" = "da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c"
test -z "$(git diff --name-only --diff-filter=U)"
git status --short --untracked-files=all | rg -q 'app/Providers/AppServiceProvider.php'
git status --short --untracked-files=all | rg -q '^\?\? \.worktrees/'
echo COMMIT_DE_MERGE_VALIDO
```

Salida esperada:

```text
COMMIT_DE_MERGE_VALIDO
```

## Tarea 4: Suite completa, PHPStan y reporte de evidencia

### Archivos

Crear fuera del repo:

- `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh`
- `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificacion.txt`

Crear solo si existe un fallo:

- `/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/reporte.md`

No crear scripts de verificación dentro del repo.

### Qué cambiar

`verificar.sh` debe contener este comportamiento completo, sin imprimir variables de entorno ni secretos:

```bash
#!/usr/bin/env bash
set -uo pipefail

ESTADO=/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01
REPO="${VERIF_REPO:-/home/cesar/Dev/muni/ferias-api-graneros}"
VERIF="$ESTADO/verificacion.txt"
ETIQUETA="$1"
shift

mkdir -p "$ESTADO"
cd "$REPO"

{
    printf '=== %s ===\n' "$ETIQUETA"
    "$@"
    estado=$?
    printf '=== fin %s: salida %s ===\n' "$ETIQUETA" "$estado"
    exit "$estado"
} 2>&1 | tee -a "$VERIF"

exit "${PIPESTATUS[0]}"
```

Ejecutar:

```bash
chmod +x /home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  suite-pest env DC_EXEC_FLAGS=-T make test

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  phpstan docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  pint docker compose exec -T app ./vendor/bin/pint --test

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  bats make test-bats

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  javascript npm run test:js

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  typecheck make typecheck

/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificar.sh \
  e2e make e2e
```

Salidas esperadas:

- Pest: salida exitosa, sin líneas `FAILED`.
- PHPStan: `[OK] No errors`.
- Pint: verificación exitosa, sin archivos marcados como fallidos.
- Bats: salida con pruebas `ok`.
- JavaScript, TypeScript y Playwright: código de salida cero y sin fallos.

Si una prueba falla, ejecutar la misma verificación sobre una worktree temporal separada de `origin/develop`, sin cambiar de rama en la raíz compartida. Si el fallo se reproduce allí, registrar en `reporte.md`:

- comando exacto;
- código de salida;
- salida relevante sin secretos;
- confirmación de que también ocurre en `origin/develop`.

Si solo falla después de la integración, corregir únicamente el archivo que introdujo el fallo, sin debilitar ni eliminar pruebas, y repetir la verificación.

### Test TDD completo

```bash
VERIF=/home/cesar/Dev/muni/ferias-api-graneros/.superpowers/minimax/integrar-final-2026-11-01/verificacion.txt

test -s "$VERIF"
for etiqueta in suite-pest phpstan pint bats javascript typecheck e2e; do
    rg -q "^=== fin ${etiqueta}: salida 0 ===$" "$VERIF"
done
rg -q '\[OK\] No errors' "$VERIF"
! rg -q 'FAILED|ERROR|not ok' "$VERIF"
echo VERIFICACION_COMPLETA
```

Salida esperada:

```text
VERIFICACION_COMPLETA
```

### Criterios de aceptación

- `verificacion.txt` contiene únicamente salidas reales de los comandos ejecutados.
- No contiene valores de secretos, credenciales ni contenido de archivos de entorno.
- PHPStan finaliza en nivel 8 sin errores.
- La suite y las verificaciones complementarias finalizan con código cero.
- Si existe una falla heredada, está documentada en `reporte.md` sin cambiar el test para ocultarla.
- No se publica nada, no se hace push y no se abre PR.

## Fuera de alcance

- No rehacer ni cambiar el comportamiento del tope de recuperación.
- No modificar `app/Providers/AppServiceProvider.php`.
- No tocar `.worktrees/redis-upload-progress/`.
- No editar `bloqueo.md`, `reporte.md` ni planes de otros slugs.
- No leer ni modificar `.env`, llaves, certificados, `auth.json`, archivos SOPS ni credenciales reales.
- No cambiar Coolify, despliegues fuera de los cambios que entren automáticamente desde `origin/develop`, ni fusionar a `main`.
- No ejecutar `git push`, crear PR ni publicar artefactos.
- No usar `--no-verify`, `stash`, `reset`, `checkout`, `restore` ni `git add -A`.

PLAN_LISTO
