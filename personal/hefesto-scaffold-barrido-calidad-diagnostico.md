# hefesto-scaffold — diagnóstico de calidad (barrido, solo lectura)

- Fecha: 2026-12-01
- Base analizada: `origin/develop` @ `a62d497aa966e27734c01b855bd912628aacaee0`
- Worktree: `~/ai-worktrees/hefesto-barrido-calidad` (detached, sin cambios)
- Estado: **PARCIAL**. El sistema mató `composer install` y los escáneres por falta de memoria
  (después de ~45 min en cola de `carga-segura`; disponible 5 GB, carga 31–44). No se relanzaron
  porque había menos de 8 GB disponibles. Por eso **no hay vendor**: PHPStan, Pint,
  `red-team-fuzzer` y `universal-pattern-detector` **NO se corrieron**.

## Lo que se corrió

| Paso | Comando | Salida |
|---|---|---|
| 1 | `phpstan analyse` | NO CORRIDO (sin vendor). No existe `phpstan-baseline.neon`: 0 entradas de baseline; solo hay 5 `ignoreErrors` acotados en `phpstan.neon` |
| 2 | `pint --test` | NO CORRIDO (sin vendor) |
| 3 | `red-team-fuzzer .` / `universal-pattern-detector --with-semgrep .` | NO CORRIDOS (los mató la presión de memoria antes de arrancar) |
| 4a | `composer audit --locked` | **rc=1, 18 avisos, todos de Filament** (bloqueado en v5.11.0) |
| 4b | `npm audit --omit=dev` | rc=0, `found 0 vulnerabilities` |
| 5 | Revisión estática N+1/sin paginar (app/) | sin hallazgos concretos |
| 6 | Revisión estática de seguridad (app/, generador/, tools/) | 1 hallazgo bajo |

## Hallazgos

| Sev. | Archivo:línea | Evidencia | Arreglo propuesto |
|---|---|---|---|
| ALTA | `composer.lock` (filament/* v5.11.0) | `composer audit` rc=1: 18 avisos del 2026-11-28, corregidos en <5.12.1. Incluyen «Mounted action authorization can be bypassed» (actions/tables/schemas), «RichEditor attachment authorization bypasses may expose private files», «RichEditor mention attributes can be used for stored XSS», «Bundled Livewire requests can mix panel tenancy context», «Malformed login input can disclose registered email addresses» y «Queued email verification…» | `composer update "filament/*" --with-all-dependencies` acotado a ≥5.12.1 (excluir mayores con `--with`), luego PHPStan, Pest y humo del panel. Lo heredan todos los proyectos generados |
| BAJA | `app/Http/Controllers/OnboardingController.php:132` | `reset()` deja borrar el progreso de **otro** usuario (`user_id`) con el permiso `view_any_onboarding::tour`, que es de lectura | Exigir un permiso de escritura (`update_onboarding::tour` o policy `OnboardingProgressPolicy::delete`) para el `user_id` ajeno |

## Revisado y descartado (sin vector concreto)

- **N+1 / sin paginar:** `AutoFilamentApiController.php:52` (limit 500) y `:155` (`forPage`, tope 200);
  `MovimientoReciente.php:61` (`with(['causer','subject'])` + `limit`); `BuscadorDePersonas.php:57`
  (`limit`); las columnas de relación de Filament (`user.name`, `roles.name`, `causer.name`) las carga
  Filament con eager load. `GeocodeAddresses.php:56` y `ManageHeadlessTokenCommand.php:88` son comandos
  de consola, no listados web (el primero con `--limit=50` por defecto).
- **SSRF:** todas las llamadas salientes (`Geocoder`, `CloudflareGitRebuilder`, `VerificadorDeFiltraciones`)
  usan host fijo o de `config/.env`; ninguna URL viene del cliente. `ApiPersonaResolver` está comentado.
- **IDOR / API headless:** `allowed_resources` vacío por defecto (fallo cerrado), `excluded_resources`
  quita users/activities/tokens, escritura solo con scope `write:cms`
  (`EnsureVpnOrTunnelAccess.php:97`) y con allowlist `writable_resources`; `serializeRecord` filtra
  `hidden` y atributos sensibles. `HeadlessApiTokenResource` solo tiene página List (protegida por `canViewAny`).
- **SQL crudo:** solo `selectRaw` literal (`ActividadReciente.php:60`) y `SAVEPOINT` literales (`VaciarTablas.php`).
- **`{!! !!}`:** único caso `components/sitio/seo.blade.php:49`, `json_encode` con `JSON_HEX_TAG|AMP|APOS|QUOT`: seguro.
- **Ejecución de comandos en tools/:** `aplicar-frontend-inertia-react.php:509` y `repos-locales.php:132`
  escapan rutas con `escapeshellarg` y los nombres de paquete son literales del propio script.

## Pendiente (requiere relanzar con memoria libre)

1. `~/bin/carga-segura barrido-composer -- composer install --no-interaction --no-scripts`
2. `phpstan analyse --memory-limit=2G --no-progress --error-format=raw`, `pint --test`
3. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
