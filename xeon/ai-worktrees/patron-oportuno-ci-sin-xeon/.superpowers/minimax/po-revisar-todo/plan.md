# Plan po-revisar-todo — `revisar [ruta] [--base REF] [--todo] [--json]` sobre árbol y cambios

Rama `feature/po-revisar-todo` desde `3d92d22` (integración con la fusión Python + hook aprobada y el extractor PHP sin costo cúbico). Worktree: `/home/cesar/.local/share/ai-worktrees/po-revisar-todo`. Spec: `docs/superpowers/specs/2026-11-16-patron-oportuno-design.md` §8 (CLI) y §11 (seguridad). Ronda 3 (cerrada): incorpora las dos críticas de Codex (tuplas de `info_git`/`linea_base`, TOCTOU de `leer_fuente`, identificadores y rutas saneados en todos los modos, plazo con salvedades explícitas, límites de salida de git, validación del presupuesto, symlinks en `--base`, `"esquema": 2`, tests de comportamiento).

## Diagnóstico

Números de línea contra `3d92d22`.

- `src/patron_oportuno/cli.py:21-25`: `revisar` exige `archivo` posicional y solo tiene `--raiz`, `--json`, `--sombra`. `cli.py:35-61` lee un archivo con `leer_fuente`, evalúa y **sale siempre 0**; `:48-49` arma `archivo` con la ruta cruda (un nombre `a\nb.py` o con secuencias ANSI sale tal cual en texto `:56` y JSON `:51`), y `:51` vuelca los veredictos con `simbolo` y `firma_causa` crudos.
- Contrato que no se puede romper: `tests/test_cli_revisar.py:16-22` (`revisar a.php --raiz R --json` sale **0 aun con un `conviene`**, JSON `{"archivo","veredictos"}`), `:25-29` (texto `m.php:3 alternativa mapa [solo_datos]`), `:32-35` (`sin observaciones`), `:38-41` (`{"omitido": "minificado"}` exacto); `tests/test_lenguajes.py:28-32` (texto `m.ts:2 alternativa mapa [solo_datos]`, salida 0); `tests/test_fusion_final.py:189` (lee `veredictos[*].regla/veredicto`). Ninguno exige `firma_causa` ni un `simbolo` crudo en la salida de `revisar` (`grep -rn firma_causa tests/` solo aparece en tests de `reglas`, `flanco` y `hook`, que llaman a las funciones, no a la CLI). Conclusión: el modo de archivo suelto conserva su forma y salida 0, **y también se sanea** (ruta con `ruta_visible`, simbolo saneado, sin `firma_causa`, más `"esquema": 2`); la única forma intocable es `{"omitido": motivo}`, porque `test_cli_revisar.py:41` exige igualdad exacta. El contrato nuevo (JSON de árbol, 0/1/2) aplica a los modos nuevos.
- **Identificadores crudos (verificado):** `reglas.py:314-325` arma cada veredicto con `simbolo` y `firma_causa = [regla, simbolo, …]` sin sanear; solo `mensaje` pasa por `sanear` (`reglas.py:48`, `:87-88`: lista blanca `[A-Za-z0-9_:$.\-<>@]`, 60 caracteres). Con `function cre\u202ear\u2028x(...)` en PHP, hoy `revisar h.php --json` emite `"simbolo": "-::cre\u202ear\u2028x"` y la misma cadena en `firma_causa`. `hook.limpiar` (`hook.py:77-82`) quita categoría `C*` pero **no** `U+2028/U+2029` (categorías `Zl`/`Zp`).
- **TOCTOU (verificado):** `seguro.py:26-49` valida (`_tiene_enlace` `:13-23`, `resolve` `:37-40`) y luego reabre por ruta tres veces (`is_file` `:41`, `stat` `:43`, `read_bytes` `:46`), todas siguiendo enlaces. Si entre la validación y la lectura un directorio intermedio o el archivo se reemplaza por un symlink, se lee contenido de fuera de la raíz. Lo usan el hook (`hook.py:178` y `:236`), `predictor.py`, `cli.py` y ahora `revisar`.
- `hook.py:42` `EXTENSIONES = {".php", ".py", ".ts", ".tsx"}`, `:43-57` `DIRECTORIOS_EXCLUIDOS`, `:61-74` `excluida(rel)`: fuente única de «qué se mide».
- `flanco.py:302-313` `entorno_git`, `:316-330` `argv_git` (fsmonitor, hooksPath, `protocol.allow=never`, `--literal-pathspecs`), `:333-352` `correr_git`: usa `communicate()` y **acumula toda la salida sin tope**; `:355-367` `_matar_grupo`.
- `flanco.py:370-400` `info_git(directorio, *, git, timeout)` devuelve **`(InfoGit | None, evento | None)`**: `(None, "git_timeout")` en `:378/:386/:394`, `(None, None)` si no es repo o la salida no cuadra (`:382/:388/:391/:399`). Cada una de sus hasta tres llamadas usa el `timeout` completo.
- `flanco.py:421-485` `linea_base(info, rel, es_creacion, *, git, timeout, max_bytes, max_linea, extraer, evaluar)` devuelve **`(Base, evento | None)`**: `(BASE_CERO, "base_cero")` si el archivo no está en el árbol y `es_creacion` (`:436/:443`); `(BASE_ACTUAL, "git_timeout")` (`:439/:460/:471`); `(BASE_ACTUAL, "git_error")` (`:441/:462/:473`); `(BASE_ACTUAL, "base_actual")` por forma, tamaño o línea larga (`:448-475`); `(Base("head", …), None)` si leyó (`:485`). Lee el blob crudo (`ls-tree` + `cat-file`, sin filtros) del árbol `info.head`, así que sirve para REF con `InfoGit(top, oid_ref, "HEAD")`. Hace hasta tres llamadas git con el mismo `timeout`.
- `flanco.py:48-64` `metricas(unidad, umbrales)`; `:495-496` `_es_oid` (privada); `estado.py:139-140` `hash_firma`.
- **Filtros de git (verificado con git 2.43):** `git diff --name-only -z HEAD --` contra el árbol de trabajo, aun por `correr_git`, **ejecuta el filtro `clean`** declarado en `.git/config` + `.gitattributes`. `ls-files`, `ls-tree`, `rev-parse --verify` y `cat-file` no. Por eso `--base` no usa `git diff`.
- `git init --object-format=sha256` funciona en esta máquina: el test SHA‑256 es real (con `skip` si otro git no lo soporta).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: `--todo` y `--base` son dos funciones públicas (`revisar_todo`, `revisar_base`) que comparten el mismo tubo (presupuesto → lectura confinada → `extractor_para` → `evaluar` → sombra → `publico` → informe) mediante funciones auxiliares (`_extraer`, `_informe`, `publico`); con dos modos, una jerarquía Strategy, Template Method o Command sería ceremonia. El objeto pequeño `_Git` (plazo + `correr_git_acotado`) es una función con estado, no un patrón.

## Decisiones (documentarlas en el docstring de `revision.py` y en el `help` de argparse)

1. **Archivo suelto (compatibilidad):** `ruta` dada, sin `--todo` ni `--base`, y `raiz/ruta` **no** es directorio (`is_dir()` falso: archivo, inexistente o symlink a archivo) → código actual de `cli.py:35-61`, mismo texto y **salida 0 siempre**. Cambios: cada veredicto pasa por `revision.publico` (decisión 9); `archivo = ruta_visible(str(...relative_to(...)))` en texto y JSON; el JSON de éxito es `{"esquema": 2, "archivo": ..., "veredictos": [...]}`. `{"omitido": motivo}` queda **exactamente** igual (`test_cli_revisar.py:41`).
2. Sin `ruta`, o con directorio y sin flags → `--base HEAD`. Fuera de git → 2 con `no es un repositorio git; use --todo para revisar sin línea base`.
3. `--todo` y `--base` excluyentes (argparse, 2). Archivo suelto + `--todo`/`--base` → formato nuevo con ese archivo.
4. **Salida de los modos nuevos:** 0 sin hallazgos; 1 con hallazgos; 2 error de uso (argparse, `ErrorUso`). En 2, stdout vacío y stderr `patron-oportuno: error: <texto>`.
5. **Hallazgo:** `conviene` y no sombra; en `--base`, además `estado` ∈ {`nuevo`, `empeorado`, `sin_base`}. Sombra (con `--sombra`) nunca cuenta.
6. **`estado`** (modo base, solo en `conviene`): se busca en la base un `conviene` con la misma `(regla, simbolo)` **crudos** (antes de sanear). Sin par → `nuevo`. Igual `hash_firma(firma_causa)` → `existente`. Firma distinta: `empeorado` si creció alguna métrica de la regla (`objeto_parametro`: `n_params`; `extract_method`: `n_sent`, `n_nodos`, `bytes`; `flanco.metricas` sobre la primera unidad de ese `simbolo` en cada extracción), si no `existente`; otras reglas con firma distinta, o unidad ausente → `empeorado`. Base no leída (`Base.origen == "actual"`) → `sin_base`.
7. **Candidatos de `--base`:** `ls-files -z --cached --others --exclude-standard -- <pathspec>` y `ls-tree -r -z --full-tree <oid> -- <pathspec>`, ambos desde `top` con `pathspec = os.path.relpath(destino, top)` (literal por `argv_git`). Cada nombre de `ls-files` se descarta si es vacío, absoluto, tiene `\0` o algún componente `""`, `"."` o `".."` (`rel_seguro`); además debe quedar bajo `destino`, con sufijo en `EXTENSIONES` y `not excluida(rel)`. Entradas de `ls-tree` mal formadas (sin `\t`, sin 3 campos, no ASCII u oid inválido) se ignoran. Por candidato, en orden: `lstat`; inexistente u otro tipo → se descarta; **symlink** → `destino = os.readlink(os.fsencode(ruta))` (**bytes**, sin seguir el enlace) y se compara `oid_blob(destino, len(oid))` con el oid de REF (git guarda el destino del enlace como blob): igual → se descarta, distinto → `omitido: "enlace"`; **regular con `st_size > MAX_BYTES`** → `omitido: "tamano"` **sin leerlo**; si no, `seguro.leer_crudo` (descriptor confinado) y el oid se calcula **sobre esos mismos bytes**: igual a REF → se descarta; nombre inválido → `omitido: "nombre_invalido"` con `ruta_visible`; `es_minificado` → `omitido: "minificado"`; si no, se mide.
8. **Presupuesto y plazo (no es un tope duro; ver salvedades):** `--max-archivos N` (≥ 1, por defecto 2000) y `--max-segundos S` (finito ≥ 0, por defecto 60). Se validan en `revisar_todo` y `revisar_base` (`ErrorUso("presupuesto_invalido")`; rechaza `bool`, no enteros, NaN, ±inf, negativos), no solo en la CLI. `t0 = reloj()` al empezar; plazo = `t0 + max_segundos`. **Salvedades (lo que el plazo no cubre):** (a) el recorrido del disco en `--todo` no mira el plazo: lo acota `MAX_RECORRIDO`; (b) `info_git` y `linea_base` hacen hasta 3 llamadas git con el mismo `timeout`, así que cada una puede pasarse del plazo hasta 3 × `min(TIMEOUT_GIT_CLI, restante)`; (c) una extracción ya empezada (en proceso, sin subproceso) no se interrumpe: el plazo se mira antes de cada archivo y antes de cada extracción; con `MAX_BYTES` = 1 MB y el PHP lineal desde `3d92d22`, el exceso por archivo es acotado pero no garantizado. En el código y en el `help`, el plazo se describe como «plazo entre pasos», nunca como «global» sin estas salvedades.
   - `--todo`: antes de cada archivo, si `hechos >= max_archivos` o `reloj() - t0 >= max_segundos`, se corta. El recorrido del disco no consume plazo; tope propio `MAX_RECORRIDO = 200_000` entradas (si se supera, `truncado` y `faltantes` es cota inferior).
   - `--base`: **toda llamada git** recibe `timeout = min(TIMEOUT_GIT_CLI, restante)`; con `restante <= 0` no se llama a git. Antes de cada candidato y antes de cada extracción se mira el plazo. Un timeout de git **con el plazo vencido** → se trunca (`truncado: true`, `faltantes` = candidatos no examinados; 0 si aún no se listaban). Un timeout **con plazo restante** (git colgado más de `TIMEOUT_GIT_CLI`) → `ErrorUso("git_timeout")`. `max_archivos` cuenta archivos listados (cambiados u omitidos). Salvedades (b) y (c) arriba.
   - **Salida de git acotada:** `ls-files`, `ls-tree` y `rev-parse` van por `flanco.correr_git_acotado` con `max_salida = MAX_SALIDA_GIT` (16 MiB); excedida → se mata el grupo y `ErrorUso("git_salida_excesiva")`. `linea_base` sigue con `correr_git` (su `cat-file -s` previo ya acota el blob a `MAX_BYTES`).
9. **Identificadores y rutas en la salida (esquema 2):** un solo predicado `caracter_seguro(c)`: falso si `unicodedata.category(c)` empieza con `C` (`Cc`: C0, DEL y **C1** `U+0080`–`U+009F`; `Cf`: **`U+200B`**, **`U+FEFF`**, bidi `U+202A`–`U+202E`/`U+2066`–`U+2069`; `Co`, `Cn`, `Cs`) o es `Zl`/`Zp` (`U+2028`, `U+2029`). `revision.publico(v)` devuelve una copia **sin `firma_causa`**, con `simbolo = reglas.sanear(simbolo)` (lista blanca ASCII) y `mensaje = limpiar_texto(mensaje)` (quita los no seguros). **Toda ruta emitida** (modos nuevos y modo suelto, texto y JSON, omitidos incluidos) pasa por `ruta_visible`: no seguros → `?`, y si el resultado supera `MAX_RUTA = 300` caracteres se corta a 299 más `…` (`U+2026`). Se aplica después de `clasificar` (que usa los valores crudos). **Cambio de esquema:** el JSON de `revisar` lleva `"esquema": 2` en todos los modos (salvo `{"omitido": ...}` del modo suelto, decisión 1) y ya no trae `firma_causa`; el paquete es de uso personal y no hay clientes externos del esquema anterior.
10. **Eventos de las tuplas:** `info, evento = info_git(...)`: `info is None and evento == "git_timeout"` → truncar si el plazo venció, si no `ErrorUso("git_timeout")`; `info is None` con otro evento → `ErrorUso("sin_git")`. `base, evento = linea_base(...)`: `evento == "git_timeout"` con plazo vencido → se corta antes de agregar ese archivo (cuenta en `faltantes`); en cualquier otro caso se usa `base`: `base.origen` `"head"` → `"base": "ref"`, `"cero"` → `"cero"`, `"actual"` → `"no_disponible"` más `"motivo_base": evento or "base_actual"` (`git_timeout`, `git_error` o `base_actual`); `evento == "base_cero"` no se reporta aparte.

## Tarea 1 — Lectura confinada por descriptor en `seguro.py`

Archivos: `src/patron_oportuno/seguro.py`; nuevo `tests/test_seguro_carrera.py`. `tests/test_seguro.py`, `tests/test_hook.py` y `tests/test_cli*.py` siguen verdes sin tocarlos.

Especificación:

- Se mantienen `Lectura`, `_tiene_enlace` y la firma y motivos de `leer_fuente(ruta, raiz, max_bytes=1_000_000, max_linea=5000)` (mismo orden de chequeo: `enlace`, `fuera_de_raiz`, `no_es_archivo`, `tamano`, `minificado`).
- Nuevas públicas: `tiene_enlace(ruta) -> bool` (envuelve `_tiene_enlace(Path(ruta))`); `es_minificado(contenido: bytes, max_linea=5000) -> bool`; `leer_crudo(ruta, raiz, max_bytes=1_000_000) -> Lectura` (todo `leer_fuente` salvo el chequeo de minificado; `leer_fuente = leer_crudo + es_minificado`).
- `def _despues_de_validar(ruta: Path) -> None` a nivel de módulo, sin cuerpo útil (docstring: punto de inyección para tests de carrera). `leer_crudo` lo llama **exactamente una vez**, después de los chequeos de enlace y raíz y antes de abrir nada para leer.
- Apertura confinada: `raiz_resuelta`/`ruta_resuelta` como hoy; se abre `raiz_resuelta` con `O_RDONLY | O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC`; cada componente intermedio de `ruta_resuelta.relative_to(raiz_resuelta)` con `os.open(parte, O_RDONLY | O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC, dir_fd=anterior)` (cerrando el anterior); el último con `O_RDONLY | O_NONBLOCK | O_NOFOLLOW | O_CLOEXEC` (un FIFO no bloquea). `OSError` con `ELOOP` (o `ENOTDIR` cuando `_tiene_enlace(ruta)` ya es verdadero) → `enlace`; otro `OSError` → `no_es_archivo`. Con el descriptor: `fstat`; no regular → `no_es_archivo`; `st_size > max_bytes` → `tamano`; se lee por bloques de 64 KiB del **mismo descriptor**, y si se superan `max_bytes` → `tamano`. Siempre se cierran los descriptores (`try/finally`). Si `ruta_resuelta == raiz_resuelta` → `no_es_archivo`.
- `seguro.py` no importa `subprocess` ni nada de `patron_oportuno`.

Tests de aceptación (`tests/test_seguro_carrera.py`):

```python
import os
import threading
from pathlib import Path

import pytest

from patron_oportuno import seguro
from patron_oportuno.seguro import es_minificado, leer_crudo, leer_fuente, tiene_enlace

SECRETO = b"SECRETO = 'fuera de la raiz'\n"


def preparar(tmp_path: Path):
    raiz = tmp_path / "raiz"
    (raiz / "src").mkdir(parents=True)
    (raiz / "src" / "a.py").write_bytes(b"x = 1\n")
    fuera = tmp_path / "fuera"
    fuera.mkdir()
    (fuera / "a.py").write_bytes(SECRETO)
    return raiz, fuera


@pytest.mark.parametrize("leer", [leer_crudo, leer_fuente])
@pytest.mark.parametrize("que", ["directorio", "archivo"])
def test_symlink_inyectado_entre_validar_y_abrir(tmp_path: Path, monkeypatch, que, leer):
    raiz, fuera = preparar(tmp_path)
    llamadas = []

    def sustituir(ruta):
        llamadas.append(ruta)
        if que == "directorio":
            (raiz / "src").rename(raiz / "src_viejo")
            os.symlink(fuera, raiz / "src")
        else:
            (raiz / "src" / "a.py").unlink()
            os.symlink(fuera / "a.py", raiz / "src" / "a.py")

    monkeypatch.setattr(seguro, "_despues_de_validar", sustituir)
    r = leer(raiz / "src" / "a.py", raiz)
    assert len(llamadas) == 1, "debe llamar a _despues_de_validar una vez, tras validar y antes de abrir"
    assert not r.ok
    assert r.contenido is None
    assert r.motivo == "enlace"


def test_leer_crudo_devuelve_minificado_y_leer_fuente_no(tmp_path: Path):
    contenido = b"x = 1;" * 2000 + b"\n"
    (tmp_path / "m.py").write_bytes(contenido)
    assert leer_crudo(tmp_path / "m.py", tmp_path).contenido == contenido
    assert leer_fuente(tmp_path / "m.py", tmp_path).motivo == "minificado"
    assert es_minificado(contenido)
    assert not es_minificado(b"x = 1\n")


def test_leer_crudo_tamano_y_no_archivo(tmp_path: Path):
    (tmp_path / "g.py").write_bytes(b"#" * 101)
    assert leer_crudo(tmp_path / "g.py", tmp_path, max_bytes=100).motivo == "tamano"
    assert leer_crudo(tmp_path / "no.py", tmp_path).motivo == "no_es_archivo"
    (tmp_path / "d").mkdir()
    assert leer_crudo(tmp_path / "d", tmp_path).motivo == "no_es_archivo"


def test_fifo_no_bloquea(tmp_path: Path):
    os.mkfifo(tmp_path / "f.py")
    resultado = []
    hilo = threading.Thread(target=lambda: resultado.append(leer_crudo(tmp_path / "f.py", tmp_path)), daemon=True)
    hilo.start()
    hilo.join(5)
    assert resultado, "leer_crudo se colgó abriendo un FIFO"
    assert resultado[0].motivo == "no_es_archivo"


def test_tiene_enlace_publica(tmp_path: Path):
    (tmp_path / "d").mkdir()
    os.symlink(tmp_path / "d", tmp_path / "e")
    assert tiene_enlace(tmp_path / "e" / "x.py")
    assert not tiene_enlace(tmp_path / "d" / "x.py")
```

Verificación: `.venv/bin/pytest -q tests/test_seguro_carrera.py tests/test_seguro.py tests/test_hook.py tests/test_cli.py tests/test_cli_revisar.py` → verde. Comprobado con el prototipo: una implementación que tenga `_despues_de_validar` pero lea por ruta (`is_file` + `read_bytes`) falla los 4 casos de carrera.

## Tarea 2 — `revision.py`: núcleo, saneo de identificadores y modo `--todo`

Archivos: nuevo `src/patron_oportuno/revision.py`; nuevo `tests/test_revision_todo.py`.

Especificación (importar `revision` **no** carga `tree_sitter`: `lenguajes` y `reglas.evaluar` se importan dentro de `_extraer`; `hook`, `flanco`, `estado`, `seguro`, `reglas.UMBRALES`/`reglas.sanear` sí van arriba):

- Constantes: `MAX_ARCHIVOS = 2000`, `MAX_SEGUNDOS = 60.0`, `MAX_BYTES = 1_000_000`, `MAX_RECORRIDO = 200_000`, `TIMEOUT_GIT_CLI = 10.0`, `MAX_REF = 256`, `MAX_SALIDA_GIT = 16 * 1024 * 1024`. Los tests las parchean a nivel de módulo (`monkeypatch.setattr(revision, ...)`), así que se leen en tiempo de llamada, no como valores por defecto congelados.
- `class ErrorUso(Exception)`; motivos: `fuera_de_raiz`, `enlace`, `no_existe`, `presupuesto_invalido`, `ref_invalida`, `sin_git`, `git_error`, `git_timeout`, `git_salida_excesiva`.
- `validar_presupuesto(max_archivos, max_segundos)` (decisión 8).
- `limpiar_texto(texto) -> str` y `publico(v) -> dict` (decisión 9; `publico` no muta `v`).
- `caracter_seguro(c)` (decisión 9). `nombre_valido(rel)`: falso si no codifica en UTF‑8 (sustitutos de `os.fsdecode`) o si algún carácter no es seguro. `ruta_visible(rel)`: `encode("utf-8","surrogateescape").decode("utf-8","replace")`, no seguros → `?`, y si pasa de `MAX_RUTA` → `[:MAX_RUTA - 1] + "…"`. Constantes nuevas: `MAX_RUTA = 300`, `ESQUEMA = 2`.
- `resolver_destino(raiz, ruta) -> (raiz_real, destino_real)`: `tiene_enlace(raiz)` → `enlace`; `destino = ruta` si es absoluta, si no `raiz / ruta`; `tiene_enlace(destino)` → `enlace`; `realpath` de ambos; destino fuera → `fuera_de_raiz` (cubre `..`, `../x`, `src/../../x`); inexistente → `no_existe`.
- `recorrer(raiz_real, destino, tope=MAX_RECORRIDO)` como en la ronda 1: `os.scandir` iterativo sin seguir symlinks, poda por `DIRECTORIOS_EXCLUIDOS`, cuenta entradas vistas contra `tope`; archivos con sufijo soportado y no excluidos → `(rel, None)`, `(rel, "enlace")` si symlink, `(rel, "nombre_invalido")` si nombre inválido; ordenado por `rel`; devuelve `(lista, cortado)`.
- `revisar_todo(raiz, ruta, *, max_archivos=MAX_ARCHIVOS, max_segundos=MAX_SEGUNDOS, sombra=False, reloj=time.monotonic) -> dict`: `validar_presupuesto` primero; `t0 = reloj()` (una llamada); antes de cada candidato, una llamada a `reloj()` para el corte de la decisión 8; omitidos del recorrido salen como `{"ruta": ruta_visible(rel), "veredictos": [], "omitido": motivo}`; si no, `leer_fuente(raiz_real / rel, raiz_real)` y, si falla, omitido con su motivo; si no, `_extraer` y filtro de sombra.
- `_informe(modo, base, archivos, truncado, faltantes)`: cuenta `hallazgos` con los veredictos crudos (decisión 5) y **después** reemplaza cada lista por `[publico(v) ...]`. Pasa cada `ruta` por `ruta_visible`. Claves exactas: `esquema` (2), `modo`, `base`, `archivos`, `truncado`, `faltantes`, `revisados`, `omitidos`, `hallazgos`.

Tests de aceptación (`tests/test_revision_todo.py`):

```python
import os
from pathlib import Path

import pytest

from patron_oportuno import revision
from patron_oportuno.revision import ErrorUso, revisar_todo

PY_CINCO = b"def crear(a, b, c, d, e):\n    return guardar(a, b, c)\n"
PY_CORTO = b"def f(x):\n    return x\n"
PHP_CINCO = b"<?php\nfunction crear($a, $b, $c, $d, $e) {\n    return guardar($a, $b, $c);\n}\n"


def escribir(raiz: Path, archivos: dict[str, bytes]) -> Path:
    for rel, contenido in archivos.items():
        (raiz / rel).parent.mkdir(parents=True, exist_ok=True)
        (raiz / rel).write_bytes(contenido)
    return raiz


def rutas(informe):
    return [a["ruta"] for a in informe["archivos"]]


def test_recorre_soportados_ordenados_y_cuenta_hallazgos(tmp_path: Path):
    escribir(tmp_path, {"src/b.py": PY_CINCO, "src/a.py": PY_CORTO, "app/C.php": PHP_CINCO,
                        "LEEME.md": b"# x\n", "src/datos.json": b"{}"})
    informe = revisar_todo(tmp_path, Path("."))
    assert rutas(informe) == ["app/C.php", "src/a.py", "src/b.py"]
    assert informe["modo"] == "todo"
    assert informe["base"] is None
    assert informe["truncado"] is False
    assert informe["faltantes"] == 0
    assert informe["revisados"] == 3
    assert informe["omitidos"] == 0
    assert informe["hallazgos"] == 2
    b = next(a for a in informe["archivos"] if a["ruta"] == "src/b.py")
    assert "omitido" not in b
    assert any(v["regla"] == "objeto_parametro" and v["veredicto"] == "conviene" for v in b["veredictos"])


def test_excluye_lo_mismo_que_el_hook(tmp_path: Path):
    escribir(tmp_path, {"src/ok.py": PY_CORTO, "vendor/x/V.php": PHP_CINCO, "node_modules/m/i.ts": b"let a = 1;\n",
                        ".git/hooks/h.py": PY_CINCO, "tests/test_a.py": PY_CINCO, "src/test_b.py": PY_CINCO,
                        "src/c_test.py": PY_CINCO, "src/t.d.ts": b"declare const a: number;\n",
                        "resources/v.blade.php": b"<div></div>\n", "src/FooTest.php": PHP_CINCO})
    assert rutas(revisar_todo(tmp_path, Path("."))) == ["src/ok.py"]


def test_ruta_subdirectorio_y_archivo(tmp_path: Path):
    escribir(tmp_path, {"a/x.py": PY_CINCO, "b/y.py": PY_CINCO})
    assert rutas(revisar_todo(tmp_path, Path("a"))) == ["a/x.py"]
    assert rutas(revisar_todo(tmp_path, Path("b/y.py"))) == ["b/y.py"]
    assert rutas(revisar_todo(tmp_path, tmp_path / "b")) == ["b/y.py"]


def test_no_sigue_symlinks_de_directorio_ni_de_archivo(tmp_path: Path):
    raiz = tmp_path / "raiz"
    fuera = tmp_path / "fuera"
    escribir(fuera, {"secreto.py": PY_CINCO})
    escribir(raiz, {"src/ok.py": PY_CORTO})
    os.symlink(fuera, raiz / "src" / "enlazado")
    os.symlink(fuera / "secreto.py", raiz / "src" / "atajo.py")
    informe = revisar_todo(raiz, Path("."))
    assert rutas(informe) == ["src/atajo.py", "src/ok.py"]
    atajo = informe["archivos"][0]
    assert atajo["omitido"] == "enlace"
    assert atajo["veredictos"] == []
    assert informe["hallazgos"] == 0


@pytest.mark.parametrize("ruta", ["..", "../fuera", "src/../../fuera"])
def test_ruta_fuera_de_la_raiz_es_error_de_uso(tmp_path: Path, ruta):
    raiz = tmp_path / "raiz"
    escribir(raiz, {"src/ok.py": PY_CORTO})
    escribir(tmp_path / "fuera", {"x.py": PY_CINCO})
    with pytest.raises(ErrorUso, match="fuera_de_raiz"):
        revisar_todo(raiz, Path(ruta))


def test_ruta_que_es_symlink_a_otro_lado_es_error(tmp_path: Path):
    raiz = tmp_path / "raiz"
    escribir(raiz, {"src/ok.py": PY_CORTO})
    escribir(tmp_path / "fuera", {"x.py": PY_CINCO})
    os.symlink(tmp_path / "fuera", raiz / "puente")
    with pytest.raises(ErrorUso):
        revisar_todo(raiz, Path("puente"))


def test_ruta_inexistente_es_error(tmp_path: Path):
    with pytest.raises(ErrorUso, match="no_existe"):
        revisar_todo(tmp_path, Path("no-hay"))


HOSTILES = ["src/a\nb.py", "src/a\rb.py", "src/a\u202eb.py", "src/a\x1bb.py", "src/a\x85b.py",
            "src/a\u200bb.py", "src/a\ufeffb.py", "src/a\u2028b.py", "src/a\u2066b.py"]


@pytest.mark.parametrize("nombre", HOSTILES)
def test_nombre_hostil_no_sale_crudo(tmp_path: Path, nombre):
    escribir(tmp_path, {nombre: PY_CINCO, "src/ok.py": PY_CORTO})
    informe = revisar_todo(tmp_path, Path("."))
    raro = [a for a in informe["archivos"] if a.get("omitido") == "nombre_invalido"]
    assert len(raro) == 1
    assert raro[0]["ruta"] == "src/a?b.py"
    assert raro[0]["veredictos"] == []
    assert informe["hallazgos"] == 0


def test_omitidos_por_lectura(tmp_path: Path):
    escribir(tmp_path, {"src/min.py": b"x = 1;" * 2000 + b"\n", "src/grande.py": b"#" * 1_000_001})
    informe = revisar_todo(tmp_path, Path("."))
    assert {a["ruta"]: a.get("omitido") for a in informe["archivos"]} == {
        "src/grande.py": "tamano", "src/min.py": "minificado"}
    assert informe["omitidos"] == 2
    assert informe["revisados"] == 0


def test_tope_de_archivos(tmp_path: Path):
    escribir(tmp_path, {f"src/m{i}.py": PY_CORTO for i in range(5)})
    informe = revisar_todo(tmp_path, Path("."), max_archivos=2)
    assert rutas(informe) == ["src/m0.py", "src/m1.py"]
    assert informe["truncado"] is True
    assert informe["faltantes"] == 3


def test_tope_de_tiempo_con_reloj_inyectado(tmp_path: Path):
    escribir(tmp_path, {f"src/m{i}.py": PY_CORTO for i in range(4)})
    tics = iter(range(1000))
    informe = revisar_todo(tmp_path, Path("."), max_segundos=3.5, reloj=lambda: float(next(tics)))
    assert rutas(informe) == ["src/m0.py", "src/m1.py", "src/m2.py"]
    assert informe["truncado"] is True
    assert informe["faltantes"] == 1


def test_tope_del_recorrido(tmp_path: Path):
    escribir(tmp_path, {f"src/m{i}.py": PY_CORTO for i in range(5)})
    candidatos, cortado = revision.recorrer(tmp_path, tmp_path, tope=3)
    assert cortado is True
    assert len(candidatos) <= 3


def test_sombra_se_filtra_salvo_pedirla(tmp_path: Path):
    mapa = (b"<?php\nfunction e($s) {\n    switch ($s) {\n        case 1: return 'a';\n"
            b"        case 2: return 'b';\n        case 3: return 'c';\n    }\n}\n")
    escribir(tmp_path, {"m.php": mapa})
    sin = revisar_todo(tmp_path, Path("."))["archivos"][0]["veredictos"]
    con = revisar_todo(tmp_path, Path("."), sombra=True)["archivos"][0]["veredictos"]
    assert not any(v.get("sombra") for v in sin)
    assert len(con) >= len(sin)


def test_importar_revision_no_carga_tree_sitter():
    import json
    import subprocess
    import sys

    codigo = ("import json, sys\nimport patron_oportuno.revision\n"
              "print(json.dumps('tree_sitter' in sys.modules))\n")
    p = subprocess.run([sys.executable, "-c", codigo], capture_output=True, text=True, check=True, timeout=60)
    assert json.loads(p.stdout) is False
    assert revision.MAX_ARCHIVOS == 2000
    assert revision.MAX_SEGUNDOS == 60.0


@pytest.mark.parametrize("max_archivos, max_segundos", [(0, 1.0), (-1, 1.0), (True, 1.0), (1.5, 1.0),
                                                        (1, -1.0), (1, float("nan")), (1, float("inf"))])
def test_presupuesto_invalido_en_la_funcion_publica(tmp_path: Path, max_archivos, max_segundos):
    escribir(tmp_path, {"a.py": PY_CORTO})
    with pytest.raises(ErrorUso, match="presupuesto_invalido"):
        revisar_todo(tmp_path, Path("."), max_archivos=max_archivos, max_segundos=max_segundos)


def test_identificadores_hostiles_salen_saneados(tmp_path: Path):
    fuente = ("<?php\nfunction cre\u202ear\u2028x($a, $b, $c, $d, $e) {\n"
              "    return guardar($a, $b, $c);\n}\n").encode()
    escribir(tmp_path, {"a.php": fuente})
    informe = revisar_todo(tmp_path, Path("."))
    veredictos = informe["archivos"][0]["veredictos"]
    assert veredictos
    for v in veredictos:
        assert "firma_causa" not in v
        assert v["simbolo"] == revision.sanear(v["simbolo"])
        assert not any(c in v["simbolo"] + v["mensaje"] for c in "\u202e\u2028\n\x1b")


def test_publico_quita_firma_y_sanea():
    v = {"regla": "x", "veredicto": "conviene", "simbolo": "a\u202eb\nc\x1b\x85\u200bd\ufeff",
         "mensaje": "m\u2029n\u202e\u200b\ufeff\x85\x1b\u2066ñ \u00e9",
         "firma_causa": ["x", "a\u202eb"], "linea": 1}
    p = revision.publico(v)
    assert p == {"regla": "x", "veredicto": "conviene", "simbolo": "abcd", "mensaje": "mnñ \u00e9", "linea": 1}
    assert v["firma_causa"] == ["x", "a\u202eb"]  # no muta el original


def test_ruta_visible_reemplaza_y_trunca():
    assert revision.ruta_visible("src/a\x85\u200b\ufeffb.py") == "src/a???b.py"
    assert revision.ruta_visible("src/ñandú.py") == "src/ñandú.py"
    larga = revision.ruta_visible("d" * 400)
    assert len(larga) == 300
    assert larga.endswith("\u2026")
    assert revision.ruta_visible("x" * 300) == "x" * 300


def test_ruta_larga_se_mide_y_sale_truncada(tmp_path: Path):
    rel = "d" * 200 + "/" + "f" * 150 + ".py"
    escribir(tmp_path, {rel: PY_CINCO})
    informe = revisar_todo(tmp_path, Path("."))
    (archivo,) = informe["archivos"]
    assert "omitido" not in archivo
    assert len(archivo["ruta"]) == 300
    assert archivo["ruta"].endswith("\u2026")
    assert informe["hallazgos"] == 1
```

Verificación: `.venv/bin/pytest -q tests/test_revision_todo.py tests/test_seguro_carrera.py` → verde.

## Tarea 3 — Modo `--base REF` con plazo entre pasos y salida de git acotada

Archivos: `src/patron_oportuno/revision.py`; `src/patron_oportuno/flanco.py` (solo agregar; no cambiar `correr_git` ni lo existente); nuevo `tests/test_revision_base.py`.

Especificación en `flanco.py` (al final del archivo):

- `es_oid = _es_oid` (alias público).
- `@dataclass(frozen=True) class SalidaAcotada: codigo: int | None; salida: bytes; timeout: bool; excedida: bool`.
- `correr_git_acotado(git, directorio, *args, timeout, max_salida) -> SalidaAcotada`: mismo `Popen` que `correr_git` (`argv_git`, `entorno_git()`, `stdin=DEVNULL`, `stderr=DEVNULL`, `start_new_session=True`, `close_fds=True`); lee `stdout` con `selectors` y `os.read(fd, 65536)` hasta EOF contra un límite `time.monotonic() + max(timeout, 0)`; si se acaba el tiempo → `_matar_grupo` y `SalidaAcotada(None, b"", True, False)`; si lo leído supera `max_salida` → `_matar_grupo` y `SalidaAcotada(None, b"", False, True)`; tras EOF, `wait` con el tiempo restante (mínimo 0,01 s; si expira, matar y `timeout=True`); `OSError` al lanzar → `SalidaAcotada(None, b"", False, False)`. Cierra `stdout`.

Especificación en `revision.py` (todo git por `correr_git_acotado`, `info_git` o `linea_base`; **`revision.py` no importa `subprocess` ni usa `"diff"`**):

- `validar_ref(ref)`: `ErrorUso("ref_invalida")` si no es `str`, vacía, más de `MAX_REF`, empieza con `-`, o tiene un carácter `ord < 33` o `127`.
- `oid_blob(contenido, largo_oid)`: `sha256` si `largo_oid == 64`, si no `sha1` (`# noqa: S324`, identidad de git), sobre `b"blob %d\0" % len(contenido) + contenido`.
- `rel_seguro(nombre)` (decisión 7).
- Clase interna `_Git(git, top, reloj, limite)` con `restante()`, `tope()` (lanza la excepción interna `_SinTiempo` si `restante() <= 0`, si no `min(TIMEOUT_GIT_CLI, restante)`) y `correr(*args)` → `correr_git_acotado(..., timeout=tope(), max_salida=MAX_SALIDA_GIT)`; `timeout` → `_SinTiempo` si el plazo venció, si no `ErrorUso("git_timeout")`; `excedida` → `ErrorUso("git_salida_excesiva")`.
- `resolver_ref(g, ref)`: `validar_ref`; `rev-parse --verify --quiet <ref>^{commit}`; código ≠ 0 o salida que no cumple `es_oid` → `ref_invalida`.
- `arbol_ref(g, oid, pathspec)` y `listar(g, pathspec)` (decisión 7); código ≠ 0 → `git_error`.
- `clasificar(veredictos, base, extraccion_actual)` (decisión 6; muta y devuelve).
- `revisar_base(raiz, ruta, ref, *, max_archivos=..., max_segundos=..., sombra=False, reloj=time.monotonic, git=None) -> dict`: `validar_presupuesto`; `t0 = reloj()`; `validar_ref` **antes** de git; `resolver_destino`; `git = git or git_por_defecto()`; luego, dentro de `try ... except _SinTiempo` (que devuelve el informe truncado con lo hecho): `info, evento = info_git(str(raiz_real), git=git, timeout=g.tope())` y decisión 10; `top = Path(info.top)`; `oid`, `arbol`, candidatos (decisión 7); bucle por candidato con plazo y `max_archivos` (decisión 8); para medir: `_extraer(rel, contenido)`, luego `base, evento = linea_base(InfoGit(str(top), oid, "HEAD"), rel_top, True, git=git, timeout=g.tope(), max_bytes=MAX_BYTES, extraer=extractor_para(Path(rel_top)), evaluar=evaluar)` y decisión 10; filtro de sombra; `clasificar`; `{"ruta": rel, "base": ..., "veredictos": [...]}` (+ `motivo_base` si `no_disponible`). Informe `modo="base"`, `base=oid` (o `None` si se truncó antes de resolverlo).

Tests de aceptación (`tests/test_revision_base.py`; usa `hacer_repo` y `trampa` de `tests/conftest.py`, `commit`/`git_t` de `tests/ayudas.py`; los `git` falsos son scripts `sh` que delegan en `flanco.git_por_defecto()`):

```python
import hashlib
import subprocess
from pathlib import Path

import pytest
from ayudas import commit, git_t

from patron_oportuno.flanco import git_por_defecto
from patron_oportuno.revision import ErrorUso, oid_blob, revisar_base, validar_ref

PY_CUATRO = b"def crear(a, b, c, d):\n    return guardar(a, b, c)\n"
PY_CINCO = b"def crear(a, b, c, d, e):\n    return guardar(a, b, c)\n"
PY_SEIS = b"def crear(a, b, c, d, e, f):\n    return guardar(a, b, c)\n"
PY_CINCO_OTROS = b"def crear(a, b, c, d, z):\n    return guardar(a, b, c)\n"
PY_CORTO = b"def f(x):\n    return x\n"


def por_ruta(informe):
    return {a["ruta"]: a for a in informe["archivos"]}


def estados(archivo):
    return [v["estado"] for v in archivo["veredictos"] if v["veredicto"] == "conviene"]


@pytest.mark.parametrize("ref", ["", "-x", "--output=/tmp/x", "--all", "a b", "a\nb", "x" * 257])
def test_ref_con_forma_de_opcion_o_rara_se_rechaza(ref):
    with pytest.raises(ErrorUso, match="ref_invalida"):
        validar_ref(ref)


def test_ref_inyectada_no_escribe_archivos(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/a.py": PY_CORTO})
    destino = tmp_path / "x"
    with pytest.raises(ErrorUso, match="ref_invalida"):
        revisar_base(r, Path("."), f"--output={destino}")
    assert not destino.exists()


def test_ref_inexistente(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CORTO})
    with pytest.raises(ErrorUso, match="ref_invalida"):
        revisar_base(r, Path("."), "no-existe-esta-rama")


def test_ref_que_no_es_commit(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CORTO})
    arbol = git_t(r, "rev-parse", "HEAD^{tree}").strip()
    with pytest.raises(ErrorUso, match="ref_invalida"):
        revisar_base(r, Path("."), arbol)


def test_sin_git_es_error(tmp_path: Path):
    (tmp_path / "a.py").write_bytes(PY_CINCO)
    with pytest.raises(ErrorUso, match="sin_git"):
        revisar_base(tmp_path, Path("."), "HEAD")


def test_oid_blob_coincide_con_git(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CINCO})
    esperado = git_t(r, "rev-parse", "HEAD:src/a.py").strip()
    assert oid_blob(PY_CINCO, 40) == esperado
    assert oid_blob(PY_CINCO, 64) == hashlib.sha256(b"blob %d\0" % len(PY_CINCO) + PY_CINCO).hexdigest()


def test_solo_cambiados_y_no_rastreados(hacer_repo):
    r = hacer_repo({"src/igual.py": PY_CINCO, "src/cambia.py": PY_CORTO, "src/borrado.py": PY_CORTO,
                    ".gitignore": b"ignorado/\n"})
    (r / "src/cambia.py").write_bytes(PY_CINCO)
    (r / "src/nuevo.py").write_bytes(PY_CINCO)
    (r / "src/borrado.py").unlink()
    (r / "ignorado").mkdir()
    (r / "ignorado/x.py").write_bytes(PY_CINCO)
    (r / "src/notas.txt").write_bytes(b"x\n")
    informe = revisar_base(r, Path("."), "HEAD")
    assert sorted(por_ruta(informe)) == ["src/cambia.py", "src/nuevo.py"]
    assert informe["modo"] == "base"
    assert informe["base"] == git_t(r, "rev-parse", "HEAD").strip()
    assert por_ruta(informe)["src/nuevo.py"]["base"] == "cero"
    assert por_ruta(informe)["src/cambia.py"]["base"] == "ref"
    assert estados(por_ruta(informe)["src/nuevo.py"]) == ["nuevo"]
    assert estados(por_ruta(informe)["src/cambia.py"]) == ["nuevo"]
    assert informe["hallazgos"] == 2


def test_cambios_preparados_tambien_cuentan(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    git_t(r, "add", "src/a.py")
    assert estados(por_ruta(revisar_base(r, Path("."), "HEAD"))["src/a.py"]) == ["nuevo"]


def test_existente_empeorado_y_nuevo(hacer_repo):
    r = hacer_repo({"src/igual_causa.py": PY_CINCO + b"# v1\n", "src/peor.py": PY_CINCO,
                    "src/otra_causa.py": PY_CINCO, "src/cruza.py": PY_CUATRO})
    (r / "src/igual_causa.py").write_bytes(PY_CINCO + b"# v2\n")
    (r / "src/peor.py").write_bytes(PY_SEIS)
    (r / "src/otra_causa.py").write_bytes(PY_CINCO_OTROS)
    (r / "src/cruza.py").write_bytes(PY_CINCO)
    informe = revisar_base(r, Path("."), "HEAD")
    archivos = por_ruta(informe)
    assert estados(archivos["src/igual_causa.py"]) == ["existente"]
    assert estados(archivos["src/peor.py"]) == ["empeorado"]
    assert estados(archivos["src/otra_causa.py"]) == ["existente"]
    assert estados(archivos["src/cruza.py"]) == ["nuevo"]
    assert informe["hallazgos"] == 2


def test_base_contra_commit_anterior(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    primero = git_t(r, "rev-parse", "HEAD").strip()
    (r / "src/a.py").write_bytes(PY_CINCO)
    commit(r, "segundo")
    assert revisar_base(r, Path("."), "HEAD")["archivos"] == []
    informe = revisar_base(r, Path("."), primero)
    assert estados(por_ruta(informe)["src/a.py"]) == ["nuevo"]
    assert estados(por_ruta(revisar_base(r, Path("."), "HEAD~1"))["src/a.py"]) == ["nuevo"]


def test_ruta_acota_y_excluidos_no_entran(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CORTO, "otro/b.py": PY_CORTO, "tests/test_c.py": PY_CORTO})
    for rel in ("src/a.py", "otro/b.py", "tests/test_c.py"):
        (r / rel).write_bytes(PY_CINCO)
    assert sorted(por_ruta(revisar_base(r, Path("src"), "HEAD"))) == ["src/a.py"]
    assert sorted(por_ruta(revisar_base(r, Path("."), "HEAD"))) == ["otro/b.py", "src/a.py"]


def test_raiz_en_subdirectorio_del_repo(hacer_repo):
    r = hacer_repo({"pkg/src/a.py": PY_CUATRO, "fuera/b.py": PY_CUATRO})
    (r / "pkg/src/a.py").write_bytes(PY_CINCO)
    (r / "fuera/b.py").write_bytes(PY_CINCO)
    informe = revisar_base(r / "pkg", Path("."), "HEAD")
    assert sorted(por_ruta(informe)) == ["src/a.py"]


def test_symlink_rastreado_que_cambia_no_se_sigue(hacer_repo, tmp_path: Path):
    fuera = tmp_path / "fuera.py"
    fuera.write_bytes(PY_CINCO)
    r = hacer_repo({"src/a.py": PY_CORTO})
    (r / "src/enlace.py").symlink_to(fuera)
    informe = revisar_base(r, Path("."), "HEAD")
    assert por_ruta(informe)["src/enlace.py"]["omitido"] == "enlace"
    assert informe["hallazgos"] == 0


def test_filtro_clean_hostil_no_se_ejecuta(hacer_repo, trampa):
    script, testigo = trampa
    r = hacer_repo({"src/a.py": PY_CUATRO})
    git_t(r, "config", "core.fsmonitor", str(script))
    git_t(r, "config", "filter.hostil.clean", str(script))
    git_t(r, "config", "filter.hostil.smudge", str(script))
    git_t(r, "config", "diff.external", str(script))
    (r / ".gitattributes").write_bytes(b"*.py filter=hostil diff=hostil\n")
    git_t(r, "config", "diff.hostil.textconv", str(script))
    (r / "src/a.py").write_bytes(PY_CINCO)
    informe = revisar_base(r, Path("."), "HEAD")
    assert estados(por_ruta(informe)["src/a.py"]) == ["nuevo"]
    assert not testigo.exists()


def test_tope_de_archivos_en_base(hacer_repo):
    r = hacer_repo({f"src/m{i}.py": PY_CORTO for i in range(4)})
    for i in range(4):
        (r / f"src/m{i}.py").write_bytes(PY_CINCO)
    informe = revisar_base(r, Path("."), "HEAD", max_archivos=1)
    assert len(informe["archivos"]) == 1
    assert informe["truncado"] is True
    assert informe["faltantes"] == 3


def test_git_del_producto_no_hereda_el_entorno(hacer_repo, monkeypatch):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    monkeypatch.setenv("GIT_DIR", "/nonexistent")
    monkeypatch.setenv("GIT_INDEX_FILE", "/nonexistent")
    informe = revisar_base(r, Path("."), "HEAD")
    assert estados(por_ruta(informe)["src/a.py"]) == ["nuevo"]


def test_no_usa_subprocess_directo():
    fuente = Path(__file__).resolve().parents[1] / "src/patron_oportuno/revision.py"
    texto = fuente.read_text()
    assert "subprocess" not in texto
    assert "correr_git" in texto
    assert '"diff"' not in texto



GIT_REAL = git_por_defecto()


def git_falso(tmp_path: Path, subcomando: str, accion: str) -> str:
    """git que delega en el real salvo para `subcomando`, donde ejecuta `accion` (sh)."""
    script = tmp_path / f"git-falso-{subcomando}"
    script.write_text(
        "#!/bin/sh\n"
        f'case " $* " in *" {subcomando} "*) {accion} ;; esac\n'
        f'exec {GIT_REAL} "$@"\n'
    )
    script.chmod(0o755)
    return str(script)


def repo_con_cambio(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    return r


def test_sin_base_cuando_la_version_en_ref_no_se_puede_leer(hacer_repo):
    r = hacer_repo({"src/a.py": b"x = 1;" * 2000 + b"\n"})
    (r / "src/a.py").write_bytes(PY_CINCO)
    informe = revisar_base(r, Path("."), "HEAD")
    archivo = por_ruta(informe)["src/a.py"]
    assert archivo["base"] == "no_disponible"
    assert archivo["motivo_base"] == "base_actual"
    assert estados(archivo) == ["sin_base"]
    assert informe["hallazgos"] == 1


def test_git_error_en_ls_files(hacer_repo, tmp_path: Path):
    r = repo_con_cambio(hacer_repo)
    with pytest.raises(ErrorUso, match="git_error"):
        revisar_base(r, Path("."), "HEAD", git=git_falso(tmp_path, "ls-files", "exit 128"))


def test_git_error_en_ls_tree(hacer_repo, tmp_path: Path):
    r = repo_con_cambio(hacer_repo)
    with pytest.raises(ErrorUso, match="git_error"):
        revisar_base(r, Path("."), "HEAD", git=git_falso(tmp_path, "ls-tree", "exit 128"))


def test_timeout_de_git_dentro_del_plazo_es_error(hacer_repo, tmp_path: Path, monkeypatch):
    import time

    from patron_oportuno import revision

    r = repo_con_cambio(hacer_repo)
    monkeypatch.setattr(revision, "TIMEOUT_GIT_CLI", 0.5)
    t0 = time.monotonic()
    with pytest.raises(ErrorUso, match="git_timeout"):
        revisar_base(r, Path("."), "HEAD", max_segundos=60, git=git_falso(tmp_path, "ls-files", "sleep 30"))
    assert time.monotonic() - t0 < 5


def test_timeout_por_plazo_global_trunca(hacer_repo, tmp_path: Path):
    import time

    r = repo_con_cambio(hacer_repo)
    t0 = time.monotonic()
    informe = revisar_base(r, Path("."), "HEAD", max_segundos=1.0, git=git_falso(tmp_path, "ls-files", "sleep 30"))
    assert time.monotonic() - t0 < 5
    assert informe["truncado"] is True
    assert informe["archivos"] == []


def test_presupuesto_cero_no_llama_a_git(hacer_repo, tmp_path: Path):
    r = repo_con_cambio(hacer_repo)
    testigo = tmp_path / "llamado"
    script = tmp_path / "git-testigo"
    script.write_text(f'#!/bin/sh\ntouch "{testigo}"\nexec {GIT_REAL} "$@"\n')
    script.chmod(0o755)
    informe = revisar_base(r, Path("."), "HEAD", max_segundos=0, git=str(script))
    assert informe["truncado"] is True
    assert informe["archivos"] == []
    assert not testigo.exists()


@pytest.mark.parametrize("max_archivos, max_segundos", [(0, 1.0), (1, float("nan")), (1, -0.5)])
def test_presupuesto_invalido_en_base(hacer_repo, max_archivos, max_segundos):
    r = repo_con_cambio(hacer_repo)
    with pytest.raises(ErrorUso, match="presupuesto_invalido"):
        revisar_base(r, Path("."), "HEAD", max_archivos=max_archivos, max_segundos=max_segundos)


def test_rev_parse_con_salida_basura(hacer_repo, tmp_path: Path):
    r = repo_con_cambio(hacer_repo)
    falso = git_falso(tmp_path, "--verify", "printf 'no-es-oid\\n'; exit 0")
    with pytest.raises(ErrorUso, match="ref_invalida"):
        revisar_base(r, Path("."), "HEAD", git=falso)


def test_ls_files_con_rutas_que_escapan_se_descartan(hacer_repo, tmp_path: Path):
    r = repo_con_cambio(hacer_repo)
    (tmp_path / "fuera.py").write_bytes(PY_CINCO)
    salida = "../fuera.py\\0src/../../fuera.py\\0/etc/x.py\\0./src/a.py\\0src//a.py\\0src/a.py\\0"
    falso = git_falso(tmp_path, "ls-files", f"printf '{salida}'; exit 0")
    informe = revisar_base(r, Path("."), "HEAD", git=falso)
    assert sorted(por_ruta(informe)) == ["src/a.py"]


def test_ls_tree_malformado_se_ignora(hacer_repo, tmp_path: Path):
    r = repo_con_cambio(hacer_repo)
    falso = git_falso(tmp_path, "ls-tree", "printf 'basura\\0100644 blob zz\\tsrc/a.py\\0'; exit 0")
    informe = revisar_base(r, Path("."), "HEAD", git=falso)
    assert sorted(por_ruta(informe)) == ["src/a.py"]


def test_salida_de_git_excesiva(hacer_repo, monkeypatch):
    from patron_oportuno import revision

    r = repo_con_cambio(hacer_repo)
    monkeypatch.setattr(revision, "MAX_SALIDA_GIT", 8)
    with pytest.raises(ErrorUso, match="git_salida_excesiva"):
        revisar_base(r, Path("."), "HEAD")


@pytest.mark.parametrize("nombre", ["src/a\nb.py", "src/a\u202eb.py", "src/a\x1bb.py", "src/a\x85b.py",
                                    "src/a\u200bb.py", "src/a\ufeffb.py"])
def test_nombres_hostiles_en_base(hacer_repo, nombre):
    r = hacer_repo({"src/ok.py": PY_CORTO})
    (r / nombre).write_bytes(PY_CINCO)
    informe = revisar_base(r, Path("."), "HEAD")
    raros = [a for a in informe["archivos"] if a.get("omitido") == "nombre_invalido"]
    assert len(raros) == 1
    assert raros[0]["ruta"] == "src/a?b.py"
    assert informe["hallazgos"] == 0


def test_archivo_grande_se_omite_sin_leerlo(hacer_repo, monkeypatch):
    from patron_oportuno import revision

    r = hacer_repo({"src/a.py": PY_CORTO})
    (r / "src/a.py").write_bytes(b"#" * 1_000_001)

    def no_leer(*_a, **_k):
        raise AssertionError("no debe leer un archivo más grande que MAX_BYTES")

    monkeypatch.setattr(revision, "leer_crudo", no_leer)
    assert por_ruta(revisar_base(r, Path("."), "HEAD"))["src/a.py"]["omitido"] == "tamano"


def test_repo_sha256_real(tmp_path: Path):
    r = tmp_path / "r256"
    r.mkdir()
    try:
        git_t(r, "init", "-q", "-b", "main", "--object-format=sha256")
    except subprocess.CalledProcessError:
        pytest.skip("este git no crea repos sha256")
    (r / "src").mkdir()
    (r / "src/igual.py").write_bytes(PY_CINCO)
    (r / "src/a.py").write_bytes(PY_CUATRO)
    commit(r)
    (r / "src/a.py").write_bytes(PY_CINCO)
    informe = revisar_base(r, Path("."), "HEAD")
    assert len(informe["base"]) == 64
    assert sorted(por_ruta(informe)) == ["src/a.py"]
    assert oid_blob(PY_CINCO, 64) == git_t(r, "rev-parse", "HEAD:src/igual.py").strip()


def test_symlink_rastreado_sin_cambios_no_sale(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/a.py": PY_CORTO})
    (r / "src/enlace.py").symlink_to("a.py")
    commit(r, "enlace")
    assert revisar_base(r, Path("."), "HEAD")["archivos"] == []


def test_symlink_rastreado_redirigido_sale_omitido(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/a.py": PY_CORTO, "src/b.py": PY_CORTO})
    (r / "src/enlace.py").symlink_to("a.py")
    commit(r, "enlace")
    (r / "src/enlace.py").unlink()
    (r / "src/enlace.py").symlink_to("b.py")
    informe = revisar_base(r, Path("."), "HEAD")
    assert por_ruta(informe) == {"src/enlace.py": {"ruta": "src/enlace.py", "veredictos": [], "omitido": "enlace"}}


def test_oid_de_symlink_usa_bytes_de_readlink(hacer_repo):
    import os

    r = hacer_repo({"src/a.py": PY_CORTO})
    (r / "src/enlace.py").symlink_to("a.py")
    commit(r, "enlace")
    destino = os.readlink(os.fsencode(r / "src/enlace.py"))
    assert destino == b"a.py"
    assert oid_blob(destino, 40) == git_t(r, "rev-parse", "HEAD:src/enlace.py").strip()


def test_git_solo_por_correr_git(hacer_repo, monkeypatch):
    import inspect

    r = hacer_repo({"src/a.py": PY_CUATRO, "src/b.py": PY_CORTO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    (r / "src/c.py").write_bytes(PY_CINCO)
    llamadas = []
    popen_real = subprocess.Popen

    class PopenVigilado(popen_real):
        def __init__(self, args, *a, **k):
            pila = {marco.function for marco in inspect.stack()[1:6]}
            if not pila & {"correr_git", "correr_git_acotado"}:
                raise AssertionError(f"git lanzado fuera de flanco.correr_git*: {pila}")
            llamadas.append(args)
            super().__init__(args, *a, **k)

    def run_prohibido(*_a, **_k):
        raise AssertionError("subprocess.run no se usa en revisar")

    monkeypatch.setattr(subprocess, "Popen", PopenVigilado)
    monkeypatch.setattr(subprocess, "run", run_prohibido)
    informe = revisar_base(r, Path("."), "HEAD")
    assert sorted(por_ruta(informe)) == ["src/a.py", "src/c.py"]
    assert llamadas
    for args in llamadas:
        assert "core.fsmonitor=false" in args
        assert "--literal-pathspecs" in args
```

Verificación: `.venv/bin/pytest -q tests/test_revision_base.py tests/test_revision_todo.py tests/test_flanco.py tests/test_git.py` → verde. Criterio: `grep -nE "subprocess|\"diff\"" src/patron_oportuno/revision.py` no devuelve nada; `git diff 3d92d22 -- src/patron_oportuno/flanco.py` solo agrega líneas al final.

## Tarea 4 — CLI: argumentos, salida de texto y JSON, códigos, saneo del modo suelto

Archivos: `src/patron_oportuno/cli.py`; nuevo `tests/test_cli_revisar_arbol.py`. `tests/test_cli_revisar.py`, `tests/test_cli.py`, `tests/test_lenguajes.py` y `tests/test_fusion_final.py` no se tocan y siguen verdes.

Especificación:

- Parser de `revisar`: `ruta` con `nargs="?"`, `type=Path`, `default=None` (reemplaza `archivo`); se mantienen `--raiz`, `--json`, `--sombra`; grupo excluyente `--base REF` / `--todo`; `--max-archivos` (`int`, por defecto 2000) y `--max-segundos` (`float`, por defecto 60.0). `revision` se importa dentro de la rama de `revisar` (el subcomando `hook` no lo carga).
- Despacho según decisiones 1-3. En el modo suelto, los únicos cambios son `veredictos = [publico(v) for v in ...]`, `archivo = ruta_visible(...)` y la clave `"esquema": ESQUEMA` primera en el JSON de éxito (decisión 1).
- `_revisar_arbol(args)`: `ruta = args.ruta or Path(".")`; `--todo` → `revisar_todo`; si no `revisar_base(..., args.base or "HEAD", ...)`; el presupuesto lo valida `revision` (no se duplica). `ErrorUso` → stderr `patron-oportuno: error: <texto>` y 2 (`<texto>` = motivo, salvo `sin_git` → `no es un repositorio git; use --todo para revisar sin línea base`).
- `--json`: `json.dumps(informe, ensure_ascii=False)`. Texto: por omitido `"{ruta}: omitido ({motivo})"`; por veredicto `"{ruta}:{linea} {veredicto} {recomendacion or '-'} [{motivo}] {mensaje}"` + `" ({estado})"` si lo trae; al final `"{revisados} archivos revisados, {hallazgos} hallazgos"` + `"; truncado: faltan {faltantes}"` si `truncado`. Devuelve 1 si `hallazgos > 0`, si no 0.

Tests de aceptación (`tests/test_cli_revisar_arbol.py`):

```python
import json
import os
import subprocess
import sys
from pathlib import Path

import pytest

PY_CUATRO = b"def crear(a, b, c, d):\n    return guardar(a, b, c)\n"
PY_CINCO = b"def crear(a, b, c, d, e):\n    return guardar(a, b, c)\n"
PY_CORTO = b"def f(x):\n    return x\n"
CLAVES = {"esquema", "modo", "base", "archivos", "truncado", "faltantes", "revisados", "omitidos", "hallazgos"}


def correr(*args, cwd):
    return subprocess.run([sys.executable, "-m", "patron_oportuno", *args],
                          capture_output=True, text=True, cwd=cwd, timeout=60, check=False)


def test_todo_json_estable_y_codigo_1(tmp_path: Path):
    (tmp_path / "src").mkdir()
    (tmp_path / "src/a.py").write_bytes(PY_CINCO)
    (tmp_path / "src/b.py").write_bytes(PY_CORTO)
    p = correr("revisar", "--todo", "--json", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 1, p.stderr
    d = json.loads(p.stdout)
    assert set(d) == CLAVES
    assert d["esquema"] == 2
    assert d["modo"] == "todo"
    assert [a["ruta"] for a in d["archivos"]] == ["src/a.py", "src/b.py"]
    assert d["hallazgos"] == 1
    assert d["truncado"] is False


def test_todo_sin_hallazgos_sale_0_y_texto(tmp_path: Path):
    (tmp_path / "b.py").write_bytes(PY_CORTO)
    p = correr("revisar", ".", "--todo", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 0, p.stderr
    assert p.stdout.strip().splitlines()[-1] == "1 archivos revisados, 0 hallazgos"


def test_todo_texto_con_hallazgo_y_truncado(tmp_path: Path):
    for i in range(3):
        (tmp_path / f"m{i}.py").write_bytes(PY_CINCO)
    p = correr("revisar", "--todo", "--max-archivos", "1", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 1
    lineas = p.stdout.strip().splitlines()
    assert lineas[0].startswith("m0.py:1 conviene objeto parámetro [")
    assert lineas[-1] == "1 archivos revisados, 1 hallazgos; truncado: faltan 2"


def test_max_segundos_cero_trunca_todo(tmp_path: Path):
    for i in range(3):
        (tmp_path / f"m{i}.py").write_bytes(PY_CINCO)
    p = correr("revisar", "--todo", "--json", "--max-segundos", "0", "--raiz", str(tmp_path), cwd=tmp_path)
    d = json.loads(p.stdout)
    assert d["truncado"] is True
    assert d["archivos"] == []
    assert d["faltantes"] == 3
    assert p.returncode == 0


def test_sin_argumentos_compara_contra_head(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CUATRO, "src/b.py": PY_CINCO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    p = correr("revisar", "--json", cwd=r)
    assert p.returncode == 1, p.stderr
    d = json.loads(p.stdout)
    assert d["modo"] == "base"
    assert [a["ruta"] for a in d["archivos"]] == ["src/a.py"]
    assert [v["estado"] for v in d["archivos"][0]["veredictos"] if v["veredicto"] == "conviene"] == ["nuevo"]


def test_base_sin_cambios_nuevos_sale_0(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CINCO})
    (r / "src/a.py").write_bytes(PY_CINCO + b"# comentario\n")
    p = correr("revisar", "--base", "HEAD", "--json", "--raiz", str(r), cwd=r)
    assert p.returncode == 0, p.stderr
    d = json.loads(p.stdout)
    assert d["hallazgos"] == 0
    assert [v["estado"] for v in d["archivos"][0]["veredictos"] if v["veredicto"] == "conviene"] == ["existente"]


def test_base_texto_marca_estado(hacer_repo):
    r = hacer_repo({"src/a.py": PY_CUATRO})
    (r / "src/a.py").write_bytes(PY_CINCO)
    p = correr("revisar", "--base", "HEAD", "--raiz", str(r), cwd=r)
    assert p.returncode == 1
    assert "src/a.py:1 conviene objeto parámetro" in p.stdout
    assert "(nuevo)" in p.stdout


def test_ref_inyectada_es_error_de_uso(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/a.py": PY_CORTO})
    destino = tmp_path / "salida"
    for args in (["--base", f"--output={destino}"], [f"--base=--output={destino}"], ["--base=-x"]):
        p = correr("revisar", *args, "--raiz", str(r), cwd=r)
        assert p.returncode == 2, args
        assert p.stdout == ""
    assert not destino.exists()


def test_errores_de_uso_salen_2(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/a.py": PY_CORTO})
    assert correr("revisar", "--todo", "--base", "HEAD", "--raiz", str(r), cwd=r).returncode == 2
    assert correr("revisar", "--base", "no-existe", "--raiz", str(r), cwd=r).returncode == 2
    assert correr("revisar", "..", "--todo", "--raiz", str(r), cwd=r).returncode == 2
    assert correr("revisar", "--todo", "--max-archivos", "0", "--raiz", str(r), cwd=r).returncode == 2
    assert correr("revisar", "--todo", "--max-segundos", "-1", "--raiz", str(r), cwd=r).returncode == 2
    sin_git = tmp_path / "sin_git"
    sin_git.mkdir()
    p = correr("revisar", "--raiz", str(sin_git), cwd=sin_git)
    assert p.returncode == 2
    assert "--todo" in p.stderr


def test_symlink_fuera_de_la_raiz_por_cli(tmp_path: Path):
    raiz = tmp_path / "raiz"
    raiz.mkdir()
    (tmp_path / "fuera").mkdir()
    (tmp_path / "fuera/x.py").write_bytes(PY_CINCO)
    os.symlink(tmp_path / "fuera", raiz / "puente")
    assert correr("revisar", "puente", "--todo", "--raiz", str(raiz), cwd=raiz).returncode == 2
    p = correr("revisar", "--todo", "--json", "--raiz", str(raiz), cwd=raiz)
    assert p.returncode == 0
    assert json.loads(p.stdout)["archivos"] == []


def test_archivo_suelto_conserva_contrato_anterior(tmp_path: Path):
    (tmp_path / "a.py").write_bytes(PY_CINCO)
    p = correr("revisar", "a.py", "--raiz", str(tmp_path), "--json", cwd=tmp_path)
    assert p.returncode == 0
    d = json.loads(p.stdout)
    assert set(d) == {"esquema", "archivo", "veredictos"}
    assert d["esquema"] == 2
    p = correr("revisar", "no-existe.py", "--raiz", str(tmp_path), "--json", cwd=tmp_path)
    assert p.returncode == 0
    assert json.loads(p.stdout) == {"omitido": "no_es_archivo"}


def test_archivo_suelto_con_todo_usa_formato_nuevo(tmp_path: Path):
    (tmp_path / "a.py").write_bytes(PY_CINCO)
    p = correr("revisar", "a.py", "--todo", "--json", "--raiz", str(tmp_path), cwd=tmp_path)
    assert p.returncode == 1
    assert [a["ruta"] for a in json.loads(p.stdout)["archivos"]] == ["a.py"]


HOSTIL_PHP = ("<?php\nfunction cre\u202ear\u2028x($a, $b, $c, $d, $e) {\n"
              "    return guardar($a, $b, $c);\n}\n").encode()


def test_archivo_suelto_sanea_simbolo_y_omite_firma(tmp_path: Path):
    (tmp_path / "h.php").write_bytes(HOSTIL_PHP)
    p = correr("revisar", "h.php", "--raiz", str(tmp_path), "--json", cwd=tmp_path)
    assert p.returncode == 0
    assert "\u202e" not in p.stdout and "\u2028" not in p.stdout
    d = json.loads(p.stdout)
    assert d["veredictos"]
    assert all("firma_causa" not in v for v in d["veredictos"])
    texto = correr("revisar", "h.php", "--raiz", str(tmp_path), cwd=tmp_path).stdout
    assert "\u202e" not in texto and "\u2028" not in texto


def test_arbol_sanea_simbolo_en_json_y_texto(tmp_path: Path):
    (tmp_path / "h.php").write_bytes(HOSTIL_PHP)
    for extra in (["--json"], []):
        p = correr("revisar", "--todo", *extra, "--raiz", str(tmp_path), cwd=tmp_path)
        assert p.returncode == 1
        assert "\u202e" not in p.stdout and "\u2028" not in p.stdout
        assert "firma_causa" not in p.stdout


def test_presupuesto_nan_o_infinito_por_cli(tmp_path: Path):
    (tmp_path / "a.py").write_bytes(PY_CORTO)
    for valor in ("nan", "inf", "-inf"):
        p = correr("revisar", "--todo", f"--max-segundos={valor}", "--raiz", str(tmp_path), cwd=tmp_path)
        assert p.returncode == 2, valor
        assert p.stdout == ""
        assert "presupuesto_invalido" in p.stderr



@pytest.mark.parametrize("nombre, visible", [("a\nb.py", "a?b.py"), ("a\x1b[31mb.py", "a?[31mb.py"),
                                             ("a\x85b.py", "a?b.py"), ("a\u200bb.py", "a?b.py")])
def test_archivo_suelto_sanea_la_ruta(tmp_path: Path, nombre, visible):
    (tmp_path / nombre).write_bytes(PY_CINCO)
    d = json.loads(correr("revisar", nombre, "--raiz", str(tmp_path), "--json", cwd=tmp_path).stdout)
    assert d["archivo"] == visible
    texto = correr("revisar", nombre, "--raiz", str(tmp_path), cwd=tmp_path).stdout
    lineas = texto.splitlines()
    assert lineas and all(linea.startswith(visible + ":") for linea in lineas)
    assert "\x1b" not in texto and "\x85" not in texto and "\u200b" not in texto
```

Verificación: `.venv/bin/pytest -q tests/test_cli_revisar_arbol.py tests/test_cli_revisar.py tests/test_cli.py tests/test_lenguajes.py tests/test_fusion_final.py` → verde.

Estado de los tests contra `3d92d22` (comprobado en la ronda 3): `test_seguro_carrera.py` falla al importar (`ImportError: es_minificado`); `test_revision_todo.py` y `test_revision_base.py` fallan al importar (`ModuleNotFoundError: patron_oportuno.revision`); en `test_cli_revisar_arbol.py` fallan 18 de 19 (argparse no conoce `--todo`/`--base` ni acepta `revisar` sin `archivo`; `revisar h.php --json` emite `U+202E` en `simbolo`; falta `esquema`; `revisar 'a\nb.py' --json` devuelve `"archivo": "a\nb.py"`). El que ya pasa es una guarda: `test_ref_inyectada_es_error_de_uso` (hoy argparse rechaza `--base`). Contra el prototipo del arquitecto pasa la suite completa: 520 tests (los 410 de `3d92d22` más 110 nuevos) y `ruff` sale limpio en los cuatro archivos de test. En el prototipo, una lectura por ruta tras `_despues_de_validar` hace fallar los 4 casos de carrera, y `test_git_solo_por_correr_git` reemplaza `subprocess.Popen`/`subprocess.run` para exigir que todo git salga de `flanco.correr_git*` con `core.fsmonitor=false` y `--literal-pathspecs`.

## Tarea final

- `.venv/bin/pytest -q` → todo verde.
- `.venv/bin/ruff check src/patron_oportuno/revision.py src/patron_oportuno/cli.py src/patron_oportuno/seguro.py src/patron_oportuno/flanco.py tests/test_seguro_carrera.py tests/test_revision_todo.py tests/test_revision_base.py tests/test_cli_revisar_arbol.py` → sin errores.
- `red-team-fuzzer --base 3d92d22 .` y `universal-pattern-detector --with-semgrep --base 3d92d22 .` (una ruta por invocación). Salida 1 = hallazgo alto: se corrige.
- Prueba manual registrada con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-revisar-todo final '.venv/bin/python -m patron_oportuno revisar --todo --json --max-archivos 50 --raiz src'`: sale 0 o 1 y el JSON tiene las nueve claves (no correr sobre `corpus/`).

## Fuera de alcance

- Servidor MCP (`revisar_cambio`, `explicar`, `silenciar`) y su confinamiento.
- Modos o umbrales del hook, flanco, estado por sesión; cambiar `hook.limpiar` o el saneo del aviso del hook (el hook se beneficia de la lectura confinada de `seguro.py` sin otros cambios).
- Silenciar avisos o hallazgos, listas de exclusión del usuario, configuración por repo.
- Cortar una extracción en curso (subproceso terminable) y convertir el plazo en tope duro: quedan las salvedades (a)-(c) de la decisión 8 (recorrido acotado por `MAX_RECORRIDO` y no por tiempo; `info_git`/`linea_base` hasta 3 × timeout; extracción en curso no interrumpible).
- **Carrera en los ancestros de la raíz** (reemplazar por symlink un directorio *por encima* de `--raiz` entre `tiene_enlace(raiz)` y la apertura de `raiz_resuelta`): fuera del modelo de amenazas, porque la raíz y sus ancestros los elige y controla el usuario local que corre el comando. La apertura confinada protege desde la raíz hacia abajo, no por encima. Riesgo aceptado y documentado en el docstring de `seguro.leer_crudo`.
- Detección de renombres o copias en `--base` (un renombrado cuenta como nuevo, base `cero`).
- Cambios a `reglas.py` (incluido `sanear`), a los extractores, al corpus o a `docs/medicion/`.

PLAN_LISTO
