## Crítica del plan `cms-webhook-dedup-contenido-r3`

Contrasté el plan con el código real y la mayoría de sus afirmaciones se sostienen:

- **Nombres de los tests.** Los seis prefijos que la Tarea CI busca en el log de CI existen tal cual: `tests/Feature/HeadlessRebuildWebhookTest.php:292,306,329,358,371` y `tests/Generador/FrontendAstroReactTest.php:207`. `function webhookV2(` aparece una sola vez (`HeadlessRebuildWebhookTest.php:277`).
- **CI.** El job se llama «Pint + Pest» (`.github/workflows/ci.yml:108`) y corre Pest sin `--compact` (`ci.yml:279`). `tests/Pest.php:18-20` extiende `TestCase` también a `Generador`.
- **Encabezados de `docs/HEADLESS-API-OPENAPI.md`.** No tiene encabezados `#` repetidos (líneas 1, 10, 30, 74, 85 y 98; el bloque de código empieza con ```` ``` ````), así que la comprobación de duplicados no da un falso rojo.
- **Archivos auxiliares.** `bloqueo.md` y `verificacion.txt` quedan fuera de git porque `.gitignore:54` ignora `.superpowers/`.
- **`verificar.sh`.** Corre el comando con `bash -c` desde la raíz del repo y la posición de `--rojo` es la correcta (`verificar.sh:88-100,112,175`). Así, los escapes `\\|` y `\$` de la comprobación de ancestro vacío y de las comprobaciones de unión terminan como el plan espera.
- **`git merge-file`.** El orden de los argumentos (actual, base, otro) y el uso de archivos temporales son correctos.

### Objeciones

1. **`$S` no está definido en los comandos que el plan llama «tal cual, completos»** (`plan.md:80`, y los comandos de las líneas 84-126 y 131-140). Todos empiezan con `export PATH=…; env -C … bash "$S/verificar.sh" …`, pero ninguno define `S`. Solo los de la Tarea CI lo hacen (`plan.md:149-150`). Cada llamada de Bash del constructor es un shell nuevo, y un implementador literal ejecutará `bash "/verificar.sh"`. Eso sale con 127 sin escribir nada en `verificacion.txt`: el rojo del paso 1 y todos los verdes quedarían sin registrar. Además, en el paso 2 una comprobación que «sale ≠ 0» por esta causa dispararía `merge --abort` y PARAR sin motivo real.
   **Corrección:** anteponer en cada comando de la Tarea 1 y de la Tarea final, igual que en la Tarea CI:
   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; export PATH="$HOME/.local/bin:$HOME/bin:$HOME/.cargo/bin:$PATH"; env -C /home/cesar/ai-worktrees/hefesto-cms-firma-dedup-r2 bash "$S/verificar.sh" …`
   Y cambiar la nota de `plan.md:80` a: «cada comando ya trae `S=` y se pega sin modificar».

### Lo que no pude verificar

- **Los hooks del repo.** No pude listar `.githooks/` porque el hook de entorno bloquea el glob con `.*`. Queda sin confirmar si hay un `pre-commit` que reformatee durante el commit del merge (paso 4). El plan ya cubre el caso con `merge --abort` y `bloqueo.md`.
- **Las opciones `--base` de los escáneres.** No encontré los binarios `red-team-fuzzer` ni `universal-pattern-detector` en `~/.local/bin` ni en `~/bin`. No sé si aceptan `--base`, así que no lo objeto sin evidencia.

CRITICA: OBJECIONES
