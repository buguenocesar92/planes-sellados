# traductor-e1-integracion-r4 — los tests nuevos del r3 chocan con el candado «ningún test del importador fuera de tests/importer»

Repo: `Hefesto-spa/hefesto-scaffold` · worktree: `/home/cesar/ai-worktrees/hefesto-traductor-e1` · rama: `feature/traductor-e1`
Ronda nueva (rN) sobre `traductor-e1-integracion-r3`. Parte de `c17787ed` (Tareas 1 y 2 del r3 commiteadas y en verde:
`9092f139` y `c17787ed`). El r3 quedó bloqueado en su Tarea final (`traductor-e1-integracion-r3/bloqueo.md`). La revisión
del r4 se hace sobre todo el diff desde `40032f99` (código del r3 + este ajuste).

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10 sobre `c17787ed`)

- La Tarea final del r3 falla en Pest:
  `tests/Generador/ImportadorNoViajaAProyectosTest.php:72` («ningún test del importador vive fuera de
  data-py/tests/importer»). El candado (`:59-73`) recorre `data-py/tests/**/*.py` fuera de `importer/` y rechaza todo
  archivo cuyo texto contenga `hefesto_data.importer`. Reporta `traductor/test_observar_cli.py` y
  `traductor/test_traductor_credenciales.py`.
- Las menciones están solo en los tests que añadió el r3:
  - `data-py/tests/traductor/test_traductor_credenciales.py:5`: `from hefesto_data.importer.security_tagger import CREDENTIAL`.
  - `data-py/tests/traductor/test_observar_cli.py:252-253` (test B): `ir_errors` y `CREDENTIAL` del importador.
  - `data-py/tests/traductor/test_observar_cli.py:288` (test C): `ir_errors` del importador.
- El defecto es del plan r3, no del candado: el candado es de develop y no se toca. El código de producción
  (`lector/datos.py`, `observar/nucleo.py`) sí puede importar el importador: el candado solo mira `data-py/tests`.
- Sustitutos que no bajan la exigencia:
  - `CREDENTIAL` es la forma fija que exige el contrato (`schemas/ir/modulo-ir-v1.schema.json:159-176`); el test la
    escribe literal, así el test compara contra el contrato y no contra la implementación.
  - `contract_errors("sistema-ir-v1", sistema, salida)` (de `hefesto_data.traductor.contracts`, ya importado en
    `test_observar_cli.py:12`) valida el módulo escrito con `ir_validation.ir_errors` (`traductor/contracts.py:180`,
    vía `_module_entities`). Reemplaza al `ir_errors` directo sobre la salida.
  - La validez de la entrada de C la comprueba el propio `observar` (`_validar_entrada`, `observar/nucleo.py:498-509`,
    llamada en `:526`, lanza `observar_entrada_invalida`), y la de la salida también (`_validar_salida`, `:512-516`,
    llamada en `:528`, lanza `observar_ir_invalido` si el módulo no cumple `ir_errors`). Quitar los `ir_errors`
    directos no baja la exigencia; además B y C validan lo escrito con `contract_errors`.
- No vale importar `ir_errors`/`CREDENTIAL` a través de módulos del traductor que los re-exportan: sería rodear el
  candado por texto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: cambio de imports y aserciones en tres tests.

## Reglas para el constructor

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-traductor-e1`. Nunca `cd`: usa `git -C <ruta>` y `env -C <ruta>`.
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación va con
  `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 <1|final> [--rojo] '<cmd>'`,
  en serie, nunca en paralelo ni en segundo plano.
- Prohibido: `git reset --hard`, `git rebase`, `git merge`, `git push`, `--force`, borrar ramas o worktrees,
  `--no-verify`, `*_OMITIR=1`, `SKIP_PREPUSH`, Docker, subir `CARGA_MAX`, editar `verificacion.txt`, tocar
  `~/.claude/**`, otros worktrees, `.github/**`, `tests/Generador/**`, `data-py/src/**` (salvo las mutaciones
  temporales de `observar/nucleo.py` y `lector/datos.py` del paso 7, restauradas en el mismo paso), y cualquier línea de
  `test_observar_cli.py` anterior a la línea 249 (`def test_un_campo_nuevo_con_nombre_de_credencial_sale_credential`).
  `data-py/.venv` es de este worktree: no moverlo ni reinstalarlo.
- Commit en español, sin atribución a IA, con `git -C ... commit -m '<mensaje>' --only -- <rutas>`.
- Si un test de este plan es contradictorio con el código, parar y anotarlo en
  `/home/cesar/ai-worktrees/hefesto-traductor-e1/.superpowers/minimax/traductor-e1-integracion-r4/bloqueo.md`.

## Tarea 1 — los tests del traductor no mencionan el importador

1. Rojo (antes de tocar nada):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 1 --rojo '~/bin/carga-segura e1i4-candado -- php -d memory_limit=1G vendor/bin/pest --filter="ningún test del importador vive fuera" tests/Generador/ImportadorNoViajaAProyectosTest.php'`
2. `data-py/tests/traductor/apoyo_observar.py`: añadir, justo después de la línea `FIX = ...` (línea 7), la forma
   del contrato:

```python


# Forma fija de un campo credential según modulo-ir-v1.schema.json (allOf «credential»).
CREDENTIAL: dict[str, Any] = {
    "classification": "credential",
    "storage": "encrypted_seguro",
    "searchable_hash": False,
    "arcop_exportable": False,
    "arcop_erasable": "purge",
}
```

   (`Any` ya está importado en `apoyo_observar.py:5`). Nada más cambia en ese archivo.
3. `data-py/tests/traductor/test_traductor_credenciales.py`: reemplazar la línea
   `from hefesto_data.importer.security_tagger import CREDENTIAL` por `from apoyo_observar import CREDENTIAL`,
   separada del bloque `from hefesto_data...` por una línea en blanco (isort: `apoyo_observar` es tercero, como en
   `test_observar_cli.py:8`). El resto del archivo queda idéntico salvo la línea 44
   (`    assert campos[1]["security"] is not CREDENTIAL`), que con la constante local ya no podría fallar y se reemplaza
   por estas cuatro (misma sangría de 4 espacios):

```python
    campos[1]["security"]["storage"] = "plain"
    otro = _campo("api_secret", "string")
    assert clasificar_credenciales([otro]) == ["api_secret"]
    assert otro["security"] == CREDENTIAL
```

   (si producción asignara la misma constante del importador a cada campo, modificar un campo la cambiaría y el
   siguiente campo clasificado ya no sería igual a la forma del contrato).
4. `data-py/tests/traductor/test_observar_cli.py`, test B (`test_un_campo_nuevo_con_nombre_de_credencial_sale_credential`):
   el bloque de imports locales queda exactamente:

```python
    import hashlib

    from apoyo_observar import CREDENTIAL

    from hefesto_data.traductor.lector.ensamblar import serializar
```

   y se quita la línea `assert ir_errors(observacion.modulo) == []` (la cubren `_validar_salida` dentro de `observar`
   y el `contract_errors(...) == []` que ya está en el test). Nada más cambia en B.
5. Mismo archivo, test C (`test_una_credencial_nueva_apaga_el_headless_de_su_entidad`):
   - quitar `from hefesto_data.importer.ir_validation import ir_errors` (queda solo el import de `observar`);
   - quitar `assert ir_errors(modulo) == []`;
   - reemplazar `assert ir_errors(observacion.modulo) == []` por:

```python
    salida = tmp_path / "salida"
    escribir(observacion, salida)
    sistema_escrito = json.loads((salida / "sistema.ir.json").read_text(encoding="utf-8"))
    assert contract_errors("sistema-ir-v1", sistema_escrito, salida) == []
```

   Nada más cambia en C.
6. Texto, estilo y verde (si `ruff` falla, se permite `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1/data-py .venv/bin/ruff check --fix --select I tests/traductor` y `.venv/bin/ruff format tests/traductor/apoyo_observar.py tests/traductor/test_traductor_credenciales.py tests/traductor/test_observar_cli.py`, y repetir):
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 1 'test -z "$(grep -rlF --include="*.py" hefesto_data.importer data-py/tests/traductor)" && env -C data-py .venv/bin/ruff format --check tests/traductor && env -C data-py .venv/bin/ruff check tests/traductor && echo sin-importer'`
   luego
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 1 'env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider tests/traductor/test_traductor_credenciales.py tests/traductor/test_observar_cli.py'`
   y
   `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 1 '~/bin/carga-segura e1i4-candado -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php tests/Generador/GeneradoEnPullRequestTest.php'`
7. Rojos de mutación (los tests siguen detectando el defecto), en serie:
   - 7a. En `data-py/src/hefesto_data/traductor/observar/nucleo.py:422` cambiar
     `cambiados = clasificar_credenciales(entidad["fields"])` por `cambiados: list[str] = []`. Tres corridas `--rojo`
     separadas, una por test:
     `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 1 --rojo 'env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider "tests/traductor/test_observar_cli.py::test_un_campo_nuevo_con_nombre_de_credencial_sale_credential"'`
     y lo mismo con `::test_una_credencial_nueva_apaga_el_headless_de_su_entidad` y con
     `::test_un_dorado_hostil_no_rompe_ni_se_ejecuta`. Restaurar la línea.
   - 7b. En el mismo archivo, `:431`, cambiar `entidad["expose_headless"] = False` por `pass` y correr C con `--rojo`
     (misma forma, `::test_una_credencial_nueva_apaga_el_headless_de_su_entidad`). Restaurar la línea.
   - 7d. En `data-py/src/hefesto_data/traductor/lector/datos.py:69` cambiar `campo["security"] = dict(CREDENTIAL)` por
     `campo["security"] = CREDENTIAL` y correr con `--rojo`
     `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 1 --rojo 'env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider "tests/traductor/test_traductor_credenciales.py::test_no_toca_un_primario_ni_comparte_el_diccionario"'`.
     Restaurar la línea.
   - 7c (al final, después de 7d). `env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 1 'test -z "$(git status --porcelain -- data-py/src)" && echo src-restaurado'`
8. Commit:
   `git -C /home/cesar/ai-worktrees/hefesto-traductor-e1 commit -m 'test(traductor): los tests de credenciales no importan el importador (candado de tests/importer); CREDENTIAL literal del contrato y validación por contract_errors' --only -- data-py/tests/traductor/apoyo_observar.py data-py/tests/traductor/test_traductor_credenciales.py data-py/tests/traductor/test_observar_cli.py`

## Tarea final

Toda llamada a `verificar.sh` en serie. Cada línea con
`env -C /home/cesar/ai-worktrees/hefesto-traductor-e1 bash $S/verificar.sh traductor-e1-integracion-r4 final '<cmd>'`:
```
~/bin/carga-segura e1i4-f-py -- env -C data-py .venv/bin/python -m pytest -q -p no:cacheprovider
~/bin/carga-segura e1i4-f-pest -- php -d memory_limit=1G vendor/bin/pest --fail-on-skipped tests/Generador/GeneradoEnPullRequestTest.php tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php
~/bin/carga-segura e1i4-f-phpstan -- ./vendor/bin/phpstan analyse -c .superpowers/minimax/traductor-e1-integracion-r4/phpstan-carril.neon --memory-limit=1G --no-progress generador/Traductor
env -C data-py .venv/bin/ruff check . && env -C data-py .venv/bin/ruff format --check . && env -C data-py .venv/bin/mypy && env -C data-py .venv/bin/bandit -q -r src
test "$(git log --format=%B 40032f99..HEAD | grep -ciE 'co-authored|generated with')" = 0 && echo sin-atribucion
test -z "$(git diff --name-only 40032f99..HEAD -- .github data-py/src/hefesto_data/importer)" && echo sin-workflows-ni-importador
test "$(git diff --numstat 40032f99..HEAD -- data-py/tests/traductor/test_observar_cli.py | cut -f2)" = 0 && echo solo-anade
test -z "$(git status --porcelain --untracked-files=no -- . ':!.superpowers')" && echo limpio
red-team-fuzzer .
universal-pattern-detector --with-semgrep --base 40032f99 .
```
- Una salida 1 de los escáneres o un rojo ajeno se anota en `bloqueo.md` y se PARA.

**Verificación en GitHub (la corre el arquitecto):** tras `git push origin feature/traductor-e1` (sin force),
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <HEAD>`
registrado con `verificar.sh ... final`, y `gh pr view 182 -R Hefesto-spa/hefesto-scaffold --json mergeable` = `MERGEABLE`.

## Fuera de alcance

- Cambiar el candado `ImportadorNoViajaAProyectosTest.php` o eximir `tests/traductor`.
- Cambiar el código de producción del r3 (`lector/datos.py`, `observar/nucleo.py`), salvo la mutación temporal del
  paso 7, que se restaura.
- Lo que el r3 ya dejó fuera de alcance.

PLAN_LISTO
