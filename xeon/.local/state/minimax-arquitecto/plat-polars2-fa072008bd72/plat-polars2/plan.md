# plat-polars2: analytics pasa a polars 2.2.0, con su runtime, en un solo cambio

## Diagnóstico
- El PR #136 de Dependabot sube `polars` de 1.44.2 a 2.2.0, pero `analytics/requirements.txt:22-23` fija también
  `polars-runtime-32==1.44.2`. polars 2 exige el runtime 2.x, así que la imagen ni se construye: `Cannot install
  -r requirements.txt (line 22) and polars-runtime-32==1.44.2 because these package versions have conflicting
  dependencies`.
- El PR #137, que subía solo el runtime, se cerró por redundante.
- Los tests (`analytics/tests/test_auth.py` y `test_serie.py`) nunca llegaron a correr con polars 2.
- `analytics/app.py` (548 líneas, unos 61 usos de `pl.`) usa:
  - `pl.DataFrame(schema=…)`, `str.to_datetime("%+", strict=False)` y `dt.replace_time_zone`;
  - `datetime_range`, `group_by().agg` y `pl.len()`;
  - `dt.weekday()` y `cast`.
  Cualquiera puede haber cambiado en 2.0.
- La CI corre `make test-analytics`: construye la imagen `python:3.14-slim` y luego ejecuta
  `pip install -q pytest httpx && python -m pytest -q`.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: es una actualización de dependencia.

## Docker permitido
No.

## Reglas del constructor
- Rutas permitidas: `analytics/requirements.txt`, `analytics/app.py` y `analytics/tests/*`. En los tests solo se
  permite AGREGAR casos; ninguno existente se relaja ni se borra.
- Se permite crear un entorno virtual **fuera del repo**, en `~/ai-worktrees/.venvs/plat-polars2`, e instalar en él
  `-r analytics/requirements.txt`, `pytest` y `httpx`. Es la única instalación permitida.
- Antes de tocar `app.py`, leer el changelog y la guía de migración de polars 2.0 (context7, o la documentación
  oficial de pola.rs), y citar en el reporte cada cambio de API que aplique al código.
- Prohibido: Docker, carga-segura, push y `claude-arquitecto.sh`. No editar `verificacion.txt` ni el plan. No leer
  `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: subir polars y su runtime juntos, y dejar los tests en verde
- `analytics/requirements.txt`: `polars==2.2.0` y `polars-runtime-32==2.2.0`. Antes, comprobar con
  `pip index versions polars-runtime-32` que esa versión existe; si no existe, usar la 2.2.x que acompañe a
  `polars==2.2.0` según sus metadatos y anotarlo.
- Si `pip install` resuelve, correr los tests. Si alguno falla por un cambio de API, adaptar `app.py` según la guía
  de migración, sin cambiar el comportamiento observable: mismas columnas, tipos, zona horaria y orden.
- Agregar en `tests/test_serie.py` un caso que fije el contrato de salida que hoy no está fijado: el nombre y el tipo
  (dtype) de cada columna de la serie que devuelve el endpoint principal. Así un cambio silencioso de dtype de
  polars 2 queda detectado. Ese caso corre primero con polars 1.44.2 (en otro venv,
  `~/ai-worktrees/.venvs/plat-polars1`) para confirmar que pasa ANTES del bump, y se anota en el reporte.

Verificación de la Tarea 1 (primero `--rojo`, con el requirements ya subido y `app.py` sin adaptar, si algo falla;
si los tests pasan sin adaptar, registrar la corrida verde y explicar en el reporte que no hubo rojo):
`bash -c 'set -e; V=~/ai-worktrees/.venvs/plat-polars2; test -x $V/bin/python || python3 -m venv $V; $V/bin/pip install -q -r analytics/requirements.txt pytest httpx; $V/bin/python -c "import polars,sys; assert polars.__version__.startswith(\"2.\"), polars.__version__"; env -C analytics $V/bin/python -m pytest -q'`

## Verificación final
- `verificar.sh plat-polars2 final 'red-team-fuzzer .'`
- El arquitecto empuja, abre el PR a develop y corre `ci-github.sh`; la imagen y `make test-analytics` corren en
  GitHub. Tras el merge, el #136 queda superado y se cierra con esa razón.

## Fuera de alcance
- Python 3.15 (el #139 se cerró por eso).
- Cualquier otra dependencia de analytics.

## Crítica
`ARQ_CRITICA_PLAN=0`: es un bump acotado a un archivo, sin zona sensible, y los tests más el contrato de dtypes son
la prueba. La revisión del arquitecto hace de crítica.

PLAN_LISTO
