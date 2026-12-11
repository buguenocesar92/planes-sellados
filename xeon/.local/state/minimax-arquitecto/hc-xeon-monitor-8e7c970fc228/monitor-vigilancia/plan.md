# Plan: vigilancia completa y panel accesible (`monitor-vigilancia`), revisión 3

Objetivo (César, 21-nov: «continúa… completa todas las funcionalidades y despliega»): cerrar las brechas que
encontraron tres auditorías del arquitecto sobre el monitor ya desplegado (HEAD 652e160): requisitos funcionales,
fallos silenciosos y WCAG 2.2 AA del panel vivo.

## Estado al 2026-11-22 (léelo antes que nada)

- Las tareas 1 a 5 están **cumplidas** en HEAD (`da75762`). La revisión 1 y la revisión 2 lo confirman. Su código y
  sus tests no se tocan. Se dejan abajo tal cual, como referencia.
- La revisión 2 encontró dos fallos de **evidencia**, no de código. Ninguno lleva la marca literal `[REPETIDO]`,
  pero el primero ya salió como nota en la revisión 1 (`revision-1.md:34`) y otra vez en la revisión 2. Los dos se
  tratan como repetidos:
  1. El `PYTEST tests` final (`verificacion.txt:651-664`, 78 passed) corrió **antes** del commit `b66a175`, que
     extrajo `_margenes_por_nucleo` en `app/collect.py:103-114`. Nadie volvió a correr los tests sobre el código
     final.
  2. Tras el último `docker compose up -d --build` (`verificacion.txt:705-775`) se repitieron los pasos 1, 2, 4 y 5
     de la tarea 6, pero **no el 3 (`/healthz`) ni el 6 (`ss`)**. Esos dos solo corrieron sobre el despliegue
     anterior (`verificacion.txt:639-650`).
- **Lo único que queda es la Tarea 7**: volver a generar la evidencia en un orden fijo y con una autocomprobación
  que falla si falta algo. No hay que escribir código.

## Diagnóstico

Medido el 2026-11-21 sobre `http://100.88.136.51:8095` y el código de HEAD 652e160. Es el diagnóstico original, ya
resuelto por las tareas 1 a 5.

Fallos silenciosos (lo más grave):
1. **Datos congelados mostrados como frescos.** `app/templates/dashboard.html:569-592` calcula «actualizado hace N s»
   con la hora de llegada de cada trama (`ultimoRecibido = Date.now()`). Pero `/api/stream` (`app/main.py:389-398`)
   reenvía la última foto cada 2 s aunque el recolector esté colgado o haya muerto. Nada vigila que
   `SNAPSHOT["ts"]` avance, y `/api/metrics` responde 200 siempre.
2. **Telegram caído pierde avisos de una sola vez.** En `app/main.py:263-280`, `_enviar` hace un solo intento. Los
   avisos «SIN SENSORES», «SENSORES restablecidos» y «NORMALIZADO» no se repiten nunca. `send_telegram`
   (`app/alerts.py:274-276`) solo registra el tipo de excepción, así que no se distingue un 400 «chat not found» de
   un 429. El panel no muestra ningún fallo de envío.
3. **Discos que desaparecen o no se pueden leer no avisan.** `DiskWatch.evaluate` (`app/alerts.py:181-209`) solo
   mira `FAILED` y temperatura. Si `smartctl --scan` no devuelve discos, `collect_once` (`app/smart.py:93-96`)
   publica `disks: []` como dato fresco.
4. **SMART caducado no avisa** (`app/main.py:322-325`). El panel dice «Sin datos SMART disponibles todavía»
   (`dashboard.html:374-377`) aunque el servicio `smart` lleve días caído.
5. **`smart` se traga sus errores.** `app/smart.py:135-149` tiene tres `except Exception: pass`. `read_device`
   (`smart.py:81`) no captura un `AttributeError` de `parse_smart`, y un disco raro tumba el SMART de todos. SMART
   corre en el mismo bucle que Docker y particiones: un `smartctl` colgado (20 s por disco) deja caducos esos datos.
6. **Particiones caducadas sin marca.** `app/main.py:299` descarta el `error` de `_read_shared(DISKS_FILE, 60)`.
7. **Un error al armar una alerta pierde la foto del ciclo.** En `app/main.py:309-330`, si `build_message` lanza
   (por ejemplo, con `docker.json` que trae `"containers": [null]`), `_set_snapshot` no se ejecuta en ese ciclo.
8. **Errores de dibujo silenciados.** En `dashboard.html:608`, el `catch` de la trama traga cualquier error de un
   `pintar*`, y las secciones siguientes quedan viejas bajo «En línea».
9. **Valores falsos como reales.** En `app/main.py:164-167`, si `psutil.cpu_percent` falla se publica `0.0`.

Requisitos incompletos:
10. **`POST /api/test-alert` no actualiza «Último envío»** (`app/main.py:417` llama a `send_telegram` directo).
11. **Ventiladores.** El host expone 5 en `nct6779`: fan1≈2690 y fan2≈2640 RPM; fan3-5 marcan 0 porque no están
    conectados. `_collect_fans` (`main.py:146-160`) los publica todos. `build_message` (`alerts.py:234-241`) toma
    `fans[:3]` y escribe «sin lectura» para 0 RPM: un ventilador conectado que se detiene no se distingue de uno
    que no existe. El panel no muestra ventiladores.
12. **Throttling débil.** `main.py:187` solo sospecha throttling con la CPU total sobre 80 %. El host tiene contadores
    reales en `/sys/devices/system/cpu/cpu*/thermal_throttle/{core,package}_throttle_count` (hoy en 0). No se
    publica la frecuencia actual por núcleo. `freq.min/max` son límites del hardware y el panel los muestra como
    lecturas (`dashboard.html:409-410`).
13. **Margen a TjMax solo por paquete** (`app/collect.py:67` frente a `:73`).
14. **SSE no se reintenta** tras el primer fallo (`dashboard.html:610-614`).

Accesibilidad (auditoría con Playwright + axe):
15. **Foco y scroll se pierden cada 2 s** en las regiones con scroll: `replaceChildren()` recrea el contenedor
    (`dashboard.html:314, 329, 372, 507-529`). Criterios 2.1.1 y 2.4.3.
16. **Regiones con scroll sin nombre ni rol** (axe `scrollable-region-focusable`, 3 nodos). El anillo de foco queda
    recortado por el `overflow` del padre. Criterios 4.1.2, 2.4.7 y 2.4.11.
17. **CLS de 0,446 (escritorio) y 0,663 (móvil).**
18. **Medidores solo por color.** Criterio 1.4.1.
19. **Relleno de barra contra la pista bajo 3:1.** Criterio 1.4.11.
20. **Sin mensajes de estado.** Criterio 4.1.3.
21. **Sin pausa del refresco.** Criterio 2.2.2.
22. **Nombres truncados**, con el texto completo solo en `title`.
23. Tipografías de 0,62-0,72 rem; el botón no tiene `:active`; el `⚠` se lee en voz alta.

Estado actual (revisión 2): el código cumple el plan. La evidencia no cumple: ver «Estado al 2026-11-22».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Las tareas 1 a 5 son vigilantes pequeños con estado, del mismo
  estilo que `SensorWatch`/`DiskWatch`, y se reutiliza `SensorWatch`. La tarea 7 solo vuelve a correr comandos y no
  tiene diseño.

## Cambios al plan

- **Nueva Tarea 7**: es la única pendiente. Reemplaza el «Final» anterior y vuelve a hacer los pasos de la tarea 6
  en un orden fijo, con un paso de árbol limpio sobre HEAD y una autocomprobación de `verificacion.txt` que imprime
  `evidencia-ok`.
- **Tarea 6**: se registra la desviación que ya aceptaron las dos revisiones. Son el montaje de solo lectura
  `/sys/devices/system/cpu:/host/cpu:ro` y `THROTTLE_SYS_PATH` en `docker-compose.yml`, y el valor por defecto en
  `app/collect.py`, con su test. Docker tapa `thermal_throttle` con un tmpfs vacío y sin ese montaje el paso
  `salud-ok` es imposible.
- Ningún criterio de aceptación cambia. La cifra «78 passed» se vuelve a exigir como «0 fallos y al menos 78 passed».

## Reglas para el constructor

- Comando de tests (contenedor efímero), desde `/home/cesar/xeon-monitor`:
  `docker run --rm -v "$PWD":/srv -w /srv python:3.11-slim sh -c "pip install -q --root-user-action=ignore -r requirements.txt -r requirements-dev.txt && PYTHONDONTWRITEBYTECODE=1 python -m pytest -q -p no:cacheprovider <ruta>"`
  (en adelante `PYTEST <ruta>`).
- Nunca leer ni tocar `.env` ni `~/.config/ci-xeon/telegram.env`. Nunca enviar un Telegram real. Nunca pulsar
  `#probar` ni llamar a `/api/test-alert`.
- Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: vigilantes de ventiladores y discos, mensajes y log de Telegram (`app/alerts.py`) (CUMPLIDA, no tocar)

Archivos: `app/alerts.py`, `tests/test_vigilancia.py`, `tests/test_robustez.py` (solo `test_disk_watch`).

Contratos:
- `class FanWatch:`
  - Firma: `__init__(self, cooldown: float = 300.0)` y
    `evaluate(self, fans, now: float) -> tuple[list[dict], list[str]]`.
  - Si `fans` no es lista, devuelve `([], [])`. Ignora los elementos que no sean `dict` o no tengan `label`.
  - `label` pasa por `_limpio()` y se recorta a 80 caracteres.
  - Si `rpm` es numérico y no es `bool`, se publica `int(rpm)`. Cualquier otra cosa se publica como `None`.
  - Un ventilador con `rpm > 0` queda «visto» (en memoria del proceso).
  - Publica, en el orden de entrada, `{"label", "rpm", "estado"}`. `estado` es `"ok"` si `rpm > 0`, `"detenido"`
    si `rpm == 0` y ya fue visto, y `"sin lectura"` si `rpm is None`.
  - Un ventilador con `rpm == 0` que nunca fue visto (no conectado) NO se publica.
  - Aviso, con cooldown independiente por label: `"🌀 VENTILADOR Xeon {label} detenido (0 RPM)"` por cada
    ventilador visto que esté en 0.
- `DiskWatch.evaluate`:
  - Nuevo tipo `"disk_unreadable"`: el disco no es `FAILED` ni está caliente, y (`health` no es `"PASSED"` o
    `error` es verdadero).
  - Mensaje exacto: `💽 DISCO {device} ({model}): SMART ilegible ({detalle})`. `detalle` es `_limpio(error)[:80]` si
    hay error; si no, la salud (`"DESCONOCIDO"` si viene vacía).
  - Mismo cooldown por `(device, tipo)` y mismo registro en `last`.
- `DiskWatch.ausentes(self, disks, now: float) -> list[tuple[str, str]]`:
  - Si `disks` no es lista, devuelve `[]` sin tocar el estado.
  - Registra como vistos los `device` presentes, saneados igual que en `evaluate`.
  - Por cada disco visto que falte, en orden alfabético: `("disk_missing", "💽 DISCO {device}: ya no aparece en SMART")`.
    Lleva cooldown por `(device, "disk_missing")` y registro en `last`.
  - Cuando un disco reaparece, se borra su cooldown de `disk_missing`.
- `build_message`:
  - Ignora los elementos que no sean `dict` en procesos y contenedores.
  - Muestra hasta 6 ventiladores: `rpm > 0` → `"{label} {rpm} RPM"`; `rpm == 0` → `"{label} DETENIDO"`; `rpm`
    ausente o `None` → `"{label} sin lectura"`; lista vacía → `"sin lectura"`.
- `send_telegram`:
  - Ante `urllib.error.HTTPError`: `LOG.error("fallo al enviar a Telegram: HTTP %s %s", code, descripcion)`.
    `descripcion` es el campo `description` del cuerpo JSON (o vacío), recortado a 200 caracteres y con el token
    reemplazado por `***`.
  - Otras excepciones: solo el tipo.

Cambio autorizado en `tests/test_robustez.py::test_disk_watch`:
```python
    assert [k for k, _ in w.evaluate([{"device": "/dev/sda", "temp": None, "health": "DESCONOCIDO"}], 400)] == ["disk_unreadable"]
    assert w.last[-2]["device"] == "/dev/nvme0" and w.last[-2]["kind"] == "disk_failed"
    assert w.last[-1] == {"device": "/dev/sda", "kind": "disk_unreadable", "ts": 400}
```

Tests: los de `tests/test_vigilancia.py` ya escritos (`test_fanwatch_omite_no_conectados_y_avisa_detenido`,
`test_build_message_ventiladores_y_entrada_sucia`, `test_send_telegram_registra_codigo_y_descripcion_sin_token`,
`test_disk_watch_ilegible`, `test_disk_watch_ausentes`). Son la copia exacta del plan sellado anterior y no se
modifican.

Verificación: `PYTEST tests/test_vigilancia.py tests/test_robustez.py tests/test_alerts.py` → 0 fallos.

## Tarea 2: contadores de throttling y margen por núcleo (`app/collect.py`) (CUMPLIDA, no tocar)

Contratos:
- `read_throttle_counts(base) -> dict | None`:
  - Recorre `base/cpu<N>` (solo nombres `cpu` + dígitos).
  - `core` es la suma de los `core_throttle_count`.
  - `package` es la suma, por cada `physical_package_id`, del máximo de `package_throttle_count`.
  - Ignora los valores no enteros y los archivos ausentes. Si no leyó ningún contador, devuelve `None`.
  - El valor por defecto de `base` sale de `THROTTLE_SYS_PATH`, si está definida, o es `/sys/devices/system/cpu`
    (desviación aceptada, ver Tarea 6).
- `parse_coretemp`: cada núcleo lleva `"margin"` = `round(tjmax_del_paquete - temp, 1)`, o `None`. La extracción
  `_margenes_por_nucleo` (`b66a175`) está aceptada.

Tests ya escritos: `test_read_throttle_counts` y `test_parse_coretemp_margen_por_nucleo`, más el test de
`THROTTLE_SYS_PATH`.

Verificación: `PYTEST tests/test_vigilancia.py tests/test_collect.py` → 0 fallos.

## Tarea 3: servicio `smart` que no calla y no se bloquea (`app/smart.py`) (CUMPLIDA, no tocar)

Contratos:
- `LOG = logging.getLogger(__name__)`.
- `read_device` captura `Exception` y deja el tipo en `error`.
- `collect_once()`: si no hay discos, devuelve `{"updated", "disks": [], "error": "sin discos detectados"}`.
- `ciclo_rapido(get_json)` registra `LOG.warning("fallo al publicar %s: %s", bloque, type(exc).__name__)`, con
  `bloque` `docker` o `discos`, y nunca lanza.
- `ciclo_smart() -> bool` hace lo mismo con el bloque `smart`.
- `run_forever(stop=None)` corre SMART en el hilo daemon `xeon-smart`, con `while not stop.is_set(): ...`, y el
  ciclo rápido en el hilo principal.

Tests ya escritos: `test_read_device_error_inesperado_queda_en_su_ficha`, `test_collect_once_sin_discos_marca_error`,
`test_ciclo_rapido_registra_fallos_sin_romper`, `test_ciclo_smart_registra_fallo` y `test_run_forever_smart_en_hilo_propio`.

Verificación: `PYTEST tests/test_vigilancia.py tests/test_aislamiento.py` → 0 fallos.

## Tarea 4: servidor y recolector (`app/main.py`) (CUMPLIDA, no tocar)

Contratos (ya implementados):
- `_telegram_ultimo_fallo`, `_fan_watch`, `_smart_watch` (120 s), `_recolector_watch` (30 s), `FRESCURA_SEC = 10.0`
  y los globales de throttling.
- `_enviar` y `_enviar_con_reintentos` (esperas de 30, 120 y 300 s).
- `/api/test-alert` registra la hora del envío y la del fallo.
- `_collect_cpu` publica `total = None` si falla la lectura, y agrega `per_core`, `cur_min` y `cur_max`.
- `_collect_throttle`: avisa con cooldown monotónico.
- `_collect_fast`:
  - publica ventiladores, contenedores filtrados y `disks_usage_error`;
  - usa `_smart_watch` para avisar de pérdida y regreso de SMART, y `ausentes` para los discos que faltan;
  - envuelve las alertas en `try/except` con `LOG.exception("fallo al evaluar alertas")`.
- `_snapshot_publico` agrega `edad_s` y `congelado`. `/healthz` responde 200 o 503.
- `_revisar_recolector` y el hilo `xeon-vigilante`.

Tests ya escritos en `tests/test_vigilancia.py` (fixture `capturar`, de `test_enviar_con_reintentos` a
`test_vigilante_del_recolector`).

Verificación: `PYTEST tests` → 0 fallos.

## Tarea 5: panel (`app/templates/dashboard.html`) y verificador vivo (`scripts/verificar-panel.py`) (CUMPLIDA, no tocar)

Contratos (ya implementados):
- `repintar` conserva foco y scroll por `data-clave` y aísla los errores de cada sección.
- `region()` con `tabindex="0"`, `role="region"` y `aria-label`.
- Frescura calculada desde el `ts` de la trama (`"En línea"`, `"datos congelados"`, `"sin conexión"`, `"esperando datos"`).
- `role="status"` y `#anuncio-nivel`.
- `#pausar` con `aria-pressed`.
- `main[aria-busy]` contra el CLS.
- Medidores con `ALTA`/`CRÍTICA`/`!`, contrastes ≥ 3:1 y ≥ 4.5:1, nombres completos y fuentes de al menos 0.75 rem.
- Secciones de ventiladores, SMART y particiones con error, frecuencias, throttling, TjMax y el último fallo de
  Telegram.
- SSE con reintento a 30 s.
- `scripts/verificar-panel.py` hace las 7 comprobaciones e imprime `panel-ok`.

Tests ya escritos: `tests/test_panel.py` (`test_contraste_barras_y_textos`, `test_estructura_accesible_y_datos_nuevos`,
`test_tipografia_minima`).

Verificación: `PYTEST tests` → 0 fallos, y
`/home/cesar/Dev/skillspector/.venv/bin/python -m py_compile scripts/verificar-panel.py` → salida 0.

## Tarea 6: redespliegue y prueba viva (CUMPLIDA salvo la evidencia: se rehace en la Tarea 7)

Archivos:
- `docker-compose.yml`, ya modificado y aceptado: en el servicio `web` se monta `/sys/devices/system/cpu:/host/cpu:ro`
  y se define `THROTTLE_SYS_PATH`.
- No tocar `.env`.

Comandos y salidas esperadas (los seis se ejecutan otra vez, en orden, en la Tarea 7):
1. `docker compose up -d --build && sleep 25 && docker compose ps --format '{{.Service}} {{.State}}'` → `smart running`
   y `web running`.
2. El `curl .../api/metrics | python3 -c '...'` → `salud-ok`. Es el comando exacto de la Tarea 7, paso 4.
3. `curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://100.88.136.51:8095/healthz` → `200`.
4. `/home/cesar/Dev/skillspector/.venv/bin/python scripts/verificar-panel.py http://100.88.136.51:8095/` → `panel-ok`.
5. `docker compose logs ... | python3 -c '...'` → `0`.
6. `ss -Hltn | python3 -c '...'` → `['100.88.136.51:8095']`.

## Tarea 7: evidencia final sobre HEAD, en orden fijo (PENDIENTE: lo único por hacer)

**Qué corrige:** los dos puntos de la revisión 2. No se edita ningún archivo de `app/`, `tests/`, `scripts/` ni
`docker-compose.yml`. Si un paso falla: **detenerse**, no corregir código y reportar la salida. El único archivo que
cambia es `.superpowers/minimax/monitor-vigilancia/verificacion.txt`, y lo escribe `verificar.sh`.

Por qué fallaron los dos intentos anteriores: los tests corrieron antes del último commit de código, y tras el último
redespliegue solo se repitió una parte de los pasos. La regla nueva: **todos los pasos, del 1 al 11, en este orden y
en la misma sesión**. Si se vuelve a desplegar (paso 3), hay que repetir del paso 3 al 11.

Cada paso se pega tal cual en una terminal bash. El heredoc con `'EOF'` entre comillas evita todo problema de
comillas, así que no hay que reescribir nada.

**Paso 0** (prepara la sesión):
```bash
cd /home/cesar/xeon-monitor
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
git log -1 --format='%H %s'
```
La salida esperada es el hash de HEAD (hoy empieza por `da75762`). Si `git status --porcelain -- app tests scripts`
muestra algo, detenerse y reportar.

**Paso 1** (árbol limpio sobre HEAD), salida esperada: el hash de HEAD y luego `arbol-limpio`.
```bash
CMD=$(cat <<'EOF'
git rev-parse HEAD && test -z "$(git status --porcelain -- app tests scripts docker-compose.yml Dockerfile requirements.txt requirements-dev.txt)" && echo arbol-limpio
EOF
)
bash "$S/verificar.sh" monitor-vigilancia final "$CMD"
```

**Paso 2** (suite completa sobre HEAD), salida esperada: una línea `78 passed` (o más), sin `failed` ni `error`, y
`exit=0`.
```bash
CMD=$(cat <<'EOF'
docker run --rm -v "$PWD":/srv -w /srv python:3.11-slim sh -c "pip install -q --root-user-action=ignore -r requirements.txt -r requirements-dev.txt && PYTHONDONTWRITEBYTECODE=1 python -m pytest -q -p no:cacheprovider tests"
EOF
)
bash "$S/verificar.sh" monitor-vigilancia final "$CMD"
```

**Paso 3** (redespliegue con HEAD), salida esperada: `smart running` y `web running`.
```bash
CMD=$(cat <<'EOF'
docker compose up -d --build && sleep 25 && docker compose ps --format '{{.Service}} {{.State}}'
EOF
)
bash "$S/verificar.sh" monitor-vigilancia 6 "$CMD"
```

**Paso 4** (métricas), salida esperada: `salud-ok`.
```bash
CMD=$(cat <<'EOF'
curl -sf --max-time 5 http://100.88.136.51:8095/api/metrics | python3 -c 'import json,sys;j=json.load(sys.stdin);a=j["alerts"];c=j["cpu"];assert j["congelado"] is False and j["edad_s"]<5;assert a["sensores_ok"] is True and "telegram_ultimo_fallo" in a;assert len(j["cpu_temps"])==2 and all("margin" in n for p in j["cpu_temps"] for n in p["cores"]);assert [f["estado"] for f in j["fans"]]==["ok","ok"],j["fans"];assert isinstance(c["throttle"]["core"],int) and len(c["freq"]["per_core"])==len(c["per_core"]);assert j["docker"].get("containers") and "error" not in j["smart"] and j["disks_usage_error"] is None;print("salud-ok")'
EOF
)
bash "$S/verificar.sh" monitor-vigilancia 6 "$CMD"
```

**Paso 5** (`/healthz`, el que faltó), salida esperada: `200`.
```bash
CMD=$(cat <<'EOF'
curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://100.88.136.51:8095/healthz
EOF
)
bash "$S/verificar.sh" monitor-vigilancia 6 "$CMD"
```

**Paso 6** (panel vivo), salida esperada: `panel-ok`.
```bash
CMD=$(cat <<'EOF'
/home/cesar/Dev/skillspector/.venv/bin/python scripts/verificar-panel.py http://100.88.136.51:8095/
EOF
)
bash "$S/verificar.sh" monitor-vigilancia 6 "$CMD"
```

**Paso 7** (logs limpios), salida esperada: `0`.
```bash
CMD=$(cat <<'EOF'
docker compose logs --no-color --since 3m web smart | python3 -c 'import re,sys;n=len(re.findall(r"(?i)traceback|could not bind|bot[0-9]+:|fallo al publicar|fallo al evaluar",sys.stdin.read()));print(n);sys.exit(1 if n else 0)'
EOF
)
bash "$S/verificar.sh" monitor-vigilancia 6 "$CMD"
```

**Paso 8** (`ss`, el otro que faltó), salida esperada: `['100.88.136.51:8095']`.
```bash
CMD=$(cat <<'EOF'
ss -Hltn | python3 -c 'import sys;l=[x.split()[3] for x in sys.stdin if x.split()[3].endswith(":8095")];print(l);sys.exit(0 if l==["100.88.136.51:8095"] else 1)'
EOF
)
bash "$S/verificar.sh" monitor-vigilancia 6 "$CMD"
```

**Pasos 9 y 10** (escáneres), salida esperada en ambos: `0 ALTO` y `exit=0`.
```bash
bash "$S/verificar.sh" monitor-vigilancia final 'red-team-fuzzer .'
bash "$S/verificar.sh" monitor-vigilancia final 'universal-pattern-detector --with-semgrep .'
```

**Paso 11** (autocomprobación de la evidencia), salida esperada: `evidencia-ok` y `exit=0`. Si imprime `FALTA: ...` o
un `AssertionError`, repetir el paso nombrado (y, si es el 3, todo del 3 al 11).
```bash
CMD=$(cat <<'EOF'
python3 - <<'PY'
import re, subprocess, sys
b, cur = [], None
for l in open(".superpowers/minimax/monitor-vigilancia/verificacion.txt", encoding="utf-8").read().splitlines():
    m = re.match(r"### VERIFICAR inicio tarea=(\S+) rojo=\d cmd=(.*)$", l)
    if m:
        cur = {"t": m[1], "cmd": m[2], "out": []}
        continue
    m = re.match(r"### VERIFICAR fin tarea=(\S+) rojo=\d exit=(\d+)$", l)
    if m and cur is not None:
        cur["exit"] = int(m[2]); cur["out"] = "\n".join(cur["out"]); b.append(cur); cur = None
        continue
    if cur is not None:
        cur["out"].append(l)
b = [x for x in b if "evidencia-ok" not in x["cmd"]]
def ultimo(t, aguja, desde=0):
    for i in range(len(b) - 1, desde - 1, -1):
        if b[i]["t"] == t and aguja in b[i]["cmd"]:
            return i
    sys.exit("FALTA: " + aguja)
head = subprocess.check_output(["git", "rev-parse", "HEAD"], text=True).strip()
i0 = ultimo("final", "git status --porcelain")
assert b[i0]["exit"] == 0 and head in b[i0]["out"] and "arbol-limpio" in b[i0]["out"], "paso 1"
i1 = ultimo("final", "python -m pytest", i0 + 1)
assert b[i1]["exit"] == 0 and re.search(r"\b\d+ passed\b", b[i1]["out"]) and not re.search(r"\b\d+ (failed|errors?)\b", b[i1]["out"]), "paso 2"
i2 = ultimo("6", "docker compose up -d --build", i0 + 1)
assert b[i2]["exit"] == 0 and "smart running" in b[i2]["out"] and "web running" in b[i2]["out"], "paso 3"
for aguja, salida in {"/api/metrics": "salud-ok", "/healthz": "200", "verificar-panel.py": "panel-ok",
                      "docker compose logs": "0", "ss -Hltn": "['100.88.136.51:8095']"}.items():
    i = ultimo("6", aguja, i2 + 1)
    assert b[i]["exit"] == 0 and salida in b[i]["out"].splitlines(), aguja
for aguja in ("red-team-fuzzer", "universal-pattern-detector"):
    i = ultimo("final", aguja, i2 + 1)
    assert b[i]["exit"] == 0, aguja
print("evidencia-ok")
PY
EOF
)
bash "$S/verificar.sh" monitor-vigilancia final "$CMD"
```

**Paso 12** (commit de la evidencia, solo si el paso 11 dio `evidencia-ok`):
```bash
git ls-files --error-unmatch .superpowers/minimax/monitor-vigilancia/verificacion.txt >/dev/null 2>&1 \
  && git commit --only -m "Evidencia final sobre HEAD: suite, healthz y puerto tras el último despliegue" -- .superpowers/minimax/monitor-vigilancia/verificacion.txt \
  || echo "verificacion.txt no versionado: sin commit"
```

Criterios de aceptación (verificables en `verificacion.txt`):
- El último bloque `tarea=final` con `git status --porcelain` tiene `exit=0` e imprime el hash de HEAD y `arbol-limpio`.
- Después de ese bloque hay un `tarea=final` con `python -m pytest`, con `exit=0`, `N passed` (N ≥ 78) y sin `failed`.
- Después del último `docker compose up -d --build` (`tarea=6`, `exit=0`) aparecen, todos con `exit=0`, `salud-ok`,
  `200` (`/healthz`), `panel-ok`, `0` (logs) y `['100.88.136.51:8095']` (`ss`).
- `red-team-fuzzer` y `universal-pattern-detector` dan `exit=0` después de ese despliegue.
- El último bloque del archivo es la autocomprobación, con `evidencia-ok` y `exit=0`.
- `git diff --stat da75762 -- app tests scripts docker-compose.yml` sale vacío: no se cambió código.

## Fuera de alcance

- Cualquier cambio de código en `app/`, `tests/`, `scripts/`, `docker-compose.yml` o `Dockerfile`. También la nota no
  bloqueante de `foco.focus()` sin `{preventScroll: true}` en `repintar`: queda para un plan aparte.
- Revertir o rediscutir el montaje `/sys/devices/system/cpu:/host/cpu:ro` (aceptado; César queda avisado en el informe).
- Cambiar los umbrales de CPU (78/85), del semáforo (75/85) o de disco (70).
- Vigilar la caída del proceso `web` entero, o guardar los ventiladores «vistos» entre reinicios.
- El healthcheck de Docker, Netdata, los paquetes del host, Tailscale o systemd.
- Enviar alertas reales, pulsar `#probar` o llamar a `/api/test-alert`.
- Push (el repo no tiene remoto).

PLAN_LISTO
