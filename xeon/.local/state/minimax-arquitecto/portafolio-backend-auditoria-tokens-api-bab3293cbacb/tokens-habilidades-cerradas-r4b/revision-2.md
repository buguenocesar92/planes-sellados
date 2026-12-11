Revisé el plan, el diff completo desde `aca9f6a`, el log, `verificacion.txt` y la revisión anterior. Abajo va el resultado.

**Tarea 1: la lista cerrada se cumple en cualquier guardado.** Cumple.
- `app/Models/HeadlessApiToken.php:76-98`: `normalizarHabilidades()` tiene la firma, el PHPDoc y los mensajes que pide el plan.
- `issue()` valida antes de `Str::random(40)` (`:126`).
- `booted()` registra `saving` (`:100-110`) y lo omite cuando el token ya existe y `abilities` no cambió. Por eso `revoke()` sigue funcionando sobre tokens heredados con `'*'`.
- `HabilidadesCerradasAlGuardarTest.php` es idéntica al plan.
- Orden de commits: la prueba (`c0f7bf4`) va antes del modelo (`25b4111`).

**Tarea 2 y enmienda r4b-1: el panel no ofrece el comodín.** Cumple.
- `HeadlessApiTokenResource.php:69` usa `ListHeadlessApiTokens::etiquetasDeHabilidades()`, que ahora es `public static` y conserva su cuerpo.
- La acción `issueToken` ya no usa `array_filter` y registra `$issued['token']->abilities`.
- La prueba de pantalla espera el error en `abilities.0`, como corrige la enmienda r4b-1 (commit `8224011`).
- Están las dos guardas estáticas.

**Tarea 3: el comodín deja de autorizar.** Cumple.
- `allowsAbility()` (`:193-200`) solo concede habilidades de `HABILIDADES` que estén escritas en el token.
- Revisé quién la llama: `EnsureVpnOrTunnelAccess.php:96-100` solo pide `read:ssg` o `write:cms` (modo `api`), y el modo `webhook` no usa token. No hay regresión.
- La migración revoca solo los tokens vigentes con `'*'` y su `down()` es vacío con su comentario.
- El CHANGELOG tiene la línea exacta.
- Las dos pruebas nuevas son idénticas al plan.

**Evidencia en `verificacion.txt`.** Después del último commit (`8224011`), el último registro de cada comando literal de las Tareas 1 a 3 y del final termina con `exit=0`. Entre ellos, `tok4-unit` da `4 passed (10 assertions)` y `red-team-fuzzer` analiza los 9 archivos del diff. Lo contrasté con el diff y es coherente.

**Alcance y seguridad.**
- No hay archivos fuera del plan.
- No encontré secretos, IDOR, inyección ni SSRF.
- La CLI (`ManageHeadlessTokenCommand`) pasa por `issue()`, así que también queda cerrada.

**Ítems de la revisión anterior.** Ninguno queda pendiente: esa revisión aprobó.

**Lo que esto no comprueba:**
- **Pruebas que necesitan Postgres:** las pruebas Pest que usan la base no se corrieron en local, como dice el plan. El carril queda abierto hasta que el CI con Postgres las corra en verde.
- **Escáner `universal-pattern-detector`:** su última pasada comparó contra `031fe21` y analizó 0 archivos. El comando literal se cumplió, pero esa pasada no aporta evidencia.

VEREDICTO: APROBADO
