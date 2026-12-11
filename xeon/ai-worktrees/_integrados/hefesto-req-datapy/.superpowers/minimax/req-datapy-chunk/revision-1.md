Revisé el diff y `verificacion.txt` contra el plan v2. No hay ítems de CAMBIOS.

**Tarea 1 (commit 05dc938)**
- `anonimizador.py:19` quedó como `_CORTE_ORACION = re.compile(r"(?<=[.!?] )|(?<=\n)")`. Es un espacio literal, tal como pide el plan, y el resto de `partir_en_oraciones` no cambió.
- El docstring de `partir_en_oraciones` nombra los cuatro puntos de corte y aclara que un tabulador no corta.
- `data-py/tests/test_requerimientos_trozos.py` coincide con el plan, incluido el cambio de la v2 en la prueba de humo. Las únicas diferencias son dos comentarios partidos en dos líneas para cumplir el largo máximo (E501), lo que el plan permite.
- El rojo previo quedó registrado: `test_un_tabulador_tras_el_punto_no_es_punto_de_corte` falla con `DID NOT RAISE`, como anticipa el plan.
- El verde final dio 224 passed y 3 skipped (el de humo y los dos de TSP), y pasaron `ruff check`, `ruff format --check` y `mypy`. Los intentos en rojo por E501 se corrigieron solo partiendo comentarios.
- Los tests prueban de verdad el comportamiento:
  - ningún trozo pasa de 500 caracteres ni deja un RUT o un nombre partido entre dos trozos;
  - el texto se reensambla igual, byte a byte;
  - una oración de más de 500 caracteres falla sin llamar al servicio y sin que el error incluya datos personales;
  - un tabulador ya no es punto de corte.

**Tarea 2 (humo)**
- El primer intento falló: el servicio real devuelve «norte» como `<DIRECCION_1>`. Lo que se cambió después fue el plan (v2, commit 2e323ee, de autoría de César) y el test se ajustó a esa v2 en 24a4aa2. Es lo que pide el plan, no un test retocado por su cuenta.
- La corrida final dio `1 passed, 5 deselected`, la salida esperada.

**Verificación final**
- Pasaron `uv lock --check`, ruff, mypy, bandit y pytest, y el humo dio `1 passed, 5 deselected`.
- `red-team-fuzzer` y `universal-pattern-detector` terminaron con 0 hallazgos. Son escáneres estáticos: no prueban que no haya vulnerabilidades.

**Seguridad y alcance**
- El token de los tests es falso y el del humo se lee del entorno. No hay URLs controladas por el cliente ni secretos en el código.
- No se tocó `humo.sh`, el adaptador Laravel ni el servicio anonimizador, y no hubo push.

Dos límites de esta revisión: no ejecuté nada yo mismo, así que los resultados de las verificaciones son los que registró MiniMax, contrastados con el diff. Y la ausencia del contenedor `req-datapy-chunk-humo` al terminar no aparece en la salida registrada; no la comprobé.

VEREDICTO: APROBADO
