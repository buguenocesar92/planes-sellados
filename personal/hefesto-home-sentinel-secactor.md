# secactor: core deja constancia de quién cambió el modo, el relé o el audio

**Fecha:** 2026-11-23 · **Entidad:** Hefesto (`buguenocesar92`) · **Repo:** `hefesto-home-sentinel`,
rama `feature/secactor` (worktree `~/Dev/worktrees/hhs-secactor`) · **Alcance:** servicios
`services/core` (API interna y PWA) y `services/bot` (cliente de core y handlers). Sin push, sin
merge, sin despliegue: el plan pide commits locales.

**Veredicto del arquitecto:** APROBADO (ronda 1, salida 0) en `revision-1.md`, revisado por
**Claude Opus 5.5** con la cadena vigente `gemini,copilot,claude,claude-api` (Gemini y Copilot
estaban sin cuota, así que cayó a Claude, que confirma la aprobación final). Antes, en la cadena
anterior, el respaldo MiniMax en modo meticuloso ya había marcado los cinco criterios de Tarea 1,
los siete de Tarea 2 y los tres comandos de verificación final como **CUMPLE**, con evidencia
`archivo:línea`; dejó siete observaciones, ninguna bloqueante, y dos eran imprecisiones de texto
mío que se corrigieron en `a49305a`.

## Qué se cambió

| Tarea | Cambio | Commit |
|---|---|---|
| 1 · Core registra al actor | Nuevo `services/core/src/sentinel_core/auditoria.py`: `actor_interno` lee `X-Sentinel-Actor` (sin cabecera → `api`; con formato inválido → 422 y nada cambia) y `registrar` escribe una línea `auditoria accion=… actor=… objetivo=…` en el logger `sentinel_core.auditoria`. Cada ruta que muta en `/api/*` y en `/pwa/*` la escribe **solo si la operación terminó bien**. La PWA deja el actor en `request.state.actor` (`pwa:<login>` o `pwa:enlace`). | `f0e8888` |
| 1b · Límite de confianza | La revisión de seguridad señaló que el actor viene de una cabecera. La confianza está en el Bearer interno (sin él: 401 y la cabecera ni se mira); queda escrito en el código, en el contrato y con un test que lo fija. | `9b3b4cd` |
| 2 · El bot dice quién actuó | `CoreClient` exige ahora `actor: int` (keyword-only) en `set_mode`, `alert_action`, `relay`, `acquire_floor`, `release_floor` y `live_link`, y manda `X-Sentinel-Actor: telegram:<id>`. El bot pasa `query.from_user.id` (botones) o `update.effective_user.id` (`/decir`); sin usuario, la acción no se ejecuta. El id del actor **de una acción** no se escribe en los logs del bot. | `8cb03ee` |
| 3 · Precisión del contrato | El contrato decía que el bot «es el único que puede enviar la cabecera»: es una afirmación de capacidad que no se sostiene (cualquier servicio con el token interno puede mandarla). Lo cierto es que es el único que puede **conocer** el id. | `a49305a` |

## Por qué importa

- **Ley 21.719 (trazabilidad).** Con varios chats autorizados en Telegram, el núcleo solo sabía «que
  algo cambió»: no había forma de saber quién activó la cámara, tomó el piso de audio o movió un relé.
  Ahora cada cambio deja una línea con el actor (`telegram:<id>`, `pwa:<login>` o `api`).
- **Quién es el actor.** La guardia del bot autoriza el **chat**, no la persona: con el chat
  autorizado, cualquier persona de ese chat operaba la casa sin dejar rastro. Ahora el id de
  Telegram viaja a core, que es el único que lo registra.
- **Sin fila por operación fallida.** Solo se registra lo que se hizo: una operación rechazada
  (404, 409, 422) no deja línea.

## Evidencia

- **Suite:** core 496 tests y bot 245 en verde (`uv run --extra dev pytest -q`), con `ruff check`,
  `ruff format --check` y `mypy --strict src` limpios. Suites de `voice` (185), `agent` (195) y
  `deploy` (173) en verde: el cambio no toca sus contratos.
- **TDD:** cada tarea tiene su rojo registrado en `verificacion.txt` con el código de salida real
  (rojo de tarea 1: 10 fallos; rojo de tarea 2: 23 fallos), y su verde con `exit=0`.
- **Escáneres:** `red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep`
  0 ALTO / 0 MEDIO, con 5 avisos BAJO sobre `services/bot/src/sentinel_bot/bot.py` (clase extensa,
  métodos largos, complejidad ciclomática) **preexistentes**: la rama ya tenía 369 líneas y las
  mismas ramas de decisión antes de este carril; los avisos no cambian de naturaleza al añadir el
  parámetro `actor`. El plan evalúa que la solución no amerita patrón de diseño, así que no se
  introdujo ninguno.
- **Comprobación extra:** un `PUT /api/mode` sin el Bearer interno y con un actor inválido devuelve
  401 (no 422) y no registra nada: la cabecera no abre nada por sí sola.
- **Nota sobre el contrato:** `docs/contracts/contratos.md` avisa que cambiar un contrato exige
  editarlo en `main` primero. Acá solo se **agregan** dos cosas que no obligan a nadie más a
  cambiar: una cabecera nueva opcional y la forma de la línea de auditoría. Ninguna línea
  existente se modificó y el bot (único emisor de la cabecera) está en este mismo carril, así que
  ningún otro lane queda desalineado.
- **Archivo fuera de la lista del plan:** `services/bot/src/sentinel_bot/speech.py`. No era
  opcional: `owner_say` llama a `acquire_floor`, así que tenía que pasar el actor. Lo señala el
  revisor y es la única desviación de la lista de archivos.
- **CI/CD:** nada de este carril entra al Xeon: el plan pide commits locales, así que no hay push,
  ni PR, ni cola de CI que compita con lo municipal.

## Fuera de alcance (no se tocó)

voice, agent, deploy, web; persistir la auditoría en base de datos o enviarla fuera del equipo;
atar la sesión por enlace (`?t=`) al usuario de Telegram que la pidió; la ruta WebRTC de la PWA
(no muta el estado de la casa).

## Pendientes que dejó la revisión (ninguno bloquea este carril)

1. **La PWA abre la cámara en vivo por WebRTC sin dejar línea de auditoría.**
   `services/core/src/sentinel_core/webrtc.py:17` (`POST /pwa/live/{camera}/webrtc`) es justo la
   ruta de «quién activa la cámara», y el plan no la listó (su vocabulario de acciones es cerrado),
   así que quedó sin auditar. **Es el primer dato para el siguiente carril:** una acción nueva
   (p. ej. `camara_en_vivo`) en esa ruta, con su test.
2. **La acción `frase` registra el `phrase_id`, no la cámara** (`pwa.py:113`): la traza dice qué
   frase se habló, no en qué cámara. El plan no fijó el `objetivo` de esta acción.
3. **`release_floor` quedó con `actor` obligatorio y ningún llamador** en el bot: el piso vence solo
   por diseño (soltarlo cortaba la locución). El plan lo pedía así; queda como API sin uso.
4. **El `ValueError` del cliente (`actor <= 0`) no lo captura el bot** (`bot.py:150,175`): si algún
   día llegara un id ≤ 0, la pulsación se quedaría sin `answer`. No es alcanzable (los ids de
   Telegram son ≥ 1 y `decode()` valida el resto de los formatos), y endurecerlo sería una línea
   (`except (UpstreamError, ValueError)`) que además puede tapar un bug real.
5. **El test del id 777 tiene una premisa que en producción no ocurre**: con
   `TELEGRAM_ALLOWED_CHAT_IDS` solo se admiten chats privados, y en un chat privado
   `from.id == chat.id`. El test es el que pidió el plan y prueba el camino defensivo, pero el
   escenario real de «varios chats autorizados» (el valor de la traza) no tiene test propio.
6. **`chat_id` sí aparece en logs del bot** (`alerts.py:200-205,287,289-293,319`, código
   preexistente y fuera de este diff) cuando Telegram rechaza un envío; en un chat privado ese
   `chat_id` es el id del usuario. El contrato del plan se cumple para el actor de una mutación,
   no para el bot entero.
