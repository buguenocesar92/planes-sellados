# Plan: correo con UTF-8 inválido y NBSP en la llave del limitador (ferias-api-graneros, 2026-10-29)

## Diagnóstico
Verificación adversarial del slug `huella-clave-2026-10-29` (aprobado):
1. BAJA `app/Support/Seguridad/HuellaDeCuenta.php:44` (`utilizable()`): con UTF-8 inválido `preg_replace` devuelve `null` y `null !== ''` da true: se calcula una huella sobre basura en vez de la llave fija.
2. A VERIFICAR: `normalizar()` no unifica NBSP, así que `"a@b.cl\u{00A0}"` da otra llave del limitador que `"a@b.cl"`. Es un bypass del límite por cuenta solo si MariaDB (collation real de `users.email`) considera iguales ambos correos al autenticar.

## Tarea 1: UTF-8 inválido no es utilizable
- Test primero: `utilizable("\xFF")` es false; `Ingresar` usa `acceso-panel:cuenta:sin-correo` y el listener no guarda huella. Código: `preg_replace(...) ?? ''` (o equivalente). Vector fijo de correos normales intacto.

## Tarea 2: comprobar la collation
- Test de Feature con BD (rojo si hay bypass): crear un usuario `persona@ejemplo.invalid`; consultar `User::where('email', "persona@ejemplo.invalid\u{00A0}")->exists()` y, si existe, intentar autenticar con ese correo y la contraseña correcta.
  - Si NO coincide (esperado): deja el test como regresión ("NBSP no autentica a otra cuenta") y no cambies la llave.
  - Si SÍ coincide: NO cambies `normalizar()` (huellas guardadas); en su lugar, rechaza en la validación del formulario de ingreso correos con espacios Unicode (regla de validación) y prueba que ese intento cuenta en el límite de la cuenta real o se rechaza antes de autenticar. Explícalo en `verificacion.txt`.

## Tarea 3: verificación
Pint, PHPStan nivel 8 y Pest completo con `env DB_HOST=127.0.0.1 DB_PORT=8002 PATH=/tmp/php85-path:$PATH vendor/bin/pest` (si 8002 no responde: MariaDB desechable con nombre que incluya el PID y Redis desechable, detenidos al terminar). `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commits `git commit --only` con `PATH=/tmp/php85-path:$PATH`, en español, sin atribución a IA.

## Fuera de alcance
Cambiar `normalizar()` o la fórmula del HMAC, migrar en producción, publicar.

PLAN_LISTO
