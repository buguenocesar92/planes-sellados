# Plan rg-m7: bordes del auditor y del extractor

## Reglas generales
- Directorio: `/home/cesar/Dev/worktrees/rg-m7` (rama `feature/rg-m7`, base `8ef8e01`). Todos los comandos se corren desde ahí.
- Antes de la Tarea 1: `mkdir -p .superpowers/minimax/rg-m7-auditor-extractor-bordes`. El archivo de verificación es `.superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt`.
- No hacer push ni merge. Prohibido: `--force`, `reset --hard`, `stash`, `checkout --`, `restore`.
- Un commit por tarea: `git commit --only -m "..." -- <rutas>`. Los archivos nuevos llevan `git add` antes. Mensajes en español y sin atribución a IA.
- No se tocan `universal-pattern-detector`, `pattern-detector.py` ni sus tests, ni `api-exports/` a mano.
- TDD en cada tarea: primero los tests, después se corren y se ve el ROJO, después el cambio y después el VERDE.
- Suite completa: `python3 -m unittest discover -s tests -p 'test_*.py'` (sin `-t .`). Baseline: 188 OK (skipped=1).
- Al cerrar cada tarea: `git status --short -- api-exports` tiene que salir vacío.
- Los tests del extractor siguen siendo HERMÉTICOS: usan `crear_cache_sintetica`, `entorno_aislado`, `ejecutar_aislado` y `BaseAislada` de `tests/test_extract_robustez.py`, y nada escribe en el repo ni en `~/.config`.

## Diagnóstico

**Auditor (`audit-ecosistema-patrones.py`)**
- **A1:** `escanear_repos` (265-289) solo hace `entrada.resolve()` (282) y no compara con la raíz. `_dentro_de` (304-317) solo se usa en `construir_repos` para las entradas del manifiesto (329). Un symlink `muni/x -> /fuera` que tenga `.git` (`_es_repo_git`, 255-262, sigue el enlace) se audita con la ruta de fuera.
- **A2:**
  - `--manifest` tiene un valor por defecto (813-817), así que no se puede distinguir si el usuario lo pidió.
  - `cargar_manifiesto` (181-183) solo avisa y devuelve `{}`, de modo que un typo termina en una matriz vacía con exit 0.
  - `--limit` (810-812) más `repos[: max(args.limit, 0)]` (860-861) dejan pasar `--limit 0` con exit 0.
- **A3:** en `main` (893-916), el `return 2` (906) ocurre antes de evaluar `todos_fallaron` (876/910), así que nunca sale un 3 cuando también falló el export.
- **A4:** `_sin_control` (145-147) solo quita C0 y DEL.
  - U+2028, U+2029 y U+0085 ya se neutralizan en la práctica: `_una_linea` (133-138) usa `str.split()`, que los trata como espacio. Lo verifiqué en proceso: `_md('a\u2028b') == 'a b'`.
  - En cambio pasan intactos los bidi (U+202E, U+2066-2069, U+200E/F, U+061C), los C1 (U+009B), ZWSP y BOM, tanto en `_md` como en `_celda` y `_codigo`.

**Extractor (`extract-refactoring-guru.py`)**
- **E1:** en `main`, el snapshot solo se usa con `--offline` (1643-1654). En modo live sin red, `descargar` (1053-1064, que hace `import httpx` perezoso) falla, se captura en `obtener_html` (1089) y `construir_catalogo` arma un catálogo vacío. Después `main` sale con 1 (1661-1672). El comentario de 1640-1642 promete el snapshot.
- **E2:** `publicar` (1603-1626) escribe el versionado siempre que sea distinto de la salida (1611-1615). La copia de config, en cambio, solo se escribe con la salida por defecto (1618).
- **E3:** `escribir_json` sin `try` en `main` (1674) y en `servir_snapshot` (1595). `_escribir_atomico` lanza `OSError` desde `mkdir` (1262) o `mkstemp` (1267), y eso termina en traceback.
- **E4:** `buscar` (582-590) es un generador recursivo y `texto.recorrer` (597-605) es recursivo. Con 5000 `<div>` sin cerrar, `extraer_patron` y `extraer_smell` lanzan `RecursionError` (verificado en proceso). `_validador_de_pagina` (1182-1189) no lo captura, `obtener_html` (1097) tampoco, y la corrida se aborta. Desde la caché pasa lo mismo en `construir_catalogo` (1209/1223).
- **E5:** `MARCAS_PLACEHOLDER` (510) y `_es_placeholder` (1385-1389) comparan por subcadena. Los textos de relleno se generan aparte: en `extraer_smell` (979-982) y en `componer_intencion` (802).
- **E6:** en `_escribir_atomico` (1253-1282):
  - `ruta.stat()` (1264) sigue el symlink.
  - `os.replace(temporal, ruta)` (1276) reemplaza el ENLACE por un archivo normal.
  - El modo previo se copia sin tope (1264/1275): un 0666 se hereda.
- **Docstrings:** los códigos de salida están en `audit-ecosistema-patrones.py:18-21` y en `extract-refactoring-guru.py:39-58`.

---

## Tarea 1: A1, contención de los repos descubiertos

**Archivos:** `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`

**Test (añadir dentro de `class TestEscaneo`, después de `test_escaneo_descubre_repos_no_declarados`):**
```python
    def test_repo_descubierto_que_sale_de_la_raiz_por_symlink_no_se_audita(self):
        fuera_tmp = tempfile.TemporaryDirectory(prefix="audit-fuera-")
        self.addCleanup(fuera_tmp.cleanup)
        fuera = Path(fuera_tmp.name) / "secreto"
        fuera.mkdir()
        (fuera / "app.py").write_text("def hola():\n    return 1\n", encoding="utf-8")
        subprocess.run(["git", "init", "-q", str(fuera)], check=True, capture_output=True)
        dentro = self.base / "muni" / "repo-dentro"
        dentro.mkdir(parents=True)
        (dentro / "app.py").write_text("def hola():\n    return 1\n", encoding="utf-8")
        subprocess.run(["git", "init", "-q", str(dentro)], check=True, capture_output=True)
        # Symlink dentro de muni/ que apunta FUERA de la raíz del ecosistema.
        os.symlink(fuera, self.base / "muni" / "enlace-fuera")
        self.crear_manifiesto({})
        registro = self.base / "invocaciones.log"

        proc = self.correr(
            "--dry-run",
            env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload()), "AUDIT_STUB_LOG": str(registro)},
        )

        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertEqual([f[0] for f in _filas(proc.stdout)], ["repo-dentro"], proc.stdout)
        invocaciones = registro.read_text(encoding="utf-8").strip().splitlines()
        self.assertEqual(len(invocaciones), 1, invocaciones)
        self.assertNotIn("audit-fuera-", invocaciones[0])
        self.assertIn(
            "AVISO: muni/enlace-fuera: el repo descubierto sale de la raíz del ecosistema"
            " o no se puede resolver; no se audita",
            proc.stderr.splitlines(),
        )
        self.assertNotIn(str(fuera), proc.stderr, "el aviso no debe revelar el destino del symlink")
```
**Rojo esperado:** la fila `secreto` aparece y la lista no es `["repo-dentro"]`.

**Cambio:** reemplazar `escanear_repos` entero (265-289):
```python
def escanear_repos(base: Path, declarados: set[Path], avisos: Avisos | None = None) -> list[Path]:
    """Descubre repos git en <base>/muni y <base>/personal que no estén en el manifiesto.

    Igual que con el manifiesto, la contención se decide sobre la ruta RESUELTA: un symlink
    `muni/x -> /otra/ruta` con `.git` se rechaza con AVISO (sin revelar el destino).
    """
    hallados: list[Path] = []
    raiz_ecosistema = base.resolve()
    for sub in DIRECTORIOS_ESCANEADOS:
        directorio = base / sub
        if not directorio.is_dir():
            continue
        try:
            entradas = sorted(directorio.iterdir())
        except OSError:
            continue
        for entrada in entradas:
            if not entrada.is_dir() or entrada.name.startswith("."):
                continue
            if not _es_repo_git(entrada):
                continue
            real = _dentro_de(raiz_ecosistema, entrada)
            if real is None:
                if avisos is not None:
                    avisos.agregar(
                        f"{sub}/{entrada.name}: el repo descubierto sale de la raíz del ecosistema"
                        " o no se puede resolver; no se audita"
                    )
                continue
            if real in declarados:
                continue
            declarados.add(real)
            hallados.append(real)
    return hallados
```
Como `_dentro_de` está definida más abajo en el archivo, no hay problema: se resuelve en tiempo de ejecución. En `construir_repos` (350), cambiar `escanear_repos(base, declarados)` por `escanear_repos(base, declarados, avisos)`.

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_audit_ecosistema.py' -k test_repo_descubierto_que_sale -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Esperado: `Ran 189 tests` y `OK (skipped=1)`. El `git status` sale vacío.

**Commit:** `git commit --only -m "fix(auditor): los repos descubiertos por escaneo deben quedar dentro de la raíz al resolver symlinks" -- audit-ecosistema-patrones.py tests/test_audit_ecosistema.py`

**Criterio:** ningún repo descubierto cuya ruta resuelta esté fuera de la raíz llega al detector. Se avisa sin revelar el destino.

---

## Tarea 2: A2, manifiesto pedido inexistente, `--limit` menor que 1 y "nada que auditar"

**Archivos:** `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`

**Tests:**

1. Imports. Reemplazar el bloque de imports del test (líneas 9-16) por:
```python
import contextlib
import hashlib
import importlib.util
import io
import itertools
import json
import os
import subprocess
import sys
import tempfile
import unittest
from importlib.machinery import SourceFileLoader
from pathlib import Path
from unittest import mock
```

2. Justo antes de `class BaseAuditor`, añadir:
```python
_CONTADOR_CARGAS = itertools.count(1)


def cargar_auditor():
    """Instancia NUEVA del auditor como módulo (sin ejecutar main).

    Se registra en sys.modules antes de ejecutarlo: `dataclasses` lo necesita.
    """
    nombre = f"audit_ecosistema_en_proceso_{next(_CONTADOR_CARGAS)}"
    cargador = SourceFileLoader(nombre, str(SCRIPT))
    especificacion = importlib.util.spec_from_loader(nombre, cargador)
    modulo = importlib.util.module_from_spec(especificacion)
    sys.modules[nombre] = modulo
    cargador.exec_module(modulo)
    return modulo
```

3. Dentro de `BaseAuditor`, después de `correr`, añadir:
```python
    def correr_en_proceso(self, *args, env_extra=None):
        """main() en proceso SIN --manifest: el manifiesto POR DEFECTO apunta a <base>/mani.yaml."""
        mod = cargar_auditor()
        entorno = {k: v for k, v in os.environ.items() if not k.startswith("AUDIT_STUB_")}
        entorno.update(env_extra or {})
        out, err = io.StringIO(), io.StringIO()
        with mock.patch.dict(os.environ, entorno, clear=True), mock.patch.object(
            mod, "MANIFIESTO_POR_DEFECTO", str(self.base / "mani.yaml")
        ), contextlib.redirect_stdout(out), contextlib.redirect_stderr(err):
            codigo = mod.main(["--detector", str(self.stub), "--timeout", "30", *args])
        return codigo, out.getvalue(), err.getvalue()
```

4. En `TestSalidaSinAuditar`, REEMPLAZAR `test_sin_repos_no_es_error` por la versión de abajo y AÑADIR los tres tests siguientes:
```python
    def test_sin_repos_no_es_error_pero_se_avisa(self):
        self.crear_manifiesto({})
        proc = self.correr("--dry-run", "--sin-escaneo")
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertIn("AVISO: no hay repos que auditar", proc.stderr)

    def test_manifiesto_pedido_que_no_existe_es_error_de_uso(self):
        registro = self.base / "invocaciones.log"
        # correr() pasa --manifest <base>/mani.yaml, que NO se crea.
        proc = self.correr("--dry-run", "--sin-escaneo", env_extra={"AUDIT_STUB_LOG": str(registro)})
        self.assertEqual(proc.returncode, 1, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertIn("ERROR: el manifiesto pedido no existe", proc.stderr)
        self.assertIn(str(self.base / "mani.yaml"), proc.stderr)
        self.assertNotIn(CABECERA, proc.stdout)
        self.assertFalse(registro.exists(), "no debe invocar al detector")

    def test_limit_menor_que_1_es_error_de_uso(self):
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        for valor in ("0", "-1"):
            with self.subTest(limit=valor):
                proc = self.correr("--dry-run", "--sin-escaneo", "--limit", valor,
                                   env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload())})
                self.assertEqual(proc.returncode, 1, f"stderr: {proc.stderr}")
                self.assertIn("--limit", proc.stderr)
                self.assertNotIn(CABECERA, proc.stdout)

    def test_claves_extra_del_detector_se_toleran(self):
        """El detector puede añadir claves nuevas (p. ej. `no_analizados`): se ignoran."""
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
```

5. En `TestTolerancia`, REEMPLAZAR `test_manifiesto_ausente_avisa_y_sigue` y `test_manifiesto_ausente_sigue_con_los_repos_descubiertos` por:
```python
    def test_manifiesto_por_defecto_ausente_avisa_y_sigue(self):
        codigo, out, err = self.correr_en_proceso("--dry-run", "--sin-escaneo", env_extra=self._payload_env())

        self.assertEqual(codigo, 0, err)
        self.assertNotIn("Traceback", err)
        self.assertIn("AVISO", err)
        self.assertIn("manifiesto no encontrado", err)
        self.assertIn(CABECERA, out)
        self.assertEqual(_filas(out), [])

    def test_manifiesto_por_defecto_ausente_sigue_con_los_repos_descubiertos(self):
        self._repo_git("muni/repo-escaneado")

        codigo, out, err = self.correr_en_proceso("--dry-run", env_extra=self._payload_env())

        self.assertEqual(codigo, 0, err)
        self.assertIn("manifiesto no encontrado", err)
        self.assertEqual([f[0] for f in _filas(out)], ["repo-escaneado"])
```
En el docstring de `TestTolerancia`, cambiar "Manifiesto ausente" por "Manifiesto POR DEFECTO ausente".

**Rojo esperado:**
- `test_sin_repos_no_es_error_pero_se_avisa`: falta el AVISO.
- `test_manifiesto_pedido_...`: exit 0.
- `test_limit_menor_...`: exit 0.
- `test_manifiesto_por_defecto_ausente_*`: deberían pasar ya en rojo, porque `main` todavía lee la constante.
- `test_claves_extra_*`: es un test de bloqueo y pasa en verde desde el principio.

**Cambios:**

a) Reemplazar las líneas 18-21 del docstring por:
```
Salida: 0 si se auditó al menos un repo (aunque otros fallaran y se reportaran como
AVISO/fila error) o si no había repos que auditar (se avisa); 1 en error de uso
(argumentos inválidos, `--limit` menor que 1, o un `--manifest` pedido explícitamente
que no existe; el manifiesto POR DEFECTO ausente solo se avisa); 2 si se pidió exportar
y no se pudo escribir; 3 si había repos y NINGUNO se pudo auditar. El exit 1 del
detector (hallazgos) no es error del auditor.
```

b) Antes de `class _Parser`, añadir:
```python
def _entero_positivo(valor: str) -> int:
    """Tipo de `--limit`: entero >= 1 (0 o negativo no auditaría nada y saldría con 0)."""
    try:
        numero = int(valor)
    except ValueError:
        raise argparse.ArgumentTypeError(f"no es un entero: {valor!r}") from None
    if numero < 1:
        raise argparse.ArgumentTypeError(f"debe ser 1 o más (recibido {numero})")
    return numero
```

c) En `construir_parser`:
   - `--limit` pasa a ser `type=_entero_positivo, default=None, help="procesa como máximo N repos (N >= 1)"`.
   - `--manifest` pasa a ser `default=None, help=f"manifiesto YAML (por defecto {MANIFIESTO_POR_DEFECTO}; si se pasa explícitamente y no existe es error de uso)"`.

d) En `main`, reemplazar desde `manifiesto_ruta = Path(args.manifest).expanduser()` hasta `repos = repos[: max(args.limit, 0)]` por:
```python
    explicito = args.manifest is not None
    manifiesto_ruta = Path(args.manifest if explicito else MANIFIESTO_POR_DEFECTO).expanduser()
    if explicito and not manifiesto_ruta.is_file():
        # Un manifiesto PEDIDO que no existe es un error del usuario (typo), no "no había nada".
        print(f"ERROR: el manifiesto pedido no existe o no es un archivo: {manifiesto_ruta}", file=sys.stderr)
        return 1
    base = manifiesto_ruta.parent

    manifiesto = cargar_manifiesto(manifiesto_ruta, avisos)
    repos = construir_repos(manifiesto, base, escaneo=not args.sin_escaneo, avisos=avisos)
    if args.limit is not None:
        repos = repos[: args.limit]
    if not repos:
        avisos.agregar("no hay repos que auditar (ni declarados válidos ni descubiertos)")
```

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_audit_ecosistema.py' -v 2>&1 | tail -5 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 audit-ecosistema-patrones.py --manifest /tmp/no-existe-rg-m7.yaml --dry-run; echo "exit=$?" 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Esperado: `exit=1`, `Ran 192 tests` y `OK (skipped=1)`.

**Commit:** `git commit --only -m "fix(auditor): manifiesto pedido inexistente y --limit menor que 1 son error de uso; avisa si no hay nada que auditar" -- audit-ecosistema-patrones.py tests/test_audit_ecosistema.py`

---

## Tarea 3: A3, el 3 tiene precedencia sobre el 2

**Archivos:** `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`

**Test (dentro de `TestSalidaSinAuditar`):**
```python
    def test_si_falla_el_export_y_no_se_audito_nada_gana_el_3(self):
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        bloqueo = self.base / "bloqueo.txt"
        bloqueo.write_text("x", encoding="utf-8")
        destino = bloqueo / "sub" / "reporte.md"
        proc = self.correr("--export", str(destino), "--sin-escaneo", "--detector", "/no/existe/detector")
        self.assertEqual(proc.returncode, 3, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertIn("no se pudo escribir el reporte", proc.stderr)
        self.assertIn("no se pudo auditar ningún repo", proc.stderr)
```
**Rojo esperado:** el exit es 2.

**Cambios:**

1. En `main`, desde `if not args.dry_run:` hasta el final, dejar:
```python
    codigo = 0
    if not args.dry_run:
        if args.export:
            destino = Path(args.export).expanduser()
        else:
            destino = base / "reports" / f"patrones-ecosistema-{fecha}.md"
        try:
            exportar_markdown(filas, destino, contexto)
        except OSError as exc:
            # Se pidió exportar y no se pudo escribir: el exit code tiene que delatarlo.
            print(
                f"ERROR: no se pudo escribir el reporte {destino}: {exc}",
                file=sys.stderr,
            )
            codigo = 2
        else:
            print(f"Reporte escrito en {destino}", file=sys.stderr)

    if todos_fallaron:
        # Precedencia: no auditar nada (3) es más grave que no poder escribir el reporte (2).
        print(
            f"ERROR: no se pudo auditar ningún repo ({len(filas)} con error)",
            file=sys.stderr,
        )
        return 3
    return codigo
```

2. En el docstring, después de "3 si había repos y NINGUNO se pudo auditar.", añadir: "El 3 tiene precedencia sobre el 2: no auditar nada es más grave que no poder escribir el reporte."

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_audit_ecosistema.py' -k gana_el_3 -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
```
Esperado: `Ran 193 tests` y `OK (skipped=1)`. `test_export_a_un_destino_invalido...` sigue sin salir con 0, porque ahí el repo sí se audita y sale 2.

**Commit:** `git commit --only -m "fix(auditor): si no se auditó ningún repo el exit es 3 aunque también falle el export" -- audit-ecosistema-patrones.py tests/test_audit_ecosistema.py`

---

## Tarea 4: A4, controles Unicode en el Markdown

**Archivos:** `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`

**Tests (clase nueva, después de `TestEscapeMarkdown`):**
```python
class TestEscapeUnicode(BaseAuditor):
    """Bidi, separadores de línea Unicode, C1 y formato invisibles no llegan al Markdown; tildes y ñ sí."""

    INVISIBLES = ("\u202e", "\u202a", "\u2066", "\u2069", "\u200e", "\u200f", "\u061c",
                  "\u200b", "\ufeff", "\u2028", "\u2029", "\x85", "\x9b")

    def test_md_celda_y_codigo_neutralizan_bidi_separadores_y_c1(self):
        mod = cargar_auditor()
        for caracter in self.INVISIBLES:
            with self.subTest(caracter=hex(ord(caracter))):
                texto = f"a{caracter}b"
                self.assertEqual(mod._md(texto), "a b")
                self.assertEqual(mod._celda(texto), "a b")
                self.assertEqual(mod._codigo(texto), "`a b`")

    def test_acentos_enie_y_dieresis_se_conservan(self):
        mod = cargar_auditor()
        texto = "Configuración del módulo ñandú pingüino Jose\u0301"
        self.assertEqual(mod._md(texto), texto)
        self.assertEqual(mod._celda(texto), texto)
        self.assertEqual(mod._codigo(texto), f"`{texto}`")

    def test_el_reporte_no_lleva_controles_bidi(self):
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo\u202eetadpu.exe": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        payload = _payload()
        payload["items"][0]["archivo"] = "app/\u2066x\u2069.php"
        destino = self.base / "reportes" / "reporte.md"
        proc = self.correr("--export", str(destino), "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(payload)})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        contenido = destino.read_text(encoding="utf-8")
        for caracter in ("\u202e", "\u2066", "\u2069"):
            self.assertNotIn(caracter, contenido)
            self.assertNotIn(caracter, proc.stdout)
        self.assertIn("repo etadpu.exe", contenido)
```
**Rojo esperado:** los subtests de U+202E, U+2066, U+009B y U+200B fallan, y el reporte contiene U+202E. El test de acentos ya pasa.

**Cambios:**
1. Añadir `import unicodedata` en los imports (después de `import sys`).
2. Reemplazar `_sin_control` (145-147) por:
```python
# Categorías Unicode que se neutralizan: controles (C0, DEL, C1 como U+0085/U+009B), formato
# invisible (bidi U+202E/U+2066-2069, U+200B, U+FEFF) y separadores de línea/párrafo (U+2028/9).
# Letras con tilde, ñ y marcas combinantes (categorías L*/M*) no se tocan.
_CATEGORIAS_NEUTRALIZADAS = frozenset({"Cc", "Cf", "Zl", "Zp"})


def _sin_control(texto: Any) -> str:
    """Cambia por espacios los controles, los caracteres de formato invisibles y los separadores Unicode."""
    return "".join(
        " " if unicodedata.category(c) in _CATEGORIAS_NEUTRALIZADAS else c for c in str(texto)
    )
```

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_audit_ecosistema.py' -k Unicode -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
```
Esperado: `Ran 196 tests` y `OK (skipped=1)`. `TestEscapeMarkdown` sigue en verde.

**Commit:** `git commit --only -m "fix(auditor): neutraliza controles bidi, C1 y formato Unicode en el Markdown" -- audit-ecosistema-patrones.py tests/test_audit_ecosistema.py`

---

## Tarea 5: E5, placeholders por coincidencia exacta

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`

**Tests (clase nueva en `tests/test_extract_robustez.py`, después de `TestContenidoReal`):**
```python
class TestPlaceholderExacto(BaseAislada):
    """E5: solo los textos de relleno EXACTOS del extractor son placeholder; 'no publicará' es contenido real."""

    def _catalogo(self):
        return json.loads(CATALOGO_REPO.read_text(encoding="utf-8"))

    def test_un_smell_con_no_publicara_legitimo_pasa(self):
        mod = cargar_extractor()
        ficha = self._catalogo()["smells"]["comments"]
        ficha["signos"] = ["El equipo no publicará la API hasta que los comentarios expliquen el porqué."]
        ficha["proposito"] = "Comments (dispensables): el autor no publicará el módulo sin documentarlo."
        self.assertEqual([], mod.problemas_de_contenido("smell", "comments", ficha))

    def test_un_patron_con_no_publica_legitimo_en_la_intencion_pasa(self):
        mod = cargar_extractor()
        ficha = self._catalogo()["patrones"]["strategy"]
        ficha["intencion"] = "Strategy no publica su algoritmo: lo encapsula. Se aplica cuando: hay variantes."
        self.assertEqual([], mod.problemas_de_contenido("patron", "strategy", ficha))

    def test_los_textos_de_relleno_exactos_del_smell_se_rechazan(self):
        mod = cargar_extractor()
        ficha = self._catalogo()["smells"]["comments"]
        ficha["signos"] = [mod.TEXTO_SIN_SIGNOS]
        ficha["proposito"] = mod.PLANTILLA_PROPOSITO_SIN_SIGNOS.format(nombre="Otro Nombre", categoria="bloaters")
        problemas = mod.problemas_de_contenido("smell", "comments", ficha)
        self.assertEqual(1, len(problemas), problemas)
        self.assertIn("placeholder", problemas[0])
        self.assertIn("signos", problemas[0])
        self.assertIn("proposito", problemas[0])

    def test_la_intencion_de_relleno_se_rechaza_aunque_lleve_la_condicion(self):
        mod = cargar_extractor()
        ficha = self._catalogo()["patrones"]["strategy"]
        ficha["intencion"] = (
            mod.PLANTILLA_INTENCION_SIN_PROPOSITO.format(nombre="Strategy") + " Se aplica cuando: hay variantes."
        )
        problemas = mod.problemas_de_contenido("patron", "strategy", ficha)
        self.assertEqual(1, len(problemas), problemas)
        self.assertIn("placeholder", problemas[0])
        self.assertIn("intencion", problemas[0])

    def test_el_extractor_genera_exactamente_las_constantes_compartidas(self):
        mod = cargar_extractor()
        smell = mod.extraer_smell("comments", "dispensables", html_smell("comments", "dispensables", sin_signos=True))
        self.assertEqual([mod.TEXTO_SIN_SIGNOS], smell["signos"])
        self.assertEqual(
            mod.PLANTILLA_PROPOSITO_SIN_SIGNOS.format(nombre=smell["nombre"], categoria=smell["categoria"]),
            smell["proposito"],
        )
        patron = mod.extraer_patron("strategy", "comportamiento", html_patron("strategy", "comportamiento", vacio=True))
        self.assertTrue(
            patron["intencion"].startswith(mod.PLANTILLA_INTENCION_SIN_PROPOSITO.format(nombre=patron["nombre"])),
            patron["intencion"],
        )
```
**Rojo esperado:** los dos primeros fallan por la subcadena "no publica". Los tres restantes fallan con `AttributeError: TEXTO_SIN_SIGNOS`.

**Cambios:**

1. Reemplazar la línea 510 (`MARCAS_PLACEHOLDER = ...`) y su comentario (508-509) por:
```python
# Textos de relleno que genera el PROPIO extractor cuando el sitio no trae la seccion.
# Se comparten entre quien los genera (extraer_smell, componer_intencion) y la
# validacion, que los detecta por coincidencia EXACTA con la plantilla (no por
# subcadena: un texto real con "no publicará" es contenido valido).
TEXTO_SIN_SIGNOS = "El sitio no publica una sección de signos y síntomas para este smell."
PLANTILLA_PROPOSITO_SIN_SIGNOS = "{nombre} ({categoria}): el sitio no publica signos y síntomas para este smell."
PLANTILLA_INTENCION_SIN_PROPOSITO = "El patron {nombre} sirve para resolver un problema de estructura."


def _regex_de_plantilla(plantilla, admite_cola=False):
    """Regex que reconoce EXACTAMENTE una plantilla de relleno ({campo} = cualquier texto)."""
    partes = re.split(r"\{[a-z_]+\}", plantilla)
    cuerpo = ".*".join(re.escape(parte) for parte in partes)
    if admite_cola:
        cuerpo += r"(?: .*)?"  # componer_intencion agrega " Se aplica cuando: ..."
    return re.compile(cuerpo, re.DOTALL)


RELLENOS_DEL_EXTRACTOR = (
    _regex_de_plantilla(TEXTO_SIN_SIGNOS),
    _regex_de_plantilla(PLANTILLA_PROPOSITO_SIN_SIGNOS),
    _regex_de_plantilla(PLANTILLA_INTENCION_SIN_PROPOSITO, admite_cola=True),
)
```

2. En `componer_intencion` (802): `frase = PLANTILLA_INTENCION_SIN_PROPOSITO.format(nombre=nombre)`.

3. En `extraer_smell` (978-982):
```python
    else:
        signos = [TEXTO_SIN_SIGNOS]
        proposito = PLANTILLA_PROPOSITO_SIN_SIGNOS.format(nombre=nombre, categoria=categoria)
```

4. Reemplazar `_es_placeholder` (1385-1389) por:
```python
def _es_placeholder(valor):
    """True si el valor (o algun item de la lista) es EXACTAMENTE un texto de relleno del extractor."""
    textos = valor if isinstance(valor, list) else [valor]
    return any(
        patron.fullmatch(str(texto)) for texto in textos for patron in RELLENOS_DEL_EXTRACTOR
    )
```

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k Placeholder -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
grep -n "MARCAS_PLACEHOLDER" extract-refactoring-guru.py tests/*.py 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Esperado: el grep no devuelve nada, `Ran 201 tests` y `OK (skipped=1)`. `test_smells_sin_signos...`, `test_patrones_sin_secciones...` y `test_dry_run_check_rechaza_el_placeholder_en_signos` siguen en verde.

**Commit:** `git commit --only -m "fix(extractor): placeholders por coincidencia exacta con los textos de relleno que genera el propio extractor" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

---

## Tarea 6: E4, RecursionError con HTML anidado

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`

**Tests (clase nueva después de `TestCacheHtmlValidada`):**
```python
class TestHtmlHostil(BaseAislada):
    """E4: HTML con miles de niveles sin cerrar no aborta la corrida: es un problema de la pagina."""

    HOSTIL = '<!DOCTYPE html><html><body><main><article><h1 class="title">Hostil</h1>' + "<div>" * 5000 + "x"

    def huella_cache(self, cache):
        return {str(p.relative_to(cache)): p.read_bytes() for p in sorted(cache.rglob("*.html"))}

    def test_el_validador_convierte_el_recursion_error_en_un_problema(self):
        mod = cargar_extractor()
        for tipo, slug, categoria in (("patron", "strategy", "comportamiento"), ("smell", "comments", "dispensables")):
            with self.subTest(tipo=tipo):
                problemas = mod._validador_de_pagina(tipo, slug, categoria)(self.HOSTIL)
                self.assertEqual(1, len(problemas), problemas)
                self.assertIn("anidado", problemas[0])

    def test_html_hostil_de_la_red_no_se_cachea_y_se_usa_la_cache(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        antes = self.huella_cache(cache)
        destino = self.tmp / "out.json"
        with mock.patch.object(mod, "descargar", return_value=self.HOSTIL):
            codigo, out, err = self.correr_main(mod, "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, codigo, out + err)
        self.assertEqual(antes, self.huella_cache(cache), "el HTML hostil piso la cache")
        self.assertIn("no se cachea", err)
        self.assertIn("anidado", err)
        meta = json.loads(destino.read_text(encoding="utf-8"))["meta"]
        self.assertEqual(45, len(meta["origen_html"]["cache"]))
        self.no_hay_trampas()

    def test_html_hostil_en_la_cache_no_aborta_la_corrida(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        (cache / "pattern-strategy.html").write_text(self.HOSTIL, encoding="utf-8")
        destino = self.tmp / "out.json"
        codigo, out, err = self.correr_main(mod, "--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(1, codigo, out + err)
        self.assertIn("strategy", err)
        self.assertIn("anidado", err)
        self.assertFalse(destino.exists())
        self.no_hay_trampas()
```
**Rojo esperado:** el primer test lanza `RecursionError`, y los otros dos terminan con `RecursionError` en lugar de un código de salida.

**Cambios:**

1. Reemplazar `_validador_de_pagina` (1182-1189) por:
```python
PROBLEMA_HTML_ANIDADO = "el HTML esta anidado mas alla de lo que admite el parser (RecursionError)"


def _validador_de_pagina(tipo, slug, categoria):
    """Funcion html -> problemas, para validar una pagina descargada antes de cachearla.

    Un HTML anidado mas alla del limite de recursion (buscar/texto son recursivos) es un
    problema MAS de la pagina: no se cachea y se usa la cache, sin abortar la corrida.
    """
    extraer = extraer_patron if tipo == "patron" else extraer_smell

    def problemas(html):
        try:
            ficha = extraer(slug, categoria, html)
        except RecursionError:
            return [PROBLEMA_HTML_ANIDADO]
        return problemas_de_contenido(tipo, slug, ficha)

    return problemas
```

2. En `construir_catalogo`, en el bucle de patrones, reemplazar las dos líneas `origen_html[origen].append(nombre_cache)` y `patrones[slug] = extraer_patron(slug, categoria, html)` por:
```python
        try:
            patrones[slug] = extraer_patron(slug, categoria, html)
        except RecursionError:
            print("[AVISO] el HTML del patron {}: {}; se omite".format(slug, PROBLEMA_HTML_ANIDADO), file=sys.stderr)
            continue
        origen_html[origen].append(nombre_cache)
```

3. Lo mismo en el bucle de smells, con `smells[slug] = extraer_smell(slug, categoria, html)` y el mensaje `"[AVISO] el HTML del smell {}: {}; se omite"`.

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k Hostil -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Esperado: `Ran 204 tests` y `OK (skipped=1)`.

**Commit:** `git commit --only -m "fix(extractor): un HTML anidado que agota la recursión es un problema de la página, no aborta la corrida" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

---

## Tarea 7: E6, escritura atómica sobre symlinks y modo con tope 0644

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`

**Tests (añadir dentro de `TestEscrituraAtomica`):**
```python
    def test_escribir_sobre_un_symlink_conserva_el_enlace_y_actualiza_el_destino(self):
        mod = cargar_extractor()
        real_dir = self.tmp / "real"
        real_dir.mkdir()
        real = real_dir / "catalog.json"
        real.write_text('{"viejo": 1}\n', encoding="utf-8")
        enlace = self.tmp / "enlace.json"
        os.symlink(real, enlace)
        mod.escribir_json({"nuevo": 1}, enlace)
        self.assertTrue(enlace.is_symlink(), "el enlace se convirtio en archivo normal")
        self.assertEqual(str(real), os.readlink(enlace))
        self.assertEqual({"nuevo": 1}, json.loads(real.read_text(encoding="utf-8")))
        self.assertEqual(["catalog.json"], sorted(p.name for p in real_dir.iterdir()), "quedaron temporales")
        self.assertEqual(["enlace.json", "home", "real"], sorted(p.name for p in self.tmp.iterdir()))

    def test_un_destino_0666_queda_en_0644(self):
        mod = cargar_extractor()
        _directorio, destino = self.preparar()
        os.chmod(destino, 0o666)
        mod.escribir_json({"nuevo": 1}, destino)
        self.assertEqual(0o644, stat.S_IMODE(destino.stat().st_mode))

    def test_un_destino_0600_conserva_su_modo_restrictivo(self):
        mod = cargar_extractor()
        _directorio, destino = self.preparar()
        os.chmod(destino, 0o600)
        mod.escribir_json({"nuevo": 1}, destino)
        self.assertEqual(0o600, stat.S_IMODE(destino.stat().st_mode))
```
**Rojo esperado:** el test del symlink falla porque el enlace pasa a ser archivo, y el de 0666 falla porque queda en 0666. El de 0600 es de bloqueo y ya pasa.

**Cambio:** reemplazar `_escribir_atomico` (1253-1282) por lo de abajo, con `MODO_MAXIMO` como constante a nivel de módulo justo encima de la función:
```python
# Permisos maximos del catalogo y la cache: nunca mas abiertos que 0644 (un 0666
# heredado dejaria el catalogo que lee el detector escribible por cualquiera).
MODO_MAXIMO = 0o644


def _escribir_atomico(ruta, contenido):
    """Escribe `contenido` en `ruta` sin dejarla nunca a medias.

    Escribe un temporal en el MISMO directorio (mismo sistema de archivos), lo
    sincroniza a disco y lo renombra encima con os.replace (atomico en POSIX).
    Si algo falla (disco lleno, Ctrl-C) borra el temporal y deja intacto el
    archivo anterior. Si `ruta` es un symlink se escribe sobre su destino real
    (el enlace se respeta: p. ej. una config enlazada). Conserva los permisos del
    archivo previo con tope MODO_MAXIMO (0644 si es nuevo).
    """
    ruta = Path(ruta)
    if ruta.is_symlink():
        ruta = Path(os.path.realpath(ruta))
    ruta.parent.mkdir(parents=True, exist_ok=True)
    try:
        modo = stat.S_IMODE(ruta.stat().st_mode) & MODO_MAXIMO
    except FileNotFoundError:
        modo = MODO_MAXIMO
    descriptor, temporal = tempfile.mkstemp(
        prefix="." + ruta.name + ".", suffix=".tmp", dir=str(ruta.parent)
    )
    try:
        with os.fdopen(descriptor, "w", encoding="utf-8") as archivo:
            archivo.write(contenido)
            archivo.flush()
            os.fsync(archivo.fileno())
        os.chmod(temporal, modo)
        os.replace(temporal, str(ruta))
    except BaseException:
        try:
            os.unlink(temporal)
        except OSError:
            pass
        raise
```

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k EscrituraAtomica -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Esperado: `Ran 207 tests` y `OK (skipped=1)`.

**Commit:** `git commit --only -m "fix(extractor): la escritura atómica respeta symlinks y no hereda permisos más abiertos que 0644" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

---

## Tarea 8: E3, salida no escribible

Se usa el exit 1 porque el contrato ya dice que 1 significa "no se publica nada". Como la escritura es atómica, si falla no queda nada escrito.

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`

**Tests (clase nueva después de `TestEscrituraAtomica`):**
```python
class TestSalidaNoEscribible(BaseAislada):
    """E3: si no se puede escribir la salida, [ERROR] propio, exit 1 y sin traceback."""

    def bloqueo(self):
        archivo = self.tmp / "no-es-un-directorio"
        archivo.write_text("x", encoding="utf-8")
        return archivo / "sub" / "out.json"

    def test_out_bajo_un_archivo_sale_con_1_sin_traceback(self):
        cache = crear_cache_sintetica(self.tmp / "cache")
        resultado = ejecutar_aislado(self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(self.bloqueo()))
        self.assertEqual(1, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertIn("[ERROR] no se pudo escribir la salida", resultado.stderr)
        self.assertNotIn("Traceback", resultado.stderr)
        self.assertFalse((self.tmp / "versionado.json").exists())
        self.assertFalse((self.tmp / "config.json").exists())

    def test_snapshot_hacia_una_salida_no_escribible_sale_con_1(self):
        cache = self.tmp / "cache-vacia"
        cache.mkdir()
        resultado = ejecutar_aislado(
            self.tmp, "--offline", "--cache-dir", str(cache), "--snapshot", str(CATALOGO_REPO),
            "--out", str(self.bloqueo()),
        )
        self.assertEqual(1, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertIn("[ERROR] no se pudo escribir la salida", resultado.stderr)
        self.assertNotIn("Traceback", resultado.stderr)

    @unittest.skipIf(hasattr(os, "geteuid") and os.geteuid() == 0, "root ignora los permisos de directorio")
    def test_out_en_un_directorio_de_solo_lectura_sale_con_1(self):
        cache = crear_cache_sintetica(self.tmp / "cache")
        solo_lectura = self.tmp / "ro"
        solo_lectura.mkdir()
        os.chmod(solo_lectura, 0o555)
        self.addCleanup(os.chmod, solo_lectura, 0o755)
        resultado = ejecutar_aislado(
            self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(solo_lectura / "out.json")
        )
        self.assertEqual(1, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertIn("[ERROR] no se pudo escribir la salida", resultado.stderr)
        self.assertNotIn("Traceback", resultado.stderr)
```
**Rojo esperado:** el exit sale 1 por un traceback de Python, así que los asserts de `[ERROR]` y de "Traceback" fallan.

**Cambios:**

1. Antes de `servir_snapshot`, añadir:
```python
def _error_de_escritura(salida, exc):
    """[ERROR] propio cuando no se puede escribir la salida: exit 1 (no se publica nada)."""
    print("[ERROR] no se pudo escribir la salida {}: {}. No se publica nada.".format(salida, exc), file=sys.stderr)
    return 1
```

2. En `servir_snapshot`, reemplazar `escribir_json(datos, salida)` por:
```python
    try:
        escribir_json(datos, salida)
    except OSError as exc:
        return _error_de_escritura(salida, exc)
```

3. En `main`, reemplazar `escribir_json(catalogo, salida)` (1674) por:
```python
    try:
        escribir_json(catalogo, salida)
    except OSError as exc:
        return _error_de_escritura(salida, exc)
```

4. En el docstring, la línea del código 1 queda así:
```
  1  no hay catalogo valido (incompleto, vacio, con placeholders o sin snapshot) o no se pudo
     escribir la salida (p. ej. `--out` en un directorio sin permiso): no se publica nada.
```

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k NoEscribible -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Esperado: `Ran 210 tests` y `OK (skipped=1)`.

**Commit:** `git commit --only -m "fix(extractor): una salida no escribible termina con [ERROR] y exit 1, sin traceback" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

---

## Tarea 9: E2, solo la salida por defecto publica el versionado

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`, `tests/test_extract_refactoring_guru.py`

**Tests:**

1. Test nuevo en `TestRutasDePublicacion` (`tests/test_extract_robustez.py`):
```python
    def test_con_out_personalizado_no_se_publica_ni_el_versionado_ni_la_copia(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        destino = self.tmp / "out.json"
        codigo, out, err = self.correr_main(mod, "--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, codigo, out + err)
        self.assertTrue(destino.is_file())
        self.assertFalse((self.tmp / "versionado.json").exists(), "--out personalizado no debe versionar")
        self.assertFalse((self.tmp / "config.json").exists())
        self.assertIn("no se publica", out)
        self.no_hay_trampas()
```

2. Tests existentes que hay que ajustar, porque dependían de que se versionara con `--out`:
   - **`test_el_versionado_se_escribe_donde_dice_la_variable_de_entorno`:** la llamada pasa a ser `self.correr_main(mod, "--offline", "--cache-dir", str(cache))` (sin `--out`). Antes de comprobar el versionado, añadir `self.assertTrue((self.tmp / "salida-por-defecto.json").is_file(), out + err)`.
   - **`TestNoTocaElRepo.test_una_extraccion_completa_no_toca_el_catalogo_versionado_del_repo`:** `resultado = ejecutar_aislado(self.tmp, "--offline", "--cache-dir", str(cache))`, sin `--out`. La salida por defecto cae bajo el `HOME` aislado.
   - **En `tests/test_extract_refactoring_guru.py`, `test_el_catalogo_se_puede_regenerar_desde_cero`:** reemplazar las dos últimas líneas (509-510) por:
     ```python
             # Con --out personalizado la corrida es aislada: no se publica el versionado.
             self.assertFalse((self.aislado / "versionado.json").exists())
     ```
   - **`test_si_falla_el_versionado_sale_con_codigo_3`:** quitar los argumentos `"--out", str(self.aislado / "out.json"),` y dejar `self.ejecutar("--offline", "--cache-dir", str(cache), env_extra={"RG_CATALOGO_VERSIONADO": str(versionado)})`. Añadir encima el comentario `# Sin --out: solo la salida por defecto publica el versionado.`

**Rojo esperado:** el test nuevo y `test_el_catalogo_se_puede_regenerar_desde_cero` fallan, porque hoy el versionado se escribe. Los otros tres ajustes pasan antes y después del cambio.

**Cambios:**

1. Reemplazar `publicar` (1603-1626) por:
```python
def publicar(catalogo, salida):
    """Publica un catalogo YA VALIDADO en el versionado y en la copia de config.

    SOLO si la salida es la por defecto: con `--out` personalizado la corrida es aislada
    (no ensucia el arbol del repo ni desincroniza versionado y config). Devuelve 0 si todo
    se publico (o no tocaba) y EXIT_FALLO_PUBLICACION (3) si fallo algo: la salida ya esta
    escrita, pero el detector puede estar leyendo un catalogo viejo.
    """
    salida = Path(salida)
    if salida.resolve() != SALIDA_POR_DEFECTO.resolve():
        print("[INFO] salida personalizada ({}): no se publica el versionado ni la copia de config.".format(salida))
        return 0
    fallos = []
    versionado = ruta_versionado()
    try:
        if versionado.resolve() != salida.resolve():
            escribir_json(catalogo, versionado)
            print("[OK] catalogo versionado en {}".format(versionado))
    except OSError as exc:
        fallos.append("no se pudo versionar el catalogo en {}: {}".format(versionado, exc))
    if not copiar_a_config(catalogo):
        fallos.append(
            "no se pudo copiar a {}: el detector sigue leyendo el catalogo anterior".format(
                ruta_copia_config()
            )
        )
    for fallo in fallos:
        print("[ERROR] {}".format(fallo), file=sys.stderr)
    return EXIT_FALLO_PUBLICACION if fallos else 0
```

2. En la ayuda de `--out`: `help="Ruta del JSON de salida (por defecto: %(default)s). Solo con la salida por defecto se publica el versionado y la copia de config."`

3. Docstring:
   - El primer bullet de REPRODUCIBILIDAD (40-43) queda así:
     ```
     - El catalogo se escribe en la ruta que pide el plan
       (`~/Dev/api-exports/refactoring-guru/catalog.json`) y, SOLO cuando la salida es
       esa ruta por defecto, se publica ademas en el catalogo versionado dentro del repo
       (`api-exports/refactoring-guru/catalog.json`, ruta relativa a este archivo) y en la
       copia de config que lee el detector. Con `--out` personalizado se escribe solo esa
       ruta: no se ensucia el arbol del repo ni se desincronizan versionado y config.
     ```
   - Código 0: `0  catalogo valido escrito (y publicado si la salida es la por defecto), o snapshot valido servido.`
   - Código 3: `3  la salida por defecto se escribio, pero fallo publicar el versionado o la copia de config.`

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_extract_*.py' -v 2>&1 | tail -5 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Esperado: `Ran 211 tests`, `OK (skipped=1)` y `api-exports` limpio.

**Commit:** `git commit --only -m "fix(extractor): solo la salida por defecto publica el catálogo versionado y la copia de config" -- extract-refactoring-guru.py tests/test_extract_robustez.py tests/test_extract_refactoring_guru.py`

---

## Tarea 10: E1, en modo live sin red y con la caché incompleta se usa el snapshot

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`

**Tests:**

1. Clase nueva después de `TestCacheCompleta`:
```python
class TestLiveSinRed(BaseAislada):
    """E1: en live, si tras intentar la red la cache sigue incompleta, se sirve el snapshot (como offline)."""

    def correr_sin_red(self, error):
        mod = self.aislar_modulo(cargar_extractor())
        cache = self.tmp / "cache-vacia"
        cache.mkdir()
        destino = self.tmp / "out.json"
        with mock.patch.object(mod, "descargar", side_effect=error):
            codigo, out, err = self.correr_main(
                mod, "--cache-dir", str(cache), "--snapshot", str(CATALOGO_REPO), "--out", str(destino)
            )
        return codigo, out, err, destino

    def comprobar_snapshot(self, codigo, out, err, destino):
        self.assertEqual(0, codigo, out + err)
        self.assertEqual(
            json.loads(CATALOGO_REPO.read_text(encoding="utf-8")),
            json.loads(destino.read_text(encoding="utf-8")),
        )
        self.assertIn("incompleta", err.lower())
        self.assertIn("snapshot", err.lower())
        self.assertFalse((self.tmp / "versionado.json").exists(), "servir el snapshot no republica el versionado")
        self.no_hay_trampas()

    def test_live_sin_red_y_cache_vacia_sirve_el_snapshot(self):
        self.comprobar_snapshot(*self.correr_sin_red(OSError("sin red (test)")))

    def test_live_sin_httpx_y_cache_vacia_sirve_el_snapshot(self):
        self.comprobar_snapshot(*self.correr_sin_red(ModuleNotFoundError("No module named 'httpx'")))
```

2. Ajuste en `TestValidarAntesDeEscribir.test_un_catalogo_de_20_patrones_y_15_smells_no_se_escribe_en_ningun_lado`:
   - Reemplazar el comentario `# Modo live con la red caida: no entra al camino del snapshot y construye con lo que hay.` por `# Live con la red caida y la cache a medias: cae al snapshot, que aqui no existe (trampa): exit 1 sin escribir nada.`
   - Añadir al final `self.assertIn("snapshot", err.lower())`.

**Rojo esperado:** los dos tests nuevos salen con 1 ("faltan patrones: hay 0 de 22").

**Cambios:**

1. Antes de `main`, añadir:
```python
def _avisar_cache_incompleta(cache_dir, faltantes):
    print(
        "[AVISO] cache HTML incompleta en {}: faltan {} de {} paginas (p. ej. {}); "
        "se usa el snapshot versionado.".format(
            cache_dir, len(faltantes), len(paginas_esperadas()), ", ".join(faltantes[:3])
        ),
        file=sys.stderr,
    )
```

2. En `main`:
   - Reemplazar el bloque `if args.offline: ... return servir_snapshot(snapshot, salida)` por:
     ```python
         if args.offline:
             faltantes = paginas_faltantes(cache_dir)
             if faltantes:
                 _avisar_cache_incompleta(cache_dir, faltantes)
                 return servir_snapshot(snapshot, salida)
     ```
   - Inmediatamente después de `problemas = problemas_del_catalogo(catalogo)` (y antes de `if problemas:`), insertar:
     ```python
         if problemas and not args.offline:
             faltantes = paginas_faltantes(cache_dir)
             if faltantes:
                 # Live sin red (o sin httpx) y la cache sigue incompleta tras intentarlo:
                 # mismo camino que --offline (snapshot), no un exit 1.
                 _avisar_cache_incompleta(cache_dir, faltantes)
                 return servir_snapshot(snapshot, salida)
     ```
   - El comentario de 1640-1642 queda así: `# Sin red y con la cache incompleta no se puede construir el catalogo: se usa el snapshot versionado (en --offline de entrada; en live, tras intentar la red). Si tampoco esta, se dice claro y se sale con 1 en vez de escribir un catalogo vacio.`

3. El segundo bullet de REPRODUCIBILIDAD (44-48) del docstring queda así:
```
- Con la cache HTML incompleta (falta alguna de las 45 paginas) se usa ese catalogo
  versionado como SNAPSHOT (se avisa por stdout/stderr) y se sale con 0: en `--offline`
  de entrada, y en modo live cuando, tras intentar la red (sin red o sin httpx), la cache
  sigue incompleta y el catalogo construido no es valido. Sin cache Y sin snapshot se sale
  con 1 y un mensaje claro: nunca se escribe un catalogo vacio. Servir el snapshot no
  republica el versionado ni la copia de config.
```

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k "LiveSinRed or 20_patrones" -v 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -3 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt
git status --short -- api-exports
```
Si `-k` no acepta "or", hay que correr dos veces: `-k LiveSinRed` y `-k 20_patrones`. Esperado: `Ran 213 tests` y `OK (skipped=1)`.

**Commit:** `git commit --only -m "fix(extractor): en modo live sin red y con caché incompleta sirve el snapshot como en offline" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

---

## Tarea 11: verificación final (sin cambios de código)

Todo se anota en `verificacion.txt`.

1. Suite completa:
   `python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -4 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt`
   Esperado: `Ran 213 tests` y `OK (skipped=1)`.
2. Validación del catálogo:
   `python3 extract-refactoring-guru.py --dry-run-check --out api-exports/refactoring-guru/catalog.json 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt`
   Esperado: `RESULTADO: OK (22 patrones, 23 smells)` y `exit=0`.
3. Smoke del auditor:
   `python3 audit-ecosistema-patrones.py --dry-run --limit 0 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt`
   Esperado: `exit=1`.
4. Fuzzer:
   `red-team-fuzzer . 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt`
5. Detector principal:
   `./universal-pattern-detector --with-semgrep --base 8ef8e01 . 2>&1 | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt`
   Reportar el exit tal cual. Cualquier hallazgo ALTO o MEDIO en líneas tocadas por este plan se reporta en `verificacion.txt` y NO se corrige fuera de alcance.
6. Estado del repo:
   `git status --short -- api-exports` (tiene que salir vacío) y `git log --oneline 8ef8e01..HEAD` (10 commits), ambos con `tee -a`.
7. Commit de la carpeta de plan y verificación:
   `git add .superpowers/minimax/rg-m7-auditor-extractor-bordes/plan.md .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt && git commit --only -m "chore(patrones): plan y verificación de rg-m7-auditor-extractor-bordes" -- .superpowers/minimax/rg-m7-auditor-extractor-bordes/plan.md .superpowers/minimax/rg-m7-auditor-extractor-bordes/verificacion.txt`

**Aceptación:**
- Suite en 213 OK (skipped=1).
- `--dry-run-check` sale con exit 0.
- Los exit del fuzzer y del detector quedan registrados.
- `api-exports` sigue limpio.
- Hay 10 commits de fix más 1 de chore.

## Fuera de alcance
- **URLs en el Markdown del auditor:** GFM las autoenlaza, pero el enlace muestra su propio destino y no puede engañar. Neutralizarlas rompería los enlaces legítimos a refactoring.guru.
- **Cabecera del reporte:** las rutas `Manifiesto` y `Detector` las controla el operador y se dejan sin `_md`.
- **Textos de AVISO por stderr del auditor:** no se sanean. No son Markdown.
- **Si `~/Dev/muni` o `~/Dev/personal` fueran ellos mismos symlinks fuera de `~/Dev`:** todos los repos descubiertos se rechazarían con AVISO, igual que hoy se rechaza una entrada del manifiesto en esa situación. Hoy no hay symlinks ahí; lo verifiqué.
- **RecursionError en páginas de índice cacheadas:** afectaría a `slugs_del_indice` y `avisar_indice`. Esas páginas nunca se descargan, y solo pueden llegar si alguien controla la caché.
- **Bucles de symlinks en el destino del extractor:** terminan como `OSError` y entran por el camino `[ERROR]` de E3.
- **Otros archivos:** `universal-pattern-detector`, `pattern-detector.py` y sus tests (otro frente), y `api-exports/` a mano.

PLAN_LISTO
