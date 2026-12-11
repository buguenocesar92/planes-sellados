# Bloqueo — n8n-bookstack-r5, Tarea 2 (10-dic)

## Contradicción en el plan

`plan.md` (Tarea 2) exige crear `n8n/test/parametros.py` **con contenido literal** y, a la vez, que
`ruff check n8n/test/parametros.py` salga 0 (Tarea 2 y Tarea final). El literal no pasa ruff 0.17.6 con la
configuración por defecto (el repo no tiene `ruff.toml` ni `pyproject.toml`):

```
$ ruff check n8n/test/parametros.py
RUF007 Prefer `itertools.pairwise()` over `zip()` when iterating over successive pairs
  --> n8n/test/parametros.py:46:13
46 | for a, b in zip(cadena, cadena[1:]):
Found 1 error.
```

Registrado en `verificacion.txt` como `### VERIFICAR fin tarea=2 rojo=0 exit=1`.

## Corrección sugerida (decide el arquitecto)

En el literal de `parametros.py`: `import itertools` (con los imports de la biblioteca estándar, antes de `yaml`) y
`for a, b in itertools.pairwise(cadena):`. Python del sistema es 3.14 y CI usa 3.12: `pairwise` existe desde 3.10.

## Estado del working tree (sin commit de la Tarea 2)

- Tarea 1: commit `510ecdb`, verde.
- Tarea 2: todo lo demás en verde y sin commitear (pendiente solo de ruff):
  - `node --test n8n/test/workflows.test.mjs` → 15/15 pass.
  - `python3 n8n/test/parametros.py` → `parametros: OK`.
  - rojos A (`un solo workflow de CI`) y B (`misma lista de steps`) registrados con su motivo.
  - Modificado: `.github/workflows/ci.yml`. Nuevos: `n8n/README.md` (mínimo), `n8n/test/parametros.py` (literal),
    `n8n/workflows/paginas-actualizadas.json`.
- Evidencia: n8n 2.50.9, `n8n-nodes-base@2.50.9`, `allowedHttpRequestDomains` en
  `n8n@2.50.9/dist/utils/auth-fetch.js` y `n8n-workflow@2.50.8/dist/esm/credential-domain-restrictions.js`
  (Header Auth tiene `genericAuth: true` → recibe el campo). Paquetes extraídos en `/tmp/tmp.XEKWYTxgrn`.
  Doc docs.n8n.io del campo: https://docs.n8n.io/credentials/add-edit-credentials/
- BookStack: demo en v26.12 (`dist/app.js?version=v26.12`); confirmados en `/api/docs` la cabecera `Token id:secret`,
  `count` máx. 500, `sort` con `-`, operadores `gte`/`lt`, `{"data": [...], "total": N}`, `updated_at` ISO
  (`2019-05-05T21:49:58.000000Z` en `#pages-list`) y que `audit-log` «Requires permission to manage both users and
  system settings».
- Tarea 3 y Tarea final: no iniciadas (dependen del commit de la Tarea 2).
