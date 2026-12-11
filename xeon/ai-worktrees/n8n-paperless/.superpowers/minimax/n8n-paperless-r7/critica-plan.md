Contrasté el plan con `n8n/workflows/*.json`, `n8n/README.md`, `.github/workflows/ci.yml`, `compose.yaml` y `verificar.sh`.

Lo que dice el plan y se cumple en el código:
- Los cinco tests que hoy fallan son exactamente los que el plan nombra.
- La sangría del paso de checkout es la que el plan cita (`ci.yml:16-17`).
- `PAPERLESS_TASK_WORKERS: "1"` está en `compose.yaml:49`.
- Las líneas del README que nombra (`:18`, `:31`, `:64`, `:75-78`, `:89-91`) son las correctas.
- `added` no está en la lista blanca de campos, así que el nodo `Preparar aviso` hace falta.

Objeciones:

1. **La 3.ª verificación de la Tarea 2 falla aunque el código esté bien.** Es la del plan en `plan.md:590`, que comprueba `Preparar aviso`.
   - `verificar.sh` ejecuta el comando con `bash -c "$comando"` (`verificar.sh:175`).
   - Dentro de ese comando, el programa de `python3 -c "…"` va entre comillas dobles, así que bash cambia `$json` por una cadena vacía antes de que Python lo lea.
   - Python termina comparando con `{"id": "={{ .id }}", "added_at": "={{ .added }}"}`, y la aserción falla con el JSON correcto.
   - El constructor tiene orden de escribir `bloqueo.md` y parar, o puede acabar "arreglando" el JSON para que pase.
   - **Corrección:** en ese comando, cambiar `\"={{ $json.id }}\"` por `\"={{ \$json.id }}\"` y `\"={{ $json.added }}\"` por `\"={{ \$json.added }}\"`. En bash, `\$` dentro de comillas dobles llega como `$` literal.

2. **La segunda verificación de la Tarea 1 no prueba lo que dice.** Es la de `plan.md:515`.
   - Solo cuenta que haya cinco `not ok`. Un rojo por otros cinco motivos también pasaría.
   - Aun así, el plan dice que "confirma que el rojo es por los 5 motivos medidos" (`:517`).
   - **Corrección:** reemplazarla por un comando que compruebe también los nombres:
     ```
     bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh n8n-paperless-r7 1 'bash -c "out=\$(node --test --test-reporter=tap n8n/test/workflows.test.mjs 2>&1); test \$(printf \"%s\n\" \"\$out\" | grep -c \"^not ok\") -eq 5 && test \$(printf \"%s\n\" \"\$out\" | grep -cE \"^not ok [0-9]+ - ((documento-nuevo|sin-clasificar)\.json: (forma importable|correos minimizados)|README: retención obligatoria)\") -eq 5"'
     ```

3. **El bloque que se pega en el README (Tarea 2, paso 3) corta la lista.** Afecta al texto literal de `plan.md:545-556`.
   - Un bloque de código pegado al margen izquierdo, en medio de una viñeta, cierra la lista en Markdown.
   - La línea siguiente, "  y la opción se vuelve a apagar…", queda como un párrafo suelto, fuera de la viñeta.
   - Los tests siguen pasando, porque el grep `^EXECUTIONS_DATA_MAX_AGE=168` exige que no haya sangría. El problema es solo de lectura para el cliente.
   - **Corrección:** mover "y la opción se vuelve a apagar al terminar." al final de la frase anterior, antes del bloque, y dejar la URL de la doc en una línea propia después del bloque, sin sangría.

4. **Un paso de la Tarea 2 queda en condicional.** El paso 3 (`plan.md:573`) dice "La tabla de nodos agrega `n8n-nodes-base.set` si no estaba".
   - Ya está, en `README.md:43`, con typeVersion `3.4`.
   - Un constructor que sigue el plan al pie de la letra podría duplicar la fila.
   - **Corrección:** cambiar el texto por "La tabla de nodos no cambia (`n8n-nodes-base.set` 3.4 ya está en `README.md:43`)".

CRITICA: OBJECIONES
