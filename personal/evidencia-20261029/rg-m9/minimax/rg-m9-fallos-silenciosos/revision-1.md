No hay ningún ítem [REPETIDO]: esta es la ronda 1. El código y los tests coinciden con el plan. El único problema está en `verificacion.txt`.

**Lo revisado contra el plan, sin cambios que pedir:**

- **Tarea 1:** el archivo de tests es el texto del plan. La mutación sobre una copia hizo fallar los 3 tests, por los motivos que el plan anticipaba: el mock de los unitarios y el exit 0 en la CLI.
- **Tarea 2:** `cargar_catalogo` es idéntico en los dos detectores, con su prefijo propio en cada uno. Docstrings y encabezados están actualizados.
- **Tarea 3:**
  - `import errno` está en ambos detectores. El bloque `_ERRNO_POR_TEXTO`, `RE_DIR_ILEGIBLE_GIT`, `_motivo_dir_ilegible` y `_dirs_ilegibles_git` es idéntico en los dos.
  - `os.walk` lleva `onerror` y `is_file()` va protegido con `try/except OSError`.
  - En el principal se leen los dos `ls-files --others`. El secundario declara usando `top_dir` (`pattern-detector.py:1363-1365`).
- **Tarea 4:** `_no_analizado` agrupa por archivo igual en ambos. `_fallos_semgrep` y `_ruta_semgrep` son el texto del plan. `--max-target-bytes={MAX_BYTES}` va en `cmd`, y el exit 2 por un error de nivel `error` sigue en su lugar.
- **Tarea 5:** el texto final del principal y del secundario es el del plan. `_reporte_conveniencia` recibe `n_sin_analizar`, y la decisión de no cambiar el exit está documentada en los encabezados y en el comentario de `NO_ANALIZADOS`.
- **Conteo de la suite:** pasa de 269 a 290 tests. Los 21 nuevos son 3+5+4+7+2, todo OK y skipped=1 igual que en la línea base. Para cada tarea quedó registrado el rojo esperado y después el verde.
- **Alcance, seguridad y commits:**
  - No se tocó nada fuera de las rutas permitidas y `api-exports/` quedó intacto.
  - No hay inyección: todos los `subprocess` reciben listas de argumentos, sin shell. Tampoco hay secretos en el código.
  - Hay un commit por tarea, con mensajes en español y sin atribución a IA.
- **Barridos finales:** el `red-team-fuzzer` salió con exit 1 por 8 ALTO. Son placeholders `AKIA…` en `strix-guard/tests/*.bats`, que no forman parte de este diff. El plan pide reportar el exit tal cual, así que no es un fallo.

**CAMBIOS**

1. **`.superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt:520-548` (sección "== H2 git"):** faltan las dos líneas `exit=$?`, una del principal y otra del secundario. El comando del plan las imprime. Sin ellas no se puede comprobar el criterio de aceptación de H2: "Exit 0 en todos; nunca 2 ni traceback". El log de construcción dice que salieron con exit 0, pero el archivo no lo muestra.

   La salida tampoco es la cruda del plan, en dos lugares:
   - En H1 (líneas 495-498) aparece un resumen reformateado `{'ALTO': 0, ...} [...]` en vez del JSON y el stderr completos.
   - En H2 falta el comienzo de cada JSON, y los barridos (desde la línea 574) traen solo la cola de la salida.

   **Corrección esperada:** volver a correr, sin filtrar ni recortar, los bloques H1 y H2 (sin git y con git) del paso 2 de la Tarea final, exactamente como están escritos en el plan, con `2>&1 | tee -a $V`. En H2 git deben quedar visibles `exit=0` después del principal y `exit=0` después del secundario. Después se commitea el `verificacion.txt` actualizado con `git commit --only -m "..." -- .superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt`. Si algún exit no es 0, se corrige el código correspondiente.

VEREDICTO: CAMBIOS
