Revisé el plan contra el repo y no encontré nada que bloquee. Lo comprobé así:

- **Diagnóstico.** No existe `.github/`, así que no hay CI. `mappings/test_import.py` importa solo `import_to_odoo` (`mappings/import_to_odoo.py:10-15`), que usa únicamente la biblioteca estándar; por eso basta con `pytest==9.0.2 pyyaml==6.0.3`. `tests/` contiene solo `tests/test_seed.test.mjs`, que lee `seed/soporte.state.json`. Ese archivo existe y `.gitignore:10` no lo excluye.
- **Comando en rojo de la Tarea 1.** Cumple lo que pide `verificar.sh:181-185`: falla solo si hay 7 fallos, y si `ruff` falla sale 0, con lo que no cuenta como rojo. Los 6 tests que leen `tests.yml` lanzan `FileNotFoundError` y el de dependabot falla en `assertTrue(is_file)`. Con `unittest.TestCase`, pytest cuenta los 7 como `failed`, así que la cadena `^7 failed in ` aparece.
- **Ruff.** El repo no tiene configuración de ruff (ningún `*.toml`), así que se aplican las reglas por defecto. Los cuatro imports del test (`re`, `unittest`, `Path`, `yaml`) se usan; no veo un F401.
- **Comprobación de árbol limpio de la Tarea 2.** `.superpowers/` y `__pycache__/` están ignorados (`.gitignore:5,12`), y `--untracked-files=all` lista los dos YAML por separado. El filtro funciona.
- **Workflow frente al test.** El YAML de la Tarea 2 cumple los 7 asertos. Los textos de `run` coinciden exactamente después de `strip()`. `on:` se lee como `True`, y eso está cubierto en la línea 146 del test. `cancel-in-progress` y `group` son cadenas literales que coinciden.
- **Escaneo final.** `escaneres.txt` queda dentro de `.superpowers/`, que está ignorada. Su nombre no coincide con `verificacion*`, así que la compuerta de entrega no lo trata como evidencia duplicada. El código de salida es el peor de los dos escáneres.
- **Seguridad.** El checkout usa `persist-credentials: false`, los permisos son `contents: read` y los triggers son solo `push` y `pull_request` (no `pull_request_target`). Las acciones están fijadas por SHA y ningún `run` contiene `${{ github.event`. No veo inyección, SSRF ni secretos.

Hay una limitación que el plan ya cubre: el test no puede comprobar sin red que cada SHA corresponda a su tag. Esa comprobación está en el paso 1 de «Después», que hace quien publique antes del push.

CRITICA: SIN_OBJECIONES
