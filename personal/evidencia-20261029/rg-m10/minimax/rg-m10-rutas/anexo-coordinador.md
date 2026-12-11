# Anexo del coordinador (ronda de continuación)

Decisión del arquitecto sobre `bloqueo.md`: **el hallazgo 2 se descarta**. Lo reproduje con git 2.43.0:
`LC_ALL=C git -c core.quotepath=true ls-files -o` sobre un directorio `café/` ilegible da
`warning: could not open directory 'café/': Permission denied`, sin comillas ni escapes octales.

Instrucciones:

1. **Tarea 2, reemplazada.** NO implementes `_desescapar_ruta_git` ni agregues `core.quotepath` a `CONFIG_GIT_FIJA`.
   Del diff sin commitear de `tests/test_detectores_fallos_silenciosos.py`:
   - conserva SOLO el test CLI de directorio ilegible con acentos (pasa sin cambios; queda como regresión);
   - borra los tests unitarios del decodificador.
   Commitea ese test solo: `git commit --only -- tests/test_detectores_fallos_silenciosos.py`
   con el mensaje «tests: regresión de directorio ilegible con acentos (git no cita la ruta en el warning)».
2. Haz la **Tarea 3** y la **Tarea 4** del plan tal como están escritas.
3. Al terminar, la suite completa (`python3 -m unittest discover -s tests`) debe quedar verde. Registra la salida en
   `verificacion.txt`. En `bloqueo.md`, agrega al final «Resuelto: hallazgo 2 descartado por el arquitecto».
