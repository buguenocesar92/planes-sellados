# Plan: cerrar los dos rojos heredados del CI del PR #20 (hefesto-cotizador)

Repo: `hefesto-cotizador` (Hefesto, cuenta `buguenocesar92`). Worktree: `~/ai-worktrees/hefesto-cotizador-ci-salud-restos`,
rama `bugfix/claude-ci-salud-restos`, creada desde `bugfix/claude-ci-salud` (f40eb7d), que es la cabeza del PR #20.
Los commits de este plan se suben a la rama del PR #20 por avance rápido:
`git push origin HEAD:bugfix/claude-ci-salud` (nunca `--force`). Así `headRefOid` del PR #20 = `git rev-parse HEAD`.

## Diagnóstico

El PR #20 ya arregla la instalación del paquete privado, los pins y el audit. Quedan dos rojos que ya estaban en develop.

**(a) «Pint + Pest»: 3 fallos en `tests/Feature/MfaProtegeAccionesTest.php`** (run del PR #20, job 143264126514)
- `:186` «sin el segundo factor, una acción real del panel no llega a ejecutarse»: `Expected response status code
  [201, 301, 302, 303, 307, 308] but received 404` (false is true).
- `:198` «verificado el segundo factor, la acción real del panel sí pasa»: 404 en vez de 200.
- `:206` «la propia pantalla de verificación nunca queda bloqueada»: 404 en vez de 200.
- Causa: `composer.lock` trae `livewire/livewire` **v4.4.10** (entra con filament 5.12.2). Livewire 4.4.10 responde 404
  a una actualización cuyo `memo.route` no coincide con la ruta que resuelve `memo.path`. El helper
  `actualizacionLivewireDesde()` (`:119-151`) reetiqueta el snapshot tomado de `VerificarMfa`: cambia `memo.path`
  (`:138`) y `memo.method` (`:139`) y vuelve a firmar (`:140-141`), pero conserva el `memo.route` del componente de
  origen (`/verificar-mfa`). En `:128` ya resuelve la ruta (`getRoutes()->match(...)`) y descarta el resultado.
- Origen del arreglo: `calify-fit-api` commit `add9d5b` («test(mfa): fija memo.route en el snapshot reetiquetado para
  Livewire 4.4.10»). El archivo de cotizador es idéntico al de calify antes de ese commit (`diff` = solo esas 2 líneas):
  guardar el resultado del `match` en `$ruta` (`:128`) y añadir, tras `:139`,
  `$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];`.
- Es un arreglo del test (el helper simula mal la petición), no del middleware: el candado del segundo factor no cambia.

**(b) «Playwright E2E», paso «Migrar y poblar Base de Datos»** (job 143264126870; `.github/workflows/ci.yml:311-312`,
`php artisan migrate --force --seed`)
- Error: `Call to undefined method Database\Seeders\CotizadorEjemploSeeder::esEntornoDeDemostracion()` en
  `database/seeders/DatabaseSeeder.php:23`.
- Causa: el método nunca vivió en un trait del scaffold ni en `hefesto-laravel-shared`: es un estático propio de
  `CotizadorEjemploSeeder`. El commit `9461e06` («refactor: poner los nombres de PHP en inglés…», 17-nov) lo renombró a
  `isDemoEnvironment()` (`database/seeders/CotizadorEjemploSeeder.php:141`, usado en `:117`) y dejó la llamada vieja en
  `DatabaseSeeder.php:23`. `git log -S esEntornoDeDemostracion` lo confirma: solo `7c26bd3`, `9461e06` y los dos arreglos
  de abajo.
- Ningún test siembra con el `DatabaseSeeder` completo, por eso Pest no lo ve; solo lo ve el `--seed` de Playwright (y
  `docker-entrypoint.sh`, que corre `db:seed --force` en cada arranque: el contenedor tampoco arranca).
- El arreglo ya existe dos veces en ramas abiertas sin fusionar:
  - PR #8 (`feature/claude-ci-composer-token`), commit `e6c524a`: cambia la llamada y añade
    `tests/Feature/Cotizador/DatabaseSeederTest.php`.
  - PR #13 (`bugfix/seeder-metodo-renombrado`), commit `233fd4c`: el mismo cambio de una línea y
    `tests/Feature/DatabaseSeederCompletoTest.php` (corre `db:seed --force` real, idempotencia, y `production`/`staging`
    sin catálogo de ejemplo). Su CI nunca llegó a correr el test (falló antes, en la instalación del paquete privado).
- Se porta `233fd4c` (test más completo, mismo cambio de código). El cambio en `DatabaseSeeder.php` es idéntico al de
  `e6c524a`, así que fusionar después el PR #8 o el #13 no choca (mismo hunk; los tests son archivos distintos).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No.
Razón: son dos correcciones puntuales (fijar un campo del snapshot en un helper de test y renombrar una llamada a un
método que ya existe). No hay variación de comportamiento, jerarquía ni acoplamiento que un patrón resuelva; añadir uno
sería sobreingeniería.

## Tarea 1: el helper MFA fija `memo.route` (Livewire 4.4.10)

Archivo: `tests/Feature/MfaProtegeAccionesTest.php` (único).

Tests de aceptación: los tres tests EXISTENTES del archivo, sin tocar sus aserciones:
- «sin el segundo factor, una acción real del panel no llega a ejecutarse» → `assertRedirect(route('mfa.verify'))`.
- «verificado el segundo factor, la acción real del panel sí pasa» → `assertOk()`.
- «la propia pantalla de verificación nunca queda bloqueada» → `assertOk()`.

Rojo (ANTES de cualquier commit de este plan; el PR #20 ya está rojo en remoto con estos 3 fallos en f40eb7d):

    bash $S/verificar.sh ci-salud-restos 1 --rojo 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300'

Implementación mínima (calcada de calify `add9d5b`):
1. `:128`: `$ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));`
2. Tras `$snapshot['memo']['method'] = 'GET';` (`:139`):
   `$snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];`
3. Nada más: no cambiar aserciones, ni el middleware, ni otros archivos.

Local (lo único permitido en local):

    php -l tests/Feature/MfaProtegeAccionesTest.php && ~/.config/composer/vendor/bin/pint --test tests/Feature/MfaProtegeAccionesTest.php

Commit: `git commit --only -- tests/Feature/MfaProtegeAccionesTest.php` (mensaje en español con el porqué).

Verde: el MISMO comando final de la Tarea 2 (el PR #20 solo queda verde con las dos tareas). Se registra al final como
`1`, después de la Tarea 2:

    bash $S/verificar.sh ci-salud-restos 1 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'

## Tarea 2: `DatabaseSeeder` llama a `isDemoEnvironment()` y un test siembra con el seeder completo

Archivos: `tests/Feature/DatabaseSeederCompletoTest.php` (nuevo) y `database/seeders/DatabaseSeeder.php` (una línea).

Test de aceptación: `tests/Feature/DatabaseSeederCompletoTest.php` con el contenido EXACTO del commit `233fd4c`
(`git show 233fd4c:tests/Feature/DatabaseSeederCompletoTest.php > tests/Feature/DatabaseSeederCompletoTest.php`):
- «db:seed corre completo en testing y siembra el catálogo de ejemplo»: `artisan('db:seed', ['--force' => true])`
  exitoso, existe el rol `super_admin`, 10 `BomOffer` con `is_sample`, 1 `QuoteSetting`.
- «el DatabaseSeeder no lanza al sembrar dos veces seguidas»: 10 ofertas y 1 parámetro tras dos `seed()`.
- «fuera de local o testing siembra roles pero no el catálogo de ejemplo» con `production` y `staging`: exitoso, rol
  `super_admin` presente, 0 ofertas y 0 parámetros.

Paso rojo (test sin el arreglo):
1. Crear el test (arriba), `php -l` y Pint del archivo, commit `git commit --only -- tests/Feature/DatabaseSeederCompletoTest.php`.
2. `git push origin HEAD:bugfix/claude-ci-salud` (lleva también el commit de la Tarea 1).
3. Esperar a que aparezcan los checks (ver reglas de evidencia remota) y registrar:

       bash $S/verificar.sh ci-salud-restos 2 --rojo 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300'

   Esperado en el log de «Pint + Pest»: fallan los casos de `DatabaseSeederCompletoTest` con
   `Call to undefined method …::esEntornoDeDemostracion()` y ya NO fallan los 3 de `MfaProtegeAccionesTest`. Si los 3
   de MFA siguen en 404, la Tarea 1 no está cumplida: volver a ella antes de seguir.

Implementación mínima: en `database/seeders/DatabaseSeeder.php:23` cambiar `esEntornoDeDemostracion()` por
`isDemoEnvironment()`. Nada más (no tocar `CotizadorEjemploSeeder` ni el comentario de `:17-22`).

Local:

    php -l database/seeders/DatabaseSeeder.php && php -l tests/Feature/DatabaseSeederCompletoTest.php && ~/.config/composer/vendor/bin/pint --test database/seeders/DatabaseSeeder.php tests/Feature/DatabaseSeederCompletoTest.php

Commit: `git commit --only -- database/seeders/DatabaseSeeder.php`, luego `git push origin HEAD:bugfix/claude-ci-salud`.

Verde (cuando los checks del nuevo HEAD estén registrados y terminados), en este orden:

    bash $S/verificar.sh ci-salud-restos 2 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
    bash $S/verificar.sh ci-salud-restos 1 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
    bash $S/verificar.sh ci-salud-restos final 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'

Si tras el arreglo Playwright pasa «Migrar y poblar» pero falla en un paso POSTERIOR, o Pest falla por otro motivo
ajeno a estas dos tareas: no improvisar arreglos fuera de alcance; escribir `bloqueo.md` con el job, el paso y el error
literal, y dejar registrado el estado.

## Reglas de evidencia remota

- En local solo `php -l` y Pint por archivo (comandos de arriba). Pest, PHPStan, Playwright y todo lo demás se prueba
  SOLO por el CI del PR #20 con los comandos literales de este plan.
- Justo después del push, «no checks reported» sale distinto de 0: esperar a que aparezcan los checks antes de correr
  `verificar.sh`. Ese mensaje NO vale como rojo, ni un check pendiente: el rojo es solo con checks registrados y
  terminados.
- La compuerta aún no comprueba sha ni cancelados: el verde lo hace dentro del comando (headRefOid = HEAD y todos los
  buckets en pass/skipping).
- Push solo por avance rápido a `bugfix/claude-ci-salud`; nunca `--force`, nunca a `develop` ni a `main`, sin merge del PR.

## Fuera de alcance

- Fusionar, cerrar o rebasar los PR #8 y #13 (siguen abiertos; su cambio en `DatabaseSeeder.php` es el mismo hunk).
- Tocar `app/Http/Middleware/TwoFactorAuthentication.php`, `VerificarMfa`, las rutas o cualquier código de producción
  del MFA: el fallo es del helper de test.
- Cambiar versiones (`composer.json`/`composer.lock`), workflows de `.github/` o el `docker-entrypoint.sh`.
- Renombrar `CotizadorEjemploSeeder` o su método, o mover la guarda a un trait/paquete compartido.
- Otros rojos de Playwright posteriores a «Migrar y poblar» o checks distintos de los dos descritos: `bloqueo.md`.
- Correr Pest, PHPStan, Playwright, composer, npm o builds en local.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
