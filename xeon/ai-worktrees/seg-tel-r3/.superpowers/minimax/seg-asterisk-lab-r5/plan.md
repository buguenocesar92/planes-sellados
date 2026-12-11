# seg-asterisk-lab-r5 — endurecimiento del contenedor, imagen por digest, cutover con IP anunciada y avisos de PJSIP

Worktree `/home/cesar/ai-worktrees/seg-asterisk`, rama `feature/telefonia-1511-lab-asterisk`, base = HEAD actual. Sin push. Pendientes no bloqueantes de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-asterisk-lab-r4.md`), pedidos antes de publicar la rama.

## Diagnóstico

1. **Contenedor sin endurecer.** `infra/asterisk/docker-compose.asterisk.yml:4-26` no tiene `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]` ni `init: true`. El último hace falta para recoger los procesos del hook que corren en segundo plano.
2. **Imagen sin digest.** `infra/asterisk/Dockerfile:3,8` usa `alpine:3.22` sin digest.
3. **Cutover incompleto.** `infra/asterisk/CUTOVER_GTD.md:3-7` no menciona cambiar `IP_ANUNCIADA` ni `local_net` (`templates/pjsip.conf.tpl:9-11`). Sin ese cambio, al SBC de GTD se le anunciaría la IP de Tailscale y se perdería el audio.
4. **Avisos sin revisar.** Nadie revisó los avisos de seguridad de Asterisk y PJSIP posteriores a la versión instalada, 20.11.1.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: configuración y documentación.

## Tarea 1 — Endurecer el contenedor y fijar la imagen

1. **Tests primero (rojo)**, en `infra/asterisk/tests/infra.bats`:
   - **(h1)** El compose declara `cap_drop` con `ALL`, `no-new-privileges:true` en `security_opt` e `init: true`.
   - **(h2)** Toda línea `FROM` del Dockerfile lleva `@sha256:` con 64 caracteres hexadecimales.
   - **Capacidades:** si Asterisk necesita una para funcionar, agregar **solo** esa en `cap_add`, con un comentario del porqué y un test que la nombre. Ejemplos: `NET_BIND_SERVICE`, aunque 5060 > 1024 no la exige; o `SETUID`/`SETGID` si el entrypoint baja de privilegios.
2. **Implementación:**
   - Obtener el digest con `docker buildx imagetools inspect alpine:3.22` o `docker pull alpine:3.22 && docker inspect --format '{{index .RepoDigests 0}}' alpine:3.22`.
   - Fijarlo como `FROM alpine:3.22@sha256:…`.
   - Si con el endurecimiento Asterisk no arranca, probar qué capacidad mínima falta, agregarla y anotarlo en `reporte.md`.
3. Recrear el contenedor con `~/bin/carga-segura seg-asterisk-up -- docker compose -f infra/asterisk/docker-compose.asterisk.yml --env-file infra/asterisk/.env up -d --build` y correr la prueba de humo.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-asterisk-lab-r5 1 [--rojo] 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab-r5 1 '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`

Commit: `fix(telefonia): contenedor sin capacidades extra, no-new-privileges, init e imagen fijada por digest`.

## Tarea 2 — Cutover con IP anunciada y avisos de PJSIP

- `CUTOVER_GTD.md`:
  - agregar el paso de fijar `IP_ANUNCIADA` (la IP de la VLAN de voz que ve el SBC) y `local_net`;
  - decir que, si no se cambian, se pierde el audio;
  - agregar cómo comprobarlo: `pjsip show transport` y una llamada de prueba con audio en ambos sentidos.
- **Avisos de seguridad:**
  - revisar los avisos de Asterisk y PJSIP posteriores a 20.11.1, con la versión exacta instalada (`asterisk -V` y `apk info -v asterisk` en el contenedor);
  - fuentes: `https://www.asterisk.org/downloads/security-advisories/`, los GitHub Security Advisories de `asterisk/asterisk` y `pjsip/pjproject`, y `apk` para la versión disponible en Alpine 3.22;
  - anotar en `infra/asterisk/README.md` («Versiones y avisos») qué avisos aplican, si la versión de Alpine los corrige y qué se hizo.
  - Si hay una versión parcheada en el repositorio de Alpine 3.22, fijarla en el Dockerfile. Si no la hay, anotar el aviso, su severidad y por qué la exposición se limita a la tailnet. **No** inventar avisos: si no se puede consultar la fuente, decirlo.

Verificación: `verificar.sh seg-asterisk-lab-r5 2 'grep -q "IP_ANUNCIADA" infra/asterisk/CUTOVER_GTD.md && grep -q "local_net" infra/asterisk/CUTOVER_GTD.md && grep -qi "avisos" infra/asterisk/README.md'`

Commit: `docs(telefonia): cutover con IP anunciada y local_net, y avisos de Asterisk y PJSIP revisados`.

## Verificación final

- `verificar.sh seg-asterisk-lab-r5 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab-r5 final '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`
- `verificar.sh seg-asterisk-lab-r5 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Nunca `pkill`. El `.env` no va al repo y no se imprime. El contenedor debe quedar **arriba** al terminar: César lo está usando.

## Fuera de alcance

F1, F2 y F3, el troncal real, push, PR y merge.

## Crítica del plan

Endurecimiento y documentación de bajo riesgo; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
