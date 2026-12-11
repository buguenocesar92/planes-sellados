# Plan: integración del kit `hefesto-monitor-uptime-kuma` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A». Escrito a la
medida del kit (9-dic) a partir de la plantilla validada `integ-diagnostico-red-openspeedtest` (12 rondas de crítica
externa). El kit despliega Uptime Kuma 2.5.6-slim con **SQLite dentro de un volumen Docker** (`data:/app/data`), sin base de
datos aparte. Este plan lo deja en el estado de cierre del grupo A: receta y su contrato, respaldo **probado** restaurando
sobre un volumen vacío, secretos limpios, entrada de catálogo y CI. Base de la rama: `hefesto/main` (HEAD ee932c8).

## Diagnóstico

Hechos del kit (medidos el 9-dic sobre `hefesto/main`):
- `compose.yaml`: `name: ${COMPOSE_PROJECT_NAME:?…}` (`:1`); un servicio `kuma`, imagen
  `louislam/uptime-kuma:2.5.6-slim@sha256:5db97dbb…` (`:4`); volumen `data:/app/data` (`:11`) con
  `name: ${DATA_VOLUME:?…}` (`:26`). Sin `ports:`. Variables obligatorias: `COMPOSE_PROJECT_NAME` y `DATA_VOLUME`.
- `scripts/coolify-check.sh:13` valida `COMPOSE_FILE="$REPO_ROOT/compose.yaml"`: **Coolify despliega el `compose.yaml` de la raíz.**
- `scripts/configure.py <slug>` crea `.env` (0600, sin sobrescribir) con esas dos variables (`configure.py:8-11`).
- `scripts/backup.py`: exige `.env` y `kuma` en marcha (`:7,10-11`); detiene `kuma`, vuelca `/app/data` a
  `backups/<fecha>/data.tar.gz` con `docker compose run --entrypoint tar` (`:16-18`), exige que el tar tenga `kuma.db`
  (`:19-20`), copia `compose.yaml` y `.env` (`:21`), escribe `SHA256SUMS` y `manifest.json` con `software`, `version`
  `2.5.6`, `database` `sqlite`, `sha256` y `status` (`:22-24`) y vuelve a arrancar `kuma` (`:26`). Imprime una línea propia.
- `scripts/restore.py <respaldo>`: exige `.env` (`:8`); valida status, versión y sha256 (`:11-12`) y rutas del tar
  (`:13-17`); falla si `kuma` está en marcha (`:19-20`) o si el volumen no está vacío (`:22-23`); extrae y NO arranca el
  servicio (`:25-26`). Imprime una línea propia. No hay `check_backup.py`: la verificación de integridad está en `restore.py`.
- `.env.example` raíz trae valores de demo (`:2-3`).
- No hay `tests/`, `catalogo.yaml`, `VALIDACION.txt`, `.github/workflows/` ni `.gitleaks.toml`.
- Licencia: Uptime Kuma es MIT (`README.md:71`); upstream `https://github.com/louislam/uptime-kuma`.

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando corre desde la raíz del worktree git `/home/cesar/ai-worktrees/hefesto-monitor-uptime-kuma-integ`.
- `deploy/README.md` debe contener literalmente: `compose.bootstrap.yaml`, `túnel SSH`, `scripts/configure.py`, `scripts/backup.py`, `scripts/restore.py`,
  `kuma.db`, `volumen vacío`, `cifrado fuera del host` y `administrador` (lo comprueba el test de la Tarea 1).
- `<FECHA>` = la fecha real del día en que corre el ensayo (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Receta de despliegue, un script de ensayo lineal, tests bats, una entrada YAML y un workflow; no
hay jerarquías ni variantes de comportamiento en código propio que un patrón ordene.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 2) y para `docker compose … config` (Tarea 1):
- en el Xeon el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-monitor-uptime-kuma -- bash tests/ensayo-restauracion.sh`;
  en la CI de GitHub (runner efímero, sin carga-segura) corre directo con `bash tests/ensayo-restauracion.sh` (Tarea 4, paso 6);
- proyecto y volumen propios y efímeros (`COMPOSE_PROJECT_NAME=ensayo-kuma-$$`, `DATA_VOLUME=ensayo-kuma-$$-data`),
  eliminados en el `trap` con `docker compose down -v` sobre ESE proyecto; nunca `docker ps -a/rm/stop/prune` ajenos;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`. La única red es la descarga de la imagen fijada por digest.

## Tarea 1: Receta de despliegue y su contrato

La receta es el `compose.yaml` de la raíz (lo que valida `coolify-check.sh`; no se crea `deploy/compose.yaml`).
Archivos:
- `.env.example` (raíz): exactamente dos líneas, `COMPOSE_PROJECT_NAME=` y `DATA_VOLUME=`; el comentario de la línea 1 se
  conserva como comentario (`# Generar con scripts/configure.py. Un nombre distinto por cliente.`).
- `deploy/README.md` (crear): instalación (`python3 scripts/configure.py <cliente>`; en Coolify las dos variables se cargan
  en la UI; el administrador se crea ANTES de publicar el dominio con el arranque privado del kit: `compose.bootstrap.yaml`
  sobre el MISMO volumen, accedido por túnel SSH, tal como lo describen `README.md:18-21` y `docs/COOLIFY.md`; luego se
  detiene el bootstrap y Coolify levanta `compose.yaml` con el mismo `DATA_VOLUME`); qué se respalda (todo `/app/data`, con
  `kuma.db`, más `compose.yaml` y `.env`); cada cuánto (diario y antes de actualizar); cómo se restaura (instancia nueva con
  `configure.py`, volumen vacío, `restore.py <respaldo>`, arrancar a mano); y el **límite**: el respaldo exige detener
  `kuma` unos segundos y contiene `.env` y la base con credenciales de notificación: se guarda cifrado fuera del host.
- `tests/receta.bats` (crear), completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "la receta es el compose.yaml de la raíz, el mismo que valida coolify-check" {
  [ -f "$RAIZ/compose.yaml" ] && [ ! -e "$RAIZ/deploy/compose.yaml" ]
  grep -qxF 'COMPOSE_FILE="$REPO_ROOT/compose.yaml"' "$RAIZ/scripts/coolify-check.sh"
}
@test ".env.example declara solo los nombres obligatorios, sin valores" {
  [ "$(cat "$RAIZ/.env.example")" = "$(printf '# Generar con scripts/configure.py. Un nombre distinto por cliente.\nCOMPOSE_PROJECT_NAME=\nDATA_VOLUME=')" ]
}
@test ".env.example declara toda variable obligatoria de compose.yaml" {
  vars="$(grep -oE '\$\{[A-Za-z_][A-Za-z0-9_]*(:\?|\?|\})' "$RAIZ/compose.yaml" | sed -E 's/^\$\{([A-Za-z0-9_]+).*/\1/' | sort -u)"
  [ "$vars" = "$(printf 'COMPOSE_PROJECT_NAME\nDATA_VOLUME')" ]
}
@test "compose.yaml renderiza con la plantilla, conserva la imagen por digest y no publica puertos" {
  T="$(mktemp)"; sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)$/\1placeholder/' "$RAIZ/.env.example" > "$T"
  run docker compose --env-file "$T" -f "$RAIZ/compose.yaml" config
  rm -f "$T"
  [ "$status" -eq 0 ]
  [ "$(grep -oE 'image: \S+' <<<"$output")" = "$(grep -oE 'image: \S+' "$RAIZ/compose.yaml")" ]
  grep -qE 'image: .+@sha256:[0-9a-f]{64}' <<<"$output"
  ! grep -qE '^[[:space:]]+ports:' <<<"$output"
}
@test "deploy/README.md documenta instalación, respaldo, restauración y su límite" {
  f="$RAIZ/deploy/README.md"; [ -f "$f" ]
  for x in 'compose.bootstrap.yaml' 'túnel SSH' 'scripts/configure.py' 'scripts/backup.py' 'scripts/restore.py' 'kuma.db' 'volumen vacío' 'cifrado fuera del host' 'administrador'; do
    grep -qF "$x" "$f" || { echo "falta: $x"; false; }
  done
}
@test "coolify-check pasa" {
  run bash "$RAIZ/scripts/coolify-check.sh"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-monitor-uptime-kuma 1 'bats tests/receta.bats'` → sale 0.

## Tarea 2: Respaldo probado restaurando sobre un volumen vacío

Archivos: `tests/ensayo-restauracion.sh` (crear); `VALIDACION.txt` (crear, una línea, ver abajo). No se modifica ningún
`scripts/*.py`: el contrato del kit es el del Diagnóstico. Cambiarlo queda fuera de alcance.
El ensayo (bash, `set -euo pipefail`), con un `trap` que hace `docker compose down -v` del proyecto del ensayo y borra su
carpeta temporal. Los scripts del kit imprimen su propio texto: el ensayo los corre con stdout a `/dev/null` (stderr se
conserva). Cada línea del contrato se imprime SOLO después de su comprobación; una comprobación fallida sale 1 sin imprimirla.
1. `T=$(mktemp -d)`; crea `$T/kit` y copia del árbol de trabajo (`cp -p`, conservando rutas) SOLO `compose.yaml` y
   `scripts/`. Escribe `$T/kit/.env` (modo 0600) con `COMPOSE_PROJECT_NAME=ensayo-kuma-$$` y `DATA_VOLUME=ensayo-kuma-$$-data`.
   Todos los `docker compose` del ensayo corren con `--project-directory "$T/kit"`.
2. `docker compose up -d kuma` y espera (máximo 180 s, sondeo cada 3 s con `docker compose exec -T kuma test -f /app/data/kuma.db`)
   a que exista `kuma.db`.
3. Siembra 1 archivo testigo: `docker compose exec -T kuma sh -c 'printf %s "$1" > /app/data/ensayo-testigo.txt' _ "<32 hex aleatorios>"`.
   Imprime `seeded_files=1`.
4. `python3 "$T/kit/scripts/backup.py"`; el respaldo es el único directorio de `$T/kit/backups/`. Comprueba con Python
   (`tarfile`) que `data.tar.gz` contiene `./kuma.db` y `./ensayo-testigo.txt`, y guarda el sha256 de cada archivo regular
   del tar. Imprime `backed_files=<n>` (n = archivos regulares del tar).
5. `docker compose down -v` (borra el volumen). Comprueba que `docker volume inspect "ensayo-kuma-$$-data"` sale distinto
   de 0 (el volumen ya no existe). Imprime `volume_after_drop=0`.
6. `python3 "$T/kit/scripts/restore.py" <respaldo>` debe salir 0 (el volumen se recrea vacío y `kuma` está detenido).
7. Comprueba el contenido restaurado sin arrancar `kuma`: `docker compose run --rm --no-deps -T --user 0:0 --entrypoint sh kuma
   -c 'cd /app/data && find . -type f -exec sha256sum {} +'` y compara con los sha256 del paso 4: el mismo conjunto de rutas y
   los mismos hashes. Imprime `restored_files=<n> (data)`, con el mismo n del paso 4. Comprueba además que el testigo tiene
   el contenido sembrado. Imprime `witness_restored=1`.
8. Vuelve a correr `restore.py <respaldo>` sobre el volumen ya restaurado: debe salir distinto de 0 (volumen no vacío).
   Imprime `existing_dest_rejected=1`.
Las líneas, exactamente en este orden: `seeded_files=1`, `backed_files=<n>`, `volume_after_drop=0`, `restored_files=<n> (data)`,
`witness_restored=1`, `existing_dest_rejected=1`, con el mismo `<n>` en las dos.
`VALIDACION.txt`: una línea `<FECHA>: ensayo de restauración (tests/ensayo-restauracion.sh): <las 6 líneas reales separadas por espacio>.`
Verificación (autocontenida):
`bash $S/verificar.sh integ-monitor-uptime-kuma 2 'O=$(mktemp); /home/cesar/bin/carga-segura ensayo-hefesto-monitor-uptime-kuma -- bash tests/ensayo-restauracion.sh > "$O"; rc=$?; cat "$O"; grep -qxE "seeded_files=1" "$O" && n=$(sed -nE "s/^backed_files=([0-9]+)$/\1/p" "$O") && [ "${n:-0}" -ge 2 ] && diff <(printf "seeded_files=1\nbacked_files=$n\nvolume_after_drop=0\nrestored_files=$n (data)\nwitness_restored=1\nexisting_dest_rejected=1\n") "$O" && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-monitor-uptime-kuma 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && grep -qE "^20[0-9]{2}-[0-9]{2}-[0-9]{2}: ensayo de restauración \(tests/ensayo-restauracion.sh\): seeded_files=1 backed_files=[0-9]+ volume_after_drop=0 restored_files=[0-9]+ \(data\) witness_restored=1 existing_dest_rejected=1\.$" VALIDACION.txt'` → sale 0.

## Tarea 3: Entrada de catálogo

Archivo: `catalogo.yaml` (crear), con exactamente estas claves; `<FECHA>` y `<n>` son los del ensayo real:
```yaml
id: hefesto-monitor-uptime-kuma
nombre: Hefesto Monitor de Disponibilidad
categoria: monitoreo
software:
  nombre: Uptime Kuma
  version: 2.5.6-slim
  imagen: <la línea image de compose.yaml:4, entera, sin «image: »>
  upstream: https://github.com/louislam/uptime-kuma
  licencia: MIT
receta:
  compose: compose.yaml
  instrucciones: deploy/README.md
  variables_ejemplo: .env.example
respaldo:
  alcance: volumen data (/app/data completo, con kuma.db SQLite) más compose.yaml y .env
  scripts: [scripts/backup.py, scripts/restore.py]
  limite: detiene kuma durante el volcado; el respaldo contiene .env y credenciales de notificación; guardarlo cifrado fuera del host
  ensayo: tests/ensayo-restauracion.sh
  ensayo_resultado: "seeded_files=1 backed_files=<n> volume_after_drop=0 restored_files=<n> (data) witness_restored=1 existing_dest_rejected=1, <FECHA>"
despliegue:
  plataforma: coolify
  estado: no-desplegado
  url: null
  verificado: "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"
```
Añade a `tests/receta.bats`:
```bash
@test "catalogo.yaml es YAML válido y declara exactamente lo del kit" {
  run python3 - "$RAIZ" <<'PY'
import re, sys, yaml, pathlib
r = pathlib.Path(sys.argv[1]); c = yaml.safe_load((r / "catalogo.yaml").read_text())
img = re.findall(r"^\s*image:\s*(\S+)", (r / "compose.yaml").read_text(), re.M)
s, b, d = c["software"], c["respaldo"], c["despliegue"]
assert set(c) == {"id", "nombre", "categoria", "software", "receta", "respaldo", "despliegue"}
assert (c["id"], c["nombre"], c["categoria"]) == ("hefesto-monitor-uptime-kuma", "Hefesto Monitor de Disponibilidad", "monitoreo")
assert s == {"nombre": "Uptime Kuma", "version": "2.5.6-slim", "imagen": img[0], "upstream": "https://github.com/louislam/uptime-kuma", "licencia": "MIT"}
assert c["receta"] == {"compose": "compose.yaml", "instrucciones": "deploy/README.md", "variables_ejemplo": ".env.example"}
assert set(b) == {"alcance", "scripts", "limite", "ensayo", "ensayo_resultado"}
assert b["scripts"] == ["scripts/backup.py", "scripts/restore.py"] and b["ensayo"] == "tests/ensayo-restauracion.sh"
assert b["alcance"] == "volumen data (/app/data completo, con kuma.db SQLite) más compose.yaml y .env"
assert b["limite"] == "detiene kuma durante el volcado; el respaldo contiene .env y credenciales de notificación; guardarlo cifrado fuera del host"
m = re.fullmatch(r"seeded_files=1 backed_files=(\d+) volume_after_drop=0 restored_files=(\d+) \(data\) witness_restored=1 existing_dest_rejected=1, (\d{4}-\d{2}-\d{2})", b["ensayo_resultado"])
assert m and m.group(1) == m.group(2)
v = (r / "VALIDACION.txt").read_text().strip().splitlines()[-1]
assert v == f"{m.group(3)}: ensayo de restauración (tests/ensayo-restauracion.sh): {b['ensayo_resultado'].rsplit(', ', 1)[0]}.", v
assert d == {"plataforma": "coolify", "estado": "no-desplegado", "url": None, "verificado": "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"}
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-monitor-uptime-kuma 3 'bats tests/receta.bats'` → sale 0.

## Tarea 4: CI y secretos

Archivo: `.github/workflows/ci.yml` (crear; no hay ningún workflow). Un solo job `validar` en `ubuntu-latest`,
`permissions: contents: read` a nivel de workflow, disparado en `push` y `pull_request`. Acciones: `actions/checkout@v4` con `fetch-depth: 0`
(gitleaks revisa todo el historial) y `actions/setup-python@v5` con `python-version: "3.12"`. Pasos, en este orden:
1. `sudo apt-get install -y bats shellcheck jq` y `pip install pyyaml==6.0.3`.
2. Instalar gitleaks 8.18.4 en un solo `run` con `set -euo pipefail`:
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt`,
   `grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256`,
   `test "$(wc -l < gitleaks.sha256)" -eq 1`, `sha256sum -c gitleaks.sha256`, `tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks`,
   `sudo install -m 0755 gitleaks /usr/local/bin/gitleaks` y `gitleaks version`.
3. `bash -n` y `shellcheck -S warning` sobre `tests/*.sh` y `scripts/*.sh`.
4. `python3 -m py_compile scripts/*.py`.
5. `bats tests/receta.bats` (incluye render, coolify-check y catálogo).
6. `bash tests/ensayo-restauracion.sh` (el runner de GitHub tiene Docker; descarga solo la imagen fijada).
7. `gitleaks detect --source . --no-banner --redact`.
Sin trivy (no existe job que conservar; añadirlo queda fuera de alcance). Sin `.gitleaks.toml` salvo falso positivo real
(solo `[allowlist]` con la ruta exacta y el motivo).
Añade a `tests/receta.bats`:
```bash
@test "el workflow es YAML válido, de solo lectura, y corre receta, ensayo y gitleaks verificado" {
  run python3 - "$RAIZ/.github/workflows/ci.yml" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
on = d.get("on", d.get(True))
assert set(on) == {"push", "pull_request"}
assert d["permissions"] == {"contents": "read"} and list(d["jobs"]) == ["validar"]
j = d["jobs"]["validar"]; assert j["runs-on"] == "ubuntu-latest"
st = j["steps"]
co = [x for x in st if (x.get("uses") or "").startswith("actions/checkout@")]
py = [x for x in st if (x.get("uses") or "").startswith("actions/setup-python@")]
assert co and co[0].get("with", {}).get("fetch-depth") == 0
assert py and str(py[0].get("with", {}).get("python-version")) == "3.12"
gl = [x.get("run", "") for x in st if "gitleaks_8.18.4_linux_x64.tar.gz" in x.get("run", "")]
assert len(gl) == 1 and "--ignore-missing" not in gl[0]
partes = ["set -euo pipefail", "gitleaks_8.18.4_checksums.txt", "gitleaks.sha256", "sha256sum -c gitleaks.sha256",
          "tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks", "install -m 0755 gitleaks /usr/local/bin/gitleaks", "gitleaks version"]
pg = [gl[0].find(x) for x in partes]; assert all(q >= 0 for q in pg) and pg == sorted(pg)
txt = "\n".join(x.get("uses") or x.get("run", "") for x in st)
orden = ["actions/checkout@v4", "actions/setup-python@v5", "apt-get install -y bats shellcheck jq", "pyyaml==6.0.3",
         "sha256sum -c gitleaks.sha256", "shellcheck -S warning", "py_compile", "bats tests/receta.bats",
         "bash tests/ensayo-restauracion.sh", "gitleaks detect --source . --no-banner --redact"]
pos = [txt.find(x) for x in orden]; assert all(q >= 0 for q in pos) and pos == sorted(pos), list(zip(orden, pos))
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-monitor-uptime-kuma 4 'bats tests/receta.bats && gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-monitor-uptime-kuma final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py && /home/cesar/bin/carga-segura ensayo-hefesto-monitor-uptime-kuma -- bash tests/ensayo-restauracion.sh'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada escáner en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-monitor-uptime-kuma final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-monitor-uptime-kuma final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni se excluye
ningún archivo para pasar.

## Fuera de alcance

- No modificar el software de terceros, su imagen ni `compose.yaml`; no modificar `scripts/*.py` ni `scripts/*.sh`.
- Subir la versión de Uptime Kuma por sus CVE (cross-spawn/tar/engine.io) es otro trabajo, previsto para el 12-dic.
- No crear `deploy/compose.yaml`; no cambiar el formato del manifest ni del respaldo.
- Aceptación funcional real (monitores, alertas, páginas de estado): fuera; este plan acepta receta, respaldo, catálogo y CI.
- No tocar el portal, el bundle del catálogo, otros kits ni los checkouts de `~/Dev/personal/mvp`.
- No desplegar en Coolify ni llamar a su API. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales (el ensayo crea uno sintético solo en su carpeta temporal); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Historia de críticas

- Copilot cuenta 3, ronda 1 (9-dic): 3 objeciones, todas aplicadas: el catálogo debe coincidir con la última línea de
  `VALIDACION.txt` completa; `deploy/README.md` comprobado por test; `.env.example` comparado entero, con su comentario.
- Ronda 2: 2 objeciones, aplicadas: ausencia del volumen comprobada con `docker volume inspect`; excepción explícita de
  carga-segura para el runner efímero de la CI.
- Ronda 3: 1 objeción, aplicada: `deploy/README.md` documenta el arranque privado (`compose.bootstrap.yaml` + túnel SSH,
  mismo volumen) para crear el administrador antes de publicar, y el test lo comprueba.
- Ronda 4 (tope): 1 objeción de fondo nueva, aplicada: `fetch-depth: 0` en el checkout para que gitleaks revise todo el
  historial, comprobado en el test del workflow.

- Objeción de fondo de una línea (fetch-depth: 0) aplicada después de la R4; sellado por decisión del coordinador dev-8e (9-dic), sin R5. Crítica adjunta: critica-otra-casa-4-adjunta-al-sello.md.

PLAN_LISTO
