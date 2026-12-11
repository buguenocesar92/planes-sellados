# Reporte: descargas-vm (descargas robustas en las VM del CI)

Worktree: `/home/cesar/ai-worktrees/ci-xeon-descargas-vm` · rama `feature/claude-descargas-vm-robustas`
Plan: `.superpowers/minimax/descargas-vm/plan.md` (base `a2f6dec`).

Estado: la revisión 1 pidió CAMBIOS; esta ronda los resolvió. Falta la aprobación del arquitecto.

## Qué quedó

| Tarea | Qué | Commit |
|---|---|---|
| 1 | apt con `Acquire::Retries` y timeouts, listas de apt conservadas, prerrequisitos de setup-php, `.curlrc` del runner | `ff34d10` |
| 2 | PHP 8.5 horneado con sus extensiones (extra no fatal) | `c0a8cec` |
| 3 | espejo local de ffmpeg-static en 127.0.0.1:8765 (extra no fatal) | `df56830` |
| 3 (corrección) | publicación del espejo con staging atómico: si falla la descarga, el sha256 o el movimiento, no queda espejo a medias | `2817b6c`, `caa0f63` |
| 4 | `docs/imagen-dorada.md`: sección «Descargas robustas (1-dic-2026)» | `9a20d62` |
| 4 (corrección) | el `.curlrc` documenta `retry-all-errors` junto a `show-error` y deja claro que no va global | `a343ba1` |

Todo en `guest/provisionar.sh` salvo la documentación. Los tres tests nuevos son copia
exacta del plan (`tests/test-descargas-apt-curl.bats`, `tests/test-php-imagen.bats`,
`tests/test-espejo-ffmpeg.bats`), más los dos que pidió la revisión.

## Qué pedía la revisión y cómo quedó

1. **`docs/imagen-dorada.md`**: el `.curlrc` se documentaba sin nombrar `retry-all-errors`
   junto a `show-error`. Ahora la lista de «qué trae la imagen» nombra las opciones reales
   (`retry`, `retry-delay`, `connect-timeout`, `speed-limit`, `speed-time`, `show-error`) y
   menciona `retry-all-errors` en la misma línea, aclarando que no entra en el `.curlrc`
   global y por qué (el final de la sección). La implementación no cambió: el test de la
   Tarea 1 exige que `retry-all-errors` NO esté en el `.curlrc` global, así que documentarlo
   como global habría sido falso. La contradicción está dentro del propio plan (el punto 1 de
   la Tarea 4 pide una cosa y el punto 7 la contraria): el código sigue el contrato sellado
   (Tarea 1) y el doc cuenta la decisión entera.
2. **Espejo parcial**: `hornear_espejo_ffmpeg` copiaba archivo por archivo al destino; una
   `install` que se caía a la mitad dejaba el primer archivo publicado y el resto no. Ahora
   arma el tag en un stage dentro de `<raiz>` y lo publica con un solo `mv` (renombrado, mismo
   disco). La limpieza va en un `trap EXIT`: si algo falla, se borra el stage y `<raiz>` queda
   sin restos. Si el tag ya estaba (horneado anterior), se aparta y se restaura si la
   publicación falla. Dos tests nuevos fuerzan la falla: el movimiento y la copia de un
   archivo.
3. **`py_compile`**: ejecutado y registrado (`verificacion.txt`, tarea 3):
   `awk "/<<.PY./{f=1;next} /^PY$/{f=0} f" guest/provisionar.sh > /tmp/espejo-binarios.py && python3 -m py_compile /tmp/espejo-binarios.py`
   → exit 0.
4. **`reporte.md`**: estaba commiteado en el repo y el plan no lo lista. Se borró del repo
   (`dca44f5`); este informe vive en `~/Dev/reports/muni/`, que es donde el flujo lo deja.

## Evidencia

Todo con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh descargas-vm <tarea> '<cmd>'`
(salida y código real en `verificacion.txt`):

- Tarea 1: rojo (`bats tests/test-descargas-apt-curl.bats`, exit 1) → verde (exit 0) → regresión
  `bats tests/test-yq-imagen.bats` (exit 0).
- Tarea 2: rojo (exit 1) → verde con los tres suites y shellcheck (exit 0).
- Tarea 3: rojo (exit 1) → verde con los cuatro suites y shellcheck (exit 0).
- Tarea 3 (corrección): rojo de los dos tests nuevos (exit 1, fallan por la razón correcta:
  el código viejo no publica y deja el primer archivo copiado) → verde (15/15).
- Tarea 3: `python3 -m py_compile` del heredoc Python (exit 0).
- Tarea 4: los `grep` del plan (exit 0).
- Final: `for t in tests/*.bats; do bats "$t" || exit 1; done && shellcheck -S warning
  guest/provisionar.sh && bash -n guest/provisionar.sh` → exit 0, **344 tests ok, 0 not ok**
  (los 34 archivos bats del repo).
- Escáneres: `red-team-fuzzer .` → exit 0 (8 archivos, 0 ALTO, 0 MEDIO);
  `universal-pattern-detector --with-semgrep .` → exit 0 (0 ALTO, 0 MEDIO, 0 BAJO).

## Notas para quien revise

1. **El test de la Tarea 1 estaba transcrito sin las barras invertidas.** La aserción del plan
   es `grep -qx 'rm -rf /tmp/\* /var/tmp/\*'`; sin las barras, `\*` es un metacarácter de BRE y
   la línea literal `rm -rf /tmp/* /var/tmp/*` nunca casa (POSIX no hace backtracking: el primer
   `p*` se come las `p` de más). El archivo del repo se copió del texto exacto del plan y el
   test pasa.
2. **`universal-pattern-detector` no analiza shell**: sus extensiones soportadas son
   `.php .ts .js .jsx .tsx .py .go .rs`, así que sobre este diff analiza 0 archivos. El que sí
   cubrió el shell fue `red-team-fuzzer` (8 archivos).
3. **Dueño del `.env` en el camino de fallo del espejo**: el `sed -i` del plan deja el archivo
   como root (GNU sed crea un temporal y renombra). No molesta: nada lo escribe como el usuario
   `runner` y el archivo queda legible (0644).
4. **`marca()` se mudó** más arriba, sin cambios, para que el horneado de PHP la vea; el del AVD
   la sigue viendo igual.
5. **El stage del espejo vive dentro de `<raiz>`** (`.espejo-en-curso.XXXXXX`, 0700) y no lo
   sirve el mirror: el patrón de URL solo acepta `/ffmpeg-static/<tag>/<nombre>`. La raíz se crea
   con `install -d -m 0755` y no con `mkdir`, para que los permisos no dependan del umask (el
   servicio corre con `DynamicUser=yes`).

## Lo que falta (no se hizo aquí, por diseño)

- Instalar la imagen en el Xeon (`sudo ~/Dev/scripts/ci-xeon/actualizar-imagen.sh` y
  `instalar-host.sh`): lo corre César, con la autorización de dev-ec que pide el doc.
- Push, merge y revisión: no son parte de este encargo.
- Fuera de alcance del plan y sin tocar: `despachador.sh`, `config.sh`, `host/`,
  `instalar-host.sh`, `actualizar-imagen.sh`, `actualizar-cache.sh`, gitleaks horneado,
  `timeout-minutes` por paso.
