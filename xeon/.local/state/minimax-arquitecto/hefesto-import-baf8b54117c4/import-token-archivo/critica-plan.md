Hice la crítica del plan `import-token-archivo` contra el código. No edité nada. Las citas de `api.py` (líneas 1–6, 61–72 y 73–117), las de los tests existentes y las del README, `conftest.py` y `ImportadorNoViajaAProyectosTest.php:59` coinciden con el código. El diseño (fallo cerrado, lectura por descriptor, máscara `0o137`) es correcto. Los problemas están en que varios tests no detectan el fallo que dicen cubrir.

**Objeciones**

1. **El caso de ruta relativa pasa aunque el código no compruebe que la ruta sea absoluta.** `_relativa` (plan:253-255) crea el archivo en `tmp_path` pero devuelve `"token"`, que se busca en el directorio actual (`data-py/`). Ahí ese archivo no existe, así que `os.open` falla igual y el test da verde aunque falte `os.path.isabs`.
   **Corrección:** sacar `_relativa` del parametrizado y crear un test propio, `test_ruta_relativa_falla_cerrado(tmp_path, monkeypatch)`, que:
   - escriba un token válido con modo `0o400` en `tmp_path / "token"`;
   - haga `monkeypatch.chdir(tmp_path)`;
   - compruebe primero que la ruta absoluta sí da el token: `token_esperado({VARIABLE_ARCHIVO: str(tmp_path / "token")}) == token`;
   - y después que la relativa no: `token_esperado({VARIABLE_ARCHIVO: "token"}) is None`.

2. **El caso del directorio lo rechaza la máscara, no la comprobación de archivo regular.** `_directorio` (plan:236-238) crea el directorio con modo `0o700`, y `0o700 & 0o137 = 0o100`. El test falla cerrado aunque falte `stat.S_ISREG`.
   **Corrección:** crear el directorio y aplicarle `os.chmod(d / "token", 0o400)` para que pase la máscara y llegue a `fstat`. Además, el plan debería reconocer en «Fuera de alcance» que `S_ISREG` es una defensa extra que ningún test aísla. Con un directorio, `os.read` lanza `IsADirectoryError`; con una FIFO, el tamaño es 0. En ambos casos el resultado es `None` aunque falte `S_ISREG`.

3. **Nada comprueba que el descriptor se cierre siempre.** Si el implementador quita el `try/finally` (plan:68-69), ningún test lo nota.
   **Corrección:** agregar `test_no_deja_descriptores_abiertos(tmp_path, monkeypatch)`. Debe contar `len(os.listdir("/proc/self/fd"))` antes y después de llamar `token_esperado` con:
   - un archivo con modo `0o644`;
   - uno de más de 4096 bytes;
   - uno no ASCII;
   - un caso con `os.read` parcheado para que lance `OSError`.

   El conteo tiene que ser igual. El CI corre en Linux, así que `/proc/self/fd` está disponible.

4. **La protección contra una `HEFESTO_IMPORTER_TOKEN_FILE` presente en el entorno queda incompleta.** El plan (plan:132-134) solo agrega `delenv` a la fixture `cliente` de `test_importer_api.py`. Quedan sin protección:
   - `test_importer_api.py:148` y `:161`;
   - `test_importer_endurecimiento_json_estricto.py:82`;
   - la fixture de `test_importer_sin_valores.py:118`.

   Con esa variable en el entorno, esos tests darían 503 en vez de 200/422/502.
   **Corrección:** quitar el cambio en `test_importer_api.py` y poner un fixture `autouse` en `data-py/tests/importer/conftest.py` que haga `monkeypatch.delenv("HEFESTO_IMPORTER_TOKEN_FILE", raising=False)`. Hay que agregar `conftest.py` a la lista de rutas permitidas (plan:96-99) y aclarar que `collect_ignore_glob` no se toca.

5. **La prueba de mutación (plan:405-409) no demuestra nada.** Cambiar `MASCARA_PROHIBIDA` a `0o177` siempre lo detecta `test_la_regla_del_modo_es_una_sola_mascara`, que compara la constante contra el literal `0o137`. Las defensas que de verdad importan nunca se prueban en rojo.
   **Corrección:** cambiar esa mutación por tres, cada una con su propio `verificar.sh … 1 --rojo` sobre el mismo comando y luego `git checkout --`:
   - (a) quitar `os.O_NOFOLLOW`: debe fallar el caso `_enlace`;
   - (b) quitar `os.O_NONBLOCK`: debe fallar `test_una_fifo_no_cuelga_la_peticion`;
   - (c) guardar el token en una variable del módulo después de la primera lectura: debe fallar `test_rotacion_por_rename_sin_reiniciar`.

   El verde completo se repite después de la última.

6. **Las precondiciones del plan están desactualizadas.**
   - El plan fija `HEAD` en `9b927c66` (plan:7), pero la punta real es `d1655440` (el commit del propio plan). Hay que actualizar el SHA al sellar.
   - `data-py/.venv` no existe hoy (lo comprobé). La precondición (1) es obligatoria antes de lanzar al constructor; si falta, el carril termina en `bloqueo.md` en la primera verificación.

7. **(Menor) Los bits especiales no se comprueban.** La regla del modo deja pasar setuid, setgid y sticky (`0o4400 & 0o137 == 0`). Hay que decidirlo explícitamente:
   - o usar `(st.st_mode & 0o7137) == 0` y agregar `0o4400` a `MODOS_RECHAZADOS`;
   - o declararlo en «Fuera de alcance».

CRITICA: OBJECIONES
