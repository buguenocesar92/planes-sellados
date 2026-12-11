# Plan: cierre de integración del kit `hefesto-finanzas-actual-budget` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A». Reescrito a
la medida (9-dic) desde la plantilla validada `integ-diagnostico-red-openspeedtest`. Este kit YA trae casi todo el cierre del
grupo A en `hefesto/develop` (commit 8f4e3ce «Integra el kit en el catalogo»): receta `deploy/`, catálogo, contrato de respaldo
con suite bats y una prueba REAL con Docker (`tests/e2e/respaldo_real.sh`). Este plan cubre solo lo que falta: la evidencia
fechada de esa prueba real (`VALIDACION.txt`) enlazada al catálogo, que la CI la ejecute y que gitleaks se instale verificado.

## Diagnóstico

Hechos medidos el 9-dic en el worktree (rama `feature/integracion-ensayo-6dic`, HEAD 28bbfa4 = `hefesto/develop`):
- Receta: `deploy/compose.yaml` es copia exacta de `compose.yaml` (`tests/deploy.bats:53-60` lo exige con `cmp`);
  `deploy/.env.example` declara solo nombres (`COMPOSE_PROJECT_NAME`, `BASIC_AUTH_USER`, `BASIC_AUTH_HASH`, `BOOTSTRAP_MODE`);
  `deploy/README.md` documenta instalación en Coolify, bootstrap y respaldo. No se tocan.
- Base de datos: SQLite dentro del volumen `data` (`compose.yaml:7,34,68-69`), servicio auxiliar `filetools` en perfil `tools`
  (`compose.yaml:63-67`).
- `tests/e2e/respaldo_real.sh`: prueba real con Docker; proyecto propio `e2e-finanzas-$$` con `down -v` en el `trap`
  (`:20-29`); siembra una SQLite con una fila, corre backup → check → borra tabla y volumen → restore, e imprime
  `filas_antes=<n>` (`:64`), `filas_tras_borrado=<n>` (`:82`), `restored_rows=<n>` (`:89`)
  y `OK: respaldo y restauracion reales verificados` (`:91`); sale 1 si no vuelve la fila (`:90`). Requiere compose ≥ 2.24 (`!reset`).
- `catalogo.yaml:54-55`: `prueba_real: tests/e2e/respaldo_real.sh` y `ultima_prueba: 2026-12-06, volumen Docker con SQLite real,
  restored_rows=1`, sin evidencia versionada que la respalde: **no existe `VALIDACION.txt`**.
- `.github/workflows/ci.yml`: job `validacion` (checkout con `fetch-depth: 0` en `:16-19`, python 3.12, bats sobre `tests/`,
  gitleaks) y job `trivy`. **No ejecuta `tests/e2e/respaldo_real.sh`** (`bats tests/` no corre `.sh`), y gitleaks se descarga
  con `curl … | tar xz` **sin verificar checksum** (`:25-30`).

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando corre desde la raíz del worktree git `/home/cesar/ai-worktrees/hefesto-finanzas-actual-budget-integ`
  (el constructor trabaja ahí, con historial completo).
- Los tests usan PyYAML: en local debe pasar `python3 -c 'import yaml'` (en el Xeon está instalado; si faltara,
  `pip install --user pyyaml==6.0.3`). En la CI lo instala el workflow.
- `<FECHA>` = la fecha real del día en que corre la prueba (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Una línea de evidencia, un campo de YAML, pasos de workflow y tests; no hay código propio con variantes.

## Docker permitido

Solo para `tests/e2e/respaldo_real.sh` (Tarea 1) y el render de `tests/deploy.bats`:
- en el Xeon se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-finanzas-actual-budget -- bash tests/e2e/respaldo_real.sh`;
  en la CI de GitHub (runner efímero, sin carga-segura) corre directo (Tarea 2);
- usa su propio proyecto efímero, eliminado en su `trap`; nunca `docker ps -a/rm/stop/prune` ajenos;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`.

## Tarea 1: Evidencia fechada de la prueba real, enlazada al catálogo

Archivos: `VALIDACION.txt` (crear), `catalogo.yaml` (solo la línea `ultima_prueba`), `tests/validacion.bats` (crear).
No se modifica `tests/e2e/respaldo_real.sh` ni ningún `scripts/*`.
1. Correr la prueba real con carga-segura y guardar su salida. Debe salir 0 y contener exactamente, en este orden, las líneas
   `filas_antes=1`, `filas_tras_borrado=0`, `restored_rows=1` y `OK: respaldo y restauracion reales verificados`.
2. `VALIDACION.txt`: una línea `<FECHA>: prueba real (tests/e2e/respaldo_real.sh): filas_antes=1 filas_tras_borrado=0 restored_rows=1.`
3. `catalogo.yaml:55` pasa a `  ultima_prueba: <FECHA>, volumen Docker con SQLite real, restored_rows=1` (misma `<FECHA>`).
   Justo debajo, una línea nueva `  validacion: VALIDACION.txt` (misma sangría, dentro de `respaldo:`). Ninguna otra línea del
   catálogo cambia.
4. `tests/validacion.bats`, completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "VALIDACION.txt registra la prueba real con su resultado" {
  [ -f "$RAIZ/VALIDACION.txt" ]
  tail -n1 "$RAIZ/VALIDACION.txt" | grep -qE '^20[0-9]{2}-[0-9]{2}-[0-9]{2}: prueba real \(tests/e2e/respaldo_real\.sh\): filas_antes=1 filas_tras_borrado=0 restored_rows=1\.$'
}
@test "ultima_prueba del catálogo tiene la fecha de la última línea de VALIDACION.txt" {
  f="$(tail -n1 "$RAIZ/VALIDACION.txt" | cut -c1-10)"
  [ "$(grep -E '^  ultima_prueba: ' "$RAIZ/catalogo.yaml")" = "  ultima_prueba: $f, volumen Docker con SQLite real, restored_rows=1" ]
}
@test "el catálogo apunta a la prueba real y a su evidencia" {
  grep -qxF '  prueba_real: tests/e2e/respaldo_real.sh' "$RAIZ/catalogo.yaml"
  [ "$(grep -A1 -E '^  ultima_prueba: ' "$RAIZ/catalogo.yaml" | tail -n1)" = "  validacion: VALIDACION.txt" ]
  [ -f "$RAIZ/tests/e2e/respaldo_real.sh" ]
}
```
Verificación (autocontenida):
`bash $S/verificar.sh integ-finanzas-actual-budget 1 'O=$(mktemp); /home/cesar/bin/carga-segura ensayo-hefesto-finanzas-actual-budget -- bash tests/e2e/respaldo_real.sh > "$O"; rc=$?; cat "$O"; diff <(printf "filas_antes=1\nfilas_tras_borrado=0\nrestored_rows=1\nOK: respaldo y restauracion reales verificados\n") <(grep -E "^(filas_antes|filas_tras_borrado|restored_rows)=|^OK: " "$O") && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-finanzas-actual-budget 1 'bats tests/validacion.bats tests/deploy.bats && git diff --exit-code hefesto/develop -- tests/e2e scripts deploy compose.yaml'` → sale 0.

## Tarea 2: La CI ejecuta la prueba real y verifica gitleaks

Archivo: `.github/workflows/ci.yml`. Cambios exactos, sin tocar el resto (triggers, permisos, job `trivy`, checkout con
`fetch-depth: 0`, render del compose, sintaxis):
1. En el paso «Instalar bats, shellcheck, age y gitleaks», reemplazar la línea `curl … | tar xz gitleaks` y `sudo mv …` por, en
   un `run` con `set -euo pipefail`:
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt`,
   `grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256`,
   `test "$(wc -l < gitleaks.sha256)" -eq 1`, `sha256sum -c gitleaks.sha256`, `tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks`,
   `sudo install -m 0755 gitleaks /usr/local/bin/gitleaks`, `gitleaks version`; y `pip install pyyaml==6.0.3`.
2. Después de «Suite bats» y antes de «Buscar secretos en el historico», un paso nuevo
   `- name: Prueba real de respaldo y restauracion` con `run: bash tests/e2e/respaldo_real.sh`.
3. Añadir a `tests/validacion.bats`:
```bash
@test "el workflow verifica gitleaks por checksum y corre la prueba real" {
  run python3 - "$RAIZ/.github/workflows/ci.yml" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
assert d["permissions"] == {"contents": "read"}
j = d["jobs"]["validacion"]; st = j["steps"]
co = [x for x in st if (x.get("uses") or "").startswith("actions/checkout@")]
assert co and co[0].get("with", {}).get("fetch-depth") == 0
def ejecutables(run):
    # Líneas que se ejecutan: sin vacías, comentarios ni echo/printf.
    return [l.strip() for l in run.splitlines() if l.strip() and not l.strip().startswith(("#", "echo", "printf"))]
U = "https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/"
gl = [i for i, x in enumerate(st) if any(l.startswith("curl -sSfLO " + U + "gitleaks_8.18.4_linux_x64.tar.gz") for l in ejecutables(x.get("run", "")))]
assert len(gl) == 1
L = ejecutables(st[gl[0]]["run"])
assert not any("| tar" in l or "--ignore-missing" in l for l in L)
req = ["set -euo pipefail", "curl -sSfLO " + U + "gitleaks_8.18.4_linux_x64.tar.gz", "curl -sSfLO " + U + "gitleaks_8.18.4_checksums.txt",
       "grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256",
       'test "$(wc -l < gitleaks.sha256)" -eq 1', "sha256sum -c gitleaks.sha256", "tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks",
       "sudo install -m 0755 gitleaks /usr/local/bin/gitleaks", "gitleaks version"]
assert not any("|| true" in l or l.endswith("|| :") or "set +e" in l for l in L)
idx = [next((k for k, l in enumerate(L) if l == r), -1) for r in req]  # coincidencia exacta de cada línea
assert all(k >= 0 for k in idx) and idx == sorted(idx), list(zip(req, idx))
def paso(pred):
    k = [i for i, x in enumerate(st) if pred(x)]; assert len(k) == 1, k; return k[0]
i_bats = paso(lambda x: "bats tests/" in ejecutables(x.get("run", "")))
i_e2e = paso(lambda x: (x.get("run") or "").strip() == "bash tests/e2e/respaldo_real.sh")
i_gl = paso(lambda x: (x.get("run") or "").strip() == "gitleaks detect --source . --no-banner --redact")
assert gl[0] < i_bats < i_e2e < i_gl, (gl[0], i_bats, i_e2e, i_gl)
assert "trivy" in d["jobs"]
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-finanzas-actual-budget 2 'bats tests/ && gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-finanzas-actual-budget final 'bats tests/ && python3 -m py_compile scripts/*.py && /home/cesar/bin/carga-segura ensayo-hefesto-finanzas-actual-budget -- bash tests/e2e/respaldo_real.sh'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada uno en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-finanzas-actual-budget final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-finanzas-actual-budget final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni excluye nada.

## Fuera de alcance

- No modificar el software de terceros, su imagen, `compose.yaml`, `deploy/`, `ops/`, `scripts/` ni `tests/e2e/respaldo_real.sh`.
- En `catalogo.yaml` solo se permiten los dos cambios de la Tarea 1 (`ultima_prueba` y la línea nueva `validacion`); no tocar `tests/deploy.bats` ni `tests/backup_restore.bats`.
- No quitar ni cambiar el job `trivy` ni los triggers del workflow.
- Aceptación funcional real (presupuestos, cuentas, login nativo): fuera.
- No tocar el portal, otros kits ni `~/Dev/personal/mvp`. No desplegar en Coolify. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales (la prueba real crea uno sintético en su carpeta temporal); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Historia de críticas

- Copilot cuenta 3, ronda 1 (9-dic): 1 objeción, aplicada: el test del workflow ya no busca subcadenas; exige líneas
  ejecutables (sin comentarios ni echo) en el paso de gitleaks, en orden, y pasos cuyo `run` sea exactamente la prueba real y
  el `gitleaks detect`, en ese orden tras «bats tests/».
- Ronda 2: 1 objeción, aplicada: la expresión regular se valida sobre la ÚLTIMA línea de `VALIDACION.txt` (la evidencia más
  reciente), no sobre cualquiera.
- Ronda 3: 2 objeciones, aplicadas: el catálogo gana `respaldo.validacion: VALIDACION.txt` (enlace explícito, con test);
  la precondición local de PyYAML queda escrita en las convenciones.

- Ronda 4 (tope): 2 objeciones de una línea, aplicadas tras la R4: cada línea del paso de gitleaks debe coincidir EXACTA
  (y se rechazan `|| true`, `|| :` y `set +e`); Fuera de alcance permite explícitamente los dos cambios del catálogo.
- Objeción de fondo de una línea aplicada después de la R4; sellado por la regla del coordinador dev-8e (9-dic, kits no
  sensibles), sin R5. Crítica adjunta: critica-otra-casa-4-adjunta-al-sello.md.

PLAN_LISTO
