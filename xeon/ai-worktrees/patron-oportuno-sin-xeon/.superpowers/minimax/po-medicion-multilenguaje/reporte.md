# po-medicion-multilenguaje — informe de cierre

Rama `feature/po-medicion-multilenguaje`, base `020b4eb`. Dos tareas, dos commits:
`5915634` (mediciones de Python y TypeScript + test que las regenera) y `97e44c2`
(script de comparación + documento que genera).

## Números medidos (documento `docs/medicion/comparacion-lenguajes.md`)

| Lenguaje | Predictor | Versión | Total | No analizados | Exactitud | IC95 exactitud | Sobreingeniería | Marcados / NINGUNA |
| --- | --- | --- | ---: | ---: | ---: | --- | ---: | ---: |
| php | patron-oportuno | 0.0.1 | 60 | 0 | 0.7167 | (0.5923, 0.8149) | 0.0256 | 1/39 |
| php | patron-oportuno (sombra) | 0.0.1 | 60 | 0 | 0.7 | (0.5749, 0.801) | 0.0513 | 2/39 |
| php | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4167 | (0.3006, 0.5427) | 0.8205 | 32/39 |
| python | patron-oportuno | 0.1.0 | 60 | 0 | 0.65 | (0.5236, 0.7583) | 0.15 | 6/40 |
| python | patron-oportuno (sombra) | 0.1.0 | 60 | 0 | 0.65 | (0.5236, 0.7583) | 0.15 | 6/40 |
| python | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4667 | (0.3463, 0.5911) | 0.725 | 29/40 |
| typescript | patron-oportuno | 0.1.0 | 60 | 0 | 0.7833 | (0.6638, 0.8688) | 0.05 | 2/40 |
| typescript | patron-oportuno (sombra) | 0.1.0 | 60 | 0 | 0.7833 | (0.6638, 0.8688) | 0.05 | 2/40 |
| typescript | linea-base | sha256:6c359b20dbfe | 60 | 0 | 0.4333 | (0.3157, 0.559) | 0.475 | 19/40 |

Las nueve cifras coinciden exactamente con la tabla del Diagnóstico del plan. PHP sale con `0.0.1`
porque sus JSON commiteados no se regeneraron; el test de la Tarea 1 prueba que con `0.1.0` las
métricas no cambian.

## Lectura (se informa; la calibración la decide César)

- **Python sale peor que PHP en `Extract Method`**: precisión 0.3333 (3 TP sobre 9 predicciones, 6 FP)
  y sobreingeniería 0.15, frente a 0.8 de precisión y 0.0256 de sobreingeniería en PHP. Los umbrales de
  `extract_method` se calibraron solo con PHP (`docs/medicion/calibracion-em-20261117/`).
- **`Command` no tiene regla en el predictor**: 2 casos en Python y 2 en TypeScript, con recall 0 por
  construcción. No es un defecto del detector: la etiqueta no existe en las reglas.
- **TypeScript es el mejor de los tres** con el predictor (0.7833 de exactitud, 0.05 de sobreingeniería).
- **La sombra casi no aporta**: en Python es idéntica a la medición sin sombra; en TypeScript agrega un
  único FP de `Strategy` (P 0.0) sin mover la exactitud ni la sobreingeniería; en PHP sube la
  sobreingeniería de 0.0256 a 0.0513 con un FP de `Factory Method`.
- **La línea base es mucho más ruidosa** en los tres lenguajes: 0.4167 / 0.4667 / 0.4333 de exactitud,
  con sobreingeniería de 0.8205 / 0.725 / 0.475 y FP aboundantes (16 `Strategy` solo en TypeScript).

No se tocó ningún umbral, regla, extractor ni predictor: el diff contra `020b4eb` son solo
adiciones (16 archivos, 3321 líneas, 0 borrados) y no incluye `src/`, `corpus/` ni las mediciones
de PHP. La verificación final lo comprueba.

## Hallazgo operativo: la línea base es intermitente

En la primera corrida de generación, `universal-pattern-detector` devolvió un caso sin analizar
(`py-06`) y la medición de la línea base en Python salió con `no_analizados: 1` y exactitud 0.45 en
lugar de 0.4667. Al repetir la corrida, y al invocar el detector cinco veces seguidas sobre
`corpus/fuentes/py-06.py`, el resultado fue estable. El archivo commiteado es una corrida limpia.

Consecuencia: `tests/test_medicion_regenerada.py` puede fallar de forma intermitente en la línea base
si el detector tropieza, porque el test compara el JSON regenerado contra el commiteado. El test ya
salta cuando el detector no está instalado o cuando su sha256 no es `6c359b20dbfe`; no cubre el
caso del detector instalado que devuelve un caso sin analizar. **No se cambió nada**: tocar el
comportamiento del predictor o del adaptador de la línea base queda fuera de alcance, y el arreglo
natural (reintentar o comparar con tolerancia ante `no_analizados`) es una decisión de César.

## Evidencia

Todo en `.superpowers/minimax/po-medicion-multilenguaje/verificacion.txt`, con el código de salida real
de cada comando:

| Verificación | Resultado |
| --- | --- |
| Tarea 1 (rojo, sin JSON de python/typescript) | exit 1 — 15 failed, 6 passed |
| Tarea 1 (verde) | exit 0 — 21 passed |
| Tarea 2 (rojo, sin script) | exit 1 — 6 failed |
| Tarea 2 (verde) | exit 0 — 6 passed |
| final: suite completa | exit 0 — 743 passed |
| final: ruff | exit 0 — All checks passed |
| final: red-team-fuzzer | exit 0 — 0 ALTO, 0 MEDIO |
| final: universal-pattern-detector + semgrep | exit 0 — 0 ALTO, 0 MEDIO, 0 BAJO |
| final: sin calibración (`src/`, `corpus/`, PHP) | exit 0 |

Nota: el código del test copiado del plan usaba `l` como nombre de variable, que ruff marca como
E741 (nombre ambiguo) y que hacía fallar la verificación final `ruff check src tests scripts`. Se
renombró a `leng`; el plan confirmaba que el resto del árbol estaba limpio en la base.
