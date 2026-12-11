# Bloqueo — rrhh-ghcr-minusculas, Tarea 1, paso 0c

## Motivo exacto

El `vendor/` de este worktree no corresponde a `composer.lock`: falta `spatie/laravel-passkeys`
(está en `composer.lock:7830`, no existe `vendor/spatie/laravel-passkeys`). Tampoco está en
`~/Dev/muni/rrhh-graneros/vendor`. Además el `php` local es 8.4.28 y el proyecto declara 8.5.

Consecuencia: `tests/Feature/WorkflowDeDespliegueTest.php` arranca la aplicación y muere con
`PHP Fatal error: Trait "Spatie\LaravelPasskeys\Models\Concerns\InteractsWithPasskeys" not found`
(`app/Models/User.php:19`). Pest aborta, `rojo-junit.xml` queda vacío (0 bytes) y el paso 0c sale 1
(registrado en `verificacion.txt`). Las dos líneas de «Verificación» también incluyen ese archivo
Feature, así que tampoco pueden salir 0.

El plan prohíbe `composer install`, Docker y tocar `vendor/` («Reglas»), que son las únicas vías
para dejar un `vendor/` acorde al lock. No es un defecto del test: el corte ocurre al cargar la app.

## Estado

- Paso 0a: verde (candados 2b y 5b pasan sobre la base).
- Paso 0b: rojo registrado; los casos 1, 2, 3, 4 y 5 del test nuevo fallan por aserción, 2b y 5b
  pasan; el archivo Feature no llega a correr (fatal de carga).
- Paso 0c: sale 1 (XML vacío por el fatal).
- Escritos y sin commitear: `tests/Unit/ImagenEnMinusculasTest.php` (nuevo) y el caso reescrito de
  `tests/Feature/WorkflowDeDespliegueTest.php`. `cd.yml` sin tocar.

## Para desbloquear (decisión del arquitecto)

Una de: (a) permitir `composer install` en el worktree (o `## Docker permitido` con la imagen php85),
o (b) apuntar el worktree a un `vendor/` acorde a `composer.lock` y PHP 8.5.
