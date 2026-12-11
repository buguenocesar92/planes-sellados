# Reporte del constructor — traductor-lector-patron

Base del carril: `8d72e94c` (`base-carril.txt`). Commits locales, uno por tarea, sin push.

## Cifras medidas (30-nov-2026, `hefesto-data traducir-leer`)

| Origen | Unidades | Sin IA | Por regla | Precondiciones con expresión | Para IA | Para oráculo/emisor |
|---|---|---|---|---|---|---|
| POS (`lib/pos.ts` + `lib/advanced.ts`) | 149 | 84,6 % | 76,5 % | 80 / 103 (77,7 %) | 23 | 12 |
| Reservas (`lib/domain.ts`) | 84 | 86,9 % | 58,3 % | 37 / 47 | 11 | 24 |

Meta del plan sobre el POS: cumplida (`>= 80.0 %` sin IA, `>= 75 %` con expresión, 19/19 operaciones,
7/7 consultas, 87/87 sitios). Las salidas quedan en `traducciones/{pos,reservas}/lector/salida/` (ignorado).

## Desviaciones respecto del plan

1. **Tarea 1 — conteo del corpus.** `tests/Generador/Traductor/EsquemasTraductorTest.php:115` pasa de
   `toBe(51)` a `toBe(53)`: los dos inválidos nuevos que pide la tarea suben el número de archivos que esa
   aserción cuenta. Es el mismo caso que el plan prevé para las listas de propiedades («se amplía solo con lo
   nuevo y se anota»). La Tarea 1 ya estaba construida y verificada en verde por una corrida anterior del
   constructor; esta corrida solo la commiteó tras comprobar que el corpus casa con el plan.
2. **Tarea 2 — `conftest.py`.** La línea de `collect_ignore_glob` con los dos patrones pasa de 100 columnas;
   se partió en tres líneas (permitido por el plan). Mismo contenido.
3. **Tarea 4 — `expresiones.py` importa `PipelineError` a través de `lector.arbol`** (que lo reexporta en su
   `__all__`) para cumplir «no importa nada fuera de la biblioteca estándar, `tree_sitter` y `lector.arbol`».
4. **Tarea 7 — corrección de alcance incluida en su commit.** Al medir el POS real apareció un defecto de las
   tareas 5 y 6: los `const` se resolvían por función completa («el primero gana»), así que un local de una rama
   (`sale`, `p`, `v`, `old`) tapaba al homónimo de otra y producía huecos falsos (`local_mutable`,
   `identificador_libre`, `efecto_no_clasificado`). Ahora cada rama tiene su marco (prólogo + locales propios,
   sin entrar en funciones anidadas) y la forma se escanea por tramo. Las fixtures de las tareas 5 y 6 siguen
   verdes sin tocar sus tests. Con el defecto, el POS daba 79,2 % sin IA; corregido, 85,9 %.
5. **Tarea 8 — `test_lector_reales.py` sin `from typing import Any`.** El test literal del plan importa `Any`
   sin usarlo y `ruff check .` (exigido por la misma tarea) falla con F401. Se quitó solo esa línea; ninguna
   aserción cambia.

## Bloqueos

Ver `bloqueo.md`: `test_oraculo_grabador.py:49` (carril del oráculo) afirma que el extra `traductor` es solo
`jsonschema`; la Tarea 2 obliga a añadir tree-sitter. Por eso `pytest tests/traductor` (Tarea 7) y `pytest`
(Tarea 8) salen con 1 fallo, siempre ese. No se tocó la aserción.

## Escáneres

`red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO y 144
BAJO de complejidad ciclomática (p. ej. `Tipador.senales`, `_llamada`); la cadena de responsabilidad que el
plan decidió ya está en `REGLAS_DE_EFECTO` y el resto son tablas de reglas: se anotan y no se siguen.

## Deuda y límites conocidos

- La resolución de `const` sigue siendo por nombre dentro de cada rama. Desde la ronda de corrección, dos
  locales homónimos en bloques hermanos ya no se confunden: quedan sin resolver (`identificador_libre`).
- Huecos legítimos frecuentes en el POS: `Set` de duplicados (`local_mutable`), totales calculados dentro de
  `map` con cuerpo de bloque, objetos con `...spread` en `product`. Son las reglas «posteriores» del plan.
- `informe-lector-v1` no tiene esquema JSON (fuera de alcance del plan).

## Ronda 2

- `test_oraculo_grabador.py::test_el_extra_traductor_esta_declarado_y_en_el_candado` amplía la aserción del extra
  `traductor` a las tres dependencias y comprueba `tree-sitter` y `tree-sitter-typescript` en el candado (forma
  `{"name": ...}`, la del `uv.lock`; no hizo falta ajustarla). La lista quedó en varias líneas por el ancho de 100
  columnas; mismo contenido. Con eso `pytest tests/traductor` (409 passed, 15 skipped) y `pytest` (1289 passed,
  15 skipped) salen 0, igual que `ruff check .`, `ruff format --check .` y `mypy`. Commit
  `test(traductor): el extra traductor incluye tree-sitter`.

## Ronda de corrección (revisión 1)

Cifras de la tabla de arriba medidas de nuevo tras las correcciones (antes: POS 85,9 % sin IA, 77,9 % por regla,
82/103; reservas 88,1 %, 59,5 %, 38/47). Las metas del plan sobre el POS se siguen cumpliendo (84,6 % ≥ 80 %,
77,7 % ≥ 75 %). Tests nuevos en `data-py/tests/traductor/test_lector_regresiones.py`; los del plan no se tocaron.

1. `!x!.m(f)`: un `non_null_expression` sobre una negación es `no_traducible`. Las dos precondiciones falsas
   del POS (`purchase/el_documento_ya_esta_registrado_para_este_proveedor` y `void/…devuelve_el_saldo`)
   quedan sin expresión. Commit `1c79cdde`.
2. `_escribe` suma los alias del marco y los locales (también en funciones anidadas) cuyo valor nace en el
   estado o en otro alias, a punto fijo; reasignar el propio local (`x = …`, `x++`) no cuenta como escritura.
   Commit `db3f500a`.
3. `_resolver` valida toda expresión con `validar`; la comprobación va después de la de largo para no
   cambiar el motivo `expresion_demasiado_larga`. Commit `919078c1`.
4. Parámetro de consulta y elemento de lista no representables: se omite `nombre_original` y se anota
   (`consultas/<id>` y `operaciones/<id>/entrada/<lista>/<elemento>`; para las consultas, `datos_de` devuelve
   la clave nueva `nombres_no_representables`, que `ensamblar` agrega sin duplicar). Sufijo de id recortando
   la base. Mensaje vacío → `(sin mensaje)`, largo → 500 caracteres. Commit `cc1fe80b`.
5. a) Cuantificación con variable en `RAICES_DEL_IR` → `no_traducible`. b) `Contexto.religados` registra los
   nombres que liga una lambda de la traducción en curso; `sustitucion` y `externa` lanzan
   `NoTraducible("no_traducible", "identifier")` si el valor nombra libre uno de ellos o uno ligado en el punto
   de uso y no en la definición. Los parámetros de lambdas internas del propio valor no cuentan como libres
   (evita huecos falsos). Commit `0da3a54d`.
   - Efecto medido en reservas: `reschedule/el_horario_se_superpone_con_otra_reserva` pasa a hueco. Es una
     captura real: `availability(s,p.id,…,b.duration,b.buffer,b.id)` pasa el `b` del llamador a un validador
     cuya lambda también se llama `b`; antes se emitía una expresión falsa. Es la precondición que baja de 38 a 37.
6. Un nombre declarado dos veces en la rama se saca de `consts`, `alias` y de la raíz `ahora` y no se vuelve a
   registrar. Commit `a4ff7300`.

Verificación de la ronda (todo con `verificar.sh`, en serie): `traducir-leer` sobre POS y reservas, los 11
tests reales, `pytest` completo (1301 passed, 15 skipped), `ruff check .`, `ruff format --check .`, `mypy` y
`bandit` en 0. `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO,
0 MEDIO, 147 BAJO (antes 144; complejidad de las funciones tocadas, mismo criterio que arriba).

El origen de reservas (`hefesto-reservas-supabase-odoo`) muestra `M .gitignore`, `?? middleware.js` y
`?? tests/middleware.test.mjs`: no salen de este carril (el lector solo lee) y no se tocaron.
