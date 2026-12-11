# Reporte de construcción — monitor térmico del Xeon (`monitor-termico`)

Fecha: 2026-11-17. Repo: `/home/cesar/xeon-monitor` (rama `main`, sin remoto).

## Qué quedó

- `app/collect.py` — funciones puras: semáforo de temperatura, agrupación de coretemp por paquete,
  resumen SMART (NVMe y ATA), fórmula de CPU/RAM de `docker stats`, tasas de red y filtro de interfaces.
- `app/alerts.py` — `AlertState` con cooldown independiente por nivel, mensaje de alerta en texto plano y
  envío a Telegram por `urllib` con host fijo (el token nunca aparece en logs ni excepciones).
- `app/main.py` — servidor FastAPI: `GET /`, `GET /api/metrics`, `GET /api/stream` (SSE cada 2 s),
  `POST /api/test-alert`. Recolección en hilos (métricas 2 s, Docker 10 s en hilo aparte).
- `app/smart.py` — servicio SMART sin red: `smartctl` con argumentos de lista, escritura atómica de
  `/shared/smart.json` con permisos 0644.
- `app/templates/dashboard.html` — dashboard de un solo archivo, sin recursos externos, móvil primero,
  claro/oscuro, foco visible, datos de la API solo con `textContent`.
- `Dockerfile`, `docker-compose.yml`, `.env.example`, `scripts/generar-env.sh`, `README.md`.

## Verificaciones (todas en `verificacion.txt`)

| Tarea | Resultado |
|-------|-----------|
| 1 — collect | rojo: `ModuleNotFoundError`; verde: `10 passed` |
| 2 — alerts | rojo: `ModuleNotFoundError`; verde: `4 passed` |
| 3 — app + dashboard | rojo: faltaba `dashboard.html`; verde: `18 passed` |
| 4 — despliegue | 8 comandos del plan, todos en verde (`compose-ok`, 3 servicios `running`, puerto solo en `100.88.136.51:8095`, `000` en loopback, `metrics-ok`, `403` sin cabecera, `0` secretos en logs) |
| final | suite completa `18 passed`; `red-team-fuzzer .` → 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep .` → 0 ALTO / 0 MEDIO, 3 BAJO |

## Ronda de corrección (revisión 1: CAMBIOS)

La revisión pidió dos cambios; ambos están resueltos, con test antes que código.

1. **La hora de la última alerta era el reloj monotónico, no un epoch.** `AlertState` mide los cooldowns con
   `time.monotonic` (immune a cambios de hora), así que su instante no es una fecha: el panel lo pintaba como
   1970 al formatearlo como epoch. Ahora `AlertState.last_sent_monotonic` deja explícito que su reloj es el del
   cooldown, y el servidor guarda aparte `_last_alert_sent_epoch` (epoch real del envío), que es lo que se
   publica en `alerts.last_sent_ts`. Test: `test_hora_de_ultima_alerta_es_epoch_unix` (rojo: `1000.0 > 1000000000`).
2. **El estado de cada núcleo solo se comunicaba por color.** La grilla de núcleos mostraba temperatura y
   etiqueta, con el estado únicamente en la clase de color (verde/amarillo/rojo). Ahora cada celda incluye el
   estado en texto (`OK` / `ALTA` / `CRÍTICA`) con el nivel de su propio núcleo, en una línea propia para que no
   se pegue a la etiqueta. Test: `test_celda_de_nucleo_muestra_el_estado_en_texto`.

Commits: `03ae3d4` (epoch) y `05409a6` (estado en texto). Suite: `20 passed`. Se redeployó el stack y se volvió a
verificar el plan de despliegue. Navegador real (Playwright): cada celda muestra `86° Core 0 CRÍTICA` /
`52° Core 9 OK`, y la hora del último envío sale como hora real (`08:11:44`), no 1970. Capturas en
`movil-claro-estado.png`, `movil-oscuro-estado.png`, `escritorio-claro-estado.png`; el script de esa comprobación
se quedó en `/tmp/xm-check-dashboard.js` (no entra al repo: el plan fija los archivos de cada tarea).

## Desviaciones respecto al plan y por qué

1. **Subred fija del proyecto (`docker-compose.yml`).** El plan daba el compose como exacto, pero el host
   tiene agotadas las subredes por defecto de Docker (`172.17`–`172.31` y todos los `192.168.x.0/20`) por
   los 55+ contenedores de CI: `docker compose up` fallaba con
   `all predefined address pools have been fully subnetted`. Se fijó `10.255.0.0/24` (libre en el host)
   para la red del proyecto. Solo afecta a `dockerproxy`: `web` va con `network_mode: host` y `smart`
   sin red. Es el mismo tipo de adaptación que el plan ya prevía para el montaje de `/sys`.
   **No hizo falta quitar `/sys:/sys:ro`**: el arranque funciona con él.
2. **Preferencia de atributos ATA en `parse_smart`.** El texto del plan enumera «177, 231 o 233 (en ese
   orden de preferencia)», pero su propio test (`test_parse_smart_ata_atributo_231_y_failed`) exige que con
   177 y 231 presentes mande 231 (vida restante 95 % → desgaste 5 %). Se siguió el test: el orden real es
   231 → 233 → 177, y queda comentado en el código. Los tres atributos dan `100 - value`; 231/233 son
   indicadores de vida restante y 177 suele venir normalizado a 100 en SSD.
3. **Umbrales del semáforo visual.** `parse_coretemp` se llama con 75/85 (semáforo del panel) y no con
   78/85 (umbrales de alerta a Telegram). El plan expone `ui_warn: 75` y `ui_crit: 85` en el payload;
   con 78 como aviso, un núcleo a 77 °C se habría mostrado «OK».
4. **Docker en hilo aparte.** El plan pide las stats «en paralelo y en un hilo aparte, nunca en la ruta de
   cada request». La primera implementación las pedía dentro del ciclo de 2 s, lo que podía congelar el
   panel varios segundos con 56 contenedores. Ahora hay un hilo propio con `ThreadPoolExecutor(16)`.
5. **`ALLOWED_HOSTS` vacío.** `TrustedHostMiddleware` con lista vacía permite cualquier `Host`. Si la
   variable viene vacía se usa la lista por defecto en vez de dejar la lista vacía.

## Hallazgos del revisor estático (BAJO, no bloqueantes)

- `app/main.py` es un archivo grande (417 líneas, 29 métodos) y `_send_alert` recibe 6 argumentos.
  El plan decidió explícitamente que **no** corresponde introducir un patrón de diseño
  (funciones puras + estado de alertas), así que no se dividió en clases: hacerlo contradiría esa
  decisión y la firma de `build_message` (8 parámetros) está fijada por el plan.

## Verificación en vivo

Dashboard abierto en el navegador real contra `http://100.88.136.51:8095/` (móvil 390×844 y escritorio
1280×900, claro y oscuro). Capturas en `movil-claro-3.png`, `movil-oscuro-2.png`, `escritorio-claro-3.png`.
Allí se detectó y corrigió un bug real: las celdas de las tablas se insertaban como `<span>` sueltos
dentro del `<tr>` (sin `<td>`), por lo que las filas se leían pegadas.

No se envió la alerta de prueba real a Telegram (queda para el arquitecto, como indica el plan).

## Estado del host observado

- 2 paquetes (18 núcleos cada uno), TjMax 88 °C, márgenes de 32–35 °C.
- NVMe WD Blue SN570 1TB: 40 °C, SMART PASSED, 7 % de desgaste, 93 % de vida restante.
- Partición `/` al 83 % (724,6 GB de 915,3 GB).
- **Swap al 100 %** (8,0 GB de 8,0 GB usados): el host tiene el swap agotado, conviene revisarlo.
- 56 contenedores Docker en marcha.
