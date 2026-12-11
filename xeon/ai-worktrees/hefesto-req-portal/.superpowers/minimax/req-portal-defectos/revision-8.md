**Revisión ronda 8 (req-portal-defectos)**

Los dos puntos que quedaron abiertos en la revisión 7 ya están resueltos. La Tarea 8 se cumple con la evidencia que pide el plan.

- **Ítem 1 de la revisión 7 (verdes de las Tareas 4 y 6 tras el cambio del contrato OpenAPI): resuelto.**
  - `verificacion.txt:4004-4068` trae el bloque `tarea=4 rojo=0` con el comando exacto del plan (los seis archivos, en el mismo orden) y cierra con `exit=0`.
  - En ese bloque, el caso «el patrón de sistema_destino admite los slugs que acepta el serv…» de `ContratoOpenApiTest` pasa sin `⨯` (línea 4063).
  - `verificacion.txt:4069-4090` trae el bloque `tarea=6 rojo=0` con el comando exacto y cierra con `exit=0`.
- **Ítem 2 de la revisión 7 (verde de la Tarea 3 después de los cambios en `AnonimizacionGitHubTest.php`): resuelto.**
  - `verificacion.txt:3885-4003` trae el bloque `tarea=3 rojo=0` con el comando exacto de los diez archivos y cierra con `exit=0`.
  - Ese bloque incluye los cuatro casos de `AnonimizacionGitHubTest` (3976-3980).
- **Las corridas son posteriores al último código.**
  - El log de la línea 3939 tiene marca de 2026-12-10 16:51.
  - El último commit es `5bb5be72` (16:36) y el merge de develop `1a427bf9` es de las 16:34, así que los tres bloques prueban el HEAD actual.
- **Cambio en `5bb5be72`:**
  - Ese commit solo renombra la función auxiliar `consultasDelListado` a `consultasDelListadoDelPortal` en `tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php:13,36,38,40`. El motivo es que develop declara otra función global con el mismo nombre y Pest no cargaba la suite.
  - Las aserciones quedan iguales y el test no se debilita. Tampoco es uno de los tests literales del plan, y el código de producción no cambió.
- **Bloques y escáneres.** Los tres bloques nuevos tienen su `inicio` y su `fin`; no queda ninguno abierto al final del archivo. No hubo cambios de código de producción, así que no hacía falta repetir los escáneres finales (`verificacion.txt:3627-3884`), como dice el plan.
- **Warnings.** Todos los casos salen como `!` (warnings) con `file_get_contents(...)`. Es el aviso de que falta `.env` en el worktree, que ya estaba en las rondas anteriores. El plan dice que los warnings no cuentan como fallo y ningún caso aparece con `⨯`.
- **Estado del worktree.** `status.txt` muestra el worktree limpio.

Lo que ya estaba aprobado en la revisión 7 sigue igual y no tiene IDOR, SSRF, inyección ni secretos:
- lista blanca por tenant;
- el puente toma el tenant de `$r->tenant_id`;
- `/sistemas` y `Rule::in` filtran por el tenant autenticado;
- `CifradoCast` y el comando idempotente funcionan como pide el plan.

**Pendiente:** el CI del PR tiene que confirmar la suite completa, PHPStan y el build del portal. Eso queda registrado en la Verificación final con `gh pr checks`, después de abrir el PR.

VEREDICTO: APROBADO
