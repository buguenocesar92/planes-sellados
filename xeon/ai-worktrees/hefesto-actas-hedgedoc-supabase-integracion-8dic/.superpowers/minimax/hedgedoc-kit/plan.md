# Plan · hefesto-actas-hedgedoc-supabase · respaldo cifrado + ensayo real (ronda 4)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-actas-hedgedoc-supabase-integracion-8dic`, rama `feature/minimax-integracion-actas-8dic`, HEAD `1553a24`. Slug: `hedgedoc-kit`. Base del trabajo: `d22153c`.

## Datos de cliente: no

## Crítica del plan: no se pudo hacer (ARQ_CRITICA_PLAN=0)

Motivo (2026-12-09): la cadena de críticos es `copilot → deepseek → opus`. `deepseek` respondió **HTTP 402 (sin saldo)** y quedó en enfriamiento. `copilot` y `opus` no están autorizados en esta sesión. Se sella sin crítica externa. La red es la verificación mecánica: cada tarea trae su test de aceptación y su comando, y `verificar.sh` guarda la evidencia real (rojo y verde) en `verificacion.txt`.

## Estado de esta ronda (léelo antes de tocar nada)

Las Tareas 1, 2, 3, 4 y 5 **ya están construidas y commiteadas** (commits `d5660b0`, `5f06f0b`, `e72f380`, `f9f2482`, `bc646ae`, más las correcciones de la revisión 2: `36742db`, `4901766`, `1553a24`). La revisión 3 aprobó el código y solo dejó **dos huecos de evidencia**:

- **Ítem 1 [REPETIDO]:** falta la fase roja de la Tarea 3. → Subsección **3.R** de la Tarea 3.
- **Ítem 2:** faltan las verificaciones extra de la Tarea 4 (shellcheck y render del overlay). → Subsección **4.X** de la Tarea 4.

**En esta ronda solo se ejecutan 3.R y 4.X.** No se modifica ningún fichero de código, test ni documentación, salvo que shellcheck dé avisos (ver 4.X, paso 3). En las Tareas 1, 2, 4 (salvo 4.X) y 5 no hay que rehacer nada.

**Por qué falló el ítem 1 las dos veces (diagnóstico de proceso):** `verificar.sh` escribe en `$(git rev-parse --show-toplevel)/.superpowers/minimax/<slug>/verificacion.txt` (`~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:105-112`). Si se invoca **desde dentro** de un worktree temporal, la evidencia queda en ese worktree y se pierde al borrarlo. Por eso, en esta ronda **`verificar.sh` se invoca siempre desde la raíz del worktree principal**, y es **el comando verificado** el que extrae el commit viejo a un temporal y entra en él. No se usa `git worktree`. Se usa `git archive`, que no toca el estado compartido de git.

## Diagnóstico

**1. El dump y los adjuntos se respaldaban en claro** (estado en `d22153c`).
- `scripts/backup.py:42-47` escribía `public.dump` y `files.tar.gz` sin cifrar. `scripts/restore.py:55-71` solo los leía en claro.
- `scripts/check_backup.py:22` solo delegaba en `ejecutar_check`, que detecta el `.env` en claro (`scripts/respaldo_contrato.py:223-237`) pero no `public.dump` ni `files.tar.gz`.
- El patrón equivalente está en `hefesto-encuestas-limesurvey-mariadb/scripts/respaldo_contrato.py:123-159` (`cifrar_con_age` y `descifrar_con_age`). La variante de este kit no lo trae, así que va en `scripts/common.py` sin tocar el contrato compartido.
- `scripts/respaldo_contrato.py:85-92` define el receptor (`AGE_RECIPIENT` o `SOPS_AGE_RECIPIENT`). `:123-127` cifra el `.env` con `age -r … -o env.age`.

**2. Los guardas abortaban con la base en marcha.** `scripts/backup.py:29-32` abortaba si corría cualquier servicio que no fuera `app` (`scripts/common.py:18`). `scripts/restore.py:36-38` daba 5 con `pg` arriba.

**3. `dc()` no fijaba el `.env` ni la receta desplegada.** `scripts/common.py:21-23` no pasaba `--env-file` y usaba `compose.yaml` en vez de `deploy/compose.yaml`.

**4. La plantilla de despliegue no declaraba todas las variables.** `deploy/.env.example:1-4` tenía 4 de las 9 variables que interpola `compose.yaml`.

**5. No había ensayo real.** Todo pasaba por stubs (`tests/stubs/docker`). `catalogo.yaml:31-34` afirmaba un ensayo que nunca corrió.

**6. Huecos de la restauración real.** El filtro del TOC (`scripts/common.py:50-56`) no quitaba `EXTENSION uuid-ossp`. La app exige TLS con `certs/ca.crt` (`ops/config.cjs:20-21`).

**7. Documentación con dos recetas y un flag inexistente** (`--accept-restored-content` en `docs/RESPALDOS.md:8`).

**8. gitleaks.** La CI fija la versión 8.18.4 y corre `gitleaks detect --source . --no-banner --redact` (`.github/workflows/ci.yml:153`).

**9. El digest de HedgeDoc había desaparecido del registro.** `sha256:cd66986a…` devolvía 404. El vigente es `sha256:1df4cbc9…` (verificado el 2026-12-08).

**10. `dbtools` no seguía a `DB_NAME`, `DB_USER` ni `DB_SSLMODE`** (`compose.yaml:44-56`).

**11. (Ronda 3) Evidencia incompleta.** `verificacion.txt` no tiene ningún bloque `tarea=3 rojo=1`. Los bloques de la Tarea 3 (`verificacion.txt:103-150`) son todos `rojo=0`. Tampoco hay ningún bloque `tarea=4` con `shellcheck` ni con el render de `deploy/compose.yaml` + `tests/ensayo.compose.yaml`. El único bloque de la Tarea 4 es el ensayo (`verificacion.txt:631-735`). El paso equivalente de la CI está en `.github/workflows/ci.yml:90-103`: usa el `.env.example` de la raíz con marcadores, `COMPOSE_PROJECT_NAME=receta` y `ENSAYO_CERTS=$PWD/certs`.

## Patrones de diseño (Refactoring Guru)

**No.** Es un retrofit de seguridad con helpers en `scripts/common.py`, alineación de configuración y una prueba de integración, que sigue el patrón ya existente del ecosistema (`hefesto-encuestas-limesurvey-mariadb/scripts/respaldo_contrato.py:123-159`). No hay variantes ni acoplamiento que justifiquen un patrón. En esta ronda solo se registra evidencia.

---

## Tarea 1: El dump y los adjuntos viajan cifrados con age, y las guardas toleran la base en marcha — CUMPLIDA (`d5660b0`, corrección `36742db`)

**Archivos:** `scripts/common.py` · `scripts/backup.py` · `scripts/restore.py` · `scripts/check_backup.py` · `tests/stubs/age` (nuevo, ejecutable) · `tests/ayudante.bash` · `tests/backup_restore.bats` · `docs/RESPALDOS.md`.

**Contrato de códigos (sin cambios):** `0` íntegro · `1` uso · `2` integridad/manifiesto · `3` falta `--confirmar` · `4` material sensible en claro · `5` insumo externo ausente o destino no vacío.

### 1.1 `scripts/common.py`

```python
sys.path.insert(0, str(Path(__file__).resolve().parent))
from respaldo_contrato import RespaldoError  # noqa: E402

SERVICES = ['app']
SERVICIOS_PERMITIDOS = ('app', 'pg')
ARTEFACTOS_EN_CLARO_PROHIBIDOS = ('public.dump', 'files.tar.gz')
ARTEFACTOS_CIFRADOS_OBLIGATORIOS = ('public.dump.age', 'files.tar.gz.age')


def cifrar_con_age(productor, destino, receptor: str) -> None:
    """Cifra con age la salida de un productor; el plano nunca toca el disco."""
    if shutil.which('age') is None:
        raise RespaldoError('age no esta disponible y hay receptor configurado: '
                            'no hay modo degradado en claro', 5)
    destino = Path(destino)
    proceso = None
    try:
        with destino.open('wb') as salida:
            proceso = subprocess.Popen(['age', '-r', receptor],
                                       stdin=subprocess.PIPE, stdout=salida)
            try:
                productor(proceso.stdin)
            except Exception as exc:
                raise RespaldoError('El productor del artefacto sensible fallo: '
                                    + str(exc), 5) from exc
            finally:
                try:
                    proceso.stdin.close()
                except OSError:
                    pass
            if proceso.wait() != 0:
                raise RespaldoError('age no pudo cifrar el artefacto sensible', 5)
        if destino.stat().st_size == 0:
            raise RespaldoError('El artefacto cifrado quedo vacio: no se guarda', 5)
    except BaseException:
        if proceso is not None and proceso.poll() is None:
            proceso.kill()
            proceso.wait()
        destino.unlink(missing_ok=True)
        raise


def descifrar_con_age(origen, destino, identidad: str | None = None) -> None:
    if shutil.which('age') is None:
        raise RespaldoError('age no esta disponible: no se puede restaurar el '
                            'artefacto cifrado', 5)
    identidad = identidad or os.environ.get('AGE_IDENTITY_FILE', '').strip()
    if not identidad:
        raise RespaldoError('Falta la clave privada age del receptor '
                            '(AGE_IDENTITY_FILE): es un insumo externo y no se '
                            'genera aqui', 5)
    with open(origen, 'rb') as origen_flujo, open(destino, 'wb') as destino_flujo:
        proc = subprocess.run(['age', '-d', '-i', identidad],
                              stdin=origen_flujo, stdout=destino_flujo)
    if proc.returncode != 0:
        raise RespaldoError('age no pudo descifrar el artefacto cifrado', 5)


def verificar_artefactos_en_claro(destino) -> None:
    destino = Path(destino)
    for nombre in ARTEFACTOS_EN_CLARO_PROHIBIDOS:
        if (destino / nombre).exists():
            raise RespaldoError('El respaldo contiene material sensible en claro: '
                                + nombre, 4)


def exigir_artefactos_cifrados(destino) -> None:
    destino = Path(destino)
    for nombre in ARTEFACTOS_CIFRADOS_OBLIGATORIOS:
        if not (destino / nombre).is_file():
            raise RespaldoError('Falta el artefacto cifrado: ' + nombre, 2)


_EXTENSION = re.compile(
    r'^\d+;\s+\d+\s+\d+\s+(?:EXTENSION\s+-\s+\S+|COMMENT\s+-\s+EXTENSION\s+\S+)(?:\s|$)')


def entradas_restaurables(toc):
    return [s for s in toc.splitlines()
            if not _ESQUEMA_PUBLIC.match(s) and not _EXTENSION.match(s)]
```

### 1.2 `scripts/backup.py`
- Exige el receptor dentro del `try:`; sin él lanza `RespaldoError(…, 5)`.
- Usa `cifrar_con_age` para `public.dump.age` (`pg_dump` en `dbtools`) y para `files.tar.gz.age` (`tar` en `filetools`).
- Borra `safe_tar` del respaldo.
- Guarda: `if any(n not in SERVICIOS_PERMITIDOS for n in running)`.
- Manifiesto con `artefactos_cifrados` y `receptor_age`.

### 1.3 `scripts/restore.py` — orden
1. `opciones_restore`.
2. `verificar_artefactos_en_claro` ⇒ 4.
3. `ejecutar_check` ⇒ 2/4.
4. `exigir_artefactos_cifrados` ⇒ 2.
5. `--dry-run` ⇒ 0.
6. Guarda de destino con `SERVICIOS_PERMITIDOS` ⇒ 5.
7. Comprueba config idéntica, `.env`, `public` vacío y volumen vacío.
8. Descifra en `TemporaryDirectory`, aplica `safe_tar` al tar plano, lista el TOC filtrado con `entradas_restaurables` y ejecuta `pg_restore --exit-on-error --single-transaction --no-owner --no-acl --use-list=…`. La base de destino sale de `${PGDATABASE}` del servicio `dbtools` (corrección `36742db`), no de una base fija.
9. Informe y auditoría.

### 1.4 `scripts/check_backup.py`
```python
    verificar_artefactos_en_claro(sys.argv[1])
    ejecutar_check(sys.argv[1], SOFTWARE, VERSION, DATABASE)
    exigir_artefactos_cifrados(sys.argv[1])
```

### 1.5 `tests/stubs/age`
Stub con `-r`, `-i`, `-o` y `-d`, en formato `AGE-STUB-1` + base64. Fuera de la suite (`HEFESTO_KIT_TEST` distinto de 1) sale con 97. Si existe `HEFESTO_AGE_STUB_LOG`, registra `<modo> <salida>`. El texto literal está versionado en `d5660b0`.

### 1.6 `tests/ayudante.bash`
`preparar_edad` exporta `AGE_RECIPIENT="receptor-de-prueba-no-es-una-llave"` y `AGE_IDENTITY_FILE="$BATS_TEST_TMPDIR/age/clave.txt"` (modo 600). Se llama al final de `preparar_datos`.

### 1.7 `tests/backup_restore.bats`
Los tests 12 a 26 y el 27 están versionados con este texto exacto:
- 12: "restore omite el esquema public, su comentario y las extensiones: el usuario de la app no es su dueno".
- 13 a 26: "el dump y los adjuntos viajan cifrados y no queda copia en claro" … "restore aborta si la app esta en marcha en el destino".
- 27: "la restauracion no fija la base: el destino es la base configurada (DB_NAME)", de la corrección de la revisión 2.

### 1.8 `docs/RESPALDOS.md`
- Flag `--confirmar CONFIRMAR_RESTAURACION`.
- Artefactos `.age`.
- Código 5 sin receptor.
- Exige `AGE_IDENTITY_FILE`.
- Código 4 ante material en claro.
- `uuid-ossp` en el destino.
- Deuda del contrato compartido.

### 1.9 Verificación (ya registrada: `verificacion.txt:587-617` y anteriores)
```
bats tests/backup_restore.bats
python3 -m py_compile scripts/*.py
git diff d22153c -- scripts/respaldo_contrato.py
```
Resultado: verde en todos los tests de `backup_restore.bats`, `py_compile` con código 0 y diff vacío.

**Criterios de aceptación (cumplidos):**
1. El respaldo solo contiene `.age`.
2. Sin receptor: código 5, `status: failed` y ningún artefacto.
3. `check_backup` y `restore.py` dan 4 ante material en claro.
4. Sin `AGE_IDENTITY_FILE`: código 5 sin escribir.
5. Con la base en marcha: 0. Con la app en marcha, la restauración da 5.
6. `scripts/respaldo_contrato.py` sin cambios.

**No se rehace nada en esta ronda.**

---

## Tarea 2: Digest vigente, `dbtools` parametrizado y plantilla completa — CUMPLIDA (`5f06f0b`)

**Archivos:** `compose.yaml` · `deploy/.env.example` · `.env.example` · `FUENTES.md` · `tests/plantilla_entorno.bats` · `.github/workflows/ci.yml`.

- `compose.yaml:3` → `quay.io/hedgedoc/hedgedoc:1.12.0@sha256:1df4cbc99611ccc9761fd46b08b91e4fc787e9adc5b3f190d1b897a29b825452`.
- `dbtools`: `PGDATABASE: ${DB_NAME:-postgres}`, `PGUSER: ${DB_USER:-hedgedoc_app}` y `PGSSLMODE: ${DB_SSLMODE:-verify-full}`.
- `deploy/.env.example` declara las 9 variables sin valores. `.env.example` declara las 9.
- Tests 1 a 3 de `tests/plantilla_entorno.bats` (texto versionado en `5f06f0b`).
- CI: el render de deploy usa `deploy/.env.example` con marcadores (`ci.yml:73-88`).

**Verificación (ya registrada: `verificacion.txt` bloque `tarea=2 rojo=1 exit=1` y bloque `tarea=2 rojo=0 exit=0` con `render deploy OK`).**

**Criterios (cumplidos):**
1. Las 9 variables están en las dos plantillas.
2. `deploy/.env.example` no lleva valores.
3. El render es válido.

**No se rehace nada.**

---

## Tarea 3: Una sola receta de compose y `COMPOSE_PROJECT_NAME` explícito — CÓDIGO CUMPLIDO (`e72f380`), FALTA LA EVIDENCIA ROJA

**Archivos (ya modificados, no se tocan):**
- `scripts/common.py`: `dc()` con `--project-directory ROOT -f ROOT/deploy/compose.yaml` y `--env-file ROOT/.env` si existe. `CONFIG` incluye `deploy/compose.yaml` y `compose.yaml`.
- `scripts/health-check.sh`.
- `scripts/coolify-check.sh`.
- `tests/stubs/docker`: registra `$*` en `$STUB_ARGS_LOG`.
- `tests/ayudante.bash`: copia `deploy/` y pone `COMPOSE_PROJECT_NAME=prueba`.
- `tests/backup_restore.bats` (+1 test).
- `tests/plantilla_entorno.bats` (+1 test).
- `.env.example`, `deploy/.env.example`, `deploy/README.md`, `docs/INSTALACION.md`, `README.md`.

**Los dos tests de la tarea (versionados en HEAD, texto literal):**

```bash
@test "los scripts de respaldo usan la receta de despliegue deploy/compose.yaml" {
  export STUB_ARGS_LOG="$BATS_TEST_TMPDIR/docker-args.log"
  : > "$STUB_ARGS_LOG"
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  run grep -F "$KIT/deploy/compose.yaml" "$STUB_ARGS_LOG"
  [ "$status" -eq 0 ]
  ! grep -F "$KIT/compose.yaml" "$STUB_ARGS_LOG"
}
```

```bash
@test "las dos plantillas declaran COMPOSE_PROJECT_NAME" {
  run grep -qE '^COMPOSE_PROJECT_NAME=' "$RAIZ/.env.example"
  [ "$status" -eq 0 ]
  run grep -qE '^COMPOSE_PROJECT_NAME=' "$RAIZ/deploy/.env.example"
  [ "$status" -eq 0 ]
}
```

### Verificación verde (ya registrada: `verificacion.txt:103-150`)
`bats tests/backup_restore.bats tests/plantilla_entorno.bats` → `1..31`, todos `ok`. `bash scripts/coolify-check.sh` → `=== coolify-check: OK ===`.

### 3.R Evidencia roja retroactiva — HACER EN ESTA RONDA (ítem 1 de la revisión 3, [REPETIDO])

**Idea:** se demuestra que los dos tests de HEAD **fallan contra el código de `5f06f0b`**, el commit inmediatamente anterior a la Tarea 3. Esa secuencia está verificada en `.git/worktrees/…/logs/HEAD:4-5`: `5f06f0b` = Tarea 2 y `e72f380` = Tarea 3. El código viejo se extrae con `git archive` a un temporal. Los `.bats` de HEAD se copian encima. `verificar.sh` se llama **desde la raíz del worktree principal**.

**Reglas que no se pueden romper:**
- **NO** hagas `cd` a ningún otro directorio antes de llamar a `verificar.sh`. El `cd` va **dentro** del comando entre comillas simples.
- **NO** uses `git worktree add`, `git checkout`, `git stash` ni `git reset`.
- **NO** edites `verificacion.txt` a mano: es de solo anexar.
- **NO** modifiques ningún fichero del repo en este paso.

**Paso 1 — sitúate en la raíz y define `S`:**
```bash
cd /home/cesar/ai-worktrees/hefesto-actas-hedgedoc-supabase-integracion-8dic
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
git rev-parse --show-toplevel
```
Salida esperada de la última línea, exacta: `/home/cesar/ai-worktrees/hefesto-actas-hedgedoc-supabase-integracion-8dic`. Si sale otra cosa, para y reporta.

**Paso 2 — confirma que `5f06f0b` existe y es la Tarea 2:**
```bash
git log -1 --format='%h %s' 5f06f0b
```
Salida esperada: `5f06f0b Arregla la receta de despliegue: digest vigente, dbtools parametrizado y plantilla completa`.

**Paso 3 — rojo del test de la receta (copia y pega tal cual, en una sola línea):**
```bash
bash "$S/verificar.sh" hedgedoc-kit 3 --rojo 'set -u; R="$(mktemp -d)"; trap "rm -rf \"$R\"" EXIT; git archive 5f06f0b | tar -x -C "$R" || { echo "PREPARACION FALLIDA: git archive"; exit 99; }; cp tests/backup_restore.bats "$R/tests/backup_restore.bats" || { echo "PREPARACION FALLIDA: cp"; exit 99; }; cd "$R" && bats tests/backup_restore.bats -f "usan la receta de despliegue"'
```

**Paso 4 — rojo del test de las plantillas (copia y pega tal cual, en una sola línea):**
```bash
bash "$S/verificar.sh" hedgedoc-kit 3 --rojo 'set -u; R="$(mktemp -d)"; trap "rm -rf \"$R\"" EXIT; git archive 5f06f0b | tar -x -C "$R" || { echo "PREPARACION FALLIDA: git archive"; exit 99; }; cp tests/plantilla_entorno.bats "$R/tests/plantilla_entorno.bats" || { echo "PREPARACION FALLIDA: cp"; exit 99; }; cd "$R" && bats tests/plantilla_entorno.bats -f "declaran COMPOSE_PROJECT_NAME"'
```

**Salida esperada de cada uno.** `verificar.sh` termina con código 0 porque el comando falló, que es lo que se pide con `--rojo`. En pantalla y en `verificacion.txt` queda:
- Paso 3: `1..1` y `not ok 1 los scripts de respaldo usan la receta de despliegue deploy/compose.yaml`, seguido de `### VERIFICAR fin tarea=3 rojo=1 exit=1`.
- Paso 4: `1..1` y `not ok 1 las dos plantillas declaran COMPOSE_PROJECT_NAME`, seguido de `### VERIFICAR fin tarea=3 rojo=1 exit=1`.

**Qué hacer si no sale eso:**
- La salida contiene `PREPARACION FALLIDA` (exit=99): el rojo **no vale**. Repórtalo con la línea de error y no sigas con ese paso.
- Sale `1..0` (el filtro no encontró el test): revisa con `grep -n '@test' tests/backup_restore.bats tests/plantilla_entorno.bats` que el nombre coincide y repite con el texto exacto del nombre.
- `verificar.sh` sale con 1 (el test **pasó** contra `5f06f0b`): no lo maquilles. Repórtalo, porque significa que el test no detecta la regresión.
- `verificar.sh` sale con 65 (bloque abierto): para y reporta. No edites `verificacion.txt`.

**Paso 5 — comprobación de la evidencia (no pasa por `verificar.sh`, es solo lectura):**
```bash
grep -c '^### VERIFICAR fin tarea=3 rojo=1 exit=1$' .superpowers/minimax/hedgedoc-kit/verificacion.txt
git status --porcelain -- scripts tests deploy compose.yaml .env.example README.md docs
```
Salida esperada:
- Primera línea: `2`.
- Segunda orden: **vacía** (no se tocó ningún fichero del repo).

**Criterios de aceptación (sin cambios respecto del plan sellado):**
1. `dc()` invoca `-f <raíz>/deploy/compose.yaml` y `--env-file <raíz>/.env`.
2. `CONFIG` incluye `deploy/compose.yaml` y `compose.yaml`.
3. `COMPOSE_PROJECT_NAME` está declarado y documentado.
4. Los binds resuelven contra la raíz.
5. `coolify-check.sh` en verde.
6. **Nuevo en la forma, no en el fondo:** `verificacion.txt` contiene dos bloques `tarea=3 rojo=1` con `exit=1`, uno por cada test nuevo, ejecutados contra `5f06f0b`.

**Commit:** ninguno. Este paso no cambia ficheros versionados.

---

## Tarea 4: Ensayo real del ciclo de respaldo y restauración (Postgres 17 + TLS) — ENSAYO CUMPLIDO (`f9f2482`, corrección `4901766`), FALTAN DOS VERIFICACIONES EXTRA

**Archivos (ya versionados):**
- `tests/ensayo_restauracion.sh`.
- `tests/ensayo.compose.yaml`.
- `tests/ensayo_script.bats`: 4 tests de la revisión 2.
- `sql/01-admin.sql`: `CREATE EXTENSION IF NOT EXISTS "uuid-ossp";`.
- `docs/RESPALDOS.md`, `README.md`.
- `.github/workflows/ci.yml`: paso «El compose del ensayo renderiza», `:90-103`.

**Contenido del ensayo (ya implementado y verificado):**
1. Requisitos del host; si faltan, sale con 3.
2. `mktemp -d` propio, sin argumentos.
3. CA y certificado propios.
4. `.env` del ensayo con modo 600, nunca impreso.
5. `age-keygen` real.
6. Render combinado.
7. `pg` sano.
8. Rol `hedgedoc_app` que no es dueño de `public`.
9. App sana.
10. `pg_stat_ssl`.
11. Tabla `acta_ensayo` con `creado` y adjunto en `<uuid>/<uuid>/acta.txt`.
12. Respaldo + `check_backup`.
13. DROP y vaciado.
14. Restauración.
15. `restored_rows=1` y `restored_attachment=ok`.
16. `app_sana_despues=ok`.
17. `down -v`, comprobación de que no quedan contenedores ni volúmenes, y `ENSAYO OK`.

**Verificación ya registrada:** `verificacion.txt:631-735`. `bash tests/ensayo_restauracion.sh` → exit 0, con `restored_rows=1`, `restored_attachment=ok`, `app_sana_despues=ok` y `ENSAYO OK`. Además, `bats tests/ensayo_script.bats` está en verde (`:618-624`).

### 4.X Verificaciones extra — HACER EN ESTA RONDA (ítem 2 de la revisión 3)

Mismas reglas que en 3.R: invocar desde la raíz del worktree principal, con `S` definido como en el paso 1 de 3.R.

**Paso 1 — shellcheck disponible.**
```bash
command -v shellcheck && shellcheck --version | head -2
```
Si no hay binario, descárgalo a un temporal **fuera del repo** y usa esa ruta en el paso 2 (en lugar de `shellcheck`, `"$SC"`):
```bash
D="$(mktemp -d)"; curl -fsSL -o "$D/sc.tar.xz" https://github.com/koalaman/shellcheck/releases/download/v0.10.0/shellcheck-v0.10.0.linux.x86_64.tar.xz && tar -xJf "$D/sc.tar.xz" -C "$D" && SC="$D/shellcheck-v0.10.0/shellcheck" && "$SC" --version
```
Si en el paso 2 usas `"$SC"`, escribe la ruta absoluta expandida dentro del comando entre comillas simples, porque `bash -c` no hereda la variable si no la exportas. Alternativa válida: `export SC` antes del paso 2 y usa `"$SC"` dentro.

**Paso 2 — shellcheck del ensayo (una línea):**
```bash
bash "$S/verificar.sh" hedgedoc-kit 4 'shellcheck -S warning -x tests/ensayo_restauracion.sh && echo "shellcheck ensayo: OK"'
```
Esperado: salida `shellcheck ensayo: OK`, bloque con `### VERIFICAR fin tarea=4 rojo=0 exit=0` y `verificar.sh` con código 0.

**Paso 3 — solo si el paso 2 da avisos (exit≠0):**
1. Corrige **cada** aviso en `tests/ensayo_restauracion.sh`, con el cambio mínimo que indique el código SCxxxx. No cambies la lógica del ensayo ni los comandos de Docker.
2. `bash "$S/verificar.sh" hedgedoc-kit 4 'bats tests/ensayo_script.bats'` → `1..4`, todos `ok`, exit=0.
3. Repite el paso 2 hasta exit=0.
4. `bash "$S/verificar.sh" hedgedoc-kit 4 'bash tests/ensayo_restauracion.sh'` → exit=0, con `ENSAYO OK`. Es obligatorio, porque se tocó el script del ensayo.
5. Commit: `git commit --only -- tests/ensayo_restauracion.sh -m "Deja el ensayo sin avisos de shellcheck"`.

Si el paso 2 dio exit=0 a la primera, **sáltate el paso 3 entero**.

**Paso 4 — render del overlay con la misma plantilla que la CI (`ci.yml:97-103`), una línea:**
```bash
bash "$S/verificar.sh" hedgedoc-kit 4 'set -euo pipefail; TMP_ENV="$(mktemp)"; trap "rm -f \"$TMP_ENV\"" EXIT; sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*\$/\1__PLACEHOLDER__/" .env.example > "$TMP_ENV"; sed -i "s/^COMPOSE_PROJECT_NAME=.*/COMPOSE_PROJECT_NAME=receta/" "$TMP_ENV"; echo "ENSAYO_CERTS=$PWD/certs" >> "$TMP_ENV"; docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml -f tests/ensayo.compose.yaml config --quiet && echo "render overlay: OK"'
```
Esperado: `render overlay: OK` y `### VERIFICAR fin tarea=4 rojo=0 exit=0`. `docker compose config` solo renderiza (no crea contenedores) y está dentro de `## Docker permitido`. Si falla, **no** cambies `tests/ensayo.compose.yaml` ni `.env.example`: reporta la salida.

**Paso 5 — comprobación (solo lectura):**
```bash
grep -c '^### VERIFICAR inicio tarea=4 rojo=0 cmd=shellcheck -S warning -x tests/ensayo_restauracion.sh' .superpowers/minimax/hedgedoc-kit/verificacion.txt
grep -c 'tests/ensayo.compose.yaml config --quiet' .superpowers/minimax/hedgedoc-kit/verificacion.txt
```
Esperado: las dos ≥ 1, y el último bloque de cada uno con `exit=0`.

**Criterios de aceptación (sin cambios):**
1. Postgres 17 con TLS.
2. `hedgedoc_app` no es dueño de `public`.
3. App sana antes y después.
4. `check_backup` sin material en claro.
5. `restored_rows=1` y el adjunto recuperado.
6. No quedan contenedores ni volúmenes.
7. Nada fuera del temporal y del proyecto del ensayo.
8. `shellcheck -S warning -x tests/ensayo_restauracion.sh` sin avisos y render del overlay con código 0, **ambos registrados** en `verificacion.txt`.

---

## Tarea 5: Catálogo con el estado real, contrato cifrado y escáner de secretos — CUMPLIDA (`bc646ae`)

**Archivos:** `catalogo.yaml` · `deploy/README.md`.

- `despliegue.verificado`: estado observado por GET a la API de Coolify con su fecha real: 0 aplicaciones; proyecto hefesto (id 2) con 1 servicio, supabase (`running:healthy`). El token se leyó sin imprimirse.
- Bloque `respaldo` con `receptor`, `descifrado`, `artefactos`, `destino` (uuid-ossp), `ensayo: bash tests/ensayo_restauracion.sh` y `prueba` con la fecha real del ensayo.
- `secretos` con el resultado real de `gitleaks detect --source . --no-banner --redact` (8.18.4).

**Verificación (ya registrada):** `gitleaks …` → `no leaks found`; `python3 -c "import yaml;…;print('catalogo OK')"` → `catalogo OK`; `bats tests/` → `1..36`, todos `ok` (`verificacion.txt:736-774`).

**No se rehace nada.**

---

## Verificación final de la ronda (después de 3.R y 4.X)

```bash
bash "$S/verificar.sh" hedgedoc-kit final 'bats tests/'
```
Esperado: `1..36`, todos `ok`, exit=0. Si en 4.X se corrigió `tests/ensayo_restauracion.sh`, el total sigue siendo 36.

Después, `git status --porcelain` → vacío, o solo `.superpowers/…` si la skill no lo versiona. No hagas push.

## Cambios al plan

1. **Rojo de la Tarea 1: 11 fallos, no 13.** El stub de `age` ya existía cuando se tomó el rojo, así que 2 tests pasaban de antemano. El revisor lo aceptó en la ronda 3. El criterio de aceptación no cambia, solo el recuento esperado del rojo.
2. **Verde de la Tarea 3: 31 tests, no 28.** El plan sumó mal: `backup_restore.bats` tenía 26 + 1 y `plantilla_entorno.bats` tenía 3 + 1. Tras la corrección de la revisión 2 (test de `DB_NAME`), `backup_restore.bats` tiene 28 y la suite completa tiene 36 (con `tests/ensayo_script.bats`).
3. **Rojo de la Tarea 3, retroactivo:** como el código ya está commiteado, el rojo se toma contra `5f06f0b` con `git archive` y los `.bats` de HEAD, en dos bloques `--rojo` de un test cada uno. Se usa `git archive` en lugar de un worktree para no tocar el estado compartido de git y para que `verificar.sh` escriba siempre en el `verificacion.txt` del worktree principal. El fondo del criterio («los tests nuevos fallan sin el cambio») no cambia.
4. **Fecha del catálogo (Tarea 5):** el criterio decía «estado del 2026-12-08». Se registra la fecha real de la observación y del ensayo (2026-12-10). Poner 2026-12-08 sería afirmar un ensayo en un día en que no ocurrió, lo que contradice «no se inventa». El revisor retiró ese ítem en la ronda 3.
5. **`scripts/coolify-check.sh`:** además de `COMPOSE_FILES`, se admiten los cambios en `:21,55-56,74,85,174`. Con solo `deploy/compose.yaml` (que contiene únicamente `include:`), el criterio (5) de la Tarea 3 era imposible. El revisor retiró el ítem en la ronda 3.
6. **Overlay del ensayo:** `tests/ensayo.compose.yaml` toma la ruta de certificados de `ENSAYO_CERTS`, no de `./certs`, porque el ensayo genera los certificados en su temporal. Por eso el render de la CI y el de 4.X añaden `ENSAYO_CERTS=$PWD/certs` y `COMPOSE_PROJECT_NAME=receta`.
7. **Correcciones de la revisión 2 incorporadas al plan:** `restore.py` restaura en `${PGDATABASE}` (sigue a `DB_NAME`), con su test 27. El ensayo no acepta argumentos y solo borra su `mktemp -d`. No hay `docker network`/`docker volume rm`. Hay comprobación de `ps -aq` al cerrar. Se añadió `tests/ensayo_script.bats` (4 tests). El preflight de `deploy/README.md` usa el `.env.example` de la raíz.

## Docker permitido

**Alcance exacto, únicamente esto:**
- Contenedores efímeros del proyecto `ensayo-actas-<pid>`: `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24` (`pg`, `dbtools`, `filetools`) y `quay.io/hedgedoc/hedgedoc:1.12.0@sha256:1df4cbc99611ccc9761fd46b08b91e4fc787e9adc5b3f190d1b897a29b825452` (`app`). Solo hace falta si en 4.X paso 3 se vuelve a correr el ensayo.
- Volúmenes del proyecto del ensayo (`uploads`).
- Comandos permitidos:
  - `docker compose up/down/ps/run/exec/stop/start/logs` del proyecto del ensayo.
  - `docker image pull` de esas dos imágenes.
  - `docker inspect` de los contenedores del ensayo.
  - `docker volume ls` (solo lectura).
  - `docker compose config` de `compose.yaml`, `deploy/compose.yaml` y `deploy/compose.yaml` + `tests/ensayo.compose.yaml`.
- Prohibido:
  - Tocar contenedores, volúmenes, redes o imágenes de otros proyectos.
  - `docker system prune`, `docker.sock`, `privileged`, `network_mode: host` o publicar puertos.
  - Tocar el demonio.
  - `down -v` de un proyecto ajeno.
- Limpieza obligatoria del proyecto del ensayo, incluso ante fallo (ya implementada en el script).
- Host: si faltan `age`, `age-keygen`, `openssl` o Compose v2, el ensayo sale con 3.

## Fuera de alcance

- Cualquier cambio de código, tests, documentación o configuración en esta ronda, salvo la corrección de avisos de shellcheck en `tests/ensayo_restauracion.sh` (4.X paso 3).
- Editar `verificacion.txt` a mano, borrar bloques o reordenarlos.
- `git worktree`, `git checkout`, `git stash`, `git reset`, `git rebase` y `commit --amend`.
- `scripts/respaldo_contrato.py` y `docs/CONTRATO-RESPALDO.md` (contrato compartido).
- `compose.yaml`, `compose.bootstrap.yaml`, `tests/ensayo.compose.yaml`, `.env.example` y `deploy/.env.example`.
- La imagen o la configuración interna de HedgeDoc.
- Coolify: no desplegar, no crear la aplicación, no tocar `supabase`, nada que no sea GET.
- Push, PR, merge, tags o publicación.
- Reescribir el historial de git.
- Migrar o borrar respaldos antiguos.
- `scripts/configure.py`, `sql/02-preflight.sql`, `.gitleaks.toml`, `.gitignore` y `.githooks/strix-guard.sha256`.

**Tamaño de diff estimado en esta ronda:** 0 B de código (solo evidencia anexada), o unas pocas líneas de `tests/ensayo_restauracion.sh` si shellcheck da avisos.

PLAN_LISTO
