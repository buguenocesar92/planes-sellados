# Plan: cierre de integración del kit `hefesto-analitica-metabase-supabase` (grupo A del traspaso de MVP a Hefesto)

## Datos de cliente: no

Contexto: plan de transferencia `~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, sección «Grupo A». Reescrito a
la medida (9-dic) desde la plantilla validada `integ-diagnostico-red-openspeedtest` y el plan sellado
`integ-finanzas-actual-budget` (mismo caso: kit casi integrado). Este kit YA trae en la rama receta `deploy/`, catálogo,
suite bats y un ensayo REAL (`tests/ensayo-restauracion.sh`: Postgres 17 efímero + Metabase 0.64.1 real, respaldo,
destrucción del esquema y restauración con los scripts del kit). Este plan cubre solo lo que falta: la evidencia fechada del
ensayo (`VALIDACION.txt`) enlazada al catálogo, que la CI ejecute el ensayo y que gitleaks se instale verificado.

## Diagnóstico

Hechos medidos el 9-dic en el worktree (rama `feature/integracion-ensayo-6dic`, HEAD 7b56f72):
- El Postgres del kit es externo (Supabase); `compose.yaml` no declara volúmenes de datos (`:1-51`). El respaldo es el
  volcado del esquema `public` (`catalogo.yaml`, clave `respaldo.criterio`).
- `tests/ensayo-restauracion.sh` corre sobre una copia temporal con `.env` sintético y proyecto propio `ensayo-analitica-$$`
  (`:22-27`). Imprime, en este orden, `metabase_healthy=1` (`:189`), `seeded_rows=<n>` (`:195`), `tables_after_drop=<n>`
  (`:209`), `tables_after_prepare=<n>` (`:216`), `restored_rows=<n>` (`:220`), `restored_tables=<n>` (`:221`) y
  `metabase_healthy_after_restore=1` (`:225`); exige ≥ 100 tablas antes del respaldo (`:196-199`). Los scripts del kit que
  llama (`backup.py`, `check_backup.py`, `restore.py`) imprimen además sus propias líneas.
- `catalogo.yaml`, `respaldo.ensayo_resultado` (`:51-54`) es un texto plegado con el resultado y la fecha `2026-12-08` entre
  paréntesis, **sin evidencia versionada**: no existe `VALIDACION.txt`. `respaldo.prueba` (`:74-81`) describe ese primer
  ensayo en prosa.
- `.github/workflows/ci.yml`: job `pruebas`, checkout con `fetch-depth: 0` (`:15-17`), instala PyYAML en el paso del
  catálogo (`:40`), corre `bats tests/` (`:49-50`) y gitleaks (`:51-52`). **No ejecuta `tests/ensayo-restauracion.sh`** (es
  `.sh`, no `.bats`), y gitleaks se descarga con `curl … | tar xz` **sin verificar checksum** (`:18-22`).

## Convenciones de ejecución

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (exportarla antes de cualquier verificación).
- Todo comando corre desde la raíz del worktree git `/home/cesar/ai-worktrees/hefesto-analitica-metabase-supabase-integ`
  (el constructor trabaja ahí, con historial completo; la copia que ve un crítico no trae `.git`).
- Los tests nuevos usan PyYAML: en local debe pasar `python3 -c 'import yaml'` (instalado en el Xeon, 6.0.3); en la CI lo
  instala el paso del catálogo, anterior a «Suite bats».
- `<FECHA>` = la fecha real del día en que corre el ensayo (`date +%F`), la misma en `VALIDACION.txt` y en `catalogo.yaml`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Una línea de evidencia, dos campos de YAML, pasos de workflow y tests; sin código propio con variantes.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 1) y los render de la suite bats existente:
- en el Xeon se ejecuta únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-analitica-metabase -- bash tests/ensayo-restauracion.sh`;
  en la CI de GitHub (runner efímero, sin carga-segura) corre directo (Tarea 2);
- usa su propio proyecto efímero, eliminado en su `trap`; nunca `docker ps -a/rm/stop/prune` ajenos;
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*` ni `--no-verify`.

## Tarea 1: Evidencia fechada del ensayo, enlazada al catálogo

Archivos: `VALIDACION.txt` (crear), `catalogo.yaml` (solo `respaldo.ensayo_resultado` y una clave nueva `respaldo.validacion`),
`tests/validacion.bats` (crear). No se modifica `tests/ensayo-restauracion.sh`, `scripts/*`, `ops/*`, `sql/*` ni los compose.
1. Correr el ensayo con carga-segura y guardar su salida. Debe salir 0 y, filtrada con
   `grep -E '^(metabase_healthy|seeded_rows|tables_after_drop|tables_after_prepare|restored_rows|restored_tables|metabase_healthy_after_restore)='`,
   ser exactamente: `metabase_healthy=1`, `seeded_rows=1`, `tables_after_drop=0`, `tables_after_prepare=0`, `restored_rows=1`,
   `restored_tables=<n>` (n ≥ 100), `metabase_healthy_after_restore=1`.
2. `VALIDACION.txt`: una línea `<FECHA>: ensayo de restauración (tests/ensayo-restauracion.sh): <las 7 líneas filtradas separadas por espacio>.`
3. En `catalogo.yaml`, el bloque plegado `ensayo_resultado: >-` y sus 3 líneas (`:51-54`) se reemplazan por UNA línea
   `  ensayo_resultado: "<las 7 líneas filtradas separadas por espacio>, <FECHA>"`, y justo debajo una línea nueva
   `  validacion: VALIDACION.txt`. Ninguna otra línea del catálogo cambia (`respaldo.prueba` queda como relato del primer ensayo).
4. `tests/validacion.bats`, completo:
```bash
#!/usr/bin/env bats
setup() { RAIZ="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"; }
@test "la última línea de VALIDACION.txt registra el ensayo real con su resultado" {
  tail -n1 "$RAIZ/VALIDACION.txt" | grep -qE '^20[0-9]{2}-[0-9]{2}-[0-9]{2}: ensayo de restauración \(tests/ensayo-restauracion\.sh\): metabase_healthy=1 seeded_rows=1 tables_after_drop=0 tables_after_prepare=0 restored_rows=1 restored_tables=[1-9][0-9]{2,} metabase_healthy_after_restore=1\.$'
}
@test "el catálogo enlaza VALIDACION.txt y su resultado es el de la última línea" {
  run python3 - "$RAIZ" <<'PY'
import re, sys, yaml, pathlib
r = pathlib.Path(sys.argv[1]); b = yaml.safe_load((r / "catalogo.yaml").read_text())["respaldo"]
assert b["ensayo"] == "tests/ensayo-restauracion.sh" and b["validacion"] == "VALIDACION.txt"
assert (r / b["ensayo"]).is_file() and (r / b["validacion"]).is_file()
m = re.fullmatch(r"(.+), (\d{4}-\d{2}-\d{2})", b["ensayo_resultado"]); assert m, b["ensayo_resultado"]
v = (r / "VALIDACION.txt").read_text().strip().splitlines()[-1]
assert v == f"{m.group(2)}: ensayo de restauración (tests/ensayo-restauracion.sh): {m.group(1)}.", v
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación (autocontenida, el mismo día del ensayo):
`bash $S/verificar.sh integ-analitica-metabase-supabase 1 'O=$(mktemp); /home/cesar/bin/carga-segura ensayo-hefesto-analitica-metabase -- bash tests/ensayo-restauracion.sh > "$O"; rc=$?; cat "$O"; F=$(grep -E "^(metabase_healthy|seeded_rows|tables_after_drop|tables_after_prepare|restored_rows|restored_tables|metabase_healthy_after_restore)=" "$O"); n=$(sed -nE "s/^restored_tables=([0-9]+)$/\1/p" <<<"$F"); [ "${n:-0}" -ge 100 ] && [ "$F" = "$(printf "metabase_healthy=1\nseeded_rows=1\ntables_after_drop=0\ntables_after_prepare=0\nrestored_rows=1\nrestored_tables=$n\nmetabase_healthy_after_restore=1")" ] && [ $rc -eq 0 ]; r=$?; rm -f "$O"; exit $r'` → sale 0; y
`bash $S/verificar.sh integ-analitica-metabase-supabase 1 '[ "$(tail -n1 VALIDACION.txt | cut -c1-10)" = "$(date +%F)" ] && bats tests/ && git diff --exit-code HEAD~1 -- tests/ensayo-restauracion.sh scripts ops sql compose.yaml deploy'` → sale 0
(`HEAD~1` = el commit anterior al de esta tarea; la tarea va en un solo commit).

## Tarea 2: La CI ejecuta el ensayo y verifica gitleaks

Archivo: `.github/workflows/ci.yml`. Cambios exactos, sin tocar el resto (triggers, permisos, checkout con `fetch-depth: 0`,
shellcheck, sintaxis, composición, catálogo):
1. El paso «Instalar bats, shellcheck y gitleaks 8.18.4» queda con un `run` cuyas líneas ejecutables son EXACTAMENTE, en orden:
   `set -euo pipefail`,
   `sudo apt-get update && sudo apt-get install -y --no-install-recommends bats shellcheck`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_linux_x64.tar.gz`,
   `curl -sSfLO https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/gitleaks_8.18.4_checksums.txt`,
   `grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256`,
   `test "$(wc -l < gitleaks.sha256)" -eq 1`, `sha256sum -c gitleaks.sha256`, `tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks`,
   `sudo install -m 0755 gitleaks /usr/local/bin/gitleaks`, `gitleaks version`.
2. Después de «Suite bats» y antes de «Buscar secretos en el historico», un paso nuevo
   `- name: Ensayo real de respaldo y restauracion` con `run: bash tests/ensayo-restauracion.sh` (exacto).
3. Añadir a `tests/validacion.bats`:
```bash
@test "el workflow verifica gitleaks por checksum y corre la suite y el ensayo real en orden" {
  run python3 - "$RAIZ/.github/workflows/ci.yml" <<'PY'
import sys, yaml
d = yaml.safe_load(open(sys.argv[1])); assert d["permissions"] == {"contents": "read"}
st = d["jobs"]["pruebas"]["steps"]
def ejecutables(run):
    return [l.strip() for l in (run or "").splitlines() if l.strip() and not l.strip().startswith(("#", "echo", "printf"))]
def paso(pred):
    k = [i for i, x in enumerate(st) if pred(x)]; assert len(k) == 1, k; return k[0]
i_co = paso(lambda x: x.get("uses") == "actions/checkout@v4"); assert st[i_co].get("with", {}).get("fetch-depth") == 0
U = "https://github.com/gitleaks/gitleaks/releases/download/v8.18.4/"
req = ["set -euo pipefail", "sudo apt-get update && sudo apt-get install -y --no-install-recommends bats shellcheck",
       "curl -sSfLO " + U + "gitleaks_8.18.4_linux_x64.tar.gz", "curl -sSfLO " + U + "gitleaks_8.18.4_checksums.txt",
       "grep -E '  gitleaks_8.18.4_linux_x64.tar.gz$' gitleaks_8.18.4_checksums.txt > gitleaks.sha256",
       'test "$(wc -l < gitleaks.sha256)" -eq 1', "sha256sum -c gitleaks.sha256", "tar -xzf gitleaks_8.18.4_linux_x64.tar.gz gitleaks",
       "sudo install -m 0755 gitleaks /usr/local/bin/gitleaks", "gitleaks version"]
i_gi = paso(lambda x: req[2] in ejecutables(x.get("run")))
assert ejecutables(st[i_gi]["run"]) == req, ejecutables(st[i_gi]["run"])
assert not any("|| true" in l or "|| :" in l or "set +e" in l or "| tar" in l for x in st for l in ejecutables(x.get("run")))
i_ya = paso(lambda x: "python3 -m pip install --quiet pyyaml" in ejecutables(x.get("run")))
i_ba = paso(lambda x: (x.get("run") or "").strip() == "bats tests/")
i_en = paso(lambda x: (x.get("run") or "").strip() == "bash tests/ensayo-restauracion.sh")
i_gl = paso(lambda x: (x.get("run") or "").strip() == "gitleaks detect --source . --no-banner --redact")
assert i_co < i_gi < i_ya < i_ba < i_en < i_gl, (i_co, i_gi, i_ya, i_ba, i_en, i_gl)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```
Verificación: `bash $S/verificar.sh integ-analitica-metabase-supabase 2 'bats tests/ && gitleaks detect --source . --no-banner --redact'` → sale 0; y
`bash $S/verificar.sh integ-analitica-metabase-supabase final 'bats tests/ && python3 -m py_compile scripts/*.py && /home/cesar/bin/carga-segura ensayo-hefesto-analitica-metabase -- bash tests/ensayo-restauracion.sh'` → sale 0.

## Verificación final: escáneres obligatorios

Con todo commiteado, desde la raíz del worktree, cada uno en su propia entrada con salida 0:
- `bash $S/verificar.sh integ-analitica-metabase-supabase final 'red-team-fuzzer .'` → sale 0.
- `bash $S/verificar.sh integ-analitica-metabase-supabase final 'universal-pattern-detector --with-semgrep .'` → sale 0.
Salida 1 = hallazgo alto: se corrige en la tarea que lo originó y se vuelven a correr los dos. No se silencia ni excluye nada.

## Fuera de alcance

- No modificar el software de terceros, sus imágenes, los compose, `deploy/`, `ops/`, `sql/`, `scripts/` ni el ensayo.
- En `catalogo.yaml` solo los dos cambios de la Tarea 1; `respaldo.prueba` no se toca.
- No tocar `tests/*.bats` existentes ni los pasos del workflow no nombrados en la Tarea 2.
- TLS `verify-full` contra Supabase real y aceptación funcional de Metabase: fuera (el ensayo usa Postgres local sin TLS, y
  así lo declara el catálogo).
- No tocar el portal, otros kits ni `~/Dev/personal/mvp`. No desplegar en Coolify. No push, no PR, no `gh`.
- No leer, crear ni imprimir `.env` reales (el ensayo crea uno sintético en su copia temporal); no tocar `.githooks`.
- No editar el arnés (`~/.claude/skills/**`) ni `verificacion.txt` (solo anexar vía verificar.sh).
- Commits en español con `git commit --only -- <rutas>`, uno por tarea, sin atribución a IA.

PLAN_LISTO
