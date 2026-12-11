# seg-tel-integra-webrtc-r2 — Ningún puerto del Asterisk fuera de las IP permitidas, sin IP personal en el repo y TLS verificado en las pruebas

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama `feature/telefonia-1511`, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico (Codex, segunda casa sobre `5ecd2e8b...HEAD`, hallazgos heredados de la rama WebRTC)

1. **Alta.** `infra/asterisk/docker-compose.asterisk.yml:40-46` interpola `ASTERISK_SIP_TS`, `ASTERISK_SIP`, `ASTERISK_RTP_TS`, `ASTERISK_RTP`, `ASTERISK_WSS_TS` y `ASTERISK_WSS` sin validar. Con `ASTERISK_WSS=0.0.0.0:8089` el render publica `0.0.0.0:8089->8089/tcp`. La guarda de `humo.sh` solo valida proyecto, contenedor y transcripción.
2. **Media.** La IP Tailscale real del teléfono de César (`100.88.30.76`) está versionada en `infra/asterisk/tests/local.bats:60`, y en otras partes si `git grep` la encuentra.
3. **Media.** Las pruebas no verifican el certificado servido:
   - `humo.sh:186` usa `curl -k`;
   - `scripts/llamada-wss-prueba.py:58` y `scripts/registro-wss-prueba.py:72` usan `ssl.CERT_NONE`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es una validación más sobre el render que ya se congela y un cambio de opción TLS en dos clientes de prueba.

## Tarea 1 — Validar la publicación de puertos sobre el render

1. **Nuevo script `infra/asterisk/scripts/validar-publicacion.sh <render.json>`**, que lee el JSON con `python3 -I`.
   - Para **cada** servicio y **cada** puerto publicado, exige un `host_ip` no vacío dentro de la lista permitida. La lista es `127.0.0.1` más las IP de `ASTERISK_IPS_PERMITIDAS`, que es una variable de entorno con lista separada por comas. Si falta, vale `127.0.0.1,100.88.136.51`.
   - Rechaza en todos los casos `0.0.0.0`, `::`, el vacío y cualquier IP fuera de la lista.
   - Sale distinto de 0 con el mensaje `FALLA publicación no permitida: <servicio> <host_ip>:<puerto>`. No imprime nada más del render.
2. **`humo.sh`:** llamar a `validar-publicacion.sh "$RENDER"` sobre el render congelado, inmediatamente después de la guarda actual y antes de cualquier `up`. Si falla, el humo falla sin levantar nada.
3. **README de `infra/asterisk`:** el `up` manual del laboratorio pasa a ser `config --format json > render`, después `validar-publicacion.sh` y recién entonces `up -f render`. Mismo patrón congelado que el humo.

**Tests bats** (nuevo `infra/asterisk/tests/publicacion.bats`, con renders JSON de ejemplo escritos en el test, sin docker):
- falla con `0.0.0.0` en 8089;
- falla con `::` en 5060/udp;
- falla con `host_ip` ausente;
- falla con una IP fuera de la lista;
- pasa con `127.0.0.1` y `100.88.136.51`.

Además, en `infra.bats`, el humo real con `ASTERISK_WSS=0.0.0.0:8089` exportado falla antes de cualquier invocación de docker fuera de `config`. Usar el envoltorio de `docker` de g2/g3.

Rojo primero: `verificar.sh seg-tel-integra-webrtc-r2 1 --rojo 'bats infra/asterisk/tests'`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-integra-webrtc-r2 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(asterisk): ningún puerto se publica fuera de las IP permitidas (validado sobre el render congelado)`.

## Tarea 2 — Sin IP personal en el repo

1. `git grep -n '100\.88\.30\.76'`. Reemplazar cada aparición en archivos versionados por una IP de ejemplo del rango CGNAT, `100.64.0.10`, también en planes antiguos bajo `.superpowers/` si están versionados.
2. Agregar un test en `local.bats` que falle si `git grep -n '100\.88\.30\.76'` encuentra algo. El patrón se arma por partes dentro del test, para que el propio test no contenga la IP literal.

Verificación: la misma de la Tarea 1 con el número 2.

Commit: `fix(asterisk): fuera la IP del teléfono del laboratorio; los tests usan una IP de ejemplo`.

## Tarea 3 — TLS verificado en las pruebas

1. **`humo.sh`:** reemplazar `curl -k` por `curl --cacert "<certificado servido>"`. Si el certificado es de `tailscale cert`, verifica contra el sistema y sin `--cacert`. El certificado es el que creó `certificado-lab.sh`, en el directorio montado. Si el nombre del certificado no coincide con la IP, usar `--resolve <nombre>:<puerto>:<ip>` con el CN o SAN que lea `openssl x509`. Queda prohibido `-k` o `--insecure`.
2. **`llamada-wss-prueba.py` y `registro-wss-prueba.py`:**
   - por defecto, `sslopt={'cert_reqs': ssl.CERT_REQUIRED, 'ca_certs': <ruta>}`, con la ruta tomada de `--ca` o de `LAB_CA`;
   - `CERT_NONE` solo con un `--inseguro` explícito que imprime un aviso por stderr.
3. **Tests:**
   - bats que verifique que `humo.sh` no contiene `curl -k`, `-ksS` ni `--insecure`;
   - un test de Python o bats que verifique que, sin `--inseguro`, los dos scripts construyen `CERT_REQUIRED`. Usar import con `-I` y llamar a la función que arma `sslopt`, extrayéndola si hace falta.

Verificación: la misma de la Tarea 1 con el número 3.

Commit: `fix(asterisk): el humo y los clientes WSS verifican el certificado del laboratorio`.

## Verificación final

- `verificar.sh seg-tel-integra-webrtc-r2 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-integra-webrtc-r2 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-integra-webrtc-r2 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- **Nunca** levantar, recrear, parar ni tocar `asterisk-1511`, `asterisk-f5` ni ningún contenedor.
- No leer `infra/asterisk/.env` ni `local/pjsip_local.conf`.
- No reescribir historia: nada de `rebase`, `filter-branch` ni `--amend` sobre commits existentes.

## Fuera de alcance

La app Laravel, el dialplan, el modo laboratorio (3b), F5b, push, PR y merge.

## Crítica del plan

Responde a hallazgos de Codex. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma.

PLAN_LISTO
