# Informe — ronda de corrección del carril `core` (sentinel-core)

Worktree `/home/cesar/Dev/worktrees/hhs-core`, rama `feature/core`, base `87b36c2`.
Plan sellado: `plan.md`. Evidencia con códigos de salida reales: `verificacion.txt`.

## Qué pedía la revisión

- **Revisión 1 (compuertas mecánicas):** CAMBIOS por un único motivo — la evidencia tenía
  registrada la invocación `red-team-fuzzer --base 87b36c2 --todo .`, que la herramienta rechaza
  (`--todo` y `--base` son excluyentes, salida 2). Como ese par de (tarea, comando) no podía volver
  a salir en verde, la compuerta de entrega quedaba en rojo para siempre.
- **Revisión 2 (modelo, Gemini):** CAMBIOS con cuatro incumplimientos del plan.
- **Revisión 6 (defecto de producción):** CAMBIOS con dos incumplimientos del plan: el bus
  descartaba todos los mensajes de Frigate y el middleware de seguridad no era el más externo.
- **Revisión 8 (confirmación):** CAMBIOS con dos incumplimientos del plan: una ruta con byte NUL
  daba 500 en vez de 404, y el `takeover` dejaba el piso de audio tomado cuando no podía avisar el
  cambio de estado de la alerta.

## Qué se corrigió

1. **Evidencia (rev. 1).** Retirada la invocación inválida del protocolo, con la explicación
   escrita en `verificacion.txt`. La cobertura que buscaba queda con las dos formas válidas:
   `red-team-fuzzer --base 87b36c2 .` (diff contra la base) y `red-team-fuzzer --todo .` (repo
   completo), que **no se habían ejecutado nunca** en las rondas anteriores.
2. **`actions.py` — estado de la alerta.** `_marcar` persistía el estado antes de publicar; una
   acción que fallaba por bus caído dejaba la alerta ya cambiada. Ahora publica primero y solo
   después persiste (decisión 6 del plan).
3. **`app.py` — arranque del bus.** El `lifespan` lanzaba `MqttBus.run()` con un bus inyectado.
   Ahora solo lo lanza con el bus que creó `create_app` (`bus_propio`).
4. **`middleware.py` — registro.** El 413 por `Content-Length` no dejaba línea en
   `sentinel_core.http`. Ahora toda petición deja una línea `INFO` con método, ruta sin query,
   estado y milisegundos.
5. **`pwa.py` — token de enlace.** Un `t` de más de 512 caracteres devolvía 403; el plan pide 422.
6. **Guía de tamaño del plan.** `Core.__init__` tenía 59 líneas (la guía pide ≤~50): el armado quedó
   en `_armar_colaboradores` y `_abrir_cliente_go2rtc`. La función más larga del carril ahora tiene
   38 líneas y ningún módulo pasa de 209.
7. **Tests del plan.** El constructor había renombrado `test_no_se_suelta_dos_veces`; restaurado el
   nombre literal. Los 12 archivos de test del plan son **byte a byte idénticos** al plan
   (comprobado con diff automático). Los 9 tests de las correcciones van aparte, en
   `tests/test_correccion.py`, para no tocar los del plan.
8. **Cuerpo de los relés (auditoría independiente).** `{"state": null}` se aceptaba y en un relé de
   pulso disparaba el pulso; el contrato solo admite `{"state": "on"|"off"}` o la clave ausente, así
   que ahora un `null` explícito es 422 (en la API interna y en la PWA).
9. **`Content-Length` no decimal (auditoría independiente).** `"²".isdigit()` es `True` pero
   `int("²")` lanza `ValueError`: un `Content-Length` con dígitos no decimales escapaba del
   middleware y producía un 500 sin cabeceras de seguridad ni línea de log. Ahora se usa
   `isdecimal()` y el caso cae en el 413 que pide el plan. Los dos `isdigit()` restantes
   (`sesion.py`, `links.py`) no son alcanzables: validan firma y ASCII antes de convertir.
10. **`bus.py` — los mensajes nunca llegaban (revisión 6).** En aiomqtt 2.5.1 `Message.topic` es
    siempre un `aiomqtt.Topic` (dataclass congelada, no `str`), así que la búsqueda en el
    diccionario de manejadores —cuyas claves son `str`— no encontraba el tema y **todo** mensaje
    se descartaba en silencio: en producción el núcleo nunca habría recibido `frigate/events` y
    nunca habría creado una alerta. Ahora `run()` normaliza con `str(mensaje.topic)` antes de
    entregar. Verificado contra el código de aiomqtt 2.5.1 instalado (`aiomqtt/message.py`,
    `aiomqtt/topic.py`).
11. **`app.py` — el middleware de seguridad no era el más externo (revisión 6).**
    `app.add_middleware(...)` deja el middleware **dentro** del `ServerErrorMiddleware` de
    Starlette, así que el 500 que este genera salía sin CSP, sin `nosniff` y sin
    `Cache-Control: no-store`. El plan pide el middleware «más externo de la app» y cabeceras en
    toda respuesta. Ahora `create_app` arma un `AppEndurecida` (subclase de `FastAPI`) que
    envuelve la pila completa en `build_middleware_stack()`.
12. **`static.py` — una ruta con byte NUL daba 500 (revisión 8).** `Path.resolve()` de Python 3.12
    no captura el NUL embebido y lanza `ValueError`, así que `GET /a%00b` escapaba como 500 con
    traza en el log. El plan (Tarea 5) pide 404 para todo destino que no sea un archivo regular
    dentro de `web_dir`. Ahora `servir_ruta` rechaza los segmentos con NUL y envuelve el
    `resolve()` en `try/except (OSError, ValueError)` que responde 404.
13. **`actions.py` — el `takeover` dejaba el piso tomado (revisión 8).** `_takeover` tomaba el piso
    como `owner` por 300 s y solo después publicaba el estado de la alerta: si MQTT estaba caído,
    la respuesta era 503 pero el piso seguía siendo del dueño (que nunca recibía el `live_url`)
    y el bot recibía 409 durante cinco minutos. Ahora, si la publicación falla, el piso se devuelve
    antes de responder —igual que ya hacían `_bot` y `hablar`—, como pide el criterio de aceptación
    «deja el piso coherente cuando un paso intermedio falla».

## Verificación (última registrada, tras esta ronda)

- `364 passed` (351 del plan + 13 de corrección), `uv lock --check`, `ruff check .`,
  `ruff format --check .`, `mypy --strict` limpio en 21 fuentes.
- `red-team-fuzzer .`: 0 ALTO / 0 MEDIO.
- `universal-pattern-detector --with-semgrep .`: 0 ALTO / 0 MEDIO; 2 BAJO (los 8 argumentos de
  `MqttBus.__init__` y los 8 de `AccionesAlerta.__init__`, ambos fijados por el plan, que rechaza
  explícitamente introducir un patrón en este carril).
- `docker build` + run: imagen construida y ejecutándose con uid 10001.
- Los dos tests de esta ronda se escribieron primero: en rojo, la ruta con NUL reventaba con
  `ValueError: embedded null byte` y el piso quedaba con el único titular `owner`; en verde, ambos.
- Los 12 archivos de test del plan siguen **byte a byte idénticos**; los de corrección van aparte,
  en `tests/test_correccion.py`.

## Estado

Revisión 8 del carril: **CAMBIOS**, los dos corregidos y verificados en esta ronda. La revisión
anterior había aprobado el carril de forma **provisional** — el diff toca `Dockerfile`
y `.env.example`, zonas sensibles —: la confirma otra casa con `claude-arquitecto.sh confirmar core`.
Sin push, PR ni despliegue: están en el «Fuera de alcance» del plan.
