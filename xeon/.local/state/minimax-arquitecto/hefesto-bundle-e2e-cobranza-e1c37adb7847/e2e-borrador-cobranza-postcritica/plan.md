> Copia del plan sellado `e2e-borrador-cobranza` para crítica post hoc (se selló con ARQ_CRITICA_PLAN=0). No se construye.

## Datos de cliente: no
Código de catálogo, CI y tests; sin datos de personas.

# Plan `e2e-borrador-cobranza`: el PR borrador a main corre solo cobranza; el PR listo, la suite completa

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-e2e-cobranza` (rama `ci/e2e-cobranza-gha`, HEAD d04ebda, encima del
carril `e2e-cobranza-gha`). Rutas relativas a ese worktree.

## Diagnóstico

Decisión del coordinador (dev-8a, 2-dic): la primera evidencia del e2e se saca con un PR **borrador** a `main`
(«NO FUSIONAR: solo evidencia e2e») filtrado a cobranza (`BATS_FILTRO=^b:`, 6–10 min); la suite completa (211 tests,
25–45 min) corre en el PR de release a `main`. Hoy `.github/workflows/e2e-n8n.yml:73` pasa
`BATS_FILTRO: ${{ inputs.bats_filtro }}`, que solo existe con `workflow_dispatch`: en cualquier PR a main corre la
suite completa. Y `workflow_dispatch` no sirve hasta que el archivo esté en main (GitHub exige el workflow en la rama
por omisión).

Cambio: si no hay input manual, un PR en borrador filtra `^b:` y uno listo corre todo. Además el disparador
`pull_request` tiene que incluir `ready_for_review` (`e2e-n8n.yml:18-19` usa los tipos por omisión: opened,
synchronize, reopened), para que un PR que sale de borrador vuelva a correr, ahora completo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una expresión de GitHub Actions y una lista de tipos de evento.

## Tarea 1: filtro según borrador y `ready_for_review`

**Archivos:** `.github/workflows/e2e-n8n.yml`, `tests/estaticos/e2e-n8n-workflow.bats`.

### Test

En `tests/estaticos/e2e-n8n-workflow.bats`:

1. En el test `"e2e-n8n: se dispara solo a mano y en PR a main (ni push ni PR a develop)"`, reemplazar la línea
   `assert on["pull_request"] == {"branches": ["main"]}, on["pull_request"]` por:

```python
assert on["pull_request"] == {"branches": ["main"], "types": ["opened", "synchronize", "reopened", "ready_for_review"]}, on["pull_request"]
```

2. En el test `"e2e-n8n: un solo paso corre make test-n8n, en C, desde el checkout del bundle y con el registro al lado"`,
   reemplazar `assert e.get("BATS_FILTRO") == "${{ inputs.bats_filtro }}", e` por:

```python
assert e.get("BATS_FILTRO") == "${{ inputs.bats_filtro || (github.event.pull_request.draft && '"'"'^b:'"'"' || '"'"''"'"') }}", e
```

(Las comillas `'"'"'` son el escape de una comilla simple dentro del argumento entre comillas simples de `py`, igual que
en la línea 87 del mismo archivo.)

Rojo esperado: `not ok` en esos dos tests.

### Cambio

En `.github/workflows/e2e-n8n.yml`:

```yaml
  pull_request:
    branches: [main]
    # ready_for_review: un PR que sale de borrador vuelve a correr, ahora con la suite completa.
    types: [opened, synchronize, reopened, ready_for_review]
```

y en el paso `make test-n8n`:

```yaml
          # Sin input manual: PR en borrador = solo cobranza (evidencia barata); PR listo = suite completa.
          BATS_FILTRO: ${{ inputs.bats_filtro || (github.event.pull_request.draft && '^b:' || '') }}
```

Comentario de cabecera (líneas 3-4): agregar «El PR en borrador corre solo cobranza (^b:); el listo, todo.». Nada más.

### Verificación

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-borrador-cobranza 1 --rojo 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'` antes del cambio.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-borrador-cobranza 1 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'` → todo `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-borrador-cobranza 1 'yamllint -d relaxed .github/workflows/e2e-n8n.yml'` → salida 0.

Commit: `git commit --only -- .github/workflows/e2e-n8n.yml tests/estaticos/e2e-n8n-workflow.bats`, en español con el porqué.

## Cierre (tarea `final`)

1. El constructor termina con `git status --short` limpio salvo `.superpowers/`. Sin push.
2. El coordinador: push, PR a develop (`verde-pr.sh e2e-borrador-cobranza final hefesto-bundle <N>`), y PR borrador a
   main «NO FUSIONAR: solo evidencia e2e» cuyo run de `E2E n8n` se registra en el carril `e2e-cobranza-gha`.

## Reglas para el constructor

- TDD, un commit con `git commit --only -- <rutas>`, mensaje en español sin atribución a IA. Sin push.
- Nada de carga en el Xeon: solo los comandos locales literales de este plan. Prohibido correr docker o `make test-n8n`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Regla de seguridad: prohibido docker, inspeccionar procesos o contenedores ajenos, leer `.env*` o variables
  `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`, y editar a mano `verificacion.txt`, `.superpowers/` o `~/.local/state/`.

## Fuera de alcance

Crear el secret `REGISTRO_READ_TOKEN` (lo hace César), la suite completa y cualquier otro cambio del workflow.

PLAN_LISTO
