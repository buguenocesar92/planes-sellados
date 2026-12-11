Revisé el plan contra `api.py`, `conftest.py`, `README.md:283-300`, `test_readme_importer.py`, `test_importer_api.py`, `test_importer_sin_valores.py:116-120` y `pyproject.toml`. Las citas `archivo:línea` coinciden con el código. El bloque del README tiene cada cláusula del test en una sola línea y la fila de `token.py` coincide con la concatenación del test. El orden de imports cumple ruff `I`. Medí a mano las firmas largas del test: ninguna pasa de 100 columnas. Las mutaciones M1–M9 sí ponen en rojo el test que nombran. Quedan tres objeciones concretas:

1. **`$S` no sobrevive entre comandos del constructor** (Precondición 0, `plan.md:14-16`). El constructor es un subagente de Claude Code. Ahí cada llamada a Bash es un proceso nuevo y las variables de entorno no pasan de una llamada a otra; solo se mantiene el directorio de trabajo. Un `S=…` ejecutado aparte deja `$S` vacío en el comando siguiente, y `bash "$S/verificar.sh"` pasa a ser `bash /verificar.sh`. Es exactamente el fallo que la misma precondición quiere evitar.
   **Corrección:** en todos los comandos de verificación (Tarea 1, M1–M9, Tarea final y Final remoto), cambiar `bash "$S/verificar.sh"` por la ruta absoluta `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. El texto que indexa la compuerta es el argumento entre comillas simples, así que este cambio no lo toca.

2. **M8 choca con el límite (b)** (`plan.md:198` frente a `:710`). El límite (b) prohíbe escribir `dict(os.environ)`, y la mutación M8 pide escribir justo `entorno = dict(os.environ)`. Un constructor que sigue las reglas al pie de la letra puede leerlo como una contradicción y detenerse con `bloqueo.md`, como manda `:173-174`.
   **Corrección:** cambiar el texto de M8 por `entorno = {k: v for k, v in os.environ.items() if k.startswith("HEFESTO_IMPORTER_TOKEN")}` dentro de `create_app` y `token_esperado(entorno)` en el handler. Otra opción es agregar al límite (b): «salvo la mutación M8, temporal y sin commit». El test `test_ni_el_token_ni_la_ruta_salen_en_respuestas_ni_logs` la detecta igual, porque la tercera petición daría 401 en vez de 503.

3. **«Nunca `print`» no tiene test** (regla 4, `plan.md:111-113`). `test_una_excepcion_con_token_y_ruta_no_sale_en_respuestas_ni_logs` (`:632-655`) y `test_ni_el_token_ni_la_ruta_salen…` (`:608-629`) solo revisan `caplog` y las respuestas. Un `print(f"{ruta}: {token}")` o un `sys.stderr.write` dentro de `token_esperado` dejaría ambos en verde.
   **Corrección:** en `test_una_excepcion_con_token_y_ruta_no_sale_en_respuestas_ni_logs`, agregar el parámetro `capsys: pytest.CaptureFixture[str]` y, al final:
   ```python
   salida = capsys.readouterr()
   for texto in (salida.out, salida.err):
       assert token not in texto
       assert str(ruta) not in texto
   ```
   Agregar también una mutación M10 («poner `print(ruta, token)` en el `except` de `token_esperado`») con su `--rojo` sobre ese id de test.

Hay un punto menor que conviene corregir en el mismo cambio, porque el docstring se compara literal y después cuesta más arreglarlo. «Sin token válido todo (salvo health) responde 503» (`plan.md:132` y `:667`) es falso para un bearer incorrecto, que responde 401 (`api.py:66-72`). Cambiar a «Sin token configurado válido, todo (salvo health) responde 503» en el docstring y en el test, cuidando que la línea no pase de 100 columnas (E501).

CRITICA: OBJECIONES
