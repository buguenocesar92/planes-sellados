# Reporte po-calibracion-lenguaje

Constructor (sesión MiniMax). Rama `feature/po-calibracion-lenguaje` desde `f65adde` (`origin/develop`).
Plan: `plan.md`. Evidencia de comandos: `verificacion.txt`.

## Qué se implementó

### Tarea 1 — soporte de umbrales por lenguaje (sin cambiar comportamiento)

- `src/patron_oportuno/reglas.py`: se agrega `UMBRALES_POR_LENGUAJE` (vacío en esta tarea), el
  alias `tsx -> typescript` y `umbrales_para(lenguaje)`. `UMBRALES` queda byte a byte igual.
  `evaluar()` pasa a usar `umbrales_para(extraccion.get("lenguaje"))`; los `umbrales` explícitos
  siguen ganando. La firma no cambia.
- `src/patron_oportuno/flanco.py`: `aplicar()` mide con los umbrales del lenguaje de la medición,
  para que la regla y la histéresis del flanco no queden desalineadas.
- `src/patron_oportuno/estado.py`: `catalogo()` incluye `umbrales_por_lenguaje`, así que cambiar un
  override invalida el estado guardado.
- `tests/test_estado.py`: solo se actualiza el valor esperado del catálogo (edición autorizada por el plan).
- `tests/test_umbrales_lenguaje.py`: test nuevo (19 casos).

Rojo: exit=2 (ImportError de `UMBRALES_POR_LENGUAJE`). Verde: 128 passed, exit=0.

### Tarea 2 — barrido reproducible por lenguaje

- `docs/medicion/calibracion-lenguajes-20261123/barrido.py`: script tal cual, con la metodología de
  `calibracion-em-20261117/barrido.py` (partición propio/abierto, rejilla de 24, criterio de F1 EM
  con sobreingeniería <= 0.10, desempate por la más estricta, regla de adopción en tres condiciones).
- `barrido.json`, `final.json` y `final.txt` generados por el script.
- `tests/test_calibracion_lenguajes.py`: test nuevo (7 casos).

**El `final.txt` generado coincide byte a byte con la salida esperada del plan** (verificado con
`diff` contra el bloque del plan). Control PHP: reproduce los umbrales vigentes (3, 2, 6, sin X2).
Resultado: Python se adopta (6/1/4 con X2), TypeScript no (sobreingeniería en prueba 0.2 > 0.10).

Verificación: 7 passed + ruff sin errores, exit=0.

### Tarea 3 — adoptar el override de Python y regenerar las mediciones

- `reglas.py`: `"python": {"frag_entradas": 6, "frag_salidas": 1, "frag_sent": 4, "em_exigir_x2": True}`.
  `"php"` y `"typescript"` siguen en `{}`.
- Regeneradas solo las mediciones de Python (`patron-oportuno-python{,-sombra}.{json,md}`):
  exactitud 0.7833, sobreingeniería 2/40 = 0.05, EM tp 7 / fp 3 / fn 5. PHP, TypeScript y la línea
  base quedan idénticos byte a byte (`git diff --exit-code f65adde` en verde).
- `scripts/comparar_lenguajes.py` y `docs/medicion/comparacion-lenguajes.md`: el texto ya no dice
  «sin recalibrar por lenguaje».
- Cifras de referencia actualizadas en `tests/test_medicion_regenerada.py` y `tests/test_comparar_lenguajes.py`.
- `README.md`: viñeta de limitaciones reemplazada por la del plan.
- `tests/test_umbrales_lenguaje.py`: tres tests agregados que atan los overrides a la propuesta del barrido.

Rojo: exit=1 (3 fallos). Verde: 187 passed y `git diff --exit-code` sin diferencias, exit=0.

## Desviación del plan (documentada, con el motivo exacto)

El paso 6 del plan reemplaza la viñeta de «Limitaciones de la medición» del `README.md` por un texto
que **no menciona `comparacion-lenguajes.md`**. Ese archivo era la única referencia a la comparación
por lenguaje dentro de la sección, y `tests/test_readme_licencia.py:17` la exige:

```
assert "comparacion-lenguajes.md" in seccion
```

Con el texto del plan tal cual, la suite completa falla con
`test_readme_declara_las_limitaciones`. El plan no contempla ese archivo.

Resolución (mínima, sin debilitar ninguna guarda): se conserva el texto del plan **literal** y se
agrega una frase al final de la viñeta —
«Las cifras por lenguaje están en `docs/medicion/comparacion-lenguajes.md`.» —, de modo que la
sección vuelve a apuntar al documento con las cifras por lenguaje y el test existente sigue en
verde sin tocarlo. No se editó ningún test existente. Commit: `b6334d1`.

## Verificación final

| Comando | Resultado |
| --- | --- |
| `uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q` | 929 passed, exit=0 |
| `.venv/bin/ruff check src tests scripts` | sin errores, exit=0 |
| `red-team-fuzzer --base f65adde .` | 0 ALTO, 0 MEDIO, exit=0 |
| `universal-pattern-detector --with-semgrep --base f65adde .` | 0 ALTO, 0 MEDIO, 13 BAJO (olores preexistentes de archivo), exit=0 |

## Fuera de alcance, sin tocar

`UMBRALES` de PHP, las mediciones de PHP/TypeScript/línea base, los overrides de TypeScript, la
rejilla, `revision._crecio`, la línea base, `__version__` y el hook de `sombra`.

## Pendiente (lo hace la sesión Claude, según el plan)

Push de la rama y `gh pr create --draft --base develop` con la cuenta personal, con la tabla del
barrido, las advertencias del Diagnóstico y «PROPUESTA: no mergear sin aprobación de César». Después
del merge hay que reinstalar el plugin (venv no editable); queda fuera de esta rama.
