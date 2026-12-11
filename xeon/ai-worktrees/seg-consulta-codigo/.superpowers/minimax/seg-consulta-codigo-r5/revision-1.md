**Revisión de `seg-consulta-codigo-r5`, ronda 1: sin ítems de CAMBIOS.**

## Cumplimiento del plan

**Tarea 1 — historial cifrado**
- `app/Http/Controllers/DenunciaCiudadanaController.php:101-109` llama a `Inertia::encryptHistory()` solo cuando `$recibida?->codigo !== null`. El API existe en la versión instalada (`vendor/inertiajs/inertia-laravel/src/ResponseFactory.php:210`).
- Es el único punto Inertia que lleva código. `DenunciaDesdeLaPwaController.php:35` manda `recibida => null`, y la emergencia no es Inertia (JSON o Blade), así que la cláusula «la de emergencia si es Inertia» no aplica.
- **i1** (`tests/Feature/Publico/ComprobanteConCodigoTest.php:239-248`) hace POST y GET reales y exige `page.encryptHistory === true` con `recibida.codigo` no vacío. Prueba el comportamiento: los dos bloques `--rojo` lo muestran fallando antes de la implementación.
- **i2** (`:250-258`) fija el valor de hoy para la página sin comprobante: sin la clave `encryptHistory` y `recibida` en null.
- `clearHistory()` no hace falta: no hay cierre de flujo y el código es un flash de una sola petición.

**Tarea 2 — test de sesión y spec**
- `ComprobanteConCodigoTest.php:98-121` quedó igual a la versión de emergencia: driver `database`, lee la fila de `sessions` ya guardada, exige que contenga el cifrado y que no contenga el código ni su forma normalizada. Ya no pasa siempre.
- El spec corrige la frase del `replaceState` (§6, líneas 177-179) y agrega el riesgo residual con las dos mitigaciones pedidas (§12, líneas 323-328). La referencia «§12» apunta a la sección correcta.

**Alcance, seguridad y commits**
- El diff toca tres archivos, todos del plan. No toca `MAIL_MAILER` ni el canje.
- No hay secretos, entradas nuevas del cliente ni rutas nuevas. No veo vectores de inyección, IDOR o SSRF.
- Son dos commits con los mensajes exactos del plan y sin atribución a IA.

## Verificación (contrastada con el diff)

| Bloque | Resultado |
|---|---|
| Tarea 1, `--rojo` (dos corridas) | exit 1, falla solo el test nuevo |
| Tarea 1, `tests/Feature/Publico` | exit 0, 2181 aserciones |
| Tarea 2, mismo comando | exit 0, 2184 aserciones |
| Final, Pest | exit 0, 2184 aserciones |
| Final, PHPStan | `[OK] No errors`, 806 archivos |
| Final, `red-team-fuzzer` | 0 ALTO, 0 MEDIO |
| Final, `universal-pattern-detector --with-semgrep` | 0 ALTO, 0 MEDIO, 15 BAJO |

Los 15 BAJO son olores de tamaño sobre el diff completo de la rama (por ejemplo `AvisarAlVecino.php:69`), ajenos a esta ronda. Las advertencias de Pest son el ruido conocido de `/app/.env` en el worktree.

## Observaciones no bloqueantes

1. **Corrida roja sin `--rojo`.** `verificacion.txt` líneas 44-578 registran `tarea=1 rojo=0 exit=1`, lo que incumple la regla del plan. Queda superada por el bloque verde del mismo par tarea-comando (620-1135), que es el último, así que no la exijo como cambio.
2. **Octane, comprobado solo por lectura.** El `if` nunca apaga el cifrado, así que depende de que `ResponseFactory` se resuelva dentro del sandbox de cada petición. Es la misma premisa que ya usa y documenta `HandleInertiaRequests.php:83-84`. No encontré nada que lo resuelva al arrancar el worker, pero `AdminPanelProvider` se leyó solo en parte y no se ejercitó bajo Octane real. Si la premisa fallara, el efecto sería cifrar de más en otras páginas, no filtrar el código. Para no depender de ella bastaría `Inertia::encryptHistory($recibida?->codigo !== null)`.

VEREDICTO: APROBADO
