Revisión de la implementación de `secenlace` contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-secenlace-a25d02acac25/secenlace/plan.md) (Ronda 1 de 4):

### Cumplimiento del contrato y alcance
- **Patrón de actor ([auditoria.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/src/sentinel_core/auditoria.py#L23-L25))**: define `ACTOR_ENLACE_RE = re.compile(r"^(api|telegram:[1-9][0-9]{0,19})$")` junto a `ACTOR_RE`, usado en `links.py` y `sesion.py`.
- **Tokens de enlace ([links.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/src/sentinel_core/links.py#L52-L99))**:
  - `GestorLinks.emitir(camera: str, actor: str)` valida `ACTOR_ENLACE_RE.fullmatch(actor)` y levanta `ValueError` antes de escribir el nonce en el store; firma el payload `camera.exp_ts.nonce.actor`.
  - `GestorLinks.canjear(token: str, camera: str, ahora_ts: float) -> str | None` valida firma, 4 campos (rechaza el formato anterior de 3 campos), cámara, vigencia, `ACTOR_ENLACE_RE.fullmatch(actor)` y un solo uso antes de devolver `actor` (o `None`).
- **Cookie de sesión ([sesion.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/src/sentinel_core/sesion.py#L26-L56))**:
  - `Sesion.emitir_sesion(actor: str)` valida `ACTOR_ENLACE_RE.fullmatch(actor)` (`ValueError` si falla) y emite `<exp_ts>.<actor>.<nonce>.<firma>`.
  - `Sesion.actor_de_sesion(valor: str | None) -> str | None` reemplaza a `sesion_valida`, exige 4 partes, valida `ACTOR_ENLACE_RE`, firma y vigencia. Se verificó que no quedan llamadores de `sesion_valida`.
- **Propagación e identidad ([api.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/src/sentinel_core/api.py#L130-L167), [actions.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/src/sentinel_core/actions.py#L51-L135), [pwa.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/src/sentinel_core/pwa.py#L171-L200), [identidad.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/src/sentinel_core/identidad.py#L24-L28))**:
  - `live_links` llama `nucleo.links.emitir(cuerpo.camera, actor)`.
  - `AccionesAlerta.ejecutar` exige `*, actor: str` y `_takeover(alerta, actor)` emite con ese actor; `accion_alerta` (único llamador de `ejecutar`) pasa `actor=actor`.
  - `_canjear` pasa el actor devuelto por `canjear` a `_poner_cookies` → `emitir_sesion(actor)`.
  - `exigir_identidad` establece `request.state.actor = f"pwa:enlace:{actor}"`.
- **Contrato documental ([contratos.md](file:///home/cesar/Dev/worktrees/hhs-secenlace/docs/contracts/contratos.md#L98-L117))**: documenta el actor firmado en `?t=` y `sentinel_session` y el formato de auditoría `pwa:enlace:<actor>` tanto en la sección PWA como en Auditoría.
- **Alcance**: solo se modificaron archivos de `services/core/`, [contratos.md](file:///home/cesar/Dev/worktrees/hhs-secenlace/docs/contracts/contratos.md) y la evidencia en `.superpowers/minimax/secenlace/`. Sin cambios en bot, voice, agent, deploy ni web.

### Tests y seguridad
- [test_secenlace.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/tests/test_secenlace.py) cubre todos los casos obligatorios del plan (emisión/canje con actor y un solo uso, rechazo sin gastar nonce usando `StoreEspia`, rechazo de tokens y sesiones de 3 campos, alteración de actor en token y en cookie, flujo completo `POST /api/live-links` con `X-Sentinel-Actor` y sin cabecera, y flujo `takeover` de alerta con auditoría posterior).
- Los ajustes en [test_auditoria.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/tests/test_auditoria.py#L134) y [test_pwa.py](file:///home/cesar/Dev/worktrees/hhs-secenlace/services/core/tests/test_pwa.py#L247-L249) adaptan las aserciones al nuevo formato sin debilitarlas.
- Sin hallazgos de seguridad (validación estricta de `actor` con `fullmatch`, firma HMAC-SHA256 con separación de propósito y comparación en tiempo constante, sin secretos ni rutas SSRF).
- [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-secenlace/.superpowers/minimax/secenlace/verificacion.txt) registra rojo inicial (`24 failed`), verde (`520 passed`, `ruff check`, `ruff format --check`, `mypy`), `services/bot` (`245 passed`), `red-team-fuzzer` (`0 ALTO, 0 MEDIO`) y `universal-pattern-detector --with-semgrep` (`0 ALTO, 0 MEDIO, 2 BAJO` preexistentes en `AccionesAlerta.__init__`), coincidiendo con las verificaciones del plan.

VEREDICTO: APROBADO
