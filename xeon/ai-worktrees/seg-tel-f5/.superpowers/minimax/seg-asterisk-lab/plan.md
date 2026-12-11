# seg-asterisk-lab — F4 telefonía 1511: laboratorio Asterisk en el Xeon (infra/asterisk)

Worktree `/home/cesar/ai-worktrees/seg-asterisk`, rama `feature/telefonia-1511-lab-asterisk` desde `origin/develop` @ `a5823302`. Sin push. Orden de César: `~/Dev/reports/muni/orden-telefonia-1511-20261130.md` (leerla entera antes de empezar). Esta fase **no toca la app Laravel**; F1, F2 y F3 vienen después.

## Diagnóstico

- No existe `infra/asterisk/` en el repo. El Xeon tiene Docker 29 y Tailscale (`100.88.136.51`), sin `sipp`. Los puertos 5060/udp y el rango RTP están libres.
- El endpoint de horario de Laravel (F2) **todavía no existe**. El laboratorio tiene que funcionar sin él: usa el último horario bueno y, si no hay archivo, enruta al anexo de sala 101.
- El hook de eventos a Laravel (F2) tampoco existe. Debe fallar en silencio y en segundo plano, sin retrasar la marcación.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es infraestructura declarativa (dialplan, plantillas y scripts de shell).

## Reglas no negociables (de la orden)

- **Red:** sin puertos públicos. SIP y RTP se publican **solo** en `100.88.136.51` (Tailscale) y en `127.0.0.1`, nunca en `0.0.0.0`.
- **Dialplan:** sin salida internacional ni a números de pago. El contexto de laboratorio solo alcanza 101, 102, 999 y 1511.
- **Hook:** siempre en segundo plano (`System(… &)` o `curl --max-time 2 … &`). Nunca bloquea ni retrasa la marcación.
- **Firma:** HMAC-SHA256 con `X-Timestamp` y `X-Nonce` aleatorio.
- **Secretos:** cero en el repo. Claves de anexos, secreto HMAC y datos GTD solo por `.env` (`infra/asterisk/.env`, en `.gitignore`). `.env.example` lleva solo nombres.
- **Grabación:** apagada. No hay `MixMonitor` activo; queda detrás de una variable `GRABAR_LLAMADAS=false` que hoy no hace nada.

## Tarea 1 — Imagen y contenedor

Archivos:
- `infra/asterisk/Dockerfile`: imagen base con versión **fijada**. Alpine con el paquete `asterisk` y PJSIP, o Debian si Alpine no lo trae. Comprobar disponibilidad y elegir. Suma `curl`, `jq`, `openssl`, `gettext` (envsubst) y `tzdata` con `TZ=America/Santiago`.
- `infra/asterisk/entrypoint.sh`: aplica `envsubst` a las plantillas y lanza Asterisk en primer plano. Si falta una variable obligatoria (claves de anexos, `TELEFONIA_HMAC_SECRETO`), falla con un mensaje que nombra la variable, sin mostrar su valor.
- `infra/asterisk/docker-compose.asterisk.yml`:
  - servicio `asterisk-1511`;
  - puertos `100.88.136.51:5060:5060/udp`, `127.0.0.1:5060:5060/udp` y un rango RTP **acotado** (`10000-10050/udp`) en las mismas dos IP;
  - volumen nombrado para el horario sincronizado y `restart: unless-stopped`.
- `infra/asterisk/.env.example` y la línea en `.gitignore`.

Tests, en `infra/asterisk/tests/infra.bats`, con bats (ver la skill `bash-bats`):
- **(i1)** El compose **no** publica en `0.0.0.0`: todo `ports:` lleva IP explícita, y solo `100.88.136.51` o `127.0.0.1`.
- **(i2)** `.env.example` no tiene valores, solo `NOMBRE=`.
- **(i3)** El entrypoint sale con error y nombra la variable faltante, sin imprimir valores. Se prueba con un `envsubst` simulado.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-asterisk-lab 1 'bats infra/asterisk/tests/infra.bats'`
- `verificar.sh seg-asterisk-lab 1 '~/bin/carga-segura seg-asterisk-build -- docker compose -f infra/asterisk/docker-compose.asterisk.yml build'`

Commit: `feat(telefonia): laboratorio Asterisk 1511, imagen y contenedor sin puertos públicos`.

## Tarea 2 — PJSIP y dialplan con decisión local

Archivos:
- `templates/pjsip.conf.tpl`:
  - transporte UDP ligado a `0.0.0.0` **dentro** del contenedor; el acotamiento lo hace el compose;
  - anexos 101 (sala), 102 (guardia lab) y 999 (vecino lab), con `auth` de clave larga desde `.env`;
  - `gtd-trunk` con `identify` por IP del SBC (`GTD_SBC_IP`, vacía en el laboratorio) y `acl` que solo permite esa IP y la red Tailscale.
- `templates/extensions.conf.tpl`:
  - `[from-lab]`: 999 marca `1511` → `Gosub(sub-procesar-1511)`. Ningún otro número sale.
  - `[from-gtd]`: el DID → `Gosub(sub-procesar-1511)`.
  - `[sub-procesar-1511]`:
    1. Lanza el hook `evento` en segundo plano.
    2. Lee el destino de `/var/lib/asterisk/horario-1511.json` con `jq`: `destino` según hora y día en America/Santiago, o los modos forzados `sala`/`guardia`. Si el archivo no existe o está corrupto → `101`.
    3. `Dial(PJSIP/<destino>,20)`; si no contesta en 20 s, failover al otro anexo.
  - `h`: hook `finalizar` en segundo plano.
  - Prohibido cualquier patrón `_00.`, `_+.`, `_X.` u otro que salga a la red pública.

Tests bats (`infra/asterisk/tests/dialplan.bats`, sobre las plantillas ya renderizadas con un `.env` de prueba):
- **(d1)** No hay patrones de salida internacional ni comodines (`_00`, `_+`, `_X.`, `_N.`, `_.`) en ningún contexto.
- **(d2)** `[from-lab]` solo alcanza 101, 102, 999 y 1511.
- **(d3)** Cada `System(` del hook termina en `&`, es decir, va en segundo plano.
- **(d4)** Ningún `MixMonitor` ni `Monitor` activo.

Verificación: `verificar.sh seg-asterisk-lab 2 'bats infra/asterisk/tests/dialplan.bats'`

Commit: `feat(telefonia): pjsip y dialplan del 1511 con decisión local y sin salida externa`.

## Tarea 3 — Hook firmado y sincronización del horario

Archivos:
- `scripts/asterisk-hook.sh <evento|finalizar> <call_id> <telefono_origen> [destino] [duracion]`:
  - arma el JSON con `jq`;
  - `X-Timestamp` en epoch;
  - `X-Nonce` de 16 bytes aleatorios en hex (`openssl rand -hex 16`);
  - `X-Firma` = HMAC-SHA256(`timestamp.nonce.cuerpo`) con `TELEFONIA_HMAC_SECRETO` (`openssl dgst -sha256 -hmac`);
  - envía con `curl --max-time 2 --silent` a `TELEFONIA_URL_BASE`. Si la URL está vacía o falla, registra **una línea** en stderr y sale 0;
  - nunca imprime el secreto.
- `scripts/sincronizar-horario.sh`:
  - pide `GET $TELEFONIA_URL_BASE/horario` firmado igual;
  - valida el JSON con `jq`;
  - escribe de forma atómica (temporal + `mv`) en `/var/lib/asterisk/horario-1511.json`;
  - si falla, **conserva** el último bueno;
  - corre cada minuto con un bucle en el contenedor o con cron. Documentar cuál se eligió.

Tests bats (`infra/asterisk/tests/hook.bats`, con `curl` y `date` mockeados):
- **(h1)** La firma que calcula el script coincide con un HMAC calculado aparte para el mismo timestamp, nonce y cuerpo.
- **(h2)** Dos llamadas seguidas usan nonces distintos.
- **(h3)** Con la URL inalcanzable, el script termina en ≤ 3 s y sale 0.
- **(h4)** El secreto no aparece en ninguna salida.
- **(h5)** La sincronización con una respuesta inválida conserva el archivo anterior.
- **(h6)** La sincronización con una respuesta válida lo reemplaza de forma atómica.

Verificación: `verificar.sh seg-asterisk-lab 3 'bats infra/asterisk/tests/hook.bats'`

Commit: `feat(telefonia): hook firmado con nonce y horario sincronizado con respaldo local`.

## Tarea 4 — Levantar el laboratorio y prueba de humo

1. `cp infra/asterisk/.env.example infra/asterisk/.env` y llenarlo con valores **generados en el momento** (`openssl rand -base64 24`). No van al repo ni a ningún log.
2. `~/bin/carga-segura seg-asterisk-up -- docker compose -f infra/asterisk/docker-compose.asterisk.yml --env-file infra/asterisk/.env up -d`
3. Prueba de humo dentro del contenedor, con `docker exec asterisk-1511 asterisk -rx …`:
   - `pjsip show endpoints` lista 101, 102, 999 y gtd-trunk;
   - `dialplan show sub-procesar-1511@…` existe;
   - `channel originate Local/1511@from-lab application Wait 1` decide el destino 101 sin horario (fallback), y aparece en el log `NOTICE`/`VERBOSE` del contenedor;
   - con un `horario-1511.json` de prueba que fuerza `guardia`, el mismo originate va a 102.
4. Comprobar desde el host:
   - `ss -ulnp | grep 5060` solo muestra `100.88.136.51` y `127.0.0.1`;
   - el hook no retrasó la marcación: el originate termina en < 2 s aunque `TELEFONIA_URL_BASE` apunte a una IP que no responde.

Escribir los resultados en `infra/asterisk/tests/humo.sh`, que encadena estos pasos y sale distinto de 0 si alguno falla.

Verificación: `verificar.sh seg-asterisk-lab 4 '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`

El contenedor **queda levantado** para que César pruebe.

Commit: `test(telefonia): prueba de humo del laboratorio 1511`, sin `.env`.

## Tarea 5 — Documentación

- `infra/asterisk/README.md`:
  - qué es el laboratorio y su arquitectura (decisión local, Laravel fuera del camino de la llamada);
  - cómo levantarlo;
  - **guía de 3 pasos para el softphone** (Linphone o MicroSIP): servidor `100.88.136.51:5060` UDP, usuario 999 con su clave del `.env`, y en otro equipo usuario 101. Desde 999 se marca 1511 y suena en 101.
- `infra/asterisk/CUTOVER_GTD.md`: los 4 pasos (las `GTD_*` en `.env`, la IP del SBC en `identify`/`acl`, recrear el contenedor y la prueba). Además, qué pedirle a GTD.
- Línea en `CHANGELOG.md`, «Sin publicar → Agregado».

Verificación: `verificar.sh seg-asterisk-lab 5 'bats infra/asterisk/tests/infra.bats infra/asterisk/tests/dialplan.bats infra/asterisk/tests/hook.bats'`

Commit: `docs(telefonia): laboratorio 1511, softphone y cutover a GTD`.

## Verificación final

- `verificar.sh seg-asterisk-lab final 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab final '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`
- `verificar.sh seg-asterisk-lab final 'git ls-files infra/asterisk | grep -qv "\.env$" && ! git ls-files | grep -q "infra/asterisk/.env$"'`
- `verificar.sh seg-asterisk-lab final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Nunca `pkill`: si hay que bajar el contenedor, usar `docker compose … down` con el archivo exacto. Si falta `bats`, instalarlo en `~/.local` sin sudo, o usar `npx bats` con versión fijada.

## Fuera de alcance

La app Laravel (F1, F2, F3), el troncal GTD real, la grabación, abrir puertos en el firewall, push, PR y merge.

## Crítica del plan

Infraestructura de laboratorio sin contacto con la app ni con producción; se sella con ARQ_CRITICA_PLAN=0 y la revisión pasa por dos casas (red y secretos).

PLAN_LISTO
