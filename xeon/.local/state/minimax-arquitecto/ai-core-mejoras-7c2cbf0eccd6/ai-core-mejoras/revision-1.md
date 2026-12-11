**Revisión ronda 1 de `ai-core-mejoras`: apruebo las cinco tareas sin cambios.**

**Verificaciones.** Contrasté `verificacion.txt` con el diff y con los tests, y cuadran con lo que pedía el plan:
- **Tarea 1:** el rojo dio «Found 10 errors». El verde pasa las dos versiones de ruff y deja 740 tests en verde. El diff toca solo los cuatro archivos previstos y solo agrega `noqa`.
- **Tarea 2:** el rojo dio 3 fallos, 1 en verde y 13 errores. Son los 16 que esperaba el plan; 13 caen como error de preparación por falta de `healer._ahora`. El primer verde falló por un `import json` que quedó sin uso. MiniMax lo quitó, algo inevitable al borrar el test, y volvió a correr: 756 en verde.
- **Tarea 3:** el rojo dio 17 fallos y 2 en verde; el verde, 775.
- **Tarea 4:** el rojo dio 15 fallos y 2 en verde; el verde, 792.
- **Tarea 5:** el rojo dio 8 fallos, todos `ErrorPlane: HTTP 404`; el verde, 800.
- **Verificación final:** 800 en verde, ruff verde en las dos versiones, `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos altos ni medios (salida 0). Hay cinco commits locales, uno por tarea, sin atribución a IA y sin push. Lo único sin commitear es `.superpowers/minimax/ai-core-mejoras/`.

**Tests.** Los cuatro archivos nuevos coinciden con el plan línea por línea en cantidad (224, 189, 210 y 170). En `tests/test_muni_healer.py` solo se borró `test_intento_se_persiste_antes_de_actuar` y el import que quedó sin uso.

**Contratos.** Los revisé en el código:
- **Sanador:**
  - `muni_docker.py` agrega el campo `started_at` y deja pasar el error de Docker cuando el `exec` de la sonda no llega a correr.
  - `muni_healer.py:265-281` implementa el período de gracia de 120 s. No la concede con una fecha vacía, ilegible, sin zona, de año 1 o futura.
  - Si `docker inspect` no responde, `_examinar` deja ese servicio como «no verificable» y la corrida sigue.
  - En `sanar`, ese caso y el de un servicio arrancando cortan los reintentos de la corrida. Un servicio arrancando no gasta intentos del breaker.
- **Breaker y bitácora:** la ventana y el máximo se validan y fallan cerrado ante valores inválidos. El detalle `"docker … devolvió error"` aparece solo cuando Docker devuelve error. La bitácora `healer_history.jsonl` se escribe solo agregando, con modo 0600 y después de `guardar_json`, con las acciones ya redactadas (el test de secretos lo cubre).
- **Ledger CVE:**
  - El conteo de ausencias corre después de la regla de PR fusionado y de la de desaparición. Un incidente descartado se reabre conservando su `id`.
  - La fórmula `Cumple_SLA` cambió y la de MTTR quedó intacta.
  - `LedgerCorrupto` no sobrescribe el archivo ni toca la hoja, y un ledger de otra entidad sigue partiendo vacío.
  - La clave `error` aparece solo cuando algo falla.
- **Puente Scrum:** `ItemInexistente` se lanza solo con un 404 en las rutas de un work item. Las cuatro llamadas del puente lo capturan y marcan la entrada como `Done` + `huerfano`, sin `mttr_min`.

**Alcance y seguridad.** No se tocaron `cve_watcher.py`, `entidades.py`, el cron ni los contenedores. No encontré inyección, IDOR, SSRF ni secretos en el código.

Dejo una observación que no bloquea. En `sanar` (`muni_healer.py:180-181`) la sonda corre antes de revisar si xeon-alivio pausó el servicio, cuando antes se revisaba primero. Una dependencia pausada que entra por `inv.cierre(afectados)` se sondea igual: puede costar hasta 5 s por sonda, pero no provoca ninguna acción sobre ella. Si se quiere volver al orden anterior, basta con mirar la pausa antes de llamar a `verificar`.

VEREDICTO: APROBADO
