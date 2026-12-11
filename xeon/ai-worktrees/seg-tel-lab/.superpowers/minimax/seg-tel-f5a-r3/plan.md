# seg-tel-f5a-r3 — Hallazgos de Codex (segunda casa) sobre F5a-r2

Worktree `/home/cesar/ai-worktrees/seg-tel-f5`, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico (Codex, `b930f9fe...HEAD`)

1. **La guarda de humo se puede saltar con `.env`.**
   - `infra/asterisk/tests/humo.sh:7-18` mira solo el entorno exportado (`TRANSCRIBIR_LAB`, `ASTERISK_CONTENEDOR`, `COMPOSE_PROJECT_NAME`).
   - Compose lee después `--env-file "$DIR/.env"` (línea 21). Con `TRANSCRIBIR_LAB=1` puesto solo en `.env`, la guarda no se dispara y se recrea `asterisk-1511` con transcripción.
   - El test g1 (`infra.bats:115`) solo prueba variables inyectadas con `env`.
2. **Un horario con mtime futuro queda abierto.**
   - `infra/asterisk/scripts/transcripcion-activa.sh:15` solo exige `ahora - mtime <= máximo`, así que una edad negativa (reloj atrasado o timestamp futuro) mantiene `transcribir:true`.
   - Además, el README presenta `HORARIO_MAX_EDAD_S` como ajustable, pero Compose no se la pasa al contenedor.
3. **La receta del laboratorio aislado quedó rota con la IP fija.**
   - `infra/asterisk/README.md:54` y el comentario de `humo.sh` cambian `LAB_SUBNET=172.29.16.0/24`, pero no `ASTERISK_LAB_IP`.
   - Compose renderiza `172.29.15.2`, que cae fuera de esa subred.
   - El test a5b (`infra.bats:146`) solo busca cadenas: no renderiza.
4. **Los topes aceptan infinito.** `infra/transcripcion-1511/puente/configuracion.py:17` (`_positivo`) acepta `inf` en `PUENTE_MAX_SEGUNDOS` y `PUENTE_INACTIVIDAD_S`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son validaciones y tests.

## Tarea 1 — La guarda de humo considera el valor efectivo, incluido `.env`

1. En `humo.sh`, **antes** de la guarda, calcular el valor efectivo de cada variable con la misma precedencia que Compose: primero el entorno exportado y, si falta, `.env`.
   - Para `TRANSCRIBIR_LAB`, `ASTERISK_CONTENEDOR` y `COMPOSE_PROJECT_NAME`, leer `.env` con un parser mínimo: `grep -E '^NOMBRE=' "$DIR/.env" | tail -n1 | cut -d= -f2-`, sin comillas.
   - **Nunca** hacer `source` de `.env` ni imprimir otras claves.
   - Mover el cálculo de `DIR` arriba de la guarda.
2. Si `.env` no existe todavía (lo genera el script más abajo), solo cuenta el entorno.
3. **Tests en `infra.bats`:**
   - **g1b:** con un `.env` temporal que trae `TRANSCRIBIR_LAB=1` y sin variables exportadas, `humo.sh` sale con código distinto de 0 y el mensaje «exige una instancia propia» **antes** de llamar a docker.
     - Usar el mecanismo de los tests existentes para apuntar `DIR` a un directorio temporal, o una copia del script en un tmpdir con un `.env` falso.
     - Poner un `docker` falso en el `PATH` que falle si se lo llama.
   - **g1c:** lo mismo con `COMPOSE_PROJECT_NAME=asterisk` en `.env` y `TRANSCRIBIR_LAB=1` exportado.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5a-r3 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(asterisk): la guarda de humo lee también .env, como Compose`.

## Tarea 2 — El horario futuro cierra, y la edad máxima llega al contenedor

1. En `transcripcion-activa.sh`, la transcripción está activa **solo si** `0 <= ahora - mtime <= máximo`. Una edad negativa cierra (fail-closed) y escribe a stderr «horario con fecha futura: transcripción cerrada».
2. En `docker-compose.asterisk.yml`, pasar `HORARIO_MAX_EDAD_S: ${HORARIO_MAX_EDAD_S:-<valor por defecto actual del script>}` al servicio que corre el script. Leer el valor por defecto en el propio script.
3. **Tests en `infra.bats`:**
   - **d10g:** un horario con `transcribir:true` y mtime **futuro** (`touch -d '+1 hour'`) da «cerrado».
   - **d10h:** `docker compose … config` renderiza `HORARIO_MAX_EDAD_S`.
     - Usar el mismo modo de render que ya usen los tests de compose.
     - Si los tests no renderizan Compose, comprobar la clave en el YAML con `yq` o `grep` y anotarlo en `reporte.md`.

Verificación: `verificar.sh seg-tel-f5a-r3 2 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(asterisk): un horario con fecha futura cierra la transcripción; la edad máxima se configura en compose`.

## Tarea 3 — La receta del laboratorio aislado vuelve a ser válida

1. En `README.md:54` y en el comentario de `humo.sh`, agregar `ASTERISK_LAB_IP=172.29.16.2` a la receta junto a `LAB_SUBNET=172.29.16.0/24`.
2. **Test a5c:** renderizar Compose con esas variables y comprobar que la IP de `asterisk` está dentro de `LAB_SUBNET`.
   - Comando: `docker compose -f infra/asterisk/docker-compose.asterisk.yml --env-file <tmp .env mínimo> config`, con las variables de la receta.
   - Comprobar la IP fija y que la subred empieza por `172.29.16.`.
   - Si renderizar exige secretos, usar un `.env` temporal con valores ficticios no secretos.
   - Si no hay docker disponible en el entorno de bats, `skip` con su motivo. En ese caso, comprobar la coherencia con un test que extraiga **ambos** valores de la receta del README y verifique que la IP pertenece a la subred.

Verificación: `verificar.sh seg-tel-f5a-r3 3 [--rojo] 'bats infra/asterisk/tests'`

Commit: `docs(asterisk): la receta del laboratorio aislado fija también ASTERISK_LAB_IP, con test que renderiza`.

## Tarea 4 — Los topes rechazan valores no finitos

1. En `configuracion.py`, `_positivo` rechaza con `ValueError` los valores no finitos (`math.isfinite`), además de los ≤ 0.
2. **Tests pytest:** `inf`, `-inf`, `nan`, `0`, `-1` y `abc` en `PUENTE_MAX_SEGUNDOS` y en `PUENTE_INACTIVIDAD_S` dan error de configuración. `1.5` se acepta.

Verificación: `verificar.sh seg-tel-f5a-r3 4 [--rojo] '~/bin/carga-segura seg-tel5-pytest -- docker run --rm -v /home/cesar/ai-worktrees/seg-tel-f5:/repo -w /repo/infra/transcripcion-1511 python:3.12.15-slim-bookworm sh -c "pip install -q -r requirements-dev.txt && pytest -q"'`. Si la imagen exacta difiere, usar la misma que figura en `seg-tel-f5a-r2/verificacion.txt`, idéntica.

Commit: `fix(transcripcion): los topes del puente rechazan infinito y NaN`.

## Verificación final

- `verificar.sh seg-tel-f5a-r3 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-f5a-r3 final '<pytest de la Tarea 4, idéntico>'`
- `verificar.sh seg-tel-f5a-r3 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5a-r3 final 'universal-pattern-detector --with-semgrep .'`

Reglas de ejecución:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- No levantar ni tocar los contenedores de Asterisk en marcha (`asterisk-1511`): los tests usan dobles.

## Fuera de alcance

F5b, la app Laravel, F1-F3, WebRTC, push, PR y merge.

## Crítica del plan

Responde a hallazgos de Codex. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma.

PLAN_LISTO
