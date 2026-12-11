# Reporte req-datapy

Seis tareas implementadas en orden, con TDD: el rojo y el verde de cada una quedaron registrados con `verificar.sh`.
También se corrió la verificación final completa: 217 tests pasan y ninguno queda en skip. Ruff, el formato, mypy,
bandit, `uv lock --check` y pip-audit salen limpios. red-team-fuzzer y universal-pattern-detector dan 0 hallazgos.

| Tarea | Commit |
|---|---|
| 1 esquemas, extra y CI | ff4d8bb |
| 2 anonimizador y guardia | 99c7373 |
| 3 gatekeeper | dcea8e8 |
| 4 LLM y servicio | eb45d0a |
| 5 sintetizador y validador .tsp | ee5efa7 |
| 6 API y README | 8086bf1 |

## Decisiones menores (dentro del plan)

- `leer_secreto_privado` vive en `anonimizador.py` y lo reusa `llm.py`. Rechaza archivos con `st_mode & 0o077`,
  archivos que no sean regulares y archivos vacíos.
- `ProveedorClaude` también valida el patrón del modelo. Si `REQUERIMIENTOS_LLM_MODELO` no calza, el LLM queda apagado
  (`None`).
- La autenticación y el límite de cuerpo se implementaron como middlewares ASGI puros. El límite es el más externo.
  Un `content-length` no numérico responde 400 `entrada_invalida`. El camino en streaming (sin `content-length`) se
  comprobó a mano y responde 413, pero no tiene test de aceptación.
- La justificación de los `# nosec` va en una línea propia, porque bandit lee como nombres de test las palabras que
  van pegadas al `nosec`.

## Deuda que se deja a la vista

1. **Coste de la regex de criterio de aceptación** (`dado .+ cuando .+ entonces`, literal del plan). Con 8000
   caracteres de «dado cuando …», el peor caso tarda unos 1,8 s por petición. Está acotado por el límite del esquema y
   va detrás del token, pero amplifica CPU. Se puede reemplazar por una búsqueda lineal equivalente con `str.find`.
2. **Corte por oraciones y abreviaturas** (lo marcó el hook de seguridad). Texto como «Sr. Pérez» se corta después de
   «Sr.» solo cuando la descripción supera los 500 caracteres y esa frontera cae justo ahí. Eso puede restarle contexto
   al NER del anonimizador. La guardia de PII residual no detecta nombres. El plan especifica este corte. Mejora
   posible: un corte que conozca las abreviaturas.
3. Starlette avisa que `TestClient` con `httpx` está obsoleto (`httpx2`). Es solo un warning y no afecta.
