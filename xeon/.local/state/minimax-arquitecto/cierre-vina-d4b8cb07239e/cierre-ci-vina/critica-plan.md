Revisé el plan contra el código. Tiene 11 objeciones; 1, 2 y 4 son las que más pesan, porque con ellas una tarea puede salir en verde sin haber hecho lo que promete.

1. **La precondición está al revés (plan.md:10).** `git merge-base --is-ancestor HEAD origin/main` pide que HEAD esté detrás de `origin/main`. Hoy pasa porque HEAD = `7a9e23b`, pero falla en cuanto el constructor commitea algo, por ejemplo al reintentar tras `revisar` con salida 2. **Corrección:** `git merge-base --is-ancestor origin/main HEAD && echo ok`.

2. **El rojo de la Tarea 1 acepta cualquier fallo (plan.md:42-44).** `--rojo` solo pide una salida distinta de 0: también saldría en rojo si la ruta del `.txt` está mal o falta `vendor`. El texto exige «already in use», pero el comando no lo comprueba. **Corrección:** `--rojo 'out=$(env -C …/api php -r "…" 2>&1); echo "$out"; ! printf "%s" "$out" | grep -q "already in use"'`. Así solo sale en rojo si aparece ese mensaje concreto.

3. **La Tarea 1 no deja un test de regresión en la suite.** Arregla el modelo con un `php -r` suelto. `EtapasDeVinificacionTest.php:10` lo usa, pero necesita PostgreSQL y no corre en el Xeon. **Corrección:** agregar `api/tests/Unit/ModeloEtapaVinificacionTest.php`, que extienda `PHPUnit\Framework\TestCase` y no use base de datos. Debe crear `new \App\Models\EtapaVinificacion()` y comprobar que `getCasts()['etapa'] === \App\Enums\EtapaVinificacion::class`. Verificación: `env -C …/api php vendor/bin/phpunit --testsuite=Unit`. Con el import original el archivo no compila, así que el test falla.

4. **La Tarea 2 pasa aunque no se commitee nada (plan.md:65).** `install-ci.sh api && php artisan --version` corre en el worktree, donde `artisan`, `public/` y `composer.lock` ya existen sin trackear. No demuestra lo que pide la tarea («un clon limpio arranca»). **Corrección:** verificar sobre HEAD exportado:
   ```bash
   d=$(mktemp -d); git -C /home/cesar/ai-worktrees/cierre-vina archive HEAD | tar -x -C "$d" && bash "$d/scripts/install-ci.sh" api && env -C "$d/api" php artisan --version
   ```

5. **`git commit --only -- <rutas>` no sirve para archivos nuevos (plan.md:16).** Con rutas sin trackear (`api/artisan`, `api/public/index.php`, `api/composer.lock`, `Controller.php`, `scripts/install-ci.sh`, `.github/workflows/ci.yml`, los `.gitignore` de `storage`) git responde «pathspec did not match any file(s) known to git». **Corrección:** indicar `git add -- <rutas exactas>` y después `git -c core.fsmonitor=false commit --only -- <mismas rutas>`. Prohibir `git add api/storage` y `git add -A`: `api/.gitignore` no ignora `/storage/app/*`, y `storage/app/private/` podría arrastrar archivos. Los `.gitignore` de `storage` se agregan uno por uno (hay 11).

6. **El diagnóstico del esqueleto es impreciso y deja pasos ambiguos (plan.md:21 y 52-54).** `api/bootstrap/app.php` ya está versionado: está en el worktree y no aparece como `??`. `bootstrap/app.php:20-25` no referencia `providers.php`, y `api/bootstrap/cache/.gitignore` ya existe. **Corrección:** quitar «`bootstrap/app.php`/`providers.php` si faltan» y «`.htaccess` si aplica». El despliegue es FrankenPHP: no se crea `.htaccess` ni `providers.php`. La lista exacta a versionar es `api/artisan`, `api/public/index.php`, `api/composer.lock`, `api/app/Http/Controllers/Controller.php` y los 11 `api/storage/**/.gitignore`. Además hay que corregir el comentario de `api/.gitignore:4` («El esqueleto de Laravel lo genera Composer»), que contradice la tarea.

7. **El criterio de `laravel/tinker` no se puede verificar (plan.md:61-62).** «Si impide resolver dependencias» no dice con qué comando se decide. **Corrección:** con la restricción de `origin/main`, correr `git show origin/main:api/composer.json` y luego `composer update laravel/tinker --dry-run`. Si sale distinto de 0, se deja `^3.2` y se pega la salida en el reporte; si sale 0, se revierte. Hay que registrarlo con `verificar.sh … 2`.

8. **La web no tiene verificación local, aunque el título promete que compila.** La Tarea 2 genera `package-lock.json` (no hay lockfile en `web/`) y la Tarea 3 agrega el job «Nuxt typecheck», pero nada lo prueba. No necesita base de datos, así que corre en el Xeon. **Corrección:** agregar en la Tarea 2:
   ```bash
   bash $S/verificar.sh cierre-ci-vina 2 'bash …/scripts/install-ci.sh web && env -C …/web npm run typecheck'
   bash $S/verificar.sh cierre-ci-vina 2 'test -f …/web/package-lock.json && git -C …/cierre-vina ls-files --error-unmatch web/package-lock.json'
   ```
   También hay que confirmar que `web/.gitignore` cubre `node_modules/`, `.nuxt/` y `.output/`. Si no, la comprobación de árbol limpio de la tarea final falla.

9. **La Tarea 3 copia versiones de la plantilla que no son las de este repo (plan.md:26 y 72-77).**
   - La plantilla usa `postgres:18.6`, pero vina despliega `postgres:17.6-alpine` (`deploy/docker-compose.dev.yml:17`). **Corrección:** usar `postgres:17.6-alpine` en el servicio del job `api`.
   - Crear el rol a mano duplica lógica que ya existe. **Corrección:** reutilizar `deploy/postgres/inicializar-rol.sh` (`docker-compose.dev.yml:39`, variables `APP_DB_ROLE`/`APP_DB_PASSWORD`). Después hay que cambiar el dueño de `vina_test` a `vina_app`: en PostgreSQL 15 o superior, sin ser dueño no puede crear en `public` y `RefreshDatabase` falla.
   - El plan no fija PHP. **Corrección:** `setup-php` con `php-version: '8.4'` y `extensions: pdo_pgsql, intl`, más un paso `php -r 'exit(version_compare(PHP_VERSION,"8.4.27",">=")?0:1);'`. Es coherente con el candado CVE de `tests/Unit/MitigacionPhp2ShellVinaTest.php:40`.

10. **La comprobación de la Tarea 3 (plan.md:82) no demuestra que la suite corra sin privilegios.** Un grep de `NOBYPASSRLS` y `vendor/bin/phpunit` pasa aunque estén en un comentario. También pasa si el job define `DB_USERNAME: postgres`: las `<env>` de `phpunit.xml` no pisan variables ya definidas, el superusuario se salta la RLS y la suite de Aislamiento deja de medir lo que promete. **Corrección:**
    - Exigir en el workflow, antes de phpunit, un paso que falle si el rol tiene privilegios: `psql -U vina_app -d vina_test -tAc "select rolsuper or rolbypassrls from pg_roles where rolname=current_user"` debe devolver `f`.
    - Agregar al check local: `! grep -nE "DB_USERNAME:\s*postgres" $f && grep -q "rolbypassrls" $f`.

11. **El job de Gitleaks no se prueba antes de publicar.** `phpunit.xml:86` trae `AUTHENTIK_CLIENT_SECRET value="secreto-de-pruebas-no-real"` y `:80` trae `DB_PASSWORD`. La regla `generic-api-key` puede marcarlos y el job saldría rojo en GitHub. **Corrección:** en la tarea final, `gitleaks dir /home/cesar/ai-worktrees/cierre-vina --no-banner` si está instalado. Si marca `phpunit.xml`, agregar un `.gitleaks.toml` con allowlist limitada a ese archivo y esas dos claves, sin desactivar reglas globales.

No pude correr comandos (solo lectura), así que no confirmé si `actionlint` y `gitleaks` están instalados en el Xeon, ni si `origin/develop:.github/workflows/ci.yml` existe en el clon de `hefesto-app-parqueadero`. El clon sí existe, pero esa ruta no está en su working tree. El plan debe pedir ambas comprobaciones al principio y, si algo falla, escribir `bloqueo.md`.

CRITICA: OBJECIONES
