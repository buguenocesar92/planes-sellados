# dahua-bridge

Microservicio que se conecta a uno o varios terminales de control de acceso
**Dahua** (p. ej. DHI-ASI3214A-W) en la LAN, extrae los eventos de acceso/
asistencia y los envía a un backend **Laravel** (proyecto `control-acceso-graneros`)
en el VPS vía HTTPS, con checkpoint local y deduplicación idempotente.

```
Terminales Dahua (CGI) ──▶ dahua-bridge ──HTTPS sobre IPsec──▶ Laravel /api/ingest/*
        LAN Muni            (este repo)                          VPS
```

El túnel hacia la LAN municipal es el **IPsec del FortiGate** (IKEv1 + PSK +
XAuth), no WireGuard: se levanta con `tools/vpn-forti.py` (ver más abajo).

## Cómo funciona (checkpoint + dedup)

1. Por cada equipo, lee sus registros vía `pydahua` (adapter en `dahua_client.py`,
   que normaliza los nombres de campo variables del equipo a un `AccessRecord`).
2. Los eventos nuevos se guardan en SQLite como `pending`, deduplicados por
   `event_hash = sha1(device_id|rec_no|create_time|card_no)` — la **misma fórmula**
   que recalcula el servidor, así reenviar nunca duplica.
3. Se hace `POST` del lote al VPS. **El checkpoint del equipo solo avanza tras un
   `2xx`.** Si el bridge muere entre "leído" y "enviado", al reiniciar reenvía lo
   `pending`: entrega *at-least-once* + servidor idempotente = *exactly-once* efectivo.
4. Cada equipo se procesa aislado: si uno está offline o con credenciales malas,
   se registra el error y se continúa con los demás.

### Tiempo real (opcional, apagado por omisión)

Con `realtime: true` en `config.yml` (o `BRIDGE_REALTIME=1`) se levanta además un
hilo por equipo contra `eventManager.cgi?action=attach`, que deja la conexión
HTTP abierta y escribe cada evento apenas ocurre: la marcación llega al VPS sin
esperar la pasada. El poll periódico **sigue corriendo igual**, como red de
seguridad: si el stream se cae o pierde un evento, la pasada lo recupera, y el
`event_hash` hace que enviar por los dos caminos no duplique. Está en
`dahua_bridge/eventstream.py`.

### Cámaras: eventos del NVR al CAD (opcional, apagado por omisión)

Con `BRIDGE_CAMARAS=1` y un bloque `cameras:` en `config.yml`, el bridge abre
un hilo por cámara contra `eventManager.cgi?action=attach` del NVR, se queda
solo con el **inicio** de los eventos IVS/SMD configurados (p. ej.
`CrossRegionDetection`, `WanderDetection`), pide la captura JPEG del momento con
`snapshot.cgi` y manda evento + captura al **CAD de seguridad ciudadana**
(`seguridad-graneros`), que es otro sistema: va a otra URL y con otro token
(`CAD_URL` / `CAD_TOKEN`), nunca con el `INGEST_TOKEN` del control de acceso. El
NVR hace la analítica; acá solo se transporta.

Un mismo código en la misma cámara dentro de `segundos_entre_capturas` (20 s por
omisión) no se reenvía; una captura fallida no bloquea el aviso, viaja sin
imagen. Se pide al NVR **solo** la lista `codigos` de cada cámara: pedir `[All]`
llenaría el CAD de `VideoMotion` por cada hoja que se mueve. Está en
`dahua_bridge/camaras.py`.

Se despliega como **segundo contenedor** del mismo compose con
`python -m dahua_bridge --solo-camaras` (ver Despliegue): así un NVR caído no
reinicia el bridge de los relojes, y cada proceso ve solo su token.

## Instalación

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt        # o: pip install -e .
cp .env.example .env                    # completar INGEST_BASE_URL / INGEST_TOKEN
cp config.example.yml config.yml        # se completa solo con el alta de equipos
```

### Alta de equipos (no editar los archivos a mano)

```bash
python tools/equipos.py alta            # pide datos + password con getpass
python tools/equipos.py lista           # equipos y si su clave está cargada
python tools/equipos.py clave <id>      # rotar la clave de uno existente
```

El password se tipea a ciegas: **no** se muestra, **no** queda en el historial
del shell y **no** pasa por `argv` (donde `ps` lo expondría a cualquier usuario
de la máquina). Va solo al `.env` (que queda en `0600`); el `config.yml` guarda
la referencia `${VAR}`. Se verifica releyendo el `.env` con el mismo parser que
usa el bridge: si el valor no vuelve idéntico, se aborta sin tocar el archivo.

- **Credenciales:** nunca en el código. Van en `.env` (secretos) y `config.yml`
  (ambos *gitignored*). El `password` de cada equipo puede referenciar una env var
  con `${VAR}` — preparado para inyectar secretos y migrar a **Vaultwarden**.

### `segmentos_permitidos`: a qué redes puede conectarse este bridge

Con `use_remote_devices` (activo por omisión) la lista de equipos **y sus
credenciales** llega del VPS, así que sin esta lista es el backend el que decide
a qué IP de la LAN municipal se abre una conexión. Eso convierte al bridge en un
escáner de la red interna y en un canal para probar credenciales contra
cualquier host. Se declara en `config.yml` (CIDR o IP suelta); lo que quede fuera
se descarta y se registra en el log. Vacío o ausente = sin restricción, que es el
comportamiento anterior y se mantiene solo para no romper despliegues existentes.
Ver el bloque comentado al final de `config.example.yml`.

## Uso

```bash
python -m dahua_bridge --once            # una pasada (prueba)
python -m dahua_bridge                    # loop cada POLL_INTERVAL segundos
python -m dahua_bridge --log-level DEBUG
python -m dahua_bridge --salud            # ¿sigue trabajando? (0 sí, 1 no)
python -m dahua_bridge --sondear          # ¿alcanzo a los equipos? (no envía nada)
python -m dahua_bridge --rescatar --desde 2024-01-01   # histórico a una base local
python -m dahua_bridge --solo-camaras     # solo el puente de cámaras → CAD (ver Cámaras)
```

`--config` y `--env` fijan las rutas del YAML y del `.env` (por defecto salen de
`BRIDGE_CONFIG` y del `.env` del proyecto).

### Variables de entorno

Las del bridge (todas pisan al `config.yml`; ver `.env.example`):

| Variable | Para qué |
|---|---|
| `INGEST_BASE_URL` | Base del backend (p. ej. `https://…/api`). Obligatoria |
| `INGEST_URL` | Compatibilidad: la vieja `.../ingest/access`, de la que se deriva la base |
| `INGEST_TOKEN` | Bearer del bridge. Obligatorio |
| `BRIDGE_CONFIG` | Ruta del YAML de equipos (default `config.yml`) |
| `BRIDGE_DB_PATH` | Ruta del checkpoint SQLite (default `checkpoint.sqlite3`). En Docker no se define: la imagen usa `/data/checkpoint.sqlite3`. Vacía cuenta como no definida |
| `BRIDGE_DATA_DIR` | Si está definida, una ruta relativa del checkpoint se resuelve bajo ella. La imagen la fija en `/data` (el volumen); sin ella, relativa al directorio actual |
| `POLL_INTERVAL` | Segundos entre pasadas (default 60) |
| `BRIDGE_REALTIME` | `1`/`true` activa el stream de eventos (default apagado) |
| `DAHUA_*_PASS` | Claves de los equipos, referenciadas desde `config.yml` con `${VAR}` |
| `BRIDGE_CAMARAS` | `1`/`true` arranca el puente de cámaras dentro del loop (default apagado). Con `--solo-camaras` no hace falta |
| `CAD_URL` | Destino de las cámaras: `POST …/api/camaras/incidentes` del CAD, por HTTPS. Obligatoria con cámaras |
| `CAD_TOKEN` | Token del canal de cámaras del CAD (`CAMARAS_TOKEN` allá). Obligatorio con cámaras; **no** es el `INGEST_TOKEN` |
| `BRIDGE_CAMARAS_DB_PATH` | SQLite de la ventana antirrepetición de cámaras (default `camaras.sqlite3`) |

Las de `go2rtc` (mismo `.env`, las consume `deploy/go2rtc.yaml`) están en la
sección de despliegue.

El resto de los parámetros —`batch_size`, `request_timeout`, `max_retries`,
`backoff_factor`, `prune_days`, `user_sync_interval`, `use_remote_devices`,
`segmentos_permitidos`— solo existen en `config.yml`.

### `--sondear`: diagnóstico de alcance

Recorre los equipos de `config.yml` y dice de cada uno si se llega, con un motivo
tipado cuando no (`refused` / `timeout` / `not_dahua`). No descarga eventos, no
envía nada al VPS y **no exige backend**: sirve con la VPN recién levantada, antes
de tener token. `--incluir-apagados` agrega los `enabled: false`;
`--timeout-sondeo` ajusta los segundos por equipo (5 por omisión). Devuelve 0 si
al menos un equipo respondió.

### `--rescatar`: bajar el histórico

Descarga los registros de todos los equipos habilitados a una base SQLite local
(`--salida`, por omisión `rescate.sqlite3`). **No toca el checkpoint del bridge y
no envía nada al backend**: es una extracción aparte, para análisis o migración.

```bash
python -m dahua_bridge --rescatar --desde 2024-01-01 --hasta 2026-08-31 \
       --salida rescate.sqlite3 --pseudonimizar
```

- `--ventana-dias` (5 por omisión) parte el rango en tramos. **No lo subas sin
  pensarlo**: los equipos truncan la respuesta a 1024 registros *sin avisar*, así
  que un tramo grande pierde eventos en silencio.
- `--pseudonimizar` reemplaza los identificadores por un seudónimo estable y deja
  la sal en `<salida>.sal`. **Sin esa opción la base sale con los datos
  personales en claro** —nombre, tarjeta y el RUT que venga en `CitizenIDNo`— y
  el propio comando lo avisa por consola. Para sacar la data de la red municipal
  (Ley 21.719), la opción no es opcional.
- Sale con 1 si algún tramo falló, y la tabla final marca cuáles.

## VPN: llegar a la LAN municipal

Los terminales viven en la red interna del municipio, detrás del FortiGate. El
túnel es **IPsec IKEv1 con PSK + XAuth** (el "FortiClient IPsec" clásico), no
WireGuard, y se arma con strongSwan:

```bash
sudo python3 tools/vpn-forti.py conectar   # pide PSK y clave a ciegas
sudo python3 tools/vpn-forti.py estado
sudo python3 tools/vpn-forti.py bajar
```

La clave precompartida y la contraseña se tipean sin eco: no se muestran, no
quedan en el historial del shell y no pasan por `argv` (donde `ps` las expondría
a cualquier usuario de la máquina). Van solo a `/etc/ipsec.secrets`, en `0600`.
`ipsec.conf` queda sin ningún secreto a propósito: es el archivo que uno pega en
un ticket sin pensarlo. Las rutas `/32` de los equipos habilitados se derivan de
`config.yml`. Los errores de charon se traducen a algo accionable
(`NO_PROPOSAL_CHOSEN` → "el Forti no acepta estos algoritmos"): la lógica está en
`dahua_bridge/vpn_forti.py`, que es lo que cubren los tests.

### `--salud`: por qué el healthcheck no es un endpoint

El bridge no escucha en ningún puerto —es un cliente que sondea los terminales y
hace POST al VPS—, así que no hay HTTP contra el que preguntar. Y saber que el
proceso existe no sirve: la forma en que este servicio falla de verdad es
quedarse colgado contra un terminal que dejó de contestar, con el proceso vivo y
el control de acceso sin registrar una sola marcación.

Por eso `run_loop` deja un **latido** en el checkpoint al cerrar cada pasada, y
`--salud` mira su antigüedad (se toleran 3 intervalos de sondeo, mínimo 120 s).
Es lo que ejecuta el `HEALTHCHECK` del contenedor para que `restart:
unless-stopped` lo reinicie cuando el loop deja de avanzar.

Solo necesita saber dónde está el checkpoint (`BRIDGE_DB_PATH` o `db_path`) y
cada cuánto se sondea: **no exige el token ni las claves de los equipos**. Es a
propósito. `config.yml` se edita en caliente, y si el chequeo validara la
configuración entera, dar de alta un equipo cuyo `${VAR}` todavía no está en el
`.env` reiniciaría un bridge que estaba trabajando perfectamente. Una
configuración de verdad rota se ve igual, y antes: el proceso no arranca y el
contenedor queda reiniciándose en bucle.

### Alerta de silencio

Un bridge puede estar vivo (latido al día) y aun así no mandar nada: un equipo
apagado, una VLAN cortada, un token vencido. Si en horario laboral un equipo que
ya había enviado lleva más de `silencio_minutos` sin un envío exitoso, `run_loop`
deja un `WARNING` (`ALERTA silencio: device=<id> en silencio 42m (umbral=30m)`):
**una sola vez** al cruzar el umbral, y se rearma cuando el equipo vuelve a
enviar (queda un `INFO ... recuperado`). Salir del horario no repite el aviso.

- `silencio_minutos` (por omisión 30) y `silencio_horarios` (lista de
  `"HH:MM-HH:MM"`) van en `config.yml`; ver `config.example.yml`.
- Los horarios son **hora de Chile (America/Santiago)**, con cambio de hora de
  verano, no UTC. Sin `silencio_horarios` la alerta está desactivada.
- Solo vigila equipos con al menos un envío previo; el estado vive en la tabla
  `envios` del checkpoint.
- `--salud` imprime además, por equipo, minutos desde el último envío y fallos
  seguidos. Es informativo: no cambia el código de salida.
- Sin PII: solo `device_id` (identificador técnico), minutos y umbral.

## Despliegue

### Docker (la única forma soportada)

`network_mode: host` para que el contenedor alcance las IP de la LAN municipal.
Corre como el usuario `bridge` (uid/gid 10001), **no como root**: este servicio
parsea lo que le contesten los torniquetes y las cámaras de la LAN, y con red
del host un root de contenedor queda demasiado cerca del root del VPS.

```bash
cd deploy
docker compose up -d --build
docker compose logs -f
docker compose ps            # la columna STATUS muestra healthy/unhealthy
```

> Al actualizar un despliegue anterior (que corría como root), el volumen
> `bridge-data` sigue siendo de root y el contenedor nuevo no podrá escribir su
> checkpoint. Se arregla una vez, con el servicio detenido:
> `docker run --rm -v deploy_bridge-data:/data alpine chown -R 10001:10001 /data`

### Migrar el checkpoint de un despliegue anterior

Hasta octubre de 2026, `.env.example` traía `BRIDGE_DB_PATH=checkpoint.sqlite3`.
Como el `.env` pisa el `ENV` de la imagen, el checkpoint quedaba en
`/app/checkpoint.sqlite3`, **dentro de la capa del contenedor y no en el
volumen**: se pierde al recrearlo. La imagen actual resuelve esa ruta relativa
bajo `/data` (`BRIDGE_DATA_DIR`), así que el `.env` viejo ya no hace daño, pero
el checkpoint existente hay que copiarlo **una vez** al volumen antes de recrear
el contenedor. Si no, el bridge arranca con un checkpoint vacío: no se pierde
ninguna marcación (el servidor deduplica por `event_hash`), pero vuelve a bajar
y reenviar lo que los equipos todavía guarden.

Con el código nuevo ya bajado y desde `deploy/`:

```bash
# 1. Detener el bridge viejo (sin borrarlo). El proceso no cierra la base al
#    recibir SIGTERM, así que lo último escrito puede seguir en el -wal: por eso
#    se copia junto con la base (el -shm no hace falta, sqlite lo rehace).
docker stop dahua-bridge

# 2. Sacar el checkpoint y su -wal a un directorio privado.
#    Trae nombres y tarjetas de funcionarios: no lo dejes tirado.
tmp="$(mktemp -d)"
for f in checkpoint.sqlite3 checkpoint.sqlite3-wal; do
  docker cp "dahua-bridge:/app/$f" "$tmp/" 2>/dev/null || true
done
ls -la "$tmp"

# 3. Copiarlo al volumen con dueño 10001 (el usuario de la imagen nueva).
docker run --rm -v deploy_bridge-data:/data -v "$tmp":/origen:ro alpine \
  sh -c 'cp /origen/checkpoint.sqlite3* /data/ && chown -R 10001:10001 /data && ls -la /data'

# 4. Recrear con la imagen nueva y comprobar. Recrea también go2rtc (pasó de
#    `latest` a la misma 1.9.14 fijada por digest): el video se corta segundos.
docker compose up -d --build
docker compose exec dahua-bridge python -m dahua_bridge --salud
docker compose ps            # healthy tras el start-period (120 s)

# 5. Borrar la copia temporal.
rm -rf "$tmp"
```

Si `--salud` contesta `NO SANO: no se puede abrir el checkpoint`, el volumen
sigue sin ser del uid 10001 (paso 3). Sacar la línea `BRIDGE_DB_PATH` del `.env`
es opcional pero recomendable: la imagen ya trae el valor correcto.

El compose levanta **dos** servicios: el bridge y `go2rtc`, el puente de video
RTSP→WebRTC de los terminales (vive en la LAN, con el bridge). Ambos con
`network_mode: host` y con techos de memoria y CPU, porque el VPS es compartido
con los sistemas municipales.

### El puente de cámaras: tercer contenedor, detrás del perfil `camaras`

```bash
cd deploy
docker compose --profile camaras up -d --build   # levanta también camaras-bridge
docker compose logs -f camaras-bridge
```

`camaras-bridge` es la **misma imagen** corriendo `--solo-camaras`, en un
contenedor aparte del bridge de los relojes, a propósito: un NVR caído o una
ráfaga de detecciones reinicia ese contenedor y no el del control de acceso, y
cada proceso trabaja con su token (`CAD_TOKEN` acá, `INGEST_TOKEN` allá). Va con
`mem_limit: 256m` y `cpus: 0.2` (un hilo por cámara con una conexión abierta y
un JPEG por evento), `network_mode: host`, usuario `bridge` y
`no-new-privileges`, igual que el otro. Su estado (`camaras-data`, la ventana
antirrepetición) no comparte volumen con el checkpoint de los relojes.

Está detrás del perfil para que el `up` de siempre no lo levante: sin
`CAD_URL`/`CAD_TOKEN` en el `.env` sale con código 2, y con `restart` quedaría
reiniciándose en bucle en todos los despliegues que hoy no tienen cámaras.

**Dónde vive y a qué apunta.** El puente de cámaras corre donde **vea al NVR**:
en la LAN municipal, junto al bridge de los relojes (o en la sede que tenga las
cámaras, con el mismo compose). `CAD_URL` apunta al **dominio público del CAD
por HTTPS** (`https://<dominio-del-cad>/api/camaras/incidentes`), no a la IP del
VPS ni al túnel IPsec: el token viaja en una cabecera y solo TLS lo protege; el
certificado está emitido para el dominio, no para la IP; y el CAD es un sistema
distinto del control de acceso, que puede cambiar de isla o de VPS sin que haya
que reconfigurar cada bridge. Por HTTP plano el bridge estaría entregando el
token a cualquiera que escuche en el camino.

**Healthcheck.** El `HEALTHCHECK` de la imagen (`--salud`) mide el latido del
loop de los relojes, que en este contenedor no corre, así que va desactivado en
el compose: dejarlo diría «unhealthy» para siempre. Un latido propio de los
streams de cámaras es trabajo pendiente; mientras tanto, `docker compose logs`
muestra `escuchando eventos del NVR` por cámara y `stream caído (...)` cuando
se pierde la conexión.

**Prueba de punta a punta sin NVR** (contra el CAD de desarrollo con la feature
`eventos-de-camaras` encendida y `CAMARAS_TOKEN` puesto, o contra un receptor
falso): ver `tools/nvr-simulado.py` en «Herramientas de prueba».

### Puertos: los abre `go2rtc`, no el bridge

El bridge no escucha en ningún puerto (es un cliente: polling + POST saliente).
`go2rtc` sí, y con `network_mode: host` **no pasa por el bind de Docker**:
`docker ps` lo muestra sin puertos publicados y aun así está escuchando en todas
las interfaces del equipo. Para saber qué hay abierto de verdad, `ss -lntp`.

| Puerto | Qué es | Bind por omisión |
|---|---|---|
| 1984 | API HTTP que consume el panel | todas las interfaces, **con credencial** (`GO2RTC_USER` / `GO2RTC_PASS`), ajustable con `GO2RTC_API_LISTEN` |
| 8554 | RTSP | loopback (`GO2RTC_RTSP_LISTEN`) |
| 8555 | WebRTC TCP | loopback (`GO2RTC_WEBRTC_LISTEN`) |

Los dos últimos están en loopback a propósito: go2rtc levanta el RTSP aunque no
se declare el bloque y **sin autenticación de fábrica**, así que estuvo sirviendo
el video en vivo de los terminales a cualquiera de la red hasta el 2026-09-11. El
navegador nunca habla con go2rtc: el panel proxea `/api/stream.mp4` y
`/api/stream.mjpeg` desde Laravel. Si algún día se pasa a WebRTC real, hay que
abrir el 8555 a propósito (TCP **y** UDP), no borrar la línea.

La dirección, el usuario y la clave de cada equipo salen del `.env`
(`DAHUA_*_HOST`, `DAHUA_*_USER`, `DAHUA_*_PASS_ENC`): la clave va
**URL-encodeada**, porque un `@`, `#`, `/` o `:` sin encodear rompe el parseo de
`rtsp://user:pass@host` y go2rtc falla con un `dial tcp :554` que no explica
nada.

### systemd nativo: NO soportado

`deploy/dahua-bridge.service` existe pero **está obsoleto y no debe usarse**: no
se toca desde el commit inicial, mientras que todo lo que hace desplegable a este
servicio —usuario sin privilegios, healthcheck del latido, techos de recursos,
go2rtc— se construyó después y vive solo en el Dockerfile y el compose. La unit
está marcada como tal y con el detalle de lo que falta; **borrarla o rehacerla de
cero es una decisión pendiente**. Endurecerla a medias sería peor: daría la
impresión de que la opción nativa está mantenida.

## Tests

```bash
pip install -r requirements-dev.txt
pytest            # dedup, avance de checkpoint y envío con mocks (sin equipo ni red)
ruff check .      # el lint del repo (E, F, I, UP, B, SIM; línea 100)
```

Además de la ingesta, la suite cubre los candados que se pusieron a mano y es lo
que hay que mantener en verde: que ningún `.sqlite3` termine versionado, que el
rescate sin `--pseudonimizar` siga avisando, que el nombre y la tarjeta no
lleguen al log, que `segmentos_permitidos` se respete y que el RTSP de go2rtc
quede autenticado o en loopback.

## Contrato con el backend

Todo cuelga de `INGEST_BASE_URL` (p. ej. `https://vps/api`) y va con
`Authorization: Bearer {INGEST_TOKEN}`. Por compatibilidad, si solo está
`INGEST_URL` (la vieja `.../ingest/access`) la base se deriva recortándole el
sufijo.

| Método | Ruta | Para qué |
|---|---|---|
| POST | `/ingest/access` | Lote de eventos de acceso (lo principal) |
| POST | `/ingest/users` | Padrón del equipo, para cruzar con el Maestro de Personas |
| POST | `/ingest/device-meta` | Metadatos del equipo (modelo, versión…) |
| POST | `/bridge/hello` | El bridge se presenta: versión + topología local |
| GET | `/bridge/devices` | Alta dinámica: qué equipos sondear |
| GET | `/bridge/commands` | Comandos de escritura pendientes (enrolar, borrar…) |
| POST | `/bridge/commands/{id}/ack` | Resultado de un comando ejecutado |

### `POST /ingest/access`

```json
{
  "device_id": "entrada-principal",
  "device_name": "Entrada Principal",
  "events": [
    { "rec_no": 12345, "card_no": "0008889999", "user_id_device": "42",
      "person_name": "Juan Pérez", "method": "face", "direction": "entry",
      "door": "1", "status": "success", "create_time": 1752345600 }
  ]
}
```

Respuesta `200`: `{ "received": N, "inserted": M, "duplicates": N-M }`.

El volcado íntegro del equipo (`raw`) **no viaja por omisión**. Repite los campos
normalizados y suma todo lo demás que meta el fabricante, incluido el RUT en
`CitizenIDNo`: mandarlo en cada marcaje era guardar en el backend datos que no
consume nadie, lo contrario de la minimización que pide la Ley 21.719. Queda
disponible para depurar, pero hay que pedirlo.

### `POST /bridge/hello`

Manda `version`, `interfaces` y `rutas` detectadas en el host. Es lo que permite
que el panel distinga **"este bridge no tiene ruta a ese segmento"** de "el
equipo dio timeout"; sin el hello, los dos casos se ven idénticos y el operador
no tiene ninguna pista. No es crítico: si falla, se registra y el loop sigue.

Un `409` significa que el token es **heredado** y no identifica a un bridge
concreto. Ese caso no se reintenta —el token no va a empezar a identificar un
bridge por insistir—: se avisa una vez y no se vuelve a llamar.

### `GET /bridge/devices` y la lista remota

Si responde, sus equipos se suman a los de `config.yml`; si falla, se sigue con
la configuración local (`use_remote_devices: false` la apaga del todo). Ojo con
la implicancia de seguridad: activa, las IP y credenciales las decide el VPS —por
eso existe `segmentos_permitidos`.

## Contrato con el CAD (cámaras)

Es **otro sistema** (`seguridad-graneros`) y **otro contrato**: no cuelga de
`INGEST_BASE_URL` ni usa Bearer. Va a `CAD_URL` completa, con la cabecera
`X-Camara-Token: {CAD_TOKEN}` (el `CAMARAS_TOKEN` del CAD). Lo manda
`dahua_bridge/camaras.py`, un POST por evento, desde el hilo de la cámara.

### `POST /api/camaras/incidentes`

```json
{
  "camara": "CAM-PLAZA-01",
  "descripcion": "Plaza de Graneros: CrossRegionDetection",
  "latitud": -34.0672,
  "longitud": -70.7271,
  "codigo_evento": "CrossRegionDetection",
  "canal": 3,
  "capturado_en": "2026-09-22T23:14:00-0300",
  "captura": "data:image/jpeg;base64,/9j/4AAQ…"
}
```

| Campo | Qué es |
|---|---|
| `camara` | El `camara_id` del YAML. El CAD lo valida como slug (letras, números, guiones y espacios, ≤ 60) y lo usa para deduplicar |
| `descripcion` | `nombre: codigo` |
| `latitud`, `longitud` | Las de la cámara en el YAML; el CAD las exige dentro de la comuna |
| `codigo_evento` | El código IVS/SMD del NVR, solo letras (`CrossRegionDetection`, `WanderDetection`…). Opcional para el CAD, el bridge siempre lo manda |
| `canal` | Canal del NVR, desde 1 |
| `capturado_en` | Hora del bridge al recibir el evento (ISO 8601 con zona) |
| `captura` | Data URI JPEG de `snapshot.cgi`, **≤ 2 MiB**. Opcional: si el snapshot falla, el evento viaja sin ella |

Respuestas: `201` con `{ "incidente": { "folio", "id" } }` cuando crea el aviso
(entra «por confirmar»: una detección automática no mueve un móvil sola); `200`
con `duplicado: true` si la misma cámara **y** el mismo código ya avisaron dentro
de la ventana del CAD (la captura igual se guarda colgada del aviso existente);
`401` con token malo o ausente (el CAD registra el intento con la IP en HMAC);
`422` si la captura no es imagen, pesa más de 2 MiB o el código trae algo que no
sea letras; `429` por el limitador `camaras`. El bridge no reintenta: un evento
que no entró se pierde (queda en el log como warning) y el siguiente del NVR
vuelve a avisar. Con la feature `eventos-de-camaras` apagada en el CAD, el aviso
entra igual y la captura, el código y el canal se ignoran.

## Herramientas de prueba

```bash
python tools/mock_receiver.py --port 8899 --token tok_test   # imita /ingest/access
bash tools/probar-end-to-end.sh                              # relojes → bridge → Laravel → panel
python tools/nvr-simulado.py --port 8898 --canal 3 --cada 15 # imita el NVR (cámaras)
```

`mock_receiver.py` valida el Bearer, deduplica por `event_hash` en memoria e
imprime lo que llega: sirve para validar la extracción contra un equipo real sin
levantar el backend. `probar-end-to-end.sh` es idempotente y espera el backend
en `~/Dev/control-acceso-graneros`.

`nvr-simulado.py` es un NVR de mentira en `127.0.0.1`: sirve el
`eventManager.cgi?action=attach` con un evento IVS cada N segundos (el `Start`,
el `Stop` y un latido, para que el bridge tenga que filtrar) y el `snapshot.cgi`
con un JPEG fijo (o `--jpeg archivo`). No pide Digest. Para probar el puente de
cámaras de punta a punta sin NVR:

```bash
python tools/nvr-simulado.py --port 8898 --canal 3 --cada 15
# En un YAML de prueba (no el config.yml real): una cámara con
#   nvr: http://127.0.0.1:8898, canal: 3, codigos: [CrossRegionDetection]
CAD_URL=https://<cad-de-desarrollo>/api/camaras/incidentes CAD_TOKEN=<CAMARAS_TOKEN> \
  BRIDGE_CAMARAS_DB_PATH=/tmp/camaras-prueba.sqlite3 \
  python -m dahua_bridge --solo-camaras --config prueba.yml --env /dev/null
```

Con `eventos-de-camaras` encendida en el CAD, el aviso aparece en «Por
confirmar» con la miniatura; el segundo evento del simulador (dentro de la
ventana del CAD) responde `200 duplicado` y cuelga su captura del mismo aviso.
`tests/test_nvr_simulado.py` corre esta misma cadena, sin CAD, en la suite.

## Identidad: el RUT es la llave del municipio

El padrón del equipo (`recordFinder.cgi?name=AccessControlCard`) trae un campo
`CitizenIDNo`: si a la persona se la enroló con su documento, ahí está su **RUT**. El
bridge lo envía como `rut`, y el backend lo usa para cruzarla con el **Maestro de Personas**
del municipio (la fuente única de identidad). Si el equipo dice `JPEREZ` pero el RUT existe
en el Maestro como *Ana Pérez*, **gana el Maestro**.

Por eso conviene enrolar a la gente en el terminal **con su RUT** en el campo de documento:
sin RUT, la persona queda identificada solo por el nombre que tenga escrito el equipo.

> **Nota sobre pydahua:** los nombres exactos de sus métodos de lectura y de los
> campos que devuelve el equipo varían entre versiones. Toda esa incertidumbre
> está aislada en `dahua_client.py` (`_call_api` prueba varios nombres;
> `_normalize` tolera alias de campos). Si tu versión difiere, ajusta **solo** ese
> archivo — el resto del bridge no cambia.
