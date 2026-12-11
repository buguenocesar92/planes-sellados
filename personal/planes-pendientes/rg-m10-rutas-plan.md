# Plan TDD rg-m10-rutas: tres hallazgos de la revisión independiente de M9

## Reglas generales

- Trabajar en el worktree `/home/cesar/Dev/worktrees/rg-m10`, rama `feature/rg-m10`. Se crea desde `feature/rg-m9` después de integrar M9, y el `HEAD` inicial debe incluir los commits de M9.
- Antes de empezar: `git rev-parse HEAD` y anotar el resultado como `<HEAD_INICIAL>`. Se usa en la tarea final.
- Antes de empezar: `mkdir -p .superpowers/minimax/rg-m10-rutas`.
- Prohibido: push, merge, stash, `reset --hard` y `checkout --`.
- Un commit por tarea, en español y sin atribución a IA: `git commit --only -m "..." -- <rutas exactas>`.
- Tras cada tarea, `git status --short -- api-exports` debe salir vacío.
- Suite completa: `python3 -m unittest discover -s tests -p 'test_*.py'`.
- Los tests nuevos van en `tests/test_detectores_fallos_silenciosos.py`. Usan sus helpers: `BaseRepoTemporal`, `cargar_modulo`, `PRINCIPAL`, `SECUNDARIO`, `escribir_ejecutable`, `es_root`, `SEMGREP_FALSO`.
- Cada cambio en un detector se replica EXACTO en el otro (`universal-pattern-detector` y `pattern-detector.py`). Los comentarios dicen "MISMO código en ambos detectores".
- Cada verificación se guarda con `2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt`.
- Orden TDD en cada tarea: escribir el test, ver el rojo, aplicar el cambio, ver el verde, correr la suite, commit.

## Diagnóstico

**Hallazgo 1 (MEDIO), rutas relativas de semgrep resueltas contra el cwd del proceso**
- `universal-pattern-detector`, `analizar_semgrep` (línea 1679), bucle de resultados (~1711-1718): `p = Path(r.get("path", ""))` seguido de `"archivo": str(p.resolve())`.
- Semgrep corre con `cwd=str(raiz)` (~1699), así que sus rutas relativas son relativas a `raiz`.
- `Path.resolve()` las resuelve contra el cwd del detector. Si el cwd no es la raíz, el archivo queda mal ubicado y el `relative_to(raiz)` de la línea 1805 falla.
- El helper `_ruta_semgrep(ruta, raiz)` (línea 1639) ya existe y se usa en `_fallos_semgrep` (líneas 1665 y 1675). Falta usarlo aquí.
- Solo existe en `universal-pattern-detector`. `pattern-detector.py` no tiene semgrep.

**Hallazgo 2 (MEDIO), `_dirs_ilegibles_git` no decodifica rutas citadas por git**
- `universal-pattern-detector:970-976` y `pattern-detector.py:898-905`: `RE_DIR_ILEGIBLE_GIT` (`'(.+)'`) más `m.group(1).rstrip("/")`.
- Con `core.quotepath=true` (el valor por defecto), git cita los bytes no ASCII en el stderr. Quedan como `"caf\303\251/"`, con comillas dobles incluidas. Entonces `rstrip("/")` no quita nada, porque la comilla de cierre va al final.
- El resultado en `no_analizados` es una ruta inexistente y rota.
- `CONFIG_GIT_FIJA` está en `universal-pattern-detector:988` y en `pattern-detector.py:1274`: `(("core.fsmonitor","false"),("protocol.allow","never"))`. Se aplica con `_con_config_git` a todo `_git` (línea 1044).
- Otras salidas de git que parsean los detectores:
  - Todas usan `-z`, que nunca cita: `ls-files -z` (1153, 1163, y 1358 en `pattern-detector.py`), `diff ... -z --name-only` (1162) y `config -z --get-regexp` (1023 y 1309).
  - Las demás son `rev-parse --show-toplevel`, `rev-parse --git-path`, `merge-base` y `--version`, que no citan nunca.
  - Por eso `core.quotepath=off` no cambia ninguna de ellas. Solo afecta al stderr de los warnings, que es lo que se quiere.
  - Con `quotepath=off` git sigue citando los caracteres de control, las comillas y los backslashes. De ahí el decodificador robusto.
- Hay un test de igualdad de `CONFIG_GIT_FIJA` entre detectores en `tests/test_detectores_seguridad.py`. Hacer `grep -n CONFIG_GIT_FIJA tests/*.py` por si algún test compara la tupla contra un literal o cuenta pares de `GIT_CONFIG_COUNT`. Si lo hay, ajustarlo en esta misma tarea y commitearlo junto.

**Hallazgo 3 (BAJO), `_no_analizado` no deduplica la ruta relativa y la absoluta**
- `universal-pattern-detector:947-955` y `pattern-detector.py:875-883`: `clave = str(ruta)` sin normalizar.
- La misma ruta dada como relativa y como absoluta produce dos entradas.
- Los tests existentes usan rutas absolutas (`/r/a.py`). `os.path.abspath` las deja igual, así que no cambian.

## Tarea 1: rutas relativas de resultados semgrep contra la raíz analizada

### Test

Primero, ampliar `SEMGREP_FALSO`. Antes del `print(json.dumps(...))` final, añadir:

```python
resultados = []
if os.environ.get("FALSO_SEMGREP_RESULTADO_RELATIVO"):
    resultados.append({"check_id": "r.py-eval-exec", "path": os.environ["FALSO_SEMGREP_RESULTADO_RELATIVO"],
                       "start": {"line": 1, "col": 1, "offset": 0}, "end": {"line": 1, "col": 5, "offset": 4},
                       "extra": {"severity": "ERROR", "message": "eval peligroso"}})
```

En el `print` final, cambiar `"results": []` por `"results": resultados`.

Después, añadir el método a `TestSemgrepNoAnalizadoSeDeclara`:

```python
    def test_ruta_relativa_de_un_resultado_se_resuelve_contra_la_raiz_analizada(self):
        # `correr` ejecuta el detector con cwd=REPO, distinto de la raíz analizada (self.base).
        self.escribir("app/ok.py", "x = 1\n")
        self.env["FALSO_SEMGREP_RESULTADO_RELATIVO"] = "app/ok.py"
        self.assertNotEqual(Path.cwd().resolve(), self.base.resolve())
        data, _ = self._correr()
        sg = [i for i in data["items"] if i.get("tipo") == "SEMGREP"]
        self.assertEqual([i["archivo"] for i in sg], ["app/ok.py"], data["items"])
```

Si los hallazgos SEMGREP no aparecen en `data["items"]`, ver cómo los serializa `_item_json` y la clave real del JSON. Ajustar solo la selección del test, no la aserción: la ruta debe quedar `app/ok.py` relativa a la raíz.

### Rojo esperado

`archivo` sale como la ruta absoluta `<REPO>/app/ok.py`. `Path.resolve()` la resolvió contra el cwd (`REPO`), y `relative_to(raiz)` en la línea 1805 lanzó `ValueError`, que el código ignora (`pass`).

### Cambio exacto

En `universal-pattern-detector`, bucle de `data.get("results", [])`:

```python
            p = _ruta_semgrep(str(r.get("path", "")), raiz)
```

El resto queda igual (`str(p.resolve())`). Una `path` vacía daría `raiz`, igual que antes daba el cwd. No es un caso real.

### Verificación

```
python3 -m unittest tests.test_detectores_fallos_silenciosos.TestSemgrepNoAnalizadoSeDeclara -v 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt
git status --short -- api-exports
```

El último comando debe salir vacío.

### Commit

`git commit --only -m "universal: las rutas relativas de los resultados de semgrep se resuelven contra la raíz analizada" -- universal-pattern-detector tests/test_detectores_fallos_silenciosos.py`

## Tarea 2: rutas citadas por git en directorios ilegibles

### Tests

En `TestParidadDirectoriosIlegibles`:

```python
    def test_rutas_citadas_por_git_se_decodifican_en_ambos(self):
        stderr = ("warning: could not open directory '\"caf\\303\\251/\"': Permission denied\n"
                  "warning: could not open directory '\"a\\\"b\\\\c\\tz/\"': Permission denied\n"
                  "warning: could not open directory 'sin citar/': Permission denied\n")
        for m in (self.pri, self.sec):
            with self.subTest(modulo=m.__name__):
                self.assertEqual(m._dirs_ilegibles_git(stderr),
                                 [("café", "directorio ilegible: EACCES"),
                                  ('a"b\\c\tz', "directorio ilegible: EACCES"),
                                  ("sin citar", "directorio ilegible: EACCES")])

    def test_config_git_fija_desactiva_quotepath_en_ambos(self):
        self.assertIn(("core.quotepath", "off"), self.pri.CONFIG_GIT_FIJA)
        self.assertEqual(self.pri.CONFIG_GIT_FIJA, self.sec.CONFIG_GIT_FIJA)
```

En `TestDirectoriosIlegibles` (se salta solo si es root, y tiene `_cerrar` y `_casos`):

```python
    def test_git_directorio_no_rastreado_ilegible_con_acentos_se_declara_decodificado(self):
        self.iniciar_git()
        self.commit()
        self.escribir("café/y.py", PY_SEIS_PARAMETROS)
        self._cerrar("café")
        casos = list(self._casos("--todo"))
        casos.append(("principal diff", self.principal("--base", "HEAD", str(self.base))))
        for detector, (data, _) in casos:
            with self.subTest(detector=detector):
                rutas = [x["archivo"] for x in data["no_analizados"]]
                self.assertTrue(any(r.endswith("café") for r in rutas), rutas)
                self.assertFalse(any("\\303" in r or '"' in r for r in rutas), rutas)
```

### Rojo esperado

- El test unitario falla porque devuelve `'"caf\\303\\251/"'` sin decodificar.
- El test de config falla por la falta de la tupla.
- El test CLI falla porque `no_analizados` trae `…/"caf\303\251/"` en lugar de `…/café`.
- Si un test del tipo "entorno de git" cuenta los pares de config, el cambio lo rompe. Se arregla en esta misma tarea.

### Cambio exacto (en AMBOS detectores)

1. `CONFIG_GIT_FIJA = (("core.fsmonitor", "false"), ("protocol.allow", "never"), ("core.quotepath", "off"))`. Añadir al comentario superior: "quotepath=off: el stderr de git trae los nombres no ASCII en claro. Todas las salidas parseadas usan -z".
2. Junto a `RE_DIR_ILEGIBLE_GIT`, añadir:

```python
_ESC_C_GIT = {"a": 7, "b": 8, "f": 12, "n": 10, "r": 13, "t": 9, "v": 11, '"': 34, "\\": 92}
RE_ESC_C_GIT = re.compile(rb'\\([0-7]{3}|["\\abfnrtv])')


def _desescapar_ruta_git(ruta: str) -> str:
    """Quita las comillas envolventes de una ruta citada por git y decodifica los escapes C
    (octales y \\n, \\t, \\", \\\\). Una ruta sin comillas no se toca."""
    if len(ruta) < 2 or ruta[0] != '"' or ruta[-1] != '"':
        return ruta
    def _byte(m):
        e = m.group(1).decode()
        return bytes([int(e, 8) if e.isdigit() else _ESC_C_GIT[e]])
    return os.fsdecode(RE_ESC_C_GIT.sub(_byte, os.fsencode(ruta[1:-1])))
```

3. En `_dirs_ilegibles_git`, cambiar la línea del `append`:

```python
            salida.append((_desescapar_ruta_git(m.group(1)).rstrip("/"), _motivo_dir_ilegible(m.group(2))))
```

El orden importa: primero se desescapa y después se hace `rstrip("/")`, porque la comilla de cierre va tras la barra.

Antes de dar el rojo por válido, confirmar el formato real. En un repo temporal, con `core.quotepath=true`, provocar el warning de un directorio `café` ilegible y mirar el stderr de `git ls-files --others`. Debe ser `'"caf\303\251/"'`.

### Verificación

```
python3 -m unittest tests.test_detectores_fallos_silenciosos tests.test_detectores_seguridad -v 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt
git status --short -- api-exports
```

El último comando debe salir vacío.

### Commit

`git commit --only -m "detectores: git sin quotepath y decodificación de rutas citadas en directorios ilegibles" -- universal-pattern-detector pattern-detector.py tests/test_detectores_fallos_silenciosos.py` (más `tests/test_detectores_seguridad.py` si hubo que ajustarlo).

## Tarea 3: deduplicar `_no_analizado` por ruta normalizada

### Test

En `TestAyudantesSemgrepYParidad`:

```python
    def test_no_analizado_deduplica_ruta_relativa_y_absoluta_en_ambos(self):
        import tempfile
        with tempfile.TemporaryDirectory() as t:
            d = Path(t).resolve()
            cwd = os.getcwd()
            self.addCleanup(os.chdir, cwd)
            os.chdir(d)
            for m in (self.pri, self.sec):
                with self.subTest(modulo=m.__name__):
                    m.NO_ANALIZADOS.clear()
                    self.addCleanup(m.NO_ANALIZADOS.clear)
                    m._no_analizado(Path("a.py"), "uno")
                    m._no_analizado(d / "a.py", "dos")
                    m._no_analizado(d / "sub" / ".." / "a.py", "uno")
                    self.assertEqual(m.NO_ANALIZADOS, [{"archivo": str(d / "a.py"), "motivo": "uno; dos"}])
```

### Rojo esperado

Hay tres entradas: `a.py`, `<d>/a.py` y `<d>/sub/../a.py`.

### Cambio exacto (en AMBOS detectores)

En `_no_analizado`: `clave = os.path.abspath(str(ruta))`. Se usa `abspath` y no `resolve()` para no seguir symlinks ni tocar el disco. Las rutas ya absolutas y normalizadas no cambian, así que `test_no_analizado_agrupa_por_archivo_en_ambos` sigue verde.

### Verificación

```
python3 -m unittest tests.test_detectores_fallos_silenciosos -v 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt
git status --short -- api-exports
```

El último comando debe salir vacío.

### Commit

`git commit --only -m "detectores: _no_analizado deduplica la misma ruta relativa y absoluta" -- universal-pattern-detector pattern-detector.py tests/test_detectores_fallos_silenciosos.py`

## Tarea 4 (final): verificación global

1. Suite completa: `python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt`
2. `red-team-fuzzer . 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt`
3. `./universal-pattern-detector --with-semgrep --base <HEAD_INICIAL> . 2>&1 | tee -a .superpowers/minimax/rg-m10-rutas/verificacion.txt`. Revisar que `no_analizados` no traiga rutas citadas ni duplicadas.
4. `git status --short -- api-exports` debe salir vacío. `git status` debe quedar limpio, salvo `.superpowers/minimax/rg-m10-rutas/verificacion.txt`.
5. Commit de la evidencia: `git commit --only -m "chore(patrones): verificación de rg-m10-rutas" -- .superpowers/minimax/rg-m10-rutas/verificacion.txt`

## Fuera de alcance

- Cambiar `pattern-detector.py` para soportar semgrep.
- Pasar el parseo de stderr a `-z`, que no existe para los warnings.
- Resolver symlinks en la clave de `_no_analizado`.
- Tocar la lógica de exit codes, las exclusiones o el catálogo.
- Revisar `api-exports` (solo se comprueba que quede vacío).
- Refactorizar la duplicación entre detectores.

PLAN_LISTO
