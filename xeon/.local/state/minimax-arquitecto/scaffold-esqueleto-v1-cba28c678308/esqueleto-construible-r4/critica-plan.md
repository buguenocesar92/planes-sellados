## Crítica del plan `esqueleto-construible-r4`

Contrasté el plan con `comprobar-entrega.sh`, `verificar.sh`, `minimax-construye.sh`, `claude-arquitecto.sh` (`:732` y `:1140`), `.gitignore:54`, `ayudas.php` y la evidencia del r3. Lo central está bien:

- **La compuerta.** La regla 4 solo exige verde de `## Tarea 1|2|3`, y las secciones `###` del Anexo no cuentan (`comprobar-entrega.sh:154-158`). La regla 5 toma el último bloque del detector, que aquí es el paso 6 de la Tarea final.
- **La sección de patrones** está bien ubicada para `comprobar-patrones.sh`.
- **La base de revisión.** `base.txt` solo la reescribe `sellar`.
- **`reporte.md`** queda ignorado por git, así que no rompe el `git status --porcelain` de la Tarea 1.
- **Los comandos internos** son idénticos a los del r3 que salieron 0 (`r3/verificacion.txt:15-49`, `:73-91`, `:294-330`, `:408-424`).
- **Sin fuga de secretos.** El motivo de la sonda pasa por `resumenSinCredenciales` (`ayudas.php:238`) y `COMPOSER_AUTH` no se imprime en ningún comando.

Quedan tres objeciones:

1. **`$S` no está definido para un constructor que copia literal (plan:89, 102-148).** Cada invocación es `bash $S/verificar.sh …`. La «lista cerrada» (plan:89) prohíbe ejecutar cualquier cosa que no sea el Paso 0 o esas invocaciones, así que un `S=…` o `export S=…` previo queda fuera de lo permitido. Si el Bash del constructor no conserva variables entre llamadas, `$S` llega vacío: la orden se convierte en `bash /verificar.sh`, sale con 127 y, por la regla de plan:92, se escribe `bloqueo.md` y `revisar` sale con 1 (`claude-arquitecto.sh:1132-1135`). Hay dos correcciones posibles; prefiero la primera:
   - reemplazar `$S/verificar.sh` por `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` en todas las invocaciones;
   - o agregar a «Reglas para el constructor»: «Antes de cada invocación, en la misma orden: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;`».

   Cualquiera de las dos deja intacta la clave de la compuerta, porque `verificar.sh` registra solo el comando interno (`cmd=`).

2. **La evidencia del CI no queda atada al HEAD que se revisa (Tarea final, paso 7).** El paso 7 compara HEAD con `origin/fix/esqueleto-construible`, pero no con `9b3650c5…`. Solo la Tarea 1, paso 1 lo fija, horas antes. Si otra sesión empuja un commit a la rama y este worktree avanza entre medio, el paso 7 pasa igual y `ci-github.sh` registra el verde de un commit distinto del que se revisa. Corrección: el comando interno del paso 7 debe ser exactamente `test "$(git rev-parse HEAD)" = 9b3650c5528714dc70efbcc0d861d2ea408aefb8 && git fetch origin fix/esqueleto-construible && test "$(git rev-parse HEAD)" = "$(git rev-parse origin/fix/esqueleto-construible)"`, y medirlo antes de sellar como los demás.

3. **El revisor no tiene dónde verificar que los rojos existieron (Diagnóstico, plan:38-40).** El r4 no corre ningún rojo, y Copilot, que revisa primero, solo recibe la evidencia del r4. La frase «Los rojos ya quedaron registrados en el r3» no dice dónde, y un revisor puede pedir CAMBIOS por TDD sin rojo. Corrección: agregar en el Diagnóstico las referencias exactas a `.superpowers/minimax/esqueleto-construible-r3/verificacion.txt`:
   - Tarea 1, rojo de `composer audit`: `:1-14`, exit 1;
   - Tarea 2, rojo de «qué Composer lo juzgó»: `:50-72`, exit 2;
   - Tarea 3, rojo de PHPStan: `:92-121`, exit 1;
   - Tarea 3, rojo de los tests de la sonda: `:122-293`, exit 2, 9 fallos;
   - el bloque 3b que falló y motiva este r4: `:400-407`, «unrecognized arguments»;
   - el CI 14/14 verde sobre `9b3650c`: `:408-424`.

   Agregar también que el r4 no los repite porque hoy saldrían 0.

CRITICA: OBJECIONES
