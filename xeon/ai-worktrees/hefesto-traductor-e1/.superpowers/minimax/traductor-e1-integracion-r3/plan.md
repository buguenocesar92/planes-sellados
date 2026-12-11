# traductor-e1-integracion-r3 — dos rojos del CI tras integrar develop b912da6f (#271 y #268) en la PR #182

Repo: `Hefesto-spa/hefesto-scaffold` · worktree: `/home/cesar/ai-worktrees/hefesto-traductor-e1` · rama: `feature/traductor-e1`
Ronda nueva (rN) sobre `traductor-e1-integracion-r2` (aprobado). La fusión de develop ya está commiteada y publicada:
`40032f99` («Merge branch 'develop' into feature/traductor-e1»), padre develop = `b912da6f` (= `origin/develop` al
2026-12-10). El r3 parte de ese estado y solo corrige los dos rojos.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10 sobre `40032f99`)

CI de la PR #182 sobre `40032f99`: falla «Pint + Pest» (run 48650085967) y «Tests, tipos y seguridad del motor de
datos» (run 48650086152). El resto en verde.

### Rojo 1 — `GeneradoEnPullRequestTest` (traído por la #271) contradice la exclusión del traductor de la rama

- `tests/Generador/GeneradoEnPullRequestTest.php:294` exige el literal
  `diff -r --exclude=importer "$GITHUB_WORKSPACE/data-py" data-py`.
- `.github/workflows/generador.yml:256` (rama) dice
  `diff -r --exclude=importer --exclude=traductor "$GITHUB_WORKSPACE/data-py" data-py`: la rama excluye el traductor
  de los proyectos generados (commit `2acdd042`), así que el diff de data-py tiene que dejarlo fuera.
- Ya hay dos tests de la rama que exigen justo esa línea combinada:
  `tests/Generador/ImportadorNoViajaAProyectosTest.php:51` y
  `tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php:52`. Con el literal de `:294` los tres no pueden pasar
  a la vez; el workflow es correcto y el literal de la #271 se escribió antes de conocer la exclusión del traductor.
- Lo que la #271 protege se conserva entero: `runs-on: ubuntu-24.04` (`:291`, hoy en verde), que el diff de data-py
  excluya `importer` y que NO exista el diff sin exclusiones (`:295`), y los diffs de core-rs y gateway-go (`:296-297`).
  Solo cambia el literal de `:294` para que nombre también `--exclude=traductor`. No es relajar: la aguja nueva es más
  larga y contiene a la anterior salvo el sufijo; sigue exigiendo `--exclude=importer`.
- El workflow `generador.yml` NO se toca.

### Rojo 2 — `test_un_dorado_hostil_no_rompe_ni_se_ejecuta`: la regla nueva `credencial_sin_clasificar` (#268)

- `data-py/tests/traductor/test_observar_cli.py:131` → `observar/nucleo.py:515` `_validar_salida` →
  `PipelineError("observar_ir_invalido")`. Reproducido en local con un espía sobre `_validar_salida`:
  `schema_errors` = `[]`; `ir_errors` =
  `[{'codigo': 'credencial_sin_clasificar', 'ruta': '/entities/1/fields/7/security/classification', ...}]`. El campo es
  `{"name": "c_______etc_passwd", "type": "string", "nullable": true, "security": {"classification": "internal", ...}, "length": 255}`:
  la clave hostil `../../etc/passwd` pasa por `a_snake` y `is_credential` la reconoce (`passwd`).
- La regla está en `data-py/src/hefesto_data/importer/ir_validation.py:312-319` (commit `6c4f763f`, con `b7d783a3`;
  ninguno estaba en develop antes de la #271 `f12806c1`, los dos están en `b912da6f`: llegaron con la #268).
- El contrato (`schemas/ir/modulo-ir-v1.schema.json:159-176`) exige a un campo `credential`: `nullable: true`, sin
  `default`, sin `length`, `storage: encrypted_seguro`, `searchable_hash: false`, `arcop_exportable: false`,
  `arcop_erasable: purge`. Esa forma es exactamente `CREDENTIAL` de `importer/security_tagger.py:155-161`.
- El traductor asigna siempre la seguridad fija `SEGURIDAD` (`internal`, `traductor/lector/datos.py:48-54`) en:
  `lector/datos.py:957` (campos del lector), `lector/datos.py:991` (`_id`, primario, nunca credencial) y
  `observar/nucleo.py:273` (`campo_nuevo`). Además `observar/nucleo.py:213+` (`_con_hueco`) puede retipar un campo a
  `string` después. Ninguno consulta `is_credential`. La huella `sistema.modulo.sha256` se calcula al final de
  `_Observador.ejecutar()` (`nucleo.py:420-421`) y `escribir` la comprueba: la normalización tiene que ir antes. Es un defecto real del traductor frente al contrato nuevo, no
  del test: el test hostil está bien y no se toca.
- El traductor ya importa del importador (`observar/nucleo.py:15`, `traductor/contracts.py:15`); los dos se excluyen
  juntos de los proyectos generados, así que importar `security_tagger` no cambia qué viaja.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una función de normalización aplicada en los dos puntos donde el
  traductor cierra la lista de campos de una entidad.

## Reglas para el constructor

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-traductor-e1`. Nunca `cd`: usa `git -C <ruta>` y `env -C <ruta>`.
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación va con
  `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 <1|2|final> [--rojo] '<cmd>'`.
- Toda llamada a `verificar.sh` va en serie, una tras otra, nunca en paralelo ni en segundo plano: dos simultáneas
  mezclan sus marcas y la compuerta rechaza la entrega.
- Prohibido: `git reset --hard`, `git rebase`, `git merge`, `git push` (lo hace el arquitecto), `--force`, borrar ramas
  o worktrees, `--no-verify`, `*_OMITIR=1`, `SKIP_PREPUSH`, Docker, subir `CARGA_MAX`, editar `verificacion.txt` a
  mano, tocar `~/.claude/**`, tocar otros worktrees, tocar `.github/workflows/**`, tocar
  `data-py/tests/traductor/test_observar_cli.py` salvo para AÑADIR el test nuevo de la Tarea 2 al final del archivo,
  tocar `importer/**`. `data-py/.venv` es de este worktree: no moverlo.
- Commits en español, sin atribución a IA, con `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 commit -m '<mensaje>' --only -- <rutas>`
  (el `-m` va antes de `--`; archivo nuevo: antes `git -C ... add -- <esa ruta>`). `.superpowers/` no se versiona.
- Si un test de este plan es contradictorio con el código, parar y reportarlo en
  `/home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion-r3/bloqueo.md`; no
  cambiar el test para que pase.

## Tarea 1 — el test de la #271 exige la línea de diff que de verdad tiene el workflow

1. Rojo (antes de tocar nada):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 1 --rojo '~/bin/carga-segura e1i3-pr -- php -d memory_limit=1G vendor/bin/pest tests/Generador/GeneradoEnPullRequestTest.php'`
2. En `tests/Generador/GeneradoEnPullRequestTest.php:294` cambiar SOLO la cadena de la primera aserción:
   - antes: `expect($run)->toContain('diff -r --exclude=importer "$GITHUB_WORKSPACE/data-py" data-py')`
   - después: `expect($run)->toContain('diff -r --exclude=importer --exclude=traductor "$GITHUB_WORKSPACE/data-py" data-py')`
   Las líneas 291, 295, 296 y 297 quedan idénticas (runner fijo, `not->toContain` del diff sin exclusiones, core-rs y
   gateway-go). El nombre del test (línea 290) también queda igual. Nada más cambia en ningún archivo.
3. Verde:
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 1 '~/bin/carga-segura e1i3-pr -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php'`
4. El diff del archivo es una sola línea cambiada:
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 1 'test "$(git diff --numstat -- tests/Generador/GeneradoEnPullRequestTest.php)" = "$(printf "1\t1\ttests/Generador/GeneradoEnPullRequestTest.php")" && test -z "$(git diff --name-only -- .github)" && echo una-linea'`
5. Commit:
   `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 commit -m 'test(generador): el job generado en PR exige el diff de data-py sin importador ni traductor, como el workflow y los otros dos candados' --only -- tests/Generador/GeneradoEnPullRequestTest.php`

## Tarea 2 — el traductor clasifica `credential` los campos con nombre de credencial

### Tests de aceptación (se escriben primero y deben fallar)

A. Archivo nuevo `data-py/tests/traductor/test_traductor_credenciales.py`, con este contenido literal:

```python
from __future__ import annotations

from typing import Any

from hefesto_data.importer.security_tagger import CREDENTIAL
from hefesto_data.traductor.lector.datos import (
    SEGURIDAD,
    _entidad_del_modulo,
    clasificar_credenciales,
)


def _campo(nombre: str, tipo: str, **extra: Any) -> dict[str, Any]:
    return {"name": nombre, "type": tipo, "nullable": False, "security": dict(SEGURIDAD), **extra}


def test_un_campo_con_nombre_de_credencial_toma_la_forma_credential() -> None:
    campos = [
        _campo("api_token", "string", length=255, default="x"),
        _campo("c_______etc_passwd", "string", length=255),
        _campo("nombre", "string", length=255),
        _campo("token_count", "int"),
        _campo("session_token", "string", unique=True),
    ]
    assert clasificar_credenciales(campos) == ["api_token", "c_______etc_passwd", "session_token"]
    for credencial in (campos[0], campos[1], campos[4]):
        assert credencial["security"] == CREDENTIAL
        assert credencial["nullable"] is True
        assert "length" not in credencial
        assert "default" not in credencial
        assert "unique" not in credencial
    assert campos[2] == _campo("nombre", "string", length=255)
    assert campos[3] == _campo("token_count", "int")
    assert clasificar_credenciales(campos) == []


def test_no_toca_un_primario_ni_comparte_el_diccionario() -> None:
    primario = _campo("api_token", "string", length=64, primary=True)
    campos = [primario, _campo("secret", "string"), _campo("client_secret", "text")]
    clasificar_credenciales(campos)
    assert campos[0] == _campo("api_token", "string", length=64, primary=True)
    assert campos[1]["security"] == CREDENTIAL
    assert campos[2]["security"] == CREDENTIAL
    assert campos[1]["security"] is not CREDENTIAL
    assert campos[1]["security"] is not campos[2]["security"]


def test_una_credencial_retipada_vuelve_a_perder_el_largo() -> None:
    campo = _campo("api_token", "json")
    assert clasificar_credenciales([campo]) == ["api_token"]
    campo["type"] = "string"
    campo["length"] = 255
    assert clasificar_credenciales([campo]) == ["api_token"]
    assert "length" not in campo
    assert clasificar_credenciales([campo]) == []


def test_el_lector_cierra_la_entidad_con_las_credenciales_clasificadas() -> None:
    entidad = _entidad_del_modulo(
        "Orders",
        "tienda",
        "orders",
        [
            _campo("id", "string", length=64, primary=True),
            _campo("access_token", "string", length=255),
        ],
        ("src/tienda.js", 3),
    )
    assert entidad["fields"][0] == _campo("id", "string", length=64, primary=True)
    token = entidad["fields"][1]
    assert token["security"] == CREDENTIAL
    assert token["nullable"] is True
    assert "length" not in token
```

B. Al FINAL de `data-py/tests/traductor/test_observar_cli.py` añadir (sin tocar nada de lo existente) este test, que
   usa `copia`, `json`, `observar_directorio`, `escribir` y `contract_errors` ya importados en el archivo; el import
   nuevo va dentro de la función para no tocar la cabecera:

```python
def test_un_campo_nuevo_con_nombre_de_credencial_sale_credential(tmp_path: Path) -> None:
    import hashlib

    from hefesto_data.importer.ir_validation import ir_errors
    from hefesto_data.importer.security_tagger import CREDENTIAL
    from hefesto_data.traductor.lector.ensamblar import serializar

    caso = copia(tmp_path)
    lineas = (caso / "dorados.jsonl").read_text(encoding="utf-8").splitlines()
    dorado = json.loads(lineas[0])
    estado = dorado["caso"]["estado_inicial"]
    estado["orders"][0]["api_token"] = "x"
    dorado["caso"]["resultado"]["estado_final"] = estado
    (caso / "dorados.jsonl").write_text(json.dumps(dorado) + "\n", encoding="utf-8")
    observacion = observar_directorio(caso / "lectura", caso / "dorados.jsonl")
    campos = [
        campo
        for entidad in observacion.modulo["entities"]
        for campo in entidad["fields"]
        if campo["name"] == "api_token"
    ]
    assert len(campos) == 1
    assert campos[0]["security"] == CREDENTIAL
    assert campos[0]["nullable"] is True
    assert "length" not in campos[0]
    assert ir_errors(observacion.modulo) == []
    salida = tmp_path / "salida"
    escribir(observacion, salida)
    sistema = json.loads((salida / "sistema.ir.json").read_text(encoding="utf-8"))
    assert contract_errors("sistema-ir-v1", sistema, salida) == []
    huella = hashlib.sha256(serializar(observacion.modulo)).hexdigest()
    assert observacion.sistema["modulo"]["sha256"] == huella
    assert any(
        c["motivo"] == "credencial" and c["nodo"].endswith(".api_token")
        for c in observacion.informe["cambios"]
    )
```

   Los imports de B van dentro de la función, junto a los otros dos: `import hashlib` y
   `from hefesto_data.traductor.lector.ensamblar import serializar`. La aserción de huella solo pasa si la
   normalización ocurre antes de `serializar` en `ejecutar()`.

C. Al FINAL de `data-py/tests/traductor/test_observar_cli.py`, después de B, añadir:

```python
def test_una_credencial_nueva_apaga_el_headless_de_su_entidad(tmp_path: Path) -> None:
    from hefesto_data.importer.ir_validation import ir_errors
    from hefesto_data.traductor.observar import observar

    caso = copia(tmp_path)
    lectura = caso / "lectura"
    sistema = json.loads((lectura / "sistema.ir.json").read_text(encoding="utf-8"))
    modulo = json.loads((lectura / "modulo.ir.json").read_text(encoding="utf-8"))
    informe = json.loads((lectura / "informe-lector.json").read_text(encoding="utf-8"))
    for entidad in modulo["entities"]:
        entidad["expose_headless"] = True
    assert ir_errors(modulo) == []
    lineas = (caso / "dorados.jsonl").read_text(encoding="utf-8").splitlines()
    dorado = json.loads(lineas[0])
    estado = dorado["caso"]["estado_inicial"]
    estado["orders"][0]["api_token"] = "x"
    dorado["caso"]["resultado"]["estado_final"] = estado
    (caso / "dorados.jsonl").write_text(json.dumps(dorado) + "\n", encoding="utf-8")
    observacion = observar(sistema, modulo, informe, leer_dorados(caso / "dorados.jsonl"))
    [con_token] = [
        e
        for e in observacion.modulo["entities"]
        if any(c["name"] == "api_token" for c in e["fields"])
    ]
    assert con_token["expose_headless"] is False
    assert ir_errors(observacion.modulo) == []
    assert {
        "nodo": f"forma/{con_token['name']}",
        "antes": True,
        "despues": False,
        "motivo": "credencial",
    } in observacion.informe["cambios"]
```

   (`observar` valida la entrada con `ir_errors`, sin la huella de archivo; las entidades del fixture solo tienen
   campos `internal`, por eso `expose_headless: true` es una entrada válida, y la primera aserción lo fija.)

### Pasos

1. Escribir A, B y C. Rojo:
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 2 --rojo 'env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider tests/traductor/test_traductor_credenciales.py tests/traductor/test_observar_cli.py'`
   (A falla por `ImportError` de `clasificar_credenciales`; B, C y el test hostil fallan con `observar_ir_invalido` en
   `_validar_salida`).
2. Implementación mínima:
   - En `data-py/src/hefesto_data/traductor/lector/datos.py`, junto a `SEGURIDAD`, añadir la función pública
     `clasificar_credenciales(campos: list[dict[str, Any]]) -> list[str]` que, para cada campo que NO sea `primary` y
     que cumpla `security.classification == "credential"` **o** `is_credential(campo["name"], campo["type"])` (import de
     `hefesto_data.importer.security_tagger`: `CREDENTIAL`, `is_credential`), deja
     `campo["security"] = dict(CREDENTIAL)`, `campo["nullable"] = True` y quita `length`, `default` y `unique` si están
     (el esquema prohíbe `unique` en un campo `encrypted_seguro`, `modulo-ir-v1.schema.json:138-149`). Devuelve los
     nombres de los campos que de verdad cambiaron (compara una copia del campo antes y después), en orden: una segunda
     llamada sobre el mismo resultado devuelve `[]`. Así una credencial ya clasificada que `_con_hueco`/`aplicar_tipo`
     retipó a `string` con `length` (`observar/tipos.py:120`) vuelve a perder el `length`. Los demás campos quedan intactos. Docstring de una línea que cite la
     regla `credencial_sin_clasificar` del contrato. `__all__` (`datos.py:1844`) queda exactamente:
     `__all__ = ["REGLAS_DE_EFECTO", "Datos", "Efecto", "clasificar_credenciales", "datos_de", "extraer_datos"]`.
     Si el import provoca un ciclo (`security_tagger` importa `ir_validation`, que no importa el traductor), no lo
     rodees con un import diferido sin medirlo: anota la traza en `bloqueo.md` y PARA.
   - En `_entidad_del_modulo` (`lector/datos.py:1827`), llamar `clasificar_credenciales(campos)` antes de construir el
     diccionario.
   - En `data-py/src/hefesto_data/traductor/observar/nucleo.py`, método `_Observador.ejecutar()` (`:413-422`), después
     de `self.transiciones()` y ANTES de `cuerpo = serializar(self.modulo)`, recorrer
     estas líneas, que dejan el rastro en `informe["cambios"]` como todo cambio del observador (`nucleo.py:114-115`):
     ```python
     for entidad in self.modulo["entities"]:
         antes = {c["name"]: c["security"]["classification"] for c in entidad["fields"]}
         cambiados = clasificar_credenciales(entidad["fields"])
         for nombre in (n for n in cambiados if antes[n] != "credential"):
             self.cambio(
                 f"forma/{entidad['name']}.{nombre}",
                 antes[nombre],
                 "credential",
                 "credencial",
             )
         if cambiados and entidad["expose_headless"] is True:
             entidad["expose_headless"] = False
             self.cambio(f"forma/{entidad['name']}", True, False, "credencial")
     ```
     (un campo que ya era `credential` y solo pierde `length`/`default`/`unique` no se registra como cambio de
     clasificación; la regla `headless_pii` de `ir_validation.py:336-339` rechaza una entidad `expose_headless: true` con un campo
     `credential`; `tag_ir` hace lo mismo en `security_tagger.py:304-309`.)
     La normalización va al final de
     `ejecutar()`, antes de serializar, porque `sistema.modulo.sha256` se calcula ahí (`nucleo.py:420-421`) y `escribir`
     lo verifica (`observar/archivos.py:123-129`, `traductor/contracts.py:169`); así cubre `campo_nuevo` y los retipados
     de `_con_hueco`. `observar()` no se toca. Import desde `hefesto_data.traductor.lector.datos`, junto al de
     `SEGURIDAD` (`:17`).
   - Nada más: no tocar `SEGURIDAD`, `_id`, el importador, el validador ni los tests existentes.
3. Verde focal (y la llamada está dentro de `ejecutar()` antes de `cuerpo = serializar`):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 2 'env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider tests/traductor/test_traductor_credenciales.py tests/traductor/test_observar_cli.py && awk "/def ejecutar/,/return Observacion/" data-py/src/hefesto_data/traductor/observar/nucleo.py | grep -e clasificar_credenciales -e "cuerpo = serializar" | head -1 | grep -q clasificar_credenciales && echo antes-de-serializar'`
4. Verde de todo el traductor y del importador (no rompe goldens del lector ni la regla de #268):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 2 '~/bin/carga-segura e1i3-py -- env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider tests/traductor tests/importer'`
   Medido antes de sellar (2026-12-10): recorriendo con `is_credential` todo `fields[]` de los JSON de
   `data-py/tests/traductor/fixtures/**` y de `traducciones/**`, hay **0** campos no primarios con nombre de
   credencial, así que ningún golden debería cambiar. Si aun así falla un golden del lector o del observador (salida esperada en `tests/traductor/fixtures/**`), anotar el diff en
   `bloqueo.md` y PARAR: no regenerar goldens (es tocar tests existentes, prohibido en este plan).
4b. Formatear lo tocado (si cambia algo, el formato manda; no se registra en `verificacion.txt`):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1/data-py .venv/bin/ruff format tests/traductor/test_traductor_credenciales.py tests/traductor/test_observar_cli.py src/hefesto_data/traductor/lector/datos.py src/hefesto_data/traductor/observar/nucleo.py`
   y, si cambió algo, repetir el paso 3.
5. Estilo y tipos del paquete (lo mismo que corre data-py.yml):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 2 'env -C data-py .venv/bin/ruff check . && env -C data-py .venv/bin/ruff format --check . && env -C data-py .venv/bin/mypy && env -C data-py .venv/bin/bandit -q -r src'`
6. Commit:
   `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 add -- data-py/tests/traductor/test_traductor_credenciales.py`
   y luego
   `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 commit -m 'fix(traductor): los campos con nombre de credencial salen clasificados credential, como exige la regla que trajo la #268' --only -- data-py/src/hefesto_data/traductor/lector/datos.py data-py/src/hefesto_data/traductor/observar/nucleo.py data-py/tests/traductor/test_traductor_credenciales.py data-py/tests/traductor/test_observar_cli.py`

## Tarea final

Toda llamada a `verificar.sh` va en serie. Cada línea con
`env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r3 final '<cmd>'`:
```
~/bin/carga-segura e1i3-f-py -- env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider
~/bin/carga-segura e1i3-f-pest -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php
~/bin/carga-segura e1i3-f-phpstan -- ./vendor/bin/phpstan analyse -c .superpowers/minimax/traductor-e1-integracion-r3/phpstan-carril.neon --memory-limit=1G --no-progress generador/Traductor
test "$(git log --format=%B 40032f99..HEAD | grep -ciE 'co-authored|generated with')" = 0 && echo sin-atribucion
test -z "$(git diff --name-only 40032f99..HEAD -- .github data-py/src/hefesto_data/importer)" && echo sin-workflows-ni-importador
test "$(git diff --numstat 40032f99..HEAD -- data-py/tests/traductor/test_observar_cli.py | cut -f2)" = 0 && echo solo-anade
test -z "$(git status --porcelain --untracked-files=no -- . ':!.superpowers')" && echo limpio
red-team-fuzzer .
universal-pattern-detector --with-semgrep --base 40032f99 .
universal-pattern-detector --with-semgrep --base 40032f99 data-py/src/hefesto_data/traductor
```
- La primera línea es la suite completa de data-py (la misma que corre el job «Tests, tipos y seguridad del motor de
  datos»). Si algún test ajeno al traductor sale rojo, anotarlo en `bloqueo.md` con su salida y PARAR.
- Una salida 1 de los escáneres se anota en `bloqueo.md` y se PARA.

**Verificación en GitHub (la corre el arquitecto):** tras `git push origin feature/traductor-e1` (sin force),
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <HEAD>`
registrado con `verificar.sh ... final`, y `gh pr view 182 -R Hefesto-spa/hefesto-scaffold --json mergeable` = `MERGEABLE`.

## Fuera de alcance

- Cambiar `.github/workflows/generador.yml`: ya cumple `runs-on: ubuntu-24.04` y `--exclude=importer` (más
  `--exclude=traductor`, que necesita la rama).
- Cambiar la regla `credencial_sin_clasificar`, `is_credential` o `CREDENTIAL` (son de la #268) y el test hostil.
- El lado PHP del traductor: su suite está en verde en el CI de `40032f99`; si emitiera campos con nombre de
  credencial, otra rN.
- Un primario con nombre de credencial sigue rechazado por el validador (`credencial_sin_clasificar` no exime al
  primario; uno cifrado sería `pii_en_primaria`): el traductor solo emite `id` como primario (`lector/datos.py:986-994`).
- Un test de punta a punta del lector con un campo de nombre de credencial que viene del código fuente (crítica r3,
  ronda 5, objeción 2): hoy ningún golden lo tiene (medido, 0 casos) y `_entidad_del_modulo` es el único cierre de
  entidad (`datos.py:1757` y `:1787`), cubierto por el test A; si `campos_de` cambiara para añadir claves después del
  cierre, otra rN.
- Integrar un develop posterior a `b912da6f`: otra rN si la PR vuelve a quedar atrasada.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Rondas 1-4: todas las objeciones aplicadas (huella antes de serializar, rastro en
`informe["cambios"]`, `unique`, `__all__` exacto, re-normalización de credenciales retipadas, primario real en el
test, `expose_headless`, formato antes de ruff, `numstat`, goldens medidos). Ronda 5: tres objeciones menores; la 1
(no registrar `credential → credential`) y la 3 (`--fail-on-skipped` en la Tarea final) aplicadas; la 2 (test de
punta a punta del lector) queda en «Fuera de alcance» con el porqué. Ninguna objeción mayor abierta.

PLAN_LISTO
