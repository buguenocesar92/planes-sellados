# Plan secenlace: el enlace `?t=` y su sesión quedan atados a quien los pidió

## Diagnóstico

Pendiente de la auditoría post-release (anotado en secactor como fuera de alcance):

- `services/core/src/sentinel_core/links.py` (`GestorLinks.emitir`, `canjear`): el token firmado lleva
  `camera.exp_ts.nonce`, pero no quién lo pidió. `canjear` devuelve `bool`.
- `services/core/src/sentinel_core/api.py:130-141` (`POST /api/live-links`) ya conoce el `actor`
  (`actor_interno`, `telegram:<id>` o `api`) pero no lo pasa a `emitir`.
- `services/core/src/sentinel_core/actions.py:51-68` (`Acciones.ejecutar`) y `:119-128` (`_takeover`): la acción
  `takeover` de una alerta también emite un enlace, sin actor. `api.py:152-167` (`accion_alerta`) tiene el actor.
- `services/core/src/sentinel_core/pwa.py:158-185` (`live`, `_canjear`, `_poner_cookies`) y
  `sesion.py` (`Sesion.emitir_sesion`, `sesion_valida`): la cookie `sentinel_session` es `<exp>.<nonce>.<firma>`,
  sin actor.
- `services/core/src/sentinel_core/identidad.py:24-26`: con sesión válida el actor queda en `pwa:enlace`, así que
  la auditoría (`sentinel_core.auditoria`) no dice qué usuario de Telegram abrió la cámara y movió cosas desde la
  PWA (Ley 21.719: trazabilidad).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un campo más dentro de dos valores firmados que ya existen.

## Tarea 1: el actor viaja firmado en el enlace y en la sesión

Archivos: `services/core/src/sentinel_core/links.py`, `sesion.py`, `pwa.py`, `identidad.py`, `api.py`,
`actions.py`, `auditoria.py` (solo si hace falta exportar el patrón), `docs/contracts/contratos.md`, tests en
`services/core/tests/` (archivo nuevo `test_secenlace.py`; ajustar los tests existentes que llaman a
`emitir`/`canjear`/`emitir_sesion` a las firmas nuevas sin debilitar sus aserciones).

Contrato:
- Actor de enlace válido: `ACTOR_ENLACE_RE = re.compile(r"^(api|telegram:[1-9][0-9]{0,19})$")`. Vive en
  `auditoria.py` (junto a `ACTOR_RE`) y lo usan `links.py` y `sesion.py`.
- `GestorLinks.emitir(camera: str, actor: str) -> tuple[str, str]`: si `actor` no cumple `ACTOR_ENLACE_RE`,
  `ValueError` sin escribir el nonce en el store. El payload firmado pasa a `camera.exp_ts.nonce.actor`
  (b64url, como hoy). El separador `.` no aparece en ningún actor válido.
- `GestorLinks.canjear(token, camera, ahora_ts) -> str | None`: devuelve el actor del token si todo valida (firma,
  4 campos, cámara, vigencia, actor cumple `ACTOR_ENLACE_RE`, un solo uso); en cualquier otro caso `None`. Un
  token con 3 campos (formato viejo) es inválido: `None`.
- `Sesion.emitir_sesion(actor: str) -> str`: valor `<exp_ts>.<actor>.<nonce>.<firma>`, la firma cubre
  `exp_ts.actor.nonce`; `ValueError` si el actor no cumple `ACTOR_ENLACE_RE`.
- `Sesion.actor_de_sesion(valor: str | None) -> str | None` reemplaza a `sesion_valida`: devuelve el actor si la
  firma coincide, no venció y el actor cumple `ACTOR_ENLACE_RE`; si no, `None`. Una cookie de 3 partes (formato
  viejo) es inválida. Quitar `sesion_valida` y actualizar todos sus llamadores.
- `api.py` `live_links`: `nucleo.links.emitir(cuerpo.camera, actor)`.
- `actions.py`: `ejecutar(..., *, actor: str)` (keyword-only, obligatorio) y `_takeover(alerta, actor)` emite con
  ese actor; `api.py` `accion_alerta` pasa `actor=actor`. Cualquier otro llamador de `ejecutar` (buscar con grep)
  también pasa el actor que tenga; si no lo tiene, `"api"`.
- `pwa.py` `_canjear`: guarda el actor que devuelve `canjear` y lo pasa a `_poner_cookies(respuesta, nucleo,
  actor)` → `emitir_sesion(actor)`.
- `identidad.py` `exigir_identidad`: con sesión válida, `request.state.actor = f"pwa:enlace:{actor}"` (por
  ejemplo `pwa:enlace:telegram:42`). Lo demás no cambia.
- `docs/contracts/contratos.md`: en la sección de la PWA, documentar que el enlace y la cookie llevan el actor
  firmado y que la auditoría escribe `pwa:enlace:<actor>`.

Tests (archivo nuevo `services/core/tests/test_secenlace.py`; usar los fixtures de `conftest.py` y el patrón de
`tests/test_auditoria.py` y `tests/test_v2_acceso_pwa.py` para cliente, Bearer, CSRF y caplog; aserciones
obligatorias):

```python
def test_el_token_lleva_el_actor_y_el_canje_lo_devuelve(gestor_links) -> None:
    token, _ = gestor_links.emitir("entrada", "telegram:42")
    assert gestor_links.canjear(token, "entrada", ahora_ts) == "telegram:42"
    assert gestor_links.canjear(token, "entrada", ahora_ts) is None  # un solo uso


@pytest.mark.parametrize("actor", ["", "pwa:yo", "telegram:0", "telegram:1.2", "telegram:12\nx", "a" * 40])
def test_emitir_rechaza_actor_invalido_sin_gastar_nonce(gestor_links, actor: str) -> None:
    with pytest.raises(ValueError):
        gestor_links.emitir("entrada", actor)
    # el store no recibió ningún nonce nuevo (contar filas o espiar guardar_token)


def test_token_de_formato_viejo_no_vale(gestor_links) -> None:
    # armar con el firmador un payload b64url de "entrada.<exp>.<nonce>" (3 campos), firmado con PROPOSITO_LINK
    assert gestor_links.canjear(token_viejo, "entrada", ahora_ts) is None


def test_actor_cambiado_rompe_la_firma(gestor_links) -> None:
    # tomar un token válido, decodificar el payload, cambiar telegram:42 por telegram:43, re-codificar
    # y conservar la firma original → None


def test_sesion_lleva_el_actor(sesion) -> None:
    valor = sesion.emitir_sesion("telegram:42")
    assert sesion.actor_de_sesion(valor) == "telegram:42"
    exp, actor, nonce, firma = valor.split(".")
    assert sesion.actor_de_sesion(f"{exp}.telegram:43.{nonce}.{firma}") is None
    assert sesion.actor_de_sesion(f"{exp}.{nonce}.{firma}") is None  # formato viejo


async def test_enlace_de_telegram_queda_en_la_auditoria_de_la_pwa(client, caplog) -> None:
    # 1. POST /api/live-links {"camera": "<cámara declarada>"} con Bearer y X-Sentinel-Actor: telegram:777
    # 2. GET a la URL devuelta (path + ?t=) → 303 y cookie sentinel_session
    # 3. con esa cookie y el CSRF, PUT /pwa/mode {"mode": "night", ...} → 200
    # 4. entre las líneas de sentinel_core.auditoria está exactamente
    #    "auditoria accion=modo actor=pwa:enlace:telegram:777 objetivo=night"


async def test_takeover_de_alerta_ata_el_enlace_al_que_actuo(client, ...) -> None:
    # crear una alerta como lo hacen los tests de acciones existentes; POST /api/alerts/<id>/action
    # {"action": "takeover"} con X-Sentinel-Actor: telegram:555; canjear el live_url devuelto
    # y comprobar (por auditoría de una mutación posterior o por actor_de_sesion de la cookie) que el actor es telegram:555


async def test_sin_cabecera_el_enlace_queda_como_api(client, caplog) -> None:
    # igual al de telegram pero sin X-Sentinel-Actor → actor=pwa:enlace:api
```

Verificación:
- Rojo: `bash $S/verificar.sh secenlace 1 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_secenlace.py'`
- Verde: `bash $S/verificar.sh secenlace 1 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh secenlace final 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev mypy'`
- `bash $S/verificar.sh secenlace final 'cd services/bot && uv run --extra dev pytest -q'` (el bot no cambia; debe seguir verde)
- `bash $S/verificar.sh secenlace final 'red-team-fuzzer .'`
- `bash $S/verificar.sh secenlace final 'universal-pattern-detector --with-semgrep .'`

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Revocar sesiones ya emitidas o listar sesiones activas.
- Cambiar el bot, voice, agent, deploy o web.
- Separar la red `sentinel` (carril secred).

PLAN_LISTO
