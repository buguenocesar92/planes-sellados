# Plan sellado — Carril único `quitar-cuenta-muni`: Hermes solo conoce la cuenta personal de GitHub

- **Repo:** `hefesto-hermes` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-hermes-minimax-quitar-cuenta-muni` · **Rama:** `bugfix/minimax-quitar-cuenta-muni` · **Base:** `origin/main` (`6c659ce`).
- **Constructor:** MiniMax. **Revisión:** `ARQUITECTO_CADENA=codex,claude`.
- **Decisión del dueño (2026-11-14):** en la infraestructura de Hefesto no debe existir ningún token ni acceso de la cuenta municipal de GitHub. En `infra-contabo` ya se retiró (el wrapper `hermes-gh` solo acepta `personal` y sale 2 con otra cuenta, PR #45). Falta este repo.

## Diagnóstico

1. **Base elegida: `main`.** Es la rama por defecto del remoto (`gh repo view` → `main`); el repo no tiene `develop` remoto (ramas remotas: `main`, `feature/agy-chat-desplegar-ghp` y cinco `bugfix/*` ya fusionadas) y no hay PR abiertos (los 5 existentes están `MERGED`). Todo el código afectado (`agente/rol.md`, `scripts/chat-desplegar-hermes.sh`) existe en `main`. La rama `feature/agy-chat-desplegar-ghp` (checkout principal, no se toca) tiene un commit extra (`70c48fc`) que solo cambia el stub `GHP()` (`scripts/chat-desplegar-hermes.sh` ~l.257-265 en esa rama); no se solapa con las líneas de este plan, así que ambas ramas fusionan sin conflicto.
2. `agente/rol.md:31-33`: «`<cuenta>` es **obligatoriamente** `personal` (cuenta `buguenocesar92`) o `muni` (cuenta `muni-graneros`)». Instruye al agente a aceptar la cuenta municipal.
3. `agente/rol.md:49-53`: sección «Ejemplos por cuenta» con `hermes-gh muni prs plataforma-graneros` (línea 52), nombre de un repo municipal.
4. `scripts/chat-desplegar-hermes.sh:57` y `:58`: el esquema `ESTADO_ESQUEMA_REFERENCED` incluye `gh_muni_graneros_capturado` y `gh_lectura_muni_graneros_capturado`.
5. `scripts/chat-desplegar-hermes.sh:91`: `inicializar_estado` escribe `gh_muni_graneros_capturado=referenced` en cada estado nuevo.
6. `scripts/chat-desplegar-hermes.sh:481`: `hacer_paso_5` pide, cifra con sops y guarda `hermes_secretos.gh_lectura_muni_graneros` (PAT de solo lectura, owner `muni-graneros`). La línea 480 (la clave personal) se conserva. Efecto en cadena: `prompt_oculto` (l.201) marca `${variable}_capturado`; al quitar la def, esa clave deja de usarse.
7. `scripts/chat-desplegar-hermes.sh:360`: la pregunta del cuestionario dice «los tokens fine-grained de GitHub» (plural: implica los dos). Se pasa a singular y personal.
8. Búsqueda exhaustiva (`grep -rniE 'muni|graneros|github-graneros|gh_lectura|hermes-gh'`, sin `.git`, `.venv`, `.superpowers`): las únicas menciones municipales son las de los puntos 2-6 (6 líneas en 2 archivos). No hay nada en `bridge/`, `agente/*.py`, `pyproject.toml`, `README.md`, `requirements.lock`, `tests/*.py` ni `tests/chat-hermes.bats`. Los otros aciertos de `muni` son falsos positivos (`communicate` en `agente/claude.py` y `tests/test_agente_claude.py`); el patrón del candado usa `\bmuni\b` para no confundirlos. Ojo: la **ruta del worktree** contiene «muni» (`...-quitar-cuenta-muni`) y el archivo `.git` del worktree también; el candado trabaja con rutas relativas y omite `.git`.
9. Ningún test existente fija el comportamiento viejo: `tests/test_rol_md.py` exige `hermes-gh <cuenta> <verbo>` (l.57) y `hermes-gh personal prs` (l.115), ambos se conservan; no hay ni un solo test de `hacer_paso_5`, ni de las claves `gh_*_capturado` en `tests/chat-hermes.bats`.
10. Un `estado.env` ya existente en `/tmp/.../hermes-<id>/` puede traer líneas viejas `gh_muni_graneros_capturado=referenced`. Es inocuo: `helper_estado_set` solo valida la clave que se escribe, y `estado_get` lee por clave; nadie las vuelve a leer. No se migra.
11. **Fuera de este repo** (solo se informa): el archivo cifrado de `infra-contabo` puede conservar `hermes_secretos.gh_lectura_muni_graneros` y la plantilla del rol de Ansible su variable. Eso lo cubre el PR #45 de `infra-contabo`/su propio plan; este plan no toca ningún archivo de secretos real.
12. **Comprobado el 2026-11-14 en el worktree** (entorno: `uv venv --python 3.12 .venv` + `uv pip install -p .venv/bin/python -e '.[dev]' ruff`; `.venv/` está en `.gitignore`): `.venv/bin/python -m pytest -q` → **163 passed**; `bats tests/chat-hermes.bats` → **14 ok, 0 not ok**; `.venv/bin/ruff check .` → «All checks passed!»; `shellcheck -S warning scripts/chat-desplegar-hermes.sh` → rc 0 (sin `-S warning` hay avisos `info` preexistentes SC2012/SC2016: no se tocan); `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → 0 hallazgos.
13. **Rojos prototipados el 2026-11-14** (fuera del worktree): los dos tests bats de la Tarea 2 fallan hoy por el motivo esperado (`hacer_paso_5` registra 5 índices en vez de 4; `tipo_of_clave gh_muni_graneros_capturado` devuelve `referenced`) y pasan sobre una copia del script con el cambio aplicado. Los 4 tests de detección del candado (Tarea 3) pasan con `tmp_path`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una eliminación de datos (claves, ejemplos, una definición de secreto) y un test de barrido; no hay familias de objetos, ni tres casos concretos, ni acoplamiento que un patrón resuelva.

## Reglas para el constructor (valen para todas las tareas)

- TDD: primero el test (rojo con `bash $S/verificar.sh quitar-cuenta-muni <N> --rojo '<cmd>'`), después el cambio mínimo, después el verde con `bash $S/verificar.sh quitar-cuenta-muni <N> '<cmd>'`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Entorno (una vez, antes de la Tarea 1): `uv venv --python 3.12 .venv` y `uv pip install -p .venv/bin/python -e '.[dev]' ruff` (si `.venv` ya existe, no repetir). Los tests Python corren con `.venv/bin/python -m pytest`; no instales toolchains ni paquetes fuera de eso.
- Un commit local por tarea: `git commit --only -- <rutas>`. Mensaje en español con el porqué. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`. Sin `rebase`, `squash` ni `--amend`.
- No `push`, PR, merge. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md`), `~/.claude`, `~/.config-claude` ni el arnés de revisión. No abrir ni editar archivos de secretos reales, `.env`, llaves ni archivos sops; no conectarse a servicios reales.
- Los tests de este plan son el contrato: puedes pasarles el formateador y hacer los ajustes mínimos que exija `ruff`, pero **no cambiar, quitar ni debilitar casos ni aserciones**. Si algo parece equivocado, escribe `bloqueo.md` con la evidencia.
- Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/quitar-cuenta-muni/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.
- Identificadores en inglés cuando sean nuevos; comentarios, docstrings y mensajes en español (como el resto del repo).
- Un hook del entorno puede bloquear comandos de Bash compuestos largos o lecturas de ciertas rutas: parte los comandos y usa Read/Edit.

## Decisiones de diseño

- **Se eliminan las claves, no se «deshabilitan».** Dejar `gh_muni_graneros_capturado` en el esquema «por compatibilidad» mantendría la cuenta presente en el código; el punto 10 del Diagnóstico muestra que los estados viejos no se rompen sin ella.
- **La clave personal `gh_buguenocesar92_capturado` (l.57, 90) se conserva** aunque hoy nada la use: no es municipal y quitarla es otro cambio.
- **El candado es un test pytest de barrido** (el framework principal del repo), con una función que recibe la raíz para poder probarla sobre `tmp_path`. Excluye `docs/historico/` (hoy no existe: es el lugar acordado para documentos históricos), `.git`, `.venv`, `.superpowers` y cachés. Se excluye a sí mismo porque contiene los patrones.
- **El texto del rol no nombra la cuenta municipal ni siquiera para prohibirla:** el rol solo dice que la única cuenta es la personal. El rechazo de otras cuentas ya lo impone el wrapper (exit 2) en `infra-contabo`.
- El nombre del test candado y del README usan «municipal» (palabra completa), que el patrón (`\bmuni\b`, `graneros`, etc.) no confunde.

## Tarea 1

**El rol del agente solo conoce la cuenta personal.**

Archivos: `agente/rol.md`, `tests/test_rol_md.py`.

1. En `tests/test_rol_md.py` agrega `import re` junto a los demás imports (orden de ruff: `re` antes de `from pathlib import Path`; deja el resto como está) y al final del archivo este test, tal cual:

```python
def test_rol_solo_conoce_la_cuenta_personal() -> None:
    """El rol no nombra ninguna cuenta municipal: la única es la personal."""
    texto = ROL.read_text(encoding="utf-8")
    assert re.search(r"muni|graneros", texto, re.IGNORECASE) is None, (
        "el rol no debe mencionar la cuenta municipal ni sus repos"
    )
    assert "`personal`" in texto
    assert "`buguenocesar92`" in texto
    # El formato del wrapper no cambia: sigue recibiendo la cuenta.
    assert "hermes-gh <cuenta> <verbo>" in texto
```

Nota: aquí `muni` sin `\b` es seguro porque el rol no contiene «communicate»; hoy el rol solo tiene «muni» en las líneas 32 y 52 (comprobado).

2. En `agente/rol.md` reemplaza las líneas 31-33 (de «Donde `<cuenta>` es **obligatoriamente**…» hasta «…fija la cuenta; `<repo>` es solo el nombre. Verbos exactos (la regla de») por este texto, conservando el salto de línea y la frase que sigue («permisos no acepta ningún otro):»):

```
Donde `<cuenta>` es **obligatoriamente** `personal` (cuenta
`buguenocesar92`), la única cuenta de GitHub que existe para ti. El dueño
del repo lo fija la cuenta; `<repo>` es solo el nombre. Verbos exactos (la regla de
```

3. Reemplaza el encabezado «Ejemplos por cuenta:» (línea 49) por «Ejemplos:» y la línea 52 (`- \`hermes-gh muni prs plataforma-graneros\``) por `- \`hermes-gh personal runs hefesto-hermes\``. Conserva las líneas 51 y 53.

Comandos:

- Rojo: `bash $S/verificar.sh quitar-cuenta-muni 1 --rojo '.venv/bin/python -m pytest -q tests/test_rol_md.py'` → falla `test_rol_solo_conoce_la_cuenta_personal` por la mención de `muni`.
- Verde: `bash $S/verificar.sh quitar-cuenta-muni 1 '.venv/bin/python -m pytest -q tests/test_rol_md.py && .venv/bin/ruff check tests/test_rol_md.py'` → al menos 12 passed (los 11 previos de ese archivo, contando los 4 parametrizados, más el nuevo; mínimo, no exacto) y ruff limpio.

Criterios: `agente/rol.md` no contiene «muni» ni «graneros» (sin distinguir mayúsculas); los demás tests de `tests/test_rol_md.py` siguen verdes sin tocarlos; commit `fix(rol): Hermes solo conoce la cuenta personal de GitHub` con `git commit --only -- agente/rol.md tests/test_rol_md.py`.

## Tarea 2

**Los scripts de despliegue ya no piden, validan ni copian la clave municipal.**

Archivos: `scripts/chat-desplegar-hermes.sh`, `tests/chat-hermes.bats`.

1. Agrega al **final** de `tests/chat-hermes.bats` (después del test 12, dejando una línea en blanco) estos dos tests, tal cual:

```bash
# 13) hacer_paso_5 solo pide los valores de la cuenta personal.
@test "hacer_paso_5: solo pide los valores de la cuenta personal" {
  helper_estado_set ultimo_completado 4
  export LOG_INDICES="$BATS_TEST_TMPDIR/indices.log"
  : > "$LOG_INDICES"
  run bash -c '
    source "$1"
    secreto_presente() { printf "%s\n" "$2" >> "$LOG_INDICES"; return 0; }
    hacer_paso_5
  ' bash "$RAIZ_CHAT/scripts/chat-desplegar-hermes.sh"
  [ "$status" -eq 0 ]
  [ "$(wc -l < "$LOG_INDICES")" -eq 4 ]
  grep -qF 'gh_lectura_buguenocesar92' "$LOG_INDICES"
  run grep -ciE 'muni|graneros' "$LOG_INDICES"
  [ "$output" = "0" ]
}

# 14) Las claves de la cuenta municipal ya no existen en el esquema ni en el estado.
@test "esquema: las claves municipales ya no existen" {
  [ -z "$(tipo_of_clave gh_muni_graneros_capturado)" ]
  [ -z "$(tipo_of_clave gh_lectura_muni_graneros_capturado)" ]
  run helper_estado_set gh_muni_graneros_capturado referenced
  [ "$status" -eq 2 ]
  run grep -ciE 'muni|graneros' "$ESTADO_ENV"
  [ "$output" = "0" ]
}
```

(En el test 13, `secreto_presente` devuelve 0, así que cada clave se «salta» sin pedir nada ni llamar a sops: el log recoge los cuatro índices que el paso evalúa — discord, telegram, minimax y `gh_lectura_buguenocesar92`.)

2. En `scripts/chat-desplegar-hermes.sh`:
   - Línea 57: `  gh_buguenocesar92_capturado gh_muni_graneros_capturado` → `  gh_buguenocesar92_capturado`.
   - Línea 58: `  gh_lectura_buguenocesar92_capturado gh_lectura_muni_graneros_capturado` → `  gh_lectura_buguenocesar92_capturado`.
   - Línea 91: borra `    printf 'gh_muni_graneros_capturado=referenced\n'`.
   - Línea 360: la pregunta pasa a `"¿Tienes el token fine-grained de GitHub (cuenta personal) listo?"`.
   - Línea 481: borra `    "gh_lectura_muni_graneros|GitHub fine-grained PAT de solo lectura, owner muni-graneros."`. La línea 480 (personal) se queda como está y pasa a ser la última del arreglo `defs`.

Comandos:

- Rojo: `bash $S/verificar.sh quitar-cuenta-muni 2 --rojo 'bats tests/chat-hermes.bats'` → fallan los tests 13 y 14 (en el 13 por `wc -l` = 5 ≠ 4; en el 14 por `tipo_of_clave` ≠ vacío), los otros 14 pasan.
- Verde: `bash $S/verificar.sh quitar-cuenta-muni 2 'bats tests/chat-hermes.bats && shellcheck -S warning scripts/chat-desplegar-hermes.sh'` → 16 ok, 0 not ok, shellcheck rc 0.

Criterios: el script no contiene «muni» ni «graneros»; los 14 tests bats previos siguen verdes sin tocarlos; commit `fix(despliegue): el chat de despliegue ya no maneja la clave de la cuenta municipal` con `git commit --only -- scripts/chat-desplegar-hermes.sh tests/chat-hermes.bats`.

## Tarea 3

**Test-candado y documentación al día.**

Archivos: `tests/test_sin_cuenta_municipal.py` (nuevo), `README.md`.

1. Crea `tests/test_sin_cuenta_municipal.py` con este contenido exacto:

```python
"""Candado: en Hefesto no debe existir ninguna referencia a la cuenta municipal.

Decisión del dueño (2026-11-14): ni tokens ni acceso de la cuenta municipal de
GitHub en la infraestructura de Hefesto. Este test falla si reaparece cualquier
mención en código, prompts, scripts, tests o docs vivos. Los documentos
históricos van en ``docs/historico/`` y quedan fuera del barrido.
"""

from __future__ import annotations

import re
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
ESTE_ARCHIVO = Path(__file__).resolve()

PATRON = re.compile(
    "|".join(
        [
            r"muni[-_ ]?graneros",
            r"gh_lectura_muni",
            r"github-graneros",
            r"graneros",
            r"\bmuni\b",
        ]
    ),
    re.IGNORECASE,
)
DIRS_OMITIDOS = {
    ".git",
    ".venv",
    "venv",
    ".superpowers",
    "__pycache__",
    ".pytest_cache",
    ".ruff_cache",
    "node_modules",
    "historico",
}


def buscar_menciones(raiz: Path, omitir: Path | None = None) -> list[str]:
    """Devuelve ``ruta:linea`` de cada mención municipal bajo ``raiz``."""
    hallazgos: list[str] = []
    for ruta in sorted(raiz.rglob("*")):
        partes = ruta.relative_to(raiz).parts
        if any(p in DIRS_OMITIDOS or p.endswith(".egg-info") for p in partes):
            continue
        if not ruta.is_file() or ruta.resolve() == omitir:
            continue
        try:
            texto = ruta.read_text(encoding="utf-8")
        except (UnicodeDecodeError, OSError):
            continue
        for n, linea in enumerate(texto.splitlines(), start=1):
            if PATRON.search(linea):
                hallazgos.append(f"{'/'.join(partes)}:{n}")
    return hallazgos


def test_el_repo_no_menciona_la_cuenta_municipal() -> None:
    assert buscar_menciones(ROOT, omitir=ESTE_ARCHIVO) == []


def test_el_candado_detecta_una_mencion(tmp_path: Path) -> None:
    (tmp_path / "agente").mkdir()
    (tmp_path / "agente" / "rol.md").write_text(
        "uso\n- `hermes-gh muni prs algo`\n", encoding="utf-8"
    )
    assert buscar_menciones(tmp_path) == ["agente/rol.md:2"]


def test_el_candado_detecta_la_clave_de_secreto(tmp_path: Path) -> None:
    (tmp_path / "x.sh").write_text('k="gh_lectura_muni_graneros"\n', encoding="utf-8")
    assert buscar_menciones(tmp_path) == ["x.sh:1"]


def test_el_candado_no_confunde_palabras_comunes(tmp_path: Path) -> None:
    (tmp_path / "a.py").write_text("proc.communicate()\n# comunidad\n", encoding="utf-8")
    assert buscar_menciones(tmp_path) == []


def test_el_candado_omite_historicos_y_directorios_de_entorno(tmp_path: Path) -> None:
    for d in ("docs/historico", ".venv", ".git"):
        (tmp_path / d).mkdir(parents=True)
        (tmp_path / d / "nota.md").write_text("muni-graneros\n", encoding="utf-8")
    assert buscar_menciones(tmp_path) == []


def test_el_readme_documenta_la_cuenta_unica() -> None:
    texto = (ROOT / "README.md").read_text(encoding="utf-8")
    assert "buguenocesar92" in texto
    assert "cuenta municipal" in texto
```

(Los cuatro tests con `tmp_path` y la función se probaron el 2026-11-14 con este código exacto: pasan. El del README y el del repo dependen de las Tareas 1-2 y de este README.)

2. En `README.md` (hoy una sola línea, sin saltos finales extra) agrega, al final y tras una línea en blanco, este párrafo:

```
Cuenta de GitHub: Hermes solo conoce la cuenta personal (`buguenocesar92`). Por decisión del dueño (2026-11-14) no existe ningún token ni acceso de la cuenta municipal en esta infraestructura; `tests/test_sin_cuenta_municipal.py` falla si reaparece cualquier referencia. Los documentos históricos que la mencionen van en `docs/historico/`.
```

Comandos:

- Rojo (antes del README; el barrido del repo ya pasa gracias a las Tareas 1-2): `bash $S/verificar.sh quitar-cuenta-muni 3 --rojo '.venv/bin/python -m pytest -q tests/test_sin_cuenta_municipal.py'` → falla solo `test_el_readme_documenta_la_cuenta_unica`.
- Rojo del candado (el barrido detecta una mención real): `bash $S/verificar.sh quitar-cuenta-muni 3 --rojo 'printf "x muni-graneros\n" > nota-prueba.md; .venv/bin/python -m pytest -q tests/test_sin_cuenta_municipal.py -k el_repo_no_menciona; rc=$?; rm -f nota-prueba.md; exit $rc'` → falla con `nota-prueba.md:1`, y el archivo queda borrado (comprueba con `git status --short` que no quedó).
- Verde: `bash $S/verificar.sh quitar-cuenta-muni 3 '.venv/bin/python -m pytest -q tests/test_sin_cuenta_municipal.py && .venv/bin/ruff check tests/test_sin_cuenta_municipal.py'` → al menos 6 passed y ruff limpio.

Criterios: el barrido del repo devuelve lista vacía; no queda `nota-prueba.md`; commit `test: candado contra cualquier referencia a la cuenta municipal` con `git commit --only -- tests/test_sin_cuenta_municipal.py README.md`.

## Verificación final (antes de `revisar`)

```
bash $S/verificar.sh quitar-cuenta-muni final '.venv/bin/python -m pytest -q && bats tests/chat-hermes.bats && .venv/bin/ruff check . && shellcheck -S warning scripts/chat-desplegar-hermes.sh && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Esperado: pytest al menos 170 passed (163 base + 1 + 6, mínimo), bats 16 ok, ruff «All checks passed!», shellcheck rc 0, ambos escáneres 0 hallazgos ALTO. Después, y fuera del comando anterior: `git status --short` vacío (salvo `.venv/` ignorado) y `git log --oneline origin/main..HEAD` con los 3 commits de las tareas.

## Fuera de alcance

- Cualquier archivo de `infra-contabo` (cifrado de secretos, plantilla Ansible del rol, wrapper `hermes-gh`): ya tratado en su PR #45; este plan no toca archivos de secretos reales.
- Migrar o limpiar archivos `estado.env` ya existentes (inocuos, punto 10).
- Quitar `gh_buguenocesar92_capturado` o cambiar el resto del flujo de despliegue; el stub `GHP()` y el commit `70c48fc` de la rama `feature/agy-chat-desplegar-ghp`.
- `push`, PR, merge y despliegue.

PLAN_LISTO
