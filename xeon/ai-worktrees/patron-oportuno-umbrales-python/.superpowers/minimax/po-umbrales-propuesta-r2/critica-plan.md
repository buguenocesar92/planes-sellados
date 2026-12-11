Encontré una objeción bloqueante y una menor. Lo demás del plan lo comprobé contra el código y está bien.

**Lo que está bien**
- `src/patron_oportuno/reglas.py:52` contiene exactamente el texto que busca el `grep -F` de la Tarea 1. PHP (línea 51) y TypeScript (línea 53) siguen vacíos.
- El paso 2 de la verificación final pide lo mismo que corre el CI en `.github/workflows/ci.yml`: `pip check` en la línea 24, `ruff check src tests scripts` en la 26, y las variables `PO_FACTOR_TIEMPO`/`GIT_*` en las líneas 29-34.
- `.superpowers/` está en `/home/cesar/Dev/personal/patron-oportuno/.git/info/exclude:7`. Por eso el `verificacion.txt` que escribe `verificar.sh` (en `verificar.sh:109`) no rompe los `git status --porcelain` de la Tarea 1 ni del paso 8.
- `.venv` apunta a la copia de trabajo correcta: `_editable_impl_patron_oportuno.pth` lleva a `/home/cesar/ai-worktrees/patron-oportuno-umbrales-python/src`. Los tests y `medir` prueban esta rama y no el checkout principal.
- `medir.py:170-196` acepta todos los argumentos del paso 7, y `a_markdown` (`medir.py:127-138`) genera las líneas que el `grep -E` compara con `docs/medicion/patron-oportuno-python.md:9-15`. El paso 7 vuelve a generar la medición y la compara con el documento, así que no pasa por sí solo.
- `~/bin/carga-segura` acepta `env` como primer argumento: el filtro de `carga-segura:26` solo rechaza argumentos que empiezan con `-` o tienen forma `VAR=`. `ci-github.sh` acepta `--repo` e `--intervalo` (`ci-github.sh:20,35`) y toma `HEAD` como sha si no se lo pasan.

**Objeciones**

1. **El paso 2 de la verificación final se rompe por las comillas.** El plan pide envolver cada `<cmd>` en comillas simples (`verificar.sh … final '<cmd>'`), y el paso 2 ya lleva otras comillas simples adentro: `bash -c '.venv/bin/pip check && … && .venv/bin/pytest -q -p no:cacheprovider'`. Al envolverlo, la shell de afuera cierra la cadena justo después de `bash -c `. Entonces:
   - `verificar.sh` recibe como comando solo `… env … bash -c .venv/bin/pip`. Usa únicamente `$1` (`verificar.sh:100`), así que el resto de las palabras se descarta.
   - Los `&&` quedan sin comillas, así que `ruff` y `pytest` corren **fuera** de `verificar.sh`, sin `carga-segura` y sin dejar evidencia.
   - En `verificacion.txt` queda un `exit=` que corresponde a `pip` sin argumentos, no a la suite. Según la memoria `verificar-sh-aplana-el-comando`, un comando roto deja el par en rojo para siempre en la compuerta de entrega, o en verde sin haber probado nada.

   **Corrección exacta:** cambiar las comillas internas por dobles. El paso 2 queda así:
   `~/bin/carga-segura po12-suite -- env PO_FACTOR_TIEMPO=3 GIT_AUTHOR_NAME=ci GIT_AUTHOR_EMAIL=ci@localhost GIT_COMMITTER_NAME=ci GIT_COMMITTER_EMAIL=ci@localhost bash -c ".venv/bin/pip check && .venv/bin/ruff check src tests scripts && .venv/bin/pytest -q -p no:cacheprovider"`
   Agregar además en «Verificación final» esta regla: «ningún `<cmd>` puede contener comillas simples».

2. **(Menor) La Tarea 1 compara el hash abreviado.** `git rev-parse --short` puede devolver más de 7 caracteres si aparece un objeto ambiguo, y entonces la comparación falla sin que el código esté mal.

   **Corrección exacta:** cambiar `test "$(git rev-parse --short HEAD)" = 12cc24d` por `test "$(git rev-parse HEAD)" = "$(git rev-parse --verify 12cc24d^{commit})"`.

CRITICA: OBJECIONES
