**Revisión ronda 1 — rc-venv-python**

Sin ítems de cambios: el diff cumple el plan sellado.

**Tarea 1**
- `.python-version` contiene `3.12` más salto de línea.
- `install.sh:42` y `install.sh:44` tienen las dos llamadas de `uv sync` literalmente como pide el contrato; la forma antigua sin `--managed-python` ya no aparece.
- `tests/test_python_fijado.py` es idéntico al del plan, y `test_install_sincroniza_con_python_gestionado` está agregado tal cual.
- `README.md` explica el Python 3.12 gestionado por uv y por qué una actualización del sistema no lo rompe.
- El diff no toca `uv.lock`, `pyproject.toml` ni `.github/`.

**Tarea 2**
- `install.sh:17` declara `PYTHON_VENV` junto a las otras variables y `install.sh:26` la resuelve después de calcular `REPO`.
- La comprobación (`install.sh:77-79`) es literal a la del plan y está justo después del bucle `for separador` y antes de `install -d "$HOME/.config/systemd/user"`. Ninguna unidad se renderiza ni se reinicia sobre un entorno roto.
- La cabecera de `install.sh` está actualizada.
- Los dos tests nuevos son idénticos a los del plan y prueban comportamiento real: el intérprete roto da salida 1 sin `daemon-reload` ni unidad escrita, y el espía confirma la invocación con `-P`.

**Verificación (`verificacion.txt`, contrastada con el diff)**
- Tarea 1 en rojo: fallan los 4 tests esperados y pasa la guardia; en verde, 16 pasan.
- Tarea 2 en rojo: fallan los 2 tests nuevos, y el log de llamadas ya muestra `--managed-python`, coherente con el orden de commits; en verde, 18 pasan.
- Final: 370 tests pasan, ruff y shellcheck limpios, ambos escáneres con salida 0.

**Seguridad y alcance**
- No hay secretos, ni inyección nueva. `PYTHON_VENV` es una variable de entorno del propio usuario, con la misma confianza que `UV` o `SYSTEMCTL`, y va entre comillas.
- No hay cambios fuera de alcance.

**Observaciones que no bloquean**
- `universal-pattern-detector` reporta «0 archivos analizados» aunque su salida es 0, así que no aporta evidencia sobre este diff. `red-team-fuzzer` sí analizó 8 archivos.
- Hay un tercer commit (`4317c13`) que solo reubica el párrafo del README. Está dentro de los archivos de la tarea 1, aunque el plan pedía un commit por tarea.
- Los tests existentes de `test_install.py` ahora dependen de que exista `.venv` en el repo. El CI lo cubre porque corre `uv sync --frozen` antes de las pruebas.

VEREDICTO: APROBADO
