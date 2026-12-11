1. **`src/xeon_rc/paneles.py:91-92, 117`** — Un `.git` con una ruta `gitdir:` que contenga NUL puede hacer que `Path.resolve()` lance `ValueError`, que no se captura; `panel_permitido` puede abortar el traspaso en vez de rechazar ese panel, contra el requisito de que cualquier fallo devuelva `False`. Rechaza explícitamente NUL en el destino y captura `ValueError` en la resolución (y en el límite de `panel_permitido`); añade una prueba con un `.git` malformado que confirme que devuelve `False` sin propagar la excepción.

VEREDICTO: CAMBIOS
