**Revisión ronda 4: nucleo-notificaciones-inapp**

No hay nada que corregir: `diff-incremental.patch` está vacío, el árbol está limpio y `cc5a9170` sigue siendo el último commit, así que el código es el mismo que aprobó la ronda 3.

**Ítems de la revisión anterior:** la ronda 3 no dejó ninguno abierto. Volví a comprobar su único punto, el fallo abierto de `ExigeAlcance`:
- **Código:** `app/Http/Middleware/ExigeAlcance.php:29` solo deja pasar un token no nulo si es objeto, tiene `can()` y este devuelve `true`. La sesión sin token y el modelo sin `currentAccessToken` siguen pasando, como dice el plan.
- **Test:** `tests/Feature/Notificaciones/ApiDeNotificacionesTest.php:347-362` cubre lectura, marcar y borrar, y comprueba que la fila queda intacta.
- **Rojo y verde:** en `verificacion.txt:5479-5532` falla por la razón correcta (`Expected response status code [403] but received 200`, exit 1); en `5533-5763` pasa con el comando completo de la tarea 4 (201 pasados, exit 0).

**Relectura independiente de la zona sensible** (contra el plan, no contra la ronda 3):
- **IDOR:** `NotificacionesController::destinatario()` (`:101-107`) saca a la persona solo de `$request->user()`; ningún método lee tenant ni identificador de persona de la petición. `EliminarNotificacion` corta lo que no es UUID, usa `Notificacion::de()` y además consulta `pertenece()`.
- **Aislamiento:** `Notificacion::de()` (`app/Notificaciones/Modelos/Notificacion.php:19-28`) filtra por clase, clave y tenant estricto. `CampanaDelPanel::getNotificationsQuery()` pasa por esa misma consulta y los métodos llevan `#[Unexposed]`.
- **Rutas:** las siete de `app/Http/RutasDeNotificaciones.php` llevan su alcance (`read` o `write`) como en la tabla del plan, las literales van antes de `{id}` y `{id}` usa `whereUuid`.
- **Inyección en el correo:** `AvisoEnApp::sinMarkdown()` escapa `<`, `>` y los caracteres de Markdown antes del `{!! !!}`, tal como prescribe el plan. Es el único MEDIO de `red-team-fuzzer` y está aceptado.
- **Preferencias:** `PreferenciasDeNotificaciones` toma a la persona de `Auth::user()` y lo crítico se rechaza en `CambiarPreferencia`, igual que por la API.
- **Poda:** `DepurarNotificaciones` pone `limit(self::LOTE)` en cada `DELETE` y un plazo ≤ 0 apaga la regla.
- **Secretos:** no hay ninguno en el código que leí.

**Verificaciones finales** (mismas cadenas del plan, en el orden pedido, todas con exit 0):

| Verificación | Resultado | Líneas |
|---|---|---|
| Suite Feature | 964 pasados, 23 saltados, 1 risky | 5764-7095 |
| Generador | 591 pasados, 1 risky | 7096-7833 |
| PHPStan | sin errores | 7834-7839 |
| Pint | sin cambios | 7840-7842 |
| `red-team-fuzzer` | 0 ALTO, 1 MEDIO | 7843-7855 |
| `universal-pattern-detector` | 0 ALTO, 0 MEDIO, 8 BAJO de diseño que el plan ya descartó | 7856-7934 |

**Lo que no revisé:**
- **`CARGA_MAX`:** no aparece en ninguna línea de comando de los bloques desde la 5479, que leí una por una. No pude barrer el archivo entero porque esta sesión no tiene búsqueda de texto; el tramo anterior lo cubrió la ronda 2.
- **Archivos no releídos:** `MarcarLeida`, `NotificacionPolicy`, `MensajeEnApp`, `NotificacionResource`, las vistas Blade y las migraciones. Tampoco leí las tareas 2 a 5 del plan (líneas 833-1959). No cambiaron desde las rondas que los revisaron.

**Alcance y commits:** siete commits, uno por tarea más el fix, con mensajes en español que explican el porqué y sin atribución a IA. `log.txt` no muestra `composer.json`, `package.json`, presets ni workflows tocados.

Sigue pendiente la parada con César que exige el plan antes de fusionar a `develop`: Playwright y capturas de la campana y del perfil en navegador real. No es tarea del constructor ni bloquea esta aprobación.

VEREDICTO: APROBADO
