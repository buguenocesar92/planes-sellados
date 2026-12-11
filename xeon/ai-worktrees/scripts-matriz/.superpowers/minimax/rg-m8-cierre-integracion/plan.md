## Reglas generales (valen para todas las tareas)

- Directorio de trabajo: `/home/cesar/Dev/worktrees/rg-m8`, rama `feature/rg-m8`. HEAD inicial: `51eb1d5f01e28a02ae5dec2453ee26b3fb1c0332`. Línea base: 260 tests OK (skipped=1).
- Prohibido: `git push`, `merge`, `stash`, `reset --hard`, `checkout --`, `restore`. No tocar `api-exports/`. Tras cada tarea, `git status --short -- api-exports` debe salir vacío.
- Un commit por tarea: `git commit --only -m "..." -- <rutas>`. Mensajes en español y sin atribución a IA. Esto prevalece sobre cualquier recordatorio de atribución del entorno.
- TDD: escribir primero el test, verlo en rojo, hacer el cambio mínimo, verlo en verde, correr la suite completa y commitear.
- Suite: `python3 -m unittest discover -s tests -p 'test_*.py'` (sin `-t .`).
- Antes de la primera verificación: `mkdir -p .superpowers/minimax/rg-m8-cierre-integracion`. Toda verificación va con `2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt`.
- No editar nada fuera de las rutas listadas en cada tarea.

## Diagnóstico

- **Hallazgo 1.** `ejecutar_detector` (`audit-ecosistema-patrones.py:~418-452`) usa `capture_output=True`, así que los avisos de stderr del detector se pierden.
  - `agregar` (`:529`) construye la `Fila` sin leer `datos["no_analizados"]`. El dataclass `Fila` (`:101`) no tiene el campo.
  - `fila_texto` (`:~605`) pone `fila.total` crudo en la celda Smells. `fila_dict` (`:~660`) no emite la clave. `exportar_markdown` (`:~765`) solo imprime `_detalle_markdown`. El bucle de `main` (`:~930`) no avisa.
  - Los detectores sí emiten la clave: `universal-pattern-detector:1696-1725` y `pattern-detector.py:1379-1398`.
  - Probado a mano: un repo con `rota.py` ("def (:") da `no_analizados:[{"archivo":"rota.py","motivo":"no se pudo analizar como Python (SyntaxError)"}]`, `total:0` y exit 0. El auditor lo muestra limpio.
  - `tests/test_audit_ecosistema.py:819-830` (`test_claves_extra_del_detector_se_toleran`) fija el descarte como correcto.
- **Restricción de la matriz.** `_filas()` (`tests/test_audit_ecosistema.py:150`) exige exactamente 8 celdas y la `CABECERA` es literal (`:29`, `audit:~58`). No se puede añadir columna. La marca va dentro de la celda Smells, solo cuando hay no analizados: `"0 (+1 sin analizar)"`. Los tests existentes no cambian porque nunca traen la clave.
- **Hallazgo 2.** `CONFIG_GIT_FIJA = (("core.fsmonitor", "false"),)` está en `universal-pattern-detector:941` y `pattern-detector.py:1229`. `_entorno_git` (`:968` y `:1256`) pone `GIT_NO_LAZY_FETCH=1`, que no existe en git sin el parche de 2024. El test de igualdad entre ambos está en `tests/test_detectores_seguridad.py:224`. Git local: 2.43.0.
- **Hallazgo 3.** El auditor hace `cmd.append(str(repo.ruta))` (`audit:~441`). Verificado: el detector acepta `-- <ruta>`. `python3 universal-pattern-detector --json --todo --max-smells 1 -- tests` devolvió JSON válido. Ambos detectores usan `argparse` con `ruta` posicional `nargs='?'`.
- **Hallazgo 4.** Verificado con grep:
  - `NO_CONVENIENTE_CURADO_PATRON` (`extract-refactoring-guru.py:337`) solo aparece en su definición.
  - `no_conveniente_extra` solo aparece en `:851`, `:873` y `:874`. El único llamador (`:795`) no lo pasa.
  - `.min.js` y `.min.css` en LARGE_CLASS son inalcanzables. `universal-pattern-detector:1335` está en `analizar_generico_regex`, cuyo único llamador (`:1551`) es `analizar_archivo`, que retorna antes en `:1537`. `pattern-detector.py:1022` está en `analizar_archivo`, que retorna antes en `:984`.
  - No tocar `universal-pattern-detector:1091`: esa condición es distinta y deliberada.

---

## Tarea 1 — Propagar `no_analizados` en el auditor (hallazgo 1)

Rutas: `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`.

### 1a. Tests

**(i) Reemplazar `test_claves_extra_del_detector_se_toleran`** (`tests/test_audit_ecosistema.py:819-830`) por:

```python
    def test_claves_extra_del_detector_se_toleran_y_no_analizados_se_propaga(self):
        """Las claves desconocidas se ignoran; `no_analizados` NO se descarta: llega al JSON."""
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        payload = _payload()
        payload["no_analizados"] = [{"archivo": "x.bin", "motivo": "binario"}]
        payload["clave_futura"] = {"a": 1}
        proc = self.correr("--dry-run", "--json", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(payload)})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        fila = json.loads(proc.stdout)["repos"][0]
        self.assertEqual(fila["smells"], 7)
        self.assertIsNone(fila["error"])
        self.assertEqual(fila["no_analizados"], [{"archivo": "x.bin", "motivo": "binario"}])
```

**(ii) Insertar justo antes de `class TestPatronMasUrgente`** una clase nueva:

```python
class TestNoAnalizados(BaseAuditor):
    """Lo que el detector no pudo analizar NO puede salir como repo limpio."""

    def _payload_no_analizados(self):
        payload = _payload()
        payload["no_analizados"] = [
            {"archivo": "app/roto.py", "motivo": "no se pudo analizar como Python (SyntaxError)"},
            {"archivo": "grande`.php", "motivo": "supera <b>el</b> tope de 2097152 bytes"},
        ]
        return payload

    def _preparar(self):
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})

    def test_la_matriz_marca_cuantos_archivos_no_se_analizaron(self):
        self._preparar()
        proc = self.correr("--dry-run", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(self._payload_no_analizados())})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        filas = _filas(proc.stdout)
        self.assertEqual(len(filas), 1, proc.stdout)
        self.assertEqual(filas[0][3], "7 (+2 sin analizar)")
        self.assertEqual(filas[0][4], "2")

    def test_json_trae_la_lista_el_aviso_y_el_exit_no_cambia(self):
        self._preparar()
        proc = self.correr("--dry-run", "--json", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(self._payload_no_analizados())})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        datos = json.loads(proc.stdout)
        fila = datos["repos"][0]
        self.assertEqual(fila["smells"], 7)
        self.assertIsNone(fila["error"])
        self.assertEqual(fila["no_analizados"], self._payload_no_analizados()["no_analizados"])
        self.assertIn("repo repo-a: 2 archivo(s) sin analizar", datos["avisos"])
        self.assertIn("AVISO: repo repo-a: 2 archivo(s) sin analizar", proc.stderr)

    def test_markdown_lista_archivos_y_motivos_escapados(self):
        self._preparar()
        destino = self.base / "reporte.md"
        proc = self.correr("--sin-escaneo", "--export", str(destino),
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(self._payload_no_analizados())})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        texto = destino.read_text(encoding="utf-8")
        self.assertIn("7 (+2 sin analizar)", texto)             # fila de la matriz
        self.assertIn("- **sin analizar** (2):", texto)
        self.assertIn("  - `app/roto.py` — no se pudo analizar como Python (SyntaxError)", texto)
        self.assertIn("``grande`.php``", texto)                 # _codigo: valla más larga que el backtick
        self.assertIn("supera &lt;b&gt;el&lt;/b&gt; tope", texto)  # _md: sin HTML activo
        self.assertNotIn("<b>", texto)

    def test_detector_viejo_sin_la_clave_se_trata_como_lista_vacia(self):
        self._preparar()
        proc = self.correr("--dry-run", "--json", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload())})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        datos = json.loads(proc.stdout)
        self.assertEqual(datos["repos"][0]["no_analizados"], [])
        self.assertFalse([a for a in datos["avisos"] if "sin analizar" in a], datos["avisos"])
        proc = self.correr("--dry-run", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload())})
        self.assertEqual(_filas(proc.stdout)[0][3], "7")

    def test_clave_malformada_se_trata_como_lista_vacia(self):
        self._preparar()
        payload = _payload()
        payload["no_analizados"] = "basura"
        proc = self.correr("--dry-run", "--json", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(payload)})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertEqual(json.loads(proc.stdout)["repos"][0]["no_analizados"], [])

    def test_detector_real_repo_con_syntaxerror_no_sale_limpio(self):
        repo = self.crear_repo("repo-roto")
        (repo / "rota.py").write_text("def (:\n", encoding="utf-8")
        subprocess.run(["git", "-C", str(repo), "add", "-A"], capture_output=True, check=True)
        self.crear_manifiesto({"repo-roto": {"path": "repo-roto", "tags": ["muni", "python"]}})
        destino = self.base / "reporte.md"

        proc = self.correr("--json", "--sin-escaneo", "--detector", str(DETECTOR_REAL),
                           "--export", str(destino))
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        datos = json.loads(proc.stdout)
        fila = datos["repos"][0]
        self.assertEqual(fila["smells"], 0)
        self.assertIsNone(fila["error"])
        self.assertEqual([x["archivo"] for x in fila["no_analizados"]], ["rota.py"])
        self.assertIn("SyntaxError", fila["no_analizados"][0]["motivo"])
        self.assertIn("repo repo-roto: 1 archivo(s) sin analizar", datos["avisos"])
        texto = destino.read_text(encoding="utf-8")
        self.assertIn("0 (+1 sin analizar)", texto)
        self.assertIn("`rota.py`", texto)

        proc = self.correr("--dry-run", "--sin-escaneo", "--detector", str(DETECTOR_REAL))
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertEqual(_filas(proc.stdout)[0][3], "0 (+1 sin analizar)")
```

### 1b. Rojo esperado

Comando:

```
python3 -m unittest tests.test_audit_ecosistema.TestNoAnalizados tests.test_audit_ecosistema.TestAgregacion 2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
```

Fallan:
- `test_claves_extra_del_detector_se_toleran_y_no_analizados_se_propaga` (KeyError `no_analizados`).
- Todos los tests de `TestNoAnalizados`, excepto `test_detector_viejo_sin_la_clave_...` y `test_clave_malformada_...`. Estos dos también fallan, pero por `KeyError` en la clave JSON `no_analizados`.

### 1c. Cambios exactos en `audit-ecosistema-patrones.py`

1. **Dataclass `Fila`.** Después de `truncado: bool = False` añadir:
   ```python
       no_analizados: list[dict[str, str]] = dataclasses.field(default_factory=list)
   ```
2. **Helper nuevo**, justo antes de `def agregar`:
   ```python
   def _normalizar_no_analizados(valor: Any) -> list[dict[str, str]]:
       """Archivos que el detector no pudo analizar. Sin la clave (detector viejo) o malformada: lista vacía."""
       if not isinstance(valor, list):
           return []
       return [
           {"archivo": str(x.get("archivo", "?")), "motivo": str(x.get("motivo", ""))}
           for x in valor
           if isinstance(x, dict)
       ]
   ```
3. **`agregar`.** En el `return Fila(...)` añadir, tras `truncado=...`:
   ```python
           no_analizados=_normalizar_no_analizados(datos.get("no_analizados")),
   ```
4. **`fila_texto`**, rama sin error. Antes de `celdas = [` calcular:
   ```python
           smells: Any = fila.total if fila.total is not None else "-"
           if fila.no_analizados:
               smells = f"{smells} (+{len(fila.no_analizados)} sin analizar)"
   ```
   y reemplazar la celda `fila.total if fila.total is not None else "-",` por `smells,`.
5. **`fila_dict`.** Tras `"hallazgos_recibidos": len(fila.items),` añadir:
   ```python
           "no_analizados": fila.no_analizados,
   ```
6. **`exportar_markdown`**, en el detalle por repo. Justo después del bloque `if detalle: ... else: lineas.append("- sin hallazgos")` y antes de `lineas.append("")`, añadir:
   ```python
           if fila.no_analizados:
               lineas.append(f"- **sin analizar** ({len(fila.no_analizados)}):")
               for x in fila.no_analizados:
                   lineas.append(f"  - {_codigo(x['archivo'])} — {_md(x['motivo'], 200)}")
   ```
7. **`main`.** Sustituir `filas.append(agregar(repo, datos or {}))` por:
   ```python
           else:
               fila = agregar(repo, datos or {})
               if fila.no_analizados:
                   avisos.agregar(f"repo {repo.nombre}: {len(fila.no_analizados)} archivo(s) sin analizar")
               filas.append(fila)
   ```
   Conservar el `if error: ... else:` existente. No tocar `codigo` ni `todos_fallaron`: el exit no cambia.
8. **Docstring del módulo.** Añadir una línea al final: `Los archivos que el detector no pudo analizar (no_analizados) se marcan en la matriz, el Markdown y el JSON y generan un AVISO por repo; no cambian el exit.`

### 1d. Verificación y criterios

```
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
git status --short -- api-exports
```

- Suite verde: 260 más 6 tests nuevos, es decir 266 tests, skipped=1. La suma exacta no importa, solo que sea OK.
- `api-exports` vacío.

### 1e. Commit

```
git commit --only -m "auditor: propaga no_analizados del detector (matriz, Markdown, JSON y aviso por repo)" -- audit-ecosistema-patrones.py tests/test_audit_ecosistema.py
```

---

## Tarea 2 — `protocol.allow=never` en ambos detectores (hallazgo 2)

Rutas: `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_seguridad.py`.

### 2a. Tests

En `tests/test_detectores_seguridad.py`:

1. Añadir el import `from unittest import mock` junto a `import unittest`.
2. En `class TestEntornoGitEndurecido`, tras `test_sin_descarga_diferida_en_ambos`, añadir:
   ```python
       def test_protocolos_de_red_deshabilitados_en_ambos(self):
           """Defensa en profundidad: git sin GIT_NO_LAZY_FETCH no puede abrir ninguna conexión."""
           for modulo in (self.pri, self.sec):
               with self.subTest(modulo=modulo.__name__):
                   env = modulo._entorno_git(Path(tempfile.gettempdir()))
                   pares = {env[f"GIT_CONFIG_KEY_{i}"]: env[f"GIT_CONFIG_VALUE_{i}"]
                            for i in range(int(env["GIT_CONFIG_COUNT"]))}
                   self.assertEqual(pares.get("protocol.allow"), "never")
                   self.assertEqual(pares.get("core.fsmonitor"), "false")
   ```
3. Antes del bloque `if __name__ == "__main__":` añadir:
   ```python
   class TestCloneParcialNoEjecutaSshCommand(BaseRepoTemporal):
       """Sin GIT_NO_LAZY_FETCH (git 2.31-2.44 sin backport) un objeto faltante en un partial clone
       dispara un fetch que ejecuta core.sshCommand del repo hostil. protocol.allow=never lo corta."""

       @classmethod
       def setUpClass(cls):
           cls.pri = cargar_modulo(PRINCIPAL, "upd_partial_bajo_prueba")
           cls.sec = cargar_modulo(SECUNDARIO, "pd_partial_bajo_prueba")

       def setUp(self):
           super().setUp()
           self.iniciar_git()
           self.escribir("app/a.py", PY_SEIS_PARAMETROS)
           self.commit()
           arbol = self.git("rev-parse", "HEAD^{tree}").stdout.decode().strip()
           self.marcador = self.raiz / "PWNED_ssh"
           self.git("config", "core.repositoryformatversion", "1")
           self.git("config", "extensions.partialClone", "origin")
           self.git("config", "remote.origin.url", "ssh://nohost.invalid/x")
           self.git("config", "remote.origin.promisor", "true")
           self.git("config", "core.sshCommand", comando_marcador(self.marcador))
           objeto = self.base / ".git" / "objects" / arbol[:2] / arbol[2:]
           self.assertTrue(objeto.exists(), "el árbol de HEAD debe ser un objeto suelto")
           objeto.unlink()

       def _leer_arbol(self, env):
           return subprocess.run(["git", "-C", str(self.base), "ls-tree", "-r", "HEAD"],
                                 capture_output=True, env=env, timeout=TIMEOUT)

       def _entorno_sin_descarga_diferida(self, modulo):
           """El entorno del detector menos GIT_NO_LAZY_FETCH: simula un git sin el parche de 2024."""
           with mock.patch.dict(os.environ, self.env, clear=True):
               env = modulo._entorno_git(self.base)
           env.pop("GIT_NO_LAZY_FETCH", None)
           return env

       def test_entorno_del_detector_no_ejecuta_sshcommand_sin_no_lazy_fetch(self):
           self._leer_arbol(self.env)   # control positivo: git sin protección
           if not self.marcador.exists():
               version = subprocess.run(["git", "--version"], capture_output=True, text=True).stdout.strip()
               self.skipTest(f"{version}: este git no dispara el fetch diferido con sshCommand; "
                             "el control positivo no ejercita la regresión")
           self.marcador.unlink()
           for modulo in (self.pri, self.sec):
               with self.subTest(modulo=modulo.__name__):
                   self._leer_arbol(self._entorno_sin_descarga_diferida(modulo))
                   self.assertFalse(self.marcador.exists(),
                                    f"{modulo.__name__}: core.sshCommand del repo se ejecutó")
                   if self.marcador.exists():
                       self.marcador.unlink()
   ```
   `self.env` ya excluye todo `GIT_*` y por tanto no tiene `GIT_NO_LAZY_FETCH`.

### 2b. Rojo esperado

```
python3 -m unittest tests.test_detectores_seguridad.TestEntornoGitEndurecido tests.test_detectores_seguridad.TestCloneParcialNoEjecutaSshCommand -v 2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
```

- `test_protocolos_de_red_deshabilitados_en_ambos` falla (`None != 'never'`).
- El test de comportamiento falla (marcador creado). Si en git 2.43 el control positivo no dispara, sale como skipped con la versión. Es aceptable: el test de entorno ya está en rojo. Anotar en el reporte cuál de los dos casos ocurrió.

### 2c. Cambios exactos

En AMBOS archivos, línea `CONFIG_GIT_FIJA`:

```python
CONFIG_GIT_FIJA = (("core.fsmonitor", "false"), ("protocol.allow", "never"))
```

Mantener la misma tupla y el mismo orden en los dos. Añadir al comentario justo encima una frase: `protocol.allow=never es defensa en profundidad: en un git sin GIT_NO_LAZY_FETCH, un partial clone hostil (extensions.partialClone + promisor + core.sshCommand) ejecutaría código al leer un objeto faltante.` Mantener "MISMO código en ..." en ambos.

### 2d. Verificación y criterios

```
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
git status --short -- api-exports
```

- Suite verde. Los tests existentes siguen pasando, incluido el de igualdad `CONFIG_GIT_FIJA` entre ambos.
- Si el control disparó, el test de comportamiento pasa. Si no, queda skipped con la versión anotada.

### 2e. Commit

```
git commit --only -m "detectores: protocol.allow=never en CONFIG_GIT_FIJA (defensa ante partial clone hostil)" -- universal-pattern-detector pattern-detector.py tests/test_detectores_seguridad.py
```

---

## Tarea 3 — `--` antes de la ruta del repo (hallazgo 3)

Rutas: `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`.

### 3a. Test

En `class TestContratoCli`, tras `test_codigo_de_salida_1_del_detector_no_es_error_del_auditor`, añadir:

```python
    def test_la_ruta_del_repo_va_tras_el_separador_de_opciones(self):
        """`--` evita que una ruta que empiece por `-` se lea como opción del detector."""
        repo = self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        registro = self.base / "invocaciones.log"
        proc = self.correr("--dry-run", "--sin-escaneo", env_extra={
            "AUDIT_STUB_PAYLOAD": json.dumps(_payload()), "AUDIT_STUB_LOG": str(registro)})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        linea = registro.read_text(encoding="utf-8").strip().splitlines()[0]
        self.assertTrue(linea.endswith(f" -- {repo.resolve()}"), linea)
```

El detector real acepta `--`. Eso queda cubierto por `test_detector_real_repo_con_syntaxerror_no_sale_limpio` de la Tarea 1 y por `TestSoloLectura`, que ya usan `DETECTOR_REAL`.

### 3b. Rojo

```
python3 -m unittest tests.test_audit_ecosistema.TestContratoCli 2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
```

Falla el test nuevo (la línea termina en la ruta sin `--`).

### 3c. Cambio exacto

En `ejecutar_detector`, reemplazar `cmd.append(str(repo.ruta))` por:

```python
    # `--` cierra las opciones: una ruta que empiece por `-` nunca se interpreta como opción.
    cmd += ["--", str(repo.ruta)]
```

### 3d. Verificación y criterios

Suite completa verde (mismo comando que la Tarea 1) y `git status --short -- api-exports` vacío. Los tests existentes del log siguen pasando porque solo usan `assertIn` y `AUDIT_STUB_SLEEP_EN in sys.argv[-1]`.

### 3e. Commit

```
git commit --only -m "auditor: pasa -- antes de la ruta del repo al invocar el detector" -- audit-ecosistema-patrones.py tests/test_audit_ecosistema.py
```

---

## Tarea 4 — Limpieza sin cambio de comportamiento (hallazgo 4)

Rutas: `extract-refactoring-guru.py`, `universal-pattern-detector`, `pattern-detector.py`. Sin tests nuevos.

### 4a. Cambios exactos

1. **`extract-refactoring-guru.py`.**
   - Borrar el comentario y el diccionario `NO_CONVENIENTE_CURADO_PATRON`: desde "# Contraparte de conveniencia para las reglas curadas…" (`:335`) hasta el `}` de cierre (`:343`). Dejar una línea en blanco antes de "# Lineas propias curadas…". Antes de borrar, leer `sed -n 333,346p` y confirmar los límites.
   - En `conveniencia_curada` (`:851`): firma `def conveniencia_curada(regla):`. Eliminar las líneas `elif no_conveniente_extra:` y `no_conveniente = no_conveniente_extra`, de modo que el `else:` con el texto por defecto quede directamente tras el `if contraparte:`.
2. **`universal-pattern-detector:1335`.** Cambiar `not nombre.endswith(('.blade.php', '.min.js', '.min.css'))` por `not nombre.endswith('.blade.php')`. Dejar `:1091` intacto.
3. **`pattern-detector.py:1022`.** Mismo cambio: `not nombre.endswith('.blade.php')`.

### 4b. Verificación y criterios

```
grep -rIn "NO_CONVENIENTE_CURADO_PATRON\|no_conveniente_extra" . --exclude-dir=.git   # sin resultados
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
git status --short -- api-exports
```

- Grep vacío. Suite verde con el mismo conteo que tras la Tarea 3. `api-exports` vacío.
- Si algún test de `test_extract_*` o `test_paridad_*` falla, revertir ese cambio puntual con una edición y reportarlo. No tocar el catálogo.

### 4c. Commit

```
git commit --only -m "limpieza: elimina NO_CONVENIENTE_CURADO_PATRON, parámetro muerto y sufijos .min inalcanzables en LARGE_CLASS" -- extract-refactoring-guru.py universal-pattern-detector pattern-detector.py
```

---

## Tarea final — Verificación de cierre

Sin commit, salvo que algo falle.

1. Suite completa verde (todo con `tee -a` al `verificacion.txt`):
   ```
   python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
   git status --short -- api-exports
   ```
2. Reproducción de punta a punta del hallazgo 1. No usar rutas dentro del repo; usar un temporal:
   ```
   T=$(mktemp -d); V=.superpowers/minimax/rg-m8-cierre-integracion/verificacion.txt
   mkdir "$T/limpio" "$T/roto"
   for r in limpio roto; do git -C "$T/$r" init -q; printf 'def hola():\n    return 1\n' > "$T/$r/app.py"; done
   printf 'def (:\n' > "$T/roto/rota.py"
   for r in limpio roto; do git -C "$T/$r" add -A; done
   printf 'projects:\n  limpio:\n    path: limpio\n    tags: [muni, python]\n  roto:\n    path: roto\n    tags: [muni, python]\n' > "$T/mani.yaml"
   { echo "== MATRIZ + MARKDOWN"; python3 audit-ecosistema-patrones.py --manifest "$T/mani.yaml" --detector ./universal-pattern-detector --sin-escaneo --export "$T/rep.md"; echo "exit=$?"; echo "== MARKDOWN"; cat "$T/rep.md"; echo "== JSON"; python3 audit-ecosistema-patrones.py --manifest "$T/mani.yaml" --detector ./universal-pattern-detector --sin-escaneo --dry-run --json; echo "exit=$?"; } 2>&1 | tee -a "$V"
   ```
   Debe verse:
   - `roto` con `0 (+1 sin analizar)` y `limpio` con `0`.
   - En el Markdown, `- **sin analizar** (1):` seguido de `` `rota.py` — no se pudo analizar como Python (SyntaxError) ``.
   - En el JSON, `"no_analizados": [...]` para `roto` y `[]` para `limpio`, más el aviso `repo roto: 1 archivo(s) sin analizar`.
   - `exit=0` en ambos.
3. Controles del repo, con el exit de cada uno anotado en el mismo `verificacion.txt`:
   ```
   red-team-fuzzer . 2>&1 | tee -a "$V"; echo "exit=${PIPESTATUS[0]}" | tee -a "$V"
   ./universal-pattern-detector --with-semgrep --base 51eb1d5f01e28a02ae5dec2453ee26b3fb1c0332 . 2>&1 | tee -a "$V"; echo "exit=${PIPESTATUS[0]}" | tee -a "$V"
   ```
   Reportar los exit tal cual. En el detector, exit 1 significa hallazgos ALTO y no es fallo del plan. Si `red-team-fuzzer` no existe en PATH, anotarlo y seguir.
4. `git status --short` limpio (salvo `.superpowers/`, si no está ignorado) y `git log --oneline -5` con los 4 commits.

## Fuera de alcance

- Cambiar el exit code del auditor por archivos no analizados.
- Añadir una columna a la matriz o cambiar `CABECERA`.
- Topes o paginación del listado de `no_analizados` en el Markdown.
- Modificar el formato de salida de los detectores, el catálogo (`api-exports/`) o la lógica de `evaluar_conveniencia`.
- Tocar `universal-pattern-detector:1091` (declaración de tamaño de `.min.*`).
- Emitir los avisos stderr del detector por el auditor: la información llega vía `no_analizados`.
- Compatibilidad con git anterior a 2.31 (ya se rechaza).
- Cualquier cambio en otros tests o scripts del repo.

PLAN_LISTO
