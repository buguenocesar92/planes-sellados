## Crítica del plan `distribuidora-odoo-ci-org`

Contrasté el plan con el código real. No hay objeciones bloqueantes.

**Lo que comprobé**
1. **Diagnóstico.** Coincide con el código. `.github/workflows/tests.yml:13,15,19,37` usa tags mutables. No tiene `permissions`, `concurrency`, `timeout-minutes` ni `persist-credentials: false`. Instala pip sin versión en las líneas 25-27. `pyproject.toml:6` tiene `dependencies = []`. `Makefile:12` y `Makefile:15` definen `make test` y `make seed-validate`. `.gitignore:22` ya ignora `mappings/manifest.json`, así que es correcto quitar el upload-artifact.
2. **Rojo de la Tarea 1.** Contra el workflow actual salen exactamente 5 fallos y ningún error:
   - Falta `permissions`.
   - `actions/checkout@v4` no cumple el regex de SHA.
   - Falta el run `python -m unittest tests.test_ci_workflow -v`.
   - `concurrency` es None.
   - Falta `.github/dependabot.yml`.

   `on:` se lee como `True` y es un dict, así que no hay error ahí. No existe ningún `__init__.py` en el repo: `mappings` funciona como namespace package y `tests/` será un paquete normal, sin choque de nombres.
3. **Comando `--rojo`.** Funciona como dice el plan. Si la última línea es `FAILED (failures=5)`, `test $? -ne 0` sale con 1, y `verificar.sh:181-185` lo toma como rojo válido. Cualquier otro resultado sale con 0 y queda marcado como inválido.
4. **Verde de la Tarea 2.** El YAML propuesto cumple las 5 aserciones:
   - `persist-credentials: false` se lee como booleano `False`.
   - El comentario `# v7.0.1` no queda dentro del valor de `uses`.
   - `cancel-in-progress` se lee como el string exacto que espera el test.
   - En `pip install` solo queda el token `pyyaml==6.0.3`.
5. **Ruff.** Con las reglas por defecto (E4, E7, E9, F) y sin configuración en `pyproject.toml`, el archivo de test no da hallazgos. Todos los imports se usan.
6. **Dependabot.** Sigue el patrón de `hefesto-scaffold/.github/dependabot.yml:16-20`. Cambia `develop` por `main`, que es lo correcto porque este repo no tiene `develop`.

**Lo que no pude comprobar**
- No tengo `gh` ni red, así que no pude confirmar que existan `actions/checkout` v7.0.1 (`3d3c42e5…`) ni `actions/setup-python` v7.1.0 (`6d4fd22b…`). El plan deja esa prueba al job remoto `test` y la asigna al arquitecto, que es lo adecuado.
- Una advertencia sobre ese chequeo: `gh api repos/actions/<accion>/git/commits/<sha>` (línea 235) no prueba que el SHA venga del repo oficial. GitHub también resuelve commits de forks de la misma red, que es el problema de los commits impostores. La única prueba válida es la de la línea 18, `commits/<tag>` → sha, y el arquitecto debe tomar esa como la que manda.

**Detalles menores que no bloquean**
- Dependabot `github-actions` no actualiza `pyyaml==6.0.3`, porque está fijado dentro de un `run:`. Riesgo bajo: es una dependencia que solo usa el test de la CI.
- `timeout-minutes` se exige, pero cualquier valor lo cumple. Es aceptable.

CRITICA: SIN_OBJECIONES
