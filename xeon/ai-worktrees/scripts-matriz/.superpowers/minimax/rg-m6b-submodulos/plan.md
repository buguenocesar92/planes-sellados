# Plan rg-m6b: endurecer el entorno git de los detectores (descarga diferida y versión mínima)

## Reglas generales
- Directorio: `/home/cesar/Dev/worktrees/rg-m6` (rama `feature/rg-m6`, base = HEAD al sellar, tras el frente rg-m6-detectores-seguridad).
- No push, no merge. Prohibido `--force`, `reset --hard`, `stash`, `checkout --`, `restore`, `commit --amend`.
- Un commit por tarea: `git commit --only -m "..." -- <rutas>`. Mensajes en español, sin atribución a IA.
- Solo se tocan `universal-pattern-detector`, `pattern-detector.py` y `tests/test_detectores_seguridad.py`.
- Suite: `python3 -m unittest discover -s tests -p 'test_*.py'` (sin `-t .`). Baseline: 229 OK (skipped=1).
- Evidencia: `.superpowers/minimax/rg-m6b-submodulos/verificacion.txt`, toda verificación con `2>&1 | tee -a` a ese archivo.

## Diagnóstico (reproducido por el arquitecto)
- El frente anterior neutraliza `core.fsmonitor` y `filter.<x>.*` leyendo la config del repo raíz (`_entorno_git`, ambos detectores). Pero `git diff <base>` también revisa los **submódulos**, y lee los filtros de `.git/modules/<x>/config` + `.git/modules/<x>/info/attributes`, que `_entorno_git` no enumera.
- Repro: repo con submódulo `sub`, `filter.malo.clean = "touch PWNED; cat"` en `.git/modules/sub/config`, `*.py filter=malo` en `.git/modules/sub/info/attributes` y `sub/s.py` modificado.
  - `universal-pattern-detector --json --base HEAD <repo>` → **ejecuta** el filtro (marcador creado).
  - `--todo` (ls-files) y el secundario (ls-files) → no ejecutan.
  - `git diff ... --ignore-submodules=all` con el entorno del detector → no ejecuta.
- El diff de `seleccionar()` en `universal-pattern-detector` (`_git(repo, "diff", "--no-ext-diff", "--no-textconv", "-z", "--name-only", ...)`) es la única llamada vulnerable. Los detectores no analizan el contenido de submódulos (son gitlinks; `is_file()` los descarta), así que ignorarlos en el diff no cambia ningún hallazgo.
- Endurecimiento adicional (sin repro, defensa en profundidad):
  - `GIT_NO_LAZY_FETCH=1`: evita que git contacte remotos "promisor" del repo analizado (red y `core.sshCommand` de terceros) al leer objetos faltantes.
  - `GIT_CONFIG_COUNT` solo existe desde git 2.31: con un git anterior la neutralización se ignoraría en silencio. Fallar cerrado.

## Tarea 1: sin descarga diferida y git >= 2.31 obligatorio (el bypass por submódulos ya se cerró en la ronda 2 de rg-m6-detectores-seguridad)

### 1.1 Tests (primero). Añadir a `tests/test_detectores_seguridad.py`, antes de `if __name__ == "__main__":`

```python
class TestEntornoGitEndurecido(unittest.TestCase):
    """GIT_NO_LAZY_FETCH en ambos y versión mínima de git (GIT_CONFIG_COUNT existe desde 2.31)."""

    @classmethod
    def setUpClass(cls):
        cls.pri = cargar_modulo(PRINCIPAL, "upd_endurecido_bajo_prueba")
        cls.sec = cargar_modulo(SECUNDARIO, "pd_endurecido_bajo_prueba")

    def test_sin_descarga_diferida_en_ambos(self):
        for modulo in (self.pri, self.sec):
            with self.subTest(modulo=modulo.__name__):
                self.assertEqual(modulo._entorno_git(Path(tempfile.gettempdir()))["GIT_NO_LAZY_FETCH"], "1")

    def test_version_minima_de_git(self):
        for modulo in (self.pri, self.sec):
            with self.subTest(modulo=modulo.__name__):
                self.assertTrue(modulo._git_soporta_config_por_entorno("git version 2.31.0"))
                self.assertTrue(modulo._git_soporta_config_por_entorno("git version 2.43.0"))
                self.assertTrue(modulo._git_soporta_config_por_entorno("git version 3.0.1.windows.1"))
                self.assertFalse(modulo._git_soporta_config_por_entorno("git version 2.30.9"))
                self.assertFalse(modulo._git_soporta_config_por_entorno("basura"))
```

**Rojo esperado:** `KeyError: 'GIT_NO_LAZY_FETCH'` y `AttributeError: _git_soporta_config_por_entorno`.

### 1.2 Cambios (idénticos en ambos detectores salvo donde se indica)

1. En `_entorno_git` (ambos), en el `dict(os.environ, GIT_OPTIONAL_LOCKS="0", LC_ALL="C")` que arma `base`, añadir `GIT_NO_LAZY_FETCH="1"`.

2. Añadir junto a `_entorno_git` (ambos, mismo código):
```python
def _git_soporta_config_por_entorno(version: str) -> bool:
    """True si la salida de `git --version` es >= 2.31 (desde ahí existe GIT_CONFIG_COUNT).

    Con un git anterior la neutralización de core.fsmonitor/filtros se ignoraría EN SILENCIO:
    el detector debe negarse a correr git sobre un repo ajeno.
    """
    m = re.match(r"git version (\d+)\.(\d+)", version.strip())
    return bool(m) and (int(m.group(1)), int(m.group(2))) >= (2, 31)
```
   (En el secundario, sin anotaciones de tipo si el archivo no las usa en funciones vecinas.)

3. Principal: en `raiz_git` (la primera llamada a git del flujo), antes de invocar git, comprobar una sola vez la versión:
```python
_GIT_VERIFICADO: list[bool] = []


def _verificar_version_git() -> None:
    if _GIT_VERIFICADO:
        return
    try:
        salida = subprocess.run(["git", "--version"], capture_output=True, text=True).stdout
    except OSError:
        return  # sin git: el flujo existente ya lo trata
    if not _git_soporta_config_por_entorno(salida):
        raise ErrorUso(f"git demasiado antiguo para analizar repos ajenos con seguridad "
                       f"(se necesita >= 2.31 por GIT_CONFIG_COUNT): {salida.strip()}")
    _GIT_VERIFICADO.append(True)
```
   y llamar `_verificar_version_git()` al inicio de `raiz_git`.
   Secundario: lo mismo al inicio de `_archivos_git` (con `ErrorUso`, que ya existe y sale con 2).


### 1.3 Verificación
```
python3 -m unittest discover -s tests -p 'test_detectores_seguridad.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m6b-submodulos/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m6b-submodulos/verificacion.txt
git status --short -- api-exports
```
Esperado: la suite previa + 2 tests, `OK (skipped=1)`. `api-exports` limpio.

**Criterios:** `GIT_NO_LAZY_FETCH=1` en el entorno de ambos; versión < 2.31 rechazada por la función; ningún test existente modificado.

**Commit:** `git commit --only -m "security(detectores): sin descarga diferida de remotos y git >= 2.31 obligatorio" -- universal-pattern-detector pattern-detector.py tests/test_detectores_seguridad.py`

## Tarea 2: verificación final (sin cambios de código)
1. Suite completa (235 OK, skipped=1).
2. Paridad: `python3 /tmp/claude-1000/-home-cesar-Dev/b0a2bccf-f527-4925-aeae-872287e06bb5/scratchpad/paridad-rg-m6/cmp2.py` sobre los mismos 18 repos que en la Tarea 9 del frente anterior (ver `.superpowers/minimax/rg-m6-detectores-seguridad/plan.md`), apuntando a este worktree: 0 discrepancias.
3. `red-team-fuzzer .` y `./universal-pattern-detector --with-semgrep --base <HEAD al sellar> .` con su exit code.
4. `git status --short` (solo `.superpowers/`) y `git log --oneline -2`.
Todo con `tee -a` a `verificacion.txt`. Sin commit.

## Fuera de alcance
- `core.sshCommand`, `core.gitProxy`, `credential.helper`, `core.hooksPath`, `core.pager`: los comandos que usan los detectores (`rev-parse`, `ls-files`, `diff --name-only`) no contactan remotos (con `GIT_NO_LAZY_FETCH=1`) ni ejecutan hooks ni pager.
- Analizar el contenido de los submódulos.
- `extract-refactoring-guru.py`, `audit-ecosistema-patrones.py` y sus tests.

PLAN_LISTO
