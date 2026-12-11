Revisión completada contra el plan sellado (`ci-guardia-token-2`):

- **Tarea 1 (`tools/ci/probar-guardia-token.sh`)**: Recorre `ci.yml`, `generador.yml` e `integracion-nucleo.yml`, valida el conteo exacto por archivo (`2`, `1`, `1`) y el total (`4`) saliendo con código `2` si no coincide, extrae cada bloque `if … fi` verificando que la cantidad extraída coincida con el conteo, ejecuta los tres escenarios sobre cada bloque sin filtrar el token falso en la salida y conserva `set -uo pipefail` y `mktemp -d` con `trap`. Se registró primero el fallo esperado (`--rojo`, `exit=2`).
- **Tarea 2 (`.github/workflows/generador.yml` y `.github/workflows/integracion-nucleo.yml`)**: Se añadió el bloque exacto de guardia al final del paso «Instalar dependencias (push/manual confiable)» en ambos workflows con la indentación correcta, sin tocar otros pasos ni archivos fuera de alcance.
- **Tarea final y verificaciones**: `actionlint`, `probar-guardia-token.sh`, `shellcheck`, `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` registrados en `verificacion.txt` con salida `0`, y commits en español sin atribución a IA.

VEREDICTO: APROBADO
