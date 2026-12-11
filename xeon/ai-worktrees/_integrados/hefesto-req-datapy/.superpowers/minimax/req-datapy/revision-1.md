Revisé las 6 tareas contra el plan sellado. La salida de las verificaciones coincide con el código y con los tests, así que el veredicto es aprobado.

**Verificaciones (según `verificacion.txt`, contrastado con el código):**
- Cada tarea tiene registrado su rojo, que falla por falta del módulo, y su verde con salida 0.
- Los conteos coinciden con los tests del plan: 10, 25, 11, 17, 21 y 21.
- En la Tarea 5 pasaron los 21 tests contra TypeSpec real y ninguno se saltó, como exigía el plan.
- La verificación final corrió entera: `uv lock --check`, `ruff check`, `ruff format`, `mypy`, `bandit`, la suite completa (217 tests) y `pip-audit`, más los dos escáneres sin hallazgos.
- Todos los comandos llevan el prefijo `UV_PROJECT_ENVIRONMENT` y no existe `data-py/.venv`.

**Criterios de aceptación:**
- **Tests:** los tests de aceptación están copiados tal cual, solo con líneas partidas por formato. Ninguna aserción se debilitó y no se agregaron skips.
- **Empaquetado y CI:** el extra `requerimientos` está en `pyproject.toml`, hatch empaqueta los dos paquetes y el CI corre `uv sync --locked --extra requerimientos` y luego todo con `--no-sync`. `hefesto_data` no se tocó, salvo su README.
- **Anonimizador:** falla cerrado con códigos fijos, no sigue redirecciones, valida la URL base y el largo del token, y suma las entidades de todas las partes. El token se lee de un archivo que se rechaza si tiene permisos de grupo u otros.
- **Gatekeeper:** las regex coinciden literalmente con el plan, se aplican sobre texto normalizado y las preguntas salen en el orden de los ejes.
- **LLM:**
  - el host es una constante y el nombre del modelo se valida;
  - la descripción va delimitada, con `<` y `>` neutralizados, y la regla se repite al final;
  - solo se acepta la respuesta si trae los mismos ejes, y `bloqueante` lo decide siempre la base;
  - si falla, se usa el resultado determinista;
  - si el anonimizador falla o la guardia encuentra PII, no se llama al LLM.
- **Sintetizador `.tsp`:** todo nombre pasa por un patrón estricto, los estados se validan contra la lista y la salida es idéntica al dorado.
- **Validador:** corre el compilador sin shell, sin heredar el entorno, con tope de 120 s, y no devuelve su salida.
- **API:** el límite de cuerpo corre antes que el token, el token se compara con `secrets.compare_digest`, falta de configuración da 503 y una entrada inválida da 422 sin `detail`. No expone `/docs` ni `/openapi.json`.
- **README:** tiene todas las secciones pedidas.

**Fuera de alcance:** nada. La única adición es que `_LimiteDeCuerpo` (`api.py:46-48`) responde 400 si `content-length` no es numérico. Es defensivo y no rompe ningún criterio.

**Observación, no bloquea:** si se combinan `REQUERIMIENTOS_MODO=mock` y `REQUERIMIENTOS_LLM=claude`, los nombres de personas llegan sin anonimizar a un proveedor externo. El `AnonimizadorMock()` que arma el entorno (`anonimizador.py:202-203`) no conoce nombres, y la guardia solo detecta RUT, correo y teléfono. El plan no lo prohíbe. Conviene que `app_desde_entorno` deje el proveedor en `None` cuando el modo es mock; queda propuesto para un plan siguiente (Ley 21.719).

VEREDICTO: APROBADO
