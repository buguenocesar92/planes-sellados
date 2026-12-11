Revisé el plan, el diff (cada archivo de código y de test, línea a línea), `log.txt` y `verificacion.txt`. Encontré un problema que obliga a corregir: un test de aceptación no prueba lo que pide el plan.

**Lo que está bien:**
- **Configuración y compose:**
  - `go2rtc.yaml.example` define `rtsp.username`/`password` desde el entorno.
  - Las dos rutas de Frigate usan `{FRIGATE_GO2RTC_RTSP_*}`.
  - El compose entrega las credenciales solo a go2rtc, frigate y agent, todas con `:?` y del mismo origen.
- **Agente:**
  - `build_ffmpeg_argv` codifica usuario y clave con `quote(..., safe="")`.
  - `Settings` exige usuario (`^[a-z0-9_]{3,32}$`) y clave (`SecretStr`, de 24 a 64 caracteres, solo alfanuméricos).
  - `session.py:70` extrae la clave con `get_secret_value()`.
  - El proceso hijo de ffmpeg sigue con un entorno mínimo (solo `PATH`), y ni `FfmpegCapture` ni `Settings` dejan ver la clave en `repr`.
- **Smoke:**
  - Las credenciales se expanden dentro del contenedor (`\$`), nunca en el host.
  - El rechazo se prueba desde `voice` por nombre de red: el log muestra `401 Unauthorized`.
  - La lectura con credenciales se prueba desde `agent`, y la corrida termina en `SMOKE OK`.
  - Las credenciales aleatorias cumplen los patrones: usuario de 16 caracteres hex, clave de 64.
- **Verificaciones:** los rojos de las tareas 1 y 2 fallan por la razón esperada y los verdes salen con código 0 (pytest, ruff, format, mypy). El primer verde de la tarea 2 salió con código 1 (`Found 8 errors`) y se corrigió en la corrida siguiente. `red-team-fuzzer` reporta 0 hallazgos. `universal-pattern-detector` reporta 0 altos y 0 medios, más 2 bajos (olores de diseño en `session.py`).
- **Cambio fuera del plan, aceptable:** `TELEGRAM_ALLOWED_CHAT_IDS=0→1` en `smoke.sh` va en su propio commit (`e17b769`). Hacía falta porque con 0 el smoke se caía antes de llegar al RTSP. El ajuste de la regex en `test_config_contrato.py` sigue protegiendo contra credenciales literales y suma un test que solo permite marcadores `{FRIGATE_*}`.

**Cambio necesario:**

1. **`services/agent/tests/test_config.py:82-87` (`test_el_agente_exige_credenciales_rtsp`)**
   - **Qué está mal:** el plan pide construir `Settings` "con los mismos valores que make_settings pero sin go2rtc_rtsp_password". La implementación omite **también** `go2rtc_rtsp_username`. Así el `ValidationError` salta por el usuario faltante, y el test seguiría en verde aunque la clave tuviera un valor por defecto o fuera opcional. No prueba que la clave sea obligatoria.
   - **Corrección exacta:** pasar el usuario y dejar fuera solo la clave, y comprobar que el error es de ese campo. Por ejemplo:
     ```python
     def test_el_agente_exige_credenciales_rtsp(tmp_path: Path) -> None:
         with pytest.raises(ValidationError) as exc:
             Settings(
                 sentinel_internal_token="t" * 40,
                 mqtt_password="clave",
                 cameras_file=tmp_path / "cameras.yml",
                 go2rtc_rtsp_username="agente",
             )
         assert {e["loc"][0] for e in exc.value.errors()} == {"go2rtc_rtsp_password"}
     ```
     Agregar el caso simétrico (con clave y sin usuario), cuyo error debe ser solo de `go2rtc_rtsp_username`.
   - **Evidencia:** volver a correr `bash $S/verificar.sh secrtsp 2 '…pytest… && ruff … && mypy src'` y dejar la salida en `verificacion.txt`.

VEREDICTO: CAMBIOS
