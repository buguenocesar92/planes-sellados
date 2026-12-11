Revisé el plan contra el código. No encontré ninguna objeción que bloquee la construcción.

**Lo que comprobé y es correcto:**
- **Firma** (`scripts/respaldo_firma.py`): las constantes están en `:51-52`, los cuatro `os.chmod(..., PERMISO_TEMPORAL)` en `:132`, `:151`, `:153` y `:155`, y el `os.fchmod` en `:230`. El recuento de cambios (13 líneas añadidas y 1 quitada) cuadra con el diff descrito. El script solo importa la biblioteca estándar (`:30-39`) y `respaldo_contrato` se importa recién cuando hay un error (`:71-75`). Por eso el rojo, que copia solo `respaldo_firma.py` a una carpeta temporal, sí puede importar el módulo.
- **Test 4** (`tests/firma_permisos.bats:106-115`): está en el árbol, aparece una sola vez y usa el `${base}` de `setup()` (`:23`). Mira el modo real del archivo, no el texto del script. El rojo exige `1..1` y una línea de fallo exacta, así que un error de import o de sintaxis no cuenta como rojo válido.
- **`verificar.sh`**: corre el comando con `bash -c` sin `set -e` (`verificar.sh:175`). Por eso `rc=$?` sí guarda el código del ensayo en la Tarea 0, y `[ "$rc" -ne 3 ]` funciona como compuerta. Las tareas `0` y `final` pasan su validación (`:103`).
- **Ensayo** (`scripts/ensayo_respaldo.sh`): sale con 3 si el daemon de Docker no responde (`:39`) o faltan las imágenes (`:40-43`). Sin `RESPALDO_FIRMA_LLAVE` y con un `HOME` temporal usa la clave de prueba (`:70-84`). El `trap limpiar EXIT` (`:56`) también corre con `SIGINT`, que es lo que usa `timeout -s INT`. El defecto de `redes_kernel` (`:129-130`) es real y el paso 2b lo cubre de verdad.
- **CI** (`.github/workflows/ci.yml`): `:51-52` corre `bats tests/` y `:64` tiene `trivy-action@0.28.0`. La verificación de la Tarea 2 usa `set -o pipefail`, así que el `exit 1` dentro del `while` de la tubería sí hace fallar el comando.
- **`.gitignore:18-19,29`**: ignora `__pycache__/` y `.superpowers/`, así que el paso final 7 (árbol limpio) no falla por artefactos de Python ni por la evidencia del flujo.
- **Seguridad**: no hay SSRF, IDOR ni inyección. El cliente no elige ningún host, el ensayo nunca usa la clave del operador y la etiqueta mutable de Trivy se compara con un SHA anotado antes del push.

**Observaciones que no bloquean (no hace falta tocar el plan):**
- `## Docker permitido` anota el digest de `postgres:15-alpine` y `busybox:1.37.0`, pero ningún paso lo comprueba. Si se quiere cerrar eso, se puede añadir al paso 2 de la Tarea 0 un `docker image inspect --format '{{.Id}}'` que compare con `sha256:4d19eae3…` y `sha256:a7dbc319…`. El riesgo es bajo: quien puede volver a etiquetar imágenes locales ya tiene un acceso equivalente a root.
- La regla de «fallan igual» compara la «última línea». Sería más claro decir que es la última línea antes de `ENSAYO_RC=`. En la práctica es esa misma, porque la limpieza del `trap` manda su salida a `/dev/null`.

CRITICA: SIN_OBJECIONES
