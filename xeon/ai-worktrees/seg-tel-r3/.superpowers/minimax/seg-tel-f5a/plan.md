# seg-tel-f5a — transcripción en vivo del 1511 (laboratorio): del audio del vecino al texto en el servidor

Worktree `/home/cesar/ai-worktrees/seg-tel-f5`, rama `feature/telefonia-1511-transcripcion`, desde `feature/telefonia-1511` @ `4fac2ebd` (F1 y F2 aprobados). Sin push. El panel en la Sala (F5b) viene después de que F3 se integre. Orden de César: transcribir en vivo lo que dice el vecino. Es solo laboratorio; en producción va tras un interruptor apagado.

## Diagnóstico

- **El transcriptor existente** (`transcriptor/app`) trabaja **por lotes**: `POST /transcribir` con `modo ∈ {normal, urgente}` y un archivo de audio, que decodifica con PyAV. Usa faster-whisper int8 con `beam_size=1`. Exige `Authorization: Bearer <TRANSCRIPTOR_TOKEN>`, tiene un tope de duración (`TRANSCRIPTOR_TOPE_SEGUNDOS`) y vive en una red interna sin salida. **No hace streaming** y **no se modifica**.
- **F2 ya tiene:**
  - API firmada (`app/Http/Middleware/VerifyTelefoniaHmac.php`, `routes/telefonia.php`);
  - `Llamada1511`;
  - eventos en `central.telefonia` (`app/Events/Telefonia/EventoDeLlamada1511.php`).
- **Asterisk del laboratorio:** `infra/asterisk/` (dialplan `templates/extensions.conf.tpl`, `sub-procesar-1511` y `sub-contestada-1511`). Cuenta con `res_audiosocket` y `app_audiosocket` si el paquete de Alpine los trae: verificarlo.
- **Legal (Ley 21.719):** transcribir es tratar la voz igual que grabarla.
  - Interruptor `transcribir_llamadas` = **false** por defecto, en los ajustes de telefonía de F1 (`app/Support/Telefonia/AjustesDeTelefonia.php`), con auditoría.
  - En el laboratorio se enciende solo para la prueba de César, con datos ficticios.
  - El texto se guarda **cifrado**, con el plazo del incidente, y **nunca** va a un LLM externo.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: un servicio puente con un bucle de lectura y la reutilización de la API firmada y el evento en vivo que ya existen.

## Tarea 1 — Puente AudioSocket → transcriptor (Python, `infra/transcripcion-1511/`)

1. **Servicio `puente.py` (asyncio):**
   - Escucha AudioSocket en TCP, solo en la red Docker del laboratorio o en `127.0.0.1`. El protocolo son tramas de tipo (1 B), largo (2 B) y carga: `0x01` UUID, `0x10` audio slin16 a 8 kHz en tramas de 20 ms, `0x00` colgar.
   - **Segmenta por voz y silencio** con energía RMS más una pausa de unos 600 ms. Cada fragmento dura entre 1,5 y 6 s, y si se pasa de 6 s se corta.
   - Envuelve cada fragmento en WAV PCM a 8 kHz y lo manda a `POST http://transcriptor:8000/transcribir` con `modo=urgente` (o el que convenga por latencia: medirlo) y el token.
   - Publica el texto a Laravel por `POST $TELEFONIA_URL_BASE/transcripcion`, firmado igual que el hook: reutilizar la cadena `ts.nonce.MÉTODO.ruta.cuerpo` de `infra/asterisk/scripts/lib-firma.sh`, implementada en Python con `hmac`. El cuerpo es `{call_id, secuencia, desde_ms, hasta_ms, texto, parcial:false}`.
   - **Nunca** escribe audio a disco y **nunca** registra el texto en logs: solo métricas, es decir, segundos, latencia y conteo.
   - Ningún fragmento retrasa al siguiente: cola acotada, y si se llena descarta lo más viejo y lo anota.
2. **Tests (pytest, en `infra/transcripcion-1511/tests`):**
   - **(p1)** El parser de tramas AudioSocket con bytes sintéticos.
   - **(p2)** El segmentador: silencio, voz y silencio producen un fragmento con los límites correctos.
   - **(p3)** La firma coincide con la que calcula `lib-firma.sh` para la misma entrada (fixture con un valor calculado con `openssl`).
   - **(p4)** Con el transcriptor caído, el puente no se cae y anota la falla.
   - **(p5)** El texto no aparece en ningún log (capturar los logs).
   - **(p6)** La cola acotada descarta lo más viejo.
3. **Docker:** `Dockerfile` (python fijado por versión y digest) y un servicio en `infra/asterisk/docker-compose.asterisk.yml` o en un compose propio del laboratorio. Lleva `cpus` y `mem_limit` acotados, `cap_drop ALL` y `no-new-privileges`, y sin puertos publicados al host: solo la red interna con Asterisk, más la red del transcriptor si el laboratorio lo levanta.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5a 1 [--rojo] '~/bin/carga-segura seg-tel5-pytest -- docker run --rm -v /home/cesar/ai-worktrees/seg-tel-f5/infra/transcripcion-1511:/src -w /src python:3.12-alpine sh -c "pip install -q -r requirements-dev.txt && pytest -q"'` (o el comando equivalente que use `requirements-dev.txt`).

Commit: `feat(telefonia): puente de AudioSocket al transcriptor para la transcripción en vivo del 1511`.

## Tarea 2 — Laravel: endpoint firmado, fragmentos cifrados, interruptor y evento

1. `POST /api/telefonia/transcripcion`, con el mismo middleware HMAC, CIDR y throttle de F2.
   - **Si `transcribir_llamadas` está apagado → 204 sin guardar.** Es la barrera del servidor, además del dialplan.
2. **Migración `transcripciones_1511`:**
   - `id` (ULID), `llamada_1511_id` (FK cascade), `secuencia`, `desde_ms`, `hasta_ms`;
   - `texto` cifrado con el cast del repo (`EncryptedSeguro`);
   - índice único (`llamada_1511_id`, `secuencia`) para que la escritura sea idempotente.
3. **Evento `Llamada1511Transcripcion`:** `ShouldBroadcastNow` + `AfterCommit` en `central.telefonia`, con `{llamada_id, secuencia, texto}`. El texto viaja por el canal privado y autorizado: el mismo IDOR que F2.
4. **Retención:** al anonimizar o purgar el incidente vinculado, o la llamada sin incidente según el plazo de F1, se borran sus transcripciones. Buscar dónde F1 purga `llamadas_1511`: si no hay purga, agregarla a `AnonimizarDenunciantes` con el plazo de conservación y un test.
5. **Tests (Pest, `tests/Feature/Telefonia/TranscripcionTest.php`):**
   - con firma y con el interruptor encendido → guarda cifrado (la columna cruda no contiene el texto) y emite el evento;
   - con el interruptor apagado → 204, sin fila ni evento;
   - firma inválida → 401;
   - secuencia repetida → una sola fila;
   - `call_id` desconocido → 404 o 422 uniforme;
   - IDOR del canal;
   - la purga borra las transcripciones.

Verificación:
- `verificar.sh seg-tel-f5a 2 [--rojo] '~/bin/carga-segura seg-tel5-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5 tests/Feature/Telefonia'`
- y PHPStan.

Commit: `feat(telefonia): fragmentos de transcripción cifrados, tras interruptor apagado, con evento en vivo`.

## Tarea 3 — Dialplan del laboratorio y medición

1. **Al contestar** (en `sub-contestada-1511`, en segundo plano y sin bloquear el puente de la llamada): si el laboratorio tiene `TRANSCRIBIR_LAB=1`, originar de forma **asíncrona** un canal Local cuyo lado 1 hace `ChanSpy` del canal del **vecino**, solo el audio que él emite, y cuyo lado 2 hace `AudioSocket(<LLAMADA_ID como UUID>,puente:9092)`.
   - Elegir la forma soportada por la versión instalada: aplicación `Originate` con opción asíncrona, AMI o `System(… &)` con `asterisk -rx`. Documentar cuál y por qué.
   - **Nada** de esto debe retrasar ni cortar la llamada si el puente no está.
2. **Prueba de humo (`infra/asterisk/tests/humo.sh`, ampliada):**
   - una llamada `Local/1511@from-lab` con un audio de prueba **en español**, generado con `espeak-ng` dentro de un contenedor si no hay en el host (documentar), o un WAV fijo versionado de pocos segundos sin datos personales;
   - con el transcriptor del laboratorio arriba, el puente produce al menos un fragmento y Laravel o el simulador recibe el POST firmado.
   - **Medir y anotar en el README** la latencia (fin de la frase → texto recibido) y la CPU y RAM del puente y del transcriptor durante la llamada.
   - Si la latencia mediana supera 6 s, anotarlo como hallazgo (plan B: Vosk). **No** cambiar de motor en esta ronda.

Verificación: `verificar.sh seg-tel-f5a 3 '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'` y `verificar.sh seg-tel-f5a 3 'bats infra/asterisk/tests'`.

Commit: `feat(telefonia): el laboratorio transcribe en vivo el audio del vecino y mide latencia y carga`.

## Tarea 4 — Docs

- `CHANGELOG.md` y `docs/DESPLIEGUE.md`:
  - el interruptor apagado en producción hasta la validación de Jurídica (aviso al inicio de la llamada, base de licitud y conservación);
  - el texto cifrado y nunca enviado a un LLM;
  - las variables nuevas, solo con su nombre en `.env.example`.

Verificación: `verificar.sh seg-tel-f5a 4 '~/bin/carga-segura seg-tel5-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5 tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(telefonia): transcripción en vivo del 1511, tras interruptor y sin servicios externos`.

## Verificación final

- `verificar.sh seg-tel-f5a final '<Pest de la Tarea 2>'`
- `verificar.sh seg-tel-f5a final '<pytest de la Tarea 1>'`
- `verificar.sh seg-tel-f5a final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-f5a final '~/bin/carga-segura seg-tel5-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f5a final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

**Reglas:**
- No subir `CARGA_MAX_TRABAJOS`.
- Todo lo pesado va por `carga-segura`: transcriptor, builds y prueba de humo.
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- Una corrida en rojo se registra **solo** con `--rojo`.
- Nunca `pkill`; nunca leer el `.env` por shell ni imprimir secretos.
- **No tocar el contenedor `asterisk-1511` que está corriendo** (César lo usa): la prueba de humo de esta ronda usa una instancia propia con otro nombre de proyecto de compose (`-p asterisk-f5`) y puertos solo en `127.0.0.1` distintos de 5060 y 8089.
- Sin vendor, `composer install` por `carga-segura`.

## Fuera de alcance

El panel de la Sala (F5b), el audio del operador (segunda etapa), cambiar el motor de transcripción, producción, push, PR y merge.

## Crítica del plan

Feature con dato sensible (la voz); se sella después de la crítica de Opus mientras Antigravity no esté autenticado.

## Correcciones de la crítica (Opus, 30-nov) — OBLIGATORIAS: prevalecen sobre el texto de arriba

Cada punto cita la línea del plan que corrige. Donde agrega un test (p7, p8, p9 y los bats o Pest nuevos), ese test entra en la tarea correspondiente con su rojo y su verde.

1. **plan.md:27**: reemplazar «WAV PCM a 8 kHz» por «Opus en Ogg, mono, un solo stream lógico, codificado con PyAV (sin escribir a disco)». Agregar el test **p7**: el fragmento que genera el puente pasa `transcriptor/app/audio.py::validar_audio` (importado en el test, sin red) y su duración está entre 1,5 y 6 s.
2. **plan.md:34**: el test p3 genera la firma de referencia ejecutando `firmar_y_enviar` de `lib-firma.sh` con `curl` reemplazado por un doble. Agregar un test Pest que pase por `VerifyTelefoniaHmac` una petición firmada por el código Python con un secreto de prueba.
3. **plan.md:40**: usar `python:3.12-slim@sha256:<digest>`, con las versiones fijadas en `requirements-dev.txt` (`av`, `pytest`, `httpx`).
4. **plan.md:28**: agregar que el puente valida `TELEFONIA_URL_BASE` con la misma regla que `url_base_permitida()`: `https://`, o `http://` solo hacia 127.0.0.1 o 100.64.0.0/10. Si no cumple, no arranca. Agregar el test p8.
5. **plan.md:25**: definir el UUID de AudioSocket. Va 1 a 1 con `call_id`: el `linkedid` `S.N` se codifica como segundos con 10 dígitos más N con ceros a la izquierda hasta 22 dígitos, en formato 8-4-4-4-12. El puente lo decodifica y descarta todo lo que no cumpla. Agregar el test p9 (ida y vuelta, más un UUID inválido que se rechaza). El puente acepta conexiones solo desde la IP o subred del contenedor de Asterisk.
6. **plan.md:71**: concretar el dialplan. En `sub-procesar-1511`, `Set(__CANAL_VECINO=${CHANNEL})` antes del `Dial`. En `sub-contestada-1511`, usar `${ARG1}` y `${ARG2}` en vez de variables heredadas. Arrancar el espionaje con `Originate(Local/<uuid>@transcribir-1511,app,ChanSpy,${CANAL_VECINO}\,qoE,,a)`. Dentro de `[transcribir-1511]`, `AudioSocket(${EXTEN},puente:9092)` y `Hangup()`. Agregar casos bats: con `TRANSCRIBIR_LAB≠1` no hay `Originate`; `ChanSpy` lleva `o` y `E`; sigue sin haber `MixMonitor`. Ajustar d7 y d7b si cambia la línea del `Dial`.
7. **plan.md:14 y 71**: el interruptor manda también en la fuente. `horarioParaElLaboratorio()` publica `transcribir: bool` y el dialplan arranca la transcripción solo si `TRANSCRIBIR_LAB=1` **y** el JSON local dice `true`. Detallar el cambio en `AjustesDeTelefonia`: campo en `sanear()`, en `esValido()`, en la forma de `ajustes()` y en el método `transcribirLlamadas()`. Agregar tests: por omisión es `false`, `guardar()` lo audita en `activity`, y viaja en el horario.
8. **plan.md:46**: un limitador propio `throttle:telefonia-transcripcion`, registrado en `AppServiceProvider::boot()`, que no comparta cupo con `telefonia`. Agregar un test: agotar el cupo de transcripción no deja en 429 a `POST /evento`. La validación va en un `FormRequest`: `secuencia` entero 0–100000, `0 ≤ desde_ms < hasta_ms ≤ desde_ms + 10000`, `texto` string de máximo 2000, `parcial` aceptado. La llamada tiene que estar contestada y sin finalizar, o finalizada hace ≤ 60 s; si no, la respuesta es la misma que para un `call_id` desconocido. Fijar un solo código en la línea 59: **404**.
9. **plan.md:52**: el evento lleva **solo** `{llamada_id, secuencia, desde_ms, hasta_ms}`, sin texto. El texto lo pedirá F5b con un GET autenticado y con permiso. El evento implementa `ShouldBroadcastNow, ShouldDispatchAfterCommit, ShouldRescue`, no extiende `EventoDeLlamada1511` y se emite con `AvisoEnVivo::intentar(...)`. Agregar un test: el payload transmitido no contiene el texto.
10. **plan.md:53**: fijar el plazo. Clave `config('telefonia.transcripciones_dias')` = 180, en el archivo de configuración y no en el entorno, con un comentario «MECANISMO, no la decisión», igual que `despacho.audio_dias`. Comando nuevo `telefonia:purgar-transcripciones`, programado a diario. Borra las transcripciones de llamadas finalizadas antes del corte y también las de incidentes que `AnonimizarDenunciantes` anonimiza. No purgar `llamadas_1511` en esta ronda: ese vacío de F1 se anota como hallazgo para César.
11. **plan.md:38**: el laboratorio levanta su propio transcriptor dentro del proyecto `-p asterisk-f5`, reutilizando la imagen local del transcriptor si existe (si no, `docker compose build transcriptor` por `carga-segura`). Los tokens `TRANSCRIPTOR_TOKEN` y el HMAC se generan en `humo.sh` con `openssl rand -hex 32` y se pasan por entorno al compose del laboratorio. Nunca se leen del `.env` ni se imprimen. Red `internal: true`, sin puertos.
12. **plan.md:74 y 80**: antes de ampliar `humo.sh`, parametrizarlo. `CONTENEDOR="${ASTERISK_CONTENEDOR:-asterisk-1511}"`, `container_name: ${ASTERISK_CONTENEDOR:-asterisk-1511}`, puertos SIP y RTP por variable con valor por omisión el actual, y la comprobación de la línea 85 sobre el puerto parametrizado. La verificación se corre con `ASTERISK_CONTENEDOR=asterisk-f5 ASTERISK_SIP=127.0.0.1:15060 COMPOSE_PROJECT_NAME=asterisk-f5 …`. Agregar un caso bats: sin esas variables, `humo.sh` sigue apuntando a `asterisk-1511`, para no romper el uso actual.
13. **plan.md:27**: agregar una variable `PUENTE_MODO` (`urgente` en el laboratorio) y dejar anotado en el README y en `DESPLIEGUE.md` que en producción comparte candado con los dictados de terreno. Esa decisión queda pendiente antes de encender en producción.

PLAN_LISTO
