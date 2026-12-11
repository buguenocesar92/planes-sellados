# Plan: rotacion-ultimo-servido (dev-45)

Repo: buguenocesar92/ci-xeon (instancia PERSONAL del CI del Xeon). Rama `bugfix/dev45-rotacion-ultimo-servido` desde `origin/main` (este repo no tiene develop: el tronco es `main`).

## Diagnóstico

Síntoma medido en el journal de `ci-xeon-despachador-personal.service`, 2026-11-30 14:03–14:29: el slot 5 (único slot libre) dio 4 turnos consecutivos a `calify-fit-api` mientras `hefesto-laravel-mfa`, `hefesto-laravel-acceso` y `hefesto-laravel-ui` tenían jobs en cola.

Causa, en `despachador.sh`:

- `despachador.sh:619-627` `orden_servicio` rota la lista completa `REPOS_OK` por `ROTACION_OFFSET`. `ORDEN` (`despachador.sh:1034`) contiene TODOS los repos, también los de demanda 0.
- `despachador.sh:1051-1072` reparte los slots en rondas recorriendo `ORDEN` y saltando los repos con `DEMANDA[i] == 0` (`despachador.sh:1055`).
- `despachador.sh:1073-1078` avanza la ventana con `ROTACION_OFFSET = (ROTACION_OFFSET + slots_servidos) % n`. El comentario de 1073-1074 dice que la vuelta siguiente debe empezar «por el repo siguiente al ultimo servido», pero el código avanza **una posición por slot servido**, no hasta pasar el repo servido. Con 1 slot libre y k repos sin demanda delante del primer repo con demanda, ese repo queda primero de la fila k+1 vueltas seguidas.

Ejemplo: ORDEN = q1..q6, sólo q4 y q6 con demanda, 1 slot. Vuelta 1 (offset 0): sirve q4 (índice 3 en ORDEN), offset → 1. Vuelta 2: ORDEN = q2 q3 q4 q5 q6 q1 → sirve q4 otra vez (y así hasta offset 4).

Arreglo mínimo: recordar en el bucle de reparto el índice en `ORDEN` del último repo lanzado (`ult`) y, si `slots_servidos > 0`, fijar `ROTACION_OFFSET = (ROTACION_OFFSET + ult + 1) % n`. Como `ORDEN[i] = REPOS_OK[(off + i) % n]`, la vuelta siguiente empieza exactamente en el repo que sigue al último servido. Nada más cambia: ni el número de slots, ni el préstamo, ni la prioridad del release, ni `orden_servicio`.

Verificado por el arquitecto antes de sellar (sobre una copia de origin/main en el scratchpad): el test A4 de abajo falla con el código actual (la segunda VM va a q4, no a q6) y pasa, junto con los 10 tests existentes del archivo, con el arreglo descrito.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es la corrección de una aritmética de índice (3 líneas en un bucle existente); un arreglo de causa no es un patrón y no hay 3 casos ni acoplamiento probado que lo justifiquen.

## Tarea 1: test rojo A4

Archivo: `tests/test-reparto-slots.bats` (único archivo de esta tarea).

1. En el bloque de comentario de la cabecera (líneas 15-26, lista «Lo que se comprueba aqui»), agregar después de la línea de `A3`:
   `#   A4: con 1 slot, la vuelta siguiente empieza tras el ultimo repo servido`
   `#       (repos sin demanda delante no lo repiten).`
2. Agregar este test EXACTO al final de la sección `# --- A: ...` (después del test `A3b`, antes de `# --- B: ...`):

```bash
@test "A4: con 1 slot y repos sin demanda delante, la vuelta siguiente sigue tras el ultimo servido" {
  # MEDIDO 2026-11-30 14:03-14:29 (instancia personal): el slot 5 dio 4 turnos
  # seguidos a calify-fit-api mientras otros repos con demanda esperaban. El
  # offset avanzaba por slots_servidos (1), no hasta pasar el repo servido: con
  # k repos sin demanda delante del primero con demanda, ese repo se servia
  # k+1 veces seguidas.
  spec_repo q4 "404 push feature/x develop 3"
  spec_repo q6 "606 push feature/x develop 3"
  # Vueltas multiples sin el modo seco (como A2): en seco el estado, y con el el
  # offset de rotacion, vive en un directorio temporal que no pasa de una
  # corrida a otra; aqui el limpiador suelta el slot entre vueltas.
  correr "q1 q2 q3 q4 q5 q6" 1 8 0 0
  mapfile -t l < <(vm_de "$LOG")
  [ "${#l[@]}" -ge 2 ]
  [ "$(printf '%s\n' "${l[@]:0:2}" | awk '{print $2}' | tr '\n' ' ')" = "q4 q6 " ]
}
```

Verificación (debe FALLAR con el código actual; registrar con `--rojo`):

```bash
bash $S/verificar.sh rotacion-ultimo-servido 1 --rojo 'bats -f A4 tests/test-reparto-slots.bats'
```

Salida esperada: `not ok 1 A4: ...` con la aserción `"q4 q6 "` fallida; `verificar.sh` sale 0 (rojo confirmado).

Commit: `git commit --only -- tests/test-reparto-slots.bats -m "test(despachador): la rotacion repite el repo servido con repos sin demanda delante"`.

Criterios de aceptación: el test está tal cual arriba; no se modifica ningún otro test; falla por la aserción de orden, no por error de sintaxis.

## Tarea 2: arreglo en despachador.sh

Archivo: `despachador.sh` (único archivo de esta tarea).

Cambios exactos, en el bloque de reparto (hoy líneas 1051-1078):

1. Inmediatamente después de `  slots_servidos=0` agregar `  ult=-1   # indice en ORDEN del ultimo repo lanzado en la vuelta`.
2. Dentro del bucle, inmediatamente después de `      slots_servidos=$(( slots_servidos + 1 ))` agregar `      ult=$i`.
3. Reemplazar `    ROTACION_OFFSET=$(( (ROTACION_OFFSET + slots_servidos) % ${#ORDEN[@]} ))` por `    ROTACION_OFFSET=$(( (ROTACION_OFFSET + ult + 1) % ${#ORDEN[@]} ))`.
4. Actualizar el comentario de encima (hoy 1073-1074) para que diga que la vuelta siguiente empieza por el repo siguiente al ULTIMO LANZADO (ORDEN[ult]), no avanzando una posicion por slot: con repos sin demanda delante, avanzar por slots_servidos repetia el mismo repo (medido 2026-11-30, calify-fit-api 4 turnos seguidos en el slot 5).
5. Actualizar el comentario de cabecera de `ROTACION_OFFSET` (hoy líneas 599-602: «la ventana rota ENTRE vueltas (el offset avanza por los slots servidos)») para que diga que el offset avanza hasta el repo siguiente al último servido.

La condición `if (( ${#ORDEN[@]} > 0 && slots_servidos > 0 ))` se conserva (con `slots_servidos > 0`, `ult >= 0`). No tocar `orden_servicio`, `slot_libre`, `lanzar`, préstamo ni prioridad.

Verificación:

```bash
bash $S/verificar.sh rotacion-ultimo-servido 2 'bats tests/test-reparto-slots.bats'
bash $S/verificar.sh rotacion-ultimo-servido 2 'bash -n despachador.sh'
bash $S/verificar.sh rotacion-ultimo-servido final 'bats tests/test-aislamiento.bats tests/test-alerta-lanzamiento.bats tests/test-colgada.bats tests/test-cuota.bats tests/test-dueno-despachador.bats tests/test-entidad-despachador.bats tests/test-instalar-personal.bats tests/test-prestamo-despachador.bats tests/test-reparto-slots.bats tests/test-runners.bats tests/test-slot-reserva.bats tests/test-visibilidad-cache.bats'
bash $S/verificar.sh rotacion-ultimo-servido final 'red-team-fuzzer .'
bash $S/verificar.sh rotacion-ultimo-servido final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `test-reparto-slots.bats` 11/11 `ok`; `bash -n` sin salida, código 0; la suite de los 12 bats que citan `despachador.sh` en verde (si alguno ya fallaba en origin/main antes del cambio, documentarlo en `verificacion.txt` con la salida de ese mismo test sobre `origin/main`, sin tocarlo); escáneres con salida 0.

Commit: `git commit --only -- despachador.sh -m "fix(despachador): la rotacion avanza hasta el repo siguiente al ultimo servido"` (mensaje con el porqué en el cuerpo, en español; sin atribución a IA ni Co-Authored-By).

Criterios de aceptación: diff de `despachador.sh` limitado a las 3 líneas de código y los 2 comentarios descritos; A4 verde; A1, A2, A2b, A3, A3b, B*, Q1 siguen verdes.

## Fuera de alcance

- La instancia municipal `/home/cesar/Dev/scripts/ci-xeon` (mismo defecto en su `despachador.sh`): va en otro PR, en otro momento.
- Reiniciar servicios (`ci-xeon-despachador-personal.service` o el municipal), desplegar, hacer push o PR: lo hace el arquitecto después de la revisión.
- Cambiar el número de slots, `CARGA_MAX_TRABAJOS`, la lógica de préstamo, la prioridad del release o `orden_servicio`.
- Editar los scripts de la skill `minimax-con-arquitecto-claude`, el plan o las revisiones.
- Leer `.env`, `personal.env` o cualquier secreto.

PLAN_LISTO
