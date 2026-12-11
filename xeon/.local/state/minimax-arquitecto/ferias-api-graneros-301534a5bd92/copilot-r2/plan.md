# Plan: correcciones de copilot-review, ronda 2 (última permitida antes de escalar)

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Reglas: TDD (test rojo
primero), commit por tarea `git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push;
Pint/PHPStan limpios; `make test` y `PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats` verdes (ojo: con
`~/.local/bin` en el PATH, `bats` da falso verde). Verificación con
`2>&1 | tee -a .superpowers/minimax/copilot-r2/verificacion.txt`.

## Tarea 1 — Secreto de Firebase legible por la app en Docker rootless (BLOQUEANTE de producción)

En rootless, el archivo del host (0400, dueño app-ferias = root del contenedor) no lo puede leer `www-data`.
Solución: montar el secreto en una ruta solo para root (`/run/secrets/firebase-sa.json`) y que el **entrypoint**
(que arranca como root: verificar en `docker-entrypoint.sh`), antes de bajar privilegios, lo copie a
`/var/run/ferias/firebase-sa.json` con `install -m 0400 -o www-data -g www-data`, y que la app use esa ruta
(`FIREBASE_CREDENTIALS=/var/run/ferias/firebase-sa.json` en `docker-compose.prod.yml` para app y worker). Si el
montaje no existe, el entrypoint no falla (entornos sin Firebase). Quitar `mode: 0444` engañoso.
Test: `tests/bats/entrypoint-secreto.bats` que ejecute la función de copia del entrypoint (extraerla a
`docker/copiar-secreto-firebase.sh` llamado por el entrypoint) con rutas temporales y `install` real: copia con modo
0400 y el contenido intacto; sin origen, sale 0 sin crear nada; origen symlink → se niega.

## Tarea 2 — RUT con ceros a la izquierda

`Rut::normalizar`: quitar ceros iniciales del cuerpo antes de validar; cuerpo vacío → null. Agregar al test existente
`tests/Unit/Ferias/RutTest.php` un caso NUEVO (no modificar los existentes):
```php
it('ceros a la izquierda no generan otra clave', function () {
    expect(Rut::normalizar('01.234.567-4'))->toBe(Rut::normalizar('1.234.567-4'))
        ->and(Rut::normalizar('00.000.000-0'))->toBeNull();
});
```
(El DV de 1234567 es 4: comprobarlo con la propia función; si difiere, usar un RUT cuyo DV se calcule en el test.)

## Tarea 3 — Solo cuerpo JSON, nunca query

`InscripcionController`: leer datos de inscripción con `$peticion->json()->all()` y `rutId` con
`$peticion->json('rutId')`. Si la query trae cualquier parámetro distinto de `forzar`, responder 422
`{codigo:"validacion"}`. Test nuevo `tests/Feature/Ferias/SoloCuerpoJsonTest.php` (el constructor lo escribe):
datos válidos solo en la query → 422 y nada guardado; `rutId` solo en la query de notificar → 422; `?forzar=1` sigue
permitido.

## Tarea 4 — Aviso de asignación atómico

Nuevo método del contrato `RepositorioFerias::reservarNotificacion(string $feriaId, string $rutId): bool` que marca
`notificadoEn` **solo si no estaba** y devuelve false si otro ya lo marcó (en `FirestoreRest`: leer `updateTime` del
doc y hacer `commit` con `currentDocument.updateTime` como precondición; si falla la precondición, releer una vez y
decidir). El controlador reserva ANTES de encolar el correo; con `?forzar=1` no reserva. Si encolar falla, liberar
(`notificadoEn` a null) con el mismo mecanismo. `marcarNotificado` desaparece si queda sin uso. Fake en memoria
implementado igual. Test nuevo: dos llamadas seguidas con el fake → un solo `PuestoAsignado`; fake que simula que otro
ganó la reserva → 200 `{yaNotificado:true}` sin enviar. Test de integración en `FirestoreRestTest` (con emulador):
dos `reservarNotificacion` sobre el mismo doc → true y luego false.

## Tarea 5 — Token `dev` con una sola fuente de verdad

`AppCheckDeDesarrollo`: habilitar `dev` solo si `app()->environment('local')` **y** el mismo valor que usa
`FirestoreRest` para decidir el emulador (exponerlo en `config('ferias.emulador_host')`, leído de
`FIRESTORE_EMULATOR_HOST` en `config/ferias.php`) no es vacío. Ambos leen `config('ferias.emulador_host')`, nunca
`getenv` directo. Ajustar `AppCheckDevTest` y `AppCheckDevAceptaTest` para fijar `config()` en vez de `putenv`
(cambio permitido solo en eso) y agregar el caso de discrepancia: env con emulador pero `config` vacía → `dev` rechazado.

## Tarea 6 — Despliegue solo de archivos versionados

`desplegar-isla.sh`: rsync con `--files-from=<(git ls-files)` (más `--delete-missing-args` no; usar `--delete` sobre
la lista mediante `--files-from` + `--relative`), de modo que nunca viaje un archivo sin versionar; si hay archivos sin
versionar, solo avisar que NO se copian. Test bats nuevo: un archivo sin versionar `secreto.txt` en el repo temporal no
aparece en la lista que se le pasa al stub de rsync.

## Tarea 7 — Tests del correo de intento duplicado y del aprovisionamiento

- `tests/Feature/Ferias/IntentoDuplicadoCorreoTest.php`: renderiza `IntentoDuplicado`; contiene el nombre de la feria
  escapado (sin `href` de un nombre con Markdown), no contiene RUT, teléfono ni el correo del intento.
- `tests/bats/isla-ferias-api.bats`: flujo completo con stubs en PATH de `id` (devuelve 0), `useradd`, `getent`,
  `loginctl`, `sudo`, `systemctl`, `install`, `chown`, `openssl` (valores fijos), con `HOME_ISLA`/rutas apuntando a
  `$BATS_TEST_TMPDIR` (parametrizar en el script vía variables de entorno con defaults actuales: `HOME_ISLA`,
  `ENV_ATENCION`, `ETC_SUB` para /etc/subuid|subgid): primera corrida crea `.env` 600 con `APP_ENV=production`,
  copia las 5 `MICROSOFT_GRAPH_*` de un `.env` de atención falso sin imprimirlas (assert que la salida no contiene sus
  valores); segunda corrida no toca el `.env` (idempotencia); `--firebase-sa` instala 0400.

## Verificación
`make test`, bats con PATH limpio, PHPStan 0, `bash -n deploy/*.sh docker/*.sh`.

## Fuera de alcance
Cambios de negocio, otros repos, despliegue.

PLAN_LISTO
