La revisión de `dte-d0-r4` queda aprobada: el código cumple el plan y la evidencia coincide con lo que corrió el constructor (Codex, por la excepción del 4-dic). No ejecuté comandos y no pude comparar `redactor_test.php` y `Redactor.php` contra `484a4b7e` con git (solo tengo lectura). Los revisé leyéndolos.

**Contra el plan**
- **Historia:** hay un solo commit, `c1aba1a3`, encima de `8eb0f18b`. Toca solo `tools/dte-spike/**` y `.github/workflows/dte-spike-d0.yml`, sin atribución a IA. El tercer verde y la tercera final lo confirman.
- **Pasos 2 a 5 del test:** `tools/dte-spike/tests/redactor_test.php:13-26`, `:45`, `:51` y `:52-61` son el texto exacto del plan. La key se arma con `bin2hex(random_bytes(16))` y el PEM con base64 en líneas de 64 y BEGIN/END. Las aserciones afirman que se borra entero, también con saltos CRLF, y ninguna se relajó. Ya no queda ningún literal con forma de secreto.
- **Redactor:** `tools/dte-spike/Redactor.php:42-43` coincide con lo que describe el diagnóstico. No hizo falta tocarlo.
- **Archivos que debían quedar iguales:** `spike.php`, `spike_test.php`, `folio_test.php` y el workflow son idénticos a `484a4b7e` (`git diff --quiet` salió con 0).
- **gitleaks:** el rango no publicado y los dos `gitleaks dir` (uno por ruta, como corrige r4) dan «no leaks found».
- **Variables del hook:** en `construccion.log` no hay ningún `_OMITIR`, `--no-verify`, `SKIP_` ni `hooksPath` ejecutado. Solo aparecen dentro del texto del plan que el constructor imprimió. El constructor no cambió código ni hizo commits.
- **Rojo:** quedó registrado con `exit=1` en `verificacion.txt:52`. El resumen del constructor dice «Rojo: exit 0», pero se refiere a la salida de `verificar.sh`. Manda la marca, y es la correcta.

**Observaciones que no bloquean**
- **Escáneres:** `red-team-fuzzer` marcó un hallazgo alto y uno medio.
  - El alto, en `spike_test.php:28`, es `proc_open` con los argumentos en arreglo, sin shell: es un falso positivo.
  - El medio, en `spike.php:153`, es una key inválida a propósito para el caso 401/403.
  - Ese archivo es idéntico al aprobado en `dte-d0`. La cuarta final da 0 solo porque los dos escáneres van unidos con `;`.
- **Pint en el CI:** el repo no tiene `pint.json`, así que el CI aplica el preset laravel también a `tools/`. Las líneas que el plan mandó conservar en `redactor_test.php` no siguen ese estilo (`:7-11`: llaves en la misma línea, `if` de una línea; `:35-36`: `try`/`catch` de una línea). Si `pint --test` falla en el PR en borrador, la causa es esa herencia, no este cambio.
- **Aviso en la limpieza del test:** `redactor_test.php:129` deja un `PHP Warning: unlink(...sub): Is a directory`, porque el glob incluye el subdirectorio. Viene de la versión aprobada y no afecta el resultado.

VEREDICTO: APROBADO
