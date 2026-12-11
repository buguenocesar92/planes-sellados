# Plan po-hook-modos — modo sombra del hook, eventos `medido`/`resuelto`, silencio por archivo y regla, diagnóstico por modo

Rama `feature/po-hook-modos` desde `3d92d22` (integración con Python, TypeScript, hook y extractor PHP rápido ya fusionados). Los números de línea de abajo son del árbol de `3d92d22`, verificados con `nl`.

Objetivo (spec `docs/superpowers/specs/2026-11-16-patron-oportuno-design.md` §10.4 y §13 fase 3): la "semana en modo sombra con registro de aceptación" necesita que el hook pueda correr sin mostrar nada, que el registro diga cuántas ediciones se midieron, cuántos avisos hubo (o habría habido) y cuántos se resolvieron después, y que César pueda silenciar un falso positivo concreto.

## Diagnóstico

- No hay modo: `src/patron_oportuno/hook.py:109-119` (`ejecutar(entrada, env, *, git, extraer, evaluar, reloj, ahora, dormir)`) siempre devuelve el JSON de `componer` (`hook.py:252-257`); `hook.py:279-289` (`main_hook()`) no recibe parámetros; `src/patron_oportuno/cli.py:26-27` define `hook --agente` sin `--modo` y `cli.py:62-63` llama `main_hook()` sin argumentos.
- El comando del plugin está fijado por test: `tests/test_diagnostico.py:117-123` exige exactamente `"${CLAUDE_PLUGIN_DATA}/venv/bin/patron-oportuno" hook --agente claude` en `plugin/hooks/hooks.json`. La semana de sombra se despliega con la variable de entorno, sin tocar `hooks.json`.
- Eventos cerrados: `src/patron_oportuno/estado.py:27-43` (`EVENTOS`) no tiene `medido`, `aviso_sombra`, `resuelto`, `silenciado`, `resuelto_silenciado`, `modo_invalido` ni `silencio_corrupto`; `estado.py:352` (`registrar`) escribe siempre las mismas 7 claves y `tests/test_estado.py:194-207` compara la línea completa con `==`, así que `modo` solo puede aparecer cuando se pasa.
- No hay denominador: nada registra las ediciones medidas; tras medir solo se registran `aviso`/`recortado` (`hook.py:252-256`).
- `resuelto` no se puede calcular fuera del flanco: `src/patron_oportuno/flanco.py:92-159` (`aplicar_flanco`) pisa `p["arriba"] = arriba` en `flanco.py:148` sin dejar rastro del valor anterior, y devuelve `(avisos, evento)`, que desempaquetan `tests/test_flanco.py:53` y `tests/test_flanco.py:181` (`== ([], None)`) y `hook.py:229`.
- Punto de inyección de la carrera: `hook.py:229` llama `aplicar_flanco` por el nombre global del módulo y la revalidación bajo candado está en `hook.py:233-249` (inodo, mtime y sha releídos **después** de aplicar el flanco y antes de `guardar`). `tests/test_fusion_final.py:150-171` y `:229-257` parchean `hook.aplicar_flanco` para editar/reemplazar/borrar el archivo justo después del flanco. Si el hook pasa a llamar otro nombre sin actualizar esos tests, el parche no se ejecuta y los tests pasan sin probar la carrera.
- No existe silencio: no hay `silencio.py` ni subcomando `silenciar`. La spec §8 lo prevé como herramienta MCP (última fase); acá se adelanta el almacén y la CLI. El directorio de datos es configurable por el entorno (`estado.py:99-109`), así que el almacén no puede confiar en que sus archivos no sean enlaces.
- Diagnóstico sin modo ni `n`: `src/patron_oportuno/diagnostico.py:39-71` (`leer_eventos`) solo conserva `evento`, `motivo`, `ruta`; `diagnostico.py:86-96` (`informe`) produce `{"eventos": [...]}` y `tests/test_diagnostico.py:70-73` lo compara exacto: el agregado por modo va en una opción nueva (`--por-modo`).
- Tests de eventos exactos que cambian con `medido`: `tests/test_hook.py:76`, `:89`, `:97`, `:124`, `:195`, `:326`. No cambian `:188` (candado ocupado: no se guarda), `:232`, `:244`, `:256` (omitidos) ni `:277` (sin git).
- Supuestos verificados (venv del worktree): con HEAD=`ayudas.CUATRO` y disco=`ayudas.CINCO` el frío desde HEAD no registra evento y avisa `objeto_parametro` de `-::crear`; al volver a `CUATRO` el estado queda `arriba=False`, `armado=True` y `avisadas` con un hash. Con HEAD=`CINCO` y luego `CUATRO`, `avisadas` queda vacío. `UMBRALES["op_params"] == 5`. `info_git(...).top` ya es `os.path.realpath`. `json.loads` de 100 000 corchetes anidados lanza `RecursionError`.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? **No.** El modo es un valor de dos estados que solo cambia el nombre de un evento y si se devuelve la salida: un `if` en un punto, no una Strategy. El silencio es un almacén JSON con tres funciones, como `estado.guardar/cargar`. `Resultado` es un dataclass de retorno, no un patrón GoF.

## Decisiones

- **Precedencia del modo:** `--modo` explícito > `PATRON_OPORTUNO_MODO` > `"avisar"`. Se normaliza con `strip().lower()`; vacío cuenta como ausente. Un valor **inválido** (entorno o `ejecutar(modo=...)`) cae a `"avisar"` y el hook registra `modo_invalido` en esa ejecución. En la CLI `--modo` usa `choices` (argparse sale con 2, como `--agente`, `tests/test_hook.py:392-393`).
- **Despliegue de la semana de sombra:** `PATRON_OPORTUNO_MODO=sombra` en el `env` de la configuración de Claude Code; `hooks.json` no cambia.
- **`medido`:** una vez por edición cuyo resultado se guardó: después de `guardar(...)` (incluye "mismo contenido, mismo head", que vuelve a guardar sin avisar). No se registra si la ruta se omite, si el candado está ocupado o si la medición es vieja.
- **`resuelto`:** lo detecta el flanco. Para cada símbolo confiable presente y cada regla: si `p["arriba"]` (valor previo) y no `arriba` y `p["avisadas"]` no está vacío, la regla va a `resueltos`. No cuentan los símbolos que desaparecen, las unidades no confiables ni las reglas que estaban arriba desde la base sin avisarse. En sombra `avisadas` se llena igual: `resuelto` en sombra mide la corrección "natural" sin aviso, la línea base contra la que se compara `avisar`.
- **Un único punto de inyección del flanco en el hook:** `hook.py` importa `aplicar` de `flanco` y lo llama por el nombre global `aplicar` (una sola llamada). `aplicar_flanco` sigue existiendo en `flanco.py` solo para compatibilidad y el hook ya no la importa.
- **Silencio:** granularidad `(rel, regla)` por raíz del repo; filtra avisos y resueltos antes de componer y contar (los suprimidos se registran: `silenciado` con `n` = avisos suprimidos, `resuelto_silenciado` con `n` = resueltos suprimidos); no toca el estado del flanco. **Fail-open:** cualquier fallo al leer el almacén (corrupto, ilegible, enlace, anidado) hace que el hook muestre los avisos sin silencio y registre `silencio_corrupto`. El almacén abre cada componente por `dir_fd` con `O_NOFOLLOW` y usa un candado propio (no `estado.bloquear`, que hace `mkdir(parents=True)` y abre sin `O_NOFOLLOW`, `estado.py:327-349`). La CLI aplica la misma política de enlaces que el hook: rechaza cualquier componente enlazado bajo la raíz, también un enlace a otro archivo del repo.
- **Métrica de aceptación:** `resueltos_tras_aviso` (eventos `resuelto`) es un **proxy** de aceptación —la regla avisada dejó de cumplirse en una edición posterior—, no aceptación medida; el diagnóstico lo dice en su salida. Las tasas por 100 ediciones se dan sobre avisos mostrados y sobre avisos totales (mostrados + recortados).

## Tarea 1 — Modo `avisar`/`sombra`, `modo_invalido` y evento `medido`

Archivos: `src/patron_oportuno/estado.py`, `src/patron_oportuno/hook.py`, `src/patron_oportuno/cli.py`, `tests/test_hook.py` (solo las seis aserciones listadas), nuevo `tests/test_hook_modos.py`.

1. `estado.py`:
   - `MODOS = ("avisar", "sombra")`.
   - `EVENTOS` agrega `"medido"`, `"aviso_sombra"`, `"resuelto"`, `"silenciado"`, `"resuelto_silenciado"`, `"modo_invalido"`, `"silencio_corrupto"` (los de las tareas 2 y 3 se declaran acá una sola vez).
   - `registrar(..., n=None, clase=None, modo=None)`: si `modo is not None and modo not in MODOS` → `ValueError`. Con `modo` no nulo la línea agrega la clave `"modo"` al final; con `None` la línea queda **idéntica** a hoy.
2. `hook.py`:
   - `ENTORNO_MODO = "PATRON_OPORTUNO_MODO"`; importa `MODOS`.
   - `resolver_modo(flag, env) -> tuple[str, bool]` (modo, válido): candidato = `flag` si no es `None`, si no `env.get(ENTORNO_MODO)`. `None` o vacío tras `strip()` → `("avisar", True)`. Si es `str` y normalizado está en `MODOS` → `(normalizado, True)`. Cualquier otro caso → `("avisar", False)`. Nunca lanza (excepción → `("avisar", False)`).
   - `ejecutar(entrada, env, *, modo=None, git=None, ...)`: lo primero es `modo, modo_valido = resolver_modo(modo, env)`. `anotar` y el `registrar` de `error_interno` pasan `modo=modo`. Justo después de definir `anotar` (antes del `try`): si no `modo_valido`, `anotar("modo_invalido")`.
   - Tras `guardar(...)` (al salir del `with bloquear`, antes de componer): `anotar("medido")`.
   - Tras `componer`: si `mostrados`, `anotar("aviso" if modo == "avisar" else "aviso_sombra", n=mostrados)`; `recortado` como hoy en ambos modos. Devuelve `salida` en `avisar` y `""` en `sombra`.
   - `main_hook(modo=None)` llama `ejecutar(entrada, os.environ, modo=modo)`.
3. `cli.py`: `hook.add_argument("--modo", choices=list(MODOS), default=None)`; `return main_hook(args.modo)`.
4. `tests/test_hook.py`: reemplazar exactamente estas aserciones (ninguna otra línea cambia):
   - `:76` → `assert hook.nombres() == ["base_cero", "medido", "aviso"]`
   - `:89` → `assert hook.nombres() == ["base_actual", "medido"]`
   - `:97` → `assert hook.nombres() == ["medido"]`
   - `:124` → `assert [(e["evento"], e["n"]) for e in hook.eventos()] == [("base_cero", None), ("medido", None), ("aviso", 3), ("recortado", 2)]`
   - `:195` → `assert hook.nombres() == ["sin_presupuesto", "medido"]`
   - `:326` → `assert hook.nombres() == ["base_cero", "medido", "aviso", "base_actual", "medido"]`

```python
# tests/test_hook_modos.py
import json
import os
import subprocess
import sys
from pathlib import Path

import pytest
from ayudas import CINCO, CUATRO, MUCHAS

from patron_oportuno import estado
from patron_oportuno.hook import ejecutar, resolver_modo

SOMBRA = {"PATRON_OPORTUNO_MODO": "sombra"}


def entrada(ruta, tool="Edit", sesion="s1", creacion=False) -> bytes:
    e = {"session_id": sesion, "hook_event_name": "PostToolUse", "tool_name": tool,
         "tool_input": {"file_path": str(ruta)}, "tool_response": {"type": "create"} if creacion else {}}
    return json.dumps(e).encode()


def correr_hook(datos: Path, ruta: Path, entorno=None, creacion=False, **kw) -> str:
    env = {"CLAUDE_PLUGIN_DATA": str(datos), **(entorno or {})}
    tool = "Write" if creacion else "Edit"
    return ejecutar(entrada(ruta, tool=tool, creacion=creacion), env, ahora=lambda: 1000.0, **kw)


def eventos(datos: Path) -> list[dict]:
    d = datos / "diagnostico"
    if not d.exists():
        return []
    return [json.loads(x) for f in sorted(d.glob("*.jsonl")) for x in f.read_text().splitlines()]


def regla_guardada(datos: Path, rel: str, simbolo: str, regla: str) -> dict:
    [archivo] = (datos / "estado" / "v1").glob("*.json")
    return json.loads(archivo.read_text())["archivos"][rel]["simbolos"][estado.hash_corto(simbolo)]["reglas"][regla]


@pytest.mark.parametrize("flag, entorno, esperado", [
    (None, {}, ("avisar", True)),
    (None, {"PATRON_OPORTUNO_MODO": ""}, ("avisar", True)),
    (None, {"PATRON_OPORTUNO_MODO": "sombra"}, ("sombra", True)),
    (None, {"PATRON_OPORTUNO_MODO": " Sombra "}, ("sombra", True)),
    (None, {"PATRON_OPORTUNO_MODO": "avisar"}, ("avisar", True)),
    (None, {"PATRON_OPORTUNO_MODO": "sombre"}, ("avisar", False)),
    ("avisar", {"PATRON_OPORTUNO_MODO": "sombra"}, ("avisar", True)),
    ("sombra", {"PATRON_OPORTUNO_MODO": "avisar"}, ("sombra", True)),
    ("ruidoso", {"PATRON_OPORTUNO_MODO": "sombra"}, ("avisar", False)),
    (3, {}, ("avisar", False)),
])
def test_resolver_modo(flag, entorno, esperado):
    assert resolver_modo(flag, entorno) == esperado


def test_eventos_y_modos_declarados():
    assert {"medido", "aviso_sombra", "resuelto", "silenciado", "resuelto_silenciado", "modo_invalido",
            "silencio_corrupto"} <= estado.EVENTOS
    assert estado.MODOS == ("avisar", "sombra")


def test_registrar_con_modo(tmp_path: Path):
    estado.registrar(tmp_path, "s1", "medido", ahora=1, ruta="src/A.php", modo="sombra")
    estado.registrar(tmp_path, "s1", "sin_git", ahora=2)
    archivo = tmp_path / "diagnostico" / (estado.clave_sesion("s1") + ".jsonl")
    primera, segunda = [json.loads(x) for x in archivo.read_text().splitlines()]
    assert (primera["evento"], primera["modo"], primera["ruta"]) == ("medido", "sombra", "src/A.php")
    assert "modo" not in segunda
    with pytest.raises(ValueError):
        estado.registrar(tmp_path, "s1", "medido", ahora=3, modo="ruidoso")


def test_avisar_por_defecto_registra_medido_y_aviso(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    datos = tmp_path / "datos"
    salida = correr_hook(datos, r / "src/A.php")
    assert "Objeto parámetro" in json.loads(salida)["hookSpecificOutput"]["additionalContext"]
    assert [(e["evento"], e["n"], e["modo"], e["ruta"]) for e in eventos(datos)] == [
        ("medido", None, "avisar", "src/A.php"), ("aviso", 1, "avisar", "src/A.php")]


def test_mismo_contenido_dos_veces_dos_medidos_un_aviso(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    datos = tmp_path / "datos"
    assert correr_hook(datos, r / "src/A.php") != ""
    assert correr_hook(datos, r / "src/A.php") == ""
    assert [e["evento"] for e in eventos(datos)] == ["medido", "aviso", "medido"]


def test_sombra_calla_pero_guarda_estado_y_registra(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    datos = tmp_path / "datos"
    assert correr_hook(datos, r / "src/A.php", SOMBRA) == ""
    assert [(e["evento"], e["n"], e["modo"]) for e in eventos(datos)] == [
        ("medido", None, "sombra"), ("aviso_sombra", 1, "sombra")]
    p = regla_guardada(datos, "src/A.php", "-::crear", "objeto_parametro")
    assert (p["arriba"], p["armado"], len(p["avisadas"])) == (True, False, 1)
    (r / "src/A.php").write_bytes(CINCO + b"// otra edicion\n")
    assert correr_hook(datos, r / "src/A.php", SOMBRA) == ""
    assert [e["evento"] for e in eventos(datos)] == ["medido", "aviso_sombra", "medido"]


def test_sombra_registra_recortados(hacer_repo, tmp_path: Path):
    r = hacer_repo({"README": b"x"})
    (r / "src").mkdir()
    (r / "src/A.php").write_bytes(MUCHAS)
    datos = tmp_path / "datos"
    assert correr_hook(datos, r / "src/A.php", SOMBRA, creacion=True) == ""
    assert [(e["evento"], e["n"]) for e in eventos(datos)] == [
        ("base_cero", None), ("medido", None), ("aviso_sombra", 3), ("recortado", 2)]


def test_flag_explicito_gana_al_entorno(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    datos = tmp_path / "datos"
    salida = correr_hook(datos, r / "src/A.php", SOMBRA, modo="avisar")
    assert "Objeto parámetro" in salida
    assert [(e["evento"], e["modo"]) for e in eventos(datos)] == [("medido", "avisar"), ("aviso", "avisar")]


def test_modo_invalido_avisa_y_lo_registra(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    datos = tmp_path / "datos"
    salida = correr_hook(datos, r / "src/A.php", {"PATRON_OPORTUNO_MODO": "sombre"})
    assert "Objeto parámetro" in salida
    assert [(e["evento"], e["modo"]) for e in eventos(datos)] == [
        ("modo_invalido", "avisar"), ("medido", "avisar"), ("aviso", "avisar")]


def test_excluido_no_cuenta_como_medido(hacer_repo, tmp_path: Path):
    r = hacer_repo({"tests/AT.php": CUATRO})
    (r / "tests/AT.php").write_bytes(CINCO)
    datos = tmp_path / "datos"
    assert correr_hook(datos, r / "tests/AT.php", SOMBRA) == ""
    assert [(e["evento"], e["motivo"], e["modo"]) for e in eventos(datos)] == [("omitido", "excluido", "sombra")]


def correr_cli(*args, entrada_bytes, tmp_path: Path, extra=None):
    env = {"PATH": os.environ["PATH"], "HOME": str(tmp_path), "CLAUDE_PLUGIN_DATA": str(tmp_path / "datos"),
           **(extra or {})}
    return subprocess.run([sys.executable, "-m", "patron_oportuno", *args], input=entrada_bytes,
                          capture_output=True, env=env, timeout=60, check=False)


def test_cli_hook_con_modo(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    p = correr_cli("hook", "--agente", "claude", "--modo", "sombra", entrada_bytes=entrada(r / "src/A.php"),
                   tmp_path=tmp_path)
    assert (p.returncode, p.stdout) == (0, b"")
    assert [e["evento"] for e in eventos(tmp_path / "datos")] == ["medido", "aviso_sombra"]
    p = correr_cli("hook", "--agente", "claude", "--modo", "ruidoso", entrada_bytes=b"", tmp_path=tmp_path)
    assert p.returncode == 2


def test_cli_hook_modo_desde_entorno(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    p = correr_cli("hook", "--agente", "claude", entrada_bytes=entrada(r / "src/A.php"), tmp_path=tmp_path,
                   extra=SOMBRA)
    assert (p.returncode, p.stdout) == (0, b"")
    assert [e["evento"] for e in eventos(tmp_path / "datos")] == ["medido", "aviso_sombra"]
```

Verificación: `.venv/bin/pytest -q tests/test_hook_modos.py tests/test_hook.py tests/test_estado.py tests/test_diagnostico.py`

## Tarea 2 — `resuelto`: el flanco lo detecta y el hook lo registra; un solo punto de inyección

Archivos: `src/patron_oportuno/flanco.py`, `src/patron_oportuno/hook.py`, `tests/test_fusion_final.py` (solo el nombre parcheado), nuevo `tests/test_resuelto.py`.

1. `flanco.py`:
   - `@dataclass(frozen=True) class Resultado: avisos: list[dict]; evento: str | None; resueltos: tuple[str, ...] = ()`.
   - `aplicar(estado, rel, medicion, base, head, umbrales=None) -> Resultado` con el cuerpo actual de `aplicar_flanco` (`flanco.py:92-159`). Retornos tempranos: `Resultado([], "medicion_vieja")` y `Resultado([], None)`. En el bucle por regla (`flanco.py:123-148`), antes de `p["arriba"] = arriba`: `if p["arriba"] and not arriba and p["avisadas"]: resueltos.append(regla)`. Retorno final `Resultado(avisos, None, tuple(resueltos))`.
   - `aplicar_flanco(...)` queda como envoltorio: `r = aplicar(...)`; `return r.avisos, r.evento`. `tests/test_flanco.py` no se toca.
2. `hook.py`: importa `aplicar` (y deja de importar `aplicar_flanco`); la única llamada al flanco es `resultado = aplicar(actual, rel, medicion, base, info.head)`, por el nombre global del módulo (nada de alias locales ni referencias guardadas al importar: así `monkeypatch.setattr(hook, "aplicar", ...)` intercepta la llamada). `resultado.evento == "medicion_vieja"` sigue el camino actual y la revalidación `hook.py:233-249` queda igual, después de `aplicar` y antes de `guardar`. Tras registrar `aviso`/`aviso_sombra` y `recortado`: si hay resueltos, `anotar("resuelto", n=len(resueltos))`.
3. `tests/test_fusion_final.py`: en `test_cambio_despues_de_aplicar_flanco_no_se_guarda` (`:160`, `:168`) y `test_reemplazo_con_otro_inodo_o_borrado_no_se_guarda` (`:239`, `:253`, `:257`) reemplazar `hook.aplicar_flanco` / `"aplicar_flanco"` por `hook.aplicar` / `"aplicar"`. Nada más cambia en ese archivo.
4. **Comprobación en rojo de la carrera** (registrar con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-modos 2 --rojo '<comando>'`): sustituir temporalmente en `hook.py` la expresión de `vigente` por `vigente = True`, correr `.venv/bin/pytest -q tests/test_fusion_final.py -k "cambio_despues or reemplazo_con_otro"` → deben **fallar** los dos (el estado se pisa); restaurar y comprobar que pasan. Si pasaran con la mutación, el parche no está interceptando la llamada.

```python
# tests/test_resuelto.py
import json
from pathlib import Path

from ayudas import CINCO, CUATRO

from patron_oportuno import estado, hook
from patron_oportuno.flanco import BASE_CERO, Base, Medicion, Resultado, aplicar, aplicar_flanco
from patron_oportuno.hook import ejecutar

HEAD = "a" * 40
REL = "src/A.php"
U = {"em_sent": 50}


def unidad(simbolo="C::m", n_params=0, confiable=True):
    return {"simbolo": simbolo, "linea_inicio": 10, "linea_fin": 70, "confiable": confiable,
            "n_sent": 5, "n_nodos": 100, "bytes": 500,
            "parametros": [{"nombre": f"$p{i}"} for i in range(n_params)], "fragmentos": []}


def op(simbolo="C::m"):
    return {"regla": "objeto_parametro", "veredicto": "conviene", "sombra": False, "simbolo": simbolo,
            "linea": 10, "motivo": "uso_conjunto", "mensaje": f"Objeto parámetro: {simbolo}",
            "firma_causa": ["objeto_parametro", simbolo, "$a", "$b", "$c", "$d", "$e"]}


def em(simbolo="C::m"):
    return {"regla": "extract_method", "veredicto": "conviene", "sombra": False, "simbolo": simbolo,
            "linea": 10, "motivo": "bloques_separables", "mensaje": f"Extraer método: {simbolo}",
            "firma_causa": ["extract_method", simbolo, "h1"]}


def ext(unidades, tiene_error=False):
    return {"lenguaje": "php", "tiene_error": tiene_error, "primera_linea_error": None, "unidades": unidades}


def med(t, unidades, veredictos):
    return Medicion(t, f"{t:016x}", ext(unidades), veredictos)


def nuevo():
    return estado.nuevo_estado("refs/heads/main", HEAD, 1)


def test_avisado_que_baja_es_resuelto_una_sola_vez():
    s = nuevo()
    r1 = aplicar(s, REL, med(1, [unidad(n_params=5)], [op()]), BASE_CERO, HEAD, U)
    assert isinstance(r1, Resultado)
    assert (len(r1.avisos), r1.evento, r1.resueltos) == (1, None, ())
    r2 = aplicar(s, REL, med(2, [unidad(n_params=4)], []), BASE_CERO, HEAD, U)
    assert (r2.avisos, r2.evento, r2.resueltos) == ([], None, ("objeto_parametro",))
    assert estado.es_valido(s)
    r3 = aplicar(s, REL, med(3, [unidad(n_params=3)], []), BASE_CERO, HEAD, U)
    assert r3.resueltos == ()


def test_sigue_arriba_no_es_resuelto():
    s = nuevo()
    aplicar(s, REL, med(1, [unidad(n_params=5)], [op()]), BASE_CERO, HEAD, U)
    r2 = aplicar(s, REL, med(2, [unidad(n_params=6)], [op()]), BASE_CERO, HEAD, U)
    assert r2.resueltos == ()


def test_dos_reglas_resueltas_en_orden_de_reglas_hook():
    s = nuevo()
    r1 = aplicar(s, REL, med(1, [unidad(n_params=5)], [op(), em()]), BASE_CERO, HEAD, U)
    assert len(r1.avisos) == 2
    r2 = aplicar(s, REL, med(2, [unidad(n_params=0)], []), BASE_CERO, HEAD, U)
    assert r2.resueltos == ("extract_method", "objeto_parametro")


def test_arriba_desde_la_base_sin_aviso_no_es_resuelto():
    s = nuevo()
    base = Base("head", ext([unidad(n_params=5)]), [op()])
    r1 = aplicar(s, REL, med(1, [unidad(n_params=5)], [op()]), base, HEAD, U)
    assert r1.avisos == []
    r2 = aplicar(s, REL, med(2, [unidad(n_params=4)], []), base, HEAD, U)
    assert r2.resueltos == ()


def test_no_confiable_o_desaparecido_no_es_resuelto():
    s = nuevo()
    aplicar(s, REL, med(1, [unidad(n_params=5)], [op()]), BASE_CERO, HEAD, U)
    assert aplicar(s, REL, med(2, [unidad(n_params=4, confiable=False)], []), BASE_CERO, HEAD, U).resueltos == ()
    s = nuevo()
    aplicar(s, REL, med(1, [unidad(n_params=5)], [op()]), BASE_CERO, HEAD, U)
    assert aplicar(s, REL, med(2, [unidad("C::otro")], []), BASE_CERO, HEAD, U).resueltos == ()


def test_retornos_tempranos():
    s = nuevo()
    m = med(5, [unidad(n_params=5)], [op()])
    aplicar(s, REL, m, BASE_CERO, HEAD, U)
    assert aplicar(s, REL, m, BASE_CERO, HEAD, U) == Resultado([], None, ())
    vieja = Medicion(1, "f" * 16, ext([unidad()]), [])
    assert aplicar(s, REL, vieja, BASE_CERO, HEAD, U) == Resultado([], "medicion_vieja", ())


def test_aplicar_flanco_sigue_devolviendo_dos_valores():
    s = nuevo()
    avisos, evento = aplicar_flanco(s, REL, med(1, [unidad(n_params=5)], [op()]), BASE_CERO, HEAD, U)
    assert (len(avisos), evento) == (1, None)
    assert aplicar_flanco(s, REL, med(2, [unidad(n_params=4)], []), BASE_CERO, HEAD, U) == ([], None)


def test_hook_usa_aplicar_como_unico_punto_de_inyeccion():
    assert hook.aplicar is aplicar
    assert not hasattr(hook, "aplicar_flanco")


def entrada(ruta) -> bytes:
    return json.dumps({"session_id": "s1", "hook_event_name": "PostToolUse", "tool_name": "Edit",
                       "tool_input": {"file_path": str(ruta)}, "tool_response": {}}).encode()


def correr_hook(datos: Path, ruta: Path, entorno=None) -> str:
    env = {"CLAUDE_PLUGIN_DATA": str(datos), **(entorno or {})}
    return ejecutar(entrada(ruta), env, ahora=lambda: 1000.0)


def eventos(datos: Path) -> list[dict]:
    d = datos / "diagnostico"
    return [json.loads(x) for f in sorted(d.glob("*.jsonl")) for x in f.read_text().splitlines()]


def test_hook_llama_al_flanco_por_el_nombre_parcheable(hacer_repo, tmp_path: Path, monkeypatch):
    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    llamadas = []

    def espia(*args, **kwargs):
        llamadas.append(args[1])
        return aplicar(*args, **kwargs)

    monkeypatch.setattr(hook, "aplicar", espia)
    assert correr_hook(tmp_path / "datos", r / "src/A.php") != ""
    assert llamadas == ["src/A.php"]


def test_hook_registra_resuelto(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    datos = tmp_path / "datos"
    (r / "src/A.php").write_bytes(CINCO)
    assert correr_hook(datos, r / "src/A.php") != ""
    (r / "src/A.php").write_bytes(CUATRO)
    assert correr_hook(datos, r / "src/A.php") == ""
    (r / "src/A.php").write_bytes(CUATRO + b"// sigue abajo\n")
    assert correr_hook(datos, r / "src/A.php") == ""
    assert [(e["evento"], e["n"], e["ruta"]) for e in eventos(datos)] == [
        ("medido", None, "src/A.php"), ("aviso", 1, "src/A.php"),
        ("medido", None, "src/A.php"), ("resuelto", 1, "src/A.php"),
        ("medido", None, "src/A.php")]


def test_hook_registra_resuelto_en_sombra(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    datos = tmp_path / "datos"
    sombra = {"PATRON_OPORTUNO_MODO": "sombra"}
    (r / "src/A.php").write_bytes(CINCO)
    assert correr_hook(datos, r / "src/A.php", sombra) == ""
    (r / "src/A.php").write_bytes(CUATRO)
    assert correr_hook(datos, r / "src/A.php", sombra) == ""
    assert [(e["evento"], e["n"], e["modo"]) for e in eventos(datos)] == [
        ("medido", None, "sombra"), ("aviso_sombra", 1, "sombra"),
        ("medido", None, "sombra"), ("resuelto", 1, "sombra")]


def test_head_ya_arriba_nunca_avisado_no_es_resuelto(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CINCO})
    datos = tmp_path / "datos"
    (r / "src/A.php").write_bytes(CINCO + b"// toque\n")
    assert correr_hook(datos, r / "src/A.php") == ""
    (r / "src/A.php").write_bytes(CUATRO)
    assert correr_hook(datos, r / "src/A.php") == ""
    assert [e["evento"] for e in eventos(datos)] == ["medido", "medido"]
```

Verificación: `.venv/bin/pytest -q tests/test_resuelto.py tests/test_flanco.py tests/test_fusion_final.py tests/test_hook.py tests/test_hook_modos.py`

## Tarea 3 — Silencio por (archivo, regla): almacén con dirfd y sin enlaces, fail-open en el hook y CLI `silenciar`

Archivos: nuevo `src/patron_oportuno/silencio.py`, `src/patron_oportuno/hook.py`, `src/patron_oportuno/cli.py`, nuevo `tests/test_silencio.py`.

1. `silencio.py` (no importa `tree_sitter` ni `flanco`; **no** usa `estado.bloquear` ni `estado.guardar`, que hacen `mkdir(parents=True)` y abren sin `O_NOFOLLOW`):
   - `VERSION = 1`, `MAX_SILENCIO = 256 * 1024`, `MAX_PARES = 2000`, `MAX_RUTA = 1024`, `INTENTOS_CANDADO = 200`, `PAUSA_CANDADO = 0.01`.
   - `nombre(top) -> str`: `sha256(str(top).encode()).hexdigest()[:32]`. `ruta_silencio(datos, top) -> Path`: `Path(datos) / "silencio" / "v1" / f"{nombre(top)}.json"` (solo informativa: el código abre por `dir_fd`, nunca por esta ruta). El candado es `f"{nombre(top)}.lock"` en el mismo directorio.
   - `ruta_valida(rel) -> bool`: `estado._es_ruta_relativa(rel)`, `len(rel) <= MAX_RUTA` y ningún carácter con `unicodedata.category(c)` que empiece con `"C"` (`\t`, `\r`, ESC, bidi U+202E/U+2066, BOM) ni en `{"Zl", "Zp"}` (U+2028/U+2029).
   - Apertura de directorios **componente por componente**: `fd_datos = os.open(datos, O_RDONLY | O_DIRECTORY | O_CLOEXEC)` (si no existe y se va a escribir: `os.makedirs(datos, 0o700, exist_ok=True)` antes; `dir_datos` es configuración del usuario y se acepta tal cual). Para `"silencio"` y luego `"v1"`: si se escribe, `os.mkdir(nombre, 0o700, dir_fd=fd)` ignorando `FileExistsError`; luego `os.open(nombre, O_RDONLY | O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC, dir_fd=fd)`. Con un enlace Linux da `ENOTDIR` (directorio) o `ELOOP` (archivo); ante cualquier `OSError` distinto de `ENOENT` se clasifica con `os.stat(nombre, dir_fd=fd, follow_symlinks=False)` (no `os.lstat(..., follow_symlinks=...)`, que en Python 3.11 lanza `TypeError`) y `stat.S_ISLNK(...)`: enlace → `"enlace"`, si no `"corrupto"`. Todos los descriptores se cierran en `finally`.
   - `cargar(datos, top) -> tuple[set[tuple[str, str]], str | None]`, **nunca lanza** (captura `Exception`): `(set(), None)` si falta `datos`, `silencio`, `v1` o el archivo; `(set(), "enlace")` si un directorio o el archivo es enlace; el archivo se abre con `os.open(f"{nombre}.json", O_RDONLY | O_NOFOLLOW | O_CLOEXEC, dir_fd=fd_v1)`. `(set(), "corrupto")` si no es regular (`fstat`), pesa más de `MAX_SILENCIO`, cualquier `OSError`, `UnicodeError`, `ValueError`, `RecursionError`, `TypeError`, raíz no `dict`, `version != 1` o `pares` no lista. Si no, `(pares, None)` con las entradas válidas (lista de exactamente dos `str`, `ruta_valida(rel)`, `regla in REGLAS_HOOK`; las demás se ignoran; máximo `MAX_PARES`). Lectura sin candado (la escritura es atómica).
   - `silenciados(datos, top) -> set`: `cargar(...)[0]`.
   - `silenciar(datos, top, rel, regla) -> bool` (True si agregó) y `quitar(...) -> bool` (True si quitó): validan `ruta_valida(rel)` y `regla in REGLAS_HOOK` (→ `ValueError`); `silenciar` lanza `ValueError` si superaría `MAX_PARES`. Abren `v1` creando componentes como arriba (enlace → `OSError` **antes de crear nada dentro**), `os.fchmod(fd_silencio, 0o700)` y `os.fchmod(fd_v1, 0o700)` (también si ya existían con permisos más amplios; test con `silencio/` preexistente en 0o755 que queda en 0o700), y toman el candado propio: `os.open(f"{nombre}.lock", O_RDWR | O_CREAT | O_NOFOLLOW | O_CLOEXEC, 0o600, dir_fd=fd_v1)` (enlace → `OSError`) + `fcntl.flock(LOCK_EX | LOCK_NB)` con hasta `INTENTOS_CANDADO` intentos separados por `PAUSA_CANDADO` (si no → `TimeoutError`). Bajo el candado releen con la misma lógica de `cargar` sobre `fd_v1`: `"enlace"` → `OSError` sin escribir; `"corrupto"` → parten de vacío.
   - Escritura atómica por `dir_fd`: temporal `f"{nombre}.{secrets.token_hex(8)}.tmp"` creado con `os.open(..., O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW | O_CLOEXEC, 0o600, dir_fd=fd_v1)`, `json.dumps({"version": 1, "pares": sorted(...)})`, `os.write` completo, `os.fsync`, `os.replace(tmp, final, src_dir_fd=fd_v1, dst_dir_fd=fd_v1)`; si algo falla, `os.unlink(tmp, dir_fd=fd_v1)` y se propaga.
2. `hook.py`: tras `anotar("medido")`, solo si hay avisos o resueltos: `try: pares, problema = silencio.cargar(dir_datos(env), info.top)` / `except Exception: pares, problema = set(), "corrupto"`. Si `problema`: `anotar("silencio_corrupto")` y **no se filtra** (fail-open). Si no: quita de `avisos` los `v` con `(rel, v.get("regla")) in pares` y de los resueltos las reglas con `(rel, regla) in pares`. Si quitó avisos: `anotar("silenciado", n=<avisos quitados>)` (antes de `aviso`/`aviso_sombra`). Si quitó resueltos: `anotar("resuelto_silenciado", n=<resueltos quitados>)` (después de `resuelto`, si lo hay). `resuelto` cuenta solo los no silenciados.
3. `cli.py`: subcomando `silenciar` con `archivo` (`Path`), `--regla` (obligatoria, `choices=list(REGLAS_HOOK)`), `--quitar`, `--raiz` (`Path`, por defecto `Path.cwd()`). Misma política de enlaces que el hook (que rechaza la ruta enlazada vía `seguro.leer_fuente`, `seguro.py:13-23`):
   - `raiz_dada = Path(os.path.abspath(args.raiz))`, debe ser directorio; `raiz = os.path.realpath(raiz_dada)`.
   - `ruta = Path(os.path.abspath(args.archivo if args.archivo.is_absolute() else raiz_dada / args.archivo))` (sin resolver enlaces). Si `ruta` no queda bajo `raiz_dada` (`os.path.commonpath`) → 2. Cada componente de `ruta` **por debajo de** `raiz_dada`, incluido el archivo, se comprueba con `os.path.islink`: si alguno es enlace → 2 (enlace interno a otro archivo del repo, directorio enlazado o enlace hacia fuera). Con `--quitar` los componentes inexistentes se toleran; sin `--quitar` el archivo debe ser regular.
   - `real = os.path.join(raiz, os.path.relpath(ruta, raiz_dada))`; `info, _ = flanco.info_git(raiz, timeout=5)`; `None` → 2. `rel = os.path.relpath(real, info.top).replace(os.sep, "/")`; si empieza con `..` o `not silencio.ruta_valida(rel)` → 2.
   - `ValueError` → 2; `OSError`/`TimeoutError` → 1. Ningún mensaje (stdout ni stderr) incluye la ruta cruda.
   - Salida exacta en éxito (una línea, código 0), con `r = diagnostico.sanear_ruta(rel)`: `silenciado: {r} {regla}` · `ya silenciado: {r} {regla}` · `quitado: {r} {regla}` · `no estaba silenciado: {r} {regla}`.

```python
# tests/test_silencio.py
import hashlib
import json
import os
import stat
import subprocess
import sys
from pathlib import Path

import pytest
from ayudas import CINCO, CUATRO

from patron_oportuno import silencio
from patron_oportuno.hook import ejecutar

TOP = "/x/repo"
OP = "objeto_parametro"
VALIDO = json.dumps({"version": 1, "pares": [["src/A.php", OP]]})


def contenido_de(directorio: Path) -> dict:
    return {p.name: (p.read_bytes() if p.is_file() else None) for p in sorted(directorio.iterdir())}


def test_silenciar_listar_y_quitar(tmp_path: Path):
    datos = tmp_path / "datos"
    assert silencio.cargar(datos, TOP) == (set(), None)
    assert silencio.silenciar(datos, TOP, "src/A.php", OP) is True
    assert silencio.silenciar(datos, TOP, "src/A.php", OP) is False
    assert silencio.silenciar(datos, TOP, "src/B.py", "extract_method") is True
    assert silencio.cargar(datos, TOP) == ({("src/A.php", OP), ("src/B.py", "extract_method")}, None)
    assert silencio.silenciados(datos, "/x/otro") == set()
    archivo = silencio.ruta_silencio(datos, TOP)
    assert archivo == datos / "silencio" / "v1" / (hashlib.sha256(TOP.encode()).hexdigest()[:32] + ".json")
    assert stat.S_IMODE(archivo.stat().st_mode) == 0o600
    assert stat.S_IMODE(archivo.parent.stat().st_mode) == 0o700
    assert stat.S_IMODE((datos / "silencio").stat().st_mode) == 0o700
    assert list(archivo.parent.glob("*.tmp")) == []
    assert silencio.quitar(datos, TOP, "src/A.php", OP) is True
    assert silencio.quitar(datos, TOP, "src/A.php", OP) is False
    assert silencio.silenciados(datos, TOP) == {("src/B.py", "extract_method")}


@pytest.mark.parametrize("rel, regla", [
    ("src/A.php", "despacho"), ("/etc/passwd", OP), ("../A.php", OP), ("", OP), ("a\nb.php", OP),
    ("src/a\rb.php", OP), ("src/a\tb.php", OP), ("src/\x1b[31mA.php", OP), ("src/‮A.php", OP),
    ("src/A .php", OP), ("src/A .php", OP), ("src/⁦A.php", OP), ("src/" + "a" * 1100 + ".php", OP),
])
def test_rechaza_regla_o_ruta_invalida(tmp_path: Path, rel, regla):
    with pytest.raises(ValueError):
        silencio.silenciar(tmp_path / "datos", TOP, rel, regla)
    with pytest.raises(ValueError):
        silencio.quitar(tmp_path / "datos", TOP, rel, regla)
    assert not silencio.ruta_valida(rel) or regla != OP


def escribir_crudo(datos: Path, contenido: bytes) -> Path:
    archivo = silencio.ruta_silencio(datos, TOP)
    archivo.parent.mkdir(parents=True, exist_ok=True)
    archivo.write_bytes(contenido)
    return archivo


@pytest.mark.parametrize("contenido", [
    b"\x00basura", b"[]", b"{", b'{"version": 2, "pares": []}', b'{"version": 1, "pares": "x"}', b"\xff\xfe",
    b'{"version": 1, "pares": ' + b"[" * 100_000 + b"]" * 100_000 + b"}",
])
def test_corrupto_o_anidado_es_vacio_y_se_reescribe(tmp_path: Path, contenido):
    datos = tmp_path / "datos"
    escribir_crudo(datos, contenido)
    assert silencio.cargar(datos, TOP) == (set(), "corrupto")
    assert silencio.silenciar(datos, TOP, "src/A.php", OP) is True
    assert silencio.cargar(datos, TOP) == ({("src/A.php", OP)}, None)


def test_ilegible_es_corrupto_y_no_lanza(tmp_path: Path):
    datos = tmp_path / "datos"
    silencio.ruta_silencio(datos, TOP).mkdir(parents=True)  # un directorio con el nombre del archivo
    assert silencio.cargar(datos, TOP) == (set(), "corrupto")


def test_entradas_invalidas_se_ignoran(tmp_path: Path):
    datos = tmp_path / "datos"
    escribir_crudo(datos, json.dumps({"version": 1, "pares": [
        ["src/A.php", OP], ["../x.php", OP], ["src/B.php", "inventada"], "x", [1, 2],
        ["src/C.php", "extract_method", "sobra"], ["/abs.php", OP], ["src/\x1b[2JD.php", OP],
        ["src/E‮.php", OP]]}).encode())
    assert silencio.cargar(datos, TOP) == ({("src/A.php", OP)}, None)


def test_demasiado_grande_es_corrupto(tmp_path: Path):
    datos = tmp_path / "datos"
    escribir_crudo(datos, VALIDO.encode() + b" " * silencio.MAX_SILENCIO)
    assert silencio.cargar(datos, TOP) == (set(), "corrupto")


def test_archivo_enlazado_no_se_sigue(tmp_path: Path):
    datos = tmp_path / "datos"
    ajeno = tmp_path / "ajeno"
    ajeno.mkdir()
    (ajeno / "x.json").write_text(VALIDO)
    archivo = silencio.ruta_silencio(datos, TOP)
    archivo.parent.mkdir(parents=True)
    archivo.symlink_to(ajeno / "x.json")
    antes = contenido_de(ajeno)
    assert silencio.cargar(datos, TOP) == (set(), "enlace")
    with pytest.raises(OSError):
        silencio.silenciar(datos, TOP, "src/B.php", OP)
    assert contenido_de(ajeno) == antes
    assert archivo.is_symlink()


@pytest.mark.parametrize("enlazado", ["silencio", "silencio/v1"])
def test_directorio_enlazado_no_crea_nada_en_el_destino(tmp_path: Path, enlazado):
    datos = tmp_path / "datos"
    ajeno = tmp_path / "ajeno"
    ajeno.mkdir()
    if enlazado == "silencio/v1":
        (ajeno / (silencio.nombre(TOP) + ".json")).write_text(VALIDO)
    else:
        (ajeno / "v1").mkdir()
        (ajeno / "v1" / (silencio.nombre(TOP) + ".json")).write_text(VALIDO)
    destino = datos / enlazado
    destino.parent.mkdir(parents=True)
    destino.symlink_to(ajeno)
    antes = {str(p.relative_to(ajeno)) for p in ajeno.rglob("*")}
    assert silencio.cargar(datos, TOP) == (set(), "enlace")
    with pytest.raises(OSError):
        silencio.silenciar(datos, TOP, "src/B.php", OP)
    with pytest.raises(OSError):
        silencio.quitar(datos, TOP, "src/A.php", OP)
    assert {str(p.relative_to(ajeno)) for p in ajeno.rglob("*")} == antes  # ni .lock ni .tmp ni json nuevo


def test_candado_enlazado_no_se_sigue(tmp_path: Path):
    datos = tmp_path / "datos"
    silencio.silenciar(datos, TOP, "src/A.php", OP)
    ajeno = tmp_path / "ajeno.lock"
    ajeno.write_bytes(b"intacto")
    candado = silencio.ruta_silencio(datos, TOP).with_suffix(".lock")
    candado.unlink(missing_ok=True)
    candado.symlink_to(ajeno)
    with pytest.raises(OSError):
        silencio.silenciar(datos, TOP, "src/B.php", OP)
    assert ajeno.read_bytes() == b"intacto"
    assert silencio.silenciados(datos, TOP) == {("src/A.php", OP)}


def test_fallo_al_reemplazar_deja_el_previo(tmp_path: Path, monkeypatch):
    datos = tmp_path / "datos"
    silencio.silenciar(datos, TOP, "src/A.php", OP)

    def fallar(*_a, **_k):
        raise OSError("disco lleno")

    monkeypatch.setattr(silencio.os, "replace", fallar)
    with pytest.raises(OSError):
        silencio.silenciar(datos, TOP, "src/B.php", OP)
    monkeypatch.undo()
    assert silencio.silenciados(datos, TOP) == {("src/A.php", OP)}
    assert list(silencio.ruta_silencio(datos, TOP).parent.glob("*.tmp")) == []


def entrada(ruta) -> bytes:
    return json.dumps({"session_id": "s1", "hook_event_name": "PostToolUse", "tool_name": "Edit",
                       "tool_input": {"file_path": str(ruta)}, "tool_response": {}}).encode()


def eventos(datos: Path) -> list[dict]:
    d = datos / "diagnostico"
    return [json.loads(x) for f in sorted(d.glob("*.jsonl")) for x in f.read_text().splitlines()]


def test_hook_filtra_silenciados_y_registra_lo_suprimido(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    datos = tmp_path / "datos"
    env = {"CLAUDE_PLUGIN_DATA": str(datos)}
    silencio.silenciar(datos, os.path.realpath(r), "src/A.php", OP)
    (r / "src/A.php").write_bytes(CINCO)
    assert ejecutar(entrada(r / "src/A.php"), env, ahora=lambda: 1000.0) == ""
    (r / "src/A.php").write_bytes(CUATRO)
    assert ejecutar(entrada(r / "src/A.php"), env, ahora=lambda: 1000.0) == ""
    assert [(e["evento"], e["n"]) for e in eventos(datos)] == [
        ("medido", None), ("silenciado", 1), ("medido", None), ("resuelto_silenciado", 1)]
    assert list((datos / "estado" / "v1").glob("*.json"))


def test_silencio_de_otra_regla_u_otro_archivo_no_filtra(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    datos = tmp_path / "datos"
    top = os.path.realpath(r)
    silencio.silenciar(datos, top, "src/A.php", "extract_method")
    silencio.silenciar(datos, top, "src/B.php", OP)
    (r / "src/A.php").write_bytes(CINCO)
    salida = ejecutar(entrada(r / "src/A.php"), {"CLAUDE_PLUGIN_DATA": str(datos)}, ahora=lambda: 1000.0)
    assert "Objeto parámetro" in salida
    assert [e["evento"] for e in eventos(datos)] == ["medido", "aviso"]


@pytest.mark.parametrize("dano", ["anidado", "enlace"])
def test_hook_fail_open_con_silencio_danado(hacer_repo, tmp_path: Path, dano):
    r = hacer_repo({"src/A.php": CUATRO})
    datos = tmp_path / "datos"
    archivo = silencio.ruta_silencio(datos, os.path.realpath(r))
    archivo.parent.mkdir(parents=True)
    if dano == "anidado":
        archivo.write_bytes(b'{"version": 1, "pares": ' + b"[" * 100_000 + b"]" * 100_000 + b"}")
    else:
        ajeno = tmp_path / "ajeno.json"
        ajeno.write_text(VALIDO)
        archivo.symlink_to(ajeno)
    (r / "src/A.php").write_bytes(CINCO)
    salida = ejecutar(entrada(r / "src/A.php"), {"CLAUDE_PLUGIN_DATA": str(datos)}, ahora=lambda: 1000.0)
    assert "Objeto parámetro" in salida
    assert [e["evento"] for e in eventos(datos)] == ["medido", "silencio_corrupto", "aviso"]


def env_cli(tmp_path: Path) -> dict:
    return {"PATH": os.environ["PATH"], "HOME": str(tmp_path), "CLAUDE_PLUGIN_DATA": str(tmp_path / "datos")}


def argv(*args):
    return [sys.executable, "-m", "patron_oportuno", "silenciar", *args]


def correr(*args, cwd: Path, tmp_path: Path):
    return subprocess.run(argv(*args), capture_output=True, text=True, env=env_cli(tmp_path), cwd=cwd,
                          timeout=60, check=False)


def test_cli_salidas_exactas(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    datos = tmp_path / "datos"
    top = os.path.realpath(r)

    def paso(*args, raiz=r):
        p = correr(*args, "--raiz", str(raiz), cwd=r, tmp_path=tmp_path)
        return p.returncode, p.stdout, p.stderr

    assert paso("src/A.php", "--regla", OP) == (0, f"silenciado: src/A.php {OP}\n", "")
    assert paso("src/A.php", "--regla", OP) == (0, f"ya silenciado: src/A.php {OP}\n", "")
    assert paso("A.php", "--regla", "extract_method", raiz=r / "src") == (
        0, "silenciado: src/A.php extract_method\n", "")
    assert silencio.silenciados(datos, top) == {("src/A.php", OP), ("src/A.php", "extract_method")}
    assert paso("src/A.php", "--regla", OP, "--quitar") == (0, f"quitado: src/A.php {OP}\n", "")
    assert paso("src/A.php", "--regla", OP, "--quitar") == (0, f"no estaba silenciado: src/A.php {OP}\n", "")
    assert paso("src/borrado.php", "--regla", OP, "--quitar") == (
        0, f"no estaba silenciado: src/borrado.php {OP}\n", "")
    assert silencio.silenciados(datos, top) == {("src/A.php", "extract_method")}


def test_cli_silenciar_rechaza(hacer_repo, tmp_path: Path):
    r = hacer_repo({"src/A.php": CUATRO})
    fuera = tmp_path / "fuera.php"
    fuera.write_bytes(CUATRO)
    (r / "src/enlace.php").symlink_to(fuera)
    (r / "src/interno.php").symlink_to(r / "src/A.php")  # enlace a un archivo del mismo repo
    (r / "lib").symlink_to(r / "src")  # directorio enlazado dentro del repo
    sin_git = tmp_path / "sin_git"
    sin_git.mkdir()
    (sin_git / "A.php").write_bytes(CUATRO)
    for nombre in ("a\rb.php", "a\tb.php", "\x1b[31mA.php", "‮A.php"):
        (r / "src" / nombre).write_bytes(CUATRO)
    casos = [
        (("src/A.php", "--regla", "despacho", "--raiz", str(r)), r),
        ((str(fuera), "--regla", OP, "--raiz", str(r)), r),
        (("../fuera.php", "--regla", OP, "--raiz", str(r)), r),
        (("src/enlace.php", "--regla", OP, "--raiz", str(r)), r),
        (("src/interno.php", "--regla", OP, "--raiz", str(r)), r),
        (("src/interno.php", "--regla", OP, "--raiz", str(r), "--quitar"), r),
        (("lib/A.php", "--regla", OP, "--raiz", str(r)), r),
        (("src/no_existe.php", "--regla", OP, "--raiz", str(r)), r),
        (("A.php", "--regla", OP, "--raiz", str(sin_git)), sin_git),
        (("src/a\rb.php", "--regla", OP, "--raiz", str(r)), r),
        (("src/a\tb.php", "--regla", OP, "--raiz", str(r)), r),
        (("src/\x1b[31mA.php", "--regla", OP, "--raiz", str(r)), r),
        (("src/‮A.php", "--regla", OP, "--raiz", str(r)), r),
    ]
    for args, cwd in casos:
        p = correr(*args, cwd=cwd, tmp_path=tmp_path)
        assert p.returncode == 2, args
        salida = p.stdout + p.stderr
        assert not any(c in salida for c in "\r\t\x1b‮"), args
    assert silencio.silenciados(tmp_path / "datos", os.path.realpath(r)) == set()
    assert not (tmp_path / "datos" / "silencio").exists()


@pytest.mark.parametrize("enlazado", ["silencio", "candado"])
def test_cli_almacen_enlazado_sale_1_sin_tocar_el_destino(hacer_repo, tmp_path: Path, enlazado):
    r = hacer_repo({"src/A.php": CUATRO})
    datos = tmp_path / "datos"
    ajeno = tmp_path / "ajeno"
    ajeno.mkdir()
    (ajeno / "testigo").write_bytes(b"intacto")
    if enlazado == "silencio":
        datos.mkdir()
        (datos / "silencio").symlink_to(ajeno)
    else:
        candado = silencio.ruta_silencio(datos, os.path.realpath(r)).with_suffix(".lock")
        candado.parent.mkdir(parents=True)
        candado.symlink_to(ajeno / "testigo")
    p = correr("src/A.php", "--regla", OP, "--raiz", str(r), cwd=r, tmp_path=tmp_path)
    assert (p.returncode, p.stdout) == (1, "")
    assert contenido_de(ajeno) == {"testigo": b"intacto"}


def test_cli_escritores_concurrentes_no_pierden_pares(hacer_repo, tmp_path: Path):
    archivos = {f"src/A{i}.php": CUATRO for i in range(6)}
    r = hacer_repo(archivos)
    for ronda in range(3):
        regla = OP if ronda % 2 == 0 else "extract_method"
        procesos = [subprocess.Popen(argv(rel, "--regla", regla, "--raiz", str(r)), cwd=r, env=env_cli(tmp_path),
                                     stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL) for rel in archivos]
        assert [p.wait(timeout=60) for p in procesos] == [0] * len(archivos)
    assert silencio.silenciados(tmp_path / "datos", os.path.realpath(r)) == {
        (rel, regla) for rel in archivos for regla in (OP, "extract_method")}
    assert list(silencio.ruta_silencio(tmp_path / "datos", os.path.realpath(r)).parent.glob("*.tmp")) == []
```

Verificación: `.venv/bin/pytest -q tests/test_silencio.py tests/test_hook.py tests/test_hook_modos.py tests/test_resuelto.py tests/test_cli.py`

## Tarea 4 — Diagnóstico por modo

Archivos: `src/patron_oportuno/diagnostico.py`, `src/patron_oportuno/cli.py`, nuevo `tests/test_diagnostico_modos.py`.

1. `leer_eventos` (`diagnostico.py:39-71`): cada evento agrega `"modo"` (el valor si es `str` y está en `estado.MODOS`, si no `None`) y `"n"` (el valor si `type(n) is int and n >= 0`, si no `None`). `resumen` e `informe` no cambian.
2. `por_modo(eventos) -> dict[str, dict]`: solo modos con al menos un evento con ese modo, en el orden de `MODOS`; los eventos sin modo válido no cuentan; un `n` ausente o inválido cuenta 1. Por modo, en este orden de claves:
   - `medidos` = cantidad de `medido`;
   - `avisos_mostrados` = suma de `n` de `aviso` y `aviso_sombra` (en sombra: los que se habrían mostrado);
   - `recortados` = suma de `n` de `recortado`;
   - `avisos_totales` = `avisos_mostrados + recortados` (todo lo que el flanco dio por avisado y **no** estaba silenciado: son los avisos visibles o que lo habrían sido en sombra). Los silenciados se cuentan aparte en `silenciados` y **no** entran al denominador de las tasas: la salida de texto y la JSON lo dicen en la misma nota del proxy, porque silenciar falsos positivos mejora la tasa;
   - `silenciados` = suma de `n` de `silenciado`; `resueltos_silenciados` = suma de `n` de `resuelto_silenciado`;
   - `resueltos_tras_aviso` = suma de `n` de `resuelto`;
   - `mostrados_por_100` = `round(100 * avisos_mostrados / medidos, 1)` y `totales_por_100` = `round(100 * avisos_totales / medidos, 1)` (ambos `None` si `medidos == 0`);
   - `tasa_resueltos_tras_aviso` = `round(resueltos_tras_aviso / avisos_totales, 3)` (`None` si `avisos_totales == 0`).
3. `NOTA_PROXY = "resueltos_tras_aviso: la regla avisada dejó de cumplirse en una edición posterior; es un proxy de aceptación, no aceptación medida"`.
4. `informe_modos(datos, sesion, como_json) -> str`: JSON `{"modos": por_modo(...), "nota": NOTA_PROXY}`; texto `"sin eventos"` si no hay modos; si no, una línea por modo con las claves del punto 2 en ese orden como `clave=valor` separadas por tabulador, precedidas por el modo (`None` → `-`), y al final la línea `"nota: " + NOTA_PROXY`.
5. `cli.py`: `diagnostico --por-modo`; en `main_diagnostico` (`cli.py:76-82`), después de `--podar` y antes de `informe`, si `args.por_modo` imprime `informe_modos(datos, args.sesion, args.json)` y devuelve 0.

```python
# tests/test_diagnostico_modos.py
import json
import os
import subprocess
import sys
from pathlib import Path

from patron_oportuno import estado
from patron_oportuno.diagnostico import NOTA_PROXY, informe, leer_eventos, por_modo, resumen


def poblar(datos: Path):
    reg = estado.registrar
    for i in range(10):
        reg(datos, "s1", "medido", ahora=i, ruta="src/A.php", modo="avisar")
    reg(datos, "s1", "aviso", ahora=11, ruta="src/A.php", n=3, modo="avisar")
    reg(datos, "s1", "recortado", ahora=12, ruta="src/A.php", n=2, modo="avisar")
    reg(datos, "s1", "resuelto", ahora=13, ruta="src/A.php", n=2, modo="avisar")
    for i in range(4):
        reg(datos, "s2", "medido", ahora=i, ruta="src/B.php", modo="sombra")
    reg(datos, "s2", "aviso_sombra", ahora=21, ruta="src/B.php", n=1, modo="sombra")
    reg(datos, "s2", "silenciado", ahora=22, ruta="src/B.php", n=1, modo="sombra")
    reg(datos, "s2", "resuelto", ahora=23, ruta="src/B.php", n=1, modo="sombra")
    reg(datos, "s2", "resuelto_silenciado", ahora=24, ruta="src/B.php", n=1, modo="sombra")
    reg(datos, "s3", "aviso", ahora=30, ruta="src/C.php", n=5)


ESPERADO = {
    "avisar": {"medidos": 10, "avisos_mostrados": 3, "recortados": 2, "avisos_totales": 5, "silenciados": 0,
               "resueltos_silenciados": 0, "resueltos_tras_aviso": 2, "mostrados_por_100": 30.0,
               "totales_por_100": 50.0, "tasa_resueltos_tras_aviso": 0.4},
    "sombra": {"medidos": 4, "avisos_mostrados": 1, "recortados": 0, "avisos_totales": 1, "silenciados": 1,
               "resueltos_silenciados": 1, "resueltos_tras_aviso": 1, "mostrados_por_100": 25.0,
               "totales_por_100": 25.0, "tasa_resueltos_tras_aviso": 1.0},
}


def test_por_modo_cinco_avisos_tres_mostrados_dos_recortados(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    resultado = por_modo(leer_eventos(datos))
    assert resultado == ESPERADO
    assert list(resultado["avisar"]) == list(ESPERADO["avisar"])
    assert por_modo(leer_eventos(datos, "s2")) == {"sombra": ESPERADO["sombra"]}
    assert por_modo(leer_eventos(datos, "s3")) == {}
    assert por_modo([]) == {}


def test_leer_eventos_trae_modo_y_n(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    primero = leer_eventos(datos, "s1")[0]
    assert (primero["evento"], primero["modo"], primero["n"]) == ("medido", "avisar", None)
    assert [x["n"] for x in leer_eventos(datos, "s1") if x["evento"] == "aviso"] == [3]


def test_salidas_previas_sin_cambio(tmp_path: Path):
    datos = tmp_path / "datos"
    poblar(datos)
    assert resumen(leer_eventos(datos, "s3")) == [{"evento": "aviso", "motivo": None, "ruta": "src/C.php", "veces": 1}]
    assert json.loads(informe(datos, "s3", True)) == {
        "eventos": [{"evento": "aviso", "motivo": None, "ruta": "src/C.php", "veces": 1}]}


def test_campos_hostiles_y_divisiones_por_cero(tmp_path: Path):
    d = tmp_path / "datos" / "diagnostico"
    d.mkdir(parents=True)
    lineas = [
        json.dumps({"evento": "aviso", "modo": "avisar", "n": "x"}),
        json.dumps({"evento": "aviso", "modo": "avisar", "n": True}),
        json.dumps({"evento": "resuelto", "modo": "avisar", "n": -4}),
        json.dumps({"evento": "medido", "modo": "otro"}),
        json.dumps({"evento": "medido", "modo": ["sombra"]}),
        json.dumps({"evento": "medido", "modo": "sombra"}),
    ]
    (d / (estado.clave_sesion("s1") + ".jsonl")).write_text("\n".join(lineas) + "\n")
    assert por_modo(leer_eventos(tmp_path / "datos", "s1")) == {
        "avisar": {"medidos": 0, "avisos_mostrados": 2, "recortados": 0, "avisos_totales": 2, "silenciados": 0,
                   "resueltos_silenciados": 0, "resueltos_tras_aviso": 1, "mostrados_por_100": None,
                   "totales_por_100": None, "tasa_resueltos_tras_aviso": 0.5},
        "sombra": {"medidos": 1, "avisos_mostrados": 0, "recortados": 0, "avisos_totales": 0, "silenciados": 0,
                   "resueltos_silenciados": 0, "resueltos_tras_aviso": 0, "mostrados_por_100": 0.0,
                   "totales_por_100": 0.0, "tasa_resueltos_tras_aviso": None},
    }


def test_nota_dice_que_es_un_proxy():
    assert "proxy de aceptación" in NOTA_PROXY
    assert "no aceptación medida" in NOTA_PROXY


def cli(tmp_path: Path, *args):
    env = {"PATH": os.environ["PATH"], "HOME": str(tmp_path), "CLAUDE_PLUGIN_DATA": str(tmp_path / "datos")}
    return subprocess.run([sys.executable, "-m", "patron_oportuno", "diagnostico", *args],
                          capture_output=True, text=True, env=env, timeout=60, check=False)


def test_cli_por_modo(tmp_path: Path):
    poblar(tmp_path / "datos")
    p = cli(tmp_path, "--por-modo", "--json")
    assert p.returncode == 0
    assert json.loads(p.stdout) == {"modos": ESPERADO, "nota": NOTA_PROXY}
    p = cli(tmp_path, "--por-modo")
    assert p.stdout.splitlines() == [
        ("avisar\tmedidos=10\tavisos_mostrados=3\trecortados=2\tavisos_totales=5\tsilenciados=0"
         "\tresueltos_silenciados=0\tresueltos_tras_aviso=2\tmostrados_por_100=30.0\ttotales_por_100=50.0"
         "\ttasa_resueltos_tras_aviso=0.4"),
        ("sombra\tmedidos=4\tavisos_mostrados=1\trecortados=0\tavisos_totales=1\tsilenciados=1"
         "\tresueltos_silenciados=1\tresueltos_tras_aviso=1\tmostrados_por_100=25.0\ttotales_por_100=25.0"
         "\ttasa_resueltos_tras_aviso=1.0"),
        "nota: " + NOTA_PROXY,
    ]
    p = cli(tmp_path, "--por-modo", "--sesion", "s3")
    assert (p.returncode, p.stdout) == (0, "sin eventos\n")


def test_cli_por_modo_desde_el_hook_real(hacer_repo, tmp_path: Path):
    from ayudas import CINCO, CUATRO

    r = hacer_repo({"src/A.php": CUATRO})
    (r / "src/A.php").write_bytes(CINCO)
    env = {"PATH": os.environ["PATH"], "HOME": str(tmp_path), "CLAUDE_PLUGIN_DATA": str(tmp_path / "datos"),
           "PATRON_OPORTUNO_MODO": "sombra"}
    evento = json.dumps({"session_id": "s9", "hook_event_name": "PostToolUse", "tool_name": "Edit",
                         "tool_input": {"file_path": str(r / "src/A.php")}, "tool_response": {}})
    p = subprocess.run([sys.executable, "-m", "patron_oportuno", "hook", "--agente", "claude"], input=evento,
                       capture_output=True, text=True, env=env, timeout=60, check=False)
    assert (p.returncode, p.stdout) == (0, "")
    modos = json.loads(cli(tmp_path, "--por-modo", "--json").stdout)["modos"]
    assert modos["sombra"]["medidos"] == 1
    assert modos["sombra"]["avisos_totales"] == 1
    assert modos["sombra"]["totales_por_100"] == 100.0
```

Verificación: `.venv/bin/pytest -q tests/test_diagnostico_modos.py tests/test_diagnostico.py`

## Tarea final

- Cada verificación se registra con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-hook-modos <N|final> [--rojo] '<comando>'`.
- `.venv/bin/pytest -q` → todo en verde.
- `.venv/bin/ruff check src/patron_oportuno/estado.py src/patron_oportuno/hook.py src/patron_oportuno/flanco.py src/patron_oportuno/silencio.py src/patron_oportuno/diagnostico.py src/patron_oportuno/cli.py tests/test_hook.py tests/test_fusion_final.py tests/test_hook_modos.py tests/test_resuelto.py tests/test_silencio.py tests/test_diagnostico_modos.py` → sin errores.
- `red-team-fuzzer --base 3d92d22 .` y `universal-pattern-detector --with-semgrep --base 3d92d22 .` (una ruta por invocación).
- Criterios: `git diff 3d92d22 -- tests/test_flanco.py tests/test_diagnostico.py tests/test_estado.py plugin/hooks/hooks.json` vacío; `git diff 3d92d22 -- tests/test_fusion_final.py` solo cambia `aplicar_flanco` → `aplicar` en las cinco líneas citadas; la comprobación en rojo de la Tarea 2 quedó registrada.

## Fuera de alcance

- Seguir enlaces en la raíz del almacén (`CLAUDE_PLUGIN_DATA`/`dir_datos`) o en `--raiz`: los fija el usuario local (o Claude Code) y se aceptan tal cual; la política de no seguir enlaces rige desde `silencio/` hacia abajo y para el archivo bajo la raíz.

- Herramienta MCP `silenciar` (fase 5), silencio por símbolo o por firma, caducidad del silencio y su poda en `diagnostico --podar`.
- Re-avisar al quitar un silencio o al pasar de `sombra` a `avisar` en la misma sesión (el flanco ya lo dio por avisado; la clave del estado no incluye el modo).
- Contar como `resuelto` un símbolo borrado o renombrado sin herencia; distinguir "resuelto por el aviso" de "resuelto por casualidad" (lo estima la comparación sombra vs avisar).
- Cambios a `plugin/hooks/hooks.json`, a `reglas.py`, a los extractores, al corpus o al esquema del estado (`ESQUEMA` sigue en 1).
- Migrar líneas de diagnóstico viejas sin `modo` (no cuentan en `--por-modo`).

PLAN_LISTO
