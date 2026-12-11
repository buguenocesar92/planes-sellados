## Revisión de vivo-con-main (ronda 1)

La integración cumple el plan. Los tres conflictos quedaron resueltos como se pedía y la evidencia de `verificacion.txt` cuadra con el código.

**Tarea 1: resolución del merge**
- **`despachador.sh`:**
  - `repartir_vuelta` (`despachador.sh:931-964`) declara `ult=-1` como global junto a `slots_servidos=0`, sin `local`, y asigna `ult=$i` justo después de `slots_servidos=$(( slots_servidos + 1 ))` (línea 958).
  - El comentario de cabecera dice lo que pide el plan (líneas 926-927).
  - Se conservan `repartir_vuelta`, `restante` y `demanda_publicar` (líneas 1290-1297).
  - El comentario de main sobre el «ULTIMO LANZADO» va encima de la rotación `ROTACION_OFFSET + ult + 1` (líneas 1298-1305).
  - No quedan marcadores de conflicto en las zonas que leí.
- **`release-main.sh`:** quedó la versión de main.
  - El head se lee antes de los checks (línea 49), el sha se valida con `^[0-9a-f]{40}$` (línea 59), existe `gate_head_intacto` (línea 62) y la URL del PR se filtra con `grep -E` (línea 36).
  - Comparé a mano cada número del `INDICE DE COMPROBACIONES` (línea 2) con el archivo y todos coinciden.
- **`tests/test-release-main-checks.bats`:** los 9 tests están y pasan (35/35 en la verificación de la Tarea 1, A4 incluido).
- **Commit de merge:** el mensaje es exactamente el del plan, sin atribución a la IA.

**Tarea 2: suite y escáneres**
- **`bats tests/`:** 437 tests y 5 `not ok` (45, 180, 181, 182 y 190). Son justo los 5 rojos de línea base que admite el plan, sin ninguno más.
- **`tests/test-despachador.sh`:** exit 0.
- **`shellcheck`:** el comando del plan sale con 1, pero solo por dos avisos SC1091 de nivel *info* (sources de `config.sh` y `gate-8a51.sh` que ya estaban así). Con `shellcheck -x` sale 0. El plan no fijaba qué salida esperar, así que no lo cuento como incumplimiento.
- **`red-team-fuzzer` y `universal-pattern-detector`:** 0 hallazgos. Ojo: `universal-pattern-detector` analizó 0 archivos (no lee shell), así que su verde no aporta nada.

**Fuera de alcance:** `config.sh` conserva `CI_SLOTS` en 4 y `CI_MEM_RESERVA_GB` en 2. En el código no aparece `CARGA_MAX_*`. Ni push ni PR.

**Seguridad:** no hay inyección, secretos ni endurecimiento perdido. `release-main.sh` mantiene el bloqueo por defecto (fail-closed) y la fusión atada al head que se verificó.

**Lo que no pude comprobar:** leí los tres archivos resueltos y `config.sh`, no las 11311 líneas del diff. No tuve cómo grepearlo ni correr `git`. Por eso no confirmé dos cosas:
- que los archivos que trajo el merge automático (`instalar-host.sh`, `host/lanzar-vm`, `.gitignore`) llegaran sin ediciones a mano;
- que la versión HEAD del test no tuviera algún `@test` extra.

Los tests de esos archivos pasan.

**Dos avisos que no bloquean**, porque el plan prescribía esta resolución:
1. **La rotación queda mal cuando hay archivo de prioridad.** En `despachador.sh:1269-1270`, `ult` es un índice del `ORDEN` ya reordenado por `prioridad_ordenar`. Pero `ROTACION_OFFSET` se aplica en `orden_servicio`, sobre `REPOS_OK` antes de ese reorden. Sin archivo de prioridad da igual, porque el orden no cambia. Con uno activo, `offset + ult + 1` deja de apuntar al repo siguiente al último lanzado. Conviene un plan aparte que guarde el nombre del repo en vez del índice, con un test A4 que lleve prioridad.
2. **Un comentario quedó viejo.** En `despachador.sh:1260-1261` todavía dice que «la ventana de la vuelta avanza por los slots servidos», lo que contradice la rotación nueva.

VEREDICTO: APROBADO
