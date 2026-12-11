# Plan voicefix: el takeover de César nunca espera al bot y el texto libre no queda en disco

## Diagnóstico

Auditoría del 23-nov (18:30) sobre develop `feffa42`, `services/voice/src/sentinel_voice/`:

- `service.py:98-100` (`VoiceService._synthesize`): `_synth_lock` se toma **antes** de mirar la caché. Si el bot
  está sintetizando un texto libre con XTTS en CPU (varios segundos, `to_thread` no se cancela), la frase de César
  (`phrase_id`, ya en caché) espera detrás de esa síntesis: el takeover no es inmediato.
- `service.py:144` (`speak`): `self._limiter.allow(camera)`: el cupo es por cámara y lo comparten `bot` y
  `owner_tts`. Diez respuestas del bot en un minuto dejan a César con `RateLimited` (429) hasta 60 s.
- `service.py:186-198` (`_stop_sink`, `on_floor`): el corte del barge-in es **un solo intento** con 150 ms
  (`player.py:9`, `STOP_DEADLINE_S`); `on_floor` hace `pop` de `_playing` antes. Si go2rtc tarda o da 5xx, solo
  queda un warning y el audio del bot sigue sonando sobre el takeover.
- `cache.py:37-55,74-77` (`SynthCache`): el WAV de cada texto libre queda en `<audio_dir>/free/` hasta que lo
  desplacen 100 más (`voice_free_cache_max`), sin vencimiento. Las respuestas del agente pueden repetir lo que dijo
  un visitante; el diseño (`docs/superpowers/specs/2026-11-22-home-sentinel-design.md`, «Seguridad y legal»)
  prohíbe guardar transcripciones de terceros sin plazo (Ley 21.719).
- `xtts.py:62-64` (`engine_id` = `xtts-v2-<idioma>`) y `xtts.py:56` (latentes por huella de las muestras): ni la
  clave de caché ni los latentes cambian si cambia el checkpoint del modelo (`model.pth`, `config.json`,
  `vocab.json`): tras actualizar el modelo se siguen usando frases y latentes del anterior.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: arreglos puntuales en clases existentes.

## Tarea 1: la caché se mira antes del candado y el cupo es por cámara y titular

Archivos: `services/voice/src/sentinel_voice/cache.py`, `service.py`, `services/voice/tests/test_service.py` (o
`tests/test_voicefix.py` reutilizando `Harness`, `floor`, `SlowEngine` de `tests/voice_fakes.py` y `_speak`).

Contrato:
- `SynthCache.lookup(text: str, kind: Kind) -> CacheResult | None`: devuelve el resultado cacheado (con `cached=True`,
  `synth_ms=0`, y `os.utime` si es `free`, como hoy) o `None`. `get_or_synthesize` lo usa internamente.
- `VoiceService._synthesize`: primero `await asyncio.to_thread(self._cache.lookup, text, kind)`; si hay resultado
  lo devuelve **sin tomar** `_synth_lock`; si no, toma el candado y llama a `get_or_synthesize` (que vuelve a mirar).
- Cupo: la clave del `RateLimiter` pasa a ser `f"{camera}:{holder}"`. El cupo del bot no consume el de César ni al
  revés. El resto del orden de validaciones de `speak` no cambia (`test_generacion_vieja_no_consume_rate_limit`
  sigue verde).

Tests (aserciones obligatorias):

```python
async def test_frase_en_cache_de_cesar_no_espera_la_sintesis_del_bot(config_dir: Path, tmp_path: Path) -> None:
    h = Harness(config_dir, tmp_path / "audio", engine=SlowEngine(2.0))
    await h.service.on_floor(floor(holder="bot", generation=7))
    await h.service.presynthesize()  # deja "paquete" en caché (tarda, no importa)
    bot = asyncio.create_task(_speak(h, holder="bot", generation=7, text="texto libre largo", phrase_id=None))
    await asyncio.sleep(0.1)  # el bot ya está dentro de la síntesis lenta
    await h.service.on_floor(floor(holder="owner", generation=8))
    t0 = time.perf_counter()
    await _speak(h, holder="owner_tts", generation=8, phrase_id="paquete")
    assert time.perf_counter() - t0 < 0.2
    with pytest.raises(FloorMismatch):
        await bot


async def test_el_cupo_del_bot_no_bloquea_a_cesar(config_dir: Path, tmp_path: Path) -> None:
    h = Harness(config_dir, tmp_path / "audio", rate_max=2)
    await h.service.on_floor(floor(holder="bot", generation=7))
    await _speak(h)
    await _speak(h)
    with pytest.raises(RateLimited):
        await _speak(h)
    await h.service.on_floor(floor(holder="owner", generation=8))
    await _speak(h, holder="owner_tts", generation=8)  # no lanza
```

(Si `presynthesize` con `SlowEngine(2.0)` hace lento el test, sintetizar "paquete" antes con un `FakeEngine` sobre
el mismo `audio_dir` y huella; lo que importa es que la frase esté en caché y el bot esté en síntesis lenta.)

Verificación:
- Rojo: `bash $S/verificar.sh voicefix 1 --rojo 'cd services/voice && uv run --extra dev pytest -q tests -k "no_espera_la_sintesis or cupo_del_bot"'`
- Verde: `bash $S/verificar.sh voicefix 1 'cd services/voice && uv run --extra dev pytest -q'`

## Tarea 2: el corte del barge-in se reintenta

Archivos: `service.py`, tests.

Contrato:
- `STOP_ATTEMPTS: Final = 3`, `STOP_RETRY_PAUSE_S: Final = 0.02` en `service.py`.
- `_stop_sink(sink) -> bool`: intenta `player.stop` hasta `STOP_ATTEMPTS` veces con esa pausa entre intentos;
  `True` al primer éxito. Cada fallo intermedio se registra como `warning`; si todos fallan, `log.error("no se pudo
  cortar", ...)` y `False`. Nunca lanza `PlaybackError`.
- `on_floor` y `speak` (el corte tras `play` cuando el piso cambió) usan este `_stop_sink`.
- `test_barge_in_aunque_go2rtc_falle_al_cortar` sigue verde (con `fail_stop` siempre, termina sin colgarse).

Tests:

```python
async def test_el_corte_se_reintenta_si_go2rtc_falla_una_vez(h: Harness) -> None:
    await h.service.on_floor(floor(generation=7))
    await _speak(h, generation=7)
    fallos = iter([True, False])
    original = h.player.stop

    async def stop_que_falla_una_vez(sink: str) -> None:
        h.player.fail_stop = next(fallos, False)
        await original(sink)

    h.player.stop = stop_que_falla_una_vez  # type: ignore[method-assign]
    await h.service.on_floor(floor(holder="owner", generation=8))
    assert [a for a, _ in h.player.actions()].count("stop") == 2


async def test_corte_que_siempre_falla_hace_tres_intentos_y_no_lanza(h: Harness) -> None:
    await h.service.on_floor(floor(generation=7))
    await _speak(h, generation=7)
    h.player.fail_stop = True
    await h.service.on_floor(floor(holder="owner", generation=8))
    assert [a for a, _ in h.player.actions()].count("stop") == 3
```

Verificación:
- Rojo: `bash $S/verificar.sh voicefix 2 --rojo 'cd services/voice && uv run --extra dev pytest -q tests -k "corte"'`
- Verde: `bash $S/verificar.sh voicefix 2 'cd services/voice && uv run --extra dev pytest -q'`

## Tarea 3: el audio de texto libre vence

Archivos: `config.py`, `cache.py`, `main.py`, `services/voice/.env.example`, `deploy/.env.example` solo si ya lista
las variables de voice (si no, no tocar deploy), tests.

Contrato:
- `Settings.voice_free_ttl_s: float = Field(default=900.0, ge=10, le=86400)`.
- `SynthCache(..., free_ttl_s: float = 900.0, clock: Callable[[], float] = time.time)` (keywords, con default para
  no romper los constructores existentes).
- `SynthCache.sweep_free() -> int`: borra los `free/*.wav` (y `free/*.tmp`) con `st_mtime` más viejo que
  `clock() - free_ttl_s`; devuelve cuántos borró. `lookup` de un `free` vencido lo trata como ausente (lo borra y
  devuelve `None`).
- `get_or_synthesize` de `free` llama a `sweep_free()` además del desalojo por cantidad.
- `main.build_app` pasa `free_ttl_s=settings.voice_free_ttl_s`; el `lifespan` agrega una tarea que llama
  `sweep_free` al arrancar y cada 60 s (`asyncio.to_thread`), cancelada al cerrar como las demás. Un fallo del
  barrido se registra (solo el tipo de excepción) y no tumba la tarea.
- Las frases (`phrases/`) nunca vencen.

Tests:

```python
def test_el_texto_libre_vence(tmp_path: Path) -> None:
    reloj = [1_000_000.0]
    cache = SynthCache(tmp_path, FakeEngine(), "f" * 64, 100, free_ttl_s=60.0, clock=lambda: reloj[0])
    r = cache.get_or_synthesize("hola visitante", "free")
    wav = tmp_path / r.relative
    os.utime(wav, (reloj[0], reloj[0]))
    reloj[0] += 61
    assert cache.sweep_free() == 1
    assert not wav.exists()


def test_las_frases_no_vencen(tmp_path: Path) -> None:
    reloj = [1_000_000.0]
    cache = SynthCache(tmp_path, FakeEngine(), "f" * 64, 100, free_ttl_s=60.0, clock=lambda: reloj[0])
    r = cache.get_or_synthesize("Deje el paquete", "phrases")
    os.utime(tmp_path / r.relative, (reloj[0], reloj[0]))
    reloj[0] += 10_000
    cache.sweep_free()
    assert (tmp_path / r.relative).exists()


def test_ttl_tiene_limites(...) -> None:
    # Settings con voice_free_ttl_s=5 y =90000 → ValidationError (usar el patrón de tests/test_config.py)
```

Verificación:
- Rojo: `bash $S/verificar.sh voicefix 3 --rojo 'cd services/voice && uv run --extra dev pytest -q tests -k "vence or ttl"'`
- Verde: `bash $S/verificar.sh voicefix 3 'cd services/voice && uv run --extra dev pytest -q'`

## Tarea 4: cambiar el modelo invalida caché y latentes

Archivos: `xtts.py`, `tests/test_xtts.py`.

Contrato:
- `model_fingerprint(models_dir: Path) -> str` en `xtts.py`: sha256 de, para cada archivo de
  `REQUIRED_MODEL_FILES` en ese orden, `nombre \0 tamaño \0 st_mtime_ns`. No lee el contenido (model.pth pesa ~1,8 GB).
- `XttsEngine` calcula esa huella al construirse; `engine_id` = `f"xtts-v2-{idioma}-{huella[:16]}"`; los latentes se
  guardan con clave `f"{fingerprint}-{huella[:16]}"` (`store.load_or_compute`), así `LatentStore` borra los viejos.
- `prune_phrases` (ya existente) borra las frases de la clave anterior en la siguiente pre-síntesis: no hay que
  agregar nada.

Tests (con el fixture `fake_tts` y `models_dir` de `test_xtts.py`):

```python
def test_cambiar_el_modelo_cambia_engine_id_y_latentes(fake_tts, models_dir, samples_dir, tmp_path) -> None:
    a = _engine(models_dir, samples_dir, tmp_path / "data")
    (models_dir / "model.pth").write_bytes(b"otro checkpoint distinto")
    b = _engine(models_dir, samples_dir, tmp_path / "data")
    assert a.engine_id != b.engine_id
    assert len(list((tmp_path / "data" / "latents").glob("*.bin"))) == 1


def test_mismo_modelo_misma_huella(models_dir: Path) -> None:
    assert model_fingerprint(models_dir) == model_fingerprint(models_dir)
```

(Ajustar la firma de `_engine` a la real del archivo.)

Verificación:
- Rojo: `bash $S/verificar.sh voicefix 4 --rojo 'cd services/voice && uv run --extra dev pytest -q tests/test_xtts.py'`
- Verde: `bash $S/verificar.sh voicefix 4 'cd services/voice && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'`

## Verificación final

- `bash $S/verificar.sh voicefix final 'cd services/voice && uv run --extra dev pytest -q && uv run --extra dev ruff check . && uv run --extra dev ruff format --check . && uv run --extra dev mypy src'`
- `bash $S/verificar.sh voicefix final 'red-team-fuzzer .'`
- `bash $S/verificar.sh voicefix final 'universal-pattern-detector --with-semgrep .'`

Si `mypy src` no es el comando del servicio, usar el que declare `services/voice/pyproject.toml` y dejarlo dicho en
`verificacion.txt`.

Commits por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Cancelar una síntesis XTTS en curso (no se puede desde `to_thread`).
- Persistencia de Mosquitto (`config/mosquitto/mosquitto.conf`): va en el carril de despliegue.
- agent, core, bot, web, deploy (salvo la línea de `.env.example` de la Tarea 3).

PLAN_LISTO
