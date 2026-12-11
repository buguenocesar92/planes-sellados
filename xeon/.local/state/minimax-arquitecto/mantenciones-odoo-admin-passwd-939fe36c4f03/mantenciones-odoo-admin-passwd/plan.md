# Plan: mantenciones-odoo-admin-passwd

Repo: `Hefesto-spa/hefesto-mantenciones-odoo`. Rama `feature/odoo-admin-passwd`, desde `origin/main` f304e4d. El PR va contra `main`, la única rama.
**Zona sensible:** la clave maestra de Odoo y la exposición del servicio. Construye sonnet; revisan Copilot cuenta 2 y Antigravity cuenta 1.

## Datos de cliente: no

## Diagnóstico

Odoo **no expande variables de entorno** en `odoo.conf`: lo lee con `configparser` tal cual. Lo verifiqué en el entrypoint oficial de la imagen `odoo:19.0` (`odoo/docker` 19.0/entrypoint.sh). Ese entrypoint pasa siempre `--db_host`, `--db_port`, `--db_user` y `--db_password`. Si la clave existe en `$ODOO_RC`, usa el valor del conf; si no, el del entorno (`HOST`/`POSTGRES_USER`/`POSTGRES_PASSWORD`). Tampoco lee `ADMIN_PASSWD`.

1. **Clave maestra pública.** `compose/odoo.conf:29` tiene `admin_passwd = ${ADMIN_PASSWD}`, y `compose/docker-compose.yaml:30` monta ese archivo tal cual en `/etc/odoo/odoo.conf`. La clave maestra efectiva es el texto literal `${ADMIN_PASSWD}`, que está en un repo. Con ella se controla `/web/database/*`: backup, drop y restore.
   - `docker-compose.yaml:27` pasa `ADMIN_PASSWD` al entorno, pero nadie lo lee.
   - El arranque no falla.
2. **Credenciales de base rotas.** `compose/odoo.conf:5-8` tiene `db_user`, `db_password`, `db_name` y `dbfilter` como literales `${POSTGRES_*}`.
   - Como `db_user` y `db_password` están en el conf, el entrypoint no inyecta los valores reales: Odoo se conecta como el usuario literal `${POSTGRES_USER}`.
   - `dbfilter = ${POSTGRES_DB}` es una regex literal que no filtra lo pensado.
3. **Puerto en todas las interfaces.** `compose/docker-compose.yaml:31-32` publica `"8069:8069"` en 0.0.0.0, con `proxy_mode = True` (`odoo.conf:12`). Cualquiera que llegue directo al puerto falsifica `X-Forwarded-*`. El borde legítimo es el proxy de Coolify (comentario de `docker-compose.yaml:1-2`).
4. `list_db = False` (`odoo.conf:9`) ya está bien, y se conserva.
5. **No hay test** de nada de esto. `make test` (`Makefile:11-12`) solo corre `mappings.test_import`, y `.github/workflows/tests.yml` corre `make test`, `tests.test_ci_workflow` y `make seed-validate`.

**Solución (patrón de `hefesto-reservas-odoo`, adaptado a Coolify, donde no hay paso manual en el host):**
- `compose/odoo.conf` pasa a ser una plantilla con `__ADMIN_PASSWD__` y `^__DB_NAME__$`, y sin `db_user`, `db_password` ni `db_name`.
- `compose/Dockerfile` (`FROM odoo:19.0`) copia la plantilla y el renderizador dentro de la imagen. Coolify, con git source, no garantiza que los archivos del repo queden junto al compose en el host, así que un bind mount podría montar un directorio vacío. El servicio `odoo` pasa de `image:` a `build:`.
- `compose/render_odoo_conf.py` (stdlib) es el `ENTRYPOINT` de esa imagen:
  - valida `ADMIN_PASSWD` (32 caracteres o más, sin marcador, sin `${`, sin `REEMPLAZAR`, sin espacios) y `POSTGRES_DB` (`^[A-Za-z0-9_]+$`);
  - escribe `$ODOO_RC=/tmp/odoo.conf` con 0600, saca `ADMIN_PASSWD` del entorno y hace `execv` del `/entrypoint.sh` oficial;
  - si algo falla, sale sin escribir nada y el contenedor no arranca.
- El servicio `odoo` deja de publicar puertos: el proxy de Coolify llega por la red de Docker. Así ninguna variable (`ISLA_BIND_IP=0.0.0.0`) puede volver a exponerlo.
- El despliegue es solo desde el repo (git source): pegado inline, Coolify no trae la plantilla ni el renderizador. El runbook (`docs/INSTALACION.md`) deja de usar el gestor web de bases, que `list_db = False` cierra, y pasa a inicializar con `-i base`.

Prueba en seco (6-dic), sobre `git archive` de f304e4d, con el test de la Tarea 1 y la solución de la Tarea 2:
- rojo: `Ran 22 tests`, `FAILED (failures=13, errors=8)`;
- verde: `Ran 22 tests`, `OK`;
- `tests.test_ci_workflow` y `mappings.test_import` siguen en OK;
- ruff 0.17.6 limpio en los dos archivos Python.

## Historial de crítica

Gemelo de `distribuidora-odoo-admin-passwd` (sellado el 6-dic, opus SIN_OBJECIONES en la ronda 7). Los archivos de `compose/` y el `Makefile` son idénticos, salvo el nombre; solo cambian el dominio y las líneas de `docs/INSTALACION.md`. Historial heredado:

- Ronda 1 del gemelo (opus): 5 objeciones, todas aplicadas.
  - New Resource por repo privado y numeración de §1.
  - `list_db` oculta el gestor, pero no lo cierra.
  - Docstring: «copiada», no «montada».
  - Log `HTTP service (werkzeug) running`.

- Ronda 1 (opus): 8 objeciones, todas aplicadas.
  - Marcadores validados y sustituidos solo en su línea (regex anclada), y fuera del comentario.
  - Runbook sin gestor de bases.
  - Despliegue solo por git source.
  - `env.example` sin valor de clave.
  - Test de que el error no filtra la clave.
  - Clave con `__DB_NAME__` intacta.
  - `git add` antes de verificar.
  - `odoo` sin `ports`.
- Ronda 2 (opus): 6 objeciones, todas aplicadas.
  - El import de §4 usa la clave del usuario admin, no la maestra.
  - `-i base` con el nombre literal, en el directorio del recurso.
  - Base Directory `/compose`.
  - Sin `logfile`, el log va a stderr.
  - Pasos 3 y 4 sin pausa, o sin dominio.
  - Test de `env.example`.
- Ronda 3 (opus): 5 objeciones, todas aplicadas.
  - Plantilla y renderizador dentro de la imagen (`compose/Dockerfile`), sin bind mounts.
  - Dominio con `:8069` como puerto interno para Coolify.
  - `ADMIN_PASSWD` sale del entorno antes del `execv`.
  - Tests de `ODOO_RC` ausente o igual a la plantilla.
  - Ningún servicio publica puertos.
  - `-i base` desde la terminal del contenedor, no con `docker compose run`.
- Ronda 4 (opus): 4 objeciones, todas aplicadas.
  - `-i base` con `--no-http --workers 0 --max-cron-threads 0`.
  - `fullmatch` para `POSTGRES_DB`.
  - Mensaje real de falta de clave en el runbook.
  - `realpath` contra un alias (symlink) de la plantilla.
- Ronda 5 (opus): 3 objeciones menores, todas aplicadas.
  - Reemplazos del doc de abajo hacia arriba, con texto ancla, y aserciones de la tabla.
  - Frase del entrypoint corregida.
  - §0 dice que la imagen se construye.
- Ronda 6 (opus): 5 objeciones, todas aplicadas.
  - Test de las constantes `PLANTILLA` y `ENTRYPOINT`.
  - Test de la receta `make test`.
  - `id -un` antes de `-i base`.
  - `compose/.dockerignore`.
  - Qué hacer si un escáner marca `os.execv`.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Es un script de arranque de 50 líneas con una función pura (`renderizar`) y un `main` que escribe y delega. Ningún patrón documentado agrega valor.

## Reglas para el constructor

- **Sin carga en el Xeon.**
  - Permitido en local: editar, `git`, `python3 -m unittest …`, `make test`, `ruff check <archivos>` (ruff 0.17.6 está en el host), y `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, estos dos solo dentro de `verificar.sh … final`.
  - Prohibido: docker y `docker compose`, `pip install`, builds, `~/bin/carga-segura`, `gh` y red.
- Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- **Secretos.** Nunca leas, crees ni edites un `.env` ni `compose/.env`. Nunca escribas una clave real: en los tests y en los ejemplos solo van valores obviamente falsos.
- **Commits.**
  - Archivos nuevos: primero `git add -- <rutas>` y después `git -c core.fsmonitor=false commit --only -- <rutas>`.
  - Mensaje en español, sin `Co-Authored-By` ni atribución a una IA.
  - Nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`. Si un hook bloquea, escribe `bloqueo.md` con el comando y el mensaje, y PARA.
  - Nada de push ni de PR.
- **Verificaciones.**
  - Cada una se registra con `bash $S/verificar.sh mantenciones-odoo-admin-passwd <N|final> [--rojo] '<comando>'`.
  - `verificacion.txt` solo se anexa.
  - Si tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe `bloqueo.md` y PARA.
- **Alcance:** solo los archivos que nombra cada tarea. No toques `mappings/`, `seed/`, `scripts/`, `.github/`, ningún doc salvo `docs/INSTALACION.md` ni `tests/test_ci_workflow.py`.

## Tarea 1: test de contrato de seguridad (rojo)

Crea `tests/test_odoo_conf_seguro.py` con este contenido exacto:

```python
"""Contrato de seguridad del despliegue Odoo: clave maestra real, sin gestor de bases, puerto local.

Odoo no expande variables de entorno en odoo.conf: un `${ADMIN_PASSWD}` o un marcador que llegue
tal cual a Odoo es una clave maestra publica. La clave se inyecta al arrancar el contenedor con
compose/render_odoo_conf.py, que falla si falta, es corta o sigue siendo un marcador.
"""

import importlib.util
import os
import stat
import tempfile
import unittest
from pathlib import Path
from unittest import mock

import yaml

ROOT = Path(__file__).resolve().parents[1]
CONF = ROOT / "compose" / "odoo.conf"
COMPOSE = ROOT / "compose" / "docker-compose.yaml"
RENDER = ROOT / "compose" / "render_odoo_conf.py"
ENV_EJEMPLO = ROOT / "compose" / "env.example"
DOCKERFILE = ROOT / "compose" / "Dockerfile"
DOCS = ROOT / "docs" / "INSTALACION.md"
CLAVE = "k" * 40
ENTORNO = {"ADMIN_PASSWD": CLAVE, "POSTGRES_DB": "tenant_01", "ODOO_RC": "/tmp/odoo.conf"}


def _render():
    spec = importlib.util.spec_from_file_location("render_odoo_conf", RENDER)
    modulo = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(modulo)
    return modulo


def _odoo() -> dict:
    return yaml.safe_load(COMPOSE.read_text(encoding="utf-8"))["services"]["odoo"]


def _opciones() -> dict:
    opciones = {}
    for linea in CONF.read_text(encoding="utf-8").splitlines():
        texto = linea.strip()
        if texto and not texto.startswith((";", "#", "[")) and "=" in texto:
            clave, valor = texto.split("=", 1)
            opciones[clave.strip()] = valor.strip()
    return opciones


class PlantillaConf(unittest.TestCase):
    def test_sin_variables_que_odoo_no_expande(self) -> None:
        self.assertNotIn("${", CONF.read_text(encoding="utf-8"))

    def test_clave_maestra_y_base_son_marcadores(self) -> None:
        opciones = _opciones()
        self.assertEqual(opciones.get("admin_passwd"), "__ADMIN_PASSWD__")
        self.assertEqual(opciones.get("dbfilter"), "^__DB_NAME__$")

    def test_marcadores_solo_en_su_linea(self) -> None:
        texto = CONF.read_text(encoding="utf-8")
        self.assertEqual(texto.count("__ADMIN_PASSWD__"), 1)
        self.assertEqual(texto.count("__DB_NAME__"), 1)

    def test_gestor_de_bases_cerrado(self) -> None:
        self.assertEqual(_opciones().get("list_db"), "False")

    def test_log_a_stderr_para_coolify(self) -> None:
        self.assertNotIn("logfile", _opciones())

    def test_credenciales_de_postgres_vienen_del_entorno(self) -> None:
        opciones = _opciones()
        for clave in ("db_user", "db_password", "db_name"):
            self.assertNotIn(clave, opciones)


class ComposeOdoo(unittest.TestCase):
    def test_imagen_propia_sin_montar_archivos_del_repo(self) -> None:
        # Coolify no garantiza los archivos del repo junto al compose: van dentro de la imagen.
        odoo = _odoo()
        self.assertEqual(odoo.get("build"), {"context": ".", "dockerfile": "Dockerfile"})
        self.assertNotIn("image", odoo)
        self.assertNotIn("entrypoint", odoo)
        self.assertEqual(odoo.get("volumes"), ["odoo-web-data:/var/lib/odoo"])

    def test_dockerfile_arranca_por_el_renderizador(self) -> None:
        lineas = [x for x in DOCKERFILE.read_text(encoding="utf-8").splitlines() if x and not x.startswith("#")]
        self.assertEqual(lineas, [
            "FROM odoo:19.0",
            "COPY odoo.conf /etc/odoo/odoo.conf.tpl",
            "COPY render_odoo_conf.py /etc/odoo/render_odoo_conf.py",
            'ENTRYPOINT ["python3", "/etc/odoo/render_odoo_conf.py"]',
            'CMD ["odoo"]',
        ])
        ignorados = (ROOT / "compose" / ".dockerignore").read_text(encoding="utf-8").split()
        self.assertEqual(ignorados, ["*", "!odoo.conf", "!render_odoo_conf.py"])

    def test_entorno_necesario(self) -> None:
        entorno = _odoo().get("environment", [])
        for linea in (
            "ODOO_RC=/tmp/odoo.conf",
            "ADMIN_PASSWD=${ADMIN_PASSWD:?ADMIN_PASSWD requerido}",
            "POSTGRES_DB=${POSTGRES_DB}",
            "POSTGRES_USER=${POSTGRES_USER}",
            "POSTGRES_PASSWORD=${POSTGRES_PASSWORD}",
        ):
            self.assertIn(linea, entorno)

    def test_odoo_sin_puertos_publicados(self) -> None:
        # El proxy de Coolify llega por la red de Docker: publicar el 8069 en el host sobra.
        self.assertNotIn("ports", _odoo())

    def test_make_test_corre_el_contrato(self) -> None:
        receta = (ROOT / "Makefile").read_text(encoding="utf-8").split("\ntest:\n", 1)[1].splitlines()[0]
        self.assertEqual(receta, "\tpython3 -m unittest mappings.test_import tests.test_odoo_conf_seguro -v")

    def test_ningun_servicio_publica_puertos(self) -> None:
        for nombre, servicio in yaml.safe_load(COMPOSE.read_text(encoding="utf-8"))["services"].items():
            with self.subTest(servicio=nombre):
                self.assertNotIn("ports", servicio)

    def test_env_de_ejemplo_sin_valor_de_clave(self) -> None:
        lineas = ENV_EJEMPLO.read_text(encoding="utf-8").splitlines()
        self.assertEqual([x for x in lineas if x.startswith("ADMIN_PASSWD")], ["ADMIN_PASSWD="])

    def test_no_se_despliega_pegando_el_yaml(self) -> None:
        # Pegado inline, Coolify no trae odoo.conf ni render_odoo_conf.py.
        self.assertNotIn("Pegar este contenido", COMPOSE.read_text(encoding="utf-8"))


class Renderizador(unittest.TestCase):
    def setUp(self) -> None:
        self.render = _render()
        self.plantilla = CONF.read_text(encoding="utf-8")

    def test_renderiza_clave_y_filtro(self) -> None:
        texto = self.render.renderizar(self.plantilla, ENTORNO)
        self.assertIn(f"admin_passwd = {CLAVE}\n", texto)
        self.assertIn("dbfilter = ^tenant_01$\n", texto)
        self.assertNotIn("__", texto)

    def test_rechaza_clave_ausente_corta_o_marcador(self) -> None:
        for valor in (None, "", "k" * 31, "__ADMIN_PASSWD__" * 3, "${ADMIN_PASSWD}" * 3, "REEMPLAZAR" * 4, CLAVE + "\nx"):
            entorno = {k: v for k, v in ENTORNO.items() if k != "ADMIN_PASSWD"}
            if valor is not None:
                entorno["ADMIN_PASSWD"] = valor
            with self.subTest(valor=valor), self.assertRaises(SystemExit) as cm:
                self.render.renderizar(self.plantilla, entorno)
            if valor:
                self.assertNotIn(valor, str(cm.exception.code))

    def test_rechaza_nombre_de_base_invalido(self) -> None:
        for valor in (None, "", "a;b", "a b", "^x$", "tenant\n"):
            entorno = {k: v for k, v in ENTORNO.items() if k != "POSTGRES_DB"}
            if valor is not None:
                entorno["POSTGRES_DB"] = valor
            with self.subTest(valor=valor), self.assertRaises(SystemExit):
                self.render.renderizar(self.plantilla, entorno)

    def test_rechaza_plantilla_sin_marcadores(self) -> None:
        for plantilla in (
            "[options]\nadmin_passwd = fija\n",
            "[options]\n; __ADMIN_PASSWD__ ^__DB_NAME__$\nadmin_passwd = fija\ndbfilter = ^x$\n",
            "[options]\ndbfilter = ^__DB_NAME__$\n; admin_passwd = __ADMIN_PASSWD__\n",
        ):
            with self.subTest(plantilla=plantilla), self.assertRaises(SystemExit):
                self.render.renderizar(plantilla, ENTORNO)

    def test_clave_con_marcador_de_base_no_se_altera(self) -> None:
        clave = "a" * 20 + "__DB_NAME__" + "b" * 20
        texto = self.render.renderizar(self.plantilla, dict(ENTORNO, ADMIN_PASSWD=clave))
        self.assertIn(f"admin_passwd = {clave}\n", texto)
        self.assertIn("dbfilter = ^tenant_01$\n", texto)

    def test_main_escribe_0600_y_delega_en_la_imagen(self) -> None:
        self.assertEqual(self.render.PLANTILLA, Path("/etc/odoo/odoo.conf.tpl"))
        self.assertEqual(self.render.ENTRYPOINT, "/entrypoint.sh")
        with tempfile.TemporaryDirectory() as d:
            plantilla = Path(d) / "odoo.conf.tpl"
            plantilla.write_text(self.plantilla, encoding="utf-8")
            destino = Path(d) / "odoo.conf"
            entorno = dict(ENTORNO, ODOO_RC=str(destino))
            with mock.patch.dict(os.environ, entorno, clear=True), \
                    mock.patch.object(self.render, "PLANTILLA", plantilla), \
                    mock.patch.object(self.render.os, "execv") as execv:
                execv.side_effect = lambda *_: self.assertNotIn("ADMIN_PASSWD", os.environ)
                self.render.main(["render_odoo_conf.py", "odoo"])
            self.assertEqual(stat.S_IMODE(destino.stat().st_mode), 0o600)
            self.assertIn(f"admin_passwd = {CLAVE}\n", destino.read_text(encoding="utf-8"))
            execv.assert_called_once_with("/entrypoint.sh", ["/entrypoint.sh", "odoo"])

    def test_main_no_escribe_nada_si_falla(self) -> None:
        with tempfile.TemporaryDirectory() as d:
            plantilla = Path(d) / "odoo.conf.tpl"
            plantilla.write_text(self.plantilla, encoding="utf-8")
            destino = Path(d) / "odoo.conf"
            sin_rc = {k: v for k, v in ENTORNO.items() if k != "ODOO_RC"}
            alias = Path(d) / "alias.tpl"
            alias.symlink_to(plantilla)
            for caso, entorno in (
                ("clave corta", dict(ENTORNO, ODOO_RC=str(destino), ADMIN_PASSWD="corta")),
                ("sin ODOO_RC", sin_rc),
                ("ODOO_RC es la plantilla", dict(ENTORNO, ODOO_RC=str(plantilla))),
                ("ODOO_RC es un alias de la plantilla", dict(ENTORNO, ODOO_RC=str(alias))),
            ):
                with self.subTest(caso=caso), mock.patch.dict(os.environ, entorno, clear=True), \
                        mock.patch.object(self.render, "PLANTILLA", plantilla), \
                        mock.patch.object(self.render.os, "execv") as execv:
                    with self.assertRaises(SystemExit):
                        self.render.main(["render_odoo_conf.py", "odoo"])
                    execv.assert_not_called()
                self.assertFalse(destino.exists())
                self.assertEqual(plantilla.read_text(encoding="utf-8"), self.plantilla)


class Documentacion(unittest.TestCase):
    def test_runbook_sin_gestor_de_bases_ni_yaml_pegado(self) -> None:
        texto = DOCS.read_text(encoding="utf-8")
        self.assertNotIn("/web/database/manager", texto)
        self.assertNotIn("editor inline", texto)
        self.assertIn("-i base", texto)
        self.assertNotIn("<ADMIN_PASSWD", texto)
        self.assertNotIn("${ADMIN_PASSWD}", texto)
        self.assertIn("Base Directory", texto)
        self.assertIn("mantenciones.hefesto.cl:8069", texto)
        self.assertIn("--no-http", texto)
        self.assertIn("--workers 0", texto)
        self.assertIn("ADMIN_PASSWD requerido", texto)
        self.assertNotIn("pass del admin Odoo inicial", texto)
        self.assertIn("| `ADMIN_PASSWD` | `$(openssl rand -base64 33)` |", texto)
        self.assertIn("|---|---|---|", texto)
        self.assertIn("(base `odoo:19.0`)", texto)
        self.assertIn("id -un", texto)
        self.assertNotIn('New Resource → "Docker Compose"', texto)
        self.assertIn("Private Repository", texto)
        self.assertNotIn("httpd started", texto)
        self.assertIn("oculta el gestor web de bases", texto)


if __name__ == "__main__":
    unittest.main()
```

Verificación en rojo. Exige exactamente 22 tests con el resultado `FAILED (failures=13, errors=8)`; si el resultado es otro, la verificación sale 0 y el rojo no cuenta:

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd 1 --rojo 'out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); printf "%s\n" "$out" | tail -n 3; ! { printf "%s\n" "$out" | grep -q "Ran 22 tests" && printf "%s\n" "$out" | grep -q "FAILED (failures=13, errors=8)"; }'
```

Commit: `git add -- tests/test_odoo_conf_seguro.py && git -c core.fsmonitor=false commit --only -m "test: contrato de clave maestra, gestor de bases y puerto local de Odoo (rojo)" -- tests/test_odoo_conf_seguro.py`

Verificación en verde de la Tarea 1 (lint, y que los 22 tests se cargan):

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd 1 'ruff check tests/test_odoo_conf_seguro.py && python3 -m unittest tests.test_odoo_conf_seguro 2>&1 | grep -q "Ran 22 tests"'
```

## Tarea 2: plantilla, renderizador, compose y Makefile (verde)

1. Crea `compose/Dockerfile` con este contenido exacto:

```dockerfile
# Odoo con la plantilla de configuracion y el renderizador dentro de la imagen: Coolify no
# garantiza los archivos del repo junto al compose, asi que no se montan desde el host.
FROM odoo:19.0
COPY odoo.conf /etc/odoo/odoo.conf.tpl
COPY render_odoo_conf.py /etc/odoo/render_odoo_conf.py
ENTRYPOINT ["python3", "/etc/odoo/render_odoo_conf.py"]
CMD ["odoo"]
```

   Crea `compose/.dockerignore` con este contenido exacto (el contexto de build es `compose/`, donde Coolify deja el `.env` del recurso):

```dockerignore
*
!odoo.conf
!render_odoo_conf.py
```

   Crea `compose/render_odoo_conf.py` con este contenido exacto:

```python
"""Renderiza la configuracion de Odoo al arrancar el contenedor y delega en el entrypoint oficial.

Odoo no expande variables de entorno en odoo.conf. La plantilla copiada en
/etc/odoo/odoo.conf.tpl (copiada en la imagen por compose/Dockerfile) lleva las lineas `admin_passwd = __ADMIN_PASSWD__` y
`dbfilter = ^__DB_NAME__$`; este script sustituye solo esas lineas con ADMIN_PASSWD y
POSTGRES_DB, escribe $ODOO_RC con permisos 0600 y ejecuta /entrypoint.sh. Si la clave falta,
es corta o sigue siendo un marcador, el arranque falla sin escribir nada.
El valor de la clave nunca se imprime, y sale del entorno antes de ejecutar Odoo.
"""

import os
import re
import sys
from pathlib import Path

PLANTILLA = Path("/etc/odoo/odoo.conf.tpl")
ENTRYPOINT = "/entrypoint.sh"
LINEA_CLAVE = re.compile(r"^admin_passwd = __ADMIN_PASSWD__$", re.MULTILINE)
LINEA_FILTRO = re.compile(r"^dbfilter = \^__DB_NAME__\$$", re.MULTILINE)
PROHIBIDOS = ("__ADMIN_PASSWD__", "${", "REEMPLAZAR")
NOMBRE_BASE = re.compile(r"^[A-Za-z0-9_]+$")
LARGO_MINIMO = 32


def renderizar(plantilla: str, entorno: dict) -> str:
    clave = entorno.get("ADMIN_PASSWD") or ""
    if len(clave) < LARGO_MINIMO:
        raise SystemExit(f"ADMIN_PASSWD ausente o con menos de {LARGO_MINIMO} caracteres")
    if any(p in clave for p in PROHIBIDOS) or any(c.isspace() for c in clave):
        raise SystemExit("ADMIN_PASSWD es un marcador o tiene espacios")
    base = entorno.get("POSTGRES_DB") or ""
    if not NOMBRE_BASE.fullmatch(base):
        raise SystemExit("POSTGRES_DB ausente o con caracteres no permitidos")
    if len(LINEA_CLAVE.findall(plantilla)) != 1 or len(LINEA_FILTRO.findall(plantilla)) != 1:
        raise SystemExit("La plantilla debe tener una linea admin_passwd y una dbfilter con marcador")
    texto = LINEA_CLAVE.sub(lambda _: f"admin_passwd = {clave}", plantilla)
    return LINEA_FILTRO.sub(lambda _: f"dbfilter = ^{base}$", texto)


def main(argv: list) -> None:
    texto = renderizar(PLANTILLA.read_text(encoding="utf-8"), dict(os.environ))
    destino = os.environ.get("ODOO_RC") or ""
    if not destino or os.path.realpath(destino) == os.path.realpath(PLANTILLA):
        raise SystemExit("ODOO_RC debe apuntar a un archivo distinto de la plantilla")
    fd = os.open(destino, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
    os.fchmod(fd, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as f:
        f.write(texto)
    os.environ.pop("ADMIN_PASSWD", None)
    os.execv(ENTRYPOINT, [ENTRYPOINT, *argv[1:]])


if __name__ == "__main__":
    main(sys.argv)
```

2. Reemplaza entero `compose/odoo.conf` por este contenido exacto:

```ini
[options]
; Conexión a Postgres (servicio `db` del compose). Usuario y clave los pasa /entrypoint.sh
; de la imagen oficial desde POSTGRES_USER y POSTGRES_PASSWORD.
db_host = db
db_port = 5432
; Plantilla: render_odoo_conf.py sustituye los marcadores de dbfilter y admin_passwd al arrancar.
dbfilter = ^__DB_NAME__$
list_db = False

; HTTP / proxy: proxy_mode porque el único borde es el proxy de Coolify; el 8069 no se publica en el host.
proxy_mode = True
xmlrpc_port = 8069

; Performance
workers = 4
max_cron_threads = 2
limit_memory_hard = 2684354560
limit_memory_soft = 2147483648
limit_time_real = 600
limit_time_cpu = 300
limit_request = 8192

; Logging: sin logfile, Odoo escribe a stderr y Coolify → Logs lo muestra.
log_level = info

; Clave maestra: la inyecta render_odoo_conf.py desde ADMIN_PASSWD (32+ caracteres).
admin_passwd = __ADMIN_PASSWD__
```

3. En `compose/docker-compose.yaml`:
   - reemplaza las dos primeras líneas (los comentarios de cabecera) por estas dos, exactas:

```
# Hefesto Mantenciones — Coolify docker compose
# Desplegar desde el repo (git source, Base Directory /compose): pegado inline no hay contexto de build para compose/Dockerfile.
```

   - reemplaza el servicio `odoo` completo (desde `  odoo:` hasta la línea anterior a `volumes:` de nivel superior) por este bloque exacto. El servicio `db` y el bloque `volumes:` no cambian.

```yaml
  odoo:
    # Imagen propia (compose/Dockerfile): odoo:19.0 + plantilla + renderizador de la clave maestra.
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      - HOSTNAME=${ODOO_HOSTNAME}
      - ODOO_RC=/tmp/odoo.conf
      - ADMIN_PASSWD=${ADMIN_PASSWD:?ADMIN_PASSWD requerido}
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - odoo-web-data:/var/lib/odoo
    # Sin ports: el proxy de Coolify llega por la red de Docker y es el único borde público.
```

4. En `Makefile`, la receta de `test` pasa a ser `python3 -m unittest mappings.test_import tests.test_odoo_conf_seguro -v`, con un tabulador al inicio; el resto queda igual. Así la CI, que ya corre `make test`, ejecuta el contrato.
5. En `compose/env.example`, la línea `ADMIN_PASSWD=openssl-rand-base64-24` pasa a ser exactamente `ADMIN_PASSWD=` (vacía) y encima va el comentario `# Clave maestra de Odoo: 32+ caracteres (openssl rand -base64 33). El contenedor no arranca sin ella.`. Nada más cambia en ese archivo.
6. En `docs/INSTALACION.md`. Los números de línea son los del archivo **original** en f304e4d. Aplica los reemplazos **de abajo hacia arriba**, en el orden en que aparecen aquí, y ubica cada uno también por su texto ancla:
   - reemplaza la línea 83 (`ODOO_PASSWORD=<ADMIN_PASSWD de Coolify>`, dentro del bloque de §4) por:

```md
ODOO_PASSWORD=<clave del usuario admin fijada en §2 paso 4>
```

   - reemplaza los pasos 3 y 4 de §2 (líneas 50-54, desde `3. Visitar` hasta `` 4. Entrar a `https://mantenciones.hefesto.cl/web/login`. ``) por:

```md
3. Inicializar la base desde Coolify → servicio `odoo` → Terminal (dentro del
   contenedor, donde existen `/tmp/odoo.conf` y las variables `POSTGRES_*`).
   Antes, `id -un` debe imprimir `odoo`; si imprime `root`, no sigas: abre la
   terminal con el usuario `odoo`. Luego:
   `odoo -c /tmp/odoo.conf --db_user "$POSTGRES_USER" --db_password "$POSTGRES_PASSWORD" --no-http --workers 0 --max-cron-threads 0 -i base -d "$POSTGRES_DB" --stop-after-init`.
   `--no-http` y `--workers 0` evitan chocar con el 8069 del servidor en marcha.
   El nombre de la base es `POSTGRES_DB`, el mismo que sirve `dbfilter`.
   `list_db = False` oculta el gestor web de bases, pero `/web/database/*` sigue
   respondiendo a quien tenga `ADMIN_PASSWD`: por eso la clave es de 32+
   caracteres y no sale de Vaultwarden.
4. Entrar a `https://mantenciones.hefesto.cl/web/login` con `admin` / `admin` y
   cambiar esa clave en el acto (Preferencias → Seguridad de la cuenta). Después,
   en Ajustes: **Language** Español (Chile), **Country** Chile, **Currency** CLP.
   Los pasos 3 y 4 van sin pausa: si no es posible, quita el dominio del servicio
   en Coolify hasta haber cambiado la clave de `admin`. Esa clave es distinta de
   `ADMIN_PASSWD` (la clave maestra) y es la que usa el import de §4.
```

   - reemplaza la línea 48 (`` 2. Esperar a que el log muestre `httpd started` y el healthcheck del servicio ``) por esta, sin tocar la 49:

```md
2. Esperar a que el log de `odoo` muestre `HTTP service (werkzeug) running` y el healthcheck del servicio
```

   - reemplaza la fila de `ADMIN_PASSWD` de la tabla (línea 43) por:

```md
| `ADMIN_PASSWD` | `$(openssl rand -base64 33)` | clave maestra de Odoo, 32+ caracteres; sin ella el contenedor no arranca. Guardar en Vaultwarden |
```

   - reemplaza las líneas 30-33 (los pasos 5, 6 y 7 de §1, desde `5. Pega el contenido` hasta `` 7. Puerto interno del servicio `odoo`: `8069`. ``) por:

```md
4. Monta el repo desde el git-source de Coolify con **Base Directory** `/compose`
   y **Docker Compose Location** `/docker-compose.yaml`. El servicio `odoo` se
   construye con `compose/Dockerfile`, que copia `odoo.conf` y
   `render_odoo_conf.py` dentro de la imagen. No pegues el YAML inline: sin el
   repo no hay contexto de build.
5. Domain del servicio `odoo`: `https://mantenciones.hefesto.cl:8069` (el `:8069`
   indica a Coolify el puerto interno; no se publica en el host). Coolify
   gestiona HTTPS con Let's Encrypt. En el primer deploy, si el compose falla con
   `ADMIN_PASSWD requerido` o el log de `odoo` muestra `ADMIN_PASSWD ausente o con
   menos de 32 caracteres`, corrige la variable y redeploy.
```

   - reemplaza las líneas 28-29 (`2. New Resource → "Docker Compose".` y `` 4. Build Pack: `docker-compose`. ``) por:

```md
2. New Resource → **Private Repository (with GitHub App)** → `Hefesto-spa/hefesto-mantenciones-odoo`, rama `main`.
3. Build Pack: `docker-compose`.
```

   - inserta después de la línea 22 de §0 (`` - DNS para `hefesto.cl` apuntando al server de Coolify. ``) estas dos líneas:

```md
- Acceso al registry Docker público: Coolify construye `compose/Dockerfile`
  (base `odoo:19.0`) y descarga `postgres:16`.
```

   - El resto del documento no cambia.

Antes de verificar, agrega el archivo nuevo al índice para que `git diff --check` lo vea: `git add -- compose/Dockerfile compose/.dockerignore compose/render_odoo_conf.py`.

Verificación en verde:

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd 2 'out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 3; test $rc -eq 0 && printf "%s\n" "$out" | grep -q "Ran 22 tests" && ! printf "%s\n" "$out" | grep -q skipped && make test && python3 -m unittest tests.test_ci_workflow && ruff check compose/render_odoo_conf.py tests/test_odoo_conf_seguro.py && git diff --check HEAD'
```

Commit: `git -c core.fsmonitor=false commit --only -m "compose: clave maestra de Odoo inyectada al arrancar, credenciales del entorno, sin puerto publicado y runbook sin gestor de bases" -- compose/Dockerfile compose/.dockerignore compose/render_odoo_conf.py compose/odoo.conf compose/docker-compose.yaml compose/env.example Makefile docs/INSTALACION.md`

## Verificación final

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Si un escáner sale con 1 por `os.execv(ENTRYPOINT, …)` en `compose/render_odoo_conf.py` (ruta constante, argumentos del CMD de la imagen), no lo cambies: escribe `bloqueo.md` con la salida y PARA. Cualquier otro hallazgo alto también va a `bloqueo.md`.

## Fuera de alcance

- **Docs restantes.** `docs/READY-TO-DEPLOY.md` y `docs/CHECKLIST.md` repiten instrucciones viejas: van en un PR de docs aparte, antes del primer despliegue.
- **Clave inicial.** Tras `-i base`, el usuario `admin` queda con clave `admin` hasta que el operador la cambia. El runbook lo exige en el acto; automatizarlo queda como deuda.
- **Arranque real.** El build de la imagen, `docker compose up` contra Postgres y el `-i base` desde la terminal solo se prueban en el primer despliegue en Coolify (docker está prohibido en el Xeon), con la checklist de dev-8e. Lo mismo vale para la semántica de Base Directory de Coolify.
- **Instancias en marcha.** Rotar la clave en cualquier instancia ya desplegada con este compose. dev-8e y Brain revisan Contabo y Coolify.
- Bloquear `/web/database/` en el proxy de Coolify (Traefik) queda como endurecimiento posterior.
- **Puerto 8072** (longpolling/websocket). El compose no lo publica hoy.
- `ISLA_BIND_IP` no aplica: el servicio ya no publica puertos.

PLAN_LISTO

