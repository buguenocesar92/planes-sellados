# Plan: Filament 5.12.2 y parches de Symfony y league/csv para dejar `composer audit` limpio

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-filament` · rama
`feature/filament-5-12-2-seguridad`, creada desde `origin/develop` (3b062ed). Urgente de seguridad, pedido por el
coordinador dev-8d el 30-nov.

Reglas de trabajo para quien construye:
- Un commit local, con mensaje en español que diga el porqué, **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge: eso lo hace el arquitecto.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto ni sus scripts, ni
  `~/.local/state/portal-filament/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. Puede tardar en arrancar porque hace fila.
  **No cambies `CARGA_MAX_*` ni ninguna otra variable de carga-segura**: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-filament/pest.sh [args de pest]` (Pest en el host, con base propia).
- `vendor/` y `public/build/` ya están copiados de `origin/develop`. El único cambio de dependencias permitido es el
  comando exacto de la Tarea 1.

## Diagnóstico

`composer audit --locked` sobre `origin/develop` da 25 avisos en 12 paquetes:
- Filament: el lock está en `v5.11.0` (`composer.lock`; `composer.json:19` pide `^5.10.1`) y hay 18 avisos para
  `<5.12.0` y `<5.12.1`. Entre ellos:
  - bypass de autorización en acciones montadas (PKSA-tpx2-95gx-cb2w);
  - enumeración de correos en el login (PKSA-75ty-vbr6-frrn);
  - mezcla de tenancy entre paneles (PKSA-wry4-pzwr-3r84);
  - inyección de fórmulas en exportaciones (PKSA-mbjx-ngff-qg4s);
  - el resto en `forms`, `tables`, `schemas`, `support` y `notifications`.
- Symfony 8.1.10/8.1.11:
  - `http-kernel` (CVE-2026-133743);
  - `routing` (CVE-2026-133746 y CVE-2026-133754);
  - `mailer` (CVE-2026-133751 y CVE-2026-133755);
  - `html-sanitizer` (CVE-2026-133756).
  Se corrigen en 8.1.12.
- `league/csv` 9.29.0: DoS en `CharsetConverter`, corregido en 9.30.0.

El CI corre `composer audit --no-dev --format=plain` (`.github/workflows/ci.yml:165`), así que hoy falla.

El arquitecto probó con `--dry-run` el comando de la Tarea 1. Da 19 actualizaciones, ninguna de versión mayor, y
Symfony se queda en 8.1.x. Los paquetes que cambian son:
- `filament/*` 5.11.0 → 5.12.2;
- `livewire/livewire` 4.4.8 → 4.4.10;
- `symfony/{http-kernel,http-foundation,html-sanitizer}` → 8.1.13;
- `symfony/{routing,mailer,mime}` → 8.1.12;
- `league/csv` → 9.30.0.

`composer update` a secas o con `-W` sube toda la familia Symfony a 8.2.0 y PHPStan a 2.3.7. **Eso no se hace.**

`post-autoload-dump` corre `php artisan filament:upgrade`, que vuelve a publicar los assets versionados de Filament en
`public/js/filament`, `public/css/filament` y `public/fonts/filament`. Esos cambios van en el mismo commit, porque los
assets deben corresponder a la versión instalada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una actualización de dependencias, sin código de aplicación.

## Tarea 1: actualizar Filament, Livewire, los parches de Symfony y league/csv

Rojo (debe fallar antes del cambio):
`bash $S/verificar.sh filament-5-12-2-seguridad 1 --rojo 'composer audit --locked'`

Cambio:
1. En `composer.json`, cambiar `"filament/filament": "^5.10.1"` por `"filament/filament": "^5.12.2"`. Es la única línea
   de `composer.json` que cambia.
2. Correr exactamente esto, desde la raíz del worktree:
   ```
   ~/bin/carga-segura portal-filament-update -- composer update 'filament/*' league/csv livewire/livewire symfony/http-kernel symfony/routing symfony/mailer symfony/html-sanitizer symfony/http-foundation symfony/mime --with symfony/http-kernel:~8.1.12 --with symfony/routing:~8.1.12 --with symfony/mailer:~8.1.12 --with symfony/html-sanitizer:~8.1.12 --with symfony/http-foundation:~8.1.12 --with symfony/mime:~8.1.12
   ```
   Si composer pide algo más, **no** se agrega `-W` ni `--with-all-dependencies`. Se escribe `bloqueo.md` con la
   salida literal y se para.
3. Comprobar que `git diff --stat composer.lock` solo cambia los 19 paquetes del diagnóstico. Comprobar que ningún
   `symfony/*` quedó en 8.2: `grep -A1 '"name": "symfony/' composer.lock | grep -c '"v8.2'` → `0`.
4. Commit con `composer.json`, `composer.lock` y los archivos cambiados bajo `public/js/filament`,
   `public/css/filament` y `public/fonts/filament`, si los hay. No se commitea `vendor/` ni `public/build/`, que están
   ignorados. Si `filament:upgrade` deja cambios fuera de esas rutas (por ejemplo en `bootstrap/cache` o en
   `resources/js/typescript-transformer-manifest.json`), **no** se commitean: se restauran con
   `git checkout -- <ruta>`.

Verificación:
- `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer audit --locked'` → salida 0, sin avisos.
- `bash $S/verificar.sh filament-5-12-2-seguridad 1 'composer audit --no-dev --format=plain'` → salida 0 (el mismo
  paso del CI).

## Tarea 2: la suite no tiene fallas nuevas

La suite completa tiene fallas de entorno en este host: el registro Postgres no está y falta `pdo_pgsql`. Fallan igual
en `origin/develop`. El arquitecto corrió la línea base sobre `origin/develop` con `--log-junit` en
`~/.local/state/portal-filament/base.xml`. Esta tarea no cambia código: solo comprueba que la actualización no rompe
nada.

Verificación (en este orden, cada una por `verificar.sh`):
- `bash $S/verificar.sh filament-5-12-2-seguridad 2 '~/bin/carga-segura portal-filament-pest -- ~/.local/state/portal-filament/pest.sh --log-junit /home/cesar/ai-worktrees/hefesto-portal-filament/.superpowers/minimax/filament-5-12-2-seguridad/despues.xml; ~/.local/state/portal-filament/comparar.sh /home/cesar/ai-worktrees/hefesto-portal-filament/.superpowers/minimax/filament-5-12-2-seguridad/despues.xml'`
  → salida 0 y «sin fallas nuevas». La salida de Pest se ignora a propósito porque las fallas de entorno la dejan en
  1; la que cuenta es la de `comparar.sh`.
- Si `comparar.sh` lista fallas nuevas: corregir solo lo que la actualización de Filament o Livewire rompió, con un
  test que lo cubra y sin tocar tests existentes para que pasen, y repetir. Si la corrección exige cambiar
  comportamiento visible, escribir `bloqueo.md` y parar.

Verificación final (por `verificar.sh filament-5-12-2-seguridad final '<comando>'`):
- `composer audit --locked` → 0.
- `~/bin/carga-segura portal-filament-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo, sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-filament-pest -- ~/.local/state/portal-filament/pest.sh tests/Feature/Sitio tests/Feature/ApiPublica` → 0.

## Fuera de alcance

- Subir Symfony a 8.2, PHPStan, Rector, Laravel o cualquier paquete fuera de los 19 del diagnóstico.
- Las fallas de entorno que también ocurren en `origin/develop`.
- Cambios de código de la aplicación, de vistas o de configuración. Push, PR, merge y despliegue.

PLAN_LISTO
