# Plan: distribuidora-odoo-admin-passwd-r4

Repo: `Hefesto-spa/hefesto-distribuidora-odoo`. Misma rama `feature/odoo-admin-passwd`, sobre `427f345`.
**Zona sensible:** la clave maestra, las credenciales de Postgres y la escritura de la configuración. Construye sonnet; revisan Copilot cuenta 2 y Antigravity cuenta 1.

## Datos de cliente: no

## Diagnóstico

Es una corrección `rN` pedida por la revisión de Copilot cuenta 2 (revision-2.md: VEREDICTO CAMBIOS). Antigravity cuenta 1 aprobó. Este slug cubre solo `hefesto-distribuidora-odoo`; su gemelo lleva su propio slug `-r4`.

1. **Clave repetitiva aceptada.** `compose/render_odoo_conf.py:27-28` solo mira el largo: `"k" * 40` pasa, y es además el fixture `CLAVE` del test (`tests/test_odoo_conf_seguro.py:25`).
   - **Corrección:** exigir al menos 12 caracteres distintos. Una salida de `openssl rand -base64 33` (44 caracteres de 64 símbolos) lo cumple con probabilidad práctica 1.
   - Los fixtures pasan a una clave falsa variada.
2. **Escritura que sigue enlaces.** `compose/render_odoo_conf.py:45` abre `$ODOO_RC` con `O_TRUNC` sin `O_NOFOLLOW`: un enlace simbólico en el destino haría escribir otro archivo, y un enlace duro lo truncaría.
   - **Corrección:** abrir con `O_NOFOLLOW` y sin `O_TRUNC`, convertir el `OSError` en `SystemExit` y, con `fstat`, exigir archivo regular con un solo enlace antes de truncar con `ftruncate`.
   - No se usa `O_EXCL`, porque con `restart: unless-stopped` el contenedor reinicia con su `/tmp` y el archivo ya existe.
3. **Credenciales de Postgres opcionales.** `compose/docker-compose.yaml:8-10` (servicio `db`) y `:32-34` (servicio `odoo`) interpolan `POSTGRES_*` sin `:?`. Si faltan, Compose despliega con valores vacíos.
4. **Runbook.** `docs/INSTALACION.md:44-46` no nombra los errores nuevos (`ADMIN_PASSWD es repetitiva`, `POSTGRES_* requerido`).
5. **Valores que no deben pegarse.** La tabla de variables de `docs/INSTALACION.md` muestra `` `$(openssl rand …)` `` como valor. Pegado en Coolify, ese texto literal sería la contraseña.

## Historial de crítica

- Nace de la revisión de Copilot cuenta 2 (revision-2.md).
- Ronda 1 (opus): rojo invertido, bloque mal cerrado, excepción del compose tardía, alcance del gemelo, runbook sin los errores nuevos, enlace duro, fixture con aspecto de secreto, umbral de 12 sin caso que acepta, docstring. Todo incorporado.

## Patrones de diseño (Refactoring Guru)

- **¿La solución amerita un patrón de diseño?** No. Son validaciones de entrada, una bandera de `os.open` y texto.

## Reglas para el constructor

- **Sin carga en el Xeon.**
  - Permitido: editar, `git`, `python3 -m unittest …`, `make test` y `ruff check <archivos>`. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` solo dentro de `verificar.sh … final`.
  - Prohibido: docker, `pip install`, builds, `~/bin/carga-segura`, `gh` y red.
- Exporta `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- **Secretos.** Nunca leas, crees ni edites un `.env`. Ninguna clave real: el fixture `CLAVE` es falso.
- **Commits.**
  - `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, en español, sin atribución a una IA.
  - Nunca `--no-verify`, `core.hooksPath=/dev/null`, `SKIP_PREPUSH_TESTS` ni `*_OMITIR`. Si un hook bloquea, escribe `bloqueo.md` y PARA.
  - Nada de push ni de PR.
- **Verificaciones.**
  - Se registran con `bash $S/verificar.sh distribuidora-odoo-admin-passwd-r4 <N|final> [--rojo] '<comando>'`.
  - `verificacion.txt` solo se anexa.
- **Alcance:** solo los cuatro archivos de los reemplazos de abajo. Cada reemplazo aparece exactamente una vez, salvo el de las tres líneas `POSTGRES_*` de `compose/docker-compose.yaml`, que aparece dos veces y se aplica en las dos. Si alguno no está o aparece otra cantidad de veces, escribe `bloqueo.md` y PARA.

## Tarea 1: tests endurecidos (rojo)

1. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
CLAVE = "k" * 40
```

por:

```text
CLAVE = "clave-falsa-de-prueba-0123456789"  # 32 caracteres, 23 distintos, falsa
```

2. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
            "POSTGRES_DB=${POSTGRES_DB}",
            "POSTGRES_USER=${POSTGRES_USER}",
            "POSTGRES_PASSWORD=${POSTGRES_PASSWORD}",
```

por:

```text
            "POSTGRES_DB=${POSTGRES_DB:?POSTGRES_DB requerido}",
            "POSTGRES_USER=${POSTGRES_USER:?POSTGRES_USER requerido}",
            "POSTGRES_PASSWORD=${POSTGRES_PASSWORD:?POSTGRES_PASSWORD requerido}",
```

3. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
    def test_entorno_necesario(self) -> None:
```

por:

```text
    def test_entorno_necesario(self) -> None:
        db = yaml.safe_load(COMPOSE.read_text(encoding="utf-8"))["services"]["db"].get("environment", [])
        for nombre in ("POSTGRES_DB", "POSTGRES_USER", "POSTGRES_PASSWORD"):
            self.assertIn(f"{nombre}=${{{nombre}:?{nombre} requerido}}", db)
```

4. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
        for valor in (None, "", "k" * 31, "__ADMIN_PASSWD__" * 3, "${ADMIN_PASSWD}" * 3, "REEMPLAZAR" * 4, CLAVE + "\nx"):
```

por:

```text
        for valor in (None, "", "k" * 31, "__ADMIN_PASSWD__" * 3, "${ADMIN_PASSWD}" * 3, "REEMPLAZAR" * 4, CLAVE + "\nx", "k" * 40, "ab" * 20, "0123456789a" * 3):
```

5. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
    def test_rechaza_nombre_de_base_invalido(self) -> None:
```

por:

```text
    def test_acepta_clave_con_doce_distintos(self) -> None:
        clave = "0123456789ab" * 3
        texto = self.render.renderizar(self.plantilla, dict(ENTORNO, ADMIN_PASSWD=clave))
        self.assertIn(f"admin_passwd = {clave}\n", texto)

    def test_rechaza_nombre_de_base_invalido(self) -> None:
```

6. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
        clave = "a" * 20 + "__DB_NAME__" + "b" * 20
```

por:

```text
        clave = CLAVE[:16] + "__DB_NAME__" + CLAVE[16:]
```

7. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
            alias.symlink_to(plantilla)
```

por:

```text
            alias.symlink_to(plantilla)
            ajeno = Path(d) / "ajeno.conf"
            enlace = Path(d) / "enlace.conf"
            enlace.symlink_to(ajeno)
            duro_origen = Path(d) / "duro-origen.conf"
            duro_origen.write_text("intacto\n", encoding="utf-8")
            duro = Path(d) / "duro.conf"
            os.link(duro_origen, duro)
```

8. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
                ("ODOO_RC es un alias de la plantilla", dict(ENTORNO, ODOO_RC=str(alias))),
```

por:

```text
                ("ODOO_RC es un alias de la plantilla", dict(ENTORNO, ODOO_RC=str(alias))),
                ("ODOO_RC es un enlace a otro archivo", dict(ENTORNO, ODOO_RC=str(enlace))),
                ("ODOO_RC es un enlace duro", dict(ENTORNO, ODOO_RC=str(duro))),
```

9. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
                self.assertFalse(destino.exists())
```

por:

```text
                self.assertFalse(destino.exists())
                self.assertFalse(ajeno.exists())
                self.assertEqual(duro_origen.read_text(encoding="utf-8"), "intacto\n")
```

10. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
        self.assertIn("id -un", texto)
```

por:

```text
        self.assertIn("id -un", texto)
        self.assertNotIn("`$(openssl rand", texto)
        self.assertIn("pega la salida, no la expresión", texto)
        self.assertIn("`ADMIN_PASSWD es repetitiva`", texto)
        self.assertIn("`POSTGRES_* requerido`", texto)
```

11. En `tests/test_odoo_conf_seguro.py`, reemplaza exactamente:

```text
        self.assertIn("| `ADMIN_PASSWD` | `$(openssl rand -base64 33)` |", texto)
```

por:

```text
        self.assertIn("| `ADMIN_PASSWD` | salida de `openssl rand -base64 33` |", texto)
```

Verificación en rojo: ruff limpio, 23 tests y fallan justo estos cuatro: `test_entorno_necesario`, `test_rechaza_clave_ausente_corta_o_marcador`, `test_main_no_escribe_nada_si_falla` y `test_runbook_sin_gestor_de_bases_ni_yaml_pegado`. `test_acepta_clave_con_doce_distintos` pasa ya en rojo (hoy solo se mira el largo).

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r4 1 --rojo 'ruff check tests/test_odoo_conf_seguro.py || exit 0; out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); printf "%s\n" "$out" | tail -n 3; printf "%s\n" "$out" | grep -q "Ran 23 tests" || exit 0; for t in test_entorno_necesario test_rechaza_clave_ausente_corta_o_marcador test_main_no_escribe_nada_si_falla test_runbook_sin_gestor_de_bases_ni_yaml_pegado; do printf "%s\n" "$out" | grep -q "^FAIL: $t " || exit 0; done; printf "%s\n" "$out" | grep -q "^FAIL: test_acepta_clave_con_doce_distintos " && exit 0; exit 1'
```

Commit: `git -c core.fsmonitor=false commit --only -m "test: clave maestra no repetitiva, ODOO_RC sin seguir enlaces, Postgres obligatorio y runbook sin expresiones pegables (rojo)" -- tests/test_odoo_conf_seguro.py`

Comprobación de la Tarea 1 (la suite sigue en rojo; se comprueban ruff, que estén las aserciones y la cantidad de tests):

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r4 1 'ruff check tests/test_odoo_conf_seguro.py && test "$(grep -c -e "ajeno.exists" -e "pega la salida" -e "\"ab\" \* 20" -e "salida de .openssl rand -base64 33" -e "es repetitiva" -e "os.link" -e "doce_distintos" tests/test_odoo_conf_seguro.py)" -eq 7 && python3 -m unittest tests.test_odoo_conf_seguro 2>&1 | grep -q "Ran 23 tests"'
```

## Tarea 2: renderizador, compose y runbook (verde)

1. En `compose/render_odoo_conf.py`, reemplaza exactamente:

```text
es corta o sigue siendo un marcador, el arranque falla sin escribir nada.
```

por:

```text
es corta, repetitiva o sigue siendo un marcador, o si ODOO_RC es un enlace, el arranque falla sin escribir nada.
```

2. En `compose/render_odoo_conf.py`, reemplaza exactamente:

```text
import re
```

por:

```text
import re
import stat
```

3. En `compose/render_odoo_conf.py`, reemplaza exactamente:

```text
LARGO_MINIMO = 32
```

por:

```text
LARGO_MINIMO = 32
DISTINTOS_MINIMO = 12
```

4. En `compose/render_odoo_conf.py`, reemplaza exactamente:

```text
        raise SystemExit("ADMIN_PASSWD es un marcador o tiene espacios")
```

por:

```text
        raise SystemExit("ADMIN_PASSWD es un marcador o tiene espacios")
    if len(set(clave)) < DISTINTOS_MINIMO:
        raise SystemExit("ADMIN_PASSWD es repetitiva: genera una con openssl rand -base64 33")
```

5. En `compose/render_odoo_conf.py`, reemplaza exactamente:

```text
    fd = os.open(destino, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
```

por:

```text
    try:
        fd = os.open(destino, os.O_WRONLY | os.O_CREAT | os.O_NOFOLLOW, 0o600)
    except OSError as error:
        raise SystemExit(f"No se pudo abrir ODOO_RC sin seguir enlaces: {error.strerror}") from None
    info = os.fstat(fd)
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1:
        os.close(fd)
        raise SystemExit("ODOO_RC no es un archivo regular propio")
    os.ftruncate(fd, 0)
```

6. En `compose/docker-compose.yaml`, reemplaza exactamente: Este texto aparece **dos veces** (líneas 8-10 en `db` y 32-34 en `odoo`): reemplaza las dos ocurrencias.

```text
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
```

por:

```text
      - POSTGRES_DB=${POSTGRES_DB:?POSTGRES_DB requerido}
      - POSTGRES_USER=${POSTGRES_USER:?POSTGRES_USER requerido}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD:?POSTGRES_PASSWORD requerido}
```

7. En `docs/INSTALACION.md`, reemplaza exactamente:

```text
   el compose falla con
   `ADMIN_PASSWD requerido` o el log de `odoo` muestra `ADMIN_PASSWD ausente o con
   menos de 32 caracteres`, corrige la variable y redeploy.
```

por:

```text
   el compose falla con `ADMIN_PASSWD requerido` o `POSTGRES_* requerido`, o el
   log de `odoo` muestra `ADMIN_PASSWD ausente o con menos de 32 caracteres` o
   `ADMIN_PASSWD es repetitiva`, corrige la variable y redeploy.
```

8. En `docs/INSTALACION.md`, reemplaza exactamente:

```text
| `POSTGRES_PASSWORD` | `$(openssl rand -base64 32)` | guardar en Vaultwarden |
```

por:

```text
| `POSTGRES_PASSWORD` | salida de `openssl rand -base64 32` | pega la salida, no la expresión. Guardar en Vaultwarden |
```

9. En `docs/INSTALACION.md`, reemplaza exactamente:

```text
| `ADMIN_PASSWD` | `$(openssl rand -base64 33)` | clave maestra de Odoo, 32+ caracteres; sin ella el contenedor no arranca. Guardar en Vaultwarden |
```

por:

```text
| `ADMIN_PASSWD` | salida de `openssl rand -base64 33` | clave maestra de Odoo, 32+ caracteres y 12+ distintos; pega la salida, no la expresión. Sin ella el contenedor no arranca. Guardar en Vaultwarden |
```


Verificación en verde. Córrela **antes** del commit:

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r4 2 'out=$(python3 -m unittest tests.test_odoo_conf_seguro 2>&1); rc=$?; printf "%s\n" "$out" | tail -n 3; test $rc -eq 0 && printf "%s\n" "$out" | grep -q "Ran 23 tests" && make test && ruff check compose/render_odoo_conf.py tests/test_odoo_conf_seguro.py && test "$(grep -c "requerido}" compose/docker-compose.yaml)" -eq 7 && test -z "$(git diff HEAD --name-only | grep -v -x -e docs/INSTALACION.md -e compose/render_odoo_conf.py -e compose/docker-compose.yaml)" && git diff --check HEAD'
```

Commit: `git -c core.fsmonitor=false commit --only -m "compose: clave maestra con 12+ caracteres distintos, ODOO_RC con O_NOFOLLOW, Postgres obligatorio y runbook sin expresiones pegables" -- compose/render_odoo_conf.py compose/docker-compose.yaml docs/INSTALACION.md`

## Verificación final

```
bash $S/verificar.sh distribuidora-odoo-admin-passwd-r4 final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```

Si un escáner sale con 1 por `os.execv(ENTRYPOINT, …)` en `compose/render_odoo_conf.py` o por el fixture `CLAVE` de los tests, no lo cambies: escribe `bloqueo.md` con la salida y PARA.

## Fuera de alcance

- Comprobar el dueño (`st_uid`) de `$ODOO_RC` y abrirlo con `O_NONBLOCK` ante un FIFO: `/tmp` del contenedor es privado y el proceso corre como `odoo`.
- Medir la entropía real de la clave: el umbral de caracteres distintos es una cota práctica, no una medida.
- Bloquear `/web/database/` en Traefik; `pg_isready` (§8) y los nombres de volumen de §6. Van en el PR de docs aparte.

PLAN_LISTO
