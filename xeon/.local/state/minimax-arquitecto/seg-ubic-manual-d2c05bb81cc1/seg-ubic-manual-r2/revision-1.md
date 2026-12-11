**Revisión ronda 1 — seg-ubic-manual-r2: sin ítems de CAMBIOS**

El diff cumple las tres tareas del plan y no toca nada fuera de alcance (5 archivos, 3 commits con los mensajes pedidos).

**Tarea 1 — supresión**
- `app/Models/Persona.php:265-273`: el redondeo va ahora antes del borrado de enlaces, dentro de la misma transacción, con los comentarios ajustados.
- El test s1 (`tests/Feature/PersonaTitularDeDatosTest.php:419`) usa fechas coherentes y comprueba el redondeo y que el enlace ya no existe.
- El rojo registrado falla por la razón correcta (`-34.0664321` sin redondear) y el verde pasa.

**Tarea 2 — plazo**
- `app/Console/Commands/AnonimizarDenunciantes.php:43-47`: un solo `$corte` compartido, y la purga corre después del redondeo.
- `:161-179`: borra los enlaces vencidos hace más de 30 días que no se usaron o cuyo incidente está en `withTrashed()->cerradosAntesDe($corte)`, con subconsulta y sin SQL crudo. A los usados que quedan les pone `ip_hash = null`. El docblock está actualizado.
- u2 y u4 quedaron con `usado_en`/`expira_en` coherentes.
- p1 hace las dos corridas con `travelTo` y comprueba, tras la primera, que el enlace vive sin `ip_hash` y el pin sigue exacto; tras la segunda, que el pin está redondeado y el enlace borrado.
- p2 y p3 cubren lo pedido. En el rojo fallan p1 y p3, y p2 pasa, como corresponde a «se purga como hoy».
- El ajuste del test de purga existente (`tests/Feature/AnonimizarDenunciantesTest.php:93-99`) está anotado en `reporte.md`.

**Tarea 3 — CHANGELOG y doc**
- `CHANGELOG.md` declara el cambio de retención.
- `docs/privacidad/decisiones-del-municipio.md` no describe la purga de enlaces a 30 días, así que no había línea que corregir ahí.
- No pude grepear el resto de `docs/` (esta sesión no tiene grep); eso queda sin contrastar por mi lado.

**Verificación (`verificacion.txt`, contrastada con el diff)**
- Rojos de las tareas 1 y 2 con exit 1.
- El verde de la tarea 2 tiene un primer intento con exit 1 (el test de purga existente, luego ajustado) y la repetición idéntica con exit 0.
- Tarea 3 con exit 0.
- Final: Pest con 89 tests y 367 aserciones, PHPStan sin errores, `red-team-fuzzer` con 0 ALTO y 0 MEDIO, `universal-pattern-detector` con 0 ALTO y 0 MEDIO (3 BAJO en `app/Models/Incidente.php`, que este diff no toca).

**Seguridad**
- Sin inyección: la subconsulta va por el builder y el único SQL crudo es el que ya existía en `redondearPosicionDelAfectado`.
- Sin secretos ni superficies nuevas.
- El enlace retenido queda sin `ip_hash`; solo conserva el vínculo al incidente y sus fechas.

**Observaciones no bloqueantes**
1. `app/Models/Persona.php:245-246`: el docblock dice que `AnonimizarDenunciantes` borra los enlaces «igual, sólo que por vencimiento». Ya no es exacto para los usados, que se borran cuando su incidente se redondea.
2. `tests/Feature/AnonimizarDenunciantesTest.php:85-92`: el comentario sobre el test de purga sigue diciendo que un enlace ya consumido «no aporta nada» y que no es política de retención. Contradice la decisión nueva.
3. Riesgo de datos, decidido en el plan: un enlace usado de un incidente que nunca se cierra vive indefinidamente, sin `ip_hash`. Conviene declararlo en el RAT o en `decisiones-del-municipio.md` en una tarea aparte.

VEREDICTO: APROBADO
