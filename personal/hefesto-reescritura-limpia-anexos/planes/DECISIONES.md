# Reescritura limpia de hefesto/laravel-shared y del panel ARCOP: decisiones del arquitecto (23-nov)

## Sala limpia
- El constructor trabaja en un repo SIN historia (`/tmp/ai-worktrees/limpio/<repo>`) dentro de un sandbox bwrap que oculta
  `~/Dev`, los demás worktrees, la caché de composer, `~/.ssh`, `~/.config/gh`, el socket de docker y las transcripciones.
  Solo recibe el plan. Nunca ve el paquete actual, el código municipal ni los consumidores.
- Por eso el plan tiene que ser AUTOCONTENIDO: firmas, nombres de tablas/columnas, claves de config, valores de enum,
  mensajes visibles que los consumidores asertan, y los tests de aceptación COMPLETOS. Nada de "ver repo X".
- Los planes NO copian cuerpos de métodos del paquete actual ni del municipal (no los conocemos en esta fase; los
  contratos salen de los consumidores). Los tests de aceptación se escriben nuevos, de caja negra.
- Prohibida la palabra «muni»/«municipal»/«Graneros» en código, comentarios, nombres y textos.

## Paquete hefesto/laravel-shared
- Versión nueva **1.0.0** (rompe con 0.x a propósito; la adopción por los consumidores es un carril aparte).
- PHP `^8.4`; `illuminate/*` `^12.0|^13.0`; `spatie/laravel-activitylog` `^4.12` duro; Filament `^5.10.1` y
  `spatie/laravel-permission` `^7.0` solo en `require-dev` + `suggest` (+ `conflict filament <5.10.1`).
  Dev: `orchestra/testbench` `^10|^11`, `pestphp/pest` `^4`, `larastan/larastan` `^3.11`, `laravel/pint` `^1.18`.
- Namespace raíz `Hefesto\Shared\`, mismos FQCN públicos que listan los contratos. Provider auto-descubierto
  `Hefesto\Shared\HefestoSharedServiceProvider`.
- Tablas y columnas: las que los contratos muestran que los consumidores tocan, con esos nombres exactos.
  Migraciones idempotentes (`if (! Schema::hasTable(...))` / `hasColumn`), con timestamps `2026_08_01_*` a
  `2026_08_31_*` (deben correr ANTES de `2026_09_03`), compatibles SQLite y MariaDB.
- Unión de contratos ^0.1 y ^0.2: `BuscaTitulares` declara `comoSeBusca()`.
- Toda negativa del módulo ARCOP hereda de `SolicitudRechazada`.
- Bindings: `RegistroDeEvidencia` → escritura en base de datos. `BuscaTitulares` y `VerificadorIdentidad` NO se
  enlazan: el adoptante decide cómo se busca y cómo se verifica la identidad; el panel lanza `AdoptanteIncompleto` si
  faltan (contrato E caso 51) y el paquete nunca da por verificada una identidad por su cuenta.
  `PropagaSupresion` sí se enlaza con `bindIf` a un propagador que no propaga nada y lo declara: la supresión queda
  «solo local» (`SupresionSoloLocal`), que es un desenlace legítimo y visible. (Corrección del arquitecto, 23-nov.)
- Enums respaldados por string, valores snake_case en español sin tildes (`en_tramite`, `acogida_parcial`, ...).
  Número exacto de casos según el contrato (hay `match` sin `default` en los consumidores).
- `ActivityPolicy` mantiene `update_activity`/`delete_activity` por permiso (compatibilidad con los tests de los 4
  consumidores); se informa a César el choque con la trazabilidad.
- `ReporteDeErrores`: compatible con los casos de los consumidores; se informa a César el riesgo (lista negra corta).
- `SegundoFactorEnProduccion`: vigila `mfa.*` y `hefesto-mfa.*`; si existen ambas revisa las dos y nombra la que falla.
- Calidad: PHPStan nivel 8 (larastan) sin baseline, Pint, Pest en SQLite en memoria. MariaDB se prueba en el CI del Xeon.
- CI: `.github/workflows/ci.yml` con `runs-on` estándar del Xeon:
  `${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}`,
  PHP 8.4, jobs: pint+phpstan+pest (sqlite) y pest contra servicio MariaDB 11.

## Carriles (cada uno 1..n planes de ≤ ~25 KB de diff; slug `rl-<carril>-<n>`)
- **L0 base**: esqueleto (composer.json, provider, TestCase testbench, pest/phpstan/pint, CI, README, CHANGELOG,
  LICENSE propietaria), config `privacidad.php` con `sistema`, `disco_evidencia`, `plazo_respuesta_dias` (30),
  interfaces `Privacidad\Contratos\{TitularDeDatos, BuscaTitulares, RegistroDeEvidencia}`, `Privacidad\Bitacora`,
  `Privacidad\Modelos\EntradaBitacora` y la tabla `privacidad_bitacora`, y el binding de `RegistroDeEvidencia`.
- **L1 núcleo** (contrato A sin lo de L0). **L2 auditoría/onboarding** (B). **L3 consentimiento** (C sin lo de L0).
  **L4 ARCOP** (D). L1-L4 parten del commit final de L0 y corren en paralelo, cada uno en su worktree.
- **L5 panel ARCOP** (E): repo limpio aparte `/tmp/ai-worktrees/limpio/hefesto-laravel-arcop-panel`, depende del
  paquete limpio por repositorio `path`.
