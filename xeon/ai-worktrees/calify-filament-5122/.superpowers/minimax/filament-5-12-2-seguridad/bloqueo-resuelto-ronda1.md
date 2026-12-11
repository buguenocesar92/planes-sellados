# Bloqueo — Tarea 1, verde de `composer audit`

**Motivo exacto:** el criterio verde de la Tarea 1 («`composer audit --locked --no-dev --format=plain` → salida 0,
No security vulnerability advisories found») no se puede cumplir dentro del alcance del plan.

Tras `composer update "filament/*" --with-dependencies` (resolvió sin conflicto y sin subir ninguna versión mayor),
los avisos de `filament/*`, `league/csv`, `symfony/html-sanitizer` y `symfony/http-kernel` desaparecieron, pero el
audit sigue saliendo con 1 por **4 avisos en 2 paquetes que no son dependencia de Filament** (llegan por
`laravel/framework`):

```
Found 4 security vulnerability advisories affecting 2 packages:
Package: symfony/mailer   CVE-2026-133751  (require_tls bypass por MITM)          afectadas <8.1.12
Package: symfony/mailer   CVE-2026-133755  (respuestas inyectadas tras STARTTLS)   afectadas <8.1.12
Package: symfony/routing  CVE-2026-133746  (UrlGenerator a otro host)              afectadas <8.1.12
Package: symfony/routing  CVE-2026-133754  (placeholder de host a otro host)       afectadas <8.1.12
```
(salida literal completa registrada en `verificacion.txt`, tarea 1, último bloque de `composer audit`).

Esos avisos ya estaban en el rojo (son del 25-nov, anteriores a los de Filament): el CI fallaría por ellos aunque
Filament estuviera al día. Arreglarlos es «subir otras dependencias», que el plan pone fuera de alcance, así que no
lo hice.

**Lo que haría falta** (dry-run, sin escribir nada):
`composer update symfony/mailer symfony/routing --no-interaction --no-scripts --dry-run`
```
Lock file operations: 0 installs, 2 updates, 0 removals
  - Upgrading symfony/mailer (v8.1.10 => v8.1.12)
  - Upgrading symfony/routing (v8.1.11 => v8.2.0)
```
Son parches/menores de Symfony 8, sin conflictos. Decisión del arquitecto: ampliar el alcance de la Tarea 1 con
esos dos paquetes (y repetir el verde del audit) o aceptar el audit con esos avisos.

**Estado del árbol:** `composer.json`, `composer.lock` y los assets de `public/{css,js}/filament/**` regenerados por
`filament:upgrade` quedan modificados **sin commit** a la espera de la decisión. Las demás verificaciones de la
Tarea 1 están en verde (versión de Filament ≥5.12.2, `composer validate --strict`, PHPStan, Pint). La Tarea 2 no se
empezó.
