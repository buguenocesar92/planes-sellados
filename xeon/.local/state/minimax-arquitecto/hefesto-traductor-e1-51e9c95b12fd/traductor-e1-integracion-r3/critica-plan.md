Revisé el plan contra el código real. La base está bien:

- **Tarea 1:** el literal de `tests/Generador/GeneradoEnPullRequestTest.php:294` choca con `.github/workflows/generador.yml:256`, tal como dice el plan.
- **Tarea 2:**
  - La regla `credencial_sin_clasificar` está en `ir_validation.py:312-319`.
  - El esquema exige la forma `credential` en `modulo-ir-v1.schema.json:159-179` y prohíbe `unique` en `:138-149`.
  - La huella se calcula en `nucleo.py:420-421` y se comprueba en `archivos.py:123-129`.
  - No hay ciclo de imports: `security_tagger.py:16` solo importa `PII_CLASSES` y `ir_validation.py:263` difiere el suyo.
  - Los nombres que usan los tests B y C ya existen: `copia`, `json`, `escribir`, `leer_dorados`, `observar_directorio` y `contract_errors` (`test_observar_cli.py:3-16`), y `observar` en `observar/__init__.py:4`.
  - El fixture `observar_tienda` tiene todas las entidades `internal` y con `expose_headless: false`.

Quedan dos objeciones de fondo y una menor:

1. **El informe puede registrar un cambio falso «credential → credential».** El bloque que el plan pega en `_Observador.ejecutar()` (plan:288-300) registra un cambio por cada nombre que devuelve `clasificar_credenciales`, con `antes[nombre]` como valor anterior. El plan mismo prevé el caso en que una credencial ya clasificada vuelve a pasar por `_con_hueco` y `aplicar_tipo` y recupera `length` (plan:276-277, `observar/tipos.py:120`). En ese caso se registra `{"antes": "credential", "despues": "credential", "motivo": "credencial"}`: queda constancia de un cambio de clasificación que no hubo y se ensucia el informe.
   **Corrección exacta:** dentro del `for nombre in cambiados:` añadir la guarda `if antes[nombre] != "credential":` antes de `self.cambio(...)`. Agregar a C, o a un test nuevo al final de `test_observar_cli.py`, un caso con un campo que ya venga `credential` en la lectura (con `security` = `CREDENTIAL`, `nullable` true y sin `length`, y la sha256 de `sistema.ir.json` recalculada) y un hueco `tipo_de_campo` en el informe. Ese caso debe afirmar que no hay ningún cambio con `motivo == "credencial"` donde `antes == despues`.

2. **El lector clasifica las credenciales sin dejar rastro, y nada lo comprueba.** En `_entidad_del_modulo` (`lector/datos.py:1827`) la clasificación ocurre sin anotar nada en el informe del lector, y ningún test comprueba que el traductor completo acepta una credencial que viene del lector. Hoy solo la cubre el test unitario A sobre `_entidad_del_modulo`. Un fallo en `campos_de` (`datos.py:1742-1758`), por ejemplo si añade `length` después de cerrar la entidad, no lo detectaría ningún test.
   **Corrección exacta:** añadir a la Tarea 2 un test en `data-py/tests/traductor/test_traductor_credenciales.py` que pase por la función pública del lector (`extraer_datos` o `datos_de`, la que use `test_lector_datos.py`) con un estado de origen mínimo que tenga una clave `apiToken`. El test debe afirmar `ir_errors(modulo) == []` y que el campo sale con `security == CREDENTIAL`, `nullable` true y sin `length`. Si armar esa entrada no es trivial, el plan debe decir cuál fixture de `test_lector_datos.py` reutilizar, para que el implementador no improvise.

3. **Menor:** la segunda línea de la Tarea final corre Pest sin `--fail-on-skipped`, a diferencia de la Tarea 1 paso 3 (plan:87). Si algún caso queda saltado, la verificación final pasa igual. **Corrección:** añadir `--fail-on-skipped` a esa línea.

CRITICA: OBJECIONES
