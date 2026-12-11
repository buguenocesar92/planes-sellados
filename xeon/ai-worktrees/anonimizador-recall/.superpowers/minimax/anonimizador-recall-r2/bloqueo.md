# Bloqueo en la Tarea 5: el corpus de desarrollo no discrimina en DIRECCIÓN

Condición de parada del plan (Tarea 5, paso 4, punto b): en la línea base, DIRECCIÓN cumple a la vez el
global (≥ 0,93) y todas las compuertas por estrato. «El corpus no discrimina y hay que rehacerlo con el
arquitecto.»

## Cifras (corpus de desarrollo, 600 frases)

Línea base con el detector de siempre (`HEAD` sin segunda línea, medido sobre una copia en
`/tmp/r2hold/headcopy2`): DIRECCIÓN total 0,979; `conjunto` 0,911; `block_depto` 1,000; `numeral` 1,000;
`sin_via`+`con_comuna` ≥ 0,85. Todas las compuertas de `COMPUERTAS_DIRECCION` pasan sin la segunda línea.
PERSONA total 0,810 (< 0,95: ahí el corpus sí discrimina).

Con la segunda línea apagada en el motor integrado (`--sin-segunda-linea`, bloque
`anon-recall-base` de `verificacion.txt`): PERSONA 0,805; DIRECCIÓN 0,979, `conjunto` 0,911. Misma
conclusión. Encendida: PERSONA 0,993; DIRECCIÓN 1,000.

Por eso falla, y solo ese, `tests/test_recall_dev.py::test_la_segunda_linea_aporta_y_el_corpus_discrimina`
(`assert falla`, línea 123 del archivo). No se bajó ningún umbral ni se tocó el test, el corpus, el generador
ni las listas de desarrollo.

## Estado del árbol

- Commiteado: Tareas 1–4 (T4 en `4231c4d`) y la medición (`scripts/medir_recall.py` + `tests/test_medir_recall.py`,
  verde).
- Sin commitear (verificado, a decisión del arquitecto): `anonimizador/config.py`, `anonimizador/motor.py`,
  `anonimizador/segunda_linea.py` (ajustes), `anonimizador/listas/{comunes,nombres}.txt`,
  `tests/datos/inyecciones.jsonl`, `tests/test_recall_dev.py`, `tests/test_segunda_linea_motor.py`.
- Verde de la T5 (`verificacion.txt`): 1 failed (el de arriba), 1483 passed. Regresión de lo existente: 739 passed.
- Tareas 6 y 7 no se empezaron.

## Lo que se hizo en el motor más allá del contrato literal del plan (para que lo revise el arquitecto)

El contrato de `_tramos_finales` es «filtrar + segunda línea». Para cumplir `precision_caracter` y
`test_el_contexto_de_la_frase_sobrevive` hizo falta además recortar tramos del detector principal:

1. `_cortar_nombres` (ya estaba del constructor anterior): corta el tramo PERSON en la primera palabra común tras
   el nombre. Se corrigió porque rompía tests congelados («maría José de la Fuente», «Nguyen Van Thanh»): las
   partículas de apellido compuesto no cortan, salvo que lo siguiente sea una comuna («maite urzúa de Rancagua»).
2. `_cortar_direcciones` (nuevo): quita del inicio del tramo ADDRESS el contexto de frase de una lista cerrada
   («técnico a», «queda en»). No corta palabras de vía: `test_f4`/reservado congelados las esperan enmascaradas.
   Con eso `precision_caracter(DIRECCION)` queda en 0,851 (umbral 0,85): margen mínimo.
3. `_es_excepcion` también exime una comuna oficial completa en clave (no si es de una palabra y a la vez nombre,
   como «Santiago»): el NER marcaba «Machalí» o «San Fernando» como PERSONA y `preservados` caía a 0,89.
4. Los marcadores neutralizados del usuario («‹RUT_1›») se tapan con «§» antes de la segunda línea y en la
   verificación posterior; sin eso «RUT» salía como PERSONA y `/anonimizar` devolvía 503.
5. `segunda_linea._tramo_via` ya no cruza un verbo de lugar ni otra vía («el local queda en calle X 12» incluía
   «queda en calle»); `scripts/medir_recall.py::_config` genera un token aleatorio (el literal anterior fallaba
   la validación de entropía de `Config` y el CLI no arrancaba).
6. Léxico: «rut» salió de `nombres.txt` (era un «nombre» inequívoco y la segunda línea lo marcaba en «Juan
   Pérez, rut …»); entraron a `comunes.txt` palabras de datos de contacto (rut, dni, email, fono, …).

## Qué hace falta

Rehacer con el arquitecto el corpus (o las compuertas) de DIRECCIÓN para que el detector de siempre falle al
menos una (por ejemplo más `conjunto` con nombres de una palabra y más `sin_via` con calles de dos palabras), y
reevaluar si se aceptan los recortes 1–3 del motor, que no están en el contrato del plan.
