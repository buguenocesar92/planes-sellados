# seg-tel-integra-webrtc-r3 — Puertos imposibles de abrir a todo, Asterisk y pjproject sin vulnerabilidades conocidas, certificado atómico y cero IP personal

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama `feature/telefonia-1511`, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico (Codex, segunda casa sobre `5ecd2e8b...HEAD`, ronda r2)

1. **Alta.** `infra/asterisk/docker-compose.asterisk.yml:40-46` sigue aceptando el socket completo en `ASTERISK_SIP`, `ASTERISK_SIP_TS`, `ASTERISK_RTP`, `ASTERISK_RTP_TS`, `ASTERISK_WSS` y `ASTERISK_WSS_TS`. `validar-publicacion.sh` solo protege a quien usa `humo.sh`: un `docker compose up` directo con `ASTERISK_WSS=0.0.0.0:8089` publica en todas las interfaces.
2. **Media.** La IP personal sigue versionada en `.superpowers/minimax/seg-tel-integra-webrtc-r2/plan.md:8` y en `construccion-1.log` de esa ronda. Además, el test de `local.bats:75` excluye ese archivo, así que no prueba lo que dice.
3. **Alta.** El Dockerfile fija `alpine:3.22` con `asterisk=20.11.1-r6` y pjproject del sistema `2.15.1`. La rama habilita WSS (`pjsip.conf.tpl:43`, `webrtc=yes`) e ICE (`rtp.conf.tpl:6`). Hay vulnerabilidades altas conocidas en esos caminos:
   - Asterisk: UAF en transportes orientados a conexión, corregida en 20.20.1;
   - pjproject: desbordamientos y carreras UAF en ICE, corregidas en 2.17.

   Versiones medidas por el arquitecto con `apk policy` el 1-dic:
   - Alpine 3.22 trae 20.11.1 con 2.15.1;
   - Alpine 3.23 trae 20.15.2 con 2.16;
   - edge trae 22.11.0 con 2.17, pero no es reproducible.

   Ninguna versión estable de Alpine trae las correcciones.
4. **Media.** `scripts/certificado-lab.sh:~71` instala el certificado y la clave como operaciones separadas, sin candado. Dos ejecuciones concurrentes pueden dejar el certificado de una con la clave de la otra.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No.
- La Tarea 1 saca una decisión de seguridad de la configuración y la vuelve estructural: las IP pasan a ser literales.
- La Tarea 3 es un build multi-etapa.
- La Tarea 4 es una instalación atómica bajo candado.

## Tarea 1 — Las IP de publicación son literales; solo los puertos son configurables

1. En el compose, ningún mapeo de puertos toma la IP de una variable.
   - **Base, `docker-compose.asterisk.yml`:** solo loopback literal:
     - `"127.0.0.1:${ASTERISK_PUERTO_SIP:-5060}:5060/udp"`;
     - `"127.0.0.1:${ASTERISK_PUERTO_RTP:-10000-10050}:10000-10050/udp"`;
     - `"127.0.0.1:${ASTERISK_PUERTO_WSS:-8089}:8089/tcp"`.
   - **Nuevo override `docker-compose.tailscale.yml`:** los mismos tres mapeos con la IP literal `100.88.136.51`, la IP Tailscale del Xeon, que ya es el default actual. Solo lo incluye el laboratorio que debe verse por la tailnet (`asterisk-1511`). El laboratorio aislado de F5a (`asterisk-f5`) usa solo la base.
2. Un valor como `0.0.0.0:8089` en una variable de puerto produce un mapeo inválido (`127.0.0.1:0.0.0.0:8089:8089/tcp`), así que `compose config` falla.
3. Quitar `ASTERISK_SIP`, `ASTERISK_SIP_TS`, `ASTERISK_RTP`, `ASTERISK_RTP_TS`, `ASTERISK_WSS` y `ASTERISK_WSS_TS` de `.env.example`, del README y de los tests. Agregar las variables nuevas de puerto. En el README, una nota de migración: el `.env` local del Xeon que use las variables viejas debe pasarlas a las nuevas.
4. `humo.sh` y la receta del README:
   - renderizan con `-f docker-compose.asterisk.yml` y, solo para el laboratorio de la tailnet, con `-f docker-compose.tailscale.yml`;
   - mantienen `validar-publicacion.sh` sobre el render congelado como segunda defensa.

**Tests bats:**
- `compose config` con `ASTERISK_PUERTO_WSS=0.0.0.0:8089`, `ASTERISK_PUERTO_SIP=0.0.0.0:5060` y `ASTERISK_PUERTO_WSS='[::]:8089'`, cada uno: o falla, o no produce ningún `host_ip` distinto de `127.0.0.1` o `100.88.136.51`. Usar docker real, solo `config`.
- `grep` sobre el compose: ninguna línea de `ports:` contiene `${` antes del primer `:` de la IP.
- Ajustar `w1`, `g2g` y los demás tests que usaban las variables viejas. **No** borrar casos: se traducen.

Rojo primero: `verificar.sh seg-tel-integra-webrtc-r3 1 --rojo 'bats infra/asterisk/tests'`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-integra-webrtc-r3 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(asterisk): las IP publicadas son literales (loopback y tailnet); las variables solo eligen puertos`.

## Tarea 2 — Cero IP personal versionada, sin excepciones

1. En `.superpowers/minimax/seg-tel-integra-webrtc-r2/plan.md`, `construccion-1.log` y cualquier otro archivo versionado, reemplazar la IP del teléfono por `100.64.0.10`. Ubicarlos con un `git grep -n` que arme el patrón por partes; **el patrón no se escribe literal en ningún archivo**.
2. El test de `local.bats` deja de excluir archivos y recorre todo `git ls-files`.
3. El historial de git no se reescribe. Eso queda anotado en `reporte.md` como riesgo residual para el arquitecto.

Verificación: la misma de la Tarea 1 con el número 2.

Commit: `fix(asterisk): la IP del teléfono sale también de los planes versionados y el test no tiene excepciones`.

## Tarea 3 — Asterisk ≥ 20.20.1 y pjproject ≥ 2.17, compilados y fijados

1. **Dockerfile multi-etapa:**
   - **Etapa de compilación** sobre la misma `alpine:3.22@sha256:…` fijada:
     - descarga `asterisk-20.20.1.tar.gz` o la 20.x más nueva publicada en `https://downloads.asterisk.org/pub/telephony/asterisk/releases/`, junto con su `.sha256`;
     - verifica la suma con `sha256sum -c`. Además fija **en el Dockerfile** el sha256 esperado y lo compara: la suma descargada sola no basta;
     - compila con `--with-pjproject-bundled`.
   - Si el pjproject incluido en esa versión de Asterisk (`third-party/pjproject/versions.mak`) es menor que 2.17, se fija `PJPROJECT_VERSION=2.17` (o mayor) con su tarball y sha256 del release oficial de GitHub `pjsip/pjproject`, por el mecanismo de caché de `third-party/pjproject`. Si no se puede, se detiene y lo explica en `reporte.md`.
   - Módulos: los que hoy usa el laboratorio. Se mantienen PJSIP, `res_http_websocket`, `res_pjsip_transport_websocket`, `codec_opus` **solo** si hoy está, `res_srtp`, `chan_audiosocket` y `func_*` del dialplan. Sacar la lista de las plantillas.
   - **Etapa final** sobre la misma Alpine fijada: solo binarios, módulos y librerías de ejecución. Usuario `asterisk`; `ENTRYPOINT` y `COPY` como hoy.
2. Actualizar el comentario de versión y el README.

**Tests:**
- bats estático sobre el Dockerfile:
  - fija versión y sha256 de Asterisk, y de pjproject si aplica;
  - ya no instala `asterisk=20.11`;
  - la versión es ≥ 20.20.1.
- Build real, una sola vez, por `carga-segura`:
  - `~/bin/carga-segura seg-asterisk-build -- docker build -t asterisk-1511-r3-prueba infra/asterisk`;
  - después `docker run --rm --entrypoint asterisk asterisk-1511-r3-prueba -V`, que debe imprimir ≥ 20.20.1;
  - y `docker run --rm --entrypoint sh asterisk-1511-r3-prueba -c "ls /usr/lib/asterisk/modules | grep -E 'res_pjsip_transport_websocket|chan_audiosocket|res_http_websocket'"`.

  Estas corridas usan una **imagen nueva con otro tag**. No tocan ningún contenedor existente y la imagen de prueba se borra al final con `docker rmi`.

Verificación:
- `verificar.sh seg-tel-integra-webrtc-r3 3 [--rojo] 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-integra-webrtc-r3 3 'bash infra/asterisk/tests/build-version.sh'`. Es un script nuevo que hace el build, el `-V` y la lista de módulos de arriba, sale distinto de 0 si algo falla y borra la imagen de prueba.

Commit: `fix(asterisk): Asterisk 20.20.x con pjproject 2.17 compilados con sumas fijadas (UAF en transportes e ICE)`.

## Tarea 4 — Certificado y clave se instalan juntos y bajo candado

1. En `certificado-lab.sh`:
   - toda la sección que genera o instala corre bajo `flock` sobre `"$DIR/.lock"` (`exec 9>"$DIR/.lock"; flock 9`);
   - la instalación escribe el par en un directorio temporal **dentro** de `$DIR` (y de `$MONTADO`) y lo publica con un único `mv` atómico de directorio o con un symlink `actual -> generacion-N` que se cambia con `ln -sfn` más `mv -T`, de modo que un lector nunca ve un certificado con una clave ajena;
   - los permisos actuales (700/600 en la canónica, legibles por el contenedor en la montada) se mantienen;
   - si el compose monta una ruta, se ajusta para montar la ruta estable (el symlink o el directorio publicado).
2. **Tests bats:**
   - dos ejecuciones concurrentes con `--fuerza` y un `tailscale` falso que tarda, terminan con un par coherente: el módulo de `openssl x509 -noout -modulus` y el de `openssl rsa`/`pkey` coinciden, tanto en la canónica como en la montada;
   - se mantienen los tests de permisos.

Verificación: la misma de la Tarea 1 con el número 4.

Commit: `fix(asterisk): el certificado del laboratorio se renueva atómico y bajo candado`.

## Verificación final

- `verificar.sh seg-tel-integra-webrtc-r3 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-integra-webrtc-r3 final 'bash infra/asterisk/tests/build-version.sh'`
- `verificar.sh seg-tel-integra-webrtc-r3 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-integra-webrtc-r3 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- **Nunca** levantar, recrear, parar ni tocar `asterisk-1511`, `asterisk-f5` ni ningún contenedor existente. Solo se permite el build y el `docker run --rm` de la imagen de prueba de la Tarea 3.
- No leer `infra/asterisk/.env` ni `local/pjsip_local.conf`.
- No reescribir historia.
- No escribir la IP del teléfono en ningún archivo, tampoco en `reporte.md`.

## Fuera de alcance

Recrear el `asterisk-1511` en uso: lo hace el arquitecto después, coordinado. También la app Laravel, el dialplan salvo lo que exija la compilación, el 3b, F5b, push, PR y merge.

## Crítica del plan

Responde a hallazgos de Codex. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma.

PLAN_LISTO
