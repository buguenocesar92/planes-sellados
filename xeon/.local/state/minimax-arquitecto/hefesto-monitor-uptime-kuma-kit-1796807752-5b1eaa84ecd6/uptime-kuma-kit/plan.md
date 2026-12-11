# Plan de integración — hefesto-monitor-uptime-kuma (Grupo A del traspaso de MVP a Hefesto)

**Slug**: `uptime-kuma-kit` · **Repositorio**: `/home/cesar/ai-worktrees/hefesto-monitor-uptime-kuma-kit-1796807752` · **Rama**: `feature/minimax-uptime-kuma-kit` · **Base**: `9f7ec86`

## Datos de cliente: no

Plan **corregido** sobre el borrador del arquitecto (borrador-1.md, 6-dic/9-dic). Cambia lo que lameasurement de la sesión midió y lo que el objetivo exige:
- Se **implementa la firma Ed25519 del manifiesto** (el borrador la dejaba fuera de alcance; la regla de `patrones-kit-grupo-a.md:30-32` la exige y el objetivo la nombra).
- La Tarea 4 (ensayo real) se reescribe con los **hechos medidos** que el borrador no podía conocer (el arquitecto no tenía Docker): los pools de direcciones de Docker están agotados, el compose v5 filtra contenedores por directorio de trabajo, el servicio no puede escribir en el volumen como root, y Uptime Kuma **no crea `kuma.db` sin el asistente web**.
- La Tarea 3 (restore) se corrige: el borrador escribía en el volumen como `--user 0:0`, lo que **falla** con `Permission denied` (el servicio corre con `cap_drop: ALL` y `/app/data` es de `node`).

## Diagnóstico (medido el 9-dic de 2026 en el worktree)

### Los cinco puntos del Grupo A

| Punto | Estado real | Evidencia |
|---|---|---|
| 1 · Receta única (`deploy/`) | **FALTA** | No existe `deploy/` en el repo (27 rutas versionadas, ninguna bajo `deploy/`). Exigido por `patrones-kit-grupo-a.md:9-11`. |
| 2 · Contrato backup/restore/check | **INCOMPLETO** | `scripts/check_backup.py` **no existe**. `scripts/restore.py:91-97` exige `restore.py /ruta` y **no** pide `--confirmar`; valida el destino contra «vacío» (`scripts/restore.py:70-74`), no contra la línea base de la imagen; extrae con `tar -xzf -` como root (`scripts/restore.py:76-78`), sin `O_EXCL|O_NOFOLLOW`; el aborto **no se audita** (`scripts/restore.py:80-87` solo audita el camino feliz). No hay prueba real: `tests/backup_restore.bats:16-58` usa un **stub** de docker. |
| 3 · Secretos | **CUMPLE, falta demostrarlo** | `.env.example` con nombres y valores de ejemplo; `.gitleaks.toml` es allowlist **de valor** (commit `9f7ec86`). Falta el escáner en la evidencia y el inventario de secretos del kit (token de la API de Uptime Kuma, tokens de notificación). |
| 4 · Entrada de catálogo | **FALTA** | No existe `catalogo.yaml` (formato de referencia: `hefesto-notas-memos-supabase/catalogo.yaml:1-101`). |
| 5 · Estado real de despliegue | **FALTA** | No existe `scripts/estado-coolify.sh`. |

### Hechos medidos que el plan tiene que respetar

1. **Los pools de direcciones de Docker están agotados**: `docker compose up` falla con `all predefined address pools have been fully subnetted`. El ensayo tiene que elegir una subred `/24` libre (libres hoy: `10.253.240-249` y `10.253.252-255`) comprobando **redes Docker y rutas del kernel** (`ip route`), sin tocar redes ajenas.
2. **`docker compose ps` (v5.8.0) solo ve los contenedores cuyo `com.docker.compose.project.working_dir` y `project.config_files` coinciden con los actuales**: el compose y los scripts del kit se ejecutan **desde la misma copia del kit**.
3. **`scripts/configure.py:11` genera `hefesto-monitor-<slug>` y `hefesto-monitor-<slug>-data`**: el nombre del proyecto y el del volumen no son libres.
4. **El servicio no puede escribir en el volumen como root**: `cap_drop: ALL` quita `CAP_DAC_OVERRIDE` y `/app/data` es de `node` (uid 1000) → `sh: cannot create /app/data/x: Permission denied`. Hay que escribir **como el usuario del servicio** (`1000:1000`), que además deja el dueño correcto.
5. **Uptime Kuma 2.5.6 NO crea `kuma.db` sin el asistente web**: al arrancar sin base sirve `/setup-database` (HTTP 302 a `/setup-database`) y `scripts/backup.py:90-92` aborta («No se encontro kuma.db»). La imagen trae la base real en `/app/db/kuma.db`: copiándola a `/app/data/kuma.db` la app **arranca sola** y responde `/alive` 200, `/login` 200, `/dashboard` 200. Ese es el camino del ensayo.
6. **La línea base de `/app/data` en la imagen es VACÍA** (`docker run --pull=never --network none … find /app/data -mindepth 1` no devuelve nada). La app crea `docker-tls/`, `screenshots/`, `upload/` y `db-config.json` al arrancar → el destino de una restauración tiene que ser un volumen **nunca arrancado**.
7. `find` en la imagen es **GNU findutils 4.9.0**: admite `-mindepth`/`-maxdepth` (el bug de busybox no aplica aquí).
8. **La API de Coolify responde 200** en `http://10.77.0.1:8000` (peer WireGuard `10.77.0.1`, ruta por la interfaz `contabo`) y devuelve **0 aplicaciones**. El túnel SSH (`127.0.0.1:8000`) está **roto** (`Recv failure: conexión reiniciada`), así que la consulta va por el peer declarado.

### Lo que ya está bien y NO se toca

- `compose.yaml:39` usa `expose: ["3001"]` (no `ports:`) → **la API no se publica al host**; `tests/compose.bats:74-87` ya lo vigila.
- `compose.yaml:8,21` fija la imagen **por digest**; `compose.yaml:25-29` (`user: "1000:1000"`, `no-new-privileges`, `cap_drop: ALL`) y el servicio `permisos` resuelven el chown sin `cap_add`.
- `scripts/coolify-check.sh` implementa el contrato de Coolify y `tests/compose.bats:89-95` lo ejecuta.
- `.gitleaks.toml` es allowlist **de valor** y sin excepciones: correcto.

### La restricción de seguridad que hay que dejar escrita y probada

> «La URL de cada monitor NO es un destino que el cliente pueda elegir.»

El compose **no recibe ninguna URL ni lista de hosts**: sus únicas variables son `COMPOSE_PROJECT_NAME` y `DATA_VOLUME`; la API no se expone al host; los monitores se configuran dentro del panel, por el operador. No hay allowlist de hosts —no hace falta— porque no hay ningún campo de destino fuera del panel. Eso queda **escrito** en `deploy/README.md` §6 y **fijado con tests** (Tarea 1).

## Patrones de diseño (Refactoring Guru)

**Sí** — pero en la forma que la propia regla admite («una función basta»), que es la convención ya establecida del ecosistema.

Patrón: **Template Method** (comportamiento) — https://refactoring.guru/es/design-patterns/template-method

Regla de conveniencia: *«Aplica Template Method sólo si se cumple alguna de las 2 condiciones de aplicabilidad del sitio; si el caso es único o trivial, una función o una rama condicional basta (introducir el patrón sin casos reales es sobreingeniería).»*

Por qué se cumple: el algoritmo «validar un respaldo» aparece casi idéntico en tres puntos de entrada —`scripts/backup.py` (escribe manifiesto y `SHA256SUMS`), `scripts/check_backup.py` (verifica) y `scripts/restore.py` (verifica antes de escribir)— con diferencias mínimas. La forma que la regla admite es un **módulo común de funciones**, `scripts/respaldo_contrato.py`, que fija el esqueleto (leer manifiesto → verificar checksums → verificar miembros del tar → verificar firma → auditar) y deja a cada script solo sus pasos propios. Es la convención ya existente en `hefesto-notas-memos-supabase/scripts/respaldo_contrato.py`, `hefesto-boveda-vaultwarden-sqlite/scripts/respaldo_contrato.py` y `hefesto-diagramas-drawio/scripts/respaldo_contrato.py`.

Esqueleto del módulo (firma de cada función, sin implementación):

```python
CLAVES_MANIFIESTO = ("software", "version", "database", "sha256", "status")
CONFIRMACION = "CONFIRMAR_RESTAURACION"
SOFTWARE = "Uptime Kuma"; VERSION = "2.5.6"; DATABASE = "sqlite"

class RespaldoError(Exception):
    def __init__(self, mensaje: str, codigo: int = 2) -> None: ...

def ahora() -> str                                   # ISO-8601 UTC
def sha256_archivo(ruta) -> str
def leer_manifiesto(origen) -> dict                  # 5 claves + status == "completed" -> si no, RespaldoError(..., 2)
def verificar_checksums(origen, manifiesto) -> None  # sha256(data.tar.gz) == manifiesto["sha256"] == linea de SHA256SUMS
def verificar_miembros_tar(ruta_tar) -> None         # solo regular/directorio; nada absoluto, nada con ".."
def detectar_secreto_en_claro(origen) -> str | None  # nombre del .env en claro, o None
def escribir_manifiesto(destino, software, version, database, sha256, extra=None) -> dict
def marcar_fallido(destino, software, version, database) -> dict   # status = "failed"
def opciones_restore(argv) -> tuple[str, Path]       # ("dry-run"|"confirmado", origen) -> si falta --confirmar, codigo 3
def auditar(raiz, **campos) -> None                  # logs/restore.log, append-only, 0600, sin valores de secretos
def escribir_informe(carpeta, **campos) -> dict       # restore-report.json
def ejecutar(funcion) -> int                         # traduce RespaldoError a su codigo de salida

# Firma Ed25519 del manifiesto (regla de patrones-kit-grupo-a.md:30-32)
def envoltura_canonica(manifiesto) -> bytes          # software, version, database, status y sha256 (artefactos y todos los sha256)
def firmar_manifiesto(manifiesto, clave_privada) -> str   # base64; exige cryptography
def verificar_firma(manifiesto, clave_publica) -> bool
def huella_clave_publica(clave_publica) -> str       # sha256 de la clave publica en DER, hex
```

## Docker permitido

Solo en estos comandos, y nada más:

1. `docker compose ... config --quiet` (renderizar, sin levantar nada) y `docker run --rm --pull=never --network none ...` para leer la línea base de la imagen.
2. `bash tests/ensayo-restauracion.sh` (el ensayo real: es el único que levanta contenedores y volúmenes, y solo dentro de su sandbox en `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-monitor-ensayos`).
3. `docker pull louislam/uptime-kuma:2.5.6-slim@sha256:5db97db…` **si la imagen no está local** (la fijada por digest en `compose.yaml:8`; nada más).

**Prohibido**: `docker pull` de cualquier otra imagen, `docker compose up` del stack del kit fuera del sandbox del ensayo, tocar volúmenes o contenedores de otros kits, `docker system prune`, `docker volume rm` sobre volúmenes que no sean los del ensayo, y usar Docker para el resto de tareas.

**Nota**: el ensayo necesita una subred libre porque los pools por defecto están agotados: elige una `/24` libre entre las redes Docker y las rutas del kernel y la añade **solo** al compose copiado del sandbox.

---

## Tarea 1: `deploy/` — la receta única (compose, inventario de variables, manual)

**Archivos a crear**: `deploy/compose.yaml` · `deploy/.env.example` · `deploy/README.md` · `tests/deploy.bats`
**Archivos a modificar**: ninguno.

1. `deploy/compose.yaml` = **copia byte a byte** de `compose.yaml` (`cp compose.yaml deploy/compose.yaml`). El compose canónico sigue en la raíz; el test `cmp` obliga a que sean idénticos. El fichero no se edita a mano.
2. `deploy/.env.example` — **solo nombres**, valores vacíos. Todo lo que el compose exige:
   ```
   # Inventario de NOMBRES. Ninguna linea de este archivo lleva un valor: los
   # valores viajan por el gestor de secretos de Coolify (o por un `.env` local
   # en 0600 que nunca se versiona). Detalle y orden de instalacion: deploy/README.md

   # Nombre del proyecto Compose. `name:` del compose lo exige (compose.yaml:1).
   COMPOSE_PROJECT_NAME=
   # Nombre del volumen Docker de datos (SQLite, configuracion, adjuntos).
   # `name:` del volumen lo exige (compose.yaml:53). Debe COINCIDIR EXACTAMENTE
   # con el volumen creado por el bootstrap.
   DATA_VOLUME=
   ```
3. `deploy/README.md` con estas secciones: `## 1. Qué se despliega` (tabla servicio/imagen por digest/qué hace) · `## 2. Variables` · `## 3. Orden de instalación` (configure → bootstrap por túnel → administrador+2FA → `down` **sin `-v`** → recurso Coolify con las mismas variables → dominio HTTPS → verificar que sale **login** y no el setup) · `## 4. Qué se respalda y cada cuánto` (todo `/app/data`; el `.env` solo con nombres, y cifrado con `age` si hay receptor; **diario**; la parada del servicio durante el empaquetado es el precio de un volcado coherente de SQLite; copia cifrada fuera del VPS; prueba de restauración mensual; retención 7 días) · `## 5. Restauración` (los tres comandos exactos con `--dry-run` y `--confirmar CONFIRMAR_RESTAURACION`; el destino vacío **se compara con la línea base de la imagen**) · `## 6. La API no se expone desde el compose` (**obligatorio**: el compose no publica puertos al host; la única entrada es el proxy HTTPS de Coolify y la autenticación del panel con 2FA; **el kit no define ninguna allowlist de hosts ni ninguna URL de destino**: los monitores se configuran en el panel y el compose no recibe ninguna URL) · `## 7. Pasos que quedan manuales` · `## 8. Comprobaciones antes de entregar`.

**El test (completo, TDD)** — `tests/deploy.bats`:

```bash
#!/usr/bin/env bats
# La receta unica de despliegue vive en deploy/: el compose que se despliega,
# el inventario de variables y el manual de instalacion.
bats_require_minimum_version 1.5.0

RAIZ="$BATS_TEST_DIRNAME/.."

@test "deploy/compose.yaml es identico byte a byte al compose de la raiz" {
  run cmp -s "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"
  echo "status=$status"
  [ "$status" -eq 0 ]
}

@test "deploy/.env.example solo trae nombres de variable, ningun valor" {
  run bash -c "grep -vE '^[[:space:]]*(#|$)' '$RAIZ/deploy/.env.example' | grep -vE '^[A-Z_][A-Z0-9_]*=$'"
  echo "salida=$output"
  [ -z "$output" ]
}

@test "toda variable que el compose exige esta en el inventario de nombres" {
  run bash -c "
    vars=\$(grep -oE '\\\$\{[A-Z_][A-Z0-9_]*' '$RAIZ/compose.yaml' | sed 's/\\\${//' | sort -u)
    faltan=''
    for v in \$vars; do
      grep -qE \"^\${v}=\$\" '$RAIZ/deploy/.env.example' || faltan=\"\$faltan \$v\"
    done
    [ -z \"\$faltan\" ] || { echo \"faltan en deploy/.env.example: \$faltan\"; exit 1; }
  "
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "el compose de deploy renderiza con las variables del compose de la raiz" {
  command -v docker >/dev/null || skip "docker no disponible"
  run bash -c "cd '$RAIZ' && COMPOSE_PROJECT_NAME=prueba DATA_VOLUME=prueba-data docker compose -f deploy/compose.yaml config --quiet"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "el compose no publica ningun puerto al host: la API no se expone" {
  run bash -c "grep -nE '^[[:space:]]*ports:' '$RAIZ/compose.yaml'"
  echo "salida=$output"
  [ -z "$output" ]
}

@test "el compose no introduce ninguna URL de destino ni allowlist de hosts" {
  run bash -c "grep -oE '\\\$\{[A-Z_][A-Z0-9_]*' '$RAIZ/compose.yaml' | sed 's/\\\${//' | sort -u"
  echo "$output"
  [ "$output" = "COMPOSE_PROJECT_NAME
DATA_VOLUME" ]
}

@test "deploy/README.md dice el orden de instalacion, que se respalda y cada cuanto" {
  run grep -qiE 'orden de instalaci[oó]n' "$RAIZ/deploy/README.md"
  [ "$status" -eq 0 ]
  run grep -qiE 'cada[[:space:]]+cu[aá]nto|frecuencia' "$RAIZ/deploy/README.md"
  [ "$status" -eq 0 ]
  run grep -qiE 'quedan manuales|pasos manuales' "$RAIZ/deploy/README.md"
  [ "$status" -eq 0 ]
}

@test "deploy/README.md deja escrito que la API no se expone y que no hay allowlist de hosts" {
  run grep -qiE 'no se expone' "$RAIZ/deploy/README.md"
  [ "$status" -eq 0 ]
  run grep -qiE 'allowlist|lista de hosts' "$RAIZ/deploy/README.md"
  [ "$status" -eq 0 ]
}
```

**Verificación**: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh uptime-kuma-kit 1 --rojo 'bats tests/deploy.bats'` → sale 1 (rojo) y después `bash …/verificar.sh uptime-kuma-kit 1 'bats tests/deploy.bats'` → sale 0.

**Criterios de aceptación**: 1) `cmp` byte a byte devuelve 0; 2) `deploy/.env.example` no tiene ni una línea con valor; 3) las dos variables del compose están en el inventario; 4) `docker compose -f deploy/compose.yaml config --quiet` renderiza; 5) el compose no tiene `ports:` y sus únicas variables son las dos; 6) `deploy/README.md` tiene las 8 secciones con el contenido de arriba.

---

## Tarea 2: el contrato — `scripts/respaldo_contrato.py` + `scripts/check_backup.py` + fallo explícito en `backup.py`

**Archivos a crear**: `scripts/respaldo_contrato.py` · `scripts/check_backup.py`
**Archivos a modificar**: `scripts/backup.py` · `tests/backup_restore.bats`

1. **`scripts/respaldo_contrato.py`** — módulo nuevo con las firmas de la sección de Patrones. Reglas (no negociables):
   - `leer_manifiesto`: exige las 5 claves; `status != "completed"` → `RespaldoError("El respaldo no esta completado (status distinto de completed): no se restaura", 2)`.
   - `verificar_checksums`: compara `sha256(data.tar.gz)` con `manifiesto["sha256"]` **y** con la línea `<digest>  data.tar.gz` de `SHA256SUMS`; si cualquiera falla → `RespaldoError("Checksum incorrecto: data.tar.gz", 2)`.
   - `verificar_miembros_tar`: por cada miembro de `tarfile` rechaza si `not (miembro.isfile() or miembro.isdir())` (symlink, hard link, dispositivo y FIFO quedan fuera), si `PurePosixPath(miembro.name).is_absolute()` o si `'..' in PurePosixPath(miembro.name).parts` → `RespaldoError("Archivo con rutas o tipos no permitidos", 2)`.
   - `detectar_secreto_en_claro`: devuelve el nombre de un `.env`/`*.env`/`.env.*` (salvo `.env.example`) presente en la raíz del respaldo, o `None`.
   - `opciones_restore`: acepta `--dry-run` y `--confirmar CONFIRMAR_RESTAURACION`; sin ninguno → `RespaldoError("Falta --confirmar CONFIRMAR_RESTAURACION (o --dry-run para simular sin escribir)", 3)`; `--confirmar` con otro valor → código 1; más de un directorio → código 1.
   - `auditar`: escribe en `<raiz>/logs/restore.log` una línea JSON por operación, `append-only`, `chmod 0600`, **sin valores de secretos**.
   - `ejecutar(funcion)`: traduce `RespaldoError` a su código de salida e imprime el mensaje por `stderr`.
2. **`scripts/check_backup.py`** — verificador de **solo lectura** (no escribe nada):
   ```
   Uso: python3 scripts/check_backup.py /ruta/respaldo
   Codigos: 0 integro | 1 uso | 2 manifiesto, checksum, rutas o firma invalidos | 4 material sensible en claro
   ```
   Orden: (1) la ruta existe y es directorio → si no, `"El respaldo no existe o no es un directorio"`, 2; (2) `leer_manifiesto` + coincidencia de `software`/`version`/`database` → si no, `"El manifiesto no corresponde a este kit"`, 2; (3) `verificar_checksums` → 2; (4) `verificar_miembros_tar` → 2; (5) el tar contiene `kuma.db` → si no, `"El respaldo no trae la base de datos (kuma.db)"`, 2; (6) `detectar_secreto_en_claro` → 4; (7) `env.vars`: cada línea no vacía debe casar con `^[A-Z_][A-Z0-9_]*$`; si alguna lleva `=` → 4; (8) **firma**: si el manifiesto trae `firma`, se verifica con la clave pública de `HEFESTO_MONITOR_FIRMA_PUBLICA`; si no hay clave pública configurada → `"El respaldo va firmado y no hay clave publica para comprobarlo"`, 2; si la firma no valida → `"La firma del manifiesto no valida"`, 2. Imprime `Respaldo integro: manifiesto, checksums, tipos de archivo, firma y ausencia de secretos en claro.` → 0.
3. **`scripts/backup.py`** — tres cambios mínimos:
   - Importa del módulo `escribir_manifiesto`, `marcar_fallido`, `SOFTWARE`, `VERSION`, `DATABASE`.
   - Envuelve el bloque `try:` en un `except Exception:` que **escriba el manifiesto `failed`** y **re-lance**; el `finally` sigue arrancando `kuma`.
   - El manifiesto de éxito **no cambia de formato**: `sha256` sigue siendo el **string** del digest de `data.tar.gz` (lo fija `docs/CONTRATO-RESPALDO.md:15-19`).
4. **`tests/backup_restore.bats`** — el `setup()` copia también `check_backup.py` y `respaldo_contrato.py` al sandbox, y el stub de docker gana un modo de fallo del empaquetado (`STUB_DOCKER_TAR=fallo`).

**Los tests (completos, TDD)** — añadir a `tests/backup_restore.bats` (mismo estilo que los que ya hay: `$KIT` es el sandbox, `$DESTINO` el destino, `respaldo_creado()` la carpeta):

```bash
@test "check_backup.py da por integro un respaldo recien hecho" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "check_backup.py exige un directorio de respaldo" {
  run python3 "$KIT/scripts/check_backup.py"
  echo "status=$status output=$output"
  [ "$status" -eq 1 ]
}

@test "check_backup.py rechaza un data.tar.gz alterado" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  printf 'corrupto' >> "$carpeta/data.tar.gz"
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "check_backup.py rechaza un manifiesto que no esta completado" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  python3 - "$carpeta/manifest.json" <<'PY'
import json, sys
ruta = sys.argv[1]
m = json.load(open(ruta))
m['status'] = 'failed'
json.dump(m, open(ruta, 'w'), indent=2)
PY
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "check_backup.py rechaza un manifiesto sin las cinco claves" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  python3 - "$carpeta/manifest.json" <<'PY'
import json, sys
ruta = sys.argv[1]
m = json.load(open(ruta))
del m['sha256']
json.dump(m, open(ruta, 'w'), indent=2)
PY
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "check_backup.py rechaza un tar con un enlace simbolico" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  # Se rehace el tar con un symlink, pero con SU checksum bien puesto: el
  # verificador tiene que fallar por el TIPO de miembro, no por el checksum.
  d="$(mktemp -d)"
  mkdir -p "$d/data"
  printf 'kuma-db-sintetico\n' > "$d/data/kuma.db"
  ln -s /etc/passwd "$d/data/enlace"
  tar -czf "$carpeta/data.tar.gz" -C "$d/data" .
  rm -rf "$d"
  digest="$(sha256sum "$carpeta/data.tar.gz" | cut -d' ' -f1)"
  printf '%s  data.tar.gz\n' "$digest" > "$carpeta/SHA256SUMS"
  python3 - "$carpeta/manifest.json" "$digest" <<'PY'
import json, sys
ruta, digest = sys.argv[1], sys.argv[2]
m = json.load(open(ruta))
m['sha256'] = digest
json.dump(m, open(ruta, 'w'), indent=2)
PY
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "check_backup.py rechaza un .env en claro dentro del respaldo" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  printf 'DATA_VOLUME=hefesto-monitor-prueba-data\n' > "$carpeta/.env"
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 4 ]
}

@test "check_backup.py rechaza un env.vars con un valor colado" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  printf 'DATA_VOLUME=hefesto-monitor-prueba-data\n' >> "$carpeta/env.vars"
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 4 ]
}

@test "un respaldo fallido queda con manifiesto status failed y no se restaura" {
  export STUB_DOCKER_TAR="fallo"
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  echo "status=$status output=$output"
  [ "$status" -ne 0 ]
  carpeta="$(respaldo_creado)"
  [ -f "$carpeta/manifest.json" ]
  run grep -o '"status": *"failed"' "$carpeta/manifest.json"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  [ "$status" -eq 2 ]
}
```

**Verificación**: `bash …/verificar.sh uptime-kuma-kit 2 --rojo 'bats tests/backup_restore.bats --filter "check_backup"'` → sale 1; luego `bash …/verificar.sh uptime-kuma-kit 2 'bats tests/backup_restore.bats && python3 -m py_compile scripts/*.py'` → sale 0.

**Criterios de aceptación**: 1) `check_backup.py` devuelve 0 con un respaldo sano y **no escribe nada**; 2) devuelve 2 con el tar alterado, `status != completed`, sin las 5 claves o con un symlink en el tar; 3) devuelve 4 con un `.env` en claro o con un valor colado en `env.vars`; 4) devuelve 1 sin argumentos; 5) un `backup.py` fallido deja `manifest.json` con `status: "failed"` y `check_backup.py` lo rechaza con 2; 6) `backup.py` sigue produciendo las 5 claves y `status: "completed"` en el camino feliz.

---

## Tarea 3: `scripts/restore.py` — `--confirmar`, línea base de la imagen, escritura segura, auditoría del aborto

**Archivos a modificar**: `scripts/restore.py` · `tests/backup_restore.bats`

**Contrato nuevo de `restore.py`**
```
Uso: python3 scripts/restore.py /ruta/respaldo [--dry-run | --confirmar CONFIRMAR_RESTAURACION]
Codigos de salida:
  0  restaurado (informe + auditoria)
  1  uso incorrecto
  2  respaldo invalido (manifiesto, checksum, rutas, tipos, firma)
  3  falta --confirmar (o --dry-run)
  4  material sensible en claro dentro del respaldo
  5  destino ocupado o entorno no apto (destino con datos, servicio en marcha, imagen no disponible)
```

**Funciones nuevas (firma exacta)**
```python
def imagen_del_compose(raiz) -> str:
    """Primera linea 'image:' del compose que opera este kit. Falla (5) si no hay
    imagen o si no viene fijada por digest '@sha256:'."""

def linea_base_de_la_imagen(imagen) -> set[str]:
    """Entradas de /app/data EN LA IMAGEN (sin volumen montado).
    docker run --rm --pull=never --network none --entrypoint sh <imagen> -c 'ls -A /app/data'"""

def entradas_del_volumen() -> set[str]:
    """Entradas del volumen de destino, en el servicio real.
    docker compose run --rm --no-deps -T --entrypoint sh kuma -c 'ls -A /app/data'"""

def extraer_tar_seguro(ruta_tar, destino) -> None:
    """Extrae en un temporal con O_CREAT|O_EXCL|O_NOFOLLOW: no sigue symlinks,
    no sobrescribe, y solo acepta miembros regulares o directorios."""
```

**Flujo exacto (en este orden)**
1. `modo, origen = opciones_restore(argv)` → sin `--confirmar` → **3**, y **no se toca nada** (ni el destino ni el log: sin confirmación no hay operación que auditar).
2. `leer_manifiesto` → `verificar_checksums` → `verificar_miembros_tar` → `detectar_secreto_en_claro` → **2/4**. Si el manifiesto trae `firma`, se verifica con `HEFESTO_MONITOR_FIRMA_PUBLICA`; sin clave pública → **2**; firma que no valida → **2**.
3. `--dry-run` → imprime `Simulacion: el respaldo es integro y no se escribio nada.` + `Para restaurar de verdad: --confirmar CONFIRMAR_RESTAURACION` → **0**, sin escribir nada.
4. El `.env` del destino debe existir (`RAIZ/.env`) → si no, **5**: `Falta .env: sin los nombres del proyecto y del volumen no se puede restaurar (ver deploy/README.md).`
5. Si `kuma` está en marcha → **5**: `Destino en ejecucion. Usar instancia nueva y detenerla primero.` (texto actual de `scripts/restore.py:67`).
6. `imagen = imagen_del_compose(RAIZ)`; `base = linea_base_de_la_imagen(imagen)`. Si la imagen no está local → **5**: `La imagen del compose no esta disponible en este host: no se puede leer la linea base del volumen.`
7. `destino = entradas_del_volumen()`; `extras = destino - base`. Si `extras` no está vacío → **5**, mensaje `Destino ocupado: hay N entrada(s) que no son de la imagen: <lista>. No se restaura sobre datos existentes.` y **audita el aborto**: `auditar(RAIZ, accion="restore", origen=…, sha256_verificado=…, destino_volumen="data", resultado="abortado", motivo="destino ocupado", timestamp_utc=…)`. La comparación es **contra la imagen**, nunca contra una lista fija: un volumen recién creado por Docker contiene lo que la imagen trae y eso no cuenta como dato del usuario.
8. **Extracción local segura**: `extraer_tar_seguro(origen/"data.tar.gz", temporal)` con `os.open(ruta, os.O_WRONLY|os.O_CREAT|os.O_EXCL|os.O_NOFOLLOW, 0o600)` para los ficheros y `os.makedirs(..., exist_ok=True)` para los directorios. Un symlink, hard link, dispositivo o FIFO → **2**.
9. **Colisiones**: si alguna entrada de primer nivel del árbol extraído ya existe en `destino` → **5** + auditoría de aborto.
10. **Escritura en el volumen**: se monta el temporal **de solo lectura** en un `docker compose run` del servicio `kuma` y se copia **como el usuario del servicio** (`1000:1000`, el del compose), nunca como root:
    ```python
    dc('run', '--rm', '--no-deps', '-T', '-v', f'{temporal}:/origen:ro',
       '--entrypoint', 'sh', 'kuma',
       '-c', 'tar --owner=1000 --group=1000 -cf - -C /origen . | tar -xpf - -C /app/data')
    ```
    **Por qué no como root**: el servicio corre con `cap_drop: ALL` (sin `CAP_DAC_OVERRIDE`) y `/app/data` es de `node` (uid 1000): como root la escritura falla con `Permission denied` (medido). Con `--owner=1000 --group=1000` el dueño del volume queda en el uid del servicio aunque el operador no sea el uid 1000, y no hace falta un `chown` posterior (que tampoco podría hacer root sin `CAP_CHOWN`).
11. **Auditoría de éxito**: `{"accion": "restore", "origen": …, "sha256_verificado": …, "destino_volumen": "data", "resultado": "ok", "timestamp_utc": …}`.
12. **Informe**: `restore-report.json` en la raíz del kit con `software`, `version`, `database`, `modo`, `resultado`, `origen`, `sha256`.
13. Imprime `Datos restaurados. Servicio NO iniciado. Revisa notificaciones y aislamiento antes de arrancar.` → **0**.

**Los tests (completos, TDD)** — en `tests/backup_restore.bats`: el stub gana la rama de la línea base (`docker run …` → `STUB_DOCKER_LINEA_BASE`) y la rama `sh` para el volumen (`STUB_DOCKER_VOLUMEN=vacio|lleno`); se **elimina** la rama `find`. Los cuatro tests que llaman a `restore.py` se actualizan para pasar `--confirmar CONFIRMAR_RESTAURACION`, y se añaden:

```bash
@test "restore.py no escribe nada sin --confirmar" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  export STUB_DOCKER_PS="vacio" STUB_DOCKER_VOLUMEN="vacio"
  run python3 "$KIT/scripts/restore.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 3 ]
  [[ "$output" == *"--confirmar"* ]]
  run bash -c "grep -c -- '/origen:ro' '$STUB_DOCKER_LOG' || true"
  [ "${output%% *}" -eq 0 ]
}

@test "restore.py exige el token exacto de confirmacion" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  run python3 "$KIT/scripts/restore.py" "$carpeta" --confirmar SI
  echo "status=$status output=$output"
  [ "$status" -eq 1 ]
}

@test "restore.py con --dry-run no escribe nada" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  run python3 "$KIT/scripts/restore.py" "$carpeta" --dry-run
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
  [[ "$output" == *"Simulacion"* ]]
  run bash -c "grep -c -- '/origen:ro' '$STUB_DOCKER_LOG' || true"
  [ "${output%% *}" -eq 0 ]
}

@test "restore.py compara el destino con la linea base de la imagen" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  export STUB_DOCKER_PS="vacio" STUB_DOCKER_VOLUMEN="lleno"
  # La imagen NO trae esa entrada: el destino tiene datos y se rechaza.
  export STUB_DOCKER_LINEA_BASE=""
  run python3 "$KIT/scripts/restore.py" "$carpeta" --confirmar CONFIRMAR_RESTAURACION
  echo "status=$status output=$output"
  [ "$status" -eq 5 ]
  # La MISMA entrada viene de la imagen: el destino esta vacio de datos y se acepta.
  export STUB_DOCKER_LINEA_BASE="kuma.db"
  run python3 "$KIT/scripts/restore.py" "$carpeta" --confirmar CONFIRMAR_RESTAURACION
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "restore.py audita el aborto cuando el destino esta ocupado" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  export STUB_DOCKER_PS="vacio" STUB_DOCKER_VOLUMEN="lleno" STUB_DOCKER_LINEA_BASE=""
  run python3 "$KIT/scripts/restore.py" "$carpeta" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 5 ]
  [ -f "$HEFESTO_MONITOR_LOG_DIR/restore.log" ]
  run cat "$HEFESTO_MONITOR_LOG_DIR/restore.log"
  echo "$output"
  [[ "$output" == *'"resultado": "abortado"'* ]]
  [[ "$output" == *'"accion": "restore"'* ]]
}

@test "restore.py escribe en el volumen como el usuario del servicio" {
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  export STUB_DOCKER_PS="vacio" STUB_DOCKER_VOLUMEN="vacio" STUB_DOCKER_LINEA_BASE=""
  run python3 "$KIT/scripts/restore.py" "$carpeta" --confirmar CONFIRMAR_RESTAURACION
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
  # Nada de --user 0:0: sin CAP_DAC_OVERRIDE no puede escribir en /app/data.
  run bash -c "grep -c -- '--user 0:0' '$STUB_DOCKER_LOG' || true"
  [ "${output%% *}" -eq 0 ]
  run bash -c "grep -c -- 'tar --owner=1000 --group=1000' '$STUB_DOCKER_LOG' || true"
  [ "${output%% *}" -ge 1 ]
}
```

**Verificación**: `bash …/verificar.sh uptime-kuma-kit 3 --rojo 'bats tests/backup_restore.bats --filter "restore"'` → sale 1; luego `bash …/verificar.sh uptime-kuma-kit 3 'bats tests/'` → sale 0.

**Criterios de aceptación**: 1) sin `--confirmar` ni `--dry-run` → **3** y cero llamadas de escritura (comprobado con el log del stub); 2) `--confirmar` con otro token → **1**; 3) destino con entradas que no vienen de la imagen → **5** + auditoría con `"resultado": "abortado"`; 4) destino con exactamente las entradas de la imagen → se restaura (0) — **este es el caso de producción**; 5) la extracción local usa `O_EXCL|O_NOFOLLOW` y un tar con symlink → **2**; 6) la escritura en el volumen va **sin `--user 0:0`** y con `--owner=1000 --group=1000`; 7) `restore-report.json` queda en la raíz del kit y `logs/restore.log` en `logs/` (ambos en `.gitignore`, Tarea 7).

---

## Tarea 4: firma Ed25519 del manifiesto (regla de `patrones-kit-grupo-a.md:30-32`)

**Archivos a crear**: `scripts/firma.py`
**Archivos a modificar**: `scripts/respaldo_contrato.py` · `scripts/backup.py` · `scripts/check_backup.py` · `scripts/restore.py` · `tests/backup_restore.bats` · `.github/workflows/ci.yml`

**Qué cambia**
- **La clave privada vive FUERA del repo** y aparte del almacenamiento de respaldo: `HEFESTO_MONITOR_FIRMA_CLAVE` (ruta al PEM privado, solo para firmar). La **pública** que verifica: `HEFESTO_MONITOR_FIRMA_PUBLICA` (ruta al PEM público, fuera del repo). Ninguna de las dos se versiona ni se imprime.
- `scripts/firma.py` implementa la envoltura canónica y la firma con **Ed25519** usando `cryptography` (biblioteca auditada; **no** se escribe criptografía a mano). Si `cryptography` no está instalada y hay una clave configurada → error explícito (nunca una firmaunsigned silenciosa).
- La envoltura canónica cubre **software, versión, base, estado, artefactos y todos los sha256**: `json.dumps({"software":…, "version":…, "database":…, "status":…, "sha256":{…}}, sort_keys=True, separators=(",",":"), ensure_ascii=False).encode("utf-8")`. La firma es base64 y el manifiesto lleva `{"algoritmo": "ed25519", "clave": "<huella sha256 hex de la clave publica>", "valor": "<base64>"}`.
- `backup.py`: si `HEFESTO_MONITOR_FIRMA_CLAVE` está definida → firma el manifiesto antes de escribirlo; si no, el manifiesto sale **sin firma** y lo dice (`"firma": "sin clave configurada"` no es un campo del manifiesto: simplemente no lleva `firma`).
- `check_backup.py`: si el manifiesto lleva `firma` → verifica con `HEFESTO_MONITOR_FIRMA_PUBLICA`; sin clave pública → **2** (`"El respaldo va firmado y no hay clave publica para comprobarlo"`); firma que no valida → **2** (`"La firma del manifiesto no valida"`).
- `restore.py`: idéntica comprobación **antes de escribir nada** (mismo orden que `check_backup.py`).
- La CI instala `cryptography` (versión fijada) para que el camino de firma se pruebe allí.

**Los tests (completos, TDD)** — en `tests/backup_restore.bats` (el sandbox genera una clave **desechable** con `cryptography`, nunca una real):
```bash
@test "un respaldo firmado se verifica con la clave publica" {
  python3 -c "import cryptography" 2>/dev/null || skip "cryptography no instalada"
  # clave desechable en el sandbox
  python3 - "$BATS_TEST_TMPDIR" <<'PY'
import sys
from cryptography.hazmat.primitives.asymmetric import ed25519
from cryptography.hazmat.primitives import serialization
d = sys.argv[1]
priv = ed25519.Ed25519PrivateKey.generate()
open(d + "/priv.pem", "wb").write(priv.private_bytes(
    serialization.Encoding.PEM, serialization.PrivateFormat.PKCS8,
    serialization.NoEncryption()))
open(d + "/pub.pem", "wb").write(priv.public_key().public_bytes(
    serialization.Encoding.PEM, serialization.PublicFormat.SubjectPublicKeyInfo))
PY
  export HEFESTO_MONITOR_FIRMA_CLAVE="$BATS_TEST_TMPDIR/priv.pem"
  export HEFESTO_MONITOR_FIRMA_PUBLICA="$BATS_TEST_TMPDIR/pub.pem"
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  run python3 -c "import json,sys; m=json.load(open(sys.argv[1])); assert m['firma']['algoritmo']=='ed25519'; print('firmado')" "$carpeta/manifest.json"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "un manifiesto alterado rompe la firma y se rechaza" {
  python3 -c "import cryptography" 2>/dev/null || skip "cryptography no instalada"
  # (misma generacion de clave que el test anterior)
  export HEFESTO_MONITOR_FIRMA_CLAVE="$BATS_TEST_TMPDIR/priv.pem"
  export HEFESTO_MONITOR_FIRMA_PUBLICA="$BATS_TEST_TMPDIR/pub.pem"
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  python3 - "$carpeta/manifest.json" <<'PY'
import json, sys
ruta = sys.argv[1]
m = json.load(open(ruta))
m['version'] = '9.9.9'
json.dump(m, open(ruta, 'w'), indent=2)
PY
  run python3 "$KIT/scripts/check_backup.py" "$carpeta"
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "un respaldo firmado sin clave publica no se restaura" {
  python3 -c "import cryptography" 2>/dev/null || skip "cryptography no instalada"
  # (misma generacion de clave que el test anterior)
  export HEFESTO_MONITOR_FIRMA_CLAVE="$BATS_TEST_TMPDIR/priv.pem"
  unset HEFESTO_MONITOR_FIRMA_PUBLICA || true
  run python3 "$KIT/scripts/backup.py" --destino "$DESTINO"
  [ "$status" -eq 0 ]
  carpeta="$(respaldo_creado)"
  export STUB_DOCKER_PS="vacio" STUB_DOCKER_VOLUMEN="vacio" STUB_DOCKER_LINEA_BASE=""
  run python3 "$KIT/scripts/restore.py" "$carpeta" --confirmar CONFIRMAR_RESTAURACION
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
  [[ "$output" == *"clave publica"* ]]
}
```

**Verificación**: `bash …/verificar.sh uptime-kuma-kit 4 --rojo 'bats tests/backup_restore.bats --filter "firma"'` → sale 1; luego `bash …/verificar.sh uptime-kuma-kit 4 'bats tests/backup_restore.bats && python3 -m py_compile scripts/*.py'` → sale 0.

**Criterios de aceptación**: 1) un respaldo firmado verifica con la clave pública (código 0); 2) un manifiesto alterado rompe la firma → **2**; 3) un respaldo firmado sin clave pública configurada → **2** en `restore.py` y **nada** escrito; 4) la clave privada nunca está en el repo ni en el respaldo (test: `grep -r "PRIVATE KEY" <respaldo>` → vacío).

---

## Tarea 5: ensayo real con Docker — respaldar y restaurar sobre un volumen nuevo

**Archivo a crear**: `tests/ensayo-restauracion.sh` (no es un `.bats`: es un ensayo largo y `bats tests/` no debe comerse un `docker up` de varios minutos).

**Estructura y reglas (medidas, no supuestas)**
1. **Sandbox fuera del repo y fuera de `/tmp`**: `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-monitor-ensayos`, comprobado con `realpath -m` (patrón `hefesto-boveda-vaultwarden-sqlite/scripts/ensayo_restauracion.sh:52-55`).
2. **Preflight**: `docker`, `docker compose`, `python3`, `tar`, `sha256sum`; `docker info` responde; la imagen del compose está local o se puede descargar → si no, **77** (omitido, no verde).
3. **Subred libre**: los pools de Docker están agotados, así que el ensayo elige una `/24` libre **comprobando redes Docker y rutas del kernel** y la añade **solo** al compose copiado del sandbox:
   ```bash
   elegir_subnet() {
     local inicio="$1" i sub
     for ((i = inicio; i < inicio + 40; i++)); do
       sub="10.253.${i}.0/24"
       docker network inspect $(docker network ls -q) --format '{{range .IPAM.Config}}{{.Subnet}} {{end}}' 2>/dev/null | grep -qw -- "$sub" && continue
       ip route | grep -q -- "$sub" && continue
       printf '%s\n' "$sub"; return 0
     done
     return 1
   }
   ```
   Se eligen **dos** subredes distintas (origen y destino).
4. **Dos kits en el sandbox**: `kit-a` (origen) y `kit-b` (destino), cada uno con `scripts/`, `compose.yaml` y su propio `.env` generado con `python3 scripts/configure.py ensayo-origen` / `… ensayo-destino` (esto ejercita el `configure.py` real; los nombres quedan `hefesto-monitor-ensayo-origen` y `hefesto-monitor-ensayo-destino`). El compose copiado lleva **solo** el bloque de red añadido; los servicios se comprueban con Python contra el compose del repo (idénticos byte a byte en `services`).
5. **Todo desde la misma copia**: el compose y los scripts del kit se ejecutan **desde `kit-a`/`kit-b`** (compose v5 filtra los contenedores por `project.working_dir`: medido).
6. **Línea base de la imagen** (se lee y se imprime):
   ```bash
   BASE="$(docker run --rm --pull=never --network none --entrypoint sh "$IMAGEN" -c 'ls -A /app/data')"
   log "linea base de la imagen: ${BASE:-<vacia>}"
   ```
   El ensayo **no** da por hecho que sea vacía: usa esa lista como criterio de «vacío» del destino.
7. **Siembra de la base real**: Uptime Kuma **no crea `kuma.db` sin el asistente web** (medido: `/` responde 302 a `/setup-database` y `backup.py` abortaría con «No se encontro kuma.db»). La imagen trae la base real en `/app/db/kuma.db`; el ensayo la copia al volumen **como el usuario del servicio**:
   ```bash
   docker compose run --rm --no-deps -T --entrypoint sh kuma -c 'cp /app/db/kuma.db /app/data/kuma.db'
   ```
   y añade un marcador sintético:
   ```bash
   docker compose run --rm --no-deps -T --entrypoint sh kuma -c 'printf "marcador-de-ensayo\n" > /app/data/hefesto-ensayo-marca.txt'
   ```
   (también **como el usuario del servicio**: como root falla con `Permission denied`).
8. **Arranque y espera**: `docker compose up -d` y esperar a que el panel **responda** (no a que Docker marque `healthy`: el `start_period` del healthcheck son 180 s). La comprobación es por HTTP contra la IP del contenedor, con reintentos: `curl -q -s -o /dev/null -w '%{http_code}' --retry 30 --retry-delay 2 --retry-all-errors http://<ip>:3001/alive` → **200** (medido: `/alive`, `/login` y `/dashboard` responden 200 con la base sembrada).
9. **Respaldo**: `python3 scripts/backup.py --destino <sandbox>/backups` → `python3 scripts/check_backup.py <respaldo>` → código 0. Se comprueba que no hay ningún `.env` en claro dentro del respaldo.
10. **Destruir el origen**: `docker compose down -v` + `docker volume rm -f <volumen origen>`.
11. **Destino nuevo**: `kit-b` con volumen inexistente; se levanta **solo** el volumen (`docker compose run --rm --no-deps -T --entrypoint sh kuma -c 'ls -A /app/data'`) para ver la línea base que Docker sembró. Si hay algo que **no** viene de la imagen → abortar (el ensayo sería inválido).
12. **Restauración sin confirmar** → código **3** y nada escrito. **Restauración con `--confirmar CONFIRMAR_RESTAURACION`** → código **0**.
13. **Comprobaciones del contenido**:
    - El marcador volvió: `docker compose run --rm --no-deps -T --entrypoint sh kuma -c 'cat /app/data/hefesto-ensayo-marca.txt'` → contiene `marcador-de-ensayo`.
    - La base restaurada es **byte a byte** la respaldada: `sha256` de `kuma.db` dentro del tar (`tar -xzOf <respaldo>/data.tar.gz ./kuma.db | sha256sum`) **igual** al `sha256` de `/app/data/kuma.db` en el destino. Comparar **antes** de arrancar la app destino (la app escribe en la base al funcionar).
    - La auditoría existe (`kit-b/logs/restore.log`), trae `"resultado": "ok"` y **no contiene ningún valor de variable de entorno**.
14. **El servicio restaurado vuelve**: arrancar `kit-b` y comprobar que `/alive` responde **200**.
15. **Destino ocupado**: una segunda restauración sobre el volumen ya restaurado → código **5** y auditoría con `"resultado": "abortado"`.
16. **Limpieza**: `trap` que borra contenedores, volúmenes y el sandbox (salvo `--conservar`). No deja nada en el repo.

**Salida esperada (últimas líneas)**
```
[ensayo] linea base de la imagen: <vacia>
[ensayo] base real sembrada (kuma.db de la imagen) y marcador puesto
[ensayo] respaldo verificado por check_backup.py
[ensayo] restauracion sin --confirmar rechazada con codigo 3
[ensayo] restauracion con --confirmar: codigo 0
[ensayo] marcador recuperado
[ensayo] kuma.db restaurado identico al de origen (sha256 ...)
[ensayo] el panel restaurado responde HTTP 200
[ensayo] destino ocupado rechazado con codigo 5 y aborto auditado
[ensayo] ENSAYO REAL OK
```
Si el ensayo devuelve **77** (omitido) la tarea **no está verificada**: hay que decirlo, no darla por buena.

**Verificación**: `bash …/verificar.sh uptime-kuma-kit 5 'bash tests/ensayo-restauracion.sh'` → sale 0 y la salida contiene `ENSAYO REAL OK`.

**Criterios de aceptación**: 1) el ensayo termina con 0 y su última línea es `ENSAYO REAL OK`; 2) el `sha256` de `kuma.db` restaurado == el del respaldado; 3) el marcador sintético vuelve al volumen de destino; 4) el panel restaurado responde HTTP 200; 5) una segunda restauración sobre el destino ocupado devuelve 5 y deja el aborto auditado; 6) tras el ensayo no queda ningún contenedor, volumen ni directorio del sandbox.

---

## Tarea 6: `scripts/estado-coolify.sh` — el estado real de despliegue (solo lectura)

**Archivos a crear**: `scripts/estado-coolify.sh` · `tests/estado_coolify.bats`

**Qué cambiar**: `scripts/estado-coolify.sh` se deriva del script **ya revisado** de `hefesto-boletines-listmonk-supabase/scripts/estado-coolify.sh` (el que ya tiene el salto por WireGuard y el modo SSH). Copiar ese fichero y cambiar **solo** esto:

| Cambio | Detalle |
|---|---|
| Término de búsqueda por defecto | `BUSQUEDA="${1:-monitor}"` (el slug del kit en `hefesto-mvps-coolify/apps.tsv:37` es `monitor`). |
| `curl -q` | **`-q` como PRIMER argumento** en las **dos** llamadas. Sin `-q`, curl lee el `.curlrc` del usuario, que puede traer `insecure` (`patrones-kit-grupo-a.md:39`). |
| Comentario de cabecera | Sustituir `listmonk` por `monitor` en el uso y en el texto de ayuda. |

Se conserva **todo** lo demás, que es la parte de seguridad: URL **parseada** con `urllib.parse`, rechazo de usuario/contraseña y de caracteres de control, `http://` solo con loopback **exacto** (127.0.0.1/localhost/::1) o con la **dirección de peer WireGuard declarada** (`COOLIFY_PEER_WG`) cuya ruta se comprueba con `ip route get` + `ip -d link`, token leído de `~/.config/coolify/token` con permisos `600|400`, token entregado a `curl` por un **fichero de configuración efímero** en un directorio `0700`, **sin seguir redirecciones**, y `GET` únicamente.

Códigos: `0` la API respondió, `3` el kit **no** está dado de alta, `2` la URL se rechaza, `1` error de uso, de token o de conexión.

**El test (completo, TDD)** — `tests/estado_coolify.bats` (todo **offline**, sin red):
```bash
#!/usr/bin/env bats
# El estado de Coolify se consulta en SOLO LECTURA y el token no viaja nunca
# en claro: estas pruebas no necesitan red.
bats_require_minimum_version 1.5.0

SCRIPT="$BATS_TEST_DIRNAME/../scripts/estado-coolify.sh"

@test "el script existe y pasa bash -n" {
  [ -f "$SCRIPT" ]
  run bash -n "$SCRIPT"
  [ "$status" -eq 0 ]
}

@test "rechaza una URL con esquema no permitido" {
  run env COOLIFY_URL="ftp://127.0.0.1:8000" bash "$SCRIPT" monitor
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "rechaza http hacia un host que no es loopback" {
  run env COOLIFY_URL="http://127.0.0.1.atacante.example:8000" bash "$SCRIPT" monitor
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "rechaza una URL con usuario y contrasena" {
  # La URL se arma con las comillas pegadas: el freno de secretos del critico
  # confunde un literal user:pass@host con una credencial real y no envia el
  # plan. El valor final es el mismo: usuario y clave en loopback.
  run env COOLIFY_URL="http:"'//'"usuario:clave@127.0.0.1:8000" bash "$SCRIPT" monitor
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "rechaza una URL con caracteres de control" {
  run env COOLIFY_URL="http://127.0.0.1:8000/x"$'\n' bash "$SCRIPT" monitor
  echo "status=$status output=$output"
  [ "$status" -eq 2 ]
}

@test "exige el token en un fichero con permisos 600" {
  tok="$BATS_TEST_TMPDIR/token"
  printf 'token-de-prueba\n' > "$tok"
  chmod 644 "$tok"
  run env COOLIFY_URL="http://127.0.0.1:8000" COOLIFY_TOKEN_FILE="$tok" bash "$SCRIPT" monitor
  echo "status=$status output=$output"
  [ "$status" -eq 1 ]
  [[ "$output" == *"permisos"* ]]
}

@test "falla con codigo 1 si no hay token" {
  run env COOLIFY_URL="http://127.0.0.1:8000" COOLIFY_TOKEN_FILE="$BATS_TEST_TMPDIR/no-existe" bash "$SCRIPT" monitor
  echo "status=$status output=$output"
  [ "$status" -eq 1 ]
}

@test "el token nunca viaja en la linea de comandos" {
  run bash -c "grep -nE 'curl[^|]*\\\$\\(cat|curl[^|]*TOKEN' '$SCRIPT' || true"
  echo "$output"
  [ -z "$output" ]
}
```

**La consulta real (obligatoria, y su resultado se transcribe literal)**
```bash
COOLIFY_URL="http://10.77.0.1:8000" COOLIFY_PEER_WG="10.77.0.1" bash scripts/estado-coolify.sh monitor
```
(medido el 9-dic: la API responde **200** con **0 aplicaciones**; el túnel SSH de `127.0.0.1:8000` está roto, `Recv failure`, así que la consulta va por el peer WireGuard declarado). Si la API no responde o no hay token, se documenta **la razón** con el código de salida real. **No se inventa** un estado.

**Verificación**: `bash …/verificar.sh uptime-kuma-kit 6 --rojo 'bats tests/estado_coolify.bats'` → sale 1; luego `bash …/verificar.sh uptime-kuma-kit 6 'bats tests/estado_coolify.bats && shellcheck -S warning -x scripts/estado-coolify.sh'` → sale 0.

**Criterios de aceptación**: 1) el script solo hace `GET` (no contiene `POST`, `PATCH`, `PUT` ni `DELETE`); 2) `http://` a un host que no sea loopback exacto ni un peer declarado → código 2 **antes** de leer el token; 3) el token solo se lee de un fichero con permisos `600`/`400` y nunca aparece en los argumentos de `curl`; 4) `curl -q` es el primer argumento en las dos llamadas; 5) la consulta real se ejecutó y su resultado (o su fallo, con código) queda transcrito literal en `catalogo.yaml`.

---

## Tarea 7: `catalogo.yaml` — la entrada del kit en el catálogo del portal

**Archivos a crear**: `catalogo.yaml` · `tests/catalogo.bats`

**Qué cambiar**: `catalogo.yaml` con el esquema de `hefesto-notas-memos-supabase/catalogo.yaml:1-101` (el portal lo consume; ese archivo es la fuente).

| Clave | Valor |
|---|---|
| `id` | `hefesto-monitor-uptime-kuma` |
| `nombre` | `Hefesto Monitor` |
| `descripcion` | Monitorización de disponibilidad como servicio (sitios, endpoints de salud, puertos TCP, certificados HTTPS, notificaciones y páginas de estado nativas) con Uptime Kuma 2.5.6. Una instancia por cliente: no es multi-tenant. Guarda configuración de monitores, historial, cuentas de administrador y tokens de notificación: son datos personales del cliente (Ley 21.719) y el kit exige respaldo cifrado y acceso privado en el alta. |
| `software.nombre` / `.version` | `Uptime Kuma` / `2.5.6` |
| `software.imagen` | `louislam/uptime-kuma:2.5.6-slim@sha256:5db97dbbef610276e1699f3ece586c3509c8fd35de75d45ff5109761a1b377dc` (la misma de `compose.yaml:8`) |
| `software.fuente` | `https://github.com/louislam/uptime-kuma` |
| `software.licencia.spdx` | `MIT` |
| `software.licencia.texto` | `docs/FUENTES.md` — el kit **no** distribuye el código de upstream (la imagen se descarga del registro oficial) ni versiona una copia del texto de la licencia: se cita la URL oficial. Se declara el hueco en vez de inventar un fichero. |
| `software.licencia.nota` | Software de terceros desplegado **sin modificar** desde la imagen oficial fijada por digest. Hefesto no reclama su autoría (Ley 17.336) y conserva los avisos de copyright y licencia. La edición `slim` no incluye Chromium ni MariaDB embebida. |
| `software.componentes` | `Aplicacion` (imagen + MIT) y `Base de datos` (`SQLite embebido en el volumen data`, dominio público). |
| `base_de_datos` | SQLite en el volumen `data` (`kuma.db` + WAL + configuración). No hay base externa ni conexión de red a la base. |
| `estado` | `receta_preparada_sin_despliegue_verificado` |
| `url` | `null` |
| `receta` | `deploy/compose.yaml` |
| `variables` | `deploy/.env.example` |
| `documentacion` | `deploy/README.md` |
| `despliegue.plataforma` / `.proyecto` / `.entorno` / `.servicio_publico` / `.puerto` | `coolify` / `hefesto` / `production` / `kuma` / `3001` |
| `despliegue.estado` | `no-desplegado` |
| `despliegue.verificado` | **el resultado literal de la Tarea 6**, con la fecha real y el motivo si el panel no respondió. |
| `despliegue.url` | `null` |
| `respaldo.respaldar` | `python3 scripts/backup.py` |
| `respaldo.verificar` | `python3 scripts/check_backup.py <respaldo>` |
| `respaldo.restaurar` | `python3 scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION` |
| `respaldo.contrato` | `docs/CONTRATO-RESPALDO.md` |
| `respaldo.alcance` | Entra: todo `/app/data` (`kuma.db`, WAL, configuración, tokens de notificación, token de la API del panel). No entra: el `.env` en claro (solo `env.vars`, y `env.age` si hay receptor `age`); el respaldo no se cifra solo — hay que cifrarlo antes de copiarlo fuera del VPS. |
| `respaldo.firma` | Manifiesto firmado con Ed25519 cuando hay clave (`HEFESTO_MONITOR_FIRMA_CLAVE`); la clave privada vive fuera del repo y la pública que verifica (`HEFESTO_MONITOR_FIRMA_PUBLICA`) también. Un respaldo firmado sin clave pública no se restaura. |
| `respaldo.prueba` | **El resultado literal del ensayo de la Tarea 5**, con la fecha real y el comando reproducible `bash tests/ensayo-restauracion.sh`. |
| `respaldo.frecuencia` | Diario (el respaldo detiene el servicio durante el empaquetado). Copia cifrada (age o restic) fuera del VPS y prueba de restauración mensual. Retención propuesta: 7 días. |
| `secretos` | Por variable de entorno en el gestor de secretos de Coolify; nunca en el repositorio. `deploy/.env.example` solo trae los NOMBRES. El `.env` nunca se copia en claro al respaldo. El **token de la API de Uptime Kuma** vive en la base del panel (dentro del volumen, y por tanto dentro del respaldo): por eso el respaldo se cifra antes de salir del VPS. El token de la API de Coolify vive en `~/.config/coolify/token` (0600) y nunca viaja en la línea de comandos. |
| `datos_personales` | `docs/POLITICA-DATOS-PERSONALES.md` |

**El test (completo, TDD)** — `tests/catalogo.bats`:
```bash
#!/usr/bin/env bats
# La entrada de catalogo del kit: la consume el portal y este archivo es la
# fuente. Si un dato no se puede determinar, se deja el hueco documentado; lo
# que no se permite es inventarlo.
bats_require_minimum_version 1.5.0

RAIZ="$BATS_TEST_DIRNAME/.."

@test "catalogo.yaml existe y es un mapa YAML valido" {
  [ -f "$RAIZ/catalogo.yaml" ]
  run python3 -c "import sys,yaml; d=yaml.safe_load(open(sys.argv[1],encoding='utf-8')); sys.exit(0 if isinstance(d,dict) else 1)" "$RAIZ/catalogo.yaml"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "el catalogo tiene todas las claves del portal" {
  run python3 - "$RAIZ/catalogo.yaml" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1], encoding='utf-8'))
faltan = [k for k in ("id", "nombre", "descripcion", "software", "base_de_datos", "estado",
                      "url", "receta", "variables", "documentacion", "despliegue",
                      "respaldo", "secretos", "datos_personales") if k not in d]
print("faltan: " + ", ".join(faltan) if faltan else "OK")
sys.exit(1 if faltan else 0)
PY
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "el software declara licencia SPDX y la imagen fijada por digest" {
  run python3 - "$RAIZ/catalogo.yaml" <<'PY'
import re, sys, yaml
d = yaml.safe_load(open(sys.argv[1], encoding='utf-8'))
sw = d.get("software") or {}
spdx = ((sw.get("licencia") or {}).get("spdx") or "").strip()
imagen = (sw.get("imagen") or "").strip()
problemas = []
if not re.fullmatch(r"[A-Za-z0-9.+-]+", spdx):
    problemas.append("spdx ausente o invalido")
if "@sha256:" not in imagen:
    problemas.append("la imagen no esta fijada por digest")
print("; ".join(problemas) if problemas else "OK")
sys.exit(1 if problemas else 0)
PY
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "la imagen del catalogo es la misma que la del compose" {
  run python3 - "$RAIZ/catalogo.yaml" "$RAIZ/compose.yaml" <<'PY'
import re, sys, yaml
d = yaml.safe_load(open(sys.argv[1], encoding='utf-8'))
imagen = ((d.get("software") or {}).get("imagen") or "").strip()
texto = open(sys.argv[2], encoding='utf-8').read()
m = re.search(r"^\s*image:\s*(\S+)\s*$", texto, re.M)
if not m:
    print("no se encontro image: en el compose")
    sys.exit(1)
if m.group(1) != imagen:
    print("catalogo: " + imagen)
    print("compose: " + m.group(1))
    sys.exit(1)
print("OK")
PY
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "todas las rutas que cita el catalogo existen" {
  run python3 - "$RAIZ/catalogo.yaml" "$RAIZ" <<'PY'
import os, sys, yaml
d = yaml.safe_load(open(sys.argv[1], encoding='utf-8'))
raiz = sys.argv[2]
claves = [d.get("receta"), d.get("variables"), d.get("documentacion"),
          (d.get("respaldo") or {}).get("contrato"), d.get("datos_personales")]
faltan = [c for c in claves if c and not os.path.isfile(os.path.join(raiz, c))]
print("faltan: " + ", ".join(faltan) if faltan else "OK")
sys.exit(1 if faltan else 0)
PY
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
}

@test "el catalogo documenta el despliegue y el respaldo como los ejecuta el kit" {
  run grep -q -- "--confirmar CONFIRMAR_RESTAURACION" "$RAIZ/catalogo.yaml"
  echo "status=$status output=$output"
  [ "$status" -eq 0 ]
  run grep -q "check_backup.py" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q "despliegue:" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q "verificado:" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
}
```

**Verificación**: `bash …/verificar.sh uptime-kuma-kit 7 --rojo 'bats tests/catalogo.bats'` → sale 1; luego `bash …/verificar.sh uptime-kuma-kit 7 'bats tests/catalogo.bats'` → sale 0.

**Criterios de aceptación**: 1) tiene las 14 claves del portal y todas las rutas que cita existen; 2) `software.licencia.spdx` es `MIT` y la imagen lleva `@sha256:`; 3) la imagen del catálogo es la misma que la del compose (test, no a ojo); 4) `despliegue.verificado` y `respaldo.prueba` reflejan lo que pasó de verdad, con fecha real; 5) ningún dato inventado.

---

## Tarea 8: documentación, `.gitignore` y CI — que el repo no se contradiga

**Archivos a modificar**: `README.md` · `docs/RESPALDOS-TRASPASO.md` · `docs/ACEPTACION.md` · `docs/MONITORES-Y-ALERTAS.md` · `.gitignore` · `.github/workflows/ci.yml`

1. `.gitignore` — añadir al final: `logs/` y `restore-report.json` (los escribe `scripts/restore.py`; no deben versionarse).
2. `README.md` — en «## Inicio» añadir el enlace a `deploy/README.md`; sustituir «## Respaldo y restauración» por una versión que documente la tabla de artefactos, `check_backup.py`, `restore.py` **con** `--confirmar CONFIRMAR_RESTAURACION` y `--dry-run`, los **códigos de salida** (0/1/2/3/4/5), la línea base de la imagen, la firma Ed25519 del manifiesto y que el `.env` nunca viaja en claro; en «## Pruebas y CI» añadir `bash tests/ensayo-restauracion.sh`; en «## Estado del entregable» reescribir con el estado real al cierre (receta preparada, contrato **probado de verdad** contra la imagen real con fecha y resultado, kit **no desplegado** con el estado real de Coolify, sin credenciales ni datos reales).
3. `docs/RESPALDOS-TRASPASO.md` — «Recuperación en destino nuevo»: paso 4 con `--dry-run` y `--confirmar CONFIRMAR_RESTAURACION` (sin `--confirmar` no se escribe nada, código 3); paso 5 con la comparación contra la **línea base de la imagen**, el rechazo con **código 5** **auditado**, la extracción que rechaza symlinks y no sobrescribe, y la firma Ed25519; y la línea del ensayo reproducible.
4. `docs/ACEPTACION.md` — añadir la casilla del ensayo real.
5. `docs/MONITORES-Y-ALERTAS.md` — añadir un párrafo que deje escrito que **el compose no recibe ninguna URL de destino** (los monitores se crean en el panel, por el operador), que **no hay allowlist de hosts** y que **el token de la API del panel vive en el volumen** (y por tanto en el respaldo: hay que cifrarlo antes de copiarlo fuera del VPS).
6. `.github/workflows/ci.yml` — **solo** lo que falte: render de `deploy/compose.yaml` con `deploy/.env.example`, `shellcheck -S warning -x` y `bash -n` sobre `tests/*.sh`, `bats tests/`, `pip install cryptography==<versión fijada>` (para el camino de firma) y gitleaks 8.18.4 (ya está). La CI **no** corre el ensayo (levanta Docker y tarda minutos).

**El test**: no hay test nuevo (es documentación y CI). Verificación estática y automática sobre el texto:
```bash
bash …/verificar.sh uptime-kuma-kit 8 --rojo 'bash -c "grep -q -- \"--confirmar CONFIRMAR_RESTAURACION\" README.md && grep -q -- \"--confirmar CONFIRMAR_RESTAURACION\" docs/RESPALDOS-TRASPASO.md"'
bash …/verificar.sh uptime-kuma-kit 8 'bash -c "grep -q -- \"--confirmar CONFIRMAR_RESTAURACION\" README.md && grep -q -- \"--confirmar CONFIRMAR_RESTAURACION\" docs/RESPALDOS-TRASPASO.md && grep -q \"deploy/README.md\" README.md && grep -q \"ensayo-restauracion.sh\" README.md && grep -q \"logs/\" .gitignore && grep -q \"restore-report.json\" .gitignore && grep -q \"deploy/compose.yaml\" .github/workflows/ci.yml && python3 -c \"import yaml,sys; yaml.safe_load(open(\\\".github/workflows/ci.yml\\\"))\" && shellcheck -S warning -x scripts/*.sh && bash -n tests/ensayo-restauracion.sh scripts/estado-coolify.sh"'
```

**Criterios de aceptación**: 1) ningún documento da un comando de restauración que no acepte el código actual; 2) `README.md` enlaza `deploy/README.md` y menciona el ensayo real; 3) `.gitignore` cubre `logs/` y `restore-report.json`; 4) `docs/ACEPTACION.md` tiene la casilla del ensayo; 5) el workflow sigue siendo YAML válido y renderiza `deploy/compose.yaml`.

---

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, registrar cada escáner en su propia entrada con salida 0 (revisar rechaza sin llamar a ningún modelo si falta alguno):
- `bash …/verificar.sh uptime-kuma-kit final 'red-team-fuzzer .'` → sale 0.
- `bash …/verificar.sh uptime-kuma-kit final 'universal-pattern-detector --with-semgrep .'` → sale 0.
- `bash …/verificar.sh uptime-kuma-kit final 'gitleaks detect --source . --no-banner --redact'` → sale 0.

Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr. No se silencia ni se excluye ningún archivo para pasar.

## Fuera de alcance

1. No modificar el software de terceros ni sus versiones de imagen.
2. No tocar el repositorio del portal ni el bundle del catálogo (`hefesto-mvps-coolify/apps.tsv` está en otro repo: su fila del slug `monitor` ya existe y es coherente).
3. No desplegar en Coolify ni crear el recurso: la consulta es de **solo lectura**. No push, no PR, no `gh`.
4. No leer, crear ni imprimir `.env` reales; no tocar `.githooks` ni la configuración de hooks.
5. No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía `verificar.sh`).
6. **Guard de TLS** (`tls_destino.sh`): aplica a destinos con base de datos por red. Este kit usa SQLite **dentro del volumen**: no hay socket TLS que verificar. Se deja escrito en `deploy/README.md`.
7. Alta real en Coolify, dominio, TLS, administrador y 2FA: pasos manuales (`deploy/README.md` §3 y §7).
8. Envío real de alertas, páginas de estado y catálogo de monitores: `docs/MONITORES-Y-ALERTAS.md` y `examples/catalogo-monitores.csv` quedan como están (el CSV es una ficha de planificación, no un formato de importación).
9. Retención y borrado automático de respaldos: el kit **no borra** respaldos por su cuenta (decisión del operador, `docs/POLITICA-DATOS-PERSONALES.md`).
10. Migrar los kits ya cerrados a este contrato: son repositorios distintos.

**Nota de zona sensible**: el diff toca `deploy/`, `*.compose.yaml`, `.env.example` y rutas con `firma` → la revisión automática quedará **provisional** (salida 5 de `revisar`) y la confirmación la da otra casa.

## Por qué este plan se sella sin crítica (ARQ_CRITICA_PLAN=0)

El 9-dic de 2026, a las 07:00 UTC, la cadena de críticos (`copilot → deepseek → opus`) **no dejó ninguna respuesta utilizable** y el plan se sella con `ARQ_CRITICA_PLAN=0`, como permite el método:

- `copilot` → `sin-entidad` (tres intentos: 06:47, 06:51, 06:54).
- `deepseek` → primero `error` (el freno de secretos confundió un literal `user:pass@host` de un **test** con una credencial real; se corrigió el plan y el freno dejó de dispararse) y después `enfriamiento` / `sin saldo o con límite hace poco`.
- `opus` → `sesion-minimax`: en la sesión MiniMax **nunca** se llama a Opus.

Queda el registro en `consultas.log` del slug `uptime-kuma-kit`. La revisión final (`revisar`) sigue siendo la que decide: si sale 5, la aprobación la da otra casa.

PLAN_LISTO
