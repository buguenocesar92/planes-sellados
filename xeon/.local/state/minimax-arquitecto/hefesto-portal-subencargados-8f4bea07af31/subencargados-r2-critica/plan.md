## Datos de cliente: no

Copia literal del plan sellado `subencargados-r2` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: página pública de subencargados, versionada y con candado L19 (r2)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-subencargados` · rama
`feature/subencargados`, rebasada el 1-dic sobre `origin/develop` (978df53, que ya incluye el PR #42: los borradores
legales dicen que la Ley 21.719 «entra en vigencia el 15 de octubre de 2027» y que la Agencia no es una obligación
actual). Viene de la spec `docs/superpowers/specs/2026-12-01-subencargados-y-passkey-dueno-design.md` §1.3 y §3.1
(rama `feature/docs-studio-astro-spec`, commit d69382e), aprobada por César el 1-dic-2026 con las recomendaciones del
arquitecto. La política de privacidad ya promete una lista de subencargados que no existe en el repo; este plan la
crea como un texto legal más.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-subencargados/pest.sh [args de pest]`. Si ese guion no existe, detente y avisa: lo prepara
  el coordinador, no tú.
- No cambies dependencias.
- **No inventes datos legales.** Ningún país, razón social, mecanismo, fecha, estado ni acuerdo de tratamiento se
  escribe como hecho: van los marcadores de este plan, tal cual. Son datos pendientes de César y del abogado.
- **Regla de vigencia (PR #42):** la base legal actual es la Ley 19.628; la Ley 21.719 «entra en vigencia el 15 de
  octubre de 2027». Nunca escribas que la 21.719 «rige», que está «vigente desde 2026», que la Agencia es una
  obligación actual, ni prometas que el cliente cumple la ley.


## Ronda r2 (por qué existe)

r2 de `subencargados`. En la r1 quedó un bloque `VERIFICAR inicio` sin su `fin`: la herramienta Bash del constructor headless cortaba
los comandos a los 10 minutos y `verificar.sh` esperaba más que eso su turno en `carga-segura` (causa raíz confirmada por
tooling el 2-dic; ahora los lanzadores exportan `BASH_DEFAULT_TIMEOUT_MS=3600000`). Por la regla de solo anexar, ese archivo
no se toca y el carril sigue aquí.
- El trabajo ya hecho está en los commits de la rama: revisa `git log` y consérvalo. Termina lo que falte del plan.
- La evidencia va **desde cero** en `.superpowers/minimax/subencargados-r2/verificacion.txt`: registra con `verificar.sh subencargados-r2 <N> '<comando>'`
  el verde de archivo único de **cada** tarea (y el rojo de las tareas que aún no tengan código), `./vendor/bin/pint --test`
  (o `npm run check` en repos Node) como `final`, y los dos escáneres como `final`: `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
  y `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`.
- El CI del PR (verde de las tareas con suites y final) lo registra el arquitecto.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Régimen del 2-dic: qué se verifica en local y qué en GitHub (manda sobre cualquier comando de abajo)

Orden de César (2-dic 02:30), retransmitida por el coordinador: en el Xeon no hay carga, solo construcción de código.
La verificación pesada la hace el CI del PR en GitHub. Por eso:
- **En local** corres solo: los tests de **un archivo** (`pest.sh tests/.../Archivo.php`, con o sin `--filter`), el rojo y el
  verde de cada tarea, y `./vendor/bin/pint --test` (o `npm run check` en repos Node). Siempre por `carga-segura`.
- **No corres en local** (aunque el plan los liste más abajo): suites por carpeta, la suite completa, `phpstan`,
  `npm run build`, `npm ci`, Playwright ni E2E. Quedan retirados de las tareas y los cubre el CI del PR.
- Cada tarea necesita al menos su verde de archivo único registrado con `verificar.sh <slug> <N>`.
- La verificación final la registra el arquitecto, no tú: abre el PR borrador a `develop` y corre
  `verificar.sh <slug> final 'gh pr checks <N> --watch --interval 300 --fail-fast -R buguenocesar92/<repo>'`.
- Si un test de archivo único falla por algo ajeno al cambio, lo anotas en `bloqueo.md` y **sigues con la tarea
  siguiente**; no te detienes. El CI decide.

## Diagnóstico

Referencias verificadas contra el árbol rebasado (978df53 + commits del plan).

- Los textos legales viven en `legal_documents`, versionados e inmutables (`app/Models/LegalDocument.php:65-95`).
  - `TIPOS` (`:35-39`) son los que cierran el registro público.
  - `TIPOS_DE_MODULO` (`:47-49`) se cargan y aprueban igual, pero **no** cierran el registro.
  - `tiposConocidos()` (`:131-134`) une los dos. El panel ya lo usa
    (`app/Filament/Resources/LegalDocumentResource.php:52`, `:66`, `:79`), así que un tipo nuevo aparece solo en
    Filament, con el mismo candado L19 (`aprobar()`, `:98-109`).
- `TextosLegales::pendientes()` (`app/Support/Legal/TextosLegales.php:71-88`) solo mira `TIPOS`. La lista de
  subencargados va en `TIPOS_DE_MODULO`: si fuera a `TIPOS`, el registro quedaría cerrado hasta que el abogado la
  apruebe.
- `TextosLegales::vigente()` (`:22-30`) devuelve la publicada más reciente **aunque no esté aprobada**, y
  `LegalController::pagina()` en producción oculta el texto no aprobado (`app/Http/Controllers/Sitio/LegalController.php:50`).
  Para la lista de subencargados eso significa que publicar una v2 en borrador dejaría la página pública sin lista
  hasta que el abogado la apruebe, aunque la v1 aprobada siga siendo válida. Decisión: en producción, la página de
  subencargados cae a la **última versión aprobada** (método nuevo `ultimaAprobada()`). Términos y privacidad no
  cambian de comportamiento (fuera de alcance).
- `legal:cargar-borradores` (`app/Console/Commands/CargarBorradoresLegales.php:24-53`) carga la v1 de cada tipo de
  `config('legal.borradores')` (`config/legal.php:21-26`). Es idempotente **por tipo** y exige que el texto diga
  «Borrador» (`:38`). Su `$description` (`:22`) dice «términos, privacidad y aviso de logo … si la tabla está vacía»,
  que ya era inexacto; se corrige.
- El test `tests/Feature/Legal/TextosLegalesTest.php:236-246` compara la lista exacta de tipos cargados; la línea
  `:242` tiene `['logo_notice', 'mockup_notice', 'privacy', 'tos']`: hay que agregarle `subprocessors`.
- La página legal:
  - rutas en `routes/sitio.php:44-51`, dentro del grupo en español (`:39-52`); el grupo inglés (`:54-59`) no tiene
    legales;
  - `LegalController` (`:28-63`). El título sale de `LegalDocument::TIPOS[$kind]` (`:58`): con un tipo de módulo
    daría «undefined index». Hay que usar `tiposConocidos()`;
  - vista `resources/views/sitio/legal.blade.php`. Dice «El registro público permanece cerrado hasta su aprobación»
    (`:29`) y «se publicará aquí, con su versión y fecha, antes de abrir el registro al público» (`:40-41`). Para un
    tipo de módulo es **falso**: la lista de subencargados no cierra el registro. El controlador pasa
    `cierraRegistro` y la vista condiciona esas dos frases.
- Sitemap: `app/Providers/AppServiceProvider.php:196-209` (`Sitemap::agregar` con un closure que se evalúa al pedir
  el sitemap, `app/Support/Sitio/Sitemap.php:25-35`). Pie: `resources/views/components/sitio/pie.blade.php:43-44`,
  con las claves `sitio.pie.*` en `lang/es/sitio.php:440-451` (`'privacidad'` en `:446`) y `lang/en/sitio.php:440-451`
  (`'privacidad'` en `:446`).
- La política de privacidad (`resources/legal/borradores/politica-privacidad.md`) tras el PR #42:
  - `:12` ya dice que la Ley 21.719 «entra en vigencia el **15 de octubre de 2027**» y que hasta entonces rige la
    19.628. Correcto; no se toca.
  - `:40` remite a `subencargados.md` (Anexo A), que no existe, y afirma que la lista ya trae país y mecanismo.
  - `:42` dice «R2 para respaldos cifrados», pero `config/backup.php:184-187` usa `BACKUP_ARCHIVE_PASSWORD`, que si
    es nula **desactiva el cifrado**. No se puede afirmar desde el repo.
  - `:44` remite a la «nota 1 de `subencargados.md`», que no existe; `:45` no menciona las imágenes de maquetas ni el
    chat. Falta Turnstile.
  - `:50` («`[MECANISMO DEFINITIVO bajo arts. 27 y 28, NO VERIFICADO …]`») es un marcador, no presenta la ley como
    vigente: no se toca.
- `docs/decisiones-pendientes.md:128` y `:274` hablan de `subencargados.md`; `:274` además ata la obligación a la
  «Ley 21.719» como si fuera actual.
- Servicios que reciben datos personales, según la configuración del repo:

  | Servicio | Cuándo se detecta como activo |
  |---|---|
  | Contabo | siempre (alojamiento) |
  | Flow.cl | siempre (`config/flow.php:24`, `checkout_hosts` nunca vacío) |
  | Resend | `config('mail.default') === 'resend'` o `services.resend.key` no vacía (`config/services.php:28-30`) |
  | Anthropic | `maquetas.proveedor === 'anthropic'` (`config/maquetas.php:32`, usado en `app/Providers/AppServiceProvider.php:145`) o `asistente.anthropic.clave` no vacía (`config/asistente.php:54`); el asistente llama directo a la API (URL fija en `HttpClaudeClient`) |
  | Chat del sitio (vía n8n) | `config('n8n.url')` no vacía (`config/n8n.php:32`) **y** `Feature::active('asistente-ia')` (`config/features.php:32`, Pennant). El chat **no** va directo a Anthropic: el portal manda el prompt a n8n (`config/chat.php:8-11`, `app/Services/N8n/ChatPorN8n.php:111-115`) y el modelo lo elige n8n, fuera del repo |
  | Cloudflare Turnstile | `antibots.turnstile.enabled === true` (`config/antibots.php:28`) |
  | Cloudflare R2 | un disco cuyo `endpoint` tenga host `*.r2.cloudflarestorage.com`: `r2-brand` (`config/filesystems.php:62-75`) o cualquier disco de `backup.backup.destination.disks` (`config/backup.php:170`) |
  | Sentry | `config('sentry.dsn')` no vacío (`sentry/sentry-laravel`; PII apagada en `app/Providers/AppServiceProvider.php:101-110`) |
  | Recraft | `logo.proveedor === 'recraft'` (`config/logo.php:35`; hoy `ninguno`) |

  - **Respaldos:** `BACKUP_DISKS` es una lista de nombres de disco. Cada uno se resuelve en
    `filesystems.disks.<nombre>`: `driver === 'local'` no sale del servidor; `s3` con host R2 es Cloudflare R2;
    cualquier otra cosa (s3 que no es R2, endpoint vacío, otro driver, nombre que no existe en `filesystems`) es un
    destino **no declarado** y la comprobación lo reporta por su nombre de disco.
  - **Cloudflare DNS y proxy:** el repo no tiene ninguna configuración que diga si el proxy de Cloudflare está
    activo. Va como fila fija del borrador con `[CONFIRMAR si el proxy está activo]`; no se detecta.
  - **Sentry:** no lo pidió la crítica, pero el paquete está instalado y envía trazas de error a un tercero si hay
    DSN. Se declara con marcadores en vez de omitirlo.
  - **No se lista** `api.pwnedpasswords.com` (`app/Support/VerificadorDeFiltraciones.php:53`): la petición sale del
    servidor y lleva solo los 5 primeros caracteres del hash SHA-1 de la contraseña (API de rangos), sin correo ni IP
    del titular. El borrador lo explica en una nota con `[CONFIRMAR con el abogado]`.
  - El anonimizador y los embeddings del asistente (`config/asistente.php:16-27`) son internos (red Docker propia):
    no son subencargados.
- Textos que presentan la Ley 21.719 como vigente en `lang/es/sitio.php:156`, `:293`, `:295`, `:443` y sus pares en
  `lang/en/sitio.php` (incluida `sitio.pie.ley`, que se muestra en el pie que este plan edita): los corrige el carril
  `textos-sin-fecha-21719`. Este plan **no** los toca (ver Fuera de alcance).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un tipo más en una lista existente, una entrada de config, métodos de controlador, una clase pequeña que lee la configuración y un comando de solo lectura; un patrón no agregaría nada.

## Tarea 1: tipo `subprocessors`, borrador de la lista, detección de servicios y comando de verificación

### Test de aceptación (archivo nuevo `tests/Feature/Legal/ListaDeSubencargadosTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Models\LegalDocument;
use App\Support\Legal\ServiciosQueRecibenDatos;
use App\Support\Legal\TextosLegales;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Log;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

const MARCADORES_POR_FILA = [
    '[RAZÓN SOCIAL: confirmar]',
    '[PAÍS: confirmar]',
    '[TRANSFERENCIA: confirmar]',
    '[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]',
    '[CONFIRMAR: DPA aceptado por el proveedor]',
    '[ESTADO: confirmar con la configuración de producción]',
];

function borradorDeSubencargados(): string
{
    return (string) file_get_contents(base_path('resources/legal/borradores/subencargados.md'));
}

/** @return list<string> */
function filasDeProveedores(string $md): array
{
    return array_values(array_filter(explode("\n", $md), fn (string $linea): bool => str_starts_with($linea, '| **')));
}

function serviciosExternosApagados(): void
{
    config()->set([
        'mail.default' => 'log',
        'services.resend.key' => null,
        'maquetas.proveedor' => 'ninguno',
        'asistente.anthropic.clave' => '',
        'n8n.url' => '',
        'antibots.turnstile.enabled' => false,
        'filesystems.disks.r2-brand.endpoint' => null,
        'filesystems.disks.s3.endpoint' => null,
        'backup.backup.destination.disks' => ['local'],
        'sentry.dsn' => null,
        'logo.proveedor' => 'ninguno',
    ]);
    Feature::deactivate('asistente-ia');
}

it('subprocessors es un texto de módulo: se carga y aprueba en el panel, pero no cierra el registro', function () {
    expect(LegalDocument::tiposConocidos())->toHaveKey('subprocessors')
        ->and(LegalDocument::tiposConocidos()['subprocessors'])->toBe('Subencargados del tratamiento de datos')
        ->and(LegalDocument::TIPOS)->not->toHaveKey('subprocessors')
        ->and(config('legal.borradores.subprocessors'))->toBe('resources/legal/borradores/subencargados.md');

    aprobarTextosLegales();
    documentoLegal('subprocessors', aprobado: false);

    expect(app(TextosLegales::class)->aprobados())->toBeTrue();
});

it('legal:cargar-borradores carga la lista como BORRADOR v1, sin aprobación del abogado', function () {
    Artisan::call('legal:cargar-borradores');

    $documento = LegalDocument::query()->where('kind', 'subprocessors')->sole();

    expect($documento->version)->toBe('v1')
        ->and($documento->aprobado())->toBeFalse()
        ->and($documento->body_md)->toBe(borradorDeSubencargados());
});

it('una versión de la lista no se reescribe: el cambio es una versión nueva (candado L19)', function () {
    $documento = documentoLegal('subprocessors');

    expect(fn () => $documento->update(['body_md' => 'otra lista']))->toThrow(LogicException::class);
});

it('el borrador no afirma hechos legales sin verificar: cada fila lleva todos los marcadores', function () {
    $md = borradorDeSubencargados();
    $filas = filasDeProveedores($md);

    expect($filas)->toHaveCount(10);

    foreach ($filas as $fila) {
        foreach (MARCADORES_POR_FILA as $marcador) {
            expect($fila)->toContain($marcador);
        }
    }

    expect($md)->toContain('Borrador')
        ->and($md)->toContain('[RAZÓN SOCIAL]')
        ->and($md)->toContain('[FECHA]')
        ->and($md)->toContain('[CIFRADO: confirmar en servidor]')
        ->and($md)->toContain('[PROVEEDOR vía n8n: confirmar]')
        ->and($md)->toContain('[PENDIENTE]')
        ->and($md)->toContain('entra en vigencia el 15 de octubre de 2027')
        ->and($md)->toContain('api.pwnedpasswords.com')
        ->and($md)->not->toContain('Estados Unidos')
        ->and($md)->not->toContain('Chile |')
        ->and($md)->not->toContain('No hay transferencia internacional')
        ->and($md)->not->toContain('bajo su propio acuerdo')
        ->and($md)->not->toContain('respaldos cifrados')
        ->and($md)->not->toContain('arts. 27 y 28')
        ->and($md)->not->toContain('GmbH')
        ->and($md)->not->toContain('Inc.')
        ->and($md)->not->toContain('PBC')
        ->and($md)->not->toContain('2026')
        ->and($md)->not->toMatch('/\brige\b/u')
        ->and($md)->not->toContain('KraftDo');
});

it('el borrador trae las filas decididas, con el alcance correcto de cada una', function () {
    $md = borradorDeSubencargados();

    expect($md)->toMatch('/^\|\s*\*\*Recraft\*\*[^\n]*no activo/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Flow\.cl\*\*[^\n]*revisión legal/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Anthropic\*\*[^\n]*imágenes/mu')
        ->and($md)->not->toMatch('/^\|\s*\*\*Anthropic\*\*[^\n]*chat/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Chat del sitio \(vía n8n\)\*\*[^\n]*\[PROVEEDOR vía n8n: confirmar\]/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Cloudflare DNS y proxy\*\*[^\n]*\[CONFIRMAR si el proxy está activo\]/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Cloudflare Turnstile\*\*[^\n]*Cloudflare DNS y proxy/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Cloudflare R2\*\*[^\n]*\[CIFRADO: confirmar en servidor\]/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Sentry\*\*/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Contabo\*\*/mu')
        ->and($md)->toMatch('/^\|\s*\*\*Resend\*\*/mu')
        ->and($md)->toMatch('/\*\*Alcance\.\*\*[^\n]*responsable[^\n]*Anexo del contrato de encargo `\[PENDIENTE\]`/u');
});

it('con todo apagado igual declara el alojamiento y los pagos, y ningún disco queda sin declarar', function () {
    serviciosExternosApagados();
    $servicios = app(ServiciosQueRecibenDatos::class);

    expect($servicios->activos())->toBe(['Contabo', 'Flow.cl'])
        ->and($servicios->discosNoDeclarados())->toBe([]);
});

it('cada servicio encendido aparece como activo', function (array $cambios, string $nombre) {
    serviciosExternosApagados();
    config()->set($cambios);

    expect(app(ServiciosQueRecibenDatos::class)->activos())->toContain($nombre);
})->with([
    'resend por el mailer' => [['mail.default' => 'resend'], 'Resend'],
    'resend por la clave' => [['services.resend.key' => 're_prueba'], 'Resend'],
    'anthropic por las maquetas' => [['maquetas.proveedor' => 'anthropic'], 'Anthropic'],
    'anthropic por el asistente' => [['asistente.anthropic.clave' => 'clave-de-prueba'], 'Anthropic'],
    'turnstile' => [['antibots.turnstile.enabled' => true], 'Cloudflare Turnstile'],
    'r2 de marcas' => [['filesystems.disks.r2-brand.endpoint' => 'https://cuenta.r2.cloudflarestorage.com'], 'Cloudflare R2'],
    'r2 de respaldos en el disco s3' => [[
        'backup.backup.destination.disks' => ['local', 's3'],
        'filesystems.disks.s3.endpoint' => 'https://cuenta.r2.cloudflarestorage.com',
    ], 'Cloudflare R2'],
    'r2 de respaldos en un disco con otro nombre' => [[
        'backup.backup.destination.disks' => ['local', 'respaldo-remoto'],
        'filesystems.disks.respaldo-remoto' => ['driver' => 's3', 'endpoint' => 'https://cuenta.r2.cloudflarestorage.com'],
    ], 'Cloudflare R2'],
    'sentry' => [['sentry.dsn' => 'https://clave@o0.ingest.sentry.io/0'], 'Sentry'],
    'recraft' => [['logo.proveedor' => 'recraft'], 'Recraft'],
]);

it('el chat del sitio se declara solo con n8n configurado y la feature asistente-ia encendida', function () {
    serviciosExternosApagados();
    $servicios = app(ServiciosQueRecibenDatos::class);

    config()->set('n8n.url', 'http://n8n:5678');
    expect($servicios->activos())->not->toContain('Chat del sitio (vía n8n)');

    Feature::activate('asistente-ia');
    expect($servicios->activos())->toContain('Chat del sitio (vía n8n)')
        ->and($servicios->activos())->not->toContain('Anthropic');

    config()->set('n8n.url', '');
    expect($servicios->activos())->not->toContain('Chat del sitio (vía n8n)');
});

it('garantía solo sobre el borrador del repo: con todo encendido, cada servicio detectado tiene su fila en resources/legal/borradores/subencargados.md', function () {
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
        ->and($servicios->faltantesEn(borradorDeSubencargados()))->toBe([]);
});

it('un destino de respaldo que no es local ni R2 no está declarado: se reporta por su nombre de disco', function (array $cambios, string $disco) {
    serviciosExternosApagados();
    config()->set($cambios);

    $servicios = app(ServiciosQueRecibenDatos::class);

    expect($servicios->discosNoDeclarados())->toBe([$disco])
        ->and($servicios->activos())->not->toContain('Cloudflare R2')
        ->and($servicios->faltantesEn(borradorDeSubencargados()))->toBe(["Disco no declarado: {$disco}"]);
})->with([
    'aws' => [['backup.backup.destination.disks' => ['s3'], 'filesystems.disks.s3.endpoint' => 'https://s3.us-east-1.amazonaws.com'], 's3'],
    'sin endpoint' => [['backup.backup.destination.disks' => ['s3'], 'filesystems.disks.s3.endpoint' => null], 's3'],
    'host que imita a r2' => [['backup.backup.destination.disks' => ['s3'], 'filesystems.disks.s3.endpoint' => 'https://r2.cloudflarestorage.com.atacante.test'], 's3'],
    'otro nombre y otro driver' => [[
        'backup.backup.destination.disks' => ['local', 'copia-ftp'],
        'filesystems.disks.copia-ftp' => ['driver' => 'ftp', 'host' => 'ftp.ejemplo.test'],
    ], 'copia-ftp'],
    'disco que no existe en filesystems' => [['backup.backup.destination.disks' => ['local', 'fantasma']], 'fantasma'],
    'r2-brand apuntando a otro host' => [['filesystems.disks.r2-brand.endpoint' => 'https://s3.eu-west-1.amazonaws.com'], 'r2-brand'],
]);

it('un respaldo en un disco local con otro nombre no sale del servidor: no se reporta', function () {
    serviciosExternosApagados();
    config()->set('backup.backup.destination.disks', ['local', 'uploads']);

    expect(app(ServiciosQueRecibenDatos::class)->discosNoDeclarados())->toBe([]);
});

it('faltantesEn exige una fila de la tabla, no una mención suelta', function () {
    serviciosExternosApagados();
    config()->set('mail.default', 'resend');

    expect(app(ServiciosQueRecibenDatos::class)->faltantesEn("# Borrador\n\nUsamos Resend, Contabo y Flow.cl."))
        ->toBe(['Contabo', 'Flow.cl', 'Resend']);
});

it('la clase no devuelve ni registra claves ni endpoints, solo nombres de proveedor y de disco', function () {
    Log::spy();
    serviciosExternosApagados();
    config()->set([
        'asistente.anthropic.clave' => 'sk-ant-secreto-de-prueba',
        'filesystems.disks.r2-brand.endpoint' => 'https://cuenta-secreta.r2.cloudflarestorage.com',
        'backup.backup.destination.disks' => ['s3'],
        'filesystems.disks.s3.endpoint' => 'https://endpoint-secreto.amazonaws.com',
        'sentry.dsn' => 'https://dsn-secreto@o0.ingest.sentry.io/0',
    ]);

    $servicios = app(ServiciosQueRecibenDatos::class);
    $todo = json_encode([$servicios->activos(), $servicios->discosNoDeclarados(), $servicios->faltantesEn('')]);

    expect($todo)->not->toContain('secreto')->and($todo)->not->toContain('amazonaws');

    foreach (['emergency', 'alert', 'critical', 'error', 'warning', 'notice', 'info', 'debug', 'log'] as $nivel) {
        Log::shouldNotHaveReceived($nivel);
    }
});

it('legal:verificar-subencargados compara los servicios detectados con la lista vigente, sin escribir nada', function () {
    serviciosExternosApagados();
    config()->set([
        'mail.default' => 'resend',
        'services.resend.key' => 're_clave_secreta',
    ]);

    expect(Artisan::call('legal:verificar-subencargados'))->toBe(1)
        ->and(Artisan::output())->toContain('No hay ninguna versión publicada');

    documentoLegal('subprocessors', cuerpo: "# Lista\n\n| Proveedor |\n|---|\n| **Contabo** |\n| **Flow.cl** |");

    expect(Artisan::call('legal:verificar-subencargados'))->toBe(1);
    $salida = Artisan::output();
    expect($salida)->toContain('Resend')
        ->and($salida)->not->toContain('re_clave_secreta');

    documentoLegal('subprocessors', version: 'v2', aprobado: false, cuerpo: "# Lista\n\n| Proveedor |\n|---|\n| **Contabo** |\n| **Flow.cl** |\n| **Resend** |", publicado: now());

    expect(Artisan::call('legal:verificar-subencargados'))->toBe(0)
        ->and(Artisan::output())->toContain('sin aprobación del abogado')
        ->and(LegalDocument::query()->where('kind', 'subprocessors')->count())->toBe(2);
});
```

Rojo:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh subencargados 1 --rojo '~/bin/carga-segura portal-subencargados-pest -- ~/.local/state/portal-subencargados/pest.sh tests/Feature/Legal/ListaDeSubencargadosTest.php'`

### Cambio

1. `app/Models/LegalDocument.php`: agregar a `TIPOS_DE_MODULO` la entrada
   `'subprocessors' => 'Subencargados del tratamiento de datos'`. No tocar `TIPOS`. Actualizar el docblock de
   `TIPOS_DE_MODULO` para que diga que la lista de subencargados tampoco cierra el registro.
2. `config/legal.php`: agregar `'subprocessors' => 'resources/legal/borradores/subencargados.md'` a `borradores`.
3. `app/Console/Commands/CargarBorradoresLegales.php:22`: `$description` pasa a
   `'Carga como borrador (sin aprobar) la v1 de cada texto de config(\'legal.borradores\') que todavía no tenga versiones'`.
   El docblock de la clase no cambia.
4. `resources/legal/borradores/subencargados.md` (nuevo), con **exactamente** este contenido:

   ```markdown
   > **Borrador — no usar sin revisión de abogado (L19).** Lista de subencargados que anuncia la política de privacidad (§3 y §4). Ningún dato de esta lista está confirmado: país, razón social, transferencia, mecanismo, acuerdo de tratamiento, fecha y estado van marcados entre corchetes hasta que César y el abogado los completen. No se publica como vigente hasta que el abogado la apruebe en el panel.

   # Subencargados del tratamiento de datos

   **Responsable:** `[RAZÓN SOCIAL]`.

   **Alcance.** Esta lista cubre el portal de Hefesto, donde `[RAZÓN SOCIAL]` es responsable del tratamiento. Los subencargados de los sistemas que construimos para nuestros clientes, donde actuamos como encargados, van en el Anexo del contrato de encargo `[PENDIENTE]`.

   **Marco.** La base legal actual es la Ley 19.628. La Ley 21.719, que la modifica, entra en vigencia el 15 de octubre de 2027.

   Estos son los proveedores que tratan datos personales por cuenta nuestra para prestar el servicio del portal, solo para la finalidad indicada. Si cada proveedor aceptó un acuerdo de tratamiento de datos está pendiente de confirmar (columna «Acuerdo»). Cuando un proveedor cambia, publicamos una versión nueva de esta lista; las anteriores siguen disponibles con su número de versión.

   | Proveedor | Razón social | Servicio | Datos que recibe | País | Transferencia internacional | Mecanismo | Acuerdo | Desde | Estado |
   |---|---|---|---|---|---|---|---|---|---|
   | **Contabo** | `[RAZÓN SOCIAL: confirmar]` | Alojamiento de los servidores del portal | Todos los datos que guarda el portal | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | `[ESTADO: confirmar con la configuración de producción]` |
   | **Cloudflare DNS y proxy** | `[RAZÓN SOCIAL: confirmar]` | DNS y certificados del dominio; proxy y cortafuegos web `[CONFIRMAR si el proxy está activo]` | Si el proxy está activo, todo el tráfico entre tu navegador y el portal, incluido el contenido de los formularios; si no, solo las consultas DNS del dominio | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | `[ESTADO: confirmar con la configuración de producción]` |
   | **Cloudflare R2** | `[RAZÓN SOCIAL: confirmar]` | Almacenamiento de las marcas de los clientes y, si se configura, de los respaldos | Archivos de marca y respaldos de la base de datos `[CIFRADO: confirmar en servidor]` | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | `[ESTADO: confirmar con la configuración de producción]` |
   | **Cloudflare Turnstile** | `[RAZÓN SOCIAL: confirmar]` | Comprobación anti-bots de los formularios | Dirección IP, señales del navegador y el resultado de la comprobación. El portal no envía a Turnstile el contenido del formulario; si el proxy está activo, ver la fila «Cloudflare DNS y proxy» | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | `[ESTADO: confirmar con la configuración de producción]` |
   | **Resend** | `[RAZÓN SOCIAL: confirmar]` | Correo transaccional | Nombre, correo y contenido de los mensajes que enviamos | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | `[ESTADO: confirmar con la configuración de producción]` |
   | **Flow.cl** | `[RAZÓN SOCIAL: confirmar]` | Pagos de la suscripción y del Estudio; si es subencargado o responsable independiente está pendiente de revisión legal | Nombre, correo y datos del pago; los datos de la tarjeta los recibe Flow directamente | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | `[ESTADO: confirmar con la configuración de producción]` |
   | **Anthropic** | `[RAZÓN SOCIAL: confirmar]` | Modelo de inteligencia artificial del asistente y de las maquetas | Texto de la pregunta, seudonimizado `[CONFIRMAR: seudonimización activa en el asistente]`; y las imágenes de referencia que subes para una maqueta, reducidas y sin metadatos | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | Solo si usas el asistente o las maquetas. `[ESTADO: confirmar con la configuración de producción]` |
   | **Chat del sitio (vía n8n)** | `[RAZÓN SOCIAL: confirmar]` | Modelo de inteligencia artificial del chat del sitio: el portal envía la pregunta a nuestro n8n y n8n la reenvía a `[PROVEEDOR vía n8n: confirmar]` | La pregunta que escribes y fragmentos de las preguntas frecuentes publicadas | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | Solo si usas el chat. `[ESTADO: confirmar con la configuración de producción]` |
   | **Sentry** | `[RAZÓN SOCIAL: confirmar]` | Reporte de errores del portal | Trazas de error; el portal apaga el envío de datos personales y limpia los eventos antes de enviarlos `[CONFIRMAR: si recibe la IP u otros identificadores, y si es servicio externo o autoalojado]` | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | `[FECHA]` | `[ESTADO: confirmar con la configuración de producción]` |
   | **Recraft** | `[RAZÓN SOCIAL: confirmar]` | Generación de logos | Descripción del rubro y del estilo elegido | `[PAÍS: confirmar]` | `[TRANSFERENCIA: confirmar]` | `[MECANISMO: pendiente abogado; régimen de transferencias de la Ley 21.719, aplicable desde el 15-10-2027]` | `[CONFIRMAR: DPA aceptado por el proveedor]` | — | No activo: se declara antes de encenderlo. `[ESTADO: confirmar con la configuración de producción]` |

   **No figura en la lista** el servicio de contraseñas filtradas (api.pwnedpasswords.com): el servidor le envía solo los primeros 5 caracteres del hash SHA-1 de la contraseña, sin tu correo ni tu dirección IP `[CONFIRMAR con el abogado que eso no es un dato personal]`.

   No vendemos datos personales ni los usamos para entrenar modelos. Para ejercer tus derechos, escribe al contacto de privacidad que indica la política de privacidad.
   ```

5. `app/Support/Legal/ServiciosQueRecibenDatos.php` (nuevo), `final class`, sin estado (Octane):
   - `activos(): list<string>` devuelve **solo nombres de proveedor**, en este orden y con las condiciones de la
     tabla del diagnóstico: `Contabo`, `Flow.cl`, `Resend`, `Anthropic`, `Chat del sitio (vía n8n)`,
     `Cloudflare Turnstile`, `Cloudflare R2`, `Sentry`, `Recraft`. Ningún nombre se repite. `Cloudflare R2` entra si
     `r2-brand` o algún disco de respaldo resuelve a un endpoint con host R2. El chat usa
     `Laravel\Pennant\Feature::active('asistente-ia')` y `filled(config('n8n.url'))`.
   - `discosNoDeclarados(): list<string>` recorre `r2-brand` (si su `endpoint` no está vacío) y **cada** nombre de
     `backup.backup.destination.disks`, en ese orden y sin repetir. Resuelve `filesystems.disks.<nombre>`:
     inexistente → no declarado; `driver === 'local'` → declarado (no sale del servidor); `driver === 's3'` con
     `endpoint` cuyo **host** (`parse_url(..., PHP_URL_HOST)`, en minúsculas) termina en `.r2.cloudflarestorage.com`
     → declarado (Cloudflare R2); cualquier otro caso (otro driver, endpoint nulo, vacío u otro host) → no declarado.
     Devuelve los **nombres de disco**, nunca el endpoint.
   - `faltantesEn(string $markdown): list<string>` devuelve los nombres de `activos()` que no tienen una **fila**
     cuya primera celda empiece con `**<nombre>**` (regex `'/^\|\s*\*\*'.preg_quote($nombre, '/').'\*\*/mu'`),
     seguidos de `"Disco no declarado: {$disco}"` por cada disco de `discosNoDeclarados()`.
   - No registra nada en el log ni devuelve claves, endpoints ni ningún otro valor de configuración.
6. `app/Console/Commands/VerificarSubencargados.php` (nuevo), firma `legal:verificar-subencargados`, descripción
   `'Compara los servicios que la configuración detecta con la lista de subencargados vigente (solo lectura)'`.
   `handle(TextosLegales $textos, ServiciosQueRecibenDatos $servicios): int`:
   - sin vigente de `subprocessors`: imprime `No hay ninguna versión publicada de la lista de subencargados.` y
     devuelve `1`;
   - si la vigente no está aprobada, imprime una advertencia que contenga `sin aprobación del abogado` (no cambia el
     código de salida);
   - `faltantesEn($vigente->body_md)` vacío → imprime que la lista cubre todos los servicios detectados y devuelve
     `0`; si no, imprime cada faltante (solo el nombre) y devuelve `1`.
   - No escribe en la base, no alerta, no se programa en el scheduler. Su docblock dice que la garantía es sobre la
     configuración del proceso que lo corre (correrlo en producción) y que no reemplaza la revisión del abogado.
7. `tests/Feature/Legal/TextosLegalesTest.php:242`: cambiar **solo** la lista esperada a
   `['logo_notice', 'mockup_notice', 'privacy', 'subprocessors', 'tos']`.

Verificación (cada una por `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh subencargados 1 '<comando>'`):
- `~/bin/carga-segura portal-subencargados-pest -- ~/.local/state/portal-subencargados/pest.sh tests/Feature/Legal/ListaDeSubencargadosTest.php` → 0.
- `~/bin/carga-segura portal-subencargados-pest -- ~/.local/state/portal-subencargados/pest.sh tests/Feature/Legal` → 0.

## Tarea 2: página `/legal/subencargados`, sitemap, pie, vista sin promesa falsa y enlace desde la política

### Test de aceptación (archivo nuevo `tests/Feature/Legal/PaginaDeSubencargadosTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Support\Legal\TextosLegales;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

uses(RefreshDatabase::class);

it('las rutas son /legal/subencargados y /legal/subencargados/vN, solo en español', function () {
    expect(route('sitio.legal.subencargados', [], false))->toBe('/legal/subencargados')
        ->and(route('sitio.legal.subencargados.version', 'v1', false))->toBe('/legal/subencargados/v1')
        ->and(app('router')->getRoutes()->hasNamedRoute('sitio.en.legal.subencargados'))->toBeFalse();
});

it('muestra la versión vigente con su título y deja consultables las anteriores', function () {
    documentoLegal('subprocessors', cuerpo: "# Lista\n\nprimera versión de la lista", publicado: now()->subDays(2));
    documentoLegal('subprocessors', version: 'v2', cuerpo: "# Lista\n\nsegunda versión de la lista", publicado: now()->subDay());

    $this->get(route('sitio.legal.subencargados'))->assertOk()
        ->assertSee('Subencargados del tratamiento de datos')
        ->assertSee('Versión v2')
        ->assertSee('segunda versión de la lista')
        ->assertDontSee('primera versión de la lista');

    $this->get(route('sitio.legal.subencargados.version', 'v1'))->assertOk()->assertSee('primera versión de la lista');
    $this->get(route('sitio.legal.subencargados.version', 'v9'))->assertNotFound();
    $this->get('/legal/subencargados/1')->assertNotFound();
});

it('sin ninguna versión publicada responde 200, dice que está en revisión, no se indexa y no habla del registro', function () {
    $html = (string) $this->get(route('sitio.legal.subencargados'))->assertOk()
        ->assertSee('revisión legal')
        ->assertDontSee('antes de abrir el registro')
        ->getContent();

    expect($html)->toContain('name="robots" content="noindex');
});

it('fuera de producción el borrador se ve con el aviso grande y noindex, sin decir que cierra el registro', function () {
    documentoLegal('subprocessors', aprobado: false, cuerpo: "# Lista\n\nTexto del borrador de la lista.");

    $html = (string) $this->get(route('sitio.legal.subencargados'))->assertOk()
        ->assertSee('BORRADOR')
        ->assertSee('Texto del borrador de la lista.')
        ->assertDontSee('El registro público permanece cerrado')
        ->getContent();

    expect($html)->toContain('name="robots" content="noindex');
});

it('en producción un borrador sin versión aprobada anterior NO se publica y no promete abrir el registro', function () {
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('subprocessors', aprobado: false, cuerpo: "# Lista\n\nBorrador con nota interna.");

    $this->get(route('sitio.legal.subencargados'))->assertOk()
        ->assertSee('revisión legal')
        ->assertDontSee('nota interna')
        ->assertDontSee('antes de abrir el registro')
        ->assertDontSee('El registro público permanece cerrado');
});

it('en producción, con una v2 en borrador, la página sigue mostrando la última versión aprobada', function () {
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('subprocessors', cuerpo: "# Lista\n\nlista aprobada v1", publicado: now()->subDays(2));
    documentoLegal('subprocessors', version: 'v2', aprobado: false, cuerpo: "# Lista\n\nborrador v2 con nota interna", publicado: now()->subDay());

    $this->get(route('sitio.legal.subencargados'))->assertOk()
        ->assertSee('Versión v1')
        ->assertSee('lista aprobada v1')
        ->assertDontSee('nota interna')
        ->assertDontSee('BORRADOR');
});

it('ultimaAprobada devuelve la publicada y aprobada más reciente, o null', function () {
    $textos = app(TextosLegales::class);
    expect($textos->ultimaAprobada('subprocessors'))->toBeNull();

    documentoLegal('subprocessors', aprobado: false, publicado: now()->subDays(3));
    expect($textos->ultimaAprobada('subprocessors'))->toBeNull();

    documentoLegal('subprocessors', version: 'v2', publicado: now()->subDays(2));
    documentoLegal('subprocessors', version: 'v3', aprobado: false, publicado: now()->subDay());
    documentoLegal('subprocessors', version: 'v4', publicado: now()->addDay());

    expect($textos->ultimaAprobada('subprocessors')?->version)->toBe('v2');
});

it('términos y privacidad siguen diciendo que cierran el registro', function () {
    documentoLegal('tos', aprobado: false);

    $this->get(route('sitio.legal.terminos'))->assertOk()->assertSee('El registro público permanece cerrado');
});

it('el texto aprobado se convierte con el mismo markdown seguro: la tabla sale y el HTML crudo y los enlaces javascript no', function () {
    documentoLegal('subprocessors', cuerpo: "# Lista\n\n| Proveedor | País |\n|---|---|\n| **Resend** | `[PAÍS: confirmar]` |\n\n<script>alert(1)</script>\n\n[x](javascript:alert(1))\n\n<img src=x onerror=alert(1)>");

    $html = (string) $this->get(route('sitio.legal.subencargados'))->assertOk()->getContent();

    expect($html)->toContain('<table>')
        ->and($html)->toContain('<strong>Resend</strong>')
        ->and($html)->not->toContain('<script>alert(1)</script>')
        ->and($html)->not->toContain('javascript:')
        ->and($html)->not->toContain('<img src=x')
        ->and($html)->toContain('&lt;img src=x onerror=alert(1)&gt;')
        ->and($html)->not->toContain('BORRADOR');
});

it('el sitemap incluye /legal/subencargados solo cuando hay una versión aprobada', function () {
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('sitio.dominios_indexables', ['sistema.ejemplo.cl']);

    Cache::flush();
    $this->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()
        ->assertDontSee('/legal/subencargados', false);

    documentoLegal('subprocessors', aprobado: false);
    Cache::flush();
    $this->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()
        ->assertDontSee('/legal/subencargados', false);

    documentoLegal('subprocessors', version: 'v2', publicado: now());
    Cache::flush();
    $this->get('https://sistema.ejemplo.cl/sitemap.xml')->assertOk()
        ->assertSee('<loc>https://sistema.ejemplo.cl/legal/subencargados</loc>', false);
});

it('el pie enlaza a la página de subencargados, en español y en inglés', function () {
    $es = (string) $this->get(route('sitio.portada'))->assertOk()->getContent();
    $en = (string) $this->get(route('sitio.en.portada'))->assertOk()->getContent();

    expect($es)->toMatch('#<a href="/legal/subencargados" hreflang="es">Subencargados</a>#u')
        ->and($en)->toMatch('#<a href="/legal/subencargados" hreflang="es">Subprocessors \(in Spanish\)</a>#u');
});

it('la política de privacidad anuncia la página sin afirmar que ya publica país y mecanismo', function () {
    $politica = (string) file_get_contents(base_path('resources/legal/borradores/politica-privacidad.md'));

    expect($politica)->toContain('se publicará en [/legal/subencargados](/legal/subencargados) cuando el abogado la apruebe')
        ->and($politica)->not->toContain('subencargados.md')
        ->and($politica)->not->toContain('La lista vigente')
        ->and($politica)->toContain('**Cloudflare Turnstile**')
        ->and($politica)->toContain('[PROVEEDOR vía n8n: confirmar]')
        ->and($politica)->toContain('[CIFRADO: confirmar en servidor]')
        ->and($politica)->toContain('[CONFIRMAR si el proxy está activo]')
        ->and($politica)->not->toContain('R2 para respaldos cifrados')
        ->and($politica)->toMatch('/\*\*Anthropic, PBC\*\*[^\n]*imagen/u')
        ->and($politica)->toContain('entra en vigencia el **15 de octubre de 2027**')
        ->and($politica)->not->toMatch('/vigente desde 2026/u')
        ->and($politica)->toContain('Borrador');
});

it('decisiones pendientes ya no remite a un subencargados.md suelto ni ata la obligación a la 21.719 como vigente', function () {
    $doc = (string) file_get_contents(base_path('docs/decisiones-pendientes.md'));

    expect($doc)->not->toContain('`subencargados.md`')
        ->and($doc)->toContain('/legal/subencargados')
        ->and($doc)->toContain('Ley 19.628');
});
```

Rojo:
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh subencargados 2 --rojo '~/bin/carga-segura portal-subencargados-pest -- ~/.local/state/portal-subencargados/pest.sh tests/Feature/Legal/PaginaDeSubencargadosTest.php'`

### Cambio

1. `app/Support/Legal/TextosLegales.php`: método nuevo `ultimaAprobada(string $kind): ?LegalDocument`, la publicada
   (`publicados()`) **y** aprobada (`whereNotNull('approved_by_lawyer_at')`) más reciente, con el mismo orden que
   `vigente()` (`:22-30`). No cambia ningún método existente.
2. `app/Http/Controllers/Sitio/LegalController.php`:
   - `subencargados()`: toma `$vigente = $this->textos->vigente('subprocessors')`. Si `app()->isProduction()` y la
     vigente es nula o no está aprobada, usa `$this->textos->ultimaAprobada('subprocessors') ?? $vigente`. Si no,
     `$vigente`. Llama a `pagina('subprocessors', $documento)`;
   - `subencargadosVersion(string $version)`: igual que `privacidadVersion()` con el tipo `subprocessors`;
   - en `pagina()` (`:57-62`): el título sale de `LegalDocument::tiposConocidos()[$kind]`, no de `TIPOS` (`:58`), y
     se pasa a la vista `'cierraRegistro' => array_key_exists($kind, LegalDocument::TIPOS)`;
   - actualizar el docblock de la clase (`:13-23`): términos, privacidad y subencargados; y que la lista de
     subencargados, en producción, muestra la última versión aprobada mientras la vigente esté en revisión.
   - Términos y privacidad no cambian de comportamiento.
3. `resources/views/sitio/legal.blade.php`:
   - `:29`: la frase `El registro público permanece cerrado hasta su aprobación.` solo se muestra
     `@if ($cierraRegistro)`; el resto del párrafo (`Este texto todavía no está aprobado por un abogado y no rige.`)
     queda siempre.
   - `:39-42`: con `$cierraRegistro`, el texto actual sin cambios; sin él:
     `Este documento está en revisión legal y se publicará aquí, con su versión y fecha, cuando el abogado lo apruebe.`
   - Actualizar el comentario de cabecera (`:1-5`): términos, privacidad y subencargados.
4. `routes/sitio.php`, dentro del grupo en español, después de `:51` (antes del `});` de `:52`):
   - `Route::get('/legal/subencargados', [LegalController::class, 'subencargados'])->name('sitio.legal.subencargados');`
   - `Route::get('/legal/subencargados/{version}', [LegalController::class, 'subencargadosVersion'])->where('version', 'v[0-9]{1,4}')->name('sitio.legal.subencargados.version');`
   - Nada en el grupo inglés.
5. `app/Providers/AppServiceProvider.php`, después del `Sitemap::agregar(...)` de `:196-209`, un segundo
   `Sitemap::agregar` con un closure que devuelve
   `[new UrlDelSitemap('/legal/subencargados', changefreq: 'monthly', priority: 0.3)]` solo si
   `app(TextosLegales::class)->ultimaAprobada('subprocessors') !== null`, y `[]` si no. Comentario de una línea:
   una página que en producción solo dice «en revisión» no se ofrece a los buscadores. (La caché del sitemap puede
   tardar en reflejar la aprobación; es aceptable.)
6. `resources/views/components/sitio/pie.blade.php`, después de `:44`, una línea igual a la de privacidad:
   `<li><a href="{{ route('sitio.legal.subencargados', [], false) }}" hreflang="es">{{ __('sitio.pie.subencargados') }}{{ $enEspanol }}</a></li>`
7. `lang/es/sitio.php`, en `pie`, después de `'privacidad'` (`:446`): `'subencargados' => 'Subencargados',`.
   `lang/en/sitio.php`, después de `'privacidad'` (`:446`): `'subencargados' => 'Subprocessors',`.
   **Ninguna otra línea** de esos dos archivos cambia (`pie.ley` y los demás textos de la 21.719 son del carril
   `textos-sin-fecha-21719`).
8. `resources/legal/borradores/politica-privacidad.md`, reemplazos de **líneas completas** (nada más del archivo
   cambia):
   - `:40` completa →
     `No vendemos datos. Los compartimos con proveedores que nos prestan servicios. **La lista de subencargados, con la razón social, el país y el mecanismo de transferencia de cada proveedor, se publicará en [/legal/subencargados](/legal/subencargados) cuando el abogado la apruebe**; en resumen, para esta política:`
   - `:42` completa →
     `- **Cloudflare, Inc.** (DNS, certificados y posible proxy/WAF \`[CONFIRMAR si el proxy está activo]\`; y R2 para las marcas y los respaldos \`[CIFRADO: confirmar en servidor]\`).`
   - Después de `:42`, una línea nueva:
     `- **Cloudflare Turnstile** (comprobación anti-bots de los formularios; recibe tu dirección IP y señales del navegador; el portal no le envía el contenido del formulario).`
   - `:44` completa →
     `- **Flow.cl** (pagos de la suscripción y del Estudio; país \`[PAÍS: confirmar]\`). Si es subencargado o responsable independiente está en revisión legal (ver [/legal/subencargados](/legal/subencargados)).`
   - `:45` completa →
     `- **Anthropic, PBC** (solo si usas el asistente o las maquetas con IA; país \`[PAÍS: confirmar]\`; el texto va seudonimizado y, en las maquetas, recibe la imagen de referencia que subes, reducida y sin metadatos).`
   - Después de la línea de Anthropic, una línea nueva:
     `- **Chat del sitio** (solo si lo usas): tu pregunta pasa por nuestro n8n hacia un proveedor de inteligencia artificial \`[PROVEEDOR vía n8n: confirmar]\`.`
   - Esto cambia solo el borrador del repo. Una política ya cargada en la base no cambia: publicar la v2 en
     producción es un paso de César en el panel, fuera de este plan.
9. `docs/decisiones-pendientes.md`:
   - `:128-129`: `Falta la revisión del abogado (L17, L19) y sumar a Anthropic-maquetas en \`subencargados.md\` y en la`
     / `política de privacidad (L4, L10).` →
     `Falta la revisión del abogado (L17, L19). Anthropic-maquetas ya figura en el borrador de la lista de`
     / `subencargados (\`resources/legal/borradores/subencargados.md\`, página \`/legal/subencargados\`) y en el de la política de privacidad (L4, L10).`
   - `:274`: `entrar en \`subencargados.md\` y en la política de privacidad, Ley 21.719).` →
     `entrar en la lista de subencargados, \`/legal/subencargados\`, y en la política de privacidad; Ley 19.628 hoy y Ley 21.719 desde el 15-10-2027).`
     Mantener la línea anterior (`:273`) tal cual.
10. `tests/Feature/Sitio/SitioStudioTest.php:63`: agregar `'/legal/subencargados'` al final del dataset
   (`..., '/legal/terminos', '/legal/privacidad', '/legal/subencargados']`). Nada más de ese archivo cambia.

Verificación (cada una por `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh subencargados 2 '<comando>'`):
- `~/bin/carga-segura portal-subencargados-pest -- ~/.local/state/portal-subencargados/pest.sh tests/Feature/Legal/PaginaDeSubencargadosTest.php` → 0.
- `~/bin/carga-segura portal-subencargados-pest -- ~/.local/state/portal-subencargados/pest.sh tests/Feature/Legal tests/Feature/Sitio tests/Feature/ApiPublica/LegalTest.php tests/Feature/Auth/RegistroTest.php` → 0.

## Verificación final

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Por `bash $S/verificar.sh subencargados final '<comando>'`
(ruta absoluta: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh subencargados final '<comando>'`):
- `~/bin/carga-segura portal-subencargados-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y
  sin baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-subencargados-pest -- ~/.local/state/portal-subencargados/pest.sh tests/Feature/Legal tests/Feature/Sitio tests/Feature/ApiPublica tests/Feature/Maquetas tests/Feature/Auth/RegistroTest.php` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- Llenar los marcadores (`[RAZÓN SOCIAL]`, `[RAZÓN SOCIAL: confirmar]`, `[PAÍS: confirmar]`,
  `[TRANSFERENCIA: confirmar]`, `[MECANISMO: pendiente abogado; …]`, `[CONFIRMAR: DPA aceptado por el proveedor]`,
  `[ESTADO: confirmar con la configuración de producción]`, `[CIFRADO: confirmar en servidor]`,
  `[CONFIRMAR si el proxy está activo]`, `[PROVEEDOR vía n8n: confirmar]`, `[FECHA]`, `[PENDIENTE]`): datos de César
  y del abogado. Bloquean publicar el texto como vigente, no bloquean construir.
- Aprobar la lista o publicar la v2 de la política en producción: lo hace César en el panel (L19).
- Comprobar en el servidor si `BACKUP_ARCHIVE_PASSWORD` está fijada (cifrado de respaldos) y si el proxy de
  Cloudflare está activo: tarea de César en producción; este plan no lee `.env` ni el servidor.
- Textos que presentan la Ley 21.719 como vigente en `lang/es/sitio.php` (`:156`, `:293`, `:295`, `:443`, incluida
  `sitio.pie.ley`) y sus pares en `lang/en/sitio.php`: los corrige el carril **`textos-sin-fecha-21719`**. No se
  duplican aquí; este plan solo agrega la clave `pie.subencargados`.
- Países y razones sociales que ya traía la política en las líneas que este plan no reescribe (`:41` Contabo GmbH,
  `:43` Resend EE. UU.) y la sección 4 (`:50`): quedan para la revisión del abogado; la lista de subencargados pasa a
  ser la fuente.
- Fallback a la última versión aprobada para términos y privacidad: solo se aplica a subencargados.
- Exponer la lista en la API pública (`DocumentosLegalesPublicos::SLUGS`) para el sitio Astro: va con el corte a
  Astro (paso 2 de la spec Studio → Astro).
- Programar `legal:verificar-subencargados` o alertar con él: mejora posterior, si César la pide.
- El Anexo de subencargados del contrato de encargo (sistemas de clientes): documento aparte, `[PENDIENTE]`.
- Versión en inglés de la lista: decidido que no.
- Passkey del Dueño: carril aparte en hefesto-scaffold.

## Crítica externa del plan

Zona sensible (datos personales y textos legales): criticado por un subagente Opus de solo lectura el 1-dic (18 objeciones, 6 altas), todas incorporadas en esta versión. DeepSeek sin saldo; Gemini aún no integrado como crítico de planes. Sellado con ARQ_CRITICA_PLAN=0 por eso.

PLAN_LISTO
