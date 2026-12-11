# Crítica del plan `traductor-e1-integracion`

Revisé el plan contra el código de la rama: `data-py/pyproject.toml`, `.github/workflows/data-py.yml`, `.github/workflows/ci.yml:199-210`, `tests/Generador/CiDelNucleoTest.php`, `tests/Generador/ImportadorNoViajaAProyectosTest.php`, `tests/Generador/Importador/CiInstalaUvTest.php`, `data-py/tests/traductor/conftest.py` y `ci-github.sh`. Estas partes están bien:
- Las rutas de los tests existen.
- `ordenesDe` devuelve una cadena, así que `->not->toContain('--all-extras')` funciona.
- `--theirs` durante el `merge` corresponde a develop.
- Las opciones `--repo` y `--sha` existen en `ci-github.sh`.

## Objeciones

1. **Hay un test que choca con otro y el plan no lo anticipa.** `tests/Generador/ImportadorNoViajaAProyectosTest.php:55-57` en HEAD exige `toContain('uv sync --locked --all-extras')`. El paso 7 del plan obliga a `CiDelNucleoTest` a lo contrario (`->not->toContain('--all-extras')`). El plan dice que este archivo "se auto-fusiona sin conflicto (verificar igual)", pero no dice cómo debe quedar esa aserción. Si develop no tocó esa línea, `e1i-1-ci` sale en rojo. El constructor entraría entonces en la vía de "conflicto semántico", que mete el arreglo en un commit aparte después de la fusión, cuando en realidad es parte de la resolución.
   **Corrección:** agregar al paso 2b una medición previa, `git show 8b0321ca:tests/Generador/ImportadorNoViajaAProyectosTest.php | grep -n "uv sync"`. Fijar en la Tarea 1 el literal final de esa aserción: `toContain('uv sync --locked --extra requerimientos --extra importer --extra traductor')` o el de develop si es un subconjunto. Agregar una línea de verificación: `! grep -n -- '--all-extras' tests/Generador/ImportadorNoViajaAProyectosTest.php && echo importador-sin-all-extras`.

2. **Falta revisar el efecto en los proyectos generados.** `data-py.yml` y `data-py/pyproject.toml` se copian a los proyectos generados con el preset `polars` (lo muestra `ImportadorNoViajaAProyectosTest.php:20,44`). Con el paso 4, cada proyecto generado instalaría `tree-sitter` en su CI, justo lo que develop quiso evitar en ff53da04. Si el preset quita del `pyproject` copiado los extras `traductor` o `importer`, entonces `uv sync --locked --extra traductor` falla en el proyecto generado. El seed del test es `"[project]\n"`, así que no detecta ese caso.
   **Corrección:** antes de fijar el paso 4, leer la operación del preset `polars` sobre `data-py/pyproject.toml` y `data-py.yml` y anotar en el Diagnóstico la ruta y línea donde se ve. Además, que una línea de verificación genere un proyecto `polars` en un directorio temporal (`php bin/scaffold new --desde=<json con post todo false>`). Esa línea debe comprobar que el `pyproject` generado declara todos los extras que nombra su `data-py.yml`, o que el preset reescribe el comando. Si el traductor no viaja, la alternativa es que el preset quite `--extra traductor`; eso lo decide el arquitecto y no el constructor.

3. **La verificación en GitHub (línea 266) no funcionaría.** `'bash $S/ci-github.sh …'` va entre comillas simples, así que `$S` recién se expande dentro del `bash` de `verificar.sh`. `S` es una variable de la shell que no está exportada, por lo que el comando queda como `bash /ci-github.sh` y sale distinto de 0. Además, `<HEAD>` es un marcador sin resolver.
   **Corrección:** usar `'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha '"$(git -C <ruta> rev-parse HEAD)"`, o `export S=…` en las Reglas.

4. **Se mezclan dos versiones de uv.** El lock se regenera y se valida con uv 0.13.8 (pasos 6 y 10 y `e1i-1-lock013`). Pero `e1i-1-py`, `ruff`, `fmt`, `mypy`, `audit` y `e1i-f-bandit` corren `uv run --no-sync` con el uv local 0.13.5, sobre un venv sincronizado por 0.13.8. No es lo que corre el CI, y si cambia la revisión del formato del lock, el error es poco claro.
   **Corrección:** en esas seis líneas usar `uvx --from uv==0.13.8 uv run --no-sync …`, con las mismas etiquetas de `carga-segura`.

5. **Los escáneres de la tarea final pueden bloquear el plan sin salida.** `3799064c..HEAD` incluye los cientos de archivos de código que trae develop (493 commits). Cualquier hallazgo alto en código de develop, que ya fue revisado allá, detiene el plan, porque el mismo plan prohíbe corregir código de develop.
   **Corrección:** acotar los escáneres a los archivos de código que difieren de develop después de la fusión, `git diff --name-only --diff-filter=ACMR -z 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD -- …`. Ese es el código de la rama, que es lo que esta PR aporta. Y decir de forma explícita que un hallazgo en un archivo que es idéntico al de develop no aplica.

6. **`pyproject-igual-a-develop-mas-traductor` no valida `importer`.** La línea compara los diccionarios de `tomllib`, que ignoran la sangría, y la sangría la cubre `pyproject-ok`. Pero el paso 5 escribe `importer` "tal cual develop" sin que el arquitecto lo haya medido: si develop tiene otro contenido (otra cota o un paquete más), el literal del paso 5 contradice la verificación y el constructor queda entre los dos.
   **Corrección:** en el paso 5, decir que `requerimientos` e `importer` se copian byte a byte de `git show 8b0321ca:data-py/pyproject.toml`, y que el literal del plan es solo orientativo. La verificación ya hace cumplir eso.

CRITICA: OBJECIONES
