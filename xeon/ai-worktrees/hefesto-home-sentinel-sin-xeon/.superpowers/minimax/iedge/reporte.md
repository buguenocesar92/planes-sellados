# Informe — carril `iedge` (contrato v2 en voice, agent y bot)

Worktree `/home/cesar/Dev/worktrees/hhs-iedge`, rama `feature/iedge`, base `6a339c7`.
Plan sellado: `plan.md`. Evidencia con códigos de salida reales: `verificacion.txt`.

## Qué se implementó

Plan completo, las cuatro tareas, en orden. Tarea 1 (voice) ya estaba commiteada al arrancar esta
corrida (`6f74f8b` y `3a0df68`) con su evidencia; esta corrida terminó las tareas 2, 3 y 4.

| Tarea | Qué | Commit |
|---|---|---|
| 1 | voice: cámaras `entrada`/`trasera` en los fixtures; `duration_ms` en el 202 de `/speak` | `6f74f8b`, `3a0df68` (previos) |
| 2 | agent: cámaras v2; `duration_ms` de voice en la ventana de eco; QoS 1 al publicar | `cc6eb1e`, `9e9b573` |
| 3 | agent: `sentinel/agent/status` `ended` en todo fin de sesión | `712985b` |
| 4 | bot: cámaras v2; el piso vence solo; el clip sale con el `event_id` del update | `78ffe35`, `7a0e144` |

## Verificación (códigos de salida reales en `verificacion.txt`)

| Comprobación | Resultado | Salida |
|---|---|---|
| voice: pytest + ruff + mypy | 178 passed | 0 |
| agent: pytest + ruff + mypy | 182 passed | 0 |
| bot: pytest + ruff + mypy | 224 passed | 0 |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO | 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 3 BAJO | 0 |
| sin cambios sin commitear y sin `.venv` en el worktree | — | 0 |

Los tres BAJO del detector de patrones son preexistentes y ajenos a este carril: el acoplamiento de
`Session` y de `Alert`, y los 11 argumentos de `Session.__init__` (ninguno se añadió aquí). El plan
evaluó que no corresponde introducir un patrón de diseño, y no se introdujo ninguno.

## Riesgo residual que conviene que el arquitecto revise

El hook de seguridad señaló un IDOR MEDIUM en `services/bot/src/sentinel_bot/alerts.py`: con el
contrato v2, el `event_id` del update prevalece sobre el de la alerta en memoria, y para una alerta
que el bot no recuerda el update es la única fuente del clip.

Contexto verificado que acota el vector:

- La ACL de Mosquitto (`config/mosquitto/acl`, deny-by-default) deja `sentinel/alerts/update` con
  escritura **solo** a `core`. Publicar ahí exige la credencial MQTT de `core`, que ya está dentro
  del perímetro de confianza del sistema.
- `event_id` lo validan dos veces: el modelo del contrato (`^[0-9]+\.[0-9]+-[a-z0-9]+$`) y
  `FrigateClient._download` (`EVENT_RE.fullmatch`) antes de armar la URL. El host sale de
  `Settings.frigate_url`: no hay SSRF ni path traversal. `camera` solo aparece en el texto del pie.
- La minimización se mantiene: en modo `home` el clip no sale, y solo lo reciben los chats
  autorizados.

Lo que sí cambia respecto del contrato anterior es que el `event_id` del update **prevalece** sobre
el de la alerta en memoria (lo fija `test_alerta_en_memoria_usa_el_event_id_del_update_y_responde_a_la_alerta`),
de modo que un `core` con bug podría hacer que el bot responda con el clip de otro evento. Es
justo lo que pide el punto D del contrato v2 y lo que decide la decisión 7 del plan; queda dicho
para que el arquitecto lo confirme con el contrato a la vista.

## Dependencia de despliegue que deja otro carril

El agente publica `ended` en `sentinel/agent/status`, pero la ACL de Mosquitto
(`config/mosquitto/acl`, deny-by-default: «lo que no está aquí queda denegado») todavía **no** le da
permiso al usuario `agent` de escribir en ese tema:

```
user agent
topic read sentinel/agent/control
topic read sentinel/audio/floor
topic write sentinel/agent/transcript
```

Falta `topic write sentinel/agent/status`. El plan deja `config/` fuera de alcance (es el carril de
infra, junto con la ACL de `sentinel/agent/status`), así que aquí no se tocó: **hasta que ese carril
agregue la regla, el aviso `ended` no sale del broker en un despliegue real** y la función nueva
queda a medias en producción, aunque la suite esté en verde. La suite local no lo detecta porque el
bus de los tests es en memoria.

## Lo que este carril no toca

`services/core/`, `deploy/`, `config/`, `web/`, `docs/`, la ACL de Mosquitto para
`sentinel/agent/status`, la sesión MQTT persistente, `CoreClient.release_floor` y el
`SpeakResult` del bot: son los puntos A, B y F del contrato v2 y los carriles de otros servicios.
