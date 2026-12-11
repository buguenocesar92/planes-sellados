# Plan: incidente H-1 en ferias-api-graneros — rotar credenciales, rotar APP_KEY con recifrado y sacar los secretos del respaldo

## Datos de cliente: no

Slug: `rotar-credenciales-h1`. Mismo worktree y misma rama que `respaldo-cifrado-obligatorio`:
`/home/cesar/ai-worktrees/ferias-api-graneros-respaldo-cifrado`, rama
`feature/claude-respaldo-cifrado-obligatorio-20261206` (base `graneros/develop`, `0cf0fae`). Va en el **mismo
despliegue** que ese plan. **Zona sensible** (cifrado en reposo, sesiones, respaldo con datos personales): la
aprobación del revisor queda provisional hasta `confirmar`.

**Precondición para construir (comprobado el 7-dic, ronda 4: NO se cumple todavía).** La rama sigue en `0cf0fae`;
`respaldo-cifrado-obligatorio-a` quedó **sellado** el 7-dic (`respaldo-cifrado-obligatorio-a/autorizacion-sellado.md`,
base `0cf0fae`) pero **no construido**: `app/Listeners/ExigirRespaldoCifradoEnProduccion.php` no existe en ninguna
rama local ni remota (`git for-each-ref` + `git cat-file -e`), tampoco en `graneros/develop` (`323bcfc`). Orden: se
construye `-a` en esta misma rama y recién después se sella y construye este plan; no se rebasa la rama (su base
`0cf0fae` es la de `-a`). Las Tareas 1 y 2 de
`respaldo-cifrado-obligatorio` se partió en `-a` (código del candado) y `-b` (workflow). Este plan depende solo de
**`respaldo-cifrado-obligatorio-a`**: su listener, el `'encryption' => 'aes256'` de `config/backup.php` y su bloque de
`.env.example` tienen que estar commiteados en la rama. Comprobación mecánica, desde el worktree:

```bash
test -f app/Listeners/ExigirRespaldoCifradoEnProduccion.php \
  && test -f tests/Feature/RespaldoCifradoObligatorioTest.php \
  && grep -q "'encryption' => 'aes256'" config/backup.php \
  && grep -q 'ExigirRespaldoCifradoEnProduccion' .env.example \
  && c=$(git log -1 --format=%H --diff-filter=A -- app/Listeners/ExigirRespaldoCifradoEnProduccion.php) \
  && [ -n "$c" ] && git merge-base --is-ancestor "$c" HEAD && echo PRECONDICION_OK
```

Si no imprime `PRECONDICION_OK`, el constructor **se detiene y lo reporta**: los dos planes tocan `config/backup.php` y
`.env.example` (en bloques distintos) y este se construye encima. Como la Tarea 1 de ese plan agrega líneas a
`.env.example`, en este plan las referencias a `.env.example` se citan **por nombre de clave**, no por número de línea.

## Objetivo

Los zips de spatie/laravel-backup de ferias quedaron en claro en el VPS desde el 26-oct y probablemente llevaban el
`.env` completo. Decisión de César (6-dic):

1. Rotar todo lo que el municipio puede regenerar (base, Redis, claves propias); lo que depende de un proveedor externo
   queda en «Tareas de César».
2. Rotar `APP_KEY` con `APP_PREVIOUS_KEYS` y **recifrar** las columnas cifradas, de modo que al final todo sea legible
   **solo** con la clave nueva y `APP_PREVIOUS_KEYS` vuelva a quedar vacía.
3. Excluir del respaldo de spatie el `.env` y cualquier otro secreto del árbol.
4. Todo con respaldo cifrado previo; valores nuevos a `secretos-graneros` `ferias/produccion.enc.env` por stdin, sin
   imprimirlos.
5. (Ronda 3) `FERIAS_QR_CLAVE_ANTERIOR` caduca sola en una fecha configurable, `FERIAS_QR_CLAVE_ANTERIOR_HASTA`
   (`AAAA-MM-DD`, inclusive, hora de Chile). La fecha **no** va fija en código: se pone al rotar. Sin fecha, o con una
   inválida, la anterior se rechaza.

**Calendario (decisión de César, 6-dic):** esta noche no se rota nada. El código de este plan se construye y despliega
cuando se reanude (pausa hasta el jueves); la rotación en producción la hace César cuando avise, después de las ferias.
El procedimiento operativo de BD, root y Redis vive en `~/Dev/reports/muni/rotacion-ferias-20261206/` (lo prepara otro
agente; este plan no lo edita) y el runbook de abajo lo referencia.

## Diagnóstico (archivo:línea)

Líneas sobre `0cf0fae` (más `respaldo-cifrado-obligatorio-a`, que no toca estas líneas).

**Versiones.** `composer.json:15` PHP `^8.5`, `:22` `laravel/framework ^13.0` (lock: **v13.44.1**), `:32`
`spatie/laravel-backup ^10.0` (lock 10.3.3). Doc de Laravel 13 (context7, `encryption.md` «Gracefully Rotating
Encryption Keys»): `APP_PREVIOUS_KEYS` separada por comas; cifra siempre con la actual y al descifrar prueba la actual y
luego las anteriores.

**Por qué el `.env` entra al zip.**
- `config/backup.php:28-30` `'include' => [base_path()]`; `:38-42` `exclude` solo `vendor`, `node_modules`,
  `storage/framework`. En el contenedor `base_path()` es `/app`, y `docker/docker-entrypoint.prod.sh:28-31` copia
  `/app/.env.host` (montado desde el `.env` del host, `docker-compose.prod.yml` volumen `./.env:/app/.env.host:ro`) a
  `/app/.env`, y el entrypoint corre `config:cache` en cada arranque (`docker/docker-entrypoint.prod.sh:350`), que
  escribe los valores ya resueltos en `/app/bootstrap/cache/config.php`: **los tres archivos con todos los secretos
  viven dentro de `base_path()`**. Excluir solo `.env*` no basta.
- Ojo: el respaldo programado (`routes/console.php:21`) y el del despliegue (`.github/workflows/desplegar.yml:394`)
  usan `--only-db`, que no incluye archivos. Si los zips llevaban `.env`, alguien corrió `backup:run` **sin**
  `--only-db` (a mano). El paso R0 del runbook cuenta, sin abrir nada, cuántos zips tienen una entrada `.env`.
- Aun con solo la base, el volcado trae la tabla `sessions` (`database/migrations/0001_01_01_000000_create_users_table.php:35-41`,
  `SESSION_DRIVER=database` en `.env.example`): **los identificadores de sesión vigentes se filtraron**.
- `vendor/spatie/laravel-backup/src/Tasks/Backup/FileSelection.php:149-170` (`sanitize`): cada `exclude` pasa por
  `glob()` **en cada `backup:run`** (`BackupJobFactory.php:23-24` → `createFileSelection` → `excludeFilesFrom`; la
  caché de configuración guarda solo el patrón como texto); lo que no existe en ese momento se ignora. `:126-140`
  excluye por prefijo de ruta real. Cuando corre un respaldo, `/app/.env` y `/app/.env.host` existen, así que un patrón
  `base_path('.env*')` los atrapa. En Alpine sin `GLOB_BRACE` cae a `glob()` simple (`:162-169`): el patrón sigue
  sirviendo porque empieza con un `.` literal.
- Firebase: la cuenta de servicio va como secreto de compose en `/var/run/ferias/firebase-sa.json`
  (`docker-compose.prod.yml:39-42`, `:62`), **fuera** de `base_path()`: no debería estar en los zips. En desarrollo
  `FIREBASE_SA_FILE` (comentada en `.env.example`) puede apuntar dentro del árbol; se excluye `*firebase*.json` igual.
  `.gitignore:6` ya ignora `/storage/*.key` (claves OAuth de Passport/Sanctum si existieran).

**Qué cifra APP_KEY en esta base (recifrado).**
- `app/Models/*`: **ningún** cast `encrypted*` ni `EncryptedSeguro` (revisados los `casts()` de los 13 modelos; el único
  cast sensible es `User.php:147` `'password' => 'hashed'`, que no depende de APP_KEY). `grep` de `Crypt::`,
  `encryptString` y `EncryptedSeguro` en `app/`, `database/`, `config/`, `routes/`: cero.
- Las columnas cifradas vienen del paquete compartido, cuyas migraciones se cargan solas
  (`vendor/muni-graneros/laravel-muni-shared/src/MuniSharedServiceProvider.php:82`):
  - `src/Privacidad/Modelos/Solicitud.php:66-68` → `privacidad_solicitudes.detalle`, `.fundamento_resolucion`,
    `.verificacion_identidad` (`:array`), con `CifradoCast`.
  - `src/Privacidad/Modelos/Bloqueo.php:46-47` → `privacidad_bloqueos.motivo`, `.levantado_motivo`.
  - `src/Privacidad/Bloqueos.php:187` y `:280` escriben con `CifradoCast::cifrar()` por query builder.
  - `src/Privacidad/CifradoCast.php:84-110`: `cifrar()` = `Model::currentEncrypter()->encrypt($claro, false)`;
    `descifrar()` usa `decrypt($crudo, false)`, que prueba la actual y luego las anteriores
    (`vendor/laravel/framework/src/Illuminate/Encryption/Encrypter.php:165`, `:377-379`). Un payload que no valida con
    ninguna **lanza** `DecryptException` (`docs/privacidad/modulo.md:100-103` del paquete: «Rotarla sin recifrar deja
    ilegible el expediente ARCOP»).
  - Los triggers de inmutabilidad (`src/Privacidad/InmutabilidadEnBaseDeDatos.php:87-88`) cubren solo
    `privacidad_textos` y `privacidad_bitacora`: un `UPDATE` de `solicitudes`/`bloqueos` no choca con ellos.
- Trabajos `ShouldBeEncrypted` (`app/Jobs/GenerarExportacion.php:39`, `app/Jobs/EnviarSms.php:27`, siete
  notificaciones en `app/Notifications/`): `vendor/laravel/framework/src/Illuminate/Queue/Queue.php:201` cifra
  `serialize(clone $job)` con APP_KEY. Los pendientes en Redis y los de `failed_jobs.payload` (`data.command`) solo se
  abren con la clave vieja mientras esté en `APP_PREVIOUS_KEYS`.
- **Patrón a seguir:** no hay comando de recifrado en el repo ni en el paquete (`grep -ri "recifr|reencrypt"`: cero).
  El más cercano es `vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Console/CifrarTextoLibreCommand.php:34-140`
  (simulación por defecto y `--ejecutar`, candado de caché, `chunkById(500)`, `UPDATE` condicionado al valor leído,
  conteos sin contenido, columnas sacadas de `CifradoCast::columnasCifradasDe()`). El comando nuevo copia esa forma.

**Lo que la rotación de APP_KEY rompe o no rompe.**
- `APP_PREVIOUS_KEYS` **mantiene** las sesiones: `Cookie/Middleware/EncryptCookies.php:115` valida el prefijo con
  `getAllKeys()`, y las URL firmadas aceptan las anteriores (`Routing/RoutingServiceProvider.php:81`). Como los id de
  sesión se filtraron en el volcado, **hay que cerrar las sesiones a propósito** (Tarea 3): borrar `sessions`, cortar
  con `users.sesiones_validas_desde` (lo aplica `app/Http/Middleware/CerrarSesionesRevocadas.php:111-121`) y olvidar
  `remember_token` (como `database/migrations/2026_09_02_120000_olvidar_los_testigos_de_recordarme.php:30`).
  **Aviso para César: todos los funcionarios del panel quedan deslogueados.**
- HMAC con `config('app.key')`, sin soporte de claves anteriores: `app/Support/Seguridad/HuellaDeCuenta.php:54-59`,
  `app/Listeners/RegistrarAcceso.php:30-44` (huellas del registro de accesos), `app/Support/HuellaMfa.php:29-35`
  (códigos MFA pendientes), limitadores `app/Providers/AppServiceProvider.php:605-608` y `:668`,
  `app/Http/Controllers/Ferias/InscripcionController.php:1349`, `:1483`, `app/Http/Middleware/AutorizarFormularios.php:79`.
  Efecto: se reinician los contadores de intentos, se corta la correlación de huellas anteriores y los códigos MFA en
  curso dejan de servir (se pide otro). Aceptable; no se toca.
- Tokens Sanctum (`personal_access_tokens`) se guardan como SHA-256 del token: no dependen de APP_KEY ni sirven desde el
  volcado. El QR del voucher usa su clave propia, no APP_KEY (`app/Ferias/Fiscalizacion/CodigoDeVerificacion.php:24`).

**Credenciales que existen (solo nombres; fuentes: `.env.example`, `config/*.php`, compose, config del paquete).**
Es el inventario de la **plantilla**, no del `.env` filtrado: puede faltar algo (p. ej. el DSN de Sentry,
`sentry/sentry-laravel` en `composer.json:30`, cuya config fusiona el paquete; credenciales de SSO o de discos
remotos). El paso R4a del runbook lista los **nombres** reales de `ferias/produccion.enc.env` y clasifica cada uno.
- Generables por el municipio: `APP_KEY`, `DB_PASSWORD` (`.env.example`) y `DB_ROOT_PASSWORD`
  (`docker-compose.prod.yml:146-147`), `REDIS_PASSWORD` (`.env.example`; Redis la toma de `REDISCLI_AUTH` al
  arrancar, `docker-compose.prod.yml:215-216`), `BACKUP_ARCHIVE_PASSWORD` (`.env.example`, hoy vacía),
  `FERIAS_QR_CLAVE`/`_ANTERIOR` (`config/ferias.php:453-454`), `FERIAS_PASE_CLAVE`/`_ANTERIOR` (`:436-437`, compartida
  con el sitio web-graneros), `PERSONAS_API_TOKEN`/`SERVICIOS_API_TOKEN` (`config/services.php:35`, solo si
  `PERSONA_RESOLVER` no es `local` en `.env.example`).
- De proveedor externo: `MICROSOFT_GRAPH_CLIENT_SECRET` (+ `_CLIENT_ID`, `_TENANT_ID`, `_SECRET_VENCE`; config del
  paquete compartido), `MAIL_PASSWORD` (`.env.example`), `FERIAS_ALERTAS_TELEGRAM_TOKEN` (`config/ferias.php:465`),
  `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` (`.env.example`, si no están vacías), cuenta de servicio de Firebase
  (`FIREBASE_SA_FILE`/`FIREBASE_SA_HOST_PATH`, `docker-compose.prod.yml:243`).
- Un cambio **solo de secretos** no recrea los contenedores (memoria `ferias-secretos-no-recrean-contenedores`): el
  runbook recrea a mano. La base no admite contraseña doble (MariaDB no tiene `RETAIN CURRENT PASSWORD`): entre el
  `ALTER USER` y la recreación de `app`/`worker` hay una ventana de caída de minutos.

**Ronda 3: más búsquedas.**
- `grep -rnE "Crypt::|encryptString|decryptString|->encrypt\(|'encrypted|AsEncrypted" vendor/muni-graneros --include=*.php --exclude-dir=tests`
  (corrido por el arquitecto): solo `laravel-muni-shared/src/Privacidad/CifradoCast.php:86` (cubierto por
  `columnas()`) y `src/Casts/EncryptedSeguro.php:48,63` (ningún modelo de ferias lo usa; el test de deriva de la
  Tarea 2 lo vigila). Nada en Graph, SSO ni notificaciones.
- `config/session.php:51` `'encrypt' => env('SESSION_ENCRYPT', false)`: si en producción fuera `true`, los payloads de
  sesión están cifrados con APP_KEY; da igual, la Tarea 3 borra las sesiones.
- Rutas firmadas: una sola, `app/Filament/Pages/Exportaciones.php:343` (`temporarySignedRoute('exportes.descargar')`),
  servida bajo `routes/web.php:97` con `['auth', 'mfa', 'sin-cache', 'signed:relative']`. Con la clave vieja se puede
  forjar la firma, pero la descarga sigue exigiendo sesión con MFA (y la página comprueba dueño y permiso,
  `Exportaciones.php:330-340`). Aun así, la clave vieja se quita apenas termina el recifrado (R8).

**QR del voucher (Tarea 4).**
- `app/Ferias/Fiscalizacion/CodigoDeVerificacion.php:51-56`: el constructor junta `[$clave, $claveAnterior]` en
  `$this->claves`; `:180-194` `firmaValida()` acepta cualquiera; `:197-203` `firmar()` usa `$this->claves[0]`.
- `app/Providers/AppServiceProvider.php:141-145`: `bind` (no singleton) con `ferias.verificacion.clave` y
  `clave_anterior` (`config/ferias.php:453-454`).
- Pero se inyecta por constructor en `app/Ferias/Fiscalizacion/Fiscalizador.php:48` y
  `app/Http/Controllers/Ferias/PanelVentaController.php:43`; con Octane el controlador puede vivir entre peticiones
  (`tests/Feature/Ferias/FiscalizacionApiTest.php:425-426` lo dice: «el controlador (y su firmador) se arma una vez por
  aplicación»). Por eso la fecha **se evalúa en cada `firmaValida()`**, no al construir.
- `tests/Feature/Ferias/FiscalizacionApiTest.php:432-436` («la clave anterior sigue validando los vouchers ya impresos»)
  configura solo `clave_anterior`: con la regla nueva (sin fecha se rechaza) ese test cambia de contrato. Es la **única**
  edición autorizada de un test existente (ver Tarea 4).
- `tests/Unit/Ferias/CodigoDeVerificacionTest.php:33-37` construye la clase con 3 argumentos y la anterior: el cuarto
  argumento nuevo es opcional y, si es `null`, la clase se comporta como hoy; la regla «sin fecha se rechaza» la aplica
  el proveedor. Ese test no cambia.

## Entorno de pruebas

Los tests de las Tareas 2 y 3 usan `RefreshDatabase`. `phpunit.xml:28` solo fija `DB_DATABASE`, así que sin más cae a
SQLite, y la migración `database/migrations/2026_08_18_120000_create_personas_table.php:83` usa `REGEXP_REPLACE` en una
columna generada: SQLite no sirve. Se usa la receta ya probada del slug `tests-l13`:

- **Hecho (7-dic, ronda 4):** el arquitecto copió
  `/home/cesar/ai-worktrees/ferias-api-graneros-laravel/.superpowers/minimax/tests-l13/pest-con-db.sh` a
  `.superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh`, con `tests-l13` → `rotar-h1` (etiqueta y registro) y
  `ferias-l13-` → `ferias-h1-` (contenedores), y le agregó un modo `--solo-levantar` (deja `ferias-h1-db` y
  `ferias-h1-redis` arriba y sale 0 sin correr Pest; lo usa la Tarea 5). `bash -n` limpio; no se ejecutó. Corre Pest con PHP 8.5 contra una MariaDB 11 y un
  Redis desechables, por variables de entorno, sin crear `.env`.
- Todos los comandos de verificación usan ese script por `~/bin/carga-segura`.

## Docker permitido

Solo a través de `bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh` (y su `--limpiar` y
`--solo-levantar`), que crea y borra **únicamente** `ferias-h1-db` y `ferias-h1-redis` con la etiqueta
`rotar-h1.dueno=pest-con-db`, y de `bash .superpowers/minimax/rotar-credenciales-h1/ensayo-reversa-age.sh` (Tarea 5),
que hace `docker exec` **solo** sobre `ferias-h1-db` (directo y a través de `restaurar-graneros.sh --contenedor
ferias-h1-db`). Ningún otro
comando `docker`; nunca tocar `ferias-api-graneros-app-*` ni contenedores ajenos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Command**, el que ya trae Artisan: el recifrado y el cierre de sesiones
  son operaciones encapsuladas, repetibles, con simulación por defecto y `--ejecutar`, que el runbook invoca paso a
  paso; es exactamente la forma de `privacidad:cifrar-texto-libre`. El recorrido por lotes es el **Iterator** de
  `chunkById`. No se agrega Strategy para «tipos de columna»: hay dos formatos (columna de texto cifrado y
  `failed_jobs.payload`) y un `if` es más claro que una jerarquía. Ningún otro patrón aporta.

## Tarea 1: el respaldo de spatie no incluye secretos del árbol

Archivos que se tocan: `config/backup.php` (solo el arreglo `exclude`, `:38-42`),
`tests/Feature/RespaldoSinSecretosTest.php` (nuevo). Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Feature/RespaldoSinSecretosTest.php`:

```php
<?php

declare(strict_types=1);

use Spatie\Backup\Tasks\Backup\FileSelection;

/**
 * El zip de spatie nunca lleva secretos del árbol (incidente H-1).
 *
 * `include` es base_path() y, en el contenedor, /app/.env y /app/.env.host
 * tienen TODOS los secretos. Se evalúa config/backup.php sobre un árbol falso
 * con los mismos nombres y se mira qué archivos elegiría spatie de verdad.
 */
function respaldoSinSecretosArbol(): string
{
    $raiz = sys_get_temp_dir().'/respaldo-sin-secretos-'.bin2hex(random_bytes(4));

    foreach ([
        '.env',
        '.env.host',
        '.env.backup',
        '.env.production',
        '.env.demo',
        'auth.json',
        'firebase-sa.json',
        // Secretos anidados (profundidad 1 a 3 de directorios): spatie recorre todo base_path().
        'deploy/.env.production',
        'config/sub/.env.local',
        'docker/demo/firebase-adminsdk.json',
        'deploy/a/b/.env.backup',
        'deploy/a/b/firebase-sa.json',
        'storage/oauth-private.key',
        'storage/oauth-public.key',
        'storage/app/private/'.config('backup.backup.name').'/2026-12-06-01-30-00.zip',
        'storage/app/private/evidencia/solicitud.pdf',
        'storage/logs/laravel.log',
        'bootstrap/cache/config.php',
        'bootstrap/cache/routes-v7.php',
        'app/Modelo.php',
        'config/app.php',
    ] as $relativo) {
        @mkdir(dirname("$raiz/$relativo"), 0777, true);
        file_put_contents("$raiz/$relativo", 'x');
    }

    return (string) realpath($raiz);
}

/** @return list<string> rutas relativas que entrarían al zip */
function respaldoSinSecretosSeleccion(string $raiz): array
{
    $archivoDeConfig = config_path('backup.php');
    $original = app()->basePath();
    app()->setBasePath($raiz);

    try {
        $config = require $archivoDeConfig;
    } finally {
        app()->setBasePath($original);
    }

    $origen = $config['backup']['source']['files'];
    $seleccion = FileSelection::create($origen['include'])
        ->excludeFilesFrom($origen['exclude'])
        ->shouldFollowLinks(false);

    $relativos = [];
    foreach ($seleccion->selectedFiles() as $ruta) {
        if (is_file($ruta)) {
            $relativos[] = substr((string) $ruta, strlen($raiz) + 1);
        }
    }
    sort($relativos);

    return $relativos;
}

it('el respaldo de archivos no lleva .env, credenciales, claves, respaldos ni logs', function () {
    $raiz = respaldoSinSecretosArbol();

    try {
        // Los adjuntos privados (evidencia ARCOP, documentos) SÍ se respaldan:
        // solo se excluye la carpeta de los zips de spatie.
        expect(respaldoSinSecretosSeleccion($raiz))
            ->toBe(['app/Modelo.php', 'config/app.php', 'storage/app/private/evidencia/solicitud.pdf']);
    } finally {
        (new Symfony\Component\Process\Process(['rm', '-rf', $raiz]))->run();
    }
});

it('el respaldo programado y el del despliegue siguen siendo solo de la base', function () {
    expect((string) file_get_contents(base_path('routes/console.php')))
        ->toContain("Schedule::command('backup:run', ['--only-db'])");

    expect((string) file_get_contents(base_path('.github/workflows/desplegar.yml')))
        ->toContain('backup:run --only-db');
});
```

Límite declarado: `glob()` no tiene `**`, así que el patrón cubre la raíz y hasta tres niveles de directorios; un
secreto a más profundidad entraría al zip (hoy no hay ninguno: el único `*firebase*.json` versionado es
`docker/demo/firebase.json`, nivel 2, config del emulador sin credenciales, y `find` sobre el árbol no halla otro
`.env*`). El constructor no amplía el alcance: si lo ve necesario, lo reporta.

Si el primer test falla porque `storage_path()` no sigue a `setBasePath()` (por ejemplo, si `bootstrap/app.php` fija
`useStoragePath`), el constructor **se detiene y lo reporta**; no cambia el test.

Rojo:

```bash
bash $S/verificar.sh rotar-credenciales-h1 1 --rojo '~/bin/carga-segura rotar-h1-t1 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/RespaldoSinSecretosTest.php'
```

### Implementación exigida

En `config/backup.php`, el arreglo `exclude` queda así (se conservan las tres entradas existentes):

```php
                'exclude' => [
                    base_path('vendor'),
                    base_path('node_modules'),
                    storage_path('framework'),

                    /*
                     * Secretos (incidente H-1, 2026-12). En el contenedor,
                     * /app/.env y /app/.env.host llevan TODAS las credenciales.
                     * spatie expande estos patrones con glob() en cada
                     * backup:run; lo que no existe en ese momento se ignora.
                     * Tampoco van los zips ya generados (la base entera, con
                     * datos personales) ni los logs. Los demás adjuntos de
                     * storage/app/private sí se respaldan.
                     */
                    ...array_merge(...array_map(
                        // raíz y hasta 3 niveles de directorios: glob() no tiene «**».
                        static fn (string $nivel): array => [
                            base_path($nivel.'.env*'),
                            base_path($nivel.'auth.json'),
                            base_path($nivel.'*firebase*.json'),
                        ],
                        ['', '*/', '*/*/', '*/*/*/'],
                    )),
                    base_path('bootstrap/cache'),   // config.php = todos los secretos ya resueltos
                    storage_path('*.key'),
                    storage_path('app/private/'.env('APP_NAME', 'laravel-backup')),
                    storage_path('logs'),
                ],
```

Verde:

```bash
bash $S/verificar.sh rotar-credenciales-h1 1 '~/bin/carga-segura rotar-h1-t1 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/RespaldoSinSecretosTest.php tests/Feature/RespaldoCifradoObligatorioTest.php'
```

Commit: `git -c core.fsmonitor=false commit --only -- config/backup.php tests/Feature/RespaldoSinSecretosTest.php`,
mensaje exacto: `security(respaldo): el respaldo de spatie deja fuera .env, credenciales, claves y zips previos (incidente H-1)`.

## Tarea 2: comando `seguridad:recifrar` para rotar APP_KEY sin dejar nada ilegible

Archivos que se tocan: `app/Console/Commands/RecifrarConClaveNueva.php` (nuevo),
`tests/Feature/RecifrarConClaveNuevaTest.php` (nuevo), `.env.example` (solo agregar `APP_PREVIOUS_KEYS` justo debajo de
`APP_KEY=`, `:3`). Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Feature/RecifrarConClaveNuevaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Console\Commands\RecifrarConClaveNueva;
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Muni\Shared\Privacidad\CifradoCast;
use Muni\Shared\Privacidad\Modelos\Bloqueo;
use Muni\Shared\Privacidad\Modelos\Solicitud;

/**
 * Rotar APP_KEY sin dejar ilegible el expediente ARCOP (incidente H-1).
 *
 * Con la clave vieja en APP_PREVIOUS_KEYS todo se sigue leyendo; el comando
 * reescribe con la clave actual lo que solo abre una anterior, y al final la
 * clave vieja se puede quitar. Nunca muestra contenido: solo conteos.
 */
uses(RefreshDatabase::class);

function recifrarClave(): string
{
    return 'base64:'.base64_encode(random_bytes(32));
}

/** @param list<string> $anteriores */
function recifrarUsarClaves(string $actual, array $anteriores = []): void
{
    config(['app.key' => $actual, 'app.previous_keys' => $anteriores]);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
    Model::encryptUsing(null);
}

function recifrarBloqueo(?string $motivo, ?string $levantado = null, bool $cifrar = true): int
{
    return (int) DB::table('privacidad_bloqueos')->insertGetId([
        'sistema' => 'ferias',
        'motivo' => $cifrar && $motivo !== null ? CifradoCast::cifrar($motivo) : $motivo,
        'levantado_motivo' => $levantado === null ? null : CifradoCast::cifrar($levantado),
        'desde' => now(),
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

/** @param array<string, mixed> $verificacion */
function recifrarSolicitud(string $detalle, array $verificacion): int
{
    return (int) DB::table('privacidad_solicitudes')->insertGetId([
        'sistema' => 'ferias',
        'titular_type' => 'persona',
        'titular_id' => '1',
        'tipo' => 'acceso',
        'recibida_en' => now(),
        'vence_en' => now()->addDays(30),
        'detalle' => CifradoCast::cifrar($detalle),
        'verificacion_identidad' => CifradoCast::cifrar((string) json_encode($verificacion)),
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

function recifrarFallido(): int
{
    return (int) DB::table('failed_jobs')->insertGetId([
        'uuid' => (string) Str::uuid(),
        'connection' => 'redis',
        'queue' => 'default',
        'payload' => json_encode([
            'displayName' => 'App\\Jobs\\EnviarSms',
            'data' => ['commandName' => 'App\\Jobs\\EnviarSms', 'command' => Crypt::encrypt('O:8:"stdClass":0:{}')],
        ], JSON_UNESCAPED_UNICODE),
        'exception' => 'x',
        'failed_at' => now(),
    ]);
}

/** @return array{codigo: int, salida: string} */
function recifrarCorrer(array $opciones = []): array
{
    $codigo = Artisan::call('seguridad:recifrar', $opciones);

    return ['codigo' => $codigo, 'salida' => Artisan::output()];
}

it('con la clave nueva y la vieja en APP_PREVIOUS_KEYS, lo cifrado con la vieja se sigue leyendo', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    $bloqueo = recifrarBloqueo('motivo reservado A');
    $solicitud = recifrarSolicitud('detalle reservado B', ['metodo' => 'clave_unica']);

    $nueva = recifrarClave();
    recifrarUsarClaves($nueva, [$vieja]);

    expect(Bloqueo::query()->findOrFail($bloqueo)->motivo)->toBe('motivo reservado A')
        ->and(Solicitud::query()->findOrFail($solicitud)->detalle)->toBe('detalle reservado B')
        ->and(Solicitud::query()->findOrFail($solicitud)->verificacion_identidad)->toBe(['metodo' => 'clave_unica']);

    // Sin la vieja, el cast truena: por eso hace falta recifrar antes de quitarla.
    recifrarUsarClaves($nueva);
    expect(fn () => Bloqueo::query()->findOrFail($bloqueo)->motivo)->toThrow(DecryptException::class);
});

it('el recifrado deja todo legible solo con la clave nueva, y la vieja ya no lo abre', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    $bloqueo = recifrarBloqueo('motivo reservado A', 'levantado reservado C');
    $solicitud = recifrarSolicitud('detalle reservado B', ['metodo' => 'clave_unica']);
    $enClaro = recifrarBloqueo('texto plano heredado', null, cifrar: false);
    $fallido = recifrarFallido();

    $nueva = recifrarClave();
    recifrarUsarClaves($nueva, [$vieja]);
    $r = recifrarCorrer(['--ejecutar' => true]);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('Recifrados: 5.')
        ->and($r['salida'])->not->toContain('reservado');

    recifrarUsarClaves($nueva);
    expect(Bloqueo::query()->findOrFail($bloqueo)->motivo)->toBe('motivo reservado A')
        ->and(Bloqueo::query()->findOrFail($bloqueo)->levantado_motivo)->toBe('levantado reservado C')
        ->and(Solicitud::query()->findOrFail($solicitud)->detalle)->toBe('detalle reservado B')
        ->and(Solicitud::query()->findOrFail($solicitud)->verificacion_identidad)->toBe(['metodo' => 'clave_unica'])
        ->and(DB::table('privacidad_bloqueos')->where('id', $enClaro)->value('motivo'))->toBe('texto plano heredado');

    $comando = json_decode((string) DB::table('failed_jobs')->where('id', $fallido)->value('payload'), true)['data']['command'];
    expect(Crypt::decrypt($comando))->toBe('O:8:"stdClass":0:{}');

    $r = recifrarCorrer(['--comprobar' => true]);
    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('Todo legible con la APP_KEY actual.');

    recifrarUsarClaves($vieja);
    expect(fn () => Bloqueo::query()->findOrFail($bloqueo)->motivo)->toThrow(DecryptException::class);
});

it('es idempotente: la segunda corrida no reescribe nada', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    $bloqueo = recifrarBloqueo('motivo reservado A');
    recifrarUsarClaves(recifrarClave(), [$vieja]);

    recifrarCorrer(['--ejecutar' => true]);
    $crudo = DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo');
    $r = recifrarCorrer(['--ejecutar' => true]);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('Recifrados: 0.')
        ->and(DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo'))->toBe($crudo);
});

it('sin --ejecutar es una simulación: cuenta y no escribe', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    $bloqueo = recifrarBloqueo('motivo reservado A');
    $crudo = DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo');
    recifrarUsarClaves(recifrarClave(), [$vieja]);

    $r = recifrarCorrer();

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('Modo simulación')
        ->and($r['salida'])->toContain('privacidad_bloqueos.motivo: 0 con la clave actual, 1 con una clave anterior, 0 ilegibles')
        ->and($r['salida'])->toContain('Simulación: 1 valores por recifrar.')
        ->and(DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo'))->toBe($crudo);
});

it('un valor que ninguna clave abre: sale 1, lo cuenta sin mostrarlo y recifra el resto', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    $legible = recifrarBloqueo('motivo reservado A');

    $otra = new Encrypter(random_bytes(32), 'AES-256-CBC');
    $ajeno = (int) DB::table('privacidad_bloqueos')->insertGetId([
        'sistema' => 'ferias',
        'motivo' => $otra->encrypt('dato de otra clave', false),
        'desde' => now(),
        'created_at' => now(),
        'updated_at' => now(),
    ]);
    $crudoAjeno = DB::table('privacidad_bloqueos')->where('id', $ajeno)->value('motivo');

    $nueva = recifrarClave();
    recifrarUsarClaves($nueva, [$vieja]);
    $r = recifrarCorrer(['--ejecutar' => true]);

    expect($r['codigo'])->toBe(1)
        ->and($r['salida'])->toContain('privacidad_bloqueos.motivo: 0 con la clave actual, 1 con una clave anterior, 1 ilegibles')
        ->and($r['salida'])->not->toContain('dato de otra clave')
        ->and($r['salida'])->not->toContain('reservado')
        ->and(DB::table('privacidad_bloqueos')->where('id', $ajeno)->value('motivo'))->toBe($crudoAjeno);

    recifrarUsarClaves($nueva);
    expect(Bloqueo::query()->findOrFail($legible)->motivo)->toBe('motivo reservado A');
});

it('--comprobar sale 1 mientras algo dependa de una clave anterior, incluidos los trabajos fallidos', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    recifrarFallido();
    recifrarUsarClaves(recifrarClave(), [$vieja]);

    $r = recifrarCorrer(['--comprobar' => true]);

    expect($r['codigo'])->toBe(1)
        ->and($r['salida'])->toContain('failed_jobs.payload: 0 con la clave actual, 1 con una clave anterior, 0 ilegibles')
        ->and($r['salida'])->toContain('Quedan 1 valores que la APP_KEY actual no abre.');
});

it('no corre dos --ejecutar a la vez y, si hay otra corrida, no toca nada', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    $bloqueo = recifrarBloqueo('motivo reservado A');
    $crudo = DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo');
    recifrarUsarClaves(recifrarClave(), [$vieja]);

    $candado = Cache::lock(RecifrarConClaveNueva::CANDADO, 60);
    $candado->get();

    try {
        $r = recifrarCorrer(['--ejecutar' => true]);
        expect($r['codigo'])->toBe(1)
            ->and($r['salida'])->toContain('en curso')
            ->and(DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo'))->toBe($crudo);
    } finally {
        $candado->release();
    }
});

it('--ejecutar y --comprobar juntos se rechazan sin tocar nada', function () {
    $vieja = recifrarClave();
    recifrarUsarClaves($vieja);
    $bloqueo = recifrarBloqueo('motivo reservado A');
    $crudo = DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo');
    recifrarUsarClaves(recifrarClave(), [$vieja]);

    $r = recifrarCorrer(['--ejecutar' => true, '--comprobar' => true]);

    expect($r['codigo'])->toBe(1)
        ->and(DB::table('privacidad_bloqueos')->where('id', $bloqueo)->value('motivo'))->toBe($crudo);
});

it('toda columna cifrada de los modelos está cubierta por el recifrado', function () {
    $cubiertas = RecifrarConClaveNueva::columnas();

    expect($cubiertas)->toHaveKey('privacidad_solicitudes')
        ->and($cubiertas['privacidad_solicitudes'])->toBe(['detalle', 'fundamento_resolucion', 'verificacion_identidad'])
        ->and($cubiertas['privacidad_bloqueos'])->toBe(['motivo', 'levantado_motivo']);

    // Todo el código propio y todo el paquete compartido, a cualquier profundidad (no solo app/Models).
    $paquete = base_path('vendor/muni-graneros/laravel-muni-shared/src');
    $clases = [];
    foreach ([[app_path(), 'App\\'], [$paquete, 'Muni\\Shared\\']] as [$raiz, $espacio]) {
        $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS));
        foreach ($it as $archivo) {
            if ($archivo->getExtension() === 'php') {
                $relativo = substr($archivo->getPathname(), strlen($raiz) + 1, -4);
                $clases[] = $espacio.str_replace('/', '\\', $relativo);
            }
        }
    }

    foreach ($clases as $clase) {
        if (! class_exists($clase)) {
            continue;
        }
        $reflejo = new ReflectionClass($clase);
        if ($reflejo->isAbstract() || ! $reflejo->isSubclassOf(Model::class)) {
            continue;
        }
        /** @var Model $modelo */
        $modelo = new $clase;

        foreach ($modelo->getCasts() as $columna => $cast) {
            $cast = (string) $cast;
            $cifrada = str_starts_with($cast, 'encrypted')
                || str_contains($cast, 'EncryptedSeguro')
                || str_contains($cast, 'AsEncrypted')
                || str_starts_with($cast, CifradoCast::class);

            if ($cifrada) {
                // toContain() de Pest no admite mensaje (lo trataría como otra aguja).
                expect(in_array($columna, $cubiertas[$modelo->getTable()] ?? [], true))
                    ->toBeTrue("$clase::$columna va cifrada y seguridad:recifrar no la cubre");
            }
        }
    }
});

it('ningún otro código cifra con APP_KEY fuera de lo que el recifrado conoce', function () {
    // Cubre lo que el recorrido de casts no ve: Crypt::, Attribute con encrypt(), ShouldBeEncrypted no cuenta
    // (la cola va por failed_jobs), casts en clases que no son Model, helpers dinámicos.
    $paquete = base_path('vendor/muni-graneros/laravel-muni-shared/src/');
    $permitidos = [
        $paquete.'Privacidad/CifradoCast.php',
        $paquete.'Privacidad/Bloqueos.php',
        $paquete.'Privacidad/Modelos/Solicitud.php',
        $paquete.'Privacidad/Modelos/Bloqueo.php',
        $paquete.'Privacidad/Console/CifrarTextoLibreCommand.php',
        $paquete.'Casts/EncryptedSeguro.php',   // ningún modelo de ferias lo usa; la prueba de casts lo vigila
        app_path('Console/Commands/RecifrarConClaveNueva.php'),
    ];
    $patron = '/Crypt::|->(?:en|de)crypt(?:String)?\(|\b(?:en|de)crypt\(|AsEncrypted|[\'"]encrypted[:\'"]|EncryptedSeguro|CifradoCast|Encrypter/';

    $hallados = [];
    foreach ([app_path(), base_path('database'), base_path('routes'), base_path('config'), $paquete] as $raiz) {
        $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS));
        foreach ($it as $archivo) {
            if ($archivo->getExtension() === 'php' && ! in_array($archivo->getPathname(), $permitidos, true)
                && preg_match($patron, (string) file_get_contents($archivo->getPathname())) === 1) {
                $hallados[] = $archivo->getPathname();
            }
        }
    }

    expect($hallados)->toBe([], 'cifran con APP_KEY y seguridad:recifrar no los conoce: '.implode(', ', $hallados));
});

it('el .env de ejemplo trae APP_PREVIOUS_KEYS vacía y dice cómo se usa', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toMatch('/^APP_PREVIOUS_KEYS=$/m')
        ->and($ejemplo)->toContain('seguridad:recifrar');
});
```

Notas para el constructor:
- Si `failed_jobs` o `privacidad_bloqueos` exigen una columna NOT NULL que estas filas no traen, se detiene y lo
  reporta; no cambia el test.

Rojo:

```bash
bash $S/verificar.sh rotar-credenciales-h1 2 --rojo '~/bin/carga-segura rotar-h1-t2 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/RecifrarConClaveNuevaTest.php'
```

### Implementación exigida

1. `app/Console/Commands/RecifrarConClaveNueva.php` (`final class RecifrarConClaveNueva extends Command`), siguiendo
   la forma de `CifrarTextoLibreCommand` (ver Diagnóstico):
   - Firma: `seguridad:recifrar {--ejecutar : Reescribe con la APP_KEY actual lo que hoy solo abre una clave de APP_PREVIOUS_KEYS} {--comprobar : Solo cuenta; sale 1 si queda algo que la APP_KEY actual no abre}`.
     `--ejecutar` junto con `--comprobar`: error y `FAILURE`.
   - `public const CANDADO = 'seguridad:recifrar';` candado de una hora **solo** en `--ejecutar`, tomado como en el
     patrón (`$cache->store()->getStore()` instanceof `LockProvider`); si no se obtiene: `error('No se ejecutó: ya hay otra corrida de seguridad:recifrar --ejecutar en curso. Esperar a que termine y volver a correrlo.')` y `FAILURE`, sin leer ni escribir filas.
   - `private const MODELOS = [Solicitud::class, Bloqueo::class];` y
     `public static function columnas(): array` → `[tabla => CifradoCast::columnasCifradasDe(new $modelo)]`.
   - Dos encriptadores: `$todas = app('encrypter')` (actual + anteriores) y
     `$actual = new Encrypter($todas->getKey(), (string) config('app.cipher'))` (solo la actual).
   - Clasificación de un valor crudo que `CifradoCast::estaCifrado()` reconoce: `actual` si
     `$actual->decrypt($crudo, false)` no lanza; si no, `anterior` si `$todas->decrypt($crudo, false)` no lanza; si no,
     `ilegible`. Nulos y texto plano no se cuentan ni se tocan (cifrarlos es de `privacidad:cifrar-texto-libre`).
   - Recifrar un `anterior`: `$actual->encrypt($todas->decrypt($crudo, false), false)` (mismo modo «sin serializar»
     que `CifradoCast` y que el payload ya serializado de la cola; así el byte a byte descifrado no cambia).
   - Tablas de `columnas()`: `DB::table($tabla)->select(['id', ...$columnas])->orderBy('id')->chunkById(500, …)`; por
     fila, un solo `UPDATE` con todas sus columnas `anterior`, condicionado a que cada una siga con el valor leído; si
     afecta 0 filas, cuenta como «saltado».
   - `failed_jobs` (si `Schema::hasTable('failed_jobs')`): `payload` es JSON; si `data.command` es string y
     `estaCifrado`, se clasifica igual; al recifrar se reemplaza `data.command` y se reescribe con
     `json_encode($payload, JSON_UNESCAPED_UNICODE)` (el mismo flag de `Queue::createPayload`), con `UPDATE`
     condicionado al `payload` leído. Se informa como `failed_jobs.payload`.
   - Salida (exacta, una línea por columna, en el orden de `columnas()` y luego `failed_jobs.payload`):
     `{tabla}.{columna}: {a} con la clave actual, {b} con una clave anterior, {c} ilegibles`. Nunca un valor, un id ni
     un fragmento de contenido.
   - Cierre y código de salida:
     - simulación (sin opciones): primero `warn('Modo simulación: no se modificará ninguna fila. Usar --ejecutar para recifrar.')`,
       al final `Simulación: {b} valores por recifrar.`; `FAILURE` si hay ilegibles, si no `SUCCESS`;
     - `--ejecutar`: `Recifrados: {n}. Saltados por cambio concurrente: {s}.`, donde `n` = número de **valores**
       (columna × fila) reescritos y `s` = número de valores de las filas cuyo `UPDATE` afectó 0 filas (no se cuentan
       filas); `FAILURE` si hay ilegibles o saltados;
     - `--comprobar`: `Todo legible con la APP_KEY actual.` y `SUCCESS` si `b + c == 0` en todo; si no,
       `Quedan {b+c} valores que la APP_KEY actual no abre.` y `FAILURE`.
   - Docblock en español que explique: por qué existe (H-1), que se corre con la clave vieja en `APP_PREVIOUS_KEYS`,
     que es idempotente, que no toca texto plano, que los trabajos pendientes en Redis no se recifran (se vacía la
     cola antes de quitar la clave vieja; ver runbook) y que las huellas HMAC con APP_KEY no son recuperables.
   - Lo registra el auto-descubrimiento de `app/Console/Commands`: no registrarlo a mano.

2. `.env.example`, inmediatamente después de la línea `APP_KEY=` (`:3`):

```
# Claves anteriores, separadas por coma. SOLO durante una rotación de APP_KEY:
# Laravel cifra con APP_KEY y, al descifrar, prueba también estas. Con la vieja
# aquí se corre «php artisan seguridad:recifrar --ejecutar» y, cuando
# «seguridad:recifrar --comprobar» sale 0, se vacía. Dejarla puesta mantiene
# válida una clave filtrada.
APP_PREVIOUS_KEYS=
```

Verde:

```bash
bash $S/verificar.sh rotar-credenciales-h1 2 '~/bin/carga-segura rotar-h1-t2 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/RecifrarConClaveNuevaTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/RespaldoCifradoObligatorioTest.php'
```

Commit: `git -c core.fsmonitor=false commit --only -- app/Console/Commands/RecifrarConClaveNueva.php tests/Feature/RecifrarConClaveNuevaTest.php .env.example`,
mensaje exacto: `security(cifrado): comando seguridad:recifrar para rotar APP_KEY sin dejar ilegible el expediente ARCOP (incidente H-1)`.

## Tarea 3: comando `seguridad:cerrar-sesiones` (los id de sesión se filtraron en el volcado)

Archivos que se tocan: `app/Console/Commands/CerrarTodasLasSesiones.php` (nuevo),
`tests/Feature/CerrarTodasLasSesionesTest.php` (nuevo). Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Feature/CerrarTodasLasSesionesTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;

/**
 * Cierra todas las sesiones del panel (incidente H-1).
 *
 * El volcado filtrado trae la tabla «sessions»: con APP_PREVIOUS_KEYS las
 * cookies viejas seguirían valiendo. Borra las sesiones, corta todas las
 * cuentas con sesiones_validas_desde (CerrarSesionesRevocadas) y olvida los
 * testigos de «recordarme». Solo conteos en la salida.
 */
uses(RefreshDatabase::class);

function cerrarSesionesPreparar(): User
{
    config(['session.driver' => 'database']); // phpunit.xml usa «array»
    $a = User::factory()->create(['remember_token' => 'testigo-a']);
    User::factory()->create(['remember_token' => null]);

    DB::table('sessions')->insert([
        ['id' => 'sesion-uno', 'user_id' => $a->id, 'ip_address' => null, 'user_agent' => null, 'payload' => 'x', 'last_activity' => time()],
        ['id' => 'sesion-dos', 'user_id' => null, 'ip_address' => null, 'user_agent' => null, 'payload' => 'x', 'last_activity' => time()],
    ]);

    return $a;
}

it('sin --ejecutar cuenta y no toca nada', function () {
    cerrarSesionesPreparar();

    $codigo = Artisan::call('seguridad:cerrar-sesiones');
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and($salida)->toContain('Modo simulación')
        ->and($salida)->toContain('2 sesiones')
        ->and($salida)->toContain('2 cuentas')
        ->and(DB::table('sessions')->count())->toBe(2)
        ->and(User::query()->whereNotNull('sesiones_validas_desde')->count())->toBe(0)
        ->and(DB::table('users')->whereNotNull('remember_token')->count())->toBe(1);
});

it('con --ejecutar borra las sesiones, corta todas las cuentas y olvida los testigos de recordarme', function () {
    Carbon::setTestNow('2026-12-06 12:00:00');
    $a = cerrarSesionesPreparar();

    $codigo = Artisan::call('seguridad:cerrar-sesiones', ['--ejecutar' => true]);
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and(DB::table('sessions')->count())->toBe(0)
        ->and(User::query()->whereNull('sesiones_validas_desde')->count())->toBe(0)
        ->and($a->fresh()?->sesiones_validas_desde?->toDateTimeString())->toBe('2026-12-06 12:00:00')
        ->and(DB::table('users')->whereNotNull('remember_token')->count())->toBe(0)
        ->and($salida)->toContain('2 sesiones')
        ->and($salida)->toContain('2 cuentas')
        ->and($salida)->not->toContain($a->email)
        ->and($salida)->not->toContain('sesion-uno');

    Carbon::setTestNow();
});

it('si el driver de sesión no es database lo avisa, y el corte por cuenta igual aplica', function () {
    $a = cerrarSesionesPreparar();
    config(['session.driver' => 'redis']);

    $codigo = Artisan::call('seguridad:cerrar-sesiones', ['--ejecutar' => true]);
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and($salida)->toContain('El driver de sesión es redis: la tabla sessions no es la fuente; el corte por sesiones_validas_desde sí aplica.')
        ->and($a->fresh()?->sesiones_validas_desde)->not->toBeNull();
});
```

Rojo:

```bash
bash $S/verificar.sh rotar-credenciales-h1 3 --rojo '~/bin/carga-segura rotar-h1-t3 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/CerrarTodasLasSesionesTest.php'
```

### Implementación exigida

`app/Console/Commands/CerrarTodasLasSesiones.php` (`final`), firma
`seguridad:cerrar-sesiones {--ejecutar : Borra todas las sesiones y corta todas las cuentas}`:
- Siempre, primero: `info('Driver de sesión: '.config('session.driver'))`; si no es `database`,
  `warn("El driver de sesión es {driver}: la tabla sessions no es la fuente; el corte por sesiones_validas_desde sí aplica.")`
  (con `{driver}` reemplazado). La tabla `sessions` se vacía igual si existe.
- Simulación: `warn('Modo simulación: …')` y `info("Se cerrarían {s} sesiones y se cortarían {u} cuentas.")`.
- `--ejecutar`, en una transacción: `DB::table('sessions')->delete()`; `users` → `sesiones_validas_desde = now()` y
  `remember_token = null` para todas las filas (query builder, sin eventos); `info("Cerradas {s} sesiones; cortadas {u} cuentas.")`.
- Docblock: por qué (H-1, `sessions` en el volcado), que todos los funcionarios del panel vuelven a ingresar, que los
  tokens Sanctum no se tocan (se guardan como SHA-256 y no sirven desde el volcado).
- Lo registra el auto-descubrimiento; sin registro manual.

Verde:

```bash
bash $S/verificar.sh rotar-credenciales-h1 3 '~/bin/carga-segura rotar-h1-t3 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/CerrarTodasLasSesionesTest.php'
```

Commit: `git -c core.fsmonitor=false commit --only -- app/Console/Commands/CerrarTodasLasSesiones.php tests/Feature/CerrarTodasLasSesionesTest.php`,
mensaje exacto: `security(sesiones): comando seguridad:cerrar-sesiones; los id de sesión del volcado filtrado dejan de servir (incidente H-1)`.

## Tarea 4: `FERIAS_QR_CLAVE_ANTERIOR` caduca sola en la fecha de `FERIAS_QR_CLAVE_ANTERIOR_HASTA`

Archivos que se tocan: `app/Ferias/Fiscalizacion/CodigoDeVerificacion.php`, `app/Providers/AppServiceProvider.php`
(solo el `bind` de `:141-145`), `config/ferias.php` (bloque `verificacion`), `.env.example` (junto a
`# FERIAS_QR_CLAVE_ANTERIOR=`), `tests/Feature/Ferias/ClaveAnteriorDelQrCaducaTest.php` (nuevo) y
`tests/Feature/Ferias/FiscalizacionApiTest.php` (solo la línea de `config([...])` del test «la clave anterior sigue
validando los vouchers ya impresos»). Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Feature/Ferias/ClaveAnteriorDelQrCaducaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Fiscalizacion\CodigoDeVerificacion;
use Carbon\CarbonImmutable;

/**
 * La clave anterior del QR caduca sola (incidente H-1).
 *
 * Al rotar FERIAS_QR_CLAVE, la vieja queda en FERIAS_QR_CLAVE_ANTERIOR para no
 * invalidar los vouchers ya impresos, pero como se filtró no puede quedar para
 * siempre: vale hasta el día de FERIAS_QR_CLAVE_ANTERIOR_HASTA inclusive, hora
 * de Chile, y desde las 00:00 del día siguiente se rechaza sin que nadie toque
 * nada. Sin fecha (o con una inválida) se rechaza. La fecha de estos tests es
 * solo un ejemplo: la real se pone al rotar.
 */
const QR_CADUCA_VIEJA = 'vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv';

const QR_CADUCA_NUEVA = 'qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq';

const QR_CADUCA_VENTA = 'bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb';

function qrCaducaConfigurar(?string $hasta): void
{
    config([
        'ferias.verificacion.clave' => QR_CADUCA_NUEVA,
        'ferias.verificacion.clave_anterior' => QR_CADUCA_VIEJA,
        'ferias.verificacion.clave_anterior_hasta' => $hasta,
    ]);
}

/** ¿El firmador del contenedor acepta un código firmado con $clave? */
function qrCaducaAcepta(CodigoDeVerificacion $firmador, string $clave): bool
{
    $token = (new CodigoDeVerificacion($clave, null, 'https://x'))->deVenta('fA', QR_CADUCA_VENTA);
    $leido = $firmador->leer($token);

    return $leido !== null && $firmador->firmaValida($leido, null);
}

function qrCaducaChile(string $instante): CarbonImmutable
{
    return CarbonImmutable::parse($instante, 'America/Santiago');
}

it('el último segundo del día de la fecha, la anterior todavía vale', function () {
    qrCaducaConfigurar('2027-03-15');
    $this->travelTo(qrCaducaChile('2027-03-15 23:59:59'));

    expect(qrCaducaAcepta(app(CodigoDeVerificacion::class), QR_CADUCA_VIEJA))->toBeTrue();
});

it('desde las 00:00 del día siguiente, hora de Chile, la anterior se rechaza y la vigente sigue', function () {
    qrCaducaConfigurar('2027-03-15');
    $this->travelTo(qrCaducaChile('2027-03-16 00:00:00'));
    $firmador = app(CodigoDeVerificacion::class);

    expect(qrCaducaAcepta($firmador, QR_CADUCA_VIEJA))->toBeFalse()
        ->and(qrCaducaAcepta($firmador, QR_CADUCA_NUEVA))->toBeTrue();
});

it('el mismo firmador, armado antes del borde, deja de aceptarla al cruzarlo (Octane)', function () {
    qrCaducaConfigurar('2027-03-15');
    $this->travelTo(qrCaducaChile('2027-03-15 23:59:59'));
    $firmador = app(CodigoDeVerificacion::class);
    expect(qrCaducaAcepta($firmador, QR_CADUCA_VIEJA))->toBeTrue();

    $this->travelTo(qrCaducaChile('2027-03-16 00:00:00'));

    expect(qrCaducaAcepta($firmador, QR_CADUCA_VIEJA))->toBeFalse();
});

it('el borde es la medianoche de Chile, no la de UTC', function () {
    qrCaducaConfigurar('2027-03-15');
    // 02:30 UTC del 16 = 23:30 del 15 en Chile (UTC-3 en marzo): todavía vale.
    $this->travelTo(CarbonImmutable::parse('2027-03-16 02:30:00', 'UTC'));

    expect(qrCaducaAcepta(app(CodigoDeVerificacion::class), QR_CADUCA_VIEJA))->toBeTrue();
});

it('sin fecha, o con una fecha inválida, la anterior se rechaza siempre', function (?string $hasta) {
    qrCaducaConfigurar($hasta);
    $this->travelTo(qrCaducaChile('2020-01-01 12:00:00'));
    $firmador = app(CodigoDeVerificacion::class);

    expect(qrCaducaAcepta($firmador, QR_CADUCA_VIEJA))->toBeFalse()
        ->and(qrCaducaAcepta($firmador, QR_CADUCA_NUEVA))->toBeTrue();
})->with([
    'sin fecha' => [null],
    'vacía' => [''],
    'formato chileno' => ['15-03-2027'],
    'día que no existe' => ['2027-02-30'],
    'con hora' => ['2027-03-15 23:59'],
]);

it('la fecha se lee de FERIAS_QR_CLAVE_ANTERIOR_HASTA y la plantilla la nombra', function () {
    expect((string) file_get_contents(config_path('ferias.php')))
        ->toContain("'clave_anterior_hasta' => env('FERIAS_QR_CLAVE_ANTERIOR_HASTA') ?: null");

    expect((string) file_get_contents(base_path('.env.example')))
        ->toMatch('/^# FERIAS_QR_CLAVE_ANTERIOR_HASTA=$/m');
});
```

Rojo:

```bash
bash $S/verificar.sh rotar-credenciales-h1 4 --rojo '~/bin/carga-segura rotar-h1-t4 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/Ferias/ClaveAnteriorDelQrCaducaTest.php'
```

### Implementación exigida

1. `CodigoDeVerificacion`:
   - Constructor con un cuarto parámetro opcional `?\DateTimeImmutable $anteriorValeHasta = null`: el **instante
     exclusivo** desde el que la anterior deja de valer. `null` = sin caducidad en la clase (así no cambia
     `tests/Unit/Ferias/CodigoDeVerificacionTest.php`); la regla «sin fecha se rechaza» la aplica el proveedor.
   - Guardar la vigente y la anterior por separado (cada una solo si tiene `LARGO_MINIMO_CLAVE`). `firmar()` sigue
     usando la primera clave disponible, igual que hoy.
   - `firmaValida()` arma la lista **en cada llamada**: la vigente y, solo si
     `$anteriorValeHasta === null || now()->lessThan($anteriorValeHasta)`, la anterior. `tieneClave()` no cambia.
   - `public static function anteriorValeHasta(mixed $hasta): ?CarbonImmutable`: si `$hasta` es string con
     `/^\d{4}-\d{2}-\d{2}$/` y `checkdate` lo acepta, devuelve
     `CarbonImmutable::createFromFormat('!Y-m-d', $hasta, 'America/Santiago')->addDay()` (00:00 del día siguiente,
     hora de Chile); si no, `null`. La zona va **explícita**, no la de `config('app.timezone')`.
   - Docblock: por qué (H-1), que la fecha es inclusiva y se pone al rotar, que se evalúa en cada verificación porque
     el firmador puede vivir entre peticiones con Octane.
2. `config/ferias.php`, bloque `verificacion`, después de `clave_anterior`:
   `'clave_anterior_hasta' => env('FERIAS_QR_CLAVE_ANTERIOR_HASTA') ?: null,` con un comentario de dos líneas
   (fecha `AAAA-MM-DD` inclusiva, hora de Chile; sin ella la anterior no vale).
3. `AppServiceProvider` `:141-145`: calcular `$hasta = CodigoDeVerificacion::anteriorValeHasta(config('ferias.verificacion.clave_anterior_hasta'))`;
   pasar la anterior **solo** si `$hasta !== null` (si no, `null`) y `$hasta` como cuarto argumento. Sigue siendo `bind`.
4. `.env.example`, justo debajo de `# FERIAS_QR_CLAVE_ANTERIOR=`:

```
# Fecha AAAA-MM-DD (inclusive, hora de Chile) hasta la que vale la clave anterior
# del QR. Se fija al rotar FERIAS_QR_CLAVE; sin ella la anterior se rechaza.
# FERIAS_QR_CLAVE_ANTERIOR_HASTA=
```

5. `tests/Feature/Ferias/FiscalizacionApiTest.php`, test «la clave anterior sigue validando los vouchers ya impresos»:
   cambiar **solo** su `config([...])` a
   `config(['ferias.verificacion.clave_anterior' => str_repeat('v', 40), 'ferias.verificacion.clave_anterior_hasta' => '2099-12-31']);`.
   Es un cambio de contrato pedido por César (sin fecha la anterior ya no vale), no una relajación: la aserción no se
   toca. Ninguna otra línea de ese archivo.

Verde:

```bash
bash $S/verificar.sh rotar-credenciales-h1 4 '~/bin/carga-segura rotar-h1-t4 -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/Ferias/ClaveAnteriorDelQrCaducaTest.php tests/Unit/Ferias/CodigoDeVerificacionTest.php tests/Feature/Ferias/FiscalizacionApiTest.php tests/Feature/Ferias/FiscalizacionSinCobroApiTest.php tests/Feature/Ferias/Panel/CodigoDeVerificacionApiTest.php tests/Feature/Ferias/VoucherConCodigoDeFiscalizacionTest.php tests/Feature/EnvExampleCompletoTest.php'
```

Commit: `git -c core.fsmonitor=false commit --only -- app/Ferias/Fiscalizacion/CodigoDeVerificacion.php app/Providers/AppServiceProvider.php config/ferias.php .env.example tests/Feature/Ferias/ClaveAnteriorDelQrCaducaTest.php tests/Feature/Ferias/FiscalizacionApiTest.php`,
mensaje exacto: `security(qr): la clave anterior del QR caduca sola en FERIAS_QR_CLAVE_ANTERIOR_HASTA (incidente H-1)`.

## Tarea 5: ensayo en seco de la reversa de datos con age (volcado de prueba, identidad de prueba)

Por qué (auditoría MiniMax 7-dic, objeción 1): la salida de datos de esta rotación es el `.sql.gz.age` de
`respaldo-graneros.sh --solo app-ferias` (`~/Dev/reports/muni/rotacion-ferias-20261206/01-respaldo.sh:422-427`), y
`01-respaldo.sh:398-411` solo lo verifica **sin descifrar** (cabecera, estrofa X25519, MAC, tamaño). Nada prueba que la
herramienta real de reversa, `plataforma-graneros/deploy/respaldos/restaurar-graneros.sh` (descifra en `:141-143` con
`age -d -i "$CLAVE"` antes de tocar nada, verifica la marca de cierre en `:144-146` y carga en `:231-232`), restaure un volcado con la forma
del de ferias. Esta tarea lo prueba en seco: volcado **ficticio** (sin datos reales), identidad generada con
`age-keygen` dentro del ensayo, base desechable `ferias-h1-db`. La clave real de César
(`~/.config/age/respaldos-graneros.key`) no se usa ni se lee.

Archivos que se tocan: `.superpowers/minimax/rotar-credenciales-h1/ensayo-reversa-age.sh` (nuevo; **no versionado**,
vive junto a `pest-con-db.sh`). Nada del repo; `restaurar-graneros.sh` se ejecuta, no se edita. Sin commit (el
directorio del slug no se versiona): la evidencia es `verificacion.txt`.

### Test de aceptación (escribirlo tal cual)

`.superpowers/minimax/rotar-credenciales-h1/ensayo-reversa-age.sh`:

```bash
#!/usr/bin/env bash
# ensayo-reversa-age.sh — prueba en seco de la reversa de datos (incidente H-1). SIN datos reales.
# Ciclo: identidades age de prueba (age-keygen) → base ficticia «ensayo_reversa» en ferias-h1-db →
# mariadb-dump | gzip | age -r <pública de prueba> → age -d con la identidad de prueba → DROP de la base →
# restaurar-graneros.sh --clave <identidad de prueba> → vuelven las filas centinela.
# Control negativo: con OTRA identidad de prueba, age -d falla, restaurar-graneros.sh sale ≠ 0 por «no descifra»
# y la base no se toca. Nunca usa la clave real ni lee .env. Sale 0 solo si no hubo ninguna FALLA.
# ENSAYO_MUTAR=identidad-equivocada: SOLO para el rojo; la restauración del caso positivo usa la identidad que no
# corresponde, y el ensayo tiene que salir 1.
set -uo pipefail
AQUI="$(cd "$(dirname "$0")" && pwd)"
RESTAURAR="${RESTAURAR:-/home/cesar/Dev/muni/plataforma-graneros/deploy/respaldos/restaurar-graneros.sh}"
CONT=ferias-h1-db
fallos=0
ok()    { echo "  ok    $1"; }
falla() { echo "  FALLA $1"; fallos=$((fallos + 1)); }
sql()   { docker exec -i "$CONT" sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" exec mariadb -uroot -N'; }

for h in age age-keygen gzip docker git; do command -v "$h" >/dev/null || { echo "falta $h" >&2; exit 2; }; done
[ -f "$RESTAURAR" ] || { echo "no está $RESTAURAR" >&2; exit 2; }
echo "restaurar-graneros.sh: $RESTAURAR @ $(git -C "$(dirname "$RESTAURAR")" rev-parse --short HEAD 2>/dev/null || echo '?')"
bash "$AQUI/pest-con-db.sh" --solo-levantar || { echo "no se pudo levantar $CONT" >&2; exit 2; }

TMP="$(mktemp -d "$AQUI/ensayo.XXXXXX")"; chmod 700 "$TMP"
trap 'printf "DROP DATABASE IF EXISTS ensayo_reversa;\n" | sql >/dev/null 2>&1; rm -rf "$TMP"' EXIT
age-keygen -o "$TMP/buena.key" 2>/dev/null
age-keygen -o "$TMP/otra.key" 2>/dev/null
PUB="$(age-keygen -y "$TMP/buena.key")"
CLAVE_RESTAURA="$TMP/buena.key"
[ "${ENSAYO_MUTAR:-}" = identidad-equivocada ] && CLAVE_RESTAURA="$TMP/otra.key"

restaurar() { # $1 = identidad
    mkdir -p "$TMP/home"
    RESPALDO_SIN_SUDO=1 RESPALDO_SSH="" RESPALDO_CONFIRMAR=no-preguntar HOME="$TMP/home" \
        bash "$RESTAURAR" app-ferias --archivo "$TMP/ensayo.sql.gz.age" --clave "$1" \
        --contenedor "$CONT" --motor mariadb --detener - >"$TMP/restaurar.log" 2>&1
}
contar() { printf '%s\n' "$1" | sql 2>/dev/null; }

echo "· 1. Volcado de prueba (datos ficticios con la forma de una columna ARCOP) cifrado a la pública de prueba"
sql <<'SQL'
DROP DATABASE IF EXISTS ensayo_reversa;
CREATE DATABASE ensayo_reversa;
CREATE TABLE ensayo_reversa.privacidad_solicitudes (id BIGINT UNSIGNED PRIMARY KEY, detalle LONGTEXT NOT NULL);
INSERT INTO ensayo_reversa.privacidad_solicitudes VALUES (1, 'CENTINELA-FICTICIO-1'), (2, 'CENTINELA-FICTICIO-2');
SQL
if docker exec "$CONT" sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" exec mariadb-dump -uroot --single-transaction --databases ensayo_reversa --add-drop-database' \
    | gzip -6 | age -r "$PUB" -o "$TMP/ensayo.sql.gz.age"; then
    ok "volcado cifrado sin pasar por disco en claro"
else
    falla "no se pudo volcar y cifrar el volcado de prueba"
fi
[ "$(head -c 21 "$TMP/ensayo.sql.gz.age" 2>/dev/null)" = "age-encryption.org/v1" ] \
    && ok "cabecera age-encryption.org/v1" || falla "el archivo no es un age"

echo "· 2. age -d con la identidad de prueba"
marca="$(age -d -i "$TMP/buena.key" "$TMP/ensayo.sql.gz.age" | gzip -dc | tail -c 300 | grep -cF -- '-- Dump completed on')"
[ "$marca" = 1 ] && ok "descifra, descomprime y trae la marca de cierre" || falla "age -d con la identidad de prueba no dio un volcado íntegro (marca: «${marca:-nada}»)"
if age -d -i "$TMP/otra.key" "$TMP/ensayo.sql.gz.age" >/dev/null 2>&1; then
    falla "age -d descifró con una identidad que no es la destinataria"
else
    ok "age -d con otra identidad falla"
fi

echo "· 3. Se borra la base y restaurar-graneros.sh la restaura"
printf 'DROP DATABASE ensayo_reversa;\n' | sql
if restaurar "$CLAVE_RESTAURA"; then
    ok "restaurar-graneros.sh sale 0 con la identidad de prueba"
else
    falla "restaurar-graneros.sh no restauró con la identidad de prueba: $(grep -m1 -F '❌' "$TMP/restaurar.log")"
fi
filas="$(contar "SELECT COUNT(*) FROM ensayo_reversa.privacidad_solicitudes WHERE detalle IN ('CENTINELA-FICTICIO-1', 'CENTINELA-FICTICIO-2');")"
[ "$filas" = 2 ] && ok "las 2 filas centinela volvieron" || falla "las filas centinela no volvieron (esperaba 2, obtuvo «${filas:-nada}»)"
previos="$(find "$TMP/home/respaldos-previos" -name 'app-ferias-antes-de-restaurar-*.sql.gz.age' 2>/dev/null | wc -l)"
[ "$previos" = 1 ] && ok "guardó el estado previo cifrado antes de pisar" || falla "no guardó el estado previo (obtuvo $previos)"

echo "· 4. Control negativo: si el descifrado falla, no se toca la base"
printf "UPDATE ensayo_reversa.privacidad_solicitudes SET detalle = 'CENTINELA-FICTICIO-TOCADO' WHERE id = 2;\n" | sql >/dev/null 2>&1
if restaurar "$TMP/otra.key"; then
    falla "restaurar-graneros.sh aceptó una identidad que no corresponde"
elif grep -qF 'no descifra' "$TMP/restaurar.log"; then
    ok "con otra identidad sale ≠ 0 por «no descifra»"
else
    falla "sale ≠ 0 pero no por el descifrado: $(grep -m1 -F '❌' "$TMP/restaurar.log")"
fi
tocado="$(contar "SELECT COUNT(*) FROM ensayo_reversa.privacidad_solicitudes WHERE detalle = 'CENTINELA-FICTICIO-TOCADO';")"
[ "$tocado" = 1 ] && ok "la base quedó como estaba" || falla "la base cambió tras un descifrado fallido (esperaba 1, obtuvo «${tocado:-nada}»)"

echo "fallos: $fallos"
[ "$fallos" -eq 0 ] || exit 1
echo "ENSAYO_REVERSA_OK"
```

Notas para el constructor (no cambian el script):
- El veredicto es el **código de salida** (0 sin FALLAs, 1 con alguna, 2 si falta una herramienta o no levanta la
  base). Los `grep` del script son de diagnóstico sobre un archivo o cuentan una marca que se compara con `1`; ninguno
  decide el verde por sí solo.
- `restaurar-graneros.sh` con `RESPALDO_SIN_SUDO=1` y `RESPALDO_SSH=""` corre `docker` en local
  (`lib-respaldo.sh:101-106`); `app-ferias` no está en el `islas.conf` del checkout local, por eso van `--contenedor`,
  `--motor` y `--detener -` explícitos (igual que su propio test, `deploy/respaldos/tests/integracion.sh:197-201`).
- Si sale 2, o si alguna FALLA no se explica por el rojo, **detenerse y reportar**: no editar `restaurar-graneros.sh`
  (otro repo) ni este script.

Rojo (la implementación existe: el rojo demuestra que el ensayo detecta un descifrado fallido). Esperado: código 1,
`fallos: 4`, con los pasos 1 y 2 en `ok` y exactamente estas FALLAs, todas consecuencia de que la restauración no
descifró: `FALLA restaurar-graneros.sh no restauró con la identidad de prueba: ❌ El respaldo no descifra o no
descomprime. No se toca la base.`, `FALLA las filas centinela no volvieron`, `FALLA no guardó el estado previo`
(el previo se toma después de descifrar) y `FALLA la base cambió tras un descifrado fallido` (la base quedó borrada por
el paso 3, así que el `UPDATE` del paso 4 no encuentra filas). Una FALLA en los pasos 1 o 2, otra cantidad, o un
código 2, es un rojo por la razón equivocada: detenerse.

```bash
bash $S/verificar.sh rotar-credenciales-h1 5 --rojo '~/bin/carga-segura rotar-h1-t5 -- env ENSAYO_MUTAR=identidad-equivocada bash .superpowers/minimax/rotar-credenciales-h1/ensayo-reversa-age.sh'
```

Verde (código 0 y `fallos: 0`):

```bash
bash $S/verificar.sh rotar-credenciales-h1 5 '~/bin/carga-segura rotar-h1-t5 -- bash .superpowers/minimax/rotar-credenciales-h1/ensayo-reversa-age.sh'
```

## Verificación final

```bash
bash $S/verificar.sh rotar-credenciales-h1 final '~/bin/carga-segura rotar-h1-final -- bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --colors=never tests/Feature/RespaldoSinSecretosTest.php tests/Feature/RecifrarConClaveNuevaTest.php tests/Feature/CerrarTodasLasSesionesTest.php tests/Feature/Ferias/ClaveAnteriorDelQrCaducaTest.php tests/Unit/Ferias/CodigoDeVerificacionTest.php tests/Feature/Ferias/FiscalizacionApiTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/RespaldoCifradoObligatorioTest.php tests/Feature/RespaldoVigiladoTest.php'
bash $S/verificar.sh rotar-credenciales-h1 final './vendor/bin/pint --test config/backup.php config/ferias.php app/Console/Commands/RecifrarConClaveNueva.php app/Console/Commands/CerrarTodasLasSesiones.php app/Ferias/Fiscalizacion/CodigoDeVerificacion.php app/Providers/AppServiceProvider.php tests/Feature/RespaldoSinSecretosTest.php tests/Feature/RecifrarConClaveNuevaTest.php tests/Feature/CerrarTodasLasSesionesTest.php tests/Feature/Ferias/ClaveAnteriorDelQrCaducaTest.php'
bash $S/verificar.sh rotar-credenciales-h1 final '~/bin/carga-segura rotar-h1-final -- bash .superpowers/minimax/rotar-credenciales-h1/ensayo-reversa-age.sh'
bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --limpiar
```

PHPStan nivel 8 y la suite completa corren en GitHub sobre el commit publicado (`ci-github.sh`), como en
`respaldo-cifrado-obligatorio`: en local no hay PHP 8.5 con las extensiones y `vendor/` es prestado.

## Runbook de despliegue

**Cuándo:** cuando César avise, después de las ferias; no esta noche. **Procedimiento operativo de BD, root y Redis:**
`~/Dev/reports/muni/rotacion-ferias-20261206/` (otro agente lo mantiene). Los pasos R5 de abajo son su resumen; si
difieren, manda esa carpeta, y lo que este plan agrega es lo que exige el código (R1-R3, R6-R9 y la fecha del QR).

**Lo ejecuta César o el arquitecto, nunca el constructor.** Ninguna línea imprime un secreto: los valores van de
`openssl` a `sops` por tubería, y del archivo cifrado a la base por tubería. De producción solo se miran conteos y
códigos HTTP. En el VPS todo corre como `app-ferias` (isla rootless): `ssh graneros 'sudo -iu app-ferias bash -s' <<'EOF' … EOF`.
Variables usadas abajo:

```bash
# Misma ruta que usa el workflow (desplegar.yml:242,246): la variable de repo RUTA_SECRETOS o, vacía, $HOME/secretos-graneros.
# Se averigua ANTES, desde la máquina de César:
#   GH_TOKEN="$(gh auth token --user muni-graneros)" gh variable get RUTA_SECRETOS -R muni-graneros/ferias-api-graneros
SEC="${RUTA_SECRETOS:-$HOME/secretos-graneros}"   # en la isla, como app-ferias, con RUTA_SECRETOS exportada si existe
F="$SEC/ferias/produccion.enc.env"
APP=ferias-api-graneros-app-frankenphp; WRK=ferias-api-graneros-app-worker; DB=ferias-api-graneros-app-mariadb
art() { docker exec -u www-data "$APP" php artisan "$@" --no-ansi; }
```

En la máquina de César (clon de `secretos-graneros` con su llave age), en una rama `security/rotar-h1-ferias`
(nunca en `main`; PR y merge según el `CLAUDE.md` de ese repo):

```bash
FL=ferias/produccion.enc.env
poner()  { jq -Rs . | sops set --value-stdin "$FL" "[\"$1\"]"; }                         # stdin → sops
copiar() { sops -d --extract "[\"$1\"]" "$FL" | tr -d '\n' | poner "$2"; }               # valor viejo → otra variable
hex()    { openssl rand -hex 32 | tr -d '\n' | poner "$1"; }
largos() { sops -d "$FL" | awk -F= -v v="$1" 'BEGIN{n=split(v,a," ");for(i=1;i<=n;i++)w[a[i]]=1} ($1 in w){print $1, length($0)-length($1)-1}'; }
```

Antes de usarlas, probar `poner` sobre una **copia** del archivo con una variable de prueba (`echo -n x | poner PRUEBA`
y `largos PRUEBA` → `PRUEBA 1`) y borrar la copia: confirma que `sops set` acepta el índice en formato dotenv.

**R0. Alcance del incidente (solo conteos).** En la isla. Los nombres de entrada de un zip se leen sin su clave, con
`ZipArchive` (la imagen trae la extensión zip; `unzip` no es seguro que exista). Primero los discos de respaldo
(`BACKUP_DISKS`, `config/backup.php:170`), luego, por cada disco, cuántos zips hay:

```bash
art tinker --execute='foreach ((array) config("backup.backup.destination.disks") as $d) { echo $d, " ", count(array_filter(Illuminate\Support\Facades\Storage::disk($d)->allFiles(), fn ($f) => str_ends_with($f, ".zip"))), PHP_EOL; }'
```

En el disco local (`storage/app/private/<APP_NAME>/`), cuántos zips traen una entrada `.env`, `.env.host` o `bootstrap/cache/config.php`:

```bash
docker exec "$APP" php -r 'foreach (glob("/app/storage/app/private/*/*.zip") as $f) { $z = new ZipArchive; if ($z->open($f) !== true) { echo "no-abre\n"; continue; } $n = 0; for ($i = 0; $i < $z->numFiles; $i++) { $n += preg_match("#(^|/)(\.env(\.host)?|bootstrap/cache/config\.php)$#", (string) $z->getNameIndex($i)); } echo $n > 0 ? "con-env\n" : "sin-env\n"; }' | sort | uniq -c
```

Si `BACKUP_DISKS` incluye un disco remoto, la misma revisión se hace ahí con la herramienta del proveedor (solo conteos).
Anotar en el informe. Si hay zips con `.env`, el H-1 queda confirmado (además de los datos personales del volcado:
«Tareas de César», Ley 21.719). La decisión sobre los zips viejos cubre **todos** los discos.

**R1. Clave de respaldo (precondición de `respaldo-cifrado-obligatorio-a` y `-b`).** En la máquina de César: `hex BACKUP_ARCHIVE_PASSWORD`;
`largos BACKUP_ARCHIVE_PASSWORD` → 64. PR en `secretos-graneros` y merge.

**R2. Despliegue del código** (`respaldo-cifrado-obligatorio-a`, `-b` y este plan, mismo PR a `develop` y luego `main` según
gitflow). El paso del workflow respalda desde la imagen nueva y aborta si el zip no sale AES-256. Después:
`curl -fsS -o /dev/null -w '%{http_code}\n' "$URL_SALUD"` → `200` (`URL_SALUD`: variable de repo, `gh variable list`).

**R3-bis. Prueba en seco de las dos reversas, ANTES de tocar nada (el mismo día de la ventana).** Si cualquiera no
sale como se espera, **se suspende la ventana**:
1. Datos, en el Xeon desde el worktree: `bash .superpowers/minimax/rotar-credenciales-h1/ensayo-reversa-age.sh` →
   código 0 y `fallos: 0` (Tarea 5: volcado ficticio, identidad de `age-keygen`, `restaurar-graneros.sh` real, control
   negativo con otra identidad). Luego `bash .superpowers/minimax/rotar-credenciales-h1/pest-con-db.sh --limpiar`.
2. Credenciales: `bash ~/Dev/reports/muni/rotacion-ferias-20261206/09-revertir.sh --seco` → «reversa probada en
   seco» (sops de prueba con valores falsos; no toca producción).
3. Respaldo age real: `bash ~/Dev/reports/muni/rotacion-ferias-20261206/01-respaldo.sh --real` → `RESPALDO_PREVIO=…`
   (anotar el nombre). Es la salida de datos de esta rotación; el zip de spatie de abajo es la segunda.
4. Que **ese** archivo abre con la clave de César, sin escribir nada en claro (en la máquina de César, que es la única
   con la privada; solo sale un número): `ssh graneros "sudo cat /srv/app-ferias/respaldos/<RESPALDO_PREVIO>" | age -d -i ~/.config/age/respaldos-graneros.key | gzip -dc | tail -c 300 | grep -cF -- '-- Dump completed on'`
   → `1`. `0` o un error de `age` = la ventana no se abre.

**R3. Respaldo cifrado previo, explícito.** En la isla: `art backup:run --only-db`; luego, sobre el zip más nuevo,
`docker exec "$APP" php -r '$z=new ZipArchive; $z->open($argv[1]); $n=0; for($i=0;$i<$z->numFiles;$i++){ $s=$z->statIndex($i); $n+=($s["encryption_method"]===ZipArchive::EM_AES_256); } echo $n,"/",$z->numFiles,"\n";' <ruta>`
→ `N/N` (todas las entradas AES-256). Copiar ese zip fuera del VPS (la vía habitual de respaldos) **antes** de seguir.
Línea base: `art seguridad:recifrar --comprobar` → código 0 (todo con la clave actual); **si no sale 0**, ya hay filas
cifradas con otra clave: DETENERSE y diagnosticar antes de rotar. Anotar en el informe
`art migrate:status | grep -c Ran` (se compara en el R9).

**R4a. Inventario real (solo nombres).** En la máquina de César: `sops -d "$FL" | cut -d= -f1 | grep -v '^#' | sort -u`.
Cada nombre se clasifica en una tabla del informe: «rotada en R4», «Tareas de César (proveedor)», «coordinada con otro
sistema» o «no sensible» con su razón (p. ej. `APP_URL`). Ningún nombre queda sin clasificar; si aparece una credencial
que este plan no nombra (Sentry, SSO, disco remoto…), se agrega a «Tareas de César» o al R4 antes de seguir.

**R4. Valores nuevos a sops** (máquina de César, misma rama o una nueva; un solo PR):

```bash
# Valores vigentes de BD, root, Redis y QR → <VAR>_ANTERIOR, leídos de PRODUCCIÓN (.env.host) y comparados por huella:
SOPS_FILE="$PWD/$FL" bash ~/Dev/reports/muni/rotacion-ferias-20261206/02-guardar-anteriores.sh --real
#   → 4× «_ANTERIOR guardada en sops … huella igual a producción» (o «ya guardada y coincide»). Si DETENERSE: no seguir.
copiar APP_KEY APP_PREVIOUS_KEYS                                   # la vieja pasa a «anterior» sin verse
{ printf 'base64:'; openssl rand -base64 32 | tr -d '\n'; } | poner APP_KEY
hex DB_PASSWORD; hex DB_ROOT_PASSWORD; hex REDIS_PASSWORD
# QR: la fecha la decide César en este momento (no antes) y se valida antes de rotar la clave. Sin fecha válida, el QR
# no se rota en esta ventana (FERIAS_QR_CLAVE_ANTERIOR = FERIAS_QR_CLAVE, así que nada se rompe).
HOY=$(TZ=America/Santiago date +%F)
if [[ "${FECHA_QR:-}" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]] && [ "$(date -d "$FECHA_QR" +%F 2>/dev/null)" = "$FECHA_QR" ] && [[ ! "$FECHA_QR" < "$HOY" ]]; then
  printf '%s' "$FECHA_QR" | poner FERIAS_QR_CLAVE_ANTERIOR_HASTA && hex FERIAS_QR_CLAVE
else
  echo "QR NO rotado: FECHA_QR vacía, inválida o anterior a $HOY (exportar FECHA_QR=AAAA-MM-DD con la fecha de César)"
fi
largos "APP_KEY APP_PREVIOUS_KEYS DB_PASSWORD DB_ROOT_PASSWORD REDIS_PASSWORD DB_PASSWORD_ANTERIOR DB_ROOT_PASSWORD_ANTERIOR REDIS_PASSWORD_ANTERIOR FERIAS_QR_CLAVE FERIAS_QR_CLAVE_ANTERIOR FERIAS_QR_CLAVE_ANTERIOR_HASTA"
sops -d --extract '["FERIAS_QR_CLAVE_ANTERIOR_HASTA"]' "$FL"; echo           # la fecha no es secreta: se mira tal cual
```

`FERIAS_QR_CLAVE_ANTERIOR_HASTA` (Tarea 4): último día, inclusive y hora de Chile, en que se aceptan los vouchers
firmados con la clave vieja; desde las 00:00 del día siguiente se rechazan solos. Sin esa variable, la anterior se
rechaza desde el primer arranque: por eso el bloque de arriba **no** rota el QR sin una fecha válida, real y no
pasada (`FECHA_QR`; ya no hay un `AAAA-MM-DD` literal que se pueda copiar sin cambiar). Esperado:
`FERIAS_QR_CLAVE_ANTERIOR_HASTA 10` y la fecha que dijo César.

Esperado: `APP_KEY 51`, `APP_PREVIOUS_KEYS 51`, los `hex` en 64, los tres `*_PASSWORD_ANTERIOR` en 64 (o el largo que
reporte 02 para producción). `git diff --stat` y PR; **no** mergear hasta tener la
ventana del R5 (el siguiente despliegue materializaría credenciales que la base todavía no tiene). `FERIAS_PASE_CLAVE`
y los tokens de la API de personas **no** van aquí: ver «Tareas de César».

**R5. Ventana (fuera de horario de inscripción).** Peor caso real del corte: hasta **16 minutos** de cola detenida (el
worker tiene `stop_grace_period: 960s`, `docker-compose.prod.yml:88`) más 1-2 minutos de API caída entre el `ALTER` y
el `up`. Para que ningún trabajo en curso abra conexiones con la contraseña ya cambiada, **primero se detiene el
worker** y se espera a que termine. Tras el merge del R4, en la isla:

```bash
C="docker compose --project-directory /srv/app-ferias/app --env-file /srv/app-ferias/app/.env.host -f /srv/app-ferias/app/docker-compose.yml -f /srv/app-ferias/app/docker-compose.prod.yml"
export APP_IMAGE="$(docker inspect -f '{{.Config.Image}}' "$APP")"
$C stop -t 960 worker                                                                 # esperar a que vuelva
git -C "$SEC" fetch --quiet origin && git -C "$SEC" reset --quiet --hard origin/HEAD
viejo() { sops -d --extract "[\"$1_ANTERIOR\"]" "$F"; }   # guardadas en el R4 por 02-guardar-anteriores.sh
for v in DB_PASSWORD DB_ROOT_PASSWORD REDIS_PASSWORD; do [ -n "$(viejo "$v")" ] && echo "$v: anterior presente" || echo "DETENERSE: falta ${v}_ANTERIOR"; done
nuevo() { sops -d --extract "[\"$1\"]" "$F"; }
U=$(docker exec "$DB" printenv MARIADB_USER)
[ "$(sops -d --extract '["DB_USERNAME"]' "$F")" = "$U" ] && echo "usuario coincide" || echo "DETENERSE: DB_USERNAME no coincide"
# Todos los hosts de cada cuenta (solo nombres de cuenta, sin datos). Esperado: «$U %» y «root %»/«root localhost».
HOSTS_APP=$(printf 'SELECT Host FROM mysql.user WHERE User = '\''%s'\'';\n' "$U" \
  | docker exec -i "$DB" sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" exec mariadb -uroot -N')
HOSTS_ROOT=$(printf 'SELECT Host FROM mysql.user WHERE User = '\''root'\'';\n' \
  | docker exec -i "$DB" sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" exec mariadb -uroot -N')
echo "app: $HOSTS_APP | root: $HOSTS_ROOT"
#   Si aparece un host no previsto (distinto de % para la app, o de % y localhost para root): DETENERSE.
# ¿root@localhost admite también unix_socket? (el hash pasa por la tubería, solo sale un número)
SOCK=$(printf 'SHOW CREATE USER `root`@`localhost`;\n' \
  | docker exec -i "$DB" sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" exec mariadb -uroot -N' | grep -c unix_socket)
echo "root@localhost con unix_socket: $SOCK"
# SQL con comillas simples (no depende de ANSI_QUOTES). En bash, '\'' cierra, pone ' y reabre.
# Un ALTER USER por cada host que devolvió la consulta (no solo «%»).
sql_usuario() {
  for h in $HOSTS_APP; do printf 'ALTER USER `%s`@`%s` IDENTIFIED BY '\''%s'\'';\n' "$U" "$h" "$1"; done
  printf 'FLUSH PRIVILEGES;\n'
}
sql_root() {
  for h in $HOSTS_ROOT; do
    if [ "$h" = localhost ] && [ "$SOCK" -gt 0 ]; then   # IDENTIFIED BY a secas quitaría unix_socket
      printf 'ALTER USER `root`@`localhost` IDENTIFIED VIA mysql_native_password USING PASSWORD('\''%s'\'') OR unix_socket;\n' "$1"
    else
      printf 'ALTER USER `root`@`%s` IDENTIFIED BY '\''%s'\'';\n' "$h" "$1"
    fi
  done
  printf 'FLUSH PRIVILEGES;\n'
}
# La contraseña de root va en la primera línea de stdin, nunca como argumento.
como_root() { { printf '%s\n' "$1"; cat; } | docker exec -i "$DB" sh -c 'IFS= read -r P; MYSQL_PWD="$P" exec mariadb -uroot -N'; }
prueba() { printf '%s\n' "$2" | docker exec -i "$DB" sh -c 'IFS= read -r P; MYSQL_PWD="$P" exec mariadb -u"$0" -N -e "SELECT 1"' "$1"; }

# Fase 1: usuario de la app (root sigue con la vieja).
sql_usuario "$(nuevo DB_PASSWORD)" | como_root "$(viejo DB_ROOT_PASSWORD)"
prueba "$U" "$(nuevo DB_PASSWORD)"                                                    # → 1
#   Si no da 1 → rollback de la fase 1 y DETENERSE:
#   sql_usuario "$(viejo DB_PASSWORD)" | como_root "$(viejo DB_ROOT_PASSWORD)"; prueba "$U" "$(viejo DB_PASSWORD)"

# Fase 2: root.
sql_root "$(nuevo DB_ROOT_PASSWORD)" | como_root "$(viejo DB_ROOT_PASSWORD)"
prueba root "$(nuevo DB_ROOT_PASSWORD)"                                               # → 1
#   Si no da 1 → rollback de la fase 2 y DETENERSE (root se autentica con la que realmente tenga):
#   sql_root "$(viejo DB_ROOT_PASSWORD)" | como_root "$(viejo DB_ROOT_PASSWORD)"     # si root sigue con la vieja
#   sql_root "$(viejo DB_ROOT_PASSWORD)" | como_root "$(nuevo DB_ROOT_PASSWORD)"     # si quedó a medias con la nueva
#   Si no entra con ninguna: no recrear «db»; entrar por unix_socket (si SOCK > 0) y fijarla desde sops.
"$SEC/bin/materializar.sh" ferias /srv/app-ferias/app
$C up -d --wait --force-recreate db redis app worker
docker inspect -f '{{.State.Health.Status}}' "$DB"                                     # → healthy
curl -fsS -o /dev/null -w '%{http_code}\n' "$URL_SALUD"                              # → 200
```

`printf` es un builtin y las contraseñas viajan por stdin (`read -r P`), no como argumento de un proceso: no aparecen
en `ps`. Los valores son hexadecimales, sin comillas que escapar. Ningún `ALTER` se autentica con el
`$MARIADB_ROOT_PASSWORD` del contenedor: la de root sale siempre de sops (vieja = `DB_ROOT_PASSWORD_ANTERIOR`, nueva =
`DB_ROOT_PASSWORD`, las dos en `origin/HEAD`), así el rollback funciona aunque root ya haya cambiado y no depende del
historial de git de `secretos-graneros`. Las
contraseñas de la isla de base y Redis cambian en el mismo `up` (Redis lee `REDISCLI_AUTH` solo al arrancar; recrear
`db` saca del `docker inspect` el `MARIADB_ROOT_PASSWORD` viejo). Si una `prueba` no da `1`, **no** recrear: aplicar el
rollback de esa fase (comentado en el bloque) y detenerse.

**R6. Cerrar sesiones (avisar antes a los funcionarios del panel).** Anotar el driver real:
`art tinker --execute='echo config("session.driver"), PHP_EOL;'`. Luego `art seguridad:cerrar-sesiones` (conteos) y
`art seguridad:cerrar-sesiones --ejecutar`.

**R7. Recifrado.** `art seguridad:recifrar` (simulación: anotar los conteos `con una clave anterior`), luego
`art seguridad:recifrar --ejecutar` → código 0, y `art seguridad:recifrar --comprobar` → código 0
(`Todo legible con la APP_KEY actual.`). Si `--ejecutar` sale 1 **solo** por saltados (`ilegibles` en 0 en todas las
líneas), repetirlo hasta `Saltados por cambio concurrente: 0.` y recién entonces `--comprobar`. Si `ilegibles` > 0:
detenerse; con el respaldo del R3 se diagnostica qué clave cifró esas filas (no se borran).

**R8. Vaciar la cola y quitar la clave vieja.** El worker corre `queue:work redis` sin `--queue`
(`docker/supervisord.conf:19`): atiende solo la cola `REDIS_QUEUE` (por defecto `default`, `config/queue.php:104`).
Medir las tres partes de esa cola y, por si en producción `QUEUE_CONNECTION=database` (el valor por defecto de
`config/queue.php:43`), la tabla `jobs`:

```bash
docker exec -u www-data "$WRK" php artisan tinker --execute='$q = Illuminate\Support\Facades\Queue::connection("redis"); $n = config("queue.connections.redis.queue"); echo "pendientes ", $q->pendingSize($n), " retrasados ", $q->delayedSize($n), " reservados ", $q->reservedSize($n), " jobs-tabla ", Illuminate\Support\Facades\Schema::hasTable("jobs") ? Illuminate\Support\Facades\DB::table("jobs")->count() : 0, PHP_EOL;'
```

Solo números. Se sigue cuando `pendientes`, `reservados` y `jobs-tabla` dan 0. **Retrasados**: `seguridad:recifrar`
no recifra la cola (ni Redis ni la tabla `jobs`). **Por defecto, (b): la clave vieja se quita ya** y esos trabajos
fallan al descifrar (quedan en `failed_jobs`, ilegibles; se reportan con `--comprobar` y se anotan en el informe).
Mientras la clave filtrada siga en `APP_PREVIOUS_KEYS` sirve para forjar la firma de la descarga de exportaciones
(que además exige sesión con MFA) y para descifrar cookies: (a) esperar a que venzan solo si César lo decide, con un
tope en **horas** escrito en el informe.

Justo antes de quitarla, y para no perder lo que cayó en `failed_jobs` desde el R7:
`art seguridad:recifrar --ejecutar` y `art seguridad:recifrar --comprobar`; seguir **solo** si este último sale 0.

Entonces, en la máquina de César: `echo -n '' | poner APP_PREVIOUS_KEYS` y `largos APP_PREVIOUS_KEYS` → `0`; PR y
merge. En la isla: `git -C "$SEC" fetch --quiet origin && git -C "$SEC" reset --quiet --hard origin/HEAD`,
`"$SEC/bin/materializar.sh" ferias /srv/app-ferias/app`, `$C up -d --wait --force-recreate app worker`.

**R9. Verificación final (sin listar datos).**
- `curl … "$URL_SALUD"` → `200`.
- `art seguridad:recifrar --comprobar` → código 0, ya **sin** `APP_PREVIOUS_KEYS`, y en **cada** línea
  `0 con una clave anterior, 0 ilegibles`: las **filas** de `columnas()` y `failed_jobs.payload` se abren solo con la
  clave nueva. No cubre la cola (Redis ni tabla `jobs`): repetir la medición del R8 y anotar `retrasados`, y anotar
  cuántas filas nuevas entraron a `failed_jobs` desde el R8 (son los retrasados que fallaron al descifrar, decisión (b)
  del R8). (No se compara con los conteos del R3/R7: producción sigue escribiendo entretanto.)
- 24 h después con todo en verde: vaciar en sops `DB_PASSWORD_ANTERIOR`, `DB_ROOT_PASSWORD_ANTERIOR` y
  `REDIS_PASSWORD_ANTERIOR` (materializar las copia a `.env`, donde no sirven). `FERIAS_QR_CLAVE_ANTERIOR` se queda
  hasta su fecha.
- `art migrate:status | grep -c Ran` igual al número anotado en el R3.
- `art backup:run --only-db` sale 0 y el chequeo AES del R3 da `N/N` sobre el zip nuevo.
- Correo y Telegram **no** se verifican aquí: este plan no los rota y no hay en el repo un comando de envío de prueba
  verificable (`ferias:vigilar` sale 0 siempre y solo envía si hay una señal, `app/Console/Commands/VigilarFerias.php:13-37`).
  Se verifican cuando César rote esas credenciales.
- QR: con `FERIAS_QR_CLAVE_ANTERIOR_HASTA` cargada, `art tinker --execute='echo config("ferias.verificacion.clave_anterior_hasta") === null ? "sin-fecha" : "con-fecha", PHP_EOL;'` → `con-fecha`.
- Informe en `~/Dev/reports/muni/ferias-api-graneros-rotar-credenciales-h1.md` con conteos, nunca valores.

## Tareas de César

Además de lo que agregue el inventario real del R4a (p. ej. el DSN de Sentry si existe). Credenciales que dependen de un proveedor externo (rotar en origen, luego `sops` con escritura oculta, luego R5 parcial
o despliegue + recreación de `app`/`worker`):

| Variable | Dónde se regenera | Nota |
|---|---|---|
| `MICROSOFT_GRAPH_CLIENT_SECRET` (+ `MICROSOFT_GRAPH_SECRET_VENCE`) | Entra ID, registro de la app de correo | crear el nuevo, cargarlo, recién después borrar el viejo |
| `MAIL_PASSWORD` | buzón Microsoft 365 | solo si `MAIL_MAILER` no es Graph |
| `FERIAS_ALERTAS_TELEGRAM_TOKEN` | BotFather (`/revoke`) | el chat de la municipalidad no cambia |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | consola del proveedor | solo si no están vacías |
| Archivo de `FIREBASE_SA_FILE` / `FIREBASE_SA_HOST_PATH` | Google Cloud IAM, cuenta de servicio del proyecto Firebase | vive fuera de `/app`; rotar si R0 o el historial muestran que estuvo dentro del árbol |

Internas que requieren coordinar con otro sistema (no van en el R4):
- `FERIAS_PASE_CLAVE` / `FERIAS_PASE_CLAVE_ANTERIOR`: la firma el sitio `web-graneros`. Orden: API con nueva + anterior,
  luego el sitio a la nueva, luego vaciar la anterior.
- `PERSONAS_API_TOKEN` / `SERVICIOS_API_TOKEN`: solo si `PERSONA_RESOLVER` no es `local` en producción; se rota en la
  API de personas a la vez.

Decisiones:
- Fecha de `FERIAS_QR_CLAVE_ANTERIOR_HASTA` (Tarea 4): hasta ese día inclusive, un QR falsificado con la clave
  filtrada se acepta; desde el día siguiente los vouchers impresos con la clave vieja dejan de validar. Se fija **al
  rotar**, como `FECHA_QR` del R4 (p. ej. el último día de la temporada en curso); sin fecha válida el R4 no rota el QR.
- Avisar que terminaron las ferias (abre la ventana) y correr el paso 4 del R3-bis con su clave privada.
- Historial de `secretos-graneros`: los valores viejos de BD, root y Redis quedan en commits anteriores (cifrados con
  sops/age). Al rotar dejan de servir, así que no se propone reescribir el historial; si César quiere borrarlos igual,
  es una decisión aparte.
- **Ley 21.719**: el volcado con datos personales (personas, RUT, inscripciones) estuvo en claro en el VPS desde el
  26-oct. Evaluar si es una brecha a registrar en el módulo de privacidad (`privacidad_brechas`) y notificar dentro del
  plazo.
- Hashes de contraseña del panel (en el volcado): decidir si se fuerza el cambio de contraseña.
- Los zips viejos (ya cifrados por el coordinador) siguen conteniendo los secretos anteriores y datos personales:
  decidir retención o borrado una vez verificado el respaldo del R3.

## Fuera de alcance

- Cifrar texto plano heredado (`privacidad:cifrar-texto-libre` ya existe); este plan solo cambia de clave lo cifrado.
- Recifrar trabajos de la cola (Redis o tabla `jobs`): se vacía antes de quitar la clave vieja; los retrasados, según la
  decisión del R8.
- Recalcular huellas HMAC con APP_KEY (registro de accesos, limitadores, MFA): no son reversibles; se acepta el corte.
- Rotar `COMPOSER_GH_TOKEN` (secreto de build de GitHub, nunca estuvo en el `.env`).
- Automatizar la recreación de contenedores por cambio solo de secretos (defecto conocido del workflow).
- Tocar `respaldo-cifrado-obligatorio-a`/`-b` (sus tareas, sus tests, su sección de `config/backup.php` y de `.env.example`).
- Push, PR, merge, `sops` y el runbook: el constructor no los ejecuta.

## Reglas para el constructor

- Docker solo como dice `## Docker permitido`. Sin red, sin ssh, sin `sops`. No leer `.env` ni ningún secreto (un hook lo bloquea; no rodearlo). Sin
  `composer install`; no tocar `vendor/`.
- Rutas absolutas o `--working-dir`; nunca `cd X &&`. Tests con `~/bin/carga-segura`.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, con el mensaje exacto de la tarea
  (Conventional Commits, `CLAUDE.md` §5), sin atribución a IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones de los tests de aceptación ni de los existentes; si un test parece
  equivocado, detenerse y reportarlo. Única excepción: la línea `config([...])` de `FiscalizacionApiTest.php` que
  autoriza la Tarea 4, punto 5.
- Si `pest-con-db.sh` no existe en el directorio del slug, detenerse: lo deja el arquitecto antes de sellar (ya está,
  7-dic).
- `./.env` del worktree no se crea, no se lee ni se toca: `pest-con-db.sh` y `ensayo-reversa-age.sh` trabajan solo con
  variables de entorno del proceso y la base desechable. La clave privada real de age no se usa en ninguna tarea.
- Tocar solo los archivos listados en cada tarea. No registrar los comandos a mano.

## Objeciones descartadas

De las 12 objeciones de `critica-plan.md` se aplicaron las 12. Solo se descarta **una afirmación** dentro de la 9: que
cambiar `root@localhost` pueda afectar a `healthcheck.sh` (`docker-compose.yml:111`). La imagen `mariadb:11` corre
`healthcheck.sh --connect` con su usuario `healthcheck` (archivo `.my-healthcheck.cnf` creado al iniciar), no con
`root`. Igual se agregó el chequeo `healthy` después del `up`, porque recrear `db` es lo que puede fallar. La parte de
`unix_socket` sí es válida y quedó en el R5.

Ronda 2: se aplicaron las 4 objeciones (`bootstrap/cache/config.php` en el respaldo, el test y el R0; R5 en dos fases
con root siempre desde sops, rollback explícito y comillas simples; unidad de los contadores; driver de sesión).
Ninguna se descarta.

Ronda 3 (con el alcance final: 4 tareas de código y el runbook completo, que vuelve a incluir BD, root y Redis): se
aplicaron las 10 objeciones. 1: `## Entorno de pruebas` y `## Docker permitido` con `pest-con-db.sh`. 2: el grep sobre
`vendor/muni-graneros`, `SESSION_ENCRYPT` y las rutas firmadas, en el Diagnóstico. 3: R8 quita la clave vieja ya por
defecto. 4: recifrado y `--comprobar` justo antes de quitarla. 5: un `ALTER` por cada host, con DETENERSE ante uno no
previsto. 6: `stop -t 960 worker` antes del `ALTER` y el peor caso en el aviso. 7: se saca `ferias:vigilar` del R9. 8:
conteo de `migrate:status` en el R3. 9: qué hacer si R3 o R7 no salen 0. 10: ruta de secretos desde `RUTA_SECRETOS`.
Ninguna se descarta. El calendario de la rotación queda fuera del plan: lo decide César.

## Respuesta a la auditoría MiniMax (ronda 4)

Fuente: `~/Dev/reports/auditoria-minimax-planes-muni-7dic.md`, sección 3. El encargo la llamó «ronda 6» por los otros
dos planes; este venía de la ronda 3, así que aquí es la 4. Cada objeción se contrastó con el código y el estado real
del 7-dic. Zona sensible sin cambios: la aprobación del revisor sigue provisional hasta `confirmar`.

1. **[FONDO] Sin reversa probada en seco — ACEPTADA.** Correcta: `01-respaldo.sh:398-411` verifica el `.age` sin
   descifrarlo y `09-revertir.sh --seco` solo prueba la reversa de credenciales; nada restauraba un volcado. Se agrega
   la **Tarea 5** (`ensayo-reversa-age.sh`: volcado ficticio, identidades de `age-keygen` generadas en el ensayo,
   `age -d`, `restaurar-graneros.sh` real contra `ferias-h1-db`, control negativo que exige salida ≠ 0 por «no
   descifra» y la base intacta; rojo por mutación de la identidad) y el **R3-bis** (ensayo + `09 --seco` + respaldo
   age real + comprobación con la clave de César sin escribir nada en claro) antes del R4. Se corrige además la
   premisa de la objeción: la salida de datos es el `.sql.gz.age` de `respaldo-graneros.sh`, no solo el zip de spatie.
2. **[FONDO] `*_ANTERIOR` de BD/Redis fuera de sops — ACEPTADA.** Correcta contra el plan (el R5 leía las viejas de
   `git show "$PREV:…"`). El procedimiento operativo ya tenía `02-guardar-anteriores.sh`, que las guarda desde
   producción con comparación de huellas; el R4 ahora lo corre, el `viejo()` del R5 lee `<VAR>_ANTERIOR` y no el
   historial, y el R9 las vacía a las 24 h en verde. Historial de `secretos-graneros`: no se reescribe (los valores
   quedan inválidos al rotar); queda anotado en «Tareas de César».
3. **[BLOQUEANTE] Precondición y `pest-con-db.sh` — ACEPTADA en parte.** `pest-con-db.sh` ya está en el slug (copiado
   de `tests-l13` con `ferias-h1-*` y `rotar-h1.dueno`, más `--solo-levantar`). La precondición del listener sigue sin
   cumplirse y **no** se puede destrabar desde este plan: `-a` está sellado (7-dic) pero sin construir; el listener no
   existe en ninguna rama, tampoco en `graneros/develop` (`323bcfc`). Queda escrito el orden: construir `-a` en esta
   rama → `PRECONDICION_OK` → sellar este. No es un merge: es la misma rama.
4. **[MEDIA] R9 «todo legible» sin la cola — ACEPTADA la primera mitad.** El R9 acota la afirmación a filas y
   `failed_jobs.payload`, vuelve a medir la cola y cuenta los `failed_jobs` nuevos. **Rechazada** la segunda mitad
   («que el R8 decida explícitamente qué hacer con los retrasados»): el R8 ya lo decide, (b) por defecto y (a) solo con
   tope en horas escrito por César.
5. **[MEDIA] Placeholder `AAAA-MM-DD` — ACEPTADA.** El R4 ya no lleva la fecha literal: exige `FECHA_QR`, valida
   formato, fecha real (`date -d`) y que no sea pasada (hora de Chile), y solo entonces escribe la fecha y rota
   `FERIAS_QR_CLAVE`; si no, el QR no se rota en esa ventana. La fecha la fija César recién al rotar.

No se tocó `./.env` de ferias ni ningún secreto. El ensayo de la Tarea 5 no se ejecutó al planificar (levanta
Docker): lo corre el constructor con la autorización de `## Docker permitido`.

## Respuesta a la crítica Copilot 2

Fuente: `critica-copilot2.md` (Copilot sobre `git archive HEAD` + `plan.md`). Zona sensible sin cambios: la
aprobación del revisor sigue provisional hasta `confirmar`. Restricciones intactas: depende de
`respaldo-cifrado-obligatorio-a` construido en esta rama, nada va a producción durante las ferias, no se toca el
`./.env` de ferias, las contraseñas anteriores salen de sops.

1. **[FONDO] «Los scripts centrales no existen en el slug» — RECHAZADA.** Falso positivo por el método: Copilot
   leyó `git archive HEAD` más `plan.md`, y el directorio del slug no se versiona (ver `## Reglas para el
   constructor`, regla de `pest-con-db.sh`). En el disco, `ls` del slug muestra `pest-con-db.sh` (4.9K, copiado el
   7-dic, `## Entorno de pruebas`). `ensayo-reversa-age.sh` no debe existir todavía: lo **crea** la Tarea 5
   (`plan.md`, «Archivos que se tocan: ... (nuevo; no versionado)»), y su rojo es justamente que falte. El plan ya
   manda detenerse si falta `pest-con-db.sh`. Sin cambios.
2. **[FONDO] T1 no cubre secretos fuera de la raíz — ACEPTADA.** Correcta: `config/backup.php:28-30` incluye todo
   `base_path()` y `exclude` (`:38-42`) solo traía patrones de raíz; `FileSelection.php:149-170` expande cada patrón con
   `glob()`, sin `**`, y `shouldExclude` (`:126-140`) compara por prefijo, así que `deploy/.env.production` o
   `docker/demo/firebase-adminsdk.json` entrarían al zip. Hay un precedente real: `docker/demo/firebase.json` está
   versionado a nivel 2. Cambios: el árbol falso de la Tarea 1 suma secretos anidados (niveles 1, 2 y 3) y el
   `exclude` repite `.env*`, `auth.json` y `*firebase*.json` en la raíz y en `*/`, `*/*/` y `*/*/*/`. El límite (más de
   tres niveles) queda escrito en el plan, porque `glob()` no admite recursión.
3. **[FONDO] La prueba de derivación de columnas cifradas es incompleta — ACEPTADA.** Correcta: recorría solo
   `app/Models/*` (dos niveles) y `Privacidad/Modelos/*` del paquete, y el diagnóstico lo declara por búsqueda
   manual. Cambios en la Tarea 2: el recorrido de casts ahora es recursivo sobre todo `app/` y todo
   `vendor/muni-graneros/laravel-muni-shared/src`, y un test nuevo («ningún otro código cifra con APP_KEY...») falla
   si cualquier archivo de `app/`, `database/`, `routes/`, `config/` o del paquete usa `Crypt::`, `encrypt(`,
   `decrypt(`, `AsEncrypted`, `'encrypted…'`, `EncryptedSeguro`, `CifradoCast` o `Encrypter` fuera de una lista
   cerrada (los seis archivos conocidos del paquete más el comando nuevo). Verificado hoy con `grep` sobre esas
   rutas: coincide exactamente con esa lista. Lo que el test no puede ver es cifrado hecho con otra librería; el plan no
   lo afirma.

PLAN_LISTO
