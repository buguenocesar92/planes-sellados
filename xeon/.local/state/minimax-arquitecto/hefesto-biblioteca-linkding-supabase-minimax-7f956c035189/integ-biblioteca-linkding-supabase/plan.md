No puedo escribir archivos en esta sesión (la herramienta `Write` está deshabilitada y la instrucción de rol dice «No edites nada»), así que entrego el plan reescrito completo aquí. Está listo para copiarse a `.superpowers/minimax/integ-biblioteca-linkding-supabase/plan.md` (repo) y a `$STATE/.../plan.md`.

He verificado el estado real del repo antes de escribir: `scripts/restore.py:55-57`, `scripts/restore_db.py:101-102`, `scripts/restore_files.py:56-57`, `tests/stubs/docker:117-124` y `:148-167`, `tests/backup_restore.bats:203-214`, `scripts/ensayo_restauracion.sh:139-145`, `:160-174`, `:176-180`, `README.md:39`, `docs/ACCEPTANCE.md:9` y `:23`, `verificacion.txt:358`, `verificacion.txt:1-22`, `verificacion.txt:229-233`, `.github/workflows/ci.yml:76-88` y `:103-108`, `compose.yaml:18`, `:74`, `:79`, `deploy/compose.yaml:4-5`, `scripts/coolify-check.sh:19`.

---

# Integración del kit hefesto-biblioteca-linkding-supabase — plan v2 (reescrito)

Repo: `/home/cesar/ai-worktrees/hefesto-biblioteca-linkding-supabase-minimax`
Rama: `feature/minimax-integracion-biblioteca` (base `origin/develop` = `66d9236`)
Slug: `integ-biblioteca-linkding-supabase`
Motivo de esta versión: el ítem **[REPETIDO]** de la revisión 2 (la verificación de la Tarea 4 era un verde falso) y el resto de ítems abiertos de la revisión 2.

```
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
```

Regla de este plan: **ningún comando de verificación lleva `|| true`, `; true`, `set +e` ni una tubería que oculte el código de salida.** `verificar.sh` registra el código real (sale con él, o con 0 si el comando falló y era el rojo del TDD); un `|| true` convierte cualquier verificación en un verde que no prueba nada. Para las tareas cuyo criterio es «esto está en su sitio», la verificación es una **suite bats**: sale ≠ 0 si algún test falla, y cada test es una aserción concreta sobre el contenido.

## Diagnóstico

Lo que la primera ronda construyó **se conserva**: `deploy/compose.yaml`, `deploy/.env.example`, `deploy/README.md`, `tests/deploy.bats`, `scripts/restore.py`, `scripts/restore_db.py`, `scripts/restore_files.py`, `scripts/ensayo_restauracion.sh`, `catalogo.yaml`, `docs/COOLIFY.md`, `docs/RESTORE.md`, `docs/ACCEPTANCE.md` y el paso de render en `.github/workflows/ci.yml:76-88`. Este plan no rehace nada de eso: **conserva las tareas cumplidas y añade, en cada una, la evidencia o la prueba que faltaba**.

**Punto 1 — la verificación de la Tarea 4 era un verde falso (ítem [REPETIDO], fallado dos veces).**
- `.superpowers/minimax/integ-biblioteca-linkding-supabase/verificacion.txt:358` registra la verificación de la Tarea 4 con el comando `test -f catalogo.yaml && grep -q "deploy/compose.yaml" catalogo.yaml && grep -q "scripts/restore.py" README.md docs/RESTORE.md && grep -q "catalogo.yaml" README.md || true`: el `|| true` del final hace que **la cadena no pueda devolver un código distinto de 0**, y la última comprobación (`grep -q "catalogo.yaml" README.md`) **es falsa**: `README.md` (96 líneas) dice «entrada de catálogo» (línea 39) pero **nunca nombra el archivo `catalogo.yaml`**. Ese `exit=0` no prueba el criterio de aceptación.
- Consecuencia: la Tarea 4 nunca tuvo una verificación que pudiera fallar. La forma correcta de expresar un criterio «está en su sitio» aquí es una **prueba (bats)**, no una línea de shell: la suite sale ≠ 0 si la aserción falla.

**Punto 2 — la mitad de archivos de la restauración no está probada en ningún nivel.**
- `tests/backup_restore.bats:203-214` (test «restore.py con --confirmar restaura base y archivos y deja informe y auditoria») solo comprueba que existan `restore-report.json` y `logs/restore.log`: **los dos los produce también `restore_db.py` solo** (`scripts/restore_db.py:101-104`). Si `restore.py` dejara de llamar a `restore_files.py`, la suite seguiría en verde.
- `tests/stubs/docker:117-124` (rama `tar)` del stub) no lleva ningún contador: la extracción del volumen es invisible para la suite.
- `scripts/ensayo_restauracion.sh` **no llama ni una vez a `filetools`**: no hay `find` sobre el volumen ni antes ni después del respaldo (`scripts/ensayo_restauracion.sh:139-145` y `:160-174` solo miran la base). El «volumen de archivos restaurado» es la mitad del contrato que `restore.py` vino a unificar y no está probada.

**Punto 3 — el ensayo no emite los marcadores que el cierre exige, y compara por conteo.**
- `scripts/ensayo_restauracion.sh:143` imprime `TABLAS_ORIGEN=` y `:172` `TABLAS_DESTINO=`; el cierre exige `ESQUEMA_ORIGEN=` y `ESQUEMA_DESTINO=`.
- `scripts/ensayo_restauracion.sh:180` imprime `HEALTH=%s` con `"${SALUD%% *}"`, que trunca el JSON de `/health` a `HEALTH={"version":`: **`HEALTH=ok` no aparece nunca** en la evidencia (`verificacion.txt:182` y `:355`).
- `scripts/ensayo_restauracion.sh:174` comprueba `[ "$FILAS_DESTINO" = "$FILAS_ORIGEN" ]`: un conteo igual pasaría con **una fila distinta**, no con «la misma fila».

**Punto 4 — `restore.py` no propaga el código de la mitad que falló y su informe no distingue una restauración a medias.**
- `scripts/restore.py:55-57` lanza `RespaldoError(..., 5)` **siempre**: el código real de la mitad solo queda dentro del mensaje. El plan v1 decía «devuelve ese código» (Tarea 2 del plan v1).
- `scripts/restore_db.py:101-102` y `scripts/restore_files.py:56-57` escriben los dos `resultado="restaurado"`: si el proceso muere entre las dos mitades, el informe que queda en disco es **indistinguible** de una restauración completa.

**Punto 5 — falta la evidencia del render y de la resolución de rutas de `deploy/compose.yaml`.**
- `verificacion.txt:1-22` solo tiene los dos `bats` de la Tarea 1: **no hay ninguna corrida del render** que el plan exigía.
- `deploy/compose.yaml:4-5` hace `include: - ../compose.yaml`, y el compose canónico monta rutas relativas (`compose.yaml:18` `./certs`, `./ops`; `compose.yaml:74` `./certs`, `./ops/custom.py`; `compose.yaml:79` `./certs`, `./ops`). Con `-f deploy/compose.yaml`, el **directorio del proyecto** es `deploy/`: si esas rutas se resolvieran contra `deploy/`, en producción se montarían directorios equivocados (`certs/ca.crt` vacío, `ops/custom.py` inexistente) y el arranque fallaría **sin que el render lo delate**. Ninguna evidencia en el repo lo zanja.
- `scripts/coolify-check.sh:19` (`COMPOSES=("compose.yaml")`) tampoco lo comprueba: solo mira el compose de la raíz.

**Punto 6 — falta el rojo de la Tarea 2 y la evidencia del último commit.**
- `verificacion.txt:23` es la primera entrada de la Tarea 2 y ya viene en `rojo=0`: **no hay ninguna corrida en rojo** de esa suite, así que no consta que los tests detecten el defecto que se corrigió.
- `verificacion.txt:229-233` es la última corrida de `gitleaks git` y es de **antes** del commit `537e02d` («31 commits scanned»); el cierre posterior solo corrió `gitleaks detect` sobre el árbol (`verificacion.txt:378-382`, «32 commits scanned»).

**Punto 7 — el CI pasa shellcheck sobre `scripts/*.sh` y nadie lo ha corrido en local.**
- `.github/workflows/ci.yml:103-108` ejecuta `shellcheck -S warning -x` y `bash -n` sobre **todos** los `.sh` de `scripts/`. `scripts/ensayo_restauracion.sh` y el script nuevo de esta versión son `.sh` nuevos: un aviso de shellcheck rompe el job.

**Punto 8 — `docs/ACCEPTANCE.md` se contradice con lo que el ensayo ya probó.**
- `docs/ACCEPTANCE.md:9` sigue listando como pendiente «Backup/restauración en destino nuevo conserva usuarios y marcadores», mientras `:23` afirma que «las filas vuelven».

## Patrones de diseño (Refactoring Guru)

**No.** Son arreglos de causa sobre contratos que ya existen (`scripts/respaldo_contrato.py` define el formato del respaldo, el manifiesto y la auditoría; `scripts/backup.py` y `scripts/check_backup.py` ya cumplen): lo que falta son pruebas, marcadores observables y evidencia. No hay tres casos repetidos ni acoplamiento probado que justifique un patrón.

## Tarea 1: receta de despliegue — conservar lo hecho y añadir el render con evidencia de rutas

**Estado**: se conservan `deploy/compose.yaml` (`:4-5`), `deploy/.env.example` (`:4-14`, once variables sin valor), `deploy/README.md` y `tests/deploy.bats`. **No se reescribe ninguno de los cuatro.**

**Archivos**: `scripts/verificar_receta_deploy.sh` (nuevo, ejecutable, `chmod +x`), `.github/workflows/ci.yml` (modificar **solo** el paso que renderiza `deploy/compose.yaml`).

**Qué cambiar**

1. `scripts/verificar_receta_deploy.sh` (nuevo). Renderiza la receta **como lo hará Coolify** (directorio de trabajo en la raíz del repo + archivo `deploy/compose.yaml`) y comprueba que los montajes se resuelven contra la raíz, no contra `deploy/`:

```bash
#!/usr/bin/env bash
# Renderiza la receta de despliegue (deploy/compose.yaml) y comprueba que las
# rutas relativas del compose incluido se resuelven contra la raiz del
# repositorio, no contra deploy/.
#
# No lee .env reales ni secretos: genera una plantilla con marcadores.
# Uso: bash scripts/verificar_receta_deploy.sh
set -euo pipefail

RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
cd "$RAIZ"

command -v docker >/dev/null 2>&1 || { echo "FALLA: docker no esta instalado" >&2; exit 1; }

ENV_TPL="$(mktemp)"
RENDER="$(mktemp)"
ERR="$(mktemp)"
trap 'rm -f "$ENV_TPL" "$RENDER" "$ERR"' EXIT

# La plantilla: cada valor vacio de deploy/.env.example se sustituye por un
# marcador derivado del nombre de la variable. Nunca se usa un .env real.
awk -F= '/^[A-Za-z_][A-Za-z0-9_]*=[[:space:]]*$/ { printf "%s=placeholder_render_%s\n", $1, tolower($1); next } { print }' deploy/.env.example > "$ENV_TPL"

# 1) El render de Coolify: directorio de trabajo en la raiz del repositorio y
#    el archivo de compose en deploy/compose.yaml.
docker compose --project-directory "$RAIZ" --env-file "$ENV_TPL" \
  -f deploy/compose.yaml config --quiet
echo "RENDER=ok"

# 2) El mismo render en JSON, para leer de donde quedaron los montajes.
docker compose --project-directory "$RAIZ" --env-file "$ENV_TPL" \
  -f deploy/compose.yaml config --format json > "$RENDER"

# 3) Aviso, no fallo, del render sin --project-directory: no es la
#    configuracion de Coolify (alli el directorio de trabajo es la raiz).
if ! docker compose --env-file "$ENV_TPL" -f deploy/compose.yaml config --quiet 2>"$ERR"; then
  echo "AVISO: el render sin --project-directory no es valido aqui: $(cat "$ERR")"
fi

python3 - "$RENDER" "$RAIZ" <<'PY'
import json
import sys

render = json.load(open(sys.argv[1], encoding="utf-8"))
raiz = sys.argv[2].rstrip("/")
malos = []
for nombre, servicio in sorted(render.get("services", {}).items()):
    for volumen in servicio.get("volumes") or []:
        if volumen.get("type") != "bind":
            continue
        origen = volumen.get("source", "")
        if not origen.startswith(raiz + "/"):
            malos.append((nombre, origen, "no esta bajo la raiz del repositorio"))
        elif origen.startswith(raiz + "/deploy/"):
            malos.append((nombre, origen, "se resolvio contra deploy/"))
if malos:
    for nombre, origen, motivo in malos:
        print("FALLA: %s monta %s: %s" % (nombre, origen, motivo), file=sys.stderr)
    sys.exit(1)
for nombre, servicio in sorted(render.get("services", {}).items()):
    for volumen in servicio.get("volumes") or []:
        if volumen.get("type") == "bind":
            print("BIND %s %s" % (nombre, volumen.get("source", "")))
print("RUTAS=ok")
PY
```

2. `.github/workflows/ci.yml`: en el bloque que ya renderiza `deploy/compose.yaml` (líneas 81-85), el render pasa a usar el directorio de trabajo de la raíz, que es como lo hará Coolify:

```yaml
            docker compose --project-directory "$GITHUB_WORKSPACE" --env-file "$TMP_ENV_DEPLOY" -f deploy/compose.yaml config --quiet
```

**Test / verificación**

- rojo: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 1 --rojo 'bash scripts/verificar_receta_deploy.sh'` → el verificador sale **0** (el comando falló porque el script no existía).
- verde (archivo y contrato, ya en verde): `bash $S/verificar.sh integ-biblioteca-linkding-supabase 1 'bats tests/deploy.bats'` → `4 tests, 0 failures`.
- verde (render y rutas): `bash $S/verificar.sh integ-biblioteca-linkding-supabase 1 'bash scripts/verificar_receta_deploy.sh'` → salida esperada, en este orden:
  ```
  RENDER=ok
  BIND preflight <RAIZ>/certs
  BIND preflight <RAIZ>/ops
  BIND app <RAIZ>/certs
  BIND app <RAIZ>/ops/custom.py
  BIND dbtools <RAIZ>/certs
  BIND dbtools <RAIZ>/ops
  RUTAS=ok
  ```
  y código de salida 0. Si el render falla, el script imprime el error literal de `docker compose` y sale ≠ 0: **eso es un hallazgo, no un verde**, y el constructor lo anota en la evidencia tal cual.

**Criterios de aceptación**
1. `deploy/compose.yaml`, `deploy/.env.example` y `deploy/README.md` siguen versionados y sin valores; `tests/deploy.bats` sigue en verde (4/4).
2. El render de `deploy/compose.yaml` con la plantilla de marcadores sale con código 0 y **los montajes del compose canónico quedan bajo la raíz del repositorio**, nunca bajo `deploy/`.
3. La CI renderiza los dos compose; el de `deploy/` con `--project-directory "$GITHUB_WORKSPACE"`.

## Tarea 2: contrato de restauración — probar la mitad de archivos, propagar el código y discriminar el informe

**Estado**: se conservan `scripts/restore.py`, `scripts/restore_db.py`, `scripts/restore_files.py` y las 26 pruebas actuales de `tests/backup_restore.bats` (todas en verde).

**Archivos**: `tests/stubs/docker` (modificar), `tests/ayudante.bash` (modificar), `tests/backup_restore.bats` (modificar: añadir seis pruebas), `scripts/restore.py` (modificar), `scripts/restore_db.py` (modificar), `scripts/restore_files.py` (modificar).

**Qué cambiar**

1. `tests/stubs/docker`: (a) distinguir `tar` de empaquetar y de extraer; (b) contar las extracciones; (c) endurecer la comprobación del destino.
   - En el bucle de argumentos (antes de la rama `-*)`), añadir:
     ```bash
         -xzf) modo_tar=extraer ;;
         -czf) modo_tar=empaquetar ;;
     ```
     y declarar `modo_tar=""` junto a las demás variables del principio (líneas 21-28).
   - En la rama `tar)` (líneas 117-124), al principio:
     ```bash
             if [ "${modo_tar:-}" = "extraer" ]; then
               contador="${STUB_STATE_FILE:-${TMPDIR:-/tmp}/hefesto-stub-state}.tar"
               n=$(cat "$contador" 2>/dev/null || echo 0)
               n=$((n + 1))
               printf '%s' "$n" > "$contador" 2>/dev/null || true
             fi
     ```
   - En la rama `sh)` (líneas 148-167), el patrón del destino pasa a ser **exacto**: el `pg_restore` tiene que apuntar a la base del contenedor, no a una fija:
     ```bash
               *--dbname=\"\$PGDATABASE\"*) ;;
               *)
                 printf 'stub docker: pg_restore sin --dbname="$PGDATABASE": el destino no es la base del contenedor\n' >&2
                 exit 1
                 ;;
     ```

2. `tests/ayudante.bash`: en `preparar_datos`, la línea `rm -f "$STUB_STATE_FILE.psql"` (línea 42) pasa a ser `rm -f "$STUB_STATE_FILE.psql" "$STUB_STATE_FILE.tar"`.

3. `scripts/restore.py`: (a) propaga el código real de la mitad que falló; (b) el informe final dice que es el informe completo.
   - Sustituir el `raise RespaldoError(..., 5)` de `scripts/restore.py:55-57` por:
     ```python
             raise RespaldoError("La restauracion fallo en " + mitad + " (codigo "
                                 + str(proc.returncode) + "): el destino puede quedar "
                                 "a medias, usar un destino nuevo", proc.returncode)
     ```
   - En `escribir_informe(...)` (líneas 58-59), añadir `mitad="completo"`.

4. `scripts/restore_db.py`: el informe de esta mitad se distingue del completo — `resultado="restaurado_base"` y `mitad="db"` (líneas 101-102).

5. `scripts/restore_files.py`: igual, `resultado="restaurado_archivos"` y `mitad="files"` (líneas 56-57).

**Test completo** (añadir al final de `tests/backup_restore.bats`; las 26 actuales no se tocan):

```bats
@test "restore.py restaura la mitad de archivos: extrae el volumen" {
  export STUB_RUNNING=0
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(respaldo_reciente)"
  rm -f "$STUB_STATE_FILE.tar"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  # El stub cuenta las extracciones: si restore.py no llama a restore_files.py,
  # el contador no existe.
  [ -f "$STUB_STATE_FILE.tar" ]
  run cat "$STUB_STATE_FILE.tar"
  [ "$output" -ge 1 ]
}

@test "restore.py no extrae el volumen cuando el destino tiene contenido" {
  export STUB_RUNNING=0
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(respaldo_reciente)"
  rm -f "$STUB_STATE_FILE.tar"
  export STUB_FIND_OUTPUT="dato-previo.txt"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -ne 0 ]
  [ ! -f "$STUB_STATE_FILE.tar" ]
}

@test "restore.py devuelve el codigo de la mitad que fallo" {
  export STUB_RUNNING=0
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(respaldo_reciente)"
  export STUB_FIND_OUTPUT="dato-previo.txt"
  run python3 "$KIT/scripts/restore.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  # restore_files.py aborta con raise SystemExit("Volumen no vacio"): codigo 1.
  # restore.py devuelve ese codigo, no un 5 fijo.
  [ "$status" -eq 1 ]
  [ ! -f "$RESPALDO/restore-report.json" ]
}

@test "el informe de la base dice que es la mitad de la base" {
  export STUB_RUNNING=0
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(respaldo_reciente)"
  run python3 "$KIT/scripts/restore_db.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  run grep -q -F -e '"resultado": "restaurado_base"' "$RESPALDO/restore-report.json"
  [ "$status" -eq 0 ]
}

@test "el informe de los archivos dice que es la mitad de archivos" {
  export STUB_RUNNING=0
  run python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  RESPALDO="$(respaldo_reciente)"
  run python3 "$KIT/scripts/restore_files.py" "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION
  [ "$status" -eq 0 ]
  run grep -q -F -e '"resultado": "restaurado_archivos"' "$RESPALDO/restore-report.json"
  [ "$status" -eq 0 ]
}

@test "el destino de la restauracion es el PGDATABASE del contenedor" {
  # El stub exige --dbname="$PGDATABASE": un destino fijo (postgres,
  # mvp_biblioteca) ni siquiera pasa el stub.
  run grep -q -F -e '--dbname="$PGDATABASE"' "$KIT/scripts/restore_db.py"
  [ "$status" -eq 0 ]
}
```

**Verificación**

- rojo (suite con las pruebas nuevas, antes del código): `bash $S/verificar.sh integ-biblioteca-linkding-supabase 2 --rojo 'bats tests/backup_restore.bats'` → el verificador sale **0** (la suite falla: `not ok` en «restaura la mitad de archivos», «devuelve el codigo de la mitad que fallo», «el informe de la base…» y «el informe de los archivos…»; 32 pruebas, 4 fallos).
- rojo del defecto original (mutación, sin tocar el repo): reintroduce el destino fijo en una **copia temporal** del kit y comprueba que la suite lo detecta:
  `bash $S/verificar.sh integ-biblioteca-linkding-supabase 2 --rojo 'T=$(mktemp -d); mkdir -p "$T/kit"; cp -R scripts tests compose.yaml compose.bootstrap.yaml ops certs "$T/kit/"; if ! sed -i "s/--dbname=\"\$PGDATABASE\"/--dbname=postgres/" "$T/kit/scripts/restore_db.py"; then exit 0; fi; grep -q -- "--dbname=postgres" "$T/kit/scripts/restore_db.py" || exit 0; cd "$T/kit" && bats tests/backup_restore.bats'` → el verificador sale **0** (la suite falla con el destino fijo). Si la mutación no se aplica, el comando sale 0 y el verificador sale 1: **el rojo no se dio por bueno**.
- verde: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 2 'bats tests/backup_restore.bats'` → `32 tests, 0 failures`.
- sintaxis: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 2 'python3 -m py_compile scripts/*.py'` → exit 0.

**Criterios de aceptación**
1. La suite prueba que `restore.py` **extrae el volumen** (contador de extracciones ≥ 1) y que **no lo extrae** cuando el destino tiene contenido.
2. `restore.py` devuelve **el código de la mitad que falló** (1 en el caso del volumen ocupado), no un 5 fijo.
3. El informe de cada mitad lleva su discriminante (`restaurado_base` / `restaurado_archivos`): un informe de una restauración a medias es distinguible del informe completo (`restaurado` + `mitad="completo"`).
4. El stub exige que el destino sea el `PGDATABASE` del contenedor: un destino fijo no pasa la suite.

## Tarea 3: ensayo real — el volumen de archivos, los marcadores y la identidad de la fila

**Estado**: se conserva `scripts/ensayo_restauracion.sh` tal como está (el PostgreSQL efímero, la red con subnet explícita, los dos prefijos de volumen y el `trap` de limpieza **ya funcionan**: `verificacion.txt:263-357`).

**Archivos**: `scripts/ensayo_restauracion.sh` (modificar), `tests/ensayo.bats` (nuevo).

**Qué cambiar**

1. `tests/ensayo.bats` (nuevo): el contrato observable del ensayo, sin Docker. Es el que da el rojo rápido y el que ata los marcadores al script:

```bats
#!/usr/bin/env bats
# Contrato observable del ensayo de restauracion: los marcadores que el cierre
# exige y las comprobaciones que antes no existian.
# No toca Docker: solo lee el script versionado.

load 'ayudante.bash'

@test "el ensayo imprime los marcadores de esquema y de filas" {
  for m in ESQUEMA_ORIGEN ESQUEMA_DESTINO FILAS_ORIGEN FILAS_DESTINO; do
    run grep -q -e "$m" "$RAIZ/scripts/ensayo_restauracion.sh"
    [ "$status" -eq 0 ]
  done
}

@test "el ensayo imprime los marcadores del volumen de archivos" {
  for m in ARCHIVOS_ORIGEN ARCHIVOS_DESTINO; do
    run grep -q -e "$m" "$RAIZ/scripts/ensayo_restauracion.sh"
    [ "$status" -eq 0 ]
  done
  run grep -q -F -e "--entrypoint find filetools" "$RAIZ/scripts/ensayo_restauracion.sh"
  [ "$status" -eq 0 ]
}

@test "el ensayo imprime los marcadores de identidad del marcador sembrado" {
  for m in MARCADOR_ORIGEN MARCADOR_DESTINO USUARIO_DESTINO; do
    run grep -q -e "$m" "$RAIZ/scripts/ensayo_restauracion.sh"
    [ "$status" -eq 0 ]
  done
  run grep -q -F -e "bookmarks_bookmark WHERE title='Ensayo Hefesto'" "$RAIZ/scripts/ensayo_restauracion.sh"
  [ "$status" -eq 0 ]
  run grep -q -F -e "auth_user WHERE username='ensayo'" "$RAIZ/scripts/ensayo_restauracion.sh"
  [ "$status" -eq 0 ]
}

@test "el ensayo solo declara HEALTH=ok cuando el servicio responde" {
  run grep -q -F -e "HEALTH=ok" "$RAIZ/scripts/ensayo_restauracion.sh"
  [ "$status" -eq 0 ]
  run grep -q -F -e "HEALTH=ko" "$RAIZ/scripts/ensayo_restauracion.sh"
  [ "$status" -eq 0 ]
}
```

2. `scripts/ensayo_restauracion.sh`:
   - **Origen** (sustituir las líneas 139-145): los marcadores pasan a `ESQUEMA_*` y se añade la identidad del marcador sembrado.
     ```bash
     ESQUEMA_ORIGEN="$(dc run --rm --no-deps -T dbtools psql -Atc \
       "SELECT count(*) FROM pg_tables WHERE schemaname='public'" | tr -d '[:space:]')"
     FILAS_ORIGEN="$(dc run --rm --no-deps -T dbtools psql -Atc \
       "SELECT count(*) FROM bookmarks_bookmark" | tr -d '[:space:]')"
     MARCADOR_ORIGEN="$(dc run --rm --no-deps -T dbtools psql -Atc \
       "SELECT count(*) FROM bookmarks_bookmark WHERE title='Ensayo Hefesto' AND url='https://ejemplo.invalid/ensayo'" | tr -d '[:space:]')"
     printf 'ESQUEMA_ORIGEN=%s\n' "$ESQUEMA_ORIGEN"
     printf 'FILAS_ORIGEN=%s\n' "$FILAS_ORIGEN"
     printf 'MARCADOR_ORIGEN=%s\n' "$MARCADOR_ORIGEN"
     [ "$FILAS_ORIGEN" -ge 1 ] || fallo "el origen no tiene marcadores: el ensayo no probaria nada"
     [ "$MARCADOR_ORIGEN" = "1" ] || fallo "el origen no tiene el marcador sembrado"
     ```
   - **Volumen de archivos**: antes del respaldo (justo antes del paso 2 del script), medir el volumen de origen:
     ```bash
     # --- Volumen de archivos: se mide ANTES del respaldo para comparar despues.
     listar_archivos() {
       dc run --rm --no-deps -T --entrypoint find filetools /files -mindepth 1 -maxdepth 2 \
         | sed 's|^/files/||' | sort
     }
     ARCHIVOS_ORIGEN="$(listar_archivos | grep -c . || true)"
     printf 'ARCHIVOS_ORIGEN=%s\n' "$ARCHIVOS_ORIGEN"
     [ "$ARCHIVOS_ORIGEN" -ge 1 ] || fallo "el volumen de origen esta vacio: el ensayo no probaria la mitad de archivos"
     if listar_archivos | grep -qx 'secretkey.txt'; then
       :
     else
       fallo "el volumen de origen no tiene secretkey.txt"
     fi
     ```
   - **Destino** (sustituir las líneas 168-174): el conteo de tablas pasa a `ESQUEMA_DESTINO`, y se comprueban la identidad del marcador, el usuario sembrado y el volumen:
     ```bash
     ESQUEMA_DESTINO="$(dc run --rm --no-deps -T dbtools psql -Atc \
       "SELECT count(*) FROM pg_tables WHERE schemaname='public'" | tr -d '[:space:]')"
     FILAS_DESTINO="$(dc run --rm --no-deps -T dbtools psql -Atc \
       "SELECT count(*) FROM bookmarks_bookmark" | tr -d '[:space:]')"
     MARCADOR_DESTINO="$(dc run --rm --no-deps -T dbtools psql -Atc \
       "SELECT count(*) FROM bookmarks_bookmark WHERE title='Ensayo Hefesto' AND url='https://ejemplo.invalid/ensayo'" | tr -d '[:space:]')"
     USUARIO_DESTINO="$(dc run --rm --no-deps -T dbtools psql -Atc \
       "SELECT count(*) FROM auth_user WHERE username='ensayo'" | tr -d '[:space:]')"
     ARCHIVOS_DESTINO="$(listar_archivos | grep -c . || true)"
     printf 'ESQUEMA_DESTINO=%s\n' "$ESQUEMA_DESTINO"
     printf 'FILAS_DESTINO=%s\n' "$FILAS_DESTINO"
     printf 'MARCADOR_DESTINO=%s\n' "$MARCADOR_DESTINO"
     printf 'USUARIO_DESTINO=%s\n' "$USUARIO_DESTINO"
     printf 'ARCHIVOS_DESTINO=%s\n' "$ARCHIVOS_DESTINO"
     [ "$FILAS_DESTINO" = "$FILAS_ORIGEN" ] || fallo "las filas no volvieron (origen $FILAS_ORIGEN, destino $FILAS_DESTINO)"
     [ "$MARCADOR_DESTINO" = "1" ] || fallo "el marcador sembrado no volvio (destino $MARCADOR_DESTINO)"
     [ "$USUARIO_DESTINO" = "1" ] || fallo "el usuario sembrado no volvio (destino $USUARIO_DESTINO)"
     [ "$ARCHIVOS_DESTINO" = "$ARCHIVOS_ORIGEN" ] || fallo "el volumen destino no recupero su contenido (origen $ARCHIVOS_ORIGEN, destino $ARCHIVOS_DESTINO)"
     if listar_archivos | grep -qx 'secretkey.txt'; then
       :
     else
       fallo "el volumen destino no tiene secretkey.txt"
     fi
     ```
   - **Salud** (sustituir las líneas 176-182): `HEALTH=ok` solo si el servicio responde.
     ```bash
     dc up -d app >/dev/null || fallo "el servicio app no levanto sobre la base restaurada"
     esperar 300 "salud del servicio app sobre la base restaurada" salud_app
     if salud_app >/dev/null 2>&1; then
       printf 'HEALTH=ok\n'
     else
       printf 'HEALTH=ko\n'
       fallo "el servicio app no responde /health sobre la base restaurada"
     fi

     printf 'ENSAYO=ok\n'
     ```
   - El marcador `TABLAS_DESTINO_ANTES` (línea 162) pasa a llamarse `ESQUEMA_DESTINO_ANTES`; la comprobación `[ "$ESQUEMA_DESTINO_ANTES" = "0" ]` no cambia.

**Verificación**

- rojo: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 3 --rojo 'bats tests/ensayo.bats'` → el verificador sale **0** (4 pruebas, 4 fallos: los marcadores `ESQUEMA_*`, `ARCHIVOS_*`, `MARCADOR_*`, `USUARIO_*`, `--entrypoint find filetools` y `HEALTH=ok` no están en el script).
- verde (contrato, sin Docker): `bash $S/verificar.sh integ-biblioteca-linkding-supabase 3 'bats tests/ensayo.bats'` → `4 tests, 0 failures`.
- verde (ensayo real): `bash $S/verificar.sh integ-biblioteca-linkding-supabase 3 'out=$(bash scripts/ensayo_restauracion.sh 2>&1); rc=$?; printf "%s\n" "$out"; [ "$rc" -eq 0 ] || exit 1; for m in ESQUEMA_ORIGEN ESQUEMA_DESTINO FILAS_ORIGEN FILAS_DESTINO ARCHIVOS_ORIGEN ARCHIVOS_DESTINO MARCADOR_ORIGEN MARCADOR_DESTINO USUARIO_DESTINO; do printf "%s\n" "$out" | grep -q "^${m}=" || { echo "FALTA el marcador ${m}"; exit 1; }; done; printf "%s\n" "$out" | grep -q "^HEALTH=ok$" || { echo "FALTA HEALTH=ok"; exit 1; }; printf "MARCADORES=ok\n"'` → exit 0 y en la salida, además del ruido de Docker: `ESQUEMA_ORIGEN=21`, `ESQUEMA_DESTINO=21`, `FILAS_ORIGEN=1`, `FILAS_DESTINO=1`, `MARCADOR_ORIGEN=1`, `MARCADOR_DESTINO=1`, `USUARIO_DESTINO=1`, `ARCHIVOS_ORIGEN=<n>`, `ARCHIVOS_DESTINO=<n>` con `ARCHIVOS_ORIGEN = ARCHIVOS_DESTINO ≥ 1`, `HEALTH=ok`, `ENSAYO=ok`.
- sintaxis (lo que corre la CI, `.github/workflows/ci.yml:103-108`): `bash $S/verificar.sh integ-biblioteca-linkding-supabase 3 'find scripts -name "*.sh" -print0 | xargs -0 -r shellcheck -S warning -x && find scripts -name "*.sh" -print0 | xargs -0 -r -n1 bash -n'` → exit 0.

**Criterios de aceptación**
1. El ensayo **comprueba el volumen de archivos**: mide el origen antes del respaldo, mide el destino después de la restauración, exige que coincidan y que `secretkey.txt` esté en los dos.
2. La salida del ensayo lleva `ESQUEMA_ORIGEN=`, `ESQUEMA_DESTINO=`, `FILAS_ORIGEN=`, `FILAS_DESTINO=`, `HEALTH=ok` (y `ARCHIVOS_*`, `MARCADOR_*`, `USUARIO_*`).
3. El ensayo comprueba **la misma fila** (título y URL) y el usuario sembrado, no solo el conteo.
4. El servicio `app` queda sano sobre la base restaurada, y si no puede completarse el ensayo sale ≠ 0 con el error literal: no hay verde falso.

## Tarea 4: catálogo y documentación — la verificación pasa a ser una prueba propia (reescrita)

**Por qué se reescribe**: en la ronda 1 y en la ronda 2 este criterio se dio por cumplido con una línea de shell terminada en `|| true`, que **no puede fallar** (`verificacion.txt:358`), y con una comprobación que además era falsa (`README.md` no nombra `catalogo.yaml`). La forma nueva es otra: **el criterio se expresa como una suite bats** (`tests/catalogo.bats`), con su propio ciclo rojo → verde. Una suite no tiene forma de devolver un verde sin comprobar nada: si una aserción falla, `bats` sale ≠ 0 y el verificador registra ese código.

**Estado**: se conservan `catalogo.yaml`, `README.md`, `docs/RESTORE.md` y `docs/ACCEPTANCE.md` con su contenido actual; solo cambian los puntos que la prueba nueva exige.

**Archivos**: `tests/catalogo.bats` (nuevo), `README.md` (modificar una frase), `docs/ACCEPTANCE.md` (modificar dos puntos).

**Qué cambiar**

1. `tests/catalogo.bats` (nuevo):

```bats
#!/usr/bin/env bats
# Contrato del catalogo y de la documentacion del kit.
# No toca Docker, ni el .env real, ni secretos: solo lee archivos versionados.

load 'ayudante.bash'

@test "catalogo.yaml declara las claves del formato de la ola del 5-dic" {
  [ -f "$RAIZ/catalogo.yaml" ]
  for clave in "kit:" "producto:" "estado:" "url:" "recipe:"; do
    run grep -q -e "^${clave}" "$RAIZ/catalogo.yaml"
    [ "$status" -eq 0 ]
  done
}

@test "catalogo.yaml apunta a una receta que existe en el repo" {
  run grep -q -e "^  compose: deploy/compose.yaml$" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q -e "^  env: deploy/.env.example$" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q -e "^  readme: deploy/README.md$" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  [ -f "$RAIZ/deploy/compose.yaml" ]
  [ -f "$RAIZ/deploy/.env.example" ]
  [ -f "$RAIZ/deploy/README.md" ]
}

@test "catalogo.yaml declara el orden de instalacion y el contrato de respaldo" {
  run grep -q -e "^  orden:" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q -e "sql/01-supabase-app.sql" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q -e "^  restauracion: scripts/restore.py$" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q -e "^  comprobacion: scripts/check_backup.py$" "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  [ -f "$RAIZ/scripts/restore.py" ]
  [ -f "$RAIZ/scripts/check_backup.py" ]
}

@test "el README nombra el archivo del catalogo" {
  # Sin el nombre del archivo no se sabe donde esta la entrada de catalogo:
  # una comprobacion que buscara la palabra "catalogo" sola seria falsa.
  run grep -q -F -e "catalogo.yaml" "$RAIZ/README.md"
  [ "$status" -eq 0 ]
}

@test "el README y la guia de restauracion usan el comando unico" {
  run grep -q -F -e "scripts/restore.py" "$RAIZ/README.md"
  [ "$status" -eq 0 ]
  run grep -q -F -e "scripts/restore.py" "$RAIZ/docs/RESTORE.md"
  [ "$status" -eq 0 ]
  run grep -q -F -e "CONFIRMAR_RESTAURACION" "$RAIZ/docs/RESTORE.md"
  [ "$status" -eq 0 ]
}

@test "la aceptacion no lista como pendiente lo que el ensayo ya cubre" {
  # El ensayo restaura el usuario y el marcador sembrados sobre una base
  # vacia: ese punto no puede seguir en la lista de pendientes.
  run grep -q -F -e "conserva usuarios y marcadores" "$RAIZ/docs/ACCEPTANCE.md"
  [ "$status" -ne 0 ]
  run grep -q -F -e "scripts/ensayo_restauracion.sh" "$RAIZ/docs/ACCEPTANCE.md"
  [ "$status" -eq 0 ]
}
```

2. `README.md`: en el párrafo que empieza por «Estado: receta de despliegue» (línea 39), al final del párrafo, añadir la frase exacta:
   ```
   Entrada de catálogo: `catalogo.yaml`.
   ```
   (con el nombre del archivo en comillas invertidas). No se toca ninguna otra línea del README.

3. `docs/ACCEPTANCE.md`: **borrar** el punto de la lista de pendientes
   `- Backup/restauración en destino nuevo conserva usuarios y marcadores.` (línea 9)
   y añadir en la sección «Cubierto por el ensayo local (scripts/ensayo_restauracion.sh)» el punto:
   ```
   - `scripts/restore.py` devuelve el usuario y el marcador sembrados, con su
     identidad, y el volumen de archivos con su contenido;
   ```
   La redacción nueva **no** puede contener la frase «conserva usuarios y marcadores» (es lo que comprueba la prueba). Los demás puntos de las dos listas no se tocan.

**Verificación**

- rojo: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 4 --rojo 'bats tests/catalogo.bats'` → el verificador sale **0** (6 pruebas, **2 fallos**: «el README nombra el archivo del catalogo» y «la aceptacion no lista como pendiente lo que el ensayo ya cubre»).
- verde: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 4 'bats tests/catalogo.bats'` → `6 tests, 0 failures`.
- verde (criterio completo, sin `|| true`): `bash $S/verificar.sh integ-biblioteca-linkding-supabase 4 'test -f catalogo.yaml && grep -q "deploy/compose.yaml" catalogo.yaml && grep -q "scripts/restore.py" README.md docs/RESTORE.md && grep -q "catalogo.yaml" README.md'` → exit 0. **Este comando va sin `|| true`: si algo no está, sale ≠ 0 y la evidencia lo enseña.**

**Criterios de aceptación**
1. `tests/catalogo.bats` existe y sus seis pruebas pasan; la suite es la verificación de la tarea y puede fallar.
2. `README.md` nombra el archivo `catalogo.yaml` y el comando único `scripts/restore.py`.
3. `docs/ACCEPTANCE.md` ya no lista como pendiente la restauración en destino nuevo, y dice qué cubre el ensayo y qué sigue pendiente (la instancia real en Coolify).
4. La verificación de la tarea **no** lleva `|| true`: su código de salida es el del comando.

## Tarea 5: estado del despliegue — conservar lo escrito y verificarlo sin `|| true`

**Estado**: se conservan `docs/COOLIFY.md` (ya escrito: `api/health` → 200, `~/.config/hefesto/coolify-token` inexistente, `~/.local/state/hefesto-mvps/apps.tsv` inexistente, el kit en el registro de apps, y la conclusión «**El kit no está desplegado.**»), `catalogo.yaml:16-19` (`coolify.estado: no_verificado`) y `README.md:50`.

**Archivos**: `docs/COOLIFY.md` (sin cambios), `catalogo.yaml` (sin cambios), `README.md` (sin cambios). **Si todo cuadra, esta tarea no escribe nada**: se verifica.

**Verificación**

- verde: `bash $S/verificar.sh integ-biblioteca-linkding-supabase 5 'test -f docs/COOLIFY.md && grep -q "api/health" docs/COOLIFY.md && grep -q "coolify-token" docs/COOLIFY.md && grep -q "no desplegado" docs/COOLIFY.md && grep -q "no_verificado" catalogo.yaml && grep -q "no desplegado" README.md'` → exit 0. Sin `|| true`: si el documento pierde cualquiera de esos puntos, la verificación falla.

**Criterios de aceptación**
1. `docs/COOLIFY.md` dice qué se verificó (el panel responde) y qué no (sin token no se puede listar la API), con el error literal, y concluye que el kit **no está desplegado**.
2. `catalogo.yaml` y `README.md` no contradicen ese estado.

## Tarea 6: cierre — suites completas, sintaxis y escáneres sobre el último commit

**Estado**: se conservan `.gitleaks.toml` (arreglado en `537e02d`), `scripts/backup.py` y `scripts/check_backup.py` (no se tocan).

**Archivos**: ninguno nuevo; solo el commit final.

**Qué hacer**

1. `git commit --only -- <rutas>` de los archivos de las tareas 1 a 5, **antes** de los escáneres: `gitleaks git` tiene que escanear el commit nuevo, no el anterior.
2. Correr los comandos de verificación, uno por uno, con `verificar.sh … final`.

**Verificación**

- suites: `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'bats tests/'` → `40 tests, 0 failures` (26 de respaldo + 6 de catálogo + 4 de ensayo + 4 de despliegue).
- sintaxis: `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'python3 -m py_compile scripts/*.py && find scripts -name "*.sh" -print0 | xargs -0 -r shellcheck -S warning -x && find scripts -name "*.sh" -print0 | xargs -0 -r -n1 bash -n'` → exit 0.
- secretos (árbol e historial, **después** del commit final): `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'gitleaks detect --source . --no-banner --redact'` → exit 0 y `gitleaks git --redact --no-banner` → exit 0.
- escáneres estáticos: `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'red-team-fuzzer .'` → exit 0 y `bash $S/verificar.sh integ-biblioteca-linkding-supabase final 'universal-pattern-detector --with-semgrep .'` → exit 0.

**Criterios de aceptación**
1. `bats tests/` entero en verde.
2. `py_compile`, `shellcheck -S warning -x` y `bash -n` sin errores sobre `scripts/`.
3. `gitleaks detect` y `gitleaks git` en verde **después** del commit final (el historial escaneado incluye el commit nuevo).
4. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` en verde.

## Cambios al plan

Ninguno de los criterios de aceptación de las tareas ya cumplidas se relaja ni se elimina. Los cambios son de **método** o son **criterios nuevos, más fuertes**:

1. **Tarea 4 (el ítem [REPETIDO]) — método, más fuerte.** La verificación deja de ser la línea `test -f … || true` y pasa a ser `tests/catalogo.bats`, una suite con seis aserciones y su propio rojo → verde. El criterio «la Tarea 4 tiene verificación en verde» se cumple ahora de verdad: el comando puede fallar y, si falla, la entrega se rechaza. Se **añaden** dos aserciones que antes no existían (`README.md` nombra `catalogo.yaml`; `docs/ACCEPTANCE.md` no lista como pendiente lo que el ensayo cubre).
2. **Tarea 2 — se hace explícito un criterio que la implementación incumplía.** El plan v1 ya decía que `restore.py` devuelve «ese código» (el de la mitad que falló); la implementación devolvía siempre 5. El criterio no cambia: cambia la implementación, y ahora hay una prueba que lo fija (`[ "$status" -eq 1 ]`).
3. **Tarea 2 — criterio nuevo (más fuerte).** El informe de cada mitad lleva discriminante (`restaurado_base` / `restaurado_archivos`), para que un informe de una restauración a medias no se pueda leer como restauración completa. No se elimina ningún criterio del plan v1.
4. **Tarea 3 — marcadores nuevos (más fuerte).** Se conservan `ESQUEMA_ORIGEN=`, `ESQUEMA_DESTINO=`, `FILAS_ORIGEN=`, `FILAS_DESTINO=` y `HEALTH=ok` exigidos por el plan v1, y se **añaden** `ARCHIVOS_ORIGEN=`, `ARCHIVOS_DESTINO=`, `MARCADOR_ORIGEN=`, `MARCADOR_DESTINO=`, `USUARIO_DESTINO=`.
5. **Tarea 1 — el render de `deploy/` cambia de invocación.** El comando canónico pasa a llevar `--project-directory "$RAIZ"` (es como lo ejecuta Coolify, con el repositorio como directorio de trabajo) y la CI hace lo mismo. Sin eso, el render local y el de Coolify no son la misma configuración. El criterio (los montajes bajo la raíz del repo) no cambia: se explicita.
6. **Desviaciones preexistentes que se documentan, no se corrigen** (ya vienen del código en verde y fueron aceptadas en la ronda 1): el stub usa `STUB_PSQL_OUT_AFTER_POR_DEFECTO:-1` en vez de `STUB_PSQL_OUT` (`tests/stubs/docker:182`), y el ensayo usa **dos** prefijos de volumen (origen y destino) en vez de uno, justificado por la exigencia de destino vacío y con limpieza en el `trap`.

## Fuera de alcance

- **No** tocar `compose.yaml` de la raíz ni `compose.bootstrap.yaml`: el compose canónico se queda donde está y `deploy/` lo incluye.
- **No** tocar `ops/`, `sql/`, `certs/`, `examples/`, `docs/POLITICA-DATOS-PERSONALES.md`, `docs/SOURCES.md`, `docs/PRODUCTO.md`, `docs/INTEGRACIONES.md`, `docs/CONTRATO-RESPALDO.md`.
- **No** reescribir `scripts/respaldo_contrato.py`: el contrato normativo ya está; se le pide que se respete, no que se amplíe.
- **No** cambiar `scripts/backup.py` ni `scripts/check_backup.py`: ya cumplen el contrato y su suite está en verde.
- **No** tocar los 26 tests actuales de `tests/backup_restore.bats` ni los 4 de `tests/deploy.bats`: solo se añaden.
- **No** publicar nada: nada de `git push`, PR ni merge (los hace el coordinador).
- **No** desplegar en Coolify ni tocar el panel: la Tarea 5 es **verificar o documentar**, no publicar.
- **No** tocar los kits vecinos ni otros repos.
- **No** agregar Redis: este kit no lo usa.
- **No** cambiar `scripts/coolify-check.sh` para que inspecte `deploy/compose.yaml` (`scripts/coolify-check.sh:19`): la comprobación de la receta entra por `scripts/verificar_receta_deploy.sh`, que además comprueba las rutas resueltas, algo que `coolify-check.sh` no hace. Anotado como observación de la revisión 2, no bloqueante.
- **No** cambiar el campo `destino` de los informes (que hoy es la raíz del kit) para que diga la base y el volumen concretos: el plan v1 no lo exigía y hacerlo obligaría a los scripts a leer el `.env` (que el contrato trata como material sensible). Anotado como observación de la revisión 2, no bloqueante.

## Docker permitido

Solo para el ensayo real de la Tarea 3, y solo estas imágenes:

- `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24` (servidor efímero `pg` del ensayo, y cliente `dbtools`/`filetools` del compose).
- `sissbruecker/linkding:1.47.0@sha256:e35cb50e0581178f245125ffaa909c565416c94c9f22ace305a7d234a4345522` (servicio `app` del compose).

Alcance: un directorio temporal, prefijos de volumen propios del ensayo, `docker compose up/down` de ese directorio, `docker network create/rm` con subnet explícita (los pools de direcciones por defecto de la máquina están agotados) y nada más. Nada de Coolify, nada de red pública, nada de los volúmenes reales del kit, nada de otros repos. El render de la Tarea 1 usa solo `docker compose config`, que no crea ningún contenedor.

## Nota de sellado

Este plan se sella con `ARQ_CRITICA_PLAN=0` porque la tarea que lo pide prohíbe llamar a Copilot, a agy y a Claude, y la cadena de críticos por defecto es `copilot → deepseek → opus`: no hay crítico disponible que no rompa esa regla.

El plan tampoco salió de `claude-arquitecto.sh planificar`: en esta máquina ese comando falla con el error literal `claude-arquitecto: consultar falló (rc=1)` (el proveedor MiniMax de la cadena responde `[claude-code:unrecognized_model] {"model":"MiniMax-M3"}`), así que el plan se escribió a mano para este kit. Esta versión es la **v2**: conserva lo construido y cumple lo que la revisión 2 dejó abierto, en particular el ítem **[REPETIDO]** de la Tarea 4, cuya verificación deja de ser una línea de shell con `|| true` y pasa a ser una suite bats con rojo y verde propios.

PLAN_LISTO
