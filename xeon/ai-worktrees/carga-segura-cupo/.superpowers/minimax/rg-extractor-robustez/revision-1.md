## Revisión ronda 1: rg-extractor-robustez

Comparé el diff desde `f1cf612` con el plan, tarea por tarea. También contrasté `verificacion.txt` con el código y con los tests que muestra el diff, porque la salida la produjo MiniMax.

**Código.** Lo que MiniMax escribió en `extract-refactoring-guru.py` coincide con el plan en todas las tareas:
- **Rutas:** las rutas por defecto salen de `Path.home()`, `ruta_versionado()` y `ruta_copia_config()` leen la variable de entorno al llamarse, y ya no queda ningún `/home/cesar` en el archivo.
- **Escritura atómica:** `_escribir_atomico` escribe en un temporal del mismo directorio, hace fsync y chmod, renombra con `os.replace` y, ante cualquier `BaseException`, borra el temporal y relanza. La usan la salida, el versionado, la copia de config y la caché.
- **Validación antes de escribir:** `problemas_del_catalogo` es pura y exige exactamente los slugs de `PATRONES` y `SMELLS`. `main` valida antes de escribir, `servir_snapshot` valida el snapshot y `publicar` sale con 3 si falla la publicación.
- **Caché y contenido:** `paginas_faltantes` reemplaza a `_tiene_cache`, que ya no existe. `problemas_de_contenido` detecta campos vacíos y placeholders.
- **HTML y meta:** el HTML descargado se valida antes de cachearse, y `meta` declara `live` y `origen_html`.
- **Índice del sitio:** `slugs_del_indice` y `avisar_indice` solo avisan; no cambian el código de salida ni `meta`.

**Tests.** Son los del plan. Los tests de proceso aíslan las constantes del módulo apuntándolas a archivos temporales que fallan el test si se escriben, y los de subproceso aíslan HOME, `RG_CATALOGO_VERSIONADO` y `RG_COPIA_CONFIG`. El test que no probaba nada (`test_el_extractor_tolera_el_fallo_de_la_copia_de_config`) se borró y lo reemplazan los tests de código 3. Los umbrales 20/15 pasaron a ser conjuntos exactos, y las ramas de reverse-api se prueban con un `uvx` falso.

**Verificación.** `verificacion.txt` coincide con lo esperado:
- Cada tarea tiene su fase en rojo con los fallos que anticipaba el plan, y después la fase en verde.
- El número de tests de la suite completa crece así: 115 → 121 → 123 → 128 → 130 → 134 → 137 → 143, siempre `OK (skipped=1)`.
- El sha256 del catálogo versionado es el mismo al final de cada tarea: `546b8cf4…`.
- Con la caché real, el catálogo publicado se reproduce exactamente: `Ran 1 test OK`.
- `--dry-run-check` sobre el catálogo versionado sale con `exit=0`, y los dos `grep` (el de `/home/cesar` y el de `_tiene_cache`) salen con `exit=1`, es decir, sin coincidencias.
- Al cierre, `git status` solo muestra `.superpowers/`.

**Alcance.** Hay 9 commits, uno por tarea, con los mensajes del plan. Solo se tocaron los cuatro archivos permitidos; ni `api-exports/` ni el detector cambiaron.

**Seguridad.** No encontré inyección, SSRF ni secretos en el código nuevo. Los 8 hallazgos ALTO de `red-team-fuzzer` están en `strix-guard/tests/*.bats`, que pertenece a otro frente; como pide el plan, solo los menciono. El detector reportó 9 hallazgos BAJO sobre `extract-refactoring-guru.py` (archivo grande, funciones largas y complejas); quedaron registrados y no bloquean.

No encontré problemas que exijan cambios.

VEREDICTO: APROBADO
