# po-auditoria-2 — Correcciones de la auditoría del diff de la ronda 2 (B-1, B-2, B-3)

Rama `integracion/ronda2`, base `5ed14f1` (HEAD al redactar; solo agrega evidencia de `po-ajuste-ronda2` sobre `bab29e7`, el código es idéntico). Tres hallazgos bajos de una auditoría de seguridad. Cada tarea: test rojo → mínimo → verde → `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA). No correr la suite completa hasta la Tarea final (host cargado).

Verificación: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; cada tarea registra el rojo y el verde con `bash $S/verificar.sh po-auditoria-2 <N> [--rojo] '<comando>'`.

## Diagnóstico

Reproducido en el árbol actual con `.venv` (mcp==2.3.0, pydantic 2.14) y validado el arreglo en memoria (exec del módulo parcheado, sin escribir `.py`).

- **B-1 (baja)** — `src/patron_oportuno/mcp_servidor.py:57`, `:67` y `:80` declaran `archivo: str`, `sombra: bool`, `motivo: str`, `regla: str` y `quitar: bool`. El SDK construye un modelo pydantic con esa firma (`mcp/server/mcpserver/utilities/func_metadata.py:275-362`) y valida antes de llamar a la función (`mcp/server/mcpserver/tools/base.py:150-156`). Un `ValidationError` se convierte en `ToolError(f"Error executing tool {name}: {exc}")`, y `MCPServer._handle_call_tool` (`mcp/server/mcpserver/server.py:437-457`) lo devuelve tal cual como `TextContent`. El texto de pydantic incluye `input_value=...`, así que el valor del cliente vuelve al cliente sin pasar por `_resultado` (`mcp_servidor.py:27-44`). Eso contradice su docstring (`:30-32`) y el README (`README.md:118-120`, «nunca repite el valor que envió el cliente»). Sonda (`.../scratchpad/auditoria2/sonda_mcp.py`): `revisar_cambio {"sombra":"SECRETO-ECO-2"}`, `{"archivo":["SECRETO-ECO-3"]}` y `explicar {"motivo":{"x":"SECRETO-ECO-4"}}` devuelven el eco. **Otro vector que la auditoría no listó:** si falta un parámetro obligatorio (`{"otro": "MARCA"}` sin `archivo`), el error `Field required [type=missing, input_value={'otro': 'MARCA'}]` repite *todo* el diccionario de argumentos. Las claves de más se ignoran sin eco, y las rutas inválidas o las reglas desconocidas ya salen cerradas. No hay validación previa por JSON Schema en stdio: `get_tool_input_schema` (`server.py:221`, `:432`) solo lo usa el transporte HTTP para cabeceras (`_streamable_http_modern.py:343-368`).
- **B-2 (baja)** — `src/patron_oportuno/presupuesto.py:45-50` (`limites_cpu`): si el duro heredado es menor o igual que lo pedido, devuelve `(duro, duro)`. Linux manda SIGKILL al llegar al duro, así que SIGXCPU nunca llega al manejador de `acotar` (`:77-82`). Reproducido: con `RLIMIT_CPU=(3,3)` heredado, `medidas --max-cpu 60` y un extractor en bucle → rc `-9` a los 3 s, sin mensaje. Con `(30,30)` → `-9` a los 30 s. Con el arreglo en memoria: rc `3` a 1 s y a 28 s, con mensaje. Además, `acotar` arma el mensaje con `max_cpu` (`:75`) y no con el blando efectivo. Los tests actuales fijan el comportamiento viejo: `tests/test_presupuesto.py:41` (`(60, 30, (30, 30))`), `:108` y `:195` (`[30, 30]`).
- **B-3 (baja)** — `.github/workflows/ci.yml:21-22` escribe `git config --global user.name/user.email`. En el runner self-hosted `xeon-ci` eso persiste en el `~/.gitconfig` del usuario del runner. Los tests no dependen de eso: `tests/ayudas.py:6-12` (`ENV_GIT_TEST`) corre git con `GIT_CONFIG_GLOBAL=/dev/null`, `GIT_CONFIG_NOSYSTEM=1` y `HOME=/nonexistent`; `commit` (`tests/ayudas.py:56-60`) pasa `-c user.name=t -c user.email=t@t`; `hacer_repo` (`tests/conftest.py:8-19`) usa `git_t`/`commit`. Ningún otro test ni `src/` ni `scripts/` hace `git commit`. El producto corre git con su entorno neutralizado (`flanco.py`). Quitar las dos líneas no rompe nada. Igual se dejan `GIT_AUTHOR_*`/`GIT_COMMITTER_*` en el entorno del paso de tests para que un commit futuro no dependa de la config global.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: son tres correcciones locales: relajar tipos en la frontera del SDK (la validación ya vive en la fachada `herramientas.py`, que ya es el punto único de entrada), corregir una función pura de 4 líneas y borrar dos líneas de YAML. No hay variación de comportamiento que aislar. Un Adapter o un Decorator alrededor de `MCPServer` para interceptar `ValidationError` exigiría tocar API privada del SDK (`_handle_call_tool`) y añadiría más superficie que la que quita.

## Decisión B-1 (verificada en el SDK real)

- `MCPServer.tool()` (mcp 2.3.0, `server.py:669`) no acepta un `input_schema` propio. El esquema sale siempre de la firma. Interceptar el `ToolError` exigiría reemplazar `_handle_call_tool`, que es privado. Descartado.
- **Elegida:** declarar los parámetros como `Annotated[Any, WithJsonSchema({"type": "string"})]` (o `{"type": "boolean"}`) **con valor por defecto** (`None` para los textos, `False` para los booleanos). Con `Any`, pydantic acepta cualquier cosa y no hay `ValidationError`. Con el valor por defecto desaparece el error `missing`, que repetía todo el diccionario. `WithJsonSchema` conserva el tipo publicado. Esquema real generado (comprobado con `list_tools`): `{"archivo": {"default": null, "title": "Archivo", "type": "string"}, "sombra": {"default": false, "title": "Sombra", "type": "boolean"}}`. Se pierde `"required": ["archivo"]` (costo aceptado: la fachada responde `ruta_invalida`/`motivo_desconocido`/`regla_desconocida` con código cerrado). Sin `WithJsonSchema`, `Any` publica `{"title": "Archivo"}` sin tipo, lo cual no es aceptable.
- Efecto lateral comprobado: `pre_parse_json` (`func_metadata.py:228-262`) intenta `json.loads` sobre los strings cuando la anotación no es `str`. Un `archivo='["x"]'` llega como lista y la fachada lo rechaza con `ruta_invalida`. `sombra="true"` no se convierte (el SDK salta bool/int), queda como str y se rechaza. Ambos casos fallan cerrado.
- La fachada valida el tipo de los booleanos con un código nuevo y cerrado, `argumento_invalido`: `type(sombra) is not bool` / `type(quitar) is not bool`. Hoy un `sombra` que no es bool se ignora en silencio (`herramientas.py:170`).
- Prototipo en memoria: 16 casos (todos los tipos erróneos de cada tool y parámetro, más los que faltan) → `is_error` True, código cerrado, sin eco; los 3 casos válidos siguen sin error.

## Tarea 1 — B-1: los errores de tipo del MCP salen cerrados y sin eco

Archivos: `src/patron_oportuno/mcp_servidor.py`, `src/patron_oportuno/herramientas.py`, `tests/test_mcp_errores.py`, `README.md`.

Especificación:

1. `herramientas.py`:
   - Agregar `"argumento_invalido"` a `ERRORES` (`:38-55`).
   - En `revisar_cambio` (`:175`), como primera línea del cuerpo: `if type(sombra) is not bool: return {"error": "argumento_invalido"}`. Agregar `argumento_invalido` a la lista de errores del docstring.
   - En `silenciar` (`:218`), como primera línea del cuerpo (antes de validar la regla): `if type(quitar) is not bool: return {"error": "argumento_invalido"}`.
   - `explicar` y `_resolver` no cambian: ya rechazan lo que no es `str`.
2. `mcp_servidor.py`:
   - `from typing import Annotated, Any` y `from pydantic import WithJsonSchema` (pydantic llega con `mcp`; este sigue siendo el único módulo que toca el SDK).
   - Después de `INSTRUCCIONES`, con un comentario de una línea sobre el porqué («pydantic repetiría el valor del cliente en `input_value`; el tipo lo valida la fachada con códigos cerrados»):
     ```python
     Texto = Annotated[Any, WithJsonSchema({"type": "string"})]
     Booleano = Annotated[Any, WithJsonSchema({"type": "boolean"})]
     ```
   - Firmas: `revisar_cambio(archivo: Texto = None, sombra: Booleano = False)`, `explicar(motivo: Texto = None)`, `silenciar(archivo: Texto = None, regla: Texto = None, quitar: Booleano = False)`. Los cuerpos no cambian.
   - Ampliar el docstring de `_resultado` con una frase: los argumentos se declaran `Any` para que el SDK no rechace por tipo con eco.
3. `README.md`, después del párrafo de `README.md:118-120`, agregar una línea: «Un argumento de tipo equivocado (por ejemplo, `sombra` que no es booleano) devuelve `{"error": "argumento_invalido"}`; un texto que no es texto se rechaza con el código de ese parámetro (`ruta_invalida`, `motivo_desconocido`, `regla_desconocida`).»

Tests: agregar al final de `tests/test_mcp_errores.py` (reusa `_llamar`, `_texto`, `_es_rechazo` y los fixtures `raiz`/`servidor` del archivo):

```python
MARCA = "MARCA-ECO"


@pytest.mark.parametrize("nombre, argumentos, codigo", [
    ("revisar_cambio", {"archivo": MARCA, "sombra": MARCA}, "argumento_invalido"),
    ("revisar_cambio", {"archivo": "src/a.php", "sombra": [MARCA]}, "argumento_invalido"),
    ("revisar_cambio", {"archivo": "src/a.php", "sombra": "true"}, "argumento_invalido"),
    ("revisar_cambio", {"archivo": [MARCA]}, "ruta_invalida"),
    ("revisar_cambio", {"archivo": {"k": MARCA}}, "ruta_invalida"),
    ("revisar_cambio", {"archivo": 7}, "ruta_invalida"),
    ("revisar_cambio", {"otro": MARCA}, "ruta_invalida"),
    ("explicar", {"motivo": {"x": MARCA}}, "motivo_desconocido"),
    ("explicar", {"motivo": [MARCA]}, "motivo_desconocido"),
    ("explicar", {"otro": MARCA}, "motivo_desconocido"),
    ("silenciar", {"archivo": [MARCA], "regla": "objeto_parametro"}, "ruta_invalida"),
    ("silenciar", {"archivo": "src/a.php", "regla": {"x": MARCA}}, "regla_desconocida"),
    ("silenciar", {"archivo": "src/a.php", "regla": "objeto_parametro", "quitar": MARCA}, "argumento_invalido"),
    ("silenciar", {"otro": MARCA}, "regla_desconocida"),
])
def test_tipo_equivocado_o_ausente_es_error_cerrado_sin_eco(servidor, nombre, argumentos, codigo):
    res = _llamar(servidor, nombre, argumentos)
    assert res.is_error is True
    assert MARCA not in _texto(res)
    assert "input_value" not in _texto(res)
    _es_rechazo(res, codigo)


def test_esquema_publicado_conserva_los_tipos(servidor):
    async def correr():
        async with Client(servidor) as cliente:
            return {t.name: t.input_schema["properties"] for t in (await cliente.list_tools()).tools}

    propiedades = asyncio.run(correr())
    tipos = {n: {p: d.get("type") for p, d in ps.items()} for n, ps in propiedades.items()}
    assert tipos == {
        "revisar_cambio": {"archivo": "string", "sombra": "boolean"},
        "explicar": {"motivo": "string"},
        "silenciar": {"archivo": "string", "regla": "string", "quitar": "boolean"},
    }


@pytest.mark.parametrize("valor", ["true", 1, None, [True]])
def test_la_fachada_rechaza_booleanos_que_no_son_bool(raiz, tmp_path, valor):
    assert herramientas.revisar_cambio(raiz, "src/a.php", valor, timeout=10) == {"error": "argumento_invalido"}
    datos = tmp_path / "datos"
    assert herramientas.silenciar(raiz, "src/a.php", "objeto_parametro", valor, datos=datos) == {
        "error": "argumento_invalido"}
    assert not datos.exists()


def test_argumento_invalido_esta_en_el_vocabulario():
    assert "argumento_invalido" in herramientas.ERRORES
    res = mcp_servidor._resultado({"error": "argumento_invalido"})
    assert res.is_error is True
    assert res.structured_content == {"error": "argumento_invalido"}
```

Rojo esperado: los 14 casos parametrizados (el eco de pydantic o el código distinto), los 4 de la fachada y el del vocabulario. `test_esquema_publicado_conserva_los_tipos` pasa antes y después: es la guarda de regresión del esquema.

Comando:
```
bash $S/verificar.sh po-auditoria-2 1 --rojo '.venv/bin/pytest -q tests/test_mcp_errores.py'
bash $S/verificar.sh po-auditoria-2 1 '.venv/bin/pytest -q tests/test_mcp_errores.py tests/test_mcp_servidor.py tests/test_herramientas_revisar.py tests/test_herramientas_silenciar.py tests/test_herramientas_explicar.py'
```

Commit: `git commit --only -- src/patron_oportuno/mcp_servidor.py src/patron_oportuno/herramientas.py tests/test_mcp_errores.py README.md -m "El MCP no repite el valor del cliente en errores de tipo"`.

## Tarea 2 — B-2: con un duro de CPU heredado bajo, sale con código 3 y no con SIGKILL

Archivos: `src/patron_oportuno/presupuesto.py`, `tests/test_presupuesto.py`.

Especificación:

1. `limites_cpu` (`presupuesto.py:45-50`):
   ```python
   def limites_cpu(pedido, duro_actual, infinito):
       """(blando, duro) sin subir nunca un duro heredado y dejando GRACIA entre ambos si cabe."""
       duro = pedido + GRACIA
       if duro_actual != infinito:
           duro = min(duro, duro_actual)
       return min(duro, max(1, duro - GRACIA)), duro
   ```
   Si no se hereda ningún duro: `(pedido, pedido + GRACIA)`, igual que hoy. Con un duro heredado `d`: `(max(1, d - 2), d)`.
2. Nueva función pura `aviso_cpu(duro)`, que devuelve `f"patron-oportuno: aviso: el tope duro de CPU heredado ({duro} s) no deja margen; al agotarlo el proceso muere sin el código {CODIGO_PRESUPUESTO}\n"`.
3. Reordenar `acotar` (`:69-92`): primero `getrlimit` de CPU y AS (si falla con `OSError`/`ValueError` → `return False`), luego `blando, duro = limites_cpu(max_cpu, duro_cpu, infinito)`, y `texto = mensaje_cpu(blando).encode()` (el mensaje informa el blando **efectivo**, no el pedido). Después, el manejador de SIGXCPU como hoy. Si `blando >= duro`, `os.write(2, aviso_cpu(duro).encode())` dentro de `try/except OSError`. Por último, `setrlimit(RLIMIT_CPU, (blando, duro))` y el de memoria, como hoy. El docstring del módulo y el de `acotar` mencionan el duro heredado.
4. Actualizar los tests que fijaban el comportamiento viejo: `tests/test_presupuesto.py:41` (`(60, 30, (30, 30))` → `(60, 30, (28, 30))`), `:108` (`[30, 30]` → `[28, 30]`) y `:195` (`[30, 30]` → `[28, 30]`).

Tests: en `tests/test_presupuesto.py`, reemplazar la parametrización de `test_limites_cpu_no_suben_el_duro_heredado` (`:39-44`) y agregar los nuevos debajo de `test_duro_heredado_mas_bajo_no_rompe_la_cli`:

```python
@pytest.mark.parametrize(
    "pedido, duro, esperado",
    [
        (60, INF, (60, 62)),
        (60, 30, (28, 30)),
        (1, 2, (1, 2)),
        (1, INF, (1, 3)),
        (60, 3, (1, 3)),
        (60, 1, (1, 1)),
        (5, 6, (4, 6)),
        (5, 100, (5, 7)),
    ],
)
def test_limites_cpu_no_suben_el_duro_heredado(pedido, duro, esperado):
    assert presupuesto.limites_cpu(pedido, duro, INF) == esperado


@pytest.mark.parametrize("duro", [2, 3, 30, 61])
def test_con_duro_heredado_finito_el_blando_queda_por_debajo(duro):
    blando, duro_final = presupuesto.limites_cpu(60, duro, INF)
    assert duro_final == duro
    assert 1 <= blando < duro_final


def test_aviso_cpu():
    texto = presupuesto.aviso_cpu(1)
    assert texto.startswith("patron-oportuno: aviso:")
    assert "(1 s)" in texto and "código 3" in texto and texto.endswith("\n")


def test_duro_heredado_bajo_corta_con_codigo_3_y_no_con_sigkill(proyecto: Path):
    def duro_3():
        resource.setrlimit(resource.RLIMIT_CPU, (3, 3))

    t0 = time.monotonic()
    p = subprocess.run(
        [sys.executable, "-I", "-c", PARCHE_BUCLE, "medidas", "src/a.php", "--raiz", str(proyecto), "--max-cpu", "60"],
        capture_output=True, text=True, cwd=proyecto, timeout=60, check=False, preexec_fn=duro_3,
    )
    assert p.returncode == 3, (p.returncode, p.stderr)
    assert "presupuesto de CPU agotado (1 s" in p.stderr
    assert p.stdout == ""
    assert time.monotonic() - t0 < 20


SONDA_ACOTAR_60 = (
    "import json, resource\n"
    "from patron_oportuno import presupuesto\n"
    "ok = presupuesto.acotar(60, 512)\n"
    "print(json.dumps({'ok': ok, 'cpu': list(resource.getrlimit(resource.RLIMIT_CPU))}))\n"
)


def test_duro_heredado_sin_margen_avisa_por_stderr(tmp_path: Path):
    def duro_1():
        resource.setrlimit(resource.RLIMIT_CPU, (1, 1))

    p = subprocess.run([sys.executable, "-I", "-c", SONDA_ACOTAR_60], capture_output=True, text=True,
                       cwd=tmp_path, timeout=30, check=False, preexec_fn=duro_1)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout) == {"ok": True, "cpu": [1, 1]}
    assert "aviso" in p.stderr and "código 3" in p.stderr


def test_duro_heredado_con_margen_no_avisa(tmp_path: Path):
    def duro_30():
        resource.setrlimit(resource.RLIMIT_CPU, (30, 30))

    p = subprocess.run([sys.executable, "-I", "-c", SONDA_ACOTAR_60], capture_output=True, text=True,
                       cwd=tmp_path, timeout=30, check=False, preexec_fn=duro_30)
    assert p.returncode == 0, p.stderr
    assert json.loads(p.stdout) == {"ok": True, "cpu": [28, 30]}
    assert p.stderr == ""
```

Rojo esperado: parametrizaciones `(60, 30)`, `(60, 3)`, `(5, 6)`; `test_con_duro...` con 3, 30 y 61; `test_aviso_cpu` (`AttributeError`); el de proceso (rc `-9`); el del aviso; el de margen (`[30, 30]`); y los dos tests existentes actualizados (`:108`, `:195`). Medido en memoria con el arreglo: `(3,3)` → rc 3 en ~1 s; `(1,1)` → aviso y `[1, 1]`; `(30,30)` → `[28, 30]` sin stderr.

Comando:
```
bash $S/verificar.sh po-auditoria-2 2 --rojo '.venv/bin/pytest -q tests/test_presupuesto.py'
bash $S/verificar.sh po-auditoria-2 2 '.venv/bin/pytest -q tests/test_presupuesto.py tests/test_herramientas_revisar.py'
```

Commit: `git commit --only -- src/patron_oportuno/presupuesto.py tests/test_presupuesto.py -m "Deja margen bajo un tope duro de CPU heredado para salir con código 3"`.

## Tarea 3 — B-3: el CI no escribe la config global de git

Archivos: `.github/workflows/ci.yml`, `tests/test_ci.py` (nuevo).

Especificación:

1. Borrar `ci.yml:21-22` (`git config --global user.name ci` / `user.email ci@localhost`).
2. En el paso `Tests` (`ci.yml:28-29`), agregar:
   ```yaml
        env:
          GIT_AUTHOR_NAME: ci
          GIT_AUTHOR_EMAIL: ci@localhost
          GIT_COMMITTER_NAME: ci
          GIT_COMMITTER_EMAIL: ci@localhost
   ```
   (indentado al nivel de `run:` del paso). No se toca nada más del workflow.

Tests: `tests/test_ci.py`:

```python
"""El workflow de CI no deja estado en el runner (self-hosted xeon-ci)."""

from pathlib import Path

CI = Path(__file__).resolve().parents[1] / ".github" / "workflows" / "ci.yml"


def test_ci_no_escribe_la_config_global_de_git():
    texto = CI.read_text(encoding="utf-8")
    assert "git config --global" not in texto
    assert "--global" not in texto


def test_ci_da_identidad_de_git_por_entorno():
    texto = CI.read_text(encoding="utf-8")
    for variable in ("GIT_AUTHOR_NAME", "GIT_AUTHOR_EMAIL", "GIT_COMMITTER_NAME", "GIT_COMMITTER_EMAIL"):
        assert f"{variable}:" in texto
```

Regresión de que los tests no dependen de `user.name` global: correr los que crean repos y commitean con la config global anulada.

Comando:
```
bash $S/verificar.sh po-auditoria-2 3 --rojo '.venv/bin/pytest -q tests/test_ci.py'
bash $S/verificar.sh po-auditoria-2 3 '.venv/bin/pytest -q tests/test_ci.py && GIT_CONFIG_GLOBAL=/dev/null HOME=/nonexistent .venv/bin/pytest -q tests/test_herramientas_silenciar.py tests/test_revision_base.py'
```

Commit: `git commit --only -- .github/workflows/ci.yml tests/test_ci.py -m "El CI no toca el gitconfig global del runner"`.

## Tarea final

```
bash $S/verificar.sh po-auditoria-2 final 'uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q'
bash $S/verificar.sh po-auditoria-2 final '.venv/bin/ruff check src tests scripts'
bash $S/verificar.sh po-auditoria-2 final 'red-team-fuzzer --base 5ed14f1 .'
bash $S/verificar.sh po-auditoria-2 final 'universal-pattern-detector --with-semgrep --base 5ed14f1 .'
```

Después, comprobar que `git diff 5ed14f1 --stat` solo toca los archivos listados en las tareas (más `.superpowers/minimax/po-auditoria-2/`) y que `~/.claude/skills/minimax-con-arquitecto-claude/` no cambió.

## Fuera de alcance

- **B-4:** lock con hashes para el CI (`pip install -e ".[dev,mcp]"` sin `--require-hashes` ni lockfile). Queda para una ronda propia: requiere generar y mantener un `requirements-ci.txt` con hashes por plataforma (o `uv.lock`) y cambiar la instalación del workflow.
- Recuperar `"required"` en el esquema publicado: el SDK 2.3.0 no expone una API pública para fijar el `inputSchema`, y hacerlo tocando `_tool_manager`/`Tool.parameters` es API privada.
- Errores de protocolo JSON-RPC (por ejemplo, `arguments` que no es un objeto) que el SDK rechaza antes del handler de tools: no pasan por `Tool.run` y no son parte de este hallazgo.
- El `"default": null` que pydantic agrega junto a `"type": "string"` en el esquema: es cosmético y los clientes lo toleran.
- Cambios al hook (`presupuesto.fijar`), a la CLI fuera de `acotar`, a `reglas.py`, a los extractores o al catálogo.
- Fijar `sombra`/`quitar` del CLI: argparse ya da booleanos.

PLAN_LISTO
