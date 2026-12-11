Revisé el diff contra cada tarea del plan y contrasté `verificacion.txt` con el código y los tests reales. **No encontré nada que bloquee: queda aprobado.**

**Criterios de aceptación**

- **Tarea 1, `estado.py`:**
  - `LENGUAJES` y `PATRON_ABIERTO` están como pide el plan.
  - `registrar` valida `lenguaje` y `reglas` antes del `mkdir`.
  - `abrir_invocacion` crea la marca con `O_CREAT|O_EXCL|O_NOFOLLOW` y permisos `0o600`, después de validar el vocabulario.
  - `cerrar_invocacion` nunca lanza.
  - El refactor a `_anexar` mantiene la misma escritura `O_APPEND`, línea por línea.
- **Tarea 2, `diagnostico.py`:**
  - Las constantes, `MOTIVOS_PRESUPUESTO`, el saneo de `lenguaje` y `reglas` (de 1 a 3 reglas del vocabulario), `leer_abiertos` (patrón, sesión, `lstat` y `S_ISREG`, edad de 60 s o más) y `por_modo` están completos.
  - La suma de `por_regla` cuadra con `avisos_mostrados`, y `DESCONOCIDA` aparece solo cuando es mayor que 0.
  - `informe_modos` acepta `ahora`, y `podar` limpia `abiertos/` sin crear el directorio.
  - `cli.py` no cambió.
- **Tarea 3, `hook.py`:**
  - `componer` devuelve 4 valores.
  - `lenguaje` va en todos los eventos, incluido `error_interno`.
  - La marca se abre después del chequeo de extensión y antes de `modo_invalido`, y se borra en el `finally` que cubre todos los `return` y el `except`.
  - Los imports van por nombre, así que `monkeypatch` funciona.
- **Tarea 4:**
  - `PRESUPUESTO_TOTAL = 3.5`, y `segundos_desde_arranque` toma los campos tras el último `)` y devuelve 0.0 ante cualquier error.
  - Los cortes `extraccion` y `guardado` usan comparación estricta.
  - El corte frío registra `motivo="linea_base"` y `duracion_ms` sigue igual.
  - `main_hook` mide el arranque antes de `_limitar_recursos()`.
- **Tarea 5, README:** la descripción de `--por-modo` y el párrafo nuevo dicen lo que pide el plan, sin invocaciones nuevas.

**Cambios en tests que el plan no preveía (los dos están justificados)**

- **`tests/test_hook_observabilidad.py:131-136`:** el `[[nombre]] = vistos` del plan no podía pasar, porque `linea_base` recibe `extraer` y lo llama una segunda vez. MiniMax lo cambió a un bucle que exige exactamente una marca válida en cada llamada. Sigue probando lo mismo.
- **`tests/test_hook.py:290`:** agregó `if p.is_file()` para saltar el subdirectorio `abiertos/`. La aserción de que `ZzSecreto` no aparece sigue intacta.

**Evidencia de `verificacion.txt`**

- Cada tarea tiene su rojo real y luego su verde.
- Después del commit de refactor (`c177a6d`) se volvieron a correr las cuatro verificaciones finales, todas con salida 0: 951 tests en verde, `ruff` sin errores, `red-team-fuzzer` sin hallazgos y `universal-pattern-detector` con 0 ALTO y 0 MEDIO (los BAJO son de tamaño y complejidad).
- Coincide con el diff.

**Seguridad:** el nombre de la marca solo lleva la sesión hasheada y dos vocabularios cerrados. Los campos que vienen del jsonl se filtran con listas blancas, y el test de campos hostiles lo comprueba. Esto no abre ningún vector de inyección, IDOR ni SSRF, y no hay secretos en el código.

**Observaciones menores, no bloquean**

- **`src/patron_oportuno/hook.py:363`:** `salida, mostrados, extra, reglas = componer(avisos)` reutiliza el nombre local `reglas`, que en la línea 278 era el módulo (`from . import reglas`). Hoy funciona porque el import va antes, pero confunde. Conviene renombrarlo a `reglas_mostradas`, como dice el plan.
- **`src/patron_oportuno/diagnostico.py:311-314`:** `abiertos.is_dir()` y `_mtime` siguen enlaces simbólicos. Si alguien con acceso de escritura al directorio de datos reemplaza `abiertos/` por un enlace, `--podar` borraría archivos viejos del directorio al que apunta. El riesgo es bajo, porque quien escribe ahí ya controla el estado. Se puede blindar con `os.lstat` y `stat.S_ISDIR` antes de iterar.
- **Fuera de alcance:** el commit `c177a6d` es un refactor puro para bajar los avisos del detector (extrae `_anexar`, `_validar_metadatos`, `_por_regla` y `_por_lenguaje`). No cambia el comportamiento y la suite completa se corrió de nuevo después.

VEREDICTO: APROBADO
