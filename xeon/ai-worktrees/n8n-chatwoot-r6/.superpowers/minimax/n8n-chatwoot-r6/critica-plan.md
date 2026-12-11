No hay problemas de fondo. El cherry-pick no debería chocar: el `ci.yml` de develop (`.github/workflows/ci.yml:14-41`) es igual a la base de la PR. Lo que traen los workflows coincide con lo que los «Cambios exactos» de la Tarea 2 dan por hecho (`sin-respuesta.json:22,48,223-225,239,264`). Los parámetros de `Aggregate` y los comandos `\$json` funcionan bien pasados por el `bash -c` de `verificar.sh:175`. Aun así quedan dos huecos que el implementador no puede resolver sin criterio propio:

1. **Algunas salidas de las verificaciones no tienen instrucción.**
   - **Tarea 4:** solo dice qué hacer si «un escáner sale 1». Pero `red-team-fuzzer` sale con **2** cuando hay un error de uso o de ejecución (`/usr/local/bin/red-team-fuzzer:20`), y `universal-pattern-detector --with-semgrep` puede dar 2 si falta semgrep. Con un 2, el implementador no sabe si parar o seguir.
   - **Tarea 0:** el comando `test -z "$(git ls-files .superpowers)"` tampoco dice qué hacer si falla. Solo están cubiertos el primer verde, la autoría y el conteo.
   - **Corrección:**
     - En la Tarea 4, cambiar «o un escáner sale 1» por «o un escáner sale con cualquier código distinto de 0 (1 = hallazgo alto, 2 = error de ejecución, por ejemplo semgrep ausente)».
     - En la Tarea 0, cambiar «Si el chequeo de autoría o este fallan» por «Si el chequeo de `.superpowers`, el de autoría o este fallan». En ambos casos: `bloqueo.md` con la salida y PARAR.

2. **El README queda desactualizado en «Después de importar».** La línea `n8n/README.md:91-92` (README traído por la Tarea 0, visto en `~/ai-worktrees/n8n-chatwoot/n8n/README.md:91-92`) dice que «la primera corrida solo avisa lo que cae en la ventana y guarda el último valor de `Remove Duplicates`». Tras la Tarea 2 eso es falso para `sin-respuesta`, que ya no tiene ni ventana ni deduplicación. La Tarea 3 cierra con «Nada más cambia en el README», así que esa contradicción se entrega tal cual y ningún grep la detecta.
   - **Corrección:** agregar a la Tarea 3 otra edición, ubicada por su contenido (la línea que empieza con `3. Ejecutar a mano una vez`), que reemplace el ítem 3 completo por este literal (con su sangría de 3 espacios en la segunda línea):
     `3. Ejecutar a mano una vez: en `conversacion-nueva` la primera corrida solo avisa lo que cae en la ventana y guarda el último valor de`
     `   `Remove Duplicates`; `sin-respuesta` manda el resumen si ya hay conversaciones esperando. Activar.`
   - **Verificación:** añadir al grep de la Tarea 3 `&& grep -q \"manda el resumen si ya hay\" n8n/README.md`. Ajustar también «Nada más cambia en el README» para que incluya esta edición.

CRITICA: OBJECIONES
