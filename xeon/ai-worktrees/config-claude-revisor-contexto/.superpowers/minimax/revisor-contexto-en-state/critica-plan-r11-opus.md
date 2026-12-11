Contrasté el plan v11 con el código real y casi todo lo que cita existe tal como lo describe:

- `PROHIBIDO` en `claude-arquitecto.sh:632`.
- `git_seguro` en `:641-653`, que pasa `"$@"` al final.
- Las escrituras en el estado en `:1130-1135`.
- El prompt en `:1239-1247` y `ROL_REVISOR` en `:686`.
- Los tres sitios de la CLI en `proveedores.sh:74-80`, `:112-118` y `:523-529`.
- `copilot_context` en `:718-736`.
- `_copilot_redactar` en `:598-602`.
- Los helpers de los bats, `minimax-construye.sh:17` y `SKILL.md:45`.

`revisar` no escribe en `$REPO` ni en `$WORK` antes de `:1130`: `iniciar` (`comun.sh:135-145`) solo define variables. `verificar.sh:175` corre el comando con `bash -c` sin `set -e`, así que el `rc=$?` de los comandos de rojo funciona. Los bloques `rojo=1` no cuentan en `comprobar-entrega.sh:126`, así que la mutación de ra4 no rompe la compuerta.

No revisé de forma exhaustiva si algún otro script invoca `claude -p` fuera de `proveedores.sh`, porque esta sesión no tenía Grep. Quedan dos objeciones.

1. **La redacción de `status.txt` en `revisar` no tiene test: pasaría aunque se quitara `| _copilot_redactar`.**
   - En ra2 el único nombre con RUT (`rut_12.345.678-5.csv`) está sin rastrear, y esos nombres se omiten igual.
   - ra4 usa `a.txt` y ra2b prueba solo `copilot_context` con un `status.txt` escrito a mano.
   - La tubería `grep -v '^?? ' | _copilot_redactar` del paso 2 de la Tarea 2 queda sin cubrir.
   - **Corrección:** en ra2, antes de calcular `esperado`, agregar:
     `echo a > "$REPO/rut_9.876.543-2.txt"; git -C "$REPO" add rut_9.876.543-2.txt; git -C "$REPO" -c user.email=t@t -c user.name=t commit -qm rutfile; echo b >> "$REPO/rut_9.876.543-2.txt"`
   - Y después de `revisar`, agregar:
     `grep -qxF ' M rut_[RUT].txt' "$s/status.txt"; run -1 grep -qF '9.876.543-2' "$s/status.txt"`
   - El prefijo `_` se conserva por `(^|[^0-9])` en `proveedores.sh:586`. Esa línea queda en rojo si falta la redacción.
   - En la Tarea 1 el rojo de ra2 sigue igual, porque falla antes, al no existir `status.txt`.

2. **El humo no comprueba lo que el plan llama «defensa de raíz».**
   - El diagnóstico (`plan.md:12`) y el paso 2b (`plan.md:102`) dicen que `--tools "Read,Glob"` deja fuera las herramientas que no están en `PROHIBIDO`: `McpTaskCheck`, `ReportFindings`, `TaskCreate`/`TaskGet`/`TaskList`/`TaskUpdate`/`TaskOutput` y `TodoWrite`.
   - Pero el criterio del humo (`plan.md:120`) solo exige que `h` contenga `Read` y `Glob` y ninguna de las 24 de `PROHIBIDO`.
   - Si la CLI ignora `--tools`, o lo aplica solo a algunas herramientas, el humo pasa igual y la afirmación central queda sin verificar.
   - **Corrección:** el criterio pasa a ser `[ "$(sort -u <<<"$h" | paste -sd,)" = "Glob,Read" ]`, es decir, exactamente esas dos.
   - Si aparece cualquier otra, se escribe `bloqueo.md` con la lista `h` y la salida completa, sin quitar `--tools` ni tocar `PROHIBIDO`.
   - Si no hay evento `init` con `tools`, se mantiene la regla actual: queda pendiente en `$WORK/humo-cli.md`.

CRITICA: OBJECIONES
