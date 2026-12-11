Revisé la ronda 2 del r3: el diff incremental (9ef8b22 y b9c7768), los cuatro ítems de la revisión anterior y los bloques nuevos de `verificacion.txt`, de la línea 4341 a la 5106. No corrí comandos.

**Estado de la revisión anterior**
- **Ítem 1, corregido en `motor.py`.**
  - `_NUMERO_ANTES` ahora es `\d\s+$`, sin coma.
  - Si todas las palabras de la comuna son nombres, se devuelve `False` antes de mirar el número o «a/de/,».
  - El rojo de la línea 4341 confirma la fuga en las tres frases: dos daban 503 y «tengo 3, Teodoro Schmidt» salía en claro. Las tres pasan en verde.
- **Ítem 2, corregido a medias.** Se agregó `_comuna_es_lugar`, pero tiene una inconsistencia (ítem 1 de abajo). Además, ningún test detecta este cambio: el rojo de la línea 4341 tuvo solo 4 fallos, así que las tres frases en minúscula ya pasaban antes del arreglo.
- **Ítem 3, corregido.** La ventana es de 41 caracteres y ya no hay doble `\s*`. El «en» cortado en el borde de la ventana se descarta, y lo cubre `test_un_en_cortado…`. Revisé las otras dos regex con la ventana: un «a/de» cortado solo puede eximir una comuna que no es nombre, así que no abre fuga.
- **Ítem 4, corregido.** `test_villas_los_heroes_de_punta_a_punta` pasa por `anonimizar` y comprueba que sobrevive «rancagua».
- **Verificaciones registradas de nuevo:**
  - Tarea 5: 1928 tests en verde y 739 en la regresión.
  - Tarea 7: la suite completa (2805 pasan, 16 se saltan), `make lint`, `make gate` (`REGRESIONES: 0`) y los dos escáneres (0 ALTO).
  - Todos los bloques están cerrados con `exit` coherente.

**CAMBIOS**

1. **`anonimizador/segunda_linea.py:164`: la segunda línea exime una comuna que es nombre si va después de un número.** Es la misma regla que el ítem 1 corrigió en el motor y que aquí no se aplicó.
   - **El fallo:** en `_comuna_es_lugar`, cuando todas las palabras son nombres, sigue devolviendo `True` si `self.es_numero[anterior]`. Así que en «el día 5 maría pinto vino» la segunda línea marca «maría pinto» como `en_comuna`, no la detecta como persona, y `_residuo_segunda_linea` tampoco la bloquea. Si spaCy no ve la minúscula, el nombre fuga. Contradice E2.3 tal como la fijó el ítem 1: el número exime solo si alguna palabra de la comuna no es nombre.
   - **Corrección exacta:** cambiar la última línea por `return self.clv[anterior] in _CONTEXTO_LOCATIVO`. Con todas las palabras siendo nombres, solo eximen «en», «desde», «hasta» y «hacia».
   - **Tests:** agregar a «adversariales r3», en rojo primero, `("el día 5 maría pinto vino", ["maría", "pinto"])` y `("a las 10 pedro aguirre cerda pasa", ["pedro", "aguirre", "cerda"])`. Por `motor_real.anonimizar`, con aserción por tokens y sin aceptar `AnonimizacionFallida`.

2. **`tests/test_segunda_linea_motor.py:96-106`: el arreglo del ítem 2 de la revisión anterior no tiene ningún test que falle sin él.**
   - **El fallo:** las tres frases en minúscula pasan de punta a punta con el código viejo; el rojo de la línea 4341 lo muestra. Es decir, otro detector las enmascara, y quitar `_comuna_es_lugar` no rompería nada.
   - **Corrección:** agregar a «adversariales r3» un test que llame directo a `anonimizador.segunda_linea.detectar`, como en `tests/test_segunda_linea_direcciones.py:7`. Para cada una de estas cuatro frases:
     - `le escribí a maría elena ayer`
     - `hablé con teodoro schmidt`
     - `de parte de pedro aguirre cerda, necesito el correo`
     - `el día 5 maría pinto vino`
     
     tiene que haber un `Hallazgo` con `tipo == "PERSON"` que cubra cada letra del nombre. El caso positivo también va: en `retiro en padre hurtado` y en `vivo en san fernando`, ningún `PERSON` toca la comuna. El test se registra con `--rojo` revirtiendo solo `_comuna_es_lugar` (y la línea 164 del ítem 1).
   - Después de los ítems 1 y 2 hay que volver a registrar, con su comando literal:
     - el verde de la Tarea 5 (los 8 archivos) y su regresión (los 15);
     - la suite completa, `make gate` y los dos escáneres de la Tarea 7.

**Observaciones que no bloquean** (si se rehace el rojo por los ítems 1 y 2, conviene corregirlas también):
- **Rojo del test de rendimiento:** en la línea 4473 falló por la aserción de largo mal escrita (`3911`), no por el tiempo. Ese rojo no probó la lentitud, y la aserción se cambió a `3912` después. El arreglo de la ventana es correcto por construcción, así que no lo pido.
- **Commits:** en 9ef8b22 los tests entraron junto con el código, y en b9c7768 `test_un_en_cortado…` no tiene rojo registrado. El plan pide commitear el test en rojo antes del código.

VEREDICTO: CAMBIOS
