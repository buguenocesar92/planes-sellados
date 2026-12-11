# Plan: test del reintento fallido en la migración (scaffold, 2026-10-29)

## Diagnóstico
Verificación adversarial del slug `correo-en-log-2026-10-29` (aprobado): `tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php` no cubre "el UPDATE condicionado falla dos veces: la fila se omite, se cuenta como omitida por concurrencia y su contenido queda intacto", camino que el código implementa en `convertir()`. `dispositivos-graneros` tiene ese caso (su test desde la línea ~193): úsalo como modelo.

## Tarea 1: test del reintento fallido
- Agregar el test (debe fallar si se quita la omisión/conteo: compruébalo comentando temporalmente esa rama y anótalo en `verificacion.txt`). Sin cambios de código salvo que el test revele un defecto real; en ese caso corrígelo mínimamente y explícalo.

## Tarea 2: verificación
Pint, PHPStan nivel 8 y Pest del archivo y de la suite con MariaDB desechable `mariadb:11` (nombre y puerto únicos, detenido al terminar). `verificacion.txt` con `tee -a`. Commit `git commit --only`, en español, sin atribución a IA.

## Fuera de alcance
Todo lo demás; publicar.

PLAN_LISTO
