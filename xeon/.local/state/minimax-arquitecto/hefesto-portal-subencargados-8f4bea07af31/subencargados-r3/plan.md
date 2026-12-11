# subencargados-r3: dos hallazgos medios de la revisión de Codex del PR #49

Rama `feature/subencargados`, base 4be6a05. Revisión de otra casa (Codex, 4-dic) dio `VEREDICTO: CAMBIOS` con dos
hallazgos medios; este plan los corrige y nada más.

## Datos de cliente: no

Verificado: el plan solo trae endpoints ficticios (`cuenta.r2.cloudflarestorage.com`) y texto del borrador del repo.

## Docker permitido

Solo `docker exec` desde `~/.local/state/portal-pest/pest.sh` al contenedor hefesto-portal-app-mariadb (crear la base de
test del carril). Nada de run, compose, network ni exec a otros contenedores. Nunca subir `CARGA_MAX_*`.

## Diagnóstico

1. `app/Support/Legal/ServiciosQueRecibenDatos.php:185-193` (`esR2`) reconoce R2 solo por el host: un endpoint
   `http://cuenta.r2.cloudflarestorage.com` cuenta como R2 declarable y el respaldo viajaría sin TLS sin que el
   verificador lo reporte.
2. `app/Support/Legal/ServiciosQueRecibenDatos.php:103-106` (`faltantesEn`) solo exige que exista una fila con el nombre
   del proveedor. La fila de Recraft del borrador (`resources/legal/borradores/subencargados.md:24`) dice «no activo: se
   declara antes de encenderlo»; con `LOGO_PROVIDER=recraft` el código la da por cubierta y la lista publicada
   afirmaría algo falso. El test `garantía solo sobre el borrador del repo…`
   (`tests/Feature/Legal/ListaDeSubencargadosTest.php:177-197`) consagra ese comportamiento con `toBe([])`.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: son dos condiciones dentro de métodos existentes; agregar una abstracción sería sobrediseño.

## Tarea 1: R2 solo por https

`esR2()` exige además esquema `https` (comparación sin distinguir mayúsculas). Un endpoint `http://…r2…` deja de ser
R2: el disco pasa a `discosNoDeclarados()` y Cloudflare R2 no se cuenta como activo por ese disco.

Test de aceptación: agregar estos dos casos al dataset de
`it('un destino de respaldo que no es local ni R2 no está declarado: se reporta por su nombre de disco', …)`:

```php
    'r2 por http' => [['backup.backup.destination.disks' => ['s3'], 'filesystems.disks.s3.endpoint' => 'http://cuenta.r2.cloudflarestorage.com'], 's3'],
    'r2-brand por http' => [['filesystems.disks.r2-brand.endpoint' => 'http://cuenta.r2.cloudflarestorage.com'], 'r2-brand'],
```

y este test nuevo:

```php
it('R2 con https en mayúsculas sigue siendo R2', function () {
    serviciosExternosApagados();
    config()->set('filesystems.disks.r2-brand.endpoint', 'HTTPS://cuenta.r2.cloudflarestorage.com');

    $servicios = app(ServiciosQueRecibenDatos::class);

    expect($servicios->activos())->toContain('Cloudflare R2')
        ->and($servicios->discosNoDeclarados())->toBe([]);
});
```

Verificación: `bash ~/.local/state/portal-pest/pest.sh . sistema_def_subencargados_test tests/Feature/Legal/ListaDeSubencargadosTest.php`

## Tarea 2: una fila con estado «no activo» no cubre a un proveedor encendido

En `faltantesEn()`, para cada proveedor activo cuya fila existe (la línea de la tabla que empieza con
`| **<nombre>** |`, nombre exacto entre los `**`, no un prefijo): se toma la ÚLTIMA celda no vacía de esa línea (la
columna de estado de la tabla). Si esa celda contiene «no activo» (sin distinguir mayúsculas), el faltante es
`"{$nombre}: la fila dice «no activo»"`, en el mismo orden de `activos()`. Una mención de «no activo» en otra columna
de la misma fila, o en la fila de otro proveedor, no cuenta. Una fila «no activo» de un proveedor apagado no es
faltante. Si un proveedor tiene dos filas, basta que una tenga estado sin «no activo».

Tests de aceptación (en `tests/Feature/Legal/ListaDeSubencargadosTest.php`):

1. Reemplazar el test de las líneas 177-197 por este (mismo config, nueva expectativa y nombre):

```php
it('garantía solo sobre el borrador del repo: con todo encendido, cada servicio detectado tiene su fila, y la de Recraft avisa que dice «no activo»', function () {
    serviciosExternosApagados();
    config()->set([
        'mail.default' => 'resend',
        'maquetas.proveedor' => 'anthropic',
        'n8n.url' => 'http://n8n:5678',
        'antibots.turnstile.enabled' => true,
        'filesystems.disks.r2-brand.endpoint' => 'https://cuenta.r2.cloudflarestorage.com',
        'sentry.dsn' => 'https://clave@o0.ingest.sentry.io/0',
        'logo.proveedor' => 'recraft',
    ]);
    Feature::activate('asistente-ia');

    $servicios = app(ServiciosQueRecibenDatos::class);

    expect($servicios->activos())->toBe([
        'Contabo', 'Flow.cl', 'Resend', 'Anthropic', 'Chat del sitio (vía n8n)',
        'Cloudflare Turnstile', 'Cloudflare R2', 'Sentry', 'Recraft',
    ])
        ->and($servicios->faltantesEn(borradorDeSubencargados()))->toBe(['Recraft: la fila dice «no activo»']);
});
```

2. Tests nuevos:

```php
it('una fila «no activo» de un proveedor apagado no es un faltante', function () {
    serviciosExternosApagados();

    expect(app(ServiciosQueRecibenDatos::class)->faltantesEn(borradorDeSubencargados()))->toBe([]);
});

it('«no activo» cuenta solo en la columna de estado de la fila del propio proveedor', function () {
    serviciosExternosApagados();
    config()->set('mail.default', 'resend');

    // Resend encendido con estado normal; la mención de «no activo» está en OTRA fila (Sentry, apagado)
    // y en otra columna de la fila de Resend: ninguna de las dos cuenta.
    $md = "| **Contabo** | aloja | activo |\n| **Flow.cl** | pagos | activo |\n"
        ."| **Resend** | si el correo está no activo, no se envía nada | activo |\n"
        ."| **Sentry** | errores | Resend no activo |\n";

    expect(app(ServiciosQueRecibenDatos::class)->faltantesEn($md))->toBe([]);

    // Estado «NO ACTIVO» en la propia fila de Resend: sí es faltante.
    $md2 = "| **Contabo** | aloja | activo |\n| **Flow.cl** | pagos | activo |\n| **Resend** | correo | NO ACTIVO |\n";

    expect(app(ServiciosQueRecibenDatos::class)->faltantesEn($md2))->toBe(['Resend: la fila dice «no activo»']);
});

it('la fila de «Cloudflare R2» no cubre a otro proveedor con el mismo prefijo', function () {
    serviciosExternosApagados();
    config()->set('antibots.turnstile.enabled', true);

    $md = "| **Contabo** | x | activo |\n| **Flow.cl** | x | activo |\n| **Cloudflare** | x | activo |\n";

    expect(app(ServiciosQueRecibenDatos::class)->faltantesEn($md))->toBe(['Cloudflare Turnstile']);
});

it('legal:verificar-subencargados falla y lo dice cuando la versión publicada marca «no activo» a un proveedor encendido', function () {
    serviciosExternosApagados();
    config()->set('logo.proveedor', 'recraft');

    documentoLegal('subprocessors', cuerpo: borradorDeSubencargados());

    expect(Artisan::call('legal:verificar-subencargados'))->toBe(1)
        ->and(Artisan::output())->toContain('Recraft: la fila dice «no activo»');
});
```

(`documentoLegal()` es el helper que ya usa el test `legal:verificar-subencargados compara…`, líneas 255-278; si la
firma exige más argumentos, usar los mismos que ese test para una versión publicada y aprobada.)

Verificación: el mismo comando de la Tarea 1. Además, al final: `./vendor/bin/phpstan analyse --memory-limit=2G` y
`./vendor/bin/pint app/Support/Legal/ServiciosQueRecibenDatos.php tests/Feature/Legal/ListaDeSubencargadosTest.php`
(modo correctivo, como piden las reglas del repo), y que `git diff` posterior a Pint no cambie nada más que esos dos
archivos.

Nota operativa: `pest.sh` crea `.env` desde `.env.example` si falta y prepara la base de test vía `docker exec` al
contenedor del portal (ver «Docker permitido»); no toca otra cosa.

## Fuera de alcance

- Impedir en tiempo de ejecución que un disco use un endpoint `http` (rechazo en el arranque de producción o en
  `config/filesystems.php`): es zona sensible de arranque y va en un carril aparte; este plan solo corrige la
  clasificación legal. Queda anotado como pendiente en el informe del carril.
- Volver automático `legal:verificar-subencargados` en CI: carril aparte (no se toca `.github/`).

- El hallazgo bajo de accesibilidad (sumar `/legal/subencargados` a la matriz axe de e2e) queda para otro carril.
- No cambiar el borrador `resources/legal/borradores/subencargados.md`, ni otros detectores, ni `.github/`.
- No subir `CARGA_MAX_*`, no editar `verificacion.txt` (solo anexar vía `verificar.sh`).

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic; Copilot sin respuesta; DeepSeek 402. Crítica de Codex registrada (log sha256 6ede73ef551b27f17faca48813d6b6a279eb40749adf0788381ca4988cb3520b) y sellado
con `ARQ_CRITICA_PLAN=0`. Objeciones incorporadas antes de sellar: columna de estado acotada, test de «otra fila» y de
prefijo, test del comando con versión publicada, Pint en modo correctivo, efectos de `pest.sh` explicitados. La
objeción de transporte (rechazar `http` en tiempo de ejecución) queda fuera de alcance, anotada como carril aparte.

Veredicto literal de Codex (primera versión del plan):

```text
Veredicto: el diagnóstico del plan es correcto, pero no alcanza a cubrir la intención completa.

- Las referencias son correctas: `esR2()` en `app/Support/Legal/ServiciosQueRecibenDatos.php:185-193` acepta HTTP porque solo valida el host; `faltantesEn()` en `:103-106` solo verifica presencia; y el borrador marca Recraft como “no activo” en `resources/legal/borradores/subencargados.md:24`. El test actual en `ListaDeSubencargadosTest.php:177-197` efectivamente consagra el falso verde.

- Objeción de seguridad: exigir HTTPS solo cambia la clasificación legal. No impide que `Storage::disk()` siga usando un endpoint HTTP ni que credenciales o respaldos viajen sin cifrar. Los tests propuestos prueban detección, no rechazo o bloqueo del transporte inseguro. Además, `legal:verificar-subencargados` es manual y el plan excluye `.github`, así que no queda una barrera automática.

- El test propuesto en `plan.md:99-110` no prueba lo que dice su nombre. La fila `Recraft | NO ACTIVO` es precisamente la fila del proveedor; no existe un proveedor activo cuya fila sea normal mientras otra fila contenga “no activo”. Prueba “fila propia” y luego “fila de proveedor apagado”, pero no “la mención en otra fila no cuenta”.

- El test reemplazado en `plan.md:64-87` sigue siendo explícitamente “solo sobre el borrador del repo”. No prueba el contrato real de `legal:verificar-subencargados`, que lee un `LegalDocument` publicado y debe devolver código de fallo y mostrar `Recraft: la fila dice «no activo»`. El test existente de `:256-278` no cubre este nuevo caso.

- La regla “el texto de esa fila contiene `no activo`” está insuficientemente delimitada. Puede marcar una mención en la descripción, datos o servicio, aunque el estado sea activo. Si la intención es validar el estado, el plan debería fijar la columna de estado y probar frases ambiguas, duplicados y filas con el proveedor como prefijo.

- La verificación depende de `/home/cesar/.local/state/portal-pest/pest.sh`, que existe y acepta ese nombre de base, pero el script crea `.env` si no existe y usa Docker para preparar MariaDB. Es una dependencia operativa con efectos laterales que el plan no explicita. Además, propone `pint --test`, mientras las reglas del repositorio indican usar Pint en modo correctivo.

Apliqué las reglas de revisión de Pest/Laravel: evalué cada test por el defecto que realmente detecta, además de revisar autenticación/transporte, salida del comando y diferencias entre borrador y documento publicado.

CRITICA: OBJECIONES
Veredicto: el diagnóstico del plan es correcto, pero no alcanza a cubrir la intención completa.

- Las referencias son correctas: `esR2()` en `app/Support/Legal/ServiciosQueRecibenDatos.php:185-193` acepta HTTP porque solo valida el host; `faltantesEn()` en `:103-106` solo verifica presencia; y el borrador marca Recraft como “no activo” en `resources/legal/borradores/subencargados.md:24`. El test actual en `ListaDeSubencargadosTest.php:177-197` efectivamente consagra el falso verde.

- Objeción de seguridad: exigir HTTPS solo cambia la clasificación legal. No impide que `Storage::disk()` siga usando un endpoint HTTP ni que credenciales o respaldos viajen sin cifrar. Los tests propuestos prueban detección, no rechazo o bloqueo del transporte inseguro. Además, `legal:verificar-subencargados` es manual y el plan excluye `.github`, así que no queda una barrera automática.

- El test propuesto en `plan.md:99-110` no prueba lo que dice su nombre. La fila `Recraft | NO ACTIVO` es precisamente la fila del proveedor; no existe un proveedor activo cuya fila sea normal mientras otra fila contenga “no activo”. Prueba “fila propia” y luego “fila de proveedor apagado”, pero no “la mención en otra fila no cuenta”.

- El test reemplazado en `plan.md:64-87` sigue siendo explícitamente “solo sobre el borrador del repo”. No prueba el contrato real de `legal:verificar-subencargados`, que lee un `LegalDocument` publicado y debe devolver código de fallo y mostrar `Recraft: la fila dice «no activo»`. El test existente de `:256-278` no cubre este nuevo caso.

- La regla “el texto de esa fila contiene `no activo`” está insuficientemente delimitada. Puede marcar una mención en la descripción, datos o servicio, aunque el estado sea activo. Si la intención es validar el estado, el plan debería fijar la columna de estado y probar frases ambiguas, duplicados y filas con el proveedor como prefijo.

- La verificación depende de `/home/cesar/.local/state/portal-pest/pest.sh`, que existe y acepta ese nombre de base, pero el script crea `.env` si no existe y usa Docker para preparar MariaDB. Es una dependencia operativa con efectos laterales que el plan no explicita. Además, propone `pint --test`, mientras las reglas del repositorio indican usar Pint en modo correctivo.

Apliqué las reglas de revisión de Pest/Laravel: evalué cada test por el defecto que realmente detecta, además de revisar autenticación/transporte, salida del comando y diferencias entre borrador y documento publicado.

CRITICA: OBJECIONES
```

PLAN_LISTO
