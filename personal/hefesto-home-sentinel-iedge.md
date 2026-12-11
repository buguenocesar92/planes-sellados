# hefesto-home-sentinel — carril `iedge` (contrato v2)

Fecha: 2026-11-22 · Worktree `~/Dev/worktrees/hhs-iedge` · Rama `feature/iedge` · Base `6a339c7`

## Qué se hizo

Plan sellado `iedge` completo (puntos C, D y E del contrato v2 para voice, agent y bot). Sin
dependencias nuevas, sin cambios en `pyproject.toml`, `uv.lock` ni Docker.

- **voice (C, E):** el 202 de `/speak` devuelve `duration_ms` (la duración real del WAV que se
  reproduce, con y sin caché; un WAV dañado en caché se regenera). Fixtures con las cámaras
  `entrada` y `trasera`.
- **agent (C, D):** la ventana de eco usa la duración real que informa voice y cae a la estimación
  por caracteres solo si no la hay; toda publicación MQTT sale con QoS 1 y sin retener; todo fin de
  sesión publica `sentinel/agent/status` con `state: ended` y el `reason` del contrato
  (`timeout`, `preempted`, `voice_409`, `error`).
- **bot (C, D, E):** el piso de audio ya no se suelta tras `/speak` (vence solo a los 20 s: soltarlo
  cortaba la frase); el clip de una alerta sale con el `event_id` y la `camera` del
  `alerts/update`, con la memoria como respaldo, una sola vez y nunca en modo `home`.

## Verificación

| Comprobación | Resultado |
|---|---|
| voice · pytest + ruff + mypy | 178 passed, salida 0 |
| agent · pytest + ruff + mypy | 182 passed, salida 0 |
| bot · pytest + ruff + mypy | 224 passed, salida 0 |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO, salida 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 3 BAJO (preexistentes), salida 0 |

Los tres BAJO son el acoplamiento de `Session` y de `Alert` y los 11 argumentos de
`Session.__init__`: preexistentes, ajenos a este carril. El plan evaluó que no corresponde
introducir un patrón de diseño y no se introdujo ninguno.

Evidencia con códigos de salida reales: `.superpowers/minimax/iedge/verificacion.txt` en el repo.

## Riesgo residual a mirar en la revisión

Con el contrato v2 el `event_id` del `alerts/update` prevalece sobre el de la alerta en memoria, y
para una alerta que el bot no recuerda (tras reiniciar) el update es la única fuente del clip.
Vector acotado: la ACL de Mosquitto deja `sentinel/alerts/update` con escritura solo a `core`; el
`event_id` lo validan el modelo del contrato y `FrigateClient` antes de armar la URL (sin SSRF ni
path traversal); en modo `home` el clip no sale y solo lo reciben los chats autorizados. Es el
punto D del contrato v2 y la decisión 7 del plan.

## Dependencia de despliegue (otro carril)

El agente publica `ended` en `sentinel/agent/status`, pero la ACL de Mosquitto
(`config/mosquitto/acl`, deny-by-default) no autoriza al usuario `agent` a escribir en ese tema:
falta `topic write sentinel/agent/status`. El plan deja `config/` fuera de alcance (carril de
infra), así que aquí no se tocó. **Hasta que esa regla exista, el aviso `ended` no sale del broker
en un despliegue real**: la suite local no lo detecta porque el bus de los tests es en memoria.

## Fuera de alcance (otros carriles)

`services/core/` (suelta el piso al recibir `ended`, `OWNER_TTS_FLOOR_TTL_S`, `handback`, agrega
`event_id` y `camera` al update), la ACL de Mosquitto para `sentinel/agent/status` en `config/`,
`deploy/`, `web/` y `docs/`. Sin push, PR ni despliegue.

Estado: la implementación está completa y verificada en local; falta la revisión del arquitecto.
