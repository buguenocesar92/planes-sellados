Ronda 2: el único cambio que pedí en la ronda 1 está corregido. No encontré problemas nuevos.

**Ítem 1 de la ronda 1 (guardar el mapa tras cada escritura en `_pasar_a_revision`): corregido.**
- **Código:** en `ops_scrum_bridge.py:436-449` cada escritura en Plane guarda el mapa justo después, como pide el plan:
  - **Enlace:** se salta si el mapa ya tiene ese número de PR. Si no, enlaza, anota el PR en el mapa y lo guarda.
  - **Comentario:** se salta si el mapa ya lo marca como hecho. Si no, comenta, lo marca y guarda.
  - **Paso a In Review:** cambia el estado, lo anota y guarda.
- **Cierre del CVE:** `_cerrar_fusionados` (`ops_scrum_bridge.py:476-481`) sigue leyendo el PR guardado en el mapa con los mismos campos, así que sigue funcionando.
- **Test:** `test_cve_fallo_a_mitad_de_revision_no_duplica_enlace_ni_comentario` (`tests/test_ops_scrum_bridge_cve.py:153-175`) hace exactamente lo que pedí:
  - Hace que el paso a In Review falle una vez y recarga el mapa desde disco.
  - Comprueba que el ticket queda en In Review, con un solo enlace y un solo comentario del PR.
  - El falso de Plane (`tests/fake_plane.py:116-119`) registra cada comentario y enlace, así que el test mide de verdad si hay duplicados.
- **Verificaciones según MiniMax** (`verificacion.txt`), coherentes con el diff:
  - **Rojo antes del fix:** el test nuevo falla con `assert 2 == 1`, el enlace duplicado que describí en la ronda 1. Eso confirma que el test detecta el bug.
  - **Verde:** 27 tests del puente pasan y ruff queda limpio.
  - **Final:** 645 tests pasan (los 644 de antes más el nuevo), `ruff check .` sin errores, y `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos altos ni medios.
  - Hay un intento suelto marcado como tarea 7 que falló porque usó `python` en vez del intérprete del entorno virtual. Es ruido: la corrida correcta viene justo después.

**Alcance y seguridad:**
- El commit `34bb519` toca solo `ops_scrum_bridge.py` y su test. El mensaje está en español y no trae atribución a la IA.
- No agrega entradas nuevas ni secretos. El texto del comentario se sigue escapando como antes.

VEREDICTO: APROBADO
