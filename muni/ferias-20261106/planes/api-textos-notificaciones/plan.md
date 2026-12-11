# Plan: textos del formulario y plantillas de correo configurables por feria, con versión (API Laravel)

Slug: `api-textos-notificaciones`. Repo: API Laravel de ferias (`muni-graneros`, Municipalidad de Graneros).
Laravel 13 / PHP 8.5 / Pest 4 / PHPStan nivel 8 / Pint.

## Instrucciones al constructor (obligatorias)

- Base: `/home/cesar/Dev/muni/.worktrees/api-integracion-20261106` (rama `feature/claude-api-integracion-20261106`).
  Antes de tocar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git branch --show-current`,
  `git worktree list`. Si hay marcador ajeno o el árbol no está limpio, trabaja en un worktree propio:
  `git -C /home/cesar/Dev/muni/.worktrees/api-integracion-20261106 worktree add /home/cesar/Dev/muni/.worktrees/api-textos-notificaciones-20261106 -b feature/minimax-api-textos-notificaciones feature/claude-api-integracion-20261106`
  y re-sella el plan ahí (el estado del arquitecto se indexa por la ruta del repo). Luego `sesion tomar . "api-textos-notificaciones"`.
- Registra CADA verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-textos-notificaciones <N|final> [--rojo] '<cmd>'`.
  Primero el rojo (`--rojo`) con el test nuevo, después el verde.
- Tests: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh textos <rutas>` (PHP 8.5 dentro
  del contenedor; el `php` del host es 8.4 y NO sirve). En los comandos de abajo `TA` abrevia
  `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh textos`: escríbelo completo.
- PHPStan (contenedor PHP 8.5):
  `docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -w /var/www/html --entrypoint php ferias-api-graneros-app:latest -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G`
- Pint: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh textos --pint`.
- Commits: uno por tarea, `git add <rutas nuevas exactas>` y `git commit --only -- <rutas>`; mensaje en español,
  convencional (`feat(ferias): …`, `test(ferias): …`, `security(ferias): …`), **sin ninguna atribución a IA**.
- No agregues dependencias Composer/npm. No toques `.env` (solo `.env.example`, comentado). No toques la skill ni el arnés.
- Los tests marcados «no modificar sin el arquitecto» que este plan autoriza a modificar son SOLO:
  `tests/Feature/Ferias/RutasEstrictasTest.php` (Tarea 4, lista de rutas). Ningún otro.
- Mensajes al usuario en español con el texto EXACTO de este plan.

## Diagnóstico

Cómo se envían hoy los correos (leído en el código):

- Todos son `MailMessage` en Markdown sobre la plantilla institucional de `laravel-muni-shared`
  (`vendor/muni-graneros/laravel-muni-shared/src/Correo/PlantillaInstitucional.php:19`, vista
  `resources/views/notifications/email.blade.php:36-38` imprime cada línea con `{{ $line }}` → **escapado HTML de Blade**;
  el Markdown lo neutraliza `App\Ferias\TextoSeguro::paraCorreo` en `app/Ferias/TextoSeguro.php:59-68`).
- Los cuatro correos que se vuelven configurables (evento → clase):
  - `confirmar_inscripcion` → `app/Notifications/ConfirmarInscripcion.php:48-59` (asunto «Confirma tu inscripción — …»,
    botón y vencimiento 48 h). Hoy recibe el NOMBRE de la feria, no su id (`:43-46`); se crea en
    `app/Http/Controllers/Ferias/InscripcionController.php:282-285`. Es la prueba del doble opt-in: **no lleva nada que
    escribió la persona** (`ConfirmarInscripcion.php:19-24`).
  - `inscripcion_confirmada` → `app/Notifications/InscripcionRecibida.php:37-67` (número, comprobante PDF adjunto).
    Tampoco lleva el nombre de la persona (`:19-25`).
  - `puesto_asignado` → `app/Notifications/PuestoAsignado.php:45-87` (puestos, total, pago, voucher adjunto, folio en el
    asunto `:102-115`).
  - `recordatorio` → `app/Notifications/RecordatorioFeria.php:175-209` (aviso «la feria es mañana»; líneas legales fijas de
    contacto y baja `:207-208`). **No existe un «recordatorio de pago» separado**: el evento pedido se mapea a este
    correo. Su envío sigue gobernado por la puerta legal `config/ferias.php:229-235` (`versiones_aprobadas` vacía); este
    plan NO la toca.
  - Los datos del correo se leen en el worker (`app/Notifications/NotificacionConVoucher.php:302` `datos()` →
    `App\Ferias\Voucher\DatosVoucher` `app/Ferias/Voucher/DatosVoucher.php:56-70,89-116`: `feria`, `fechas`, `nombre`,
    `puestos[{sector,numero,monto}]`, `total`). El RUT solo existe como `rutParcial` y nunca entra a un correo.
- Espejo y catálogo: el espejo es `inscripciones_publicas/{feriaId}` (`app/Ferias/Firebase/FirestoreRest.php:360-363`);
  el catálogo `GET /api/v1/ferias` (`app/Http/Controllers/Ferias/CatalogoController.php:17-65`) proyecta con la allowlist
  `app/Ferias/ProyeccionFeriaPublica.php:49-81`. Las escrituras de Firestore pasan por `FirestoreRest::commit()`
  (`:1787-1801`) con la lista cerrada `COLECCIONES` (`:247-257`) y `escrituraDe()` (`:1972-2035`).
- **Hallazgo que decide el diseño:** las Rules del front exigen `keys().hasOnly([...])` sobre el espejo
  (`/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106/app/firestore.rules:1444-1462`). Si la API agregara un campo
  `textos` al documento del espejo, la siguiente escritura del panel con `merge:true`
  (`app/src/components/GestionFerias.jsx:744-758` y `:958`) arrastraría ese campo y **fallaría por permisos** (el panel ya no
  podría abrir/cerrar inscripciones); y `Inscritos.jsx:362` hace `setDoc` sin merge y **borraría** los textos. Por eso los
  textos se publican en el documento hermano `inscripciones_publicas_textos/{feriaId}` (misma familia del espejo, fuera
  del `hasOnly`, sin regla de cliente → denegado por defecto), y la fuente versionada vive en MariaDB.
- Autorización: el intercambio Firebase→Sanctum arma las abilities en
  `app/Http/Controllers/Auth/ApiAuthenticationController.php:92-102` (`ferias:read`, `ferias:notify` por
  `config('ferias.roles_notificar_asignacion')` `config/ferias.php:33-36`). La ruta Sanctum existente re-lee el directorio
  en cada petición (`InscripcionController.php:388-414`) porque el token vive 8 h: se sigue el mismo patrón.
  `UsuarioOperativo::puede()` (`app/Ferias/UsuarioOperativo.php:96-99`) exige `activo === true` y rol en lista.
- Rutas: `routes/ferias.php` (toda ruta lleva `throttle:ferias-publico` primero y el `where` de `feriaId`);
  `tests/Feature/Ferias/RutasEstrictasTest.php:12-51` fija la lista exacta de rutas `api/v1`.
- `.env.example` documenta los roles en comentarios (`.env.example:238,257`); `tests/Feature/EnvExampleCompletoTest.php`
  exige documentar toda `env()` nueva.
- Consentimiento: el texto legal y su versión viven en código (`app/Ferias/AvisoPrivacidad.php`); se mantiene así y se
  rechaza explícitamente cualquier intento de editarlo por la API.

Decisiones (para el arquitecto jefe):
1. Fuente de verdad versionada en MariaDB (dos tablas inmutables, sin PII). La versión vigente = la de número mayor.
2. Textos del formulario: además se publican en Firestore `inscripciones_publicas_textos/{feriaId}` (vigente) en la misma
   operación (si Firestore falla, se revierte la fila). El catálogo los expone leyendo MariaDB (una sola consulta por
   página, sin lecturas extra de Firestore).
3. La plantilla personalizada reemplaza SOLO asunto y párrafos de introducción. Quedan fijos en código: saludo, botón de
   confirmación y vencimiento, número de inscripción, lista de puestos/total/pago, adjuntos, folio y líneas legales.
4. Variables por evento (lista blanca, minimización Ley 21.719): `confirmar_inscripcion` {feria},{enlace};
   `inscripcion_confirmada` {feria},{fecha}; `puesto_asignado` y `recordatorio` {nombre},{feria},{fecha},{sector},{puesto},{monto}.
   `{nombre}` NO se permite en los dos primeros porque hoy esos correos no lo llevan a propósito (correo sin confirmar).
   Cualquier variable con «rut» se rechaza con mensaje propio.
5. Si no hay plantilla, o la base no responde, sale la plantilla institucional actual, idéntica a hoy.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son cuatro correos con un paso común «si hay plantilla, aplicarla;
  si no, el texto actual»: un método `aplicarA()` en un objeto de valor basta, y un Template Method o Strategy agregaría
  jerarquía sin un cuarto caso de variación real.

## Tarea 1 — Núcleo puro: eventos, plantilla y reglas de textos

Archivos nuevos:
- `app/Ferias/Contenido/EventoDeCorreo.php`
- `app/Ferias/Contenido/PlantillaDeCorreo.php`
- `app/Ferias/Contenido/TextosDeFormulario.php`
- `tests/Unit/Ferias/PlantillaDeCorreoTest.php`

Contratos exactos:

```php
namespace App\Ferias\Contenido;

enum EventoDeCorreo: string
{
    case ConfirmarInscripcion = 'confirmar_inscripcion';
    case InscripcionConfirmada = 'inscripcion_confirmada';
    case PuestoAsignado = 'puesto_asignado';
    case Recordatorio = 'recordatorio';

    /** @return list<string> nombres SIN llaves, en este orden */
    public function variables(): array;
    // ConfirmarInscripcion => ['feria', 'enlace']
    // InscripcionConfirmada => ['feria', 'fecha']
    // PuestoAsignado, Recordatorio => ['nombre', 'feria', 'fecha', 'sector', 'puesto', 'monto']

    /** @return array<string, string> valores FICTICIOS de vista previa, solo las claves de variables() */
    public function ejemplo(): array;
    // nombre 'Carlos Ejemplo', feria 'Feria de Primavera', fecha '7 de diciembre de 2026',
    // sector 'Sector A', puesto '12', monto '$ 12.000', enlace 'https://ferias.ejemplo.cl/confirmar'

    /** Alternancia para el where de la ruta: 'confirmar_inscripcion|inscripcion_confirmada|puesto_asignado|recordatorio' */
    public static function patronDeRuta(): string;
}

final readonly class PlantillaDeCorreo
{
    public const MAX_ASUNTO = 150;
    public const MAX_CUERPO = 3000;
    public const MAX_LINEAS = 30;

    public function __construct(public string $asunto, public string $cuerpo, public int $version) {}

    /** @return list<string> mensajes en español; [] = válida */
    public static function errores(EventoDeCorreo $evento, string $asunto, string $cuerpo): array;

    /** @param array<string, string> $valores  nombre de variable (sin llaves) => valor crudo */
    public function asuntoCon(array $valores): string;

    /** @param array<string, string> $valores @return list<string> líneas ya escapadas para Markdown */
    public function lineasCon(array $valores): array;

    /** Pone el asunto y agrega las líneas (intro) al correo. @param array<string, string> $valores */
    public function aplicarA(MailMessage $correo, array $valores): MailMessage;

    /**
     * sector/puesto/monto desde los datos del voucher: sectores únicos unidos por ', ', números unidos por ', ',
     * monto '$ 12.000' (number_format 0, ',', '.') o 'por confirmar' si total es null.
     * @return array{sector: string, puesto: string, monto: string}
     */
    public static function valoresDePuestos(DatosVoucher $datos): array;
}
```

Reglas de `errores()` (en este orden, cada mensaje una sola vez):
1. Normaliza `\r\n` y `\r` a `\n` en el cuerpo antes de medir.
2. `trim($asunto) === ''` → `El asunto es obligatorio.`
3. `mb_strlen($asunto) > 150` → `El asunto admite hasta 150 caracteres.`
4. asunto con `[\x00-\x1F\x7F]` → `El asunto no puede tener saltos de línea ni caracteres de control.`
5. `trim($cuerpo) === ''` → `El cuerpo es obligatorio.`
6. `mb_strlen($cuerpo) > 3000` → `El cuerpo admite hasta 3000 caracteres.`
7. más de 30 líneas → `El cuerpo admite hasta 30 líneas.`
8. cuerpo con `[\x00-\x09\x0B-\x1F\x7F]` → `El cuerpo no puede tener caracteres de control.`
9. Variables: `preg_match_all('/\{([^{}\s]{1,40})\}/u', $asunto."\n".$cuerpo)`. Por nombre único, en orden de aparición:
   si `str_contains(mb_strtolower($nombre), 'rut')` → `La variable {rut} no está permitida: el RUT no viaja por correo.`
   (un solo mensaje aunque haya varias); si no está en `$evento->variables()` →
   `La variable {<nombre>} no está permitida en este correo. Usa: {a}, {b}.` (lista de `variables()` con llaves, unidas por `, `).

Sustitución (`asuntoCon` / `lineasCon`): **una sola pasada** con `strtr($texto, ['{clave}' => valor, …])` (un valor que
contenga `{feria}` NO se vuelve a sustituir). Cada valor se limpia antes con `preg_replace('/[\x00-\x1F\x7F]/u', '', $v)`.
`asuntoCon`: tras sustituir, quita control, `trim`, `mb_substr(…, 0, 200)`; NO aplica `TextoSeguro` (el asunto no es Markdown).
`lineasCon`: normaliza saltos, parte por `\n`, `rtrim`, descarta vacías, y a CADA línea ya sustituida le aplica
`TextoSeguro::paraCorreo()` (escapa también el texto literal de la plantilla: un admin no puede meter enlaces Markdown).
El HTML lo escapa Blade (`{{ $line }}`).

`TextosDeFormulario`:

```php
final class TextosDeFormulario
{
    /** @return array<string, list<string>> reglas de Validator */
    public static function reglas(): array;
    // 'descripcion'   => ['nullable', 'string', 'max:2000', 'not_regex:/[\x00-\x09\x0B-\x1F\x7F]/u'],
    // 'requisitos'    => ['sometimes', 'array', 'max:20'],
    // 'requisitos.*'  => ['string', 'min:1', 'max:200', 'not_regex:/[\x00-\x1F\x7F]/u'],
    // 'fechasEvento'  => ['nullable', 'string', 'max:300', 'not_regex:/[\x00-\x1F\x7F]/u'],
    // 'consentimiento', 'textoConsentimiento', 'avisoPrivacidad' => ['prohibited'],

    /** @return array<string, string> */
    public static function mensajes(): array;
    // 'consentimiento.prohibited', 'textoConsentimiento.prohibited', 'avisoPrivacidad.prohibited' =>
    //   'El texto de consentimiento no es editable: lo fija la versión del aviso de privacidad.'
    // 'descripcion.max' => 'La descripción admite hasta 2000 caracteres.'
    // 'requisitos.max' => 'Se admiten hasta 20 requisitos.'
    // 'requisitos.*.max' => 'Cada requisito admite hasta 200 caracteres.'
    // 'fechasEvento.max' => 'Las fechas del evento admiten hasta 300 caracteres.'
    // '*.not_regex' y 'requisitos.*.not_regex' => 'El texto no puede tener caracteres de control.'

    /**
     * Normaliza ANTES de validar: \r\n y \r → \n en descripcion; trim en los tres; '' → null; requisitos vacíos fuera.
     * Conserva las claves prohibidas tal cual (para que la validación las rechace).
     * @param array<string, mixed> $datos
     * @return array<string, mixed>
     */
    public static function normalizar(array $datos): array;
}
```

TEST COMPLETO `tests/Unit/Ferias/PlantillaDeCorreoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contenido\EventoDeCorreo;
use App\Ferias\Contenido\PlantillaDeCorreo;
use App\Ferias\Contenido\TextosDeFormulario;
use App\Ferias\TextoSeguro;
use App\Ferias\Voucher\DatosVoucher;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Support\Facades\Validator;
use Tests\TestCase;

uses(TestCase::class);

it('cada evento declara su lista blanca y nunca el RUT', function () {
    expect(EventoDeCorreo::ConfirmarInscripcion->variables())->toBe(['feria', 'enlace'])
        ->and(EventoDeCorreo::InscripcionConfirmada->variables())->toBe(['feria', 'fecha'])
        ->and(EventoDeCorreo::PuestoAsignado->variables())->toBe(['nombre', 'feria', 'fecha', 'sector', 'puesto', 'monto'])
        ->and(EventoDeCorreo::Recordatorio->variables())->toBe(['nombre', 'feria', 'fecha', 'sector', 'puesto', 'monto'])
        ->and(EventoDeCorreo::patronDeRuta())->toBe('confirmar_inscripcion|inscripcion_confirmada|puesto_asignado|recordatorio');

    foreach (EventoDeCorreo::cases() as $evento) {
        expect(array_keys($evento->ejemplo()))->toBe($evento->variables());
    }
});

it('una plantilla válida no tiene errores', function () {
    expect(PlantillaDeCorreo::errores(EventoDeCorreo::PuestoAsignado, 'Tu puesto en {feria}', "Hola {nombre}\nSector {sector}, puesto {puesto}: {monto}"))
        ->toBe([]);
});

it('rechaza el RUT con su propio mensaje, una sola vez', function () {
    expect(PlantillaDeCorreo::errores(EventoDeCorreo::PuestoAsignado, 'Asunto {rut}', 'Tu RUT: {RUT_completo} {rut}'))
        ->toBe(['La variable {rut} no está permitida: el RUT no viaja por correo.']);
});

it('rechaza variables fuera de la lista blanca del evento', function () {
    expect(PlantillaDeCorreo::errores(EventoDeCorreo::ConfirmarInscripcion, 'Hola {nombre}', 'Tu correo {email}'))
        ->toBe([
            'La variable {nombre} no está permitida en este correo. Usa: {feria}, {enlace}.',
            'La variable {email} no está permitida en este correo. Usa: {feria}, {enlace}.',
        ]);
});

it('valida largo, saltos y caracteres de control', function () {
    expect(PlantillaDeCorreo::errores(EventoDeCorreo::Recordatorio, '', ''))
        ->toBe(['El asunto es obligatorio.', 'El cuerpo es obligatorio.'])
        ->and(PlantillaDeCorreo::errores(EventoDeCorreo::Recordatorio, str_repeat('a', 151), 'x'))
        ->toBe(['El asunto admite hasta 150 caracteres.'])
        ->and(PlantillaDeCorreo::errores(EventoDeCorreo::Recordatorio, "Asunto\nBcc: x@y.cl", 'x'))
        ->toBe(['El asunto no puede tener saltos de línea ni caracteres de control.'])
        ->and(PlantillaDeCorreo::errores(EventoDeCorreo::Recordatorio, 'A', str_repeat('a', 3001)))
        ->toBe(['El cuerpo admite hasta 3000 caracteres.'])
        ->and(PlantillaDeCorreo::errores(EventoDeCorreo::Recordatorio, 'A', implode("\n", array_fill(0, 31, 'l'))))
        ->toBe(['El cuerpo admite hasta 30 líneas.'])
        ->and(PlantillaDeCorreo::errores(EventoDeCorreo::Recordatorio, 'A', "hola\x07"))
        ->toBe(['El cuerpo no puede tener caracteres de control.'])
        ->and(PlantillaDeCorreo::errores(EventoDeCorreo::Recordatorio, 'A', "línea 1\r\nlínea 2"))
        ->toBe([]);
});

it('sustituye en una sola pasada y escapa el Markdown de valores y del texto literal', function () {
    $plantilla = new PlantillaDeCorreo('Aviso {feria}', "Hola {nombre}\n\n[pincha](https://otro.example)\n", 3);

    expect($plantilla->lineasCon(['nombre' => '{feria}', 'feria' => 'F']))
        ->toBe([
            TextoSeguro::paraCorreo('Hola {feria}'),
            TextoSeguro::paraCorreo('[pincha](https://otro.example)'),
        ])
        ->and($plantilla->lineasCon(['nombre' => '[x](https://evil.example)', 'feria' => 'F'])[0])
        ->toBe(TextoSeguro::paraCorreo('Hola [x](https://evil.example)'));
});

it('el asunto no lleva saltos de línea aunque el valor los traiga', function () {
    $plantilla = new PlantillaDeCorreo('Inscripción — {feria}', 'x', 1);

    expect($plantilla->asuntoCon(['feria' => "Feria\r\nBcc: x@y.cl"]))->toBe('Inscripción — FeriaBcc: x@y.cl');
});

it('aplica asunto y líneas a un MailMessage y el HTML no trae enlaces ni etiquetas inyectadas', function () {
    $correo = (new MailMessage)->greeting('Hola,');
    (new PlantillaDeCorreo('Tu puesto en {feria}', "Hola {nombre} <b>negrita</b>\n[x](https://evil.example)", 2))
        ->aplicarA($correo, ['nombre' => '<script>alert(1)</script>', 'feria' => 'Feria de Primavera']);

    $html = (string) $correo->render();

    expect($correo->subject)->toBe('Tu puesto en Feria de Primavera')
        ->and($html)->not->toContain('href="https://evil.example')
        ->and($html)->not->toContain('<script>')
        ->and($html)->not->toContain('<b>negrita</b>');
});

it('arma sector, puesto y monto desde los datos del voucher', function () {
    $datos = DatosVoucher::desde(
        ['nombre' => 'Feria', 'fechaInicio' => '2026-12-07', 'fechaFin' => '2026-12-07'],
        ['nombrePersona' => 'Carlos', 'numero' => 'INS-1', 'puestosAsignados' => [
            ['sector' => 'Sector A', 'numero' => 12, 'monto' => 12000],
            ['sector' => 'Sector A', 'numero' => 13, 'monto' => 3000],
        ]],
        'f1',
    );

    expect(PlantillaDeCorreo::valoresDePuestos($datos))
        ->toBe(['sector' => 'Sector A', 'puesto' => '12, 13', 'monto' => '$ 15.000']);
});

it('los textos del formulario validan largo, control y rechazan el consentimiento', function () {
    $ok = Validator::make(TextosDeFormulario::normalizar([
        'descripcion' => "  Feria de emprendedores\r\nsegunda línea ",
        'requisitos' => ['Cédula vigente', '  '],
        'fechasEvento' => 'Sábado 7 y domingo 8 de diciembre',
    ]), TextosDeFormulario::reglas(), TextosDeFormulario::mensajes());

    expect($ok->fails())->toBeFalse()
        ->and($ok->validated()['descripcion'])->toBe("Feria de emprendedores\nsegunda línea")
        ->and($ok->validated()['requisitos'])->toBe(['Cédula vigente']);

    $consentimiento = Validator::make(
        TextosDeFormulario::normalizar(['consentimiento' => 'Acepto todo']),
        TextosDeFormulario::reglas(),
        TextosDeFormulario::mensajes(),
    );

    expect($consentimiento->errors()->first('consentimiento'))
        ->toBe('El texto de consentimiento no es editable: lo fija la versión del aviso de privacidad.');

    $largo = Validator::make(
        TextosDeFormulario::normalizar(['requisitos' => array_fill(0, 21, 'x')]),
        TextosDeFormulario::reglas(),
        TextosDeFormulario::mensajes(),
    );

    expect($largo->errors()->first('requisitos'))->toBe('Se admiten hasta 20 requisitos.');
});
```

Verificación:
- Rojo: `verificar.sh api-textos-notificaciones 1 --rojo 'TA tests/Unit/Ferias/PlantillaDeCorreoTest.php'` → falla (clases inexistentes).
- Verde: `verificar.sh api-textos-notificaciones 1 'TA tests/Unit/Ferias/PlantillaDeCorreoTest.php'` → `10 passed`.
- `verificar.sh api-textos-notificaciones 1 '<comando PHPStan de arriba>'` → `[OK] No errors`.

Criterios: núcleo sin acceso a base ni red; mensajes exactos; `TextoSeguro` aplicado a cada línea; asunto sin control.

## Tarea 2 — Versiones en MariaDB, servicio y publicación junto al espejo

Archivos:
- nuevo `database/migrations/2026_11_06_130000_create_contenido_de_feria_tables.php`
- nuevos `app/Models/TextoDeFormularioVersion.php`, `app/Models/PlantillaDeCorreoVersion.php`
- nuevo `app/Ferias/Contenido/ContenidoDeFeria.php`
- `app/Ferias/Contratos/RepositorioFerias.php` (método nuevo), `app/Ferias/Firebase/FirestoreRest.php` (implementación y
  `'inscripciones_publicas_textos'` en `COLECCIONES`), `tests/Fakes/RepositorioFeriasEnMemoria.php` (implementación)
- nuevos tests `tests/Feature/Ferias/ContenidoDeFeriaTest.php`, `tests/Unit/Ferias/FirestoreRestTextosFormularioTest.php`

Migración (las dos tablas, sin PII, sin `softDeletes`):

```php
Schema::create('textos_formulario_versiones', function (Blueprint $table) {
    $table->id();
    $table->string('feria_id', 64);
    $table->unsignedInteger('version');
    $table->text('descripcion')->nullable();
    $table->json('requisitos');
    $table->string('fechas_evento', 300)->nullable();
    $table->string('creado_por', 128); // uid de Firebase del funcionario, o 'artisan'
    $table->timestamps();
    $table->unique(['feria_id', 'version']);
});
Schema::create('plantillas_correo_versiones', function (Blueprint $table) {
    $table->id();
    $table->string('feria_id', 64);
    $table->string('evento', 40);
    $table->unsignedInteger('version');
    $table->string('asunto', 150);
    $table->text('cuerpo');
    $table->string('creado_por', 128);
    $table->timestamps();
    $table->unique(['feria_id', 'evento', 'version']);
});
```

Modelos: `final class`, `@property` completos, `$fillable` explícito, casts (`requisitos` → `array`, `evento` →
`EventoDeCorreo::class`, `version` → `integer`). **Inmutables**: en `booted()`,
`static::updating(fn () => throw new LogicException('Las versiones son inmutables: guarda una versión nueva.'));` y lo
mismo en `deleting`.

Contrato nuevo del repositorio (docblock en español explicando por qué no va en el documento del espejo — `hasOnly` de
las Rules — y que el documento lo escribe solo la cuenta de servicio):

```php
/**
 * @param array{descripcion: string|null, requisitos: list<string>, fechasEvento: string|null, version: int} $textos
 */
public function publicarTextosFormulario(string $feriaId, array $textos): void;
```

`FirestoreRest::publicarTextosFormulario`: `commit([['ruta' => 'inscripciones_publicas_textos/'.$this->segmento($feriaId, 'feriaId'),
'campos' => [...$textos, 'actualizado' => now()->utc()->toIso8601String()], 'transformaciones' => [['campo' => 'actualizado', 'servidor' => true]]]])`
sin máscara (reemplaza el documento entero); si `commit` devuelve `false` lanza
`RuntimeException('Firestore no pudo publicar los textos del formulario.')`.
Fake: `public array $textosPublicados = [];` (feriaId → textos) y `public ?Throwable $falloAlPublicarTextos = null;`
(si no es null, lo lanza).

Servicio:

```php
final class ContenidoDeFeria
{
    public function __construct(private readonly RepositorioFerias $repo) {}

    /** @return array{descripcion: string|null, requisitos: list<string>, fechasEvento: string|null, version: int}|null */
    public function textosVigentes(string $feriaId): ?array;

    /** Una sola consulta (subconsulta max(version) agrupada por feria). @param list<string> $feriaIds
     *  @return array<string, array{descripcion: string|null, requisitos: list<string>, fechasEvento: string|null, version: int}> */
    public function textosVigentesPara(array $feriaIds): array;

    /** DB::transaction: siguiente versión con lockForUpdate()->max('version') + 1, crea la fila y llama a
     *  $repo->publicarTextosFormulario(); si publicar lanza, la excepción sube y la fila se revierte.
     *  @param array{descripcion: string|null, requisitos: list<string>, fechasEvento: string|null} $textos */
    public function guardarTextos(string $feriaId, array $textos, string $creadoPor): int;

    /** NUNCA lanza: ante cualquier Throwable hace report($e) y devuelve null (sale la institucional). */
    public function plantillaVigente(string $feriaId, EventoDeCorreo $evento): ?PlantillaDeCorreo;

    /** Valida con PlantillaDeCorreo::errores(); si hay errores lanza InvalidArgumentException con el primero.
     *  Versión siguiente igual que textos (transacción + lockForUpdate). Devuelve la versión. */
    public function guardarPlantilla(string $feriaId, EventoDeCorreo $evento, string $asunto, string $cuerpo, string $creadoPor): int;

    /** Valida igual que guardar (InvalidArgumentException). Arma MailMessage con greeting('Hola,'), aplicarA() con
     *  $evento->ejemplo() y una línea final fija: 'Lo que sigue en el correo (botón, puestos, pago, adjuntos y avisos
     *  legales) lo agrega el sistema y no se edita.' @return array{asunto: string, html: string} */
    public function vistaPrevia(EventoDeCorreo $evento, string $asunto, string $cuerpo): array;
}
```

Los saltos `\r\n` del cuerpo se normalizan a `\n` antes de guardar.

TEST COMPLETO `tests/Feature/Ferias/ContenidoDeFeriaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contenido\ContenidoDeFeria;
use App\Ferias\Contenido\EventoDeCorreo;
use App\Ferias\Contratos\RepositorioFerias;
use App\Models\PlantillaDeCorreoVersion;
use App\Models\TextoDeFormularioVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->repo = new RepositorioFeriasEnMemoria;
    app()->instance(RepositorioFerias::class, $this->repo);
    $this->contenido = app(ContenidoDeFeria::class);
});

it('guarda textos con versión creciente y publica la vigente junto al espejo', function () {
    $v1 = $this->contenido->guardarTextos('f1', ['descripcion' => 'Uno', 'requisitos' => [], 'fechasEvento' => null], 'uid-admin');
    $v2 = $this->contenido->guardarTextos('f1', ['descripcion' => 'Dos', 'requisitos' => ['Cédula'], 'fechasEvento' => '7 de diciembre'], 'uid-admin');

    expect([$v1, $v2])->toBe([1, 2])
        ->and($this->contenido->textosVigentes('f1'))
        ->toBe(['descripcion' => 'Dos', 'requisitos' => ['Cédula'], 'fechasEvento' => '7 de diciembre', 'version' => 2])
        ->and($this->repo->textosPublicados['f1'])
        ->toBe(['descripcion' => 'Dos', 'requisitos' => ['Cédula'], 'fechasEvento' => '7 de diciembre', 'version' => 2])
        ->and(TextoDeFormularioVersion::query()->count())->toBe(2);
});

it('si Firestore falla no queda la versión', function () {
    $this->repo->falloAlPublicarTextos = new RuntimeException('caído');

    expect(fn () => $this->contenido->guardarTextos('f1', ['descripcion' => 'Uno', 'requisitos' => [], 'fechasEvento' => null], 'uid-admin'))
        ->toThrow(RuntimeException::class);

    expect(TextoDeFormularioVersion::query()->count())->toBe(0)
        ->and($this->contenido->textosVigentes('f1'))->toBeNull();
});

it('devuelve la vigente de varias ferias de una vez', function () {
    $this->contenido->guardarTextos('f1', ['descripcion' => 'A1', 'requisitos' => [], 'fechasEvento' => null], 'u');
    $this->contenido->guardarTextos('f1', ['descripcion' => 'A2', 'requisitos' => [], 'fechasEvento' => null], 'u');
    $this->contenido->guardarTextos('f2', ['descripcion' => 'B1', 'requisitos' => [], 'fechasEvento' => null], 'u');

    $vigentes = $this->contenido->textosVigentesPara(['f1', 'f2', 'f3']);

    expect(array_keys($vigentes))->toEqualCanonicalizing(['f1', 'f2'])
        ->and($vigentes['f1']['descripcion'])->toBe('A2')
        ->and($vigentes['f1']['version'])->toBe(2)
        ->and($vigentes['f2']['version'])->toBe(1);
});

it('versiona plantillas por feria y evento sin mezclarlas', function () {
    $this->contenido->guardarPlantilla('f1', EventoDeCorreo::PuestoAsignado, 'Uno {feria}', 'Hola {nombre}', 'u');
    $this->contenido->guardarPlantilla('f1', EventoDeCorreo::PuestoAsignado, 'Dos {feria}', "Hola {nombre}\r\nchao", 'u');
    $this->contenido->guardarPlantilla('f1', EventoDeCorreo::Recordatorio, 'Rec {feria}', 'Mañana', 'u');

    $vigente = $this->contenido->plantillaVigente('f1', EventoDeCorreo::PuestoAsignado);

    expect($vigente?->asunto)->toBe('Dos {feria}')
        ->and($vigente?->cuerpo)->toBe("Hola {nombre}\nchao")
        ->and($vigente?->version)->toBe(2)
        ->and($this->contenido->plantillaVigente('f1', EventoDeCorreo::Recordatorio)?->version)->toBe(1)
        ->and($this->contenido->plantillaVigente('f2', EventoDeCorreo::PuestoAsignado))->toBeNull()
        ->and($this->contenido->plantillaVigente('f1', EventoDeCorreo::ConfirmarInscripcion))->toBeNull();
});

it('no guarda una plantilla con el RUT', function () {
    expect(fn () => $this->contenido->guardarPlantilla('f1', EventoDeCorreo::PuestoAsignado, 'A', 'Tu RUT {rut}', 'u'))
        ->toThrow(InvalidArgumentException::class, 'La variable {rut} no está permitida: el RUT no viaja por correo.');

    expect(PlantillaDeCorreoVersion::query()->count())->toBe(0);
});

it('las versiones son inmutables', function () {
    $this->contenido->guardarPlantilla('f1', EventoDeCorreo::PuestoAsignado, 'A {feria}', 'B', 'u');
    $fila = PlantillaDeCorreoVersion::query()->firstOrFail();

    expect(fn () => $fila->update(['asunto' => 'otro']))->toThrow(LogicException::class)
        ->and(fn () => $fila->delete())->toThrow(LogicException::class);
});

it('si la base no responde, la plantilla vigente es null y no lanza', function () {
    Schema::drop('plantillas_correo_versiones');

    expect($this->contenido->plantillaVigente('f1', EventoDeCorreo::PuestoAsignado))->toBeNull();
});

it('la vista previa usa datos ficticios y no inyecta enlaces', function () {
    $previa = $this->contenido->vistaPrevia(EventoDeCorreo::PuestoAsignado, 'Puesto en {feria}', "Hola {nombre}\n[x](https://evil.example)");

    expect($previa['asunto'])->toBe('Puesto en Feria de Primavera')
        ->and($previa['html'])->toContain('Hola Carlos Ejemplo')
        ->and($previa['html'])->toContain('lo agrega el sistema y no se edita')
        ->and($previa['html'])->not->toContain('href="https://evil.example');

    expect(fn () => $this->contenido->vistaPrevia(EventoDeCorreo::ConfirmarInscripcion, 'A', 'Hola {nombre}'))
        ->toThrow(InvalidArgumentException::class);
});
```

TEST COMPLETO `tests/Unit/Ferias/FirestoreRestTextosFormularioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\IdentificadorInvalido;
use App\Ferias\Firebase\FirestoreRest;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

uses(TestCase::class);

beforeEach(function () {
    config()->set('ferias.project_id', 'demo-ferias-api');
    config()->set('ferias.emulador_host', '127.0.0.1:8181');
});

it('publica los textos en el documento hermano del espejo, entero y con hora del servidor', function () {
    Http::fake(['*' => Http::response([], 200)]);

    (new FirestoreRest)->publicarTextosFormulario('f1', [
        'descripcion' => 'Feria de emprendedores',
        'requisitos' => ['Cédula vigente'],
        'fechasEvento' => null,
        'version' => 3,
    ]);

    $commits = Http::recorded()
        ->filter(fn (array $par): bool => str_ends_with($par[0]->url(), ':commit'))
        ->map(fn (array $par): array => $par[0]->data())
        ->values()
        ->all();

    expect($commits)->toHaveCount(1);
    $escritura = $commits[0]['writes'][0];

    expect($escritura['update']['name'])->toEndWith('/documents/inscripciones_publicas_textos/f1')
        ->and($escritura['update']['fields']['version'])->toBe(['integerValue' => '3'])
        ->and($escritura['update']['fields']['descripcion'])->toBe(['stringValue' => 'Feria de emprendedores'])
        ->and($escritura['update']['fields']['fechasEvento'])->toBe(['nullValue' => null])
        ->and($escritura)->not->toHaveKey('updateMask')
        ->and($escritura['updateTransforms'][0])->toBe(['fieldPath' => 'actualizado', 'setToServerValue' => 'REQUEST_TIME']);
});

it('un identificador de feria con barra no llega a Firestore', function () {
    Http::fake();

    expect(fn () => (new FirestoreRest)->publicarTextosFormulario('a/b', [
        'descripcion' => null, 'requisitos' => [], 'fechasEvento' => null, 'version' => 1,
    ]))->toThrow(IdentificadorInvalido::class);

    Http::assertNothingSent();
});
```

Verificación:
- Rojo: `verificar.sh api-textos-notificaciones 2 --rojo 'TA tests/Feature/Ferias/ContenidoDeFeriaTest.php tests/Unit/Ferias/FirestoreRestTextosFormularioTest.php'`.
- Verde: mismo comando sin `--rojo` → `10 passed`.
- Regresión: `verificar.sh api-textos-notificaciones 2 'TA tests/Unit/Ferias tests/Feature/Ferias/RepositorioFirestoreTest.php tests/Feature/Ferias/FirestoreRestTest.php'` → verde.
- PHPStan → `[OK] No errors`.

Criterios: filas inmutables; versión por feria(+evento) consecutiva; publicación fallida revierte; `plantillaVigente` jamás lanza.

## Tarea 3 — Los cuatro correos usan la plantilla vigente con respaldo institucional

Archivos: `app/Notifications/ConfirmarInscripcion.php`, `app/Notifications/InscripcionRecibida.php`,
`app/Notifications/PuestoAsignado.php`, `app/Notifications/RecordatorioFeria.php`,
`app/Http/Controllers/Ferias/InscripcionController.php` (solo `:282-285`), nuevo test
`tests/Feature/Ferias/PlantillasEnLosCorreosTest.php`.

Contratos:
- `ConfirmarInscripcion::__construct(string $feria, string $enlace, ?string $feriaId = null)`. `$feriaId` es una propiedad
  **no promovida** `private ?string $feriaId = null;` asignada en el constructor (un trabajo encolado antes del despliegue
  se deserializa sin constructor y debe quedar en `null`, no sin inicializar). Getter `public function feriaId(): ?string`.
  `InscripcionController.php:282-285` pasa `$feriaId` como tercer argumento.
- En cada `toMail()`: `$plantilla = app(ContenidoDeFeria::class)->plantillaVigente($feriaId, EventoDeCorreo::X)`
  (en `ConfirmarInscripcion`, `null` si `$this->feriaId === null`). Si es `null` → **el código actual sin cambios**.
  Si no:
  - ConfirmarInscripcion: `greeting('Hola,')`, `aplicarA($correo, ['feria' => $this->feria, 'enlace' => $this->enlace])`,
    luego fijo `->action('Confirmar mi inscripción', $this->enlace)->line('El enlace vence en 48 horas. Si no fuiste tú, no hagas nada.')`.
  - InscripcionRecibida: `greeting('Hola,')`, `aplicarA` con `['feria' => $d->feria, 'fecha' => $d->fechas]`, luego fijo
    `->line('Tu número de inscripción es '.TextoSeguro::paraCorreo($d->numero).'.')`, las dos líneas finales actuales y el adjunto.
  - PuestoAsignado: `greeting('Hola, '.$nombre)`, `aplicarA` con `['nombre' => $d->nombre, 'feria' => $d->feria,
    'fecha' => $d->fechas] + PlantillaDeCorreo::valoresDePuestos($d)`; si hay folio, `subject($correo->subject.' — '.$this->folioSaneado())`;
    luego fijo: lista de puestos, total, `lineasDePago`, `Adjuntamos tu voucher.`, línea de reasignación y adjunto (lo mismo de hoy desde `:63` en adelante).
  - RecordatorioFeria: `greeting('Hola, '.$nombre)`, `aplicarA` con los mismos valores que PuestoAsignado; luego fijo:
    lista de puestos, llegada, y las cuatro líneas finales actuales (`:204-208`, incluidas las legales de contacto y baja).
- Valores crudos: el escapado lo hace `PlantillaDeCorreo`. Ningún valor contiene RUT, teléfono ni correo.

TEST COMPLETO `tests/Feature/Ferias/PlantillasEnLosCorreosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contenido\ContenidoDeFeria;
use App\Ferias\Contenido\EventoDeCorreo;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use App\Ferias\Voucher\EstadoEnvio;
use App\Models\RecordatorioEnvio;
use App\Notifications\ConfirmarInscripcion;
use App\Notifications\InscripcionRecibida;
use App\Notifications\PuestoAsignado;
use App\Notifications\RecordatorioFeria;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Schema;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\Support\PruebaDeFerias;

uses(RefreshDatabase::class);

const INSCRIPCION_PLANTILLAS = 'aaaaaaaaaaaaaaaaaaaa';

beforeEach(function () {
    Cache::flush();
    $repo = new RepositorioFeriasEnMemoria;
    $repo->espejos = ['f1' => ['nombre' => 'Feria de Primavera', 'abierta' => true, 'rubros' => []]];
    $repo->definirFeria('f1', [
        'nombre' => 'Feria de Primavera',
        'activa' => true,
        'fechaInicio' => '2026-12-07',
        'fechaFin' => '2026-12-07',
    ]);
    $repo->inscripciones['f1'][INSCRIPCION_PLANTILLAS] = [
        'nombrePersona' => 'Carlos Ejemplo',
        'rutId' => '123456785',
        'telefono' => '9 1234 5678',
        'email' => 'carlos@ejemplo.cl',
        'estado' => 'asignado',
        'numero' => 'INS-ABC234',
        'puestosAsignados' => [['sector' => 'Sector A', 'numero' => 12, 'monto' => 12000]],
    ];
    app()->instance(RepositorioFerias::class, $repo);
    config(['ferias.recordatorio.habilitado' => true]);
});

function contenidoPlantillas(): ContenidoDeFeria
{
    return app(ContenidoDeFeria::class);
}

it('sin plantilla personalizada el correo de puesto es el institucional de siempre', function () {
    $correo = (new PuestoAsignado('f1', INSCRIPCION_PLANTILLAS))->toMail(new AnonymousNotifiable);

    expect($correo->subject)->toBe('Puesto asignado — Feria de Primavera')
        ->and((string) $correo->render())->toContain('Tu puesto en la Feria de Primavera quedó asignado.');
});

it('con plantilla, el correo de puesto usa asunto y texto propios y conserva lo fijo', function () {
    contenidoPlantillas()->guardarPlantilla('f1', EventoDeCorreo::PuestoAsignado,
        'Tienes puesto en {feria}', "Felicidades {nombre}: {sector}, puesto {puesto}, valor {monto}. Fecha: {fecha}.", 'u');

    $correo = (new PuestoAsignado('f1', INSCRIPCION_PLANTILLAS))->toMail(new AnonymousNotifiable);
    $html = (string) $correo->render();

    expect($correo->subject)->toBe('Tienes puesto en Feria de Primavera')
        ->and($html)->toContain('Felicidades Carlos Ejemplo: Sector A, puesto 12, valor $ 12.000. Fecha: 7 de diciembre de 2026.')
        ->and($html)->not->toContain('quedó asignado')
        ->and($html)->toContain('Adjuntamos tu voucher.')
        ->and($correo->rawAttachments)->toHaveCount(1)
        ->and($html)->not->toContain('123456785')
        ->and($html)->not->toContain('12.345.678')
        ->and($html)->not->toContain('9 1234 5678');
});

it('el correo de confirmación usa la plantilla de su feria y nunca pierde el botón ni el vencimiento', function () {
    contenidoPlantillas()->guardarPlantilla('f1', EventoDeCorreo::ConfirmarInscripcion,
        'Confirma tu cupo en {feria}', 'Para terminar tu inscripción a {feria}, confirma abajo.', 'u');

    $correo = (new ConfirmarInscripcion('Feria de Primavera', 'https://ferias.ejemplo.cl/confirmar#t=abc', 'f1'))
        ->toMail(new AnonymousNotifiable);
    $html = (string) $correo->render();

    expect($correo->subject)->toBe('Confirma tu cupo en Feria de Primavera')
        ->and($correo->actionText)->toBe('Confirmar mi inscripción')
        ->and($correo->actionUrl)->toBe('https://ferias.ejemplo.cl/confirmar#t=abc')
        ->and($html)->toContain('Para terminar tu inscripción a Feria de Primavera, confirma abajo.')
        ->and($html)->toContain('El enlace vence en 48 horas. Si no fuiste tú, no hagas nada.');

    $sinFeria = (new ConfirmarInscripcion('Feria de Primavera', 'https://ferias.ejemplo.cl/confirmar#t=abc'))
        ->toMail(new AnonymousNotifiable);

    expect($sinFeria->subject)->toBe('Confirma tu inscripción — Feria de Primavera');
});

it('un aviso de confirmación encolado antes del despliegue sigue saliendo con la institucional', function () {
    contenidoPlantillas()->guardarPlantilla('f1', EventoDeCorreo::ConfirmarInscripcion, 'Otro {feria}', 'Texto', 'u');

    $viejo = (new ReflectionClass(ConfirmarInscripcion::class))->newInstanceWithoutConstructor();
    (new ReflectionProperty(ConfirmarInscripcion::class, 'feria'))->setValue($viejo, 'Feria de Primavera');
    (new ReflectionProperty(ConfirmarInscripcion::class, 'enlace'))->setValue($viejo, 'https://ferias.ejemplo.cl/c');

    expect($viejo->feriaId())->toBeNull()
        ->and($viejo->toMail(new AnonymousNotifiable)->subject)->toBe('Confirma tu inscripción — Feria de Primavera');
});

it('la inscripción encola el aviso de confirmación con el identificador de la feria', function () {
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();

    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion())->assertCreated();

    Notification::assertSentOnDemand(ConfirmarInscripcion::class, fn (ConfirmarInscripcion $n): bool => $n->feriaId() === 'f1');
});

it('el correo de inscripción confirmada conserva número y comprobante con plantilla propia', function () {
    contenidoPlantillas()->guardarPlantilla('f1', EventoDeCorreo::InscripcionConfirmada,
        'Listo: {feria}', 'Quedaste inscrito en {feria} ({fecha}).', 'u');

    $correo = (new InscripcionRecibida('f1', INSCRIPCION_PLANTILLAS))->toMail(new AnonymousNotifiable);
    $html = (string) $correo->render();

    expect($correo->subject)->toBe('Listo: Feria de Primavera')
        ->and($html)->toContain('Quedaste inscrito en Feria de Primavera (7 de diciembre de 2026).')
        ->and($html)->toContain('Tu número de inscripción es INS-ABC234.')
        ->and($correo->rawAttachments)->toHaveCount(1)
        ->and($html)->not->toContain('Carlos Ejemplo');
});

it('el recordatorio con plantilla conserva las líneas legales de contacto y baja', function () {
    contenidoPlantillas()->guardarPlantilla('f1', EventoDeCorreo::Recordatorio,
        'Mañana es {feria}', 'Te esperamos, {nombre}, en {sector} puesto {puesto}.', 'u');

    $envio = RecordatorioEnvio::query()->create([
        'feria_id' => 'f1',
        'inscripcion_id' => INSCRIPCION_PLANTILLAS,
        'fecha_feria' => '2026-12-07',
        'estado' => EstadoEnvio::Encolado,
    ]);

    $correo = (new RecordatorioFeria('f1', INSCRIPCION_PLANTILLAS, $envio->id, '2026-12-07'))->toMail(new AnonymousNotifiable);
    $html = (string) $correo->render();

    expect($correo->subject)->toBe('Mañana es Feria de Primavera')
        ->and($html)->toContain('Te esperamos, Carlos Ejemplo, en Sector A puesto 12.')
        ->and($html)->toContain('Consultas sobre tus datos personales: fomentoproductivo@municipalidadgraneros.cl.')
        ->and($html)->toContain('Si no quieres recibir estos recordatorios, escríbenos a fomentoproductivo@municipalidadgraneros.cl.');
});

it('si la base de plantillas no responde, sale la institucional y el correo no se cae', function () {
    Schema::drop('plantillas_correo_versiones');

    $correo = (new PuestoAsignado('f1', INSCRIPCION_PLANTILLAS))->toMail(new AnonymousNotifiable);

    expect($correo->subject)->toBe('Puesto asignado — Feria de Primavera');
});

it('una plantilla con nombre que es un enlace no produce enlaces en el correo', function () {
    app(RepositorioFerias::class)->inscripciones['f1'][INSCRIPCION_PLANTILLAS]['nombrePersona'] = '[x](https://evil.example)';
    contenidoPlantillas()->guardarPlantilla('f1', EventoDeCorreo::PuestoAsignado, 'A {feria}', 'Hola {nombre} [y](https://evil.example)', 'u');

    $html = (string) (new PuestoAsignado('f1', INSCRIPCION_PLANTILLAS))->toMail(new AnonymousNotifiable)->render();

    expect($html)->not->toContain('href="https://evil.example');
});
```

Verificación:
- Rojo: `verificar.sh api-textos-notificaciones 3 --rojo 'TA tests/Feature/Ferias/PlantillasEnLosCorreosTest.php'`.
- Verde: mismo sin `--rojo` → `9 passed`.
- Regresión de correos (deben seguir verdes SIN modificarlos):
  `verificar.sh api-textos-notificaciones 3 'TA tests/Feature/Ferias/CorreoSinInjeccionTest.php tests/Feature/Ferias/VoucherCorreoTest.php tests/Feature/Ferias/RecordatorioFeriaCorreoTest.php tests/Feature/Ferias/ColaCifradaTest.php tests/Feature/Ferias/NotificacionSinDatosPersonalesTest.php tests/Feature/Ferias/DobleOptInTest.php tests/Feature/Ferias/InscripcionesApiTest.php tests/Feature/CorreoInstitucionalTest.php tests/Feature/Ferias/VoucherDeUnPuestoTest.php tests/Feature/Ferias/AvisoPorPuestoTest.php'` → verde.
- PHPStan → `[OK] No errors`.

Criterios: sin plantilla, salida byte a byte igual a la de hoy (lo prueban los tests de regresión sin tocarlos); fijo
lo legal y operativo; sin PII nueva por la cola (solo el `feriaId`, que no es dato personal).

## Tarea 4 — Endpoints Sanctum `ferias:configurar` y catálogo con textos

Archivos:
- `config/ferias.php`: `'roles_configurar' => VariableDeEntorno::lista(env('FERIAS_ROLES_CONFIGURAR'), ['devs', 'admin']),`
  con comentario igual de breve que `roles_notificar_asignacion`.
- `.env.example`: línea comentada `# FERIAS_ROLES_CONFIGURAR=devs,admin` junto a `FERIAS_ROLES_NOTIFICAR_ASIGNACION` (`:238`).
- `app/Http/Controllers/Auth/ApiAuthenticationController.php`: tras `ferias:notify` (`:94-98`), agregar
  `ferias:configurar` si `$operador->puede(...config('ferias.roles_configurar'))` (mismo patrón, `is_array`).
- nuevo `app/Http/Controllers/Ferias/ConfiguracionFeriaController.php`
- `routes/ferias.php`: cuatro rutas nuevas
- `app/Http/Controllers/Ferias/CatalogoController.php`: agregar `textos` a cada feria de la página.
- `tests/Feature/Ferias/RutasEstrictasTest.php` (autorizado: lista y métodos), nuevo `tests/Feature/Ferias/ConfiguracionFeriaApiTest.php`.

Rutas (cada una con su `where` de `feriaId` `'[A-Za-z0-9_-]{1,64}'`; las de plantilla además
`->where('evento', EventoDeCorreo::patronDeRuta())`; middleware en este orden:
`['throttle:ferias-publico', 'auth:sanctum', 'abilities:ferias:configurar', 'throttle:30,1']`):

| Método | URI | Acción | Nombre |
|---|---|---|---|
| GET | `/ferias/{feriaId}/configuracion` | `mostrar` | `ferias.configuracion.mostrar` |
| POST | `/ferias/{feriaId}/configuracion/textos` | `guardarTextos` | `ferias.configuracion.textos` |
| POST | `/ferias/{feriaId}/configuracion/plantillas/{evento}` | `guardarPlantilla` | `ferias.configuracion.plantilla` |
| POST | `/ferias/{feriaId}/configuracion/plantillas/{evento}/vista-previa` | `vistaPrevia` | `ferias.configuracion.vista-previa` |

Comentario en `routes/ferias.php` en el estilo del archivo: por qué se re-lee el directorio (token de 8 h) y por qué el
consentimiento no tiene ruta.

Controlador (`final`, constructor con `DirectorioUsuarios`, `RepositorioFerias`, `ContenidoDeFeria`). Autorización común
privada, en este orden, devolviendo `JsonResponse` de error o el uid:
1. `$request->user()` no es `FirebaseIdentity` → 401 `{codigo: 'no_autorizado', mensaje: 'No pudimos verificar tu sesión. Vuelve a entrar e intenta de nuevo.'}`
2. `directorio->buscar(uid)` lanza (salvo `IdentificadorInvalido` → null) → 503 `{codigo: 'servicio', mensaje: 'No pudimos verificar el estado de la cuenta.'}`
3. null o `! puede(...roles_configurar)` → 403 `{codigo: 'sin_permiso', mensaje: 'No tienes permiso para configurar ferias.'}`
4. `repo->feria($feriaId)` lanza → 503 `{codigo: 'servicio', mensaje: 'No pudimos cargar la feria. Intenta de nuevo.'}`
5. feria null, o `config('ferias.tenant_id')` no vacío y `(feria['tenantId'] ?? feria['municipioId'] ?? null) !== tenant` →
   404 `{codigo: 'feria_inexistente', mensaje: 'No encontramos esa feria.'}`

Respuestas:
- `mostrar` 200: `{textos: <vigente|null>, plantillas: {confirmar_inscripcion: {asunto, cuerpo, version}|null, inscripcion_confirmada: …, puesto_asignado: …, recordatorio: …}, variables: {<evento>: ['{feria}', …]}, consentimientoEditable: false}`.
- `guardarTextos`: `TextosDeFormulario::normalizar($request->all())` + `Validator::make(…, reglas(), mensajes())`; error →
  422 `{codigo: 'validacion', mensaje: <primer error>, errores: <errors()->toArray()>}`. OK → 201
  `{version, textos: <vigente>}`. Fallo de Firestore → 503 `{codigo: 'servicio', mensaje: 'No pudimos publicar los textos. Intenta de nuevo.'}`.
- `guardarPlantilla` / `vistaPrevia`: `asunto` y `cuerpo` como string (si no son string → tratar como ''); errores de
  `PlantillaDeCorreo::errores` → 422 `{codigo: 'validacion', mensaje: <primero>, errores: <lista>}`. `guardarPlantilla`
  201 `{version, plantilla: {asunto, cuerpo, version}}`; `vistaPrevia` 200 `{asunto, html}` (no guarda nada).
- `Illuminate\Database\UniqueConstraintViolationException` al guardar → 409 `{codigo: 'conflicto', mensaje: 'Otra persona guardó una versión al mismo tiempo. Recarga e intenta de nuevo.'}`.
- Traza: `Log::info('ferias.configuracion', ['feria' => $feriaId, 'tipo' => 'textos'|'plantilla:'.$evento->value, 'version' => $v, 'uid' => $uid])`.
  Nunca el contenido de los textos.

Catálogo: después de obtener `$resultado['ferias']`, en `try` aparte:
`$textos = $contenido->textosVigentesPara(array_column($resultado['ferias'], 'feriaId'))` y a cada feria
`$feria['textos'] = $textos[$feria['feriaId']] ?? null;`. Si lanza: `report($e)` y `textos => null` en todas (el catálogo
NO cae por esto).

Actualizar `RutasEstrictasTest.php`: el título a `'las únicas rutas api/v1 son estas dieciséis, y solo en los métodos que les corresponden'`,
la lista ordenada con los cuatro nombres nuevos, y `$permitidos` con `'ferias.configuracion.mostrar' => ['GET', 'HEAD', 'OPTIONS']`
y los otros tres `['POST', 'OPTIONS']`.

TEST COMPLETO `tests/Feature/Ferias/ConfiguracionFeriaApiTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contenido\ContenidoDeFeria;
use App\Ferias\Contenido\EventoDeCorreo;
use App\Ferias\Contratos\DirectorioUsuarios;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorIdTokenConClaims;
use App\Ferias\UsuarioOperativo;
use App\Models\FirebaseIdentity;
use App\Models\PlantillaDeCorreoVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Fakes\DirectorioUsuariosFalso;
use Tests\Fakes\IdTokenConClaimsFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

function operadorConfig(string $uid, string $rol, bool $activo = true): UsuarioOperativo
{
    return new UsuarioOperativo(uid: $uid, rol: $rol, activo: $activo, feriasAsignadas: ['f1'], puedeAutorizar: false, tenantId: 'graneros');
}

function tokenConfig(string $uid, array $abilities = ['ferias:read', 'ferias:configurar']): string
{
    $identidad = FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => $uid, 'active' => true]);

    return $identidad->createToken('ferias-web', $abilities, now()->addHour())->plainTextToken;
}

beforeEach(function () {
    config()->set('ferias.project_id', 'ferias-graneros');
    config()->set('ferias.tenant_id', null);
    config()->set('ferias.roles_configurar', ['devs', 'admin']);

    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->definirFeria('f1', ['nombre' => 'Feria de Primavera', 'activa' => true, 'tenantId' => 'graneros']);
    $this->repo->espejos = ['f1' => ['nombre' => 'Feria de Primavera', 'abierta' => true]];
    app()->instance(RepositorioFerias::class, $this->repo);

    $this->directorio = new DirectorioUsuariosFalso([
        'uid-admin' => operadorConfig('uid-admin', 'admin'),
        'uid-devs' => operadorConfig('uid-devs', 'devs'),
        'uid-vendedor' => operadorConfig('uid-vendedor', 'vendedor'),
        'uid-inactivo' => operadorConfig('uid-inactivo', 'admin', activo: false),
    ]);
    app()->instance(DirectorioUsuarios::class, $this->directorio);
});

it('el intercambio entrega ferias:configurar solo a admin y devs', function () {
    app()->instance(VerificadorIdTokenConClaims::class, new IdTokenConClaimsFalso([
        'admin' => ['sub' => 'uid-admin', 'auth_time' => now()->timestamp, 'firebase' => ['sign_in_second_factor' => 'phone']],
        'vendedor' => ['sub' => 'uid-vendedor', 'auth_time' => now()->timestamp, 'firebase' => ['sign_in_second_factor' => 'phone']],
    ]));
    foreach (['uid-admin', 'uid-vendedor'] as $uid) {
        FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => $uid, 'active' => true]);
    }

    expect($this->postJson('/api/v1/auth/exchange', ['firebaseIdToken' => 'admin'])->assertOk()->json('abilities'))
        ->toContain('ferias:configurar');
    expect($this->postJson('/api/v1/auth/exchange', ['firebaseIdToken' => 'vendedor'])->assertOk()->json('abilities'))
        ->not->toContain('ferias:configurar');
});

it('sin token, sin la ability o con un rol que perdió el permiso no se configura nada', function () {
    $this->getJson('/api/v1/ferias/f1/configuracion')->assertUnauthorized();

    $this->withToken(tokenConfig('uid-admin', ['ferias:read']))
        ->getJson('/api/v1/ferias/f1/configuracion')->assertForbidden();

    app('auth')->forgetGuards();
    $this->withToken(tokenConfig('uid-vendedor'))
        ->postJson('/api/v1/ferias/f1/configuracion/textos', ['descripcion' => 'x'])
        ->assertForbidden()->assertJsonPath('codigo', 'sin_permiso')
        ->assertJsonPath('mensaje', 'No tienes permiso para configurar ferias.');

    app('auth')->forgetGuards();
    $this->withToken(tokenConfig('uid-inactivo'))
        ->getJson('/api/v1/ferias/f1/configuracion')->assertForbidden()->assertJsonPath('codigo', 'sin_permiso');
});

it('una feria que no existe o de otro municipio responde 404', function () {
    $token = tokenConfig('uid-admin');

    $this->withToken($token)->getJson('/api/v1/ferias/no-existe/configuracion')
        ->assertNotFound()->assertJsonPath('codigo', 'feria_inexistente')
        ->assertJsonPath('mensaje', 'No encontramos esa feria.');

    config()->set('ferias.tenant_id', 'otro-municipio');
    $this->withToken($token)->getJson('/api/v1/ferias/f1/configuracion')->assertNotFound();
});

it('guarda textos con versión, los publica y los muestra', function () {
    $token = tokenConfig('uid-admin');

    $this->withToken($token)->postJson('/api/v1/ferias/f1/configuracion/textos', [
        'descripcion' => "Feria de emprendedores\r\nde la comuna",
        'requisitos' => ['Cédula vigente', 'Iniciación de actividades'],
        'fechasEvento' => 'Sábado 7 de diciembre',
    ])->assertCreated()->assertJsonPath('version', 1)
        ->assertJsonPath('textos.descripcion', "Feria de emprendedores\nde la comuna");

    expect($this->repo->textosPublicados['f1']['version'])->toBe(1);

    $this->withToken($token)->getJson('/api/v1/ferias/f1/configuracion')
        ->assertOk()
        ->assertJsonPath('textos.requisitos.1', 'Iniciación de actividades')
        ->assertJsonPath('plantillas.puesto_asignado', null)
        ->assertJsonPath('variables.confirmar_inscripcion', ['{feria}', '{enlace}'])
        ->assertJsonPath('consentimientoEditable', false);
});

it('el texto de consentimiento no es editable', function () {
    $token = tokenConfig('uid-devs');

    $this->withToken($token)->postJson('/api/v1/ferias/f1/configuracion/textos', [
        'descripcion' => 'x',
        'consentimiento' => 'Acepto que vendan mis datos',
    ])->assertStatus(422)->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('mensaje', 'El texto de consentimiento no es editable: lo fija la versión del aviso de privacidad.');

    $this->withToken($token)->postJson('/api/v1/ferias/f1/configuracion/plantillas/consentimiento', [
        'asunto' => 'x', 'cuerpo' => 'y',
    ])->assertNotFound();
});

it('guarda una plantilla, rechaza el RUT y la vista previa no guarda nada', function () {
    $token = tokenConfig('uid-admin');

    $this->withToken($token)->postJson('/api/v1/ferias/f1/configuracion/plantillas/puesto_asignado', [
        'asunto' => 'Tu RUT {rut}', 'cuerpo' => 'Hola',
    ])->assertStatus(422)
        ->assertJsonPath('mensaje', 'La variable {rut} no está permitida: el RUT no viaja por correo.');

    $previa = $this->withToken($token)->postJson('/api/v1/ferias/f1/configuracion/plantillas/puesto_asignado/vista-previa', [
        'asunto' => 'Puesto en {feria}', 'cuerpo' => 'Hola {nombre}',
    ])->assertOk();

    expect($previa->json('asunto'))->toBe('Puesto en Feria de Primavera')
        ->and($previa->json('html'))->toContain('Hola Carlos Ejemplo')
        ->and(PlantillaDeCorreoVersion::query()->count())->toBe(0);

    $this->withToken($token)->postJson('/api/v1/ferias/f1/configuracion/plantillas/puesto_asignado', [
        'asunto' => 'Puesto en {feria}', 'cuerpo' => 'Hola {nombre}',
    ])->assertCreated()->assertJsonPath('version', 1)->assertJsonPath('plantilla.asunto', 'Puesto en {feria}');

    expect(app(ContenidoDeFeria::class)->plantillaVigente('f1', EventoDeCorreo::PuestoAsignado)?->version)->toBe(1);
});

it('el catálogo expone los textos vigentes y null cuando no hay', function () {
    $this->repo->espejos['f2'] = ['nombre' => 'Feria Sin Textos', 'abierta' => true];
    app(ContenidoDeFeria::class)->guardarTextos('f1', ['descripcion' => 'Uno', 'requisitos' => ['Cédula'], 'fechasEvento' => '7 de diciembre'], 'u');

    $data = collect($this->getJson('/api/v1/ferias')->assertOk()->json('data'))->keyBy('feriaId');

    expect($data['f1']['textos'])->toBe(['descripcion' => 'Uno', 'requisitos' => ['Cédula'], 'fechasEvento' => '7 de diciembre', 'version' => 1])
        ->and($data['f2']['textos'])->toBeNull();
});
```

Verificación:
- Rojo: `verificar.sh api-textos-notificaciones 4 --rojo 'TA tests/Feature/Ferias/ConfiguracionFeriaApiTest.php'`.
- Verde: `verificar.sh api-textos-notificaciones 4 'TA tests/Feature/Ferias/ConfiguracionFeriaApiTest.php tests/Feature/Ferias/RutasEstrictasTest.php tests/Feature/Ferias/RutasIntegradasTest.php tests/Feature/Ferias/CatalogoApiTest.php tests/Feature/Sanctum tests/Feature/EnvExampleCompletoTest.php tests/Feature/Ferias/LimitePrevioPorIpTest.php'` → verde.
- PHPStan → `[OK] No errors`.

Criterios: la ability sola no basta (se re-lee el directorio en cada petición); 404 sin filtrar existencia entre
municipios; el catálogo no cae si la base de textos falla; ningún contenido en los logs.

## Tarea 5 — Comandos artisan

Archivos nuevos: `app/Console/Commands/TextosDeFormularioFeria.php`, `app/Console/Commands/PlantillaDeCorreoFeria.php`,
`tests/Feature/Ferias/ComandosDeContenidoTest.php`.

Firmas exactas:

```php
protected $signature = 'ferias:textos-formulario
    {feria : Identificador de la feria}
    {--archivo= : JSON con descripcion, requisitos y fechasEvento}';
protected $description = 'Muestra o guarda (versión nueva) los textos del formulario público de una feria.';

protected $signature = 'ferias:plantilla-correo
    {feria : Identificador de la feria}
    {evento : confirmar_inscripcion, inscripcion_confirmada, puesto_asignado o recordatorio}
    {--archivo= : JSON con asunto y cuerpo}
    {--vista-previa : Muestra el asunto y el HTML sin guardar}';
$description = 'Muestra, previsualiza o guarda (versión nueva) la plantilla de correo de un evento de una feria.';
```

Comportamiento (argumentos leídos como texto, ver `tests/Feature/ArgumentosDeLosComandosTest.php`):
- `feria` que no es string o no cumple `AutorizacionDeFeria::FERIA` → error `Identificador de feria inválido.` → FAILURE.
- `repo->feria()` null → `No encontramos esa feria.` → FAILURE (Firestore caído: `No pudimos cargar la feria.` → FAILURE).
- `evento` con `EventoDeCorreo::tryFrom` null → `Evento desconocido. Usa: confirmar_inscripcion, inscripcion_confirmada, puesto_asignado, recordatorio.` → FAILURE.
- Sin `--archivo`: imprime la vigente como JSON (`JSON_PRETTY_PRINT|JSON_UNESCAPED_UNICODE`) o
  `Sin textos personalizados.` / `Sin plantilla personalizada: se usa la institucional.` → SUCCESS.
- `--archivo`: debe existir, ser legible y pesar ≤ 65536 bytes (si no: `No se pudo leer el archivo.`); `json_decode` a
  array (si no: `El archivo no es un JSON válido.`). Errores de validación: cada mensaje con `$this->error()` → FAILURE.
- Guardado: `creado_por = 'artisan'`; mensaje `Textos guardados: versión N.` / `Plantilla guardada: versión N.`
- `--vista-previa` (requiere `--archivo`): imprime `Asunto: …` y el HTML; NO guarda.

TEST COMPLETO `tests/Feature/Ferias/ComandosDeContenidoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Ferias\Contenido\ContenidoDeFeria;
use App\Ferias\Contenido\EventoDeCorreo;
use App\Ferias\Contratos\RepositorioFerias;
use App\Models\PlantillaDeCorreoVersion;
use App\Models\TextoDeFormularioVersion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

function archivoJsonContenido(array $datos): string
{
    $ruta = tempnam(sys_get_temp_dir(), 'ferias-contenido-');
    file_put_contents($ruta, json_encode($datos, JSON_UNESCAPED_UNICODE));

    return $ruta;
}

beforeEach(function () {
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->definirFeria('f1', ['nombre' => 'Feria de Primavera', 'activa' => true]);
    app()->instance(RepositorioFerias::class, $this->repo);
});

it('guarda los textos del formulario desde un archivo y los muestra', function () {
    $this->artisan('ferias:textos-formulario', ['feria' => 'f1'])
        ->expectsOutput('Sin textos personalizados.')->assertSuccessful();

    $this->artisan('ferias:textos-formulario', ['feria' => 'f1', '--archivo' => archivoJsonContenido([
        'descripcion' => 'Feria de emprendedores', 'requisitos' => ['Cédula vigente'], 'fechasEvento' => '7 de diciembre',
    ])])->expectsOutput('Textos guardados: versión 1.')->assertSuccessful();

    expect(TextoDeFormularioVersion::query()->firstOrFail()->creado_por)->toBe('artisan')
        ->and($this->repo->textosPublicados['f1']['version'])->toBe(1);
});

it('rechaza el consentimiento, la feria inexistente y el identificador inválido', function () {
    $this->artisan('ferias:textos-formulario', ['feria' => 'f1', '--archivo' => archivoJsonContenido(['consentimiento' => 'x'])])
        ->expectsOutput('El texto de consentimiento no es editable: lo fija la versión del aviso de privacidad.')
        ->assertFailed();

    $this->artisan('ferias:textos-formulario', ['feria' => 'no-existe'])
        ->expectsOutput('No encontramos esa feria.')->assertFailed();

    $this->artisan('ferias:textos-formulario', ['feria' => '../f1'])
        ->expectsOutput('Identificador de feria inválido.')->assertFailed();

    expect(TextoDeFormularioVersion::query()->count())->toBe(0);
});

it('previsualiza sin guardar y guarda la plantilla', function () {
    $archivo = archivoJsonContenido(['asunto' => 'Puesto en {feria}', 'cuerpo' => 'Hola {nombre}']);

    $this->artisan('ferias:plantilla-correo', ['feria' => 'f1', 'evento' => 'puesto_asignado', '--archivo' => $archivo, '--vista-previa' => true])
        ->expectsOutput('Asunto: Puesto en Feria de Primavera')->assertSuccessful();

    expect(PlantillaDeCorreoVersion::query()->count())->toBe(0);

    $this->artisan('ferias:plantilla-correo', ['feria' => 'f1', 'evento' => 'puesto_asignado', '--archivo' => $archivo])
        ->expectsOutput('Plantilla guardada: versión 1.')->assertSuccessful();

    expect(app(ContenidoDeFeria::class)->plantillaVigente('f1', EventoDeCorreo::PuestoAsignado)?->asunto)->toBe('Puesto en {feria}');
});

it('rechaza un evento desconocido y una plantilla con RUT', function () {
    $this->artisan('ferias:plantilla-correo', ['feria' => 'f1', 'evento' => 'consentimiento'])
        ->expectsOutput('Evento desconocido. Usa: confirmar_inscripcion, inscripcion_confirmada, puesto_asignado, recordatorio.')
        ->assertFailed();

    $this->artisan('ferias:plantilla-correo', ['feria' => 'f1', 'evento' => 'recordatorio', '--archivo' => archivoJsonContenido(['asunto' => 'A', 'cuerpo' => '{rut}'])])
        ->expectsOutput('La variable {rut} no está permitida: el RUT no viaja por correo.')
        ->assertFailed();

    $this->artisan('ferias:plantilla-correo', ['feria' => 'f1', 'evento' => 'recordatorio'])
        ->expectsOutput('Sin plantilla personalizada: se usa la institucional.')->assertSuccessful();
});
```

Verificación:
- Rojo: `verificar.sh api-textos-notificaciones 5 --rojo 'TA tests/Feature/Ferias/ComandosDeContenidoTest.php'`.
- Verde: `verificar.sh api-textos-notificaciones 5 'TA tests/Feature/Ferias/ComandosDeContenidoTest.php tests/Feature/ArgumentosDeLosComandosTest.php tests/Feature/ConsoleCommandsTest.php'` → verde.
- PHPStan → `[OK] No errors`.

Criterios: el comando y el endpoint comparten servicio y validación; nada se guarda con errores.

## Tarea 6 — Verificación final

Desde la raíz del worktree, todo registrado con `verificar.sh api-textos-notificaciones final`:
1. `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh textos` (suite completa) → verde
   (los omitidos por dependencias externas se aceptan solo si ya se omitían antes de este plan).
2. PHPStan completo (comando de arriba) → `[OK] No errors`.
3. `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh textos --pint` → sin cambios.
4. `red-team-fuzzer .` → salida 0 (salida 1 = hallazgo alto: corregir).
5. `universal-pattern-detector --with-semgrep .` → salida 0.
6. `git diff --stat feature/claude-api-integracion-20261106...HEAD` adjunto al reporte: solo los archivos de este plan.
7. Entrada en `CHANGELOG.md` (sección sin publicar): «Textos del formulario y plantillas de correo por feria, versionados,
   con lista blanca de variables y respaldo a la institucional; ability `ferias:configurar`».

Este repo no tiene `app/` de Astro ni Rules: la comparación de reglas y `npm run build` del brief general NO aplican a
este frente (es la API). Si `npm run build` existiera para assets del panel y el diff no tocó `resources/`, no se corre.

## Fuera de alcance

- Front (`venta-puestos`): pantalla de administración, uso de los textos en el formulario público, regla de Firestore
  `allow get: if true` para `inscripciones_publicas_textos/{feriaId}` y la corrección de `Inscritos.jsx:362`
  (`setDoc` sin `merge`). La vista previa devuelve HTML: el panel debe mostrarlo en un `iframe` con `sandbox` y `srcdoc`.
- Permiso granular «Gestión de Ferias» del admin: hoy `UsuarioOperativo` no lo trae; se autoriza por rol (admin/devs).
- Restaurar una versión anterior con un botón (hoy: volver a guardar el contenido anterior crea una versión nueva) y
  listado de historial por endpoint.
- Registrar qué versión de plantilla salió en cada envío (`voucher_envios`/`recordatorio_envios`).
- Editar el texto de consentimiento o el aviso de privacidad (legal, versionado en código).
- Cambiar la puerta legal del recordatorio (`config/ferias.php` `versiones_aprobadas`) o crear un «recordatorio de pago» distinto del recordatorio previo.
- Despliegue, migraciones en producción, push o PR.

PLAN_LISTO
