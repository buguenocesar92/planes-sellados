# openspeedtest-kit-r2 — cerrar el kit: commitear la propagación de permisos explícitos y dejar la entrega revisable

Repo: `Hefesto-spa/hefesto-diagnostico-red-openspeedtest` (remoto local llamado `hefesto`, no `origin`).
Worktree: `/home/cesar/ai-worktrees/hefesto-diagnostico-red-openspeedtest-openspeedtest-kit`
Rama: `feature/minimax-openspeedtest-kit` (6 commits sobre `hefesto/main` = 54678c3).

## Diagnóstico

Medido hoy, 10-dic-2026:

1. **Ronda anterior (`openspeedtest-kit`).** `revision-1.md` (9-dic 20:48) es un rechazo mecánico de la compuerta:
   «1. Falta el escáner red-team-fuzzer con salida 0. 2. Falta el escáner universal-pattern-detector con salida 0.»
   Ninguna revisión de modelo ha visto todavía la rama. Después de ese rechazo, `verificacion.txt` de
   `openspeedtest-kit` ya registra `red-team-fuzzer .` exit=0, `universal-pattern-detector --with-semgrep .` exit=0
   (3 hallazgos BAJO en `scripts/respaldo_contrato.py:176` y `:290`, preexistentes del contrato común, ninguno ALTO)
   y `gitleaks` exit=0. Lo que sigue bloqueando la revisión es el árbol sucio (la compuerta rechaza cambios sin commitear).
   Re-medido hoy: `red-team-fuzzer .` → «0 ALTO, 0 MEDIO», exit 0; `universal-pattern-detector --with-semgrep .` → exit 0.
2. **Árbol sucio = propagación de otra sesión** (10-dic 11:18–11:24, ningún proceso vivo; contexto en
   `/home/cesar/Dev/reports/clave-firma-permisos-10dic.md`). `git status --short`:
   - `M scripts/respaldo_firma.py` (+13/−1): constantes `PERMISO_ENVOLTURA = 0o444` y `PERMISO_TEMPORAL = 0o600`
     (`scripts/respaldo_firma.py:50-52`); `os.chmod(..., PERMISO_TEMPORAL)` tras cada `write_bytes` de los temporales
     de `firmar_bytes` (`:132`) y `verificar_bytes` (`:151`, `:153`, `:155`); y en `guardar_envoltura_firmada`
     (`:218-235`) `os.open(..., PERMISO_ENVOLTURA)` seguido de `os.fchmod(descriptor, PERMISO_ENVOLTURA)` (`:230`).
   - `?? tests/firma_permisos.bats` (3 casos: `:73` el procedimiento del contrato deja la clave en 0600 — se salta
     porque este kit no documenta `genpkey` en `docs/CONTRATO-RESPALDO.md`; `:87` el script no genera clave privada;
     `:96` el script usa `os.chmod`/`os.fchmod`). Hoy: `bats tests/firma_permisos.bats` → 3 ok (1 skip).
3. **Hueco de la prueba propagada.** El caso `:96` es un `grep -c "os.chmod(|os.fchmod("`: pasa con cualquier
   `chmod` en cualquier parte del archivo y no prueba el comportamiento. El defecto real es que `os.open(destino, …, 0o444)`
   combina el modo con el umask del proceso: con umask 077 la envoltura del almacen WORM nacía 0400 y otro usuario no la
   podía verificar. Hace falta una prueba de comportamiento (Tarea 1) que ejecute `guardar_envoltura_firmada` con
   umask 077 y 000 y mida el modo final.
4. **Publicación.** El remoto no tiene `develop` (`gh api repos/Hefesto-spa/hefesto-diagnostico-red-openspeedtest/branches`
   → `coolify`, `main`). Los kits hermanos (`hefesto-ia-aplicada-dify`, `hefesto-s3-gateway-rclone-gdrive`) tienen
   `develop` creado desde `main`. El repo no tiene `.github/workflows/`: no habrá checks de CI en GitHub (eso es del
   coordinador, no del constructor).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es fijar un modo de archivo explícito y probarlo; un arreglo de causa
  en una función, sin tres casos ni acoplamiento probado que lo justifiquen. Los dos BAJO del detector en
  `respaldo_contrato.py` (Builder, Chain of Responsibility) quedan fuera: el contrato común es byte a byte el de los otros kits.

## Datos de cliente: no

## Reglas para el constructor

- TDD: cada tarea empieza con su verificación roja registrada con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh openspeedtest-kit-r2 <N> --rojo '<cmd>'`
  y termina con la verde `verificar.sh openspeedtest-kit-r2 <N> '<cmd>'`. Nunca `tee` ni edición de `verificacion.txt`.
- Commit por tarea con `git commit --only -- <rutas>` y el mensaje literal del plan. Sin `--no-verify`, sin `*_OMITIR`,
  sin atribución a IA, sin Docker, sin `git reset --hard`, sin `git stash`, sin force-push, sin borrar ramas ni worktrees.
- No tocar `scripts/respaldo_contrato.py`, los guards (`tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`,
  `estado-coolify.sh`), ni `tests/firma_permisos.bats` (es byte a byte el propagado a los demás kits).
- No reescribir `scripts/respaldo_firma.py`: el cambio ya está en el árbol; solo se verifica y se commitea. Si la prueba
  nueva falla con el archivo del árbol, parar y escribir `bloqueo.md` (no «arreglar» el test).
- Si un test es contradictorio con el plan, parar y reportar en `bloqueo.md`.
- Sin push, PR ni merge: lo hace el coordinador.

## Tarea 1: Prueba de comportamiento de los permisos de la envoltura y commit de la propagación

**Pasos**

0. Comprobar que el árbol es exactamente el diagnosticado (nadie más commiteó ni ensució desde el diagnóstico):

```bash
git check-ignore -q .superpowers/minimax/openspeedtest-kit-r2/verificacion.txt || { echo ".superpowers no esta ignorado"; exit 1; }
s="$(git status --short | sort)"; test "$s" = "$(printf ' M scripts/respaldo_firma.py\n?? tests/firma_permisos.bats')" || test "$s" = "$(printf ' M scripts/respaldo_firma.py\n?? tests/envoltura_permisos.bats\n?? tests/firma_permisos.bats')"
```

   (Hoy `.superpowers/` está ignorado por `.git/info/exclude:7` del repo principal; no tocar `.gitignore`.)
   El segundo estado admitido es el de una tarea reanudada: si ya existe `tests/envoltura_permisos.bats`, comprobar que
   es idéntico al bloque del paso 1 antes de seguir (si difiere, reescribirlo con el bloque literal).
   Si algo no coincide: releer `git log -3` y `git status`, escribir `bloqueo.md` y parar.

1. Crear `tests/envoltura_permisos.bats` con **exactamente** este contenido:

```bash
#!/usr/bin/env bats
# La envoltura firmada del almacen WORM queda en 0444 sea cual sea el umask.
#
# `os.open(..., 0o444)` combina el modo con el umask del proceso: con un
# umask 077 la envoltura nacia en 0400 y quien tiene que verificarla no la
# podia leer aunque el directorio del almacen se lo permitiera. El modo
# tiene que ser explicito.
# La prueba ejecuta la funcion real con dos umask distintos y mide el modo.

RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"

setup() {
  base="$(mktemp -d "${BATS_TEST_TMPDIR:-/tmp}/hefesto-envoltura.XXXXXX")"
}
teardown() { chmod -R u+w "${base}" 2>/dev/null; rm -rf "${base}"; }

modo_con_umask() {
  local mascara="$1" destino="${base}/almacen-$1/r1.envol.json"
  ( umask "${mascara}"
    python3 -I - "${RAIZ}/scripts" "${destino}" <<'PY'
import sys
from pathlib import Path
sys.path.insert(0, sys.argv[1])
import respaldo_firma
respaldo_firma.guardar_envoltura_firmada({"backup_id": "r1"}, b"firma", Path(sys.argv[2]))
PY
  ) || return 1
  stat -c '%a' "${destino}"
}

@test "con umask 077 la envoltura firmada queda en 0444" {
  run modo_con_umask 077
  [ "$status" -eq 0 ]
  [ "$output" = "444" ] || { echo "modo medido: ${output}"; return 1; }
}

@test "con umask 000 la envoltura firmada queda en 0444" {
  run modo_con_umask 000
  [ "$status" -eq 0 ]
  [ "$output" = "444" ] || { echo "modo medido: ${output}"; return 1; }
}

@test "una envoltura existente no se pisa" {
  run modo_con_umask 022
  [ "$status" -eq 0 ]
  run modo_con_umask 022
  [ "$status" -ne 0 ]
  [[ "$output" == *"no se pisa"* ]] || { echo "fallo inesperado: ${output}"; return 1; }
  [ "$(stat -c '%a' "${base}/almacen-022/r1.envol.json")" = "444" ]
}
```

2. **Rojo contra el código commiteado (HEAD), sin tocar el árbol de trabajo:** exportar HEAD a un directorio temporal
   fuera de `/tmp` y correr allí la prueba nueva. Comando (literal):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh openspeedtest-kit-r2 1 --rojo 'mkdir -p "$HOME/.cache" && d=$(mktemp -d "$HOME/.cache/ost-rojo.XXXXXX") && git archive HEAD | tar -x -C "$d" && ! grep -q "os.fchmod" "$d/scripts/respaldo_firma.py" && cp tests/envoltura_permisos.bats "$d/tests/" && { bats "$d/tests/envoltura_permisos.bats" > "$d/salida" 2>&1; cat "$d/salida"; grep -q "^not ok 1 " "$d/salida" && grep -q "modo medido: 400" "$d/salida" && grep -q "^ok 2 " "$d/salida" && grep -q "^ok 3 " "$d/salida"; }; rc=$?; rm -rf "$d"; [ $rc -eq 0 ] && exit 1 || exit 0'
```

   El comando sale ≠0 (rojo válido) **solo** si el caso 1 (umask 077) falla con «modo medido: 400» y los casos 2 y 3
   pasan; cualquier otro fallo (archive, tar, import, bats ausente) deja el comando en 0 y `verificar.sh --rojo` sale 1:
   en ese caso, parar y escribir `bloqueo.md`. La guarda `! grep -q "os.fchmod"` comprueba la procedencia: si el
   `respaldo_firma.py` de HEAD ya trae `fchmod` (otra sesión commiteó la propagación), el rojo no es posible: releer
   `git log` y escribir `bloqueo.md`. Esperado: `verificar.sh` sale 0.
3. **Verde con el árbol (la propagación ya aplicada):**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh openspeedtest-kit-r2 1 'out=$(bats tests/envoltura_permisos.bats tests/firma_permisos.bats 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && grep -qx "1..6" <<<"$out" && [ "$(grep -c "^ok " <<<"$out")" -eq 6 ] && [ "$(grep -c "# skip" <<<"$out")" -eq 1 ]'
```

**Tests de aceptación**

- `tests/envoltura_permisos.bats`:
  - «con umask 077 la envoltura firmada queda en 0444»: entrada umask 077; aserción `stat -c %a` = `444`. **Rojo hoy** contra HEAD (400), verde con el árbol.
  - «con umask 000 la envoltura firmada queda en 0444»: entrada umask 000; aserción `444`. Regresión (verde en HEAD y en el árbol).
  - «una envoltura existente no se pisa»: segunda escritura al mismo destino sale ≠0, la salida contiene «no se pisa»
    (mensaje de `respaldo_firma.py:232-233`) y el archivo original sigue en 444. Regresión.
- `tests/firma_permisos.bats` (propagado, sin cambios): 3 ok (1 skip legítimo: este kit no documenta `genpkey`). Regresión.

**Verificación**

El comando verde del paso 3 (exige `1..6`, seis `ok` y exactamente un `# skip`, exit 0).

**Commit** (los dos `.bats` no están rastreados: primero `git add`, si no `git commit --only` aborta con «pathspec did not match»)

```
git add -- tests/firma_permisos.bats tests/envoltura_permisos.bats
git commit --only -m "security(respaldo): la envoltura firmada del almacen queda en 0444 sea cual sea el umask, con prueba de comportamiento" -- scripts/respaldo_firma.py tests/firma_permisos.bats tests/envoltura_permisos.bats
```

## Tarea final

Comandos (cada uno con `verificar.sh openspeedtest-kit-r2 final '<cmd>'`):

1. `out=$(bats tests/*.bats 2>&1); rc=$?; printf "%s\n" "$out"; [ $rc -eq 0 ] && [ "$(grep -c "# skip" <<<"$out")" -eq 1 ]`
   → exit 0: todos `ok` y exactamente un `# skip` (el de `firma_permisos.bats:76`). Si hay más skips (p. ej.
   `backup_restore.bats:6` salta todo sin openssl), parar y escribir `bloqueo.md` sin tocar tests.
2. `red-team-fuzzer .` → exit 0, «0 ALTO».
3. `universal-pattern-detector --with-semgrep .` → exit 0 (los BAJO preexistentes de `respaldo_contrato.py` no se tocan).
4. `gitleaks detect --source . --no-banner --redact` → «no leaks found», exit 0.
5. `test -z "$(git status --short)" || { git status --short; exit 1; }` → exit 0.
6. `git log -1 --format=%s | grep -qxF "security(respaldo): la envoltura firmada del almacen queda en 0444 sea cual sea el umask, con prueba de comportamiento" && diff <(git log -1 --name-only --format= | sed "/^$/d" | sort) <(printf "%s\n" scripts/respaldo_firma.py tests/envoltura_permisos.bats tests/firma_permisos.bats)` → exit 0.

No hay PHP, TypeScript ni Python con ruff configurado en este repo: no aplican PHPStan, tsc ni ruff.
`tests/ensayo.sh` necesita Docker y no se corre en esta ronda (ya quedó verde en `openspeedtest-kit`, tarea 6).

## Fuera de alcance

- Cambiar `scripts/respaldo_firma.py` más allá de lo ya propagado; refactorizar `respaldo_contrato.py`.
- El permiso de los temporales de `firmar_bytes`/`verificar_bytes` (`respaldo_firma.py:132`, `:151-155`) no tiene prueba de
  comportamiento: viven en un `TemporaryDirectory` 0700 y el `chmod` es defensa en profundidad; su prueba queda para la
  propagación común.
- El modo del directorio que crea `guardar_envoltura_firmada` (`respaldo_firma.py:220`, `mkdir` hereda el umask: con 077
  queda 0700) se fija en la propagación común; el almacén WORM lo crea el operador con su propio modo. Esta ronda solo
  prueba el modo del archivo de la envoltura.
- Defecto residual en `respaldo_firma.py:225-236`: si `os.fchmod` lanza `OSError` (NFS/CIFS con `noperm`), el archivo
  ya se creó vacío con `O_CREAT|O_EXCL` y el descriptor queda abierto; todo reintento cae en «no se pisa» y el respaldo
  queda sin firma válida. Se corrige en la propagación común (`os.close` + `os.unlink` en el `except OSError`), no aquí.
- Modificar `tests/firma_permisos.bats` (fortalecer su caso `:96` se hace en la propagación común, no en un kit).
- Docker, ensayo real, Coolify, despliegue.
- Push, crear `develop`, PR y merge (coordinador).
- Añadir `.github/workflows/`.

PLAN_LISTO
