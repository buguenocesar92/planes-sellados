revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T05:50:34-03:00 contexto: git archive HEAD b8d216e + .superpowers/minimax/carga-segura-prioridad/plan.md
---
Revisión de [plan.md](file:///home/cesar/.cache/agy1.NQXqdu/.superpowers/minimax/carga-segura-prioridad/plan.md) contra [carga-segura](file:///home/cesar/.cache/agy1.NQXqdu/bin/carga-segura), [instalar.sh](file:///home/cesar/.cache/agy1.NQXqdu/bin/instalar.sh), [test-carga-segura-uso.sh](file:///home/cesar/.cache/agy1.NQXqdu/bin/tests/test-carga-segura-uso.sh) y [test-copilot-worker-entidad.sh](file:///home/cesar/.cache/agy1.NQXqdu/bin/tests/test-copilot-worker-entidad.sh): todas las referencias `archivo:línea` coinciden con `HEAD`, los 20 casos de aceptación (`p1`–`p18`, `p2b`, `p2c`) y los comandos de verificación de ambas tareas son consistentes entre sí, las dependencias entre Tarea 1 y Tarea 2 están bien encadenadas y los riesgos de seguridad (inyección aritmética con `LC_ALL=C` + `[[ =~ ]]`, symlinks/FIFOs con `! -L`/`-f`/`mv -f -T`, propiedad `-O` y `umask 077`, TOCTOU en `stat`/`head`, saneamiento de log, PID 0 y PID reciclado en `espera=`) están cubiertos.

### FONDO

Ninguna.

### FORMA

1. **Contradicción menor en `p14` sobre qué casos invocan `carga-segura`** — [plan.md](file:///home/cesar/.cache/agy1.NQXqdu/.superpowers/minimax/carga-segura-prioridad/plan.md#L68) vs. [plan.md](file:///home/cesar/.cache/agy1.NQXqdu/.superpowers/minimax/carga-segura-prioridad/plan.md#L72) y [plan.md](file:///home/cesar/.cache/agy1.NQXqdu/.superpowers/minimax/carga-segura-prioridad/plan.md#L109).
   - `p14` dice *"Es el único caso que invoca `carga-segura`, y no corre ningún trabajo"*, pero `p18` también la invoca (como ya refleja la línea 109).
   - **Arreglo:** cambiar esa frase en la línea 68 a *"Junto con p18, son los únicos casos que invocan `carga-segura`, y no corre ningún trabajo"*.

2. **Indentación forzada de `  espera=` fuera de bloque** — [plan.md](file:///home/cesar/.cache/agy1.NQXqdu/.superpowers/minimax/carga-segura-prioridad/plan.md#L62) y [plan.md](file:///home/cesar/.cache/agy1.NQXqdu/.superpowers/minimax/carga-segura-prioridad/plan.md#L90).
   - En [carga-segura](file:///home/cesar/.cache/agy1.NQXqdu/bin/carga-segura#L185-L186), `done` y las sentencias siguientes están en columna 0; tanto `p7` (`grep -nxF` de `  espera=`) como Tarea 2 exigen dos espacios iniciales a nivel superior. Aunque ambos coinciden y no rompe la verificación, es frágil si alguien formatea el bloque.
   - **Arreglo:** alinear `p7` y Tarea 2 a `espera=` en columna 0 (o usar `grep -nE '^[[:space:]]*espera=$'` en `p7`).

CRITICA: OK
--- rc=0
