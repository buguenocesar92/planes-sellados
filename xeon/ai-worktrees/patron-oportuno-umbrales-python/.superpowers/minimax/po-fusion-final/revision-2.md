**Revisión de po-fusion-final (ronda 2): aprobada.** Revisé el diff completo desde `afab901` contra el plan sellado, y la salida de `verificacion.txt` la contrasté con el código y los tests en lugar de darla por buena. No encontré ningún defecto que bloquee la aprobación.

**Plan, punto por punto**
- **Fusiones:** `ec16e70` tiene como padres `afab901` y `21e8a75`, y `c5b575f` tiene como padres `ec16e70` y `f4203cf`. Los mensajes están en español. La comprobación de SHA y de ancestros sale con 0 al final de `verificacion.txt` (líneas 735-736).
- **`pyproject.toml`:** están las tres gramáticas fijadas, el script `patron-oportuno` y el extra `dev` con `ruff==0.12.12` y su comentario. La versión es 0.1.0.
- **`cli.py`:** tiene los cuatro subcomandos (`medidas`, `revisar`, `hook`, `diagnostico`). El extractor solo se elige con `extractor_para` (líneas 45 y 69), y no hay ninguna variable `extraer` ni `_EXTRACTORES`.
- **`tests/test_cli.py`:** conserva los tests de los dos lados (TypeScript/TSX de la integración, Python y PHP de la otra rama).
- **`lenguajes.py`:** importar el módulo no carga nada; cada extractor se importa recién cuando se pide. Se mantienen la firma y el valor por defecto `php.extraer`. Se eliminó `ESTRATEGIAS` y ya no hay referencias a ella en los tests (`tests/test_lenguajes.py` solo usa `extractor_para`).
- **`hook.py`:**
  - `EXTENSIONES` (línea 42) y `excluida` (líneas 69-74) cubren los nombres de test y `.d.ts` que pide el plan.
  - Los imports perezosos están en `hook.py:185-188` y `flanco.py:476-479`.
  - La comprobación de medición obsoleta (`hook.py:233-250`) está dentro del candado, después de `aplicar_flanco` y justo antes de `guardar`. Compara inodo, `mtime_ns` y el hash del contenido releído. Si falla, registra `medicion_vieja`, no guarda y devuelve `""`.
  - El inodo y el `mtime` se toman después de leer el archivo. Si cambia entre la lectura y ese `stat`, el hash no coincide y la medición también se descarta, así que es seguro.
- **Manifiesto y versión:** la descripción nombra PHP, Python y TypeScript. La versión 0.1.0 coincide en `pyproject.toml`, `__init__.py` y `plugin.json`, y `tests/test_medir.py:154` espera `Versión: 0.1.0`.
- **Ajuste heredado:** `tests/test_flanco.py:202` usa un fragmento de 6 sentencias; `reglas.py` no se tocó.

**Tests:** `tests/test_fusion_final.py` coincide con el plan. Solo se quitaron dos líneas `datos = …` que el plan repetía sin efecto. Los tests de carrera (mismo `mtime`, cambio después de `aplicar_flanco`, otro inodo y borrado) comparan el estado byte a byte. Los de imports perezosos corren en un proceso aparte. `conftest.py` ya traía el parámetro `nombre` desde la rama del hook.

**Alcance:** en el diff de `src/` solo aparecen los archivos que traen las ramas y los que el plan manda editar. `reglas.py`, `php.py`, `typescript.py`, `predictor.py`, `medir.py`, `linea_base.py`, `seguro.py`, el corpus y `docs/medicion` no cambian.

**Seguridad:** no hay ninguna entrada nueva que decida a qué host o ruta se conecta. El módulo a importar sale de un mapeo fijo por extensión, y las llamadas a git siguen protegidas igual que en la rama aprobada. No hay secretos en el diff.

**Verificaciones:** coinciden con lo que pide el plan.
- `pytest -q`: 315 passed, con la instalación previa del extra `dev`.
- `ruff check` sobre los archivos listados: limpio.
- `red-team-fuzzer`: 0 hallazgos.
- `universal-pattern-detector`: 0 altos y 0 medios; los 14 bajos son olores de código heredados de las ramas.
- Los dos `grep` de criterio no devuelven nada.

**Dos observaciones que no bloquean:**
1. `verificacion.txt`, líneas 1-2 y 433-434: MiniMax editó a mano los marcadores `###` de un comando defectuoso (`test … = 21e8a75*`) para sacarlos del registro. Lo dejó anotado y la comprobación correcta sale con 0 en las líneas 735-736. Aun así, editar el registro a mano le quita valor como evidencia, y no debería repetirse.
2. `bloqueo.md` quedó guardado en `c9b4d6b` y solo está borrado en la copia de trabajo, sin commit. Hay que hacer commit del borrado al cerrar, junto con `plan.md` y `revision-1.md`, para que el historial no muestre un bloqueo que ya no existe.

VEREDICTO: APROBADO
