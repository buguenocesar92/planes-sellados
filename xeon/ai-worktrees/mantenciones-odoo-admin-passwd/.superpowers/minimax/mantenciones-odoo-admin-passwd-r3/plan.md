# Plan: mantenciones-odoo-admin-passwd-r3

Repo: `Hefesto-spa/hefesto-mantenciones-odoo`. Misma rama `feature/odoo-admin-passwd`, sobre `34fbf77`.
**Zona sensible:** credencial inicial del usuario `admin`. Construye sonnet; revisan Copilot cuenta 2 y Antigravity cuenta 1.

## Datos de cliente: no

## Diagnóstico

Es una corrección `rN` pedida por la revisión de Copilot cuenta 2 del PR de distribuidora (VEREDICTO: CAMBIOS, severidad alta, confianza 9/10). Aplica igual a los dos gemelos.

1. **Ventana pública con `admin`/`admin`.** El runbook asigna el dominio en §1 paso 5, antes del primer deploy. Después, `-i base` (§2 paso 3) crea el usuario `admin` con clave `admin`, que solo se cambia en §2 paso 4 entrando por la web pública.
   - Entre los dos pasos, cualquiera puede entrar como administrador.
   - «Sin pausa» no cierra la ventana.
2. **Corrección.** El dominio queda vacío en el primer deploy, sin ruta pública. La clave de `admin` se cambia desde la Terminal del contenedor con `odoo shell` y `getpass`, que no la muestra ni la deja en el historial. Recién entonces se asigna el dominio y se hace redeploy.
   - `env.ref("base.user_admin")` es el usuario admin que crea `base`.
   - `odoo shell` no levanta el servidor HTTP.

## Historial de crítica

- Nace de la revisión `revision-1.md` (Copilot cuenta 2) del plan `distribuidora-odoo-admin-passwd`.
- Ronda 1 (opus, sobre los dos gemelos): objeciones aplicadas.
  - Aserciones de `env.cr.commit()`, de la doble entrada y del dominio vacío.
  - Aviso del dominio autogenerado de Coolify.
  - Clave con confirmación y 16 caracteres o más.
  - Aviso de `GetPassWarning`.
  - Bloque partido a ~80 columnas.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Es el orden de pasos de un runbook y aserciones de un test que ya existe.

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
  - Se registran con `bash $S/verificar.sh mantenciones-odoo-admin-passwd-r3 <N|final> [--rojo] '<comando>'`.
  - `verificacion.txt` solo se anexa.
- **Alcance:** solo `tests/test_odoo_conf_seguro.py` y `docs/INSTALACION.md`.

## Tarea 1: aserciones del orden seguro (rojo)

En `tests/test_odoo_conf_seguro.py`, dentro de `Documentacion.test_runbook_sin_gestor_de_bases_ni_yaml_pegado`, justo después de la línea `        self.assertIn("id -un", texto)`, agrega estas siete líneas exactas, con 8 espacios de sangría:

```python
        self.assertNotIn("`admin` / `admin`", texto)
        self.assertIn("getpass.getpass(", texto)
        self.assertIn('env.ref("base.user_admin")', texto)
        self.assertLess(texto.index("getpass.getpass("), texto.index("mantenciones.hefesto.cl:8069"))
        self.assertIn("env.cr.commit()", texto)
        self.assertIn('p == getpass.getpass("Repite: ")', texto)
        self.assertIn("déjalo **vacío** en el primer deploy", texto)
```

Verificación en rojo: lint del test, exactamente 22 tests y un solo fallo.

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r3 1 --rojo 'ruff check tests/test_odoo_conf_seguro.py || exit 0; out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); printf "%s\n" "$out" | tail -n 3; ! { printf "%s\n" "$out" | grep -q "Ran 22 tests" && printf "%s\n" "$out" | grep -q "FAILED (failures=1)$"; }'
```

Commit: `git -c core.fsmonitor=false commit --only -m "test: la clave de admin se cambia antes de publicar el dominio (rojo)" -- tests/test_odoo_conf_seguro.py`

Comprobación de la Tarea 1 (la suite sigue en rojo; se comprueban ruff, que estén las aserciones y la cantidad de tests):

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r3 1 'ruff check tests/test_odoo_conf_seguro.py && test "$(grep -c -e "getpass.getpass(" -e "base.user_admin" -e "env.cr.commit()" -e "vacío" tests/test_odoo_conf_seguro.py)" -eq 6 && python3 -m unittest tests.test_odoo_conf_seguro 2>&1 | grep -q "Ran 22 tests"'
```

## Tarea 2: dominio después de la clave (verde)

1. En `docs/INSTALACION.md` §1, reemplaza estas tres líneas:

```
5. Domain del servicio `odoo`: `https://mantenciones.hefesto.cl:8069` (el `:8069`
   indica a Coolify el puerto interno; no se publica en el host). Coolify
   gestiona HTTPS con Let's Encrypt. En el primer deploy, si el compose falla con
```

por:

```md
5. Domain del servicio `odoo`: déjalo **vacío** en el primer deploy. Si
   Coolify rellenó un dominio generado (wildcard del servidor o `sslip.io`),
   bórralo y confirma que el campo queda en blanco antes de desplegar. Se asigna
   en §2 paso 5, después de cambiar la clave de `admin`. En el primer deploy, si
   el compose falla con
```

   Las dos líneas siguientes, que no cambian, son (`` `ADMIN_PASSWD requerido` o el log… `` y `` menos de 32 caracteres`, corrige… ``) no cambian.

2. En `docs/INSTALACION.md` §2, reemplaza el paso 4 completo (estas seis líneas):

```
4. Entrar a `https://mantenciones.hefesto.cl/web/login` con `admin` / `admin` y
   cambiar esa clave en el acto (Preferencias → Seguridad de la cuenta). Después,
   en Ajustes: **Language** Español (Chile), **Country** Chile, **Currency** CLP.
   Los pasos 3 y 4 van sin pausa: si no es posible, quita el dominio del servicio
   en Coolify hasta haber cambiado la clave de `admin`. Esa clave es distinta de
   `ADMIN_PASSWD` (la clave maestra) y es la que usa el import de §4.
```

por:

```md
4. Cambiar la clave de `admin` desde la misma Terminal, sin dominio público:
   `odoo shell -c /tmp/odoo.conf --db_user "$POSTGRES_USER" --db_password "$POSTGRES_PASSWORD" --no-http -d "$POSTGRES_DB"`
   y, en el prompt de Python:
   `import getpass; p = getpass.getpass("Nueva clave: "); assert len(p) >= 16 and p == getpass.getpass("Repite: "), "no coinciden o es corta"; env.ref("base.user_admin").write({"password": p}); env.cr.commit(); del p`
   `getpass` no muestra la clave ni la deja en el historial. Si aparece
   `GetPassWarning`, la clave se vio en pantalla: cancela con Ctrl+C y abre la
   Terminal de nuevo. Esa clave es distinta de `ADMIN_PASSWD` (la clave
   maestra) y es la que usa el import de §4.
5. Recién ahora asignar el Domain del servicio `odoo`:
   `https://mantenciones.hefesto.cl:8069` (el `:8069` indica a Coolify el
   puerto interno; no se publica en el host) y redeploy. Coolify gestiona
   HTTPS con Let's Encrypt. Entrar a
   `https://mantenciones.hefesto.cl/web/login` con `admin` y la clave
   nueva, y en Ajustes: **Language** Español (Chile), **Country** Chile,
   **Currency** CLP.
```

Verificación en verde. Córrela **antes** del commit, para que `git diff --check HEAD` vea los cambios:

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r3 2 'out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 3; test $rc -eq 0 && printf "%s\n" "$out" | grep -q "Ran 22 tests" && make test && ruff check tests/test_odoo_conf_seguro.py && test -z "$(git diff HEAD --name-only | grep -v -x -e docs/INSTALACION.md -e tests/test_odoo_conf_seguro.py)" && git diff --check HEAD'
```

Commit: `git -c core.fsmonitor=false commit --only -m "docs: el dominio de Odoo se publica recién después de cambiar la clave de admin desde la terminal" -- docs/INSTALACION.md`

## Verificación final

```
bash $S/verificar.sh mantenciones-odoo-admin-passwd-r3 final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Si un escáner sale con 1 por `os.execv(ENTRYPOINT, …)` en `compose/render_odoo_conf.py`, no lo cambies: escribe `bloqueo.md` con la salida y PARA.

## Fuera de alcance

- Automatizar el cambio de clave de `admin` en el arranque.
- Bloquear `/web/database/` en Traefik; `pg_isready` (§8) y los nombres de volumen de §6. Van en el PR de docs aparte.

PLAN_LISTO
