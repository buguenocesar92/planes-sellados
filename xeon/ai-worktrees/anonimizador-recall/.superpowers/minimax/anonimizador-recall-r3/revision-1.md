Los tres revisores siguen trabajando; retomo cuando lleguen sus informes.

Terminó la auditoría de la evidencia: los 36 bloques de `verificacion.txt` están cerrados y los rojos, los verdes y el cierre de la Tarea 7 coinciden con el plan. `make lint` y `make gate` pasaron recién en su segundo intento, después del arreglo del arquitecto en `pyproject.toml`. Faltan los informes del motor (E2) y del corpus y la Tarea 6.

Llegó el informe del corpus y la Tarea 6, pero ese revisor no tuvo shell: no calculó los hashes, no vio diffs ni corrió `git status`, así que esas comprobaciones siguen abiertas.

- **Generador E1:** cumple el contrato. La única desviación es la clave `("Q","marca")` en vez de `("Q","forma")`, y hacía falta porque con la otra el generador fallaría con `KeyError`.
- **Estratos nuevos:** todos tienen al menos 20 entidades. Hay 11 ciegas, dentro del rango 10 a 12.
- **Tarea 6:** README, Makefile, `comparar_revisiones.py` y los dos tests coinciden con el plan.
- **Historia reescrita antes del commit del motor:** el commit de la 5a se reescribió para incluir `plantillas_direccion.tsv`. El resultado sigue siendo un único commit 5a anterior al motor.

Queda pendiente el revisor del motor (E2).

Revisé el r3 contra el plan. La evidencia está completa y el diff cumple E1, E2 y las Tareas 5 a 7 casi entero, pero quedan dos fugas posibles de nombres en el filtro de comunas y una regex lenta en el mismo código. Ninguna de las tres la cubren los tests actuales. No corrí comandos: hay entradas concretas sin comprobar a mano, y los ítems 1 y 2 piden escribir primero su test en rojo para confirmarlas.

**Lo que está bien**
- **Evidencia:** `verificacion.txt` tiene 36 bloques, todos cerrados, sin `CARGA_MAX`, `-k` ni `--deselect`.
- **Rojos:** el de la 5a falla al importar `N_DIRECCION_EXTRA`. Los de los umbrales están registrados antes del código (#15: fallan PERSONA 0,95 y AN-01; #17: fallan los adversariales r3).
- **Verdes de la Tarea 5:** 1920 tests pasan y la regresión pasa 739.
- **Tarea 6:** el diferencial da `REGRESIONES: 0` con 210 mejoras.
- **Suite completa:** 2796 tests pasan y 16 se saltan (los del reservado).
- **Cierre de la Tarea 7:** `make lint` y `make gate` pasaron en su segundo intento. Los dos escáneres no tienen hallazgos altos. Pasan los dos chequeos de git (el compromiso del reservado y el corpus 5a anterior al motor).
- **E1:**
  - `plantillas_direccion.tsv` coincide línea a línea con el plan y la huella registra el hash esperado. No calculé `sha256sum` sobre el archivo.
  - Las 600 filas originales quedan fijas por su hash en el test, y el bloque nuevo va de `dev-0601` a `dev-0800`.
  - Hay 11 ciegas, todas con estratos `["ciego_direccion"]`.
  - Sin la segunda línea, cada compuerta nueva falla (0,138 / 0,024 / 0,358); con ella pasa (1,000 / 1,000 / 0,962).
  - La tabla del README coincide con los bloques #23 y #24.
- **E2:**
  - `_fin_de_nombre`, `_cortar_direcciones`, la neutralización a «§» y `_tramo_via` cumplen el contrato, y la exención de comunas salió de `_es_excepcion`.
  - `_config` usa siempre `secrets.token_urlsafe(48)` y no lee el entorno.
  - Los tests adversariales comparan por tokens y comprueban lo que sobrevive.
- **Cambios fuera del constructor:** el `pyproject.toml` de 987f3f0 lo hizo el arquitecto para resolver el bloqueo, así que no cuenta contra el constructor. La historia se reescribió antes del commit del motor para incluir el `.tsv` en la 5a, y queda un único commit 5a, como exige la regla 5.

**CAMBIOS**

1. `anonimizador/motor.py:208` y `:221`: un número antes de la comuna la exime aunque todas sus palabras sean nombres.
   - **El fallo:** la rama del número no aplica el control `not all(lexico.es_nombre(...))`. Además `_NUMERO_ANTES = r"\d\s*,?\s*$"` acepta una coma entre el número y la comuna, que el plan no permite («inmediatamente antes hay un número»).
   - **Entradas que fugarían:** `el día 5 María Pinto vino`, `a las 10 Pedro Aguirre Cerda pasa`, `tengo 3, Teodoro Schmidt`. El tramo PERSON se exime en `_filtrar`. La verificación posterior usa el mismo `_filtrar` sobre la salida, donde el dígito sigue en claro, así que tampoco bloquea.
   - **Corrección:**
     - Sacar la coma del patrón: `_NUMERO_ANTES = re.compile(r"\d\s+$")`.
     - Exigir en la rama del número la misma condición de la rama `a|de|,`: que alguna palabra de la comuna no sea nombre. «654 Machalí» sigue eximida.
     - Agregar a «adversariales r3», en rojo primero, esas tres frases. Cada una llama a `anonimizar`, comprueba por tokens que no queden nombre ni apellido y que la salida no sea un 503. Si alguna ya pasa en verde, ese test confirma que esa entrada no fuga.

2. `anonimizador/segunda_linea.py:118, 146-149, 201`: la segunda línea exime cualquier palabra de una comuna de varias palabras, sin importar el contexto.
   - **El fallo:** `en_comuna` deja de ser `libre` en cualquier frase. Así la segunda línea nunca marca «maría elena», «teodoro schmidt» ni «pedro aguirre cerda», y `_residuo_segunda_linea` tampoco. Contradice E2.3: una comuna se exime solo con contexto locativo.
   - **Por qué pasan los tests de E2.3:** sus nueve frases van con mayúscula, y es spaCy quien las detecta.
   - **Entradas que fugarían:** en minúscula, si spaCy no las ve, `le escribí a maría elena ayer`, `hablé con teodoro schmidt` y `de parte de pedro aguirre cerda, necesito el correo`.
   - **Corrección:**
     - Marcar `en_comuna` solo si alguna palabra de la comuna no es `lexico.es_nombre`, o si hay contexto locativo inmediatamente antes (la misma regla de `_comuna_con_contexto_locativo`).
     - Agregar a «adversariales r3», en rojo primero, esas tres frases en minúscula, con aserción por tokens y sin aceptar `AnonimizacionFallida`.
     - Comprobar que `¿llegan a San Fernando?` y `retiro en Machalí` sigan intactas.

3. `anonimizador/motor.py:208` y `:220-221`: la regex del número es lenta con espacios largos.
   - **El fallo:** `_NUMERO_ANTES` tiene dos `\s*` seguidos y se busca sobre todo `texto[:inicio]`, sin timeout. Con un dígito seguido de miles de espacios el costo crece cuadráticamente, y se repite por cada tramo PERSON que sea una comuna en cada una de las tres pasadas de `_filtrar`. Por ejemplo: `"1" + " "*3900 + "María Pinto"`.
   - **Corrección:**
     - Evaluar las tres regex de contexto sobre `previo[-40:]`, o compilarlas con el helper de `anonimizador.base` que tiene timeout.
     - Con el patrón del ítem 1 (`\d\s+$`) desaparece el doble `\s*`.
     - Agregar a `tests/test_segunda_linea_rendimiento.py` ese caso de 4000 caracteres, de punta a punta por `anonimizar`, con mediana menor a 0,5 s.

4. `tests/test_segunda_linea_direcciones.py:121-124`: el test de «villas los héroes, rancagua» (E1) entró en el mismo commit del código (1cb8e85), sin rojo registrado, y prueba `segunda_linea.detectar`, no el motor.
   - **Corrección:** agregar en «adversariales r3» de `tests/test_segunda_linea_motor.py` la versión de punta a punta: `anonimizar("vivo en villas los héroes, rancagua")`, sin el token «héroes» y con «rancagua» en la salida.
   - El test actual puede quedarse; no se quita nada.

Después de los ítems 1 a 4 hay que volver a registrar estas verificaciones con su comando literal:
- el verde de la Tarea 5 (los 8 archivos) y su regresión (los 15);
- en la Tarea 7, la suite completa, `make gate` y los dos escáneres.

VEREDICTO: CAMBIOS

No hay nada más que esperar: los tres informes ya llegaron y la revisión del r3 está cerrada. El dictamen es el de mi respuesta anterior: pide cambios.

Resumen de los cambios pedidos:

1. **`anonimizador/motor.py:208` y `:221`:** un número antes de una comuna la deja exenta aunque todas sus palabras sean nombres. El patrón además acepta una coma, que el plan no permite. Frases que dejarían pasar el nombre: «el día 5 María Pinto vino», «tengo 3, Teodoro Schmidt». Hay que exigir que alguna palabra de la comuna no sea nombre, usar `\d\s+$` y agregar esos tests en rojo a «adversariales r3».
2. **`anonimizador/segunda_linea.py:118, 146-149, 201`:** `en_comuna` exime en cualquier contexto las comunas de varias palabras. En minúscula, si spaCy no las ve, «maría elena» o «teodoro schmidt» pueden salir en claro, lo que contradice E2.3. Hay que aplicar la misma regla de contexto locativo y agregar tests en minúscula, en rojo.
3. **`anonimizador/motor.py:208` y `:220-221`:** la regex con dos `\s*` seguidos recorre todo el texto previo sin timeout, y con miles de espacios el tiempo crece al cuadrado. Hay que limitarla a `previo[-40:]` o usar el helper con timeout de `anonimizador.base`, y agregar un caso de 4000 caracteres al test de rendimiento.
4. **«villas los héroes, rancagua»:** el test entró en el mismo commit del código, sin rojo registrado, y no prueba el motor. Hay que agregar su versión de punta a punta, que pase por `anonimizar`, en «adversariales r3».

Los ítems 1 y 2 son fugas probables, todavía sin confirmar: escribir primero sus tests en rojo las confirma o las descarta. Después de corregir hay que volver a registrar el verde y la regresión de la Tarea 5, y el cierre de la Tarea 7.

VEREDICTO: CAMBIOS
