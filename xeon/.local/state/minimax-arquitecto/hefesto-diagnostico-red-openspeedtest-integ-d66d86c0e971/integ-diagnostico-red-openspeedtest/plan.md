# Plan: integración del kit `hefesto-diagnostico-red-openspeedtest` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A».
El kit despliega OpenSpeedTest v2.0.6 detrás de un gateway Caddy con Basic Auth, **sin base de datos ni volúmenes**: lo
único con estado es su configuración. Este plan lo deja en el estado de cierre del grupo A: receta única y su contrato,
respaldo de configuración **probado**, secretos limpios, entrada de catálogo y CI. Base de la rama: `hefesto/main`.

Historia de críticas (todas resueltas DENTRO de las tareas de abajo; no hay secciones que se contradigan):
- Opus, 6-dic, fuera del arnés: 8 objeciones (ensayo sin base de datos, contrato real del kit, verificación autocontenida,
  receta que despliega Coolify, catálogo anclado, CI explícita, `VALIDACION.txt`). Todas aplicadas.
- Copilot cuenta 2 (otra casa), ronda 1, 6-dic: 5 objeciones de fondo. Aplicadas: contradicciones entre tareas y
  correcciones (el plan se reescribió entero), verificación del ensayo con comprobaciones reales, test de la receta sobre el
  compose que despliega Coolify, test del catálogo exacto, CI sin «copiar gokapi» ni trivy. Contestada: «no existe gitleaks
  8.18.4» es falsa; la CI de referencia de gokapi lo descarga de su release oficial (`.github/workflows/ci.yml:29` en
  `hefesto/main` de gokapi). Sí era cierta la falta de checksum: la Tarea 4 lo verifica.
- Copilot cuenta 2, ronda 2: 5 objeciones. Aplicadas: `.env.example` comparado entero; el ensayo copia del árbol de trabajo
  (no `git archive`); catálogo y workflow comprobados con su estructura completa. Contestada: «PyYAML no se instala hasta la
  Tarea 4» es falsa en local: PyYAML 6.0.3 está instalado en el host (medido el 6-dic, `python3 -c 'import yaml'`), y en la
  CI el paso 1 lo instala antes de `bats`. El ensayo corre en el worktree, que sí es un repo git.
- Copilot cuenta 2, ronda 3: 5 objeciones. Aplicadas: catálogo con todos los literales y textos no vacíos; instalación de
  gitleaks completa y comprobada; `runs-on`; alcance de aceptación limitado a render y contrato (Fuera de alcance).
  Contestada: «la copia del ensayo no tiene `.git` y `coolify-check-test.sh` lo necesita» confunde dos cosas: la copia
  temporal solo la usa el ensayo para correr `scripts/*.py`; `coolify-check-test.sh` y todas las verificaciones corren
  en el worktree real (repo git), desde su raíz.
- Copilot cuenta 2, ronda 4 (salió sin línea de veredicto, con 4 objeciones): aplicadas las 4: `fetch-depth: 0` (el test
  de coolify-check lee `git show 2b9db73:compose.yaml`, `tests/coolify-check-test.sh:105`); Python 3.12 e instalación de
  bats/shellcheck comprobadas; catálogo con valores exactos; sin lectura de otros checkouts (el plan ya dicta todo).
- Copilot cuenta 2, ronda 5: 4 objeciones. Aplicadas 3: imágenes renderizadas iguales a las de `compose.yaml`; checksum de
  gitleaks verificado sobre su propia entrada (no `--ignore-missing`); instalación de gitleaks en un único `run` con
  `set -euo pipefail`, comprobado. Contestada 1: el test de variables detecta solo las obligatorias a propósito; las
  `${X:-valor}` tienen valor por defecto y no van en `.env.example` (regla de la plantilla del grupo A). El test además
  fija que hoy son exactamente dos, así que una obligatoria nueva lo hace fallar.
- Ronda 6 (Copilot cuenta 3, 9-dic; las rondas 6 previas de Copilot 2 y agy2 no respondieron por cuota): 4 objeciones.
  Aplicada la de fondo: el ensayo registra la fecha REAL de ejecución, no una fija. Aplicadas las 2 de forma: `S` definido
  abajo; las verificaciones corren en el worktree git (contiene el commit 2b9db73). Contestada: «la fila Pendiente está en
  la línea 3 de CATALOGO.md» es falsa: la línea 1 es el título, la 2 la cabecera, la 3 el separador y la 4 la fila
  (`CATALOGO.md:4`, medido el 9-dic); `splitlines()[3]` devuelve el texto «Despliegue, seguridad de imagen, …».
  El test igual exige ahora que `pendientes` no esté vacío.
- Ronda 7 (Copilot cuenta 3): 4 objeciones. Aplicadas: `tests/coolify-check-test.sh:68-69` regenera `tests/fixtures`
  (versionados), así que toda verificación que lo corre exige después `git diff --exit-code -- tests/fixtures`; modo del
  `.env` en el respaldo precisado y comprobado en el ensayo. Contestadas: (1) «`split("|")[-1]` devuelve vacío» es falsa:
  el test hace `.strip("|")` ANTES de dividir, lo que quita el `|` final (medido: devuelve «Despliegue, seguridad de
  imagen, HTTP/carga y coherencia de medición reales»); (2) las rutas absolutas son del host donde corre el constructor
  y están definidas en «Convenciones de ejecución».
- Ronda 8 (Copilot cuenta 3): 1 objeción, aplicada: el `git diff --exit-code -- tests/fixtures` va también en el paso 6
  de la CI y en la verificación final.
- Ronda 9 (Copilot cuenta 3): 2 objeciones. Aplicada la de fondo: la CI (paso 6b) y la verificación final corren
  también el ensayo de restauración. Contestada la de forma (repetida de las rondas 6 y 7): las rutas absolutas son las
  del host donde corre el constructor, definidas una sola vez en «Convenciones de ejecución».
- Ronda 10 (Copilot cuenta 3): CRITICA: OK. El sello lo rechazó la compuerta de patrones por falta del encabezado
  `## Diagnóstico` (los hechos ya estaban, sin título); se añadió el encabezado y se volvió a criticar.
- Ronda 11 (Copilot cuenta 3, mismo plan más ese encabezado): 3 objeciones. Aplicada la de fondo real: el ensayo silencia
  la salida propia de `backup.py`/`check_backup.py`/`restore_config.py` para que imprima solo las 4 líneas. Contestadas:
  (1) exigir la fecha de hoy en la verificación haría fallar cualquier verificación hecha otro día; el plan exige el
  formato en `VALIDACION.txt` y que el catálogo use la MISMA fecha que `VALIDACION.txt` (test de la Tarea 3);
  (2) el worktree git es la raíz real de trabajo (repetida de las rondas 6, 7 y 9).
- Ronda 12 (Copilot cuenta 3): 2 objeciones, ambas ya contestadas (copia sin `.git`; fecha de `VALIDACION.txt`).
  Sellado por decisión del coordinador dev-8e (9-dic): R10 dio OK; R11 y R12 solo traen objeciones ya contestadas en el plan (artefacto de la copia sin .git y fecha ya exigida). Crítica adjunta: `critica-otra-casa-12-adjunta-al-sello.md`.

## Diagnóstico

Hechos del kit que este plan usa (medidos el 6-dic sobre `hefesto/main`, HEAD 54678c3):
- `compose.yaml` en la raíz, servicios `app` (`compose.yaml:3`, imagen `openspeedtest/latest:v2.0.6@sha256:a6a7e3b3…`) y
  `gateway` (`compose.yaml:20`, `caddy:2-alpine@sha256:d8542f48…`); variables obligatorias `BASIC_AUTH_USER` y
  `BASIC_AUTH_HASH` con `:?` (`compose.yaml:26-27`); único montaje, el bind `./ops:/ops:ro` (`compose.yaml:29`).
- `scripts/coolify-check.sh:18` valida `compose_files=(compose.yaml)`: **Coolify despliega el `compose.yaml` de la raíz.**
- Respaldo: `scripts/common.py:4` fija `CONFIG` = `.env`, `compose.yaml`, `compose.bootstrap.yaml`, `ops/Caddyfile`,
  `ops/gateway-start.sh`; `scripts/backup.py` los copia a `backups/<fecha>/` con `manifest.json` (sha256 de cada uno);
  `scripts/check_backup.py <dir>` sale 0 si el manifest y los sha256 cuadran y 1 si no (`SystemExit('texto')`);
  `scripts/restore_config.py <respaldo> <carpeta-nueva>` verifica y copia, y falla si la carpeta ya existe
  (`restore_config.py:6`, `exist_ok=False`). No hay `scripts/restore.py` ni hace falta.
- `.env` lo crea `scripts/configure.py` con `BASIC_AUTH_USER=<u>` y `BASIC_AUTH_HASH='<bcrypt cost 12>'`
  (`configure.py:7,9`); el respaldo lo copia en claro: contiene el hash bcrypt, no la clave.
- `.env.example` raíz trae valores (`BASIC_AUTH_USER=hefesto`, `BASIC_AUTH_HASH='REEMPLAZAR_CON_BCRYPT_COST_12'`).
- No hay `deploy/`, `catalogo.yaml`, `tests/receta.bats`, `tests/ensayo-restauracion.sh`, `.github/workflows/` ni
  `.gitleaks.toml`. Existe `tests/coolify-check-test.sh` (pruebas de `coolify-check.sh`) y nadie lo corre.
- Licencias: `LICENSE-OpenSpeedTest.md` es MIT; Caddy es Apache-2.0.

No hace falta leer otros repos: el contenido exacto de cada archivo está dictado en las tareas.

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando de verificación se corre desde la raíz del worktree git
  `/home/cesar/ai-worktrees/hefesto-diagnostico-red-openspeedtest-integ` (contiene el commit `2b9db73` que usa
  `tests/coolify-check-test.sh:105`), nunca desde una copia sin `.git`.
- `<FECHA>` = la fecha real del día en que corre el ensayo (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. El trabajo es una receta de despliegue, un script de ensayo lineal, tests bats, una entrada YAML y
un workflow; no hay jerarquías ni variantes de comportamiento en código propio que un patrón ordene.

## Docker permitido

Solo `docker compose ... config` (render, sin levantar nada) en la Tarea 1. El ensayo de la Tarea 2 NO usa Docker ni
`carga-segura`. Nunca `docker run/ps/rm/stop/prune`. Nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`.

## Tarea 1: Receta de despliegue y su contrato

La receta es el `compose.yaml` de la raíz (lo que despliega Coolify; no se crea `deploy/compose.yaml`).
Archivos:
- `.env.example` (raíz): solo nombres, exactamente estas dos líneas: `BASIC_AUTH_USER=` y `BASIC_AUTH_HASH=`.
- `deploy/README.md` (crear): orden de instalación (`python3 scripts/configure.py` crea `.env`; en Coolify las variables se
  cargan en la UI y los `$` del hash se escriben `$$`, como dice `README.md:36`); qué se respalda (los 5 archivos de
  `CONFIG`; no hay base de datos ni volúmenes); cada cuánto (tras cada cambio de configuración); cómo se restaura
  (`check_backup.py` y luego `restore_config.py <respaldo> <carpeta-nueva>`); y este **límite**: el respaldo contiene `.env`
  en claro (hash bcrypt, no la clave); la carpeta del respaldo se crea 0700 y cada archivo conserva el modo de su
  original (`shutil.copy2`), así que `.env` queda 0600 si lo creó `configure.py`; se guarda cifrado fuera del host.
- `tests/receta.bats` (crear), completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "la receta es el compose.yaml de la raíz, el mismo que valida coolify-check" {
  [ -f "$RAIZ/compose.yaml" ] && [ ! -e "$RAIZ/deploy/compose.yaml" ]
  grep -qxF 'compose_files=(compose.yaml)' "$RAIZ/scripts/coolify-check.sh"
}
@test ".env.example solo declara nombres, nunca valores" {
  run grep -nE '^[[:space:]]*[A-Za-z_][A-Za-z0-9_]*=[^[:space:]]' "$RAIZ/.env.example"
  [ "$status" -eq 1 ]
}
@test ".env.example declara toda variable obligatoria de compose.yaml" {
  [ "$(cat "$RAIZ/.env.example")" = "$(printf 'BASIC_AUTH_USER=\nBASIC_AUTH_HASH=')" ]
  vars="$(grep -oE '\$\{[A-Za-z_][A-Za-z0-9_]*(:\?|\?|\})' "$RAIZ/compose.yaml" | sed -E 's/^\$\{([A-Za-z0-9_]+).*/\1/' | sort -u)"
  [ "$vars" = "$(printf 'BASIC_AUTH_HASH\nBASIC_AUTH_USER')" ]
  for v in $vars; do grep -qxE "${v}=" "$RAIZ/.env.example" || { echo "falta $v"; false; }; done
}
@test "compose.yaml renderiza con la plantilla y conserva imágenes por digest" {
  T="$(mktemp)"; sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/' "$RAIZ/.env.example" > "$T"
  run docker compose --env-file "$T" -f "$RAIZ/compose.yaml" config
  rm -f "$T"
  [ "$status" -eq 0 ]
  [ "$(grep -oE 'image: \S+' <<<"$output" | sort)" = "$(grep -oE 'image: \S+' "$RAIZ/compose.yaml" | sort)" ]
  [ "$(grep -cE 'image: .+@sha256:[0-9a-f]{64}' <<<"$output")" -eq 2 ]
}
```
Verificación: `bash $S/verificar.sh integ-diagnostico-red-openspeedtest 1 'bats tests/receta.bats && bash tests/coolify-check-test.sh && git diff --exit-code -- tests/fixtures'` → sale 0.

## Tarea 2: Respaldo de configuración probado de verdad

Archivos: `tests/ensayo-restauracion.sh` (crear); `VALIDACION.txt` (agregar una línea, ver abajo). No se modifica ningún
`scripts/*.py`: el contrato del kit es el que describen los hechos de arriba (códigos 0/1, manifest con `product`,
`version`, `status` y `sha256`; `restore_config.py` posicional). Cambiar ese contrato queda fuera de alcance.
El ensayo (bash, `set -euo pipefail`, sin Docker ni red), con un `trap` que borra su carpeta temporal. Se ejecuta desde la
raíz del worktree (repo git); la copia temporal es solo para no tocar el árbol real al correr `scripts/*.py`:
1. `T=$(mktemp -d)`; crea `$T/kit` y copia del árbol de trabajo (con `cp -p`, conservando rutas) SOLO `scripts/` y los 4
   archivos de `CONFIG` distintos de `.env`. Nunca copia `.git`, `backups/` ni un `.env` existente.
2. Escribe `$T/kit/.env` sintético, con modo 0600 (`umask 077` antes de crearlo), con el formato de `configure.py:9`: `BASIC_AUTH_USER=ensayo` y
   `BASIC_AUTH_HASH='$2b$12$<53 caracteres de [./A-Za-z0-9] generados al vuelo>'` (no es el hash de ninguna clave).
3. `python3 "$T/kit/scripts/backup.py"`; el respaldo es el único directorio en `$T/kit/backups/`. Cuenta las claves de
   `sha256` de su `manifest.json` y comprueba que son las 5 de `CONFIG`, que la carpeta del respaldo es 0700
   (`stat -c %a` = `700`) y que su `.env` es 0600 (`stat -c %a` = `600`). Imprime `backed_files=5`.
4. `python3 "$T/kit/scripts/check_backup.py" <respaldo>` debe salir 0.
5. Copia el respaldo a `$T/corrupto`, cambia un byte de `$T/corrupto/ops/Caddyfile`, y `check_backup.py $T/corrupto` debe
   salir distinto de 0. Imprime `corrupt_rejected=1`.
6. `python3 "$T/kit/scripts/restore_config.py" <respaldo> "$T/destino"` debe salir 0; para cada una de las 5 rutas de
   `CONFIG`, el sha256 de `$T/destino/<ruta>` es igual al de `$T/kit/<ruta>`. Imprime `restored_files=5`.
7. Repite la restauración sobre `$T/destino`, que ya existe: debe salir distinto de 0. Imprime `existing_dest_rejected=1`.
Los scripts del kit imprimen su propio texto («Configuracion respaldada: …», «Verificado: …»): el ensayo los corre con
stdout a `/dev/null` (stderr se conserva). Cada línea del contrato se imprime SOLO después de su comprobación; cualquier
comprobación fallida sale 1 sin imprimir la línea.
Las 4 líneas, exactamente, en ese orden: `backed_files=5`, `corrupt_rejected=1`, `restored_files=5`, `existing_dest_rejected=1`.
`VALIDACION.txt`: conserva el texto actual y agrega al final
`<FECHA>: ensayo de respaldo de configuración (tests/ensayo-restauracion.sh): <las 4 líneas reales separadas por espacio>.`
Verificación (autocontenida):
`bash $S/verificar.sh integ-diagnostico-red-openspeedtest 2 'O=$(mktemp); bash tests/ensayo-restauracion.sh > "$O"; rc=$?; cat "$O"; diff <(printf "backed_files=5\ncorrupt_rejected=1\nrestored_files=5\nexisting_dest_rejected=1\n") "$O" && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-diagnostico-red-openspeedtest 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && grep -qE "^20[0-9]{2}-[0-9]{2}-[0-9]{2}: ensayo de respaldo de configuración \(tests/ensayo-restauracion.sh\): backed_files=5 corrupt_rejected=1 restored_files=5 existing_dest_rejected=1\.$" VALIDACION.txt'` → sale 0.

## Tarea 3: Entrada de catálogo

Archivo: `catalogo.yaml` (crear), con exactamente estas claves y valores (los textos libres pueden redactarse, las líneas
marcadas con ← son literales):
```yaml
# Entrada de catálogo del kit. Fuente de verdad del kit; el portal la consume.
id: hefesto-diagnostico-red-openspeedtest            # ←
nombre: Hefesto Diagnóstico de Red                    # ←
categoria: diagnostico-de-red                        # ←
software:
  nombre: OpenSpeedTest                              # ←
  version: v2.0.6                                    # ←
  imagen: <la línea image de compose.yaml:3, entera> # ←
  upstream: https://github.com/openspeedtest/Speed-Test
  licencia: MIT                                      # ← (LICENSE-OpenSpeedTest.md)
  componentes:
    - nombre: Caddy (gateway)
      imagen: <la línea image de compose.yaml:20, entera>  # ←
      licencia: Apache-2.0                           # ←
receta:
  compose: compose.yaml                              # ←
  instrucciones: deploy/README.md                    # ←
  variables_ejemplo: .env.example                    # ←
respaldo:
  alcance: configuración (5 archivos de scripts/common.py CONFIG); sin base de datos ni volúmenes   # ←
  scripts: [scripts/backup.py, scripts/check_backup.py, scripts/restore_config.py]   # ←
  limite: el respaldo contiene .env en claro (hash bcrypt, no la clave); guardarlo cifrado fuera del host   # ←
  ensayo: tests/ensayo-restauracion.sh               # ←
  ensayo_resultado: "backed_files=5 corrupt_rejected=1 restored_files=5 existing_dest_rejected=1, <FECHA>"   # ← (solo si la Tarea 2 dio exactamente esas líneas; si no, bloqueo.md)
despliegue:
  plataforma: coolify
  estado: no-desplegado                              # ←
  url: null                                          # ←
  verificado: "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"
pendientes: <el texto de la columna «Pendiente» de CATALOGO.md:4, literal>
```
(Los comentarios `# ←` no van en el archivo.) Añade a `tests/receta.bats`:
```bash
@test "catalogo.yaml es YAML válido y declara exactamente lo del kit" {
  run python3 - "$RAIZ" <<'PY'
import re, sys, yaml, pathlib
r = pathlib.Path(sys.argv[1]); c = yaml.safe_load((r / "catalogo.yaml").read_text())
imgs = re.findall(r"^\s*image:\s*(\S+)", (r / "compose.yaml").read_text(), re.M)
pend = (r / "CATALOGO.md").read_text().splitlines()[3].strip("|").split("|")[-1].strip()
s, d, b = c["software"], c["despliegue"], c["respaldo"]
assert c["id"] == "hefesto-diagnostico-red-openspeedtest"
assert (s["nombre"], s["version"], s["licencia"]) == ("OpenSpeedTest", "v2.0.6", "MIT")
assert s["imagen"] == imgs[0] and s["componentes"][0]["imagen"] == imgs[1] and s["componentes"][0]["licencia"] == "Apache-2.0"
assert c["receta"] == {"compose": "compose.yaml", "instrucciones": "deploy/README.md", "variables_ejemplo": ".env.example"}
assert b["scripts"] == ["scripts/backup.py", "scripts/check_backup.py", "scripts/restore_config.py"]
assert b["ensayo"] == "tests/ensayo-restauracion.sh"
assert re.fullmatch(r"backed_files=5 corrupt_rejected=1 restored_files=5 existing_dest_rejected=1, \d{4}-\d{2}-\d{2}", b["ensayo_resultado"])
assert b["ensayo_resultado"][-10:] in (r / "VALIDACION.txt").read_text()
assert (c["nombre"], c["categoria"]) == ("Hefesto Diagnóstico de Red", "diagnostico-de-red")
assert b["alcance"] == "configuración (5 archivos de scripts/common.py CONFIG); sin base de datos ni volúmenes"
assert b["limite"] == "el respaldo contiene .env en claro (hash bcrypt, no la clave); guardarlo cifrado fuera del host"
assert d["estado"] == "no-desplegado" and d["url"] is None
assert pend and c["pendientes"] == pend
assert set(c) == {"id", "nombre", "categoria", "software", "receta", "respaldo", "despliegue", "pendientes"}
assert set(s) == {"nombre", "version", "imagen", "upstream", "licencia", "componentes"} and len(s["componentes"]) == 1
assert set(s["componentes"][0]) == {"nombre", "imagen", "licencia"}
assert set(b) == {"alcance", "scripts", "limite", "ensayo", "ensayo_resultado"}
assert set(d) == {"plataforma", "estado", "url", "verificado"} and d["plataforma"] == "coolify"
assert s["upstream"] == "https://github.com/openspeedtest/Speed-Test" and s["componentes"][0]["nombre"] == "Caddy (gateway)"
assert d["verificado"] == "2026-12-06: proyecto hefesto en Coolify sin aplicaciones; alta manual pendiente"
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-diagnostico-red-openspeedtest 3 'bats tests/receta.bats'` → sale 0 (5 tests).

## Tarea 4: CI y secretos

Archivo: `.github/workflows/ci.yml` (crear; no hay ningún workflow). Un solo job `validar` en `ubuntu-latest`, con
`permissions: contents: read` a nivel de workflow, disparado en `push` y `pull_request`. Acciones: `actions/checkout@v4` con `fetch-depth: 0` (el test de coolify-check lee un commit antiguo) y `actions/setup-python@v5`
con `python-version: "3.12"`. Pasos, en este orden:
1. Instalar `sudo apt-get install -y bats shellcheck` y `pip install pyyaml==6.0.3`.
2. Instalar gitleaks 8.18.4 verificando su checksum oficial, en un solo `run` con `set -euo pipefail`:
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt`,
   `grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256`,
   `test "$(wc -l < gitleaks.sha256)" -eq 1`, `sha256sum -c gitleaks.sha256`, `tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks`,
   `sudo install -m 0755 gitleaks /usr/local/bin/gitleaks` y `gitleaks version`. Si cualquiera falla, el paso falla.
3. `bash -n` y `shellcheck -S warning` sobre `tests/*.sh` y `scripts/*.sh`.
4. `python3 -m py_compile scripts/*.py`.
5. `bats tests/receta.bats` (incluye el render de `compose.yaml` y el catálogo).
6. `bash tests/coolify-check-test.sh && git diff --exit-code -- tests/fixtures` (en un mismo `run`).
6b. `bash tests/ensayo-restauracion.sh` (sin Docker ni red; corre igual en la CI).
7. `gitleaks detect --source . --no-banner --redact`.
Sin trivy (no existe job que conservar; añadirlo queda fuera de alcance). La CI SÍ corre el ensayo (paso 6b).
Sin `.gitleaks.toml` salvo que gitleaks dé un falso positivo real; en ese caso solo `[allowlist]` con la ruta exacta y el
motivo en un comentario.
Añade a `tests/receta.bats`:
```bash
@test "el workflow es YAML válido, de solo lectura, y corre la receta, coolify-check y gitleaks verificado" {
  W="$RAIZ/.github/workflows/ci.yml"
  python3 - "$W" <<'PY2'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
on = d.get("on", d.get(True))          # PyYAML lee la clave on: como True
assert set(on) == {"push", "pull_request"}
assert d["jobs"]["validar"]["runs-on"] == "ubuntu-latest"
assert d["permissions"] == {"contents": "read"} and list(d["jobs"]) == ["validar"]
pasos = [p.get("uses") or p.get("run", "") for p in d["jobs"]["validar"]["steps"]]
txt = "\n".join(pasos)
st = d["jobs"]["validar"]["steps"]
co = [x for x in st if (x.get("uses") or "").startswith("actions/checkout@")]
py = [x for x in st if (x.get("uses") or "").startswith("actions/setup-python@")]
assert co and co[0].get("with", {}).get("fetch-depth") == 0
assert py and str(py[0].get("with", {}).get("python-version")) == "3.12"
gl = [x.get("run", "") for x in st if "gitleaks_8.18.4_linux_x64.tar.gz" in x.get("run", "")]
assert len(gl) == 1, "la instalación de gitleaks va en un único run"
g = gl[0]
partes = ["set -euo pipefail", "releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz",
          "releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt", "gitleaks.sha256", "sha256sum -c gitleaks.sha256",
          "tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks", "install -m 0755 gitleaks /usr/local/bin/gitleaks", "gitleaks version"]
pg = [g.find(x) for x in partes]
assert all(q >= 0 for q in pg) and pg == sorted(pg), list(zip(partes, pg))
assert "--ignore-missing" not in g
orden = ["actions/checkout@v4", "actions/setup-python@v5", "apt-get install -y bats shellcheck", "pyyaml==6.0.3", "sha256sum -c gitleaks.sha256",
         "shellcheck -S warning", "py_compile", "bats tests/receta.bats", "bash tests/coolify-check-test.sh && git diff --exit-code -- tests/fixtures", "bash tests/ensayo-restauracion.sh",
         "gitleaks detect --source . --no-banner --redact"]
pos = [txt.find(x) for x in orden]
assert all(p >= 0 for p in pos) and pos == sorted(pos), list(zip(orden, pos))
PY2
  grep -qF 'bats tests/receta.bats' "$W"
  grep -qF 'bash tests/coolify-check-test.sh && git diff --exit-code -- tests/fixtures' "$W"
  grep -qF 'sha256sum -c gitleaks.sha256' "$W"
  grep -qF 'gitleaks detect --source . --no-banner --redact' "$W"
}
```
Verificación: `bash $S/verificar.sh integ-diagnostico-red-openspeedtest 4 'bats tests/receta.bats && gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-diagnostico-red-openspeedtest final 'bats tests/receta.bats && bash tests/coolify-check-test.sh && git diff --exit-code -- tests/fixtures && bash tests/ensayo-restauracion.sh && python3 -m py_compile scripts/*.py'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada escáner en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-diagnostico-red-openspeedtest final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-diagnostico-red-openspeedtest final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni se excluye
ningún archivo para pasar.

## Fuera de alcance

- No modificar el software de terceros, sus imágenes ni `compose.yaml`; no modificar `scripts/*.py` ni `ops/*`.
- Aceptación funcional real (levantar OpenSpeedTest/Caddy, HTTP, Basic Auth, medición): fuera de alcance; este plan acepta
  solo render del compose y contrato de receta, respaldo, catálogo y CI. Sigue pendiente en el catálogo (`pendientes`).
- No crear `deploy/compose.yaml`; no cambiar los códigos de salida ni el formato del manifest del respaldo.
- No tocar el portal, el bundle del catálogo, otros kits ni los checkouts de `~/Dev/personal/mvp`.
- No desplegar en Coolify ni llamar a su API. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales (el ensayo crea uno sintético solo en su carpeta temporal); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

PLAN_LISTO
