Revisión de la implementación contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-vigilancia/plan.md) (ronda 1 de 4), contrastando [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-vigilancia/diff.patch), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-vigilancia/log.txt) y [verificacion.txt](file:///home/cesar/xeon-monitor/.superpowers/minimax/monitor-vigilancia/verificacion.txt).

### Cumplimiento por tarea

- **Tarea 1 ([app/alerts.py](file:///home/cesar/xeon-monitor/app/alerts.py), [tests/test_vigilancia.py](file:///home/cesar/xeon-monitor/tests/test_vigilancia.py#L20-L100), [tests/test_robustez.py](file:///home/cesar/xeon-monitor/tests/test_robustez.py#L83-L85))**:
  - `FanWatch` ([app/alerts.py](file:///home/cesar/xeon-monitor/app/alerts.py#L172-L216)): omite puertos en `0` nunca vistos, registra vistos cuando `rpm > 0`, publica `ok`/`detenido`/`sin lectura` en orden, filtra booleanos/no-dict y aplica cooldown por etiqueta.
  - `DiskWatch` ([app/alerts.py](file:///home/cesar/xeon-monitor/app/alerts.py#L219-L302)): implementa `disk_unreadable` y `ausentes` con orden alfabético, cooldown independiente y reinicio de `disk_missing` al reaparecer el disco.
  - `build_message` ([app/alerts.py](file:///home/cesar/xeon-monitor/app/alerts.py#L305-L344)): filtra elementos no `dict` en procesos, contenedores y ventiladores, y formatea hasta 6 ventiladores (`RPM` / `DETENIDO` / `sin lectura`).
  - `send_telegram` ([app/alerts.py](file:///home/cesar/xeon-monitor/app/alerts.py#L355-L403)): ante `HTTPError` registra código y campo `description` recortado a 200 caracteres y con cualquier aparición del token reemplazada por `***`.

- **Tarea 2 ([app/collect.py](file:///home/cesar/xeon-monitor/app/collect.py#L60-L163))**:
  - `parse_coretemp` y `_margenes_por_nucleo`: calculan `margin` por núcleo respecto del `tjmax` del paquete (o `None` si falta alguno o no hay paquete).
  - `read_throttle_counts`: recorre `cpu<N>`, suma `core_throttle_count` y el máximo por `physical_package_id` de `package_throttle_count`, ignorando no enteros/ausentes y devolviendo `None` si no leyó ningún contador.

- **Tarea 3 ([app/smart.py](file:///home/cesar/xeon-monitor/app/smart.py#L68-L185))**:
  - `read_device` captura `Exception` dejando el nombre del tipo en `error`; `collect_once` marca `"sin discos detectados"` si `scan_devices()` devuelve `[]`.
  - `ciclo_rapido` y `ciclo_smart` separan bloques en `try/except` y registran solo el bloque y `type(exc).__name__` sin rutas ni mensajes.
  - `run_forever(stop=None)` ejecuta `_bucle_smart` en hilo daemon `xeon-smart` y termina al activarse `stop` sin esperar al hilo SMART.

- **Tarea 4 ([app/main.py](file:///home/cesar/xeon-monitor/app/main.py))**:
  - Implementa `_enviar`, `_enviar_con_reintentos`, actualización de `_last_alert_sent_epoch` / `_telegram_ultimo_fallo` en `_enviar` y `POST /api/test-alert`.
  - `_collect_cpu` devuelve `total = None` si falla `psutil.cpu_percent`, agrega `freq.per_core`/`cur_min`/`cur_max`; `_collect_throttle` calcula incrementos positivos y actualiza `throttling_sospecha` y aviso con cooldown.
  - `_collect_fast` integra `_fan_watch`, filtrado de contenedores y particiones + `disks_usage_error`, `_smart_watch`, `_disk_watch.ausentes` y protege todo el bloque de alertas en `try/except` para garantizar `_set_snapshot`.
  - `_snapshot_publico()`, `/api/metrics`, `/api/stream`, `/healthz` (200/503) y `_revisar_recolector` + `_vigilante_loop` cumplen el contrato.

- **Tarea 5 ([app/templates/dashboard.html](file:///home/cesar/xeon-monitor/app/templates/dashboard.html), [tests/test_panel.py](file:///home/cesar/xeon-monitor/tests/test_panel.py), [scripts/verificar-panel.py](file:///home/cesar/xeon-monitor/scripts/verificar-panel.py))**:
  - `repintar` conserva scroll y foco por `data-clave` y aísla errores por sección; regiones con scroll tienen `tabindex="0"`, `role="region"` y `aria-label` sin `.tabla-scroll` anidado en `#contenedores`.
  - Frescura basada en cambios de `ts` local, `#conexion` (`role="status"`), `#anuncio-nivel` (`.solo-lector`), `#pausar`, `main[aria-busy="true"]`, texto `ALTA`/`CRÍTICA`/`!` en medidores y núcleos, tipografía mínima `0.75rem`, contrastes `>= 3:1` (barras) y `>= 4.5:1` (textos) verificados en `test_panel.py`, ventiladores/throttling/márgenes/errores/fallos de Telegram visibles y reintento de SSE a 30 s.
  - `scripts/verificar-panel.py` implementa las 7 comprobaciones en Chromium `390x844` sin pulsar `#probar`.

- **Seguridad y alcance**:
  - Sin `innerHTML`, sin secretos expuestos en logs ni respuestas, sin comandos con `shell=True`, sin SSRF ni lectura de archivos de credenciales.
  - **Desviación justificada en Tarea 6**: Docker enmascara con un tmpfs vacío `/sys/devices/system/cpu/cpu*/thermal_throttle` dentro del contenedor. Para cumplir la verificación viva `salud-ok`, MiniMax añadió `THROTTLE_SYS_PATH` en [app/collect.py](file:///home/cesar/xeon-monitor/app/collect.py#L25) (manteniendo `/sys/devices/system/cpu` como valor por defecto), el montaje de solo lectura `/host/cpu` en [docker-compose.yml](file:///home/cesar/xeon-monitor/docker-compose.yml#L30-L33) y un test dedicado en [tests/test_vigilancia.py](file:///home/cesar/xeon-monitor/tests/test_vigilancia.py#L415-L430).
  - Nota menor en [verificacion.txt](file:///home/cesar/xeon-monitor/.superpowers/minimax/monitor-vigilancia/verificacion.txt#L715-L784): `pytest` (`78 passed`) corrió antes de extraer `_margenes_por_nucleo` en el commit `b66a175`; tras ese cambio se volvieron a ejecutar `universal-pattern-detector`, `red-team-fuzzer`, el redespliegue y las pruebas vivas (`salud-ok`, `panel-ok`, logs sin errores).

VEREDICTO: APROBADO
