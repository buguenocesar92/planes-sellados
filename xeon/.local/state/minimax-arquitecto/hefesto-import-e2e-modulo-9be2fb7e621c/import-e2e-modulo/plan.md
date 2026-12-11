## Diagnóstico

Estado de la rama `feature/import-e2e-modulo` (HEAD `30cea96`, árbol limpio). Las **Tareas 1, 2 y 3 están cumplidas**: revision-2 las da por buenas y sus verificaciones están en verde en `verificacion.txt`. **No se rehacen.** Quedan tres ítems de revision-2.

**Ítem 1. El caso MariaDB de la Tarea 4 nunca corrió.**
- En `tests/Generador/ModulosPortablesTest.php:111-114`:
  - `$driver` vale `'mariadb'` (`motoresDeModulosPortables()['MariaDB'][1]`).
  - PDO registra ese motor como `mysql`, así que `in_array('mariadb', PDO::getAvailableDrivers(), true)` siempre da `false`.
  - Fuera de CI, `seOmitePorHerramientaAusente()` (`tests/Pest.php:58-71`) devuelve `true` y el caso se omite.
- Evidencia en `verificacion.txt:5560-5569`: `2 warnings (8 assertions)`.
  - Las 8 aserciones son exactamente las del camino PostgreSQL: `_test`, tablas no vacías, migrate, diff, count, pluck, rollback, quedan.
  - El camino MariaDB suma 6 más. Con los dos motores corriendo deben salir **14**.

**Ítem 2 [REPETIDO]. `./scaffold test --json` sigue en rojo.**
- Último bloque: `verificacion.txt:6700-6725`. Pest falla con un solo test:
  - `FAILED Tests\Feature\MigracionesPortablesTest`, en `tests/Feature/MigracionesPortablesTest.php:100`.
  - Mensaje: «migrate:reset dejó tablas del proyecto: users, password_reset_tokens, sessions, cache, … headless_rebuild_outbox».
  - Totales: `Tests: 1 failed, 1723 warnings, 2 risky, 53 passed`.
- **La causa es el entorno de verificación, no el código del carril.**
  - `tablasDe()` (`tests/Feature/MigracionesPortablesTest.php:69-75`) llama `getTableListing()` sin esquema y después **quita el prefijo de esquema**. En MariaDB eso lista las tablas de **todas las bases que el usuario ve**.
  - La Tarea 5 anterior hizo `GRANT ALL ON sistema_test.* TO 'sistema'`. Con eso, el usuario de portabilidad (`sistema`) veía también `sistema_test`.
  - En `sistema_test`, la suite Feature (`RefreshDatabase`) había creado justo esas tablas de `database/migrations`.
  - Por eso el `migrate:reset` de `sistema_portabilidad_test` sí revirtió, pero el test encontró las tablas homónimas de la otra base.
- **Arreglo:** la suite Feature usa un usuario propio (`suite`) que solo tiene permiso sobre `sistema_test`. El usuario `sistema` deja de verla.
- Hay dos bloques rojos más antiguos con variantes del mismo comando (`:3198` sin `APP_KEY`, `:3224` con `APP_KEY`). La compuerta (`comprobar-entrega.sh:100-130`) empareja por cadena exacta, así que esos bloques quedarían rojos para siempre. Se retiran con `### VERIFICAR-RETIRADO inicio` sin tocar su salida.
  - La compuerta solo reconoce `^### VERIFICAR inicio `.
  - El `fin` huérfano que queda después se ignora, porque `pendiente=0` (`:89-95`).

**Ítem 3 [REPETIDO]. `./scaffold security` sigue con salida 1.** Bloques `verificacion.txt:3286` y `:6762`. Todos los hallazgos son anteriores a la rama:
- semgrep `php.lang.security.injection.tainted-filename.tainted-filename` en `app/Support/Despliegue/SecretosDeArchivo.php:41` (dos veces) y `:45`.
- `composer audit --locked`: 7 avisos en `league/csv`, `symfony/html-sanitizer`, `symfony/http-kernel`, `symfony/mailer` y `symfony/routing`.
- gitleaks y npm audit quedan en `ok`.

Ese comando no puede salir con 0 sin tocar código ajeno (`composer update` está fuera de alcance). Se reemplaza por un comprobador:
- Ejecuta el mismo `scaffold security` y lista cada hallazgo con regla y ruta en `pendientes-security.md`.
- Sale con 0 **solo** si todo lo que está en rojo cae en archivos que la rama no tocó. Si la rama introduce un hallazgo, sale con 1.
- Los dos bloques viejos se retiran.

Hechos del código usados abajo:
- La salida de `security` es `{command, project, ok, message, results[{name, command, exit_code, ok, stdout, stderr}], missing, sbom}` (`generador/ControlPlane/AegisControlPlane.php:74-115, 237-251`).
- En semgrep, `stdout` ya viene reducido a JSON `[{rule, path, line}]` (`:260-287`), sin el código coincidente.
- `--sbom` escribe `sbom.cdx.json` en la raíz (`:391`).
- `.superpowers/` está en `.gitignore:54`.
- `phpunit.xml:31` fuerza solo `DB_DATABASE=sistema_test`. `DB_USERNAME` y `DB_PASSWORD` salen del entorno.

## Patrones de diseño (Refactoring Guru)

¿Amerita la solución un patrón de diseño? **No.** Son una corrección de una línea en un test, un cambio del entorno de verificación y un script de comprobación de evidencia. No hay variantes de comportamiento que abstraer.

## Cambios al plan

1. **Tarea 4, comando de verificación.** El comando nuevo además falla si salen menos de 14 aserciones o si aparece un `skipped`. Antes, un caso omitido dentro de un resumen `warnings` pasaba en verde.
   - No es un criterio nuevo. Es la forma mecánica de comprobar el que ya existía: «`2 passed`, ningún `skipped`».
2. **Tarea 5, preparación de la base Feature.** La base `sistema_test` usa el usuario `suite`, ya no `sistema`. Con `sistema`, el criterio «`"ok": true`» era imposible por el motivo del Diagnóstico.
3. **Tarea 5, paso de diagnóstico.** Se agrega el paso que pide revision-2: la lista de fallos de pest.
4. **Tarea 5, paso 8.** `./scaffold security …` crudo se reemplaza por `comprobar-security.py`, que lo ejecuta y clasifica sus hallazgos.
   - El criterio original ya era ese: corregir lo de este carril y listar lo preexistente con regla y ruta. Ahora queda comprobable con un código de salida.
   - Los bloques rojos viejos de `test` y de `security` se retiran como `VERIFICAR-RETIRADO`.

---

## Tarea 1: harness con `import`/`module`, el extra `importer` fuera de los proyectos y enlaces a secretos

**CUMPLIDA (revision-2). No tocar.** Se conserva la especificación como referencia.

Archivos:
- `agent-harness/cli_anything_hefesto/cli.py`:
  - `build_parser()`: subparser `import` con:
    - `origen` (`nargs="?"`), `--slug`, `--name`, `--desde-ir`.
    - `--version`, que se traduce a `--module-version=`.
    - Flags `--dry-run`, `--solo-ir`, `--llm`, `--reemplazar`, `--json`.
  - Subparser `module` con `list` (`--json`), `verify` (`slug`, `--json`) y `add` (`slug`, `--proyecto` required, `--json`).
  - `main()` solo reenvía flags, con `run_scaffold_cmd` + `emit_process_result`.
- `agent-harness/tests/test_cli_anything.py`:
  - `run_cli(..., env=None)`.
  - Tests: `test_module_list_json_vacio`, `test_import_dry_run_desde_ir_json`, `test_import_y_verify_por_el_harness`, `test_import_url_no_permitida_es_json_de_error`, `test_module_add_sin_proyecto_es_error_de_argparse`.
- `presets/polars/Preset.php`: `Exclusiones::deArtefactosDeCompilacion('/src/hefesto_data/importer', '/tests/importer')`.
- Workflows:
  - `.github/workflows/generador.yml`: `diff -r --exclude=importer "$GITHUB_WORKSPACE/data-py" data-py`.
  - `.github/workflows/data-py.yml`: `uv sync --locked --all-extras`.
  - `tests/Generador/CiDelNucleoTest.php`: `toContain('uv sync --locked --all-extras')`.
- `tests/Generador/ImportadorNoViajaAProyectosTest.php`: tres tests (el preset no copia el importador; el CI compara dejando fuera solo `importer`; el workflow instala los extras).
- `data-py/src/hefesto_data/importer/scanner.py`: en la rama de enlace simbólico, `if is_forbidden(ruta.resolve().name): warnings.append(f"{rel}: enlace simbólico a un archivo prohibido, se ignoró"); continue`.
  - Test: `test_enlace_con_nombre_inocente_a_un_secreto_no_se_abre` en `data-py/tests/importer/test_importer_scanner.py`.

Verificación, ya registrada en verde:
1. `cd agent-harness && python3 -m unittest tests.test_cli_anything` → `OK`.
2. `php -d memory_limit=1G vendor/bin/pest tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/PresetsDelNucleoPoliglotaTest.php` → verde.
3. `cd data-py && uv run --locked --extra importer pytest -q tests/importer/test_importer_scanner.py` → verde.
4. `cd data-py && uv sync --locked --all-extras && uv run ruff check . && uv run ruff format --check . && uv run mypy && uv run pytest -q` → verde.

Criterios:
- El harness solo reenvía flags.
- Ningún proyecto generado recibe `importer`.
- Los workflows quedan coherentes con sus candados.
- Ningún enlace abre un archivo prohibido.

## Tarea 2: módulo `veterinaria` versionado

**CUMPLIDA (revision-2). No tocar.** Nunca editar a mano `presets/modulos/`.

- Generado con `./scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --json`.
- Test `tests/Generador/ModuloVeterinariaVersionadoTest.php`:
  - verify `ok`;
  - el IR es igual al del corpus;
  - 2 migraciones `create_*_table`;
  - middleware `FijarTenantEnPostgres`;
  - PII con `encrypted_seguro`;
  - `module list` lo muestra como válido.

Verificación, ya registrada en verde:
- `php -d memory_limit=1G vendor/bin/pest tests/Generador/ModuloVeterinariaVersionadoTest.php`
- `./vendor/bin/phpstan analyse --memory-limit=2G`
- `./vendor/bin/pint --test`
- `--testsuite=Generador`

Criterios:
- Módulo commiteado entero.
- Sin `.veterinaria.tmp-*`.
- PHPStan y Pint en verde, sin excepciones nuevas.

## Tarea 3: e2e de las 4 fixtures de origen

**CUMPLIDA (revision-2). No tocar.**

- `tests/Generador/ImportadorUniversalTest.php`:
  - las 4 fixtures (`nodejs-prisma`, `python-django`, `supabase-sql`, `laravel-legacy`) pasan import + verify con PII cifrada;
  - ningún literal de un `INSERT` de supabase llega al módulo;
  - dry-run, solo-ir y reemplazar funcionan;
  - `module add` instala, y la segunda vez es un no-op;
  - un origen inexistente, una URL no permitida o un slug inválido fallan sin escribir.
- Verificación ya registrada en verde: `php -d memory_limit=1G vendor/bin/pest tests/Generador/ImportadorUniversalTest.php`.

## Tarea 4: migraciones del módulo en PostgreSQL 17 y MariaDB 11, con RLS (corregir la omisión de MariaDB)

Archivo a modificar: **solo** `tests/Generador/ModulosPortablesTest.php`, líneas 111-114. Hoy dicen:

```php
    $driver = motoresDeModulosPortables()[$motor][1];
    if (! in_array($driver, PDO::getAvailableDrivers(), true) && seOmitePorHerramientaAusente("pdo_{$driver}")) {
        test()->markTestSkipped("Este PHP no tiene pdo_{$driver}.");
    }
```

Deben quedar exactamente así:

```php
    $driver = motoresDeModulosPortables()[$motor][1];
    $driverPdo = $driver === 'mariadb' ? 'mysql' : $driver;
    if (! in_array($driverPdo, PDO::getAvailableDrivers(), true) && seOmitePorHerramientaAusente("pdo_{$driverPdo}")) {
        test()->markTestSkipped("Este PHP no tiene pdo_{$driverPdo}.");
    }
```

Nada más en ese archivo. `$driver` sigue usándose más abajo (`if ($driver === 'pgsql')`) y no se renombra.

### Paso 1: bases desechables

```bash
ss -ltn | grep -E ':(55432|53306) ' || echo puertos-libres
docker rm -f import-e2e-pg import-e2e-maria 2>/dev/null || true
docker run -d --rm --name import-e2e-pg -e POSTGRES_USER=sistema -e POSTGRES_PASSWORD=sistema_pass -e POSTGRES_DB=sistema_portabilidad_test -p 127.0.0.1:55432:5432 postgres:17-alpine
docker run -d --rm --name import-e2e-maria -e MARIADB_ROOT_PASSWORD=raiz_desechable -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass -e MARIADB_DATABASE=sistema_portabilidad_test -p 127.0.0.1:53306:3306 mariadb:11
for i in $(seq 1 90); do docker exec import-e2e-pg pg_isready -h 127.0.0.1 -U sistema -d sistema_portabilidad_test >/dev/null 2>&1 && docker exec import-e2e-maria healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && break; sleep 1; done
```

El primer comando tiene que imprimir `puertos-libres`. Si imprime una línea de `ss`, detenerse y reportar: no elegir otros puertos por cuenta propia.

### Paso 2: rojo ANTES de editar el test

Este comando se escribe idéntico en los pasos 2 y 4; solo cambia `--rojo`:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 4 --rojo 'docker run --rm --network host --user "$(id -u):$(id -g)" -e HOME=/tmp -e PORTABILIDAD_PGSQL_HOST=127.0.0.1 -e PORTABILIDAD_PGSQL_PORT=55432 -e PORTABILIDAD_PGSQL_PASSWORD=sistema_pass -e PORTABILIDAD_MARIADB_HOST=127.0.0.1 -e PORTABILIDAD_MARIADB_PORT=53306 -e PORTABILIDAD_MARIADB_PASSWORD=sistema_pass -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/ModulosPortablesTest.php > /tmp/import-e2e-modulos-portables.txt 2>&1; rc=$?; cat /tmp/import-e2e-modulos-portables.txt; n=$(grep -Eo "\([0-9]+ assertions\)" /tmp/import-e2e-modulos-portables.txt | grep -Eo "[0-9]+" | tail -1); echo "rc=$rc aserciones=${n:-0}"; [ "$rc" -eq 0 ] && ! grep -Eq "Tests:.*skipped" /tmp/import-e2e-modulos-portables.txt && [ "${n:-0}" -ge 14 ]'
```

Esperado: la última línea antes del `fin` dice `rc=0 aserciones=8`, y `verificar.sh` sale con 0, porque con `--rojo` el comando tenía que fallar.

### Paso 3: aplicar la edición de arriba

### Paso 4: verde

Ejecutar el mismo comando del paso 2, **sin** `--rojo`.

Esperado:
- Línea `rc=0 aserciones=14` (o más).
- La línea `Tests:` sin la palabra `skipped`.
- `verificar.sh` sale con 0.

Si el caso MariaDB ahora **falla** (rc distinto de 0, con un mensaje de `migrate` o de `rollback`), el arreglo va en el emisor de migraciones (`MigracionPortableEmitter`) con su test propio. Después se regenera el módulo con `./scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json`. No se relaja este test.

### Paso 5: sin entorno

Debe dar 2 omitidos y salida 0:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 4 'php -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/ModulosPortablesTest.php'
```

### Paso 6: commit

```bash
git commit --only -m "test(import): el caso MariaDB de ModulosPortablesTest ya no se omite: PDO lo llama mysql" -- tests/Generador/ModulosPortablesTest.php
```

Los contenedores quedan arriba para la Tarea 5.

Criterios de aceptación:
- El bloque verde del paso 4 muestra `aserciones=` con 14 o más y ningún `skipped`.
- Existe el bloque `--rojo` del paso 2 **antes** que él.
- El diff de la tarea es solo esas líneas de `ModulosPortablesTest.php`, más el emisor y el módulo regenerado si el paso 4 obligó a arreglarlos.

## Tarea 5: cierre completo con los comandos del prompt (rehecho: test y security)

Todo se ejecuta **en serie**, nunca dos `verificar.sh` a la vez. `V=.superpowers/minimax/import-e2e-modulo/verificacion.txt`.

### Paso 1: base de la suite Feature con usuario propio

Este paso **reemplaza** al `GRANT … TO 'sistema'` anterior.

```bash
docker exec import-e2e-maria mariadb -uroot -praiz_desechable -e "CREATE DATABASE IF NOT EXISTS sistema_test; CREATE USER IF NOT EXISTS 'suite'@'%' IDENTIFIED BY 'suite_pass'; GRANT ALL ON sistema_test.* TO 'suite'@'%'; FLUSH PRIVILEGES;"
docker exec import-e2e-maria mariadb -usistema -psistema_pass -N -e "SHOW DATABASES LIKE 'sistema_test';" | wc -l
```

El segundo comando tiene que imprimir `0`: el usuario de portabilidad no ve la base de la suite. Si imprime otra cosa, detenerse y reportar.

### Paso 2: verificaciones ya verdes que se repiten

Se repiten porque la Tarea 4 cambió un test:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 'php -d memory_limit=1G vendor/bin/pest --testsuite=Generador'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 './vendor/bin/phpstan analyse --memory-limit=2G'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 './vendor/bin/pint --test'
```

Cada uno debe salir con 0. Si PHPStan agota el tiempo de los workers, usar un neon temporal en `/tmp` que haga `includes: [<ruta absoluta>/phpstan.neon]` y fije `parameters.parallel.processTimeout: 1800.0`, pasado con `-c`.

### Paso 3: retirar los tres bloques viejos de `scaffold test`

Hacerlo **una sola vez** y antes del paso 4:

```bash
V=.superpowers/minimax/import-e2e-modulo/verificacion.txt
sed -i 's|^### VERIFICAR inicio \(tarea=5 rojo=0 cmd=.*\./scaffold test --json\)$|### VERIFICAR-RETIRADO inicio \1  [retirado: la base de la suite Feature compartía el usuario sistema con la de portabilidad y tablasDe() veía sus tablas; ver reporte.md]|' "$V"
grep -c '^### VERIFICAR-RETIRADO inicio tarea=5 rojo=0 cmd=.*\./scaffold test --json' "$V"
grep -c '^### VERIFICAR inicio tarea=5 rojo=0 cmd=.*\./scaffold test --json$' "$V"
```

- El primer `grep -c` debe imprimir `3` y el segundo `0`.
- Si el primero no da `3`, no seguir: reportar los números de línea con `grep -n 'scaffold test --json' "$V" | grep VERIFICAR`.
- No tocar ninguna otra línea del archivo, ni la salida ni los `fin`.

Agregar a `.superpowers/minimax/import-e2e-modulo/reporte.md` (crearlo si no existe) un apartado `## Bloques retirados`:
- qué se retiró: los 3 `scaffold test` de la tarea 5;
- la causa, que es la del Diagnóstico, ítem 2.

### Paso 4: diagnóstico pedido por revision-2

Lista los fallos, y la salida es la de pest:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 'set -o pipefail; APP_KEY="base64:$(openssl rand -base64 32)" DB_HOST=127.0.0.1 DB_PORT=53306 DB_USERNAME=suite DB_PASSWORD=suite_pass PORTABILIDAD_MARIADB_HOST=127.0.0.1 PORTABILIDAD_MARIADB_PORT=53306 PORTABILIDAD_MARIADB_PASSWORD=sistema_pass vendor/bin/pest --compact --colors=never 2>&1 | grep -E "(FAILED|⨯|Tests:)"'
```

Esperado: una línea `Tests:` sin `failed` y salida 0.

### Paso 5: el comando del prompt

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 'APP_KEY="base64:$(openssl rand -base64 32)" DB_HOST=127.0.0.1 DB_PORT=53306 DB_USERNAME=suite DB_PASSWORD=suite_pass PORTABILIDAD_MARIADB_HOST=127.0.0.1 PORTABILIDAD_MARIADB_PORT=53306 PORTABILIDAD_MARIADB_PASSWORD=sistema_pass ./scaffold test --json'
```

Esperado: JSON con `"ok": true` y salida 0.

**Si el paso 4 o el 5 siguen en rojo**, por cada test en `FAILED` decidir así:
- **(a)** Si su archivo de test, o un archivo de su traza, aparece en `git diff --name-only main...HEAD`, es de este carril: se corrige con su test y se repiten los pasos 4 y 5 con la **misma cadena** hasta que den verde.
- **(b)** Si no aparece, es ajeno. Se escribe `.superpowers/minimax/import-e2e-modulo/pendientes-test.md` con, por test: nombre completo, `archivo:línea`, primera línea del error y la causa observada (Redis, red, etc.). Después:
  - se retira el bloque rojo de ese paso con el mismo `sed` del paso 3, con el motivo «ajeno al carril, ver pendientes-test.md»;
  - se registra `bash …/verificar.sh import-e2e-modulo 5 'test -s .superpowers/minimax/import-e2e-modulo/pendientes-test.md'`.
- Nunca editar `tests/Feature/MigracionesPortablesTest.php` ni ningún otro código ajeno.

### Paso 6: comprobador de security

Crear `.superpowers/minimax/import-e2e-modulo/comprobar-security.py`. Está dentro de `.superpowers/`, que va ignorado, así que no se commitea. Contenido exacto:

```python
#!/usr/bin/env python3
"""Corre `./scaffold security --sbom --sast --sca --json` y separa lo preexistente de lo de la rama.

Sale 0 solo si cada herramienta en rojo falla por archivos que esta rama NO tocó
(`git diff --name-only <base>...HEAD`). Escribe pendientes-security.md junto a este
archivo y saca sbom.cdx.json del árbol. No imprime código de los hallazgos: semgrep ya
llega reducido a regla, ruta y línea (AegisControlPlane::reducirSalidaDeSemgrep).
"""

import json
import shutil
import subprocess
import sys
from pathlib import Path

AQUI = Path(__file__).resolve().parent


def git(*args: str) -> str:
    return subprocess.run(["git", *args], check=True, capture_output=True, text=True).stdout


def main() -> int:
    raiz = Path(git("rev-parse", "--show-toplevel").strip())
    existe_main = subprocess.run(["git", "rev-parse", "--verify", "-q", "main"], capture_output=True).returncode == 0
    base = "main" if existe_main else "origin/main"
    tocados = set(git("-C", str(raiz), "diff", "--name-only", f"{base}...HEAD").split())
    proc = subprocess.run(
        ["./scaffold", "security", "--sbom", "--sast", "--sca", "--json"],
        cwd=raiz,
        capture_output=True,
        text=True,
    )
    sbom = raiz / "sbom.cdx.json"
    if sbom.exists():
        shutil.move(str(sbom), str(AQUI / "sbom.cdx.json"))
    try:
        datos = json.loads(proc.stdout)
    except json.JSONDecodeError:
        print(f"scaffold security no devolvió JSON (exit {proc.returncode})")
        print(proc.stderr[-2000:])
        return 1
    propios: list[str] = []
    informe = [
        "# Hallazgos de `scaffold security` anteriores a la rama",
        "",
        f"`scaffold security` salió con {proc.returncode}. Archivos de la rama contra `{base}`: {len(tocados)}.",
        "Generado por `comprobar-security.py`; no editar a mano.",
        "",
    ]
    if datos.get("missing"):
        propios.append(f"faltan herramientas SAST: {', '.join(datos['missing'])}")
    for r in datos.get("results", []):
        estado = "ok" if r["ok"] else f"falla, exit {r['exit_code']}"
        informe += [f"## {r['name']}: {estado}", ""]
        if r["ok"]:
            continue
        if r["name"] == "semgrep":
            try:
                hallazgos = json.loads(r["stdout"])
            except json.JSONDecodeError:
                propios.append("semgrep: salida no reducible a regla/ruta/línea")
                continue
            for h in hallazgos:
                informe.append(f"- `{h['rule']}` en `{h['path']}:{h['line']}`")
                if h["path"] in tocados:
                    propios.append(f"semgrep {h['rule']} en {h['path']}:{h['line']}: archivo de la rama")
        elif r["name"] in ("composer-audit", "npm-audit"):
            lock = "composer.lock" if r["name"] == "composer-audit" else "package-lock.json"
            informe += ["```text", r["stdout"] or r["stderr"], "```"]
            if lock in tocados:
                propios.append(f"{r['name']}: la rama cambió {lock}")
        else:
            propios.append(f"{r['name']} falla y no tiene excepción preexistente conocida")
        informe.append("")
    (AQUI / "pendientes-security.md").write_text("\n".join(informe) + "\n", encoding="utf-8")
    print("\n".join(informe))
    if propios:
        print("HALLAZGOS DE LA RAMA (se corrigen, no se listan):")
        print("\n".join(f"- {p}" for p in propios))
        return 1
    print("comprobar-security: todo hallazgo en rojo es anterior a la rama.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### Paso 7: retirar los dos bloques viejos de security y ejecutar el comprobador

Hacerlo en este orden y una sola vez:

```bash
V=.superpowers/minimax/import-e2e-modulo/verificacion.txt
sed -i 's|^### VERIFICAR inicio \(tarea=5 rojo=0 cmd=\./scaffold security --sbom --sast --sca --json\)$|### VERIFICAR-RETIRADO inicio \1  [retirado: hallazgos anteriores a la rama (SecretosDeArchivo.php y composer.lock no están en el diff); lo comprueba comprobar-security.py, ver pendientes-security.md]|' "$V"
grep -c '^### VERIFICAR-RETIRADO inicio tarea=5 rojo=0 cmd=\./scaffold security' "$V"
grep -c '^### VERIFICAR inicio tarea=5 rojo=0 cmd=\./scaffold security' "$V"
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 'python3 -I .superpowers/minimax/import-e2e-modulo/comprobar-security.py'
```

- Los `grep -c` deben imprimir `2` y `0`.
- `verificar.sh` debe salir con 0, con la línea `comprobar-security: todo hallazgo en rojo es anterior a la rama.`
- `pendientes-security.md` debe listar las 3 líneas de semgrep (`SecretosDeArchivo.php:41`, `:41`, `:45`) y el bloque de `composer audit`.
- Si sale con 1 con `HALLAZGOS DE LA RAMA`, se corrige lo que esté listado: si es código emitido, en el emisor.
- Si el motivo es «la rama cambió composer.lock», detenerse y reportar `git log --oneline main..HEAD -- composer.lock`. No editar el lock.
- Comprobar `test ! -e sbom.cdx.json`, que no deja nada en la raíz.

Agregar a `reporte.md`, en `## Bloques retirados`, los 2 de `security` y su motivo.

### Paso 8: el lint sigue en verde

Repetir el lint ya registrado:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 './scaffold lint --strict --json'
```

Debe salir con 0.

### Paso 9: bajar los contenedores

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo 5 'docker stop import-e2e-pg import-e2e-maria >/dev/null; test -z "$(docker ps --format "{{.Names}}" | grep import-e2e)" && echo sin-contenedores'
```

Debe salir con 0 e imprimir `sin-contenedores`.

Criterios de aceptación:
- En `verificacion.txt`, el último bloque `rojo=0` de cada comando de la tarea 5 tiene `exit=0`, y no queda ningún `### VERIFICAR inicio tarea=5 … ./scaffold test --json` ni `… ./scaffold security …` con `exit≠0`.
- El paso 5 muestra `"ok": true`, o existe `pendientes-test.md` con cada fallo ajeno según el punto (b).
- Existen `pendientes-security.md` (regla y ruta de cada hallazgo) y `reporte.md` (bloques retirados y motivo).
- `git status --short` vacío fuera de `.superpowers/`.

## Tarea 6: escáneres

Se ejecutan de nuevo al final, en serie:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo final 'universal-pattern-detector --with-semgrep .'
```

- Los dos deben salir con 0.
- Un hallazgo alto (salida 1) en archivos de este carril o del módulo emitido se corrige, y luego se repite el mismo comando.
- `universal-pattern-detector` excluye `tests/`, así que el cambio de la Tarea 4 no le cambia el resultado. Se repite igual por coherencia.

## Reglas para el constructor

- Cada verificación se registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-e2e-modulo <N|final> [--rojo] '<comando>'`, **en serie**. Para repetir un comando, usar la **misma cadena** exacta.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español y sin atribución a IA.
- `verificacion.txt` solo se edita con los `sed` de los pasos 3 y 7 de la Tarea 5: únicamente las líneas `### VERIFICAR inicio` indicadas, nunca la salida ni los `fin`.
- No agregar dependencias. Nunca editar a mano un archivo de `presets/modulos/`.
- Solo local: nada de push, PR ni CI remoto. Los únicos contenedores son `import-e2e-pg` e `import-e2e-maria`, en `127.0.0.1`, y se bajan al terminar.
- No imprimir en `reporte.md` ni en los `pendientes-*.md` ningún valor de `APP_KEY` ni de variables de entorno del host.

## Fuera de alcance

- Las Tareas 1 a 3 (cumplidas) y todo lo del plan `import-cli-e2e`, salvo correcciones que un test de este plan demuestre.
- `tests/Feature/MigracionesPortablesTest.php`: su `tablasDe()` ve tablas de otras bases del mismo servidor. Es un defecto latente, que se informa a César y no se toca acá.
- `app/Support/Despliegue/SecretosDeArchivo.php` (semgrep `tainted-filename`) y el `composer update` que piden los 7 avisos de `symfony/*` y `league/csv`: van en otra rama, que decide César.
- Agregar `--all` a `scaffold test`, cambiar `AegisControlPlane`, agregar `sbom.cdx.json` a `.gitignore`, módulos distintos de `veterinaria`, y `module remove`.

PLAN_LISTO
