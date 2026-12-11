# Plan: endurecer la migración de PII y la llave del limitador (ferias-api-graneros, 2026-10-29)

## Diagnóstico
Revisión independiente (Codex) de `fc54069..5d45025`, rama `bugfix/minimax-strix-2026-10-27`:
1. MEDIA `database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php:58-69`: hace `unset($propiedades['cuenta'])` siempre; una `cuenta` que no es string (array/objeto) se pierde y queda `cuenta_hash: null` (`tests/Feature/SeudonimizarCorreosDelRegistroTest.php:123-134` lo fija).
2. MEDIA misma migración, líneas 45-72: `chunkById` + `UPDATE` por fila sin transacción ni condición: una escritura concurrente sobre `properties` entre el SELECT y el UPDATE se pierde.
3. BAJA `app/Filament/Pages/Auth/Ingresar.php:76-79`: `(string) ($this->data['email'] ?? '')` convierte un array en `"Array"` (warning de PHP y llave compartida).
4. BAJA `tests/Feature/ArranqueDeProduccionTest.php:157-160`: solo busca el texto `ArranqueDeProduccion::comprobar();` en el fuente.
Este repo tiene SU PROPIO helper `App\Support\Seguridad\HuellaDeCuenta` (`de()`/`normalizar()`, commit `6282a17`) que ya lanza `RuntimeException` con APP_KEY vacía. NO se cambia su API ni su fórmula: las huellas ya guardadas deben seguir coincidiendo.

## Tarea 1: la migración solo seudonimiza correos de texto y no pisa escrituras concurrentes
- Test primero (rojo): fila con `cuenta` array → queda intacta (sin `cuenta_hash`); fila con `cuenta` string → `cuenta_hash` y sin `cuenta`; simular una escritura concurrente (cambiar `properties` de la fila entre la lectura y la escritura, por ejemplo con un callback de prueba o actualizando la fila antes de reintentar) → la migración no la pisa; `down()` lanza `RuntimeException` (seudonimización irreversible por diseño).
- Código: borrar `cuenta` solo si es string no vacío; `->where('id', $id)->where('properties', $leido)->update([...])`; si afecta 0 filas, releer una vez y reintentar; si vuelve a fallar, omitir y contar. Contador de filas omitidas por tipo y por concurrencia en la salida (sin valores). `down()` lanza.

## Tarea 2: la llave del limitador no convierte arrays en texto
- Test primero: `email` como array, `null` o vacío → llave fija `acceso-panel:cuenta:sin-correo` (o el prefijo vigente + `sin-correo`), sin warning; correo de texto → la misma llave que hoy (vector fijo, para probar que no cambió).
- Código en `Ingresar.php`: si no es string o queda vacío tras `trim`, la llave fija; si no, la actual.

## Tarea 3: el arranque se prueba por comportamiento
- Reemplazar el test textual de `ArranqueDeProduccionTest.php:157-160` por uno que fije una configuración insegura de producción, ejecute el `boot()` real del proveedor y espere la excepción.

## Tarea 4: espacios Unicode (solo si no cambia ninguna huella existente)
- Si `HuellaDeCuenta::normalizar()` no trata NBSP/BOM, agregar la sustitución `preg_replace('/[\p{Z}\x{00A0}\x{FEFF}]+/u', ' ', ...)` ANTES de `trim`, con un test de vector fijo que demuestre que un correo sin espacios Unicode da la misma huella que antes. Si cambiara alguna huella existente, NO lo hagas y déjalo anotado.

## Tarea 5: verificación
Pint, PHPStan nivel 8 y Pest completo con el comando que ya funcionó (`env DB_HOST=127.0.0.1 DB_PORT=8002 PATH=/tmp/php85-path:$PATH vendor/bin/pest`; si 8002 no responde, contenedor desechable `mariadb:11` en 127.0.0.1:13551 y Redis desechable en 127.0.0.1:36998, detenidos al terminar). Salidas reales a `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commits por tarea con `git commit --only`, en español, sin atribución a IA.

## Fuera de alcance
Cambiar la clave o la fórmula del HMAC, migrar en producción, la rama de JWKS, `.github/workflows/`, publicar.

PLAN_LISTO
