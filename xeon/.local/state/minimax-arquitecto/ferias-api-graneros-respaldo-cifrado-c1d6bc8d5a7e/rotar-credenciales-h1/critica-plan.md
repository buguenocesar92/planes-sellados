Revisé el plan contra el código. Encontré 10 objeciones: 2 bloquean la construcción o la verificación, 3 son riesgos de seguridad en el runbook y el resto son criterios que no se pueden verificar o pasos ambiguos. No edité nada.

**Lo que está bien (comprobado en el código):**
- La API de `FileSelection` que usa el test 1 existe (`vendor/spatie/laravel-backup/src/Tasks/Backup/FileSelection.php:22-48,58-95`).
- La exclusión de archivos y el `glob` con y sin `GLOB_BRACE` funcionan como dice el plan (`:126-170`).
- `storage_path()` sigue a `setBasePath()`, porque `storagePath` cae a `basePath('storage')` (`vendor/laravel/framework/src/Illuminate/Foundation/Application.php:629-640`).
- El disco `local` apunta a `storage/app/private` (`config/filesystems.php:39`).
- Del paquete compartido: `CifradoCast::cifrar`, `estaCifrado` y `columnasCifradasDe` existen y devuelven las columnas en el orden en que se declaran (`vendor/muni-graneros/laravel-muni-shared/src/Privacidad/CifradoCast.php:84-154`; `Solicitud.php:66-68`; `Bloqueo.php:46-47`).
- `verificacion_identidad` ya es `LONGTEXT` (migración `2026_09_02_000001`), así que el insert cifrado del test 2 no choca con un `CHECK(json_valid)`.
- `APP_PREVIOUS_KEYS` llega desde el `config/app.php` del framework, que se fusiona porque el del repo no define `previous_keys` (`config/app.php:17-40`).
- `users.sesiones_validas_desde` tiene cast `datetime` (`app/Models/User.php:151`).

## Objeciones

1. **Los tests de las Tareas 2 y 3 no tienen una base con la que correr.** Usan `RefreshDatabase`, pero `phpunit.xml:28` solo fija `DB_DATABASE=sistema_test`, no `DB_CONNECTION`. Las reglas del constructor dicen «sin Docker» y el plan no trae `## Docker permitido`. Contra SQLite, la suite de este repo falla en masa (`REGEXP_REPLACE`). Además, el paquete dice que SQLite ya escondió un defecto crítico en estas mismas tablas (`2026_09_02_000001_cifrar_el_texto_libre_del_modulo.php:15-17`). El verde que se pide no se puede alcanzar o no prueba nada.
   **Corrección:** agregar al plan una sección «Entorno de pruebas» con la receta exacta. Puede ser el script `entorno.sh` que deja listo el entorno de un slug anterior (PHP 8.5, base y Redis propios), con `DB_CONNECTION=mariadb`, `DB_HOST`/`DB_PORT` de un contenedor `pest-<slug>-db` que levante el arquitecto, y `REDIS_HOST`. O bien una línea `## Docker permitido` que diga qué contenedores puede tocar el constructor. Prefijar los tres comandos de verificación con ese entorno.

2. **Faltan búsquedas para decir que «no hay más datos cifrados con APP_KEY».** El diagnóstico (`plan.md:76-77`) solo buscó en `app/`, `database/`, `config/` y `routes/`. No buscó en el resto de `vendor/muni-graneros/**` (Graph, SSO Keycloak, notificaciones base), que puede cifrar con `Crypt::` valores en caché o en tablas. No pude comprobarlo: no hay grep en esta sesión.
   **Corrección:** el arquitecto corre esto antes de sellar y anota el resultado con archivo:línea:
   ```
   grep -rnE "Crypt::|encryptString|decryptString|->encrypt\(|'encrypted|AsEncrypted" vendor/muni-graneros --exclude-dir=tests
   ```
   Lo que aparezca entra en `columnas()` o queda en «Fuera de alcance» con su motivo. Agregar también al diagnóstico `SESSION_ENCRYPT` (`config/session.php:51`).

3. **El plan deja la clave filtrada válida hasta 7 días por defecto (R8).** Mientras siga en `APP_PREVIOUS_KEYS`, quien tenga el volcado puede falsificar URLs firmadas: el propio plan cita `RoutingServiceProvider.php:81`. Eso va contra el objetivo 2.
   **Corrección:**
   - R8: el valor por defecto pasa a ser (b), quitar la clave ya y aceptar que los trabajos retrasados fallen. (a) queda solo si César lo decide, con un tope en horas.
   - Diagnóstico: listar con archivo:línea las rutas `signed`/`temporarySignedRoute` y qué permite forjar cada una.

4. **Puede quedar algo ilegible después de quitar la clave vieja (R7→R8).** Entre el R7 y el R8 pueden caer en `failed_jobs` trabajos cifrados con la clave vieja. El R9 los detecta recién cuando ya se quitó la clave.
   **Corrección:** al inicio del R8, antes de `poner APP_PREVIOUS_KEYS` vacío, correr `art seguridad:recifrar --ejecutar` y luego `art seguridad:recifrar --comprobar`. Seguir solo si este último sale 0.

5. **El R5 cambia la contraseña solo de `<usuario>@%`.** La consulta de `mysql.user` muestra todos los hosts del usuario, pero `sql_usuario` fija `` `%s`@`%%` ``. Si existe `<usuario>@localhost` u otro host, ese conserva la contraseña filtrada.
   **Corrección:** generar un `ALTER USER` por cada par `User, Host` que devuelva la consulta, para el usuario de la app y para `root`. Además: «si aparece un host no previsto, DETENERSE».

6. **Corte de minutos en el R5 con el worker que tarda en detenerse.** `docker-compose.prod.yml:88` fija `stop_grace_period: 960s`. Tras la fase 1, `up --force-recreate … worker` puede esperar hasta 16 minutos mientras los trabajos en curso abren conexiones nuevas con la contraseña ya cambiada y fallan.
   **Corrección:** antes de la fase 1, agregar `$C stop -t 960 worker` y esperar a que termine. En el aviso de la ventana, poner el peor caso real del corte.

7. **El R9 usa `ferias:vigilar` como prueba de credenciales, pero no lo es.** El comando siempre sale 0 y solo envía algo si hay una señal encendida (`app/Console/Commands/VigilarFerias.php:13-15,27-37`). No comprueba Graph ni Telegram.
   **Corrección:** reemplazarlo por un envío explícito y verificable. Por ejemplo, el comando de correo de prueba que exista (nombrarlo con archivo:línea) a una casilla municipal, más un `getMe` de Telegram que muestre solo el código HTTP. Si no existe tal comando, sacarlo del R9 y no prometer esa verificación.

8. **El R9 compara `migrate:status` con un número que nunca se guardó.** Exige «igual que antes del R5», pero ningún paso lo registra.
   **Corrección:** en el R3, agregar `art migrate:status | grep -c Ran` y anotar el número en el informe.

9. **El R3 y el R7 no dicen qué hacer si el comando no sale 0.**
   **Corrección:**
   - R3: si `--comprobar` no sale 0, ya hay filas cifradas con otra clave. DETENERSE y diagnosticar antes de rotar.
   - R7: si `--ejecutar` sale 1 solo por «Saltados», volver a correrlo hasta que dé `Saltados por cambio concurrente: 0.`, y recién después `--comprobar`.

10. **La ruta del repositorio de secretos está escrita a mano.** El plan fija `SEC=/srv/app-ferias/secretos-graneros`, pero el workflow usa `RUTA_SECRETOS` o `$HOME/secretos-graneros` (`.github/workflows/desplegar.yml:242,246`).
    **Corrección:** sacar el valor con `gh variable get RUTA_SECRETOS` (cuenta muni-graneros) y, si está vacía, usar `$HOME/secretos-graneros` del usuario `app-ferias`.

CRITICA: OBJECIONES
