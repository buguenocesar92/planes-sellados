# hefesto/laravel-shared

Base compartida de los sistemas Laravel de **Hefesto**. Reúne lo que de otro modo
quedaría copiado en cada sistema —y habría que arreglar en cada copia—:

- el **módulo de privacidad** de la Ley 21.719 (registro de actividades de
  tratamiento, consentimiento por finalidad, derechos ARCOP con plazo legal,
  retención con supresión efectiva, bloqueos y brechas);
- **correo por Microsoft Graph** como mailer de Laravel;
- **cifrado en reposo** que tolera filas heredadas en claro;
- **candados de seguridad** que se cablean solos (credenciales de plantilla en
  producción, segundo factor, permisos bajo Octane, trazas que no salen del país);
- piezas de panel Filament (políticas y páginas base de auditoría y onboarding),
  utilidades de RUT, idempotencia de peticiones y decodificación acotada de
  imágenes.

Paquete privado y propietario: ver [`LICENSE`](LICENSE).

## Requisitos

- PHP ^8.4
- `illuminate/*` ^11, ^12 o ^13 (no fija Laravel entero)
- `laravel/prompts` (dependencia dura, para los comandos interactivos)
- `spatie/laravel-activitylog` (dependencia dura, para la trazabilidad de
  accesos de la Ley 21.719)

`filament/filament` y `spatie/laravel-permission` son **`suggest`, nunca
`require`**: un sistema Blade puro puede consumir `Privacidad` y `Correo` sin
instalarlos. Solo las páginas y políticas de panel (`Auditoria\*`,
`Onboarding\*`) los necesitan.

`spatie/laravel-activitylog` es distinto: sin él no hay trazabilidad de
accesos, y eso no puede quedar en manos de quien instala el paquete (un
sistema que cree que audita y no audita es peor que uno que no audita). Si la
dependencia falta en una instalación, el arranque falla con un mensaje que dice
qué instalar.

## Instalación

El paquete no está en Packagist. Se instala desde su repositorio privado con un
repositorio `vcs` en el `composer.json` del sistema:

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/buguenocesar92/hefesto-laravel-shared.git",
            "no-api": true
        }
    ]
}
```

```bash
composer require hefesto/laravel-shared:^0.1
```

- **`"no-api": true`**: sin eso Composer resuelve por la API de GitHub y pide un
  token personal. Con `no-api` usa la credencial de git del equipo o del runner.
- **Nunca pegar un token** en `composer.json`, en el `.env` ni en un ejemplo.
- El paquete está en 0.x: `^0.1` **no** sube de minor. Para pasar a 0.2 hay que
  editar el constraint a mano.

Para desarrollo local junto a otros paquetes Hefesto, un repositorio `path`:

```json
{ "type": "path", "url": "../hefesto-laravel-shared", "options": { "symlink": true } }
```

## Qué hace el provider al instalarse

`Hefesto\Shared\HefestoSharedServiceProvider` se autodescubre y cablea solo:

- **Comprueba las credenciales de plantilla** (`CredencialesDePlantilla::comprobar()`):
  en producción, si el `.env` sigue con una contraseña de ejemplo, el arranque
  falla con un mensaje que nombra la variable (nunca el valor configurado).
- **Carga las migraciones** del módulo de privacidad (`loadMigrationsFrom`, no se
  publican): actualizar el paquete propaga el esquema con un `migrate`.
- **Fusiona la configuración**: el mailer `graph` en `mail.mailers.graph`, más
  `privacidad`, `credenciales-de-plantilla`, `datos-operativos` e `idempotencia`.
- **Enlaza dos contratos por defecto**, sustituibles:
  `RegistroDeEvidencia → BitacoraEnBaseDeDatos` y
  `ResuelveTitularesVencidos → NingunTitularVencido`.
- **Registra el transporte de correo `graph`**.
- **Agenda la retención** (`withoutOverlapping()` + `onOneServer()`) **solo si**
  el sistema declaró `PRIVACIDAD_RETENCION_HORA`. Sin esa clave no se agenda nada:
  instalar un paquete no pone a correr un proceso destructivo.
- **Registra los comandos** (solo en consola).

## Qué expone

Todo cuelga de `Hefesto\Shared\`.

| Namespace | Qué hay |
|---|---|
| (raíz) | `RutHelper`, `RutValido`, `Coordenadas`, `Assets`, `SystemNotification`, `MfaCodeNotification` |
| `helpers.php` | `asset_versionado()` global (URL de asset versionada por mtime) |
| `Casts\` | `EncryptedSeguro`: cifra en reposo y lee en claro las filas heredadas |
| `Errores\` | `ReporteDeErrores`: rechaza DSN de Sentry SaaS; las trazas no salen del país |
| `Seguridad\` | `CredencialesDePlantilla`, `PermisosBajoOctane`, `SegundoFactorEnProduccion`, `PermisosHuerfanos` |
| `Testing\` | `ContratoDeEnvExample` + `AssertEnvExampleCompleto`, `AssertPermisosNoSeQuedanPegados`, `AssertSegundoFactorNoSeRegala`, `AssertNingunPermisoHuerfano` (PHPUnit puro) |
| `Http\Middleware\` | `AccionIdempotente`: `Idempotency-Key` en POST reintentables, aislado por usuario + método + ruta |
| `Imagen\` | `DecodificadorAcotado::preparar()` → `ImagenPreparada`: tope de bytes y megapíxeles antes de GD, solo JPEG/PNG/WebP, re-codificada sin metadatos |
| `Sso\` | `SsoClaims`: lectura de claims OIDC (correo verificado, RUT canónico, roles por cliente) |
| `Correo\` | `TransporteGraph` y `ConfiguracionDeCorreo` |
| `Health\` | `SaludEcosistema`: base de datos y cola en formato normalizado, ampliable con `conExtra()` |
| `Privacidad\` | El módulo de la Ley 21.719. **Ver [`docs/privacidad/modulo.md`](docs/privacidad/modulo.md)** |
| `Auditoria\` | `RolePolicy`, `ActivityPolicy`, `Pages\ListActivitiesBase` (Filament + spatie) |
| `Onboarding\` | `OnboardingTourPolicy`, `Pages\{List,Edit,Create}OnboardingTourBase` (Filament) |
| `Console\` | `correo:configurar`, `correo:probar`, `env:clean-data` |

## Uso

### Privacidad (Ley 21.719)

```bash
php artisan migrate
php artisan vendor:publish --tag=privacidad-config
php artisan vendor:publish --tag=privacidad-stubs   # plantillas de EIPD, política y brechas
```

```dotenv
PRIVACIDAD_SISTEMA=clientes
PRIVACIDAD_RESPONSABLE="Empresa Ejemplo SpA"
PRIVACIDAD_CONTACTO=privacidad@example.com
PRIVACIDAD_DELEGADO=
PRIVACIDAD_DISCO_EVIDENCIA=local
PRIVACIDAD_RETENCION_HORA=03:30
```

Cada sistema aporta sus contratos (`TitularDeDatos` en el modelo del titular,
`ResuelveTitularesVencidos`, `PropagaSupresion`) y siembra sus finalidades. El
manual completo —qué exige cada contrato, por qué un bloqueo no detiene nada por
sí solo y los límites declarados— está en
[`docs/privacidad/modulo.md`](docs/privacidad/modulo.md). Leerlo antes de adoptar.

```bash
php artisan privacidad:diagnostico                 # qué falta para estar en regla
php artisan privacidad:rat [--json]                # registro de actividades
php artisan privacidad:aplicar-retencion [--ejecutar]
php artisan privacidad:cifrar-texto-libre [--ejecutar]
```

### Correo por Microsoft Graph

```dotenv
MAIL_MAILER=graph
```

```bash
php artisan correo:configurar   # pide tenant, cliente, secreto y remitente
php artisan correo:probar --a=alguien@example.com
```

### `.env.example` completo

```php
// tests/Feature/EnvExampleCompletoTest.php
use Hefesto\Shared\Testing\AssertEnvExampleCompleto;

uses(AssertEnvExampleCompleto::class);

it('.env.example documenta todo lo que config/ lee', function () {
    $this->assertEnvExampleCompleto();
});
```

### Credenciales de plantilla propias

```php
// config/credenciales-de-plantilla.php
use Hefesto\Shared\Seguridad\CredencialesDePlantilla;

return [
    'valores' => [
        ...CredencialesDePlantilla::POR_OMISION,
        [
            'queEs' => 'contraseña del panel de reportes',
            'config' => 'reportes.password',
            'valorDePlantilla' => 'reportes_demo',
            'variableEnv' => 'REPORTES_PASSWORD',
        ],
    ],
];
```

### Lo publicable

```bash
php artisan vendor:publish --tag=privacidad-config
php artisan vendor:publish --tag=credenciales-de-plantilla-config
php artisan vendor:publish --tag=datos-operativos-config
php artisan vendor:publish --tag=idempotencia-config
php artisan vendor:publish --tag=privacidad-stubs
```

## Desarrollo

```bash
composer install
composer test           # Pest, SQLite en memoria
composer test:mariadb   # la misma suite contra un mariadb:11 desechable (Docker)
composer test:pgsql     # la misma suite contra un postgres:17 desechable (Docker; requiere pdo_pgsql)
./vendor/bin/pint --test
./vendor/bin/phpstan analyse --memory-limit=1G
composer audit --no-dev --format=plain
```

Los hooks de git del repo (`.githooks/`) corren gitleaks, Pint y PHPStan antes de
commitear: `git config core.hooksPath .githooks`.

**Antes de etiquetar una versión, correr la suite en MariaDB y en PostgreSQL.** SQLite no tipa
columnas ni compila igual algunas consultas JSON: ya hubo un defecto que dejaba
la retención caída en MariaDB con la suite SQLite en verde. PostgreSQL es motor
soportado: el guardia de inmutabilidad instala allí una función plpgsql y su
trigger, y el CI corre la suite también contra él.
