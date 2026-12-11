**Revisión ronda 1 — `traductor-ajustes`: sin ítems de cambio.**

El diff coincide con el plan en las cinco tareas y `verificacion.txt` respalda cada salida esperada. Queda una discrepancia que no depende del constructor y que conviene que mires tú (punto 1 de las observaciones).

## Qué contrasté

- **Código contra el plan.** `sandbox.py`, `cobertura.py`, `grabador.py`, `SistemaIr.php`, el esquema y el `.tsp` son los cambios que dicta el plan, sin añadidos. Los tests nuevos y los cuatro reemplazos literales están transcritos sin tocar aserciones.
- **Alcance.** Los 21 archivos cambiados son exactamente los del plan. `contracts.py`, `MotorDeEsquema.php`, `SemanticaDeSistemaIr.php`, `ValidadorDeContratos.php`, `casos.py` y `arnes.mjs` no aparecen en el diff; `sin-commit.txt` está vacío.
- **Commits.** Cuatro, uno por tarea, con los mensajes del plan y sin atribución. La Tarea 5 no generó commit porque nada obligó a corregir.
- **Corpus.** Los cuatro fixtures nuevos difieren de `pos.json` solo en las claves indicadas, y `esperados.json` gana las tres entradas.
- **Seguridad.** `Popen` va con lista de argumentos y sin shell; los mensajes de error son fijos y no repiten contenido; no hay secretos ni `# noqa` en el diff.

## Verificaciones (`verificacion.txt`)

| Tarea | Rojo | Verde |
|---|---|---|
| 1 | Pest: 14 failed. pytest: 26 fallos por `additionalProperties` y fixture ausente | Pest sin `failed`; pytest 108 passed; PHPStan `[OK] No errors`; Pint `passed`; ruff y formato limpios; `json-ok`; `corpus-base-intacto` |
| 2 | `ImportError` de `leer_con_tope` | 27 passed sin `skipped`; `tests/traductor` 193 passed y 5 skipped (los de POS, previstos); mypy, ruff y bandit limpios |
| 3 | `ImportError` de `leer_modulo` | 82 passed sin `skipped`; 244 passed y 5 skipped; mypy, ruff y bandit limpios |
| 4 | 2 failed con `(2, 2, 100.0)` | 49 passed; 246 passed y 5 skipped; mypy y ruff limpios |
| 5 | — | Pest Generador sin `failed` (1258 warnings, 1 risky); pytest con POS 1131 passed sin `skipped`; pytest «como el CI» 1126 passed y 5 skipped; los dos escáneres con 0 ALTO y 0 MEDIO; `intacto`; `sin-atribucion` |

En la Tarea 2 hay un primer rojo inválido: un `SyntaxError` porque quedó pegada una valla de markdown en el test. Se repitió el mismo comando y el último rojo del par es el correcto.

## Observaciones (no bloquean)

1. **Estado del repo del POS distinto al previsto** (`verificacion.txt:3835-3838`). El plan esperaba una sola línea, `?? tests/middleware.test.mjs`; la salida trae además ` M .gitignore` y `?? middleware.js`. El constructor lo declara en `construccion-1.log:45` como trabajo de otra sesión. Es coherente con el diff: el carril solo lee ese origen y el sandbox lo monta en solo lectura. No pude comprobar la autoría porque ese repo queda fuera de mi alcance de lectura. No lo convierto en ítem porque el constructor no tiene corrección posible, pero confírmalo antes de dar el carril por cerrado.
2. **Límites de esta revisión.** Sin `grep` ni shell, leí `verificacion.txt` por tramos:
   - Vi todas las marcas `inicio`/`fin` y los resúmenes, salvo el interior del listado de Pest de la Tarea 5 (líneas 1778-3189), del que solo tengo el resumen y el `exit=0`.
   - No pude comprobar el salto de línea final de los cuatro fixtures nuevos; `json-ok` y Pest pasan con ellos.
   - El criterio «menos de un segundo» de `test_la_salida_sin_tope_falla_cerrado` no se puede aislar: solo consta que los 27 tests del archivo corren en 7,62 s.

VEREDICTO: APROBADO
