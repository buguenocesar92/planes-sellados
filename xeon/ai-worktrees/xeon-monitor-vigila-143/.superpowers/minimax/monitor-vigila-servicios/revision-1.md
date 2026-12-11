**Revisión ronda 1: `monitor-vigila-servicios`**

Las verificaciones de `verificacion.txt` coinciden con lo que pide el plan:
- **Tarea 1:** rojo con 12 fallos, verde con 12 aprobados.
- **Tarea 2:** rojo por `ImportError`, verde con 36 aprobados.
- **Tarea 3:** rojo con 3 fallos, verde con 25 aprobados.
- **Final:** 125 aprobados; `py_compile` y la carga del YAML salen 0; `red-team-fuzzer` sale 0; `universal-pattern-detector` sale 0 con 0 hallazgos altos o medios.

Contrasté el diff con esa salida y no encontré nada que la contradiga. La tarea 3 (compose, unidades systemd y README) cumple el contrato. No hay secretos en el código ni cambios fuera del alcance. El panel no usa `innerHTML` y el script nunca llama a un shell.

Quedan cuatro cambios:

1. **`app/collect.py:331` y `app/collect.py:345`: `parse_servicios` puede lanzar una excepción, y el contrato dice que no lanza nunca.**
   - **Qué pasa:** `tipo not in TIPOS_SERVICIO`, `ambito not in AMBITOS_SERVICIO` y `estado not in ESTADOS_CD` comparan contra un `frozenset`. Si el valor es una lista o un dict, Python lanza `TypeError: unhashable type`.
   - **Cómo se activa:** basta con que el archivo traiga `{"updated": <ahora>, "problemas": [{"tipo": [], "ambito": "usuario", "unidad": "a.service"}]}`. El plan dice que ese archivo lo puede escribir cualquier proceso del usuario.
   - **Consecuencia:** `parse_servicios` se llama en `app/main.py:417`, fuera del `try`. La excepción corta `_collect_fast` antes de `_set_snapshot` en cada ciclo, así que todo el panel se congela, incluidas temperaturas y SMART.
   - **Corrección:** comprobar el tipo antes de la pertenencia, con `isinstance(tipo, str) and tipo in TIPOS_SERVICIO`, y lo mismo para `ambito` y `estado`.
   - **Test:** agregar uno de regresión en `tests/test_collect.py`, porque `tests/test_servicios_panel.py` no se puede tocar. Que pase `tipo`, `ambito` y `estado` como `[]` y `{}` y espere que esos ítems se descarten sin excepción.

2. **`scripts/vigila-servicios.py:422-423`: un error de escritura sale como traza completa con rutas.**
   - **Qué pasa:** si `_publicar` o `_guardar_interno` fallan con `OSError`, por ejemplo por permiso denegado, Python imprime la traza.
   - **Cuándo ocurre:** es justo el caso que el README advierte, cuando Docker crea `publico` como root.
   - **Qué dice el contrato:** los errores propios van por stderr en una sola línea y sin trazas con rutas.
   - **Corrección:** envolver la llamada así:
     ```python
     try:
         raise SystemExit(main())
     except OSError:
         print("vigila-servicios: no se pudo escribir el estado", file=sys.stderr)
         raise SystemExit(1)
     ```

3. **`tests/test_vigila_servicios.py:126`: el test del plan fue modificado.**
   - **Qué pasa:** se renombró `test_recuperacion_se_avisa_una_vez_y_permite_un_incidente_nuevo` a `test_recuperacion_se_avisa_una_sola_vez_y_permite_un_incidente_nuevo`.
   - **Qué dice el criterio de aceptación:** los tests se escriben tal cual y pasan sin modificar el archivo.
   - **Corrección:** devolverle el nombre exacto del plan.

4. **`scripts/vigila-servicios.py:257-267`: `_avisar` divide `VIGILA_AVISAR` con `shlex.split`.**
   - **Qué dice el contrato:** se invoca como `[VIGILA_AVISAR, "<texto>"]`.
   - **Qué se rompe:** una ruta con espacios, o con comillas, se trocea mal o hace que no se avise nunca.
   - **Corrección:** usar `subprocess.run([comando, texto], ...)` y eliminar `import shlex` y el `try/except ValueError` asociado.

**Para el arquitecto, no para MiniMax:** es un vacío del diseño del plan, no un error de implementación. Si `systemctl` falla de forma permanente, el recolector publica `error="systemctl no respondió"` sin avisar. El panel no lo cuenta como vigilante mudo, porque así lo exige `test_error_del_vigilante_no_cuenta_como_mudo`. El resultado es que nadie recibe un Telegram mientras dure la falla. Conviene decidir si el panel debe avisar cuando ese error dura más de un umbral.

VEREDICTO: CAMBIOS
