# Plan: cierre de integración del kit `hefesto-formularios-formbricks` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A». Reescrito a
la medida (9-dic) desde la plantilla validada `integ-diagnostico-red-openspeedtest` y el plan sellado
`integ-finanzas-actual-budget` (mismo caso: kit casi integrado). Este kit YA trae en la rama receta `deploy/`, catálogo,
suite bats y una prueba REAL con Docker (`tests/e2e/respaldo_real.sh`: Postgres del kit, respaldo en frío, borrado,
restauración). Este plan cubre solo lo que falta: la evidencia fechada de esa prueba (`VALIDACION.txt`) enlazada al catálogo,
que la CI la ejecute y que gitleaks se instale verificado.

## Diagnóstico

Hechos medidos el 9-dic en el worktree (rama `feature/integracion-ensayo-6dic`, HEAD a884b4d):
- `tests/e2e/respaldo_real.sh`: proyecto propio `e2e-formularios-$$` con `down -v` en el `trap` (`:18-29`); levanta solo el
  servicio `postgres` del kit, siembra una fila, corre backup → check → borra tabla y vacía volúmenes → restore, e imprime
  `filas_antes=<n>` (`:70`), `tablas_tras_borrado=<n>` (`:80`), `restored_rows=<n>` (`:89`) y
  `OK: respaldo y restauracion reales verificados` (`:91`); sale 1 si no vuelve la fila (`:90`). Los scripts del kit que
  llama imprimen además sus propias líneas.
- `catalogo.yaml:122-123`: `prueba_real: tests/e2e/respaldo_real.sh` y `ultima_prueba: 2026-12-06, postgres del kit
  (pgvector pg18) en Docker, restored_rows=1`, **sin evidencia versionada**: no existe `VALIDACION.txt`.
- `.github/workflows/ci.yml`: job `validar`, `timeout-minutes: 10` (`:31`), checkout con `fetch-depth: 0` (`:33-36`), paso
  «Instalar herramientas» (`:38-46`) que baja gitleaks con `curl … | tar xz` **sin verificar checksum** (`:43`), suite bats
  (`:58-61`) y gitleaks (`:68-71`). **No ejecuta `tests/e2e/respaldo_real.sh`** (`bats tests/` no corre `.sh`) ni instala PyYAML.

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando corre desde la raíz del worktree git `/home/cesar/ai-worktrees/hefesto-formularios-formbricks-integ`
  (el constructor trabaja ahí, con historial completo; la copia que ve un crítico no trae `.git`).
- Los tests nuevos usan PyYAML: en local debe pasar `python3 -c 'import yaml'` (instalado en el Xeon, 6.0.3); en la CI lo
  instala el paso «Instalar herramientas» (Tarea 2).
- `<FECHA>` = la fecha real del día en que corre la prueba (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Una línea de evidencia, dos líneas de YAML, pasos de workflow y tests; sin código propio con variantes.

## Docker permitido

Solo para `tests/e2e/respaldo_real.sh` (Tarea 1) y los render de la suite bats existente:
- en el Xeon se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-formularios-formbricks -- bash tests/e2e/respaldo_real.sh`;
  en la CI de GitHub (runner efímero, sin carga-segura) corre directo (Tarea 2);
- usa su propio proyecto efímero, eliminado en su `trap`; nunca `docker ps -a/rm/stop/prune` ajenos;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`.

## Tarea 1: Evidencia fechada de la prueba real, enlazada al catálogo

Archivos: `VALIDACION.txt` (crear), `catalogo.yaml` (solo la línea `ultima_prueba` y una línea nueva `validacion`),
`tests/validacion.bats` (crear). No se modifica `tests/e2e/respaldo_real.sh`, `scripts/*`, los compose ni `deploy/`.
1. Correr la prueba real con carga-segura y guardar su salida. Debe salir 0 y, filtrada con
   `grep -E '^(filas_antes|tablas_tras_borrado|restored_rows)=|^OK: '`, ser exactamente `filas_antes=1`,
   `tablas_tras_borrado=0`, `restored_rows=1` y `OK: respaldo y restauracion reales verificados`.
2. `VALIDACION.txt`: una línea `<FECHA>: prueba real (tests/e2e/respaldo_real.sh): filas_antes=1 tablas_tras_borrado=0 restored_rows=1.`
3. `catalogo.yaml:123` pasa a `  ultima_prueba: <FECHA>, postgres del kit (pgvector pg18) en Docker, restored_rows=1`, y justo
   debajo una línea nueva `  validacion: VALIDACION.txt` (misma sangría). Ninguna otra línea del catálogo cambia.
4. `tests/validacion.bats`, completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "la última línea de VALIDACION.txt registra la prueba real con su resultado" {
  tail -n1 "$RAIZ/VALIDACION.txt" | grep -qE '^20[0-9]{2}-[0-9]{2}-[0-9]{2}: prueba real \(tests/e2e/respaldo_real\.sh\): filas_antes=1 tablas_tras_borrado=0 restored_rows=1\.$'
}
@test "ultima_prueba del catálogo tiene la fecha de la última línea de VALIDACION.txt y la enlaza" {
  f="$(tail -n1 "$RAIZ/VALIDACION.txt" | cut -c1-10)"
  [ "$(grep -A1 -E '^  ultima_prueba: ' "$RAIZ/catalogo.yaml")" = "$(printf '  ultima_prueba: %s, postgres del kit (pgvector pg18) en Docker, restored_rows=1\n  validacion: VALIDACION.txt' "$f")" ]
  grep -qxF '  prueba_real: tests/e2e/respaldo_real.sh' "$RAIZ/catalogo.yaml"
  [ -f "$RAIZ/tests/e2e/respaldo_real.sh" ]
}
```
Verificación (autocontenida, el mismo día de la prueba):
`bash $S/verificar.sh integ-formularios-formbricks 1 'O=$(mktemp); /home/cesar/bin/carga-segura ensayo-hefesto-formularios-formbricks -- bash tests/e2e/respaldo_real.sh > "$O"; rc=$?; cat "$O"; diff <(printf "filas_antes=1\ntablas_tras_borrado=0\nrestored_rows=1\nOK: respaldo y restauracion reales verificados\n") <(grep -E "^(filas_antes|tablas_tras_borrado|restored_rows)=|^OK: " "$O") && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-formularios-formbricks 1 '[ "$(tail -n1 VALIDACION.txt | cut -c1-10)" = "$(date +%F)" ] && bats tests/ && git diff --exit-code HEAD~1 -- tests/e2e scripts deploy compose.yaml compose.bootstrap.yaml compose.rehearsal.yaml'` → sale 0
(`HEAD~1` = el commit anterior al de esta tarea; la tarea va en un solo commit).

## Tarea 2: La CI ejecuta la prueba real y verifica gitleaks

Archivo: `.github/workflows/ci.yml`. Cambios exactos, sin tocar el resto (triggers, permisos, concurrencia, checkout con
`fetch-depth: 0`, sintaxis, shellcheck, compose válido):
1. `timeout-minutes: 10` pasa a `timeout-minutes: 25` (la prueba real descarga la imagen de Postgres y la levanta dos veces).
2. El `run` de «Instalar herramientas» queda con líneas ejecutables EXACTAMENTE, en orden:
   `set -euo pipefail`, `sudo apt-get update`, `sudo apt-get install -y --no-install-recommends bats shellcheck`,
   `pip install pyyaml==6.0.3`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt`,
   `grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256`,
   `test "$(wc -l < gitleaks.sha256)" -eq 1`, `sha256sum -c gitleaks.sha256`, `tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks`,
   `sudo install -m 0755 gitleaks /usr/local/bin/gitleaks`, `gitleaks version`, `docker compose version`.
3. Después de «Suite bats» y antes de «Compose valido», un paso nuevo `- name: Prueba real de respaldo y restauracion` con
   `run: bash tests/e2e/respaldo_real.sh` (exacto).
4. Añadir a `tests/validacion.bats`:
```bash
@test "el workflow verifica gitleaks por checksum y corre la suite, la prueba real y gitleaks en orden" {
  run python3 - "$RAIZ/.github/workflows/ci.yml" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1])); assert d["permissions"] == {"contents": "read"}
j = d["jobs"]["validar"]; assert j["timeout-minutes"] == 25; st = j["steps"]
def ejecutables(run):
    return [l.strip() for l in (run or "").splitlines() if l.strip() and not l.strip().startswith(("#", "echo", "printf"))]
def paso(pred):
    k = [i for i, x in enumerate(st) if pred(x)]; assert len(k) == 1, k; return k[0]
i_co = paso(lambda x: x.get("uses") == "actions/checkout@v4"); assert st[i_co].get("with", {}).get("fetch-depth") == 0
U = "https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/"
req = ["set -euo pipefail", "sudo apt-get update", "sudo apt-get install -y --no-install-recommends bats shellcheck",
       "pip install pyyaml==6.0.3", "curl -sSfLO " + U + "gitleaks_8.18.4_linux_x64.tar.gz", "curl -sSfLO " + U + "gitleaks_8.18.4_checksums.txt",
       "grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256",
       'test "$(wc -l < gitleaks.sha256)" -eq 1', "sha256sum -c gitleaks.sha256", "tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks",
       "sudo install -m 0755 gitleaks /usr/local/bin/gitleaks", "gitleaks version", "docker compose version"]
i_in = paso(lambda x: req[4] in ejecutables(x.get("run")))
assert ejecutables(st[i_in]["run"]) == req, ejecutables(st[i_in]["run"])
assert not any("|| true" in l or "|| :" in l or "set +e" in l or "| tar" in l for x in st for l in ejecutables(x.get("run")))
i_ba = paso(lambda x: ejecutables(x.get("run")) == ["set -euo pipefail", "bats tests/"])
i_e2 = paso(lambda x: (x.get("run") or "").strip() == "bash tests/e2e/respaldo_real.sh")
i_cv = paso(lambda x: ejecutables(x.get("run")) == ["set -euo pipefail", "docker compose --env-file .env.example -f compose.yaml config --quiet"])
i_gl = paso(lambda x: ejecutables(x.get("run")) == ["set -euo pipefail", "gitleaks detect --source . --no-banner --redact --exit-code 1"])
assert i_co < i_in < i_ba < i_e2 < i_cv < i_gl, (i_co, i_in, i_ba, i_e2, i_cv, i_gl)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-formularios-formbricks 2 'bats tests/ && gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-formularios-formbricks final 'bats tests/ && python3 -m py_compile scripts/*.py && /home/cesar/bin/carga-segura ensayo-hefesto-formularios-formbricks -- bash tests/e2e/respaldo_real.sh'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada uno en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-formularios-formbricks final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-formularios-formbricks final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni excluye nada.

## Fuera de alcance

- No modificar el software de terceros, sus imágenes, los compose, `deploy/`, `scripts/` ni `tests/e2e/respaldo_real.sh`.
- En `catalogo.yaml` solo los dos cambios de la Tarea 1. El cifrado del respaldo (hoy `.env` en claro, «pendiente alinear con
  el contrato age», `catalogo.yaml:118-120`) es otro trabajo.
- No tocar `tests/compose.bats`, `tests/deploy.bats` ni los pasos del workflow no nombrados en la Tarea 2.
- Aceptación funcional real de Formbricks (encuestas, correo, login): fuera; la prueba real ejercita solo los datos.
- No tocar el portal, otros kits ni `~/Dev/personal/mvp`. No desplegar en Coolify. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales (la prueba crea uno sintético en su carpeta temporal); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Historia de críticas

- Copilot cuenta 3, ronda 1 (9-dic): 2 objeciones de forma, aplicadas: el `git diff --exit-code` de la Tarea 1 incluye
  `compose.bootstrap.yaml` y `compose.rehearsal.yaml`; el test del workflow exige el paso «Compose valido» con su comando exacto.

PLAN_LISTO
