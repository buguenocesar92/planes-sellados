# Plan: robustez del extractor de Refactoring Guru (rg-extractor-robustez)

## Reglas generales
- Directorio de trabajo: `/home/cesar/Dev/worktrees/rg-extractor` (rama `feature/rg-extractor`, HEAD inicial `f1cf612`). Ejecuta todos los comandos desde ahí, con rutas relativas a esa raíz.
- Haz exactamente lo que dice el plan. Si una salida no coincide con la esperada, **detente y repórtalo** sin improvisar. Si un hook de seguridad bloquea una edición, copia su mensaje literal en `verificacion.txt` y detente.
- No hagas `push` ni `merge`. No uses `--force`, `reset --hard`, `stash`, `checkout --`, `restore` ni `commit --amend`.
- Solo puedes tocar `extract-refactoring-guru.py`, `tests/test_extract_refactoring_guru.py`, `tests/test_extract_robustez.py` (nuevo) y `.superpowers/minimax/rg-extractor-robustez/verificacion.txt`. No toques `universal-pattern-detector`, `pattern-detector.py`, `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`, `tests/test_detector_*.py` ni `tests/test_catalogos_sincronizados.py`. **Nunca** edites a mano `api-exports/refactoring-guru/catalog.json`.
- Un commit por tarea: `git commit --only -m "<mensaje en español>" -- <rutas>`. Un archivo nuevo debe pasar primero por `git add <archivo>`. Los mensajes van sin atribución a IA ni líneas `Co-Authored-By`.
- Registro: `V=.superpowers/minimax/rg-extractor-robustez/verificacion.txt`. Si tu shell no conserva variables entre comandos, escribe la ruta completa. Cada verificación se registra con este formato:
  `{ <comando> ; echo "exit=$?"; } 2>&1 | tee -a "$V"`
- Comando de la suite completa (**sin** `-t .`, porque `tests/` no tiene `__init__.py`): `python3 -m unittest discover -s tests -p 'test_*.py'`.
- **PROHIBIDO correr la suite completa antes de cerrar la Tarea 1.** Hoy la suite reescribe `api-exports/refactoring-guru/catalog.json`, porque los tests de determinismo y regeneración usan la caché real y `main` escribe el versionado.

Antes de empezar:
```bash
cd /home/cesar/Dev/worktrees/rg-extractor
git log --oneline -1
git status --short
mkdir -p .superpowers/minimax/rg-extractor-robustez
V=.superpowers/minimax/rg-extractor-robustez/verificacion.txt
{ git log --oneline -1; sha256sum api-exports/refactoring-guru/catalog.json; } 2>&1 | tee -a "$V"
```
Lo esperado: HEAD empieza por `f1cf612` y `git status --short` no muestra nada. Guarda el sha256 del catálogo versionado como **SHA_INICIAL**: debe seguir igual al final de cada tarea.

## Diagnóstico
Todas las líneas son de `extract-refactoring-guru.py` en `f1cf612`, salvo que se indique otro archivo.

- **A1. Escribe antes de validar, con umbrales débiles.**
  - `main` escribe la salida en `:1399-1400`, después el VERSIONADO en `:1404-1409` (`CATALOGO_VERSIONADO`, `:87`) y después copia a `~/.config` en `:1426-1427`.
  - La completitud recién se mira en `:1429-1436`, con `< 20` patrones y `< 15` smells. Antes ya imprimió `[OK] catalogo escrito` (`:1417-1424`).
  - `validar_catalogo` usa los mismos umbrales en `:1248` (`< 20`) y `:1257` (`< 15`). Los conjuntos reales son 22 (`PATRONES`, `:99-122`) y 23 (`SMELLS`, `:124-148`).
  - Resultado: con 20/15 sale 0, y con menos igual deja los tres archivos pisados.
- **A2. El validador solo mira claves.**
  - En patrones exige `nombre`, `intencion` y `url` no vacíos (`:1263`) y que existan las claves de `conveniencia` (`:1270-1274`). En smells mira la url, la categoría y que existan las claves (`:1278-1299`). No mira `nombre`, `signos` ni `proposito`.
  - El parser inventa texto de relleno:
    - `extraer_smell`, `:937-941`: "El sitio no publica una sección de signos y síntomas…".
    - `componer_intencion`, `:761`: "…sirve para resolver un problema de estructura.".
    - `conveniencia_derivada`, `:827-829`: con `aplicabilidad` vacía devuelve `conveniente_si = []`.
  - Lo reproduje: `extraer_patron("bridge", …, "<main><article><h1 class=title>Bridge</h1>…")` da `proposito/problema/solucion/aplicabilidad` vacíos y una `intencion` de relleno, y el validador actual lo aprueba.
- **A3. Basta un HTML para dar la caché por buena.** `_tiene_cache` (`:1197-1202`) devuelve True con un solo archivo. En `:1380`, una caché a medias no va al snapshot. Construye un catálogo parcial que A1 escribe encima del versionado. El docstring (`:44-47`) promete el snapshot si la caché está incompleta.
- **A6. Un fallo de la copia a config sale con 0.** `copiar_a_config` (`:1205-1219`) devuelve False y `main` (`:1427`) ignora ese valor y termina en `return 0` (`:1437`). La copia a config es lo primero que lee el detector (`universal-pattern-detector:272`), así que este se queda con un catálogo viejo. Un fallo al versionar (`:1408-1409`) también solo avisa.
- **A7. Escritura no atómica.**
  - `escribir_json` (`:1179-1186`) usa `write_text` directo sobre un archivo versionado en git.
  - `copiar_a_config` usa `shutil.copy2` (`:1209`), también en el sitio, sobre el archivo que lee el detector.
  - Un Ctrl-C o un disco lleno dejan JSON truncado.
- **A8. Caché sin validar y fallo de red no declarado.**
  - `obtener_html` cachea cualquier respuesta 200 (`:1052`) y `guardar_cache` no valida nada (`:1026-1032`). Una página de error queda cacheada para siempre.
  - El primer fallo de red apaga el modo en vivo (`:1050`). Solo se avisa por stderr; `meta` (`:1165-1172`) no lo dice.
- **A9. El índice del sitio no se consulta.** La caché real tiene `design-patterns.html`, `smells.html` y `smells-index.html`, y ningún código los lee. Hoy no hay deriva: lo verifiqué parseando la barra lateral, que lista exactamente los 22 y los 23.
- **Rutas fijas a esta máquina** (`:79-81`): `/home/cesar/...`. El detector usa `Path.home()` (`universal-pattern-detector:272-273`).
- **Tests de `tests/test_extract_refactoring_guru.py`:**
  1. `test_el_extractor_tolera_el_fallo_de_la_copia_de_config` (`:496-506`) es vacuo: con `--out` temporal, `main` nunca llama a `copiar_a_config` (condición de `:1426`).
  2. `test_estructura_minima_del_catalogo` (`:216`, `:218`) repite los umbrales 20/15.
  3. `test_reverse_api_es_opcional_y_no_rompe_la_extraccion` (`:560-576`) usa `--offline`, y `ejecutar_reverse_api` vuelve en `:1068-1073`. Nunca ejecuta `subprocess` (`:1084-1123`).
  4. Tests que dependen de esta máquina:
     - `test_dry_run_check_devuelve_cero_con_catalogo_valido` (`:430-439`) valida `SALIDA_POR_DEFECTO`, una ruta absoluta de esta máquina.
     - `test_determinismo_en_modo_offline` (`:465-479`) y `test_el_catalogo_se_puede_regenerar_desde_cero` (`:481-494`) usan `CACHE_POR_DEFECTO`, la caché real. Sin ella caen al snapshot y lo comparan consigo mismo.
  5. Efecto colateral: esos tests corren con `--out` temporal, y `main` (`:1405-1406`) escribe igual `CATALOGO_VERSIONADO`. Cambia `meta.generado` y deja el árbol sucio.

## Tarea 1: rutas de publicación configurables y suite hermética (infraestructura; cubre los ítems 4 y 5)

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py` (nuevo), `tests/test_extract_refactoring_guru.py`.

**Contrato:**
- `CACHE_POR_DEFECTO = Path.home()/"Dev"/"api-exports"/"refactoring-guru"/"cache"`.
- `SALIDA_POR_DEFECTO = Path.home()/"Dev"/"api-exports"/"refactoring-guru"/"catalog.json"`.
- `COPIA_CONFIG = Path.home()/".config"/"universal-pattern-detector"/"refactoring_guru_catalog.json"`.
- `ENV_VERSIONADO = "RG_CATALOGO_VERSIONADO"` y `ENV_COPIA_CONFIG = "RG_COPIA_CONFIG"`.
- `ruta_versionado() -> Path`: devuelve `$RG_CATALOGO_VERSIONADO` o, si no está, el global `CATALOGO_VERSIONADO`, leído al llamar.
- `ruta_copia_config() -> Path`: devuelve `$RG_COPIA_CONFIG` o el global `COPIA_CONFIG`, leído al llamar.
- `main` escribe el versionado en `ruta_versionado()` y `copiar_a_config` copia a `ruta_copia_config()`.

### Paso 1. Crea `tests/test_extract_robustez.py` (helpers y la primera clase; solo tests en proceso)
```python
#!/usr/bin/env python3
"""
Robustez del extractor de Refactoring Guru (plan rg-extractor-robustez).

HERMETICO: ningun test de este archivo sale a la red ni escribe fuera de un
directorio temporal.
- La cache HTML es SINTETICA (`crear_cache_sintetica`): 22 patrones y 23 smells
  con la estructura minima que entiende el parser, mas las dos paginas de indice.
- En las corridas por subproceso las rutas de publicacion se aislan con
  RG_CATALOGO_VERSIONADO, RG_COPIA_CONFIG y HOME (`entorno_aislado`).
- En las corridas en proceso, ademas, las constantes del modulo apuntan a
  "trampas" temporales: si el codigo ignorara las variables de entorno,
  escribiria en la trampa (y el test falla), nunca en el repo ni en ~/.config.
"""

import contextlib
import hashlib
import importlib.util
import io
import json
import os
import stat
import subprocess
import sys
import tempfile
import time
import unittest
from importlib.machinery import SourceFileLoader
from pathlib import Path
from unittest import mock

RAIZ = Path(__file__).resolve().parent.parent
SCRIPT = RAIZ / "extract-refactoring-guru.py"
CATALOGO_REPO = RAIZ / "api-exports" / "refactoring-guru" / "catalog.json"

MIGA_PATRON = {
    "creacional": "creational-patterns",
    "estructural": "structural-patterns",
    "comportamiento": "behavioral-patterns",
}

_CARGAS = [0]
_REFERENCIA = []


def cargar_extractor():
    """Carga una instancia NUEVA del extractor como modulo (sin ejecutar main)."""
    _CARGAS[0] += 1
    nombre = "extract_rg_robustez_{}".format(_CARGAS[0])
    cargador = SourceFileLoader(nombre, str(SCRIPT))
    especificacion = importlib.util.spec_from_loader(nombre, cargador)
    modulo = importlib.util.module_from_spec(especificacion)
    cargador.exec_module(modulo)
    return modulo


def _ref():
    """Instancia de referencia (solo lectura) para PATRONES, SMELLS y categorias."""
    if not _REFERENCIA:
        _REFERENCIA.append(cargar_extractor())
    return _REFERENCIA[0]


def _titulo(slug):
    return slug.replace("-", " ").title()


def html_patron(slug, categoria, vacio=False):
    """Pagina sintetica de un patron. `vacio=True` simula un rediseno del sitio
    que conserva el titulo pero cambia las secciones."""
    t = _titulo(slug)
    cuerpo = ""
    if not vacio:
        cuerpo = (
            '<div class="section intent"><p>{t} es un patrón de diseño sintético para pruebas.</p></div>'
            '<div class="section problem"><p>Problema sintético de {t}.</p></div>'
            '<div class="section solution"><p>Solución sintética de {t}.</p></div>'
            '<div class="section applicability-container"><div class="applicability-problem">'
            "<p>Utiliza el patrón {t} cuando hay variantes reales.</p></div></div>"
            '<div class="section pros-cons"><ul><li>Pro de {t}.</li></ul>'
            "<ul><li>Contra de {t}.</li></ul></div>"
        ).format(t=t)
    return (
        "<!DOCTYPE html><html><head><title>{t}</title></head><body><main><article>"
        '<div class="breadcrumb"><a href="/es/design-patterns/{miga}">Categoria</a></div>'
        '<h1 class="title">{t}</h1>{cuerpo}</article></main></body></html>'
    ).format(t=t, miga=MIGA_PATRON[categoria], cuerpo=cuerpo)


def html_smell(slug, categoria, sin_signos=False):
    """Pagina sintetica de un smell. `sin_signos=True` simula que el sitio
    renombro el encabezado 'Signs and Symptoms'."""
    t = _titulo(slug)
    encabezado = "Síntomas" if sin_signos else "Signs and Symptoms"
    return (
        "<!DOCTYPE html><html><head><title>{t}</title></head><body><main><article>"
        '<div class="breadcrumb"><a href="/es/refactoring/smells/{cat}">Categoria</a></div>'
        '<h1 class="title">{t}</h1>'
        "<h2>{enc}</h2><p>Señal sintética de {t}.</p>"
        "<h2>Reasons for the Problem</h2><p>Causa sintética de {t}.</p>"
        "<h2>Treatment</h2><ul><li>Tratamiento sintético de {t}.</li></ul>"
        "<h2>Payoff</h2><ul><li>Beneficio sintético de {t}.</li></ul>"
        "</article></main></body></html>"
    ).format(t=t, cat=categoria, enc=encabezado)


def html_indice_patrones(patrones, extra=()):
    """Indice con la barra lateral del sitio: categoria -> <ul> de patrones.
    Incluye enlaces que NO son patrones (catalog, php) para probar que se ignoran."""
    grupos = {"creational-patterns": [], "structural-patterns": [], "behavioral-patterns": []}
    for slug, categoria in patrones.items():
        grupos[MIGA_PATRON[categoria]].append(slug)
    grupos["behavioral-patterns"].extend(extra)
    partes = [
        "<!DOCTYPE html><html><body><nav><ul>",
        '<li><a href="/es/design-patterns/catalog">Catálogo</a></li>',
        '<li><a href="/es/design-patterns/php">PHP</a></li>',
    ]
    for grupo, slugs in grupos.items():
        partes.append(
            '<li class="menu-third-level"><a href="/es/design-patterns/{0}">{0}</a><ul>'.format(grupo)
        )
        partes.extend('<li><a href="/es/design-patterns/{0}">{0}</a></li>'.format(s) for s in slugs)
        partes.append("</ul></li>")
    partes.append("</ul></nav></body></html>")
    return "".join(partes)


def html_indice_smells(smells, extra=()):
    enlaces = "".join(
        '<li><a href="/es/smells/{0}">{0}</a></li>'.format(s) for s in list(smells) + list(extra)
    )
    return (
        "<!DOCTYPE html><html><body><ul>"
        '<li><a href="/es/refactoring/smells/bloaters">Bloaters</a></li>'
        + enlaces
        + "</ul></body></html>"
    )


def html_por_url(url):
    """Pagina sintetica valida para una URL del sitio (para simular la red)."""
    ref = _ref()
    slug = url.rstrip("/").rsplit("/", 1)[-1]
    if "/design-patterns/" in url:
        return html_patron(slug, ref.PATRONES[slug])
    return html_smell(slug, ref.CATEGORIA_POR_SMELL[slug])


def crear_cache_sintetica(
    directorio,
    omitir=(),
    patrones_vacios=False,
    smells_sin_signos=False,
    indice_extra_patrones=(),
    indice_extra_smells=(),
    con_indice=True,
):
    """Crea una cache HTML sintetica completa (45 paginas + 2 de indice)."""
    ref = _ref()
    directorio = Path(directorio)
    (directorio / "smells").mkdir(parents=True, exist_ok=True)
    omitir = set(omitir)
    paginas = {}
    for slug, categoria in ref.PATRONES.items():
        paginas["pattern-{}.html".format(slug)] = html_patron(slug, categoria, vacio=patrones_vacios)
    for slug in ref.SMELLS:
        paginas["smells/{}.html".format(slug)] = html_smell(
            slug, ref.CATEGORIA_POR_SMELL[slug], sin_signos=smells_sin_signos
        )
    if con_indice:
        paginas["design-patterns.html"] = html_indice_patrones(ref.PATRONES, indice_extra_patrones)
        paginas["smells.html"] = html_indice_smells(ref.SMELLS, indice_extra_smells)
    for nombre, html in paginas.items():
        if nombre not in omitir:
            (directorio / nombre).write_text(html, encoding="utf-8")
    return directorio


def entorno_aislado(base, extra=None):
    """Entorno de subproceso que publica SOLO dentro de `base`."""
    base = Path(base)
    (base / "home").mkdir(parents=True, exist_ok=True)
    entorno = dict(os.environ)
    entorno.update(
        {
            "HOME": str(base / "home"),
            "RG_CATALOGO_VERSIONADO": str(base / "versionado.json"),
            "RG_COPIA_CONFIG": str(base / "config.json"),
        }
    )
    entorno.update(extra or {})
    return entorno


def ejecutar_aislado(base, *args, env_extra=None):
    """Ejecuta el extractor en un subproceso aislado (nunca toca el repo ni ~/.config)."""
    return subprocess.run(
        [sys.executable, str(SCRIPT), *args],
        capture_output=True,
        text=True,
        timeout=600,
        cwd=str(RAIZ),
        env=entorno_aislado(base, env_extra),
    )


def sha256(ruta):
    return hashlib.sha256(Path(ruta).read_bytes()).hexdigest()


class BaseAislada(unittest.TestCase):
    """Directorio temporal por test y aislamiento del modulo en proceso."""

    def setUp(self):
        temporal = tempfile.TemporaryDirectory()
        self.addCleanup(temporal.cleanup)
        self.tmp = Path(temporal.name)
        (self.tmp / "home").mkdir()

    def aislar_modulo(self, mod):
        """Variables de entorno + trampas en las constantes del modulo."""
        parches = [
            mock.patch.dict(
                os.environ,
                {
                    "HOME": str(self.tmp / "home"),
                    "RG_CATALOGO_VERSIONADO": str(self.tmp / "versionado.json"),
                    "RG_COPIA_CONFIG": str(self.tmp / "config.json"),
                },
            ),
            mock.patch.object(mod, "CATALOGO_VERSIONADO", self.tmp / "trampa-versionado.json"),
            mock.patch.object(mod, "COPIA_CONFIG", self.tmp / "trampa-config.json"),
            mock.patch.object(mod, "SALIDA_POR_DEFECTO", self.tmp / "salida-por-defecto.json"),
            mock.patch.object(mod, "CACHE_POR_DEFECTO", self.tmp / "cache-por-defecto"),
        ]
        for parche in parches:
            parche.start()
            self.addCleanup(parche.stop)
        return mod

    def correr_main(self, mod, *args):
        out, err = io.StringIO(), io.StringIO()
        with contextlib.redirect_stdout(out), contextlib.redirect_stderr(err):
            codigo = mod.main(list(args))
        return codigo, out.getvalue(), err.getvalue()

    def no_hay_trampas(self):
        self.assertFalse(
            (self.tmp / "trampa-versionado.json").exists(),
            "se escribio en la constante del modulo y no en $RG_CATALOGO_VERSIONADO",
        )
        self.assertFalse(
            (self.tmp / "trampa-config.json").exists(),
            "se escribio en la constante del modulo y no en $RG_COPIA_CONFIG",
        )


class TestRutasDePublicacion(BaseAislada):
    """El versionado y la copia de config van donde dicen las variables de entorno."""

    def test_las_rutas_por_defecto_salen_de_home(self):
        home = self.tmp / "home"
        with mock.patch.dict(os.environ, {"HOME": str(home)}):
            mod = cargar_extractor()
        base = home / "Dev" / "api-exports" / "refactoring-guru"
        self.assertEqual(base / "catalog.json", mod.SALIDA_POR_DEFECTO)
        self.assertEqual(base / "cache", mod.CACHE_POR_DEFECTO)
        self.assertEqual(
            home / ".config" / "universal-pattern-detector" / "refactoring_guru_catalog.json",
            mod.COPIA_CONFIG,
        )

    def test_el_versionado_se_escribe_donde_dice_la_variable_de_entorno(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        codigo, out, err = self.correr_main(
            mod, "--offline", "--cache-dir", str(cache), "--out", str(self.tmp / "out.json")
        )
        self.assertEqual(0, codigo, out + err)
        self.assertTrue((self.tmp / "versionado.json").is_file(), out + err)
        self.no_hay_trampas()
        self.assertEqual(self.tmp / "versionado.json", mod.ruta_versionado())

    def test_la_copia_de_config_va_donde_dice_la_variable_de_entorno(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        # Sin --out: la salida es SALIDA_POR_DEFECTO (trampa temporal) y por eso se copia a config.
        codigo, out, err = self.correr_main(mod, "--offline", "--cache-dir", str(cache))
        self.assertEqual(0, codigo, out + err)
        self.assertTrue((self.tmp / "salida-por-defecto.json").is_file(), out + err)
        self.assertTrue((self.tmp / "config.json").is_file(), out + err)
        self.no_hay_trampas()


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### Paso 2. Comprueba que fallan (solo esta clase, que corre en proceso y no toca el repo)
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestRutasDePublicacion -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado son 3 fallos y `exit=1`:
- `test_las_rutas_por_defecto_salen_de_home`: `AssertionError: PosixPath('/tmp/.../home/Dev/...') != PosixPath('/home/cesar/Dev/...')`.
- Los otros dos: `AssertionError: False is not true` (el archivo se escribió en la trampa, no en la ruta de la variable).

Comprueba también que `git status --short` sigue vacío.

### Paso 3. Implementa en `extract-refactoring-guru.py`
- Junto a los otros imports, añade `import os`.
- Reemplaza las líneas `:79-81` por:
```python
# Rutas por defecto relativas al HOME (igual que el detector, que lee
# Path.home()/.config/... y Path.home()/Dev/api-exports/...).
_API_EXPORTS = Path.home() / "Dev" / "api-exports" / "refactoring-guru"
CACHE_POR_DEFECTO = _API_EXPORTS / "cache"
SALIDA_POR_DEFECTO = _API_EXPORTS / "catalog.json"
COPIA_CONFIG = Path.home() / ".config" / "universal-pattern-detector" / "refactoring_guru_catalog.json"
```
- Justo después de `CATALOGO_VERSIONADO = ...` (`:87`), añade:
```python
# Rutas de PUBLICACION configurables por entorno. Los tests las apuntan a un
# directorio temporal: ningun test escribe el catalogo versionado ni ~/.config.
ENV_VERSIONADO = "RG_CATALOGO_VERSIONADO"
ENV_COPIA_CONFIG = "RG_COPIA_CONFIG"


def ruta_versionado():
    """Catalogo versionado a escribir: $RG_CATALOGO_VERSIONADO o el del repo."""
    return Path(os.environ.get(ENV_VERSIONADO) or CATALOGO_VERSIONADO)


def ruta_copia_config():
    """Copia que lee el detector: $RG_COPIA_CONFIG o ~/.config/universal-pattern-detector/..."""
    return Path(os.environ.get(ENV_COPIA_CONFIG) or COPIA_CONFIG)
```
- En `copiar_a_config` cambia las tres apariciones de `COPIA_CONFIG` por una variable local `destino = ruta_copia_config()`, que se calcula al principio de la función.
- En `main` (`:1404-1409`) usa `versionado = ruta_versionado()`, y escribe e imprime con `versionado` en lugar de `CATALOGO_VERSIONADO`.
- `--snapshot` sigue usando `CATALOGO_VERSIONADO` por defecto, porque solo se lee.

### Paso 4. Verifica
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestRutasDePublicacion -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: `Ran 3 tests`, `OK`, `exit=0`.

### Paso 5. Añade al final de `tests/test_extract_robustez.py` (antes del `if __name__`) el test de no-contaminación por subproceso
```python
class TestNoTocaElRepo(BaseAislada):
    """Una extraccion completa por subproceso no toca el catalogo versionado del repo."""

    def test_una_extraccion_completa_no_toca_el_catalogo_versionado_del_repo(self):
        antes = sha256(CATALOGO_REPO)
        cache = crear_cache_sintetica(self.tmp / "cache")
        resultado = ejecutar_aislado(
            self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(self.tmp / "out.json")
        )
        self.assertEqual(0, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertTrue((self.tmp / "versionado.json").is_file(), "el versionado aislado debe existir")
        self.assertEqual(antes, sha256(CATALOGO_REPO), "la extraccion reescribio el catalogo del repo")
```

### Paso 6. Haz herméticos los tests de `tests/test_extract_refactoring_guru.py`
- Debajo de `from pathlib import Path` añade:
```python
# Helpers hermeticos compartidos (cache sintetica y entorno aislado).
sys.path.insert(0, str(Path(__file__).resolve().parent))
from test_extract_robustez import crear_cache_sintetica, entorno_aislado  # noqa: E402
```
- Al principio de la clase `TestExtractorRefactoringGuru`, añade `setUp` y reemplaza `ejecutar`:
```python
    def setUp(self):
        aislado = tempfile.TemporaryDirectory()
        self.addCleanup(aislado.cleanup)
        self.aislado = Path(aislado.name)
        (self.aislado / "home").mkdir()

    # -- helpers ---------------------------------------------------------
    def ejecutar(self, *args, env_extra=None):
        """Ejecuta el extractor AISLADO: HOME, versionado y config en un tempdir."""
        self.assertTrue(
            SCRIPT.exists(),
            "No existe el extractor {}".format(SCRIPT),
        )
        return subprocess.run(
            [sys.executable, str(SCRIPT), *args],
            capture_output=True,
            text=True,
            timeout=600,
            cwd=str(RAIZ),
            env=entorno_aislado(self.aislado, env_extra),
        )
```
- En `test_dry_run_check_devuelve_cero_con_catalogo_valido`, cambia la llamada por `resultado = self.ejecutar("--dry-run-check", "--out", str(CATALOGO))`.
- Reemplaza `test_determinismo_en_modo_offline` y `test_el_catalogo_se_puede_regenerar_desde_cero` por estos dos, y añade el tercero (opcional, para la caché real):
```python
    def test_determinismo_en_modo_offline(self):
        """Dos corridas offline sobre la MISMA cache (sintetica) dan el mismo JSON salvo `meta.generado`."""
        cache = crear_cache_sintetica(self.aislado / "cache")
        primero = self.aislado / "uno.json"
        segundo = self.aislado / "dos.json"
        for destino in (primero, segundo):
            resultado = self.ejecutar("--offline", "--cache-dir", str(cache), "--out", str(destino))
            self.assertEqual(0, resultado.returncode, "stderr:\n{}".format(resultado.stderr[-4000:]))
            self.assertNotIn(
                "snapshot",
                (resultado.stdout + resultado.stderr).lower(),
                "debe construir desde la cache, no servir el snapshot",
            )
        a = self.sin_generado(self.cargar_catalogo(primero))
        b = self.sin_generado(self.cargar_catalogo(segundo))
        self.assertEqual(22, len(a["patrones"]))
        self.assertEqual(23, len(a["smells"]))
        self.assertEqual(a, b)

    def test_el_catalogo_se_puede_regenerar_desde_cero(self):
        """Borrando el JSON y regenerando desde la misma cache se obtiene el mismo catalogo."""
        cache = crear_cache_sintetica(self.aislado / "cache")
        destino = self.aislado / "catalog.json"
        resultado = self.ejecutar("--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, resultado.returncode, "stderr:\n{}".format(resultado.stderr[-4000:]))
        primero = self.sin_generado(self.cargar_catalogo(destino))
        destino.unlink()
        resultado = self.ejecutar("--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, resultado.returncode, "stderr:\n{}".format(resultado.stderr[-4000:]))
        self.assertEqual(primero, self.sin_generado(self.cargar_catalogo(destino)))
        # El versionado (aislado en el tempdir) es el mismo catalogo.
        self.assertEqual(primero, self.sin_generado(self.cargar_catalogo(self.aislado / "versionado.json")))

    @unittest.skipUnless(
        os.environ.get("REFACTORING_GURU_CACHE"),
        "define REFACTORING_GURU_CACHE con la cache HTML real para comparar con el catalogo publicado",
    )
    def test_el_catalogo_publicado_se_reproduce_desde_la_cache_real(self):
        """Con la cache real, el parser reproduce exactamente el catalogo versionado (sin meta)."""
        destino = self.aislado / "catalog.json"
        resultado = self.ejecutar(
            "--offline", "--cache-dir", os.environ["REFACTORING_GURU_CACHE"], "--out", str(destino)
        )
        self.assertEqual(0, resultado.returncode, "stderr:\n{}".format(resultado.stderr[-4000:]))
        regenerado = self.cargar_catalogo(destino)
        publicado = self.cargar_catalogo()
        for clave in ("patrones", "smells", "mapeo_lenguajes"):
            with self.subTest(clave=clave):
                self.assertEqual(publicado[clave], regenerado[clave])
```

### Paso 7. Verifica la suite completa (es la primera vez que corre) y la no-contaminación
```bash
{ python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -4 ; echo "exit=${PIPESTATUS[0]}"; } 2>&1 | tee -a "$V"
{ sha256sum api-exports/refactoring-guru/catalog.json; git status --short; } 2>&1 | tee -a "$V"
```
Lo esperado:
- `Ran 115 tests` (110 de base + 4 nuevos + 1 opcional) y `OK (skipped=M)`. Anota M: el opcional sale como omitido y, si la base ya omitía algunos, M los incluye.
- `exit=0`.
- El sha256 es igual a SHA_INICIAL.
- `git status --short` solo muestra los dos archivos de test, `extract-refactoring-guru.py` y `.superpowers/`. **No muestra nada de `api-exports/`.**

**Criterios de aceptación:**
- No queda ningún `/home/cesar` en `extract-refactoring-guru.py`. Compruébalo con `grep -n '/home/cesar' extract-refactoring-guru.py`, que no debe imprimir nada; regístralo en `$V`.
- La suite no cambia el versionado.

**Commit:**
```bash
git add tests/test_extract_robustez.py
git commit --only -m "test(extractor): rutas de publicacion configurables y suite hermetica" -- extract-refactoring-guru.py tests/test_extract_refactoring_guru.py tests/test_extract_robustez.py
```

## Tarea 2: validar ANTES de escribir, con el conjunto real (A1), y escritura atómica (A7); arregla el ítem 2

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`, `tests/test_extract_refactoring_guru.py`.

**Contratos:**
- `problemas_del_catalogo(data: dict) -> list[str]`. Es pura: no imprime ni escribe. Una lista vacía significa que el catálogo es válido. Exige exactamente las claves de `PATRONES` y de `SMELLS`: reporta las que faltan y las que sobran.
- `validar_catalogo(ruta) -> int` usa `problemas_del_catalogo`. La salida sigue yendo a stdout, con líneas `FALLA:` y `RESULTADO:`.
- `_escribir_atomico(ruta, contenido: str) -> None`: escribe un temporal en el mismo directorio, hace `fsync`, `chmod` con el modo previo (0o644 si el archivo es nuevo) y `os.replace`. Ante cualquier `BaseException` borra el temporal y relanza.
- `escribir_json(catalogo, salida)` delega en `_escribir_atomico`.
- `copiar_a_config(catalogo) -> bool`: escribe el catálogo de forma atómica en `ruta_copia_config()`. Ya no copia con `shutil`.
- `servir_snapshot(snapshot: Path, salida: Path) -> int`: valida el snapshot antes de escribirlo y devuelve 0 o 1.
- `publicar(catalogo, salida) -> int`: escribe el versionado (`ruta_versionado()`, si es distinto de la salida) y, si `salida == SALIDA_POR_DEFECTO`, la copia de config. En esta tarea solo avisa y devuelve 0; la Tarea 5 cambia ese comportamiento.

### Paso 1. Tests (añádelos a `tests/test_extract_robustez.py`, antes del `if __name__`)
```python
class TestValidarAntesDeEscribir(BaseAislada):
    """A1: un catalogo incompleto no se escribe en NINGUN lado."""

    def test_un_catalogo_de_20_patrones_y_15_smells_no_se_escribe_en_ningun_lado(self):
        mod = self.aislar_modulo(cargar_extractor())
        smells_omitidos = ["smells/{}.html".format(s) for s in mod.SMELLS[:8]]
        cache = crear_cache_sintetica(
            self.tmp / "cache",
            omitir=["pattern-prototype.html", "pattern-visitor.html"] + smells_omitidos,
        )
        # Modo live con la red caida: no entra al camino del snapshot y construye con lo que hay.
        with mock.patch.object(mod, "descargar", side_effect=OSError("sin red (test)")):
            codigo, out, err = self.correr_main(mod, "--cache-dir", str(cache))
        self.assertEqual(1, codigo, out + err)
        self.assertFalse((self.tmp / "salida-por-defecto.json").exists(), "no debe escribir la salida")
        self.assertFalse((self.tmp / "versionado.json").exists(), "no debe tocar el versionado")
        self.assertFalse((self.tmp / "config.json").exists(), "no debe tocar la copia de config")
        self.no_hay_trampas()
        self.assertIn("prototype", err)
        self.assertIn("visitor", err)
        self.assertNotIn("[OK] catalogo escrito", out)

    def test_dry_run_check_exige_los_slugs_exactos(self):
        data = json.loads(CATALOGO_REPO.read_text(encoding="utf-8"))
        data["patrones"]["reactor"] = data["patrones"].pop("strategy")
        ruta = self.tmp / "renombrado.json"
        ruta.write_text(json.dumps(data, ensure_ascii=False), encoding="utf-8")
        resultado = ejecutar_aislado(self.tmp, "--dry-run-check", "--out", str(ruta))
        self.assertEqual(1, resultado.returncode, resultado.stdout)
        self.assertIn("strategy", resultado.stdout)
        self.assertIn("reactor", resultado.stdout)

    def test_un_snapshot_incompleto_no_se_sirve(self):
        data = json.loads(CATALOGO_REPO.read_text(encoding="utf-8"))
        data["patrones"] = dict(list(data["patrones"].items())[:10])
        snapshot = self.tmp / "snapshot.json"
        snapshot.write_text(json.dumps(data, ensure_ascii=False), encoding="utf-8")
        cache = self.tmp / "cache-vacia"
        cache.mkdir()
        destino = self.tmp / "out.json"
        resultado = ejecutar_aislado(
            self.tmp, "--offline", "--cache-dir", str(cache), "--snapshot", str(snapshot), "--out", str(destino)
        )
        self.assertEqual(1, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertFalse(destino.exists(), "un snapshot incompleto no se copia a la salida")
        self.assertIn("snapshot", resultado.stderr.lower())


class TestEscrituraAtomica(BaseAislada):
    """A7: un fallo a mitad de escritura deja el archivo anterior intacto y sin temporales."""

    def preparar(self):
        directorio = self.tmp / "destino"
        directorio.mkdir()
        destino = directorio / "catalog.json"
        destino.write_text('{"original": true}\n', encoding="utf-8")
        return directorio, destino

    def test_un_fallo_al_reemplazar_no_deja_el_json_truncado(self):
        mod = cargar_extractor()
        directorio, destino = self.preparar()
        with mock.patch("os.replace", side_effect=OSError("disco lleno (test)")):
            with self.assertRaises(OSError):
                mod.escribir_json({"nuevo": "x" * 10000}, destino)
        self.assertEqual('{"original": true}\n', destino.read_text(encoding="utf-8"))
        self.assertEqual(["catalog.json"], sorted(p.name for p in directorio.iterdir()), "quedaron temporales")

    def test_un_ctrl_c_durante_la_escritura_no_deja_el_json_truncado(self):
        mod = cargar_extractor()
        directorio, destino = self.preparar()
        with mock.patch("os.fsync", side_effect=KeyboardInterrupt):
            with self.assertRaises(KeyboardInterrupt):
                mod.escribir_json({"nuevo": "x" * 10000}, destino)
        self.assertEqual('{"original": true}\n', destino.read_text(encoding="utf-8"))
        self.assertEqual(["catalog.json"], sorted(p.name for p in directorio.iterdir()), "quedaron temporales")

    def test_la_escritura_conserva_los_permisos_del_archivo(self):
        mod = cargar_extractor()
        directorio, destino = self.preparar()
        os.chmod(destino, 0o644)
        mod.escribir_json({"nuevo": 1}, destino)
        self.assertEqual(0o644, stat.S_IMODE(destino.stat().st_mode))
        self.assertEqual({"nuevo": 1}, json.loads(destino.read_text(encoding="utf-8")))
        self.assertEqual(["catalog.json"], sorted(p.name for p in directorio.iterdir()))
```
En `tests/test_extract_refactoring_guru.py`, dentro de `test_estructura_minima_del_catalogo`, reemplaza las dos líneas `assertGreaterEqual(len(...), 20)` y `(..., 15)` por:
```python
        self.assertEqual(set(SLUGS_PATRONES), set(data["patrones"]))
        self.assertIn("smells", data)
        self.assertEqual(set(SLUGS_SMELLS), set(data["smells"]))
        extractor = self.extractor()
        self.assertEqual(set(SLUGS_PATRONES), set(extractor.PATRONES))
        self.assertEqual(set(SLUGS_SMELLS), set(extractor.SMELLS))
```
Conserva el `self.assertIn("smells", data)` que ya estaba; si queda duplicado, borra uno de los dos.

### Paso 2. Comprueba que fallan
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestValidarAntesDeEscribir -k TestEscrituraAtomica -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: 5 fallos, `test_la_escritura_conserva_los_permisos_del_archivo` en OK y `exit=1`.
- `..._20_patrones_y_15_smells...`: `AssertionError: 1 != 0`.
- `..._slugs_exactos`: `1 != 0`.
- `..._snapshot_incompleto...`: `1 != 0`.
- Los dos atómicos: `AssertionError: OSError not raised` y `AssertionError: KeyboardInterrupt not raised`.

El test de permisos ya pasa: protege que el arreglo no cambie los modos.

### Paso 3. Implementa
- Imports: añade `import stat` e `import tempfile`. Quita `import shutil` si ya no se usa.
- Reemplaza `escribir_json` (`:1179-1186`) por:
```python
def _escribir_atomico(ruta, contenido):
    """Escribe `contenido` en `ruta` sin dejarla nunca a medias.

    Escribe un temporal en el MISMO directorio (mismo sistema de archivos), lo
    sincroniza a disco y lo renombra encima con os.replace (atomico en POSIX).
    Si algo falla (disco lleno, Ctrl-C) borra el temporal y deja intacto el
    archivo anterior. Conserva los permisos del archivo previo (0644 si es nuevo).
    """
    ruta = Path(ruta)
    ruta.parent.mkdir(parents=True, exist_ok=True)
    try:
        modo = stat.S_IMODE(ruta.stat().st_mode)
    except FileNotFoundError:
        modo = 0o644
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


def escribir_json(catalogo, salida):
    """Escribe el catalogo en disco (UTF-8, con acentos) de forma atomica."""
    _escribir_atomico(
        salida, json.dumps(catalogo, ensure_ascii=False, indent=2, sort_keys=False) + "\n"
    )
```
- Reemplaza `copiar_a_config` por:
```python
def copiar_a_config(catalogo):
    """Publica el catalogo en la ruta que lee el detector (atomico). True si se pudo."""
    destino = ruta_copia_config()
    try:
        escribir_json(catalogo, destino)
    except OSError as exc:
        print("[AVISO] no se pudo copiar a {} ({}).".format(destino, exc), file=sys.stderr)
        return False
    print("[OK] Copia del catalogo en {}".format(destino))
    return True
```
- Reemplaza el bloque de chequeos de `validar_catalogo` (`:1244-1299`) por una función pura nueva. `validar_catalogo` pasa a usarla:
```python
def problemas_del_catalogo(data):
    """Problemas del catalogo (lista vacia = valido). Pura: no imprime ni escribe.

    Exige EXACTAMENTE los 22 patrones GoF de PATRONES y los 23 smells de SMELLS.
    """
    if not isinstance(data, dict):
        return ["el catalogo no es un objeto JSON"]
    problemas = []
    patrones = data.get("patrones")
    if not isinstance(patrones, dict):
        problemas.append("'patrones' no es un diccionario indexado por slug")
        patrones = {}
    smells = data.get("smells")
    if not isinstance(smells, dict):
        problemas.append("'smells' no es un diccionario indexado por slug")
        smells = {}

    for tipo, esperados, presentes in (("patrones", PATRONES, patrones), ("smells", SMELLS, smells)):
        faltan = sorted(set(esperados) - set(presentes))
        sobran = sorted(set(presentes) - set(esperados))
        if faltan:
            problemas.append(
                "faltan {}: hay {} de {}; faltan: {}".format(
                    tipo, len(set(esperados) & set(presentes)), len(esperados), ", ".join(faltan)
                )
            )
        if sobran:
            problemas.append("{} desconocidos (no estan en la lista esperada): {}".format(tipo, ", ".join(sobran)))

    for slug, patron in patrones.items():
        if not isinstance(patron, dict):
            problemas.append("el patron '{}' no es un objeto".format(slug))
            continue
        faltantes = [clave for clave in ("nombre", "intencion", "url") if not patron.get(clave)]
        if not str(patron.get("url", "")).startswith("https://refactoring.guru/"):
            faltantes.append("url https de refactoring.guru")
        conveniencia = patron.get("conveniencia")
        if not isinstance(conveniencia, dict):
            faltantes.append("conveniencia")
        else:
            faltantes.extend(
                "conveniencia.{}".format(clave) for clave in CLAVES_CONVENIENCIA if clave not in conveniencia
            )
        if faltantes:
            problemas.append("el patron '{}' no tiene: {}".format(slug, ", ".join(faltantes)))

    for slug, smell in smells.items():
        if not isinstance(smell, dict):
            problemas.append("el smell '{}' no es un objeto".format(slug))
            continue
        if not smell.get("nombre"):
            problemas.append("el smell '{}' no tiene nombre".format(slug))
        if not str(smell.get("url", "")).startswith("https://refactoring.guru/"):
            problemas.append("el smell '{}' no tiene url https de refactoring.guru".format(slug))
        categoria_real = CATEGORIA_POR_SMELL.get(slug)
        categoria_del_catalogo = smell.get("categoria")
        if categoria_real and categoria_del_catalogo != categoria_real:
            problemas.append(
                "el smell '{}' esta en la categoria '{}' pero el sitio lo declara en '{}'".format(
                    slug, categoria_del_catalogo, categoria_real
                )
            )
        conveniencia = smell.get("conveniencia")
        if not isinstance(conveniencia, dict):
            problemas.append("el smell '{}' no tiene conveniencia".format(slug))
        else:
            faltantes = [clave for clave in CLAVES_CONVENIENCIA if clave not in conveniencia]
            if faltantes:
                problemas.append(
                    "el smell '{}' no tiene en conveniencia: {}".format(slug, ", ".join(faltantes))
                )
    return problemas
```
- `validar_catalogo(ruta)`: conserva los bloques de "no existe" y "JSON no válido" (`:1230-1242`). Después de `print("[OK] JSON valido")` deja solo esto:
```python
    problemas = problemas_del_catalogo(data)
    if problemas:
        for problema in problemas:
            print("FALLA: {}".format(problema))
        print("RESULTADO: FALLA ({} problemas)".format(len(problemas)))
        return 1
    print("[OK] estan los {} patrones GoF y los {} code smells esperados".format(len(PATRONES), len(SMELLS)))
    print("[OK] cada patron tiene nombre, intencion, conveniencia y url")
    print("[OK] cada smell tiene url y conveniencia")
    print("RESULTADO: OK ({} patrones, {} smells)".format(len(data["patrones"]), len(data["smells"])))
    return 0
```
- Antes de `main` añade:
```python
def servir_snapshot(snapshot, salida):
    """Copia el snapshot versionado a la salida, SOLO si es un catalogo valido."""
    datos = leer_json(snapshot) if Path(snapshot).is_file() else None
    if not isinstance(datos, dict):
        print(
            "[ERROR] sin cache completa, sin red y sin snapshot valido en {}: no se puede construir el "
            "catalogo. Bajalo del sitio o copia un snapshot valido.".format(snapshot),
            file=sys.stderr,
        )
        return 1
    problemas = problemas_del_catalogo(datos)
    if problemas:
        for problema in problemas:
            print("FALLA (snapshot): {}".format(problema), file=sys.stderr)
        print(
            "[ERROR] el snapshot {} no es un catalogo completo: no se escribe nada.".format(snapshot),
            file=sys.stderr,
        )
        return 1
    escribir_json(datos, salida)
    print(
        "[OK] sin cache completa y sin red: catalogo servido desde el snapshot {} "
        "({} patrones, {} smells)".format(snapshot, len(datos["patrones"]), len(datos["smells"]))
    )
    return 0


def publicar(catalogo, salida):
    """Publica un catalogo YA VALIDADO: versionado y (si la salida es la por defecto) config."""
    salida = Path(salida)
    versionado = ruta_versionado()
    try:
        if versionado.resolve() != salida.resolve():
            escribir_json(catalogo, versionado)
            print("[OK] catalogo versionado en {}".format(versionado))
    except OSError as exc:
        print("[AVISO] no se pudo versionar el catalogo en {}: {}".format(versionado, exc), file=sys.stderr)
    if salida.resolve() == SALIDA_POR_DEFECTO.resolve():
        copiar_a_config(catalogo)
    return 0
```
- Reemplaza el cuerpo de `main` desde `snapshot = Path(args.snapshot)` (`:1379`) hasta el final (`:1437`) por:
```python
    snapshot = Path(args.snapshot)
    if args.offline and not _tiene_cache(cache_dir):
        return servir_snapshot(snapshot, salida)

    catalogo = construir_catalogo(cache_dir, offline=args.offline)

    # Se valida ANTES de escribir nada: un catalogo incompleto o vacio no pisa
    # la salida, ni el versionado, ni la copia que lee el detector.
    problemas = problemas_del_catalogo(catalogo)
    if problemas:
        for problema in problemas:
            print("FALLA: {}".format(problema), file=sys.stderr)
        print(
            "[ERROR] el catalogo construido no es valido ({} patrones, {} smells; {} problemas): "
            "no se escribe {}, ni el versionado, ni la copia de config.".format(
                len(catalogo["patrones"]), len(catalogo["smells"]), len(problemas), salida
            ),
            file=sys.stderr,
        )
        return 1

    escribir_json(catalogo, salida)
    if not args.offline and args.reverse_api:
        print(
            "[INFO] el catalogo lo produjo el parser determinista; "
            "reverse-api-engineer solo fue ayuda de descubrimiento."
        )
    print(
        "[OK] catalogo escrito en {} ({} patrones, {} smells, modo {})".format(
            salida,
            len(catalogo["patrones"]),
            len(catalogo["smells"]),
            "offline" if args.offline else "live/cache",
        )
    )
    return publicar(catalogo, salida)
```

### Paso 4. Verifica
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
{ python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -4 ; echo "exit=${PIPESTATUS[0]}"; } 2>&1 | tee -a "$V"
{ sha256sum api-exports/refactoring-guru/catalog.json; git status --short -- api-exports; } 2>&1 | tee -a "$V"
```
Lo esperado:
- `test_extract_robustez.py`: `Ran 10 tests`, `OK`.
- Suite: `Ran 121 tests`, `OK (skipped=M)`, `exit=0`.
- sha256 igual a SHA_INICIAL y nada en `api-exports`.

**Criterios de aceptación:** con 20/15, o con cualquier slug faltante o sobrante, sale 1 y no escribe ninguno de los tres destinos. La escritura es atómica en la salida, el versionado, la config y (en la Tarea 6) la caché.

**Commit:** `git commit --only -m "fix(extractor): validar el catalogo completo antes de escribir y escritura atomica" -- extract-refactoring-guru.py tests/test_extract_robustez.py tests/test_extract_refactoring_guru.py`

## Tarea 3: si la caché está a medias, usar el snapshot (A3)

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`.

**Contrato:**
- `paginas_esperadas() -> list[str]`: los 45 nombres relativos, `pattern-<slug>.html` y `smells/<slug>.html`.
- `paginas_faltantes(cache_dir) -> list[str]`: las esperadas que no existen como archivo, en el orden de `paginas_esperadas()`.
- Se elimina `_tiene_cache`.

### Paso 1. Tests (añádelos a `tests/test_extract_robustez.py`)
```python
class TestCacheCompleta(BaseAislada):
    """A3: solo una cache con las 45 paginas sirve para construir."""

    def test_paginas_faltantes_lista_lo_que_falta(self):
        mod = cargar_extractor()
        cache = crear_cache_sintetica(self.tmp / "cache")
        self.assertEqual([], mod.paginas_faltantes(cache))
        (cache / "smells" / "comments.html").unlink()
        self.assertEqual(["smells/comments.html"], mod.paginas_faltantes(cache))
        self.assertEqual(45, len(mod.paginas_faltantes(self.tmp / "no-existe")))

    def test_offline_con_cache_a_medias_usa_el_snapshot_y_no_publica(self):
        ref = cargar_extractor()
        todas = ["pattern-{}.html".format(s) for s in ref.PATRONES] + [
            "smells/{}.html".format(s) for s in ref.SMELLS
        ]
        cache = crear_cache_sintetica(
            self.tmp / "cache", omitir=[n for n in todas if n != "pattern-strategy.html"]
        )
        destino = self.tmp / "out.json"
        resultado = ejecutar_aislado(
            self.tmp, "--offline", "--cache-dir", str(cache), "--snapshot", str(CATALOGO_REPO), "--out", str(destino)
        )
        self.assertEqual(0, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertEqual(
            json.loads(CATALOGO_REPO.read_text(encoding="utf-8")),
            json.loads(destino.read_text(encoding="utf-8")),
        )
        salida = (resultado.stdout + resultado.stderr).lower()
        self.assertIn("snapshot", salida)
        self.assertIn("incompleta", salida)
        self.assertFalse((self.tmp / "versionado.json").exists(), "servir el snapshot no republica el versionado")
```

### Paso 2. Comprueba que fallan
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestCacheCompleta -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: 2 errores o fallos y `exit=1`.
- El primero da `AttributeError: ... has no attribute 'paginas_faltantes'`.
- El segundo da `AssertionError: 1 != 0`, porque se construye un catálogo de 1 patrón y la validación de la Tarea 2 lo rechaza.

### Paso 3. Implementa
Reemplaza `_tiene_cache` (`:1197-1202`) por:
```python
def paginas_esperadas():
    """Las 45 paginas que debe tener una cache completa (rutas relativas)."""
    return ["pattern-{}.html".format(slug) for slug in PATRONES] + [
        "smells/{}.html".format(slug) for slug in SMELLS
    ]


def paginas_faltantes(cache_dir):
    """Paginas esperadas que no estan en la cache."""
    cache = Path(cache_dir)
    return [nombre for nombre in paginas_esperadas() if not (cache / nombre).is_file()]
```
En `main`, reemplaza el bloque `if args.offline and not _tiene_cache(cache_dir): return servir_snapshot(...)` por:
```python
    if args.offline:
        faltantes = paginas_faltantes(cache_dir)
        if faltantes:
            print(
                "[AVISO] cache HTML incompleta en {}: faltan {} de {} paginas (p. ej. {}); "
                "se usa el snapshot versionado.".format(
                    cache_dir, len(faltantes), len(paginas_esperadas()), ", ".join(faltantes[:3])
                ),
                file=sys.stderr,
            )
            return servir_snapshot(snapshot, salida)
```
En el docstring del módulo (`:44-47`), cambia "con la cache HTML incompleta" por "con la cache HTML incompleta (falta alguna de las 45 paginas)". Añade también: "Servir el snapshot no republica el versionado ni la copia de config."

### Paso 4. Verifica
Repite los 3 comandos del Paso 4 de la Tarea 2. Lo esperado:
- `test_extract_robustez.py`: `Ran 12 tests`, `OK`.
- Suite: `Ran 123 tests`, `OK (skipped=M)`.
- sha256 sin cambios y nada en `api-exports`.

**Criterio:** `grep -n '_tiene_cache' extract-refactoring-guru.py` no imprime nada.

**Commit:** `git commit --only -m "fix(extractor): con la cache a medias se sirve el snapshot versionado" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

## Tarea 4: el validador exige contenido real (A2)

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`.

**Contrato:**
- `MARCAS_PLACEHOLDER = ("no publica", "sirve para resolver un problema de estructura")`. Son los rellenos que genera el propio extractor, en `extraer_smell` y `componer_intencion`.
- `CAMPOS_CONTENIDO_PATRON = ("nombre", "proposito", "problema", "solucion", "intencion", "aplicabilidad")`.
- `CAMPOS_CONTENIDO_SMELL = ("nombre", "proposito", "signos", "causas", "tratamiento")`.
- `CAMPOS_CONTENIDO_CONVENIENCIA = ("conveniente_si", "no_conveniente_si", "regla")`. Estos solo se revisan por vacíos, no por relleno: la conveniencia derivada de `mediator` cita legítimamente "(el sitio no publica contras…)".
- No se exigen `pros` ni `contras`, porque `mediator` no los publica en el sitio, ni `beneficio` ni `ejemplos`.
- `problemas_de_contenido(tipo: "patron"|"smell", slug, ficha) -> list[str]`. Los mensajes contienen "campos vacios" y "placeholder".
- `problemas_del_catalogo` la llama para cada patrón y cada smell.

### Paso 1. Tests (añádelos a `tests/test_extract_robustez.py`)
```python
class TestContenidoReal(BaseAislada):
    """A2: fichas vacias o con placeholder no pasan, ni al extraer ni en --dry-run-check."""

    def test_smells_sin_signos_por_cambio_de_html_no_se_escriben(self):
        cache = crear_cache_sintetica(self.tmp / "cache", smells_sin_signos=True)
        destino = self.tmp / "out.json"
        resultado = ejecutar_aislado(self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(1, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertFalse(destino.exists())
        self.assertFalse((self.tmp / "versionado.json").exists())
        self.assertIn("placeholder", resultado.stderr)
        self.assertIn("signos", resultado.stderr)

    def test_patrones_sin_secciones_no_se_escriben(self):
        cache = crear_cache_sintetica(self.tmp / "cache", patrones_vacios=True)
        destino = self.tmp / "out.json"
        resultado = ejecutar_aislado(self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(1, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertFalse(destino.exists())
        self.assertIn("campos vacios", resultado.stderr)
        self.assertIn("proposito", resultado.stderr)

    def _dry_run_con(self, modificar):
        data = json.loads(CATALOGO_REPO.read_text(encoding="utf-8"))
        modificar(data)
        ruta = self.tmp / "modificado.json"
        ruta.write_text(json.dumps(data, ensure_ascii=False), encoding="utf-8")
        return ejecutar_aislado(self.tmp, "--dry-run-check", "--out", str(ruta))

    def test_dry_run_check_rechaza_un_proposito_vacio(self):
        resultado = self._dry_run_con(lambda d: d["patrones"]["bridge"].__setitem__("proposito", ""))
        self.assertEqual(1, resultado.returncode, resultado.stdout)
        self.assertIn("bridge", resultado.stdout)
        self.assertIn("proposito", resultado.stdout)

    def test_dry_run_check_rechaza_el_placeholder_en_signos(self):
        def romper(data):
            data["smells"]["comments"]["signos"] = [
                "El sitio no publica una sección de signos y síntomas para este smell."
            ]

        resultado = self._dry_run_con(romper)
        self.assertEqual(1, resultado.returncode, resultado.stdout)
        self.assertIn("comments", resultado.stdout)
        self.assertIn("placeholder", resultado.stdout)

    def test_el_catalogo_versionado_pasa_la_validacion_de_contenido(self):
        mod = cargar_extractor()
        data = json.loads(CATALOGO_REPO.read_text(encoding="utf-8"))
        self.assertEqual([], mod.problemas_del_catalogo(data))
```

### Paso 2. Comprueba que fallan
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestContenidoReal -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: 4 fallos (`AssertionError: 0 != 1`), `test_el_catalogo_versionado_pasa...` en OK y `exit=1`.

### Paso 3. Implementa
Después de `CLAVES_CONVENIENCIA` (`:474`) añade las cuatro constantes del contrato. Antes de `problemas_del_catalogo` añade:
```python
def _sin_contenido(valor):
    """True si el valor es texto vacio o una lista vacia o con algun item vacio."""
    if isinstance(valor, str):
        return not valor.strip()
    if isinstance(valor, list):
        return not valor or any(not isinstance(item, str) or not item.strip() for item in valor)
    return True


def _es_placeholder(valor):
    """True si el valor contiene un texto de relleno que genera el propio extractor."""
    textos = valor if isinstance(valor, list) else [valor]
    unido = " ".join(str(texto) for texto in textos).lower()
    return any(marca in unido for marca in MARCAS_PLACEHOLDER)


def problemas_de_contenido(tipo, slug, ficha):
    """Problemas de CONTENIDO de una ficha ('patron' o 'smell'): vacios y placeholders."""
    campos = CAMPOS_CONTENIDO_PATRON if tipo == "patron" else CAMPOS_CONTENIDO_SMELL
    vacios = [campo for campo in campos if _sin_contenido(ficha.get(campo))]
    placeholders = [
        campo for campo in campos if campo not in vacios and _es_placeholder(ficha.get(campo))
    ]
    conveniencia = ficha.get("conveniencia")
    if not isinstance(conveniencia, dict):
        conveniencia = {}
    vacios += [
        "conveniencia." + campo
        for campo in CAMPOS_CONTENIDO_CONVENIENCIA
        if _sin_contenido(conveniencia.get(campo))
    ]
    problemas = []
    if vacios:
        problemas.append("el {} '{}' tiene campos vacios: {}".format(tipo, slug, ", ".join(vacios)))
    if placeholders:
        problemas.append(
            "el {} '{}' tiene un placeholder en lugar de contenido del sitio en: {}".format(
                tipo, slug, ", ".join(placeholders)
            )
        )
    return problemas
```
En `problemas_del_catalogo`, añade la llamada al final del cuerpo de cada bucle, tras los chequeos que ya hay:
- en el bucle de patrones: `problemas.extend(problemas_de_contenido("patron", slug, patron))`;
- en el bucle de smells: `problemas.extend(problemas_de_contenido("smell", slug, smell))`.

En `validar_catalogo`, cambia el texto `"[OK] cada smell tiene url y conveniencia"` por `"[OK] cada patron y cada smell tienen contenido real (sin vacios ni placeholders)"`.

### Paso 4. Verifica
Repite los 3 comandos de verificación. Lo esperado:
- `test_extract_robustez.py`: `Ran 17 tests`, `OK`.
- Suite: `Ran 128 tests`, `OK (skipped=M)`.
- sha256 sin cambios.

Registra además la validación del catálogo versionado (solo lo lee):
```bash
{ python3 extract-refactoring-guru.py --dry-run-check --out api-exports/refactoring-guru/catalog.json ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: la última línea es `RESULTADO: OK (22 patrones, 23 smells)` y `exit=0`.

**Commit:** `git commit --only -m "fix(extractor): el validador exige contenido real, no placeholders" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

## Tarea 5: un fallo al publicar sale con código 3 (A6); reemplaza el test vacuo del ítem 1

**Decisión y justificación:** si falla la escritura del versionado o de la copia de config, el extractor sale con **3** (`EXIT_FALLO_PUBLICACION`).
- No puede salir con 0: el detector lee primero la copia de config y se quedaría con un catálogo viejo sin que nadie se entere (cron, CI).
- Tampoco sale con 1, que significa "no se construyó ningún catálogo válido; no se escribió nada". Aquí la salida `--out` sí quedó escrita y lo que falló es publicarla. El código distinto le dice al que llama qué reparar.
- El 2 lo reserva argparse para errores de uso.

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_refactoring_guru.py`.

### Paso 1. Tests en `tests/test_extract_refactoring_guru.py`
**Borra** `test_el_extractor_tolera_el_fallo_de_la_copia_de_config` y añade en la clase:
```python
    def _salida_por_defecto_aislada(self):
        return self.aislado / "home" / "Dev" / "api-exports" / "refactoring-guru" / "catalog.json"

    def test_si_falla_la_copia_de_config_sale_con_codigo_3(self):
        """La copia de config es lo PRIMERO que lee el detector: si falla, el exit no puede ser 0."""
        cache = crear_cache_sintetica(self.aislado / "cache")
        bloqueo = self.aislado / "no-es-un-directorio"
        bloqueo.write_text("x", encoding="utf-8")
        config = bloqueo / "refactoring_guru_catalog.json"
        # Sin --out: la salida es la por defecto (bajo el HOME aislado) y por eso se publica en config.
        resultado = self.ejecutar(
            "--offline", "--cache-dir", str(cache), env_extra={"RG_COPIA_CONFIG": str(config)}
        )
        self.assertEqual(3, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertIn("[ERROR]", resultado.stderr)
        self.assertIn(str(config), resultado.stderr)
        self.assertTrue(
            self._salida_por_defecto_aislada().is_file(),
            "la salida si se escribe: lo que fallo es la publicacion",
        )

    def test_si_falla_el_versionado_sale_con_codigo_3(self):
        cache = crear_cache_sintetica(self.aislado / "cache")
        bloqueo = self.aislado / "no-es-un-directorio"
        bloqueo.write_text("x", encoding="utf-8")
        versionado = bloqueo / "catalog.json"
        resultado = self.ejecutar(
            "--offline",
            "--cache-dir",
            str(cache),
            "--out",
            str(self.aislado / "out.json"),
            env_extra={"RG_CATALOGO_VERSIONADO": str(versionado)},
        )
        self.assertEqual(3, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertIn("[ERROR]", resultado.stderr)
        self.assertIn(str(versionado), resultado.stderr)

    def test_con_la_salida_por_defecto_se_publica_en_config(self):
        cache = crear_cache_sintetica(self.aislado / "cache")
        resultado = self.ejecutar("--offline", "--cache-dir", str(cache))
        self.assertEqual(0, resultado.returncode, resultado.stdout + resultado.stderr)
        salida = self._salida_por_defecto_aislada()
        config = self.aislado / "config.json"
        self.assertEqual(salida.read_text(encoding="utf-8"), config.read_text(encoding="utf-8"))
        self.assertTrue((self.aislado / "versionado.json").is_file())
```

### Paso 2. Comprueba que fallan
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_refactoring_guru.py' -k codigo_3 -k se_publica_en_config -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: los dos `..._codigo_3` fallan con `AssertionError: 3 != 0`, `..._se_publica_en_config` queda en OK y `exit=1`.

### Paso 3. Implementa
- Junto a `ENV_COPIA_CONFIG` añade `EXIT_FALLO_PUBLICACION = 3`.
- Reemplaza `publicar` por:
```python
def publicar(catalogo, salida):
    """Publica un catalogo YA VALIDADO: versionado y (si la salida es la por defecto) config.

    Devuelve 0 si todo se publico y EXIT_FALLO_PUBLICACION (3) si fallo algo: la
    salida ya esta escrita, pero el detector puede estar leyendo un catalogo viejo.
    """
    salida = Path(salida)
    fallos = []
    versionado = ruta_versionado()
    try:
        if versionado.resolve() != salida.resolve():
            escribir_json(catalogo, versionado)
            print("[OK] catalogo versionado en {}".format(versionado))
    except OSError as exc:
        fallos.append("no se pudo versionar el catalogo en {}: {}".format(versionado, exc))
    if salida.resolve() == SALIDA_POR_DEFECTO.resolve() and not copiar_a_config(catalogo):
        fallos.append(
            "no se pudo copiar a {}: el detector sigue leyendo el catalogo anterior".format(
                ruta_copia_config()
            )
        )
    for fallo in fallos:
        print("[ERROR] {}".format(fallo), file=sys.stderr)
    return EXIT_FALLO_PUBLICACION if fallos else 0
```
- En el docstring del módulo, antes de `Uso:`, añade:
```
VARIABLES DE ENTORNO (las usan los tests para no tocar el repo ni ~/.config):
  RG_CATALOGO_VERSIONADO  ruta del catalogo versionado a escribir (por defecto el del repo).
  RG_COPIA_CONFIG         ruta de la copia que lee el detector
                          (por defecto ~/.config/universal-pattern-detector/refactoring_guru_catalog.json).

CODIGOS DE SALIDA:
  0  catalogo valido escrito y publicado (o snapshot valido servido).
  1  no hay catalogo valido (incompleto, vacio, con placeholders o sin snapshot): NO se escribe nada.
  3  la salida se escribio, pero fallo publicar el versionado o la copia de config.
```

### Paso 4. Verifica
Repite los 3 comandos de verificación. Lo esperado: suite con `Ran 130 tests`, `OK (skipped=M)`, y sha256 sin cambios.

**Commit:** `git commit --only -m "fix(extractor): un fallo al publicar el versionado o la copia de config sale con codigo 3" -- extract-refactoring-guru.py tests/test_extract_refactoring_guru.py`

## Tarea 6: HTML validado antes de cachear y origen declarado en meta (A8)

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`.

**Contratos:**
- `obtener_html(cache_dir, nombre_cache, url, offline, estado_live, problemas_de_html=None) -> (html|None, "red"|"cache"|None)`.
- `estado_live = {"activo": bool, "motivo": str|None}`.
- `_validador_de_pagina(tipo, slug, categoria) -> callable(html) -> list[str]`. Reutiliza `extraer_*` y `problemas_de_contenido`.
- `guardar_cache` usa `_escribir_atomico`.
- `meta` añade dos campos:
  - `"live": {"intentado": bool, "desactivado_por": str|None}`;
  - `"origen_html": {"red": [nombres ordenados], "cache": [nombres ordenados]}`.

### Paso 1. Tests (añádelos a `tests/test_extract_robustez.py`)
```python
class TestCacheHtmlValidada(BaseAislada):
    """A8: una pagina de error no envenena la cache y meta dice de donde vino cada pagina."""

    PAGINA_DE_ERROR = (
        "<!DOCTYPE html><html><body><h1>503 Service Unavailable</h1><p>Vuelve mas tarde.</p></body></html>"
    )

    def huella_cache(self, cache):
        return {str(p.relative_to(cache)): p.read_bytes() for p in sorted(cache.rglob("*.html"))}

    def test_una_pagina_de_error_con_http_200_no_se_cachea(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        antes = self.huella_cache(cache)
        destino = self.tmp / "out.json"
        with mock.patch.object(mod, "descargar", return_value=self.PAGINA_DE_ERROR):
            codigo, out, err = self.correr_main(mod, "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, codigo, out + err)
        self.assertEqual(antes, self.huella_cache(cache), "la pagina de error piso la cache")
        self.assertIn("no se cachea", err)
        meta = json.loads(destino.read_text(encoding="utf-8"))["meta"]
        self.assertEqual(45, len(meta["origen_html"]["cache"]))
        self.assertEqual([], meta["origen_html"]["red"])
        self.no_hay_trampas()

    def test_un_fallo_de_red_queda_declarado_en_meta(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        destino = self.tmp / "out.json"
        with mock.patch.object(mod, "descargar", side_effect=OSError("sin red (test)")) as falso:
            codigo, out, err = self.correr_main(mod, "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, codigo, out + err)
        self.assertEqual(1, falso.call_count, "tras el primer fallo no se insiste contra la red")
        meta = json.loads(destino.read_text(encoding="utf-8"))["meta"]
        self.assertTrue(meta["live"]["intentado"])
        self.assertIn("sin red (test)", meta["live"]["desactivado_por"])
        self.assertEqual(45, len(meta["origen_html"]["cache"]))
        self.assertIn("la red se desactivo", err)

    def test_las_paginas_validas_de_la_red_se_cachean_y_se_declaran(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = self.tmp / "cache-vacia"
        cache.mkdir()
        destino = self.tmp / "out.json"
        with mock.patch.object(mod, "descargar", side_effect=html_por_url):
            codigo, out, err = self.correr_main(mod, "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, codigo, out + err)
        self.assertEqual([], mod.paginas_faltantes(cache), "las 45 paginas validas quedan cacheadas")
        meta = json.loads(destino.read_text(encoding="utf-8"))["meta"]
        self.assertEqual(45, len(meta["origen_html"]["red"]))
        self.assertEqual([], meta["origen_html"]["cache"])
        self.assertIsNone(meta["live"]["desactivado_por"])

    def test_en_offline_meta_declara_que_todo_vino_de_la_cache(self):
        cache = crear_cache_sintetica(self.tmp / "cache")
        destino = self.tmp / "out.json"
        resultado = ejecutar_aislado(self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, resultado.returncode, resultado.stdout + resultado.stderr)
        meta = json.loads(destino.read_text(encoding="utf-8"))["meta"]
        self.assertFalse(meta["live"]["intentado"])
        self.assertIsNone(meta["live"]["desactivado_por"])
        self.assertEqual(45, len(meta["origen_html"]["cache"]))
        self.assertEqual([], meta["origen_html"]["red"])
```

### Paso 2. Comprueba que fallan
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestCacheHtmlValidada -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: 4 fallos o errores y `exit=1`.
- La página de error da `AssertionError: 1 != 0`, porque se cacheó, se construyó con ella y la validación la rechazó.
- Los otros tres dan `KeyError: 'origen_html'` o `KeyError: 'live'`.

### Paso 3. Implementa
- `guardar_cache`: cambia el cuerpo del `try` por `_escribir_atomico(ruta, html)` y conserva el `except OSError` con su aviso.
- Reemplaza `obtener_html` por:
```python
def obtener_html(cache_dir, nombre_cache, url, offline, estado_live, problemas_de_html=None):
    """HTML de una pagina y de donde salio: (html, "red" | "cache") o (None, None).

    Live si se puede; si no, la cache local. El HTML descargado se valida con
    `problemas_de_html` ANTES de cachearlo: una pagina de error servida con
    HTTP 200 (o un rediseno del sitio) no pisa la copia buena de la cache.
    Si una descarga falla se desactiva el live para el resto de la corrida
    (no se insiste 45 veces contra la red) y el motivo queda en
    estado_live["motivo"], que construir_catalogo publica en meta.live.
    """
    ruta_cache = Path(cache_dir) / nombre_cache
    if not offline and estado_live["activo"]:
        try:
            html = descargar(url)
        except Exception as exc:  # noqa: BLE001 - cualquier falla cae a la cache
            print(
                "[AVISO] no se pudo descargar {} ({}); se usa la cache local".format(url, exc),
                file=sys.stderr,
            )
            estado_live["activo"] = False
            estado_live["motivo"] = "{}: {}".format(url, exc)
        else:
            problemas = problemas_de_html(html) if problemas_de_html else []
            if problemas:
                print(
                    "[AVISO] el HTML descargado de {} no parece la pagina esperada ({}); "
                    "no se cachea y se usa la cache local".format(url, "; ".join(problemas)),
                    file=sys.stderr,
                )
            else:
                guardar_cache(ruta_cache, html)
                return html, "red"
    if ruta_cache.exists():
        return ruta_cache.read_text(encoding="utf-8", errors="replace"), "cache"
    return None, None
```
- Reemplaza `construir_catalogo` por:
```python
def _validador_de_pagina(tipo, slug, categoria):
    """Funcion html -> problemas, para validar una pagina descargada antes de cachearla."""
    extraer = extraer_patron if tipo == "patron" else extraer_smell

    def problemas(html):
        return problemas_de_contenido(tipo, slug, extraer(slug, categoria, html))

    return problemas


def construir_catalogo(cache_dir, offline):
    """Arma el catalogo completo desde la cache (o desde la red si se puede)."""
    cache_dir = Path(cache_dir)
    estado_live = {"activo": not offline, "motivo": None}
    origen_html = {"red": [], "cache": []}

    patrones = {}
    for slug, categoria in PATRONES.items():
        nombre_cache = "pattern-{}.html".format(slug)
        html, origen = obtener_html(
            cache_dir, nombre_cache, URL_PATRONES + "/" + slug, offline, estado_live,
            _validador_de_pagina("patron", slug, categoria),
        )
        if html is None:
            print("[AVISO] no hay HTML para el patron {}".format(slug), file=sys.stderr)
            continue
        origen_html[origen].append(nombre_cache)
        patrones[slug] = extraer_patron(slug, categoria, html)

    smells = {}
    for slug in SMELLS:
        nombre_cache = "smells/{}.html".format(slug)
        categoria = CATEGORIA_POR_SMELL.get(slug, "other")
        html, origen = obtener_html(
            cache_dir, nombre_cache, URL_SMELLS + "/" + slug, offline, estado_live,
            _validador_de_pagina("smell", slug, categoria),
        )
        if html is None:
            print("[AVISO] no hay HTML para el smell {}".format(slug), file=sys.stderr)
            continue
        origen_html[origen].append(nombre_cache)
        smells[slug] = extraer_smell(slug, categoria, html)

    if estado_live["motivo"]:
        print(
            "[AVISO] la red se desactivo en esta corrida ({}); {} paginas salieron de la cache local.".format(
                estado_live["motivo"], len(origen_html["cache"])
            ),
            file=sys.stderr,
        )

    return {
        "meta": {
            "fuente": "https://refactoring.guru/",
            "idioma": "es",
            "version": 1,
            "generado": datetime.now(timezone.utc).isoformat(),
            "offline": bool(offline),
            "cache_dir": str(cache_dir),
            "live": {"intentado": not offline, "desactivado_por": estado_live["motivo"]},
            "origen_html": {
                "red": sorted(origen_html["red"]),
                "cache": sorted(origen_html["cache"]),
            },
        },
        "patrones": patrones,
        "smells": smells,
        "mapeo_lenguajes": MAPEO_LENGUAJES,
    }
```

### Paso 4. Verifica
Repite los 3 comandos de verificación. Lo esperado:
- `test_extract_robustez.py`: `Ran 21 tests`, `OK`.
- Suite: `Ran 134 tests`, `OK (skipped=M)`.
- sha256 sin cambios.

**Commit:** `git commit --only -m "fix(extractor): no se cachea HTML invalido y meta declara el origen de cada pagina" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

## Tarea 7: avisar si el índice del sitio lista entradas que el catálogo no tiene (A9; mínimo)

**Alcance mínimo:**
- Solo lee las páginas de índice que ya están en la caché: `design-patterns.html` y `smells.html`. No las descarga.
- Solo avisa por stderr; no cambia el código de salida ni `meta`.
- Para los patrones solo cuenta los enlaces que cuelgan de la categoría creational, structural o behavioral en la barra lateral. Así ignora `catalog`, `php` y otras páginas que no son patrones; lo comprobé sobre la caché real, que da exactamente los 22.

**Archivos:** `extract-refactoring-guru.py`, `tests/test_extract_robustez.py`.

**Contratos:**
- `slugs_del_indice(cache_dir) -> (set|None, set|None)`: devuelve `None` si falta la página de ese índice.
- `avisar_indice(cache_dir) -> list[str]`: imprime cada aviso con el prefijo `[AVISO]` y devuelve la lista.

### Paso 1. Tests (añádelos a `tests/test_extract_robustez.py`)
```python
class TestIndiceDelSitio(BaseAislada):
    """A9: si el indice del sitio lista algo que el catalogo no tiene, se avisa."""

    def test_slugs_del_indice_ignora_enlaces_que_no_son_patrones(self):
        mod = cargar_extractor()
        cache = crear_cache_sintetica(self.tmp / "cache")
        patrones, smells = mod.slugs_del_indice(cache)
        self.assertEqual(set(mod.PATRONES), patrones)
        self.assertEqual(set(mod.SMELLS), smells)

    def test_avisa_si_el_indice_lista_entradas_que_el_catalogo_no_tiene(self):
        cache = crear_cache_sintetica(
            self.tmp / "cache", indice_extra_patrones=["reactor"], indice_extra_smells=["god-object"]
        )
        destino = self.tmp / "out.json"
        resultado = ejecutar_aislado(self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertIn("indice del sitio", resultado.stderr)
        self.assertIn("reactor", resultado.stderr)
        self.assertIn("god-object", resultado.stderr)

    def test_sin_paginas_de_indice_no_avisa_ni_falla(self):
        cache = crear_cache_sintetica(self.tmp / "cache", con_indice=False)
        destino = self.tmp / "out.json"
        resultado = ejecutar_aislado(self.tmp, "--offline", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, resultado.returncode, resultado.stdout + resultado.stderr)
        self.assertNotIn("indice del sitio", resultado.stderr)
        self.assertEqual((None, None), cargar_extractor().slugs_del_indice(cache))
```

### Paso 2. Comprueba que fallan
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestIndiceDelSitio -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: 3 fallos o errores y `exit=1`.
- `AttributeError: ... 'slugs_del_indice'` en el primero y el tercero.
- `AssertionError: 'indice del sitio' not found` en el segundo.

### Paso 3. Implementa
Añade antes de `copiar_a_config`:
```python
RE_CATEGORIA_INDICE_PATRONES = re.compile(r"^/es/design-patterns/(creational|structural|behavioral)-patterns/?$")
RE_PATRON_INDICE = re.compile(r"^/es/design-patterns/([a-z0-9-]+)/?$")
RE_SMELL_INDICE = re.compile(r'href="/es/smells/([a-z0-9-]+)/?"')


def slugs_del_indice(cache_dir):
    """(patrones, smells) que lista el indice del sitio CACHEADO; None si falta la pagina.

    Patrones: solo los enlaces anidados bajo una categoria (creational/structural/
    behavioral) de la barra lateral; asi se ignoran 'catalog', 'php', etc.
    """
    cache = Path(cache_dir)
    patrones = None
    ruta = cache / "design-patterns.html"
    if ruta.is_file():
        patrones = set()
        raiz = parsear(ruta.read_text(encoding="utf-8", errors="replace"))
        for li in buscar(raiz, tag="li"):
            enlaces = list(buscar(li, tag="a"))
            if not enlaces or not RE_CATEGORIA_INDICE_PATRONES.match(enlaces[0].attrs.get("href", "")):
                continue
            for enlace in enlaces[1:]:
                coincidencia = RE_PATRON_INDICE.match(enlace.attrs.get("href", ""))
                if coincidencia:
                    patrones.add(coincidencia.group(1))
    smells = None
    ruta = cache / "smells.html"
    if ruta.is_file():
        smells = set(RE_SMELL_INDICE.findall(ruta.read_text(encoding="utf-8", errors="replace")))
    return patrones, smells


def avisar_indice(cache_dir):
    """Avisa (stderr) si el indice del sitio lista entradas que el catalogo no cubre."""
    patrones, smells = slugs_del_indice(cache_dir)
    avisos = []
    for tipo, del_indice, esperados in (("patrones", patrones, PATRONES), ("smells", smells, SMELLS)):
        nuevos = sorted((del_indice or set()) - set(esperados))
        if nuevos:
            avisos.append(
                "el indice del sitio lista {} que el catalogo no tiene: {} "
                "(revisa PATRONES/SMELLS)".format(tipo, ", ".join(nuevos))
            )
    for aviso in avisos:
        print("[AVISO] {}".format(aviso), file=sys.stderr)
    return avisos
```
En `main`, justo después de `catalogo = construir_catalogo(cache_dir, offline=args.offline)`, añade la línea `avisar_indice(cache_dir)`.

### Paso 4. Verifica
Repite los 3 comandos de verificación. Lo esperado:
- `test_extract_robustez.py`: `Ran 24 tests`, `OK`.
- Suite: `Ran 137 tests`, `OK (skipped=M)`.
- sha256 sin cambios.

**Commit:** `git commit --only -m "feat(extractor): avisar si el indice del sitio lista entradas fuera del catalogo" -- extract-refactoring-guru.py tests/test_extract_robustez.py`

## Tarea 8: cubrir las ramas de reverse-api con un `uvx` falso (ítem 3)

Son tests de comportamiento que ya existe, y deben pasar desde el principio. Si alguno falla, es un bug real: **detente y repórtalo**, no cambies el código del extractor.

**Archivos:** `tests/test_extract_robustez.py`, `tests/test_extract_refactoring_guru.py`.

### Paso 1. Añade a `tests/test_extract_robustez.py`
```python
class TestReverseApi(BaseAislada):
    """Ramas reales de ejecutar_reverse_api, con un `uvx` falso en PATH (sin red)."""

    def uvx_falso(self, cuerpo):
        bin_dir = self.tmp / "bin"
        bin_dir.mkdir(exist_ok=True)
        uvx = bin_dir / "uvx"
        uvx.write_text(
            '#!/bin/sh\necho "$@" >> {}\n{}\n'.format(self.tmp / "llamadas.txt", cuerpo), encoding="utf-8"
        )
        uvx.chmod(0o755)
        return bin_dir

    def llamadas(self):
        ruta = self.tmp / "llamadas.txt"
        return ruta.read_text(encoding="utf-8").splitlines() if ruta.exists() else []

    def correr_reverse_api(self, mod, path, offline=False):
        out, err = io.StringIO(), io.StringIO()
        with mock.patch.dict(os.environ, {"PATH": str(path)}), contextlib.redirect_stdout(out), contextlib.redirect_stderr(err):
            resultado = mod.ejecutar_reverse_api(self.tmp / "cache", offline=offline)
        return resultado, out.getvalue(), err.getvalue()

    def test_sin_uvx_avisa_y_devuelve_false(self):
        mod = cargar_extractor()
        vacio = self.tmp / "bin-vacio"
        vacio.mkdir()
        resultado, out, err = self.correr_reverse_api(mod, vacio)
        self.assertFalse(resultado)
        self.assertIn("no esta instalado", err)

    def test_uvx_que_falla_avisa_con_el_codigo_y_prueba_la_siguiente_plantilla(self):
        mod = cargar_extractor()
        bin_dir = self.uvx_falso('echo "fallo simulado" >&2\nexit 3')
        resultado, out, err = self.correr_reverse_api(mod, bin_dir)
        self.assertFalse(resultado)
        self.assertIn("salio con codigo 3", err)
        self.assertIn("fallo simulado", err)
        llamadas = self.llamadas()
        self.assertEqual(2, len(llamadas))
        self.assertIn("collector", llamadas[0])
        self.assertIn("agent", llamadas[1])

    def test_uvx_que_no_termina_supera_el_timeout_y_no_cuelga(self):
        mod = cargar_extractor()
        bin_dir = self.uvx_falso("exec /bin/sleep 30")
        inicio = time.monotonic()
        with mock.patch.object(mod, "TIMEOUT_REVERSE_API", 0.5):
            resultado, out, err = self.correr_reverse_api(mod, bin_dir)
        self.assertLess(time.monotonic() - inicio, 10)
        self.assertFalse(resultado)
        self.assertIn("timeout", err)
        self.assertEqual(2, len(self.llamadas()))

    def test_uvx_que_termina_bien_devuelve_true(self):
        mod = cargar_extractor()
        bin_dir = self.uvx_falso("exit 0")
        resultado, out, err = self.correr_reverse_api(mod, bin_dir)
        self.assertTrue(resultado)
        self.assertIn("[OK] reverse-api-engineer (collector)", out)
        self.assertEqual(1, len(self.llamadas()))

    def test_offline_no_invoca_uvx(self):
        mod = cargar_extractor()
        bin_dir = self.uvx_falso("exit 0")
        resultado, out, err = self.correr_reverse_api(mod, bin_dir, offline=True)
        self.assertFalse(resultado)
        self.assertEqual([], self.llamadas())
        self.assertIn("--offline", err)

    def test_main_con_reverse_api_que_falla_igual_escribe_el_catalogo(self):
        mod = self.aislar_modulo(cargar_extractor())
        cache = crear_cache_sintetica(self.tmp / "cache")
        bin_dir = self.uvx_falso("exit 3")
        destino = self.tmp / "out.json"
        with mock.patch.dict(os.environ, {"PATH": str(bin_dir)}), mock.patch.object(
            mod, "descargar", side_effect=OSError("sin red (test)")
        ):
            codigo, out, err = self.correr_main(mod, "--reverse-api", "--cache-dir", str(cache), "--out", str(destino))
        self.assertEqual(0, codigo, out + err)
        self.assertIn("salio con codigo 3", err)
        self.assertEqual(22, len(json.loads(destino.read_text(encoding="utf-8"))["patrones"]))
        self.no_hay_trampas()
```

### Paso 2. Reemplaza el test del archivo antiguo
En `tests/test_extract_refactoring_guru.py`, reemplaza `test_reverse_api_es_opcional_y_no_rompe_la_extraccion` por:
```python
    def test_reverse_api_es_opcional_y_no_rompe_la_extraccion(self):
        """--reverse-api en --offline NO invoca uvx (aunque exista en PATH) y la extraccion sigue."""
        fuente = SCRIPT.read_text(encoding="utf-8")
        self.assertIn("reverse-api-engineer", fuente)
        self.assertIn("--reverse-api", fuente)

        bin_dir = self.aislado / "bin"
        bin_dir.mkdir()
        llamadas = self.aislado / "llamadas.txt"
        uvx = bin_dir / "uvx"
        uvx.write_text('#!/bin/sh\necho "$@" >> {}\nexit 0\n'.format(llamadas), encoding="utf-8")
        uvx.chmod(0o755)
        cache = crear_cache_sintetica(self.aislado / "cache")
        destino = self.aislado / "catalog.json"
        resultado = self.ejecutar(
            "--offline", "--reverse-api", "--cache-dir", str(cache), "--out", str(destino),
            env_extra={"PATH": str(bin_dir)},
        )
        self.assertEqual(0, resultado.returncode, "stderr:\n{}".format(resultado.stderr[-4000:]))
        self.assertFalse(llamadas.exists(), "en --offline no se debe invocar uvx")
        self.assertIn("--offline", resultado.stderr)
        self.assertEqual(22, len(self.cargar_catalogo(destino)["patrones"]))
```
Las ramas que corren `uvx` sin `--offline` se prueban en proceso, en `TestReverseApi`, porque por subproceso intentarían descargar de verdad con httpx.

### Paso 3. Verifica
```bash
{ python3 -m unittest discover -s tests -p 'test_extract_robustez.py' -k TestReverseApi -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
```
Lo esperado: `Ran 6 tests`, `OK`.

Después repite la suite completa y el sha256. Lo esperado: `Ran 143 tests`, `OK (skipped=M)`, y sha256 sin cambios.

**Commit:** `git commit --only -m "test(extractor): cubrir las ramas de reverse-api con un uvx falso" -- tests/test_extract_robustez.py tests/test_extract_refactoring_guru.py`

## Tarea 9: cierre

Corre y registra todo:
```bash
V=.superpowers/minimax/rg-extractor-robustez/verificacion.txt
{ python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tail -4 ; echo "exit=${PIPESTATUS[0]}"; } 2>&1 | tee -a "$V"
{ REFACTORING_GURU_CACHE=/home/cesar/Dev/api-exports/refactoring-guru/cache python3 -m unittest discover -s tests -p 'test_extract_refactoring_guru.py' -k test_el_catalogo_publicado_se_reproduce_desde_la_cache_real -v ; echo "exit=$?"; } 2>&1 | tee -a "$V"
{ python3 extract-refactoring-guru.py --dry-run-check --out api-exports/refactoring-guru/catalog.json ; echo "exit=$?"; } 2>&1 | tee -a "$V"
{ grep -n '/home/cesar' extract-refactoring-guru.py ; echo "exit=$?"; } 2>&1 | tee -a "$V"
{ red-team-fuzzer . ; echo "exit=$?"; } 2>&1 | tee -a "$V"
{ ./universal-pattern-detector --with-semgrep --base f1cf612 . ; echo "exit=$?"; } 2>&1 | tee -a "$V"
{ sha256sum api-exports/refactoring-guru/catalog.json; git status --short; } 2>&1 | tee -a "$V"
```
Lo esperado:
1. Suite: `Ran 143 tests`, `OK (skipped=M)`, `exit=0`.
2. Caché real: `Ran 1 test`, `OK`, `exit=0`. Este test solo lee la caché real y escribe en un directorio temporal.
3. Validación: `RESULTADO: OK (22 patrones, 23 smells)`, `exit=0`.
4. `grep` no imprime nada y da `exit=1`.
5. y 6. Registra el exit code tal cual.
   - Si `red-team-fuzzer` reporta hallazgos ALTOS en `extract-refactoring-guru.py` o `tests/test_extract_robustez.py`, cópialos en el reporte y **no los arregles** sin plan.
   - Los hallazgos en archivos de otros frentes solo se mencionan.
   - Del detector, reporta cualquier hallazgo sobre los dos archivos tocados.
7. El sha256 es igual a SHA_INICIAL y `git status --short` solo muestra `.superpowers/`. **Nada de `api-exports/`.**

**Commit de cierre:**
```bash
git add .superpowers/minimax/rg-extractor-robustez/verificacion.txt
git commit --only -m "docs(verificacion): cierre del frente rg-extractor-robustez" -- .superpowers/minimax/rg-extractor-robustez/verificacion.txt
```

**Criterios de aceptación del frente:**
- A1, A2, A3, A6, A7, A8 y A9 tienen cada uno al menos un test que fallaba antes del arreglo y pasa después.
- Ningún test escribe en `api-exports/` ni en el `~/.config` real.
- La suite queda verde, con 143 tests.

## Fuera de alcance
- Regenerar o editar `api-exports/refactoring-guru/catalog.json`. Los campos nuevos de `meta` (`live`, `origen_html`) aparecerán la próxima vez que César corra una extracción real. Ese cambio en el versionado es esperado y no forma parte de este frente.
- Descargar en vivo las páginas de índice, guardar los avisos del índice en `meta` o descubrir slugs nuevos de forma automática. A9 solo avisa.
- Corregir de verdad la ruta `--reverse-api` contra el sitio (red, cuota, navegador). Solo se prueban sus ramas de degradación.
- `universal-pattern-detector`, `pattern-detector.py`, `audit-ecosistema-patrones.py`, `tests/test_audit_ecosistema.py`, `tests/test_detector_*.py` y `tests/test_catalogos_sincronizados.py`, que están en otros frentes.
- Cambiar la regla de cuándo se copia a config (solo cuando `--out` es la salida por defecto).
- Proponer patrones de diseño: ningún punto de este frente tiene 3 o más casos concretos que lo justifiquen.

PLAN_LISTO
