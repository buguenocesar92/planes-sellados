# secagent: el aviso que no suena, el estado que se pierde y el LLM que se escapa

**Fecha:** 2026-11-23 · **Entidad:** Hefesto (`buguenocesar92`) · **Repo:** `hefesto-home-sentinel`,
rama `feature/secagent` (worktree `~/Dev/worktrees/hhs-secagent`) · **Alcance:** servicio `services/agent`
(sesión de voz, bus MQTT, configuración). Sin push, sin merge, sin despliegue: el plan pide commits locales.

**Veredicto del arquitecto:** APROBADO (ronda 2, salida 0). La ronda 1 pidió un cambio; quedó corregido y
reverificado. Sin bloqueos pendientes.

## Qué se cambió

| Tarea | Cambio | Commit |
|---|---|---|
| 1 · Aviso obligatorio | El anuncio «Asistente automático» ya no usa el camino tolerante de `_say`: cualquier `VoiceError` termina la sesión **antes** de abrir la cámara RTSP (motivo `error`; el 409 sigue dando `floor_lost`). | `2b78a3c` |
| 2 · Estado pendiente | `AiomqttBus` guarda el último `sentinel/agent/status` cuando no hay cliente o la publicación falla, y lo republica al reconectar con el mismo QoS y timeout. Las transcripciones se siguen descartando. | `bd550f9` |
| 3 · LLM solo interno | `LLM_BASE_URL` solo admite host del equipo: IP privada o loopback, `.internal` o nombre de servicio de una sola etiqueta que empieza por letra. | `61ecda1` |
| 3b · Cierre de bypass (pedido en la revisión) | La regla anterior («host sin punto = servicio de la red») aceptaba IPv6 público y IPv4 en decimal o hexadecimal, que `getaddrinfo` resuelve igual a una IP externa. Ahora se prueba primero si el host es una IP. | `937e2a3` |

## Por qué importa

- **Ley 21.719.** Antes, si voice caía o devolvía 5xx, el aviso nunca sonaba pero igual se abría la captura y
  se transcribía y publicaba al visitante: tratamiento de voz de un tercero sin informarle. Ahora, sin aviso no
  hay cámara.
- **Piso de audio.** El `state:"ended"` se perdía si la sesión terminaba durante una reconexión MQTT, y core no
  soltaba el piso `bot` hasta su TTL. Ahora el estado sale al reconectar.
- **Datos.** Con un proveedor de LLM externo configurado, las transcripciones del visitante salían del equipo sin
  seudonimizar. La única ruta de salida (`main.py:52` → `settings.llm_base_url`) queda cerrada a hosts externos.
  El compose ni siquiera pasa `LLM_*` al agente: el agente funciona con reglas fijas.

## Evidencia

- **Suite:** 195 tests en verde (`uv run --extra dev pytest -q`), ruff, `ruff format --check` y
  `mypy --strict src` limpios. Suite de `deploy/` en verde (contrato de compose y entorno).
- **TDD:** cada tarea tiene su rojo registrado en `verificacion.txt` con el código de salida real: el aviso
  tolerante, la API de inyección del cliente ausente, el estado no republicado y los tres bypasses de host.
- **Escáneres:** `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep` 0 ALTO /
  0 MEDIO, con 2 avisos BAJO sobre `Session` (acoplamiento y firma larga) **preexistentes**: salen idénticos al
  correrlos sobre el archivo de la base `f04581c`. El plan evalúa que no amerita patrón, así que no se introdujo
  Facade ni Builder.
- **Desviación documentada:** el comando de verificación del plan era `uv run --extra dev mypy` sin destino; mypy
  aborta con «Missing target module» en cualquier proyecto. Se usó el del CI para el carril agent:
  `uv run --extra dev mypy --strict src`.

## Fuera de alcance (no se tocó)

core, voice, bot, web, deploy; retención de transcripciones en core; rechazo de `start` con piso desconocido.
