# seg-tel-f5a-r4 — La guarda de humo lee los valores que Compose renderiza, no un parser propio

Worktree `/home/cesar/ai-worktrees/seg-tel-f5`, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico (Codex, segunda casa sobre `b930f9fe...HEAD`)

`infra/asterisk/tests/humo.sh:11-30` (`valor_efectivo`) imita a Compose y no logra la misma semántica. Codex reprodujo dos formas de saltarse la guarda:
- **Espacios alrededor del igual en `.env`:** con `TRANSCRIBIR_LAB = 1`, Compose renderiza `"1"` pero la guarda no lo ve. Lo mismo pasa con `TRANSCRIBIR_LAB=1 # habilitado`.
- **Variable exportada vacía:** con `ASTERISK_CONTENEDOR=''` exportado y `asterisk-f5` en `.env`, la guarda cree que usará `asterisk-f5`. Compose, en cambio, aplica `${ASTERISK_CONTENEDOR:-asterisk-1511}` y termina en `asterisk-1511`.

Los tests g1d y g1e (`infra.bats:188`) solo cubren asignaciones literales.

**Decisión del arquitecto:** no se imita el parser. La guarda le pregunta a **Compose** qué va a hacer, con `docker compose … config --format json`, que renderiza sin crear nada, y decide con esos valores. Así la semántica es la de Compose por construcción.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Se reemplaza un parser propio por la fuente de verdad (Substitute Algorithm).

## Tarea 1 — Guarda sobre el render de Compose

1. **Orden en `humo.sh`:**
   1. Calcular `DIR`.
   2. Generar `.env` si falta, igual que hoy, moviendo ese bloque **antes** de la guarda. Generar `.env` no levanta nada.
   3. Definir `COMPOSE=(…)`.
   4. **Guarda.**
   5. El resto del script, sin cambios.
2. **La guarda:**
   - Ejecuta `json="$("${COMPOSE[@]}" config --format json)"`. Si falla, sale con código distinto de 0 y el mensaje «FALLA no se pudo renderizar compose». Falla cerrada: sin render no hay humo.
   - Del JSON extrae, con `python3 -I -c` o con `jq` si ya se usa en el repo:
     - `name` (proyecto);
     - `container_name` del servicio de Asterisk (identificar el servicio por la clave real del YAML);
     - `environment.TRANSCRIBIR_LAB` de ese servicio.
   - **No** imprimir el JSON, porque puede traer valores de `.env`. Imprimir solo los tres valores extraídos si la guarda falla.
   - Si `TRANSCRIBIR_LAB` renderizado es `1`, aplicar las mismas dos reglas de hoy:
     - `container_name` no puede ser `asterisk-1511`;
     - `name` no puede ser `asterisk`.
   - `CONTENEDOR` pasa a ser el `container_name` renderizado, porque es el que usan `rx`, `logs` y el resto del script.
3. Borrar `valor_efectivo()`.

## Tests (`infra/asterisk/tests/infra.bats`)

Reemplazar g1, g1b, g1c, g1d y g1e por casos que ejecuten la guarda **real** contra Compose. Cada caso usa:
- una copia temporal de `infra/asterisk`, con el compose y el `humo.sh` reales, y su `.env` falso, sin secretos reales;
- un **envoltorio de `docker`** en el `PATH` que deja pasar `docker compose … config` al docker real y **falla con código 99 y el mensaje «docker invocado fuera de config»** ante cualquier otro subcomando.

Si no hay docker o `docker compose`, `skip` con su motivo. En este host sí hay.

Casos, todos con salida distinta de 0, el mensaje de la regla y **sin** «docker invocado fuera de config»:
- **g2a:** `.env` con `TRANSCRIBIR_LAB = 1` (espacios) y contenedor por defecto.
- **g2b:** `.env` con `TRANSCRIBIR_LAB=1 # habilitado`.
- **g2c:** `.env` con `ASTERISK_CONTENEDOR=asterisk-f5` y `TRANSCRIBIR_LAB=1`, más `ASTERISK_CONTENEDOR=''` exportado. Compose da `asterisk-1511`, así que tiene que fallar.
- **g2d:** `TRANSCRIBIR_LAB=1` exportado y `.env` sin `COMPOSE_PROJECT_NAME`, con `ASTERISK_CONTENEDOR=asterisk-f5`. El proyecto es `asterisk`, así que tiene que fallar por la regla del proyecto.
- **g2e (pasa la guarda):**
  - Variables: `TRANSCRIBIR_LAB=1`, `ASTERISK_CONTENEDOR=asterisk-f5` y `COMPOSE_PROJECT_NAME=asterisk-f5` exportadas.
  - Esperado: la guarda deja pasar y la primera invocación fuera de `config` es la que devuelve 99, con el mensaje «docker invocado fuera de config».
  - Así se prueba que la guarda no bloquea el caso legítimo.
- **g2f:** compose que no renderiza (un `.env` con una variable obligatoria faltante, o un YAML roto en la copia). Debe dar «FALLA no se pudo renderizar compose».

**Rojo primero:** registrar g2a y g2c en rojo **contra el `humo.sh` actual** antes de cambiarlo.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5a-r4 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `fix(asterisk): la guarda de humo decide con los valores que renderiza compose`.

## Verificación final

- `verificar.sh seg-tel-f5a-r4 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-f5a-r4 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5a-r4 final 'universal-pattern-detector --with-semgrep .'`

**Reglas de ejecución:**
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- **Nunca** levantar, recrear ni tocar `asterisk-1511` ni ningún contenedor: los tests solo usan `config`.

## Fuera de alcance

El resto de `humo.sh` después de la guarda, el compose, el dialplan, el puente, F5b, push, PR y merge.

## Crítica del plan

Responde a un hallazgo de Codex con una decisión del arquitecto. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma.

PLAN_LISTO
