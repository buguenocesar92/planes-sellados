## Revisión de `import-token-archivo-r3`, ronda 1

Revisé el diff contra el plan sellado y no encontré nada que corregir.

**Implementación (`data-py/src/hefesto_data/importer/token.py:20-49`)**
- La regla de las fuentes se cumple. `con_variable == con_archivo` devuelve `None`, así que con las dos variables definidas, o con ninguna, falla cerrado. Si solo está la variable y viene vacía, también devuelve `None`.
- Una ruta vacía o relativa da `None`.
- `os.open` abre con `O_RDONLY|O_NOFOLLOW|O_NONBLOCK|O_CLOEXEC`. Las cuatro llamadas (`open`, `fstat`, `read`, `close`) van por el módulo `os`, como exige el plan para que los tests puedan parchearlas.
- La comprobación de tipo y tamaño se hace con `fstat` sobre el descriptor, no sobre la ruta. Aplica la máscara `0o7137`, `S_ISREG` y `0 < size <= 4096`.
- Lee `MAX+1` bytes y rechaza si llegan más de 4096. El descriptor se cierra en un `finally`.
- Decodifica como ASCII, quita espacios en los bordes y exige que todo calce con `[!-~]+`.
- Captura `OSError`, `UnicodeDecodeError` y `ValueError`. No hay `logging`, `print` ni caché.

**Resto de los cambios**
- `api.py`: el docstring es el literal del plan, el import va después de `overlay`, y las líneas `:63-65` dan 503 `no_configurado` con el mismo mensaje sea cual sea la causa.
- `README.md`: la fila de `token.py` va justo después de la de `api.py`, y el bloque de la API coincide con el literal, con los mismos cortes de línea.
- `conftest.py` y `test_readme_importer.py`: solo se agregó lo que pedía el plan.

**Tests**
- El archivo de test coincide con el plan, salvo una diferencia: en `test_ni_el_token_ni_la_ruta_salen_en_respuestas_ni_logs`, `test_importer_token_archivo.py:518-519`, un comentario pasó a su propia línea.
- El motivo es real: la línea literal medía 105 caracteres y `ruff` rechaza todo lo que pase de 100 (E501). Así el paso de lint del plan no podía pasar. La verificación muestra primero el lint fallando con exit=1 y después en verde. La desviación está anotada en `reporte.md` y la lógica del test no cambió.

**Evidencia en `verificacion.txt`**
Comparé `verificacion.txt` con el diff y los resultados son coherentes con el código:
- **Rojo inicial:** salió con exit 2 por el `ImportError` de un módulo que todavía no existía.
- **Verde y verde con entorno hostil:** ambos con exit 0, sin `skipped`.
- **Mutaciones M1 a M10:** las diez quedaron en rojo, cada una por un `failed` del test nombrado y no por un error de colección. M9 hizo fallar 17 tests de la API por el 503; M8 dio `[401, 503, 401]`; M10 dejó ver el token en la salida capturada. Después, el verde se repitió idéntico.
- **Tarea final, pasos 1 a 8:** exit 0.
  - **Paso 1b:** salieron exactamente los 3 `SKIPPED` preexistentes.
  - **`mypy`:** `Success` en 51 archivos.
  - **Pest:** exit 0 con `--fail-on-skipped`, 5 aserciones y 4 warnings, no saltos.
  - **gitleaks:** sin hallazgos.
  - **`red-team-fuzzer`:** 0 hallazgos ALTO y 0 MEDIO.
  - **Detector de patrones:** `token.py` sin hallazgos; `api.py` con 2 BAJO, igual que la línea base, y no se siguen por la decisión del plan.
- **Commit:** hay uno solo, `eaee20c0`, con exactamente las seis rutas. El árbol de trabajo está limpio.

**Seguridad**
- Ni el token ni la ruta aparecen en respuestas, logs ni stdout/stderr, y hay un test que lo comprueba.
- No hay secretos en el código: los tokens de los tests son sintéticos y se escriben bajo `tmp_path`.
- No aplica SSRF ni IDOR: la ruta viene del entorno del servidor, nunca del cliente.
- No hay cambios fuera de alcance.

**Pendiente:** el «Final remoto» (`ci-github.sh`) no se corrió todavía. Lo corre el arquitecto después del push. Por ser zona sensible, la PR queda sin merge hasta que otra casa confirme, como dice el plan.

VEREDICTO: APROBADO
