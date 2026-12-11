# Plan compuerta-interrumpidos: una interrupción superada no bloquea la entrega

Worktree: `/home/cesar/ai-worktrees/config-claude-compuerta-interrumpidos`. Rama: `feature/compuerta-interrumpidos`,
sacada de `main`. Los tests de aceptación ya están commiteados (48dc69d).

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh:84-108`: el awk emite un registro `I` por cada
  `### VERIFICAR inicio` sin su `fin`, y el bucle bash agrega «Verificación interrumpida» por cada `I`, sin mirar si
  después aparece un bloque completo del mismo par (tarea, comando literal).
- Efecto: un constructor cortado por cuota (MiniMax 2056) deja una interrupción y el carril no puede pasar la revisión
  nunca; nadie puede editar `verificacion.txt` a mano.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un ajuste de la regla de un bucle.

## Reglas para el constructor

- Solo este worktree; solo se modifica `skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh`.
- Prohibido modificar `tests/comprobar-entrega.bats` (tests de aceptación ya commiteados) y cualquier otro test.
- Prohibido: docker en cualquier forma, inspeccionar procesos o contenedores ajenos, leer entorno o credenciales de
  otras sesiones, `.env`, editar `verificacion.txt` a mano, tocar `~/.config-claude`, push, `pkill -f`.
- Commit con `git commit --only -- <ruta>`, mensaje en español, sin atribución a IA.

## Tarea 1: interrupciones superadas

**Criterios de aceptación:**
1. Una interrupción del par (tarea, cmd) queda superada si MÁS ADELANTE en el archivo aparece un bloque completo
   (`inicio` + `fin` con exit) del MISMO par, cualquiera sea su `rojo`.
2. Si el último bloque del par sigue interrumpido, se rechaza como hoy («Verificación interrumpida»).
3. Si el bloque posterior es `rojo=0` con exit ≠ 0, sigue rechazando la regla existente (el último `rojo=0` del par
   decide); no se debilita.
4. Una interrupción del par A no la supera un bloque del par B (aunque sea la misma tarea).
5. Diseño sugerido: en el bucle bash, guardar cada `I` en un arreglo asociativo con clave `tarea\x1fcmd`; al leer un
   `C` del mismo par (sin mirar `rojo`) borrar esa clave; al terminar el bucle, reportar las claves que queden. El awk
   debe seguir siendo portable a mawk.

**Verificación:**
- Rojo (antes del cambio): `bash $S/verificar.sh compuerta-interrumpidos 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/comprobar-entrega.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh compuerta-interrumpidos 1 'bats skills/minimax-con-arquitecto-claude/tests/ && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/comprobar-entrega.sh'` sale 0.
- `bash $S/verificar.sh compuerta-interrumpidos final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh compuerta-interrumpidos final 'universal-pattern-detector --with-semgrep .'` salen 0.

## Fuera de alcance

- Cualquier otro cambio de la compuerta o del formato de `verificacion.txt`.

PLAN_LISTO
