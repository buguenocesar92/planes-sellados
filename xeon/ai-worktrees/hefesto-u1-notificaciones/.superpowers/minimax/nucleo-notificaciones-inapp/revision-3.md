**Revisión ronda 3: nucleo-notificaciones-inapp**

El único ítem de la ronda 2 quedó corregido y no encontré problemas nuevos.

**Ítem 1 de la ronda 2 (`ExigeAlcance` fallaba abierto): corregido.**
- **Código:** `app/Http/Middleware/ExigeAlcance.php:29` trae la condición exacta que se pidió. Un token no nulo solo pasa si es objeto, tiene `can()` y este devuelve `true`. La sesión sin token y el modelo sin `currentAccessToken` siguen pasando, como dice el plan.
- **Test:** `tests/Feature/Notificaciones/ApiDeNotificacionesTest.php:347-362` es el test pedido, sin cambios, y `ayudas.php` no se tocó. Cubre lectura, marcar y borrar, y comprueba que la fila sigue intacta.
- **Rojo real:** en `verificacion.txt:5479-5532` el test nuevo falla por la razón correcta (`Expected response status code [403] but received 200`), con 1 fallido y 29 pasados, exit 1.
- **Verde de la tarea 4:** en `verificacion.txt:5533-5763`, con el comando completo del plan, 201 pasados y exit 0. El test nuevo aparece en verde en la línea 5584.

**Verificaciones finales repetidas** (después del fix, en serie, mismas cadenas del plan, todas con exit 0):

| Verificación | Resultado | Líneas |
|---|---|---|
| Suite Feature | 964 pasados (963 + el nuevo), 23 saltados, 1 risky ya conocido | 5764-7095 |
| Generador | 591 pasados | 7096-7833 |
| PHPStan | sin errores | 7834-7839 |
| Pint | sin cambios | 7840-7842 |
| `red-team-fuzzer` | 0 ALTO, 1 MEDIO (`{!! $cuerpo !!}`, prescrito por el plan y aceptado en la ronda 2) | 7843-7855 |
| `universal-pattern-detector` | 0 ALTO, 0 MEDIO, 8 BAJO de diseño que el plan ya descartó | 7856-7934 |

**Alcance y commit:** `cc5a9170` toca solo las dos rutas pedidas, con mensaje en español que explica el porqué y sin atribución a IA. El árbol está limpio.

**`CARGA_MAX`:** no aparece en ninguna línea de comando de los bloques nuevos. No pude barrer el archivo completo porque esta sesión no tiene búsqueda de texto; el tramo anterior ya lo había revisado la ronda 2.

Sigue pendiente la parada con César que exige el plan antes de fusionar a `develop`: capturas y Playwright de la campana y del perfil en navegador real. No es tarea del constructor ni bloquea esta aprobación.

VEREDICTO: APROBADO
