# seg-tel-integra-webrtc — Unir el laboratorio WebRTC (101web) a la telefonía 1511 con F5a

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama `feature/telefonia-1511`, base = HEAD actual (5ecd2e8b: F1-F3 + F5a ya unidos). Sin push: lo hace el arquitecto.

## Diagnóstico

El release 3 lleva F1-F3, F5a y el laboratorio WebRTC (`feature/telefonia-1511-lab-asterisk`, HEAD `dfdfaa4b`, 10 commits). Esta rama solo toca `infra/asterisk/**` y `.gitignore`. Agrega:
- el endpoint `101web` (softphone en el navegador por WSS 8089);
- el certificado y la clave de la sala web;
- la página `/static/softphone/index.html`.

Contra la HEAD actual, `git merge-tree` da conflicto de contenido en cinco archivos:
- `infra/asterisk/.env.example`
- `infra/asterisk/docker-compose.asterisk.yml`
- `infra/asterisk/entrypoint.sh`
- `infra/asterisk/templates/extensions.conf.tpl`
- `infra/asterisk/tests/humo.sh`

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es una integración de dos ramas: se conservan los dos comportamientos y no se diseña nada nuevo.

## Tarea 1 — Merge con los dos comportamientos intactos

1. `git merge --no-ff feature/telefonia-1511-lab-asterisk`. Resolver cada conflicto **conservando las dos ramas**.

   Invariantes de **F5a**, que no se pueden perder:
   - `humo.sh`:
     - la guarda decide con `docker compose … config --format json` (`name`, `container_name`, `TRANSCRIBIR_LAB`);
     - congela el render validado en un temporal 600 y todas las llamadas posteriores usan `-p "$PROYECTO" -f "$RENDER"`, sin `--env-file` ni el YAML original;
     - perfil `transcripcion` antes del render;
     - nunca imprime el JSON.
   - Bloques `>>> TRANSCRIBIR` del dialplan y `TRANSCRIBIR_LAB` en `entrypoint.sh`.
   - Servicios del perfil `transcripcion` (puente, transcriptor y receptor) en el compose.
   - Secretos efímeros del humo.

   Invariantes de **WebRTC**:
   - `101web` suena junto con `101` (`Dial(PJSIP/101&PJSIP/101web,30)` y la variable `MARCAR`);
   - el puerto 8089 y el certificado o clave que el humo y el README crean;
   - `ASTERISK_LAB_IP` como única IP de publicación.

   Invariante **común**: ningún puerto publicado en `0.0.0.0`.
2. Si el humo de WebRTC crea el certificado con el compose, debe hacerlo **dentro** del flujo congelado: con el render validado, nunca releyendo `.env`.
3. Si una prueba bats de una rama asume la forma vieja de la otra (por ejemplo, un `up` sin `-f "$RENDER"`), se ajusta la prueba para que pida **los dos** invariantes. No se borra ninguna prueba.

Rojo: no aplica a un merge. Registrar solo el verde.

Verificación (cada comando con su propio `verificar.sh … 1`):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-integra-webrtc 1 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-integra-webrtc 1 '~/bin/carga-segura seg-tel5-pytest -- docker run --rm -v /home/cesar/ai-worktrees/seg-telefonia:/repo -w /repo/infra/transcripcion-1511 python:3.12.15-slim-bookworm sh -c "pip install -q -r requirements-dev.txt && pytest -q"'`. Si la imagen exacta difiere, usar la de `/home/cesar/ai-worktrees/seg-tel-f5/.superpowers/minimax/seg-tel-f5a-r5/verificacion.txt`, idéntica.

Commit: el del merge, con el mensaje `Merge laboratorio WebRTC (101web) en telefonía 1511: conserva la guarda congelada del humo y la transcripción F5a`.

## Verificación final

- `verificar.sh seg-tel-integra-webrtc final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-integra-webrtc final '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia'`
- `verificar.sh seg-tel-integra-webrtc final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-integra-webrtc final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- **Nunca** levantar, recrear, parar ni tocar `asterisk-1511`, `asterisk-f5` ni ningún contenedor: los tests solo usan `config` y envoltorios.
- No leer ni copiar `infra/asterisk/.env` ni `local/pjsip_local.conf`, que tienen secretos.

## Fuera de alcance

La app Laravel, el modo laboratorio (3b), F5b, push, PR y merge.

## Crítica del plan

Es una integración de ramas ya aprobadas. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma (zona sensible: infra de telefonía).

PLAN_LISTO
