**Revisión de `carga-segura-cupo-2`, ronda 1: sin ítems de CAMBIOS**

Contrasté el plan sellado con `diff.patch`, los archivos reales y `verificacion.txt`; no ejecuté nada.

**Tarea 1 (`carga-segura/carga-segura`)**
- **Contrato 1 cumplido.** `carga-segura:16` es exactamente `PATH_LLAMADOR="$PATH"; export PATH=/usr/bin:/bin`, primera línea ejecutable tras `set -uo pipefail` y antes de `nombre="$1"`. El trabajo se lanza con `env PATH="$PATH_LLAMADOR"` tanto en la llamada anidada (`:118`) como tras `nice -n 15` (`:197`).
- **Contrato 2 cumplido.** `:91-93` recorta solo los bordes y exige `^[0-9]+$`. Con `1 2` cae a 3 sin aviso de techo; con `  2 ` da 2.
- **Contrato 3 cumplido.** `:143-144` devuelve falso si cualquiera de los dos `realpath` sale vacío. El plan no pedía test para esto y no lo tiene.
- **Tests.** Los 5 están añadidos tal cual al final de `carga-segura.bats`, y prueban comportamiento: el del `grep` falso y el de `.max` fallaban en rojo por `status` distinto de 75, no por un error de arranque.

**Tarea 2 (`carga-segura/instalar.sh`)**
- **Contrato cumplido.** `:29-33` exige exactamente una apertura, exactamente un cierre y apertura antes que cierre. Sale con 1 y el mensaje pedido antes del `mktemp`, del respaldo y del `mv`.
- **`INSTALAR_ORIGEN`** está en `:16` con el valor por defecto correcto.
- **Tests.** Los 2 están añadidos tal cual; el rojo fue porque la copia truncada se instalaba con salida 0, que es la razón correcta.

**Verificación (`verificacion.txt`)**
- Están todos los comandos del plan con la salida esperada: rojos con `exit=1`, `1..28`, `1..7` y `1..35` sin `not ok`, los dos `shellcheck` con `exit=0`, y `red-team-fuzzer` con 0 ALTO.
- Los números de línea de los fallos en rojo coinciden con el diff (191, 205, 212 y 59, 69).
- Hay una corrida verde intermedia de la tarea 1 con `exit=1`: el test 26 falló por un comentario al final de la línea del PATH. Se corrigió y se repitió en verde; el archivo final está bien.
- `universal-pattern-detector` reporta "0 archivos analizados" porque no analiza shell. No es un fallo, pero tampoco cuenta como evidencia.

**Alcance y seguridad**
- El diff solo toca los 4 archivos del plan más `verificacion.txt`. Los tests anteriores y `ayudante.bash` no cambiaron.
- No hay secretos ni atribución a IA en los 3 commits.

**Observaciones no bloqueantes (fuera de los contratos de este plan)**
1. **`carga-segura/carga-segura:1,16` — el atajo por entorno sigue abierto por otra vía.** Fijar el PATH no cubre funciones exportadas (`export -f grep`, que llega como `BASH_FUNC_grep%%`) ni `BASH_ENV`: una función `grep`, `awk` o `getent` heredada gana a la búsqueda por PATH. Además el shebang `#!/usr/bin/env bash` resuelve `bash` con el PATH del que llama. Cierre para un plan futuro: shebang `#!/bin/bash -p` (modo privilegiado, no importa funciones ni lee `BASH_ENV`) o rutas absolutas en las decisiones.
2. **`carga-segura/instalar.sh:37` — el `sed` es más laxo que la comprobación.** La comprobación ancla los marcadores con `$` y el `sed` no. Una línea `# >>> SOLO-TEST algo` después del cierre pasaría la comprobación y el `sed` borraría hasta el final. Corrección barata: anclar también el `sed` con `$`.
3. **`carga-segura/carga-segura:118,197` — `env` interpreta un primer argumento con `=`.** Un comando cuya ruta contenga `=` (por ejemplo `/tmp/a=b/x`) se tomaría como asignación de variable. Es un caso de borde, no una regresión práctica.

VEREDICTO: APROBADO
