# Reporte del constructor — import-parsers-py

Rama `feature/import-parsers-py`, seis commits locales (sin push):

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `ff53da0` | extra `importer` (sqlglot, jsonschema), contratos `base.py`, `summary.py`, `scanner.py`, CI con `--extra importer` |
| 2 | `70ca369` | `sql_ddl.py`, subcomando `import-scan`, README, fixture `supabase-sql` + dorado |
| 3 | `98c6616` | `_lexer.py`, `prisma.py`, fixture `nodejs-prisma` + dorado |
| 4 | `9fa5319` | `python_orm.py` (Django, SQLAlchemy), fixtures `python-django` y `sqlalchemy` + dorado |
| 5 | `6b3b49b` | `ts_orm.py` (TypeORM, Drizzle), fixtures `typeorm` y `drizzle` |
| 6 | `1427d21` | `php_laravel.py`, fixture `laravel-legacy` + dorado; 7 parsers en `DEFAULT_PARSERS` |

Todas las verificaciones del plan se re-corrieron en serie sobre `1427d21` con `verificar.sh` (exit 0),
incluidos `pip-audit`, `pint --test`, la prueba Pest del candado y los dos escáneres (`6` y `final`:
0 ALTO, 0 MEDIO). Los tests del plan se escribieron primero y su rojo quedó registrado con `--rojo`; las
mismas cadenas se re-corrieron después en verde. Los cuatro dorados se generaron una vez, se contrastaron
a mano con las aserciones y no traen centinelas; regenerarlos de nuevo no produce diferencias.

## Desviaciones del plan (con su causa)

1. **Línea de un `TokenError` (Tarea 2).** En sqlglot 30.35 `TokenError.start` es el inicio del
   *fragmento de contexto* (`max(posición − 50, 0)`), no la posición del error: la fórmula del plan da
   línea 1 donde `test_texto_sin_cerrar_es_parse_failure_con_linea` exige 2. `_token_error_line` toma el
   offset de la causa encadenada (`… from <línea>:<offset>`, lanzada en `tokenizer_core._extract_string`),
   leyendo solo dígitos con una regex; si no calza, cae a la fórmula del plan. Ningún texto del mensaje
   llega a un aviso.
2. **Import de `Token`/`TokenType`** desde `sqlglot` (raíz) y no desde `sqlglot.tokens`: mypy strict
   rechaza el reexport implícito de `sqlglot.tokens`; la raíz los reexporta explícitamente (mismos objetos).
3. **Formato de los tests del plan:** `ruff format` reformateó los tests copiados del plan, y en
   `test_importer_python_orm.py` partí un literal de aviso en dos strings adyacentes (E501). Mismo valor.
4. **Scanner:** un `OSError` al leer un candidato deja el aviso `"{rel}: no se pudo leer, se omitió"` en
   vez de un `internal` (el plan no cubría ese caso).
5. **Decisiones menores no especificadas:** columna sin tipo (SQLite `create table t (a)`, SQLAlchemy sin
   tipo ni `Mapped`) → `raw_type "unknown"`; un `default` que es lista u objeto (Prisma/TS/PHP) → `None`.

## Entorno

- `vendor/` no existía en el worktree: `composer install --no-scripts` desde el lock (no cambia
  dependencias; `vendor/` está ignorado). Composer avisa que las clases de las fixtures PHP no cumplen
  PSR-4 y las salta, igual que con `tests/Generador/fixtures/preset-de-prueba`.
- La prueba Pest pasa con «1 warning»: dotenv no encuentra `.env` en el worktree (entorno, no el cambio).
- uv con `UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-parsers-py`; no quedó
  `data-py/.venv`.

## Pendiente / no probado

- No se probó el job de CI `data-py.yml` en GitHub (solo localmente los mismos pasos).
- El detector de patrones dejó olores BAJO en los parsers (archivos largos, funciones > 50 líneas); no se
  tocaron por estar fuera del alcance de «corregir hallazgos altos».
- Quedó el directorio temporal de sondeos `/tmp/sondeo-ipp` (scripts propios contra sqlglot, sin datos).
