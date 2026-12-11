# Plan: integración del kit `hefesto-flujos-node-red` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A». Escrito a la
medida del kit (9-dic) desde la plantilla validada `integ-diagnostico-red-openspeedtest` y las lecciones de las críticas de
`integ-monitor-uptime-kuma` e `integ-finanzas-actual-budget`. El kit despliega Node-RED 5.0.8 sin base de datos: flujos y
credenciales cifradas viven en el volumen `data` (`/data`). Lo deja en el estado de cierre del grupo A: receta y su contrato,
respaldo **probado** restaurando sobre un volumen vacío, entrada de catálogo completa y CI. Base: `hefesto/develop` (HEAD 7b2ddfd).

## Diagnóstico

Hechos medidos el 9-dic en el worktree (rama `feature/integracion-ensayo-6dic`, HEAD 7b2ddfd):
- `compose.yaml` (idéntico a `deploy/compose.yaml`, comprobado con `cmp`): sin `name:` raíz; servicios `initialize`
  (`alpine:3.22`, copia `examples/flows.json` si el volumen está vacío y ajusta dueño, `:2-7`, `ops/initialize.sh:3-10`),
  `app` (`nodered/node-red:5.0.8@sha256:b5adb6c9…`, `:9`; sin `ports:`, `expose: 1880`), y en perfil `tools` `filetools` y
  `permissions` (`:38-48`). Volumen `data` con `name: ${VOLUME_PREFIX:-hefesto-flujos}-data` (`:49-51`).
- Variables del compose: `NR_CREDENTIAL_SECRET`, `NR_ADMIN_HASH`, `NR_HTTP_HASH` (obligatorias, `:?`), `NR_ADMIN_USER`,
  `NR_HTTP_USER`, `VOLUME_PREFIX` (con valor por defecto).
- `ops/settings.js:14-15` exige `NR_CREDENTIAL_SECRET` de 64 hex; `:7-12` exige hashes bcrypt `^\$2[aby]\$(0[89]|1[0-6])\$[./A-Za-z0-9]{53}$`.
- `scripts/backup.py`: requiere `.env` en la raíz (`:11`); detiene `app` (`:9`), vuelca `/files` con `filetools` a
  `backups/<fecha>/files.tar.gz` (`:10`), copia `.env`, `compose.yaml` y `ops/` (`:11`), escribe `manifest.json` con
  `product` `hefesto-flujos`, `version` `5.0.8`, `status` y sha256 (`:12-15`), y rearranca `app` solo si estaba en marcha (`:7,18`).
- `scripts/check_backup.py <respaldo>`: valida manifest, hash y rutas del tar; imprime `OK: respaldo válido …` (`:49`).
- `scripts/restore.py <respaldo>`: valida; falla si `app` corre (`:18`) o si el volumen no está vacío (`:19-20`); extrae y
  corre `permissions` (`:21-22`).
- `deploy/.env.example` trae **valores** de ejemplo (`:1-6`), no solo nombres. `deploy/README.md` documenta la instalación y
  menciona backup/check/restore (`:16`), pero no el límite del respaldo (secretos dentro, parada de `app`, mismo
  `NR_CREDENTIAL_SECRET` para restaurar).
- `catalogo.yaml` es mínimo (5 claves: `nombre`, `estado`, `url`, `recipe`, `servicio`): sin software, licencia ni respaldo.
- No hay `tests/`, `VALIDACION.txt` ni `.github/workflows/`. Existe `.gitleaks.toml` (`useDefault = true`).
- Licencia: Node-RED es Apache-2.0 (`LICENSE-Node-RED.txt`); upstream `https://github.com/node-red/node-red`.

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando corre desde la raíz del worktree git `/home/cesar/ai-worktrees/hefesto-flujos-node-red-integ` (el constructor
  trabaja ahí, con historial completo; la copia que ve un crítico no trae `.git`).
- Los tests usan PyYAML: en local debe pasar `python3 -c 'import yaml'` (instalado en el Xeon, 6.0.3). En la CI lo instala el workflow.
- `<FECHA>` = la fecha real del día en que corre el ensayo (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Receta, un script de ensayo lineal, tests bats, una entrada YAML y un workflow; sin variantes de
comportamiento en código propio.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 2) y `docker compose … config` (Tarea 1):
- en el Xeon el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-flujos-node-red -- bash tests/ensayo-restauracion.sh`;
  en la CI de GitHub (runner efímero, sin carga-segura) corre directo (Tarea 4);
- proyecto y volumen propios y efímeros (`COMPOSE_PROJECT_NAME=ensayo-nr-$$`, `VOLUME_PREFIX=ensayo-nr-$$`), eliminados en el
  `trap` con `docker compose --profile tools down -v` sobre ESE proyecto; nunca `docker ps -a/rm/stop/prune` ajenos;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`. La única red es la descarga de las imágenes del compose.

## Tarea 1: Receta de despliegue y su contrato

Archivos:
- `deploy/.env.example`: exactamente estas 7 líneas (comentario + nombres, sin valores):
  `# Receta de Hefesto Flujos: SOLO nombres; los valores van en Coolify o en el gestor de secretos.`, `VOLUME_PREFIX=`,
  `NR_CREDENTIAL_SECRET=`, `NR_ADMIN_USER=`, `NR_ADMIN_HASH=`, `NR_HTTP_USER=`, `NR_HTTP_HASH=`.
- `deploy/README.md`: se conserva lo existente y se añade una sección `## Límite del respaldo` que diga, con estas palabras
  literales: el respaldo **detiene** `app` durante el volcado; contiene `.env` con `NR_CREDENTIAL_SECRET` y los hashes, y debe
  guardarse **cifrado fuera del host**; restaurar exige el **mismo `NR_CREDENTIAL_SECRET`** (si no, las credenciales de los
  flujos no se descifran); `scripts/restore.py` solo restaura sobre un **volumen vacío**.
- `tests/receta.bats` (crear), completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "deploy/compose.yaml es copia exacta del compose.yaml que valida coolify-check" {
  cmp "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"
  grep -qxF 'COMPOSE_FILE="$REPO_ROOT/compose.yaml"' "$RAIZ/scripts/coolify-check.sh"
}
@test "deploy/.env.example es exactamente el comentario y los nombres, sin valores" {
  [ "$(cat "$RAIZ/deploy/.env.example")" = "$(printf '# Receta de Hefesto Flujos: SOLO nombres; los valores van en Coolify o en el gestor de secretos.\nVOLUME_PREFIX=\nNR_CREDENTIAL_SECRET=\nNR_ADMIN_USER=\nNR_ADMIN_HASH=\nNR_HTTP_USER=\nNR_HTTP_HASH=')" ]
}
@test "deploy/.env.example declara exactamente las variables de compose.yaml" {
  a="$(grep -oE '\$\{[A-Za-z_][A-Za-z0-9_]*' "$RAIZ/compose.yaml" | cut -c3- | sort -u)"
  b="$(grep -oE '^[A-Za-z_][A-Za-z0-9_]*=' "$RAIZ/deploy/.env.example" | tr -d = | sort -u)"
  [ "$a" = "$b" ]
}
@test "la receta renderiza con valores sintéticos válidos, conserva la imagen por digest y no publica puertos" {
  T="$(mktemp)"
  { echo "VOLUME_PREFIX=receta-test"; echo "NR_CREDENTIAL_SECRET=$(printf 'a%.0s' $(seq 64))"
    echo "NR_ADMIN_USER=a"; echo "NR_ADMIN_HASH='\$2b\$10\$$(printf 'A%.0s' $(seq 53))'"
    echo "NR_HTTP_USER=b"; echo "NR_HTTP_HASH='\$2b\$10\$$(printf 'B%.0s' $(seq 53))'"; } > "$T"
  run docker compose --project-directory "$RAIZ" --env-file "$T" -f "$RAIZ/deploy/compose.yaml" config
  rm -f "$T"
  [ "$status" -eq 0 ]
  grep -qE 'image: nodered/node-red:5\.0\.8@sha256:[0-9a-f]{64}$' <<<"$output"
  ! grep -qE '^[[:space:]]+ports:' <<<"$output"
}
@test "deploy/README.md documenta instalación, respaldo, restauración y su límite" {
  f="$RAIZ/deploy/README.md"
  for x in '## Límite del respaldo' 'detiene' 'NR_CREDENTIAL_SECRET' 'cifrado fuera del host' 'mismo `NR_CREDENTIAL_SECRET`' \
           'volumen vacío' 'scripts/backup.py' 'scripts/check_backup.py' 'scripts/restore.py'; do
    grep -qF -- "$x" "$f" || { echo "falta: $x"; false; }
  done
}
@test "coolify-check pasa" {
  run bash "$RAIZ/scripts/coolify-check.sh"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-flujos-node-red 1 'bats tests/receta.bats'` → sale 0.

## Tarea 2: Respaldo probado restaurando sobre un volumen vacío

Archivos: `tests/ensayo-restauracion.sh` (crear); `VALIDACION.txt` (crear). No se modifica ningún `scripts/*`, `ops/*` ni
`compose.yaml`.
El ensayo (bash, `set -euo pipefail`), con un `trap` que hace `docker compose --profile tools down -v` del proyecto del ensayo
(si `$T/kit/compose.yaml` existe) y borra su carpeta temporal. Los scripts del kit corren con stdout a `/dev/null` (stderr se
conserva). Cada línea del contrato se imprime SOLO tras su comprobación; si una falla, sale 1 sin imprimirla.
1. `T=$(mktemp -d)`; copia con `cp -rp` a `$T/kit` SOLO `compose.yaml`, `scripts/`, `ops/` y `examples/`. Escribe `$T/kit/.env`
   (modo 0600) con `COMPOSE_PROJECT_NAME=ensayo-nr-$$`, `VOLUME_PREFIX=ensayo-nr-$$`, `NR_CREDENTIAL_SECRET=<64 hex de
   /dev/urandom>`, `NR_ADMIN_USER=ensayo`, `NR_HTTP_USER=ensayo-http` y `NR_ADMIN_HASH`/`NR_HTTP_HASH` entre comillas simples
   con un valor sintético que cumple la expresión de `ops/settings.js:9` (`$2b$10$` + 53 caracteres de `[./A-Za-z0-9]`). Todos
   los `docker compose` del ensayo usan `--project-directory "$T/kit"`.
2. `docker compose up -d app` y espera (máx. 180 s, sondeo cada 3 s) a que `docker compose ps --status running -q app` no esté
   vacío y `docker compose run --rm --no-deps -T filetools test -f /files/flows.json` salga 0.
3. Siembra un testigo: `docker compose run --rm --no-deps -T filetools sh -c 'printf %s "$1" > /files/ensayo-testigo.txt' _ "<32 hex aleatorios>"`.
   Imprime `seeded_files=1`.
4. `python3 "$T/kit/scripts/backup.py"`; el respaldo es el único directorio de `$T/kit/backups/`. Con Python (`tarfile`)
   comprueba que `files.tar.gz` contiene `./flows.json` y `./ensayo-testigo.txt` y guarda el sha256 de cada archivo regular
   del tar. Imprime `backed_files=<n>` (n = archivos regulares del tar). Comprueba que `app` volvió a correr (estaba en marcha).
5. `python3 "$T/kit/scripts/check_backup.py" <respaldo>` sale 0. Imprime `check_ok=1`.
6. `docker compose --profile tools down -v`; comprueba que `docker volume inspect "ensayo-nr-$$-data"` sale distinto de 0.
   Imprime `volume_after_drop=0`.
7. `python3 "$T/kit/scripts/restore.py" <respaldo>` sale 0 (`app` detenido; volumen recreado vacío por `filetools`).
8. Sin arrancar `app`: `docker compose run --rm --no-deps -T filetools sh -c 'cd /files && find . -type f -exec sha256sum {} +'`
   y compara con el paso 4: mismo conjunto de rutas y mismos hashes. Imprime `restored_files=<n> (data)`, mismo n. Comprueba que
   el testigo tiene el contenido sembrado. Imprime `witness_restored=1`.
9. `restore.py <respaldo>` de nuevo sobre el volumen restaurado: debe salir distinto de 0. Imprime `existing_dest_rejected=1`.
Las líneas, exactamente en este orden: `seeded_files=1`, `backed_files=<n>`, `check_ok=1`, `volume_after_drop=0`,
`restored_files=<n> (data)`, `witness_restored=1`, `existing_dest_rejected=1`, con el mismo `<n>`.
`VALIDACION.txt`: una línea `<FECHA>: ensayo de restauración (tests/ensayo-restauracion.sh): <las 7 líneas reales separadas por espacio>.`
Verificación (autocontenida):
`bash $S/verificar.sh integ-flujos-node-red 2 'O=$(mktemp); /home/cesar/bin/carga-segura ensayo-hefesto-flujos-node-red -- bash tests/ensayo-restauracion.sh > "$O"; rc=$?; cat "$O"; n=$(sed -nE "s/^backed_files=([0-9]+)$/\1/p" "$O"); [ "${n:-0}" -ge 2 ] && diff <(printf "seeded_files=1\nbacked_files=$n\ncheck_ok=1\nvolume_after_drop=0\nrestored_files=$n (data)\nwitness_restored=1\nexisting_dest_rejected=1\n") "$O" && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-flujos-node-red 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && [ "$(tail -n1 VALIDACION.txt | cut -c1-10)" = "$(date +%F)" ] && tail -n1 VALIDACION.txt | grep -qE "^20[0-9]{2}-[0-9]{2}-[0-9]{2}: ensayo de restauración \(tests/ensayo-restauracion.sh\): seeded_files=1 backed_files=([0-9]+) check_ok=1 volume_after_drop=0 restored_files=\1 \(data\) witness_restored=1 existing_dest_rejected=1\.$"'` → sale 0.

## Tarea 3: Entrada de catálogo

Archivo: `catalogo.yaml` (se reemplaza entero; hoy tiene 5 claves sin software, licencia ni respaldo), con exactamente:
```yaml
id: hefesto-flujos-node-red
nombre: Hefesto Flujos
categoria: automatizacion
software:
  nombre: Node-RED
  version: 5.0.8
  imagen: <la imagen de app en compose.yaml:9, entera, sin «image: »>
  upstream: https://github.com/node-red/node-red
  licencia: Apache-2.0
receta:
  compose: deploy/compose.yaml
  instrucciones: deploy/README.md
  variables_ejemplo: deploy/.env.example
  servicio_publico: app
respaldo:
  alcance: volumen data (/data completo, con flows.json y credenciales cifradas) más .env, compose.yaml y ops/
  scripts: [scripts/backup.py, scripts/check_backup.py, scripts/restore.py]
  limite: detiene app durante el volcado; contiene .env con NR_CREDENTIAL_SECRET; restaurar exige el mismo secreto; guardarlo cifrado fuera del host
  ensayo: tests/ensayo-restauracion.sh
  validacion: VALIDACION.txt
  ensayo_resultado: "seeded_files=1 backed_files=<n> check_ok=1 volume_after_drop=0 restored_files=<n> (data) witness_restored=1 existing_dest_rejected=1, <FECHA>"
despliegue:
  plataforma: coolify
  estado: no-desplegado
  url: null
  verificado: "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"
```
Añade a `tests/receta.bats`:
```bash
@test "catalogo.yaml es YAML válido, declara exactamente lo del kit y coincide con la última línea de VALIDACION.txt" {
  run python3 - "$RAIZ" <<'PY'
import re, sys, yaml, pathlib
r = pathlib.Path(sys.argv[1]); c = yaml.safe_load((r / "catalogo.yaml").read_text())
img = re.findall(r"^\s*image:\s*(nodered/\S+)", (r / "compose.yaml").read_text(), re.M)
s, b, d = c["software"], c["respaldo"], c["despliegue"]
assert set(c) == {"id", "nombre", "categoria", "software", "receta", "respaldo", "despliegue"}
assert (c["id"], c["nombre"], c["categoria"]) == ("hefesto-flujos-node-red", "Hefesto Flujos", "automatizacion")
assert s == {"nombre": "Node-RED", "version": "5.0.8", "imagen": img[0], "upstream": "https://github.com/node-red/node-red", "licencia": "Apache-2.0"}
assert c["receta"] == {"compose": "deploy/compose.yaml", "instrucciones": "deploy/README.md", "variables_ejemplo": "deploy/.env.example", "servicio_publico": "app"}
assert set(b) == {"alcance", "scripts", "limite", "ensayo", "validacion", "ensayo_resultado"}
assert b["scripts"] == ["scripts/backup.py", "scripts/check_backup.py", "scripts/restore.py"]
assert all((r / x).is_file() for x in b["scripts"] + [b["ensayo"], b["validacion"]])
assert b["alcance"] == "volumen data (/data completo, con flows.json y credenciales cifradas) más .env, compose.yaml y ops/"
assert b["limite"] == "detiene app durante el volcado; contiene .env con NR_CREDENTIAL_SECRET; restaurar exige el mismo secreto; guardarlo cifrado fuera del host"
assert (b["ensayo"], b["validacion"]) == ("tests/ensayo-restauracion.sh", "VALIDACION.txt")
m = re.fullmatch(r"(.+), (\d{4}-\d{2}-\d{2})", b["ensayo_resultado"]); assert m
assert re.fullmatch(r"seeded_files=1 backed_files=(\d+) check_ok=1 volume_after_drop=0 restored_files=\1 \(data\) witness_restored=1 existing_dest_rejected=1", m.group(1))
v = (r / "VALIDACION.txt").read_text().strip().splitlines()[-1]
assert v == f"{m.group(2)}: ensayo de restauración (tests/ensayo-restauracion.sh): {m.group(1)}.", v
assert d == {"plataforma": "coolify", "estado": "no-desplegado", "url": None, "verificado": "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"}
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-flujos-node-red 3 'bats tests/receta.bats'` → sale 0.

## Tarea 4: CI y secretos

Archivo: `.github/workflows/ci.yml` (crear). `permissions: contents: read` a nivel de workflow; disparado en `push` y
`pull_request`; un solo job `validar` en `ubuntu-latest`. Pasos, en este orden:
1. `actions/checkout@v4` con `fetch-depth: 0` (gitleaks revisa todo el historial).
2. `actions/setup-python@v5` con `python-version: "3.12"`.
3. Un `run` cuyas líneas ejecutables sean EXACTAMENTE: `sudo apt-get update`, `sudo apt-get install -y bats shellcheck jq`,
   `pip install pyyaml==6.0.3`.
4. Instalar gitleaks en un `run` cuyas líneas ejecutables sean EXACTAMENTE, en este orden:
   `set -euo pipefail`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt`,
   `grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256`,
   `test "$(wc -l < gitleaks.sha256)" -eq 1`, `sha256sum -c gitleaks.sha256`, `tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks`,
   `sudo install -m 0755 gitleaks /usr/local/bin/gitleaks`, `gitleaks version`.
5. Un `run` cuyas líneas ejecutables sean EXACTAMENTE: `set -euo pipefail`, `for f in scripts/*.sh tests/*.sh; do bash -n "$f"; done`,
   `shellcheck -S warning scripts/*.sh tests/*.sh`, `python3 -m py_compile scripts/*.py`.
6. `run: bats tests/receta.bats` (exacto).
7. `run: bash tests/ensayo-restauracion.sh` (exacto).
8. `run: gitleaks detect --source . --no-banner --redact` (exacto).
Sin trivy (no hay job que conservar). `.gitleaks.toml` no se toca.
Añade a `tests/receta.bats`:
```bash
@test "el workflow es de solo lectura, verifica gitleaks por checksum y corre receta, ensayo y gitleaks en orden" {
  run python3 - "$RAIZ/.github/workflows/ci.yml" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
on = d.get("on", d.get(True)); assert set(on) == {"push", "pull_request"}
assert d["permissions"] == {"contents": "read"} and list(d["jobs"]) == ["validar"]
j = d["jobs"]["validar"]; assert j["runs-on"] == "ubuntu-latest"; st = j["steps"]
def ejecutables(run):
    return [l.strip() for l in (run or "").splitlines() if l.strip() and not l.strip().startswith(("#", "echo", "printf"))]
def paso(pred):
    k = [i for i, x in enumerate(st) if pred(x)]; assert len(k) == 1, k; return k[0]
i_co = paso(lambda x: x.get("uses") == "actions/checkout@v4"); assert st[i_co].get("with", {}).get("fetch-depth") == 0
i_py = paso(lambda x: x.get("uses") == "actions/setup-python@v5"); assert str(st[i_py]["with"]["python-version"]) == "3.12"
U = "https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/"
req = ["set -euo pipefail", "curl -sSfLO " + U + "gitleaks_8.18.4_linux_x64.tar.gz", "curl -sSfLO " + U + "gitleaks_8.18.4_checksums.txt",
       "grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256",
       'test "$(wc -l < gitleaks.sha256)" -eq 1', "sha256sum -c gitleaks.sha256", "tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks",
       "sudo install -m 0755 gitleaks /usr/local/bin/gitleaks", "gitleaks version"]
dep = ["sudo apt-get update", "sudo apt-get install -y bats shellcheck jq", "pip install pyyaml==6.0.3"]
i_de = paso(lambda x: ejecutables(x.get("run")) == dep)
sin = ["set -euo pipefail", 'for f in scripts/*.sh tests/*.sh; do bash -n "$f"; done', "shellcheck -S warning scripts/*.sh tests/*.sh",
       "python3 -m py_compile scripts/*.py"]
i_si = paso(lambda x: ejecutables(x.get("run")) == sin)
i_gi = paso(lambda x: req[1] in ejecutables(x.get("run")))
assert ejecutables(st[i_gi]["run"]) == req, ejecutables(st[i_gi]["run"])
assert not any("|| true" in l or "|| :" in l or "set +e" in l for x in st for l in ejecutables(x.get("run")))
i_ba = paso(lambda x: (x.get("run") or "").strip() == "bats tests/receta.bats")
i_en = paso(lambda x: (x.get("run") or "").strip() == "bash tests/ensayo-restauracion.sh")
i_gl = paso(lambda x: (x.get("run") or "").strip() == "gitleaks detect --source . --no-banner --redact")
assert i_co < i_py < i_de < i_gi < i_si < i_ba < i_en < i_gl, (i_co, i_py, i_de, i_gi, i_si, i_ba, i_en, i_gl)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-flujos-node-red 4 'bats tests/receta.bats && gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-flujos-node-red final 'bats tests/receta.bats && python3 -m py_compile scripts/*.py && /home/cesar/bin/carga-segura ensayo-hefesto-flujos-node-red -- bash tests/ensayo-restauracion.sh'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada uno en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-flujos-node-red final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-flujos-node-red final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni excluye nada.

## Fuera de alcance

- No modificar el software de terceros, sus imágenes, `compose.yaml`, `deploy/compose.yaml`, `ops/`, `examples/` ni `scripts/`.
- Fijar por digest las imágenes `alpine:3.22` auxiliares es otro trabajo (no publican nada ni guardan datos propios).
- `.env.example` de la raíz (demo local) no se toca; la receta es `deploy/`.
- Aceptación funcional real (flujos, nodos, autenticación del editor): fuera.
- No tocar el portal, otros kits ni `~/Dev/personal/mvp`. No desplegar en Coolify. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales (el ensayo crea uno sintético en su carpeta temporal); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Historia de críticas

- Copilot cuenta 3, ronda 1 (9-dic): 2 objeciones.
  (1) [FONDO] aplicada: el test del workflow exige, con líneas exactas y en orden, el paso de dependencias y el de
  `bash -n`/ShellCheck/`py_compile`.
  (2) [FORMA] aplicada en parte: la verificación de la Tarea 2, que corre el mismo día del ensayo, compara la fecha de la
  última línea de `VALIDACION.txt` con `date +%F`. No se pone esa comparación en `tests/receta.bats` ni se exige una sola
  línea: ese test corre en la CI cualquier día posterior y `VALIDACION.txt` es un historial (cada ensayo agrega una línea).

PLAN_LISTO
