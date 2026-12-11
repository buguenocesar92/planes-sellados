## Crítica del plan `traductor-e1-integracion-r4`

Comparé el plan con el código en `c17787ed`. No encontré objeciones que obliguen a cambiarlo.

**Lo que comprobé:**

- **El candado.** `tests/Generador/ImportadorNoViajaAProyectosTest.php:59-73` rechaza cualquier `.py` de `data-py/tests/` fuera de `importer/` que contenga el texto `hefesto_data.importer`. Las cuatro menciones que cita el plan existen:
  - `test_traductor_credenciales.py:5`
  - `test_observar_cli.py:252`, `:253` y `:288`
- **La constante del paso 2.** Es igual, clave por clave, a `security_tagger.py:155-161`. También coincide con la regla `credential` del contrato (`modulo-ir-v1.schema.json:159-178`). `Any` ya está importado en `apoyo_observar.py:5`.
- **El objetivo se mantiene.** El r3 se bloqueó solo por estas menciones (`traductor-e1-integracion-r3/bloqueo.md`). El plan las quita sin tocar el candado ni el código de producción.
- **Quitar los `ir_errors` directos no rebaja la exigencia.** `_validar_entrada` y `_validar_salida` (`nucleo.py:498-516`, llamadas en `:526` y `:528`) ya ejecutan `ir_errors`. Además, `_semantic` (`ir_validation.py:312-341`) rechaza dos casos:
  - un campo con nombre de credencial que no está clasificado como `credential` (`credencial_sin_clasificar`);
  - una entidad con credenciales y `expose_headless=True` (`headless_pii`).
  
  Por eso las mutaciones 7a y 7b salen en rojo con seguridad, y `contract_errors` vuelve a validar el módulo escrito en disco (`contracts.py:180`).
- **El reemplazo de la línea 44 del test de credenciales.** Con la mutación 7d (`datos.py:69` → `CREDENTIAL` sin copiar), modificar `campos[1]["security"]` modifica la constante compartida. Entonces `otro["security"] == CREDENTIAL` falla, porque `storage` queda en `"plain"`. El rojo es real, y `api_secret` es credencial por el sufijo (`security_tagger.py:119`).
- **Test C.** `json`, `escribir` y `contract_errors` ya están importados (`test_observar_cli.py:3,12-13`). Las variables nuevas, `salida` y `sistema_escrito`, no chocan con las que ya usa el test.
- **Estilo.** Ruff aplica la regla `I` con un largo de línea de 100 (`pyproject.toml:57,62`). Mypy solo revisa `src` (`:67`). `tests/traductor` no tiene `__init__.py`, y `test_observar_cli.py:8` ya importa `apoyo_observar` igual que el plan.
- **Otras comprobaciones:**
  - `phpstan-carril.neon` existe en el directorio del r4.
  - La PR #182 coincide con la del r3.
  - Los bloques `--rojo` no bloquean la entrega: la compuerta solo exige que pase el último verde de cada comando.
  - La objeción de la crítica anterior (la aserción `is not CREDENTIAL` ya no podía fallar, y faltaba la mutación 7d) ya está incorporada.

**Dos observaciones menores (no bloquean):**

1. Los rojos de 7a y 7b los produce `_validar_salida` (`observar_ir_invalido`), no las aserciones propias de B y C. Prueban que el defecto se detecta, pero no que esas aserciones lo atrapen por sí solas. Es aceptable, porque el diagnóstico del plan se apoya justamente en esa validación.
2. En la línea `limpio` de la Tarea final, la ruta `':!.superpowers'` lleva comillas simples dentro de un `'<cmd>'` que también va entre comillas simples. Funciona porque el shell une las partes y `!` no se expande en un shell no interactivo, y en el r3 ya salió verde. Para evitar dudas se podría escribir `":(exclude).superpowers"`, pero no es necesario.

CRITICA: SIN_OBJECIONES
