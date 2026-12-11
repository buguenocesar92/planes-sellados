# Plan: rg-auditor, exit code, cobertura A4 y pruebas de comportamiento

## Reglas generales
- Directorio de trabajo: `/home/cesar/Dev/worktrees/rg-auditor` (rama `feature/rg-auditor`, HEAD f1cf612).
- No hacer push ni merge. Prohibido `--force`, `reset --hard`, `stash`, `checkout --` y `restore`.
- Un commit por tarea: `git commit --only -m "..." -- <rutas>`. Mensajes en español, sin atribución a IA.
- Tocar solo `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py` y `tests/test_catalogos_sincronizados.py`.
- No tocar `extract-refactoring-guru.py`, `pattern-detector.py`, `universal-pattern-detector`, `tests/test_extract_*.py`, `tests/test_detector_*.py` ni `api-exports/`.
- No introducir la cadena `git` entre comillas en `audit-ecosistema-patrones.py`. Tampoco tocar M2 (escape Markdown/HTML) ni M3 (`_dentro_de`).
- La suite reescribe `api-exports/refactoring-guru/catalog.json`: no lo stagees ni lo reviertas.
- Suite: `python3 -m unittest discover -s tests -p 'test_*.py'` (sin `-t .`). Baseline: 110 OK.
- Toda verificación termina en `2>&1 | tee -a .superpowers/minimax/rg-auditor-exit-y-cobertura/verificacion.txt`.
- El primer paso es crear ese directorio con `mkdir -p`.

## Diagnóstico
- **A5 (real).**
  - `audit-ecosistema-patrones.py:861-872`: el bucle convierte cada error en `fila_error` y sigue.
  - `audit-ecosistema-patrones.py:906`: `main` termina con `return 0` incondicional.
  - El docstring `:18` dice "0 si todo bien (incluso si algún repo falló...), 1 en uso, 2 export".
  - `--detector /no/existe` da avisos, una fila `error:` por repo y exit 0.
  - El código 1 del detector (hallazgos ALTO) se absorbe en `ejecutar_detector:424-429`. Solo es fallo si no hay JSON interpretable.
  - Códigos libres: 1 (uso) y 2 (export) están ocupados, así que se usa **3**.
- **A4 (real a medias).**
  - `audit-ecosistema-patrones.py:48` define `MAX_ITEMS_SOLICITADOS = 5000` y `:415` lo pasa como `--max-smells`.
  - `_patron_celda` (`:577`) declara "(muestra N/total)" y `truncado` se calcula en `:538`.
  - Los tests de las líneas 354-380 solo truncan con `AUDIT_STUB_MAX_SMELLS=10`, no con el tope real.
  - Nadie verifica que el tope sea 5000 ni el caso `total` 7395 con 5000 items.
  - El detector real (`universal-pattern-detector:1550-1555`) NO expone conteo por patrón. No se pide ni se modifica el detector; se deja anotado.
- **Cobertura 5.** `tests/test_audit_ecosistema.py:683-686` (`test_el_auditor_no_invoca_git`) hace `assertNotIn('"git"', fuente)`. No detecta `["g"+"it"]` ni una variable.
- **Cobertura 6.** `tests/test_catalogos_sincronizados.py:22-23` hace `skipTest` si falta el operativo. En silencio, el requisito queda sin comprobar.
- Un test existente rompe con el cambio de A5: `test_repo_inexistente_y_detector_con_error_se_avisa_y_se_sigue` (`:387-407`). Usa `AUDIT_STUB_EXIT=2` sin payload, así que TODOS los repos fallan y hoy asserta 0. La Tarea 1 lo corrige.

## Decisión A5
- Exit 3 solo si hay al menos 1 repo y TODAS las filas son error.
- Si fallan algunos, sigue siendo 0, porque el contrato documentado dice "incluso si algún repo falló". Ya se delata con `AVISO` en stderr, la fila `error:` y el campo `error` del JSON.
- Con cero repos (manifiesto ausente o `--limit 0`) también 0. Ya hay `AVISO` y no hubo fallo de auditoría.
- Exit 1 del detector (hallazgos) sigue siendo un resultado válido, no un error.
- Precedencia: si falla el export, se mantiene 2 (retorno temprano). Si no, 3 cuando todos fallaron.
- Se imprime en stderr `ERROR: no se pudo auditar ningún repo (N con error)`.

## Tarea 1: exit 3 cuando ningún repo se pudo auditar
Archivos: `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`.

**Tests primero.** Agregar la clase antes de `class TestSoloLectura`:
```python
class TestSalidaSinAuditar(BaseAuditor):
    """A5: si no se audita NINGÚN repo el exit code lo delata (3)."""

    def test_detector_inexistente_en_todos_los_repos_sale_con_3(self):
        self.crear_repo("repo-a")
        self.crear_repo("repo-b")
        self.crear_manifiesto({
            "repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]},
            "repo-b": {"path": "repo-b", "tags": ["muni", "python"]},
        })
        proc = self.correr("--dry-run", "--sin-escaneo", "--detector", "/no/existe/detector")
        self.assertEqual(proc.returncode, 3, f"stderr: {proc.stderr}")
        self.assertNotIn("Traceback", proc.stderr)
        self.assertIn("no se pudo auditar ningún repo", proc.stderr)
        self.assertEqual(len(_filas(proc.stdout)), 2, proc.stdout)

    def test_todos_los_repos_con_ruta_inexistente_sale_con_3(self):
        self.crear_manifiesto({"repo-roto": {"path": "no-existe", "tags": ["muni", "laravel"]}})
        proc = self.correr("--dry-run", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload())})
        self.assertEqual(proc.returncode, 3, f"stderr: {proc.stderr}")

    def test_json_sigue_siendo_valido_con_exit_3(self):
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        proc = self.correr("--dry-run", "--json", "--sin-escaneo", "--detector", "/no/existe")
        self.assertEqual(proc.returncode, 3, f"stderr: {proc.stderr}")
        datos = json.loads(proc.stdout)
        self.assertTrue(datos["repos"][0]["error"])

    def test_si_solo_algunos_fallan_el_exit_sigue_en_0(self):
        self.crear_repo("repo-ok")
        self.crear_manifiesto({
            "repo-roto": {"path": "no-existe", "tags": ["muni", "laravel"]},
            "repo-ok": {"path": "repo-ok", "tags": ["muni", "laravel"]},
        })
        proc = self.correr("--dry-run", "--sin-escaneo",
                           env_extra={"AUDIT_STUB_PAYLOAD": json.dumps(_payload())})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        self.assertIn("AVISO: repo-roto", proc.stderr)

    def test_sin_repos_no_es_error(self):
        proc = self.correr("--dry-run", "--sin-escaneo")  # manifiesto ausente, cero repos
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")

    def test_el_exit_1_del_detector_con_json_valido_no_cuenta_como_fallo(self):
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        proc = self.correr("--dry-run", "--sin-escaneo", env_extra={
            "AUDIT_STUB_PAYLOAD": json.dumps(_payload()), "AUDIT_STUB_EXIT": "1"})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
```
Además, en `test_repo_inexistente_y_detector_con_error_se_avisa_y_se_sigue` (`:387`), cambiar la aserción `:402` a `self.assertEqual(proc.returncode, 3, ...)`. Agregar el comentario: "todos fallan: sin payload y con exit 2 ningún repo se audita".

**Rojo esperado:** los tests 1, 2 y 3 fallan con `3 != 0`. El test modificado de `:402` también falla (`3 != 0`).

**Cambios en `audit-ecosistema-patrones.py`:**
1. Docstring `:18-19`. Reemplazar por:
   `Salida: 0 si se auditó al menos un repo (aunque otros fallaran y se reportaran como AVISO/fila error) o si no había repos; 1 en error de uso; 2 si se pidió exportar y no se pudo escribir; 3 si había repos y NINGUNO se pudo auditar. El exit 1 del detector (hallazgos) no es error del auditor.`
2. En `main`, después del bucle (tras `:872`):
   `todos_fallaron = bool(filas) and all(f.error for f in filas)`
3. Reemplazar el `return 0` final (`:906`):
```python
    if todos_fallaron:
        print(
            f"ERROR: no se pudo auditar ningún repo ({len(filas)} con error)",
            file=sys.stderr,
        )
        return 3
    return 0
```
   El `return 2` del export (`:902`) queda intacto y con precedencia.

**Verificación:**
- `python3 -m unittest tests.test_audit_ecosistema.TestSalidaSinAuditar tests.test_audit_ecosistema.TestRobustez 2>&1 | tee -a .superpowers/minimax/rg-auditor-exit-y-cobertura/verificacion.txt` → OK.
- `python3 audit-ecosistema-patrones.py --dry-run --sin-escaneo --manifest <tmp> --detector /no/existe; echo EXIT=$? 2>&1 | tee -a ...` → `EXIT=3`.
- Suite completa: 116 tests OK (110 + 6).

**Criterios:** no aparece `"git"` en el auditor; ningún otro test cambia; M2 y M3 intactos.
**Commit:** `git commit --only -m "fix(auditor): salir con 3 cuando ningún repo se pudo auditar" -- audit-ecosistema-patrones.py tests/test_audit_ecosistema.py`

## Tarea 2: fijar el comportamiento declarado de A4 (total mayor que el tope)
Archivos: `tests/test_audit_ecosistema.py` solamente. No cambia código del auditor.

**Cambio en el stub** (`STUB_DETECTOR`). Antes de `sys.stdout.write`, dentro de `if payload:`, agregar:
```python
    total_forzado = os.environ.get("AUDIT_STUB_TOTAL")
    if total_forzado:
        datos["total"] = int(total_forzado)
```
Agregar `env.pop("AUDIT_STUB_TOTAL", None)` en `BaseAuditor.correr`, junto a los otros `pop`. Actualizar el docstring del stub con una línea sobre `AUDIT_STUB_TOTAL`.

**Tests** (dentro de `TestPatronMasUrgente`, usando `self._una_fila`):
```python
    def test_con_mas_hallazgos_que_el_tope_se_declara_la_muestra_y_se_pide_el_tope(self):
        """A4: total (7395) > items entregados. El ranking es sobre la muestra y se DECLARA."""
        registro = self.base / "invocaciones.log"
        fila, _ = self._una_fila(
            _payload_mas_de_50(),
            env_extra={"AUDIT_STUB_TOTAL": "7395", "AUDIT_STUB_LOG": str(registro)},
        )
        self.assertEqual(fila[3], "7395")
        self.assertIn("(muestra 120/7395)", fila[5])
        self.assertTrue(fila[5].startswith(PATRON_B), fila[5])  # urgente sobre la muestra recibida
        linea = registro.read_text(encoding="utf-8").strip().splitlines()[0]
        self.assertIn("--max-smells 5000", linea)

    def test_json_con_total_mayor_que_el_tope_declara_truncado_y_conteos(self):
        self.crear_repo("repo-a")
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "laravel"]}})
        proc = self.correr("--dry-run", "--json", "--sin-escaneo", env_extra={
            "AUDIT_STUB_PAYLOAD": json.dumps(_payload_mas_de_50()),
            "AUDIT_STUB_TOTAL": "7395"})
        self.assertEqual(proc.returncode, 0, f"stderr: {proc.stderr}")
        repo = json.loads(proc.stdout)["repos"][0]
        self.assertTrue(repo["truncado"])
        self.assertEqual(repo["smells"], 7395)
        self.assertEqual(repo["hallazgos_recibidos"], 120)

    def test_sin_truncamiento_la_celda_no_lleva_aviso_de_muestra(self):
        fila, _ = self._una_fila(_payload_mas_de_50())  # total 120 == items 120
        self.assertNotIn("muestra", fila[5])
```
Estos tests pasan en verde de inmediato: son tests de caracterización que fijan lo declarado, no de bug. Es lo esperado y debe anotarse así en la verificación. Para confirmar que muerden, el implementador puede cambiar TEMPORALMENTE `MAX_ITEMS_SOLICITADOS` a 50 y comprobar que el primer test falla. Luego debe revertirlo SIN commitearlo, editando de vuelta a mano (sin `restore` ni `checkout`).

**Nota para el commit y el reporte:** el detector no expone conteo por patrón (`universal-pattern-detector:1553-1554`). Si en el futuro agrega `por_patron`, el auditor debería usarlo en `_mas_urgente`/`_contar_patrones`. Hoy queda como limitación declarada.

**Verificación:** `python3 -m unittest tests.test_audit_ecosistema.TestPatronMasUrgente 2>&1 | tee -a ...` → 6 tests OK; suite 119 OK.
**Commit:** `git commit --only -m "test(auditor): fijar la declaración de muestra cuando total supera el tope pedido" -- tests/test_audit_ecosistema.py`

## Tarea 3: prueba de comportamiento para "el auditor no invoca git"
Archivos: `tests/test_audit_ecosistema.py`. Reemplazar `test_el_auditor_no_invoca_git` (`:683-686`) por el bloque siguiente. El stub es Python puro y no usa git. `crear_repo` usa git real ANTES, con el PATH normal.

```python
    def _path_con_git_espia(self):
        """Dir con un `git` falso que registra cada invocación; devuelve (PATH, registro)."""
        espia = self.base / "bin-espia"
        espia.mkdir()
        registro = self.base / "git-invocado.log"
        script = espia / "git"
        script.write_text(
            '#!/bin/sh\necho "$@" >> "%s"\nexit 0\n' % registro, encoding="utf-8")
        script.chmod(0o755)
        return str(espia) + os.pathsep + os.environ.get("PATH", ""), registro

    def test_el_espia_de_git_detecta_una_invocacion_indirecta(self):
        """Control: el espía registra incluso un git invocado por variable (lo que el grep no vería)."""
        path, registro = self._path_con_git_espia()
        env = dict(os.environ, PATH=path)
        codigo = 'import subprocess; g = "gi" + "t"; subprocess.run([g, "--version"])'
        subprocess.run([sys.executable, "-c", codigo], env=env, check=True)
        self.assertTrue(registro.exists() and registro.read_text().strip())

    def test_el_auditor_no_invoca_git(self):
        path, registro = self._path_con_git_espia()
        self.crear_repo("repo-a")  # git real, antes del PATH espía
        self.crear_manifiesto({"repo-a": {"path": "repo-a", "tags": ["muni", "python"]}})
        destino = self.base / "reporte.md"
        for args in (("--dry-run", "--sin-escaneo"),
                     ("--dry-run", "--json", "--sin-escaneo"),
                     ("--export", str(destino), "--sin-escaneo"),
                     ("--dry-run",)):  # con escaneo
            proc = self.correr(*args, env_extra={
                "PATH": path, "AUDIT_STUB_PAYLOAD": json.dumps(_payload())})
            self.assertEqual(proc.returncode, 0, f"{args}: {proc.stderr}")
        self.assertFalse(registro.exists(), "el auditor invocó git: "
                         + (registro.read_text() if registro.exists() else ""))
```
- El `PATH` va en `env_extra` (el `env` de `correr` hace `update`).
- **Rojo:** no hay rojo natural, porque el auditor hoy no invoca git. El test de control demuestra que el espía detecta invocaciones por variable. El grep original no las detectaba.
- Se elimina el grep de `'"git"'` y `"'git'"` del test.
- **Verificación:** `python3 -m unittest tests.test_audit_ecosistema.TestSoloLectura 2>&1 | tee -a ...` → OK; suite 120 OK.
- **Commit:** `git commit --only -m "test(auditor): comprobar por comportamiento que no invoca git" -- tests/test_audit_ecosistema.py`

## Tarea 4: catálogos sincronizados sin omisión silenciosa
Archivo: `tests/test_catalogos_sincronizados.py`. Reescribir.

**Decisión:** se hacen las dos cosas.
- **Hermético:** una función `comparar_catalogos` con tests sobre catálogos temporales. Se ejecuta siempre y fija el requisito aunque la máquina no tenga el operativo.
- **Máquina:** el test del operativo real ahora acepta la ruta por la variable `CATALOGO_OPERATIVO`. Si falta, se omite con mensaje claro, pero con `CATALOGO_OPERATIVO_OBLIGATORIO=1` FALLA. Así CI no se salta el requisito.
- Falla de forma explícita en CI, y en la máquina local se omite con instrucciones.

```python
#!/usr/bin/env python3
"""El catálogo versionado y el operativo deben tener el MISMO conjunto de slugs.

Dos niveles:
  * Hermético (siempre corre): `comparar_catalogos` con catálogos temporales.
  * Máquina: compara el versionado con el operativo real. Variables de entorno:
      CATALOGO_OPERATIVO=<ruta>          operativo a comparar (por defecto
                                         ~/.config/universal-pattern-detector/refactoring_guru_catalog.json)
      CATALOGO_OPERATIVO_OBLIGATORIO=1   si falta el operativo el test FALLA en vez de omitirse (usar en CI)

    CATALOGO_OPERATIVO=/ruta/al/operativo.json CATALOGO_OPERATIVO_OBLIGATORIO=1 \\
        python3 -m unittest discover -s tests -p 'test_catalogos_sincronizados.py'
"""

import json
import os
import tempfile
import unittest
from pathlib import Path

REPO = Path(__file__).resolve().parent.parent
VERSIONADO = REPO / "api-exports" / "refactoring-guru" / "catalog.json"
OPERATIVO_POR_DEFECTO = Path.home() / ".config" / "universal-pattern-detector" / "refactoring_guru_catalog.json"


def comparar_catalogos(versionado: dict, operativo: dict) -> list[str]:
    """Diferencias de slugs en `patrones` y `smells`; lista vacía si coinciden."""
    problemas = []
    for clave in ("patrones", "smells"):
        a, b = set(versionado.get(clave, {})), set(operativo.get(clave, {}))
        if a - b:
            problemas.append(f"{clave}: solo en versionado {sorted(a - b)}")
        if b - a:
            problemas.append(f"{clave}: solo en operativo {sorted(b - a)}")
    return problemas


def _escribir(dirpath: Path, nombre: str, datos: dict) -> Path:
    ruta = dirpath / nombre
    ruta.write_text(json.dumps(datos), encoding="utf-8")
    return ruta


class TestCompararCatalogos(unittest.TestCase):
    """Hermético: no depende del estado de la máquina."""

    def test_catalogos_iguales_no_dan_diferencias(self):
        cat = {"patrones": {"a": {}, "b": {}}, "smells": {"x": {}}}
        self.assertEqual(comparar_catalogos(cat, json.loads(json.dumps(cat))), [])

    def test_slug_faltante_en_cualquier_lado_se_reporta(self):
        v = {"patrones": {"a": {}, "b": {}}, "smells": {"x": {}}}
        o = {"patrones": {"a": {}}, "smells": {"x": {}, "y": {}}}
        problemas = comparar_catalogos(v, o)
        self.assertIn("patrones: solo en versionado ['b']", problemas)
        self.assertIn("smells: solo en operativo ['y']", problemas)

    def test_el_orden_de_los_slugs_no_importa(self):
        v = {"patrones": {"a": {}, "b": {}}, "smells": {}}
        o = {"patrones": {"b": {}, "a": {}}, "smells": {}}
        self.assertEqual(comparar_catalogos(v, o), [])

    def test_compara_desde_archivos_temporales(self):
        with tempfile.TemporaryDirectory() as d:
            ruta = Path(d)
            v = _escribir(ruta, "v.json", {"patrones": {"a": {}}, "smells": {}})
            o = _escribir(ruta, "o.json", {"patrones": {"a": {}, "z": {}}, "smells": {}})
            problemas = comparar_catalogos(
                json.loads(v.read_text(encoding="utf-8")), json.loads(o.read_text(encoding="utf-8")))
        self.assertEqual(problemas, ["patrones: solo en operativo ['z']"])


class TestCatalogosSincronizados(unittest.TestCase):
    """Máquina: versionado vs operativo real."""

    def test_versionado_y_operativo_tienen_los_mismos_slugs(self):
        self.assertTrue(VERSIONADO.is_file(), f"falta el catálogo versionado {VERSIONADO}")
        operativo = Path(os.environ.get("CATALOGO_OPERATIVO") or OPERATIVO_POR_DEFECTO)
        if not operativo.is_file():
            mensaje = (f"no existe el catálogo operativo {operativo}: el requisito NO se comprobó. "
                       "Apúntalo con CATALOGO_OPERATIVO=<ruta>.")
            if os.environ.get("CATALOGO_OPERATIVO_OBLIGATORIO") == "1":
                self.fail(mensaje)
            self.skipTest(mensaje)
        problemas = comparar_catalogos(
            json.loads(VERSIONADO.read_text(encoding="utf-8")),
            json.loads(operativo.read_text(encoding="utf-8")))
        self.assertEqual(problemas, [], "catálogos desincronizados:\n" + "\n".join(problemas))


if __name__ == "__main__":
    unittest.main()
```
- **Rojo:** `comparar_catalogos` no existe todavía en el módulo. Antes de reescribir, los 4 tests nuevos no existen; al correr primero solo la clase hermética en un archivo nuevo daría `NameError`. En la práctica el rojo es no tener los tests. Se admite verde directo, anotándolo en la verificación.
- **Verificación:**
  - `python3 -m unittest tests.test_catalogos_sincronizados -v 2>&1 | tee -a ...` → 5 tests; con el operativo presente, OK.
  - `CATALOGO_OPERATIVO=/no/existe CATALOGO_OPERATIVO_OBLIGATORIO=1 python3 -m unittest tests.test_catalogos_sincronizados 2>&1 | tee -a ...` → FAIL con el mensaje (y el hermético en OK).
  - Sin la variable obligatoria y con ruta inexistente → `skipped`.
  - Suite: 124 OK (1 skip solo si falta el operativo).
- **Commit:** `git commit --only -m "test(catalogos): comparación hermética y falla explícita del operativo en CI" -- tests/test_catalogos_sincronizados.py`

## Tarea 5 (final): verificación completa
1. `python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-auditor-exit-y-cobertura/verificacion.txt` → todo OK, 110 + 14 = 124 tests. Sin staging de `api-exports/refactoring-guru/catalog.json`.
2. `red-team-fuzzer . 2>&1 | tee -a ...` → registrar el resultado y el exit code (`echo EXIT=${PIPESTATUS[0]}`).
3. `./universal-pattern-detector --with-semgrep --base f1cf612 . 2>&1 | tee -a ...; echo EXIT=${PIPESTATUS[0]} | tee -a ...` → registrar el exit code. Es solo registro, no un fallo del plan: el exit 1 del detector significa hallazgos. Cualquier hallazgo nuevo en los 3 archivos del alcance debe corregirse antes de dar por cerrado.
4. `git status --short` → solo `api-exports/refactoring-guru/catalog.json` sin stagear y `.superpowers/` sin seguimiento.
5. `git log --oneline f1cf612..HEAD` → 4 commits (T1-T4).
6. Hacer commit de `verificacion.txt` solo si el repo ya versiona esa carpeta; si no, dejarlo sin seguimiento.

## Fuera de alcance
- Modificar el detector para exponer `por_patron`.
- Cambiar `extract-refactoring-guru.py`, `pattern-detector.py`, `api-exports/` o tests `test_extract_*`/`test_detector_*`.
- Que "algunos fallan" cambie el exit code (decisión documentada: se mantiene 0).
- Tocar M2 (escape) y M3 (`_dentro_de`).
- Subir a CI la variable `CATALOGO_OPERATIVO_OBLIGATORIO`: solo se documenta.

PLAN_LISTO
