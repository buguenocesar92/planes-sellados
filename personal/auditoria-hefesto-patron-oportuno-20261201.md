# Auditoría patron-oportuno (1-dic-2026)
Rama y commit auditados: `origin/develop` @ `dda0de9` («Release: lock por hash y observabilidad del hook (#14)»),
worktree `~/ai-worktrees/auditoria-20261201/patron-oportuno`. Repo privado.
· Stack: Python ≥3.10, tree-sitter 0.26 (PHP/Python/TS), SDK `mcp==2.3.0` (opcional), plugin de Claude Code
(hook `PostToolUse` + servidor MCP stdio), CD por `scripts/cd_deploy.sh` con `uv`.
· Qué hace: mide los archivos editados por el agente y avisa oportunidades de refactor (Extract Method, objeto
parámetro, Strategy…); expone `revisar_cambio`, `explicar` y `silenciar` por MCP.
· Toca: auth no / cobro no / datos personales no (sí lee código local y rutas del usuario).

Alcance leído: `plugin/**` (manifiesto, `.mcp.json`, `hooks.json`), `src/patron_oportuno/mcp_servidor.py`,
`herramientas.py` completo, `flanco.py` (ejecución de git: `argv_git`, `entorno_git`, `correr_git*`, `info_git`,
`worktree_coherente`), `revision.py` (resolución de rutas, saneo de salida, git acotado), `reglas.py` (construcción de
mensajes y `sanear`), `hook.py` (salida `additionalContext`, rutas), `estado.py` (`dir_datos`, claves),
`silencio.py` (rutas), `cli.py` (`main_silenciar`), `linea_base.py`, `scripts/cd_deploy.sh` (pasos 3–11),
`.github/workflows/ci.yml`, `pyproject.toml`, `requirements-ci.txt`; barrido de secretos en el historial completo.
No se leyó: los extractores `php.py`/`python.py`/`typescript.py` en detalle (solo su papel), `seguro.py` línea por línea
(se leyó la estrategia `openat` sin seguir enlaces), `diagnostico.py`, `presupuesto.py`, el corpus, docs y tests.
Accesibilidad: no aplica (sin interfaz). Nada se ejecutó.

## Hallazgos

### [MEDIA] PO-01 El CD instala dependencias transitivas sin fijar ni hashes: lo desplegado no es lo que probó el CI
- Categoría: seguridad (cadena de suministro)
- Dónde: `scripts/cd_deploy.sh:311` (`uv pip install --python "$NUEVO/bin/python" "$TMP/src[mcp]"`); contraste con
  `.github/workflows/ci.yml` paso «Entorno» (`pip install --require-hashes --no-deps -r requirements-ci.txt`) y
  `pyproject.toml` (solo fija las dependencias directas: `tree-sitter*`, `mcp==2.3.0`).
- Vector: en cada despliegue `uv` resuelve contra PyPI la última versión permitida de todo el árbol de `mcp`
  (pydantic, starlette, uvicorn, httpx, anyio…) y del backend de build. Un paquete transitivo comprometido o una versión
  nueva rota entra al venv que ejecutan el hook (en cada Write/Edit de todas las sesiones) y el servidor MCP, sin haber
  pasado por el CI que sí usa el lock con hashes. El humo del paso 11 no detecta código malicioso.
- Test que lo reproduce (pytest, en el estilo de `tests/test_cd_deploy.py`, con `uv` simulado que registra argv):
  ```python
  def test_cd_instala_desde_lock_con_hashes(cd_sim):
      cd_sim.ejecutar()
      argv = cd_sim.llamadas("uv", "pip", "install")[0]
      assert "--require-hashes" in argv and any(a.endswith(".txt") for a in argv)  # hoy: solo "$TMP/src[mcp]"
  ```
- Arreglo sugerido: generar un `requirements-runtime.txt` con hashes (`uv pip compile --generate-hashes` de `.[mcp]`) e
  instalar con `uv pip install --require-hashes -r … && uv pip install --no-deps "$TMP/src"`; fijar también el backend
  de build (`requirements-build.in` ya existe: compilarlo con hashes y usar `--no-build-isolation`).

### [BAJA] PO-02 Logs de los constructores versionados en el repo
- Categoría: seguridad (higiene / divulgación)
- Dónde: `.superpowers/minimax/**` — ~2,4 MB de `construccion-*.log`, `mm-*.log`, `revisar-*.log`, `verificacion.txt`;
  84 archivos contienen rutas absolutas del equipo (`/home/…`).
- Vector: hoy el repo es privado y no se encontraron secretos (barrido de `ghp_`, `github_pat_`, `sk-`, `AKIA`, JWT,
  claves privadas en todo el historial: solo una mención textual en un comentario). Si el repo se publica o se
  comparte, divulga estructura interna del equipo, nombres de repos y prompts de trabajo; y es el lugar natural donde un
  token impreso por un constructor quedaría versionado.
- Test: `git ls-files .superpowers | grep -E '\.log$'` debe quedar vacío (hoy no).
- Arreglo sugerido: `.superpowers/**/*.log` al `.gitignore` y sacar los existentes del índice (conservar `plan.md` y
  `revision-*.md` si se quieren como trazabilidad).

### [BAJA] PO-03 `linea_base.predecir` ejecuta un binario elegido por variable de entorno con el PATH heredado
- Categoría: seguridad (endurecimiento; herramienta de medición, no la ruta del plugin)
- Dónde: `src/patron_oportuno/linea_base.py:20-33` (`PO_DETECTOR_ANTIGUO` o `universal-pattern-detector` resuelto por el
  `PATH` heredado).
- Vector: solo lo usa la medición de corpus (`medir.py`), no el hook ni el MCP. Si alguien la corre dentro de un repo
  ajeno con `PATH` que incluya `.`/directorios del repo, ejecutaría un binario plantado. Impacto acotado.
- Test: con `PATH=<tmp con script falso>` y sin `PO_DETECTOR_ANTIGUO`, `predecir()` no debe ejecutar el script del tmp.
- Arreglo sugerido: resolver el detector con `shutil.which(..., path="/usr/bin:/bin:~/.local/bin")` explícito, igual que
  `git_por_defecto()`.

## Por confirmar
- `seguro.py` y los extractores no se leyeron completos: la protección contra TOCTOU (archivo sustituido por un enlace
  entre `_resolver` en el proceso MCP y la lectura en el subproceso) depende de que `leer_fuente` abra con
  `O_NOFOLLOW` componente a componente; el fragmento leído (`os.open` encadenado con `dir_fd`) indica que sí.
- La CLI `revisar` sobre un árbol (no el MCP) imprime rutas del repo con `ruta_visible`, que conserva cualquier carácter
  imprimible hasta 300: un repo ajeno con nombres de archivo redactados como instrucciones llegaría al agente si este
  corre la CLI. El MCP no lo expone (solo devuelve la ruta que el propio cliente pidió).

## Lo que está bien (breve)
- Git sobre repos ajenos neutralizado: `-c core.fsmonitor=false`, `core.hooksPath=/dev/null`, `protocol.*.allow=never`,
  `--literal-pathspecs`, entorno mínimo (`GIT_CONFIG_NOSYSTEM`, `GIT_CONFIG_GLOBAL=/dev/null`, `HOME=/nonexistent`),
  solo `rev-parse`/`ls-tree`/`cat-file` (sin filtros ni textconv), sin shell, grupo propio y timeout con `killpg`,
  salida acotada; `worktree_coherente` rechaza `core.worktree` que redirija el top.
- MCP: la raíz y el directorio de datos los fija el arranque, no el cliente; rutas validadas (sin enlaces en ningún
  componente, confinadas a la raíz, sin caracteres de control); subproceso `python -I` con entorno mínimo, topes de CPU
  y memoria; errores con vocabulario cerrado y sin eco de la entrada.
- Inyección de instrucciones hacia el agente: la salida del hook y del MCP son plantillas fijas con números y un
  símbolo saneado por lista blanca `[A-Za-z0-9_:$.\-<>@]` (60 caracteres); `explicar` solo acepta motivos del catálogo.
- Estado local con nombres por hash, `O_NOFOLLOW`/`O_EXCL`, permisos 0600 y candados.
- CI con acciones fijadas por SHA, `persist-credentials: false`, PR de forks fuera del runner propio y lock con hashes.
- Rendimiento: el hook tiene presupuesto de tiempo total y de línea base, tope de bytes por archivo y exclusiones de
  tests/vistas/terceros; el MCP paga un `python` nuevo por llamada (costo aceptado a cambio del aislamiento).
