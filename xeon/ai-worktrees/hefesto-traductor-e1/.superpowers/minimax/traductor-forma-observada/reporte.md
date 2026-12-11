# Reporte: traductor-forma-observada (carril 3b)

Base del carril: `3458ef8f` (`base-carril.txt`). Cuatro commits locales, sin push:

| Tarea | Commit | Mensaje |
|---|---|---|
| 1 | `aae375d8` | feat(traductor): forma observada, tipos y campos del módulo refinados con los dorados |
| 2 | `a9ed7f99` | feat(traductor): forma observada, entradas, consultas y transición refinadas con los dorados |
| 3 | `f05dc3a5` | feat(traductor): hefesto-data traducir-observar lee dorados sintéticos y escribe el IR refinado |
| 4 | `070d989a` | feat(traductor): forma observada verificada sobre el POS y documentada |

## Archivos

- `data-py/src/hefesto_data/traductor/observar/__init__.py`: API pública (`Observacion`, `observar`,
  `leer_dorados`, `observar_directorio`, `escribir`).
- `observar/tipos.py`: clases JSON vistas, regla 6, tablas de compatibilidad y de entradas y salidas.
- `observar/nucleo.py`: `observar()` puro (decisiones 3 a 14 y validación de entrada y salida).
- `observar/archivos.py`: lectura `O_NOFOLLOW`/`O_NONBLOCK` con `fstat` (solo archivos regulares), topes de
  64 MiB y 20000 líneas, validación `dorado-v1` y sintético, validación del resultado en un directorio temporal
  antes de escribir.
- `data-py/src/hefesto_data/cli.py`: subcomando `traducir-observar` (parser, respuesta, cinco líneas, `_SUBCOMMANDS`).
- Tests: `apoyo_observar.py`, `test_observar_modulo.py` (17), `test_observar_sistema.py` (11),
  `test_observar_cli.py` (14), `test_observar_reales.py` (5); fixture `fixtures/observar_tienda/` (sha256
  verificados); `conftest.py` con el patrón `test_observar*.py`.
- `traducciones/pos/observar/.gitignore` (`salida/`), `docs/traductor/forma-observada.md`, línea en
  `docs/traductor/README.md`.

## Salidas (todas en `verificacion.txt`)

- Tarea 1: 17 passed. Tarea 2: 11 + 17 passed. Tarea 3: 14 passed; `tests/traductor` 463 passed, 15 skipped.
- Tarea 4: `test_observar_reales.py` con `TRADUCTOR_EXIGIR_POS=1` 5 passed; `tests/traductor` 468 passed,
  15 skipped; suite completa 1348 passed, 15 skipped; ruff check, ruff format --check, mypy (61 archivos) y bandit
  en verde; red-team-fuzzer 0 ALTO / 0 MEDIO; universal-pattern-detector 0 ALTO / 0 MEDIO / 156 BAJO; sin
  `CARGA_*`; sin atribución; diff dentro del alcance; `git status` limpio.

## Cifras del POS (190 dorados: 170 operaciones, 20 consultas, 62 aceptadas)

- Huecos de oráculo: 38 → 2. Huecos por destino después: emisor 5, ia 23, oráculo 2, persona 0.
- 36 huecos resueltos, 35 cambios (19 `tipo_observado`, 8 `entrada_observada`, 6 `salida_observada`,
  2 `anulable`), 0 campos nuevos, 0 colecciones no declaradas.
- Huecos de oráculo que quedan:
  - `operaciones/hold` · `tipo_de_entrada`: la entrada `customer` sigue en `json` porque en los 3 dorados
    aceptados de `hold` nunca aparece con un valor no nulo.
  - `operaciones/receive_purchase/efectos` · `transicion_dinamica`: **la transición no se observó**. El lector
    asigna la operación a la entidad `Movements`, que no tiene ningún campo `enum` con mapa (el estado de la
    compra vive en `Purchases`). Por la decisión 12, sin un `enum` con mapa en la entidad de la operación no hay
    transición posible. Se arregla en el lector (entidad de la operación), no en este carril.
- Huecos de persona: ninguno (ni contradicciones ni tipos mezclados en el POS).

## Desviaciones

1. **Orden de imports en los tests copiados.** `test_observar_sistema.py` y `test_observar_cli.py` traen
   `from apoyo_observar import …` después de los imports de `hefesto_data`; `ruff check .` (I001) lo rechaza.
   Se reordenó con `ruff check --fix --select I001`; no cambia ninguna aserción.
2. **Líneas partidas** (permitido): `ruff format` sobre los cuatro tests y una cadena de `pytest.fail` en
   `test_observar_reales.py` partida en dos literales concatenados (mismo texto).
3. **Rojos repetidos por copia mal hecha:** en las tareas 1 y 2, la primera corrida `--rojo` falló por la valla
   ```` ``` ```` del markdown que quedó al final del test copiado (SyntaxError). Se quitó y se repitió el mismo
   comando; el rojo válido es el segundo (módulo inexistente y 5 tests fallando, respectivamente).
4. **Corrida de `tests/traductor` de la tarea 3 repetida:** la primera recogió `test_observar_reales.py`
   (tarea 4, aún sin commit) y falló por el `.gitignore` que faltaba. Se sacó el archivo del árbol, se repitió el
   mismo comando (463 passed) y se devolvió.
5. **Rojo de la tarea 4:** se registró antes de crear `traducciones/pos/observar/.gitignore` (orden inverso a los
   pasos 1 y 2 del plan) para que el rojo fuera real; con el `.gitignore` ya creado, el test habría pasado de una.
6. Ningún test existente enumera los subcomandos del CLI: no hubo que ampliar ninguna lista.

## Decisiones de interpretación (el plan no las fija)

- Raíz: un estado aporta un registro de `Raiz` solo si tiene al menos una clave que sea campo suyo; a partir de
  ahí, un campo de `Raiz` que falta cuenta como `ausente`.
- Los campos `sinteticos` de `forma` no se observan (ni tipo, ni anulable, ni mapa de campos).
- Un campo con hueco `tipos_mezclados` (de una pasada anterior) se trata como campo con hueco de tipo, para que
  observar de nuevo sea idempotente.
- Consultas: si un solo dorado trae `args` de otro largo, la consulta entera no se toca (entrada ni salida).
- Nodos de `cambios` para entradas: `operaciones/<id>/entrada/<campo>` y `consultas/<id>/entrada/<campo>`; para
  la salida, `consultas/<id>`; para la transición, `operaciones/<id>/efectos`.
- Un nombre IR que no cumpla `^[a-z][a-z0-9_]{0,62}$` dejaría un hueco `nombre_no_representable` (persona) sobre
  `forma/<Entidad>`; con `a_snake` no puede ocurrir.

## Deuda

- `universal-pattern-detector` sobre `nucleo.py`: 3 BAJO (510 líneas, `_Observador` con 26 métodos,
  `refinar_entidad` con 13 ramas). El plan decidió que no amerita patrón; si crece, conviene separar entradas,
  consultas y transición en su propio módulo.
- `escribir` no rechaza que `salida/<archivo>` sea un enlace simbólico preexistente (igual que el `escribir` del
  lector); el plan no define un código para ese caso.
