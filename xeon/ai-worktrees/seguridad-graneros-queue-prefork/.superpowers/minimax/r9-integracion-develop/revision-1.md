Revisión de la ronda 1 de `r9-integracion-develop`: sin ítems de cambio.

**Tarea 1 — reintentos de `SegundoFactorRestablecido`**
- `app/Notifications/Seguridad/SegundoFactorRestablecido.php:34-43` declara `tries = 4`, `backoff = [30, 120, 600]` y `timeout = 60`, con el mismo comentario que `BienvenidaUsuarioNotification.php:14-23`. Nada más cambia en la clase.
- Los valores cumplen lo que mide `ReintentosDeLaColaTest.php:118-159`: `tries` de 3 o más, `backoff` de `tries - 1` esperas crecientes y `timeout` dentro del tope de `supervisor-1`.
- `verificacion.txt` registra el rojo previo (exit 1, con la falta exacta del diagnóstico en la línea 158) y luego el verde (6 passed, exit 0), con el comando del plan.

**Tarea 2 — número de pruebas del README**
- `README.md:54` pasa de `6943+` a `7049+`, el número que pedía el plan.
- `DocumentacionAlDiaTest` queda en 8 passed, exit 0, incluido «el README no declara una cantidad de pruebas ya vencida».

**Verificación final** (los cuatro bloques con inicio, fin y exit 0)
- **Suite completa:** 8908 passed, 13 skipped, 17 deprecated, ningún fallo.
- **PHPStan:** `[OK] No errors` sobre 800 archivos.
- **`red-team-fuzzer .`:** 0 ALTO, 0 MEDIO.
- **`universal-pattern-detector --with-semgrep .`:** 0 ALTO, 0 MEDIO y 17 BAJO. Los 17 caen en archivos que este diff no toca (`UserResource`, `SaludDelSistema`, `AdminPanelProvider`, `RestablecimientoDeSegundoFactor`, `config/horizon.php`), porque el escáner mira la rama contra `59442a3e`.

**Alcance y seguridad**
- El diff toca solo los dos archivos del plan; los dos tests no se modificaron. Son dos commits con los mensajes exactos del plan, sin atribución a IA.
- No hay superficie nueva: ni entrada de usuario, ni rutas, ni secretos. El cambio solo añade política de reintentos a un correo que ya iba por cola.

VEREDICTO: APROBADO
