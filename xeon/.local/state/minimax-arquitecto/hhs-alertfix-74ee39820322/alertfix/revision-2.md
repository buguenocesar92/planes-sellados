**Revisión del arquitecto: alertfix, ronda 2 (revisé todo el diff desde `feffa42`)**

La revisión anterior aprobó sin pedir cambios, así que no hay ítems para marcar como [REPETIDO]. No encontré nada que bloquee la aprobación.

**Tarea 1 (bot)**
- `services/bot/src/sentinel_bot/alerts.py:43-44` usa los plazos que pide el plan: 5, 15, 30, 60 y 120 s.
- `alerts.py:143-149`: si la alerta no llegó a ningún chat, sigue en `_alerts`. La reentrega se lanza en una tarea que queda guardada en `_reentregas` y se descarta sola al terminar. `tracked.done` se marca al acabar el primer intento.
- Un `new` repetido no lanza otra reentrega: lo corta la guarda que ya existía en `alerts.py:132`.
- `alerts.py:151-165`: cada espera pasa por `self._sleep` y el reintento para en el primer chat que recibe la alerta. Si sale de memoria por el tope, no se reintenta. Si se agotan los plazos, deja el error "tras reintentos" y la borra solo si sigue siendo la misma entrada.
- En `__main__.py` el notificador no tiene ningún cierre (`aclose` ni parecido), así que no tocaba agregarlo, como dice el plan.
- Los tres tests nuevos prueban comportamiento real:
  - el que reintenta y entrega verifica que no se llegó a esperar 15 s;
  - el de reintentos agotados exige la secuencia exacta de esperas;
  - el de `new` repetido detiene la reentrega con un `Event`, confirma que hay una sola tarea y que al final llega exactamente un mensaje a cada chat.
- El commit `b09dd37` explica por qué se reemplazó el test viejo.

**Tarea 2 (core)**
- **Columna nueva.** `store.py` agrega `published` con valor por defecto 1. Las bases viejas la ganan con `PRAGMA table_info` y `ALTER TABLE`, y sus alertas cuentan como publicadas. Las nuevas se insertan con 0.
- **Métodos de `Store`.** Los tres que pide el plan existen y sus consultas usan parámetros `?`, sin riesgo de inyección. Los límites no se cruzan: el barrido toma `>=` el límite y el abandono `<` el límite.
- **`_publicar` y `_evaluar`.** `_publicar` devuelve `bool`, y `_evaluar` solo marca la alerta como publicada si de verdad salió.
- **Publicaciones paralelas.** El conjunto `_publicando` evita que el barrido mande una alerta mientras `_evaluar` todavía la está publicando. Se anota antes del primer `await`, así que la guarda funciona.
- **`republicar_pendientes`.**
  - No hace nada si el bus está desconectado.
  - El error de abandono solo dice la cantidad, sin datos de la alerta.
  - El cuerpo se reconstruye desde la fila con los mismos campos que `publicado()`, y el test lo compara campo por campo.
  - Captura cualquier excepción, así que un fallo no corta el bucle del bus.
- **Gancho de reconexión.** En `bus.py:117-120`, `_conectado` pasa a `True` antes de correr los ganchos `on_connect`. Por eso la republicación al reconectar sí funciona con el bus real, no solo con el `FakeBus`.
- **Configuración y contrato.** El ajuste nuevo va en `config.py` con los límites del plan (300 por defecto, entre 10 y 3600). El contrato quedó documentado en `contratos.md`. Agregarlo a `.env.example` es consistente y no se sale del alcance.

**Verificación**
- En verificacion.txt la fase roja falla por la razón correcta en las dos tareas.
- En la fase verde, la tarea 2 primero falló el formateo de ruff y después pasó (código de salida 0).
- La verificación final pasó: 528 tests en core y 247 en bot, con mypy limpio en los dos.
- `red-team-fuzzer` y `universal-pattern-detector` no reportan hallazgos altos ni medios; los 6 bajos son olores de código, no fallas.
- Lo que dice el archivo coincide con el diff y con los tests.
- Commits en español, sin atribución a la IA, sin secretos, y nada tocado fuera de alcance (voice, agent, web, deploy, corefix, `has_snapshot`).

**Dos detalles menores, para otro carril (no bloquean):**
1. Si el ciclo de mantenimiento (`tick`) y una reconexión barren al mismo tiempo, una alerta puede publicarse dos veces, porque la lista de pendientes se lee al principio y no se vuelve a revisar. El contrato lo acepta (el bot ignora un `alert_id` repetido), pero mirar `published` en la base antes de publicar lo evitaría.
2. Si llega el `end` con clip antes de que se republique el `new`, el aviso de "video listo" sale antes que la alerta misma. Eso también queda fuera del alcance del plan.

VEREDICTO: APROBADO
