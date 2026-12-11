# Plan: cierre de integración del kit `hefesto-firmas-docuseal-supabase` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A». Reescrito a
la medida (9-dic) desde la plantilla validada `integ-diagnostico-red-openspeedtest` y el plan sellado
`integ-finanzas-actual-budget` (mismo caso: kit casi integrado, mismo workflow). **Zona sensible** (documentos firmados con
efecto legal; ver la sección al final). Este kit YA trae en la rama receta `deploy/`, catálogo, suite bats y una prueba REAL
con Docker (`tests/e2e/respaldo_real.sh`: Postgres efímero con el SQL del kit, volumen de archivos, respaldo cifrado con age,
borrado y restauración). Este plan cubre solo lo que falta: la evidencia fechada (`VALIDACION.txt`) enlazada al catálogo, que
la CI ejecute la prueba real, que gitleaks se instale verificado y que restaurar con una clave age incorrecta falle.

## Diagnóstico

Hechos medidos el 9-dic en el worktree (rama `feature/integracion-ensayo-6dic`, HEAD 0e162d2):
- `tests/e2e/respaldo_real.sh`: proyecto propio `e2e-firmas-$$` con limpieza en el `trap` (`:19-30`); genera una identidad
  age efímera (`:83-86`), siembra una fila y un archivo `prueba.txt` con contenido `adjunto` (`:109-110`), corre backup →
  check → borra tabla y archivos → restore, e imprime `filas_antes=<n>` (`:111`), `tablas_tras_borrado=<n>` (`:120`),
  `restored_rows=<n>` (`:127`), `adjunto_restaurado=<texto>` (`:128`) y `OK: respaldo y restauracion reales verificados`
  (`:131`); sale 1 si no vuelven la fila o el adjunto (`:129-130`). Los scripts del kit imprimen además sus propias líneas.
- Cifrado: `scripts/backup.py:51-60` cifra el volumen de archivos con age (`files.tar.gz.age`) y no lo deja viajar en claro;
  `scripts/respaldo_contrato.py:143-160`, `descifrar_con_age(origen, destino, identidad=None)` llama a `age -d -i <identidad>`
  y, si `age` sale distinto de 0, lanza `RespaldoError("age no pudo descifrar el volumen sensible", 5)` (`:159-160`;
  `RespaldoError.codigo`, `:32-37`). Ningún test prueba hoy ese camino con una clave equivocada real.
- `catalogo.yaml:90-91`: `prueba_real: tests/e2e/respaldo_real.sh` y `ultima_prueba: 2026-12-06, PostgreSQL efimera en
  Docker con base dedicada y el rol del SQL del kit, restored_rows=1`, **sin evidencia versionada**: no existe `VALIDACION.txt`.
- `.github/workflows/ci.yml`: job `validacion` (checkout con `fetch-depth: 0`, `:16-19`; python 3.12, `:21-23`), instala
  `bats shellcheck age` y baja gitleaks con `curl … | tar xz` **sin verificar checksum** (`:25-30`), suite bats (`:91-98`) y
  gitleaks (`:100-101`); job `trivy` (`:103+`). **No ejecuta `tests/e2e/respaldo_real.sh`** ni instala PyYAML.

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando corre desde la raíz del worktree git `/home/cesar/ai-worktrees/hefesto-firmas-docuseal-supabase-integ`
  (el constructor trabaja ahí, con historial completo; la copia que ve un crítico no trae `.git`).
- Los tests nuevos usan PyYAML y `age`/`age-keygen`: en local deben pasar `python3 -c 'import yaml'` y `command -v age age-keygen`
  (ambos presentes en el Xeon); en la CI los instala el workflow (Tarea 2).
- `<FECHA>` = la fecha real del día en que corre la prueba (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Una línea de evidencia, dos líneas de YAML, pasos de workflow y tests; sin código propio con variantes.

## Docker permitido

Solo para `tests/e2e/respaldo_real.sh` (Tarea 1) y los render de la suite bats existente:
- en el Xeon se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-firmas-docuseal -- bash tests/e2e/respaldo_real.sh`;
  en la CI de GitHub (runner efímero, sin carga-segura) corre directo (Tarea 2);
- usa su propio proyecto efímero, eliminado en su `trap`; nunca `docker ps -a/rm/stop/prune` ajenos;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`.

## Tarea 1: Evidencia fechada de la prueba real, enlazada al catálogo

Archivos: `VALIDACION.txt` (crear), `catalogo.yaml` (solo la línea `ultima_prueba` y una línea nueva `validacion`),
`tests/validacion.bats` (crear). No se modifica `tests/e2e/respaldo_real.sh`, `scripts/*`, `sql/*`, los compose ni `deploy/`.
1. Correr la prueba real con carga-segura y guardar su salida. Debe salir 0 y, filtrada con
   `grep -E '^(filas_antes|tablas_tras_borrado|restored_rows|adjunto_restaurado)=|^OK: '`, ser exactamente `filas_antes=1`,
   `tablas_tras_borrado=0`, `restored_rows=1`, `adjunto_restaurado=adjunto` y `OK: respaldo y restauracion reales verificados`.
2. `VALIDACION.txt`: una línea `<FECHA>: prueba real (tests/e2e/respaldo_real.sh): filas_antes=1 tablas_tras_borrado=0 restored_rows=1 adjunto_restaurado=adjunto.`
3. `catalogo.yaml:91` pasa a `  ultima_prueba: <FECHA>, PostgreSQL efimera en Docker con base dedicada y el rol del SQL del
   kit, restored_rows=1` (en UNA línea, como hoy), y justo debajo una línea nueva `  validacion: VALIDACION.txt` (misma
   sangría). Ninguna otra línea del catálogo cambia.
4. `tests/validacion.bats`, completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "la última línea de VALIDACION.txt registra la prueba real con su resultado" {
  tail -n1 "$RAIZ/VALIDACION.txt" | grep -qE '^20[0-9]{2}-[0-9]{2}-[0-9]{2}: prueba real \(tests/e2e/respaldo_real\.sh\): filas_antes=1 tablas_tras_borrado=0 restored_rows=1 adjunto_restaurado=adjunto\.$'
}
@test "ultima_prueba del catálogo tiene la fecha de la última línea de VALIDACION.txt y la enlaza" {
  f="$(tail -n1 "$RAIZ/VALIDACION.txt" | cut -c1-10)"
  [ "$(grep -A1 -E '^  ultima_prueba: ' "$RAIZ/catalogo.yaml")" = "$(printf '  ultima_prueba: %s, PostgreSQL efimera en Docker con base dedicada y el rol del SQL del kit, restored_rows=1\n  validacion: VALIDACION.txt' "$f")" ]
  grep -qxF '  prueba_real: tests/e2e/respaldo_real.sh' "$RAIZ/catalogo.yaml"
  [ -f "$RAIZ/tests/e2e/respaldo_real.sh" ]
}
```
Verificación (autocontenida, el mismo día de la prueba):
`bash $S/verificar.sh integ-firmas-docuseal-supabase 1 'O=$(mktemp); /home/cesar/bin/carga-segura ensayo-hefesto-firmas-docuseal -- bash tests/e2e/respaldo_real.sh > "$O"; rc=$?; cat "$O"; diff <(printf "filas_antes=1\ntablas_tras_borrado=0\nrestored_rows=1\nadjunto_restaurado=adjunto\nOK: respaldo y restauracion reales verificados\n") <(grep -E "^(filas_antes|tablas_tras_borrado|restored_rows|adjunto_restaurado)=|^OK: " "$O") && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-firmas-docuseal-supabase 1 '[ "$(tail -n1 VALIDACION.txt | cut -c1-10)" = "$(date +%F)" ] && bats tests/ && git diff --exit-code HEAD~1 -- tests/e2e scripts sql deploy $(git ls-files "compose*.yaml")'` → sale 0
(`HEAD~1` = el commit anterior al de esta tarea; la tarea va en un solo commit).

## Tarea 2: La CI ejecuta la prueba real y verifica gitleaks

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
   `- name: Prueba real de respaldo y restauracion` con `run: bash tests/e2e/respaldo_real.sh` (exacto).
3. Añadir a `tests/validacion.bats`:
```bash
@test "el workflow verifica gitleaks por checksum y corre la suite, la prueba real y gitleaks en orden" {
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
i_e2 = paso(lambda x: (x.get("run") or "").strip() == "bash tests/e2e/respaldo_real.sh")
i_gl = paso(lambda x: (x.get("run") or "").strip() == "gitleaks detect --source . --no-banner --redact")
assert i_co < i_in < i_ba < i_e2 < i_gl, (i_co, i_in, i_ba, i_e2, i_gl)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-firmas-docuseal-supabase 2 'bats tests/ && gitleaks detect --source . --no-banner --redact'` → sale 0.

## Tarea 3: Restaurar con una clave age incorrecta falla

Archivo: `tests/clave_age.bats` (crear). Sin Docker: usa `age` real y el código del kit. No se modifica ningún `scripts/*`.
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; command -v age >/dev/null && command -v age-keygen >/dev/null; }
@test "descifrar_con_age falla con código 5 si la clave privada no es la del receptor, y descifra con la correcta" {
  run python3 - "$RAIZ/scripts" "$BATS_TEST_TMPDIR" <<'PY'
import subprocess, sys, pathlib
sys.path.insert(0, sys.argv[1]); t = pathlib.Path(sys.argv[2])
from respaldo_contrato import RespaldoError, cifrar_con_age, descifrar_con_age
for n in ("buena", "mala"):
    subprocess.run(["age-keygen", "-o", str(t / f"{n}.txt")], check=True, capture_output=True)
receptor = subprocess.run(["age-keygen", "-y", str(t / "buena.txt")], check=True, capture_output=True, text=True).stdout.strip()
cifrar_con_age(lambda f: f.write(b"documento-sintetico"), t / "x.age", receptor)
assert b"documento-sintetico" not in (t / "x.age").read_bytes()
try:
    descifrar_con_age(t / "x.age", t / "mal.out", str(t / "mala.txt"))
    raise SystemExit("descifró con la clave equivocada")
except RespaldoError as e:
    assert e.codigo == 5, e.codigo
descifrar_con_age(t / "x.age", t / "bien.out", str(t / "buena.txt"))
assert (t / "bien.out").read_bytes() == b"documento-sintetico"
print("clave_incorrecta_rechazada=1")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "${lines[-1]}" = "clave_incorrecta_rechazada=1" ]
}
```
Verificación: `bash $S/verificar.sh integ-firmas-docuseal-supabase 3 'bats tests/clave_age.bats'` → sale 0; y
`bash $S/verificar.sh integ-firmas-docuseal-supabase final 'bats tests/ && python3 -m py_compile scripts/*.py && /home/cesar/bin/carga-segura ensayo-hefesto-firmas-docuseal -- bash tests/e2e/respaldo_real.sh'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada uno en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-firmas-docuseal-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-firmas-docuseal-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni excluye nada.

## Fuera de alcance

- No modificar el software de terceros, sus imágenes, los compose, `deploy/`, `sql/`, `scripts/` ni `tests/e2e/respaldo_real.sh`.
- En `catalogo.yaml` solo los dos cambios de la Tarea 1.
- No tocar `tests/backup_restore.bats`, `tests/deploy.bats` ni los pasos del workflow no nombrados en la Tarea 2.
- Aceptación funcional de DocuSeal (firmas, plantillas, correo) y TLS contra Supabase real: fuera.
- No tocar el portal, otros kits ni `~/Dev/personal/mvp`. No desplegar en Coolify. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales ni claves age reales (las pruebas generan identidades efímeras); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

## Zona sensible

Este kit guarda documentos firmados con efecto legal y material cifrado. Por eso:
- No lo construye MiniMax: lo construye sonnet o Codex.
- La aprobación de la revisión es provisional hasta que la confirme Gemini o Claude (no Codex: el plan lo criticó Copilot,
  misma casa GPT); nunca la misma casa que construyó.
- Las pruebas usan solo datos sintéticos generados por ellas mismas: ningún documento, certificado ni clave real, y ninguna
  clave age fija en el repo.
- El respaldo va cifrado con age: la Tarea 3 prueba que restaurar con una clave incorrecta falla con código distinto de 0 (5).

PLAN_LISTO
