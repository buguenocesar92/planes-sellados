# Plan: la clave de la huella falla cerrado y el correo de solo espacios va a la llave fija (ferias-api-graneros, 2026-10-29)

## Diagnóstico
Verificación adversarial del slug `huella-v2-2026-10-29` (aprobado):
1. `app/Support/Seguridad/HuellaDeCuenta.php:36-49`: la clave solo rechaza `''`; acepta `'   '` y `'base64:'` (HMAC con clave trivial). La especificación del ecosistema (`/tmp/claude-1000/-home-cesar-Dev/09acec04-772c-4e99-8bc1-27a0f4c55a2c/scratchpad/spec-huella-v2.md` §1) pide rechazarlas.
2. `app/Filament/Pages/Auth/Ingresar.php:239` y `app/Listeners/RegistrarAcceso.php:72` (verifica las líneas): `trim()` no quita NBSP/BOM, así que un correo de solo NBSP calcula una huella compartida en vez de ir a la llave fija / no guardar huella.
IMPORTANTE: este repo ya tiene `cuenta_hash` guardados. NO se cambia la fórmula ni `normalizar()` para correos sin espacios Unicode: las huellas existentes deben seguir coincidiendo.

## Tarea 1: la clave falla cerrado
- Test primero: APP_KEY `''`, null, `'   '`, `'base64:'`, `' base64: '` → `RuntimeException` sin el valor en el mensaje; vector fijo existente (`tests/.../HuellaDeCuentaTest.php:80`) sigue igual.
- Código mínimo en la lectura de la clave.

## Tarea 2: correo vacío tras quitar espacios Unicode
- Test primero: correo de solo NBSP/BOM/em-space → `Ingresar` usa `acceso-panel:cuenta:sin-correo` y el listener no guarda `cuenta` ni `cuenta_hash`. Correo normal → misma huella que hoy (vector fijo).
- Código: una función (en el helper o privada) que decide "correo utilizable" con `preg_replace('/[\p{Z}\x{00A0}\x{FEFF}]+/u', '', $c)` no vacío; NO cambia lo que se hashea.

## Verificación
Pint, PHPStan nivel 8 y Pest de los archivos tocados (más la suite si el entorno lo permite) con MariaDB desechable `mariadb:11` de nombre y puerto únicos, detenido al terminar. Salidas a `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commits por tarea con `git commit --only`, en español, sin atribución a IA. (en este repo el Pest funciona con `env DB_HOST=127.0.0.1 DB_PORT=8002 PATH=/tmp/php85-path:$PATH vendor/bin/pest`; si 8002 no responde, MariaDB desechable en 127.0.0.1:13551 y Redis desechable en 127.0.0.1:36998, detenidos al terminar; los commits también con `PATH=/tmp/php85-path:$PATH` para el pre-commit).

## Fuera de alcance
Cambiar la fórmula o la normalización del HMAC, migrar en producción, publicar.

PLAN_LISTO
