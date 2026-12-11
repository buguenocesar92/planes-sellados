Revisé el plan sellado contra el diff completo, el log de commits y `verificacion.txt`. Lo apruebo.

**Tarea 1 (umbrales por lenguaje, sin cambiar comportamiento)**
- `src/patron_oportuno/reglas.py:48-63` implementa `UMBRALES_POR_LENGUAJE`, el alias `tsx`→`typescript` y `umbrales_para()` tal como pide la especificación. `UMBRALES` no cambia en el diff.
- `evaluar()` (`reglas.py:110`) ahora usa `umbrales_para(extraccion.get("lenguaje"))`, y los umbrales explícitos siguen ganando.
- `flanco.py:19,105` cambia el import y calcula `limites` con el lenguaje de la medición, como pide el plan.
- `estado.py:19,160` agrega `umbrales_por_lenguaje` a la huella de `catalogo()`. En `tests/test_estado.py` solo cambia el valor esperado, que es la edición autorizada.
- `tests/test_umbrales_lenguaje.py` coincide literalmente con el plan. Los imports `json` y `Path` quedaron arriba y `FINAL` va después de `PHP_CALIBRADO`, como se indicó.
- El rojo falla por `ImportError` (salida 2) y el verde pasa (128 tests, salida 0).

**Tarea 2 (barrido reproducible)**
- `barrido.py` es idéntico al del plan.
- `final.txt` coincide línea por línea con la salida esperada:
  - El control de PHP reproduce los umbrales vigentes: 3, 2, 6, sin X2.
  - Python se adopta con 6, 1, 4 y X2.
  - TypeScript no se adopta: su sobreingeniería en prueba es 0.2.
- Los tests de `test_calibracion_lenguajes.py` regeneran los resultados y los comparan con los archivos guardados, incluida una escritura byte a byte. El barrido sigue reproducible después de la Tarea 3 porque `_hacer_predictor` pasa los umbrales completos como explícitos, así que el override de Python no lo afecta.

**Tarea 3 (adopción para Python)**
- El override de Python es exacto; PHP y TypeScript quedan en `{}`.
- Solo se regeneraron las mediciones de Python: exactitud 0.7833, sobreingeniería 2/40, Extract Method con tp 7, fp 3, fn 5. Fuera de las cifras, lo único que cambia en esos archivos es `metadatos.fecha`.
- `comparar_lenguajes.py` partió el texto en dos literales que Python concatena; el resultado es el mismo texto pedido. `comparacion-lenguajes.md` está regenerado.
- Las cifras de referencia de los tests coinciden con el plan.
- El rojo da 3 fallos esperados. El verde pasa (187 tests) junto con `git diff --exit-code` sobre las mediciones de PHP, TypeScript y la línea base.

**Desviación justificada (`README.md:144`)**
MiniMax agregó una frase al final de la viñeta del plan: «Las cifras por lenguaje están en `docs/medicion/comparacion-lenguajes.md`.» Sin ella, `tests/test_readme_licencia.py:17` fallaba, un test que el plan no contempló. El texto del plan quedó literal y no se debilitó ningún test. `verificacion.txt` muestra primero ese fallo y después la suite en verde, así que la evidencia es consistente. Es una corrección mínima y dentro del alcance.

**Verificación final**
- Suite completa: 929 tests pasan, salida 0.
- `ruff`: limpio.
- `red-team-fuzzer`: 0 hallazgos altos y 0 medios.
- `universal-pattern-detector`: 0 altos, 0 medios y 13 bajos, todos sobre el tamaño de archivos que ya existían.

**Seguridad y alcance**
- No hay entrada externa nueva, rutas de red, secretos ni inyección. El barrido lee el corpus con `leer_fuente`.
- No se tocó nada fuera de alcance: ni los umbrales de PHP, ni las mediciones de PHP y TypeScript, ni `revision._crecio`, ni `__version__`.

VEREDICTO: APROBADO
