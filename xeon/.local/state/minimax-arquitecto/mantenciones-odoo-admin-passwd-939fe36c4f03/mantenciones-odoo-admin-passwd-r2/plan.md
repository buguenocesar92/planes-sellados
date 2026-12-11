# Plan: mantenciones-odoo-admin-passwd-r2

Repo: `Hefesto-spa/hefesto-mantenciones-odoo`. Misma rama `feature/odoo-admin-passwd`, sobre `d79a1aa`: la construcción sellada de `mantenciones-odoo-admin-passwd`, todavía sin PR.
**Zona sensible:** es el runbook y el docstring de la clave maestra. Construye sonnet; revisan Copilot cuenta 2 y Antigravity cuenta 1.

## Datos de cliente: no

## Diagnóstico

Es una corrección `rN` de `mantenciones-odoo-admin-passwd`, ya construido. Trae las correcciones que el gemelo `distribuidora-odoo-admin-passwd-r2` selló con opus el 6-dic (SIN_OBJECIONES en su ronda 4).

1. **Afirmación falsa sobre `list_db`.** `docs/INSTALACION.md:65-67` dice que con `list_db = False` «`/web/database/*` sigue respondiendo a quien tenga `ADMIN_PASSWD`».
   - Es falso. En Odoo 19.0, `odoo/service/db.py:48-51` (`check_db_management_enabled`) hace que `exp_create_database`, `exp_duplicate_database`, `exp_drop`, `exp_dump`, `dump_db`, `exp_restore`, `restore_db`, `exp_rename`, `exp_change_admin_password` y `exp_migrate_databases` (líneas 178-426) lancen `AccessDenied` cuando `list_db` es falso, aunque la clave sea correcta.
   - El texto lo propuso la ronda 1 de este plan, y la ronda 2 del gemelo lo refutó con el código.
2. **Falta un prerrequisito.** §0 (`docs/INSTALACION.md:19-25`) no pide la GitHub App de Coolify que necesita el paso 2 de §1, «Private Repository (with GitHub App)».
3. **Líneas largas.** `docs/INSTALACION.md:30` y `:56` pasan de 80 columnas en un runbook que corta a ~80.
4. **Docstring redundante.** `compose/render_odoo_conf.py:4` dice «copiada» dos veces: «La plantilla copiada en /etc/odoo/odoo.conf.tpl (copiada en la imagen por compose/Dockerfile)».
5. **Faltan aserciones.** El test no fija el log real ni la GitHub App, y no impide que vuelva la afirmación falsa.

## Historial de crítica

- Hereda las rondas 1 a 4 de `distribuidora-odoo-admin-passwd-r2` (opus), cuyas correcciones se aplican aquí con el texto de mantenciones.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Son correcciones de texto y aserciones de un test que ya existe.

## Reglas para el constructor

- **Sin carga en el Xeon.**
  - Permitido: editar, `git`, `python3 -m unittest …`, `make test` y `ruff check <archivos>`. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` solo dentro de `verificar.sh … final`.
  - Prohibido: docker, `pip install`, builds, `~/bin/carga-segura`, `gh` y red.
- Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- **Secretos.** Nunca leas, crees ni edites un `.env`. Ningún valor de clave real.
- **Commits.**
  - `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, en español, sin atribución a una IA.
  - Nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`. Si un hook bloquea, escribe `bloqueo.md` y PARA.
  - Nada de push ni de PR.
- **Verificaciones.**
  - Se registran con `bash $S/verificar.sh mantenciones-odoo-admin-passwd-r2 <N|final> [--rojo] '<comando>'`.
  - `verificacion.txt` solo se anexa.
- **Alcance:** solo `tests/test_odoo_conf_seguro.py`, `docs/INSTALACION.md` y la línea 4 de `compose/render_odoo_conf.py`.

## Tarea 1: aserciones del runbook (rojo)

En `tests/test_odoo_conf_seguro.py`, dentro de `Documentacion.test_runbook_sin_gestor_de_bases_ni_yaml_pegado`, justo después de la línea `        self.assertIn("oculta el gestor web de bases", texto)`, agrega estas cuatro líneas exactas, con 8 espacios de sangría:

```python
        self.assertIn("Odoo rechaza sus operaciones", texto)
        self.assertNotIn("respondiendo a quien tenga", texto)
        self.assertIn("HTTP service (werkzeug) running", texto)
        self.assertIn("GitHub App de Coolify", texto)
```

Verificación en rojo: lint del test, exactamente 22 tests y un solo fallo.

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r2 1 --rojo 'ruff check tests/test_odoo_conf_seguro.py || exit 0; out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); printf "%s\n" "$out" | tail -n 3; ! { printf "%s\n" "$out" | grep -q "Ran 22 tests" && printf "%s\n" "$out" | grep -q "FAILED (failures=1)$"; }'
```

Commit: `git -c core.fsmonitor=false commit --only -m "test: list_db cierra el gestor de bases, log real de arranque y GitHub App de Coolify (rojo)" -- tests/test_odoo_conf_seguro.py`

Comprobación de la Tarea 1 (la suite sigue en rojo; se comprueban ruff, que estén las aserciones y la cantidad de tests):

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r2 1 'ruff check tests/test_odoo_conf_seguro.py && test "$(grep -c -e "GitHub App de Coolify" -e "Odoo rechaza sus operaciones" -e "respondiendo a quien tenga" tests/test_odoo_conf_seguro.py)" -eq 3 && python3 -m unittest tests.test_odoo_conf_seguro 2>&1 | grep -q "Ran 22 tests"'
```

## Tarea 2: runbook y docstring (verde)

Cada reemplazo se ubica por su texto exacto.

1. En `docs/INSTALACION.md` §0, inserta justo después de la línea `- Coolify provisionado (URL del panel, API token o login).` estas dos líneas:

```md
- GitHub App de Coolify instalada en la organización `Hefesto-spa` con acceso
  a `hefesto-mantenciones-odoo` (Coolify → Sources).
```

2. En `docs/INSTALACION.md`, reemplaza la línea:

```
2. New Resource → **Private Repository (with GitHub App)** → `Hefesto-spa/hefesto-mantenciones-odoo`, rama `main`.
```

por:

```md
2. New Resource → **Private Repository (with GitHub App)** →
   `Hefesto-spa/hefesto-mantenciones-odoo`, rama `main`.
```

3. En `docs/INSTALACION.md`, reemplaza la línea:

```
2. Esperar a que el log de `odoo` muestre `HTTP service (werkzeug) running` y el healthcheck del servicio
```

por estas dos, sin tocar la siguiente (`` `db` (`pg_isready`) verde. ``):

```md
2. Esperar a que el log de `odoo` muestre `HTTP service (werkzeug) running`
   y el healthcheck del servicio
```

4. En `docs/INSTALACION.md`, reemplaza estas tres líneas:

```
   `list_db = False` oculta el gestor web de bases, pero `/web/database/*` sigue
   respondiendo a quien tenga `ADMIN_PASSWD`: por eso la clave es de 32+
   caracteres y no sale de Vaultwarden.
```

por:

```md
   `list_db = False` oculta el gestor web de bases y
   Odoo rechaza sus operaciones (`odoo/service/db.py`,
   `check_db_management_enabled`). Aun así la clave es de 32+ caracteres y no
   sale de Vaultwarden: es la barrera si alguien reactiva `list_db`.
```

5. En `compose/render_odoo_conf.py`, en la línea 4, cambia `/etc/odoo/odoo.conf.tpl (copiada en la imagen por compose/Dockerfile) lleva` por `/etc/odoo/odoo.conf.tpl por compose/Dockerfile lleva`. Nada más cambia en ese archivo.

Verificación en verde. Córrela **antes** del commit, para que `git diff --check HEAD` vea los cambios:

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r2 2 'out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 3; test $rc -eq 0 && printf "%s\n" "$out" | grep -q "Ran 22 tests" && make test && ! grep -q "copiada en la imagen" compose/render_odoo_conf.py && ruff check compose/render_odoo_conf.py tests/test_odoo_conf_seguro.py && test "$(git diff HEAD --numstat -- compose/render_odoo_conf.py | cut -f1,2)" = "$(printf "1\t1")" && git diff --check HEAD'
```

Commit: `git -c core.fsmonitor=false commit --only -m "docs: list_db cierra el gestor de bases, GitHub App de Coolify y líneas a 80 columnas" -- docs/INSTALACION.md compose/render_odoo_conf.py`

## Verificación final

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r2 final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Si un escáner sale con 1 por `os.execv(ENTRYPOINT, …)` en `compose/render_odoo_conf.py`, no lo cambies: escribe `bloqueo.md` con la salida y PARA.

## Fuera de alcance

- Bloquear `/web/database/` en el proxy de Coolify (Traefik): endurecimiento posterior. Con `list_db = False`, Odoo ya rechaza esas operaciones.
- `pg_isready` en el contenedor de Odoo (§8) y los nombres de volumen de §6: van en un PR de docs aparte.
- Datos demo con `-i base`: los confirma la checklist del primer despliegue.

PLAN_LISTO
