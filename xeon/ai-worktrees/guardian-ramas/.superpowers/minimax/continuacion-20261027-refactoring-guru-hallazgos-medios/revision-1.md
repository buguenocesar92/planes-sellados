No hay cambios que pedir. La implementación coincide con el plan v2 en todos los puntos.

**Código** (`audit-ecosistema-patrones.py:302-334`)
- `_dentro_de` quedó tal como pide el plan. Resuelve la ruta y compara con `is_relative_to`. Si la ruta no se puede resolver, captura `OSError`, `RuntimeError` y `ValueError` y devuelve `None`.
- En `construir_repos` ya no está `raiz_lexica` ni el `.resolve()` que venía después. La `ruta` que llega a `declarados` y a `Repo(...)` es exactamente la que devuelve `_dentro_de`, así que no se vuelve a resolver tras la comprobación.
- El AVISO muestra el `path:` con `!r` y no revela el destino del symlink.
- El diff no toca nada más en el auditor: ni M2, ni `escanear_repos`, ni `main`, ni firmas. Criterio 6 cumplido.

**Seguridad**
- El bypass por symlink queda cerrado: un enlace dentro de la raíz que apunta fuera se rechaza al comparar la ruta ya resuelta.
- Un byte nulo o un bucle de symlinks ya no tumban el auditor: se descartan con AVISO.
- No aparecen cadenas `"git"` en el auditor ni secretos.
- El TOCTOU residual estaba declarado fuera de alcance.

**Tests** (`tests/test_audit_ecosistema.py:913-995`)
- Solo se sustituyó `TestConfinamientoManifiesto`, con el texto literal del plan.
- Los tests comprueban el comportamiento de verdad:
  - el número de invocaciones del detector;
  - las rutas exactas que recibe (las resueltas `repo-ok` e `interno`);
  - qué filas se generan;
  - el texto exacto del AVISO de `enlace`, sin el destino;
  - para el byte nulo: AVISO con `\x00` escapado, ningún `\x00` crudo en stderr, exit 0 y ningún Traceback.

**Verificaciones** (`verificacion.txt:380-465`)
- **ROJO**: 2 fallos, los que preveía el plan (`3 != 2` y `1 != 0` con `ValueError: embedded null byte`). La traza apunta a la línea 330 antigua, lo que confirma que se escribieron los tests antes del fix.
- **VERDE**: `Ran 2 tests` OK y `Ran 33 tests` OK.
- **Greps**: `raiz_lexica exit=1`, `git exit=1` y `2` llamadas a `_dentro_de(`. Coinciden con el código que leí.
- **Suite completa**: `Ran 110 tests` OK.
- **Reproducción del symlink**: salen las 4 líneas esperadas y ninguna fila `repo-enlace`.
- **Cierre**: `0 ALTO, 0 MEDIO`, exit=0, y 3 BAJO que ya existían antes.

**Commits** (`log.txt`): 2 commits locales, `ea4a1b5` (código y tests) y `766c940` (`verificacion.txt`). `catalog.json` está modificado, sin stage y sin revertir, como pide el plan.

Tres detalles que no bloquean la aprobación:
- En la salida del detector de cierre, el hallazgo [3] no tiene su línea `ref:`. Parece salida recortada; los datos que importan (0 ALTO, 0 MEDIO, exit=0) sí están.
- El caso del bucle de symlinks está cubierto por el `except`, pero no tiene test. El plan tampoco lo pedía.
- El detector de cierre dice que analizó "1 archivos", no 2. Seguramente deja fuera los archivos de test, pero `verificacion.txt` no lo confirma.

VEREDICTO: APROBADO
