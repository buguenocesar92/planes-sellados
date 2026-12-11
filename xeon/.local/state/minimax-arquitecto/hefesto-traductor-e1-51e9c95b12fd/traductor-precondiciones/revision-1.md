**Revisión de `traductor-precondiciones`, ronda 1 de 4: sin ítems de cambios.**

Contrasté el plan sellado (incluida la ampliación de la tarea 1) con el código, los tests, la documentación y `verificacion.txt`. No ejecuté nada.

**Cumplimiento por tarea**

- **Tarea 1 (runtime y emisor):**
  - `PrecondicionesEmitter::emitir` devuelve las siete rutas del plan y las copias solo cambian los dos espacios de nombres.
  - `id`, `mensaje` e id de operación se escriben con `var_export`; una expresión ausente o que no compila queda con `condicion` nula.
  - `analizar` devuelve `compilada`, `sin_expresion` o el código del `ErrorDeExpresion`.
  - `Evaluador::recorrer`, `primero` y `casa` siguen la decisión 1: evalúa todas, sin consulta lanza `ConsultaNoDisponible`, y un `ErrorDeTipoJs` queda como `error_de_tipo`.
- **Tarea 2 (medidor):** `Medidor::clasificar` aplica el orden de clases de la decisión 4 y la estructura de salida es la pedida, con las ocho clases en orden y las claves internas ordenadas. No modifica los dorados.
- **Tarea 3 (POS y documentación):**
  - `PrecondicionesPosTest` se omite sin la salida del POS y falla con `TRADUCTOR_EXIGIR_POS=1`.
  - Afirma solo `total === 170`, la suma de `por_clase` y `coincide > 0`, y escribe `medicion-precondiciones.json`.
  - Las cifras de `reporte.md`, `docs/traductor/precondiciones.md` y la línea del `README.md` coinciden con ese archivo (74 / 31 / 0 / 63 / 2); la suma por operación da 170.
- **Ampliación de la tarea 1:** el único cambio es el autorizado, en `PrecondicionesTest.php:216-217`. La implementación no se tocó.

**Tests:** `apoyo.php`, `PrecondicionesTest.php` y `MedidorTest.php` son los del plan, tal cual. Prueban comportamiento real: mensaje hostil como dato, `php -l` por `Process`, runtime autocontenido por tokens, cada clase de la medición, inmutabilidad y determinismo.

**Seguridad:**
- El slug pasa por `Nombres::studly`, que solo admite `^[a-z][a-z0-9_]*$`, así que no hay inyección en el namespace ni recorrido de rutas.
- Los datos del origen entran al PHP emitido solo por `var_export` o por `CompiladorPhp`, que escribe las cadenas entre comillas simples escapadas.
- `casa` escapa los tramos literales con `preg_quote`.
- No hay red, base de datos, secretos ni `eval`/`exec`.

**Alcance y commits:** los cuatro commits del constructor tocan solo rutas permitidas y llevan los mensajes del plan, sin atribución. La desviación de leer `errores_de_despacho` del informe del lector está aceptada en el plan.

**`verificacion.txt`:** los fallos de la primera pasada son el caso de `casa` que el plan corrigió. La última ejecución de cada comando del plan termina en `exit=0`:
- Los tres rojos están registrados: tarea 1 (22 fallos), tarea 2 (5 fallos) y tarea 3 (archivo inexistente, que el plan admite).
- `PrecondicionesTest.php`: 84 aserciones. `tests/Generador/Traductor/Operaciones`: 105. `tests/Generador/Traductor`: 1871. `--testsuite=Generador`: 9630, con 1 risky fuera de `Traductor`.
- PHPStan: `[OK] No errors`. Pint: `passed`. `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector`: solo BAJO.
- Los greps de `CARGA_`, atribución y alcance pasan, y `git status --porcelain` sale vacío.

Leí directamente el inicio del archivo y los tramos finales (4744-4838, 6000-6017, 8405-8449, 8894-8910). El cuerpo intermedio de las corridas largas lo conozco solo por un muestreo delegado, que no encontró marcas sin cerrar ni intercaladas.

**Observaciones que no bloquean** (hallazgos de la medición, fuera de este carril según el plan):

- `hold/maximo_50_ventas_en_espera` da `error_de_tipo` en 8 de los 10 dorados de `hold`, porque `estado.held` falta en el estado inicial. Es un hueco para el carril del lector.
- Una excepción distinta de `ConsultaNoDisponible` o `ErrorDeTipoJs` lanzada por una condición aborta toda la medición. El plan no pide otra cosa, pero conviene decidirlo antes del carril 4c.

VEREDICTO: APROBADO
