# seg-tel-f5a-r5 — `up` usa lo que validó la guarda, y a1/a3 prueban el cierre iniciado por el servidor

Worktree `/home/cesar/ai-worktrees/seg-tel-f5`, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico (Codex, segunda casa sobre `b930f9fe...HEAD`)

1. **TOCTOU en el humo.**
   - `infra/asterisk/tests/humo.sh` valida el render de `config --format json` (línea ~23).
   - Después, `"${COMPOSE[@]}" up -d --build asterisk-1511` (línea ~67) **vuelve a leer** `.env` y el entorno.
   - Si cambian entre las dos lecturas, se valida una instancia aislada y luego se recrea `asterisk-1511`.
2. **a1 y a3 no prueban el cierre.**
   - En `infra/transcripcion-1511/tests/test_servidor.py:186-199`, `conversar()` hace `write_eof()` de inmediato. Una implementación que solo registre el límite y siga atendiendo también pasaría.
   - a1 tampoco comprueba que el transcriptor nunca recibió la trama rechazada.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. La Tarea 1 congela un valor ya calculado (se reutiliza el render validado en vez de recalcularlo) y la Tarea 2 endurece dos tests con un helper; ninguna introduce una estructura nueva ni variación de comportamiento que un patrón ordene.

## Tarea 1 — El `up` corre sobre el render validado

1. En `humo.sh`, después de la guarda, escribir el JSON renderizado ya validado en un archivo temporal privado:
   - `umask 077; RENDER="$(mktemp)"`, con `trap 'rm -f "$RENDER"' EXIT`;
   - el archivo contiene el JSON del render de la guarda, no uno nuevo.
2. Todas las llamadas posteriores de Compose usan **ese archivo y el proyecto validado**: `COMPOSE=(docker compose -p "$PROYECTO" -f "$RENDER")`.
   - Sin `--env-file`.
   - Sin volver a leer `docker-compose.asterisk.yml` ni `.env`.
   - Comprobar con un render de prueba que `build.context` quede absoluto en el JSON. Compose lo renderiza absoluto; si no fuera así, anotarlo en `reporte.md` y resolverlo con `--project-directory "$DIR"`.
3. **El perfil:** hoy, con transcripción, se exporta `COMPOSE_PROFILES=transcripcion` después de la guarda (línea ~48). Ahora el perfil se fija **antes** del render de la guarda, para que el JSON validado ya incluya los servicios del perfil.
   - Si `TRANSCRIBIR_LAB` del render sale `1` y el perfil no estaba activo en ese render, volver a renderizar **una sola vez** con el perfil.
   - Validar de nuevo sobre **ese** segundo JSON, que es el que se congela.
4. El JSON nunca se imprime.

**Tests (`infra/asterisk/tests/infra.bats`):**
- **g3a (TOCTOU):**
  - Caso legítimo, el de g2e: `TRANSCRIBIR_LAB=1`, `asterisk-f5` y proyecto `asterisk-f5`.
  - El envoltorio de `docker`:
    - en la **primera** llamada a `config` deja pasar al docker real;
    - acto seguido reescribe el `.env` de la copia temporal con `ASTERISK_CONTENEDOR=asterisk-1511` y `COMPOSE_PROJECT_NAME=asterisk`;
    - ante el `up`, falla con 99 e imprime los argumentos recibidos.
  - Esperado:
    - el `up` llega con `-p asterisk-f5` y `-f <tmp>`, sin `--env-file` ni el YAML original;
    - el archivo pasado por `-f`, que el envoltorio copia antes de salir, tiene `container_name` `asterisk-f5`.
- **g3b:** el archivo temporal tiene permisos `600` y se borra al salir.
- **g2a–g2f siguen verdes.**

Rojo primero: g3a contra el `humo.sh` actual.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5a-r5 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(asterisk): el humo levanta compose con el render ya validado (sin releer .env)`.

## Tarea 2 — a1 y a3 prueban el cierre iniciado por el servidor

1. **Nuevo helper `conversar_abierta(cfg, handler, enviar, espera=5)`:**
   - escribe `enviar`, hace `drain` y **no** llama a `write_eof()`;
   - después espera `lector.read()` con `asyncio.wait_for(..., timeout=espera)`;
   - devuelve `True` si el servidor cerró (EOF o `ConnectionResetError`) y `False` si venció el timeout.

   El `conversar` existente queda para los demás tests.
2. **a1:**
   - Usar `conversar_abierta` y exigir `True` (el servidor cerró).
   - El `handler` de httpx cuenta las peticiones y guarda los cuerpos. Asertar que **ninguna** petición al transcriptor contiene el marcador, o que el contador es 0 si la trama rechazada es la única de audio.
   - Mantener las aserciones de log.
3. **a3:** con `conversar_abierta`, exigir `True` dentro de un timeout acotado: la duración configurada del test más un margen. Usar la configuración baja que ya use el test.
4. **Mutación (rojo):**
   - comentar en el working tree el `return` o `close` que corta la conexión en el servidor, en ambos límites;
   - registrar el rojo con `verificar.sh … 2 --rojo '<pytest>'`;
   - revertir con `git checkout -- <archivo del servidor>`;
   - registrar el verde.

   El cambio temporal **no** se commitea.

Verificación: `verificar.sh seg-tel-f5a-r5 2 [--rojo] '~/bin/carga-segura seg-tel5-pytest -- docker run --rm -v /home/cesar/ai-worktrees/seg-tel-f5:/repo -w /repo/infra/transcripcion-1511 python:3.12.15-slim-bookworm sh -c "pip install -q -r requirements-dev.txt && pytest -q"'`. Si la imagen exacta difiere, usar la que figura en `seg-tel-f5a-r3/verificacion.txt`, idéntica.

Commit: `test(transcripcion): a1 y a3 exigen que el puente cierre la conexión y que la trama rechazada no llegue al transcriptor`.

## Verificación final

- `verificar.sh seg-tel-f5a-r5 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-f5a-r5 final '<pytest de la Tarea 2, idéntico>'`
- `verificar.sh seg-tel-f5a-r5 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5a-r5 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- **Nunca** levantar ni tocar `asterisk-1511` ni ningún contenedor: los tests solo usan `config` y envoltorios.

## Fuera de alcance

El dialplan, el compose, la lógica del puente (salvo la mutación temporal), F5b, push, PR y merge.

## Crítica del plan

Responde a hallazgos de Codex. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma.

PLAN_LISTO
