# Plan pisored: un broker lento no congela el piso de audio ni la sirena

## Diagnóstico

Auditoría del 23-nov (18:30), revisada sobre develop `e09561a`:

- `services/core/src/sentinel_core/floor.py:55-108` (`ArbitroPiso.tomar`, `soltar`, `ceder_al_bot`, `vencer` y
  `_aplicar_vencimiento:115-124`): todas publican por MQTT (`_publicar_piso`, `_publicar_stop`) **con el candado
  `_candado` tomado**. `services/core/src/sentinel_core/bus.py:159` espera el PUBACK hasta 10 s. Con una conexión
  al broker medio caída, un takeover deja el candado tomado hasta ~20 s (piso + stop): cualquier otra operación del
  piso espera, y el corte en < 200 ms del diseño no se cumple.
- `services/core/src/sentinel_core/core.py:175-183` (`Core.tick`): `await self.floor.vencer()` va **antes** de
  `await self.relays.tick()`. Mientras el piso espera al broker, el apagado del pulso de la sirena (relé vencido) se
  atrasa lo mismo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: separar el cambio de estado (con candado) de la publicación
  (con su propio candado, siempre del estado más nuevo).

## Tarea 1: el estado cambia con candado y se publica fuera de él, sin retroceder

Archivos: `services/core/src/sentinel_core/floor.py`, `core.py`, tests en `services/core/tests/test_pisored.py`
(nuevo; fixtures de `conftest.py`).

Contrato:
- `_candado` cubre solo la validación, el cambio de `_estado` y `_persistir()`. Ninguna operación de red se hace con
  `_candado` tomado.
- Candado nuevo `_candado_publicacion`. Después de soltar `_candado`, la operación toma `_candado_publicacion` y
  publica `self.snapshot()` **leído dentro de ese candado** (el estado más nuevo, no el que dejó ella). Como la
  generación solo sube, el piso retenido publicado nunca retrocede; puede repetirse, y eso es inocuo.
- El `stop` al agente (`_publicar_stop`) se publica después del piso, también fuera de `_candado`, con la
  generación del estado que lo provocó (como hoy).
- `tomar`, `soltar`, `ceder_al_bot` y `vencer` siguen devolviendo y lanzando lo mismo que hoy; `_aplicar_vencimiento`
  deja de publicar y devuelve si cambió el estado, para que el llamador publique fuera del candado.
- `Core.tick`: `relays.tick()` corre **antes** que `floor.vencer()`.
- Los tests actuales del piso (`test_floor.py`, `test_v2_piso.py`, `test_actions.py`) siguen verdes sin debilitar
  aserciones (el piso publicado queda en `bus.published` cuando la operación termina, como hoy).

Tests (aserciones obligatorias):

```python
class BusLento(FakeBus):
    """Cada publish del piso tarda; lo demás publica normal."""
    def __init__(self, demora_s: float) -> None:
        super().__init__()
        self.demora_s = demora_s

    async def publish(self, topic, payload, *, retain=False):
        if topic == "sentinel/audio/floor":
            await asyncio.sleep(self.demora_s)
        await super().publish(topic, payload, retain=retain)


async def test_con_el_broker_lento_otra_operacion_del_piso_no_espera(...) -> None:
    # árbitro con BusLento(2.0); lanzar tomar("owner", "entrada", 20) como tarea; a los 50 ms,
    # medir snapshot() y un soltar/ceder inválido que debe lanzar ConflictoDePiso en < 0,2 s
    ...


async def test_el_piso_publicado_nunca_retrocede(...) -> None:
    # con BusLento(0.2), lanzar tres operaciones seguidas (tomar bot, tomar owner, soltar owner) sin esperar
    # entre ellas; al terminar todas, las generaciones de bus.on("sentinel/audio/floor") son no decrecientes
    # y la última es la del estado final
    ...


async def test_la_sirena_se_apaga_aunque_el_piso_espere_al_broker(...) -> None:
    # core con un bus cuyo publish del piso tarda 5 s; programar un relé de pulso vencido; con un tomar("owner")
    # en curso, await core.tick() debe apagar el relé (publicación del apagado o estado del relé) en < 1 s
    ...
```

(Adaptar a cómo los tests existentes construyen `ArbitroPiso`, `Core` y los relés; si `FakeBus.publish` tiene
otra firma, seguirla.)

Verificación:
- Rojo: `bash $S/verificar.sh pisored 1 --rojo 'cd services/core && uv run --extra dev pytest -q tests/test_pisored.py'`
- Verde: `bash $S/verificar.sh pisored 1 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy'`

## Verificación final

- `bash $S/verificar.sh pisored final 'cd services/core && uv run --extra dev pytest -q && uv run --extra dev mypy'`
- `bash $S/verificar.sh pisored final 'red-team-fuzzer .'`
- `bash $S/verificar.sh pisored final 'universal-pattern-detector --with-semgrep .'`

Commits con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Timeout del PUBACK en `bus.py` (se queda en 10 s).
- Contratos MQTT del piso (no cambian).
- bot, voice, agent, web, deploy.

PLAN_LISTO
