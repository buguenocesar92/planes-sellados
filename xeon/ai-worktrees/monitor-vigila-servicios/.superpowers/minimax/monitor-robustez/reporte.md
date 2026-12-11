# Reporte de construcción — robustez y alertas completas del monitor (`monitor-robustez`)

Fecha: 2026-11-21. Repo: `/home/cesar/xeon-monitor` (rama `main`, sin remoto).

## Qué quedó

- `app/alerts.py` — vigilantes de salud con estado: `AlertState.recovered()` (normalización con histéresis de
  3 °C, una sola vez por envío), `build_recovery_message()`, `SensorWatch` (pierde y recupera las lecturas de
  temperatura) y `DiskWatch` (SMART FAILED y disco caliente, con cooldown independiente por disco y tipo de
  aviso, y saneamiento de la entrada que llega de un archivo compartido).
- `app/main.py` — arranque paciente (`_wait_for_bind_ip` + `serve()`), avisos por Telegram con `_enviar` /
  `_notificar` (la hora de «último envío» solo se actualiza si Telegram confirma la entrega), lectura del SMART
  compartido con frescura (un dato caducado no alerta) y normalización, y estado de sensores y discos en el
  snapshot.
- `app/templates/dashboard.html` — banner «Sin lecturas de temperatura: el monitor térmico está ciego.» antes de
  la sección del termómetro, con `role="alert"`, prefijo textual y `hidden` mientras los sensores informen.
- `.env.example` — `DISK_TEMP_CRIT_C=70`.
- `tests/test_robustez.py` — 17 tests nuevos (8 de la tarea 1, 9 de la tarea 2).

## Verificaciones (todas en `verificacion.txt`)

| Tarea | Resultado |
|-------|-----------|
| 1 — vigilantes | rojo: `ImportError: cannot import name 'DiskWatch'`; verde: `8 passed` |
| 2 — integración | rojo: `5 failed, 39 passed, 4 errors`; verde: `48 passed` |
| 2 — banner en navegador | Playwright real: visible con `sensores_ok=false`, oculto con `true`, `role="alert"`, contraste 14.91:1 (claro) y 12.79:1 (oscuro) |
| 3 — redespliegue | `docker compose up -d --build` → `smart running`, `web running`; `/api/metrics` → `salud-ok`; `restart web` → `200`; log sin `traceback|could not bind|bot…:` → `0`; `ss` → `['100.88.136.51:8095']` |
| final | suite completa `48 passed`; `red-team-fuzzer .` → 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep .` → 0 ALTO / 0 MEDIO |

Commits: `edd1023` (vigilantes), `a05de24` (integración, banner y arranque paciente), `37b8b59` (evidencia del
redespliegue), `f3d48d1` (división del verificador del banner).

## Decisiones de implementación (dentro del alcance del plan)

1. **Patrón de diseño: ninguno.** El arquitecto decidió que no corresponde (tres vigilantes con estado y un
   bucle de espera, sin variantes intercambiables). No se introdujo ningún patrón.
2. **La espera de la IP distingue el error que importa.** `EADDRNOTAVAIL` (la IP de Tailscale todavía no
   existe) reintenta hasta agotar el tiempo y avisa **una sola vez**; cualquier otro `OSError` (por ejemplo
   `EADDRINUSE`) devuelve `True` de inmediato para que uvicorn reporte el error real y no se confunda «Tailscale
   todavía no arrancó» con «el puerto está ocupado».
3. **La sonda abre y cierra el socket en cada intento**, con `SO_REUSEADDR`, para no dejar el puerto tomado
   antes de que uvicorn lo use.
4. **Normalización con histéresis.** La temperatura se considera normalizada por debajo de `warn - 3 °C` y solo
   se avisa una vez por envío: un nuevo `evaluate` rearma el aviso.
5. **`build_recovery_message` deja la primera línea exacta** que fija el plan y agrega una línea de contexto
   («Vuelve a niveles seguros.»); el lugar se limpia con `_limpio()` como hace `build_message`.
6. **El SMART se lee con frescura (180 s)**: si el dato está caducado, la UI muestra el error y **no** se evalúa
   `DiskWatch` (un dato viejo no genera alertas). La lista de discos se normaliza siempre (solo objetos `dict`).
7. **`health` se compara en mayúsculas**: el contrato pide `== "FAILED"` y esto es un superconjunto tolerante a
   la caja, sin cambiar el comportamiento para el dato real (`PASSED`/`FAILED`/`DESCONOCIDO`).
8. **La temperatura del disco se formatea con `:g`** (`72` → `72 °C`, `72.5` → `72.5 °C`) y el umbral con `:g`
   (`70` → `70 °C`).

## Desviaciones respecto al plan

1. **Script de verificación del navegador en `.superpowers/minimax/monitor-robustez/verificar_banner.py`.** El
   plan pide comprobar el banner en un navegador real y guardar las capturas en ese directorio, pero no fija el
   archivo que hace la comprobación. Se dejó el script ahí (no en `scripts/`, que el plan no abre para esta
   tarea) para que la evidencia sea reproducible: `python3 .superpowers/minimax/monitor-robustez/verificar_banner.py`.
2. **Los escáneres se corrieron dos veces.** `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
   calculan el diff contra `HEAD~1` (el repo no tiene remoto), así que sobre el diff final solo ve el commit de
   evidencia. Se repitieron con `--base 5def02c` (la base del plan) para que escanearan todo el cambio:
   0 ALTO / 0 MEDIO en ambos.
3. **`build_message` (8 parámetros) y `_send_alert` (6) no se tocaron**: sus firmas ya existían y el plan
   decide explícitamente no dividir `app/main.py` en clases.

## Hallazgos del revisor de patrones (BAJO, no bloqueantes)

`app/main.py` es un archivo grande (473 líneas, 29 métodos) y `build_message` recibe 8 argumentos. Ya estaba
así antes de este trabajo (378 líneas) y el arquitecto decidió **no** introducir un patrón de diseño, así que no
se refactorizó. Lo único attributable a este trabajo era el script de evidencia del banner (método extenso y
complejidad ciclomática): se dividió en funciones auxiliares, sin introducir ningún patrón.

## Verificación en vivo

- Despliegue hecho: `docker compose up -d --build` con el código de este trabajo.
- `/api/metrics` publica `alerts.sensores_ok = true` y `alerts.discos = []`; SMART fresco con el NVMe
  (`PASSED`, 55–60 °C, por debajo del umbral de 70 °C) y dos paquetes de CPU en el panel.
- `docker compose restart web` → `200` y el log del contenedor sin `traceback`, sin `could not bind` y sin el
  token de Telegram.
- Banner comprobado en el navegador real (Playwright, escritorio 1280×900, claro y oscuro): visible con
  `sensores_ok=false`, oculto con `true`, con el aviso en texto y no solo en color. Capturas:
  `banner-sensores-visible-light.png`, `banner-sensores-visible-dark.png`, `banner-sensores-oculto-light.png`,
  `banner-sensores-oculto-dark.png`.
- **No se envió ninguna alerta real a Telegram**: con el Xeon a 60 °C y el NVMe en `PASSED` no hay ninguna de
  las condiciones de aviso. Queda para el arquitecto, como indica el plan.

## Estado del host observado

- 2 paquetes (18 núcleos cada uno), TjMax 88 °C.
- NVMe WD Blue SN570 1TB: `PASSED`, 55–60 °C, 8 % de desgaste, 92 % de vida restante.
- El disco subió de 40 °C a 60 °C durante la sesión: sigue bajo el umbral de 70 °C, pero conviene mirarlo si
  sigue subiendo.
- El arranque con `TAILSCALE_BIND_IP` presente ya no produce el bucle de «could not bind» del 20-nov.
