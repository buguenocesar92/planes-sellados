# Plan: distribuidora-odoo-admin-passwd-r2

Repo: `Hefesto-spa/hefesto-distribuidora-odoo`. Misma rama `feature/odoo-admin-passwd`, sobre `ad4fcbd`: la construcción sellada de `distribuidora-odoo-admin-passwd`, todavía sin PR.
**Zona sensible:** es el runbook y el docstring de la clave maestra. Construye sonnet; revisan Copilot cuenta 2 y Antigravity cuenta 1.

## Datos de cliente: no

## Diagnóstico

Es una corrección `rN` del plan `distribuidora-odoo-admin-passwd`, ya construido. Al sellar su gemelo `mantenciones-odoo-admin-passwd`, opus encontró errores de texto que también tiene distribuidora (1-3 y 5); el 4 y el 6 salieron de las rondas de este plan:

1. **Recurso de Coolify equivocado.** `docs/INSTALACION.md:30-31` manda a crear `New Resource → "Docker Compose"`, el compose vacío que se pega inline. Ese recurso no tiene **Base Directory** ni construye desde el repo, que es lo que exige el paso siguiente.
2. **Numeración de §1.** Además, `docs/INSTALACION.md:32-38` salta del 2 al 4, y los pasos nuevos quedan en 5 y 6.
3. **Mensaje de log inexistente.** `docs/INSTALACION.md:57` espera el log `httpd started`. Con `workers = 4` (prefork), Odoo imprime `HTTP service (werkzeug) running`.
4. **`list_db` descrito a medias.** `docs/INSTALACION.md:65-66` dice que `list_db = False` «cierra» `/web/database/*`. Es correcto, y queda citado.
   - Verificado en Odoo 19.0 (`odoo/service/db.py:48-51`, `check_db_management_enabled`): con `list_db` falso, `exp_create_database`, `exp_duplicate_database`, `exp_drop`, `exp_dump`, `dump_db`, `exp_restore`, `restore_db`, `exp_rename`, `exp_change_admin_password` y `exp_migrate_databases` (líneas 178-426) lanzan `AccessDenied`, aunque la clave maestra sea correcta.
   - La ronda 1 del gemelo propuso decir que seguían respondiendo; era falso y se descarta.
   - El texto nuevo cita la fuente y explica por qué la clave sigue importando: es la barrera si alguien reactiva `list_db`.
   - **Corrección del diagnóstico del plan padre:** en distribuidora, `list_db = False` ya estaba en `main`, así que la clave literal no daba el gestor de bases. Sí lo da en soporte, que no tiene `list_db`.
5. **Docstring desactualizado.** `compose/render_odoo_conf.py:3-4` dice «La plantilla montada en … (copiada en la imagen…)», pero desde la ronda 3 la plantilla va copiada dentro de la imagen.
6. **Falta un prerrequisito.** §0 no pide la GitHub App de Coolify que necesita el paso «Private Repository».

## Historial de crítica

- Hallazgos heredados de la ronda 1 del gemelo `mantenciones-odoo-admin-passwd` (opus); el gemelo selló SIN_OBJECIONES en la ronda 2.
- Ronda 1 de este plan (opus): 6 objeciones, todas aplicadas.
  - Aserciones de lo corregido (log, aviso, numeración, GitHub App).
  - Prerrequisito de la GitHub App en §0.
  - Docstring sin «copiada» repetido.
  - La comprobación de la Tarea 1 ya no se llama verde.
  - Verificar antes del commit.
  - Línea partida a 80 columnas.
- Ronda 2 de este plan (opus): 4 objeciones, todas aplicadas.
  - `list_db` verificado en el código de Odoo 19.0: sí cierra las operaciones, así que se corrige el texto propuesto.
  - Las dos líneas nuevas partidas a 80 columnas.
  - Diagnóstico con el número correcto de hallazgos.
  - La comprobación de la Tarea 1 verifica que las aserciones existan.
- Ronda 3 de este plan (opus): 3 objeciones menores, todas aplicadas.
  - Mensajes de commit coherentes con `list_db`.
  - Bloque a 80 columnas.
  - `numstat` 2/2 en `render_odoo_conf.py`.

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
  - Se registran con `bash $S/verificar.sh distribuidora-odoo-admin-passwd-r2 <N|final> [--rojo] '<comando>'`.
  - `verificacion.txt` solo se anexa.
- **Alcance:** solo `tests/test_odoo_conf_seguro.py`, `docs/INSTALACION.md` y las líneas 3-4 de `compose/render_odoo_conf.py`.

## Tarea 1: aserciones del runbook (rojo)

En `tests/test_odoo_conf_seguro.py`, dentro de `Documentacion.test_runbook_sin_gestor_de_bases_ni_yaml_pegado`, justo después de la línea `        self.assertIn("id -un", texto)`, agrega estas diez líneas exactas, con 8 espacios de sangría:

```python
        self.assertNotIn('New Resource → "Docker Compose"', texto)
        self.assertIn("Private Repository", texto)
        self.assertNotIn("httpd started", texto)
        self.assertIn("oculta el gestor web de bases", texto)
        self.assertIn("HTTP service (werkzeug) running", texto)
        self.assertIn("Odoo rechaza sus operaciones", texto)
        self.assertNotIn("\n4. Build Pack", texto)
        self.assertIn("\n4. Monta el repo", texto)
        self.assertIn("\n5. Domain del servicio `odoo`", texto)
        self.assertIn("GitHub App de Coolify", texto)
```

Verificación en rojo: lint del test, exactamente 22 tests y un solo fallo.

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r2 1 --rojo 'ruff check tests/test_odoo_conf_seguro.py || exit 0; out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); printf "%s\n" "$out" | tail -n 3; ! { printf "%s\n" "$out" | grep -q "Ran 22 tests" && printf "%s\n" "$out" | grep -q "FAILED (failures=1)$"; }'
```

Commit: `git -c core.fsmonitor=false commit --only -m "test: runbook por repo privado, log real de arranque y list_db que cierra el gestor de bases (rojo)" -- tests/test_odoo_conf_seguro.py`

Comprobación de la Tarea 1 (la suite sigue en rojo; solo se comprueban ruff y la cantidad de tests, y la registra la compuerta de entrega):

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r2 1 'ruff check tests/test_odoo_conf_seguro.py && test "$(grep -c -e "GitHub App de Coolify" -e "Odoo rechaza sus operaciones" -e "HTTP service (werkzeug) running" tests/test_odoo_conf_seguro.py)" -eq 3 && python3 -m unittest tests.test_odoo_conf_seguro 2>&1 | grep -q "Ran 22 tests"'
```

## Tarea 2: runbook y docstring (verde)

Cada reemplazo se ubica por su texto exacto.

1. En `docs/INSTALACION.md`, reemplaza estas tres líneas (30-32):

```
2. New Resource → "Docker Compose" (no Dockerfile individual, hay dos servicios
   acoplados: db + odoo).
4. Build Pack: `docker-compose`.
```

por:

```md
2. New Resource → **Private Repository (with GitHub App)** →
   `Hefesto-spa/hefesto-distribuidora-odoo`, rama `main`.
3. Build Pack: `docker-compose`.
```

2. En `docs/INSTALACION.md`, `5. Monta el repo desde el git-source` pasa a `4. Monta el repo desde el git-source`, y `` 6. Domain del servicio `odoo` `` pasa a `` 5. Domain del servicio `odoo` ``. Solo cambia el número.
3. En `docs/INSTALACION.md`, reemplaza la línea `` 2. Esperar a que el log muestre `httpd started` y el healthcheck del servicio `` por estas dos, sin tocar la siguiente (`` `db` (`pg_isready`) verde. ``):

```md
2. Esperar a que el log de `odoo` muestre `HTTP service (werkzeug) running`
   y el healthcheck del servicio
```

4. En `docs/INSTALACION.md`, reemplaza estas dos líneas:

```
   El nombre de la base es `POSTGRES_DB`, el mismo que sirve `dbfilter`. El
   gestor web de bases (`/web/database/*`) está cerrado con `list_db = False`.
```

por:

```md
   El nombre de la base es `POSTGRES_DB`, el mismo que sirve `dbfilter`.
   `list_db = False` oculta el gestor web de bases y
   Odoo rechaza sus operaciones (`odoo/service/db.py`,
   `check_db_management_enabled`). Aun así la clave es de 32+ caracteres y no
   sale de Vaultwarden: es la barrera si alguien reactiva `list_db`.
```

5. En `docs/INSTALACION.md` §0, inserta justo después de la línea `- Coolify provisionado (URL del panel, API token o login).` estas dos líneas:

```md
- GitHub App de Coolify instalada en la organización `Hefesto-spa` con acceso
  a `hefesto-distribuidora-odoo` (Coolify → Sources).
```

6. En `compose/render_odoo_conf.py`, reemplaza las líneas 3-4:

```
Odoo no expande variables de entorno en odoo.conf. La plantilla montada en
/etc/odoo/odoo.conf.tpl (copiada en la imagen por compose/Dockerfile) lleva las lineas `admin_passwd = __ADMIN_PASSWD__` y
```

por:

```
Odoo no expande variables de entorno en odoo.conf. La plantilla copiada en
/etc/odoo/odoo.conf.tpl por compose/Dockerfile lleva las lineas `admin_passwd = __ADMIN_PASSWD__` y
```

Nada más cambia en ese archivo.

Verificación en verde. Córrela **antes** del commit, para que `git diff --check HEAD` vea los cambios:

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r2 2 'out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 3; test $rc -eq 0 && printf "%s\n" "$out" | grep -q "Ran 22 tests" && make test && grep -q "La plantilla copiada en" compose/render_odoo_conf.py && ! grep -q "montada" compose/render_odoo_conf.py && grep -q "^4\. Monta el repo" docs/INSTALACION.md && grep -q "^5\. Domain del servicio" docs/INSTALACION.md && ruff check compose/render_odoo_conf.py tests/test_odoo_conf_seguro.py && test "$(git diff HEAD --numstat -- compose/render_odoo_conf.py | cut -f1,2)" = "$(printf "2\t2")" && git diff --check HEAD'
```

Commit: `git -c core.fsmonitor=false commit --only -m "docs: Coolify por repo privado, log real de arranque y list_db que cierra el gestor de bases" -- docs/INSTALACION.md compose/render_odoo_conf.py`

## Verificación final

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r2 final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Si un escáner sale con 1 por `os.execv(ENTRYPOINT, …)` en `compose/render_odoo_conf.py`, no lo cambies: escribe `bloqueo.md` con la salida y PARA.

## Fuera de alcance

- Bloquear `/web/database/` en el proxy de Coolify (Traefik): endurecimiento posterior. Con `list_db = False`, Odoo ya rechaza esas operaciones.
- `pg_isready` en el contenedor de Odoo (§8) y los nombres de volumen de §6: PR de docs aparte.
- Datos demo con `-i base`: lo confirma la checklist del primer despliegue.

PLAN_LISTO
