# seg-asterisk-webrtc — laboratorio 1511 «como la realidad»: vecino en el celular y sala en el navegador (WebRTC)

Worktree `/home/cesar/ai-worktrees/seg-asterisk`, rama `feature/telefonia-1511-lab-asterisk`, base = HEAD actual. Sin push. Pedido de César (30-nov, vía dev-ec). Laboratorio: solo tailnet, nada público.

**Atención:** el árbol tiene dos archivos modificados sin commitear de una ronda anterior que se interrumpió: `infra/asterisk/CUTOVER_GTD.md` e `infra/asterisk/tests/humo.sh`. **No los toques ni los commitees.** **Corrección del arquitecto (30-nov, 18:40):** esa instrucción choca con la regla 6 de la compuerta (nada sin commitear). Por eso los dos cambios heredados **no** quedan en el árbol: el arquitecto los guardó en el stash con nombre «r6 avisos: GHSA sin corrección en CUTOVER + chan_unistim en humo.sh (sacado del carril webrtc, retomar en r6)», y se retoman en la ronda r6 de avisos. En esta ronda, ninguno de los dos archivos debe aparecer en el diff ni en el árbol, y su ausencia es lo correcto: no se perdió trabajo. Todo commit va con `git commit --only -- <rutas tuyas>`.

## Diagnóstico

- **Lo que hay hoy:**
  - el 101 de César se identifica por IP con un endpoint `101-cesar` agregado **a mano** dentro del contenedor, que se pierde al recrearlo;
  - no hay WebRTC;
  - las plantillas están en `infra/asterisk/templates/`; el entrypoint aplica `envsubst` y las claves vienen de `infra/asterisk/.env`, ignorado por git.
- **Topología pedida:**
  - **VECINO:** el celular de César con Zoiper como **999**, identificado por la IP de Tailscale de su teléfono, con un caller ID **demo** `+56900000001`.
  - **SALA:** un softphone **WebRTC en el navegador** (puesto del operador con audífonos, sin instalar nada), registrado como **101-webrtc** por WSS sobre HTTPS.
  - Todo escucha **solo** en la IP de Tailscale del Xeon (`100.88.136.51`), más `127.0.0.1`.
- **Certificado:** `tailscale cert xeon-x99.tail864b6d.ts.net` falla con «your Tailscale account does not support getting TLS certs»: la tailnet no tiene activado «HTTPS Certificates», y eso lo activa César en la consola de Tailscale. Por eso el contenedor recibe el certificado **por archivo montado**:
  - si existe el de Tailscale (`~/.local/share/asterisk-lab-certs/xeon.crt` y `xeon.key`, fuera del repo), se usa ese;
  - si no, un script del host genera uno **autofirmado del laboratorio** para `xeon-x99.tail864b6d.ts.net` y `100.88.136.51`, que César acepta una vez en el navegador.
- **Sin emulador Android** (decisión de César).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es configuración de Asterisk y una página estática.

## Tarea 1 — Configuración local fuera del repo (sobrevive a recrear el contenedor)

1. **Plantilla con inclusión local.** `templates/pjsip.conf.tpl` termina con `#tryinclude "pjsip_local.conf"`. El compose monta `infra/asterisk/local/pjsip_local.conf` (ignorado por git: agregar `infra/asterisk/local/` a `.gitignore`) como `/etc/asterisk/pjsip_local.conf`, de solo lectura. Si no existe, no pasa nada.
2. **Ejemplo versionado** `infra/asterisk/local/pjsip_local.conf.example` con el endpoint **999-cesar**, con **marcadores** en vez de la IP real:
   - `identify_by=ip,username`, `identify` con `match=<IP_TAILSCALE_DEL_CELULAR>/32`;
   - `aors=999`, contexto `from-lab`, sin `auth`;
   - `deny=0.0.0.0/0.0.0.0` y `permit=<IP>/255.255.255.255`;
   - `callerid="Vecino demo" <+56900000001>`.
3. **Archivo real del laboratorio** (no versionado): generarlo con `sed` desde el ejemplo, con la IP `100.88.30.76`.
   - **Quitar** de la configuración el `101-cesar` agregado a mano. Desaparece solo al recrear el contenedor, porque ya no está en ninguna plantilla.
   - El 999 con clave sigue existiendo para los demás.
4. **Tests bats:**
   - **(l1)** La plantilla contiene `#tryinclude "pjsip_local.conf"`.
   - **(l2)** El ejemplo no contiene ninguna IP real `100.x` fuera de los marcadores.
   - **(l3)** `git check-ignore infra/asterisk/local/pjsip_local.conf` confirma que está ignorado.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-asterisk-webrtc 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `feat(telefonia): configuración local del laboratorio fuera del repo; vecino 999 por IP de ejemplo`.

## Tarea 2 — WebRTC: WSS sobre HTTPS y endpoint 101-webrtc

1. **HTTPS solo en Tailscale:**
   - `templates/http.conf.tpl` con `enabled=yes`, `bindaddr=0.0.0.0` dentro del contenedor y `tlsenable=yes`, `tlsbindaddr=0.0.0.0:8089`, `tlscertfile` y `tlsprivatekey` hacia los archivos montados;
   - `enablestatic=yes` para servir el softphone, Tarea 3.
   - El compose publica `8089/tcp` **solo** en `100.88.136.51` (y, si se quiere, en `127.0.0.1`), nunca en `0.0.0.0`.
   - Cargar `res_http_websocket` y lo necesario para WebRTC (`res_pjsip_transport_websocket`, `res_srtp`, `codec_opus` si está, o quedarse en alaw/ulaw).
2. **Transporte y endpoint en `pjsip.conf.tpl`:**
   - transporte `transport-wss` (`protocol=wss`);
   - endpoint **101-webrtc** con `webrtc=yes` (DTLS-SRTP, ICE, AVPF y rtcp_mux), `auth` con `CLAVE_ANEXO_101_WEB` del `.env`, `aors=101`, contexto `from-lab` y `callerid="Sala 101" <101>`, y `dtls_cert_file`/`dtls_private_key` hacia el mismo certificado o un `dtls_auto_generate_cert=yes`;
   - **ICE solo host:** sin STUN ni TURN en `rtp.conf`, `icesupport=yes` y el rango RTP ya acotado.
   - La AOR 101 admite **dos** contactos (`max_contacts=2`, sin `remove_existing`) para que suenen el softphone web y, si está, el 101 SIP.
3. **Entrypoint:**
   - valida que existan los archivos de certificado; si faltan, falla con un mensaje que lo diga sin mostrar contenido;
   - valida que `CLAVE_ANEXO_101_WEB` no esté vacía;
   - `.env.example` lleva `CLAVE_ANEXO_101_WEB=`, `TLS_CERT_FILE=` y `TLS_KEY_FILE=`, solo los nombres.
4. **Script del host `infra/asterisk/scripts/certificado-lab.sh`:**
   - si `~/.local/share/asterisk-lab-certs/xeon.crt` existe y vence en más de 7 días, no hace nada;
   - si no, prueba `tailscale cert`;
   - si eso falla, genera un autofirmado (`openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -days 90 -nodes`) con SAN `DNS:xeon-x99.tail864b6d.ts.net` y `IP:100.88.136.51`;
   - permisos 600 en la clave y 700 en el directorio. Nunca imprime la clave.
5. **Tests bats:**
   - **(w1)** El compose publica 8089 solo en `100.88.136.51` y `127.0.0.1`.
   - **(w2)** `101-webrtc` tiene `webrtc=yes` y `auth`.
   - **(w3)** `rtp.conf` sin `stunaddr` ni `turnaddr`.
   - **(w4)** El script de certificado no imprime la clave y deja los permisos indicados (probado con `openssl` real en un directorio temporal).

Verificación: `verificar.sh seg-asterisk-webrtc 2 [--rojo] 'bats infra/asterisk/tests'`

Commit: `feat(telefonia): sala WebRTC del laboratorio por WSS en la tailnet, con DTLS-SRTP e ICE solo host`.

## Tarea 3 — Softphone web liviano

1. **Página estática** en `infra/asterisk/softphone/` (`index.html`, `app.js`, `estilo.css`), copiada a `/var/lib/asterisk/static-http/softphone/` y servida por el HTTPS de Asterisk en `https://xeon-x99.tail864b6d.ts.net:8089/static/softphone/`, mismo origen que el WSS.
2. **Biblioteca:** JsSIP o SIP.js **vendorizado** con versión fijada y su SHA-256 verificado en el test (sin CDN). Usar una versión estable conocida de npm; anotar versión y hash en el README.
3. **Interfaz:**
   - **campos:** usuario (fijo `101`) y clave, sin autocompletar ni guardar;
   - **estado:** desconectado, registrado o error;
   - **llamada entrante:** suena con un tono generado con WebAudio y muestra el número que llama;
   - **botones:** contestar, colgar y silenciar;
   - **audio:** solo en los audífonos, con el `audio` del navegador;
   - **accesibilidad (WCAG 2.2 AA):** foco visible, botones de 44 px, `aria-live` para el estado, claro y oscuro, y funciona con teclado.
4. **Seguridad de la página:**
   - CSP propia con `meta http-equiv`: `default-src 'self'; connect-src wss://xeon-x99.tail864b6d.ts.net:8089 wss://100.88.136.51:8089; media-src 'self' blob:`;
   - sin `eval`;
   - la clave vive solo en memoria y se borra al cerrar la pestaña.
5. **Tests:**
   - **(s1, bats)** El hash de la biblioteca vendorizada coincide con el anotado.
   - **(s2, bats o grep)** La página no carga recursos de otros orígenes ni tiene `localStorage` o `sessionStorage` con la clave.

Verificación: `verificar.sh seg-asterisk-webrtc 3 [--rojo] 'bats infra/asterisk/tests'`

Commit: `feat(telefonia): softphone web de la sala para el laboratorio, sin dependencias externas`.

## Tarea 4 — Levantar, probar y documentar

1. Correr `bash infra/asterisk/scripts/certificado-lab.sh` y generar `infra/asterisk/local/pjsip_local.conf` con la IP `100.88.30.76`.
2. Agregar `CLAVE_ANEXO_101_WEB` al `.env` con un script en Python. La clave es fácil de escribir, como las otras del laboratorio: 16 caracteres `[a-z0-9]` sin `l`, `o`, `0` ni `1`, generados con `secrets`. **Nunca** se imprime ni se lee el `.env` por shell.
3. Recrear el contenedor: `docker compose -f infra/asterisk/docker-compose.asterisk.yml --env-file infra/asterisk/.env up -d --build`.
4. **Prueba de humo ampliada** (`tests/humo.sh`, sin tocar lo que ya tenga):
   - `https://100.88.136.51:8089/static/softphone/` responde 200 (con `curl -k` en el laboratorio autofirmado);
   - `pjsip show endpoint 101-webrtc` existe con `webrtc` activo;
   - `pjsip show transports` lista `wss`;
   - `pjsip show endpoint 999-cesar` existe;
   - `ss` muestra 8089 solo en `100.88.136.51` y `127.0.0.1`;
   - el REGISTER del 101 SIP sigue dando 401 → 200 desde el Xeon (`/home/cesar/ai-worktrees/_planes/sip-register-prueba.py`, con `docker run --env-file`).
5. **README del laboratorio:**
   - topología (vecino 999 en el celular, sala 101 en el navegador);
   - pasos para César;
   - cómo activar «HTTPS Certificates» en Tailscale para quitar el aviso del navegador;
   - que el endpoint por IP y el autofirmado son **solo laboratorio** y se eliminan fuera de él.

Verificación: `verificar.sh seg-asterisk-webrtc 4 '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`

Commit: `docs(telefonia): laboratorio 1511 con vecino en el celular y sala en el navegador`.

## Verificación final

- `verificar.sh seg-asterisk-webrtc final 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-webrtc final '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`
- `verificar.sh seg-asterisk-webrtc final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

**Reglas:**
- No subir `CARGA_MAX_TRABAJOS`.
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- Una corrida en rojo se registra **solo** con `--rojo`.
- Nunca `pkill`.
- Nunca leer el `.env` por shell ni imprimir claves o la llave privada.
- El contenedor queda **arriba** al terminar.

## Fuera de alcance

Laravel (F1, F2 y F3), el troncal GTD, la grabación, el emulador Android, exponer cualquier puerto fuera de la tailnet, push, PR y merge.

## Crítica del plan

Laboratorio sin contacto con producción; se sella con ARQ_CRITICA_PLAN=0 y la revisión pasa por dos casas (exposición, TLS y secretos).

PLAN_LISTO
