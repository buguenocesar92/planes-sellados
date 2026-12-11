Contrasté el plan con `tests/test_infra.py`, `scripts/ci.sh`, `.github/workflows/ci.yml`, los scripts que lanzan los tests, `.gitignore`, `verificar.sh` y la revisión 2.

**Lo que es correcto:**
- Las líneas citadas existen tal cual: :22, :148, :177, :202, :244, :308, :375, :431 y :478, y las 10 llamadas a `subprocess.run`.
- Hay 43 tests previos sin parametrizar, así que el total de 45 cuadra.
- `.superpowers/`, `.venv/`, `.pytest_cache/` y `__pycache__/` están ignorados (`.gitignore:4-10`), así que el paso 6 de la Tarea 2 es alcanzable.
- El candado AST funciona en 3.11: `Subscript.slice` es la expresión y las f-strings se parsean.
- El rojo sale por los 2 tests: `NameError` en el helper y `dict(os.environ` en :22.
- Ningún test existente se llama `candado` ni `entorno_minimo`, así que `-k` no arrastra otros.
- `cd-github.sh:50` no revierte el despliegue manual: con HEAD igual a `origin/main` responde «al día».

**Objeciones:**

1. **El diagnóstico describe mal cómo se filtró el secreto, y eso deja un riesgo sin nombrar.** Pytest no vuelca los locals por defecto (`showlocals` viene apagado). Lo que imprime son dos cosas:
   - Con `--tb=long`, los argumentos de cada frame: `Popen._execute_child(..., env=...)`.
   - La reescritura de `assert`, cuando `env` está dentro de la expresión: `assert _esperar(tmp_path, env, ...)` en `tests/test_infra.py:296` y `:299`.

   `scripts/ci.sh:71` corre `pytest -q tests` con el traceback por defecto (`auto`, que equivale a `long`). Ahí entran `tests/test_cicd.py:105` y `test_cd_github.py`, que siguen copiando `os.environ` (`test_cicd.py:105` lo muestra). Ahora mismo, lo único que impide que la evidencia de la Tarea 2 lleve secretos es el `env -i`.
   **Corrección:** cambiar «pytest vuelca los locals» por el mecanismo real. Y en la Regla de parada agregar: «nunca correr `scripts/ci.sh` ni `pytest` sobre `tests/` sin el prefijo `env -i …`, tampoco para diagnosticar un fallo».

2. **El chequeo de secretos del paso 8 de la Tarea 2 puede pasar aunque haya una fuga.** Solo detecta variables cuyo nombre contiene `TOKEN`, `_KEY`, `SECRET` o `PASSWORD`, con un valor de 20 caracteres o más de `[A-Za-z0-9_./+-]`. No ve, por ejemplo, `*_URL` con credenciales embebidas, `*_AUTH` o valores con `:` o `=`.
   Como todo corre bajo `env -i`, hay un criterio más firme: en la evidencia no deben aparecer nombres de variables de la sesión.
   **Corrección:** agregar un paso 9, `'! grep -qE "(ANTHROPIC_|OPENAI_|GH_TOKEN|GITHUB_TOKEN|COPILOT_|MINIMAX_API_KEY).{0,3}(: |=)" .superpowers/minimax/vig-sin-camara-r2/verificacion.txt'` con salida 0, y cambiar el criterio a «los nueve comandos». No genera falsos positivos:
   - El canario de :116 se imprime como `"ANTHROPIC_AUTH_TOKEN", "` y no casa.
   - `REQUIRED_ENV` solo aparece si un traceback largo lo imprime, y todo traceback de `test_infra.py` en este plan usa `--tb=line`.

3. **Falta comprobar el entorno antes del rojo, así que un fallo de entorno se confunde con el rojo del TDD.** Bajo `env -i` con `PATH=.venv/bin:/usr/local/bin:/usr/bin:/bin` quedan fuera `/snap/bin` y `~/.local/bin`. Si `docker` o su plugin `compose` vienen de ahí, `compose_config` (`tests/test_infra.py:21-27`, fixture `cfg`) falla. El primer comando `--rojo` lo registraría como rojo válido. El segundo (`grep "^2 failed"`) lo detecta, pero recién después de anotar evidencia engañosa.
   **Corrección:** agregar en la Tarea 1, antes del rojo, `bash $S/verificar.sh vig-sin-camara-r2 1 'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" sh -c "command -v docker && docker compose version && python -c \"import yaml, pytest\""'` con salida 0. Si falla, va a `bloqueo.md`, sin rojo previo.

4. **El candado (`test_candado_ningun_subproceso_copia_el_entorno_completo`) se puede esquivar con un alias de importación.** Solo reconoce `os.environ`/`os.getenv` si el nombre es literalmente `os`, y `subprocess.*` si el nombre es literalmente `subprocess`. `import os as _os`, `from subprocess import run` o `from os import environ as E` (este último sí se detecta) dejarían pasar una copia del entorno o un `run` sin `env=`.
   **Corrección:** agregar al test:
   ```python
   if isinstance(nodo, ast.Import) and any(a.name in ("os", "subprocess") and a.asname for a in nodo.names):
       malos.append(("alias", nodo.lineno))
   if isinstance(nodo, ast.ImportFrom) and nodo.module == "subprocess":
       malos.append(("from subprocess", nodo.lineno))
   ```
   El archivo actual no usa esas formas (`tests/test_infra.py:1-8`, `:238-240`), así que el test sigue en verde tras los reemplazos.

5. **La sección Despliegue fija `ARQUITECTO_CADENA=claude` sin respaldo verificable.** Lo justifica como «instrucción de César del 10-dic», pero choca con la cadena por defecto del CLAUDE.md global (`copilot → codex → claude → …`). El constructor no lo ejecuta, pero el coordinador lo seguirá al pie de la letra.
   **Corrección:** citar dónde quedó esa instrucción (por ejemplo, en `compuerta-apagada-20261210.md`, que hoy no la menciona) o eliminar el paréntesis y usar la cadena por defecto.

CRITICA: OBJECIONES
