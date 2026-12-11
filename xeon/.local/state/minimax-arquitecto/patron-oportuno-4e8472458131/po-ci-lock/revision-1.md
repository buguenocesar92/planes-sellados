Ya revisé la ronda 1 de `po-ci-lock` contra el plan sellado: diff, código, tests y `verificacion.txt`. El trabajo cumple el plan y no encontré nada que corregir.

**Tarea 1: el lock y el script para regenerarlo**
- `requirements-build.in` es idéntico a la especificación.
- `scripts/actualizar_lock.sh:1-18` coincide línea por línea con el plan: `set -euo pipefail`, `cd` a la raíz, `${UV:-uv}` y `"$@"` al final.
- `requirements-ci.txt` tiene todos los pines que pide el plan, cada uno con `--hash=sha256:`: `mcp==2.3.0`, `ruff==0.12.12`, `tree-sitter==0.26.1`, `hatchling==1.33.0`, `editables==0.6` y `pip==26.3`. La cabecera cita `#    scripts/actualizar_lock.sh` y no hay rutas absolutas. Los comentarios `# via` apuntan a archivos relativos, lo que indica que el lock salió del script y no se editó a mano.
- `tests/test_lock_ci.py:1-120` es el texto literal del plan. Los tests prueban comportamiento real: leen el lock completo, cruzan los especificadores de `pyproject.toml` y ejecutan el script con un uv falso para comprobar los argumentos, el directorio de trabajo y que el código de salida se propaga.

**Tarea 2: el CI instala solo desde el lock**
- En `.github/workflows/ci.yml:22-24` están las tres líneas pedidas y en el orden pedido.
- Desaparecieron `--upgrade pip` y `".[dev,mcp]"`. El resto del workflow queda igual: permisos, checkout fijado por SHA con `persist-credentials: false`, `PO_FACTOR_TIEMPO` y las cuatro variables `GIT_*`.
- `tests/test_ci.py` suma los cuatro tests del plan, con `import re` y sin tocar los dos tests anteriores.

**Tarea 3: README**
- La sección `### Dependencias fijadas del CI` (`README.md:171-187`) va donde indica el plan, con el texto literal y sin la palabra prohibida.
- El test nuevo está al final de `tests/test_lock_ci.py`.

**Verificaciones**
- Los comandos registrados en `verificacion.txt` coinciden con los del plan.
- Los tres rojos fallan con exit 1 por la causa esperada (falta el archivo o falta el texto).
- Los verdes salen con exit 0: suite completa con 922 tests, ruff y shellcheck limpios, los dos escáneres sin hallazgos (`red-team-fuzzer` y `universal-pattern-detector`, ambos con `--base f65adde`) y el venv limpio con `pip check` y 19 tests pasando.
- El conteo de tests es coherente con el diff: 14 en Tarea 1, 20 en Tarea 2 y 24 en Tarea 3.

**Seguridad y alcance**
- El cambio refuerza la cadena de suministro con hashes obligatorios, solo wheels y la instalación del paquete con `--no-index`.
- No hay secretos ni entradas controladas desde fuera.
- Solo cambiaron los archivos del plan y la evidencia bajo `.superpowers/`. `pyproject.toml`, `cd_deploy.sh` e `install_cd.sh` no se tocaron.

Una observación que no bloquea: `universal-pattern-detector` dice "0 archivos analizados", aunque el diff incluye `.py`, mientras que `red-team-fuzzer` analizó 11. El plan solo exige exit 0, que sí se cumple, pero conviene revisar el filtro de ese escáner aparte.

VEREDICTO: APROBADO
