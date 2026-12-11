**Revisión ronda 1 — `import-parsers-py`: aprobado, sin cambios obligatorios.**

Revisé el código, los tests y `verificacion.txt` de las 6 tareas contra el plan sellado.

- **Alcance:** los 6 commits (`ff53da0` a `1427d21`) solo tocan `data-py/**`, `tests/Generador/fixtures/import/**` y la línea indicada de `.github/workflows/data-py.yml`. No hay nada en `schemas/ir`, `generador/` ni `presets/`, y el árbol está limpio.
- **Dependencias:** `sqlglot` y `jsonschema` están solo en el extra `importer`, con los rangos exactos del plan; `dependencies` sigue siendo solo `polars`. El CI pasa a `uv sync --locked --extra importer` y ruff excluye `tests/fixtures/importer`.
- **Tests:** los archivos de tests coinciden con los del plan (solo cambia el formato de ruff) y ninguna aserción se debilitó. Las cuatro comparaciones con los dorados son exactas.
- **CLI:** `cli.py` no carga el importador al arrancar, y si falta el extra responde `extra_ausente`. Los límites de `--max-files` y `--max-bytes` y `allow_abbrev=False` en el subparser nuevo están cubiertos por tests.
- **Seguridad:**
  - El escáner nunca abre `.env*`, `*.pem`, `*.key`, `id_rsa*` ni `*.sql.gz`, y no sigue enlaces a directorios ni fuera del origen.
  - Las sentencias INSERT, COPY, UPDATE y DELETE se descartan sin leer sus valores.
  - El logger de sqlglot queda apagado mientras se usa y se restaura después.
  - Ningún aviso usa `str(exc)` ni texto del origen. Hay una excepción menor: `sql_ddl.py:76-88` lee el mensaje encadenado de sqlglot, pero solo extrae dígitos con una expresión regular y nada de ese texto llega a un aviso.
  - Los parsers de Python usan solo `ast.parse`, sin `import`, `exec` ni `eval`, y un test lo comprueba. No hay `assert` en `src`, ni red, ni secretos en el código.
- **Verificaciones:** cada tarea tiene su corrida en rojo y luego en verde, con salida 0 en pytest, ruff, mypy, bandit, `pip-audit`, Pint, Pest e `import-scan` sobre `laravel-legacy`. Los dos escáneres finales están registrados como `tarea=final` y no reportan hallazgos altos ni medios; los 25 bajos son de tamaño y complejidad de funciones.
  - Al final se volvieron a correr los comandos que regeneran los dorados, cosa que el plan pide hacer una sola vez. Como el árbol quedó limpio, los dorados no cambiaron; no tiene impacto.
  - El test de Pest termina con un warning y salida 0, sin fallos.

**Observaciones que no bloquean** (mejoras para un carril posterior):

1. `scanner.py:66-82`: el chequeo de archivos prohibidos mira el nombre del enlace, no el del archivo al que apunta. Un enlace `esquema.sql -> .env` dentro del origen terminaría abriendo el `.env`. Hoy el parser SQL lo ignoraría sin aviso, así que no se filtra nada, pero conviene aplicar también `is_forbidden(Path(entry.path).resolve().name)` cuando la entrada es un enlace.
2. `scanner.py:100-102`: se agregó un aviso `no se pudo leer, se omitió` para errores de lectura (`OSError`) que el plan no pedía. Es razonable y no cita nada del origen.

VEREDICTO: APROBADO
