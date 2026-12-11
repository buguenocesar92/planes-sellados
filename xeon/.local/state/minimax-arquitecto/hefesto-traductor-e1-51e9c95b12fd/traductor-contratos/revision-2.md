Terminé la lectura del código; espero los dos cotejos mecánicos (verificaciones y corpus/tests contra el plan) antes de emitir el veredicto.

Llegó el resumen de verificaciones (todas las compuertas de la ronda anterior quedan ahora en verde en su última ejecución); falta el cotejo literal de tests y corpus contra el plan.

**Revisión ronda 2: traductor-contratos**

Las cuatro compuertas de la ronda 1 quedaron resueltas, pero hay un defecto de paridad PHP/Python en la semántica del informe que obliga a otra vuelta.

**Ítems de la ronda 1 (ninguno se repite):**
- `tc-t2-pest` y `tc-t4-lint` salen 0 en su última ejecución.
- `tc-t2-stan` está retirado con motivo: acotado a `generador/Traductor` sale 1 por un patrón de ignorados de `phpstan.neon` ajeno al carril. Lo sustituye el análisis completo, `[OK] No errors`.
- La tarea 6 tiene sus diez verificaciones `final` con salida 0: Pest Generador sin fallos, PHPStan, Pint, ruff, mypy/bandit, pytest `957 passed`, red-team-fuzzer `0 ALTO, 0 MEDIO`, universal-pattern-detector `0 ALTO, 0 MEDIO, 82 BAJO`, `intacto` y `sin-atribucion`.

**Lo que coteja bien con el plan:**
- Los cuatro esquemas, los cinco tests PHP, el test Python, el corpus (48 inválidos, 8 válidos, 2 módulos, `esperados.json`) y los cuatro `.tsp` coinciden con el plan.
- `cambiados.txt` solo lista rutas del carril; `schemas/ir`, `generador/Importador`, el importador Python, `pyproject.toml` y `uv.lock` no aparecen.
- S1 en PHP y Python: lectura única, `realpath` con prefijo del directorio base, enlace simbólico que sale rechazado.
- No vi inyección, SSRF, secretos ni mensajes que repitan texto libre.

**Límites de esta revisión:**
- El cotejo de tests, esquemas y corpus fue por lectura, sin `diff`, `git` ni `sha256sum` (la sesión no tenía shell). Los sha del corpus quedan cubiertos solo indirectamente, porque `EsquemasTraductorTest` los recalcula y pasa.
- No comprobé contra la base que `tests/Generador/ImportadorNoViajaAProyectosTest.php` cambie solo las líneas 48 y 51, como exige el plan.
- No se revisó si hay ideogramas CJK en `generador/Traductor/**`, `contracts.py` ni los `.tsp`.
- Todas las corridas de Pest marcan cada test con `!` (aviso de `file_get_contents`, truncado en el registro) y ninguna imprime `passed`. Las acepté por salida 0 y ausencia de `failed`, sin confirmar la causa del aviso.

**Cambios pedidos:**

1. `generador/Traductor/Contratos/ValidadorDeContratos.php:82`: la comparación `$plano['total'] !== $suma` es estricta por tipo y rompe la paridad con Python.
   - **Qué pasa:** el esquema acepta enteros escritos con parte decimal cero (`"total": 6.0`); el propio plan lo exige en el caso «entero con parte decimal cero» de `MotorDeEsquemaTest`. `json_decode` entrega `6.0` como float, así que `6.0 !== 6` da verdadero y PHP emite `informe_totales` en `/planos/<p>/total` para un informe cuyos totales cuadran. Lo mismo ocurre si `sin_ia` o `con_ia_verificados` vienen como `3.0`, porque la suma pasa a float.
   - **Por qué es un defecto:** Python (`contracts.py:105`, `plane["total"] != parts`) acepta ese mismo documento. El plan pide semántica idéntica en ambos lenguajes. Lo deduje leyendo el código; no hay fixture que lo ejercite.
   - **Corrección en PHP:** normalizar a entero antes de comparar. Como el esquema ya garantiza que son enteros, basta:
     - `$total = (int) $plano['total'];`
     - `$suma = (int) $plano['sin_ia'] + (int) $plano['con_ia_verificados'] + count($plano['necesita_persona']);`
     - comparar `$total !== $suma`, y usar `(int) $plano['inferidos_sin_dorado'] > $total` en la línea 85.
   - **Test PHP a agregar** en `tests/Generador/Traductor/ValidadorDeContratosTest.php`: tomar `validos/informe-traduccion-v1/pos.json`, reemplazar por texto `"total": 6,` por `"total": 6.0,` en el plano `funciones` (comprobando que el texto cambió) y esperar `erroresDeJson(Contrato::InformeDeTraduccion, $json)` igual a `[]`.
   - **Test Python equivalente** en `data-py/tests/traductor/test_traductor_contracts.py`: cargar el mismo válido, poner `informe["planos"]["funciones"]["total"] = 6.0` y esperar `contract_errors("informe-traduccion-v1", informe) == []`.
   - **Cierre:** repetir las verificaciones de las tareas 3, 4 y `final`, y hacer commit `fix(traductor): …` con `git commit --only -- <rutas>`.

VEREDICTO: CAMBIOS
