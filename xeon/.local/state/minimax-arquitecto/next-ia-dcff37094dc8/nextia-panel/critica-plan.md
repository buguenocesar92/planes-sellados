Contrasté el plan con el código. Lo central está bien: `Panel::plugin()` llama a `register()` en el acto (`vendor/filament/filament/src/Panel/Concerns/HasPlugins.php:17`), así que el `<link>` de `tema.css` queda después del del kit. Existe `defaultAvatarProvider` (`HasAvatars.php:12`). `password` se cifra solo por su cast `hashed` (`User.php:55`). La clave de modo oscuro es `filament:theme:mode` (`base.blade.php:104-114`). `server.php` usa `getcwd()` (`:3,23`). Revisé además las líneas citadas del CSS del kit y la fórmula del avatar: con L=35 el peor tono da unos 4,1:1 (la prueba sale roja hoy) y con L=30 da unos 5,3:1. Quedan estas objeciones:

1. **La guardia de 1b no protege la base de datos real de desarrollo.** El panel ya usa SQLite por defecto (`.env.example:27`, `config/database.php:20`) y `filament-admin/database/database.sqlite` existe. Por eso `config("database.default") = sqlite` se cumple también contra la base real. Además, la conexión sqlite lee `'url' => env('DB_URL')` (`config/database.php:37`). Si el `.env` define `DB_URL`, esa URL manda sobre el `DB_DATABASE` exportado. En ese caso `migrate --force` y los dos `db:seed` se ejecutan sobre la base real, y la comprobación del paso 6 llega tarde, con los datos ya escritos.
   **Corrección:** en el paso 1, exportar también `DB_URL=`. En 1b, reemplazar la guardia por:
   `[ "$(env -C filament-admin php artisan tinker --execute='echo config("database.connections.sqlite.database");')" = "$DB_DATABASE" ] && [ -z "$(env -C filament-admin php artisan tinker --execute='echo (string) config("database.connections.sqlite.url");')" ] || exit 1`.

2. **El entorno del servidor de capturas puede heredar valores del `.env` real que hacen fallar 5d o el login por motivos ajenos al tema.** Hoy no se fijan `APP_URL` ni `SESSION_SECURE_COOKIE`:
   - `APP_URL` vale `http://localhost:8000` en `.env.example:5`. Cualquier URL armada con `config('app.url')` fallaría la regla `hostname === '127.0.0.1'`.
   - Con `SESSION_SECURE_COOKIE=true` el login por HTTP no persiste.

   **Corrección:** en el paso 1, después de elegir `PUERTO`, exportar `APP_URL="http://127.0.0.1:$PUERTO" ASSET_URL= SESSION_SECURE_COOKIE=false`. `PUERTO` tiene que elegirse antes del paso 1, no en el 4.

3. **Los comandos de verificación (Tarea 1, Tarea 2 y final) no coinciden con los del propio repo.**
   - `composer test` hace `config:clear` antes de `artisan test` (`composer.json:64-67`). Con una config cacheada, la prueba ignora el `DB_DATABASE=:memory:` de `phpunit.xml:28`, y `RefreshDatabase` (`tests/Pest.php:22`) vaciaría `database/database.sqlite`.
   - `composer stan` usa `--memory-limit=1G` (`composer.json:68`). Sin ese límite, PHPStan puede caerse por memoria y dejar un rojo falso.

   **Corrección:** usar `env -C filament-admin php artisan config:clear && env -C filament-admin php artisan test --compact && env -C filament-admin vendor/bin/phpstan analyse --no-progress --memory-limit=1G` en las tres secciones.

CRITICA: OBJECIONES
