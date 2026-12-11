# Plan: integración del kit `hefesto-boveda-vaultwarden-sqlite` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A». Escrito a la
medida (9-dic) desde la plantilla validada `integ-diagnostico-red-openspeedtest` y los planes sellados `integ-flujos-node-red`
(kit sin base externa) e `integ-firmas-docuseal-supabase` (zona sensible). **Zona sensible**: bóveda de contraseñas (ver la
sección al final). El kit despliega Vaultwarden 1.37.4 con SQLite dentro del volumen `data` (`/data`). Este plan lo deja en el
estado de cierre del grupo A: receta `deploy/` y su contrato, respaldo **probado** restaurando sobre un volumen vacío (con el
`.env` cifrado con age y rechazo de una clave incorrecta), entrada de catálogo y CI completa.

## Diagnóstico

Hechos medidos el 9-dic en el worktree (rama `feature/integracion-ensayo-6dic`, HEAD 39a1692):
- `compose.yaml`: un servicio `app`, `vaultwarden/server:1.37.4@sha256:efb3cde9…` (`:3`), volumen `data:/data` (`:34-35`) con
  `name: ${VOLUME_PREFIX:-hefesto-boveda}-data` (`:48-50`), sin `ports:` (`expose: 80`, `:36`), healthcheck `/healthcheck.sh`
  (`:37-42`). Variables `${…}`: `VAULT_HOST` y `OWNER_EMAIL` (obligatorias), `SIGNUPS_ALLOWED`, `INVITATIONS_ALLOWED`,
  `SMTP_PORT`, `SMTP_SECURITY`, `SMTP_FROM_NAME`, `SMTP_ACCEPT_INVALID_CERTS`, `SMTP_ACCEPT_INVALID_HOSTNAMES`, `SMTP_DEBUG`,
  `VOLUME_PREFIX` (con valor por defecto). `compose.smtp.yaml` es un override opcional.
- `scripts/backup.py`: exige `.env` y `app` en marcha (`:25-28`); detiene `app`, vuelca todo `/data` (base, WAL, adjuntos y
  claves de firma) a `data.tar.gz` (`:33-36`), lo valida con `check_archive` (`:37`), copia los compose (`:38-40`), exporta el
  `.env` solo como nombres (`env.vars`) y, si hay `AGE_RECIPIENT`, cifrado (`env.age`) (`:41`, `respaldo_contrato.exportar_env`),
  escribe el manifiesto y rearranca `app` (`:42-47`). **`data.tar.gz` no va cifrado por el kit.**
- `scripts/check_backup.py <respaldo>`: manifiesto, checksums, SQLite y ausencia de secretos en claro; salida 0 si íntegro.
- `scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`: valida, exige `app` detenido y `.env` en el destino, y
  volumen vacío (`:41-50`); extrae y NO arranca `app` (`:51-58`). El `.env` no se restaura: se prepara en el destino.
- `scripts/coolify-check.sh [BASE_DIR] [COMPOSE_FILE]` valida por defecto `compose.yaml` (`:23-24`).
- No hay `deploy/`, `catalogo.yaml`, `VALIDACION.txt` ni ensayo real. Hay suite bats con stub de Docker (`tests/backup_restore.bats`).
- `.github/workflows/ci.yml`: job `validacion` (checkout con `fetch-depth: 0`, `:16-19`; python 3.12), instala
  `bats shellcheck age` y baja gitleaks con `curl … | tar xz` **sin checksum** (`:25-30`), suite bats (`:91-98`), gitleaks
  (`:100-101`); job `trivy` (`:103-118`). No corre ningún ensayo real ni instala PyYAML.
- Licencia: Vaultwarden es AGPL-3.0 (upstream `https://github.com/dani-garcia/vaultwarden`, `docs/fuentes.md:2`).

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando corre desde la raíz del worktree git `/home/cesar/ai-worktrees/hefesto-boveda-vaultwarden-sqlite-integ` (el
  constructor trabaja ahí, con historial completo; la copia que ve un crítico no trae `.git`).
- Los tests usan PyYAML y `age`/`age-keygen`: en local deben pasar `python3 -c 'import yaml'` y `command -v age age-keygen`
  (presentes en el Xeon); en la CI los instala el workflow (Tarea 4).
- `<FECHA>` = la fecha real del día en que corre el ensayo (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Receta, un script de ensayo lineal, tests bats, una entrada YAML y pasos de workflow.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 2) y `docker compose … config` (Tarea 1):
- en el Xeon el ensayo se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-boveda-vaultwarden -- bash tests/ensayo-restauracion.sh`;
  en la CI de GitHub (runner efímero, sin carga-segura) corre directo (Tarea 4);
- proyecto y volumen propios y efímeros (`COMPOSE_PROJECT_NAME=ensayo-vw-$$`, `VOLUME_PREFIX=ensayo-vw-$$`), eliminados en el
  `trap` con `docker compose down -v` sobre ESE proyecto; nunca `docker ps -a/rm/stop/prune` ajenos;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`. La única red es la descarga de la imagen fijada por digest.

## Tarea 1: Receta de despliegue y su contrato

Archivos (crear):
- `deploy/compose.yaml`: copia byte a byte de `compose.yaml` (Coolify usa *Docker Compose Location* `/deploy/compose.yaml`
  con la raíz del repo como directorio de proyecto).
- `deploy/.env.example`: exactamente 12 líneas: el comentario
  `# Receta de Hefesto Boveda: SOLO nombres; los valores van en Coolify o en el gestor de secretos.` y, en este orden,
  `VAULT_HOST=`, `OWNER_EMAIL=`, `VOLUME_PREFIX=`, `SIGNUPS_ALLOWED=`, `INVITATIONS_ALLOWED=`, `SMTP_PORT=`, `SMTP_SECURITY=`,
  `SMTP_FROM_NAME=`, `SMTP_ACCEPT_INVALID_CERTS=`, `SMTP_ACCEPT_INVALID_HOSTNAMES=`, `SMTP_DEBUG=`.
- `deploy/README.md`: instalación en Coolify (recurso Docker Compose, `/deploy/compose.yaml`, dominio HTTPS solo para `app`
  puerto 80, registros cerrados e invitaciones según `docs/operacion.md`); respaldo diario con `scripts/backup.py` y
  `AGE_RECIPIENT` configurado; verificación con `scripts/check_backup.py`; restauración en instancia nueva con `.env`
  preparado y **volumen vacío** usando `scripts/restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION`; y una sección
  `## Límite del respaldo` que diga literalmente: el respaldo **detiene** `app`; `data.tar.gz` **no va cifrado por el kit** y
  contiene la base y las **claves de firma** (`rsa_key*`), por lo que todo el respaldo se guarda **cifrado fuera del host**;
  el `.env` solo viaja como `env.age` y descifrarlo exige la **clave privada age** del receptor.
- `tests/receta.bats`, completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "deploy/compose.yaml es copia exacta del compose.yaml que valida coolify-check" {
  cmp "$RAIZ/compose.yaml" "$RAIZ/deploy/compose.yaml"
  grep -qxF 'COMPOSE_FILE=${2:-compose.yaml}' "$RAIZ/scripts/coolify-check.sh"
}
@test "deploy/.env.example es exactamente el comentario y los nombres, sin valores" {
  [ "$(cat "$RAIZ/deploy/.env.example")" = "$(printf '# Receta de Hefesto Boveda: SOLO nombres; los valores van en Coolify o en el gestor de secretos.\nVAULT_HOST=\nOWNER_EMAIL=\nVOLUME_PREFIX=\nSIGNUPS_ALLOWED=\nINVITATIONS_ALLOWED=\nSMTP_PORT=\nSMTP_SECURITY=\nSMTP_FROM_NAME=\nSMTP_ACCEPT_INVALID_CERTS=\nSMTP_ACCEPT_INVALID_HOSTNAMES=\nSMTP_DEBUG=')" ]
}
@test "deploy/.env.example declara exactamente las variables de compose.yaml" {
  a="$(grep -oE '\$\{[A-Za-z_][A-Za-z0-9_]*' "$RAIZ/compose.yaml" | cut -c3- | sort -u)"
  b="$(grep -oE '^[A-Za-z_][A-Za-z0-9_]*=' "$RAIZ/deploy/.env.example" | tr -d = | sort -u)"
  [ "$a" = "$b" ]
}
@test "la receta renderiza, conserva la imagen por digest y no publica puertos" {
  T="$(mktemp)"; printf 'VAULT_HOST=receta.invalid\nOWNER_EMAIL=receta@example.invalid\n' > "$T"
  run docker compose --project-directory "$RAIZ" --env-file "$T" -f "$RAIZ/deploy/compose.yaml" config
  rm -f "$T"
  [ "$status" -eq 0 ]
  grep -qE 'image: vaultwarden/server:1\.37\.4@sha256:[0-9a-f]{64}$' <<<"$output"
  ! grep -qE '^[[:space:]]+ports:' <<<"$output"
}
@test "deploy/README.md documenta instalación, respaldo, restauración y su límite" {
  f="$RAIZ/deploy/README.md"
  for x in '/deploy/compose.yaml' '## Límite del respaldo' 'detiene' 'no va cifrado por el kit' 'claves de firma' \
           'cifrado fuera del host' 'env.age' 'clave privada age' 'volumen vacío' 'AGE_RECIPIENT' \
           'scripts/backup.py' 'scripts/check_backup.py' 'scripts/restore.py' '--confirmar CONFIRMAR_RESTAURACION'; do
    grep -qF -- "$x" "$f" || { echo "falta: $x"; false; }
  done
}
@test "coolify-check pasa" {
  run bash "$RAIZ/scripts/coolify-check.sh" "$RAIZ"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-boveda-vaultwarden-sqlite 1 'bats tests/receta.bats'` → sale 0.

## Tarea 2: Respaldo probado restaurando sobre un volumen vacío

Archivos: `tests/ensayo-restauracion.sh` (crear); `VALIDACION.txt` (crear). No se modifica ningún `scripts/*` ni compose.
El ensayo (bash, `set -euo pipefail`), con un `trap` que hace `docker compose down -v` del proyecto del ensayo (si
`$T/kit/compose.yaml` existe) y borra su carpeta temporal. Los scripts del kit corren con stdout a `/dev/null` (stderr se
conserva). Cada línea del contrato se imprime SOLO tras su comprobación; si una falla, sale 1 sin imprimirla.
1. `T=$(mktemp -d)`; copia con `cp -rp` a `$T/kit` SOLO `compose.yaml` y `scripts/`. Escribe `$T/kit/.env` (modo 0600) con
   `COMPOSE_PROJECT_NAME=ensayo-vw-$$`, `VOLUME_PREFIX=ensayo-vw-$$`, `VAULT_HOST=ensayo.invalid` y
   `OWNER_EMAIL=ensayo@example.invalid`. Genera dos identidades age efímeras en `$T` (`buena.txt`, `mala.txt`) con
   `age-keygen` y exporta `AGE_RECIPIENT` = la pública de `buena.txt`. Todos los `docker compose` usan `--project-directory "$T/kit"`.
2. `docker compose up -d --wait --wait-timeout 180 app` y comprueba que existe `/data/db.sqlite3`
   (`docker compose exec -T app test -f /data/db.sqlite3`).
3. Siembra un testigo: `docker compose exec -T app sh -c 'printf %s "$1" > /data/ensayo-testigo.txt' _ "<32 hex aleatorios>"`.
   Imprime `seeded_files=1`.
4. `python3 "$T/kit/scripts/backup.py"`; el respaldo es el único directorio de `$T/kit/backups/`. Con Python (`tarfile`)
   comprueba que `data.tar.gz` contiene `./db.sqlite3` y `./ensayo-testigo.txt` y guarda el sha256 de cada archivo regular.
   Imprime `backed_files=<n>`.
5. `python3 "$T/kit/scripts/check_backup.py" <respaldo>` sale 0. Imprime `check_ok=1`.
6. `env.age` existe en el respaldo; `age -d -i "$T/mala.txt" <respaldo>/env.age` sale distinto de 0. Imprime
   `env_age_wrong_key_rejected=1`. `age -d -i "$T/buena.txt" <respaldo>/env.age` produce exactamente los bytes de
   `$T/kit/.env` (comparar con `cmp`, sin imprimirlos). Imprime `env_age_restored=1`.
7. `docker compose down -v`; comprueba que `docker volume inspect "ensayo-vw-$$-data"` sale distinto de 0. Imprime
   `volume_after_drop=0`.
8. `python3 "$T/kit/scripts/restore.py" <respaldo> --confirmar CONFIRMAR_RESTAURACION` sale 0.
9. Sin arrancar `app`: `docker compose run --rm --no-deps -T --user 0 --entrypoint sh app -c 'cd /data && find . -type f -exec sha256sum {} +'`
   y compara con el paso 4: mismo conjunto de rutas y mismos hashes. Imprime `restored_files=<n> (data)`. Comprueba el
   contenido del testigo. Imprime `witness_restored=1`.
10. `restore.py <respaldo> --confirmar CONFIRMAR_RESTAURACION` otra vez: sale distinto de 0. Imprime `existing_dest_rejected=1`.
11. `docker compose up -d --wait --wait-timeout 180 app` sale 0 sobre los datos restaurados. Imprime `app_healthy_after_restore=1`.
Las líneas, exactamente en este orden: `seeded_files=1`, `backed_files=<n>`, `check_ok=1`, `env_age_wrong_key_rejected=1`,
`env_age_restored=1`, `volume_after_drop=0`, `restored_files=<n> (data)`, `witness_restored=1`, `existing_dest_rejected=1`,
`app_healthy_after_restore=1`, con el mismo `<n>`.
`VALIDACION.txt`: una línea `<FECHA>: ensayo de restauración (tests/ensayo-restauracion.sh): <las 10 líneas reales separadas por espacio>.`
Verificación (autocontenida, el mismo día del ensayo):
`bash $S/verificar.sh integ-boveda-vaultwarden-sqlite 2 'O=$(mktemp); /home/cesar/bin/carga-segura ensayo-hefesto-boveda-vaultwarden -- bash tests/ensayo-restauracion.sh > "$O"; rc=$?; cat "$O"; n=$(sed -nE "s/^backed_files=([0-9]+)$/\1/p" "$O"); [ "${n:-0}" -ge 2 ] && diff <(printf "seeded_files=1\nbacked_files=$n\ncheck_ok=1\nenv_age_wrong_key_rejected=1\nenv_age_restored=1\nvolume_after_drop=0\nrestored_files=$n (data)\nwitness_restored=1\nexisting_dest_rejected=1\napp_healthy_after_restore=1\n") "$O" && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-boveda-vaultwarden-sqlite 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && [ "$(tail -n1 VALIDACION.txt | cut -c1-10)" = "$(date +%F)" ] && tail -n1 VALIDACION.txt | grep -qE "^20[0-9]{2}-[0-9]{2}-[0-9]{2}: ensayo de restauración \(tests/ensayo-restauracion.sh\): seeded_files=1 backed_files=([0-9]+) check_ok=1 env_age_wrong_key_rejected=1 env_age_restored=1 volume_after_drop=0 restored_files=\1 \(data\) witness_restored=1 existing_dest_rejected=1 app_healthy_after_restore=1\.$"'` → sale 0.

## Tarea 3: Entrada de catálogo

Archivo: `catalogo.yaml` (crear), con exactamente:
```yaml
id: hefesto-boveda-vaultwarden-sqlite
nombre: Hefesto Boveda
categoria: seguridad
software:
  nombre: Vaultwarden
  version: 1.37.4
  imagen: <la imagen de compose.yaml:3, entera, sin «image: »>
  upstream: https://github.com/dani-garcia/vaultwarden
  licencia: AGPL-3.0
receta:
  compose: deploy/compose.yaml
  instrucciones: deploy/README.md
  variables_ejemplo: deploy/.env.example
  servicio_publico: app
respaldo:
  alcance: volumen data (/data completo, con db.sqlite3, WAL, adjuntos y claves de firma) más compose y .env cifrado con age
  scripts: [scripts/backup.py, scripts/check_backup.py, scripts/restore.py]
  limite: detiene app durante el volcado; data.tar.gz no va cifrado por el kit y contiene las claves de firma; guardarlo cifrado fuera del host
  ensayo: tests/ensayo-restauracion.sh
  validacion: VALIDACION.txt
  ensayo_resultado: "<las 10 líneas reales separadas por espacio>, <FECHA>"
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
img = re.findall(r"^\s*image:\s*(vaultwarden/\S+)", (r / "compose.yaml").read_text(), re.M)
s, b, d = c["software"], c["respaldo"], c["despliegue"]
assert set(c) == {"id", "nombre", "categoria", "software", "receta", "respaldo", "despliegue"}
assert (c["id"], c["nombre"], c["categoria"]) == ("hefesto-boveda-vaultwarden-sqlite", "Hefesto Boveda", "seguridad")
assert s == {"nombre": "Vaultwarden", "version": "1.37.4", "imagen": img[0], "upstream": "https://github.com/dani-garcia/vaultwarden", "licencia": "AGPL-3.0"}
assert c["receta"] == {"compose": "deploy/compose.yaml", "instrucciones": "deploy/README.md", "variables_ejemplo": "deploy/.env.example", "servicio_publico": "app"}
assert set(b) == {"alcance", "scripts", "limite", "ensayo", "validacion", "ensayo_resultado"}
assert b["scripts"] == ["scripts/backup.py", "scripts/check_backup.py", "scripts/restore.py"]
assert all((r / x).is_file() for x in b["scripts"] + [b["ensayo"], b["validacion"]])
assert b["alcance"] == "volumen data (/data completo, con db.sqlite3, WAL, adjuntos y claves de firma) más compose y .env cifrado con age"
assert b["limite"] == "detiene app durante el volcado; data.tar.gz no va cifrado por el kit y contiene las claves de firma; guardarlo cifrado fuera del host"
assert (b["ensayo"], b["validacion"]) == ("tests/ensayo-restauracion.sh", "VALIDACION.txt")
m = re.fullmatch(r"(.+), (\d{4}-\d{2}-\d{2})", b["ensayo_resultado"]); assert m
assert re.fullmatch(r"seeded_files=1 backed_files=(\d+) check_ok=1 env_age_wrong_key_rejected=1 env_age_restored=1 volume_after_drop=0 restored_files=\1 \(data\) witness_restored=1 existing_dest_rejected=1 app_healthy_after_restore=1", m.group(1))
v = (r / "VALIDACION.txt").read_text().strip().splitlines()[-1]
assert v == f"{m.group(2)}: ensayo de restauración (tests/ensayo-restauracion.sh): {m.group(1)}.", v
assert d == {"plataforma": "coolify", "estado": "no-desplegado", "url": None, "verificado": "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"}
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-boveda-vaultwarden-sqlite 3 'bats tests/receta.bats'` → sale 0.

## Tarea 4: La CI ejecuta el ensayo y verifica gitleaks

Archivo: `.github/workflows/ci.yml`. Cambios exactos, sin tocar el resto (triggers, permisos, checkout con `fetch-depth: 0`,
setup-python, render del compose, sintaxis, el `if` de la suite bats, job `trivy`):
1. El `run` de «Instalar bats, shellcheck, age y gitleaks» queda con líneas ejecutables EXACTAMENTE, en orden:
   `set -euo pipefail`, `sudo apt-get update`, `sudo apt-get install -y bats shellcheck age`, `pip install pyyaml==6.0.3`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt`,
   `grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256`,
   `test "$(wc -l < gitleaks.sha256)" -eq 1`, `sha256sum -c gitleaks.sha256`, `tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks`,
   `sudo install -m 0755 gitleaks /usr/local/bin/gitleaks`, `gitleaks version`.
2. Después de «Suite bats» y antes de «Buscar secretos en el historico», un paso nuevo
   `- name: Ensayo real de respaldo y restauracion` con `run: bash tests/ensayo-restauracion.sh` (exacto).
3. Añadir a `tests/receta.bats`:
```bash
@test "el workflow verifica gitleaks por checksum y corre la suite, el ensayo y gitleaks en orden" {
  run python3 - "$RAIZ/.github/workflows/ci.yml" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1])); assert d["permissions"] == {"contents": "read"}
assert "trivy" in d["jobs"]
st = d["jobs"]["validacion"]["steps"]
def ejecutables(run):
    return [l.strip() for l in (run or "").splitlines() if l.strip() and not l.strip().startswith(("#", "echo", "printf"))]
def paso(pred):
    k = [i for i, x in enumerate(st) if pred(x)]; assert len(k) == 1, k; return k[0]
i_co = paso(lambda x: x.get("uses") == "actions/checkout@v4"); assert st[i_co].get("with", {}).get("fetch-depth") == 0
U = "https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/"
req = ["set -euo pipefail", "sudo apt-get update", "sudo apt-get install -y bats shellcheck age", "pip install pyyaml==6.0.3",
       "curl -sSfLO " + U + "gitleaks_8.18.4_linux_x64.tar.gz", "curl -sSfLO " + U + "gitleaks_8.18.4_checksums.txt",
       "grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256",
       'test "$(wc -l < gitleaks.sha256)" -eq 1', "sha256sum -c gitleaks.sha256", "tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks",
       "sudo install -m 0755 gitleaks /usr/local/bin/gitleaks", "gitleaks version"]
i_in = paso(lambda x: req[4] in ejecutables(x.get("run")))
assert ejecutables(st[i_in]["run"]) == req, ejecutables(st[i_in]["run"])
assert not any("|| true" in l or "|| :" in l or "set +e" in l or "| tar" in l for x in st for l in ejecutables(x.get("run")))
i_ba = paso(lambda x: "bats tests/" in ejecutables(x.get("run")))
i_en = paso(lambda x: (x.get("run") or "").strip() == "bash tests/ensayo-restauracion.sh")
i_gl = paso(lambda x: (x.get("run") or "").strip() == "gitleaks detect --source . --no-banner --redact")
assert i_co < i_in < i_ba < i_en < i_gl, (i_co, i_in, i_ba, i_en, i_gl)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-boveda-vaultwarden-sqlite 4 'bats tests/ && gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-boveda-vaultwarden-sqlite final 'bats tests/ && python3 -m py_compile scripts/*.py && /home/cesar/bin/carga-segura ensayo-hefesto-boveda-vaultwarden -- bash tests/ensayo-restauracion.sh'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada uno en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-boveda-vaultwarden-sqlite final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-boveda-vaultwarden-sqlite final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni excluye nada.

## Fuera de alcance

- No modificar el software de terceros, su imagen, `compose.yaml`, `compose.smtp.yaml`, `compose.bootstrap.yaml` ni `scripts/`.
- Cifrar `data.tar.gz` dentro del kit (hoy solo lo documenta el límite) es otro trabajo: queda anotado como riesgo.
- No tocar `tests/backup_restore.bats` ni los pasos del workflow no nombrados en la Tarea 4.
- Aceptación funcional de Vaultwarden (clientes, organizaciones, invitaciones, SMTP): fuera.
- No tocar el portal, otros kits ni `~/Dev/personal/mvp`. No desplegar en Coolify. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales, bóvedas ni claves age reales (el ensayo genera todo efímero); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Zona sensible

Este kit guarda una bóveda de contraseñas y claves de firma. Por eso:
- No lo construye MiniMax: lo construye sonnet o Codex.
- La aprobación de la revisión es provisional hasta que la confirme Gemini o Claude (no Codex: el plan lo criticó Copilot,
  misma casa GPT); nunca la misma casa que construyó.
- El ensayo usa solo datos sintéticos generados por él mismo: ninguna bóveda, cuenta, clave ni certificado real, y ninguna
  clave age fija en el repo.
- El `.env` viaja cifrado con age: el ensayo (paso 6) prueba que descifrarlo con una clave incorrecta falla con salida
  distinta de 0 y que con la correcta devuelve exactamente el original.
- Riesgo declarado: `data.tar.gz` sale del kit sin cifrar e incluye las claves de firma; el límite del README y del catálogo
  obliga a cifrarlo fuera del host. Cifrarlo dentro del kit queda fuera de este plan.

PLAN_LISTO
