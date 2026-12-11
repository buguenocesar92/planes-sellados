# Plan

Cerrar los hallazgos de la auditoría de seguridad del release R5 (`release/claude-integracion-5-20261118`) antes de publicarlo.

## Diagnóstico

Auditoría del 18-nov sobre `git diff origin/develop...HEAD`. Sin hallazgos altos. Se corrigen aquí:

1. **M-1 (Media).** `config/horizon.php:103` deja el panel de Horizon con `['web', 'auth', 'mfa']`, sin `mfa.fuerte`. Con el interruptor `metodo-fuerte-para-administradores` encendido y el plazo vencido, un administrador sin método fuerte (o quien tenga su contraseña y su buzón) entra a `/horizon` y lee los payloads de los trabajos. El candado `tests/Feature/MetodoFuerte/InscripcionObligadaTest.php:266-279` no lo detecta porque `gatherMiddleware()` devuelve el nombre del grupo `horizon` sin expandirlo (`vendor/laravel/horizon/src/HorizonServiceProvider.php:24-26, 80`).
2. **B-2 (Baja).** `tools/escenarios-terreno/correr.sh:83-84`: con la variable `CI` puesta corre `php artisan migrate:fresh --force --seed` contra la base que digan las variables `DB_*` del entorno; en una máquina de desarrollo con `CI=1` exportado borraría esa base.
3. **B-3 (Baja).** `app/Filament/Resources/UserResource.php:752-755`: tras revocar un teléfono, el aviso dice «Sigue vigente para N cuentas…», pero `TelefonosDeTerreno::motivoDeBloqueo()` (`app/Support/Terreno/TelefonosDeTerreno.php:111-115`) busca la huella en todas las cuentas: esas cuentas conservan su sesión abierta pero ya no pueden volver a ingresar desde ese teléfono. El texto induce a error.

Confirma rutas y líneas leyendo el código antes de tocar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una entrada de configuración, un candado que expande grupos, una guarda en un script y un texto.

## Tarea 1

M-1: Horizon exige el método fuerte y el candado expande los grupos de middleware.

- `config/horizon.php`: el middleware pasa a `['web', 'auth', 'mfa', 'mfa.fuerte']`, con el comentario al día.
- El candado «toda ruta de la aplicación que exige el segundo factor exige también el método fuerte» debe resolver los grupos de middleware de cada ruta (por ejemplo con `app('router')->gatherRouteMiddleware($ruta)` comparando contra las clases a las que resuelven los alias `mfa` y `mfa.fuerte`, o expandiendo `getMiddlewareGroups()`); elige la forma que funcione de verdad con el router instalado y compruébalo. El candado corregido debe ponerse ROJO con la configuración de Horizon actual (antes de cambiarla) y nombrar las rutas `horizon/…` en el mensaje. No se quita ninguna exclusión existente ni se agrega ninguna nueva.

Tests de aceptación, en `tests/Feature/MetodoFuerte/InscripcionObligadaTest.php`, con los helpers que ese archivo ya define (`$this->cuenta`, `$this->entrar`):

```php
it('el administrador obligado tampoco entra a Horizon', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/horizon/api/stats')->assertRedirect(route('mfa.metodos'));
});

it('el administrador con método fuerte sí entra a Horizon', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    ($this->entrar)($admin);

    $this->get('/horizon/api/stats')->assertOk();
});
```

Si `/horizon/api/stats` no responde 200 en el entorno de test por razones ajenas (Redis de Horizon), usa otra ruta del grupo de Horizon que sí responda y dilo en `reporte.md`; la afirmación de que el obligado es desviado no se cambia.

Verificación:

```bash
bash "$S/verificar.sh" r5-ajustes-de-auditoria 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte/InscripcionObligadaTest.php'
bash "$S/verificar.sh" r5-ajustes-de-auditoria 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte'
bash "$S/verificar.sh" r5-ajustes-de-auditoria 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter=orizon tests/Feature'
```

Commit: `fix(mfa): Horizon exige el método fuerte y el candado de rutas expande los grupos`.

## Tarea 2

B-2: el modo CI de los escenarios de terreno no borra una base ajena.

- En `tools/escenarios-terreno/correr.sh`, antes de `migrate:fresh` en la rama `CI`: exige `GITHUB_ACTIONS=true` y que `DB_HOST` sea `127.0.0.1` o `localhost`; si no, termina con código distinto de 0 y un mensaje claro, sin tocar la base. Comprueba en `.github/workflows/` que el job de escenarios cumple ambas condiciones (si usa otro host de servicio, acepta exactamente ese y dilo).

Test de aceptación: en el test de Pest que ya vigila ese script o ese job (`tests/Feature/EscenariosDeTerrenoEnElCiTest.php` o el que corresponda; búscalo), agrega un caso que ejecute el script con `CI=1`, sin `GITHUB_ACTIONS` y con un `DB_HOST` ajeno, usando `Symfony\Component\Process\Process` con un entorno mínimo, y afirme: código de salida distinto de 0, el mensaje, y que NO se invocó `php artisan migrate:fresh` (pon delante en el `PATH` un `php` doble que deje una marca en un archivo temporal si lo llaman). Si el script hace otras comprobaciones antes que impiden llegar a ese punto en el test, ordénalas de modo que la guarda sea lo primero de la rama CI.

Verificación:

```bash
bash "$S/verificar.sh" r5-ajustes-de-auditoria 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter=scenario tests/Feature'
bash "$S/verificar.sh" r5-ajustes-de-auditoria 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter=scenario tests/Feature'
```

Commit: `fix(escenarios): el modo CI no corre migrate:fresh fuera del CI ni contra una base ajena`.

## Tarea 3

B-3: el aviso tras revocar un teléfono dice lo que pasa de verdad.

- El texto para cuentas excluidas pasa a decir que esas N cuentas conservan su sesión abierta en ese teléfono pero no podrán volver a ingresar desde él, y que solo un administrador puede cerrarles la sesión (singular y plural). Ajusta los tests que fijan el texto anterior.

Test de aceptación: en `tests/Feature/TelefonoVinculado/RevocacionPropagadaConCandadosTest.php` (o el archivo que hoy fija ese aviso), el aviso de la acción contiene «no podrá volver a ingresar» (singular) o «no podrán volver a ingresar» (plural) y ya no contiene «Sigue vigente».

Verificación:

```bash
bash "$S/verificar.sh" r5-ajustes-de-auditoria 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado'
bash "$S/verificar.sh" r5-ajustes-de-auditoria 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado'
```

Commit: `fix(panel): el aviso de revocar un teléfono no dice «vigente» de cuentas que ya no pueden ingresar`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" r5-ajustes-de-auditoria final '<comando>'`:

```bash
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

La suite Pest va en esas dos mitades; no se toca `phpunit.xml`. Agrega una línea al CHANGELOG (sección sin publicar) por cada corrección. Si el worktree tiene un `.env` dejado por el arnés de E2E, bórralo antes de Pest (lo regenera `seg-e2e.sh preparar`).

## Fuera de alcance

- Vencimiento de las fotos retenidas en el teléfono (B-4; va en otro plan con la app).
- Cualquier cambio de comportamiento del método fuerte, de la revocación o de los escenarios más allá de lo descrito.
- La migración y su SQL.

PLAN_LISTO
